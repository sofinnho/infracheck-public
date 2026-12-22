# InfraCheck

**Privacy-first Linux infrastructure health assessment.**

InfraCheck is a locally run assessment tool designed to help Linux administrators review important infrastructure configuration and operational signals, understand potential risks, and produce reports they can retain and inspect themselves.

InfraCheck is being developed as a **proprietary, closed-source product**. This public repository contains project information and documentation only; it is not the source-code repository.

> **Project status:** Release candidate / pre-release. Public distribution and commercial licensing details are being finalized. Do not treat this repository as an announcement of a generally available production release.

## Why InfraCheck?

Infrastructure assessments often involve sensitive system information. InfraCheck is designed around a simple principle: the administrator should remain in control of the assessment and its results.

The product direction is:

- **Local-first:** assessments run on the system being assessed.
- **Privacy-focused:** no mandatory cloud service, account, or telemetry.
- **Read-only assessment:** InfraCheck gathers evidence and reports observations; it does not automatically apply remediation or change system configuration.
- **Actionable reporting:** findings include context and guidance for administrator review.
- **Transparent limitations:** coverage gaps and inconclusive checks are reported rather than presented as successful checks.

## Intended workflow

1. Install the InfraCheck package on a supported Linux system.
2. Run an assessment locally with the appropriate administrative permissions.
3. Review the generated JSON and offline HTML reports.
4. Evaluate findings and remediation guidance.
5. Decide and perform any system changes separately, under your own change-control process.

InfraCheck is an assessment aid. It does not replace a security audit, configuration-management process, vulnerability scanner, or administrator judgment.

## Platform support

| Platform | Status |
|---|---|
| Debian 12 (Bookworm) | Supported target |
| Debian 13 (Trixie) | Supported target |
| Ubuntu 24.04 LTS | Compatibility-tested; not an officially supported platform |
| Ubuntu 26.04 | Compatibility-tested; not an officially supported platform |

Compatibility testing does not imply a commitment to support every derivative distribution or release. Consult release-specific documentation before deployment.

## Security and privacy principles

InfraCheck is designed to:

- perform local assessments without a mandatory external service;
- avoid mandatory telemetry or transmission of assessment data;
- collect evidence for assessment and reporting;
- avoid automatically changing the assessed system;
- distinguish findings, passed checks, inconclusive checks, unavailable evidence, and checks that are not implemented or not run;
- document known limitations and platform coverage.

These are product design commitments, not a claim that software is risk-free. Administrators should review the documentation, package provenance, permissions, and release notes before use.

## Reports and customer data

Assessment reports may contain sensitive infrastructure details, including host configuration and security posture. Store and share them accordingly.

The intended product policy is that customers retain ownership and control of their infrastructure data and generated reports. Do not publish reports or diagnostic output containing sensitive information in public issues.

## Source code and contributions

InfraCheck is proprietary and closed source.

- The application source code is not published in this repository.
- Community code contributions and pull requests are not accepted.
- This repository is for public project information, documentation, release notices, and support guidance.
- Independent security review may be arranged by the project owner under appropriate confidentiality terms.

Opening an issue does not grant permission to contribute code or modify the product.

## Releases and verification

When public packages are made available, this repository will provide release notes, supported-platform information, package checksums, and installation or upgrade guidance.

Always verify a downloaded package against the checksum published for that exact release. Do not install packages from unofficial mirrors.

No generally available public release is announced here yet.

## Roadmap

The near-term priorities are:

1. Stabilize the single-host assessment engine.
2. Improve check coverage, evidence quality, and report clarity.
3. Maintain regression and cross-platform package validation.
4. Publish clear documentation of checks, limitations, and security behavior.
5. Prepare controlled administrator pilot testing.
6. Finalize commercial licensing and release distribution details.

Roadmap items are intentions and may change as validation progresses.

## Feedback and security concerns

Constructive product feedback is welcome through this repository's issue tracker, provided reports do not include confidential infrastructure data, credentials, personal information, or exploitable details.

For suspected security vulnerabilities, do not publish exploit details or sensitive evidence in a public issue. A dedicated private reporting channel will be published before general availability. Until then, avoid posting vulnerability details publicly.

## Project identity

**InfraCheck — Private infrastructure. Independent assessment.**

This is the public information repository for InfraCheck. The proprietary application source is maintained separately in a private repository.
