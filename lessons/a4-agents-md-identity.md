# 第 11 課 · agents.md：俾 bot 定身份、角色同邊界

- 課程：pstack 同 Antigravity 深入學習
- 分類：Antigravity
- 學習時間：約 35 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/a4-agents-md-identity.mp3（約 2:38）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/a4-agents-md-identity.html

## 學習目標

識得寫一份 agents.md：每個角色負責咩、唔負責咩、點交接。

## 必學重點

- 分角色嘅理由係專注：一個 agent 同時做 architect、coder、tester、部署，會混亂同自相矛盾。
- 角色定義四要素：負責、唔負責、產出、交接同完成準則；缺一都唔完整。
- 交接要有固定位置（例如 production_artifacts），唔靠對話傳嚟傳去，先審計到。
- Bot 身份同真人身份分開：自己嘅角色同權限，唔借真人帳戶做嘢。
- 角色係工作合約唔係扮演：人設唔提升能力，範圍同驗證準則先會。

## 核心概念

### 點解要分角色

Pipelines codelab 嘅理由好直接：叫一個 AI 同時做 architect、coder、tester、deployment lead，佢會混亂。agents.md 將團隊身份集中定義：Product Manager（@pm）只管大局、寫 Technical_Specification.md；Engineer 只管 code generation；QA 只管 bug fixing；仲有 DevOps。每個角色專注一件事。

### 身份唔止係個名

一個好嘅角色定義包含：負責範圍、唔負責咩、產出咩檔案、交俾邊個、用咩準則判斷做完。Codelab 用 production_artifacts/ 做交接資料夾、app_build/ 隔離真正嘅 app code——交接有固定位置，唔靠對話傳嚟傳去。

### Bot 身份同真人身份分開

你之前問「點樣定一個 bot 嘅身份」——原則係：bot 有自己嘅角色定義同權限邊界，唔好借用真人嘅身份同帳戶做嘢。身份定義寫得越清楚，權限先至收得越準，出事嗰陣先知邊個環節出問題。

### 角色係約束，唔係扮演

俾 agent 一個「資深工程師」嘅人設唔會令佢叻啲；俾佢明確嘅負責範圍、產出格式同驗證準則先會。agents.md 寫嘅係工作合約，唔係角色扮演劇本。

## 點解重要

身份同邊界係你之前明確想學嘅嘢。呢課俾你一個可操作嘅寫法，唔係抽象討論。

## 應用喺你嘅 workflow

你嘅 adpc-muse 其實已經有 coordinator／worker 分工——嗰個就係 agents.md 思想嘅實例。諗吓你其他流程：起 space 嗰陣邊個係 PM（你）、邊個係 builder、邊個係 verifier？寫低嚟，你會發現有啲角色而家係缺席嘅（通常係 verifier）。

## 常見伏位

### 俾人設唔俾邊界

寫「你係資深工程師」冇用；要寫負責咩、唔准做咩、產出咩格式。

### 冇 verifier 角色

最常缺席嘅角色係 verifier，結果 builder 自己評自己。分工嗰陣第一個要定嘅係邊個檢查。

### 角色權限同身份唔綁定

Verifier 如果可以改檔，就唔係獨立檢查。身份、權限、證據要綁埋。

## 決策規則

- 當設計任何多 agent 流程 → 先定 verifier 係邊個、只讀定可寫，先至定 builder。
- 當角色之間要交接 → 定固定交接位置同格式，唔靠對話傳。
- 當Bot 要對外做嘢 → 用 bot 自己身份同權限，唔借真人帳戶；出事先追溯到。

## 實作例子

### 例子：起 space 嘅角色表

PM 係你：定需求同收貨標準。Builder：起 space，產出係可運行嘅 space 加建造報告。Verifier：fresh agent，只讀，對照需求逐項查，產出係問題清單。Publisher：推公開版，要你批准。寫低呢張表，你會發現以前 verifier 同 publisher 經常係 builder 兼任，嗰度就係質素漏洞。

## 動手練習

1. 為你一個真實流程（例如起新 space）寫一份迷你 agents.md 草稿：至少 3 個角色，每個寫負責／唔負責／產出／交接。
2. 檢查你現有流程邊個角色缺席，寫低缺席嘅後果同點補。
3. 跟 pipelines codelab 嘅結構，喺一個練習 project 建 .agents/agents.md 同 production_artifacts/、app_build/（未裝 Antigravity 嘅話先喺紙上／檔案度寫好草稿）。

### 挑戰練習

為你一個真實流程寫一份迷你 agents.md：至少三個角色，連權限表。之後真係跟住行一次，記錄邊個角色邊界最含糊，要點改。

## 自測（參考答案）

**問：agents.md 入面每個角色至少要定義邊四樣嘢？**

答：負責範圍、唔負責咩、產出咩（檔案／格式）、交俾邊個同點判斷做完。

**問：點解話角色定義係「工作合約」唔係「角色扮演」？**

答：人設唔會提升能力；明確嘅範圍、產出同驗證準則先會約束行為、令交接同審計可行。

**問：點解 verifier 嘅權限要只讀？**

答：可以改檔嘅 verifier 會順手修埋問題，掩蓋 builder 嘅錯誤，檢查就唔獨立。只讀先至逼佢報告問題，修復由 builder 做，責任分明。

## 自查清單

- [ ] 我識寫角色定義四要素。
- [ ] 我知 verifier 要獨立而且權限要綁定。
- [ ] 交接要有固定位置同格式。
- [ ] Bot 身份同真人身份要分開。

## 語音講稿（全文）

歡迎收聽第十一課，agents.md，點樣俾 bot 定身份、角色同邊界。點解要分角色呢？因為叫一個 AI 同時做 architect、coder、tester 同部署，佢好容易混亂。Agents.md 就係將團隊身份集中定義，Product Manager 只管大局同寫規格，Engineer 只管寫 code，QA 只管搵 bug，仲有 DevOps，各自專注一件事。身份唔止係一個名咁簡單。一個好嘅角色定義，要寫明負責咩、唔負責咩、產出咩檔案、交俾邊個，同埋用咩準則判斷做完。交接要有固定位置，唔好靠對話傳嚟傳去。仲有一個原則，bot 要有自己嘅角色定義同權限邊界，唔好借用真人嘅身份同帳戶做嘢。身份寫得越清楚，權限先收得越準，出事嗰陣先知邊個環節出問題。記住，角色係約束，唔係扮演。俾佢一個資深工程師嘅人設，唔會令佢叻啲；俾佢明確範圍、產出格式同驗證準則，先至會。應用方面，你嘅 adpc-muse 已經有 coordinator 同 worker 分工，嗰個就係 agents.md 思想嘅實例。諗吓你其他流程，邊個係 PM、邊個係 builder、邊個係 verifier，好多時缺席嘅，正正就係 verifier 呀。深入補充，俾人設唔俾邊界係冇用嘅，寫你係資深工程師，唔會令佢叻啲；要寫負責咩、唔准做咩、產出咩格式、交俾邊個。最常缺席嘅角色係 verifier，結果 builder 自己評自己。設計任何流程，第一個要定嘅，係邊個檢查，同埋佢係只讀定可寫。Verifier 如果可以改檔，就會順手修埋問題，掩蓋 builder 嘅錯誤，檢查就唔獨立。交接要有固定位置同格式，唔好靠對話傳嚟傳去，先審計到。Bot 要用自己身份同權限，唔好借真人帳戶，出事先追溯到邊個環節出問題。記住，角色係工作合約，唔係角色扮演呀。

## 教材來源

- [Google Codelab：Autonomous Developer Pipelines（agents.md + skills.md）](https://codelabs.developers.google.com/autonomous-ai-developer-pipelines-antigravity)
