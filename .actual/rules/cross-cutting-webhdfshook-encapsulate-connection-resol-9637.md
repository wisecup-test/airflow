---
version: 2
name: cross-cutting-webhdfshook-encapsulate-connection-resol-9637
description: "WebHDFSHook Internal Client Boundary Encapsulation: Webhdfshook Encapsulate Connection Resolution Endpoint Availability"
metadata:
  actual:
    adr_id: 96372015-0b6a-4d88-b6f1-6188f3bae934
    status: accepted
    candidate_group_id: f420195f-d8cd-4cc7-9039-6f280a91da1f
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# WebHDFSHook Internal Client Boundary Encapsulation: Webhdfshook Encapsulate Connection Resolution Endpoint Availability

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- Internal logging, task execution, and data movement components requiring interaction with WebHDFS endpoints.

### Rules

- **R-96372015-001** MUST: WebHDFSHook MUST encapsulate connection resolution, endpoint availability probing across configured host addresses, and authentication credential binding within internal factory methods.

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
