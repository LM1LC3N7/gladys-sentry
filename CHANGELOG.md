# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Cover: the official logo of Sentry (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Fixed

- The User-Agent now carries the real version (it said 0.1.0).

## [0.1.1] - 2026-11-25

### Added

- First version, never tested with a real Sentry: the projects of a Sentry
  organization (sentry.io in the US or the EU, or self-hosted) as devices,
  with their unresolved issues, errors of the last hour and of the last 24
  hours and newest issue; "New Sentry issue" and "Sentry error spike" scene
  triggers; read only, with a personal auth token.

[Unreleased]: https://github.com/LM1LC3N7/gladys-sentry/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-sentry/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-sentry/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-sentry/releases/tag/v0.1.1
