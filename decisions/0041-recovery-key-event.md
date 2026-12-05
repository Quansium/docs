# 0041. Announce the recovery key in an event

* Status: Accepted
* Date: 2026-12-03

## Context

[Decision 0036](0036-account-discovery.md) finds accounts from the backup phrase through the key commitment. An owner who lost both the device and the backup phrase holds only the recovery phrase of [decision 0040](0040-recovery-phrase.md). The address of an account depends on its initial account key, which comes from the lost master secret, so the address cannot be computed from the recovery phrase.

The account stores the recovery public key `R` of 48 bytes, as set in [decision 0039](0039-key-commitment.md). An indexed event topic has 32 bytes.

An event with two topics, whose second topic is SHA-256 over a label and `R`, cost 1,593 gas in a measurement with Foundry 1.10.0 under the Prague rules of the EVM. A log with two topics costs 1,125 gas of this amount.

## Decision

* An account emits an event with an identifier of its recovery key as an indexed topic whenever the recovery key is set: at initialization with a recovery key in the initial settings, and when the key is added or replaced. When the recovery key is removed, the event carries zero.
* The identifier is SHA-256 over a label of 14 bytes and `R`.
* To find accounts from the recovery phrase, the wallet derives `R`, computes the identifier and queries the events through `eth_getLogs`. It accepts a candidate only after it reads `R` from the account and checks that the account is a Quansium account, as in decision 0036.

## Consequences

* Recovery works with the recovery phrase alone.
* Each change of the recovery key costs about 1,600 gas more.
* Any contract can emit an event with the same topic. Results are hints only, and the check against the account is mandatory.
* The identifier reveals nothing beyond `R`, which the account stores in public. Accounts that share a recovery key share the identifier, as stated in decision 0040.
* The event is specified in [account keys](../specs/account-keys.md).

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| The owner writes down the address with the recovery phrase | Error prone, rejected for the same reason in decision 0036 |
| `R` in the data of the event | Logs cannot be filtered by their data |
| Keccak-256 as the identifier | Saves little gas, and SHA-256 already identifies account keys |

## References

* [Decision 0036](0036-account-discovery.md)
* [Decision 0039](0039-key-commitment.md)
* [Decision 0040](0040-recovery-phrase.md)
* [Ethereum JSON-RPC, eth_getLogs](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getlogs)
