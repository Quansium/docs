# 0052. Run the bundler without tracing and admit only Quansium accounts

* Status: Accepted
* Date: 2026-12-04
* Amends: [0035](0035-bundler.md)

## Context

[Decision 0035](0035-bundler.md) has the project operate an existing open source bundler and requires a node that allows tracing. It leaves open whether this is an own node or a provider.

* Bundlers enforce the rules of [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562) by tracing the validation of each user operation. The rules protect a bundler against validation code that behaves differently in simulation and on chain. The public endpoints of Elysium answered `debug_traceCall` on 2026-12-03 with the error "authenticated API key required for method".
* A [full node](https://docs.arbitrum.io/run-a-node/run-full-node) of an Arbitrum chain needs the chain information, the URL of the sequencer feed and the endpoints of the data availability servers, all provided by the chain owner. The [Elysium documentation](https://elysium.kinetiq.xyz/docs/connecting-to-elysium) publishes none of them and no guide to run a node. The [minimum hardware](https://docs.arbitrum.io/run-a-node/start-here) that the Arbitrum documentation states for a Nitro full node is 64 GB of memory, 8 processor cores and NVMe storage of ideally several terabytes.
* The same Elysium page lists public endpoints that all users share and recommends a provider endpoint for production traffic. It names Alchemy as the recommended provider, with endpoints that require an access key.
* [Alto](https://docs.pimlico.io/infra/bundler/self-host) needs `debug_traceCall` with JavaScript tracers in its default safe mode. It can run with safe mode disabled when it accepts user operations only from trusted sources. [Rundler](https://github.com/alchemyplatform/rundler/blob/main/docs/cli.md) has an unsafe mode that skips the simulation rules and every `debug_traceCall`.
* The [Arbitrum documentation of RPC methods](https://docs.arbitrum.io/arbitrum-essentials/arbitrum-vs-ethereum/rpc-methods) does not state whether Nitro supports JavaScript tracers.

## Decision

* The bundler runs without tracing, in the mode that its implementation offers for trusted sources.
* It admits a user operation only if the sender is an account proxy of Quansium with a released implementation, or if its `initCode` calls a released factory of Quansium, and if the operation has no paymaster. Its limits for gas and size are set in the trial of decision 0035.
* The bundler and the Developer API reach Elysium through the endpoint of a provider with an access key. The provider is Alchemy, which the Elysium documentation recommends. The access key is kept in the secret manager of the project, as required by GEN-104.
* The trial at the start of phase 4 checks whether the provider supports `debug_traceCall` with JavaScript tracers. If it does, tracing can be enabled through a new decision.
* An own node is considered again when the chain owner publishes the configuration that a node needs.

## Consequences

* The validation code of admitted accounts is known, reviewed by the project and audited before mainnet, so the rules of ERC-7562 add little protection for this bundler. Admission rules and limits protect it against expensive operations, which addresses THR-111.
* Running without tracing affects only the exposure of the bundler to failed operations. The accounts verify every signature on chain, so the security of accounts does not depend on the mode of the bundler.
* The bundler does not serve accounts of other projects in this mode. Opening it to them, as foreseen by [decision 0017](0017-api-first-release.md), needs tracing or another admission model.
* The project depends on one provider for the access of its services to Elysium. The endpoint is a setting and can be replaced by another provider or an own node.
* Bundlers that support a mode without tracing are preferred in the trial of decision 0035.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Provider with access key and full tracing | Support for JavaScript tracers on Elysium is not confirmed |
| Own node of Elysium | The chain owner does not publish the configuration that a node needs, and the stated hardware is large |
| Public endpoints of Elysium | Shared by all users, and the network recommends a provider endpoint for production traffic |

## References

* [Decision 0035](0035-bundler.md)
* [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)
* [Connecting to Elysium](https://elysium.kinetiq.xyz/docs/connecting-to-elysium)
* [Run a full node of Arbitrum](https://docs.arbitrum.io/run-a-node/run-full-node)
* [Alto, self-hosting](https://docs.pimlico.io/infra/bundler/self-host)
* [Rundler, command line](https://github.com/alchemyplatform/rundler/blob/main/docs/cli.md)
