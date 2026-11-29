---
version: 2
name: cross-cutting-before-introducing-modifying-logger-filt-d41d
description: "Subsystem Log Filtering via logging.getLogger and addFilter: Before Introducing Modifying Logger Filter Hooks"
metadata:
  actual:
    adr_id: d41d944b-2560-47b4-8f8e-09a22eb4f54f
    status: accepted
    candidate_group_id: 9b7a903b-d767-4ba2-9643-99dafc4b5473
    evidence:
      source: deep
  scope:
    root: docker-stack-docs
---

# Subsystem Log Filtering via logging.getLogger and addFilter: Before Introducing Modifying Logger Filter Hooks

Scope: applies to `docker-stack-docs/**`.

These rules are ALWAYS ACTIVE for:
- Subsystem log handling in automated documentation build scripts
- Integration points where external extension namespaces emit non-critical diagnostic noise

### Rules

- **R-D41D944B-001** MUST: Before introducing or modifying logger filter hooks on third-party dependencies, developers MUST discover the dependency declaration artifact and inspect the repository lock artifact to determine the exact locked dependency version.

### Verify

- Discover the project documentation build script from the repository configuration and execute it to verify that build logs run cleanly without targeted third-party warning cascades.
- Discover the test runner from the repository manifest and execute the test suite covering documentation utilities to validate filter predicate logic.

**Accept when:**

- The documentation build execution completes with zero spurious warnings from the targeted third-party namespace.
- Standard error output retains all legitimate diagnostic and failure warnings emitted by core modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration documentation build log inspection
- Verified by: Pull request peer review of logging configuration changes
- Violation handling: Build pipeline failure on unhandled diagnostic errors
- Violation handling: Rejection of pull requests introducing global log suppression in localized scripts
- Exception process: Architectural review and exception approval recorded in tracking tickets when external tools lack structured logger integration.
</enforcement>
