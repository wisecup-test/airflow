---
version: 2
name: a32a3813-f650-47e3-95bc-8d13a304855f-sync-to-async-concurrency-adapter-for-kafkaconsumerhook-in-baseeventtrigger-trigger-implementations-subclassing-baseeventtrigger-that-utilize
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

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/triggers/**`

## Context

- Asynchronous event triggers executing within triggerer runtimes require non-blocking execution to allow a single event loop to service multiple concurrent triggers.
- The KafkaConsumerHook and underlying consumer interfaces provide synchronous blocking methods for connection instantiation, polling, committing offsets, and closing connections.
- The AwaitMessageTrigger adapts these synchronous blocking operations into coroutines using sync_to_async wrappers to prevent blocking the asynchronous event loop.
- Static analysis observes this concurrency adaptation pattern within a single trigger implementation file, indicating an isolated integration bridge.

## Problem Statement

Asynchronous trigger runners execute concurrent event triggers on a cooperative event loop. When integrating client libraries that provide only synchronous, blocking I/O calls for message polling and connection management, direct invocation blocks the event loop thread, preventing other concurrent triggers from progressing. The trigger must bridge synchronous client calls into asynchronous coroutines without stalling cooperative event scheduling.

## Decision

- **R-A32A3813-001** MUST: Trigger implementations subclassing BaseEventTrigger that utilize synchronous clients MUST wrap all blocking invocations including connection acquisition, polling, offset management, and termination using sync_to_async adapters.

## Policy Block

In scope:

- Event trigger classes subclassing BaseEventTrigger that integrate synchronous client hooks
- Trigger execution and cleanup methods running inside cooperative asynchronous event loops

Out of scope:

- Native asynchronous client integrations providing native coroutine interfaces
- Synchronous execution operators running within dedicated worker processes

## Rationale

- Wrapping synchronous calls with sync_to_async offloads blocking I/O operations to an execution thread pool, preserving event loop responsiveness for concurrent trigger tasks.
- Reusing existing synchronous client hooks via functional adapters avoids duplicating client configuration logic across separate synchronous and asynchronous implementations.
- Explicitly wrapping teardown routines in cleanup ensures that connection termination is scheduled properly during trigger lifecycle teardown.

## Consequences

Positive:

- Prevents blocking I/O operations from stalling the shared cooperative event loop across concurrent triggers.
- Enables direct reuse of established synchronous client hooks and configuration mechanisms without requiring dedicated asynchronous drivers.
- Ensures graceful client shutdown and resource cleanup through asynchronous trigger lifecycle methods.

Negative:

- Introduces thread context switching overhead for every adapted client invocation.
- Increases call stack complexity and debugging difficulty when tracing exceptions across thread-to-async boundaries.
- Relies on thread pool capacity, which can become saturated under heavy concurrent polling loads.

## Alternatives

- Native Asynchronous Client Library (rejected)
  Rejected because: Requires introducing a distinct asynchronous driver dependency and maintaining duplicate connection configurations alongside existing synchronous hooks.
  When valid: When a fully supported, production-grade native asynchronous client is available and standardized across the provider suite.
- Direct Blocking Invocations on the Event Loop (rejected)
  Rejected because: Blocks the event loop thread during network I/O, preventing all other concurrent triggers in the process from executing.
  When valid: Never valid in a cooperative asynchronous event loop runtime.

## Risks

- Thread pool exhaustion if numerous triggers execute concurrent blocking calls through the adapter simultaneously.
  Mitigation: Tune worker thread pool parameters and enforce appropriate polling intervals with asynchronous sleep between poll attempts.
  Owner: Engineering Team
- Failure to close client connections properly if cleanup routines raise unhandled exceptions during shutdown.
  Mitigation: Encapsulate cleanup invocations in defensive exception handling blocks that log warnings without halting runner teardown.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Wrap client acquisition, polling, and commit operations with sync_to_async within the trigger run method before entering the polling loop.
- Pair non-zero polling intervals with asynchronous sleep calls rather than synchronous sleep calls to yield execution time slices to the event loop.

## Continuation Context

Verify commands:

- Discover and execute the repository unit test runner targeting asynchronous trigger suites.
- Run the project static analysis and linting verification commands to validate asynchronous method signatures.

Accept when:

- All unit tests covering trigger execution, message handling, and cleanup pass without blocking the event loop.
- Static type and lint checks report zero errors for trigger coroutine signatures.

## Enforcement

- Verified by: Automated test suites executing trigger coroutines on an event loop
- Verified by: Peer code review verifying that synchronous client calls are wrapped in sync_to_async adapters
- Violation handling: Pull requests containing unwrapped blocking I/O calls within trigger coroutines are rejected
- Exception process: Exceptions require documented architecture review demonstrating that an alternative non-blocking mechanism is used
