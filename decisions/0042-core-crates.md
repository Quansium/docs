# 0042. Split Core into a verification crate and a signing crate

* Status: Accepted, amended by [0086](0086-verify-plain-signatures-in-the-api.md)
* Date: 2026-12-03

## Context

CORE-016 requires that verification is usable without access to secret key interfaces. The Developer API verifies signatures and reads key state, and API-101 forbids that it handles private keys. Applications of developers often only verify.

Cargo unifies the features of a crate across a build: if any dependency enables a feature, every user of the crate in that build gets it, as described in [feature unification](https://doc.rust-lang.org/cargo/reference/features.html#feature-unification). A feature that gates secret interfaces can therefore be enabled without the knowledge of the crate that depends on it.

## Decision

Core consists of these crates in the `core` repository:

| Crate | Content | Secrets |
| --- | --- | --- |
| `quansium-verify` | Chains, encodings and formats of the specifications, verification of composite and SLH-DSA signatures, key commitments, addresses and event topics | None. No secret types and no randomness. |
| `quansium-core` | Key derivation, phrases, vault, sessions and signing. Depends on `quansium-verify`. | Master secret, recovery secret and private keys |
| `quansium-wasm` | Exports for WebAssembly, used only by the TypeScript package | Passes secrets entered by the user to `quansium-core` |

* `quansium-verify` does not depend on `quansium-core`.
* The Developer API depends only on `quansium-verify`.
* The Rust SDK consists of `quansium-verify` and `quansium-core`. `quansium-wasm` is not published on its own.

## Consequences

* A build that depends only on `quansium-verify` cannot contain the secret interfaces of Core, which supports CORE-016 and API-101.
* Public formats are defined once, in `quansium-verify`, and signing uses the same encodings as verification.
* The two crates are released together with the same version. Publication is set later in phase 1.
* Code for verification of the specifications is reviewed apart from code that handles secrets.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| One crate with a feature for signing | Feature unification can enable the secret interfaces silently, so CORE-016 would rely on convention |
| One crate for each algorithm | More crates to release without a gain in separation of secrets |

## References

* [Cargo features](https://doc.rust-lang.org/cargo/reference/features.html)
* [Decision 0012](0012-sdk-languages.md)
* [Decision 0017](0017-api-first-release.md)
