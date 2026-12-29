# 設定 pstack

本頁帶你安裝外掛、選擇 pstack 使用的模型，並執行第一個任務。設定只需要一個指令加上一段簡短的對話。

## 安裝外掛

在 Cursor 對話中執行：

```text
/add-plugin pstack
```

Cursor 會確認外掛已安裝。

在 Claude Code 中，先執行 `/plugin marketplace add cursor/plugins`，再執行 `/plugin install pstack@cursor-plugins`。Claude Code 會在外掛指令前加上前綴，因此本指南中的每個指令在那裡都要加上 `pstack:`，例如 `/pstack:setup-pstack`，它會把模型規則寫入 `~/.claude/rules/pstack-models.md`。其他差異請見 [Claude Code 轉接說明](../harness/claude-code.md)。

## 挑選模型

執行：

```text
/setup-pstack
```

[`/setup-pstack`](../../skills/setup-pstack/SKILL.md) 會偵測你可使用的模型、詢問推理預算、列出每個角色（程式工作受託者、判斷、各審查小組），並詢問你想怎麼設定。回答這些問題即可。它會寫入 `~/.cursor/rules/pstack-models.mdc`，一條所有 pstack skill 都會讀取的小規則。

預設值等同於 `large` 預算。程式、文字撰寫和判斷以 `xhigh` 推理強度在 Opus 5.5 上執行，審查小組和 swarm worker 以 `high` 執行。沒有任何角色會超過 `xhigh`。在審查小組之外，只有當你為某個任務指名，或同一份任務說明讓 Opus 5.5 執行兩次都沒通過檢查時，才會啟用 Fable 5.2。`medium` 讓每個角色降一級，`small` 降兩級，兩者消耗的 token 都比較少。

你只需要覆寫在意的部分。規則中沒有對應行的角色，會維持 skill 的預設值。要恢復預設值，刪除該角色那一行即可。重新執行 `/setup-pstack` 時，模型與預設值不同的角色會保留。當某個預設值改變時，在那之前寫入的規則仍會固定使用舊預設值，直到你再次執行 `/setup-pstack`。該次執行會替換它認得的舊預設值、告訴你換了哪些，並保留你的其他選擇。若要移除它不認得的固定設定，請先刪除該角色那一行或整個檔案。

你可能想知道使用 Auto 會怎樣。把某個角色設為 `inherit-parent` 或 `auto`，pstack 就會省略子代理的 `model` 欄位，讓子代理繼承父對話的模型。這兩個值意思相同，而且都不是模型 slug。審查小組角色的值是一個清單，每個項目各執行一個子代理，所以清單長度決定小組規模。設定流程也會設定 `swarm workers`，也就是每個 `/swarm` worker 的預設模型，除非某場競速替每一組各指定了模型。

## 要不要接受驗證功能的提議

設定結束時，`/setup-pstack` 會在你的專案中尋找能證明應用程式行為的方式，可能是 `verify-*` skill，也可能是既有的 harness。如果兩者都找不到，它會提議一次，用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 產生一個。

答應的話，它會寫入 `.cursor/skills/verify-<app>/`，一個專案本地的 skill，教 agent 像使用者一樣操作你的應用程式。交付之前，它會先證明這個 skill 能運作一次。拒絕的話，設定流程就繼續往下。你隨時可以自己執行 `/create-verification-skill`。[驗證與出貨](./06-verify-and-ship.zh-TW.md#建立專案驗證-skill)有深入說明。

如果你剛接觸 pstack，請答應。能檢查自己成果的 agent 會一直做到檢查通過；不能檢查的 agent 只會把每個結果丟回來讓你手動檢查。在這份指南的所有內容中，驗證 skill 的回報最高。

接著，設定流程會提議一次，用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 產生形式驗證 skill，除非專案已經有了。測試只檢查有人想到要寫的案例。形式驗證 skill 則在明確界定的範圍內，針對所有情況檢查程式碼的一項關鍵性質，例如「同一個工作永遠不會同時執行兩次」。如果你的程式碼涉及並行、重試、狀態機或剖析器，bug 代價高昂而測試又很少觸及出錯的情況，就答應。否則先拒絕，日後情況改變再執行。詳見[驗證與出貨](./06-verify-and-ship.zh-TW.md#用形式驗證-skill-證明性質)。

設定完成後，開一個新對話。模型規則會套用到新的工作階段。

## 控制成本

pstack 會在子代理和審查小組上額外消耗 token，這是嚴謹的代價。想省一點的話：

- 重新執行 `/setup-pstack`，選較小的推理預算或較便宜的模型。主對話用強模型、程式角色用較便宜快速的模型，是不錯的搭配。
- 把角色設為 `auto` 或 `inherit-parent`，讓它使用對話本身的模型。
- 縮短審查小組清單。每個項目都會執行一個子代理。
- 把 `/poteto-mode` 留給需要嚴謹處理的工作。小而明顯的修改用不到。

## 執行第一個任務

挑一個真實但小型的任務，用你向同事描述的方式描述它：

```text
/poteto-mode 幫這個指令加一個 --json 旗標。文字輸出必須逐位元組相同。兩者都要驗證。
```

觀察待辦清單。清單開頭幾項是從對應的 playbook 複製來的步驟，以這個提示詞來說是 Feature playbook。

之後就可以照常接著追問。若要讓 `/poteto-mode` 在整個對話中持續生效，從 `/` 選單選取它時按 Option+Enter（Mac）或 Alt+Enter（Windows），而不是 Enter。這會讓它成為[自訂模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，在你退出之前，每一輪都留在脈絡中。自訂模式可在 Agents Window 和 CLI 中使用。單按 Enter 只會把 skill 附加到一則訊息，隨著對話進行就會淡出。

下一頁：[透過 `/poteto-mode` 分派工作](./02-poteto-mode.zh-TW.md)。
