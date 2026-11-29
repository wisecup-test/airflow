---
version: 2
name: cross-cutting-architecture-normalization-mappings-map-c107
description: "Adoption of platform Module for Host Architecture and Runtime Environment Detection: Architecture Normalization Mappings Map Raw Machine"
metadata:
  actual:
    adr_id: c1071207-5607-4457-94cd-51db076b9080
    status: accepted
    candidate_group_id: 098aa190-ed0a-4cde-9bac-dea2f56cb5fd
    evidence:
      source: deep
  scope:
    root: dev
    paths:
      - breeze/src/airflow_breeze/**
      - ide_setup/**
---

# Adoption of platform Module for Host Architecture and Runtime Environment Detection: Architecture Normalization Mappings Map Raw Machine

Scope: applies to `dev/breeze/src/airflow_breeze/**`, `dev/ide_setup/**`.

These rules are ALWAYS ACTIVE for:
- Subsystems, utilities, and developer commands performing host system detection, hardware architecture normalization, and virtualization environment checks.
- Build, test, and container runtime orchestration scripts requiring platform-specific configuration parameters.

### Rules

- **R-C1071207-001** SHOULD: Architecture normalization mappings SHOULD map raw machine identifiers returned by platform.machine to canonical architecture values within a single boundary module.

### Verify

- Discover the project test runner configuration from repository manifests and execute unit tests covering platform detection and architecture normalization utilities.
- Discover the repository static analysis and linting configuration to verify platform utility imports and architecture enum consistency across all modules.

**Accept when:**

- All unit tests covering host information utilities and platform architecture normalization pass without failure across supported environments.
- Static analysis checks confirm that host operating system and architecture detection logic is isolated to designated platform utility modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing across multiple host operating system runners.
- Verified by: Pull request code reviews ensuring direct platform inspections remain confined to dedicated utility layers.
- Violation handling: Automated build and test suite failure blocking pull request merge.
- Violation handling: Mandatory refactoring of ad-hoc platform checks into centralized platform utility functions.
- Exception process: Submit an architectural review request documenting why standard platform utilities cannot satisfy the host inspection requirement, accompanied by fallback tests.
</enforcement>
