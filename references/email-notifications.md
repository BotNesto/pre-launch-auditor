# Email & Notification Reliability

Transactional email and in-app notifications are among the highest-impact launch failures. A broken signup confirmation, password-reset, or payment-receipt email kills conversion and support load instantly. Treat this as a first-class area, not an afterthought of backend-features.

## Core transactional flows (must work)

Verify each of these end-to-end when the product has them:

- Signup / email verification
- Password reset / magic link
- Invite / team member invitation
- Payment receipt / invoice
- Subscription renewal / failed-payment notice
- Security alerts (new login, password changed)
- Account deletion confirmation

For each flow: does the email actually send, does the link work, does it expire correctly, and does the UI clearly tell the user “check your email”?

## Deliverability foundations

- SPF, DKIM, and DMARC records present and correctly configured for the sending domain
- From-address domain matches the brand domain (or a clearly dedicated subdomain)
- No obvious spam triggers in subject/body (excessive caps, misleading urgency, missing unsubscribe)
- Bounce and complaint handling exists (hard bounces should mark the address invalid or suppress future sends)
- Unsubscribe / preference-center link present and functional on marketing emails; one-click List-Unsubscribe header preferred

## Queueing, retries, and failure modes

- Emails are not sent synchronously in the request path for high-traffic flows (use a queue/worker)
- Retry policy for transient failures (with backoff and a dead-letter or alert on permanent failure)
- Idempotency: the same event does not produce duplicate emails on retry
- Clear logging of send success/failure with correlation to the user/action that triggered it
- Rate limiting or circuit breaking so a surge of signups cannot overwhelm the email provider

## Content & rendering

- Templates render correctly across major clients (at least Gmail, Apple Mail, Outlook)
- Links use absolute HTTPS URLs and are not broken
- Plain-text alternative exists (or the HTML is simple enough that clients degrade gracefully)
- Personalization tokens do not leak or break when data is missing
- Unsubscribe and preference links actually work and update the user’s status in the database

## In-app notifications (if present)

- Real-time or near-real-time delivery works (WebSocket / SSE / polling)
- Read/unread state is consistent
- Notification preferences are respected
- No unbounded growth of notification records without archival or pruning

## Observability of the email path

- Ability to see recent send attempts, success rate, and failure reasons without digging through provider dashboards only
- Alerts on sudden drop in delivery success or spike in bounces
- Test-mode / sandbox sending for non-production environments so real users are never emailed from staging

## Common launch killers to watch for

- Verification email never arrives because the worker is not running or the provider key is missing in prod
- Password-reset link points to localhost or the wrong environment
- Emails go out but land in spam because SPF/DKIM is broken
- Marketing emails have no working unsubscribe → legal/compliance risk
- High-volume events (e.g. bulk invites) hit provider rate limits with no graceful degradation

## How to check

- Trace the code path from the triggering action to the email send call
- Confirm queue workers are defined and will run in production
- On a live site (or staging with real credentials), trigger the flows with a real mailbox you control
- Check DNS records for the sending domain (SPF/DKIM/DMARC)
- Ask the user for the email provider and whether they have monitoring/alerts configured

Cross-reference:
- backend-features.md for the triggering product flows
- legal-privacy.md for unsubscribe and marketing-consent claims
- deployment-ops.md for worker process health and alerting
- billing.md when receipts or dunning emails are involved
