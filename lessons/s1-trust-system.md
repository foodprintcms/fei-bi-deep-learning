# 第 15 課 · 綜合：起你自己嘅信任系統（trust ladder 實作）

- 課程：pstack 同 Antigravity 深入學習
- 分類：綜合應用
- 學習時間：約 50 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/s1-trust-system.mp3（約 2:35）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/s1-trust-system.html

## 學習目標

將 pstack 嘅 verification + Antigravity 嘅 permissions/artifacts 合成一套你自己用嘅分級信任制度。

## 必學重點

- 信任系統三件套：邊界（permissions）、證據（artifacts／verification）、沉澱（rules／skills）；缺一都唔完整。
- Trust ladder 爬級靠證據紀錄，唔靠時間；出事降級，唔係鬧完照舊。
- 身份、權限、證據綁埋：builder 可寫、verifier 只讀、publisher 要批准，先審計到。
- 自我審核係系統設計：deterministic checks 加 fresh verifier 加分角度 reviewers，唔係態度。
- 降級條件要事先寫明，唔好出事嗰陣先即場決定，嗰陣判斷最差。

## 核心概念

### 兩套嘢其實係同一件事

pstack 由方法論出發：prove-it-works、sequence-verifiable-units、encode-lessons-in-structure。Antigravity 由產品出發：Permission Presets、Artifacts、read-only verifier、worktrees。合埋就係完整嘅信任系統：邊界（permissions）+ 證據（artifacts/verification）+ 沉澱（rules/skills）。

### Trust ladder 點爬

第一級：細任務、易驗證、你逐件睇證據。第二級：中任務、agent 交 artifacts 你抽查。第三級：長任務／autonomous run，你只睇最終驗證同異常報告。爬級嘅條件係證據紀錄，唔係時間；出事就降級，唔係鬧完就算。

### Bot 身份同權限綁定

每個 bot／agent 角色有自己嘅身份定義（agents.md 式）同對應權限：builder 可以寫、verifier 只讀、publisher 要批准先推。身份、權限、證據三樣綁埋，先至審計到邊個做咗咩。

### 自我審核嘅正確形態

唔係叫同一個 agent「檢查吓自己」——嗰個有偏差。正確形態係：deterministic checks（test/lint/實測 URL）+ fresh verifier + 分角度 reviewers。自我審核係系統設計，唔係態度問題。

## 點解重要

呢課將兩條 track 焊埋，變成你即刻可以執行嘅制度。學完唔用等於冇學——呢課嘅練習就係真係起制度。

## 應用喺你嘅 workflow

你現有嘅批准偏好、audit 流程、publish 前實測，已經係信任系統嘅雛形。呢課要你將佢寫成正式文件：分級表、每級證據要求、降級條件，之後俾 Muse 跟。

## 常見伏位

### 信任一次過俾晒

新 agent、新任務就俾最大權限同最長自主，出事影響面最大。要由細任務逐級賺。

### 出事之後唔降級

鬧完照舊俾同樣權限，同樣錯誤會再發生。降級加 encode 教訓，先算處理。

### 制度寫咗唔執行

文件冇人跟等於冇。制度要變成檢查清單同批准點，嵌喺流程入面。

## 決策規則

- 當一類任務連續通過驗證 → 升一級：放寬權限或者自主時間，一次只放一樣，方便歸因。
- 當出現未經批准嘅公開或者不可逆動作 → 即刻降級，收窄權限，將教訓 encode 入規則，先至再慢慢賺返。
- 當設計新流程 → 先定邊界、證據、沉澱三樣，先至開工。

## 實作例子

### 例子：你嘅信任制度文件

第一級：查資料、起草，逐件睇證據。第二級：起 space、改本地檔，交 artifacts 你抽查。第三級：長任務 autonomous run，只睇最終驗證同異常。降級條件：未批准 publish、證據造假或者漏報問題，即刻降一級。寫成文件俾 Muse 跟，制度先至存在。

## 動手練習

1. 寫你嘅 trust ladder 文件（筆記或真檔案）：三級、每級任務例子、證據要求、爬級／降級條件。
2. 為你三個 agent 角色（builder／verifier／publisher 或你自己嘅分法）寫身份+權限表。
3. 揀一件你成日做嘅交付，寫低佢嘅「證據清單」：交貨嗰陣必須附咩，先算完成。

### 挑戰練習

寫你嘅信任制度文件正式版（三級、證據要求、升降級條件、角色權限表），俾 Muse 確認跟得到。之後每次出事或者升級，都更新文件，唔好淨係口講。

## 自測（參考答案）

**問：點解「叫 agent 檢查吓自己」唔係好嘅自我審核？**

答：Model 評自己產出有偏差。好嘅審核靠 deterministic checks、fresh verifier、分角度 reviewers——係系統設計唔係態度。

**問：Trust ladder 爬級嘅條件係咩？**

答：證據紀錄：細任務逐件驗證過、穩定交到 artifacts，先俾大啲長啲嘅任務；出事降級。唔係靠時間或感覺。

**問：點解升一級嗰陣一次只放寬一樣（權限或者自主時間）？**

答：方便歸因：如果出事，你知係邊樣放寬造成；兩樣一齊放，出事唔知邊度出問題，降級都唔知降邊樣。

## 自查清單

- [ ] 我有一份寫明嘅 trust ladder 連降級條件。
- [ ] 身份、權限、證據我會綁埋設計。
- [ ] 自我審核我用系統唔用態度。
- [ ] 升降級靠證據紀錄，唔靠感覺。

## 語音講稿（全文）

歡迎收聽第十五課，綜合應用，起你自己嘅信任系統。呢一課要將 pstack 嘅 verification，同 Antigravity 嘅 permissions 同 artifacts，合成一套你自己用嘅分級制度。其實兩套嘢係同一件事。Pstack 由方法論出發，講 prove it works、切細可驗證單位、將教訓寫入結構。Antigravity 由產品出發，講權限設定、可 review 嘅交付物，同 read-only verifier。合埋就係完整嘅信任系統，邊界加證據，再加沉澱。信任階梯點爬呢？第一級，細任務、易驗證，你逐件睇證據。第二級，中任務，agent 交 artifacts，你抽查。第三級，長任務，你只睇最終驗證同異常報告。爬級嘅條件係證據紀錄，唔係時間；出事就要降級，唔係鬧完就算。身份、權限同證據要綁埋一齊，builder 可以寫、verifier 只讀、publisher 要批准先推，咁先審計到邊個做咗咩。最後講自我審核，唔係叫同一個 agent 檢查吓自己，嗰個有偏差。正確形態係硬檢查，加 fresh verifier，再加分角度 reviewers。自我審核係系統設計，唔係態度問題。應用方面，你現有嘅批准偏好同 audit 流程，已經係雛形，呢課嘅練習，就係將佢寫成正式文件呀。深入補充，信任唔好一次過俾晒，新 agent、新任務就俾最大權限，出事影響面最大，要由細任務逐級賺。升一級嗰陣，一次只放寬一樣，權限或者自主時間，唔好兩樣一齊放，因為出事嗰陣，你要知係邊樣造成，先降得啱。降級條件要事先寫明，唔好出事嗰陣先即場決定，嗰陣判斷最差。制度寫咗唔執行都係冇用，要變成檢查清單同批准點，嵌喺流程入面。記住三件套，邊界、證據、沉澱，缺一都唔完整。自我審核係系統設計，硬檢查加 fresh verifier 加分角度 reviewers，唔係叫佢態度好啲就得㗎。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
- [Google Codelab：5 Agent Orchestration Patterns in Antigravity](https://codelabs.developers.google.com/agent-orchestration-patterns-antigravity)
- [Google Codelab：Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity)
