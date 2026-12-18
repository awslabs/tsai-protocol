<!--
Copyright Amazon.com Inc. or its affiliates.
SPDX-License-Identifier: Apache-2.0
-->

# ADR 023: Section Numbering Follows File Order

**Status:** Accepted  
**Date:** 2026-12-18  
**Deciders:** TSAI Working Group

---

## Context

The numbering in the credential format document no longer matched the file order, so readers and cross-references landed on the wrong sections. The domain model (`02-tsai-ontology.md`) carried no section number, the credential format (`03-credential-format.md`) was section 2, and the Trust Authority APIs shared the file prefix `07` with the references.

---

## Decision

Each section number equals the numeric prefix of its file name. The credential format becomes section 3 and the domain model section 2, and every later section shifts by one:

| Section | Document | Previously |
|---|---|---|
| 1 | `01-introduction.md` | 1 |
| 2 | `02-tsai-ontology.md` | unnumbered |
| 3 | `03-credential-format.md` | 2 |
| 4 | `04-verification.md` | 3 |
| 5 | `05-protocol-integration.md` | 4 |
| 6 | `06-security-privacy.md` | 5 |
| 7 | `07-references.md` | 6 |
| 8 | `08-trust-authority-apis.md` | 7 (file `07-trust-authority-apis.md`) |

Subsection numbers keep their suffix, so Section 2.7.1 becomes Section 3.7.1 and Section 7.6 becomes Section 8.6. The headings of the domain model are numbered 2.1 to 2.8.

---

## Consequences

- Cross-references in the architecture documents, the schemas, the OpenAPI, the test vectors and the checker are updated to the new numbers. Citations of other specifications, such as RFC 9901 and SD-JWT VC, are unchanged.
- Existing ADRs are not rewritten. ADRs 017 and 018 cite the numbering before this decision, so read their section numbers with the table above. ADRs 009, 010, 011, 012 and 013 cite the structure from before the 2026-08 revision, as their own notes say, and the table does not apply to them.
- `07-trust-authority-apis.md` is renamed to `08-trust-authority-apis.md`, and the links to it are updated.
