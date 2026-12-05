# 0037. Sign the whole user operation

* Status: Accepted
* Date: 2026-12-03

## Context

The composite signature of [decision 0023](0023-composite-signature.md) signs `M'`, which contains SHA-512 of the message `M`. For user operations, `M` is an encoding of the operation defined by the architecture. Decision [0020](0020-security-level.md) asks that the ML-DSA signature commits to the operation itself or to a digest of at least 384 bits from an approved function, where the cost allows it. CORE-018 requires a decision record if signed content consists only of an external 256 bit digest. THR-114 describes the use of a collision between two operations.

[Measurements](../research/composite-signature-cost.md) of SHA-512 in Solidity: 58,862 gas for inputs up to 111 bytes and 52,357 gas for each further block of 128 bytes. SHA3-512 through the Keccak-f[1600] helper of the verifier would cost about 41,400 gas for each 72 bytes, the measured cost of one permutation, see [decision 0038](0038-signature-context.md). It is not cheaper.

Options, with estimates for the SHA-512 part of an encoding with 161 bytes of fixed fields. The ERC-20 transfer assumes 228 bytes of call data for the execution function of the account.

| Option | Collision resistance | SHA-512 gas, ERC-20 transfer | SHA-512 gas, 1 kB of call data |
| --- | --- | --- | --- |
| Whole operation in `M` | At least category 3 | About 216,000 | About 530,000 |
| Fixed fields in `M`, variable fields as one SHA-256 digest | Category 2 for call data | About 111,000 | About 111,000 |
| `userOpHash` of the EntryPoint as `M` | Category 2, Keccak-256 is not approved | About 59,000 | About 59,000 |

At the minimum base fee of Elysium mainnet, 0.5 gwei, the difference between the first and the last option is about 0.00008 HYPE for a transfer.

## Decision

* `M` contains the address of the EntryPoint and, in full, every field of the user operation that the EntryPoint 0.9 includes in its operation hash except the sender: the nonce, the gas limits and fees, `initCode`, `callData` and the signed part of `paymasterAndData`.
* No field is replaced by a digest. The only digest is SHA-512 of `M` inside `M'`.
* The sender and the chain are bound through the context, see [decision 0038](0038-signature-context.md), and are not repeated in `M`.
* The layout is specified in [account signatures](../specs/account-signatures.md).

## Consequences

* Operations reach the level of decision 0020 without an exception under CORE-018.
* The gas of validation grows by 52,357 for each 128 bytes of encoding. Applications with large call data cost more, and gas estimates must include this.
* The account does not sign the `userOpHash` of the EntryPoint directly. Together with the context, the signature covers every field of that hash, so the binding is at least as strong.
* A paymaster can still be added later, because the signed part of `paymasterAndData` follows the rule of EntryPoint 0.9, which leaves out the signature of the paymaster.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Variable fields as a SHA-256 digest | Category 2 for call data, would need an exception to decision 0020 |
| `userOpHash` of the EntryPoint | Keccak-256 is not an approved function, category 2 |
| Variable fields as a SHA3-512 digest | Not cheaper than SHA-512 with the available Keccak-f[1600] helper |

## References

* [Decision 0020](0020-security-level.md)
* [Decision 0023](0023-composite-signature.md)
* [Composite signature cost](../research/composite-signature-cost.md)
* [EntryPoint 0.9 release notes](https://github.com/eth-infinitism/account-abstraction/releases/tag/v0.9.0)
