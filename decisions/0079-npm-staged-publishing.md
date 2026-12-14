# 0079. Approve the npm package a second time on npm

* Status: Accepted
* Date: 2026-12-14
* Amends: [0047](0047-release-publication.md)

## Context

Decision [0047](0047-release-publication.md) publishes releases through a workflow on GitHub after one approval in the environment `release`. Whoever controls the account on GitHub could change the workflow, approve the job and publish a malicious package. THR-508 describes a malicious or altered version of Core in a registry.

* npm offers [staged publishing](https://docs.npmjs.com/staged-publishing). A workflow places a version in a staging area, and the version becomes public after a maintainer approves it with the second factor of the account on npm.
* A [trusted publisher](https://docs.npmjs.com/trusted-publishers) of npm can be limited to staging. New configurations allow only staging unless direct publication is selected.
* `npm login` opens a [session of two hours](https://github.blog/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/), in which npm asks for the second factor before a publication. An access token is not needed for a publication by hand.
* crates.io can [limit a crate](https://blog.rust-lang.org/2026/01/21/crates-io-development-update/) to trusted publishing. It has no second approval of its own.

## Decision

* The workflow only stages the npm package. The trusted publisher on npm is limited to staging.
* The user compares the staged package with the SHA-256 of the release and approves it on npm with a security key.
* The release on GitHub is created after both registries have the version with the hashes of the workflow.
* The first version of the npm package is published by the user in a session of `npm login`, without an access token, and the session is ended afterwards. The first version of the crates uses a limited token, as set in decision 0047.
* After the first version, the npm package does not accept tokens, and both crates accept only trusted publishing.
* Version tags of `core` cannot be moved or deleted, and the environment `release` accepts only version tags and cannot be bypassed by administrators.

## Consequences

* Control over the account on GitHub is not enough to publish the npm package, which reaches the extension and applications on the web.
* The crates still depend on the approval on GitHub alone.
* Each release needs two approvals by the same person.
* A failed release cannot reuse its tag and gets a new version.
* The documentation of npm does not state whether a staged version gets provenance from the registry. This is checked with the first staged version. The attestations of the workflow do not depend on it.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Direct publication by the workflow | One compromised account is enough for a malicious version |
| Publication of every version by hand | No provenance, and the files would not come directly from the workflow |

## References

* [Staged publishing](https://docs.npmjs.com/staged-publishing)
* [Trusted publishing on npm](https://docs.npmjs.com/trusted-publishers)
* [Session tokens of npm](https://github.blog/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/)
* [Trusted publishing only on crates.io](https://blog.rust-lang.org/2026/01/21/crates-io-development-update/)
* [Decision 0047](0047-release-publication.md)
