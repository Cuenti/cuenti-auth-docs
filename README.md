# cuenti-auth: documentación para integradores

Guía pública para integrar fronts, backends, sistemas internos e integraciones de clientes con cuenti-auth, el
servicio de sesiones e identidad de Cuenti.

Sitio publicado: ver la sección «About» de este repositorio (GitHub Pages).

Este repositorio contiene solo documentación. El código del servicio, su operación y su configuración viven en
un repositorio privado.

## Editar localmente

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
```

Cada cambio en `main` se publica solo (`.github/workflows/publicar.yml`). La construcción es estricta: un enlace
roto hace fallar el despliegue.

## Reglas para quien edite

Esta documentación es pública. Nunca agregues hosts, IPs o dominios reales, llaves, tokens, cookies, variables de
configuración del servidor, rutas de administración u operación, ni umbrales de bloqueo antiabuso. Usa los
marcadores de la página de inicio (`<auth-host>`, `app.<dominio>`, `cab_<llave>`, `cpx_<token>`).
