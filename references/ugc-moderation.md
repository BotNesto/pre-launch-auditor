# Content Moderation & UGC Safety

If users can create or upload content (posts, comments, images, files, profiles, messages), the product needs a safety net before public launch.

## Abuse vectors to cover

- Spam and bot-generated content
- Hate speech, harassment, threats
- CSAM and illegal content (highest priority)
- Copyright / IP infringement
- Phishing / malware links and files
- Impersonation and fake accounts

## Technical controls

- Content reporting / flagging flow that is easy to find and actually works
- Rate limits and abuse detection on creation endpoints
- File upload scanning (malware, type validation, size limits)
- Link unfurling / preview that does not execute malicious content
- Automatic or semi-automatic moderation queues for high-risk content types
- Ability to remove content and ban users with an audit trail

## Process & legal readiness

- Clear Acceptable Use / Community Guidelines page
- Documented escalation path for serious reports (especially CSAM — know the legal reporting obligations in your jurisdictions)
- Human review capacity or a plan for it if volume grows
- Transparency reporting or at least internal logging of moderation actions

## Platform-specific rules

- If the product integrates with WhatsApp, Telegram, Discord, App Store, Google Play, etc., their content policies also apply and must be enforced in code + process

## Common launch failures

- Users can post anything with no report button
- Uploaded files are served with executable content-types
- No way to bulk-remove content from a banned user
- Moderators have no tools and end up doing raw database deletes

## How to check

Map every user-generated content path, confirm report flows exist and land somewhere useful, check file upload handlers, and ask the user about moderation process and legal obligations. Cross-reference legal-privacy.md, security.md, and ai-platform-compliance.md when AI is used for moderation.
