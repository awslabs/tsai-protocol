<!--
Copyright Amazon.com Inc. or its affiliates.
SPDX-License-Identifier: Apache-2.0
-->

# TSAI Architecture Specification - References

**Version:** 1.0 (Draft)  
**Date:** 2026-08  
**Status:** Working Group Draft

---

## 7.1 Normative References

The following documents are required for conformance to this specification. Implementations MUST follow these standards.

**[SD-JWT-VC]**  
SD-JWT-based Verifiable Credentials  
IETF, draft-ietf-oauth-sd-jwt-vc-19  
https://datatracker.ietf.org/doc/html/draft-ietf-oauth-sd-jwt-vc-19

**[SD-JWT]**  
Selective Disclosure for JWTs (SD-JWT)  
IETF RFC 9901, November 2025  
https://www.rfc-editor.org/rfc/rfc9901

**[RFC7638]**  
JSON Web Key (JWK) Thumbprint  
IETF RFC 7638, September 2015  
https://datatracker.ietf.org/doc/html/rfc7638

**[RFC9530]**  
Digest Fields  
IETF RFC 9530  
https://www.rfc-editor.org/rfc/rfc9530

**[RFC7800]**  
Proof-of-Possession Key Semantics for JWTs (`cnf`)  
IETF RFC 7800  
https://www.rfc-editor.org/rfc/rfc7800

**[RFC7517]**  
JSON Web Key (JWK)  
IETF RFC 7517  
https://www.rfc-editor.org/rfc/rfc7517

**[RFC7518]**  
JSON Web Algorithms (JWA), including ES256  
IETF RFC 7518  
https://www.rfc-editor.org/rfc/rfc7518

**[RFC8037]**  
CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JSON Object Signing and Encryption (JOSE)  
IETF RFC 8037  
https://www.rfc-editor.org/rfc/rfc8037

**[RFC9864]**  
Fully-Specified Algorithms for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE)  
IETF RFC 9864  
https://www.rfc-editor.org/rfc/rfc9864

**[RFC8032]**  
Edwards-Curve Digital Signature Algorithm (EdDSA)  
IETF RFC 8032  
https://www.rfc-editor.org/rfc/rfc8032

**[RFC8725]**  
JSON Web Token Best Current Practices  
IETF BCP 225 / RFC 8725  
https://www.rfc-editor.org/rfc/rfc8725

**[RFC6979]**  
Deterministic Usage of DSA and ECDSA  
IETF RFC 6979  
https://www.rfc-editor.org/rfc/rfc6979

**[DID-WEB]**  
did:web Method Specification (referenced third parties)  
W3C CCG  
https://w3c-ccg.github.io/did-method-web/

**[RFC2119]**  
Key words for use in RFCs to Indicate Requirement Levels  
IETF RFC 2119, March 1997  
https://datatracker.ietf.org/doc/html/rfc2119

**[RFC8174]**  
Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words  
IETF RFC 8174, May 2017  
https://datatracker.ietf.org/doc/html/rfc8174

**[RFC7519]**  
JSON Web Token (JWT)  
IETF RFC 7519, May 2015  
https://datatracker.ietf.org/doc/html/rfc7519

**[RFC7515]**  
JSON Web Signature (JWS)  
IETF RFC 7515, May 2015  
https://datatracker.ietf.org/doc/html/rfc7515

**[RFC8259]**  
The JavaScript Object Notation (JSON) Data Interchange Format  
IETF RFC 8259, December 2017  
https://datatracker.ietf.org/doc/html/rfc8259

**[RFC6890]**  
Special-Purpose IP Address Registries  
IETF BCP 153 / RFC 6890  
https://www.rfc-editor.org/rfc/rfc6890

**[RFC9110]**  
HTTP Semantics  
IETF RFC 9110  
https://www.rfc-editor.org/rfc/rfc9110

**[RFC9111]**  
HTTP Caching  
IETF RFC 9111  
https://www.rfc-editor.org/rfc/rfc9111

---

## 7.2 Informative References

The following documents provide helpful context but are not required for conformance.

### 7.2.1 TSAI Documents

**[TSAI-CONCEPT]**  
TSAI High-Level Concept  
TSAI Working Group, January 2026  
`concept/02-high-level-concept.md`

**[TSAI-ADR-001]**  
ADR 001: Agent Delegation Mechanism  
TSAI Working Group, January 2026  
`decisions/001-agent-delegation-mechanism.md`

**[TSAI-ADR-002]**  
ADR 002: Centralized Trust Authorities  
TSAI Working Group, January 2026  
`decisions/002-centralized-trust-authorities.md`

**[TSAI-ADR-003]**  
ADR 003: W3C Verifiable Credentials  
TSAI Working Group, January 2026  
`decisions/003-w3c-verifiable-credentials.md`

**[TSAI-ADR-004]**  
ADR 004: Tiered Trust Model  
TSAI Working Group, January 2026  
`decisions/004-tiered-trust-model.md`

**[TSAI-ADR-005]**  
ADR 005: Signaling vs Enforcement  
TSAI Working Group, January 2026  
`decisions/005-signaling-vs-enforcement.md`

**[TSAI-ADR-006]**  
ADR 006: DID Methods  
TSAI Working Group, January 2026  
`decisions/006-did-methods.md`

**[TSAI-ADR-007]**  
ADR 007: Short-Lived Credentials  
TSAI Working Group, January 2026  
`decisions/007-short-lived-credentials.md`

**[TSAI-ADR-008]**  
ADR 008: User Privacy and Sybil Prevention  
TSAI Working Group, January 2026  
`decisions/008-user-privacy-and-sybil-prevention.md`

**[TSAI-ADR-009]**  
ADR 009: Timestamp-Based Replay Prevention  
TSAI Working Group, January 2026  
`decisions/009-timestamp-based-replay-prevention.md`

**[TSAI-ADR-010]**  
ADR 010: Fail-Closed with Degraded Mode  
TSAI Working Group, January 2026  
`decisions/010-fail-closed-with-degraded-mode.md`

**[TSAI-ADR-011]**  
ADR 011: TA Operational Transparency  
TSAI Working Group, January 2026  
`decisions/011-ta-operational-transparency.md`

**[TSAI-ADR-012]**  
ADR 012: Service Provider Terminology  
TSAI Working Group, April 2026  
`decisions/012-service-provider-terminology.md`

**[TSAI-ADR-013]**  
ADR 013: VP-JWT Claim Structure (serialisation superseded by ADR 015; self-contained binding rationale retained by ADR 014)  
TSAI Working Group, June 2026  
`decisions/013-vp-jwt-claim-structure.md`

**[TSAI-ADR-014..023]**  
Follow-on ADRs: Holder Binding and Request Binding (ADR 014), Credential Serialisation, Holder-Directed Issuance, and Type Metadata (ADR 015, supersedes 003), Trust Signal Structure, Identity Floor, and Reputation (ADR 016, supersedes 004), Party Identity (ADR 017, supersedes 006), Verification Strength and Replay (ADR 018, amends 007 and 009), No Published Revocation Data (ADR 019, amends 015, 017 and 018), No Credential Refresh Endpoint (ADR 020, amends 007, 017 and 018), Ed25519 Agent Binding Keys (ADR 021, amends 014, 015 and 017), Key Repudiation in the Management Interface (ADR 022), Section Numbering Follows File Order (ADR 023).  
TSAI Working Group  
`decisions/`

### 7.2.2 Protocol Specifications

**[MCP]**  
Model Context Protocol Specification  
Version 2025-11-25  
https://github.com/modelcontextprotocol/modelcontextprotocol

**[A2A]**  
Agent2Agent Protocol Specification  
Version 1.0.0  
https://github.com/a2aproject/A2A

**[AP2]**  
Agent Payments Protocol  
https://github.com/google-agentic-commerce/AP2

**[ERC-8004]**  
ERC-8004: Trustless Agents  
Ethereum Improvement Proposal  
https://eips.ethereum.org/EIPS/eip-8004

### 7.2.3 Security Standards

**[NIST-SP-800-57]**  
NIST Special Publication 800-57: Recommendation for Key Management  
National Institute of Standards and Technology  
https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final

**[OWASP-TOP-10]**  
OWASP Top 10 Web Application Security Risks  
OWASP Foundation  
https://owasp.org/www-project-top-ten/

**[RFC8615]**  
Well-Known Uniform Resource Identifiers (URIs)  
IETF RFC 8615, May 2019  
https://datatracker.ietf.org/doc/html/rfc8615

### 7.2.4 Standards and Formats

**[ISO-3166-1]**  
ISO 3166-1: Codes for the representation of names of countries and their subdivisions  
International Organization for Standardization  
https://www.iso.org/iso-3166-country-codes.html

**[ISO-4217]**  
ISO 4217: Codes for the representation of currencies  
International Organization for Standardization  
https://www.iso.org/iso-4217-currency-codes.html

**[ISO-8601]**  
ISO 8601: Date and time format  
International Organization for Standardization  
https://www.iso.org/iso-8601-date-and-time-format.html

**[RFC3986]**  
Uniform Resource Identifier (URI): Generic Syntax  
IETF RFC 3986, January 2005  
https://datatracker.ietf.org/doc/html/rfc3986

---

## 7.3 Document History

**Version 1.0 (Draft) - January 2026**
- Initial architecture specification

**Version 1.0 (Draft), revised - 2026-09**
- Moved the credential to SD-JWT VC with a key-binding JWT, replaced the T0–T3 tiers with a flat four-category signal list, normalised registered reputation scores to the range 0 to 1 and bound them to versioned integrity-pinned methodologies, and defined party identity as an HTTPS issuer, a required registered agent `sub` with rotating `cnf`, and `did:web` for referenced third parties (ADRs 014–018)
- Updated the SD-JWT VC basis to draft-19 and aligned HTTP retrieval, caching, integrity verification, and protected-subclaim rules
- Removed published revocation data and the credential `status` claim; revocation is key repudiation plus the 30-minute lifetime (ADR 019)
- Removed the credential refresh endpoint; a new credential uses the same challenge and issuance steps as first issuance (ADR 020)
- Added Ed25519 as a second agent binding key type beside P-256 (`ES256`), so one agent key can serve TSAI and Web Bot Auth; Trust Authority signatures stay `ES256` (ADR 021)
- Moved key repudiation out of the protocol OpenAPI; it is an endpoint of the management interface, which is outside the v1 protocol OpenAPI scope (ADR 022)
- Numbered the sections to follow the file order: the domain model is section 2, the credential format section 3, and the Trust Authority APIs section 8, with section references updated (ADR 023)

---

## 7.4 Acknowledgments

This specification was developed by the TSAI Working Group, comprising European software vendors under AWS EMEA ISV team leadership.

**Contributing Organizations:**
- Amazon Web Services
- TSAI Working Group member organisations

**Special Thanks:**
- W3C Verifiable Credentials Working Group for foundational standards
- Model Context Protocol community for integration insights
- Agent2Agent Protocol community for collaboration patterns

---

## 7.5 Copyright and License

Copyright Amazon.com Inc. or its affiliates. This specification and all repository content are licensed solely under the Apache License 2.0; see [LICENSE](../LICENSE).

---

**End of TSAI Architecture Specification v1.0 (Draft)**
