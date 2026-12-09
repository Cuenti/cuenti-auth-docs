# Token corto para APIs

La cookie de sesión de Cuenti solo se usa con cuenti-auth. Cuando el front de Cuenti necesita llamar a una API que
no recibe esa cookie (otro dominio, un proxy de respaldo, una página servida por http en red local), le pide a
cuenti-auth, con su cookie, un **token corto** (`cpx_` + 43 caracteres, vida de segundos) y lo manda a la API en
`Authorization`. La API lo valida con [`/validar`](backend-validar.md) como cualquier otra credencial. Úsalo cada
vez que el front llame a una API fuera de su propio origen.

Hay dos clases de token:

| Clase | Cómo se pide | Vida | Cuándo |
|---|---|---|---|
| **Bearer** | `POST /token-proxy` sin encabezado `DPoP` | 60 s | el caso normal; páginas sin WebCrypto (http en red local) o con reloj poco fiable |
| **DPoP** | `POST /token-proxy {"aud":...}` con encabezado `DPoP` | 300 s | cuando la página puede guardar una llave no exportable: un token robado no sirve sin la llave |

Un token Bearer pedido **sin `aud`** (`{}`) es **universal**: el mismo token sirve en todas las APIs registradas.
Con `aud`, solo en esa aplicación. Los dos mueren con la sesión que los emitió (logout, revocación, cambio de
usuario o de empresa). El valor de `expires_in` de cada respuesta manda sobre estas cifras.

## Antes de empezar

1. **Registra tu API como aplicación de tipo `api`.** Solicítalo al equipo de plataforma de Cuenti con: el nombre
   (será su `aud`, por ejemplo `api-ventas`), la URL pública exacta (`https://api-ventas.<dominio>`), otros
   orígenes donde valida tu backend si los hay, y si tu API llama al ERP en nombre del usuario. Recibes la
   **llave de backend** de esa aplicación (`cab_<llave>`, se muestra una vez). Si tu API ya tenía una llave, pide
   que la vinculen a la aplicación sin cambiarla.
2. **Tu API valida con esa llave** usando un middleware que acepte `Authorization: Bearer cpx_...`: los de
   [Proteger un backend](backend-validar.md#middleware-listo-para-copiar) (Go, Node.js y Java) lo aceptan.
3. **CORS en la API** para el origen exacto del front de Cuenti, con `Authorization` permitido (y `DPoP` si usas
   esa variante). El token viaja **sin cookies**.
4. **Ten en cuenta los límites de emisión.** Cada empresa puede emitir 100 tokens por minuto por defecto (el equipo
   de plataforma de Cuenti puede ajustarlo por empresa) y también hay límites por sesión y por usuario. Un front
   que reutiliza su token hasta que vence pide más o menos uno por minuto por pestaña, muy por debajo de todos.
   Superarlos responde `429` con `Retry-After`.

## Cómo funciona

```mermaid
sequenceDiagram
    participant F as Front de Cuenti
    participant A as cuenti-auth
    participant P as Tu API
    F->>A: GET /cuenti-auth/token-backends (cookie)
    A-->>F: {"backends":[{"aud":"api-ventas","urls":["https://api-ventas.<dominio>"]}]}
    F->>A: POST /cuenti-auth/token-proxy {} (cookie + CSRF)
    A-->>F: {"token":"cpx_...","token_type":"Bearer","expires_in":60}
    F->>P: POST /api/ventas  Authorization: Bearer cpx_...  (sin cookies)
    P->>A: GET /validar + su llave + Authorization tal cual
    A-->>P: 200 {"valido":true,"id_empresa":149,"sesion_hija":true,"aud":"api-ventas","ttl_s":0}
    P-->>F: 200 datos de la empresa 149
```

- `aud` en la respuesta de `/validar` es la aplicación vinculada a **la llave que llama**: por eso un token universal
  sirve en todas las APIs y cada una ve su propio nombre.
- `ttl_s` es `0`: **nunca** se guarda en caché un veredicto de token corto (ni `200` ni `401`). Cada petición a la
  API llama a `/validar`.
- `erp_token` llega solo si la llave de tu API puede llamar al ERP en nombre del usuario.

## Paso a paso

1. **El front lee qué APIs llevan token**: `GET /cuenti-auth/token-backends` con la cookie. Responde cada aplicación
   `api` activa con su `aud` y sus URLs exactas. Guárdala hasta 5 minutos (`Cache-Control: private, max-age=300`).
2. **El front pide un token universal**: `POST /cuenti-auth/token-proxy` con cuerpo `{}`, la cookie,
   `X-Requested-With: cuenti` y su `Origin`. Respuesta: `{"token","token_type":"Bearer","expires_in":60}`.
3. **El front lo manda a cada API listada** en `Authorization: Bearer cpx_...`, con `credentials: 'omit'` y sin
   encabezado `DPoP`. Lo guarda **solo en memoria**, pide uno nuevo un poco antes de `expires_in` y una vez más si la
   API responde `401`. Nunca en una URL, `localStorage` ni un log.
4. **La API** reenvía `Authorization` tal cual a `/validar`, con su llave, `X-Cuenti-Metodo`, `X-Cuenti-Url` y
   `X-Cuenti-Ip-Cliente`, y responde según el veredicto (ver [Proteger un backend](backend-validar.md#3-responde-segun-el-veredicto)).

### Variante DPoP (por aplicación)

1. El front genera un par de llaves P-256 **no exportable** con WebCrypto y lo guarda en memoria.
2. `POST /cuenti-auth/token-proxy {"aud":"api-ventas"}` con `DPoP: <prueba>`: `typ: dpop+jwt`, `alg: ES256`, la
   `jwk` pública en el encabezado, `htm: POST`, `htu` = la URL de `/token-proxy` tal como la llama el navegador
   (`https://app.<dominio>/cuenti-auth/token-proxy`), `iat` (reloj del equipo, tolera ±60 s) y un `jti` único.
3. Cada llamada a la API lleva `Authorization: DPoP <token>` y una prueba **nueva** con `htm` = el método,
   `htu` = la URL de la API sin query y `ath` = base64url(SHA-256(token)).
4. La API reenvía `Authorization`, `DPoP`, `X-Cuenti-Metodo` y `X-Cuenti-Url` a `/validar`. `X-Cuenti-Url` debe ser
   exactamente la `htu` que firmó el front.

## Ejemplos

### Pedir el token

=== "curl"

    ```bash
    # 1. Qué APIs llevan token
    curl -sS -i 'https://app.<dominio>/cuenti-auth/token-backends' \
      -H 'Cookie: __Secure-cuenti_sid=<sid>'

    # 2. Un token universal
    curl -sS -i -X POST 'https://app.<dominio>/cuenti-auth/token-proxy' \
      -H 'Cookie: __Secure-cuenti_sid=<sid>' \
      -H 'Origin: https://app.<dominio>' \
      -H 'X-Requested-With: cuenti' \
      -H 'Content-Type: application/json' \
      --data '{}'

    # 3. Llamar a la API con él (sin cookies)
    curl -sS -i -X POST 'https://api-ventas.<dominio>/api/ventas' \
      -H 'Authorization: Bearer cpx_<token>' \
      -H 'Content-Type: application/json' \
      --data '{"total":125000}'
    ```

=== "HTTP"

    ```http
    GET /cuenti-auth/token-backends HTTP/1.1
    Host: app.<dominio>
    Cookie: __Secure-cuenti_sid=<sid>
    ```

    ```http
    HTTP/1.1 200 OK
    Cache-Control: private, max-age=300
    Content-Type: application/json; charset=utf-8

    {"backends":[{"aud":"api-ventas","urls":["https://api-ventas.<dominio>"]}]}
    ```

    ```http
    POST /cuenti-auth/token-proxy HTTP/1.1
    Host: app.<dominio>
    Origin: https://app.<dominio>
    X-Requested-With: cuenti
    Content-Type: application/json
    Cookie: __Secure-cuenti_sid=<sid>

    {}
    ```

    ```http
    HTTP/1.1 200 OK
    Cache-Control: no-store
    Content-Type: application/json; charset=utf-8

    {"token":"cpx_<43 caracteres>","token_type":"Bearer","expires_in":60}
    ```

=== "JavaScript (fetch)"

    Un `fetchApi` para el front de Cuenti: decide por URL si la llamada lleva token, lo reutiliza hasta que vence y
    reintenta una sola vez ante un `401`.

    ```js
    let lista = null, listaHasta = 0;       // GET /token-backends, hasta 5 min
    let token = null, tokenHasta = 0;       // solo en memoria
    let pendiente = null;                   // evita pedir dos tokens a la vez

    async function backends() {
      if (!lista || Date.now() > listaHasta) {
        const r = await fetch('/cuenti-auth/token-backends', { credentials: 'include' });
        if (r.status === 401) throw new Error('sin sesión');           // llevar al login
        if (!r.ok) throw new Error('token-backends: ' + r.status);
        lista = (await r.json()).backends;
        listaHasta = Date.now() + 300_000;
      }
      return lista;
    }

    async function pedirToken() {
      const r = await fetch('/cuenti-auth/token-proxy', {
        method: 'POST', credentials: 'include',
        headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'cuenti' },
        body: '{}',
      });
      if (r.status === 429) throw new Error(`Demasiados tokens; espera ${r.headers.get('Retry-After')} s`);
      if (r.status === 401) throw new Error('sin sesión');               // la sesión de Cuenti terminó
      if (!r.ok) throw new Error('token-proxy: ' + r.status);
      const t = await r.json();
      token = t.token;
      tokenHasta = Date.now() + (t.expires_in - 10) * 1000;              // renovar antes de vencer
      return token;
    }

    async function tokenCorto(forzar = false) {
      if (!forzar && token && Date.now() < tokenHasta) return token;
      pendiente ??= pedirToken().finally(() => { pendiente = null; });
      return pendiente;
    }

    // fetch hacia una API: con token si su origen está en la lista; la cookie nunca sale hacia la API
    export async function fetchApi(url, opciones = {}) {
      const origen = new URL(url, location.href).origin;
      const usaToken = (await backends()).some((b) => b.urls.includes(origen));
      if (!usaToken) return fetch(url, opciones);
      const enviar = (t) => fetch(url, {
        ...opciones,
        credentials: 'omit',
        headers: { ...(opciones.headers || {}), Authorization: `Bearer ${t}` },
      });
      let r = await enviar(await tokenCorto());
      if (r.status === 401) r = await enviar(await tokenCorto(true));    // una sola vez
      return r;
    }

    // Uso
    const r = await fetchApi('https://api-ventas.<dominio>/api/ventas', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ total: 125000 }),
    });
    ```

### Lo que ve la API en `/validar`

La llave es la de la aplicación `api-ventas`, que puede llamar al ERP en nombre del usuario:

```http
GET /cuenti-auth/validar HTTP/1.1
Host: <auth-host>
X-Cuenti-Backend: cab_<llave de api-ventas>
Authorization: Bearer cpx_<43 caracteres>
X-Cuenti-Url: https://api-ventas.<dominio>/api/ventas
X-Cuenti-Metodo: POST
X-Cuenti-Ip-Cliente: 203.0.113.5
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8

{"valido":true,"tipo":"usuario","sesion":"fa77…a7bf7","id_empresa":149,"id_usuario":88,"id_sucursal":7,
 "sistema":null,"dispositivo":null,"erp_token":"<token del ERP>","sesion_hija":true,"aud":"api-ventas",
 "limites":{"defecto":{"max":200,"ventana_s":60},"rutas":[]},"ttl_s":0}
```

`sesion` es la de la sesión de Cuenti que emitió el token: los límites por sesión se comparten con ella.

### La API: CORS y middleware

El middleware es el de [Proteger un backend](backend-validar.md#middleware-listo-para-copiar), sin cambios: reconoce
`Bearer cpx_`, nunca lo guarda en caché y responde `401 ambigua` si el token llega junto a una cookie de Cuenti.
Lo único nuevo es CORS, que va **antes** del middleware: el *preflight* no lleva credenciales.

=== "Go"

    ```go
    // cors responde el preflight y agrega los encabezados para el origen exacto del front (nunca "*").
    func cors(front string, next http.Handler) http.Handler {
    	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    		if r.Header.Get("Origin") == front {
    			h := w.Header()
    			h.Set("Access-Control-Allow-Origin", front)
    			h.Set("Access-Control-Allow-Headers", "Authorization, DPoP, Content-Type")
    			h.Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
    			h.Add("Vary", "Origin")
    		}
    		if r.Method == http.MethodOptions && r.Header.Get("Access-Control-Request-Method") != "" {
    			w.WriteHeader(http.StatusNoContent)
    			return
    		}
    		next.ServeHTTP(w, r)
    	})
    }

    func main() {
    	guard, err := cuentiauth.New(cuentiauth.Config{
    		ValidarURL:   os.Getenv("CUENTI_AUTH_URL") + "/validar",
    		BackendKey:   os.Getenv("CUENTI_BACKEND_KEY"), // la llave de la aplicación api-ventas
    		PublicOrigin: "https://api-ventas.<dominio>",
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	api := http.NewServeMux()
    	api.HandleFunc("POST /api/ventas", func(w http.ResponseWriter, r *http.Request) {
    		id, _ := cuentiauth.De(r.Context())
    		// id.Aud == "api-ventas"; id.ERPToken solo si la llave puede llamar al ERP
    		w.Header().Set("Content-Type", "application/json")
    		json.NewEncoder(w).Encode(map[string]any{"id_empresa": id.IDEmpresa, "id_usuario": id.IDUsuario})
    	})
    	http.Handle("/api/", cors("https://app.<dominio>", guard.Middleware(api)))
    	log.Fatal(http.ListenAndServe(":8080", nil))
    }
    ```

=== "Node.js"

    ```js
    import express from 'express';
    import { cuentiAuth } from './cuenti-auth.js';

    const FRONT = 'https://app.<dominio>';
    const app = express();

    // CORS: origen exacto, sin credenciales (el token va en Authorization)
    app.use('/api', (req, res, next) => {
      if (req.headers.origin === FRONT) {
        res.set('Access-Control-Allow-Origin', FRONT);
        res.set('Access-Control-Allow-Headers', 'Authorization, DPoP, Content-Type');
        res.set('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
        res.vary('Origin');
      }
      if (req.method === 'OPTIONS' && req.headers['access-control-request-method']) return res.sendStatus(204);
      next();
    });

    app.use('/api', cuentiAuth({
      validarUrl: `${process.env.CUENTI_AUTH_URL}/validar`,
      backendKey: process.env.CUENTI_BACKEND_KEY,          // la llave de la aplicación api-ventas
      publicOrigin: 'https://api-ventas.<dominio>',
    }));

    app.post('/api/ventas', express.json(), (req, res) => {
      const { id_empresa, id_usuario, aud } = req.cuenti;  // aud === 'api-ventas'
      res.json({ id_empresa, id_usuario, aud });
    });

    app.listen(8080);
    ```

=== "Java"

    Registra el `CuentiAuthFilter` como en [Proteger un backend](backend-validar.md#middleware-listo-para-copiar),
    con `publicOrigin = "https://api-ventas.<dominio>"`. El filtro deja pasar el preflight; CORS lo responde Spring:

    ```java
    @Configuration
    public class CorsConfig implements WebMvcConfigurer {
        @Override
        public void addCorsMappings(CorsRegistry registry) {
            registry.addMapping("/api/**")
                    .allowedOrigins("https://app.<dominio>")      // origen exacto, nunca "*"
                    .allowedMethods("GET", "POST", "PUT", "DELETE")
                    .allowedHeaders("Authorization", "DPoP", "Content-Type")
                    .allowCredentials(false);                    // el token va sin cookies
        }
    }
    ```

### Variante DPoP en el navegador

??? example "Generar la llave y las pruebas DPoP con WebCrypto"

    ```js
    const b64url = (buf) => btoa(String.fromCharCode(...new Uint8Array(buf)))
      .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
    const bytes = (s) => new TextEncoder().encode(s);

    // Llave privada NO exportable, solo en memoria; la pública se publica en cada prueba.
    const par = await crypto.subtle.generateKey({ name: 'ECDSA', namedCurve: 'P-256' }, false, ['sign']);
    const { kty, crv, x, y } = await crypto.subtle.exportKey('jwk', par.publicKey);

    async function pruebaDPoP(metodo, url, token) {
      const u = new URL(url, location.href);
      const header = { typ: 'dpop+jwt', alg: 'ES256', jwk: { kty, crv, x, y } };
      const payload = {
        htm: metodo,
        htu: u.origin + u.pathname,                 // sin ?query ni #fragmento
        iat: Math.floor(Date.now() / 1000),
        jti: crypto.randomUUID(),                    // único por prueba
      };
      if (token) payload.ath = b64url(await crypto.subtle.digest('SHA-256', bytes(token)));
      const entrada = `${b64url(bytes(JSON.stringify(header)))}.${b64url(bytes(JSON.stringify(payload)))}`;
      const firma = await crypto.subtle.sign({ name: 'ECDSA', hash: 'SHA-256' }, par.privateKey, bytes(entrada));
      return `${entrada}.${b64url(firma)}`;
    }

    // 1. Token DPoP para una aplicación (siempre con aud)
    const r = await fetch('/cuenti-auth/token-proxy', {
      method: 'POST', credentials: 'include',
      headers: {
        'Content-Type': 'application/json', 'X-Requested-With': 'cuenti',
        DPoP: await pruebaDPoP('POST', '/cuenti-auth/token-proxy'),
      },
      body: JSON.stringify({ aud: 'api-ventas' }),
    });
    if (!r.ok) throw new Error('token-proxy: ' + r.status);
    const { token } = await r.json();                // token_type: "DPoP", expires_in: 300

    // 2. Cada llamada a la API, con una prueba nueva
    const url = 'https://api-ventas.<dominio>/api/ventas';
    const resp = await fetch(url, {
      method: 'POST', credentials: 'omit',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `DPoP ${token}`,
        DPoP: await pruebaDPoP('POST', url, token),
      },
      body: JSON.stringify({ total: 125000 }),
    });
    ```

    | Prueba | Respuesta |
    |---|---|
    | `POST /token-proxy {"aud":"api-ventas"}` + `DPoP` | `200 {"token":"cpx_…","token_type":"DPoP","expires_in":300}` |
    | `POST /token-proxy {}` + `DPoP` | `400 {"error":"aud_desconocida"}` (no hay DPoP universal) |
    | `/validar` con `Authorization: DPoP <token>` + prueba | `200 {...,"sesion_hija":true,"aud":"api-ventas","ttl_s":0}` |
    | `/validar` con la **misma** prueba otra vez | `401 {"valido":false,"motivo":"dpop"}` |
    | `/validar` con una prueba de otro método | `401 {"valido":false,"motivo":"dpop"}` |

## Errores y casos borde

`POST /token-proxy`:

| Situación | Respuesta | Qué hacer |
|---|---|---|
| `aud` desconocido, inactivo o de un microfront; o `DPoP` sin `aud` | `400 {"error":"aud_desconocida"}` | usa `{}` para el universal o el `aud` de una aplicación `api` |
| Sin cookie de sesión válida | `401 {"type":0,"message":"sin sesion"}` | lleva al usuario al login |
| Prueba DPoP inválida, reutilizada, con `htm`/`htu` incorrectos o más de un encabezado `DPoP` | `401 {"error":"dpop"}` | una prueba nueva con `htu` = la URL de `/token-proxy` que llama el navegador |
| Pedido desde un microfront | `403 {"error":"sesion_hija"}` | solo la sesión de Cuenti pide tokens |
| Falta `X-Requested-With: cuenti` u `Origin` no permitido | `403 {"type":0,"message":"origen no permitido"}` | manda el encabezado desde el front de Cuenti |
| Demasiados tokens (sesión, usuario o empresa) | `429 {"type":0,"message":"Demasiados intentos","retry_after_s":30}` + `Retry-After` | reutiliza el token hasta que venza; espera `Retry-After`; si tu empresa lo necesita, pide subir su límite |
| El servicio no tiene registro de aplicaciones | `404` | consulta al equipo de plataforma de Cuenti |

`/validar` con token corto (tu API responde `401` en todos estos casos; el front pide otro token una vez):

| Situación | Respuesta |
|---|---|
| Token desconocido; Bearer mandado como `DPoP` (o al revés); token por `aud` usado fuera de las URLs de su aplicación | `401 invalida` |
| Pasó su vida (60 s Bearer, 300 s DPoP) o la sesión de Cuenti llegó a su fin | `401 vencida` |
| La sesión que lo emitió se cerró o fue revocada; la aplicación se desactivó o dejó de ser `api` | `401 revocada` |
| Token universal en una llave que no está vinculada a una aplicación `api` activa | `401 aud` |
| Prueba DPoP mala, reutilizada o de otra llave; token DPoP fuera del origen de su aplicación | `401 dpop` |
| Sesión de Cuenti de red local usada desde otra IP | `401 ip` |
| Middleware: `Bearer cpx_` junto a una cookie de Cuenti | `401 ambigua`, sin llamar a `/validar`: manda el token con `credentials: 'omit'` |
| Middleware: dos tokens o longitud incorrecta en `Bearer cpx_...` | `401 invalida`, sin llamar a `/validar` |
| No se pudo leer el registro de aplicaciones | `503 no_disponible`: tu API responde `503` |

Otros casos:

- **El navegador bloquea la llamada por CORS.** Falta `Authorization` (o `DPoP`) en
  `Access-Control-Allow-Headers`, o el origen no es exacto.
- **Una aplicación recién registrada no aparece en `/token-backends`.** Los cambios del registro tardan unos
  segundos en verse en todas las réplicas, y el front guarda la lista hasta 5 minutos.

## Limitaciones

- Quien tenga un token Bearer lo puede usar hasta que vence (60 s). Un token universal filtrado por una API sirve en
  todas las APIs registradas durante ese tiempo; `erp_token` solo llega a las llaves autorizadas para el ERP.
- Los tokens DPoP son siempre por `aud`: no hay DPoP universal.
- Sin caché: cada petición a la API cuesta una llamada a `/validar`.
- El filtro servlet oficial de Java no acepta tokens cortos; el filtro de Spring de
  [Proteger un backend](backend-validar.md#middleware-listo-para-copiar) sí.
