# Security Audit

- **Last audit:** 2026-12-09 (AI-assisted, Claude, iterative loop)
- **Audited commit:** 4b6b2bef14e7803a155aed136f7f00482a8a6a44
- **Result:** clean after 2 passes
- **Method:** see AUDIT-PROMPT.md template (checklist + fix-until-clean loop)

## Findings fixed
| # | Severity | Area | Summary | Fix commit |
|---|----------|------|---------|------------|
| 1 | Low | Supply chain | Smoothslides CSS/JS loaded from jsDelivr `@master` (mutable ref; SRI already present). Pinned to a commit SHA; SRI hashes verified identical. | 4b6b2be |

## Accepted risks (do not re-raise)
- Analytics script (first-party analytics.wemiller.com) has no SRI: self-hosted, same owner.
- Security headers (frame-ancestors, HSTS) are set by the host, not this repo; CSP is delivered via meta tag.

## Owner action required
- None.

## History
| Date | Commit | Passes | Result |
|------|--------|--------|--------|
| 2026-12-09 | 4b6b2be | 2 | clean |
