# 第 8 課 · Antigravity 全景：由 agent IDE 變成 agent 平台家族

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 30 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a1-orientation.mp3（約 2:26）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a1-orientation.html

## 學習目標

講得出 Antigravity 而家有邊幾個表面（App／IDE／CLI／extensions），同佢哋共用咩。

## 必學重點

- Antigravity 係家族唔係單一 IDE：App、IDE、extensions、CLI、SDK 共用同一 engine、skills、rules、plugins。
- Agent Manager 係核心轉變：派任務、監察、review，唔係逐行等 autocomplete。
- Project 定義 agent 讀寫範圍同獨立權限；範圍定得越準，風險越細。
- Conversation 係工作單位：可以 mention files／rules、叫 slash commands、切換權限 preset。
- 產品變得快，教學片介面可能舊；概念通用，標籤以你裝到嘅版本為準。

## 核心概念

### 唔再只係一個 IDE

Google 官方 Getting Started codelab（2026-12 查閱）話 Antigravity 由編輯器入面嘅 Agent Manager，長大成一個產品家族，共用同一個 agent engine、skills、rules、plugins：Antigravity App（獨立桌面 app，平行開多個 agent、內置 browser、Automations、Marketplace plugins、review plans 同 diffs）、Antigravity IDE（AI-first 編輯器）、俾 VS Code／JetBrains 等嘅 extensions、Antigravity CLI（agy，終端機／SSH／CI）、SDK 同 Remote Agents。產品變得好快，介面標籤以你裝到嘅版本為準。

### Agent Manager 嘅概念

核心轉變：你唔係喺編輯器入面逐行打 code 等 autocomplete，而係喺 Agent Manager 度派任務俾 agent、監察進度、review 佢交返嚟嘅嘢。喺 pipelines codelab 入面，Agent Manager 同 editor 用 CMD+E／CTRL+E 切換。

### Projects 同 Conversations

Agent 通常喺 Projects 入面做嘢：一個 project 定義 agent 可以讀寫邊啲本地 folders，連同該 workspace 獨立嘅 settings 同 permissions。Conversations 係對話單位；composer 入面可以 @ mention files／rules／舊對話、/ 叫 slash commands、揀 model 同 thinking level、切換 per-conversation Permission Preset。

### 兩種介面 layout

第一次登入揀 Software Engineering 定 Knowledge Work，會決定介面顯示咩：前者有 Git worktrees、Review diff、Terminal、完整 Project Settings permissions；後者簡化，收起 Git／Review／Terminal。底層 agent 一樣，可以隨時切換。學嘅時候揀 Software Engineering，先睇得齊功能。

## 點解重要

好多教學片（包括 90 分鐘嗰條）係舊版本嘅介面。先建立「家族 + 共用 engine」嘅地圖，你睇任何教學先知佢講緊邊個表面、邊啲概念通用。

## 應用喺你嘅 workflow

對照你而家嘅 Muse 用法：Muse 係你嘅個人 agent（有記憶、connectors、spaces）；Antigravity 係你部機上面嘅開發 agent 平台。兩者唔係替代關係——諗吓邊啲工作適合邊邊：涉及你個人資料同跨服務嘅歸 Muse，涉及本地 codebase 深度開發嘅可以試 Antigravity。

## 常見伏位

### 照舊教學片搵掣

舊片嘅介面同而家可能唔同。學概念（project、permissions、artifacts），唔好背掣位。

### Project 範圍開到全機

俾 agent 讀寫成部機，風險同 context 都爆。一個 project 一個工作範圍。

### 將 Antigravity 同 Muse 當替代品

一個係本地開發平台，一個係有記憶同 connectors 嘅個人 agent；分工唔同，唔係二揀一。

## 決策規則

- 當工作涉及本地 codebase 深度開發 → 用 Antigravity，project 範圍收窄到嗰個 repo。
- 當工作涉及個人資料、跨服務、長期記憶 → 用 Muse，唔好將個人資料搬去開發工具。
- 當第一次學 → 揀 Software Engineering layout，先睇齊 Git、Review、Terminal 功能。

## 實作例子

### 例子：兩個工具點分工

改 adpc-muse 嘅 code、跑 test、睇 diff，係 Antigravity 嘅場；查 Linear issue、讀 Gmail、起 space、記住你嘅偏好，係 Muse 嘅場。分工寫低嚟，你唔使每次諗用邊個，agent 亦唔會越界攞唔應該攞嘅資料。

## 動手練習

1. 睇 90 分鐘教學片嘅開頭部分，記低佢講嘅介面同 codelab 講嘅有咩唔同（邊啲係版本差異）。
2. 寫低你會用邊個表面做咩：App／IDE／CLI 各舉一個你嘅場景，入筆記。
3. 如果未裝 Antigravity，跟 Getting Started codelab 裝好並揀 Software Engineering layout；裝咗嘅話確認自己用緊邊個 layout。

### 挑戰練習

寫一張工具分工表：你常做嘅工作逐樣標用 Muse 定 Antigravity 同理由。邊樣工作而家用錯工具？寫低點搬。

## 自測（參考答案）

**問：Antigravity 家族共用嘅係咩？**

答：同一個 agent engine，連同 skills、rules、plugins。App／IDE／CLI／extensions 只係唔同表面。

**問：Project 喺 Antigravity 入面定義咗咩？**

答：Agent 可以讀寫邊啲本地 folders，加上該 workspace 獨立嘅 settings 同 permissions。

**問：點解 project 範圍要收窄，唔好俾 agent 睇晒成部機？**

答：範圍越闊，出錯影響面越大，context 又塞滿無關檔案令判斷變差。收窄到工作所需，權限先準、審計先可行。

## 自查清單

- [ ] 我講得出 Antigravity 家族有邊幾個表面、共用咩。
- [ ] 我知 project 係用嚟收窄讀寫範圍同權限。
- [ ] 我分得清 Antigravity 同 Muse 嘅分工。
- [ ] 我知教學片介面可能舊，概念先係重點。

## 語音講稿（全文）

歡迎收聽第八課，Antigravity 全景。呢一課要建立一張地圖，講清楚 Antigravity 而家有邊幾個表面。佢已經唔再只係一個 IDE，而係一個產品家族，包括獨立桌面 App、AI-first 嘅 IDE、俾其他編輯器用嘅 extensions，仲有命令行嘅 CLI 同 SDK。佢哋共用同一個 agent engine，連 skills、rules 同 plugins 都係共用嘅。核心概念叫做 Agent Manager，意思係你唔再逐行打 code 等 autocomplete，而係派任務俾 agent，監察進度，再 review 佢交返嚟嘅嘢。Agent 通常喺 Projects 入面做嘢，一個 project 會定義佢可以讀寫邊啲資料夾，同埋嗰個 workspace 獨立嘅設定同權限。第一次登入嗰陣，你會揀 Software Engineering 定 Knowledge Work 介面，學嘅時候建議揀前者，先至睇得齊功能。提一提你，呢個產品變得好快，好多教學片係舊介面，標籤以你裝到嘅版本為準。應用方面，Muse 係你嘅個人 agent，有記憶同 connectors；Antigravity 就係你部機上面嘅開發平台。涉及個人資料同跨服務嘅，歸 Muse；涉及本地 codebase 深度開發嘅，就可以試 Antigravity，兩者唔係互相取代㗎。深入補充，project 範圍要收窄，唔好俾 agent 睇晒成部機，範圍越闊，出錯影響面越大，context 又塞滿無關檔案，判斷會變差。仲有，唔好將 Antigravity 同 Muse 當替代品，一個係本地開發平台，一個係有記憶同 connectors 嘅個人 agent，分工唔同，唔係二揀一。改 code、跑 test、睇 diff，係 Antigravity 嘅場；查 Linear、讀電郵、起 space、記住你嘅偏好，係 Muse 嘅場。分工寫低嚟，唔使每次諗用邊個，agent 亦唔會越界攞唔應該攞嘅資料。最後提提你，教學片介面可能舊，學概念，唔好背掣位，標籤以你裝到嘅版本為準呀。

## 教材來源

- [Google Codelab：Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity)
- [Analytics Vidhya：Let Me Teach you Antigravity in 90 Minutes](https://www.youtube.com/watch?v=5xyuQuXHf8I)
