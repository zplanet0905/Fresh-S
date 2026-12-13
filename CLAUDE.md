# CLAUDE.md - FreshChef AI

> **專案:** FreshChef AI（後端）
> **描述:** 給在傳統市場買菜、回家下廚的人：拍照入庫無包裝食材並估算效期 → 推薦先用快到期食材的菜色 → 排一週健康菜單 → 缺料比價採買。
> **語言:** Python（FastAPI）
> **建立:** 2026-12-11

## 權威來源

| 要知道什麼 | 去哪 |
|---|---|
| 需求、驗收條件（US-xx／AC-xx）、通用規則 R-01～R-07 | [docs/02-prd.md](docs/02-prd.md) |
| 系統架構（圖） | [docs/系統架構圖.png](docs/系統架構圖.png) |
| 架構與設計（C4、限界上下文、通用語言、ER、時序圖） | [docs/adr/ARCH-freshchef-architecture-design.md](docs/adr/ARCH-freshchef-architecture-design.md) |
| 架構決策與理由 | [docs/adr/README.md](docs/adr/README.md) |
| 行為情境（Gherkin，對應每條 AC） | [docs/adr/BDD-freshchef-scenarios.md](docs/adr/BDD-freshchef-scenarios.md) |

來源衝突時以 PRD 最新版本為準，並指出衝突（例：架構圖仍寫「家庭」，PRD 已改「會員」）。PRD「待決」表裡的項目不得寫成已確認需求。

## 技術棧

- 後端：Python・FastAPI（RESTful，約 60 項操作）
- 資料庫：PostgreSQL（正式）；展示版 SQLite／LocalStorage **不等於**正式資料庫
- 排程：APScheduler，跑在 API 程序內（每日批發商報價、每週健康週報）
- AI：VLM 食材辨識（暫定雲端 API）、LLM（雲端先行，地端千問 Qwen 待開發後切換）
- 外部：食藥署營養資料、五家批發商網站
- 前端（另一 repo／團隊）：HTML/CSS/JS + Bootstrap

## 不可違反的產品規則（實作每個功能都要守）

- **AI 只建議，使用者確認才寫入**（R-01，ADR-003）：VLM／LLM／Agent 只產生草稿。
- **忌口與廚具由程式比對**，不交給 LLM（R-02）。
- **全有全無**：入庫、完成料理、存計畫任一步失敗整筆不寫（R-04）→ 用資料庫交易。
- **AI 失敗降級**：LLM 15 秒逾時、錯誤或超過每日費用上限 → 改用資料庫食譜，顯示「目前為基本推薦」（R-03，ADR-004）。
- **外部資料不造假**：查不到就說查不到，不回 0 或猜測值（R-05）。
- **會員隔離**：每筆資料以 user_id 過濾；越權一律回「找不到資料」（AC-00.6，ADR-006）。
- Agent 只呼叫服務介面，不直接碰資料庫（ADR-002）。
- VLM、LLM 一律經 `integrations/` 介面呼叫，不在服務層直接呼叫供應者 SDK；供應者由環境變數切換（ADR-007、ADR-008）。
- 上傳照片只在請求內處理，不落地（含暫存檔）（ADR-011）。
- 品種在確認入庫時建立，名稱先正規化（去空白、全形轉半形）再比對（ADR-010）。
- 週報以「會員＋週次」唯一鍵寫入；API 單一實例（ADR-009）。

## 開發流程

沒有寫死的命令序列。能力按需載入，路由見 `.claude/skills/INDEX.md`；三層（Rules／Skills／Agents）怎麼一起運作見 `.claude/WORKFLOW.md`。

POC 階段的預設節奏：確認分支 → 想清楚要驗證哪條 AC → 做出最小可動的東西 → 跑起來看。

實作一個 US 時，先從 BDD 文件取出對應 Feature 放到 `tests/features/<name>.feature` 當驗收測試；標 `@pending` 的情境是 PRD 待決項，不得當成已確認需求實作。PRD 的 AC 改了，BDD 文件同一個 PR 一起改。

## 專案規則

`.claude/rules/` 中的常駐規則自動生效：
- golden-rules：來源優先、可追溯、以證據宣告完成、最小必要變更
- git-workflow：先開分支、多 session ref 驗證、commit→push→PR 連貫
- thinking-boundary：速通／深思模式；雛型期走 happy path
- language-register：文件的 L1/L2/L3 語域
- plain-language-answers：對話語域，何時翻到決策層

## 禁止事項

- 不在根目錄建立原始碼檔案 → 使用 `src/`
- 不建立重複檔案（v2、enhanced_、new_）→ 擴展現有
- 不硬編碼可配置的值（API key、逾時、費用上限）→ 使用環境變數
- 不靜默吞噬錯誤 → 明確處理

## 專案結構（標準型，尚未建立）

```
src/
├── api/         # FastAPI routers
├── services/    # 核心服務（設定、庫存、推薦、計畫、採買）
├── agents/      # 健康管家、採買管家、偏好記憶
├── domain/      # 純規則：忌口比對、齊全判斷、效期、名稱正規化（不依賴框架／DB）
├── models/      # 資料模型
├── integrations/# VLM、LLM、食藥署、批發商
└── core/        # 設定、DB、驗證
tests/{unit,integration,features}/
docs/            # PRD、架構圖、adr/
```

結構為建議；分層與相依方向見架構文件 §1.3（domain 不依賴 integrations／DB）。第一次建立程式碼時確認後再寫入本檔。

術語（會員、品種、批次、齊全、草稿…）以架構文件「通用語言」表為準；改模組、新增外部系統時同步更新架構文件。
