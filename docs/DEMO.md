# Demo

## Scope

This document describes the current public demo boundary for `repo-control-plane`.

It does **not** describe a runnable public demo path.
This repository is a public documentation repository.
It publishes documentation only.

## Current public boundary

This repository does not contain a runnable demo.

No install instructions, demo commands, or steps that imply it is self-hostable from this repository are provided here because the implementation is private and the required runtime artifacts are not published in this repository.

## What currently exists in the private implementation

The private implementation currently includes:

- a daemon-backed runtime
- a Run Factory CLI
- an HTTP control deck
- three currently recognized pipeline names:
  - `repo_risk_review`
  - `safe_patch_apply`
  - `constrained_feature_impl_beta`

## What can be shown publicly from this repository today

This repository can currently document:

- the architecture boundary between the public documentation repository and the private implementation
- the currently recognized workflow inventory and naming
- the current publication limits
- the current security and demo boundary

## What this repository does not claim

Nothing in this repository should be interpreted as claiming:

- that an external user can run the system from this repository
- that a public demo environment exists today
- that it is self-hostable from this repository
- that screenshots, sample reports, or recorded walkthroughs are published here

## May be published later

The following may be published later:

- sanitized sample reports
- request or artifact contract examples
- screenshots of internal operator surfaces
- recorded walkthroughs that do not imply a public install or deployment path
