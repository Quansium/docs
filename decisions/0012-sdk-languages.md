# 0012. Provide the SDK for Rust and TypeScript

* Status: Accepted
* Date: 2026-12-01

## Context

Core is written in Rust. The wallet needs TypeScript bindings. Each further language adds testing, packaging and maintenance.

## Decision

The first release of the SDK supports Rust and TypeScript. The TypeScript package uses Core compiled to WebAssembly.

## Consequences

* Both packages are tested with the same vectors.
* Other languages are added on demonstrated demand, through a new record.
