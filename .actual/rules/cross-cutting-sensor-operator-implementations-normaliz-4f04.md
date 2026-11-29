---
version: 2
name: cross-cutting-sensor-operator-implementations-normaliz-4f04
description: "OSSHook Client Adapter for Alibaba Cloud OSS Integration: Sensor Operator Implementations Normalize Object Identification"
metadata:
  actual:
    adr_id: 4f04badb-5db3-40b7-aa7e-6e2d5a2df625
    status: accepted
    candidate_group_id: 70979661-c92a-41e5-94b1-3c2416aaa175
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# OSSHook Client Adapter for Alibaba Cloud OSS Integration: Sensor Operator Implementations Normalize Object Identification

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All sensor operators, hooks, and tasks within the Alibaba Cloud provider package that communicate with Alibaba Cloud OSS
- Components performing storage state validation, object polling, or bucket key resolution

### Rules

- **R-4F04BADB-001** MUST: Sensor and operator implementations MUST normalize object identification arguments by accepting either a complete URI scheme or separate bucket and key identifiers, and MUST validate mutual exclusivity between full resource URIs and distinct bucket parameters before invoking OSSHook.

### Verify

- Discover and run the project's static analysis test suite covering provider modules to ensure type annotations and parameter contracts conform to specifications
- Execute the project's unit test runner targeting cloud storage sensor and hook suites to verify parameter normalization and deprecation warning emission
- Run the project's integration test suite to validate hook connection resolution and remote key existence evaluation against test endpoints

**Accept when:**

- Sensor execution verifies key presence using the cached hook without throwing parameter validation errors
- Deprecation warnings are emitted when legacy hook getter methods are invoked
- All unit and static analysis tests for cloud storage providers pass with zero failures

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test pipelines verifying provider test suites
- Verified by: Architectural and peer code review inspecting operator inheritance and hook usage patterns
- Violation handling: Pull requests containing direct external client calls or deprecated hook accessors are blocked pending remediation
- Violation handling: Static analysis violations cause continuous integration build failure
- Exception process: Exceptions must be submitted via architectural review with documented justification for custom client initialization
</enforcement>
