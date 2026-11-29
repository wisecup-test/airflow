---
version: 2
name: cross-cutting-when-job-tracking-activated-operator-dbe0
description: "kylinpy Client Abstraction with Asynchronous Polling in KylinCubeOperator: When Job Tracking Activated Operator Extract"
metadata:
  actual:
    adr_id: dbe01b27-275e-44d5-9c9b-913618eb5ee5
    status: accepted
    candidate_group_id: 20437e6e-d6a2-401f-ac67-c1ef40f8596e
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - src/airflow/providers/apache/kylin/operators/**
---

# kylinpy Client Abstraction with Asynchronous Polling in KylinCubeOperator: When Job Tracking Activated Operator Extract

Scope: applies to `providers/apache/kylin/src/airflow/providers/apache/kylin/operators/**`.

These rules are ALWAYS ACTIVE for:
- Execution of Apache Kylin cube maintenance and build operations within task operators
- Asynchronous external client polling for long-running analytical jobs

### Rules

- **R-DBE01B27-001** MUST: When job tracking is activated, the operator MUST extract the unique job identifier from the client response and continuously poll job status until reaching a terminal completion state or exceeding the configured timeout.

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
