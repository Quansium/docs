# 0024. Derive account keys from the master secret with HKDF-SHA-512

* Status: Accepted
* Date: 2026-12-02

## Context

CORE-008 and CORE-009 require deterministic derivation of account keys from a master secret, with symmetric primitives only and a separate domain for each algorithm, purpose and account. Decision [0023](0023-composite-signature.md) sets the account keys to ML-DSA-65 and ECDSA P-256.

BSI TR-02102-1, version 2026-01, Section B.1.1, recommends HKDF for the derivation of keys for different purposes from a master key.

## Decision

* The master secret has 256 bits from the cryptographic source of the operating system or browser. It is stored only in the backup phrase of decision [0025](0025-backup-phrase.md) and in the vault of decision [0026](0026-key-vault.md).
* Keys are derived with HKDF-SHA-512 as defined in RFC 5869. The input key material is the master secret, and the salt is a fixed value that names the scheme and its version.
* The `info` input encodes, with a length for each field, a format version, the purpose, the algorithm, the chain ID, the account index and the key index. No two keys share the same `info`.
* An ML-DSA-65 key is generated from a derived 32 byte seed with `ML-DSA.KeyGen_internal` of FIPS 204. The seed is the stored form of the private key, as in RFC 10073.
* A P-256 private key is computed from 384 derived bits by the method of FIPS 186-5, Appendix A.2.1, which reduces them to the interval from 1 to n minus 1.
* Keys for encryption in the shielded pool get their own purposes. Their algorithms are set in phase 5, see decision [0029](0029-hybrid-key-encapsulation.md).
* The recovery key is not derived from the master secret, as set in decision [0011](0011-recovery.md).
* The randomness for hedged ML-DSA signatures and for ECDSA nonces is fresh for each signature and is not derived from the master secret.

## Consequences

* The backup phrase restores every account on every chain. The wallet finds accounts by scanning account indexes.
* Keys on Elysium mainnet and testnet differ, so an account on one chain cannot sign for the other.
* A key is rotated by moving to the next key index, as required by WAL-004.
* The exact byte layout of `info` is part of the architecture and gets test vectors in Core.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| BIP-32 derivation | Built on secp256k1 arithmetic, no defined use for ML-DSA, public derivation is not needed |
| KMAC256 | Also recommended by BSI, but less widely available in the libraries that are evaluated |
| Independent random keys for each account | Every new account would need a new backup |

## References

* [RFC 5869, HKDF](https://www.rfc-editor.org/info/rfc5869)
* [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
* [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)
* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
