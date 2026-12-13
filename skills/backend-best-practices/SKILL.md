---
name: backend-best-practices
description: >-
  Applies backend security, database design, storage, and payment reliability
  standards when building or reviewing APIs, server routes, migrations, or
  webhooks. Use when writing or auditing backend code, auth flows, database
  schemas, private storage, or checkout/payment handlers. Skip for static sites,
  pure CSS/UI work, or SEO audits.
---

# Backend Best Practices

Build secure, reliable APIs, database schemas, and payment flows that hold up under real traffic and failure modes. Supports two modes: **build** (apply standards directly while writing backend code) and **review** (read only audit with file level proof).

## Step 1: Detect Backend Scope and Mode

Inspect the repo first (`package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `supabase/`, `prisma/`, API routes, webhook handlers) and skip checks that do not apply:
* Skip payment and webhook rules when no payment provider or billing code exists.
* Skip storage bucket rules when no file upload or object storage code exists.
* Skip auth/password rules on purely internal or machine to machine services.

Choose the mode from the user's request:
* **Build mode** (user asks to create or update an endpoint, migration, auth flow, upload handler, or checkout route): Load only the relevant reference files below and apply the rules directly in code.
* **Review mode** (user asks to audit or review backend code): Never edit files during the review pass. Cite exact files and line numbers, keep findings short and plain, and wait for user approval before fixing.

## Reference Files

Load only the files needed for the current task:
* Database, RLS, pooling, storage, and safe deletion: [references/database-and-storage.md](./references/database-and-storage.md)
* Auth, ownership checks, validation, rate limiting, and errors: [references/security-and-auth.md](./references/security-and-auth.md)
* Payments, idempotency, webhooks, and timeouts: [references/payments-and-reliability.md](./references/payments-and-reliability.md)

## Review Output Format

Keep the review short, scannable, and readable for both engineers and non technical builders:
* Cite exact file paths and line numbers for every finding. Never guess or assume.
* Lead each item with plain English impact first, then give the concrete fix in one short sentence.
* Limit the review to the top 5 to 7 highest impact issues.
* Number items continuously across sections so the user can pick by number.
* End with a short **Working well** list (2 to 3 bullets max) and: `No files were edited. Reply "fix all" or list the numbers you want fixed.`

### Template

```markdown
# Backend best practices review

Reviewed `<files>` (stack: `<detected stack>`). <One short summary sentence.>

## Security and auth

1. **<Plain English title>** (`<file:line>`)
   * <One sentence on what can break or be exploited.>
   * Fix: <One short sentence on the change.>

## Database and storage

2. **<Plain English title>** (`<file:line>`)
   * <One sentence on data integrity, performance, or privacy impact.>
   * Fix: <One short sentence on the change.>

## Payments and reliability

3. **<Plain English title>** (`<file:line>`)
   * <One sentence on duplicate charge or dropped signal risk.>
   * Fix: <One short sentence on the change.>

## Working well

* <Short confirmed win with file path.>

No files were edited. Reply "fix all" or list the numbers you want fixed.
```
