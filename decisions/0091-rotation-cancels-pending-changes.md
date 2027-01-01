# 0091. Cancel pending changes when the account key is rotated

* Status: Accepted
* Date: 2027-01-01
* Amends: [0034](0034-pending-changes.md)

## Context

Decision 0034 lets a completed recovery cancel a pending upgrade and a pending change of the delay. It does not say what a rotation of the account key does to pending changes, and the first implementation left them in place.

The internal review of the account contracts showed the effect. A party that holds a copy of the account key requests an upgrade to its own code. The owner suspects a leak and rotates the key. After the delay, any party can still complete the upgrade, and the account then runs code that the owner never chose. The owner prevents this only by noticing the request and cancelling it.

## Decision

* A rotation of the account key cancels a pending recovery request, a pending upgrade and a pending change of the delay.
* If it cancels a recovery request, the recovery counter increases, as for every cancelled request.
* The rotation does not change the recovery key.

## Consequences

* After a rotation, nothing that was requested with the old key takes effect.
* The owner requests again any upgrade or change of the delay that is still wanted, and its delay starts from the beginning.
* A holder of the account key gains nothing, because this key can already cancel every pending change.
* A party that held the old key may have replaced the recovery key. The account cannot tell this from a change by the owner, so the wallet shows the recovery key and the time of its last change when it rotates a key after a suspected leak.
* Accounts created before this decision exist only on testnet and keep the earlier behavior.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Leave pending changes in place and warn in the wallet | The owner has to notice and cancel each request, at a time when the key has leaked |
| Cancel only the upgrade and the change of the delay | A request signed with a stolen recovery key would replace the new account key after the delay |
| Remove the recovery key too | A routine rotation would leave the account without recovery |

## References

* [Decision 0011](0011-recovery.md)
* [Accounts and contracts](../architecture/accounts.md)
* [Threat model](../security/threat-model.md)
