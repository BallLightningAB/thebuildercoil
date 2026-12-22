# Dependency security review for December 22, 2026

[PR #73](https://github.com/BallLightningAB/thebuildercoil/pull/73) was the only open PR and was based on dc383e6. GitHub Validate and the local frozen install both reported ERR_PNPM_LOCKFILE_CONFIG_MISMATCH. The generated lockfile omitted the two overrides in package.json and reintroduced esbuild 0.27.7 and postcss-selector-parser 6.0.10.

The repaired lockfile retains Nitro 3.0.261211-rc and resolves esbuild 0.28.2 and postcss-selector-parser 7.2.1. The audit also identified two denial-of-service advisories. Both semver branches now use patched versions [6.3.2 and 7.8.6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6). The test dependency graph now uses [parse5 8.1.1](https://github.com/advisories/GHSA-wp8c-jm64-5g84).

The updated Start route plugin calls defineCacheKeyGenerator during test startup. Vitest 4.1.12 does not provide it. The four unit suites use React and Vite globs without route generation or server function transforms. Keep Start in the production build and revisit the test plugin before adding tests that depend on those transforms.

Frozen installation and both audits passed with pnpm 10.23.0. All 12 tests passed under Node 24.12.0. The Vercel build passed with UV_THREADPOOL_SIZE=1 after Windows reported a chmod race. The local preview served seven English pages with Swedish preferences and Stockholm time, including English dates on blog and news articles. The feed returned 28 items with CORS enabled. All three drafts and the retired newsletter returned 404. Hosted results are on the PR.

Refs: v0.1.16.4 I3Fix I3Test I3Docs PR-73
