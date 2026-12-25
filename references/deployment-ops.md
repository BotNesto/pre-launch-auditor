# Deployment, Ops & Monitoring Readiness

The area that determines whether launch-day problems get noticed in 2 minutes or 2 days.

## Environment & config
- All required env vars documented (`.env.example` up to date) and validated at startup (app fails fast with a clear error if a required var is missing, rather than failing weirdly mid-request)
- No dev/debug config accidentally active in production (verbose logging of request bodies, debug mode flags, test API keys instead of live ones)
- Separate environments for dev/staging/prod with separate credentials — production secrets not reused in staging

## Error tracking & logging
- An error-tracking tool (Sentry or equivalent) wired up, not just `console.log`/stdout that nobody watches
- Logs don't contain secrets/PII in plaintext (ties into security.md) — specifically check that request bodies/headers aren't logged wholesale (a generic request-logging middleware that dumps the full body is a very common accidental PII leak into logs)
- Meaningful log levels so a launch-day incident can actually be diagnosed from logs, and logs are structured (JSON/key-value) rather than free-text where the volume justifies it, so they're actually searchable during an incident
- Correlation/request IDs generated per request and threaded through logs across services, so a single user-reported failure can be traced across the whole call chain (frontend → API → worker → third-party call) instead of guessing which log lines belong together
- Log retention policy exists and matches what the Privacy Policy claims about data retention (a log line containing a user's email/IP kept forever contradicts a stated retention period — cross-reference legal-privacy.md)

## Monitoring & alerting
- Uptime monitoring on the live site/API (something that pages the team if it goes down) — ties into ddos-infra.md
- Basic metrics on the core flow (signups, errors per minute, API latency) so a regression is visible, not discovered from user complaints

## Backups & recovery
- Database backups actually running (not just "backups are enabled" in theory — confirm there's a recent one and the user knows the restore process)
- A rollback plan for a bad deploy (can the previous version be redeployed quickly, or is the only path forward?)

## CI/CD & release safety
- Tests (if any exist) actually run in CI before deploy, not just available to run manually
- No secrets committed to CI config files
- A migration plan for schema changes that doesn't lock up production or lose data (for anything beyond a toy app)

## Domain & certs
- HTTPS certificate valid and auto-renewing (Let's Encrypt or platform-managed), not something that will silently expire
- DNS correctly pointed, including `www`/apex redirect behavior matching what's intended

## Incident response & support readiness
- Is there a documented (even informal) escalation path for a launch-day incident — who gets paged, how, and who has production access to actually fix it?
- Is there a status page or at least a plan for communicating an outage to customers, matching any uptime/SLA promises made on the pricing or marketing pages (cross-reference legal-privacy.md and billing.md for SLA-adjacent claims)?
- A support contact channel that's actually monitored, not a dead inbox or unmonitored form

## How to check
Look for `.env.example`, CI config files (`.github/workflows`, etc.), and any Sentry/logging SDK imports in the codebase. Ask the user directly about anything that's purely operational and not visible in code (actual backup cadence, uptime monitor existence, who's on call) rather than guessing — these are exactly the things worth a direct question since you can't infer them from source alone.
