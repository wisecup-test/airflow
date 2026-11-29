---
version: 2
name: cross-cutting-task-operators-sensor-user-interface-cb45
description: "Alibaba Cloud Provider Hook and Operator Abstraction Layer: Task Operators Sensor User Interface Link"
metadata:
  actual:
    adr_id: cb451c45-9d9d-44b3-933c-3d66ad618c20
    status: accepted
    candidate_group_id: e74e2dfa-6bd5-434a-a998-873e5d22c481
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Alibaba Cloud Provider Hook and Operator Abstraction Layer: Task Operators Sensor User Interface Link

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, hooks, and user interface link extensions within the Alibaba Cloud provider integration package.

### Rules

- **R-CB451C45-001** MUST: All task operators, sensor operators, and user interface link extensions integrating with Alibaba Cloud services MUST delegate remote API communications, authentication credential resolution, and client lifecycle management exclusively to dedicated hook implementations deriving from AlibabaBaseHook or BaseHook.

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
