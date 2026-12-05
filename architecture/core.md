# Core and SDK

This document describes how Core and the SDK are built: crates, the boundary between WebAssembly and TypeScript, sessions, backends, randomness and errors. It follows decisions [0042](../decisions/0042-core-crates.md) to [0044](../decisions/0044-session-handles.md) and the earlier decisions they build on. The formats that Core implements are defined in the [specifications](../specs/README.md).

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
* The Developer API depends only on `quansium-verify`, so its builds cannot contain the secret interfaces of Core, as required by CORE-016 and API-101.
* Results are identical in both languages, because the TypeScript package runs the same Rust code, as required by CORE-203.

## Functions by specification

| Area | `quansium-verify` | `quansium-core` | Specification |
| --- | --- | --- | --- |
| Account signatures | Context, encoding of operations and messages, parsing of the signature field, verification | Signing | [Account signatures](../specs/account-signatures.md) |
| Account keys | Expanded key, key commitment, address, key events, queries for discovery | None | [Account keys](../specs/account-keys.md) |
| Recovery requests | Encoding and verification | Signing | [Recovery request](../specs/recovery-request.md) |
| Key derivation | None | Account keys and recovery key | [Key derivation](../specs/key-derivation.md) |
| Phrases | None | Generation and parsing | [Phrases](../specs/phrases.md) |
| Vault | None | Creation, opening and writing | [Vault](../specs/vault.md) |
| Chains | Elysium mainnet 99901 and testnet 99801, EntryPoint 0.9 | None | [Decision 0032](../decisions/0032-entrypoint-version.md) |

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
* The expanded ML-DSA-65 key is computed by Core from the public key with SHAKE from `sha3` 0.10.9. This code handles public data only, which [decision 0004](../decisions/0004-proven-implementations.md) allows.
* The reduction of the P-256 private key in [key derivation](../specs/key-derivation.md#ecdsa-p-256-component) uses the constant time arithmetic of `crypto-bigint` 0.7.11.
* Beyond the crates of decision 0031, Core uses only crates that these already depend on, at the same versions: `sha3`, `crypto-bigint`, `getrandom` 0.4.3, `rand_core` 0.6.4 and 0.10.1, `zeroize` 1.9.2 and `subtle` 2.6.1.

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
* Signing a recovery request opens a separate session from the recovery phrase, which is closed after the signature.
* A session is closed when the wallet locks, after inactivity as required by WAL-302, and when the instance is discarded.

| Value | Direction | Secret |
| --- | --- | --- |
| Password | Into Core | Yes. Core erases its copy after use. |
| Backup phrase during restoration, recovery phrase for a recovery request | Into Core | Yes. Core erases its copy after use. |
| New backup phrase or recovery phrase | Out of Core, once, to be shown | Yes |
| Vault | Both | Encrypted |
| Session handle | Out of Core | No |
| Public keys, encodings, signatures | Both | No |

No function returns the master secret, the recovery secret or a private key.

## WebAssembly boundary

* `quansium-wasm` exports functions that take pointers and lengths into linear memory and return a status code, as set in [decision 0043](../decisions/0043-webassembly-interface.md). All `unsafe` code of Core is in one module of this crate, and each function documents its conditions, as required by CORE-106.
* The wrapper allocates buffers through an export and releases them through an export that erases them first. Secret values use buffers of fixed size, so no reallocation leaves copies behind.
* The wrapper overwrites its own byte arrays with secret content after use. Strings in the JavaScript heap cannot be overwritten.
* The module is built for `wasm32-unknown-unknown` with `panic = "abort"`. A panic stops the instance with a trap. The wrapper then discards the instance and creates a new one, so all open sessions end.
* The wrapper passes one call at a time to an instance.
* The TypeScript package contains the compiled module and loads nothing from remote servers, as required by WAL-303. It runs in browsers and in maintained Node.js releases, as required by CORE-202.

## Randomness

* `quansium-core` has one internal source of randomness. It fills buffers through `getrandom` 0.4.3 and implements the random number traits of `rand_core` 0.6, used by `fips204`, `fips205` and `fips203`, and of `rand_core` 0.10, used by `p256`.
* Native builds use the source of the operating system.
* WebAssembly builds use the `custom` backend of `getrandom`, which calls a function imported from the host. The wrapper implements it with `crypto.getRandomValues` in parts of at most 65,536 bytes.
* Every failure ends the operation with an error, and no other source is tried, as required by CORE-104.
* `quansium-verify` uses no randomness.

## Signing

* ML-DSA-65 and SLH-DSA sign in the hedged variant, and the ECDSA nonce follows RFC 6979 with added randomness, as set in [decision 0023](../decisions/0023-composite-signature.md).
* Core verifies every signature before it releases it, as required by CORE-109. For a composite signature, both components are verified.
* `fips204` returns an error after 814 signing attempts, as described in decision 0031. Core then signs again with fresh randomness, at most three more times, and returns an error only if all attempts fail.
* Account signing interfaces produce only complete composite signatures, as required by CORE-006.

## Secret types

* Types that hold secrets erase their memory when they are dropped, through `zeroize`. They implement neither `Debug`, `Display` nor `Clone`, and they cannot be serialized, as required by CORE-102.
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

## Open points

| Point | Settled in |
| --- | --- |
| Test vectors, independent implementation of the formats, fuzzing, tests in browsers and timing tests | Phase 1 |
| Reproducible builds, versioning and publication of the crates and the package | Phase 1 |
| Where Core runs in the extension, the lifetime of an instance and the supported browsers | Phase 1 |
