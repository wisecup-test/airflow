---
version: 2
name: cross-cutting-consumers-discover-project-manifest-insp-d656
description: "docs.provider_conf Integration for Documentation Configuration: Consumers Discover Project Manifest Inspect Repository"
metadata:
  actual:
    adr_id: d6560261-31e8-40fd-820a-5941a11144d3
    status: accepted
    candidate_group_id: f4e4040c-bc84-41f6-9a88-0b1bcc031415
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# docs.provider_conf Integration for Documentation Configuration: Consumers Discover Project Manifest Inspect Repository

Scope: applies to `providers/apache/drill/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring package identification from runtime configuration.

### Rules

- **R-D6560261-001** MUST: Consumers MUST discover the project manifest and inspect the repository lock artifact to verify the exact resolved version of any external configuration dependencies before use.

### Verify

- Discover the project verification script from the repository manifest and execute documentation validation checks.
- Discover and run the project test runner to verify configuration loading under populated and unpopulated environment states.

**Accept when:**

- Documentation configuration loads successfully when required environment variables are present.
- Configuration evaluation raises a descriptive error when required environment variables are missing.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing documentation build suites.
- Verified by: Peer code review on modifications to documentation configuration files.
- Violation handling: Pull requests introducing unvalidated environment reads or undocumented configuration paths are blocked until reconciled.
- Exception process: Exceptions must be documented in configuration comments and approved by documentation maintainers.
</enforcement>
