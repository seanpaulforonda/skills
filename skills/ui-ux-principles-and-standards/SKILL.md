---
name: ui-ux-principles-and-standards
description: >-
  Applies practical UX laws, functional UI feedback standards, and performance safe
  motion principles when building or reviewing web and app interfaces. Use when
  building new screens, forms, or interactive components, or when auditing existing
  UI for usability, feedback clarity, and interaction quality. Skip for backend
  only code, database work, or pure brand/visual art direction.
---

# UI/UX Principles and Standards

Build interfaces that follow proven UX laws, handle every UI state, give immediate feedback, and animate without layout jank. Supports two modes: **build** (apply standards while writing UI) and **review** (read only audit with file level proof).

## Step 1: Identify Product Type and Mode

Before applying any rule, identify what kind of interface you are working on and skip rules that do not fit:
* **Marketing or landing site**: Prioritize clear single CTA, scannable chunking, fast load, and optional FAQs. Never suggest splash screens or heavy app chrome.
* **Web app or dashboard**: Prioritize the 5 UI states (loading, empty, error, pending, overflow), keyboard accessibility, frequency of use, and snappy feedback.
* **Form or checkout flow**: Prioritize Postel's law, inline error prevention, submit/payment button locks, and progressive steps.
* **Mobile web or PWA**: Prioritize `44px x 44px` touch hit areas, thumb reach placement, and touch safe motion.

Choose the mode from the user's request:
* **Build mode** (user asks to create or update a component, form, modal, or page): Load the relevant reference files below and apply **Core Standards** directly in code. Only apply **Situational Patterns** when they fit the product type.
* **Review mode** (user asks to review, critique, or audit existing UI): Never edit files during the review pass. Report evidence backed findings for Core Standards, and only mention Situational Patterns if they clearly fit the product.

## Reference Files

Load only the files needed for the current task:
* Usability laws and ergonomics: [references/ux-laws.md](./references/ux-laws.md)
* 5 UI states, button locks, error prevention, and onboarding: [references/ui-feedback.md](./references/ui-feedback.md)
* Motion performance, timing, and UI animation standards: [references/motion-principles.md](./references/motion-principles.md)

## Review Output Format

Keep the review short, scannable, and readable for both engineers and non technical builders:
* Cite exact file paths and line numbers for every finding. Never guess or assume.
* Lead each item with the plain English user impact first (what a real user sees or hits), then give the concrete fix in one short sentence. Keep each finding to 2 short sentences max.
* Limit the review to the top 5 to 7 highest impact issues so the reader is not overwhelmed.
* Number items continuously across both sections so the user can pick by number.
* Put **UI findings** first (states, loading, labels, overflow, motion).
* Put **UX findings** directly below (hit areas, choice overload, forgiving inputs, feedback speed, duplicate submit locks).
* End with a short **Working well** list (2 to 3 bullets max) and: `No files were edited. Reply "fix all" or list the numbers you want fixed.`

### Template

```markdown
# UI/UX review

Reviewed `<files>` (<product type>). <One short summary sentence.>

## UI findings

1. **<Plain English title>** (`<file:line>`)
   * <One sentence on what the user sees or hits.>
   * Fix: <One short sentence on the change.>

## UX findings

2. **<Plain English title>** (`<file:line>`)
   * <One sentence on how it hurts the user.>
   * Fix: <One short sentence on the change.>

## Working well

* <Short confirmed win with file path.>

No files were edited. Reply "fix all" or list the numbers you want fixed.
```
