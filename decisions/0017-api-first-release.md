# 0017. Define the first release of the Developer API

* Status: Accepted
* Date: 2026-12-01

## Context

Four functions were considered for the first release: signature verification, a registry of public keys, preparation of operations and a bundler.

Two facts shape the choice:

* A registry operated by a server would let the server replace keys. Account contracts already hold the authoritative key state.
* ERC-7562 limits verification in the canonical mempool to less than 500,000 gas. The published FIPS 204 verifiers in Solidity reviewed so far need more than 1,000,000. Standard bundlers may therefore reject Quansium accounts, and the wallet may need a bundler operated by the project.

## Decision

The first release contains:

| Function | Form |
| --- | --- |
| Signature verification | Included |
| Public keys | Read-only lookup of on-chain state, with a block reference. No registry on the server. |
| Operation preparation | Included for Quansium accounts. The SDK checks the result before signing. |
| Bundler | Not included. It is developed in phase 4 for the wallet and may be opened to other projects after that. |

## Consequences

* The API can be built and tested before account contracts are final, starting with verification.
* Lookup and preparation become complete when account contracts are available on testnet.
* If verification with Stylus fits within the limits of ERC-7562, bundlers of other providers become an option and the decision about an own bundler is reviewed.

## References

* [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)
* [ETHDILITHIUM, experimental verifier](https://github.com/ZKNoxHQ/ETHDILITHIUM)
