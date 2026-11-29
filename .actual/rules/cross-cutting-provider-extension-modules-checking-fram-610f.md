---
version: 2
name: cross-cutting-provider-extension-modules-checking-fram-610f
description: "packaging.version for Host Framework Runtime Compatibility Validation: Provider Extension Modules Checking Framework Compatibility"
metadata:
  actual:
    adr_id: 610ff1ab-1719-4f0d-acb6-796c936f4036
    status: accepted
    candidate_group_id: 794f446b-2319-49ce-8158-2ca5402ed120
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/**
---

# packaging.version for Host Framework Runtime Compatibility Validation: Provider Extension Modules Checking Framework Compatibility

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/**`.

These rules are ALWAYS ACTIVE for:
- Provider extension modules that declare minimum host framework version requirements
- Compatibility helper modules that parse and compare framework semantic versions

### Rules

- **R-610FF1AB-001** MUST: All provider extension modules checking framework compatibility MUST use packaging.version for parsing, comparing, and validating host framework version strings.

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
