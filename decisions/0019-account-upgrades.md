# 0019. Allow delayed upgrades of accounts by their owner

* Status: Accepted
* Date: 2026-12-01

## Context

Algorithms can be weakened and contracts can contain errors. An account that cannot change forces its owner to move all assets to a new address. An account that can change too easily adds a path for attacks.

## Decision

* The owner can replace the account code, including the signature validator.
* An upgrade requires hybrid authorization, takes effect after a delay and can be cancelled with hybrid authorization during that delay.
* The project cannot upgrade accounts of users and has no special role in them.

## Consequences

* An account can move to another algorithm without a change of address.
* The delay protects against an upgrade approved by deception. It does not protect against theft of both account keys, because a holder of both keys can move assets directly.
* A pending upgrade must be visible to the owner. The wallet checks for it and warns.
* Delay and cancellation rules are part of the audit scope.

## Open questions

* Length of the delay and its relation to the delay for recovery in [0011](0011-recovery.md).
* Behavior when a recovery request and an upgrade are pending at the same time.
