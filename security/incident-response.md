# Incident response

This procedure covers security incidents of all products of Quansium, as required by GEN-103. It applies together with the [security policy](../SECURITY.md), which describes how vulnerabilities are reported. Each product has its own part. The parts of the Developer API and of the wallet are added before their release, in phases 3 and 4.

## Incidents

An incident is any of these events:

* a vulnerability in code, a specification or a release of the project, reported or found by the project;
* a vulnerability in a dependency that affects a release;
* a published package or file that was not built from a reviewed and tagged commit;
* loss of control over an account, a key or a domain of the project, or a suspicion of it;
* a channel, package or website that impersonates the project.

## Roles

| Role | Task |
| --- | --- |
| Maintainer | Leads the response, decides the level, writes the fix and the advisory |
| Second person | Restores access to the accounts and release credentials if the maintainer cannot act, as required by GEN-110 |
| Reporter | Gets updates and agrees on the date of disclosure |

## Levels

The level is set by the worst effect on users that the incident makes possible. An advisory also states a score of CVSS 4.0.

| Level | Effect | Start of the response | Fix or mitigation |
| --- | --- | --- | --- |
| Critical | Secrets or private keys can be learned, or a signature can be made or accepted that the owner did not approve, without unusual conditions. A release or an account of the project is under the control of someone else. | Within 24 hours | Within 7 days |
| High | The same effects under conditions that limit them, for example a local attacker or one environment. Accounts or funds can be made unusable. | Within 3 days | Within 30 days |
| Medium | Partial information about secrets under unusual conditions, a crash on crafted input, or a missing protection against a threat of the threat model | Within 10 working days | Within 90 days |
| Low | No direct effect on users, for example a weakness that needs another flaw | Within 10 working days | In the next release |

The start of the response is counted from the moment the maintainer reads the report. The acknowledgement follows the security policy. When the level changes during the response, the times of the new level apply from that moment.

## Steps

```mermaid
flowchart LR
  r[Report or finding] --> rec[Record]
  rec --> a[Assessment and level]
  a --> c[Containment]
  c --> f[Fix]
  f --> rel[Release]
  rel --> d[Disclosure]
  d --> rev[Review]
```

1. **Record.** Every incident gets a private record with its times in UTC: a draft security advisory in the affected repository for a vulnerability, otherwise an issue in a private repository of the project. The record holds the facts, the decisions and the messages to the reporter. It contains no secrets. A report that arrives through another channel, for example by e-mail, is moved into a draft advisory, and the reporter is pointed to it.
2. **Assessment.** The maintainer reproduces the issue, finds the affected versions and sets the level. A report that is not a vulnerability is answered and closed with a reason.
3. **Containment.** Steps that limit the harm before a fix exists, for example revoking a credential or deprecating a version. A containment step that would disclose the vulnerability is taken only for an incident that is already public or exploited.
4. **Fix.** The fix is written in the temporary private fork of the advisory, with a test that fails without it. Continuous integration and the rules of the branch do not apply in that fork. The same commits are therefore pushed to a private copy of the repository, created for the incident, where the workflows of continuous integration run unchanged, and the fork is merged only when they pass. The checks must pass again on `main` before a release, and the private copy is deleted after the disclosure.
5. **Release.** The fixed version is released through the normal procedure of the product. A release is never published by a path that skips the approval or the reproducible build.
6. **Disclosure.** The advisory is published when the fix is available, or on the date agreed with the reporter, and at the latest 90 days after the report. It names the affected and the fixed versions, the effect, the level, the score and the steps for users, and credits the reporter unless the reporter prefers otherwise. A CVE identifier is requested through GitHub. The official channels announce the advisory and link to it.
7. **Review.** Within 14 days after the disclosure, the maintainer writes down the cause, the timeline and what to change. The threat model is reviewed, as stated in the [security documents](README.md). A change of the design gets a decision record.

A vulnerability that becomes public before a fix exists is treated one level higher, and its disclosure follows at once with the known mitigations.

## Communication

* Only the [official channels](../official-channels.md) speak for the project during an incident.
* A message states what is affected, what users should do and when the next update follows. It names no reporter without consent and contains no detail that helps an attack before users can protect themselves.
* The project never asks users for a phrase, a private key or the password of a vault, also not to check whether they are affected.

## Core

This part covers the crates `quansium-verify` and `quansium-core` on crates.io and the package `@quansium/core` on npm.

| Situation | Response |
| --- | --- |
| A vulnerability in Core or in its specifications | The steps above. The advisory lists both crates and the npm package, and a RustSec advisory is added for the crates. After the fixed version, the affected versions are yanked with `cargo yank` and deprecated with `npm deprecate`, with a message that names the advisory. |
| A vulnerability in a dependency | The checks of dependencies run every day and on every change. If the vulnerable code is reachable from Core, the dependency is updated in a new version, and the advisory explains the effect on Core. Otherwise the reason is recorded in the configuration of `cargo-deny`. |
| A published version differs from the attested files, or was not published by the release workflow | Critical. The version is yanked and deprecated at once, the registry is asked to remove it, and the accounts are handled as taken over. Users are told to compare the hashes with those of the release on GitHub. |
| An account or credential for releases is taken over, or may be | Critical. All sessions and tokens of the account are revoked, the security keys are checked, the release workflow is disabled, and every version in both registries is compared with the attested files. Access is restored with the recovery codes, or by the second person. |
| A package or crate imitates Core | It is reported to the registry, and the official channels name the real packages. |

Users of a vulnerable version of Core update the dependency. Accounts whose keys may be exposed are protected by the owner: by rotating the affected keys, or by moving the funds to a new account, as described in the advisory. The steps that the wallet takes for its users are part of its own procedure.

## Exercises

The procedure is exercised before the first release of each product and before every release on mainnet, as set in the release gates of the [requirements](../requirements/README.md#release-gates). The findings of an exercise change this procedure or become tasks.
