---
version: 2
name: cross-cutting-modules-requiring-dynamic-package-identi-84cb
description: "Runtime Environment Variable Configuration via docs.provider_conf and os.environ: Modules Requiring Dynamic Package Identification Access"
metadata:
  actual:
    adr_id: 84cba681-15fd-4921-aa95-297979b8bf61
    status: accepted
    candidate_group_id: e51bf00c-43b7-4698-897d-d6a1b1bd8acd
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - docs/**
---

# Runtime Environment Variable Configuration via docs.provider_conf and os.environ: Modules Requiring Dynamic Package Identification Access

Scope: applies to `providers/apache/kylin/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules integrating package metadata via docs.provider_conf
- Runtime environment resolution of package naming parameters

### Rules

- **R-84CBA681-001** MUST: Modules requiring dynamic package identification MUST access runtime environment configuration through os.environ using standardized environment variable names.

### Verify

- Discover the project verification script from repository manifests and execute it to validate documentation configuration syntax.
- Execute the repository environment validation task to confirm required environment variables are verified at execution time.

**Accept when:**

- The documentation build successfully resolves package naming from the runtime environment without raising key errors.
- Static verification scripts pass across documentation configuration modules with zero syntax or import errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration documentation build verification
- Verified by: Pull request architectural and code reviews
- Violation handling: Build failures during continuous integration when required environment variables are absent
- Violation handling: Rejection of pull requests introducing unvalidated environment lookups
- Exception process: Architectural review submission justifying alternative configuration sources for specialized documentation targets
</enforcement>
