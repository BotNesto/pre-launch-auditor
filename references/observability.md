# Observability & Incident Readiness

Beyond basic error tracking (covered in deployment-ops.md). This area answers: when something breaks on launch day, can the team see it, understand it, and fix it in minutes rather than hours?

## Structured observability stack

- Structured logging (JSON or key-value) with consistent fields across services
- Correlation / request / trace IDs generated at the edge and threaded through every hop (frontend → API → workers → third parties)
- Metrics that matter for the core product loop (signups/min, successful checkouts, AI calls, error rate, latency p95/p99)
- Distributed tracing if the system has more than one service (OpenTelemetry or equivalent)
- Log and metric retention that matches (or exceeds) the claims in the privacy policy

## Alerting that actually works

- Alerts on symptoms that matter to users (error rate spike, latency spike, zero successful signups, payment webhook failures) rather than only on infrastructure CPU
- Alert routing to a real on-call channel (PagerDuty, Opsgenie, Slack with escalation)
- Runbooks or playbooks linked from the alert (or at least a clear “first 5 things to check”)
- Alert fatigue prevention: no noisy low-value alerts that train the team to ignore them
- Test that an alert actually fires and reaches a human before launch

## Dashboards & visibility

- A single “launch day” dashboard showing the critical path metrics and error rates
- Ability to answer “is the product working right now?” in under 30 seconds without SSH or log diving
- Per-tenant or per-user drill-down if the product is multi-tenant

## Incident process readiness

- Documented (even if informal) severity levels and escalation path
- Status page or communication plan for customers during an outage
- Post-incident review habit (blameless preferred)
- On-call schedule or at least a clear “who owns production tonight” answer

## Common launch failures this catches

- Errors only go to stdout that nobody is watching
- No correlation IDs → impossible to trace a user report across services
- Alerts exist but are pointed at a dead Slack channel or an email no one checks
- Metrics exist but the only dashboard is the default cloud provider one that doesn’t show business health

## How to check

Look for logging/metrics/tracing SDK usage, alert configuration files, dashboard definitions (if in code or IaC), and ask the user directly about on-call and status-page arrangements. Cross-reference deployment-ops.md and legal-privacy.md for retention claims.
