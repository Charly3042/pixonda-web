# Páginas de clientes

## Un repositorio por cliente

Cada negocio tiene su propio repositorio: `pixonda-cliente-<nombre-del-negocio>` (ej. `pixonda-cliente-taqueria-el-fogon`).
Cada repo lleva su `index.html` y su `README.md` con los datos del cliente.

## Publicación

Igual que la página principal: Cloudflare Pages (gratis), dominio .com.mx propio del cliente apuntando a su proyecto.

## Datos

Las páginas de clientes no usan base de datos (SQL). Los pedidos y citas llegan por WhatsApp; no se guarda nada en un servidor. Los datos quedan en el WhatsApp del cliente y del negocio. Si algún día un cliente necesita guardar datos (cuentas, historial de pedidos), eso ya es otro servicio con base de datos y se cobra aparte, con sus medidas de seguridad y su aviso de privacidad.
