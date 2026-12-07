# Wallet extension

This document describes the browser extension of Quansium Wallet: its components, where Core runs, storage, connections to applications, locking, the restoration of accounts, the phrases and the external services. It follows decisions [0048](../decisions/0048-core-in-offscreen-document.md) to [0051](../decisions/0051-recovery-phrase-handling.md) and the earlier decisions they build on, in particular [0018](../decisions/0018-extension-wallet.md) and [0044](../decisions/0044-session-handles.md). The flows of the wallet are shown in the [main flows](flows.md), and the contracts in [accounts and contracts](accounts.md).

## Components

```mermaid
flowchart LR
  subgraph page [Website]
    app[Application]
    provider[Provider in the main world]
  end
  subgraph ext [Extension]
    cs[Content script]
    sw[Service worker]
    win[Wallet window]
    subgraph off [Offscreen document]
      worker[Worker with Core]
    end
    store[(Local storage of the extension)]
  end
  rpc[Node endpoint]
  bundler[Bundler]
  app --> provider
  provider --> cs
  cs --> sw
  win --> sw
  win --> worker
  sw --> worker
  sw --> store
  sw --> rpc
  sw --> bundler
```

Arrows point from the party that sends a request to the party that receives it.

| Component | Runs in | Holds | Accepts messages from |
| --- | --- | --- | --- |
| Provider | Main world of each page | Nothing secret. Offers the interface of EIP-1193 and announces it through EIP-6963. | The application on the page |
| Content script | Isolated world of each page | Nothing secret | The provider on the same page |
| Service worker | Background of the extension | Pending requests and connection permissions. No secrets and no session. | Content scripts, the wallet window, the offscreen document |
| Wallet window | Extension page | Input of the user while it is entered, session handles, public data | The service worker |
| Offscreen document | Hidden extension page with the reason `WORKERS` | Nothing beyond the worker it starts | The service worker and the wallet window |
| Worker with Core | Dedicated worker of the offscreen document | The only WebAssembly instance of Core with sessions | The offscreen document |

* The service worker sends all network requests. Core sends none.
* Requests that need a decision of the user open the wallet window, which shows the origin and the decoded content, as required by WAL-201 to WAL-207.
* Content scripts and pages never reach key material, as required by WAL-304. The offscreen document ignores messages from content scripts, which can also send extension messages.

## Where Core runs

* The offscreen document starts one dedicated worker, which holds the instance of Core that opens sessions, as set in [decision 0048](../decisions/0048-core-in-offscreen-document.md). Chrome sets no lifetime limit for an offscreen document with the reason `WORKERS`.
* A session ends when the user locks the wallet, when the automatic lock takes effect, when the browser closes and when the extension is updated or reloaded.
* The worker passes one call at a time to the instance. A trap of the instance ends all sessions, and the worker creates a new instance, as described in the [Core design](core.md#webassembly-boundary).
* Other instances of Core, for example in the wallet window, use only functions without secrets, such as encodings, addresses and verification.
* From phase 5, the privacy client runs in the same extension and uses the same worker and sessions, as set in [decision 0056](../decisions/0056-privacy-client-in-wallet.md) and outlined in the [privacy module](privacy.md).

## Supported browsers

* The first release supports Chrome and browsers based on Chromium, such as Edge and Brave, on desktop computers, as set in [decision 0049](../decisions/0049-supported-browsers.md).
* A browser is listed as supported only after the tests of the extension pass in it.
* Firefox and Safari are evaluated after the first release.

## Storage

| Data | Location | Protection | Kept until |
| --- | --- | --- | --- |
| Vault | Local storage of the extension | Argon2id and AES-256-GCM, as defined in the [vault](../specs/vault.md) | The user removes the wallet |
| Settings: node endpoint, bundler, time of the automatic lock | Local storage of the extension | None, not secret | The user changes them |
| Found accounts: chain, account index, current key index, address | Local storage of the extension | None. Anyone who can read the browser profile learns the addresses. | The user removes the account or the wallet |
| Connected origins and the accounts each one may see | Local storage of the extension | None, not secret | The user disconnects the origin |

* The session storage of the extension holds nothing secret, as set in decision 0044.
* Balances and the history of transactions are read from the node endpoint when they are shown and are not stored, in line with GEN-202.
* The phrases, the master secret and the recovery secret are never stored outside the vault.

## Connections to applications

* The provider implements EIP-1193 and announces the wallet through EIP-6963, as required by WAL-103. It holds no state beyond the current request.
* An origin sees accounts only after the user connects it in the wallet window. The user chooses which accounts the origin sees and can disconnect it at any time.
* Message signatures follow EIP-191 or EIP-712 and show the requesting origin, as required by WAL-204. Signatures of accounts that are not deployed are wrapped as defined in ERC-6492, as described in [accounts and contracts](accounts.md#deployment-of-accounts).
* WalletConnect, required by WAL-103, uses a relay operated by a third party. Its configuration and the data it receives are checked when it is integrated in phase 4.

## Locking

* The user unlocks the wallet with the password in the wallet window. The password goes to the worker of Core, which opens the vault and returns a session handle, as described in the [Core design](core.md#sessions).
* The wallet locks automatically after a period without actions of the user, as required by WAL-302. The default is 15 minutes, and the user can choose between 1 and 60 minutes.
* On lock, Core closes the session and erases the master secret. The extension may then close the offscreen document.
* All failures to open the vault show the same error, as set in [decision 0026](../decisions/0026-key-vault.md).

## Restoration of accounts

```mermaid
flowchart TD
  start[Backup phrase entered] --> group[Next 20 account indexes]
  group --> derive[Derive the commitments with key index 0 and the addresses without a recovery key]
  derive --> query[Query key events, token transfers and balances]
  query --> check[Check each candidate against the account]
  check --> gap{20 consecutive indexes without event and without funds}
  gap -->|No| group
  gap -->|Yes| done[Show the accounts]
  done --> more[User may search further or enter the recovery phrase]
```

* The wallet searches account indexes in groups of 20. One query for key events covers the commitments of a group, as defined in [account keys](../specs/account-keys.md#from-the-backup-phrase).
* For the same indexes it computes the addresses without a recovery key and checks whether they hold HYPE or received tokens.
* The search stops after 20 consecutive account indexes without a key event and without funds, as set in [decision 0050](../decisions/0050-discovery-stop-rule.md). The user can search further, and can enter the recovery phrase so that the wallet also computes the addresses with that recovery key.

A candidate becomes an account of the wallet only if all of these checks pass:

1. The current key commitment read from the account equals a commitment derived by the wallet, as set in [decision 0036](../decisions/0036-account-discovery.md).
2. The code at the address is the account proxy, and the implementation in its ERC-1967 slot is a released implementation of Quansium.
3. The account was created by a released factory. How the wallet confirms this is defined with the contracts in phase 4.

* An address without code that holds funds is shown as an account that is not deployed yet.
* The key index of the current key is found by deriving key indexes from 0 up to the number of key events of the account and comparing their commitments.
* A candidate whose current commitment matches none of the derived ones had its keys replaced, for example through a recovery. The wallet shows it as an account without access.
* A key rotation always moves to the current key index plus one, read from the chain, so the key indexes of an account have no gaps.

## Phrases

* Core creates the backup phrase and the recovery phrase in the extension. Each phrase is shown once, written on paper by the user and confirmed by entering words chosen by the extension, as set in [decision 0051](../decisions/0051-recovery-phrase-handling.md).
* The extension offers no copy of a phrase to the clipboard and no export to a file.
* The backup phrase is entered only during restoration, as required by WAL-308. The recovery phrase is entered only to sign a recovery request or to search for accounts. Core opens a separate session from the backup phrase and closes it after use. It takes the recovery phrase in single calls, so the recovery secret exists only during each call, as set in [decision 0075](../decisions/0075-recovery-request-in-one-call.md).
* When the same recovery phrase is registered for a second account, the wallet warns that the accounts become linked in public, as set in [decision 0040](../decisions/0040-recovery-phrase.md).
* When an account is created with a recovery key in its initial settings, the wallet warns that it can be restored only with both phrases until it is deployed.

## Permissions and code

| Item | Value | Reason |
| --- | --- | --- |
| Permission `storage` | Required | Vault, settings and connections |
| Permission `offscreen` | Required | Worker with Core, see decision 0048 |
| Content scripts | Pages served over HTTPS | The provider must be available to every application |
| Host permissions for the node endpoint and the bundler | Optional, requested when the user selects an endpoint | Network requests of the service worker |
| Content security policy of extension pages | `script-src 'self' 'wasm-unsafe-eval'; object-src 'self';` | The minimum of Chrome, which allows WebAssembly |

* The extension requests no other permissions, as required by WAL-305.
* All scripts and the WebAssembly module are part of the package. No code is loaded from remote servers, as required by WAL-303.

## External services

| Service | Chosen by | Data it receives |
| --- | --- | --- |
| Node endpoint of Elysium | The user. The default is the public endpoint of Elysium. | Network address of the user, addresses of accounts, commitments during restoration, queries of balances and account state |
| Bundler | The user. The default is the bundler of the project. | Network address of the user, signed user operations and their accounts |
| WalletConnect relay | The user, when connecting an application through WalletConnect | Checked at the integration in phase 4 |

* The first release does not use the Developer API, as set in [decision 0054](../decisions/0054-wallet-without-api.md).
* The wallet sends no telemetry, as required by GEN-201.
* The list is part of the documentation for users, as required by GEN-204. Endpoints can link the network address of a user with accounts, as stated by THR-214.

## Threats addressed

| Threat | How the design responds |
| --- | --- |
| THR-201, operation the user does not understand | Decoded content and origin in the wallet window before every signature |
| THR-202, phrase entered on a false page | Phrases are entered only in the extension |
| THR-205, malware on an unlocked device | Automatic lock, one instance that holds the master secret, sessions erased on lock. Malware with the rights of the user remains a residual risk. |
| THR-209, secrets in memory | The master secret stays in the instance of Core, and the service worker and session storage hold no secrets |
| THR-213, websites and other extensions | The provider and content scripts hold nothing secret, and the offscreen document ignores their messages |
| THR-214, endpoints link users with accounts | The user chooses the node endpoint and the bundler |

## Known limitations

* The first release runs only in browsers based on Chromium on desktop computers.
* An account with a recovery key in its initial settings that is not deployed yet is found only with both phrases.
* The addresses of found accounts are stored without encryption in the browser profile.
* Malware present when a phrase is created can read it.

## Open points

| Point | Settled in |
| --- | --- |
| How the wallet confirms that an account was created by a released factory | Contracts in phase 4 |
| How `eth_sendTransaction` of applications maps to user operations and which hash is returned | Wallet in phase 4 |
| Integration of WalletConnect and the data its relay receives | Wallet in phase 4 |
| Minimum versions of the supported browsers | Wallet in phase 4 |
| Firefox and Safari | After the first release |
