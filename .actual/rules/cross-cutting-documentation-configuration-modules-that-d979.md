---
version: 2
name: cross-cutting-documentation-configuration-modules-that-d979
description: "sphinx_jinja Integration for Dynamic Schema Documentation Generation: Documentation Configuration Modules That Render Dynamic"
metadata:
  actual:
    adr_id: d9791bca-8ffd-481a-9ec1-607d3e2d419b
    status: accepted
    candidate_group_id: 96246f4e-599f-4e80-b0aa-148b5b2f664a
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# sphinx_jinja Integration for Dynamic Schema Documentation Generation: Documentation Configuration Modules That Render Dynamic

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation modules requiring programmatic template rendering from structured schemas

### Rules

- **R-D9791BCA-001** MUST: Documentation configuration modules that render dynamic template schemas MUST declare extensions.append with sphinx_jinja as the rendering extension.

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
