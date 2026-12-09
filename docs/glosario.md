# Glosario

Términos que aparecen en esta documentación. Entre paréntesis, el nombre del campo, la cabecera o el prefijo cuando
es distinto.

## General

**cuenti-auth.** El servicio de sesiones e identidad de Cuenti. Abre las sesiones de los usuarios, responde a los
backends quién hace cada petición y emite los tokens de máquinas e integraciones.

**ERP.** El sistema de Cuenti que guarda usuarios, empresas, claves y permisos. cuenti-auth valida contra el ERP en
cada login.

**Empresa (`id_empresa`).** La empresa en la que trabaja el usuario. Un mismo usuario puede pertenecer a varias; cada
sesión es de una sola. Ver [Cambio de usuario y de empresa](cambio-usuario-y-empresa.md).

**`Retry-After`.** Cabecera de toda respuesta `429`: segundos que debes esperar antes de reintentar. Muchas respuestas
`429` de cuenti-auth la repiten en el cuerpo como `retry_after_s`. Ver [Errores](errores.md).

## Sesiones del navegador

**Sesión.** El estado de un usuario que inició sesión en una empresa. Vive solo en el servidor; el navegador guarda
únicamente una cookie con un identificador aleatorio. Vence tras 7 días sin uso y, como máximo, 30 días después del
login (la respuesta del login trae los valores exactos en `sesion`). Ver [Login en el navegador](login-navegador.md).

**sid.** El valor de la cookie de sesión: un identificador aleatorio que no contiene datos; solo sirve para encontrar
la sesión.

**Cookie de sesión.** `__Secure-cuenti_sid` en hosts https de un dominio permitido y en `localhost`; `cuenti_sid` en
hosts de red local por http. Siempre `HttpOnly` (ningún JavaScript la lee), `SameSite=Lax` y `Path=/`. En un dominio
permitido lleva `Domain=<dominio>` y la reciben todos sus subdominios; en `localhost` y en red local es solo de ese
host.

**Host permitido.** Host desde el que cuenti-auth acepta abrir una sesión y emitir la cookie: los dominios permitidos
de Cuenti y, según el entorno, `localhost` y la red local privada. Desde cualquier otro host la respuesta es
`403 origen no permitido`. Una sesión abierta en red local queda atada a la IP del equipo.

**Familia.** Todas las cookies que nacieron de un mismo login. Cada rotación cambia el sid pero no la familia. Cerrar
una familia cierra todos sus sid a la vez.

**`sesion` (en la respuesta de `/validar`).** Identificador estable (un hash) de la familia o del cliente máquina. No
cambia aunque el sid rote. Sirve a tu backend como clave de contadores y de caché; no es un secreto ni una
credencial. Ver [Proteger un backend](backend-validar.md).

**Rotación.** Cada cierto tiempo, una respuesta trae un sid nuevo (`Set-Cookie`, o `X-Cuenti-Set-Cookie` cuando valida
un backend, que tu guard copia como `Set-Cookie`). El sid anterior sigue sirviendo durante un breve **periodo de
gracia**, para que las peticiones en paralelo no fallen.

**Reuso.** Presentar un sid ya reemplazado cuando el nuevo ya se usó: indica que alguien copió la cookie, así que
cuenti-auth cierra la familia entera y el usuario debe volver a entrar. Si el sid nuevo nunca llegó a usarse (la
respuesta se perdió), cuenti-auth simplemente emite otro.

**CSRF.** Ataque en el que otra página hace que el navegador mande una petición con la cookie del usuario.
cuenti-auth lo bloquea exigiendo en cada escritura del navegador `X-Requested-With: cuenti` y un `Origin` permitido;
los guards de los backends exigen lo mismo.

**`X-Requested-With: cuenti`.** Cabecera que tu front agrega en cada `fetch` a cuenti-auth y a los backends que
reciben la cookie. Sin ella, las escrituras responden `403 origen no permitido`.

**Sesión degradada (modo degradado).** Sesión abierta mientras el ERP no respondía, comprobando la clave, el PIN o el
código contra la caché offline. Lleva `"degradada":true` en `sesion`. Cuando el ERP vuelve, cuenti-auth la revalida:
si el ERP la acepta pasa a normal; si la rechaza, se cierra. Ver [ERP caído](erp-caido.md).

**Caché offline.** Copia protegida que cuenti-auth guarda tras cada login correcto con el ERP, con lo necesario para
verificar la clave, el PIN y los datos del usuario. Solo se usa mientras el ERP no responde.

**Sesión hija.** Sesión de un microfront creada a partir de la sesión del usuario en Cuenti (la «madre»). Viaja en
su propia cookie, `__Secure-cuenti_mf_<aud>`. Nunca recibe el token del ERP y termina con la madre (logout,
revocación, cambio de usuario o de empresa). Ver [Microfronts](microfront.md).

**Código de lanzamiento.** Código de un solo uso, válido 60 segundos, que el front de Cuenti pide con
`POST /lanzamiento` y que el microfront canjea con `POST /lanzamiento/canjear` para obtener su sesión hija. Viaja en
el fragmento `#c=` de la URL, que nunca llega a un servidor. Ver [Microfronts](microfront.md).

## Backends y aplicaciones

**Llave de backend (`cab_`).** Secreto (`cab_<llave>`) que identifica a tu backend ante `/validar`. Se manda en la
cabecera `X-Cuenti-Backend` y se entrega una sola vez. Cada llave tiene un nombre, scopes, orígenes, IPs opcionales y
el indicador `csrf_servidor`. Solicítala al equipo de plataforma de Cuenti. Ver
[Proteger un backend](backend-validar.md).

**Scope (de una llave).** Permiso extra de una llave. Con el scope `erp`, el backend recibe además el `erp_token` del
usuario. Sin scopes, la llave solo valida.

**Origen.** `esquema://host[:puerto]` de una URL, sin ruta. Cada llave lista los orígenes públicos que sirve (de 1 a
32); `/validar` rechaza con `403 backend_no_autorizado` una `X-Cuenti-Url` de otro origen. Un origen puede ser exacto
(`https://pedidos.<dominio>`) o comodín (`https://*.<dominio>`: solo https, cualquier subdominio pero nunca el dominio
mismo, y solo sobre dominios permitidos de Cuenti).

**`csrf_servidor`.** Indicador de una llave, encendido en toda llave nueva. Con él, `/validar` revisa el CSRF de las
credenciales de cookie usando las cabeceras `Origin` y `X-Requested-With` que tu backend le reenvía.

**Aplicación.** Registro de un microfront o de una API ante cuenti-auth, con su nombre (el `aud`), tipo (`microfront`
o `api`), URL, orígenes y una llave de backend con el mismo nombre. Solicita el registro al equipo de plataforma de
Cuenti.

**aud.** «Audiencia»: el nombre de la aplicación a la que va dirigida una sesión hija o un token corto (por ejemplo
`reparaciones`).

**Guard.** Librería lista para usar (Go, Node.js, Java) que protege un backend llamando a `/validar`, con caché,
manejo de rotación y CSRF. Ver [Proteger un backend](backend-validar.md).

**Frenada.** Respuesta de cuenti-auth cuando una sesión excede su límite global: `200` con `"frenada":true` y
`retry_after_s` (o `429 frenada` para un token de integración). Tu backend debe responder `429` con `Retry-After`.

**Consumo (`X-Cuenti-Consumo`).** Cuántas peticiones sirvió tu backend desde su caché para una credencial desde su
última llamada a `/validar`. Así cuenti-auth suma los límites aunque el backend use caché.

**Token corto (`cpx_`).** Token (`cpx_<token>`) que el front pide con su cookie en `POST /token-proxy` y manda a APIs
que no reciben la cookie. Como bearer vive 60 segundos; atado a DPoP, 300 segundos. Termina con la sesión que lo
emitió. Ver [Token corto para APIs](token-corto-apis.md).

**DPoP.** Prueba criptográfica (RFC 9449) que acompaña a un token: un JWT firmado con la llave privada del cliente
que indica método (`htm`), URL (`htu`), hora (`iat`), un identificador único (`jti`) y, cuando hay token, su hash
(`ath`). Un token atado a DPoP no sirve sin la llave privada. Cada prueba se usa una sola vez.

**jkt.** Huella (thumbprint) de la llave pública DPoP a la que está atado un token (`cnf.jkt`).

## Máquinas e integraciones

**Sistema interno.** Programa que llama a backends como sí mismo, sin usuario (por ejemplo, nómina o facturación
recurrente). Tiene su propio par de llaves, registrado con ayuda del equipo de plataforma de Cuenti, y pide tokens de
10 minutos atados a su llave (DPoP). Ver [Sistema interno](sistema-interno.md).

**Client assertion.** JWT que el sistema interno firma con su llave privada para identificarse en `/token`
(`iss = sub = client_id`, `aud` = URL del endpoint, vida de 60 segundos como máximo, `jti`).

**Apagado de un sistema.** Cuenti puede apagar de inmediato un sistema interno. Mientras está apagado, `/token`
responde `403 apagado` y `/validar` `401 apagado`, aun con tokens vigentes.

**Token de integración (`cit_`).** Credencial de larga vida (`cit_<token>`) que un cliente de Cuenti usa desde su
propio sistema, enviada en la cabecera `X-Cuenti-Integracion`. Actúa como un usuario de una empresa y tiene su propio
límite por minuto. Ver [Integraciones de terceros](integraciones-terceros.md).

**Autoservicio.** Permiso que Cuenti habilita por empresa para que sus usuarios creen sus propios tokens de
integración. Ver [Integraciones de terceros](integraciones-terceros.md).

**Revocación.** Cuenti puede invalidar de una vez todo lo emitido para un usuario, una empresa o globalmente:
sesiones, tokens cortos, tokens de sistemas y tokens de integración. Lo revocado responde `401`; lo creado después
no se ve afectado.
