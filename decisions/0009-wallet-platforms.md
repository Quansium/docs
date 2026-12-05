# 0009. Ship the wallet as a browser extension and web application

* Status: Superseded by [0018](0018-extension-wallet.md)
* Date: 2026-12-01

## Context

Core has to be available on every platform supported by the wallet. Decentralized applications are used mainly in the browser.

## Decision

Quansium Wallet is delivered as a browser extension and a web application. Native mobile and desktop applications are outside the current scope.

## Consequences

* Core must compile to WebAssembly and be tested there, including for timing behavior.
* A web application is delivered by a server on each visit, so a compromised server can replace the code. The threat model must define the operations allowed in the web application and the required protections.
* Keys cannot rely on secure hardware available to native applications. Use of WebAuthn is evaluated separately.
* Core keeps a platform-independent design, so native targets can be added later.
