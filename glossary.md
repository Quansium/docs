# Glossary

| Term | Meaning |
| --- | --- |
| ADR | Architecture decision record. A short document describing one decision, its context and consequences. |
| AnyTrust | Arbitrum data availability model in which transaction data is kept off chain and a certificate is posted to the parent chain. |
| Bundler | Service that submits ERC-4337 user operations to the EntryPoint contract. |
| CASP | Crypto-asset service provider as defined in Regulation (EU) 2023/1114. |
| Elysium | Arbitrum Orbit chain by Kinetiq that settles to HyperEVM. Chain ID 99901 on mainnet and 99801 on testnet. |
| EntryPoint | ERC-4337 contract that validates and executes user operations. |
| EOA | Externally owned account controlled by a single secp256k1 key. |
| Hedged signing | Signing mode of ML-DSA and SLH-DSA that mixes fresh randomness into the signature. |
| Hybrid signature | Combination of a classical and a post-quantum signature that is valid only if both are valid. |
| HyperEVM | Parent chain to which Elysium settles. Chain ID 999 on mainnet and 998 on testnet. |
| ML-DSA | Module-lattice digital signature algorithm defined in FIPS 204. |
| ML-KEM | Module-lattice key encapsulation mechanism defined in FIPS 203. |
| Selective disclosure | Ability of a user to prove chosen facts about a private transaction to a chosen party. |
| SLH-DSA | Stateless hash-based digital signature algorithm defined in FIPS 205. |
| Smart account | Account implemented as a contract with programmable validation. |
| Stylus | Arbitrum environment that executes WebAssembly contracts next to the EVM. |
| User operation | ERC-4337 request describing an action of a smart account. |
