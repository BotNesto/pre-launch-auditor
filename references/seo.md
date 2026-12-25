# SEO & Discoverability

Lower priority than security/core-features for most launches, but cheap to check and easy to fix pre-launch.

## Basics (check live pages via web_fetch)
- Unique `<title>` and `<meta name="description">` per page (not every page sharing the homepage title)
- `robots.txt` present and not accidentally blocking the whole site (`Disallow: /` left in from staging is a common pre-launch mistake)
- `sitemap.xml` present and referenced in `robots.txt`
- Canonical tags set, especially if there are multiple URLs that can render the same content (www vs non-www, trailing slash variants, query-param variants)

## Social/sharing
- Open Graph tags (`og:title`, `og:description`, `og:image`) and Twitter card tags present, so shared links render a real preview instead of a blank card

## Structure
- Heading hierarchy sensible (one `<h1>` per page, not skipped levels) — also ties into accessibility
- Internal links use real `<a href>` (crawlable), not JS-only click handlers with no href, for primary navigation

## Technical
- Site reachable over HTTPS with a working redirect from HTTP
- No broken links on primary nav/footer (quick check of the main pages)
- Core pages render meaningful content without requiring JS execution if feasible (matters more for SSR/SSG frameworks — if pure client-side SPA, at minimum verify the title/meta tags are set correctly since crawlers increasingly execute JS but it's not guaranteed)

## How to check
Fetch `robots.txt`, `sitemap.xml`, and the homepage/a couple of inner pages' HTML source via `web_fetch`; check for the tags above directly in the markup.
