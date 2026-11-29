---
version: 2
name: cross-cutting-service-hooks-interfacing-external-cloud-4904
description: "AlibabaBaseHook Abstraction Boundary for External Client Authentication and Configuration: Service Hooks Interfacing External Cloud Sdks"
metadata:
  actual:
    adr_id: 49043df7-0857-4caf-af0f-d614bbf59b40
    status: accepted
    candidate_group_id: 99aadb51-d740-4638-b189-61aaf6ea4862
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# AlibabaBaseHook Abstraction Boundary for External Client Authentication and Configuration: Service Hooks Interfacing External Cloud Sdks

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Internal service hooks and client adapters integrating external cloud platform APIs.
- Components handling connection configuration deserialization and credential extraction for external services.

### Rules

- **R-49043DF7-001** MUST: Service hooks interfacing with external cloud SDKs MUST inherit from AlibabaBaseHook to isolate credential resolution and connection metadata boundaries.

### Verify

- Discover and run the project static analysis suite to verify hook inheritance and method signatures against internal API boundary standards.
- Discover and run the test execution harness targeting provider hook authentication and client construction test suites.

**Accept when:**

- All hook classes interfacing with the target cloud platform inherit from AlibabaBaseHook and pass unit test verification.
- Client authentication credential extraction and parameter fallback tests pass without errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis linters.
- Verified by: Peer code review for pull requests adding or modifying cloud provider hooks.
- Violation handling: Pull requests introducing direct connection parsing or bypassing the base hook boundary are blocked until refactored.
- Exception process: Exceptions for third-party services requiring fundamentally incompatible authentication flows must be reviewed and approved by lead integration architects.
</enforcement>
