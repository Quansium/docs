# Library evaluation

* Date: 2026-12-02
* Source code and raw results: `Quansium/core`, directory `evaluation`

## Summary

* Eight candidate crates for ML-DSA-65, SLH-DSA-SHA2-192s and ML-KEM-768 were evaluated against the criteria of [decision 0030](../decisions/0030-library-evaluation.md), together with the single candidates for ECDSA P-256, SHA-2, HKDF, Argon2id and AES-256-GCM.
* All candidates pass all NIST ACVP vectors, the vectors of RFC 10073 and the Wycheproof vectors, with one exception for expanded ML-DSA private keys, which Quansium does not import.
* No candidate panicked on random or malformed input. The only disagreement concerns expanded ML-KEM private keys and is allowed by FIPS 203.
* `fips204` and `fips203` are the only candidates that reject the malformed expanded private keys of the tests. `fips204`, `fips205` and `fips203` contain no `unsafe` code and have no published advisories. In Chromium they sign with ML-DSA-65 in 0.58 ms and with SLH-DSA-SHA2-192s in 2.0 s.
* `fips204` and `libcrux-ml-dsa` stop signing after 814 attempts. The list of potential updates of FIPS 204 raises the minimum to 821.
* Timing results of the portable `libcrux-ml-kem` and of AES-256-GCM were not reproducible on the test machine. The timing tests have to be repeated on a dedicated machine.

## Method

* Every candidate is wrapped in an adapter with a common interface per algorithm, so that every test runs unchanged against every candidate.
* Vectors come from NIST ACVP, Wycheproof and the repository of RFC 10073 at pinned commits and are checked by SHA-256 before use.
* Differential tests send the same inputs to all candidates of an algorithm: 300 ML-DSA-65 keys, 500 ML-KEM-768 keys and 6 SLH-DSA-SHA2-192s keys with valid, altered and random keys, signatures, ciphertexts and messages. Inputs come from SHA-512 in counter mode, so every run is identical.
* Timing tests follow dudect: two classes of inputs in random interleaved order, Welch's t-test on the full sample and on samples cropped at five percentiles, with a threshold of 4.5. Inputs are copied into fixed buffers before each measurement, and control tests without a secret difference run alongside.
* Speed is the median of repeated calls natively, in WebAssembly in Node.js 24 and in Chromium 156. ML-DSA signing uses 256 different messages, because the number of attempts depends on the message.
* Each candidate is built as its own WebAssembly module with `opt-level = 3`, link-time optimization and `panic = "abort"`.
* Source code was searched for `unsafe` and for the bound of the ML-DSA signing loop. Advisories were taken from the GitHub Advisory Database and release data from crates.io on 2 December 2026.

All measurements ran on one machine with an AMD Ryzen 5 5500. Native runs took place in a WSL2 virtual machine, Chromium ran on the Windows 11 host.

## Results

### Correctness

| Vector | `ml-dsa` | `fips204` | `libcrux-ml-dsa` |
| --- | --- | --- | --- |
| Wycheproof ML-DSA-65 signing with an expanded private key whose coefficients are out of range, tcId 56 and 57 | Panics | Rejects | Signs |

All other vectors pass for all candidates. Quansium stores ML-DSA private keys as seeds, as set in [decision 0024](../decisions/0024-key-derivation.md), so expanded private keys are not imported.

### Differential tests

When a flipped bit gives a coefficient of at least q in an expanded ML-KEM private key, `fips203` rejects the key, while `ml-kem` and `libcrux-ml-kem` accept it. FIPS 203 decodes such a coefficient modulo q and requires only the hash check of the encapsulation key, so both behaviors meet the standard. This occurred in 10 of 500 cases. All other results agree.

### FIPS 204 errata

The [list of potential updates](https://csrc.nist.gov/files/pubs/fips/204/final/docs/fips-204-potential-updates.xlsx) of FIPS 204, last updated on 31 July 2026, raises the minimum limit of signing attempts in Table 3 from 814 to 821. Its other entries correct wording and notation and do not change results.

| Candidate | Limit of signing attempts for ML-DSA-65 |
| --- | --- |
| `ml-dsa` | 13,107, the end of the 16 bit nonce range |
| `fips204` | 814 |
| `libcrux-ml-dsa` | 814 |

With 814 attempts, signing with a valid key fails with a probability of about 2^-254 instead of about 2^-256. A failure returns an error and does not produce an invalid signature.

### Timing

| Test | Result |
| --- | --- |
| `ml-kem`, `fips203`, `p256` and all controls | Below 4.5 in all native runs with one million samples |
| Portable `libcrux-ml-kem`, fixed or random secret vector | From 2.4 to 46 in repeated native runs, 20.9 and 2.4 in two WebAssembly runs |
| AES-256-GCM, wrong first or last tag byte | From 0.7 to 23 in repeated runs, control below 2 |

The values above 4.5 are not reproducible between runs of the same test, so they cannot be attributed to the code on this machine. ML-DSA and SLH-DSA signing are not tested this way, because the number of ML-DSA signing attempts depends on the key and the message by design and SLH-DSA signing is too slow for the required number of samples.

### Speed

Medians in microseconds.

| Operation | Candidate | Native | Node.js | Chromium |
| --- | --- | --- | --- | --- |
| ML-DSA-65 signing | `ml-dsa` | 950 | 2,764 | 2,910 |
| | `fips204` | 416 | 565 | 575 |
| | `libcrux-ml-dsa` | 108 | 397 | 400 |
| ML-DSA-65 verification | `ml-dsa` | 200 | 586 | 608 |
| | `fips204` | 130 | 181 | 173 |
| | `libcrux-ml-dsa` | 52 | 125 | 122 |
| ML-KEM-768 decapsulation | `ml-kem` | 100 | 172 | 173 |
| | `fips203` | 59 | 91 | 92 |
| | `libcrux-ml-kem` | 19 | 62 | 63 |
| SLH-DSA-SHA2-192s signing | `slh-dsa` | 291,868 | 1,081,025 | 1,042,620 |
| | `fips205` | 538,513 | 2,078,137 | 1,989,425 |
| Argon2id, 64 MiB, 3 passes, 4 lanes | `argon2` | 115,520 | 144,704 | 147,895 |
| ECDSA P-256 signing | `p256` | 445 | Not built | Not built |

Native values of the libcrux crates use AVX2. With the portable implementation, which is the one used in WebAssembly, libcrux signs with ML-DSA-65 in 316 microseconds and decapsulates with ML-KEM-768 in 34 microseconds. All Chromium values are within 10 percent of the Node.js values.

### WebAssembly size

| Module | Bytes with gzip |
| --- | --- |
| `ml-dsa` | 29,986 |
| `fips204` | 44,291 |
| `libcrux-ml-dsa` | 74,976 |
| `slh-dsa` | 25,911 |
| `fips205` | 37,828 |
| `ml-kem` | 17,891 |
| `fips203` | 25,497 |
| `libcrux-ml-kem` | 50,955 |
| `sha2`, `hkdf`, `argon2`, `aes-gcm` | 13,758 |

`p256` 0.14 does not build for `wasm32-unknown-unknown` with its default features, because `ecdsa` enables `rfc6979`, which enables `crypto-bigint` with `getrandom`. A randomness source for browsers has to be selected explicitly.

### Maintenance and code

| Crate | Version | Last release | Lines of Rust | `unsafe` | Advisories | Assurance stated by the project |
| --- | --- | --- | --- | --- | --- | --- |
| `ml-dsa` | 0.1.2 | 2026-10-31 | 2,906 | None | 3 in 2026, all fixed before 0.1.0 | Never independently audited |
| `fips204` | 0.5.0 | 2026-10-23 | 1,967 | Denied by lint | None | Constant time within one attempt, checked by review and dudect |
| `libcrux-ml-dsa` | 0.0.12 | 2026-11-19 | 11,041 | 35 lines, AVX2 code | 4 of high severity since December 2025, all fixed in 0.0.9 | Arithmetic and serialization formally verified with hax and F* |
| `slh-dsa` | 0.2.0-rc.5 | 2026-04-28 | 2,998 | None | None | Never independently audited |
| `fips205` | 0.5.0 | 2026-10-23 | 1,796 | Denied by lint | None | Constant time, checked by review and dudect |
| `ml-kem` | 0.3.4 | 2026-10-31 | 1,796 | None | None | Never independently audited |
| `fips203` | 0.5.0 | 2026-10-23 | 1,195 | Denied by lint | None | Constant time, checked by review, dudect and cycle counts on an embedded target |
| `libcrux-ml-kem` | 0.0.12 | 2026-11-19 | 17,330 | 50 lines, AVX2 code and backend selection | 1 of high severity in 2025, fixed | Arithmetic and serialization formally verified with hax and F* |

Lines of Rust count non-empty lines without comments in `src`. `fips204`, `fips205` and `fips203` come from one maintainer, [integritychain](https://github.com/integritychain), with five contributors to each repository. The RustCrypto crates come from the [RustCrypto](https://github.com/RustCrypto) organization, the libcrux crates from [libcrux](https://github.com/celabshq/libcrux). The dependency `libcrux-sha3` had one more advisory of high severity in 2026.

[Verification Theatre](https://eprint.iacr.org/2026/192), last revised on 25 June 2026, reports thirteen bugs in libcrux and hpke-rs that formal verification did not prevent, four of them in verified specification and proof code. The [findings on libcrux ML-DSA](https://symbolic.software/blog/2026-02-17-cryspen-mldsa/) include a norm check during verification that never triggered and an error in hint decoding. Both were fixed in pull requests merged on 4 March 2026. A third finding is a wrong specification of a multiplication, which makes proofs of the AVX2 code unsound without changing the code.

## Consequences

* `fips204`, `fips205` and `fips203` meet the criteria of decision 0030 with the fewest findings. They are slower than libcrux, and `fips205` is slower than `slh-dsa`, but their durations in browsers are far below the proposed targets of the [Core requirements](../requirements/core.md).
* Core has to select a randomness source for `p256` in browsers, in line with CORE-104.
* The timing tests have to be repeated on a dedicated machine with a pinned core and a fixed frequency before Core is released.

## Limits of these results

* Native timing ran in a virtual machine that also ran other work. Results above the threshold could not be reproduced and do not rule out small secret-dependent differences.
* The timing tests choose the input by its class directly before the measurement. Tests of Core with this design gave values that came from the tests, as described in [decision 0077](../decisions/0077-timing-values-without-a-cause-in-the-code.md). These tests have to be corrected before they are repeated.
* The Chromium page was not visible during the run, which can lower its priority. Firefox and Safari were not measured.
* No candidate has an independent audit. The constant-time claims of the maintainers and the formal verification of libcrux were not checked beyond the tests described here.
* Advisories and release data reflect 2 December 2026.
