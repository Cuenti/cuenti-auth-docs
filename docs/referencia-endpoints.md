# Referencia de endpoints

Todas las rutas son relativas a la URL pública de cuenti-auth: `https://<auth-host>/cuenti-auth`. Desde el
navegador, usa siempre la del mismo dominio del front (`https://app.<dominio>/cuenti-auth`).

## Navegador

Toda escritura (`POST`) exige `X-Requested-With: cuenti` y un `Origin` permitido; usa siempre
`credentials: 'include'`.

| Método y ruta | Para qué | Respuesta correcta | Página |
|---|---|---|---|
| `POST /empresas` | Empresas de un usuario antes del login | `200 [ {...empresa} ]` (o `[]`) | [Login](login-navegador.md) |
| `POST /login` | Iniciar sesión con usuario y clave | `200` + `Set-Cookie` | [Login](login-navegador.md) |
| `POST /otp/enviar` | Enviar un código por WhatsApp o correo | `200` | [Login con código](login-otp.md) |
| `POST /otp/validar` | Iniciar sesión con el código | `200` + `Set-Cookie` | [Login con código](login-otp.md) |
| `GET /sesion/actual` | Quién está conectado | `200` o `401 sin sesion` | [Login](login-navegador.md) |
| `POST /sesion/cambiar-usuario` | Cambiar de empleado con su segunda clave (PIN) | `200` + `Set-Cookie` | [Cambio de usuario y empresa](cambio-usuario-y-empresa.md) |
| `GET /sesion/empresas` | Empresas del usuario conectado | `200 [ ... ]` | [Cambio de usuario y empresa](cambio-usuario-y-empresa.md) |
| `POST /sesion/cambiar-empresa` | Cambiar de empresa sin pedir la clave | `200` | [Cambio de usuario y empresa](cambio-usuario-y-empresa.md) |
| `POST /logout` | Cerrar esta sesión | `204` | [Login](login-navegador.md) |
| `POST /logout/todas` | Cerrar todas las sesiones del usuario en la empresa | `204` | [Login](login-navegador.md) |
| `POST /lanzamiento` | Código para abrir un microfront | `200` | [Microfronts](microfront.md) |
| `POST /lanzamiento/canjear` | El microfront canjea el código por su sesión | `200` + `Set-Cookie` | [Microfronts](microfront.md) |
| `POST /token-proxy` | Token corto para una API en otro dominio | `200 {"token":"cpx_...","expires_in":...}` | [Token corto](token-corto-apis.md) |
| `GET /token-backends` | Qué APIs aceptan el token corto | `200` | [Token corto](token-corto-apis.md) |

## Backends

| Método y ruta | Para qué | Respuesta correcta | Página |
|---|---|---|---|
| `GET /validar` | ¿Quién hace esta petición? Exige `X-Cuenti-Backend` | `200 {"valido":true,...}` | [Proteger un backend](backend-validar.md) |
| `POST /ensureAuthenticated` | Validar un token del sistema anterior | la respuesta del validador anterior | [Tokens del sistema anterior](tokens-legacy.md) |

Encabezados que tu backend manda a `/validar`:

| Encabezado | Obligatorio | Contenido |
|---|---|---|
| `X-Cuenti-Backend` | sí | tu llave de backend |
| `Cookie`, `Authorization`, `X-Autorizacion-Sistema-Interno`, `X-Cuenti-Integracion`, `DPoP` | el que traiga la petición | tal como llegó |
| `Origin`, `X-Requested-With` | si vienen | tal como llegaron |
| `X-Cuenti-Metodo`, `X-Cuenti-Url` | sí con DPoP o token corto; recomendados siempre | método y URL pública de la petición original, sin query |
| `X-Cuenti-Ip-Cliente` | recomendado | IP real del cliente |
| `X-Cuenti-Consumo` | si tienes caché | peticiones servidas desde tu caché desde la última llamada |

Y lo que recibe de vuelta, además del cuerpo: `X-Cuenti-Set-Cookie`, que debes copiar como `Set-Cookie` en tu
respuesta.

## Sistemas internos

| Método y ruta | Para qué | Respuesta correcta | Página |
|---|---|---|---|
| `POST /token` | Token de acceso con `client_credentials`, `client_assertion` y prueba `DPoP` | `200 {"access_token":"...","token_type":"DPoP","expires_in":600}` | [Sistema interno](sistema-interno.md) |

## Integraciones de clientes

No hay endpoint que llamar: el integrador manda su token `cit_` en `X-Cuenti-Integracion` directamente a la API de
Cuenti, y esa API lo valida con `/validar`. Ver [Integraciones de terceros](integraciones-terceros.md).

## Salud

| Método y ruta | Respuesta |
|---|---|
| `GET /healthz` | `200 {"ok":true}` mientras el proceso vive. No dice nada de sus dependencias. |

Para los códigos de error de todas las rutas, ver [Errores](errores.md).
