---
version: 2
name: cross-cutting-packages-not-perform-string-prefix-2c89
description: "packaging.version Semantic Version Parsing for Runtime Compatibility Verification: Packages Not Perform String Prefix Comparisons"
metadata:
  actual:
    adr_id: 2c891835-b62c-4372-a0ad-3eccc803eb6f
    status: accepted
    candidate_group_id: 8e6a17f2-8734-4e37-80b3-1249961d95f5
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/**
---

# packaging.version Semantic Version Parsing for Runtime Compatibility Verification: Packages Not Perform String Prefix Comparisons

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/**`.

These rules are ALWAYS ACTIVE for:
- Provider and extension modules requiring host framework compatibility validation during initialization
- Runtime integration boundaries between pluggable libraries and host platform APIs

### Rules

- **R-2C891835-001** MUST_NOT: Packages MUST_NOT perform string prefix comparisons, raw tuple comparisons, or ad-hoc regular expression matching to evaluate framework version compatibility.

### Verify

- Discover and run the project static analysis and linting verification scripts to validate that imports from packaging.version comply with project conventions.
- Discover and run the test suite verification scripts targeting package initialization and compatibility error handling under simulated version environments.

**Accept when:**

- Module initialization executes cleanly when the host framework version meets or exceeds the required threshold.
- A RuntimeError is raised with an informative diagnostic message when the host framework version falls below the required threshold.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing across supported matrix runtime environments
- Verified by: Peer code review auditing initialization routines for standardized version comparison logic
- Violation handling: Pull requests introducing ad-hoc string comparisons or unhandled version checks are blocked from merging until aligned with packaging.version standards.
- Exception process: Teams must submit an architectural exception request detailing why runtime host validation cannot be performed via packaging.version before merging custom compatibility logic.
</enforcement>
