---
version: 2
name: cross-cutting-provider-modules-route-execution-context-f6c7
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Provider Modules Route Execution Context Normalization"
metadata:
  actual:
    adr_id: f6c7a852-d712-4456-a60a-c14db5d0f8f8
    status: accepted
    candidate_group_id: 2aca5fa1-ce79-4254-89b0-c8d9c1e0e638
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Provider Modules Route Execution Context Normalization

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, transfers, and plugins within provider integration packages.
- Shared compatibility shims and version-adaptation helper functions within provider namespaces.

### Rules

- **R-F6C7A852-001** SHOULD: Provider modules SHOULD route execution context normalization and runtime version detection through airflow.providers.common.compat.sdk.

### Verify

- Discover and run the repository static analysis suite to verify that all provider modules reference the compatibility module rather than direct internal runtime interfaces.
- Discover and run the project test execution suite across configured compatibility environments to validate module behavior.

**Accept when:**

- All provider modules import compatibility primitives through airflow.providers.common.compat.sdk without unmediated direct core runtime imports.
- Automated verification checks pass across all supported execution targets without import errors or compatibility warnings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and import inspection in the continuous integration pipeline.
- Verified by: Peer architectural review on all changes modifying provider integration boundaries.
- Violation handling: Static analysis failures block merging of code containing unmediated core runtime imports.
- Violation handling: Violations require refactoring to route compatibility operations through airflow.providers.common.compat.sdk.
- Exception process: Submit an architectural exception request documenting the specific runtime feature missing from the compatibility SDK.
- Exception process: Implement a temporary workaround bounded by an issue tracker reference until the shared compatibility module incorporates the capability.
</enforcement>
