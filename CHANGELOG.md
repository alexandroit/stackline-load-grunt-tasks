# Stackline changes

## 1.0.3

- Development and build dependencies moved to fixed releases: `css-what` 8.1.0 (CVE-2026-141401), `domutils` 4.1.2 (CVE-2026-145165, CVE-2026-145168).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 6).

## 1.0.0

- Independent scoped maintenance release based on the exact upstream source listed in UPSTREAM.md. Runtime source, CLI names, license, API and engine declarations are preserved.
- Replaced obsolete development-only release, coverage and lint tooling with supported test dependencies. Retained functional upstream suites and added packed-consumer contract checks.
- Added audited reproducible CI, CodeQL, artifact-only npm publication with provenance, and immutable GitHub release evidence.
