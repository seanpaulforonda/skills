# Database, Storage, and Scale

## Access Control and Schema Design

* Enable Row Level Security (RLS) on user facing Postgres/Supabase tables with explicit least privilege policies rather than open access.
* Normalize core relational tables so repeated entities are not duplicated across columns; denormalize only intentionally for measured read hot paths.
* Store all timestamps in UTC (`timestamptz` / ISO 8601) and convert to local time only in the UI.

## Data Integrity and Safe Deletion

* Wrap multi step writes (for example, creating an order and deducting inventory or credits) inside a database transaction so partial failures roll back cleanly.
* Handle account deletion without breaking relational history: soft delete (`deleted_at`) or anonymize personal fields while keeping invoices, audit logs, and foreign key integrity intact.

## Traffic Spikes and Storage

* Use connection pooling (such as PgBouncer, Supabase pooler, or ORM pool config) and cache expensive read heavy queries so traffic spikes do not exhaust database connections.
* Always enforce `LIMIT` / cursor or offset pagination on list queries so growing tables never load unbounded rows into memory.
* Add indexes on foreign keys and frequently filtered or sorted columns (`WHERE`, `JOIN`, `ORDER BY`) so list and lookup queries do not degrade into full table scans as data grows.
* Store private user uploads in private storage buckets and serve them through short lived signed URLs or authenticated proxy routes rather than public URLs.
