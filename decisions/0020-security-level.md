# 0020. Require NIST security category 3

* Status: Accepted
* Date: 2026-12-01

## Context

BSI TR-02102-1, version 2026-01, recommends ML-DSA and SLH-DSA parameter sets of NIST categories 3 and 5 only, and ML-KEM-768 and ML-KEM-1024. Higher categories increase the size of signatures and the cost of verification.

## Decision

Post-quantum components use parameter sets of at least category 3:

| Algorithm | Minimum |
| --- | --- |
| ML-DSA | ML-DSA-65 |
| ML-KEM | ML-KEM-768 |
| SLH-DSA | 192 bit sets |

Parameter sets below category 3 are not used for production keys.

## Consequences

* Verification of ML-DSA-44 is measured for comparison only.
* Platform limits remain. FIPS 204, section 5.4, notes that the digest to be signed needs at least twice the length of the target collision strength. Operation hashes on the EVM have 256 bits, so their collision resistance corresponds to category 2. The same section requires an approved hash function when content is hashed by the application. Keccak-256, which is used for operation hashes, is not one. Formats are therefore designed so that the ML-DSA signature commits to the operation itself or to a longer digest from an approved function, where the cost allows it.
* EVM addresses have 160 bits. An attacker who controls both inputs can find a collision between two addresses with about 2^80 classical operations. This cannot be changed by an account.

## References

* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
* [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
* [EIP-3607, address collisions](https://eips.ethereum.org/EIPS/eip-3607)
