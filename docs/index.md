---
hide:
  - navigation
  - toc
---

<div class="cuenti-hero" markdown>

<span class="cuenti-hero__eyebrow">Documentación para integradores</span>

# cuenti-auth

<p>El servicio de sesiones e identidad de Cuenti. Responde una sola pregunta, rápido y de forma segura:
<strong style="color:#ffc600">¿quién hace esta petición?</strong></p>

[Primeros pasos](primeros-pasos.md){ .md-button .md-button--primary }
[Proteger un backend](backend-validar.md){ .md-button }
[Errores](errores.md){ .md-button }

</div>

## ¿Qué quieres hacer?

<div class="grid cards" markdown>

-   :material-login:{ .lg .middle } __Iniciar sesión en el navegador__

    ---

    Usuario y clave o código por WhatsApp o correo, con cookie `HttpOnly` y un módulo de sesión listo.

    [:octicons-arrow-right-24: Login con usuario y clave](login-navegador.md) ·
    [con código](login-otp.md)

-   :material-account-switch:{ .lg .middle } __Cambiar de usuario o de empresa__

    ---

    El empleado cambia con su segunda clave (PIN) o la empresa cambia sin volver a pedir la clave.

    [:octicons-arrow-right-24: Cambio de usuario y empresa](cambio-usuario-y-empresa.md)

-   :material-shield-check:{ .lg .middle } __Proteger tu API__

    ---

    Una llamada a `/validar` por petición. Middleware listo para copiar en Go, Node.js y Java.

    [:octicons-arrow-right-24: Proteger un backend](backend-validar.md)

-   :material-key-arrow-right:{ .lg .middle } __Llamar una API en otro dominio__

    ---

    Tokens de segundos de vida que el front pide y tu API valida, sin exponer la cookie.

    [:octicons-arrow-right-24: Token corto](token-corto-apis.md)

-   :material-application-brackets:{ .lg .middle } __Publicar un microfront__

    ---

    Tu aplicación se abre desde Cuenti con la sesión del usuario y su propia cookie.

    [:octicons-arrow-right-24: Microfronts](microfront.md)

-   :material-robot-outline:{ .lg .middle } __Procesos sin usuario__

    ---

    Nómina, facturación recurrente: identidad de máquina con llave propia y prueba DPoP.

    [:octicons-arrow-right-24: Sistema interno](sistema-interno.md)

-   :material-handshake-outline:{ .lg .middle } __Integraciones de clientes__

    ---

    El sistema de un cliente consume una API de Cuenti con su token `cit_`.

    [:octicons-arrow-right-24: Integraciones de terceros](integraciones-terceros.md)

-   :material-history:{ .lg .middle } __Migrar del sistema anterior__

    ---

    Sigue validando tokens viejos a través de cuenti-auth mientras migras.

    [:octicons-arrow-right-24: Tokens del sistema anterior](tokens-legacy.md)

-   :material-alert-circle-outline:{ .lg .middle } __Entender un error__

    ---

    Qué significa cada `401`, `403`, `429` y `503`, y qué debe hacer tu código.

    [:octicons-arrow-right-24: Errores](errores.md)

</div>

## Cómo encaja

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

!!! note "Convenciones de esta documentación"
    - `https://<auth-host>/cuenti-auth` es la URL pública de cuenti-auth; `https://app.<dominio>` es el front de
      Cuenti y `<dominio>` el dominio de la empresa.
    - Llaves, tokens y cookies aparecen como marcadores (`cab_<llave>`, `cpx_<token>`, `<sid>`). Nunca copies un
      valor real en un documento, un chat, un ticket o un log.
    - Los datos de usuarios y empresas de los ejemplos son ficticios; la forma de cada respuesta es la real.

!!! tip "¿Necesitas una llave, registrar una aplicación o dar de alta un sistema?"
    Lo hace el equipo de plataforma de Cuenti. Cada página dice exactamente qué pedir y qué vas a recibir.
