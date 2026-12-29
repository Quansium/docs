# 0028. Fork and maintain the Solidity verifiers

* Status: Accepted, amended by [0089](0089-own-shake256-contract.md)
* Date: 2026-12-02

## Context

Decision [0022](0022-verifier-strategy.md) uses Solidity verifiers in the first release. It left open whether the project writes its own verifiers and whether the expanded ML-DSA key is passed in calldata or stored as contract code.

The measured verifiers are third-party code under the MIT license. Both describe themselves as unaudited:

| Verifier | Source | Pinned commit |
| --- | --- | --- |
| ML-DSA-65 | [ZKNoxHQ/ETHDILITHIUM](https://github.com/ZKNoxHQ/ETHDILITHIUM) | `d46aa70` |
| SLH-DSA-SHA2-192s | [skalenetwork/slhdsa-solidity](https://github.com/skalenetwork/slhdsa-solidity) | `30b9d8b` |

The ML-DSA verifier calls a Keccak-f[1600] helper contract that is distributed as bytecode. The helper comes from [fireblocks-labs/evm-ml-dsa-verifier](https://github.com/fireblocks-labs/evm-ml-dsa-verifier), also under the MIT license.

At the pinned commit, ETHDILITHIUM takes the expanded ML-DSA-65 key of 38,112 bytes in the calldata of every verification and removed the variant with a key stored as contract code. Its authors estimate 8.5 million gas to store a key as code today.

## Decision

* The project forks both verifiers at the pinned commits into the `contracts` repository and keeps their copyright and license notices.
* Only the code needed for ML-DSA-65, SLH-DSA-SHA2-192s and the Keccak-f[1600] helper is kept.
* The helper is rebuilt from its source. Bytecode without source is not used.
* The project reviews every line, tests the verifiers with NIST ACVP vectors, the vectors of RFC 10073 and against Core, and orders an external audit before any use on mainnet.
* Changes in the original repositories are reviewed and ported individually.
* The expanded ML-DSA-65 key is passed in calldata. The account stores a hash of it and rejects any other key.
* The fork is created when work on the account contracts starts. Until then, measurements use the pinned original code.

## Consequences

* The project maintains the verifiers and is responsible for their correctness.
* Each operation carries about 41 kB of key and signature, which costs about 540,000 gas of calldata on Elysium.
* No gas is spent to store a key, and a change in the price of contract code does not affect accounts.
* The repository license must allow the MIT notices of the forked files.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Use the verifiers as external dependencies | Fixes would depend on the pace of other projects |
| Write new verifiers | More work and a longer path to an audit, without a clear gain |
| Store the expanded key as contract code | High one-time cost, sensitive to future pricing of code |

## References

* [Decision 0022](0022-verifier-strategy.md)
* [On-chain verification costs](../research/verification-costs.md)
* [Composite signature cost](../research/composite-signature-cost.md)
