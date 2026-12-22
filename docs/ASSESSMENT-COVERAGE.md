# InfraCheck Assessment Coverage

This document describes the assessment coverage and known limitations of the InfraCheck 0.2.3 release candidate (0.2.3-rc1). It is intended to help administrators understand what the product currently examines—and, just as importantly, what it does not establish.

Coverage is version-specific. A check being listed here does not mean that every aspect of the corresponding security control is assessed.

## 1. How to read coverage results

InfraCheck reports check status separately from findings. A status describes what the assessment was able to determine; it is not a security certification.

| Status | Meaning |
|---|---|
| Finding | The implemented check identified a condition that warrants review. |
| Passed | Available evidence met the criteria implemented by that check. |
| Inconclusive | Evidence was insufficient to reach a reliable conclusion. |
| Unavailable | Required evidence could not be collected. |
| Not run | The check was not executed during this assessment. |
| Not applicable | The check does not apply to the assessed system. |

A finding is an observation, not automatically proof of exploitability. A passed result applies only to the specific condition examined. Inconclusive, unavailable, and not-run results must not be interpreted as passed.

## 2. Assessment areas in 0.2.3-rc1

The release candidate includes checks and evidence collection in the following areas:

| Area | Current assessment scope | Important limitation |
|---|---|---|
| SSH | Selected effective SSH daemon policy, including authentication-related settings | Does not prove that every access path or external authentication control is secure. |
| Network and firewall | Listening-socket evidence and indicators from supported host firewall tooling | Detecting firewall configuration does not establish that the effective policy is correct or complete. |
| System services | Selected systemd service state, including failed-unit evidence | Does not constitute a full service-hardening audit. |
| Storage | Selected filesystem and capacity evidence | Does not provide comprehensive physical-device health diagnostics. |
| Logging | Selected logging and log-rotation configuration evidence | Does not establish end-to-end log delivery, retention, integrity, or monitoring. |
| Package maintenance | Available package-upgrade information | Does not separately classify all available upgrades as security updates. |
| Local accounts and password policy | Selected local account and password-policy signals | Does not establish the complete identity lifecycle or all authentication controls. |

The exact evidence available depends on the operating system, installed utilities, permissions, and local configuration.

## 3. Known inconclusive areas

The following checks may remain inconclusive in this release candidate when the available evidence cannot establish the relevant policy:

- **SSH root-login policy:** the observed configuration may not be sufficient to establish the effective policy in every configuration scenario.
- **Firewall policy:** the presence of firewall rules or tooling does not, by itself, prove correct enforcement across interfaces, address families, hooks, and traffic paths.
- **Password-file permissions:** the available evidence may not be sufficient to establish the complete intended permission policy in every environment.

An inconclusive result is intentional when InfraCheck cannot support a reliable conclusion. Administrators should verify the effective configuration using platform-specific procedures.

## 4. Known coverage gaps

The following areas are not implemented as complete assessment checks in 0.2.3-rc1:

| Area | Current limitation |
|---|---|
| Storage device health | Comprehensive device-health and hardware diagnostic assessment is not implemented. |
| Log retention | A complete assessment of log retention policy and effective retention behavior is not implemented. |
| Upstream network controls | Assessment of upstream network security controls is not implemented. |

These gaps are not evidence that the corresponding controls are absent or misconfigured. They mean InfraCheck does not currently establish their state.

## 5. Package updates and security classification

The package-maintenance check reports available package-upgrade information based on the target system's package manager and configured sources.

In this release candidate, the upgrade count is not a complete security-update classification. Administrators should use their distribution's security advisories and package-management tools to determine which updates address security vulnerabilities and to prioritize maintenance.

## 6. Evidence collection limitations

Assessment quality depends on the evidence that can be collected from the host. Evidence may be incomplete because:

- a required utility is not installed;
- the process lacks permission to read particular system information;
- a command times out;
- command output exceeds a configured collection limit and is truncated;
- the operating system or local configuration differs from the expected environment.

Where supported, InfraCheck records collection failures or partial output so that incomplete evidence is not silently treated as a successful check.

An assessment is a point-in-time observation. System state can change after the report is generated.

## 7. Platform scope

The official support policy for this release candidate is limited to:

- Debian 12 (Bookworm)
- Debian 13 (Trixie)

Ubuntu 24.04 LTS and Ubuntu 26.04 were included in pre-release compatibility testing. Those results do not make Ubuntu an officially supported platform. Other distributions and derivatives are outside the current support commitment.

## 8. Administrator responsibilities

InfraCheck is an assessment aid, not a guarantee that a system is secure. Administrators should:

1. Review findings and their supporting context.
2. Investigate inconclusive, unavailable, and not-run checks.
3. Assess controls that are outside the documented coverage.
4. Confirm important observations against authoritative system configuration and operational context.
5. Plan and approve remediation through their normal change-control process.
6. Protect generated reports as sensitive infrastructure information.

InfraCheck does not automatically remediate findings. Remediation guidance is advisory and should be validated before use.

## 9. Coverage changes

Coverage may change between releases. This document will be updated when checks are added, changed, or retired. Always consult the documentation shipped with the exact version being assessed.

For additional context, see the [Technical Overview](TECHNICAL-OVERVIEW.md), [Security Policy](../SECURITY.md), [Privacy Policy](../PRIVACY.md), and [Support Policy](../SUPPORT.md).

---

**Document status:** Product documentation for InfraCheck 0.2.3-rc1.  
**Project status:** Pre-release; not a general-availability announcement.
