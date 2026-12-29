# 打造你自己的版本

poteto-mode 是某一個人的風格。底下的 playbook、分派機制和模型角色，搭配你的風格一樣好用。本頁涵蓋：產生個人模式、從工作階段擷取教訓、修正儲存庫讓 agent 不再重複犯錯、精簡給 agent 看的文字、撰寫聚焦的 skill，以及在信任 skill 修改前先測試。

起步要比你想的更小。第一天不需要很多 skill，甚至不需要整個外掛。用白話下提示詞、觀察 agent 在哪裡失敗，當同樣的失敗出現第二次，再加一個 skill 或檢查。

## 用 `/automate-me` 產生自己的模式

```text
/automate-me
```

你不用描述自己的風格，因為 [`/automate-me`](../../skills/automate-me/SKILL.md) 會從你的歷史紀錄中讀出來。它在目前工作區中挖掘你近期的對話紀錄，找出反覆出現的偏好（你喜歡什麼樣的回覆、委派、驗證、程式碼、文字和流程），再問你哪些模式真的是你。它透過 Cursor 內建的 `create-skill` 流程起草 `.cursor/skills/<your-name>-mode/SKILL.md`，讓草稿跑過 [`/unslop`](../../skills/unslop/SKILL.md)，並從 worktree 開 PR，讓你像審查其他變更一樣審查它。

習慣有所改變時，再跑一次：

```text
/automate-me 用上次修改之後的所有紀錄更新我的模式 skill
```

更新模式只挖掘 skill 上次變更之後的歷史。你沒有推翻的規則會保留，有新證據的會修訂，只有出現新模式才新增章節。

## 用 `/reflect` 擷取工作階段的教訓

剛做完一個讓你學到東西的任務時，執行：

```text
/reflect 這次花太久了。把學到的東西記下來，下次執行不要重蹈覆轍。
```

[`/reflect`](../../skills/reflect/SKILL.md) 讀取對話紀錄，只保留會改變未來 agent 做事方式的教訓，並把提議分類為 `Accepted`、`Rejected` 和 `Backlog`。任何 skill 變更前都會等你核准。只有當提議會改變未來某個決定時才核准。一次奇怪的工作階段只是軼事，不是規則。

## 用 `/correct` 修正環境

當你一再為同樣的錯誤糾正 agent，修正應該放在儲存庫裡，而不是你的下一則提示詞。依牢靠程度排序各種選項：

1. 用架構或更好的資料結構，讓錯誤不可能發生。
2. 用型別擋下，或用錯誤訊息會指出修法的 lint 或 CI 檢查擋下。
3. 用測試抓到。
4. 寫成文件或 agent 規則。agent 略過規則時沒有任何東西會失敗，所以排最後。

人工審查不在清單上。審查者必須在每個 PR 上抓同一個錯，正是這裡要解決的問題。[`/correct`](../../skills/correct/SKILL.md) 負責做這件事：

```text
/correct agent 一直直接呼叫資料庫 client，而不是走 repository 層
```

它讀取近期的 commit、revert、審查留言，以及解釋變通做法的註解，再把錯誤歸類。某一類發生兩次才算數。它對最常見的類別逐一修正，一類一個 commit，在可行的最高層級處理，並證明每個新檢查在過去某個真實錯誤上會失敗。它也在 agent 指示檔中維護一張表，把每條規則和強制執行它的機制配對，讓沒有任何機制強制的規則以重複出現的形式浮現。回覆會列出每個類別的證據、選擇的層級，以及更高層級為何行不通。

不帶參數執行時，它會自己從歷史中找出類別。`/reflect` 和 `/correct` 分工：`/reflect` 根據一次工作階段改善 skill，`/correct` 修改儲存庫讓某類錯誤無法復發。當修法是新增邊界時，搭配 `/architect`。[平行執行多個專案](./07-overnight.zh-TW.md#平行執行多個專案)有一個在整個儲存庫上同時做這兩件事的提示詞。

## 用 `/no-prose` 精簡給 agent 看的文字

```text
/no-prose
```

[`/no-prose`](../../skills/no-prose/SKILL.md) 稽核範圍內給 agent 看的非結構化 Markdown（`AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**` 和架構文件），把可機械化強制的主張編碼成程式碼、型別、lint 或測試，並刪除程式碼或既有檢查已經強制的主張。若還有文字留下，它會依照 [Eval playbook](../../skills/poteto-mode/playbooks/eval.md) 做三組盲測消融，刪除任何達不到事先登記的保留門檻的文字。

`/correct` 和 `/no-prose` 分工：`/correct` 從重複發生的 agent 錯誤出發並編碼修法；`/no-prose` 由上而下稽核既有文件、規則和 skill，刪除通不過盲測消融的文字。

## 撰寫聚焦的 skill

當你已經知道想固化的工作流程：

```text
/poteto-mode 寫一個用來驗證這個儲存庫資料庫遷移的 skill
```

撰寫 skill 會對應到[撰寫或修改 skill 的 playbook](../../skills/poteto-mode/playbooks/authoring-a-skill.md)，它透過 Cursor 內建的 `create-skill`、驗證 frontmatter 和連結，再經由開 PR playbook 出貨。給 agent 看的文字標準比給人看的更高，因為一句沒用的話會變成某個未來 agent 遵循的指示。讓 playbook 把關這個標準，不要徒手寫 `SKILL.md`。

兩種特殊情況各有產生器。必須操作應用程式並證明行為的 skill 是驗證 skill，改用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 和 [`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md)。用模型檢查器、證明或其他驗證器檢查程式碼某項性質的 skill 是形式驗證 skill，改用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 和 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。兩種在[驗證與出貨](./06-verify-and-ship.zh-TW.md#用形式驗證-skill-證明性質)中都有說明。

## 用 `/technical-writing` 依標準寫文件

skill 不是你唯一出貨的文字。對於文件、RFC、README、PR 說明和 commit 訊息：

```text
/technical-writing 審查 readme 的變更
```

[`/technical-writing`](../../skills/technical-writing/SKILL.md) 套用分層標準，目標是讓疲憊的工程師讀一次就懂。它先決定文件的模式（教學、操作指南、參考或解說），再逐句處理：誰做什麼、一句一個意思、不能有兩種讀法。用它審查你或 agent 剛寫的東西，或在要求產出文件時一開始就指名。

## 用盲測檢驗 skill 修改

修改 skill 會影響之後每一次工作階段，所以要把它當實驗來測試。採用別人的 skill 也一樣。留下它之前，先確認它讓 agent 在你的工作上表現更好。

```text
/poteto-mode 對這個 skill 修改跑 eval playbook。兩個版本用相同任務，候選者保持盲測。
```

當某個 skill 一直失準，而你知道它該怎麼做時，在同一個任務中修改並測試：

```text
/poteto-mode 更新審查用的 skill，讓它標出缺少的遷移，並對這項修改做 eval。
```

一開始就要求 eval，能讓修改保持誠實。根據一次糟糕工作階段寫出的修正，容易過度貼合那次情況，多次修改後 skill 就會漂移。eval 能在出貨前抓到漂移。

[Eval playbook](../../skills/poteto-mode/playbooks/eval.md) 圍繞著一種失效模式設計：觀察者效應。知道自己在被評測的 agent 行為會不同。所以候選 agent 在淨化過的目錄中拿到看起來很自然的任務，絕不出現「eval」或「candidate」字眼，也不知道彼此存在。一位裁判以中性代號為所有輸出評分，是否遵循指引鏈則依每個候選實際讀了哪些檔案評定，而非依它的說法。

接受判定之前，自己讀過每一份輸出。如果你和裁判意見不同，先懷疑評分準則，再懷疑自己的判斷。

## 用 `/make-bot-ui` 建立 bot 介面

有一個情境型 skill 是給 Grok Bot 使用者的。[`/make-bot-ui`](../../skills/make-bot-ui/SKILL.md) 建一個小頁面，上面的按鈕透過 webhook routine 喚醒 bot。例如，你可以滑動瀏覽審查佇列，每滑一下就請 bot 處理該項目。你機器上的伺服器保管 webhook 的 sender key，所以金鑰永遠不會到瀏覽器或對話裡。這個 skill 也涵蓋如何透過 Tailscale 對外提供頁面。

**陷阱：** 不要因為某個 skill 表現異常就在任務中途修改它。另開一個 PR 修它，讓任務繼續進行。混在功能工作裡出貨的 skill 修改，審查時看不見，也無法評測。

下一頁：[實用範例與常見陷阱](./10-recipes-and-pitfalls.zh-TW.md)。
