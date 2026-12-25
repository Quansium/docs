# Core and SDK requirements

Core provides cryptographic operations, key management and formats. The SDK exposes Core to Rust and TypeScript applications.

## Functional

| ID | Requirement |
| --- | --- |
| CORE-001 | Core MUST generate keys, sign and verify with ML-DSA as defined in FIPS 204, in the hedged variant. |
| CORE-002 | Core MUST generate keys, sign and verify with SLH-DSA as defined in FIPS 205, in the hedged variant. |
| CORE-003 | Core MUST support ML-KEM key generation, encapsulation and decapsulation as defined in FIPS 203. |
| CORE-004 | Core MUST provide a hybrid signature that is valid only when the classical and the ML-DSA component are both valid for the same message. |
| CORE-005 | Core MUST provide a hybrid key encapsulation that remains confidential as long as one of its components is secure. |
| CORE-006 | Account signing interfaces MUST NOT produce or accept a signature with a missing component. |
| CORE-007 | Every signature MUST be bound to its purpose, chain and account through domain separation. |
| CORE-008 | Core MUST derive account keys deterministically from a master secret with at least 256 bits of entropy. |
| CORE-009 | Derivation MUST rely on symmetric primitives only, with a separate domain for each algorithm, purpose and account. |
| CORE-010 | Core MUST support a backup phrase that encodes the master secret and detects transcription errors. |
| CORE-011 | Core MUST provide an authenticated, versioned format for encrypted key storage that uses a memory-hard key derivation function. |
| CORE-012 | Core MUST generate recovery keys from entropy that is independent of the master secret. |
| CORE-013 | All formats MUST be canonical, versioned and identify their algorithms. |
| CORE-014 | Parsers MUST reject unknown versions, invalid lengths, trailing data and encodings that are not canonical. |
| CORE-015 | New algorithms MUST be addable without changing the meaning of existing identifiers. |
| CORE-016 | Verification MUST be usable without access to secret key interfaces. |
| CORE-017 | Production keys MUST use parameter sets of at least NIST category 3, as set in [decision 0020](../decisions/0020-security-level.md). |
| CORE-018 | Signed content MUST NOT consist only of an externally supplied 256 bit digest, unless a decision record documents the resulting security level. |
| CORE-019 | Account signatures MUST be composite signatures `id-MLDSA65-ECDSA-P256-SHA512` as defined in RFC 10073, as set in [decision 0023](../decisions/0023-composite-signature.md). |
| CORE-020 | Account keys MUST be derived with HKDF-SHA-512 and a distinct `info` value for each key, as set in [decision 0024](../decisions/0024-key-derivation.md). |
| CORE-021 | The backup phrase MUST use the 25 word format of [decision 0025](../decisions/0025-backup-phrase.md). Phrases in other formats MUST be rejected. |
| CORE-022 | The vault MUST use Argon2id and AES-256-GCM with at least the parameters of [decision 0026](../decisions/0026-key-vault.md). |
| CORE-023 | Recovery keys MUST use SLH-DSA-SHA2-192s, as set in [decision 0027](../decisions/0027-recovery-parameters.md). |

## Security

| ID | Requirement |
| --- | --- |
| CORE-101 | Project code MUST NOT implement ML-DSA, SLH-DSA or ML-KEM operations on secret data, as set in [decision 0004](../decisions/0004-proven-implementations.md). |
| CORE-102 | Secret types MUST erase their memory when released and MUST NOT be printable or implicitly copyable. |
| CORE-103 | The executed instructions and the memory accesses of project code MUST NOT depend on secret values. Differences of the measured time MUST stay within the limits of [decision 0084](../decisions/0084-limits-for-timing-differences.md). |
| CORE-104 | Randomness MUST come from the operating system or browser cryptographic source. Failure MUST abort the operation. |
| CORE-105 | Untrusted input MUST NOT cause a panic, unbounded allocation or undefined behavior. |
| CORE-106 | Project code MUST NOT use `unsafe`, except at documented foreign function boundaries. |
| CORE-107 | Cryptographic backends MUST be replaceable without changing public formats. |
| CORE-108 | Errors MUST NOT reveal secret data. |
| CORE-109 | Signing MUST verify the produced signature before releasing it. |

WebAssembly has limits on memory erasure and timing control. These limits are documented in the threat model.

## SDK

| ID | Requirement |
| --- | --- |
| CORE-201 | The SDK MUST be available for Rust and TypeScript. |
| CORE-202 | The TypeScript SDK MUST run in supported browsers and in maintained Node.js releases. |
| CORE-203 | Results for the same input MUST be identical in both languages. |
| CORE-204 | Secure behavior MUST be the default. Unsafe options MUST NOT be reachable through the standard interface. |
| CORE-205 | Every public function MUST be documented, including its security conditions and errors. |
| CORE-206 | The SDK MUST define Elysium chains 99901 and 99801 explicitly. |

## Verification

| ID | Requirement |
| --- | --- |
| CORE-301 | Algorithms MUST pass the NIST ACVP vectors for the supported parameter sets. |
| CORE-302 | Algorithms MUST pass the applicable Wycheproof vectors. |
| CORE-303 | Outputs MUST be compared with at least one independent implementation. |
| CORE-304 | Every parser of untrusted input MUST be fuzz tested. |
| CORE-305 | Tests MUST run natively and in real browser engines. |
| CORE-306 | Timing behavior of secret operations MUST be tested statistically on native targets and in WebAssembly. |

## Success criteria

| Criterion | Target |
| --- | --- |
| Hybrid signing of a user operation in a browser on the reference device, 95th percentile | 25 ms |
| Hybrid verification of a user operation in a browser on the reference device, 95th percentile | 5 ms |
| WebAssembly size with signing and verification, compressed with gzip | 250 kB |
| Line coverage of project code | 95 percent |
| Known high or critical findings at release | 0 |

The reference device is the timing computer of [decision 0076](../decisions/0076-timing-on-desktop.md), a desktop computer with an AMD Ryzen 5 5500. The targets were set on 8 December 2026 from the first measurements in Chromium, Firefox and WebKit. They are about three times the slowest result, so that they show a regression, and replace the proposed values of 100 ms, 50 ms and 500 kB.

## Out of scope

* Own implementations of standardized primitives on secret data
* FN-DSA and other algorithms without a published standard
* SDK languages other than Rust and TypeScript
* Hardware wallets and hardware security modules
* Threshold signatures
* Changes to Elysium consensus
