# pstack 指南

當你不再對 agent 事事緊盯，pstack 的效果最好。你只要描述想要什麼，以及怎樣才算完成。`/poteto-mode` 會挑選 playbook（作業手冊）、在各步驟需要時執行其他 skill，並向你出示證據。這份指南透過貼近實際的提示詞，教你養成這個習慣。

你會學到：

1. [設定 pstack](./01-setup.zh-TW.md)。安裝外掛並挑選模型。
2. [透過 `/poteto-mode` 分派工作](./02-poteto-mode.zh-TW.md)。給它一個目標，看它挑選 playbook。
3. [理解程式碼](./03-understand.zh-TW.md)。先做唯讀調查，再用 `/how`、`/why`、`/teach` 和 `/recall`，之後才動手修改。
4. [設計變更](./04-design.zh-TW.md)。在程式碼定型之前，使用 `/architect`、`/arena`、`/swarm`、`/interrogate`、原型和計畫。
5. [實作並整理變更](./05-build-and-clean.zh-TW.md)。實作類 playbook、`/tdd`、`/unslop` 和 `/no-comments`。
6. [驗證與出貨](./06-verify-and-ship.zh-TW.md)。在真實的應用程式上證明行為正確，對測試難以觸及的部分做形式驗證，用 `/benchmark-checklist` 審查數據，然後開一個聚焦的 PR，一路推到合併。
7. [讓工作在你睡覺時進行](./07-overnight.zh-TW.md)。先建立信任再跑迴圈、訂定整晚執行的約定、留下可稽核的決策紀錄，以及用 Projects 和自動化突破單一 agent 的規模。
8. [用原則名稱引導方向](./08-principles.zh-TW.md)。24 個能在任務中途導正 agent 的名稱。
9. [打造你自己的版本](./09-make-it-yours.zh-TW.md)。你自己的模式、用 `/correct` 處理重複的錯誤，以及如何測試 skill 的修改。
10. [實用範例與常見陷阱](./10-recipes-and-pitfalls.zh-TW.md)。可直接複製的提示詞，以及應避開的錯誤。

第一次閱讀請依序看。之後每一頁都可以單獨查閱。

卡住了，或分不清哪個 skill 適合時，輸入 [`/poteto-help`](../../skills/poteto-help/SKILL.md) 加上你的問題：

```text
/poteto-help 我該用哪個 skill 來審查這個分支？
```

它會回答問題、給你一段可以送出的提示詞，並附上答案出處的 skill 或指南頁面連結。它不會直接開始做事，因為執行 pstack 會實實在在消耗 token，所以等你準備好再自己送出提示詞。只有在你輸入它時才會執行。

## 如果你只想記住一件事

用你自己的話，給 agent 一個目標和檢查的方法：

```text
/poteto-mode 重試發生在執行途中時，匯出功能會寫入重複的資料列。先重現，再修復並驗證。
```

你不需要指定 playbook，也不必列出 skill。「先重現」加上一個可檢查的結果，就是 `/poteto-mode` 分派工作所需的全部訊號。它會對應到 Bug fix playbook、把步驟複製到待辦清單，並在每個步驟進行時呼叫適合的 skill。

下一頁：[設定 pstack](./01-setup.zh-TW.md)。
