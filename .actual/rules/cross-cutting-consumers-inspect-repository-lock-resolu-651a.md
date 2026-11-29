---
version: 2
name: cross-cutting-consumers-inspect-repository-lock-resolu-651a
description: "docs.provider_conf Runtime Environment Configuration: Consumers Inspect Repository Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 651add10-5839-493f-b8c2-aa6a8404a85d
    status: accepted
    candidate_group_id: f2ced791-1088-400e-a786-5711b9330951
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - docs/**
---

# docs.provider_conf Runtime Environment Configuration: Consumers Inspect Repository Lock Resolution Artifact

Scope: applies to `providers/apache/hdfs/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring dynamic package identification via docs.provider_conf.

### Rules

- **R-651ADD10-001** MUST: Consumers MUST inspect the repository lock or resolution artifact to determine exact resolved dependency versions before implementing or modifying documentation configuration logic.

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
