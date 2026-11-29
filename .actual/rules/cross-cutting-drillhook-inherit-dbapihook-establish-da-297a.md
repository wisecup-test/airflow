---
version: 2
name: cross-cutting-drillhook-inherit-dbapihook-establish-da-297a
description: "sqlalchemy-drill Dialect Integration for DrillHook: Drillhook Inherit Dbapihook Establish Database Sessions"
metadata:
  actual:
    adr_id: 297abbf1-8c9e-4c6f-8d42-6b605a95a87e
    status: accepted
    candidate_group_id: f6bd60bd-87ec-47be-b681-fe3c09b5f3c5
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/**
---

# sqlalchemy-drill Dialect Integration for DrillHook: Drillhook Inherit Dbapihook Establish Database Sessions

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/**`.

These rules are ALWAYS ACTIVE for:
- Provider implementations integrating Apache Drill as an external data engine.
- Hook implementations extending DbApiHook for non-transactional analytical query engines.

### Rules

- **R-297ABBF1-001** MUST: DrillHook MUST inherit from DbApiHook and establish database sessions through sqlalchemy-drill dialect engines created via create_engine.

### Verify

- Discover and execute the repository unit test suite targeting the Apache Drill hook implementation to verify engine initialization and contract compatibility.
- Run the project static type analysis tool across provider packages to ensure method signature compliance and exception handling contracts are fulfilled.

**Accept when:**

- Unit tests confirm DrillHook establishes raw connections using sqlalchemy-drill engines and raises NotImplementedError for set_autocommit and insert_rows.
- Static type analysis passes without unresolved type errors across provider hook modules.
- Provider metadata registration successfully exposes connection types and hook bindings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing hook contract test cases.
- Verified by: Static analysis checks verifying interface compliance and type safety across provider packages.
- Verified by: Architectural and code reviews on pull requests modifying provider connection hooks.
- Violation handling: Pull requests failing contract compliance tests or static analysis will be blocked from merging.
- Violation handling: Uncontracted modifications to hook methods without explicit exception handling will require code remediation.
- Exception process: Any architectural deviation from DbApiHook contract patterns requires submission and review by provider integration maintainers.
</enforcement>
