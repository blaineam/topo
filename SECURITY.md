# Security policy

Thanks for taking the time to look. If you think you have found a security problem, please tell me privately first.

## Reporting a vulnerability

Open this repository's **Security** tab and choose **Report a vulnerability**. That opens a private conversation between you and me; nothing is public until it is sorted out. Please don't open a public issue or pull request for a vulnerability.

A few things that help: what you did, what you expected, what happened instead, and which commit or page you tested. You'll hear back within a few days. This is a one-person project, so a fix may take longer than a reply, but I will keep you posted and credit you if you'd like.

## Supported versions

Only the latest commit on the default branch (what is live or published today) is supported.

## What is in scope

Topo is a static gallery of scanned topographic maps, served as a web page with no accounts and no server code. The parts worth a look:

- Script injection through the map names or the `maps.json` data that the page renders.
- Third-party scripts and styles the page loads (they should be pinned and integrity-checked).
- Anything that would let an outside contributor change what gets published.
