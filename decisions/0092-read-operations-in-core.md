# 0092. Read operations in Core and accept only the strict encoding

* Status: Accepted
* Date: 2027-01-02

## Context

API-103 requires the SDK to recompute the hash of every prepared operation and to present its decoded content before signing. WAL-205 requires the same of the wallet. Threat THR-302 is an API that prepares another operation than the one requested.

The fields of a user operation are encoded calls. The decoder that Solidity generates also accepts encodings that differ from the specification, for example with other offsets or with unused bytes. A reader that handles such an encoding in another way than the contract shows something else than what the account does.

## Decision

* `quansium-verify` reads the content of a user operation: the calls or the change of the configuration, the creation of an account, the limits for gas, the largest cost and the paymaster. The TypeScript package uses the same code through WebAssembly.
* Only the strict encoding of the [ABI specification](https://docs.soliditylang.org/en/latest/abi-spec.html#strict-encoding-mode) is read. Every other input is an error, and so is a function that the account does not have.
* The TypeScript package compares a prepared operation with the request. The caller states the largest cost of the gas, because the API chooses the limits and the price.
* No hash of the API is used. Core computes the hash from the fields that were read and compared when it signs.

## Consequences

* What is shown and what is signed come from the same bytes.
* An operation of another tool that does not use the strict encoding cannot be shown and is refused. Common libraries use the strict encoding.
* A new function of the account needs a new version of Core before it can be shown.
* The content does not say whether the operation will succeed, which implementation the account has or what a called contract does. Clients check the implementation through a node they choose.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A second reader in TypeScript | Two readers of untrusted input that can disagree |
| The rules of the decoder of Solidity | More accepted forms for the same call, and more code to compare with the contract |
| A library for the ABI | A new dependency for ten functions, and its rules for unusual encodings would have to be checked |

## References

* [Decision 0017](0017-api-first-release.md)
* [Design of the API](../architecture/api.md)
* [Core and SDK](../architecture/core.md)
* [Account signatures](../specs/account-signatures.md)
