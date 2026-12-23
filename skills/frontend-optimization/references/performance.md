# Assets, Videos, Fonts, WebGL, Scroll, and Caching

## Images and Icons

* Compress raster photos to `.webp` or `.avif` (or serve through an image CDN or framework `<Image>`), and add responsive `srcset` and `sizes` attributes so mobile devices do not download desktop sized files.
* Add `decoding="async"` on non critical images and `<link rel="preconnect">` for external media CDNs sitting on the critical path.
* Use `.svg` for UI icons and crisp vector graphics.
* Always declare explicit `width` and `height` or CSS `aspect-ratio` on images and media containers to prevent Cumulative Layout Shift (CLS).
* Add `loading="lazy"` to images below the fold; keep above the fold hero images eager (`fetchpriority="high"` when appropriate).
* Protect Largest Contentful Paint (LCP): never mark hidden hover tooltips, modal images, or splash preloader frames with `loading="eager"` at full width, and never place `<link rel="prefetch">` on heavy desktop gated assets (such as `.glb` models) in `<head>`.

## Video Delivery

* Set `preload="none"` and a lightweight `poster` image on non hero `<video>` elements so offscreen videos do not trigger aborted fetches or waste bandwidth.
* Cap resolution and bitrate on CDN video delivery URLs when available (for example responsive widths and a 2 Mbps bitrate cap) and negotiate modern formats automatically.
* Gate preview or background autoplay with `IntersectionObserver` so videos play only in view and pause offscreen, and skip autoplay when `prefers-reduced-motion: reduce` or `navigator.connection?.saveData` is active.

## Fonts, Scripts, and Critical Styles

* Serve self hosted or CDN fonts in `.woff2` format (replace legacy `.woff` or `.ttf` files when `.woff2` is available), load only the exact font weights actually used in CSS, and set `font-display: swap` to prevent invisible text while fonts load.
* Preload critical stylesheets and primary hero fonts (`<link rel="preload">`) when they sit on the critical rendering path.
* Avoid render blocking `<script>` tags in `<head>` (use `defer` or `async`), split page scripts per route so lighter pages download zero bytes of heavy libraries, and lazy load heavy client libraries (3D, charts, maps, rich text editors) with dynamic `import()`.
* Place `-webkit-` vendor prefixed CSS properties before standard unprefixed declarations (for example `-webkit-backdrop-filter` before `backdrop-filter`) so production CSS minifiers such as LightningCSS do not strip the standard rule.

## Scroll Performance and Compositing

* Prefer native CSS scroll driven animations (`animation-timeline: view()` behind `@supports`) over JS scroll parallax when browser support and motion needs allow.
* Cache document Y offsets (`getBoundingClientRect().top + window.scrollY`) and remeasure only on width changes or `ResizeObserver` instead of reading layout on every scroll frame.
* Register scroll and touch listeners with `{ passive: true }` and coalesce DOM writes into a single `requestAnimationFrame` tick.
* Apply `will-change` sparingly and only while an element is actively animating; avoid permanent static `will-change` declarations across dozens of idle elements (especially `will-change: left, top` or `filter`).

## Heavy 3D and WebGL Rendering

* Hide or skip mounting intensive 3D canvases (Three.js / WebGL) on screens below `1100px` (or touch and low power devices) and render a lightweight static fallback image instead.
* Deduplicate 3D model loader promises in memory so `.glb` assets are never fetched twice on the same page, and compress geometry with Meshopt or Draco (`MeshoptDecoder` / `DRACOLoader`).
* Cap `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.75))` (or at most `2`) to prevent high DPI GPU fill rate bottlenecks.
* Lazy initialize WebGL canvases as they near the viewport (`IntersectionObserver`), pause `requestAnimationFrame` loops when offscreen or under `prefers-reduced-motion: reduce`, and explicitly dispose geometries, materials, textures, and the WebGL context (`renderer.dispose()` and `forceContextLoss()`) on teardown.

## Caching, Navigation Lifecycles, State, and Time

* Configure tiered HTTP `Cache-Control` headers at the host or CDN: revalidate HTML (`public, max-age=0, must-revalidate`), cache content hashed bundles and immutable fonts long term (`public, max-age=31536000, immutable`), and serve unhashed static media with moderate `max-age` plus `stale-while-revalidate`.
* Keep page lifecycles `bfcache` safe: pause active animation loops on `pagehide` when `event.persisted` is true and resume on `pageshow`, reserving full teardown for `!event.persisted`.
* Cache repeatable API responses cleanly; use session/storage preloading only when it measurably speeds up repeat views without blocking first paint.
* Persist multi step form or workflow state across refreshes so users do not lose progress on accidental reload.
* Always store and transmit timestamps in UTC (ISO 8601), and format them into the user's local timezone only at display time.
