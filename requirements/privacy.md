# Privacy requirements

Quansium Privacy provides a shielded pool with selective disclosure. It follows [decision 0014](../decisions/0014-privacy-model.md).

## Functional

| ID | Requirement |
| --- | --- |
| PRV-001 | Transfers inside the pool MUST hide the sender, the recipient and the amount from public observers. |
| PRV-002 | Deposits into the pool and withdrawals from it MAY be public. The wallet MUST explain what they reveal. |
| PRV-003 | The user MUST be able to disclose a single transaction or a defined range of transactions. |
| PRV-004 | A recipient of a disclosure MUST be able to verify it without trusting the user or Quansium. |
| PRV-005 | Disclosure MUST NOT grant the ability to spend. |
| PRV-006 | Disclosure MUST NOT reveal transactions outside the chosen scope. |
| PRV-007 | Disclosure MUST be initiated by the user. The project MUST NOT hold a key that reveals transactions of all users. |
| PRV-008 | A user MUST be able to withdraw without permission from Quansium. |
| PRV-009 | The user MUST be able to restore private balances from a backup. |
| PRV-010 | Discovery of received notes MUST NOT require sharing a key that reveals transactions with a server. |

## Cryptography

| ID | Requirement |
| --- | --- |
| PRV-101 | Data encrypted on chain MUST use a hybrid key encapsulation that includes ML-KEM from the first release. |
| PRV-102 | Note commitments MUST be hiding and binding against an adversary with a quantum computer. |
| PRV-103 | Nullifiers and note keys MUST NOT rely on the hardness of discrete logarithms. |
| PRV-104 | Spending from the pool MUST require authorization that is secure against an adversary with a quantum computer. |
| PRV-105 | The proof system MUST be zero knowledge against an adversary with a quantum computer. |
| PRV-106 | If the soundness of the proof system is only classical, the documentation MUST state that a quantum adversary could create value inside the pool. |
| PRV-107 | In the case of PRV-106, the design MUST include limits on the value at risk and a defined migration to a proof system with post-quantum soundness. |
| PRV-108 | Trusted setup SHOULD be avoided. If it is used, it MUST be public, verifiable and open to independent participants. |
| PRV-109 | Core MUST provide the key types of private addresses with the same hybrid construction as PRV-101. |
| PRV-110 | The first production release MUST limit the total value held by the pool. |

## Compliance

| ID | Requirement |
| --- | --- |
| PRV-201 | Production release MUST NOT take place before written legal review of Regulation (EU) 2024/1624, Regulation (EU) 2023/1114 and data protection law. |
| PRV-202 | The design MUST document which party, if any, controls each component. |
| PRV-203 | Measures against misuse at deposit and withdrawal MUST be defined before implementation starts. |

## Success criteria

| Criterion | Target |
| --- | --- |
| Proof generation in a browser on the reference device | Defined after measurement in phase 5 |
| Gas for a private transfer | Below the limit of one transaction, target defined in phase 5 |
| Anonymity set | Published and explained in the wallet |
| Confidential data protected only by classical encryption | 0 |

## Out of scope

* Privacy on networks other than Elysium
* Hiding network metadata such as IP addresses
* Privacy of interactions with external applications
