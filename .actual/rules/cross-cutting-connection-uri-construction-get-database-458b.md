---
version: 2
name: cross-cutting-connection-uri-construction-get-database-458b
description: "Apache Drill Integration via SQLAlchemy-Drill Dialect: Connection Uri Construction Get Database Url"
metadata:
  actual:
    adr_id: 458b4fb6-80fa-4bf1-8498-92e6250b5994
    status: accepted
    candidate_group_id: e2d14d2c-0f5d-45d4-bdf8-32c9e5e998d0
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# Apache Drill Integration via SQLAlchemy-Drill Dialect: Connection Uri Construction Get Database Url

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Internal database hook implementations bridging Apache Drill connectivity
- SQLAlchemy engine and raw connection lifecycle management within query hooks

### Rules

- **R-458B4FB6-001** MUST: Connection URI construction in get_uri and database URL resolution in get_conn MUST extract the dialect driver and storage plugin configurations from connection metadata extras, defaulting to dialect driver drill+sadrill and storage plugin dfs when omitted.

### Verify

- Discover and run the project static type analysis suite to ensure contract compliance.
- Discover and execute unit tests targeting hook connection generation and exception propagation.

**Accept when:**

- Static type analysis passes without unresolved type contract violations.
- Unit tests verify that get_conn returns an engine connection and mutative methods raise NotImplementedError.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running test suites and static analysis
- Verified by: Peer code review verification during pull request evaluations
- Violation handling: Pull requests introducing unhandled base class method violations or missing dialect validations will be blocked from merging until corrected.
- Exception process: Exceptions must be submitted via architectural review with documented rationale for custom query engine hook contracts.
</enforcement>
