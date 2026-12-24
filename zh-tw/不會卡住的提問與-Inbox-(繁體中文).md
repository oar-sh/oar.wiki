<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

agent 自己的提問工具（`ask_user`，或[提問卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）會讓它停下工作，直到你回答為止。改用 `relay_tool` 工具的 [`ask`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#ask) 時，agent 會向你提問，同時繼續處理不依賴答案的工作。這個問題會以卡片形式顯示在它的 session 和 [Inbox](#inbox) 中，但 session 不會等待。<kbd>0.9.22 新增</kbd> 在 session 中，這張卡片位於標題列的 [📓 清單](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notebook)裡，提問的那個回合會為它顯示一行 **📓 Question for you**（給你的提問）。

<a id="card"></a>

## ask 提問的樣子

ask 提問包含：

- 問題本身，最多 500 個字元；
- 最多八個選項，以按鈕顯示；
- agent 的建議：其中一個選項（會加上標記），或獨立的一行：**Recommended: …**（建議：…）；
- 詳細說明，預設摺疊，最多 2000 個字元；
- 緊急程度：`now` 會同時傳送[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)給你，`normal`（預設）則不會。

你隨時可以自己輸入答案，而不選擇選項，或是 **Dismiss**（關閉）這個問題。ask 提問顯示的所有內容都由 agent 撰寫，可能來自另一個中繼：OAR 一律以純文字顯示，絕不會呈現為格式或連結。

<a id="answer"></a>

## Agent 如何取得你的回答

`ask` 會立即回傳問題的 id。當你回答或關閉它時，agent 會立刻收到通知，形式是名為 `question_answered` 的[中繼事件](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：內容包括你的回答、你選的選項或你已關閉它，以及你回答時所在的中繼。agent 不需要訂閱就能收到。

這個事件和所有中繼事件一樣是自動產生的，不會核准其他任何事。它帶的答案是你對那一個問題的回覆，但在[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard)計算 agent 於你發言前彼此可傳送多少提示時，它絕不會被當作你傳送的訊息。回答 ask 提問並不會讓 agent 在沒有你的情況下繼續更久。

**只有你能回答 ask 提問。** 任何 agent 都不行，用 `answer_question` 也不行。你可以在它的 session 或此中繼的 Inbox 中回答。<kbd>0.9.27 新增</kbd> 配對中繼上的 ask 提問要在那個中繼上、登入那裡之後回答；與它配對之中繼的 Inbox 會以 **Open there**（在該處開啟）顯示它（見 [Inbox](#inbox)）。<kbd>0.9.44 新增</kbd> 當那個中繼允許你的中繼回答它時，你也可以在你的 Inbox 中回答；見[已配對中繼的卡片](#paired-answers)。

ask 提問不會過期：它會一直保留，直到你回答或關閉它、agent 收回它，或它的 session 被刪除。<kbd>0.9.44 新增</kbd> 封存 session 會保留它，除非你撤回它；見[已封存 session 的卡片](#archived)。一個對話最多可以有 20 個待處理的 ask 提問，一個 session 最多可以有 20 個在等你回答。

<a id="behalf"></a>

## 代其他 session 提問

主導的 agent 可以代它協作的 session 向你提問，例如它啟動的實作者：

- 在此中繼上，需啟用 [agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)；
- 在[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)上，該中繼的 **Agents may**（agent 可以）等級必須至少為 **Read and prompt**（讀取並傳送提示）。

就像對那個 session 下提示一樣，當主導 agent 在 *ask* 或 *plan* [中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)中執行時，需要先取得你的 **Allow**（允許）。卡片接著會顯示在那個 session 中，而那個 session 和主導 agent 都會收到答案。關於配對中繼上某個 session 的 ask 提問，會保存在該 session 所在的那個中繼上；在 ask 提問未結束期間，此中繼每隔幾秒就會去那裡檢查是否已有答案。

agent 針對自己的 session 提出的 ask 提問，不需要任何設定，也不需要提及。

<a id="stubs"></a>

## 計畫草稿 <kbd>0.9.40 新增</kbd>

有規劃里程碑和切片權限的 agent，可以把自己的 ask 歸檔為此中繼上某個[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的計畫草稿。提問照常顯示為卡片，同時成為專案第一個已擱置里程碑中的一個已規劃切片：提問是它的標題，詳細內容是它的備註。

- **它的 key** 是 `ps-NNNN`，也就是中繼的下一個草稿編號：中繼的所有專案共用一個計數器，編號排在它持有的每個帶編號的 `ps-` key（`ps-0001`）之後。如果之前在 OAR 之外分配過編號，專案的草稿編號下限（`stubFloor`，預設為 0）會保存其中最後一個，下一個草稿的編號就排在它之後。只有你能設定它，方法是 `PATCH /api/projects/:id`；頁面上沒有它的欄位。
- **你對卡片的回答**，或你關閉了卡片，會寫入這個切片。
- <kbd>0.9.41 新增</kbd> **草稿所屬的專案已封存或正在搬移時**，回答會被拒絕，卡片保持開啟：一則提示會說明原因，`PROJECT_ARCHIVED`（取消封存專案後再回答，或關閉卡片）或 `PROJECT_MOVING`（稍後再試）。在配對中繼的 Inbox 中也是如此。關閉卡片一律會成功；在這樣的專案上，切片之後不會留下相關紀錄。0.9.41 之前，卡片會關閉，回答卻從未送達切片。
- **沒有已擱置里程碑的專案**會拒絕它，也不會提問：請先擱置一個。

<a id="inbox"></a>

## Inbox

側邊欄頂端、**📋 Status**（狀態）旁邊的 **📥 Inbox**（收件匣）會顯示有多少問題在等你，並在一個清單中開啟所有問題，取代對話紀錄的位置。<kbd>0.9.22 新增</kbd> 有緊急的提問在等待時，也就是緊急程度為 `now` 的提問，徽章會變成紅色，並顯示緊急提問的數量；清單標題會像 **Inbox · 1 urgent · 4 waiting**（收件匣 · 1 個緊急 · 4 個等待中）。這個清單：

- 包含 ask 提問，以及 session 正在等待的卡片：提問卡片 **Question · the session waits**（提問 · session 正在等待）和核准卡片 **Approval · the session waits**（核准 · session 正在等待）；
- <kbd>0.9.20 新增</kbd> 包含計畫卡片 **Plan · ready for review**（計畫 · 已就緒，待審閱），見 [Inbox 中的計畫卡片](#plan-cards)；
- <kbd>0.9.28 新增</kbd> 包含迴圈保護暫緩的排程的卡片，這是設定該排程的對話中的一則緊急提問，見[被暫緩的排程](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard-schedule)；
- 涵蓋此中繼和每個有回應的配對中繼。沒有回應的中繼會顯示為 **Not reachable**（無法連線）；
- <kbd>0.9.22 新增</kbd> 包含 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#safety-check)（安全檢查），顯示為 **Question · the session waits**，附有一行 **Safety check**，而且只有 **Allow once**（僅允許一次）和 **Deny**（拒絕）兩個按鈕；
- <kbd>0.9.36 新增</kbd> 包含此中繼上[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的卡片：附有 **Confirm**（確認）和 **Discard**（捨棄）的匯入卡片；搬移到這裡的專案，顯示為 **Move · waits on you**（搬移 · 等你處理），附有 **Accept**（接受）和 **Refuse**（拒絕）；以及 agent 提議的規則，顯示為 **Rule · waits on you**（規則 · 等你處理），附有 **Add**（新增）、**Edit and add**（編輯後新增）和 **Dismiss**（關閉）；
- <kbd>0.9.44 新增</kbd> 開啟 **Show cards from archived sessions**（顯示已封存 session 的卡片）時，包含已封存 session 的卡片，見[已封存 session 的卡片](#archived)；
- 依中繼分組，最新的在前，每一項都附有它的 session（點連結即可開啟）、經過時間和所屬中繼。<kbd>0.9.32 新增</kbd> 在同一個中繼內，項目會依其 session 的[群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)分開，見[篩選、群組與摺疊](#filters)。<kbd>0.9.22 新增</kbd> 對於此中繼上的提問，這個連結會開啟該 session，並讓 [📓 清單](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notebook)停在這個提問上；
- 可用 **All**（全部）、**Mine**（我的）和 **Agents**（agent）篩選：**Mine** 是你啟動的 session，**Agents** 是由 agent 啟動的 session，<kbd>0.9.32 新增</kbd> 旁邊還有 **Unanswered**（未回答）、**This relay**（此中繼）和 **Groups ▾**（群組）；
- 把過去一天內你回答或關閉的項目，列在 **Answered in the last day**（過去一天內已回答）下。

**哪些項目在哪裡回答：**

| 項目 | 在 Inbox 中 |
|---|---|
| 此中繼上的 ask 提問 | 選擇選項、輸入答案，或 **Dismiss** |
| 此中繼上某個 session 正在等待的卡片 | 在這裡回答，就跟在它的 session 中一樣；有多個欄位或可多選的卡片會顯示 **Open the session to answer**（開啟 session 以回答） |
| 配對中繼上允許此中繼回答的 ask 提問、提問卡片、計畫卡片、專案搬移或核准卡片 | <kbd>0.9.44 新增</kbd> 卡片自己的按鈕，旁邊附有 **Open there**；見[已配對中繼的卡片](#paired-answers) |
| 配對中繼上的 Safety check、那裡有多個欄位或可多選的卡片，以及不允許此中繼回答或執行較舊 OAR 之配對中繼上的每一張卡片 | <kbd>0.9.27 新增</kbd> 以唯讀方式顯示，附上問題和它的詳細資料，以及 **Open there**，它會在那個中繼的網頁介面中開啟該 session。只能在那個中繼上、由登入那裡的你回答。那個中繼執行 0.9.27 或更新版本時，ask 提問、一般提問卡片或核准也會有選項按鈕，核准的按鈕則是 **Answer there**（在該處回答）；見[在彈出視窗中回答](#popup) |
| 此中繼上的計畫卡片 | 卡片自己的按鈕，就跟在它的 session 中一樣 |

<kbd>0.9.27 新增</kbd> 從 0.9.27 到 0.9.43，配對完全不傳遞任何答案。在 0.9.27 之前，Inbox 會透過配對回答配對中繼的 ask 提問。

<a id="paired-answers"></a>

### 已配對中繼的卡片 <kbd>0.9.44 新增</kbd>

當配對中繼執行 0.9.44 或更新版本，並允許此中繼回答它的卡片時，這些卡片也可以在這裡回答，不必離開頁面。在那個中繼的 **Settings → Relays**（設定 → 中繼）中，它為此中繼設的項目需要：

- ask 提問、提問卡片、計畫卡片和專案搬移需要 **prompt**（傳送提示）；
- 核准卡片和 Claude Cloud 的工具權限需要 **full**（完整存取）。

設為 **read**（讀取）的中繼不接受來自這裡的任何回答。核准和 Claude Cloud 的工具權限需要由那個中繼的擁有者設定的 **full**：如果此中繼是以單向方式新增那個中繼，此中繼在那裡的等級就是預設值，因此這些卡片要在那裡回答，在這裡則會說明原因，並保留 **Open there**。

回答會透過配對傳送。那個中繼保留只接受一個回答的檢查，因此在此期間已在那裡回答的卡片會說明這一點，Inbox 也會顯示它現在的狀態。**Open there** 一直留在按鈕旁邊。Safety check 只能在它自己的中繼上回答。任何 agent 都不會透過配對回答。

每個配對中繼的標題和卡片都會顯示它是 **online**（線上）還是 **offline**（離線）：也就是它有沒有回應 Inbox 上一次的讀取。

**暫存的回答。** 傳給某個中繼的回答，如果那個中繼在 15 秒內沒有接收，例如它已離線，就會保存在這裡：

- 卡片會顯示 **Waiting for <relay>, held since …** 和 **Withdraw**（撤回），而且不再計為等待中；
- 那個中繼恢復後，此中繼會依序傳送暫存的回答；
- 在此之前，**Withdraw** 可以收回其中一個，它就永遠不會被傳送；已經在傳送途中的回答會顯示 **Sending to <relay> now**；
- 那個中繼之後拒絕的暫存回答，例如因為在此期間已在那裡回答，會變成 **Lost**：它的卡片會在一天內說明原因，Inbox 也會 <kbd>0.9.47 新增</kbd> 在第一個看到它的瀏覽器中通知你一次；
- 卡片因所屬中繼離線而未列出的回答，會顯示在那個中繼的標題下。

提問的 session 會一直等待，直到回答送達。

只有你能回答。任何 agent 都不能回答或關閉卡片或 ask 提問，無論是它自己對話的還是其他對話的：`relay_tool` 的 `answer_question` 會被拒絕，並顯示 *Only the person can answer questions; ask them in the relay UI*。見 [agent 可以做什麼](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tokens)。

<a id="popup"></a>

### 在彈出視窗中回答 <kbd>0.9.27 新增</kbd>

<kbd>0.9.44 新增</kbd> 這適用於不允許此中繼在這裡回答的配對中繼的卡片；見[已配對中繼的卡片](#paired-answers)。這類項目上的選項按鈕，會在一個小視窗中開啟那個中繼的頁面，顯示完整的卡片、已選好的你的選項，以及 **Confirm**（確認）。連結本身不會回答任何事：

- 視窗出現片刻、且你在其中移動指標或按下按鍵之後，**Confirm** 才會變成可用，所以在另一個頁面上的雙擊不會落在它上面。它送出的是那個中繼自己的選項文字。
- 如果你在那裡已登出，視窗會先顯示登入框 *Sign in to <relay> to answer*，之後才顯示問題。
- 回答後視窗會自行關閉，你回來時 Inbox 會更新。
- 計畫卡片、有欄位的卡片和可多選的卡片仍然只有 **Open there**。
- 在 iPhone 或 iPad 上，安裝在主畫面上的 OAR 會在 Safari 中開啟這個視窗，而 Safari 有自己的登入：請在 Safari 中登入另一個中繼一次。

若要登入你配對的中繼並開啟它們的推播通知，請使用 **Settings → Relays → This browser on your paired relays**（設定 → 中繼 → 此瀏覽器在你配對的中繼上）。

在手機上，Inbox 是單欄版面，按鈕為全寬。

<kbd>0.9.20 新增</kbd> 你在 Inbox 中展開的摺疊區塊，例如計畫或提問的 **Details**（詳細資料），在清單於背景更新時會保持展開，直到你把它收起，或它的項目離開清單。提問卡片在 session 中的 **Details** 也是如此。在此之前，每次更新都會把它們收起。

<kbd>0.9.32 新增</kbd> 這些更新也不會再移動你正在閱讀的卡片：上方新增了一個提問，或上方的提問已回答而移到分隔線下方，清單都不會再在你眼前跳動。上方新增的提問仍會計入標題和徽章的數量，往上捲動就能看到。在手機上，開啟回答框（鍵盤隨之跳出）時，Inbox 不會再跳到別的位置或跳到最後。

<a id="filters"></a>

### 篩選、群組與摺疊 <kbd>0.9.32 新增</kbd>

清單上方的工具列中有篩選和摺疊按鈕：

- **All**、**Mine** 和 **Agents**：要顯示誰的 session。
- **Unanswered** 會隱藏過去一天內已回答或已關閉的項目。
- **This relay** 會隱藏配對中繼的項目。
- 在每個中繼內，項目會依其 session 的[群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)分開：每個群組一個小標題，依名稱排序，**No group**（無群組）排在最後，每個群組各有自己的等待中和已回答部分。如果一個中繼的項目全都屬於同一個群組，就不會有小標題。
- **Groups ▾** 會列出有項目的群組，配對中繼的群組會附上該中繼的名稱。勾選其中幾個，就只顯示這些群組；全部不勾選時，則全部顯示。
- 工具列右端的 **➖** 會把每張卡片摺疊成一行：顯示它的類型、**urgent**（緊急）、經過時間、提問的第一行和 session。點一下這一行會重新展開該卡片，**➕** 則展開全部卡片。
- 卡片類型旁的 **›** 只摺疊這一張卡片。中繼或群組標題上的 **›** 會把整個區段摺疊到只剩名稱和數量，例如 *3 waiting · 2 answered*。

新的提問會以展開狀態出現。篩選和摺疊狀態會保存在這個瀏覽器中，重新載入後依然保留；0.9.32 之前選擇的 **Mine** 或 **Agents** 會沿用下來。session 的 [📓 清單](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notebook-list)也有 **Unanswered** 和 **➖**，與 Inbox 共用。

配對中繼執行 0.9.32 或更新版本後，它的項目才會依群組分開；較舊的中繼會不分群組地列出項目。

<a id="plan-cards"></a>

### Inbox 中的計畫卡片 <kbd>0.9.20 新增</kbd>

對每個既未刪除也未封存的 session，Inbox 會列出它最新一張正在等你的[計畫卡片](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。計畫摺疊在 **The plan**（計畫內容）之下，卡片有自己的按鈕，運作方式和在 session 中一樣。在[僅限計畫的 session](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#plan-only) 上，按下會離開 plan 模式的按鈕之前，它們會問同樣的問題。計畫卡片會計入 **Inbox** 徽章。

你在過去一天內處理過的計畫卡片會留在分隔線下方，並說明你的選擇，例如 **Chosen: Approve plan**（已選擇：核准計畫）。

<kbd>0.9.44 新增</kbd> 那個中繼允許此中繼回答時，配對中繼的計畫卡片會顯示它的計畫和按鈕（見[已配對中繼的卡片](#paired-answers)）；否則只會顯示標題和狀態，並附上 **Open there**。

<a id="archived"></a>

### 已封存 session 的卡片 <kbd>0.9.44 新增</kbd>

封存 session 會保留它未回答的 ask 提問。session 有這樣的提問時，**Archive**（封存）會先詢問：

- 保留它們；
- 撤回它們：它們會關閉，不通知任何人；
- 或取消。

用 `relay_tool` 封存 session 的 agent 會保留它們，並得知保留了幾個，例如 `2 unanswered cards kept`。

被保留的卡片會離開 Inbox 和它的計數。**Show cards from archived sessions** 預設關閉，開啟後會再次列出這些卡片，標示為 **archived session**（已封存 session），並一起列出：

- 封存時撤回的卡片，唯讀，保留大約一週；
- 執行 0.9.44 或更新版本的配對中繼上，已封存 session 的卡片。

被保留的 ask 提問和其他提問一樣回答。已封存的 session 不會被喚醒，提問的 session 會在它恢復運作後收到通知。取消封存 session 會把它被保留的卡片帶回 Inbox。

0.9.44 之前，封存會取消 session 的 ask 提問。只有從 0.9.44 起的封存會保留它們：較早的封存所取消的卡片仍維持取消。

<a id="paired-approvals"></a>

### 配對中繼上的核准卡片 <kbd>0.9.20 新增</kbd>

配對中繼的核准卡片會說明它是關於什麼，但絕不會顯示 agent 要傳送的內容。第一行寫出種類，接著一行寫出中繼和請求：

```text
New session · the session waits
build-box · New session requested by 'Release lead': Review server, claude-sonnet-5-5
```

其他種類有 **Loop guard**（迴圈保護，例如 `build-box · Loop guard: 30 prompts by 'Release lead'`）、**Write**（寫入）、**Session settings**（session 設定）、**Watch**（監看）和 **Start sessions**（啟動 session）。引號中的名稱是提出請求的 session。agent 的提示、回答或提問絕不會離開它的中繼，卡片有 **Open there**。<kbd>0.9.44 新增</kbd> 那個中繼允許此中繼回答核准時，卡片也會有它的按鈕；見[已配對中繼的卡片](#paired-answers)。0.9.20 之前的中繼則會顯示「An Allow / Deny card on that relay.」。<kbd>0.9.28 新增</kbd> 迴圈保護卡片要在它自己的中繼上回答，三個選項都在那裡，而且一定由那個中繼自己推播。

這個中繼大約每 20 秒檢查一次每個配對中繼，即使沒有開啟任何瀏覽器也一樣，所以 **Inbox** 徽章會在大約 20 秒內跟上。那裡的回合正在等待的卡片也可以[通知你](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired-relays)。

<kbd>0.9.17 新增</kbd> 頁面載入後第一次開啟 Inbox 時，會從頂端開始。之後會開在你上次離開時捲動到的位置。在此之前，它會開在它所取代之對話紀錄的捲動高度。

<a id="lifetime"></a>

## ask 提問何時結束

- 你回答或關閉它。
- 提問的 agent 用 `withdraw` 收回它。
- 它的 session 被刪除：它待處理的 ask 提問會直接結束，不通知任何人。<kbd>0.9.44 新增</kbd> session 被封存時，它們會保留下來，除非你撤回它們；見[已封存 session 的卡片](#archived)。0.9.44 之前，封存也會讓它們結束。[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)則會把它們移到新的對話中。
- 與提出該 ask 提問所在中繼的配對被移除。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/agents-together/questions/">oar.sh/zh-tw/docs/agents-together/questions/</a> 的副本。在此處所做的變更會被覆寫。</sub>
