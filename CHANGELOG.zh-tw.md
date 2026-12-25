# Changelog

[English](CHANGELOG.md) | 台灣中文

本專案的所有重要變更都記錄在此檔案。

格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
版本號遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/)。

## [Unreleased]

## [0.7.0] - 2026-12-26
### Added
- 指南新增「畫面」：依序以專案的設計規範、`ui-design-rules` 為依據。沒裝時請開發者安裝，不裝就依開發者的慣例。`teiso:propose`、`teiso:plan`、`teiso:build` 與 `teiso:verify` 改到畫面時都依它做
- 專案文件架構新增 `docs/design.md` (畫面怎麼設計)

## [0.6.0] - 2026-12-26
### Changed
- `teiso:propose`：段落、順序與篇幅改由 agent 依主題安排，只規定必須做到的事。移除 100 行上限、範本與範例
- `teiso:propose`：有安裝 `figdoc` 時，提案以圖文頁呈現；沒有時改用環境中最好讀的方式，都沒有才貼在對話中
- `teiso:propose`：開頭改為「摘要」段落，先用一句話寫改成什麼，其他要點各一行。「要你決定」改名為「需要你決定」
- `teiso:propose`：使用者看得到的東西有變時，要展示實際的畫面、命令或回應；有兩種以上合理做法時，給 2 到 3 個讓開發者選

## [0.5.0] - 2026-12-10
### Changed
- 指南：單一文件的上限由 1000 行 (緩衝到 1200 行) 改為 500 行或 30 KB (緩衝到 600 行或 36 KB)，任一超過即適用。新增大小上限，抓表格多、每行很寬的文件；`teiso:verify` 的檢查項由「行數」改為「篇幅」
- `teiso:write-docs`：呈現形式跟著內容走，不再要求「能對照的內容留在表格」。幾個項目要逐欄比對時才用表格；只有一欄、只有一列或儲存格多半留空時改成條列。移除「同一項拆成幾列、後面幾列第一格留空」的作法，改為儲存格內用 `<br>` 換行
- 憲法第 9 條：「結構、流程、狀態、比較優先用圖表」改為「形式跟著內容走：推理用句子，並列用條列，逐欄比對用表格，結構、流程與狀態用圖」
- `teiso:write-docs`：新增句子 40 字、段落 3 句的上限，以及表格與條列之前的引導句

## [0.4.0] - 2026-12-08
### Added
- 新增 `teiso:plan`：實作前以第一性原則推導實作規格，以分而治之把工作拆到每個任務一句話說得完、一個測試驗得完。變更、修 bug、重構都先走 plan 再 build
- 新增開發紀錄 (`.teiso/changes/<分支>.md`，入庫)：開發者講定的決定、實作規格與 agent 自行決定的細項，講定當下逐條記下。`teiso:plan` 與 `teiso:build` 以它為依據，`teiso:build` 完成時與 `teiso:verify` 逐條核對並回報；合併後不再修改
- 指南新增「方法」(第一性原則、分而治之)，`teiso:propose` 與 `teiso:plan` 共用
- 指南明定以後也要遵守的決定寫在哪裡：架構、功能、安全文件、ADR，或 agent 指令檔的對應段落；講定的當下就寫，不等到實作完成
- 開發文件範本新增「慣例」段落
### Changed
- **不相容**：`.gitignore` 改為只忽略 `.teiso/branches/`。已導入的專案重新執行 `teiso:init`，或手動把 `.teiso/` 改成 `.teiso/branches/`
- 憲法：第 6、8、9 條與名詞表加入開發紀錄；第 6 條明定開發紀錄不是之後變更的依據
- `teiso:build` 改為依 `tasks.md` 一次做一個任務，跑完該任務的驗證才打勾
- `teiso:propose`：回答「要你決定」或附帶條件通過時，先記下答案並改 Propose，才記為通過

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

[Unreleased]: https://github.com/puckwang/teiso/compare/0.7.0...HEAD
[0.7.0]: https://github.com/puckwang/teiso/compare/0.6.0...0.7.0
[0.6.0]: https://github.com/puckwang/teiso/compare/0.5.0...0.6.0
[0.5.0]: https://github.com/puckwang/teiso/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/puckwang/teiso/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/puckwang/teiso/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/puckwang/teiso/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/puckwang/teiso/releases/tag/0.1.0
