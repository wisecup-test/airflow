---
version: 2
name: 266612ff-e83a-46a1-930b-dcf05a1b4f7e-encapsulation-of-apache-hive-protocol-communication-via-airflow-providers-apache-hive-hooks-hive-prior-referencing-extending-external-a8e9c1b717030223
description: "Encapsulation of Apache Hive Protocol Communication via airflow.providers.apache.hive.hooks.hive: Prior Referencing Extending External Provider Integrations"
metadata:
  actual:
    adr_id: 266612ff-e83a-46a1-930b-dcf05a1b4f7e
    status: accepted
    candidate_group_id: 43d6ad2f-37bd-46f3-9a76-9691b449b227
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Encapsulation of Apache Hive Protocol Communication via airflow.providers.apache.hive.hooks.hive: Prior Referencing Extending External Provider Integrations

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Components integrating with Apache Hive require coordination across distinct communication protocols including the Hive Metastore Thrift protocol, the Hive Server 2 Thrift service, and the Hive command-line execution interface.
- Direct protocol handling inside task execution classes couples scheduling primitives with connection initialization, credential resolution, and network retry logic.
- Establishing a dedicated hook module isolates driver interactions and connection configurations behind uniform interface contracts.

## Problem Statement

Directly binding operator and sensor classes to underlying execution transports or Thrift RPC endpoints creates divergent connection-management logic, prevents consistent authentication resolution, and hinders the testability of task scheduling primitives.

## Decision

- **R-266612FF-001** MUST: Prior to referencing or extending external provider integrations, consumers MUST inspect the project lock and resolution artifacts to identify the exact resolved dependency versions and verify API contract compatibility against official documentation.

## Policy Block

In scope:

- All operators, sensors, and transfer components within the Apache Hive integration package.
- Tasks coordinating metadata checks or data movement involving Apache Hive infrastructure.

Out of scope:

- Operators communicating with relational stores or storage targets without interaction with Apache Hive.
- Asset URI utilities that do not execute runtime client calls or transport connections.

Exceptions:

- **EXC-20-001** Direct database metastore querying is required to bypass sub-optimal Thrift query generation on subpartitioned tables.
  Approval: Architecture review team
  Documentation: Document rationale and query structure directly in the sensor class definition.

## Rationale

- Enforcing hook delegation centralizes connection parameter management, credential injection, and transport lifecycle logic in dedicated abstractions.
- Abstracting Thrift client protocols and CLI execution routines into HiveMetastoreHook, HiveServer2Hook, and HiveCliHook allows operators and sensors to focus exclusively on workflow execution logic.
- Standardizing interaction contracts enables mock-driven unit testing of operators and sensors without spinning up live cluster infrastructure.

## Consequences

Positive:

- Decouples task scheduling and execution logic from protocol-specific RPC and CLI transport mechanisms.
- Unifies connection identifier resolution, authentication schemes, and configuration passing across all Hive tasks.
- Enables comprehensive unit testing of operators and sensors through mockable hook boundaries.

Negative:

- Introduces an indirection layer that requires updating hook methods when external service APIs evolve.
- Transfers involving intermediate file staging incur local storage input-output overhead for large data volumes.

## Alternatives

- Direct Client Instantiation in Operators (rejected)
  Rejected because: Directly opening Thrift connections or spawning CLI subprocesses within operator execution methods duplicates connection handling, scatters authentication configuration, and complicates unit testing.
  When valid: Only in single-use lightweight scripts operating outside the workflow execution framework.
- Unified Generic Database Hook (rejected)
  Rejected because: Generic database hooks fail to accommodate Hive-specific protocol requirements such as Metastore Thrift APIs, CLI parameter translation, and Hadoop queue management.
  When valid: When interacting with standard relational engines conforming strictly to ANSI SQL interfaces.

## Risks

- Hook API divergence or breaking changes across external provider updates can affect multiple dependent operators simultaneously.
  Mitigation: Pin external dependencies via repository lock resolution artifacts and validate contracts through automated test suites.
  Owner: Integration Engineering Team
- Intermediate temporary file creation during bulk transfers can lead to storage exhaustion on worker nodes handling large datasets.
  Mitigation: Provide configuration toggles for stream-based transfers or limit bulk file export operators to bounded dataset volumes.
  Owner: Data Platform Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Instantiate hook references lazily inside execution or poke methods to avoid establishing connections during task parsing or scheduler initialization.
- When performing inter-system data transfers, ensure temporary files are wrapped in managed context handlers to guarantee automatic cleanup following transfer completion.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the provider test suite covering operators, sensors, and transfers.
- Discover and run the static analysis and type checking utilities defined in the repository configuration to ensure adherence to hook interface contracts.

Accept when:

- All automated tests for Hive operators, sensors, and transfers pass successfully without direct client socket instantiation.
- Static type analysis confirms that all external Hive operations route through HiveMetastoreHook, HiveServer2Hook, or HiveCliHook.

## Enforcement

- Verified by: Automated continuous integration checks executing unit and integration test suites.
- Verified by: Static analysis and import linters verifying that provider operators import protocol clients only through designated hook modules.
- Verified by: Peer code review for all new operators, sensors, and transfer implementations.
- Violation handling: Pull requests containing direct client connections or bypassing hook abstractions will be blocked by automated checks and review gates.
- Violation handling: Violating code must be refactored to encapsulate client communication within appropriate hook classes.
- Exception process: Exceptions must be requested via an architectural review issue documenting the functional limitation of existing hooks and the specific query performance justification.
- Exception process: Approved exceptions require explicit documentation directly in the component definition explaining the bypass rationale.
