# 用原則名稱引導方向

pstack 把 24 項原則各做成一個 skill。`/poteto-mode` 在每個多步驟任務開始時讀取它們的索引，套用任務觸發到的原則，並在回覆中指名每項套用的原則以及它改變了哪個決定。

你不需要呼叫原則，而是用它們的名稱來引導方向。每個名稱都指向一條 agent 已經讀過的完整規則，所以一句話就能比一整段指示更精準地導正工作。

## 實際引導

假設 agent 正要在三個既有 adapter 上再硬加一個：

```text
用 subtract before you add。先刪掉過時的 adapter，再設計剩下的。
```

假設它因為建置通過就宣稱成功：

```text
套用 prove it works。執行真正的匯入流程，給我看寫入的紀錄。
```

假設兩個平行嘗試即將寫入同一個分支：

```text
separate before serializing shared state。每個嘗試給自己的 worktree，不要用鎖。
```

每句話之所以有效，是因為背後的規則很具體。agent 仍必須在回覆中說明這條規則改變了哪個決定。引用了原則卻沒有對應的決定，代表 agent 只是提了名稱而沒有套用。

## 24 項原則簡介

核心原則決定要做多少，以及何時重新思考設計：

- [Laziness Protocol](../../skills/principle-laziness-protocol/SKILL.md)：偏好刪除，以及能解決問題的最小變更。
- [Foundational Thinking](../../skills/principle-foundational-thinking/SKILL.md)：寫邏輯前先選定核心資料結構。
- [Redesign from First Principles](../../skills/principle-redesign-from-first-principles/SKILL.md)：把新需求當成第一天就存在那樣整合進去。
- [Attack the Premise](../../skills/principle-attack-the-premise/SKILL.md)：寫下兩個以上失敗修復共有的前提，在下一次修復前直接檢驗它。
- [Subtract Before You Add](../../skills/principle-subtract-before-you-add/SKILL.md)：先移除累贅，再往上建構。
- [Minimize Reader Load](../../skills/principle-minimize-reader-load/SKILL.md)：收掉讀者必須記在腦中的層次和隱藏狀態。
- [Outcome-Oriented Execution](../../skills/principle-outcome-oriented-execution/SKILL.md)：改寫工作朝目標設計收斂，不保留用完即丟的相容狀態。
- [Experience First](../../skills/principle-experience-first/SKILL.md)：選擇使用者得到的結果，而非實作方便。
- [Exhaust the Design Space](../../skills/principle-exhaust-the-design-space/SKILL.md)：沒有先例時，做兩三個互相競爭的原型。
- [Build the Lever](../../skills/principle-build-the-lever/SKILL.md)：寫出能完成或證明工作的腳本，讓審查者可以重跑。當 agent 一直手動做同樣的事，讓它寫出它希望自己有的工具或 skill。如果腳本每次都能用相同方式完成某步驟，就用腳本，把 agent 留給需要判斷的地方。

架構原則決定狀態、驗證和相容性放在哪裡：

- [Model the Domain](../../skills/principle-model-the-domain/SKILL.md)：把重複的規則編碼在一個結構中，而不是散落的條件判斷。
- [Boundary Discipline](../../skills/principle-boundary-discipline/SKILL.md)：在邊界驗證，信任內部型別。
- [Type System Discipline](../../skills/principle-type-system-discipline/SKILL.md)：讓非法狀態無法被表示。
- [Make Operations Idempotent](../../skills/principle-make-operations-idempotent/SKILL.md)：讓重試收斂到相同的最終狀態。
- [Migrate Callers Then Delete Legacy APIs](../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md)：在同一波中遷移並刪除。
- [Separate Before Serializing Shared State](../../skills/principle-separate-before-serializing-shared-state/SKILL.md)：先移除共享，再考慮加協調機制。

驗證原則定義什麼才算證明：

- [Prove It Works](../../skills/principle-prove-it-works/SKILL.md)：驗證真實成品，而非替代指標。
- [Fix Root Causes](../../skills/principle-fix-root-causes/SKILL.md)：改程式碼之前先重現並追到原因。
- [Sequence Work into Verifiable Units](../../skills/principle-sequence-verifiable-units/SKILL.md)：每個小單元以檢查收尾，再開始下一個。
- [Test Behavior, Not Implementation](../../skills/principle-test-behavior-not-implementation/SKILL.md)：斷言使用者觀察得到的行為，讓測試在行為壞掉時失敗，內部改變時仍然存活。
- [Explain the Number](../../skills/principle-explain-the-number/SKILL.md)：在任何人相信或回報量測數字之前，指出限制它的因素，並排除它量到的是別的東西。[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 把它變成七個要靠實際執行回答的問題。

委派原則讓平行工作保持有條理：

- [Guard the Context Window](../../skills/principle-guard-the-context-window/SKILL.md)：大量閱讀交給子代理，發現留在主對話。
- [Never Block on the Human](../../skills/principle-never-block-on-the-human/SKILL.md)：可逆的工作先做下去，再呈現結果。

以及一項後設原則：

- [Encode Lessons in Structure](../../skills/principle-encode-lessons-in-structure/SKILL.md)：把你重複講過兩次的建議變成 lint、檢查或腳本。[`/correct`](../../skills/correct/SKILL.md) 把它套用到整個儲存庫，見[打造你自己的版本](./09-make-it-yours.zh-TW.md#用-correct-修正環境)。

不用背這份清單。現在瀏覽一遍，之後當你抓到 agent 做了某件這裡的某個名稱本可避免的事，再回來查。詞彙就是這樣記住的。

下一頁：[打造你自己的版本](./09-make-it-yours.zh-TW.md)。
