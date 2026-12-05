# On-chain verification costs

* Date: 2026-12-01
* Source code and raw results: `Quansium/contracts`, directory `benchmarks`

## Summary

* Activation of Stylus programs is disabled on Elysium. A verifier in Solidity is the only option available today.
* ML-DSA-65 in Solidity needs about 1.20 million gas and an expanded public key of 38,112 bytes for each operation. It exceeds both ERC-7562 limits, so a bundler with its own limits is required.
* ML-DSA-65 in Stylus needs about 123,000 to 147,000 gas and would fit into both limits.
* SLH-DSA-SHA2-192s in Solidity needs about 25.7 million gas. It fits into one transaction on Elysium and is usable for rare recovery requests.
* Both Solidity verifiers were confirmed with transactions on Elysium testnet.
* SLH-DSA-SHA2-192s in Stylus needs about 218,000 gas.

## Stylus on Elysium

| Observation | Value |
| --- | --- |
| `ArbWasm.stylusVersion`, mainnet and testnet | 3 |
| `ArbWasm.activationGas`, mainnet and testnet | 18446744073709551615 |
| Call of `setWasmActivationGas` on mainnet | Block 18, 2026-10-19 |
| Call of `setWasmActivationGas` on testnet | Block 5040906, 2026-10-08 |
| `ProgramActivated` events since genesis, mainnet and testnet | 0 |
| Stylus cache managers, mainnet and testnet | None |

The activation gas is the maximum value of its type, which makes activation impossible. The Arbitrum Security Council applied the same setting on Arbitrum One and Nova on 2 October 2026. Its [statement](https://forum.arbitrum.foundation/t/security-council-emergency-action-2-10-2026/31530) names attacks with hand-crafted WebAssembly programs and says that known bugs mainly affect chain liveness and do not put user funds at risk.

A [proposal](https://forum.arbitrum.foundation/t/constitutional-aip-stylus-activation-contract/31605) of 23 October 2026 would allow activation on Arbitrum One after an audit and a signature by the Arbitrum Foundation. On 18 November 2026 Offchain Labs wrote in the same thread that other Arbitrum chains that want to enable Stylus sooner can use the activation contract. No on-chain vote was found at the time of writing.

Earlier drafts of this project treated Stylus as available on the basis of the reported version. This was not correct.

## Method

Each verifier is called by a meter contract that is injected with a state override. The meter records the gas of a static call, including the cold access to the verifier. Calldata is not included and is listed separately. The two Solidity verifiers were then deployed on Elysium testnet and called with transactions.

* Solidity verifiers were measured on Elysium mainnet, Elysium testnet and a local Nitro node with ArbOS 61. Results are identical on all three.
* Stylus verifiers were measured on the local node only. Ink price, page costs, initialization costs and all other Stylus parameters that were compared are equal to those of Elysium.
* Stylus programs were not cached, because Elysium has no cache manager.
* Samples are 20 signatures over 32 byte messages with an empty context. The ML-DSA rows in Solidity use the 3 valid vectors of their authors with messages of up to 64 bytes.
* All verifiers in the tables, except the precompiles, gave the expected result for the NIST ACVP vectors of the external, pure interface. For SLH-DSA in Solidity the vectors were run by the test suite of its authors.

| Component | Version |
| --- | --- |
| Nitro node | v3.12.4-960ca0a |
| Rust | 1.100.0, `opt-level = 3` |
| cargo-stylus, stylus-sdk | 0.10.10 |
| Foundry | 1.10.1 |
| ETHDILITHIUM | `d46aa70004de4ef9cd39c37a14154189d258495a` |
| slhdsa-solidity | `30b9d8bdeb2cf28a6fb7f8885b83f14b07049dc6` |
| NIST ACVP | `975de31eb83d87039ec88934fdc47d8c312b892d` |

Total gas is the sum of 21,000, calldata at 4 and 16 gas per byte, and the median of the execution gas. The fee uses the minimum base fee of Elysium mainnet, 0.5 gwei. Elysium does not apply the calldata floor of EIP-7623, according to `ArbOwnerPublic.isCalldataPriceIncreaseEnabled`. Costs of account logic and the EntryPoint are not included.

## Available today

| Verifier | Execution gas | Calldata bytes | Total gas | Fee in HYPE |
| --- | --- | --- | --- | --- |
| secp256k1 precompile | 3,335 | 128 | 26,011 | 0.000013 |
| P-256 precompile | 7,235 | 160 | 30,771 | 0.000015 |
| ML-DSA-65, Solidity, expanded key in calldata | 1,196,455 | 41,796 | 1,755,823 | 0.000878 |
| ML-DSA-87, Solidity, expanded key in calldata | 1,631,133 | 72,676 | 2,586,793 | 0.001293 |
| SLH-DSA-SHA2-128s, Solidity, for comparison | 1,996,714 | 8,164 | 2,145,170 | 0.001073 |
| SLH-DSA-SHA2-192s, Solidity | 25,655,336 | 16,548 | 25,937,570 | 0.012969 |
| SLH-DSA-SHA2-192f, Solidity | 41,874,627 | 36,004 | 42,467,053 | Exceeds the limit of 32,000,000 |

Both third-party projects state that their code is experimental or unaudited. No Solidity implementation of the SHAKE parameter sets of SLH-DSA was found.

### Confirmation on testnet

Both verifiers were deployed on Elysium testnet and called with transactions at a gas price of 0.1 gwei. All transactions succeeded. Before each verification, a valid and an invalid input were checked with a call. Values are rounded.

| Operation | Transaction gas | Calldata | Execution gas within the simulated range |
| --- | --- | --- | --- |
| Deploy Keccak helper for ML-DSA | 4.7 million | 22 kB | Not simulated |
| Deploy ML-DSA-65 verifier | 5.1 million | 24 kB | Not simulated |
| Verify ML-DSA-65 | 1.75 million | 42 kB | Yes |
| Deploy SLH-DSA verifier | 1.6 million | 7 kB | Not simulated |
| Verify SLH-DSA-SHA2-192s | 26.0 million | 17 kB | Yes |

Elysium testnet accepts transactions with about 42 kB of calldata and with about 26 million gas. No parent chain data fee was charged.

## Possible with Stylus

| Verifier | Execution gas | Compressed code | Calldata bytes | Total gas | Fee in HYPE |
| --- | --- | --- | --- | --- | --- |
| ML-DSA-44, `libcrux-ml-dsa`, for comparison | 92,800 | 25,490 | 3,765 | 173,626 | 0.000087 |
| ML-DSA-65, `libcrux-ml-dsa` | 122,770 | 25,640 | 5,294 | 228,030 | 0.000114 |
| ML-DSA-65, `fips204` | 146,532 | 11,448 | 5,294 | 251,792 | 0.000126 |
| ML-DSA-65, `ml-dsa` | 374,052 | 11,815 | 5,294 | 479,312 | 0.000240 |
| ML-DSA-87, `libcrux-ml-dsa` | 167,547 | 25,649 | 7,252 | 304,075 | 0.000152 |
| ML-DSA-87, `fips204` | 212,206 | 11,488 | 7,252 | 348,734 | 0.000174 |
| SLH-DSA-SHA2-192s, `slh-dsa` | 217,569 | 12,693 | 16,305 | 498,663 | 0.000249 |
| SLH-DSA-SHA2-192s, `fips205` | 357,384 | 12,936 | 16,305 | 638,478 | 0.000319 |
| SLH-DSA-SHA2-192f, `slh-dsa` | 556,226 | 12,609 | 35,745 | 1,147,448 | 0.000574 |
| SLH-DSA-SHAKE-192s, `fips205` | 813,037 | 9,768 | 16,305 | 1,094,179 | 0.000547 |

The public key is part of the calldata in these measurements. Programs above the size limit for one contract are deployed in fragments, which applies to `libcrux-ml-dsa`.

## Consequences

| Topic | Consequence |
| --- | --- |
| Bundler | Required for the wallet while verification runs in Solidity. ERC-7562 allows less than 500,000 gas and 8,192 bytes. |
| Public key | The Solidity verifier works on an expanded key of 38,112 bytes. The account can commit to its hash. Deposit as contract code would avoid the calldata and cost about 8.5 million gas once, according to its authors. |
| Recovery | SLH-DSA-SHA2-192s is the only category 3 set that can be verified in Solidity within the transaction limit. The margin is about 19 percent. |
| Parameter sets | ML-DSA-87 costs about 47 percent more than ML-DSA-65 in Solidity in total gas. |
| Success criterion | The target of 500,000 gas is reachable only with Stylus or a precompile. The ceiling of 2,000,000 gas holds for verification alone and leaves limited room for account logic. |

## Limits of these results

* Transactions were sent on testnet only. Mainnet was used for simulation.
* Costs of a complete account with EntryPoint and bundler were not measured.
* Stylus results describe a local node. They do not show that activation will become possible on Elysium.
* Gas prices vary. The fee column shows the minimum base fee only.
