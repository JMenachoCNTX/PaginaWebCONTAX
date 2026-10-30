# Página web de CONTAX

## Para qué sirve
Sitio web público (de presentación) del estudio contable CONTAX. Secciones: Inicio, Proceso, Servicios, Nosotros, Planes (Básico, Estándar, Premium), Preguntas frecuentes y Contacto. Tiene modo claro/oscuro automático (las fotos cambian según el tema) y un **chatbot** que responde por palabras clave.

## Para qué empresa
CONTAX — contabilidad e impuestos (Santa Cruz, Bolivia). Contacto que muestra: WhatsApp 690-21969 e info@contaxbolivia.com.

## Cómo está armado (archivos principales)
- `index.html` — toda la página (HTML + CSS + JavaScript, ≈520 líneas).
- `fotos-web/` — fotos del contador virtual, cada una en versión `-blanco` (tema claro) y `-noche` (tema oscuro).
- `logos/`, `objetos-web/` (objetos 3D), `iconos/` (favicon e íconos de app).
- `CNAME` — dominio propio.

## Dónde se guardan los datos
No guarda datos. Los botones de contacto abren WhatsApp (`wa.me`). No hay formularios conectados a ningún servidor.
El chatbot tiene preparada una variable `AI_ENDPOINT` (vacía) para conectarlo en el futuro a DeepSeek mediante un servidor intermedio.

## Cómo se publica
GitHub Pages con dominio propio **contaxbolivia.com** (archivo `CNAME`). Cada cambio subido a GitHub se publica solo.
Commits con mensajes descriptivos en español (no usa números de versión).

## Cuidados importantes
- **El repositorio es PÚBLICO.** La clave (API Key) de DeepSeek u otra IA **nunca** debe ir en `index.html`: debe vivir en un servidor (por ejemplo una Cloud Function) y `AI_ENDPOINT` debe apuntar a ese servidor.
- Al agregar una foto nueva, subir las dos versiones (`-blanco` y `-noche`) con el mismo nombre base.
- No borrar ni cambiar `CNAME`: el dominio dejaría de funcionar.
