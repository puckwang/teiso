# Changelog

English | [台灣中文](CHANGELOG.zh-tw.md)

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.0] - 2026-12-07
### Added
- Added an English README; the Chinese README moved to `README.zh-tw.md` (#5)
- Added `NOTICE` and this changelog (#5)
### Changed
- **Breaking**: Published through the `puckwang/puck-orbit` marketplace. Install with `/plugin marketplace add puckwang/puck-orbit`, then `/plugin install teiso@puck-orbit`; reinstall if you installed from the `puckwang/teiso` marketplace (#5)
### Removed
- Removed this repository's `marketplace.json` (#5)

## [0.2.0] - 2026-12-07
### Added
- Added `teiso:propose`: explains the plan to the developer and asks for approval before work starts; also reviews a proposal (#4)
- `teiso:write-docs`: added rules for diagrams, when to switch a table to a list, and the precedence of writing rules (#4)
### Changed
- `teiso:amend` now calls `teiso:propose` for design; review-first mode uses a doc summary table (#4)

## [0.1.0] - 2026-12-05
### Added
- First release: the constitution and guide (`teiso:canon`) and seven skills: `init`, `amend`, `write-docs`, `build`, `verify`, `tidy`, `adr` (#2)
- `teiso:write-docs` includes 18 templates from The Good Docs Project (#2)

[Unreleased]: https://github.com/puckwang/teiso/compare/0.3.0...HEAD
[0.3.0]: https://github.com/puckwang/teiso/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/puckwang/teiso/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/puckwang/teiso/releases/tag/0.1.0
