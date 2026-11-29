---
version: 2
name: cross-cutting-modules-resolving-runtime-documentation-e158
description: "Runtime Documentation Configuration via docs.provider_conf and os.environ: Modules Resolving Runtime Documentation Configuration Obtain"
metadata:
  actual:
    adr_id: e158d078-2696-460c-a0ee-0b04f63bd27a
    status: accepted
    candidate_group_id: c7d26084-480b-472f-b542-959daf996e8b
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - docs/**
---

# Runtime Documentation Configuration via docs.provider_conf and os.environ: Modules Resolving Runtime Documentation Configuration Obtain

Scope: applies to `providers/alibaba/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring package identity resolution from the execution environment
- Build scripts interacting with docs.provider_conf for package-specific documentation generation

### Rules

- **R-E158D078-001** MUST: Modules resolving runtime documentation configuration MUST obtain package identity through the docs.provider_conf internal interface rather than disparate ad-hoc extraction methods.

### Verify

- # Discover the documentation build script from repository configuration and execute it with required environment variables
- # Execute the test suite discovered from repository metadata to validate configuration source resolution

**Accept when:**

- The discovered documentation build completes successfully when the required environment variable is provided.
- Configuration resolution tests pass without encountering unhandled environment lookup exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing documentation build targets
- Verified by: Peer code review verifying adherence to centralized configuration module interfaces
- Violation handling: Pull requests containing unvalidated direct environment lookups or bypassing docs.provider_conf will be blocked until corrected.
- Exception process: Exceptions require documented rationale submitted to and approved by the architecture review team.
</enforcement>
