# 0004. Build Core on proven implementations

* Status: Accepted
* Date: 2026-12-01

## Context

Errors in signature and key encapsulation code can lead directly to the loss of keys or forged authorization. Post-quantum implementations are young. Three advisories were published for the Rust crate `ml-dsa` at the beginning of 2026:

| Advisory | Issue | Fixed in |
| --- | --- | --- |
| [GHSA-hcp2-x6j4-29j7](https://github.com/advisories/GHSA-hcp2-x6j4-29j7) | Timing side channel in decomposition | 0.1.0-rc.3 |
| [GHSA-5x2r-hc65-25f9](https://github.com/advisories/GHSA-5x2r-hc65-25f9) | Verification accepts repeated hint indices | 0.1.0-rc.4 |
| [GHSA-h37v-hp6w-2pp8](https://github.com/advisories/GHSA-h37v-hp6w-2pp8) | Error in the UseHint function | 0.1.0-rc.5 |

## Decision

Quansium Core does not implement ML-DSA, SLH-DSA or ML-KEM primitives that handle secret data. It uses selected existing implementations behind its own interface.

Core owns:

* key types, derivation and lifecycle
* encodings and versioned formats
* hybrid constructions and domain separation
* validation policies
* on-chain verification
* SDK interfaces

On-chain verification handles public data only and may contain code written by the project.

## Consequences

* Backends must be replaceable without changing public formats.
* Each backend is evaluated for correctness, side-channel resistance, verification evidence, maintenance, license and WebAssembly support.
* Core is tested against official vectors and by comparing independent implementations.

## Open questions

* Which implementation is selected for each algorithm. This is decided after evaluation in phase 1.
