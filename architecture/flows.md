# Main flows

These sequences show how the components of the [system overview](overview.md) work together. They follow the accepted decisions. Steps whose exact form is not settled yet name the part of phase 1 that settles them.

## Account creation

```mermaid
sequenceDiagram
  actor Owner
  participant Ext as Extension
  participant Core as Core
  Ext->>Core: Create master secret
  Core-->>Ext: Backup phrase
  Ext->>Owner: Show backup phrase
  Owner->>Ext: Confirm phrase and set password
  Ext->>Core: Encrypt master secret
  Core-->>Ext: Vault
  Ext->>Core: Derive account key for chain, account 0, key 0
  Core-->>Ext: Public keys
  Ext->>Ext: Compute account address
  Ext->>Owner: Show account address
```

1. Core takes 256 bits from the cryptographic source of the browser, as required by CORE-104, and encodes them as the backup phrase of [decision 0025](../decisions/0025-backup-phrase.md). The encoding is defined in [phrases](../specs/phrases.md).
2. The extension stores only the vault of [decision 0026](../decisions/0026-key-vault.md), whose layout is defined in [vault](../specs/vault.md).
3. The address follows from the factory and the initial keys and settings, so it commits to them, as required by WAL-009. No transaction is needed to know it.
4. The owner funds the address with HYPE, for example from an existing wallet as described under migration.
5. The factory deploys the account at that address through the `initCode` of the first operation, as set in [decision 0033](../decisions/0033-account-structure.md). Any party can also deploy it earlier, with the same keys and settings. The recovery key can be part of the initial settings or can be added later.

## Operation

```mermaid
sequenceDiagram
  actor Owner
  participant App as Application
  participant Ext as Extension
  participant Core as Core
  participant Prep as Node endpoint
  participant Bundler as Bundler
  participant Entry as EntryPoint
  participant Account as Account
  participant Ver as Verifier
  App->>Ext: Request a transaction
  Ext->>Prep: Nonce, gas estimate, simulation
  Prep-->>Ext: Prepared operation
  Ext->>Owner: Decoded operation and balance changes
  Owner->>Ext: Confirm
  Ext->>Core: Encode operation and sign
  Core-->>Ext: Composite signature, checked before release
  Ext->>Bundler: User operation
  Bundler->>Entry: handleOps
  Entry->>Account: validateUserOp
  Account->>Account: SHA-512 of the encoding, ECDSA through 0x100
  Account->>Ver: ML-DSA-65 component
  Ver-->>Account: Valid
  Entry->>Account: Execute
  Entry-->>Bundler: Payment for gas from the funds of the account
```

1. The extension decodes the request and shows the operation, the expected balance changes and full addresses, as required by WAL-201 to WAL-206.
2. The extension prepares the operation through the node endpoint. The first release of the wallet does not use the Developer API, as set in [decision 0054](../decisions/0054-wallet-without-api.md). Other clients can prepare operations through it, as allowed by API-004. In every case Core encodes the operation on the device, and the extension signs only what the owner confirmed, as required by WAL-205, WAL-207 and API-103.
3. Core signs with the context for operations and verifies the signature before it releases it, as required by CORE-109.
4. The account computes `M'` of RFC 10073 from the whole operation and checks both components, as set in decisions [0023](../decisions/0023-composite-signature.md) and [0037](../decisions/0037-operation-encoding.md). The encoding is defined in [account signatures](../specs/account-signatures.md).
5. Verification and calldata cost about 1.76 million gas, as stated in [decision 0022](../decisions/0022-verifier-strategy.md). The account pays in HYPE, as required by WAL-104.
6. Without project services, the extension uses a node endpoint and a bundler chosen by the owner, or any externally owned account submits the operation to the EntryPoint directly, as described in [accounts and contracts](accounts.md#bundler). The classical key that pays for such a transaction cannot authorize anything in the account.

## Message signature

```mermaid
sequenceDiagram
  actor Owner
  participant App as Application
  participant Ext as Extension
  participant Core as Core
  participant Account as Account
  App->>Ext: Request an EIP-191 or EIP-712 signature
  Ext->>Owner: Origin and content
  Owner->>Ext: Confirm
  Ext->>Core: Sign the 32 byte hash
  Core-->>Ext: Composite signature
  Ext-->>App: Signature
  App->>Account: isValidSignature
  Account-->>App: Valid
```

* The extension shows the requesting origin, as required by WAL-204.
* Core signs the hash with the context for ERC-1271 messages, which names the chain and the account, so the signature cannot authorize an operation or be used for another account. Collision resistance is limited to the 256 bit hash, as documented in decision 0023.
* For accounts that are not deployed yet, the signature is wrapped as defined in ERC-6492, as recommended by WAL-006.

## Key rotation

1. Core derives the account key with the next key index, as set in [decision 0024](../decisions/0024-key-derivation.md).
2. The owner signs a change of keys with the current account key and the purpose for configuration changes.
3. The account checks the composite signature and replaces the public keys at once, as set in [decision 0034](../decisions/0034-pending-changes.md). The address stays the same, as required by WAL-004.

## Restoration from the backup phrase

1. The owner enters the phrase in the extension, the only place where it may be entered, as required by WAL-308.
2. Core checks the version and the checksum and rejects phrases in other formats, as required by CORE-021. A recovery phrase is recognized and refused, as set in [decision 0040](../decisions/0040-recovery-phrase.md).
3. The owner sets a new password, and the extension writes a new vault.
4. Core derives the key commitments for increasing account and key indexes. The extension finds the accounts that announced these commitments in their key events, through the node endpoint chosen by the owner. The key lookup of the Developer API offers the same search to other clients, as allowed by API-002.
5. The extension accepts an account only after it reads the current commitment from the account itself, as set in [decision 0036](../decisions/0036-account-discovery.md).

This also finds accounts that were recovered or that registered a recovery key at creation, whose addresses cannot be computed from the phrase. An account that has a recovery key in its initial settings and is not deployed yet is found only with both phrases. The procedure is defined in [account keys](../specs/account-keys.md#discovery). The search stops after 20 consecutive unused account indexes, as set in [decision 0050](../decisions/0050-discovery-stop-rule.md) and described in the [wallet design](wallet.md#restoration-of-accounts).

## Registration of the recovery key

1. Core generates a recovery secret from independent entropy and encodes it as the recovery phrase, as set in [decision 0040](../decisions/0040-recovery-phrase.md). This happens in the extension. The owner writes the phrase on paper and confirms it, as set in [decision 0051](../decisions/0051-recovery-phrase-handling.md).
2. Core derives the recovery key as defined in [key derivation](../specs/key-derivation.md#recovery-key). Only its public key reaches the extension, which stores neither the phrase nor the secret.
3. The public key is part of the initial settings of a new account, or the owner registers it later with a composite signature and the purpose for configuration changes, as set in [decision 0033](../decisions/0033-account-structure.md).
4. The account stores the public key and announces it in an event, as set in [decision 0041](../decisions/0041-recovery-key-event.md). A registration after initialization also increases the recovery counter.
5. If the same recovery phrase is registered for a second account, the wallet warns that the two accounts become linked in public.

## Recovery with the recovery key

```mermaid
sequenceDiagram
  actor Owner
  participant New as New extension
  participant Device as Core in the new extension
  participant Sender as Any sender
  participant Account as Account
  participant Old as Extension with current keys
  New->>New: New master secret and account key
  Device-->>New: Recovery public key from the phrase
  New->>New: Find the account through the recovery key event
  New->>Device: Recovery request with the new public keys
  Device-->>New: SLH-DSA-SHA2-192s signature
  New->>Sender: Signed request
  Sender->>Account: Transaction with the request
  Account->>Account: Verify, record, start the delay
  Old-->>Owner: Warning about the pending request
  alt Request is not genuine
    Owner->>Old: Cancel
    Old->>Account: Cancellation with a composite signature
  else No cancellation during the delay
    Sender->>Account: Completion after the delay
    Account->>Account: New account key, other pending changes cancelled
  end
```

1. The owner enters the recovery phrase in the new extension. Core derives the recovery key from the phrase in one call, as set in [decision 0075](../decisions/0075-recovery-request-in-one-call.md). The new extension finds the account through the recovery key event, as defined in [account keys](../specs/account-keys.md#from-the-recovery-phrase), so neither the backup phrase nor the address is needed.
2. The request names the account, the chain, the recovery counter of the account and the new public keys. It is signed with the recovery key of [decision 0011](../decisions/0011-recovery.md). Its format is defined in [recovery request](../specs/recovery-request.md).
3. The signature has 16,224 bytes and does not fit into a user operation of the canonical mempool. Any party submits it as a regular transaction. Verification needs about 25.7 million gas, below the limit of 32 million, as measured for [decision 0027](../decisions/0027-recovery-parameters.md).
4. The delay of the account applies, between 3 and 30 days, as required by WAL-012.
5. A pending request is visible on chain, and a wallet that holds the current keys warns about it, as required by WAL-011.
6. After the delay, any party completes the request. The new account key takes effect, and a pending upgrade or change of the delay is cancelled, as set in [decision 0034](../decisions/0034-pending-changes.md).

The request is signed in the new extension, so it does not move between devices.

## Upgrade of the account

```mermaid
sequenceDiagram
  actor Owner
  participant Ext as Extension
  participant Core as Core
  participant Account as Account
  participant Sender as Any sender
  Owner->>Ext: Choose new account code
  Ext->>Core: Sign the upgrade
  Core-->>Ext: Composite signature
  Ext->>Account: Upgrade request
  Account->>Account: Record and start the delay
  Ext-->>Owner: Pending upgrade
  Sender->>Account: Completion after the delay
  Account->>Account: New implementation
```

* The owner is the only party that can request an upgrade, as required by WAL-007. The project has no role in it.
* The upgrade request is an operation of the account signed with the purpose for configuration changes. It is submitted like any other operation. The diagram leaves out the bundler and the EntryPoint.
* An upgrade can be cancelled with a composite signature until it is completed, as required by WAL-010.
* After the delay, any party completes the upgrade. While a recovery request is pending, the upgrade cannot be completed, as set in [decision 0034](../decisions/0034-pending-changes.md).
* A change of verifier, for example to a Stylus verifier, uses this flow, as set in [decision 0022](../decisions/0022-verifier-strategy.md).

## Migration from an existing wallet

1. The extension shows the address of the new account and lists the assets that the old address holds, read through a node endpoint.
2. The owner moves the assets with transactions signed in the old wallet. The extension never asks for the old private key, as set in [decision 0013](../decisions/0013-wallet-first-release.md).
3. The extension reports assets and positions that were not moved, as required by WAL-105 and WAL-106.
