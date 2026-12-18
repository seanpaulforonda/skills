# Security, Auth, and Error Handling

## Secrets, Validation, and Queries

* Keep API keys, database credentials, and webhook secrets in server side environment variables only; never hardcode secrets or expose them in client bundles.
* Validate every request body, route param, and query param on the server with an explicit schema (such as `zod`, `valibot`, `pydantic`, or struct validation) before touching business logic.
* Use parameterized queries or an ORM query builder; never concatenate raw user input into SQL strings.
* Escape or sanitize untrusted user HTML before rendering or storing rich text; never inject raw user input into `innerHTML` or `dangerouslySetInnerHTML` (XSS protection).

## Auth, Ownership, and Rate Limiting

* Enforce object level authorization (IDOR/BOLA protection): verify that the authenticated user actually owns or has permission for the target record (`WHERE id = $1 AND user_id = $2`), not just that a session exists.
* Enforce role based access control (RBAC) on admin, staff, and privileged routes on the server rather than relying on hidden UI controls.
* Set `HttpOnly`, `Secure`, and `SameSite` flags with explicit expiration on session cookies, and enforce CSRF protection (CSRF tokens or strict `SameSite` + origin checks) on cookie authenticated state changing requests.
* Hash passwords with a strong, slow algorithm (`argon2id`, `bcrypt`, or `scrypt`) or a managed auth provider; never store plain text or fast hashes (`MD5`, `SHA1`, `SHA256`).
* Apply IP and account based rate limiting on login, signup, password reset, and public write endpoints, returning `429 Too Many Requests` when exceeded.
* Verify the full password reset flow uses single use, time limited tokens and invalidates old sessions after a password change.

## Safe Error Handling

* Catch and log full error context on the server with structured logs, and return clean, generic error messages to clients without leaking stack traces, SQL errors, or internal paths.
