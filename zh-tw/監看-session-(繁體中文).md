<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Watching-sessions) · [Deutsch](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

agent 可以監看其他 session，而不必一再回頭查看它們。它先訂閱，接著繼續自己的工作或等待；當被監看的 session 發生事情時，OAR 就會喚醒它：有提問等待回答、某個回合失敗、某個 session 回覆了、某個背景任務結束了。喚醒是一則由 OAR 寫進監看者對話中的簡短訊息。

常見的請求：

- **照看一批 session。**「監看那三個審查 session。有任何一個提問或失敗就叫醒我，全部完成後把回覆整理成摘要。」
- **等待一個耗時的工作。**「在一個 session 裡啟動完整的測試，並監看它。它的背景任務完成時告訴我，失敗的話也說一聲。」
- **留意另一台機器。**「監看 `build-box` 上的每晚部署 session，有錯誤就告訴我。」

這些 session 可以在這個中繼上（需啟用 [agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)），也可以在[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)上。除了 Claude Cloud 和 OpenAI Image 以外，每個供應商都能監看；這兩者的 session 無法訂閱（見[依供應商](#by-provider)）。工具本身，也就是 `relay_tool` 的 `subscribe`，列在參考資料的[監看 session](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#subscribe) 中；本頁說明你會看到什麼、可以控制什麼。

<a id="events"></a>

## 什麼會喚醒監看者

訂閱會指定要監看的 session，或某個中繼的*所有* session（包括之後建立的）。它可以要求在以下情況收到通知：

| 事件 | 白話說明 |
|---|---|
| Question（提問） | 某個被監看的 session 正在等待回答或核准。訊息會附上問題及其選項。<kbd>0.9.16 新增</kbd> 對於[不會卡住的提問](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，訂閱之後也會得知你的回答。 |
| Error（錯誤） | 某個回合失敗、達到了[用量上限](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，或 session 的 agent 處理程序終止了。 |
| Reply（回覆） | 某個 session 完成了一個回合。訊息會附上回覆的開頭。 |
| Task started, finished, failed（任務已開始、已結束、已失敗） | 被監看 session 的某個[背景 agent 或 shell 任務](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)已開始（僅在訂閱有要求時）、已完成或已失敗。以非零值結束的 shell 指令算作失敗。 |
| Stalled（停滯） | 某個 session 仍在工作，卻已沉寂一段時間。 |
| All idle（全部閒置） | 被監看的 session 中已沒有任何東西在執行。 |
| <kbd>0.9.20 新增</kbd> Plan card settled（計畫卡片已處理） | 你用被監看 session 的[計畫卡片](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)上的某個按鈕處理了它，包括 **Stop here**（到此為止）。訊息會寫出卡片、按鈕，以及它排入佇列的訊息。 |
| <kbd>0.9.48 新增</kbd> Session stopped while idle（session 因閒置而停止） | 中繼[停止了一個閒置 session 的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#idle-stop)。只在訂閱要求時。 |
| <kbd>0.9.48 新增</kbd> Bot message（機器人訊息） | 一個已連結的 [Telegram 聊天](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)傳送了文字，或按下了卡片上的按鈕。只在訂閱要求時；不需要指定 session，而且只限此中繼。訊息仍會送到它的 session。 |
| <kbd>0.9.39 新增</kbd> 分頁已分享、分頁不再分享 | 你在[已連結的瀏覽器](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#events)中分享了一個分頁，或某個分頁的分享結束了：已關閉、已暫停、已過期或已中斷連線。只在訂閱要求時；不需要指定 session。在配對的中繼上，只在該中繼允許此中繼使用它的已連結瀏覽器時。 |

<kbd>0.9.13 新增</kbd> 沒有指定事件的訂閱，不會因為某個順利結束的 shell 指令或 monitor 而被喚醒：忙碌的 session 大約每分鐘就會結束一個，而每次喚醒都會讓監看者花掉一個帶著完整上下文的回合。完成的 subagent 和失敗的任務仍會喚醒它。必須追蹤每個指令的 agent，就要要求接收每一次任務結束。先前建立且未指定事件的訂閱會自動改用這個預設；有指定事件的訂閱則保留原本的事件。

已處理的計畫卡片也屬於預設。以先前的預設建立的訂閱也會收到它。它的那一行例如：

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

按下 **Stop here** 之後，這一行的結尾會是 `nothing queued)`，而不是寫出某則訊息。

確切的事件名稱，以及訂閱可用的選項（回覆與任務結果必須符合的正規表示式、觸發一次後即結束、判定為 *stalled* 之前的沉寂時間），都在[參考資料](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#events)中。

監看者自己的對話永遠不會被監看，所以它自己的回合不會喚醒它。

> [!NOTE]
> **訂閱只負責通知**
>
> 它不會核准任何事，也不會回答任何事。被監看 session 的提問會一直保持未回答，直到你或獲准回答它的 agent 回答為止，和以前完全一樣。被監看 session 中的核准卡片只能由你回答；事件中也會這樣註明。

<a id="approval"></a>

## 核准卡片

某個對話中的 agent 第一次訂閱某個中繼的 session 時，必須先問你。該對話中會出現一張[核准卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approvals)：

```text
This agent wants to watch “Review: server/” (3f9c…), “Review: web/” (a12b…) and be woken by their events.

Events: question_asked, error, turn_end, subagent_finished, task_failed, stalled, all_idle, board_settled
```

| 你的選擇 | 結果 |
|---|---|
| **Allow**（允許） | 建立訂閱。這個對話之後對同一個中繼的 session 所做的訂閱，不需要再出現新的卡片。 |
| **Deny**（拒絕） | 拒絕訂閱。agent 會收到通知，並在沒有這個訂閱的情況下繼續。 |

特殊情況：

- **所有 session。** 對 `all` 的訂閱一定會完整寫出：「ALL sessions of this relay, including ones created later」（此中繼的所有 session，包括之後建立的）。<kbd>0.9.16 新增</kbd> 當它[排除部分 session](#fewer-wakeups) 時，還會加上「except N it leaves out」（不含其排除的 N 個）。如果第一張卡片不是針對 `all`，之後對 `all` 的訂閱會再問一次。如果是，Allow 就涵蓋之後的每個訂閱，包括 `all`。
- **配對的中繼。** 卡片會寫出中繼的名稱。每個中繼各自詢問，另一個中繼上則不會詢問任何事。
- **接手。** 取代另一個監看者的 agent，可以接手舊監看者的所有訂閱。這一定會詢問，不論你之前允許過多少張卡片。卡片會說明有多少訂閱要移轉、來自哪個 session；舊 session 不再收到這些訂閱的事件，訂閱則保留原本的設定。你的 Allow 也同時算作對相關中繼上訂閱的核准；若其中某個訂閱監看所有 session，`all` 也包括在內。

<kbd>0.9.16 新增</kbd> 卡片也會寫出訂閱的選項：*once*（僅一次）、*heartbeat every N min*（每 N 分鐘心跳）、*digest every N min*（每 N 分鐘彙整），以及附時區的 *quiet HH:MM–HH:MM*（勿擾 HH:MM–HH:MM）。

卡片在每種[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)中都會出現：它不受 *ask*、*plan* 或 *agent* 影響。核准屬於該對話，中繼重新啟動後仍會保留。

<a id="see"></a>

## 你會看到什麼

<a id="chip"></a>

### 小標籤與其清單

當對話有訂閱時，它的標題列會顯示 **watching N sessions**（正在監看 N 個 session），計算它所監看的每個不同 session。如果有訂閱監看所有 session，則顯示 **watching all sessions**（正在監看所有 session）；若對話也依名稱列出了 session，後面還會接著 **(+N listed)**（+N 個已列出）。<kbd>0.9.16 新增</kbd> 旁邊的小提示會顯示訂閱的選項，**digest N min**（摘要 N 分鐘）或 **quiet HH:MM–HH:MM**，最多兩個。點選小標籤即可開啟清單：每個訂閱一列，列出 session（或中繼）、事件，以及它是 *once* 還是有心跳，<kbd>0.9.16 新增</kbd> 有摘要、勿擾時段，或排除了 session，顯示為 *N left out*（已排除 N 個）。**Unsubscribe**（取消訂閱）會立即結束該訂閱，不會詢問 agent。

<a id="badge"></a>

### watched 徽章

被其他對話依名稱監看的 session，會在它的標題列中帶有 **watched**（監看）徽章。將游標移到徽章上即可看到是誰在監看；配對中繼上的 agent 會顯示為它的 session 和中繼。<kbd>0.9.21 新增</kbd> 在 [session 清單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#info)中，它那一列有個 **ⓘ**，其選單寫著 *Watched by …*（被 … 監看）；0.9.21 之前，該列帶有這個徽章。對*所有* session 的訂閱不會在 session 清單中加上任何東西，只會在每個 session 的標題列加上徽章。你在配對中繼上的訂閱，不會在你這一端加上徽章。<kbd>0.9.16 新增</kbd> 被「監看所有 session」的訂閱排除在外的 session，不會因為該訂閱而顯示徽章。

<a id="rows"></a>

### 事件列

在監看者的對話紀錄中，事件是一個標記為 **relay event**（中繼事件）的精簡列，絕不會是你的訊息。它會摺疊成一行，例如：

```text
relay event   3 events · question, reply
```

展開它即可閱讀各行，例如：

```text
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
```

含有提問或錯誤的列會保持展開。收集了因每小時上限而暫緩之事件的列，以 **Digest**（摘要）開頭；<kbd>0.9.16 新增</kbd> 由訂閱的摘要收集的列也一樣，而在勿擾時段暫緩的列則以 **After quiet hours**（勿擾時段後）開頭。標記為 **replayed**（已重播）的列，包含配對中繼在連線中斷期間保留下來的事件。

這一列背後是一則訊息，第一行說明它是自動產生的、不是你發的，而且它不核准任何事。agent 也會讀到這一行。

<a id="delivery"></a>

### 監看者忙碌時

- **閒置時。** 訊息會開始一個新回合。
- **回合進行到一半時。** 在 Claude、DeepSeek，以及 GitHub Copilot 和 OpenAI 上，訊息會被導正進執行中的回合。在其他供應商上，它會等待並成為下一個回合。訊息仍在等待時抵達的事件會併入其中，所以忙碌的監看者只會收到一則後續訊息，而不是每個事件一則。

<a id="pacing"></a>

## 頻率控制

每次喚醒都會讓監看者花掉一個回合，所以 OAR 會限制喚醒次數。

- **合併。** 30 秒內的事件會合併成一則訊息送達。
- **每小時上限。** 過去一小時內喚醒達 20 次後，其餘的事件會暫緩，每 10 分鐘以摘要送出一次。一旦過去一小時內的喚醒少於 20 次，30 秒合併一次的喚醒就會恢復。
- **絕不暫緩。** 提問、<kbd>0.9.16 新增</kbd> 你對 ask 提問的回答，以及錯誤，一律立即送達，即使超過上限也一樣。它們仍會計入上限。
- **停滯。** 當回合或背景任務仍在執行，而 session 已沉寂 15 分鐘（或訂閱選定的時間）時，就算作停滯。每段沉寂期只回報一次。正在等待回答的 session 不算停滯：它的提問已經回報過了。
- **心跳。** 如果 agent 要求了心跳，那麼在被監看的回合或任務執行期間，它會依該間隔收到訊息；一切閒置時則不會收到。心跳讓監看者知道監看仍正常運作。心跳不會為了摘要而暫緩，也不計入上限。

同樣的數字也列在參考資料的[事件如何送達](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#delivery)中。

<a id="fewer-wakeups"></a>

### 減少喚醒 <kbd>0.9.16 新增</kbd>

agent 可以針對每個訂閱要求減少喚醒。提問和錯誤仍會立即送達；其他一切都會等待。

| 選項 | 作用 |
|---|---|
| **摘要**（`digest_minutes`，1 到 1440） | 訂閱的事件每 N 分鐘合併成一則訊息送達，下一則最早在上一則的 N 分鐘之後。 |
| **勿擾時段**（`quiet_hours`，例如 `{"from":"23:00","to":"06:00","tz":"Europe/Berlin"}`） | 某個時區中的每日時間窗，可以跨過午夜，並會跟著日光節約時間的調整而改變。時間窗內發生的事會在時間窗結束時合併成一則訊息送達，並標示為在勿擾時段中暫緩。時間窗內不會送出心跳。 |
| **排除 session**（`exclude`，最多 50 個 session id） | 對所有 session 的訂閱會忽略這些 session，「已沒有任何東西在執行」的判定和心跳也一樣。 |

在時鐘撥回、結束時間出現兩次的那一夜，時間窗會在第一次到達結束時間時結束，在重複的那一小時內也不會再次進入；在時鐘撥快、跳過結束時間的那一夜，時間窗會在時鐘跳躍的那一刻結束。有一項限制：開始時間落在重複的那一小時內時，時間窗會在第一次經過時開始，而在第二次經過時，開始時間之前的那幾分鐘會被算作時間窗之外。

**不重複喚醒。** 當監看者自己對某個 session 下提示並等待完成的回覆（透過 `send`、`create_session` 或之後的 `wait`）時，那個回合的回覆不會再喚醒它第二次。該回合的錯誤和提問仍會喚醒它。<kbd>0.9.28 新增</kbd> 它沒有等待的提示，會以[遲來的回覆](#late-replies)帶回回覆，而不是 `turn_end`。在 0.9.28 之前，這樣的提示會用該回合的 `turn_end` 喚醒監看者。

暫緩的事件在中繼重新啟動後仍會保留，每小時上限也仍然疊加適用。agent 可以用 [`list_subscriptions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#list-subscriptions) 查看每個訂閱暫緩了多少事件，以及它們何時到期送出。詳細說明在參考資料的[減少喚醒](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#subscribe-options)中。

<a id="lifetime"></a>

## 訂閱的有效期間

訂閱會在以下情況結束：

- agent 或你取消訂閱；
- 監看者的對話被封存或刪除；
- 某個被監看的 session 被封存或刪除。列出多個 session 的訂閱會保留其他 session，直到最後一個也被封存或刪除時才結束；
- 它是 *once* 訂閱且已觸發（若有正規表示式，則在第一次符合時）；
- 對於配對的中繼，配對被移除：該中繼上的訂閱會立即結束。

訂閱與尚未送達的事件在中繼重新啟動後仍會保留。

一個對話同時最多可以有 20 個訂閱。

<a id="paired"></a>

## 配對中繼上的 session

監看配對中繼上的 session，所需條件和在那裡進行任何 `relay_tool` 呼叫相同：

- 該中繼已在對話中[解鎖](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#locked)；
- 它對此中繼的 **Agents may**（agent 可以）等級至少為讀取（[配對的中繼允許什麼](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents-may)）；
- 另一個中繼接受其他中繼的 agent，也就是 **Accept prompts from other relays' agents**（接受其他中繼 agent 的提示）。

卡片會在這裡詢問，如上所述。配對只需要存在於其中一個方向。你的中繼每隔幾秒就會從另一個中繼取得事件，而這些事件的行以另一個中繼的名稱開頭：

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

如果另一個中繼一分鐘沒有回應，連線就算作中斷。另一個中繼會保留這段期間發生的事：每個訂閱最多 500 個事件，最長 7 天。當它再次回應時，一個標記為 **replayed** 的列會把這些事件帶進來，提問和錯誤優先，位於 `link_lost` 與 `link_restored` 兩行之間。如果發生的事超過它能保留的數量，最後一行會說明捨棄了多少個。7 天內都沒有人取得的訂閱，會在那一端結束。<kbd>0.9.16 新增</kbd> 重播的事件和其他事件一樣，遵守訂閱的摘要與勿擾時段設定；此時最後一行會說明其中有多少個會稍後送達。

<kbd>0.9.16 新增</kbd> 對配對中繼的訂閱，其摘要與勿擾時段在這一端（監看者所在的地方）套用；另一個中繼會得知哪些 session 被排除。執行較舊版 OAR 的配對中繼不認識 `exclude`：你的中繼仍會捨棄那些 session 的事件，但那個中繼在判定「已沒有任何東西在執行」、判定停滯，以及心跳的清單中，仍會把它們算進去。

執行較舊版 OAR 的配對中繼會回應說它需要更新。

<a id="late-replies"></a>

## 遲來的回覆 <kbd>0.9.28 新增</kbd>

agent 不一定會等它下提示的 session：它可能以 `wait_seconds: 0` 傳送，或在回覆出現之前就等到時間用完。回覆並不會遺失。agent 所在的中繼會自行去找它，並以中繼事件 `late_reply` 的形式送進 agent 的對話，就像被監看 session 的事件一樣：agent 閒置時成為新的回合，供應商允許時導正進執行中的回合，否則成為下一個回合。不需要訂閱。

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **回覆內容**就是 `wait` 原本會傳回的那一則，最多 8,000 個字元。如果那邊的回合被停止或失敗，第一行會改為說明這件事，而不是「its reply follows」。
- **確認性回覆不會喚醒任何人。** 只表示收到的簡短回覆，例如 `[ack] …` 或「Received.」，會以一行附在 agent 的下一則中繼事件訊息中送達，不會喚醒任何人。
- **只有一跳。** 遲來的回覆不是提示：agent 對它的回答不會送到任何地方，它所啟動的回合也不會通知任何監看者。要回答另一個 session，agent 得再傳送一次，而這和任何提示一樣，會計入[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard)。
- **多快送達。** 來自此中繼上的 session 時，那個回合一結束就會送達。來自配對中繼時，在提示還新的時候 15 秒內送達，之後頻率逐漸降低，最長持續 7 天。另一個中繼可以執行任何版本。
- **沒有對象可送。** 當 agent 的對話已被封存或刪除時，此中繼上做出回覆的 session 會被告知一次，說它的回覆沒有送到任何人。被壓縮的對話會把它的遲來回覆交給新的對話。

確切的規則和時間在[參考資料](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#late-replies)中。

<a id="by-provider"></a>

## 依供應商

哪些 session 可以被監看與供應商無關：中繼的任何 session 都可以。不同的是負責監看的那個 session。

| 監看方 session 的供應商 | 能否訂閱 | 回合執行期間的事件 |
|---|---|---|
| Claude | 是 | 導正進執行中的回合 |
| DeepSeek <kbd>0.9.17 新增</kbd> | 是 | 導正進執行中的回合 |
| GitHub Copilot、OpenAI | 是 | 導正進執行中的回合 |
| Cursor | 是 | 成為下一個回合 |
| Grok | 是 | 成為下一個回合 |
| Claude Cloud | 否：它沒有 `relay_tool` | |
| OpenAI Image | 否：它呼叫 Images API，不執行任何 agent | |

哪些供應商會拿到 `relay_tool`，請見 [Agent 工具](https://github.com/oar-sh/oar/wiki/Agent-%E5%B7%A5%E5%85%B7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#by-provider)。

> [!NOTE]
> **在更新之前啟動的 session**
>
> session worker 會在啟動時建立它的工具。若對話的 agent 在你更新到 0.9.10 時就已在執行，它在重新啟動之前都沒有 `subscribe`：對閒置的 session 使用 [**Kill session**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#kill)（強制結束 session）就夠了。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/agents-together/watching-sessions/">oar.sh/zh-tw/docs/agents-together/watching-sessions/</a> 的副本。在此處所做的變更會被覆寫。</sub>
