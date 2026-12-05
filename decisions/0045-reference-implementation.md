# 0045. Check the formats of Core with a reference implementation in Python

* Status: Accepted
* Date: 2026-12-03

## Context

CORE-303 requires that outputs of Core are compared with at least one independent implementation. The candidates of the [library evaluation](../research/library-evaluation.md) that were not selected stay in the tests of Core, as set in [decision 0031](0031-cryptographic-libraries.md). They check the primitives, but not the formats of the [specifications](../specs/README.md).

* The formats are code of the project: signature contexts, encodings of operations and messages, the signature field, the expanded ML-DSA-65 key, key commitments, addresses, key events, key derivation, phrases, the vault and recovery requests.
* Test vectors that Core produces reproduce any error in this code. The contracts and the TypeScript package would then be tested against the same error.
* A second implementation in TypeScript would come from the same ecosystem as the wrapper of the SDK, and its code could be confused with that of the package.

## Decision

* The `core` repository contains a reference implementation in Python in `core/reference`. It is written from the specifications and covers every format they define.
* Its primitives come from other libraries than those of Core:

| Primitive | Library |
| --- | --- |
| SHA-256, SHA-512, SHAKE256 | `hashlib` of the Python standard library |
| Keccak-256 | `pycryptodome` |
| HKDF-SHA-512, ECDSA P-256, AES-256-GCM | `cryptography` |
| Argon2id | `argon2-cffi` |
| ML-DSA-65 and SLH-DSA-SHA2-192s key generation from seeds, verification | Implementations in pure Python, selected and pinned when the reference implementation is written |

* Core produces the test vectors, and the reference implementation checks each of them. For deterministic steps it computes the same output. For signatures it verifies the signature.
* Vectors are produced with fixed inputs in place of random values, through code of the tests that is not part of the public interface, as required by CORE-204.
* The reference implementation runs in continuous integration with a pinned version of Python and packages pinned by hash. It is not part of any release.

## Consequences

* An error in the formats of Core is found unless both implementations follow the same misreading of a specification. Writing the reference from the specifications alone reduces that risk, and a disagreement shows where a specification is unclear.
* Every change of a format changes the specification, Core and the reference implementation together.
* The tests of the contracts and of the TypeScript package use the same vectors.
* The project maintains a second implementation of its formats. It handles only test inputs, so its timing and memory behavior do not matter.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Implementation in TypeScript | Same ecosystem as the wrapper of the SDK, easy to confuse with the package |
| Only the crates that were not selected in decision 0031 | They check the primitives, but not the formats of the project |

## References

* [Decision 0031](0031-cryptographic-libraries.md)
* [Specifications](../specs/README.md)
* [Library evaluation](../research/library-evaluation.md)
