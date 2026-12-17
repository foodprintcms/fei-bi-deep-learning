# 第 5 課 · Skills 地圖：幾時直接叫邊個 skill

- 課程：pstack 同 Antigravity 深入學習
- 分類：pstack
- 學習時間：約 35 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/p5-skills-map.mp3（約 2:28）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/p5-skills-map.html

## 學習目標

唔經 /poteto-mode 嗰陣，識得直接揀啱嘅 skill：/how、/why、/architect、/arena、/interrogate 等。

## 必學重點

- 理解分兩種：how 答點運作，why 答點解咁決定；問錯問題，查幾多都冇用。
- Architect 喺跨邊界寫 code 之前做：先定 caller 用法、types、module shape，先至寫實作。
- Arena 要有揀選準則先開：冇準則嘅平行嘗試，試完都係靠感覺揀。
- Interrogate 用唔同 model 攻破 diff：唔同源先至搵到同源盲點。
- Reflect 同 show-me-your-work 係沉澱：做完唔記錄，下次由零開始。

## 核心概念

### 理解類：/how 同 /why

/how 俾你一個 subsystem 點運作嘅 walkthrough。/why 查點解咁起：佢會即時發現可用嘅 MCP，平行查每個證據類別（source control、issue tracker、長文件、即時聊天、infra 可觀測性、error tracking、analytics）。分別：/how 答「點運作」，/why 答「點解咁決定」。

### 設計類：/architect、/arena、/figure-it-out

/architect 喺寫跨 function boundary 嘅 code 之前，先定 caller 用法、types、module shape。/arena 係 N 個平行嘗試再拎各家最好部分。/figure-it-out 係冇現成 playbook 啱用嗰陣，即場設計一套嚴謹可審計嘅 playbook。

### 審查類：/interrogate、/tdd、/typescript-best-practices

/interrogate 用四個唔同 model 試圖攻破你個 diff，包括一個嚴格 code-quality lens。/tdd 係有平價本地 test 路徑嗰陣先寫 failing test。/typescript-best-practices 將 type-system-discipline 落地到語法。

### 沉澱類：/reflect、/show-me-your-work、/unslop

/reflect 喺長任務完成後將 recipe 沉澱成 skill 修改。/show-me-your-work 記錄決策軌跡去 TSV 可以 commit。/unslop 清走寫作入面嘅 AI 痕跡。呢組係「做完之後點樣令下次更好」。

## 點解重要

/poteto-mode 係自動波；識得手動揀 skill，你先至可以喺特定時刻精準介入——例如明知要攻破個 diff，就直接 /interrogate，唔使等路由。

## 應用喺你嘅 workflow

對照你嘅工作：查舊決定點解咁定（/why 式）、起新 space 前定 data shape（/architect 式）、PR review（/interrogate 式）、做完大任務寫低教訓（/reflect 式）。你唔一定要裝 Cursor 先用到呢啲概念——概念可以搬去 Muse 嘅指令入面。

## 常見伏位

### 乜都經自動路由

明知要攻破 diff 就直接 interrogate；等路由揀，慢又未必揀啱。手動揀 skill 係精準介入。

### Arena 開咗先諗準則

準則要事前定，否則會揀自己鍾意嗰個，唔係最好嗰個。Blind judging 就係防呢樣。

### TDD 喺冇平價 test 路徑嗰陣硬上

冇快 test 嘅地方先寫 failing test 會拖慢一切；先確認有平價本地 test 先至用。

## 決策規則

- 當你想知舊決定點解咁定 → 用 why 思路：平行查 source control、issue、文件、聊天，唔好淨係問 agent 估。
- 當方案有幾個方向唔肯定邊個好 → 用 arena：定準則、平行試、拎各家最好部分合成。
- 當長任務啱啱做完 → 即刻 reflect：邊啲做法 work、要 encode 入邊度，趁記憶新鮮。

## 實作例子

### 例子：起新 space 前用 architect 思路

未寫 code 之前先定：資料欄位係咩、邊啲 action 俾邊個叫、邊界喺邊（邊啲嘢唔入呢個 space）。定好先至俾 builder 開工，之後 verifier 對住呢份設計查。呢個就係 architect 嘅用法，唔使裝 Cursor，概念搬去 Muse 指令就得。

## 動手練習

1. 為每個 skill 寫一句「我幾時會用佢」嘅個人場景（至少寫 6 個），入筆記。
2. 揀一個你最近嘅決定，用 /why 嘅思路追溯：當時有咩證據、邊度查到、邊啲係估嘅。
3. 諗一個你想平行試 N 個方案嘅問題（/arena 式），寫低點樣揀贏家（要有準則，唔係靠感覺）。

### 挑戰練習

揀一個你手頭嘅真問題，用 arena 方式做一次：寫低準則、叫兩個唔同 agent 或者兩次獨立嘗試俾方案、按準則揀同合成，記錄準則有冇幫你避開靠感覺揀。

## 自測（參考答案）

**問：/how 同 /why 嘅分別係咩？**

答：/how 講 subsystem 點運作；/why 查點解咁起，平行搜集 source control、issue、文件、聊天、infra 等證據類別。

**問：/arena 同隨便叫 agent 試幾次有咩唔同？**

答：/arena 係有結構嘅平行嘗試：N 個獨立方案，再拎各家最好部分合成；前提係要有揀選準則，唔係試完靠感覺揀。

**問：Interrogate 點解要用四個唔同 model，而唔係同一個 model 問四次？**

答：同一個 model 嘅盲點係同源嘅，問幾多次都係同一套偏差。唔同 model 先至有唔同角度，包括嚴格 code-quality lens，先攻得破。

## 自查清單

- [ ] 我分得清 how 同 why 幾時用。
- [ ] 我知 arena 要事前定準則。
- [ ] 我識喺啱嘅時刻手動揀 skill，唔等路由。
- [ ] 長任務做完我會 reflect 沉澱。

## 語音講稿（全文）

歡迎收聽第五課，skills 地圖。上一課講 poteto mode 係自動波，呢一課就教你手動揀 skill，喺啱嘅時刻精準介入。理解類有兩個，how 同 why。How 係講一個系統點樣運作，why 就係查點解當初咁樣決定，佢會平行咁查 source control、issue、文件同聊天紀錄等等嘅證據。設計類有 architect，寫跨邊界嘅 code 之前，先定好用法同結構；有 arena，平行試幾個方案，再拎各家最好嘅部分；仲有 figure it out，冇現成 playbook 嗰陣，即場設計一套。審查類有 interrogate，用四個唔同 model 去攻破你嘅 diff；有 tdd，先寫 failing test。沉澱類就有 reflect，做完長任務之後，將經驗寫返入 skill；同埋 unslop，清走寫作入面嘅 AI 痕跡。點解要識手動揀呢？因為明知要攻破個 diff，就直接叫 interrogate，唔使等路由慢慢揀。應用方面，查舊決定點解咁定，係 why 嘅思路；起新 space 之前定 data shape，係 architect 嘅思路。你唔一定要裝 Cursor 先用到，呢啲概念，完全可以搬去你俾 Muse 嘅指令入面㗎。深入補充，理解分兩種，how 答點運作，why 答點解咁決定，問錯問題，查幾多都冇用。Arena 要有揀選準則先開，冇準則嘅平行嘗試，試完都係靠感覺揀，仲會揀自己鍾意嗰個，唔係最好嗰個。Interrogate 點解要用唔同 model 呢？因為同一個 model 嘅盲點係同源嘅，問幾多次都係同一套偏差。仲有，長任務做完要即刻 reflect，趁記憶新鮮，將經驗寫返入 skill，隔一個星期就唔記得細節喇。應用方面，起新 space 之前用 architect 思路，先定資料欄位、邊啲 action 俾邊個叫、邊界喺邊，定好先開工，之後 verifier 對住設計查，質素會穩好多。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
