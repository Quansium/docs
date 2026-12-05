# 0010. Use signed commits and pull requests

* Status: Accepted
* Date: 2026-12-01

## Context

The repositories contain security-sensitive material and may become public with their full history.

## Decision

* Every commit is signed. Project members commit under the Quansium identity.
* Changes reach `main` through reviewed pull requests with squash merge.
* Commit messages follow Conventional Commits.
* Repository content is written in English.
* Third-party GitHub Actions are pinned to a full commit hash.

## Consequences

* The origin of each change can be verified.
* The history of `main` contains one commit for each reviewed change.
* Squash merges are created and signed by GitHub, while commits on branches are signed with the project key.
