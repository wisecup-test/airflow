---
version: 2
name: cross-cutting-developers-implementing-operators-client-5ebf
description: "External Client Boundary Encapsulation via HiveCliHook: Developers Implementing Operators Client Integrations Versioned"
metadata:
  actual:
    adr_id: 5ebf2acb-1f81-4ab5-b45c-b6747ac48610
    status: accepted
    candidate_group_id: 174a5221-0d2c-41ee-aa9a-1b3d32a06db2
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# External Client Boundary Encapsulation via HiveCliHook: Developers Implementing Operators Client Integrations Versioned

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, and transfer components within the provider package that execute queries or load data into Hive services.
- Internal client hook modules responsible for managing Hive client sessions, connection parameters, and process lifecycles.

### Rules

- **R-5EBF2ACB-001** MUST: Developers implementing operators or client integrations with versioned external dependencies MUST inspect the project lock artifact to verify the exact resolved version and validate that referenced APIs exist in documentation for that version prior to implementation.

### Verify

- Discover and run the project test runner for unit test suites covering client hook execution, operator lifecycle, and type mapping logic.
- Discover and execute the project static type checker and code quality linter to verify hook and operator interface compliance.

**Accept when:**

- All unit tests exercising HiveCliHook command assembly, temporary file management, and operator type mapping pass without errors.
- Static type analysis and linting checks succeed with zero type or structural contract violations across provider modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed in continuous integration pipelines verifying client hook invocations and type mapping contracts.
- Verified by: Mandatory architectural code reviews verifying that new operators do not bypass HiveCliHook for external client interactions.
- Violation handling: Pull requests attempting direct subprocess execution or bypassing HiveCliHook for Hive interactions will be rejected during code review.
- Violation handling: Static analysis and test failures blocking continuous integration will prevent merging non-compliant operator implementations.
- Exception process: Exceptions require documented architectural approval and submission of an alternative design record demonstrating why HiveCliHook is insufficient for the integration use case.
</enforcement>
