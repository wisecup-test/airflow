---
version: 2
name: cross-cutting-provider-operator-classes-inherit-baseop-718d
description: "Adopt airflow.providers.common.compat.sdk for Provider Operator and Link Integrations: Provider Operator Classes Inherit Baseoperator Delegate"
metadata:
  actual:
    adr_id: 718d149c-e2fa-4142-a519-f8af1e7d3050
    status: accepted
    candidate_group_id: aa69fe9b-edc9-4508-b15d-28ee8166f9f3
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adopt airflow.providers.common.compat.sdk for Provider Operator and Link Integrations: Provider Operator Classes Inherit Baseoperator Delegate

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All operator implementations within provider integration packages.
- All operator link implementations persisting or retrieving task instance metadata in provider packages.

### Rules

- **R-718D149C-001** MUST: Provider operator classes MUST inherit from BaseOperator and delegate external cloud service operations to dedicated hook abstractions instantiated within the execute method.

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
