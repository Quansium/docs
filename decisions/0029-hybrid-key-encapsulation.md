# 0029. Combine ML-KEM-768 with ECDH on P-256 for encryption

* Status: Accepted
* Date: 2026-12-02

## Context

Decision [0014](0014-privacy-model.md) protects private data with ML-KEM from the first release of the privacy features, which follow in phase 5. CORE-005 requires a hybrid key encapsulation that stays confidential as long as one component is secure.

BSI TR-02102-1, version 2026-01, Section 2.2, recommends hybrid key agreement and names CatKDF and KeyCombine as combiners. [X-Wing](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/) combines ML-KEM-768 with X25519, but in December 2026 it is an individual Internet-Draft.

## Decision

* Hybrid encryption combines ML-KEM-768 with ECDH on P-256, the curve of decision [0023](0023-composite-signature.md).
* The shared secrets are combined by a combiner recommended by BSI or by a standardized hybrid KEM with the same property. The combiner includes the ciphertexts and the public keys.
* Keys for encryption are derived under their own purposes, as set in decision [0024](0024-key-derivation.md).
* The exact construction, formats and libraries are decided at the start of phase 5.

## Consequences

* Core needs only one classical curve.
* Phase 5 can adopt a hybrid KEM that is standardized by then.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| X-Wing now | Not a standard yet and uses a second curve |
| Full construction now | Standards for hybrid KEMs are still changing and the feature is not needed before phase 5 |

## References

* [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)
* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
* [X-Wing Internet-Draft](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/)
