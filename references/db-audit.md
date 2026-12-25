# Database Schema Audit & Optimization

Covers two things: (1) is the schema missing anything it needs, and (2) is it bloated/inefficient in ways worth fixing before scale makes it painful.

## Step 1: Inventory the schema
Read migration files / ORM model definitions / schema dump (`schema.sql`, Prisma `schema.prisma`, Django models, SQLAlchemy models, etc.) to build a table list with columns, types, and constraints. If live DB access is available (see e2e-verification.md access requirements), confirm the actual deployed schema matches the migrations in the repo — drift between them is itself a finding.

## Step 2: Missing columns/tables to specifically check for

**Commonly-missing columns:**
- `created_at` / `updated_at` timestamps on every table that represents a real entity (missing these makes debugging and support painful later)
- `deleted_at` / soft-delete flag if the product ever needs to "undelete" or audit removed records, vs. hard-delete-only with no recovery
- A `version`/`updated_at`-based optimistic-locking column on rows that can be concurrently edited (prevents silent last-write-wins data loss)
- Foreign key columns actually declared as foreign keys (not just an `int` column that happens to hold another table's ID with no DB-level constraint — this allows orphaned references)
- Tenant/org ID column on every table in a multi-tenant app (missing this on even one table is how cross-tenant data leaks happen — cross-reference security.md's tenant isolation check)

**Commonly-missing tables:**
- An audit log / activity log table for sensitive actions (admin actions, permission changes, payment events) — needed for both debugging and compliance
- A sessions/refresh-token table with revocation support (if the app can't invalidate a specific session server-side, "log out all devices" and "revoke on password change" aren't actually possible)
- An idempotency-key table for payment/webhook operations if idempotency is handled at the app level rather than via the payment provider's native support
- A rate-limit/abuse-tracking table if rate limiting is meant to be persistent across restarts rather than in-memory (ties to ddos-infra.md)

## Step 3: Integrity & constraint checks
- `NOT NULL` set on columns that the application logic assumes are always present (a column the code never expects to be null, but the schema allows it, is a landmine)
- `UNIQUE` constraints on anything the business logic assumes is unique (email, username, slug) — enforced at the DB level, not only checked in application code (a race condition between the check and the insert can create duplicates without a DB-level constraint)
- Foreign key `ON DELETE` behavior deliberately chosen (CASCADE vs. RESTRICT vs. SET NULL) rather than left at a default that silently deletes or orphans related data
- Check constraints or enum types for status/state columns instead of a free-text string that can drift into inconsistent values over time

## Step 4: Missing or wrong indexes
- Index every foreign key column (a very common miss — FK columns are not automatically indexed in most databases)
- Index columns used in frequent `WHERE`/`ORDER BY`/`JOIN` clauses (cross-reference performance.md's N+1/slow-query findings — a missing index is often the root cause)
- Composite indexes matching actual query patterns (a query filtering on two columns together usually needs a composite index, not two separate single-column indexes)
- Watch for *over-indexing* too: an index on every column slows down writes for no read benefit if that column is never queried — flag indexes that don't correspond to any actual query pattern in the code

## Step 5: Data-type right-sizing (the "how do I reduce/compress the database" part)
- Oversized integer types: `BIGINT` used where the value will never exceed what `INT`/`SMALLINT` can hold (e.g. a status enum stored as `BIGINT`) — wastes space at scale, especially across millions of rows and their indexes
- `VARCHAR`/`TEXT` used for fixed-format data that could be a smaller fixed type (an enum/status string stored as free text instead of a small enum/int lookup)
- Repeated string data not normalized into a lookup table (e.g. a `category` string repeated on every row instead of a `category_id` foreign key to a small categories table) — this is both a size and integrity win
- Storing large blobs (images, files, long logs) directly in DB rows instead of object storage (S3-equivalent) with just a reference URL/key in the DB — the single biggest "my database is huge" fix for most apps
- JSON/JSONB columns storing data that's actually queried relationally — fine for truly flexible data, wasteful and slow to query if it's really structured data that belongs in real columns

## Step 6: Compression & storage tricks
- Enable table/column-level compression where the DB engine supports it (Postgres TOAST is automatic for large values; MySQL/InnoDB page compression; columnar compression if using a column-store) — a one-time infra change that doesn't need app changes
- Archive old/cold data instead of deleting or leaving it inflating the hot table: move old rows (old logs, old sessions, completed orders past some retention window) to an archive table or cold-storage export, keeping the main table lean and fast for current queries
- Partition very large tables by date/tenant where the DB supports it, so queries and maintenance operations only touch relevant partitions
- Regular maintenance: `VACUUM`/`ANALYZE` (Postgres) or equivalent statistics/space-reclaim jobs actually scheduled, not left to accumulate bloat from deletes/updates
- Deduplicate before optimizing storage further — check for genuinely duplicate rows that validation gaps allowed in, since no compression trick beats not storing the same data twice

## Step 7: Real-time/replication considerations (if the product needs live updates)
- If using DB triggers/logical replication/CDC (change data capture) for real-time features (live dashboards, websocket updates), confirm it's actually wired up and not just assumed — check for a listener/subscriber actually consuming the change stream
- Confirm the real-time path doesn't bypass validation that the normal write path enforces (a direct DB trigger firing before an application-level check can create inconsistent states)

## How to check
Start from migration/model files (always available in the codebase) for Steps 2–5. Steps 6–7 and schema-drift detection in Step 1 need actual DB access (`EXPLAIN`, live row counts, live index list) — if that's unavailable this session, label those findings "Source-code-only observation" or "Blocked by missing access" per the e2e-verification.md taxonomy, and give the recommendation as something the user can run directly (e.g. a specific `EXPLAIN ANALYZE` query or `pg_stat_user_tables` check) rather than asserting a result you didn't actually see.
