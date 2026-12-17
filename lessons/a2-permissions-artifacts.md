# 第 9 課 · Permissions 同 Artifacts：點樣放心俾 agent 做嘢

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 35 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a2-permissions-artifacts.mp3（約 2:21）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a2-permissions-artifacts.html

## 學習目標

理解 Permission Presets 點控制 agent 自主程度，同 Artifacts 點樣俾你 review 而唔使睇 raw logs。

## 必學重點

- 自主程度係你定嘅設定，唔係 agent 自己決定：做咩要問、做咩自己嚟，事先寫明。
- Artifacts 係可 review 嘅交付形態：plan、walkthrough、截圖、錄影；證據要睇得明先算。
- Browser subagent 可以真用個 app 驗證，唔止讀 code；用家路徑行唔行得通，要真行一次。
- Automations 冇人即場睇住，權限要比互動任務收得更緊。
- Permissions 同 trust ladder 係同一件事兩面：一個講點賺信任，一個講點執行邊界。

## 核心概念

### 自主程度係一個設定

Composer 入面可以切換 per-conversation Permission Preset；Project Settings 有完整 permissions 控制。概念上：agent 做咩要問你、做咩可以自己嚟，係你定嘅，唔係 agent 自己決定。呢個同 pstack 嘅 trust ladder 係同一件事嘅兩面——pstack 講點賺信任，permissions 講點執行信任邊界。

### Artifacts：可 review 嘅交付物

Agent 交返嚟嘅唔係一堆 log，而係 Artifacts：implementation plans、walkthroughs、screenshots、browser recordings 等，你喺 Overview 同 Side Panel review。Getting Started codelab 有專門一步教 review Artifacts。呢個就係 prove-it-works 嘅產品化：證據以你睇得明嘅形態呈現。

### Browser subagent

內置 browser subagent 可以真係開網頁操作同驗證（orchestration codelab 用 /browser 叫佢拖放射靶、驗證軌跡同粒子效果、零 console errors）。驗證唔止讀 code，仲可以真用個 app。

### Automations

App 可以排 recurring Automations——定時叫 agent 做嘢。配合 permissions 諗：定時自動做嘅嘢，權限要收得更緊，因為冇人即場睇住。

## 點解重要

Permissions + Artifacts 係 Antigravity 回答「點解我敢俾 agent 自己做」嘅答案。明咗呢對概念，你評估任何 agent 工具都有框架。

## 應用喺你嘅 workflow

你對 Muse 嘅批准偏好（低風險自動做、不可逆先問）其實就係一套 permission preset，只不過寫喺記憶入面。諗吓點樣將佢分級得更清楚：邊啲永遠自動、邊啲要問、邊啲永遠唔准——呢張表之後綜合課會用。

## 常見伏位

### 權限一次過開到最大

為咗方便開晒所有權限，出事影響面最大。由最窄開始，證明穩定先放寬。

### Review 淨係睇文字報告

文字報告係 agent 自己寫嘅。要睇 artifacts：截圖、錄影、diff，先係證據。

### 定時任務用互動權限

冇人睇住嗰陣出錯冇人制止。Automations 要獨立收緊，唔好照抄互動設定。

## 決策規則

- 當新任務、新 agent 第一次做 → 權限開最窄，逐件 review artifacts，穩定先放寬。
- 當交付只有文字冇證據 → 要求補 artifacts（截圖／錄影／檢查結果），先至收貨。
- 當設定定時自動任務 → 權限獨立評估：只俾完成任務所需嘅最少權限，加異常通知。

## 實作例子

### 例子：你嘅三級權限表

自動級：查資料、起草、本地改檔。要問級：publish 公開版、推 GitHub、改公開 repo。禁止級：刪公開內容、借真人身份出帖、未批准俾錢。呢張表就係你嘅 permission preset，寫低俾 Muse 跟，唔使每次重新判斷。

## 動手練習

1. 寫你自己嘅三級權限表（自動／要問／禁止），每級至少 3 個真實例子，入筆記。
2. 喺 Antigravity 開一個細任務，刻意用唔同 Permission Preset 各做一次，記低分別（未裝嘅話先睇 codelab 相關步驟，記低你預期嘅分別）。
3. 諗一個你希望 agent 交 Artifacts 而唔係文字報告嘅任務，寫明你想睇到咩證據形態。

### 挑戰練習

將你嘅三級權限表寫成正式文件俾 Muse 跟，每級至少五個真實例子。之後一個星期，記錄有冇邊次要破例，破例原因係咩，要唔要改表。

## 自測（參考答案）

**問：Artifacts 解決咩問題？**

答：Agent 嘅工作以可 review 嘅形態交付（plans、walkthroughs、screenshots、recordings），你唔使喺 raw logs 入面搵證據——係 verification 嘅產品化。

**問：點解 Automations 嘅權限要比互動任務更緊？**

答：因為定時執行嗰陣冇人即場監察，出錯冇人即時制止，所以邊界要事先收緊。

**問：點解 artifacts 比文字報告更可信？**

答：文字報告係 agent 對自己工作嘅描述，有偏差；artifacts 係截圖、錄影、diff、檢查結果，第三方可以直接檢查，係證據唔係聲稱。

## 自查清單

- [ ] 我有一張三級權限表（自動／要問／禁止）。
- [ ] 我知 artifacts 先係證據，文字報告唔係。
- [ ] 我知 automations 權限要收得更緊。
- [ ] 權限由窄開始，穩定先放寬。

## 語音講稿（全文）

歡迎收聽第九課，permissions 同 artifacts。呢一課要答一條問題，就係點解你可以放心俾 agent 自己做嘢。第一樣係 permissions。Agent 做咩要問你、做咩可以自己嚟，係由你定嘅，唔係佢自己決定。每個對話都可以切換 Permission Preset，project 層面亦都有完整嘅權限控制。呢個同 pstack 嘅信任階梯，其實係同一件事嘅兩面，一邊講點賺信任，另一邊講點執行信任嘅邊界。第二樣係 artifacts。Agent 交返嚟嘅唔係一堆 log，而係 implementation plan、walkthrough、截圖同 browser 錄影呢啲可以 review 嘅交付物。呢個就係 prove it works 嘅產品化，證據以你睇得明嘅形態呈現。佢仲有內置 browser subagent，可以真係開網頁操作同驗證，唔止讀 code。至於定時自動執行嘅 Automations，權限要收得更緊，因為冇人即場睇住。應用喺你身上，你對 Muse 嘅批准偏好，其實已經係一套 permission preset。諗吓點樣分級得更清楚，邊啲永遠自動、邊啲要問、邊啲永遠唔准，呢張表之後綜合課會用得著㗎。深入補充，權限由最窄開始，證明穩定先放寬，唔好為咗方便一次過開到最大。Review 嗰陣唔好淨係睇文字報告，文字係 agent 自己寫嘅，要睇 artifacts，截圖、錄影、diff，先係證據。定時自動任務要特別小心，冇人即場睇住，權限要獨立收緊，唔好照抄互動任務嘅設定。應用方面，你嘅三級權限表可以咁分，查資料、起草、本地改檔係自動級；publish、推 GitHub 係要問級；刪公開內容、借真人身份出帖係禁止級。寫低俾 Muse 跟，唔使每次重新判斷，呢個就係你嘅 permission preset。

## 教材來源

- [Google Codelab：Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity)
- [Google Codelab：5 Agent Orchestration Patterns in Antigravity](https://codelabs.developers.google.com/agent-orchestration-patterns-antigravity)
