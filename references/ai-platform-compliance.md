# AI / Chatbot & Third-Party Messaging Platform Compliance

Apply this area whenever the product sends automated messages (chat, SMS, WhatsApp, email broadcast) or uses an AI/LLM to generate responses. Skip with one line if neither applies. This is the area generic security/legal checklists usually miss entirely for messaging-automation products, and it's where real account-bans and real lawsuits happen for this product category specifically.

## 1. AI/LLM misuse and cost control (if the product calls an AI API to generate responses)
- **Prompt injection**: can user-supplied input (a message from an end customer, a scraped webpage, a file the bot ingests) override the system prompt or make the bot reveal internal instructions, impersonate someone it shouldn't, or take an action outside its intended scope? Check whether user input is ever concatenated directly into a system-level prompt with no separation/sanitization.
- **Cost-bomb vector**: is there a hard cap per-user/per-account/per-time-window on AI API calls? An uncapped "send unlimited messages to the bot" surface is both an abuse vector (security/ddos-infra.md) and a direct line to a huge AI API bill — treat an uncapped AI call path as at least a High finding.
- **Output moderation**: is there any check on AI-generated output before it's sent to an end user or posted publicly (basic content filtering, refusal-detection, no leaking of other customers' data in a shared-prompt-context bug)? A multi-tenant bot platform that could leak one customer's bot context/data into another customer's conversation is Critical (cross-reference db-audit.md tenant isolation).
- **Fallback behavior**: what happens when the AI API is down, rate-limited, or returns an error — does the end customer get a broken experience, a silent hang, or a sensible fallback message?

## 2. Messaging-platform Terms of Service compliance
Automated messaging products build on top of platforms with their own strict policies; violating these risks the user's account (and their customers' accounts) being banned, not just a bug:
- **WhatsApp Business Platform / Meta**: confirm the product respects the 24-hour customer-service-window rule (free-form messages only within 24h of the last user message; outside that window, only pre-approved template messages), and that template messages are actually submitted for approval rather than sent as free-form text disguised as a template.
- **Messenger/Instagram Platform Policy**: confirm messaging outside the standard response window uses an approved message tag, not generic broadcast content mislabeled as a standard reply.
- **SMS (10DLC / TCPA, US)**: confirm there's an actual opt-in capture mechanism before the first message, and that every outbound campaign respects quiet hours and includes a working opt-out keyword (STOP) that's actually processed, not just mentioned in a help doc.
- **Email broadcast (CAN-SPAM / GDPR for marketing)**: unsubscribe link present and functional in every marketing email, physical address included (CAN-SPAM), and unsubscribes actually suppress future sends within the legally required window — test this path, don't assume the unsubscribe button works.
- **Telegram/Discord bot policies**: check for anything that looks like platform-prohibited behavior (automated mass-DMing non-consenting users, scraping member lists for outreach) since these get bots and sometimes accounts banned outright.

Flag each platform integration found in the code and check its specific policy — don't give a generic "comms compliance looks fine" without naming which platform's rules were actually checked.

## 3. Consent and opt-out enforcement in code, not just policy
- Is there an actual `opted_out`/`unsubscribed` flag checked before every outbound send, enforced at the point of sending (not just filtered in the UI list)?
- Does an opt-out/STOP/unsubscribe action propagate immediately, or is there a lag where a scheduled/queued message still goes out after opt-out?
- If the product lets *the user's own customers* (e.g. a Botnesto user's end-customers) message through multiple channels, does opting out of one channel correctly scope to just that channel or incorrectly block/not-block others, matching what was actually promised?

## 4. Webhook and inbound-platform security
- Every inbound webhook from a messaging platform (WhatsApp Cloud API, Meta, Twilio, Telegram) verifies the platform's signature/secret before processing — an unverified webhook endpoint lets anyone forge inbound messages or events (cross-reference security.md).
- Replay protection on inbound webhooks (a captured and replayed legitimate payload shouldn't re-trigger the same action, e.g. double-processing the same incoming message as two separate bot replies).

## 5. Abuse of the platform by the product's own users
For a platform where end-users build their own bots/flows (like a ManyChat-style tool), the product itself can be used by its customers to spam or abuse *their* audiences:
- Is there any detection/rate-limiting on a single account blasting an extreme volume of outbound messages in a short window (protects the platform's own sending reputation/IP and deliverability, and limits legal exposure if a customer uses the tool to spam)?
- Is there a reporting/abuse-flagging mechanism for end-recipients to report being spammed through the platform, and does the Acceptable Use Policy (legal-privacy.md) actually name this prohibition with real enforcement behind it?

## How to check
Code-reviewable: prompt-construction code, per-account rate-limit/cap logic, webhook signature-verification code, opt-out flag checks before send. Requires live testing or platform documentation cross-check (often Source-code-only or Blocked by missing access unless live messaging-platform sandbox credentials are provided): actually exercising the 24-hour window behavior, confirming template approval status, confirming unsubscribe propagation timing. Label accordingly per e2e-verification.md's taxonomy — don't assert platform-policy compliance was "verified" from reading code alone when the actual enforcement lives partly in the platform's own backend.
