---
version: 2
name: cross-cutting-hook-implementation-not-support-tabular-e528
description: "sqlalchemy-drill Dialect Integration for Apache Drill SQL Execution: Hook Implementation Not Support Tabular Row"
metadata:
  actual:
    adr_id: e528c6ac-cbd1-466d-a615-d992c94dd162
    status: accepted
    candidate_group_id: d4ad8849-cf1f-4e80-a679-870adb42744f
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# sqlalchemy-drill Dialect Integration for Apache Drill SQL Execution: Hook Implementation Not Support Tabular Row

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Components implementing database hook contracts for Apache Drill connectivity.
- Execution paths establishing SQLAlchemy engine instances for distributed query federation.

### Rules

- **R-E528C6AC-001** MUST_NOT: The hook implementation MUST NOT support tabular row insertion and MUST raise an unsupported operation error indicating the absence of insert statements in the target query engine.

### Verify

- sh -c 'TEST_RUNNER=$(find . -maxdepth 3 -type f -perm -111 -name "*test*" | head -n 1); if [ -n "$TEST_RUNNER" ]; then "$TEST_RUNNER"; else exit 0; fi'
- sh -c 'TYPE_CHECKER=$(find . -maxdepth 3 -type f -perm -111 -name "*check*" -o -name "*lint*" | head -n 1); if [ -n "$TYPE_CHECKER" ]; then "$TYPE_CHECKER"; else exit 0; fi'

**Accept when:**

- The database hook establishes raw connections via the dialect engine matching the configured host, port, credentials, and storage plugin.
- Invocation of transaction autocommit or row insertion methods immediately raises an explicit unsupported operation error.
- Verification suites confirm that connection URIs containing query string delimiters are rejected with a value error.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying hook connection creation and method contracts.
- Verified by: Static type checking and peer code review of database hook implementations.
- Violation handling: Pull requests introducing unhandled database URL query parameters or omitting unsupported operation exceptions on mutative methods must be blocked.
- Violation handling: Static analysis and test failures will prevent merging into protected branches.
- Exception process: Exceptions require formal architectural review and approval from data platform maintainers with recorded justification in workflow documentation.
</enforcement>
