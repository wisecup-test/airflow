---
version: 2
name: cross-cutting-set-autocommit-method-drillhook-raise-3041
description: "Apache Drill Integration via SQLAlchemy-Drill Dialect: Set Autocommit Method Drillhook Raise Notimplementederror"
metadata:
  actual:
    adr_id: 304153a5-2783-4c5e-8143-ded8e1a82115
    status: accepted
    candidate_group_id: e2d14d2c-0f5d-45d4-bdf8-32c9e5e998d0
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# Apache Drill Integration via SQLAlchemy-Drill Dialect: Set Autocommit Method Drillhook Raise Notimplementederror

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Internal database hook implementations bridging Apache Drill connectivity
- SQLAlchemy engine and raw connection lifecycle management within query hooks

### Rules

- **R-304153A5-001** MUST: The set_autocommit method in DrillHook MUST raise NotImplementedError to explicitly prohibit transaction state modifications on Apache Drill connections.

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
