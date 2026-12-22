# InfraCheck Roadmap

This roadmap describes the public direction of InfraCheck. It is a high-level view of priorities, not a delivery schedule or a guarantee that every item will ship.

InfraCheck is proprietary, closed-source software. This roadmap intentionally describes product goals rather than private implementation details.

## Product principles

Development is guided by a few consistent principles:

- Privacy-first and local execution.
- Read-only assessment; no automatic remediation.
- Clear evidence, findings, and coverage status.
- Honest documentation of limitations and unsupported platforms.
- Customer control of infrastructure data and generated reports.
- Reliability and predictable behavior over feature volume.

## Current phase — Core stabilization

**Priority: stabilize the single-host assessment product.**

Current focus:

- strengthen assessment reliability and error handling;
- improve evidence quality and report clarity;
- maintain regression testing;
- validate package installation, upgrade, and removal behavior;
- verify behavior across the officially supported Debian platforms;
- document check coverage, inconclusive results, and known limitations.

The goal is a dependable core product before expanding its scope.

## Next phase — Documentation and release readiness

**Priority: make the product understandable and verifiable.**

Planned work:

- publish clear documentation for assessment behavior and check coverage;
- explain permissions and system information inspected;
- document known limitations and platform requirements;
- provide release notes and package verification information;
- finalize commercial licensing, distribution, and support details;
- establish a private security vulnerability reporting channel.

## Pilot validation

**Priority: gather practical administrator feedback.**

Planned work:

- conduct controlled testing with a small number of authorized administrators;
- assess usability and report clarity;
- review false positives, inconclusive checks, and missing coverage;
- prioritize improvements based on reproducible evidence and operational value.

Pilot participation will be controlled and will not require participants to publish confidential infrastructure data.

## Commercial readiness

**Priority: prepare a sustainable product offering.**

Before general availability, the project intends to finalize:

- proprietary commercial license and terms;
- pricing and package distribution;
- supported-platform commitments;
- security and privacy documentation;
- support channels and support boundaries;
- release verification and update procedures.

No commercial availability date is announced.

## Longer-term direction — Under evaluation

Potential areas for future exploration include:

- broader Linux distribution compatibility;
- additional assessment domains and coverage;
- improved report navigation and usability;
- optional workflows for assessing multiple authorized systems.

These are exploratory directions, not current product commitments. Any multi-system capability will need to preserve explicit authorization, controlled execution, customer privacy, and the read-only assessment principle.

## How priorities are chosen

InfraCheck prioritizes work according to:

1. assessment correctness and reliability;
2. safety and predictable read-only behavior;
3. evidence quality and transparency;
4. customer privacy and control;
5. practical value to Linux administrators.

The roadmap may change as validation, security review, and customer feedback provide new evidence.

## Project status

InfraCheck is currently in pre-release development. This roadmap does not announce a generally available release or imply that planned features are already implemented.

For current project information, see the [README](README.md), [Security Policy](SECURITY.md), [Privacy Policy](PRIVACY.md), and [Support Policy](SUPPORT.md).
