# 0057. Deploy the shielded pool without an owner

* Status: Accepted
* Date: 2026-12-04

## Context

PRV-202 requires that the design names the party that controls each component. The requirements of the [privacy module](../requirements/privacy.md) constrain this control:

* PRV-007 forbids a key of the project that reveals the transactions of all users.
* PRV-008 requires that a user can withdraw without permission from Quansium.
* PRV-110 requires a limit on the total value held by the pool in the first production release.
* PRV-107 requires a defined migration to a proof system with post-quantum soundness if the first one has only classical soundness.

[Decision 0021](0021-project-as-adversary.md) treats the project as a possible adversary, and the contracts of accounts have no owner, administrator or pause function, as set in [decision 0033](0033-account-structure.md).

## Decision

* The contracts of the pool and its verifier of proofs have no owner, no administrator, no pause function and no upgrade function.
* The limit on the total value is fixed when the pool is deployed.
* A new version, for example with another proof system or a fix, is deployed as a new pool. Users move their funds themselves. A path for this move that needs no permission of any party is defined in phase 5.
* After deployment, the project has no role in the pool.

## Consequences

* No party can block withdrawals, change the rules of the pool or reveal transactions, as required by PRV-007 and PRV-008.
* A discovered error cannot be stopped. The fixed limit bounds the value at risk.
* Users who do not move their funds stay in the old pool. A move through a public withdrawal and a new deposit can link the two by time and amount, as stated by THR-403, unless the path of phase 5 avoids it.
* Whether the absence of control affects the legal position of the project is part of the legal review required by PRV-201.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A guardian that can stop deposits and transfers inside the pool, but never withdrawals | Limits damage after an error is found, but creates a point of control and a key that can be attacked or compelled |
| Upgrades after a delay | The pool has no single owner, so upgrades would need a form of governance |

## References

* [Decision 0014](0014-privacy-model.md)
* [Decision 0021](0021-project-as-adversary.md)
* [Decision 0033](0033-account-structure.md)
