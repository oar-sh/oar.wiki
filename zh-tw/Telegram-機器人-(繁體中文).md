<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Telegram-bots) · [Deutsch](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

你自己的 Telegram 機器人會把你的 session 連接到 Telegram 中的一個聊天。你的 session 會把回覆、提問卡片和錯誤傳送到那裡，你在那個聊天中寫的內容會送到某個 session。中繼自己和 Telegram 通訊，使用長輪詢，或依機器人使用 webhook。機器人位於 **⚙️ Settings → Bots**（設定 → 機器人）。

[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的 Web 推播維持不變，Telegram 的故障也絕不會耽擱它。

<a id="add"></a>

## 新增機器人

1. 在 Telegram 中用 @BotFather 建立一個機器人，並複製它的權杖。BotFather 會以 `<digits>:<secret>` 的形式提供權杖。
2. 開啟 **⚙️ Settings → Bots**，把權杖貼到 **Bot token**（機器人權杖）中，這是唯一必填的欄位。<kbd>0.9.43 新增</kbd> 它下方的 **Name (optional)**（名稱，選填）可以設定你自己的名稱；保持空白時，機器人會使用它在 Telegram 中的名稱，也就是在 BotFather 中設定的名稱，否則使用它的使用者名稱。在 0.9.43 之前，表單會先要求填寫名稱。
3. 按 **Add bot**（新增機器人）。欄位會立即清空。中繼會向 Telegram 檢查權杖，並把它存放在自己的機密檔案 `relay-secrets.json` 中該機器人名下。它不會再顯示出來。

<a id="link"></a>

## 連結你的聊天

**Make a start code**（產生啟動碼）會產生一個只能使用一次、10 分鐘內有效的代碼，以及它的 `t.me` 連結。在裝有 Telegram 的手機上開啟連結並按「Start」，或傳送 `/start CODE` 給機器人。那個聊天就會被連結，其他所有聊天都會被忽略。

已連結的機器人會改為顯示 **Unlink chat**（解除聊天連結）。要連結另一個聊天，請先解除連結。

<a id="polling"></a>

## 輪詢及其狀態

每個機器人都會顯示它是否在輪詢 Telegram，例如在 **Add bot**、**Restart polling**（重新開始輪詢）或 **Replace token**（替換權杖）之後會立即顯示 "Running: listening to Telegram."。如果第一輪失敗，它會改為顯示已停止或正在重試。

已停止的輪詢會說明原因和開始時間：另一個輪詢端或 webhook 正在使用這個機器人，或者 Telegram 拒絕了它的權杖。**Restart polling** 會重新開始輪詢。

<a id="notices"></a>

## 機器人傳送什麼

- **連結到機器人的 session** 會把每個回合的最終回覆、它的提問卡片和它的錯誤傳送到機器人的聊天中。設為 **Agent decides**（由 agent 決定）的連結 <kbd>0.9.47 新增</kbd> 傳送得較少；請參閱[連結模式](#link-mode)。
- **其他 session** 依照機器人在 **Send to Telegram**（傳送到 Telegram）下的開關傳送：

| 開關 | 預設 | 傳送什麼 |
|---|---|---|
| **Forward urgent cards**（轉發緊急卡片） | 開 | agent 標為緊急的問題。 |
| **Forward all ask cards**（轉發所有提問卡片） | 關 | agent 向你提出的每一個問題。 |
| **Forward errors**（轉發錯誤） | 關 | 失敗的回合和已停止的 worker。 |
| **Skip while the app is open**（App 開啟時略過） | 關 | OAR 在瀏覽器中開啟時不傳送任何內容。 |

卡片在 Telegram 中的樣子：

- **agent 的 `relay_tool` 提問卡片**附有它的文字，每個選項一個按鈕。
- **agent 自己的問題**附有它的文字，以及請在 OAR 中回答的提示。
- **核准、安全檢查、工具權限以及其他所有卡片**不附按鈕，也不附它們的文字，只有一則提示，請你開啟 OAR 來回答。

訊息依 Telegram 的 4096 個字元拆分。<kbd>0.9.47 新增</kbd> 最終回覆、錯誤和 `notify` 文字會把它們的 Markdown 保留為 Telegram 格式：粗體、斜體、刪除線、程式碼、程式碼區塊、連結和引用。標題會變成一行粗體，表格則每列一行純文字。Telegram 拒絕的片段會以純文字重新傳送，連結寫成 *label (url)*。卡片文字和按鈕保持原樣。

<kbd>0.9.47 新增</kbd> **在 OAR 中關閉的卡片**會更新它的 Telegram 訊息一次：當你在 OAR 中回答或關閉它，或它的 agent 撤回它時，會加上 *Answered in OAR: …*、*Dismissed in OAR* 或 *Withdrawn by the agent* 這一行，按鈕也會移除。只有機器人已連結聊天中的訊息會被編輯。

<a id="link-mode"></a>

### 連結模式 <kbd>0.9.47 新增</kbd>

session 與機器人的每個連結都有一個模式。**Every reply**（每則回覆）是每個連結一開始的模式，傳送方式如上。**Agent decides** 傳送：

- 你從 Telegram 開始的回合，或有 Telegram 訊息引導進去的回合，其最終回覆和錯誤；
- 緊急卡片一律傳送，即使 **Forward urgent cards** 已關閉；
- 其他提問卡片和錯誤依照機器人的 **Send to Telegram** 開關；
- agent 自己用 [`notify`](#notify) 傳送的內容。

在 Settings → **Bots** 中機器人卡片的 **Linked sessions**（已連結的 session）下切換它，或在 session 的列選單中切換：**Let the agent decide for bot**（讓 agent 為機器人決定）和 **Send every reply to bot**（把每則回覆傳送到機器人）。只有你能變更它；agent 不能。

<a id="notify"></a>

### Agent 寫訊息到 Telegram <kbd>0.9.47 新增</kbd>

在有機器人連結到聊天的中繼上，agent 擁有 `relay_tool` `notify`，在任一連結模式下皆是：

- `{text}` 透過連結到 agent 自己 session 的機器人傳送一則訊息，開頭是 session 的標題；`urgency: "now"` 時前面會加上 *Urgent ·*。在 Telegram 中對它的回覆會以提示詞的形式回到那個 session。
- `{forward_reply: true}` 會在正在執行的回合結束時傳送它的最終回覆，只傳一次。

每個 session 一小時內最多 10 則文字；傳送失敗的不計入。拒絕：`NO_BOT_LINKED`、`SESSION_ARCHIVED`、`NO_RUNNING_TURN`、`NOTIFY_RATE_LIMITED`、`BOT_SEND_FAILED`。沒有機器人連結到聊天時，agent 看不到 `notify`。worker 在機器人連結之前就已啟動的 session，會從它下次啟動時看到它。何時使用它由你告訴你的 agent，例如寫在你自己的指示中。

<a id="sessions"></a>

## Session 和機器人

session 的[列選單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#menu)可用右鍵或在手機上長按開啟，其中有 **Link to bot**（連結到機器人），接著是 **Make default for bot**（設為機器人的預設 session）和 **Unlink from bot**（解除與機器人的連結），並顯示哪個 session 是機器人的預設 session。有多個機器人時，它只有一個項目 **Telegram bots…**（Telegram 機器人…），列出每個機器人以及它對該 session 的角色。只要中繼有機器人，標題列的 [**︙** 選單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#menu)中也有針對目前開啟的 session 的 **Telegram bots…**。

- **預設 session。** 機器人的第一個 session 就是它的預設 session。預設 session 被解除連結時，由剩下的最早的 session 接替，使用中的 session 優先於已封存的 session。
- **壓縮後的 session** <kbd>0.9.43 新增</kbd> 會保留它的機器人：它的連結，以及它作為機器人預設 session 的位置，都會移到新的 session。在 0.9.43 之前，已封存的舊 session 會保留它們，機器人就不再傳送任何內容。
- **已封存的 session** 不會被提供用於連結或作為預設 session，並保留它已有的連結。在它封存期間，與它連結的機器人會略過它：不傳送通知，傳給它的訊息會收到一則說明它已封存的簡短回覆，且不會排入任何內容。選單會顯示 *skipped while archived*。取消封存後它會恢復運作。它已有的連結可以解除。其他機器人照常傳送通知。

<a id="chat"></a>

## 你在聊天中寫的內容

- 已連結聊天中的**一則訊息**是給機器人預設 session 的提示詞。
- **對機器人某則訊息的回覆**是給那則訊息所屬 session 的提示詞；回覆提問卡片的訊息時，它是對該卡片的文字回答。
- 提示詞的進入方式和 agent 傳送的一樣，並會引導正在執行的回合。失敗會在聊天中告知。
- <kbd>0.9.47 新增</kbd> 當一則一般訊息送到預設 session，而最後寫訊息的是另一個已連結的 session 時，機器人會回覆一行，說明預設 session 是哪個，以及如何聯絡另一個 session：回覆它的訊息，或使用 `/use`。
- **按下按鈕**會回答仍在開啟狀態的 `relay_tool` 提問卡片。其他所有卡片維持開啟，按下按鈕會提示你在 OAR 中回答。
- 只接受文字訊息。

| 指令 | 作用 |
|---|---|
| `/sessions` | 列出已連結的 session。 |
| `/use` | 用編號或名稱選擇預設 session。 |
| `/status` | 說明預設 session 正在做什麼。 |
| `/help` | 列出指令。 |

已封存的 session 會收到一則簡短的「archived」回覆，且不會排入任何內容：傳給已封存預設 session 的一般訊息、對它的訊息的回覆，或依編號或只符合它的名稱對它使用 `/use`。名稱符合的使用中 session 優先。`/sessions` 和 `/status` 會標示它。

<a id="webhook"></a>

## Webhook 模式

**Switch to webhook**（切換到 webhook）讓 Telegram 把機器人的更新傳送到中繼的公開 https 位址，而不是被輪詢。**Switch to polling**（切換到輪詢）會在 Telegram 端移除 webhook 並重新開始輪詢。機器人絕不會同時輪詢和接收 webhook。

- **它需要中繼的公開 https 位址**：在 **Settings → Remote relays**（設定 → 遠端中繼）中設定的位址，或透過 https 開啟的 OAR。
- **路由** `POST /api/telegram/:botId/webhook` 是公開的。它只為處於 webhook 模式、且密鑰標頭相符的機器人接受更新，以固定時間對照一個雜湊值檢查；密鑰本身不儲存在任何地方。其他一切，包括處於輪詢模式的機器人，都會收到同樣的空 401，因此在輪詢模式下這個路由不接受任何內容。請參閱[哪些需要 token](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#table)。
- **Telegram 投遞了兩次的更新**只處理一次。
- 在 webhook 模式下**換上新權杖**會移除 webhook 並重新開始輪詢。

<a id="manage"></a>

## 替換權杖、移除機器人

- **Replace token** 會在你於 BotFather 中撤銷權杖之後接受機器人的新權杖，並維持聊天的連結。其他機器人的權杖會被拒絕。
- **Remove bot**（移除機器人）會刪除機器人、它的權杖和它的連結。

退回 0.9.41 可能會遺失機器人的權杖；請參閱[退回 0.9.41](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#downgrade-0-9-41)。

<a id="routes"></a>

## 路由

| 路由 | 作用 |
|---|---|
| `GET /api/bots` | 列出機器人，每個都附有它的 session，以及每個 session 是否已封存。 |
| `PATCH /api/bots/:id` | 變更機器人的設定。 |
| `POST /api/bots/:id/token` | 替換機器人的權杖。 |
| `POST /api/bots/:id/mode` | 在輪詢和 webhook 之間切換機器人。 |
| `POST` 和 `DELETE /api/bots/:id/sessions/:conversationId` | 把 session 連結到機器人，或解除連結。 |
| `POST /api/bots/:id/sessions/:conversationId/default` | 把 session 設為機器人的預設 session。 |
| `POST /api/bots/:id/sessions/:conversationId/mode` | <kbd>0.9.47 新增</kbd> 設定連結的模式，`all` 或 `agent`。 |
| `POST /api/telegram/:botId/webhook` | webhook 模式下 Telegram 的更新。唯一不需要 token 的路由。 |

除了最後一個以外，其餘都是擁有者路由。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/devices/telegram-bots/">oar.sh/zh-tw/docs/devices/telegram-bots/</a> 的副本。在此處所做的變更會被覆寫。</sub>
