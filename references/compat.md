# Mobile / Cross-Browser / Responsive

## Viewport & layout
- Correct viewport meta tag (`width=device-width, initial-scale=1`) present
- Core pages don't require horizontal scrolling on mobile widths (check CSS for fixed widths wider than mobile viewports, `overflow-x` issues)
- Touch targets (buttons/links) sized reasonably (roughly 44x44px) and not crammed too close together

## Responsive behavior
- Layouts tested conceptually (or via reading CSS breakpoints) at common widths: ~375px (mobile), ~768px (tablet), ~1280px+ (desktop) — look for obviously missing breakpoints or fixed-pixel layouts that won't adapt
- Images/media scale rather than overflow their container

## Cross-browser
- No reliance on browser-specific APIs without a fallback (check for `-webkit-` only properties with no standard fallback, or APIs known to be Safari/Chrome-only if the product needs broad reach)
- Forms/inputs behave consistently (date pickers, file inputs) — these are common cross-browser pain points

## How to check
This is hard to fully verify without a real browser/device lab, which likely isn't available here. Read the CSS for breakpoints and obviously fixed/fragile layouts, check the viewport meta tag, and flag anything structurally risky. Recommend the user do a final manual pass on a real phone and at least Chrome+Safari+Firefox before launch, or use a service like BrowserStack — be explicit this is a coverage gap you can't fully close from code alone.
