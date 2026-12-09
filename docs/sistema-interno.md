# Sistema interno (cliente máquina)

Un sistema interno es un backend que trabaja **como sí mismo**, sin un usuario conectado: la nómina, la facturación
recurrente, un proceso nocturno que consulta datos de varias empresas. El sistema tiene su propia llave privada (que
nunca sale de su servidor), pide a cuenti-auth **tokens de 10 minutos por empresa** atados a esa llave (DPoP, RFC 9449)
y los presenta en cada llamada a un backend de Cuenti junto con una prueba de posesión nueva. El backend valida como
con cualquier otra credencial y recibe una identidad `tipo: "sistema"`.

**No lo uses** cuando un servicio actúa en nombre de un usuario conectado (un proxy, el backend de un microfront): ahí
se reenvía la credencial del usuario (su cookie o un [token corto](token-corto-apis.md)) para que el ERP vea a ese
usuario, sus permisos y su auditoría. Para clientes externos de Cuenti que conectan su propio sistema, usa
[integraciones de terceros](integraciones-terceros.md).

## Antes de empezar

**Pide el alta del sistema al equipo de plataforma de Cuenti.** Indica:

- un nombre corto para el sistema (será su `client_id`, por ejemplo `nomina`);
- con qué empresas trabajará (una lista de `id_empresa`, o todas);
- opcional: las redes desde las que llamará (cuenti-auth rechazará las demás) y el usuario técnico del ERP que debe
  figurar como autor de sus operaciones;
- qué backends va a llamar.

Al terminar el alta tienes:

| Qué | Para qué |
|---|---|
| `client_id` | Identifica al sistema en `/token`. Usa siempre el que te confirme el equipo de plataforma (si el nombre ya estaba ocupado, lleva un sufijo). |
| Llave privada EC P-256 en tu servidor | Firma la *client assertion* y las pruebas DPoP. Se guarda en un archivo PEM (PKCS#8) con permisos `600` dentro de un directorio `700`, o en un almacén de llaves. **Nunca** se envía a Cuenti ni a nadie. |
| La URL pública de cuenti-auth | Por ejemplo `https://<auth-host>/cuenti-auth`. Debe usarse **exactamente igual** (esquema, host, prefijo, sin barra final): es el `aud` de la assertion y la `htu` de la prueba de `/token`. |

Además:

- **El backend que vas a llamar** debe validar con `/validar` y reenviar `X-Autorizacion-Sistema-Interno` y `DPoP`. El
  middleware de Cuenti para Go, Node.js y Java ya lo hace (ver [Proteger un backend con `/validar`](backend-validar.md)).
- **El reloj del servidor** debe estar sincronizado (NTP): las pruebas DPoP se aceptan con unos 60 s de desfase y la
  assertion vive como mucho 60 s.

!!! warning "La llave privada es la identidad del sistema"
    Quien tenga la llave puede pedir tokens en nombre del sistema. No la subas al repositorio, no la copies a otros
    servidores y no la escribas en logs. Si sospechas que se filtró, avisa de inmediato al equipo de plataforma de
    Cuenti para revocar el sistema.

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant S as Tu sistema
    participant A as cuenti-auth
    participant B as Backend de Cuenti (middleware)
    Note over S: Alta única con el equipo de plataforma:<br/>client_id + llave privada en tu servidor
    S->>A: POST /token (client assertion + DPoP, id_empresa)
    A-->>S: 200 access_token (10 min, atado a tu llave)
    loop Cada petición
        S->>B: X-Autorizacion-Sistema-Interno + DPoP nueva
        B->>A: GET /validar (reenvía token y prueba)
        A-->>B: 200 tipo "sistema"
        B-->>S: respuesta
    end
    Note over S: 30 s antes de vencer, o ante un 401,<br/>pide otro token (paso 2)
```

- El token es un JWT que solo sirve **con tu llave**: sin una prueba DPoP firmada por ella, no vale nada.
- Hay **un token por empresa**. Un sistema que trabaja con varias empresas guarda un token por cada `id_empresa`.
- Cada petición al backend lleva una **prueba DPoP nueva**: una prueba usada dos veces se rechaza.

## Paso a paso

### 1. Prepara la firma

Todo lo que firma tu sistema es un JWS compacto ES256 (`base64url(encabezado).base64url(carga).base64url(firma)`), con
la firma en formato JOSE: `r || s`, 32 bytes cada uno (no DER). Hay dos tipos de JWT:

**Client assertion** (autentica al sistema en `/token`). Encabezado **sin** `jwk`:

```json
{"alg": "ES256", "typ": "JWT"}
```

```json
{
  "iss": "nomina",
  "sub": "nomina",
  "aud": "https://<auth-host>/cuenti-auth/token",
  "iat": 1796670000,
  "exp": 1796670050,
  "jti": "<aleatorio, único>"
}
```

`iss` y `sub` son tu `client_id`; `exp` como mucho 60 s después de `iat`; `jti` nuevo en cada assertion (una assertion
no se puede reutilizar).

**Prueba DPoP** (demuestra que tienes la llave). Encabezado **con** tu llave pública en `jwk`:

```json
{"typ": "dpop+jwt", "alg": "ES256", "jwk": {"kty": "EC", "crv": "P-256", "x": "<x>", "y": "<y>"}}
```

```json
{
  "jti": "<aleatorio, único>",
  "htm": "GET",
  "htu": "https://api.<dominio>/pedidos",
  "iat": 1796670000,
  "ath": "<base64url(SHA-256(access_token))>"
}
```

- `htm`: el método HTTP de la petición.
- `htu`: la URL de la petición **sin query ni fragmento**.
- `ath`: solo cuando la prueba acompaña a un token (las llamadas al backend); la prueba de `/token` no lleva `ath`.

### 2. Pide un token para una empresa

```http
POST /cuenti-auth/token HTTP/1.1
Host: <auth-host>
Content-Type: application/x-www-form-urlencoded
DPoP: <prueba: htm=POST, htu=https://<auth-host>/cuenti-auth/token, sin ath>

grant_type=client_credentials
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<assertion con aud=https://<auth-host>/cuenti-auth/token>
&id_empresa=149
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json

{"access_token":"<JWT>","token_type":"DPoP","expires_in":600}
```

Guarda el token **en memoria**, uno por empresa, y renuévalo unos 30 s antes de que venza. No pidas un token por cada
llamada: además de lento, `/token` tiene un límite de peticiones (`429 slow_down` con `Retry-After`).

El token es un JWT con `iss`, `sub` (tu `client_id`), `id_empresa`, `id_usuario` (el usuario técnico, si se asignó),
`tipo`, `cnf.jkt` (la huella de tu llave), `jti` y `exp`. No necesitas leerlo; trátalo como opaco.

!!! note "Parámetro `scope`"
    Puedes enviar `scope` con los permisos que pides; si alguno no está concedido al sistema, `/token` responde
    `400 invalid_scope`. En esta versión los scopes son informativos: los backends no los reciben ni los aplican.

### 3. Llama al backend

Cada petición lleva el token y una prueba DPoP **nueva**, para el método y la URL de esa petición:

```http
GET /pedidos HTTP/1.1
Host: api.<dominio>
X-Autorizacion-Sistema-Interno: <access_token>
DPoP: <prueba: htm=GET, htu=https://api.<dominio>/pedidos, ath=base64url(SHA-256(access_token))>
```

El token va en `X-Autorizacion-Sistema-Interno`, **no** en `Authorization`. La `htu` debe ser la URL pública que ve el
backend: si el backend está detrás de un proxy con otra URL pública, firma la URL a la que llamas, no la interna.

El backend (con el middleware de Cuenti) recibe una identidad como esta:

```json
{"tipo":"sistema","sesion":"<hash>","id_empresa":149,"id_usuario":null,"id_sucursal":null,
 "sistema":"nomina","dispositivo":null}
```

`sistema` es tu `client_id`; `id_usuario` es el usuario técnico asignado o `null`.

### 4. Reacciona a las respuestas

| Respuesta del backend | Qué hacer |
|---|---|
| `2xx` | Seguir. |
| `401` | Descartar el token de esa empresa, pedir uno nuevo y reintentar **una sola vez**. Si vuelve `401`, no insistas: lee el `motivo` (ver [Errores](#errores-y-casos-borde)). |
| `429` | Esperar los segundos de `Retry-After` y reintentar con una prueba nueva. |
| `503` | Reintentar con espera exponencial (1 s, 2 s, 4 s...) y una prueba nueva; si trae `Retry-After`, respétalo. |

!!! warning "Cada reintento necesita una prueba DPoP nueva"
    Una prueba ya enviada se rechaza aunque la primera petición haya fallado. Por eso los ejemplos arman la petición
    completa (token, prueba, cuerpo) dentro de la función que se reintenta. Lo mismo vale para la assertion de
    `/token`.

!!! tip "Reintentos de operaciones que modifican datos"
    Un `429` o un `503` del middleware de Cuenti significan que la petición no llegó a tu API, así que reintentarla es seguro. Si tu
    API puede responder `503` por su cuenta después de procesar algo, haz idempotentes los `POST` (por ejemplo, con
    una clave de idempotencia propia) antes de reintentarlos.

### 5. Cambios que hace el equipo de plataforma

Estos cambios no requieren tocar tu sistema, pero lo afectan de inmediato:

- **Empresas permitidas**: si una empresa sale de la lista, `/token` responde `403 empresa` y los tokens ya emitidos
  para ella se rechazan (`401 revocada`).
- **Suspensión**: un sistema suspendido recibe `403 apagado` en `/token` y `401 apagado` en los backends, aun con un
  token vigente.
- **Rotación de la llave**: se coordina con el equipo de plataforma. La llave anterior sigue sirviendo durante 24 horas;
  después, los tokens atados a ella se rechazan con `401 revocada`. Cambia la llave en tu servidor y pide tokens nuevos
  dentro de ese plazo.

## Ejemplos

Los ejemplos hacen lo mismo en cada lenguaje: cargan la llave, piden un token por empresa (en caché hasta 30 s antes de
vencer), firman una prueba nueva por intento, reintentan `429`/`503` respetando `Retry-After` y renuevan el token una
vez ante un `401`.

Variables de entorno comunes:

```sh
export CUENTI_AUTH_URL=https://<auth-host>/cuenti-auth   # exacta, sin barra final
export CUENTI_CLIENT_ID=nomina
export CUENTI_LLAVE=/etc/nomina/llave/privada.pem         # EC P-256, PEM PKCS#8
```

=== "curl"

    Con `bash`, `openssl` 1.1+, `curl`, `jq` y `xxd`. curl no firma: `openssl` produce la firma DER y el script la
    convierte al formato JOSE.

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail

    AUTH_URL="${CUENTI_AUTH_URL:?}"
    CLIENT_ID="${CUENTI_CLIENT_ID:?}"
    LLAVE="${CUENTI_LLAVE:?}"
    EMPRESA=149
    DESTINO="https://api.<dominio>/pedidos"

    TMP=$(mktemp -d); trap 'rm -rf "$TMP"' EXIT

    b64url() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
    nuevo_jti() { openssl rand 16 | b64url; }

    # JWK pública: los últimos 64 bytes de la llave pública en DER son X || Y.
    PUB=$(openssl pkey -in "$LLAVE" -pubout -outform DER | tail -c 64 | xxd -p | tr -d '\n')
    JWK=$(jq -nc --arg x "$(printf '%s' "${PUB:0:64}" | xxd -r -p | b64url)" \
                 --arg y "$(printf '%s' "${PUB:64:64}" | xxd -r -p | b64url)" \
                 '{kty:"EC",crv:"P-256",x:$x,y:$y}')

    # firmar ENCABEZADO CARGA -> JWS ES256. openssl firma en DER; JOSE exige r || s (32 + 32 bytes).
    firmar() {
      local entrada h firma=""
      entrada="$(printf '%s' "$1" | b64url).$(printf '%s' "$2" | b64url)"
      for h in $(printf '%s' "$entrada" | openssl dgst -sha256 -sign "$LLAVE" \
                 | openssl asn1parse -inform DER | awk -F: '/INTEGER/ {print $NF}'); do
        if (( ${#h} > 64 )); then h=${h: -64}; fi
        firma+=$(printf '%64s' "$h" | tr ' ' 0)
      done
      printf '%s.%s' "$entrada" "$(printf '%s' "$firma" | xxd -r -p | b64url)"
    }

    # prueba METODO URL [TOKEN]: prueba DPoP nueva (htu sin query ni fragmento; ath solo con token).
    prueba() {
      local carga
      carga=$(jq -nc --arg jti "$(nuevo_jti)" --arg htm "$1" --arg htu "${2%%[?#]*}" \
                     --argjson iat "$(date +%s)" '{jti:$jti,htm:$htm,htu:$htu,iat:$iat}')
      if [[ -n "${3:-}" ]]; then
        carga=$(jq -c --arg ath "$(printf '%s' "$3" | openssl dgst -sha256 -binary | b64url)" \
                   '. + {ath:$ath}' <<<"$carga")
      fi
      firmar "{\"typ\":\"dpop+jwt\",\"alg\":\"ES256\",\"jwk\":$JWK}" "$carga"
    }

    # assertion AUD: client assertion de 50 s, sin jwk en el encabezado.
    assertion() {
      local ahora; ahora=$(date +%s)
      firmar '{"alg":"ES256","typ":"JWT"}' "$(jq -nc --arg c "$CLIENT_ID" --arg aud "$1" \
        --arg jti "$(nuevo_jti)" --argjson iat "$ahora" --argjson exp $((ahora + 50)) \
        '{iss:$c,sub:$c,aud:$aud,iat:$iat,exp:$exp,jti:$jti}')"
    }

    # con_reintentos FUNCION: la función arma la petición desde cero en cada intento.
    # Reintenta 429/503 respetando Retry-After (o 1, 2, 4, 8 s). Deja $ESTADO y $CUERPO.
    con_reintentos() {
      local intento espera
      for intento in 1 2 3 4 5; do
        ESTADO=$("$@" -s -o "$TMP/cuerpo" -D "$TMP/cabeceras" -w '%{http_code}')
        if [[ "$ESTADO" != 429 && "$ESTADO" != 503 ]] || (( intento == 5 )); then break; fi
        espera=$(awk 'tolower($1) == "retry-after:" {print $2 + 0}' "$TMP/cabeceras")
        sleep "${espera:-$(( 2 ** (intento - 1) ))}"
      done
      CUERPO=$(cat "$TMP/cuerpo")
    }

    pedir_token() {
      local url="$AUTH_URL/token"
      curl --max-time 10 "$url" -H "DPoP: $(prueba POST "$url")" \
        --data-urlencode grant_type=client_credentials \
        --data-urlencode client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer \
        --data-urlencode "client_assertion=$(assertion "$url")" \
        --data-urlencode "id_empresa=$EMPRESA" "$@"
    }

    renovar_token() {
      con_reintentos pedir_token
      if [[ "$ESTADO" != 200 ]]; then echo "/token: $ESTADO $CUERPO" >&2; exit 1; fi
      TOKEN=$(jq -r .access_token <<<"$CUERPO")     # vale 10 minutos: reutilízalo
    }

    llamar() {
      curl --max-time 15 "$DESTINO" -H "X-Autorizacion-Sistema-Interno: $TOKEN" \
        -H "DPoP: $(prueba GET "$DESTINO" "$TOKEN")" "$@"
    }

    renovar_token
    con_reintentos llamar
    if [[ "$ESTADO" == 401 ]]; then          # token vencido o rechazado: uno nuevo y un solo reintento
      renovar_token
      con_reintentos llamar
    fi
    echo "$ESTADO $CUERPO"
    ```

=== "Go"

    Go 1.22+, solo biblioteca estándar.

    ```go
    package main

    import (
    	"bytes"
    	"crypto/ecdsa"
    	"crypto/rand"
    	"crypto/sha256"
    	"crypto/x509"
    	"encoding/base64"
    	"encoding/json"
    	"encoding/pem"
    	"errors"
    	"fmt"
    	"io"
    	"log"
    	mrand "math/rand/v2"
    	"net/http"
    	"net/url"
    	"os"
    	"strconv"
    	"strings"
    	"sync"
    	"time"
    )

    var b64 = base64.RawURLEncoding

    const maxIntentos = 5

    // Sistema es un cliente de sistema interno: un token en caché por empresa.
    type Sistema struct {
    	authURL  string // URL pública exacta de cuenti-auth, sin barra final
    	clientID string
    	llave    *ecdsa.PrivateKey
    	jwk      map[string]string
    	http     *http.Client

    	mu     sync.Mutex
    	tokens map[int64]tokenEnCache
    }

    type tokenEnCache struct {
    	valor string
    	vence time.Time
    }

    func NuevoSistema(authURL, clientID, rutaLlave string) (*Sistema, error) {
    	raw, err := os.ReadFile(rutaLlave)
    	if err != nil {
    		return nil, err
    	}
    	bloque, _ := pem.Decode(raw)
    	if bloque == nil {
    		return nil, errors.New("la llave no está en formato PEM")
    	}
    	k, err := x509.ParsePKCS8PrivateKey(bloque.Bytes)
    	if err != nil {
    		return nil, err
    	}
    	llave, ok := k.(*ecdsa.PrivateKey)
    	if !ok || llave.Curve.Params().Name != "P-256" {
    		return nil, errors.New("se espera una llave EC P-256")
    	}
    	pub, err := llave.PublicKey.ECDH()
    	if err != nil {
    		return nil, err
    	}
    	p := pub.Bytes() // 0x04 || X (32) || Y (32)
    	return &Sistema{
    		authURL:  strings.TrimRight(authURL, "/"),
    		clientID: clientID,
    		llave:    llave,
    		jwk:      map[string]string{"kty": "EC", "crv": "P-256", "x": b64.EncodeToString(p[1:33]), "y": b64.EncodeToString(p[33:])},
    		http:     &http.Client{Timeout: 15 * time.Second},
    		tokens:   map[int64]tokenEnCache{},
    	}, nil
    }

    // firmar devuelve un JWS ES256 compacto con la firma en formato JOSE (r || s).
    func (s *Sistema) firmar(encabezado, carga map[string]any) (string, error) {
    	h, err := json.Marshal(encabezado)
    	if err != nil {
    		return "", err
    	}
    	c, err := json.Marshal(carga)
    	if err != nil {
    		return "", err
    	}
    	entrada := b64.EncodeToString(h) + "." + b64.EncodeToString(c)
    	suma := sha256.Sum256([]byte(entrada))
    	r, sv, err := ecdsa.Sign(rand.Reader, s.llave, suma[:])
    	if err != nil {
    		return "", err
    	}
    	firma := make([]byte, 64)
    	r.FillBytes(firma[:32])
    	sv.FillBytes(firma[32:])
    	return entrada + "." + b64.EncodeToString(firma), nil
    }

    func nuevoJTI() string {
    	b := make([]byte, 16)
    	rand.Read(b)
    	return b64.EncodeToString(b)
    }

    // assertion autentica al sistema ante aud (sin jwk en el encabezado).
    func (s *Sistema) assertion(aud string) (string, error) {
    	ahora := time.Now().Unix()
    	return s.firmar(map[string]any{"alg": "ES256", "typ": "JWT"}, map[string]any{
    		"iss": s.clientID, "sub": s.clientID, "aud": aud, "iat": ahora, "exp": ahora + 50, "jti": nuevoJTI(),
    	})
    }

    // prueba firma una prueba DPoP nueva; ath solo cuando acompaña a un token.
    func (s *Sistema) prueba(metodo, destino, token string) (string, error) {
    	u, err := url.Parse(destino)
    	if err != nil {
    		return "", err
    	}
    	u.RawQuery, u.Fragment, u.RawFragment = "", "", ""
    	carga := map[string]any{"jti": nuevoJTI(), "htm": metodo, "htu": u.String(), "iat": time.Now().Unix()}
    	if token != "" {
    		suma := sha256.Sum256([]byte(token))
    		carga["ath"] = b64.EncodeToString(suma[:])
    	}
    	return s.firmar(map[string]any{"typ": "dpop+jwt", "alg": "ES256", "jwk": s.jwk}, carga)
    }

    // espera respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria.
    func espera(retryAfter string, intento int) time.Duration {
    	if seg, err := strconv.Atoi(strings.TrimSpace(retryAfter)); err == nil && seg >= 0 {
    		return time.Duration(seg) * time.Second
    	}
    	base := min(time.Second<<(intento-1), 30*time.Second)
    	return base/2 + time.Duration(mrand.Int64N(int64(base/2)))
    }

    // conReintentos repite 429/503; armar construye la petición desde cero (prueba nueva) en cada intento.
    func (s *Sistema) conReintentos(armar func() (*http.Request, error)) (*http.Response, error) {
    	for intento := 1; ; intento++ {
    		req, err := armar()
    		if err != nil {
    			return nil, err
    		}
    		resp, err := s.http.Do(req)
    		if err != nil {
    			return nil, err
    		}
    		if (resp.StatusCode != http.StatusTooManyRequests && resp.StatusCode != http.StatusServiceUnavailable) || intento == maxIntentos {
    			return resp, nil
    		}
    		io.Copy(io.Discard, resp.Body)
    		resp.Body.Close()
    		time.Sleep(espera(resp.Header.Get("Retry-After"), intento))
    	}
    }

    // Token devuelve un token vigente para la empresa; lo renueva 30 s antes de que venza.
    func (s *Sistema) Token(idEmpresa int64) (string, error) {
    	s.mu.Lock()
    	t, ok := s.tokens[idEmpresa]
    	s.mu.Unlock()
    	if ok && time.Until(t.vence) > 30*time.Second {
    		return t.valor, nil
    	}
    	urlToken := s.authURL + "/token"
    	resp, err := s.conReintentos(func() (*http.Request, error) {
    		assertion, err := s.assertion(urlToken)
    		if err != nil {
    			return nil, err
    		}
    		prueba, err := s.prueba(http.MethodPost, urlToken, "")
    		if err != nil {
    			return nil, err
    		}
    		form := url.Values{
    			"grant_type":            {"client_credentials"},
    			"client_assertion_type": {"urn:ietf:params:oauth:client-assertion-type:jwt-bearer"},
    			"client_assertion":      {assertion},
    			"id_empresa":            {strconv.FormatInt(idEmpresa, 10)},
    		}
    		req, err := http.NewRequest(http.MethodPost, urlToken, strings.NewReader(form.Encode()))
    		if err != nil {
    			return nil, err
    		}
    		req.Header.Set("Content-Type", "application/x-www-form-urlencoded")
    		req.Header.Set("DPoP", prueba)
    		return req, nil
    	})
    	if err != nil {
    		return "", err
    	}
    	defer resp.Body.Close()
    	var cuerpo struct {
    		AccessToken string `json:"access_token"`
    		ExpiresIn   int    `json:"expires_in"`
    		Error       string `json:"error"`
    	}
    	_ = json.NewDecoder(io.LimitReader(resp.Body, 1<<16)).Decode(&cuerpo)
    	if resp.StatusCode != http.StatusOK || cuerpo.AccessToken == "" {
    		return "", fmt.Errorf("cuenti-auth /token: %d %s", resp.StatusCode, cuerpo.Error)
    	}
    	s.mu.Lock()
    	s.tokens[idEmpresa] = tokenEnCache{cuerpo.AccessToken, time.Now().Add(time.Duration(cuerpo.ExpiresIn) * time.Second)}
    	s.mu.Unlock()
    	return cuerpo.AccessToken, nil
    }

    // Llamar hace una petición al backend como el sistema; ante un 401 renueva el token y reintenta una vez.
    func (s *Sistema) Llamar(metodo, destino string, idEmpresa int64, cuerpo []byte) (*http.Response, error) {
    	for renovado := false; ; renovado = true {
    		resp, err := s.conReintentos(func() (*http.Request, error) {
    			tok, err := s.Token(idEmpresa)
    			if err != nil {
    				return nil, err
    			}
    			prueba, err := s.prueba(metodo, destino, tok)
    			if err != nil {
    				return nil, err
    			}
    			req, err := http.NewRequest(metodo, destino, bytes.NewReader(cuerpo))
    			if err != nil {
    				return nil, err
    			}
    			req.Header.Set("X-Autorizacion-Sistema-Interno", tok)
    			req.Header.Set("DPoP", prueba)
    			if cuerpo != nil {
    				req.Header.Set("Content-Type", "application/json")
    			}
    			return req, nil
    		})
    		if err != nil || resp.StatusCode != http.StatusUnauthorized || renovado {
    			return resp, err
    		}
    		io.Copy(io.Discard, resp.Body)
    		resp.Body.Close()
    		s.mu.Lock()
    		delete(s.tokens, idEmpresa) // token vencido o rechazado: se pide otro
    		s.mu.Unlock()
    	}
    }

    func main() {
    	s, err := NuevoSistema(os.Getenv("CUENTI_AUTH_URL"), os.Getenv("CUENTI_CLIENT_ID"), os.Getenv("CUENTI_LLAVE"))
    	if err != nil {
    		log.Fatal(err)
    	}
    	resp, err := s.Llamar(http.MethodGet, "https://api.<dominio>/pedidos", 149, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer resp.Body.Close()
    	cuerpo, _ := io.ReadAll(resp.Body)
    	fmt.Println(resp.StatusCode, string(cuerpo))
    }
    ```

=== "Node.js"

    Node.js 18+, sin dependencias (ESM: guarda el archivo como `sistema.mjs`).

    ```js
    import { createPrivateKey, createPublicKey, createHash, randomBytes, sign } from 'node:crypto';
    import { readFileSync } from 'node:fs';

    const AUTH_URL = process.env.CUENTI_AUTH_URL.replace(/\/$/, '');   // exacta, sin barra final
    const CLIENT_ID = process.env.CUENTI_CLIENT_ID;
    const llave = createPrivateKey(readFileSync(process.env.CUENTI_LLAVE)); // PEM PKCS#8, EC P-256
    const { kty, crv, x, y } = createPublicKey(llave).export({ format: 'jwk' }); // solo la parte pública
    const MAX_INTENTOS = 5;

    const b64 = (datos) => Buffer.from(datos).toString('base64url');
    const ahora = () => Math.floor(Date.now() / 1000);
    const nuevoJti = () => b64(randomBytes(16));
    const dormir = (ms) => new Promise((r) => setTimeout(r, ms));

    // JWS ES256 compacto; ieee-p1363 da la firma r || s que exige JOSE.
    function firmar(encabezado, carga) {
      const entrada = `${b64(JSON.stringify(encabezado))}.${b64(JSON.stringify(carga))}`;
      const firma = sign('sha256', Buffer.from(entrada), { key: llave, dsaEncoding: 'ieee-p1363' });
      return `${entrada}.${b64(firma)}`;
    }

    // Client assertion: sin jwk en el encabezado.
    const assertion = (aud) => firmar({ alg: 'ES256', typ: 'JWT' },
      { iss: CLIENT_ID, sub: CLIENT_ID, aud, iat: ahora(), exp: ahora() + 50, jti: nuevoJti() });

    // Prueba DPoP nueva: htu sin query ni fragmento; ath solo cuando acompaña a un token.
    function prueba(metodo, destino, token) {
      const u = new URL(destino);
      u.search = '';
      u.hash = '';
      const carga = { jti: nuevoJti(), htm: metodo, htu: u.toString(), iat: ahora() };
      if (token) carga.ath = b64(createHash('sha256').update(token).digest());
      return firmar({ typ: 'dpop+jwt', alg: 'ES256', jwk: { kty, crv, x, y } }, carga);
    }

    // Respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria.
    function espera(res, intento) {
      const seg = Number.parseInt(res.headers.get('retry-after') ?? '', 10);
      if (Number.isFinite(seg) && seg >= 0) return seg * 1000;
      const base = Math.min(30_000, 1000 * 2 ** (intento - 1));
      return base / 2 + Math.random() * (base / 2);
    }

    // hacer() arma la petición desde cero en cada intento (prueba y assertion nuevas).
    async function conReintentos(hacer) {
      for (let intento = 1; ; intento++) {
        const res = await hacer();
        if ((res.status !== 429 && res.status !== 503) || intento === MAX_INTENTOS) return res;
        await res.body?.cancel();
        await dormir(espera(res, intento));
      }
    }

    const tokens = new Map(); // id_empresa -> { valor, vence (ms) }

    // Token vigente para la empresa; se renueva 30 s antes de que venza.
    async function token(idEmpresa) {
      const t = tokens.get(idEmpresa);
      if (t && t.vence - Date.now() > 30_000) return t.valor;
      const url = `${AUTH_URL}/token`;
      const res = await conReintentos(() => fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded', DPoP: prueba('POST', url) },
        body: new URLSearchParams({
          grant_type: 'client_credentials',
          client_assertion_type: 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer',
          client_assertion: assertion(url),
          id_empresa: String(idEmpresa),
        }),
        signal: AbortSignal.timeout(10_000),
      }));
      const cuerpo = await res.json().catch(() => ({}));
      if (res.status !== 200 || !cuerpo.access_token) {
        throw new Error(`cuenti-auth /token: ${res.status} ${cuerpo.error ?? ''}`);
      }
      tokens.set(idEmpresa, { valor: cuerpo.access_token, vence: Date.now() + cuerpo.expires_in * 1000 });
      return cuerpo.access_token;
    }

    // Petición al backend como el sistema; ante un 401 renueva el token y reintenta una vez.
    export async function llamar(metodo, destino, idEmpresa, cuerpo) {
      for (let renovado = false; ; renovado = true) {
        const res = await conReintentos(async () => {
          const tok = await token(idEmpresa);
          return fetch(destino, {
            method: metodo,
            headers: {
              'X-Autorizacion-Sistema-Interno': tok,
              DPoP: prueba(metodo, destino, tok),
              ...(cuerpo !== undefined && { 'Content-Type': 'application/json' }),
            },
            body: cuerpo !== undefined ? JSON.stringify(cuerpo) : undefined,
            signal: AbortSignal.timeout(15_000),
          });
        });
        if (res.status !== 401 || renovado) return res;
        await res.body?.cancel();
        tokens.delete(idEmpresa); // token vencido o rechazado: se pide otro
      }
    }

    const res = await llamar('GET', 'https://api.<dominio>/pedidos', 149);
    console.log(res.status, await res.text());
    ```

=== "Java"

    Java 17+ (`java.net.http`) y Jackson (`com.fasterxml.jackson.core:jackson-databind`). Java no deriva la llave
    pública desde la privada sin librerías extra; genera una vez el PEM público en tu servidor con
    `openssl pkey -in privada.pem -pubout -out publica.pem` y pásalo en `CUENTI_LLAVE_PUBLICA`.

    ```java
    import com.fasterxml.jackson.databind.JsonNode;
    import com.fasterxml.jackson.databind.ObjectMapper;

    import java.math.BigInteger;
    import java.net.URI;
    import java.net.URLEncoder;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.nio.charset.StandardCharsets;
    import java.nio.file.Files;
    import java.nio.file.Path;
    import java.security.KeyFactory;
    import java.security.MessageDigest;
    import java.security.PrivateKey;
    import java.security.SecureRandom;
    import java.security.Signature;
    import java.security.interfaces.ECPublicKey;
    import java.security.spec.PKCS8EncodedKeySpec;
    import java.security.spec.X509EncodedKeySpec;
    import java.time.Duration;
    import java.util.Base64;
    import java.util.LinkedHashMap;
    import java.util.Map;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.concurrent.ThreadLocalRandom;

    public final class SistemaCuenti {
        private static final ObjectMapper JSON = new ObjectMapper();
        private static final Base64.Encoder B64 = Base64.getUrlEncoder().withoutPadding();
        private static final SecureRandom RANDOM = new SecureRandom();
        private static final int MAX_INTENTOS = 5;

        private final String authUrl;   // URL pública exacta de cuenti-auth, sin barra final
        private final String clientId;
        private final PrivateKey llave;
        private final Map<String, Object> jwk = new LinkedHashMap<>();
        private final HttpClient http = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(5)).build();
        private final Map<Long, Token> tokens = new ConcurrentHashMap<>();

        private record Token(String valor, long venceMs) {}

        @FunctionalInterface
        private interface Armar { HttpRequest armar() throws Exception; }

        public SistemaCuenti(String authUrl, String clientId, Path privadaPem, Path publicaPem) throws Exception {
            this.authUrl = authUrl.replaceAll("/+$", "");
            this.clientId = clientId;
            KeyFactory kf = KeyFactory.getInstance("EC");
            this.llave = kf.generatePrivate(new PKCS8EncodedKeySpec(leerPem(privadaPem)));
            ECPublicKey pub = (ECPublicKey) kf.generatePublic(new X509EncodedKeySpec(leerPem(publicaPem)));
            jwk.put("kty", "EC");
            jwk.put("crv", "P-256");
            jwk.put("x", B64.encodeToString(coordenada(pub.getW().getAffineX())));
            jwk.put("y", B64.encodeToString(coordenada(pub.getW().getAffineY())));
        }

        private static byte[] leerPem(Path ruta) throws Exception {
            String b64 = Files.readString(ruta).replaceAll("-----[A-Z ]+-----", "").replaceAll("\\s", "");
            return Base64.getDecoder().decode(b64);
        }

        // Coordenada de exactamente 32 bytes (BigInteger puede traer un byte de signo o venir más corta).
        private static byte[] coordenada(BigInteger v) {
            byte[] b = v.toByteArray(), out = new byte[32];
            int n = Math.min(b.length, 32);
            System.arraycopy(b, b.length - n, out, 32 - n, n);
            return out;
        }

        private static String nuevoJti() {
            byte[] b = new byte[16];
            RANDOM.nextBytes(b);
            return B64.encodeToString(b);
        }

        // JWS ES256 compacto; "inP1363Format" da la firma r || s que exige JOSE.
        private String firmar(Map<String, Object> encabezado, Map<String, Object> carga) throws Exception {
            String entrada = B64.encodeToString(JSON.writeValueAsBytes(encabezado)) + "."
                    + B64.encodeToString(JSON.writeValueAsBytes(carga));
            Signature firma = Signature.getInstance("SHA256withECDSAinP1363Format");
            firma.initSign(llave);
            firma.update(entrada.getBytes(StandardCharsets.US_ASCII));
            return entrada + "." + B64.encodeToString(firma.sign());
        }

        // Client assertion: sin jwk en el encabezado.
        private String assertion(String aud) throws Exception {
            long ahora = System.currentTimeMillis() / 1000;
            Map<String, Object> carga = new LinkedHashMap<>();
            carga.put("iss", clientId);
            carga.put("sub", clientId);
            carga.put("aud", aud);
            carga.put("iat", ahora);
            carga.put("exp", ahora + 50);
            carga.put("jti", nuevoJti());
            return firmar(Map.of("alg", "ES256", "typ", "JWT"), carga);
        }

        // Prueba DPoP nueva: htu sin query ni fragmento; ath solo cuando acompaña a un token.
        private String prueba(String metodo, String destino, String token) throws Exception {
            String htu = destino.split("[?#]", 2)[0];
            Map<String, Object> carga = new LinkedHashMap<>();
            carga.put("jti", nuevoJti());
            carga.put("htm", metodo);
            carga.put("htu", htu);
            carga.put("iat", System.currentTimeMillis() / 1000);
            if (token != null) {
                byte[] h = MessageDigest.getInstance("SHA-256").digest(token.getBytes(StandardCharsets.US_ASCII));
                carga.put("ath", B64.encodeToString(h));
            }
            return firmar(Map.of("typ", "dpop+jwt", "alg", "ES256", "jwk", jwk), carga);
        }

        // Respeta Retry-After (segundos); sin él, espera exponencial con variación aleatoria.
        private static long esperaMs(HttpResponse<?> res, int intento) {
            try {
                return Math.max(0, Long.parseLong(res.headers().firstValue("Retry-After").orElse("").trim())) * 1000;
            } catch (NumberFormatException e) {
                long base = Math.min(30_000, 1000L << (intento - 1));
                return base / 2 + ThreadLocalRandom.current().nextLong(base / 2);
            }
        }

        // armar construye la petición desde cero en cada intento (prueba y assertion nuevas).
        private HttpResponse<String> conReintentos(Armar armar) throws Exception {
            for (int intento = 1; ; intento++) {
                HttpResponse<String> res = http.send(armar.armar(), HttpResponse.BodyHandlers.ofString());
                if ((res.statusCode() != 429 && res.statusCode() != 503) || intento == MAX_INTENTOS) {
                    return res;
                }
                Thread.sleep(esperaMs(res, intento));
            }
        }

        private static String form(Map<String, String> campos) {
            StringBuilder sb = new StringBuilder();
            campos.forEach((k, v) -> sb.append(sb.length() == 0 ? "" : "&").append(k).append('=')
                    .append(URLEncoder.encode(v, StandardCharsets.UTF_8)));
            return sb.toString();
        }

        // Token vigente para la empresa; se renueva 30 s antes de que venza.
        public String token(long idEmpresa) throws Exception {
            Token t = tokens.get(idEmpresa);
            if (t != null && t.venceMs() - System.currentTimeMillis() > 30_000) {
                return t.valor();
            }
            String urlToken = authUrl + "/token";
            HttpResponse<String> res = conReintentos(() -> {
                Map<String, String> campos = new LinkedHashMap<>();
                campos.put("grant_type", "client_credentials");
                campos.put("client_assertion_type", "urn:ietf:params:oauth:client-assertion-type:jwt-bearer");
                campos.put("client_assertion", assertion(urlToken));
                campos.put("id_empresa", Long.toString(idEmpresa));
                return HttpRequest.newBuilder(URI.create(urlToken))
                        .timeout(Duration.ofSeconds(10))
                        .header("Content-Type", "application/x-www-form-urlencoded")
                        .header("DPoP", prueba("POST", urlToken, null))
                        .POST(HttpRequest.BodyPublishers.ofString(form(campos)))
                        .build();
            });
            JsonNode cuerpo;
            try {
                cuerpo = JSON.readTree(res.body());
            } catch (Exception e) {
                cuerpo = JSON.createObjectNode();
            }
            if (res.statusCode() != 200 || !cuerpo.hasNonNull("access_token")) {
                throw new IllegalStateException("cuenti-auth /token: " + res.statusCode() + " " + cuerpo.path("error").asText(""));
            }
            String valor = cuerpo.get("access_token").asText();
            tokens.put(idEmpresa, new Token(valor, System.currentTimeMillis() + cuerpo.get("expires_in").asLong() * 1000));
            return valor;
        }

        // Petición al backend como el sistema; ante un 401 renueva el token y reintenta una vez.
        public HttpResponse<String> llamar(String metodo, String destino, long idEmpresa, String cuerpoJson) throws Exception {
            for (boolean renovado = false; ; renovado = true) {
                HttpResponse<String> res = conReintentos(() -> {
                    String tok = token(idEmpresa);
                    HttpRequest.Builder b = HttpRequest.newBuilder(URI.create(destino))
                            .timeout(Duration.ofSeconds(15))
                            .header("X-Autorizacion-Sistema-Interno", tok)
                            .header("DPoP", prueba(metodo, destino, tok));
                    if (cuerpoJson != null) {
                        b.header("Content-Type", "application/json");
                    }
                    return b.method(metodo, cuerpoJson == null
                            ? HttpRequest.BodyPublishers.noBody()
                            : HttpRequest.BodyPublishers.ofString(cuerpoJson)).build();
                });
                if (res.statusCode() != 401 || renovado) {
                    return res;
                }
                tokens.remove(idEmpresa); // token vencido o rechazado: se pide otro
            }
        }

        public static void main(String[] args) throws Exception {
            SistemaCuenti s = new SistemaCuenti(System.getenv("CUENTI_AUTH_URL"), System.getenv("CUENTI_CLIENT_ID"),
                    Path.of(System.getenv("CUENTI_LLAVE")), Path.of(System.getenv("CUENTI_LLAVE_PUBLICA")));
            HttpResponse<String> res = s.llamar("GET", "https://api.<dominio>/pedidos", 149, null);
            System.out.println(res.statusCode() + " " + res.body());
        }
    }
    ```

??? example "Un proceso nocturno que recorre varias empresas (Node.js)"
    Con la función `llamar` del ejemplo anterior. Cada empresa tiene su propio token en caché; un error en una empresa
    no detiene a las demás.

    ```js
    const EMPRESAS = [149, 150, 151];

    for (const idEmpresa of EMPRESAS) {
      try {
        const res = await llamar('POST', 'https://api.<dominio>/nomina/liquidar', idEmpresa, { periodo: '2026-11' });
        if (!res.ok) {
          const error = await res.json().catch(() => ({}));
          console.error(`empresa ${idEmpresa}: ${res.status} ${error.motivo ?? error.message ?? ''}`);
          continue;
        }
        console.log(`empresa ${idEmpresa}: ok`);
      } catch (e) {
        console.error(`empresa ${idEmpresa}: ${e.message}`); // por ejemplo, /token 403 empresa
      }
    }
    ```

## Errores y casos borde

Respuestas de `/token` (cuerpo `{"error":"<código>"}`):

| Situación | Respuesta | Qué hacer |
|---|---|---|
| Assertion mal firmada, de otra llave, vencida, repetida, con otro `aud` o de un sistema desconocido o revocado | `401 invalid_client` | Revisa que `CUENTI_AUTH_URL` sea exactamente la URL pública (el `aud` es esa URL + `/token`), la llave y el reloj. Si persiste, consulta al equipo de plataforma. |
| Falta la cabecera `DPoP` o viene repetida | `400 invalid_dpop_proof` | Envía exactamente una prueba. |
| Prueba para otro método o URL, con otro `typ`, fuera de la ventana de tiempo, repetida o firmada con una llave que no es la del sistema | `401 invalid_dpop_proof` | Una prueba nueva por petición, `htu` = URL de `/token` exacta, reloj en hora. |
| `id_empresa` ausente, cero, negativo o no numérico; parámetros repetidos; cuerpo sin `Content-Type` | `400 invalid_request` | Corrige el formulario. |
| `grant_type` distinto de `client_credentials` | `400 unsupported_grant_type` | Usa `client_credentials`. |
| `scope` no concedido | `400 invalid_scope` | Quita `scope` o pide el permiso al equipo de plataforma. |
| La empresa no está entre las permitidas | `403 empresa` | Pide al equipo de plataforma que la agregue. |
| La IP desde la que llamas no está autorizada | `403 ip` | Llama desde una red autorizada o pide que se agregue. |
| Sistema suspendido | `403 apagado` | Consulta al equipo de plataforma. |
| Demasiadas peticiones | `429 slow_down` + `Retry-After` | Espera lo indicado; reutiliza el token (dura 10 minutos). |
| Falla temporal de cuenti-auth | `503 temporarily_unavailable` | Reintenta con espera exponencial y una prueba nueva. |

Respuestas del backend protegido con el middleware de Cuenti (cuerpo `{"type":0,"message":"no autorizado","motivo":"<motivo>"}`
en los `401`):

| Situación | Respuesta | Qué hacer |
|---|---|---|
| Prueba repetida, `htu` distinta de la URL que ve el backend, `ath` de otro token o prueba ausente | `401 dpop` | Una prueba nueva por petición; `htu` = URL pública llamada, sin query. |
| Token vencido | `401 vencida` | Pide otro token y reintenta una vez. |
| Token mal formado o enviado en otra cabecera (por ejemplo, `Authorization`) | `401 invalida` | Envíalo en `X-Autorizacion-Sistema-Interno`. |
| La cabecera no llegó al backend | `401 sin_credencial` | Revisa que ningún proxy intermedio la elimine. |
| Sistema revocado, empresa retirada de las permitidas o llave rotada hace más de 24 horas | `401 revocada` | Pide un token nuevo; si persiste, consulta al equipo de plataforma. |
| Sistema suspendido (efecto inmediato, aun con token vigente) | `401 apagado` | Consulta al equipo de plataforma. |
| La IP que reporta el backend no está autorizada para el sistema | `401 ip` | Pide que se autorice también esa red. |
| Demasiadas peticiones del sistema | `429` + `Retry-After` | Espera lo indicado y reintenta con una prueba nueva. |
| cuenti-auth no disponible, o el backend mal configurado | `503 {"type":0,"message":"Servicio no disponible"}` | Reintenta con espera exponencial; si el `503` es permanente, avisa al equipo del backend. |

## Limitaciones

- El sistema no actúa como un usuario: `id_usuario` es el usuario técnico que se le asignó, o `null`.
- Los scopes son informativos en esta versión: los backends no los reciben ni los aplican por ruta.
- Un token sirve para una sola empresa y dura 10 minutos; no se puede extender, solo pedir otro.
- Los backends no guardan en caché el resultado de validar una petición con DPoP: cada llamada se valida en
  cuenti-auth.
- Las redes autorizadas se comparan tanto en `/token` (la IP que ve cuenti-auth) como en cada llamada (la IP que reporta
  el backend): si el sistema llama desde redes distintas, deben estar todas autorizadas.
- Si se pierde la llave privada no hay recuperación: se revoca el sistema y se da de alta de nuevo. El sistema nuevo
  puede recibir otro `client_id` (con un sufijo), así que actualiza tu configuración con el que te confirmen.
