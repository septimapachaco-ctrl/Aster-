# Agencia Aster — web one page

Sitio estático (HTML + CSS + JS, sin dependencias). Abrí `index.html` en el navegador o publicalo en cualquier hosting estático (Netlify, Vercel, GitHub Pages).

- **Tipografías:** Bricolage Grotesque (títulos en condensed / opsz 36, textos en regular) y Ms Madi (acentos), desde Google Fonts.
- **Paleta:** `#FFFFFF` · `#00E7FF` · `#00A3FF` · `#010978` · `#04044A` (variables en `styles.css`).
- **Estructura:** las 13 secciones del documento de arquitectura, cada una como módulo con `id` listo para pasar a `/servicios/...`, `/proyectos/...`, etc.

## WhatsApp
Todos los botones abren WhatsApp al +54 9 3873 64-4198 con un mensaje predeterminado. Para cambiarlo, editá `WHATSAPP_NUMBER` en `main.js`.

## Blog
- Listado: `blog/index.html`. Cada nota vive en su carpeta: `blog/nombre-de-la-nota/index.html`.
- Para sumar una nota: duplicá la carpeta de una nota existente, cambiá título, fecha, descripción y texto, y agregá su tarjeta en `blog/index.html` (y en el bloque "Blog" de `index.html` si querés que aparezca en la home).

## Reseñas de Google
Las tarjetas se generan desde `REVIEWS` en `main.js` (texto, estrellas y nombre). El botón "Ver todas nuestras reseñas en Google" usa `GOOGLE_REVIEWS_URL`: reemplazarlo por el link del Perfil de Empresa de Aster.

## Pendiente de completar con contenido real
- Logos de marcas (hoy se muestran los nombres en texto).
- Imágenes del caso Abasto El Moro (frame de video en carnicería, post de Meta Ads, foto de distribuidora o atención).
- Segundo caso (diseño web): definir Formar o Sinergia y completar sus datos.
- Fotos del equipo, reseñas reales de Google y link al perfil.
- Imágenes de las notas del blog (la imagen recomendada está como comentario en cada nota).
- Los logos de `assets/` se recortaron de la pieza de marca; conviene reemplazarlos por los SVG originales.
