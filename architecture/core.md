# Core and SDK

This document describes how Core and the SDK are built, verified and released: crates, the boundary between WebAssembly and TypeScript, sessions, backends, randomness, errors, tests and publication. It follows decisions [0042](../decisions/0042-core-crates.md) to [0047](../decisions/0047-release-publication.md) and the earlier decisions they build on. The formats that Core implements are defined in the [specifications](../specs/README.md).

## Crates and packages

```mermaid
flowchart LR
  subgraph repo [Repository core]
    verify[quansium-verify]
    core[quansium-core]
    wasm[quansium-wasm]
    ts[TypeScript package]
  end
  core --> verify
  wasm --> core
  ts --> wasm
  api[Developer API] --> verify
  rust[Rust applications] --> core
  rustverify[Rust applications that only verify] --> verify
  ext[Browser extension] --> ts
  web[Applications of developers] --> ts
```

Arrows point from a user to what it depends on.

| Part | Content | Secrets | `unsafe` |
| --- | --- | --- | --- |
| `quansium-verify` | Chains, encodings and formats of the specifications, verification of composite and SLH-DSA signatures, key commitments, addresses and event topics | None | Forbidden |
| `quansium-core` | Key derivation, phrases, vault, sessions, signing and randomness | Master secret, recovery secret, private keys | Forbidden |
| `quansium-wasm` | Exports for WebAssembly | Passes secrets entered by the user | Only in its module for the foreign function boundary |
| TypeScript package | Wrapper, type definitions and the compiled module | Holds user input briefly | Not applicable |

* The Rust SDK consists of `quansium-verify` and `quansium-core`. The TypeScript SDK is the package, which contains Core compiled to WebAssembly, as set in [decision 0012](../decisions/0012-sdk-languages.md).
* The Developer API never depends on `quansium-core`, so its builds cannot contain the secret interfaces of Core, as required by CORE-016 and API-101.
* Results are identical in both languages, because the TypeScript package runs the same Rust code, as required by CORE-203.

## Functions by specification

| Area | `quansium-verify` | `quansium-core` | Specification |
| --- | --- | --- | --- |
| Account signatures | Context, encoding of operations and messages, content of operations, parsing of the signature field, verification | Signing | [Account signatures](../specs/account-signatures.md) |
| Account keys | Expanded key, key commitment, address, key state, key events, queries for discovery | None | [Account keys](../specs/account-keys.md) |
| Recovery requests | Encoding and verification | Signing | [Recovery request](../specs/recovery-request.md) |
| Key derivation | None | Account keys and recovery key | [Key derivation](../specs/key-derivation.md) |
| Phrases | None | Generation and parsing | [Phrases](../specs/phrases.md) |
| Vault | None | Creation, opening and writing | [Vault](../specs/vault.md) |
| Chains | Elysium mainnet 99901 and testnet 99801, EntryPoint 0.9 | None | [Decision 0032](../decisions/0032-entrypoint-version.md) |

* The content of an operation is read only from the strict encoding of Solidity, as set in [decision 0092](../decisions/0092-read-operations-in-core.md). The TypeScript package also compares operations that the Developer API prepared with the request.
* The SDK names the Elysium chains explicitly, as required by CORE-206. The addresses of the factory and the implementation are added with the contracts in phase 4.
* Phrases and key derivation are part of `quansium-core`, because their input is secret.

## Backends

Each primitive is reached through an internal trait of Core. One backend is selected for each trait when Core is built. No public interface selects a backend, as required by CORE-204.

| Primitive | Backend | Used in `quansium-verify` | Used in `quansium-core` |
| --- | --- | --- | --- |
| ML-DSA-65 | `fips204` 0.5.0 | Verification | Key generation from a seed, signing |
| SLH-DSA-SHA2-192s | `fips205` 0.5.0 | Verification | Key generation from seeds, signing |
| ECDSA P-256 | `p256` 0.14.0 | Verification | Signing |
| SHA-256, SHA-512 | `sha2` 0.11.3 | Hashes of the specifications | Hashes of the specifications |
| HKDF-SHA-512 | `hkdf` 0.13.0 | None | Key derivation |
| Argon2id, AES-256-GCM | `argon2` 0.6.0, `aes-gcm` 0.11.1 | None | Vault |

* The selected crates are those of [decision 0031](../decisions/0031-cryptographic-libraries.md). The candidates that were not selected implement the same traits in the tests only, so they serve as independent implementations for CORE-303.
* Replacing a backend changes no format, as required by CORE-107.
* Core has no interface for encryption before phase 5. ML-KEM-768, ECDH and the keys of private addresses are added with the privacy module, as set in [decision 0059](../decisions/0059-encryption-in-phase-5.md).
* The expanded ML-DSA-65 key is computed by Core from the public key with SHAKE from `sha3` 0.10.9. This code handles public data only, which [decision 0004](../decisions/0004-proven-implementations.md) allows.
* Off-chain verification of a signature field takes the ML-DSA-65 public key from the caller, requires its expanded key to equal `K` in the field and verifies the ML-DSA-65 component with `fips204`, so Core has no ML-DSA-65 verification of its own.
* The reduction of the P-256 private key in [key derivation](../specs/key-derivation.md#ecdsa-p-256-component) uses the constant time arithmetic of `crypto-bigint` 0.7.11.
* Beyond the crates of decision 0031, Core uses only crates that these already depend on, at the same versions: `sha3`, `crypto-bigint`, `rfc6979` 0.6.0, `getrandom` 0.4.3, `rand_core` 0.6.4 and 0.10.1, `zeroize` 1.9.2 and `subtle` 2.6.1.

## Sessions

```mermaid
sequenceDiagram
  participant Ext as Extension
  participant TS as TypeScript wrapper
  participant W as Core in WebAssembly
  Ext->>TS: Open the vault with the password
  TS->>W: Vault and password in linear memory
  W->>W: Argon2id and AES-256-GCM, erase the password
  W-->>TS: Session handle
  Ext->>TS: Sign an operation
  TS->>W: Handle and operation
  W->>W: Derive the key, sign, verify, erase the key
  W-->>TS: Signature field
  Ext->>TS: Lock
  TS->>W: Close the session
  W->>W: Erase the master secret
```

* After the vault is opened, the master secret stays in the memory of the instance, and the wrapper holds only a session handle, as set in [decision 0044](../decisions/0044-session-handles.md).
* Derived private keys exist only during one call and are erased before it returns.
* A recovery request is signed in one call that takes the recovery phrase. The recovery secret exists only during the call, as set in [decision 0075](../decisions/0075-recovery-request-in-one-call.md).
* A session is closed when the wallet locks, after inactivity as required by WAL-302, and when the instance is discarded.
* A session handle is a number that counts from 1 and is never reused, also after the instance was replaced, so a closed handle returns an error and never reaches another session. Core has no clock, so the extension closes a session after inactivity, and it closes all sessions when the wallet locks.
* In the extension, the instance with sessions runs in a worker of an offscreen document, as set in [decision 0048](../decisions/0048-core-in-offscreen-document.md) and described in the [wallet design](wallet.md#where-core-runs).

| Value | Direction | Secret |
| --- | --- | --- |
| Password | Into Core | Yes. Core erases its copy after use. |
| Backup phrase during restoration, recovery phrase for a recovery request | Into Core | Yes. Core erases its copy after use. |
| New backup phrase or recovery phrase | Out of Core, once, to be shown | Yes |
| Vault | Both | Encrypted |
| Session handle | Out of Core | No |
| Public keys, encodings, signatures | Both | No |

No function returns the master secret, the recovery secret or a private key.

Core takes the password as UTF-8 bytes in Normalization Form C, as the [vault specification](../specs/vault.md#password) requires. The TypeScript wrapper normalizes the password with `normalize("NFC")` before it passes it to Core.

## WebAssembly boundary

* `quansium-wasm` exports functions that take pointers and lengths into linear memory and return a status code, as set in [decision 0043](../decisions/0043-webassembly-interface.md). All `unsafe` code of Core is in one module of this crate, and each function documents its conditions, as required by CORE-106.
* The wrapper allocates buffers through an export and releases them through an export that erases them first. Secret values use buffers of fixed size, so no reallocation leaves copies behind.
* Each export returns 0 on success and otherwise the code of the error, the same code as in Rust. Errors of the exports themselves, such as a null pointer where bytes are required, have the code 3001 and mark a defect of the wrapper.
* The module imports one function, `random_fill` of the import module `quansium`, through which the custom backend of `getrandom` reaches the host.
* The wrapper overwrites its own byte arrays with secret content after use. Strings in the JavaScript heap cannot be overwritten.
* The module is built for `wasm32-unknown-unknown` with `panic = "abort"`. A panic stops the instance with a trap. The wrapper then overwrites the memory of the instance, discards it and creates a new one, so all open sessions end. An exhausted call stack is handled in the same way.
* Every export that reaches a secret erases the stack that it used, as set in [decision 0080](../decisions/0080-erase-the-stack.md).
* The wrapper accepts bytes only as a `Uint8Array`, so JavaScript never converts other values to bytes.
* The wrapper passes one call at a time to an instance.
* The TypeScript package contains the compiled module and loads nothing from remote servers, as required by WAL-303. It runs in browsers and in maintained Node.js releases, as required by CORE-202.
* The TypeScript package is named `@quansium/core`. It ships the module as the separate file `core.wasm`, which the wrapper loads from the package or receives from the application as bytes, a compiled module or a response.
* `Core.create()` compiles and instantiates the module asynchronously. The methods of the wrapper are synchronous, and errors are thrown as `CoreError` with the same code as in Rust.

## Randomness

* `quansium-core` has one internal source of randomness. It fills buffers through `getrandom` 0.4.3 and implements the random number traits of `rand_core` 0.6, used by `fips204` and `fips205`, and of `rand_core` 0.10, used by `p256`.
* Native builds use the source of the operating system.
* WebAssembly builds use the `custom` backend of `getrandom`, which calls a function imported from the host. The wrapper implements it with `crypto.getRandomValues` in parts of at most 65,536 bytes.
* Builds for targets without an operating system also use the `custom` backend, and the application that uses Core provides the function.
* Every failure ends the operation with an error, and no other source is tried, as required by CORE-104.
* `quansium-verify` uses no randomness.

## Signing

* ML-DSA-65 and SLH-DSA sign in the hedged variant, and the ECDSA nonce follows RFC 6979 with added randomness, as set in [decision 0023](../decisions/0023-composite-signature.md).
* Core verifies every signature before it releases it, as required by CORE-109. For a composite signature, both components are verified.
* `fips204` returns an error after 814 signing attempts, as described in decision 0031. Core then signs again with fresh randomness, at most three more times, and returns an error only if all attempts fail.
* The multiplications of the P-256 base point with the private key and with the ECDSA nonce use a new random mask, and Core computes the equation of the ECDSA signature with the scalars of `p256`, as set in [decision 0078](../decisions/0078-mask-p256-multiplications.md). The nonce is inverted with a second mask, as set in [decision 0081](../decisions/0081-mask-the-inverse-of-the-nonce.md).
* Account signing interfaces produce only complete composite signatures, as required by CORE-006.

## Secret types

* Types that hold secrets erase their memory when they are dropped, through `zeroize`. They implement neither `Debug`, `Display` nor `Clone`, and they cannot be serialized, as required by CORE-102.
* A test searches the memory of the WebAssembly module for copies of secrets after every operation. In native programs copies on the stack can remain.
* Secret values are compared in constant time through `subtle`, as required by CORE-103.

## Errors

* Each crate has one error type. Every error has a stable numeric code that is the same in Rust and TypeScript.
* Messages name the reason and never contain secret data, as required by CORE-108. All failures to open a vault share one code, as set in [decision 0026](../decisions/0026-key-vault.md).
* Untrusted input returns an error and never causes a panic, as required by CORE-105.

## Code rules

| Rule | Value |
| --- | --- |
| Rust edition | 2024 |
| Toolchain | 1.100.0, pinned in the repository |
| Versions of dependencies | Exact, as set in decision 0031 |
| Standard library | `no_std` with `alloc` for `quansium-verify` and `quansium-core`, with an optional `std` feature |
| `unsafe` code | `#![forbid(unsafe_code)]` in every crate except the boundary module of `quansium-wasm` |
| Documentation | `#![deny(missing_docs)]`, as required by CORE-205 |

## Verification

| Check | Where it runs | Requirement |
| --- | --- | --- |
| NIST ACVP vectors | Continuous integration | CORE-301 |
| Wycheproof vectors | Continuous integration | CORE-302 |
| Vectors of RFC 10073 | Continuous integration | CORE-019 |
| Differential tests against the crates not selected in decision 0031 | Continuous integration | CORE-303 |
| Test vectors of the project, checked by the reference implementation | Continuous integration | CORE-303 |
| Fuzzing of every parser of untrusted input | Short runs in each pull request, long runs every week | CORE-304, CORE-105 |
| Tests natively, in browser engines and in Node.js | Continuous integration | CORE-305, CORE-202 |
| Timing tests | Desktop computer booted into Linux, before every release and after every change of a dependency | CORE-306 |
| Line coverage of project code | Continuous integration | Success criteria of the Core requirements |
| Advisories, licenses and sources of dependencies | Continuous integration | GEN-002 |

### Test vectors of the project

* Each specification has its own file of test vectors in JSON in `core/vectors`, named after the specification and its version. A file contains valid cases with their outputs and cases that must be rejected.
* Core produces the vectors with fixed inputs in place of random values, through code of the tests that is not part of the public interface.
* The reference implementation in Python in `core/reference` checks every vector, as set in [decision 0045](../decisions/0045-reference-implementation.md). It is written from the specifications and uses other libraries than Core.
* Its implementations in pure Python are `dilithium-py` for ML-DSA-65 and `slh-dsa` for SLH-DSA-SHA2-192s. It runs with Python 3.14, and its packages are pinned by hash.
* The tests of the TypeScript package use the same files. The `contracts` repository uses copies from a release of Core, checked by SHA-256.
* A specification becomes Stable when its vectors are published with a release of Core, as described in the [specifications](../specs/README.md#status).

### External vectors and differential tests

* The vectors of NIST ACVP, Wycheproof and RFC 10073 are kept in the repository at pinned commits and checked by SHA-256 before use, so the tests run without network access.
* Differential tests send the same inputs to the backend of Core and to the crates that were not selected in [decision 0031](../decisions/0031-cryptographic-libraries.md), with inputs from SHA-512 in counter mode, as in the [library evaluation](../research/library-evaluation.md).

### Fuzzing

* Fuzzing uses `cargo-fuzz` with a pinned nightly toolchain.
* There is one target for each parser of untrusted input of Core: the signature field, public keys, recovery requests, the paymaster data and the content of user operations, the key state of an account, phrases and the vault. Key events are read by the SDK, and its parsers get their own targets.
* Each target checks that no input causes a panic. Where the format has an encoder, it also checks that every accepted input encodes back to the same bytes, as required by CORE-014.
* Each pull request runs every target for a short time, and a scheduled workflow runs them longer every week. An input that caused a finding becomes a regression test.

### Browsers and Node.js

* Playwright runs the tests of the TypeScript package, including the test vectors, in Chromium, Firefox and WebKit.
* The same tests run in every maintained LTS release of Node.js.
* The wallet extension supports browsers based on Chromium, as set in [decision 0049](../decisions/0049-supported-browsers.md). The package is tested in all three engines, because applications of developers run in any of them.

### Timing

* Timing tests run on a desktop computer booted into Linux from a separate disk, as set in [decision 0076](../decisions/0076-timing-on-desktop.md), natively and in WebAssembly in Node.js.
* They follow the method of the [library evaluation](../research/library-evaluation.md) and extend its tests to the code of the project that handles secrets.
* Results are added to the repository through a pull request. A value above the threshold that repeats blocks the release, unless the conditions of [decision 0084](../decisions/0084-limits-for-timing-differences.md) hold: no branches or memory accesses that depend on secrets, a difference of at most 10 clock cycles and 0.1 percent of the time of the operation, and an entry in the changelog as a known limitation.
* The results of December 2026 and their analysis are in `timing/results` of the `core` repository.

### Coverage and dependencies

* `cargo-llvm-cov` measures the line coverage of project code against the target of 95 percent in the [Core requirements](../requirements/core.md#success-criteria).
* `cargo-deny` checks advisories, licenses and sources of all crates. Lock files are committed, and the TypeScript package has no runtime dependencies.
* Dependencies are updated by hand, and an update is merged only after the vectors and the differential tests pass, as set in decision 0031.

## Releases

```mermaid
flowchart TD
  tag[Version tag] --> a[Build of the module A]
  tag --> b[Build of the module B]
  tag --> t[Tests and vectors]
  a --> c{Same SHA-256}
  b --> c
  c -->|No| x[Release stops]
  c -->|Yes| w[Job in environment release waits]
  t --> w
  l[User builds the files locally and compares SHA-256] --> ap[Approval by the user]
  w --> ap
  ap --> cr[crates.io: quansium-verify, then quansium-core]
  ap --> at[Attestations of all files]
  ap --> st[npm: package in staging]
  st --> ap2[Second approval by the user on npm]
  ap2 --> np[npm: public package]
  cr --> gh[GitHub release: notes and bills of materials]
  np --> gh
```

* Releases are published from the public `core` repository through trusted publishing, after the approval of the user, as set in [decision 0047](../decisions/0047-release-publication.md). The npm package needs a second approval on npm, as set in [decision 0079](../decisions/0079-npm-staged-publishing.md).
* The steps of a release are in [RELEASING.md](https://github.com/Quansium/core/blob/main/RELEASING.md) of `core`.
* No publication token is stored in GitHub or in the repository.
* The release notes contain the SHA-256 of the WebAssembly module, as required by GEN-004.

| Area | Rule |
| --- | --- |
| Versions | Semantic Versioning, as required by GEN-005. Both crates and the npm package share one version. |
| Versions before the audit | 0.x |
| Formats | The versions of formats are independent of the versions of packages. A changed format gets a new version in its specification. |
| Reproducible build | Pinned toolchain, `--locked` and paths remapped with `--remap-path-prefix`, so the module does not depend on the directory of the build, the directory of cargo or installed sources of the standard library. This holds for builds on Linux. |
| Comparison of builds | Two jobs of the workflow, by the contents of the module, and the computer of the user, by SHA-256 of the module, the `.crate` files and the npm package |
| Signatures | Artifact attestations for all files of the release, and provenance on npm |
| Bill of materials | CycloneDX for each crate and the npm package, as required by GEN-003. The bill of the npm package lists the crates compiled into the module. |
| Notices | The npm package contains the licenses of the libraries compiled into the module |
| Tags | Version tags cannot be moved or deleted. A failed release gets a new version. |
| Order of publication | `quansium-verify` before `quansium-core`, which depends on it |
| Continuous integration | Actions pinned to a full commit hash, as set in [decision 0010](../decisions/0010-development-workflow.md). Each job gets only the permissions it needs, as required by GEN-006. Only the publication job may request a token for trusted publishing and attestations. |

### First publication

* The first publication takes place only after the test vectors exist and the `core` repository is public.
* The accounts on crates.io and npm use security keys, as required by GEN-106, and access to them is documented, as required by GEN-110.
* Both registries configure trusted publishing on an existing package. The user therefore publishes the first version of each package from their own computer, with a token for the crates that is limited to them, has the shortest available expiry and is revoked right after use, and in a short session of `npm login` for the npm package.
* The workflow then compares the published versions with its files, attests the files and creates the release. It publishes nothing again.
* npm expects the first publication through a new trusted publisher within two days of its configuration, so the configuration is made shortly before the next release.
