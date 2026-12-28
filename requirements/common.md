# Common requirements

## Development

| ID | Requirement |
| --- | --- |
| GEN-001 | Every change MUST be signed, reviewed and covered by automated checks. |
| GEN-002 | Dependencies MUST be pinned, checked for known vulnerabilities and checked for license compatibility. |
| GEN-003 | Releases MUST include a software bill of materials. |
| GEN-004 | Release builds MUST be reproducible and signed. |
| GEN-005 | Public interfaces MUST follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). |
| GEN-006 | Continuous integration MUST run with the minimum permissions needed. |

## Security

| ID | Requirement |
| --- | --- |
| GEN-101 | The threat model MUST be reviewed at the start of each phase and after each relevant change. |
| GEN-102 | Vulnerabilities MUST be handled according to the [security policy](../SECURITY.md). |
| GEN-103 | Each product MUST have a documented incident response procedure before public release. |
| GEN-104 | Secrets used by project infrastructure MUST be stored in a dedicated secret manager and rotated. |
| GEN-105 | Mainnet deployment MUST NOT take place before the release gates are met. |
| GEN-106 | Accounts with rights to repositories, releases, stores or domains MUST use phishing-resistant authentication. |
| GEN-107 | Publication of a release MUST require an approval that is separate from the build system. |
| GEN-108 | Project domains MUST use DNSSEC and restrict certificate issuance. |
| GEN-109 | Official channels, store identifiers and contract addresses MUST be published in one signed location. |
| GEN-110 | Access to release credentials MUST be documented so that loss of one person does not block security fixes. |

## Data protection

| ID | Requirement |
| --- | --- |
| GEN-201 | Wallet and Privacy MUST NOT send telemetry. |
| GEN-202 | Data minimization MUST be applied by design. Each stored data category MUST have a purpose and a retention period. |
| GEN-203 | Personal data MUST NOT be written to the blockchain by project services. |
| GEN-204 | External services contacted by a client MUST be listed, together with the data they receive. |
| GEN-205 | A data protection impact assessment MUST be considered for each product before public release. |

## Communication

| ID | Requirement |
| --- | --- |
| GEN-301 | Security claims MUST name the protected property and its assumptions. |
| GEN-302 | Absolute terms such as "unbreakable" MUST NOT be used. |
| GEN-303 | Experimental releases MUST be labeled as such. |
| GEN-304 | Statements about third parties MUST follow [decision 0003](../decisions/0003-independent-project.md). |

## Operations

| ID | Requirement |
| --- | --- |
| GEN-401 | Products MUST keep user assets accessible if project services are unavailable. |
| GEN-402 | Infrastructure MUST be defined as code and restorable from backup. |
| GEN-403 | Service status MUST be published for public services. |

## Legal

| ID | Requirement |
| --- | --- |
| GEN-501 | Before a legal entity exists, the project MUST NOT sell services or collect personal data of users of its products. |
| GEN-502 | Applicability of Regulation (EU) 2024/2847 MUST be assessed before a product is made available on the Union market. |
| GEN-503 | Products MUST NOT depend on a project token. A function of the token in a product requires a separate decision. |
