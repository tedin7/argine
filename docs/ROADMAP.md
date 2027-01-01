# Roadmap — `blood-altcha`

> Pure-Blood ALTCHA-compatible SHA-256 proof-of-work challenge generator, solver, and constant-time verifier (plus WebAssembly cdylib).

## What It Does Today

- Zero-capability (`caps: []`), zero-`unsafe` SHA-256 ALTCHA challenge/solve/verify library.
- Constant-time canonical lowercase 64-char hex verification via `std.crypto.ct_eq` to prevent case-malleability.
- Standalone `altcha.wasm` browser solver module.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, zero external deps; optional altcha_wasm cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `lib.blood` | `Challenge`, `create_challenge`, `solve_challenge`, `solve_bytes`, `verify_solution`, `ct_eq_hex`, `hash_hex`, `sign_hex`. |
| `altcha_tests.blood` | Unit tests covering challenge creation, solving, canonical lowercase hex enforcement, and HMAC verification. |
| `wasm/lib.blood` | Standalone `wasm32-unknown-unknown` solver exporting `altcha_solve`. |

## How We're Expanding It

### Payload JSON Codec & Expiration Helper

- Add pure-Blood base64/JSON serialization & parsing for standard ALTCHA client payloads (with caller-supplied `now_unix` expiration check, keeping `caps: []`).

### Additional Hash Algorithms

- Add optional `SHA-512` support (and `SHA-1` only if needed for legacy interop) cleanly tagged via an algorithm enum.

### Solver Throughput Benchmarks

- Benchmark native vs WASM solver throughput and document recommended `max_number` calibration ranges.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-altcha/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-altcha/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
