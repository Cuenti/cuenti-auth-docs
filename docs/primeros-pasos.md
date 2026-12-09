# Primeros pasos

Esta página explica las cuatro ideas que necesitas antes de integrar cualquier cosa con cuenti-auth y te ayuda a
elegir tu caso. Léela completa una vez: son diez minutos que ahorran días.

## 1. cuenti-auth vive bajo `/cuenti-auth/` de tu propio dominio

El navegador nunca habla con un host distinto al del front. Cada dominio publica cuenti-auth bajo la ruta
`/cuenti-auth/` con un proxy inverso que quita el prefijo:

```text
https://app.<dominio>/cuenti-auth/login   →   cuenti-auth  POST /login
https://app.<dominio>/cuenti-auth/validar →   cuenti-auth  GET  /validar
```

Así la cookie de sesión es «de primera parte» y Safari, Firefox y Chrome no la bloquean. En esta documentación,
`https://<auth-host>/cuenti-auth` representa esa URL pública.

## 2. Hay un tipo de credencial por cada tipo de cliente

| Quién llama | Qué presenta | Cómo lo obtiene | Página |
|---|---|---|---|
| Una persona en el navegador | cookie `__Secure-cuenti_sid` (`HttpOnly`) | `POST /login` o el login con código | [Login](login-navegador.md) |
| Una persona en un microfront | cookie `__Secure-cuenti_mf_<aplicación>` | código de lanzamiento desde Cuenti | [Microfronts](microfront.md) |
| El front, hacia una API en otro dominio | `Authorization: Bearer cpx_<token>` (vida de segundos) | `POST /token-proxy` | [Token corto](token-corto-apis.md) |
| Un proceso sin usuario (nómina, facturación) | `X-Autorizacion-Sistema-Interno: <token>` + prueba `DPoP` | `POST /token` con su llave privada | [Sistema interno](sistema-interno.md) |
| El sistema de un cliente de Cuenti | `X-Cuenti-Integracion: cit_<token>` | lo crea el cliente en Cuenti | [Integraciones](integraciones-terceros.md) |

Una petición lleva **una sola** credencial. Si llegan dos distintas, cuenti-auth responde `401` con motivo
`ambigua`: no adivina cuál usar.

## 3. Tu backend no valida tokens: le pregunta a cuenti-auth

Ningún backend abre cookies ni verifica firmas. Reenvía la credencial tal como llegó a `GET /validar`, junto con
su **llave de backend**, y recibe la identidad:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant B as Tu backend
    participant A as cuenti-auth
    C->>B: GET /api/ventas (cookie o token)
    B->>A: GET /validar + credencial + X-Cuenti-Backend
    A-->>B: 200 {"valido":true,"id_empresa":149,"id_usuario":88,"ttl_s":15,...}
    B-->>C: 200 datos de la empresa 149
```

```json
{"valido": true, "tipo": "usuario", "sesion": "<hash estable>",
 "id_empresa": 149, "id_usuario": 88, "id_sucursal": 7,
 "limites": {"defecto": {"max": 200, "ventana_s": 60}}, "ttl_s": 15}
```

Tres reglas que no se negocian:

- **La identidad es la de la respuesta**, nunca la que mande el cliente en un parámetro o encabezado.
- **Si cuenti-auth no responde, tu backend responde `503`** (falla cerrado). Solo puede seguir sirviendo una
  respuesta que ya tenía en caché y que no ha vencido.
- **Cachea la respuesta `200` como máximo `ttl_s` segundos**; así una revocación llega a todos los backends en
  segundos.

Ya hay guards listos para Go, Node.js y Java que hacen todo esto por ti: ver
[Proteger un backend](backend-validar.md).

## 4. Lo que tienes que pedir al equipo de plataforma

| Para... | Pide | Recibes |
|---|---|---|
| Proteger un backend | una **llave de backend** con los orígenes públicos que sirve | `cab_<llave>`, que va en `X-Cuenti-Backend` |
| Publicar un microfront | registrar la **aplicación** (tipo `microfront`) con su URL | su nombre (`aud`) para el código de lanzamiento |
| Que el front llame a tu API con token corto | registrar la **aplicación** (tipo `api`) y vincularla a tu llave | su nombre (`aud`) |
| Un proceso sin usuario | dar de alta un **sistema** con sus empresas | un código de un solo uso para registrar tu llave pública |

La llave de backend es un secreto de servidor: va en una variable de entorno o un gestor de secretos, nunca en el
código, en el front ni en un repositorio.

## Elige tu caso

```mermaid
flowchart TD
    Q{¿Quién inicia la petición?}
    Q -->|Una persona| P{¿Dónde?}
    Q -->|Un proceso de Cuenti sin persona| SI[Sistema interno]
    Q -->|El sistema de un cliente| IT[Integraciones de terceros]
    P -->|Front de Cuenti, mismo dominio| BV[Login + /validar en tu backend]
    P -->|Front de Cuenti hacia API en otro dominio| TC[Token corto]
    P -->|Aplicación aparte que se abre desde Cuenti| MF[Microfront]
    click SI "sistema-interno/"
    click IT "integraciones-terceros/"
    click BV "backend-validar/"
    click TC "token-corto-apis/"
    click MF "microfront/"
```

## Antes de salir a producción

- [ ] Tu backend responde `503` si cuenti-auth no está disponible, nunca deja pasar la petición.
- [ ] La identidad (empresa, usuario) sale solo de la respuesta de `/validar`.
- [ ] Copias `X-Cuenti-Set-Cookie` como `Set-Cookie` en tu respuesta, también en un `401`.
- [ ] Respetas `Retry-After` ante un `429`.
- [ ] Tus logs no guardan cookies, tokens ni la llave de backend.
- [ ] Probaste qué pasa al cerrar sesión: la siguiente petición recibe `401` en segundos.
