# Argo Workflows Authoring and Validation

Language for a cluster-free Codex plugin that authors and validates rendered Argo Workflows documents.

## Language

**Argo Document Set**:
One or more rendered YAML or JSON documents selected for a single authoring, inspection, migration, or validation request.
_Avoid_: Chart, template source, repository

**Validation Target**:
The exact Argo Workflows patch release, Kubernetes patch release, policy profile, and strictness settings used to interpret an Argo Document Set.
_Avoid_: Latest version, cluster version

**Diagnostic**:
A deterministic finding with a stable code, severity, source location, evidence, confidence, and optional RFC 6902 patch suggestion.
_Avoid_: Log message, lint text

**Policy Profile**:
A named set of built-in, parameterized repository rules selected through `.argo-codex.yaml`.
_Avoid_: Arbitrary policy code, organization defaults

**External Reference**:
A workflow dependency whose definition is absent from the Argo Document Set, such as a referenced template or artifact source.
_Avoid_: Missing cluster object, broken reference

**Trusted External Declaration**:
A repository-owned assertion that a named External Reference exists outside the current Argo Document Set and may be treated as resolved for local analysis.
_Avoid_: Cluster lookup, implicit assumption

**OpenTofu Requirement**:
A secret-free, versioned JSON handoff describing infrastructure capabilities required by an Argo workflow without creating, naming, or applying infrastructure.
_Avoid_: Terraform plan, generated infrastructure

**Bootstrap Package**:
The pinned npm launcher that verifies provenance and installs the matching prebuilt `argo-codex` binary into an immutable user cache.
_Avoid_: JavaScript validator, auto-updater

**Release Gate**:
An evidence-backed condition that must pass before the coordinated plugin, CLI, MCP, npm, and archive version may advance.
_Avoid_: Target date, milestone promise
