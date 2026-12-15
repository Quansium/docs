# 0081. Mask the inverse of the ECDSA nonce

* Status: Accepted
* Date: 2026-12-14
* Amends: [0078](0078-mask-p256-multiplications.md)

## Context

Since decision [0078](0078-mask-p256-multiplications.md), the multiplications of the P-256 base point use random masks, because in V8 their time depended on the scalar. The nonce was still inverted without a mask, and the private key was multiplied in the equation of the signature without one.

* The inversion of `crypto-bigint` takes a fixed number of steps without branches on the value, and the timing tests of signing found no dependence.
* The engine of the browser makes the machine code, so this cannot be checked for every user. The reason for the masks of the multiplications holds for the other steps too.
* A small part of the bits of many nonces is enough to compute an ECDSA private key.

## Decision

* Core computes `s` with a second random factor `f` for each signature: the inverse of `k * f`, multiplied with the sum of `z * f` and `r * (d * f)`. Here `k` is the nonce, `d` the private key, and `z` the digest as a scalar.
* The factor is drawn and reduced like the mask of decision 0078. If the random source fails, signing fails.

## Consequences

* After the conversion of the nonce and the private key to scalars, they are used only in a subtraction or in a product with a random value.
* The signatures are the same for every factor. Tests compare them with those of `p256`.
* Signing draws 48 more random bytes and takes a few more multiplications of scalars, which is far below one percent of its time.
* The timing tests are repeated on the final code before the release.

## References

* [Decision 0078](0078-mask-p256-multiplications.md)
* [Security review of Core](https://github.com/Quansium/core/blob/main/requirements/security-review.md)
