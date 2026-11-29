---
version: 2
name: cross-cutting-trigger-cleanup-handlers-release-client-1765
description: "sync_to_async Concurrency Adapter for KafkaConsumerHook in BaseEventTrigger: Trigger Cleanup Handlers Release Client Connections"
metadata:
  actual:
    adr_id: 1765d3a0-bfea-4803-9073-b26f912a0cbd
    status: accepted
    candidate_group_id: 9a9b7f0d-fb5a-4ad1-96c2-f837c98e9513
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/triggers/**
---

# sync_to_async Concurrency Adapter for KafkaConsumerHook in BaseEventTrigger: Trigger Cleanup Handlers Release Client Connections

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/triggers/**`.

These rules are ALWAYS ACTIVE for:
- Event trigger classes subclassing BaseEventTrigger that integrate synchronous client hooks
- Trigger execution and cleanup methods running inside cooperative asynchronous event loops

### Rules

- **R-1765D3A0-001** MUST: Trigger cleanup handlers MUST release client connections by executing client close routines through sync_to_async wrappers.

### Verify

- Discover and execute the repository unit test runner targeting asynchronous trigger suites.
- Run the project static analysis and linting verification commands to validate asynchronous method signatures.

**Accept when:**

- All unit tests covering trigger execution, message handling, and cleanup pass without blocking the event loop.
- Static type and lint checks report zero errors for trigger coroutine signatures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing trigger coroutines on an event loop
- Verified by: Peer code review verifying that synchronous client calls are wrapped in sync_to_async adapters
- Violation handling: Pull requests containing unwrapped blocking I/O calls within trigger coroutines are rejected
- Exception process: Exceptions require documented architecture review demonstrating that an alternative non-blocking mechanism is used
</enforcement>
