# 讓工作在你睡覺時進行

這是前面一切的回報。你信得過它會自我驗證的 agent，就是能放著讓它獨自處理難題的 agent。讓這件事安全的不是僥倖，而是可檢查的完成條件、隔離的 worktree 或雲端 agent，以及你早上可以稽核的決策紀錄。

![她在門口揮手道晚安，機器人讓工廠繼續運轉，其中一個在 BUILD LOOP ACTIVE 標示下更新牆上的 DECISION LOG 看板。](./images/overnight.jpg)

## 跑迴圈之前先贏得信任

你信不過的迴圈只會更快地生出沒檢查過的工作，而且爛攤子隨每次迭代加劇。放著它跑之前，確認它夠格：

- 你親手做過這個任務一次，或看著 agent 做過，所以知道好的結果長什麼樣。
- agent 擁有你自己會用的工具和訊號：驗證 skill、效能分析工具、log。
- 每個階段都證明自己的成果，並能在未達標時喊停整條線。
- 你讀過幾份對話紀錄，並把重複出現的失敗變成工具、skill 或檢查。

四項都成立才讓迴圈自主運作。在那之前，邊看邊跑。

## 整晚執行的約定

好的交接包含目標、完成條件、授權和退場機制，不需要很長：

```text
/poteto-mode 我要去睡了。在從 <base> 開出的全新 worktree 裡，把每個呼叫端遷移到新的剖析器。
完成的標準是舊呼叫端為零、所有剖析器 fixture 通過、舊 API 已刪除。
保留決策紀錄。commit 之前不用問我。
/loop 直到完成。如果幾個小時後真的卡死了，就停下來寫明原因。
```

逐行看每一句換到了什麼：

- 「我要去睡了」是覆寫整個工作階段的指示。agent 不再發問，持續前進。
- 「完成的標準是……」把目標變成每次迭代都能執行的檢查。
- 「從 `<base>` 開出的全新 worktree」避免這次執行和你開著的其他東西相撞。
- 「commit 之前不用問我」預先回答了 agent 原本會卡住等待的授權。
- `/loop` 是 Cursor 內建的喚醒機制，不是 pstack skill。[Autonomous run playbook](../../skills/poteto-mode/playbooks/autonomous-run.md) 用它在事件或定時心跳時重新檢查完成條件。
- 退場機制讓它在真正走進死路時停下並寫明原因，這勝過八小時的「創意重新詮釋目標」。

因為你是離開後才回來審查這份工作，`/poteto-mode` 會把它經由 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md) 處理，在寫任何程式碼前先設計執行階段，並接上決策紀錄。

若要刻意停止執行，叫 agent 暫停，或告訴它你即將離線或重啟 Cursor。[Pause safely playbook](../../skills/poteto-mode/playbooks/pause-safely.md) 會完成或撤回目前步驟、commit 一個進行中的檢查點，並寫下接續筆記。新對話透過 Session pickup playbook 依那份筆記接手。說「繼續」絕不會觸發暫停。

## 迴圈整晚在做什麼

```mermaid
flowchart TD
    A[檢查完成條件] --> B[做有根據的最小變更]
    B --> C[對照真實成品驗證]
    C --> D{有進展嗎？}
    D -->|有| E[Commit]
    D -->|沒有| F[捨棄]
    E --> G[記一列決策]
    F --> G
    G --> A
```

每次迭代：一個變更、一次檢查、一列紀錄。沒有幫助的變更就捨棄，不讓它留著搭便車。遇到停滯表示該換方向，不是停止，而完成條件絕不會為了宣告勝利而悄悄放寬。

## 早上的稽核

讓整晚的執行可以審查的是 [`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md)。每一列記錄時間、階段、決策、理由、證據指標和結果，存成 TSV 檔 `decisions.tsv`（多個執行共用目錄時則是 `.audit/<task-slug>.tsv`）。預設只留在本機。當工作夠有野心、審查者需要這條軌跡才能信任結果時，再 commit 它。

回來之後，要求以審查的形式報告：

```text
/show-me-your-work 跟我說你昨晚做了什麼
```

這個 skill 交回摘要前，會啟動一個不同模型家族的審查者閱讀軌跡和對話紀錄，回覆末尾有 Attention 章節，列出值得你仔細檢視的事項。先讀那一節，再看它指向的紀錄列。你稽核的是決策，不是重讀一整夜。

如果只要快速掌握狀態而不是稽核，在執行工作的那個對話中執行 [`/ketchup`](../../skills/ketchup/SKILL.md)。它只讀不寫，用白話告訴你自上一則訊息以來的變化，附上工作產生的截圖和小圖示。接著列出每個等你決定的事項（例如合併、核准或二選一），附上它的建議、證據和風險，讓你光看回覆就能決定。

## 當一晚要處理的是一整列工作

上面的約定把一個任務推到一個完成條件。有些夜晚裝的更多：一列彼此獨立的變更，或一整個大型計畫。兩個 playbook 和一個 skill 把同樣的信任擴大。

[Autopilot-full](../../skills/poteto-mode/playbooks/autopilot-full.md) 把一列獨立的 PR 跑到合併。每個 PR 有一個負責 agent，從實作一路帶到合併，且沒有負責者能憑自己的判定合併。一群全新的驗證者會檢查負責者程式碼就緒的 head。之後的 rebase 或小修正由一個全新驗證者檢查，只有新行為或大型新 diff 才會再召喚整群。只有針對實際要合併的 patch 給出的通過判定，才能授權合併：

```text
/poteto-mode 這個佇列全自動駕駛。各項目彼此獨立。我希望早上之前都合併完。
```

[Autopilot-stack](../../skills/poteto-mode/playbooks/autopilot-stack.md) 是不含合併的 Autopilot-full。你醒來看到已驗證的 PR，各有判定結果，由你自己審查和合併。只有當某個 PR 建立在另一個之上時才會堆疊。想在任何東西合併前親自過目時，選它而不是 Autopilot-full：

```text
/poteto-mode 用 autopilot 處理這五項變更，但不要合併。我早上自己合。
```

一整個大型計畫（例如跨許多套件的遷移）沒有專屬的 playbook。`/poteto-mode` 把大型或橫切的工作交給 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，由它設計一次嚴謹的執行：

```text
/poteto-mode 把每個套件遷移到新的 store。你負責到每一個都轉換完並合併。我一天會來看兩次。
```

## 平行執行多個專案

[Cursor Project](https://cursor.com/blog/projects) 給一個協調 agent 一條持久的對話串。協調者不寫程式，它指揮子代理，子代理預設在雲端執行，所以你闔上筆電工作仍會繼續。給協調者的提示詞以 `/poteto-mode` 開頭，它啟動的子代理就會遵循 playbook。它啟動的每個 agent 會先讀 [`worker.md`](../../skills/poteto-mode/worker.md)，因此 worker 會守住啟動時設定的標準、可逆的事自行決定而不問你，並開出可直接審查的 PR。

幾個有幫助的習慣：

- 每一塊工作給它自己的 Project，例如一個功能、一次遷移、一波效能改善或技術債清理。多個可以並行。
- 把相關對話拖進 Project，包括已完成的。它們會成為其中每個 agent 的脈絡。
- 每個 PR 合併前都給它一群驗證者，佇列交給 Autopilot-stack 或 Autopilot-full 處理。
- 要求協調者提出有資料支撐的計畫，並讓它在問你之前先用原型回答未解問題。

一個提示詞就能承載整個 Project，從研究到執行：

```text
/poteto-mode 重構這個儲存庫，讓架構對 agent 更友善。用 /correct 和 /architect 分析過去的 commit 和審查留言，找出 agent 在這裡最常犯的錯。用 /recall 從過去的對話取得脈絡。未解的問題用原型回答，不要問我。帶著有實際資料支撐的計畫回來。我核准後，用 autopilot-stack 或 autopilot-full 執行，並問我要用哪個。
```

## 讓迴圈自己啟動

上面每個迴圈仍然在等你啟動。排程或事件驅動的自動化拿掉了這一步。軟體維護可以拆成很適合這種做法的階段：分類回報、重現、修復、驗證修復。兩條規則讓這種產線保持可信：

- 每個階段都能喊停。分類可以判定回報屬於預期行為，重現可能重現不出來，修復者可以判斷變更風險太高。每一種結果都有價值，因為它阻止壞的工作進入下一階段，那裡要撤銷的代價更高。
- 每個階段都交出證據。重現階段附上故障狀態的截圖和影片，修復階段附上前後對照證明。人類在讀任何一行程式碼之前，就能確認 agent 修對了東西。

pstack 把這套做成一個預設未啟用的[自動化套件](https://github.com/cursor/plugins/blob/main/pstack/automations/benny/README.md)，處理 Slack 上的問題回報。一個自動化負責分類每則回報，另一個重現已確認的 bug，並可能準備一個小型草稿修復。要設定的話，讓 agent 讀它的 [`FOR_AGENTS.md`](https://github.com/cursor/plugins/blob/main/pstack/automations/benny/FOR_AGENTS.md) 並指定目標儲存庫。

**陷阱：** 時間長度不是完成條件。「花 4 小時做這個」沒給 agent 任何可檢查的東西，你醒來只會看到四小時的忙碌，而不是成果。給 `/loop` 一個能判定通過或失敗的條件。

下一頁：[用原則名稱引導方向](./08-principles.zh-TW.md)。
