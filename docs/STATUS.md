# Status

## Publication status

As of 2026-03-10, this repository publishes documentation only.

It does **not** publish:

- source code
- installable packages
- CLI or daemon entrypoints
- configs, presets, or pipeline definitions
- test suites
- runnable demo artifacts

## Current private implementation

The private implementation currently includes the following major areas:

| Area | Description |
| --- | --- |
| Runtime root | `invariant/` exists with `spec`, `load`, `catalog`, `exec`, `api`, and `ops` packages. |
| Plugin packs | `plugin_packs/core`, `plugin_packs/run_factory`, and `plugin_packs/research` exist. |
| Product layer | `apps/run_factory/` exists with application, bootstrap, CLI, config, domain, infrastructure, and interface layers. |
| Operator surfaces | The private implementation currently includes an internal daemon, low-level CLI, Run Factory CLI, and HTTP control deck server. |
| Pipeline catalog | The internal pipeline catalog currently accepts exactly `repo_risk_review`, `safe_patch_apply`, and `constrained_feature_impl_beta`. |
| Execution routing | All three currently accepted pipeline names are routed as `native` execution paths. |
| Loader completeness | `EntrypointSource`, `ZipSource`, and `RemoteSource` are present but still stubbed. |

## Boundary notes

- `repo_risk_review` and `safe_patch_apply` currently have the clearest operator-facing surface in the private implementation.
- `constrained_feature_impl_beta` exists and is routed natively, but it remains explicitly beta by name.
- The default Run Factory service assembly uses a fixed core stack plus `run_factory` plugins.
- `research` plugins exist in the private tree but are outside the default Run Factory assembly.
- Capability checks are not a complete sandbox or security boundary.

## What remains intentionally unpublished

This repository does not currently publish:

- implementation source
- manifests or plugin code
- a public install or run path
- a reproducible demo environment
- broader support, availability, or readiness claims beyond what is explicitly documented here

## Publication guardrails

This repository can safely describe:

- architecture boundaries
- major implementation areas
- currently recognized workflow names
- publication limits

It should avoid stronger claims about:

- public availability
- that it is self-hostable from this repository
- operational readiness
- support commitments
- security guarantees beyond the documented boundary
