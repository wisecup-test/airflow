---
version: 2
name: cross-cutting-developers-inspect-repository-lock-resol-30a3
description: "Standard Library os Module Usage: Developers Inspect Repository Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 30a3d021-45d3-4e47-ac16-236dedba0834
    status: accepted
    candidate_group_id: dd56fb19-3b13-4385-9ba6-8d603a7fa88b
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - docs/**
      - src/airflow/providers/alibaba/cloud/log/**
---

# Standard Library os Module Usage: Developers Inspect Repository Lock Resolution Artifact

Scope: applies to `providers/alibaba/docs/**`, `providers/alibaba/src/airflow/providers/alibaba/cloud/log/**`.

These rules are ALWAYS ACTIVE for:
- Modules performing host process environment queries or path operations
- Build configuration and cloud log handler components within provider packages

### Rules

- **R-30A3D021-001** MUST: Developers MUST inspect the repository lock or resolution artifact to verify active runtime environment compatibility and exact resolved dependencies before writing integration code.

### Verify

- Discover and execute the project static analysis suite to check for unauthorized external utility imports.
- Discover and execute the project test runner to validate that environment lookup and path handling tests pass.

**Accept when:**

- Static analysis verification passes without flagging disallowed external system utility dependencies.
- Automated unit and integration test suites pass across all supported runtime environments.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines
- Verified by: Peer code review for pull requests modifying environment access or filesystem interactions
- Violation handling: Static analysis failures block merging of pull requests introducing unauthorized dependencies.
- Violation handling: Code review comments require refactoring direct unvalidated environment access into designated adapters.
- Exception process: Exceptions must be submitted via architectural review request detailing why standard facilities are insufficient.
- Exception process: Approved exceptions must be documented in component-level architectural documentation with approved scope.
</enforcement>
