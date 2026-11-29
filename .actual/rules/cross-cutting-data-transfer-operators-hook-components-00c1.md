---
version: 2
name: cross-cutting-data-transfer-operators-hook-components-00c1
description: "csv Module Adoption for Delimited Intermediate Data Staging: Data Transfer Operators Hook Components That"
metadata:
  actual:
    adr_id: 00c1d313-d173-49b7-b447-8df9a1a43292
    status: accepted
    candidate_group_id: b6679013-e555-476f-ae92-6149a770b974
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# csv Module Adoption for Delimited Intermediate Data Staging: Data Transfer Operators Hook Components That

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Data transfer operators that extract records from relational databases and stage them as delimited files for table ingestion.
- Client hook methods that serialize dataframes or cursor results to intermediate storage for bulk file ingestion.

### Rules

- **R-00C1D313-001** MUST: Data transfer operators and hook components that stage structured tabular records to intermediate storage before bulk loading MUST use the standard csv module rather than custom string concatenation or manual formatting.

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
