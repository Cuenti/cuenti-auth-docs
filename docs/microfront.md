# Microfronts

Un microfront es una aplicación web aparte (por ejemplo `reparaciones`) que el usuario abre con un botón desde
Cuenti y que funciona **ya con su identidad**: sin volver a entrar y sin que ningún token pase por la URL o por
JavaScript. Úsalo para cualquier aplicación web que se abra desde Cuenti y actúe como el usuario. Si lo que
necesitas es que el front de Cuenti llame directamente a una API en otro dominio, usa el
[token corto](token-corto-apis.md).

Tres ideas:

- **Sesión hija.** La sesión del microfront depende de la de Cuenti: si el usuario cierra sesión o es revocado en
  Cuenti, el microfront deja de funcionar en como mucho 15 segundos; si cierra sesión en el microfront, se cierra
  también Cuenti.
- **Cookie compartida por el dominio.** La cookie `__Secure-cuenti_mf_<aud>` va a todos los subdominios de
  `<dominio>`, así que el front del microfront y su API pueden vivir en subdominios distintos.
- **Nada secreto en el navegador.** El código de lanzamiento viaja en el fragmento `#`, que nunca llega a un log de
  servidor, vive 60 segundos y es de un solo uso. La cookie es `HttpOnly`.

## Antes de empezar

**1. Pide el registro de tu aplicación** al equipo de plataforma de Cuenti, con:

| Dato | Ejemplo | Regla |
|---|---|---|
| Nombre (`aud`) | `reparaciones` | minúsculas, números y guiones; empieza por letra o número; de 2 a 41 caracteres |
| Tipo | `microfront` | |
| URL del front | `https://reparaciones.<dominio>` | origen exacto, https (http solo en `localhost` o `127.0.0.1`). Cuenti abre `<url>/launch` |
| Otros orígenes | `https://reparaciones-api.<dominio>`, `http://127.0.0.1:4321` | donde se canjea el código o desde donde valida tu backend: la API y los de desarrollo. Exactos o un comodín `https://*.<dominio>` |

Un microfront nunca recibe `erp_token`. El registro crea **la única llave de backend** de tu aplicación, con el
mismo nombre y con todos esos orígenes. Los cambios del registro se ven en unos segundos, sin reinicios.

**2. Recibe, por un canal privado**, la llave (`cab_<llave>`, se muestra una sola vez) y la URL de cuenti-auth.
Si lo pides, también un kit con la página `/launch` lista y ejemplos en varios lenguajes (nunca trae la llave).

**3. Configura el servidor del front y la API** (la misma llave en los dos):

```env
CUENTI_AUTH_URL=https://<auth-host>/cuenti-auth   # sin barra final, sin /validar
CUENTI_BACKEND_KEY=cab_<llave>                     # de un secreto; nunca en el repositorio, un chat o un log
CUENTI_AUTH_AUD=reparaciones
```

**4. Pide al equipo del front de Cuenti el botón** que abre tu aplicación (ver
[Ejemplos](#el-boton-en-el-front-de-cuenti)).

## Cómo funciona

```mermaid
sequenceDiagram
    participant C as Front de Cuenti
    participant N as Navegador
    participant M as Servidor del microfront
    participant P as API del microfront
    participant A as cuenti-auth
    C->>A: POST /cuenti-auth/lanzamiento {aud, extra...} (cookie de Cuenti)
    A-->>C: {"codigo","exp","url"} (60 s, un solo uso)
    C->>N: abre <url>/launch#c=<codigo>
    N->>M: POST /cuenti-auth/lanzamiento/canjear {codigo} (mismo origen)
    M->>A: reenvía el canje (proxy, sin llave)
    A-->>M: 200 datos + Set-Cookie __Secure-cuenti_mf_reparaciones
    M-->>N: 200 + todos los Set-Cookie, sin tocarlos
    N->>P: GET /api/ordenes (cookie hija + X-Requested-With)
    P->>A: GET /validar + su llave + solo la cookie hija
    A-->>P: 200 {"sesion_hija":true,"aud":"reparaciones","empresa":{...},"usuario":{...},"extra":{...}}
    P-->>N: 200 datos de la empresa 149
```

## Paso a paso

1. **El front de Cuenti pide el código** con la sesión del usuario: `POST /cuenti-auth/lanzamiento` con
   `{"aud","id_sucursal","id_empleado","gtm","extra"}`.
    - `id_sucursal`, `id_empleado` y `gtm` son contexto opcional **no verificado** (`gtm` solo si tiene la forma
      `GMT-0500`).
    - `extra` lleva variables del front de Cuenti al microfront: un objeto **plano** de hasta 20 claves (minúsculas,
      números y `_`, empieza por letra, hasta 40 caracteres), cuyos valores son texto (hasta 256 caracteres), número,
      booleano o `null`, y que no pase de 2 KB. No puede repetir nombres de campos verificados (`id_empresa`,
      `empresa`, `usuario`, `telefono`...) ni parecer un secreto (`token`, `clave`, `password`...).
      **No está verificado: nunca lo uses para permisos ni para elegir empresa.**
    - Responde `{"codigo","exp","url"}`; el front abre `<url>/launch#c=<codigo>`.
2. **La página `/launch` del microfront** lee `c` del fragmento, lo borra de la barra con `history.replaceState` y
   hace `POST /cuenti-auth/lanzamiento/canjear {"codigo":"<c>"}` **a su mismo origen**, con
   `Content-Type: application/json` y `X-Requested-With: cuenti`. `200` ⇒ entra a la aplicación; `401` ⇒ muestra
   «Abre reparaciones desde Cuenti». Escucha `hashchange`: si llega otro `#c=` (un padre que relanza un iframe),
   lo canjea.
3. **El servidor del microfront hace de proxy de exactamente dos rutas** hacia cuenti-auth:

    | El navegador llama | Se reenvía a |
    |---|---|
    | `POST /cuenti-auth/lanzamiento/canjear` | `${CUENTI_AUTH_URL}/lanzamiento/canjear` |
    | `POST /cuenti-auth/logout` | `${CUENTI_AUTH_URL}/logout` |

    Reenvía el cuerpo, `Content-Type`, `X-Requested-With`, `Origin` y `Cookie` tal cual, y agrega la IP del
    socket a `X-Forwarded-For`. Devuelve el estado, el cuerpo y **todos** los `Set-Cookie` sin tocarlos (nunca uno
    solo unido). Este proxy no usa la llave.

4. **cuenti-auth responde el canje** con datos para mostrar y la cookie `__Secure-cuenti_mf_<aud>` (`HttpOnly`,
   `Secure`, `SameSite=Lax`, `Domain` = el dominio del `Origin`; solo del host en `localhost`).
5. **Cada backend que sirve datos** (las páginas del servidor del front y la API) valida con su llave y la opción
   `aud`: el middleware reenvía **solo** la cookie `__Secure-cuenti_mf_<aud>` (nunca la de Cuenti) y rechaza
   cualquier identidad que no sea una sesión hija de ese `aud`.
6. **Si la API está en otro subdominio**, el navegador la llama con `credentials: 'include'` y
   `X-Requested-With: cuenti`, y la API responde CORS para el origen exacto del front, con credenciales (nunca `*`).
7. **Cierre de sesión desde el microfront**: `POST /cuenti-auth/logout` por el proxy. Cierra la sesión hija, la de
   Cuenti y las de los demás microfronts, y borra todas las cookies.
8. **Renderizado en el servidor**: el servidor del front puede reenviar la cookie hija a su propia API, con dos
   condiciones: no valida esa misma petición él mismo (**un solo validador**) y devuelve al navegador el
   `Set-Cookie` que respondió la API. Dos validadores rotan la cookie dos veces y el valor viejo, presentado de
   nuevo, cuenta como reuso: se revoca la sesión de Cuenti completa.

### La identidad que lee tu código

| Campo | Qué es | ¿Verificado? |
|---|---|---|
| `empresa` | `{id_empresa, nit_empresa, nombre_empresa, alias}` | sí, de la sesión de Cuenti |
| `usuario` | `{id_usuario, nombre, email, id_empleado}` | sí, de la sesión de Cuenti |
| `id_empresa`, `id_usuario` | los mismos identificadores en el primer nivel | sí |
| `telefono` | el teléfono del usuario, para notificaciones desde el servidor (nunca en un log) | sí |
| `extra` | las variables que mandó el front de Cuenti en el lanzamiento | **no** |
| `id_sucursal`, `id_empleado`, `gtm`, `contexto_verificado` | contexto del lanzamiento (`contexto_verificado` siempre `false`) | no |
| `sesion_hija`, `aud` | siempre `true` y tu `aud` | sí |

- **El tenant sale solo de la identidad.** La empresa y el NIT salen de `empresa` / `id_empresa`, nunca de un
  parámetro, encabezado o cuerpo del cliente.
- **Datos nuevos no necesitan otro middleware.** cuenti-auth agrega datos verificados dentro de `empresa` y
  `usuario`, y el front de Cuenti agrega variables dentro de `extra`; los middlewares los entregan completos.
- **Objetos ausentes.** Cada clave aparece solo cuando cuenti-auth la tiene. Una sesión hija creada antes de que
  existiera un dato no lo trae: responde `401` «Abre la aplicación desde Cuenti» y el siguiente lanzamiento lo
  trae.

## Ejemplos

### El botón en el front de Cuenti

=== "JavaScript (fetch)"

    ```js
    async function abrirMicrofront(aud, { idSucursal = null, idEmpleado = null, gtm = null, extra = null } = {}) {
      const r = await fetch('/cuenti-auth/lanzamiento', {
        method: 'POST', credentials: 'include',
        headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'cuenti' },
        body: JSON.stringify({ aud, id_sucursal: idSucursal, id_empleado: idEmpleado, gtm, extra }),
      });
      if (r.status === 401) throw new Error('Tu sesión terminó: vuelve a entrar');
      if (r.status === 429) throw new Error(`Espera ${r.headers.get('Retry-After')} s e intenta de nuevo`);
      if (!r.ok) throw new Error((await r.json().catch(() => ({}))).error || `lanzamiento: ${r.status}`);
      const { codigo, url } = await r.json();
      window.open(`${url}/launch#c=${encodeURIComponent(codigo)}`); // el código va en el fragmento, nunca en ?query
    }

    await abrirMicrofront('reparaciones', { idSucursal: 7, idEmpleado: 880, gtm: 'GMT-0500',
      extra: { modulo: 'ordenes', id_tercero: 5021 } });
    ```

=== "HTTP"

    ```http
    POST /cuenti-auth/lanzamiento HTTP/1.1
    Host: app.<dominio>
    Origin: https://app.<dominio>
    X-Requested-With: cuenti
    Content-Type: application/json
    Cookie: __Secure-cuenti_sid=<sid>

    {"aud":"reparaciones","id_sucursal":7,"id_empleado":880,"gtm":"GMT-0500","extra":{"modulo":"ordenes","id_tercero":5021}}
    ```

    ```http
    HTTP/1.1 200 OK
    Cache-Control: no-store
    Content-Type: application/json; charset=utf-8

    {"codigo":"<código>","exp":1796669966,"url":"https://reparaciones.<dominio>"}
    ```

=== "curl"

    ```bash
    curl -sS -i -X POST 'https://app.<dominio>/cuenti-auth/lanzamiento' \
      -H 'Cookie: __Secure-cuenti_sid=<sid>' \
      -H 'Origin: https://app.<dominio>' \
      -H 'X-Requested-With: cuenti' \
      -H 'Content-Type: application/json' \
      --data '{"aud":"reparaciones","extra":{"modulo":"ordenes"}}'
    ```

### El canje

Llega por el proxy del microfront; el `Origin` es el del microfront:

```http
POST /cuenti-auth/lanzamiento/canjear HTTP/1.1
Host: reparaciones.<dominio>
Origin: https://reparaciones.<dominio>
X-Requested-With: cuenti
Content-Type: application/json

{"codigo":"<código>"}
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8
Set-Cookie: __Secure-cuenti_mf_reparaciones=<valor>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax

{"id_empresa":149,"id_usuario":88,"id_sucursal":7,"id_empleado":880,"gtm":"GMT-0500","contexto_verificado":false,
 "expira":1799261906,"telefono":"573001112233",
 "empresa":{"alias":"E149","id_empresa":149,"nit_empresa":"900149","nombre_empresa":"Empresa 149"},
 "usuario":{"email":"ana@example.com","id_empleado":880,"id_usuario":88,"nombre":"Ana Perez"},
 "extra":{"id_tercero":5021,"modulo":"ordenes"}}
```

El mismo código otra vez: `401 {"error":"codigo_invalido"}`. La página puede usar estos datos para mostrar; el
backend toma la identidad **solo** de `/validar`.

### Página `/launch` y proxy de dos rutas

=== "Node.js"

    Sin dependencias; sirve en Express o en `node:http`. Móntalo **antes** de `express.json()` y de tus rutas:
    `app.use(cuentiLaunch())`.

    ```js
    // launch.js
    const BASE = process.env.CUENTI_AUTH_URL.replace(/\/+$/, '');
    const PROXY = { '/cuenti-auth/lanzamiento/canjear': '/lanzamiento/canjear', '/cuenti-auth/logout': '/logout' };

    const PAGINA = `<!doctype html><meta charset="utf-8"><meta name="referrer" content="no-referrer">
    <p id="msg">Abriendo…</p><script src="/cuenti/lanzar.js"></script>`;
    const SCRIPT = `(function () {
      var msg = document.getElementById('msg');
      function canjear() {
        var m = /(?:^#|&)c=([^&]+)/.exec(location.hash);
        history.replaceState(null, '', location.pathname + location.search);   // borra el código de la barra
        if (!m) { msg.textContent = 'Abre esta aplicación desde Cuenti.'; return; }
        fetch('/cuenti-auth/lanzamiento/canjear', { method: 'POST', credentials: 'same-origin',
          headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'cuenti' },
          body: JSON.stringify({ codigo: decodeURIComponent(m[1]) }) })
        .then(function (r) {
          if (r.ok) location.replace('/');
          else msg.textContent = r.status === 401 ? 'Abre esta aplicación desde Cuenti.' : 'Intenta de nuevo desde Cuenti.';
        });
      }
      window.addEventListener('hashchange', function () { if (/(?:^#|&)c=/.test(location.hash)) canjear(); });
      canjear();
    })();`;

    export function cuentiLaunch() {
      return async (req, res, next) => {
        const path = (req.originalUrl || req.url).split('?')[0];
        if (req.method === 'GET' && path === '/launch') {
          res.setHeader('Content-Type', 'text/html; charset=utf-8');
          return res.end(PAGINA);
        }
        if (req.method === 'GET' && path === '/cuenti/lanzar.js') {
          res.setHeader('Content-Type', 'text/javascript; charset=utf-8');
          return res.end(SCRIPT);
        }
        const destino = req.method === 'POST' && PROXY[path];
        if (!destino) return next();
        const chunks = [];
        for await (const c of req) chunks.push(c);
        const headers = {};
        for (const n of ['content-type', 'x-requested-with', 'origin', 'cookie']) if (req.headers[n]) headers[n] = req.headers[n];
        const xff = req.headers['x-forwarded-for'];
        headers['x-forwarded-for'] = xff ? `${xff}, ${req.socket.remoteAddress}` : req.socket.remoteAddress;
        try {
          const r = await fetch(BASE + destino, { method: 'POST', headers, body: Buffer.concat(chunks),
                                                 redirect: 'error', signal: AbortSignal.timeout(5000) });
          res.statusCode = r.status;
          const cookies = r.headers.getSetCookie();               // TODOS los Set-Cookie, sin tocarlos
          if (cookies.length) res.setHeader('Set-Cookie', cookies);
          for (const n of ['content-type', 'cache-control', 'retry-after']) {
            const v = r.headers.get(n);
            if (v) res.setHeader(n, v);
          }
          res.end(Buffer.from(await r.arrayBuffer()));
        } catch {
          res.statusCode = 503;
          res.setHeader('Content-Type', 'application/json');
          res.end('{"type":0,"message":"Servicio no disponible"}');
        }
      };
    }
    ```

=== "Go"

    Paquete `lanzar`, solo biblioteca estándar. Envuelve el resto de tu servidor:
    `http.ListenAndServe(":4321", lanzar.Handler(os.Getenv("CUENTI_AUTH_URL"), tuApp))`.

    ```go
    // Package lanzar sirve la página /launch de un microfront y el proxy de sus dos rutas hacia cuenti-auth.
    package lanzar

    import (
    	"bytes"
    	"io"
    	"net"
    	"net/http"
    	"time"
    )

    const pagina = `<!doctype html><meta charset="utf-8"><meta name="referrer" content="no-referrer">
    <p id="msg">Abriendo…</p><script src="/cuenti/lanzar.js"></script>`

    const script = `(function () {
      var msg = document.getElementById('msg');
      function canjear() {
        var m = /(?:^#|&)c=([^&]+)/.exec(location.hash);
        history.replaceState(null, '', location.pathname + location.search); // borra el código de la barra
        if (!m) { msg.textContent = 'Abre esta aplicación desde Cuenti.'; return; }
        fetch('/cuenti-auth/lanzamiento/canjear', { method: 'POST', credentials: 'same-origin',
          headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'cuenti' },
          body: JSON.stringify({ codigo: decodeURIComponent(m[1]) }) })
        .then(function (r) {
          if (r.ok) location.replace('/');
          else msg.textContent = r.status === 401 ? 'Abre esta aplicación desde Cuenti.' : 'Intenta de nuevo desde Cuenti.';
        });
      }
      window.addEventListener('hashchange', function () { if (/(?:^#|&)c=/.test(location.hash)) canjear(); });
      canjear();
    })();`

    // Handler atiende /launch, /cuenti/lanzar.js y el proxy; lo demás pasa a next.
    // authURL es CUENTI_AUTH_URL, sin barra final. Este proxy NO usa la llave de backend.
    func Handler(authURL string, next http.Handler) http.Handler {
    	destinos := map[string]string{
    		"/cuenti-auth/lanzamiento/canjear": "/lanzamiento/canjear",
    		"/cuenti-auth/logout":              "/logout",
    	}
    	cliente := &http.Client{
    		Timeout:       5 * time.Second,
    		CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
    	}
    	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    		switch {
    		case r.Method == http.MethodGet && r.URL.Path == "/launch":
    			w.Header().Set("Content-Type", "text/html; charset=utf-8")
    			io.WriteString(w, pagina)
    			return
    		case r.Method == http.MethodGet && r.URL.Path == "/cuenti/lanzar.js":
    			w.Header().Set("Content-Type", "text/javascript; charset=utf-8")
    			io.WriteString(w, script)
    			return
    		}
    		destino, ok := destinos[r.URL.Path]
    		if !ok || r.Method != http.MethodPost {
    			next.ServeHTTP(w, r)
    			return
    		}
    		cuerpo, err := io.ReadAll(io.LimitReader(r.Body, 64<<10))
    		if err != nil {
    			http.Error(w, `{"type":0,"message":"solicitud invalida"}`, http.StatusBadRequest)
    			return
    		}
    		req, err := http.NewRequestWithContext(r.Context(), http.MethodPost, authURL+destino, bytes.NewReader(cuerpo))
    		if err != nil {
    			noDisponible(w)
    			return
    		}
    		for _, n := range []string{"Content-Type", "X-Requested-With", "Origin", "Cookie"} { // tal como llegaron
    			if v := r.Header.Get(n); v != "" {
    				req.Header.Set(n, v)
    			}
    		}
    		ip, _, _ := net.SplitHostPort(r.RemoteAddr)
    		if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
    			ip = xff + ", " + ip
    		}
    		req.Header.Set("X-Forwarded-For", ip)
    		res, err := cliente.Do(req)
    		if err != nil || (res.StatusCode >= 300 && res.StatusCode < 400) {
    			if err == nil {
    				res.Body.Close()
    			}
    			noDisponible(w)
    			return
    		}
    		defer res.Body.Close()
    		for _, c := range res.Header.Values("Set-Cookie") { // TODOS los Set-Cookie, sin tocarlos
    			w.Header().Add("Set-Cookie", c)
    		}
    		for _, n := range []string{"Content-Type", "Cache-Control", "Retry-After"} {
    			if v := res.Header.Get(n); v != "" {
    				w.Header().Set(n, v)
    			}
    		}
    		w.WriteHeader(res.StatusCode)
    		io.Copy(w, res.Body)
    	})
    }

    func noDisponible(w http.ResponseWriter) {
    	w.Header().Set("Content-Type", "application/json")
    	w.WriteHeader(http.StatusServiceUnavailable)
    	io.WriteString(w, `{"type":0,"message":"Servicio no disponible"}`)
    }
    ```

### La API del microfront

Usa el middleware de [Proteger un backend](backend-validar.md#middleware-listo-para-copiar) con la opción `aud`.
El CORS con credenciales solo hace falta si el front y la API están en subdominios distintos, y va **antes** del
middleware.

=== "Go"

    ```go
    func main() {
    	front := "https://reparaciones.<dominio>"
    	guard, err := cuentiauth.New(cuentiauth.Config{
    		ValidarURL:     os.Getenv("CUENTI_AUTH_URL") + "/validar",
    		BackendKey:     os.Getenv("CUENTI_BACKEND_KEY"),
    		PublicOrigin:   "https://reparaciones-api.<dominio>",
    		AllowedOrigins: []string{front},
    		Aud:            os.Getenv("CUENTI_AUTH_AUD"), // "reparaciones": solo su cookie hija
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	api := http.NewServeMux()
    	api.HandleFunc("GET /api/ordenes", func(w http.ResponseWriter, r *http.Request) {
    		id, _ := cuentiauth.De(r.Context())
    		// empresa y usuario verificados; extra NO verificado (solo para la pantalla)
    		w.Header().Set("Content-Type", "application/json")
    		json.NewEncoder(w).Encode(map[string]any{
    			"nit":          id.Empresa["nit_empresa"],
    			"atendido_por": id.Usuario["nombre"],
    			"modulo":       id.Extra["modulo"],
    			"ordenes":      []any{},
    		})
    	})
    	http.Handle("/api/", corsConCredenciales(front, guard.Middleware(api)))
    	log.Fatal(http.ListenAndServe(":8081", nil))
    }

    // corsConCredenciales: origen exacto, con credenciales, nunca "*".
    func corsConCredenciales(front string, next http.Handler) http.Handler {
    	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    		if r.Header.Get("Origin") == front {
    			h := w.Header()
    			h.Set("Access-Control-Allow-Origin", front)
    			h.Set("Access-Control-Allow-Credentials", "true")
    			h.Set("Access-Control-Allow-Headers", "Content-Type, X-Requested-With")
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
    ```

=== "Node.js"

    ```js
    import express from 'express';
    import { cuentiAuth } from './cuenti-auth.js';

    const FRONT = 'https://reparaciones.<dominio>';
    const app = express();

    // CORS solo si el front está en otro subdominio: origen exacto, con credenciales, nunca "*"
    app.use('/api', (req, res, next) => {
      if (req.headers.origin === FRONT) {
        res.set('Access-Control-Allow-Origin', FRONT);
        res.set('Access-Control-Allow-Credentials', 'true');
        res.set('Access-Control-Allow-Headers', 'Content-Type, X-Requested-With');
        res.set('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
        res.vary('Origin');
      }
      if (req.method === 'OPTIONS' && req.headers['access-control-request-method']) return res.sendStatus(204);
      next();
    });

    app.use('/api', cuentiAuth({
      validarUrl: `${process.env.CUENTI_AUTH_URL}/validar`,
      backendKey: process.env.CUENTI_BACKEND_KEY,
      publicOrigin: 'https://reparaciones-api.<dominio>',
      allowedOrigins: [FRONT],
      aud: process.env.CUENTI_AUTH_AUD,                       // 'reparaciones': solo su cookie hija
    }));

    app.get('/api/ordenes', (req, res) => {
      const { empresa, usuario, extra } = req.cuenti;          // empresa y usuario verificados; extra NO
      res.json({ nit: empresa?.nit_empresa, atendido_por: usuario?.nombre, modulo: extra?.modulo, ordenes: [] });
    });

    app.listen(8081);
    ```

=== "Java"

    Registra el `CuentiAuthFilter` de [Proteger un backend](backend-validar.md#middleware-listo-para-copiar) con
    el `aud` como último argumento, y CORS con credenciales en Spring:

    ```java
    import com.ejemplo.pedidos.seguridad.CuentiAuthFilter;
    import com.fasterxml.jackson.databind.JsonNode;
    import java.util.List;
    import java.util.Map;
    import java.util.Set;
    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.boot.web.servlet.FilterRegistrationBean;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RequestAttribute;
    import org.springframework.web.bind.annotation.RestController;
    import org.springframework.web.servlet.config.annotation.CorsRegistry;
    import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

    @Configuration
    public class MicrofrontConfig implements WebMvcConfigurer {

        private static final String FRONT = "https://reparaciones.<dominio>";

        @Bean
        public FilterRegistrationBean<CuentiAuthFilter> cuentiAuthFilter(
                @Value("${CUENTI_AUTH_URL}") String authUrl,
                @Value("${CUENTI_BACKEND_KEY}") String backendKey,
                @Value("${CUENTI_AUTH_AUD}") String aud) {
            FilterRegistrationBean<CuentiAuthFilter> registro = new FilterRegistrationBean<>(new CuentiAuthFilter(
                    authUrl + "/validar", backendKey, "https://reparaciones-api.<dominio>",
                    Set.of(FRONT), Set.of(), aud));             // aud: solo su cookie hija
            registro.addUrlPatterns("/api/*");
            return registro;
        }

        @Override
        public void addCorsMappings(CorsRegistry registry) {
            registry.addMapping("/api/**")
                    .allowedOrigins(FRONT)                       // origen exacto, nunca "*"
                    .allowCredentials(true)
                    .allowedHeaders("Content-Type", "X-Requested-With")
                    .allowedMethods("GET", "POST", "PUT", "DELETE");
        }
    }

    @RestController
    class OrdenesController {
        @GetMapping("/api/ordenes")
        Map<String, Object> ordenes(@RequestAttribute(CuentiAuthFilter.ATRIBUTO) JsonNode cuenti) {
            return Map.of(
                    "nit", cuenti.path("empresa").path("nit_empresa").asText(),       // verificado
                    "atendido_por", cuenti.path("usuario").path("nombre").asText(),   // verificado
                    "modulo", cuenti.path("extra").path("modulo").asText(""),         // NO verificado
                    "ordenes", List.of());
        }
    }
    ```

El navegador del microfront llama a su API así:

```js
const r = await fetch('https://reparaciones-api.<dominio>/api/ordenes', {
  credentials: 'include',
  headers: { 'X-Requested-With': 'cuenti', 'Content-Type': 'application/json' },
});
if (r.status === 401) mostrar('Abre reparaciones desde Cuenti');
```

Lo que `/validar` le responde a la API (llave de la aplicación):

```json
{"valido":true,"tipo":"usuario","sesion":"9c12…b85e","id_empresa":149,"id_usuario":88,"id_sucursal":7,
 "sistema":null,"dispositivo":null,"degradada":false,
 "sesion_hija":true,"aud":"reparaciones","id_empleado":880,"gtm":"GMT-0500","telefono":"573001112233",
 "contexto_verificado":false,
 "empresa":{"alias":"E149","id_empresa":149,"nit_empresa":"900149","nombre_empresa":"Empresa 149"},
 "usuario":{"email":"ana@example.com","id_empleado":880,"id_usuario":88,"nombre":"Ana Perez"},
 "extra":{"id_tercero":5021,"modulo":"ordenes"},
 "limites":{"defecto":{"max":200,"ventana_s":60},"rutas":[]},"ttl_s":15}
```

Y lo que responde tu API:

```text
GET /api/ordenes  Cookie: __Secure-cuenti_sid=<sid>; __Secure-cuenti_mf_reparaciones=<valor>  X-Requested-With: cuenti
→ 200 {"nit":"900149","atendido_por":"Ana Perez","modulo":"ordenes","ordenes":[]}

GET /api/ordenes  Cookie: __Secure-cuenti_sid=<sid>          (solo la cookie de Cuenti)
→ 401 {"type":0,"message":"no autorizado","motivo":"sin_credencial"}

POST /api/ordenes  (sin Origin)
→ 403 {"type":0,"message":"origen no permitido"}

GET /api/ordenes  16 s después del logout en Cuenti
→ 401 {"type":0,"message":"no autorizado","motivo":"revocada"}
```

### Cerrar sesión desde el microfront

```js
await fetch('/cuenti-auth/logout', { method: 'POST', credentials: 'same-origin',
  headers: { 'X-Requested-With': 'cuenti' } });
location.replace('/launch');   // mostrará «Abre esta aplicación desde Cuenti»
```

```http
HTTP/1.1 204 No Content
Set-Cookie: __Secure-cuenti_sid=; Path=/; Domain=<dominio>; Max-Age=0; HttpOnly; Secure; SameSite=Lax
Set-Cookie: __Secure-cuenti_mf_reparaciones=; Path=/; Domain=<dominio>; Max-Age=0; HttpOnly; Secure; SameSite=Lax
```

### Desarrollo local sin el botón

Para tener una sesión hija real en un microfront que corre en tu equipo:

1. Pide que registren tu origen de desarrollo en `origenes` (por ejemplo `http://127.0.0.1:4321`). El front de
   Cuenti y el microfront no pueden compartir el nombre de host: las cookies ignoran el puerto.
2. Entra al front de Cuenti de pruebas con tu usuario.
3. Abre la consola del navegador (F12) **en la página de Cuenti** y ejecuta:

```js
const r = await fetch('/cuenti-auth/lanzamiento', {
  method: 'POST', credentials: 'include',
  headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'cuenti' },
  body: JSON.stringify({ aud: 'reparaciones', extra: { modulo: 'prueba' } }),
});
const { codigo } = await r.json();
window.open(`http://127.0.0.1:4321/launch#c=${encodeURIComponent(codigo)}`); // tu origen local
```

El código sale de **tu** sesión, como con el botón, vive 60 segundos y es de un solo uso: corre las dos partes
juntas, y otra vez para una sesión nueva. Solo abre una sesión como el usuario que entró; no hay forma de obtener la
de otro usuario.

### Prueba de aceptación

- [ ] Desde el botón de Cuenti, el microfront abre y carga datos de la empresa del usuario.
- [ ] Al recargar la página sigue funcionando (la cookie persiste).
- [ ] La misma URL `/launch#c=<código>` abierta otra vez muestra «Abre ... desde Cuenti» (un solo uso).
- [ ] Tras cerrar sesión en Cuenti, la API responde `401 revocada` en como mucho 15 segundos.
- [ ] Una escritura (`POST`/`DELETE`) desde el navegador a la API funciona con el CORS de arriba.
- [ ] El cierre de sesión desde el microfront cierra también Cuenti.

## Errores y casos borde

| Situación | Respuesta | Qué hacer |
|---|---|---|
| `aud` no registrado, desactivado o de tipo `api` | `400 {"error":"aud_desconocida"}` en `/lanzamiento` | pide registrar o activar la aplicación |
| `extra` anidado, con clave reservada o que parece secreta, más de 20 claves o más de 2 KB | `400 {"error":"extra_invalido"}` | aplana y renombra las claves |
| `id_sucursal` o `id_empleado` menor o igual a 0 | `400 {"error":"solicitud_invalida"}` | manda `null` o un valor positivo |
| Lanzamiento pedido desde un microfront | `403 {"error":"sesion_hija"}` | solo el front de Cuenti lanza |
| No hay ningún microfront activo | `404` en `/lanzamiento` | pide registrar la aplicación |
| Sin sesión de Cuenti | `401 {"type":0,"message":"sin sesion"}` en `/lanzamiento` | lleva al usuario al login |
| Código usado, vencido o mal formado; `Origin` que no es la URL ni un origen de la aplicación; sesión de Cuenti cerrada; aplicación desactivada; origen de red local por http | `401 {"error":"codigo_invalido"}` en el canje | vuelve a abrir desde Cuenti; pide registrar el origen; usa https |
| Canje sin `X-Requested-With: cuenti` | `403 {"type":0,"message":"origen no permitido"}` | manda el encabezado |
| Demasiados lanzamientos o canjes seguidos | `429` + `Retry-After` | espera los segundos indicados |
| Middleware: `503` y log `backend_no_autorizado` | llave mal copiada, o el origen de tu API no está en la URL ni en los orígenes de la aplicación | revisa `CUENTI_BACKEND_KEY` (47 caracteres) en el proceso en marcha; pide registrar el origen |
| Middleware: `401 invalida` justo después del lanzamiento | el navegador no guardó la cookie: el proxy no devolvió todos los `Set-Cookie`, o el host no es https | devuélvelos todos sin tocarlos; usa https |
| Middleware: `401 aud` | la identidad no es una sesión hija de este `aud` | revisa la opción `aud` |
| Middleware: `401 sin_credencial` | llegó solo la cookie de Cuenti, o ninguna | abre desde Cuenti |
| `GET /cuenti-auth/sesion/actual` con la cookie hija | `401 {"type":0,"message":"sin sesion"}` (o `403 sesion_hija`) | esa ruta es de la sesión de Cuenti: el microfront lee la identidad desde su backend |
| Túnel o hosting en un dominio de sufijo público compartido (túneles rápidos, subdominios gratuitos de plataformas) | la cookie queda solo del host | sirve front y API en el mismo host, o usa un dominio registrado con el equipo de plataforma |
| La pantalla dice que no carga, pero `/validar` respondió `200` | tu código falló después de la identidad | revisa tus logs; toma los datos de `empresa`, no de una consulta propia |
| Se revoca la sesión de Cuenti tras usar el microfront | el servidor del front reenvió la cookie a su API y ambos validaron | un solo validador por petición; reenvía el `Set-Cookie` de la API |
| Falta `empresa` o `usuario` en la identidad | sesión hija creada antes de que existiera ese dato | responde `401` «Abre la aplicación desde Cuenti» |

## Limitaciones

- `extra`, `id_sucursal`, `id_empleado` y `gtm` no están verificados (`contexto_verificado: false`).
- Una sesión hija nunca recibe `erp_token`: un microfront no llama al ERP como el usuario. Para eso, el
  [token corto](token-corto-apis.md) con una aplicación de tipo `api`.
- El front de Cuenti y un microfront locales no pueden compartir nombre de host (las cookies ignoran el puerto).
- Las cookies `__Secure-` exigen https (o `localhost`): un microfront servido por http en red local no puede canjear.
- Una sesión hija no puede pedir tokens cortos, lanzar otro microfront ni cambiar de usuario o de empresa
  (`403 sesion_hija`).
