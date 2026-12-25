# Core Features & Backend Correctness

Trace the product's **core loop** first (the thing the user is paying/signing up for), then the surrounding flows. A bug in the core loop is Critical; a bug in a rarely-used settings page is Medium at most.

## Step 0: What does this product actually claim to do?

Before testing anything, extract the feature list from the marketing/landing page, README, and pricing page (what's promised at each plan tier). Build an explicit list of claimed features, then verify each one is actually implemented and working, not just mentioned in marketing copy. A feature promised on the pricing page with no corresponding code path is a Critical finding — it's a false-advertising / refund-trigger risk as much as a product bug (cross-reference legal-privacy.md and billing.md). Flag:
- Features listed on the pricing page for a specific plan that aren't actually gated/enabled correctly for that plan (user on a lower plan gets it for free, or user on a higher plan can't access what they paid for)
- Features described in marketing copy using present tense ("Botnesto automatically...") that are actually unimplemented, partial, or manual-only behind the scenes

## Step 1: Basic functions smoke test (do this before anything deeper)

These are the functions that, if broken, make everything else moot. Verify each explicitly and call out its status individually, don't bundle them into one generic "auth works" line:
- **Signup** — works for a new user, enforces required fields server-side, sends a verification email if one is promised, rejects an already-used email with a clear (not leaky) error
- **Login/session** — correct credentials succeed, incorrect credentials fail with a generic message (doesn't reveal whether the email exists), session persists across a page reload, session actually expires when it's supposed to
- **Logout** — actually invalidates the session/token server-side, not just clears a client-side cookie (test: try reusing the old token/cookie after logout)
- **CSRF protection** — every state-changing (POST/PUT/PATCH/DELETE) endpoint either requires a CSRF token validated server-side, or is protected by an equivalent same-site/API-design mechanism (e.g. requiring a custom header that a cross-site form can't set); a state-changing GET request is itself a red flag
- **Core CRUD on the primary entity** — create, read, update, delete the thing the product is actually about (a "message," a "bot," a "flow" for a chatbot SaaS) all work and persist correctly

## Core user flows to trace end-to-end
- Signup → email verification → first login
- Login → session persistence → logout (does logout actually invalidate the session server-side?)
- Password reset (is the reset token single-use, time-limited, and invalidated after use?)
- OAuth/SSO flows if present (state parameter checked? token exchanged server-side, not trusted from client?)
- The actual core product action (for a chatbot SaaS: does a message sent actually reach the bot, get a response, and log correctly end to end?)
- Account/data deletion — does it actually delete what it claims to, or just soft-hide?

## Logic bugs to specifically look for
- Off-by-one errors in pagination, limits, date ranges
- Race conditions on shared mutable state (two requests incrementing a counter, double-submit on a form that isn't idempotent, double-charging a webhook that fires twice)
- Missing null/undefined checks on optional fields that are actually used downstream
- Async rejections that aren't caught (unhandled promise rejection crashing a worker, or silently swallowing an error so the user thinks something succeeded when it didn't)
- Timezone/date handling bugs (storing local time without a zone, comparing dates across zones)
- Broken or missing input validation that's only enforced client-side (always re-check server-side)

## Error handling
- Do 500 errors leak stack traces, SQL error text, file paths, or internal hostnames to the client?
- Are errors logged somewhere the team will actually see them, or do they vanish into stdout no one reads? (ties into deployment-ops.md monitoring section)
- Does the UI show a sensible message on failure, or does it hang/spin forever?

## API/endpoint correctness
- Does every documented/UI-triggered endpoint exist and do what it claims?
- Consistent response shapes and status codes (don't return 200 with an error body)
- Idempotency on anything that charges money, sends an email, or creates a resource from a retry-able client action

## How to check
Pick the 3–5 highest-stakes flows (signup, core action, payment, data deletion) and literally read the code path start to finish — request handler → validation → business logic → DB/external call → response. Don't just grep for TODOs; trace real paths. If a live URL is available, actually exercise the flow (e.g. submit the signup form) and compare observed behavior to what the code claims, unless doing so would create test data or cost money the user hasn't authorized — ask first if unsure.
