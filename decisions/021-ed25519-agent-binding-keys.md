<!--
Copyright Amazon.com Inc. or its affiliates.
SPDX-License-Identifier: Apache-2.0
-->

# ADR 021: Ed25519 Agent Binding Keys

**Status:** Accepted  
**Date:** 2026-12-18  
**Deciders:** TSAI Working Group  
**Relationship to ADR 014:** amends [ADR 014 — Holder Binding and Web Bot Auth Integration](./014-holder-binding-and-web-bot-auth-integration.md)  
**Relationship to ADR 015:** amends [ADR 015 — Credential Serialisation Format](./015-credential-serialisation-format.md)

---

## Context

ES256 became the only algorithm in the August 2026 SD-JWT VC revision, to avoid algorithm negotiation (Section 3.3). Web Bot Auth integration came with ADR 014, and Web Bot Auth (Cloudflare) only supports Ed25519.

Without a second algorithm, an agent must keep and protect two keys: a P-256 key for TSAI and an Ed25519 key for Web Bot Auth.

---

## Decision

An agent binding key is either EC P-256, signing with `ES256`, or Ed25519 (`kty` `OKP`, `crv` `Ed25519`), signing with `EdDSA` (RFC 8037). One Ed25519 private key can then serve both TSAI credentials and Web Bot Auth signing.

The key type decides the algorithm, so nothing is negotiated: a verifier rejects any other `alg`, key type, curve, or pairing of key type and `alg`. This applies to the `cnf` key, the key-binding JWT and the proof-of-control challenge. Trust Authority signatures (credentials, operational reports, HSM attestations) stay `ES256` with P-256 keys, so a Service Provider verifies one issuer algorithm.

---

## Consequences

- The `cnf` JWK may be an Ed25519 key, and the credential schema, key-binding JWT schema and OpenAPI proof-of-control description allow it.
- A Trust Authority normalises a registered key to an EC P-256 or Ed25519 JWK and uses its RFC 7638 thumbprint as `kid`; any other key type or curve is rejected.
- The `ES256` constraint of ADR 015 now applies to Trust Authority signatures and P-256 binding keys, and ADR 014's P-256 binding key is one of two allowed key types.
- A Service Provider verifies the key-binding JWT with `EdDSA` as well as `ES256`.
- The Trust Authority signing profile, the 30-minute lifetime and the issuer-signed credential are unchanged.
