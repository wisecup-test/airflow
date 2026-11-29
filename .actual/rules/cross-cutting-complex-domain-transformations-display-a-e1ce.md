---
version: 2
name: cross-cutting-complex-domain-transformations-display-a-e1ce
description: "openapi/requests/types.gen Internal Contract Module Adoption: Complex Domain Transformations Display Aggregations Compose"
metadata:
  actual:
    adr_id: e1ce783a-2224-4663-8feb-ff10af230648
    status: accepted
    candidate_group_id: a801354c-7903-4feb-92e8-39ee937f33e4
    evidence:
      source: deep
  scope:
    root: airflow-core
    paths:
      - src/airflow/**
---

# openapi/requests/types.gen Internal Contract Module Adoption: Complex Domain Transformations Display Aggregations Compose

Scope: applies to `airflow-core/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- Client presentation components, modal dialogs, status badges, and graphing utilities that consume or send backend API data
- Domain type definitions and client-side data transformation functions operating on service entities

### Rules

- **R-E1CE783A-001** SHOULD: Complex domain transformations and display aggregations SHOULD compose or extend the imported contract types from openapi/requests/types.gen rather than redefining structural properties.

### Verify

- echo 'Discover the project manifest and execute the designated type-checking script to verify contract conformance across all client modules.'
- echo 'Discover and run the project build validation command to verify that all imports from the generated contract module resolve correctly.'

**Accept when:**

- All client components importing from openapi/requests/types.gen compile without static type errors.
- The project build and type-checking scripts exit with return code zero during automated verification.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration type-checking and automated build verification passes.
- Verified by: Peer review checks ensuring new or modified UI components import contract types exclusively from openapi/requests/types.gen.
- Violation handling: Automated pull request checks fail when type inconsistencies or broken contract references are detected.
- Violation handling: Code reviews block merge of pull requests that introduce duplicate manual interface declarations for API entities.
- Exception process: Exceptions require architectural review and approval documented in an issue tracker with a planned migration timeline.
</enforcement>
