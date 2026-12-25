# Severity Calibration, Confidence, and Product-Type Weighting

Read this alongside e2e-verification.md. That file governs *how* you verify; this one governs *how accurately you judge what you find* — so the report reflects real risk instead of a generic checklist dump.

## Severity = likelihood × impact, not "which category it's in"

Don't assign severity by which checklist section a finding came from. A Medium-category checklist item (say, a missing SEO meta tag) is still Low severity even though "SEO" sounds official; a Low-category-sounding item (a debug flag left on) can be Critical if it happens to leak customer data. For every finding, reason explicitly through:
- **Likelihood**: how easily could this actually be triggered? A vulnerability requiring an authenticated insider with specific timing is lower likelihood than one any anonymous visitor can hit by changing a URL parameter.
- **Impact**: what's the actual blast radius? One user's data vs. every tenant's data vs. no data but a broken checkout vs. cosmetic-only.
- **Reversibility**: can the damage be undone easily (a bad CSS class) or not (a sent email, a wrong charge, a data leak that's already out)?

Multiply, don't add: a high-likelihood, low-impact issue (an easily-triggered 404 on a rarely-used settings sub-page) stays Low/Medium; a low-likelihood, catastrophic-impact issue (a hard-to-reach admin bypass) still deserves Critical or High even if it takes a specific sequence to trigger.

## Confidence is separate from severity

A finding can be severe but uncertain, or minor but certain. Always report both:
- **High confidence** — directly observed (executed test, read the exact vulnerable code path, confirmed via live check)
- **Medium confidence** — strong pattern match but not independently executed (e.g. code clearly does raw string concatenation into a SQL query, but you didn't actually run an injection payload against it)
- **Low confidence** — plausible based on a general pattern, but could be mitigated elsewhere you haven't seen (e.g. a framework-level protection you didn't confirm is actually active)

Never let a Low confidence finding get reported with the same assertiveness as a High confidence one — hedge the language to match ("may allow," not "allows," when confidence is Low/Medium).

## Avoid false positives — check for existing mitigations before flagging

Before flagging something as a vulnerability, actively look for whether it's already mitigated elsewhere, and say so if it is:
- A query that looks like string concatenation might actually be using a query builder that auto-parameterizes — check what the function actually does, not just how it reads
- A missing CSRF token might be unnecessary if the endpoint already requires a custom header that cross-site requests can't set (a valid alternative mitigation, not an automatic finding)
- Framework-level protections (e.g. auto-escaping template engines, ORMs with built-in parameterization) often cover a whole category by default — don't flag every individual usage of that category as if it were unprotected; check whether the default was overridden instead
- A policy "mismatch" might not be one if the code behavior simply hasn't been reached yet by the audit's traced paths — say "not confirmed to match" rather than "mismatch" when you haven't actually traced the full path

## Don't pad for volume

A thin, accurate report beats a long report with manufactured filler. If an area is genuinely solid, say so in one line and move on — don't invent Low-severity findings to make the report look thorough. The user should be able to trust that every line in the report represents a real, reasoned judgment, not a checklist item restated as a finding regardless of whether it actually applies.

## Product-type weighting — spend depth where it matters for *this* product

Before starting, identify the product archetype and weight the eleven-plus areas accordingly instead of treating all areas as equally deep by default:

| Product type | Go deepest on | Can go lighter on (but still cover) |
|---|---|---|
| Messaging/chatbot automation SaaS (e.g. ManyChat-style) | ai-platform-compliance.md, billing.md (per-conversation/per-message pricing accuracy), legal-privacy.md (opt-in/abuse policy), db-audit.md (tenant isolation) | seo.md (often B2B tool, less SEO-critical than a content site) |
| E-commerce / marketplace | billing.md, security.md (payment/IDOR), performance.md (checkout under load), seo.md (product pages) | accessibility.md still matters, don't skip — compat.md as deep as device mix warrants |
| Content/publishing site | seo.md, performance.md (Core Web Vitals), accessibility.md | billing.md (often not applicable), db-audit.md (lighter if read-heavy/simple schema) |
| B2B internal tool / admin dashboard | security.md (access control/privilege escalation), db-audit.md, deployment-ops.md | seo.md (not public-facing — note as N/A), ai-platform-compliance.md if no AI/messaging |
| Fintech / anything handling money beyond simple SaaS billing | security.md, billing.md, legal-privacy.md (regulatory disclosures — flag for specialist/compliance counsel explicitly), db-audit.md (audit-log table is mandatory, not optional) | — nothing to deprioritize; flag to the user that a specialized fintech compliance review beyond this skill's scope may be warranted |

State which archetype you're treating the product as, briefly, at the start of the report — this is a judgment call the user can correct if wrong, and it explains why the report's depth isn't uniform across all areas.

## Cross-referencing — the most valuable findings usually sit between two areas

The highest-signal findings often aren't a single-area checklist hit but a connection between two areas, e.g.: a missing rate limit (ddos-infra.md) on an AI endpoint (ai-platform-compliance.md) that's also an uncapped cost path (billing.md); or a missing tenant-ID column (db-audit.md) that's also the root cause of a cross-tenant data leak (security.md) that's also a privacy-policy violation (legal-privacy.md). When you notice a finding touches multiple areas, say so explicitly and cite all of them together rather than listing it three separate times under three separate headers.
