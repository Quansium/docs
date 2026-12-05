# 0038. Name the purpose, chain and account in the signature context

* Status: Accepted
* Date: 2026-12-03

## Context

[Decision 0023](0023-composite-signature.md) gives each purpose of an account signature its own context `ctx` in `M'` of RFC 10073. CORE-007 requires that every signature is bound to its purpose, chain and account. For ERC-1271 messages, `M` is the 32 byte hash supplied by the caller, so the message itself names neither the chain nor the account. Until now, that binding came only from the derivation of separate keys for each chain and account, see [decision 0024](0024-key-derivation.md).

The ML-DSA-65 verifier hashes `tr` and the message with SHAKE256. For a composite signature this input has 229 bytes plus the length of the context. The verifier was measured with `benchmarks/measure/measure_context.py` of `Quansium/contracts` on Elysium mainnet, Elysium testnet and a local node on 2026-12-03, with the RFC 10073 test vector and read-only calls:

| Context bytes | SHAKE256 input bytes | Gas of the ML-DSA-65 component |
| --- | --- | --- |
| 0 | 229 | 1,240,848 |
| 42 | 271 | 1,240,874 |
| 43 | 272 | 1,282,238 |
| 179 | 408 | 1,323,704 |

A context of up to 42 bytes needs two Keccak-f[1600] permutations. Each further 136 bytes add one permutation of about 41,400 gas.

## Decision

* The context of every account signature is a purpose label of 14 bytes, followed by the chain ID as an unsigned 64 bit big-endian integer and the 20 byte address of the account. It has 42 bytes.
* Labels exist for operations, configuration changes, ERC-1271 messages and recovery requests. Each label names the format version.
* The same structure is used for the SLH-DSA-SHA2-192s signatures of recovery requests.
* Labels and layouts are specified in [account signatures](../specs/account-signatures.md) and [recovery request](../specs/recovery-request.md).

## Consequences

* Every account signature names its chain and account, including ERC-1271 messages. Binding no longer depends only on key derivation.
* The context costs no more verification gas than an empty context.
* Chain and account are not repeated in `M`, which keeps the encoding of operations shorter.
* Chain IDs of 2^64 or more cannot be represented. Elysium uses 99901 and 99801.
* Other implementations of RFC 10073 can verify account signatures when they build the same context.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Label only, chain and account in `M` | Messages of ERC-1271 would stay bound only through key derivation, and `M` of operations would grow |
| Chain ID as a 32 byte integer | The context would have 66 bytes and cost one more permutation |
| Longer, descriptive labels | More than 42 bytes in total cost one more permutation |

## References

* [RFC 10073](https://www.rfc-editor.org/info/rfc10073)
* [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
* [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [Decision 0023](0023-composite-signature.md)
