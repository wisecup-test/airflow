---
version: 2
name: cross-cutting-engineers-discover-ecosystem-lock-artifa-406d
description: "Adoption of @monaco-editor/react for Code Editing Interfaces: Engineers Discover Ecosystem Lock Artifact Verify"
metadata:
  actual:
    adr_id: 406d9a58-7e31-41b2-99bb-3bf789940217
    status: accepted
    candidate_group_id: e932463c-7aeb-4c27-aa9a-fca47649dfcc
    evidence:
      source: deep
  scope:
    root: airflow-core
    paths:
      - src/airflow/ui/src/**
---

# Adoption of @monaco-editor/react for Code Editing Interfaces: Engineers Discover Ecosystem Lock Artifact Verify

Scope: applies to `airflow-core/src/airflow/ui/src/**`.

These rules are ALWAYS ACTIVE for:
- All user interface components presenting interactive code, configuration, or structured text editing surfaces.
- Application theme providers coordinating color tokens with editor syntax themes.

### Rules

- **R-406D9A58-001** MUST: Engineers MUST discover the ecosystem lock artifact and verify the exact resolved version of the editor library before implementing or upgrading editor features.

### Verify

- Discover and execute the project unit and integration test suite to validate editor component behavior.
- Discover and execute the project static analysis and linting checks to confirm import and configuration compliance.

**Accept when:**

- The component test suite verifies that editor instances render and receive correct language and theme configurations.
- Worker bootstrapping completes without uncaught global runtime exceptions during editor initialization.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks detecting unauthorized third-party editor imports.
- Verified by: Code review verification of component wrappers and environment configuration lifecycles.
- Violation handling: Flag non-compliant code during automated linting and pull request reviews.
- Violation handling: Block pull request merges until unapproved editor components or direct global mutations are refactored into the centralized wrapper.
- Exception process: Submit an architectural change proposal detailing why an alternative text or code input mechanism is required for the specific view.
- Exception process: Obtain approval from frontend architectural leads prior to introducing unmanaged editing components.
</enforcement>
