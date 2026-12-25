# Third-Party Dependency & Supply-Chain Risk

A compromised or abandoned dependency can sink a launch faster than most application bugs.

## Inventory & visibility

- Complete, up-to-date lockfile (package-lock.json, yarn.lock, pnpm-lock.yaml, Pipfile.lock, poetry.lock, Cargo.lock, go.sum, etc.)
- Ability to generate an SBOM (Software Bill of Materials) if required by customers or compliance
- Known direct and transitive dependencies listed and reviewable

## Vulnerability management

- Regular automated scanning (`npm audit`, `pip-audit`, `cargo audit`, Snyk, Dependabot, etc.) is configured and results are actually triaged
- Critical and high CVEs in production dependencies are either fixed, mitigated, or explicitly accepted with a documented reason
- No known compromised packages (check recent supply-chain incidents relevant to the stack)

## Version hygiene

- Production dependencies are pinned (not floating ranges that can pull a malicious update)
- No unnecessary packages with broad install scripts or post-install hooks that could be abused
- Dev-only dependencies are not shipped to production

## License compliance

- Licenses of direct dependencies are compatible with the product’s distribution model (especially important for SaaS that embeds client libraries or for open-source projects)
- No copyleft surprises that would force source disclosure if not intended

## Secrets & install-time risk

- No secrets or credentials required at `npm install` / `pip install` time
- Install scripts that download additional binaries are reviewed or disabled where possible

## Common launch failures

- A critical CVE is present in a widely-used package and the team discovers it only after a security researcher emails them
- Lockfile is missing or out of date → different dependency trees in CI vs production
- A popular package is abandoned or has a recent maintainer takeover

## How to check

Run the relevant audit command for the package manager present, inspect the lockfile, look for Dependabot / Renovate / Snyk config, and scan for known bad packages. Cross-reference security.md.
