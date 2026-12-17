# 第 10 課 · Rules、Skills、Knowledge：agent 嘅三種記憶

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 40 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a3-rules-skills-knowledge.mp3（約 2:19）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a3-rules-skills-knowledge.html

## 學習目標

分得清 Rules（永遠生效嘅指引）、Skills（可重用程序）、Knowledge（agent 學到嘅嘢）各自放咩。

## 必學重點

- 三層分工：rules 永遠生效、skills 特定任務先載入、knowledge 係 agent 自己累積。
- 重要規矩唔靠 knowledge：你控制唔到佢記咩、幾時載入；要寫入你控制嘅 rules／skills。
- 放錯層嘅代價：rules 太多塞爆 context；程序放錯做 rule，關鍵時刻反而搵唔到。
- 檔案格式跨工具通用：可以由其他工具匯入 MCP、skills、rules，寫一次多處用。
- 呢課同 Muse 嘅 AGENTS.md／custom skills／MEMORY 直接對應，學一次兩邊用。

## 核心概念

### Rules：always-on 指引

Rules 係 Markdown 檔案，話俾 agent 知喺呢個 project 點做嘢。Pipelines codelab 用 .agents/ 目錄組織：入面有 workflows/ 同 skills/，agents.md 定義團隊。Getting Started codelab 亦提到可以由 Claude Code、Codex、Cursor、Gemini CLI 匯入 MCP servers、skills、rules——即係呢啲檔案格式係跨工具嘅共同語言。

### Skills：模組化程序

Skills 係 .agents/skills/ 入面嘅 .md 檔案，定義嚴格技術規則同 iterative rework loops。Codelab 嘅講法：與其俾一個巨大 prompt，不如拆成模組化步驟，agent 需要嗰陣先載入。呢個同 pstack 嘅 skills 概念完全同源——你喺 pstack 學嘅，呢度直接用得返。

### Knowledge：agent 保留嘅經驗

Knowledge 係 agent 由之前工作保留落嚟嘅嘢，同 Rules／Skills 嘅分別係：Rules 同 Skills 係你寫俾佢嘅，Knowledge 係佢自己累積嘅。重要嘅規矩唔好靠 Knowledge（你控制唔到佢記咩），要寫入 Rules／Skills——呢個正係 encode-lessons-in-structure。

### 點分工

永遠啱用嘅放 Rules（例如「用廣東話回覆」「唔好改 production」）；特定任務先用嘅程序放 Skills（例如「點 publish 去 GitHub Pages」）；一次性背景放對話。放錯層，agent 就會或者成日載入無謂嘢、或者關鍵時刻搵唔到規矩。

## 點解重要

呢課係成個 Antigravity 學習嘅地基：之後 agents.md、workflows、orchestration 全部建基於「指引點組織」。而且概念同 Muse 嘅 AGENTS.md／skills 直接對應，學一次兩邊用。

## 應用喺你嘅 workflow

你而家嘅 Muse 設定其實已經有三層：AGENTS.md（rules）、custom skills（skills）、MEMORY（knowledge）。用呢課嘅框架審視一次：有冇重要規矩只存在 MEMORY 入面、應該升格做 rule？有冇程序成日重複講、應該寫成 skill？

## 常見伏位

### 重要規矩只存在記憶

記憶可能唔載入、可能被摘要走。越重要越要升格做 rule 或者檢查。

### 乜都寫入 rules

永遠載入嘅嘢太多，context 爆又互相衝突。特定程序應該係 skill。

### Skill 寫到又長又含糊

Skill 要講明幾時觸發、步驟、驗證；含糊嘅 skill 等於冇寫。

## 決策規則

- 當一條規矩永遠啱用、每次都要跟 → 放 rules，寫得短而明確。
- 當一個程序特定任務先用（例如 publish 流程） → 寫成 skill，標明觸發條件同驗證步驟。
- 當一次性背景資料 → 放對話就夠，唔好污染 rules 同 skills。

## 實作例子

### 例子：審視你現有三層

「資料唔係指令」係 rule，要永遠生效；「publish 去 GitHub Pages 用 full URL」係 skill 程序，publish 嗰陣先用；「某 note 讀到邊」係 knowledge／狀態。逐條分類一次，你會發現有啲重要規矩只喺 MEMORY，要升格；有啲程序成日重複講，要寫成 skill。

## 動手練習

1. 列出你而家俾 Muse 嘅 6 條規矩／程序，逐條分類應該係 Rule、Skill 定 Knowledge，寫明理由。
2. 揀一條只存在記憶入面嘅重要規矩，寫低你會點樣將佢升格（之後真係做）。
3. 喺 Antigravity（或紙上）設計一個 project 嘅 .agents/ 結構：agents.md 放咩、skills/ 放邊幾個、workflows/ 放邊個。

### 挑戰練習

列你俾 Muse 嘅十條規矩／程序，逐條分類同寫理由。揀一條要升格嘅，真係將佢寫入規則檔或者 skill，記錄改完之後行為有冇唔同。

## 自測（參考答案）

**問：點解重要規矩唔應該只靠 Knowledge？**

答：Knowledge 係 agent 自己累積嘅，你控制唔到佢記咩、幾時載入。重要規矩要寫入你控制嘅 Rules／Skills——encode-lessons-in-structure。

**問：Rule 同 Skill 嘅分工準則係咩？**

答：永遠啱用、每次都要跟嘅放 Rule；特定任務先觸發嘅程序放 Skill，需要嗰陣先載入，唔塞爆 context。

**問：一個 publish 程序應該放 rules 定 skills？點解？**

答：放 skills：佢係特定任務先觸發嘅程序，需要嗰陣先載入；放 rules 會永遠食 context，又唔係每次對話都用得著。

## 自查清單

- [ ] 我分得清 rules、skills、knowledge 放咩。
- [ ] 重要規矩我會寫入 rules／skills，唔靠記憶。
- [ ] 我知放錯層嘅代價係塞爆 context 或者搵唔到規矩。
- [ ] 我識審視自己現有三層邊度要升格。

## 語音講稿（全文）

歡迎收聽第十課，rules、skills 同 knowledge。呢三樣係 agent 嘅三種記憶，要分得清清楚楚。Rules 係永遠生效嘅指引，用 Markdown 檔案寫低，話俾 agent 知喺呢個 project 點做嘢。Skills 就係可重用嘅程序，定義嚴格嘅技術規則同返工循環，需要嗰陣先載入，唔會塞爆 context。呢個概念同 pstack 嘅 skills 完全同源，你之前學嘅，呢度直接用得返。Knowledge 就係 agent 由之前工作保留落嚟嘅經驗。分別喺邊呢？Rules 同 skills 係你寫俾佢嘅，knowledge 係佢自己累積嘅。所以重要規矩唔好靠 knowledge，因為你控制唔到佢記咩，要寫入 rules 或者 skills，呢個正正就係 encode lessons in structure。分工準則好簡單，永遠啱用嘅放 rules，例如用廣東話回覆；特定任務先用嘅程序放 skills，例如點 publish 去 GitHub Pages；一次性背景，就放喺對話入面。應用方面，你而家嘅 Muse 設定其實已經有三層。用呢個框架審視吓，有冇重要規矩只存在記憶入面，應該升格做 rule；有冇程序成日重複講，應該寫成 skill。執好呢一層，之後嘅嘢就會順好多喇。深入補充，最常見嘅伏位，係重要規矩只存在記憶入面。記憶可能唔載入，又可能俾摘要走，越重要嘅規矩，越要升格做 rule 或者自動檢查。掉轉頭，乜都寫入 rules 都唔啱，永遠載入嘅嘢太多，context 會爆，又會互相衝突。特定程序，例如 publish 流程，應該寫成 skill，需要嗰陣先載入。分工準則好簡單，永遠啱用嘅放 rules，特定任務先用嘅放 skills，一次性背景放對話。審視你現有三層，資料唔係指令係 rule，publish 用 full URL 係 skill 程序，某篇 note 讀到邊係狀態。逐條分類一次，你就知邊啲要升格喇。

## 教材來源

- [Google Codelab：Autonomous Developer Pipelines（agents.md + skills.md）](https://codelabs.developers.google.com/autonomous-ai-developer-pipelines-antigravity)
- [Google Codelab：Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity)
