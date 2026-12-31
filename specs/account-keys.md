# Account keys

* Status: Stable
* Version: 1
* Decisions: [0028](../decisions/0028-solidity-verifiers.md), [0033](../decisions/0033-account-structure.md), [0036](../decisions/0036-account-discovery.md), [0039](../decisions/0039-key-commitment.md), [0041](../decisions/0041-recovery-key-event.md)

This specification defines how an account holds its keys, how its address is computed and how a wallet finds it again. Notation is defined in the [specifications overview](README.md#conventions).

## Expanded ML-DSA-65 key

The verifier of decision 0028 reads the public matrix and `t1` in the NTT domain instead of the 1,952 byte public key `pk`. The expanded key `K` is computed from `pk` with the functions of [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), with `q = 8380417` and `d = 13`:

1. `(rho, t1) = pkDecode(pk)`.
2. `A[r][s] = RejNTTPoly(rho || u8(s) || u8(r))` for `r` from 0 to 5 and `s` from 0 to 4, as in `ExpandA`.
3. `T[i] = NTT(t1[i] * 2^d)` for `i` from 0 to 5, with each coefficient `c` reduced to `0 <= c < q`.
4. `tr = SHAKE256(pk, 64 bytes)`.

A polynomial `w` with coefficients `w[0]` to `w[255]` is encoded in 1,056 bytes:

```text
P(w) = u256(32) || W(0) || W(1) || ... || W(31)
W(k) = u256( w[8k] + w[8k+1] * 2^32 + ... + w[8k+7] * 2^224 )
```

The expanded key is:

```text
K = P(A[0][0]) || P(A[0][1]) || ... || P(A[0][4]) || P(A[1][0]) || ... || P(A[5][4])
 || P(T[0]) || ... || P(T[5])
 || u256(64) || tr
```

`K` has 36 times 1,056 plus 96 bytes, which is 38,112 bytes.

* Core computes `K` from `pk` and MUST NOT accept `K` from another source.
* A verifier with another input format requires a new version of this format and an upgrade of the account.

## P-256 public key

`Q` is the uncompressed point of [SEC 1](https://www.secg.org/sec1-v2.pdf), Section 2.3.3: `0x04 || x || y` with the coordinates in 32 bytes each, 65 bytes in total. The point MUST lie on the curve and MUST NOT be the point at infinity.

## Account key commitment

```text
C = SHA-256("QUANSIUM-KEY-1" || K || Q)
```

* The input has 38,191 bytes.
* The account stores `C` in one storage slot. Key rotation and completed recovery replace it.

## Recovery public key

`R` is the public key of SLH-DSA-SHA2-192s as defined in [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final): `PK.seed || PK.root`, 24 bytes each, 48 bytes in total. The account stores `R` directly, or no value if no recovery key is registered. `R` is derived from the recovery phrase as defined in [key derivation](key-derivation.md#recovery-key).

## Address of an account

The initial settings are the account key and the optional recovery key:

```text
I = C || u8(0)              without a recovery key
I = C || u8(1) || R         with a recovery key
salt = SHA-256("QUANSIUM-ACC-1" || I)
```

The factory deploys the proxy with `CREATE2` as defined in [EIP-1014](https://eips.ethereum.org/EIPS/eip-1014):

```text
address = keccak256(0xff || factory || salt || keccak256(proxyCreationCode))[12:32]
```

* `proxyCreationCode` is the creation code of [`AccountProxy`](https://github.com/Quansium/contracts/blob/main/src/AccountProxy.sol) followed by the address of the implementation of the factory, padded with zeros on the left to 32 bytes. The factory returns the hash as `PROXY_CODE_HASH`.
* The delay of a new account is 7 days, as set in decision [0027](../decisions/0027-recovery-parameters.md). It is not part of `I`.

## Key event

```solidity
event AccountKeySet(bytes32 indexed commitment);
```

* The first topic is `0xdb047c1438a6a71c0b4f79acecad03bf10cc13193a5661bbf791c56b5e5b8912`, the Keccak-256 hash of `AccountKeySet(bytes32)`. The second topic is `C`. The event has no data.
* An account MUST emit the event once at initialization, once after each key rotation and once after each completed recovery, with the commitment that is stored from then on.

## Recovery key event

```solidity
event RecoveryKeySet(bytes32 indexed id);
```

```text
id = SHA-256("QUANSIUM-RID-1" || R)
```

* The first topic is `0x258f84814aefa4128a804106392d2f2316ff9be24d24cb2a45a09fff522e44d8`, the Keccak-256 hash of `RecoveryKeySet(bytes32)`. The second topic is `id`, or zero after the recovery key was removed. The event has no data.
* The input of `id` has 62 bytes.
* An account MUST emit the event at initialization if the initial settings contain a recovery key, after each addition or replacement of the recovery key with the `id` of the new key, and after each removal with zero.

## Discovery

### From the backup phrase

A wallet that restores accounts from the backup phrase:

1. Derives the account keys for its account and key indexes, as defined in [key derivation](key-derivation.md#account-keys), and computes their commitments `C`.
2. Calls `eth_getLogs` without an address filter, with the first topic of the key event and the computed commitments as alternatives for the second topic. An endpoint that limits the range of blocks is queried in several ranges.
3. Treats the address that emitted each log as a candidate.
4. Accepts a candidate only if the current commitment read from the account equals one of the computed commitments and the account is a Quansium account. The exact checks are described in the [wallet design](../architecture/wallet.md#restoration-of-accounts).

The search stops as set in [decision 0050](../decisions/0050-discovery-stop-rule.md).

### From the recovery phrase

A wallet that holds only the recovery phrase, as set in [decision 0041](../decisions/0041-recovery-key-event.md):

1. Derives `R` from the recovery phrase, as defined in [key derivation](key-derivation.md#recovery-key), and computes `id`.
2. Calls `eth_getLogs` without an address filter, with the first topic of the recovery key event and `id` as the second topic, in several ranges if needed.
3. Treats the address that emitted each log as a candidate.
4. Accepts a candidate only if the recovery key read from the account equals `R` and the account is a Quansium account.

Several accounts can share one recovery key, as set in [decision 0040](../decisions/0040-recovery-phrase.md). The wallet shows every accepted candidate.
