# Glossary

| Term | Meaning |
| --- | --- |
| Account factory | Contract that deploys accounts at addresses determined by their initial keys and settings. |
| Account implementation | Contract that holds the code of accounts. Each account is a proxy that delegates to it. |
| ADR | Architecture decision record. A short document describing one decision, its context and consequences. |
| Anonymity set | Group of users or notes among which a private transfer cannot be told apart. |
| AnyTrust | Arbitrum data availability model in which transaction data is kept off chain and a certificate is posted to the parent chain. |
| Backup phrase | Sequence of 25 words that encodes the master secret, see decision 0025. |
| Bundler | Service that submits ERC-4337 user operations to the EntryPoint contract. |
| CASP | Crypto-asset service provider as defined in Regulation (EU) 2023/1114. |
| Commitment | Value that fixes hidden data so that it can be proven later. |
| Composite signature | Hybrid signature format of RFC 10073 that combines ML-DSA with a classical algorithm. |
| Content script | Script of an extension that runs in the pages of websites, isolated from their own scripts. |
| Elysium | Arbitrum Orbit chain by Kinetiq that settles to HyperEVM. Chain ID 99901 on mainnet and 99801 on testnet. |
| EntryPoint | ERC-4337 contract that validates and executes user operations. |
| EOA | Externally owned account controlled by a single secp256k1 key. |
| Forced inclusion | Mechanism that lets a user submit a transaction through the parent chain if the sequencer does not include it. |
| Hedged signing | Signing mode of ML-DSA and SLH-DSA that mixes fresh randomness into the signature. |
| Hybrid signature | Combination of a classical and a post-quantum signature that is valid only if both are valid. |
| HyperEVM | Parent chain to which Elysium settles. Chain ID 999 on mainnet and 998 on testnet. |
| Key commitment | SHA-256 value through which an account stores its account key, see the [account keys](specs/account-keys.md) specification. |
| Master secret | Root secret from which account keys are derived, see the [key derivation](specs/key-derivation.md) specification. |
| ML-DSA | Module-lattice digital signature algorithm defined in FIPS 204. |
| ML-KEM | Module-lattice key encapsulation mechanism defined in FIPS 203. |
| NIST category | Security level defined by comparison with attacks on AES and SHA-2 or SHA-3. Category 3 corresponds to key search on AES-192. |
| Note | Record of value inside a shielded pool. |
| Nullifier | Public value that marks a note as spent without revealing which note it is. |
| Offscreen document | Hidden extension page of Chromium browsers. The wallet runs Core in a worker of this page, see decision 0048. |
| Paymaster | ERC-4337 contract that pays for gas on behalf of an account. |
| Provenance | Signed statement that names the repository, the commit and the workflow that built a package, see decision 0047. |
| Prover | Program in the wallet that creates the proofs of private transactions, see decision 0056. |
| Quantum adversary | Adversary with a quantum computer able to break classical public key cryptography. |
| Recovery key | Optional SLH-DSA key that can replace account keys after a delay. |
| Recovery phrase | Sequence of 25 words that encodes the recovery secret, from which the recovery key is derived, see decision 0040. |
| Recovery request | Message signed with the recovery key that names the new account key and starts the delay. |
| Reference implementation | Implementation of the formats of the specifications in Python that checks the test vectors produced by Core, see decision 0045. |
| Residual risk | Risk that remains after the listed requirements are met. |
| Selective disclosure | Ability of a user to prove chosen facts about a private transaction to a chosen party. |
| Sequencer | Operator that orders transactions on Elysium. |
| Service worker | Background script of an extension, which the browser stops when it is idle. |
| Session | Unlocked state of the vault inside Core, reached through an opaque handle, see decision 0044. |
| Shielded pool | Contract that holds assets represented by private notes. |
| SLH-DSA | Stateless hash-based digital signature algorithm defined in FIPS 205. |
| Smart account | Account implemented as a contract with programmable validation. |
| Stylus | Arbitrum environment that executes WebAssembly contracts next to the EVM. |
| Test vector | Fixed input together with its expected output, used to check that an implementation follows a specification or a standard. |
| Trusted publishing | Publication to a package registry from a workflow that proves its identity with a short-lived token instead of a stored credential, see decision 0047. |
| User operation | ERC-4337 request describing an action of a smart account. |
| Vault | Encrypted storage of the master secret inside the wallet extension, see the [vault](specs/vault.md) specification. |
| Verifier | Contract that checks the post-quantum component of a signature for an account. |
