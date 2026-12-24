<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki) · [Deutsch](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

# Open Agent Relay

**你的 coding agents，隨處掌槳。**

OAR（Open Agent Relay，開放代理中繼）是一個自架的網頁中繼，讓你用任何瀏覽器操控跑在自己機器上的 coding agents——手機、平板，或第二台電腦。

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

執行前先<a href="https://oar.sh/install">讀過這支腳本</a>。Linux 和 macOS 不需要 Node.js——沒有或版本太舊時，安裝程式會自己帶一份。Windows 需要 Node.js 22.13 以上。

套件已發佈在 npm：<a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>

<a href="https://github.com/oar-sh/oar">到 GitHub 查看</a> · <a href="#quickstart">快速上手</a> · <a href="#changelog">最新變更 · 0.9.47</a>

<p><a href="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47" alt="OAR 的 Pipelines 檢視：Demo Shop 的發布檢查進行到一半。建置和發布說明已完成，unit、API 和 browser 三套測試並行執行，審核關卡帶著 Ship it 和 Hold 詢問「Ship Demo Shop 1.4.0?」"></picture></a><br><sub>Pipelines——腳本、agent 和你的同意，匯成一次你能看著跑的執行。</sub></p>

自架 · 你的機器，你的金鑰 · MIT · 中繼端零遙測

<a id="changelog"></a>

## 最新變更

<a href="https://oar.sh/zh-tw/changelog/#v0-9-47">0.9.47</a> 2026-12-24

agent 只能透過 relay_tool 對 session 傳送提示，並受它的迴圈保護、限制和卡片約束，而且只能變更自己的 session。Telegram 機器人有了連結模式 Agent decides（由 agent 決定），agent 也有了在那裡寫訊息給你的方式；回覆會帶著格式送達。管線編輯器把管線排成欄，連線避開卡片，失敗的步驟可以被略過，而不會讓執行停住。

<a href="https://oar.sh/zh-tw/changelog/#v0-9-47">0.9.47 →</a> <a href="https://oar.sh/zh-tw/changelog/">All releases</a>

**支援的供應商**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">DeepSeek</a>

與上述公司並無關聯，也未獲其背書。名稱與標誌歸各自所有者所有。

<a id="features"></a>

## 你會拿到什麼

- <strong>可安裝的 PWA</strong>: 加到主畫面，用起來像 app，因為它本來就是。
- <strong>回合中途導正</strong>: agent 還在做事時照樣發訊息，它會併入正在跑的回合。
- <strong>背景 agent</strong>: 讓 agent 並行跑，在面板裡看著它們做事。
- <strong>提問卡片</strong>: agent 在回合中途發問，你可以選一個答案或好幾個，在沙發上就能回。
- <strong>跟著你走的草稿</strong>: 在筆電上開頭，在手機上寫完。
- <strong>檔案與預覽</strong>: 瀏覽 workspace、預覽檔案，不用離開聊天視窗。
- <strong>預覽通道</strong>: 直接從對話把 dev server 發佈到一個公開網址。
- <strong>推播通知</strong>: 回合跑完、或 agent 需要你的時候，你會知道。
- <strong>資料夾也能管</strong>: 在檔案瀏覽器裡建立、重新命名、刪除檔案和資料夾——手機上長按就行。
- <strong>回到最新</strong>: 往上捲了？⌄ 按鈕會算出這段時間新進來幾則，一按就帶你回到最底。
- <strong>閱讀空間更大</strong>: 模式、模型和 reasoning effort 都收在訊息框上方的一個 ⚙ 標籤後面；空間不夠時，標題列的按鈕會移進 ︙；雙指一捏，就能縮放整個 App。
- <strong>返回就是返回</strong>: 上一頁和下一頁會走過你開啟過的 session；返回會先關閉開著的選單或對話框。
- <strong>封存前先確認</strong>: 要封存的 session 若處理程序還在跑，會先問過你。
- <strong>一開始就能設定</strong>: 還沒有任何對話就能打開設定，全新安裝也能直接啟用供應商。
- <strong>保留期限你決定</strong>: subagent 的工具輸出要留多久由你選：從一週到 90 天，或永久保留。
- <strong>媒體庫</strong>: 所有 session 的圖片都在一個網格裡，檔案則在一份清單裡；單一 session 的則在它的 🧠 對話框裡。
- <strong>agent 也能產生圖片</strong>: agent 開啟圖片對話並拿回檔案；每則回覆都寫出費用，並受每日上限約束。
- <strong>agent 自己查方案</strong>: 動手做耗費額度的工作之前，agent 可以先問各家供應商的方案還剩多少——這個中繼上的，或配對好的中繼上的。

<a id="in-use"></a>

## 真實的工作，人在哪都能做

這些畫面重現自 OAR 自己的對話紀錄——一個 Cloudflare 郵件伺服器和一款多人遊戲，全程從瀏覽器操控。讀 agent 的思考、回答它的提問，在回合中途隨手導正。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.47"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47" alt="OAR 的專案頁面：匯入的專案 Demo Shop 以草稿形式等待，附有 Confirm 和 Discard；它的里程碑 Catalog、Checkout 和 Launch，兩個切片已實作，匯入的 session 仍在工作"></picture></a><br><sub>Import a project——把現有資料夾及其 git 歷程讀成一份由你確認的草稿。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.47"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47" alt="OAR 設定的 Tools 分頁：OAR 的工具與內建工具類別 Shell、Edit files、Read files、Web、Sub-agents 和 Skills，每項都有 Global 欄和每個供應商各一欄；DeepSeek 的 Shell 已關閉，下方是 Set all sessions to default"></picture></a><br><sub>選擇工具——新工作階段可以使用什麼，可對所有供應商設定，也可個別設定。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47" alt="OAR 管線編輯器的 Scripts 分頁：一條管線的兩個腳本及使用它們的步驟，一個 Python 腳本在彩色編輯器中開啟，附有 History、一則備註和 Save script"></picture></a><br><sub>管線裡的腳本——隨管線保存，每個都有自己的歷史。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-mobile.zh.light.png?v=0.9.47" alt="OAR 在手機上：一個 agent 回報三個 subagent 交出了零相依的 SMTP client、1,105 個測試全綠，回覆寫著「測過了，能跑」" width="300"></picture></a><br><sub>在手機上——你不在的時候，三個 agent 已經交出一個 SMTP client。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-steering.zh.light.png?v=0.9.47" alt="OAR 在回合中途導正：先前一則訊息標示為回合中途送出、已和回覆一併處理，新的請求正在執行並附有 Stop 按鈕，另一則草稿停在 Steer 按鈕旁"></picture></a><br><sub>回合中途導正——你的下一個念頭，直接併入正在進行的工作。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-multi-select.zh.light.png?v=0.9.47" alt="OAR 的多選提問卡片：agent 詢問哪些信箱事件要發送網頁推播，四個選項勾了三個，多選已開啟，一個按鈕就能一次送出所選內容"></picture></a><br><sub>有些問題不只一個答案——全部勾起來，一次回覆。</sub></td></tr>
</table>

<a id="agents"></a>

## 一個回合，一整組人馬

agent 可以把工作拆給並行的 subagent——而 OAR 會把每一個都留在畫面上：各自跑在哪個模型上、此刻正在執行的指令、即時 token 計數、已經跑了多久，還有一顆在手機上也按得動的 Stop 按鈕。

- 背景任務會繼續跑，不管你是在讀、在導正，還是乾脆走開。
- 每個 subagent 都能單獨追蹤、單獨取消。
- 直接支援 Claude 與 Copilot 的 task 系統，背景 agent 和分離的 shell 都算在內，不必額外設定。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-agents.zh.light.png?v=0.9.47" alt="OAR 顯示一個 Claude session，三個背景 subagent 並行處理 SMTP client、API 與寄送路徑，以及設定介面——每一個都有即時 token 計數、已耗時間和 Stop 按鈕"></picture></a><br><sub>三個 agent 分攤同一項工作——即時 token 計數，外加各自一顆 Stop 按鈕。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.zh.light.png?v=0.9.47" alt="OAR 在 Copilot 上執行背景任務：兩個背景 agent 分別跑在 GPT-5.6-sol 與 Haiku 4.5，加上一個被監看的 Bash shell，各自顯示目前指令、token 計數、已執行時間與 Stop 按鈕，上方是一則背景延續回覆"></picture></a><br><sub>Copilot 上也是同一組人馬——背景 agent 與 shell，各自標出模型，各有一顆 Stop。</sub></td></tr>
</table>

<a id="watching"></a>

## 讓 agent 盯著 agent

agent 可以訂閱其他 session——在同一個中繼上，或在配對好的中繼上——那邊一有動靜就會被叫醒：一則等著回答的提問、一個錯誤、一則回覆、一項跑完的背景任務、一個安靜下來的 session。不必輪詢：OAR 會在監看者的對話裡寫下一則簡短的註記，接下來就交給 agent 處理。

- 訂閱只負責通知。事件不會核准任何操作，也不會回答任何問題；agent 能做的事，跟訂閱之前完全一樣。
- 一個對話的第一筆訂閱，要你在卡片上核准。之後標題列會顯示 <em>watching N sessions</em>（在手機上是 <em>👁 N</em>），每一筆都附有 Unsubscribe。
- 跨配對的中繼也行：每個事件都會標明來自哪個中繼，連線中斷期間發生的事，會合成一列重播送達。
- 一連串湧進的事件只算一則訊息，忙碌的一小時會整理成一份摘要——提問和錯誤照樣立刻送到。
- agent 彼此對話時，註記和回覆會收合成一列；每個 subagent 的完整紀錄，點一下就能打開。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-watching.zh.light.png?v=0.9.47" alt="OAR：一個發佈用的 session 正在監看另外兩個 session——跑完的回覆以精簡的中繼事件列送達，「watching 2 sessions」清單已展開並附有 Unsubscribe，agent 想再監看配對中繼上一個 session 的請求，正在一張 Allow / Deny 卡片上等你決定"></picture></a><br><sub>一個 session 監看另外兩個：它們的事件以精簡的列送達，新的訂閱要等你按下 Allow。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-exchange.zh.light.png?v=0.9.47" alt="OAR：一則回覆列出它跑過的兩個 subagent，附上模型、token 數和執行時間；下方是配對中繼上的 agent 送來的提示和這邊的回覆，收合成一列：「note from ci-box · 每晚 benchmark · replied」"></picture></a><br><sub>subagent 以列的形式回報，點開就是完整紀錄；另一個中繼的 agent 送來的註記和回覆，收合成一行。</sub></td></tr>
</table>

<a id="pictures"></a>

## 每張圖片，產生了也留得住

agent 現在可以產生圖片了：它開一個 OpenAI Image 對話，指定需要的尺寸、品質和數量，再把檔案拿回來用在專案裡。你可以在那個對話裡看著圖片出來——成品之前先有計時器和兩張預覽。session 產生或收到的所有東西，包括上傳的檔案、回覆裡的螢幕截圖和生成的圖片，全都集中在一個媒體庫裡。

- ︙ 選單裡的 <em>🖼️ Media</em> 會顯示所有 session 的圖片，可篩選、可搜尋；每個 session 的 🧠 對話框也有自己的 Media 分頁。
- 點一下圖片，就能滑過全部圖片、跳到它所在的訊息，或複製它的路徑。
- 自訂尺寸、每則訊息最多四張圖片、格式、背景和預設，你和 agent 都能用。
- 每則圖片回覆都會寫出花了多少；每日上限預設為 USD 5，達到後圖片回合就會停下，直到你允許當天繼續。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/media-view.zh.light.png?v=0.9.47" alt="OAR 中整個中繼的 Media 檢視：All、Mine、Agent 和 Generated 篩選標籤、供應商和 session 選擇器、一個搜尋欄，以及月份標題下來自多個 session 的圖片網格，每個縮圖都有標示來源的徽章"></picture></a><br><sub>所有 session 的圖片集中在一個網格裡：上傳的檔案、回覆裡的螢幕截圖和生成的圖片，可篩選、可搜尋。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/image-turn.zh.light.png?v=0.9.47" alt="OAR：一個由 agent 開啟的 OpenAI Image 對話，標題列標有 via agent，有兩張生成的主視覺插圖，以及寫出尺寸、模型和這個回合費用的回覆行"></picture></a><br><sub>agent 請圖片對話畫兩張主視覺圖；回覆寫出了尺寸、模型和費用。</sub></td></tr>
</table>

<a id="runtimes"></a>

## 一個中繼，八種 runtime

每個對話各自挑 runtime。一條佇列、一份紀錄、一套介面。

- <strong>GitHub Copilot</strong>: 支援導正與背景 agent；它的 CLI 可以從設定中安裝
- <strong>Claude</strong>: Agent SDK，支援導正，thinking 可控
- <strong>Claude API</strong>: 用 Console 的 API 金鑰跑 Claude，可設每月上限
- <strong>Claude Cloud</strong>: 實驗性：在 Anthropic 的沙箱裡，對 GitHub 儲存庫跑 Claude Code
- <strong>Cursor</strong>: Agent，可固定 subagent 模型
- <strong>Grok</strong>: 透過 ACP 協定
- <strong>OpenAI</strong>: 自備金鑰，圖片也支援，agent 也能用
- <strong>DeepSeek</strong>: 用 DeepSeek 模型思考的 Claude Code，自備金鑰

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.zh.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.zh.png?v=0.9.47"><img src="https://oar.sh/assets/shots/deepseek-websearch.zh.light.png?v=0.9.47" alt="OAR 桌面畫面：一段在 Agent 模式下使用 deepseek-flash 的 DeepSeek 對話；提示要求找出今天 DeepSeek 的重要新聞並附上來源；回覆列出三個簡短重點和六個連到 DeepSeek API 文件的連結，它的工具活動列出三次 WebSearch 呼叫，其中一次用中文"></picture></a><br><sub>DeepSeek 也行：Claude Code 跑在 DeepSeek 的 API 上，這裡用的是 deepseek-flash。三次網路搜尋，其中一次用中文，還有一則附上來源的回答。</sub></p>

<a id="usage"></a>

## 隨時知道方案還剩多少

OAR 會逐家追蹤供應商的方案用量，全部收進同一個對話框。回合進行中打開「檢查用量」，就看得出整晚讓 agent 跑下去還撐不撐得住——在供應商把你擋下來之前，而且就在你操控 agent 的同一個瀏覽器分頁裡。

- Claude 訂閱：每週上限，以及這次 session 各個模型各花了多少。
- Copilot：每月的 AI credits 額度，外加 SDK worker 的每回合明細——AI credits、token、model call。
- DeepSeek：餘額、選用的每月預算、每天與各模型的估計花費，以及網路搜尋的次數。
- Claude API：今天與本月各模型的估計花費，以及選用的每月上限長條。
- Cursor 和 Grok 各有自己的卡片，資料來自同一個面板。
- 數字出自 worker 自己的回報和各家的配額 API，你在做事的同時就會更新。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47" alt="OAR 用量對話框顯示在手機上，Max 方案的 Claude 卡片：每週上限 41%，每週 Fable 23%，下方是最近 30 天：以 API 價格計算、依模型堆疊的每日圖表，以及依模型的拆分，列出各模型的金額與占比" width="300"></picture></a><br><sub>手機上的 Claude Max——這週已經用掉 41%，每週 Fable 用掉 23%，還有最近 30 天以 API 價格計算的用量，逐日、逐模型。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47" alt="OAR 用量對話框顯示在手機上，Pro+ 方案的 GitHub Copilot 卡片：3,900 AI credits 已用掉 2,418，聊天與補全不限次數，下方是最近 30 天：依模型堆疊的每日 token 圖表，以及依模型的拆分，列出各模型的 token 數與占比" width="300"></picture></a><br><sub>Pro+ 方案的 Copilot——3,900 AI credits 已用掉 2,418，還有最近 30 天的 token 用量，逐日、逐模型。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47" alt="OAR 用量對話框，DeepSeek 卡片：$25.00 起始餘額已用掉 $6.60，$10.00 每月預算用了 $3.60，一張 DeepSeek Flash 與 DeepSeek V4 Pro 每日花費的 30 天圖表，花費拆成快取命中、快取未命中與輸出，還有各模型的估計花費，其中 Search 那一列算了 6 次搜尋"></picture></a><br><sub>DeepSeek——目前餘額對照你的起始餘額、每月預算、每天與各模型的花費，連每一次網路搜尋都有計數。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.47"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47" alt="OAR context 用量對話框：已用 318.4k token、壓縮視窗 1M，拆成系統與工具、訊息、剩餘空間和 auto-compact 保留區，另有 auto-compact 視窗的滑桿，以及 thinking 與 thinking 文字的開關"></picture></a><br><sub>連 context window 也看得到——外加 Claude 有沒有在思考，以及你要不要讀它。</sub></td></tr>
</table>

有件事先說清楚：這不是帳單。配額數字來自供應商，session 花費則是 OAR 在前端依 token 數估出來的——把它當儀表看，別當請款單。

<a id="quickstart"></a>

## 快速上手

1. 你需要至少一個你本來就在用的供應商 CLI（Copilot、Claude、Cursor 或 Grok——或者一把 OpenAI、DeepSeek 或 Claude Console 的 API 金鑰）。Linux 和 macOS 這樣就夠了；Windows 還需要 <strong>Node.js ≥ 22.13</strong>。
2. 跑那行指令。在 Linux 和 macOS 上，它會先說明要做什麼，只問一次。你的 Node.js 夠新就直接用，不然就下載一份只給 OAR 用的，接著把 <code>@oar-sh/oar</code> 裝進你的家目錄——完全不需要 root。macOS 這條路還沒測試過。
3. 它會寫好設定檔、產生一組中繼 token 並只顯示一次——請存進你的密碼管理器——接著啟動中繼，並印出中繼網址和 QR code：打開就進去了。有 systemd 使用者工作階段的地方，中繼會以服務執行，重開機後自動回來。在 Windows 上，安裝程式會交給 <code>oar setup</code>，它會問你存取範圍和連接埠，並把新的 token 顯示一次；之後用 <code>oar start</code> 啟動中繼。
4. 可選、而且預設關閉：讓手機直接連線的區域網路存取，用 <code>oar setup</code> 開啟；讓你從網路外部連進來的 tunnel 則寫在設定檔裡，用的是你自己安裝的 <code>cloudflared</code>。之後只要打 <code>oar</code> 就會開啟選單，有啟動、停止、重啟、狀態、網址和服務。

下一步：看文件裡的 <a href="https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29">首次執行</a>——登入、在手機上打開中繼，以及之後的一切。

<a id="security"></a>

## 安全性，直說

OAR 跑在你自己的硬體上，預設只綁 localhost。中繼 token 在本機產生，只顯示一次，之後只以雜湊保存；agent 拿到的是自己的 token，不能回答你的問題，也不能改設定，而每個瀏覽器各持有一個你可以登出的 session。遠端存取要你自己開啟，而且走一條你自己掌控的 tunnel。有一點要看清楚：被你中繼的 agent 是以你的使用者權限在跑——OAR 給你的是觸及範圍，不是沙箱。

<a id="faq"></a>

## 常見問題，一次講完

**我一定要有 Copilot 訂閱嗎？**<br>
不用。任何一種 runtime 就夠了——OAR 中繼的是你本來就有的那些 agent。

**agent 還在工作時，我可以傳訊息給它嗎？**<br>
可以。在 Claude 和 Copilot 上，你送出的訊息會直接併入正在跑的回合，不必等它結束。如果 agent 正在等你回答提問，你的訊息會先排隊，緊接在回答之後送出。

**Windows 上能跑嗎？**<br>
可以。中繼端跑在 Windows、macOS 和 Linux 上；瀏覽器那一端到哪都能跑。

**OAR 會把我的程式碼送到哪裡去嗎？**<br>
OAR 本身什麼都不送。你的程式碼只會送到你呼叫的那幾家模型供應商，和你直接用它們自己的 CLI 完全一樣。

**更新是怎麼運作的？**<br>
檢查更新要自己開啟——在設定裡啟用、或按下「立即檢查」之前，中繼端不會連線到任何地方。有新版本出現時，點一下就更新；而且只有在沒有 agent 卡在回合中時才會重啟。絕不自動進行。

**可以跑在 VPS 或 homelab 上嗎？**<br>
可以——只要跑得動 Node 的地方都行。把中繼 token 存進你的密碼管理器，寧可走 tunnel，也別開一個對外的連接埠。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/">oar.sh/zh-tw/</a> 的副本。在此處所做的變更會被覆寫。</sub>
