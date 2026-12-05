# 0039. Commit to account keys with SHA-256

* Status: Accepted
* Date: 2026-12-03

## Context

[Decision 0028](0028-solidity-verifiers.md) passes the expanded ML-DSA-65 key of 38,112 bytes in calldata with every signature and lets the account store a hash of it. The hash function was left open. The P-256 public key has 65 bytes in uncompressed form and is needed for the precompile at `0x100`. The SLH-DSA-SHA2-192s public key of the recovery key has 48 bytes.

The commitment protects against a substituted key. An attacker would need a second key with the same commitment, which is a second preimage. A collision does not help, because the owner chooses the key.

Gas of hashing 38,191 bytes, from the pricing of the EVM:

| Function | Approved | Gas |
| --- | --- | --- |
| Keccak-256, opcode | No | About 7,200 |
| SHA-256, precompile at `0x02` | Yes, FIPS 180-4 | About 14,400 |
| SHA-512 in Solidity | Yes | About 15.7 million |

## Decision

* The account key commitment is SHA-256 over a label of 14 bytes, the expanded ML-DSA-65 key and the uncompressed P-256 public key. The account stores it in one storage slot.
* The signature field of each user operation and ERC-1271 message carries the expanded key and the P-256 public key. The account rejects them if they do not match the commitment.
* The recovery public key is stored directly, in 48 bytes, without a commitment.
* The layouts are specified in [account keys](../specs/account-keys.md).

## Consequences

* Each validation spends about 7,000 gas more than with Keccak-256, a small part of the total.
* A second preimage of SHA-256 needs about 2^256 classical or 2^128 Grover iterations, more than key search on AES-192, which defines category 3.
* The account uses one storage slot for the account key and two for the recovery key.
* The commitment is also the topic of the event of [decision 0036](0036-account-discovery.md).

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Keccak-256 | Not an approved function, saves only about 7,000 gas |
| Storing the P-256 key separately | Two more storage slots to read in every validation |
| Commitment to the 1,952 byte ML-DSA-65 public key | The account would have to expand it, which is far too expensive |
| Commitment to the recovery key | Recovery is rare, and storing 48 bytes lets anyone read the key directly |

## References

* [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
* [Decision 0028](0028-solidity-verifiers.md)
* [Decision 0036](0036-account-discovery.md)
