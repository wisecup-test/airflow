---
version: 2
name: cross-cutting-before-implementing-version-validation-l-5f78
description: "packaging.version for Host Framework Runtime Compatibility Validation: Before Implementing Version Validation Logic Consumer"
metadata:
  actual:
    adr_id: 5f788aa4-30d1-41fc-b138-8486d6240eae
    status: accepted
    candidate_group_id: 794f446b-2319-49ce-8158-2ca5402ed120
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/**
---

# packaging.version for Host Framework Runtime Compatibility Validation: Before Implementing Version Validation Logic Consumer

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/**`.

These rules are ALWAYS ACTIVE for:
- Provider extension modules that declare minimum host framework version requirements
- Compatibility helper modules that parse and compare framework semantic versions

### Rules

- **R-5F788AA4-001** MUST: Before implementing version validation logic, the consumer MUST inspect the repository lock or resolution artifact to confirm the exact resolved version of the packaging library and verify its API availability.

### Verify

- # Discover repository test runner and execute compatibility verification test suite
- # Discover static analysis tools to check version comparison conventions

**Accept when:**

- Compatibility helper functions accurately parse and evaluate runtime version boundaries against expected baselines.
- Package initializers raise descriptive RuntimeError exceptions when simulated runtime versions fall below required baselines.
- All automated test suites and compatibility test cases pass without errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing version compatibility matrices
- Verified by: Static analysis checks identifying non-standard version parsing patterns
- Verified by: Code review validation for new provider packages
- Violation handling: Pull requests containing custom or ad-hoc version string comparisons will be rejected
- Violation handling: Modules failing to enforce minimum framework versions at initialization will require revision
- Exception process: Exceptions must be documented with an architectural justification approved by the engineering maintainers
</enforcement>
