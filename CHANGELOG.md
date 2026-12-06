# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [7.0.0](https://github.com/GideonBear/jetbrains-toolbox-updater/compare/v6.0.1...v7.0.0) - 2026-12-06

### Breaking changes
- bump MSRV to 1.88.0 ([#169](https://github.com/GideonBear/jetbrains-toolbox-updater/pull/169))

### Fixed
- ignore non-json files in channels directory ([#164](https://github.com/GideonBear/jetbrains-toolbox-updater/pull/164))
- fix grammar in self-update message

## [6.0.1](https://github.com/GideonBear/jetbrains-toolbox-updater/compare/v6.0.0...v6.0.1) - 2026-05-20

### Fixed

- fix breakage on new Toolbox version by switching to different update finished line

## [6.0.0](https://github.com/GideonBear/jetbrains-toolbox-updater/compare/v5.4.6...v6.0.0) - 2026-03-08

### Breaking changes

- bump MSRV to 1.88.0
- add and test MSRV

### Fixed

- *(deps)* update rust crate freedesktop-desktop-entry to 0.8.0 ([#38](https://github.com/GideonBear/jetbrains-toolbox-updater/pull/38))

## [5.4.6](https://github.com/GideonBear/jetbrains-toolbox-updater/compare/v5.4.5...v5.4.6) - 2025-09-24

### Other

- Remove upper bound on freedesktop-desktop-entry, and cargo update

## [5.4.5](https://github.com/GideonBear/jetbrains-toolbox-updater/compare/v5.4.4...v5.4.5) - 2025-09-21

### Other

- Switch to release-plz
