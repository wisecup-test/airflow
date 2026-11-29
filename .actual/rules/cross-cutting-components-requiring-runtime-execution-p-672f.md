---
version: 2
name: cross-cutting-components-requiring-runtime-execution-p-672f
description: "Runtime Environment Variable Resolution via os.environ: Components Requiring Runtime Execution Parameters Access"
metadata:
  actual:
    adr_id: 672ffa97-e614-4f98-b1db-92dd7e618830
    status: accepted
    candidate_group_id: 17641d01-c3fd-4a23-8b79-c064df452f9c
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Runtime Environment Variable Resolution via os.environ: Components Requiring Runtime Execution Parameters Access

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Modules consuming runtime execution parameters from environment variables during build or execution phases.

### Rules

- **R-672FFA97-001** MUST: Components requiring runtime execution parameters MUST access environment configuration through os.environ using validated lookup accessors with explicit error handling rather than unvalidated direct key indexing.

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
