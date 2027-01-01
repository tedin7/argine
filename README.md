# blood-altcha

[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-altcha.svg)](https://bloodpkg.org/pkg/tedin7/blood-altcha/)

[![CI](https://github.com/tedin7/blood-altcha/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-altcha/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood SHA-256 proof-of-work challenge creation, solving, and verification compatible with the [ALTCHA](https://altcha.org/) specification.

Independent project, not part of Blood.

## Security & Scope Note

Proof-of-work anti-bot challenges are a lightweight rate-limiting and spam-deterrence mechanism, **not high-assurance cryptography**. This library delegates SHA-256, HMAC-SHA256, and constant-time equality to Blood's `std.crypto`, which is pre-alpha and unaudited.

## Capabilities & Grants

- `caps: []` (zero system capabilities, pure computation)
- No FFI, no unsafe code, no external dependencies

## API

```blood
pub struct Challenge {
    pub algorithm: str   // "SHA-256"
    pub challenge: str   // lowercase hex sha256(salt + decimal(secret_number))
    pub max_number: u64
    pub salt: str
    pub signature: str   // lowercase hex hmac_sha256(secret, challenge)
}

pub fn create_challenge(secret: [u8], salt: str, secret_number: u64, max_number: u64) -> Challenge
pub fn solve_challenge(salt: str, target_hex: str, max_number: u64) -> Option<u64>
pub fn solve_bytes(salt: [u8], target_hex: [u8], max_number: u64) -> Option<u64>
pub fn verify_solution(secret: [u8], salt: str, challenge_hex: str, number: u64, signature_hex: str) -> bool
pub fn ct_eq_hex(a: str, b: str) -> bool
pub fn hash_hex(salt: str, number: u64) -> str
pub fn sign_hex(secret: [u8], challenge_hex: str) -> str
```

`verify_solution` enforces canonical lowercase 64-character hex via `std.crypto.ct_eq`.

## Install

```sh
blood pkg add github:tedin7/blood-altcha@v0.1.1 --name altcha
```

## WebAssembly (`wasm/`)

The `wasm/` subpackage builds `dist/altcha.wasm` exporting:

```c
int64_t altcha_solve(const uint8_t *salt_ptr, size_t salt_len,
                     const uint8_t *target_hex_ptr, size_t target_hex_len,
                     uint64_t max_number);
```

- Returns `>= 0` (the solved `number`) on success.
- Returns `-1` if no solution is found in `0..=max_number`, `max_number > INT64_MAX`, or `target_hex` is malformed.
- Allocate input buffers with the exported `blood_alloc(n, 16)` and release with `blood_free(p, n)`.

Build:

```sh
blood build altcha_wasm --target wasm32-unknown-unknown --emit cdylib -o dist/altcha.wasm
```

## Limitations

- Implements the `SHA-256` algorithm only (no `SHA-1` or `SHA-512` variants, no expiration parsing or replay cache).
- Callers are responsible for generating unpredictable salts and choosing `secret_number <= max_number`.
- `verify_solution` checks exact canonical lowercase hex strings to avoid case-malleability issues in replay caches.

## Development

```sh
blood check --all-errors
blood test --dev
blood lint
blood test --release
```

## License

MIT — see [LICENSE](LICENSE). Built with AI assistance.
