# 架構與設計文件 - FreshChef AI

> **版本:** v1.0 | **更新:** 2026-12-12 | **狀態:** 草稿
> **來源:** `docs/02-prd.md` v0.3.2、`docs/系統架構圖.png`、ADR-001～011（本資料夾）。
> 格式依 `VibeCoding_Workflow_Templates/05_architecture_and_design_document.md`。
> 標「**待確認**」的內容是推論或尚未決定，不是既成事實。

---

## 第 1 部分：架構總覽

### 1.1 C4 模型

#### 1.1.0 命名防呆

| 術語 | 指什麼 | 勿混淆 |
| :--- | :--- | :--- |
| **C4 System Context / Container / Component** | 架構圖縮放層級 | ≠ PRD 的 M1～M7「模組負責人」分工 |
| **M1～M7** | PRD 中的負責人分工代號（M2=VLM、M3=保存建議／營養、M4=LLM、M5=偏好、M6=健康／排程、M7=批發商） | ≠ C4 Container；本文不以 M 代號命名 Container |
| **W1～W4** | 交付週次（milestone） | ≠ 版本號 |
| **功能層**（架構圖） | 核心服務與 Agent 所在的邏輯層 | ≠ C4 Container；它是 API Container 內的 Component 群 |
| **Agent** | 用 LLM 規劃、呼叫服務產生草稿的業務元件 | ≠ Claude Code 的 agents；≠ 獨立 process |

#### 1.1.2 Container 清單

| Container | 類型 | 技術 | 何時啟用 | L3 圖 |
| :--- | :--- | :--- | :---: | :---: |
| Web 前端 | UI（瀏覽器內執行） | HTML/CSS/JS + Bootstrap | W1 | 略：前端另一團隊，依 12 號文件 |
| API 應用 | Process | Python・FastAPI（內含 APScheduler，ADR-009） | W1 | ✅ 下方 |
| 主資料庫 | Database | PostgreSQL | W1 | 表代圖 → §4.1 |
| 地端 LLM 服務 | Process | 千問 Qwen（推論伺服器**待確認**） | 待開發（ADR-008） | 略：第三方模型伺服器 |

**外部系統清單**

| 類別 | 系統 | 用途 | 狀態 |
| :--- | :--- | :--- | :--- |
| 資料源 | 雲端 VLM API | 食材辨識（ADR-007） | 待定 |
| 資料源 | 雲端 LLM API | 推薦補菜、Agent（ADR-008） | 地端完成前使用 |
| 資料源 | 食藥署營養資料 | 熱量、蛋白質、脂肪 | 即時串接，W3 |
| 資料源 | 五家批發商網站 | 價格與線上庫存（ADR-005） | 即時串接，待確認 |
| 交易 | — | 無：不做線上下單（PRD 非目標） | — |
| 推送 | — | 無：保鮮提醒只在網頁顯示（NG-15） | — |
| 備份 | 資料庫備份 | **待確認** | — |
| 雲端 IaaS | 部署平台 | **待確認** | — |

#### L1 — System Context

```mermaid
flowchart TB
    user["會員<br/>(Person)<br/>自己買菜、下廚的人"]

    subgraph boundary["FreshChef AI 軟體系統"]
        sys["FreshChef AI"]
    end

    vlm[("雲端 VLM API")]
    llm[("LLM（雲端 API／地端 Qwen）")]
    fda[("食藥署營養資料")]
    shops[("五家批發商網站")]
    iaas["雲端平台（待確認）"]

    user -->|"HTTPS：管理食材、看推薦、排計畫、採買"| sys
    sys -->|"HTTPS：送照片辨識品種與保存方式"| vlm
    sys -->|"HTTPS：產生食譜、計畫、偏好摘要"| llm
    sys -.->|"HTTPS：查營養成分（W3）"| fda
    sys -->|"HTTPS：即時查價格與庫存"| shops
    sys -.->|"託管（待確認）"| iaas
```

#### L2 — Container（Current，W1～W2）

```mermaid
flowchart TB
    user["會員"]

    subgraph boundary["FreshChef AI"]
        web["《container》<br/>Web 前端<br/>HTML/JS/Bootstrap"]
        api["《container》<br/>API 應用<br/>FastAPI + APScheduler"]
        db[("《database》<br/>主資料庫<br/>PostgreSQL")]
        qwen["《container》<br/>地端 LLM 服務<br/>Qwen（待開發）"]
    end

    vlm[("雲端 VLM API")]
    cllm[("雲端 LLM API")]
    shops[("五家批發商")]
    fda[("食藥署營養")]

    user -->|"HTTPS（瀏覽器）"| web
    web -->|"HTTPS/JSON：RESTful 約 60 項操作"| api
    api -->|"SQL（交易）"| db
    api -->|"HTTPS：辨識"| vlm
    api -->|"HTTPS：產生"| cllm
    api -->|"HTTPS：並行查價"| shops
    api -.->|"HTTP：產生（切換後）"| qwen
    api -.->|"HTTPS：營養（W3）"| fda
```

#### L2 — Container（Target，全部 milestone 完成）

```mermaid
flowchart TB
    user["會員"]

    subgraph boundary["FreshChef AI"]
        web["《container》<br/>Web 前端"]
        api["《container》<br/>API 應用<br/>FastAPI + APScheduler"]
        db[("《database》<br/>PostgreSQL")]
        qwen["《container》<br/>地端 LLM 服務<br/>Qwen"]
    end

    vlm[("VLM（雲端或自架）")]
    shops[("五家批發商")]
    fda[("食藥署營養")]

    user -->|"HTTPS"| web
    web -->|"HTTPS/JSON"| api
    api -->|"SQL"| db
    api -->|"HTTP：產生食譜、計畫、週報"| qwen
    api -->|"HTTPS：辨識"| vlm
    api -->|"HTTPS：查價"| shops
    api -->|"HTTPS：營養"| fda
```

#### L3 — Component（zoom: Container「API 應用」）

```mermaid
flowchart TD
    subgraph container["Container: API 應用（FastAPI）"]
        subgraph api_layer["介面層 src/api"]
            routers["Routers<br/>登入驗證・user_id 隔離"]
            sched["排程工作<br/>每日報價・每週週報"]
        end
        subgraph app_layer["應用層 src/services、src/agents"]
            s_set["設定服務"]
            s_inv["庫存服務<br/>批次・效期・保鮮提醒"]
            s_rec["推薦服務<br/>選道數・齊全・完成料理"]
            s_plan["計畫服務<br/>一週計畫・換菜"]
            s_shop["採買服務<br/>採買清單・分組・勾選"]
            a_pref["偏好記憶 Agent"]
            a_health["健康管家 Agent"]
            a_buy["採買管家 Agent"]
        end
        subgraph domain_layer["領域層 src/domain"]
            rules["規則<br/>忌口比對・廚具篩選・效期計算・名稱正規化"]
        end
        subgraph infra_layer["基礎設施層 src/integrations、src/core"]
            repo["Repositories（SQL）"]
            vlm_a["VLM adapter"]
            llm_a["LLM adapter<br/>逾時・費用上限"]
            shop_a["批發商 adapter"]
            fda_a["營養 adapter"]
        end
    end

    routers -->|call| s_set & s_inv & s_rec & s_plan & s_shop
    sched -->|call| a_health & s_shop
    s_rec -->|call 缺料| a_buy
    a_buy -->|call 買完入庫草稿| s_inv
    a_health -->|call| s_plan
    a_pref -->|call| s_rec
    s_inv & s_rec & s_plan -->|call| rules
    s_inv -->|call| vlm_a
    s_rec & a_health & a_pref & a_buy -->|call| llm_a
    a_buy -->|call| shop_a
    a_health -.->|"call（W3）"| fda_a
    s_set & s_inv & s_rec & s_plan & s_shop -->|call| repo
```

- 領域層不依賴基礎設施層。Agent 只呼叫服務，不直接用 Repository（ADR-002）。
- **src/domain** 是本文提出的新路徑（CLAUDE.md 原建議結構沒有），已同步更新 CLAUDE.md。

#### L4 — Code

略，實作後連結 `10_class_relationships_template.md`。

---

### 1.2 DDD 戰略設計

#### C4 Container ↔ DDD 限界上下文

| 限界上下文 | 類型 | 主要落在 Container | 備註 |
| :--- | :--- | :--- | :--- |
| 會員與設定 | 支援 | API 應用 | 帳號、廚具、口味、忌口 |
| 食材庫存 | **核心** | API 應用 | 品種、批次、效期、保鮮提醒 |
| 料理推薦 | **核心** | API 應用 | 食譜、推薦、完成料理 |
| 健康計畫 | 核心 | API 應用 | 一週計畫、均衡、週報 |
| 採買 | 支援 | API 應用 | 採買清單、比價 |
| 偏好 | 支援 | API 應用 | 讚、倒讚、評論、偏好短句 |
| 外部資料 | 通用 | API 應用（adapters） | VLM、LLM、批發商、營養 |

#### 通用語言

| 術語 | 定義 |
| :--- | :--- |
| 會員 | 一個帳號一個人；PRD v0.3 取代「家庭」 |
| 品種 | 食材種類（如「菠菜」）；確認入庫時建立，帶預設保存方式與天數（ADR-010） |
| 批次 | 某天買的某品種一份；狀態「有剩餘／已用完」；同品種不同天是不同批次 |
| 效期／建議食用日 | 購買日＋保存天數；是建議，不是食品安全保證（R-07） |
| 剩餘天數 | 效期 − 今天；≤ 3 天為「優先使用」 |
| 忌口 | 11 類過敏原或單一品種；由程式比對（R-02） |
| 齊全 | 食譜所需、能對應品種表的食材都有剩餘批次；調味料不算（D23） |
| 草稿 | AI 產生、尚未經使用者確認的結果；不寫入資料庫（R-01） |
| 基本推薦 | 只用資料庫食譜的推薦（AI 失敗時，R-03） |
| 是否採買清單 | 缺料的暫時清單；按「是」才進採買清單 |
| 採買清單 | 待買項目，同品種一項，記錄哪些菜要用 |

#### 限界上下文圖

```mermaid
graph LR
    subgraph ext["外部資料（通用）"]
        X[VLM/LLM/批發商/營養 adapters]
    end
    subgraph member["會員與設定"]
        M[設定]
    end
    subgraph inv["食材庫存（核心）"]
        I[品種・批次]
    end
    subgraph rec["料理推薦（核心）"]
        R[食譜・推薦]
    end
    subgraph plan["健康計畫"]
        P[計畫]
    end
    subgraph shop["採買"]
        S[採買清單]
    end
    subgraph pref["偏好"]
        F[偏好]
    end

    X ==>|"ACL：隔離外部格式"| I
    X ==>|"ACL"| R
    X ==>|"ACL"| S
    M ==>|"PL：忌口・廚具・口味"| R
    I ==>|"CS：庫存供應推薦"| R
    I ==>|"CS"| P
    R ==>|"CS：缺料"| S
    S ==>|"CS：買完入庫草稿"| I
    F ==>|"PL：偏好短句"| R
    R ==>|"SK：食譜"| P
```

#### 1.2.5 DDD 戰術設計

| DDD 元素 | 程式碼位置（建議） | 說明 |
| :--- | :--- | :--- |
| **Entity** | `src/models/` | 會員、品種、批次、食譜、計畫、採買項目、評價 |
| **Value Object** | `src/domain/` | 效期、剩餘天數、忌口集合、價格（含單位、每 100g） |
| **Aggregate Root** | `src/domain/` | 批次（狀態轉換）、一週計畫（7 天一致性）、採買清單（同品種一項） |
| **Domain Service** | `src/domain/` | 忌口比對、齊全判斷、效期估算、名稱正規化 |
| **Domain Event** | — | POC 不實作事件匯流排；「料理完成」以交易紀錄表保存 |
| **Repository** | `src/repositories/` 或 `src/core/` | 每個 Aggregate 一個 |
| **Anti-Corruption Layer** | `src/integrations/` | VLM、LLM、批發商、營養 adapters（ADR-007、008） |
| **Specification** | `src/domain/` | 推薦篩選條件（快到期、廚具、忌口開關） |

---

### 1.3 分層架構

| 層 | 程式碼位置 | 職責 |
| :--- | :--- | :--- |
| 介面層 | `src/api/` | 路由、驗證、user_id 注入、排程進入點 |
| 應用層 | `src/services/`、`src/agents/` | 用例：入庫、推薦、完成料理、排計畫、比價；交易邊界 |
| 領域層 | `src/domain/` | 純規則，不依賴框架或資料庫 |
| 基礎設施層 | `src/integrations/`、`src/core/`、Repositories | DB、外部 API、設定 |

### 1.4 技術選型

| 分類 | 選用技術 | 選擇理由 | 備選方案 | ADR |
| :--- | :--- | :--- | :--- | :--- |
| 後端框架 | FastAPI | async 適合大量外部呼叫；Python AI 生態 | Django、Node | ADR-001 |
| 資料庫 | PostgreSQL | 交易支撐 R-04 | SQLite（僅展示） | ADR-001 |
| 排程 | APScheduler（程序內） | 零額外部署 | 獨立 worker、Celery beat | ADR-009 |
| VLM | 雲端 API（暫定） | W1 可用 | 自架 | ADR-007 |
| LLM | 供應者介面：雲端 → Qwen | 不被地端進度卡住 | 只用其一 | ADR-008 |
| 快取 | 不使用 | POC 規模不需要 | Redis | — |
| 訊息佇列 | 不使用 | 單體、同步交接即可 | — | — |
| 容器編排 | **待確認** | — | Docker Compose | — |
| 可觀測性 | **待確認** | — | — | — |
| CI/CD | **待確認** | — | GitHub Actions | — |

---

## 第 2 部分：需求摘要

### 功能性需求

- FR-1：帳號、設定（廚具、口味、忌口）與會員資料隔離（US-00）
- FR-2：拍照辨識入庫、食材卡確認、品種預設值（US-01）
- FR-3：依剩餘天數排序、保鮮提醒、已用完與刪除（US-02）
- FR-4：完成料理並扣庫存（US-03）
- FR-5：今日推薦：快到期優先、先資料庫後 LLM、忌口開關（US-04）
- FR-6：排一週晚餐與換菜（US-05、US-06）
- FR-7：是否採買、即時比價、買完入庫（US-07）
- FR-8：健康週報（US-08，W4）
- FR-9：少油少鹽健康選項（US-09，W4）
- FR-10：偏好記憶（US-10，W3，細節待確認）

### 非功能性需求

| 分類 | 需求描述 | 目標值 | 來源 |
| :--- | :--- | :--- | :--- |
| 性能 | LLM 呼叫逾時降級 | 15 秒 | R-03 |
| 性能 | 單一批發商查詢逾時 | 15 秒 | AC-07.6 |
| 性能 | 一般 API 延遲 | **待確認** | — |
| 一致性 | 入庫、完成料理、存計畫全有全無 | 100% | R-04 |
| 冪等 | 完成料理連按兩次只更新一次 | — | AC-03.5 |
| 成本 | AI 每日費用上限 | **待決（M4）** | R-03 |
| 安全性 | 會員隔離，越權回「找不到資料」 | — | AC-00.6 |
| 安全性 | 密碼至少 8 碼；傳輸 HTTPS | — | AC-00.2、架構圖 |
| 隱私 | 照片不落地 | — | AC-01.8、ADR-011 |
| 上傳 | JPG／PNG／HEIC，10MB 內 | — | AC-01.7 |
| 可用性 | 課程 demo 用，無正式 SLA | — | 假設 |

---

## 第 3 部分：系統設計

### 3.1 架構模式

- **模式**：模組化單體（一個 FastAPI 程序 + PostgreSQL）
- **選擇理由**：見 ADR-001、ADR-002。

### 3.2 系統元件圖

見 §1.1。

### 3.3 元件職責

| 元件 | 核心職責 | 依賴 |
| :--- | :--- | :--- |
| 設定服務 | 帳號、廚具、口味、忌口 | Repository |
| 庫存服務 | 辨識草稿、確認入庫、批次狀態、保鮮提醒 | VLM adapter、規則、Repository |
| 推薦服務 | 篩選、資料庫優先、LLM 補足、完成料理 | LLM adapter、規則、Repository |
| 計畫服務 | 一週計畫、換菜、取代確認 | 規則、Repository |
| 採買服務 | 是否採買清單、採買清單、分組、勾選 | Repository |
| 健康管家 Agent | 排一週、均衡與預算檢查、健康選項、週報 | 計畫服務、LLM、營養 adapter |
| 採買管家 Agent | 去重、五家比價、買完入庫草稿 | 批發商 adapter、庫存服務 |
| 偏好記憶 Agent | 整理讚、倒讚、評論為偏好短句 | LLM adapter、推薦服務 |

### 3.4 關鍵使用者旅程

#### UJ-1 拍照入庫（US-01）

```mermaid
sequenceDiagram
    actor U as 會員
    participant W as Web 前端
    participant A as API 應用
    participant V as 雲端 VLM
    participant D as PostgreSQL

    U->>W: 上傳整桌照片
    W->>A: POST 辨識（HTTPS，multipart）
    A->>A: 檢查格式與大小、HEIC 轉 JPG（記憶體內）
    A->>V: 送圖辨識（HTTPS）
    alt 成功
        V-->>A: 品種＋分數＋保存方式
        A->>D: 查品種預設天數（SQL，唯讀）
        A-->>W: 食材卡草稿（不寫入）
        U->>W: 修改後按「確認入庫」
        W->>A: POST 確認入庫
        A->>D: 交易：建品種（若無）＋新增批次
        alt 任一列日期不合規
            A-->>W: 整批不寫，該列標紅
        else
            D-->>A: commit
            A-->>W: 入庫完成
        end
    else 逾時或錯誤
        A-->>W: 「辨識失敗，可重試或改手動新增」
    end
```

#### UJ-2 今日推薦（US-04）

```mermaid
sequenceDiagram
    actor U as 會員
    participant A as API 應用
    participant D as PostgreSQL
    participant L as LLM

    U->>A: GET 推薦（排除忌口、套用偏好）
    A->>D: 讀有剩餘批次、設定、偏好
    A->>D: 查符合條件的食譜
    alt 資料庫不足 N 道
        A->>L: 請求補菜（15 秒逾時）
        alt 成功且通過忌口／廚具檢查
            L-->>A: 食譜
            A->>D: 先存食譜
        else 逾時／錯誤／超過費用上限
            A-->>A: 標記「目前為基本推薦」
        end
    end
    A-->>U: N 道菜＋理由＋缺料與忌口紅標
```

#### UJ-3 缺料採買到入庫（US-07）

```mermaid
sequenceDiagram
    actor U as 會員
    participant A as API 應用
    participant S as 五家批發商
    participant D as PostgreSQL

    U->>A: 「缺的去採買」
    A-->>U: 是否採買清單（缺的食材）
    U->>A: 按「是」
    A->>D: 加入採買清單（同品種一項）
    U->>A: 按「比價」
    par 五家並行（各 15 秒逾時）
        A->>S: 查價格與庫存（HTTPS）
        S-->>A: 結果或逾時
    end
    A-->>U: 依賣場分組、小計、總額、查詢時間
    U->>A: 勾選已買，按「買完入庫」
    A-->>U: 入庫草稿（預設保存方式與效期）
    U->>A: 確認
    A->>D: 交易：新增批次＋移除採買項目
    A-->>U: 回到原食譜
```

---

## 第 4 部分：資料架構

### 4.1 資料模型（初稿）

```mermaid
erDiagram
    USER ||--o{ USER_EQUIPMENT : has
    USER ||--o{ USER_ALLERGY : has
    USER ||--o{ USER_CUISINE : likes
    USER ||--o{ BATCH : owns
    USER ||--o{ COOK_LOG : records
    USER ||--o{ WEEKLY_PLAN : owns
    USER ||--o{ SHOPPING_ITEM : owns
    USER ||--o{ RATING : gives
    USER ||--o{ WEEKLY_REPORT : receives
    VARIETY ||--o{ BATCH : "is kind of"
    VARIETY ||--o{ RECIPE_INGREDIENT : used_in
    RECIPE ||--o{ RECIPE_INGREDIENT : needs
    RECIPE ||--o{ COOK_LOG : cooked
    RECIPE ||--o{ PLAN_DAY : scheduled
    RECIPE ||--o{ RATING : rated
    WEEKLY_PLAN ||--|{ PLAN_DAY : contains
    COOK_LOG ||--o{ COOK_LOG_BATCH : consumes
    BATCH ||--o{ COOK_LOG_BATCH : consumed_by

    USER {
        uuid id PK
        string email UK
        string password_hash
        bool onboarded
    }
    VARIETY {
        uuid id PK
        string normalized_name UK
        string storage_method
        int default_days
    }
    BATCH {
        uuid id PK
        uuid user_id FK
        uuid variety_id FK
        date purchased_on
        date expires_on
        string status
    }
    RECIPE {
        uuid id PK
        string name
        string source "seed|llm"
        string cuisine
    }
    COOK_LOG {
        uuid id PK
        uuid user_id FK
        uuid recipe_id FK
        string idempotency_key UK
        timestamp done_at
    }
    WEEKLY_PLAN {
        uuid id PK
        uuid user_id FK
        date week_start
        int budget
        int people
    }
    SHOPPING_ITEM {
        uuid id PK
        uuid user_id FK
        uuid variety_id FK
        bool bought
    }
    RATING {
        uuid id PK
        uuid user_id FK
        uuid recipe_id FK
        int value
        text comment
    }
    WEEKLY_REPORT {
        uuid id PK
        uuid user_id FK
        date week_start
        json content
    }
```

- 品種表是全域還是每位會員各自一份：**待確認**（PRD 未說明；ADR-010 假設全域）。
- `WEEKLY_PLAN` 與 `WEEKLY_REPORT` 以 (user_id, week_start) 唯一（AC-05.5、ADR-009）。
- `COOK_LOG.idempotency_key` 支撐 AC-03.5 連按兩次只更新一次。

### 4.2 一致性策略

- **強一致（單一交易）**：確認入庫、完成料理（寫 COOK_LOG ＋ 批次改已用完）、存計畫、買完入庫。
- **最終一致**：偏好短句整理、週報（排程產生，可補）。
- **不持久化**：辨識草稿、推薦結果、比價結果、是否採買清單。

### 4.3 資料分類與合規

- PII：email、密碼（只存雜湊）。
- 照片：不落地（ADR-011）；送雲端 VLM 前須查證供應者保存政策。
- 刪除帳號與保留期限：**待確認**（雛型期不處理）。

---

## 第 5 部分：部署與基礎設施

> 部署平台未定，本節為**待確認**的初稿。

### 5.1.1 Dev（當前）

```mermaid
flowchart TB
    subgraph node["Deployment Node: 開發者電腦<br/>macOS / Docker Compose（待確認）"]
        api["《container instance》<br/>API 應用<br/>uvicorn :8000"]
        db[("《container instance》<br/>PostgreSQL :5432")]
    end
    ext[("雲端 VLM / LLM / 批發商")]
    api -->|"SQL :5432"| db
    api -->|"HTTPS :443"| ext
```

### 5.1.2 目標環境

單一雲端主機或 PaaS 上跑**一個** API 實例（ADR-009）＋託管 PostgreSQL；地端 Qwen 部署位置**待確認**。

| 屬性 | 值 |
| :--- | :--- |
| Deployment 模式 | 單實例 |
| 高可用 | 無（課程 demo） |
| Backup | **待確認** |
| 監控 | **待確認** |

### 5.1.3 環境策略

| 環境 | Deployment | 用途 |
| :--- | :--- | :--- |
| Dev | 本機 | 開發 |
| Demo | 單一雲端實例（待確認） | 課程展示 |
| Production | 不在範圍內 | — |

### 5.2 CI/CD、5.3 成本

**待確認**。成本主要來自雲端 VLM／LLM 按次計費，受 AI 每日費用上限控制。

---

## 第 6 部分：跨領域考量

### 6.1 可觀測性

| 維度 | 工具 | 狀態 |
| :--- | :--- | :--- |
| 日誌 | Python logging（結構化） | 建議 |
| 指標 | AI 呼叫次數、費用、逾時率；批發商成功率 | 建議 |
| 追蹤 | — | 不做 |
| 告警 | — | 不做 |

### 6.2 安全性

- 認證方式（session 或 JWT）：**待確認**。
- 授權：每筆查詢以 user_id 過濾，越權回 404（ADR-006）。
- 機密：API key 走環境變數。
- 爬取批發商網站的條款與合法性：**待確認**（ADR-005）。

---

## 第 7 部分：風險與演進

### 7.1 風險登記

| 風險 | 可能性 | 影響 | 緩解策略 |
| :--- | :--- | :--- | :--- |
| 批發商網站阻擋或改版 | 高 | 比價失效 | 單家失敗顯示「暫時查不到」；adapter 隔離（ADR-005） |
| LLM 慢或費用超支 | 中 | 推薦降級 | 15 秒逾時、費用上限、資料庫優先（ADR-004、008） |
| VLM 分數未校準 | 中 | 0.4 門檻失準 | 實測後調整門檻 |
| 品種名稱變體造成重複 | 中 | 忌口與齊全判斷錯誤 | 正規化；必要時加別名表（ADR-010） |
| 新品種沒有過敏原分類 | 中 | 忌口漏判 | **待決**：誰負責歸類 |
| 展示版 SQLite 與 PostgreSQL 行為差異 | 中 | demo 通過、正式壞 | 開發與測試一律用 PostgreSQL |
| 架構圖與 PRD 不一致（家庭／會員、即時／每日報價） | 已發生 | 實作分歧 | 以 PRD 為準，更新架構圖 |

### 7.2 演進路線

| Phase | 範圍與目標 |
| :--- | :--- |
| W1 | 帳號設定、拍照入庫、保鮮提醒、完成料理、今日推薦（固定 5 道） |
| W2 | 會員隔離測試、自選道數、口味偏好、排一週、換菜、採買比價 |
| W3 | 偏好記憶、營養資料、讚與評論 |
| W4 | 健康週報、少油少鹽 |

---

## 第 8 部分：模組詳細設計

見 `07_module_specification_and_tests.md`（尚未撰寫）；驗收情境見 [BDD-freshchef-scenarios.md](BDD-freshchef-scenarios.md)。

---

## 變更紀錄

| 版本 | 日期 | 變更 |
| :--- | :--- | :--- |
| v1.0 | 2026-12-12 | 初版，依 PRD v0.3.2 與架構圖 |

## 未決問題彙整

| 問題 | 影響章節 | 決策人 |
| :--- | :--- | :--- |
| 部署平台、備份、CI/CD | §5 | 全組 |
| 認證方式（session／JWT） | §6.2 | 全組 |
| 品種表全域或每位會員一份 | §4.1 | M3 |
| 新品種過敏原歸類 | §7.1 | M3 |
| 批發商爬取合法性 | §6.2 | M7 |
| 地端 Qwen 部署位置 | §5.1.2 | M4 |
