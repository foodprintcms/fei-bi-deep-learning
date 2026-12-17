# 第 12 課 · Workflows 同 MCP：將團隊串成 pipeline，接通外部工具

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 40 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a5-workflows-mcp.mp3（約 2:24）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a5-workflows-mcp.html

## 學習目標

理解 workflows（自訂 slash command 串連角色）同 MCP（接外部工具／資料）各自解決咩。

## 必學重點

- Workflow 係預先設計嘅生產線：一個 slash command 串連角色同交接，唔使逐個落指令。
- Pipeline 要有 rework loop：QA 發現問題退返 builder，改完再驗，唔係直線行到尾。
- 改文件即係俾指示：agent 會解讀生成檔案入面嘅 comments 同 edits，唔使返對話講。
- MCP 接通外部工具，同時擴大影響面；接邊個、俾咩權限，係你嘅決定。
- Markdown orchestration 睇得明改得郁，但複雜邏輯表達唔到；識分邊啲流程適合邊種。

## 核心概念

### Workflows：自訂 slash command

Workflows 放喺 .agents/workflows/，定義自訂 slash command，將團隊成員串成 autonomous pipeline。Codelab 嘅例子係 /startcycle：一個指令啟動成個 multi-agent pipeline，需求由技術規格行到部署。概念：你唔再逐個角色落指令，而係設計一條生產線，之後一鍵啟動。

### Skills.md 入面嘅 rework loops

Pipeline 唔係直線：skills 定義咗 iterative rework loops——QA 發現問題，退返俾 Engineer 改，再驗。仲有一個細節：agent 會停低嚟解讀你喺生成嘅 Markdown 檔案入面嘅 comments 同 edits——即係你改文件就係俾指示，唔使返對話講。

### MCP：接通外部世界

MCP servers 俾 agent 用外部工具同資料。Getting Started codelab 用 zero-setup 嘅 Google Developer Knowledge server 做練習，Marketplace 亦有 plugins 可以裝。原則同 permissions 一樣：接邊個 MCP、俾咩權限，係你嘅決定；接得越多，邊界管理越重要。

### Zero-code orchestration 嘅取態

Codelab 強調唔使寫 Python orchestration scripts，用 Markdown 檔案（agents.md + skills + workflows）就砌到 pipeline。好處係你睇得明、改得郁；代價係複雜邏輯表達唔到。識得邊啲流程適合 Markdown、邊啲要真 code，係判斷力。

## 點解重要

Workflows + MCP 係由「用 agent」去到「設計 agent 系統」嘅一步。你嘅 Linear watcher、publish 流程其實都係 pipeline，呢課俾你語言去描述同改進佢哋。

## 應用喺你嘅 workflow

你嘅飛比 Notes publish 流程（讀連結→寫文章→推 GitHub Pages→實測→更新面板）就係一條 pipeline。諗吓邊啲步驟可以變成 workflow 一鍵啟動、邊啲步驟必須留人手批准（推 GitHub 嗰步）。MCP 方面，你用緊嘅 connectors 本質上就係同一概念。

## 常見伏位

### Pipeline 冇批准點

一鍵行到尾包括 publish 同刪嘢，出事冇得截。不可逆步驟要留人手批准。

### MCP 接晒所有工具

接得越多，權限面越大。只接任務需要嘅，權限收最窄。

### 流程寫死冇 rework

冇退回路徑嘅 pipeline，第一次出錯就成條卡住或者帶錯行到尾。

## 決策規則

- 當一個流程重複做第三次 → 寫成 workflow，標明批准點同 rework 路徑。
- 當步驟係不可逆或者公開 → 留人手批准，唔好一鍵自動行晒。
- 當要接新 MCP 工具 → 先諗權限同影響面，只俾最少所需，唔好預設全開。

## 實作例子

### 例子：飛比 Notes publish pipeline

讀連結、寫文章、砌網站檔案、推 GitHub Pages、實測 URL、更新面板——呢條 pipeline 入面，砌檔案同實測可以自動，推 GitHub 要你批准，實測唔過要退返砌檔案嗰步。畫出呢張圖，你就知邊度可以一鍵、邊度必須留人。

## 動手練習

1. 畫出你一條真實 pipeline（例如 Notes publish）嘅步驟圖：每步邊個角色做、產出咩、邊度要人批准、邊度可以 rework 退回。
2. 設計一個你想要嘅 slash command（名 + 串連邊啲步驟），寫入筆記。
3. 列出你而家俾 agent 接通嘅外部工具，逐個諗：權限係咪俾多咗？邊個應該收緊？

### 挑戰練習

畫你一條真實 pipeline 嘅步驟圖：每步角色、產出、批准點、rework 路徑。揀一步而家係人手但可以自動嘅，寫低自動化條件同驗證方法。

## 自測（參考答案）

**問：Workflow 同逐個角色落指令有咩分別？**

答：Workflow 係預先設計好嘅生產線：一個 slash command 串連所有角色同交接；逐個落指令係即場指揮，靠你記住流程。

**問：點解接 MCP 之前要諗 permissions？**

答：MCP 俾 agent 外部工具同資料嘅存取權；接得越多、權限越大，出錯／被濫用嘅影響面越大，邊界要事先定。

**問：點解 pipeline 入面 publish 步驟要留人手批准，唔一鍵行晒？**

答：Publish 係公開同近乎不可逆，出錯影響面大；批准點係最後防線，俾人喺不可逆之前檢查證據。自動化應該停喺批准點之前。

## 自查清單

- [ ] 我識設計 workflow 連批准點同 rework loop。
- [ ] 我知 MCP 接通同時擴大影響面，要收權限。
- [ ] 不可逆步驟我會留人手批准。
- [ ] 重複第三次嘅流程我會寫成 workflow。

## 語音講稿（全文）

歡迎收聽第十二課，workflows 同 MCP。呢一課係由用 agent，行去設計 agent 系統嘅一步。Workflows 放喺 .agents/workflows 入面，定義自訂 slash command，將團隊成員串成一條 autonomous pipeline。一個指令，就可以啟動成個流程，需求由技術規格，一路行到部署。你唔再逐個角色落指令，而係設計一條生產線，之後一鍵啟動。Pipeline 唔係直線㗎，skills 入面定義咗返工循環，QA 發現問題，就退返俾 Engineer 改，改完再驗。仲有一個好實用嘅細節，你喺生成嘅 Markdown 檔案入面寫 comments 同 edits，agent 會停低嚟解讀，即係你改文件就係俾指示，唔使返對話慢慢講。MCP 就係接通外部世界嘅方法，俾 agent 用外部工具同資料。原則同 permissions 一樣，接邊個、俾咩權限，係你嘅決定，接得越多，邊界管理就越重要。應用方面，你嘅飛比 Notes publish 流程，其實就係一條 pipeline。諗吓邊啲步驟可以一鍵啟動，邊啲必須留人手批准，例如推 GitHub 嗰一步。分得清楚，自動化先至安全又好用㗎。深入補充，pipeline 唔可以冇批准點，一鍵行到尾包括 publish 同刪嘢，出事冇得截。不可逆同公開嘅步驟，要留人手批准，自動化停喺批准點之前。MCP 都一樣，接得越多，權限面越大，只接任務需要嘅，權限收最窄。流程仲要有 rework loop，QA 發現問題退返 builder，改完再驗，冇退回路徑，第一次出錯就成條卡住。舉你嘅飛比 Notes publish 為例，砌檔案同實測可以自動，推 GitHub 要你批准，實測唔過就退返砌檔案嗰步。畫出呢張圖，你就知邊度可以一鍵，邊度必須留人。一個流程重複做第三次，就值得寫成 workflow 喇。

## 教材來源

- [Google Codelab：Autonomous Developer Pipelines（agents.md + skills.md）](https://codelabs.developers.google.com/autonomous-ai-developer-pipelines-antigravity)
- [Google Codelab：Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity)
