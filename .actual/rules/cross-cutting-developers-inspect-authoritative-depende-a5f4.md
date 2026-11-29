---
version: 2
name: cross-cutting-developers-inspect-authoritative-depende-a5f4
description: "Runtime Framework Compatibility Verification with packaging.version: Developers Inspect Authoritative Dependency Lock Artifact"
metadata:
  actual:
    adr_id: a5f4c5ba-7f07-4b82-8c09-809222cb759e
    status: accepted
    candidate_group_id: ee40c3a3-90d1-4d0c-9fb8-fe728f77e90f
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - src/airflow/providers/apache/kylin/**
---

# Runtime Framework Compatibility Verification with packaging.version: Developers Inspect Authoritative Dependency Lock Artifact

Scope: applies to `providers/apache/kylin/src/airflow/providers/apache/kylin/**`.

These rules are ALWAYS ACTIVE for:
- Module initialization and compatibility layers within extension provider packages that depend on host framework runtime capabilities.

### Rules

- **R-A5F4C5BA-001** MUST: Developers MUST inspect the authoritative dependency lock artifact in the repository to verify the resolved version of packaging.version and validate that all invoked APIs exist in that version prior to implementation.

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
