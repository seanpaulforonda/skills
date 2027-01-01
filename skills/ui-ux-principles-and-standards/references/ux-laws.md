# UX Laws as Concrete UI Rules

Apply these laws when laying out screens, controls, navigation, and forms.

## Fitts's Law and Hit Areas

* Make primary buttons, links, and touch targets at least `44px x 44px` on mobile (or expand the clickable hit area with padding or pseudo elements when the visible icon is smaller).
* Place frequent actions close to where the user's cursor or thumb already sits (bottom reach on mobile, inline near the affected item on desktop).
* Separate destructive actions (delete, cancel subscription) from primary confirm actions so users do not tap them by mistake.

## Hick's Law

* Limit top level navigation and primary action groups to the fewest clear choices needed.
* Break multi step flows (checkout, onboarding, complex forms) into progressive steps instead of dumping every field onto one screen.
* Keep one clear primary call to action per section or dialog.

## Jakob's Law

* Follow established web and platform conventions for navigation placement, search bars, form layouts, cart icons, and modal close buttons (`Esc` key + top right close button).
* Do not invent novel gestures or non standard icons for common actions when a familiar pattern works.

## Miller's Law

* Chunk dense information (pricing features, settings, form sections, tables) into scannable groups of roughly 4 to 7 items with clear headings.

## Postel's Law

* Be liberal in what inputs the UI accepts: allow spaces, dashes, or parentheses in phone and card numbers, trim leading/trailing whitespace, lowercase emails automatically, and allow apostrophes or hyphens in name fields.
* Be strict in what the UI outputs: normalize values before sending to the backend and display clean, consistent formatting.

## Doherty Threshold

* Acknowledge every user action within `400ms` (optimistic update, button pending state, or immediate skeleton loader) so the interface never feels frozen.

## Frequency of Use

* Surface the actions users run every day directly in the main view.
* Move rare or destructive actions (export data, delete account, advanced settings) into secondary menus or settings screens.

## User Control and Freedom

* Confirm destructive actions (delete, revoke, cancel plan) or offer an Undo toast so mistakes are recoverable.
* Let users cancel modals, dialogs, and multi step flows without losing already entered work unexpectedly.

## Law of Proximity

* Group related elements (a label, its input, and its helper or error text) with tighter spacing than the gap separating unrelated fields, cards, or sections.
* Keep action buttons visually closer to the content or form they control than to neighboring sections.

## Von Restorff Effect

* Make the single primary action per view or dialog visually distinct (solid fill, contrast, or weight) from secondary and cancel buttons.
* Highlight active navigation items, selected states, and validation errors with clear visual contrast rather than subtle tint shifts alone.

## Serial Position Effect

* Place the most important navigation destinations at the start and end of nav bars and mobile tab bars (for example, Home first and Profile or primary action last), and put lower priority items in the middle.

## Tesler's Law

* Absorb inherent complexity in code instead of pushing it onto the user: provide sensible defaults, prefill known values, auto detect formats (such as card type or timezone), and compute derived totals automatically.

## Goal Gradient Effect (Multi Step Flows)

* Show a clear progress bar or step indicator (such as `Step 2 of 4`) in multi step forms, checkouts, and onboarding flows so users can see how close they are to finishing.
