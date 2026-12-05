# 0011. Provide a backup phrase and a delayed recovery key

* Status: Accepted
* Date: 2026-12-01
* Amends: [0007](0007-hybrid-authorization.md)

## Context

Decision 0007 rules out recovery based on classical signatures. Users still need a way to regain access after losing a device or a backup.

BSI TR-02102-1, version 2026-01, section 5.3.4, states that hash-based signatures can in principle be used alone. ANSSI treats hybridization as optional for them. SLH-DSA relies only on the security of hash functions.

## Decision

* A backup phrase restores the master secret from which the hybrid account keys are derived.
* An account may register one optional SLH-DSA recovery key, which is intended to be stored offline.
* A recovery request signed with the recovery key starts a delay. After the delay it replaces the account keys.
* A pending request can be cancelled with hybrid authorization.
* The recovery key can only replace account keys. It cannot move assets or change other settings.
* Adding, replacing or removing the recovery key requires hybrid authorization.
* The recovery key is generated from entropy that is independent of the master secret.

This is the only exception to the rule in decision 0007 that changes of keys require a hybrid signature. It does not allow authorization with a classical signature alone.

## Consequences

* Recovery protects against loss of the account keys. It does not protect against their theft, because a party that holds both account keys can move assets immediately and cancel a request.
* Loss of the backup phrase is recoverable only if a recovery key was registered.
* Theft of the recovery key can be countered during the delay, which requires monitoring of the account.
* SLH-DSA signatures do not fit into the 8,192 byte limit of ERC-7562 at the levels recommended by BSI. A recovery request is therefore submitted as a regular transaction that any party may pay for.

## Open questions

* Length of the delay and whether the user can choose it.
* Parameter set. SLH-DSA 192s produces 16,224 bytes. Smaller sets in SP 800-230 are a draft.
* Gas cost of SLH-DSA verification on Elysium.
* Format and storage of the recovery key.

## References

* [BSI TR-02102-1](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html)
* [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [SP 800-230, initial public draft](https://csrc.nist.gov/pubs/sp/800/230/ipd)
* [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)
