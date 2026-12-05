# 0005. Use separate repositories

* Status: Accepted, amended by [0030](0030-library-evaluation.md)
* Date: 2026-12-01

## Context

Some parts of Quansium are intended to become public, others are not. GitHub visibility applies to a whole repository.

## Decision

Each product area has its own repository.

| Repository | Contents | Created in |
| --- | --- | --- |
| `docs` | Specifications, security model, decisions | Phase 1 |
| `core` | Cryptographic engine and SDK | Phase 2 |
| `api` | Hosted services | Phase 3 |
| `contracts` | Smart accounts and on-chain verifiers | When its first work starts |
| `wallet` | Browser extension and web application | Phase 4 |
| `privacy` | Private transfer protocol | Phase 5 |

All repositories start private. Each one is published only after a separate review of its contents and full history.

## Consequences

* Repositories exchange code through versioned releases.
* Every commit must be suitable for publication from the first day.
* Branch protection is not available for private repositories on the current GitHub plan, so the workflow is enforced by convention until publication.
