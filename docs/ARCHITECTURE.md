# Architecture

## Scope

This document describes the current architecture boundary of the private implementation as of 2026-03-10.

The source code is not published in this repository. This document is therefore a boundary description, not a code walkthrough or public implementation reference.

## Public repository boundary

This repository is a public documentation repository.
It publishes documentation only.

It does **not** contain:

- runtime source code
- plugin manifests or plugin implementations
- CLI entrypoints
- daemon configuration
- policies, presets, or pipeline definitions
- test suites
- release artifacts

## Current implementation layers

### `invariant/`

The private implementation includes an internal runtime layer organized around the following package groups:

- `spec/` for contracts, descriptors, dependency models, and source models
- `load/` for manifest or filesystem loading and source abstractions
- `catalog/` for descriptor registration
- `exec/` for runtime, activation, lifecycle, and capabilities
- `api/` for service and policy abstractions
- `ops/` for daemon, host, supervisor, tracing, metrics, and worker support

### `plugin_packs/`

The private implementation includes plugin manifests and plugin implementations grouped under:

- `core`
- `run_factory`
- `research`

### `apps/run_factory/`

The product layer for repository workflows is organized into the following major areas:

- `application/` for native workflow execution and report mapping or rendering
- `bootstrap/` for service assembly
- `cli/` for operator commands
- `config/` for policies, presets, pipeline catalog, and pipeline definitions
- `domain/` for run and queue models
- `infrastructure/` for workers, queue backends, and run registry storage
- `interfaces/api/` for command handlers
- `interfaces/http/` for the HTTP control deck server and static UI assets
- `safety/` for input guardrails

## Service assembly boundary

The default Run Factory service assembly is based on a fixed manifest-selected stack from `plugin_packs/core` and `plugin_packs/run_factory`.

`plugin_packs/research` exists in the private tree but is not part of the default Run Factory assembly.

## Current workflow surface

The internal pipeline catalog currently accepts exactly three names:

- `repo_risk_review`
- `safe_patch_apply`
- `constrained_feature_impl_beta`

All three are currently routed as `native` execution paths.

The same catalog rejects several legacy names, including `safe_fix` and `feature_impl_beta`.

## Operator surfaces

The private implementation includes:

- a daemon entrypoint in `invariant.ops.daemon`
- a low-level CLI in `tools/invariant_cli.py`
- the main Run Factory CLI in `apps.run_factory.cli.main`
- an HTTP control deck server in `apps.run_factory.interfaces.http.control_deck_server`

These surfaces are not published in this repository.
It is not self-hostable from this repository.

## Security boundary

The private codebase treats capabilities as policy and API boundaries, not a complete sandbox or security boundary.

Any stronger isolation for untrusted code would need to come from external isolation layers.

## Known incomplete runtime areas

The following loader types exist in the private tree but remain stub implementations:

- `EntrypointSource`
- `ZipSource`
- `RemoteSource`
