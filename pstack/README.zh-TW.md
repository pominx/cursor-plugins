# pstack

我是 [poteto](https://x.com/poteto)。我不是什麼總裁或執行長，但我在 Meta、Netflix 和 Cursor 處理過數百萬行程式碼。我也是 React 核心團隊的成員，協助開發與維護 React Compiler。

越來越多人覺得 AI 寫出太多粗製濫造的程式碼。我同意。我不想像一支由二十個粗製濫造高手組成的團隊那樣交付產品。沒有品質的產出量，不是我追求的目標。想要走得快，就得先挖得深。

**pstack 就是我的答案。** 這些正是我每天在 Cursor 用來交付高品質程式碼的 skill。它能讓 Cursor 變成一支真正的工程團隊。目標不是把程式碼行數衝到最高，恰恰相反：pstack 幫你寫得更少，但品質更高。

**pstack 讓你放心地平行作業。** 當你能讓一個 agent 深入處理問題，並信任它寫出好的、可驗證的程式碼，你就能真正有把握地平行處理。用 `poteto-mode` 啟動多個 agent，相信它們會在工作中落實嚴謹的工程原則。

**Cursor 讓你兼得各家之長。** 每個前沿模型都有自己的強項和弱點。pstack 可以搭配任何模型使用。事實上，我的許多 skill 採用多模型工作流程，以發揮各模型的獨特優勢。

歡迎 fork、改良，把它變成你自己的。也歡迎發 PR！

## 安裝

```bash
/add-plugin pstack
```

在 Claude Code 中：

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

Claude Code 對第三方 marketplace 預設關閉自動更新，因此 pstack 會停留在你安裝時的版本。若要開啟，請執行 `/plugin`，打開 **marketplaces** 分頁，選取 `cursor-plugins`，再選擇 **enable auto-update**。若只想手動更新一次，執行 `claude plugin update pstack@cursor-plugins`。

Claude Code 會在外掛的指令和 agent 前加上前綴，所以 `/poteto-mode` 會變成 `/pstack:poteto-mode`。[Claude Code 轉接說明](./docs/harness/claude-code.md)列出了其他所有 Cursor 名稱的對應方式。在 Claude Code 中，`/pstack:setup-pstack` 會把你選的模型寫入 `~/.claude/rules/pstack-models.md`；需要 Cursor 專屬功能（例如 Bugbot 或 Automations）的步驟會略過，並附上一行說明。

Claude Code 安裝的是 pstack 的產生副本（包含這份 README 和指南），來源是儲存庫根目錄下的 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack)。修改 pstack 之後，請在儲存庫根目錄執行 `node scripts/generate-pstack-harness-trees.mjs` 並 commit 結果。只要產生副本不是最新的，CI 就會失敗。

## 開始使用

兩個步驟：

1. 執行 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)，挑選推理預算，並選擇你要用的模型。
2. 只要是需要嚴謹處理的工作，就使用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。

第一次用？[pstack 指南](./docs/guide/README.zh-TW.md)會帶你走過第一個實際任務，從設定、下提示詞，一路到驗證和整晚執行。卡住了，或不確定哪個 skill 適合？問 [`/poteto-help`](./skills/poteto-help/SKILL.md)。

就這樣。其他 skill 視情況使用，模式 skill 會在需要時替你呼叫。預設情況下，委派出去的程式工作（功能、重構、修 bug、效能、爬山式最佳化）、文字撰寫和判斷，都交給 xhigh 的 Opus 5.5，沒有任何角色會超過 xhigh。在審查小組（review panel）之外，只有當你指名，或同一份任務說明讓 Opus 5.5 執行兩次都失敗時，才會啟用 Fable 5.2。預設的審查小組是 Fable 5.2 / Opus 5.5 / Gemini 4 Neon。以上任何設定都能用 [`/setup-pstack`](./skills/setup-pstack/SKILL.md) 更改。

## 用法

在任務開始時使用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。它會讀取你的需求，從一組 playbook（作業手冊）中挑選，並在各步驟需要時執行其他 skill。

輸入任務內容之前，先從 `/` 選單選取 `/poteto-mode`，Cursor 才會把這個 skill 附加到訊息上。

### 直接用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md) 就好

這個 skill 是最主要的捷徑。只要需要 agent 做嚴謹的工程工作，我就用它。它內含二十二個 playbook：

```
/poteto-mode 這個 PR 有個不易察覺的 bug：即使閒置，捲動位置每 750ms 仍會偏移。先重現，
再修復並驗證。
```

```
/poteto-mode 我要去睡了。就算 CI 不穩定，也要把整疊 PR 合併進去。我希望早上之前全部
合併完成。
```

<details>
<summary>二十二個 playbook</summary>

| playbook | 用途 |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | 唯讀的提問：X 是怎麼運作的、Y 為什麼這樣設計、我們確定嗎。 |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | 重現缺陷、找出根本原因，並以執行期證據佐證修復。 |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | 追查實測到的效能緩慢，並對照基準值改善。 |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | 針對單一指標朝目標持續、科學化地改善：反覆提出假設並做前後量測，每個採納的成果各一個 commit。 |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | 透過儀器化量測診斷執行中的症狀（記憶體洩漏、閒置時 CPU 空轉、畫面異常）。 |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | 診斷擷取下來的效能分析檔案（cpuprofile、trace、spindump、heap snapshot）。 |
| [feature](./skills/poteto-mode/playbooks/feature.md) | 新增或變更行為，以明確命名的資料結構為基礎來建構。 |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | 變更結構或形式，但保持行為不變。 |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | 做個用完即丟的草稿，以低成本決定設計或行為，或透過實際觀察來解決經驗上的分歧。 |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | 讓兩種實作的 UI 達到像素級一致。 |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | 撰寫或編輯 SKILL.md。 |
| [eval](./skills/poteto-mode/playbooks/eval.md) | 以盲測方式檢驗 skill 或提示詞的修改如何影響 agent 行為。 |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | 把一個 PR 或一疊 PR 推進到可合併的狀態：衝突、審查討論串、CI。 |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | 獨立驗證全部通過的 PR 堆疊，再由下而上合併其中連續且已驗證的部分，預設透過 GitHub，若有 Origin 則透過 Origin。 |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | 不中斷地把長時間任務做到完成。 |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | 讓彼此獨立的 PR 一路跑到合併，每個 PR 由一位負責者處理。由一群 agent 驗證每個程式碼就緒的 head，之後對 patch 的每次變更都會重新檢查。 |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | 不含合併步驟的 autopilot-full。建置並驗證 PR，交由操作者審查與合併；只有當某個 PR 建立在另一個 PR 之上時，才把它疊上去。 |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | 續做或接手先前 agent 進行中的工作。 |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | 乾淨地暫停進行中的工作，方便日後繼續。 |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | 橫跨多個階段或堆疊 PR 的工作。 |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | 清除已合併或棄置的 worktree 以及過期的 iOS 模擬器以釋放磁碟空間，並設有安全把關。 |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | 以小而有序的 commit 開立可審查的 PR，搭配 Conventional Commits 標題和簡報式內文。其他每個 playbook 結束時都會呼叫它。 |

</details>



呼叫它之後，它會：

1. 把你的任務對應到某個 [playbook](./skills/poteto-mode/playbooks/)，並建立待辦清單，清單開頭幾項就是逐字複製的 playbook 步驟。
2. 隨著步驟進行，轉派給其他 skill。
3. 寫出沒有 AI 腔、兼顧使用者與維護者角度的回覆。

完整的規則和 playbook 收錄在 [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md)。

若要讓 [`/poteto-mode`](./skills/poteto-mode/SKILL.md) 在多輪對話中持續生效，請從 `/` 選單選取它，然後按 Option+Enter（Mac）或 Alt+Enter（Windows），而不是 Enter。這會讓它成為[自訂模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，Cursor 在 Agents Window 和 CLI 中提供這項功能。在你退出該模式之前，它每一輪都會留在脈絡中。單按 Enter 只會附加到一則訊息。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 搭配 Cursor 的 `/loop` 指令效果極佳。你可以讓 Cursor 連續工作好幾個小時，而不犧牲嚴謹度。

## Skill

需要時，[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 會替你執行其中大部分（`why`、`architect`、`arena`、`swarm`、`interrogate`、`unslop`、`no-comments`、`technical-writing`、`tdd` 以及各項原則）。下表是給你想直接呼叫某個 skill 時參考的：

```
/how 我們是怎麼取消執行中的任務的？查詢每一個要取消的任務時，是不是有 N+1 問題？
```

```
/interrogate 審查這個 PR。
```

<details>
<summary>所有 skill</summary>

| skill | 使用時機 |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | 任何非瑣碎任務的預設入口。 |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | 你剛接觸 pstack，或不確定哪個 skill、playbook 或原則適用。它會了解你想做什麼、回答相關部分，再給你一段可以直接輸入的提示詞。只在你輸入 `/poteto-help` 時執行。 |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | 你希望 agent 在動手前，先用自己的話複述你的目標和問題。只在你輸入 `/in-your-own-words` 時執行。 |
| [`/sharpen`](./skills/sharpen/SKILL.md) | 你想在送出提示詞前讓它更深入，而不是更龐大：頂尖專家會做而你沒要求的事、他們會從哪些素材著手、他們的方法與工具，以及確認結果正確的外部檢查。它會交回改寫後的提示詞，要求 agent 對能用實驗定案的選擇做原型，產品與偏好上的選擇則留給你。它不會執行任務本身。只在你輸入 `/sharpen` 時執行。 |
| [`/reframe`](./skills/reframe/SKILL.md) | 你說不出自己在做什麼，因此無法清楚地向 agent 提出要求。它從你的檔案和你自己的說法出發。如果這些描述可能指向不只一個問題，它會列出兩三種可能、附上區分各種可能的判斷跡象，並挑出最可能的一個。接著給出 8 到 12 個專家術語，依它們對你建構內容的影響程度排序，每個術語都對應到你描述中它所指稱的部分，以及一個連結經過查證的真實專案。它會從 2 或 3 個以不同名稱解決過同一問題的鄰近領域借用術語，指出每個類比在哪裡不成立，再用這些新詞改寫你的描述。只在你輸入 `/reframe` 時執行。 |
| [`/how`](./skills/how/SKILL.md) | 你想要有人帶你走一遍某個子系統的運作方式。 |
| [`/why`](./skills/why/SKILL.md) | 你想知道某個東西為什麼這樣設計。答案來自紀錄而非程式碼：引入它以及之後每次變更的 commit 和 PR 討論；當這些線索不足時，再查其他來源。它會引用作者寫下的內容、標明自己的推論，並說明紀錄中沒有回答的部分。 |
| [`/recall`](./skills/recall/SKILL.md) | 你正要開始或接續工作，想從自己的聊天紀錄和共享紀錄中重建某個主題的近期脈絡，整理成精簡的現況摘要。 |
| [`/ketchup`](./skills/ketchup/SKILL.md) | 你想知道自你上一則訊息以來這個對話有什麼變化，用白話和小型圖示呈現，並列出所有等你處理的事項，而且光看回覆就能做決定，即使回覆因此變長。 |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.md) | 你想把 `/ketchup` 的進度摘要做成一支附字幕的投影片短片，等你決定的事項以文字列在影片下方。 |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | 你有個看似很小的變更，想知道它還可能弄壞什麼；判定它安全所依賴的那個關鍵事實，要靠實際執行程式碼證明，而不是口頭斷言。 |
| [`/architect`](./skills/architect/SKILL.md) | 你即將撰寫跨越函式邊界的程式碼，想先敲定呼叫端的用法、型別和模組結構。 |
| [`/arena`](./skills/arena/SKILL.md) | 你想讓 N 個嘗試平行處理同一件事，再擷取各自最好的部分。 |
| [`/swarm`](./skills/swarm/SKILL.md) | 你想讓 N 個 worker 平行處理不同的切片或彼此競速，最後彙整成一份報告。 |
| [`/interrogate`](./skills/interrogate/SKILL.md) | 你手上有一份 diff，想讓不同模型試著找出破綻，只保留能以實際執行證明的發現。 |
| [`/automate-me`](./skills/automate-me/SKILL.md) | 你想要一個自己的 `-mode` skill，依照你實際的工作方式起草。 |
| [`/make-bot-ui`](./skills/make-bot-ui/SKILL.md) | 你想要一個頁面或儀表板，上面的按鈕能透過 webhook 喚醒 Grok Bot，包含 sender key 的交接和 Tailscale。 |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | 你想指定 pstack 各個角色使用哪些模型。它會偵測你可用的模型並寫入一條設定規則。 |
| [`/reflect`](./skills/reflect/SKILL.md) | 一個耗時的任務完成了，你想把做法沉澱成 skill 的修改。 |
| [`/correct`](./skills/correct/SKILL.md) | 你一直在為同樣的錯誤糾正 agent。它會從歷史紀錄挖掘錯誤類別，在可行的最高層級逐一修正（先是架構，再來是型別、lint 和 CI，然後是測試，文件排最後），並維護一張表，把每條規則和負責強制執行它的機制配對起來。 |
| [`/no-prose`](./skills/no-prose/SKILL.md) | 你想削減給 agent 看的臃腫 Markdown。它會盤點文件、規則和 skill，把可強制執行的主張換成程式碼、型別、lint 或測試，刪除無用的文字，並捨棄通不過盲測消融（ablation）的剩餘內容。 |
| [`/teach`](./skills/teach/SKILL.md) | 你想真正理解某個變更或子系統，而不只是看摘要。它會執行 how 和 why，編成一篇淺顯的解說，用一張張圖逐步建立理解。 |
| [`/tdd`](./skills/tdd/SKILL.md) | 你在修 bug，而且有成本低廉的本機測試途徑。先寫失敗的測試，再修復。 |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | 你跑了基準測試，或量到效能提升或退步。它會在你回報或依此行動前審查這個數字（限制因素、調校、錯誤、重複執行、端對端的相關性）。 |
| [`/no-comments`](./skills/no-comments/SKILL.md) | 在審查前清除註解；它會啟動 Comment Sicko、修正被採納的發現，並針對註解聲稱的限制條件提出用程式機制表達的方式。 |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | 你在閱讀或編輯 TypeScript。它把型別系統紀律原則落實到語法層面。 |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | 內建 playbook 都不適用。它會為任務設計一套嚴謹、可稽核的 playbook。 |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | 你想要可供審閱的決策軌跡。它把決策記錄到一個可以 commit 的 TSV 檔。 |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | 你的專案沒有腳本化的方式能證明應用程式行為。它會產生一個專案本地的驗證 skill 並附功能地圖，適用任何語言或平台。 |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | 驗證 skill 的功能地圖已經和應用程式脫節。執行一輪原始碼掃描加一次實機走查，最多開一個包含已證實修正的 PR。 |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | 測試觸及不到會讓競爭條件、重試、狀態機、剖析器或 unsafe 程式碼出錯的情況。它用合適的工具驗證一項性質，並產生專案本地的 skill，以便每次變更時重新檢查。 |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | 形式驗證涵蓋的程式碼在上次檢查後有所變動。它更新模型、harness 或性質使其符合程式碼，重新執行，並指出每個失敗是驗證本身脫節，還是程式碼有 bug。 |
| [`/statechart`](./skills/statechart/SKILL.md) | 負責該行為或證明的人需要直接看圖，而不是讀規格。它會檢查 TLA+ 模型或 Lean 4 證明、畫成 Mermaid 圖、標出每個違反規則處或未證明的缺口，並給出抵達各處的最短路徑。 |
| [`/unslop`](./skills/unslop/SKILL.md) | 你在潤飾文字。它會去除 AI 腔。 |
| [`/bro`](./skills/bro/SKILL.md) | 你想把上一則訊息用白話重講一遍，不帶術語。 |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | 分層的文件標準（Diátaxis + Google 開發者風格指南 + STE + Global English），適用於文件、RFC、README、PR 說明和 commit 訊息。 |

</details>



### 範例

我多半在任務開始時輸入 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)，讓它轉派到某個 playbook。其他 skill 會在步驟需要時啟動。少數幾個我會直接呼叫。


<details>
<summary>所有範例</summary>

```
修 bug：           /poteto-mode 這個 PR 有個不易察覺的 bug：即使閒置，捲動位置每 750ms
                   仍會偏移。先重現，再修復並驗證。
效能：             /poteto-mode 一個大型清單即使做了虛擬化，還是要一兩秒才載入完成。
                   跑一次 CPU trace，告訴我原因。
功能：             /poteto-mode 在 feature flag 後面做一個小功能。驗證它真的能用。
原型：             /poteto-mode 做兩個 Markdown 渲染器原型讓我們比較。每個各啟動一個
                   agent。
多階段：           /poteto-mode 把這些 skill 以外掛形式開源。內部資訊一律不得外洩，在
                   暫存目錄中作業，先給我看相依關係圖。
整晚執行：         /poteto-mode 我要去睡了。就算 CI 不穩定，也要把整疊 PR 合併進去。
                   我希望早上之前全部合併完成。
顧 PR：            /poteto-mode 看一下 PR 123。還有什麼沒處理的嗎？
視覺一致：         /poteto-mode 開啟這個 flag 時列間距太高了。第二張圖才是正確的。重現
                   並修到一致為止。
自己想辦法：       /poteto-mode 我要離開一下。把所有呼叫端從同步 store 遷移到新的非同步
                   store，行為保持完全相同。我回來時要能相信事情做對了。
how：              /how 我們是怎麼取消執行中的任務的？查詢每一個要取消的任務時，是不是
                   有 N+1 問題？
why：              /why 這個 feature flag 為什麼還沒開啟？
architect：        把這套監測埋點設計成訊號清晰、沒有誤報。/architect 先做這個。
arena：            /arena 把我的提示詞原封不動丟進競技場。我想比較它們和你的提案。
swarm：            /swarm 用各自的 check.sh 檢查 packages/ 底下的每個套件。一個套件一個
                   worker。彙整成一份報告。
interrogate：      /interrogate 審查這個 PR。
tdd：              /tdd 實作
unslop：           可以把新的變更去掉 AI 腔、寫得精簡一點嗎？
reflect：          /reflect 這次花太久了。把學到的東西記下來，下次執行不要重蹈覆轍。
correct：          /correct
no-prose：         /no-prose
show-me-your-work：/show-me-your-work 保留一份決策軌跡，讓我回來時可以審閱。
automate-me：      /automate-me
求助：             /poteto-help 我該用哪個 skill 來審查這個分支？
```

</details>

## `poteto-agent` 與 Comment Sicko 子代理

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 在收到它的那個對話中執行。playbook、待辦清單以及所有子代理的啟動，都由該對話掌管。

pstack 另外提供 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md)，作為執行過程中所啟動的受託代理的包裝層。它在做任何工作之前，會完整讀取 `poteto-mode`，包括其中內嵌的原則索引。如果改用 `generalPurpose`，就會跳過這個讀取步驟而偏離規範。不要啟動 `poteto-agent` 來執行 playbook 本身。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 和 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md) 走的是同一個包裝層。

pstack 也提供 [Comment Sicko](./agents/comment-sicko.md)，一個唯讀的註解審查者，以 `subagent_type: "comment-sicko"` 使用。通常透過 [`/no-comments`](./skills/no-comments/SKILL.md) 呼叫，而不是直接呼叫。

## 原則

二十四個簡短的 skill，每個講一項原則。`poteto-mode` 在內文中建立它們的索引，並在任務開始時讀取。之所以另有獨立檔案，是為了讓其他 skill 能以名稱引用原則，也讓索引能指向每項原則的完整規則。

<details>
<summary>全部二十四項原則</summary>

| 原則 | 分類 | 規則 |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | 核心 | 傾向刪除，並採用能解決問題的最小變更。 |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | 核心 | 寫邏輯之前套用：選擇核心型別與資料結構、安排鷹架工作與功能工作的先後、釐清並行的參與者共享什麼。資料結構設計對了，下游程式碼自然清楚明白。 |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | 核心 | 把新需求當成從第一天就存在的基本假設來重新設計，而不是事後硬加上去。 |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | 核心 | 當兩個以上基於同一前提的修復在同一道關卡失敗時套用。先把前提寫下來並直接檢驗，再撰寫下一個仰賴它的修復。 |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | 核心 | 先移除累贅、多餘的驗證器和空殼參照，再於更簡單的基礎上建構。 |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | 核心 | 計算從問題到答案之間隔了幾層，以及讀者腦中要記住多少隱藏狀態；收掉只有一個呼叫端的包裝，縮小可變作用域。 |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | 核心 | 在有明確階段界線的計畫性改寫與遷移中套用。朝目標架構收斂；不要為了維持平順的中間狀態而寫用完即丟的相容程式碼。 |
| [experience-first](./skills/principle-experience-first/SKILL.md) | 核心 | 寧可讓使用者愉悅，也不圖實作方便；寧可少出幾個打磨完善的功能，也不要多出粗糙的功能。 |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | 核心 | 定案之前，先做 2 到 3 個互相競爭的原型並排比較。 |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | 核心 | 適用於任何非瑣碎工作，不只是大量作業：編輯、遷移、分析、檢查。打造能完成或證明這件事的工具（codemod、腳本、產生器，或讓子代理遵循的 skill），而不是手動處理。這個工具就是審查者可以重跑的成品。 |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | 架構 | 把領域知識編碼在結構中，而不是散落各處的條件判斷。 |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | 架構 | 把防護集中在系統邊界（CLI、設定、網路、外部 API）；信任內部型別，業務邏輯保持在純函式中。 |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | 架構 | 讓非法狀態無法被表示、為語意上的基本型別加上 brand、在邊界解析外部資料、窮舉所有變體、從權威 schema 推導型別。 |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | 架構 | 不論先前是否只執行到一半，最後都收斂到相同的狀態。 |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | 架構 | 在同一波中遷移呼叫端並刪除舊 API，而不是保留相容層。 |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | 架構 | 先消除共享；只有當「單一共享寫入者」是真正的不變量時，才在結構上序列化。 |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | 驗證 | 完成任務後、宣告完工前套用。對照真實成品驗證（實際執行功能、讀取實際值、檢查 diff），而不是依賴替代指標、自我回報或「編譯過了」。 |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | 驗證 | 把每個症狀追溯到系統最早出錯的地方，並在那裡修復。只有當防護所處理的狀態本來就合理時，加防護才算是修復。 |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | 驗證 | 適用於多步驟工作（全面清查、遷移、一連串類似的編輯），以及堆疊 commit 和 PR 的方式。把工作拆成小單元，每個單元都以可驗證的狀態收尾，通過檢查再進行下一個，並安排交付順序，讓序列本身向審查者證明其正確性。 |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | 驗證 | 在撰寫、修改或保留測試時套用。斷言程式碼使用者觀察得到的行為，讓測試在該行為壞掉時失敗，而只有內部實作改變時仍能通過。 |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | 驗證 | 在相信、回報或依據你量到的數字（加速、退步、吞吐量、延遲或 eval 結果）採取行動前套用。找出是什麼限制了它，並排除它量到的其實不是你以為的那件事。 |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | 委派 | 大量資料交給子代理處理；主執行緒只保留摘要，不放原始內容。 |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | 委派 | 先做下去、呈現結果，讓人類事後修正方向；只有不可逆的動作才需要先確認。 |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | 後設 | 把規則寫成 lint、metadata 旗標、執行期檢查或腳本，而不是增加更多文字。 |

</details>

## 未包含在內

有幾項 `poteto-mode` 提到但沒有附帶的東西：

- `/deslop` 和 `deslop` skill 收錄在 `cursor-team-kit` 外掛中。
- `control-cli`（用於 CLI 和 TUI）和 `control-ui`（用於瀏覽器、Electron、網頁）同樣收錄在 `cursor-team-kit`。
- `/create-skill` 是 Cursor 內建功能。Cursor 也內建了會盯著 PR 的 `/autopilot`。在 `poteto-mode` 中，查詢 PR 狀態的要求則會交給 [babysit playbook](./skills/poteto-mode/playbooks/babysit.md)。

如果想要完整的一套，請把 `cursor-team-kit` 和 pstack 一起安裝。

## 為什麼沒有規劃類的 skill？

Cursor 已經有很棒的 plan mode，和 pstack 搭配得很好。不過就我個人而言，我不相信事前規劃。最好的規格就是程式碼。如果你確實想擬定計畫，[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 有涵蓋，但那不是預設行為。

## 打造你自己的版本

`poteto-mode` 是我的風格。你想要的未必和它一模一樣。

輸入 [`/automate-me`](./skills/automate-me/SKILL.md)。它會分析你最近的對話紀錄，依照你實際的工作方式起草一個 `<your-name>-mode` skill，底層透過 pstack 運作。你保留 pstack 作為基礎，最後在 `poteto-mode` 之外多了一個屬於自己的路由 skill。

模型也可以設定。輸入 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)。它會偵測你可使用的模型，並寫入一條一律套用的小規則，把每個角色（程式、判斷、各審查小組）對應到一個模型。每個 skill 都會讀取它，規則不存在時則退回合理的預設值，因此你只需覆寫想改的部分。

當某個預設值改變時，在那之前寫入的規則仍會固定使用舊預設值，直到你再次執行 `/setup-pstack`。該次執行會替換它認得的舊預設值，其他模型與預設值不同的角色則保持不變。若要移除它不認得的固定設定，請先刪除該角色那一行或整個檔案。

## 自動化

pstack 還附帶一個預設未啟用的 [benny 自動化套件](./automations/benny/)。benny 會分類處理 Slack 上的問題回報，接著重現並修復已確認的 bug，附上真實的 UI 佐證。它的檔案不會註冊為斜線 skill。

若要設定，請讓 Cursor 讀取 [`FOR_AGENTS.md`](./automations/benny/FOR_AGENTS.md)。設定流程會把套件複製到目標儲存庫的 `.cursor/automations/benny/`，在該處啟用 pstack 以使用共用 skill，並把使用者設定放在複製的套件之外。benny 在 Cursor Automations 上執行，因此僅限 Cursor 使用。

## 授權

MIT
