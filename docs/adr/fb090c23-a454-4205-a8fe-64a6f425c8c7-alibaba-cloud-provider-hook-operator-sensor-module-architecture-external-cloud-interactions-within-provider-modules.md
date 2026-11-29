---
version: 2
name: fb090c23-a454-4205-a8fe-64a6f425c8c7-alibaba-cloud-provider-hook-operator-sensor-module-architecture-external-cloud-interactions-within-provider-modules
description: "Alibaba Cloud Provider Hook-Operator-Sensor Module Architecture: External Cloud Interactions Within Provider Modules"
metadata:
  actual:
    adr_id: fb090c23-a454-4205-a8fe-64a6f425c8c7
    status: accepted
    candidate_group_id: 9385dfbf-3600-46f2-9a8f-e17c0a91ecbb
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Alibaba Cloud Provider Hook-Operator-Sensor Module Architecture: External Cloud Interactions Within Provider Modules

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- Provider modules integrate orchestrator workflows with diverse external cloud services and distributed computing platforms.
- Directly invoking third-party software development kits within workflow operators couples workflow management to specific vendor client libraries and scatters credential handling across multiple components.
- Establishing a three-tier architecture separates connection and authentication management from workflow task scheduling and state polling.

## Problem Statement

Integrating third-party cloud services directly into orchestration task definitions creates brittle couplings, repeats authentication logic across tasks, and complicates unit testing and lifecycle cancellation.

## Decision

- **R-FB090C23-001** MUST: All external cloud interactions within provider modules MUST be separated into dedicated Hook classes inheriting from BaseHook, with Operators inheriting from BaseOperator and Sensors inheriting from BaseSensorOperator consuming services exclusively through Hook instances.

## Policy Block

In scope:

- Implementation of cloud service operators, sensors, and hooks within provider integration modules
- Components interacting with third-party cloud service endpoints and external SDKs

Out of scope:

- Core orchestration scheduling and internal engine components that do not interact with external cloud service APIs
- Utility modules providing purely local data transformation or string manipulation functions

## Rationale

- Separating concerns between Hook, Operator, and Sensor abstractions prevents tight coupling between workflow scheduling logic and external software development kit implementations.
- Encapsulating authentication, connection resolution, and client instantiation inside Hook components centralizes credential handling and connection parameter resolution.
- Employing cached property patterns for Hook references in Operators and Sensors eliminates redundant client instantiation across repeated lifecycle method invocations.

## Consequences

Positive:

- Standardizes external service integration across provider modules, ensuring consistent connection and error handling.
- Facilitates isolated unit testing by allowing Hook instances to be cleanly mocked in Operator and Sensor test suites.
- Ensures remote resources are reliably cleaned up on task termination through uniform cancellation lifecycle hooks.

Negative:

- Increases boilerplate code by requiring multiple coordinated classes for each external service action.
- Requires developers to maintain synchronization between state enumeration structures and external service status definitions.

## Alternatives

- Direct SDK instantiation within Operator execute methods (rejected)
  Rejected because: Bypasses centralized connection management, complicates credential handling, and entangles workflow execution logic with third-party client initialization.
  When valid: Prototyping isolated scripts that do not run within the orchestrator framework.
- Unified client operator combining hook connection logic and execution inside a single class (rejected)
  Rejected because: Violates separation of concerns, prevents code reuse across distinct operators and sensors sharing the same service connection, and hinders independent unit testing.
  When valid: Lightweight single-purpose integrations that have no corresponding sensors, transfers, or auxiliary operators.

## Risks

- Discrepancy between external cloud service status responses and internal terminal state enumerations leading to indefinite sensor polling.
  Mitigation: Maintain comprehensive terminal state collections and include fallback error handling when encountering unrecognized states.
  Owner: Provider Engineering Team
- Failure to terminate remote cloud workloads during task cancellation if cancellation logic is incomplete.
  Mitigation: Implement robust exception handling and validation in task termination lifecycle methods.
  Owner: Provider Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure that every Hook class defines standard connection attributes and extracts connection configuration via the framework connection retrieval interface.
- Define explicit state enumerations for asynchronous job statuses to ensure reliable terminal state detection during polling cycles.

## Continuation Context

Verify commands:

- test_runner=$(find . -maxdepth 3 -perm -111 -type f -name "*test*" | head -n 1); if [ -n "$test_runner" ]; then "$test_runner"; fi
- linter=$(find . -maxdepth 3 -perm -111 -type f -name "*lint*" | head -n 1); if [ -n "$linter" ]; then "$linter"; fi

Accept when:

- All provider integration tests pass when executing the discovered test suite
- All Hook, Operator, and Sensor classes adhere to base inheritance and cached property requirements without static analysis violations

## Enforcement

- Verified by: Continuous integration automated test suites
- Verified by: Static code analysis inspection
- Verified by: Peer review during code contribution workflows
- Violation handling: Pull requests containing provider components that bypass Hook abstractions or omit cancellation lifecycle methods will be blocked from merging until corrected.
- Exception process: Architectural exceptions require formal review and approval by provider integration maintainers with documented justification in the project issue tracker.
