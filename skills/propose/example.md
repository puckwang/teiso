# Propose：報表匯出改為背景工作

`feature/async-export`

- **改什麼**：報表匯出從 API 同步產生，改成寫入工作、由 worker 產生。
- **為什麼**：大報表超過 30 秒的 request 上限就失敗。
- **代價**：小報表也改走背景工作，要比現在多等幾秒才拿到檔案。
- **範圍**：含 API、Export Worker、前端改為輪詢。

## 要你決定

1. **舊的同步 `POST /exports` 要不要保留一版**　建議：直接換掉。保留要多維護一條路徑，大報表照樣失敗；換掉則呼叫端要同時改，我不知道有哪些呼叫端。
2. **檔案保留多久**　建議：24 小時。拉長會增加 Storage 用量。

## 架構

綠色是新增，黃色是修改。要看的是 Export Worker 只碰 PostgreSQL 與 Object Storage，不接受外部請求。工作佇列是 PostgreSQL 裡的一張表，Worker 與 API 是同一個 image 的兩個 process。

```mermaid
flowchart LR
  Browser --> API
  API -- 寫入工作 --> DB[(PostgreSQL)]
  Worker[Export Worker]:::added -- 取出工作 --> DB
  Worker --> Storage[(Object Storage)]
  Browser -. 下載 .-> Storage
  API:::changed
  classDef added stroke:#1a7f37,stroke-width:2px,fill:#dafbe1,color:#1f2328
  classDef changed stroke:#9a6700,stroke-width:2px,fill:#fff8c5,color:#1f2328
```

## 運作原理

API 寫入工作後立刻回 `202`。前端輪詢，完成後拿到下載連結。

```mermaid
sequenceDiagram
  actor U as 使用者
  participant A as API
  participant P as PostgreSQL
  participant W as Export Worker
  participant S as Object Storage
  U->>A: POST /exports
  A->>P: 寫入工作
  A-->>U: 202 與工作 ID
  W->>P: 取出工作
  W->>S: 上傳檔案
  W->>P: 標記 done
  loop 每 3 秒
    U->>A: GET /exports/{id}
    A-->>U: status
  end
  U->>S: 用下載連結取檔
```

工作的狀態與查詢的回應如下。產生失敗或 worker 當機時回到 `queued` 重試，第 3 次仍失敗就是 `failed`。

| 狀態 | 何時進入 | `GET /exports/{id}` 回傳 |
|---|---|---|
| `queued` | `POST` 成功 | `200`，`status` |
| | 產生失敗，或 worker 當機 5 分鐘後 | |
| `running` | worker 取出工作 | `200`，`status` |
| `done` | 檔案上傳完成 | `200`，`status` 與 `url`。`url` 失效後重查會重新簽發 |
| `failed` | 重試 3 次仍失敗 | `200`，`status` |
| `expired` | `done` 後超過保留時間 | `410` |

## 我選的作法

| 項目 | 選擇 | 捨棄 | 理由 |
|---|---|---|---|
| Queue | PostgreSQL `SKIP LOCKED` | Redis、RabbitMQ | 每天不到 500 件，不值得多維運一個服務 |
| 進度通知 | 輪詢 | WebSocket、SSE | 匯出通常 2 分鐘內完成，輪詢夠用 |

500 件與 2 分鐘取自近 30 天的紀錄。沒有新套件。

## 對外的變更

```
POST /exports            → 202 { "id": "e_81" }
GET  /exports/e_81       → 200 { "status": "done", "url": "https://…" }
```

| 項目 | 現在 | 改成 |
|---|---|---|
| `POST /exports` | `200`，body 是檔案 | `202`，body 是 `{ id }`。**不相容**，見要你決定 1 |
| `GET /exports/{id}` | 無 | 見上方狀態表 |
| 設定 `export.retention_hours` | 無 | 預設 `24`，見要你決定 2 |

## 安全與限制

| 情況 | 行為 | 擋住什麼 |
|---|---|---|
| 查詢別人的工作 | `404` | 不透露工作是否存在 |
| 同一人已有 3 件進行中 | `429` | 單一使用者塞滿佇列 |
| 下載連結 | 簽章網址，15 分鐘失效 | 下載不經過 API 驗證，限制連結外流 |

擋不住的：連結在 15 分鐘內被轉給別人，對方也能下載。

## 文件落點

`docs/architecture.md`、`docs/export.md` (新增)、`docs/api.md`、`docs/configuration.md`。

---

段落都是可選的。小變更只留用得到的，例如：

# Propose：匯出檔名加上日期

`feature/export-filename`

- **改什麼**：匯出的檔名從 `report.csv` 改成 `report-2026-12-06.csv`。
- **為什麼**：同一天下載多份時，瀏覽器會蓋掉或改名成 `report (1).csv`，使用者分不出是哪一天的。

## 對外的變更

| 項目 | 現在 | 改成 |
|---|---|---|
| 下載的檔名 | `report.csv` | `report-<產生的日期>.csv`，日期用伺服器時區 |
