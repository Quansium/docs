# 0047. Publish releases through trusted publishing after a manual approval

* Status: Accepted, amended by [0079](0079-npm-staged-publishing.md)
* Date: 2026-12-03

## Context

Core is released as the crates `quansium-verify` and `quansium-core` on crates.io and as a package on npm, as set in [decision 0042](0042-core-crates.md). The requirements for releases are:

* GEN-004: release builds are reproducible and signed.
* GEN-107: publication requires an approval that is separate from the build system.
* GEN-104: secrets of the project infrastructure are kept in a secret manager and rotated.
* GEN-106 and GEN-110: accounts with rights to releases use phishing-resistant authentication, and access to release credentials is documented.

THR-203 describes a malicious update of the extension, and THR-204 a dependency with malicious code. Core reaches the extension through the TypeScript package, and for applications that use the SDK it is such a dependency.

The platforms offer these functions:

* npm accepts [trusted publishing](https://docs.npmjs.com/trusted-publishers) from GitHub Actions without a token. It creates provenance automatically when a public package is published from a public repository, and not for private repositories.
* crates.io implemented [trusted publishing](https://blog.rust-lang.org/2025/07/11/crates-io-development-update-2025-07/) for GitHub Actions in July 2025. A trusted publisher can be configured only after the first version of a crate was published manually.
* Both registries can limit trusted publishing to one workflow and one environment of GitHub Actions.
* An [environment](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) of GitHub Actions can require the approval of a named reviewer before a job runs. On the Free, Pro and Team plans this is available only for public repositories.
* [Artifact attestations](https://github.com/actions/attest-build-provenance) sign build results through Sigstore. On the Free, Pro and Team plans they are available only for public repositories.

## Decision

* Releases are published only from the public `core` repository.
* A release starts when a version tag is pushed. The workflow runs all tests, builds the WebAssembly module twice in separate jobs and compares their SHA-256. A difference stops the release.
* The publication job runs in an environment named `release`, which requires the approval of the user. Before the approval, the user builds the module on their own computer from the same tag and compares its SHA-256 with the result of the workflow.
* After the approval, the job publishes the crates through trusted publishing on crates.io and the package through trusted publishing on npm, with provenance. Both registries accept publication only from this workflow in the environment `release`.
* The job creates artifact attestations for the WebAssembly module, the `.crate` files and the npm package, and a software bill of materials in CycloneDX format. The release notes contain the SHA-256 of the module.
* No publication token is stored in GitHub or in the repository.
* The first version of each package is published by the user from their own computer, from the same tag and after the same comparison, with a token that is limited to publishing these packages, has the shortest available expiry and is revoked right after use. The trusted publisher is configured next, and every later version is published by the workflow.
* The project has no signing key of its own for releases.

## Consequences

* Users can check that a package was built by the workflow of the `core` repository from a given commit.
* The build system cannot publish without the approval, and the approval follows an independent build on another computer, which meets GEN-107 and checks the reproducibility required by GEN-004.
* There are no long-lived publication credentials to keep, rotate or leak, in line with GEN-104.
* The first version of each package has no provenance from its registry, and its origin is shown by the hash in the release notes and by the attestations of the workflow.
* Control over releases rests with the Quansium account on GitHub, the accounts on both registries and the approval of one person. These accounts use security keys as required by GEN-106, and their recovery is documented as required by GEN-110.
* Signatures depend on GitHub and Sigstore. A signing key of the project can be added later through a new decision.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Signing key of the project, for example minisign | Needs a protected key with a passphrase, a backup and rotation, all kept by one person |
| Signing key of the project together with trusted publishing | Two signing procedures for one person |
| Publication tokens stored as secrets of the repository | Long-lived credentials that can leak through the workflow, against GEN-104 |

## References

* [Trusted publishing on npm](https://docs.npmjs.com/trusted-publishers)
* [Trusted publishing on crates.io](https://blog.rust-lang.org/2025/07/11/crates-io-development-update-2025-07/)
* [RFC 3691](https://rust-lang.github.io/rfcs/3691-trusted-publishing-cratesio.html)
* [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
* [attest-build-provenance](https://github.com/actions/attest-build-provenance)
* [Decision 0042](0042-core-crates.md)
