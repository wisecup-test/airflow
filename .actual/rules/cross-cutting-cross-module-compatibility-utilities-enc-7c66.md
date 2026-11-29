---
version: 2
name: cross-cutting-cross-module-compatibility-utilities-enc-7c66
description: "packaging.version for Host Framework Runtime Compatibility Validation: Cross Module Compatibility Utilities Encapsulate Version"
metadata:
  actual:
    adr_id: 7c662455-15fa-4e4e-a193-1c536711f685
    status: accepted
    candidate_group_id: 794f446b-2319-49ce-8158-2ca5402ed120
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/**
---

# packaging.version for Host Framework Runtime Compatibility Validation: Cross Module Compatibility Utilities Encapsulate Version

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/**`.

These rules are ALWAYS ACTIVE for:
- Provider extension modules that declare minimum host framework version requirements
- Compatibility helper modules that parse and compare framework semantic versions

### Rules

- **R-7C662455-001** SHOULD: Cross-module compatibility utilities SHOULD encapsulate version comparison and tuple extraction helper functions to prevent duplication across provider subpackages.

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
