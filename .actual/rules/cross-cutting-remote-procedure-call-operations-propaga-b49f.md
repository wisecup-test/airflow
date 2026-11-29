---
version: 2
name: cross-cutting-remote-procedure-call-operations-propaga-b49f
description: "google.golang.org/grpc Remote Procedure Call Integration: Remote Procedure Call Operations Propagate Context"
metadata:
  actual:
    adr_id: b49f000a-d79f-486d-93e4-521bbcb6f2aa
    status: accepted
    candidate_group_id: 18de2962-f355-48c9-8bce-e40459c59a7a
    evidence:
      source: deep
  scope:
    root: go-sdk
    paths:
      - bundle/bundlev1/bundlev1client/**
      - internal/protov1/**
---

# google.golang.org/grpc Remote Procedure Call Integration: Remote Procedure Call Operations Propagate Context

Scope: applies to `go-sdk/bundle/bundlev1/bundlev1client/**`, `go-sdk/internal/protov1/**`.

These rules are ALWAYS ACTIVE for:
- Components implementing remote inter-process plugin contracts and bundle communication layers
- Service endpoints and client adapters executing across decoupled runtime processes

### Rules

- **R-B49F000A-001** MUST: All remote procedure call operations MUST propagate context.Context as the first argument to govern lifecycle and cancellation.

### Verify

- Discover and run the project's dependency verification script to confirm that the resolved remote procedure call library aligns with the repository lock artifact.
- Discover and execute the project's static analysis suite to verify compliance with remote procedure call client and server registration standards.
- Discover and run the test suite covering bundle client communication to ensure remote procedure calls succeed under defined context deadlines.

**Accept when:**

- All inter-process bundle client operations resolve successfully via the configured remote procedure call transport.
- Remote calls gracefully handle timeout and cancellation when context cancellation triggers.
- Static analysis and repository test suites pass without reported violations or unimplemented stubs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing repository test and linting suites.
- Verified by: Peer code review verifying adherence to remote procedure call contract boundaries and error handling rules.
- Violation handling: Pull requests violating remote procedure call registration or context propagation rules must be blocked from merging until corrected.
- Violation handling: Unregistered service methods or improper status code usage flagged during automated checks trigger build failure.
- Exception process: Formal request submitted to the architecture review team detailing rationale and test isolation proof for alternative transport.
- Exception process: Document approved exceptions in the repository decision log.
</enforcement>
