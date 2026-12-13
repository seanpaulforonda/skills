# Responsive Layout and Fluid Scaling

## Viewport Ranges

Test and support four core width ranges without horizontal overflow:
* **Mobile**: `320px` to `480px`
* **Large phone to small tablet**: `480px` to `768px`
* **Tablet landscape and small laptop**: `768px` to `1024px`
* **Standard desktop**: `1024px` to `1400px` (and wider monitors with centered max width containers)

## Fluid Scaling

* Use CSS `clamp(min, preferred, max)` for headings, body typography, and section padding so layouts scale smoothly between breakpoints instead of snapping abruptly.
* Avoid fixed pixel widths on containers that exceed `320px`; use `width: 100%` paired with `max-width`.
* Use `100dvh` (or `min-height: 100dvh`) instead of `100vh` for full screen heroes and modals so mobile browser address bars do not clip content.
* Ensure tables, code blocks, and wide grids scroll cleanly inside their own container (`overflow-x: auto`) rather than pushing the whole page wider.
