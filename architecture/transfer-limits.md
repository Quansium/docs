# Transfer limits

This document describes limits on the transfers of an account, as set in [decision 0090](../decisions/0090-transfer-limits.md). It extends the [accounts and contracts](accounts.md). The limits are a design. They are not implemented yet, and they are not part of the first release of the wallet.

## Aim

Without limits, a party that obtains both components of the account key can move all assets in one operation. With limits, such a party can move only a small amount at once. Everything else waits, so the owner can notice and react.

| Party | Holds | With limits turned on |
| --- | --- | --- |
| Owner | Account key and recovery key | Can replace the account key at once |
| Thief of the account key | Account key | Can spend the daily limit and the fee allowance. Everything else waits. |
| Thief of the recovery key | Recovery key | Can request a recovery, which the owner cancels |
| Thief of both keys | Both | Can replace the account key and lock the owner out. The limits only slow down the loss. |

The protection therefore depends on two things: the recovery phrase is kept apart from the device and the backup phrase, and the owner sees the alert in time.

## Settings

The limits are off in a new account. The owner turns them on with one operation. The account must have a recovery key.

| Setting | Values | Suggested by the wallet |
| --- | --- | --- |
| Daily limit | Amount in dollars | Chosen by the owner |
| Waiting time of a larger transfer | 1 hour to 7 days | 24 hours |
| Daily fee allowance | Amount in HYPE, at least 0.01 | 0.05 HYPE |
| Listed tokens | At most 8, each with its decimals and its price source | USDC, counted as 1 dollar |

| Change | Takes effect |
| --- | --- |
| Turning the limits on | At once |
| Lower limit, longer waiting time, lower fee allowance, removal of a token | At once |
| Higher limit, shorter waiting time, higher fee allowance, new or changed token | After the delay of the account, 7 days by default |
| Turning the limits off | After the delay of the account. It also cancels all waiting transfers. |

A change that waits contains the complete new settings. Only one can be pending, and the owner can cancel it. A change of a listed token waits because a wrong price source would open the limit.

## Decision for each operation

```mermaid
flowchart TB
  op[Signed operation] --> fee{Fee within the fee allowance?}
  fee -->|No| reject[Rejected]
  fee -->|Yes| known{Only transfers of HYPE and listed tokens?}
  known -->|No| wait[Recorded, waits]
  known -->|Yes| price{Prices available and current?}
  price -->|No| wait
  price -->|Yes| limit{Total within the available limit?}
  limit -->|No| wait
  limit -->|Yes| run[Runs at once]
```

* A transfer of HYPE is a call without data. A transfer of a listed token is a call of `transfer(address,uint256)` with exactly 68 bytes of data and no HYPE.
* Every other call waits. This includes token approvals, swaps and calls of unknown contracts, because the account cannot tell what they are worth.
* The values of a batch are added. If the batch contains another call or exceeds the limit, the whole batch waits, so its calls still take effect together.
* The available limit is reduced before the first call is made.

### Available limit

The available limit refills evenly over 24 hours and never exceeds the daily limit. No time of day is special. An account that was not used can spend the full limit at once and the refilled part later, so the highest total in any 24 hours is twice the daily limit. Over a longer time it approaches the daily limit for each day.

### Prices

The account reads prices of HyperCore through [EL1Read](https://elysium.kinetiq.xyz/docs/el1read) in the same transaction.

* The value uses the higher of the mark price and the oracle price of the perpetual market. To make a transfer look cheaper, both would have to be wrong.
* The value is rounded up.
* A price counts as available only if all of these hold. Otherwise the transfer waits.
  * `status()` reports a snapshot, the state live and no reason for an outage.
  * The snapshot is at most 5 seconds old, and the last reported outage ended at least 60 seconds ago.
  * Both reads succeed, have the expected length and are not zero.
* The gas passed to each read is limited to the amount quoted by `readCost`, because a failed read can use all gas it receives.
* USDC is counted as 1 dollar without a price read.

An ordinary transaction has to name its reads in its access list. A user operation has no field for it, so the sender of the transaction adds the list. If it is missing, the read can fail and the transfer waits. A sender can therefore delay a transfer but cannot open the limit.

A price of HYPE adds at least 21,224 gas at the documented costs: 8,600 for the access list, 6,224 for two reads and about 6,400 for `status()`.

## Waiting transfers

```mermaid
stateDiagram-v2
  state "Waiting" as waiting
  state "Ready" as ready
  [*] --> waiting: Operation above the limit
  waiting --> ready: Waiting time passed
  waiting --> [*]: Cancelled or account key replaced
  ready --> [*]: Cancelled or account key replaced
  ready --> [*]: Completed by any party
  ready --> [*]: Expired after 7 days
```

* The account stores a number, the hash of the calls and the time from which they can run. An event contains the complete calls, so any party can complete the transfer and a service can describe it in an alert.
* A completed transfer runs exactly the recorded calls. It does not use the available limit.
* The entry is deleted before the calls are made, so a transfer cannot run twice.
* The owner can cancel one transfer or all of them.
* The user operation succeeds when the transfer is recorded. The wallet reads the event to show that it waits.

## Keys while the limits are on

Limits alone would not stop a thief with the account key. Such a party could replace the account key and the recovery key at once and then wait. These rules apply while the limits are on:

| Function | Without limits | With limits |
| --- | --- | --- |
| Rotation of the account key with the account key alone | At once | Rejected. The owner confirms a recovery instead. |
| Change or removal of the recovery key | At once | Rejected. The owner turns the limits off first, which waits for the delay. |
| Recovery with the recovery key alone | After the delay | After the delay |
| Recovery confirmed with the account key | Not available | At once |
| Cancellation of a recovery request | At any time | Not during the first hour |
| Message signatures of ERC-1271 | Accepted | Refused |

### Confirmed recovery

1. The owner signs a [recovery request](../specs/recovery-request.md) with the recovery key. Any party submits it in a regular transaction, as without limits.
2. Within the first hour, the owner signs a confirmation with the current account key. Any party submits it. The account replaces the account key at once and cancels all waiting transfers and pending changes. After the first hour, the confirmation is still accepted while the request is pending.

* During the first hour after a recovery request, the request cannot be cancelled, no waiting transfer can be completed and no change of the limits can be completed. The holder of a stolen account key cannot get ahead of the confirmation.
* The hold ends after one hour even if the request stays pending. A party that holds only the recovery key can therefore not block the account.
* The confirmation is a composite signature with the purpose for messages over a hash that names the confirmation, the recovery counter and the new account key. The context of the signature names the chain and the account. The hash is not one that [EIP-191](https://eips.ethereum.org/EIPS/eip-191) or [EIP-712](https://eips.ethereum.org/EIPS/eip-712) can produce, so an application cannot obtain it through an ordinary request.
* Both steps are regular transactions. They need no HYPE in the account and no part of the fee allowance, which a thief may have used up.
* Core 0.1.0 can create both signatures. The exact hash is added to the specifications with the implementation.
* If the backup phrase may be known to another party, the new account key must come from a new phrase.

### Message signatures

A message signature can allow another party to take tokens, for example with a signed permit. The account cannot read from the hash what is being signed, so it refuses all message signatures while the limits are on. Signing in to applications with a message does not work during this time.

## Fees

The sender of a user operation receives its fee. A thief could send an operation with a very high fee to itself and take the HYPE of the account this way.

* The account adds up the gas limits of the operation, multiplies them by its highest gas price and deducts the result from the fee allowance. An operation above the remaining allowance is rejected.
* The full amount counts, also if the operation uses less gas.
* The check is part of the validation, which must not read the time under [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562). The allowance is therefore refilled during execution and by a function that any party can call.
* Operations whose gas is paid by a paymaster are not counted.
* The lowest allowance of 0.01 HYPE keeps the account usable if a thief lowers the setting.

## Functions

| Function | Caller | Authorization |
| --- | --- | --- |
| `setLimits`, `requestLimits`, `cancelLimits` | EntryPoint after validation | Purpose for configuration changes |
| `cancelTransfer`, `cancelAllTransfers` | EntryPoint after validation | Purpose for configuration changes |
| `completeTransfer`, `completeLimits` | Any party | Time passed and no recovery request in its first hour |
| `confirmRecovery` | Any party in a regular transaction | Composite signature of the confirmation |
| `refillFeeAllowance` | Any party | None |

`execute` and `executeBatch` keep their form and apply the limits. `setLimits` accepts only changes that take effect at once.

## Contracts

* The limits are a new implementation of the account. An account without limits can move to it through the delayed upgrade.
* The state of the limits is kept in its own namespaced storage location.
* The valuation of calls and the price reads are a separate contract without state and without an owner. Its address is fixed in the implementation. The runtime code of the current implementation has 19,630 bytes of the 24,576 that [EIP-170](https://eips.ethereum.org/EIPS/eip-170) allows, so there is little room for more code.
* The perpetual market of HYPE is fixed in the valuation contract, because its index differs between the networks.

## Alerts

These events need the attention of the owner: a waiting transfer, a recovery request, and a request to change the limits, the delay or the code. A service that watches them reads only public data and holds no keys. Without an alert, the owner sees them when opening the wallet.

## Remaining risks

* A thief can spend the available limit and the fee allowance every day until the owner reacts.
* An owner who does not react within the waiting time loses the waiting transfer, and the limits themselves after the delay.
* An owner who holds only the recovery key cannot confirm a recovery. A thief with the account key can cancel each request after its first hour and keep spending the daily limit.
* A thief can make the settings stricter, cancel transfers of the owner and use up the fee allowance. This is a nuisance and moves no assets beyond the fees.
* Token approvals given before the limits were turned on stay valid. The wallet lists them before it turns the limits on.
* The account trusts HyperCore and Elysium for prices. If both prices of HYPE were far too low at the same time, more HYPE could leave than intended.
* If USDC loses its value, its transfers are still counted as 1 dollar each. This is stricter, not looser.
* Any party chooses the time at which a ready transfer is completed, and the gas for it.

## Open points

| Point | Settled in |
| --- | --- |
| Lowest fee allowance and the suggested one | Measurements on Elysium testnet |
| Behavior of EL1Read on Elysium mainnet. On 31 December 2026 its reads answered on testnet and returned no data on mainnet. | Before any use on mainnet |
| Size of the implementation with the limits | Implementation |
| Use in a release of the wallet | A later decision that amends [0033](../decisions/0033-account-structure.md) |
