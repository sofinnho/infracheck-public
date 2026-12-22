# Security Policy

InfraCheck is intended to help Linux administrators assess infrastructure configuration and operational security signals. Security is important to the product, its development process, and the trust customers place in its reports.

## Project security principles

InfraCheck is designed around the following principles:

- **Local execution:** assessments are performed locally on the system being assessed.
- **No mandatory cloud dependency:** the product is not designed to require a hosted service or account for core assessment functionality.
- **No mandatory telemetry:** assessment data is not intended to be routinely transmitted to the project or a third party.
- **Read-only assessment:** checks collect and interpret evidence; InfraCheck does not automatically apply remediation or alter system configuration.
- **Bounded collection:** command output and execution are subject to limits so that collection remains controlled.
- **Honest coverage reporting:** inconclusive, unavailable, and unimplemented checks should not be represented as successful checks.
- **Administrator control:** findings and remediation guidance are advisory. Administrators remain responsible for reviewing and authorizing system changes.

These are design goals and implementation commitments, not a guarantee that vulnerabilities or defects cannot exist.

## Supported platforms

The current intended support policy is:

- Debian 12 (Bookworm)
- Debian 13 (Trixie)

Ubuntu 24.04 LTS and Ubuntu 26.04 have been compatibility-tested during pre-release validation, but they are not currently official supported platforms.

Security fixes and compatibility commitments may vary by release. Refer to the relevant release notes before deployment.

## Reporting a security vulnerability

**Please do not publish exploitable vulnerability details, proof-of-concept code, credentials, private reports, or sensitive infrastructure data in a public issue.**

A dedicated private vulnerability-reporting channel has not yet been announced for this project. Until one is published:

1. Do not disclose sensitive technical details in a public issue or discussion.
2. You may open a public issue containing only a brief notice that you believe you have found a security concern, without exploit details or sensitive evidence.
3. Wait for the project maintainer to provide an appropriate private communication route before sharing technical details.

Please include, when a private reporting route is available:

- the affected InfraCheck version and package source;
- the affected platform and relevant software versions;
- a concise description of the security impact;
- reproducible steps, if they can be shared safely;
- any suggested mitigation.

Please allow reasonable time for investigation and coordinated remediation before making vulnerability details public.

## Scope and responsible testing

Only test InfraCheck on systems you own or are explicitly authorized to assess. Do not use the tool or its reports to access, disrupt, modify, or disclose information from systems without permission.

Do not include real customer data, credentials, private keys, internal addresses, hostnames, or unredacted assessment reports in public issue reports.

## Release and package verification

When public packages are published, release documentation will identify the relevant version, supported platforms, and package checksums.

Download packages only from project-designated release locations and verify each package against the checksum published for that exact release. A checksum helps detect accidental or unauthorized changes to an artifact; by itself, it does not prove that the software is free of vulnerabilities.

## Security review and source availability

InfraCheck is a proprietary, closed-source product. Its application source code is not published in this repository, and public code contributions are not accepted.

Independent security review may be arranged by the project owner under appropriate confidentiality terms. Any such review and its published conclusions will be described accurately; a review does not establish that software is vulnerability-free.

## No security guarantee

InfraCheck is an assessment aid, not a guarantee of system security. Its results depend on available evidence, permissions, platform behavior, and implemented check coverage. Administrators should review findings, limitations, and remediation guidance and should validate proposed changes through their own operational and change-control processes.
