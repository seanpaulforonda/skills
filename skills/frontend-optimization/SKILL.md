---
name: frontend-optimization
description: >-
  Applies browser performance, responsive CSS, media delivery, WebGL hygiene,
  scroll performance, HTTP caching, and form data handling standards when
  building or reviewing web frontends. Use when optimizing images, videos,
  fonts, 3D scenes, scroll effects, responsive layouts, forms, uploads,
  caching, or timestamps. Skip for backend database work, visual brand design,
  or SEO audits.
---

# Frontend Optimization

Build fast, responsive web frontends that handle media, fonts, scroll effects, forms, and client state cleanly. Supports two modes: **build** (apply standards directly while coding) and **review** (read only audit with file level proof).

## Step 1: Identify Product Type and Mode

Identify what kind of frontend you are working on first and skip rules that do not apply:
* **Static site or portfolio**: Focus on responsive images, video delivery, `.woff2` weights, `aspect-ratio`, lazy loading, `clamp()`, breakpoints, touch hover gating, scroll performance, HTTP caching tiers, and WebGL/3D lifecycle hygiene when 3D exists. Skip app state persistence or photo upload checks when absent.
* **Web app or dashboard**: Focus on route scoped JS splitting, HTTP and client caching, `bfcache` safe lifecycles, saving multi step state, UTC vs local timestamps, forms, and responsive table/grid overflow.
* **Form or media heavy app**: Focus on `autocomplete`, forgiving input normalization, `res.ok` error recovery, client side mobile photo compression, video bitrate and viewport gating, and responsive validation.

Choose the mode from the user's request:
* **Build mode** (user asks to build or optimize a page, layout, form, or asset pipeline): Load only the relevant reference files below and apply the rules directly in code.
* **Review mode** (user asks to audit or review frontend performance, responsiveness, or forms): Never edit files during the review pass. Cite exact files, line numbers, and concrete measurements (file sizes, unused weights, missing attributes), keep findings short and plain, and wait for user approval before fixing.

## Reference Files

Load only the files needed for the current task:
* Forms, inputs, error recovery, and mobile uploads: [references/forms.md](./references/forms.md)
* Breakpoints, touch hover gating, and fluid responsive layout: [references/responsive.md](./references/responsive.md)
* Assets, videos, fonts, WebGL/3D, scroll performance, caching, and timestamps: [references/performance.md](./references/performance.md)

## Review Output Format

Keep the review short, scannable, and readable for both engineers and non technical builders:
* Cite exact file paths and line numbers for every finding. Never guess or assume.
* Lead each item with plain English impact first, then give the concrete fix in one short sentence.
* Limit the review to the top 5 to 7 highest impact issues.
* Number items continuously across sections so the user can pick by number.
* End with a short **Working well** list (2 to 3 bullets max) and: `No files were edited. Reply "fix all" or list the numbers you want fixed.`

### Template

```markdown
# Frontend optimization review

Reviewed `<files>`. <One short summary sentence.>

## Performance and assets

1. **<Plain English title>** (`<file:line>`)
   * <One sentence on what slows down or shifts the page.>
   * Fix: <One short sentence on the change.>

## Responsive and forms

2. **<Plain English title>** (`<file:line>`)
   * <One sentence on what breaks on mobile or during input.>
   * Fix: <One short sentence on the change.>

## Working well

* <Short confirmed win with file path.>

No files were edited. Reply "fix all" or list the numbers you want fixed.
```
