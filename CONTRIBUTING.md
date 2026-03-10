# Contributing

This repository accepts changes to public documentation only.

## In scope

Contributions are limited to documentation changes in this repository, including:

- wording corrections
- architecture or status clarifications
- removal of stale or misleading public claims
- documentation structure improvements

## Out of scope

This repository does **not** accept contributions for:

- code changes to the private implementation
- pull requests that assume the runtime, CLI, tests, configs, or release artifacts from `Project Invariant` are present here
- install, build, test, or self-hosting instructions for code that is not published in this repository

## Before opening a pull request

Before proposing a change:

- make sure important claims can be supported by the public repository or are clearly framed as public summaries of the private implementation
- prefer conservative wording when publication status is unclear
- mark future-facing material explicitly as planned or intended
- avoid introducing language that implies public availability, that it is self-hostable from this repository, or that runnable artifacts exist unless that is explicitly true

## Local validation

This repository publishes documentation only, so there is no public code or test surface to run.

Keep changes limited to documentation, and avoid adding instructions that imply a public development or execution workflow where none is currently published.

## Sensitive material

Do **not** open a public pull request that would expose:

- private implementation details that are not intentionally public
- sensitive operational material
- security-relevant internal information

Use the private reporting path described in `SECURITY.md` when needed.

## Contribution terms

By submitting a pull request to this repository, you agree that the submitted documentation changes may be reviewed, edited, and incorporated into this repository by the maintainer.

This repository is published under an all-rights-reserved license. Submitting a contribution does not grant any broader reuse rights to the repository contents beyond what is explicitly stated in `LICENSE`.

Repository visibility on GitHub does not change these license restrictions.
