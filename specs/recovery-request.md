# Recovery request

* Status: Stable
* Version: 1
* Decisions: [0011](../decisions/0011-recovery.md), [0027](../decisions/0027-recovery-parameters.md), [0034](../decisions/0034-pending-changes.md), [0038](../decisions/0038-signature-context.md), [0040](../decisions/0040-recovery-phrase.md)

This specification defines the request that replaces the account key with a new one, signed with the recovery key. Notation is defined in the [specifications overview](README.md#conventions).

## Content

| Item | Encoding | Meaning |
| --- | --- | --- |
| Account | 20 bytes, in `ctx` | Account whose key is replaced |
| Chain ID | `u64`, in `ctx` | Chain of the account |
| Counter | `u64` | Recovery counter of the account at the time of signing |
| New account key | 32 bytes | Commitment `C` of the new account key, see [account keys](account-keys.md#account-key-commitment) |

## Encoding

```text
ctx = "QUANSIUM-REC-1" || u64(chain ID) || account
M   = u64(counter) || C_new
```

* `ctx` has 42 bytes and `M` has 40 bytes.
* The chain ID MUST be less than 2^64.

## Signing

* The recovery key is derived from the recovery phrase as defined in [key derivation](key-derivation.md#recovery-key).
* The request is signed with `slh_sign` of [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final), Algorithm 22, with SLH-DSA-SHA2-192s, the message `M` and the context `ctx`.
* Signing is hedged, as required by CORE-002.
* The signature has 16,224 bytes.
* The device that holds the recovery key SHOULD show the account and the chain before signing. How the request reaches that device is part of the wallet design.

## Submission

Any party submits the request as a regular transaction that calls `requestRecovery(uint64,bytes32,bytes)` of the account, with the identifier `0x98c8fb17`, the counter, `C_new` and the signature. The gas is stated in [accounts and contracts](../architecture/accounts.md#recovery-request).

## Verification

The account rejects the request unless all of these conditions hold:

1. A recovery key `R` is registered.
2. No recovery request is pending.
3. The counter equals the recovery counter stored in the account.
4. The signature has 16,224 bytes, and `slh_verify` of FIPS 205, Algorithm 24, accepts it for `M`, `ctx` and `R`.

The account also rejects a `C_new` that consists of zeros, which is not the commitment of any key.

If the request is accepted, the account records `C_new` and the time from which the request can be completed, which is the current time plus the delay of the account.

## Counter

The recovery counter starts at 0. The account increases it by 1 when:

* a pending recovery request is cancelled, also by a rotation of the account key,
* a recovery request is completed,
* the recovery key is added, replaced or removed.

A signed request is therefore valid for one counter value only and cannot be submitted again after any of these events.

A request that was signed but never submitted stays valid until one of them happens. An owner who no longer wants it registers the recovery key again with `setRecoveryKey`, which increases the counter. The key can stay the same.

## Completion

After the delay, any party can complete the request with `completeRecovery()`, as set in decision 0034. The account then:

1. Stores `C_new` as the account key commitment.
2. Emits the key event of [account keys](account-keys.md#key-event) with `C_new`.
3. Cancels a pending upgrade and a pending change of the delay.
4. Increases the recovery counter.
