# 0082. Release with a native timing value that follows the placement of the code

* Status: Superseded by [0084](0084-limits-for-timing-differences.md)
* Date: 2026-12-20
* Amends: [0077](0077-timing-values-without-a-cause-in-the-code.md)

## Context

Decision [0077](0077-timing-values-without-a-cause-in-the-code.md) lets a repeated timing value of an operation of Core pass only if three conditions hold. Condition 2 requires each part of the operation, measured alone in the same run, to stay below the threshold. The raw results and their analysis are in `timing/results` of the `core` repository.

* After the security review, at commit `1bac8d9` of `core`, the native account key derivation repeated values of -15.6, -8.7 and -4.2. Its part HKDF-SHA-512 alone gave +17.4, +24.5 and +28.0. Condition 2 did not hold. At `b0b4554` the same instructions of HKDF had given +1.0, -3.4 and +1.7. Only their addresses had changed.
* The runs at `bfe37a7` built the same code with the default alignment of functions and with every function aligned to 32 and to 64 bytes. With 32 bytes neither the derivation nor HKDF alone repeated a value. With 64 bytes both did. In the default build the derivation changed its sign between two repetitions of the same binary, from +17.0 to -16.9.
* In the build with 32 bytes, HKDF, the reduction of the P-256 private key and the AVX2 compression of SHA-512 have the same instructions as in the default build, apart from relative addresses. Only the generic compression of `sha2` was compiled differently. This processor uses the AVX2 compression, and of the generic function it runs only the first instructions before that choice, where one register and one stack slot differ.
* HKDF-SHA-512 with two fixed master secrets differed by up to 0.86 ns, about three clock cycles, in the default build, by up to 0.55 ns with 32 bytes and once by 0.14 ns with 64 bytes. Its machine code has no branches and no memory accesses that depend on the master secret, and both classes run the same instructions at the same addresses. This points to the processor. Which part of it makes the difference is not known.
* The difference of the means of the derivation stayed below 0.18 ns, about two thirds of a clock cycle, in every repetition of every build. SHA-512 of one block alone stayed below the threshold in all nine repetitions. The other part of the derivation, the reduction of the P-256 private key, stayed below the threshold alone in every native run since `b0b4554`.
* In WebAssembly in Node.js every operation of Core stayed below the threshold or above it once, and every control stayed below 3.9. The wallet uses Core in WebAssembly.

Users build the native crates with their own compiler, so the placement of the code in their builds is not known. A change of the code cannot aim at a placement that shows no value, and every later change moves the code again.

## Decision

* Natively, condition 2 of decision 0077 also holds when the runs show that the value follows the placement of the code: in a build with all functions aligned to another size, with the same instructions apart from relative addresses, checked on the disassembly, neither the operation nor any of its parts that were above the threshold alone repeats a value above the threshold. Conditions 1 and 3 still have to hold in the build for the release.
* A value that passes in this way is a known limitation of the native crates. The changelog of the release names it, with the largest differences measured for the operation and for its parts with fixed inputs, and links the results.
* In WebAssembly a repeated value of an operation still blocks the release, as set in decision 0077.
* With the results of 20 December 2026, the native account key derivation does not block the first release of Core.

## Consequences

* The residual risk of THR-209 grows natively. On the timing computer the time of HKDF-SHA-512 differs between two master secrets by up to about three clock cycles, depending on where the code lies, and the time of the account key derivation between a fixed and a random master secret by less than one clock cycle. The cause in the processor is not known.
* Using such a difference needs many precise measurements of derivations with the same master secret on the machine of the user. In the wallet the derivation runs in WebAssembly, where it stayed below the threshold.
* Each new native value of this kind needs runs with aligned functions, and the check of the machine code for conditions 1 and 3, before a release.
* The results hold for one processor. Other processors can show other differences.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Keep blocking until the cause is found | The cause lies in the processor, and no change of the code is known that removes it for every placement |
| Release only the module for WebAssembly | Changes the publication of decision [0047](0047-release-publication.md) for a difference below one clock cycle in the operation, and the same code is in the module |
| Fix the alignment of functions for the release | Users build the native crates with their own compiler and settings, and other processors behave differently |
| Repeat the runs until the value stays below the threshold | Selects the result instead of explaining it |

## References

* [Decision 0077](0077-timing-values-without-a-cause-in-the-code.md)
* [Decision 0076](0076-timing-on-desktop.md)
* [Threat model](../security/threat-model.md)
* [dudect](https://eprint.iacr.org/2016/1123)
