# 0060. License this repository under CC BY 4.0 and its code under Apache-2.0

* Status: Accepted
* Date: 2026-12-04
* Amends: [0006](0006-licensing.md)

## Context

[Decision 0006](0006-licensing.md) left open the license of this repository after publication. The repository holds specifications, the security model, decision records and research reports. It also holds a few configuration files, such as the workflow of checks and the settings of editors and linters, and code samples inside documents.

* Other projects are expected to implement the specifications and to cite the reports.
* The [Creative Commons FAQ](https://creativecommons.org/faq/) does not recommend Creative Commons licenses for software.
* Decision 0006 licenses Core and the SDK under Apache-2.0.

## Decision

* Text, tables and diagrams in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode). The license text is in `LICENSE`.
* Configuration files and code samples in fenced code blocks, except diagrams, are licensed under Apache-2.0. The license text is in `LICENSE-CODE`.
* Quoted material of third parties keeps its own terms and is marked as such.
* Contributions are accepted under the same licenses.

## Consequences

* Anyone may copy, translate and adapt the documents, also commercially, if they credit Quansium and indicate their changes, as set in Section 3 of CC BY 4.0.
* CC BY 4.0 grants no patent or trademark rights. The name Quansium is not licensed.
* Code samples carry the patent grant of Apache-2.0, like Core.
* The licenses cannot be revoked for material already shared. A later change applies only to new versions.

## Alternatives

| Option | Reason not chosen |
| --- | --- |
| Apache-2.0 for the whole repository | Written for software, its notice rules fit documents poorly |
| CC0 | Material could be republished without naming Quansium |

## References

* [Decision 0006](0006-licensing.md)
* [CC BY 4.0 legal code](https://creativecommons.org/licenses/by/4.0/legalcode)
* [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
* [Creative Commons FAQ](https://creativecommons.org/faq/)
