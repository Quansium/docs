# 0025. Encode the master secret as a 25 word backup phrase

* Status: Accepted
* Date: 2026-12-02

## Context

Decision [0011](0011-recovery.md) provides a backup phrase that restores the master secret. CORE-010 requires that it detects transcription errors.

A BIP-39 phrase cannot be told apart from the phrase of another wallet. A user could restore Quansium from a phrase that another wallet already knows, which would reuse a secret outside Quansium. BSI TR-02102-1, Section 5.3.4, recommends that keys for hybrid signatures are not used elsewhere. BIP-39 also has no version, so the format could not change without ambiguity.

## Decision

* The phrase has 25 words from the English word list of BIP-39. Each word carries 11 bits, 275 bits in total.
* The bits contain, in this order, a 3 bit format version, the 256 bit master secret and a 16 bit checksum.
* The checksum consists of the first 16 bits of SHA-256 over a fixed domain label, the version and the master secret.
* The first version has the value 1. Other values are rejected.
* Phrases with another number of words, unknown words, an unknown version or a wrong checksum are rejected. A BIP-39 phrase is reported as a phrase of another wallet.
* The first version uses no additional passphrase.

## Consequences

* Other wallets reject the phrase, and the wallet rejects phrases of other wallets.
* A random error remains undetected with a probability of 1 in 65,536, compared to 1 in 256 for a 24 word BIP-39 phrase. Detection of every single word error is not guaranteed.
* Existing tools for BIP-39 word lists can be reused. Words remain unique in their first four letters.
* The exact encoding, the domain label and test vectors are part of the architecture.

## Open questions

* Whether a later version adds an optional passphrase or a split of the phrase into shares.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| BIP-39 with 24 words | No version, phrases of other wallets are accepted |
| SLIP-39 shares | More complex for users, can be added later as a separate version |

## References

* [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
* [SLIP-39](https://github.com/satoshilabs/slips/blob/master/slip-0039.md)
* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
