# 第 16 課 · Capstone：用全套方法做一個真項目

- 課程：pstack 同 Antigravity 深入學習
- 分類：綜合應用
- 學習時間：約 90 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/s2-capstone.mp3（約 2:26）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/s2-capstone.html

## 學習目標

揀一個真項目，由分類、設計、並行、驗證到沉澱，完整行一次兩套方法。

## 必學重點

- Capstone 揀中等規模真項目：太細學唔到，太大做唔完，半日到兩日最啱。
- 六步流程：分類、設計、執行、驗證、沉澱、評估；開工前寫低，唔好做完先補。
- 掌握嘅證據係講得出每個決定嘅理由，唔係淨係交到成品。
- Reflect 要 encode：教訓寫入 rules／skills／檢查，先算完成 capstone。
- 之後每月深挖一個 playbook 或者模式，方法係活嘅，唔係學完封存。

## 核心概念

### 項目點揀

揀一個你真係想做、規模中等（半日到兩日）、出錯代價可控嘅項目：起一個新 space、改進一條 pipeline、或者喺 Antigravity 起一個細 app。太細學唔到嘢，太大做唔完。

### 完整流程

1) 分類：邊個 playbook？2) 設計：data shape／agents.md 角色／權限表。3) 執行：分 lane 並行（如果分得開），builder 做嘢。4) 驗證：fresh verifier + deterministic checks + artifacts。5) 沉澱：/reflect 式寫低教訓，encode 入 rules/skills。6) 評估：邊度順、邊度卡、信任級別要唔要調整。

### 點先算掌握

唔係做完個項目就算，係你講得出每個決定點解咁做：點解分 lane 或者唔分、點解呢個驗證夠、邊條 principle 影響咗邊個決定。講得出，先係真掌握，唔係水過鴨背。

### 之後點繼續

將你嘅 nine-mode 寫成正式 skill／規則檔；每個月揀一個新 playbook 或模式深挖；睇完 Matt Pocock 直播同 90 分鐘教學片之後，返嚟更新你嘅筆記同制度。方法係活嘅，唔係學完封存。

## 點解重要

前面 14 課係知識，呢課係證明你識用。做完 capstone，你先至有資格話自己掌握咗——同 pstack 嘅 prove-it-works 一樣，要有證據。

## 應用喺你嘅 workflow

建議項目（揀一個或者自訂）：用 builder/verifier 分家起一個新 space；將飛比 Notes publish 流程寫成 workflow + 權限表；喺 Antigravity 跟 codelab 起 slingshot game 再改成你自己嘅嘢。

## 常見伏位

### 揀假項目練習

冇真實後果嘅練習，學唔到取捨。要揀你真係想做、做錯會痛嘅項目。

### 做完先補設計文件

事後補嘅文件係合理化，唔係設計。分類、角色、驗證清單要開工前寫。

### 交到成品就當掌握

講唔出點解分 lane、點解驗證夠，就係水過鴨背。要用解釋證明掌握。

## 決策規則

- 當揀 capstone 項目 → 揀真、揀中等、揀出錯可控；三樣齊先開工。
- 當執行期間想跳過驗證趕進度 → 唔好跳：capstone 嘅目的就係證明流程 work，跳驗證就證明唔到。
- 當項目做完 → 即刻 reflect 同 encode，趁記憶新鮮；隔一個星期就唔記得細節。

## 實作例子

### 例子：三個可揀 capstone

一，用 builder／verifier 分家起一個新 space，驗證清單開工前寫。二，將飛比 Notes publish 寫成 workflow 加權限表，真係行一次。三，喺 Antigravity 跟 codelab 起一個細 app，再用 reviewer team 查一次。揀一個，六步行晒，寫 reflect。

## 動手練習

1. 揀定 capstone 項目，寫低：playbook 分類、角色表、權限表、驗證清單（開工前寫，唔好做完先補）。
2. 完成項目，期間記錄至少 3 個用咗邊條 principle／邊個模式嘅決定。
3. 寫 reflect 筆記：咩 work、咩唔 work、邊條教訓要 encode 入邊度；真係將嗰條教訓寫入你嘅規則／skill。
4. 用五句話向朋友（或者寫入筆記）解釋你而家點指揮 agent，同未學之前有咩唔同。

### 挑戰練習

完成 capstone 之後，用五句話寫你而家點指揮 agent、同未學之前有咩唔同，貼入筆記。一個月後返嚟對照：邊句做到、邊句未做到？

## 自測（參考答案）

**問：Capstone 點先算證明你掌握咗？**

答：講得出每個關鍵決定嘅理由（分類、分工、驗證、沉澱），而唔係淨係交到成品。證據加解釋，先係掌握。

**問：做完項目之後最重要嘅一步係咩？**

答：Reflect 同 encode：將教訓寫入 rules/skills/檢查，令下次自動受益，唔係靠記住。

**問：Capstone 點解要開工前寫驗證清單，唔可以做完先寫？**

答：開工前寫嘅清單係完成定義，指導成個執行；做完先寫只會寫啱啱做到嘅嘢，係合理化，證明唔到流程同質素。

## 自查清單

- [ ] 我揀咗真項目做 capstone，開工前寫好分類、角色、驗證清單。
- [ ] 我講得出每個關鍵決定嘅理由。
- [ ] 教訓已經 encode 入規則或者 skill。
- [ ] 我有之後每月深挖嘅計劃。

## 語音講稿（全文）

歡迎嚟到最後一課，capstone，用全套方法做一個真項目。呢一課唔係聽完就算，而係要證明你識用。項目點揀呢？揀一個你真係想做、規模中等、出錯代價可控嘅項目，例如起一個新 space、改進一條 pipeline，或者喺 Antigravity 起一個細 app。太細學唔到嘢，太大就做唔完。完整流程有六步。第一，分類，呢個係邊個 playbook。第二，設計，定好 data shape、角色表同權限表。第三，執行，分得開就分 lane 並行，builder 做嘢。第四，驗證，用 fresh verifier、硬檢查同 artifacts。第五，沉澱，好似 reflect 咁寫低教訓，再 encode 入 rules 或者 skills。第六，評估，邊度順、邊度卡、信任級別要唔要調整。點先算掌握呢？唔係交到成品就算，而係你講得出每個決定點解咁做，點解分 lane 或者唔分，點解呢個驗證已經夠，邊條 principle 影響咗邊個決定。講得出，先至係真掌握，唔係水過鴨背。之後點繼續呢？將你嘅 mode 寫成正式規則檔，每個月揀一個新模式深挖。方法係活嘅，唔係學完就封存㗎。祝你 capstone 順利，做完記得返嚟標完成呀。深入補充，capstone 要揀真項目，冇真實後果嘅練習，學唔到取捨；要揀你真係想做、做錯會痛、但規模中等嘅項目。驗證清單要開工前寫，唔可以做完先補，做完先寫只會寫啱啱做到嘅嘢，係合理化，證明唔到流程。執行期間想跳過驗證趕進度嗰陣，唔好跳，capstone 嘅目的就係證明流程 work。做完即刻 reflect 同 encode，趁記憶新鮮，隔一個星期就唔記得細節喇。最後，用五句話寫低你而家點指揮 agent，同未學之前有咩唔同，一個月後返嚟對照。講得出每個決定嘅理由，先至係真掌握，唔係水過鴨背。祝你 capstone 順利呀。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
- [Google Codelab：5 Agent Orchestration Patterns in Antigravity](https://codelabs.developers.google.com/agent-orchestration-patterns-antigravity)
- [Google Codelab：Autonomous Developer Pipelines（agents.md + skills.md）](https://codelabs.developers.google.com/autonomous-ai-developer-pipelines-antigravity)
- [Matt Pocock × Lauren Tan（poteto）65 分鐘直播](https://www.youtube.com/watch?v=MN9dGgmLyso)
- [Analytics Vidhya：Let Me Teach you Antigravity in 90 Minutes](https://www.youtube.com/watch?v=5xyuQuXHf8I)
