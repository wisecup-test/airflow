---
version: 2
name: cross-cutting-consuming-components-including-sensors-l-fb8f
description: "WebHDFSHook Public Contract Adoption for External HDFS Integration: Consuming Components Including Sensors Log Handlers"
metadata:
  actual:
    adr_id: fb8f9878-7c8b-4796-8e73-d373db7a5d26
    status: accepted
    candidate_group_id: 54281409-5f32-4fe0-8506-d929aeed92d8
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# WebHDFSHook Public Contract Adoption for External HDFS Integration: Consuming Components Including Sensors Log Handlers

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, log handlers, and asset resolvers interacting with remote HDFS clusters via WebHDFS REST endpoints.
- Connection lifecycle management, host health discovery, and client authentication within the distributed filesystem provider.

### Rules

- **R-FB8F9878-001** MUST: Consuming components including sensors, log handlers, and asset resolvers MUST invoke standardized hook contract methods such as check_for_path, load_file, read_file, or get_conn rather than establishing raw HTTP sessions.

### Verify

- Discover and execute the repository unit and contract test suite targeting public hook methods, namenode failover, and authentication client resolution.
- Discover and run repository static analysis and type checking to confirm that all external filesystem interactions route through WebHDFSHook.
- Discover and execute integration verification to test end-to-end sensor poke and remote log IO operations against mock or live WebHDFS endpoints.

**Accept when:**

- All unit and integration contract tests for hook client operations and namenode failover pass without errors.
- All consuming sensors and log handlers successfully communicate with external endpoints through the standardized hook contracts.
- Static analysis confirms no direct client imports or unhandled transport exceptions outside the designated hook boundary.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated contract and unit test suites verifying hook client instantiation, namenode discovery, and operation dispatch.
- Verified by: Static analysis checks ensuring no external client libraries are instantiated directly inside sensor or logging modules.
- Verified by: Mandatory code review verifying compliance with the public hook interface boundary.
- Violation handling: Pull requests introducing direct external client calls or bypassing hook encapsulation will be blocked during automated review.
- Violation handling: Discovered violations must be refactored to delegate remote filesystem operations to the standardized hook methods.
- Exception process: Exceptions require submission of an architectural rationale documenting why the standardized hook contract cannot satisfy operational requirements.
- Exception process: Approval must be granted by integration maintainers prior to merging any custom external transport logic.
</enforcement>
