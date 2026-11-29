---
version: 2
name: cross-cutting-job-polling-use-monotonic-clock-d780
description: "kylinpy Client Abstraction with Asynchronous Polling in KylinCubeOperator: Job Polling Use Monotonic Clock Intervals"
metadata:
  actual:
    adr_id: d780b791-cf4a-4be2-8b9f-3084a53ab1d9
    status: accepted
    candidate_group_id: 20437e6e-d6a2-401f-ac67-c1ef40f8596e
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - src/airflow/providers/apache/kylin/operators/**
---

# kylinpy Client Abstraction with Asynchronous Polling in KylinCubeOperator: Job Polling Use Monotonic Clock Intervals

Scope: applies to `providers/apache/kylin/src/airflow/providers/apache/kylin/operators/**`.

These rules are ALWAYS ACTIVE for:
- Execution of Apache Kylin cube maintenance and build operations within task operators
- Asynchronous external client polling for long-running analytical jobs

### Rules

- **R-D780B791-001** SHOULD: Job polling SHOULD use monotonic clock intervals to prevent drift and ensure accurate timeout enforcement across long-running synchronization cycles.

### Verify

- Discover the project test runner and execute unit tests targeting external client operator contracts
- Discover the project static type checker and run type verification on operator parameter definitions
- Discover the project linter and execute style and convention checks against provider operators

**Accept when:**

- All unit tests exercising operator command validation and mock job polling complete with zero failures
- Static analysis validates interface compliance without typing or signature errors

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying operator execution paths against mocked client interfaces
- Verified by: Peer code review auditing external client boundaries and timeout handling
- Violation handling: Pull requests omitting client response validation or asynchronous timeout bounds must be rejected
- Violation handling: Direct unabstracted HTTP calls bypassing provider hooks are flagged for remediation
- Exception process: Exceptions require documented architecture review and formal sign-off from platform engineering leads
</enforcement>
