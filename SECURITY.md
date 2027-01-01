# Security Policy — `argine`

## Scope & Guarantees

- Proof-of-work anti-bot challenges are lightweight rate-limiting / spam deterrence, **not** high-assurance cryptography.
- Delegates SHA-256, HMAC-SHA256, and `ct_eq` to Blood's `std.crypto`, which is pre-alpha and unaudited.
- `verify_solution` enforces exact canonical lowercase 64-character hex via `std.crypto.ct_eq` to prevent case-malleability in replay caches.
- Callers must supply unpredictable salts and maintain replay protection / expiration tracking.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via **GitHub Security Advisories** on this repository:
`https://github.com/tedin7/argine/security/advisories/new`

Include:
- Affected version / commit SHA
- Minimal reproduction steps or test case
- Expected vs. actual behavior and impact assessment

We aim to acknowledge reports within 72 hours and coordinate a fix before public disclosure.

## Supported Versions

Only the latest release tag (`v0.1.1`) and `main` branch receive security fixes.
