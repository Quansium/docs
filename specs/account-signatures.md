# Account signatures

* Status: Stable
* Version: 1
* Decisions: [0023](../decisions/0023-composite-signature.md), [0037](../decisions/0037-operation-encoding.md), [0038](../decisions/0038-signature-context.md), [0039](../decisions/0039-key-commitment.md)

This specification defines what the account key signs for user operations, configuration changes and ERC-1271 messages, and how an account verifies it. Recovery requests are defined in [recovery request](recovery-request.md). Notation is defined in the [specifications overview](README.md#conventions).

## Algorithm

Account signatures use `id-MLDSA65-ECDSA-P256-SHA512` of [RFC 10073](https://www.rfc-editor.org/info/rfc10073) without changes:

```text
Prefix = "CompositeAlgorithmSignatures2025"          32 bytes
Label  = "COMPSIG-MLDSA65-ECDSA-P256-SHA512"         33 bytes
M'     = Prefix || Label || u8(len(ctx)) || ctx || SHA-512(M)
```

* The ML-DSA-65 component signs `M'` with `Label` as its context, as defined in FIPS 204.
* The ECDSA component signs `SHA-256(M')` with P-256.
* The signature value is the ML-DSA-65 signature followed by the DER encoding of the ECDSA signature.

With the context of this specification, `M'` has 172 bytes.

## Context

```text
ctx = purpose label || u64(chain ID) || account
```

| Purpose | Label | Used for |
| --- | --- | --- |
| Operation | `"QUANSIUM-OPS-1"` | User operations that call an execution function of the account |
| Configuration | `"QUANSIUM-CFG-1"` | User operations that call a configuration function of the account |
| Message | `"QUANSIUM-MSG-1"` | Signatures checked through `isValidSignature` of ERC-1271 |

* `account` is the 20 byte address of the account, which is the `sender` of its user operations.
* The chain ID MUST be less than 2^64. Signers MUST refuse to sign for a larger chain ID.
* `ctx` has 42 bytes.

## Encoding of user operations

For both the operation and the configuration purpose, `M` is built from the `PackedUserOperation` that the EntryPoint passes to `validateUserOp`:

```text
M = u8(1)
 || entryPoint                       20 bytes
 || u256(nonce)
 || accountGasLimits                 32 bytes
 || u256(preVerificationGas)
 || gasFees                          32 bytes
 || u32(len(initCode))       || initCode
 || u32(len(callData))       || callData
 || u32(len(paymasterSigned)) || paymasterSigned
```

* `entryPoint` is the address of the EntryPoint that calls the account.
* `nonce`, `accountGasLimits`, `preVerificationGas`, `gasFees`, `initCode` and `callData` are the fields of the user operation, unchanged.
* `sender` is not encoded, because the account is part of `ctx`. The chain ID is part of `ctx` as well.
* The fixed part of `M` has 161 bytes.

`paymasterSigned` is the part of `paymasterAndData` that EntryPoint 0.9 includes in its operation hash:

* If `paymasterAndData` has at least 62 bytes and ends with the 8 byte value `0x22e325a297439656`, the two bytes before that value are read as `u16(L)`, the length of the paymaster signature.
* If such an `L` exists and is greater than 0, `paymasterSigned = paymasterAndData[0 : n] || 0x22e325a297439656`, where `n` is `len(paymasterAndData)` reduced by `L + 10`.
* Otherwise, `paymasterSigned = paymasterAndData`.

The first 52 bytes of `paymasterAndData` hold the paymaster address and its two gas limits, which the paymaster signature must not overlap. If `L` is greater than `len(paymasterAndData)` reduced by 62, the EntryPoint rejects the user operation, and Core refuses to encode it.

### Selection of the purpose

The account selects the purpose from the function that `callData` calls:

| Function | Identifier | Purpose |
| --- | --- | --- |
| `execute(address,uint256,bytes)` | `0xb61d27f6` | Operation |
| `executeBatch((address,uint256,bytes)[])` | `0x34fcd5be` | Operation |
| `rotateAccountKey(bytes32)` | `0x3d8b711a` | Configuration |
| `setRecoveryKey(bytes)` | `0xd9a8d48d` | Configuration |
| `cancelRecovery()` | `0x0ba234d6` | Configuration |
| `requestUpgrade(address)` | `0x6b9f97ef` | Configuration |
| `cancelUpgrade()` | `0x55f29166` | Configuration |
| `requestDelayChange(uint256)` | `0x596a8d3e` | Configuration |
| `cancelDelayChange()` | `0x934942a4` | Configuration |

A user operation that calls any other function is rejected. A later implementation of the account can add functions, which are then listed here.

## Encoding of messages

For the message purpose, `M` is the 32 byte `hash` passed to `isValidSignature`. An application that verifies the signature of an account that is not deployed yet receives the signature field wrapped as defined in [ERC-6492](https://eips.ethereum.org/EIPS/eip-6492).

## Signature field

The `signature` of a user operation and the `signature` argument of `isValidSignature` have the same layout:

```text
signatureField = u8(1) || K || Q || mldsaSignature || ecdsaSignature
```

| Part | Bytes | Content |
| --- | --- | --- |
| Version | 1 | `0x01` |
| `K` | 38,112 | Expanded ML-DSA-65 key, see [account keys](account-keys.md#expanded-ml-dsa-65-key) |
| `Q` | 65 | Uncompressed P-256 public key, see [account keys](account-keys.md#p-256-public-key) |
| `mldsaSignature` | 3,309 | ML-DSA-65 signature |
| `ecdsaSignature` | 8 to 72 | DER encoding of `ECDSA-Sig-Value` |

* `ecdsaSignature` is a `SEQUENCE` of the two `INTEGER` values `r` and `s` in the minimal DER encoding, with `1 <= r < n` and `1 <= s < n` for the order `n` of P-256. It ends at the end of the field.
* The field has between 41,495 and 41,559 bytes.

## Verification

An account verifies a user operation in this order:

1. The caller MUST be the EntryPoint of the account. Otherwise the call reverts.
2. The purpose is selected from `callData`. If no purpose applies, the call reverts.
3. The signature field is parsed. A wrong version, a wrong length or a DER encoding that is not minimal makes the signature invalid.
4. The commitment of `K` and `Q` is computed as defined in [account keys](account-keys.md#account-key-commitment) and compared with the stored commitment. A difference makes the signature invalid.
5. `ctx`, `M` and `M'` are computed.
6. The ECDSA component is checked with the precompile at `0x100` on `SHA-256(M')`, `r`, `s` and the coordinates of `Q`. A result other than 1 makes the signature invalid.
7. The ML-DSA-65 component is checked by the verifier with `K`, `M'`, `mldsaSignature` and `Label`.
8. If both components are valid, `validateUserOp` returns 0 in the signature part of its result. If the signature is invalid, it returns `SIG_VALIDATION_FAILED` of ERC-4337 instead of reverting.

`isValidSignature` performs steps 3 to 7 with the message purpose. It returns `0x1626ba7e` if both components are valid and `0xffffffff` otherwise.

## Signing

* Core builds `M` from the operation that the owner confirmed, as required by WAL-205 and WAL-207.
* ML-DSA-65 signing is hedged, and the ECDSA nonce follows RFC 6979 with added randomness, as set in decision 0023.
* Core verifies the signature before it releases it, as required by CORE-109.

## Sizes

| Item | Bytes |
| --- | --- |
| `ctx` | 42 |
| `M'` | 172 |
| Fixed part of `M` for user operations | 161 |
| `M` for messages | 32 |
| Signature field | 41,495 to 41,559 |
