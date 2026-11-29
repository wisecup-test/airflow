---
version: 2
name: cross-cutting-modules-not-read-sensitive-secrets-5b3a
description: "Runtime Environment Variable Ingestion via os.environ: Modules Not Read Sensitive Secrets Credentials"
metadata:
  actual:
    adr_id: 5b3a4b28-3fa0-407b-a1e4-8094931a8fec
    status: accepted
    candidate_group_id: e0a656e8-9133-49a8-b344-db62568d174c
    evidence:
      source: deep
  scope:
    root: chart
    paths:
      - docs/**
---

# Runtime Environment Variable Ingestion via os.environ: Modules Not Read Sensitive Secrets Credentials

Scope: applies to `chart/docs/**`.

These rules are ALWAYS ACTIVE for:
- Build and documentation generation scripts requiring environment-driven metadata or flags.

### Rules

- **R-5B3A4B28-001** MUST_NOT: Modules MUST NOT read sensitive secrets or credentials through unvalidated direct os.environ indexing without runtime fallback or validation controls.

### Verify

- grep -rn "os.environ" .

**Accept when:**

- Environment variable lookups succeed when required variables are present in the runtime process context.
- Process initialization fails predictably with clear diagnostic messages when mandatory configuration keys are absent.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis scanning for unhandled environment dictionary indexing.
- Verified by: Automated build pipeline verification across clean execution environments.
- Violation handling: Automated review checks flag unhandled environment indexing for remediation.
- Violation handling: Build failures block merge when required configuration environment parameters are missing.
- Exception process: Exceptions must be documented with an architectural justification approved by technical leads.
</enforcement>
