---
version: 2
name: cross-cutting-consumers-inspect-repository-dependency-034b
description: "Runtime Environment Variable Resolution via os.environ: Consumers Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 034b31d1-c419-4023-938b-47fb59802ce8
    status: accepted
    candidate_group_id: 17641d01-c3fd-4a23-8b79-c064df452f9c
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Runtime Environment Variable Resolution via os.environ: Consumers Inspect Repository Dependency Manifest Lock

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Modules consuming runtime execution parameters from environment variables during build or execution phases.

### Rules

- **R-034B31D1-001** MUST: Consumers MUST inspect the repository dependency manifest and lock artifact to verify the exact resolved version of all configuration parsing dependencies before invocation.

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
