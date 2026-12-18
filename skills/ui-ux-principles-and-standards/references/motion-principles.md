# Motion Performance and UI Animation Standards

Use motion to clarify state changes and spatial relationships, never to delay the user.

## Core Standards (Apply by Default)

### GPU Safe Performance and Accessibility
* Animate composited properties (`transform`, `opacity`, `clip-path`) instead of layout properties (`top`, `left`, `width`, `height`, `margin`).
* Respect `@media (prefers-reduced-motion: reduce)`: replace large movements and springs with instant changes or subtle opacity fades.
* Temporarily disable CSS transitions during light/dark theme switches so surfaces do not lag out of sync.

### Snappy Timing and Easing
* Micro interactions (press, hover, toggle): `120ms` to `200ms`.
* Overlays (dialogs, drawers, panels): `200ms` to `350ms`.
* Use `ease-out` for entrances (fast start, gentle settle) and `ease-in` for exits. Avoid `linear` easing for UI movement (use `linear` only for continuous progress bars or loaders).
* Animate accordions smoothly without height jumps (for example, CSS grid `grid-template-rows: 0fr` to `1fr`).
* Match animation to frequency of use: the more often a control or action is used, the less it should animate (keep high frequency actions near instant or un-animated).

## Situational Patterns (Use Only When Product Fits)

* **Subtle scale entrances and tooltip timing**: Enter popovers and menus from a slight scale (around `0.97`) with opacity instead of `0`; delay the first tooltip in a toolbar and show subsequent tooltips immediately while the user scans across items.
* **Directional and gesture physics**: Slide multi step flows directionally (left on next, right on back), preserve flick velocity on touch carousels or drawers, and apply rubber band resistance when dragging past edge boundaries.
* **Staging, secondary action, and follow through**: Dim backdrops behind modals, pair subtle confirmation shifts with state changes, and let child elements settle slightly after the parent container stops.
* **Expressive Disney principles**: Apply anticipation wind up, arcs, subtle squash and stretch, exaggerated feedback on milestone states, explicit pose to pose keyframes, consistent 3D depth/elevation (solid drawing), and cohesive overall appeal on consumer or playful apps. Keep serious dashboards, enterprise, and finance tools restrained and fast.
