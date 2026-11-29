---
version: 2
name: cross-cutting-delegate-interactions-apache-hive-throug-5fe3
description: "Apache Hive Provider Hook and Operator Abstraction Architecture: Delegate Interactions Apache Hive Through Dedicated"
metadata:
  actual:
    adr_id: 5fe39273-70be-47e5-a1b5-b386f2822dac
    status: accepted
    candidate_group_id: 79739e37-7c09-4235-854d-30c21dc8c405
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Apache Hive Provider Hook and Operator Abstraction Architecture: Delegate Interactions Apache Hive Through Dedicated

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Operators, sensors, and transfer modules coordinating execution or data movement with Apache Hive.
- Components managing Hive partition polling, HQL query dispatch, and table statistics collection.

### Rules

- **R-5FE39273-001** MUST: MUST delegate all interactions with Apache Hive through dedicated Hive hook abstractions rather than embedding client connection management, CLI invocations, or Thrift protocols directly inside task execution bodies.

### Verify

- Discover and execute the project test runner targeted at the Hive provider integration test suite.
- Discover the static analysis and linting script in the repository to verify compliance with hook abstraction rules.

**Accept when:**

- All provider sensor and operator tests pass using mock or live hook connections without direct socket or driver instantiations in operator classes.
- Static verification scripts confirm that all external client communication is mediated through hook abstractions.
- Transfer operations clean up temporary staging buffers upon task completion or failure.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing mock and integration checks against provider operators and hooks.
- Verified by: Static analysis rules verifying separation between operator logic and protocol client instantiation.
- Verified by: Peer code review across all provider module pull requests.
- Violation handling: Pull requests introducing direct connection or driver management within operators will be blocked in CI.
- Violation handling: Violations identified in existing code will be tracked as technical debt and refactored into dedicated hooks.
- Exception process: Submit an architectural deviation request outlining why existing hook abstractions or staging mechanisms cannot support the workload.
- Exception process: Obtain approval from the data platform architecture lead before introducing custom client handling.
</enforcement>
