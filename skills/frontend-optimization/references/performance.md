# Assets, Fonts, 3D, Caching, and State

## Images and Icons

* Compress raster photos to `.webp` or `.avif` (or serve through an image CDN such as Cloudinary or framework `<Image>`).
* Use `.svg` for UI icons and crisp vector graphics.
* Always declare explicit `width` and `height` or CSS `aspect-ratio` on images and media containers to prevent Cumulative Layout Shift (CLS).
* Add `loading="lazy"` to images below the fold; keep above the fold hero images eager (`fetchpriority="high"` when appropriate).

## Fonts, Scripts, and Critical Styles

* Serve self hosted or CDN fonts in `.woff2` format, load only the exact font weights actually used in CSS, and set `font-display: swap` to prevent invisible text while fonts load.
* Preload critical stylesheets and primary hero fonts (`<link rel="preload">`) when they sit on the critical rendering path.
* Avoid render blocking `<script>` tags in `<head>` (use `defer` or `async`) and lazy load heavy client libraries (3D, charts, maps, rich text editors) with dynamic `import()`.

## Heavy 3D and Client Rendering

* Hide or skip mounting intensive 3D canvases (Three.js / WebGL) on screens below `1100px` (or low power devices) and render a lightweight static fallback image instead.

## Caching, State, and Time

* Cache static assets and repeatable API responses cleanly; use session/storage preloading only when it measurably speeds up repeat views without blocking first paint.
* Persist multi step form or workflow state across refreshes so users do not lose progress on accidental reload.
* Always store and transmit timestamps in UTC (ISO 8601), and format them into the user's local timezone only at display time.
