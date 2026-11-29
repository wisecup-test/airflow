---
version: 2
name: cross-cutting-tests-common-test-utils-shared-1af0
description: "Internal Module Adoption: tests_common.test_utils Shared Test Harnesses: Unit Tests Simulating Task Execution Utilize"
metadata:
  actual:
    adr_id: 1af07b8e-72f6-4c41-8a4d-2ed617e0ba27
    status: accepted
    candidate_group_id: 6ac0f4e0-f518-443b-a470-f85df7b3e26e
    evidence:
      source: deep
  scope:
    root: devel-common
    paths:
      - src/tests_common/test_utils/**
---

# Internal Module Adoption: tests_common.test_utils Shared Test Harnesses: Unit Tests Simulating Task Execution Utilize

Scope: applies to `devel-common/src/tests_common/test_utils/**`.

These rules are ALWAYS ACTIVE for:
- All unit and integration test suites within the repository verifying task execution, hook connectivity, and plugin management.
- Internal test utility modules and testing support packages.

### Rules

- **R-1AF07B8E-001** MUST: Unit tests simulating task execution MUST utilize MockedTaskInstance from tests_common.test_utils to manage in-memory state and cross-task value exchange.

### Verify

- "${PROJECT_TEST_RUNNER}" discover --pattern="test_utils*"
- "${PROJECT_VERIFY_SCRIPT}"

**Accept when:**

- The shared testing module suite executes successfully with zero failures.
- All test double interfaces adhere to upstream core runtime and SDK class contracts.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites.
- Verified by: Peer code review for pull requests modifying or adding test harnesses.
- Violation handling: Pull requests introducing ad-hoc mocks where shared test doubles exist in tests_common.test_utils will be blocked.
- Violation handling: Engineers must refactor redundant test doubles to utilize the shared module.
- Exception process: Submit an architectural review request outlining why existing shared test utilities cannot accommodate the testing requirement.
</enforcement>
