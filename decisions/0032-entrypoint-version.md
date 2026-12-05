# 0032. Use version 0.9 of the ERC-4337 EntryPoint

* Status: Accepted
* Date: 2026-12-03

## Context

Accounts of decision [0007](0007-hybrid-authorization.md) are validated and executed by an ERC-4337 EntryPoint. Decision [0002](0002-target-network.md) found the code of versions 0.6 to 0.9 on Elysium mainnet and testnet.

Facts from the [releases](https://github.com/eth-infinitism/account-abstraction/releases) and [audit reports](https://github.com/eth-infinitism/account-abstraction/tree/develop/audits) of the reference implementation:

| Version | Released | Audit | Changes relevant to Quansium |
| --- | --- | --- | --- |
| 0.7 | February 2024 | Incremental audit report of February 2024 | Packed user operation format used by all later versions |
| 0.8 | March 2025 | Spearbit, March 2025 | Fix for a front-run of `initCode`, user operation hash compatible with EIP-712, no penalty for unused gas below 40,000 |
| 0.9 | November 2025 | Cantina, report published in December 2025 | `initCode` is ignored when the account already exists, validity ranges in block numbers, `getCurrentUserOpHash` |

* Version 0.9 is ABI-compatible with versions 0.7 and 0.8 for accounts.
* Before version 0.8, any party could execute the `initCode` of a pending user operation first. The account was deployed, and the original operation failed. Version 0.8 prevents this only if the factory accepts calls from the `SenderCreator` of the EntryPoint alone. In version 0.9 the original operation succeeds, because `initCode` of a deployed account is ignored.
* Versions 0.8 and 0.9 rely on transient storage of EIP-1153.
* `handleOps` of version 0.9 accepts calls only from an account without code whose address is also the origin of the transaction.

Checks on Elysium mainnet and testnet on 2026-12-03 with read-only calls:

* The code at the canonical address of version 0.9 has 22,425 bytes and returns the canonical `SenderCreator` of version 0.9.
* `handleOps` with an empty list succeeds.
* A call that writes and reads transient storage returns the written value.

## Decision

* Accounts use the EntryPoint 0.9 at its canonical address `0x433709009B8330FDa32311DF1C2AFA402eD8D009`.
* The address is fixed in the account implementation. An account moves to another version only through a delayed upgrade by its owner, as set in decision [0019](0019-account-upgrades.md).

## Consequences

* Deployment of an account by a third party does not make the first operation of its owner fail. The factory can therefore accept calls from any party, as set in decision [0033](0033-account-structure.md).
* The account must not treat a nonempty `initCode` as a sign of its first operation, as the release notes of version 0.9 warn.
* Bundlers must support version 0.9. The bundler of decision [0035](0035-bundler.md) is selected with this requirement.
* Direct submission without a bundler requires an externally owned account that sends the transaction itself. A contract or an account with an EIP-7702 delegation cannot call `handleOps`.
* Tools of other projects that support only versions 0.6 or 0.7 do not work with Quansium accounts.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Version 0.7 | No fix for the front-run of `initCode` |
| Version 0.8 | The fix requires a factory restricted to the `SenderCreator`, so a separate deployment by another party is not possible |
| Version 0.6 | Older operation format, no fix for the front-run of `initCode` |

## References

* [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)
* [EntryPoint 0.9 release notes](https://github.com/eth-infinitism/account-abstraction/releases/tag/v0.9.0)
* [EntryPoint 0.8 release notes](https://github.com/eth-infinitism/account-abstraction/releases/tag/v0.8.0)
* [EIP-1153](https://eips.ethereum.org/EIPS/eip-1153)
* [Decision 0002](0002-target-network.md)
