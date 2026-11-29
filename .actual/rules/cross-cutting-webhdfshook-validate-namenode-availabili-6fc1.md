---
version: 2
name: cross-cutting-webhdfshook-validate-namenode-availabili-6fc1
description: "hdfs Library Integration via WebHDFSHook: Webhdfshook Validate Namenode Availability Performing Socket"
metadata:
  actual:
    adr_id: 6fc18654-1482-4ef8-9dcb-430b9a0fd041
    status: accepted
    candidate_group_id: 10ee66a9-29b8-4731-8951-fb3adbd8e6f1
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# hdfs Library Integration via WebHDFSHook: Webhdfshook Validate Namenode Availability Performing Socket

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- Components within the HDFS provider interacting with the WebHDFS REST interface
- Sensors and operators verifying file and directory presence on HDFS clusters

### Rules

- **R-6FC18654-001** MUST: WebHDFSHook MUST validate NameNode availability by performing socket connection checks across configured hosts before establishing an active client session.

### Verify

- Discover and execute the test runner configured in the repository to validate hook connection failover and sensor polling logic.
- Discover and execute project static type checking and linting tools to verify interface conformity across provider modules.

**Accept when:**

- All automated test cases for WebHDFSHook and related sensors pass successfully without transport or authentication failures.
- Static type analysis confirms correct typing signatures across all hook and sensor interface boundaries.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit and integration test suites validating hook connection failover and sensor polling.
- Verified by: Static analysis and linting checks enforcing hook encapsulation boundaries.
- Verified by: Peer code reviews verifying provider interface compliance.
- Violation handling: Pull requests that instantiate client libraries directly without WebHDFSHook abstraction are blocked during code review.
- Violation handling: Static analysis failures prevent merging into main release branches.
- Exception process: Architectural exception requests must be submitted through an architectural review proposal and approved by maintainers.
</enforcement>
