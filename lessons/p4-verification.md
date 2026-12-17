# 第 4 課 · Verification-first：prove-it-works 點樣建立信任

- 課程：pstack 同 Antigravity 深入學習
- 分類：pstack
- 學習時間：約 40 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/p4-verification.mp3（約 2:28）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/p4-verification.html

## 學習目標

識得分辨「agent 話做完」同「有證據證明做完」，並設計到驗證步驟。

## 必學重點

- 證據要可重現、可檢查：test 結果、量度數字、截圖、開得到嘅連結；聲稱唔係證據。
- Deterministic checks（test、lint、type check、實測 URL）係硬約束；prompt 入面嘅提醒係軟約束，唔可以代替。
- 切細可驗證單位：每件細到可以獨立驗，錯嘅範圍先細、返工先平。
- 修根源唔修症狀：症狀消失唔等於修好，要證明根源冇咗。
- 信任逐步放：細任務驗證穩定，先俾大任務；出事降級，唔係鬧完照舊。

## 核心概念

### 三條 verification principles

prove-it-works：聲稱完成之前要俾證據。fix-root-causes：修根源唔修症狀。sequence-verifiable-units：將工作切成可以逐件驗證嘅單位，唔好一大舊做完先一次過驗。呢三條合埋就係 trust ladder 嘅地基——信任係一級級用證據賺返嚟，唔係一次過俾晒。

### 證據嘅種類

由 README 嘅 playbooks 可以見到證據嘅形態：bug fix 要 runtime evidence（唔係「應該修好咗」）；perf 要 baseline 量度；visual parity 要像素級對照；eval 要盲測。共通點：證據要係第三方可以重現／檢查嘅，唔係 agent 自己嘅信心。

### 點解 prose 規則唔夠

寫喺 prompt 入面嘅「請小心啲」係最弱嘅約束；deterministic checks（test、lint、type check、截圖對照）先係硬約束。pstack 將紀律寫成 skills 加驗證步驟，就係將「希望 agent 自律」變成「流程迫佢證明」。

### 信任點樣逐步放

細任務、易驗證嘅先放手；證明到穩定，先俾大啲、長啲嘅任務（autonomous run、/loop 行幾個鐘）。放手嘅速度由證據決定，唔係由感覺決定——呢個就係 trust ladder 嘅實際操作。

## 點解重要

呢課係成個課程嘅心臟。你之前問嘅「信任機制、自我審核」，答案就喺呢度：唔係叫 agent 自我感覺良好，係設計到佢必須交證據。

## 應用喺你嘅 workflow

你嘅 space 建造流程已經有 audit 同 probe——嗰啲就係 verification。諗吓邊啲交付仲係靠「agent 話好咗」：例如資料提取有冇真睇內文、publish 有冇實測開到。逐個諗：咩證據先算數？

## 常見伏位

### 收貨標準係「睇落冇問題」

冇事先定嘅完成定義，review 就變成感覺。開工前寫低咩證據先算完成。

### 叫 agent 自己檢查自己

同一個 thread 評自己產出有偏差。要 fresh verifier 或者 deterministic check，先算獨立。

### 一大舊做完先驗

出錯嗰陣唔知邊度錯，成舊要重做。切細單位逐件驗，先至早發現。

## 決策規則

- 當任務有自動檢查可用（test／lint／實測） → 要求 agent 交檢查結果，唔接受文字聲稱；檢查唔過就唔算完成。
- 當冇自動檢查（例如文案、設計） → 用 fresh verifier 或者分角度 review，唔好靠原作者自評。
- 當修 bug 嗰陣症狀消失 → 追問根源證據：點解之前會發生、點證明唔會再發生，先至收貨。

## 實作例子

### 例子：publish 飛比 Notes 嘅驗證清單

完成定義唔係「推咗上 GitHub」，而係：notes 頁面 URL 實測開到全文、index 同 llms.txt 有新條目而且係 full URL、管理面板已發佈清單更新咗。三樣都係可檢查嘅證據，任何一樣唔過都唔算 publish 完成——呢個就係 prove-it-works 落地。

## 動手練習

1. 揀一件 Muse 最近交付嘅嘢，寫低：佢俾咗咩證據、邊啲係可重現檢查、邊啲只係佢嘅聲稱。
2. 為你一個常做嘅任務設計「完成定義」：至少 2 個 deterministic check（例如開到邊條 URL、邊個數字對得上、截圖見到咩）。
3. 下次落任務嗰陣加一句「完成嗰陣俾我睇 X 證據」，做完之後喺筆記記錄效果。

### 挑戰練習

揀你三件常做嘅交付（例如起 space、publish、資料提取），每件寫一張證據清單：至少兩個 deterministic check。之後每次交貨都對住清單收貨，記錄邊樣最常唔過。

## 自測（參考答案）

**問：sequence-verifiable-units 點解重要？一大舊做完先驗有咩問題？**

答：切細單位可以逐件驗、早啲發現錯、錯嘅範圍細；一大舊先驗，出錯嗰陣唔知邊度錯，返工成本高，信任亦無從逐步建立。

**問：「我已經檢查過，冇問題」算唔算 prove-it-works 嘅證據？**

答：唔算。證據要可重現／可檢查：test 結果、量度數字、截圖、實際開到嘅連結。聲稱本身唔係證據。

**問：點解 prompt 入面寫「請小心檢查」唔算 verification？**

答：嗰個係軟約束，冇強制力，agent 話檢查咗你都冇得核實。Verification 要有可重現嘅證據或者 deterministic check，第三方檢查到先算。

## 自查清單

- [ ] 我分得清聲稱同證據。
- [ ] 我識為常做任務寫完成定義同證據清單。
- [ ] 我知 deterministic check 先係硬約束。
- [ ] 我會切細工作逐件驗，唔一大舊先驗。

## 語音講稿（全文）

歡迎收聽第四課，verification first。呢一課係成個課程嘅心臟，要學識分辨，agent 話做完，同埋有證據證明做完，係兩回事。Verification 有三條 principles。第一，prove it works，聲稱完成之前，要俾得出證據。第二，fix root causes，修根源，唔好修表面症狀。第三，sequence verifiable units，將工作切成可以逐件驗證嘅細單位，唔好一大舊做完，先至一次過驗。呢三條合埋，就係信任階梯嘅地基，信任係一級一級用證據賺返嚟嘅。咩先算證據呢？修 bug 要有真實運行嘅證據，講效能要有 baseline 量度，改介面要有截圖對照。共通點係，證據要俾第三方重現到、檢查到，唔可以淨係靠 agent 自己嘅信心。仲要記住，寫喺 prompt 入面叫佢小心啲，係最弱嘅約束。Test、lint、type check 呢啲硬檢查，先至真係迫到佢證明。應用喺你身上，你嘅 space 建造流程已經有 audit，嗰啲就係 verification。諗吓邊啲交付仲係靠 agent 話好咗，逐個諗清楚，咩證據先至算數，咁你嘅信任就會有根有據喇。深入補充，證據要可重現、可檢查，test 結果、量度數字、截圖、開得到嘅連結，先算數。寫喺 prompt 入面叫佢小心啲，係軟約束，冇強制力，唔可以代替硬檢查。最常見嘅伏位，係收貨標準得一句睇落冇問題，同埋叫 agent 自己檢查自己，嗰個有偏差。決策規則係，有自動檢查就要求交檢查結果，冇自動檢查就用 fresh verifier 或者分角度 review。舉個例，publish 飛比 Notes，完成唔係推咗上 GitHub，而係頁面實測開到全文，目錄有新條目而且係 full URL，面板清單更新咗。三樣都檢查到，先算完成。呢個就係 prove it works 落地嘅樣子。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
- [Matt Pocock × Lauren Tan（poteto）65 分鐘直播](https://www.youtube.com/watch?v=MN9dGgmLyso)
