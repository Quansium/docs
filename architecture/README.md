# Architecture

This section describes how the Quansium products are built from the accepted [decisions](../decisions/README.md) and how they meet the [requirements](../requirements/README.md). It describes structure and behavior. Byte formats are defined separately in the [specifications](../specs/README.md).

| Document | Content |
| --- | --- |
| [System overview](overview.md) | Context, components, repositories, deployment and keys |
| [Main flows](flows.md) | Sequences for account creation, operations, messages, recovery, upgrades and restoration |
| [Accounts and contracts](accounts.md) | Contracts, account state, validation, configuration changes, deployment, bundler |

The following documents are added in later parts of phase 1:

| Document | Content |
| --- | --- |
| Off-chain formats in `specs` | Key derivation, backup phrase, vault, stored recovery key |
| Core and SDK | Crates, backend interface, WebAssembly and TypeScript bindings, errors, randomness |
| Wallet, Developer API and Privacy | Extension, connections, storage, API services and the boundaries of the privacy module |

Diagrams use [Mermaid](https://mermaid.js.org), which GitHub renders directly. Statements marked as open name the phase that settles them.
