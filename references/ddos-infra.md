# DDoS / Abuse / Rate Limiting

Be upfront with the user: this is partly a code question and partly an infrastructure question you can't fully verify from a sandboxed container. Say which parts you checked and which need the user to confirm.

## In code (verifiable)
- Rate limiting middleware present on: login, signup, password reset, any public API endpoint, any endpoint that sends an email/SMS, any endpoint that calls a paid third-party API (AI completion, SMS, email)
- Per-IP **and** per-account limiting where relevant (per-account alone doesn't stop a pre-signup flood on signup/login)
- Any endpoint that does something expensive triggerable by a single unauthenticated or low-cost request: large file generation, AI completion calls, bulk email sends, recursive/heavy DB queries, image/video processing — these are the realistic "DDoS" vector for most small SaaS apps (cost-bomb via abuse), more so than raw volumetric attack
- Queue/backpressure for expensive async jobs instead of spawning unbounded concurrent work per request
- Upload size limits (an attacker uploading huge files repeatedly to exhaust storage/bandwidth)
- Pagination/limit caps on list endpoints (an attacker requesting `?limit=999999999`)

## At the edge (ask the user / check what's externally visible)
- Is the site behind a CDN/WAF (Cloudflare, AWS CloudFront+Shield, Fastly)? Check live response headers via `web_fetch` for hints (`cf-ray`, `server: cloudflare`, `x-amz-cf-id`) — absence doesn't prove absence (some proxies strip these), so ask the user to confirm if headers are inconclusive
- If absent, recommend putting a free-tier CDN/WAF in front before launch — this is usually the single highest-leverage DDoS mitigation available and the main thing actually worth recommending
- Is there a basic uptime/alerting setup so a traffic spike or outage is noticed quickly? (cross-ref deployment-ops.md)

## What you cannot do from here
- Cannot run actual load tests or simulated DDoS traffic against the user's live site (outbound network is restricted to package registries, and doing so against a site you don't operate could itself be abuse)
- Recommend: run `k6` or `Artillery` load tests from the user's own infra/CI against a staging environment, and use a real WAF/CDN rather than relying on app-level rate limiting alone for volumetric attacks
