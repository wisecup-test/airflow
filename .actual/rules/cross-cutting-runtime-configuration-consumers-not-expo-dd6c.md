---
version: 2
name: cross-cutting-runtime-configuration-consumers-not-expo-dd6c
description: "Runtime Environment Variable Resolution via os.environ: Runtime Configuration Consumers Not Expose Unvalidated"
metadata:
  actual:
    adr_id: dd6c0386-6c24-410e-ad63-e64fc9ae3425
    status: accepted
    candidate_group_id: 17641d01-c3fd-4a23-8b79-c064df452f9c
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Runtime Environment Variable Resolution via os.environ: Runtime Configuration Consumers Not Expose Unvalidated

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Modules consuming runtime execution parameters from environment variables during build or execution phases.

### Rules

- **R-DD6C0386-001** MUST_NOT: Runtime configuration consumers MUST NOT expose unvalidated or confidential environment variables directly into globally inspectable metadata.

### Verify

- Discover the test runner from the repository configuration and execute tests validating configuration resolution against missing and present environment variables.
- Discover the static analysis tool configured in the repository and run checks against configuration modules for unhandled environment lookups.

**Accept when:**

- All configuration test suites pass without unhandled KeyError exceptions during execution.
- Static analysis verification confirms zero unvalidated direct environment variable lookups in configuration entry points.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines.
- Verified by: Peer code reviews of configuration parsing changes.
- Violation handling: Pull requests containing unguarded direct environment access will be blocked until defensive accessors or defaults are implemented.
- Exception process: Exceptions require documented review explaining why direct unvalidated environment variable lookups cannot be mitigated by safe accessors or default values.
</enforcement>
