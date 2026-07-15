# Argo Workflows Codex Plugin: v1 Project Plan

## Outcome

Ship a public Codex plugin that helps platform engineers author and validate rendered Argo Workflows manifests locally. The same deterministic Go core will serve five component skills, a read-only MCP server, and a standalone CLI. Validation must not depend on a cluster, kubeconfig, ambient global configuration, or runtime network access.

This document authorizes planning, not implementation.

## Product boundary

### In v1

- Author and validate `Workflow`, `WorkflowTemplate`, `CronWorkflow`, and `ClusterWorkflowTemplate` documents.
- Support exact, tested Argo 3.7.x and 4.0.x patch releases paired with exact Kubernetes patch releases.
- Author common `container`, `script`, `steps`, `dag`, `suspend`, and `containerSet` templates.
- Permit `resource`, `http`, and plugin templates only when the user explicitly requests them; mark experimental or version-gated behavior.
- Validate schemas, upstream semantics, graph and dataflow integrity, and optional built-in repository policy.
- Inspect schemas, analyze graphs, compare supported versions, explain diagnostics, and propose comment-preserving patches.
- Emit CLI JSON and SARIF using the same diagnostic model as MCP.
- Produce a secret-free `OpenTofuRequirement` handoff when workflow intent requires infrastructure.
- Distribute prebuilt binaries through a pinned npm bootstrap package and GitHub release assets.

### Outside v1

- Submitting, running, suspending, resuming, terminating, or deleting workflows.
- Kubernetes API access, kubeconfig use, cluster discovery, or live reference resolution.
- Executing Helm, Kustomize, Jsonnet, shell commands, or repository hooks.
- Arbitrary CEL, Rego, JavaScript, or user-supplied policy execution.
- Creating infrastructure, secrets, service accounts, buckets, registries, or credentials.
- Tekton support. Tekton remains a separate product and repository.

## Primary users

The primary user is a platform engineer maintaining reusable workflow definitions and repository policy. The secondary user is an application engineer adapting an existing workflow. Maintainers and early contributors are the first release audience.

## Product surfaces

### Codex skills

1. `argo-workflows` routes intent and explains the cluster-free boundary.
2. `argo-workflows-authoring` creates or patches rendered workflow documents.
3. `argo-workflows-validation` selects a Validation Target and interprets Diagnostics.
4. `argo-workflows-policy` configures and explains built-in policy profiles.
5. `argo-workflows-migration` compares exact supported versions and proposes bounded patches.

Skills edit repository files only after normal Codex user authorization. Authoring is patch-first: preserve comments, order, anchors, quoting, and unrelated formatting. Never invent infrastructure identifiers or literal secrets.

### MCP server

The local `stdio` MCP server exposes:

- `validate`
- `inspect_schema`
- `analyze_graph`
- `compare_versions`
- `explain_diagnostic`
- `list_capabilities`

Every tool is annotated read-only, non-destructive, and closed-world. Inputs may contain inline YAML or files under explicitly allowed roots. Canonical path checks must reject symlink escape. Tools cannot write files, execute commands, read kubeconfig, call Kubernetes, or access the network.

### CLI

The `argo-codex` binary exposes `validate`, `graph`, `schema`, `migrate`, `policy`, `explain`, `verify`, `cache`, `mcp`, and `version`. It has no cluster or run commands.

Graph output supports JSON, DOT, Mermaid, and terminal text. Machine-readable output is deterministic. Exit codes are:

| Code | Meaning |
|---:|---|
| 0 | Clean under the selected target and policy |
| 1 | Enabled validation errors |
| 2 | Invalid arguments or configuration |
| 3 | Unsupported Argo and Kubernetes version pair |
| 4 | Bootstrap or integrity failure |
| 5 | Internal compatibility or program failure |

## Validation architecture

Use one Go module with thin CLI and MCP adapters around internal deep modules. Maintain separate upstream adapters for Argo 3.7 and Argo 4.0; the configured exact version selects one adapter. Do not convert between upstream API generations or use reflection as a compatibility layer.

Validation proceeds in this order:

1. Decode against the selected upstream Go types and run the matching offline lint behavior.
2. Validate against unchanged release CRDs or OpenAPI material and a normalized committed index.
3. Validate Kubernetes fields against the exact paired Kubernetes OpenAPI data.
4. Run local graph, reference, dataflow, security, and enabled policy checks.

Disagreement between upstream types, offline lint, and pinned schemas is an internal compatibility failure, not a user diagnostic. Documentation examples are fixtures, never normative schemas.

Each Diagnostic carries a stable code such as `ARGO-SEM-0042`, severity (`error`, `warning`, or `note`), file and document identity, JSONPath and source span, evidence and related locations, confidence (`certain` or `heuristic`), and an optional RFC 6902 suggestion. Only enabled errors cause exit code 1. Ordering is a public deterministic contract.

Unresolved External References are warning or indeterminate by default. A Trusted External Declaration may resolve them locally. Strict completeness promotes unresolved references to errors. The validator never attempts cluster lookup.

## Configuration and bounds

`.argo-codex.yaml` is the only canonical repository configuration. The v1 schema accepts exact patch versions rather than ranges. It selects the Validation Target, allowed roots, policy profile, trusted external declarations, strictness, and lower resource limits.

Default request limits are 1,000 files, 25 MiB total, 5 MiB per file, 100 documents per file, 10,000 graph nodes, a 30-second deadline, and bounded diagnostics with an explicit truncation record. Configuration may lower defaults or raise them only within compiled hard ceilings.

## OpenTofu handoff

When authoring or validation reveals an infrastructure requirement, emit an `OpenTofuRequirement` JSON value containing a schema version, run ID, policy/profile context, source locations, namespace and service-account intent, required capabilities, and output reference shapes. It contains no secret values and makes no resource-name promise.

For v1, Codex hands this contract to the installed `opentofu` skill. Writing the contract to disk requires explicit user intent. If the OpenTofu plugin is unavailable, return the handoff and stop that portion of the workflow. A later MCP-to-MCP integration must consume the same contract rather than inventing a second boundary.

## Repository and plugin shape

The repository is a Codex marketplace wrapper:

```text
argo-codex-plugin/
  .agents/plugins/marketplace.json
  plugins/argo-workflows/
    .codex-plugin/plugin.json
    .mcp.json
    skills/
    cmd/
    internal/
    schemas/
    go.mod
  docs/adr/
  .github/
  README.md
  LICENSE
```

The plugin manifest starts at `0.1.0`, uses plugin ID `argo-workflows`, display name `Argo Workflows`, `./skills/`, and `./.mcp.json`. It declares interactive and write capabilities because Codex skills may propose repository edits; the MCP tools themselves remain read-only. Marketplace policy is `AVAILABLE` with authentication `ON_INSTALL`, category `Productivity`, and no app, hook, hosted, or product gate.

`.mcp.json` invokes `npx --yes argo-codex@<exact-version> mcp`. Plugin, CLI, MCP, npm package, and release archives share one coordinated SemVer release train.

## Distribution and supply chain

Release prebuilt archives for macOS arm64 and amd64, Linux arm64 and amd64, and Windows amd64. Windows arm64 is deferred. Each release includes checksums, SBOMs, provenance, notices, and optional PGP verification material.

The pinned unscoped npm package `argo-codex` is a bootstrap launcher, not the validator. It must:

1. Require its exact npm version to match the GitHub release tag.
2. Select an exact platform asset name.
3. Verify SHA-256 against an embedded release manifest.
4. Verify GitHub build provenance for the expected repository and workflow.
5. Rely on npm provenance tying the package to the same repository and commit.
6. Download to a temporary path and atomically rename only after verification.
7. Cache immutably by version, operating system, architecture, and checksum in the standard user cache.
8. Perform no update check at startup and fail closed on verification failure.

`cache list`, `cache verify`, and `cache prune` are explicit maintenance commands. Old versions remain until pruned.

The repository owner is the sole v1 release maintainer. CI builds, tests, generates SBOMs, checksums, and attestations, then prepares a draft. The maintainer signs the Git tag and `SHA256SUMS` locally with an offline primary key and dedicated release subkey. Only after that checkpoint may npm publication and GitHub release finalization proceed. PGP is available through `install --require-pgp` and `verify --pgp`, but is not mandatory for the default bootstrap path.

Original code uses the Unlicense. Preserve Apache-2.0 and other upstream notices in `THIRD_PARTY_NOTICES`, `LICENSES/`, schema provenance records, retained example headers, and release bundles.

## Test strategy

No test requires a cluster. Build the evidence suite from:

- Curated fixtures across all four resource kinds and both supported Argo lines.
- Pinned upstream examples with retained provenance and licenses.
- Golden diagnostics, graph output, JSON, SARIF, and patch suggestions.
- Property tests for DAG and reference resolution.
- MCP, CLI, and SARIF parity tests against the same core result.
- Schema, normalized-index, and provenance snapshots.
- Go race tests and package-boundary tests.
- Bootstrap tests for every supported platform target, cache behavior, corruption, provenance mismatch, and atomic installation.
- Fresh-machine local marketplace installation proof.

## Gate-based delivery plan

### Gate 1: repository and contracts

- Marketplace wrapper and plugin scaffold validate.
- Glossary, ADRs, `.argo-codex.yaml` schema, Diagnostic schema, and `OpenTofuRequirement` schema are reviewed.
- Resource limits, deterministic ordering, and filesystem boundary have contract tests.

### Gate 2: dual-version validation core

- Exact Argo and Kubernetes version pairs are pinned with provenance.
- Separate 3.7 and 4.0 adapters pass upstream type and offline-lint fixtures.
- All four resource kinds and common stable template types validate.
- Schema disagreements fail as internal compatibility errors.

### Gate 3: product surfaces

- Five skills route correctly and respect the authoring boundary.
- MCP, CLI JSON, and SARIF produce equivalent diagnostics.
- Graph and migration outputs are deterministic.
- OpenTofu handoff validates and contains no secrets.

### Gate 4: distribution and supply chain

- Five platform binaries build reproducibly enough for attestation and carry SBOMs.
- npm bootstrap verifies version, asset, checksum, GitHub provenance, and atomic cache installation.
- Tag and checksum PGP signing checkpoint is documented and rehearsed.
- Thin GitHub Action pins and runs the released CLI and can upload SARIF.

### Gate 5: release candidate

- Fixture, property, contract, race, packaging, and corruption tests pass.
- Validation remains offline with no cluster, kubeconfig, or network access.
- Fresh local Codex marketplace installation succeeds on a clean machine profile.
- Source, plugin, archives, npm package, notices, checksums, attestations, and optional PGP material agree on one version.
- README, contributor material, and kickoff deck contain no placeholders or unsupported claims.

## v1 acceptance criteria

The release is ready only when all five gates pass and evidence shows:

- The four stable Argo resource kinds can be authored and validated for exact supported 3.7.x and 4.0.x targets.
- Common stable template types work across the supported version matrix.
- MCP, CLI, JSON, SARIF, and explanation surfaces agree.
- Ordinary validation reads no cluster state, kubeconfig, or network resource.
- The OpenTofu handoff validates and is secret-free.
- Bootstrap succeeds for all five platform targets and fails closed when integrity or provenance is wrong.
- Release artifacts contain the promised provenance, checksums, SBOMs, notices, and optional PGP verification path.
- A fresh Codex installation can add the local marketplace and start the pinned MCP command without compiling Go.

## Implementation start condition

Implementation begins only after the owner approves this plan and its ADRs as the baseline. Work should then proceed gate by gate, with each gate producing reviewable evidence before the next one expands the product surface.
