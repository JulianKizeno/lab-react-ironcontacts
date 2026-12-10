# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## lab-react-ironcontacts/starter-code

Critical matches: 3 → 0. Remaining counts: {"LOW": 14, "MODERATE": 56, "HIGH": 47}.
Updates: cross-spawn, websocket-driver.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "lab-react-ironcontacts/starter-code",   "manifest_sha256": "b7f858856cc2ff45619fc0e890a46c59bebaa981a1a96c3aa1dcf8d75cf8f993",   "lock_sha256": "c6df6a3850af8eaec54c626568816c2cce0c42f3a12f02b0827df416612c4344",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
