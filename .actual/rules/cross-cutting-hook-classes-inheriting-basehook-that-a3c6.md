---
version: 2
name: cross-cutting-hook-classes-inheriting-basehook-that-a3c6
description: "BaseHook Connection Testing via AdminClient: Hook Classes Inheriting Basehook That Interface"
metadata:
  actual:
    adr_id: a3c6b728-e725-400a-afe9-16d29c0b74c4
    status: accepted
    candidate_group_id: 3be89000-2cd5-4141-b4e5-77d51c46b04c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# BaseHook Connection Testing via AdminClient: Hook Classes Inheriting Basehook That Interface

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Hook classes extending BaseHook that manage communication with external broker clusters.
- Components implementing test_connection for runtime connectivity validation.

### Rules

- **R-A3C6B728-001** MUST: Hook classes inheriting from BaseHook that interface with external clusters MUST implement test_connection returning a boolean and descriptive string tuple.

### Verify

- Discover and run the project test execution runner targeting hook connection testing modules.
- Discover and run the project code linter and type checker to verify test_connection signature compliance.

**Accept when:**

- The test_connection method returns a valid boolean and message tuple across successful probe and exception scenarios.
- All discovery-based static analysis and test runner suites exit cleanly without errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying hook interface contracts.
- Verified by: Peer code review for BaseHook subclass implementations.
- Violation handling: Pull requests lacking test_connection or proper exception handling are blocked from merging.
- Exception process: Hooks connecting to services that lack ping or metadata probing APIs may request an exemption via architectural review.
</enforcement>
