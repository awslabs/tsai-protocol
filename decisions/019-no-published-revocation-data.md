<!--
Copyright Amazon.com Inc. or its affiliates.
SPDX-License-Identifier: Apache-2.0
-->

# ADR 019: No Published Revocation Data for Agents

**Status:** Accepted  
**Date:** 2026-12-17  
**Deciders:** TSAI Working Group  
**Relationship to ADR 018:** amends [ADR 018 — Verification Strength, Replay, and Lifetime without Tiers](./018-verification-strength-and-replay.md)  
**Relationship to ADR 015:** amends [ADR 015 — Credential Serialisation Format](./015-credential-serialisation-format.md)  
**Relationship to ADR 017:** amends [ADR 017 — Party Identity and Key Discovery](./017-party-identity-and-key-discovery.md), which tied the `status` claim to `sub`

---

## Context

The published revocation data came from the original per-credential revocation design (BitstringStatusList). The August 2026 revision replaced that design with blocks on the agent, but kept a published list to carry them.

TSAI v1 revokes by repudiating keys rather than individual credentials, and the credential lifetime is 30 minutes (Section 3.7.1). A Trust Authority already refuses to issue to a repudiated key, so published revocation data would only shorten that window. It would also add a signing step, a publishing step and cache latency, and every Service Provider would fetch it as an extra check, which adds CDN traffic and cost.

---

## Decision

A Trust Authority publishes no revocation data for agents or operators, and a credential carries no `status` claim. The control is key repudiation (Section 8.6) together with the 30-minute lifetime. A Service Provider that needs to stop an agent sooner applies its local block by `sub` (Section 6.7).

---

## Consequences

- The escalation in ADR 018 loses the fetch of revocation data it lists; the Service-Provider-issued `nonce` and the tighter freshness window remain.
- The revocation mechanism in ADR 015 is dropped; the short expiry carries revocation.
- The `status` claim, the matching Trust Authority endpoint, the verification step and the `BLOCKED` error code are removed from the specification.
- Credentials issued before a key is repudiated stay valid until `exp`, at most 30 minutes.
