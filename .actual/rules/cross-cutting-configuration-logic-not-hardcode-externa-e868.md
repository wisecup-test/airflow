---
version: 2
name: cross-cutting-configuration-logic-not-hardcode-externa-e868
description: "sphinx_jinja Integration for Dynamic Schema Documentation Generation: Configuration Logic Not Hardcode External Environment"
metadata:
  actual:
    adr_id: e8689401-a5ea-47d7-8312-16f325c4b690
    status: accepted
    candidate_group_id: 96246f4e-599f-4e80-b0aa-148b5b2f664a
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# sphinx_jinja Integration for Dynamic Schema Documentation Generation: Configuration Logic Not Hardcode External Environment

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation modules requiring programmatic template rendering from structured schemas

### Rules

- **R-E8689401-001** MUST_NOT: Configuration logic MUST NOT hardcode external environment assumptions when resolving runtime build flags.

### Verify

- Discover the repository documentation test target from the project build manifest and execute the validation suite.
- Discover the repository static analysis script from configuration manifests and verify clean execution against all documentation configuration modules.

**Accept when:**

- Documentation build verification succeeds with clean extension initialization and zero template execution errors.
- All dynamic templates render successfully from parsed schema definitions without missing context variables.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration documentation build validation tasks
- Verified by: Peer review of documentation configuration changes
- Violation handling: Pull requests introducing manual documentation duplicates or bypassing extension conventions will be rejected during review.
- Exception process: Exceptions must be submitted via architectural review and approved by the documentation platform maintainers.
</enforcement>
