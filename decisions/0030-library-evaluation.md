# 0030. Evaluate cryptographic libraries in the core repository during phase 1

* Status: Accepted
* Date: 2026-12-02
* Amends: [0005](0005-repository-structure.md)

## Context

Decision [0004](0004-proven-implementations.md) builds Core on existing implementations, chosen after an evaluation in phase 1. Decision 0005 creates the `core` repository in phase 2. The evaluation code has to be kept and reviewed like any other code.

Published advisories for candidate Rust crates in 2026 show why the choice needs evidence:

| Crate | Advisories in 2026 | Example |
| --- | --- | --- |
| `ml-dsa` | 3 | [GHSA-5x2r-hc65-25f9](https://github.com/advisories/GHSA-5x2r-hc65-25f9), repeated hint indices accepted |
| `libcrux-ml-dsa` | 3 | [GHSA-cp57-fq8g-qh6v](https://github.com/advisories/GHSA-cp57-fq8g-qh6v), wrong norm check during verification |
| `libcrux-sha3` | 1 | [GHSA-q29p-9pfr-j652](https://github.com/advisories/GHSA-q29p-9pfr-j652), wrong SHAKE output |
| `fips204` | 0 | None published |

## Decision

* The private repository `Quansium/core` is created in phase 1. Until phase 2 it holds only the evaluation.
* Candidates are evaluated for each algorithm of decisions [0023](0023-composite-signature.md) to [0027](0027-recovery-parameters.md):

| Algorithm | Candidates |
| --- | --- |
| ML-DSA-65 | `ml-dsa`, `fips204`, `libcrux-ml-dsa` |
| SLH-DSA-SHA2-192s | `slh-dsa`, `fips205` |
| ML-KEM-768 | `ml-kem`, `fips203`, `libcrux-ml-kem` |
| ECDSA P-256 | `p256` |
| SHA-2, HKDF, Argon2id, AES-256-GCM | RustCrypto crates `sha2`, `hkdf`, `argon2`, `aes-gcm` |

* Each candidate is assessed for:
  * results on NIST ACVP vectors, Wycheproof vectors and the vectors of RFC 10073
  * agreement with the other candidates on random and malformed input
  * absence of panics on malformed input
  * timing behavior of secret operations, measured statistically on native targets and in WebAssembly
  * speed and size in WebAssembly in browsers
  * maintenance, advisories and the handling of reports
  * license, use of `unsafe` code, audits and formal verification
* The selection is recorded in a separate decision.

## Consequences

* The table of decision 0005 changes: `core` is created in phase 1.
* The selection rests on recorded measurements that can be repeated.
* The evaluation also measures the time to unlock the vault and to sign with SLH-DSA.

## References

* [Decision 0004](0004-proven-implementations.md)
* [GitHub Advisory Database](https://github.com/advisories)
* [NIST ACVP](https://github.com/usnistgov/ACVP-Server)
* [Wycheproof](https://github.com/C2SP/wycheproof)
