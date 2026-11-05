# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.1] - 2026-11-05

### Changed

- Adopt the plugin template's CI and release tooling: `npm run release:*` scripts and preflight, `DEVELOPMENT.md`, a `t/00-load.t` smoke test and the GitHub Actions workflow (regenerated from the template).

- Relicensed under AGPL-3.0-or-later: added `LICENSE`, SPDX header, and `license`/`license_url` plugin metadata (the licence is also stated in the description, which is what Koha displays).

### Added
- Add a configuration page
- Add a tool page to allow manually triggering imports

[Unreleased]: https://github.com/openfifth/koha-plugin-bds-autoresponse/compare/v2.2.1...HEAD
[2.2.1]: https://github.com/openfifth/koha-plugin-bds-autoresponse/compare/v2.2.0...v2.2.1