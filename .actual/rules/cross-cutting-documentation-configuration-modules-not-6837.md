---
version: 2
name: cross-cutting-documentation-configuration-modules-not-6837
description: "docs.provider_conf Runtime Environment Configuration: Documentation Configuration Modules Not Hardcode Package"
metadata:
  actual:
    adr_id: 683725cc-bb11-4537-9706-d9582ad9d261
    status: accepted
    candidate_group_id: f2ced791-1088-400e-a786-5711b9330951
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - docs/**
---

# docs.provider_conf Runtime Environment Configuration: Documentation Configuration Modules Not Hardcode Package

Scope: applies to `providers/apache/hdfs/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring dynamic package identification via docs.provider_conf.

### Rules

- **R-683725CC-001** MUST_NOT: Documentation configuration modules MUST NOT hardcode package identifiers that vary across build targets when docs.provider_conf provides dynamic resolution.

### Verify

- Discover and execute the repository documentation build verification script to validate that configuration modules resolve required environment variables without errors.
- Execute the project static analysis and linting suite over documentation configuration modules to verify conformance with environment lookup standards.

**Accept when:**

- Documentation configuration loads successfully in environments where the specified package name environment variable is exported.
- Static analysis and configuration verification suites pass without unhandled missing environment variable exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated documentation compilation checks within the continuous integration pipeline.
- Verified by: Peer review inspection verifying that environment lookups adhere to standard project naming conventions.
- Violation handling: Build pipeline failure during documentation compilation when required environment variables are unset.
- Violation handling: Pull request change requests during code review for unguarded or non-standard environment variable lookups.
- Exception process: Teams requiring static configuration overrides must document the technical necessity in the pull request and obtain approval from documentation maintainers.
</enforcement>
