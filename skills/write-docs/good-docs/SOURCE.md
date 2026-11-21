# 來源

本目錄除本檔外，都是 The Good Docs Project 的原檔，內容未修改。

| 項目 | 內容 |
|---|---|
| 專案 | The Good Docs Project templates |
| 位置 | <https://gitlab.com/tgdp/templates> |
| 分支與 commit | `main`，`de6d4d295e8f3a652a6115e64f727fc14bf32d39` |
| 取得日期 | 2026-11-22 |
| 授權 | MIT No Attribution，見同目錄 `LICENSE` |
| 收錄範圍 | 下列 18 個範本各自的 `template_*.md` 與 `guide_*.md` |

收錄的範本：`api-getting-started`、`api-reference`、`changelog`、`concept`、`contributing-guide`、`glossary`、`how-to`、`installation-guide`、`quickstart`、`readme`、`reference`、`release-notes`、`runbook`、`sdk-getting-started`、`sdk-overview`、`style-guide`、`troubleshooting`、`tutorial`。

沒有收錄 `process_*.md`、`resources_*.md`、圖片與其餘範本，原檔中指向它們的連結因此打不開。

## 檢查紀錄

| 日期 | 做法 | 結果 |
|---|---|---|
| 2026-11-22 (首次收錄) | 對全部檔案做下方步驟 1 的四項檢查，另抽讀部分範本；沒有逐行讀完 | 沒有發現給 agent 的指令 |
| 2026-12-01 | 18 份 `template_*.md` (1,864 行) 逐行讀完；18 份 `guide_*.md` (3,225 行) 仍只做過四項檢查 | 沒有發現給 agent 的指令 |

已知異常：`installation-guide/guide_installation-guide.md` 第 34、36、62、82、101、150 行開頭各有一個零寬空白 (U+200B)，判定為上游排版殘留，照原樣保留。

## 更新方式

1. 取得上游的新版，與本目錄做 `git diff --no-index`，逐處讀過變動的部分，並對全部檔案做下列檢查：針對 AI 或 agent 的指令字樣、HTML 註解與標籤、連結網域、不可見字元。
2. 以新版覆蓋對應的資料夾，只保留 `template_*.md` 與 `guide_*.md`；`LICENSE` 一併更新。
3. 更新本檔的 commit 與取得日期。
4. 範本有增減或改名時，同步更新 `SKILL.md` 的對照表。
