---
version: 2
name: cross-cutting-airflow-breeze-utils-run-utils-46dd
description: "Internal Process Execution Module Adoption: airflow_breeze.utils.run_utils: Utility Modules Requiring System Command Execution"
metadata:
  actual:
    adr_id: 46dd06f0-37b8-4957-91cb-2159002cf0c5
    status: accepted
    candidate_group_id: fd44c577-7cd4-4bd9-a179-0cee354d527b
    evidence:
      source: deep
  scope:
    root: dev
    paths:
      - breeze/src/airflow_breeze/utils/**
---

# Internal Process Execution Module Adoption: airflow_breeze.utils.run_utils: Utility Modules Requiring System Command Execution

Scope: applies to `dev/breeze/src/airflow_breeze/utils/**`.

These rules are ALWAYS ACTIVE for:
- Utility modules within developer tooling that require subprocess execution or host architecture inspection

### Rules

- **R-46DD06F0-001** MUST: Utility modules requiring system command execution, process invocation, or host platform inspection MUST route operations through the internal shared module airflow_breeze.utils.run_utils

### Verify

- grep -rn "airflow_breeze.utils.run_utils" .
- find . -type f -exec grep -H "airflow_breeze.utils.run_utils" {} +

**Accept when:**

- All utility modules dispatching external process executions import and use airflow_breeze.utils.run_utils
- No direct unmanaged process execution invocations exist in consumer utility modules
- The project test suite passes when verifying system command and environment utility behaviors

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks inspecting imports across utility modules
- Verified by: Peer code review validating adherence to shared utility module boundaries
- Violation handling: Code review rejection for any new utility module introducing unmanaged process execution calls
- Violation handling: Mandatory refactoring of non-compliant execution logic to route through airflow_breeze.utils.run_utils
- Exception process: Submit an architectural review request detailing why airflow_breeze.utils.run_utils cannot support the specific process execution requirements
- Exception process: Require approval from the maintainers before introducing alternative execution logic
</enforcement>
