# 0090. Let larger transfers wait in an account with limits

* Status: Accepted
* Date: 2027-01-01

## Context

A party that holds both components of the account key can move all assets in one operation. Decision [0033](0033-account-structure.md) left limits out of the first implementation, because a limit on amounts can be bypassed with a token approval or a call to another contract.

The design showed three more ways around a limit:

* The holder of the account key can replace the account key and the recovery key at once, as decision [0034](0034-pending-changes.md) allows.
* The sender of a user operation receives its fee, and the signer sets how high it can be.
* A message signature can allow another party to take tokens.

Elysium offers prices of HyperCore to contracts through [EL1Read](https://elysium.kinetiq.xyz/docs/el1read), so an account can value a transfer without an external price service.

## Decision

* Limits are built as a separate implementation of the account. They do not enter the first release of the wallet without a decision that amends 0033.
* The limits are off until the owner turns them on. They require a recovery key.
* Transfers of HYPE and listed tokens run at once within a daily limit in dollars. Larger transfers wait, by default 24 hours, and can be cancelled. The owner can set the time between 1 hour and 7 days.
* Every call that the account cannot value waits. There is no list of trusted applications.
* A transfer also waits if a price is missing or not current.
* While the limits are on, the account key alone cannot replace any key. A recovery request that is confirmed with the account key takes effect at once. It cannot be cancelled during its first hour.
* While the limits are on, message signatures are refused and the fees of each day are limited.
* Stricter settings take effect at once. Looser settings and turning the limits off wait for the delay of the account.

The rules are described in [transfer limits](../architecture/transfer-limits.md).

## Consequences

* A stolen account key is no longer enough to take everything at once, if the owner keeps the recovery key apart and reacts to an alert.
* The account works like a safe and not like a wallet for daily trading. Swaps and other applications wait, and signing in with a message does not work.
* A routine rotation of the account key needs the recovery key, or the limits are turned off first.
* The rules for pending changes of 0034 stay as they are for accounts without limits.
* The account depends on a price source while the limits are on. Its failure delays transfers and does not open the limit.
* The new implementation needs its own review before it holds assets of users.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Limits without rules for keys, fees and messages | Each of them would be a way around the limit |
| List of trusted applications that run at once | More code, and a thief could use every application on the list |
| Limits turned on in every new account | Surprises the owner at the first larger transfer, and has little effect without a recovery key |
| Waiting time of 1 hour by default | Too short at night |
| Waiting time of 3 days by default | Makes each larger transfer slow |
| Key rotation that waits like a transfer | Another pending change in the account. Turning the limits off first has the same effect. |
| Limit in HYPE instead of dollars | Needs no price, but its value changes with the market and tokens cannot be counted |

## References

* [Transfer limits](../architecture/transfer-limits.md)
* [Accounts and contracts](../architecture/accounts.md)
* [Threat model](../security/threat-model.md)
