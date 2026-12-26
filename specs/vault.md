# Vault

* Status: Stable
* Version: 1
* Decisions: [0026](../decisions/0026-key-vault.md)

This specification defines the encrypted form in which the extension keeps the master secret. Notation is defined in the [specifications overview](README.md#conventions).

## Layout

```text
header = "QUANSIUM-VLT-1"
      || u8(kdf)
      || u32(m)
      || u32(t)
      || u32(p)
      || salt
      || u8(aead)
      || nonce
vault  = header || ciphertext || tag
```

| Field | Bytes | Content |
| --- | --- | --- |
| Label | 14 | Format and version |
| `kdf` | 1 | 1 for Argon2id, version `0x13` of [RFC 9106](https://www.rfc-editor.org/info/rfc9106) |
| `m` | 4 | Memory of Argon2id in KiB |
| `t` | 4 | Passes of Argon2id |
| `p` | 4 | Lanes of Argon2id |
| `salt` | 16 | Random salt of Argon2id |
| `aead` | 1 | 1 for AES-256-GCM |
| `nonce` | 12 | Random nonce of AES-256-GCM |
| `ciphertext` | 32 | Encrypted master secret |
| `tag` | 16 | Authentication tag of AES-256-GCM |

The header has 56 bytes, and the vault has 104 bytes.

## Content

The vault contains only the master secret. Lists of accounts, names and settings are not secret and are kept by the extension outside the vault, as set in the wallet design. The recovery phrase is never stored, as set in [decision 0040](../decisions/0040-recovery-phrase.md).

## Parameters

| Parameter | Written in version 1 | Accepted |
| --- | --- | --- |
| `m` | 65,536, which is 64 MiB | 65,536 to 1,048,576 |
| `t` | 3 | 3 to 16 |
| `p` | 4 | 4 to 16 |

* The written values are the second recommended option of RFC 9106, Section 4, as set in decision 0026.
* Values below the accepted range are rejected, as required by CORE-022. The upper limits keep a damaged vault from causing an unbounded allocation, as required by CORE-105.

## Password

* The password is normalized to Normalization Form C of [Unicode Standard Annex 15](https://www.unicode.org/reports/tr15/) and encoded in UTF-8.
* Rules for passwords and the behavior after failed attempts are set in the wallet design.

## Encryption

```text
key               = Argon2id(P = password, S = salt, p, T = 32, m, t, v = 0x13, K = empty, X = empty)
ciphertext || tag = AES-256-GCM(key, IV = nonce, A = header, P = master secret)
```

* Argon2id is computed as defined in RFC 9106, Section 3.1, with the type `y = 2`.
* AES-256-GCM is used as defined in [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), with a tag of 128 bits. The whole header is the associated data.
* Every write draws a new salt and a new nonce and derives the key again. The vault is written when the wallet is created, when the password changes and when the parameters are raised.
* Core erases the key and the master secret from memory after use, as required by CORE-102.

## Opening

1. A vault whose label is `"QUANSIUM-VLT-"` followed by a character other than `"1"` is reported as a vault of an unknown version.
2. The length, the identifiers and the parameters are checked.
3. The key is derived, and the ciphertext is decrypted and authenticated with the header as associated data.
4. Any failure in steps 2 and 3, including a wrong password, produces the same error, as set in decision 0026.

## Sizes

| Item | Bytes |
| --- | --- |
| Header | 56 |
| Ciphertext and tag | 48 |
| Vault | 104 |
