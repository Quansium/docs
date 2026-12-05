# 0026. Protect the stored master secret with Argon2id and AES-256-GCM

* Status: Accepted
* Date: 2026-12-02

## Context

The extension keeps the master secret on the device between sessions. CORE-011 requires an authenticated, versioned format with a memory-hard key derivation function. A stolen copy of this storage can be attacked offline, and passwords have little entropy.

BSI TR-02102-1, version 2026-01, recommends Argon2id for password-based key derivation when no hardware element is available (Section B.1.2) and lists GCM, CCM and GCM-SIV as authenticated modes for AES (Section 3.1.1, Table 3.2).

## Decision

* The master secret is stored only in an encrypted vault inside the extension.
* The vault key is derived from the password with Argon2id as defined in RFC 9106, with 64 MiB of memory, 3 passes, 4 lanes, a random 16 byte salt and a 32 byte output. This is the second recommended option of RFC 9106, Section 4.
* The vault is encrypted with AES-256-GCM, a random 96 bit nonce for every write and the vault header as associated data.
* The header holds a format version, the algorithm identifiers, the Argon2id parameters, the salt and the nonce. Parameters can be raised in a later version without changing the master secret.
* A wrong password and a damaged vault produce the same error.

## Consequences

* Each password guess costs an attacker 64 MiB of memory and three passes over it.
* Unlocking time in browsers is measured during the library evaluation of decision [0030](0030-library-evaluation.md).
* Random nonces are safe for the small number of writes a vault receives.
* The exact layout and test vectors are part of the architecture.
* Password rules and the behavior after failed attempts are set in the wallet design.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| PBKDF2 | Not memory-hard |
| scrypt | BSI recommends Argon2id instead |
| XChaCha20-Poly1305 | Not listed by BSI |
| First option of RFC 9106 with 2 GiB | Not feasible in browser extensions |

## References

* [RFC 9106, Argon2](https://www.rfc-editor.org/info/rfc9106)
* [SP 800-38D, GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final)
* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
