# BDD 行為驅動情境 — FreshChef AI

> **版本:** v1.0 | **更新:** 2026-12-11 | **來源:** `docs/02-prd.md` v0.3.2（AC 編號一一對應）
> 格式依 `VibeCoding_Workflow_Templates/03_behavior_driven_development_guide.md`。每個 Feature 實作時拆成 `tests/features/<name>.feature`。
> 標籤：`@W1`～`@W4` 交付週次；`@pending` = PRD 標「待決／建議，待確認」，不得當成已確認需求。

---

## 共用背景（所有 Feature）

```gherkin
Background:
  Given 我已登入會員帳號
  And 今天是 2026-12-11
```

---

## US-00 帳號與設定 — `account_settings.feature`

```gherkin
Feature: 帳號與設定
  # 對應 PRD: US-00

  @happy-path @smoke-test @W1
  Scenario: 新會員註冊後依序完成設定（AC-00.1）
    Given 我尚未註冊
    When 我用新 email 與 8 碼以上密碼註冊
    Then 我應自動登入
    And 我應依序看到「廚具」「口味」「忌口」三個設定步驟，每步都可略過
    When 我完成設定
    Then 我應進入首頁
    And 我下次登入時不應再看到設定步驟

  @sad-path @W1
  Scenario Outline: 註冊與登入錯誤（AC-00.2）
    When 我以 "<情境>" 送出
    Then 我應看到 "<訊息>"

    Examples:
      | 情境                 | 訊息               |
      | 已註冊的 email 註冊  | 此 email 已註冊    |
      | 7 碼密碼註冊         | 密碼至少 8 碼      |
      | 錯誤密碼登入         | 帳號或密碼錯誤     |

  @happy-path @W1
  Scenario: 設定可儲存與清空（AC-00.3）
    When 我選擇廚具「平底鍋、電鍋」與忌口「甲殼類」並儲存
    And 我重新整理頁面
    Then 我的設定應仍在
    When 我清空所有設定並儲存
    Then 我的設定應為空

  @edge-case @W1
  Scenario: 未設定廚具時不篩廚具（AC-00.4）
    Given 我沒有設定任何廚具
    When 我查看推薦
    Then 推薦不應依廚具篩選
    And 我應看到「尚未設定廚具，推薦可能用到你沒有的廚具」

  @W1
  Scenario: 忌口只能從清單選（AC-00.5）
    When 我設定忌口
    Then 我只能從 11 類過敏原或單一品種中選擇，沒有自由輸入
    And 我應看到「請列出你和常一起吃飯的人不能吃的東西」

  @sad-path @W2
  Scenario: 不能存取其他會員資料（AC-00.6）
    Given 會員 B 有一筆食材
    When 我以會員 A 的身分查詢或修改該筆資料
    Then 我應看到「找不到資料」
    And 會員 B 的資料應不變
```

## US-01 拍照入庫 — `photo_intake.feature`

```gherkin
Feature: 拍整桌照片入庫並取得建議使用日
  # 對應 PRD: US-01（G-01）

  @happy-path @smoke-test @W1
  Scenario: 照片辨識出食材卡，尚未寫入（AC-01.1）
    When 我上傳一張有菠菜、雞蛋、一個碗的照片
    Then 我應看到菠菜、雞蛋各一張食材卡，含保存方式與估算效期
    And 我不應看到碗
    And 我的食材不應新增任何資料

  @W1
  Scenario: 認錯時改選候選（AC-01.2）
    Given 辨識清單有一列認錯
    When 我按「不是」
    Then 我應看到分數 ≥ 0.4 的候選
    But 沒有候選時應直接開啟品種下拉

  @edge-case @W1
  Scenario: 低信心要求手選（AC-01.3）
    Given 某列第一猜測分數 < 0.4
    Then 該列應顯示「看不出來，請手選」並開啟下拉

  @W1
  Scenario Outline: 修改後重新估算效期（AC-01.4）
    When 我 "<修改>"
    Then "<結果>"

    Examples:
      | 修改                     | 結果                               |
      | 改某張卡的保存方式       | 該卡效期依保存建議重新估算         |
      | 改頂端購買日             | 全部卡片重新估算                   |
      | 選了沒有建議天數的品種   | 效期空白，手動填寫後才能入庫       |

  @W1
  Scenario: 首次入庫建立品種與預設值（AC-01.9）
    Given 品種表沒有「菠菜」
    When 我確認入庫「菠菜」，保存方式冷藏、5 天
    Then 品種表應新增「菠菜」並記下冷藏、5 天
    When 我下次辨識或手動新增「 菠菜」
    Then 應沿用同一品種與預設天數，卡片標「上次設定」

  @W1
  Scenario: 補加漏拍的食材（AC-01.5）
    When 我按「＋新增食材」並拍單一食材或手動選品種
    Then 該食材應加入同一份清單

  @happy-path @W1
  Scenario: 確認入庫（AC-01.6）
    When 我按「確認入庫」
    Then 每列應新增一筆「有剩餘」的批次並出現在我的食材

  @sad-path @W1
  Scenario: 效期早於購買日則整批不寫（AC-01.6、R-04）
    Given 清單中一列效期早於購買日
    When 我按「確認入庫」
    Then 整批都不應寫入
    And 該列應標紅「日期不可早於購買日」

  @edge-case @W1
  Scenario Outline: 上傳檔案檢查（AC-01.7）
    When 我上傳 "<檔案>"
    Then "<結果>"

    Examples:
      | 檔案          | 結果                                         |
      | iPhone HEIC   | 自動轉成 JPG 後辨識                           |
      | PDF 檔        | 顯示「請上傳 JPG／PNG，10MB 內」，不建立資料 |
      | 12MB JPG      | 顯示「請上傳 JPG／PNG，10MB 內」，不建立資料 |

  @sad-path @W1
  Scenario: 辨識失敗（AC-01.8、R-03）
    Given 影像辨識逾時或錯誤
    When 我上傳照片
    Then 我應看到「辨識失敗，可重試或改手動新增」
    And 不應建立任何資料，照片不應存在伺服器
```

## US-02 該先用的食材 — `freshness.feature`

```gherkin
Feature: 看到該先用的食材
  # 對應 PRD: US-02（G-01）

  Background:
    Given 我有剩餘天數 −2、0、2、5 天的四個批次

  @happy-path @smoke-test @W1
  Scenario: 依剩餘天數排序與標示（AC-02.1）
    When 我查看我的食材
    Then 順序與標示應為：
      | 剩餘 | 標示                                   |
      | −2   | 已超過建議食用日 2 天，建議不要食用   |
      | 0    | 今日到期                               |
      | 2    | 剩 2 天                                |
      | 5    | 剩 5 天                                |

  @W1
  Scenario: 保鮮提醒只列 3 天內（AC-02.2）
    When 我查看保鮮提醒
    Then 應列出 −2、0、2 天的批次，不列 5 天
    And 首頁應顯示數字 3

  @edge-case @W1
  Scenario: 沒有快到期食材（AC-02.2）
    Given 我只有剩 5 天的批次
    When 我查看保鮮提醒
    Then 我應看到「目前沒有快到期的食材」

  @W1
  Scenario: 已用完的批次隱藏且可改回（AC-02.3）
    When 我把某批次標為「已用完」
    Then 它不應出現在我的食材、保鮮提醒與推薦
    And 我可以在已用完清單把它改回「有剩餘」

  @W1
  Scenario: 刪除批次不可復原（AC-02.4）
    When 我刪除一筆輸入錯誤的批次並確認
    Then 該批次應消失且不能復原

  @W1
  Scenario: 同品種不同天買是不同批次（AC-02.5）
    Given 我在 12/8 與 12/10 各買了雞蛋
    Then 我應看到兩個雞蛋批次，各有效期
```

## US-03 完成料理 — `cook_complete.feature`

```gherkin
Feature: 完成料理並更新庫存
  # 對應 PRD: US-03（G-02）

  @happy-path @smoke-test @W1
  Scenario: 預設扣最早到期的批次（AC-03.1）
    Given 番茄炒蛋需要牛番茄、雞蛋
    And 我有雞蛋兩批，剩 1 天與 5 天
    When 我按「完成料理」
    Then 確認視窗應逐樣列出批次，每樣預設勾選最早到期
    When 我確認
    Then 勾選的批次應變「已用完」，其他不變
    And 我應看到「料理完成，已更新庫存」

  @edge-case @W1
  Scenario: 不勾任何批次（AC-03.2）
    When 我在確認視窗一個都不勾並確認
    Then 應記錄料理完成，庫存不變

  @edge-case @W1
  Scenario: 食材不齊全仍可完成（AC-03.3）
    Given 食譜缺雞蛋
    When 我按「完成料理」
    Then 視窗應多顯示「缺 雞蛋，確定已完成？」

  @edge-case @W1
  Scenario: 含忌口不阻擋（AC-03.4、R-02）
    Given 料理含我的忌口
    When 我完成料理
    Then 不應被阻擋，視窗應顯示紅標

  @sad-path @W1
  Scenario: 連按兩次只更新一次（AC-03.5）
    When 我連按兩次確認
    Then 庫存只應更新一次
```

## US-04 今日推薦 — `daily_recommendation.feature`

```gherkin
Feature: 看今日推薦
  # 對應 PRD: US-04（G-02）

  @happy-path @smoke-test @W1
  Scenario: 優先用快到期食材（AC-04.1、R-06）
    Given 我有雞胸肉剩 1 天、豬肉片剩 4 天
    When 我按推薦
    Then 我應看到 5 道菜
    And 每道都用到至少 1 樣剩 ≤ 3 天的食材
    And 理由寫「用到雞胸肉（剩 1 天）」

  @edge-case @W1
  Scenario: 沒有快到期食材時不受限（AC-04.2）
    Given 我沒有剩 ≤ 3 天的食材
    When 我按推薦
    Then 推薦不受「至少用 1 樣快到期食材」限制

  @W1
  Scenario Outline: 排除忌口開關（AC-04.3、R-02）
    Given 我的忌口是「甲殼類」
    When 我以「排除忌口：<選項>」推薦
    Then "<結果>"

    Examples:
      | 選項   | 結果                                 |
      | 是     | 含蝦的菜不出現                       |
      | 否     | 照常出現並紅標「含你的忌口：蝦」     |
      | 未選   | 照常出現並紅標「含你的忌口：蝦」     |

  @W1
  Scenario: 缺料菜排後面（AC-04.4）
    Given 某道菜缺雞蛋
    Then 卡片應標「缺 1 樣：雞蛋」並排在齊全的菜之後

  @W1
  Scenario: 資料庫不足由 AI 補（AC-04.5）
    Given 資料庫符合條件的只有 2 道
    When 我按推薦
    Then AI 應補 3 道，通過檢查後先存再顯示

  @sad-path @W1
  Scenario Outline: AI 失敗降級（AC-04.6、R-03）
    Given AI 15 秒沒回或錯誤
    And 資料庫符合條件的有 <N> 道
    When 我按推薦
    Then 我應看到 "<訊息>"

    Examples:
      | N | 訊息                                   |
      | 5 | 目前為基本推薦                         |
      | 2 | 只找到 2 道                            |
      | 0 | 目前沒有適合的菜，先新增食材吧         |

  @W1
  Scenario: 重新推薦不重複（AC-04.7）
    When 我按「重新推薦」
    Then 新清單不應包含剛才出現過的菜

  @edge-case @W1
  Scenario: 不使用過期食材（AC-04.8）
    Given 我有一批已過期的食材
    When 我按推薦
    Then 推薦不應使用該批次

  @W2
  Scenario: 自選道數（AC-04.9）
    When 我選道數 8 並推薦
    Then 我應看到 8 道菜

  @W2
  Scenario: 套用口味偏好（AC-04.10）
    Given 我喜歡台式
    When 我以「套用偏好：是」推薦
    Then 台式菜應排前面
```

## US-05 排一週晚餐 — `weekly_plan.feature`

```gherkin
Feature: 排一週晚餐（健康管家）
  # 對應 PRD: US-05（G-03）

  @happy-path @smoke-test @W2
  Scenario: 預算內排出 7 天（AC-05.1）
    When 我以預算 NT$1,500、人數 3 排一週
    Then 我應看到 7 天菜色與理由的預覽
    And 估計總額應 ≤ NT$1,500
    And 保存期短的食材應排前面

  @sad-path @W2
  Scenario: 預算不足（AC-05.2）
    Given 預算內排不出 7 天
    When 我排一週
    Then 應排出可排的天數並顯示「預算不足，最低需 NT$…」

  @W2
  Scenario: 確認才存、取消不存（AC-05.3、R-01）
    When 我在預覽按「確認並存計畫」
    Then 應存成本週計畫，重新整理後仍在
    But 若我按「取消」則不應儲存

  @pending @W2
  Scenario: 均衡檢查不阻擋（AC-05.4，門檻待決）
    Given 均衡檢查發現問題
    Then 我應看到檢查結果與建議，但仍可儲存

  @W2
  Scenario: 取代既有計畫前詢問（AC-05.5）
    Given 我已有本週計畫
    When 我再排一週並確認
    Then 我應先被詢問「要取代本週計畫嗎？」

  @W2
  Scenario: 存計畫後去採買（AC-05.6）
    When 存計畫後我在「需要採買？」選是
    Then 應進入是否採買清單，來源為計畫
```

## US-06 換菜 — `swap_dish.feature`

```gherkin
Feature: 換菜
  # 對應 PRD: US-06（G-03）

  @happy-path @W2
  Scenario: 只換指定那天（AC-06.1）
    Given 本週計畫週三是番茄炒蛋
    When 我「換這天的菜」並挑「板豆腐」
    Then 我應看到用板豆腐的候選菜
    When 我選一道
    Then 只有週三更新

  @sad-path @W2
  Scenario: 沒有候選（AC-06.2）
    Given 候選為空
    Then 我應看到「沒有符合的菜色，換一樣食材試試」，計畫不變
```

## US-07 是否採買、比價與入庫 — `shopping.feature`

```gherkin
Feature: 是否採買、比價與入庫（採買管家）
  # 對應 PRD: US-07（G-04）

  @happy-path @smoke-test @W2
  Scenario: 只列缺的食材（AC-07.1）
    Given 番茄炒蛋缺雞蛋，家裡有牛番茄
    When 我在食譜按「缺的去採買」
    Then 是否採買清單應列雞蛋並預設勾選，不列牛番茄

  @edge-case @W2
  Scenario Outline: 過期與重複（AC-07.2）
    Given "<狀況>"
    Then 雞蛋應 "<結果>"

    Examples:
      | 狀況                   | 結果                        |
      | 家裡的雞蛋已過期       | 列為要買                    |
      | 雞蛋已在採買清單       | 灰色顯示「已在採買清單」    |

  @W2
  Scenario: 不採買就回原推薦（AC-07.3）
    When 我在是否採買清單按「否」
    Then 清單應丟掉，回到原本那份推薦清單，不重新推薦

  @W2
  Scenario: 加入採買清單並去重（AC-07.4）
    When 我按「是」
    Then 勾選項目加入採買清單，同品種只一項並標出哪些菜要用
    And 進入比價

  @happy-path @W2
  Scenario: 即時比價分組（AC-07.5）
    When 我在採買清單按「比價」
    Then 五家賣場應同時查詢，查到一家先顯示一家
    And 每項選最便宜且有貨的賣場，依賣場分組並顯示小計、總額與查詢時間
    And 知道重量時以每 100g 比較，否則標「依包裝」

  @sad-path @W2
  Scenario Outline: 賣場查不到或缺貨（AC-07.6、R-05）
    Given "<狀況>"
    Then 我應看到 "<訊息>"

    Examples:
      | 狀況                      | 訊息                             |
      | 某家 15 秒沒回或被擋      | 此賣場暫時查不到（其他家照常）   |
      | 某項五家都缺貨            | 目前都缺貨（不計入總額）         |

  @W2
  Scenario: 手動換賣場（AC-07.7）
    When 我把某項換到另一家
    Then 它應移到該家分組，小計與總額更新

  @pending @W2
  Scenario: 買完入庫（AC-07.8，未勾刪除提示待確認）
    Given 我勾選 2 樣已買、1 樣沒勾
    When 我按「買完入庫」
    Then 我應看到「未勾選的 1 樣會從清單移除，確定嗎？」
    When 我確定
    Then 已勾的應出現在確認清單，含預設保存方式與估算效期
    When 我確認入庫
    Then 應新增批次、項目從清單移除，並回到原食譜
```

## US-08 健康週報 — `weekly_report.feature`

```gherkin
Feature: 健康週報（健康管家）
  # 對應 PRD: US-08（G-03）

  @happy-path @W4
  Scenario: 週日產生週報（AC-08.1）
    Given 本週完成 5 道料理
    When 週日排程執行
    Then 我應看到週報：完成幾道、均衡檢查結果、過期未用的食材數、計畫預算與估計花費

  @edge-case @W4
  Scenario: 沒有料理或排程漏跑（AC-08.2）
    Given 本週沒有完成料理
    Then 週報應顯示「本週沒有完成的料理」
    And 排程漏跑時下次應補產生，一週只有一份
```

## US-09 健康選項 — `healthy_option.feature`

```gherkin
Feature: 健康選項（可砍第二順位）
  # 對應 PRD: US-09

  @W4
  Scenario Outline: 少油少鹽版本（AC-09.1）
    When 我推薦時勾 "<選項>"
    Then "<結果>"

    Examples:
      | 選項       | 結果                                         |
      | 少油       | 推薦換成少油版本                             |
      | 不勾       | 照原推薦                                     |
      | 少鹽（無較健康做法） | 保留原食譜並說明「這道菜沒有少油／少鹽版本」 |
```

## US-10 偏好記憶 — `preference_memory.feature`

```gherkin
@pending
Feature: 偏好記憶（細節待確認）
  # 對應 PRD: US-10（G-05，W3）

  @W3
  Scenario: 讚與倒讚（AC-10.1）
    When 我在推薦卡片或完成料理後按讚或倒讚
    Then 應記錄這道菜的評價

  @W3
  Scenario: 倒讚的菜不再出現且可恢復（AC-10.2）
    Given 我倒讚了某道菜
    When 之後以「套用偏好：是」推薦
    Then 該菜不應出現
    And 我可以在「我的口味」恢復

  @W3
  Scenario: 評論整理成偏好短句（AC-10.3）
    Given 我累積了評論
    Then 「我的口味」應顯示整理後的偏好短句，可看可刪

  @W3
  Scenario: 偏好不能蓋過排除忌口（AC-10.4）
    Given 我按讚了一道含蝦的菜，忌口為甲殼類
    When 我以「排除忌口：是、套用偏好：是」推薦
    Then 該菜不應出現
```

---

## 覆蓋對照

| US | AC 數 | Scenario 涵蓋 | 待決（@pending） |
|---|---|---|---|
| US-00 | 6 | 全部 | — |
| US-01 | 9 | 全部 | — |
| US-02 | 5 | 全部 | — |
| US-03 | 5 | 全部 | — |
| US-04 | 10 | 全部 | — |
| US-05 | 6 | 全部 | AC-05.4 門檻 |
| US-06 | 2 | 全部 | — |
| US-07 | 8 | 全部 | AC-07.8 提示 |
| US-08 | 2 | 全部 | — |
| US-09 | 1 | 全部 | — |
| US-10 | 4 | 全部 | 整個 Feature |

未涵蓋：PRD「產品規則」表中「新增食材連按兩次」（W1 允許重複、W2 待確認），待決定後補 Scenario。
