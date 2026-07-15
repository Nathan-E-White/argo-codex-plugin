# ADR 0001: Keep v1 offline and cluster-free

## Status

Accepted for planning.

## Context

Argo Workflows tooling often grows from manifest validation into cluster operations. That would require kubeconfig handling, authorization, live-state semantics, and destructive-operation controls unrelated to the first product need.

## Decision

V1 authors and validates rendered YAML or JSON only. It does not contact Kubernetes, read kubeconfig, resolve live objects, execute renderers, or operate workflows. MCP tools are read-only and accept inline content or files confined to declared roots. Codex skills may edit files only through the normal user-authorized Codex workflow.

## Consequences

Validation is deterministic and usable in editors, CI, and disconnected environments. External references can remain indeterminate unless declared trusted. Operations, runtime truth, and renderer execution require separate future decisions rather than accidental expansion.
