# 0048. Run Core in a worker of an offscreen document

* Status: Accepted
* Date: 2026-12-04

## Context

[Decision 0044](0044-session-handles.md) keeps the unlocked master secret inside the WebAssembly instance of Core. A session therefore lasts at most as long as the instance. WAL-302 requires an automatic lock after inactivity, so a session should end when the user or the lock ends it, and not earlier.

The [service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle) of Chrome describes these limits:

* Chrome stops the service worker of an extension after 30 seconds without events or calls of extension APIs. Its memory is lost.
* A single event or API call that takes longer than 5 minutes also ends the worker.
* Chrome advises against keeping the service worker alive indefinitely.

The [offscreen API](https://developer.chrome.com/docs/extensions/reference/api/offscreen) of Chrome, available since Chrome 109, offers a hidden extension document:

* An extension can have one offscreen document open at a time.
* The reason `WORKERS` allows the document to start workers.
* Only the reason `AUDIO_PLAYBACK` closes the document automatically. All other reasons set no limit on its lifetime.
* The document can use only the `runtime` API of the extension APIs.

## Decision

* The extension creates an offscreen document with the reason `WORKERS`. The document starts one dedicated worker, which holds the only WebAssembly instance of Core that opens sessions.
* The service worker routes messages between the wallet window, the content scripts and the worker of Core. It holds no secrets and no session.
* A session ends when the user locks the wallet, when the automatic lock of WAL-302 takes effect, when the browser closes and when the extension is updated or reloaded. On lock, Core closes the session and erases the master secret, and the extension may close the offscreen document.
* The worker passes one call at a time to the instance, as described in the [Core design](../architecture/core.md#webassembly-boundary).

## Consequences

* A session survives the stop of the service worker, so the user does not enter the password again after short pauses.
* The master secret stays in one instance in one worker. The service worker and the wallet window hold only session handles and public data.
* The offscreen API exists only in Chrome and browsers based on Chromium. Other browsers need their own design, as set in [decision 0049](0049-supported-browsers.md).
* Content scripts can send extension messages as well. The offscreen document therefore accepts messages only from the service worker and the wallet window, as required by WAL-304.
* The memory of an unlocked instance can still be read by malware with the rights of the user, as stated by THR-205.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Core in the service worker | The session ends after 30 seconds without events, or the worker has to be kept alive against the advice of Chrome |
| Core only in the wallet window | The session ends when the window closes, so almost every request of an application would need the password |
| Master secret in the session storage of the extension | Rejected in decision 0044 |

## References

* [Chrome extension service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle)
* [chrome.offscreen](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
* [Decision 0044](0044-session-handles.md)
