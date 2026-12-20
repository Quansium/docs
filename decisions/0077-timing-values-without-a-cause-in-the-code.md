# 0077. Release despite repeated timing values without a cause found in the code

* Status: Accepted, amended by [0082](0082-native-timing-value-follows-code-placement.md)
* Date: 2026-12-14
* Amends: [0076](0076-timing-on-desktop.md)

## Context

Decision [0076](0076-timing-on-desktop.md) attributes a value above the threshold of 4.5 that repeats on the timing computer to the code, and such a value blocks the release. The raw results and their analysis are in `timing/results` of the `core` repository.

* The first runs gave repeated values for several operations, up to 92. Most of them came from the tests. Until commit `b0b4554` of `core`, most tests chose the input with a branch on the class directly before the measurement, so each class ran different code there. The controls did not show it, because both of their classes took the same branch. A first draft of this decision explained these values with the processor. That explanation was wrong.
* With the corrected tests, every operation of Core stayed below the threshold in WebAssembly in Node.js, with the masks of decision [0078](0078-mask-p256-multiplications.md). Natively one operation was above it: the account key derivation gave 8.9, 5.1 and 3.3 in three repetitions.
* The differences of the means of the account key derivation were 0.09, 0.07 and 0.03 ns of 2,264 ns, at most a third of a clock cycle. The inputs and their order were the same in each repetition, but the sign changed.
* Its two parts, HKDF-SHA-512 and the reduction of the P-256 private key, stayed below the threshold alone in the same run. Their machine code has no branches and no memory accesses that depend on secrets.
* The cause of the difference is not known. A chain of multiplications without branches stayed below the threshold in this run, so there is no proof that the processor alone makes such a difference.

With one million samples the test finds differences far below one clock cycle. The machine code shows nothing that could be changed to remove this one. This decision was made when the results were known.

## Decision

* A value above the threshold that repeats in the test of an operation of Core blocks the release, unless all of these conditions hold:
  1. The machine code of the operation, as built for the release, has no branches and no memory accesses that depend on secret values. The check is made on the disassembly and recorded with the results.
  2. Each part of the operation, measured alone in the same run, stays below the threshold.
  3. The difference of the means is below one clock cycle of the timing computer in every repetition.
* Diagnostic tests look for the cause of a value. Their own values above the threshold are listed and explained with the results as far as possible, and do not block on their own.
* Each value that does not block is listed with the results, together with the check of each condition.
* A value that fails a condition blocks the release until the code is changed or a new diagnostic test explains it.
* A value caused by the test itself is fixed in the test and measured again. Tests prepare the inputs of both classes before each measurement and select one of them without a branch.

## Consequences

* With the results of December 2026, the account key derivation does not block the first release of Core.
* A dependence of the time on the master secret below one clock cycle cannot be excluded. It stays a residual risk of THR-209.
* CORE-103 is checked through the machine code and the parts of an operation. The statistical test remains the way to find candidates for the check.
* For WebAssembly the engine of the user makes the machine code, so condition 1 cannot be checked for a release. A repeated value of an operation in WebAssembly blocks the release.
* In WebAssembly a diagnostic test of the reduction with two fixed inputs repeated values up to 6.2, with a difference of about one clock cycle, while the test of the operation stayed below the threshold. It is listed with the results.
* Every new value above the threshold needs diagnostic tests and a check of the machine code before a release. The check of the machine code is repeated when the toolchain or a dependency changes.
* The results hold for one processor. Other processors can show other differences.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Keep blocking on every repeated value | Blocks on a difference below one clock cycle for which the machine code shows no cause |
| Require a reference without branches that shows a difference of the same kind | Natively the reference stayed below the threshold, so it neither explains the value nor shows a cause in the code |
| Repeat the run until the value stays below the threshold | Selects the result instead of explaining it |
| Raise the threshold | Hides dependencies of the code of the same size without looking at their cause |
| Repeat the tests on another processor | Only one timing computer is available, and another processor would show its own differences |

## References

* [Decision 0076](0076-timing-on-desktop.md)
* [Decision 0046](0046-timing-computer.md)
* [Library evaluation](../research/library-evaluation.md)
* [dudect](https://eprint.iacr.org/2016/1123)
