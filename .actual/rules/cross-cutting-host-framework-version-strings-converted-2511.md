---
version: 2
name: cross-cutting-host-framework-version-strings-converted-2511
description: "Runtime Framework Compatibility Verification with packaging.version: Host Framework Version Strings Converted Comparable"
metadata:
  actual:
    adr_id: 2511ee0f-6f06-4cd7-924d-43b417d101f0
    status: accepted
    candidate_group_id: ee40c3a3-90d1-4d0c-9fb8-fe728f77e90f
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - src/airflow/providers/apache/kylin/**
---

# Runtime Framework Compatibility Verification with packaging.version: Host Framework Version Strings Converted Comparable

Scope: applies to `providers/apache/kylin/src/airflow/providers/apache/kylin/**`.

These rules are ALWAYS ACTIVE for:
- Module initialization and compatibility layers within extension provider packages that depend on host framework runtime capabilities.

### Rules

- **R-2511EE0F-001** MUST: Host framework version strings MUST be converted into comparable representations using packaging.version.parse or Version before executing relational comparisons against baseline constraints.

### Verify

- Discover the project test runner from the repository configuration and execute test suites covering module initialization and version compatibility contracts.
- Discover the repository static analysis and linting configuration to verify that packaging.version imports and calls adhere to architectural constraints.

**Accept when:**

- All test cases verifying module initialization and version parsing contracts pass successfully.
- Import verification confirms that a RuntimeError is raised when the host framework runtime version is lower than the configured minimum threshold.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites evaluating module initialization under multiple host framework runtime versions.
- Verified by: Peer code review auditing module initialization logic and version parsing implementations.
- Violation handling: Pull requests introducing manual string-based version comparisons or omitting initialization compatibility guards will be rejected during review.
- Exception process: Exceptions require formal review and approval by the architecture review team with documented justification demonstrating why standard version parsing cannot be used.
</enforcement>
