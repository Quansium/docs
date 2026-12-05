# 0043. Connect WebAssembly and TypeScript through an own interface

* Status: Accepted
* Date: 2026-12-03

## Context

The TypeScript package uses Core compiled to WebAssembly, as set in [decision 0012](0012-sdk-languages.md). Data crosses between JavaScript and the linear memory of the WebAssembly instance through buffers.

* `wasm-bindgen` generates the JavaScript code that allocates, copies and frees these buffers, and the version of that code must match the version of its command line tool.
* The library evaluation of [decision 0030](0030-library-evaluation.md) used its own exports with pointers and lengths. They ran in Node.js and in Chromium.
* `getrandom` 0.4.3 has no default source of randomness for `wasm32-unknown-unknown`. It offers the feature `wasm_js`, which depends on `wasm-bindgen` and `js-sys` and which its documentation advises against in libraries, and a `custom` backend that calls a function provided by the build.
* `crypto.getRandomValues` of the [Web Cryptography API](https://w3c.github.io/webcrypto/#Crypto-method-getRandomValues) fills at most 65,536 bytes per call.
* CORE-102 requires that secrets are erased, and CORE-106 allows `unsafe` only at documented foreign function boundaries.

## Decision

* `quansium-wasm` exports a small set of functions that take pointers and lengths into linear memory and return a status code. All `unsafe` code of Core is in one module of this crate, and each function documents its conditions.
* Core erases every buffer that held secret data before it is released. The TypeScript wrapper releases buffers only through an export that erases them, and it overwrites its own copies of secret bytes after use.
* The project writes the TypeScript wrapper and its type definitions.
* Randomness in WebAssembly comes from the `custom` backend of `getrandom`, which calls a function imported from the host. The wrapper implements it with `crypto.getRandomValues` in parts of at most 65,536 bytes. A failure ends the operation with an error, as required by CORE-104.
* Builds of Core contain neither `wasm-bindgen` nor `js-sys`.

## Consequences

* Core decides when each buffer with secret data is erased. Strings and other values in the JavaScript heap remain outside its control, as stated by THR-209.
* Fewer dependencies reach the extension, which reduces the exposure of THR-204.
* The wrapper and the exports are code of the project and need their own tests in browsers and in Node.js, set later in phase 1.
* The same module runs in browsers and in Node.js, which both provide `crypto.getRandomValues`.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| `wasm-bindgen` with generated code and types | Buffers with secrets are allocated and freed by generated code, and more dependencies reach the extension |
| Feature `wasm_js` of `getrandom` | Brings `wasm-bindgen` and `js-sys` into the build |
| WebAssembly component model | Browsers do not load components directly, so a further translation step would be needed |

## References

* [getrandom](https://docs.rs/getrandom/0.4.3/getrandom/)
* [Web Cryptography API](https://w3c.github.io/webcrypto/)
* [Decision 0030](0030-library-evaluation.md)
