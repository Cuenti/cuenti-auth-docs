# Login con código OTP

El usuario entra sin clave: pide un código de un solo uso por WhatsApp o por correo y lo escribe en tu front. Son dos
llamadas: una para enviar el código y otra para validarlo. cuenti-auth comprueba el código con el ERP y completa el
login del lado del servidor; el navegador nunca recibe ninguna clave.

El resultado es exactamente el de un [login con clave](login-navegador.md): la misma respuesta, la misma cookie
`HttpOnly` y las mismas reglas de sesión, rotación y cierre de sesión. Úsalo cuando quieras ofrecer un acceso sin
clave o como alternativa para quien la olvidó.

## Antes de empezar

- Todo lo de [Login en el navegador](login-navegador.md#antes-de-empezar): llamar a cuenti-auth en la ruta
  `/cuenti-auth/` del mismo origen del front, servir el front desde un host permitido, `credentials: 'include'` y
  `X-Requested-With: cuenti` en cada POST.
- El usuario debe elegir la empresa antes de validar el código. Puedes listar sus empresas con `POST /empresas`,
  pasando el correo o el celular como `usuario` (ver [Login en el navegador](login-navegador.md#1-listar-las-empresas-del-usuario)).
- No necesitas llave ni registro previo.

## Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador (front)
    participant A as cuenti-auth
    participant E as ERP

    N->>A: POST /cuenti-auth/otp/enviar {canal, destino}
    A->>E: pide enviar el código
    E-->>N: código por WhatsApp o correo (fuera de banda)
    A-->>N: 200 [{"ok":true}]
    N->>A: POST /cuenti-auth/otp/validar {canal, destino, code, id_empresa, pais}
    A->>E: comprueba el código y completa el login
    A-->>N: 200 {retorno, retorno_erp, sesion} + Set-Cookie (HttpOnly)
```

- Para un usuario que no existe, `/otp/enviar` responde igual que para uno que sí: no revela qué cuentas existen.
- Tras varios códigos incorrectos, la validación se bloquea temporalmente (`429` con `Retry-After`).
- Desde ahí todo es igual que en el login con clave: lees la sesión con `GET /sesion/actual` y cierras con
  `POST /logout`.

## Paso a paso

### 1. Pedir el código

`POST /cuenti-auth/otp/enviar` con:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `canal` | string | sí | `"whatsapp"` o `"email"` |
| `countryCode` | string | con WhatsApp | código de país sin `+`, por ejemplo `"57"` |
| `phone` | string | con WhatsApp | número sin código de país |
| `email` | string | con correo | correo del usuario |
| `digits` | número | no | longitud del código (ver abajo) |
| `pais` | string | no | código de país del usuario; por defecto, `countryCode`. Mándalo siempre, también con correo: se usa si el ERP no está disponible |

`digits` tiene un piso de 6 dígitos:

| Valor de `digits` | Longitud del código |
|---|---|
| ausente o `0` | la del emisor (6) |
| de 1 a 5 | 6 (no se rechaza: el usuario simplemente recibe 6 dígitos) |
| de 6 a 10 | la pedida |
| negativo o mayor que 10 | `400 solicitud invalida` |

Diseña el campo del código para aceptar entre 6 y 10 dígitos.

```http
POST /cuenti-auth/otp/enviar HTTP/1.1
Host: app.<dominio>
Origin: https://app.<dominio>
X-Requested-With: cuenti
Content-Type: application/json

{"canal":"whatsapp","countryCode":"57","phone":"3005556677","digits":6,"pais":"57"}
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8

[{"ok":true}]
```

Si el código no se pudo enviar, la respuesta sigue siendo `200`, con el mensaje del ERP:

```json
[{"ok":false,"error":"<mensaje del ERP>"}]
```

Por correo, el cuerpo cambia solo en el destino:

```json
{"canal":"email","email":"ana@example.com","pais":"57"}
```

### 2. Validar el código

`POST /cuenti-auth/otp/validar` con el **mismo destino** del paso 1 (`canal` + `email`, o `canal` + `countryCode` +
`phone`), más:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `code` | string | sí | el código que escribió el usuario |
| `id_empresa` | número | sí | la empresa elegida |
| `pais` | string | sí | código de país del usuario |

```http
POST /cuenti-auth/otp/validar HTTP/1.1
Host: app.<dominio>
Origin: https://app.<dominio>
X-Requested-With: cuenti
Content-Type: application/json

{"canal":"whatsapp","countryCode":"57","phone":"3005556677","code":"123456","id_empresa":149,"pais":"57"}
```

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json; charset=utf-8
Set-Cookie: __Secure-cuenti_sid=<sid>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax

{"type":1,
 "retorno":{"alias":"E149","email_usuario":"3005556677","es_contador":0,"id_empresa":149,"id_usuario":91,
            "nombre":"Luis Gomez","nombre_empresa":"Empresa 149","usuario":91},
 "retorno_erp":{"alias":"E149","datos_empleado":[{"id_empleado":910,"id_sucursal":7,"nombre_completo":"Luis Gomez"}],
                "id_empresa":149,"id_usuario":91,"nit_empresa":"900149"},
 "sesion":{"expira_inactividad_s":604800,"expira_absoluta":"2027-01-06T18:57:35Z"}}
```

Código incorrecto, vencido o ya usado:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{"type":0,"message":"Código incorrecto o vencido"}
```

### 3. Usar la sesión

Trata la respuesta `200` igual que la de `/login`: guarda `retorno` y `retorno_erp`, y desde ahí usa
`GET /sesion/actual`, la rotación y `POST /logout` como en [Login en el navegador](login-navegador.md).

## Ejemplos

=== "JavaScript (fetch)"

    ```js
    // otp.js: login con código. Usa llamar(), error() y guardarSesion() del módulo de sesión
    // (ver "Módulo de sesión para el front" en Login en el navegador).
    import { llamar, error, guardarSesion, ErrorCuentiAuth } from './sesion.js';

    // destino: { canal: 'whatsapp', countryCode: '57', phone: '3005556677', pais: '57' }
    //       o  { canal: 'email', email: 'ana@example.com', pais: '57' }
    export async function enviarCodigo(destino) {
      const { status, datos, retryAfter } = await llamar('/otp/enviar', {
        metodo: 'POST',
        cuerpo: { ...destino, digits: 6 },
      });
      if (status !== 200) throw error(status, datos, retryAfter); // 429: espera Retry-After antes de reenviar
      const r = Array.isArray(datos) ? datos[0] : null;
      if (r?.ok !== true) throw new ErrorCuentiAuth(200, r?.error ?? 'No se pudo enviar el código');
    }

    export async function validarCodigo(destino, codigo, idEmpresa) {
      const { status, datos, retryAfter } = await llamar('/otp/validar', {
        metodo: 'POST',
        cuerpo: { ...destino, code: codigo.trim(), id_empresa: idEmpresa },
      });
      if (status === 200) return guardarSesion(datos); // igual que /login
      throw error(status, datos, retryAfter); // 401 "Código incorrecto o vencido", 429, 503
    }
    ```

    Uso en la página de login:

    ```js
    import { enviarCodigo, validarCodigo } from './otp.js';
    import { destinoTrasLogin } from './sesion.js';

    // el mismo destino en los dos pasos
    const destino = () => ({ canal: 'whatsapp', countryCode: form.pais.value, phone: form.celular.value.trim(), pais: form.pais.value });

    btnEnviar.addEventListener('click', async () => {
      btnEnviar.disabled = true;
      let espera = 30; // segundos antes de permitir reenviar
      try {
        await enviarCodigo(destino());
        mostrarInfo('Te enviamos un código. Revisa tu WhatsApp.');
      } catch (e) {
        mostrarError(e.message);
        if (e.retryAfter) espera = e.retryAfter; // 429: respeta Retry-After
      }
      setTimeout(() => (btnEnviar.disabled = false), espera * 1000);
    });

    form.addEventListener('submit', async (ev) => {
      ev.preventDefault();
      try {
        const s = await validarCodigo(destino(), form.codigo.value, Number(form.empresa.value));
        if (s.sesion.degradada) sessionStorage.setItem('aviso', 'Algunas funciones pueden no estar disponibles.');
        location.assign(destinoTrasLogin());
      } catch (e) {
        mostrarError(e.message);
      }
    });
    ```

=== "curl"

    ```bash
    BASE='https://app.<dominio>/cuenti-auth'
    ORIGEN='https://app.<dominio>'
    JAR=cookies.txt

    # 1. Pedir el código por WhatsApp
    curl -sS -X POST "$BASE/otp/enviar" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti' -H 'Content-Type: application/json' \
      --data '{"canal":"whatsapp","countryCode":"57","phone":"3005556677","digits":6,"pais":"57"}'

    # 2. Validar el código recibido; la cookie de sesión queda en cookies.txt
    read -r -p 'Código: ' CODIGO
    curl -sS -i -X POST "$BASE/otp/validar" -c "$JAR" \
      -H "Origin: $ORIGEN" -H 'X-Requested-With: cuenti' -H 'Content-Type: application/json' \
      --data "{\"canal\":\"whatsapp\",\"countryCode\":\"57\",\"phone\":\"3005556677\",\"code\":\"$CODIGO\",\"id_empresa\":149,\"pais\":\"57\"}"

    # 3. Desde aquí, igual que el login con clave
    curl -sS "$BASE/sesion/actual" -b "$JAR" -c "$JAR" -H 'X-Requested-With: cuenti'
    ```

!!! note "La entrega del código"
    Cuenti entrega el código por WhatsApp o correo, pero cuenti-auth no sabe si llegó al usuario: ofrece
    reenviar después de unos segundos y la opción de cambiar de canal.

## Errores y casos borde

| Situación | Respuesta | Qué hacer |
|---|---|---|
| Código malo, vencido o ya usado | `401 {"type":0,"message":"Código incorrecto o vencido"}` | dejar reintentar o pedir otro código |
| Demasiados envíos de códigos | `429 {"type":0,"message":"Demasiados intentos","retry_after_s":N}` + `Retry-After` en `/otp/enviar`; no se envía nada | mostrar la espera y deshabilitar el botón de reenviar |
| Demasiadas validaciones o varios códigos malos | `429` + `Retry-After` en `/otp/validar` | mostrar la espera; no reintentar en bucle |
| El ERP no pudo enviar el código o aplicó su propio límite | `200 [{"ok":false,"error":".."}]` en `/otp/enviar` | mostrar el mensaje |
| `digits` negativo o mayor que 10, canal desconocido o destino vacío | `400 {"type":0,"message":"solicitud invalida"}` | corregir la petición |
| Falta `X-Requested-With: cuenti` u `Origin` no permitido | `403 {"type":0,"message":"origen no permitido"}` | ver [Login en el navegador](login-navegador.md#antes-de-empezar) |
| El ERP no está disponible | puede funcionar en modo degradado (abajo) o responder `503 {"type":0,"message":"Servicio no disponible"}` | reintentar más tarde; ver [ERP caído](erp-caido.md) |
| El usuario cerró la pestaña mientras se validaba | ninguna | no se crea sesión; el intento no cuenta |

**Con el ERP caído.** Según el entorno, cuenti-auth puede seguir enviando y validando códigos para usuarios que ya
habían iniciado sesión antes en esa empresa:

- `/otp/enviar` responde `[{"ok":true}]` también cuando no puede enviar nada a ese destino, para no revelar cuentas.
  Si el código no llega, el usuario no podrá entrar hasta que vuelva el ERP.
- `/otp/validar` responde con una sesión **degradada** (`"sesion":{...,"degradada":true}`), que se revalida sola
  cuando el ERP vuelve. Si no puede abrir la sesión, responde el mismo `401 "Código incorrecto o vencido"`.
- Un código enviado antes de la caída también sirve.

## Limitaciones

- cuenti-auth no confirma la entrega del código por WhatsApp o correo.
- Con el ERP caído, el login con código solo funciona para usuarios que ya habían entrado antes, y en algunos entornos
  no funciona (`503`).
- El código siempre tiene al menos 6 dígitos, aunque pidas menos.
