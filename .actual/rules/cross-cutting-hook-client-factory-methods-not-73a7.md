---
version: 2
name: cross-cutting-hook-client-factory-methods-not-73a7
description: "AlibabaBaseHook Abstraction Boundary for External Client Authentication and Configuration: Hook Client Factory Methods Not Expose"
metadata:
  actual:
    adr_id: 73a7a7dc-9631-422d-91ee-097f5c5b607d
    status: accepted
    candidate_group_id: 99aadb51-d740-4638-b189-61aaf6ea4862
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# AlibabaBaseHook Abstraction Boundary for External Client Authentication and Configuration: Hook Client Factory Methods Not Expose

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Internal service hooks and client adapters integrating external cloud platform APIs.
- Components handling connection configuration deserialization and credential extraction for external services.

### Rules

- **R-73A7A7DC-001** MUST_NOT: Hook client factory methods MUST NOT expose raw connection objects or unmasked secret attributes across internal API boundaries.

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
