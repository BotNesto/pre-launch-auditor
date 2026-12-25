# Accessibility (a11y)

## Forms
- Every input has an associated `<label>` (not just a placeholder, which disappears on focus and isn't reliably read by screen readers)
- Error messages are programmatically associated with their field (`aria-describedby` or equivalent), not just colored text near it
- Required fields marked in a way assistive tech can detect (`aria-required`/`required`, not just a visual asterisk)

## Keyboard & focus
- Every interactive element reachable and operable via keyboard alone (tab through the core flows mentally/by reading the code — any `onClick`-only handler on a non-button element like a `<div>` is a red flag)
- No keyboard traps (a modal/menu that opens but can't be tabbed out of or closed with Escape)
- Visible focus indicator not stripped (`outline: none` with no replacement focus style is a common and easy-to-flag bug)

## Images & media
- Meaningful images have `alt` text; purely decorative images have empty `alt=""` (not missing `alt` entirely)
- Video/audio content has captions or a transcript if this is a content-heavy product

## Color & contrast
- Text/background contrast meets a reasonable minimum (flag obviously low-contrast text, e.g. light gray on white) — exact WCAG AA ratio checking needs a contrast tool; approximate by eye and recommend the user verify with a contrast checker if borderline
- Color isn't the only signal for meaning (e.g. error state shown only by turning text red, with no icon/text label)

## Structure
- Landmark regions / semantic HTML (`<nav>`, `<main>`, `<header>`) rather than everything being generic `<div>`s, where feasible without a full rewrite
- Heading hierarchy logical (ties into SEO check too)

## How to check
Read the component code for form/interactive elements and check for labels, keyboard handlers, and alt text. If a live URL is available, view the rendered HTML source for the core pages. A full screen-reader pass is out of scope here — recommend the user spot-check the core flow with a real screen reader (VoiceOver/NVDA) or an automated tool (axe, Lighthouse a11y audit) before launch.
