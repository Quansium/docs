# 0044. Keep unlocked secrets inside the WebAssembly instance

* Status: Accepted, amended by [0075](0075-recovery-request-in-one-call.md)
* Date: 2026-12-03

## Context

The extension needs the master secret to derive keys and to sign, as set in decisions [0024](0024-key-derivation.md) and [0026](0026-key-vault.md). WAL-301 requires that keys are decrypted only for the duration of use, and WAL-302 requires an automatic lock.

* Values in the JavaScript heap cannot be erased reliably. Strings are immutable, and the garbage collector may copy objects.
* Core can overwrite the linear memory of its WebAssembly instance, as set in [decision 0043](0043-webassembly-interface.md).
* Browsers stop extension service workers when they are idle, as described in the [service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle) of Chrome. The memory of a stopped worker is lost.

## Decision

* Opening the vault returns a session handle, an opaque number. The master secret stays in the memory of the instance.
* Functions that need a secret take the handle: derivation of public keys, signing of operations, messages and configuration changes, and writing the vault with a new password.
* Signing a recovery request opens a separate session from the recovery phrase, which is closed after the signature.
* Closing a session erases its secret. A session is closed when the wallet locks, after inactivity as required by WAL-302, and when the instance is discarded.
* Only these values cross the boundary: passwords and phrases entered by the user, a new phrase shown once at creation, the encrypted vault, public keys, signatures and encodings.
* No function of Core returns the master secret, the recovery secret or a private key.

## Consequences

* The JavaScript heap never holds an unlocked master secret. Copies of user input and of a phrase shown at creation remain there, as stated by THR-209.
* An unlocked session lasts at most as long as the instance. Where Core runs in the extension, and therefore how long an instance lives, is set in the wallet design later in phase 1.
* Private keys cannot be exported through Core, in line with the migration rules of [decision 0013](0013-wallet-first-release.md).
* Malware that runs with the permissions of the user can still read the memory of an unlocked instance, as stated by THR-205.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Functions without state that receive the master secret with every call | Copies of the master secret in the JavaScript heap, which cannot be erased |
| Master secret in the session storage of the extension | The secret is held as a JavaScript value outside the control of Core |

## References

* [Decision 0026](0026-key-vault.md)
* [Decision 0043](0043-webassembly-interface.md)
* [Chrome extension service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle)
