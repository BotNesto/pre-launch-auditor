# Analytics & Tracking Correctness

If you can’t measure the core funnel, you can’t tell whether launch was successful or where users are dropping off.

## Core event coverage

- Key product events are instrumented (signup, activation, core action, purchase, churn signals)
- Events have consistent naming and properties
- User identification is correct (anonymous → identified merge works)
- No double-counting or missing events on the critical path

## Privacy & consent

- Analytics only fire after appropriate consent where required (GDPR, CCPA, etc.)
- IP anonymization or other privacy controls match the privacy policy claims
- Ability to delete or export a user’s analytics data if the privacy policy promises it

## Implementation quality

- Client-side and server-side tracking are consistent where both exist
- No PII in event properties unless explicitly intended and documented
- Tracking does not break the page or cause noticeable performance degradation
- Test / staging environments do not pollute production analytics (or are clearly separated)

## Common launch failures

- “We have Google Analytics” but the only events are pageviews
- Signup event never fires because it was placed behind a condition that is never true
- Consent banner exists but analytics still load before consent
- Production and staging share the same GA property

## How to check

Inspect the analytics SDK usage, event calls, and consent gating in code and on the live site. Trigger the core flows and verify events appear (or ask the user to check their analytics debugger). Cross-reference legal-privacy.md and performance.md.
