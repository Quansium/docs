# 0001. Record architecture decisions

* Status: Accepted
* Date: 2026-12-01

## Context

Quansium combines cryptography, smart contracts, client applications and hosted services. Reviewers and auditors need to know which choices were made and why. This reasoning is lost when it exists only in conversations or code.

## Decision

Significant decisions are stored as numbered records in this repository. A record is required for choices that affect security, public interfaces, dependencies, licensing or user data.

Accepted records are kept unchanged, apart from status updates and factual corrections. A new record supersedes an old one.

## Consequences

* The reasoning behind the design can be reviewed together with the design.
* Work that depends on an unresolved decision waits for its record.

## References

* [Documenting Architecture Decisions, Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
