# Functional UI Feedback, States, and Error Prevention

## Core Standards (Apply by Default)

### The 5 UI States
Every data driven view or interactive component must handle all five states instead of only the happy path:
* **Loading**: Use skeleton loaders matching the final layout shape for lists, cards, and grids so the page does not jump when data arrives.
* **Empty**: Show a clear empty state explaining why nothing is there and a direct button to create or add the first item.
* **Error**: Show a plain, user safe message and a clear retry action rather than failing silently or printing raw error codes.
* **Pending / Disabled**: Acknowledge clicks immediately (`< 400ms`) with a disabled or pending state until async work finishes.
* **Overflow / Edge cases**: Handle long user names, long titles (`truncate` or `line-clamp`), 0 items, and large lists without breaking layout alignment.

### Buttons and Duplicate Action Prevention
* Provide distinct hover, `focus-visible`, active press, and disabled states.
* Lock submit and payment buttons immediately after the first tap or click and show a pending label (`Saving...`, `Processing...`) until the request settles.
* Re enable the button cleanly in `finally` or on error so the user can retry.

### Clear Labels and Error Prevention
* Use specific action verbs (`Save changes`, `Create account`, `Pay $29`) instead of vague labels (`Submit`, `OK`, `Process`).
* Keep persistent `<label>` elements on form inputs instead of relying on placeholders that disappear when typing.
* Prevent mistakes before submission with inline validation, clear format hints, and sensible defaults.

### Scannable Typography and Alignment
* Right align numeric columns in tables and apply `tabular-nums` (`font-variant-numeric: tabular-nums`) so digits line up for quick comparison.
* Left align multi line body paragraphs instead of centering them so the eye has a consistent left edge to scan.
* Use sentence case for UI labels, buttons, and menu items (`Save changes`, `Billing settings`) rather than Title Case.
* Baseline align mixed text sizes on the same line (such as `$240` beside `a night`) instead of vertically centering them.

### Core Accessibility
* Maintain WCAG contrast ratios: at least `4.5:1` for normal body text and `3:1` for large text, icons, and UI boundaries.
* Use semantic `<button>` and `<a>` elements instead of clickable `<div>` elements so keyboard and screen reader users can operate every control.
* Support full keyboard navigation (`Tab` order, `Enter`/`Space` activation, `Esc` to close overlays).

### Surface Geometry
* Match nested rounded corners with concentric border radius (`innerRadius = max(0, outerRadius - padding)`) so inner cards, inputs, and buttons align cleanly inside outer containers.

## Situational Patterns (Use Only When Product Fits)

* **Splash screen**: Use only on heavy apps or PWAs that must hydrate auth or assets before rendering the first view. Skip on fast websites and landing pages.
* **Wrong password shake**: Optional brief horizontal shake on failed login or PIN entry, always paired with a readable inline error message.
* **Onboarding and FAQs**: Include guided first run steps on complex apps, and an FAQ section on marketing, SaaS pricing, or checkout pages. Skip on internal tools or simple utilities.
