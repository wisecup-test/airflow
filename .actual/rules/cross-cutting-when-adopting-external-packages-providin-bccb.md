---
version: 2
name: cross-cutting-when-adopting-external-packages-providin-bccb
description: "Adopt uuid Module for Universal Entity Identification Across Persistence and API Boundaries: When Adopting External Packages Providing Specialized"
metadata:
  actual:
    adr_id: bccb18e1-378c-4393-a46c-2f88fad497ef
    status: accepted
    candidate_group_id: ff5dcc5e-8f7d-43df-bfc7-5e5ae3c9a01e
    evidence:
      source: deep
  scope:
    root: airflow-core
    paths:
      - src/airflow/**
---

# Adopt uuid Module for Universal Entity Identification Across Persistence and API Boundaries: When Adopting External Packages Providing Specialized

Scope: applies to `airflow-core/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- Surrogate primary keys and foreign key definitions within database entity models.
- Identifier parameters declared in REST API route handlers.
- Entity representation fields in request and response serialization schemas.
- Identity subjects and resource references in execution authentication tokens.

### Rules

- **R-BCCB18E1-001** MUST: When adopting external packages providing specialized UUID generation algorithms, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version prior to implementation.

### Verify

- Discover the project test runner and execute the automated test suite covering data model persistence and API schema serialization.
- Discover the repository static type analysis tool and run it across data models and route definitions to verify UUID typing compliance.

**Accept when:**

- All entity identifier attributes in data models and serialization schemas pass type checking with UUID typing.
- API route handlers validate input identifier path parameters as UUID instances and serialize them to standard UUID string representations.
- Database column specifications for primary and foreign entity keys use native UUID mappings without unvalidated string fallbacks.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static type analysis integrated into the continuous integration pipeline to verify UUID typing.
- Verified by: Schema validation checks confirming identifier column definitions in database migration manifests.
- Verified by: Code review verification ensuring route parameters and response schemas declare explicit UUID types.
- Violation handling: Automated pull request check failures when entity identifiers are declared as untyped values or generic strings.
- Violation handling: Rejection of database migrations that introduce auto-incrementing integer surrogate keys for core domain entities.
- Exception process: Submit an architectural exception request detailing the technical or external integration constraint requiring an alternative identifier structure.
- Exception process: Obtain approval from the technical architecture review team before committing non-UUID entity identifiers.
- Exception process: Document the non-standard identifier rationale and validation mapping directly within the module documentation.
</enforcement>
