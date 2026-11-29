---
version: 2
name: cross-cutting-hook-implementations-encapsulate-credent-d254
description: "Alibaba Cloud Provider Hook and Operator Abstraction Layer: Hook Implementations Encapsulate Credential Extraction Default"
metadata:
  actual:
    adr_id: d254f325-e82d-42af-8c13-40aa6d7ea5be
    status: accepted
    candidate_group_id: e74e2dfa-6bd5-434a-a998-873e5d22c481
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Alibaba Cloud Provider Hook and Operator Abstraction Layer: Hook Implementations Encapsulate Credential Extraction Default

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, hooks, and user interface link extensions within the Alibaba Cloud provider integration package.

### Rules

- **R-D254F325-001** MUST: Hook implementations MUST encapsulate credential extraction, default region fallbacks, and connection extra JSON parsing, raising explicit configuration exceptions when mandatory authentication parameters are absent.

### Verify

- Discover and execute the repository test runner targeting the provider hook and operator test suites to validate client encapsulation and credential parsing.
- Discover and execute the repository static analysis and type checking suite against the provider package to verify contract adherence between hooks, operators, and sensors.
- Discover and execute the repository linting and code style inspection suite to ensure provider classes conform to architectural boundary conventions.

**Accept when:**

- All provider unit and integration test suites pass without errors or unauthorized direct client instantiations.
- Static type analysis confirms that all operators and sensors interface with external services exclusively through typed hook properties.
- Task cancellation handlers successfully invoke hook-level termination methods during simulated task abort scenarios.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating task hook delegation and mock-based client interaction contracts.
- Verified by: Static analysis rules prohibiting direct external cloud client imports within operator and sensor modules.
- Verified by: Peer code review verification during provider integration pull requests.
- Violation handling: Pull requests containing direct SDK client instantiations or unabstracted connection parsing will be blocked by automated checks.
- Violation handling: Existing violations identified during auditing must be refactored into the corresponding hook interface before release cut.
- Exception process: Proposals to bypass hook abstractions must be submitted via an architecture review issue detailing unique runtime constraints.
- Exception process: Temporary exemptions require sign-off from the provider maintainers and must be tracked with a remediation milestone.
</enforcement>
