# 0077. Release despite repeated timing values that have no cause in the code

* Status: Accepted
* Date: 2026-12-09
* Amends: [0076](0076-timing-on-desktop.md)

## Context

Decision [0076](0076-timing-on-desktop.md) attributes a value above the threshold of 4.5 that repeats on the timing computer to the code, and such a value blocks the release. The first three runs on the timing computer, with one isolated core at a fixed frequency, gave these results for Core. The raw results and their analysis are in `timing/results` of the `core` repository.

* The phrase checksum gave 73 and 92. A diagnostic test showed that the random class did more work before each measurement than the fixed class. With the same work in both classes the test stayed below 4.5.
* The reduction of the P-256 private key gave 53 and 84 in the first run and 8.6 to 10.2 in the second, for a fixed or a random input. The medians of both classes were equal, and the difference of the means was 0.07 to 0.09 ns, about a third of a clock cycle.
* The account key derivation, which contains HKDF-SHA-512 and the reduction, gave values from 16.8 to 21.0 in four of five repetitions. In the second run its difference of the means was 0.2 ns, with the opposite sign to the reduction.
* The machine code of the reduction and of SHA-512 has no branches and no memory accesses that depend on the input.
* Each step of the reduction, measured alone, stayed below 4.5 with a zero input against a random input. The whole reduction gave values from 21 to 117 with these inputs, and their sign changed between runs and within one run.
* A chain of multiplications without branches and without memory accesses ran faster with zero operands in every repetition, by about 0.1 ns. The processor itself shows small differences that depend on the values of operands.
* In WebAssembly in Node.js, the P-256 public key gave 5.1 and 8.3 in the first run. This value is not covered by the analysis above. Later runs showed a dependence of the time on the private key, and decision [0078](0078-mask-p256-multiplications.md) removes it with a change of the code.

The statistical test cannot separate such effects of the processor from a dependence of the code on secrets. A rule that blocks on every repeated value would block on effects that no change of the code removes.

## Decision

* A value above the threshold that repeats blocks the release, unless all of these conditions hold:
  1. The machine code of the operation, as built for the release, has no branches and no memory accesses that depend on secret values. The check is made on the disassembly and recorded with the results.
  2. Diagnostic tests take the operation apart, and each step measured alone stays below the threshold with the inputs that give the largest value for the whole operation, or meets these conditions itself.
  3. For inputs that the operation receives in use, the difference of the means is below one clock cycle of the timing computer.
  4. A reference without branches and without memory accesses that depend on data, measured in the same run, shows a difference of the same kind.
* Each value that does not block is listed with the results, together with the check of each condition.
* A value that fails a condition blocks the release until the code is changed or a new diagnostic test explains it.
* A value caused by the test itself, such as unequal work before the measurement, is fixed in the test and measured again.

## Consequences

* With the results of December 2026, the reduction of the P-256 private key and the account key derivation do not block the first release of Core.
* CORE-103 is checked through the machine code and the steps of an operation. The statistical test remains the way to find candidates for the check.
* Differences below one clock cycle that come from the processor can remain in released code. They stay a residual risk of THR-209.
* Every new value above the threshold needs diagnostic tests and a check of the machine code before a release. The check of the machine code is repeated when the toolchain or a dependency changes.
* The results hold for one processor. Other processors can show other effects of the values of operands.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Replace the reduction with another algorithm | Each step of the current reduction alone stays below the threshold, so there is no evidence that another algorithm removes the value |
| Keep blocking on every repeated value | Blocks on effects of the processor that no change of the code removes |
| Raise the threshold | Hides dependencies of the code of the same size without looking at their cause |
| Repeat the tests on another processor | Only one timing computer is available, and another processor would show its own effects |

## References

* [Decision 0076](0076-timing-on-desktop.md)
* [Decision 0046](0046-timing-computer.md)
* [Library evaluation](../research/library-evaluation.md)
* [dudect](https://eprint.iacr.org/2016/1123)
