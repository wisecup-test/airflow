---
version: 2
name: cross-cutting-consumers-discover-repository-dependency-d1bd
description: "WebHDFSHook Internal Client Boundary Encapsulation: Consumers Discover Repository Dependency Specifications Inspect"
metadata:
  actual:
    adr_id: d1bdf96b-233a-4582-ae00-92e1f7c0fb4e
    status: accepted
    candidate_group_id: f420195f-d8cd-4cc7-9039-6f280a91da1f
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# WebHDFSHook Internal Client Boundary Encapsulation: Consumers Discover Repository Dependency Specifications Inspect

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- Internal logging, task execution, and data movement components requiring interaction with WebHDFS endpoints.

### Rules

- **R-D1BDF96B-001** MUST: Consumers MUST discover repository dependency specifications, inspect resolved lock artifacts for external client libraries, and verify version-specific interface contracts before implementing storage integration points.

### Verify

- Discover and run the repository static analysis and linting suites to ensure no direct client imports exist outside the hook module.
- Discover and execute unit and integration test suites validating hook connection discovery and consumer I/O delegation.

**Accept when:**

- All consumer storage operations delegate directly to hook methods without instantiating external network sessions.
- Integration tests confirm failover and authentication negotiation succeed across configured endpoints.
- Static verification and test suites pass without violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks flagging unauthorized external client imports in consumer modules.
- Verified by: Peer code review during integration pipeline execution.
- Violation handling: Pull requests bypassing the hook boundary will fail code review and automated quality gate checks.
- Exception process: Exceptions require documented architectural approval and formal tracking in the project issue repository.
</enforcement>
