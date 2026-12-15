# 0080. Erase the stack of the WebAssembly module after operations with secrets

* Status: Accepted
* Date: 2026-12-14

## Context

CORE-102 requires that secret types erase their memory when they are released. The types of Core and the libraries erase their variables. The compiler also makes copies that no variable owns, for example when a value is returned.

* The security review of Core searched the whole memory of the WebAssembly module after each operation. Copies of the master secret, of the seeds of the recovery key, of the P-256 private key and of the ECDSA nonce were left on the stack, also after all sessions were closed.
* The stack is part of the linear memory of the module. It keeps its content until a later operation overwrites it.
* The heap contained no copies.

## Decision

* Every export of the module that reaches a secret erases the stack below it before it returns, 384 KiB. The deepest operation, signing, uses 267 KB, and the stack has 1 MiB.
* A test searches the memory of the module after every operation for the secrets and the values derived from them, and checks that every byte of the stack that the operation changed is zero. It runs in continuous integration.
* After a trap, the wrapper overwrites the whole memory of the stopped instance.

## Consequences

* After a session is closed, its secrets are no longer in the memory of the instance. While it is open, the memory holds one copy of the master secret.
* The test finds new copies, for example after an update of a library or of the compiler, and it fails if an operation uses more stack than is erased.
* Registers and the stack of the engine cannot be erased by WebAssembly, and strings of JavaScript cannot be overwritten.
* Native programs that use `quansium-core` get no erasure of the stack. The documentation of the crate states this.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Find and erase each copy in Core and in the libraries | The compiler decides where copies are made, and a new version can make others |
| Discard the instance after each operation | Ends all sessions, and the memory stays readable until the engine releases it |
| Erase the stack in `quansium-core` as well | The size of the stack of a native thread is not known to the crate, and its content cannot be tested in the same way |

## References

* [Core requirements](../requirements/core.md)
* [Security review of Core](https://github.com/Quansium/core/blob/main/requirements/security-review.md)
