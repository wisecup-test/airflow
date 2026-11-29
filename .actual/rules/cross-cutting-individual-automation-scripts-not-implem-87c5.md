---
version: 2
name: cross-cutting-individual-automation-scripts-not-implem-87c5
description: "airflow_breeze Internal Development and Automation Module Adoption: Individual Automation Scripts Not Implement Path"
metadata:
  actual:
    adr_id: 87c5006f-df3d-42d7-9a04-a2cceedfc832
    status: accepted
    candidate_group_id: bd5c6587-0bf4-453a-b93b-712c0aaaef76
    evidence:
      source: deep
  scope:
    root: dev
---

# airflow_breeze Internal Development and Automation Module Adoption: Individual Automation Scripts Not Implement Path

Scope: applies to `dev/**`.

These rules are ALWAYS ACTIVE for:
- Development environment automation scripts and commands within the repository
- Shared release management, documentation publishing, and testing utilities

### Rules

- **R-87C5006F-001** MUST_NOT: Individual automation scripts MUST_NOT re-implement path calculations, hashing routines, or environment coercion outside the designated airflow_breeze utility modules.

### Verify

- Discover the repository test runner from the project manifest and execute the test suite targeting the internal development automation module.
- Locate and run the project code quality and style linters to verify compliance with module import and boundary standards.

**Accept when:**

- All unit and integration tests for the internal module pass successfully under the discovered test runner.
- Static analysis checks verify that shared automation logic imports from centralized utility modules without boundary violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis linters validating module contracts
- Verified by: Peer review on pull requests touching development automation packages
- Violation handling: Pull requests introducing unencapsulated standalone scripts or bypassing centralized utilities must be blocked until refactored into the module structure.
- Exception process: Exceptions for temporary bootstrap scripts require documented justification and approval from repository maintainers.
</enforcement>
