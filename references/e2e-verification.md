# Mandatory End-to-End Verification Protocol

**Core rule: source-code inspection alone is never sufficient to call a site "audited."** Reading the code tells you what *should* happen. Only actually running the thing tells you what *does* happen. Every finding in the final report must be labeled with how it was established (see "Truthful status taxonomy" below), and code-only observations must never be presented as verified results.

## 0. Know what you can actually execute, and say so up front

Before starting, determine what's really available this session and state it plainly to the user in one short block before diving in — don't discover the gap partway through and go quiet about it:

- **Browser automation** (Playwright or equivalent): only usable if this session actually has a tool that can launch a browser and navigate to the user's live site. A code-execution sandbox with web_fetch/bash_tool is NOT the same thing — `web_fetch` retrieves rendered/static HTML and cannot click, fill forms, run JS interaction, capture screenshots, or test across real browser engines. `bash_tool`'s outbound network is typically restricted to package registries, so even installing Playwright doesn't mean it can reach the user's domain — check live and don't assume.
- **Multi-browser/device testing**: requires an actual multi-engine test runner or device lab. If unavailable, say so rather than asserting Chrome/Firefox/Safari/Edge parity.
- **Database verification**: requires actual credentialed access to the DB (connection string, admin panel, or a provided read replica). Without it, "verify database changes after an operation" cannot be done — it's a code-only inference at best.
- **Load/concurrency testing**: requires a tool that can generate concurrent traffic against the live site from permitted infrastructure. Running this from an unrelated sandbox against a site you don't operate can itself look like an attack — only do this with the user's explicit authorization and confirmation they own/control the target, and prefer pointing them to run it from their own infra (k6, Artillery, Locust) if you can't run it yourself.

Whatever the real toolset turns out to be, run everything that genuinely is executable, and for everything that isn't, say so explicitly rather than describing a hypothetical test as if it happened.

## 1. Complete website discovery

- Enumerate frontend routes from the router/codebase (file-based routing, route config, `<Link>`/`<a href>` targets) and cross-check against what's actually reachable live.
- Enumerate backend endpoints from route handlers/controllers, OpenAPI/Swagger specs if present, and any API gateway config.
- Enumerate third-party API integrations (payment processor, email, AI/LLM, analytics, auth providers) from imports/SDK usage and outbound calls.
- Enumerate user roles/permission levels from the auth/authorization code (admin, regular user, guest, tenant-scoped roles).
- Crawl publicly reachable pages (via `web_fetch` or a real browser tool, whichever is available) rather than only trusting the nav menu — check sitemap.xml, and follow links found in fetched pages.
- Attempt to identify unlinked/hidden routes from code (routes defined but not linked from any UI) and authenticated-only routes (note these require real credentials to actually test — see Access Requirements below).
- Produce a **route and feature inventory table** before testing anything: route/endpoint, method, auth requirement, discovered-via (code/crawl/both), tested status (fill in during Step 2+).

## 2. Browser-based verification

Only claim this was done if a real browser-automation tool was actually invoked this session.

- Visit every discovered page with the automation tool.
- Interact with every form and interactive element: submit valid data, submit invalid data, click every button/link.
- Capture a screenshot on every failure (broken render, error state, unexpected redirect).
- Record: JS console errors, failed network requests (4xx/5xx), unhandled promise rejections, CSP violations.
- Repeat across viewports: mobile (~375px), tablet (~768px), desktop (~1280px+).
- Repeat across browser engines where the tool supports it: Chromium, Firefox, WebKit (Safari proxy), and Edge if distinctly testable (Edge is Chromium-based — note when "Edge" testing is actually just a second Chromium pass with no Edge-specific engine coverage, rather than implying true Edge parity).

**Access requirements**: authenticated-route testing needs real test credentials for each role (admin, regular user, etc.). Ask the user for test accounts or a way to create them rather than guessing or skipping silently — log it as "Blocked by missing access" if not provided.

## 3. Functional test execution

For each major feature identified in Step 1, design and (where executable) run:
- **Positive tests** — valid input, expected success path
- **Negative tests** — invalid input, expect a clean rejection (not a crash or silent corruption)
- **Boundary-value tests** — empty strings, max-length fields, zero/negative numbers, exactly-at-limit values
- **Permission tests** — does role A get correctly blocked from role B's actions/data (ties to IDOR checks in security.md)
- **Concurrent-request tests** — two simultaneous requests to the same resource (double-submit, double-charge, race on a counter) — only runnable with real execution access; otherwise flag as a code-review-only race-condition risk
- **Failure and recovery tests** — what happens when a dependency (DB, third-party API) is slow or errors; does the app degrade gracefully or crash/hang

For important operations (signup, checkout, core product action), trace the full path: frontend interaction → network request → backend handler → database write → response back to UI. State explicitly which of these legs were actually observed (e.g. "frontend→backend confirmed via browser network tab; DB write assumed from code, not independently verified — no DB access provided").

## 4. API and database verification

- Call every discovered API endpoint directly (not just through the UI) with a real HTTP client/tool if one is available, checking auth/authz enforcement, request/response schema validity, and behavior on malformed input.
- Verify database state after key operations — **only if given DB access**; otherwise this stays a code-only inference and must be labeled as such, never reported as verified.
- Check tenant isolation: with two test accounts in different tenants/orgs, confirm one cannot read/write the other's data — this needs real multi-account execution, not just reading the authorization code.
- Check idempotency: resend an identical request (e.g. double-click a submit, replay a webhook payload) and confirm no duplicate side effect.
- Migrations/rollback: check migration files exist and are reversible where the framework supports it; actually running a migration up/down against a throwaway/staging DB is strongly preferred over reading the migration file and assuming it works — do this only against a database the user has confirmed is not production.

## 5. Security testing (safe, authorized, non-destructive only)

- Work through OWASP Top 10 categories against both code and, where tool access allows, live behavior (e.g. actually attempting a login with a crafted payload against a staging/test account, never production customer data).
- Authentication/session: test session expiry, logout invalidation, password-reset token reuse — live, with test accounts, where possible.
- Access control/privilege escalation: attempt (with test accounts only) to access another role's/tenant's resource.
- Injection/file-upload: test with safe payloads that prove or disprove the vulnerability without causing damage (e.g. a harmless string that would reveal SQL error output, not a destructive `DROP TABLE`).
- Exposed secrets: check repo, git history, and the actual shipped client bundle (not just source) for leaked keys.
- Dependency vulnerabilities: run the real audit tool (`npm audit`, `pip-audit`) — this one's genuinely executable in most sandboxes against the package manifest alone, no live access needed.
- **Never exploit, modify, or delete production customer data under any circumstance** — if a test could plausibly do so, stop, flag it as "requires authorized staging environment," and don't run it.

## 6. Performance testing

- Core Web Vitals (LCP, CLS, INP) and page weight: measurable via a real browser tool or Lighthouse-equivalent if available; otherwise estimate from asset sizes/code and label as an estimate, not a measurement.
- API latency/error rate: measurable by actually calling endpoints and timing them, if a tool with live network access to the target exists.
- DB query performance: `EXPLAIN`-level analysis needs real DB access; otherwise this is a code-pattern review (N+1s, missing indexes) labeled as such.
- Concurrency/load testing and dependency-outage behavior: usually genuinely out of reach for a code-sandbox session — say so and point to k6/Artillery/chaos-testing run from the user's own infra, rather than simulating a fake result.

## 7. Evidence requirements — every finding needs all of these fields

```
Finding ID: [unique, e.g. SEC-003]
Severity: Critical | High | Medium | Low
Confidence: High | Medium | Low
Status: see taxonomy below
Affected: [URL / API endpoint / file:line]
Steps to reproduce: [concrete, numbered]
Expected behavior: [...]
Actual behavior: [...]
Evidence: [screenshot / log excerpt / request-response pair / "none — code-only observation"]
Business impact: [...]
Recommended fix: [concrete, not generic]
Retest status: Not yet retested | Retested-pass | Retested-fail
```

## Truthful status taxonomy (use these exact labels, no blending)

- **Verified passing** — actually executed (browser/API/DB check) and observed to work correctly
- **Verified failing** — actually executed and observed to fail/behave incorrectly
- **Potential vulnerability** — plausible from code review but not actively exploited/confirmed live (don't claim it was successfully exploited unless it genuinely was, safely)
- **Source-code-only observation** — never executed at all, purely inferred from reading code
- **Not tested** — in scope but not reached (time/priority)
- **Blocked by missing access** — needed credentials/environment/tooling not provided (name exactly what's missing: test account for role X, DB credentials, Playwright/browser tool, live network egress to the target domain, authorization to run load tests)

Never write a report sentence that reads as "passed" or "verified" for anything that was only reviewed as source code. Never claim a security scan, a payment transaction, a load test, or a browser test ran unless the tool call that ran it is actually in this session's history.

## 8. Coverage tracking

Maintain and present a coverage matrix as part of every report:

```
Total discovered routes: N
Routes tested (live/browser): N
Routes code-reviewed only: N
Routes not tested: N
Features tested (functional suite run): N / total
API endpoints tested: N / total
Browser/viewport coverage: [which engines × which viewports actually run]
Security checks completed (live) vs (code-only): N / N
Areas requiring manual verification: [list]
```

Never report 100% coverage unless every applicable discovered item was actually tested — if anything is "Not tested" or "Blocked," the coverage percentage must reflect that honestly, and the matrix must show it.

## 9. Final regression testing (after fixes are made)

- Re-run every test that was previously "Verified failing," and update its status to Retested-pass or Retested-fail.
- Re-run the full critical user journey (signup → core action → payment if applicable) end to end once more.
- Check specifically for regressions in areas adjacent to what was fixed, not just the fixed item itself.
- Produce a final launch-readiness verdict: Ready / Ready with caveats (list them) / Not ready (list blockers), grounded only in what was actually verified — not in what was merely fixed in code and assumed to now work.
