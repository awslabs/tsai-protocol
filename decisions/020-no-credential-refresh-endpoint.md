<!--
Copyright Amazon.com Inc. or its affiliates.
SPDX-License-Identifier: Apache-2.0
-->

# ADR 020: No Credential Refresh Endpoint

**Status:** Accepted  
**Date:** 2026-12-17  
**Deciders:** TSAI Working Group  
**Relationship to ADR 007:** amends [ADR 007 — Short-Lived Credentials](./007-short-lived-credentials.md)  
**Relationship to ADR 017:** amends [ADR 017 — Party Identity and Key Discovery](./017-party-identity-and-key-discovery.md)  
**Relationship to ADR 018:** amends [ADR 018 — Verification Strength, Replay, and Lifetime without Tiers](./018-verification-strength-and-replay.md)

---

## Context

Refresh has been in the specification since the first draft, when credentials were designed to be extended. Credentials are now 30 minutes long and re-issued on demand (Section 2.7.1).

TSAI does not create authentication tokens on behalf of users. Each agent has its own client credentials (machine-to-machine authentication), so there is no user session to renew. A refresh needs a new challenge, the same as first issuance (Section 7.3), so a separate endpoint adds nothing.

---

## Decision

The Trust Authority API has no refresh endpoint. An agent that needs a credential, including one that outlives the current credential, requests it through the same challenge and issuance steps as first issuance.

---

## Consequences

- `POST /credentials/refresh`, its request schema and the `refresh` entry in the metadata endpoints are removed from the OpenAPI.
- The Trust Authority no longer lists refresh among the operations it authenticates, and the rate-limit guidance no longer names refreshes.
- The credential refresh API of ADR 007 no longer applies, and the 80 per cent refresh cadence of Section 7.5 is dropped; the lifetime is the re-issue cadence.
- ADR 018's "30-minute lifetime with refresh" becomes a 30-minute lifetime with re-issuance, and ADR 017's "issuance and refresh" becomes issuance.
