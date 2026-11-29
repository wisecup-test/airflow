---
version: 2
name: cross-cutting-before-integrating-invoking-versioned-ex-2e9b
description: "OSSHook Client Adapter for Alibaba Cloud OSS Integration: Before Integrating Invoking Versioned External Dependencies"
metadata:
  actual:
    adr_id: 2e9bc8f5-2347-42c6-946c-1a48b5c88615
    status: accepted
    candidate_group_id: 70979661-c92a-41e5-94b1-3c2416aaa175
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# OSSHook Client Adapter for Alibaba Cloud OSS Integration: Before Integrating Invoking Versioned External Dependencies

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All sensor operators, hooks, and tasks within the Alibaba Cloud provider package that communicate with Alibaba Cloud OSS
- Components performing storage state validation, object polling, or bucket key resolution

### Rules

- **R-2E9BC8F5-001** MUST: Before integrating or invoking versioned external dependencies associated with OSSHook, developers MUST locate the dependency manifest, inspect the authoritative lock artifact, and verify API compatibility against the resolved version documentation.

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
