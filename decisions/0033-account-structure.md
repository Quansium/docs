# 0033. Build a minimal upgradeable account without modules

* Status: Accepted
* Date: 2026-12-03

## Context

Earlier decisions fix what an account must do:

* Validate composite signatures, see [0007](0007-hybrid-authorization.md) and [0023](0023-composite-signature.md).
* Accept an optional SLH-DSA recovery key, see [0011](0011-recovery.md) and [0027](0027-recovery-parameters.md).
* Allow delayed upgrades by the owner only, see [0019](0019-account-upgrades.md).
* Call verifiers through one interface and receive the expanded ML-DSA-65 key in calldata, see [0022](0022-verifier-strategy.md) and [0028](0028-solidity-verifiers.md).

WAL-009 requires that the address commits to the initial keys and settings.

Modular accounts of [ERC-7579](https://eips.ethereum.org/EIPS/eip-7579) let the owner install validators, executors and hooks. An installed executor can call other contracts on behalf of the account, and an installed validator can authorize operations. Session keys with classical signatures are out of scope of the first wallet release, see the [wallet requirements](../requirements/wallet.md).

The requirements do not include limits on transfers. A limit on the value of transfers can be bypassed with a token approval or a call to another contract, unless the account also restricts which contracts it calls.

## Decision

Structure:

* Each account is an [ERC-1967](https://eips.ethereum.org/EIPS/eip-1967) proxy that delegates to an account implementation. The upgrade function is part of the implementation, so the proxy has no administrator.
* One implementation holds all functions of the account: validation, execution, ERC-1271, keys, recovery, upgrades and the delay. Validators, executors or hooks cannot be installed.
* Contracts deployed by the project, including implementations, verifiers and factories, have no owner, administrator or pause function.

Signature purposes:

* Calls to other contracts are made only through the execution functions of the account and are signed with the purpose for operations. An execution function rejects a call to the account itself.
* Changes of keys, of the recovery key, of the delay and of the code, and cancellations of pending changes, are made only through separate configuration functions. Their user operations are signed with the purpose for configuration changes.
* ERC-1271 messages are signed with their own purpose, as set in decision 0023.

Deployment:

* A factory deploys accounts with `CREATE2`. The address depends on the factory, the implementation and the initial settings, which are the account key and the optional recovery key.
* Any party can call the factory. A call for an existing account returns its address and changes nothing.
* An account is normally deployed by the `initCode` of its first user operation. A separate deployment is also possible.
* The recovery key can be part of the initial settings or can be added later.

Scope of the first implementation:

* The account has no limits on transfers.

## Consequences

* Behavior is fixed for each implementation version, which keeps the audit scope small. Each new function requires a new implementation and a delayed upgrade.
* Applications cannot obtain a change of keys, settings or code through a request for an ordinary operation, because such a request cannot reach the configuration functions.
* The address is known before deployment and can receive assets. Signatures of an account that is not deployed yet are wrapped as defined in [ERC-6492](https://eips.ethereum.org/EIPS/eip-6492).
* Deployment by a third party creates the same account with the same keys and does not affect the first operation, as explained in decision [0032](0032-entrypoint-version.md).
* A party that holds both components of the account key can move all assets in one operation. This is listed as a known limitation of the wallet. Limits on transfers remain a candidate for a later implementation.
* Modules of other projects cannot be used.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Modular account of ERC-7579 or ERC-6900 | Installing a module would need the same delay as an upgrade, and the audit scope would grow without a gain for the first release |
| Adapting an existing account implementation | Built around classical owners or modules, would need changes in its security logic |
| Proxy with an administrator | Gives a party other than the owner control over the code, against WAL-007 |
| Accounts that cannot be upgraded | Against decision 0019 |
| Factory restricted to the `SenderCreator` of the EntryPoint | Not needed with version 0.9, would prevent a separate deployment |
| Limits on transfers in the first implementation | Effective only with a list of allowed call targets, a large addition to the scope |

## References

* [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)
* [ERC-1967](https://eips.ethereum.org/EIPS/eip-1967)
* [ERC-7579](https://eips.ethereum.org/EIPS/eip-7579)
* [ERC-6900](https://eips.ethereum.org/EIPS/eip-6900)
* [ERC-6492](https://eips.ethereum.org/EIPS/eip-6492)
* [Decision 0032](0032-entrypoint-version.md)
