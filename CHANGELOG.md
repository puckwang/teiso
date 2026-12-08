# Changelog

English | [台灣中文](CHANGELOG.zh-tw.md)

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] - 2026-12-08
### Added
- Added `teiso:plan`: before implementing, derive the implementation spec from first principles and divide the work until each task fits in one sentence and one test. Changes, bug fixes and refactors now go through plan before build
- Added change records (`.teiso/changes/<branch>.md`, committed): what the developer settles, the implementation spec, and details the agent decided on its own, recorded item by item right away. `teiso:plan` and `teiso:build` work from the record, and `teiso:build` (on completion) and `teiso:verify` check and report every item; the record is frozen after merging
- Added "Methods" (first principles, divide and conquer) to the guide, shared by `teiso:propose` and `teiso:plan`
- The guide now states where decisions that bind future changes go: the architecture, feature or security doc, an ADR, or the matching section of the agent instruction file; they are written as soon as they are settled, not after implementation
- Added a "Conventions" section to the development doc template
### Changed
- **Breaking**: `.gitignore` now ignores only `.teiso/branches/`. In projects that already adopted teiso, run `teiso:init` again or change `.teiso/` to `.teiso/branches/` by hand
- Constitution: articles 6, 8 and 9 and the glossary now cover change records; article 6 states that a change record does not govern later changes
- `teiso:build` now works through `tasks.md` one task at a time and checks a task off only after its verification passes
- `teiso:propose`: when the developer answers a "for you to decide" item or approves with conditions, the answers are recorded and the Propose is updated before it is marked approved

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

[Unreleased]: https://github.com/puckwang/teiso/compare/0.4.0...HEAD
[0.4.0]: https://github.com/puckwang/teiso/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/puckwang/teiso/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/puckwang/teiso/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/puckwang/teiso/releases/tag/0.1.0
