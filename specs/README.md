# Specifications

This section defines byte formats that independent implementations must reproduce exactly. The [architecture](../architecture/README.md) describes structure and behavior. The [decision records](../decisions/README.md) give the reasons.

| Specification | Content | Status |
| --- | --- | --- |
| [Account signatures](account-signatures.md) | Contexts, encoding of user operations and messages, signature field, verification | Stable |
| [Account keys](account-keys.md) | Expanded ML-DSA-65 key, key commitment, recovery key, address of an account, key events, discovery | Stable |
| [Recovery request](recovery-request.md) | Content, encoding, signing and verification of a recovery request | Stable |
| [Key derivation](key-derivation.md) | Derivation of account keys from the master secret and of the recovery key from the recovery secret | Stable |
| [Phrases](phrases.md) | Encoding, generation and parsing of the backup phrase and the recovery phrase | Stable |
| [Vault](vault.md) | Encrypted storage of the master secret in the extension | Stable |

## Status

* **Draft.** The format is designed but not yet implemented. It can change without a new version.
* **Stable.** Core implements the format, and test vectors are published. A change requires a new version.

All specifications are Stable since the release of Core 0.1.0 on 25 December 2026. Test vectors are produced with Core and checked with the reference implementation in Python of [decision 0045](../decisions/0045-reference-implementation.md), as required by CORE-303. Their files are described in [Core and SDK](../architecture/core.md#test-vectors-of-the-project).

## Conventions

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) when, and only when, they appear in capitals.

| Notation | Meaning |
| --- | --- |
| `a \|\| b` | Concatenation of byte strings |
| `u8(x)`, `u16(x)`, `u32(x)`, `u64(x)`, `u256(x)` | Unsigned integer `x` in 1, 2, 4, 8 or 32 bytes, big-endian |
| `len(x)` | Length of the byte string `x` in bytes |
| `"TEXT"` | The ASCII bytes of the text, without a terminator |
| `x[i:j]` | Bytes of `x` from offset `i` up to, but not including, offset `j` |
| `0x...` | Bytes in hexadecimal |

* SHA-256 and SHA-512 are defined in [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final). SHAKE256 is defined in [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final).
* An address is 20 bytes. A chain ID is the value returned by the `CHAINID` opcode.
* Every format names its version, either in a version field or in the last character of its label. Parsers MUST reject unknown versions, wrong lengths, trailing data and encodings that are not canonical, as required by CORE-014.

## Labels

Every label is unique across all formats. A new format or version gets a new label.

| Label | Bytes | Hexadecimal | Used in |
| --- | --- | --- | --- |
| `"QUANSIUM-OPS-1"` | 14 | `0x5155414e5349554d2d4f50532d31` | Context of user operations that call execution functions |
| `"QUANSIUM-CFG-1"` | 14 | `0x5155414e5349554d2d4346472d31` | Context of user operations that change the configuration |
| `"QUANSIUM-MSG-1"` | 14 | `0x5155414e5349554d2d4d53472d31` | Context of ERC-1271 messages |
| `"QUANSIUM-REC-1"` | 14 | `0x5155414e5349554d2d5245432d31` | Context of recovery requests |
| `"QUANSIUM-KEY-1"` | 14 | `0x5155414e5349554d2d4b45592d31` | Account key commitment |
| `"QUANSIUM-ACC-1"` | 14 | `0x5155414e5349554d2d4143432d31` | Salt of an account address |
| `"QUANSIUM-RID-1"` | 14 | `0x5155414e5349554d2d5249442d31` | Identifier of the recovery key in its event |
| `"QUANSIUM-DRV-1"` | 14 | `0x5155414e5349554d2d4452562d31` | Salt of HKDF for keys derived from the master secret |
| `"QUANSIUM-RKG-1"` | 14 | `0x5155414e5349554d2d524b472d31` | Salt of HKDF for the recovery key |
| `"QUANSIUM-BAK-1"` | 14 | `0x5155414e5349554d2d42414b2d31` | Checksum of the backup phrase |
| `"QUANSIUM-RPH-1"` | 14 | `0x5155414e5349554d2d5250482d31` | Checksum of the recovery phrase |
| `"QUANSIUM-VLT-1"` | 14 | `0x5155414e5349554d2d564c542d31` | Label and version of the vault |
