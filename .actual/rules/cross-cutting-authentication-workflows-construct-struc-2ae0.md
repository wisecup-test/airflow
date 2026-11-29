---
version: 2
name: cross-cutting-authentication-workflows-construct-struc-2ae0
description: "akeyless SDK Client Encapsulation and Token Caching: Authentication Workflows Construct Structured Payloads Via"
metadata:
  actual:
    adr_id: 2ae070c4-162e-4f50-ade3-6c267c9a91c6
    status: accepted
    candidate_group_id: 1ceda63a-82a9-466c-8a4b-9bfc7675f159
    evidence:
      source: deep
  scope:
    root: providers/akeyless
    paths:
      - src/airflow/providers/akeyless/**
---

# akeyless SDK Client Encapsulation and Token Caching: Authentication Workflows Construct Structured Payloads Via

Scope: applies to `providers/akeyless/src/airflow/providers/akeyless/**`.

These rules are ALWAYS ACTIVE for:
- Modules providing connection hooks, credential retrievers, or backend secrets storage integrating with the external vault service.
- Service adapters responsible for mediating authentication and secret exchange between internal workflows and external vault endpoints.

### Rules

- **R-2AE070C4-001** MUST: Authentication workflows MUST construct structured authentication payloads via dedicated request objects and cache retrieved session tokens until expiry before issuing subsequent authentication calls.

### Verify

- Discover the project test runner configuration from the repository manifest and execute unit test suites targeting secret backend and hook integrations.
- Discover the project static analysis and linting configuration from the repository root and run validation checks against integration boundary modules.

**Accept when:**

- All integration unit test suites validating secret retrieval and client initialization succeed against mocked and configured provider interfaces.
- Static analysis confirms that direct invocations of the external vault SDK remain confined to designated client wrapper boundaries.
- Token caching logic demonstrates proper expiration and renewal behavior during simulated repeated secret lookups.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test validation ensuring all secrets backend and hook operations invoke the encapsulated client property.
- Verified by: Code review gates verifying no unencapsulated external SDK calls are introduced outside adapter boundaries.
- Violation handling: Pull requests introducing direct external SDK calls outside adapter classes must be blocked by code review.
- Violation handling: Violations detected in runtime configurations must be refactored to route through approved hook or backend interfaces.
- Exception process: Submit an architectural review request detailing why the standard client wrapper cannot satisfy the integration requirement.
- Exception process: Document compensating safeguards for credential protection, token lifecycle management, and interface insulation in the review proposal.
</enforcement>
