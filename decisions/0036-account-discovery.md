# 0036. Find accounts through events with the key commitment

* Status: Accepted
* Date: 2026-12-03

## Context

The wallet restores accounts from the backup phrase, see [decision 0024](0024-key-derivation.md). The address of an account depends on the factory, the implementation and the initial settings, see [decision 0033](0033-account-structure.md). A wallet cannot compute the address from the phrase alone in two cases:

* The recovery key was part of the initial settings. It comes from independent entropy, see [decision 0011](0011-recovery.md), so the phrase does not reproduce it.
* The account was recovered. Its account key then comes from a new master secret, while the address follows from the initial account key of the old one.

API-003 rules out a registry of keys operated by the project, and GEN-401 requires that assets stay accessible without project services.

On 2026-12-03 the public endpoints of Elysium mainnet and testnet answered `eth_getLogs` with a topic filter over the whole chain history.

## Decision

* An account emits an event with its key commitment as an indexed topic whenever an account key is set: at initialization, after key rotation and after a completed recovery.
* To restore accounts, the wallet derives the key commitments for its account and key indexes, queries the events with these commitments through `eth_getLogs` and treats each result as a candidate.
* A candidate is accepted only after the wallet reads the current key commitment from the account itself and checks that the account is a Quansium account.
* No registry contract is used.

## Consequences

* Accounts are found after recovery and when the recovery key was an initial setting.
* Restoration needs a node endpoint that answers log queries over the history of the chain, or the key lookup of the Developer API, which reads the same events.
* Any contract can emit an event with the same topic. Results are hints only, and the check against the account is mandatory.
* The commitment of a key becomes public when the key is set. It reveals nothing about the private key.
* The event format is specified in [account keys](../specs/account-keys.md). The rule for when the search stops is set in the wallet design.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Compute candidate addresses from the phrase | Fails in both cases above |
| Registry contract written by accounts | About 22,000 gas for each change of keys and a protection against false entries, more code to audit |
| Registry operated by the project | Against API-003 and GEN-401 |
| Ask the user for the account address | Error prone, and the address is often lost together with the device |

## References

* [Decision 0024](0024-key-derivation.md)
* [Decision 0033](0033-account-structure.md)
* [Account keys](../specs/account-keys.md)
* [Ethereum JSON-RPC, eth_getLogs](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getlogs)
