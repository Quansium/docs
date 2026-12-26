# Threat model

* Version: 3
* Date: 2026-12-26
* Scope: first releases of Core, Developer API, Wallet and Privacy

## Method

Threats are collected for each trust boundary with [STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats). Privacy threats additionally follow [LINDDUN](https://linddun.org/). Each threat lists the adversary, the requirements that address it and the risk that remains.

Residual risk is rated after the listed requirements are met:

| Rating | Meaning |
| --- | --- |
| Low | Needs several independent failures or has limited impact |
| Medium | Plausible in specific conditions, or with impact on single users |
| High | Plausible with serious impact. Needs continued attention and disclosure to users. |

## Assets

| ID | Asset | Owner |
| --- | --- | --- |
| AST-01 | Assets controlled by accounts | User |
| AST-02 | Account keys, master secret and backup phrase | User |
| AST-03 | Recovery key and recovery phrase | User |
| AST-04 | Private balances and transaction history | User |
| AST-05 | Disclosure keys and proofs | User |
| AST-06 | Integrity of released software and contracts | Project |
| AST-07 | Release, repository, registry, store, domain and channel credentials | Project |
| AST-08 | Availability of services | Project |
| AST-09 | Data of API clients | API client |

## Adversaries

| ID | Adversary | Capabilities |
| --- | --- | --- |
| ADV-01 | Observer | Reads the blockchain and network traffic, stores data for later |
| ADV-02 | Malicious website or application | Interacts with the user and the wallet interface |
| ADV-03 | Phisher | Deceives the user outside the wallet |
| ADV-04 | Service operator | Controls a node endpoint, bundler or other external service |
| ADV-05 | Compromised project | Controls project services, credentials or a person with access |
| ADV-06 | Supply chain attacker | Controls a dependency, build tool or distribution channel |
| ADV-07 | Network operator | Controls sequencer, validator or upgrade contracts of Elysium |
| ADV-08 | Malware on the device | Runs with the permissions of the user |
| ADV-09 | Thief of a locked device or backup | Has physical possession, no unlock secret |
| ADV-10 | Quantum adversary | Breaks classical public key cryptography, including for data stored earlier |
| ADV-11 | Cryptanalyst | Exploits a weakness in an algorithm or implementation with classical means |
| ADV-12 | Coercing party | Forces a user or the project to act or disclose |

## Timeline for quantum attacks

The model makes no prediction of when a quantum computer able to break classical cryptography will exist. It relies on two points from BSI TR-02102-1, version 2026-01, section 2.1:

* Confidential data is at risk today, because it can be stored and decrypted later.
* Signatures are at risk from the moment such a computer exists.

Encryption of data with lasting value therefore has to be post-quantum from the first release. Signatures have to be replaceable and protected before that moment.

## Assumptions

| ID | Assumption |
| --- | --- |
| ASM-01 | At any time at least one component of the hybrid signature is secure and correctly implemented. |
| ASM-02 | The hash functions in use provide their expected security, including against quantum attacks. |
| ASM-03 | The random number source of the operating system and browser is secure. |
| ASM-04 | The browser isolates extensions from websites and from other extensions. |
| ASM-05 | The user installs the genuine extension and keeps the backup phrase and the recovery phrase secret. |
| ASM-06 | Elysium executes contracts correctly and eventually includes valid transactions. |
| ASM-07 | The selected cryptographic backends are correct within the tested scope. |
| ASM-08 | The ERC-4337 EntryPoint in use is correct. |

ASM-06 depends on parties described in [network trust](network-trust.md). It cannot be enforced by Quansium.

## Trust boundaries

```mermaid
flowchart LR
  user([User])
  page[Connected website]
  app[Application of a developer]
  companion[Companion application]
  subgraph device [User device]
    ext[Extension]
    core[Core in WebAssembly]
    vault[(Encrypted vault)]
  end
  api[Developer API]
  rpc[Node endpoint]
  bundler[Bundler]
  subgraph chain [Elysium]
    entry[EntryPoint]
    account[Account and validator]
    pool[Shielded pool]
  end
  user --> ext
  page --> ext
  companion --> ext
  ext --> core
  core --> vault
  app --> api
  api --> rpc
  ext --> rpc
  ext --> bundler
  bundler --> entry
  entry --> account
  account --> pool
```

| ID | Boundary | Data crossing it |
| --- | --- | --- |
| BND-01 | Website to extension | Requests for connection and signing |
| BND-02 | Extension interface to Core | Secrets in use, operations to sign |
| BND-03 | Extension to storage | Encrypted vault |
| BND-04 | Extension to external services | Public data, signed operations |
| BND-05 | Bundler to EntryPoint | Signed operations |
| BND-06 | Account to other contracts | Calls, ERC-1271 checks |
| BND-07 | User to pool | Commitments, proofs, encrypted notes |
| BND-08 | Project to user | Releases, documentation, announcements |
| BND-09 | Application of a developer to the Developer API | Access key, public keys, signatures, operations to prepare, results |
| BND-10 | Services to the node provider and the secret manager | Access key of the node provider, public data of the chain, secrets of the services |

## Threats to accounts and contracts

| ID | Threat | Adversary | Addressed by | Residual |
| --- | --- | --- | --- | --- |
| THR-101 | The classical key is derived from public data and used to authorize operations. | ADV-10 | CORE-004, WAL-001, WAL-002 | Low |
| THR-102 | A weakness in ML-DSA or its implementation allows forgery of the post-quantum component. | ADV-11 | CORE-004, CORE-107, WAL-010 | Low while the classical component is secure |
| THR-103 | The on-chain verifier accepts an invalid signature. | ADV-11 | CORE-301, CORE-302, CORE-303, release gate 2 | Medium |
| THR-104 | A component is omitted or a weaker path is used. | ADV-02, ADV-11 | CORE-006, CORE-013, WAL-002 | Low |
| THR-105 | A signature is replayed on another chain, account or for another purpose. | ADV-01 | CORE-007, WAL-003 | Low |
| THR-106 | An account is deployed at the expected address with other keys. | ADV-01 | WAL-009 | Low |
| THR-107 | The owner is deceived into approving a malicious upgrade. | ADV-02, ADV-03 | WAL-007, WAL-010, WAL-011, WAL-201 | Medium |
| THR-108 | A stolen recovery key replaces the account keys. | ADV-09 | WAL-005, WAL-011 | Medium for accounts that are not monitored |
| THR-109 | A holder of stolen account keys moves assets and cancels recovery. | ADV-03, ADV-08 | WAL-301, WAL-302 | High, see residual risks |
| THR-110 | A signature accepted through ERC-1271 is reused in an unintended context. | ADV-02 | CORE-007, CORE-014, WAL-204 | Low |
| THR-111 | Expensive verification is used to exhaust a bundler. | ADV-02 | API-106, WAL-008 | Medium for availability |
| THR-112 | Two contracts with the same address are created through a collision. | ADV-11 | WAL-009 | Low, platform limit described in decision 0020 |
| THR-113 | Keys of a hybrid account are used outside of it and weaken it. | ADV-11 | CORE-007, CORE-009 | Low |
| THR-114 | A collision of operation hashes is used to obtain a signature for another operation. | ADV-02, ADV-11 | CORE-018, WAL-205 | Low |

## Threats to the client

| ID | Threat | Adversary | Addressed by | Residual |
| --- | --- | --- | --- | --- |
| THR-201 | A website obtains a signature for an operation the user does not understand. | ADV-02 | WAL-201, WAL-202, WAL-203, WAL-204, WAL-205 | Medium |
| THR-202 | The user enters the backup phrase on a false page. | ADV-03 | WAL-308, GEN-109 | High |
| THR-203 | A malicious update is distributed through the extension store. | ADV-05, ADV-06 | WAL-306, GEN-004, GEN-106, GEN-107 | High |
| THR-204 | A dependency contains malicious code. | ADV-06 | GEN-002, GEN-003, WAL-303 | Medium |
| THR-205 | Malware reads keys while the wallet is unlocked. | ADV-08 | WAL-301, WAL-302 | High |
| THR-206 | The vault is taken from a locked device and attacked offline. | ADV-09 | CORE-011, WAL-301 | Medium, depends on the password |
| THR-207 | A node endpoint returns false balances or simulation results. | ADV-04 | WAL-107, WAL-207 | Medium |
| THR-208 | A lookalike address is selected from the transaction history. | ADV-02 | WAL-206 | Medium |
| THR-209 | Secrets remain in WebAssembly memory or leak through timing. | ADV-08, ADV-11 | CORE-102, CORE-103, CORE-306 | Medium |
| THR-210 | Weak randomness is used for keys. | ADV-11 | CORE-104 | Low |
| THR-211 | A faulty signing operation reveals information about a key. | ADV-08, ADV-11 | CORE-001, CORE-002, CORE-109 | Low |
| THR-212 | The companion application is replaced by a malicious version. | ADV-05 | WAL-307, WAL-201 | Medium, limited to deceptive requests |
| THR-213 | A website or another extension reaches key material. | ADV-02 | WAL-304, WAL-305 | Low |
| THR-214 | Endpoints link the network address of a user with accounts. | ADV-01, ADV-04 | GEN-201, GEN-204, WAL-107 | Medium |
| THR-215 | Crafted input stops Core or exhausts its memory. | ADV-02, ADV-04 | CORE-014, CORE-105, CORE-304 | Low |

## Threats to the API and bundler

| ID | Threat | Adversary | Addressed by | Residual |
| --- | --- | --- | --- | --- |
| THR-301 | The API or its node provider reports a false verification result or key state. | ADV-04, ADV-05 | API-002, API-003, API-104 | Medium for clients that skip local checks |
| THR-302 | The API prepares an operation different from the request. | ADV-05 | API-103, WAL-205 | Low |
| THR-303 | Access credentials of a client are stolen. | ADV-03, ADV-06 | API-106, API-107 | Low, no access to assets |
| THR-304 | Stored client data is disclosed. | ADV-05, ADV-12 | API-201, API-202, API-203 | Low |
| THR-305 | A client sends secret material by mistake. | ADV-04 | API-101, API-102 | Medium |
| THR-306 | Services become unavailable. | ADV-02, ADV-05 | API-106, GEN-401, WAL-008 | Low for access to assets |
| THR-307 | A bundler delays or withholds operations. | ADV-04, ADV-07 | WAL-008, WAL-107 | Medium |
| THR-308 | The key of a bundler is compromised. | ADV-05, ADV-10 | WAL-001, WAL-002 | Low, loss limited to the funds of the bundler |
| THR-309 | Recorded traffic is decrypted later. | ADV-01, ADV-10 | API-108 | Low |
| THR-310 | Crafted or expensive requests stop the API or exhaust its memory. | ADV-02 | API-106 | Low for access to assets |
| THR-311 | The server, its certificate key or its other secrets are taken over, and an attacker answers in place of the API. | ADV-05, ADV-06 | API-104, API-105, GEN-104, GEN-106 | Medium for clients that skip local checks |
| THR-312 | Errors or logs of the API disclose a part of a request. | ADV-05 | API-102, API-202, API-203 | Low |

## Threats to privacy

| ID | Threat | Adversary | Addressed by | Residual |
| --- | --- | --- | --- | --- |
| THR-401 | Encrypted notes stored on chain are decrypted later. | ADV-10 | PRV-101 | Low |
| THR-402 | A forged proof creates value inside the pool. | ADV-10, ADV-11 | PRV-102, PRV-106, PRV-107, PRV-110 | High until proofs are post-quantum |
| THR-403 | Deposits and withdrawals are linked by time or amount. | ADV-01 | PRV-002 | High |
| THR-404 | Discovery of notes reveals the recipient to a server. | ADV-04 | PRV-010 | Medium |
| THR-405 | A disclosure reveals more than intended. | ADV-12 | PRV-003, PRV-005, PRV-006 | Low |
| THR-406 | A user is forced to disclose. | ADV-12 | PRV-007 | High, cannot be prevented by design |
| THR-407 | Withdrawal is blocked by an operator. | ADV-05, ADV-07 | PRV-008 | Medium |
| THR-408 | The pool is used to conceal criminal proceeds. | ADV-03 | PRV-201, PRV-203 | Not rated, needs legal review |
| THR-409 | Parameters of a trusted setup are compromised. | ADV-11 | PRV-108 | Low |
| THR-410 | Spending authority is derived from public data. | ADV-10 | PRV-103, PRV-104 | Low |

## Threats to the project

| ID | Threat | Adversary | Addressed by | Residual |
| --- | --- | --- | --- | --- |
| THR-501 | Accounts of the project for repositories, registries, stores, domains or channels are taken over. | ADV-03, ADV-05 | GEN-001, GEN-106 | Medium |
| THR-502 | Signing keys for commits or releases are stolen. | ADV-06, ADV-08 | GEN-104, GEN-107 | Medium |
| THR-503 | The domain or website is taken over. | ADV-03 | GEN-108 | Medium |
| THR-504 | Users rely on protection that does not exist. | ADV-03 | GEN-301, GEN-302, GEN-303 | Medium |
| THR-505 | A false wallet, package, token or channel impersonates the project. | ADV-03 | GEN-109 | High |
| THR-506 | Release credentials are lost or held by one person only. | ADV-05, ADV-12 | GEN-110 | Medium |
| THR-507 | A vulnerability becomes public before a fix exists. | ADV-01 | GEN-102, GEN-103 | Medium |
| THR-508 | A malicious or altered version of Core is published to crates.io or npm. | ADV-05, ADV-06 | GEN-003, GEN-004, GEN-106, GEN-107 | Medium |

## Use of cryptography under quantum attack

| Use | Classical part | Post-quantum part | Effect of a quantum attack |
| --- | --- | --- | --- |
| Account authorization | ECDSA P-256 | ML-DSA-65 | Authorization holds while ML-DSA holds |
| Account recovery | None | SLH-DSA-SHA2-192s | Holds |
| Key derivation and vault | Symmetric | Symmetric | Holds with 256 bit secrets |
| Notes in the pool | ECDH on P-256 | ML-KEM-768 | Confidentiality holds while ML-KEM holds |
| Proofs in the pool | Not selected | Not selected | Depends on the proof system, see THR-402 |
| Operation hashes and addresses | Keccak-256 | Keccak-256 | Reduced margin, see decision 0020 |
| Transport to services | Elliptic curve key agreement | ML-KEM where supported | Confidentiality depends on the client and service |
| Certificates of services | ECDSA P-256 | None | A service can be impersonated. Clients check results locally, and assets stay protected by the account. |
| Bundler transactions | secp256k1 | None | Bundler funds at risk |
| Signatures of commits and releases | Ed25519 and ECDSA P-256 | None | Signatures can be forged. Hashes recorded earlier, in lock files and release notes, still identify genuine releases. |
| Elysium, bridges, parent chain | secp256k1 and BLS | None | See [network trust](network-trust.md) |

## Residual risks

These risks remain after all requirements are met. They are communicated to users where they affect them.

1. Elysium, its bridges and its parent chain rely on classical signatures and on a small group of operators.
2. Theft of both account keys gives full control. Recovery does not help in this case. Limits on transfers are not part of the first release and remain a candidate for a later one, as set in [decision 0033](../decisions/0033-account-structure.md).
3. A malicious extension update can reach users before it is detected.
4. Malware on an unlocked device can use the wallet.
5. Deposits and withdrawals of the shielded pool can be correlated.
6. Proofs with classical soundness would allow a quantum adversary to create value in the pool.
7. Forced disclosure cannot be prevented by technology.

## Open questions

| Question | Settled in |
| --- | --- |
| Can approval of sensitive operations be moved to a second factor, such as WebAuthn, without weakening the hybrid requirement? | Wallet in phase 4 |
| How are users of unattended accounts notified of pending recovery or upgrades without collecting personal data? | Wallet in phase 4 |

## Reviews

The model is reviewed at the start of each phase and after each relevant change, as required by GEN-101.

| Date | Occasion | Changes |
| --- | --- | --- |
| 2026-12-05 | Start of phase 2 | THR-215 and THR-508 added for crafted input to Core and for releases of Core in registries. AST-07, THR-501 and THR-505 extended to registries, packages and channels. Signatures of commits and releases added to the use of cryptography. The question on limits for transfers moved to the residual risks, as set in decision 0033. |
| 2026-12-26 | Start of phase 3 | THR-310, THR-311 and THR-312 added for exhaustion, takeover and disclosure through errors of the API. THR-301 extended to the node provider. Boundaries of the services BND-09 and BND-10 and the certificates of services added. The extension no longer uses the API, as set in decision 0054. |
