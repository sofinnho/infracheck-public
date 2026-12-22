# InfraCheck Technical Overview

This document explains the product's architecture and operating principles at a high level. It is intended for Linux administrators evaluating InfraCheck. It does not disclose proprietary source code, private implementation details, or security-sensitive internals.

InfraCheck is a locally executed Linux infrastructure assessment tool. Its purpose is to collect selected system evidence, evaluate implemented checks, and produce reports that administrators can review offline.

## 1. High-level workflow

A typical assessment follows this sequence:

1. **Start an assessment** from the local command line.
2. **Collect evidence** using selected operating-system information and standard system utilities.
3. **Evaluate checks** against the evidence available to the assessment.
4. **Record results** with findings, check statuses, and supporting context.
5. **Generate reports** for local review and retention.

The assessment is designed to run on the target host. Core assessment functionality does not require a hosted control plane or remote analysis service.

## 2. Operating model

InfraCheck follows a local, read-only assessment model:

- It inspects selected system state and configuration.
- It reports observations and potential concerns.
- It does not automatically apply remediation.
- It does not replace administrator approval or change-control procedures.
- It produces reports intended to remain under the customer's control.

Read-only describes the intended assessment behavior. Administrators should still review the permissions required by a release and the commands and evidence sources documented for that version.

## 3. Assessment areas

The assessment engine includes checks in several infrastructure areas. The exact checks and evidence available depend on the product version and the target system.

| Area | Examples of assessment scope |
|---|---|
| SSH and remote access | Effective SSH daemon settings and selected authentication policy signals |
| Network and firewall | Listening sockets and indicators of host firewall configuration |
| System services | Selected service and failed-unit status |
| Storage | Filesystem and storage-related evidence |
| System logging | Selected logging and log-rotation configuration signals |
| Package maintenance | Available package-upgrade information |
| Account and password policy | Selected local account and password-policy signals |

This table is a summary of assessment areas, not a guarantee that every possible control in each area is implemented.

## 4. Understanding check results

InfraCheck distinguishes between a finding and the status of a check.

Depending on the check and the evidence available, a check may be reported as:

- **Finding:** the check identified a condition that should be reviewed.
- **Passed:** the available evidence met the implemented check's criteria.
- **Inconclusive:** the available evidence was not sufficient to reach a reliable conclusion.
- **Unavailable:** required evidence could not be collected.
- **Not run:** the check was not executed in that assessment.
- **Not applicable:** the check does not apply to the assessed system.

A passed check is not proof that the entire security control is correctly implemented. Likewise, an inconclusive or unavailable result should not be interpreted as a clean result.

Findings include a severity and assessment context. Confidence and validation status communicate that automated observations may require human confirmation. Remediation guidance is advisory.

## 5. Evidence collection and limits

Evidence collection depends on the operating system, installed utilities, permissions, and the state of the target host.

InfraCheck is designed to bound command execution and collected output. Collection can still be incomplete: a command may be unavailable, access may be denied, output may be truncated, or a command may time out.

Where possible, these conditions are reflected in the assessment rather than silently treated as successful checks.

The assessment is a point-in-time view. System state may change immediately after it completes.

## 6. Reports

InfraCheck generates local reports in formats intended for different uses:

- **JSON:** structured assessment data for machine processing and archival.
- **HTML:** an offline report that administrators can open in a web browser.

Reports can contain sensitive infrastructure details. Protect them with appropriate filesystem permissions, retention controls, and secure sharing practices.

The customer is intended to retain control of generated reports. Removing the InfraCheck package should not be assumed to delete reports already generated.

## 7. Platform policy

The current intended official support policy is:

- Debian 12 (Bookworm)
- Debian 13 (Trixie)

Ubuntu 24.04 LTS and Ubuntu 26.04 have been compatibility-tested during pre-release validation, but are not currently official supported platforms.

Other distributions and derivatives are not covered by the current support commitment. Behavior may differ with operating-system versions, kernels, installed utilities, and local configuration.

## 8. What InfraCheck does not do

InfraCheck is not intended to:

- automatically remediate findings or change system configuration;
- act as a remote root shell or remote administration platform;
- require a cloud account or hosted analysis service for core assessments;
- replace a full security audit, penetration test, vulnerability-management program, or configuration-management system;
- guarantee that a host is secure;
- prove that every relevant security control has been assessed.

Any future optional capability that changes the product's operating or data-handling model should be documented separately.

## 9. Privacy and security

The product is designed around local processing and no mandatory telemetry. The operating system and other installed software may perform their own network activity; for example, package-management operations can contact configured repositories.

InfraCheck is proprietary and closed source. This public overview is not a substitute for source-code access or an independent security review. Independent review may be arranged by the project owner under appropriate confidentiality terms.

For further information, see:

- [Security Policy](../SECURITY.md)
- [Privacy Policy](../PRIVACY.md)
- [Support Policy](../SUPPORT.md)
- [Roadmap](../ROADMAP.md)

## 10. Product status

InfraCheck is in pre-release development. This overview describes the current product direction and high-level behavior; the exact checks, requirements, and limitations are version-specific.

Refer to the release documentation accompanying the exact package before deploying it in an operational environment.
