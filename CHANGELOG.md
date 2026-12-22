# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELASED SECTION and not a specific release
-->

## [Unreleased]
### Security
### Added
- Local nginx server serving adblock.txt and hosts.txt to the LAN without external egress
### Fixed
- Set persist-credentials on checkout steps and fix zizmor findings
### Changed
- Pin GitHub Actions `uses:` references to commit SHA instead of tag
- Hardened GitHub Pages deploy: single-commit gh-pages publishes and shallow checkout
### Deprecated
### Removed
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created