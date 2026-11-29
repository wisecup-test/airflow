---
version: 2
name: cross-cutting-get-conn-method-return-raw-1ec7
description: "Apache Drill Integration via SQLAlchemy-Drill Dialect: Get Conn Method Return Raw Connection"
metadata:
  actual:
    adr_id: 1ec7ce36-ae32-482b-8ab7-fe59c9b7b5ba
    status: accepted
    candidate_group_id: e2d14d2c-0f5d-45d4-bdf8-32c9e5e998d0
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# Apache Drill Integration via SQLAlchemy-Drill Dialect: Get Conn Method Return Raw Connection

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Internal database hook implementations bridging Apache Drill connectivity
- SQLAlchemy engine and raw connection lifecycle management within query hooks

### Rules

- **R-1EC7CE36-001** MUST: The get_conn method MUST return a raw connection obtained from the SQLAlchemy engine instance.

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
