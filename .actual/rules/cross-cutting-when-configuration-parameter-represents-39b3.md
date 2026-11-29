---
version: 2
name: cross-cutting-when-configuration-parameter-represents-39b3
description: "devel-common Runtime Environment Variable Configuration Management: When Configuration Parameter Represents Optional Override"
metadata:
  actual:
    adr_id: 39b3a7d8-b25c-4e7d-badf-5a9dcd1e7209
    status: accepted
    candidate_group_id: a119244d-841c-40b7-af5a-4e263ca819d7
    evidence:
      source: deep
  scope:
    root: devel-common
    paths:
      - src/docs/**
      - src/sphinx_exts/**
---

# devel-common Runtime Environment Variable Configuration Management: When Configuration Parameter Represents Optional Override

Scope: applies to `devel-common/src/docs/**`, `devel-common/src/sphinx_exts/**`.

These rules are ALWAYS ACTIVE for:
- Internal developer tooling modules within devel-common
- Documentation generation and extension configuration scripts
- Local and pipeline execution environments where dynamic runtime context is supplied via environment variables

### Rules

- **R-39B3A7D8-001** SHOULD: When a configuration parameter represents an optional override or user preference, modules SHOULD use os.getenv or the os.environ.get method with an explicit default value.

### Verify

- Discover the project test execution runner from repository configuration and execute the unit test suite covering configuration and environment handling.
- Discover and run the repository static analysis and linting scripts to verify compliance with environment access conventions.
- Execute the documentation generation workflow in an environment with clean configuration variables to verify fallback resolution.

**Accept when:**

- The project test suite passes with all environment resolution tests succeeding.
- Static analysis checks pass with no unhandled environment access violations.
- Documentation generation succeeds with default environment fallback paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline execution covering test suites
- Verified by: Static analysis rule checks on pull requests
- Verified by: Peer code review verification of environment access patterns
- Violation handling: Pull requests with unvalidated environment variable access or missing fallbacks are blocked from merging until corrected
- Violation handling: Build failures triggered by missing environment variables must be resolved by adding explicit exceptions or defaults
- Exception process: Submit an architectural review request to the tooling maintainers outlining the rationale for structured configuration alternatives
- Exception process: Record accepted exceptions in the module policy registry
</enforcement>
