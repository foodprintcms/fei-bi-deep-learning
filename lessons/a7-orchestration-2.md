# 第 14 課 · Orchestration 模式（二）：Best of N、Council、Reviewer Team

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 45 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a7-orchestration-2.mp3（約 2:28）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a7-orchestration-2.html

## 學習目標

掌握其餘三個模式，識得按「有冇自動檢查」揀啱模式。

## 必學重點

- Best of N 嘅威力嚟自 evaluator，唔係次數：冇 deterministic 評分，行幾多次都 plateau。
- Council 要 blind judging：唔知邊個 model 出嘅，先唔俾品牌影響判斷。
- Reviewer team 要角度唔同：UX、simplicity、edge cases、security；一樣嘅 reviewer 開幾多個都冇用。
- 揀模式先問有冇自動檢查：有就 Best of N，冇就 council 或者 reviewer team。
- 模式係 building blocks 可以混搭：例如 council 出方案、reviewer team 查、verifier 收尾。

## 核心概念

### 模式 3：Best of N

同一個任務平行行 N 次，用 test suite 或 eval 揀贏家。關鍵前提：要有 deterministic 嘅自動評分。Codelab 做法係先起一個 100 分嘅物理 evaluator，先至俾五個 subagents 競爭起塔，最高分 merge 入 main。冇自動檢查嗰陣，靠 majority vote 或 scoring model 揀，大約 100 次嘗試就 plateau——即係 Best of N 嘅威力嚟自 evaluator，唔係嚟自次數。

### 模式 4：Council of models

冇明確 test 嗰陣（架構、視覺設計），叫幾個唔同 model 各自獨立俾方案，再俾 judges 喺唔知 model 名嘅情況下投票，最後合併最強想法。Blind judging 係重點：唔知邊個 model 出嘅，先唔會俾品牌影響判斷。呢個同 pstack 嘅 /arena、/interrogate 同源。

### 模式 5：Team of reviewers

幾個 read-only reviewers 平行，各有一個專門角度（UX、code simplicity、edge cases、security）。Codelab 引述經典研究：分工搵唔同類錯誤嘅團隊，比用同一張 checklist 嘅團隊搵多約 35% 錯誤；LLM judges 亦有類似結果。重點：角度要唔同，唔係開幾個一樣嘅 reviewer。

### 點揀模式

Codelab 嘅 flowchart 精神：有自動檢查 → Best of N；冇自動檢查但要創意／判斷 → Council；要搵錯 → Reviewer team；任務分得開 → 分 lane；重要改動 → builder/verifier 分家。模式係 building blocks，可以混搭，唔係教條。

## 點解重要

三個模式合埋俾你一個完整嘅「點用多個 agent」工具箱。揀錯模式（例如冇 evaluator 就 Best of N）係最常見嘅浪費。

## 應用喺你嘅 workflow

你嘅場景：起 space 嘅設計方向可以用 council（幾個方案盲揀）；資料提取質素可以用 reviewer team（一個查出處、一個查數字、一個查有冇估嘢）；邊啲任務你有 deterministic check（例如 publish 後 URL 開唔開到）就可以 Best of N 或者自動驗證。

## 常見伏位

### 冇 evaluator 就 Best of N

揀唔到贏家，行 N 次只係浪費。先起評分準則，先至平行嘗試。

### Council 知道邊個 model 出邊個方案

品牌偏差會污染判斷。Blind judging 係 council 嘅核心，唔係裝飾。

### Reviewer 角度重疊

四個 reviewer 用同一張 checklist，搵到嘅錯同一個差唔多。角度要真唔同。

## 決策規則

- 當有自動檢查或者可以寫評分準則 → 用 Best of N，先定 evaluator 先平行試。
- 當冇自動檢查，要創意或者判斷（設計、架構） → 用 council，獨立方案加 blind judging，再合併。
- 當要搵錯同風險 → 用 reviewer team，四個唔同角度平行查。

## 實作例子

### 例子：資料提取質素 reviewer team

提取完一份資料，四個角度查：出處 reviewer 查每項有冇來源連結；數字 reviewer 查價錢日期對唔對得上原文；估嘢 reviewer 查有冇將未提及嘅嘢寫成事實；格式 reviewer 查欄位齊唔齊。角度分明，先至搵到唔同類嘅錯，唔係四個人做同一樣嘢。

## 動手練習

1. 為你一個任務設計 evaluator：寫低評分準則（好似 codelab 嘅 100 分制咁拆項），唔使真起 code，紙上設計都得。
2. 做一次迷你 council：同一個問題俾兩個唔同 agent／model 獨立答，你喺唔知邊個打邊個嘅情況下（叫人遮住或者自己隔一陣先睇）揀邊個好啲，記錄感受。
3. 設計你嘅 reviewer team：四個角度各係咩、每個角度嘅檢查清單頭三項，寫入筆記。

### 挑戰練習

為你一個任務寫 evaluator 評分表（拆項加分數，總分一百），再用佢評兩個現有方案。評完之後諗：邊項準則最難定，點解？寫入筆記。

## 自測（參考答案）

**問：Best of N 冇 evaluator 嗰陣點解唔 work？**

答：冇 deterministic 評分，揀贏家靠投票或 scoring model，好快 plateau；威力嚟自自動檢查，唔係嘗試次數。

**問：Council 同 reviewer team 嘅分別係咩？**

答：Council 係幾個 model 各自出方案再盲選合併（生成階段）；reviewer team 係幾個專門角度平行搵錯（檢查階段）。

**問：Council 同 Best of N 最根本嘅分別係咩？**

答：Best of N 靠 deterministic evaluator 揀贏家，適合有自動檢查嘅任務；council 靠 blind judging 合併想法，適合冇自動檢查、要創意判斷嘅任務。

## 自查清單

- [ ] 我知 Best of N 先要有 evaluator。
- [ ] Council 我會用 blind judging。
- [ ] Reviewer team 角度要真唔同。
- [ ] 揀模式先問有冇自動檢查。

## 語音講稿（全文）

歡迎收聽第十四課，orchestration 模式第二部分，Best of N、Council 同 Reviewer Team。模式三，Best of N，同一任務平行行好多次，用 test 或者 eval 揀贏家。關鍵前提係，要有 deterministic 嘅自動評分。冇自動檢查嗰陣，靠投票揀，好快就會到樽頸。即係話，Best of N 嘅威力嚟自 evaluator，唔係嚟自次數。模式四，Council of models。冇明確 test 嗰陣，例如架構同視覺設計，就叫幾個唔同 model 各自獨立俾方案，再俾 judges 喺唔知 model 名嘅情況下投票，最後合併最強嘅想法。Blind judging 好重要，唔知邊個出嘅，先唔會俾品牌影響判斷。模式五，Team of reviewers。幾個 read-only reviewers 平行做嘢，各有一個專門角度，例如 UX、code simplicity、edge cases 同 security。重點係角度要唔同，唔係開幾個一模一樣嘅 reviewer。點揀模式呢？有自動檢查，就用 Best of N；要創意同判斷，就用 Council；要搵錯，就用 Reviewer Team。應用方面，起 space 嘅設計方向可以用 council 盲揀，資料提取質素就可以用 reviewer team，一個查出處、一個查數字、一個查有冇估嘢，咁就最穩陣喇。深入補充，冇 evaluator 就唔好 Best of N，揀唔到贏家，行幾多次都係浪費，先起評分準則，先至平行嘗試。Council 嘅核心係 blind judging，知道邊個 model 出邊個方案，品牌偏差就會污染判斷。Reviewer team 角度要真唔同，四個 reviewer 用同一張 checklist，搵到嘅錯同一個差唔多。揀模式先問一條問題，有冇自動檢查，有就 Best of N，冇就要創意就 council，要搵錯就 reviewer team。舉資料提取為例，一個查出處，一個查數字，一個查有冇估嘢，一個查格式齊唔齊，角度分明，先搵到唔同類嘅錯。模式可以混搭，唔係教條嚟㗎。

## 教材來源

- [Google Codelab：5 Agent Orchestration Patterns in Antigravity](https://codelabs.developers.google.com/agent-orchestration-patterns-antigravity)
