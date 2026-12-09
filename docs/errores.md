# Errores

cuenti-auth responde con cuatro formas de error, una por tipo de cliente. Esta página las reúne para que sepas
qué significa cada respuesta y qué debe hacer tu código. El detalle de cada flujo está en su página.

!!! tip "Regla general"
    - `401`: la credencial no sirve. No reintentes con la misma: pide una nueva o manda al usuario al login.
    - `403`: la petición no está permitida tal como viene (origen, llave, empresa). Reintentar no cambia nada.
    - `429`: espera los segundos de `Retry-After` y reintenta. Nunca reintentes antes.
    - `503`: falla temporal. Reintenta con espera creciente y, si hay un usuario esperando, muéstrale un mensaje
      claro. Tu backend **nunca** deja pasar una petición porque cuenti-auth no respondió.

## 1. API del navegador

Rutas que llama el front (`/login`, `/empresas`, `/otp/*`, `/sesion/*`, `/logout`, `/lanzamiento`,
`/token-proxy`). Cuerpo con la forma que el front de Cuenti ya conoce:

```json
{"type": 0, "message": "<texto para mostrar>"}
```

| Estado | `message` | Significa | Qué hacer |
|---|---|---|---|
| `200` con `type: 0` | p. ej. `Usuario o contraseña incorrectos`, `Segunda clave incorrecta`, `Código incorrecto o vencido` | El ERP rechazó los datos. No es un error HTTP. | Mostrar el mensaje; dejar reintentar. |
| `400` | `solicitud invalida`, `json invalido` | Falta un campo o el cuerpo no es JSON válido. | Corregir la petición. |
| `401` | `sin sesion` | No hay sesión o ya terminó. | Ir al login. |
| `403` | `origen no permitido` | Falta `X-Requested-With: cuenti` o el `Origin` no está permitido. | Agregar el encabezado; llamar desde un dominio permitido. |
| `429` | `Demasiados intentos` | Demasiados intentos seguidos; el acceso se bloqueó un tiempo. | Esperar `Retry-After` segundos; mostrar cuánto falta. |
| `503` | `Servicio no disponible` | El ERP o cuenti-auth no responden a tiempo. | Reintentar en unos segundos; no reenviar el formulario solo. |

Algunas rutas devuelven además un código propio en `error` (por ejemplo `aud_desconocida`, `codigo_invalido`,
`sesion_hija`, `misma_empresa`, `empresa_no_permitida`); cada página lo explica.

## 2. `/validar` (tu backend pregunta)

```json
{"valido": false, "motivo": "<motivo>"}
```

| Estado | `motivo` | Significa | Qué debe responder tu backend |
|---|---|---|---|
| `401` | `sin_credencial` | La petición no trae ninguna credencial. | `401` |
| `401` | `invalida` | La credencial no existe o no tiene el formato esperado. | `401` |
| `401` | `vencida` | La sesión o el token llegaron a su fin. | `401` |
| `401` | `revocada` | Se cerró la sesión o se revocó el token, el usuario o la empresa. | `401` |
| `401` | `inactiva` | El token de integración está desactivado (se puede reactivar). | `401` |
| `401` | `apagado` | El sistema o cliente está apagado temporalmente. | `401` |
| `401` | `ip` | La credencial está atada a otra red o dirección. | `401` |
| `401` | `dpop` | La prueba DPoP falta, no corresponde o ya se usó. | `401` |
| `401` | `ambigua` | Llegaron dos credenciales distintas. | `401`; el cliente debe mandar una sola. |
| `401` | `aud` | Un token corto universal llegó a una llave que no está vinculada a una aplicación de tipo API. | `401`; pide la vinculación al equipo de plataforma. |
| `403` | `csrf` | Credencial de cookie sin `X-Requested-With: cuenti`. | `403 origen no permitido` |
| `403` | `origen_no_permitido` | Credencial de cookie con un `Origin` faltante (en escrituras) o no permitido. | `403 origen no permitido` |
| `403` | `backend_no_autorizado` | Tu llave de backend falta, no es válida o no cubre el origen de `X-Cuenti-Url`. | `503` al cliente y un error en tu log: es una configuración tuya. |
| `400` | `solicitud` | Encabezados de la petición a `/validar` mal formados. | `503` y revisar tu integración. |
| `429` | `limite` | Tu backend hace demasiadas llamadas a `/validar`. | `429` con el mismo `Retry-After`; revisa tu caché. |
| `429` | `frenada` | Un token de integración pasó su límite. | `429` con el mismo `Retry-After`. |
| `503` | `no_disponible` | Falla interna temporal de cuenti-auth. | `503`; sirve solo lo que tengas en caché vigente. |

También hay un `200` que es un freno: `{"valido": true, "frenada": true, "retry_after_s": N, ...}`. La identidad es
válida pero esa sesión pasó su límite global: responde `429` con `Retry-After: N`.

## 3. Lo que responde un backend protegido

Los guards y el middleware de [Proteger un backend](backend-validar.md) responden al cliente con esta forma:

| Estado | Cuerpo |
|---|---|
| `401` | `{"type":0,"message":"no autorizado","motivo":"<motivo de /validar>"}` |
| `403` | `{"type":0,"message":"origen no permitido"}` |
| `429` | `{"type":0,"message":"Demasiadas solicitudes"}` + `Retry-After` |
| `503` | `{"type":0,"message":"Servicio no disponible"}` |

## 4. Clientes de máquina (`POST /token`)

Forma OAuth 2.0:

```json
{"error": "<código>"}
```

| Estado | `error` | Significa | Qué hacer |
|---|---|---|---|
| `400` | `invalid_request` | Falta un campo o el cuerpo no es válido. | Corregir la petición. |
| `400` | `unsupported_grant_type` | `grant_type` distinto de `client_credentials`. | Corregir. |
| `400` | `invalid_scope` | Se pidió un scope no concedido. | Pedir solo los concedidos. |
| `400` / `401` | `invalid_dpop_proof` | La prueba DPoP no es válida. | Firmar una prueba nueva por petición. |
| `401` | `invalid_client` | `client_assertion` inválida, vencida o firmada con otra llave. | Revisar `client_id`, llave y reloj. |
| `403` | `apagado`, `ip`, `empresa` | Sistema apagado, red no permitida o empresa no autorizada. | Hablar con el equipo de plataforma. |
| `429` | `slow_down` | Demasiadas peticiones. | Esperar `Retry-After`. |
| `503` | `temporarily_unavailable` | Falla temporal. | Reintentar con espera creciente. |

Detalle y ejemplos en [Sistema interno](sistema-interno.md).

## Reintentos: el patrón recomendado

```js
// Reintenta solo 429 y 503, respetando Retry-After; nunca 4xx de credencial.
async function conReintentos(hacer, { intentos = 4, baseMs = 500 } = {}) {
  for (let i = 0; ; i++) {
    const r = await hacer();
    if ((r.status !== 429 && r.status !== 503) || i === intentos - 1) return r;
    const ra = Number(r.headers.get('Retry-After'));
    const esperaMs = Number.isFinite(ra) && ra > 0
      ? ra * 1000
      : baseMs * 2 ** i * (0.5 + Math.random()); // backoff exponencial con jitter
    await new Promise((ok) => setTimeout(ok, esperaMs));
  }
}
```

!!! warning "No reintentes formularios del usuario"
    Un login, un código OTP o una segunda clave no se reenvían solos: cada intento cuenta. Ante un `503`, muestra
    el mensaje y deja que la persona vuelva a intentar.
