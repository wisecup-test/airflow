---
version: 2
name: cross-cutting-components-retrieving-configuration-envi-9677
description: "Environment Variable Resolution via os.environ for Package Configuration: Components Retrieving Configuration Environ Provide Explicit"
metadata:
  actual:
    adr_id: 96774025-7f07-481b-babc-1759663b2849
    status: accepted
    candidate_group_id: 2af38d70-f743-443f-96db-21bd65bf4e39
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - docs/**
---

# Environment Variable Resolution via os.environ for Package Configuration: Components Retrieving Configuration Environ Provide Explicit

Scope: applies to `providers/apache/hive/docs/**`.

These rules are ALWAYS ACTIVE for:
- Build and documentation configuration requiring runtime package identification metadata
- Modules reading host process environment values via standard library interfaces

### Rules

- **R-96774025-001** SHOULD: Components retrieving configuration from os.environ SHOULD provide explicit fallback defaults or validate environment presence before execution.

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
