---
version: 2
name: cross-cutting-configuration-modules-not-mutate-environ-5f67
description: "Runtime Documentation Configuration via docs.provider_conf and os.environ: Configuration Modules Not Mutate Environ During"
metadata:
  actual:
    adr_id: 5f675b4a-272f-482a-85e1-c369e3631e7e
    status: accepted
    candidate_group_id: c7d26084-480b-472f-b542-959daf996e8b
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - docs/**
---

# Runtime Documentation Configuration via docs.provider_conf and os.environ: Configuration Modules Not Mutate Environ During

Scope: applies to `providers/alibaba/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring package identity resolution from the execution environment
- Build scripts interacting with docs.provider_conf for package-specific documentation generation

### Rules

- **R-5F675B4A-001** MUST_NOT: Configuration modules MUST_NOT mutate os.environ during configuration resolution.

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
