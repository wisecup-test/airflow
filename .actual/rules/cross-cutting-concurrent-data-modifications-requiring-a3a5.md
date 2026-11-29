---
version: 2
name: cross-cutting-concurrent-data-modifications-requiring-a3a5
description: "SQLAlchemy Object-Relational Mapping Adoption: Concurrent Data Modifications Requiring Transactional Isolation"
metadata:
  actual:
    adr_id: a3a5d209-2634-4b20-9b4e-280d8e72ebdc
    status: accepted
    candidate_group_id: d3f7b496-8afc-44f3-8964-0f6bd32d2727
    evidence:
      source: deep
  scope:
    root: airflow-core
    paths:
      - src/airflow/**
---

# SQLAlchemy Object-Relational Mapping Adoption: Concurrent Data Modifications Requiring Transactional Isolation

Scope: applies to `airflow-core/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- All domain entities, schema migrations, and persistence layer abstractions interacting with relational databases.
- Command-line operations and API endpoints that query, insert, update, or delete relational database entities.

### Rules

- **R-A3A5D209-001** MUST: Concurrent data modifications requiring transactional isolation MUST apply with_for_update or row-level locking parameters on SQLAlchemy query constructs within an active session.

### Verify

- Discover the project test runner configuration and execute the persistence and integration test suites.
- Discover the repository static type checker configuration and run type analysis across all persistence and data access modules.
- Discover the database migration execution script and validate that schema definitions match migration revisions.

**Accept when:**

- All persistence models and query operations pass automated integration tests across supported database configurations.
- Static type analysis completes without errors across all declarative model definitions and statement executions.
- Database migration validation confirms complete parity between declarative models and database schema revisions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated testing pipelines verifying persistence operations and database migrations.
- Verified by: Static analysis tools validating declarative model type annotations and query construct usage.
- Verified by: Peer code reviews evaluating schema changes and query efficiency.
- Violation handling: Pipeline check failures blocking pull requests that introduce raw SQL queries or malformed declarative mappings.
- Violation handling: Mandatory refactoring of non-compliant data access logic before merging into main branches.
- Exception process: Formal review and approval by technical leads for specialized queries that cannot be represented using standard ORM constructs.
- Exception process: Documentation of rationale and isolation of custom database logic behind dedicated interfaces.
</enforcement>
