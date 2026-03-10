# Roadmap

This repository is a public documentation repository, and this roadmap covers publication work for it only.

It does **not** imply that the private implementation will be open-sourced, mirrored here, or made publicly runnable.

## Current baseline

As of 2026-03-10, the private implementation currently includes:

- a runtime layer under `invariant/`
- plugin packs under `plugin_packs/`
- a product layer under `apps/run_factory/`
- an internal pipeline catalog currently limited to:
  - `repo_risk_review`
  - `safe_patch_apply`
  - `constrained_feature_impl_beta`

This repository publishes documentation only.

## Near term

Planned near-term work for this repository includes:

- keeping public documentation aligned with the private implementation
- making naming, workflow inventory, and limitation statements consistent across public documents
- publishing only sanitized architecture, workflow-boundary, and status material
- clarifying public boundaries so the repository does not imply public runtime availability or that it is self-hostable from this repository

## May be published later

If they can be published safely and maintained responsibly, the following may be published later:

- workflow-specific request or report examples
- sanitized sample artifacts
- screenshots of internal operator surfaces
- recorded walkthroughs that do not imply a public install, deployment, or support path

## Not planned for this repository today

This repository does **not** currently plan to publish:

- a mirror of the private source tree
- public install or quick-start instructions without public artifacts
- public CI or test workflows for code that is not included here
- broad feature or readiness claims beyond the implemented workflow names and boundaries already documented
