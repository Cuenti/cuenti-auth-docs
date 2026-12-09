# Cambio de usuario y de empresa

Dos operaciones que cambian la sesión del navegador sin volver a escribir la clave:

- **Cambio de usuario con PIN** (`POST /sesion/cambiar-usuario`). En un equipo compartido, como un punto de venta,
  otro empleado de la **misma empresa** toma el control escribiendo su segunda clave (PIN). La sesión anterior se
  cierra y se abre una del empleado del PIN.
- **Cambio de empresa** (`GET /sesion/empresas` y `POST /sesion/cambiar-empresa`). Un usuario que pertenece a varias
  empresas pasa a otra sin escribir la clave.

En los dos casos la sesión anterior queda cerrada (con las sesiones de sus microfronts y sus tokens cortos) y el
navegador recibe una cookie nueva. Úsalos desde el front principal de Cuenti; no desde un microfront.

## Antes de empezar

- Necesitas una sesión de navegador abierta con [Login en el navegador](login-navegador.md) o
  [Login con código OTP](login-otp.md). La sesión de un microfront no puede cambiar de usuario ni de empresa
  (`403 sesion_hija`).
- Las mismas reglas de todo POST del navegador: `credentials: 'include'`, `X-Requested-With: cuenti` y un `Origin`
  permitido.
- No necesitas llave ni registro previo. Del lado del ERP no tienes que hacer nada: cuenti-auth se coordina con él.

## Cómo funciona

### Cambio de usuario con PIN

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador (front)
    participant A as cuenti-auth
    participant E as ERP

    N->>A: POST /cuenti-auth/sesion/cambiar-usuario {segunda_clave, id_sucursal} (cookie de Ana)
    A->>E: comprueba el PIN con la sesión actual
    alt PIN correcto
        A-->>N: 200 {"type":1,"retorno":...} + Set-Cookie (sesión de Luis)
        Note over A: la sesión de Ana queda cerrada
        N->>A: GET /cuenti-auth/sesion/actual (cookie nueva)
        A-->>N: 200 datos de Luis
    else PIN incorrecto
        A-->>N: 200 {"type":0,"message":"..."}
        Note over N: la sesión de Ana sigue igual
    end
```

### Cambio de empresa

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador (front)
    participant A as cuenti-auth
    participant E as ERP

    N->>A: GET /cuenti-auth/sesion/empresas (cookie)
    A->>E: empresas del usuario de la sesión
    A-->>N: 200 {"empresas":[...]}
    N->>A: POST /cuenti-auth/sesion/cambiar-empresa {id_empresa}
    A->>E: vuelve a consultar la lista y confirma el cambio
    Note over A,E: la confirmación va de servidor a servidor, nunca pasa por el navegador
    A-->>N: 200 {retorno, retorno_erp, sesion} + Set-Cookie (nueva empresa)
    Note over A: la sesión anterior queda cerrada
```

El usuario y la lista de empresas nunca salen del navegador: cuenti-auth los toma de la sesión y del ERP, y vuelve a
comprobar la lista justo antes de cambiar. Un `id_empresa` manipulado en el navegador no sirve.

## Paso a paso

### Cambio de usuario con PIN

1. El front manda `POST /cuenti-auth/sesion/cambiar-usuario` con la cookie actual y:

    | Campo | Tipo | Obligatorio | Descripción |
    |---|---|---|---|
    | `segunda_clave` | string | sí | el PIN del empleado que toma el control: de 4 a 32 caracteres, sin espacios (otro formato se responde como PIN incorrecto) |
    | `id_sucursal` | número | sí | la sucursal del equipo |

    ```http
    POST /cuenti-auth/sesion/cambiar-usuario HTTP/1.1
    Host: app.<dominio>
    Origin: https://app.<dominio>
    X-Requested-With: cuenti
    Content-Type: application/json
    Cookie: __Secure-cuenti_sid=<sid de Ana>

    {"segunda_clave":"<PIN>","id_sucursal":7}
    ```

2. **PIN correcto**: `200` con `"type":1`, la respuesta del ERP en `retorno` y un `Set-Cookie` nuevo. La nueva sesión
   es del empleado del PIN, en la misma empresa.

    ```http
    HTTP/1.1 200 OK
    Cache-Control: no-store
    Content-Type: application/json; charset=utf-8
    Set-Cookie: __Secure-cuenti_sid=<sid nuevo>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax

    {"type":1,
     "retorno":{"consecutivos":[{"id_consecutivo":1,"prefijo":"FE"}],"consecutivos_empleado":[],
                "datos_empleado":[{"id_empleado":910,"id_sucursal":7,"id_usuario_portal":91,"nombre_completo":"Luis Gomez"}]}}
    ```

3. Recarga los datos de la sesión con `GET /cuenti-auth/sesion/actual`: trae `retorno` y `retorno_erp` del empleado
   nuevo, con la misma forma que el login.
4. **PIN incorrecto**: también `200`, pero con `"type":0` y el mensaje del ERP. La sesión actual sigue intacta.

    ```http
    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8

    {"type":0,"message":"Segunda clave incorrecta"}
    ```

!!! warning "Revisa `type`, no solo el código HTTP"
    En el cambio de usuario, un PIN incorrecto responde `200`. El cambio solo ocurrió si `type` es `1`.

### Cambio de empresa

1. Pide la lista de empresas del usuario de la sesión: `GET /cuenti-auth/sesion/empresas`. `actual: true` marca la
   empresa de la sesión.

    ```http
    GET /cuenti-auth/sesion/empresas HTTP/1.1
    Host: app.<dominio>
    X-Requested-With: cuenti
    Cookie: __Secure-cuenti_sid=<sid>
    ```

    ```http
    HTTP/1.1 200 OK
    Cache-Control: no-store
    Content-Type: application/json; charset=utf-8

    {"empresas":[{"id_empresa":2,"nombre_empresa":"Empresa 2","nit_empresa":"9002","alias":"","actual":false},
                 {"id_empresa":149,"nombre_empresa":"Empresa 149","nit_empresa":"900149","alias":"","actual":true}]}
    ```

    Cada empresa trae solo estos cinco campos. Hoy `alias` llega vacío.

2. El usuario elige y el front manda `POST /cuenti-auth/sesion/cambiar-empresa` con `{"id_empresa": <id>}`.

    ```http
    POST /cuenti-auth/sesion/cambiar-empresa HTTP/1.1
    Host: app.<dominio>
    Origin: https://app.<dominio>
    X-Requested-With: cuenti
    Content-Type: application/json
    Cookie: __Secure-cuenti_sid=<sid>

    {"id_empresa":2}
    ```

3. cuenti-auth vuelve a consultar la lista al ERP, confirma el cambio con el ERP de servidor a servidor, crea la sesión
   nueva y cierra la anterior. La respuesta es la de un login en la empresa destino, más `Set-Cookie`:

    ```http
    HTTP/1.1 200 OK
    Cache-Control: no-store
    Content-Type: application/json; charset=utf-8
    Set-Cookie: __Secure-cuenti_sid=<sid nuevo>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax

    {"type":1,
     "retorno":{"alias":"E2","id_empresa":2,"id_usuario":88,"nombre":"Ana Perez","nombre_empresa":"Empresa 2"},
     "retorno_erp":{"id_empresa":2,"id_usuario":88,"nit_empresa":"9002"},
     "sesion":{"expira_inactividad_s":604800,"expira_absoluta":"2027-01-06T18:57:50Z"}}
    ```

4. Reemplaza los datos de la sesión con esta respuesta y recarga la aplicación: todo lo que tenías en pantalla era de
   la empresa anterior. La cookie anterior ya no sirve: responde `401 {"type":0,"message":"sin sesion"}` con un
   `Set-Cookie` que la borra.

## Ejemplos

=== "JavaScript (fetch)"

    ```js
    // cambios.js: cambio de usuario y de empresa. Usa el módulo de sesión
    // (ver "Módulo de sesión para el front" en Login en el navegador).
    import { llamar, error, guardarSesion, cargarSesion, irAlLogin, ErrorCuentiAuth } from './sesion.js';

    // Cambio de usuario con PIN. Devuelve la sesión nueva, o lanza ErrorCuentiAuth.
    export async function cambiarUsuario(pin, idSucursal) {
      const { status, datos, retryAfter } = await llamar('/sesion/cambiar-usuario', {
        metodo: 'POST',
        cuerpo: { segunda_clave: pin, id_sucursal: idSucursal },
      });
      if (status === 200 && datos?.type === 1) return cargarSesion(); // datos completos del empleado nuevo
      if (status === 200) throw new ErrorCuentiAuth(200, datos?.message ?? 'No se pudo cambiar de usuario'); // la sesión sigue
      if (status === 401) {
        irAlLogin();
        return null;
      }
      throw error(status, datos, retryAfter); // 429 (PIN malos), 403 sesion_hija, 503
    }

    // Empresas del usuario de la sesión: [{ id_empresa, nombre_empresa, nit_empresa, alias, actual }]
    export async function empresasDeLaSesion() {
      const { status, datos, retryAfter } = await llamar('/sesion/empresas');
      if (status === 200) return datos.empresas;
      if (status === 401) {
        irAlLogin();
        return [];
      }
      throw error(status, datos, retryAfter);
    }

    // Cambio de empresa. Devuelve la sesión nueva (misma forma que /login).
    export async function cambiarEmpresa(idEmpresa) {
      const { status, datos, retryAfter } = await llamar('/sesion/cambiar-empresa', {
        metodo: 'POST',
        cuerpo: { id_empresa: idEmpresa },
      });
      if (status === 200) return guardarSesion(datos);
      if (status === 401) {
        irAlLogin();
        return null;
      }
      if (datos?.error === 'misma_empresa') throw new ErrorCuentiAuth(400, 'Ya estás en esa empresa.');
      if (datos?.error === 'empresa_no_permitida') throw new ErrorCuentiAuth(403, 'No tienes acceso a esa empresa.');
      throw error(status, datos, retryAfter); // 429, 503: nada cambió
    }
    ```

    Uso:

    ```js
    import { cambiarUsuario, empresasDeLaSesion, cambiarEmpresa } from './cambios.js';

    // Selector de empresas
    const empresas = await empresasDeLaSesion();
    selector.replaceChildren(
      ...empresas.map((e) => new Option(e.nombre_empresa, e.id_empresa, false, e.actual)),
    );
    selector.addEventListener('change', async () => {
      try {
        const s = await cambiarEmpresa(Number(selector.value));
        if (s) location.assign('/'); // recarga: lo que había en pantalla era de la otra empresa
      } catch (e) {
        mostrarError(e.message);
      }
    });

    // Cambio de cajero
    formPin.addEventListener('submit', async (ev) => {
      ev.preventDefault();
      try {
        const s = await cambiarUsuario(formPin.pin.value, idSucursalDelEquipo);
        if (s) pintarUsuario(s.retorno.nombre);
      } catch (e) {
        mostrarError(e.message); // PIN incorrecto: la sesión anterior sigue
      } finally {
        formPin.reset();
      }
    });
    ```

=== "curl"

    ```bash
    BASE='https://app.<dominio>/cuenti-auth'
    ORIGEN='https://app.<dominio>'
    # con la cookie de un login previo
    JAR=cookies.txt

    # Cambio de usuario con PIN (-c: guarda la cookie nueva)
    curl -sS -i -X POST "$BASE/sesion/cambiar-usuario" -b "$JAR" -c "$JAR" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti' -H 'Content-Type: application/json' \
      --data '{"segunda_clave":"<PIN>","id_sucursal":7}'

    # Datos del empleado nuevo
    curl -sS "$BASE/sesion/actual" -b "$JAR" -c "$JAR" -H 'X-Requested-With: cuenti'

    # Empresas del usuario de la sesión
    curl -sS "$BASE/sesion/empresas" -b "$JAR" -c "$JAR" -H 'X-Requested-With: cuenti'

    # Cambio de empresa
    curl -sS -i -X POST "$BASE/sesion/cambiar-empresa" -b "$JAR" -c "$JAR" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti' -H 'Content-Type: application/json' \
      --data '{"id_empresa":2}'
    ```

!!! tip "Varias pestañas abiertas"
    Tras un cambio, las demás pestañas siguen mostrando al usuario o la empresa anteriores hasta su próxima petición,
    que recibe la cookie nueva. Si tu front guarda estado por pestaña, vuelve a llamar a `GET /sesion/actual` cuando
    la pestaña recupera el foco y recarga si cambió `id_usuario` o `id_empresa`.

## Errores y casos borde

### Cambio de usuario

| Situación | Respuesta | Qué hacer |
|---|---|---|
| PIN incorrecto | `200 {"type":0,"message":"Segunda clave incorrecta"}` (o el mensaje del ERP) | mostrar el mensaje; la sesión actual sigue |
| PIN correcto pero el ERP no entregó los datos del empleado | `200 {"type":0,"message":"No se pudo cambiar de usuario"}` | reintentar; la sesión actual sigue |
| Varios PIN incorrectos o demasiados intentos | `429 {"type":0,"message":"Demasiados intentos","retry_after_s":N}` + `Retry-After` | mostrar la espera; no reintentar en bucle |
| Llamado desde un microfront | `403 {"type":0,"message":"sesion_hija"}` | el usuario solo se cambia en el front principal |
| Sin sesión, o la cookie ya fue reemplazada por un cambio anterior | `401 {"type":0,"message":"sin sesion"}` | ir al login |
| `id_sucursal` negativo | `400 {"type":0,"message":"solicitud invalida"}` | corregir el cuerpo |
| El cuerpo no es JSON | `400 {"type":0,"message":"json invalido"}` | mandar JSON con `Content-Type: application/json` |
| El ERP no está disponible | puede funcionar en modo degradado para empleados que ya cambiaron antes con PIN en esa empresa y sucursal; si no, `503 {"type":0,"message":"Servicio no disponible"}` | reintentar cuando vuelva el ERP; ver [ERP caído](erp-caido.md) |

### Cambio de empresa

| Situación | Respuesta | Qué hacer |
|---|---|---|
| `id_empresa` es la empresa de la sesión | `400 {"error":"misma_empresa"}` | nada que cambiar |
| Falta `id_empresa` o no es positivo | `400 {"type":0,"message":"solicitud invalida"}` | corregir el cuerpo |
| La empresa no está en la lista del usuario, o el ERP rechazó el cambio | `403 {"error":"empresa_no_permitida"}` | no ofrecerla; recargar la lista |
| Llamado desde un microfront | `403 {"type":0,"message":"sesion_hija"}` | solo desde el front principal |
| Sin sesión | `401 {"type":0,"message":"sin sesion"}` | ir al login |
| Demasiados cambios seguidos (de cuenti-auth o del ERP) | `429 {"type":0,"message":"Demasiados intentos","retry_after_s":N}` + `Retry-After` | mostrar la espera |
| ERP no disponible, respuesta inesperada o problema temporal | `503 {"type":0,"message":"Servicio no disponible"}` | reintentar; nada cambió |
| `GET /sesion/empresas` con demasiadas consultas | `429` + `Retry-After` | no consultes la lista en cada render; guárdala mientras dure la pantalla |
| `GET /sesion/empresas` con el ERP no disponible | `503 {"type":0,"message":"Servicio no disponible"}` | ocultar el selector y reintentar luego |
| `GET /sesion/empresas` con un `Origin` no permitido | `403 {"type":0,"message":"origen no permitido"}` | llamarlo desde un host permitido |

## Limitaciones

- El cambio de usuario por PIN solo cambia de empleado dentro de la misma empresa.
- El cambio de empresa no funciona con el ERP caído: no hay modo degradado para este caso.
- `GET /sesion/empresas` puede listar empresas que `POST /empresas` no muestra en el login (por ejemplo, empresas
  hijas), y hoy entrega `alias` vacío.
- Un cambio cierra la sesión anterior y todo lo que dependía de ella: sesiones de microfronts y tokens cortos. Los
  microfronts abiertos deben volver a lanzarse desde el front principal (ver [Microfronts](microfront.md)).
