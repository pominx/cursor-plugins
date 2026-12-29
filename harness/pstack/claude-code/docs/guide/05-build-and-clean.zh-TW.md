# 實作變更並整理 diff

實作類 playbook 共享一條紀律：說出你觀察到什麼，讓 playbook 去要求證據。本頁示範各種常見實作任務的提示詞該放什麼，以及讓 diff 保持好審查的清理習慣。

## 用你知道的事下提示詞

回報 bug 的提示詞要陳述症狀，並要求先重現：

```text
/poteto-mode 這個指令在重試後會送出兩筆紀錄。先重現，再修復並驗證。
```

功能提示詞要陳述行為，以及什麼絕對不能變：

```text
/poteto-mode 加一個 --json 旗標。文字輸出逐位元組相同。兩種格式都要驗證。
```

重構提示詞在動結構之前先固定行為：

```text
/poteto-mode 把剖析邏輯移到單一模組，行為零變更。先記錄目前的輸出，之後證明它沒有改變。
```

效能提示詞要陳述量測值，而不是感覺：

```text
/poteto-mode 這個 fixture 的啟動時間是 1.8 秒。跑 trace、修掉量測到的原因，給我看前後對照。
```

以上各自分派到對應的 playbook（[Bug fix](../../skills/poteto-mode/playbooks/bug-fix.md)、[Feature](../../skills/poteto-mode/playbooks/feature.md)、[Refactoring](../../skills/poteto-mode/playbooks/refactoring.md)、[Perf issue](../../skills/poteto-mode/playbooks/perf-issue.md)），playbook 會補上你沒打的步驟：修復前先重現、實作前先為資料結構命名、重組前先固定行為、最佳化前先做效能分析。

若要持續改善某個數字，有 [Hillclimb playbook](../../skills/poteto-mode/playbooks/hillclimb.md)。給它指標、目標和最少嘗試次數，它會用凍結的量測 harness 一次驗證一個假設地反覆迭代。有改善就保留，其餘全部還原。

兩個效能 playbook 都會對數字執行 [`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md)。Perf issue 審查基準值和之後的每個數字，Hillclimb 則在凍結 harness 之前先審查它。何時該自己輸入這個指令，見[驗證與出貨](./06-verify-and-ship.zh-TW.md#用-benchmark-checklist-審查量測數字)。

有時你想在任何修復之前先知道原因。對於執行中的症狀，例如記憶體洩漏、閒置時 CPU 空轉或畫面異常，[Runtime forensics playbook](../../skills/poteto-mode/playbooks/runtime-forensics.md) 會對執行中的程序做儀器化量測。對於已經擷取的 profile，[Trace forensics playbook](../../skills/poteto-mode/playbooks/trace-forensics.md) 會讀取檔案，把熱點 frame 對應到原始碼。兩者回傳的都是診斷，不是修復：

```text
/poteto-mode 這是啟動緩慢時的 cpuprofile。告訴我時間花在哪裡、由哪些原始碼行負責。先不要修。
```

## 用 `/tdd` 先寫失敗的測試

當 bug 有成本低廉的本機測試途徑，整個提示詞可以只有兩個詞：

```text
/tdd 實作
```

在有脈絡的情況下這樣就夠了。[`/tdd`](../../skills/tdd/SKILL.md) 會寫出因預期原因而失敗的最小測試，接著修復，再重跑測試。如果寫測試需要大規模架設 harness 或脆弱的 mock，這個 skill 會明說，改用最接近的可執行檢查。當真實指令是更強的證據時，不要硬寫測試。

## 指名載入 TypeScript 規則

[`typescript-best-practices`](../../skills/typescript-best-practices/SKILL.md) 把型別系統原則化為具體規則：可辨識聯集（discriminated union）、邊界處用 `unknown`、窮舉變體、由 schema 推導型別。它不會自動載入，所以任務涉及 `.ts` 或 `.tsx` 檔案時，請輸入 `/typescript-best-practices`。

## commit 之前先清理

[開 PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 在每次 commit 前會對 diff 執行 `/deslop`，poteto-mode 也會對 PR 說明和 commit 內文套用 [`/unslop`](../../skills/unslop/SKILL.md)。`/deslop` 收錄在 `cursor-team-kit` 外掛，不在 pstack 中。如果沒有它，就用白話要求同樣的結果：移除敘述性註解、沒有根據的防護、廢棄的相容路徑和無關的修改。

文字方面，`/unslop` 接受一個目標和任何額外規則：

```text
/unslop readme 的變更，不要用破折號
```

你會發展出自己的簡寫。像 `把那段去 AI 腔、寫緊一點` 這樣簡短的提示詞，skill 也讀得懂意圖。

## 用 `/no-comments` 清掉註解

註解需要另外處理一輪，而且不能由寫它的 agent 來做。作者會像你一樣為自己的註解辯護。所以審查之前，交給新的一雙眼睛：

```text
/no-comments 這份 diff
```

[`/no-comments`](../../skills/no-comments/SKILL.md) 會啟動 [Comment Sicko](../../agents/comment-sicko.md)，一個唯讀審查者，保留清單很短：授權標頭、公開 API 的文件註解、指向程式碼無法解釋之事的連結、由你無法改造的外部相依所迫使的行為。其餘一律刪除。你自己程式碼中的意外行為不在豁免之列，這種註解會被標記為需要重構，`/no-comments` 對採納的標記從根本原因修正。當註解聲稱有限制條件（「請勿移除」），skill 會提議把這個主張編碼成型別、測試或 lint。無論如何，註解都會拿掉。

分工值得記清楚：`/deslop` 清掉程式碼裡的 slop，`/unslop` 清掉文字裡的 slop，`/no-comments` 把註解交給沒寫它們的審查者。

**陷阱：** 清理不是可有可無的美化。帶著敘述性註解和防禦性累贅的 diff，在審查者眼中就是沒做完，而多出來的程式碼正是下一個 bug 藏身之處。如果覺得 diff 臃腫，commit 前就說 `deslop 一下`，別等審查指出來。

下一頁：[驗證與出貨](./06-verify-and-ship.zh-TW.md)。
