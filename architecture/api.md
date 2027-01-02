# Developer API and infrastructure

This document describes the Developer API, the bundler operated by the project and the infrastructure they run on. It follows decisions [0052](../decisions/0052-bundler-without-tracing.md) to [0054](../decisions/0054-wallet-without-api.md) and the earlier decisions they build on, in particular [0017](../decisions/0017-api-first-release.md) and [0035](../decisions/0035-bundler.md). The libraries of the API are set in [decision 0085](../decisions/0085-libraries-of-the-developer-api.md). The requirements are listed in the [Developer API requirements](../requirements/api.md).

## Components

```mermaid
flowchart LR
  subgraph clients [Clients]
    sdk[Applications with the SDK]
    ext[Wallet extension]
  end
  subgraph infra [Provider in the EU]
    api[Developer API]
    bundler[Bundler]
    secrets[(Secret manager)]
  end
  status[Status page, hosted apart]
  node[Node provider with access key]
  subgraph chain [Elysium]
    entry[EntryPoint 0.9]
    accounts[Accounts]
  end
  sdk --> api
  ext --> bundler
  api --> node
  bundler --> node
  api --> secrets
  bundler --> secrets
  node --> entry
  entry --> accounts
```

| Component | Content | Secrets | Repository |
| --- | --- | --- | --- |
| Developer API | One service in Rust that verifies with `quansium-verify` and never depends on `quansium-core`, as set in decisions [0042](../decisions/0042-core-crates.md) and [0086](../decisions/0086-verify-plain-signatures-in-the-api.md) | Key for the hashes of access keys, access key of the node provider | `api` |
| Bundler | An existing open source bundler with the configuration of the project, as set in decision 0035 | Key that pays for gas, access key of the node provider | `api`, configuration only |
| Infrastructure code | Servers, network rules, backups and deployment of both services | None in the repository | `api` |
| Status page | Static page with the state of the services, as required by GEN-403 | None | `api` |

* The API and the bundler run on separate servers, so a compromise of the API does not expose the key of the bundler.
* The first release of the wallet does not use the API, as set in [decision 0054](../decisions/0054-wallet-without-api.md). The API serves developers and their applications.

## Functions of the API

| Function | Input | Output | Requirements |
| --- | --- | --- | --- |
| Verification | ML-DSA, SLH-DSA or composite signatures with their public keys and messages, one or a batch | Result for each item with the algorithm, the parameter set and the format version | API-001, API-005 |
| Key state | Chain and account addresses | Implementation, key commitment, recovery key with its counter, delay and pending changes, with the number, hash and time of the block they were read from | API-002, API-003 |
| Key lookup | Chain, key commitments or recovery key identifiers, and optionally a range of blocks | Addresses that emitted matching events, with the block of each event | API-002, [decision 0036](../decisions/0036-account-discovery.md) |
| Preparation of operations | Chain, account and calls, for a new account also its factory and initial keys | User operation with gas values, the largest cost and the result of the simulation | API-004 |

* Plain signatures are pure signatures of FIPS 204 and FIPS 205 with parameter sets of NIST category 3 or 5, as set in [decision 0086](../decisions/0086-verify-plain-signatures-in-the-api.md).
* The key state is read from the account contract for every request, and all values belong to one block. The service reports it only for an address with the code of the account proxy. An account chooses its implementation, and a foreign one can return other values than it uses, so clients accept only implementations they know.
* A lookup takes at most 16 identifiers and returns at most 1,000 events. A request that finds more is refused and needs a smaller range of blocks.
* Identifiers in one lookup show the service that they belong to the same owner. The service does not store them, and a client can search the events through its own node instead, as the wallet does.
* Results of the key lookup are hints. Clients check each candidate against the account, as defined in [account keys](../specs/account-keys.md#discovery).
* A preparation encodes the calls, sets the limits for gas and runs the calls on the node with the balance that is left after the payment for the gas. It does not check a signature, so its limit for the validation follows from measurements with real signatures and grows with the length of the operation.
* The prepared operation uses the nonce key 0 and no paymaster. Changes of the configuration, such as a rotation of the key, are not prepared.
* The SDK reads the content of every prepared operation, compares it with the request and a largest cost that the client sets, and returns it to be shown before signing. Core computes the hash from the same fields when it signs, as required by API-103 and set in [decision 0092](../decisions/0092-read-operations-in-core.md).
* The SDK repeats verifications locally with `quansium-verify`, the library of the service. It checks a key state against a node chosen by the client, in the block that the response names, and refuses a block that is more than 60 seconds older than the latest block of that node. It reads keys only from implementations that the client knows, as required by API-104.
* The API reads the chain only. It never signs, and it has no access to private keys, as required by API-101.

## Interface

* The interface is described by an OpenAPI 3.1 document in the `api` repository, as required by API-006. Paths and schemas are fixed there in phase 3.
* The version is part of the path, starting with `/v1`. An incompatible change gets a new version, and the previous version stays available for at least 6 months after the new one is announced, as required by API-007.
* Errors have stable codes and never echo the content of a request.

## Access and limits

* Access keys are 256 random bits. The API stores only an HMAC-SHA-256 of each key, computed with a key from the secret manager, as required by API-107. A key is shown once when it is issued.
* A client can hold several keys at once, so that it can rotate them. Each key can be revoked.
* Each key has limits on the number of requests, the size of a request, the size of a batch and the computation it may use, as required by API-106. Computation is counted in units of at most about 1 ms of a processor: 1 to 7 for each signature, depending on its parameter set, and one for each started part of 128 KiB of a request. Measurements showed that a signature of a recovery request takes less time than a signature of an account, so both count the same. A request for key states counts one unit for each call of the node, 2 for the block and 9 for each account. A preparation counts 12 units. A lookup counts 2 and 10 more for each type of key.
* A new key allows 120 requests and 2,400 units in one minute, 2 MiB in one request and 16 signatures in one batch. The values were set from measurements on a development computer and are checked again on the server of the test environment.
* Requests that contain a sequence of words from the list of the phrases are rejected and are not logged, as required by API-102.
* Until the company exists, access keys are issued only for tests of the project.

## Transport

* The API accepts TLS 1.3 only.
* It offers the hybrid key exchange X25519MLKEM768, which `rustls` provides with the `aws-lc-rs` provider, as required by API-108. The group is enabled explicitly in the configuration, and X25519 remains available for clients without it.

## Data and logs

| Data | Purpose | Kept until |
| --- | --- | --- |
| HMAC of each access key, its limits and its state | Access control and limits | The key is revoked |
| Counters of limits | Limits | End of the counting period, in memory only |
| Security logs: time, key identifier, type of event | Security, for example failed authentication, exceeded limits and rejected secret material | 30 days, as required by API-203 |
| Content of requests | Not stored after the response, as required by API-202 | Not kept |

* Events are counted for each type and access key and written once in a minute, so a flood of requests cannot fill the disk. The service deletes the files itself when they are 30 days old.
* Security logs contain no network addresses. Requests with a valid key are linked to the identifier of the key, and the number of other requests is enough to notice an attack. During an incident that cannot be handled without them, addresses can be recorded for its duration, for 30 days at most.
* Billing data exists only after a company exists, as required by API-302.

## Bundler

* The bundler runs without tracing and admits only user operations of Quansium accounts without a paymaster, as set in [decision 0052](../decisions/0052-bundler-without-tracing.md). A sender qualifies if it is an account proxy of Quansium with a released implementation, or if its `initCode` calls a released factory.
* Its limits for gas and size, its admission rules against expensive operations and the selected implementation are set in the trial at the start of phase 4, as set in decision 0035.
* The key of the bundler holds only the balance needed for a short period, so that its loss stays small, as described by THR-308.
* Without this bundler, accounts remain usable through direct submission to the EntryPoint, as described in [accounts and contracts](accounts.md#bundler).

## Access to Elysium

* The API and the bundler reach Elysium through the endpoint of Alchemy, the provider that the Elysium documentation recommends, with an access key from the secret manager.
* The public endpoints of Elysium are shared by all users and are not used for the traffic of the services. Their limits can refuse single reads of a request, and the API then reports that the node is not available instead of an incomplete state.
* A deployment of the API reads one chain and refuses requests for another one.
* An own node needs the chain information, the sequencer feed and the data availability endpoints from the chain owner, which are not published. It is considered again when they are.

## Hosting

* Both services run with a provider that has its seat and its data centres in the EU, as set in [decision 0053](../decisions/0053-hosting-in-the-eu.md). The provider is selected at the start of phase 3.
* Infrastructure is defined as code in the `api` repository and can be restored from backup, as required by GEN-402. Secrets are kept in the secret manager and rotated, as required by GEN-104.
* Testnet and mainnet have separate deployments, as required by API-008. The mainnet deployment waits for the release gates, as required by GEN-105.
* Monitoring is operated by the project. No analytics of third parties are used.
* The status page is hosted apart from the services, as required by GEN-403.

## Threats addressed

| Threat | How the design responds |
| --- | --- |
| THR-111, exhaustion of the bundler | Admission only for Quansium accounts without a paymaster, limits for gas and size |
| THR-301, false verification result or key state | The SDK checks results locally or against a node of the client |
| THR-302, prepared operation differs from the request | The SDK compares the operation with the request, returns its content to be shown, and Core computes the hash from the same fields |
| THR-303, stolen access credentials | Keys stored as keyed hashes, rotation, revocation and limits. The API gives no access to assets. |
| THR-304, disclosure of stored client data | Only the data in the table above is kept |
| THR-305, secret material sent by mistake | Requests with phrase words are rejected and not logged |
| THR-306, unavailable services | Accounts remain usable without the services, and the status page reports outages |
| THR-307, bundler delays or withholds operations | The user can choose another bundler or submit directly |
| THR-308, compromised key of the bundler | Separate server, small balance, key in the secret manager |
| THR-309, recorded traffic decrypted later | Hybrid key exchange with ML-KEM-768 |
| THR-310, crafted or expensive requests | Limits for size, batch, time, connections and computation |
| THR-311, takeover of the server | The SDK checks results locally. The server holds no keys of users. |
| THR-312, disclosure through errors or logs | Errors have codes and positions only, and contents are not logged |

## Known limitations

* The services depend on one node provider for their access to Elysium.
* The bundler serves only Quansium accounts while it runs without tracing.
* Before the company exists, the services serve only tests of the project, so a public test release of the wallet also waits for the company.

## Open points

| Point | Settled in |
| --- | --- |
| Selected bundler, its limits and admission rules, support for tracing by the provider | Trial at the start of phase 4 |
| Provider of the hosting | Start of phase 3 |
| Check of the limits of the API on the server | Test environment in phase 3 |
| Public operation of the services | Phase 3 or later, when the company exists |
| Own node of Elysium | Phase 3 or later, when the chain owner publishes the configuration of a node |
