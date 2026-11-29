---
version: 2
name: cross-cutting-consumer-discover-repository-lock-artifa-7b07
description: "Runtime Documentation Configuration via docs.provider_conf and os.environ: Consumer Discover Repository Lock Artifact Verify"
metadata:
  actual:
    adr_id: 7b0772d6-3b33-4437-bc17-f943adb2ee4d
    status: accepted
    candidate_group_id: c7d26084-480b-472f-b542-959daf996e8b
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - docs/**
---

# Runtime Documentation Configuration via docs.provider_conf and os.environ: Consumer Discover Repository Lock Artifact Verify

Scope: applies to `providers/alibaba/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring package identity resolution from the execution environment
- Build scripts interacting with docs.provider_conf for package-specific documentation generation

### Rules

- **R-7B0772D6-001** MUST: The consumer MUST discover the repository lock artifact and verify the exact resolved version of all documentation and runtime configuration dependencies before execution.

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
