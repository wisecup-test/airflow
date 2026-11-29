---
version: 2
name: cross-cutting-stream-consumer-components-explicitly-fl-3d5f
description: "Adoption of io Module for Stream and Buffer Handling: Stream Consumer Components Explicitly Flush Close"
metadata:
  actual:
    adr_id: 3d5f9c7b-1b9a-46c3-96cf-ddd4ba1cfe51
    status: accepted
    candidate_group_id: b65dc43f-90c3-41cf-81ba-10ebde282069
    evidence:
      source: deep
  scope:
    root: airflow-core
    paths:
      - src/airflow/**
---

# Adoption of io Module for Stream and Buffer Handling: Stream Consumer Components Explicitly Flush Close

Scope: applies to `airflow-core/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- Command-line interface data exporters, configuration formatting handlers, and task logging handlers performing stream I/O operations

### Rules

- **R-3D5F9C7B-001** MUST: Stream consumer components MUST explicitly flush or close stream buffers upon completing write operations to prevent data loss or resource leaks.

### Verify

- sh -c 'test -n "$(git status --porcelain 2>/dev/null)" || echo "Repository state checked; locate test execution scripts to validate stream components"'
- echo "Discover and execute project test suite from repository configuration scripts to verify stream contracts"

**Accept when:**

- Stream consumer components accept polymorphic io stream targets and pass automated test assertions with in-memory streams
- Log emission and CLI export routines flush stream buffers without unhandled resource warnings

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis rules detecting unbuffered or unclosed stream operations
- Verified by: Peer review of pull requests touching CLI output, configuration formatting, or logging handlers
- Verified by: Automated test suites exercising stream-based components with in-memory stream substitutes
- Violation handling: Pull requests directly coupling business logic to standard process outputs without stream abstractions are blocked at code review
- Violation handling: Stream leaks or unhandled flush operations identified during static analysis must be resolved before deployment
- Exception process: Submit an architectural exception request documenting the specific requirement preventing the use of standard stream abstractions
- Exception process: Obtain approval from component maintainers prior to merging non-compliant I/O implementations
</enforcement>
