---
version: 2
name: cross-cutting-provider-operators-operator-links-import-59fa
description: "Adopt airflow.providers.common.compat.sdk for Provider Operator and Link Integrations: Provider Operators Operator Links Import Runtime"
metadata:
  actual:
    adr_id: 59faf46a-ead7-4ce3-bc69-1ec4360abf1c
    status: accepted
    candidate_group_id: aa69fe9b-edc9-4508-b15d-28ee8166f9f3
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adopt airflow.providers.common.compat.sdk for Provider Operator and Link Integrations: Provider Operators Operator Links Import Runtime

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All operator implementations within provider integration packages.
- All operator link implementations persisting or retrieving task instance metadata in provider packages.

### Rules

- **R-59FAF46A-001** MUST: Provider operators and operator links MUST import runtime execution primitives and context structures exclusively from airflow.providers.common.compat.sdk and airflow.sdk rather than internal platform core namespaces.

### Verify

- Find and execute the repository test suite to verify provider operator execution and link resolution contracts.
- Execute the repository static analysis suite to verify that provider imports route exclusively through compatibility SDK modules.

**Accept when:**

- All provider operators successfully inherit from BaseOperator and delegate external operations to dedicated hook abstractions.
- All custom navigation links implement BaseOperatorLink and retrieve or persist link values via standard context and XCom mechanisms.
- Static analysis and test suites verify that imports route through the compatibility SDK modules without direct core internal couplings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis scanning imports in provider modules for direct references to non-SDK platform internals.
- Verified by: Automated test suite execution validating operator execution and link resolution contracts.
- Verified by: Peer code review for all new and modified provider components.
- Violation handling: Static analysis violations block pull request integration in automated pipelines.
- Violation handling: Code containing unapproved direct imports to internal core modules must be refactored to use the compatibility SDK before approval.
- Exception process: Exceptions must be documented with an architectural justification demonstrating that the compatibility SDK lacks a necessary capability.
- Exception process: Exception requests require review and sign-off by provider module maintainers before merge.
</enforcement>
