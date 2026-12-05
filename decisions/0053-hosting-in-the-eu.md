# 0053. Host the Developer API and the bundler with a provider in the EU

* Status: Accepted
* Date: 2026-12-04

## Context

The Developer API is built in phase 3 and the bundler is operated from phase 4, as set in decisions [0017](0017-api-first-release.md) and [0035](0035-bundler.md). Their configuration and deployment are kept in the `api` repository.

* GEN-402 requires infrastructure defined as code and restorable from backup. GEN-104 requires a secret manager with rotation. GEN-403 requires a published service status.
* The services process network addresses of clients, which are personal data. Processing in the EU avoids transfers of personal data to third countries under Chapter V of the [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng).
* A provider is subject to the law of the country where it has its seat, also for data it stores in other countries.
* The API and the bundler have different risks. The bundler holds a key that pays for gas, see THR-308.

## Decision

* The Developer API and the bundler run with a provider that has its seat and its data centres in the EU.
* The API and the bundler run on separate servers. Testnet and mainnet have separate deployments.
* The provider is selected at the start of phase 3 against these criteria: seat and data centres in the EU, an interface that infrastructure code can use, a secret manager or key management service, backups, and a record of security certifications.
* The status page is hosted apart from the services, so that it remains available when they fail.

## Consequences

* Personal data of clients stays in the EU.
* A compromise of the API server does not expose the key of the bundler.
* Secrets and keys of the services stay with the provider in the EU. The node provider of [decision 0052](0052-bundler-without-tracing.md) is a separate service that receives queries about chain data from the servers, not from clients.
* The choice of the provider can wait until the services are built.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| EU region of a cloud provider seated in the United States | Offers managed key management, but the provider is subject to the law of the United States |
| Selection of the provider in phase 1 | The services are built only in phases 3 and 4 |

## References

* [Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng)
* [Decision 0017](0017-api-first-release.md)
* [Decision 0035](0035-bundler.md)
