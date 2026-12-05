# 0006. License Core and the SDK under Apache-2.0

* Status: Accepted, amended by [0060](0060-documentation-license.md) and [0061](0061-contracts-license.md)
* Date: 2026-12-01

## Context

The project combines open libraries with paid services. Integrators need clear terms, including for patents.

## Decision

Core and the SDK are released under the Apache License 2.0 when they become public. The API service, the wallet and infrastructure remain proprietary.

## Consequences

* Dependencies of Core and the SDK must be compatible with Apache-2.0.
* Dependency licenses are checked automatically.

## Open questions

* License of smart contracts. Users must be able to verify the source code of contracts that control their accounts.
* License of this repository after publication.

## References

* [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
