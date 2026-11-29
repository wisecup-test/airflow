---
version: 2
name: cross-cutting-consumers-discover-project-dependency-ma-730e
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Consumers Discover Project Dependency Manifest Resolved"
metadata:
  actual:
    adr_id: 730ee1e2-f007-49d7-9d55-3224f86ab154
    status: accepted
    candidate_group_id: 2aca5fa1-ce79-4254-89b0-c8d9c1e0e638
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Consumers Discover Project Dependency Manifest Resolved

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, transfers, and plugins within provider integration packages.
- Shared compatibility shims and version-adaptation helper functions within provider namespaces.

### Rules

- **R-730EE1E2-001** MUST: Consumers MUST discover the project dependency manifest and resolved lock artifact to verify the authoritative version of all external and shared libraries before implementing provider integrations.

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
