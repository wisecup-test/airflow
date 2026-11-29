---
version: 2
name: 8954293f-219c-40f2-a301-15e1747c2bf2-apache-kafka-integration-via-standardized-provider-public-contracts-asynchronous-triggers-extending-baseeventtrigger-messagequeuetrigger-that
description: "Apache Kafka Integration via Standardized Provider Public Contracts: Asynchronous Triggers Extending Baseeventtrigger Messagequeuetrigger That"
metadata:
  actual:
    adr_id: 8954293f-219c-40f2-a301-15e1747c2bf2
    status: accepted
    candidate_group_id: 40131abe-3129-446d-8f5f-d8e7d622165c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Apache Kafka Integration via Standardized Provider Public Contracts: Asynchronous Triggers Extending Baseeventtrigger Messagequeuetrigger That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/**`

## Context

- Distributed data pipelines require resilient integration with Apache Kafka for event-driven orchestration, message production, topic administration, and message consumption.
- Orchestration workflows running in resource-constrained environments require deferrable triggers that poll message streams without occupying dedicated execution worker slots.
- Consuming from partition-based logs requires flexible offset commit cadences to support at-least-once, at-most-once, and transactional processing guarantees.
- External cloud and managed service environments demand dynamic authentication token injection within standard client connection configurations.

## Problem Statement

Interacting directly with Kafka client libraries inside individual pipeline tasks leads to duplicated connection setup, unmanaged worker-slot starvation during long-polling operations, inconsistent offset commit semantics, and fragmented authentication handling across distributed environments.

## Decision

- **R-8954293F-001** MUST: Asynchronous triggers extending BaseEventTrigger or MessageQueueTrigger that poll synchronous Kafka clients MUST wrap consumer polling, consumer instantiation, and offset committing operations with synchronous-to-asynchronous bridge utilities.

## Policy Block

In scope:

- All workflow tasks, sensors, triggers, and hooks that produce to, consume from, or administer Apache Kafka clusters and topics.
- Event-driven queue watchers and asset triggers integrating Apache Kafka streams into workflow scheduling.

Out of scope:

- Direct database ingestion or non-streaming batch storage integrations that do not interact with Apache Kafka brokers.
- Internal core orchestration scheduler loops that do not interface with external messaging providers.

## Rationale

- Encapsulating Kafka client interactions within specialized hooks ensures consistent connection resolution, UI configuration rendering, and unified authentication token generation.
- Providing dedicated deferrable triggers frees workflow worker capacity by moving continuous partition polling into lightweight asynchronous event loops.
- Exposing both single-message and batch processing execution modes with configurable commit cadences prevents message loss and allows pipeline authors to optimize throughput according to workload demands.
- Implementing standard messaging provider interfaces allows Kafka topics to serve as first-class triggers for event-based asset scheduling.

## Consequences

Positive:

- Standardizes Apache Kafka interaction patterns across workflow operators, sensors, and asset triggers using uniform connection identification.
- Releases worker compute resources by delegating long-running message consumption checks to asynchronous deferrable triggers.
- Guarantees deterministic offset management by supporting customizable commit cadences across individual messages, batches, and task completion boundaries.
- Integrates Kafka topics seamlessly into event-driven asset scheduling and common messaging trigger architectures.

Negative:

- Asynchronous trigger implementations incur computational overhead from threading adapters required to bridge synchronous consumer client calls into event loop coroutines.
- Dual configuration paths across connection payloads and operator parameters introduce potential runtime discrepancies if automatic commit flags diverge from operator commit cadences.
- Subclassing specialized hooks and triggers increases maintenance surface across multiple abstraction layers.

## Alternatives

- Direct client invocation without provider hook abstractions (rejected)
  Rejected because: Bypasses centralized connection management, authentication resolution, and UI metadata rendering, leading to fragmented credential handling and inconsistent error translation across tasks.
  When valid: Valid only in isolated standalone scripts that operate completely outside orchestration workflow boundaries.
- Synchronous continuous worker-slot polling sensors (rejected)
  Rejected because: Consumes dedicated execution worker slots indefinitely while awaiting sparse event streams, creating resource starvation across the orchestration cluster.
  When valid: Valid only in legacy environments lacking asynchronous trigger execution engines.
- Generic messaging queue provider abstraction without Kafka-specific triggers (rejected)
  Rejected because: Fails to provide specialized Kafka consumer configurations, topic regular expression subscriptions, and precise manual offset commit management.
  When valid: Valid when interacting with protocol-agnostic message brokers that do not expose partition-level log semantics.

## Risks

- Inadvertent automatic offset commitment may occur if connection configuration defaults clash with operator commit cadence expectations.
  Mitigation: Enforce pre-execution validation checks that warn or adjust settings when connection auto-commit defaults conflict with explicit operator commit cadences.
  Owner: engineering team
- Synchronous polling operations inside asynchronous triggers may block the event loop if not properly bridged to background worker threads.
  Mitigation: Wrap synchronous client poll, commit, and close operations with synchronous-to-asynchronous bridge utilities within trigger run and cleanup routines.
  Owner: engineering team
- Cluster connection failures during deferred trigger polling could lead to uncaught trigger exceptions and stalled workflows.
  Mitigation: Use centralized hook connection validation methods to verify bootstrap server connectivity and cluster metadata prior to task execution.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing asynchronous triggers against synchronous consumer clients, ensure consumer closing routines are wrapped in asynchronous cleanup blocks to avoid leaving consumer groups in rebalance states.
- Ensure custom message transformation callables supplied as dot-notation strings are resolvable by module loader utilities at execution time.
- Align connection dictionary parameter configurations with chosen operator commit cadences to prevent unintended automatic offset commits during message processing.

## Continuation Context

Verify commands:

- Discover the project verification script from the repository manifest and execute the test suite targeting the Kafka provider contracts.
- Execute the repository linting and static analysis tool discovered from the project configuration to validate type contracts and interface adherence.
- Execute the integration test runner discovered from the repository automation scripts to confirm connection validation and trigger deferral flows.

Accept when:

- All unit and integration tests covering Kafka hooks, operators, sensors, and triggers pass without errors.
- Type checking confirms all public provider classes conform to their base class interface contracts.
- Trigger deferral, message consumption, and offset commitment workflows execute according to configured cadences without unhandled consumer exceptions.

## Enforcement

- Verified by: Automated integration and unit test suites verifying interface compliance across provider hooks, operators, and triggers.
- Verified by: Static analysis and type checking ensuring adherence to base hook and operator contracts.
- Verified by: Mandatory peer code review for any new or modified streaming integration components.
- Violation handling: Pull requests introducing direct client usage without provider hooks are blocked by automated review gates.
- Violation handling: Static analysis warnings for unvalidated offset commit configurations fail pre-merge validation builds.
- Violation handling: Components failing trigger serialization or cleanup contracts are rejected during integration testing.
- Exception process: Submit an architecture RFC describing technical limitations that prevent using standard provider hooks or operators.
- Exception process: Obtain approval from the integration architecture team and maintainers of the event streaming provider package.
- Exception process: Document approved exceptions and migration plans in the task repository metadata.
