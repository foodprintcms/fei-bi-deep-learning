# 第 13 課 · Orchestration 模式（一）：Builder／Verifier 分家 + 分 Lane 並行

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 45 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a6-orchestration-1.mp3（約 2:24）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a6-orchestration-1.html

## 學習目標

掌握頭兩個研究支持嘅模式，識得幾時用、幾時唔用。

## 必學重點

- Builder／verifier 分家嘅根源係自評偏差：model 評自己產出會俾高分、唔識修正自己推理。
- Verifier 要 fresh thread 加只讀：冇包袱先獨立，只讀先唔掩蓋問題。
- 分 lane 前提係分得乾淨：唔同檔案、唔同 owner；改同一批檔案就唔好並行。
- Worktree 隔離係分 lane 嘅實作：各自 branch，最後 merge 加驗證 build。
- 研究方向一致：分得開並行先有著數，分唔開一個 thread 做晒更好；數字係 codelab 引述，唔係獨立核實。

## 核心概念

### 模式 1：Builder 同 Verifier 分家

一個 agent 起嘢，另一個全新 thread 嘅 agent 檢查。Codelab 引研究話 model 評自己嘅工作有偏差：唔識修正自己嘅推理、傾向俾自己產出高分。做法：builder 做完，開一個 fresh read-only verifier subagent，對照你原本嘅要求查 code、報告 bugs 同缺失行為；再用 /browser 真係玩一次個 app 驗證。重要改動先值得咁做；細改動或者有 test 俾 feedback 嗰陣，self-review 可以接受。

### 模式 2：分 Lane 並行

任務分得乾淨嗰陣，每部分俾一個 owner（frontend／backend／docs），平行做但唔好改同一啲檔案。Codelab 做法：三個 subagents 各自喺自己嘅 Git worktree 同 branch，起 separate module files，最後 main agent merge 返入 main、接駁 modules、驗證 build、刪 worktrees。

### 研究數字點睇

Codelab 引述：2026 年一個 652 個 coding tasks 嘅研究入面，兩個 agent 改 overlapping code 成功率比一個 agent 做晒低約三成；Google 同 MIT 研究入面，agent teams 喺可獨立拆分嘅 finance benchmark 高達 +80.8%，但喺每步依賴上一步嘅 planning benchmark 低 39%–70%。呢啲係 codelab 引述嘅研究結果，唔係我哋獨立核實；重點係方向：分得開先並行，分唔開就一個 thread 做晒。

### 同 pstack 嘅呼應

Fearless parallelism 嘅前提正正係呢度：lane 分得乾淨 + 有 verifier，平行先唔會變成混亂。pstack 講原則，Antigravity codelab 俾具體操作（worktrees、read-only verifier、/browser 驗證）。

## 點解重要

呢兩個模式係你即刻用得著嘅：你成日叫 Muse 起嘢又叫佢自己檢查——分家之後質素會明顯唔同。

## 應用喺你嘅 workflow

下次起 space 或者改重要嘢：叫 builder 做完之後，開一個全新對話／agent 做 read-only verifier，俾佢原始要求，叫佢逐項對照報告。分 lane 方面：你嘅 travel-go-where PR 流程、唔同 space 嘅建造，其實已經係 lane；要留意嘅係唔好兩個 agent 同時改同一批檔案。

## 常見伏位

### 同一個對話叫佢檢查自己

嗰個唔係 verifier，係自評。要開 fresh thread，俾原始要求，唔俾佢睇 builder 嘅辯護。

### 細 bug fix 都分 lane

並行有協調成本，細任務分 lane 慢過一個人做晒。重要同分得開先並行。

### Merge 完唔驗證 build

分 lane 最後一步係 merge 加驗證；跳過驗證，衝突同接駁錯誤會留到最後先爆。

## 決策規則

- 當重要改動完成 → 開 fresh 只讀 verifier，對照原始要求逐項查，先至收貨。
- 當任務分得開唔同檔案／模組 → 分 lane 並行，各自 worktree，最後 merge 加驗證。
- 當任務每步依賴上一步 → 一個 thread 做晒，唔好硬並行。

## 實作例子

### 例子：起 space 之後嘅 verifier 實驗

Builder 交貨之後，開新對話，只俾原始需求同 space 位置，叫佢只讀檢查：需求逐項做到未、邊度同需求唔符、邊度有明顯 bug。唔好俾佢睇 builder 嘅報告。你會發現佢搵到嘅問題，同 builder 自述嘅完成情況有幾唔同——嗰個差距就係自評偏差嘅實證。

## 動手練習

1. 做一次 builder/verifier 分家實驗：揀一件最近 Muse 交付嘅嘢，開新對話俾原始要求叫佢只讀檢查，記錄佢搵到咩 builder 冇講嘅問題。
2. 跟 codelab 嘅 prompt 格式，寫一條你自己任務嘅 verifier prompt（read-only、對照要求、報告 bugs）。
3. 諗一個你嘅任務點分 lane：邊啲檔案邊個 owner、邊度會撞、點 merge，寫入筆記。

### 挑戰練習

做一次完整分家實驗：揀一件最近交付，寫 verifier prompt（只讀、對照要求、報告問題），真係行一次，記錄搵到幾多 builder 冇講嘅問題，入筆記。

## 自測（參考答案）

**問：點解 verifier 要用 fresh thread 而唔係同一個對話？**

答：同一個 thread 嘅 model 會被自己之前嘅產出影響，有偏差；fresh thread 冇包袱，先至真係獨立檢查。Read-only 亦防止佢順手改嘢掩蓋問題。

**問：咩任務唔適合分 lane 並行？**

答：分唔乾淨、每步依賴上一步、或者大家要改同一批檔案嘅任務；細 bug fix 並行亦冇幫助。呢啲一個 thread 做晒更好。

**問：分 lane 嗰陣兩個 agent 要改同一個檔案，應該點處理？**

答：唔好並行改同一檔案： either 重新分工令檔案唔重疊，或者串行做，一個做完另一個先郁。重疊修改係並行成功率跌嘅主因。

## 自查清單

- [ ] 我知 verifier 要 fresh 加只讀。
- [ ] 分 lane 前我會確認檔案唔重疊。
- [ ] Merge 完我會驗證 build。
- [ ] 分唔開嘅任務我唔會硬並行。

## 語音講稿（全文）

歡迎收聽第十三課，orchestration 模式第一部分，builder 同 verifier 分家，加埋分 lane 並行。模式一，builder 同 verifier 分家。一個 agent 起嘢，另一個全新 thread 嘅 agent 檢查。點解呢？因為研究指出，model 評自己嘅工作會有偏差，傾向俾自己高分，又唔識修正自己嘅推理。做法係 builder 做完之後，開一個 fresh 嘅 read-only verifier，對照你原本嘅要求查 code，報告 bugs 同缺失嘅行為，再用 browser 真係玩一次個 app。重要改動先值得咁做，細改動有 test 俾 feedback 嗰陣，self-review 都可以接受。模式二，分 lane 並行。任務分得乾淨嗰陣，每部分俾一個 owner，平行咁做，但唔好改同一啲檔案。做法係每個 subagent 用自己嘅 Git worktree 同 branch，最後由 main agent merge 返埋一齊，再驗證 build。研究數字方面，codelab 引述話，分得開嘅任務，團隊可以快好多；但每步依賴上一步嘅任務，並行反而會慢。重點係方向，分得開先並行，分唔開就一個 thread 做晒。應用喺你身上，下次起 space，叫 builder 做完之後，開新對話做 read-only verifier，你會見到質素明顯唔同㗎。深入補充，同一個對話叫佢檢查自己，嗰個唔係 verifier，係自評。要開 fresh thread，只俾原始要求，唔好俾佢睇 builder 嘅辯護，先至獨立。分 lane 嗰陣，兩個 agent 要改同一個檔案，就唔好並行，要重新分工，或者串行做，重疊修改係並行成功率跌嘅主因。細 bug fix 都唔使分 lane，並行有協調成本，一個人做晒仲快。Merge 完記得驗證 build，跳過呢步，衝突同接駁錯誤會留到最後先爆。做一次實驗你就會明，builder 交貨之後開新對話只讀檢查，佢搵到嘅問題，同 builder 自述嘅完成情況，差距有幾大，嗰個就係自評偏差嘅實證。

## 教材來源

- [Google Codelab：5 Agent Orchestration Patterns in Antigravity](https://codelabs.developers.google.com/agent-orchestration-patterns-antigravity)
