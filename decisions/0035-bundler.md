# 0035. Operate an existing open source bundler

* Status: Accepted, amended by [0052](0052-bundler-without-tracing.md)
* Date: 2026-12-03

## Context

Decision [0022](0022-verifier-strategy.md) requires a bundler operated by the project, because [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562) limits validation in the canonical mempool to less than 500,000 gas and a user operation to 8,192 bytes. A Quansium operation needs about 1.76 million gas for verification and calldata and carries about 41 kB of key and signature, see decision [0028](0028-solidity-verifiers.md). Decision [0017](0017-api-first-release.md) places the bundler in phase 4.

Open source bundlers with recent changes, checked on 2026-12-03:

| Bundler | Language | License | Maintainer | Last change |
| --- | --- | --- | --- | --- |
| [Rundler](https://github.com/alchemyplatform/rundler) | Rust | LGPL-3.0 | Alchemy | December 2026 |
| [Alto](https://github.com/pimlicolabs/alto) | TypeScript | GPL-3.0 | Pimlico | December 2026 |
| [Voltaire](https://github.com/candidelabs/voltaire) | Python | LGPL-3.0 | Candide | December 2026 |
| [Skandha](https://github.com/etherspot/skandha) | TypeScript | MIT | Etherspot | September 2026 |

The code of each of them contains the addresses of EntryPoint versions 0.8 and 0.9. Whether each one supports all functions of version 0.9 is not confirmed yet.

Bundlers check the rules of ERC-7562 by tracing the validation with `debug_traceCall` of a node. The public endpoints of Elysium mainnet and testnet answered such a call on 2026-12-03 with the error "authenticated API key required for method".

Under GPL-3.0 and LGPL-3.0, operating a program for users over a network without transferring a copy is not conveying, so the obligations that apply to conveying do not arise.

## Decision

* The project operates an existing open source bundler with its own configuration and does not write its own bundler.
* The bundler is selected at the start of phase 4 after a trial on Elysium testnet with Quansium accounts. The criteria are support for EntryPoint 0.9, configurable limits for gas and size of operations, maintenance and security record, license and behavior on Elysium.
* A fork is created only if configuration cannot meet the requirements. Its changes are kept as small as possible.
* Configuration, deployment and operating procedures of the bundler are kept in the `api` repository.
* The bundler uses a node that allows tracing. Whether this is an own node or a provider with an access key is decided later in phase 1.

## Consequences

* The project maintains configuration instead of bundler code. It depends on the releases of the selected bundler and must follow its security updates.
* The trial also measures the largest transaction that the sequencer of Elysium accepts and the number of Quansium operations that fit into one bundle.
* A modified version that is distributed must be offered with its source under the license of the bundler.
* The key of the bundler pays for gas and is refunded by the EntryPoint. Its loss affects only the funds of the bundler, see THR-308.
* Accounts remain usable without this bundler through another bundler with sufficient limits or a direct call of the EntryPoint, see decision [0032](0032-entrypoint-version.md).

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Own bundler in Rust | More own code to review and maintain, without an identified gain |
| Fork from the start | Maintenance of a fork without a known need |
| Bundlers of other providers only | Their limits reject Quansium operations, see decision 0022 |
| Direct submission only | Every user would need an externally owned account with HYPE |

## References

* [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)
* [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)
* [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html)
* [GNU Lesser General Public License, version 3](https://www.gnu.org/licenses/lgpl-3.0.html)
* [Decision 0022](0022-verifier-strategy.md)
