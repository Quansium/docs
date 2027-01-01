# 0034. Give recovery priority over other pending changes

* Status: Accepted, amended by [0091](0091-rotation-cancels-pending-changes.md)
* Date: 2026-12-03

## Context

Decisions [0019](0019-account-upgrades.md) and [0027](0027-recovery-parameters.md) left open how an account behaves when a recovery request and an upgrade are pending at the same time. They also did not say who completes a change after its delay and whether key rotation is delayed.

Facts that shaped the decision:

* WAL-010 requires a delay and cancellation for upgrades and recovery only. WAL-012 and decision 0027 delay changes of the delay itself.
* Recovery is used when the account key is lost. It does not protect against a party that holds the account key, as stated in decision [0011](0011-recovery.md) and THR-109.
* A pending change that was signed with the account key before its loss may come from a deception, see THR-107. An upgrade that completes before the recovery could remove the recovery key or the recovery logic.
* A recovery request is a signed message that any party can submit, see decision 0011.

## Decision

Pending changes:

* An account has at most one pending recovery request, one pending upgrade and one pending change of the delay. A new request of the same kind is rejected while one is pending.
* The delay that applies to a request is the delay in force when the request is recorded.
* After its delay, a pending change can be completed by any party without a signature. Until it is completed, it can still be cancelled.
* A pending recovery request does not restrict operations signed with the current account key.

Priority of recovery:

* While a recovery request is pending, a pending upgrade or change of the delay cannot be completed. Both can still be requested and cancelled.
* Completion of a recovery request replaces the account key and cancels the pending upgrade and the pending change of the delay.
* After a recovery request is cancelled, other pending changes can be completed when their own delay has passed.

Changes that take effect at once, each with a composite signature for configuration changes:

* Rotation of the account key.
* Adding, replacing or removing the recovery key. This also cancels a pending recovery request.
* Cancellation of a pending change.

Replay of recovery requests:

* Each recovery request contains a counter held by the account, besides the account, the chain and the new account key.
* The counter increases when a recovery request is cancelled or completed and when the recovery key changes. A request with another value is rejected, so an earlier request cannot be submitted again.

## Consequences

* A change approved by deception before the loss of the account key cannot complete while recovery is pending and is cancelled when recovery completes.
* A holder of a stolen recovery key can hold back a pending upgrade by submitting a request. The owner cancels it and replaces the recovery key, which ends this. Each request costs its sender the verification of an SLH-DSA-SHA2-192s signature, about 25.7 million gas.
* After a completed recovery, the owner requests again any upgrade or change of the delay that was cancelled.
* Completion does not need the device of the owner. Any party can send the transaction.
* Key rotation and changes of the recovery key cannot be cancelled once they are submitted. A party that can sign them can also move all assets at once, so a delay would not add protection.
* A party that holds the account key can cancel any recovery request and change the recovery key. This matches the residual risk of THR-109.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Independent pending changes | An upgrade could remove recovery before its completion, and every new implementation would have to keep the pending state of the old one |
| Only one pending change of any kind | A pending upgrade approved by deception would block recovery until its delay ends |
| Delay for key rotation | No protection against a holder of the account key, slower reaction to a suspected leak |
| Completion only with a signature of the owner | Recovery is used when the account key is lost |
| Completion of recovery by the first operation signed with the new key | Validation would have to handle two keys, which adds complexity to the most sensitive code |

## References

* [Decision 0011](0011-recovery.md)
* [Decision 0019](0019-account-upgrades.md)
* [Decision 0027](0027-recovery-parameters.md)
* [Threat model](../security/threat-model.md)
