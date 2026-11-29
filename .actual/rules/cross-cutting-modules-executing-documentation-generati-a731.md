---
version: 2
name: cross-cutting-modules-executing-documentation-generati-a731
description: "os.environ Dynamic Configuration Access in docs.provider_conf: Modules Executing Documentation Generation Contexts Isolate"
metadata:
  actual:
    adr_id: a7313d90-f839-4d6c-8d9a-593a2dd5f3dd
    status: accepted
    candidate_group_id: b6ffeae8-a65a-404b-b09e-15a3dd508919
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - docs/**
---

# os.environ Dynamic Configuration Access in docs.provider_conf: Modules Executing Documentation Generation Contexts Isolate

Scope: applies to `providers/apache/hdfs/docs/**`.

These rules are ALWAYS ACTIVE for:
- Configuration modules responsible for parameterizing provider documentation builds.

### Rules

- **R-A7313D90-001** SHOULD: Modules executing in documentation generation contexts SHOULD isolate environment configuration access to top-level configuration entrypoints rather than scattering variable lookups across nested helpers.

### Verify

- Discover and run the project repository static analysis and linting scripts to verify adherence to environment variable access guidelines.
- Discover and execute the documentation build task using the project build automation runner to confirm environment variables resolve correctly without raising lookup errors.

**Accept when:**

- The project static analysis and linting checks complete with zero errors.
- The documentation build process succeeds without raising unhandled environment lookup exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis scanners and documentation build pipeline steps.
- Verified by: Peer code review for pull requests modifying documentation configuration.
- Violation handling: Pull request status checks fail when static analysis detects unhandled environment lookups or when documentation builds fail.
- Exception process: Exceptions require approval from the documentation and tooling maintainers via the standard pull request review process.
</enforcement>
