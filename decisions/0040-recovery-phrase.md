# 0040. Keep the recovery key as a recovery phrase

* Status: Accepted
* Date: 2026-12-03

## Context

Decisions [0011](0011-recovery.md) and [0027](0027-recovery-parameters.md) left the format of the recovery key open. The recovery key is used rarely, possibly years after it was created, and is intended to be kept offline. It is the only way back into an account after the backup phrase is lost.

* A private key of SLH-DSA-SHA2-192s as defined in FIPS 205 has 96 bytes: `SK.seed`, `SK.prf`, `PK.seed` and `PK.root`, 24 bytes each. `slh_keygen_internal`, Algorithm 18 of FIPS 205, computes the key pair from the first three.
* `fips205` 0.5.0, selected in [decision 0031](0031-cryptographic-libraries.md), offers this computation as `keygen_from_seed`. In the library evaluation, key generation took 44 ms and signing 539 ms on the native target. The raw results are in `Quansium/core`, directory `evaluation`.
* The account stores the recovery public key in public, as set in [decision 0039](0039-key-commitment.md).

## Decision

* The recovery key is created from a recovery secret of 256 bits, taken from the cryptographic source of the operating system or browser and independent of the master secret, as required by CORE-012.
* The recovery secret is encoded as a recovery phrase of 25 words with the layout of the backup phrase of [decision 0025](0025-backup-phrase.md). Both phrases use version 1 and differ by the label of their checksum.
* The SLH-DSA-SHA2-192s key pair is derived from the recovery secret with HKDF-SHA-512 and `slh_keygen_internal`. The recovery phrase is the only stored form of the recovery key.
* When Core generates a phrase, it draws a new secret if the checksum under the label of the other kind of phrase would also match. Core reports which kind of phrase was entered and rejects a phrase that is valid under both labels.
* One recovery phrase gives one recovery key. The owner may register it on several accounts. The wallet warns that this links the accounts in public and offers a separate phrase for each account.
* The extension does not store the recovery phrase or the recovery secret. The medium on which the owner keeps the phrase and the way a request reaches the device that signs it are set in the wallet design.

## Consequences

* The owner keeps the recovery key on paper or another offline medium, like the backup phrase, and can restore it on any device that runs Core.
* A recovery phrase entered where a backup phrase is expected is recognized and refused, so the recovery secret does not end up in the vault of an online device.
* Discarding a secret at generation happens for 1 in 65,536 secrets and reduces the entropy by less than 2^-15 bits.
* Signing a recovery request starts with key generation from the seeds, which took less than a tenth of the signing time on the native target.
* Accounts that share a recovery key are linked, because each of them stores the same public key.
* Anyone who obtains the recovery phrase can request recovery, as described by THR-108. The delay of decision 0027 applies.
* The layouts are specified in [key derivation](../specs/key-derivation.md) and [phrases](../specs/phrases.md).

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Private key of 96 bytes in an encrypted file | Needs a digital medium and a password that must be remembered for years. Loss of either loses the key. |
| A separate key for each chain and account from one phrase | The phrase would have to be entered into the online extension for every registration |
| A field for the kind of phrase instead of separate checksum labels | Changes the meaning of the version field of decision 0025 |

## References

* [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [RFC 5869, HKDF](https://www.rfc-editor.org/info/rfc5869)
* [Decision 0011](0011-recovery.md)
* [Decision 0025](0025-backup-phrase.md)
* [Decision 0027](0027-recovery-parameters.md)
