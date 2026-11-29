---
version: 2
name: cross-cutting-documentation-configuration-components-a-4e1e
description: "Direct os.environ Access in docs.provider_conf: Documentation Configuration Components Access Runtime Environment"
metadata:
  actual:
    adr_id: 4e1ee978-a6fa-4d12-be1e-389b21121dd1
    status: accepted
    candidate_group_id: 78cd0891-47bd-431d-a1df-af7df5170866
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Direct os.environ Access in docs.provider_conf: Documentation Configuration Components Access Runtime Environment

Scope: applies to `providers/apache/drill/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring environment-supplied package metadata.

### Rules

- **R-4E1EE978-001** MUST: Documentation configuration components MUST access runtime environment parameters via os.environ only for non-sensitive package metadata.

### Verify

- Discover the repository build script and run the documentation build pipeline to verify configuration variables are properly resolved.
- Discover and run the project static analysis suite to verify no sensitive credentials are read directly via environment variable indexing.

**Accept when:**

- The documentation build completes successfully when the declared environment variable is supplied.
- Static analysis checks confirm no sensitive credentials or authentication secrets are retrieved via direct environment mapping.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration verification running build and documentation checks.
- Verified by: Static analysis security linters scanning for credential exposure patterns.
- Verified by: Peer review on pull requests touching configuration files.
- Violation handling: Build termination upon unhandled key errors during build execution.
- Violation handling: Pull request rejection if unmanaged environment access is detected outside documented configuration scopes.
- Exception process: Submit an architectural review request to the engineering team documenting why direct environment variable indexing is required over standardized configuration interfaces.
</enforcement>
