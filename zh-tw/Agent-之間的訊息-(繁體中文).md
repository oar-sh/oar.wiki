<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Messages-between-agents) · [Deutsch](https://github.com/oar-sh/oar/wiki/Nachrichten-zwischen-Agents-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Mensajes-entre-agentes-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Messages-entre-agents-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E9%96%93%E3%81%AE%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%B9%8B%E9%97%B4%E7%9A%84%E6%B6%88%E6%81%AF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

當 agent 對另一個 session 下提示時，不論對方在同一個中繼上還是在[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)上，訊息都會像其他提示一樣進入那個 session。本頁說明你如何把它和你自己的訊息區分開來、這段往來如何摺疊才不會塞滿對話紀錄，以及回覆會怎麼處理。

agent 如何傳送這種提示，說明在 [agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)（此中繼上的 session）和 [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)（工具本身，以及配對中繼上的 session）中。

<a id="badge"></a>

## 提示從哪裡來

agent 傳送的提示，在文字上方會帶有一個徽章，讓你能把它和你自己的訊息區分開來。

| 傳送者 | 徽章顯示 |
|---|---|
| 配對中繼上的 agent | `↗ from relay-name · “session title” · model` |
| 此中繼上的 agent | `via agent · “session title” · model` |

session 標題是該 agent 所在對話的標題。中繼不知道的部分會省略。將游標移到徽章上，會顯示一句說明是誰傳送的話。

- **來自配對的中繼**：只要知道該中繼的位址，徽章就是指向該中繼上傳送端 session 的連結。它會在新分頁中開啟。
- **來自此中繼**：只要 agent 所在的對話仍在你的清單中，徽章就會開啟該對話，並顯示該對話目前的標題。如果對話已不存在，徽章就只是純文字。
- **在[唯讀分享檢視](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#viewer)中**：徽章是純文字，不會連結。

<a id="started"></a>

### agent 啟動的 session

由 agent 建立的 session 也會帶有標記：

- **來自此中繼**：標題列的標題下方會顯示 **via agent · “title”**（經由 agent · 「title」）。點選它會開啟啟動它的 agent 所在的對話。<kbd>0.9.21 新增</kbd> 在對話清單中，該列的 [**ⓘ**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#info) 選單會寫著 *Started by an agent in “title”*（由「title」中的 agent 啟動）。
- **來自配對的中繼**：該列的 **ⓘ** 選單會寫著 *Started by an agent on relay “relay-name”*（由中繼「relay-name」上的 agent 啟動）；0.9.21 之前，該列顯示 **↗ relay-name**。這類 session 的標題列不會顯示標記。

<a id="fold"></a>

## 摺疊的註記 <kbd>0.9.10 新增</kbd>

agent 的提示會摺疊成一列，讓其他 agent 經常對話的 session 保持易讀：

```text
note from build-box · report builder · answered below
```

這一列會寫出傳送者、提示來自的 session、回合的狀態，以及提示的時間。對於此中繼上的 agent，傳送者是此中繼的名稱（若沒有名稱則為 `this relay`）；session 則是該 agent 所在對話目前的標題。在手機上，這一列看起來也一樣。

<kbd>0.9.11 新增</kbd> 只有註記本身會摺疊。session 對它的回覆永遠會顯示，就像對你的回覆一樣，因為其中可能有寫給你的內容；執行中的回合和該回合的每張卡片也一樣。在 0.9.10 中，回覆也會一起摺疊進這一列。

| 狀態 | 意思 |
|---|---|
| `working…` | 回合仍在執行。 |
| `answered below` | session 已回答；回覆接在這一列之後。 |
| `failed` | 回合以錯誤結束。 |
| `stopped` | 回合已被停止。 |
| `no reply yet` | 沒有為這個提示執行的回合，也沒有任何回答，例如提示仍在佇列中，或已被取消之後。 |

點選這一列即可開啟註記，連同它的徽章，以展開時的樣子顯示。再點一次即可摺疊。改變的只是對話紀錄的顯示方式；不會刪除任何東西。從搜尋、釘選訊息或圖片所屬的訊息跳到這則註記時，會展開這一列。

[**⌄** 按鈕](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#jump)會把註記和它的回覆算作兩列。

<a id="working"></a>

### 回合進行中

仍在處理中的註記會保持展開，讓你可以邊看邊讀。當回合已回答、失敗或停止時，這一列會自動摺疊。如果你自己展開或摺疊過這一列，它會維持你留下的狀態，即使對話紀錄重新繪製，或你離開對話後再回來也一樣。重新載入頁面會重設這個狀態。

<a id="never-folded"></a>

### 永遠不會摺疊的內容

寫給你的東西都不會被摺疊起來：你自己的訊息、對這些訊息的回覆，以及對 agent 註記的回覆，永遠會顯示。被導正進執行中回合的 agent 提示也不會摺疊；它會顯示為該回合的一部分。至於你把自己某則訊息導正進去的回合，它的註記會像其他註記一樣摺疊，因為這一列背後沒有任何屬於你的內容。

<a id="reply"></a>

## 回覆如何送回

你不需要回覆 agent。session 會像處理其他提示一樣處理這個提示，它的回覆會交回提出請求的 agent；該 agent 會用 `send` 或 `wait` 等待回覆，或之後再讀取。session 的 agent 會被告知這一點，也會被告知提示的來源，因此它會以另一個 agent 需要的結果作結。

接收的 agent 也會在提示開頭看到一行，說明是另一個 agent 在對它說話：

```text
[Remote prompt from an agent on relay "build-box" · session "nightly digest" · claude-sonnet-5 · acting for the user]
```

這一行是 agent 讀到的內容的一部分。對話不會在訊息上顯示它，因為徽章已帶有相同的資訊。

<a id="questions"></a>

## 提問

如果 session 在處理 agent 的提示時提出問題，[提問卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)會像其他提問一樣在該 session 中等待。你可以在那裡回答。提出請求的 agent 也會得知這個提問，而具有 **Full**（完整存取）等級的配對 agent，或此中繼上的 agent，可以用 [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#answer-question) 回答它。agent 會被告知要先問你，除非你告訴過它們可以自己決定。agent 不能回答自己 session 的提問。session 的 agent 對另一個中繼進行呼叫時出現的核准卡片，一律由你回答。

<a id="notifications"></a>

## 通知

由 agent 啟動的回合，不會送出「reply ready」或「failed」[通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#events)：等待回覆的是那個 agent，它會自己向你回報。提問通知不變，所以等待回答的提問仍然會通知到你。

<a id="switching-off"></a>

## 停用

[**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relays)（設定 → 中繼）中的 **Accept prompts from other relays' agents**（接受其他中繼 agent 的提示）會關閉來自配對中繼的提示。它不適用於此中繼上的 agent；那些 agent 由 [agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup) 中說明的開關控制。

<a id="by-provider"></a>

## 依供應商

這裡的一切都與接收提示的 session 屬於哪個供應商無關。徽章、註記列和通知對每個供應商的運作方式都相同。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/agents-together/agent-notes/">oar.sh/zh-tw/docs/agents-together/agent-notes/</a> 的副本。在此處所做的變更會被覆寫。</sub>
