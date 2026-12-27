# 0086. Verify plain signatures in the Developer API

* Status: Accepted
* Date: 2026-12-27
* Amends: [0042](0042-core-crates.md)

## Context

API-001 requires that the Developer API verifies ML-DSA, SLH-DSA and hybrid signatures. `quansium-verify` verifies only the formats of Quansium, and [decision 0042](0042-core-crates.md) allows the API to depend on no other crate of the project. Developers without Quansium accounts sign with plain ML-DSA and SLH-DSA.

`quansium-verify` itself uses the libraries `fips204` and `fips205`, so they are already a part of the service. They support all parameter sets of the standards. They also contain key generation and signing.

## Decision

* The API verifies plain signatures with `fips204` and `fips205` directly. Their versions are the ones that `quansium-verify` uses.
* The API uses only verification. A lint in its CI forbids the interfaces of both libraries for key generation and signing. It still never depends on `quansium-core`.
* It accepts the parameter sets of NIST category 3 and 5, as [decision 0020](0020-security-level.md) requires for Quansium: ML-DSA-65, ML-DSA-87 and the eight sets of SLH-DSA with 192 and 256 bits. It refuses other sets with an error of their own.
* It accepts pure signatures with an optional context. Pre-hashing is not supported.
* Each parameter set has its own cost in the limits of an access key, set from measurements.

## Consequences

* API-001 is covered without a new release of Core.
* The SDK does not offer this function. Clients that want to check a result locally, as API-104 allows, use a library of their choice.
* An update of `fips204` or `fips205` in Core is made in the API at the same time.
* A valid result says only that the signature belongs to the public key in the request. The API does not know who holds the key.
* Projects that use ML-DSA-44 or SLH-DSA with 128 bits cannot use the API.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Add the function to `quansium-verify` | Needs a new release of Core for a function that accounts do not use |
| Accept all parameter sets of the standards | The API would confirm signatures below the level that Quansium requires |
| Accept only ML-DSA-65 and SLH-DSA-SHA2-192s | Of little use for projects outside Quansium |

## References

* [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
* [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
* [Developer API requirements](../requirements/api.md)
