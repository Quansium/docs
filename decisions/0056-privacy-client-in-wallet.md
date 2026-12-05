# 0056. Run the privacy client in the wallet and derive its keys from the master secret

* Status: Accepted
* Date: 2026-12-04

## Context

The shielded pool of [decision 0014](0014-privacy-model.md) follows in phase 5. Its client needs keys that spend notes, keys that find and read received notes, and keys for encryption, as set in [decision 0029](0029-hybrid-key-encapsulation.md).

* PRV-009 requires that the user can restore private balances from a backup.
* The [key derivation](../specs/key-derivation.md#purposes) reserves purposes for the keys of the shielded pool, and [decision 0024](0024-key-derivation.md) gives every purpose its own domain.
* The wallet holds the master secret only inside the instance of Core, as set in decisions [0044](0044-session-handles.md) and [0048](0048-core-in-offscreen-document.md).
* PRV-005 requires that a disclosure does not grant the ability to spend.

## Decision

* The privacy client is part of the wallet extension. It uses the same worker and the same sessions of Core as the accounts.
* The keys of the shielded pool are derived from the master secret under their own purposes, which are assigned in phase 5. Keys that spend and keys that read notes have separate purposes.
* Proofs are created in the extension, by a prover compiled to WebAssembly.
* The code of the pool and of the client is kept in the `privacy` repository and reaches the wallet as a versioned release, as set in [decision 0005](0005-repository-structure.md).

## Consequences

* The backup phrase restores accounts and private balances, as required by PRV-009. No further phrase is needed.
* A stolen backup phrase also reveals the history of private transactions and allows spending of notes.
* The recovery key of [decision 0011](0011-recovery.md) replaces account keys only. Notes held under a lost master secret cannot be recovered, which is stated as a known limitation.
* Keys that read notes can be given out for a disclosure without keys that spend, as required by PRV-005.
* The extension needs memory and time to create proofs. The target for the reference device is set after measurements in phase 5.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A separate secret with its own phrase for the pool | Better separation, but the user has to protect three phrases |
| A separate extension for privacy | A second package to release and a second vault |

## References

* [Decision 0014](0014-privacy-model.md)
* [Decision 0029](0029-hybrid-key-encapsulation.md)
* [Key derivation](../specs/key-derivation.md)
