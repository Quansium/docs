# 0027. Set the recovery key and the delay of accounts

* Status: Accepted
* Date: 2026-12-02

## Context

Decisions [0011](0011-recovery.md) and [0019](0019-account-upgrades.md) delay recovery and upgrades so that the owner can cancel them. Both left the length of the delay open. Decision 0011 also left the parameter set of the recovery key open.

The wallet sends no telemetry, see decision [0015](0015-data-minimization.md). The owner sees a pending request only when the wallet is opened or when a third party monitors the account. A short delay speeds up genuine recovery. A long delay gives more time to react to a stolen recovery key.

[Measurements](../research/verification-costs.md) of the Solidity verifier on Elysium:

| Parameter set | Category | Signature | Verification gas |
| --- | --- | --- | --- |
| SLH-DSA-SHA2-128s | 1 | 7,856 bytes | 2.0 million |
| SLH-DSA-SHA2-192s | 3 | 16,224 bytes | 25.7 million |
| SLH-DSA-SHA2-192f | 3 | 35,664 bytes | 41.9 million |

The maximum gas of a transaction on Elysium is 32 million.

## Decision

* The recovery key uses SLH-DSA-SHA2-192s.
* Each account has one delay that applies to recovery requests and to upgrades.
* The owner chooses the delay between 3 and 30 days. New accounts start with 7 days.
* The bounds are constants of the account code. Values outside them are rejected.
* A change of the delay requires hybrid authorization and takes effect after the current delay.

## Consequences

* A recovery request fits into one transaction. SLH-DSA-SHA2-192f does not, and 128s is below the minimum of decision [0020](0020-security-level.md).
* An owner who does not open the wallet within the delay cannot cancel a request made with a stolen recovery key. The wallet explains this when the recovery key is registered.
* The minimum of 3 days limits the damage of a change made by deception, even if the owner chose a short delay.
* Signing with SLH-DSA-SHA2-192s is slow, which is acceptable for a rare, offline operation. Its duration is measured during the library evaluation of decision [0030](0030-library-evaluation.md).

## Open questions

* Behavior when a recovery request and an upgrade are pending at the same time. This is part of the account architecture.
* Format and storage medium of the recovery key. This is part of the wallet design.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Fixed 7 days | Owners with different needs could not adapt it |
| Fixed 14 days | Slower genuine recovery for every owner |
| SLH-DSA-SHA2-192f | Verification exceeds the gas limit of a transaction |

## References

* [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [On-chain verification costs](../research/verification-costs.md)
