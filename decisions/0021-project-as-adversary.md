# 0021. Treat the project as a possible adversary

* Status: Accepted
* Date: 2026-12-01

## Context

Users depend on software and services delivered by the project. Project accounts, servers and people can be compromised or coerced.

## Decision

The threat model treats Quansium services, release credentials and people with access as possible adversaries. Control over project services alone must not allow movement of user assets or disclosure of private data.

## Consequences

* Accounts contain no roles for the project.
* Accounts remain usable without project services.
* Builds are reproducible and releases are signed, so that others can compare packages with sources.
* Distribution of malicious client updates remains the main residual risk. It is reduced by controls over publication and cannot be excluded.
