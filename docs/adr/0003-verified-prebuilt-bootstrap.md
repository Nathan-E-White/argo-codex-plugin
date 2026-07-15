# ADR 0003: Install verified prebuilt binaries through pinned npm

## Status

Accepted for planning.

## Context

Codex users on other machines should be able to install the plugin without a Go toolchain or local compilation. A floating installer or startup updater would weaken reproducibility and offline validation.

## Decision

Publish `argo-codex` as an exact-version npm bootstrap package. It downloads the matching prebuilt Go binary once, verifies the asset name, embedded SHA-256 manifest, GitHub build provenance, repository/workflow identity, and package/release version agreement, then installs atomically into an immutable OS user cache. `.mcp.json` pins the npm version. There are no startup update checks.

CI builds and attests release artifacts. The repository owner signs the release tag and checksum file with a dedicated release subkey before final publication. PGP verification is available but optional by default.

## Consequences

Users do not compile Go, and subsequent validation remains offline. The release process gains a manual signing checkpoint and must publish five platform builds, checksums, SBOMs, provenance, and notices in lockstep. Verification failure prevents installation.
