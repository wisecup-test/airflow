---
version: 2
name: cross-cutting-operators-not-persist-temporary-transfer-2a3f
description: "tempfile Module for Intermediary Data Staging in Cross-System Transfer Operators: Operators Not Persist Temporary Transfer Files"
metadata:
  actual:
    adr_id: 2a3fc3cc-5041-4032-b2a4-c3ac200e10e9
    status: accepted
    candidate_group_id: c9545458-0208-46cc-8b94-6998dd3a8e8e
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/transfers/**
---

# tempfile Module for Intermediary Data Staging in Cross-System Transfer Operators: Operators Not Persist Temporary Transfer Files

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/transfers/**`.

These rules are ALWAYS ACTIVE for:
- Data transfer operators that extract data from a source datastore and load it into an external target datastore
- Operators interacting with bulk loading utilities requiring local filesystem file paths

### Rules

- **R-2A3FC3CC-001** MUST_NOT: Operators MUST_NOT persist temporary transfer files in arbitrary non-standard filesystem paths outside the managed tempfile allocation mechanisms.

### Verify

- Discover and run the repository test runner targeting data transfer operator test suites.
- Discover and execute the repository static analysis and linting checks across operator implementations.

**Accept when:**

- All data transfer operator test suites pass without memory allocation errors or orphaned temporary files
- Static analysis validates that all temporary file creations are enclosed within context managers

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites in continuous integration validating operator execution
- Verified by: Static analysis linters checking context manager compliance for temporary resource allocation
- Verified by: Peer code review for new and modified transfer operators
- Violation handling: Pull requests lacking context-managed temporary file allocation or exhibiting unbounded in-memory accumulation will be blocked during review and automated verification
- Exception process: Exceptions require documented justification proving payload size is bounded and formal architectural review approval
</enforcement>
