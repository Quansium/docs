# Privacy module

This document outlines the privacy module: its boundaries, its components, the parties that control them and the work left to phase 5. It follows decisions [0056](../decisions/0056-privacy-client-in-wallet.md) to [0059](../decisions/0059-encryption-in-phase-5.md) and the earlier decisions they build on, in particular [0014](../decisions/0014-privacy-model.md) and [0029](../decisions/0029-hybrid-key-encapsulation.md). The requirements are listed in the [privacy requirements](../requirements/privacy.md). Constructions, formats and contracts are designed in phase 5.

## Components

```mermaid
flowchart LR
  subgraph ext [Wallet extension]
    client[Privacy client]
    worker[Worker with Core and the prover]
  end
  account[Account of the user]
  submitter[Any submitter]
  subgraph chain [Elysium]
    pool[Shielded pool]
    verifier[Verifier of proofs]
  end
  node[Node endpoint]
  recipient([Recipient of a disclosure])
  client --> worker
  account -->|Deposit, public| pool
  client -->|Private transfer or withdrawal with proof| submitter
  submitter --> pool
  pool --> verifier
  client --> node
  client -.->|Disclosure chosen by the user| recipient
```

| Component | Runs on | Content | Repository | Phase |
| --- | --- | --- | --- | --- |
| Shielded pool | Elysium | Notes, nullifiers, the limit on total value, deposits and withdrawals | `privacy` | 5 |
| Verifier of proofs | Elysium | Verification for the selected proof system | `privacy` | 5 |
| Privacy client | Wallet extension | Scanning of notes, creation of transactions, disclosures | `privacy`, released into `wallet` | 5 |
| Prover | Wallet extension, in WebAssembly | Creation of proofs | `privacy` | 5 |
| Encryption and key types | Core | ML-KEM-768, ECDH on P-256, the combiner and the keys of private addresses | `core` | 5 |

* The privacy client is part of the wallet and uses the same worker and sessions of Core, as set in [decision 0056](../decisions/0056-privacy-client-in-wallet.md).
* Encryption enters Core at the start of phase 5, together with the privacy module, as set in [decision 0059](../decisions/0059-encryption-in-phase-5.md).

## Control

| Component | Controlled by | Powers |
| --- | --- | --- |
| Shielded pool and verifier | No party after deployment | None. No owner, administrator, pause or upgrade, as set in [decision 0057](../decisions/0057-pool-without-owner.md). |
| Limit on total value | Fixed at deployment | None |
| Submission of transactions | Any party | Can delay or refuse its own submission, but cannot change or block a transaction that another party submits |
| Keys of the user | The user | Spending, reading notes and disclosure |
| Privacy client and prover | The project, through releases of the wallet | Can change the client for future releases, which THR-203 and the release rules of the wallet address |
| Node endpoint | The user chooses it | Sees the network address and the requests of the client |

This table answers PRV-202 for the outline. Phase 5 completes it for the selected constructions.

## Keys

* The keys of the pool are derived from the master secret under their own purposes, which are assigned in phase 5, as set in decision 0056. The backup phrase therefore restores private balances, as required by PRV-009.
* Keys that spend and keys that read notes have separate purposes, so a disclosure can include reading without spending, as required by PRV-005.
* Encryption uses ML-KEM-768 with ECDH on P-256 and a combiner, as set in decision 0029, as required by PRV-101 and PRV-109.
* Nullifiers and the keys of notes do not rely on discrete logarithms, as required by PRV-103. Spending needs authorization that is secure against a quantum adversary, as required by PRV-104.

## Transactions

| Transaction | Sent by | Visible on chain |
| --- | --- | --- |
| Deposit | The account of the user | Account, amount and asset, as allowed by PRV-002 |
| Private transfer | Any submitter | Nullifiers, new commitments and encrypted notes. Sender, recipient and amount stay hidden, as required by PRV-001. |
| Withdrawal | Any submitter | Recipient address, amount and asset, as allowed by PRV-002 |

* The proof binds a fee that is paid from the spent notes to the party that submits the transaction, as set in [decision 0058](../decisions/0058-pool-transaction-submission.md). The account of the user never sends a private transfer or a withdrawal.
* The wallet explains what deposits and withdrawals reveal, including links by time and amount, as stated by THR-403.
* A withdrawal needs no permission from Quansium, as required by PRV-008.

## Discovery of notes

* The client downloads all encrypted notes of the pool from the node endpoint and tries to read each one with its keys, as required by PRV-010.
* An optimization of this scan is allowed only if no server learns which notes belong to the user.

## Disclosures

* Only the user starts a disclosure, for a single transaction or for a range of transactions, as required by PRV-003 and PRV-007.
* The recipient verifies a disclosure without trusting the user or Quansium, as required by PRV-004. A disclosure reveals nothing outside its scope and grants no ability to spend, as required by PRV-005 and PRV-006.
* The format of disclosures is set in phase 5.

## Proof system

The proof system is selected in phase 5 against these criteria:

* Soundness against a quantum adversary is preferred.
* Verification fits into one transaction on Elysium.
* Creation of a proof in a browser on the reference device stays usable.
* No trusted setup is preferred, as recommended by PRV-108.
* Libraries used by the client and the prover have licenses that allow their distribution within the proprietary wallet, as set in [decision 0062](../decisions/0062-privacy-license.md).

If the selected system has only classical soundness, the documentation states it, the limit on total value applies and a migration to a system with post-quantum soundness is defined, as required by PRV-106, PRV-107 and PRV-110.

## Compliance

* Production release takes place only after the written legal review required by PRV-201 and after an independent audit.
* Measures against misuse at deposit and withdrawal are defined at the start of phase 5, after the legal review, as required by PRV-203. Candidates include proofs that a withdrawal comes from a set of approved deposits, limits on deposits and a delay of withdrawals. None of them is selected yet.

## Threats addressed

| Threat | How the outline responds |
| --- | --- |
| THR-401, notes decrypted later | Hybrid encryption with ML-KEM-768 from the first release |
| THR-402, forged proof | Proof system criteria, limit on total value and migration if soundness is classical |
| THR-403, deposits and withdrawals linked | Explanation in the wallet. The risk remains high. |
| THR-404, discovery reveals the recipient | Local scan of all notes |
| THR-405, disclosure reveals too much | Scope of a disclosure and separate keys for reading |
| THR-406, forced disclosure | No key of the project that reveals all transactions. Disclosure by the user cannot be prevented. |
| THR-407, withdrawal blocked by an operator | No owner of the pool and any party can submit |
| THR-408, concealment of criminal proceeds | Legal review and measures of PRV-203 before implementation |
| THR-409, compromised trusted setup | No trusted setup preferred |
| THR-410, spending authority from public data | Keys of notes without discrete logarithms |

## Known limitations

* Notes held under a lost master secret cannot be recovered. The recovery key replaces account keys only.
* A stolen backup phrase reveals the history of private transactions and allows spending of notes.
* Network addresses are visible to the node endpoint and to the submitter. Network metadata is outside the scope of the privacy requirements.
* An error found after deployment cannot be stopped. The limit on total value bounds the loss.

## Open points

| Point | Settled in |
| --- | --- |
| Proof system, circuits and the verifier | Phase 5 |
| Construction of hybrid encryption, formats and libraries | Start of phase 5, as set in decision 0029 |
| Purposes of derivation and key types of private addresses | Start of phase 5 |
| Mechanism of submission and fees | Phase 5 |
| Path for moving funds to a new pool without permission | Phase 5 |
| Format of disclosures | Phase 5 |
| Measures against misuse | Start of phase 5, after the legal review |
| License of the `privacy` repository | Start of phase 5, as set in decision 0062 |
