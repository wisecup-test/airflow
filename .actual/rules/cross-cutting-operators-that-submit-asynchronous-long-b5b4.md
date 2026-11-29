---
version: 2
name: cross-cutting-operators-that-submit-asynchronous-long-b5b4
description: "Public Cloud Service Integration Protocol via Hook-Operator-Sensor Architecture: Operators That Submit Asynchronous Long Running"
metadata:
  actual:
    adr_id: b5b46721-6086-46c0-af16-a911b17ba548
    status: accepted
    candidate_group_id: 19b262ed-50d2-4ab1-ace8-e422f6c7a877
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/**
---

# Public Cloud Service Integration Protocol via Hook-Operator-Sensor Architecture: Operators That Submit Asynchronous Long Running

Scope: applies to `providers/alibaba/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- All integration modules, operators, sensors, and log handlers interfacing with public cloud service APIs.

### Rules

- **R-B5B46721-001** MUST: Operators that submit asynchronous or long-running remote jobs MUST implement task cancellation handlers to forward termination requests to the underlying Hook when the execution lifecycle is interrupted.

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
