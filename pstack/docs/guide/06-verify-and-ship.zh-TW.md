# 驗證結果並開 PR

「編譯過了」不是證據。[Prove It Works 原則](../../skills/principle-prove-it-works/SKILL.md)讓 agent 在回報成功前檢查真實成品，而你的工作是讓「真實成品」可以被檢查。本頁涵蓋：明訂完成條件、審查量測數字、為你的應用程式產生驗證 skill、形式驗證測試很少觸及的性質、開 PR，以及一路推到合併。

在多數 agent 工作中，驗證是最慢的一步，因為它通常要等人。讓 agent 有能力自己驗證，你就不再是瓶頸。略過驗證，多跑幾個 agent 只會讓你多出更多沒檢查過的工作要審。

![一架原型飛機飛過真實的測試航線，她用碼錶計時，機器人負責錄影和逐項核對；終端機顯示 verify: pass, evidence: captured。](./images/verification.jpg)

## 一開始就講明完成條件

在第一個提示詞中寫下什麼叫完成，用什麼措辭都行：

```text
/poteto-mode 幫這個指令加上 JSON 輸出。文字輸出逐位元組相同、JSON 能解析、兩者都對範例專案實際執行。給我看證據。
```

這下 agent 有三項可以執行的檢查，而不是一種要去滿足的感覺。回覆裡應該帶有確切的指令和輸出。如果某項檢查跑不了，好的回覆會說「無法確定」。自信滿滿卻沒有證據的回覆是警訊。

依變更類型搭配檢查：

- CLI 變更：執行真正的指令。
- UI 變更：在執行中的應用程式裡走一遍改過的流程。若必須與參考畫面像素級一致，[Visual parity playbook](../../skills/poteto-mode/playbooks/visual-parity.md) 會把截圖和凍結的基準做 diff，而不是用肉眼判斷。
- 剖析器或遷移：重放一份存下來的輸入。
- 效能變更：比較前後的 profile。
- 儲存層變更：把寫入的值讀回來。

要求以你能親自檢視的成品作為證明：先失敗、後通過的測試，前後對照影片、trace、截圖。如果修復已經合併，要求在 main 上再做一次同樣的檢查。成品勝過聽起來合理的解釋，因為你不必重播整個執行過程就能質疑它。

對於你不完全放心的小型 diff，[`/blast-radius`](../../skills/blast-radius/SKILL.md) 會找出它可能弄壞的其他地方。它找出讓這個變更安全所依賴的那個關鍵事實，並靠執行程式碼證明，而不是靠說理。

## 用 `/benchmark-checklist` 審查量測數字

前後對照的數字，是最容易不小心弄錯的證據。熱快取、某一邊是除錯版建置，或工作根本沒在計時區間內執行，都可能產生很有說服力的加速。回報或依據某個數字行動之前，輸入：

```text
/benchmark-checklist 匯出功能的加速數字寫進 PR 之前先審查一下
```

[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 問七個問題，每一題都要有實際執行的證據：

1. 是什麼限制了這個數字？為什麼沒有變成兩倍？
2. 各方是否都以正式環境的方式調校執行？
3. 結果是否超出物理極限，例如磁碟頻寬或核心數？
4. 有沒有任何東西出錯或回傳錯誤輸出？
5. 交替多次執行後能否重現？中位數和範圍是多少？
6. 在使用者實際等待的路徑上，端對端看起來有差嗎？
7. 工作是否真的發生在計時區間內？

判定結果是變快、變慢、無可量測差異或無法確定，並附上執行次數、範圍和限制因素。當它說不出限制因素，或有一方未經調校，就會判為無法確定。`/poteto-mode` 在 Perf issue 和 Hillclimb playbook 中已經會跑這份檢查表，所以只有在你於這兩者之外做了量測，或別人的數字好得不像真的時，才需要自己輸入。它是 [Explain the Number 原則](../../skills/principle-explain-the-number/SKILL.md)的實作形式。

## 建立專案驗證 skill

上面 UI 那一條藏著一個實際需求：agent 需要能用腳本操作你的應用程式。如果專案已經有這種方式，很好。沒有的話，執行：

```text
/create-verification-skill
```

[`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 訪談的是儲存庫，不是你。它弄清楚使用者會碰到什麼、應用程式在本機如何啟動、什麼能驅動它（優先用既有的 harness，否則用瀏覽器與 CDP、PTY 或一般 HTTP）、什麼證據能證明行為，以及兩個實例能否並行。只有程式碼回答不了的事才會問你。

它寫入 `.cursor/skills/verify-<app>/`，這是給 agent 看的操作說明，有明確的 Launch、Doctor、Drive、Evidence、Cleanup 章節，若附帶腳本則另有 Helpers 章節，加上 `features/` 底下的功能地圖，索引應用程式做什麼，以及什麼結果能證明各功能正常。這個 skill 附有一份[功能地圖實作範例](../../skills/create-verification-skill/references/feature-map-example/)，含 README 索引，每個功能一個檔案，使用四個必要的 H2 標題。交付前，產生器會端對端證明這個 skill 一次：啟動、健康檢查、操作一個功能、擷取證據、清理，再確認證據在清理後仍存在。如果這個證明失敗，就不要使用它的產出。

從此之後，「在應用程式裡驗證」就是任何 agent 在這個儲存庫中都能執行的步驟，不需要再對話設定。想要特定形式的證明時，在提示詞中指名：

```text
/poteto-mode 做批次封存功能。用 /verify-<app> 驗證你的變更，並給我影片和截圖作為證明。
```

```text
/poteto-mode 用 /verify-<app> 重現這個問題。如果在 main 上能重現，修好它並給我影片作為證明。
```

驗證 skill 可用之後，[`/swarm`](../../skills/swarm/SKILL.md) 就能依功能地圖的項目拆分一次完整檢查，再彙整結果。一群驗證者也能用夠大的樣本確認效能改善，或在 PR 出貨前對應用程式做模糊測試找回歸。

把驗證 skill 當基礎設施，而不是一次性工具。把它 commit 進去，讓團隊中每個人、每個 agent 都用同樣方式操作應用程式。接著[打造槓桿](../../skills/principle-build-the-lever/SKILL.md)：當 agent 一直寫用完即丟的腳本去點應用程式時，要求做一個小型控制 CLI 讓 skill 呼叫。agent 花的 token 更少，每次執行都可重複。agent 用得順手的 CLI 有這些特徵：

- 少數可組合的指令，每個都做實事，而不是很多單薄的指令。
- 任何破壞性操作都有 `--dry-run` 選項。
- 子指令讓功能逐步揭露，而不是一次全攤開。
- 錯誤訊息告訴你改該怎麼做。
- 豐富的 `--help` 文字。
- 機器可讀的輸出，例如 JSON。

順便讓開發環境的建置也可重複：預先植入的資料、測試使用者，以及一個每次都用相同方式把環境帶起來的指令。

## 讓驗證 skill 保持誠實

應用程式會改，功能地圖會過時。每天至少執行一次，最好用排程自動化，免得要靠人記：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md) 稽核產生出來的 skill：每個功能一個唯讀的原始碼讀取者平行進行，接著做一輪實機走查，操作地圖上的每個功能。結果只會是三種之一。`clean` 表示完整涵蓋、沒有東西要出貨。`changed` 表示一個包含已證實修正的 PR，範圍限於驗證 skill 自己的目錄。`blocked` 會指出阻礙。它絕不修改產品程式碼。如果實機走查抓到產品回歸，它會回報回歸，而不是改文件把它蓋掉。

## 用形式驗證 skill 證明性質

驗證 skill 證明的是你實際走過的路徑。有些 bug 住在沒人走的路徑上：兩次重試重疊、鎖在寫入途中過期、狀態變更亂序抵達。測試很少觸及這些情況。對這類 bug 代價高昂的程式碼，執行：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 從程式碼中挑目標：程式碼做出的某項承諾，一旦違反會傷害使用者，而測試很少觸及讓它破功的情況。它挑最有力的目標，不是最容易驗證的。指名某個區域或 bug，可讓它從那裡開始：

```text
/create-formal-verification-skill 工作租約與重試邏輯。一個工作絕不能同時執行兩次。
```

問題決定工具。如果關鍵是事件能否以不良順序發生，適合用模型檢查器檢查設計的小型模型，任何語言都預設用 TLA+。如果關鍵是程式碼對每個輸入是否都正確，適合用直接在程式碼上執行的驗證器。如果你的語言沒有可用的驗證器，agent 會明說，並用產生的輸入測試真實程式碼，而不是測手寫的函式模型。必須在任何規模都成立的性質，可能需要證明。agent 會告訴你選了哪個工具以及原因。

它驗證一項性質，並展示該性質在程式碼的故障變體上會失敗，因為你從沒看它失敗過的檢查什麼也證明不了。如果現有程式碼已經違反該性質，你會拿到以你程式碼的用語寫成、步驟簡短的反例。性質維持原樣陳述，發現就還是發現。除非你要求，否則不改產品程式碼。

它寫出一個專案本地的 skill，告訴下一個 agent：某個變更是否碰到已驗證的程式碼、如何用一個指令執行檢查，以及如何分辨真 bug 和建模錯誤。交付前，產生器會在一個破壞該性質的臨時變更上照著這個 skill 走一次，檢查必須抓到它。交付說明會講清楚驗證了什麼、用什麼工具和界限、檢查發現什麼，以及沒涵蓋什麼。通過只涵蓋模型或界限內，不是整個系統。

這個 skill 也記錄每項檢查涵蓋哪些程式碼，以及檢查最後一次與之相符的 commit。略過這個 skill 的合併和重構，可能讓檢查對著已不存在的程式碼描述繼續通過。發生這類變動後，執行 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。它依程式碼更新驗證內容、重新執行、展示每個更新過的檢查仍然會失敗，並告訴你每個失敗是驗證本身脫節還是程式碼有 bug。

## 用狀態圖呈現行為

以模型用語寫成的反例能說服你。但擁有該行為的 PM 或設計師需要用他們的語言看到它。執行：

```text
/statechart 使用者離線編輯筆記時看到什麼
```

[`/statechart`](../../skills/statechart/SKILL.md) 畫出使用者所見內容的 Mermaid 狀態圖，由 TLA+ 模型產生，因此圖和檢查過的模型不會脫節。讀者的規則（「離線時絕不會看到『已同步』」）會成為不變量。圖中標出每個違反規則的狀態，報告用讀者的語言給出抵達它的最短路徑。交付前，agent 會在真實程式碼上重現每條 bug 路徑，讓建模錯誤不會被當成 bug 交到讀者手上。它也能把 Lean 4 證明編譯成引理相依流程圖和證明樹，標出未證明的缺口、失敗的步驟、native code 和自訂公理。

## 開 PR

```text
/poteto-mode 開 PR。小而有序的 commit，證據放在說明裡。
```

[開 PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 在 worktree 中作業，把工作 rebase 成小而可合併的 commit、清理 diff、寫一份一分鐘能讀完的簡報作為內文，並開出可審查的 PR。用堆疊的後續 PR，勝過一個不斷膨脹的分支。

## 用 Babysit 把 PR 推到可合併

PR 一開出去，阻礙就開始累積：檢查失敗、審查者留言、主幹前進。把這些瑣事交給 [Babysit playbook](../../skills/poteto-mode/playbooks/babysit.md)：

```text
/poteto-mode 顧一下這個 PR，讓它全綠。
```

Babysit 監看 PR（GitHub 上用內附的監看程式，Origin 可用時則用其 CLI），依序處理阻礙：衝突、審查討論串、CI。它絕不 rebase 或 force-push。遇到衝突或基底過舊，會把需要 rebase 的分支交回給你。它對留言分類抱持懷疑，因為真人和機器人在同一份清單裡既抓到真問題也製造雜訊。真的發現就修，雜訊則駁回，並把反證貼在討論串上。只想看狀態時，問小一點，Babysit 會直接回答而不啟動迴圈：

```text
/poteto-mode 看一下 PR 123。還有什麼沒處理的嗎？
```

Babysit 停在可合併的狀態。即使全綠也絕不合併，因為合併是另一個決定。

## 用 Shipping 合併整個堆疊

全綠不等於安全。準備好要合併時，就說：

```text
/poteto-mode 把堆疊合併進去。
```

[Shipping playbook](../../skills/poteto-mode/playbooks/shipping.md) 在啟動任何合併之前，先獨立驗證每個 PR。每個 PR 由一個全新的 agent 實機證明行為，評判某項變更的 agent 永遠不是寫它的那個。接著 Shipping 只合併由底部起連續且已驗證的部分，一次一個 PR，預設透過 GitHub，Origin CLI 可用時則透過 Origin，並回報第一個打斷連續性的 PR。位於未驗證 PR 之上的已驗證 PR 會等著，因為合併它會把下面的缺口一起帶進去。

下一頁：[讓工作在你睡覺時進行](./07-overnight.zh-TW.md)。
