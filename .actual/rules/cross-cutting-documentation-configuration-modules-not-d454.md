---
version: 2
name: cross-cutting-documentation-configuration-modules-not-d454
description: "Environment Variable Resolution via os.environ for Package Configuration: Documentation Configuration Modules Not Access Store"
metadata:
  actual:
    adr_id: d4548e20-8c14-4222-a8c7-1059a89d7e91
    status: accepted
    candidate_group_id: 2af38d70-f743-443f-96db-21bd65bf4e39
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - docs/**
---

# Environment Variable Resolution via os.environ for Package Configuration: Documentation Configuration Modules Not Access Store

Scope: applies to `providers/apache/hive/docs/**`.

These rules are ALWAYS ACTIVE for:
- Build and documentation configuration requiring runtime package identification metadata
- Modules reading host process environment values via standard library interfaces

### Rules

- **R-D4548E20-001** MUST_NOT: Documentation configuration modules MUST NOT access or store credentials or cryptographic secrets through unvalidated process environment lookups.

### Verify

- Discover and run the project static analysis and linting verification targets.
- Discover and execute the project documentation build verification workflow.

**Accept when:**

- Documentation generation completes successfully without raising missing key exceptions.
- Static security analysis confirms no credentials or secrets are read or committed via unsecured environment lookups.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines
- Verified by: Peer code review of configuration changes
- Violation handling: Pull requests introducing unguarded secret handling or crashing environment lookups are blocked from merging until corrected.
- Exception process: Submit an architectural review request outlining why alternative configuration mechanisms cannot be used.
</enforcement>
