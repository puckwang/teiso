# Changelog

[English](CHANGELOG.md) | 台灣中文

本專案的所有重要變更都記錄在此檔案。

格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
版本號遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/)。

## [Unreleased]

## [0.3.0] - 2026-12-07
### Added
- 新增英文 README，原本的中文 README 移到 `README.zh-tw.md` (#5)
- 新增 `NOTICE` 與 CHANGELOG (#5)
### Changed
- **不相容**：改由 `puckwang/puck-orbit` marketplace 發布，安裝指令改為 `/plugin marketplace add puckwang/puck-orbit` 後 `/plugin install teiso@puck-orbit`；從 `puckwang/teiso` marketplace 安裝的要重新安裝 (#5)
### Removed
- 移除本 repo 的 `marketplace.json` (#5)

## [0.2.0] - 2026-12-07
### Added
- 新增 `teiso:propose`：動手前向開發者說明要做什麼並請求核准，也可用來審查方案 (#4)
- `teiso:write-docs` 新增畫圖規則、表格何時改條列，以及寫作規則的優先序 (#4)
### Changed
- `teiso:amend` 的設計步驟改呼叫 `teiso:propose`；事前審查改用「文件摘要」表 (#4)

## [0.1.0] - 2026-12-05
### Added
- 首次發布：憲法與指南 (`teiso:canon`)，以及 `init`、`amend`、`write-docs`、`build`、`verify`、`tidy`、`adr` 七個 skill (#2)
- `teiso:write-docs` 收錄 The Good Docs Project 的 18 個範本 (#2)

[Unreleased]: https://github.com/puckwang/teiso/compare/0.3.0...HEAD
[0.3.0]: https://github.com/puckwang/teiso/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/puckwang/teiso/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/puckwang/teiso/releases/tag/0.1.0
