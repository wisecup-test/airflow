---
version: 2
name: cross-cutting-components-interacting-webhdfs-endpoints-a0ea
description: "Adoption of hdfs Client Library for WebHDFS Integration: Components Interacting Webhdfs Endpoints Use Hdfs"
metadata:
  actual:
    adr_id: a0eae007-9aee-4e88-8363-e9ce12bbea0a
    status: accepted
    candidate_group_id: e50edbb1-7bcb-40cc-a96d-925dc1c2103f
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# Adoption of hdfs Client Library for WebHDFS Integration: Components Interacting Webhdfs Endpoints Use Hdfs

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- All hook and sensor modules providing connectivity, status checks, and data movement with WebHDFS endpoints.
- Tasks requiring Kerberos-authenticated or insecure HTTP/HTTPS communication with HDFS clusters.

### Rules

- **R-A0EAE007-001** MUST: Components interacting with WebHDFS endpoints MUST use the hdfs client library encapsulated within dedicated hook and sensor abstractions rather than issuing direct HTTP calls or using ad-hoc client implementations.

### Verify

- Run the project test runner targeting provider modules to verify hook and sensor WebHDFS behavior against mock endpoints.
- Execute repository lint and architectural rule checks to ensure external WebHDFS client libraries are only imported within approved hook boundaries.

**Accept when:**

- All components interacting with WebHDFS resolve connections through designated hook abstractions utilizing the hdfs client library.
- Automated test suites pass without unmanaged HTTP client calls or direct un-encapsulated socket connections in task execution paths.
- Security authentication modes correctly instantiate KerberosClient or InsecureClient instances matching the active environment configuration.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks enforcing hook usage and prohibiting direct external client instantiations outside provider modules.
- Verified by: Integration test suites verifying connection probing, authentication mode branching, and file status retrieval against mock endpoints.
- Verified by: Peer review on all contributions touching WebHDFS sensors or hooks.
- Violation handling: Code reviews block merge requests containing ad-hoc HTTP calls or un-encapsulated filesystem client invocations for WebHDFS.
- Violation handling: Static analysis flags direct third-party client imports outside approved hook boundaries.
- Violation handling: Flagged implementations must refactor logic into the standardized WebHDFSHook abstraction.
- Exception process: Submit an architectural review request detailing the cluster constraints that necessitate non-standard WebHDFS access.
- Exception process: Obtain approval from integration maintainers before introducing any alternate transport or client dependency.
- Exception process: Document deviations within workflow definitions alongside planned migration paths to standard hook abstractions.
</enforcement>
