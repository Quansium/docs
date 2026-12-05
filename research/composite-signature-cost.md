# Composite signature cost

* Date: 2026-12-02
* Source code and raw results: `Quansium/contracts`, directory `benchmarks`

## Summary

* Verification of `id-MLDSA65-ECDSA-P256-SHA512` from RFC 10073 works on Elysium with the P-256 precompile, SHA-512 in Solidity and the ML-DSA-65 verifier of ETHDILITHIUM.
* For the 44 byte test message of the RFC, verification needs 1,324,310 gas. This is 83,462 gas more than the ML-DSA-65 component alone.
* SHA-512 in Solidity needs about 52,400 gas for each block of 128 bytes. An operation encoding of 500 bytes would add about 270,000 gas.
* A transaction that verifies one composite signature over a short message needs about 1.89 million gas, or 0.00094 HYPE at the minimum base fee of Elysium mainnet.

## Method

The composite verifier, a SHA-512 meter and the ML-DSA-65 verifier are called through a meter contract that is injected with a state override, as in the [report on verification costs](verification-costs.md). No transaction was sent.

* The composite verifier computes `M'` with SHA-512 in Solidity, decodes the DER encoding of the ECDSA signature strictly, verifies the ECDSA component with the precompile at `0x100` and then calls the ML-DSA-65 verifier with the label as context.
* Inputs are the test vectors of RFC 10073 for `id-MLDSA65-ECDSA-P256-SHA512`, taken from the repository of the authors at commit `f0627ab34acfe1aee0abce4bee91ed2b577eab76`. The public key of these vectors is identical to the one printed in the RFC.
* The expanded ML-DSA-65 key is computed by project code. It matches the expanded keys of ETHDILITHIUM for all 26 keys of its test vectors.
* Seven altered inputs were rejected: altered message, wrong context, altered ML-DSA signature, altered ECDSA signature, altered P-256 key, missing ECDSA part and a trailing byte.
* SHA-512 results were compared with Python for every input length from 0 to 1024 bytes on a local node, and for 48 lengths on Elysium.
* Results are identical on Elysium mainnet, Elysium testnet and a local `anvil` node.

Total gas is the sum of 21,000, calldata at 4 and 16 gas per byte, and the execution gas. Costs of account logic and the EntryPoint are not included.

## Results

| Case | Execution gas | Calldata bytes | Total gas | Fee in HYPE |
| --- | --- | --- | --- | --- |
| Composite, empty context | 1,324,310 | 41,956 | 1,886,358 | 0.000943 |
| ML-DSA-65 component alone, empty context | 1,240,848 | 41,924 | 1,802,564 | 0.000901 |
| Composite, 72 byte context | 1,361,901 | 42,052 | 1,924,993 | 0.000962 |
| ML-DSA-65 component alone, 72 byte context | 1,278,155 | 41,988 | 1,840,787 | 0.000920 |

The ML-DSA-65 component costs more than the 1,196,455 gas of the [earlier measurement](verification-costs.md), because `M'` is longer than the messages used there.

### SHA-512

| Input bytes | Blocks | Execution gas |
| --- | --- | --- |
| 0 to 111 | 1 | 58,862 |
| 128 | 2 | 111,214 |
| 256 | 3 | 163,567 |
| 512 | 5 | 268,274 |
| 1,024 | 9 | 477,689 |
| 2,048 | 17 | 896,534 |
| 4,096 | 33 | 1,734,270 |

Each block adds 52,357 gas. The remaining 6,505 gas cover the call and the padding.

## Consequences

* The cost of an operation grows with the length of its encoding. The encoding of operations in the architecture should be compact and should not repeat data that is already bound in another way.
* SHA-512 is the largest part of the overhead of the composite scheme. The ECDSA component, the decoding and the call of the verifier add an estimated 25,000 to 30,000 gas, derived from the rows above.

## Limits of these results

* The SHA-512 implementation is written for measurement. It processes one round per loop iteration. Variants with unrolled rounds exceeded the code size limit or needed more than 12 GB of memory to compile, because the IR optimizer duplicated expressions across rounds. An optimized implementation may be cheaper.
* The measured message is 44 bytes long. Costs for real operations depend on the encoding defined in the architecture.
* The code has not been audited.
