---
version: 2
name: cross-cutting-developers-inspect-authoritative-project-b34c
description: "Environment Variable Resolution via os.environ for Package Configuration: Developers Inspect Authoritative Project Dependency Lock"
metadata:
  actual:
    adr_id: b34c1adb-f9f4-4695-a4ac-e6d29b9624f7
    status: accepted
    candidate_group_id: 2af38d70-f743-443f-96db-21bd65bf4e39
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - docs/**
---

# Environment Variable Resolution via os.environ for Package Configuration: Developers Inspect Authoritative Project Dependency Lock

Scope: applies to `providers/apache/hive/docs/**`.

These rules are ALWAYS ACTIVE for:
- Build and documentation configuration requiring runtime package identification metadata
- Modules reading host process environment values via standard library interfaces

### Rules

- **R-B34C1ADB-001** MUST: Developers MUST inspect the authoritative project dependency lock artifact to verify resolved ecosystem configurations prior to altering build dependencies.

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
