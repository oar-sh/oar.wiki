<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/ask_user) · [Deutsch](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/ask_user-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

agent 需要你做決定時，會用[**提問卡片**](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)詢問：卡片上有問題、每個選項各一個按鈕，以及可以輸入自由文字回答的空間。你在任何裝置上點一下就能回答，agent 會帶著你的答案繼續。

卡片背後是 agent 呼叫的一個工具。是哪個工具取決於供應商：有些供應商有自己的提問工具，OAR 會把它轉成卡片；其他供應商則由 OAR 提供一個名為 `ask_user` 的工具。在所有 agent 工具中，只有這一個在各供應商之間的差異不只是名稱。

<a id="what-you-see"></a>

## 你會看到什麼

- 對話中的一張卡片，上面有問題和選項。點選一個選項就會作答。
- 允許多個答案的問題會顯示核取方塊和一個 **Reply with selection**（以所選內容回覆）按鈕。回覆會列出每個勾選的選項，再加上你輸入的任何內容。
- 一次要求多個值的請求會顯示成表單，每個值一個欄位。
- [推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，如果你已為提問開啟推播通知。
- 卡片開著時，回合會等待。等待卡片的回合絕不會[被視為卡住](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。

<a id="by-provider"></a>

## 依供應商

| 供應商 | 卡片背後的工具 | 多個答案 | 一次呼叫多個問題 |
|---|---|---|---|
| Claude、Claude Cloud | Claude 自己的 `AskUserQuestion` | 是 | 是，一張卡片接著一張 |
| DeepSeek <kbd>0.9.17 新增</kbd> | Claude Code 的 `AskUserQuestion`，和 Claude 上一樣 | 是 | 是，一張卡片接著一張 |
| GitHub Copilot 與 OpenAI | OAR 的 `ask_user`，取代內建的那個 | 是，使用 `multi_select` <kbd>0.9.3 新增</kbd>，或問題寫著「select all that apply」時 | 否 |
| Cursor | OAR 的 `ask_user` | 是，使用 `multiSelect` | 是，1 到 4 個，一張卡片接著一張 |
| Grok | 無 | | |

**Grok 沒有提問卡片。** 它的 agent 協定沒有向使用者提問的方式，所以 Grok agent 只能在回覆文字中提問，然後等你的下一則訊息。

在 Copilot 上，每張有兩個以上選項的卡片也有 **Select several**（多選）開關，所以即使 agent 沒有要求，你也可以給出不只一個答案。

<a id="timeout"></a>

## 卡片會等多久

卡片會等待回答 8 小時。在 0.9.28 之前，Copilot 擴充功能引擎的卡片會等待 2 小時。時間到了之後，agent 會被告知沒有人回答，並依對話的[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tools)繼續。

<a id="guidance"></a>

## agent 會被告知什麼

- 透過提問工具提問，絕不在回覆中以純文字提問。純文字的問題不會顯示按鈕，而且會結束回合。
- 提供簡短的選項清單，只有在答案必須是自由文字時才省略選項。
- 即使在 *autopilot*（[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#modes)）下，真正需要你的意見時也要提問。

<a id="parameters"></a>

## 參數

<a id="copilot"></a>

### Copilot 上 OAR 的 `ask_user`

| 參數 | 型別 | |
|---|---|---|
| `question` | 文字，必填 | 問題 |
| `choices` | 文字清單 | 每個選項一個按鈕；中繼保留前 8 個，捨棄其餘的 |
| `multi_select` | true \| false | 你可以選多個；答案會列出每個選擇，以 `, ` 分隔 |

```json
{
  "question": "Which database should the new service use?",
  "choices": ["PostgreSQL", "SQLite", "Keep the current one"]
}
```

agent 會收到 `User selected: PostgreSQL`，如果是自由文字回答，則收到 `User responded: …`。

<a id="cursor"></a>

### Cursor 上 OAR 的 `ask_user`

| 參數 | 型別 | |
|---|---|---|
| `questions` | 1 到 4 個問題的清單，必填 | |
| `questions[].question` | 文字，必填 | 問題 |
| `questions[].header` | 文字 | 問題上方的簡短標籤 |
| `questions[].options` | 2 到 6 個的清單，必填 | 每個都有 `label`（必填）和 `description` |
| `questions[].multiSelect` | true \| false，預設 false | 你可以選多個 |

```json
{
  "questions": [
    {
      "header": "Database",
      "question": "Which database should the new service use?",
      "options": [
        { "label": "PostgreSQL", "description": "What the other services use" },
        { "label": "SQLite", "description": "No server to run" }
      ]
    }
  ]
}
```

你隨時可以改用自由文字回答，而不挑選選項。agent 會收到每個問題及其答案。

<a id="own-tools"></a>

### 供應商自己的工具

Claude 的 `AskUserQuestion`（DeepSeek 對話也會使用，因為它們執行的是 Claude Code）和 Copilot 內建的 `ask_user` 屬於這些供應商；它們的參數由供應商自行定義，可能隨供應商的更新而改變。OAR 照供應商交來的樣子接收問題、顯示卡片，再以供應商預期的格式傳回你的答案。

<a id="other-sessions"></a>

## 來自其他 session 的提問

當你允許 [agent 使用其他 session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 時，提問卡片也可以由另一個 agent 回答：`relay_tool` 的 [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#answer-question)。agent 會被告知先問你，除非你已告訴它們自行決定。中繼自己的[核准卡片](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)（用於啟動 session、[監看 session](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)，以及 *ask* 和 *plan* 的核准）只能由你回答。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/reference/agent-tools/ask-user/">oar.sh/zh-tw/docs/reference/agent-tools/ask-user/</a> 的副本。在此處所做的變更會被覆寫。</sub>
