# cuenti-auth

cuenti-auth es el servicio de sesiones e identidad de Cuenti. Responde una sola pregunta, de forma rápida y
segura: **¿quién hace esta petición?**

- Hace el inicio de sesión del navegador, con usuario y clave o con un código por WhatsApp o correo, y deja una
  cookie `HttpOnly` que ningún JavaScript puede leer.
- Le dice a cualquier backend, con un único endpoint (`/validar`), quién está detrás de cada petición: una
  persona, un sistema interno o la integración de un cliente.
- Da tokens de vida corta para llamar APIs en otros dominios y sesiones propias para los microfronts.
- Revoca sesiones y tokens al instante, en todos los backends a la vez.

El ERP sigue siendo el dueño de los usuarios, las claves y los permisos: cuenti-auth lo consulta y nunca guarda
un secreto en claro.

```mermaid
flowchart LR
    N[Navegador] -- cookie HttpOnly --> F[Front de Cuenti]
    F -- /cuenti-auth/login --> A[cuenti-auth]
    N -- cookie --> B[Tu backend]
    B -- GET /validar --> A
    A -- ¿quién es? --> B
    A -. valida usuarios .-> E[(ERP)]
    S[Sistema interno] -- token DPoP --> B
    T[Integración de un cliente] -- token cit_ --> B
```

## ¿Por dónde empiezo?

| Quiero... | Lee |
|---|---|
| Entender las piezas y elegir mi caso | [Primeros pasos](primeros-pasos.md) |
| Que el usuario inicie sesión en mi front | [Login con usuario y clave](login-navegador.md) o [con código OTP](login-otp.md) |
| Cambiar de empleado o de empresa sin pedir la clave otra vez | [Cambio de usuario y de empresa](cambio-usuario-y-empresa.md) |
| Saber quién llama a mi API | [Proteger un backend con `/validar`](backend-validar.md) |
| Llamar desde el front a una API en otro dominio | [Token corto para APIs](token-corto-apis.md) |
| Abrir mi aplicación desde Cuenti con la sesión del usuario | [Microfronts](microfront.md) |
| Que un proceso sin usuario llame a otro backend | [Sistema interno](sistema-interno.md) |
| Que el sistema de un cliente consuma una API de Cuenti | [Integraciones de terceros](integraciones-terceros.md) |
| Seguir validando tokens del sistema anterior mientras migro | [Tokens del sistema anterior](tokens-legacy.md) |
| Saber qué significa un código de error | [Errores](errores.md) |

!!! note "Convenciones de esta documentación"
    - `https://<auth-host>/cuenti-auth` es la URL pública de cuenti-auth; `https://app.<dominio>` es el front de
      Cuenti y `<dominio>` el dominio de la empresa.
    - Llaves, tokens y cookies aparecen como marcadores (`cab_<llave>`, `cpx_<token>`, `<sid>`). Nunca copies un
      valor real en un documento, un chat, un ticket o un log.
    - Los datos de usuarios y empresas de los ejemplos son ficticios; la forma de cada respuesta es la real.

!!! tip "¿Necesitas una llave, registrar una aplicación o dar de alta un sistema?"
    Lo hace el equipo de plataforma de Cuenti. Cada página dice exactamente qué pedir y qué vas a recibir.
