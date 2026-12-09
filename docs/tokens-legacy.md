# Tokens del sistema anterior (`POST /ensureAuthenticated`)

Las APIs que hoy validan sus tokens contra el servicio de validación anterior de Cuenti pueden apuntar a
`POST /ensureAuthenticated` de cuenti-auth sin cambiar nada más: es un **reemplazo directo**. cuenti-auth no valida
los tokens viejos por su cuenta: reenvía cada llamada al servicio anterior y devuelve su respuesta sin cambios. Lo que
agrega es un límite de peticiones y la **revocación**: si Cuenti revoca una empresa (o todo), los tokens viejos de esa
empresa emitidos antes dejan de ser aceptados aunque el servicio anterior los siga dando por buenos.

Úsalo solo para migrar APIs existentes. Las APIs nuevas usan la cookie de sesión, el [token corto](token-corto-apis.md)
y `/validar` (ver [Proteger un backend con `/validar`](backend-validar.md)).

## Antes de empezar

- La URL nueva es `https://<auth-host>/cuenti-auth/ensureAuthenticated`.
- No necesitas llave de backend ni configurar CORS: la llaman servidores, igual que al servicio anterior.
- Los tokens siguen siendo los del sistema anterior: los emite y los verifica ese sistema. Si el servicio anterior no
  responde, cuenti-auth responde `503`.

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant V as Tu API (vieja)
    participant A as cuenti-auth
    participant L as Servicio anterior
    C->>V: petición + Authorization: Bearer <token>
    V->>A: POST /ensureAuthenticated (mismas cabeceras)
    A->>L: reenvía Authorization, x-auth-token-empresa,<br/>x-auth-token-identification-number
    L-->>A: estado + JSON
    alt Aceptado y su empresa fue revocada después de emitirlo
        A-->>V: 401 {"message":"El token no es valido"}
    else Cualquier otro caso
        A-->>V: el estado y el JSON del servicio anterior, sin cambios
    end
    V-->>C: atiende (200) o rechaza
```

- Ningún resultado se guarda en caché: cada llamada llega al servicio anterior.
- cuenti-auth reenvía **solo** `Authorization`, `x-auth-token-empresa`, `x-auth-token-identification-number` y
  `Content-Type`, tal como llegaron (nunca cookies ni otras cabeceras), con cuerpo `{}`.

## Paso a paso

### 1. Cambia la URL

En cada API vieja, cambia solo la URL del validador:

```js
// antes
let url = '<URL del validador anterior>/ensureAuthenticated';
// después
let url = 'https://<auth-host>/cuenti-auth/ensureAuthenticated';
```

### 2. Envía lo mismo que antes

```http
POST /cuenti-auth/ensureAuthenticated HTTP/1.1
Host: <auth-host>
Content-Type: application/json
Authorization: Bearer <token del sistema anterior>
x-auth-token-empresa: 149

{}
```

- `Authorization: Bearer <token>`: el JWT crudo o el paquete en base64 `id|padre|nit|usuario|JWT`, como hasta ahora.
- `x-auth-token-empresa`: la empresa.
- `x-auth-token-identification-number`: opcional, si tu API ya la enviaba.

### 3. Interpreta la respuesta como antes

Aceptado (el cuerpo es el del servicio anterior):

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8

{"mensaje":"Autenticación correcta","user":"ana@example.com","nit_empresa":"900149","id_empresa":149,"uuid":"3f1c0c9e-0000-4000-8000-000000000001"}
```

Rechazado por el servicio anterior (por ejemplo, sin `Authorization`):

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json; charset=utf-8

{"message":"Tu petición no tiene cabecera de autorización"}
```

La regla no cambia: `200` ⇒ autenticado; cualquier otro estado ⇒ rechazar.

### 4. Revocación

Si el servicio anterior acepta un token pero Cuenti revocó su empresa (o todo) **después** de que el token se emitió,
cuenti-auth responde:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{"message":"El token no es valido"}
```

Es el mismo cuerpo que ya usa el servicio anterior para un token inválido, así que tu API no necesita cambios. Para
decidirlo, cuenti-auth toma `id_empresa` de la respuesta del servicio anterior y la fecha de emisión (`iat`) del JWT.
Si el JWT no trae un `iat` legible, se respeta la respuesta del servicio anterior.

### 5. Reintentos y renovación

- **`429`** (`{"message":"Demasiadas peticiones"}` con `Retry-After`): cuenti-auth limita las peticiones antes de
  llamar al servicio anterior. Espera los segundos indicados.
- **`503`** (`{"message":"Servicio no disponible"}`): el servicio anterior no respondió a tiempo, respondió algo
  inesperado o cuenti-auth tuvo una falla temporal. Reintenta con espera exponencial.
- Como un usuario está esperando la respuesta de tu API, limita los reintentos: los ejemplos hacen como mucho 3 intentos
  y no esperan más de 5 s en total; si `Retry-After` pide más, responden de inmediato.
- No reintentes los `401`, `403` ni `500` del servicio anterior: son rechazos del token (`500 {"message":"Token
  expired"}` es un token vencido).
- cuenti-auth no renueva tokens viejos: un token vencido o revocado se reemplaza como hasta ahora, cuando el usuario
  vuelve a iniciar sesión en el sistema anterior.

## Ejemplos

Cada ejemplo copia las tres cabeceras de la petición entrante, llama a `/ensureAuthenticated`, reintenta `429`/`503`
dentro del presupuesto y deja pasar la petición solo con `200`. La URL se toma de la variable de entorno `ENSURE_URL`
(`https://<auth-host>/cuenti-auth/ensureAuthenticated`).

=== "curl"

    ```bash
    #!/usr/bin/env bash
    # Uso: TOKEN=<token del sistema anterior> EMPRESA=149 ./asegurar.sh
    set -euo pipefail
    ENSURE_URL="${ENSURE_URL:?}"
    TMP=$(mktemp -d); trap 'rm -rf "$TMP"' EXIT
    ESPERADO=0

    for intento in 1 2 3; do
      ESTADO=$(curl -s --max-time 8 "$ENSURE_URL" -H "Content-Type: application/json" \
                    -H "Authorization: Bearer ${TOKEN:?}" -H "x-auth-token-empresa: ${EMPRESA:?}" \
                    -d '{}' -o "$TMP/cuerpo" -D "$TMP/cabeceras" -w '%{http_code}')
      if [[ "$ESTADO" != 429 && "$ESTADO" != 503 ]] || (( intento == 3 )); then break; fi
      ESPERA=$(awk 'tolower($1) == "retry-after:" {print $2 + 0}' "$TMP/cabeceras")
      ESPERA=${ESPERA:-$intento}
      if (( ESPERADO + ESPERA > 5 )); then break; fi       # presupuesto agotado: no esperar más
      ESPERADO=$(( ESPERADO + ESPERA )); sleep "$ESPERA"
    done

    echo "$ESTADO $(cat "$TMP/cuerpo")"
    [[ "$ESTADO" == 200 ]]                                   # 200 ⇒ autenticado
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"io"
    	"log"
    	"net/http"
    	"os"
    	"strconv"
    	"strings"
    	"time"
    )

    const (
    	maxIntentos = 3
    	presupuesto = 5 * time.Second // espera total máxima: el usuario está esperando
    )

    var (
    	ensureURL = os.Getenv("ENSURE_URL")
    	cliente   = &http.Client{Timeout: 8 * time.Second}
    	reenviar  = []string{"Authorization", "x-auth-token-empresa", "x-auth-token-identification-number"}
    )

    // espera respeta Retry-After (segundos); sin él, 250 ms, 500 ms...
    func espera(retryAfter string, intento int) time.Duration {
    	if seg, err := strconv.Atoi(strings.TrimSpace(retryAfter)); err == nil && seg >= 0 {
    		return time.Duration(seg) * time.Second
    	}
    	return 250 * time.Millisecond << (intento - 1)
    }

    // asegurarAutenticado devuelve el estado y el cuerpo de /ensureAuthenticated (200 ⇒ autenticado).
    func asegurarAutenticado(ctx context.Context, entrante http.Header) (int, []byte, error) {
    	var esperado time.Duration
    	for intento := 1; ; intento++ {
    		req, err := http.NewRequestWithContext(ctx, http.MethodPost, ensureURL, strings.NewReader("{}"))
    		if err != nil {
    			return 0, nil, err
    		}
    		req.Header.Set("Content-Type", "application/json")
    		for _, n := range reenviar {
    			if v := entrante.Get(n); v != "" {
    				req.Header.Set(n, v)
    			}
    		}
    		resp, err := cliente.Do(req)
    		if err != nil {
    			return 0, nil, err
    		}
    		cuerpo, err := io.ReadAll(io.LimitReader(resp.Body, 1<<16))
    		resp.Body.Close()
    		if err != nil {
    			return 0, nil, err
    		}
    		if (resp.StatusCode == http.StatusTooManyRequests || resp.StatusCode == http.StatusServiceUnavailable) && intento < maxIntentos {
    			if e := espera(resp.Header.Get("Retry-After"), intento); esperado+e <= presupuesto {
    				esperado += e
    				select {
    				case <-time.After(e):
    					continue
    				case <-ctx.Done():
    					return 0, nil, ctx.Err()
    				}
    			}
    		}
    		return resp.StatusCode, cuerpo, nil
    	}
    }

    // exigirAutenticacion deja pasar solo las peticiones con 200; si no, responde lo mismo que el validador.
    func exigirAutenticacion(next http.Handler) http.Handler {
    	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    		estado, cuerpo, err := asegurarAutenticado(r.Context(), r.Header)
    		if err != nil {
    			estado, cuerpo = http.StatusServiceUnavailable, []byte(`{"message":"Servicio no disponible"}`)
    		}
    		if estado != http.StatusOK {
    			w.Header().Set("Content-Type", "application/json; charset=utf-8")
    			w.WriteHeader(estado)
    			_, _ = w.Write(cuerpo)
    			return
    		}
    		next.ServeHTTP(w, r)
    	})
    }

    func main() {
    	api := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    		_, _ = w.Write([]byte(`{"pedidos":[]}`))
    	})
    	http.Handle("/api/", exigirAutenticacion(api))
    	log.Fatal(http.ListenAndServe(":8080", nil))
    }
    ```

=== "Node.js"

    Node.js 18+, sin dependencias (ESM); el middleware sirve para Express.

    ```js
    const ENSURE_URL = process.env.ENSURE_URL;
    const REENVIAR = ['authorization', 'x-auth-token-empresa', 'x-auth-token-identification-number'];
    const MAX_INTENTOS = 3;
    const PRESUPUESTO_MS = 5_000; // espera total máxima: el usuario está esperando
    const dormir = (ms) => new Promise((r) => setTimeout(r, ms));

    // Devuelve { status, cuerpo } de /ensureAuthenticated (200 ⇒ autenticado).
    export async function asegurarAutenticado(cabeceras) {
      const h = { 'Content-Type': 'application/json' };
      for (const n of REENVIAR) if (cabeceras[n]) h[n] = cabeceras[n];
      let esperado = 0;
      for (let intento = 1; ; intento++) {
        const r = await fetch(ENSURE_URL, { method: 'POST', headers: h, body: '{}', signal: AbortSignal.timeout(8_000) });
        if ((r.status === 429 || r.status === 503) && intento < MAX_INTENTOS) {
          const seg = Number.parseInt(r.headers.get('retry-after') ?? '', 10);
          const ms = Number.isFinite(seg) && seg >= 0 ? seg * 1000 : 250 * 2 ** (intento - 1);
          if (esperado + ms <= PRESUPUESTO_MS) {
            await r.body?.cancel();
            esperado += ms;
            await dormir(ms);
            continue;
          }
        }
        return { status: r.status, cuerpo: await r.json().catch(() => ({})) };
      }
    }

    // Middleware: deja pasar solo con 200; si no, responde lo mismo que el validador.
    export async function exigirAutenticacion(req, res, next) {
      try {
        const { status, cuerpo } = await asegurarAutenticado(req.headers);
        if (status === 200) {
          req.autenticado = cuerpo; // user, id_empresa, nit_empresa...
          return next();
        }
        res.status(status).json(cuerpo);
      } catch {
        res.status(503).json({ message: 'Servicio no disponible' });
      }
    }
    ```

=== "Java"

    Java 11+ (`java.net.http`), sin dependencias.

    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.time.Duration;
    import java.util.Map;

    public final class ValidadorLegacy {
        private static final String ENSURE_URL = System.getenv("ENSURE_URL");
        private static final String[] REENVIAR = {"Authorization", "x-auth-token-empresa", "x-auth-token-identification-number"};
        private static final int MAX_INTENTOS = 3;
        private static final long PRESUPUESTO_MS = 5_000; // espera total máxima: el usuario está esperando
        private static final HttpClient HTTP = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(3)).build();

        // cabeceras: las de la petición entrante. Devuelve la respuesta de /ensureAuthenticated (200 ⇒ autenticado).
        public static HttpResponse<String> asegurarAutenticado(Map<String, String> cabeceras) throws Exception {
            long esperado = 0;
            for (int intento = 1; ; intento++) {
                HttpRequest.Builder b = HttpRequest.newBuilder(URI.create(ENSURE_URL))
                        .timeout(Duration.ofSeconds(8))
                        .header("Content-Type", "application/json")
                        .POST(HttpRequest.BodyPublishers.ofString("{}"));
                for (String n : REENVIAR) {
                    String v = cabeceras.get(n);
                    if (v != null && !v.isEmpty()) {
                        b.header(n, v);
                    }
                }
                HttpResponse<String> res = HTTP.send(b.build(), HttpResponse.BodyHandlers.ofString());
                if ((res.statusCode() == 429 || res.statusCode() == 503) && intento < MAX_INTENTOS) {
                    long ms = esperaMs(res, intento);
                    if (esperado + ms <= PRESUPUESTO_MS) {
                        esperado += ms;
                        Thread.sleep(ms);
                        continue;
                    }
                }
                return res;
            }
        }

        // Respeta Retry-After (segundos); sin él, 250 ms, 500 ms...
        private static long esperaMs(HttpResponse<?> res, int intento) {
            try {
                return Math.max(0, Long.parseLong(res.headers().firstValue("Retry-After").orElse("").trim())) * 1000;
            } catch (NumberFormatException e) {
                return 250L << (intento - 1);
            }
        }

        public static void main(String[] args) throws Exception {
            HttpResponse<String> res = asegurarAutenticado(Map.of(
                    "Authorization", "Bearer " + System.getenv("TOKEN"),
                    "x-auth-token-empresa", "149"));
            System.out.println(res.statusCode() + " " + res.body()); // 200 ⇒ autenticado
        }
    }
    ```

    En un filtro de servlet, arma el mapa con `request.getHeader(n)` para cada nombre de `REENVIAR`.

## Errores y casos borde

| Situación | Respuesta | Qué hacer |
|---|---|---|
| El servicio anterior acepta el token | `200` con su JSON | Atender la petición. |
| El servicio anterior rechaza el token | Su estado y su JSON sin cambios (`401 {"message":"El token no es valido"}`, `403 {"message":"Tu petición no tiene cabecera de autorización"}`, `500 {"message":"Token expired"}`...) | Lo mismo que antes de migrar: rechazar. |
| El servicio anterior lo acepta, pero la empresa del token (o todo) fue revocada después de emitirlo | `401 {"message":"El token no es valido"}` | Rechazar; el usuario debe obtener un token nuevo. |
| Demasiadas peticiones | `429 {"message":"Demasiadas peticiones"}` + `Retry-After` | Esperar lo indicado (dentro de tu presupuesto) o responder `503` a tu cliente. |
| El servicio anterior no responde, tarda demasiado o responde algo inesperado; falla temporal de cuenti-auth | `503 {"message":"Servicio no disponible"}` | Reintentar con espera breve; si persiste, rechazar con `503`. |

## Limitaciones

- cuenti-auth no verifica firmas ni vencimientos de los tokens viejos: depende por completo del servicio anterior.
- La revocación solo aplica a empresas y a revocaciones globales; revocar a un usuario no afecta a sus tokens viejos
  (el token viejo no identifica a un usuario de cuenti-auth).
- Sin un `iat` legible en el JWT no se puede aplicar la revocación: vale la respuesta del servicio anterior.
- Cada validación es una llamada al servicio anterior (no hay caché), así que la latencia es la de ese servicio más la
  de cuenti-auth.
- Es una ruta de transición: planea migrar cada API a `/validar`.
