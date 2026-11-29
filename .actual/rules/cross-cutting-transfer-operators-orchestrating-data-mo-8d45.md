---
version: 2
name: cross-cutting-transfer-operators-orchestrating-data-mo-8d45
description: "tempfile Module for Intermediary Data Staging in Cross-System Transfer Operators: Transfer Operators Orchestrating Data Movement Between"
metadata:
  actual:
    adr_id: 8d457e8d-766e-4e9c-826e-5716190888e2
    status: accepted
    candidate_group_id: c9545458-0208-46cc-8b94-6998dd3a8e8e
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/transfers/**
---

# tempfile Module for Intermediary Data Staging in Cross-System Transfer Operators: Transfer Operators Orchestrating Data Movement Between

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/transfers/**`.

These rules are ALWAYS ACTIVE for:
- Data transfer operators that extract data from a source datastore and load it into an external target datastore
- Operators interacting with bulk loading utilities requiring local filesystem file paths

### Rules

- **R-8D457E8D-001** MUST: Transfer operators orchestrating data movement between external systems MUST use the tempfile module to create ephemeral disk-backed staging files or directories rather than retaining entire query payloads in process memory.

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
