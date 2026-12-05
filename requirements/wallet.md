# Wallet requirements

Quansium Wallet consists of smart account contracts and a browser extension. A companion web application is optional and follows [decision 0018](../decisions/0018-extension-wallet.md). The first release runs on Elysium testnet.

## Accounts

| ID | Requirement |
| --- | --- |
| WAL-001 | Accounts MUST be contract accounts that validate hybrid signatures, as set in [decision 0007](../decisions/0007-hybrid-authorization.md). |
| WAL-002 | Account functions MUST NOT move assets or change settings on the basis of a classical signature alone. |
| WAL-003 | Account creation, key rotation and recovery MUST be bound to the account and chain. |
| WAL-004 | The owner MUST be able to rotate all keys without changing the account address. |
| WAL-005 | An account MUST be able to register an optional recovery key, as set in [decision 0011](../decisions/0011-recovery.md). |
| WAL-006 | Accounts MUST implement [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271) with hybrid signatures. [ERC-6492](https://eips.ethereum.org/EIPS/eip-6492) SHOULD be supported for accounts that are not deployed. |
| WAL-007 | Account code MUST NOT be changeable by the project. Only the owner can upgrade it, with hybrid authorization, as set in [decision 0019](../decisions/0019-account-upgrades.md). |
| WAL-008 | An account MUST remain usable through a public interface without Quansium services. |
| WAL-009 | The account address MUST commit to the initial keys and settings. |
| WAL-010 | Upgrades and recovery MUST take effect only after a delay and MUST be cancellable during it with hybrid authorization. |
| WAL-011 | Pending upgrades and recovery requests MUST be visible on chain, and the wallet MUST warn about them. |
| WAL-012 | The owner MUST be able to set the delay for upgrades and recovery between 3 and 30 days, with 7 days for new accounts. A change of the delay MUST take effect only after the current delay, as set in [decision 0027](../decisions/0027-recovery-parameters.md). |

## Wallet functions

| ID | Requirement |
| --- | --- |
| WAL-101 | The wallet MUST display, send and receive HYPE and ERC-20 tokens. |
| WAL-102 | The wallet MUST display the transaction history of the account. |
| WAL-103 | The wallet MUST connect to applications through [EIP-1193](https://eips.ethereum.org/EIPS/eip-1193) with [EIP-6963](https://eips.ethereum.org/EIPS/eip-6963), and through WalletConnect. |
| WAL-104 | The user MUST pay for gas in HYPE. The design MUST NOT prevent adding a paymaster later. |
| WAL-105 | The wallet MUST guide the user through migration from an existing account, without access to the private key of that account. |
| WAL-106 | Migration MUST inform the user about assets and positions that were not moved. |
| WAL-107 | The wallet MUST allow the user to choose the network endpoint and the bundler. |
| WAL-108 | The interface MUST be available in English. |

## Signing

| ID | Requirement |
| --- | --- |
| WAL-201 | The wallet MUST show decoded operations and expected balance changes before signing. |
| WAL-202 | Operations that cannot be decoded MUST carry a clear warning and MUST NOT be approved by default. |
| WAL-203 | Token approvals MUST show the spender and the amount. Unlimited approvals MUST require explicit confirmation. |
| WAL-204 | Message signing MUST follow EIP-191 or EIP-712 and MUST show the requesting origin. |
| WAL-205 | The content confirmed by the user MUST be exactly the content that is signed. |
| WAL-206 | The wallet MUST show full recipient addresses and SHOULD warn about addresses that resemble earlier recipients. |
| WAL-207 | The hash to be signed MUST be computed locally from the displayed operation. |

## Client security

| ID | Requirement |
| --- | --- |
| WAL-301 | Keys MUST be encrypted at rest and decrypted only for the duration of use. |
| WAL-302 | The wallet MUST lock automatically after inactivity. |
| WAL-303 | Clients MUST NOT load executable code from remote servers after installation or page load. |
| WAL-304 | Content scripts and connected pages MUST NOT have access to key material. |
| WAL-305 | The extension MUST request only the permissions it needs. |
| WAL-306 | Release packages MUST be reproducible and signed. |
| WAL-307 | Only the extension MUST hold keys and sign. The companion application MUST NOT receive keys or backup phrases. |
| WAL-308 | The backup phrase MUST be requested only during restoration inside the extension and MUST NOT leave the device. |

## Known limitations

These limits follow from the design and MUST be communicated to users and developers.

* Applications that accept only ECDSA signatures from externally owned accounts do not work with Quansium accounts. This includes token permits that rely on `ecrecover`.
* Verification through ERC-1271 costs considerably more gas than `ecrecover`.
* The account has no limits on transfers. A party that obtains both components of the account key can move all assets at once, as described in [decision 0033](../decisions/0033-account-structure.md).
* The account does not protect against failure or compromise of Elysium or its bridges.
* The first release runs only in browsers based on Chromium on desktop computers, as set in [decision 0049](../decisions/0049-supported-browsers.md).
* An account that has a recovery key in its initial settings and is not deployed yet can be restored only with both the backup phrase and the recovery phrase, as set in [decision 0050](../decisions/0050-discovery-stop-rule.md).

## Success criteria

| Criterion | Target |
| --- | --- |
| Gas for validation of one hybrid operation | At most 500,000, **proposed** target. At most 2,000,000, **proposed** ceiling. |
| Account creation in the wallet, excluding backup confirmation | 60 seconds, **proposed** |
| Accessibility | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA |
| Operations possible with one compromised signature component | 0 |
| Recovery completed from documentation alone in user testing | 9 of 10 participants, **proposed** |

## Out of scope

* NFT support, token swaps, staking and fiat purchases
* Import of private keys from other wallets
* Session keys with classical signatures
* Sponsored gas and payment for gas in other tokens
* Native mobile and desktop applications
* HyperCore trading
