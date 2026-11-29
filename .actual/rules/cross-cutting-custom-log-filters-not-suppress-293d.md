---
version: 2
name: cross-cutting-custom-log-filters-not-suppress-293d
description: "Sphinx AutoAPI Logger Filtering Integration: Custom Log Filters Not Suppress Unhandled"
metadata:
  actual:
    adr_id: 293de3be-5727-4b5b-8874-45a630f0a1c1
    status: accepted
    candidate_group_id: 191f5c60-a9a5-459f-8f5a-48a94b978b75
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Sphinx AutoAPI Logger Filtering Integration: Custom Log Filters Not Suppress Unhandled

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation generation configuration modules that invoke Sphinx AutoAPI mappers.
- Build scripts configuring documentation log filters and template rendering extensions.

### Rules

- **R-293DE3BE-001** MUST_NOT: Custom log filters MUST NOT suppress unhandled exceptions or error-level diagnostics emitted by API documentation mappers.

### Verify

- Discover and run the repository documentation build verification command to ensure documentation generates without unexpected mapper warnings.
- Execute the repository code formatting and linting suite over documentation configuration modules.

**Accept when:**

- Documentation build execution completes with zero unfiltered mapper diagnostic warnings.
- All documentation configuration lint and verification checks pass in automated pipelines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration documentation build workflows
- Verified by: Pull request code review on documentation configuration changes
- Violation handling: Pull requests introducing unfiltered mapper log noise or missing filter attachments are blocked from merging.
- Exception process: Submit an architectural review request to documentation maintainers outlining specific mapper diagnostic needs.
</enforcement>
