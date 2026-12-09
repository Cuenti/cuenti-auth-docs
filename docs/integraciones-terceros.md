# Integraciones de terceros (tokens `cit_`)

Un **token de integración** es una credencial de larga vida, `cit_` seguido de 43 caracteres, con la que el sistema de
un cliente de Cuenti (una tienda en línea, otro ERP, un conector propio) llama a una API de Cuenti de servidor a
servidor. El token actúa como **un usuario de una empresa**: la API lo recibe en la cabecera `X-Cuenti-Integracion`, lo
valida con cuenti-auth y obtiene `tipo: "integracion"` con la empresa y el usuario. Cada token tiene su vigencia y su
propio límite de llamadas por minuto.

Esta página tiene dos lectores:

- **El integrador externo**, que recibe un token `cit_` y lo usa para llamar a una API de Cuenti.
- **El equipo del backend de Cuenti**, que expone esa API y valida el token.

**No lo uses** desde un navegador (las páginas usan la cookie de sesión; ver
[Login desde el navegador](login-navegador.md)) ni para procesos propios de Cuenti (usan un
[sistema interno](sistema-interno.md)).

## Antes de empezar

### Si eres el integrador

**Cómo se obtiene el token.** Hay dos caminos:

- **Desde el ERP (autoservicio)**: si la empresa tiene habilitado el autoservicio, un usuario de la empresa crea el
  token desde el ERP y te lo entrega. El token actúa como ese usuario.
- **Por solicitud**: pídelo al equipo de plataforma de Cuenti, indicando la empresa, el usuario como el que actuará la
  integración, la vigencia y el ritmo de llamadas que necesitas.

**Qué recibes:**

| Qué | Detalle |
|---|---|
| El token | `cit_` + 43 caracteres base64url. **Se muestra una sola vez**: cuenti-auth solo guarda su huella y después solo muestra su prefijo (`cit_AbCd`). Si se pierde, se revoca y se crea otro. |
| Su vigencia | En autoservicio: 1 hora, 30 días o 100 días. Por solicitud: hasta 10 años, o sin vencimiento. |
| Su límite por minuto | En autoservicio: 30 llamadas por minuto. Por solicitud: de 1 a 1000. |
| La URL de la API de Cuenti que vas a llamar | Por ejemplo `https://api.<dominio>`. |

**Cómo guardarlo.** Es un secreto que da acceso a los datos de la empresa: guárdalo en un gestor de secretos o en una
variable de entorno del servidor; nunca en el código, en el repositorio, en un front o en una app móvil, ni en logs.

### Si eres el backend de Cuenti

- Tu API valida con `/validar` (ver [Proteger un backend con `/validar`](backend-validar.md)). El middleware de Cuenti
  para Go, Node.js y Java ya acepta `X-Cuenti-Integracion`: basta con proteger la API con él.
- La URL pública de tu API debe estar entre los orígenes de tu llave de backend. Si no lo está, solicítalo al equipo de
  plataforma de Cuenti.
- Si llamas a `/validar` sin el middleware, reenvía `X-Cuenti-Integracion` tal cual, con `X-Cuenti-Metodo` y `X-Cuenti-Url`
  (obligatorias para esta credencial).

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant I as Sistema del integrador
    participant B as API de Cuenti (middleware)
    participant A as cuenti-auth
    I->>B: GET /pedidos + X-Cuenti-Integracion: cit_...
    B->>A: GET /validar (reenvía el token tal cual)
    alt Token válido y dentro del límite
        A-->>B: 200 tipo "integracion", id_empresa, id_usuario
        B-->>I: 200 respuesta de la API
    else Superó su límite por minuto
        A-->>B: 429 frenada + Retry-After
        B-->>I: 429 + Retry-After
    else Vencido, revocado, desactivado o inválido
        A-->>B: 401 motivo
        B-->>I: 401 motivo
    end
```

- **Cada llamada se valida en cuenti-auth**: el resultado nunca se guarda en caché, porque el límite del token debe ver
  todas las llamadas.
- **Todas las llamadas cuentan para el límite**, desde cualquier IP y sea cual sea su resultado (incluidas las
  rechazadas). Si el integrador llama desde varios servidores, todos comparten el mismo límite.
- El límite admite una ráfaga igual al límite y después una llamada cada `60 / límite` segundos. Con 30 por minuto:
  hasta 30 seguidas y luego una cada 2 segundos.

## Paso a paso

### 1. Llama a la API con el token

```http
GET /pedidos HTTP/1.1
Host: api.<dominio>
X-Cuenti-Integracion: cit_<token>
```

El token va **solo**: sin cookies de Cuenti, sin `Authorization` y sin `X-Autorizacion-Sistema-Interno`. Si la petición
trae otra credencial además del token, se rechaza con `401 ambigua`.

### 2. Respeta el límite

Cuando el token supera su límite por minuto, la API responde:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 20
Content-Type: application/json

{"type":0,"message":"Demasiadas solicitudes"}
```

Espera **al menos** los segundos de `Retry-After` antes de volver a llamar. Las llamadas que hagas durante la espera
también cuentan y alargan el bloqueo.

!!! tip "Diseña para el límite, no contra él"
    Reparte las llamadas en el tiempo (una cola con un ritmo fijo funciona mejor que ráfagas), agrupa lo que puedas en
    menos llamadas y, si el límite no te alcanza, pide uno mayor al equipo de plataforma de Cuenti o a quien te dio el
    token.

### 3. Trata los rechazos sin reintentar

Un `401` no se arregla reintentando. La respuesta de una API protegida con el middleware de Cuenti trae el motivo:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{"type":0,"message":"no autorizado","motivo":"vencida"}
```

| `motivo` | Significa |
|---|---|
| `vencida` | Pasó la vigencia del token. |
| `revocada` | El token fue revocado (por quien lo creó, por Cuenti, o porque se revocó a su usuario o a su empresa). Es permanente. |
| `inactiva` | El token fue desactivado; se puede reactivar. |
| `invalida` | El token no existe, está incompleto o la cabecera vino repetida. |
| `ambigua` | La petición trae otra credencial además del token. |

Registra el motivo, detén el proceso que usa ese token y avisa a quien te lo entregó. Seguir llamando con un token
rechazado consume el límite sin ningún resultado.

### 4. Renueva el token antes de que venza

No hay renovación automática: un token de integración no se refresca, se reemplaza. Antes de que venza:

1. Pide un token nuevo (desde el ERP o al equipo de plataforma de Cuenti). Pueden estar activos los dos a la vez.
2. Cambia el secreto en tu sistema y verifica que las llamadas funcionan con el nuevo.
3. Pide que se revoque el anterior.

Haz lo mismo, sin esperar al vencimiento, si sospechas que el token se filtró.

### 5. Valida el token (backend de Cuenti)

**Con el middleware de Cuenti** (recomendado), no hay nada que programar: reenvía el token a `/validar` y deja en la
petición la identidad:

```json
{"tipo":"integracion","id_empresa":149,"id_usuario":88,
 "integracion":{"id":"caUvdQelY6_Yn8f6","nombre":"Tienda online"}}
```

- La identidad nunca contiene el token; `integracion.id` y `integracion.nombre` sirven para auditar qué integración hizo
  cada cambio.
- El usuario sale **solo** de la identidad (`id_usuario`), nunca de una cabecera o un parámetro que mande el cliente.
  Los guards oficiales de Cuenti, además, sobrescriben `X-Auth-Token-id-usuario` con el `id_usuario` validado.
- No hay `sesion` ni `erp_token`: con un token de integración tu API no puede llamar al ERP en nombre del usuario.
- El veredicto nunca se guarda en caché.
- Un token junto a otra credencial (cookie de Cuenti, `Authorization`, `X-Autorizacion-Sistema-Interno`) se rechaza
  con `401 ambigua`, y un valor mal formado o repetido con `401 invalida`, sin llamar a `/validar`.

**Sin el middleware**, tu API llama a `/validar` en cada petición:

```http
GET /cuenti-auth/validar HTTP/1.1
Host: <auth-host>
X-Cuenti-Backend: cab_<llave>
X-Cuenti-Integracion: cit_<token>
X-Cuenti-Metodo: GET
X-Cuenti-Url: https://api.<dominio>/pedidos
X-Cuenti-Ip-Cliente: 203.0.113.7
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json

{"valido":true,"tipo":"integracion","id_empresa":149,"id_usuario":88,
 "integracion":{"id":"caUvdQelY6_Yn8f6","nombre":"Tienda online"},
 "empresa":{"id_empresa":149},"usuario":{"id_usuario":88},"ttl_s":0}
```

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 20
Content-Type: application/json

{"valido":false,"motivo":"frenada","retry_after_s":20}
```

cuenti-auth comprueba, en este orden: que no haya otra credencial (`401 ambigua`); que el token exista y esté bien
formado (`401 invalida`); el límite por minuto (`429 frenada`); que no esté revocado, vencido ni desactivado
(`401 revocada`, `vencida`, `inactiva`); y que no se haya revocado a su usuario, a su empresa o todo después de crearlo
(`401 revocada`). `ttl_s` es siempre `0`: **no guardes el resultado en caché**. `X-Cuenti-Consumo` se ignora para esta
credencial.

Traduce las respuestas así: `200` → atender con esa identidad; `401` → `401` con el motivo; `429` → `429` con el mismo
`Retry-After`; `403 backend_no_autorizado`, `5xx` o tiempo agotado → `503`.

### Revocación y desactivación

- **Desactivar** un token es reversible (`401 inactiva` mientras tanto). **Revocar** es permanente: un token revocado o
  vencido no se puede reactivar.
- Quien creó el token por autoservicio puede desactivarlo o revocarlo desde el ERP; el equipo de plataforma de Cuenti
  puede hacerlo con cualquiera.
- Si Cuenti revoca a un usuario, a una empresa o todo, cada token de integración alcanzado que existiera en ese momento
  queda **revocado para siempre**. Los tokens creados después no se ven afectados.
- Cerrar todas las sesiones de un usuario (`POST /logout/todas`) **no** afecta a sus tokens de integración.

## Ejemplos

### Integrador: llamar a la API con reintentos

Todos los ejemplos leen el token de la variable de entorno `CUENTI_INTEGRACION`, reintentan `429` y `503` respetando
`Retry-After` (o con espera exponencial si no viene) y no reintentan los `401`.

=== "curl"

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    : "${CUENTI_INTEGRACION:?falta el token}"
    URL="https://api.<dominio>/pedidos"
    TMP=$(mktemp -d); trap 'rm -rf "$TMP"' EXIT

    # Reintenta solo 429 y 503, respetando Retry-After (o 1, 2, 4, 8 s).
    for intento in 1 2 3 4 5; do
      ESTADO=$(curl -s --max-time 15 "$URL" -H "X-Cuenti-Integracion: $CUENTI_INTEGRACION" \
                    -o "$TMP/cuerpo" -D "$TMP/cabeceras" -w '%{http_code}')
      if [[ "$ESTADO" != 429 && "$ESTADO" != 503 ]] || (( intento == 5 )); then break; fi
      ESPERA=$(awk 'tolower($1) == "retry-after:" {print $2 + 0}' "$TMP/cabeceras")
      sleep "${ESPERA:-$(( 2 ** (intento - 1) ))}"
    done

    if [[ "$ESTADO" == 401 ]]; then
      # no reintentar
      echo "token rechazado: $(jq -r '.motivo // .message' "$TMP/cuerpo")" >&2
      exit 1
    fi
    echo "$ESTADO $(cat "$TMP/cuerpo")"
    ```

    !!! note "¿Y `curl --retry`?"
        `curl --retry` respeta `Retry-After`, pero también reintenta `408`, `500`, `502` y `504`. Con un token de
        integración, cada reintento consume el límite; por eso el ejemplo reintenta solo `429` y `503`.

=== "Go"

    ```go
    package main

    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"io"
    	"log"
    	"math/rand/v2"
    	"net/http"
    	"os"
    	"strconv"
    	"strings"
    	"time"
    )

    const maxIntentos = 5

    var cliente = &http.Client{Timeout: 15 * time.Second}

    // espera respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria.
    func espera(retryAfter string, intento int) time.Duration {
    	if seg, err := strconv.Atoi(strings.TrimSpace(retryAfter)); err == nil && seg >= 0 {
    		return time.Duration(seg) * time.Second
    	}
    	base := min(time.Second<<(intento-1), 30*time.Second)
    	return base/2 + time.Duration(rand.Int64N(int64(base/2)))
    }

    // llamar hace la petición con el token de integración; reintenta 429/503 y no reintenta 401.
    func llamar(metodo, url string, cuerpo []byte) (*http.Response, error) {
    	token := os.Getenv("CUENTI_INTEGRACION")
    	for intento := 1; ; intento++ {
    		req, err := http.NewRequest(metodo, url, bytes.NewReader(cuerpo))
    		if err != nil {
    			return nil, err
    		}
    		req.Header.Set("X-Cuenti-Integracion", token)
    		if cuerpo != nil {
    			req.Header.Set("Content-Type", "application/json")
    		}
    		resp, err := cliente.Do(req)
    		if err != nil {
    			return nil, err
    		}
    		if resp.StatusCode == http.StatusUnauthorized {
    			var e struct{ Message, Motivo string }
    			_ = json.NewDecoder(io.LimitReader(resp.Body, 1<<16)).Decode(&e)
    			resp.Body.Close()
    			if e.Motivo == "" {
    				e.Motivo = e.Message
    			}
    			return nil, fmt.Errorf("token rechazado (%s): pide uno nuevo", e.Motivo)
    		}
    		if (resp.StatusCode != http.StatusTooManyRequests && resp.StatusCode != http.StatusServiceUnavailable) || intento == maxIntentos {
    			return resp, nil
    		}
    		io.Copy(io.Discard, resp.Body)
    		resp.Body.Close()
    		time.Sleep(espera(resp.Header.Get("Retry-After"), intento))
    	}
    }

    func main() {
    	resp, err := llamar(http.MethodGet, "https://api.<dominio>/pedidos", nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer resp.Body.Close()
    	cuerpo, _ := io.ReadAll(resp.Body)
    	fmt.Println(resp.StatusCode, string(cuerpo))
    }
    ```

=== "Node.js"

    Node.js 18+, sin dependencias (ESM).

    ```js
    const TOKEN = process.env.CUENTI_INTEGRACION;
    const MAX_INTENTOS = 5;
    const dormir = (ms) => new Promise((r) => setTimeout(r, ms));

    // Respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria.
    function espera(res, intento) {
      const seg = Number.parseInt(res.headers.get('retry-after') ?? '', 10);
      if (Number.isFinite(seg) && seg >= 0) return seg * 1000;
      const base = Math.min(30_000, 1000 * 2 ** (intento - 1));
      return base / 2 + Math.random() * (base / 2);
    }

    // Petición con el token de integración; reintenta 429/503 y no reintenta 401.
    export async function llamar(metodo, url, cuerpo) {
      for (let intento = 1; ; intento++) {
        const res = await fetch(url, {
          method: metodo,
          headers: {
            'X-Cuenti-Integracion': TOKEN,
            ...(cuerpo !== undefined && { 'Content-Type': 'application/json' }),
          },
          body: cuerpo !== undefined ? JSON.stringify(cuerpo) : undefined,
          signal: AbortSignal.timeout(15_000),
        });
        if (res.status === 401) {
          const e = await res.json().catch(() => ({}));
          throw new Error(`token rechazado (${e.motivo ?? e.message ?? 'sin motivo'}): pide uno nuevo`);
        }
        if ((res.status !== 429 && res.status !== 503) || intento === MAX_INTENTOS) return res;
        await res.body?.cancel();
        await dormir(espera(res, intento));
      }
    }

    const res = await llamar('GET', 'https://api.<dominio>/pedidos');
    console.log(res.status, await res.text());
    ```

=== "Java"

    Java 11+ (`java.net.http`), sin dependencias.

    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.time.Duration;
    import java.util.concurrent.ThreadLocalRandom;

    public final class IntegracionCuenti {
        private static final int MAX_INTENTOS = 5;
        private static final HttpClient HTTP = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(5)).build();
        private static final String TOKEN = System.getenv("CUENTI_INTEGRACION");

        // Respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria.
        private static long esperaMs(HttpResponse<?> res, int intento) {
            try {
                return Math.max(0, Long.parseLong(res.headers().firstValue("Retry-After").orElse("").trim())) * 1000;
            } catch (NumberFormatException e) {
                long base = Math.min(30_000, 1000L << (intento - 1));
                return base / 2 + ThreadLocalRandom.current().nextLong(base / 2);
            }
        }

        // Petición con el token de integración; reintenta 429/503 y no reintenta 401.
        public static HttpResponse<String> llamar(String metodo, String url, String cuerpoJson) throws Exception {
            for (int intento = 1; ; intento++) {
                HttpRequest.Builder b = HttpRequest.newBuilder(URI.create(url))
                        .timeout(Duration.ofSeconds(15))
                        .header("X-Cuenti-Integracion", TOKEN);
                if (cuerpoJson != null) {
                    b.header("Content-Type", "application/json");
                }
                HttpResponse<String> res = HTTP.send(b.method(metodo, cuerpoJson == null
                        ? HttpRequest.BodyPublishers.noBody()
                        : HttpRequest.BodyPublishers.ofString(cuerpoJson)).build(), HttpResponse.BodyHandlers.ofString());
                if (res.statusCode() == 401) {
                    throw new IllegalStateException("token rechazado, pide uno nuevo: " + res.body());
                }
                if ((res.statusCode() != 429 && res.statusCode() != 503) || intento == MAX_INTENTOS) {
                    return res;
                }
                Thread.sleep(esperaMs(res, intento));
            }
        }

        public static void main(String[] args) throws Exception {
            HttpResponse<String> res = llamar("GET", "https://api.<dominio>/pedidos", null);
            System.out.println(res.statusCode() + " " + res.body());
        }
    }
    ```

=== "Python"

    Python 3.9+ con `requests`.

    ```python
    import os
    import random
    import time

    import requests

    TOKEN = os.environ["CUENTI_INTEGRACION"]
    MAX_INTENTOS = 5
    sesion = requests.Session()  # reutiliza conexiones


    class TokenRechazado(Exception):
        """El token no sirve (vencido, revocado, desactivado...): no tiene sentido reintentar."""


    def _espera(resp, intento):
        """Respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria."""
        try:
            return max(0, int(resp.headers.get("Retry-After", "")))
        except ValueError:
            base = min(30, 2 ** (intento - 1))
            return base / 2 + random.uniform(0, base / 2)


    def llamar(metodo, url, **kwargs):
        """Petición con el token de integración; reintenta 429/503 y no reintenta 401."""
        for intento in range(1, MAX_INTENTOS + 1):
            resp = sesion.request(metodo, url, headers={"X-Cuenti-Integracion": TOKEN}, timeout=15, **kwargs)
            if resp.status_code == 401:
                try:
                    cuerpo = resp.json()
                except ValueError:
                    cuerpo = {}
                motivo = cuerpo.get("motivo") or cuerpo.get("message") or "sin motivo"
                raise TokenRechazado(f"token rechazado ({motivo}): pide uno nuevo")
            if resp.status_code not in (429, 503) or intento == MAX_INTENTOS:
                return resp
            time.sleep(_espera(resp, intento))


    if __name__ == "__main__":
        r = llamar("GET", "https://api.<dominio>/pedidos")
        print(r.status_code, r.text)
    ```

### Backend de Cuenti: aceptar el token

Protege la API con el middleware de Cuenti y distingue la integración por `tipo`. El código del middleware y su
configuración completa están en
[Proteger un backend con `/validar`](backend-validar.md#middleware-listo-para-copiar).

=== "curl"

    Para probar a mano qué responde `/validar` a un token (lo mismo que hace el middleware en cada petición):

    ```bash
    curl -s -i https://<auth-host>/cuenti-auth/validar \
      -H "X-Cuenti-Backend: $CUENTI_BACKEND_KEY" \
      -H "X-Cuenti-Integracion: $CUENTI_INTEGRACION" \
      -H "X-Cuenti-Metodo: GET" \
      -H "X-Cuenti-Url: https://api.<dominio>/pedidos" \
      -H "X-Cuenti-Ip-Cliente: 203.0.113.7"
    ```

    Cada prueba cuenta para el límite del token.

=== "Go"

    Con el middleware de Go (paquete `cuentiauth`) copiado en tu módulo.

    ```go
    package main

    import (
    	"encoding/json"
    	"log"
    	"net/http"
    	"os"

    	"example.com/pedidos/cuentiauth" // el middleware de Go, copiado a tu módulo
    )

    func main() {
    	guard, err := cuentiauth.New(cuentiauth.Config{
    		ValidarURL:     os.Getenv("CUENTI_AUTH_URL") + "/validar",
    		BackendKey:     os.Getenv("CUENTI_BACKEND_KEY"),
    		PublicOrigin:   "https://api.<dominio>",
    		AllowedOrigins: []string{"https://app.<dominio>"},
    		TrustedProxies: []string{"127.0.0.1"}, // tu proxy inverso; quítalo si no hay
    	})
    	if err != nil {
    		log.Fatal(err)
    	}

    	api := http.NewServeMux()
    	api.HandleFunc("GET /api/pedidos", func(w http.ResponseWriter, r *http.Request) {
    		id, _ := cuentiauth.De(r.Context())
    		resp := map[string]any{"id_empresa": id.IDEmpresa, "pedidos": []any{}}
    		if id.Tipo == "integracion" && id.Integracion != nil {
    			resp["integracion"] = id.Integracion.Nombre // id y nombre; nunca el token
    		}
    		w.Header().Set("Content-Type", "application/json")
    		_ = json.NewEncoder(w).Encode(resp)
    	})

    	http.Handle("/api/", guard.Middleware(api))
    	log.Fatal(http.ListenAndServe(":8080", nil))
    }
    ```

=== "Node.js"

    Con el middleware de Express (`cuenti-auth.js`).

    ```js
    import express from 'express';
    import { cuentiAuth } from './cuenti-auth.js';

    const app = express();

    app.use('/api', cuentiAuth({
      validarUrl: `${process.env.CUENTI_AUTH_URL}/validar`,
      backendKey: process.env.CUENTI_BACKEND_KEY,
      publicOrigin: 'https://api.<dominio>',
      allowedOrigins: ['https://app.<dominio>'],
      trustedProxies: ['127.0.0.1'], // tu proxy inverso; quítalo si no hay
    }));

    app.get('/api/pedidos', (req, res) => {
      const id = req.cuenti; // identidad verificada
      if (id.tipo === 'integracion') {
        // id_empresa, id_usuario, integracion { id, nombre }; nunca el token
        return res.json({ id_empresa: id.id_empresa, integracion: id.integracion.nombre, pedidos: [] });
      }
      return res.json({ id_empresa: id.id_empresa, pedidos: [] }); // cookie, token corto o sistema interno
    });

    app.listen(8080);
    ```

=== "Java"

    Con el filtro de Spring Boot (`CuentiAuthFilter`), que deja la identidad en el atributo `cuenti.identidad` como un
    `JsonNode`.

    ```java
    package com.ejemplo.pedidos.api;

    import com.ejemplo.pedidos.seguridad.CuentiAuthFilter;
    import com.fasterxml.jackson.databind.JsonNode;
    import java.util.LinkedHashMap;
    import java.util.List;
    import java.util.Map;
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RequestAttribute;
    import org.springframework.web.bind.annotation.RestController;

    @RestController
    public class PedidosController {

        @GetMapping("/api/pedidos")
        public Map<String, Object> pedidos(@RequestAttribute(CuentiAuthFilter.ATRIBUTO) JsonNode cuenti) {
            Map<String, Object> resp = new LinkedHashMap<>();
            resp.put("id_empresa", cuenti.path("id_empresa").asLong()); // el tenant sale SOLO de aquí
            if ("integracion".equals(cuenti.path("tipo").asText())) {
                resp.put("integracion", cuenti.path("integracion").path("nombre").asText()); // nunca el token
            }
            resp.put("pedidos", List.of());
            return resp;
        }
    }
    ```

## Errores y casos borde

Lo que ve el integrador (respuestas de una API protegida con el middleware de Cuenti):

| Situación | Respuesta | Qué hacer |
|---|---|---|
| El token vino junto a una cookie de Cuenti, `Authorization` o `X-Autorizacion-Sistema-Interno` | `401 ambigua` | Envía solo `X-Cuenti-Integracion`. |
| Token desconocido, incompleto, con otro formato o cabecera repetida | `401 invalida` | Revisa que se copió completo (`cit_` + 43 caracteres) y que va una sola vez. |
| La cabecera no llegó a la API (o llegó vacía) | `401 sin_credencial` | Revisa que ningún proxy intermedio la elimine. |
| Pasó la vigencia | `401 vencida` | Pide un token nuevo. |
| Token revocado (individualmente, o por revocación de su usuario o su empresa) | `401 revocada` | Pide un token nuevo. |
| Token desactivado | `401 inactiva` | Pide que lo reactiven. |
| La API solo acepta sesiones de un microfront | `401 aud` | Esa API no acepta tokens de integración; usa la que te indique Cuenti. |
| Superó su límite por minuto | `429` + `Retry-After` | Espera lo indicado; si pasa a menudo, reparte las llamadas o pide más límite. |
| cuenti-auth no disponible o la API mal configurada | `503 {"type":0,"message":"Servicio no disponible"}` | Reintenta con espera exponencial; si persiste, avisa a Cuenti. |

Lo que ve el backend de Cuenti en `/validar` (cuerpo `{"valido":false,"motivo":"<motivo>"}`):

| Situación | Respuesta | Qué hacer |
|---|---|---|
| Otra credencial junto al token | `401 ambigua` | Responder `401`. |
| Token desconocido, mal formado o repetido | `401 invalida` | Responder `401`. |
| Límite del token superado | `429 frenada` + `Retry-After` y `retry_after_s` | Responder `429` con el mismo `Retry-After`. |
| Token revocado, vencido o desactivado | `401 revocada` / `vencida` / `inactiva` | Responder `401` con el motivo. |
| Faltan o están mal formadas `X-Cuenti-Metodo` o `X-Cuenti-Url` | `400 solicitud` | Corrige la llamada a `/validar`. |
| La URL de `X-Cuenti-Url` no está entre los orígenes de tu llave, o la llave no es válida | `403 backend_no_autorizado` | Responder `503` y pedir al equipo de plataforma de Cuenti que registre el origen. |
| Falla temporal de cuenti-auth | `503 no_disponible` | Responder `503`; reintentar más tarde. |

En el ERP (autoservicio), una empresa puede tener como mucho 10 tokens de autoservicio activos a la vez; para crear o
reactivar otro, primero hay que desactivar o revocar alguno.

## Limitaciones

- El token actúa siempre como el mismo usuario y la misma empresa; no puede cambiar de empresa.
- No hay caché: cada llamada del integrador es una llamada a `/validar`.
- El token no da acceso al ERP en nombre del usuario (no hay `erp_token`).
- Después de crearlo solo se ve su prefijo; si se pierde, se revoca y se crea otro.
- No se renueva: al vencer, hay que crear otro.
- Un token revocado sigue apareciendo en los listados durante un tiempo, con estado `revocado`.
- Quitar el autoservicio a una empresa no revoca los tokens ya creados; hay que revocarlos uno por uno.
