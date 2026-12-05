# 0015. Minimize data and exclude telemetry from clients

* Status: Accepted
* Date: 2026-12-01

## Context

Privacy is one of the principles of the project. Collected data creates legal duties and becomes a target.

## Decision

* Wallet and Privacy send no telemetry.
* The Developer API keeps only the data needed for access control, limits, billing and security, for a short documented period.

## Consequences

* Errors are diagnosed from reports that users choose to submit.
* Network endpoints still observe IP addresses and queried accounts. The wallet states this and lets the user choose the endpoint.
