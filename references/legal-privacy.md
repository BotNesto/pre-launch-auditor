# Legal & Privacy-Policy-vs-Code Match

This is the area most audits skip. It's usually the highest-value finding because it's legal/compliance exposure, not just a bug. **Disclaimer to give the user once, not repeatedly**: this check flags risk patterns and mismatches a lawyer should confirm — it is not legal advice and doesn't replace review by actual counsel, especially for anything cross-border or industry-regulated.

## Step 1: Discover every legal/policy page that exists — and that should exist

Don't just check the pages the user mentions. Crawl the footer and nav (`web_fetch` the homepage and look at every footer/nav link; also check common paths directly: `/privacy`, `/privacy-policy`, `/terms`, `/terms-of-service`, `/refund`, `/refund-policy`, `/cancellation`, `/cookies`, `/cookie-policy`, `/acceptable-use`, `/aup`, `/dmca`, `/community-guidelines`, `/eula`, `/data-processing-agreement`, `/dpa`). Build a checklist of which of these exist, which are linked from the footer, and which are missing entirely:

| Policy | Needed when | Found? | Linked in footer? |
|---|---|---|---|
| Privacy Policy | Always, if any personal data is collected | | |
| Terms of Service / Terms & Conditions | Always | | |
| Refund / Cancellation Policy | Any paid product/subscription | | |
| Cookie Policy (+ consent banner) | Any cookies/tracking, especially EU/UK visitors | | |
| Acceptable Use / Anti-Abuse Policy | Any user-generated content, messaging, or platform that could be abused (spam, scraping, automation abuse) | | |
| Promotions / Referral / Discount Terms | Any promo codes, referral programs, giveaways | | |
| Community Guidelines | Any public user content/comments | | |
| DMCA / Copyright Policy | Any user-uploaded content | | |
| Data Processing Agreement (DPA) | If selling to businesses (B2B) who need one for their own compliance | | |
| EULA | If licensing software rather than a pure SaaS service | | |

A missing policy that the product's category clearly needs (e.g. a paid SaaS with no Refund Policy, or a chat platform with no Acceptable Use Policy) is its own finding — flag it even before checking text quality.

## Step 2: Get the actual policy text

Fetch every page found in Step 1 (`web_fetch`), or ask the user to paste any that aren't live yet. Also check: is the policy text actually rendered on the page, or is it a placeholder/Lorem-ipsum/"Coming soon" stub left over from a template? This happens more often than you'd expect and is an easy, embarrassing pre-launch miss.

## Step 3: Extract every concrete, checkable claim

- What data is collected (name, email, payment info, usage analytics, IP, device fingerprint, message/chat content, location)
- What each piece of data is used for
- Which third parties receive data, and which specific ones are named (payment processor, email provider, analytics tool, AI/LLM API, ad network)
- Cookie claims: what cookies are set, for what purpose, whether a consent banner gates non-essential ones
- Data retention claims ("we retain data for X days/years")
- Deletion claims ("you can request deletion and we will delete your data")
- Age restriction claims (e.g. "not for under 13/16") and whether any age-gating actually exists
- Refund policy claims: refund window (e.g. "within 14 days"), what's excluded, how to request one, how long processing takes
- Promo/referral terms: eligibility, expiry, stacking rules, abuse clauses ("we may revoke credit obtained fraudulently")
- Acceptable-use claims: what's prohibited (spam, scraping, reselling access, abuse of rate limits) and what enforcement is promised (suspension, termination)
- Region-specific promises: GDPR language (lawful basis, right to access/port/delete, DPO contact), CCPA language (do-not-sell, opt-out), children's privacy (COPPA) if the product could plausibly reach minors

## Step 4: Cross-check each claim against the code — find the mismatches

- Does the code collect **only** what's claimed, or does it also collect something unmentioned (e.g. sending every chat message to an AI API the policy doesn't name, or a third-party analytics script not disclosed)?
- Does data actually flow to exactly the third parties named — check outbound API calls, SDK integrations, webhook destinations — and not to any extra one?
- Does "delete my account" actually delete the data it claims to, including in backups/analytics/third-party systems, or does it just flag the row as inactive?
- Do cookies set in practice (check live site, or cookie-setting code) match what the cookie policy/banner claims, and does the consent banner actually gate non-essential cookies (do they fire before consent)?
- If the policy claims a retention period, is there actually a deletion job/cron enforcing it, or is data kept indefinitely?
- If there's an age claim, is there any enforcement, or is it purely a text disclaimer?
- Does the refund policy's promised window/process match what the billing code actually allows (ties to billing.md) — e.g. policy says "refund within 14 days" but there's no code path that can issue one after day 3?
- Does the Acceptable Use Policy's list of prohibited behavior match what the abuse/rate-limiting code actually detects and enforces, or is it purely aspirational text with nothing behind it?

## Step 5: Text-level review — what to remove, update, or add

This is the part that specifically finds bad/risky/outdated wording, not just missing pages. Flag each instance with the exact quoted phrase (keep quotes short) and why it's a problem:

**Remove or soften — overpromising / absolute language that creates liability if ever untrue:**
- "We will never sell your data" / "100% secure" / "guaranteed" / "unhackable" / "we never share your information with anyone" — absolute claims are disproven by a single future exception or breach and become evidence against the company. Recommend qualified language instead ("we do not sell personal data for monetary consideration, except as described below").
- Marketing superlatives copy-pasted into legal pages ("the best", "unbeatable", "risk-free") — legal pages should be precise, not promotional.
- Promo/discount language implying something is permanent when it's actually time-limited, or vice versa — mismatched expiry language is a common source of consumer complaints.

**Update — stale or inconsistent details:**
- Outdated company name, address, or contact email (especially after a rebrand — check it matches the current product name/domain)
- "Last updated" date missing or clearly stale (years old on a site that's since added features that change what data is collected)
- References to a feature, third party, or plan that no longer exists (an old payment processor, a sunset feature, a removed data category)
- Inconsistent terms between pages (Privacy Policy says one retention period, Terms says another; refund window differs between the pricing page and the Refund Policy)

**Add — commonly missing clauses that create exposure if absent:**
- Governing law / jurisdiction clause
- Limitation of liability clause
- Dispute resolution / arbitration clause (if the business wants one)
- Indemnification clause
- A clear, working process for data subject requests (access/export/delete) — not just a promise with no stated mechanism
- Contact method for privacy/legal questions that's actually monitored (not a dead inbox)
- For promo/referral terms specifically: an explicit anti-abuse/fraud clause reserving the right to revoke credit obtained through fraud or rule-gaming — without this, abuse is harder to act on later

## Step 6: Report mismatches and text issues explicitly

Each is its own finding: `[Policy page/line] — [what it says, or what's missing] — [code reality or legal-risk reason] — [recommended fix: exact text to remove/add/change, or "add missing policy page"] — note "confirm with counsel" for anything jurisdiction-specific or high-stakes`.

## Also check (lighter-weight, still worth a line each)
- Consent is captured at signup (checkbox or equivalent), not just a passive link
- Footer links aren't broken (404s on policy links are a bad look and a compliance gap simultaneously)
- If selling internationally, basic awareness of required disclosures (e.g. EU right-of-withdrawal for digital goods) — flag as a note for the user to confirm with counsel, not something to assert legal certainty on

## Additional legal & privacy checks

- Cookie / consent banner actually gates non-essential tracking (not just a decorative banner)
- Data retention and deletion jobs exist and run; they match the periods stated in the privacy policy
- Sub-processor / third-party list is accurate and up to date with the services actually used
- Users can exercise access / deletion / export rights through a working flow or documented process
