# Security Policy

## Repository scope

This repository is a public documentation repository.
It publishes documentation only.

It does not contain the private implementation, runnable services, release artifacts, or the operational environment of the repo control plane.

## Reporting boundary

Do **not** use public issues, pull requests, or discussions in this repository to disclose:

- vulnerabilities affecting the private implementation
- secrets, tokens, credentials, or internal environment details
- exploit details, proof-of-concept attack paths, or sensitive operational information
- private implementation details that are not already intentionally public

If a concern affects the private implementation, report it privately to:

- Security contact: <ikymuco@gmail.com>

If you are unsure whether a report is security-sensitive, use the private contact first and avoid public disclosure until a private channel is established.

If a concern is limited to public documentation in this repository, a normal documentation issue or pull request is acceptable, as long as it does not disclose sensitive details.

## Public documentation limit

This repository is not a public distribution point for the private runtime.

Nothing in this repository should be interpreted as publishing:

- a runnable build
- a supported deployment path
- a full security model
- a complete sandbox or security boundary

## Implementation note

In the private codebase, capability checks are enforced through policy and API boundaries.

They should **not** be interpreted as a complete sandbox or security boundary for untrusted code. Any stronger isolation would need to come from external isolation layers.
