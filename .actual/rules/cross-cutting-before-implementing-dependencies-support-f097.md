---
version: 2
name: cross-cutting-before-implementing-dependencies-support-f097
description: "Direct os.environ Access in docs.provider_conf: Before Implementing Dependencies Supporting Configuration Resolution"
metadata:
  actual:
    adr_id: f097818e-285d-4fee-8239-76c62a142f37
    status: accepted
    candidate_group_id: 78cd0891-47bd-431d-a1df-af7df5170866
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Direct os.environ Access in docs.provider_conf: Before Implementing Dependencies Supporting Configuration Resolution

Scope: applies to `providers/apache/drill/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring environment-supplied package metadata.

### Rules

- **R-F097818E-001** MUST: Before implementing dependencies supporting configuration resolution, the consumer MUST inspect the repository lock artifact and verify the exact resolved version.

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
