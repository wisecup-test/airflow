---
version: 2
name: cross-cutting-engineers-implementing-modifying-documen-d26c
description: "sphinx_jinja Integration for Dynamic Schema Documentation Generation: Engineers Implementing Modifying Documentation Rendering Dependencies"
metadata:
  actual:
    adr_id: d26ca2cc-6057-427d-ae84-5cc8d9f21526
    status: accepted
    candidate_group_id: 96246f4e-599f-4e80-b0aa-148b5b2f664a
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# sphinx_jinja Integration for Dynamic Schema Documentation Generation: Engineers Implementing Modifying Documentation Rendering Dependencies

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation modules requiring programmatic template rendering from structured schemas

### Rules

- **R-D26CA2CC-001** MUST: Engineers implementing or modifying documentation rendering dependencies MUST inspect the project dependency lock artifact to resolve and verify the exact locked version of sphinx_jinja before integrating template hooks.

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
