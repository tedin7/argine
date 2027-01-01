<p align="center">
  <a href="https://tedin7.github.io/argine/">
    <img src="site/headline.png" alt="argine — Pure-Blood SHA-256 proof-of-work challenge generator, solver, and constant-time verifier compatible with ALTCHA, plus standalone altcha.wasm." width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/argine/"><strong>Live Site &amp; Interactive Demo</strong></a> &middot;
  <a href="https://github.com/tedin7/argine/actions/workflows/ci.yml">CI</a> &middot;
  <a href="docs/ROADMAP.md">Roadmap</a> &middot;
  <a href="CONTRIBUTING.md">Contributing</a> &middot;
  <a href="SECURITY.md">Security</a> &middot;
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood SHA-256 proof-of-work challenge generator, solver, and constant-time verifier compatible with ALTCHA, plus standalone altcha.wasm.

<p align="center">
  <a href="https://tedin7.github.io/argine/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="argine live demo preview">
    </picture>
  </a>
</p>

## Install

```sh
blood pkg add github:tedin7/argine@v0.1.1 --name altcha
```

## You Need | You Write

| You need | You write |
| --- | --- |
| Create HMAC-signed SHA-256 challenge | `altcha.create_challenge(secret, salt, secret_number, max_number)` |
| Solve challenge string in Blood | `altcha.solve_challenge(salt, target_hex, max_number)` |
| Solve from raw byte slices | `altcha.solve_bytes(salt, target_hex, max_number)` |
| Verify canonical lowercase hex in constant time | `altcha.verify_solution(secret, salt, challenge_hex, number, sig_hex)` |
| Build browser WASM solver | `blood build altcha_wasm --target wasm32-unknown-unknown --emit cdylib -o dist/altcha.wasm` |

## Agent Skill

```sh
npx skills add tedin7/argine
```

## Help Build It

Pick a scoped task from [open issues](https://github.com/tedin7/argine/issues) or paste into your coding agent:

```text
Clone https://github.com/tedin7/argine, read AGENTS.md and JOIN.md, pick an open issue, and run blood check --all-errors and BLOOD_NO_VERDICT_CACHE=1 blood test before opening a PR.
```

---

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
blood pkg add github:tedin7/argine@v0.1.1 --name altcha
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
