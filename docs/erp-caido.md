# Cuando el ERP se cae

El ERP es el dueño de los usuarios, las claves y los permisos, y cuenti-auth lo consulta al iniciar sesión. Esta
página explica qué responde cada parte de cuenti-auth mientras el ERP no responde, qué cambia cuando vuelve y qué debe
hacer tu código, sea un front o un backend. Léela antes de salir a producción: la mayoría de las integraciones no
tienen que hacer nada especial, pero el front sí debe mostrar bien dos mensajes.

## Antes de empezar

- Las sesiones que ya están abiertas **no dependen del ERP**: validarlas no lo consulta.
- Durante una caída, cuenti-auth puede abrir una sesión **degradada** (en modo de contingencia) para usuarios que
  hayan entrado con éxito recientemente. Se reconoce por `"degradada": true`.
- Tu backend no necesita configurar nada: [`/validar`](backend-validar.md) sigue respondiendo igual.

## Cómo funciona

| Qué | Con el ERP caído |
|---|---|
| Sesiones ya abiertas | siguen funcionando: `/sesion/actual` y `/validar` no consultan al ERP |
| Backends que validan con `/validar` | siguen funcionando; lo que ellos mismos pidan al ERP falla por su lado |
| Tokens cortos (`/token-proxy`) y lanzamiento de microfronts (`/lanzamiento`) | siguen funcionando: no consultan al ERP |
| Login con usuario y clave (`/login`) | usuarios que entraron recientemente, con la clave correcta ⇒ sesión **degradada**; los demás ⇒ `503` |
| Login con código (`/otp/enviar`, `/otp/validar`) | puede abrir una sesión degradada para usuarios que entraron recientemente; si no, `503` |
| Cambio de usuario con PIN (`/sesion/cambiar-usuario`) | solo si ese usuario ya cambió antes con su PIN en la web ⇒ sesión degradada; si no, `503` |
| Lista de empresas del login (`/empresas`) | responde con los datos que cuenti-auth ya conoce (puede faltar alguna) |
| Cambio de empresa (`/sesion/cambiar-empresa`) y `GET /sesion/empresas` | `503`: no tienen modo de contingencia |
| Cierre de sesión y revocaciones | siguen funcionando; una sesión revocada no se puede reabrir en contingencia |

```mermaid
sequenceDiagram
    participant F as Front
    participant A as cuenti-auth
    participant E as ERP
    participant B as Tu backend
    F->>A: POST /login
    A-xE: valida usuario (no responde)
    A-->>F: 200 {"sesion":{"degradada":true,...}} + cookie
    F->>B: GET /api/ventas (cookie)
    B->>A: GET /validar
    A-->>B: 200 {...,"degradada":true}
    Note over A,E: El ERP vuelve
    F->>B: GET /api/ventas (cookie)
    B->>A: GET /validar
    A->>E: revalida la sesión degradada
    alt el ERP la acepta
        A-->>B: 200 {...,"degradada":false} (datos refrescados)
    else el ERP la rechaza
        A-->>B: 401 {"valido":false,"motivo":"revocada"}
    end
```

## Paso a paso

Lo que ve tu integración, en orden, durante una caída:

1. **Al empezar la caída**, algunos logins pueden responder `503 {"type":0,"message":"Servicio no disponible"}`
   mientras cuenti-auth confirma que el ERP no responde. Si el ERP está lento sin caerse del todo, el login también
   puede terminar en `503` tras varios segundos, sin abrir sesión.
2. **Logins en contingencia.** Un usuario que entró recientemente, con la clave correcta, recibe `200` con
   `"sesion":{...,"degradada":true}`. Clave incorrecta, un usuario que no entró recientemente o una sesión revocada
   reciben el **mismo** `503`: cuenti-auth no distingue los casos para no revelar nada.
3. **Sesiones degradadas.** Funcionan como cualquier otra y `/validar` responde `"degradada":true`. Los permisos
   (`retorno_erp`) son los del último login en línea de ese usuario. Si tu API usa `erp_token`, es el último que el
   ERP entregó; si el ERP lo rechaza después, el usuario vuelve a entrar una vez.
4. **El ERP vuelve.** Los logins nuevos vuelven a ir al ERP y abren sesiones normales.
5. **Revalidación.** La siguiente vez que se usa una sesión degradada (cualquier `/validar` o `/sesion/actual`),
   cuenti-auth la revalida contra el ERP; puede tardar alrededor de un minuto después de la vuelta. Si el ERP la
   acepta, pasa a `"degradada":false` con los datos refrescados. Si la rechaza (el usuario ya no pertenece a la
   empresa, la empresa está deshabilitada, el acceso fue retirado), se revoca: `401 revocada` y el usuario entra de
   nuevo. Las sesiones de microfront siguen a su sesión de Cuenti.

## Ejemplos

### Login durante la caída

```http
HTTP/1.1 200 OK
Set-Cookie: __Secure-cuenti_sid=<sid>; Path=/; Domain=<dominio>; Max-Age=604800; HttpOnly; Secure; SameSite=Lax

{"type":1,"retorno":{"alias":"E149","id_empresa":149,"id_usuario":88,"nombre":"Ana Perez",...},
 "retorno_erp":{"id_empresa":149,"id_usuario":88,"nit_empresa":"900149",...},
 "sesion":{"expira_inactividad_s":604800,"expira_absoluta":"2027-01-06T19:01:25Z","degradada":true}}
```

```text
POST /login  clave correcta, usuario que entró recientemente   → 200 {...,"sesion":{...,"degradada":true}}
POST /login  clave incorrecta                                   → 503 {"type":0,"message":"Servicio no disponible"}
POST /login  usuario que no entró recientemente                 → 503 {"type":0,"message":"Servicio no disponible"}
GET  /validar con la sesión degradada                           → 200 {...,"degradada":true,...,"ttl_s":15}
GET  /validar con una sesión abierta antes de la caída          → 200 {...,"degradada":false,...}
POST /sesion/cambiar-usuario  PIN ya usado antes en la web      → 200 {"type":1,"retorno":{...}} + cookie nueva
POST /otp/validar  código correcto, usuario que entró recientemente → 200 {...,"sesion":{...,"degradada":true}}
POST /empresas {"usuario":"ana@example.com","pais":"57"}        → 200 [{"alias":"E149","id_empresa":149,"nombre_empresa":"Empresa 149"}, ...]
GET  /sesion/empresas                                           → 503 {"type":0,"message":"Servicio no disponible"}
```

### Qué hace el front

=== "JavaScript (fetch)"

    ```js
    async function iniciarSesion(usuario, password, pais, idEmpresa) {
      let r;
      try {
        r = await fetch('/cuenti-auth/login', {
          method: 'POST', credentials: 'include',
          headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'cuenti' },
          body: JSON.stringify({ usuario, password, pais, id_empresa: idEmpresa }),
          signal: AbortSignal.timeout(30_000),   // con el ERP lento, el login puede tardar: no lo cortes antes
        });
      } catch {
        return aviso('No pudimos conectarnos. Revisa tu conexión e intenta de nuevo.');
      }
      const cuerpo = await r.json().catch(() => ({}));
      if (r.status === 503) {
        // ERP caído (o lento) y este usuario no puede entrar en contingencia: no digas «clave incorrecta»
        return aviso('No pudimos validar tu clave en este momento. Intenta en unos minutos.');
      }
      if (r.status === 429) return aviso(`Espera ${r.headers.get('Retry-After')} s e intenta de nuevo.`);
      if (!r.ok) return aviso(cuerpo.message || 'Usuario o contraseña incorrectos');
      if (cuerpo.sesion?.degradada) {
        aviso('Cuenti funciona en modo de contingencia: algunos datos pueden estar desactualizados.');
      }
      return cuerpo;
    }
    ```

=== "curl"

    ```bash
    curl -sS -i -X POST 'https://app.<dominio>/cuenti-auth/login' \
      --max-time 30 \
      -H 'Origin: https://app.<dominio>' \
      -H 'X-Requested-With: cuenti' \
      -H 'Content-Type: application/json' \
      --data '{"usuario":"ana@example.com","password":"<clave>","pais":"57","id_empresa":149}'
    # Durante la caída: 200 con "degradada":true, o 503 {"type":0,"message":"Servicio no disponible"}
    ```

### Qué hace un backend

Nada distinto: valida con `/validar` como siempre. Si una operación necesita datos frescos del ERP (por ejemplo,
emitir un documento que el ERP debe numerar), puedes bloquearla mientras la sesión esté degradada. Con los
middlewares de [Proteger un backend](backend-validar.md#middleware-listo-para-copiar):

=== "Go"

    ```go
    api.HandleFunc("POST /api/facturas", func(w http.ResponseWriter, r *http.Request) {
    	id, _ := cuentiauth.De(r.Context())
    	if id.Degradada {
    		w.Header().Set("Content-Type", "application/json")
    		w.Header().Set("Retry-After", "60")
    		w.WriteHeader(http.StatusServiceUnavailable)
    		io.WriteString(w, `{"type":0,"message":"Disponible cuando el ERP vuelva"}`)
    		return
    	}
    	// ... emitir la factura con id.IDEmpresa
    })
    ```

=== "Node.js"

    ```js
    app.post('/api/facturas', (req, res) => {
      if (req.cuenti.degradada) {
        res.set('Retry-After', '60');
        return res.status(503).json({ type: 0, message: 'Disponible cuando el ERP vuelva' });
      }
      // ... emitir la factura con req.cuenti.id_empresa
    });
    ```

=== "Java"

    ```java
    @PostMapping("/api/facturas")
    public ResponseEntity<Map<String, Object>> facturar(@RequestAttribute(CuentiAuthFilter.ATRIBUTO) JsonNode cuenti) {
        if (cuenti.path("degradada").asBoolean(false)) {
            return ResponseEntity.status(503).header("Retry-After", "60")
                    .body(Map.of("type", 0, "message", "Disponible cuando el ERP vuelva"));
        }
        // ... emitir la factura con cuenti.path("id_empresa").asLong()
        return ResponseEntity.ok(Map.of("ok", true));
    }
    ```

No guardes `degradada` en tu base ni en una caché propia más allá del `ttl_s`: cambia a `false` sola cuando el ERP
vuelve.

## Errores y casos borde

| Situación | Respuesta | Qué hacer |
|---|---|---|
| Usuario que no entró recientemente intenta entrar | `503 {"type":0,"message":"Servicio no disponible"}` | mostrar «Intenta en unos minutos»; no decir «clave incorrecta» |
| Clave incorrecta durante la caída | el mismo `503` | igual que arriba |
| Clave cambiada en el ERP después del último login en línea | durante la caída sirve la clave anterior | nada: al volver el ERP, la revalidación decide |
| Login con código y el usuario no puede entrar en contingencia | `/otp/enviar` responde igual, pero el código no llega o `/otp/validar` responde `401 {"type":0,"message":"Código incorrecto o vencido"}`; si esa vía no está disponible, `503` | mostrar «Intenta en unos minutos» |
| PIN incorrecto, o usuario que nunca cambió con PIN en la web | `503 {"type":0,"message":"Servicio no disponible"}` | pedir la clave completa más tarde |
| Muchos logins seguidos en contingencia | `503 {"type":0,"message":"Servicio no disponible"}` | reintentar en unos segundos |
| ERP lento, sin caerse | `503` tras varios segundos, sin abrir sesión | tiempo de espera de al menos 30 s en el front; reintentar |
| El usuario cierra la pestaña mientras se espera al ERP | no se abre ninguna sesión | nada |
| Cambio de empresa o `GET /sesion/empresas` | `503` | ocultar o deshabilitar el selector de empresa mientras tanto |
| La sesión degradada es rechazada por el ERP al volver | `401 revocada` en `/validar` | el front lleva al login |
| Falla interna de cuenti-auth (no del ERP) | logins y `/validar` responden `503` | tu backend responde `503` (falla cerrado) |

## Limitaciones

- La contingencia solo existe para usuarios que entraron con éxito recientemente.
- El cambio de empresa y la lista de empresas de la sesión no tienen modo de contingencia.
- La revalidación ocurre solo cuando la sesión se usa: una sesión degradada que nadie usa sigue degradada hasta
  que termina.
- Los permisos de una sesión degradada son los del último login en línea del usuario.
