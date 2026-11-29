---
version: 2
name: cross-cutting-before-writing-code-that-uses-1505
description: "Adoption of docs.provider_conf for Provider Documentation Configuration: Before Writing Code That Uses Versioned"
metadata:
  actual:
    adr_id: 1505212d-4b01-4a1c-a188-5901dc5db153
    status: accepted
    candidate_group_id: f2aa9c2d-a93b-4a8a-ac42-5979c9a01b5e
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Adoption of docs.provider_conf for Provider Documentation Configuration: Before Writing Code That Uses Versioned

Scope: applies to `providers/apache/drill/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration files across provider packages that inherit shared documentation defaults.

### Rules

- **R-1505212D-001** MUST: Before writing code that uses a versioned library associated with documentation processing, the consumer MUST inspect the repository lock artifact to determine and adhere to the exact resolved version.

### Verify

- Discover and execute the repository documentation build verification command to ensure documentation configuration imports resolve correctly.
- Discover and run the repository static analysis command to verify adherence to shared documentation module standards.

**Accept when:**

- Documentation build completes successfully without configuration resolution errors.
- Provider package metadata correctly reflects the ambient environment variable during documentation compilation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated documentation build validation in continuous integration workflows.
- Verified by: Peer review for changes touching provider documentation configurations.
- Violation handling: Continuous integration build failure blocking merge until documentation configuration complies with the shared module pattern.
- Exception process: Submit an architecture exception request to the documentation and build infrastructure maintainers.
</enforcement>
