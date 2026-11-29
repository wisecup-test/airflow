---
version: 2
name: cross-cutting-operators-sensors-instantiate-retrieve-u-bc4e
description: "Public Cloud Service Integration Protocol via Hook-Operator-Sensor Architecture: Operators Sensors Instantiate Retrieve Underlying Service"
metadata:
  actual:
    adr_id: bc4e9a92-bfc6-479b-b9a9-0b4e5fcf3dc0
    status: accepted
    candidate_group_id: 19b262ed-50d2-4ab1-ace8-e422f6c7a877
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/**
---

# Public Cloud Service Integration Protocol via Hook-Operator-Sensor Architecture: Operators Sensors Instantiate Retrieve Underlying Service

Scope: applies to `providers/alibaba/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- All integration modules, operators, sensors, and log handlers interfacing with public cloud service APIs.

### Rules

- **R-BC4E9A92-001** MUST: Operators and Sensors MUST instantiate or retrieve underlying service Hooks lazily through cached properties rather than initializing external SDK clients during task construction.

### Verify

- Discover the project verification script from the repository manifest and execute static analysis to verify that operators and sensors delegate cloud client calls to hook abstractions.
- Discover and run the project test execution command to validate that hook credential resolution and operator cancellation handlers pass integration tests.

**Accept when:**

- Static analysis confirms that no operator or sensor directly instantiates external cloud SDK clients or parses connection credentials outside of dedicated hook classes.
- All operator execution, cancellation, and sensor polling workflows successfully interact with external cloud service APIs exclusively through verified hook protocol interfaces.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks enforcing architectural layer boundaries between orchestration tasks and external client SDKs.
- Verified by: Peer review verification of newly introduced operators, sensors, and hook protocols during code integration.
- Violation handling: Pull requests containing direct SDK client calls or raw connection credential parsing within operators or sensors will be blocked until refactored into appropriate hook abstractions.
- Exception process: Exceptions must be requested via architectural review with documented justification demonstrating why client encapsulation in a hook is impractical.
</enforcement>
