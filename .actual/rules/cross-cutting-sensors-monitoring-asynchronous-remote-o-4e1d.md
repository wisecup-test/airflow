---
version: 2
name: cross-cutting-sensors-monitoring-asynchronous-remote-o-4e1d
description: "AlibabaBaseHook Integration Contract Architecture: Sensors Monitoring Asynchronous Remote Operations Evaluate"
metadata:
  actual:
    adr_id: 4e1d3760-5b55-45c0-97f0-1e47290b676b
    status: accepted
    candidate_group_id: c3802e8f-7b68-4798-b1e4-6ea4907cdbb7
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/**
---

# AlibabaBaseHook Integration Contract Architecture: Sensors Monitoring Asynchronous Remote Operations Evaluate

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/**`.

These rules are ALWAYS ACTIVE for:
- All hooks, operators, sensors, and remote log handlers integrating with external Alibaba Cloud services.
- Credential extraction, connection form definitions, and client instantiation within the cloud provider package.

### Rules

- **R-4E1D3760-001** MUST: Sensors monitoring asynchronous remote operations MUST evaluate execution status against explicit terminal state sets defined on the hook.

### Verify

- Discover and run the project static analysis checks to verify hook inheritance and method signatures across the provider package.
- Discover and execute the provider test runner to validate connection extraction, credential parsing, and operator lifecycle methods.

**Accept when:**

- The external cloud service hook and operator modules pass all unit and integration test suites discovered in the repository.
- All cloud service client interactions are encapsulated within hook classes inheriting the connection and credential contract.
- Operator on_kill implementations successfully trigger remote cancellation via the corresponding hook methods.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis verifying hook inheritance and credential extraction method contracts.
- Verified by: Integration test suites exercising hook authentication, client instantiation, and operator execution workflows.
- Verified by: Code review by provider maintainers before merging new cloud service integrations.
- Violation handling: Pull requests introducing direct external SDK calls inside operators or sensors will fail continuous integration checks.
- Violation handling: Modules failing to derive credentials from connection configurations will be rejected during review.
- Exception process: Submit an architectural exception request detailing why the external cloud service cannot integrate via the base hook connection contract.
- Exception process: Obtain approval from the integration architecture team and document alternative security controls in the module documentation.
</enforcement>
