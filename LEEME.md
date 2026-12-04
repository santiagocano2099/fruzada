# FRUZADA — sitio web (fruzada.com)

Sitio estático: no requiere servidor, base de datos ni pagos. Se monta gratis en minutos.

## Archivos
- `index.html` — el sitio completo (HTML, CSS y JS en un solo archivo, sin librerías)
- `404.html` — página de error
- `robots.txt`, `sitemap.xml` — SEO
- `favicon-48.png`, `apple-touch-icon.png`, `icon-512.png`, `site.webmanifest` — íconos
- `og-image.jpg` — imagen al compartir en WhatsApp, Facebook, X (foto real del producto)
- `img/` — fotos del producto en .webp (empaques, fotos reales, pasos)
- `video/` — video en .mp4 (H.264, ~2 MB) y su portada
- `_headers` — seguridad y caché (Netlify y Cloudflare Pages lo leen solos)

## Opción 1 (la más fácil): Netlify Drop — 2 minutos
1. Entra a https://app.netlify.com/drop
2. Arrastra la carpeta completa `fruzada`.
3. Crea cuenta gratis para conservarlo.
4. Site settings → Domain management → Add domain → `fruzada.com`.
5. En tu proveedor de dominio, apunta los DNS como te indique Netlify. El HTTPS se activa solo.

## Opción 2: Cloudflare Pages (recomendada si el dominio está en Cloudflare)
1. https://dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets.
2. Sube la carpeta. Luego Custom domains → `fruzada.com`.

## Opción 3: GitHub Pages
1. Crea un repositorio, sube los archivos a la raíz.
2. Settings → Pages → Deploy from branch `main` / root.
3. Custom domain: `fruzada.com`.

## Después de publicar (SEO)
1. Google Search Console (https://search.google.com/search-console): agrega `fruzada.com`, verifica y envía `https://fruzada.com/sitemap.xml`.
2. Crea el Perfil de Negocio en Google (Google Maps) con el mismo teléfono y la URL.
3. Prueba datos estructurados: https://search.google.com/test/rich-results
4. Prueba velocidad: https://pagespeed.web.dev

## Qué revisar/editar antes de publicar
Busca en `index.html` y ajusta:
- **Sabores**: Fresa, Piña, Manzana (objeto `F` en el script y lista JSON-LD arriba).
- **Redes**: enlaces a Instagram/Facebook/TikTok `fruzada` en el pie de página — confirma los usuarios reales.
- **Teléfono**: 771 244 4806 (`wa.me/527712444806`).
- **Afirmaciones**: la línea Kids dice "sin azúcares añadidos / sin sellos". Verifica que cada texto coincida con la etiqueta.
- **Fotos reales**: cuando tengan fotos de producto, cambia las ilustraciones SVG o súmalas (usa formato .webp y `alt` descriptivo).

## Cambios del 3 dic 2026
- Fotos reales de los empaques y del producto, optimizadas en .webp.
- Video comprimido para web: se reproduce en silencio al llegar a él y solo se descarga en ese momento.
- Se destaca: sin sellos de advertencia, un solo ingrediente, sin azúcar añadida, vegana y sin gluten.
- SEO: datos estructurados de producto (con información nutrimental), video y preguntas frecuentes; sitemap con imágenes y video.
- Al subir a GitHub: sube también las carpetas `img` y `video` y el archivo `og-image.jpg`. `og-image.png` ya no se usa.
- Iconotipo (la piña del logo) en el menú, la pestaña del navegador y el ícono de la app. `favicon.svg` ya no se usa.
- Fotos de la galería reemplazadas por las fotos de producto con fruta (fresa, piña y manzana).
