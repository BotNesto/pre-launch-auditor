# Security

Cite file/line whenever flagging something concrete.

## Auth & session
- Password hashing: bcrypt/argon2/scrypt only — flag MD5/SHA1/plaintext/unsalted hashes as Critical
- JWT: secret not hardcoded/committed, algorithm explicitly checked (reject `alg: none`), reasonable expiry, refresh-token rotation if used
- Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`
- Logout actually invalidates server-side session/token, not just clears client storage
- Missing auth checks on any route that touches another user's data — this is the single most common launch-blocking bug
- **IDOR**: can user A read/modify user B's resource by changing an ID in the URL/body? Check every `:id`-style route for an ownership check, not just an auth check

## Injection
- Raw SQL string concatenation instead of parameterized queries/ORM
- Shell command construction from user input (`exec`, `os.system`, `child_process.exec` with interpolated strings)
- Template injection (user input fed into a template-rendering function rather than template variables)
- NoSQL injection (unsanitized objects passed into Mongo-style queries)

## XSS / CSRF
- Unescaped user content rendered into HTML (`dangerouslySetInnerHTML`, `v-html`, `{% autoescape false %}`, raw string concatenation into templates)
- CSRF tokens on state-changing (POST/PUT/DELETE) forms/endpoints not protected by a same-site API design
- Content-Security-Policy header present and not trivially permissive (`unsafe-inline`/`unsafe-eval` everywhere defeats it)

## Secrets
- `.env`/credentials files not committed to git (check `.gitignore`, and check git history if the repo is available — a secret removed in a later commit is still in history)
- API keys/DB creds not embedded in client-side JS bundle (check what actually ships to the browser, not just the source — build and inspect, or check the live site's JS)
- Secrets not logged (check logging statements don't print full request bodies/headers containing tokens)

## Dependencies
- Run `npm audit` / `pip-audit` / equivalent against the manifest if present; report any Critical/High CVEs with a known exploit
- Flag obviously outdated major versions of security-relevant packages (auth libraries, crypto libraries)

## File uploads (if present)
- File type validated server-side by content, not just extension/MIME header from the client
- Size limits enforced server-side
- Uploaded files not stored in a path that's directly executable (no uploading a `.php`/`.js` into a served directory)
- Path traversal: filename not used raw to construct a filesystem path (`../../etc/passwd` style)

## Admin/internal surfaces
- Admin panel requires auth + authorization (not just "unguessable URL")
- Debug/test endpoints removed or gated before launch (`/debug`, `/test-email`, GraphQL introspection left on in production, Swagger/API docs exposing internal-only endpoints)

## Headers (check live site via web_fetch, or tell user to run securityheaders.com)
- `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`/frame-ancestors CSP directive

## Additional modern checks (add these)

- SSRF: any endpoint that fetches a user-supplied URL (webhooks, link previews, image proxies, “fetch this page”) must validate and restrict destinations
- Mass assignment / over-posting: API endpoints that accept objects must explicitly allow-list fields
- GraphQL-specific: depth limiting, complexity analysis, authorization on every resolver, no introspection in production if not needed
- JWT / session issues: algorithm confusion, missing exp/nbf, weak secrets, session fixation after login
- Secrets in client bundles or source maps: scan built JS for API keys, internal URLs, or debug flags
- CSP quality: Content-Security-Policy should be restrictive, not just present; check for unsafe-inline / unsafe-eval overuse
- WebSocket / SSE authentication and authorization must be equivalent to the HTTP API
