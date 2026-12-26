# Key derivation

* Status: Stable
* Version: 1
* Decisions: [0024](../decisions/0024-key-derivation.md), [0040](../decisions/0040-recovery-phrase.md)

This specification defines how Core derives the account keys from the master secret and the recovery key from the recovery secret. Notation is defined in the [specifications overview](README.md#conventions).

## Secrets

| Secret | Bytes | Source | Stored form |
| --- | --- | --- | --- |
| Master secret | 32 | Cryptographic source of the operating system or browser, as required by CORE-104 | [Backup phrase](phrases.md) and [vault](vault.md) |
| Recovery secret | 32 | The same source, independent of the master secret, as required by CORE-012 | [Recovery phrase](phrases.md) |

Derived keys are not stored. Core derives them again when they are needed.

## HKDF

Both derivations use HKDF with SHA-512 as defined in [RFC 5869](https://www.rfc-editor.org/info/rfc5869):

```text
PRK = HKDF-Extract(salt, IKM)
OKM = HKDF-Expand(PRK, info, L)
```

The salt is a label that names the derivation and its version. The output `OKM` has `L` bytes.

## Account keys

```text
PRK  = HKDF-Extract("QUANSIUM-DRV-1", master secret)
info = u8(1) || u8(purpose) || u8(algorithm) || u64(chain ID) || u32(account index) || u32(key index)
OKM  = HKDF-Expand(PRK, info, L)
```

| Field of `info` | Bytes | Value |
| --- | --- | --- |
| Version | 1 | 1 |
| Purpose | 1 | See the table of purposes |
| Algorithm | 1 | See the table of algorithms |
| Chain ID | 8 | Chain of the account, less than 2^64 |
| Account index | 4 | Number of the account, from 0 to 4,294,967,295 |
| Key index | 4 | Number of the key of that account, from 0 to 4,294,967,295 |

* `info` has 19 bytes. Every field has a fixed length, so different values always give a different `info`.
* The first account of a wallet has account index 0. The first key of each account has key index 0, and each key rotation moves to the next key index, as set in decision 0024.

### Purposes

| Value | Purpose |
| --- | --- |
| 1 | Account key, the composite key of [decision 0023](../decisions/0023-composite-signature.md) |

Purposes for the keys of the shielded pool are assigned in phase 5, as set in decisions [0029](../decisions/0029-hybrid-key-encapsulation.md) and [0056](../decisions/0056-privacy-client-in-wallet.md). All other values are reserved.

### Algorithms

| Value | Algorithm | `L` | Output |
| --- | --- | --- | --- |
| 1 | ML-DSA-65 | 32 | Seed of the key pair |
| 2 | ECDSA P-256 | 48 | Input to the private key |
| 3 | SLH-DSA-SHA2-192s | 72 | Seeds of the recovery key, used only as described under recovery key |

All other values are reserved. A new algorithm gets a new value, as required by CORE-015.

### ML-DSA-65 component

```text
xi       = OKM with purpose 1, algorithm 1, L = 32
(pk, sk) = ML-DSA.KeyGen_internal(xi)
```

* `ML-DSA.KeyGen_internal` is Algorithm 6 of [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final).
* The expanded key `K` and the key commitment are computed from `pk` as defined in [account keys](account-keys.md).

### ECDSA P-256 component

```text
x = OKM with purpose 1, algorithm 2, L = 48, read as an unsigned big-endian integer
d = (x mod m) + 1
Q = d * G
```

* `m` is the order `n` of P-256 reduced by 1, and `G` is its base point.
* This is the method of [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), Appendix A.2.1, with the conversion of Appendix A.4.1. The 384 bits of `x` are more than the 352 bits that Table A.2 recommends for P-256.
* The reduction MUST execute the same instructions and memory accesses for every value of `x`, as required by CORE-103.
* `Q` is encoded as defined in [account keys](account-keys.md#p-256-public-key).

## Recovery key

```text
PRK      = HKDF-Extract("QUANSIUM-RKG-1", recovery secret)
OKM      = HKDF-Expand(PRK, u8(1) || u8(3), 72)
SK.seed  = OKM[0:24]
SK.prf   = OKM[24:48]
PK.seed  = OKM[48:72]
(SK, PK) = slh_keygen_internal(SK.seed, SK.prf, PK.seed)
R        = PK.seed || PK.root
```

* `info` has 2 bytes: the version 1 and the algorithm 3, SLH-DSA-SHA2-192s.
* `slh_keygen_internal` is Algorithm 18 of [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). `R` is the recovery public key of [account keys](account-keys.md#recovery-public-key).
* The recovery key does not depend on a chain or an account. One recovery phrase gives one recovery key, as set in decision 0040.
* The master secret MUST NOT be used as input to this derivation, and the recovery secret MUST NOT be used as input to the derivation of account keys.

## Sizes

| Item | Bytes |
| --- | --- |
| Master secret, recovery secret | 32 each |
| `info` of an account key | 19 |
| ML-DSA-65 seed | 32 |
| Input to the P-256 private key | 48 |
| Seeds of the recovery key | 72 |
| Recovery public key `R` | 48 |
