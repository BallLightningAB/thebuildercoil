# Dependency security review for PR #67

This review covers the Seroval update on December 11, 2026. PR #67 was already based on current main. Its original GitHub Actions validation failed because the generated lockfile dropped two overrides that package.json still requires. The branch also resolved older versions of esbuild and postcss-selector-parser. [PR #67](https://github.com/BallLightningAB/thebuildercoil/pull/67)

- Seroval now resolves to 1.7.7 across the TanStack dependencies. This is above the fixes in 1.6.10 and 1.6.11. [GHSA-9wx9-5pv9-3349](https://github.com/advisories/GHSA-9wx9-5pv9-3349), [GHSA-f86p-h4j2-7qgj](https://github.com/advisories/GHSA-f86p-h4j2-7qgj)
- The full audit found a high-severity denial-of-service advisory affecting ws 8.21.0 in the devtools and test dependency graph. The lockfile uses ws 8.23.2. The patched range starts at 8.23.0. [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)
- The repair starts with main's lockfile and replaces only the Seroval and ws resolutions. Existing esbuild and postcss-selector-parser overrides retain versions 0.28.2 and 7.1.7. The launch-editor fix stays at 2.14.2.

## Validation

- Node 24.12.0 and pnpm 10.23.0 passed frozen install, Ultracite, formatting, lint, typecheck, all 12 tests, and the production build. Production and full audits found zero vulnerabilities.
- Production preview verified English HTML and dates with a Swedish locale and Stockholm timezone, seven public pages, the 28-item feed and its CORS header, and 404s for the drafts and retired newsletter.
- Main Validate, Gitleaks and the Vercel production deployment passed on 645b1e8. Live requests with Swedish Accept-Language headers verified all seven public pages, the 28-item feed, and the four expected 404s. GitHub marked both runtime Seroval alerts fixed. [Validate](https://github.com/BallLightningAB/thebuildercoil/actions/runs/48885967254), [Gitleaks](https://github.com/BallLightningAB/thebuildercoil/actions/runs/48885967332), [Deployment](https://vercel.com/balllightning-team/thebuildercoil/C5zumDumHNoGUDUScbg3jRf9NjMA)
- Reviewed the open queue and prioritized this fix before grouped dependency updates in #71, then the CI action upgrades in #64 and #65.

Refs: v0.1.16.2 I3Fix I3Test I3Docs PR-67
