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
**Relationship to ADR 017:** amends [ADR 017 — Party Identity and Key Discovery](./017-party-identity-and-key-discovery.md), which defines the registered binding key as an EC P-256 JWK

---

## Context

ES256 became the only algorithm in the August 2026 SD-JWT VC revision, to avoid algorithm negotiation (Section 6.4). Web Bot Auth integration came with ADR 014, and Web Bot Auth (Cloudflare) only supports Ed25519.

Without a second algorithm, an agent must keep and protect two keys: a P-256 key for TSAI and an Ed25519 key for Web Bot Auth.

---

## Decision

An agent binding key is either EC P-256, signing with `ES256`, or Ed25519 (`kty` `OKP`, `crv` `Ed25519`), signing with `Ed25519` (RFC 9864). One Ed25519 private key can then serve both TSAI credentials and Web Bot Auth signing.

The key type decides the algorithm, so nothing is negotiated: a verifier rejects any other `alg`, key type, curve, or pairing of key type and `alg`. This applies to the `cnf` key, the key-binding JWT and the proof-of-control challenge. Trust Authority signatures (credentials, operational reports, HSM attestations) stay `ES256` with P-256 keys, so a Service Provider verifies one issuer algorithm.

The `alg` value is `Ed25519`, the fully-specified identifier of RFC 9864, and not the polymorphic `EdDSA` identifier that RFC 9864 deprecates. A Service Provider verifies the key-binding JWT with `Ed25519` as well as `ES256`; no other value is accepted.

This extends the v1 algorithm allowlist, which ADR 015 says future algorithm migration does not do. It is a deliberate exception for agent keys, so that one key can serve TSAI and Web Bot Auth. It is not a general migration path, and any further algorithm still needs a protocol-version transition.

---

## Consequences

- The `cnf` JWK may be an Ed25519 key, and the credential schema and the OpenAPI proof-of-control description allow it; the key-binding JWT description names it.
- A Trust Authority normalises a registered key to an EC P-256 or Ed25519 JWK and uses its RFC 7638 thumbprint as `kid`; any other key type or curve is rejected.
- The `ES256` constraint of ADR 015 now applies to Trust Authority signatures and P-256 binding keys, and ADR 014's P-256 binding key is one of two allowed key types.
- A registered binding key is an EC P-256 or Ed25519 JWK, which replaces the P-256-only definition in ADR 017.
- An agent that uses one key for TSAI and Web Bot Auth shares its RFC 7638 thumbprint between them and exposes both on one compromise; the security section documents this.
- The Trust Authority signing profile, the 30-minute lifetime and the issuer-signed credential are unchanged.
