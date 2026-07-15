# Argo Workflows Codex Plugin

Planning repository for an Argo Workflows authoring-and-validation plugin for Codex.

The v1 product is deliberately narrow: help platform engineers author, inspect, migrate, and validate rendered Argo Workflows manifests without contacting a Kubernetes cluster. Tekton belongs to a separate repository and is not part of this project.

## Status

Planning only. No validator, MCP server, CLI, bootstrap package, or release automation has been implemented.

The accepted product and delivery plan is in [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md). Project language is defined in [CONTEXT.md](CONTEXT.md), with durable decisions in [docs/adr](docs/adr).

## Planned shape

- Codex plugin ID and router skill: `argo-workflows`
- Go executable and npm bootstrap package: `argo-codex`
- Repository configuration: `.argo-codex.yaml`
- Plugin root: `plugins/argo-workflows/`
- MCP transport: local `stdio`
- Supported Argo lines: exact pinned releases from 3.7.x and 4.0.x
- Supported resource kinds: `Workflow`, `WorkflowTemplate`, `CronWorkflow`, and `ClusterWorkflowTemplate`

## License

Original project code will be released under the Unlicense. Upstream licenses, notices, and provenance will remain attached to vendored schemas, fixtures, and generated indexes.
