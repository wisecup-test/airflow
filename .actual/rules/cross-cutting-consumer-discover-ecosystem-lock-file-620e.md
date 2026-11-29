---
version: 2
name: cross-cutting-consumer-discover-ecosystem-lock-file-620e
description: "Apache Livy Integration Boundary via Dedicated Hook and Operator Abstractions: Consumer Discover Ecosystem Lock File Verify"
metadata:
  actual:
    adr_id: 620ee7ed-fa02-4f6a-bb95-48dd55ffb0c8
    status: accepted
    candidate_group_id: 3733d101-4973-4bfc-bce4-eb0c322ac0b1
    evidence:
      source: deep
  scope:
    root: providers/apache/livy
    paths:
      - src/airflow/providers/apache/livy/**
---

# Apache Livy Integration Boundary via Dedicated Hook and Operator Abstractions: Consumer Discover Ecosystem Lock File Verify

Scope: applies to `providers/apache/livy/src/airflow/providers/apache/livy/**`.

These rules are ALWAYS ACTIVE for:
- Internal API boundaries coordinating execution with external Apache Livy batch REST services.
- Workflow execution operators and hooks managing external job submission, lifecycle tracking, log aggregation, and cancellation.

### Rules

- **R-620EE7ED-001** MUST: The consumer MUST discover the ecosystem lock file and verify the exact resolved version of all external client and workflow dependencies before implementing or modifying integration boundaries.

### Verify

- test -d "$(git rev-parse --show-toplevel)" && echo "Repository root verified; execute discovered project test runner targeting internal hook and operator suites"
- echo "Execute project static analysis and type validation tools against provider boundary modules"

**Accept when:**

- All unit and integration tests for the hook and operator boundary pass successfully with zero network leaks in mock suites.
- Static type analysis and linting checks for internal API contract adherence complete with zero diagnostics.
- Batch lifecycle operations including submission, state polling, deferral resumption, and termination cleanup successfully handle external service responses.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites enforcing unit and integration contracts.
- Verified by: Static analysis and architectural boundary verification checks during code review.
- Violation handling: Pull requests bypassing hook boundaries or making direct external network calls from operators are blocked from merging.
- Violation handling: Violations identified in existing modules must be refactored into compliant hook and operator separation.
- Exception process: Exceptions require documented justification detailing technical constraints and approval from the integration architecture review board.
</enforcement>
