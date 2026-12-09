# Proteger un backend con `/validar`

Tu backend no abre cookies ni verifica tokens. Por cada petición que quiere proteger hace **una** llamada
`GET /validar` a cuenti-auth, reenvía la credencial que recibió (cookie, token corto, token de sistema o token de
integración) junto con su **llave de backend**, y cuenti-auth responde quién es (`200 {"valido":true,...}`) o por
qué no (`401`/`403` con un `motivo`). Úsalo en cualquier API que deba saber quién la llama: la API de un módulo,
el backend de un microfront, una API nueva. Esta página trae un middleware completo, probado y listo para copiar
en Go, Node.js (Express) y Java (Spring).

## Antes de empezar

**1. Pide una llave de backend.** Solicítala al equipo de plataforma de Cuenti. Cada backend tiene la suya. Ten a
mano:

| Dato | Para qué |
|---|---|
| Un nombre (`pedidos`) | aparece en la auditoría |
| Los **orígenes públicos** que sirve tu backend (`https://pedidos.<dominio>`) y los de los fronts que lo llaman con cookie | `/validar` rechaza una URL o un `Origin` fuera de esta lista. Pueden ser exactos o un comodín `https://*.<dominio>`; pide el más estrecho que te sirva |
| Si tu API llama al ERP **en nombre del usuario** | solo entonces la respuesta trae `erp_token` |
| Opcional: las IP fijas de salida de tu backend | la llave solo servirá desde ellas; una llave filtrada no sirve desde otro lado |

Recibes `cab_` + 43 caracteres (47 en total). **Se muestra una sola vez.** Si tu backend es el de una aplicación
registrada ([microfront](microfront.md) o [API de token corto](token-corto-apis.md)), la llave viene con la
aplicación: no pidas otra.

**2. Configura tu proceso.**

```env
CUENTI_AUTH_URL=https://<auth-host>/cuenti-auth   # sin barra final; el middleware agrega /validar
CUENTI_BACKEND_KEY=cab_<llave>                     # de un secreto; nunca en el repositorio ni en un log
```

Copia la llave sin comillas, espacios ni salto de línea, y reinicia el proceso después de cambiarla.

**3. Elige cómo integrarte.** Copia el middleware de [Ejemplos](#ejemplos) (Go, Node.js con Express, Java con
Spring) o pide al equipo de plataforma de Cuenti los guards oficiales (Go `net/http`, Node.js con Express o Hono,
filtro servlet de Java). Ambos siguen las mismas reglas.

## Cómo funciona

```mermaid
sequenceDiagram
    participant N as Navegador o cliente
    participant B as Tu backend (middleware)
    participant A as cuenti-auth
    N->>B: GET /api/pedidos (cookie o token)
    B->>B: CSRF local si viene la cookie
    alt hay un 200 vigente en caché (máx. 15 s)
        B->>B: sirve con la identidad guardada y suma 1 al consumo
    else
        B->>A: GET /validar + X-Cuenti-Backend + credencial + X-Cuenti-Consumo
        A-->>B: 200 {"valido":true,"id_empresa":149,...,"ttl_s":15} (+ X-Cuenti-Set-Cookie)
        B->>B: guarda en caché min(ttl_s, 15) s
    end
    B-->>N: 200 datos de la empresa 149 (+ Set-Cookie si rotó)
```

Reglas que no cambian:

- **La identidad es la de la respuesta.** El tenant (`id_empresa`) y el usuario salen de `/validar`, nunca de un
  parámetro, encabezado o cuerpo que mande el cliente.
- **Falla cerrado.** Si cuenti-auth no responde, responde mal o redirige, tu backend responde `503`. Solo puede
  seguir sirviendo una respuesta `200` que ya tenía en caché y que no ha vencido.
- **Una sola credencial por petición**, en este orden: `Authorization` (`DPoP <token>` o `Bearer cpx_<token>`) >
  `X-Autorizacion-Sistema-Interno` > la cookie de sesión (`__Secure-cuenti_sid`, o `cuenti_sid` en una instalación
  de red local por http) > la cookie de un microfront `__Secure-cuenti_mf_<aud>`. `X-Cuenti-Integracion` viaja
  **sola**: junto a cualquier otra credencial, `401 ambigua`. Cualquier otro `Bearer` no es credencial de
  cuenti-auth y se ignora.

## Paso a paso

### 1. Llama a `/validar`

```text
GET <CUENTI_AUTH_URL>/validar
X-Cuenti-Backend: cab_<llave>                       obligatorio
X-Cuenti-Url: <esquema://host/ruta pública>         sin ?query ni #fragmento; su origen debe estar en tu llave
X-Cuenti-Metodo: <método de la petición>            en mayúsculas (GET, POST...)
X-Cuenti-Ip-Cliente: <IP real del cliente>          la del navegador o el sistema, no la de tu proxy
X-Cuenti-Consumo: <n>                               opcional: peticiones servidas de tu caché para esta credencial
+ copiadas TAL CUAL de la petición recibida, cuando vienen:
  Cookie (solo las de cuenti-auth), Authorization, X-Autorizacion-Sistema-Interno, DPoP,
  X-Cuenti-Integracion, Origin, X-Requested-With
```

`X-Cuenti-Url` es la URL **pública** de la petición (la que ve el navegador), no la interna de tu contenedor. Si un
proxy termina TLS o cambia la ruta, reconstrúyela con tu origen público: si sale `http://` o con otro host, el
origen no coincide (`403 backend_no_autorizado`) y una prueba DPoP no valida.

### 2. Lee la respuesta

```json
{"valido":true,"tipo":"usuario",
 "sesion":"04f62b90683825402006af16a4f4e6f951c045f8895ae8e82b8647d69df1d5a2",
 "id_empresa":149,"id_usuario":88,"id_sucursal":7,
 "sistema":null,"dispositivo":null,"degradada":false,
 "limites":{"defecto":{"max":200,"ventana_s":60},"rutas":[]},
 "ttl_s":15}
```

| Campo | Uso |
|---|---|
| `tipo` | `usuario` (cookie o token corto), `sistema` ([sistema interno](sistema-interno.md)), `integracion` ([token `cit_`](integraciones-terceros.md)) o `caja` (un equipo de caja de Cuenti; trae `dispositivo`) |
| `id_empresa`, `id_usuario`, `id_sucursal` | la identidad verificada. `id_sucursal` puede ser `null` |
| `sesion` | identificador estable de la sesión (un hash, no un secreto): úsalo como clave de tus contadores |
| `sistema`, `dispositivo` | nombre del sistema interno o del equipo, o `null` |
| `erp_token` | solo si tu llave puede llamar al ERP en nombre del usuario. **Nunca** al navegador ni a un log |
| `degradada` | `true` si la sesión se abrió con el ERP caído (ver [Cuando el ERP se cae](erp-caido.md)) |
| `limites` | límite por sesión que puedes aplicar localmente: `defecto` y `rutas` (`metodo`, `prefijo`, `max`, `ventana_s`) |
| `ttl_s` | segundos que puedes guardar esta respuesta en caché (`0` = nunca) |
| `frenada`, `retry_after_s` | la sesión superó su límite global: responde `429` con `Retry-After` |
| `sesion_hija`, `aud`, `empresa`, `usuario`, `extra`, `telefono`, `id_empleado`, `gtm`, `contexto_verificado` | solo en sesiones de [microfront](microfront.md) y [tokens cortos](token-corto-apis.md) |
| `integracion` | `{id, nombre}` del token, solo con `tipo: integracion` |

### 3. Responde según el veredicto

| `/validar` responde | Tu backend responde |
|---|---|
| `200 {"valido":true,...}` | sirve la petición con esa identidad |
| `200` con `"frenada":true` | `429` + `Retry-After: <retry_after_s>` |
| `401 {"valido":false,"motivo":...}` | `401` (el front lleva al login o pide otro token) |
| `403` `csrf` u `origen_no_permitido` | `403` |
| `403 backend_no_autorizado` | `503` + un log de error: tu llave o tu origen están mal configurados |
| `429` (`limite` o `frenada`) | `429` con el mismo `Retry-After` |
| `400`, `5xx`, `3xx`, tiempo agotado | `503`. **Nunca** sigas una redirección de `/validar`: la llave y la credencial saldrían hacia otro host |

### 4. Reenvía la rotación de la cookie

La cookie de sesión rota periódicamente. Cuando rota, `/validar` trae el encabezado `X-Cuenti-Set-Cookie`:
**cópialo como `Set-Cookie`** en tu respuesta al navegador, con cualquier veredicto, también en un `401` (ahí sirve
para borrar la cookie).

```http
HTTP/1.1 200 OK
X-Cuenti-Set-Cookie: __Secure-cuenti_sid=<nuevo>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax
```

!!! warning "Un solo validador por petición"
    Si un servidor reenvía la cookie a otra API y **ambos** validan la misma petición, la cookie rota dos veces y
    el valor viejo, presentado de nuevo, cuenta como reuso: cuenti-auth revoca la sesión completa. Que valide uno
    solo y que el otro devuelva al navegador el `Set-Cookie` que recibió.

### 5. Guarda en caché y reporta el consumo

- **Clave**: SHA-256 de la credencial reenviada + la IP del cliente.
- **`200`**: hasta `min(ttl_s, 15)` segundos. Sin `ttl_s`, o con `ttl_s: 0`, no se guarda.
- **`401`**: 5 segundos.
- **Nunca** guardes ni sirvas de caché: un `5xx`, una petición con `DPoP`, un token corto `cpx_` ni un token de
  integración (`ttl_s: 0`). Cada una de esas peticiones llama a `/validar`.
- **Consumo**: cuenta cuántas peticiones sirviste desde caché para esa credencial y mándalas en
  `X-Cuenti-Consumo` (un entero) en la siguiente llamada. Así cuenti-auth aplica los límites globales aunque uses
  caché. Si la llamada falla, conserva la cuenta para la siguiente.

Por la caché, una revocación (logout, cambio de empresa) tarda como mucho 15 segundos en notarse en tu backend.

### 6. Aplica los límites

- **Global**: si la sesión supera su límite, `/validar` responde `200` con `"frenada":true` y `retry_after_s`.
  Responde `429` con `Retry-After`; si guardas esa respuesta, responde con los segundos **que faltan**.
- **Local (opcional)**: cuenta peticiones por `sesion` contra `limites`. Gana la regla de ruta con el `prefijo`
  más largo; en empate, el `metodo` exacto gana a `*`; si ninguna aplica, `defecto`. Si se supera:
  `429 {"type":0,"message":"Demasiadas solicitudes"}` + `Retry-After`. Sin `limites.defecto` no hay límite local.
  Los valores los define el equipo de plataforma de Cuenti por empresa o por usuario.
- cuenti-auth también limita el ritmo de cada backend: `429 {"valido":false,"motivo":"limite"}` + `Retry-After`.
  Usa caché y respeta `Retry-After`.

### 7. Revisa el CSRF de las cookies

El navegador manda la cookie solo, así que una petición con cookie debe probar que viene de un front de Cuenti:

- `X-Requested-With: cuenti` en **todo** método;
- `Origin` obligatorio en los métodos que escriben (todo menos `GET`, `HEAD` y `OPTIONS`) y, cuando viene, uno de
  los orígenes permitidos.

Tu middleware lo revisa antes de usar la caché (`403 {"type":0,"message":"origen no permitido"}`) y además reenvía
`Origin` y `X-Requested-With` tal cual: las llaves nuevas hacen que `/validar` lo revise también (`403 csrf`,
`403 origen_no_permitido`, o `400 solicitud` si falta `X-Cuenti-Metodo`). Los orígenes de los fronts que llaman con
cookie deben estar **también en tu llave**. Los tokens (`cpx_`, DPoP, sistema, integración) no pasan por esta
revisión: el navegador no los manda solo.

### 8. Usa la IP real del cliente

`X-Cuenti-Ip-Cliente` es la IP del navegador o del sistema. Detrás de un proxy inverso, recorre `X-Forwarded-For`
de derecha a izquierda saltando **solo** las IP exactas de tus proxies (nunca rangos privados enteros); el primer
salto que no es tuyo es el cliente. Si no puedes determinarla, responde `503`: nunca mandes una IP compartida.

## Ejemplos

### Una llamada a `/validar`

=== "curl"

    ```bash
    curl -sS -i "$CUENTI_AUTH_URL/validar" \
      -H "X-Cuenti-Backend: $CUENTI_BACKEND_KEY" \
      -H 'Cookie: __Secure-cuenti_sid=<sid>' \
      -H 'X-Cuenti-Url: https://pedidos.<dominio>/api/pedidos' \
      -H 'X-Cuenti-Metodo: GET' \
      -H 'X-Cuenti-Ip-Cliente: 203.0.113.5' \
      -H 'X-Requested-With: cuenti' \
      -H 'Origin: https://pedidos.<dominio>'
    ```

=== "HTTP"

    ```http
    GET /cuenti-auth/validar HTTP/1.1
    Host: <auth-host>
    X-Cuenti-Backend: cab_<llave>
    Cookie: __Secure-cuenti_sid=<sid>
    X-Cuenti-Url: https://pedidos.<dominio>/api/pedidos
    X-Cuenti-Metodo: GET
    X-Cuenti-Ip-Cliente: 203.0.113.5
    X-Requested-With: cuenti
    Origin: https://pedidos.<dominio>
    ```

    ```http
    HTTP/1.1 200 OK
    Cache-Control: no-store
    Content-Type: application/json; charset=utf-8

    {"valido":true,"tipo":"usuario","sesion":"04f62b90683825402006af16a4f4e6f951c045f8895ae8e82b8647d69df1d5a2","id_empresa":149,"id_usuario":88,"id_sucursal":7,"sistema":null,"dispositivo":null,"degradada":false,"limites":{"defecto":{"max":200,"ventana_s":60},"rutas":[]},"ttl_s":15}
    ```

Variaciones de la misma petición:

| Cambio | Respuesta |
|---|---|
| sin `X-Requested-With` | `403 {"valido":false,"motivo":"csrf"}` |
| `X-Cuenti-Metodo: POST` sin `Origin` | `403 {"valido":false,"motivo":"origen_no_permitido"}` |
| `Origin: https://evil.example` | `403 {"valido":false,"motivo":"origen_no_permitido"}` |
| sin cookie | `401 {"valido":false,"motivo":"sin_credencial"}` |
| cookie inventada | `401 {"valido":false,"motivo":"invalida"}` |
| después de `/logout` | `401 {"valido":false,"motivo":"revocada"}` (o `invalida`) |
| `X-Cuenti-Url` de un origen que no está en la llave | `403 {"valido":false,"motivo":"backend_no_autorizado"}` |
| llave desconocida | `403 {"valido":false,"motivo":"backend_no_autorizado"}` |
| sin `X-Cuenti-Metodo` | `400 {"valido":false,"motivo":"solicitud"}` |
| la cookie rotó | `200` + `X-Cuenti-Set-Cookie: __Secure-cuenti_sid=<nuevo>; Path=/; ...` |

### Middleware listo para copiar

Los tres hacen exactamente lo mismo: eligen una sola credencial, revisan el CSRF de la cookie, reenvían solo las
cookies de cuenti-auth, guardan en caché los `200` (`min(ttl_s, 15)` s) y los `401` (5 s) salvo para DPoP, tokens
cortos e integraciones, reportan `X-Cuenti-Consumo`, copian `X-Cuenti-Set-Cookie` como `Set-Cookie`, convierten
`frenada` y `429` en `429` con `Retry-After`, no siguen redirecciones y fallan cerrado (`503`). Con la opción `aud`
sirven a un [microfront](microfront.md).

Configuración común:

| Opción | Valor |
|---|---|
| URL de `/validar` | `CUENTI_AUTH_URL` + `/validar` |
| Llave | `CUENTI_BACKEND_KEY` |
| Origen público | el origen de **este** backend tal como lo ve el navegador (`https://pedidos.<dominio>`), sin barra final |
| Orígenes permitidos | los fronts que llaman con cookie; deben estar también en tu llave |
| Proxies de confianza | IP exactas de tu proxy inverso; vacío si los clientes llegan directo |
| `aud` | solo microfronts: el nombre de tu aplicación |

=== "Go"

    Paquete `cuentiauth`, solo biblioteca estándar (Go 1.22 o superior). Cópialo como `cuentiauth/cuentiauth.go`:

    ```go
    // Package cuentiauth protege rutas HTTP preguntando a cuenti-auth (GET /validar)
    // quién hace cada petición. Solo biblioteca estándar (Go 1.22 o superior).
    package cuentiauth

    import (
    	"context"
    	"crypto/sha256"
    	"encoding/hex"
    	"encoding/json"
    	"errors"
    	"io"
    	"log/slog"
    	"math"
    	"net"
    	"net/http"
    	"net/netip"
    	"regexp"
    	"strconv"
    	"strings"
    	"sync"
    	"time"
    )

    // Config del middleware. Lee la llave de una variable de entorno o de un gestor de secretos.
    type Config struct {
    	ValidarURL     string   // CUENTI_AUTH_URL + "/validar"
    	BackendKey     string   // CUENTI_BACKEND_KEY (cab_<llave>); nunca en un log
    	PublicOrigin   string   // origen público de ESTE backend, sin barra final: "https://pedidos.<dominio>"
    	AllowedOrigins []string // orígenes de los fronts que llaman con cookie: "https://app.<dominio>"
    	TrustedProxies []string // IP exactas de tu proxy inverso; vacío si no hay proxy
    	Aud            string   // solo microfronts: acepta únicamente la cookie __Secure-cuenti_mf_<Aud>
    }

    // Identidad es la respuesta 200 de /validar. Trátala como de solo lectura.
    type Identidad struct {
    	Tipo        string         `json:"tipo"` // usuario, sistema, caja o integracion
    	Sesion      string         `json:"sesion"`
    	IDEmpresa   int64          `json:"id_empresa"`
    	IDUsuario   *int64         `json:"id_usuario"`
    	IDSucursal  *int64         `json:"id_sucursal"`
    	Sistema     *string        `json:"sistema"`
    	Dispositivo *string        `json:"dispositivo"`
    	ERPToken    string         `json:"erp_token"` // solo si tu llave lo permite; nunca al navegador ni a un log
    	Degradada   bool           `json:"degradada"`
    	SesionHija  bool           `json:"sesion_hija"`
    	Aud         string         `json:"aud"`
    	Empresa     map[string]any `json:"empresa"` // microfront: verificado
    	Usuario     map[string]any `json:"usuario"` // microfront: verificado
    	Extra       map[string]any `json:"extra"`   // microfront: NO verificado, nunca para permisos
    	Telefono    *string        `json:"telefono"`
    	Integracion *struct {
    		ID     string `json:"id"`
    		Nombre string `json:"nombre"`
    	} `json:"integracion"`
    }

    // respuesta es el cuerpo completo de /validar (200, 401, 403 o 429).
    type respuesta struct {
    	Identidad
    	Valido      bool   `json:"valido"`
    	Motivo      string `json:"motivo"`
    	Frenada     bool   `json:"frenada"`
    	RetryAfterS int    `json:"retry_after_s"`
    	TTLS        int    `json:"ttl_s"`
    }

    type ctxKey struct{}

    // De devuelve la identidad que el middleware dejó en el contexto de la petición.
    func De(ctx context.Context) (*Identidad, bool) {
    	id, ok := ctx.Value(ctxKey{}).(*Identidad)
    	return id, ok
    }

    const (
    	maxTTL      = 15 * time.Second // tope de caché de un 200
    	ttlNegativo = 5 * time.Second  // caché de un 401
    	maxEntradas = 10000
    	maxConsumo  = 1_000_000
    )

    var (
    	reBearerCPX  = regexp.MustCompile(`(?i)^bearer\s+cpx_`)
    	reBearerOK   = regexp.MustCompile(`(?i)^bearer +cpx_[A-Za-z0-9_-]{43} *$`)
    	reIntegracOK = regexp.MustCompile(`^cit_[A-Za-z0-9_-]{43}$`)
    )

    type credencial struct {
    	header, valor, prueba string
    	sinCache              bool // DPoP, token corto e integración: cada petición llama a /validar
    }

    type entrada struct {
    	id           *Identidad
    	vence        time.Time
    	frenadaHasta time.Time
    	consumo      int // peticiones servidas desde caché desde la última llamada
    }

    type negativa struct {
    	motivo string
    	vence  time.Time
    }

    // Guard es el middleware. Crea uno por proceso y reúsalo.
    type Guard struct {
    	cfg      Config
    	client   *http.Client
    	origenes map[string]bool
    	proxies  map[netip.Addr]bool
    	mu       sync.Mutex
    	pos      map[string]*entrada
    	neg      map[string]negativa
    }

    // New valida la configuración y crea el middleware.
    func New(cfg Config) (*Guard, error) {
    	if cfg.ValidarURL == "" || cfg.PublicOrigin == "" || !strings.HasPrefix(cfg.BackendKey, "cab_") {
    		return nil, errors.New("cuentiauth: faltan ValidarURL, PublicOrigin o una BackendKey cab_")
    	}
    	g := &Guard{
    		cfg: cfg,
    		client: &http.Client{
    			Timeout: 5 * time.Second,
    			// nunca sigas una redirección: la llave y la credencial saldrían hacia otro host
    			CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
    		},
    		origenes: map[string]bool{},
    		proxies:  map[netip.Addr]bool{},
    		pos:      map[string]*entrada{},
    		neg:      map[string]negativa{},
    	}
    	for _, o := range cfg.AllowedOrigins {
    		g.origenes[o] = true
    	}
    	for _, p := range cfg.TrustedProxies {
    		a, err := netip.ParseAddr(p)
    		if err != nil {
    			return nil, errors.New("cuentiauth: TrustedProxies debe tener IP exactas")
    		}
    		g.proxies[a.Unmap()] = true
    	}
    	return g, nil
    }

    // Middleware protege next: solo llegan peticiones con una identidad válida.
    func (g *Guard) Middleware(next http.Handler) http.Handler {
    	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    		cookies := g.cookiesCuenti(r)
    		cred, motivo := g.credencial(r, cookies)
    		if motivo == "ambigua" { // dos credenciales: no se adivina cuál usar
    			noAutorizado(w, motivo)
    			return
    		}
    		if cookies != "" && !g.csrfOK(r) { // la cookie la manda el navegador solo: exige CSRF
    			escribir(w, http.StatusForbidden, `{"type":0,"message":"origen no permitido"}`)
    			return
    		}
    		if motivo != "" {
    			noAutorizado(w, motivo)
    			return
    		}
    		ip := g.ipCliente(r)
    		if !ip.IsValid() { // sin IP del cliente no hay clave de caché segura: falla cerrado
    			noDisponible(w)
    			return
    		}
    		clave := hashClave(cred, ip)
    		ahora := time.Now()

    		// 1. Caché (nunca para DPoP, token corto ni integración)
    		consumo := 0
    		if !cred.sinCache {
    			g.mu.Lock()
    			if n, ok := g.neg[clave]; ok && ahora.Before(n.vence) {
    				g.mu.Unlock()
    				noAutorizado(w, n.motivo)
    				return
    			}
    			if e, ok := g.pos[clave]; ok {
    				if ahora.Before(e.vence) {
    					if ahora.Before(e.frenadaHasta) {
    						g.mu.Unlock()
    						demasiadas(w, segundos(e.frenadaHasta.Sub(ahora)))
    						return
    					}
    					e.consumo++
    					id := e.id
    					g.mu.Unlock()
    					g.servir(w, r, next, id)
    					return
    				}
    				consumo, e.consumo = e.consumo, 0 // viaja en X-Cuenti-Consumo
    			}
    			g.mu.Unlock()
    		}

    		// 2. Pregunta a cuenti-auth
    		status, hdr, cuerpo, err := g.validar(r, cred, ip, consumo)
    		if err == nil {
    			if sc := hdr.Get("X-Cuenti-Set-Cookie"); sc != "" {
    				w.Header().Add("Set-Cookie", sc) // rotación o borrado de la cookie: va también en un 401
    			}
    		}
    		var v respuesta
    		jsonOK := err == nil && json.Unmarshal(cuerpo, &v) == nil

    		switch {
    		case err != nil:
    			g.devolverConsumo(clave, consumo)
    			noDisponible(w)
    		case status == http.StatusTooManyRequests:
    			g.devolverConsumo(clave, consumo)
    			ra, _ := strconv.Atoi(hdr.Get("Retry-After"))
    			demasiadas(w, ra)
    		case status == http.StatusForbidden && (v.Motivo == "csrf" || v.Motivo == "origen_no_permitido"):
    			escribir(w, http.StatusForbidden, `{"type":0,"message":"origen no permitido"}`)
    		case status == http.StatusForbidden:
    			g.devolverConsumo(clave, consumo)
    			slog.Error("cuenti-auth respondió backend_no_autorizado: revisa CUENTI_BACKEND_KEY y que tu origen público esté registrado en la llave")
    			noDisponible(w)
    		case status == http.StatusUnauthorized && jsonOK && !v.Valido:
    			if !cred.sinCache {
    				g.guardarNegativa(clave, v.Motivo, ahora)
    			}
    			noAutorizado(w, v.Motivo)
    		case status == http.StatusOK && jsonOK && v.Valido && identidadValida(&v):
    			id := v.Identidad
    			ttl := min(time.Duration(v.TTLS)*time.Second, maxTTL)
    			e := &entrada{id: &id, vence: ahora.Add(ttl)}
    			if v.Frenada { // la sesión superó su límite global
    				e.frenadaHasta = ahora.Add(time.Duration(max(1, v.RetryAfterS)) * time.Second)
    				e.vence = minTime(e.vence, e.frenadaHasta)
    			}
    			if !cred.sinCache && ttl > 0 {
    				g.guardar(clave, e, ahora)
    			}
    			if v.Frenada {
    				demasiadas(w, max(1, v.RetryAfterS))
    				return
    			}
    			g.servir(w, r, next, &id)
    		default: // 400, 5xx, 3xx o una respuesta que no se entiende: falla cerrado
    			g.devolverConsumo(clave, consumo)
    			noDisponible(w)
    		}
    	})
    }

    func (g *Guard) servir(w http.ResponseWriter, r *http.Request, next http.Handler, id *Identidad) {
    	if g.cfg.Aud != "" && (!id.SesionHija || id.Aud != g.cfg.Aud) {
    		noAutorizado(w, "aud") // un microfront solo acepta su propia sesión hija
    		return
    	}
    	next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), ctxKey{}, id)))
    }

    func (g *Guard) validar(r *http.Request, c *credencial, ip netip.Addr, consumo int) (int, http.Header, []byte, error) {
    	req, err := http.NewRequestWithContext(r.Context(), http.MethodGet, g.cfg.ValidarURL, nil)
    	if err != nil {
    		return 0, nil, nil, err
    	}
    	h := req.Header
    	h.Set("X-Cuenti-Backend", g.cfg.BackendKey)
    	h.Set(c.header, c.valor)
    	if c.prueba != "" {
    		h.Set("DPoP", c.prueba)
    	}
    	h.Set("X-Cuenti-Metodo", r.Method)
    	h.Set("X-Cuenti-Url", g.cfg.PublicOrigin+r.URL.EscapedPath()) // sin ?query ni #fragmento
    	h.Set("X-Cuenti-Ip-Cliente", ip.String())
    	for _, n := range []string{"Origin", "X-Requested-With"} { // tal como llegaron
    		if v := r.Header.Get(n); v != "" {
    			h.Set(n, v)
    		}
    	}
    	if consumo > 0 {
    		h.Set("X-Cuenti-Consumo", strconv.Itoa(min(consumo, maxConsumo)))
    	}
    	res, err := g.client.Do(req)
    	if err != nil {
    		return 0, nil, nil, err
    	}
    	defer res.Body.Close()
    	cuerpo, err := io.ReadAll(io.LimitReader(res.Body, 1<<20))
    	return res.StatusCode, res.Header, cuerpo, err
    }

    // credencial elige UNA credencial, en el orden de /validar.
    func (g *Guard) credencial(r *http.Request, cookies string) (*credencial, string) {
    	otra, motivo := g.credencialPrincipal(r, cookies)
    	integ := unir(r, "X-Cuenti-Integracion")
    	if integ == "" {
    		return otra, motivo
    	}
    	if otra != nil || motivo != "" {
    		return nil, "ambigua" // el token de integración viaja siempre solo
    	}
    	if !reIntegracOK.MatchString(integ) {
    		return nil, "invalida"
    	}
    	return &credencial{header: "X-Cuenti-Integracion", valor: integ, sinCache: true}, ""
    }

    func (g *Guard) credencialPrincipal(r *http.Request, cookies string) (*credencial, string) {
    	prueba := unir(r, "DPoP")
    	auth := unir(r, "Authorization")
    	switch {
    	case len(auth) > 5 && strings.EqualFold(auth[:5], "dpop "):
    		return &credencial{header: "Authorization", valor: auth, prueba: prueba, sinCache: true}, ""
    	case reBearerCPX.MatchString(auth):
    		if cookies != "" {
    			return nil, "ambigua"
    		}
    		if !reBearerOK.MatchString(auth) {
    			return nil, "invalida"
    		}
    		return &credencial{header: "Authorization", valor: auth, sinCache: true}, ""
    	}
    	if sis := unir(r, "X-Autorizacion-Sistema-Interno"); sis != "" {
    		return &credencial{header: "X-Autorizacion-Sistema-Interno", valor: sis, prueba: prueba, sinCache: prueba != ""}, ""
    	}
    	if cookies != "" {
    		return &credencial{header: "Cookie", valor: cookies}, ""
    	}
    	return nil, "sin_credencial"
    }

    // cookiesCuenti devuelve solo las cookies de cuenti-auth: nunca reenvíes las demás.
    func (g *Guard) cookiesCuenti(r *http.Request) string {
    	var partes []string
    	for _, c := range r.Cookies() {
    		quiere := c.Name == "__Secure-cuenti_sid" || c.Name == "cuenti_sid"
    		if g.cfg.Aud != "" {
    			quiere = c.Name == "__Secure-cuenti_mf_"+g.cfg.Aud
    		}
    		if quiere && c.Value != "" {
    			partes = append(partes, c.Name+"="+c.Value)
    		}
    	}
    	return strings.Join(partes, "; ")
    }

    // csrfOK: X-Requested-With: cuenti siempre; Origin obligatorio si el método escribe y, si viene, permitido.
    func (g *Guard) csrfOK(r *http.Request) bool {
    	xrw := r.Header.Values("X-Requested-With")
    	if len(xrw) != 1 || xrw[0] != "cuenti" {
    		return false
    	}
    	origin := r.Header.Values("Origin")
    	if len(origin) == 0 {
    		return r.Method == http.MethodGet || r.Method == http.MethodHead || r.Method == http.MethodOptions
    	}
    	return len(origin) == 1 && g.origenes[origin[0]]
    }

    // ipCliente: la IP del socket o, detrás de tus proxies, el primer salto de X-Forwarded-For
    // (de derecha a izquierda) que no es uno de ellos.
    func (g *Guard) ipCliente(r *http.Request) netip.Addr {
    	host, _, err := net.SplitHostPort(r.RemoteAddr)
    	if err != nil {
    		return netip.Addr{}
    	}
    	peer, err := netip.ParseAddr(host)
    	if err != nil {
    		return netip.Addr{}
    	}
    	peer = peer.Unmap().WithZone("")
    	if !g.proxies[peer] {
    		return peer
    	}
    	saltos := strings.Split(unir(r, "X-Forwarded-For"), ",")
    	for i := len(saltos) - 1; i >= 0; i-- {
    		a, err := netip.ParseAddr(strings.TrimSpace(saltos[i]))
    		if err != nil {
    			continue
    		}
    		if a = a.Unmap().WithZone(""); !g.proxies[a] {
    			return a
    		}
    	}
    	return peer
    }

    func identidadValida(v *respuesta) bool {
    	if v.IDEmpresa <= 0 {
    		return false
    	}
    	switch v.Tipo {
    	case "usuario":
    		return v.Sesion != "" && v.IDUsuario != nil && *v.IDUsuario > 0
    	case "sistema", "caja":
    		return v.Sesion != ""
    	case "integracion":
    		return v.IDUsuario != nil && *v.IDUsuario > 0 && v.Integracion != nil && v.Integracion.ID != ""
    	}
    	return false
    }

    func (g *Guard) guardar(clave string, e *entrada, ahora time.Time) {
    	g.mu.Lock()
    	defer g.mu.Unlock()
    	if _, ok := g.pos[clave]; !ok && len(g.pos) >= maxEntradas {
    		for k, v := range g.pos {
    			if !ahora.Before(v.vence) {
    				delete(g.pos, k)
    			}
    		}
    		if len(g.pos) >= maxEntradas {
    			return // llena de entradas vigentes: no se guarda (nunca se vacía la de todos)
    		}
    	}
    	g.pos[clave] = e
    }

    func (g *Guard) guardarNegativa(clave, motivo string, ahora time.Time) {
    	g.mu.Lock()
    	defer g.mu.Unlock()
    	delete(g.pos, clave)
    	if _, ok := g.neg[clave]; !ok && len(g.neg) >= maxEntradas {
    		for k, v := range g.neg {
    			if !ahora.Before(v.vence) {
    				delete(g.neg, k)
    			}
    		}
    		if len(g.neg) >= maxEntradas {
    			return
    		}
    	}
    	g.neg[clave] = negativa{motivo: motivo, vence: ahora.Add(ttlNegativo)}
    }

    // devolverConsumo conserva la cuenta si la llamada falló: se manda en la siguiente.
    func (g *Guard) devolverConsumo(clave string, n int) {
    	if n == 0 {
    		return
    	}
    	g.mu.Lock()
    	defer g.mu.Unlock()
    	if e, ok := g.pos[clave]; ok {
    		e.consumo += n
    	}
    }

    func hashClave(c *credencial, ip netip.Addr) string {
    	s := sha256.Sum256([]byte(c.header + "\x00" + c.valor + "\x00" + ip.String()))
    	return hex.EncodeToString(s[:])
    }

    func unir(r *http.Request, nombre string) string {
    	return strings.Join(r.Header.Values(nombre), ", ")
    }

    func segundos(d time.Duration) int { return max(1, int(math.Ceil(d.Seconds()))) }

    func minTime(a, b time.Time) time.Time {
    	if a.Before(b) {
    		return a
    	}
    	return b
    }

    func escribir(w http.ResponseWriter, status int, cuerpo string) {
    	w.Header().Set("Content-Type", "application/json; charset=utf-8")
    	w.WriteHeader(status)
    	_, _ = io.WriteString(w, cuerpo)
    }

    func noAutorizado(w http.ResponseWriter, motivo string) {
    	b, _ := json.Marshal(map[string]any{"type": 0, "message": "no autorizado", "motivo": motivo})
    	escribir(w, http.StatusUnauthorized, string(b))
    }

    func demasiadas(w http.ResponseWriter, segs int) {
    	w.Header().Set("Retry-After", strconv.Itoa(max(1, segs)))
    	escribir(w, http.StatusTooManyRequests, `{"type":0,"message":"Demasiadas solicitudes"}`)
    }

    func noDisponible(w http.ResponseWriter) {
    	escribir(w, http.StatusServiceUnavailable, `{"type":0,"message":"Servicio no disponible"}`)
    }
    ```

    Uso con `net/http`:

    ```go
    package main

    import (
    	"encoding/json"
    	"log"
    	"net/http"
    	"os"

    	"example.com/pedidos/cuentiauth" // el paquete de arriba, copiado a tu módulo
    )

    func main() {
    	guard, err := cuentiauth.New(cuentiauth.Config{
    		ValidarURL:     os.Getenv("CUENTI_AUTH_URL") + "/validar",
    		BackendKey:     os.Getenv("CUENTI_BACKEND_KEY"),
    		PublicOrigin:   "https://pedidos.<dominio>",
    		AllowedOrigins: []string{"https://pedidos.<dominio>"},
    		TrustedProxies: []string{"127.0.0.1"}, // tu proxy inverso; quítalo si no hay
    	})
    	if err != nil {
    		log.Fatal(err)
    	}

    	api := http.NewServeMux()
    	api.HandleFunc("GET /api/pedidos", func(w http.ResponseWriter, r *http.Request) {
    		id, _ := cuentiauth.De(r.Context())
    		// El tenant sale SOLO de la identidad, nunca de un parámetro del cliente.
    		w.Header().Set("Content-Type", "application/json")
    		json.NewEncoder(w).Encode(map[string]any{"id_empresa": id.IDEmpresa, "pedidos": []any{}})
    	})

    	http.Handle("/api/", guard.Middleware(api)) // todo /api/ exige identidad
    	http.HandleFunc("GET /salud", func(w http.ResponseWriter, _ *http.Request) { w.Write([]byte("ok")) })
    	log.Fatal(http.ListenAndServe(":8080", nil))
    }
    ```

=== "Node.js"

    Middleware de Express (4 o 5), ESM y sin dependencias (Node 18 o superior). Cópialo como `cuenti-auth.js`:

    ```js
    // cuenti-auth.js: middleware de Express que pregunta a cuenti-auth (GET /validar) quién hace
    // cada petición. ESM, sin dependencias (Node 18 o superior).
    import { createHash } from 'node:crypto';
    import { isIP } from 'node:net';

    const MAX_TTL_S = 15;           // tope de caché de un 200
    const TTL_NEGATIVO_MS = 5000;   // caché de un 401
    const MAX_ENTRADAS = 10000;
    const MAX_CONSUMO = 1_000_000;
    const BEARER_CPX = /^bearer\s+cpx_/i;
    const BEARER_OK = /^bearer +cpx_[A-Za-z0-9_-]{43} *$/i;
    const INTEGRACION_OK = /^cit_[A-Za-z0-9_-]{43}$/;
    const SEGUROS = new Set(['GET', 'HEAD', 'OPTIONS']);

    /**
     * @param {object} o
     * @param {string} o.validarUrl      CUENTI_AUTH_URL + '/validar'
     * @param {string} o.backendKey      CUENTI_BACKEND_KEY (cab_<llave>); nunca en un log
     * @param {string} o.publicOrigin    origen público de ESTE backend: 'https://pedidos.<dominio>'
     * @param {string[]} [o.allowedOrigins]  orígenes de los fronts que llaman con cookie
     * @param {string[]} [o.trustedProxies]  IP exactas de tu proxy inverso
     * @param {string} [o.aud]           solo microfronts: acepta únicamente __Secure-cuenti_mf_<aud>
     */
    export function cuentiAuth(o) {
      if (!o?.validarUrl || !o.publicOrigin || !String(o.backendKey || '').startsWith('cab_')) {
        throw new Error('cuenti-auth: faltan validarUrl, publicOrigin o una backendKey cab_');
      }
      const origenes = new Set(o.allowedOrigins || []);
      const proxies = new Set((o.trustedProxies || []).map(normIp));
      const pos = new Map(); // clave -> { id, vence, frenadaHasta, consumo }
      const neg = new Map(); // clave -> { motivo, vence }

      return async function cuentiAuthMiddleware(req, res, next) {
        try {
          const cookies = cookiesCuenti(req.headers.cookie, o.aud);
          const { cred, motivo } = credencial(req, cookies);
          if (motivo === 'ambigua') return noAutorizado(res, motivo); // dos credenciales: no se adivina
          if (cookies && !csrfOk(req)) return enviar(res, 403, { type: 0, message: 'origen no permitido' });
          if (motivo) return noAutorizado(res, motivo);
          const ip = ipCliente(req);
          if (!ip) return noDisponible(res); // sin IP del cliente: falla cerrado

          const clave = createHash('sha256').update(`${cred.header}\0${cred.valor}\0${ip}`).digest('hex');
          const ahora = Date.now();

          // 1. Caché (nunca para DPoP, token corto ni integración)
          let consumo = 0;
          if (!cred.sinCache) {
            const n = neg.get(clave);
            if (n && n.vence > ahora) return noAutorizado(res, n.motivo);
            const e = pos.get(clave);
            if (e) {
              if (e.vence > ahora) {
                if (e.frenadaHasta > ahora) return demasiadas(res, (e.frenadaHasta - ahora) / 1000);
                e.consumo += 1;
                return servir(req, res, next, e.id);
              }
              consumo = e.consumo; // viaja en X-Cuenti-Consumo
              e.consumo = 0;
            }
          }
          const devolverConsumo = () => { const e = pos.get(clave); if (e && consumo) e.consumo += consumo; };

          // 2. Pregunta a cuenti-auth
          let r;
          let v = null;
          try {
            r = await fetch(o.validarUrl, {
              headers: cabecerasValidar(req, cred, ip, consumo),
              redirect: 'error', // nunca sigas una redirección: la llave saldría hacia otro host
              signal: AbortSignal.timeout(5000),
            });
            v = await r.json().catch(() => null); // siempre consume el cuerpo
          } catch {
            devolverConsumo();
            return noDisponible(res);
          }
          const setCookie = r.headers.get('x-cuenti-set-cookie');
          if (setCookie) res.append('Set-Cookie', setCookie); // rotación o borrado: va también en un 401

          if (r.status === 429) {
            devolverConsumo();
            return demasiadas(res, Number(r.headers.get('retry-after')) || 1);
          }
          if (r.status === 403 && (v?.motivo === 'csrf' || v?.motivo === 'origen_no_permitido')) {
            return enviar(res, 403, { type: 0, message: 'origen no permitido' });
          }
          if (r.status === 403) {
            devolverConsumo();
            console.error('cuenti-auth respondió backend_no_autorizado: revisa CUENTI_BACKEND_KEY y que tu origen público esté registrado en la llave');
            return noDisponible(res);
          }
          if (r.status === 401 && v && v.valido === false) {
            if (!cred.sinCache) {
              pos.delete(clave);
              guardar(neg, clave, { motivo: v.motivo, vence: ahora + TTL_NEGATIVO_MS }, ahora);
            }
            return noAutorizado(res, v.motivo);
          }
          if (r.status !== 200 || !identidadValida(v)) { // 400, 5xx o respuesta inesperada: falla cerrado
            devolverConsumo();
            return noDisponible(res);
          }

          const { valido, frenada, retry_after_s, ttl_s, limites, ...id } = v;
          const ttl = Math.min(Number(ttl_s) || 0, MAX_TTL_S);
          const e = { id, vence: ahora + ttl * 1000, frenadaHasta: 0, consumo: 0 };
          if (frenada) { // la sesión superó su límite global
            e.frenadaHasta = ahora + Math.max(1, retry_after_s || 1) * 1000;
            e.vence = Math.min(e.vence, e.frenadaHasta);
          }
          if (!cred.sinCache && ttl > 0) guardar(pos, clave, e, ahora);
          if (frenada) return demasiadas(res, Math.max(1, retry_after_s || 1));
          return servir(req, res, next, id);
        } catch (err) {
          return next(err);
        }
      };

      function servir(req, res, next, id) {
        if (o.aud && (id.sesion_hija !== true || id.aud !== o.aud)) {
          return noAutorizado(res, 'aud'); // un microfront solo acepta su propia sesión hija
        }
        req.cuenti = id; // identidad verificada: el tenant sale de aquí
        return next();
      }

      function cabecerasValidar(req, cred, ip, consumo) {
        const ruta = (req.originalUrl || req.url).split(/[?#]/)[0]; // sin ?query ni #fragmento
        const h = {
          'X-Cuenti-Backend': o.backendKey,
          [cred.header]: cred.valor,
          'X-Cuenti-Metodo': req.method,
          'X-Cuenti-Url': o.publicOrigin + ruta,
          'X-Cuenti-Ip-Cliente': ip,
        };
        if (cred.prueba) h.DPoP = cred.prueba;
        if (req.headers.origin) h.Origin = req.headers.origin;                       // tal como llegaron
        if (req.headers['x-requested-with']) h['X-Requested-With'] = req.headers['x-requested-with'];
        if (consumo > 0) h['X-Cuenti-Consumo'] = String(Math.min(consumo, MAX_CONSUMO));
        return h;
      }

      // Elige UNA credencial, en el orden de /validar.
      function credencial(req, cookies) {
        const principal = credencialPrincipal(req, cookies);
        const integ = cabecera(req, 'x-cuenti-integracion');
        if (!integ) return principal;
        if (principal.cred || principal.motivo !== 'sin_credencial') return { motivo: 'ambigua' };
        if (!INTEGRACION_OK.test(integ)) return { motivo: 'invalida' };
        return { cred: { header: 'X-Cuenti-Integracion', valor: integ, sinCache: true } };
      }

      function credencialPrincipal(req, cookies) {
        const prueba = cabecera(req, 'dpop');
        const auth = cabecera(req, 'authorization');
        if (/^dpop /i.test(auth)) return { cred: { header: 'Authorization', valor: auth, prueba, sinCache: true } };
        if (BEARER_CPX.test(auth)) {
          if (cookies) return { motivo: 'ambigua' };
          if (!BEARER_OK.test(auth)) return { motivo: 'invalida' };
          return { cred: { header: 'Authorization', valor: auth, sinCache: true } };
        }
        const sis = cabecera(req, 'x-autorizacion-sistema-interno');
        if (sis) return { cred: { header: 'X-Autorizacion-Sistema-Interno', valor: sis, prueba, sinCache: Boolean(prueba) } };
        if (cookies) return { cred: { header: 'Cookie', valor: cookies } };
        return { motivo: 'sin_credencial' };
      }

      // X-Requested-With: cuenti siempre; Origin obligatorio si el método escribe y, si viene, permitido.
      function csrfOk(req) {
        if (req.headers['x-requested-with'] !== 'cuenti') return false;
        const origin = req.headers.origin;
        if (!origin) return SEGUROS.has(req.method);
        return origenes.has(origin);
      }

      // La IP del socket o, detrás de tus proxies, el primer salto de X-Forwarded-For
      // (de derecha a izquierda) que no es uno de ellos.
      function ipCliente(req) {
        const peer = normIp(req.socket?.remoteAddress);
        if (!isIP(peer)) return '';
        if (!proxies.has(peer)) return peer;
        const saltos = cabecera(req, 'x-forwarded-for').split(',').map(normIp).filter((h) => isIP(h));
        for (let i = saltos.length - 1; i >= 0; i -= 1) if (!proxies.has(saltos[i])) return saltos[i];
        return peer;
      }
    }

    // Solo las cookies de cuenti-auth: nunca reenvíes las demás.
    function cookiesCuenti(header, aud) {
      if (!header) return '';
      const partes = [];
      for (const par of header.split(';')) {
        const i = par.indexOf('=');
        if (i < 0) continue;
        const nombre = par.slice(0, i).trim();
        const valor = par.slice(i + 1).trim();
        const quiere = aud ? nombre === `__Secure-cuenti_mf_${aud}` : nombre === '__Secure-cuenti_sid' || nombre === 'cuenti_sid';
        if (quiere && valor) partes.push(`${nombre}=${valor}`);
      }
      return partes.join('; ');
    }

    function identidadValida(v) {
      if (!v || v.valido !== true || !(v.id_empresa > 0)) return false;
      if (v.tipo === 'usuario') return Boolean(v.sesion) && v.id_usuario > 0;
      if (v.tipo === 'sistema' || v.tipo === 'caja') return Boolean(v.sesion);
      if (v.tipo === 'integracion') return v.id_usuario > 0 && Boolean(v.integracion?.id);
      return false;
    }

    // Guarda sin pasar del tope: borra solo entradas vencidas; si sigue llena, no guarda.
    function guardar(mapa, clave, valor, ahora) {
      if (!mapa.has(clave) && mapa.size >= MAX_ENTRADAS) {
        for (const [k, e] of mapa) if (e.vence <= ahora) mapa.delete(k);
        if (mapa.size >= MAX_ENTRADAS) return;
      }
      mapa.set(clave, valor);
    }

    function cabecera(req, nombre) {
      const v = req.headers[nombre];
      return Array.isArray(v) ? v.join(', ') : v || '';
    }

    function normIp(ip) {
      const v = String(ip || '').trim();
      return v.startsWith('::ffff:') && v.includes('.') ? v.slice(7) : v;
    }

    function enviar(res, status, cuerpo) {
      res.status(status).type('application/json').send(JSON.stringify(cuerpo));
    }
    function noAutorizado(res, motivo) {
      enviar(res, 401, { type: 0, message: 'no autorizado', motivo });
    }
    function demasiadas(res, segundos) {
      res.set('Retry-After', String(Math.max(1, Math.ceil(segundos))));
      enviar(res, 429, { type: 0, message: 'Demasiadas solicitudes' });
    }
    function noDisponible(res) {
      enviar(res, 503, { type: 0, message: 'Servicio no disponible' });
    }
    ```

    Uso:

    ```js
    import express from 'express';
    import { cuentiAuth } from './cuenti-auth.js';

    const app = express();

    app.use('/api', cuentiAuth({
      validarUrl: `${process.env.CUENTI_AUTH_URL}/validar`,
      backendKey: process.env.CUENTI_BACKEND_KEY,
      publicOrigin: 'https://pedidos.<dominio>',
      allowedOrigins: ['https://pedidos.<dominio>'],
      trustedProxies: ['127.0.0.1'], // tu proxy inverso; quítalo si no hay
    }));

    app.get('/api/pedidos', (req, res) => {
      const { id_empresa, id_usuario } = req.cuenti; // identidad verificada: el tenant sale de aquí
      res.json({ id_empresa, id_usuario, pedidos: [] });
    });

    app.get('/salud', (req, res) => res.send('ok')); // fuera de /api: público

    app.listen(8080);
    ```

=== "Java"

    Filtro de Spring Boot 3 (Java 17 o superior) con `java.net.http.HttpClient` y Jackson, que ya trae Spring
    Web. La identidad queda en el atributo `cuenti.identidad` como un `JsonNode`:

    ```java
    package com.ejemplo.pedidos.seguridad;

    import com.fasterxml.jackson.databind.JsonNode;
    import com.fasterxml.jackson.databind.ObjectMapper;
    import com.fasterxml.jackson.databind.node.ObjectNode;
    import jakarta.servlet.FilterChain;
    import jakarta.servlet.ServletException;
    import jakarta.servlet.http.HttpServletRequest;
    import jakarta.servlet.http.HttpServletResponse;
    import java.io.IOException;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.nio.charset.StandardCharsets;
    import java.security.MessageDigest;
    import java.security.NoSuchAlgorithmException;
    import java.time.Duration;
    import java.util.ArrayList;
    import java.util.Collections;
    import java.util.HashMap;
    import java.util.HexFormat;
    import java.util.List;
    import java.util.Map;
    import java.util.Set;
    import java.util.regex.Pattern;
    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;
    import org.springframework.web.filter.OncePerRequestFilter;

    /**
     * Pregunta a cuenti-auth (GET /validar) quién hace cada petición. La identidad verificada queda en el
     * atributo {@value #ATRIBUTO} como un JsonNode. Spring Boot 3 (Java 17 o superior).
     */
    public class CuentiAuthFilter extends OncePerRequestFilter {

        public static final String ATRIBUTO = "cuenti.identidad";

        private static final Logger LOG = LoggerFactory.getLogger(CuentiAuthFilter.class);
        private static final long MAX_TTL_MS = 15_000;      // tope de caché de un 200
        private static final long TTL_NEGATIVO_MS = 5_000;  // caché de un 401
        private static final int MAX_ENTRADAS = 10_000;
        private static final int MAX_CONSUMO = 1_000_000;
        private static final Pattern BEARER_CPX = Pattern.compile("(?i)^bearer\\s+cpx_.*");
        private static final Pattern BEARER_OK = Pattern.compile("(?i)^bearer +cpx_[A-Za-z0-9_-]{43} *$");
        private static final Pattern INTEGRACION_OK = Pattern.compile("^cit_[A-Za-z0-9_-]{43}$");
        private static final Pattern IP = Pattern.compile("^(\\d{1,3}(\\.\\d{1,3}){3}|[0-9A-Fa-f:]*:[0-9A-Fa-f:.]*)$");
        private static final Set<String> SEGUROS = Set.of("GET", "HEAD", "OPTIONS");

        private record Credencial(String header, String valor, String prueba, boolean sinCache) {}

        private static final class Entrada {
            JsonNode id;
            long vence;
            long frenadaHasta;
            int consumo; // peticiones servidas desde caché desde la última llamada
        }

        private record Negativa(String motivo, long vence) {}

        private final String validarUrl;
        private final String backendKey;
        private final String publicOrigin;
        private final Set<String> allowedOrigins;
        private final Set<String> trustedProxies;
        private final String aud;
        private final ObjectMapper mapper = new ObjectMapper();
        private final HttpClient http = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(5))
                .followRedirects(HttpClient.Redirect.NEVER) // la llave nunca sale hacia otro host
                .build();
        private final Map<String, Entrada> pos = new HashMap<>();
        private final Map<String, Negativa> neg = new HashMap<>();

        /**
         * @param validarUrl     CUENTI_AUTH_URL + "/validar"
         * @param backendKey     CUENTI_BACKEND_KEY (cab_&lt;llave&gt;); nunca en un log
         * @param publicOrigin   origen público de ESTE backend: "https://pedidos.&lt;dominio&gt;"
         * @param allowedOrigins orígenes de los fronts que llaman con cookie
         * @param trustedProxies IP exactas de tu proxy inverso (vacío si no hay)
         * @param aud            solo microfronts: acepta únicamente __Secure-cuenti_mf_&lt;aud&gt;; si no, null
         */
        public CuentiAuthFilter(String validarUrl, String backendKey, String publicOrigin,
                                Set<String> allowedOrigins, Set<String> trustedProxies, String aud) {
            if (validarUrl == null || publicOrigin == null || backendKey == null || !backendKey.startsWith("cab_")) {
                throw new IllegalArgumentException("cuenti-auth: faltan validarUrl, publicOrigin o una backendKey cab_");
            }
            this.validarUrl = validarUrl;
            this.backendKey = backendKey;
            this.publicOrigin = publicOrigin;
            this.allowedOrigins = Set.copyOf(allowedOrigins);
            this.trustedProxies = Set.copyOf(trustedProxies);
            this.aud = aud;
        }

        /** El preflight de CORS no lleva credenciales: lo responde la configuración CORS de Spring. */
        @Override
        protected boolean shouldNotFilter(HttpServletRequest req) {
            return "OPTIONS".equals(req.getMethod()) && req.getHeader("Origin") != null
                    && req.getHeader("Access-Control-Request-Method") != null;
        }

        @Override
        protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
                throws ServletException, IOException {
            String cookies = cookiesCuenti(req.getHeader("Cookie"));
            Object[] sel = credencial(req, cookies); // {Credencial o null, motivo o null}
            Credencial cred = (Credencial) sel[0];
            String motivo = (String) sel[1];
            if ("ambigua".equals(motivo)) { // dos credenciales: no se adivina cuál usar
                noAutorizado(res, motivo);
                return;
            }
            if (!cookies.isEmpty() && !csrfOk(req)) {
                enviar(res, 403, "{\"type\":0,\"message\":\"origen no permitido\"}");
                return;
            }
            if (motivo != null) {
                noAutorizado(res, motivo);
                return;
            }
            String ip = ipCliente(req);
            if (ip == null) { // sin IP del cliente: falla cerrado
                noDisponible(res);
                return;
            }
            String clave = sha256(cred.header() + "\0" + cred.valor() + "\0" + ip);
            long ahora = System.currentTimeMillis();

            // 1. Caché (nunca para DPoP, token corto ni integración)
            int consumo = 0;
            if (!cred.sinCache()) {
                JsonNode enCache = null;
                long frenadaHasta = 0;
                synchronized (this) {
                    Negativa n = neg.get(clave);
                    if (n != null && n.vence() > ahora) {
                        motivo = n.motivo();
                    } else {
                        Entrada e = pos.get(clave);
                        if (e != null && e.vence > ahora) {
                            if (e.frenadaHasta > ahora) {
                                frenadaHasta = e.frenadaHasta;
                            } else {
                                e.consumo++;
                                enCache = e.id;
                            }
                        } else if (e != null) {
                            consumo = e.consumo; // viaja en X-Cuenti-Consumo
                            e.consumo = 0;
                        }
                    }
                }
                if (motivo != null) {
                    noAutorizado(res, motivo);
                    return;
                }
                if (frenadaHasta > 0) {
                    demasiadas(res, (frenadaHasta - ahora + 999) / 1000);
                    return;
                }
                if (enCache != null) {
                    servir(req, res, chain, enCache);
                    return;
                }
            }

            // 2. Pregunta a cuenti-auth
            HttpResponse<byte[]> r;
            try {
                r = http.send(peticionValidar(req, cred, ip, consumo), HttpResponse.BodyHandlers.ofByteArray());
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                devolverConsumo(clave, consumo);
                noDisponible(res);
                return;
            } catch (IOException | IllegalArgumentException ex) {
                devolverConsumo(clave, consumo);
                noDisponible(res);
                return;
            }
            r.headers().firstValue("X-Cuenti-Set-Cookie")
                    .ifPresent(sc -> res.addHeader("Set-Cookie", sc)); // rotación o borrado: va también en un 401
            JsonNode v = leer(r.body());
            int status = r.statusCode();
            String motivoValidar = v == null ? "" : v.path("motivo").asText("");

            if (status == 429) {
                devolverConsumo(clave, consumo);
                long ra = 1;
                try {
                    ra = r.headers().firstValueAsLong("Retry-After").orElse(1);
                } catch (NumberFormatException ignorada) {
                    // se queda en 1 s
                }
                demasiadas(res, ra);
            } else if (status == 403 && ("csrf".equals(motivoValidar) || "origen_no_permitido".equals(motivoValidar))) {
                enviar(res, 403, "{\"type\":0,\"message\":\"origen no permitido\"}");
            } else if (status == 403) {
                devolverConsumo(clave, consumo);
                LOG.error("cuenti-auth respondió backend_no_autorizado: revisa CUENTI_BACKEND_KEY y que tu origen "
                        + "público esté registrado en la llave");
                noDisponible(res);
            } else if (status == 401 && v != null && !v.path("valido").asBoolean(true)) {
                if (!cred.sinCache()) {
                    synchronized (this) {
                        pos.remove(clave);
                        if (hayEspacio(neg, clave, ahora)) {
                            neg.put(clave, new Negativa(motivoValidar, ahora + TTL_NEGATIVO_MS));
                        }
                    }
                }
                noAutorizado(res, motivoValidar);
            } else if (status == 200 && identidadValida(v)) {
                ObjectNode id = ((ObjectNode) v).deepCopy();
                id.remove(List.of("valido", "frenada", "retry_after_s", "ttl_s", "limites"));
                long ttl = Math.min(v.path("ttl_s").asLong(0) * 1000, MAX_TTL_MS);
                boolean frenada = v.path("frenada").asBoolean(false);
                long retry = Math.max(1, v.path("retry_after_s").asLong(1));
                if (!cred.sinCache() && ttl > 0) {
                    Entrada e = new Entrada();
                    e.id = id;
                    e.vence = ahora + ttl;
                    if (frenada) { // la sesión superó su límite global
                        e.frenadaHasta = ahora + retry * 1000;
                        e.vence = Math.min(e.vence, e.frenadaHasta);
                    }
                    synchronized (this) {
                        if (hayEspacio(pos, clave, ahora)) {
                            pos.put(clave, e);
                        }
                    }
                }
                if (frenada) {
                    demasiadas(res, retry);
                    return;
                }
                servir(req, res, chain, id);
            } else { // 400, 5xx, 3xx o una respuesta que no se entiende: falla cerrado
                devolverConsumo(clave, consumo);
                noDisponible(res);
            }
        }

        private void servir(HttpServletRequest req, HttpServletResponse res, FilterChain chain, JsonNode id)
                throws IOException, ServletException {
            if (aud != null && (!id.path("sesion_hija").asBoolean(false) || !aud.equals(id.path("aud").asText()))) {
                noAutorizado(res, "aud"); // un microfront solo acepta su propia sesión hija
                return;
            }
            req.setAttribute(ATRIBUTO, id); // identidad verificada: el tenant sale de aquí
            chain.doFilter(req, res);
        }

        private HttpRequest peticionValidar(HttpServletRequest req, Credencial c, String ip, int consumo) {
            HttpRequest.Builder b = HttpRequest.newBuilder(URI.create(validarUrl))
                    .timeout(Duration.ofSeconds(5))
                    .GET()
                    .header("X-Cuenti-Backend", backendKey)
                    .header(c.header(), c.valor())
                    .header("X-Cuenti-Metodo", req.getMethod())
                    .header("X-Cuenti-Url", publicOrigin + req.getRequestURI()) // sin ?query
                    .header("X-Cuenti-Ip-Cliente", ip);
            if (!c.prueba().isEmpty()) {
                b.header("DPoP", c.prueba());
            }
            for (String n : List.of("Origin", "X-Requested-With")) { // tal como llegaron
                String val = req.getHeader(n);
                if (val != null && !val.isEmpty()) {
                    b.header(n, val);
                }
            }
            if (consumo > 0) {
                b.header("X-Cuenti-Consumo", String.valueOf(Math.min(consumo, MAX_CONSUMO)));
            }
            return b.build();
        }

        /** Elige UNA credencial, en el orden de /validar. Devuelve {Credencial o null, motivo o null}. */
        private Object[] credencial(HttpServletRequest req, String cookies) {
            Object[] principal = credencialPrincipal(req, cookies);
            String integ = unir(req, "X-Cuenti-Integracion");
            if (integ.isEmpty()) {
                return principal;
            }
            if (principal[0] != null || !"sin_credencial".equals(principal[1])) {
                return new Object[] {null, "ambigua"}; // el token de integración viaja siempre solo
            }
            if (!INTEGRACION_OK.matcher(integ).matches()) {
                return new Object[] {null, "invalida"};
            }
            return new Object[] {new Credencial("X-Cuenti-Integracion", integ, "", true), null};
        }

        private Object[] credencialPrincipal(HttpServletRequest req, String cookies) {
            String prueba = unir(req, "DPoP");
            String auth = unir(req, "Authorization");
            if (auth.regionMatches(true, 0, "DPoP ", 0, 5)) {
                return new Object[] {new Credencial("Authorization", auth, prueba, true), null};
            }
            if (BEARER_CPX.matcher(auth).matches()) {
                if (!cookies.isEmpty()) {
                    return new Object[] {null, "ambigua"};
                }
                if (!BEARER_OK.matcher(auth).matches()) {
                    return new Object[] {null, "invalida"};
                }
                return new Object[] {new Credencial("Authorization", auth, "", true), null};
            }
            String sis = unir(req, "X-Autorizacion-Sistema-Interno");
            if (!sis.isEmpty()) {
                return new Object[] {new Credencial("X-Autorizacion-Sistema-Interno", sis, prueba, !prueba.isEmpty()), null};
            }
            if (!cookies.isEmpty()) {
                return new Object[] {new Credencial("Cookie", cookies, "", false), null};
            }
            return new Object[] {null, "sin_credencial"};
        }

        /** Solo las cookies de cuenti-auth: nunca reenvíes las demás. */
        private String cookiesCuenti(String header) {
            if (header == null) {
                return "";
            }
            List<String> partes = new ArrayList<>();
            for (String par : header.split(";")) {
                int i = par.indexOf('=');
                if (i < 0) {
                    continue;
                }
                String nombre = par.substring(0, i).trim();
                String valor = par.substring(i + 1).trim();
                boolean quiere = aud != null
                        ? nombre.equals("__Secure-cuenti_mf_" + aud)
                        : nombre.equals("__Secure-cuenti_sid") || nombre.equals("cuenti_sid");
                if (quiere && !valor.isEmpty()) {
                    partes.add(nombre + "=" + valor);
                }
            }
            return String.join("; ", partes);
        }

        /** X-Requested-With: cuenti siempre; Origin obligatorio si el método escribe y, si viene, permitido. */
        private boolean csrfOk(HttpServletRequest req) {
            List<String> xrw = Collections.list(req.getHeaders("X-Requested-With"));
            if (xrw.size() != 1 || !"cuenti".equals(xrw.get(0))) {
                return false;
            }
            List<String> origin = Collections.list(req.getHeaders("Origin"));
            if (origin.isEmpty()) {
                return SEGUROS.contains(req.getMethod());
            }
            return origin.size() == 1 && allowedOrigins.contains(origin.get(0));
        }

        /** La IP del socket o, detrás de tus proxies, el primer salto de X-Forwarded-For (de derecha a izquierda) ajeno. */
        private String ipCliente(HttpServletRequest req) {
            String peer = normIp(req.getRemoteAddr());
            if (!IP.matcher(peer).matches()) {
                return null;
            }
            if (!trustedProxies.contains(peer)) {
                return peer;
            }
            String[] saltos = unir(req, "X-Forwarded-For").split(",");
            for (int i = saltos.length - 1; i >= 0; i--) {
                String h = normIp(saltos[i]);
                if (IP.matcher(h).matches() && !trustedProxies.contains(h)) {
                    return h;
                }
            }
            return peer;
        }

        private static boolean identidadValida(JsonNode v) {
            if (v == null || !v.isObject() || !v.path("valido").asBoolean(false) || v.path("id_empresa").asLong(0) <= 0) {
                return false;
            }
            String sesion = v.path("sesion").asText("");
            switch (v.path("tipo").asText("")) {
                case "usuario":
                    return !sesion.isEmpty() && v.path("id_usuario").asLong(0) > 0;
                case "sistema":
                case "caja":
                    return !sesion.isEmpty();
                case "integracion":
                    return v.path("id_usuario").asLong(0) > 0 && !v.path("integracion").path("id").asText("").isEmpty();
                default:
                    return false;
            }
        }

        /** Hay espacio si la clave ya existe o, tras borrar solo las vencidas, queda lugar. */
        private static <T> boolean hayEspacio(Map<String, T> mapa, String clave, long ahora) {
            if (mapa.containsKey(clave) || mapa.size() < MAX_ENTRADAS) {
                return true;
            }
            mapa.values().removeIf(x -> (x instanceof Entrada e ? e.vence : ((Negativa) x).vence()) <= ahora);
            return mapa.size() < MAX_ENTRADAS;
        }

        /** Si la llamada falló, la cuenta de consumo se conserva para la siguiente. */
        private synchronized void devolverConsumo(String clave, int n) {
            Entrada e = pos.get(clave);
            if (n > 0 && e != null) {
                e.consumo += n;
            }
        }

        private JsonNode leer(byte[] cuerpo) {
            try {
                return cuerpo.length == 0 ? null : mapper.readTree(cuerpo);
            } catch (IOException ex) {
                return null;
            }
        }

        private static String unir(HttpServletRequest req, String nombre) {
            return String.join(", ", Collections.list(req.getHeaders(nombre)));
        }

        private static String normIp(String ip) {
            String v = ip == null ? "" : ip.trim();
            return v.startsWith("::ffff:") && v.contains(".") ? v.substring(7) : v;
        }

        private static String sha256(String s) {
            try {
                byte[] h = MessageDigest.getInstance("SHA-256").digest(s.getBytes(StandardCharsets.UTF_8));
                return HexFormat.of().formatHex(h);
            } catch (NoSuchAlgorithmException ex) {
                throw new IllegalStateException(ex);
            }
        }

        private static void enviar(HttpServletResponse res, int status, String json) throws IOException {
            res.setStatus(status);
            res.setContentType("application/json;charset=UTF-8");
            res.getWriter().write(json);
        }

        private void noAutorizado(HttpServletResponse res, String motivo) throws IOException {
            enviar(res, 401, "{\"type\":0,\"message\":\"no autorizado\",\"motivo\":" + mapper.writeValueAsString(motivo) + "}");
        }

        private static void demasiadas(HttpServletResponse res, long segundos) throws IOException {
            res.setHeader("Retry-After", String.valueOf(Math.max(1, segundos)));
            enviar(res, 429, "{\"type\":0,\"message\":\"Demasiadas solicitudes\"}");
        }

        private static void noDisponible(HttpServletResponse res) throws IOException {
            enviar(res, 503, "{\"type\":0,\"message\":\"Servicio no disponible\"}");
        }
    }
    ```

    Registro solo para `/api/*`:

    ```java
    package com.ejemplo.pedidos.seguridad;

    import java.util.Set;
    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.boot.web.servlet.FilterRegistrationBean;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;

    @Configuration
    public class CuentiAuthConfig {

        // No marques CuentiAuthFilter con @Component: Spring lo registraría también para todas las rutas.
        @Bean
        public FilterRegistrationBean<CuentiAuthFilter> cuentiAuthFilter(
                @Value("${CUENTI_AUTH_URL}") String authUrl,
                @Value("${CUENTI_BACKEND_KEY}") String backendKey) {
            CuentiAuthFilter filtro = new CuentiAuthFilter(
                    authUrl + "/validar",
                    backendKey,
                    "https://pedidos.<dominio>",      // origen público de este backend
                    Set.of("https://pedidos.<dominio>"), // fronts que llaman con cookie
                    Set.of("127.0.0.1"),               // tu proxy inverso; Set.of() si no hay
                    null);                             // aud: solo para microfronts
            FilterRegistrationBean<CuentiAuthFilter> registro = new FilterRegistrationBean<>(filtro);
            registro.addUrlPatterns("/api/*");
            return registro;
        }
    }
    ```

    Uso en un controlador:

    ```java
    package com.ejemplo.pedidos.api;

    import com.ejemplo.pedidos.seguridad.CuentiAuthFilter;
    import com.fasterxml.jackson.databind.JsonNode;
    import java.util.List;
    import java.util.Map;
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RequestAttribute;
    import org.springframework.web.bind.annotation.RestController;

    @RestController
    public class PedidosController {

        @GetMapping("/api/pedidos")
        public Map<String, Object> pedidos(@RequestAttribute(CuentiAuthFilter.ATRIBUTO) JsonNode cuenti) {
            long idEmpresa = cuenti.path("id_empresa").asLong(); // el tenant sale SOLO de aquí
            return Map.of("id_empresa", idEmpresa, "pedidos", List.of());
        }
    }
    ```

    !!! note
        - El filtro deja pasar el *preflight* de CORS (`OPTIONS` con `Access-Control-Request-Method`): lo responde
          tu configuración CORS de Spring y nunca llega a un controlador.
        - Si activaste `server.forward-headers-strategy`, `getRemoteAddr()` ya devuelve la IP del cliente: deja
          los proxies de confianza vacíos. Si no, escribe sus IP como las devuelve `getRemoteAddr()`.
        - Escrito para Jackson 2 (`com.fasterxml.jackson`). Con Jackson 3 cambian los paquetes de Jackson.

### Lo que responde tu backend

Con cualquiera de los tres middlewares:

```text
GET /api/pedidos   Cookie: __Secure-cuenti_sid=<sid>   X-Requested-With: cuenti
→ 200 {"id_empresa":149,"id_usuario":88,"pedidos":[]}

GET /api/pedidos   Cookie: __Secure-cuenti_sid=<sid>          (sin X-Requested-With)
→ 403 {"type":0,"message":"origen no permitido"}

POST /api/pedidos  Cookie: __Secure-cuenti_sid=<sid>   X-Requested-With: cuenti   (sin Origin)
→ 403 {"type":0,"message":"origen no permitido"}

GET /api/pedidos   (sin credencial)
→ 401 {"type":0,"message":"no autorizado","motivo":"sin_credencial"}

GET /api/pedidos   Cookie: __Secure-cuenti_sid=<sid>   Authorization: Bearer cpx_<token>
→ 401 {"type":0,"message":"no autorizado","motivo":"ambigua"}

GET /api/pedidos   (sesión sobre su límite)
→ 429 {"type":0,"message":"Demasiadas solicitudes"}   Retry-After: 9

GET /api/pedidos   (cuenti-auth no responde, o tu llave está mal)
→ 503 {"type":0,"message":"Servicio no disponible"}
```

## Errores y casos borde

Todos los `motivo` de `/validar`:

| Situación | Respuesta de `/validar` | Qué hacer |
|---|---|---|
| La petición no trae ninguna credencial (o, con `aud`, no trae la cookie de ese microfront) | `401 sin_credencial` | el usuario debe entrar; revisa que el front mande `credentials: 'include'` |
| Cookie o token desconocido o mal formado; dos sesiones distintas en las cookies; token Bearer mandado como DPoP | `401 invalida` | volver a entrar o pedir otro token |
| Sesión o token vencido | `401 vencida` | volver a entrar o renovar el token |
| Logout, cambio de usuario o de empresa, revocación, reuso de una cookie vieja, aplicación desactivada | `401 revocada` | volver a entrar |
| El sistema interno está desactivado | `401 apagado` | consulta al equipo de plataforma de Cuenti |
| Sesión de red local usada desde otra IP, o sistema interno fuera de sus IP | `401 ip` | volver a entrar desde el equipo; revisar las IP del sistema |
| Prueba DPoP inválida, reutilizada, de otro método o URL; token corto usado fuera de su aplicación | `401 dpop` | una prueba nueva por petición, con `htu` = `X-Cuenti-Url` |
| `X-Cuenti-Integracion` junto a otra credencial | `401 ambigua` | mandar solo el token de integración, sin cookies |
| Token de integración desactivado | `401 inactiva` | ver [Integraciones de terceros](integraciones-terceros.md) |
| Token corto universal en una llave que no es de una aplicación `api` | `401 aud` | pide al equipo de plataforma que vincule tu llave a la aplicación ([token corto](token-corto-apis.md)) |
| Llave mal copiada, vacía, revocada o usada fuera de sus IP; `X-Cuenti-Url` fuera de sus orígenes | `403 backend_no_autorizado` | responde `503` y registra el error. Revisa `CUENTI_BACKEND_KEY` en el proceso **en marcha** (47 caracteres, empieza por `cab_`) y pide que registren tu origen exacto. Insistir con una llave mala puede terminar en `429` |
| Cookie sin `X-Requested-With: cuenti` | `403 csrf` | el front manda el encabezado y tu backend lo reenvía |
| Escritura con cookie sin `Origin`, o con un `Origin` que no está en la llave | `403 origen_no_permitido` | reenvía `Origin`; pide registrar el origen del front en tu llave |
| Encabezados mal formados o repetidos: falta `X-Cuenti-Metodo`, URL inválida, IP inválida | `400 solicitud` | corrige la llamada; tu backend responde `503` |
| Tu backend llama demasiado rápido | `429 limite` + `Retry-After` | usa caché; responde `429` con el mismo `Retry-After` |
| Token de integración sobre su límite por minuto | `429 frenada` + `Retry-After` | responde `429` con el mismo `Retry-After` |
| La sesión superó su límite global | `200` con `frenada: true` | responde `429` con `Retry-After: <retry_after_s>` |
| Falla interna de cuenti-auth | `503 no_disponible` | responde `503`; puedes servir lo que tengas en caché vigente |

Otros casos:

- **Proxy TLS delante de tu backend.** Si construyes `X-Cuenti-Url` con `http://` o con el host interno, el origen
  no coincide. Los middlewares de esta página usan el origen público fijo que configuras.
- **Sin IP del cliente.** El middleware responde `503` sin llamar a cuenti-auth. Configura los proxies de confianza.
- **Rutas públicas.** Monta el middleware solo sobre las rutas que exigen identidad (`/api/`); una ruta de salud no
  debe pasar por él.
- **Respuesta `200` pero tu pantalla falla.** El problema está después de la identidad: revisa tus logs.

## Limitaciones

- `/validar` no devuelve permisos del ERP ni permisos de sistemas: la autorización fina es de tu backend.
- Con caché, una revocación tarda hasta 15 segundos en llegar a tu backend.
- Los middlewares de esta página no aplican el límite local por ruta (`limites`) ni topan las llamadas concurrentes
  a `/validar`; cuenti-auth sigue frenando con `frenada` gracias a `X-Cuenti-Consumo`. Los guards oficiales sí
  lo hacen.
- El filtro servlet oficial de Java no acepta tokens cortos `cpx_`; el filtro de Spring de esta página sí.
- Una llave sin orígenes no valida nada: no existe una llave comodín para todos los orígenes.
- Un backend con IP de salida variable no puede atar su llave a IP: protégela como cualquier secreto.
