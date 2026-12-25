# Payments & Billing Correctness

Skip this file (note it as "not applicable" in the report) if the product has no payments/subscriptions yet.

## Charging correctness
- Price shown to the user matches what's actually charged (check currency, tax/VAT handling, prorated amounts on plan changes)
- No way to manipulate price/plan client-side (price/amount should be looked up server-side from a trusted source by plan ID, never trusted from a client-submitted amount)
- Double-charge prevention: idempotency keys used on payment-creation calls so a retried request or double-click doesn't charge twice

## Webhooks (Stripe/PayPal/etc.)
- Webhook signature verified (not just trusting the payload because it hit the right URL)
- Webhook handler is idempotent — the same event ID retried (which payment providers do) shouldn't double-grant credits/re-send a receipt/double-fulfill
- Handles the actual failure-mode events, not just "payment succeeded": failed payment, subscription canceled, chargeback/dispute, trial-ending-soon
- Race condition: does a webhook arriving slightly before/after the user's own "check status" request cause an inconsistent state (user charged but not yet granted access, or granted access that's later revoked without a grace period)?

## Entitlements
- Does the code enforce plan limits where it matters (not just show them in the UI)? E.g. a "Pro" feature gated only in the frontend is bypassable by calling the API directly
- Downgrade/cancellation: does access actually get revoked (or correctly grace-period'd) when a subscription ends, matching what the pricing page promises?
- Free trial abuse: can the same person create unlimited accounts to re-trigger a free trial with no friction (same email domain, same payment method, same device)?

## Refunds & cancellation
- Is there an actual refund/cancellation path matching what the Terms/pricing page promises (self-serve cancel, or at minimum a working support path)?
- Does canceling actually stop future charges (common bug: UI shows "canceled" but the subscription object on the provider's side wasn't actually updated)?

## Receipts & records
- Does the user get a receipt/invoice, and is it accurate (correct amount, tax, date)?
- Are payment records kept in a way that satisfies the user's own stated refund/billing-history promises to customers?

## Additional billing checks

- Tax calculation (VAT, GST, sales tax) is correct for the jurisdictions you sell into, or clearly stated as tax-exclusive with the customer responsible
- Proration on plan upgrades/downgrades behaves as the pricing page claims
- Failed payment dunning sequence exists and eventually restricts access or cancels according to policy
- Invoice / receipt generation and storage works; customers can retrieve past invoices
- Webhook signature verification is present and failures are logged/alerted
- Test-mode vs live-mode keys are never mixed in production
