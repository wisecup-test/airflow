---
version: 2
name: cross-cutting-before-implementing-components-that-depe-8a96
description: "csv Module Adoption for Delimited Intermediate Data Staging: Before Implementing Components That Depend External"
metadata:
  actual:
    adr_id: 8a968155-67dd-4dd5-869e-83b25d14b1c0
    status: accepted
    candidate_group_id: b6679013-e555-476f-ae92-6149a770b974
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# csv Module Adoption for Delimited Intermediate Data Staging: Before Implementing Components That Depend External

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Data transfer operators that extract records from relational databases and stage them as delimited files for table ingestion.
- Client hook methods that serialize dataframes or cursor results to intermediate storage for bulk file ingestion.

### Rules

- **R-8A968155-001** MUST: Before implementing components that depend on external libraries or runtime specifications, consumers MUST discover the project dependency manifests and lock artifacts to resolve exact dependency versions and verify API compatibility against official documentation.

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
