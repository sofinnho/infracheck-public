# Changelog

All notable public-facing changes to InfraCheck will be documented here.

This changelog describes product-level changes. It does not publish private source-code changes or internal development details.

InfraCheck is currently in pre-release development. Entries marked as pre-release are not announcements of general availability.

## [0.2.3-rc1] — 2026-12-22

**Status: Release candidate — not generally available**

This release candidate focuses on stabilization and validation rather than introducing new assessment features.

### Validation

- Completed regression testing for the release candidate.
- Validated package installation, command-line startup, assessment execution, report generation, and package removal on Debian 12 and Debian 13.
- Performed compatibility testing on Ubuntu 24.04 LTS and Ubuntu 26.04.
- Verified that generated reports remain available after package removal.

### Documentation and release preparation

- Updated product version references and packaging documentation.
- Prepared release validation records.
- Continued documenting supported platforms, assessment coverage, and known limitations.

### Important notes

- Debian 12 and Debian 13 remain the officially supported platforms.
- Ubuntu results are compatibility-test observations, not an official support commitment.
- This release candidate has not been announced for public package distribution.
- Commercial licensing and distribution arrangements are still being finalized.

## Earlier development

Earlier alpha builds were used for internal development, assessment-engine testing, and package validation. They are not listed as public releases in this changelog.

## Release information

When a release is made publicly available, its entry will include the release date, status, notable changes, compatibility information, and links to the official release artifacts where applicable.

For current project status, see the [README](README.md) and [Roadmap](ROADMAP.md).
