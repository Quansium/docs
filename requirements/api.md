# Developer API requirements

The Developer API offers hosted access to functions that do not need secret keys. The scope below follows [decision 0017](../decisions/0017-api-first-release.md).

## Functional

| ID | Requirement |
| --- | --- |
| API-001 | The API MUST verify ML-DSA, SLH-DSA and hybrid signatures, individually and in batches. |
| API-002 | The API MUST return the public key state of a Quansium account together with the block it was read from. |
| API-003 | The account contract MUST be the only source of truth for account keys. The API MUST NOT maintain an independent registry. |
| API-004 | The API MUST prepare operations for Quansium accounts, including encoding, gas estimation and simulation. |
| API-005 | The API MUST report algorithm, parameter set and format version in each verification result. |
| API-006 | The interface MUST be described by a versioned OpenAPI document. |
| API-007 | Incompatible changes MUST be released under a new version. The previous version MUST remain available for an announced period. |
| API-008 | The API MUST support a test environment that uses Elysium testnet. |

## Security

| ID | Requirement |
| --- | --- |
| API-101 | The API MUST NOT receive, generate, store or reconstruct private keys, backup phrases or shares of them. |
| API-102 | Requests that contain material recognized as a private key or backup phrase MUST be rejected and MUST NOT be logged. |
| API-103 | The SDK MUST recompute the hash of every prepared operation and MUST present its decoded content before signing. |
| API-104 | The SDK MUST be able to check API results locally or against a node chosen by the client. |
| API-105 | Compromise of the API MUST NOT enable forged authorization or movement of assets. |
| API-106 | Access MUST be authenticated, rate limited and limited in size and computation for each request. |
| API-107 | Access credentials MUST be stored only as keyed hashes and MUST support rotation and revocation. |
| API-108 | Transport MUST use TLS 1.3. Hybrid post-quantum key agreement SHOULD be enabled where clients support it. |

## Data

| ID | Requirement |
| --- | --- |
| API-201 | The API MUST store only the data needed for access control, limits, billing and security. |
| API-202 | Request contents MUST NOT be stored after the response, except where a client explicitly enables it. |
| API-203 | Security logs MUST have a documented retention period. The period is 30 days, as set in the [API design](../architecture/api.md#data-and-logs). |
| API-204 | Personal data MUST NOT be collected before a legal entity is responsible for it. |

## Commercial

| ID | Requirement |
| --- | --- |
| API-301 | The API MUST support a free tier and paid monthly tiers with separate limits. |
| API-302 | Paid access MUST NOT be offered before a legal entity exists. |
| API-303 | Security fixes MUST be available to all tiers at the same time. |

## Success criteria

| Criterion | Target |
| --- | --- |
| Single verification, server time, 95th percentile | 20 ms, **proposed** |
| Monthly availability in the first public version | 99.5 percent, **proposed** |
| Time from registration to first verified signature using the documentation | 15 minutes, **proposed** |
| Differences between API and SDK verification results in automated tests | 0 |

## Out of scope

* Key custody and server-side signing
* A bundler for external projects in the first release
* Sponsored gas
* Networks other than Elysium
