# ADR 索引 — FreshChef AI

> 來源：`docs/02-prd.md` v0.3.2、`docs/系統架構圖.png`。格式：`VibeCoding_Workflow_Templates/04_architecture_decision_record_template.md`。
> 只收「難以逆轉、沒背景會困惑、有真實取捨」的決策。

| ID | 標題 | 狀態 | 對應 PRD |
|---|---|---|---|
| [ADR-001](ADR-001-fastapi-postgresql-monolith.md) | 後端採 FastAPI 單體 + PostgreSQL 主資料庫 | 提議中 | 全部 |
| [ADR-002](ADR-002-agents-in-service-layer.md) | 三隻 AI Agent 與核心服務同一功能層 | 提議中 | 三隻 Agent |
| [ADR-003](ADR-003-ai-suggest-human-confirm.md) | AI 只建議、寫入需使用者確認；忌口與廚具由程式比對 | 提議中 | R-01、R-02、R-04 |
| [ADR-004](ADR-004-db-first-llm-fallback.md) | 推薦先資料庫後 LLM，AI 失敗降級為規則 | 提議中 | R-03、US-04 |
| [ADR-005](ADR-005-realtime-price-comparison.md) | 比價採五家批發商即時查詢 | 提議中（有衝突待確認） | US-07、R-05 |
| [ADR-006](ADR-006-user-id-data-isolation.md) | 會員資料以 user_id 在應用層隔離 | 提議中 | AC-00.6、失敗與取消 |
| [ADR-007](ADR-007-vlm-cloud-api-first.md) | 影像辨識先用雲端 VLM API，保留換自架的介面 | 提議中（待定） | US-01 |
| [ADR-008](ADR-008-llm-provider-abstraction.md) | LLM 經供應者介面，地端 Qwen 與雲端可切換 | 提議中（待開發） | R-03、US-04～10 |
| [ADR-009](ADR-009-scheduler-in-process.md) | APScheduler 先跑在 API 程序內，單一實例 | 提議中 | US-08 |
| [ADR-010](ADR-010-variety-created-on-confirm.md) | 品種表不預先載入，確認入庫時建立 | 提議中 | AC-01.9 |
| [ADR-011](ADR-011-no-photo-storage.md) | 照片辨識完不存伺服器 | 提議中 | AC-01.8 |

狀態全標「提議中」：決策出自 PRD／架構圖，尚未經全組審核。審核後改「已接受」並填審核紀錄。

## 其他文件

- [ARCH-freshchef-architecture-design.md](ARCH-freshchef-architecture-design.md)：架構與設計文件（C4、DDD、ER、時序圖，依 05 模板）。
- [BDD-freshchef-scenarios.md](BDD-freshchef-scenarios.md)：PRD 每條 AC 的 Gherkin 情境（依 03 BDD 模板）。
