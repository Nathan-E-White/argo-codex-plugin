# ADR 0004: Hand infrastructure requirements to OpenTofu

## Status

Accepted for planning.

## Context

Workflow authoring can expose needs for buckets, registries, identities, secret references, or other infrastructure. Generating those resources inside the Argo plugin would mix workflow semantics with infrastructure lifecycle and secret ownership.

## Decision

Emit a versioned, secret-free `OpenTofuRequirement` JSON contract that describes required capabilities, source locations, policy context, identity intent, and expected output reference shapes. Codex hands the contract to the `opentofu` skill in v1. Writing it to disk requires explicit user intent. If OpenTofu is unavailable, return the handoff and stop the infrastructure portion.

## Consequences

The Argo plugin never invents infrastructure names, literal secrets, or apply behavior. The initial integration is human- and Codex-mediated, but the stable contract can later support MCP composition without changing the domain boundary.
