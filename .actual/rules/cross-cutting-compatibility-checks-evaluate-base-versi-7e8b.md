---
version: 2
name: cross-cutting-compatibility-checks-evaluate-base-versi-7e8b
description: "packaging.version Semantic Version Parsing for Runtime Compatibility Verification: Compatibility Checks Evaluate Base Version Extracted"
metadata:
  actual:
    adr_id: 7e8b37c2-1616-4e47-9d95-2764a9c76f4b
    status: accepted
    candidate_group_id: 8e6a17f2-8734-4e37-80b3-1249961d95f5
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/**
---

# packaging.version Semantic Version Parsing for Runtime Compatibility Verification: Compatibility Checks Evaluate Base Version Extracted

Scope: applies to `providers/apache/drill/src/airflow/providers/apache/drill/**`.

These rules are ALWAYS ACTIVE for:
- Provider and extension modules requiring host framework compatibility validation during initialization
- Runtime integration boundaries between pluggable libraries and host platform APIs

### Rules

- **R-7E8B37C2-001** MUST: Compatibility checks MUST evaluate the base version extracted via packaging.version.parse rather than raw version strings with prerelease or build metadata to prevent false incompatibility errors.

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
