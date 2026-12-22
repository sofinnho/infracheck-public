# Support

Thank you for your interest in InfraCheck.

InfraCheck is a proprietary, closed-source Linux infrastructure assessment product. This repository provides public project information and documentation. It is not the application source-code repository.

**Current status:** pre-release. Commercial availability and formal support arrangements are still being prepared.

## 1. Platform support

The current intended official support policy is:

| Platform | Support status |
|---|---|
| Debian 12 (Bookworm) | Supported target |
| Debian 13 (Trixie) | Supported target |
| Ubuntu 24.04 LTS | Compatibility-tested; not officially supported |
| Ubuntu 26.04 | Compatibility-tested; not officially supported |
| Other distributions | Not currently supported |

Compatibility testing is not a promise of full support. Results may vary with kernel versions, installed utilities, permissions, system configuration, and distribution changes.

Check the documentation for the exact release before installing or using InfraCheck.

## 2. Where to ask questions

For general questions, documentation feedback, and non-sensitive product suggestions, use the public GitHub issue tracker:

https://github.com/sofinnho/infracheck-public/issues

Before opening an issue:

- search existing issues to avoid duplicates;
- describe the InfraCheck version and operating system;
- include the relevant command and a concise description of the behavior;
- remove hostnames, IP addresses, usernames, organization names, and other identifying details where possible.

Do not attach unredacted assessment reports or diagnostic output.

## 3. Reporting bugs

A useful bug report should include, where safe:

- InfraCheck version;
- distribution and release;
- Python version, if relevant;
- installation method;
- command executed;
- expected behavior;
- actual behavior;
- a short, sanitized error message or excerpt.

Do not include credentials, private keys, tokens, personal information, or confidential infrastructure data.

Please remember that public issues are visible to everyone.

## 4. Security vulnerabilities

Do not report exploitable vulnerabilities or publish proof-of-concept exploit details in public issues.

The project is preparing a dedicated private security-reporting channel. Until it is announced, follow the instructions in [SECURITY.md](SECURITY.md) and do not disclose sensitive technical details publicly.

## 5. What support does and does not cover

During the pre-release period, support is best-effort and no response-time commitment is offered.

The intended product support scope includes:

- installation and package behavior on officially supported platforms;
- InfraCheck command-line operation;
- assessment and report-generation problems;
- clarification of documented checks, findings, and coverage limitations;
- reproducible defects in the published product.

InfraCheck is an assessment aid. Support does not include performing changes on customer systems, administering customer infrastructure, or guaranteeing that a system is secure.

Remediation guidance is advisory. Administrators remain responsible for reviewing and authorizing changes.

## 6. Independent security review

InfraCheck is closed source and does not accept public code contributions. Independent security review may be arranged by the project owner under appropriate confidentiality terms.

Public issue reports and feedback do not grant permission to access, modify, redistribute, or create derivative versions of the proprietary application.

## 7. Commercial support

Pricing, license terms, support channels, and any service commitments will be published before commercial general availability.

Until those details are published, do not assume that a paid support plan, guaranteed response time, or service-level agreement is available.

## 8. Useful project documents

- [Project overview](README.md)
- [Security policy](SECURITY.md)
- [Privacy policy](PRIVACY.md)

Thank you for helping improve InfraCheck while respecting the privacy and security of the systems it assesses.
