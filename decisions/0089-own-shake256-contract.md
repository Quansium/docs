# 0089. Use an own SHAKE256 contract in the ML-DSA-65 verifier

* Status: Accepted
* Date: 2026-12-29
* Amends: [0028](0028-solidity-verifiers.md)

## Context

Decision 0028 forks the ML-DSA-65 verifier of ETHDILITHIUM and requires that its Keccak-f[1600] helper is rebuilt from source. This is not possible. The helper is built from a permutation in bytecode, and [its authors state](https://github.com/fireblocks-labs/evm-ml-dsa-verifier/blob/cca262b537a5ac2ee55efb427e5c61de0308e566/helpers/README.md) that the generator of that permutation was not preserved.

## Decision

* The project writes its own contract for SHAKE256 in Solidity. A script in the `contracts` repository generates it from the definitions of FIPS 202, and CI checks that both match.
* The verifier creates this contract in its constructor. No address or code hash of a helper has to be configured.
* The other parts of the verifier are forked as set in decision 0028.

## Consequences

* All code of the verifier can be read and rebuilt from source.
* The contract has 5,092 bytes instead of 21,622. The gas is about the same: 290,014 instead of 293,676 for the longest input of a verification with a short message.
* The project is responsible for the correctness of the contract. It is compared with an independent implementation in tests, and the external audit from decision 0028 covers it.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Use the helper with a pinned hash | The hash shows that the code did not change, not that it is correct |
| Put SHAKE256 into the verifier contract | The memory of the verifier is managed by Solidity, which makes every access to the state more expensive |

## References

* [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final)
* [Accounts and contracts](../architecture/accounts.md)
