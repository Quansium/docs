# 0031. Use fips204, fips205 and fips203 for post-quantum algorithms in Core

* Status: Accepted
* Date: 2026-12-02

## Context

Decision [0004](0004-proven-implementations.md) builds Core on existing implementations and leaves open which ones. Decision [0030](0030-library-evaluation.md) set the candidates and the criteria. The [library evaluation](../research/library-evaluation.md) recorded the results.

* All candidates pass the NIST ACVP, Wycheproof and RFC 10073 vectors. With an expanded ML-DSA-65 private key whose coefficients are out of range, `fips204` rejects the key, `ml-dsa` panics and `libcrux-ml-dsa` signs.
* `fips204`, `fips205` and `fips203` contain no `unsafe` code and have no published advisories. `ml-dsa` had three advisories in 2026, among them a timing side channel. The libcrux crates and their SHA-3 dependency had five advisories of high severity since December 2025, and a study reports bugs that their formal verification did not prevent.
* The libcrux crates are the fastest. In Chromium, `libcrux-ml-dsa` signs in 0.40 ms and `fips204` in 0.58 ms.
* SLH-DSA-SHA2-192s signing takes 1.0 s with `slh-dsa` and 2.0 s with `fips205` in Chromium. `slh-dsa` is a release candidate.
* Decision [0029](0029-hybrid-key-encapsulation.md) defers the construction and the libraries of hybrid encryption to phase 5.

## Decision

Core uses these crates at exactly these versions:

| Algorithm | Crate | Version |
| --- | --- | --- |
| ML-DSA-65 | `fips204` | 0.5.0 |
| SLH-DSA-SHA2-192s | `fips205` | 0.5.0 |
| ML-KEM-768 | `fips203` | 0.5.0, until the selection at the start of phase 5 |
| ECDSA P-256 | `p256` | 0.14.0 |
| SHA-2 and HKDF | `sha2`, `hkdf` | 0.11.3, 0.13.0 |
| Argon2id | `argon2` | 0.6.0 |
| AES-256-GCM | `aes-gcm` | 0.11.1 |

* The candidates that were not selected stay in the tests of Core as independent implementations for CORE-303.
* An update of a selected crate passes the vectors and the differential tests before it is merged.
* ML-KEM-768 is selected again at the start of phase 5, together with the construction of decision 0029.

## Consequences

* Signing with ML-DSA-65 takes about 0.6 ms in a browser and the three post-quantum modules together are about 108 kB with gzip, far below the proposed targets of the Core requirements.
* The three post-quantum crates come from one maintainer. If maintenance stops, all three are affected. The tested alternatives allow a replacement behind the backend interface of CORE-107.
* `fips204` stops signing after 814 attempts, while the list of potential updates of FIPS 204 from 31 July 2026 sets the minimum to 821. Signing with a valid key then fails with a probability of about 2^-254 instead of 2^-256 and returns an error.
* `p256` needs an explicitly selected randomness source in browsers, as required by CORE-104.
* No selected crate has an independent audit.
* The timing tests of the evaluation are repeated on a dedicated machine before Core is released.

## Open questions

* Whether the project asks the maintainer of `fips204` to raise the limit of signing attempts to 821, and how Core handles the error until then.
* Whether the independent audit required before mainnet covers the selected crates or only their use in Core.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| `ml-dsa` | Five times slower signing in browsers, three advisories in 2026 and a panic on an invalid expanded private key |
| `libcrux-ml-dsa` | Advisories of high severity, version 0.0, the largest module, and it signs with an invalid expanded private key. Its higher speed is not needed for the targets. |
| `slh-dsa` | Almost twice as fast, but a release candidate whose last release is from April 2026. Recovery signing is rare and offline, as set in decision [0027](0027-recovery-parameters.md). |
| `ml-kem` | Almost twice as slow as `fips203` in browsers. The final selection follows in phase 5. |
| `libcrux-ml-kem` | Timing results of its portable implementation were not reproducible on the test machine. The final selection follows in phase 5. |

## References

* [Library evaluation](../research/library-evaluation.md)
* [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [FIPS 204 potential updates](https://csrc.nist.gov/files/pubs/fips/204/final/docs/fips-204-potential-updates.xlsx)
* [GitHub Advisory Database](https://github.com/advisories)
* [fips204](https://github.com/integritychain/fips204), [fips205](https://github.com/integritychain/fips205), [fips203](https://github.com/integritychain/fips203)
