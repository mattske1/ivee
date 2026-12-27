# Security, in plain language

This is a fork of Blood (MIT, © Anomaly) with a different name and a
different posture. The language is the same. What follows is what we
changed, what we did not change, and what you should and should not
trust — without the engineering dialect.

## The one rule

**Do not trust this language with real secrets yet — not the original,
not this fork.** It is weeks old, it changes without warning, and parts
of it have never been independently audited. Run it in a sandbox.
Experiment. Learn what it can do. Do not put passwords, keys, money, or
other people's data in it.

## What we changed

- **A secure set (`std.SecureSet`).** The original ships a
  tamper-resistant map but no set; its own manual told users to fake one.
  We built the real thing, plus the usual set operations (union,
  intersection, difference), with tests — including a test that floods
  it with deliberately colliding entries to prove it stays correct.
- **A bridge to libsodium (`pkg/sodium`).** Password hashing now has a
  route to libsodium, a specialist library that has survived a decade
  of real audits, instead of the language's homemade, unaudited crypto.
  The bridge is checked against the native library's own answers.
- **This page.** The original's security facts are scattered across
  three documents written for engineers. Here they are in one place.

## What we did not change

- The language itself: grammar, behavior, existing programs. Everything
  written for the original runs here unchanged.
- The homemade cryptography and the TLS stack. They are still in the
  tree, still unaudited, and still not to be used for anything real.
  Where an audited alternative exists (password hashing), we built the
  bridge and said so. Where it doesn't, we say that too.
- The compiler's known gaps. The ownership checker still accepts some
  programs it shouldn't. Closing that is months of work we have not done
  and do not claim to have done.

## What to use, what to avoid

| Job | Use | Avoid |
|---|---|---|
| Storing untrusted keys | `std.SecureMap`, `std.SecureSet` | `std.Map`, `std.Set` (fast, but floodable) |
| Password hashing | `pkg/sodium` (libsodium Argon2id) | `std.crypto` password functions (unaudited) |
| Encryption, signatures | Nothing in this language, yet | `std.crypto` (unaudited) |
| Network TLS | Terminate it in front (Caddy, nginx, a cloud load balancer) | `pkg/tls` (unaudited, no revocation checks) |
| Everything else | Sandbox it, expect breakage | Production |

## The honest summary

Same language. Plainer warnings. A few missing safe tools, added and
tested. Nothing here is "safe for secrets" — but now the safe paths are
marked, the dangerous ones are labeled, and the one job that could be
handed to audited code has been.
