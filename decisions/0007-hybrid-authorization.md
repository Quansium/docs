# 0007. Require hybrid account authorization

* Status: Accepted, amended by [0011](0011-recovery.md)
* Date: 2026-12-01

## Context

Classical signatures are vulnerable to a sufficiently large quantum computer. Post-quantum signatures and their implementations have received less scrutiny.

European guidance favors combining both:

* BSI TR-02102-1, version 2026-01, section 5.3.4, recommends quantum-safe signatures only in combination with a classical signature. The combination should stay secure as long as one scheme is secure, and keys for hybrid signatures should not be used elsewhere. Hash-based signatures may in principle be used alone.
* The same section recommends ML-DSA-65 and ML-DSA-87 in the hedged variant. ML-DSA-44 is not listed. For SLH-DSA it recommends the hedged variant with all parameter sets in NIST categories 3 and 5.
* ANSSI, in its position paper of 21 December 2023, requires hybridization in evaluated end products with post-quantum protection, except where that protection relies only on hash-based signatures.

## Decision

A Quansium account authorizes an operation only when a classical signature and an ML-DSA signature over the same operation are both valid.

This rule also covers changes of keys, validators and recovery settings. No path may authorize an operation with a classical signature alone.

## Consequences

* An EOA delegated through EIP-7702 does not meet this requirement, because its secp256k1 key keeps full control of the account. Quansium accounts are contract accounts.
* Existing EOA keys are not reused as the classical component.
* The bundler pays for gas with a classical key. Compromise of that key must not affect account assets.
* Recovery must be designed without a classical fallback.
* Signatures and public keys are larger. The cost must be measured before formats are frozen.

## Open questions

* Classical scheme: secp256k1 or P-256.
* ML-DSA parameter set. BSI guidance points to ML-DSA-65 or higher, at a higher on-chain cost than ML-DSA-44.
* Role of SLH-DSA, for example in recovery.

## References

* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
* [ANSSI views on the post-quantum cryptography transition, 2023 follow up](https://messervices.cyber.gouv.fr/guides/en-follow-position-paper-post-quantum-cryptography)
* [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
* [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)
