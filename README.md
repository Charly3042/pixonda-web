# Pixonda · Página web

Páginas web para negocios de comida y belleza en Uruapan, Michoacán.
Eslogan: "Que te encuentren. Que te compren."

## Archivos

- `index.html` — la página completa en un solo archivo (versión actual: v3).
- `docs/precios-garantia-dominio.md` — reglas de precios, garantía y dominio.
- `clientes/` — cómo se crea el repositorio de cada cliente.
- `CHANGELOG.md` — historial de versiones.

## Publicar

La página es estática (solo HTML, sin base de datos). Se publica en Cloudflare Pages (gratis):

1. En Cloudflare, crea un proyecto de Pages conectado a este repositorio.
2. Apunta el dominio `pixonda.com.mx` (registrado en Akky) al proyecto con los DNS que te dé Cloudflare.
3. Cada cambio que se suba al repositorio se publica solo.

## Datos de los clientes

Esta página no guarda datos: el formulario solo arma un mensaje de WhatsApp. No hay base de datos (SQL) ni servidor que guardar. Los datos quedan en WhatsApp. Ver `clientes/README.md`.

## Pendientes antes de publicar

- Número real de WhatsApp de Pixonda (hoy hay uno provisional 452 000 0000).
- Nombre completo del titular para el aviso de privacidad.
- Precios de los extras.
- Decidir nombres de los demos.
