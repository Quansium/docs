# Decision records

Each record covers one decision. Accepted records are not rewritten. A changed decision gets a new record that supersedes the previous one.

| Record | Decision | Status |
| --- | --- | --- |
| [0001](0001-record-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-target-network.md) | Target the Elysium network by Kinetiq | Accepted |
| [0003](0003-independent-project.md) | Operate as an independent project | Accepted |
| [0004](0004-proven-implementations.md) | Build Core on proven implementations | Accepted |
| [0005](0005-repository-structure.md) | Use separate repositories | Accepted |
| [0006](0006-licensing.md) | License Core and the SDK under Apache-2.0 | Accepted |
| [0007](0007-hybrid-authorization.md) | Require hybrid account authorization | Accepted, amended by 0011 |
| [0008](0008-no-key-custody.md) | Keep private keys out of the Developer API | Accepted |
| [0009](0009-wallet-platforms.md) | Ship the wallet as a browser extension and web application | Superseded by 0018 |
| [0010](0010-development-workflow.md) | Use signed commits and pull requests | Accepted |
| [0011](0011-recovery.md) | Provide a backup phrase and a delayed recovery key | Accepted |
| [0012](0012-sdk-languages.md) | Provide the SDK for Rust and TypeScript | Accepted |
| [0013](0013-wallet-first-release.md) | Limit the scope of the first wallet release | Accepted |
| [0014](0014-privacy-model.md) | Build a shielded pool with post-quantum confidentiality | Accepted |
| [0015](0015-data-minimization.md) | Minimize data and exclude telemetry from clients | Accepted |
| [0017](0017-api-first-release.md) | Define the first release of the Developer API | Accepted |
| [0018](0018-extension-wallet.md) | Deliver the wallet as a browser extension | Accepted |
| [0019](0019-account-upgrades.md) | Allow delayed upgrades of accounts by their owner | Accepted |
| [0020](0020-security-level.md) | Require NIST security category 3 | Accepted |
| [0021](0021-project-as-adversary.md) | Treat the project as a possible adversary | Accepted |
| [0022](0022-verifier-strategy.md) | Verify in Solidity first and keep Stylus as a replacement | Accepted |

## Statuses

| Status | Meaning |
| --- | --- |
| Proposed | Under discussion, not binding |
| Accepted | Binding |
| Amended | Binding, with changes described in a later record |
| Superseded | Replaced by a later record |

New records start from the [template](template.md).
