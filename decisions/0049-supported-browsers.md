# 0049. Support browsers based on Chromium in the first wallet release

* Status: Accepted
* Date: 2026-12-04

## Context

[Decision 0018](0018-extension-wallet.md) delivers the wallet as a browser extension. [Decision 0048](0048-core-in-offscreen-document.md) runs Core in a worker of an offscreen document, so that a session is not tied to the lifetime of the service worker.

* The offscreen API exists in Chrome since version 109.
* Firefox does not support `background.service_worker`. In Manifest V3 its background pages are not persistent, and setting `persistent` to `true` is an error, as described in the [MDN reference of the background key](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background). Firefox has no offscreen API.
* Safari supports background scripts and a background service worker, according to the same reference. Its distribution and packaging differ from the stores of Chromium browsers.
* Native mobile and desktop applications are outside the current scope, as set in decision 0018.

## Decision

* The first release of the wallet supports Chrome and browsers based on Chromium, such as Edge and Brave, on desktop computers.
* A browser is listed as supported only after the tests of the extension pass in it.
* Firefox and Safari are evaluated after the first release, each with its own answer to the lifetime of a session.

## Consequences

* One design of the extension covers the first release.
* Users of Firefox and Safari cannot use the first release. This is stated as a known limitation in the [wallet requirements](../requirements/wallet.md).
* The supported browsers of the TypeScript package of Core are wider. Its tests run in Chromium, Firefox and WebKit, as described in the [Core design](../architecture/core.md#browsers-and-nodejs).

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Chromium browsers and Firefox from the first release | Firefox needs a separate design for the lifetime of a session, because its background pages are not persistent in Manifest V3 |
| Chromium browsers, Firefox and Safari from the first release | In addition, a separate packaging and distribution for Safari |

## References

* [chrome.offscreen](https://developer.chrome.com/docs/extensions/reference/api/offscreen)
* [MDN, background key of manifest.json](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background)
* [Decision 0018](0018-extension-wallet.md)
