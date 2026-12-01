# Landing Page de Tejidos — Teje Ideas

Sitio web comercial estilo **atelier artesanal** para **[@teje_ideas01](https://www.instagram.com/teje_ideas01/)**, diseñado para exhibir sus piezas reales en crochet y trapillo y convertir visitas en encargos directos por WhatsApp.

## Ver la web en línea

**https://tejeideas.johanhernandez.dpdns.org/**

Repositorio: [Brokenearth/Landing-Page-de-Tejidos](https://github.com/Brokenearth/Landing-Page-de-Tejidos)

## Qué incluye esta versión

- **Identidad visual acorde al negocio (Atelier Palo de Rosa & Lino):** paleta cálida extraída de las piezas reales y del logo (`#FBF9F6`, `#F2ECE4`, `#261E1B`, `#9E4A5C`, `#B47B2B`) combinada con `Playfair Display` y `DM Sans`.
- **SEO técnico, local (Villavicencio + Colombia) y cumplimiento web:** etiqueta `canonical`, redirección 301 en `netlify.toml`, `robots.txt`, `sitemap.xml` con imágenes, `site.webmanifest`, tarjeta social `assets/og-teje-ideas.jpg` (`1200x630`), datos estructurados `WebSite`, `LocalBusiness` (`Villavicencio, Meta, CO`) + `OfferCatalog` (`CreativeWork`) y `FAQPage`, además de 4 páginas legales (`privacidad.html`, `terminos.html`, `cookies.html`, `reembolsos.html`) y consentimiento en el formulario.
- **Imágenes optimizadas en WebP real:** las 12 fotografías del catálogo en `assets/instagram/post-1..12.webp` están codificadas en WebP nativo sin metadatos EXIF.
- **Hero editorial asimétrico:** protagonizado por los bolsos en trapillo con movimiento parallax sutil.
- **Catálogo real de 12 piezas pre-renderizado con filtros y Lightbox:** filtrado por *Bolsos en trapillo*, *Bebé y calzado* y *Aretes y prendas*, con vista ampliada accesible por teclado (focus trap) y enlace directo a WhatsApp.
- **Preguntas frecuentes y configurador de pedido a medida:** sección FAQ para búsquedas de clientes y selección visual de tipo de pieza y tonos de hilo con casilla de consentimiento hacia `privacidad.html`.
- **Animaciones accesibles:** barra de progreso, reveals escalonados, contadores y parallax optimizados con `requestAnimationFrame` y soporte completo para `prefers-reduced-motion`.

## Estructura del proyecto

```
Landing-Page-de-Tejidos/
├── index.html          # Estructura semántica, catálogo pre-renderizado, FAQ y JSON-LD
├── privacidad.html     # Política de Privacidad (Ley 1581 de 2012 - Colombia)
├── terminos.html       # Términos y Condiciones de uso y encargos
├── cookies.html        # Política de Cookies y analítica sin cookies
├── reembolsos.html     # Política de Reembolsos y Garantías (Ley 1480 de 2011)
├── styles.css          # Sistema de diseño Atelier Palo de Rosa & Lino (WCAG AA)
├── app.js              # Filtros, Lightbox (focus trap), aviso, hidratación email y WhatsApp
├── robots.txt          # Directivas para rastreadores y ubicación del sitemap
├── sitemap.xml         # Sitemap XML con páginas legales e imágenes del catálogo
├── site.webmanifest    # Manifiesto PWA básico
├── netlify.toml        # Redirección 301 a dominio principal y cabeceras HTTP
├── assets/
│   ├── og-teje-ideas.jpg  # Tarjeta social Open Graph / Twitter (1200x630)
│   └── instagram/         # Fotos reales en WebP nativo (post-1..12.webp) y profile.jpg
├── README.md
└── .gitignore
```

## Despliegue en Netlify

Sitio estático puro (sin paso de compilación): conecta el repositorio en Netlify con directorio de publicación `/` y cada `push` a `main` actualiza **https://tejeideas.johanhernandez.dpdns.org/** automáticamente.
