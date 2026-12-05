# 0058. Let any party submit transactions of the pool for a fee paid inside the pool

* Status: Accepted
* Date: 2026-12-04

## Context

PRV-001 requires that transfers inside the pool hide the sender. A transaction on Elysium shows the address that sends it and pays for its gas.

* If the account of a user sends a private transfer or a withdrawal, the account appears as its sender and links the user to the transaction.
* Deposits come from an account of the user and may be public, as allowed by PRV-002.
* Until the company exists, the bundler of the project serves only tests of the project. GEN-401 requires that assets stay accessible without project services.

## Decision

* A transaction of the pool is valid whoever submits it.
* The proof binds a fee that is taken from the spent notes and paid to the party that submits the transaction.
* The account of the user never appears as the sender of a private transfer or of a withdrawal.
* The bundler of the project is one possible submitter. The mechanism, for example user operations of ERC-4337 that the pool validates, is set in phase 5.

## Consequences

* The sender of a private transfer is not visible on chain.
* No single submitter can block a user, because another party can submit the same transaction, in line with PRV-008 and GEN-401.
* The submitter sees the network address of the user. Network metadata is outside the scope of the privacy requirements and is stated as a limitation.
* Fees reduce the value that reaches the recipient.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Only a relayer operated by the project | The project becomes a point of control and must operate for the pool to be usable |
| Users submit from their own accounts | The account appears as the sender, against PRV-001 |

## References

* [Decision 0014](0014-privacy-model.md)
* [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)
