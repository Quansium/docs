# Architecture

This section describes how the Quansium products are built from the accepted [decisions](../decisions/README.md) and how they meet the [requirements](../requirements/README.md). It describes structure and behavior. Byte formats are defined separately in the [specifications](../specs/README.md).

| Document | Content |
| --- | --- |
| [System overview](overview.md) | Context, components, repositories, deployment and keys |
| [Main flows](flows.md) | Sequences for account creation, operations, messages, restoration, registration of the recovery key, recovery and upgrades |
| [Accounts and contracts](accounts.md) | Contracts, account state, validation, configuration changes, deployment, bundler |
| [Core and SDK](core.md) | Crates, functions by specification, backends, sessions, WebAssembly boundary, randomness, errors, verification and releases |
| [Wallet extension](wallet.md) | Components, where Core runs, browsers, storage, connections, locking, restoration of accounts, phrases, permissions, external services |

The following documents are added in later parts of phase 1:

| Document | Content |
| --- | --- |
| Developer API and infrastructure | API services, hosting, own node or provider for tracing, hosting of the bundler |
| Privacy | Boundaries of the privacy module and the parties that control its components |

Diagrams use [Mermaid](https://mermaid.js.org), which GitHub renders directly. Statements marked as open name the phase that settles them.
