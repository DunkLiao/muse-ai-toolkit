# Meta Muse 個人 AI 代理 — 最佳實踐

> 整理自 Meta 官方 Help Center、官方設計／安全文章，以及多份 2026 年教學。
> 適用對象：Muse 個人 AI 代理（`muse.ai`）的一般使用者與開發者。
> 最後更新：2026-12

---

## 目錄

1. [核心心法](#核心心法順序很重要)
2. [入門七步](#入門七步)
3. [權限模型](#權限模型安全核心)
4. [怎麼寫好的請求](#怎麼寫好的請求prompt-公式)
5. [監督與安全](#監督與安全meta-官方-5-條)
6. [Connectors 最佳實踐](#connectors-最佳實踐)
7. [進階能力與記憶](#進階能力與記憶)
8. [開發者專區：自訂 MCP connector](#開發者專區自訂-mcp-connector)
9. [開發者專區：官方 Connector 平台規範](#開發者專區官方-connector-平台規範)
10. [開發者專區：影片 API 與 Muse Code](#開發者專區影片-api-與-muse-code)
11. [方案與額度](#方案與額度)

---

## 核心心法：順序很重要

所有來源都強調同一個順序，不要跳步：

> **先設權限 → 再接應用 → read-only → 小任務 → 檢查 log**

把權限設在「連接任何東西」之前，Muse 會從「多問」而不是「少問」開始，讓你在學習期以安全的方式摸清它怎麼運作。

---

## 入門七步

1. **登入**：`muse.ai` 或 iOS／Android App。確認發行者是 **Meta**（其他 App 也叫 Muse）。
2. **快速設定**：取名，告訴它 1–2 句你想請它幫什麼（例：「幫我整理郵件和行程」）。
3. **先設權限再連接**：進 `Settings → Permissions`，在接任何東西前先設好（見下方權限模型）。
4. **只接一個 App**：`Settings → Connectors` → Connect，或直接說「連接我的 Gmail」。只接第一個任務需要的那個。
5. **能讀就不要全權**：connector 若有 **read-only** 選項，先選讀取就好。
6. **給一個小任務**：具體、有明確「完成線」。
   - ✅ 「找 3 班週五從波士頓到芝加哥、$300 以下的班機並列出來」
   - ❌ 「規劃我的旅行」
7. **每個動作都審核 + 看 log**：每次執行後去 `Assistant 圖示 → Activity log`，對照它實際做了什麼和你以爲它做了什麼。

### 前幾個小任務範例

| 任務 | 範例指令 | 需要的權限 |
|---|---|---|
| 整理收件匣 | 「讀今天未讀的郵件，列出需要回覆的 5 封」 | Email，read-only |
| 先擬不寄 | 「幫那 5 封寫回覆，寄出前先給我看」 | Email，需批准寄出 |
| 比較選項 | 「找會議地點附近 3 間每晚 $200 以下的飯店」 | Web |
| 填表（停在送出前） | 「用我的資料填這份報名表，送出前先停下來」 | Web，需批准送出 |
| 找會議時間 | 「找下週我和共同創辦人都行的 30 分鐘時段，並草擬邀請」 | Calendar |

> 同一類任務先連跑 3–4 次再放手上線。一次好結果只證明「它做得到」，不代表「每次都做得到」。

---

## 權限模型（安全核心）

兩個選項，差異在「哪些動作會先問你」：

| 設定 | 對 Connectors（Gmail／行事曆） | 對網頁 |
|---|---|---|
| **Always ask** | 任何動作（含讀取）都問 | 開任何網站前都問 |
| **Ask for some actions**（預設） | 每次寫入 + 重要讀取才問；例行讀取放行 | 僅在資訊可能分享、或陌生網站時問 |

### 建議

- **初期用 `Always ask`**：連續 3–4 個任務的「噪音」正是你的訓練資料——每張卡片都告訴你 Muse 想做什麼。等卡片不再讓你意外，再**一個 connector 一個**地放寬。
- **動作分 read／write**：
  - `read`：看日曆、讀郵件
  - `write`：寄信、購物
  - 不可逆的動作（寄出、購買）預設一定停下來問。

### 批准選項（依信任度由低到高）

1. `See task details` —— 先看細節
2. **Allow once** —— 最安全，學習期用它
3. Allow for this task
4. Allow for this site
5. Always allow
6. **Deny**

### 放手的三個條件

一個任務可以安全放手，要**同時**符合：

1. 它是以「文件、Email 或日期」形式進來的
2. 只用到你已連的 connector
3. 不可逆的那一步可以等你拍板

三項有任一個不滿足，就先自己留著做。

---

## 怎麼寫好的請求（Prompt 公式）

一個好請求有 **4 個部分**：

1. **成果**：要什麼結果
2. **可用資源**：可以碰哪些資料／工具
3. **不可以做的動作**：明確限制
4. **停止點**：到哪一步必須停下來問你

另一套公式：

```
Do [task] for [對象], using [細節], by [期限], and [批准／輸出偏好]
```

### Meta 官方提示

- **給上下文**：對象、用途、什麼叫「好」。
- **指定格式**：表格、清單、檔案、語氣。
- **明訂邊界**：例「只看我的 Email，不要搜我的簡訊」。
- **直接要求修正**：「太長」「再口語一點」。
- **不必等它回完**再問下一句：Muse 不是回合制，不必重複上下文（主對話與 side chat 之間也互通）。
- **要求出處**：可要求它給出答案來源。
- **要求註記來源**：用 Muse 寄出內容給他人時，可要求加上「由 AI 代理生成」的說明。

---

## 監督與安全（Meta 官方 5 條）

1. **控制它能碰什麼**：初期先低風險任務。
2. **定期監督行動**：確認符合你的意圖；可要求它給出答案來源。
3. **錯誤要即時修正**（含第三方服務／收件人）。
4. **定期檢視權限**：檢查各 Connector 與預設權限。
5. **遵守 Muse 條款**。

### 瀏覽器操作三控制

| 動作 | 效果 |
|---|---|
| `Open browser` | 開觀察視窗，看它正在做什麼 |
| `Take control of the browser` | 暫停，由你接手 |
| `Stop the task` | 終止任務 |

---

## Connectors 最佳實踐

- **只接任務需要的**；email 連上後是「搜尋」而非「下載整個收件匣」（除非你明確要求）。
- 每個 Connector 有**自己的條款與隱私政策**；斷開後，已用過的資訊**可能仍留在記憶／對話**。
- **自訂 Connector**：Muse 可自己寫（或接 **MCP server**），但 Meta **不審查**自訂 connector。
  - API key 要在 Muse 的**憑證提示**裡給，不要打在對話裡。
  - Muse 跑在 Meta 雲端的獨立 VM，只跑在你本機的服務它搆不到；要找有**公開網址**的伺服器。
- **Zapier**：一次安裝，可安全接入 10,000+ App，也能從對話直接建可重複的自動化。

### 連線方式（兩種）

1. **對話**：直接說「連接我的 Gmail」，Muse 帶你走登入。
2. **設定**：`Settings → Connectors` → Connect → Continue → 完成登入。

---

## 進階能力與記憶

### Skills（技能）

- **內建、自動選擇**，不需另外安裝。
- 例：「做一集一戰 podcast」→ 自動用音訊 + 網頁技能。
- 探索方式：`Ideas` 分頁、問「你能幫我做什麼？」、直接試。

### Goals（目標）

- 跨週的目標（例「11 月前推出電子報」）：Muse 拆解成計畫、背景執行、每週回報。
- 進度在 **Goals 分頁**追蹤，可在該處互動或回 Chat 討論。
- 這是「最放手」的用法——先熟悉它怎麼請求批准後再試。

### Memory

- 跨對話記住偏好；可改名、改語氣（禮貌／口語／簡短）。
- 要它「忘掉」不要的記憶。
- `Settings → Data controls`：可從其他 AI 匯入對話備份（.zip），或退出互動用於訓練。

### Artifacts

- 產生的 PDF、試算表、文件、圖、podcast 存到 **Library**，之後可「繼續改」。
- 支援檔案：PDF、DOCX、TXT、Markdown、XLSX、CSV、常見圖檔。

### Side chats（側邊對話）

- 分離不同主題，避免主對話混亂；可刪除；與主對話互通。

---

## 開發者專區：自訂 MCP connector

當服務不在 Meta 的 connector 清單上，Muse 可以自己接「遠端 MCP server」或一般 REST API 作為 **custom connector**。Muse App **沒有**「新增 MCP server」的表單，要靠對話讓 Muse 建橋接並存成 skill。

### 兩個前提限制

- **必須是公開 HTTPS URL**：Muse 從 Meta 雲端的獨立 VM 連出，`localhost`、VPN 後的伺服器都搆不到。
- **Meta 不審查自訂 connector**：只接你信任的服務；任何時候可在 `Settings → Connectors` 斷開。

### 接入流程（對話式）

1. **找技術入口點**：MCP server 是 URL、REST API 是 OpenAPI 文件或 docs 頁、CLI 是套件名。貼連結比讓 Muse 自己找更快。
2. **一則訊息講清**：服務名稱、入口點、你想要的能力，並叫它「建立整合、測試、存成 skill」。
3. **回答 transport 與 auth**：hosted MCP server 通常是「HTTP」+「none」或「bearer token」。
4. **憑證走憑證提示，不走對話**：Muse 需要 key 時會跳出安全輸入流程；這條金鑰由 VM 的 credential daemon 存，請求出網時由 **Sentinel** 換成代理 token，agent 本身只拿得到替身。把 key 直接貼進對話就繞過了這層保護，還會留在歷史裡。
5. **要求測試 + 儲存 skill**：先問一個免費動作（如查餘額、列帳號）驗證；確認存成 skill 後，開新對話再試一次。
6. **設批准政策**：`Settings → Permissions` 下可把 connector 限成 read-only、要求每步批准、或允許。搜尋型 server 沒什麼可寫，allow 合理；會送、發、花錢的，保持批准。

### 對話範本

```
Create a Custom Connector for a new remote MCP server, then connect to it:
Name: AnythingMCP
Transport: remote streamable HTTP
URL: https://cloud.anythingmcp.com/mcp
Auth: OAuth
```

### 金鑰安全（為何不能貼對話裡）

credential flow 進的金鑰由 agent runtime 外的 daemon 保存；Sentinel 在請求離開 VM 時用代理 token 換回真金鑰。agent 永遠只持有替身 token → 無法透過其他管道外洩。這層保護**只在你用安全提示輸入時成立**。

---

## 開發者專區：官方 Connector 平台規範

若要讓你的服務「正式上架」到 Muse（可被 agent 發現、出現在 `Settings > Connectors`），需送審平台 `platform.muse.ai`。自家測試用的 custom connector 不需要這套。

### 兩大核心要求（最常被退）

1. **完成整個任務**：Muse 必須能在核准的工具範圍內，把 connector 發起的任務做完。服務若有訂位、購買、排程，connector 就要涵蓋搜尋、庫存、價格條款、授權、結帳與確認；支援狀態查詢、變更、取消、退貨退款。把人丟回瀏覽器做完剩下的流程**不合格**。
2. **加值超越瀏覽器**：Muse 本身會逛網頁，connector 要在資訊、帳戶存取、可靠動作或省步驟上比瀏覽器更好。純讀取 connector 在「資訊即成果」時可過（如帳戶報告、即時庫存分析）；但「公開頁面包裝」或「一串連結清單」**不夠**。

### 工具分類

每個工具分三類，Muse 的許可不是「憑感覺」：

| 分類 | 定義 | 例子 |
|---|---|---|
| **Read** | 取資訊不改資料／狀態／權限 | 查庫存、查訂位 |
| **Write** | 建立／更改／刪除、動權限、代你行事 | 存最愛、建訂位 |
| **Sensitive write** | 不可逆或後果重大的動作 | 結帳付款、寄信 |

- **混合 read/write 算 write**；付款、寄送、分享、發布不能藏進「描述為 read」的工具裡。
- **Sensitive write 每次都問**，使用者**永遠不能**設成「Always allow」。
- OAuth 連接使用者帳戶時，**提供 read-only 選項**。

### 送審五要件

| 要件 | 內容 |
|---|---|
| Connector 概述 | 目標使用者、支援任務、如何超越瀏覽器、帳戶／方案／區域限制 |
| 企業驗證與條款 | 公司資訊、品牌素材、隱私與產品條款、支援/安全聯絡人、維護負責開發者 |
| 資料處理問卷 | 存取哪些資料與原因、如何保護、分享對象、保留與刪除 |
| 整合憑證 + 工具文件 | endpoint、OAuth/API key、scopes、輸入輸出、read/write 分類、sensitive 標記、權限、副作用、錯誤、限速 |
| **測試帳戶**（最重要） | 審查期全程可用、載入代表性資料、附登入說明 |

### 審查流程（三階段）

`風險評估 → 工具審查（逐工具）→ 端對端 QA（含人工審查）`，並驗證 sensitive write 每次都要求批准。只核准審過的工具，connector 過審不等於未審工具也過。

> 注意：Meta 目前**不核准會動錢的新工具**（例如轉帳）。

---

## 開發者專區：影片 API 與 Muse Code

> 這兩個是 Muse 生態系裡「可程式化」的另兩塊。官方 Model API **沒有**影片模型（截至 2026 年 11–12 月）；影片能力由 Muse 應用／第三方 API 提供。

### Muse Video —— Prompt 四面向

照順序寫，一個專案固定一套模板，一次只改一個面向來 debug：

1. **主體（subject）**：畫面有什麼、長什麼樣（物種、材質、服裝、年代、顏色）
2. **動作（action）**：有起點有終點的動詞；10 秒只描述**一個**動作
3. **鏡頭（camera）**：明確寫 `slow push in`／`static locked-off`／`lateral tracking`／`gentle orbit`，不寫就把最顯眼的屬性交給隨機
4. **聲音（sound）**：輸出一定帶音，直接描述（環境音、風聲、音樂、或 no music）

上限 **1–5000 字元**（圖生影片時 prompt 只寫動作與變化，不重述參考圖）。

### Muse Video —— 整合地雷

- **`aspect_ratio` 預設依路線不同**：text 預設 `16:9`；image 預設 `auto`（跟參考圖）。共用 validator 一律接受／拒絕 `auto` 會出錯，要分路線處理。
- **參考圖不是像素級第一幀**：只引導構圖／色調，UI 文案別承諾「你的圖片動起來」。
- **沒有時長／解析度／音訊參數**：固定 10 秒 720p 帶音，別傳 legacy 參數。
- **輪詢**：前 1 分鐘每 10 秒、之後每 15 秒；建議直接設 `callbackUrl`。
- **錯誤碼**：`412` 額度用完、`429` 24h 限速、`403` 內容拒絕、`409` 重複。
- **計費**：第三方按條計費（約 $0.0336/條），或走自家 Muse 訂閱額度。

### Muse Code —— 專案設定

- `muse init` 產生單一 `AGENTS.md`（不動 `settings.json`）
- 載入順序（每層目錄）：`AGENTS.md` → `CLAUDE.md` → `.agents/AGENTS.md` → `.claude/CLAUDE.md`，先找到的贏，向上一路到 `.git` 邊界
- 優先級：**專案規則 > 使用者規則；越深的檔案 > 越淺的**
- **保守預設**：不會自行 commit／amend／push，除非 session 裡明確要求；scrap 檔放 checkout 之外；任務結束 ≠ 叫它提交
- 長期記憶：`.agents/memory/MEMORY.md`（index）+ 每主題一個 Markdown（如 `deploy.md`）

### Muse Code —— MCP 設定（`~/.config/muse/settings.json`）

```json
{
  "schema_version": 1,
  "mcp_servers": {
    "taskwind": {
      "transport": "streamable_http",
      "url": "https://taskwind.ai/mcp"
    }
  }
}
```

- `muse mcp login taskwind` 用 OAuth 登入；`/mcp` 檢查連線
- 用 API key 時加 `"headers": { "Authorization": "Bearer ${TASKWIND_API_KEY}" }`

---

## 方案與額度

| 方案 | 價格 | 每週額度 |
|---|---|---|
| Free | $0 | 未公佈 |
| Power | $20/月 | 500M Muse tokens |
| Maximum | $100/月 | 3B Muse tokens |

- 額度（以 **Muse tokens** 計）週期性重置；用 `Activity log`／用量表注意消耗。
- 長文件摘要、網頁調研這類工作消耗較快；建議先用免費檔一週，觀察用在哪裡再決定是否升級。
- **重置 Muse** 會刪除所有對話、檔案、任務，**無法復原**。

---

## 快速檢核表

- [ ] 已進 `Settings → Permissions`，學習期設 **Always ask**
- [ ] 只連了第一個任務需要的那 **1** 個 App
- [ ] Connector 能用 **read-only** 就用 read-only
- [ ] 第一個任務具體、有明確**完成線**、不含寫入動作
- [ ] 每個批准先點 **See task details**，學習期用 **Allow once**
- [ ] 每次執行後看 **Activity log** 對照
- [ ] 定期檢視 Connectors 與權限
- [ ] 需要時要求**出處／AI 註記**

---

## 參考來源

- Meta Help Center — [How to get started with Muse](https://www.meta.com/help/artificial-intelligence/1331373868832401)
- Meta Help Center — [How Muse works with your guidance and approval](https://www.meta.com/help/artificial-intelligence/1385290430137537)
- Meta Help Center — [How Muse works with Connectors](https://www.meta.com/help/artificial-intelligence/1687253048996149)
- Meta Help Center — [How Muse works with skills](https://www.meta.com/help/artificial-intelligence/2797651547267109)
- Meta Help Center — [How your Muse agent browses the web](https://www.meta.com/help/artificial-intelligence/2124746764949121)
- Meta — [How We Designed Muse](https://muse.ai/blog/how-we-designed-muse)
- Meta — [How We Built Safety Into Muse](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
- DataCamp — [Meta Muse Tutorial: Set Up, Delegate, and Verify Tasks](https://www.datacamp.com/tutorial/meta-muse-tutorial)
- Zapier — [Meta Muse AI agent: What It Is and How to Use It](https://zapier.com/blog/muse-ai/)
- Meta — [Connector Guidelines](https://muse.ai/platform/docs)
- Alpic AI — [How to Submit an MCP Server to Meta Muse](https://alpic.ai/blog/how-to-submit-mcp-server-muse)
- AnythingMCP — [Meta Muse MCP: add custom connectors to Muse](https://anythingmcp.com/guides/clients/muse)
- Parallel — [Meta Muse Custom Integrations: Connect Any API or MCP](https://parallel.ai/articles/meta-muse-custom-integrations)
- Meta — [Muse Code: Configuration and context](http://dev.meta.ai/docs/muse-code/configuration)
