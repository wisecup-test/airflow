---
version: 2
name: cross-cutting-subsystem-log-filtering-executed-through-ffee
description: "Targeted Subsystem Log Filtering via logging.getLogger and addFilter: Subsystem Log Filtering Executed Through Targeted"
metadata:
  actual:
    adr_id: ffee7777-4387-4356-8d3d-59c37b616f6f
    status: accepted
    candidate_group_id: 891b5f18-95ab-49f9-891d-2a750852b235
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Targeted Subsystem Log Filtering via logging.getLogger and addFilter: Subsystem Log Filtering Executed Through Targeted

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Subsystem log management and build diagnostic logging pipelines where specific loggers emit non-actionable noise.

### Rules

- **R-FFEE7777-001** MUST: Subsystem log filtering MUST be executed through targeted logger instances obtained via logging.getLogger with custom filter handlers attached via addFilter rather than altering global log thresholds.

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
