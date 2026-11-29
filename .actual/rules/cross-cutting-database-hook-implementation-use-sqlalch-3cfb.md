---
version: 2
name: cross-cutting-database-hook-implementation-use-sqlalch-3cfb
description: "SQLAlchemy Engine Connection Management for DrillHook: Database Hook Implementation Use Sqlalchemy Create"
metadata:
  actual:
    adr_id: 3cfb3041-ece8-472f-980a-2cf796833b94
    status: accepted
    candidate_group_id: 9af64b92-6417-458a-8044-322fd3b851dc
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# SQLAlchemy Engine Connection Management for DrillHook: Database Hook Implementation Use Sqlalchemy Create

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Database hook implementations connecting to external distributed SQL engines via SQLAlchemy dialect drivers.
- Components subclassing DbApiHook that interface with query engines lacking native transaction or mutation semantics.

### Rules

- **R-3CFB3041-001** MUST: The database hook implementation MUST use the SQLAlchemy create_engine factory to establish database connections from parsed connection metadata and return raw connections via engine.raw_connection() for database operations.

### Verify

- Discover and run the project test runner configured in repository manifests to execute the database hook unit test suite.
- Discover and run the project type checking and static analysis utilities configured in repository manifests to verify method signature compatibility.

**Accept when:**

- All unit tests verifying connection string construction, engine creation, raw connection retrieval, and exception handling pass without error.
- Static type analysis confirms that hook method signatures adhere to the base interface contracts without unhandled type mismatches.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit test execution validating connection URL synthesis and exception raising for unsupported methods.
- Verified by: Static type analysis and linting checks executed across all hook implementations.
- Verified by: Peer code review for any modifications to database hook interfaces and connection handling.
- Violation handling: Pull requests introducing silent failure modes or unvalidated connection URLs must be blocked during code review.
- Violation handling: Test failures in hook contract verification must fail continuous integration pipelines.
- Exception process: Proposed exceptions must be submitted via architectural change request detailing why alternate connection patterns or stubbing behaviors are required.
- Exception process: Approval from database integration maintainers is mandatory before merging any deviation from base hook contracts.
</enforcement>
