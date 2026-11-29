---
version: 2
name: e7226b84-a455-4bd6-a707-29e574fdb7e2-targeted-subsystem-log-filtering-via-logging-getlogger-and-addfilter-before-implementing-logging-integrations-engineering-team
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers-summary-docs`

Applies to:
- `**` (whole root)

## Context

- Build and documentation generation processes invoke subsystems that emit repetitive diagnostic logs and benign warnings.
- Globally elevating logging threshold levels suppresses critical errors and obscures genuine build failures.
- The codebase employs targeted filtering via logging.getLogger and addFilter to intercept and discard specific non-actionable entries while preserving overarching logging fidelity.

## Problem Statement

Automated documentation generation and subsystem builds frequently emit non-actionable warning records that clutter build logs and mask legitimate issues, yet elevating log levels across the entire environment risks suppressing genuine errors and actionable diagnostic information.

## Decision

- **R-E7226B84-001** MUST: Before implementing logging integrations, the engineering team MUST consult the repository dependency manifest and lock artifact to verify compatibility with the runtime logging interface.

## Policy Block

In scope:

- Subsystem log management and build diagnostic logging pipelines where specific loggers emit non-actionable noise.

Out of scope:

- Core runtime event dispatching and standard application request logging channels.

## Rationale

- Applying addFilter to specific logger namespaces identified via logging.getLogger targets noise at its source without impacting unrelated logging channels.
- Filtering individual record signatures preserves default logging severity levels, ensuring critical build and runtime anomalies remain visible.
- Direct filter registration avoids external logging wrapper overhead and relies on standard logging protocol primitives.

## Consequences

Positive:

- Build and diagnostic logs remain clean, readable, and free of known non-actionable noise.
- Broad diagnostic observability is preserved because overarching log levels for error and warning channels remain intact.

Negative:

- Overly broad filter logic may inadvertently suppress relevant operational or diagnostic anomalies.
- Filter predicates coupled to specific log message formats can silently fail to match if upstream log message formats change.

## Alternatives

- Adjust global logging thresholds to higher severity levels (rejected)
  Rejected because: Suppressing all warnings and informational logs across the runtime hides critical failures and degrades observability.
  When valid: When all log output from all subsystems must be disabled in isolated performance benchmarking environments.
- Post-process raw build output streams via regex text filtering (rejected)
  Rejected because: Post-processing decouples log interpretation from runtime logging metadata and introduces brittle text parsing into build pipelines.
  When valid: When upstream subsystems do not expose programmatic logging configuration interfaces.

## Risks

- Drift in upstream log message strings causing the filter to stop matching or match unintended entries.
  Mitigation: Write defensive filter predicates targeting structured log record attributes where possible and review filter rules during dependency upgrades.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Locate the build configuration module within the project repository and verify that the target logger identifier corresponds to the intended upstream namespace.
- Implement filter callables that evaluate record attributes and return a boolean indicating whether the record should be emitted.

## Continuation Context

Verify commands:

- Discover and run the project documentation build script to verify that expected log outputs are produced without noisy warnings.
- Discover and run the test suite to verify that log filter predicates correctly evaluate sample log records.

Accept when:

- Documentation build completes successfully with targeted non-actionable subsystem logs suppressed and genuine warnings retained.
- Unit verification for custom log record filter predicates passes across all test assertions.

## Enforcement

- Verified by: Automated continuous integration build checks monitoring log outputs and test execution.
- Verified by: Peer code review verifying that log filters target specific record attributes and do not blanket-silence loggers.
- Violation handling: Build failure or pull request rejection if global logging levels are altered to suppress subsystem noise.
- Violation handling: Code review revision request to replace coarse logging level changes with targeted addFilter implementations.
- Exception process: Exceptions must be submitted via architectural review with documented justification when third-party components provide no programmatic logger hooks.
