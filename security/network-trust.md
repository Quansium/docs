# Network trust

This document describes who controls the Elysium network and how that control depends on cryptography that a quantum computer could break. Quansium cannot change these properties. They limit what Quansium accounts can guarantee.

## Method

Contract addresses were taken from the [Elysium documentation](https://elysium.kinetiq.xyz/docs/contract-addresses). State was read with JSON-RPC calls from the public endpoints of Elysium mainnet and HyperEVM on 2026-12-01, near HyperEVM block 52,752,000.

Role events of the upgrade contract on Elysium were read for the whole chain history. On HyperEVM they were read for blocks 48,956,687 to 48,957,537, which covers the deployment. The current role of the account found there was then checked directly. Role grants made later on HyperEVM were not searched.

## Observed control

| Property | Value |
| --- | --- |
| Chain owner on Elysium | Upgrade contract `0xce4Ceced412aA9359840C7D52bbD99827a5d42b9` |
| Executor of that contract | Alias of the upgrade contract on HyperEVM. The deployer role was revoked in block 13. |
| Owner of the rollup on HyperEVM | Upgrade contract `0xDD45a7A06Cc21cfe442cF13dFfeb8252B18c1441` |
| Owner of the proxy administrator of bridge, sequencer inbox and ERC-20 gateway | The same upgrade contract |
| Executor of the upgrade contract on HyperEVM | Safe 1.5.0 at `0xC030ceE9E03A6dfBda0A817C8bdb4bA44D6d61d0`, 4 of 11 owners, no modules |
| Delay enforced between approval and execution | None identified |
| Validators in the whitelist | 1, without contract code |
| Validator whitelist | Enabled |
| Confirmation period | 86,400 parent chain blocks |
| Forced inclusion | Delay of 69,120 parent chain blocks, 86,400 seconds, delay buffer enabled |
| Data availability | One server operated by Conduit, with fallback to HyperEVM, according to the [documentation](https://elysium.kinetiq.xyz/docs/security-and-data-availability) |

## Consequences without a quantum computer

* Four owners of the Safe can upgrade the rollup, the bridge and the gateways, and can act as chain owner on Elysium.
* One validator asserts the state of the chain. Independent parties cannot challenge it while the whitelist is enabled.
* A failure of the sequencer delays transactions until forced inclusion is available.

## Consequences with a quantum computer

| Component | Cryptography | Effect if classical signatures are broken |
| --- | --- | --- |
| Owners of the Safe | secp256k1 | Public keys of owners that have signed are visible on chain. Recovery of four keys gives control over the network and bridged assets. |
| Validator and batch poster | secp256k1 | False assertions or batches can be submitted. |
| Data availability certificates | BLS signatures on BLS12-381, according to the [Arbitrum documentation](https://docs.arbitrum.io/how-arbitrum-works/deep-dives/anytrust-protocol) | Certificates can be forged. |
| Externally owned accounts | secp256k1 | Accounts that have sent a transaction can be taken over, because their public key can be recovered from it. |
| Deployer and administrator accounts of tokens | Usually secp256k1 | Tokens can be minted, paused or upgraded where their contracts allow it. |
| Consensus of HyperEVM and HyperCore | Not analyzed, assumed classical | Settlement of Elysium cannot be relied on. |

## Meaning for Quansium

* A hybrid account prevents takeover of that account through a broken classical key.
* It does not protect assets if the network, a bridge or the issuer of an asset is taken over.
* Individual accounts with exposed keys can be attacked without control over the network, so protection at account level has a purpose of its own.
* Hybrid authorization also protects against failures unrelated to quantum computers, such as theft of one key or an implementation error in one scheme.
* Full protection requires migration of the network, its bridges and its parent chain. This depends on their operators.

Public material states these limits, as required by [GEN-301](../requirements/common.md).

## Monitoring

The following changes require a review of this document:

* a new executor or owner of the upgrade contracts
* a change of the Safe threshold
* introduction of a delay for upgrades
* permissionless validation or a data availability committee
* adoption of post-quantum signatures by Arbitrum, HyperEVM or Elysium
