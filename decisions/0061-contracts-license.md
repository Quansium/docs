# 0061. License the contracts under Apache-2.0

* Status: Accepted
* Date: 2026-12-04
* Amends: [0006](0006-licensing.md)

## Context

[Decision 0006](0006-licensing.md) left open the license of the smart contracts. Users must be able to verify the source code of contracts that control their accounts. The code the contracts build on has these licenses, checked on 2026-12-04:

| Code | License |
| --- | --- |
| Forked ML-DSA-65 and SLH-DSA verifiers and the Keccak-f[1600] helper, see [decision 0028](0028-solidity-verifiers.md) | MIT |
| [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) | MIT |
| Interfaces of the account and `BaseAccount` in the [reference implementation of ERC-4337](https://github.com/eth-infinitism/account-abstraction/tree/v0.9.0), version 0.9.0 | MIT |
| `EntryPoint.sol` in the same release | GPL-3.0 |
| Text of [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) | CC0 |

Accounts call the EntryPoint deployed at its canonical address, as set in [decision 0032](0032-entrypoint-version.md). They do not include its code.

## Decision

* Code in the `contracts` repository is licensed under Apache-2.0. Each Solidity file carries an SPDX license identifier, and each Rust package names the license in its manifest.
* Forked files keep their copyright and MIT notices, as set in decision 0028.
* Code under GPL-3.0 is not copied into the contracts. Interfaces of ERC-4337 are taken from files under MIT or written from the text of the ERC.

## Consequences

* Other projects may use and change the contracts, also in closed products, with the patent grant of Apache-2.0.
* Copies of the contracts do not have to stay open.
* Core and the contracts share one license, which simplifies their use together.
* The measurement code in the repository changes from no license to Apache-2.0.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| MIT | No patent grant |
| GPL-3.0 | Other wallets would be less likely to reuse the contracts |
| BUSL-1.1 | Code visible but not open for several years, against the principle of open infrastructure |

## References

* [Decision 0006](0006-licensing.md)
* [Decision 0028](0028-solidity-verifiers.md)
* [Decision 0032](0032-entrypoint-version.md)
* [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
