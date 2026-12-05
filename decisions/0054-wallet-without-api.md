# 0054. Keep the Developer API out of the first wallet release

* Status: Accepted
* Date: 2026-12-04

## Context

The Developer API offers verification, key lookup and preparation of operations, as set in [decision 0017](0017-api-first-release.md). The [main flows](../architecture/flows.md) allow the wallet to prepare operations and to search for accounts either through a node endpoint or through the API.

* API-106 requires that access to the API is authenticated. An access key built into a public extension is known to everyone who installs it.
* GEN-204 requires that every external service contacted by a client is listed with the data it receives. Each additional service learns the network address of the user and the accounts it asks about, as stated by THR-214.
* The wallet already uses a node endpoint and a bundler chosen by the user, as set in the [wallet design](../architecture/wallet.md#external-services).

## Decision

* The first release of the wallet does not use the Developer API.
* It prepares operations and searches for accounts through the node endpoint chosen by the user.

## Consequences

* No access key is shipped in the extension, and the API learns nothing about users of the wallet.
* The wallet works without the API, in line with GEN-401.
* The API serves developers and their applications. Its key lookup and preparation remain available to them, as required by API-002 and API-004.
* The use of the API by the wallet can be reconsidered in a later release, together with a form of access that does not rely on a shared key.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Wallet uses the API for key lookup and preparation | Needs access without a shared key, and adds one more service that learns which accounts a user holds |

## References

* [Decision 0017](0017-api-first-release.md)
* [Wallet extension](../architecture/wallet.md)
