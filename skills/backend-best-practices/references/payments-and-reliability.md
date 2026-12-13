# Payments, Webhooks, and External Reliability

Apply these rules whenever the codebase processes payments, billing webhooks, or critical third party API calls.

## Duplicate Payment Prevention

* Send a deterministic idempotency key per checkout or charge attempt to the payment provider so network retries or double clicks never create duplicate charges.
* Enforce a unique constraint on provider transaction or invoice IDs in the database so replayed webhooks cannot double credit an account.

## Signal Drops and Webhook Reconciliation

* Treat verified server side webhooks (not client redirect callbacks) as the source of truth for payment completion so dropped mobile signals or closed browser tabs never lose paid orders.
* Persist an initial `pending` order or payment record before redirecting to checkout, and reconcile its final status via webhook or provider status lookup on return.
* Always verify webhook signatures against the raw request body using the provider's official helper before trusting any payload.

## Outbound HTTP Resilience

* Set explicit timeouts on outbound HTTP calls (`AbortSignal.timeout` or client timeout options) so a slow third party API cannot hang server workers.
* Use bounded retries with backoff only on safe/idempotent requests, never blindly retrying non idempotent writes.
