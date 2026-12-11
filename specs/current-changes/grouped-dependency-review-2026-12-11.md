# Grouped dependency review for PR #71

The reviewed branch includes the 19 grouped updates proposed by Dependabot. Its original validation failed because the lockfile omitted the two required pnpm overrides. The regenerated lockfile restores the overrides, retains the PR's Nitro resolution at 3.0.261103-rc and retains esbuild 0.28.2, postcss-selector-parser 7.2.1 and launch-editor 2.14.2. It also carries Seroval 1.7.7 and ws 8.23.2 from the security review. [PR #71](https://github.com/BallLightningAB/thebuildercoil/pull/71), [PR #67](https://github.com/BallLightningAB/thebuildercoil/pull/67)

Shiki 4.6 streams its embedded WASM through Blob.stream(). The existing jsdom Blob lacks that method, so the code-block suite uses Node's Blob when needed and restores the global after the suite. This keeps the original highlighting, annotation and HTML-escaping assertions running. [Shiki 4.6.0](https://github.com/shikijs/shiki/releases/tag/v4.6.0)

- Frozen install, Ultracite, formatting, lint, typecheck, all 12 tests and production packaging passed. Production and full audits found zero vulnerabilities.
- The production preview passed seven public routes, English HTML and dates with Swedish locale settings, the 28-item feed and its CORS header, and the 404 checks for drafts and the retired newsletter.
- Rebasing onto current main reported the branch was already up to date. This happened after GitHub validation, Gitleaks and Vercel turned green on the security repair. The PR tracks the hosted checks on this follow-up.
- Reapplied the reviewed changes onto the deployed #67 merge at 645b1e8. The validated dependency and application files are identical to the first review.
- The memory bank records the #67 merge commit for release 0.1.16.2 and prepares release 0.1.16.3 for this grouped update.

Refs: v0.1.16.3 I3Fix I3Test I3Docs PR-71
