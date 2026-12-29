# 透過 `/poteto-mode` 分派工作

`/poteto-mode` 是大門。你給它一個目標，它會從二十二個 playbook 中比對出一個，把該 playbook 的步驟複製到待辦清單，並在步驟需要時呼叫其他 skill。本頁讓你了解好的提示詞長什麼樣，以及實際上只需要寫多少。

![一名調度員扳動轉轍桿，引導手搖車上的機器人駛向亮燈的閘門；上方是 /poteto-mode 發車看板，列著 BUG FIX、FEATURE 和 INVESTIGATION。](./images/router.jpg)

## 你的提示詞會經歷什麼

```mermaid
flowchart TD
    A[你的提示詞] --> B[poteto-mode]
    B --> C[讀取 Principles 章節]
    C --> D{比對任務類型}
    D -->|唯讀提問| E[Investigation]
    D -->|缺陷| F[Bug fix]
    D -->|新行為| G[Feature]
    D -->|只改結構| H[Refactoring]
    D -->|實測到的緩慢| I[Perf issue]
    D -->|大型工作或無相符項目| J[figure-it-out]
    E --> K[驗證並回報]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

圖中是常見路徑。另外還有針對指標做爬山式最佳化、診斷執行期症狀與擷取的 trace、原型、視覺一致、撰寫與評測 skill、自主執行、開 PR、把 PR 或 PR 堆疊顧到可合併、出貨已驗證的堆疊、以 autopilot 處理 PR 佇列或堆疊、接手工作階段、安全暫停、多階段計畫，以及清理 worktree 等 playbook。完整清單在 [playbook 目錄](../../skills/poteto-mode/playbooks/)。

## 直接說目標，不必行禮如儀

你不用寫規格書。說出哪裡壞了或你想要什麼，再加上任何能幫 agent 省時間的已知資訊：

```text
/poteto-mode 使用者在重試之後收到兩則通知。先重現，再修復並驗證。
```

這是一個 Bug fix 提示詞。「先重現」是實質的限制條件，不是客套話，playbook 會遵守。你會看到待辦清單填滿 Bug fix 的步驟。

## 提示詞裡該放什麼

有用的提示詞最多包含五樣東西，每樣一句話就夠：

- **目標。** 說哪裡有問題，或你想要什麼。
- **完成檢查。** 它必須能判定通過或失敗。「把它改好一點」和「花一小時弄一下」都不算檢查。
- **你想看到的證明。** 要求看真實的指令輸出、操作流程的影片、實際存下的值，或前後對照的數字。
- **你已經知道的事。** 症狀、重現步驟、一行 log 或一個連結，都能讓 agent 省下一次搜尋。
- **真正的限制。** 「先重現」、「先不要改任何程式碼」、「行為零變更」、「繼續之前讓我審查」，每一句都會改變 agent 的做法。

這是一個五項俱全的提示詞：

```text
/poteto-mode 從昨天部署之後，CSV 匯出會漏掉最後一列。失敗的工作 ID 是 4812。先重現，再修。完成的標準是 6 萬列的 fixture 能匯出每一列。給我看修復前後的列數。
```

有兩樣東西值得省略：

- **做法。** 說要達成什麼，給 agent 空間找出比你會選的更好的路。列一串 skill 也是同樣道理，見下面的陷阱。
- **你對原因的推測（一開始先別說）。** 說出猜測會把搜尋範圍縮到你指的地方。先讓 agent 重述問題，再分享你的直覺。

面對雜亂的回報，例如很長的討論串或模糊的 bug，把重述當成第一步：

```text
/poteto-mode 讀一下這個討論串。用你自己的話、淺白地重述背後的問題。先不要改任何程式碼。
```

理解錯誤會在重述中現形，那時還沒寫任何程式碼。在那裡糾正，只花你一則訊息，而不是一次錯誤的修復。如果只要重述、不要任何 playbook，執行 [`/in-your-own-words`](../../skills/in-your-own-words/SKILL.md)。它會重述 agent 認為你的目標是什麼，以及你想解決什麼問題。

不確定提示詞有沒有瞄準時，送出前先用 [`/sharpen`](../../skills/sharpen/SKILL.md) 處理一下：

```text
/sharpen 為 v2 設定格式寫一份遷移指南。
```

agent 會說明：頂尖專家會做而你沒要求的事、他們會從哪些最原始的素材著手、會用哪些方法與工具，以及除了你和 agent 之外，還有什麼能證明結果正確。然後它改寫你的提示詞，要求的正是這些，更深入但不更龐大。改寫版會要求 agent 對能用實驗定案的選擇做原型，並依觀察結果建議一個選項，產品與偏好上的選擇則留給你。它不會執行任務本身。讀過改寫版之後再送出，例如搭配 `/poteto-mode`。

當你說不出自己在追求什麼，先對你的描述和檔案執行 [`/reframe`](../../skills/reframe/SKILL.md)：

```text
/reframe 設定頁有些欄位會立即儲存，有些要按送出才儲存，使用者常常遺失修改內容。
```

agent 會給出 8 到 12 個專家術語，依各自對你建構內容的影響程度排序。每個術語都附上它指稱你描述中的哪一部分、一個使用它的真實專案（連結經過查證），以及它讓你能向 agent 提出什麼要求。它也會從 2 或 3 個以不同名稱解決過同一問題的鄰近領域借用術語，並指出每個類比在哪裡不成立。接著用這些新詞改寫你的描述。把改寫版送出，或再對它執行 `/sharpen`。

## 追問要簡短

當對話已經帶有脈絡，提示詞可以縮到幾乎沒有。以下任何一句都夠了：

```text
/poteto-mode 做吧
```

```text
繼續
```

```text
一直做到完成
```

簡短之所以行得通，是因為結構由 playbook 掌握，而自訂模式讓 `/poteto-mode` 每一輪都留在脈絡中。啟用方式見[設定 pstack](./01-setup.zh-TW.md#執行第一個任務)。你的話傳達意圖，skill 負責嚴謹。

## 用「新任務」切換工作

長對話會累積上一個任務的脈絡。換主題時要講出來：

```text
/poteto-mode 新任務。查出為什麼快取項目在登出後仍然存在。先不要改任何程式碼。
```

「新任務」告訴 `/poteto-mode` 重新比對，而不是延續先前的 playbook。「先不要改任何程式碼」把這次固定在 Investigation。少了這兩句，正在 Feature 中途的模式往往會把你的問題當成功能的下一步。

## 平行工作各給一台機器

如果你在同一台電腦上對同一個儲存庫跑多個 agent，它們會搶工作目錄、連接埠和建置輸出。最乾淨的隔離方式是[雲端子代理](https://cursor.com/docs/subagents#cloud-subagents)。每一個都有自己的 VM 和分支，可以安裝相依套件、執行你的應用程式並錄下結果影片，完全不碰你的機器。在任務前輸入 `/in-cloud`，或請父對話把工作交給雲端子代理。

工作必須留在本機時，一開始就要求用 worktree：

```text
/poteto-mode 新任務。在一個全新的 worktree 裡從 <base> 開分支，然後把剖析器的變更移植過去。
```

每個任務有自己的分支和 worktree，agent 就不會互相踩到檔案。worktree 會吃磁碟和機器資源，所以一台筆電同時只能跑少數幾個。[開 PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 處理程式碼變更時本來就在 worktree 中作業，所以通常只有在特定基底或位置很重要時才需要特別說。

worktree 會越積越多。磁碟吃緊時，問它：

```text
/poteto-mode 什麼東西吃掉我的磁碟？把可以安全清掉的 worktree 清掉。
```

[清理 worktree playbook](../../skills/poteto-mode/playbooks/worktree-cleanup.md) 會依合併狀態、未 commit 的工作，以及哪些對話仍在使用，替每個 worktree 分類。它只刪除這些證據判定可刪的部分，遇到含有未 commit 工作的項目會停下來讓你決定。

## 讓它繼續跑

要離開時，說清楚什麼叫完成，然後就走：

```text
/poteto-mode 我要離開一下。一直做到遷移檢查回報舊呼叫端為零。記錄你的決策。
```

需要你事後審查的工作會經由 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，它會設計執行階段，並保留 [`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 決策紀錄。完整的整晚執行約定見[讓工作在你睡覺時進行](./07-overnight.zh-TW.md)。

**陷阱：** 不要在提示詞裡逐一列舉 skill（「用 /architect，再用 /arena，再用 /interrogate……」）。playbook 本來就排好順序了，手寫的順序通常會打亂或漏掉 playbook 原本會保留的步驟。只有想覆寫某個特定選擇時才指名 skill。

完整的分派規則請讀 [`poteto-mode`](../../skills/poteto-mode/SKILL.md) 本身。

下一頁：[理解程式碼](./03-understand.zh-TW.md)。
