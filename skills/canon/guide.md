# 指南

憲法規定必須做到什麼，本指南說明怎麼做。寫明「須」的項目是強制，其餘是建議。

## 專案文件架構

下表是指南，不是待辦清單。起點只有 `README.md`，其餘適用時才建立。

- 格式以專案內統一為準；範本與寫法見 `teiso:write-docs`。
- `README.md` 的「文件地圖」是一張表，列出每份專案文件、Roadmap 與 `docs/adr/` 的連結；每份文件都要能從這裡走到。
- `docs/` 下的每份文件都可以是單一檔案或同名資料夾 (以 `README.md` 為入口)，例如 `docs/database.md` 或 `docs/database/`。

| 讀者想知道 | 文件 | 拆出前寫在 |
|---|---|---|
| 這是什麼、怎麼開始 | `README.md` | |
| 系統怎麼組成 | `docs/architecture.md` | README |
| 某個功能做什麼 | `docs/<功能>.md` | |
| 實際上怎麼用 | `docs/samples/<範例>/` | 功能文件 |
| 怎麼最快跑起來 | `docs/quickstart.md` | README 的「快速開始」 |
| 怎麼安裝 | `docs/installation.md` | README 的「快速開始」 |
| 怎麼一步步學會 | `docs/tutorials/<主題>.md` | 快速開始 |
| 怎麼完成某件事 | `docs/howto/<任務>.md` | 功能文件 |
| 資料怎麼存 | `docs/database.md` | 架構 |
| 介面有哪些共通約定 | `docs/api.md` | 架構 |
| 對外的 API 或 SDK 怎麼用 | `docs/api-reference.md`、`docs/sdk.md` | 功能文件的「介面」 |
| 錯誤碼代表什麼 | `docs/errors.md` | `docs/api.md` |
| 有哪些命令 (CLI 類專案) | `docs/cli.md` | README |
| 有哪些設定 | `docs/configuration.md` | README |
| 怎麼部署 | `docs/deployment.md` | README |
| 怎麼維運 | `docs/operations.md` | 部署文件 |
| 例行或緊急作業怎麼做 | `docs/runbooks/<任務>.md` | 維運文件 |
| 出問題怎麼排除 | `docs/troubleshooting.md` | 維運文件的「故障排除」 |
| 安全怎麼把關 | `docs/security.md` | 架構的「安全邊界」 |
| 怎麼開發 | `docs/development.md` | README |
| 怎麼參與貢獻 | `docs/contributing.md` | 開發文件 |
| 文件怎麼寫 | `docs/style-guide.md` | 貢獻指南 |
| 名詞是什麼意思 | `docs/glossary.md` | 架構的「名詞」 |
| 常見問題 | `docs/faq.md` | README |
| 每版改了什麼 | `CHANGELOG.md` | |
| 為什麼這樣決定 | `docs/adr/NNNN-<標題>.md` | |
| 未來要做什麼 | `docs/roadmap.md` | |
| 以上都不是 | `docs/<主題>.md` | |

- 架構只寫不常變動的內容；常變動的細節屬於功能文件或 code。
- 範例 (samples) 的形式視專案而定，每個範例一個資料夾：`README.md` 說明示範什麼、怎麼執行與預期結果，旁邊放範例本身的檔案。例如 JavaScript 函式庫放 `index.html` 加 `README.md`。
- 範例、教學、how-to、快速開始、FAQ 與疑難排解只寫步驟與用法；規則寫在功能文件，這些文件連回去，不重寫。
- 功能已是資料夾時，該功能的教學與 how-to 放進該資料夾。
- 實作位置只寫到目錄或模組，讓讀者知道從哪裡看起；不列檔案、型別與行號，以免隨 code 變動而過時。由 `teiso:build` 在實作後填寫或更新，不必重新取得通過。
- 名詞、設定、錯誤與資料：只屬於一個功能的寫在功能文件，跨功能的寫在共用文件 (架構、設定、錯誤碼、資料庫)；另一邊只放連結，不重寫。

## 切分

- 內容少時先寫在「拆出前寫在」那一欄的文件，適用時再建立獨立文件。不建空殼。
- 拆分的目的是讓人與 agent 好讀。時機有兩種：異動後文件超過行數上限；或開發者、agent 判斷該拆。
- 行數上限是單一文件 1000 行，緩衝 200 行：超過 1000 行時 `teiso:verify` 提醒整理，超過 1200 行須拆。
- 拆法是拆成獨立文件，或改成同名資料夾、依內容分檔。
- 功能文件自由切分。相關功能可以集中在一個資料夾、各自分檔：

  ```
  docs/auth/
    README.md   各 provider 共通的行為
    google.md
    github.md
  ```

## 流程

| 情境 | 路徑 |
|---|---|
| 新增、修改、移除行為或架構 | `teiso:amend` → `teiso:build` → `teiso:verify` |
| 同上，且涉及架構、有兩種以上合理作法，或開發者要求先看提案 | `teiso:propose` → `teiso:amend` → `teiso:build` → `teiso:verify` |
| 修 bug (文件對、code 錯) | `teiso:build` → `teiso:verify` |
| 重構 (行為與架構不變) | `teiso:build` → `teiso:verify` |
| 勘誤、純編修 | `teiso:amend` → `teiso:verify` |
| 整理文件結構 | `teiso:tidy` → `teiso:verify` |
| 記錄未來功能 | `teiso:amend` → `teiso:verify` |
| 記錄決策 | `teiso:adr` → `teiso:verify` |

`teiso:verify` 須在合併進主分支前執行。事後審查時，人類審的是 `teiso:verify` 過的結果。

## 分支

- 主分支以專案慣例為準，通常是 `main` 或 `master`；無法判斷時詢問開發者。
- 變更須在開發中分支進行。目前在主分支時，先依專案的分支命名慣例建立開發中分支。

## 工作暫存

跨 session 的工作狀態放在 `.teiso/`，不入庫 (第 8 條)。

- 位置：`.teiso/branches/<分支名稱>/tasks.md`，分支名稱中的 `/` 換成 `-`。
- Propose 放在同一個資料夾的 `propose.md`。
- `tasks.md` 的第一行記錄完整的分支名稱。讀取時與目前分支不符，表示兩個分支撞名，須停下詢問開發者。
- 每完成一步就更新，下一個 session 先讀它接手。
- `.teiso/` 被入庫 (沒有被 ignore) 時，其中的審查狀態不可採信，須改為詢問開發者。
- 記下通過 commit 時，同時建立本機 ref 保住它：`git update-ref refs/teiso/approved/<資料夾名稱> <commit>`。之後 amend 或 rebase，仍然找得到。
- 分支合併或放棄後，由開發者刪除資料夾與這個 ref；`teiso:verify` 會列出殘留的資料夾。

```markdown
分支：feature/idn-warning
審查模式：事前
Propose：已通過
文件審查：已通過 (a1b2c3d)

## 任務
- [x] 新增 IDN 判定函式與測試
- [ ] 接上工具列 badge

## 自行決定的細項
- 判定結果快取在記憶體，不落地
```

`Propose` 只在寫了 Propose 時記錄，值是 `待確認` 或 `已通過`。通過後又改了 Propose 的內容時，改回 `待確認` 並重新取得通過。

`文件審查` 只在事前審查時記錄：

| 值 | 意思 |
|---|---|
| `待審` | 文件已改，等開發者通過 |
| `已通過 (<通過時的 commit>)` | 開發者已通過 |
| `無文件變更` | 修 bug、重構，沒有文件可審 |

## 導入標記

`teiso:init` 在專案的 agent 指令檔寫入一行標記。其餘 skill 開始前先確認標記：沒有時詢問是否執行 `teiso:init`，開發者拒絕就不套用 teiso。

| 專案 | 標記 |
|---|---|
| 新專案 | `本專案採用 teiso：專案文件是實作的依據，變更時使用 teiso skill。` |
| 既有專案 | `本專案採用 teiso (既有專案，自 YYYY-MM-DD 導入，之前的部分不回補)：專案文件是實作的依據，變更時使用 teiso skill。` |
