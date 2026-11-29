---
version: 2
name: cross-cutting-components-integrating-provider-document-fb5a
description: "Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Components Integrating Provider Documentation Utilities Access"
metadata:
  actual:
    adr_id: fb5aa60d-3bcc-4afc-a28c-b18cf52a0b8a
    status: accepted
    candidate_group_id: fa3a3547-901f-4021-b7e2-85d5d74dd8b1
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Components Integrating Provider Documentation Utilities Access

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Provider documentation generation and configuration modules requiring provider metadata extraction.

### Rules

- **R-FB5AA60D-001** SHOULD: Components integrating provider documentation utilities SHOULD access shared constants via the dedicated documentation constants module rather than hardcoding configuration values.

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
