# Sitio de Danilo Molina — instrucciones para Claude

Este repo es el sitio **https://danilomolina.cl**. Lo administra el propio Danilo
(especialista en Google Ads / Meta Ads, Google Partner, Osorno, Chile) con tu ayuda.
Danilo sabe de marketing y métricas, pero no es programador: explicale en lenguaje
simple qué vas a cambiar y nunca des por sentado que conoce git o HTML.

- Respondé siempre en **español, tuteando** (es chileno).
- Antes de tocar algo, decí en una o dos líneas qué vas a cambiar y dónde.
- Después de cambiar, contá qué quedó distinto y cómo verlo.

## Cómo está armado

Sitio estático: HTML + CSS + JS, **sin build, sin frameworks, sin npm**. No agregues ninguno.

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la página (es one-page) |
| `styles.css` | Todos los estilos, en un solo archivo |
| `main.js` | Año dinámico del footer + reproductor de videos de testimonios |
| `img/` | Imágenes. `img/clientes/` = logos de clientes. `img/otros/` = sin uso |
| `CNAME` | Dominio de GitHub Pages. **No borrar ni editar nunca** (se cae el sitio) |
| `robots.txt`, `sitemap.xml`, `llms.txt` | SEO y visibilidad en IAs (ver abajo) |

Secciones de `index.html` (por `id`): `home` (hero), `about` (sobre mí),
`platforms` (plataformas), `clientes`, `methodology` (metodología),
`testimonials` (testimonios), `contact`.

### Testimonios en video
Cada tarjeta de video lleva el ID de YouTube en el atributo `data-youtube-id`
(por ejemplo, de `https://youtube.com/shorts/AbC123xyz` el ID es `AbC123xyz`).
Para sumar uno, copiá una tarjeta existente y cambiá ID, miniatura, nombre y texto.
`main.js` ya maneja cualquier cantidad de videos: no hace falta tocarlo.

## Publicar

GitHub Pages publica automáticamente lo que esté en la rama **`main`**.
Tarda 1–2 minutos. El dominio pasa por Cloudflare: si después de unos minutos
no se ve el cambio, recargar forzado (Ctrl+Shift+R) o purgar caché en Cloudflare.

- Si estás trabajando en otra rama (por ejemplo, en Claude Code web), el cambio
  **no está publicado** hasta que llegue a `main`. Decíselo a Danilo y explicale
  cómo hacerlo (merge del pull request).
- Commits chicos, uno por cambio, con mensaje en español que diga qué cambió
  ("Agregar testimonio de X", "Cambiar teléfono de contacto").
- Antes de publicar, revisá que el HTML no quedó roto (etiquetas sin cerrar,
  rutas de imágenes que no existen).
- Si algo se rompe: `git revert` del commit que lo rompió y publicar. No uses
  `push --force` ni reescribas el historial.

## Marca (no inventar estilos nuevos)

- Verde oscuro `#084734` (`--color-dark`), verde medio `#0e5a41` (`--color-medium`),
  verde lima `#CEF17B` (`--color-accent`), blanco.
- Tipografías: **Poppins** (todo) y **Baloo 2** (citas/destacados).
- Usá siempre las variables CSS de `:root` en `styles.css`, no colores sueltos.
- Logo: `img/logo.png` (versión blanca).
- El sitio tiene que verse bien en **celular** primero: cualquier cambio de diseño
  revisalo también en pantallas angostas.

## Imágenes

- Formato `.webp` o `.jpg`, idealmente menos de 300 KB. Si Danilo pasa una foto
  pesada, ofrecé achicarla antes de subirla.
- Siempre con `alt` descriptivo (sirve para SEO y accesibilidad).
- Logos de clientes van en `img/clientes/`.

## Medición — no tocar sin que Danilo lo pida

En el `<head>` y el `<body>` de `index.html` hay:
- **Google Tag Manager** `GTM-N4GL5R3G` (dos bloques: uno en `<head>`, otro justo después de `<body>`)
- **Google Analytics 4** `G-DVJVD63HKE` (gtag)
- Meta de verificación de **Google Search Console** (`google-site-verification`)

No borres ni dupliques estos bloques al editar el `<head>`. Si Danilo quiere
agregar un píxel (Meta, LinkedIn, etc.), lo ideal es cargarlo desde Tag Manager,
no pegarlo en el HTML.

### Ver métricas
No tenés acceso directo a Analytics ni a Search Console (salvo que Danilo haya
conectado una integración en esta sesión). Las métricas se miran en:
- **Google Analytics 4** → visitas, de dónde llegan, qué hacen en la página
- **Google Search Console** → búsquedas en Google, posiciones, páginas indexadas
- **Cloudflare** → tráfico total del dominio

Si Danilo quiere que analices métricas, pedile un **export (CSV) o captura** de
GA4 / Search Console y trabajá sobre eso: resumí lo importante, compará períodos y
proponé cambios concretos al sitio que respondan a lo que muestran los datos.

## SEO y visibilidad en IAs (GEO)

El sitio tiene datos estructurados para que Google y las IAs (ChatGPT, Perplexity,
Gemini) entiendan quién es Danilo. **Mantenelos sincronizados con el contenido:**

- **JSON-LD** en el `<head>` (`<script type="application/ld+json">`): servicios,
  dirección, teléfono, redes. Si cambia algo de eso en la página, actualizalo acá también.
- **`llms.txt`**: resumen en texto plano para IAs. Actualizalo si cambian servicios,
  clientes destacados o datos de contacto.
- **`sitemap.xml`**: cuando hagas un cambio de contenido, actualizá `<lastmod>` a la fecha del día.
- **`robots.txt`**: permite a los crawlers de IA. No lo restrinjas.
- `canonical` y `og:url` apuntan a `https://danilomolina.cl/` (sin `www`). No cambiarlo.
- La imagen para compartir en redes es `img/og-image.jpg` (1200×630).

## Contacto y textos

- WhatsApp de contacto: `https://wa.me/+56959927349` (aparece en varios botones:
  si cambia, buscá y cambiá **todos**).
- Los textos son de Danilo: si te pide reescribir algo, proponé la versión y
  esperá su OK antes de publicar.

## Reglas fijas

- **No borrar** `CNAME`, los bloques de medición, ni el JSON-LD.
- **Mantener el footer**: el año se genera solo con JavaScript (`#current-year`,
  no lo pongas a mano) y el crédito "Página web diseñada y desarrollada por
  Teo Cicciari" se queda.
- Nada de librerías o frameworks nuevos para cosas que se resuelven con HTML/CSS.
- Si un pedido es grande (página nueva, rediseño de una sección, formulario con
  backend, blog), o algo se rompió y no sabés cómo arreglarlo, sugerile a Danilo
  hablar con Teo Cicciari (quien hizo el sitio): https://teocicciari.com.ar/
