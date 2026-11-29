---
version: 2
name: cross-cutting-before-implementing-updating-routines-ut-2394
description: "yaml Library Adoption for Structured Configuration and Schema Deserialization: Before Implementing Updating Routines Utilizing External"
metadata:
  actual:
    adr_id: 2394a2a7-96eb-41ae-a6b5-28f3e7239ed5
    status: accepted
    candidate_group_id: 9f71979d-bfcd-4ad5-81d4-6e1dc46e802f
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# yaml Library Adoption for Structured Configuration and Schema Deserialization: Before Implementing Updating Routines Utilizing External

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Parsing and loading of structured schema templates and chart configuration files within documentation workflows.

### Rules

- **R-2394A2A7-001** MUST: Before implementing or updating routines utilizing external serialization libraries, consumers MUST inspect the project lock artifact to verify the exact resolved version and adhere to its published interface.

### Verify

- Discover the project static analysis and linting command from the root configuration and execute it across documentation scripts.
- Discover the documentation build script from repository manifests and run the test suite to verify configuration parsing.

**Accept when:**

- Static analysis checks pass without detecting unsafe loader invocations.
- Documentation build procedures execute successfully and parse all referenced schema manifests without deserialization exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines.
- Verified by: Peer review of documentation build configurations.
- Violation handling: Pull requests containing unsafe deserialization calls are automatically rejected by continuous integration checks.
- Exception process: Exceptions require documented justification and formal approval from the architectural review team.
</enforcement>
