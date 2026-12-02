# Despliegue de Pixonda — pixonda.com.mx

Paquete actualizado: 1 dic 2026. Sitio estático, un solo archivo HTML
con CSS, JS y fotos incrustadas. No necesita base de datos ni PHP.

## Manifiesto (lo que se sube a `public_html`)

| Archivo | Tamaño | Qué es |
|---|---|---|
| `index.html` | 634,331 bytes | El sitio completo (v3.5, precios v3.5, 90 días, SEO y correcciones legales, 1 dic 2026) |
| `robots.txt` | 68 bytes | Reglas para buscadores |
| `sitemap.xml` | ~1 KB | Mapa del sitio para Google |
| `og-image.jpg` | ~56 KB | Imagen para compartir en redes (1200×630) |
| `google9b4925d37126b465.html` | — | Verificación de Google Search Console. NO borrar. |
| `imagenes/*.webp` (14 archivos) | ~448 KB en total | Las 14 fotos del sitio. Opcional: el sitio NO las necesita porque las lleva incrustadas en base64. |

No hay zips, ni modelo de costos, ni PDFs dentro de este paquete: eso es
documentación interna y NO se publica.

## Qué contiene el sitio

- Página principal de Pixonda: hero, beneficios, 3 demos navegables
  (computadora y celular), calculadora de ahorro vs. apps de reparto,
  precios, extras, cómo trabajamos, preguntas frecuentes,
  contacto y aviso de privacidad.
- Demos (dentro de `index.html`, se generan con JavaScript):
  - **Taquería Kevin Ortiz**
  - **Cocina Doña Lety**
  - **Naomi Reyes estética**
- Precios vigentes: Básico **$349/mes**, Negocio **$449/mes**, Pro **$799/mes**;
  sin pago inicial; cobro desde que el cliente aprueba su página;
  90 días para cancelar sin deber los meses restantes; dominio a nombre
  del cliente a partir del día 91.
- Extras con precio: Redes Básico **$1,499/mes**, Redes Completo
  **$2,499/mes**, Combo Redes + Campañas **$2,199/mes**, Campañas en
  Facebook e Instagram **$1,000/mes + pauta**.
- Contacto: correo **contacto@pixonda.com.mx**, Facebook
  (https://www.facebook.com/p/Pixonda-61596892508738/) e Instagram
  (https://www.instagram.com/pixonda.mx/).
  No hay número de WhatsApp de Pixonda en el sitio.
- Las menciones de WhatsApp que quedan son solo la función del producto
  (las páginas de los clientes reciben pedidos/citas por el WhatsApp del
  cliente) y los botones de prueba de las demos, que abren `wa.me/?text=`
  SIN número: el visitante elige a quién enviar el mensaje de prueba.

## Pasos para subirlo en hPanel (Hostinger)

1. Entrar a **hPanel** (https://hpanel.hostinger.com) con la cuenta
   de Hostinger de Pixonda.
2. **Dominios → pixonda.com.mx**: confirmar que el dominio esté asignado
   a este plan de hosting. Si pidiera nameservers, usar los que
   muestre hPanel para este plan (no inventar otros).
3. **Administrador de archivos → public_html**.
   - Si hay archivos por defecto (por ejemplo `default.php`), borrarlos.
   - **Subir** `index.html` a la raíz de `public_html`.
   - **Subir** la carpeta `imagenes/` completa a `public_html/imagenes/`
     (opcional, para tener las fotos servidas desde el dominio).
   - **Subir** `robots.txt`, `sitemap.xml`, `og-image.jpg` y
     `google9b4925d37126b465.html` a la raíz de `public_html`.
   - No subir ningún zip.
4. **Activar SSL gratis**: en hPanel → **Seguridad → SSL** (o
   **Dominios → pixonda.com.mx → SSL**): instalar el certificado gratuito
   (Lifetime SSL) para `pixonda.com.mx` y `www.pixonda.com.mx`, y activar
   **forzar HTTPS** (redirigir todo el tráfico a https).
5. Esperar a que el SSL quede activo (suele tardar minutos; el DNS puede
   tardar hasta unas horas si se tocó algo). No hace falta tocar nada más:
   el sitio es estático y no requiere configurar PHP ni base de datos.

## Lista de verificación posterior

Probar en el navegador (modo incógnito para evitar caché):

| URL | Qué debe devolver / verse |
|---|---|
| https://pixonda.com.mx/ | 200. Página de Pixonda, hero "Que te encuentren. Que te compren." |
| https://pixonda.com.mx/ | El candado HTTPS cerrado (sin aviso de "no seguro") |
| http://pixonda.com.mx/ | Debe redirigir a https://pixonda.com.mx/ |
| https://www.pixonda.com.mx/ | 200, mismo sitio |
| Sección Demos (pestañas Taquería / Restaurante / Estética) | Las 3 demos: Taquería Kevin Ortiz, Cocina Doña Lety, Naomi Reyes estética |
| Demo Taquería → agregar tacos | El contador y el total suben; el botón "Pedir por WhatsApp" abre un mensaje de prueba SIN número |
| Calculadora (ventas, comisión, paquete) | Cambia el ahorro al mover los controles; paquetes $349 / $449 / $799 |
| Sección Contacto | Correo contacto@pixonda.com.mx y botones "Facebook · Pixonda" e "Instagram · @pixonda.mx" (NO debe haber formulario de WhatsApp ni número) |
| Precios | Básico $349, Negocio $449, Pro $799; "90 días para cancelar sin deber los meses restantes"; "dominio a tu nombre al día 91" |
| Extras | Redes Básico $1,499, Redes Completo $2,499, Combo $2,199, Campañas $1,000 + pauta |
| https://pixonda.com.mx/imagenes/trompo.webp | 200 (solo si se subió la carpeta `imagenes/`) |

## Si algo falla

- **Página en blanco o error 404**: revisar que `index.html` esté en la
  raíz de `public_html` (no dentro de una subcarpeta).
- **Sigue saliendo la página vacía de antes**: es caché DNS o del
  navegador; probar en incógnito y esperar la propagación.
- **Aviso "no seguro"**: el SSL aún no está activo; revisar el paso 4 y
  esperar unos minutos.
- **Las fuentes se ven distintas**: el sitio usa Google Fonts; sin
  internet se ve con la fuente del sistema, es normal.

## Pendientes que NO bloquean el despliegue

- Nombre completo del titular para el aviso de privacidad (el aviso dice
  genéricamente "Pixonda, marca operada en Uruapan, Michoacán"; falta el
  nombre de Carlos cuando él lo proporcione).
- Número real de WhatsApp de Pixonda (cuando Carlos lo tenga, se podrá
  volver a poner el formulario de contacto por WhatsApp).
