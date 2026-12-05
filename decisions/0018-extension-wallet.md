# 0018. Deliver the wallet as a browser extension

* Status: Accepted
* Date: 2026-12-01
* Supersedes: [0009](0009-wallet-platforms.md)

## Context

A web application is downloaded from a server on each visit. Control over the server or the domain allows an attacker to replace the code for all users. A browser extension is installed as a versioned package.

## Decision

* The browser extension is the only client that holds keys and signs.
* A companion web application may be provided. It connects to the extension in the same way as any other decentralized application and never receives keys or backup phrases.
* Native mobile and desktop applications remain outside the current scope.

## Consequences

* Compromise of the web application can lead to deceptive requests, not to disclosure of keys. The extension decodes every request.
* The companion application is not needed to use an account.
* Distribution of the extension becomes a critical asset.
* Core must compile to WebAssembly and be tested there, including for timing behavior.
* Core keeps a platform-independent design, so native targets can be added later.
