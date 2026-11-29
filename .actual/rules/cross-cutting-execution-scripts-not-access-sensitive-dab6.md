---
version: 2
name: cross-cutting-execution-scripts-not-access-sensitive-dab6
description: "Environment Variable Configuration Access via os.environ in Documentation Configuration: Execution Scripts Not Access Sensitive Credentials"
metadata:
  actual:
    adr_id: dab61edb-b25a-4392-82d4-3a9663b8dd04
    status: accepted
    candidate_group_id: c3a52262-a3e8-4214-bad7-8c18a5b3ac61
    evidence:
      source: deep
  scope:
    root: providers/apache/livy
    paths:
      - docs/**
---

# Environment Variable Configuration Access via os.environ in Documentation Configuration: Execution Scripts Not Access Sensitive Credentials

Scope: applies to `providers/apache/livy/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation generation configuration and build-time metadata extraction modules

### Rules

- **R-DAB61EDB-001** MUST_NOT: Execution scripts MUST NOT access sensitive credentials or tokens directly through unmasked environment access without security redaction mechanisms.

### Verify

- Run the repository discovery directive to locate and execute the documentation build and lint verification scripts defined in the project configuration.
- Execute the discovered static analysis checks against environment variable configuration access points.

**Accept when:**

- The documentation configuration compiles cleanly without raising environment key exceptions.
- Environment parameter access passes all discovered static verification checks.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks
- Verified by: Pull request code reviews of configuration files
- Violation handling: Build failures reported on missing configuration variables
- Violation handling: Code review change requests for unhandled environment lookups
- Exception process: Architectural review for specialized build scripts requiring guaranteed orchestration variables.
</enforcement>
