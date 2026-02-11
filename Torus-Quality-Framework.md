
## Philosophy
Torus is a feature-rich, evolving learning platform. Our goal is not zero defects, but minimizing user impact, reducing production escapes, and ensuring rapid recovery when issues arise. We measure quality relative to change volume and system complexity.

## Core Metrics

### A) Production Escape Proxy
**Definition**
Production Escape Proxy: the share of bug fixes that were delivered via hotfixes after a release, relative to total bug fixes for that release cycle.

```text
escape_proxy = hotfix_bug_fixes / (dev_bug_fixes + hotfix_bug_fixes)
```

- v31 escape proxy = `31 / (50 + 31) = 31/81 ~= 38.3%`
- v32 escape proxy = `14 / (70 + 14) = 14/84 ~= 16.7%`

| Release | Dev Bug Fixes | Hotfix Bug Fixes | Escape Proxy |
|--------|---------------:|-----------------:|-------------:|
| v31    | 50             | 31               | 38.3%        |
| v32    | 70             | 14               | 16.7%        |

v32 shows a significant reduction in post-release defect density compared to v31.

**Notes / Limitations**
- This is a proxy, not a complete quality score.
- Not all hotfix issues have the same severity or user impact.
- The metric does not yet capture time-to-detect or time-to-recover.

### B) Hotfix Count
We track hotfix count for transparency, but count alone is less informative than severity and escape proxy.

### C) Severity Distribution
We are standardizing hotfix severity tags using this rubric:
- High: user-blocking / workflow-stopping
- Normal: functional issue with workaround, but important enough to include in hotfix

We will tag hotfixes (and, where practical, pre-release bug fixes) using this rubric going forward.

## Quality Activities Underway (What We're Doing Now)
- Leveraging a new "Scenario" based integration testing framework for better end-to-end non-UI testing
- Applying AI coding agent spec-driven development practices: clearer scoping, explicit edge-case handling, and design review before build.
- Leveraging five different AI coding reviews (security, performance, UI accessibility, general coding, requirements traceability) for every proposed PR
- Expanding Playwright end-to-end automation incrementally, starting with highest-risk and highest-traffic paths.
- Increasing visibility of quality trends in release retrospectives and engineering reviews.

## Near-Term Plan (Q2 2026)
- Incorporate Playwright UI tests in nightly builds
- Expand E2E Playwright and Scenario coverage for top-risk flows
- Maintain and expand this framework page, with updates after each release and each hotfix event.
- Apply severity labels to all hotfixes and publish a rolling severity summary.
- Evaluate smaller-batch release mechanics and incremental steps toward continuous delivery as a risk-reduction strategy.

## Update Policy / Cadence
We will update this page after every hotfix and after every release (or when needed) so quality is tracked as an engineering system.

Release-level bug fix counts come from release notes. Hotfix bug fix counts are tracked from post-release hotfix records and issue classification for that same release cycle.

## Appendix: Definitions
- **Dev bug fix**: a bug fix completed before the release is shipped.
- **Hotfix bug fix**: a post-release remediation delivered to address a production issue.
- **Release cycle**: the development and stabilization window associated with a named release (for example, v32), including its immediate post-release hotfix period.
