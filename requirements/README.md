# Requirements

This section defines what the first release of each Quansium product must do, how its success is measured and what it deliberately leaves out.

| Document | Prefix | Product | Release phase |
| --- | --- | --- | --- |
| [Core and SDK](core.md) | `CORE` | Cryptographic engine and libraries | 2 |
| [Developer API](api.md) | `API` | Hosted services | 3 |
| [Wallet](wallet.md) | `WAL` | Accounts and browser extension | 4 |
| [Privacy](privacy.md) | `PRV` | Private transfers | 5 |
| [Common requirements](common.md) | `GEN` | All products | All |

## Conventions

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

* Each requirement has a stable identifier. Identifiers are never reused.
* Values marked **proposed** are working targets. They become binding after measurement.
* A requirement changes through a pull request. A change that conflicts with an accepted decision needs a new [decision record](../decisions/README.md).

## Users

| User | Need |
| --- | --- |
| Holder of assets on Elysium | Account authorization that remains secure against an adversary with a quantum computer |
| Application developer | Documented libraries and services for post-quantum verification |
| Privacy-conscious user | Transfers that are not publicly linked, with the ability to prove chosen facts |
| Auditor or researcher | Precise specifications, reproducible builds and test evidence |

## External constraints

| Constraint | Consequence |
| --- | --- |
| [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562) limits `verificationGasLimit` to less than 500,000 gas and a user operation to 8,192 bytes in the canonical mempool | ML-DSA-65 in Solidity needs about 1,200,000 gas and 41,796 bytes of calldata, as [measured](../research/verification-costs.md). Either verification becomes cheaper or the project operates its own bundler. |
| Activation of Stylus programs is disabled on Elysium | A verifier in Stylus cannot be deployed at present |
| Maximum gas per transaction on Elysium is 32,000,000 | Upper bound for any single verification |
| Elysium provides the P-256 verification precompile at address `0x100` | ECDSA P-256 verification costs about 7,200 gas, see [decision 0023](../decisions/0023-composite-signature.md) |
| No native ML-DSA precompile on Elysium | Verification runs in a contract |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) has an official list of errata dated 31 July 2026 | Implementations are checked against the errata |
| [SP 800-230](https://csrc.nist.gov/pubs/sp/800/230/ipd) with smaller SLH-DSA parameter sets is a draft | Its parameter sets are not used before final publication |
| FN-DSA has no published NIST standard | FN-DSA is out of scope |
| [Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng) applies in full from 11 December 2027, reporting duties from 11 September 2026 | Vulnerability handling and component inventories are required from the start |
| [Regulation (EU) 2024/1624](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng), Article 79, applies from 10 July 2027 | Privacy features need legal review before production |

### Sizes

Sizes in bytes as defined in FIPS 203, FIPS 204 and FIPS 205.

| Parameter set | Public key | Signature or ciphertext |
| --- | --- | --- |
| ML-DSA-44 | 1,312 | 2,420 |
| ML-DSA-65 | 1,952 | 3,309 |
| ML-DSA-87 | 2,592 | 4,627 |
| SLH-DSA 128s | 32 | 7,856 |
| SLH-DSA 192s | 48 | 16,224 |
| SLH-DSA 256s | 64 | 29,792 |
| ML-KEM-768 | 1,184 | 1,088 |
| ML-KEM-1024 | 1,568 | 1,568 |

## Release gates

A product moves from testnet to mainnet only when all conditions are met.

1. Every MUST requirement is covered by a test or a documented review.
2. An independent security audit is complete and findings of high or critical severity are resolved and rechecked.
3. Builds are reproducible from tagged sources.
4. The threat model is current.
5. Legal review is complete for the product and its markets.
6. An incident response plan has been exercised.
