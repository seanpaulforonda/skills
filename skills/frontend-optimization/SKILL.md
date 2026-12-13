---
name: frontend-optimization
description: >-
  Applies browser performance, responsive CSS, asset optimization, and form data
  handling standards when building or reviewing web frontends. Use when optimizing
  images, fonts, 3D scenes, responsive layouts, forms, uploads, client caching, or
  timestamps. Skip for backend database work, visual brand design, or SEO audits.
---

# Frontend Optimization

Build fast, responsive web frontends that handle forms, media, fonts, and client state cleanly. Supports two modes: **build** (apply standards directly while coding) and **review** (read only audit with file level proof).

## Step 1: Identify Product Type and Mode

Identify what kind of frontend you are working on first and skip rules that do not apply:
* **Static site or portfolio**: Focus on image compression, `.woff2` weights, `aspect-ratio`, lazy loading, `clamp()`, breakpoints, and 3D gating if WebGL exists. Skip app state persistence or photo upload checks when absent.
* **Web app or dashboard**: Focus on client caching, saving multi step state, UTC vs local timestamps, forms, and responsive table/grid overflow.
* **Form or media heavy app**: Focus on `autocomplete`, forgiving input normalization, client side mobile photo compression, and responsive validation.

Choose the mode from the user's request:
* **Build mode** (user asks to build or optimize a page, layout, form, or asset pipeline): Load only the relevant reference files below and apply the rules directly in code.
* **Review mode** (user asks to audit or review frontend performance, responsiveness, or forms): Never edit files during the review pass. Cite exact files, line numbers, and concrete measurements (file sizes, unused weights, missing attributes), keep findings short and plain, and wait for user approval before fixing.

## Reference Files

Load only the files needed for the current task:
* Forms, inputs, and mobile uploads: [references/forms.md](./references/forms.md)
* Breakpoints and fluid responsive layout: [references/responsive.md](./references/responsive.md)
* Assets, fonts, 3D gating, caching, and timestamps: [references/performance.md](./references/performance.md)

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
