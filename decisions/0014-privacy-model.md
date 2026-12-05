# 0014. Build a shielded pool with post-quantum confidentiality

* Status: Accepted, amended by [0059](0059-encryption-in-phase-5.md)
* Date: 2026-12-01

## Context

Data written to a blockchain can be stored and decrypted later. Confidentiality that depends on classical encryption cannot be repaired after the fact. Soundness of proofs is different, because a proof system can be replaced before it is attacked.

Proof systems with low verification cost, such as Groth16, rely on classical assumptions for soundness. Hash-based systems avoid these assumptions and have larger proofs.

## Decision

* The target is a shielded pool that hides sender, recipient and amount.
* Users can disclose chosen transactions to chosen parties.
* Encryption includes ML-KEM in a hybrid construction from the first release.
* Commitments, nullifiers and note keys do not depend on classical assumptions.
* The proof system is selected after measurements in phase 5. If its soundness is classical, the first release includes a plan for migration and limits on the value at risk.

## Consequences

* Core includes the key types needed for private addresses from phase 2.
* A private address is larger than an account address.
* Production release depends on legal review, in particular of Regulation (EU) 2024/1624, Article 79.

## Open questions

* Proof system.
* Measures against misuse at deposit and withdrawal.
* Scope and format of disclosures.

## References

* [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)
* [Regulation (EU) 2024/1624](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng)
