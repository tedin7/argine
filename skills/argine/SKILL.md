---
name: argine
description: Use when adding, solving, verifying, or testing ALTCHA-compatible SHA-256 proof-of-work anti-bot challenges in Blood or WebAssembly using argine (tedin7/argine, package name `altcha`).
---

# argine

Pure-Blood SHA-256 proof-of-work challenge generator, solver, and constant-time verifier compatible with ALTCHA, plus standalone altcha.wasm.

## Install

```sh
blood pkg add github:tedin7/argine@v0.1.1 --name altcha
```

- **Repository:** https://github.com/tedin7/argine
- **Live demo & docs:** https://tedin7.github.io/argine/
- **Package name:** `altcha (optional wasm: altcha_wasm)`
- **Capabilities:** caps: [] (zero unsafe, zero FFI, zero external dependencies)

## Quick API Map

| You need | You write |
| --- | --- |
| Create HMAC-signed SHA-256 challenge | `altcha.create_challenge(secret, salt, secret_number, max_number)` |
| Solve challenge string in Blood | `altcha.solve_challenge(salt, target_hex, max_number)` |
| Solve from raw byte slices | `altcha.solve_bytes(salt, target_hex, max_number)` |
| Verify canonical lowercase hex in constant time | `altcha.verify_solution(secret, salt, challenge_hex, number, sig_hex)` |
| Build browser WASM solver | `blood build altcha_wasm --target wasm32-unknown-unknown --emit cdylib -o dist/altcha.wasm` |

## Key Exports

- `lib.blood`: `ALGORITHM`, `Challenge`, `create_challenge`, `solve_challenge`, `solve_bytes`, `verify_solution`, `ct_eq_hex`, `hash_hex`, `sign_hex`
- `wasm/lib.blood`: `altcha_solve(salt_ptr, salt_len, target_hex_ptr, target_hex_len, max_number) -> i64`

## Inspect Signatures & Verify

```sh
blood map --sig
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Docs

- `README.md` — full overview, examples, and limits
- `docs/ROADMAP.md` — current features and open expansion areas
- `SECURITY.md` — scope disclaimers and vulnerability reporting
- `llms.txt` — compact machine-readable index
