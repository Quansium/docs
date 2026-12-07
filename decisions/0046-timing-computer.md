# 0046. Run timing tests on a dedicated computer

* Status: Superseded by [0076](0076-timing-on-desktop.md)
* Date: 2026-12-03

## Context

CORE-306 requires statistical timing tests of secret operations on native targets and in WebAssembly. THR-209 names timing leaks of secrets.

* The [library evaluation](../research/library-evaluation.md) ran the tests of dudect in a WSL2 virtual machine that also ran other work. Some values above the threshold of 4.5 could not be reproduced between runs of the same test, so they could not be attributed to the code. The evaluation requires a repetition on a dedicated machine with a pinned core and a fixed frequency before Core is released.
* Runners hosted by GitHub are virtual machines on shared hardware, with the same source of noise.
* GitHub states in its [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) that self-hosted runners should almost never be used for public repositories, because any user can open pull requests against the repository and compromise the environment. The `core` repository is planned to become public.
* Browsers reduce the resolution of their timers, as described in [High Resolution Time](https://w3c.github.io/hr-time/). The evaluation therefore ran the WebAssembly timing tests in Node.js.

## Decision

* Timing tests run on a dedicated x86 computer that performs no other work.
* Linux runs directly on the hardware, with frequency scaling and turbo modes disabled, and the tests run on an isolated core.
* The computer is not connected to GitHub as a runner. Tests are started by hand.
* The tests run before every release and after every change of a dependency of Core.
* They cover the secret operations of Core natively and in WebAssembly in Node.js, with the method of the evaluation: two classes of inputs in random order, Welch's t-test on the full sample and on cropped samples, a threshold of 4.5 and control tests without a secret difference.
* Results are added to the `core` repository through a pull request, together with the commit, the hardware, the operating system and the versions of the toolchain and of Node.js.
* The same computer is the reference device of the success criteria in the [Core requirements](../requirements/core.md).

## Consequences

* Noise from other work no longer hides or imitates a difference, so a value above the threshold that repeats is attributed to the code and blocks the release.
* Timing tests do not run automatically on pull requests. A release needs results for the code it contains.
* The results hold for one processor and for the engine of Node.js. Other processors and browser engines can behave differently, which remains a limit of THR-209.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| The same computer as a self-hosted runner of GitHub Actions | Pull requests from forks of a public repository could run code on it |
| Runners hosted by GitHub | Shared virtual machines produce the noise seen in the evaluation |

## References

* [Library evaluation](../research/library-evaluation.md)
* [dudect](https://eprint.iacr.org/2016/1123)
* [Secure use reference of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
* [High Resolution Time](https://w3c.github.io/hr-time/)
