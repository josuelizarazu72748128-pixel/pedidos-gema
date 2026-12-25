# Fotos de artículos en préstamo (pedestales, tul, flores eternas, tabla, soporte)

Coloca aquí una foto cuadrada (proporción 1:1, ideal 800x800 px) por cada
artículo, con el nombre EXACTO indicado abajo. La app prueba primero el
`.webp`; si no lo encuentra, prueba `.jpg` y luego `.png` (en ese orden,
editable en `CONFIG.extensionesFotoPrestamo` dentro de `index.html`). En
cuanto el archivo exista, la tarjeta lo muestra sola y reemplaza el
ícono que aparece mientras tanto — no hace falta tocar ningún código.

Archivos que espera la app (`index.html`, sección `CONFIG.tortaEspecial.prestamos`),
en `.webp`, `.jpg` o `.png`:

- `pedestal-plastico.webp`
- `pedestal-vidrio.webp`
- `pedestal-cristal.webp`
- `tul.webp`
- `flores-eternas.webp`
- `tabla.webp`
- `soporte-fierro.webp`

Si se agrega un préstamo nuevo en el `CONFIG`, basta con subir la foto
con el mismo `id` que se le puso en ese objeto.
