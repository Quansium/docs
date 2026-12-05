# 0062. Decide the license of the privacy module together with its proof system

* Status: Accepted
* Date: 2026-12-04

## Context

The license of the `privacy` repository is an open point of the [privacy module](../architecture/privacy.md).

* The proof system and its libraries are selected in phase 5. Their licenses are not known yet.
* The privacy client is released into the wallet, as set in [decision 0056](0056-privacy-client-in-wallet.md). The wallet remains proprietary, as set in [decision 0006](0006-licensing.md).
* The pool has no owner and an error cannot be stopped after deployment, as set in [decision 0057](0057-pool-without-owner.md). Users and auditors must be able to check the code that holds funds.

## Decision

* The license of the `privacy` repository is decided at the start of phase 5, after the proof system and its libraries are selected.
* The code of the pool, the verifier and the client is public under a license approved by the [Open Source Initiative](https://opensource.org/licenses) before any deployment.
* Libraries of the client must have licenses that allow their distribution within the proprietary wallet.

## Consequences

* Licenses of libraries become a criterion in the selection of the proof system.
* No contract of the pool is deployed, also on testnet, before its code is public.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Apache-2.0 now | Would have to change if a selected library requires another license |

## References

* [Decision 0006](0006-licensing.md)
* [Decision 0056](0056-privacy-client-in-wallet.md)
* [Decision 0057](0057-pool-without-owner.md)
