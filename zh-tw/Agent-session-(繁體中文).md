<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agent-sessions) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

啟用 agent session 後，agent 可以把部分任務交給同一個中繼上的其他 session。它會啟動這些 session、給每個 session 一則提示、等待它們，並讀取它們的回答。它啟動的每個 session 都是你清單中的一般對話：你可以開啟它、跟著閱讀、回答它的提問，也可以停止它。

典型用途：

- **拆分工作。**「每個套件各啟動一個 session，更新它的相依套件並執行測試，然後告訴我哪些失敗了。」
- **取得第二意見。**「開始之前，先讓一個使用其他模型的 session 審閱這份計畫。」
- **使用其他供應商。**「讓一個 Cursor session 撰寫 migration，再由你自己檢查它的結果。」
- **在其他資料夾工作。**「在 docs 儲存庫中啟動一個 session，讓它更新安裝頁面以配合變更。」

這不需要第二個中繼。若要使用*另一個*中繼上的 session，兩個中繼必須先[配對](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#pairing)；請見[指定中繼](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relay)。

<a id="setup"></a>

## 啟用

預設為關閉。

1. 開啟 [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relays)（設定 → 中繼）。
2. 在 **Agent sessions**（Agent session）下，開啟 **Agents may start and use sessions on this relay**（agent 可在此中繼上啟動並使用 session）。

此功能需要中繼上至少有一個已啟用的供應商。從那時起，此中繼上的 agent 就能列出並讀取這裡的每個 session、對其中一個下提示、啟動 session、等待它、回答它的提問、停止它的回合以及封存它。關閉開關後，中繼就再次對它們關閉。

> [!NOTE]
> **已經開啟的對話**
>
> <kbd>0.9.44 新增</kbd> 除了 Claude Cloud 之外，每個 session 在每個供應商上都有 `relay_tool`（Claude Cloud 的沙箱和以前一樣沒有它），中繼會在每次呼叫到來時才判斷。在你開啟開關之前就已在執行的對話，不必重新啟動就能啟動 session。0.9.44 之前，一個 session 會在它的 agent 處理程序啟動時，得知自己有沒有這個工具，這樣的對話需要讓它的 agent 重新啟動：對話 `︙` 選單中的 [**Kill session**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#kill)（強制結束 session）可以做到這點，中繼重新啟動也可以。agent 在中繼重新啟動期間或中繼忙碌時啟動的 session，也可能在它的 agent 重新啟動之前都沒有這個工具。

<a id="approval"></a>

## 核准卡片

對話中的 agent 第一次想啟動 session 時，必須先徵求你的同意。該對話中會出現一張[核准卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approvals)，列出供應商、資料夾或儲存庫，以及提示：

```text
This agent wants to start sessions on this relay (claude, the default folder).
Sessions it starts use this relay's accounts.
```

| 你的選擇 | 會發生什麼 |
|---|---|
| **Allow**（允許） | session 會啟動。此對話的 agent 之後可以再啟動更多 session，不必再次詢問，中繼重新啟動後也一樣。 |
| **Deny**（拒絕） | 只拒絕這一次呼叫。 |

<kbd>0.9.16 新增</kbd> 當 agent 為新 session 指定了一個 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents)時，卡片的詳細資訊列會顯示它要放到哪裡，例如 `Group: Release 2.4 (grp_…)`。群組會在卡片出現之前先查詢；不存在的群組會直接被拒絕，不會顯示卡片。<kbd>0.9.34 新增</kbd> 還不是群組的名稱，只有經你許可才會建立群組；請參閱 [agent 與 Session 群組](#groups)。

核准屬於對話，而不屬於中繼：其他對話中的 agent 必須自己另外徵求核准。

在 *ask* 和 *plan* [中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tools)下，你會更常被詢問。在這些模式中，每個會改變某些東西的動作都會先詢問：啟動 session、對 session 下提示、回答它的提問、<kbd>0.9.16 新增</kbd> 變更它的設定、停止以及封存它。

<a id="rules"></a>

## 規則

| 規則 | |
|---|---|
| 最多 4 個同時工作 | 在一個對話的 agent 所啟動的 session 中，最多 4 個可以同時有排入佇列或正在執行的回合。第五個會被拒絕，直到其中一個完成為止。 |
| 只有一層 | 由 agent 啟動的 session 本身不能再啟動 session，<kbd>0.9.16 新增</kbd> 除非你為該 session 允許這麼做（[見下文](#may-create)）。 |
| 不能作用於自己 | agent 不能對它所在的對話下提示、停止、封存、等待或回答，<kbd>0.9.16 新增</kbd> 也不能變更它的設定。 |
| <kbd>0.9.16 新增</kbd> 變更設定 | agent 可以自由變更由它自己的對話所啟動之 session 的設定。其他任何 session，不論是你的還是其他 agent 的，每個對話都需要你按一次 **Allow**。請見 [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#update-session)。 |
| 迴圈保護 | 當 agent 已向其他 agent 傳送 30 則提示，而中間你沒有傳送任何訊息時，下一則提示會用卡片詢問你。<kbd>0.9.28 新增</kbd> 這個數字可以在設定中調整。見[迴圈保護](#loop-guard)。 |
| 你的帳戶 | agent 啟動的 session 會使用此中繼的供應商帳戶執行，並計入這些帳戶的[用量](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。 |
| 不會自動幫你清理 | 中繼從不會自行封存這些 session。它們會留在你的清單中，直到你封存或刪除它們，或由 agent 封存其中一個。 |

<a id="may-create"></a>

## 讓已啟動的 session 啟動 session <kbd>0.9.16 新增</kbd>

由 agent 啟動的 session 不能自行啟動 session。若要為某個這樣的 session 解除這項限制，請開啟它的 [**🧠** 對話框](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#dialog)，並開啟 **Agents in this conversation may start sessions (even though an agent started it)**（允許此對話中的 agent 啟動 session，即使它由 agent 啟動）。這個開關只會在由 agent 啟動的 session 中顯示。

其他規則仍然適用：最多 4 個同時工作、第一個 session 需要你的 **Allow**，以及 **Agents may start and use sessions on this relay**。只有你能設定這個開關：agent 不論來自此中繼還是配對的中繼，都會被拒絕。agent 在 `list_sessions` 和 `read_session` 中會看到它是 `"mayCreateSessions": true`。

<a id="what"></a>

## Agent 可以啟動什麼

可以是中繼上任何已啟用[供應商](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的 session：GitHub Copilot、OpenAI、Claude、Claude API、Cursor、Grok、DeepSeek 或 Claude Cloud。<kbd>0.9.25 新增</kbd> OpenAI Image 對話也可以：見[圖片](#images)。在 0.9.25 之前，agent 無法啟動這種對話。

- **在資料夾中。** agent 可以指定工作資料夾。如果沒有指定，session 會使用中繼的預設資料夾。
- **在儲存庫中（Claude Cloud）。** 雲端 session 使用 GitHub 儲存庫（可選擇指定分支），而不是資料夾。它會在 Anthropic 的沙箱中，於全新複製的儲存庫上工作，因此 agent 必須告訴它要在哪個分支上工作，並要它推送變更。

agent 也可以選擇模型、中繼模式和 reasoning effort。它沒有指定的部分，會沿用它所在的 session。

<kbd>0.9.20 新增</kbd> 在你要求時，agent 可以把 session 啟動為[僅限計畫](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#plan-only)，或鎖定現有的 session：之後 agent 就無法讓它離開 *plan*，為它指定其他模式的 agent 會被拒絕，並收到 `plan_only`。僅限計畫的對話中的 agent 本身也視為處於 *plan*，所以它的寫入動作會先詢問你，而它啟動 session 時若沒有指定模式，該 session 會以 *plan* 開始。詳細說明在[參考資料](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#plan-only)中。

<kbd>0.9.20 新增</kbd> 對現有 session 下的提示會保留該 session 的中繼模式，除非 agent 指定了模式。在 0.9.20 之前，它會以 agent 自己的模式執行，所以 *plan* agent 會讓它下提示的 session 進入 *plan*。

新的 session 對啟動它的對話一無所知。它只會收到 agent 為它撰寫的提示。如果某個已啟動的 session 似乎缺少上下文，就該從這裡著手：開啟它並閱讀第一則訊息。

<a id="images"></a>

## 圖片 <kbd>0.9.25 新增</kbd>

agent 可以在這個中繼或配對的中繼上啟動 [OpenAI Image 對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)，並對它下提示：「讓一個圖片 session 為文件網站畫兩張橫向的主視覺圖片，然後把比較好的那張放進 `docs/assets/`。」這和你自己啟動的對話相同，所以你可以開啟它，看著圖片連同預覽和費用行一起出現。

- **對話。** agent 要求供應商 `openai`，並傳入 `images` 或 `image`：只帶一個預設的 `image`，甚至 `{}`，就足夠了。沒有指定模型時，對話接著會使用中繼的預設圖片模型（見[開始圖片對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-start)）。只指定供應商 `openai` 則會改為開啟一個與 OpenAI agent 的文字對話。
- **選項。** 每個提示都可以設定尺寸、品質、數量（1 到 4）、格式和背景，或指定一個[預設](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-presets)，包括你自己的。它也可以設定對話自己的預設值，之後的每個提示都從這些值開始。
- **作為依據的圖片。** 它可以附加最多 4 個 PNG、JPEG 或 WebP 檔案，每個最大 20 MB，以執行該圖片對話的中繼上的路徑指定。只要有檔案被拒絕，就什麼都不會傳送；如果 agent 當時正在啟動新的圖片對話，該對話已經存在，只是沒有第一個提示，agent 可以再次傳送給它。只接受兩類檔案：圖片對話工作資料夾內的檔案，以及該中繼上某個 session 生成的圖片。中繼會循著連結找到實際的檔案，並拒絕指向其他地方的連結。它絕不讀取自己的資料目錄、上傳檔案、資料庫或設定檔、網路路徑，也不讀取開頭位元組不是 PNG、JPEG 或 WebP 的檔案，不論檔名寫的是什麼。
- **傳回什麼。** 回覆會列出圖片及其在該中繼上的路徑，讓 agent 可以把其中一張附加到下一個提示，或複製到專案中。模型沒有寫文字時，回覆會像 `1 image · 1536x1024 · gpt-image-2` 這樣。預覽絕不會傳到 agent。
- **費用。** agent 的圖片回合會計入中繼的[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#daily-cap)。達到上限後，agent 的提示會被拒絕，什麼都不會傳送；agent 會被告知要詢問你，而只有你能允許當天繼續使用。它可以用 `usage` 動作讀取今天的圖片花費。

配對的中繼必須執行 0.9.25 或更新版本才能這樣做；較舊的中繼會在建立或傳送任何內容之前就被拒絕。參數在[參考資料](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#images)中。

<a id="what-you-see"></a>

## 你會看到什麼

- **在標題列中**，由 agent 啟動的 session 會在標題下方帶有 **via agent · "title"**（經由 agent · 「title」），其中是 agent 所在對話的標題；點選它會開啟那個對話。<kbd>0.9.21 新增</kbd> **在[對話清單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#info)中**，它那一列有個 **ⓘ**，其選單寫著 *Started by an agent in “title”*（由「title」中的 agent 啟動），同樣會開啟那個對話。0.9.21 之前，該列帶有 **via agent** 這一行。
- <kbd>0.9.11 新增</kbd> **在群組中。** 該 session 會縮排顯示在啟動它的對話下方，位於一個 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)中，群組的標題列會彙總哪些正在執行、哪些在等你。<kbd>0.9.16 新增</kbd> 如果 agent 指定了既有的群組，session 就會改放在那個群組中。<kbd>0.9.34 新增</kbd> 經你許可，agent 也可以為它[建立新的群組](#groups)。
- **在訊息上**，agent 傳送的提示會帶有一個徽章，上面有相同的標記和 agent 的模型，讓你能和自己的訊息區分。
- **在 agent 的回覆中**，每次呼叫都會顯示為一行帶 🛰️ 的活動列：動作以及它送往的 session。
- **提問。** 如果已啟動的 session 提出問題，它的卡片會照常在該 session 中等待。啟動它的 agent 會被告知這個提問；它被指示要把問題轉給你，而不是自己回答，除非你告訴過它可以自行決定。

<a id="waiting"></a>

## Agent 會等多久

agent 對 session 下提示後，會等待回覆一段時間，時間到了就取得當下已有的內容；之後它可以再次等待。開關下方的滑桿 **Longest wait per tool call**（每次工具呼叫的最長等待）設定單次等待的最長時間：預設 10 分鐘，範圍為 2 到 60 分鐘。

當此中繼的 agent 等待配對中繼上的 session 時，這個上限同樣適用，因此無論開關是否開啟，都可以調整滑桿。

等待中的回合仍會計入 [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)（設定 → 一般）下的 **Max turn duration**（回合最長時間）。對於耗時超過一個回合應有長度的工作，agent 可以改為[監看這些 session](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#watching)，並在它們完成時被喚醒。

<kbd>0.9.28 新增</kbd> agent 沒等到的回覆不會遺失。當它傳送提示時沒有等待，或等待時間已到，回覆之後會自行進入它的對話，成為一則[遲來的回覆](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#late-replies)。

<a id="loop-guard"></a>

## 迴圈保護

互相下提示的 agent 可能會沒完沒了。迴圈保護就是用來阻止這種情況：一個對話的 agent 向其他 agent 傳送了一定數量的提示，而中間你沒有傳送任何訊息時，它的下一則提示就會等你點頭。它會計算傳給此中繼及配對中繼上 session 的提示，不論 **Agents may start and use sessions on this relay** 是否開啟。傳送提示、啟動 session，以及傳到其他 session 的[排程提示](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#target)都各算一次。<kbd>0.9.16 新增</kbd> 只有你自己寫的訊息才算是你的：中繼事件、用量上限後的接續訊息，以及重新啟動後的註記都不會重設計數。

<a id="loop-guard-setting"></a>

### 設定 <kbd>0.9.28 新增</kbd>

<a href="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-loop-guard.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46" alt="OAR 設定的中繼分頁中的 Agent session 區塊：agent session 的開關、每次工具呼叫的最長等待、設為 30 則提示後詢問的迴圈保護欄位，以及一列帶有撤銷按鈕的「已關閉迴圈保護的對話」"></picture></a>

[**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relays) 中 **Agent sessions** 下的 **Loop guard**（迴圈保護）決定要在幾則提示之後，讓下一則先詢問你：預設 30，可設 10 到 500，每級 10，或設 0 表示永不詢問。旁邊的標籤會顯示 *Ask after 30 prompts*（30 則提示後詢問），設為 0 時則顯示 *Never ask*（永不詢問）。變更會立即生效，連已在進行中的計數也一樣。計數本身只保存在記憶體中：中繼重新啟動後，每個對話的計數都從 0 開始。在 0.9.28 之前，上限固定為 30，無法變更。

<a id="loop-guard-card"></a>

### 卡片

卡片會出現在想要繼續的那個 agent 的對話中，不論是哪種[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tools)：

```text
The agent has sent 30 prompts to other agents since your last message. Let it go on?
```

| 你的選擇 | 結果 |
|---|---|
| **Allow** | 這則提示會送出，計數重新開始。 |
| **Allow for this session**（在此 session 中一律允許）<kbd>0.9.28 新增</kbd> | 同上，而且迴圈保護在該對話中不再詢問，直到你撤銷為止。這在中繼重新啟動後依然有效，對話被[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)時會跟著對話移轉，對話被封存或刪除時則結束。 |
| **Deny** | 這則提示會被拒絕。 |

<kbd>0.9.28 新增</kbd> 在 **Loop guard** 設定下方，**Loop guard off for:**（已關閉迴圈保護的對話）會列出你曾回答 **Allow for this session** 的每個對話，各自附有 **Revoke**（撤銷）。**Revoke** 會讓迴圈保護在該對話中重新計數並詢問。

<kbd>0.9.28 新增</kbd> 迴圈保護卡片一定會從它所在的中繼傳送[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，即使開著 OAR 分頁也一樣。在 0.9.28 之前，只要有分頁開在任何 session 上，就算是已看過這張卡片，所以那個中繼和配對的中繼都不會推播它，agent 可能就在卡片上默默等待而沒人發現。

<a id="loop-guard-reports"></a>

### 回報給啟動它的 session <kbd>0.9.28 新增</kbd>

由 agent 啟動的 session 可以回報而不計數。它對「啟動它的那個 agent 所在的 session」所做的 `send`，只要它的回合中至少有一則該 session 的提示，且除了這些提示和你自己的訊息之外別無其他，就不會計入。回合中若有中繼事件、排程提示或接續，仍然會計入；啟動方 session 自己傳給它的提示也一樣會計入。

<a id="loop-guard-schedule"></a>

### 被暫緩的排程 <kbd>0.9.28 新增</kbd>

觸發到其他 session 的[排程](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，計算方式和提示一樣。當迴圈保護將它暫緩時，設定該排程的對話中會出現一張卡片。它是一則緊急的[提問](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，所以也會出現在 [Inbox](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#inbox) 中，並傳送推播通知：

```text
Schedule '<schedule>' into '<session>' is held by the loop guard (30 prompts since your last message).
```

| 你的選擇 | 結果 |
|---|---|
| **Allow once**（僅允許一次） | 計數重新開始，被暫緩的觸發就可以送出。 |
| **Allow for this session** | 迴圈保護在該對話中不再詢問，同上。 |
| **Leave held**（維持暫緩） | 觸發維持暫緩，直到你在設定它的對話中發言為止。 |

這張卡片不會擋住該對話的 agent。當該對話的某次觸發再度送出時，卡片會被撤回；在 `unschedule` 之後，它會留著，直到你回答或關閉它為止。

<a id="groups"></a>

## Agent 與 Session 群組 <kbd>0.9.34 新增</kbd>

以 `relay_tool` 啟動或移動 session 的 agent，可以指定一個還不存在的 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents)。加入既有的群組不需要其他任何步驟。新的群組只有經你許可才會建立，許可有三種方式：

- 在 [**Settings → Relays → Agent sessions**](#groups-setting) 中把 **Create session groups**（建立 session 群組）設為 **Always allow**（一律允許）；
- 先前在該對話中回答過 **Allow for this session**；
- agent 正在執行的回合上顯示的卡片。

沒有你的許可，什麼都不會被建立、啟動或變更，agent 會得知原因。你在 agent 所在的中繼上作答，群組位於配對的中繼上時也一樣。

<a id="groups-card"></a>

### 卡片

當 **Create session groups** 為 **Ask**（詢問）時，卡片會出現在想建立群組的 agent 所在的對話中：

| 你選擇 | 結果 |
|---|---|
| **Allow once** | 只建立這一個群組。 |
| **Allow for this session** | 建立這個群組，且這個對話的 agent 從此可以不經詢問建立群組。 |
| **Always allow** | 建立這個群組，且此中繼上的每個 agent 都可以不經詢問建立群組：**Create session groups** 會設為 **Always allow**。 |
| **No**（否） | 什麼都不會被建立、啟動或變更。 |

**Allow for this session** 隨其對話結束：在你封存或刪除該對話時。

<a id="groups-setting"></a>

### 設定

在 [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relays) 的 **Agent sessions** 下，**Agent rights**（agent 權限）管理這項權限：

- **Create session groups**：**Ask**（預設）會顯示上方的卡片；**Always allow** 讓此中繼上的每個 agent 都可以不經詢問建立群組。
- 下方列出你回答過 **Allow for this session** 的 session，最新的在前，各自附有 **Revoke**。**Revoke** 會讓卡片在該 session 中再次詢問。

<a id="groups-rules"></a>

### 不變的部分

- 不存在的 ID，或多個群組共用的名稱，會被拒絕，什麼也不會建立。
- 執行較舊 OAR 的配對的中繼不會為 agent 建立群組：在那裡啟動的 session 不屬於任何群組，agent 會收到說明；把那裡的 session 移入該中繼沒有的群組會被拒絕，什麼也不會改變。
- agent 建立的群組在最後一個 session 離開後消失。
- 重新命名、解散和重新排列群組仍然由你來做。

<a id="by-provider"></a>

## 依供應商

| 供應商 | 可以啟動並使用其他 session | 可以由 agent 啟動 |
|---|---|---|
| Claude | 是 | 是 |
| GitHub Copilot 和 OpenAI | 是 | 是 |
| Cursor | 是 | 是 |
| Grok | 是 | 是 |
| DeepSeek <kbd>0.9.17 新增</kbd> | 是 | 是 |
| Claude Cloud | 否：中繼的工具無法進入雲端沙箱 | 是，使用儲存庫而不是資料夾 |
| OpenAI Image | 否 | <kbd>0.9.25 新增</kbd> 是，見[圖片](#images) |

除此之外，agent session 在所有供應商上的運作方式都相同。

<a id="troubleshooting"></a>

## 無法正常運作時

| 發生什麼情況 | 原因與處理方式 |
|---|---|
| agent 說它沒有可用的工具 | 開關是關閉的，或對話的 agent 在你開啟開關之前就已啟動。請見[啟用](#setup)。 |
| agent 回報 `REMOTE_RELAY_SESSION_LIMIT` | 它有四個 session 仍在工作。它必須等其中一個完成。 |
| agent 回報 `REMOTE_RELAY_NESTED_SESSION` | 這個 agent 本身就在一個由 agent 啟動的 session 中執行。只有你自己的對話中的 agent 才能啟動 session。 |
| agent 回報 `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | 它要求的供應商在此中繼上未啟用。<kbd>0.9.18 新增</kbd> 若是[計費切換](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#send-billing)，也可能是：Claude API 或 Claude 尚未設定，或已達本月的[上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#monthly-cap)；`remoteCode` 會指出是哪一個。 |
| <kbd>0.9.34 新增</kbd> agent 回報 `AGENT_RIGHT_REQUIRED` | 它指定了一個不存在的 session 群組，而你沒有允許它建立。什麼都沒有變更。請參閱 [agent 與 Session 群組](#groups)。 |
| agent 的回合在等待時結束 | 等待時間超過了 **Max turn duration**。請它使用較短的等待時間，或改為監看這些 session。 |

所有錯誤碼都列在[錯誤](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#errors)中。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/agents-together/agent-sessions/">oar.sh/zh-tw/docs/agents-together/agent-sessions/</a> 的副本。在此處所做的變更會被覆寫。</sub>
