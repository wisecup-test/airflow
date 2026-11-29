---
version: 2
name: cross-cutting-documentation-metadata-extraction-derive-5b1f
description: "sphinx_jinja Integration for Dynamic Schema Documentation Generation: Documentation Metadata Extraction Derive Configuration Contexts"
metadata:
  actual:
    adr_id: 5b1ffc46-2596-4f46-be59-7885aed956a1
    status: accepted
    candidate_group_id: 96246f4e-599f-4e80-b0aa-148b5b2f664a
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# sphinx_jinja Integration for Dynamic Schema Documentation Generation: Documentation Metadata Extraction Derive Configuration Contexts

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation modules requiring programmatic template rendering from structured schemas

### Rules

- **R-5B1FFC46-001** SHOULD: Documentation metadata extraction SHOULD derive configuration contexts through centralized helper functions such as get_html_context and get_html_sidebars.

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
