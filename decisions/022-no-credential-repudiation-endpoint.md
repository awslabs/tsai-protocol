<!--
Copyright Amazon.com Inc. or its affiliates.
SPDX-License-Identifier: Apache-2.0
-->

# ADR 022: No Credential Repudiation Endpoint

**Status:** Accepted  
**Date:** 2026-12-18  
**Deciders:** TSAI Working Group  
**Depends on:** [ADR 017 — Party Identity and Key Discovery](./017-party-identity-and-key-discovery.md), [ADR 019 — No Published Revocation Data for Agents](./019-no-published-revocation-data.md)

---

## Context

The original specification had a credential-level revoke call under credentials, which is why the repudiation endpoint sat there. Once credential revocation was dropped and only key repudiation was kept (ADR 019), the endpoint related to the association between an agent and its public key, not to a credential.

Repudiation is therefore placed under agent keys in the management API (Section 7.6). A second route under credentials would duplicate it.

---

## Decision

The Trust Authority protocol API has no `/credentials/repudiate` endpoint. Key repudiation is an operator action in the Trust Authority's management interface, alongside key registration. That interface is outside the v1 OpenAPI scope (Section 7.2), and TSAI standardises its effect: after repudiation the Trust Authority refuses further issuance against the key, and credentials already issued remain valid until `exp`.

---

## Consequences

- `POST /credentials/repudiate` is removed from the OpenAPI, and the `operatorAuth` description no longer lists repudiation among the protocol API calls.
- Section 7.6 states that repudiation belongs to the management interface, and Section 7.2 lists it there.
- The Trust Authority still authenticates the operator for repudiation (Section 7.9).
