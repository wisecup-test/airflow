---
version: 2
name: cross-cutting-system-implement-out-process-dag-d8d5
description: "HashiCorp go-plugin DAG Bundle Contract Architecture: System Implement Out Process Dag Bundle"
metadata:
  actual:
    adr_id: d8d5e6d8-a1f5-4851-8b7e-34c609d3a00e
    status: accepted
    candidate_group_id: a5a5e46e-a87d-41de-a477-56792ab9d164
    evidence:
      source: deep
  scope:
    root: go-sdk
    paths:
      - bundle/bundlev1/**
      - dags/**
      - edge/**
      - example/bundle/**
      - internal/**
      - pkg/**
      - sdk/**
---

# HashiCorp go-plugin DAG Bundle Contract Architecture: System Implement Out Process Dag Bundle

Scope: applies to `go-sdk/bundle/bundlev1/**`, `go-sdk/dags/**`, `go-sdk/edge/**`, `go-sdk/example/bundle/**`, `go-sdk/internal/**`, `go-sdk/pkg/**`, `go-sdk/sdk/**`.

These rules are ALWAYS ACTIVE for:
- DAG bundle implementations providing task and DAG definitions to the Go SDK worker runtime.
- Out-of-process execution boundaries between the worker host and bundle plugins.

### Rules

- **R-D8D5E6D8-001** MUST: The system MUST implement out-of-process DAG bundle execution plugins using HashiCorp go-plugin gRPC contracts, exposing DagBundleServer and DagBundleClient interfaces to isolate task execution from the host runtime process.

### Verify

- Discover and run the test suite for plugin client and server contract implementations from the project repository configuration.
- Discover and execute the repository static analysis and linting checks to verify interface compliance.

**Accept when:**

- All plugin client and server test suites pass without contract mismatches or runtime panics.
- Subprocess lifecycle tests verify that plugins terminate cleanly upon host shutdown or context cancellation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated contract testing and integration test suites executed during continuous integration.
- Verified by: Architecture and code reviews for modifications to bundle interfaces or gRPC definitions.
- Violation handling: Build failures triggered when contract signatures or plugin registrations deviate from the defined interface.
- Violation handling: Rejection of pull requests that bypass the out-of-process plugin boundary.
- Exception process: Architectural review submission detailing performance or operational justification for alternative execution models, requiring approval from the core SDK maintainers.
</enforcement>
