<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Grok) · [Deutsch](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

Grok 供應商會在中繼的機器上驅動 Grok CLI。Grok 使用 CLI 已登入的帳戶，而你可以從瀏覽器安裝 CLI 並登入。<kbd>0.9.41 新增</kbd> 你也可以改在 OAR 中儲存 xAI API 金鑰（見 [xAI API 金鑰](#api-key)）。

Grok 沒有[提問卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)、沒有[導正](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#sending)，也沒有 OAR 能強制執行的計畫模式。所有供應商的對照表請見[供應商一覽](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#matrix)。

<a id="need"></a>

## 你需要什麼

- 中繼所在機器上的 Grok CLI（`grok`）。OAR 可以幫你安裝（見 [Grok CLI 列](#cli)）。
- 在那台機器上已登入的 Grok 帳戶。你可以從瀏覽器登入（見[登入](#sign-in)），也可以在該機器上執行 `grok login`。CLI 會把登入資訊存放在 `~/.grok/auth.json`。<kbd>0.9.41 新增</kbd> 也可以使用 xAI API 金鑰，儲存在同一個分頁中（見 [xAI API 金鑰](#api-key)），或在中繼的環境中設定為 `XAI_API_KEY`。

**Grok CLI** 列會先在中繼的 `PATH` 上尋找 `grok`，再找 `~/.grok/bin`、`~/.local/bin` 和 `/usr/local/bin`。session、登入和模型探索則從 `PATH` 啟動 `grok`，或啟動 `GROK_CLI_COMMAND` 指定的執行檔（見[環境變數](#environment)）。

<a id="cli"></a>

### Grok CLI 列

在 [**Settings → Providers → Grok**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#grok)（設定 → 供應商 → Grok）頂端有一列 **Grok CLI**，顯示 CLI 是否已安裝。已安裝時，這一列會顯示版本、所在位置、安裝方式，以及是否為最新版本，例如 `1.0.13 · ~/.grok/bin/grok · native · up to date`；有較新版本時則顯示 `update available (…)`。按鈕會依狀態而不同：

| 按鈕 | 時機 | 作用 |
|---|---|---|
| **Install**（安裝） | 找不到 CLI | 先請你確認（會列出指令和要寫入的資料夾），再以中繼的使用者身分執行 xAI 自家的安裝程式。在 Linux 和 macOS 上是 `curl -fsSL https://x.ai/cli/install.sh \| bash`，安裝到 `~/.grok/bin`；在 Windows 上是 `irm https://x.ai/cli/install.ps1 \| iex`。 |
| **Update**（更新） | 找到 CLI | 先請你確認，再執行 `grok update`。它不會重新執行安裝程式。 |
| **Cancel**（取消）/ **Dismiss**（關閉） | 執行中 / 執行結束後 | 停止執行 / 清除結果。 |

輸出會以 **Install log**（安裝記錄）即時串流到面板中，在其他裝置上也看得到。同一個中繼一次只會執行一個安裝，執行超過 10 分鐘的安裝會被停止。指令是固定寫在中繼裡的，而且絕不以 `sudo` 執行。安裝或更新後，新的 session 會立即使用新的執行檔，中繼在重新啟動後也會記得它；執行中的 session 則繼續使用啟動時的執行檔。另請參閱[安裝或更新供應商的 CLI](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cli)。

<a id="setup"></a>

## 啟用

Grok 預設為關閉。開啟 **Settings → Providers → Grok**，在 **Grok** 下：

| 控制項 | 預設 | 作用 |
|---|---|---|
| **Enable Grok for New Chat model selection**（在新對話的模型選擇中啟用 Grok） | Off（關閉） | 讓 Grok 成為 **New Chat**（新對話）中的選項，並執行模型探索。切換後立即生效。 |

<kbd>0.9.43 新增</kbd> **Grok model ID**（Grok 模型 ID）和 **Save Grok settings**（儲存 Grok 設定）已移除。對話會以你指定的模型開始。在 0.9.43 之前，模型 ID 設定預設模型 `grok-4.5`。

控制項下方有一行文字說明 Grok 目前的狀態。關閉 Grok 會把它從 **New Chat** 中拿掉。<kbd>0.9.30 新增</kbd> 它不會移動任何對話：尚未送出訊息的對話也會繼續使用 Grok。在 0.9.30 之前，這些對話會移到 Copilot，而開啟 Grok 時，空的 Copilot 對話會移到 Grok。見[開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switched-off)。

同一個面板再往下是 **Grok monthly plan allowance**（Grok 每月方案額度）（見[用量](#usage)）。

<a id="sign-in"></a>

## 登入

CLI 列下方的帳戶列會顯示帳戶狀態。已登入時，它會顯示 CLI 的計費資訊所提供的內容，例如 `70% of weekly quota used`；如果剛好只有一個產品，前面還會加上產品名稱。未登入時，它會顯示 `Not signed in`。token 過期時會顯示 `token expired, may need a new
sign-in`；CLI 通常會自行更新 token。這一列只認得用 CLI 完成的登入。

<a id="credential"></a>

### 使用哪一種憑證

<kbd>0.9.41 新增</kbd> Grok 對話會依下列順序，使用第一個存在的憑證登入：

1. 在 **Settings → Providers → Grok** 中儲存的 **xAI API key**（xAI API 金鑰），見 [xAI API 金鑰](#api-key)；
2. 中繼環境中的 `XAI_API_KEY`；
3. 主機的 `grok login`。

在 tmux 下（Linux、macOS），兩個金鑰都沒有設定時，你的 `~/.profile` 或 tmux 伺服器環境中的 `XAI_API_KEY` 會比登入優先使用。分頁看不到這個金鑰，仍會顯示登入。

金鑰欄位下方的一行會說明是否已儲存金鑰，以及目前使用哪一種憑證：`In use: the saved xAI API key.`、`In use: XAI_API_KEY in the relay's environment.` 或 `In use: the host's grok login.`。三者都沒有時，會顯示 `No Grok credential found on the relay: …`。

<a id="api-key"></a>

### xAI API 金鑰

<kbd>0.9.41 新增</kbd> 在帳戶列下方，**xAI API key** 欄位接受一組來自 xAI 主控台的金鑰。貼上後按 **Save key**（儲存金鑰）。金鑰必須是 8 到 512 個可列印的 ASCII 字元，不含空格；其他金鑰一律會被拒絕，並顯示 `The xAI API key has an invalid format`。儲存金鑰後，欄位會顯示 `Key saved — paste a new one to replace it`，並出現 **Remove saved key**（移除已儲存的金鑰），它會先詢問。

- **金鑰留在中繼上。** 頁面只知道是否已儲存金鑰；金鑰永遠不會再顯示出來。Grok 對話的 agent 輸出的內容會去掉它，和 DeepSeek 與 Claude API 的金鑰一樣；模型探索失敗時也不會引用它。
- **它只會傳給 Grok 對話。** 和中繼環境中的 `XAI_API_KEY` 一樣，它只傳給 Grok 的 worker，在 tmux 下透過只有中繼使用者能讀取的檔案傳遞（見[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#workers)）。
- **儲存另一組金鑰或移除它**，會讓執行中的 Grok 對話在下一則訊息時重新啟動。
- **在容器中**，儲存的金鑰可以取代容器環境中的 `XAI_API_KEY`。

帳戶列和 Check Usage 中的每週進度條仍然只讀取 CLI 的登入。

<a id="login"></a>

### 登入

1. 按 **Sign in**（登入）。中繼會在它的機器上執行 `grok login --device-auth`。
2. 面板會顯示 `Starting the Grok sign-in on the relay host…`，接著顯示 x.ai 登入連結和 **Copy link**（複製連結）按鈕，旁邊是格式為 `XXXX-XXXX` 的代碼。
3. 在任何裝置（例如手機）上開啟這個連結，並在瀏覽器中確認。請核對瀏覽器顯示的代碼和面板上的代碼是否一致。代碼已經包含在連結中，所以你不必輸入任何東西。
4. 面板會自動變成 `Signed in to Grok.`，片刻之後登入區域會收合起來。不需要把任何東西貼回 OAR：CLI 會等待 x.ai 回應並自行完成。這時會重新執行一次模型探索，所以你不必重新啟動中繼。

**Cancel** 會放棄這次登入。未完成的登入會在 10 分鐘後結束，並顯示 `Grok login timed out after 600s`。同一個中繼一次只會執行一個登入，而且每個開啟中的瀏覽器都看得到它，所以你可以在一台裝置上開始、在另一台裝置上完成。如果登入失敗，面板會顯示錯誤和 **Dismiss** 按鈕。

<a id="logout"></a>

### 登出

**Sign out**（登出）會開啟一個確認畫面，顯示帳戶名稱，並說明有多少 Grok worker 正在執行。按 **Sign out** 確認。之後新的 Grok 回合都會失敗，直到你重新登入。登入進行中或沒有已登入的帳戶時，這個按鈕無法使用。

執行中的 Grok session 會繼續使用先前的帳戶，直到它的 worker 處理程序結束。新的 session 使用新帳戶。

<a id="failure-buttons"></a>

### 失敗回覆上

當回合因為 CLI 不存在或尚未登入而失敗時，失敗的回覆會帶有前往修正處的按鈕：

| 回覆內容 | 按鈕 |
|---|---|
| `Grok CLI was not found on PATH. Install it from Settings → Providers → Grok.` | **Install Grok CLI**（安裝 Grok CLI）（開啟與 **Install** 按鈕相同的確認畫面）、**Grok settings**（Grok 設定） |
| `Grok authentication failed. Sign in from Settings → Providers → Grok, or run `grok login` on the relay host / set XAI_API_KEY.` | **Sign in to Grok**（登入 Grok）（開啟設定並開始登入）、**Grok settings** |

安裝或登入完成後，請重新傳送訊息。

<a id="models"></a>

## 模型

啟用 Grok 時，會探索 CLI 提供的模型，並把它們加到選擇器中。中繼會在以下時機向 CLI 查詢：你啟用 Grok 時、登入之後，以及從面板安裝之後。<kbd>0.9.43 新增</kbd> 如果 CLI 沒有回報任何模型，中繼原有的清單會維持不變。在 0.9.43 之前，這時只提供 `grok-4.5` 和你設定的模型 ID。在 [**Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#select-models)（選擇模型）中，用 **Grok** 分頁選擇其中哪些要出現在輸入區，然後按 **💾 Save enabled models**（儲存已啟用的模型）。在 0.9.43 之前，預設模型永遠保持啟用。

<a id="fixed"></a>

### 模型是固定的

一個 Grok 對話只使用一個模型。你在 **New Chat** 中選的模型會在 session 啟動時傳給 CLI，而 CLI 無法在 session 中途切換模型。送出第一則訊息後，輸入區會鎖定 **Model**（模型）欄位，中繼也會以 *Grok model switching requires creating a new Grok conversation* 拒絕其他模型。要使用其他模型，請另開一個對話。見[開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#provider)。

<a id="effort"></a>

### Reasoning effort

[reasoning effort](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#effort) 欄位提供 `none`、`low`、`medium` 和 `high`，以及 CLI 為該模型回報的其他等級。OAR 會把選定的等級（`none` 除外）隨每則訊息一起送出，作為提示。不支援它的 CLI 版本會忽略它，所以不要指望它會改變回答。

<a id="features"></a>

## 哪些功能可用，哪些不行

- **串流、思考與 Stop。** 回覆和 agent 的思考會即時串流。[**Stop**](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stop)（停止）會取消回合。
- **權限。** 在每種模式下，OAR 都以 *allow once*（允許一次）回應 agent 的每個權限請求。不會詢問你。
- **提問卡片。** 沒有：Grok 的協定沒有辦法向你提問。agent 只能在回覆文字中提問，再等你的下一則訊息。見 [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **中繼模式。** *ask*、*autopilot* 和 *plan* 是以你訊息前面的一行 `[Relay mode: ...]` 送達 agent，在模式變更時加上。沒有任何機制強制執行。見[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#grok)。
- **計畫看板。** 在 *plan* 模式中，當最後的回覆至少有兩行看起來像計畫步驟時，會出現 [**Plan ready for review**](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)（計畫已就緒，待審閱）看板。沒有需要等待的計畫工具。
- **沒有導正。** 回合進行中送出的訊息會排在回合後面等待，傳送按鈕顯示 **Queue**（加入佇列）。見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **OAR 的 agent 工具。** Grok 會從 OAR 附加到每個 Grok session 的小型 MCP 伺服器取得 `preview`，並在有配對的中繼或已開啟 agent session 時取得 `relay_tool`。Grok CLI 把它們命名為 `oar__preview` 和 `oar__relay_tool`。<kbd>0.9.32 新增</kbd> 新對話的第一個提示會等到這個伺服器連上為止，最多 10 秒，所以第一次呼叫不再失敗；CLI 也會完整傳遞最多 65,536 位元組的工具結果，以前它會在 20,000 位元組處截斷，並把其餘部分存成檔案。設定 `OAR_MCP_SERVER=0` 時不會附加這個伺服器：沒有 `relay_tool`，agent 則會被告知如何改為呼叫 preview API。見 [Agent 工具 → 依供應商](https://github.com/oar-sh/oar/wiki/Agent-%E5%B7%A5%E5%85%B7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#by-provider)。Grok 對話也可以被其他 agent [監看](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **附件。** 檔案會以你文字後面的一行 `[Attached file: <path>]` 送達 agent，而不是以內容送達。agent 必須自己讀取檔案。
- **Subagent。** Grok 的 task 或 agent 工具呼叫會顯示為附帶狀態的 [subagent](https://github.com/oar-sh/oar/wiki/Subagent-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 小標籤。<kbd>0.9.46 新增</kbd> Grok 自己啟動的 subagent 會顯示為回合氣泡中的 subagent 執行，以及[任務面板](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#panel)中的列。背景 subagent 的列會在回合結束後保留，直到該 subagent 完成；之後它的主控台和它在 subagent 檢視器中的執行會保存最終輸出，它的結束會像其他背景任務一樣以通知送達。等待 subagent 會在活動中顯示為 *Waiting for N sub-agents*。它們在任務面板中的列沒有 **Stop**：Grok 沒有辦法停止單一 subagent。它們在回合氣泡中的執行和每個執行中的 subagent 一樣顯示 **Stop**；在回合執行期間按下時，Grok worker 會拒絕，按鈕變成 **Stop unavailable**（無法停止），subagent 繼續執行（見[停止 subagent](https://github.com/oar-sh/oar/wiki/Subagent-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stopping)）。關閉 Grok agent 會結束仍未結束的 subagent。
- **背景任務。** <kbd>0.9.12 新增</kbd> [任務面板](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#panel)會列出 agent 開啟、執行超過兩秒的每個終端機，以 **Bash** 列顯示，附有 **Stop** 和顯示其輸出的[主控台](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#console)。當 agent 不再使用該終端機或指令結束時，它就會離開面板。[**Background task timeout**](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#timeout)（背景任務逾時）不適用於 Grok。
- **上下文。** [**🧠** 按鈕](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#dialog)會顯示上一個回合的 token（輸入、快取、輸出）。如果已知模型的視窗大小，還會加上占視窗的百分比。沒有類別。
- **壓縮。** OAR 不為 Grok 設定或顯示自動壓縮，也沒有視窗設定。見[壓縮對話](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#by-provider)。
- **靜默與回合時長上限。** 靜默太久的回合會失敗：沒有任何東西在進行時 120 秒、模型請求期間 300 秒、工具執行期間 30 分鐘。agent 在等待 `relay_tool` 呼叫，或在等待中繼替它執行、且最近 5 分鐘內有輸出的指令時，不計入靜默時間。回合也受 [**Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)（回合最長時間）限制，從提示開始時起算；達到上限的 Grok 回合會失敗，而不是回到佇列。時間窗、如何調整以及上限，請見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。
- **重新啟動之後。** 中繼會儲存 Grok 的 session id，並在 worker 重新啟動時載入該 session。如果 CLI 無法載入，會有一則註記說明，回合則會啟動一個不含先前上下文的新 session。見[重新啟動與繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#by-provider)。
- **用量。** Grok 的回覆沒有用量行；見[用量](#usage)。

<a href="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/grok-subagents.png?v=0.9.46"><img src="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46" alt="OAR 中一段 Grok 對話，回合正在執行：兩行 spawn_subagent 工具呼叫、Waiting for 2 sub-agents，以及回合氣泡中的兩個 subagent 執行；下方開著背景任務面板，兩個 subagent 各為一列，顯示 grok-4.5、Subagent 和執行時間，沒有 Stop"></picture></a>

<a id="usage"></a>

## 用量

Grok 啟用期間，[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#grok)（檢查用量）中會有 **Grok** 卡片。它會顯示：

- **Weekly plan usage**（每週方案用量）：即時的百分比進度條和重設日期，透過 CLI 的登入讀取。沒有 CLI 登入時就沒有這個進度條，卡片會顯示下列估算值。
- **Latest turn**（最近一回合）：費用（估算）、模型、輸入、輸出、快取和推理的 token、花在 API 上的時間和 agent 回合數，以及 **By model (last turn)**（依模型，上一回合）明細。
- **Current cycle (local)**（目前週期，本機）：自上次計費重設以來的估算花費、記錄的回合數和 token，由此中繼上的 Grok 回合加總而來。

卡片附有前往 xAI console 的連結。費用來自 agent 自己的回報，並標示為估算值。

<kbd>0.9.20 新增</kbd> 卡片也有每個分頁都有的 [Tokens 區塊](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tokens)：此中繼的 Grok 回合依今天、本月和全部期間列出，也依模型列出，快取寫入和快取讀取分開。

<a id="allowance"></a>

### 每月額度

Grok 不會向 OAR 回報剩餘點數，所以 OAR 可以拿自己的估算和你提供的預算比較。在 **Grok monthly plan allowance** 下：

| 控制項 | 預設 | 作用 |
|---|---|---|
| **Monthly allowance (USD)**（每月額度，USD） | 空白 | 你的每月預算。設定後，卡片會加上 **Estimated monthly spend**（估算每月花費）量表。空白或 `0` 表示沒有額度。 |
| **Billing resets on day of month**（每月計費重設日） | `1` | 週期開始的日期，1 到 31。 |
| **Save allowances**（儲存額度） | | 儲存這兩個欄位。 |
| **Reset tracked spend**（重設已記錄的花費） | | 確認後，清除目前週期已計算的花費。更換方案或帳戶後使用。 |

<a id="environment"></a>

## 環境變數

在中繼啟動時所用的環境中設定這些變數。

| 變數 | 作用 |
|---|---|
| `GROK_CLI_COMMAND` | 要使用的 Grok 執行檔，取代 `PATH` 上的 `grok`。從面板安裝或更新時會自動幫你設定。未設定時會讀取 `GROK_COMMAND`。session、登入和模型探索會使用它；**Grok CLI** 列則不會。 |
| `OAR_MCP_SERVER` | 設為 `0` 時 OAR 不附加它的 MCP 伺服器，因此 Grok 沒有 `relay_tool`，並以文字形式取得 preview 的說明。 |
| `GROK_MAX_MCP_OUTPUT_BYTES` | <kbd>0.9.32 新增</kbd> CLI 會完整傳遞的工具結果位元組數。除非 worker 的環境中已經有它或 `MAX_MCP_OUTPUT_BYTES`，否則 OAR 會設為 `65536`。 |

靜默時間窗有各自的變數，列在[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)中。

`XAI_API_KEY` 由 Grok CLI 讀取。<kbd>0.9.41 新增</kbd> 中繼只把它傳給 Grok 的 worker，在 tmux 下也一樣；其他 worker 不再收到它。在分頁中儲存的金鑰優先（見[使用哪一種憑證](#credential)）。帳戶列和每週進度條會忽略它。0.9.41 之前，中繼在 tmux 下不把它傳給任何 worker，在沒有 tmux 時則傳給每個 worker。

<a id="limits"></a>

## 限制

- 模型在每個對話中是固定的，換帳戶也只對新的 session 生效。
- 登入只使用裝置碼流程；不提供 CLI 的瀏覽器回呼登入和企業登入。
- 沒有解除安裝按鈕，也無法固定 CLI 版本。

<a id="troubleshooting"></a>

## 疑難排解

失敗的回覆會以 `Error code: relay.<code>.` 結尾；下列代碼是固定不變的部分。

| 問題 | 該怎麼做 |
|---|---|
| **New Chat** 中沒有 Grok | 在 **Settings → Providers → Grok** 中開啟 **Enable Grok for New Chat model selection**。 |
| CLI 列顯示 **Not installed**（未安裝） | 按 **Install**，或把 `grok` 放到中繼的 `PATH` 上，然後重新開啟設定。只設定 `GROK_CLI_COMMAND` 不會改變這一列。 |
| `Grok CLI was not found on PATH`（`relay.grok-cli-missing`） | 在失敗的回覆上按 **Install Grok CLI**。不需要重新啟動中繼。其他任何文字中含有「not found」或「spawn」的失敗也會這樣顯示，所以如果 CLI 已經安裝，請改看 CLI 自己的錯誤訊息。 |
| `Grok authentication failed`（`relay.grok-authentication-failed`） | 在失敗的回覆上按 **Sign in to Grok**，並在瀏覽器中確認代碼。執行中的 session 會保留舊的 token，直到它的 worker 結束；登入後請重新傳送訊息。 |
| 帳戶列顯示 `Not signed in` | 按 **Sign in**。 |
| `Grok login timed out after 600s` | 10 分鐘內沒有人確認代碼。再按一次 **Sign in**。 |
| `Grok login exited with code …` | CLI 拒絕或失敗了；後面的文字是 CLI 最後的輸出。按 **Dismiss**，然後再按一次 **Sign in**。 |
| `Grok model discovery failed. Cached Grok models were kept: …` | 在 **Select Models** 中按 **Refresh**（重新整理）後出現的通知。CLI 沒有在 20 秒內回應，或已登出。請登入，然後關閉再開啟 Grok，或再按一次 **Refresh**。 |
| `Grok model switching requires creating a new Grok conversation` | 模型是固定的。用你要的模型開一個新的 Grok 對話。 |
| `the Grok runtime sent nothing for 120s…`（`relay.grok-turn-stalled`） | 靜默時間窗已用完。請重新傳送訊息。 |
| `grok turn exceeded the 60-minute turn ceiling`（`relay.grok-turn-stalled`） | 已達到 **Max turn duration**。請傳送新訊息，或調高這個設定。 |
| `System note: the previous Grok session could not be restored…` | CLI 無法載入儲存的 session。回合已在沒有先前上下文的情況下重新開始。 |
| agent 提問後沒有任何反應 | Grok 沒有提問卡片。請在輸入區中回答。 |
| `Error code: relay.grok-turn-error` | CLI 回報的其他任何錯誤，錯誤代碼前面是它自己的文字。請重新傳送訊息；如果一再發生，請檢查中繼機器上的 CLI。 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/providers/grok/">oar.sh/zh-tw/docs/providers/grok/</a> 的副本。在此處所做的變更會被覆寫。</sub>
