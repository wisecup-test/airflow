---
version: 2
name: cross-cutting-data-transfer-pipelines-stream-rows-7bd8
description: "csv Module Adoption for Delimited Intermediate Data Staging: Data Transfer Pipelines Stream Rows Directly"
metadata:
  actual:
    adr_id: 7bd8249f-97d0-457c-9d90-14362db15b54
    status: accepted
    candidate_group_id: b6679013-e555-476f-ae92-6149a770b974
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# csv Module Adoption for Delimited Intermediate Data Staging: Data Transfer Pipelines Stream Rows Directly

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Data transfer operators that extract records from relational databases and stage them as delimited files for table ingestion.
- Client hook methods that serialize dataframes or cursor results to intermediate storage for bulk file ingestion.

### Rules

- **R-7BD8249F-001** MUST: Data transfer pipelines MUST stream rows directly from database cursors or record iterators into the csv writer rather than loading complete record batches into unmanaged in-memory strings.

### Verify

- Discover the repository test runner and execute operator and hook test suites verifying CSV generation and bulk loading workflows.
- Discover and run static analysis tools to verify compliance with core module usage and proper exception handling.

**Accept when:**

- All data transfer and client hook test suites execute successfully with zero failures.
- Intermediate temporary files are properly written with correct delimiter formatting and cleaned up after execution.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test pipelines verifying transfer execution.
- Verified by: Peer code review for all new transfer operator implementations.
- Violation handling: Pull requests implementing manual string joining or unapproved third-party serializers are blocked at code review.
- Violation handling: Continuous integration test failures trigger review and correction before merging.
- Exception process: Submit an architectural review request with benchmark data demonstrating why standard CSV staging is insufficient.
- Exception process: Obtain sign-off from the technical steering committee prior to implementing alternate staging mechanisms.
</enforcement>
