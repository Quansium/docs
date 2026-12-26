# 0085. Libraries of the Developer API

* Status: Accepted
* Date: 2026-12-26

## Context

The Developer API is one service in Rust that depends only on `quansium-verify`, as set in [decision 0042](0042-core-crates.md). Its [design](../architecture/api.md) requires TLS 1.3 with the hybrid key exchange X25519MLKEM768, which `rustls` provides with `aws-lc-rs`. The libraries for HTTP were left open.

## Decision

| Part | Library |
| --- | --- |
| HTTP server | `hyper` with `hyper-util` |
| Routing and responses | `axum` |
| Runtime | `tokio` |
| TLS | `rustls` and `tokio-rustls` with `aws-lc-rs` |
| JSON | `serde` and `serde_json` |
| HMAC of the access keys | `hmac` and `sha2`, the same crates as in Core |
| Verification | `quansium-verify`, the published version |

* Direct dependencies are pinned to exact versions and checked every day for advisories, as in Core.
* The service ends TLS itself. No proxy in front of it reads requests.
* The service sets its own limits for sizes, times and open connections, because the libraries leave most of them open.
* An error of a library is never returned to a client, because it can contain a part of the request.

## Consequences

* `aws-lc-rs` contains C and assembly code of AWS-LC, so the build needs a C compiler. It is the only cryptographic library of the service outside the crates of Core, and it is used only for the transport.
* The service has more dependencies than Core. A malicious one could report false results or read requests, but it cannot sign, because the service holds no keys of users.
* `quansium-verify` offers the formats of Quansium only. Verification of ML-DSA and SLH-DSA signatures outside these formats needs a further decision.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| `hyper` without `axum` | Routing and responses would be own code, with a small reduction of dependencies |
| `rustls` with `ring` | Does not provide X25519MLKEM768 |
| TLS ended by a proxy | One more component that reads requests and has to be configured and updated |

## References

* [axum](https://docs.rs/axum/0.8.9/axum/)
* [Key exchange groups of rustls with aws-lc-rs](https://docs.rs/rustls/0.23.49/rustls/crypto/aws_lc_rs/kx_group/index.html)
* [Developer API requirements](../requirements/api.md)
