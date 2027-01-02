# Decision records

Each record covers one decision. Accepted records are not rewritten. A changed decision gets a new record that supersedes the previous one.

| Record | Decision | Status |
| --- | --- | --- |
| [0001](0001-record-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-target-network.md) | Target the Elysium network by Kinetiq | Accepted |
| [0003](0003-independent-project.md) | Operate as an independent project | Accepted |
| [0004](0004-proven-implementations.md) | Build Core on proven implementations | Accepted |
| [0005](0005-repository-structure.md) | Use separate repositories | Accepted, amended by 0030 |
| [0006](0006-licensing.md) | License Core and the SDK under Apache-2.0 | Accepted, amended by 0060 and 0061 |
| [0007](0007-hybrid-authorization.md) | Require hybrid account authorization | Accepted, amended by 0011 |
| [0008](0008-no-key-custody.md) | Keep private keys out of the Developer API | Accepted |
| [0009](0009-wallet-platforms.md) | Ship the wallet as a browser extension and web application | Superseded by 0018 |
| [0010](0010-development-workflow.md) | Use signed commits and pull requests | Accepted |
| [0011](0011-recovery.md) | Provide a backup phrase and a delayed recovery key | Accepted |
| [0012](0012-sdk-languages.md) | Provide the SDK for Rust and TypeScript | Accepted |
| [0013](0013-wallet-first-release.md) | Limit the scope of the first wallet release | Accepted |
| [0014](0014-privacy-model.md) | Build a shielded pool with post-quantum confidentiality | Accepted, amended by 0059 |
| [0015](0015-data-minimization.md) | Minimize data and exclude telemetry from clients | Accepted |
| [0017](0017-api-first-release.md) | Define the first release of the Developer API | Accepted |
| [0018](0018-extension-wallet.md) | Deliver the wallet as a browser extension | Accepted |
| [0019](0019-account-upgrades.md) | Allow delayed upgrades of accounts by their owner | Accepted |
| [0020](0020-security-level.md) | Require NIST security category 3 | Accepted |
| [0021](0021-project-as-adversary.md) | Treat the project as a possible adversary | Accepted |
| [0022](0022-verifier-strategy.md) | Verify in Solidity first and keep Stylus as a replacement | Accepted |
| [0023](0023-composite-signature.md) | Authorize accounts with composite ML-DSA-65 and ECDSA P-256 | Accepted |
| [0024](0024-key-derivation.md) | Derive account keys from the master secret with HKDF-SHA-512 | Accepted |
| [0025](0025-backup-phrase.md) | Encode the master secret as a 25 word backup phrase | Accepted |
| [0026](0026-key-vault.md) | Protect the stored master secret with Argon2id and AES-256-GCM | Accepted |
| [0027](0027-recovery-parameters.md) | Set the recovery key and the delay of accounts | Accepted |
| [0028](0028-solidity-verifiers.md) | Fork and maintain the Solidity verifiers | Accepted, amended by 0089 |
| [0029](0029-hybrid-key-encapsulation.md) | Combine ML-KEM-768 with ECDH on P-256 for encryption | Accepted |
| [0030](0030-library-evaluation.md) | Evaluate cryptographic libraries in the core repository during phase 1 | Accepted |
| [0031](0031-cryptographic-libraries.md) | Use fips204, fips205 and fips203 for post-quantum algorithms in Core | Accepted |
| [0032](0032-entrypoint-version.md) | Use version 0.9 of the ERC-4337 EntryPoint | Accepted |
| [0033](0033-account-structure.md) | Build a minimal upgradeable account without modules | Accepted |
| [0034](0034-pending-changes.md) | Give recovery priority over other pending changes | Accepted, amended by 0091 |
| [0035](0035-bundler.md) | Operate an existing open source bundler | Accepted, amended by 0052 |
| [0036](0036-account-discovery.md) | Find accounts through events with the key commitment | Accepted |
| [0037](0037-operation-encoding.md) | Sign the whole user operation | Accepted |
| [0038](0038-signature-context.md) | Name the purpose, chain and account in the signature context | Accepted |
| [0039](0039-key-commitment.md) | Commit to account keys with SHA-256 | Accepted |
| [0040](0040-recovery-phrase.md) | Keep the recovery key as a recovery phrase | Accepted |
| [0041](0041-recovery-key-event.md) | Announce the recovery key in an event | Accepted |
| [0042](0042-core-crates.md) | Split Core into a verification crate and a signing crate | Accepted, amended by 0086 |
| [0043](0043-webassembly-interface.md) | Connect WebAssembly and TypeScript through an own interface | Accepted |
| [0044](0044-session-handles.md) | Keep unlocked secrets inside the WebAssembly instance | Accepted, amended by 0075 |
| [0045](0045-reference-implementation.md) | Check the formats of Core with a reference implementation in Python | Accepted |
| [0046](0046-timing-computer.md) | Run timing tests on a dedicated computer | Superseded by 0076 |
| [0047](0047-release-publication.md) | Publish releases through trusted publishing after a manual approval | Accepted, amended by 0079 |
| [0048](0048-core-in-offscreen-document.md) | Run Core in a worker of an offscreen document | Accepted |
| [0049](0049-supported-browsers.md) | Support browsers based on Chromium in the first wallet release | Accepted |
| [0050](0050-discovery-stop-rule.md) | Stop the search for accounts after 20 unused account indexes | Accepted |
| [0051](0051-recovery-phrase-handling.md) | Create the recovery phrase in the extension and keep it on paper | Accepted, amended by 0075 |
| [0052](0052-bundler-without-tracing.md) | Run the bundler without tracing and admit only Quansium accounts | Accepted |
| [0053](0053-hosting-in-the-eu.md) | Host the Developer API and the bundler with a provider in the EU | Accepted |
| [0054](0054-wallet-without-api.md) | Keep the Developer API out of the first wallet release | Accepted |
| [0056](0056-privacy-client-in-wallet.md) | Run the privacy client in the wallet and derive its keys from the master secret | Accepted |
| [0057](0057-pool-without-owner.md) | Deploy the shielded pool without an owner | Accepted |
| [0058](0058-pool-transaction-submission.md) | Let any party submit transactions of the pool for a fee paid inside the pool | Accepted |
| [0059](0059-encryption-in-phase-5.md) | Add encryption to Core together with the privacy module | Accepted |
| [0060](0060-documentation-license.md) | License this repository under CC BY 4.0 and its code under Apache-2.0 | Accepted |
| [0061](0061-contracts-license.md) | License the contracts under Apache-2.0 | Accepted |
| [0062](0062-privacy-license.md) | Decide the license of the privacy module together with its proof system | Accepted |
| [0075](0075-recovery-request-in-one-call.md) | Sign a recovery request in one call | Accepted |
| [0076](0076-timing-on-desktop.md) | Run timing tests on a desktop computer booted into Linux | Accepted, amended by 0077 |
| [0077](0077-timing-values-without-a-cause-in-the-code.md) | Release despite repeated timing values without a cause found in the code | Accepted, amended by 0084 |
| [0078](0078-mask-p256-multiplications.md) | Mask the multiplications of the P-256 base point | Accepted, amended by 0081 |
| [0079](0079-npm-staged-publishing.md) | Approve the npm package a second time on npm | Accepted |
| [0080](0080-erase-the-stack.md) | Erase the stack of the WebAssembly module after operations with secrets | Accepted |
| [0081](0081-mask-the-inverse-of-the-nonce.md) | Mask the inverse of the ECDSA nonce | Accepted |
| [0082](0082-native-timing-value-follows-code-placement.md) | Release with a native timing value that follows the placement of the code | Superseded by 0084 |
| [0084](0084-limits-for-timing-differences.md) | Limits for timing differences without a cause in the code | Accepted |
| [0085](0085-libraries-of-the-developer-api.md) | Libraries of the Developer API | Accepted |
| [0086](0086-verify-plain-signatures-in-the-api.md) | Verify plain signatures in the Developer API | Accepted |
| [0089](0089-own-shake256-contract.md) | Use an own SHAKE256 contract in the ML-DSA-65 verifier | Accepted |
| [0090](0090-transfer-limits.md) | Let larger transfers wait in an account with limits | Accepted |
| [0091](0091-rotation-cancels-pending-changes.md) | Cancel pending changes when the account key is rotated | Accepted |
| [0092](0092-read-operations-in-core.md) | Read operations in Core and accept only the strict encoding | Accepted |

## Statuses

| Status | Meaning |
| --- | --- |
| Proposed | Under discussion, not binding |
| Accepted | Binding |
| Amended | Binding, with changes described in a later record |
| Superseded | Replaced by a later record |

New records start from the [template](template.md).
