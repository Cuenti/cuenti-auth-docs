# Login en el navegador

El usuario escribe su usuario (correo o celular), su país y su clave, y elige la empresa. Tu front llama a
cuenti-auth, cuenti-auth valida contra el ERP y responde los datos del usuario **sin ningún token**, más una cookie
`HttpOnly`. Desde ese momento el navegador manda la cookie solo y ningún JavaScript la puede leer. Con esa sesión tu
front sabe quién está conectado, tus backends preguntan a cuenti-auth quién hace cada petición y el usuario puede
cerrar su sesión.

Úsalo para todo login con usuario y clave desde un navegador. Para entrar con un código por WhatsApp o correo, mira
[Login con código OTP](login-otp.md); la sesión que resulta es la misma.

## Antes de empezar

- **Llama a cuenti-auth desde el mismo origen de tu front.** cuenti-auth está publicado en la ruta `/cuenti-auth/` de
  cada dominio permitido de Cuenti. Un front servido en `https://app.<dominio>` llama a
  `https://app.<dominio>/cuenti-auth/login`. Así la cookie es de primera parte (Safari y Firefox bloquean las cookies
  de terceros). No llames a `https://<auth-host>/cuenti-auth` desde el navegador: la cookie quedaría en otro dominio.
- **Tu front debe vivir en un host permitido**, porque la cookie depende del host de la petición:

    | Host del front | Cookie que recibe el navegador |
    |---|---|
    | subdominio de un dominio permitido de Cuenti, por https | `__Secure-cuenti_sid`, `Domain=<dominio>` (la reciben todos sus subdominios), `Secure`, `HttpOnly`, `SameSite=Lax` |
    | `localhost` o `127.0.0.1` (si el entorno lo permite) | `__Secure-cuenti_sid`, solo de ese host, `Secure`, `HttpOnly`, `SameSite=Lax` |
    | red local privada por http (`192.168.x.x`, `10.x.x.x`, `172.16-31.x.x`; si el entorno lo permite) | `cuenti_sid`, solo de ese host, `HttpOnly`, `SameSite=Lax`; la sesión queda atada a la IP del equipo |
    | cualquier otro | ninguna: `403 origen no permitido` |

    Si tu front va a vivir en un dominio nuevo, solicítalo al equipo de plataforma de Cuenti.

- **Protección CSRF.** Toda escritura (POST) debe llevar `X-Requested-With: cuenti` y un `Origin` permitido. El
  navegador pone `Origin` solo; el encabezado `X-Requested-With: cuenti` lo agrega tu código en cada `fetch`. Si
  falta cualquiera de los dos, la respuesta es `403 {"type":0,"message":"origen no permitido"}`. `GET /sesion/actual`
  no exige `Origin`, pero si viene debe ser permitido.
- **`credentials: 'include'`** en cada `fetch`, para que el navegador mande y guarde la cookie.
- No necesitas llave ni registro previo para el login.

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador (front)
    participant A as cuenti-auth
    participant E as ERP
    participant B as Tu backend

    N->>A: POST /cuenti-auth/empresas {usuario, pais}
    A->>E: consulta las empresas del usuario
    A-->>N: 200 [empresas] (o [] sin decir por qué)
    N->>A: POST /cuenti-auth/login {usuario, password, pais, id_empresa}
    A->>E: valida usuario y clave
    A-->>N: 200 {retorno, retorno_erp, sesion} + Set-Cookie (HttpOnly)
    Note over N: Al cargar cada página
    N->>A: GET /cuenti-auth/sesion/actual (cookie)
    A-->>N: 200 {retorno, retorno_erp, sesion} o 401 sin sesion
    N->>B: petición a tu API (cookie)
    B->>A: /validar (ver Proteger un backend)
    A-->>B: identidad del usuario
    N->>A: POST /cuenti-auth/logout
    A-->>N: 204 + cookie borrada
```

- La sesión vive en el servidor. La cookie solo lleva un identificador aleatorio (el *sid*) que no contiene datos.
- Una sesión vence tras **7 días sin uso** y, como máximo, **30 días después del login**. La respuesta del login
  trae los valores exactos en `sesion`; no los dejes fijos en tu código.
- **Rotación.** Cada cierto tiempo, una respuesta de cuenti-auth trae un `Set-Cookie` con un sid nuevo y el navegador
  lo guarda solo. El sid anterior sigue sirviendo durante un breve periodo de gracia, así que varias pestañas o
  peticiones en paralelo no tienen problema. Tu código no hace nada.
- Si cuenti-auth detecta que alguien sigue usando un sid ya reemplazado (una cookie copiada), cierra todas las
  sesiones nacidas de ese login y el usuario debe volver a entrar.

## Paso a paso

### 1. Listar las empresas del usuario

`POST /cuenti-auth/empresas` con el usuario (correo o celular) y el código de país.

```http
POST /cuenti-auth/empresas HTTP/1.1
Host: app.<dominio>
Origin: https://app.<dominio>
X-Requested-With: cuenti
Content-Type: application/json

{"usuario":"ana@example.com","pais":"57"}
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8

[{"alias":"E2","id_empresa":2,"id_empresa_padre":null,"iniciar_comanda":0,"nit_empresa":"9002","nombre_empresa":"Empresa 2"},
 {"alias":"E149","id_empresa":149,"id_empresa_padre":null,"iniciar_comanda":0,"nit_empresa":"900149","nombre_empresa":"Empresa 149"}]
```

Los campos son los que entrega el ERP (`id_empresa`, `nombre_empresa`, `nit_empresa`, `alias` y otros). Si el
usuario no existe o hubo demasiadas consultas, la respuesta es `[]`, sin decir cuál de las dos: muestra un mensaje
neutro como «No encontramos empresas para ese usuario».

### 2. Iniciar sesión

`POST /cuenti-auth/login` con:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `usuario` | string | sí | correo o celular, igual que en `/empresas` |
| `password` | string | sí | la clave del usuario |
| `pais` | string | sí | código de país sin `+`, por ejemplo `"57"` |
| `id_empresa` | número | sí | la empresa elegida en el paso 1 |
| `turnstile` | string | no | token de Cloudflare Turnstile, si tu front lo usa; cuenti-auth lo pasa al ERP |

```http
POST /cuenti-auth/login HTTP/1.1
Host: app.<dominio>
Origin: https://app.<dominio>
X-Requested-With: cuenti
Content-Type: application/json

{"usuario":"ana@example.com","password":"<clave>","pais":"57","id_empresa":149}
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8
Set-Cookie: __Secure-cuenti_sid=<sid>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax

{"type":1,
 "retorno":{"alias":"E149","email_usuario":"ana@example.com","es_contador":0,"id_empresa":149,"id_usuario":88,
            "nombre":"Ana Perez","nombre_empresa":"Empresa 149","usuario":88},
 "retorno_erp":{"alias":"E149",
                "datos_empleado":[{"id_empleado":880,"id_sucursal":7,"id_usuario_portal":88,"nombre_completo":"Ana Perez"}],
                "id_empresa":149,"id_usuario":88,"nit_empresa":"900149","nombre":"Ana Perez","nombre_empresa":"Empresa 149",
                "permisosLista":"[]","permisosUsuario":"[{\"es_activo\":1,\"id_lista_permisos\":1}]","telefono":"573001112233"},
 "sesion":{"expira_inactividad_s":604800,"expira_absoluta":"2027-01-06T18:56:29Z"}}
```

| Campo | Qué es |
|---|---|
| `retorno` | datos del usuario y de la empresa, tal como los entrega el ERP |
| `retorno_erp` | permisos, datos del empleado y otros datos del ERP |
| `sesion.expira_inactividad_s` | segundos sin uso tras los que vence la sesión |
| `sesion.expira_absoluta` | fecha y hora (RFC 3339, UTC) en que vence sí o sí |
| `sesion.degradada` | solo aparece, con `true`, si la sesión se abrió con el ERP caído (ver [ERP caído](erp-caido.md)) |

La respuesta nunca trae `token`, `clave` ni ninguna `segunda_clave`. El login puede tardar unos segundos porque
consulta al ERP: muestra un indicador de carga y no reenvíes el formulario mientras esperas.

El mismo login desde otro host cambia solo la cookie:

```text
Host: localhost        → Set-Cookie: __Secure-cuenti_sid=<sid>; Path=/; Max-Age=604800; HttpOnly; Secure; SameSite=Lax
Host: 192.168.1.20     → Set-Cookie: cuenti_sid=<sid>; Path=/; Max-Age=604800; HttpOnly; SameSite=Lax
Host: otro.example     → 403 {"type":0,"message":"origen no permitido"}
```

### 3. Leer la sesión al cargar cada página

`GET /cuenti-auth/sesion/actual` con la cookie. Es la fuente de verdad: llámalo al cargar cada página protegida en
vez de confiar en lo que guardaste antes.

```http
GET /cuenti-auth/sesion/actual HTTP/1.1
Host: app.<dominio>
X-Requested-With: cuenti
Cookie: __Secure-cuenti_sid=<sid>
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8

{"type":1,"retorno":{...igual que el login...},"retorno_erp":{...},"sesion":{"expira_inactividad_s":604800,"expira_absoluta":"2027-01-06T18:56:29Z"}}
```

Sin sesión válida:

```http
HTTP/1.1 401 Unauthorized
Set-Cookie: __Secure-cuenti_sid=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax

{"type":0,"message":"sin sesion"}
```

Un `401` significa «manda al login». Cualquier otro error (por ejemplo `503`) **no** es un cierre de sesión: muestra
un error y deja reintentar.

### 4. Rotación de la cookie

No hay nada que hacer. Cuando toca rotar, la respuesta trae un `Set-Cookie` nuevo y el navegador lo guarda:

```http
HTTP/1.1 200 OK
Set-Cookie: __Secure-cuenti_sid=<sid nuevo>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax
```

Cuando la rotación ocurre en una petición a tu backend, el guard de tu backend la copia como `Set-Cookie` (ver
[Proteger un backend](backend-validar.md)).

### 5. Cerrar sesión

- `POST /cuenti-auth/logout`: cierra la sesión de este navegador. Responde `204` y borra la cookie. Sin cookie también
  responde `204`.
- `POST /cuenti-auth/logout/todas`: cierra todas las sesiones de este usuario en esta empresa, también las de otros
  navegadores. Responde igual.

Ambos cierran además las sesiones de los microfronts y los tokens cortos nacidos de esas sesiones.

```http
POST /cuenti-auth/logout HTTP/1.1
Host: app.<dominio>
Origin: https://app.<dominio>
X-Requested-With: cuenti
Cookie: __Secure-cuenti_sid=<sid>
```

```http
HTTP/1.1 204 No Content
Cache-Control: no-store
Set-Cookie: __Secure-cuenti_sid=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax
```

Después de `/logout/todas`, cualquier otra sesión de ese usuario en esa empresa responde
`401 {"type":0,"message":"sin sesion"}`.

## Ejemplos

### Módulo de sesión para el front

Un módulo completo que cubre el ciclo de vida: listar empresas, iniciar sesión, leer la sesión al cargar, llamar a
tus APIs mandando al login ante un `401`, y cerrar sesión. Las páginas [Login con código OTP](login-otp.md) y
[Cambio de usuario y de empresa](cambio-usuario-y-empresa.md) reutilizan su función `llamar`.

=== "JavaScript (fetch)"

    ```js
    // sesion.js: sesión del navegador con cuenti-auth.
    // cuenti-auth se llama en el mismo origen del front (ruta /cuenti-auth/),
    // así la cookie HttpOnly es de primera parte. Nunca la lees desde JS.
    const BASE = '/cuenti-auth';
    const RUTA_LOGIN = '/login';
    const TIEMPO_MAXIMO_MS = 30000;

    let actual = null; // { retorno, retorno_erp, sesion } de la última respuesta

    export class ErrorCuentiAuth extends Error {
      constructor(status, mensaje, retryAfter = null) {
        super(mensaje);
        this.status = status;         // 0 = sin conexión
        this.retryAfter = retryAfter; // segundos, solo en 429
      }
    }

    // Llamada base a cuenti-auth: cookie incluida y cabecera CSRF siempre.
    export async function llamar(ruta, { metodo = 'GET', cuerpo } = {}) {
      const headers = { 'X-Requested-With': 'cuenti' };
      if (cuerpo !== undefined) headers['Content-Type'] = 'application/json';
      let r;
      try {
        r = await fetch(BASE + ruta, {
          method: metodo,
          credentials: 'include',
          headers,
          body: cuerpo === undefined ? undefined : JSON.stringify(cuerpo),
          signal: AbortSignal.timeout(TIEMPO_MAXIMO_MS),
        });
      } catch {
        throw new ErrorCuentiAuth(0, 'No hay conexión con el servidor. Intenta de nuevo.');
      }
      const datos = r.status === 204 ? null : await r.json().catch(() => null);
      const ra = Number(r.headers.get('Retry-After'));
      return { status: r.status, datos, retryAfter: ra > 0 ? ra : null };
    }

    function esperar(retryAfter) {
      return retryAfter ? `Intenta de nuevo en ${retryAfter} s.` : 'Intenta de nuevo más tarde.';
    }

    // Convierte una respuesta de error de cuenti-auth en una excepción con mensaje para el usuario.
    export function error(status, datos, retryAfter) {
      if (status === 429) return new ErrorCuentiAuth(429, `Demasiados intentos. ${esperar(retryAfter)}`, retryAfter);
      return new ErrorCuentiAuth(status, datos?.message ?? 'Servicio no disponible');
    }

    export function sesionActual() {
      return actual;
    }

    export function guardarSesion(datos) {
      actual = datos;
      return datos;
    }

    // 1. Empresas del usuario. [] si no existe o hubo demasiadas consultas (no se distingue).
    export async function listarEmpresas(usuario, pais) {
      const { status, datos, retryAfter } = await llamar('/empresas', { metodo: 'POST', cuerpo: { usuario, pais } });
      if (status !== 200 || !Array.isArray(datos)) throw error(status, datos, retryAfter);
      return datos;
    }

    // 2. Login con clave. Devuelve { retorno, retorno_erp, sesion }; la cookie la guarda el navegador.
    export async function iniciarSesion({ usuario, password, pais, idEmpresa, turnstile }) {
      const cuerpo = { usuario, password, pais, id_empresa: idEmpresa };
      if (turnstile) cuerpo.turnstile = turnstile;
      const { status, datos, retryAfter } = await llamar('/login', { metodo: 'POST', cuerpo });
      if (status === 200) return guardarSesion(datos);
      throw error(status, datos, retryAfter); // 401 "Usuario o contraseña incorrectos", 429, 503...
    }

    // 3. Al cargar cada página protegida. null si no hay sesión (ya se redirigió al login).
    export async function cargarSesion() {
      const { status, datos, retryAfter } = await llamar('/sesion/actual');
      if (status === 200) return guardarSesion(datos);
      if (status === 401) {
        irAlLogin();
        return null;
      }
      // 503 u otro: no es un cierre de sesión; deja que la página muestre el error y reintente
      throw error(status, datos, retryAfter);
    }

    // Manda al login recordando dónde estaba el usuario.
    export function irAlLogin({ recordar = true } = {}) {
      actual = null;
      if (location.pathname === RUTA_LOGIN) return; // evita bucles
      const volver = location.pathname + location.search;
      location.assign(recordar ? `${RUTA_LOGIN}?volver=${encodeURIComponent(volver)}` : RUTA_LOGIN);
    }

    // Tras un login correcto: a dónde volver. Solo rutas del mismo sitio (evita redirecciones abiertas).
    export function destinoTrasLogin() {
      const v = new URLSearchParams(location.search).get('volver');
      return v && v.startsWith('/') && !v.startsWith('//') && !v.startsWith('/\\') ? v : '/';
    }

    // 4. Llamadas a tus APIs protegidas con la cookie. Un 401 manda al login.
    export async function apiFetch(url, opciones = {}) {
      const headers = new Headers(opciones.headers);
      headers.set('X-Requested-With', 'cuenti');
      const r = await fetch(url, { ...opciones, headers, credentials: 'include' });
      if (r.status === 401) {
        irAlLogin();
        throw new ErrorCuentiAuth(401, 'Tu sesión terminó. Vuelve a iniciar sesión.');
      }
      if (r.status === 429) {
        const ra = Number(r.headers.get('Retry-After'));
        throw new ErrorCuentiAuth(429, `Demasiadas solicitudes. ${esperar(ra > 0 ? ra : null)}`, ra > 0 ? ra : null);
      }
      return r;
    }

    // 5. Cerrar sesión (todas = también en otros navegadores, misma empresa).
    export async function cerrarSesion({ todas = false } = {}) {
      try {
        await llamar(todas ? '/logout/todas' : '/logout', { metodo: 'POST', cuerpo: {} });
      } finally {
        irAlLogin({ recordar: false });
      }
    }
    ```

    Página de login:

    ```js
    import { listarEmpresas, iniciarSesion, destinoTrasLogin } from './sesion.js';

    const form = document.querySelector('#login');

    form.usuario.addEventListener('change', async () => {
      try {
        const empresas = await listarEmpresas(form.usuario.value.trim(), form.pais.value);
        form.empresa.replaceChildren(...empresas.map((e) => new Option(e.nombre_empresa, e.id_empresa)));
        if (empresas.length === 0) mostrarError('No encontramos empresas para ese usuario.');
      } catch (e) {
        mostrarError(e.message);
      }
    });

    form.addEventListener('submit', async (ev) => {
      ev.preventDefault();
      form.entrar.disabled = true; // el login consulta al ERP y puede tardar unos segundos
      try {
        const s = await iniciarSesion({
          usuario: form.usuario.value.trim(),
          password: form.password.value,
          pais: form.pais.value,
          idEmpresa: Number(form.empresa.value),
        });
        if (s.sesion.degradada) sessionStorage.setItem('aviso', 'Algunas funciones pueden no estar disponibles.');
        location.assign(destinoTrasLogin());
      } catch (e) {
        mostrarError(e.message); // mismo mensaje para clave mala y usuario inexistente
      } finally {
        form.entrar.disabled = false;
      }
    });
    ```

    Página protegida:

    ```js
    import { cargarSesion, apiFetch, cerrarSesion } from './sesion.js';

    try {
      const s = await cargarSesion(); // null: ya se fue al login
      if (s) {
        pintarUsuario(s.retorno.nombre, s.retorno.nombre_empresa);
        const r = await apiFetch('https://api.<dominio>/pedidos'); // 401 => login
        pintarPedidos(await r.json());
      }
    } catch (e) {
      mostrarError(e.message); // 503 o sin conexión: la sesión sigue, ofrece reintentar
    }

    document.querySelector('#salir').addEventListener('click', () => cerrarSesion());
    ```

=== "curl"

    ```bash
    # En el navegador, cuenti-auth se llama en el mismo origen del front.
    BASE='https://app.<dominio>/cuenti-auth'
    ORIGEN='https://app.<dominio>'
    # curl guarda aquí la cookie de sesión
    JAR=cookies.txt

    # 1. Empresas del usuario
    curl -sS -X POST "$BASE/empresas" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti' -H 'Content-Type: application/json' \
      --data '{"usuario":"ana@example.com","pais":"57"}'

    # 2. Login (la clave va en un archivo para no dejarla en el historial del shell)
    cat > login.json <<'EOF'
    {"usuario":"ana@example.com","password":"<clave>","pais":"57","id_empresa":149}
    EOF
    curl -sS -i -X POST "$BASE/login" -c "$JAR" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti' -H 'Content-Type: application/json' \
      --data @login.json

    # 3. Sesión actual (-c también: si la cookie rota, curl guarda la nueva)
    curl -sS -i "$BASE/sesion/actual" -b "$JAR" -c "$JAR" -H 'X-Requested-With: cuenti'

    # 4. Cerrar sesión (o /logout/todas)
    curl -sS -i -X POST "$BASE/logout" -b "$JAR" -c "$JAR" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti'
    ```

!!! tip "Tus APIs en otro subdominio"
    La cookie lleva `Domain=<dominio>`, así que el navegador también la manda a `https://api.<dominio>` cuando usas
    `credentials: 'include'`. Como es otro origen, ese backend debe responder CORS con credenciales para el origen de
    tu front. Cómo validar la cookie del lado del backend está en [Proteger un backend](backend-validar.md).

## Errores y casos borde

| Situación | Respuesta | Qué hacer |
|---|---|---|
| Clave incorrecta o usuario inexistente | `401 {"type":0,"message":"Usuario o contraseña incorrectos"}` (mismo mensaje a propósito) | mostrar el mensaje; no distinguir los dos casos |
| Varios intentos fallidos o demasiados logins | `429 {"type":0,"message":"Demasiados intentos","retry_after_s":N}` + `Retry-After: N` | mostrar la espera; no reintentar en bucle. Mientras dura el bloqueo también se rechaza la clave correcta |
| Falta `X-Requested-With: cuenti`, `Origin` no permitido o host sin cookie | `403 {"type":0,"message":"origen no permitido"}` | agregar la cabecera y servir el front desde un host permitido |
| Faltan campos (`usuario`, `password`, `pais`, `id_empresa`) | `400 {"type":0,"message":"solicitud invalida"}` | completar el cuerpo |
| El cuerpo no es JSON | `400 {"type":0,"message":"json invalido"}` | mandar JSON con `Content-Type: application/json` |
| El ERP no responde y no se pudo abrir sesión | `503 {"type":0,"message":"Servicio no disponible"}` | reintentar más tarde; ver [ERP caído](erp-caido.md) |
| El ERP no responde pero la sesión se pudo abrir | `200` con `"sesion":{...,"degradada":true}` | la sesión sirve; avisa al usuario si quieres ([ERP caído](erp-caido.md)) |
| Sin cookie, vencida, cerrada en otra pestaña o reemplazada por un cambio de usuario o empresa | `401 {"type":0,"message":"sin sesion"}` en `/sesion/actual`, con `Set-Cookie` que borra la cookie | ir al login |
| `/sesion/actual` llamado con la sesión de un microfront | `403 {"type":0,"message":"sesion_hija"}` | un microfront lee su sesión como se explica en [Microfronts](microfront.md) |
| Problema temporal de cuenti-auth | `503 {"type":0,"message":"Servicio no disponible"}` en `/sesion/actual` | no es un cierre de sesión; reintentar |
| La respuesta con la cookie rotada no llegó al navegador | ninguna en especial | nada: la próxima petición con la cookie anterior recibe otra cookie nueva |
| Una cookie copiada se usa después de rotar | se cierran todas las sesiones de ese login; `401 sin sesion` en `/sesion/actual` | el usuario vuelve a entrar |
| Varias pestañas o peticiones en paralelo | ninguna en especial | sin problema; el periodo de gracia de la rotación las cubre |
| Otro sitio de un subdominio hermano dejó otra cookie con el mismo nombre | `401` en tus backends si las dos cookies son de sesiones distintas | volver a iniciar sesión |
| Front en red local por http y el equipo cambia de IP | la sesión deja de valer | volver a iniciar sesión |

## Limitaciones

- La cookie solo se emite para hosts permitidos de Cuenti, `localhost` o red local (según el entorno). Un front en
  otro dominio debe pasar por la ruta `/cuenti-auth/` de un dominio permitido.
- En desarrollo local, front y microfront no deben compartir el nombre de host (las cookies ignoran el puerto). Por
  ejemplo, el front en `localhost:8383` y el microfront en `127.0.0.1:4321`.
- `/empresas` no dice si el usuario existe; responde `[]`. Es intencional.
- `retorno` y `retorno_erp` son lo que entrega el ERP, sin secretos. cuenti-auth no garantiza otros campos que los
  documentados.
- Una sesión dura como máximo 30 días desde el login, aunque se use todos los días; después hay que volver a entrar.
- `/logout/todas` cierra las sesiones del usuario en **esa** empresa. No alcanza sus sesiones en otras empresas ni los
  [tokens de integración](integraciones-terceros.md). Para un cierre total, solicítalo al equipo de plataforma de
  Cuenti.
