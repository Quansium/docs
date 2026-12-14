# 0078. Mask the multiplications of the P-256 base point

* Status: Accepted, amended by [0081](0081-mask-the-inverse-of-the-nonce.md)
* Date: 2026-12-11

## Context

In WebAssembly in Node.js, the timing tests of decision [0076](0076-timing-on-desktop.md) gave repeated values above the threshold for the P-256 public key, up to 27.8, and for ECDSA signing. Diagnostic tests with the same private keys showed that the time of the multiplication of the base point depends on its scalar, with differences up to 0.4 microseconds of about 0.6 milliseconds.

* The first measurements used tests with the error described in decision [0077](0077-timing-values-without-a-cause-in-the-code.md). With the corrected tests, a single multiplication without a mask still gave values from 5.4 to 9.8 in five of seven repetitions, with differences up to 0.2 microseconds.
* Natively these values do not repeat.
* With only the baseline compiler or only the optimising compiler of V8 they do not appear. They appear when V8 replaces the code of the first with that of the second while it runs, which is its default. Inlining is not the cause, and the cause inside V8 is not known.
* The difference is far above one clock cycle, so the conditions of decision 0077 do not hold and the values block the release.
* An application that uses Core cannot choose the compilers of V8 in the browser of a user.
* `SigningKey` of `p256` multiplies the private key with the base point for every signature, and then the nonce.

## Decision

* Core computes the P-256 public key as the sum of `m * G` and `r * G`, where `m` is a new random mask in the range of private keys for each call and `r` is the private key minus `m`.
* ECDSA signing multiplies only the nonce with the base point, with a new random mask in the same way. The private key is not multiplied with the base point during signing.
* Core computes the equation of the ECDSA signature with the scalars and points of `p256`. The nonce follows RFC 6979 with 32 random bytes as additional data, as set in decision [0023](0023-composite-signature.md), from the crate `rfc6979` that `p256` uses.
* The mask comes from the random source of Core and is reduced like a private key from 48 bytes. If the source fails, the operation fails, as required by CORE-104.

## Consequences

* The time of each multiplication depends on a random value instead of a secret, whatever the engine does with the code. With the corrected tests the masked public key and masked signing stayed below 2.0 in WebAssembly and natively, while a single multiplication without a mask still gave values up to 9.8 in WebAssembly.
* Public keys and signatures do not depend on the mask. Tests compare the signatures with those of `p256` for the same additional data.
* The public key takes two multiplications instead of one, about 1.2 instead of 0.6 milliseconds in WebAssembly. Signing still takes two.
* Deriving the public keys of an account needs randomness and can fail with an error of the random source.
* Code of the project handles the private key and the nonce in the equation of the signature. Decision [0004](0004-proven-implementations.md) limits this only for ML-DSA, SLH-DSA and ML-KEM. The arithmetic stays in `p256`, and Core verifies every signature before it releases it, as required by CORE-109.
* The security review of Core before a release has to cover this code.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Accept the values | The time depends on the private key, and the difference is far above one clock cycle |
| Only document the limit for V8 | Leaves the dependence in the wallet, which runs in browsers based on Chromium |
| Mask the private key for the public key only | Signing stayed above the threshold |
| Sign with `SigningKey` of `p256` and mask only the private key | The library multiplies the nonce without a mask |
| Another P-256 library | Every multiplication written in WebAssembly passes through the same compilers |

## References

* [Decision 0077](0077-timing-values-without-a-cause-in-the-code.md)
* [Decision 0023](0023-composite-signature.md)
* [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979)
