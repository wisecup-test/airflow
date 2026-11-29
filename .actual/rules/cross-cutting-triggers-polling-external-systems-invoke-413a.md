---
version: 2
name: cross-cutting-triggers-polling-external-systems-invoke-413a
description: "sync_to_async Concurrency Adapter for KafkaConsumerHook in BaseEventTrigger: Triggers Polling External Systems Invoke Asynchronous"
metadata:
  actual:
    adr_id: 413a6207-5548-41d4-92a8-94fecc85ff26
    status: accepted
    candidate_group_id: 9a9b7f0d-fb5a-4ad1-96c2-f837c98e9513
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/triggers/**
---

# sync_to_async Concurrency Adapter for KafkaConsumerHook in BaseEventTrigger: Triggers Polling External Systems Invoke Asynchronous

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/triggers/**`.

These rules are ALWAYS ACTIVE for:
- Event trigger classes subclassing BaseEventTrigger that integrate synchronous client hooks
- Trigger execution and cleanup methods running inside cooperative asynchronous event loops

### Rules

- **R-413A6207-001** SHOULD: Triggers polling external systems SHOULD invoke asynchronous sleep between consecutive empty poll iterations to yield execution to the event loop.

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
