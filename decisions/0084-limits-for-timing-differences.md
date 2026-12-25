# 0084. Limits for timing differences without a cause in the code

* Status: Accepted
* Date: 2026-12-25
* Amends: [0077](0077-timing-values-without-a-cause-in-the-code.md)
* Supersedes: [0082](0082-native-timing-value-follows-code-placement.md)

## Context

Decision [0082](0082-native-timing-value-follows-code-placement.md) let the native account key derivation pass, because its timing value seemed to follow the placement of the code. Later runs did not confirm this. The raw results and their analysis are in `timing/results` of the `core` repository.

* At commit `6f64aa0` of `core` the native derivation repeated values above the threshold with every alignment of the functions.
* New tests measure 64 derivations of the same master secret at once. The rule for reading them was written before their first run: a dependence on the master secret adds up, an error of the clock counts once. The differences grew with the number of derivations, so the time depends on the master secret.
* For one derivation the difference was at most 1.28 ns of about 2,250 ns natively, 4.6 clock cycles or 0.06 percent, and at most 1.73 ns of about 4,150 ns in WebAssembly in Node.js, 6.2 clock cycles or 0.04 percent.
* Natively the processor executes the same number of instructions and branches for a fixed master secret, for random ones, for zero bytes and for bytes of ones. The machine code has no branches and no memory accesses that depend on the master secret. The native dependence lies in HKDF-SHA-512. Its cause in the processor is not known.
* With the same two fixed master secrets, the sign of the native difference changes from one start of the program to the next.
* A diagnostic test of HKDF-SHA-512 with a master secret of zero bytes gave larger native differences, up to 4.6 ns once. Core creates master secrets from random bytes.
* In WebAssembly the engine makes the machine code, so it cannot be checked for a release. The share of the reduction of the P-256 private key in the difference there is not known.

Under decision 0077 and the rule set for the tests of 64 derivations, both builds are blocked. No change of the code is known that removes the native dependence. This decision relaxes the rules, and it was made when the results were known.

## Decision

* A value above the threshold that repeats in a test of an operation of Core, or in a test that repeats the operation in one measurement, blocks the release unless all of these conditions hold:
  1. The code of the operation has no branches and no memory accesses that depend on secret values. This is checked on the native machine code. Natively the number of executed instructions and branches is also the same for different kinds of secrets.
  2. The difference of the means for one execution of the operation is at most 10 clock cycles of the timing computer and at most 0.1 percent of the time of the operation, in every repetition with a value above the threshold.
  3. The changelog of the release names the difference as a known limitation and links the results.
* The conditions are the same natively and in WebAssembly. They replace the three conditions of decision 0077 and its stricter rule for WebAssembly. The other rules of decision 0077 stay.
* The account key derivation is also measured 64 times in one measurement, natively and in WebAssembly, before every release.
* CORE-103 now requires that executed instructions and memory accesses do not depend on secret values, and that measured differences stay within these limits. Before, it required that the execution time does not depend on them, which the results do not support.
* With the results of December 2026, the account key derivation does not block the first release of Core.

## Consequences

* The residual risk of THR-209 grows. The time of a derivation depends on the master secret by a few clock cycles in both builds, and signing derives the key each time.
* Using the difference needs many precise measurements on the machine of the user while Core uses the same master secret. On the isolated core of the timing computer, a million measurements of single derivations in WebAssembly showed no value above the threshold in two of three repetitions. The difference alone does not give the master secret, but this is an assessment and not a proof.
* The limits are chosen, not derived from an attack. They lie above the measured differences and far below the difference of the P-256 multiplication that led to the masks of decision [0078](0078-mask-p256-multiplications.md), which was hundreds of clock cycles. Applied to the earlier results, they still block every run in which the P-256 public key repeated a value and its difference was recorded.
* The other operations are measured once in each measurement, so a dependence of a few clock cycles in them may not be visible.
* A mask for the reduction of the P-256 private key may make the difference in WebAssembly smaller. It is considered for a later version.
* The results hold for one processor. Other processors can show other differences.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Keep blocking | No change of the code is known that removes the native dependence, so there would be no release |
| Mask the reduction of the P-256 private key first | It cannot remove the part of HKDF-SHA-512, so limits would still be needed |
| Release only `quansium-verify` and the module for WebAssembly | The module shows a difference of the same size |
| Leave out the tests of 64 derivations | Hides a dependence that is known |
| Set no upper limit and only describe the difference | A larger dependence in a later version would pass |

## References

* [Decision 0077](0077-timing-values-without-a-cause-in-the-code.md)
* [Decision 0078](0078-mask-p256-multiplications.md)
* [Results of the timing tests](https://github.com/Quansium/core/blob/main/timing/results/README.md#runs-of-64-derivations)
* [Threat model](../security/threat-model.md)
* [dudect](https://eprint.iacr.org/2016/1123)
