---
version: 2
name: cross-cutting-consumer-components-not-expose-leak-2a7b
description: "WebHDFSHook Internal Client Boundary Encapsulation: Consumer Components Not Expose Leak Low"
metadata:
  actual:
    adr_id: 2a7bd389-ba74-4a3e-907d-3310b898c08e
    status: accepted
    candidate_group_id: f420195f-d8cd-4cc7-9039-6f280a91da1f
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# WebHDFSHook Internal Client Boundary Encapsulation: Consumer Components Not Expose Leak Low

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- Internal logging, task execution, and data movement components requiring interaction with WebHDFS endpoints.

### Rules

- **R-2A7BD389-001** MUST_NOT: Consumer components MUST_NOT expose or leak low-level transport session instances or external client driver types beyond the internal hook boundary.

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
