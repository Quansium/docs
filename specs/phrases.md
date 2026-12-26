# Phrases

* Status: Stable
* Version: 1
* Decisions: [0025](../decisions/0025-backup-phrase.md), [0040](../decisions/0040-recovery-phrase.md)

This specification defines the backup phrase, which encodes the master secret, and the recovery phrase, which encodes the recovery secret. Notation is defined in the [specifications overview](README.md#conventions).

## Word list

* Phrases use the [English word list of BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt). Its 2,048 words are numbered from 0, `abandon`, to 2,047, `zoo`, in the order of the list.
* SHA-256 over the words in this order, each followed by the byte `0x0a`, is `0x2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`. This is also the SHA-256 of the file published with BIP-39. Implementations MUST check their copy of the list against this value.
* Each word has 3 to 8 lowercase ASCII letters. No two words share their first four letters.

## Kinds

| Kind | Encodes | Checksum label |
| --- | --- | --- |
| Backup phrase | Master secret | `"QUANSIUM-BAK-1"` |
| Recovery phrase | Recovery secret | `"QUANSIUM-RPH-1"` |

## Encoding

```text
checksum = SHA-256(label || u8(version) || secret)[0:2]
B        = version || secret || checksum
```

| Part of `B` | Bits | Content |
| --- | --- | --- |
| `version` | 3 | Version of the format, 1 |
| `secret` | 256 | Master secret or recovery secret |
| `checksum` | 16 | Checksum with the label of the kind |

* In `B`, `||` concatenates bit strings. `B` has 275 bits. It is split into 25 groups of 11 bits, starting from its most significant bit.
* Each group, read as an unsigned integer with its first bit as the most significant, is the number of one word.
* The phrase is the 25 words in this order, separated by one space, `0x20`.
* Because the version is 1, the first word of every phrase lies between `cactus`, number 256, and `divide`, number 511.

## Generation

1. Core takes 32 bytes from the cryptographic source of the operating system or browser, as required by CORE-104.
2. Core computes the checksum with the label of the kind it generates and with the label of the other kind. If both checksums are equal, Core discards the secret and returns to step 1.
3. Core encodes the phrase with the label of the kind it generates.

Step 2 discards 1 in 65,536 secrets on average. No generated phrase is valid under both labels, as set in decision 0040.

## Parsing

The extension converts the input to lowercase and separates the words by single spaces before it passes the phrase to Core. It MAY complete a word from its first four letters. Core then checks the phrase in this order:

1. If the phrase has 12, 15, 18, 21 or 24 words, every word is in the list and the checksum of [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) is valid, the phrase is reported as a phrase of another wallet.
2. A phrase with any number of words other than 25 is rejected.
3. A word that is not in the list is rejected. Core MAY report its position.
4. `B` is assembled from the numbers of the words. A version other than 1 is rejected as unknown.
5. The checksum is compared with the checksums computed with both labels. If exactly one matches, it gives the kind of the phrase and the secret. If none matches, the phrase is rejected as mistyped. If both match, the phrase is rejected.
6. A phrase of a kind that the caller does not expect is refused with an error that names its kind. A recovery phrase MUST NOT be accepted for restoring a wallet, and a backup phrase MUST NOT be accepted as a recovery phrase.

* Errors name their reason and MUST NOT contain the secret, as required by CORE-108.
* A phrase with random errors passes the checksum with a probability of 1 in 65,536, as stated in decision 0025.

## Handling

* The backup phrase is shown when the wallet is created. It is entered only in the extension during restoration, as required by WAL-308.
* The extension does not store the recovery phrase, as set in decision 0040. The medium on which the owner keeps it is set in the wallet design.

## Sizes

| Item | Value |
| --- | --- |
| Words | 25 |
| Bits of `B` | 275 |
| Bits of the secret | 256 |
| Bits of the checksum | 16 |
