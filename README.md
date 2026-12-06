# teiso

定礎 (ていそ)：建築動工時安放基石，往後的結構都對著它來蓋。

teiso 是一組 agent skill，讓 coding agent 以專案文件為依據開發：先改文件，再依文件實作，合併前檢查兩者一致。目標是不懂專案的人只看文件就能理解專案，不必讀程式。

## 核心規則

| 規則 | 意思 |
|---|---|
| 文件即憲法 | code 不得抵觸專案文件 |
| 永遠一致 | 主分支上的文件永遠等於實作；改一邊，另一邊在同一個分支內跟著改 |
| 沒有另一套 spec | 需求直接改進專案文件 (`README.md`、`docs/`)，人類與 agent 讀同一份 |
| 精簡 | 一事一處、圖表優先，只寫現況 |

完整條文見[憲法](skills/canon/SKILL.md)，作法見[指南](skills/canon/guide.md)。

## Skills

| skill | 用途 |
|---|---|
| `teiso:canon` | 憲法與指南，其餘 skill 開始前先載入 |
| `teiso:init` | 把專案導入 teiso，可重複執行 |
| `teiso:propose` | 動手前說明要做什麼並請開發者核准，也可用來審查方案 |
| `teiso:amend` | 把需求寫進專案文件 |
| `teiso:write-docs` | 撰寫文件：選範本、決定章節、寫得白話精簡 |
| `teiso:build` | 依文件實作 code 與測試 |
| `teiso:verify` | 合併前檢查文件與實作是否一致 |
| `teiso:tidy` | 整理文件的結構與文字，不改變內容 |
| `teiso:adr` | 記錄決策理由與被捨棄的替代方案 |

## 流程

每次變更由開發者選擇審查模式：

```
事前審查：amend ─▶ 人類審文件 ─▶ build ─▶ verify ─▶ 合併
事後審查：amend ─▶ build ─▶ verify ─▶ 人類審文件與 code ─▶ 合併
```

變更涉及架構或有兩種以上合理作法時，`amend` 之前先走 `propose`：開發者確認設計後才改文件。

修 bug、重構、勘誤與整理文件的路徑見[指南的「流程」](skills/canon/guide.md#流程)。

## 安裝

在 Claude Code 中執行 (需 2.1.275 以上)：

```
/plugin install teiso --marketplace puckwang/teiso
```

接著在要導入的專案中執行 `/teiso:init`。

### 建議搭配

teiso 不依賴其他 plugin。下列 plugin 有裝時會一併使用，沒裝也能運作：

| plugin | 用途 | 安裝 |
|---|---|---|
| [`concise`](https://github.com/puckwang/puck-orbit/tree/master/plugins/concise) | 把文件寫得簡單扼要：哪些字該刪、哪些內容不能刪 | `/plugin install concise@puck-orbit` |

專案有自己的寫作規則時，以專案的規則為準。

## 導入後專案會多出什麼

| 項目 | 說明 |
|---|---|
| agent 指令檔中的一行標記 | 寫在 `CLAUDE.md` 或 `AGENTS.md`，表示專案採用 teiso |
| `.teiso/` | 跨 session 的工作暫存，已加入 `.gitignore`，不入庫 |

專案文件的建議架構見[指南的「專案文件架構」](skills/canon/guide.md#專案文件架構)，範本與寫法見 [`teiso:write-docs`](skills/write-docs/SKILL.md)，其中一部分範本來自 [The Good Docs Project](skills/write-docs/good-docs/SOURCE.md)。

## 授權

[Apache-2.0](LICENSE)。`skills/write-docs/good-docs/` 下的檔案來自 The Good Docs Project，採 [MIT No Attribution](skills/write-docs/good-docs/LICENSE)。
