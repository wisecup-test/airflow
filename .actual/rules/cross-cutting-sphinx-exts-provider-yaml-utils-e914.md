---
version: 2
name: cross-cutting-sphinx-exts-provider-yaml-utils-e914
description: "Internal Module Adoption: sphinx_exts.provider_yaml_utils: Documentation Configuration Components Import Use Sphinx"
metadata:
  actual:
    adr_id: e9141e98-a657-440b-a25f-a5d8f72895b1
    status: accepted
    candidate_group_id: 3cf26928-6fc4-4367-ab9b-3651fea71a05
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Internal Module Adoption: sphinx_exts.provider_yaml_utils: Documentation Configuration Components Import Use Sphinx

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules requiring provider metadata resolution and build context initialization.

### Rules

- **R-E9141E98-001** MUST: Documentation configuration components MUST import and use sphinx_exts.provider_yaml_utils to resolve provider metadata and configuration constants rather than implementing bespoke YAML parsing.

### Verify

- Discover the repository task automation definition and execute the configured documentation build target.
- Inspect the project testing script definitions and run the test suite covering documentation utilities.

**Accept when:**

- The documentation build target completes successfully without errors.
- Provider navigation contexts and metadata are properly populated in the generated documentation output.
- Log outputs remain free of suppressed autoapi mapper warnings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration documentation build checks.
- Verified by: Peer code review for changes to documentation configurations and helper utilities.
- Violation handling: Pull requests introducing hardcoded metadata or duplicate extraction logic will be rejected during review.
- Violation handling: Build pipeline failures caused by missing environment variables or broken helper imports block merges.
- Exception process: Exceptions must be submitted via architectural issue ticket and approved by the documentation maintainers.
</enforcement>
