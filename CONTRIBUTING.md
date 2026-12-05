# Contributing

## Workflow

1. Create a branch from `main`.
2. Make a focused change with a single purpose.
3. Open a pull request and complete the template.
4. Wait for automated checks and review.
5. Merge with squash and delete the branch.

Apart from the initial commit, changes are not committed directly to `main`.

## Branches

Branch names follow `type/short-description`, for example `docs/threat-model`.

## Commits

Messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
type(scope): summary in the imperative mood
```

| Type | Use |
| --- | --- |
| `feat` | New functionality or specification |
| `fix` | Correction of an error |
| `docs` | Documentation |
| `test` | Tests and measurements |
| `refactor` | Restructuring without a change in behavior |
| `ci` | Automation |
| `chore` | Maintenance |

Every commit is signed. Unsigned commits are not merged.

## Decisions

A decision that affects security, public interfaces, dependencies, licensing or user data requires a [decision record](decisions/README.md) before it is implemented.

## Documentation

* Write in plain English.
* Separate facts, assumptions and open questions.
* Link factual claims to primary sources. For measurements, state the method, environment and date.
* Describe security properties precisely. Avoid absolute claims.

## Licensing

Contributions are accepted under the licenses of this repository, as set in [decision 0060](decisions/0060-documentation-license.md).

## Secrets

Private keys, seed phrases, access tokens and personal data never enter a repository, including test fixtures that resemble production values. A leaked secret is revoked first and removed second.
