# 0013. Limit the scope of the first wallet release

* Status: Accepted
* Date: 2026-12-01

## Context

A smaller scope reduces the surface that has to be audited and lets the project concentrate on account security.

## Decision

The first release includes:

* HYPE and ERC-20 tokens: balance, sending, receiving and history
* connections to decentralized applications
* migration from existing accounts without access to their private keys
* gas paid by the user in HYPE
* an interface in English

It does not include NFT support, swaps, import of private keys or sponsored gas.

## Consequences

* Users of existing wallets move assets with transactions signed in those wallets.
* Account validation must remain compatible with a paymaster added later.
* Applications that accept only ECDSA signatures from externally owned accounts are not compatible. This limit is documented for users and developers.
