---
version: 2
name: cross-cutting-test-connection-implementation-encapsula-3c31
description: "BaseHook Connection Testing via AdminClient: Test Connection Implementation Encapsulate Client Network"
metadata:
  actual:
    adr_id: 3c319560-c9e3-40bc-8ec2-3a50fd55bda2
    status: accepted
    candidate_group_id: 3be89000-2cd5-4141-b4e5-77d51c46b04c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# BaseHook Connection Testing via AdminClient: Test Connection Implementation Encapsulate Client Network

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Hook classes extending BaseHook that manage communication with external broker clusters.
- Components implementing test_connection for runtime connectivity validation.

### Rules

- **R-3C319560-001** MUST: The test_connection implementation MUST encapsulate client network interactions through AdminClient list_topics within structured exception handling to return diagnostic messages rather than bubbling unhandled exceptions.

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
