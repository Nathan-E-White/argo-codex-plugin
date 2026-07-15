# ADR 0002: Use a Go core with separate Argo version adapters

## Status

Accepted for planning.

## Context

The product must support current Argo 3.7.x and 4.0.x release lines. Their official Go packages and API generations differ. A generic schema-only validator would miss upstream semantic behavior, while reflection or conversion could disguise version disagreements.

## Decision

Build one Go module with a shared diagnostic and analysis core plus separate upstream adapters for exact Argo 3.7 and 4.0 releases. The configured Validation Target selects one adapter and an exact Kubernetes schema pair. Validation layers upstream types and offline lint, release schemas, Kubernetes OpenAPI, and local analysis in that order.

## Consequences

The CLI and MCP server ship as one compiled binary and reuse official upstream behavior. Supporting another Argo line requires an explicit adapter and test matrix. Upstream/schema disagreement is treated as an internal compatibility failure rather than silently converted.
