---
name: pre-launch-auditor
description: >-
  Use this for a complete pre-launch (or post-launch health-check) review of a website, web app, or SaaS product — covering EVERY area that matters before shipping, not just security. Trigger on "audit my site", "check everything before I launch", "is my site ready to launch", "launch checklist", "check my backend/features/security/DDoS/legal/performance/SEO/email", "/fix all", "fix everything", "apply all fixes", or any request to review or fix a product end-to-end. Covers core features, security, DDoS, legal/privacy, billing, performance, SEO, accessibility, mobile/compat, deployment/ops, database, AI/compliance, email/notifications, observability, i18n, supply-chain, UGC moderation, feature flags, onboarding, and analytics. Works from codebase, live URL, or both. Always produces one unified prioritized report with a launch-readiness scorecard. Supports a full fix mode that turns findings into concrete actionable plans and patches.
---

# Pre-Launch Auditor

A complete go/no-launch review and fix system. Twenty areas, one unified report with a readiness scorecard, plus a powerful **/fix all** mode that turns every finding into concrete, prioritized actions.

This is the "check everything + fix everything" skill — don't narrow it to security alone unless the user explicitly asks only for security.

## Philosophy

A launch audit is not a security scan. A site can be perfectly secure and still fail at launch because signup emails never send, the pricing page promises something billing can't deliver, the privacy policy claims something the code doesn't do, or new users land on a blank dashboard with no guidance. Cover **all** applicable areas at least briefly; go deep where the product makes an area high-stakes.

## /fix all mode (and related triggers)

When the user says any of:
- `/fix all`
- `fix everything`
- `apply all fixes`
- `fix all the issues`
- `generate fixes for everything`
- `make it launch-ready`

…do the following:

1. Run (or reuse) the full audit across all applicable areas.
2. Produce the normal prioritized report + scorecard.
3. Immediately continue into **Fix Mode**:
   - Group every Critical and High finding into a clear, ordered fix plan.
   - For each finding provide:
     - Exact location (file + line or page/URL)
     - Concrete code change, config change, or operational step
     - Why this order (dependencies between fixes)
     - How to verify the fix (retest steps)
   - Generate ready-to-apply patches, code snippets, or checklists wherever possible.
   - Output a master “Day-0 Fix List” that the user can work through sequentially.
   - After presenting the plan, offer to implement specific fixes one-by-one or generate a full patch set / PR description.
4. If the user has already given you the codebase, prefer writing the actual fixed files or unified diffs.
5. Always end Fix Mode with a short “After you apply these, re-run the regression pass” reminder.

Treat `/fix all` as the strongest possible request: audit thoroughly, then do everything possible to make the product launch-ready in this conversation.

## Mandatory: source code alone is never "fully audited"

**Read `references/e2e-verification.md` before starting any audit under this skill and follow it throughout — this governs every area.** A finding backed only by reading the code is a *hypothesis*, not a verified result. Before claiming anything "passes," "works," or "is secure," either actually execute it or explicitly label it as a source-code-only observation.

The areas below are *what* to check; `e2e-verification.md` governs *how rigorously* and *how honestly* you check and report it, including:
- Confirming at the start of the session what execution tools are genuinely available
- Full route/feature discovery inventory
- Positive/negative/boundary/permission/concurrency/failure-recovery testing
- Strict evidence schema and status taxonomy
- Coverage matrix
- Final regression pass after fixes

## Inputs needed

Get at least one of:
1. **The codebase** — zip upload, GitHub repo link, or files in the workspace
2. **The live URL**

Do both when available. Don't block the whole audit on getting both; do what's possible and say plainly what you couldn't check.

Ask the user one clarifying question up front only if genuinely necessary (product type + whether they have code and/or URL).

## The twenty areas

Work through them in roughly this order. Read the reference file when you reach that step.

| # | Area | Reference file | What it catches |
|---|------|----------------|------------------|
| 1 | Core features & backend correctness | `references/backend-features.md` | Feature claims vs reality, broken auth/session, logic bugs, race conditions |
| 2 | Security | `references/security.md` | Auth bypass, injection, XSS/CSRF, SSRF, mass assignment, secrets, IDOR, GraphQL issues, CSP quality |
| 3 | DDoS / abuse / rate limiting | `references/ddos-infra.md` | Unthrottled expensive endpoints, missing CDN/WAF, cost bombs |
| 4 | Legal & policy pages vs code | `references/legal-privacy.md` | Missing or mismatched policies, cookie consent enforcement, retention jobs, sub-processors |
| 5 | Payments & billing | `references/billing.md` | Wrong charges, webhooks, tax, proration, dunning, invoices |
| 6 | Performance & scalability | `references/performance.md` | N+1, indexes, Core Web Vitals, images/CDN, connection pools |
| 7 | SEO & discoverability | `references/seo.md` | Metadata, sitemap, robots, social previews, canonicals |
| 8 | Accessibility | `references/accessibility.md` | Keyboard, alt text, contrast, labels, screen readers |
| 9 | Mobile / cross-browser | `references/compat.md` | Layout breaks, touch targets, viewport, browser bugs |
| 10 | Deployment, ops & monitoring | `references/deployment-ops.md` | Error tracking, backups, rollback, env validation, uptime |
| 11 | Database schema & optimization | `references/db-audit.md` | Missing indexes/constraints, bad types, no archiving |
| 12 | AI / chatbot & messaging compliance | `references/ai-platform-compliance.md` | Prompt injection, cost caps, platform policy violations, opt-out |
| 13 | Email & notification reliability | `references/email-notifications.md` | Broken transactional email, SPF/DKIM/DMARC, queues, spam, wrong links |
| 14 | Observability & incident readiness | `references/observability.md` | Tracing, alerting that works, dashboards, on-call, runbooks |
| 15 | Internationalization / localization | `references/i18n.md` | Hard-coded strings, locale formatting, RTL, hreflang |
| 16 | Supply-chain & dependency risk | `references/supply-chain.md` | CVEs, lockfiles, compromised packages, license issues |
| 17 | UGC / content moderation safety | `references/ugc-moderation.md` | Spam, illegal content, report flows, file scanning |
| 18 | Feature flags & progressive rollout | `references/feature-flags.md` | Kill switches, sticky rollouts, flag debt, audit logs |
| 19 | Onboarding & first-run experience | `references/onboarding.md` | Empty states, time-to-value, activation, guidance |
| 20 | Analytics & tracking correctness | `references/analytics.md` | Missing events, consent gating, PII in events, env pollution |

Cross-cutting files (read these first):
- `references/severity-calibration.md` — severity = likelihood × impact, confidence, product-type weighting
- `references/e2e-verification.md` — how to verify rigorously and report honestly

## Step -1: Product archetype + severity lens

Read `references/severity-calibration.md` and state in one line which product archetype this is and which areas therefore get the most depth.

## Step 0: What is actually executable this session

State plainly what tools you have (browser automation, network egress, DB access, test accounts). This sets the “Blocked by missing access” baseline.

## Step 1: Map the surface

Inventory routes, APIs, webhooks, data stores, third-party services, auth flows, and deployment config.

## Step 2: Work through the areas

For each applicable area, read its reference, apply the checklist, and record findings with the full evidence schema. Skip non-applicable areas with one line (“No payments → billing N/A”).

## Step 3: Unified report + scorecard

Always produce:

1. **Launch Readiness Scorecard**
   - Overall 0–100 score + one-line verdict (Ready / Ready with conditions / Not ready)
   - Per-area traffic light (🟢 🟡 🔴 ⚪) weighted by product type
   - Findings split into:
     - **Day-0 blockers** (must fix before any public traffic)
     - **Week-1**
     - **Day-30 / polish**

2. **Critical / High / Medium / Low** sections with full evidence for every finding

3. **Couldn't verify** section (tools the user must run themselves)

4. Coverage matrix

5. One-line final verdict grounded only in what was actually verified

## Step 4: Fix Mode (triggered by /fix all or equivalent)

After the report (or immediately if the user only asked to fix):

- Produce an ordered master fix list focused on Day-0 then Week-1
- For each item: location, concrete change, verification steps, dependencies
- Prefer generating actual code patches, file edits, or copy-pasteable snippets
- Offer to apply fixes one-by-one or generate a full set
- Remind the user to re-run the regression pass after changes

## Extra pre-launch extras always considered

- Cost-of-failure note on every Critical finding (“if this breaks on day 1…” )
- Light competitor baseline (public SEO, pricing claims, policy completeness) when useful for context
- Regression pack: after fixes, generate a short “re-test these N things” checklist
- Helper commands the user can run themselves (Lighthouse, securityheaders.com, SSL Labs, k6, npm audit, etc.)

Keep the report proportional. Never pad with low-value findings. Never claim coverage you did not execute.
