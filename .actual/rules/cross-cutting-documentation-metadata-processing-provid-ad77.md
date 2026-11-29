---
version: 2
name: cross-cutting-documentation-metadata-processing-provid-ad77
description: "Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Documentation Metadata Processing Provider Packages Use"
metadata:
  actual:
    adr_id: ad771342-72f6-4e96-961a-62d99a226f6c
    status: accepted
    candidate_group_id: fa3a3547-901f-4021-b7e2-85d5d74dd8b1
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Documentation Metadata Processing Provider Packages Use

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Provider documentation generation and configuration modules requiring provider metadata extraction.

### Rules

- **R-AD771342-001** MUST: Documentation metadata processing for provider packages MUST use the sphinx_exts.provider_yaml_utils module to extract and parse provider configuration data.

### Verify

- Discover and run the repository documentation build script to verify successful metadata processing.
- Discover and execute the project linter and test suite targeting documentation utility modules.

**Accept when:**

- The documentation build completes without errors or unhandled metadata parsing exceptions.
- Provider summary documentation accurately reflects the structured data extracted by sphinx_exts.provider_yaml_utils.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration documentation build checks.
- Verified by: Code review validation for any documentation configuration changes.
- Violation handling: Pull requests introducing duplicate provider parsing logic will be blocked until unified under the utility module.
- Exception process: Exceptions must be reviewed by the documentation maintainers and justified by unique schema requirements.
</enforcement>
