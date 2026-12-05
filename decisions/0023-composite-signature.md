# 0023. Authorize accounts with composite ML-DSA-65 and ECDSA P-256

* Status: Accepted
* Date: 2026-12-02

## Context

Decision [0007](0007-hybrid-authorization.md) requires a classical and an ML-DSA signature over the same operation and left the classical scheme open. Decision [0020](0020-security-level.md) requires that the ML-DSA signature commits to the operation itself or to a digest of at least 384 bits from an approved function.

Facts that shaped the choice:

* [RFC 10073](https://www.rfc-editor.org/info/rfc10073), published in November 2026, defines Composite ML-DSA as a Proposed Standard. One of its algorithms is `id-MLDSA65-ECDSA-P256-SHA512`. Composites with secp256k1 are not defined.
* Elysium mainnet and testnet provide the P-256 verification precompile at address `0x100`. A valid signature returns 1 and a signature for another key returns no data. The call costs about 7,200 gas, compared to about 3,300 gas for `ecrecover`.
* [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) approves ECDSA with P-256. [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final), Appendix H.2, allows secp256k1 for blockchain-related applications only.
* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html), version 2026-01, Table B.3, recommends only the Brainpool curves. The EVM has no precompile for them.

## Decision

Accounts use `id-MLDSA65-ECDSA-P256-SHA512` from RFC 10073 without changes:

* The message representative is `M' = Prefix || Label || len(ctx) || ctx || SHA-512(M)`.
* The ML-DSA-65 component signs `M'` with the label as its context. The ECDSA component signs `M'` with SHA-256.
* The signature value is the ML-DSA-65 signature followed by the DER encoding of the ECDSA signature. The public key is the ML-DSA-65 public key followed by the uncompressed P-256 point.
* An operation is valid only if both components are valid.

Use on Elysium:

* `M` is a canonical encoding of the whole operation, including the chain ID and the account. The encoding is defined in the architecture.
* `ctx` names the purpose of the signature, such as an operation, an ERC-1271 message or a change of keys. Each purpose has its own value.
* The account computes SHA-512 in the contract, verifies the ECDSA component through the precompile and then the ML-DSA-65 component through the verifier of decision [0028](0028-solidity-verifiers.md).
* For ERC-1271, `M` is the 32 byte hash supplied by the caller. Collision resistance of such signatures is limited to that 256 bit hash, which corresponds to category 2 for collisions. This record documents that level, as CORE-018 requires.
* ML-DSA signing is hedged. ECDSA nonces follow RFC 6979 with added randomness.
* Keys of this scheme are used for Quansium accounts only, as recommended by BSI for hybrid signatures.

## Consequences

* Signatures can be produced and checked by other implementations of RFC 10073, which supports review and independent testing.
* [Measurements](../research/composite-signature-cost.md) on Elysium show 1,324,310 gas for the verification of a short message, 83,462 gas more than the ML-DSA-65 component alone. SHA-512 adds about 52,400 gas for each 128 bytes of the encoded operation.
* The ECDSA part adds 70 to 72 bytes to each signature.
* Composite ML-DSA is not strongly unforgeable, see RFC 10073, Section 9.2. Accounts must not use signature values as identifiers. Replay protection relies on nonces.
* BSI does not list P-256. The choice follows NIST and the IETF standard instead.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| secp256k1 | Not defined in RFC 10073, allowed by NIST for blockchain use only |
| brainpoolP256r1 | No precompile on the EVM, own verification code would be needed |
| Own construction without SHA-512 | No external analysis and no compatible implementations |

## References

* [RFC 10073, Composite ML-DSA](https://www.rfc-editor.org/info/rfc10073)
* [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)
* [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final)
* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
* [RFC 6979](https://www.rfc-editor.org/info/rfc6979)
* [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271)
