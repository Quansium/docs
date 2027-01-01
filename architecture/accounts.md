# Accounts and contracts

This document describes the contracts of the wallet on Elysium and the bundler that submits their operations. It follows decisions [0032](../decisions/0032-entrypoint-version.md) to [0035](../decisions/0035-bundler.md) and the earlier decisions they build on. Byte formats are defined in the [specifications](../specs/README.md).

## Contracts

```mermaid
flowchart TB
  entry[EntryPoint 0.9]
  creator[SenderCreator]
  factory[Account factory]
  proxy[Account, ERC-1967 proxy]
  impl[Account implementation]
  mldsa[ML-DSA-65 verifier]
  keccak[SHAKE256 contract]
  slh[SLH-DSA-SHA2-192s verifier]
  p256[P-256 precompile at 0x100]
  sender([Any sender])
  entry --> creator
  creator --> factory
  factory --> proxy
  entry --> proxy
  sender --> proxy
  proxy -. delegatecall .-> impl
  proxy --> p256
  proxy --> mldsa
  mldsa --> keccak
  proxy --> slh
```

| Contract | Instances | Deployed by | Code can change | State |
| --- | --- | --- | --- | --- |
| EntryPoint 0.9 | One per chain at its canonical address | Third party | No | Deposits and nonces of accounts |
| SenderCreator | One, created by the EntryPoint | EntryPoint | No | None |
| Account factory | One for each implementation version | Project | No | None |
| Account | One per account | Factory | Only by its owner, through a delayed upgrade | Keys, settings and pending changes |
| Account implementation | One for each version | Project | No | None. It cannot be used as an account. |
| ML-DSA-65 verifier with its SHAKE256 contract | One for each version | Project | No | None |
| SLH-DSA-SHA2-192s verifier | One for each version | Project | No | None |
| P-256 precompile | Part of the network | Network | With the network | None |

* Contracts deployed by the project have no owner, administrator or pause function, as set in [decision 0033](../decisions/0033-account-structure.md). After deployment, the project has no role in them.
* The addresses of the EntryPoint and of the verifiers are fixed in the implementation. A change of either requires a new implementation and an upgrade by the owner, as set in decisions [0022](../decisions/0022-verifier-strategy.md) and 0032.
* The verifiers are forks of existing code, as set in [decision 0028](../decisions/0028-solidity-verifiers.md).

## State of an account

| Item | Content | Changed by |
| --- | --- | --- |
| Account key | Commitment to the expanded ML-DSA-65 key and to the P-256 public key | Key rotation or completed recovery |
| Recovery key | SLH-DSA-SHA2-192s public key of 48 bytes, or none | Adding, replacing or removing the recovery key |
| Recovery counter | Number that each recovery request must contain | Cancelled or completed recovery, change of the recovery key |
| Delay | Between 3 and 30 days, 7 days for new accounts | Completed change of the delay |
| Pending recovery | New account key and the time from which it can be completed | Recovery request, cancellation, completion |
| Pending upgrade | New implementation and the time from which it can be completed | Upgrade request, cancellation, completion |
| Pending change of the delay | New delay and the time from which it can be completed | Request, cancellation, completion |
| Implementation | Address in the ERC-1967 slot of the proxy | Completed upgrade |
| Nonces | Kept by the EntryPoint | Each user operation |

* The state is kept in a namespaced storage location as defined in [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201). A new implementation reads the same location or migrates it during the upgrade.
* All items can be read through view functions, and every change emits an event. The wallet uses them to warn about pending changes, as required by WAL-011.
* Each new account key is announced by an event with its commitment as a topic, so a wallet can find the account from the backup phrase, as set in [decision 0036](../decisions/0036-account-discovery.md).
* Each new recovery key is announced by an event with an identifier of the key as a topic, so a wallet can find the account from the recovery phrase alone, as set in [decision 0041](../decisions/0041-recovery-key-event.md).
* The account stores a SHA-256 commitment instead of the expanded ML-DSA-65 key and the P-256 key. Both keys are supplied with every signature, as set in decisions 0028 and [0039](../decisions/0039-key-commitment.md). The formats are defined in [account keys](../specs/account-keys.md).

## Functions

| Function | Caller | Authorization | Effect |
| --- | --- | --- | --- |
| `validateUserOp` | EntryPoint | Composite signature with the purpose that matches the call | Validation of a user operation and payment of the missing funds to the EntryPoint |
| `execute`, `executeBatch` | EntryPoint after validation | Purpose for operations | Calls to other contracts and transfers of HYPE. A call to the account itself is rejected. |
| `rotateAccountKey`, `setRecoveryKey`, `cancelRecovery`, `requestUpgrade`, `cancelUpgrade`, `requestDelayChange`, `cancelDelayChange` | EntryPoint after validation | Purpose for configuration changes | Key rotation, change of the recovery key, requests for an upgrade or a change of the delay, cancellations |
| `isValidSignature` of ERC-1271 | Any party | Composite signature with the purpose for messages | Returns whether a message signature is valid |
| `requestRecovery` | Any party in a regular transaction | SLH-DSA-SHA2-192s signature with the recovery key | Records a pending recovery |
| `completeRecovery`, `completeUpgrade`, `completeDelayChange` | Any party | Delay passed and, for an upgrade or a change of the delay, no pending recovery | Applies the pending change |
| View functions | Any party | None | State and pending changes |

The validation selects the purpose from the function that the user operation calls. A user operation that calls any other function of the account is rejected. Applications can therefore request ordinary operations but cannot reach the configuration functions through them. The function identifiers are listed in [account signatures](../specs/account-signatures.md#selection-of-the-purpose).

The factory has `createAccount`, `addressOf` and the event `AccountCreated`. The contracts are kept in the [`contracts` repository](https://github.com/Quansium/contracts/tree/main/src).

## Validation of a user operation

```mermaid
sequenceDiagram
  participant Entry as EntryPoint
  participant Account as Account
  participant P256 as P-256 precompile
  participant Ver as ML-DSA-65 verifier
  Entry->>Account: validateUserOp
  Account->>Account: Check the caller and select the purpose
  Account->>Account: Check the supplied key against the commitment
  Account->>Account: Encode the operation and compute M' with SHA-512
  Account->>P256: ECDSA component
  P256-->>Account: Valid
  Account->>Ver: ML-DSA-65 component with the expanded key
  Ver-->>Account: Valid
  Account->>Entry: Missing funds
  Account-->>Entry: Validation result
```

1. The account accepts the call only from the EntryPoint.
2. The signature field holds the expanded ML-DSA-65 key and the composite signature. The account rejects a key that does not match its commitment.
3. The account encodes the whole operation as `M` and computes `M'` of RFC 10073 with the context of the purpose, which also names the chain and the account, as set in decisions [0023](../decisions/0023-composite-signature.md), [0037](../decisions/0037-operation-encoding.md) and [0038](../decisions/0038-signature-context.md). The encoding is defined in [account signatures](../specs/account-signatures.md).
4. Both components must be valid. If a signature is not valid, the account returns the failure value of ERC-4337 instead of reverting. Other errors revert.
5. The account pays the missing funds for gas to the EntryPoint in HYPE, as required by WAL-104. No paymaster is used in the first release. The encoding leaves out the signature of a paymaster in the same way as the EntryPoint, so one can be added later.

Validation and calldata cost about 1.76 million gas, as stated in decision 0022. Each 128 bytes of the encoded operation add about 52,400 gas, as stated in decision 0037.

## Configuration changes

| Change | Takes effect | Side effect |
| --- | --- | --- |
| Rotation of the account key | At once | Cancels every pending change |
| Adding, replacing or removing the recovery key | At once | Cancels a pending recovery request |
| Cancellation of a pending change | At once | Increases the recovery counter if a recovery request is cancelled |
| Change of the delay | After the current delay, when no recovery request is pending | None |
| Upgrade | After the delay, when no recovery request is pending | None |
| Recovery | After the delay | Replaces the account key and cancels the pending upgrade and the pending change of the delay |

These rules are set in decisions [0034](../decisions/0034-pending-changes.md) and [0091](../decisions/0091-rotation-cancels-pending-changes.md). Each kind of pending change can exist only once at a time. Every change that takes effect at once requires a composite signature with the purpose for configuration changes.

### Recovery request

```mermaid
stateDiagram-v2
  state "No request" as none
  state "Pending" as pending
  state "Ready" as ready
  [*] --> none
  none --> pending: Request signed with the recovery key
  pending --> ready: Delay passed
  pending --> none: Cancellation with the account key
  pending --> none: Rotation of the account key or change of the recovery key
  ready --> none: Cancellation with the account key
  ready --> none: Rotation of the account key or change of the recovery key
  ready --> none: Completion by any party
```

* The request contains the account, the chain ID, the recovery counter and the new account key. It is signed with the recovery key, as set in [decision 0011](../decisions/0011-recovery.md). The format is defined in [recovery request](../specs/recovery-request.md).
* Any party submits it as a regular transaction. It uses about 21.2 million gas, and its calldata adds about 300,000. This is below the limit of 32 million gas per transaction. The gas was measured with a [recovery request of Core](https://github.com/Quansium/contracts/blob/main/test/AccountCore.t.sol) in Foundry 1.10.1 and differs slightly between signatures. The verifier measured for [decision 0027](../decisions/0027-recovery-parameters.md) needs about 25.7 million gas.
* The account rejects the request if it has no recovery key, if a request is already pending, if the counter does not match or if the signature is not valid.
* The recovery key cannot authorize anything else.
* A pending request does not restrict operations signed with the current account key.

### Upgrade and change of the delay

```mermaid
stateDiagram-v2
  state "No request" as none
  state "Pending" as pending
  state "Ready" as ready
  [*] --> none
  none --> pending: Request with the account key
  pending --> ready: Delay passed
  pending --> none: Cancellation with the account key
  pending --> none: Rotation of the account key or completion of a recovery request
  ready --> none: Cancellation with the account key
  ready --> none: Rotation of the account key or completion of a recovery request
  ready --> none: Completion by any party while no recovery request is pending
```

* An upgrade replaces the implementation of the proxy. Before the replacement, the account checks that the new implementation reports the ERC-1967 implementation slot. This guards against a mistake that would leave the account without an upgrade function. It does not prove that the new code is safe.
* The check runs when the upgrade is requested and again when it is completed. The completion carries no data, so a new implementation that needs another state migrates it when the account is used for the first time.
* A change of the delay must stay between 3 and 30 days. It takes effect after the delay that was in force when it was requested, as set in decision 0027.
* The owner is the only party that can request either change, as required by WAL-007.

## Deployment of accounts

* The factory deploys the proxy with `CREATE2`. The address depends on the factory, the implementation and the initial settings, which are the account key and the optional recovery key, as required by WAL-009. The computation is defined in [account keys](../specs/account-keys.md#address-of-an-account). The proxy is created and initialized in the same call, so it cannot be initialized with other values.
* The first user operation carries the call to the factory in its `initCode`. The EntryPoint 0.9 ignores it if the account already exists.
* Any party can call the factory. For an existing account, the call returns the address and changes nothing.
* The factory emits `AccountCreated` with the address of each account it creates, so a wallet can confirm that an account comes from a released factory.
* Before deployment, the address can receive HYPE and tokens. Message signatures for it are wrapped as defined in [ERC-6492](https://eips.ethereum.org/EIPS/eip-6492), as recommended by WAL-006.

The call of `createAccount` uses about 155,000 gas for an account without a recovery key and about 180,000 gas with one. The values were measured in Foundry 1.10.1 with cold access to the factory and the implementation. They exclude the base cost and the calldata of the transaction.

## Message signatures

* `isValidSignature` checks a composite signature over the 32 byte hash supplied by the caller, with the purpose for messages. Its context names the chain and the account. The signature field holds the expanded key and the composite signature, as for operations.
* The check costs about as much gas as the validation of an operation. Applications that call it with a gas allowance below this cost reject Quansium signatures. This is part of the known limitations in the [wallet requirements](../requirements/wallet.md).

## Bundler

```mermaid
flowchart LR
  ext[Extension] --> bundler[Bundler]
  bundler --> node[Node with tracing]
  node --> entry[EntryPoint 0.9]
  eoa([Externally owned account of any party]) --> entry
  other[Other bundler with sufficient limits] --> entry
```

* The project operates an existing open source bundler with its own limits, as set in [decision 0035](../decisions/0035-bundler.md). The bundler is selected after a trial on Elysium testnet at the start of phase 4. Its configuration and deployment are kept in the `api` repository.
* The limits accept the measured gas and size of Quansium operations. Admission rules that protect the bundler against expensive operations, see THR-111, are set during the trial.
* The bundler runs without tracing and admits only Quansium accounts without a paymaster. It reaches Elysium through a node provider with an access key, as set in [decision 0052](../decisions/0052-bundler-without-tracing.md). Its operation is described in the [Developer API and infrastructure](api.md#bundler).
* Without this bundler, the extension submits operations through another bundler chosen by the user, as required by WAL-107. Any externally owned account can also call `handleOps` of the EntryPoint directly. The EntryPoint 0.9 does not accept this call from a contract.

## Threats addressed

| Threat | How the design responds |
| --- | --- |
| THR-104, weaker path | Validation always checks both components. Configuration functions are reachable only with the purpose for configuration changes. |
| THR-105, replay | The context of each signature names its purpose, chain and account, and the EntryPoint checks nonces. Recovery requests contain the chain, the account and the recovery counter. |
| THR-106, other keys at the address | The address commits to the implementation and the initial settings. |
| THR-107, deceptive upgrade | Upgrades take effect after the delay, can be cancelled and are held back while a recovery request is pending. Rotation of the account key cancels them. |
| THR-108, stolen recovery key | The owner changes the recovery key during the delay, which also cancels the request. Cancelling alone leaves the stolen key in place. |
| THR-109, stolen account key | Not addressed by the contracts. A holder of the account key can move assets and cancel recovery. The client measures of the threat model apply. |
| THR-111, exhaustion of the bundler | Admission only for Quansium accounts without a paymaster, as set in decision 0052, and limits of the bundler, set during the trial. |

## Known limitations

* The account has no limits on transfers. A party that obtains both components of the account key, for example through malware on the device, can move all assets in one operation. A later implementation with [transfer limits](transfer-limits.md) is designed in [decision 0090](../decisions/0090-transfer-limits.md).
* The account has no functions for the receiver checks of ERC-721 and ERC-1155, so safe transfers of such tokens to it fail. NFT support is outside the scope of the first release, see the [wallet requirements](../requirements/wallet.md#out-of-scope).
* A pending change that is ready does not expire. Any party can complete it until the owner cancels it, so the wallet warns about it, as required by WAL-011.
* The implementation works only behind the proxy of the factory. An externally owned account that delegates to it through [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) has no initial keys, and any party could set them.
* Modules and session keys are not supported. The first release uses no paymaster.
* Accounts that register the same recovery key are linked in public, because each of them stores the public key. The wallet warns about this, as set in [decision 0040](../decisions/0040-recovery-phrase.md).

## Open points

| Point | Settled in |
| --- | --- |
| Selected bundler, its limits and admission rules | Trial at the start of phase 4 |
| Gas of complete operations through the EntryPoint | Measurements on Elysium testnet in phase 4 |
