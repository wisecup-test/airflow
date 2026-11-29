---
version: 2
name: cross-cutting-documentation-subsystem-register-referen-c323
description: "Adoption of sphinx.autoapi and sphinx_jinja Documentation Extension Protocols: Documentation Subsystem Register Reference Generation Plugins"
metadata:
  actual:
    adr_id: c3234b18-38bb-4345-93c2-a1d3a599ac34
    status: accepted
    candidate_group_id: 1d407691-0e18-481b-962c-2737dc0d7044
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Adoption of sphinx.autoapi and sphinx_jinja Documentation Extension Protocols: Documentation Subsystem Register Reference Generation Plugins

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration modules generating public and external API package references.
- Subsystems managing automated API mapping and custom documentation template rendering.

### Rules

- **R-C3234B18-001** MUST: The documentation subsystem MUST register reference generation plugins by appending extension identifiers to the documentation engine extension registry.

### Verify

- Discover the project documentation build script from repository configuration files and execute the build to verify extension loading.
- Discover the project static analysis and linting execution scripts to verify documentation configuration syntax and filter functions.

**Accept when:**

- Documentation generation completes successfully with zero unhandled extension errors.
- Automated API mapping logs are free from filtered benign diagnostic noise while surfacing genuine documentation errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration documentation build workflows.
- Verified by: Peer code review for changes to documentation configuration modules.
- Violation handling: Pull requests causing documentation build failures or unmanaged log noise are blocked until resolved.
- Exception process: Exceptions for temporary logging bypasses require written justification and approval from documentation maintainers.
</enforcement>
