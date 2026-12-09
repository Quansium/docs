# 0076. Run timing tests on a desktop computer booted into Linux

* Status: Accepted, amended by [0077](0077-timing-values-without-a-cause-in-the-code.md)
* Date: 2026-12-07
* Supersedes: [0046](0046-timing-computer.md)

## Context

Decision [0046](0046-timing-computer.md) has timing tests run on a dedicated x86 computer that performs no other work.

* The [library evaluation](../research/library-evaluation.md) ran the tests of dudect in a WSL2 virtual machine. Windows and its programs ran on the same cores at the same time. The values above the threshold that could not be reproduced come from this setup, not from the hardware.
* An existing desktop computer of the project has a mid-range x86 processor with six cores of one type. It is comparable to the devices of users and allows one core to be isolated.
* Linux installed on its own disk and started from the boot menu runs directly on the hardware. While it runs, Windows and its programs do not run.
* A second computer adds a purchase and a device to maintain, and gives no condition for the tests that the desktop computer cannot give.

## Decision

* Timing tests run on this desktop computer, started from a separate disk into Linux that runs directly on the hardware. The disk of Windows is not changed.
* The Linux installation uses a distribution with a signed boot loader, so Secure Boot stays enabled. It holds only what the tests need: the toolchain of `core`, Node.js and a copy of the repository.
* Frequency scaling and Core Performance Boost are disabled. The tests run on an isolated core, and the second hardware thread of that core runs nothing.
* No other work runs on the computer while the tests run.
* The computer is not connected to GitHub as a runner. Tests are started by hand.
* The rest of decision 0046 stays in force:
  * the tests run before every release and after every change of a dependency of Core;
  * they cover the secret operations of Core natively and in WebAssembly in Node.js, with the method of the evaluation;
  * results are added to the `core` repository through a pull request, together with the commit, the hardware, the operating system and the versions of the toolchain and of Node.js;
  * the same computer is the reference device of the success criteria in the [Core requirements](../requirements/core.md).

## Consequences

* No computer is bought. A separate disk is needed if no spare disk is available.
* The computer cannot be used for other work while the tests run, which can take several hours.
* Noise from other work no longer hides or imitates a difference, so a value above the threshold that repeats is attributed to the code and blocks the release, unless decision [0077](0077-timing-values-without-a-cause-in-the-code.md) applies.
* The results hold for one processor and for the engine of Node.js. Other processors and browser engines can behave differently, which remains a limit of THR-209.
* A fault of Windows does not affect the Linux disk, but a fault of the hardware stops both.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A dedicated computer, as in decision 0046 | The desktop computer reaches the same conditions without a purchase |
| WSL2 on the desktop computer | Windows and its programs run beside the tests, as in the evaluation |
| A rented server without virtualization | Server processors differ from the devices of users, so the success criteria would need another device |
| The computer as a self-hosted runner of GitHub Actions | Pull requests from forks of a public repository could run code on it |

## References

* [Decision 0046](0046-timing-computer.md)
* [Library evaluation](../research/library-evaluation.md)
* [dudect](https://eprint.iacr.org/2016/1123)
* [Secure use reference of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
