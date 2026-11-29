---
version: 2
name: cross-cutting-before-implementing-modifying-dependenci-68a4
description: "Runtime Configuration via os.environ: Before Implementing Modifying Dependencies That Interact"
metadata:
  actual:
    adr_id: 68a467d9-7091-4c0b-abe7-9cf74366dee0
    status: accepted
    candidate_group_id: c61bd373-be3a-4f5d-871b-0a6282e86905
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# Runtime Configuration via os.environ: Before Implementing Modifying Dependencies That Interact

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Runtime configuration extraction in build and documentation execution pipelines.
- Process-level environment variable ingestion for runtime behavioral flags.

### Rules

- **R-68A467D9-001** MUST: Before implementing or modifying dependencies that interact with runtime environment configuration, developers MUST discover the repository dependency manifest, locate the authoritative lock artifact, and confirm the resolved dependency version against official documentation.

### Verify

- Discover the repository test runner from the project manifests and execute the test suite covering runtime configuration parsing.
- Discover and run the project static analysis and linting scripts to verify adherence to environment variable access constraints.

**Accept when:**

- All test suites verifying environment variable ingestion pass with zero errors across both default and populated environment states.
- Static analysis checks complete successfully without flagging unvalidated or direct environment variable indexing violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing the discovered test suites and static analysis tools.
- Verified by: Mandatory peer code review verifying that any new environment variable reads follow approved mapping patterns.
- Violation handling: Continuous integration failures blocking merges when environment variable reads trigger unhandled exceptions or lint failures.
- Violation handling: Review rejections requesting refactoring to conform to approved configuration access interfaces.
- Exception process: Submit an architectural review request detailing why direct environment access is necessary and outlining mitigating boundary checks.
</enforcement>
