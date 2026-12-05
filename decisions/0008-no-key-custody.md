# 0008. Keep private keys out of the Developer API

* Status: Accepted
* Date: 2026-12-01

## Context

A service that can access customer keys becomes a target and carries responsibility for customer assets.

Regulation (EU) 2023/1114, Article 3(1)(17), defines custody as the safekeeping or controlling, on behalf of clients, of crypto-assets or of the means of access to them, where applicable in the form of private cryptographic keys. Recital 83 states that hardware or software providers of non-custodial wallets should not fall within the scope of the Regulation.

## Decision

The Developer API never receives, generates, stores or reconstructs private keys, seed phrases or shares of them. Key generation and signing happen on the client through the SDK.

The API may verify signatures, process public keys, convert formats and provide public registries.

## Consequences

* Compromise of the API must not allow forged authorization or loss of assets.
* Clients must be able to verify security-relevant API responses locally.
* Logs and telemetry must not contain secret data.
* Requests that require server access to keys are rejected at the design stage.

## Open questions

* Legal confirmation of the regulatory classification before the API is offered commercially.

## References

* [Regulation (EU) 2023/1114](https://eur-lex.europa.eu/eli/reg/2023/1114/oj/eng)
