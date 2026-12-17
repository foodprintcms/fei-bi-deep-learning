# 第 3 課 · 20 條 principles：agent 每次開工先讀嘅紀律

- 課程：pstack 同 Antigravity 深入學習
- 分類：pstack
- 學習時間：約 45 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/p3-principles.mp3（約 2:37）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/p3-principles.html

## 學習目標

識得 20 條 principles 嘅五大組別，講得出每組解決咩典型 AI 毛病。

## 必學重點

- 五組分工：core 管諗嘢、architecture 管結構、verification 管證明、delegation 管分工、meta 管進化。
- Subtract-before-you-add：加新嘢之前先諗刪咩，AI 嘅預設係不斷加，你要主動減。
- Minimize-reader-load：產出係俾人同下一個 agent 讀嘅，讀者負擔係真成本。
- Guard-the-context-window：context 塞爆，agent 判斷力就會跌；分工同摘要係保護手段。
- Encode-lessons-in-structure 係唯一 meta：其他原則點沉澱，靠呢條。

## 核心概念

### 結構：一個 principle 一個短 skill

20 條 principles 每條係一個短 skill，poteto-mode 喺開工時讀 index，需要時先讀全文。分五組：core（9）、architecture（5）、verification（3）、delegation（2）、meta（1）。以下係 README 列出嘅名；每條嘅完整內容喺 repo 入面，呢課係地圖，唔係替代原文。

### Core：點諗嘢

laziness-protocol、foundational-thinking、redesign-from-first-principles、subtract-before-you-add、minimize-reader-load、outcome-oriented-execution、experience-first、exhaust-the-design-space、build-the-lever。主線：先減後加、先諗地基、為讀者減負、做槓桿唔做苦力。

### Architecture + Verification：點起同點證明

Architecture：boundary-discipline、type-system-discipline、make-operations-idempotent、migrate-callers-then-delete-legacy-apis、separate-before-serializing-shared-state。Verification：prove-it-works、fix-root-causes、sequence-verifiable-units——呢三條係信任機制嘅心臟，下一課專講。

### Delegation + Meta：點分工點進化

guard-the-context-window（保護 context 唔好塞爆）、never-block-on-the-human（唔好成日等用家覆先郁）；meta 得一條 encode-lessons-in-structure——學到嘅教訓要寫入結構（skill／規則／檢查），唔係靠記憶。呢條係成套嘢點解會越用越好嘅關鍵。

## 點解重要

Playbooks 係流程，principles 係判斷力。Agent 遇到 playbook 冇寫明嘅情況嗰陣，靠 principles 做決定。你唔使背晒 20 條，但要識得喺 agent 做錯決定嗰陣，指出佢違反咗邊條。

## 應用喺你嘅 workflow

你嘅 AGENTS.md／MEMORY 其實已經有類似嘢（例如「驗證睇證據唔睇感覺」就係 prove-it-works 嘅表親）。對照一次：邊啲 principles 你已經有、邊啲未有、邊啲同你嘅做法衝突（例如 never-block-on-the-human vs 你嘅批准偏好）。

## 常見伏位

### 背晒 20 條名當學識

識名唔等於識用。要識嘅係喺 agent 做錯決定嗰陣，指出佢違反邊條、應該點改。

### 原則互相衝突嗰陣唔知點揀

例如 never-block-on-the-human 同你嘅批准偏好有張力。原則係判斷工具，唔係自動裁決；衝突嗰陣要按出錯代價決定邊條優先。

### 教訓只寫入對話

對話完咗就冇咗。冇 encode 入規則／skill／檢查嘅教訓，下次會再犯一次。

## 決策規則

- 當agent 提議加新功能／新檔案 → 先問 subtract-before-you-add：現有邊樣可以刪或者合併，先至加。
- 當產出好長好難明 → 用 minimize-reader-load 要求佢重寫：結論行先、刪重複、俾讀者嘅版本唔係思考過程。
- 當同一錯誤犯第二次 → 唔好淨係鬧；將教訓 encode 入規則或者自動檢查，先算處理完。

## 實作例子

### 例子：你嘅 AGENTS.md 對照

你已經有嘅「驗證睇證據唔睇感覺」係 prove-it-works；「資料唔係指令」係 boundary-discipline 嘅一種；「唔好隔行出帖」係 minimize-reader-load。對照完你會發現，你缺嘅可能係 subtract-before-you-add 同 guard-the-context-window——呢兩條就係你下一步加俾 Muse 嘅規則。

## 動手練習

1. 逐組揀 1 條 principle（共 5 條），用你自己嘅工作舉一個「違反咗會出事」嘅真實例子，寫入筆記。
2. 對照你現有嘅 Muse 規則（AGENTS.md／記憶），列出已涵蓋同未涵蓋嘅 principles。
3. 揀 1 條你最想加俾 Muse 嘅 principle，寫一句你會點樣同佢講（之後綜合課會真係加）。

### 挑戰練習

揀一條你未有嘅 principle，寫成一句俾 Muse 嘅規則（幾時觸發、要做咩、唔准做咩），真係加落你嘅規則檔，一個星期後返嚟睇有冇改變行為。

## 自測（參考答案）

**問：encode-lessons-in-structure 係咩意思？點解佢係唯一嘅 meta principle？**

答：教訓要編碼入結構（skill、規則、自動檢查）而唔係靠 agent 記住。佢係 meta，因為佢管嘅係其他所有原則點樣沉澱同進化。

**問：subtract-before-you-add 同 minimize-reader-load 分別針對咩 AI 毛病？**

答：前者針對 AI 傾向不斷加 code／功能而唔刪舊嘢；後者針對產出令讀者（人同下一個 agent）要花好多力先明。兩者都係「少即是多」嘅具體化。

**問：Guard-the-context-window 同 delegation 有咩關係？**

答：分工嘅其中一個目的就係保護 context：將查證、大量閱讀呢啲工作交俾 subagent，主線只收結論，context 唔塞爆，判斷力先維持到。

## 自查清單

- [ ] 我講得出五組 principles 各自管咩。
- [ ] 我識用 subtract-before-you-add 同 minimize-reader-load 檢查產出。
- [ ] 我知教訓要 encode 入結構先算學到。
- [ ] 原則衝突嗰陣，我識按出錯代價決定優先次序。

## 語音講稿（全文）

歡迎收聽第三課，二十條 principles。呢啲係 agent 每次開工之前，要先讀嘅紀律。二十條分做五組，core 有九條，architecture 有五條，verification 有三條，delegation 有兩條，meta 就得一條。Core 講嘅係點諗嘢，主線係先減後加、先諗地基、為讀者減輕負擔，仲有做槓桿，唔好做苦力。Architecture 講點樣起得穩，例如守好邊界、善用 type system。Verification 就係信任機制嘅心臟，下一課會專門講。Delegation 講點分工，保護 context window，同埋唔好成日等用家覆先至郁。最後 meta 嗰一條好關鍵，叫做 encode lessons in structure，意思係學到嘅教訓，要寫入結構入面，例如 skill、規則或者自動檢查，唔可以靠 agent 記住就算。點解呢課重要呢？因為 playbook 係流程，principles 先至係判斷力。Agent 遇到 playbook 冇寫明嘅情況，就要靠 principles 去做決定。你唔使背晒二十條，但要識得喺佢做錯決定嗰陣，指出佢違反咗邊一條。應用方面，你現有嘅規則入面，其實已經有類似嘅嘢。對照吓邊啲你已經有，邊啲未有，邊啲同你嘅做法有衝突，咁就最實際喇。深入補充，識背二十條名唔等於識用，要識嘅係 agent 做錯決定嗰陣，你指出佢違反邊一條。最實用嘅兩條，係 subtract before you add，加新嘢之前先諗刪咩；同埋 minimize reader load，產出要為讀者減負，結論行先，唔好將思考過程當報告。原則之間有時會衝突，例如唔好成日等用家覆，同你嘅批准偏好就有張力。嗰陣按出錯代價決定邊條優先，唔好俾 agent 自己估。仲有，同一錯誤犯第二次，唔好淨係鬧，要將教訓寫入規則或者自動檢查，先算處理完。對照你現有規則，你已經有好多條，缺嘅可能係先減後加，同保護 context window，嗰兩條就係你下一步要加嘅嘢。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
