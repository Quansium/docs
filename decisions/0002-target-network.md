# 0002. Target the Elysium network by Kinetiq

* Status: Accepted
* Date: 2026-12-01

## Context

Two unrelated networks use the name Elysium.

| Network | Chain ID | Observed state on 2026-12-01 |
| --- | --- | --- |
| Elysium by Kinetiq | 99901 mainnet, 99801 testnet | Both public endpoints respond and produce blocks |
| Elysium by Vulcan Forged | 1339 mainnet, 1338 testnet | None of the four known public endpoints responds |

The following properties of the Kinetiq network were read from its public endpoints on 2026-12-01 with JSON-RPC calls, or taken from its documentation where noted.

| Property | Mainnet | Testnet | Source |
| --- | --- | --- | --- |
| ArbOS version | 61 | 61 | `ArbSys.arbOSVersion`, documentation |
| Stylus version reported | 3 | 3 | `ArbWasm.stylusVersion` |
| Average block time | 0.099 s over 100,000 blocks | Not measured | Block timestamps |
| Maximum gas per transaction | 32,000,000 | 32,000,000 | `ArbGasInfo.getMaxTxGasLimit` |
| Minimum base fee | 0.5 gwei | 0.1 gwei | Documentation |
| Parent chain data fee per byte | 0 | 0 | `ArbGasInfo.getPricesInWei` |
| P-256 verification at `0x100` | Available | Available | Known valid test vector |
| ML-DSA verification at `0x12` (EIP-8051) | Not available | Not available | Empty response |
| EntryPoint v0.6, v0.7, v0.8, v0.9 | Code present | Code present | `eth_getCode` |
| ERC-4337 methods on the public endpoint | Not available | Not available | `eth_supportedEntryPoints` |

EntryPoint bytecode on mainnet was compared with Ethereum. Version 0.7 is identical. Versions 0.8 and 0.9 differ only in two embedded values: the chain ID and the EIP-712 domain separator, which matches the result of `getDomainSeparatorV4`. Version 0.6 was not compared.

According to the network documentation, Elysium launched with a single sequencer, permissioned validation, a challenge period of about 24 hours on mainnet and a single data availability server.

## Decision

Quansium targets the Elysium network by Kinetiq. Development and measurements use the testnet. Mainnet is used for read access only until an independent audit is complete.

## Consequences

* Tooling must define chains 99901 and 99801 explicitly. The `elysiumTestnet` definition shipped in viem refers to the Vulcan Forged network and must not be used.
* Post-quantum verification must be performed by a contract, because no native precompile is available.
* Stylus and Solidity are both candidates for the verifier. The reported Stylus version is not proof that deployment works, so this must be confirmed on testnet. Correction: activation of Stylus programs was found to be disabled, see [verification costs](../research/verification-costs.md).
* A bundler has to be obtained from a provider or operated by the project.
* Network trust assumptions become part of the threat model.

## Open questions

* Is Stylus supported by the network operators as a stable feature?
* Which providers offer ERC-4337 bundling on Elysium?

## References

* [Connecting to Elysium](https://elysium.kinetiq.xyz/docs/connecting-to-elysium)
* [Building on Elysium](https://elysium.kinetiq.xyz/docs/building-on-elysium)
* [Blocks, fees, and ordering](https://elysium.kinetiq.xyz/docs/chain-specifications)
* [Security and data availability](https://elysium.kinetiq.xyz/docs/security-and-data-availability)
* [EIP-8051](https://eips.ethereum.org/EIPS/eip-8051)
* [Chain registry](https://chainid.network/chains.json)
