# 0050. Stop the search for accounts after 20 unused account indexes

* Status: Accepted
* Date: 2026-12-04

## Context

The wallet restores accounts from the backup phrase through the key events of [decision 0036](0036-account-discovery.md). It derives the commitments of the account keys for increasing account indexes and searches for events with them. Decision 0036 leaves open when the search stops.

* Every account emits a key event when it is deployed and each time an account key is set. The key with key index 0 of an account index is announced when an account created with it is deployed, or when a recovery to it is completed.
* An account that is not deployed has no event. Its address can still hold HYPE and tokens.
* The address of an account without a recovery key in its initial settings follows from the backup phrase. The address of an account with a recovery key in its initial settings needs the recovery key as well, as defined in [account keys](../specs/account-keys.md#address-of-an-account).
* `eth_getLogs` accepts several alternatives for one topic, so one query covers the commitments of many account indexes.
* [BIP-44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) stops the search for addresses after 20 unused ones.

## Decision

* The wallet searches account indexes in groups of 20. For each group it derives the commitments of the keys with key index 0 and sends one query for their key events, split into block ranges if the endpoint requires it.
* For the same account indexes it computes the addresses without a recovery key and checks whether they hold HYPE or received tokens.
* The search stops after 20 consecutive account indexes that have neither a key event nor funds at the computed address.
* The user can continue the search beyond this point and can enter the recovery phrase, so that the wallet also computes the addresses with that recovery key.
* When the user creates an account with a recovery key in its initial settings, the wallet warns that the account can be restored only with both phrases until it is deployed, which happens with its first operation at the latest.

## Consequences

* A wallet whose accounts all have account indexes below 20 is restored with at most two groups. Each group needs one query for key events, one query for token transfers and the balances of 20 addresses.
* An account that is not deployed and has a recovery key in its initial settings is found only with both phrases. This is stated as a known limitation in the [wallet requirements](../requirements/wallet.md).
* The user can create accounts without deploying the previous ones first.
* Holdings at an address that is not deployed are found for HYPE and for tokens that emit transfer events.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| A new account only after the previous one is deployed, and a stop at the first unused index | Restricts the user, and an account must be funded and deployed before the next one |
| The user enters the number of accounts | Error prone, and the number is often lost together with the device |

## References

* [Decision 0036](0036-account-discovery.md)
* [Account keys](../specs/account-keys.md#discovery)
* [BIP-44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)
