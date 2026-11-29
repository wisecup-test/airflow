---
version: 2
name: cross-cutting-trigger-implementations-subclassing-base-a32a
description: "sync_to_async Concurrency Adapter for KafkaConsumerHook in BaseEventTrigger: Trigger Implementations Subclassing Baseeventtrigger That Utilize"
metadata:
  actual:
    adr_id: a32a3813-f650-47e3-95bc-8d13a304855f
    status: accepted
    candidate_group_id: 9a9b7f0d-fb5a-4ad1-96c2-f837c98e9513
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/triggers/**
---

# sync_to_async Concurrency Adapter for KafkaConsumerHook in BaseEventTrigger: Trigger Implementations Subclassing Baseeventtrigger That Utilize

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/triggers/**`.

These rules are ALWAYS ACTIVE for:
- Event trigger classes subclassing BaseEventTrigger that integrate synchronous client hooks
- Trigger execution and cleanup methods running inside cooperative asynchronous event loops

### Rules

- **R-A32A3813-001** MUST: Trigger implementations subclassing BaseEventTrigger that utilize synchronous clients MUST wrap all blocking invocations including connection acquisition, polling, offset management, and termination using sync_to_async adapters.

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
