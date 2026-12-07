# 0075. Sign a recovery request in one call

* Status: Accepted
* Date: 2026-12-07
* Amends: [0044](0044-session-handles.md) and [0051](0051-recovery-phrase-handling.md)

## Context

Decisions [0044](0044-session-handles.md) and [0051](0051-recovery-phrase-handling.md) have Core open a separate session from the recovery phrase to sign a recovery request, and close it after the signature. The [recovery flow](../architecture/flows.md#recovery-with-the-recovery-key) also derives the recovery key from the phrase in such a session, to find the account.

* The recovery phrase serves two calls in a recovery: the recovery key for the search, and the signature of the request.
* A session stays open until the wrapper closes it. If the wrapper does not close it, for example after an error between the calls, the recovery secret stays in the memory of the instance until the instance is discarded.

## Decision

* Core signs a recovery request in one call. The call takes the recovery phrase, the chain ID, the account and the request, and returns the SLH-DSA signature.
* Core derives the recovery key from the recovery phrase in one call as well.
* The recovery secret exists only during each call and is erased before it returns.
* Core verifies the signature with the recovery key before it returns it, as required by CORE-109.
* No session is opened from the recovery phrase. The other rules of decisions 0044 and 0051 remain in force.

## Consequences

* No handle of a recovery session exists, so none can be left open.
* The recovery phrase crosses the boundary once for each call. The extension keeps the entered phrase from the search until the signature. Copies of user input remain in the JavaScript heap in either design, as stated by THR-209.
* A new signature, for example after the recovery counter has changed, needs the phrase again.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A separate session from the recovery phrase, as set before | One more handle that the wrapper has to close, and the recovery secret stays in memory if it does not |

## References

* [Decision 0044](0044-session-handles.md)
* [Decision 0051](0051-recovery-phrase-handling.md)
* [Requirements of Core](../requirements/core.md)
* [Recovery request](../specs/recovery-request.md)
