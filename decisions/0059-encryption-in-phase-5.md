# 0059. Add encryption to Core together with the privacy module

* Status: Accepted
* Date: 2026-12-04
* Amends: [0014](0014-privacy-model.md)

## Context

The decisions on encryption in Core do not agree on its timing:

* [Decision 0014](0014-privacy-model.md) states as a consequence that Core includes the key types needed for private addresses from phase 2.
* [Decision 0029](0029-hybrid-key-encapsulation.md) decides the exact construction of hybrid encryption, its formats and libraries at the start of phase 5, because standards for hybrid key encapsulation are still changing.
* [Decision 0031](0031-cryptographic-libraries.md) selects the library for ML-KEM-768 again at the start of phase 5.
* The [Core design](../architecture/core.md) contains no interface for encryption.

CORE-003 and CORE-005 require ML-KEM and a hybrid key encapsulation in Core, and PRV-109 requires the key types of private addresses. The first user of these functions is the privacy module of phase 5.

## Decision

* Core in phase 2 has no interface for encryption and does not depend on a crate for ML-KEM.
* ML-KEM-768, ECDH on P-256, the combiner of decision 0029, the key types of private addresses and their purposes of derivation are added at the start of phase 5, together with the privacy module.
* CORE-003, CORE-005 and PRV-109 are met with that release.

## Consequences

* Core publishes no interface for encryption whose construction is not decided yet.
* Phases 2 to 4 ship fewer dependencies in the extension, which reduces the exposure of THR-204.
* The first release of the wallet has no encryption.
* The measurements of ML-KEM candidates in the [library evaluation](../research/library-evaluation.md) remain the starting point for the selection in phase 5.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| ML-KEM-768 alone in phase 2, without the hybrid construction | Its interface would probably change in phase 5 |
| Decide the hybrid construction now | Against the reason of decision 0029, because the standards are still changing |

## References

* [Decision 0014](0014-privacy-model.md)
* [Decision 0029](0029-hybrid-key-encapsulation.md)
* [Decision 0031](0031-cryptographic-libraries.md)
