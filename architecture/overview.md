# System overview

This document shows the parts of Quansium, what each part is responsible for, where it runs and which keys exist. It follows the accepted decisions and does not add new ones. Points that are still open are named together with the part of phase 1 that settles them.

## Context

```mermaid
flowchart LR
  owner([Account owner])
  developer([Application developer])
  app[Decentralized application]
  subgraph quansium [Quansium]
    wallet[Wallet]
    contracts[Account contracts and verifiers]
    services[Developer API and bundler]
    sdk[Core and SDK]
  end
  subgraph elysium [Elysium]
    entry[EntryPoint]
    precompile[P-256 precompile]
  end
  rpc[Node endpoint]
  store[Extension store]
  owner --> wallet
  app --> wallet
  developer --> sdk
  developer --> services
  wallet --> rpc
  wallet --> services
  services --> entry
  entry --> contracts
  contracts --> precompile
  store --> wallet
```

| External system | Used for | Trust |
| --- | --- | --- |
| Elysium mainnet and testnet, chain IDs 99901 and 99801 | Execution of accounts, ordering by the sequencer, settlement to HyperEVM | [Network trust](../security/network-trust.md) |
| ERC-4337 EntryPoint 0.9 deployed on Elysium | Validation and execution of user operations | ASM-08. The version is selected in [decision 0032](../decisions/0032-entrypoint-version.md). |
| P-256 precompile at `0x100` | Verification of the ECDSA component, see [decision 0023](../decisions/0023-composite-signature.md) | Part of the network |
| Node endpoints | Reading state, estimating gas and sending transactions | Chosen by the user, see WAL-107 |
| Bundlers of other providers | Submitting user operations | Optional. Their limits may reject Quansium accounts, see [decision 0022](../decisions/0022-verifier-strategy.md). |
| Decentralized applications | Requests for connections, operations and message signatures | Untrusted, see BND-01 |
| Extension store | Distribution of the wallet | Critical, see [decision 0018](../decisions/0018-extension-wallet.md) |

## Components

```mermaid
flowchart TB
  subgraph device [User device]
    ext[Browser extension]
    wasm[Core in WebAssembly]
    vault[(Vault)]
    companion[Companion web application]
  end
  subgraph project [Project infrastructure]
    api[Developer API]
    bundler[Bundler]
  end
  subgraph chain [Elysium]
    entry[EntryPoint]
    factory[Account factory]
    account[Account]
    verifiers[ML-DSA-65 and SLH-DSA verifiers]
    pool[Shielded pool, phase 5]
  end
  companion --> ext
  ext --> wasm
  ext --> vault
  ext --> api
  ext --> bundler
  bundler --> entry
  entry --> factory
  entry --> account
  account --> verifiers
  account --> pool
```

| Component | Product | Runs on | Responsibility | Secrets | Repository | Phase |
| --- | --- | --- | --- | --- | --- | --- |
| Core | Core | Extension, systems of developers, project services | Composite and SLH-DSA signatures, key derivation, backup phrase, vault, encodings | Processes secrets in memory | `core` | 2 |
| SDK for Rust and TypeScript | Core | Applications of developers, browsers, Node.js | Public interface of Core, verification and encodings for other projects | Keys of the application that uses it, if any | `core` | 2 |
| Browser extension | Wallet | Browser of the user | The only client that holds keys and signs, decodes requests, shows what is signed | Vault with the master secret | `wallet` | 4 |
| Companion web application | Wallet | Browser of the user, served by the project | Optional views. Connects to the extension like any application. | None | `wallet` | 4 |
| Account | Wallet | Elysium | Validation of composite signatures, nonces, ERC-1271, recovery, delayed upgrades | None, holds public key state | `contracts` | 4 |
| Account factory | Wallet | Elysium | Deployment of accounts at addresses that commit to the initial keys and settings | None | `contracts` | 4 |
| Verifiers | Wallet | Elysium | Verification of the ML-DSA-65 and SLH-DSA-SHA2-192s components behind one interface | None | `contracts` | 4 |
| Bundler | Wallet | Project infrastructure | Submission of user operations with limits that accept Quansium accounts. An existing open source bundler, see [decision 0035](../decisions/0035-bundler.md). | Key that pays for gas | `api` | 4 |
| Developer API | Developer API | Project infrastructure | Verification, read-only key lookup, preparation of operations | Access credentials of clients, stored as keyed hashes | `api` | 3 |
| Shielded pool and privacy client | Privacy | Elysium and extension | Private transfers with selective disclosure | Note and encryption keys | `privacy` | 5 |

The verifiers are forks of existing Solidity code, as set in [decision 0028](../decisions/0028-solidity-verifiers.md). A Stylus verifier with the same interface may replace them through a delayed upgrade, as set in [decision 0022](../decisions/0022-verifier-strategy.md). The contracts and the bundler are described in [accounts and contracts](accounts.md). Core and the SDK are described in [Core and SDK](core.md), and the extension in [wallet extension](wallet.md).

## Rules that shape the structure

* Keys exist only in the browser extension. The companion application and all services receive public data and signed results only. See WAL-307 and API-101.
* Every operation and every change of keys, settings or code requires a composite signature. The only exception is a recovery request signed with the SLH-DSA recovery key, which can only replace account keys after a delay. See [decision 0007](../decisions/0007-hybrid-authorization.md) and [decision 0011](../decisions/0011-recovery.md).
* The account contract is the only source of truth for keys. See API-003.
* The project has no role in accounts and cannot upgrade them. See WAL-007.
* Accounts stay usable without project services. Any externally owned account can submit operations to the EntryPoint directly, and the user chooses the node endpoint and the bundler. See WAL-008, WAL-107 and GEN-401.
* The hash that is signed is computed on the device from the operation that the user confirmed, also when the Developer API prepared the operation. See WAL-207 and API-103.

## Repositories

| Repository | Components | Status |
| --- | --- | --- |
| `docs` | Specifications, security model, decisions, architecture | Active |
| `core` | Core and SDK. Until phase 2 only the library evaluation. | Active since phase 1, see [decision 0030](../decisions/0030-library-evaluation.md) |
| `contracts` | Account, factory, verifiers. Until phase 4 only measurements. | Active since phase 1 |
| `api` | Developer API, configuration and deployment of the bundler | Created in phase 3 |
| `wallet` | Browser extension and companion application | Created in phase 4 |
| `privacy` | Shielded pool and privacy client | Created in phase 5 |

Repositories exchange code through versioned releases, as set in [decision 0005](../decisions/0005-repository-structure.md). Core is a dependency of the wallet, the Developer API and the privacy code. The contracts use test vectors produced with Core to check on-chain verification against it, as set in decision 0028.

## Deployment

```mermaid
flowchart LR
  subgraph user [User device]
    browser[Browser with extension and Core]
  end
  subgraph infra [Project infrastructure]
    api[Developer API]
    bundler[Bundler]
  end
  subgraph third [Third parties]
    rpc[Node endpoints]
    other[Other bundlers]
  end
  subgraph chain [Elysium]
    contracts[EntryPoint, factory, accounts, verifiers]
  end
  browser --> api
  browser --> bundler
  browser --> rpc
  browser --> other
  api --> rpc
  bundler --> contracts
  other --> contracts
  rpc --> contracts
```

| Location | What runs there | Requirements |
| --- | --- | --- |
| User device | Extension with Core in WebAssembly and the vault | No telemetry, no code loaded after installation, see GEN-201 and WAL-303 |
| Project infrastructure | Developer API and bundler | Defined as code, secrets in a secret manager, see GEN-402 and GEN-104 |
| Third parties | Node endpoints and other bundlers | Contacted services are listed with the data they receive, see GEN-204 |
| Elysium | Contracts of Quansium and the EntryPoint | No personal data written by project services, see GEN-203 |

Hosting location and whether the project operates its own Elysium node are set later in phase 1. The bundler needs a node that allows tracing, as described in [accounts and contracts](accounts.md#bundler).

## Keys

```mermaid
flowchart TB
  entropy[256 bits from the system source] --> master[Master secret]
  master --> phrase[Backup phrase, 25 words]
  master --> vault[(Vault, Argon2id and AES-256-GCM)]
  master --> hkdf[HKDF-SHA-512 with one info value per key]
  hkdf --> seed[32 byte ML-DSA-65 seed]
  hkdf --> bits[384 bits for P-256]
  hkdf --> enc[Encryption keys, phase 5]
  seed --> mldsa[ML-DSA-65 key pair]
  bits --> p256[P-256 key pair]
  mldsa --> composite[Composite account key]
  p256 --> composite
  independent[256 independent bits] --> rsecret[Recovery secret]
  rsecret --> rphrase[Recovery phrase, 25 words]
  rsecret --> rhkdf[HKDF-SHA-512]
  rhkdf --> recovery[SLH-DSA-SHA2-192s recovery key]
```

| Key | Algorithm | Origin | Stored | Authorizes |
| --- | --- | --- | --- | --- |
| Account key | ML-DSA-65 with ECDSA P-256 as in RFC 10073 | Derived from the master secret per chain, account and key index, see [decision 0024](../decisions/0024-key-derivation.md) and [key derivation](../specs/key-derivation.md) | Master secret in the vault and in the backup phrase. A commitment to the public keys in the account. | Operations, ERC-1271 messages and changes of keys, settings and code |
| Recovery key | SLH-DSA-SHA2-192s | Derived from a recovery secret with independent entropy, see decisions [0011](../decisions/0011-recovery.md) and [0040](../decisions/0040-recovery-phrase.md) | Recovery phrase, kept offline. The medium is set in the wallet design. The public key in the account. | Replacement of account keys after the delay only |
| Encryption keys | Set in phase 5 | Derived under their own purposes, see [decision 0029](../decisions/0029-hybrid-key-encapsulation.md) | Not stored, derived from the master secret when needed | Access to private notes |
| Bundler key | ECDSA secp256k1 | Project infrastructure | Secret manager | Payment of gas for submitted operations. Its loss affects only the funds of the bundler, see THR-308. |

Each signature with the account key names its purpose in the context of RFC 10073, so a signature for one purpose cannot be used for another, as set in decision 0023. The context also names the chain and the account, as set in [decision 0038](../decisions/0038-signature-context.md). The values are defined in [account signatures](../specs/account-signatures.md).

The derivation of keys, the two phrases and the vault are specified in [key derivation](../specs/key-derivation.md), [phrases](../specs/phrases.md) and [vault](../specs/vault.md).

## Open points

| Point | Settled in |
| --- | --- |
| Hosting, own node, services of the Developer API and their use by the wallet | Phase 1 |
| Boundaries of the privacy module | Phase 1 |
