---
version: 2
name: cross-cutting-documentation-build-configuration-script-3c53
description: "os.environ Dynamic Configuration Access in docs.provider_conf: Documentation Build Configuration Scripts Retrieve Package"
metadata:
  actual:
    adr_id: 3c53fa06-bbf8-49fd-9adb-8690858cad56
    status: accepted
    candidate_group_id: b6ffeae8-a65a-404b-b09e-15a3dd508919
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - docs/**
---

# os.environ Dynamic Configuration Access in docs.provider_conf: Documentation Build Configuration Scripts Retrieve Package

Scope: applies to `providers/apache/hdfs/docs/**`.

These rules are ALWAYS ACTIVE for:
- Configuration modules responsible for parameterizing provider documentation builds.

### Rules

- **R-3C53FA06-001** MUST: Documentation build configuration scripts MUST retrieve package contextual identifiers through os.environ when dynamic parameterization across distributed provider packages is required.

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
