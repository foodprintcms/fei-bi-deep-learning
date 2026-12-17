# 第 2 課 · /poteto-mode：一個入口，路由去啱嘅 playbook

- 課程：pstack 同 Antigravity 深入學習
- 分類：pstack
- 學習時間：約 35 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/p2-poteto-mode.mp3（約 2:32）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/p2-poteto-mode.html

## 學習目標

識得將任何任務分類入 15 個 playbooks 之一，知道點解唔使自己揀 skill。

## 必學重點

- 分類先於執行：任務分錯 playbook，後面用幾多力都係錯方向，分類係成套方法第一步。
- 15 個 playbooks 覆蓋四類工作：查證（investigation、forensics）、修復（bug fix、perf）、建造（feature、refactoring、prototype、visual parity）、流程（eval、autonomous run、session pickup、pause safely、multi-phase plan、authoring a skill）。
- Bug fix 同 feature 嘅紀律完全唔同：前者先重現搵根源，後者先定 data shape；撈亂就會未明根源就改 code。
- Todo list 第一項係讀 principles index：即係判斷力先行，唔係一嚟就動手。
- Subagent 要用 poteto-agent 唔好用 generalPurpose，否則跳過原則閱讀，行為會 drift。

## 核心概念

### 主入口設計

用法好簡單：任務開始打 /poteto-mode。佢會讀你嘅要求、揀一個 playbook、跟住步驟行，需要其他 skills 嗰陣自動叫。README 話佢做四件事：開 todo list（第一項係讀 principles index）、將任務配對 playbook 並逐字抄入步驟、按步驟路由去其他 skills、用「unslopped」嘅方式回覆（俾用家同維護者都睇得明）。

### 15 個 playbooks（2026-12 查閱 README）

investigation（只讀問題）、bug fix（重現→搵根源→用 runtime 證據修）、perf（量度→對 baseline 改善）、runtime forensics（診斷 live 症狀）、trace forensics（診斷 profiling 檔案）、feature（由命名好嘅 data shape 起新行為）、refactoring（保行為改結構）、prototype（即棄草圖平價做決定）、visual parity（像素級 UI 等價）、authoring a skill、eval（盲測 skill/prompt 改動嘅影響）、autonomous run（長任務做到尾唔停）、session pickup（接手之前嘅工作）、pause safely（乾淨暫停）、multi-phase plan（跨階段／stacked PR）。數字會隨版本變，以 README 為準——網上同舊對話入面見到嘅「23 playbooks／24 principles」同 2026-12-16 查閱嘅官方 README（15／20）唔一致，本課程跟官方現行版本。

### 點解唔使 planning skill

README 專登答咗：Cursor 本身有 plan mode，而作者個人唔信 planning——「the best spec is code」。要 plan 嘅話 /poteto-mode 涵蓋到，但唔係預設。呢個係取態，唔係真理；你學嘅時候要留意邊啲係原則、邊啲係個人偏好。

### 同 /loop 同 poteto-agent 配合

/poteto-mode 同 Cursor 嘅 /loop 一齊用可以行好多個鐘唔犧牲嚴謹。另有 poteto-agent subagent：由 parent agent spawn，佢會完整讀 poteto-mode 先做嘢；用 generalPurpose 代替會跳過嗰次閱讀而 drift（走樣）。

## 點解重要

分類係成套方法嘅第一步：任務分錯類，後面用幾多力都係錯方向。識分 playbook，你指揮任何 agent（唔止 Cursor）都會準確好多。

## 應用喺你嘅 workflow

你俾 Muse 嘅任務其實都可以咁分：查資料係 investigation、修 space bug 係 bug fix、起新 space 係 feature、接手之前未做完嘅嘢係 session pickup。下次落指令前，先喺心入面標 playbook，再寫要求——你會發現要求自然寫得具體咗。

## 常見伏位

### 乜都當 feature 做

查緊問題就叫佢順手改埋，結果未明根源就落手，改出新 bug。Investigation 就係只讀唔改，要守。

### 任務含糊就直接開工

分類唔到通常係任務本身未講清。先用一句講明想要咩結果、咩唔做，先至分類。

### 記住舊數字

網上見到 23 playbooks／24 principles 係舊版本；以官方 README 現行 15／20 為準，數字會再變。

## 決策規則

- 當你只想知發生咩事，唔想改任何嘢 → 用 investigation，明講只讀、唔准改檔案，交付係證據同結論。
- 當有 bug 但未重現到 → 唔好叫佢估住修；先要求重現步驟同 runtime 證據，先至准改。
- 當任務要跨多日或者接手人哋嘅嘢 → 用 session pickup／multi-phase plan，先讀返之前嘅狀態同決策，先至郁手。

## 實作例子

### 例子：Linear issue 入嚟點分類

你嘅 adpc-muse watcher 接到 issue，第一步唔係即刻做，係分類：係查證、修 bug、定起新功能？分類寫入 issue 留言，之後嘅步驟、驗證方法、要唔要開 PR，全部跟住 playbook 走。分類錯咗，reviewer 一眼睇得出，唔使等做完先知。

## 動手練習

1. 拎你最近俾 Muse 嘅 5 個任務，逐個標邊個 playbook，寫入筆記；標唔到嘅，諗吓係任務本身含糊定 playbook 唔啱你嘅場景。
2. 揀一個你手頭嘅真任務，用 playbook 嘅語言重寫要求（例如 bug fix 就寫明：先重現、搵根源、俾 runtime 證據），然後真係咁樣落指令，觀察回覆有咩唔同。
3. 讀 README 嘅 examples 一節，揀 2 個例子改寫成你自己工作嘅版本。

### 挑戰練習

拎你最近五個俾 Muse 嘅任務，逐個標 playbook 同埋「當時有冇跟嗰個 playbook 嘅紀律」。邊個任務如果當時分啱類，會慳到最多返工？寫入筆記。

## 自測（參考答案）

**問：/poteto-mode 收到任務後頭兩步做咩？**

答：開 todo list（第一項係讀 inline principles index），然後將任務配對到一個 playbook 並將步驟逐字抄入嚟跟住行。

**問：點解用 poteto-agent subagent 而唔係 generalPurpose？**

答：poteto-agent 會完整讀 poteto-mode（包括 principles index）先做嘢；generalPurpose 跳過嗰次閱讀，行為會 drift。

**問：一個任務你分唔到入任何 playbook，最可能係咩問題？應該點做？**

答：多數係任務本身含糊：結果、範圍、唔做咩未講清。先用一句講明想要嘅結果同邊界，再分類；真係冇 playbook 啱用，先至用 figure-it-out 即場設計。

## 自查清單

- [ ] 我可以將手頭任務分類入 15 個 playbooks 其中一個。
- [ ] 我分得清 investigation（只讀）同 bug fix（重現先行）。
- [ ] 我知 todo 第一項係讀 principles，唔係即刻動手。
- [ ] 我知數字以官方 README 現行版本為準。

## 語音講稿（全文）

歡迎收聽第二課，poteto mode。呢一課要學嘅，係點樣將任何任務，分類入十五個 playbook 入面其中一個。用法其實好簡單，任務一開始，你就叫 poteto mode。佢會先開一張 todo list，第一項就係讀晒啲 principles，跟住將你嘅任務配對去啱嘅 playbook，逐字抄低啲步驟嚟跟住行，需要其他 skills 嗰陣，佢會自動叫。十五個 playbook 入面，有 investigation，即係只讀唔改嘅查證；有 bug fix，要先重現、搵根源，再用真實證據去修；有 feature、refactoring、prototype，仲有 autonomous run 同 session pickup 咁樣。提一提你，網上面見到嘅二十三個 playbook 係舊數字，官方現行版本係十五個，課程跟官方為準。點解冇 planning skill 呢？作者個人唔太信 planning，佢話最好嘅規格就係 code 本身。呢個係佢嘅取態，唔係真理，你要識得分。應用方面，你俾 Muse 嘅任務，其實都可以咁樣分。查資料係 investigation，修 bug 係 bug fix，起新 space 係 feature。下次落指令之前，先喺心入面標好邊個 playbook，你會發現，你嘅要求自然就會寫得具體好多㗎喇。深入補充，分類先於執行，任務分錯類，後面用幾多力都係錯方向。最常見嘅伏位，係乜都當 feature 做，查緊問題就叫佢順手改埋，結果未明根源就落手，改出新 bug。Investigation 就係只讀唔改，要守得住。如果一個任務你分唔到入任何 playbook，多數係任務本身含糊，先用一句講明想要咩結果、咩唔做，先至分類。應用喺你身上，Linear issue 入嚟，第一步唔係即刻做，係分類，分類寫入留言，之後步驟同驗證方法跟住 playbook 走。分類錯咗，reviewer 一眼睇得出，唔使等做完先知。記住，bug fix 要先重現，feature 要先定 data shape，兩種紀律唔好撈亂呀。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
