# Privacy Policy

**Last updated: 22 December 2026**

InfraCheck is being developed as a privacy-first, locally operated Linux infrastructure assessment product. This document describes the product's intended data-handling principles and the current project commitments.

InfraCheck is a pre-release product. This policy describes the intended behavior of the product; consult the documentation shipped with the exact release you use for version-specific details.

## 1. Core privacy principle

Infrastructure information can be highly sensitive. InfraCheck is designed so that administrators can assess their systems and retain control of the resulting evidence and reports.

Core assessment functionality is intended to run locally, without requiring a cloud account or a remote analysis service.

## 2. Data collected during an assessment

Depending on the checks available in a particular release and the permissions granted, an assessment may inspect local system information such as:

- operating system and software version information;
- service and system configuration;
- SSH and authentication-related configuration;
- network interface, listening socket, and firewall information;
- storage and filesystem information;
- package update information;
- selected system status and operational evidence.

The exact information collected depends on the platform, enabled checks, available commands, and permissions. Refer to the release documentation for the checks and evidence sources included in that version.

## 3. Where assessment data is processed

The product is designed to collect and process assessment evidence locally on the assessed system.

Core assessment functionality is not intended to require uploading system information, findings, or reports to InfraCheck servers. The product is not designed around mandatory cloud processing, remote telemetry, or a hosted account.

Administrators should still review the behavior and documentation of the exact package and version they install, as well as any optional integrations they choose to configure.

## 4. Telemetry and external communication

InfraCheck's product direction is to operate without mandatory telemetry or automatic transmission of assessment data to the project.

This statement concerns the intended core product behavior. It should not be interpreted as a claim about network activity from the operating system, package manager, repositories, or other software on the assessed host. For example, package-management commands may contact configured operating-system repositories when the administrator runs an assessment.

No optional remote feature should be assumed to be enabled unless it is explicitly documented for the relevant release.

## 5. Reports and local storage

InfraCheck can generate local assessment reports, including machine-readable JSON and offline HTML output.

Reports may reveal sensitive details about a system's configuration and security posture. They should be:

- stored in locations with appropriate access controls;
- shared only with authorized recipients;
- reviewed and redacted before being attached to tickets or sent outside the organization;
- retained and deleted according to the customer's own policies.

InfraCheck is intended to leave report ownership and control with the customer. Removing the application should not be assumed to remove reports that the customer has already generated or copied elsewhere.

## 6. Customer data ownership

The intended product policy is that customers retain ownership and control of their infrastructure data and generated assessment reports.

The project does not claim ownership of customer infrastructure information merely because InfraCheck processes it locally.

Commercial terms will provide further detail before general availability.

## 7. Credentials and secrets

Assessment reports and diagnostic output should be treated as potentially sensitive. Do not publish reports, command output, credentials, private keys, tokens, or other secrets in public repositories or issue trackers.

Administrators should review reports before sharing them and should use appropriate redaction and access controls.

## 8. Third-party software and operating-system services

InfraCheck may rely on standard system utilities and Python dependencies. Their installation, updates, and behavior may be governed by their respective projects and license terms.

Operating-system package managers, repositories, logging services, and other host components may have their own network and data-handling behavior. Those activities are distinct from InfraCheck's intended core assessment behavior.

## 9. Data retention and deletion

InfraCheck is designed to generate reports locally rather than maintain a central project-side copy of assessment data.

Customers control local report retention and deletion, subject to their own backups, filesystem snapshots, and organizational retention requirements. Deleting a report from one location does not delete other copies.

## 10. Changes to this policy

This policy may be updated as the product evolves. Material changes will be reflected in the public repository and, where appropriate, in release documentation.

The policy applicable to a particular installation should be read together with the documentation for that exact product version.

## 11. Contact

A dedicated privacy contact address has not yet been published. Contact details will be added here before general availability.

## Important notice

This document describes the product's current privacy direction and intended behavior. It is not a guarantee that every future optional feature will have identical data-handling characteristics. Any feature that changes how information is collected, stored, or transmitted should be documented before release.
