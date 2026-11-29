---
version: 2
name: cross-cutting-before-implementing-logging-integrations-e722
description: "Targeted Subsystem Log Filtering via logging.getLogger and addFilter: Before Implementing Logging Integrations Engineering Team"
metadata:
  actual:
    adr_id: e7226b84-a455-4bd6-a707-29e574fdb7e2
    status: accepted
    candidate_group_id: 891b5f18-95ab-49f9-891d-2a750852b235
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Targeted Subsystem Log Filtering via logging.getLogger and addFilter: Before Implementing Logging Integrations Engineering Team

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Subsystem log management and build diagnostic logging pipelines where specific loggers emit non-actionable noise.

### Rules

- **R-E7226B84-001** MUST: Before implementing logging integrations, the engineering team MUST consult the repository dependency manifest and lock artifact to verify compatibility with the runtime logging interface.

### Verify

- Discover and run the project documentation build script to verify that expected log outputs are produced without noisy warnings.
- Discover and run the test suite to verify that log filter predicates correctly evaluate sample log records.

**Accept when:**

- Documentation build completes successfully with targeted non-actionable subsystem logs suppressed and genuine warnings retained.
- Unit verification for custom log record filter predicates passes across all test assertions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks monitoring log outputs and test execution.
- Verified by: Peer code review verifying that log filters target specific record attributes and do not blanket-silence loggers.
- Violation handling: Build failure or pull request rejection if global logging levels are altered to suppress subsystem noise.
- Violation handling: Code review revision request to replace coarse logging level changes with targeted addFilter implementations.
- Exception process: Exceptions must be submitted via architectural review with documented justification when third-party components provide no programmatic logger hooks.
</enforcement>
