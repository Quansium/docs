# 0051. Create the recovery phrase in the extension and keep it on paper

* Status: Accepted, amended by [0075](0075-recovery-request-in-one-call.md)
* Date: 2026-12-04

## Context

[Decision 0040](0040-recovery-phrase.md) keeps the recovery key as a recovery phrase of 25 words. Its encoding is defined in [phrases](../specs/phrases.md). The [main flows](../architecture/flows.md) leave open on which device the phrase is created and entered, and how a signed recovery request reaches the extension.

* The recovery key replaces the account keys after the delay, so the phrase protects against the loss of the backup phrase or of the device, as set in [decision 0011](0011-recovery.md).
* CORE-012 requires that the recovery secret comes from entropy independent of the master secret.
* The clipboard of the operating system can be read by other programs, and a file is one more copy of the secret that has to be protected.

## Decision

* The extension creates the recovery phrase in Core, from a new recovery secret, and shows it once.
* The user writes the phrase on paper and confirms it by entering words chosen by the extension.
* The extension offers no copy to the clipboard and no export to a file, and it stores neither the phrase nor the recovery secret.
* For a recovery, the user enters the phrase in the new extension. Core opens a separate session from the phrase, signs the recovery request and closes the session, as set in [decision 0044](0044-session-handles.md). The request does not move between devices.
* The backup phrase follows the same rules for display and confirmation.

## Consequences

* Creation and recovery need no device other than the computer with the extension.
* Malware present on the device when the phrase is created sees both phrases. This is part of the residual risk of malware on the device in the [threat model](../security/threat-model.md#residual-risks).
* Paper can be lost, damaged or found by others. The wallet explains how to store the phrase and that a stolen phrase can start a recovery, which the owner can cancel during the delay.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A separate offline device that creates the phrase and passes only the public key, for example as a QR code | Stronger separation, but a procedure that most users would not complete |
| An additional export to an encrypted file | One more copy of the secret to protect |

## References

* [Decision 0011](0011-recovery.md)
* [Decision 0040](0040-recovery-phrase.md)
* [Phrases](../specs/phrases.md)
