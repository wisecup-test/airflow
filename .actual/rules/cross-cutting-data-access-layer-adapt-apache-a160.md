---
version: 2
name: cross-cutting-data-access-layer-adapt-apache-a160
description: "Apache Drill Integration via DbApiHook and SQLAlchemy Dialect: Data Access Layer Adapt Apache Drill"
metadata:
  actual:
    adr_id: a160c897-0ce8-483c-92f0-f47ffceeaa2f
    status: accepted
    candidate_group_id: d3adfcab-a4f0-4bac-8d43-93f5fb3e2fae
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# Apache Drill Integration via DbApiHook and SQLAlchemy Dialect: Data Access Layer Adapt Apache Drill

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Data access integrations connecting workflow pipelines to Apache Drill query clusters.
- Hook implementations extending relational database interfaces for schema-agnostic query engines.

### Rules

- **R-A160C897-001** MUST: The data access layer MUST adapt Apache Drill connectivity through DbApiHook by instantiating SQLAlchemy engine raw connections configured with dialect driver and storage plugin connection parameters.

### Verify

- Discover the project test runner through the build manifest and execute test suites targeting the database hook implementations.
- Discover the static type checker configuration and execute verification across the data access provider modules.

**Accept when:**

- Connection acquisition instantiates the engine using configured dialect driver and storage plugin parameters and returns a raw connection.
- Calling set_autocommit raises NotImplementedError with an explanatory message confirming transactions are unsupported.
- Calling insert_rows raises NotImplementedError with an explanatory message confirming insert statements are unsupported.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit test execution in continuous integration verifying connection instantiation and explicit exception raising.
- Verified by: Static type analysis and linting checks run during merge validation.
- Verified by: Architecture and code review validating adherence to read-only constraints on query engine hooks.
- Violation handling: Pull requests attempting to stub unsupported mutations with silent success or bypassing URL validation must be blocked until compliant.
- Violation handling: Static analysis and test failures in continuous integration block deployment.
- Exception process: Architectural exceptions must be submitted through an architecture review proposal detailing technical justification and approved by the data platform lead.
</enforcement>
