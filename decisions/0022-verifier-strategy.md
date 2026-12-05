# 0022. Verify in Solidity first and keep Stylus as a replacement

* Status: Accepted
* Date: 2026-12-02

## Context

[Measurements](../research/verification-costs.md) show that a Stylus verifier would be about ten times cheaper than a Solidity verifier and would fit into the limits of standard bundlers. Activation of Stylus programs is disabled on Elysium, and no date for a change is known.

## Decision

* Accounts call verifiers through one interface that does not depend on the implementation.
* The first release uses a Solidity verifier for ML-DSA-65 and for SLH-DSA-SHA2-192s.
* A Stylus verifier with the same interface is developed and tested in parallel. It is used on Elysium only after activation is possible and after an audit.
* An account moves to another verifier only through a delayed upgrade by its owner, as set in [0019](0019-account-upgrades.md).
* The project operates a bundler with its own limits for the wallet.

## Consequences

* An operation costs about 1.76 million gas for verification and calldata in the first release.
* The bundler becomes a critical service in phase 4. Accounts remain usable without it through a direct call of the EntryPoint.
* Two implementations have to be audited if Stylus becomes available.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Wait for Stylus or a precompile | No date is known and the wallet would be blocked |
| ML-DSA variants with Keccak | Not compatible with FIPS 204 |
| Verification by a classical zero knowledge proof | Soundness would not be post-quantum |
| ML-DSA-44 | Below the minimum of decision 0020 |

## Open questions

* Should the project write its own Solidity verifier or review and adopt an existing one?
* Should the expanded key be passed as calldata or stored as contract code?
* Can the network operators enable activation for audited programs?

## References

* [On-chain verification costs](../research/verification-costs.md)
* [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)
* [Stylus activation contract proposal](https://forum.arbitrum.foundation/t/constitutional-aip-stylus-activation-contract/31605)
