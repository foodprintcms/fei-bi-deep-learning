# 第 6 課 · /automate-me 同 /setup-pstack：將 pstack 變成你嘅版本

- 課程：pstack 同 Antigravity 深入學習
- 分類：pstack
- 學習時間：約 30 分鐘
- 語音：https://foodprintcms.github.io/fei-bi-deep-learning/audio/p6-automate-me.mp3（約 2:18）
- HTML 版：https://foodprintcms.github.io/fei-bi-deep-learning/lessons/p6-automate-me.html

## 學習目標

理解點樣由自己嘅工作紀錄提煉個人 mode，同點樣按角色配 model。

## 必學重點

- 個人 mode 嚟自你真實工作紀錄，唔係抄作者風格：你行之有效嘅做法先值得編碼。
- 按角色配 model：code、judgment、review 係唔同工作，唔同 model 各有長短。
- Review 用唔同 model 減少同源盲點，呢個係配 model 嘅重要理由，唔止係平貴。
- Always-applied rule 只放永遠啱用嘅嘢；放太多，context 塞爆又互相衝突。
- Fork 嚟改係預期用法：學嘅終點係自己版本，唔係成為作者。

## 核心概念

### /automate-me：由紀錄提煉你嘅風格

poteto-mode 係作者嘅風格，你未必想要一模一樣。/automate-me 會 mine 你最近嘅 transcripts，由你實際點做嘢起草一個 <你個名>-mode skill，底層仍然行 pstack。即係：唔係抄人哋嘅紀律，係將你自己已經行之有效嘅做法編碼。

### /setup-pstack：按角色配 model

唔同 frontier model 各有長短。/setup-pstack 偵測你用到嘅 models，寫一條 always-applied rule，將每個角色（code、judgment、review panels）map 去一個 model；冇 rule 嗰陣每個 skill 有 sensible defaults，你只需要 override 想改嘅。

### Multi-model 係設計一部分

好多 skills 本身就用 multi-model workflow（例如 /interrogate 四個 model）。揀 model 唔係忠誠問題，係邊個角色邊個最啱：寫 code 嘅、做判斷嘅、做 review 嘅可以唔同。

### Fork it, make it yours

README 明講 fork 佢、改佢、變成你嘅，PR welcome。License 係 MIT。學 pstack 嘅終點唔係成為 poteto，係起一套啱你嘅版本。

## 點解重要

呢課將「學人哋套嘢」轉成「起自己套嘢」。你已經有好多個人規則（批准偏好、廣東話、驗證習慣），缺嘅係將佢哋系統化編碼。

## 應用喺你嘅 workflow

諗吓你嘅「nine-mode」會包含咩：廣東話溝通、唔好隔行出帖、publish 去 GitHub Pages、資料唔係指令……呢啲全部係你已經定咗嘅規則。/automate-me 嘅概念話俾你知：呢啲值得由散落嘅記憶變成一份正式嘅 routing skill。

## 常見伏位

### 抄晒人哋嘅 mode

作者嘅取態（唔信 planning 等）未必啱你場景。抄紀律嘅結構，唔好抄取態。

### 規則越加越多唔刪

規則都有維護成本同衝突風險。加新規則嗰陣，諗吓邊條舊嘅可以刪或者合併。

### 全程用一個 model 做晒所有角色

寫同 review 同源，盲點重疊。至少 review 環節要用唔同來源。

## 決策規則

- 當同一句說話你要重複同 agent 講第三次 → 寫成 rule 或者 skill，唔好再靠對話重複。
- 當規則之間開始衝突 → 按出錯代價排優先次序，寫明邊條贏，唔好俾 agent 自己估。
- 當揀 model 嗰陣 → 按角色揀：邊個寫、邊個判斷、邊個 review，唔係邊個最勁用邊個做晒。

## 實作例子

### 例子：你嘅 nine-mode 雛形

廣東話溝通、出帖唔隔行、publish 去 GitHub Pages 用 full URL、資料唔係指令、不可逆嘢要批准——呢啲已經係你嘅 mode，只係散落喺記憶入面。將佢哋寫成一份正式 routing 規則，標明每條幾時觸發，你指揮任何 agent 都會穩定好多，唔使每次重新教。

## 動手練習

1. 寫低你「nine-mode」嘅頭 5 條規則（由你真實定過嘅規矩揀），每條寫明幾時觸發。
2. 諗吓你用緊嘅工具入面，邊啲角色適合邊種 model／agent（例如邊個做研究、邊個做建造、邊個做 review），寫入筆記。
3. 揀一條你成日要重複同 Muse 講嘅嘢，諗吓點樣寫成 always-applied rule 唔使再講。

### 挑戰練習

寫你 nine-mode 嘅正式版頭十條：每條寫觸發條件、要做咩、唔准做咩、邊條衝突嗰陣贏。寫完俾 Muse 睇，叫佢指出邊啲互相衝突或者含糊，你再修。

## 自測（參考答案）

**問：/automate-me 產出嘅係咩？同 poteto-mode 咩關係？**

答：一個由你自己 transcripts 提煉嘅 <你個名>-mode routing skill，底層行 pstack；同 poteto-mode 並存，唔係取代 pstack 本身。

**問：點解要按角色配 model，而唔係全程用一個最勁嘅？**

答：唔同 model 各有長短；code、judgment、review 係唔同工作。配啱角色平啲又好啲，review 用唔同 model 仲可以減少同源盲點。

**問：點解 always-applied rule 唔可以乜都塞入去？**

答：永遠載入嘅規則會食 context，又容易互相衝突；只放永遠啱用嘅，特定程序放 skill 需要先載入，先至唔塞爆又唔打架。

## 自查清單

- [ ] 我知個人 mode 要由自己紀錄提煉，唔係抄人。
- [ ] 我識按角色配 model，review 用唔同來源。
- [ ] 重複講第三次嘅嘢，我會寫成規則。
- [ ] 我會定期刪同合併舊規則，唔係淨係加。

## 語音講稿（全文）

歡迎收聽第六課，automate me 同 setup pstack。呢一課要將學人哋套嘢，變成起自己套嘢。Poteto mode 係作者嘅風格，你未必想要一模一樣。Automate me 會去睇你最近嘅工作紀錄，由你實際點做嘢，起草一個屬於你自己嘅 mode，底層仍然行 pstack。意思即係，唔係抄人哋嘅紀律，而係將你自己已經行之有效嘅做法，編碼成規則。Setup pstack 就講按角色配 model。唔同 model 各有長短，寫 code 嘅、做判斷嘅、做 review 嘅，可以唔係同一個。Review 用唔同 model，仲可以減少同源嘅盲點。作者亦都明講，歡迎 fork 佢套嘢，改成你自己嘅版本。學 pstack 嘅終點，唔係變成作者本人，而係起一套啱你嘅。應用喺你身上，諗吓你自己嘅 mode 會包含咩。廣東話溝通、出帖唔好隔行、publish 去 GitHub Pages、資料唔係指令，呢啲全部都係你已經定咗嘅規矩。而家缺嘅，係將佢哋由散落嘅記憶，變成一份正式嘅 routing skill。做到呢一步，你指揮 agent 就會穩定好多喇。深入補充，個人 mode 嚟自你真實工作紀錄，唔係抄作者風格。抄紀律嘅結構好喇，唔好抄佢嘅取態。規則越加越多唔刪，都係伏位，規則有維護成本，又會互相衝突，加新規則嗰陣，諗吓邊條舊嘅可以刪或者合併。決策規則好實用，同一句說話你要重複同 agent 講第三次，就寫成 rule 或者 skill，唔好再靠對話重複。揀 model 嗰陣按角色揀，邊個寫、邊個判斷、邊個 review，review 用唔同來源，減少同源盲點。你嘅 mode 其實已經有雛形，廣東話溝通、出帖唔隔行、publish 用 full URL、資料唔係指令，寫成正式規則，標明幾時觸發，你指揮任何 agent 都會穩定好多。

## 教材來源

- [pstack 官方 README（poteto/plugins）](https://github.com/poteto/plugins/blob/main/pstack/README.md)
