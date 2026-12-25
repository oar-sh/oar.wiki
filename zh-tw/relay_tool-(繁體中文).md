<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/relay_tool) · [Deutsch](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

有了 `relay_tool`，agent 就能操作[*其他 session*](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：列出並讀取它們、對其中一個下提示、啟動新的 session、等待回覆、回答另一個 agent 提出的問題、停止或封存 session，還可以要求在它監看的 session 發生事情時被喚醒。<kbd>0.9.39 新增</kbd> 它也能在你從自己的 Chrome 分享的分頁中工作（[`browser`](#browser)）。

它能連到兩種中繼：

- **此中繼**，也就是 agent 本身執行所在的中繼。agent 可以把部分任務交給這裡的其他 session。在你啟用之前都是關閉的。<kbd>0.9.7 新增</kbd>
- **配對的中繼**，也就是你已和此中繼[配對](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#pairing)的其他 OAR 中繼，例如你工作站上的中繼和伺服器上的中繼。在每個對話中都是鎖定的，直到你提到該中繼。

每個提供此工具的供應商，工具都相同；哪些供應商提供、用什麼名稱，請見[依供應商](https://github.com/oar-sh/oar/wiki/Agent-%E5%B7%A5%E5%85%B7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#by-provider)。

<a id="name"></a>

## 名稱 <kbd>0.9.18 新增</kbd>

在 0.9.17 及更早版本中，這個工具叫做 `remote_relay`。現在它在每個供應商上都列為 `relay_tool`（Claude 的 agent 看到的是 `mcp__relay__relay_tool`），動作和欄位都相同。以舊名稱寫下的工具記錄行，仍會顯示為這個工具。

- **你更新時正在執行的 session。** session 的 agent 在它的 worker 啟動時取得工具清單，而 worker 在中繼重新啟動期間會持續執行。這類 session 的 agent 仍以 `remote_relay` 的名稱持有這個工具，直到它的 worker 再次啟動，例如在 [**Kill session**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#kill)（強制結束 session）之後。它的呼叫照樣有效：不論用哪個名稱，都以相同方式到達中繼。中繼以 Linux 服務執行時，worker 可能會隨中繼一起停止，回來時就會使用新名稱。
- **OAR 自己的 MCP 伺服器**（Grok 使用它）仍會執行對 `remote_relay` 的呼叫，但不再列出它。
- **你自己的指示。** 如果你的指示、權限規則或 hook 提到 `remote_relay` 或 `mcp__relay__remote_relay`，請改成 `relay_tool` 或 `mcp__relay__relay_tool`：在 OAR 的 MCP 伺服器之外，舊名稱會被拒絕。

<a id="what-you-see"></a>

## 你會看到什麼

- **核准卡片。** 在 agent 於對話中啟動第一個 session 之前、第一次監看 session 之前，以及對話處於 *ask* 或 *plan* [中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tools)時的每個寫入動作之前，[提問卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approvals)都會先詢問。
- **回覆中的工具呼叫。** agent 的活動會以 🛰️ 顯示每次呼叫，以及動作、中繼和 session。
- **「via agent」**（經由 agent）。agent 啟動的 session 會在[對話清單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#row)中和它的標題下方帶有 **via agent · "title"**（經由 agent · 「title」），寫出 agent 所在的對話。<kbd>0.9.11 新增</kbd> 它位於該對話下的 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)中，<kbd>0.9.16 新增</kbd> 或位於 agent 指定的群組中。
- **「↗ from …」**（來自 …）。agent 傳送的提示，在接收端會帶有一個徽章，寫出傳送端的中繼、session 和模型。
- **監看。** 監看其他 session 的對話，標題列會顯示 **watching N sessions**（正在監看 N 個 session）；[小標籤](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#chip)會列出它的訂閱，每個訂閱都有一個 **Unsubscribe**（取消訂閱）按鈕。被監看的 session 會顯示 [**watched**（監看）徽章](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#badge)。

<a id="setup"></a>

## 啟用

<kbd>0.9.44 新增</kbd> 除了 Claude Cloud 之外，每個 session 在每個供應商上都有 `relay_tool`（Claude Cloud 的沙箱和以前一樣沒有它），中繼會判斷每一次呼叫。agent 能用它連到什麼，取決於下列各項：

| 要讓 agent 操作 | 這樣做 |
|---|---|
| 此中繼 | 開啟 **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay**（設定 → 中繼 → Agent session → agent 可在此中繼上啟動並使用 session）。預設關閉。 |
| 另一個中繼 | 在 **Settings → Relays** 下[配對它](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#pairing)，然後在對話中[提到它](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#unlock)（`@name`）。 |
| <kbd>0.9.39 新增</kbd> 你自己的 Chrome | 開啟 **Settings → Browser link → Agents may use linked browsers**（設定 → 瀏覽器連結 → agent 可使用已連結的瀏覽器），並連結一個瀏覽器。這樣即使沒有配對任何中繼、agent session 也已關閉，`relay_tool` 仍能連到它。見[瀏覽器連結](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。 |

沒有配對任何中繼、agent session 也已關閉時，[`list_relays`](#list-relays) 會說明這一點。

0.9.44 之前，session 的 CLI 會在啟動時詢問中繼是否要列出這個工具，而且只有在上表某一列成立時才會列出。你開啟設定時已在執行的對話，要等它的 agent 再次啟動後才會有這個工具；在中繼重新啟動期間或中繼忙碌時啟動的 CLI，在 CLI 重新啟動之前都沒有這個工具。

<a id="relay"></a>

## 指定中繼

除了 `list_relays` 以外，每個動作都作用於一個中繼，以 `relay` 指定：

- `"this"`，或此中繼自己的名稱，就是 agent 執行所在的中繼。不需要提到它。
- 配對的中繼以它的中繼名稱或主機指定，和 `list_relays` 顯示的一樣。

四個訂閱動作，以及 <kbd>0.9.16 新增</kbd> 三個排程動作和三個提問動作，可以省略 `relay`，此時代表 `"this"`。排程只能在此中繼上運作。

<a id="locked"></a>

### 鎖定與解鎖

[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#unlock)在對話中會保持 **locked**（已鎖定），直到發生下列其中一件事：

- 你在自己的某則訊息中提到它：輸入 `@` 並選取它，或寫出它的名稱或主機名稱。名稱是 IP 位址或 `localhost` 的中繼，只有前面加上 `@` 才算數。
- 該中繼上的 agent 在對話中寫入訊息。之後該中繼就會開放，讓這裡的 agent 可以回答。

一旦解鎖，它在對話的其餘部分都保持開放。鎖定的中繼會拒絕 `list_relays` 以外的每個動作；agent 會被告知要請你提到該中繼。

<a id="permissions"></a>

## 權限與核准

<a id="agents-may"></a>

### 配對的中繼允許什麼

每個配對的中繼在 **Settings → Relays** 下都有一個 [**Agents may**](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents-may)（agent 可以）等級。新的配對一開始是 **Full**（完整存取）。

| 等級 | 動作 |
|---|---|
| **Read only**（唯讀）（`read`） | `relay_info`、`usage`、`list_sessions`、`read_session`、`read_task_output`、`wait`、`subscribe`、`unsubscribe`、`list_subscriptions`、`transfer_subscriptions` |
| **Read and prompt**（讀取並傳送提示）（`prompt`） | 上述全部，再加上 `send` |
| **Full**（`full`） | 上述全部，再加上 `create_session`、<kbd>0.9.16 新增</kbd> `update_session`、`stop`、`archive`、<kbd>0.9.39 新增</kbd> `browser`；`answer_question` 也包含在內，但 <kbd>0.9.27 新增</kbd> 它對每個問題都會被拒絕（[見下文](#answer-question)） |

`list_relays` 不需要任何等級。此中繼本身一律算作 **Full**。

在另一端，[**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#inbound)（接受其他中繼 agent 的提示）（配對中繼上的 **Settings → Relays**）會關閉其他中繼的 agent 在那裡可能變更或監看的一切：對 session 下提示、啟動、回答、停止和封存 session，以及訂閱它們。列出和讀取 session、讀取任務輸出、等待、`relay_info` 和 `usage` 仍然可用。

<a id="approvals"></a>

### 什麼時候會詢問你

| 情況 | 會發生什麼 |
|---|---|
| 對話處於 *ask* 或 *plan* [中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tools)，而 agent 呼叫寫入動作（`send`、`create_session`、`update_session`、`answer_question`、`stop`、`archive`） | 每次都會有提問卡片詢問你。 |
| <kbd>0.9.16 新增</kbd> 對話第一次對某個中繼上、不是由這個對話啟動的 session（你的、另一個 agent 的，或啟動這個 agent 的那個）呼叫 `update_session` | 卡片會寫出 session 以及會變更的內容。**Allow**（允許）涵蓋該對話之後對該中繼上這類 session 的變更。**Deny**（拒絕）會拒絕這次呼叫。請見 [`update_session`](#update-session)。 |
| 對話中第一次在此中繼上呼叫 `create_session` | [核准卡片](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)會顯示供應商、資料夾或儲存庫、<kbd>0.9.16 新增</kbd> 它指定的群組，以及提示。**Allow** 涵蓋該對話的 agent 之後啟動的每個 session，中繼重新啟動後也一樣。**Deny** 只拒絕那一次呼叫。 |
| <kbd>0.9.34 新增</kbd> `create_session` 或 `update_session` 指定了一個還不存在的 session 群組，而 **Create session groups**（建立 session 群組）為 **Ask**（詢問），且該對話沒有對此的 **Allow for this session**（在此 session 中一律允許） | agent 的回合上出現一張卡片：**Allow once**（僅允許一次）、**Allow for this session**、**Always allow**（一律允許）或 **No**（否）。請見[建立群組](#create-group-new)。 |
| 對話在某個中繼上第一次 `subscribe`，以及每次對 `all` 的 `subscribe` | [核准卡片](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)會寫出 session 和中繼。 |
| `transfer_subscriptions` | 一律詢問。 |
| agent 在沒有你的訊息的情況下，已對其他 agent 傳送 30 則提示，也就是[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard) | 下一個會先詢問，不論哪種模式。**Allow** 會重新開始計數。<kbd>0.9.28 新增</kbd> **Allow for this session**（在此 session 中一律允許）還會讓該對話不再詢問，直到你在 **Settings → Relays** 中撤銷為止；數量就是那裡的 **Loop guard**（迴圈保護）設定，0 表示永不詢問。<kbd>0.9.16 新增</kbd> 只有你寫的訊息才會重設計數；中繼事件、用量上限的後續訊息，以及重新啟動後的註記都不會。對其他 session 的排程也會計入（[排程](#schedules)）。<kbd>0.9.28 新增</kbd> 呼叫者的回合中只有「啟動呼叫者的那個 agent 所在的 session」的提示和你自己的訊息時，對那個 session 的 `send` 不會計入。 |
| <kbd>0.9.16 新增</kbd> 在 *ask* 或 *plan* 模式下為另一個 session 呼叫 `schedule` | 提問卡片會寫出時間和提示。為 agent 自己的對話排程則不會詢問。 |

<kbd>0.9.20 新增</kbd> [僅限計畫](#plan-only)的對話中的 agent，在這些規則中視為處於 *plan*，在 **Approve plan**（核准計畫）之後那一個 *agent* 回合期間也一樣。它的 `create_session` 預設也是 *plan*。`send` 的卡片只有在 agent 指定了模式時才會顯示模式。

<a id="local-rules"></a>

### 此中繼上 session 的規則

- **最多 4 個同時工作。** 在一個對話的 agent 啟動的 session 中，最多 4 個可以同時有[排入佇列或執行中的回合](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#queue)。第五個會被拒絕，直到其中一個完成。
- **只有一層。** 由 agent 建立的 session 本身不能建立 session，<kbd>0.9.16 新增</kbd> 除非你為它開啟了 [**Agents in this conversation may start sessions**](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#may-create)（允許此對話中的 agent 啟動 session）。此時 `list_sessions` 和 `read_session` 會顯示 `"mayCreateSessions": true`。沒有任何 agent 能設定這個開關。
- **不能對自己。** agent 不能對它所在的對話 `send`、`wait`、`stop` 或 `archive`，也不能回答自己的問題，<kbd>0.9.16 新增</kbd> 或變更它的設定。
- **你的帳戶。** agent 啟動的 session 使用此中繼的供應商帳戶，並計入它們的[用量](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- 中繼永遠不會自行封存這些 session。它們會留在你的清單中，直到你封存或刪除它們，或由 agent 封存其中一個。

<a id="across-relays"></a>

### 跨中繼

- 已經跨過兩個中繼的提示，不會再傳給第三個中繼，除非該中繼是你自己解鎖的。讀取和等待永遠不受此限制。
- <kbd>0.9.26 新增</kbd> 由配對中繼上的 agent 啟動的 session，一律可以 `send` 給啟動它的那個 session，即使它的回合也在處理來自自己中繼上其他 session 的提示也一樣。那個中繼上的其他 session、第三個中繼和 `create_session` 仍受這項限制。
- 另一個 agent 收到的提示，開頭會有一行說明是另一個 agent 在和它對話：
  `[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`。
- 以這種方式啟動的回合，不會在另一個中繼上傳送「reply ready」[通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#events)。提問卡片仍會通知。
- 遠端[位址](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#addresses)必須使用 `https://`。純 `http://` 只接受迴路位址和私人網路範圍。

<a id="actions"></a>

## 動作

每次呼叫都要指定一個 `action`。下表列出每個動作需要什麼；等級是配對中繼上允許該動作的最低 **Agents may** 設定。

| 動作 | 作用 | 需要 | 等級 |
|---|---|---|---|
| [`list_relays`](#list-relays) | 各個中繼，以及每個是否已解鎖 | | 無 |
| [`relay_info`](#relay-info) | 中繼的供應商、模型和資料夾，以摘要或完整形式提供 | `relay` | read |
| [`usage`](#usage) | 每個供應商的方案還剩多少 | `relay` | read |
| [`list_sessions`](#list-sessions) | 尋找 session | `relay` | read |
| [`read_session`](#read-session) | 讀取 session 最近的訊息 | `relay`、`session` | read |
| [`read_task_output`](#read-task-output) | 讀取背景指令輸出的結尾 | `relay`、`session`、`task_id` | read |
| [`read_worker_log`](#read-worker-log) | <kbd>0.9.30 新增</kbd> 讀取呼叫端 session 自己的 worker 記錄的結尾 | `relay` `"this"` | 僅限此中繼 |
| [`send`](#send) | 對現有的 session 下提示 | `relay`、`session`、`text` | prompt |
| [`create_session`](#create-session) | 以第一個提示啟動 session | `relay`、`text` | full |
| [`update_session`](#update-session) | <kbd>0.9.16 新增</kbd> 變更 session 之後回合的設定 | `relay`、`session`、一項設定 | full |
| [`wait`](#wait) | 繼續等待回覆 | `relay`、`session`、`message_id` | read |
| [`answer_question`](#answer-question) | 回答另一個 agent 提出的問題 | `relay`、`question_id`、`answer` 或 `choices` | full |
| [`stop`](#stop) | 停止執行中的回合 | `relay`、`session` | full |
| [`archive`](#archive) | 封存 session | `relay`、`session` | full |
| [`subscribe`](#subscribe) | 在 session 發生事件時被喚醒 | `sessions` | read |
| [`unsubscribe`](#unsubscribe) | 結束訂閱 | `subscription_id` | read |
| [`list_subscriptions`](#list-subscriptions) | 顯示訂閱 | | read |
| [`transfer_subscriptions`](#transfer-subscriptions) | 接手另一個對話的訂閱 | `from` | read |
| [`schedule`](#schedule) | <kbd>0.9.16 新增</kbd> 讓此中繼稍後把提示排入佇列，一次或重複 | `text`、`at` 或 `every_minutes` | 僅限此中繼 |
| [`list_schedules`](#list-schedules) | <kbd>0.9.16 新增</kbd> 顯示對話的排程 | | 僅限此中繼 |
| [`unschedule`](#unschedule) | <kbd>0.9.16 新增</kbd> 結束排程 | `schedule_id` | 僅限此中繼 |
| [`ask`](#ask) | <kbd>0.9.16 新增</kbd> 向你提問，但不等待回答 | `question` | 自己的 session 不需要；其他 session 需要 prompt |
| [`list_questions`](#list-questions) | <kbd>0.9.16 新增</kbd> 顯示對話的 ask 提問 | | read |
| [`withdraw`](#withdraw) | <kbd>0.9.16 新增</kbd> 收回 ask 提問 | `question_id` | read |
| [`list_projects`](#projects) | <kbd>0.9.35 新增</kbd> 列出專案 | | read |
| [`read_project`](#projects) | <kbd>0.9.35 新增</kbd> 讀取專案的里程碑、切片、連結和近期歷程 | `project` | read |
| [`next_slice`](#projects) | <kbd>0.9.35 新增</kbd> 指出第一個相依項目皆已驗證的就緒切片 | `project` | read |
| [`update_slice`](#projects) | <kbd>0.9.35 新增</kbd> 推進切片、變更其備註或新增連結 | `project`、`slice` | prompt |
| [`update_project`](#projects) | <kbd>0.9.35 新增</kbd> 建立專案、修改專案、規劃其里程碑和切片、關閉里程碑 | `project` | full |
| [`browser`](#browser) | <kbd>0.9.39 新增</kbd> 在你從自己的 Chrome 分享的分頁中工作 | `relay`、`op` | full |
| [`list_pipelines`](#pipelines) | <kbd>0.9.45 新增</kbd> 列出管線，每條附有其 `use` 行 | | read |
| [`read_pipeline`](#pipelines) | <kbd>0.9.45 新增</kbd> 讀取一條管線：文字、問題、修訂版、開關、呼叫 | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>0.9.45 新增</kbd> 建立、變更、啟用、刪除或還原一條管線 | `pipeline`、`version`（`create` 時不需要） | full |
| [`run_pipeline`](#pipelines) | <kbd>0.9.45 新增</kbd> 啟動一次執行，可用 `wait_seconds` 等待 | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>0.9.45 新增</kbd> 讀取一次執行及其步驟，或列出一條管線的執行 | `run` 或 `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>0.9.45 新增</kbd> 暫停、繼續、取消、停止、重試、退回工作，或設定管線的開關 | `run` 和 `control`，或 `pipeline` 和 `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>0.9.45 新增</kbd> 提交 session 自己的管線步驟的結果；只有該步驟的 session 可以呼叫 | `run`、`step` | read |

<kbd>0.9.45 新增</kbd> 對於專案和管線，保存它們的中繼也會檢查等級：不論發出呼叫的中繼允許什麼，它都會依本表中的等級，以自己為那個配對的中繼設定的 **Agents may** 等級來限制其呼叫；提交檢查的結果需要 *prompt*，搬移專案、釋出認領和連結群組不需要等級。低於該等級時，回應是 `REMOTE_RELAY_FORBIDDEN`，寫出所需的權限和等級，不會讀取或變更任何東西；發出呼叫的 agent 看到的是被那個中繼禁止。儲存時沒有權限的配對維持 *full*；未知的權限視為 *read*。

結果是 JSON，<kbd>0.9.32 新增</kbd> 不帶縮排。成功的呼叫有 `"ok": true`、它作用的 `relay`，以及一行 `summary`；失敗的呼叫有 `"ok": false`、`code` 和 `error` 文字（[錯誤](#errors)）。下方範例顯示主要欄位，名稱和 id 都是虛構的。

<kbd>0.9.16 新增</kbd> 動作不接受的引數，絕不會被默默丟棄。`create_session` 和 `update_session` 會以 `REMOTE_RELAY_INVALID_INPUT` 拒絕呼叫，列出自己的引數，而且不做任何變更：
`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.`
其他動作仍會執行，並在結果的 `ignored` 中列出它沒有接受的引數，最多 20 個。空值（`null`、`""`、`false` 或空清單）算作沒有引數，因為有些供應商會傳送每個欄位。

<a id="finding"></a>

### 尋找中繼與 session

<a id="list-relays"></a>

#### `list_relays`

列出配對的中繼，包含 `name`、`url`、`online`、`version`、`permission` 和 `unlocked`。agent session 開啟時，此中繼會排在最前面，並標示 `"self": true`。也會傳回此中繼的等待上限。它是唯一不需要提到中繼、也不需要 `relay` 就能運作的動作。<kbd>0.9.44 新增</kbd> 在沒有配對任何中繼、agent session 也已關閉的中繼上，它會說明這一點。<kbd>0.9.46 新增</kbd> `list_relays` 和 `relay_info` 也會顯示某台中繼的 `storageHold`：`null`，或[儲存保護](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#storage-hold)及其原因、可用空間和起始時間。

```json
{ "action": "list_relays" }
```

```json
{
  "ok": true,
  "summary": "list_relays: 2 relays, 1 unlocked",
  "self": { "name": "desk" },
  "relays": [
    { "name": "desk", "self": true, "online": true, "version": "0.9.19", "permission": "full", "unlocked": true },
    { "name": "build-box", "url": "https://build-box.example.com", "online": true, "version": "0.9.19", "permission": "full", "unlocked": false }
  ],
  "limits": { "maxWaitSeconds": 600, "maxActiveSessions": 4 }
}
```

<a id="relay-info"></a>

#### `relay_info`

中繼提供什麼，讓 agent 可以為新 session 選擇供應商、模型和資料夾：它的名稱、版本和平台、是否接受 agent 提示、每個供應商及其模型和 reasoning effort、預設和最近使用的工作資料夾，以及[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#modes)。<kbd>0.9.30 新增</kbd> Copilot 已[關閉](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)的中繼會把 Copilot（`github`）列為尚未設定。從仍在 0.9.29 上的中繼看，它會被列為已設定，但在 Copilot 已關閉的這個中繼上，以 Copilot 進行的 `create_session` 一樣會被拒絕，也不會建立任何東西。<kbd>0.9.46 新增</kbd> 它會列出 `toolKeys`，即 session 的 [`tools`](#session-tools) 可以指定的 key。

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>0.9.32 新增</kbd> 沒有其他參數時，它會回覆摘要：每個供應商的 `modelCount` 和它的模型可用的 `efforts`，但沒有模型清單（<kbd>0.9.43 新增</kbd> 也沒有 `defaultModel`：沒有任何供應商有預設模型；在 0.9.43 之前，摘要會列出它，以及該模型可用的 effort）；最近有活動的 15 個 session 群組，`moreGroups` 會計算其餘的數量；八個最近使用的資料夾；以及一個說明如何取得更多內容的 `hint`。`provider` 會列出該供應商的模型及每個模型可用的 effort，`verbose: true` 則像 0.9.32 之前一樣回傳每份完整清單。未知的供應商會被拒絕，並附上名稱清單。回覆由 agent 所在的中繼產生，所以對執行 0.9.31 的配對中繼也是一樣的。

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>0.9.16 新增</kbd> 它也會在 `groups` 中列出中繼的 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，也就是在那裡呼叫 [`create_session`](#create-session) 時可以指定的群組：每個都有 `id`、`name`（側邊欄顯示的名稱；沒人命名的群組則是主 session 的標題）和 `memberCount`，最近有活動的群組排在最前面。只會列出至少有一個未刪除 session 的群組，最多 50 個；超過時，`groupsTotal` 會說明總共有多少個。<kbd>0.9.32 新增</kbd> 摘要會列出其中 15 個；`verbose: true` 會全部列出。其中不含成員 id 和標題。無法讀取中繼的群組時（例如因為它執行的是較舊的 OAR），`groups` 為 `null`，`groupsNote` 會說明原因，並說明 `create_session` 在那裡不能使用 `group`。

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>0.9.25 新增</kbd> 對於[圖片對話](#images)，它也會說明中繼是否接受提示中的圖片（`imageInputs`），並在 `imagePresets` 中列出提示可以指定的預設：五個內建預設和擁有者自己的預設。

<a id="usage"></a>

#### `usage` <kbd>0.9.10 新增</kbd>

中繼上每個供應商的方案還剩多少；請見 [Check Usage（檢查用量）](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。它讓 agent 在開始會花錢的工作之前先檢查：每個供應商的狀態及其計量（已用、額度、剩餘、使用率、重設時間），以及那裡是否有 Claude [用量上限暫停了回合](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。未設定或未追蹤的供應商會說明這點。<kbd>0.9.30 新增</kbd> 中繼上的 Copilot [關閉](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)期間，回應中沒有 Copilot 項目。<kbd>0.9.25 新增</kbd> `openaiImages` 會提供中繼今天的 OpenAI 圖片花費、它的[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#daily-cap)和剩餘額度，例如 `today USD 1.20 of the daily cap of USD 5.00 (24 %), USD 3.80 left`。絕不包含帳戶名稱、位址和 token。

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

列出 session，包含 `id`、`title`、`provider`、`model`、`state`、`cwd`、最後活動時間和訊息數。`state` 為 `running_turn`、`background_only`（agent 已回答，[背景工作](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)仍在執行）或 `idle`；`tasks` 列出背景 agent 和 shell 任務。

<kbd>0.9.11 新增</kbd> [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)中的 session 也有 `group`：它的 `id`、`name`，以及 session 在其中的 `role`，`head` 或 `member`。<kbd>0.9.16 新增</kbd>
`create_session` 可以把它建立的 session 放進現有的群組，而 [`update_session`](#update-session) 可以把 session 移進或移出群組。<kbd>0.9.34 新增</kbd> 兩者都只有經你[許可](#create-group-new)才會建立新的群組。重新命名、解散和重新排列群組仍由你負責。

<kbd>0.9.20 新增</kbd> [僅限計畫](#plan-only)的 session 有 `"planOnly": true`，在這裡和 `read_session` 中都是。

<kbd>0.9.21 新增</kbd> 有 worker 處理程序的 session 有 `worker`，在這裡和 `read_session` 中都是：它的 `kind`、它啟動時所用的 `buildId`，以及 `stale`，在它執行的程式碼與該中繼不同時為 `true`。session 閒置後，中繼就會替換這樣的 worker；見[更新後的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)。版本早於 0.9.21 的配對中繼傳回的 `buildId` 為 `null`，也絕不會被標為 `stale`。<kbd>0.9.48 新增</kbd> 過時的 worker 等待期間，`worker.hold` 會說明它在等什麼：`turn`、`question`、`compaction`、`background`、`settle`（回合結束後的幾秒）或 `quiet`。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active`：目前正在工作的。`recent`：最新的在前。`all`：逐頁瀏覽全部。 |
| `query` | 文字 | | 只列出標題包含此文字的 session |
| `limit` | 1–100 | 20 | 每頁數量。<kbd>0.9.43 新增</kbd> `scope` 為 `all` 時，一頁會延續到它最後一個 session 所在群組的結尾，即使超過 `limit`，所以大型群組中的 session 不會被略過 |
| `cursor` | 文字 | | 上一頁的 `nextCursor` |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

讀取 session 最近的訊息，以及那裡正在發生的事：它的 `state`、仍在撰寫中的回覆（`inFlight`），以及任何等待回答的 `pendingQuestions`（<kbd>0.9.16 新增</kbd> 每個都有 `kind`：[ask 提問](#asks)為 `ask`，session 正在等待的卡片為 `ask_user`）。<kbd>0.9.11 新增</kbd> 對群組中的 session，`group` 會加上其他成員，最多 50 個，每個都有 `id`、`title`、`role`、`state`，已封存的還有 `archived`。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `session` | id | 必填 | 來自 `list_sessions` 或 `create_session` |
| `last` | 1–50 | 10 | 最近幾則訊息 |
| `before` | 文字 | | 上一次讀取的 `olderCursor`，用來往回翻頁 |
| `include_activity` | true \| false | false | 包含每則回覆的工具活動行 |
| `max_chars` | 500–50000 | 12000 | 整個結果的文字預算；過長的訊息會被截斷並標示 `truncated` |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>0.9.12 新增</kbd> session 的每個 `tasks` 也有它的 `taskId`、`output`（是否有可用 [`read_task_output`](#read-task-output) 讀取的輸出），而輸出寫在檔案中的指令還有 `health`：執行期間的 `minutesSinceOutput`、`quiet` 和 `quietAfterMinutes`（中繼的[靜默設定](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#quiet)），以及有測試執行時的 `counts`。

<a id="read-task-output"></a>

#### `read_task_output` <kbd>0.9.12 新增</kbd>

讀取背景 shell 指令或 monitor 輸出的結尾，也就是[任務主控台](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#console)顯示的同一份輸出：任務執行期間，以及結束後一小時內都可以讀取。agent 不必詢問啟動它的 agent，就能查看另一個中繼上的建置是否仍在忙、已經靜默，或有測試失敗。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `session` | id | 必填 | 執行該任務的 session |
| `task_id` | id | 必填 | `read_session` 的 `tasks` 中的 `taskId` |
| `lines` | 1–500 | 200 | 最後幾行 |

結果包含 `task`（描述、類型、開始時間、`status` 和 `exitCode`）、`tail`（這些行，為不含顏色的純文字，重複的行標示為 `[×N]`）、前面還有更多內容時的 `truncated`、任務執行期間的 `stall`（距離上次輸出的分鐘數，以及依中繼設定判斷的 `quiet`），以及輸出為[測試執行](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#test-runs)時的 `counts`，內含執行器及其通過、失敗和略過的測試數。憑證會像在主控台中一樣被遮蔽。`note` 會說明何時只有輸出的結尾存在、何時輸出已不在，或何時已向 agent 的處理程序索取輸出、應在幾秒後重試呼叫。

```json
{ "action": "read_task_output", "relay": "build-box", "session": "3f9c…", "task_id": "b7k2…", "lines": 50 }
```

```json
{
  "ok": true,
  "summary": "read_task_output → build-box session 3f9c2a1e task b7k2m9q4: 50 lines, running, last output 14 min ago, 412 passed, 2 failed",
  "task": { "id": "b7k2…", "description": "npm test", "type": "local_bash", "status": "running", "exitCode": null },
  "stall": { "minutes": 14, "since": "2026-10-18T09:12:00.000Z", "quiet": true, "quietAfterMinutes": 10 },
  "counts": { "runner": "vitest", "passed": 412, "failed": 2, "skipped": 0, "final": false },
  "tail": ["…"],
  "truncated": true
}
```

任務若未在執行，且不是在最近一小時內結束，會回應 `REMOTE_RELAY_NOT_FOUND`；早於 0.9.12 的中繼會回應 `REMOTE_RELAY_UNSUPPORTED`。

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>0.9.30 新增</kbd>

讀取呼叫端 session 在它所在中繼上自己的 worker 記錄的結尾，也就是 [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#worker-log) 顯示給你看的那份記錄，憑證已遮蔽。agent 不必請你開啟記錄，就能查出它自己的 worker 為什麼回報錯誤。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `relay` | `"this"` | 必填 | 只能是 session 所在的中繼 |
| `lines` | 1–500 | 200 | 最後幾行 |

結果包含 `tail`（這些行，為不含顏色的純文字，重複的行標示為 `[×N]`）、前面還有更多內容時的 `truncated`，以及 `log`，內含供應商、session、檔案的 `path`、`size` 和 `lastWriteAt`，並在 `previous` 中列出重新啟動時舊記錄被移入的較早檔案（`.1`）。還沒寫入任何內容的 worker 會給出空的 `tail`、記錄資料夾和一則 `note`。

它不接受 `session`：worker 記錄只能由它自己的對話讀取，所以指定 session 會以 `REMOTE_RELAY_INVALID_INPUT` 拒絕，指定其他中繼則以 `REMOTE_RELAY_UNSUPPORTED` 拒絕。可以請另一個中繼上的 session 讀取並引用它自己的記錄。它不需要任何 **Agent sessions** 設定。

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### 下提示

<a id="send"></a>

#### `send`

把提示排入現有 session 的佇列，並等待回覆。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `session` | id | 必填 | |
| `text` | 文字，最多 100,000 個字元 | 必填 | 提示 |
| `wait_seconds` | 0–3600 | 120 | 等待回覆多久；`0` 會立即返回。請見[等待](#waiting)。 |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` 會把提示加在執行中的回合後面，或在供應商支援時導正進該回合。`fail` 會在 session 忙碌時拒絕。 |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | session 自己的模式 | 該回合的[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。<kbd>0.9.20 新增</kbd> 沒有指定時，session 的模式維持不變；以前，回合會以呼叫端 session 的模式執行。在[僅限計畫](#plan-only)的 session 上，除非是 `plan`，否則會被拒絕 |
| `model` | 文字 | session 保留自己的模型 | 把 session 切換到這個[模型](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。<kbd>0.9.13 新增</kbd> 會先檢查：請見[接受哪些模型](#models)。<kbd>0.9.43 新增</kbd> 沒有自己模型的 session 會使用它的訊息最後指定的模型；沒有的話，對 Copilot session 的傳送會被拒絕（409 `CONVERSATION_MODEL_REQUIRED`，「Choose a model in ⚙ and send again. Nothing was sent.」） <kbd>0.9.45 新增</kbd> 沒有自己模型的 Claude、Claude API 或 DeepSeek session，會使用它固定的模型，否則使用它儲存的模型偏好，並把它固定下來；兩者都沒有時，傳送會被拒絕，回傳 409 `CONVERSATION_MODEL_REQUIRED` 和該供應商的模型。對這些供應商而言，儲存的或固定的 `auto` 視為沒有模型 |
| `effort` | 文字 | session 保留自己的設定 | [reasoning effort](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#effort)，例如 `low`、`medium`、`high`；由另一個中繼決定它的模型是否接受。DeepSeek session 執行 `low`、`high` 或 `max`，並把其他名稱對應到這些值，例如 `medium` 對應到 `high`（[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#reasoning-effort)） |
| `images` | 最多 4 個絕對路徑 | 無 | <kbd>0.9.25 新增</kbd> 僅適用於[圖片 session](#images)：目標中繼上的 PNG、JPEG 或 WebP 檔案，供模型編輯或作為依據，第一個作為基礎 |
| `image` | 物件 | session 的預設值 | <kbd>0.9.25 新增</kbd> 僅適用於[圖片 session](#images)：這個回合的 `size`、`quality`、`count`、`output_format`、`background` 和 `preset` |
| `provider` | `claude` \| `claude-api` | session 保留它的計費方式 | <kbd>0.9.18 新增</kbd> 僅適用於 Claude session：`claude`（訂閱）或 `claude-api`（API 金鑰）。指定另一種計費方式，會從下一個回合起[切換 session](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch-billing)，並一併傳送這則訊息。請見[切換計費方式](#send-billing) |

```json
{ "action": "send", "relay": "build-box", "session": "3f9c…", "text": "Did last night's deploy go through? Answer in two lines." }
```

```json
{
  "ok": true,
  "relay": "build-box",
  "status": "done",
  "session": "3f9c…",
  "message_id": "b41e…",
  "reply": { "text": "Yes. The deploy finished at 02:14 and the health check is green.", "model": "…" }
}
```

<a id="send-billing"></a>

#### 切換 Claude session 的計費方式 <kbd>0.9.18 新增</kbd>

帶有 `provider` 的 `send` 會在一次呼叫中，把 Claude session 在訂閱和 Claude API 金鑰之間移動，並傳送訊息：被拒絕的切換不會傳送任何東西，被拒絕的訊息也不會切換任何東西。另一種計費方式必須已在目標中繼上設定好。需要詢問時，核准卡片會寫著 `Switches billing to API key` 或 `Switches billing to subscription`。

- 目標中繼拒絕切換時，若是那裡未設定 Claude API 或 Claude，或已達到[每月上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#monthly-cap)，會回傳 `REMOTE_RELAY_PROVIDER_UNAVAILABLE`；若是 session 的模型不在另一方的清單上，會回傳 `REMOTE_RELAY_UNKNOWN_MODEL`。`remoteCode` 帶有該中繼自己的代碼，例如 `CLAUDE_API_CAP_REACHED`。
- 0.9.18 之前的中繼無法切換：呼叫會以 `REMOTE_RELAY_UNSUPPORTED` 被拒絕，也不會傳送任何東西。
- 沒有 `provider` 時，session 保留它的計費方式。對使用金鑰、且已達上限的 session 呼叫 `send` 會被拒絕，也不會排入任何東西：請以 `provider: "claude"` 傳送，把它移到訂閱，或請使用者調高上限。

<a id="create-session"></a>

#### `create_session`

啟動新的 session 並給它第一個提示。新的 session 對啟動它的對話一無所知，所以提示必須能獨立成立。

和 `send` 一樣接受 `text`、`wait_seconds`、`mode`、`model` 和 `effort`，另外還有下列參數。與 `send` 不同的是，省略 `mode` 時使用的是呼叫端 session 的模式。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>0.9.17 新增</kbd> \| `claude-api` <kbd>0.9.18 新增</kbd> | 呼叫者的供應商 | 必須在目標中繼上[已啟用](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switching-on)。<kbd>0.9.19 新增</kbd> 這個工具接受任何供應商 id；呼叫端 session 所在的中繼會依它目前擁有的供應商（也就是 [`relay_info`](#relay-info) 列出的那些）檢查，拒絕時會列出它們。目標中繼上仍須已啟用該供應商。因此，在 0.9.19 或更新版本上啟動的 session 不必重新啟動，就能使用之後的更新新增的供應商。<kbd>0.9.30 新增</kbd> 在 Copilot 已[關閉](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)的中繼上，落到 Copilot 的 `create_session`（無論是指定的，還是沿用呼叫者的供應商）會被拒絕，並回傳 `REMOTE_RELAY_PROVIDER_UNAVAILABLE`、`remoteCode` `COPILOT_NOT_ENABLED` 和可用的供應商。中繼不會替 agent 改選其他供應商，所以 agent 要從中指定一個 |
| `model` | 文字 | 目標為該供應商提供時為呼叫者的模型，Claude Cloud 和圖片 session 也是如此 | <kbd>0.9.13 新增</kbd> 會先檢查：請見[接受哪些模型](#models)。<kbd>0.9.43 新增</kbd> 目標沒有提供呼叫者的模型時，沒有 `model` 的 `create_session` 會被拒絕，回傳 `REMOTE_RELAY_UNKNOWN_MODEL`、`remoteCode` `MODEL_REQUIRED` 和可用的模型：`Name a model: <the ids on offer>. No session was created.` 不會選用任何預設模型；在 0.9.43 之前，會改用目標的預設模型 |
| `cwd` | 路徑 | 目標的預設資料夾 | 工作資料夾。不能和 `claude-cloud` 一起使用。 |
| `repo` | `owner/repo` 或 GitHub 網址 | | 只能和 `claude-cloud` 一起使用，而且在那裡是必填：雲端 session 要[複製](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#start)的儲存庫 |
| `branch` | 分支名稱 | 儲存庫的預設分支 | 只能和 `claude-cloud` 一起使用 |
| `title` | 文字 | 提示的第一行 | session 標題 |
| `group` | 群組 id（`grp_…`）或名稱，最多 200 個字元 | 見下文 | <kbd>0.9.16 新增</kbd> 目標中繼上要放入新 session 的 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)；<kbd>0.9.34 新增</kbd> 新名稱只有經你許可才會建立群組。請見[放進群組](#create-group) |
| `planOnly` | true \| false | false | <kbd>0.9.20 新增</kbd> 啟動[僅限計畫](#plan-only)的 session。沒有 `mode` 時，它會以 *plan* 開始；指定其他模式會被拒絕，且不會建立任何東西 |

agent 沒有指定的部分，只要目標中繼提供，就沿用它所在的 session。<kbd>0.9.25 新增</kbd> `images` 和 `image` 的用法與 `send` 相同，並會啟動[圖片 session](#images)；在 0.9.25 之前，[OpenAI Image 對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)無法以這種方式啟動。

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

Claude Cloud session 接受的是儲存庫，而不是資料夾：

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "claude-cloud",
  "repo": "example-org/sample-repo",
  "branch": "feature/banner",
  "text": "On branch feature/banner, change the sample banner text to \"Hello\" and push. Report what changed.",
  "wait_seconds": 60
}
```

結果和 `send` 相同，再加上 session 啟動時使用的設定：`provider`、`model`、`mode`、`effort`、`title`，雲端 session 還有 `repo` / `branch`。<kbd>0.9.16 新增</kbd> 它也有 `group`，也就是新 session 加入的 session 群組，格式和 [`list_sessions`](#list-sessions) 顯示的一樣（`id`、`name`、`role`），或為 `null`。

<a id="create-group"></a>

#### 放進群組 <kbd>0.9.16 新增</kbd>

沒有 `group` 時，在此中繼上啟動的 session 會加入啟動它的 session 所在的群組，或以那個 session 為主 session 建立一個群組。在配對中繼上啟動的 session 不會加入任何群組。

有 `group` 時，新 session 會改為加入那個現有的群組，不論在此中繼還是配對的中繼上。agent 以群組的 `id`，或以 [`relay_info`](#relay-info) 列出的名稱指定群組，不分大小寫。空的 `group` 視同沒有。

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

中繼在顯示任何核准卡片之前，會先在目標上查詢這個群組，就像查詢模型一樣，而卡片會寫出群組（`Group: Release 2.4 (grp_…)`）。下列情況不會建立任何東西：

- 名稱符合不只一個群組。呼叫會以 `REMOTE_RELAY_UNKNOWN_GROUP` 被拒絕，`error` 和 `groups` 會列出該名稱的群組：`… Pass the id.`
- 群組在查詢和啟動之間被解散。相同的代碼。
- 無法讀取目標的群組。對 `group` 而言太舊的中繼會回應 `REMOTE_RELAY_UNSUPPORTED`（`The target relay doesn't support groups on create_session yet: …`）；沒有回應或拒絕 token 的中繼，則以它平常的代碼回應。

<kbd>0.9.27 新增</kbd> 從 0.9.27 到 0.9.33，目標沒有的群組不會讓呼叫失敗：只有你能建立群組，所以 session 會在不屬於任何群組的情況下啟動，結果會有 `groupWarning`：`The session was created in no group: … has no session group "Relase", and only the owner makes groups. Tell the user; name an existing group next time (relay_info with verbose true lists them all).`。在 0.9.27 之前，這樣的呼叫會以 `REMOTE_RELAY_UNKNOWN_GROUP` 被拒絕。

session 已建立、但沒有進入要求的群組時，結果會有 `groupWarning`，它的 `summary` 以 `(no group: …)` 結尾，而 `note` 會要求 agent 告訴你。之後你可以手動移動這個 session。

<a id="create-group-new"></a>

#### 建立群組 <kbd>0.9.34 新增</kbd>

加入已存在的群組不需要其他任何步驟。在那裡還不是群組的名稱，只有在你允許 agent 建立 session 群組時才會建立群組：

- 在 [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#groups-setting) 中，**Create session groups** 設為 **Always allow**；
- 你先前在該對話中回答過 **Allow for this session**；
- 或 agent 正在執行的回合上出現一張卡片詢問你：**Allow once**、**Allow for this session**、**Always allow** 或 **No**。請見[卡片](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#groups-card)。

你在 agent 所在的中繼上作答，群組位於配對的中繼上時也一樣。沒有你的許可，什麼都不會被建立或啟動：呼叫會以 `403 AGENT_RIGHT_REQUIRED` 被拒絕；如果當時沒有正在執行的回合可以詢問，則以 `REMOTE_RELAY_NO_ACTIVE_TURN` 被拒絕。不存在的 id，或多個群組共用的名稱，會被拒絕，什麼也不會建立。

執行較舊 OAR 的配對的中繼不會為 agent 建立群組：session 在那裡啟動時不屬於任何群組，`groupWarning` 會說明這一點。

agent 建立的群組在最後一個 session 離開後消失。重新命名、解散和重新排列群組仍由你負責。

<a id="update-session"></a>

#### `update_session` <kbd>0.9.16 新增</kbd>

變更另一個 session 之後回合的設定，而不對它下提示，並回應它現在的設定以及變更了什麼。它可用於此中繼和配對的中繼。

| 參數 | 型別 | |
|---|---|---|
| `session` | id，必填 | 要變更的 session |
| `model` | 文字 | session 從現在起的模型。檢查方式和 `send` 相同：請見[接受哪些模型](#models)。Grok session 會保留啟動時的模型 |
| `effort` | 文字 | 從現在起的 [reasoning effort](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#effort)；必須是它的模型接受的值。不適用於 Claude Cloud |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | session 的[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) |
| `auto_compact_window` | token 數，或 `0` | [自動壓縮視窗](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#slider)：100,000、150,000、200,000、300,000、500,000 或 1,000,000；其他數字會取最接近的值，`0` 為模型的預設值 |
| `title` | 文字 | 新標題 |
| `group` | 群組 id 或名稱，或 `"none"` | 把 session 移進那個[群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)；<kbd>0.9.34 新增</kbd> 中繼沒有的名稱只有經你許可才會建立群組，和 [`create_session`](#create-group-new) 相同；`"none"`（或 `null`）會把 session 移出它的群組 |
| `thinking_enabled` | true \| false | Claude session 在之後的回合是否思考（[思考](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#thinking-control)） |
| `thinking_display` | `summarized` \| `omitted` | Claude session 的思考文字是否顯示在對話紀錄中 |
| `cwd` | 路徑 | session 的工作資料夾。它的 CLI 會在那裡重新啟動 |
| `planOnly` | true \| false | <kbd>0.9.20 新增</kbd> `true` 會讓 session 成為[僅限計畫](#plan-only)，並同時套用 `mode: "plan"`，除非它已經處於 *plan*。`false` 只有在同時指定其他模式時才算數 |
| `keepAwake` | true \| false | <kbd>0.9.48 新增</kbd> `true` 讓 session 的 worker 在中繼[停止閒置 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#idle-stop) 時繼續執行；`false` 讓閒置停止重新適用。只在使用者要求時，或在你啟動、且必須持續執行的 session 上設定它。`list_sessions` 和 `read_session` 會顯示 `"keepAwake": true` |
| `image` | 物件 | <kbd>0.9.25 新增</kbd> [圖片 session](#images) 自己的預設值：`size`、`quality`、`count`、`output_format`、`background`。指定的欄位會取代預設值；`auto`、`1` 和 `png` 會把對應欄位恢復原狀。沒有 `preset`：圖片預設只能逐回合指定 |

至少需要一項設定。其他任何引數都會被拒絕，且不會變更任何東西。`mayCreateSessions` 不在這些設定之中：`Whether a session may start sessions is the owner's setting alone.`

<kbd>0.9.46 新增</kbd> `update_session` 是 agent 更改 session 的模式、模型、reasoning effort、自動壓縮視窗或思考的唯一途徑：瀏覽器輸入區所用的路由（`PATCH /api/conversation/:id/preferences`）會以 403 `AUTH_RELAY_TOOL_REQUIRED` 回答 agent token。

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "model": "claude-sonnet-5-5", "effort": "low", "group": "Release 2.4" }
```

```json
{
  "ok": true,
  "summary": "update_session → desk session 3f9c2a1e: model, effort, group",
  "session": "3f9c…",
  "settings": {
    "model": "claude-sonnet-5-5", "effort": "low", "mode": "agent", "auto_compact_window": "auto",
    "title": "Review: server/", "group": { "id": "grp_…", "name": "Release 2.4", "role": "member" },
    "thinking_enabled": true, "thinking_display": "summarized", "cwd": "/home/dev/projects/shop"
  },
  "changed": ["model", "effort", "group"]
}
```

變更到新資料夾時，也會說明 CLI 是否已重新啟動（`relaunched`）。不會變更任何東西的呼叫會回應 `changed: []`，也不會詢問任何人。`note` 帶有 agent 應該知道的事，例如視窗被取為最接近的值，或視窗和思考設定只適用於 Claude session（<kbd>0.9.18 新增</kbd> 包括 Claude API session），在其他供應商上不會改變任何東西。<kbd>0.9.17 新增</kbd> DeepSeek session 也會收到這則註記，但在那裡視窗確實會生效，而 `0` 代表 400,000 token；`thinking_enabled` 則不會生效，因為 DeepSeek session 一律會思考。

**誰可以變更什麼。** agent 只能自由變更由它自己的對話啟動的 session：在此中繼上，或在配對的中繼上且該中繼記錄這個對話為啟動者。其他任何 session，不論是你的、另一個 agent 的，或啟動這個 agent 的那個，都需要先取得你的 **Allow**。提問卡片會針對每個對話和中繼詢問一次，寫出 session 並列出變更（`Model: … · Effort: … · Group: …`）；**Allow** 涵蓋該對話之後在那裡對這類 session 的變更。**Deny** 會以 `REMOTE_RELAY_PERMISSION` 拒絕呼叫；沒有執行中的回合可以詢問的對話，會收到 `REMOTE_RELAY_NO_ACTIVE_TURN`。另一個中繼本身也遵守同樣的規則。agent 永遠不會變更它所在的對話。在 *ask* 和 *plan* 模式下，寫入動作平常的卡片也同樣適用。

**在任何變更之前**，中繼會在目標上檢查整個呼叫：模型和 effort、群組、資料夾，以及是否必須詢問你。未知的模型、未知的群組 id、符合兩個群組的群組名稱、中繼不得使用的資料夾，或為忙碌中的 session 指定新資料夾，都會在任何卡片出現之前拒絕呼叫，且不會變更任何東西。

**群組。**

- <kbd>0.9.34 新增</kbd> 既有的群組可以直接加入。新名稱只有經你許可才會建立群組，和 [`create_session`](#create-group-new) 相同；沒有許可就什麼都不會改變：`403 AGENT_RIGHT_REQUIRED`。從 0.9.27 到 0.9.33，新名稱會以 `403 AUTH_PERSON_REQUIRED` 被拒絕；在 0.9.27 之前，它會建立新群組。未知的群組 id 會以 `REMOTE_RELAY_UNKNOWN_GROUP` 被拒絕。
- <kbd>0.9.34 新增</kbd> 執行較舊 OAR 的配對的中繼不會為 agent 建立群組：把那裡的 session 移進該中繼沒有的群組會被拒絕，什麼都不會改變。
- 你建立的群組絕不會以這種方式被移除。當 agent 移出它的最後一個 session 時，群組會保留，並在你的側邊欄中顯示為 **group · empty**（群組 · 空）：你可以從它的選單重新命名或解散它，或讓 agent 再次指定它。沒有任何東西會自行移除它。
- agent 啟動 session 時形成的群組，一旦變空就會消失。

**資料夾。** 新的 `cwd` 會讓 session 的 CLI 在那個資料夾重新啟動。當那裡有回合排入佇列或正在執行，或有背景任務在執行時，會以 `REMOTE_RELAY_BUSY` 拒絕：`The session cannot move to another folder now: …`。資料夾必須是中繼可以使用的。尚未啟動的 session 會保留這個資料夾，供第一次啟動時使用。如果 CLI 沒有重新啟動，資料夾仍會儲存起來供下次啟動使用，回應中也會說明。不適用於 Claude Cloud，因為它在自己儲存庫的複本上工作。

**以這種方式設定的模式**會持續到下一個指定其他模式的 `update_session` 為止。<kbd>0.9.20 新增</kbd> 指定了模式的 `send` 只會以該模式執行那一個回合，沒有 `mode` 的則讓 session 的模式維持原樣。在 0.9.20 之前，沒有 `mode` 的 `send` 會傳入呼叫者自己的模式。

<a id="session-tools"></a>

#### session 的工具 <kbd>0.9.46 新增</kbd>

`create_session` 和 `update_session` 接收 `tools`：一個由 `relay_tool`、`preview` 和內建種類（`builtin.shell`、`builtin.edit`、`builtin.read`、`builtin.web`、`builtin.subagents`、`builtin.skills`）組成的映射，每一項為 `true` 或 `false`（`null`：依預設值），或 `"default"` 表示全部。它與 session 的 [🧰 Tools（工具）分頁](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tools)是同一個選擇。

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **絕不超過預設值。** 目標中繼的預設值是上限：依供應商，否則依全域，否則為開啟；見 [Settings → Tools（設定 → 工具）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tools)。對它關閉的工具傳 `true` 會被拒絕，回傳 403 `TOOL_ABOVE_DEFAULT`，且不會有任何變更。`false` 和 `"default"` 總是通過。
- **供應商無法切換的 key**（Cursor 的 `builtin.skills`、Grok 的內建種類）會被儲存但不產生任何效果；答覆會在 `toolsIgnored` 中列出它們。
- **較舊的中繼。** 對於 [`relay_info`](#relay-info) 中沒有 `toolKeys` 的已配對中繼（較舊的 OAR），呼叫會不帶 `tools` 繼續，並回答 `toolsWarning`。
- **讀取它。** `list_sessions` 和 `read_session` 會在某個工具被關閉時顯示 `tools`，以及 `toolsSetBy`，即設定它的那個 agent session。

<a id="plan-only"></a>

#### 僅限計畫的 session <kbd>0.9.20 新增</kbd>

`planOnly: true` 會針對 agent 把 session 鎖定在 *plan*。agent 只有在你要求時才會設定它；只有 *plan* 模式本身絕不會設定它。你會在輸入區的標籤和它的 **Mode**（模式）欄位中看到它顯示為 **Plan 🔒**，並可以隨時在 session 的對話框中清除它，見[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#plan-only)。

- **設定方式。** 帶有 `planOnly: true` 且沒有 `mode` 的 `create_session` 會以 *plan* 開始；指定其他模式時，在建立任何東西之前就會被拒絕。帶有 `planOnly: true` 的 `update_session` 會在現有 session 上設定它，並同時套用 `mode: "plan"`，除非 session 已經處於 *plan*。
- **設定期間**，指定其他模式的 `send` 或 `update_session` 會以代碼 `plan_only`（HTTP 409）被拒絕，不會有任何內容排入佇列或被變更。拒絕發生在任何核准卡片之前。對 `update_session`，原因是：

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  對 `send`，錯誤會寫出 session 和它的中繼，並說明要不帶 `mode` 傳送、先用 `update_session` 清除 `planOnly`，或詢問使用者。

  沒有 `mode` 的 `send` 會以 session 儲存的模式執行。
- **清除方式。** `planOnly: false` 只有在同一個指定了 *plan* 以外模式的 `update_session` 中才算數：

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  單獨使用，或搭配 `mode: "plan"` 時，它會被忽略。這時在僅限計畫的 session 上，回應會寫著 `planOnly unchanged: clear it in the same call as the new mode.`。所以把每個屬性都以 `false` 傳送的用戶端無法解除鎖定。
- **較舊的中繼。** 對 0.9.20 之前的中繼呼叫帶有 `planOnly` 的 `create_session`，會建立沒有鎖定的 session，並在 `planOnlyWarning` 中說明。0.9.19 上的中繼仍會在每個 `send` 中傳送它呼叫者的模式，所以從不處於 *plan* 的 0.9.19 呼叫者對僅限計畫的 session 發出的 `send` 會被拒絕。

如果某個步驟在其他步驟已寫入後失敗，回應仍會在 `changed` 中列出已寫入的內容。開啟中的頁面會立即顯示每項變更。執行較舊 OAR 的中繼會回應 `REMOTE_RELAY_UNSUPPORTED`。

<a id="models"></a>

#### 接受哪些模型 <kbd>0.9.13 新增</kbd>

`send` 或 `create_session` 中的 `model`，會在任何核准卡片之前，與目標中繼上 **New Chat**（新對話）為該供應商提供的清單比對，也就是 [`relay_info`](#relay-info) 搭配 `provider` 時顯示的同一份清單。不在清單上的模型會以 `REMOTE_RELAY_UNKNOWN_MODEL` 被拒絕，且不會建立或傳送任何東西：

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

結果也帶有 `suggestions`（相近的符合項）和 `models`（有效的 id）。在 0.9.13 之前，這樣的 id 會在另一個模型上建立 session，之後用該 id 呼叫的 `send` 都無法到達它。

<kbd>0.9.19 新增</kbd> Copilot 的模型 id 使用點號：`claude-opus-5.5`，而不是 Claude 的 `claude-opus-5-5`。Copilot 會在建立任何內容之前拒絕其他供應商的 id：回傳 `COPILOT_MODEL_UNAVAILABLE` 和最相近的符合項；在 `create_session` 中，如果只有另一個供應商列出該 id，則回傳該供應商的代碼，例如 `CLAUDE_PROVIDER_REQUIRED`。Copilot session 也絕不會因為模型名稱而轉到別的供應商。

| agent 傳入 | 執行的是 |
|---|---|
| 清單中的 id，大小寫不拘 | 該模型，採用清單中的大小寫 |
| `opus`、`sonnet` 或 `haiku`（Claude） | 清單中該名稱最新的 Claude 模型。加上 `[1m]` 時，若清單中有，則為它的長上下文版本 |
| 帶有 effort 的 Copilot id，例如 `gpt-5.4-high` | 清單為該模型提供這個 effort 時，為 effort 設為 `high` 的 `gpt-5.4`。同時傳入的 `effort` 優先 |
| `auto` | 原樣傳遞 |

實際執行的模型與要求的不同時，結果的 `modelNote` 會說明。目標中繼還沒有該供應商的清單時（它的模型探索尚未執行或失敗），模型會不經檢查直接傳遞，`modelNote` 也會說明。另一個中繼的 agent 在某個中繼上啟動 session 時，該中繼也會拒絕未知的 Copilot 模型。

<a id="images"></a>

#### 圖片 session <kbd>0.9.25 新增</kbd>

圖片 session 就是 [OpenAI Image 對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)：供應商 `openai` 加上一個 `gpt-image-*` 或 `dall-e-*` 模型。指定供應商 `openai`、`images` 或 `image` 但沒有 `model` 的 `create_session`，<kbd>0.9.43 新增</kbd> 只有在呼叫者 session 的模型能產生圖片時，才會使用該模型；否則會以 `REMOTE_RELAY_UNKNOWN_MODEL`、`remoteCode: "MODEL_REQUIRED"` 和可用的圖片模型拒絕，也不會建立 session。在 0.9.43 之前，它會以中繼的預設圖片模型啟動（見[開始圖片對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-start)），沒有列出任何 `gpt-image-*` 模型的中繼會以 `remoteCode: "OPENAI_IMAGE_NO_MODEL"` 拒絕它。

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "openai",
  "title": "Hero art for the docs",
  "image": { "preset": "Photo landscape", "quality": "high", "count": 2 },
  "text": "A paper boat on a sea of printed pages at dawn, flat illustration, calm colours."
}
```

**`image`** 用於單一回合，疊加在 session 的預設值之上：

| 欄位 | 值 |
|---|---|
| `size` | `auto`，或 `WIDTHxHEIGHT`，例如 `1536x1024`，必須在模型接受的範圍內：見[該表格](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-composer) |
| `quality` | `auto`、`low`、`medium`、`high`；`gpt-image-2.5` 和 `2.6` 模型上還有 `xhigh` 和 `max`；`dall-e-3` 上為 `standard` 或 `hd` |
| `count` | 1 到 4（`dall-e-3`：1）。預設為 1 |
| `output_format` | `png`（預設）、`webp` 或 `jpeg`；僅限 `gpt-image-*` |
| `background` | `auto`（預設）、`transparent`（搭配 `png` 或 `webp`）或 `opaque`；僅限 `gpt-image-*` |
| `preset` | [`relay_info`](#relay-info) 的 `imagePresets` 中的一個名稱。session 的預設值在它之下，與它一起指定的欄位會優先於它。未知的名稱會被拒絕並附上清單，什麼都不會傳送 |

在傳送任何內容之前，每個欄位都會依 session 的模型檢查。帶 `image` 的 `update_session` 會設定 session 各回合起始的預設值。

**`images`**，作為依據的圖片：目標中繼上最多 4 個絕對路徑，可以是清單，或以文字給出單一路徑，每個都必須是不超過 20 MB、每邊不超過 16,384 像素、總計不超過 64 百萬像素的 PNG、JPEG 或 WebP 檔案。目標中繼會自己讀取它們，而且只接受：

- session 工作資料夾內的檔案，以訊息之前的工作資料夾為準：同一則訊息中的 `cd` 不算；
- 該中繼上任何 session 生成的圖片，包括已封存的 session。

它會循著連結找到實際的檔案，並拒絕指向其他地方的連結。它絕不讀取自己的資料目錄、上傳檔案、資料庫或設定檔、網路路徑（`\\host\share`），也不讀取開頭位元組不是 PNG、JPEG 或 WebP 的檔案，不論檔名寫的是什麼，動畫 PNG 或 WebP 也不讀取。重複給出的路徑，或同一個檔案的兩份副本，只算一次。拒絕時會說明原因，什麼都不傳送：`REMOTE_RELAY_INVALID_INPUT`，附帶 `remoteCode: "IMAGE_INPUT_REFUSED"`。

- 對其他供應商，或對不產生圖片的模型使用 `images` 或 `image`，會在建立任何內容之前被拒絕。
- 路徑是依新 session 的資料夾檢查的，所以在 `create_session` 中，這時 session 已經存在：被拒絕的路徑、預設或模型不接受的選項會讓它沒有第一個提示，回應會指出它，之後對它的 `send` 可以從那裡繼續。格式不對的選項，例如 `count` 為 5、未知的格式或寫錯的尺寸，會在建立任何內容之前就被拒絕。

**回覆**（`send`、`create_session`、`wait`、`read_session`）會以 `images: [{ path, width, height, mime }]` 列出該回合的圖片，附上檔案在該中繼上的路徑，之後的 `send` 可以附加它們來反覆修改。模型沒有寫文字時，回覆文字會是像 `1 image · 1536x1024 · gpt-image-2` 這樣的一行，中繼知道費用時會在結尾附上費用。預覽絕不會傳到 agent。

**失敗。** 失敗的圖片呼叫最多嘗試兩次，註記會說明它是否可能已被計費，所以 agent 只會在你願意負擔費用時重試；見[請求失敗時](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-failures)。

**每日上限。** 圖片回合會計入中繼的[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#daily-cap)。達到上限後，`send` 會被拒絕（`Nothing was sent.`），圖片 session 的 `create_session` 通常會在 session 建立之前被拒絕（`No session was created.`），並回傳 `REMOTE_RELAY_PROVIDER_UNAVAILABLE` 和 `remoteCode: "OPENAI_IMAGE_DAILY_CAP_REACHED"`；已排入佇列的回合會以該註記結束。agent 會被告知請你允許當天繼續使用，它自己無法做到。[`usage`](#usage) 會顯示花費。如果中繼讀不到花費，或讀取超過 5 秒，會先建立 session，拒絕會在傳送時出現。

**配對的中繼。** 目標中繼必須執行 0.9.25 或更新版本（`relay_info` 中的 `imageInputs: true`）；如果是較舊的中繼，`images` 和 `image` 會在建立、傳送或變更任何內容之前就被拒絕。拒絕代碼為 `REMOTE_RELAY_UNSUPPORTED`。

<a id="wait"></a>

#### `wait`

繼續等待 `send` 或 `create_session` 沒有及時取得的回覆。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `session` | id | 必填 | |
| `message_id` | id | 必填 | `send` 或 `create_session` 傳回的 `message_id` |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### 等待與回傳內容

`send`、`create_session` 和 `wait` 會依 agent 在 `wait_seconds` 中要求的時間等待回覆，最長為 agent 所在中繼上的 **Longest wait per tool call**（每次工具呼叫的最長等待）（**Settings → Relays → Agent sessions**）：預設 10 分鐘，可在 2 到 60 分鐘之間調整。呼叫要求的時間超過中繼允許時，結果會在 `note` 中說明。時間到時，agent 會取得目前已有的內容，並可以再次呼叫 `wait`。<kbd>0.9.28 新增</kbd> agent 沒等到的回覆不會遺失：它之後會自行進入 agent 的對話，成為一則[遲來的回覆](#late-replies)。

等待中的回合仍會計入 **Settings → General**（設定 → 一般）下的 **Max turn duration**（回合最長時間）。

結果的 `status` 說明另一個 session 目前的狀態：

| `status` | 意義 |
|---|---|
| `queued` | 提示已被接受，尚未執行任何東西。也是 `wait_seconds: 0` 回傳的狀態。 |
| `running` | 時間到時回合仍在執行（`progress` 包含目前為止的回覆及其活動），或 agent 已回答但仍在背景繼續工作（`reply` 包含它最新的回覆）。 |
| `waiting_for_answer` | 另一個 agent 提出了問題。`pendingQuestions` 會列出它，以及它的 `id`、文字和選項。 |
| `done` | 已完成。`reply` 包含答案。 |
| `failed` | 回合失敗；回覆是中繼的失敗文字。 |
| `stopped` | 回合在回答之前被停止。 |
| `cancelled` | 沒有任何東西排入佇列或在執行，也沒有回覆。 |
| `duplicate` | 另一個中繼把這則訊息視為它已收到之訊息的重複。 |

每個這樣的結果都帶有 `session` 和 `message_id`，中繼有連結時還有 `openUrl`，也就是開啟該 session 的連結。

<a id="late-replies"></a>

#### 遲來的回覆 <kbd>0.9.28 新增</kbd>

以 `send` 或 `create_session` 傳送的提示會一直保持未結，直到某次等待把它的結局交給 agent：`done`、`failed`、`stopped` 或 `cancelled`。如果沒有任何等待做到這一點，原因是 agent 以 `wait_seconds: 0` 傳送、等待時間用完，或它的工具呼叫被放棄，那麼 agent 所在的中繼就會自行去找回覆，使用的讀取方式和 `wait` 相同。它會把回覆以中繼事件 `late_reply` 送進 agent 的對話，送達方式和[事件送達](#delivery)一樣：agent 閒置時成為新的回合，供應商允許時導正進執行中的回合，否則成為下一個回合。它不需要訂閱，也無法被訂閱。

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **回覆內容**就是 `wait` 原本會傳回的內容：被導正的提示的回覆、背景 agent 在工作告一段落後的最後一則後續訊息，最多 8,000 個字元，以及它產生的圖片路徑。被停止或失敗的回合會在第一行說明這件事，而不是「its reply follows」。遲來的回覆送出之後才呼叫的 `wait` 仍然會回答，並帶有 `note` *Also delivered to your conversation as a late reply at HH:MMZ.*（也已於 HH:MMZ 以遲來的回覆送進你的對話。）
- **確認性回覆不會喚醒任何人。** 最多 80 個字元、以 `[ack]` 開頭，或只由「ok」、「received」、「noted」、「thanks」、「got it」、「erhalten」、「danke」、「verstanden」或「alles klar」這類字組成的回覆，會以一行 `ack` 附在 agent 的下一則中繼事件訊息中送達，或在一天後被丟棄。沒有得到回覆的提示（已取消），或 session 已不存在的提示，也是如此。較長的回覆就和其他遲來的回覆一樣，不論有沒有 `[ack]`。
- **只有一跳。** 遲來的回覆不是提示。agent 對它的回答不會送到任何地方，它所啟動的回合也不會通知任何監看者。要回答時，agent 得再呼叫一次 `send`，而這和任何提示一樣，會計入迴圈保護。
- **多快送達。** 來自此中繼上的 session 時，那個回合一結束就會送達。對於配對的中繼，此中繼會在提示還新的時候 15 秒內去詢問，之後 2 小時內每分鐘一次、一天內每 5 分鐘一次、7 天內每 30 分鐘一次，然後放棄。只有傳送端的中繼會做事，所以另一個中繼可以執行任何版本。
- **它沒有 `turn_end`。** 訂閱了它所下提示之 session 的監看者，不會收到那個回合的 `turn_end`：遲來的回覆已經帶著完整的回覆。
- **沒有對象可送。** 給已被壓縮之對話的遲來回覆，會送到接續它的對話。當傳送端的對話已被封存或刪除時，此中繼上做出回覆的 session 會收到一次中繼事件 `reply_undelivered`，這一行的結尾是 *reached nobody: that session was archived.*（或 *deleted.*）。配對中繼上的 session 不會被告知；此中繼會在它的記錄中註記。

<a id="steering"></a>

### 操控另一個 session

<a id="answer-question"></a>

#### `answer_question`

回答另一個 session 中正在等待的[提問卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。agent 會被告知先問你，除非你告訴過它們可以自己決定。

| 參數 | 型別 | |
|---|---|---|
| `question_id` | id，必填 | `pendingQuestions` 中的 `id` |
| `choices` | 選項標籤清單，最多 50 個 | 用於有選項的問題 |
| `answer` | 文字 | 自由文字回答 |

<kbd>0.9.27 新增</kbd> **對每個問題都會被拒絕。** 無論在此中繼還是配對的中繼上，只有你能回答提問卡片、ask 提問、核准卡片、Safety check 和計畫卡片。這個呼叫會回應 *Only the person can answer questions; ask them in the relay UI*（`403 AUTH_PERSON_REQUIRED`）；配對的中繼也會拒絕它。agent 應該告訴你哪個問題在等待，讓你在它的 session 或 [Inbox](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#inbox) 中回答。以下說明的是這個動作在 0.9.27 之前的行為，以及舊版本的中繼仍然如何處理它。

`choices` 和 `answer` 必須擇一。agent 不能回答自己的問題，也不能回答中繼的核准卡片：那些由你回答。
<kbd>0.9.16 新增</kbd> 它也不能回答 [ask 提問](#asks)：`answer_question` 會在呼叫任何人之前，以 `REMOTE_RELAY_FORBIDDEN` 拒絕。
<kbd>0.9.22 新增</kbd> 它也不能回答 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#safety-check)（安全檢查）：它不會列在 `pendingQuestions` 中，`answer_question` 會以應由使用者回答為由拒絕它。

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

停止 session 中正在執行的回合，就像 UI 中的 [**Stop**](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stop)（停止）。結果會說明是已要求停止，還是沒有任何東西在執行。

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

[封存](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#archive) session。

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>0.9.44 新增</kbd> session 未回答的卡片會被保留，回答中會說明保留了幾張：「2 unanswered cards kept」。被保留的卡片會離開 Inbox，仍然可以回答，已封存的 session 也不會被喚醒。session 對專案切片的認領會結束，在配對中繼上則是在那個中繼一回應時結束；請參閱[釋出認領](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#release-claim)。

<a id="watching"></a>

### 監看 session

<kbd>0.9.10 新增</kbd> agent 不必一再詢問，而可以[訂閱 session](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，在那裡發生事情時被喚醒。這可用於此中繼（需開啟 agent session）和配對的中繼。

訂閱只負責通知。它不核准任何事，也不回答任何事；事件所要求的事，仍和以前一樣由你決定，或由 agent 在它原本就被允許的範圍內決定。

<a id="subscribe"></a>

#### `subscribe`

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `sessions` | 最多 50 個 session id，或 `["all"]` | 必填 | `all` 是中繼的每個 session，包括之後建立的 |
| `events` | [事件名稱](#events)清單 | 除了 `task_started` 和 `task_finished` 以外的全部，加上 `subagent_finished` | <kbd>0.9.13 新增</kbd> 請見[預設事件](#default-events) |
| `once` | true \| false | false | 觸發後結束訂閱。搭配 `match` 時：在第一次符合之後。 |
| `match` | 正規表示式，最多 200 個字元，不分大小寫 | | `turn_end` 的回覆或任務的描述與摘要必須符合，`board_settled` 事件的動作、標籤或卡片標題也是；其他事件一律通過 |
| `stalled_minutes` | 1–1440 | 15 | 工作執行期間靜默多少分鐘後觸發 `stalled` |
| `heartbeat_minutes` | 1–1440 | 無 | 在被監看的回合或任務執行期間，每隔這麼久加入一次心跳，讓監看者知道監看仍在運作 |
| `digest_minutes` | 1–1440 | 無 | <kbd>0.9.16 新增</kbd> 每 N 分鐘把訂閱的事件彙整成一則訊息。請見[減少喚醒](#subscribe-options) |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | 無 | <kbd>0.9.16 新增</kbd> 在這個每日時間窗內暫緩訂閱的事件，並在時間窗結束時送達 |
| `exclude` | 最多 50 個 session id | 無 | <kbd>0.9.16 新增</kbd> 只能搭配 `sessions: ["all"]`：訂閱排除的 session。也可以用逗號分隔的文字 |
| `relay` | 中繼名稱 | `this` | |

一個對話同時最多可有 20 個訂閱。agent 自己的對話永遠不會被監看。

```json
{ "action": "subscribe", "sessions": ["3f9c…", "a12b…"], "events": ["question_asked", "error", "all_idle"] }
```

```json
{
  "ok": true,
  "summary": "subscribe → desk: 2 sessions (sub_ab12cd34ef)",
  "subscription": {
    "id": "sub_ab12cd34ef",
    "sessions": [ { "id": "3f9c…", "title": "Review: server/" }, { "id": "a12b…", "title": "Review: web/" } ],
    "events": ["question_asked", "error", "all_idle"],
    "once": false,
    "stalledMinutes": 15
  }
}
```

<a id="subscribe-options"></a>

#### 減少喚醒 <kbd>0.9.16 新增</kbd>

每次喚醒都是監看者完整的一個回合。`subscribe` 有三個選項可以減少喚醒。`question_asked`、`question_answered` 和 `error` 永遠不會被其中任何一個暫緩；其他所有事件，包括 `task_failed`、`stalled` 和 `all_idle`，都會。

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`。** 訂閱的事件會被收集起來，每 N 分鐘以一則訊息送達：第一則最早在訂閱建立後 N 分鐘送出，之後每則都在上一則之後 N 分鐘。訊息會寫著 `Digest of 4 events (subscription sub_… every 30 min; questions and errors come at once):`。只有一個事件的摘要，讀起來就和該事件一樣。
- **`quiet_hours`。** 以 IANA 時區表示的每日本地時間窗。`from` 和 `to` 是一天中的時間（`HH:MM`，`00:00` 到 `23:59`），而且必須不同；時間窗可以跨越午夜。窗內發生的事會等待，並在時間窗結束時以一則訊息送達，其中有這一行：`Held during quiet hours (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has ended; questions and errors came at once.` 時間窗內不會產生心跳。摘要原本會在時間窗內送達的事件，會移到時間窗結束時。
- **`exclude`。** 對 `all` session 的訂閱會忽略這些 session，`all_idle`、`stalled` 和心跳也一樣。搭配 session 清單時會被拒絕：`exclude goes with sessions ["all"] only; a list of sessions names what it watches`。

**時鐘調整。** 時間窗依循該時區的時鐘。在時鐘撥回、`to` 出現兩次的那一夜，時間窗在第一次到達時結束，在重複的那一小時內不會再次進入。在時鐘撥快、跳過 `to` 的那一夜，時間窗在時鐘跳動的那一刻結束。一個已知的限制：落在重複那一小時內的 `from`，會在第一次經過時開始時間窗，而第二次經過時，`from` 之前的分鐘會被算作窗外。

錯誤的值會被拒絕，並說明哪裡錯了，例如 `quiet_hours from and to must be times of day as "HH:MM" (00:00 to 23:59)`、`quiet_hours from and to must differ`，或 `quiet_hours tz "Berlin" is not an IANA time zone (for example "Europe/Berlin", "America/New_York", "UTC")`。每個欄位都是空的 `quiet_hours` 視同沒有。

- **搭配 `once`。** 結束一次性訂閱的事件，仍會遵守它的摘要和勿擾時段：訂閱會立即結束，事件則在它們允許時才送達。
- **多個訂閱。** 監看者的多個訂閱同時收下的事件，會在其中第一個放行時送出；沒有選項的訂閱會立即放行。
- **每小時上限**為 20 次喚醒，在這些選項之外仍然適用（[事件如何送達](#delivery)）。
- 暫緩的事件以及它們的送達時間，在中繼重新啟動後仍會保留。
- [核准卡片](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)會寫出這些選項（`digest every 30 min`、`quiet 23:00–06:00 Europe/Berlin`、`except 1 it leaves out`）。

**監看者自己的提示不會重複喚醒它。** 當監看者自己以 [`send`](#send) 或 [`create_session`](#create-session) 對 session 下提示，並從那次呼叫或之後的 [`wait`](#wait) 取回完成的回覆時，那個回合的 `turn_end` 不會再喚醒它一次；在它仍在等待期間，`turn_end` 會被暫緩。該回合的錯誤和提問仍會送達。<kbd>0.9.28 新增</kbd> 它沒有等待的提示（`wait_seconds: 0`，或等待時間用完）會以[遲來的回覆](#late-replies)帶回回覆，而不是 `turn_end`。在 0.9.28 之前，這樣的提示會以 `turn_end` 喚醒它。

<a id="events"></a>

#### 事件

| 事件 | 觸發時機 | 內容 |
|---|---|---|
| `question_asked` | [提問](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)或核准在等待回答；<kbd>0.9.16 新增</kbd> 也包括 [ask 提問](#asks)，並標示為不會卡住該 session 的提問 | 問題、它的選項和它的 `question_id` |
| `question_answered` | <kbd>0.9.16 新增</kbd> 你回答或關閉了 [ask 提問](#asks)。不需在 `events` 中指定：接收 `question_asked` 的訂閱也會接收它，而提問的對話即使沒有訂閱也一律會收到 | `question_id`、問題、你的回答、選項，或你已關閉它，以及你回答時所在的中繼（`via`） |
| `error` | 回合失敗、碰到[用量上限](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，或 session 的 agent 處理程序終止 | 種類和訊息 |
| `turn_end` | session 回覆了 | 回覆的開頭 |
| `task_started` | [背景 agent 或 shell 任務](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)已啟動。只有在 `events` 中指定時。 | 任務的描述 |
| `task_finished` | 背景 agent 或 shell 任務已結束。只有在 `events` 中指定時。 | 描述、結果、摘要 |
| `subagent_finished` | <kbd>0.9.13 新增</kbd> 背景 subagent 已結束。它在訊息中的那一行寫著 `task_finished` | 描述、結果、摘要 |
| `task_failed` | 背景 agent 或 shell 任務失敗 | 描述、結果、摘要 |
| `stalled` | 工作仍在執行時，session 靜默了 `stalled_minutes` | 靜默的分鐘數 |
| `all_idle` | 被監看的 session 中不再有任何回合或任務在執行 | |
| `board_settled` | <kbd>0.9.20 新增</kbd> 你用任何按鈕處理了該 session 的[計畫卡片](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，包括 **Stop here**（到此為止） | `boardId`、`boardType`、`action`、`actionLabel`、`title` 和 `queuedMessageId`（**Stop here** 時為 `null`） |
| `browser_tab_shared` | <kbd>0.9.39 新增</kbd> 你在連結到該中繼的瀏覽器中分享了一個分頁。只在 `events` 中指名時；不需要 `sessions`。<kbd>0.9.41 新增</kbd> 只在該中繼的 **Agents may use linked browsers**（agent 可使用已連結的瀏覽器）開啟期間：見[分頁事件](#browser) | 連結、分頁 ID、它的網址、標題、網站和模式 |
| `browser_tab_unshared` | <kbd>0.9.39 新增</kbd> 某個分頁不再分享。只在 `events` 中指名時；不需要 `sessions` | 同上，另有 `reason`：`closed`、`paused`、`expired` 或 `disconnected` |
| `pipeline_changed` | <kbd>0.9.45 新增</kbd> 指定管線的某次執行進入佇列、開始、擱置、繼續或結束；僅在 `events` 中指定時，並需要 `pipeline`（僅限此中繼），不需要 `sessions` | 執行的 ID 和編號、狀態、操作者，以及被另一次執行呼叫時的 `parentRun` |
| `pipeline_step_changed` | <kbd>0.9.45 新增</kbd> 該管線某次執行中的一個步驟開始、等待、擱置或被取代；條件同上 | 執行、步驟、其區段、變化前後，以及操作者 |
| `session_idle_stopped` | <kbd>0.9.48 新增</kbd> 中繼[停止了一個閒置 session 的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#idle-stop)；手動停止、封存或當機都不會觸發。只在 `events` 中指名時 | `sessionId`、`title`、`provider`、`model`、`cwd`、`projectId`、`sliceId`、`idleMinutes`、`stoppedAt` |
| `bot_message_received` | <kbd>0.9.48 新增</kbd> 一個已連結的機器人聊天（Telegram）向此中繼傳送了文字，或按下了卡片上的按鈕。只在 `events` 中指名時；不需要 `sessions`；僅限此中繼 | 機器人、訊息送往的 session、它的來源方式，以及截短後的文字和預覽 |
| `storage_hold` | <kbd>0.9.46 新增</kbd> 中繼進入[儲存保護](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#storage-hold)或已恢復。只在 `events` 中指名時；不需要 `sessions`；在已配對的中繼上也可以（從已配對的中繼會立即送達，從處於儲存保護的中繼本身則在它恢復時送達） | `state`（`entered` 或 `resumed`）、`cause`、`freeBytes`、`since` |

<a id="default-events"></a>

#### 預設事件 <kbd>0.9.13 新增</kbd>

沒有指定 `events` 的訂閱會收到 `question_asked`、`error`、`turn_end`、`subagent_finished`、`task_failed`、`stalled`、`all_idle` 和 `board_settled`。已結束的背景 subagent 會喚醒監看者，任何失敗或以非零值結束的任務也會，但順利結束的 shell 指令或 monitor 不會。忙碌的 session 大約每分鐘就會結束一個，而每一個都會讓監看者在它的完整上下文上花掉一個回合。要取得每個任務的結束，請指定事件，以 `task_finished` 取代 `subagent_finished`，並加上 `task_started` 取得任務的開始。

在 0.9.13 之前建立、沒有 `events` 的訂閱會自行切換到這個預設；有指定事件的訂閱則保留原本的事件。`board_settled` 在 0.9.20 加入預設。以 0.9.19 預設清單儲存的訂閱也會收到它，即使它們指定的正好就是那份清單。`board_settled` 那一行的內容如下：

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

**Stop here** 時，結尾是 `(action exit_only, board_id brd_…, nothing queued)`。`match` 適用於它的動作、標籤和卡片標題。執行較舊 OAR 的配對中繼會套用它自己的預設，並拒絕依名稱指定的 `subagent_finished`。

<a id="delivery"></a>

#### 事件如何送達

OAR 會在監看的對話中寫入一則簡短的訊息。它會顯示為[精簡的事件列](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rows)，永遠不會顯示為你的訊息，而且開頭有一行說明它是什麼：

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- 如果監看者閒置，這則訊息會開始一個新的回合。如果它正在回合中，請見下表。
- 30 秒內的事件會合併成一則訊息。
- 每小時超過 20 次喚醒後，其餘的會每 10 分鐘以摘要送達。`question_asked` 和 `error` 仍會立即送達（<kbd>0.9.16 新增</kbd> `question_answered` 也是）。當這個摘要和訂閱的 `digest_minutes` 同時發生時，會由一行 `Digest of` 同時寫出兩者。
- <kbd>0.9.16 新增</kbd> 訂閱的 [`digest_minutes` 和 `quiet_hours`](#subscribe-options) 會把它的其他事件暫緩更久。

| 監看 session 的供應商 | 回合執行期間的事件 |
|---|---|
| Claude、DeepSeek、GitHub Copilot 和 OpenAI | 導正進執行中的回合 |
| Cursor、Grok、Claude Cloud | 成為下一個回合 |

<a id="watching-paired"></a>

#### 在配對的中繼上

該中繼必須在對話中[已解鎖](#locked)並至少允許讀取，而另一個中繼必須接受其他中繼的 agent。單向配對就足夠。此中繼每隔幾秒取得一次事件，而這些事件的行以另一個中繼的名稱開頭：

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

如果連線中斷，另一個中繼會保留發生的事，每個訂閱最多 500 個事件、最長 7 天，並在它再次回應時，以一個標記為 **replayed**（已重播）的列送達，位於 `link_lost` 與 `link_restored` 兩行之間。執行較舊 OAR 的中繼會回應它需要更新。

<kbd>0.9.16 新增</kbd> 對配對中繼之訂閱的摘要和勿擾時段，會在這裡（監看者所在處）套用；`exclude` 也會傳給另一個中繼，用於 `all_idle`、`stalled` 和心跳。重播的事件和其他事件一樣遵守摘要和勿擾時段；此時 `link_restored` 那一行會說明其中有多少個被暫緩、稍後才送達。執行較舊 OAR 的配對中繼不認得 `exclude`：此中繼仍會丟棄那些 session 的事件，但那個中繼會在 `all_idle`、停滯判斷和心跳的清單中計入它們。

<a id="unsubscribe"></a>

#### `unsubscribe`

結束一個訂閱，或以 `"all"` 結束對話在指定中繼上持有的每個訂閱。

| 參數 | 型別 | |
|---|---|---|
| `subscription_id` | id 或 `"all"`，必填 | `subscribe` 傳回的 `id` |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

顯示對話的訂閱：使用中的訂閱，以及最近一小時內結束的訂閱和結束原因。搭配 `watcher` 時，會顯示另一個對話的訂閱，agent 就是這樣在接手之前先查看。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `watcher` | 對話 id | 這個對話 | |

```json
{ "action": "list_subscriptions" }
```

每個訂閱都會顯示它的 session、事件、`once`、`match`、`stalledMinutes` 和 `heartbeatMinutes`，<kbd>0.9.16 新增</kbd> 有設定時還有 `digestMinutes`、`quietHours` 和 `exclude`。使用中的訂閱也會說明它的摘要或勿擾時段目前暫緩了多少個事件（`heldCount`），以及其中第一個何時送達（`nextDeliveryAt`，沒有暫緩時為 `null`）。已結束的訂閱只有在它的最後一個事件仍被暫緩時才會說明，例如在勿擾時段內觸發的 `once` 之後。

```json
{
  "id": "sub_ab12cd34ef",
  "scope": "all",
  "sessions": "all",
  "digestMinutes": 30,
  "quietHours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" },
  "exclude": ["77aa…"],
  "heldCount": 3,
  "nextDeliveryAt": "2026-10-24T04:00:00.000Z"
}
```

<a id="transfer-subscriptions"></a>

#### `transfer_subscriptions`

把另一個對話的每個訂閱移到這個對話，例如新的 session 取代舊的監看者時。一律會以核准卡片詢問你。

| 參數 | 型別 | |
|---|---|---|
| `from` | 對話 id，必填 | 訂閱要移過來的那個對話 |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### 訂閱的存續期間

訂閱在[中繼重新啟動](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)後仍會保留。訂閱會在下列情況結束：

- agent 呼叫 `unsubscribe`，或你在監看者的[清單](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#chip)中按下 **Unsubscribe**；
- 監看者或被監看的 session 被封存；
- 它已觸發，且建立時帶有 `once`；
- 對配對的中繼而言，配對被移除。

<a id="schedules"></a>

### 排程 <kbd>0.9.16 新增</kbd>

agent 可以讓此中繼稍後把提示排入佇列，排進它自己的對話或這裡的另一個 session。不同於 agent 自己 CLI 的計時器，排程在中繼重新啟動和更新後仍會保留。[排程提示](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)從你的角度說明這項功能。

排程需要 **Agents may start and use sessions on this relay**，即使是為 agent 自己的對話排程也一樣。排程由 agent 所在的中繼保存：指定配對中繼的呼叫會以 `REMOTE_RELAY_UNSUPPORTED` 被拒絕。

<a id="schedule"></a>

#### `schedule`

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `text` | 文字，最多 20,000 個字元 | 必填 | 要排入佇列的提示 |
| `at` | 帶時區的 ISO 時間，例如 `2026-11-02T06:30:00Z` | | 何時排入佇列；搭配 `every_minutes` 時為第一次的時間。不能是過去的時間，最多 366 天後。沒有時區的時間會被拒絕 |
| `every_minutes` | 5–10080 | | 每 N 分鐘重複一次；沒有 `at` 時，第一次是從現在起 N 分鐘後 |
| `once` | true \| false | 只有 `at` 時為 true，有 `every_minutes` 時為 false | 第一次觸發後結束。`false` 需要 `every_minutes` |
| `title` | 文字，最多 100 個字元 | | 簡短的名稱，顯示在訊息和清單中 |
| `session` | session id | agent 自己的對話 | 此中繼上要下提示的另一個 session |

至少需要 `at` 或 `every_minutes`。

```json
{ "action": "schedule", "title": "Nightly review", "at": "2026-11-02T02:00:00Z", "every_minutes": 1440, "text": "Review yesterday's merged changes under server/ and list anything risky." }
```

```json
{
  "ok": true,
  "summary": "schedule → desk: every 1440 min, next 2026-11-02T02:00:00.000Z (sch_3f9c2a1e7b04)",
  "schedule_id": "sch_3f9c2a1e7b04",
  "schedule": { "id": "sch_3f9c2a1e7b04", "title": "Nightly review", "everyMinutes": 1440, "once": false, "nextFireAt": "2026-11-02T02:00:00.000Z" }
}
```

時間到時，中繼會把文字排入佇列，成為一則以 `[relay schedule <id> "<title>" · … automated message from OAR, not from the user; it approves nothing]` 開頭的訊息。回合會以目標 session 自己的[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)執行。回合執行期間到達的訊息會排入佇列，或在支援導正的供應商上導正進回合，但絕不會帶有以使用者口吻說話的導正註記。

- **錯過的時間。** 中繼停機期間經過的時間，會在中繼恢復時觸發一次，而不是每個錯過的間隔各觸發一次；重複的排程之後會繼續依循它的時間格（第一次的時間加上整數個間隔）。
- **不會堆積。** 前一次觸發的訊息仍在佇列中等待時，會略過這次重複（清單中的 `skippedCount`）。
- **跳數。** 訊息帶有設定排程那個回合的來源資訊，包括它的跳數，所以排程傳遞的提示，記錄的跳數不會比那個回合直接下的提示少（[跨中繼](#across-relays)）。

**另一個 session。** 有 `session` 時，排程會對那個 session 下提示。它和 `send` 受到同樣的管制：在 *ask* 和 *plan* 模式下，你要在卡片上核准它，而且它會計入[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard)詢問你之前對其他 agent 的提示，設定時計一次，每次觸發時再各計一次。這個額度用完後，觸發會被暫緩：`list_schedules` 會顯示 `heldForApproval` 和 `heldSince`。當你在設定它的對話中寫入訊息，或在它的 agent 為下一個對其他 agent 的提示所提出的卡片上選擇 **Allow** 時，它就會送出；中繼每分鐘會再檢查一次。<kbd>0.9.28 新增</kbd> 第一次暫緩時，設定它的對話中也會出現一張卡片，帶有 **Allow once**（僅允許一次）、**Allow for this session** 和 **Leave held**（維持暫緩）；見[被暫緩的排程](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard-schedule)。為 agent 自己的對話設定的排程既不計數，也不會被暫緩。

<a id="list-schedules"></a>

#### `list_schedules`

列出觸發到這個對話中、或由它設定的排程：使用中的排程，以及最近一小時內結束的排程和 `endReason`（`unscheduled`、`fired`、`archived` 或 `deleted`）。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `session` | session id | 這個對話 | 要列出其排程的另一個對話 |

每個排程都有 `id`、`session`（id 和標題）、由另一個對話設定時的 `setBy`、`title`、它的 `text` 的開頭、`at`、`everyMinutes`、`once`、`nextFireAt`、`lastFiredAt`、`firedCount`、有略過時的 `skippedCount`，以及被暫緩期間的 `heldForApproval` 和 `heldSince`。

<a id="unschedule"></a>

#### `unschedule`

結束對話的一個排程：觸發到它之中或由它設定的排程。

| 參數 | 型別 | |
|---|---|---|
| `schedule_id` | id，必填 | `schedule` 或 `list_schedules` 傳回的 id |

<a id="schedule-lifetime"></a>

#### 排程何時結束

排程在下列情況結束：設定為 `once` 時於觸發後、呼叫 `unschedule` 或在標題列的 **⏰** 清單中按 **Cancel**（取消）時，以及它觸發的 session 或設定它的對話被封存或刪除時。[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)則會把這兩種排程移到新的對話。一個對話最多可有 20 個觸發到它之中的使用中排程，並最多可為其他 session 設定 20 個；超過時會回傳 `REMOTE_RELAY_SCHEDULE_LIMIT`。

<a id="asks"></a>

### 不會卡住的提問 <kbd>0.9.16 新增</kbd>

agent 可以向你提問，然後繼續工作：問題會以卡片形式顯示在它的 session 和你的 Inbox（收件匣）中，agent 稍後才會得知答案。[提問與 Inbox](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 從你的角度說明這項功能。

<a id="ask"></a>

#### `ask`

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `question` | 文字，最多 500 個字元 | 必填 | 問題；背景說明放在 `detail` |
| `options` | 最多 8 個標籤，每個最多 120 個字元 | | 以按鈕顯示的答案；你隨時可以自己輸入答案 |
| `recommendation` | 文字，最多 300 個字元 | | agent 建議的答案：其中一個選項，或自由文字 |
| `detail` | 文字，最多 2000 個字元 | | 背景說明，以摺疊的純文字顯示 |
| `urgency` | `normal` \| `now` | `normal` | `now` 也會傳送推播通知給你 |
| `session` | session id | agent 自己的對話 | 要代為提問的 session，位於指定的中繼上 |
| `stub` | true \| false | false | <kbd>0.9.40 新增</kbd> 同時把 agent 自己的 ask 提問歸檔為 `project` 的[計畫草稿](#ask-stub) |
| `project` | 專案 key 或 id | | <kbd>0.9.40 新增</kbd> 搭配 `stub`：此中繼上的一個專案 |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` 會立即返回 `question_id` 和 `status: "pending"`。agent 應繼續處理不依賴答案的工作，並且在問題待處理期間，不要再問同樣的問題。

**答案。** 當你回答或關閉問題時，agent 會收到中繼事件 `question_answered`，包含 `question_id`、你的 `answer`、你選的 `choice`、你關閉它時的 `dismissed`，以及 `via`，也就是你回答時所在的中繼：保存這個 ask 提問的中繼，或你使用其 Inbox 的配對中繼。它不需要訂閱。這個事件是緊急的：任何摘要或勿擾時段都不會暫緩它。它是自動產生的，不會核准其他任何事，而且在[迴圈保護](#approvals)中不算作你傳送的訊息：回答 ask 提問並不會重設 agent 彼此可傳送之提示的計數。

**誰來回答。** 只有你，在 session 中或在此中繼的 Inbox 中。<kbd>0.9.27 新增</kbd> 配對中繼上的 ask 提問要在那個中繼上回答；這裡的 Inbox 會以 **Open there**（在該處開啟）顯示它。<kbd>0.9.44 新增</kbd> 那個中繼允許此中繼回答它時，也可以在這裡的 Inbox 中回答；見[已配對中繼的卡片](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired-answers)。`answer_question` 會拒絕 ask 提問。

**管制。**

- 關於 agent 自己對話的 ask 提問，以及 `list_questions` 和 `withdraw`，不需要任何設定，也不需要提到中繼。
- 有 `session` 時，agent 是代另一個 session 提問：在此中繼上需要 **Agents may start and use sessions on this relay**，在配對的中繼上需要 **Agents may** 至少為 **Read and prompt**，且該中繼已解鎖。這樣的 ask 提問屬於寫入：在 *ask* 和 *plan* 模式下，你要在卡片上核准它，而且它遵守跳數限制（[跨中繼](#across-relays)）。迴圈保護不會計入它。卡片顯示在那個 session 中，而那個 session 和提問的對話都會收到答案。
- 關於配對中繼上某個 session 的 ask 提問，會保存在該中繼上；在它未結束期間，此中繼每 5 秒檢查一次是否已有答案（該中繼沒有回應時則每 30 秒）。執行較舊 OAR 的中繼會回應 `REMOTE_RELAY_UNSUPPORTED`。

每個提問的對話最多可有 20 個待處理的 ask 提問，每個被詢及的 session 也最多 20 個；超過時會回傳 `REMOTE_RELAY_QUESTION_LIMIT`。ask 提問不會過期。

<a id="ask-stub"></a>

#### 當作計畫草稿 <kbd>0.9.40 新增</kbd>

帶上 `stub: true` 和 `project`（此中繼上的一個專案），並有規劃里程碑和切片的權限時，agent 自己的 ask 提問也會歸檔為專案第一個已擱置里程碑中的已規劃切片：key 為 `ps-NNNN`，也就是中繼的下一個草稿編號，提問當作標題，詳細內容當作備註。回應會在 `stub` 下列出它（`key`、`number`、`sliceId`）。你的回答，或你關閉了卡片，會寫入這個切片，`read_project` 會在切片的 `stub` 中顯示它。<kbd>0.9.41 新增</kbd> 草稿所屬的專案已封存或正在搬移時，使用者的回答會被拒絕，卡片保持待回答：`POST /api/relay-question/:id/answer`（以及配對中繼 Inbox 使用的 `POST /api/relay-asks/remote/answer`）會回應 409 和專案的代碼，`PROJECT_ARCHIVED`（取消封存專案後再回答，或關閉卡片）或 `PROJECT_MOVING`（稍後再試）。關閉卡片一律會成功；在這樣的專案上，切片之後不會留下相關紀錄。沒有已擱置里程碑的專案會拒絕它，也不會提問。請參閱[計畫草稿](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stubs)。

<a id="list-questions"></a>

#### `list_questions`

列出對話的 ask 提問：待處理的，以及最近一天內已回答、已關閉或已收回的，連同它們的狀態和答案。搭配 `session` 時，列出關於另一個 session 的 ask 提問。在配對的中繼上，它會列出這個對話在那裡提出的 ask 提問；那裡的 `read_session` 則會列出 session 每個待處理的問題。

| 參數 | 型別 | 預設 | |
|---|---|---|---|
| `session` | session id | 這個對話 | 要列出其 ask 提問的另一個 session |

<a id="withdraw"></a>

#### `withdraw`

收回仍在待處理的 ask 提問。只有提問的對話可以收回它。

| 參數 | 型別 | |
|---|---|---|
| `question_id` | id，必填 | `ask` 傳回的 id |

ask 提問也會在它的 session 被刪除時結束（不會通知任何人），以及在與保存它的中繼之間的配對被移除時結束。<kbd>0.9.44 新增</kbd> 封存它的 session 會保留它；0.9.44 之前，封存也會讓它結束。[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)會把它的 ask 提問移到新的對話。

<a id="projects"></a>

### 專案 <kbd>0.9.35 新增</kbd>

此中繼和配對的中繼的[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)透過五個動作讀取和更新，<kbd>0.9.36 新增</kbd> agent 還可以用第六個動作提議一條常設規則。保存專案的中繼負責讀取、決定和寫入。它們不需要任何設定，也不顯示核准卡片，在 ask 或 plan 模式下也一樣；需要你同意的事項會改為請求一項 [agent 權限](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rights)，沒有它就什麼都不會寫入（`AGENT_RIGHT_REQUIRED`）。

| 動作 | 作用 |
|---|---|
| `list_projects` | 列出專案；`relay` 為 `"all"` 時，列出此中繼的專案、對該 session 開放的每個配對的中繼的專案，以及該 session 自己的專案 |
| `read_project` | 顯示專案的里程碑和切片、連結、近期歷程以及等你處理的驗證；<kbd>0.9.36 新增</kbd> 也會顯示它的常設規則、警告，以及它各回合的用量：總計、依里程碑、依切片，以及本週和上週；<kbd>0.9.40 新增</kbd> 帶 `view: "compact"` 時只提供概要 |
| `next_slice` | 指出第一個相依項目皆已驗證的就緒切片 |
| `update_slice` | 讓切片在已規劃、就緒、進行中、已實作、已驗證或已捨棄之間推進，變更其備註，或新增連結；<kbd>0.9.40 新增</kbd> 在其備註後追加段落，把它標記為 merged |
| `update_project` | 建立專案，變更其名稱或目標，新增並排序里程碑和切片，關閉里程碑；<kbd>0.9.36 新增</kbd> 擱置和取消擱置里程碑；<kbd>0.9.37 新增</kbd> 把切片移到另一個里程碑；<kbd>0.9.38 新增</kbd> 提議專案的儲存庫；<kbd>0.9.40 新增</kbd> 重新命名里程碑 |
| `propose_rule` | <kbd>0.9.36 新增</kbd> 把一條常設規則以收件匣中的 **Rule · waits on you**（規則 · 等你處理）卡片交給你；在你回答之前什麼都不會改變 |

<kbd>0.9.46 新增</kbd> 帶 `slice`（其 key 或 id）的 `read_project` 會以 `view: "slice"` 作答：專案的標頭資訊、該切片所在的里程碑，以及那一個切片的完整內容（它的版本、狀態、備註、連結、帶各自 key 和狀態的 `dependencies`、認領它的 session 和警告），沒有任何其他切片、歷史或用量。agent 在 `update_slice` 之前讀取它。未知的切片回傳 404 `PROJECT_SLICE_NOT_FOUND`；`slice` 不能與 `view`、`states` 或 `milestone` 同時使用。compact 檢視也會顯示每個切片的版本。

省略 `relay` 時，動作會送往該 session 自己專案所在的中繼，沒有則送往此中繼。`create_session` 和 `update_session` 接受 `project` 和 `slice`，用來設定 session 所處理的專案和切片；目標中繼會在建立或變更任何內容之前檢查它們。已暫停的專案會擱置 `create_session`，直到你回答 agent 回合上的卡片（拒絕時為 `PROJECT_PAUSED`）。專案搬移期間，寫入會回傳 503 `PROJECT_MOVING`，而且 <kbd>0.9.44 新增</kbd> 沒有任何寫入會等待；0.9.44 之前，不需要你許可的切片更新會等待。在由你親自驗證的切片上，卡片等待期間的第二次「verified」會回傳 `PROJECT_AWAITING_OWNER`。沒有專案功能的配對的中繼回傳 `REMOTE_RELAY_UNSUPPORTED`。

<kbd>0.9.44 新增</kbd> **每個專案只有一個所屬中繼。** 專案存放在一個中繼上，來自其他中繼的寫入只會送到那裡，否則哪裡都不送。保存專案的配對中繼沒有回應時，呼叫會立即失敗，回傳 503 `PROJECT_HOME_OFFLINE`，寫出那個中繼和它最後出現的時間（`details.lastSeenAt`）；回應內容保留 `relayCode: "REMOTE_RELAY_OFFLINE"`，也就是這種回應以前的代碼。此中繼上不會傳送、變更或保留任何東西，讀取也同樣會失敗：不會把任何副本當作最新內容提供。已送出卻沒有得到回應的寫入，可能已經在那裡生效：它會以同樣的方式回應，並附上 `details.outcome: "unknown"` 和它的 `writeId`。agent 再次寫入前要先讀取專案；以同一個寫入 ID 重試時，那裡會把它當作重複的寫入來回應。0.9.44 之前，部分寫入到不在線上的中繼時會回應 `"status": "queued"`，並在此中繼上等待；依賴這一點的腳本現在會收到 `PROJECT_HOME_OFFLINE`，並在那個中繼回應後再試一次。

較舊的 OAR 在此中繼上排入佇列的更新仍會送達，每個一次，依照順序。從此中繼執行的 `read_project` 會把它們列在 `pendingWrites` 下，並把它們的切片標示為 `updatePending`；在它們送出之前，對該專案的新寫入會被拒絕。版本已不相符的排隊更新會在那裡被拒絕，絕不會被套用。在那裡被拒絕，或 14 天後仍在等待的更新，會以 `project_outbox` 中繼事件通知做出它的 session 一次（如果那個 session 仍開著），事件中寫出 ID、key、狀態和代碼。

<kbd>0.9.44 新增</kbd> **帶著讀到的版本寫入。** `update_slice` 和 `update_project` 的各個步驟接受一個選填的 `version`：agent 讀到的版本，在變更狀態、取代備註、移動或重新命名時一併傳入。如果切片、里程碑或專案在那之後已變更，就不會寫入任何東西，409 `PROJECT_CONFLICT` 會帶回是誰在何時變更了它，對切片的寫入還會帶回目前的切片。執行較舊 OAR 的所屬中繼無法檢查版本，所以帶 `version` 寫入到那裡時，會在此中繼被拒絕，回傳 409 `PROJECT_HOME_OUTDATED`，也不會送出任何東西：請省略版本，或更新那個中繼。<kbd>0.9.46 新增</kbd> 對於切片寫入，`PROJECT_CONFLICT` 會在 `details.slice` 中帶回目前的切片，答覆還會說明，如果變更仍然成立，就用它的版本重試。

<kbd>0.9.44 新增</kbd> **認領。** 認領一個由其他 session 進行中的切片會被拒絕，回傳 409 `PROJECT_CLAIMED`，並寫出持有者。session 被封存或刪除時，它的認領會結束：在此中繼上立即結束，在配對中繼上則在那個中繼一回應時結束，不論要多久。在搬移中、已完成或已封存的專案上的認領會保留，在配對的中繼上只有從 0.9.44 起做出的認領才會結束。給 0.9.43 或更舊版本中繼的認領釋出，會等到它執行 0.9.44 才進行。你可以用 [**Release claim…**](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#release-claim)（釋出認領…）自己釋出認領。

<kbd>0.9.44 新增</kbd> **僅限擁有者。** 配對中繼的 agent 絕不能在保存專案的中繼上關閉里程碑，或變更專案的名稱或目標，不論它的中繼被授予了什麼權限。這樣的呼叫會在呼叫端的中繼被拒絕，回傳 403 `PROJECT_OWNER_ONLY`，在顯示任何卡片或送出任何東西之前就拒絕，專案的中繼也會拒絕；不會變更任何東西。它仍然可以提議儲存庫、有建立權限時建立專案，以及有關閉、擱置和取消擱置的權限時，擱置和取消擱置里程碑，以及把切片移到已擱置的里程碑。專案自己中繼上的 agent，依各自的權限仍可執行這兩個步驟。

<kbd>0.9.40 新增</kbd> 對於配對中繼上的 session，`project_relay: "this"` 會把它連結到此中繼保存的專案：此中繼檢查專案和切片，配對的中繼只接受來自專案所屬中繼的連結。這適用於呼叫端對話在那裡啟動的 session；那個中繼自己的 session 要從那個中繼連結。不帶它時，配對的中繼會找自己的專案，若此中繼保存著同名專案，拒絕訊息會提示傳入 `project_relay: "this"`。來自非檢出資料夾的等待中提交檢查會寫明原因（`no_checkout`、`not_a_repo`）：從 session 自己的中繼用 `update_session` 的 `cwd` 把 session 指向一個檢出，在那裡 fetch，然後再送出一次驗證。

<kbd>0.9.36 新增</kbd> `list_projects` 會提供每個專案的警告數，`read_project` 會列出這些警告，每一則都附有類型：`stale_in_progress`、`stale_implemented`、`commit_check`、`commit_drift`、`unverified_dependency` 和 `working_while_paused`；<kbd>0.9.38 新增</kbd> 還有 `commit_pending`（已驗證切片的提交檢查在驗證 2 小時後仍待定）、`reopened`（你重新開啟了已驗證的切片，而它之後既未被驗證也未被捨棄；只顯示，不通知）和 `verified_before_dependency`（已驗證的切片有一個未驗證的相依項目，不論它在哪個里程碑，已捨棄的也算）。agent 只要承載自己的切片，就能避免它被視為停滯：用 `create_session` 或 `update_session` 把自己的 session 設定到該專案和切片上。里程碑以 `update_project` 加上 `milestones: {park: ["m3"]}` 擱置，以 `{unpark: ["m3"]}` 取消擱置；擱置期間，`close_milestone` 會拒絕它（`PROJECT_MILESTONE_PARKED`）。指定了 `rules` 的 `update_project` 會讓規則維持原樣。`propose_rule` 接受 `project` 和 `text`，也就是一條最多 1,000 個字元的規則；每個專案最多 10 則、每個 session 最多 3 則提議可以同時等待，超過時回傳 `PROJECT_PROPOSALS_FULL`。請參閱[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#warnings)。

<kbd>0.9.37 新增</kbd> 用 `update_project` 和 `"slices": {"move": [{"slice", "milestone", "after"}]}` 把切片移到其專案的另一個里程碑。這需要規劃里程碑和切片的權限；從未關閉的里程碑移到已擱置的里程碑時，還需要關閉、擱置和取消擱置里程碑的權限。切片會保留它的 ID、狀態、歷程、連結、檢查、用量和相依性。任一側的里程碑已關閉時，移動會以 `PROJECT_MILESTONE_CLOSED` 被拒絕，`details.side` 為 `from` 或 `to`；在同一個里程碑內，`after` 只會改變順序。同一呼叫中發生移動後，`order` 會依移動後的情況列出那個里程碑的切片。執行較舊 OAR 的所屬中繼不認得移動：呼叫會回傳「the home relay is older: slices.move was not applied」，並在 `details.done` 中列出它已完成的其他部分。等待你處理的 Verify 卡片在其切片被移動時會保留；切片狀態的改變（包括捨棄）會撤回它。請參閱[移動切片](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#move-slice)。

<kbd>0.9.46 新增</kbd> 不帶 `after` 新增的里程碑或切片會到其清單的末尾，或者當保存專案的中繼的擁有者把 **Settings → General → Projects**（設定 → 一般 → 專案）設為 Top 時到頂部（里程碑和切片分開設定）。一次呼叫中不帶 `after` 的多次新增會按給定順序連成一塊。`after` 始終優先，不帶 `after` 移動的切片仍然排在最後，匯入會保留它讀取到的順序。設為 Top 時，一個新加入的未關閉里程碑會成為目前里程碑，因此必須保持 M1 在 M2 之前的計畫要指定 `after`。

<kbd>0.9.38 新增</kbd> **提議儲存庫。** 同時帶有 `repo` 和 `branch` 的 `update_project` 會提出一則儲存庫提議：完整的 URL 或 `user@host:path`，不能是 `owner/repo`，以及分支。URL 會去掉使用者名稱、密碼、查詢和片段；`user@host:path` 會保留其使用者，只去掉密碼。含有不可見字元或雙向控制字元的那一行，或含有空格的分支，會被拒絕。它不需要 agent 權限，在配對的中繼上則和任何 `update_project` 一樣需要 *Full* 權限。提議會被保存，但在你確認之前不會生效；回答帶有 `repoProposal` 及其 `status`：`pending`、`unchanged`（這一行已在等待）或 `current`（它已經是專案的那一行）。不帶 `repo` 的建立會回答 `repoHint` 和警告「no repository proposed」；當 session 在其中繼上有 git 檢出時，還會附上該檢出的 origin 和目前的分支作為建議。執行較舊 OAR 的主中繼會回答「the home relay is older: the repository proposal was not applied」，並在 `details.done` 中列出它在那裡完成的內容。請參閱[提議儲存庫](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#repo-proposal)。

<kbd>0.9.38 新增</kbd> **立即檢查待定的提交。** 在儲存庫的檢出中 fetch 之後，agent 對該切片再次傳送 `verified`，可以帶上它已驗證的 `commit`，也可以不帶。它的中繼在該 session 的檢出中執行檢查，保存專案的中繼只在結果為 ok 時保存它。其他任何結果、另一個提交、實作了該切片或屬於其譜系的 session，或比檢查開始時那次驗證更新的驗證，都會回答為未變更並附上原因說明，絕不是拒絕。在有儲存庫的專案中，每個 `verified` 都會把它執行的檢查作為 `commitCheck` 傳回。對相依項目沒有全部驗證的切片傳送的 `verified` 會被接受，其回答帶有列出這些相依項目的 `note`。提交必須是完整的 ID：短雜湊會被拒絕，並提示 `git rev-parse <hex>`；以 12 個或更多零結尾的完整長度 ID 也會被拒絕。

<kbd>0.9.38 新增</kbd> 你重新開啟已驗證的切片時，實作它的 session 和驗證它的 session（或請你驗證的 session）會收到一個 `project_reopened` 中繼事件，內含切片、它的新狀態和版本，以及你的說明；配對的中繼上的 session 會透過配對收到通知，已封存或已刪除的 session 不會收到。agent 自己的狀態變更不會通知任何人。

<kbd>0.9.40 新增</kbd> **簡要讀取大型專案。** 帶 `view: "compact"` 的 `read_project` 依里程碑回應它的 key、標題、狀態和依狀態統計的切片數，依切片回應它的 key、標題、狀態、認領它的 session（在進行中或已實作時）和它的警告種類，並依種類統計專案的警告。不含備註、連結、歷程或用量。`states: ["ready", "in_progress"]` 只列出處於這些狀態的切片，而計數仍統計全部，`milestone` 把範圍限定在一個里程碑。超過 100,000 個字元的完整回應會在開頭帶上 `sizeNote`，指出精簡檢視和只讀一個里程碑的讀取方式，回應本身保持完整。執行較舊 OAR 的配對中繼會傳回完整回應，由此中繼產生精簡回應。

<kbd>0.9.40 新增</kbd> **在切片的備註後追加內容。** 帶 `append_note: "Checked the migration on a copy."` 的 `update_slice` 會把文字當作獨立的一段追加到備註最後，附上日期，並以寫入它的 session 署名。它不需要任何 agent 權限，兩個 agent 的追加都會保留；`notes` 仍會取代全部文字，兩者不能在同一次呼叫中一起使用。會讓備註超過 20,000 個字元的追加會被拒絕，回傳 400 `PROJECT_TOO_LONG`，剩下的空間在 `details.remaining` 中。執行較舊 OAR 的所屬中繼會回應「the home relay is older: append_note was not applied」。

<kbd>0.9.40 新增</kbd> **把切片標記為 merged。** 對已實作或已驗證的切片使用帶 `merged: {commit}` 的 `update_slice`，需有規劃權限，且不能和 `state` 一起使用，會把切片標記為已合併到專案的目標分支。此中繼會像驗證時一樣在 session 的檢出中檢查提交：ok 會被儲存，等待中會以等待中儲存（要立即檢查，請 fetch 後再送出一次），不存在或不在目標分支上會被拒絕，回傳 409 `PROJECT_COMMIT_CHECK_FAILED`。提交檢查回答 ok 的已驗證切片會自動被標記。標記（`commit`、`branch`、`at`、`by`、`check`）在切片被重新開啟後仍會保留；`read_project` 會把它顯示為 `merged`。執行較舊 OAR 的所屬中繼會回應「the home relay is older: the merged mark was not applied」。請參閱 [merged 標記](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#merged)。

<kbd>0.9.48 新增</kbd> **切片自己的目標分支。** 有規劃權限時，對 `update_slice` 使用 `target_branch`（一個分支名稱；`""` 或 `null` 會清除它），或在 `update_project` `slices.add` 的項目上使用 `target_branch`：已驗證和 merged 的提交檢查之後會針對那個分支而不是專案的目標分支進行，拒絕時會寫出檢查的分支，同一次呼叫中的 `state` 會在新分支上檢查。`read_project` 會把它顯示為 `targetBranch`（`null`：專案的目標分支）。變更它會撤回一個正在等擁有者的驗證。執行較舊 OAR 的所屬中繼會拒絕這個欄位，不會送出任何東西。

<kbd>0.9.40 新增</kbd> **重新命名里程碑。** 帶 `milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths", goal: "Gravel by spring"}]}` 的 `update_project` 會變更里程碑的 key、標題或目標，需有規劃權限；依 key 或 id 指定，`goal: ""` 會清空目標。它在呼叫的 `add` 之後執行，因此同一次呼叫中後面的部分會用新 key 指稱這個里程碑。已關閉的里程碑會保留它的 key（409 `PROJECT_MILESTONE_CLOSED`），但接受新的標題和目標；其他里程碑已使用的 key 會回傳 409 `PROJECT_KEY_TAKEN`。歷程會保留變更前後的值。執行較舊 OAR 的所屬中繼會回應 409「the home relay is older: milestones.update was not applied」，已完成的部分在 `details.done` 中。

<kbd>0.9.40 新增</kbd> **更正已實作的提交。** 對已實作的切片再次送出帶另一個 `commit` 或 `branch` 的 `implemented`，會更新它的證據。實作它的 session 不需要其他條件。當那個 session 已經不在（例如已封存）時，另一個 session 可以用 `update_slice {state: "implemented", commit, branch, note}` 並憑規劃權限更正它：實作紀錄會保留實作者並寫明是誰更正的，歷程保留更正前後的提交和分支，回應中的狀態步驟會寫有 `corrected: true`。更正者和實作者一樣不能驗證這個切片；由另一個 session 或你來驗證。已在等你處理的驗證會保留（`verificationKept`）。已驗證的切片不能這樣變更：請先重新開啟它。

<kbd>0.9.36 新增</kbd> 匯入 session 只寫入它自己的草稿，不顯示卡片。在 `relay_tool` 中，它只能在此中繼上使用 `list_relays`、`list_projects`、`read_project`、`next_slice`、`update_project` 和 `update_slice`；其他一切都回傳 `PROJECT_IMPORT_ONLY`。它以 `update_project` 加上 `propose: true` 交出草稿；在此之前，**Confirm**（確認）會被拒絕。<kbd>0.9.38 新增</kbd> 它的草稿不接受儲存庫提議：它的 `repo` 和 `branch` 會在 `ignored` 下傳回。請參閱[匯入專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#import)。

`events` 為 `["project_changed"]` 並帶有 `project` 的 `subscribe`，會在該專案變更時喚醒 agent，<kbd>0.9.36 新增</kbd> 每出現一則新警告也會喚醒一次，<kbd>0.9.37 新增</kbd> 切片被移到另一個里程碑時也會喚醒，並寫明它離開的里程碑和移入的里程碑（執行較舊 OAR 的監看者會把移動讀成切片上的警告）；請參閱[監看專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#watching)。

<a id="pipelines"></a>

### 管線 <kbd>0.9.45 新增</kbd>

這些操作處理此中繼或某台配對的中繼（管線的所屬中繼）上的[管線](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)；為 `"this"` 時可以省略 `relay`。

| 操作 | 參數 | 內容 |
|---|---|---|
| `list_pipelines` | | 管線清單：key、標題、狀態、問題，以及 `use` 行（管線作者寫的一句話，說明何時、以哪些輸入執行它；OAR 版本較舊的配對的中繼沒有管線，會以 409 `REMOTE_RELAY_UNSUPPORTED` 拒絕該呼叫） |
| `read_pipeline` | `pipeline`、`view?`、`rev?`、`before?`、`script?` | 版本、問題、session 的授權、修訂版（用 `before` 翻到上一頁）、開關及其值；`view` 不是 `compact` 時還包括文字、模型和屬性表。`rev` 讀取單一修訂版及其 diff。`calls` 和 `calledBy` 列出它呼叫的管線和呼叫它的管線。<kbd>0.9.46 新增</kbd> `scripts` 列出管線自己的腳本；帶 `script` 時讀取其中一個（見[管線自己的腳本](#pipeline-scripts)） |
| `update_pipeline` | `pipeline` 或 `create`、`version`、`text?`、`state?`、`delete?`、`revert?`、`note?`、`script?`、`name?` | `text` 是整個檔案，`state` 為 `draft` 或 `active`。`create: true` 加 `text`（或以 `pipeline` 作為空白草稿的 key）建立新管線。在 agent 讀取的 `version` 之後被變更過的管線會以 `PIPELINE_CONFLICT` 拒絕，並寫明是誰變更的，什麼也不會寫入。<kbd>0.9.46 新增</kbd> 帶 `script` 時，它改為寫入管線自己的某個腳本（見[管線自己的腳本](#pipeline-scripts)） |
| `run_pipeline` | `pipeline`、`inputs?`、`dedupe_key?`、`wait_seconds?` | 啟動一條啟用的管線的執行，並傳回其 ID。如果帶有相同 `dedupe_key` 的執行仍被保留，就不會再次啟動。設定 `run.autostart: false` 時，執行會在佇列中等你開始 |
| `read_run` | `run`、`view?`，或 `pipeline`、`before?`、`limit?` | 用 `run`：執行、它的步驟和輸出（script 步驟還包括記錄的最後幾行，或執行它的中繼）、呼叫樹（`parent`、`root`、`children`）；`compact` 把扇出項目彙總為數量。用 `pipeline`：它的一頁執行，預設 20 條 |
| `control_run` | `run`、`control`、`step?`、`segment?`、`item?` | `pause`、`resume`、`cancel`（以已取消結束）、`stop`（以失敗結束）、`retry_step`（失敗步驟的新嘗試）、`send_back`（退回到 `segment`）、`cancel_step`（把執行中的步驟當作失敗的嘗試結束）、`retry_item` 和 `drop_item`（扇出項目，例如 `split#3`） |
| `control_run` | `pipeline`、`controls` | 設定管線的開關，例如 `{"window": "on"}`；要嘛全部設定，要嘛都不設定。執行會在步驟開始時讀取它們 |
| `step_result` | `run`、`step`、`outputs`、`status?`、`note?` | 提交分派給此 session 的步驟的結果：`ok`（預設）時附上以步驟輸出連接埠為鍵的 `outputs`，`failed` 時附上 `note`。不符的輸出會連同問題一起被拒絕，agent 可以在同一回合中修正 |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**授權。** 讀取不需要任何條件。建立管線需要 agent 權限 **Create pipelines**（建立管線）；建立它的 session 在該 session 結束之前都可以編輯、執行和控制它。其他每次寫入、`run_pipeline` 和 `control_run` 都需要 session 對該管線的授權，也就是你在卡片上的 **Allow**（僅一次或在此 session 中）：*執行授權* 涵蓋 `run_pipeline` 和 `control_run`，*編輯授權* 還涵蓋所有寫入。沒有授權時，呼叫會顯示一張卡片，若你不允許，則以 `PIPELINE_GRANT_REQUIRED` 傳回。儲存一條會呼叫其他管線的管線，需要對其中每一條都有執行授權；儲存時呼叫了中繼上不存在的管線 key，即使是草稿也會以 `PIPELINE_UNUSABLE` 拒絕；在配對的中繼上，新增呼叫的儲存會被拒絕。請參閱[執行授權](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#grant)。把管線連結到專案，也就是在其標頭中新增或變更 `project:`，還需要規劃切片的 agent 權限；請參閱[把執行鏡像到專案](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#project)。在配對的中繼上，**Agents may** 的層級優先適用：讀取需要 *Read only*，執行和控制需要 *Read and prompt*，編輯需要 *Full*。<kbd>0.9.46 新增</kbd> 擁有者開啟了 [**Agents may run and control**（允許 agent 執行與控制）](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents-may-run)的管線，不必授權即可由本中繼的 agent 以及權限為 *Read and prompt* 或 *Full* 的已配對中繼的 agent 執行和控制；`list_pipelines` 和 `read_pipeline` 把它顯示為 `agentsMayRun`。

<a id="pipeline-scripts"></a>

#### 管線自己的腳本 <kbd>0.9.46 新增</kbd>

`read_pipeline` 和 `update_pipeline` 上的 `script`（腳本的名稱或 id）作用於[管線自己的腳本](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#scripts)之一：

- `read_pipeline` 在 `scripts` 下列出它們，每個帶有 id、名稱、版本、大小、行數、`usedBy`（指明它的區段）和它被刪除時的 `deletedAt`。`read_pipeline {pipeline, script}` 以腳本的程式碼和一頁修訂版作答（用 `before` 取更舊的；`compact` 省略程式碼）；帶 `rev` 時，回答那一個修訂版的程式碼及其與上一版的 diff。
- `update_pipeline {pipeline, script, version, ...}` 只寫入那個腳本，絕不寫管線的文字。`version` 是腳本的，呼叫會做其一：`text`（全部新程式碼）、`name`（新名稱；指明它的區段會隨之重新命名，算作一次管線修訂版）、`revert`（腳本的一個修訂版）或 `delete: true`。`create: true` 加 `script`（新名稱）和 `text`（其程式碼）會建立一個腳本。`note` 隨修訂版保留。
- 管線的編輯授權涵蓋它的腳本；卡片會寫明呼叫要變更的腳本。錯誤或已被佔用的名稱，或此後被變更或刪除的腳本，會在任何卡片之前被拒絕。
- agent 不能還原已刪除的腳本（你在[腳本分頁](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#scripts-tab)中做），也不能清空某個腳本的程式碼：空的 `text` 視為沒有。
- 在已配對的中繼上，`script` 需要那台中繼執行 OAR 0.9.46 或更新版本；較舊的（或版本未知的）會在傳送任何內容之前以 409 `REMOTE_RELAY_UNSUPPORTED` 被拒絕。
- 拒絕：`script_name`（400）、`script_name_taken`（409）、`script_code`（400，不是文字）、`script_too_large`（400，超過 256 KB）、`script_limit`（409，50 個腳本）、`script_in_use`（409，刪除時有區段指明它；回答會列出它們）、`script_not_found`（404）、`script_deleted`（410）、`script_revision_not_found`（404）和 `PIPELINE_CONFLICT`（409）。

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### 等待一次執行

`run_pipeline` 上的 `wait_seconds`（預設 0，即立即回答）會在執行啟動後，以及有授權卡片時在其之後，最多等待這麼久；與 [`send`](#waiting) 一樣，絕不超過中繼的 **Longest wait per tool call**。此時回答中會加上 `status` 和 `run`（ID、編號、目前狀態）：

| `status` | 時機 | 另外包括 |
|---|---|---|
| `ok`、`failed`、`cancelled`、`skipped` | 執行在等待期間結束；啟動時就被略過的執行會立即回答 | 與 `read_run` 形式相同的 `outputs`（檔案輸出為其參照；超過 64 KB 時為 `null` 和 `outputsOmitted`，請用 `read_run` 讀取），失敗的執行附 `error`，`skipped` 附代碼和原因 |
| `held` | 執行一開始等你時立即回答 | `cards`，每張為 `{id, text, options}`，扇出時可能有多張；只有你能回覆它們 |
| `paused` | 執行在沒有卡片的情況下暫停時立即回答 | `reason` |
| `queued`、`running` | 等待時間用完（或執行在等待手動開始） | 稍後用 `read_run` 讀取，或用 `pipeline_changed` 關注 |

在配對的中繼上，每個請求都保持簡短：執行在那裡以最多 10 秒的等待啟動，之後由此中繼用 `read_run` 讀取，間隔從 2 秒開始，每次加倍到 10 秒，直到執行結束、擱置或等待時間結束。失敗的讀取會在下一個間隔重試。等待時間結束時，會回答最後看到的執行狀態，而不是回報錯誤；如果那台中繼沒有回應最後一次讀取，回答中還會附上 `unreachable: true` 和一則指明該執行的 `note`。OAR 版本較舊的配對的中繼沒有管線：該呼叫會以 409 `REMOTE_RELAY_UNSUPPORTED` 被拒絕。等待時間被截斷為中繼的上限時，`note` 會說明。

<a id="pipeline-events"></a>

#### 關注一條管線

帶 `events: ["pipeline_changed", "pipeline_step_changed"]` 和 `pipeline` 的 `subscribe`（僅限此中繼，不需要 `sessions`）會在該管線的某次執行或其某個步驟變化時喚醒 agent（[事件](#events)）。事件包含 ID、狀態和操作者，不包含提示或結果。刪除管線會結束訂閱。
<a id="browser"></a>

### 你自己的 Chrome <kbd>0.9.39 新增</kbd>

`browser` 在你從自己的 Chrome 分享的分頁中工作；OAR 瀏覽器擴充功能會把這個 Chrome 連結到一個中繼：`"this"` 或一個配對的中繼。如何連結瀏覽器、設定和卡片，見[瀏覽器連結](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| 參數 | 類型 | |
|---|---|---|
| `relay` | `"this"` 或此中繼的名稱，或一個配對的中繼 | 瀏覽器連結在哪裡 |
| `op` | 必填 | `status`、`tabs` 和 `open` 不需要分頁；`dom`、`styles`、`layout`、`scroll`、`screenshot`、`console` 和 `network` 需要以 look 或 debug 模式分享的分頁；`eval`、`cdp`、`emulate`、`navigate` 和 `reload` 需要以 debug 模式分享的分頁。見[分頁與模式](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#modes) |
| `tab` | 數字 | 來自 `tabs` 的 `tabId` |
| `args` | 物件 | 原樣交給擴充功能；每個 op 接受什麼，見擴充功能自己的文件 |
| `timeout_ms` | 1000 到 300000，預設 60000 | op 最多能花多久 |
| `browser_link` | `bl_…` | 連線了多個瀏覽器時要用哪個連結瀏覽器。沒給時，中繼會選分享 `tab` 的那個瀏覽器，否則選唯一已連線的那個 |

回應是 `{ ok: true, result }` 或 `{ ok: false, code, error }`。`screenshot` 會以 `image: { path, width, height, mime, bytes }` 傳回：那是 agent 所在中繼上的一個檔案，保留 14 天，用這個路徑的 Markdown 圖片就能顯示。

- **由你允許。** 持有瀏覽器的中繼上必須開啟 **Agents may use linked browsers**（agent 可使用已連結的瀏覽器），否則是 `REMOTE_RELAY_BROWSER_DISABLED`。一個對話的第一次呼叫會在任何中繼模式下顯示一張卡片給你：**Allow once**（僅允許一次）、**Allow for this session**（在此 session 中一律允許）或 **No**（否）；選 **No** 會得到 `REMOTE_RELAY_BROWSER_DECLINED`。
- **逾時。** 擴充功能從 `args.timeout_ms` 讀取自己的上限（agent 在那裡給了數字時就用它，限制在 1000 到 300000 之間，否則用 `timeout_ms`），並在那之後 10 秒放棄。中繼會比兩者中較長的那個多等 15 秒，配對中繼上的呼叫端多等 20 秒；`open` 至少等 135 秒（跨中繼時 140 秒）。agent 的停止或結束的回合會取消呼叫，回應是 `CANCELLED`。
- **配對中繼的瀏覽器**需要該中繼在這裡已解鎖並有 *Full* 權限，而且它的擁有者在那邊、這個中繼的那一列勾選了 **may use my linked browsers**（可使用我已連結的瀏覽器），否則是 `REMOTE_RELAY_FORBIDDEN`。執行舊版 OAR 的中繼會回應 `REMOTE_RELAY_UNSUPPORTED`。
- **計數。** `list_relays` 會把此中繼的瀏覽器顯示為 `browser: { linked, connected, tabs }`，只有數量，`relay_info` 也一樣。每次呼叫都計入每分鐘 60 次呼叫。
- **分頁事件。** 以 `events: ["browser_tab_shared", "browser_tab_unshared"]` 呼叫 `subscribe`（不需要 `sessions`），會在你分享或停止分享分頁時喚醒 agent（[事件](#events)）。在配對的中繼上，需要該中繼允許使用它的瀏覽器。<kbd>0.9.41 新增</kbd> 它們和 `browser` 一樣遵循 **Agents may use linked browsers**：關閉期間，指名其中任一事件的 `subscribe` 會在任何卡片之前被拒絕，回應 403 `REMOTE_RELAY_BROWSER_DISABLED`，而且什麼都不會儲存。關閉該設定會停止新的分頁事件，並丟棄中繼仍持有的事件（合併、摘要、勿擾時段，或等待配對中繼擷取的），所以再次開啟時一個也不會送來；訂閱會保留。已經寫入在 agent 佇列中等待的事件訊息的事件，仍可能送達。在配對的中繼上，還需要該中繼的設定開啟（沒有它的瀏覽器存取權時是 `REMOTE_RELAY_FORBIDDEN`），在每個事件發生時和每次擷取前檢查；此中繼已經擷取的事件仍可能送達。見 [Browser link](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#events)。

<a id="limits"></a>

## 限制

| 限制 | 值 |
|---|---|
| 每個對話的呼叫次數 | 每分鐘 60 次 |
| 每個對話的寫入動作 | 每分鐘 10 次 |
| 一個對話的 agent 在此中繼上啟動、同時工作的 session | 4 |
| 每次呼叫的等待時間 | 預設 120 秒；最長為中繼的 **Longest wait per tool call**（預設 10 分鐘，2–60 分鐘） |
| 提示長度（`text`） | 100,000 個字元 |
| 每次 `send` 或 `create_session` 的圖片（`images`） | <kbd>0.9.25 新增</kbd> 4 個，每個都是不超過 20 MB 的 PNG、JPEG 或 WebP 檔案 |
| 沒有你的訊息時 agent 之間的提示 | 30 個，之後會詢問你；<kbd>0.9.28 新增</kbd> 可用 **Loop guard** 設定改為 10 到 500，每級 10，或 0 表示永不詢問 |
| 提示可跨越的中繼數 | 2 個，除非你自己解鎖了下一個中繼 |
| `list_sessions` 每頁 | 預設 20，最多 100 |
| `read_session` 訊息數 | 預設 10，最多 50 |
| `read_session` 文字 | 預設 12,000 個字元，最多 50,000 |
| `read_task_output` | 預設 200 行，最多 500 行，以及 32 KB 的文字 |
| 每個對話的訂閱數 | 20 |
| 每個訂閱的 session 數 | 50，或 `all` |
| 連線中斷期間配對中繼保留的事件 | 每個訂閱 500 個，保留 7 天 |
| `browser` 的等待時間（`timeout_ms`） | <kbd>0.9.39 新增</kbd> 預設 60,000 ms，1,000 到 300,000 |
| `browser` 截圖的保留 | <kbd>0.9.39 新增</kbd> 14 天，總共 1 GB |

<a id="errors"></a>

## 錯誤

被拒絕的呼叫會回傳一個 agent 可以據以處理的 `code`。

| 代碼 | 意義 |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | 缺少參數或參數錯誤；`error` 會說明是哪一個 |
| `REMOTE_RELAY_UNKNOWN` | 沒有該名稱的中繼，或名稱符合不只一個 |
| `REMOTE_RELAY_LOCKED` | 配對的中繼在這個對話中尚未解鎖：請提到它 |
| `REMOTE_RELAY_LOCAL_DISABLED` | 此中繼上的 agent session 已關閉 |
| `REMOTE_RELAY_FORBIDDEN` | 中繼的 **Agents may** 等級不允許這個動作 |
| `REMOTE_INBOUND_DISABLED` | 另一個中繼不接受其他中繼 agent 的提示 |
| `AGENT_RIGHT_REQUIRED` | <kbd>0.9.34 新增</kbd> 403：`create_session` 或 `update_session` 指定了一個不存在的 session 群組，而你沒有允許 agent 建立它（[建立群組](#create-group-new)）；或者 <kbd>0.9.35 新增</kbd> `update_project` 或 `update_slice` 需要建立專案、規劃里程碑和切片或關閉里程碑的[權限](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rights)。什麼都沒有建立或變更 |
| `REMOTE_RELAY_APPROVAL_DENIED` | 你在核准卡片上選擇了 **Deny** |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | 需要核准，但呼叫的 session 沒有執行中的回合可以詢問 |
| `REMOTE_RELAY_NESTED_SESSION` | 由 agent 建立的 session 試圖建立 session，<kbd>0.9.16 新增</kbd> 而你沒有為那個 session 允許這麼做 |
| `REMOTE_RELAY_PERMISSION` | <kbd>0.9.16 新增</kbd> 對不是由這個對話啟動的 session 呼叫 `update_session`，而你選擇了 **Deny**（[`update_session`](#update-session)） |
| `REMOTE_RELAY_SESSION_LIMIT` | 這個對話的 agent 啟動的 session 中，已有 4 個在工作 |
| `REMOTE_RELAY_OWN_SESSION` | agent 把動作對準了它自己的對話 |
| `REMOTE_RELAY_HOP_LIMIT` | 提示已跨過兩個中繼，而下一個中繼未經你解鎖 |
| `REMOTE_RELAY_RATE_LIMITED` | 呼叫次數過多；結果會說明何時可以重試 |
| `REMOTE_RELAY_BUSY` | 以 `if_busy: "fail"` 呼叫 `send`，而 session 正在忙碌 |
| `plan_only` | <kbd>0.9.20 新增</kbd> `send` 或 `update_session` 為[僅限計畫](#plan-only)的 session 指定了其他模式。沒有傳送或變更任何東西 |
| `REMOTE_RELAY_NOT_FOUND` | 沒有這個 session、訊息或問題 |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | 供應商未在目標中繼上啟用；<kbd>0.9.18 新增</kbd> 也包括目標拒絕的[計費切換](#send-billing)，原因是那裡未設定 Claude API 或 Claude，或已達到[每月上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#monthly-cap)，此時 `remoteCode` 中帶有該中繼自己的代碼 |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>0.9.16 新增</kbd> `create_session` 指定了目標中繼上沒有的 session 群組，或符合不只一個群組的名稱；`groups` 會列出那裡的群組（[放進群組](#create-group)） |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>0.9.13 新增</kbd> 目標中繼沒有為該供應商列出這個模型；`suggestions` 和 `models` 會說明它提供什麼（[接受哪些模型](#models)） |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>0.9.16 新增</kbd> 這個對話或那個 session 已有 20 個待處理的 ask 提問（[不會卡住的提問](#asks)） |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>0.9.16 新增</kbd> 該 session 已有 20 個觸發到它之中的排程，或該對話已設定 20 個（[排程](#schedule-lifetime)） |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | 對話持有的訂閱已達上限 |
| `REMOTE_RELAY_OFFLINE` | 另一個中繼沒有回應 |
| `REMOTE_RELAY_UNAUTHORIZED` | 另一個中繼拒絕了儲存的 token |
| `REMOTE_RELAY_UNSUPPORTED` | 另一個中繼執行的是缺少這個動作的較舊 OAR |
| `REMOTE_RELAY_HTTP_<status>` | 另一個中繼以這個 HTTP 狀態回應 |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>0.9.39 新增</kbd> 沒有已連線的連結瀏覽器，或指名的那個未連線（[`browser`](#browser)） |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>0.9.39 新增</kbd> **Agents may use linked browsers**（agent 可使用已連結的瀏覽器）已關閉 |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>0.9.39 新增</kbd> 你在瀏覽器卡片上選了 **No**（否） |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>0.9.39 新增</kbd> 有多個瀏覽器都能接這個呼叫；`links` 會列出它們，用 `browser_link` 指定一個 |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>0.9.39 新增</kbd> 瀏覽器沒有及時回應 |
| `NO_TAB`、`TAB_NOT_SHARED`、`DEBUG_MODE_REQUIRED`、… | <kbd>0.9.39 新增</kbd> 瀏覽器擴充功能自己的代碼，原樣傳回 |
| `PIPELINE_CONFLICT` | <kbd>0.9.45 新增</kbd> 管線在 agent 讀取的 `version` 之後被變更過；請重新讀取（[管線](#pipelines)） |
| `PIPELINE_GRANT_REQUIRED` | <kbd>0.9.45 新增</kbd> 呼叫需要對該管線的授權，而你沒有允許；或來自配對的中繼的儲存新增了呼叫 |
| `PIPELINE_UNUSABLE` | <kbd>0.9.45 新增</kbd> 儲存呼叫了此中繼上不存在的管線 key（問題 `call_missing`） |
| `RELAY_STORAGE_HOLD` | <kbd>0.9.46 新增</kbd> 503：中繼處於[儲存保護](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#storage-hold)狀態，不接受任何新內容（`send`、`create_session`、排程、執行、ask、訂閱）；讀取仍可用。等待 `state: resumed` 的 `storage_hold` |
| `TOOL_DISABLED` | <kbd>0.9.46 新增</kbd> 403：呼叫 session 的 `relay_tool` 在它的[工具選擇](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tools)中被關閉 |
| `REMOTE_RELAY_INTERNAL` | 中繼內部發生錯誤 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/reference/agent-tools/remote-relay/">oar.sh/zh-tw/docs/reference/agent-tools/remote-relay/</a> 的副本。在此處所做的變更會被覆寫。</sub>
