---
version: 2
name: cross-cutting-execution-operator-support-dual-monitori-4980
description: "Apache Livy Integration Boundary via Dedicated Hook and Operator Abstractions: Execution Operator Support Dual Monitoring Paths"
metadata:
  actual:
    adr_id: 4980bd0c-45b6-4f58-9fb9-4c635f0fcc05
    status: accepted
    candidate_group_id: 3733d101-4973-4bfc-bce4-eb0c322ac0b1
    evidence:
      source: deep
  scope:
    root: providers/apache/livy
    paths:
      - src/airflow/providers/apache/livy/**
---

# Apache Livy Integration Boundary via Dedicated Hook and Operator Abstractions: Execution Operator Support Dual Monitoring Paths

Scope: applies to `providers/apache/livy/src/airflow/providers/apache/livy/**`.

These rules are ALWAYS ACTIVE for:
- Internal API boundaries coordinating execution with external Apache Livy batch REST services.
- Workflow execution operators and hooks managing external job submission, lifecycle tracking, log aggregation, and cancellation.

### Rules

- **R-4980BD0C-001** SHOULD: The execution operator SHOULD support dual monitoring execution paths, providing synchronous termination polling alongside asynchronous deferrable trigger execution based on configured deferral preferences.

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
