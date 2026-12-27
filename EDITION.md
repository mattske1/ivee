# Ivee

![Ivee](docs/assets/ivee-logo.svg)

**Ivee is an edition of [Blood](https://github.com/anomalyco/blood), the programming language by Anomaly** — the same language, with a friendlier name, a small set of modest safety additions, and its paperwork in order.

Blood is a fine piece of work with a name some people will not put on their machines. Ivee is for them: everything Blood does, nothing about the language changed, plus a few boring, useful things in the toolbox that were not there before.

*Written by Franz and Mattske for Koryuai Technologies, a Liberty Rose Studios LLC production.*

## What is different from Blood

Additive only. Nothing upstream was removed, renamed in place, or changed in behavior. Existing Blood code runs as-is.

- **`std.SecureSet<T>`** — a set built on the keyed `SecureMap`, with set algebra (`union`, `intersection`, `difference`, `is_subset`, `is_disjoint`). Upstream shipped a secure map but no secure set; its docs told users to fake one. Now there is one. *(std/map/secure_set.blood)*
- **A flooding-attack tripwire test** — a key type engineered so every element collides, run through the secure set at volume, asserting exact correctness. It exists so a future rebase onto upstream breaks loudly instead of silently. *(std/map/secure_set_tests.blood)*
- **`pkg/sodium`** — a first bridge slice to libsodium, the audited native library: Argon2id password hashing (`crypto_pwhash_str` / verify, plus the raw form), following upstream's own FFI package pattern and known-answer tested against the C library itself. Where a bridge like this exists, secrets work belongs in audited code, not in a young language's homemade crypto. The bindings themselves are unaudited; the library is the audited component. *(pkg/sodium/)*

Verified with upstream's own test suite: **112/112 tests pass** (103 upstream baseline + 9 added), run offline in a sandbox.

## What is NOT different

The language. The compiler. Blood's own cryptography and TLS, which remain exactly as upstream ships them — unaudited, and described plainly in [SECURITY-PAGE.md](SECURITY-PAGE.md). The ownership checker's known gaps are upstream's to close; Ivee does not claim otherwise.

## The one rule

Run it in a sandbox. Put no real secrets in it — neither this edition nor upstream. Ivee makes the toolbox a little safer; it does not make a 0.0.x language audited, and it never claims to.

## License

MIT, like upstream. Blood's copyright and license text ride along in [LICENSE](LICENSE), as the license requires; the Ivee additions carry their own copyright line beside it. Anyone may fork this edition the same way — that is what the license is for.

## Credit

Blood was designed and built by Anomaly. Ivee would not exist without it, and says so on the cover.
