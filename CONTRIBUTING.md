# Contributing

This repository currently accepts changes to public documentation only.

## In scope

Contributions are currently limited to documentation changes in this repository, including:

- wording corrections
- architecture or status clarifications
- removal of stale or misleading public claims
- documentation structure improvements

## Out of scope

This repository does **not** accept contributions for:

- code changes to the private implementation
- pull requests that assume the runtime, CLI, tests, configs, or release artifacts from `Project Invariant` are present here
- install, build, or test instructions for code that is not published in this repository

## Before opening a pull request

Before proposing a change:

- make sure important claims can be supported by the public repository or are clearly framed as public summaries of the private implementation
- prefer conservative wording when publication status is unclear
- mark future-facing material explicitly as planned or intended
- avoid introducing language that implies public availability, that it is self-hostable from this repository, or runnable artifacts unless that is explicitly true

## Local validation

This repository publishes documentation only, so there is no public code or test surface to run.

Keep changes limited to documentation, and avoid adding instructions that imply a public development or execution workflow where none is currently published.

## Sensitive material

Do **not** open a public pull request that would expose:

- private implementation details that are not intentionally public
- sensitive operational material
- security-relevant internal information

Use the private reporting path described in `SECURITY.md` when needed.
