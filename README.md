# Quansium

Post-quantum security and privacy infrastructure built for [Elysium](https://elysium.kinetiq.xyz).

This repository holds the specifications, security model and decision records shared by every Quansium product. It is the reference point for design work. Source code lives in separate repositories.

## Products

| Product | Purpose | Status |
| --- | --- | --- |
| Core | Cryptographic engine in Rust: post-quantum signatures, key establishment, key management and verification | Planned |
| Developer API | SDK libraries and hosted services that expose Core to other projects | Planned |
| Wallet | Self-custodial wallet with smart accounts and hybrid post-quantum authorization | Planned |
| Privacy | Confidential transfers with selective disclosure | Planned |

## Principles

* **Security.** Conservative cryptography, explicit assumptions and independent review before production use.
* **Privacy.** Users decide what they reveal and to whom.
* **Post-quantum.** Protection is designed for adversaries with future quantum capabilities.
* **Open infrastructure.** Core and the SDK are intended for use by other projects.

## Cryptographic standards

| Standard | Algorithm | Role |
| --- | --- | --- |
| [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | ML-KEM | Key encapsulation |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | ML-DSA | Digital signatures |
| [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) | SLH-DSA | Hash-based digital signatures |
| [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) | ECDSA | Classical digital signatures on P-256 |
| [RFC 10073](https://www.rfc-editor.org/info/rfc10073) | Composite ML-DSA | Hybrid account signatures |

Parameter sets and implementations are selected in dedicated decision records.

## Scope of protection

Quansium protects the authorization of user accounts and the data handled by its own products. The security of Elysium itself, including its sequencer, bridges, administrative keys and settlement layer, is outside its control. Documentation and public material must not suggest otherwise.

## Contents

| Document | Description |
| --- | --- |
| [Requirements](requirements/README.md) | Scope, requirements and success criteria of each product |
| [Architecture](architecture/README.md) | Components, deployment, keys and main flows |
| [Specifications](specs/README.md) | Byte formats of signatures, keys, requests, phrases and the vault |
| [Security](security/README.md) | Threat model, trust in the network and incident response |
| [On-chain verification costs](research/verification-costs.md) | Measurements of signature verification on Elysium |
| [Composite signature cost](research/composite-signature-cost.md) | Measurements of composite ML-DSA-65 and ECDSA P-256 verification on Elysium |
| [Decision records](decisions/README.md) | Accepted architecture decisions and their reasoning |
| [Official channels](official-channels.md) | Channels that speak for Quansium and statements on tokens and keys |
| [Glossary](glossary.md) | Terms used across the project |
| [Contributing](CONTRIBUTING.md) | Workflow and writing conventions |
| [Security policy](SECURITY.md) | Reporting vulnerabilities |

## Roadmap

| Phase | Outcome |
| --- | --- |
| 1. Planning and architecture | Requirements, threat model, measurements, architecture |
| 2. Core | Cryptographic engine and SDK libraries |
| 3. Developer API | First API version, documentation and developer tools |
| 4. Wallet | Testnet wallet with smart accounts and hybrid signatures |
| 5. Privacy | Private transfer mechanisms integrated with the wallet |
| 6. Audits and growth | Independent audits, production rollout and further research |

Phase 1 was finished on 5 December 2026 and phase 2 on 25 December 2026 with the experimental release of [Core 0.1.0](https://github.com/Quansium/core/releases/tag/v0.1.0). The project is in phase 3.

## Disclaimer

Quansium is an independent project. It is not affiliated with, endorsed by or sponsored by Kinetiq or the Elysium network. Names of third parties are used only to identify their products.

The material in this repository is work in progress. It has not been independently audited and must not be relied on to protect assets.

## License

Text, tables and diagrams in this repository are licensed under [CC BY 4.0](LICENSE). Configuration files and code samples in fenced code blocks, except diagrams, are licensed under the [Apache License 2.0](LICENSE-CODE). Quoted material of third parties keeps its own terms, as set in [decision 0060](decisions/0060-documentation-license.md).

Copyright 2026 Quansium.
