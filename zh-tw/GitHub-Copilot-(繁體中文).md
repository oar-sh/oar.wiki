<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/GitHub-Copilot) · [Deutsch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

GitHub Copilot 使用中繼主機上已登入的 Copilot CLI。<kbd>0.9.30 新增</kbd> 它和其他供應商一樣有開關：已在使用中的中繼會讓它保持開啟，新的中繼只有在已安裝 Copilot CLI 且它已執行過一次時才會一開始就開啟它（見[開啟與關閉 Copilot](#switch)）。每個對話都在一個無介面 worker 中執行，跑在 Copilot CLI 隨附的 SDK 上。它提供導正、[背景任務面板](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#panel)和[多選提問](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#several)。

使用你自己金鑰的 OpenAI 和 OpenAI Image 也在同一個 worker 上執行，所以本頁關於 CLI 和 worker 的部分同樣適用於它們。它們的金鑰和模型請見 [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 頁面。

<a id="needs"></a>

## 你需要什麼

- **中繼主機上已登入的 Copilot CLI。** 從 [**Settings → Providers → Copilot**](#install)（設定 → 供應商 → Copilot）安裝，或用 `npm install -g @github/copilot` 安裝，然後在中繼主機的終端機中執行一次 `copilot` 並登入。你的 GitHub 帳戶需要有包含 Copilot CLI 的 Copilot 方案。OpenAI 和 OpenAI Image 對話需要已安裝並執行過一次的 CLI，但不必登入。
- **Copilot CLI 1.0.113 或更新版本。** <kbd>0.9.33 新增</kbd> Copilot SDK 在 1.0.113 中改變了 session 的設定方式，OAR 只支援新的這種方式。使用較舊的 CLI 時，Copilot、OpenAI 或 OpenAI Image 的一個回合會失敗，顯示 *The installed Copilot SDK … is older than 1.0.113, which this OAR needs. Update the Copilot CLI …*，模型清單和 session 匯入也會因同樣的訊息而停止。請在 [**Settings → Providers → Copilot**](#install) 中用 **Update**（更新）更新，或在中繼主機上執行 `copilot update`，然後再傳送一次；不必重新啟動中繼。
- **不必重新啟動中繼。** <kbd>0.9.28 新增</kbd> 每次 Copilot、OpenAI 或 OpenAI Image 對話的 worker 啟動時，中繼都會尋找 CLI 的 runtime，所以在中繼執行期間安裝或更新的 CLI，下一個對話就會用到。
- **已登入的 GitHub CLI（`gh`）**（選用），只供 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#copilot)（檢查用量）中的 Copilot 卡片使用。也可以改用 `GH_TOKEN` 或 `GITHUB_TOKEN` 中的 token。

<a id="install"></a>

### 從設定安裝與更新 CLI <kbd>0.9.28 新增</kbd>

在 [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#copilot) 的頂端，**GitHub Copilot CLI** 列會顯示 CLI 是否已安裝、它的版本和所在位置。它的按鈕依狀態而定：

| 按鈕 | 何時出現 | 作用 |
|---|---|---|
| **Install**（安裝） | 找不到 CLI | 請你確認，並列出指令和它要寫入的資料夾。在 Linux 和 macOS 上，它會執行 GitHub 的安裝腳本（`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`），並把 `copilot` 放進 `~/.local/bin`。在 Windows 上，它會執行 `npm install -g @github/copilot`。 |
| **Update**（更新） | 找到 CLI | 請你確認，然後執行 `copilot update`。 |
| **Cancel**（取消）/ **Dismiss**（關閉） | 執行期間 / 執行結束後 | 停止執行 / 清除結果。 |

- **只安裝經過驗證的下載。** 在 Linux 和 macOS 上，除非腳本已用版本的總和檢查碼檔案核對過下載內容，否則什麼都不會安裝。為此中繼主機需要 `sha256sum` 或 `shasum`。如果沒有做這項核對，安裝就會失敗，先前的 `copilot` 維持原樣。在 Windows 上，npm 會用 registry 的完整性雜湊核對套件。
- **不用終端機，不改設定檔。** 腳本在沒有終端機的情況下執行，所以絕不會要求修改你的 shell 設定檔。即使 `~/.local/bin` 不在你的 `PATH` 中，中繼也會在那裡找到 `copilot`。
- **第一次執行。** SDK 要在 CLI 第一次執行後才會存在。安裝或更新後，中繼會執行一次 `copilot --version`，這會解開 CLI，可能要花好幾秒；要在那之後找到 SDK，這次執行才算完成。在那之後開始的 Copilot 對話就會用到它。
- **用其他方式安裝的副本。** `copilot update` 寫入的是你的使用者快取，絕不會寫入 CLI 的安裝資料夾，所以 **Update** 對用 npm、Homebrew 安裝或裝在系統資料夾中的 CLI 也有效。這類副本無法從面板重新安裝或移除；該列會說明這一點。不在中繼的 `PATH`、`~/.local/bin`、`/usr/local/bin`，或 Windows 上 `%APPDATA%\npm` 中的 `copilot`，會顯示為未安裝，而 **Install** 會再加裝一份副本，與它共用登入和快取。
- **在終端機中登入。** 面板不會替你登入。請在中繼主機的終端機中執行一次 `copilot`，並依照它的登入流程操作。

輸出會以 **Install log**（安裝記錄）串流顯示在面板中，在其他裝置上也看得到。另見[安裝或更新供應商的 CLI](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cli)。

<a id="finding"></a>

### OAR 如何找到 CLI

worker 驅動的是 Copilot CLI 隨附的 runtime：位於 CLI 某個版本資料夾中的 `copilot-sdk` 資料夾。中繼不會為 Copilot 下載任何東西。它會搜尋下列資料夾，並採用找到的最新版本：

| 系統 | 資料夾 |
|---|---|
| Linux | `~/.cache/copilot/pkg`、`~/.copilot/pkg`，然後是 `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`、`~/.copilot/pkg`，然後是 `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg`，然後是 `~/.copilot/pkg` |

在 Linux 上，如果你設定了 `XDG_CACHE_HOME` 和 `XDG_DATA_HOME`，這些資料夾會隨之改變。設定 `COPILOT_PKG_DIR` 可以增加一個要搜尋的資料夾，設定 `COPILOT_SDK_PATH` 則可以直接指定 runtime 的 `copilot-sdk` 目錄。0.9.28 之前，中繼在 macOS 上搜尋的是 `~/Library/Application Support/copilot/pkg`，但 CLI 並不把版本放在那裡。

如果什麼都找不到，worker 就不會啟動，回合會失敗，並顯示一則列出已搜尋資料夾的訊息：

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## 開啟與關閉 Copilot <kbd>0.9.30 新增</kbd>

[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#copilot)（設定 → 供應商 → Copilot）最上方的 **Enable GitHub Copilot**（啟用 GitHub Copilot）會開啟和關閉這個供應商，就像其他供應商的開關一樣。它下方的一行文字會說明目前是哪一種狀態：

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **更新到 0.9.30 之後**，已在使用中的中繼（有對話，或有你做過的設定）會讓 Copilot 保持開啟。什麼都不會改變。
- **新的中繼**只在第一次啟動時決定一次：已安裝 Copilot CLI 且它已執行過一次（也就是它的版本資料夾已解壓縮到 CLI 的[套件快取](#finding)中，`copilot --version` 就會做到這點）就開啟，否則關閉。`COPILOT_SDK_PATH` 不算在內。之後才安裝 CLI 不會把它開啟；這時 CLI 那一列會顯示 *Switch Copilot on above to use it.*（請在上方開啟 Copilot 以使用它。）在這裡開啟它就夠了。
- <kbd>0.9.31 新增</kbd> 如果在 0.9.31 或更新版本的某次啟動時，讓使用中的中繼保持 Copilot 開啟的**資料庫更新失敗**，Copilot 會保持關閉，直到之後某次啟動套用了這項更新，或你在這裡開啟它；中繼的記錄會寫出 *migration 0043 failed*。在這段期間，不會依據 CLI 來決定開關。
- **開啟它**時，會重新讀取 Copilot 的模型清單。

Copilot 關閉期間：

- 它不會出現在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#provider) 中，它的模型會從模型清單和 [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#select-models) 中消失，[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#copilot) 也沒有 Copilot 分頁。
- 中繼不會[匯入 Copilot session](#import)，也不會讀取 Copilot 的模型清單，無論是在啟動時或安裝 CLI 之後。
- Copilot 對話會保留歷史記錄，但不接受訊息。輸入區會鎖定，並顯示 *Copilot is switched off on this relay. Switch it on in Settings → Providers → Copilot to continue this chat.*（此中繼上的 Copilot 已關閉。請在 Settings → Providers → Copilot 中開啟它，以繼續這個對話。），按鈕則顯示 **Copilot settings**（Copilot 設定）。agent 的 `send` 會以 `409 COPILOT_SWITCHED_OFF` 被拒絕。以其他方式（排程、中繼事件、計畫卡片的動作、繼續執行的回合）排入佇列的訊息，或已經排入佇列的訊息，都會失敗，並附上相同的建議和 **Copilot settings** 按鈕。開啟 Copilot 後再傳送一次訊息；不會有任何東西被移到其他供應商。
- 關閉期間不會啟動任何 Copilot worker：中繼啟動時不會，取消封存 Copilot 對話時不會，手動啟動時也不會，手動啟動會以 `409 COPILOT_SWITCHED_OFF` 被拒絕。該對話中等待的訊息會改為失敗，並附上開關的說明。<kbd>0.9.31 新增</kbd> 這也適用於開關關閉前剛收到的訊息；中繼在更新後替換的 Copilot worker 會被停止，不會再次啟動。
- <kbd>0.9.31 新增</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#delete) 會移除 Copilot 對話而不啟動 Copilot：它的 session 會留在 Copilot CLI 的 session 資料夾中。從 Copilot 重新載入對話的歷史記錄會被拒絕，並說明原因。
- <kbd>0.9.31 新增</kbd> 在 Copilot 對話中使用 [`/compact`](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#refused) 會被拒絕，並說明原因；不會建立或封存任何東西。壓縮其他供應商上的對話不受影響。
- 沒有開啟任何對話時，輸入區不會自行開始對話：它的按鈕顯示 **New chat**（新對話），會開啟 New Chat，讓你在那裡選擇供應商。
- 0.9.30 或更新版本上的[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)和它們的 agent 會把 Copilot 視為尚未設定。仍在 0.9.29 上的中繼會把它列為已設定，但以 Copilot 進行的 [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#create-session) 一樣會被拒絕，也不會建立任何東西。

[OpenAI 和 OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 保有自己的開關。它們需要已安裝 Copilot CLI，但不需要 Copilot 的開關或它的登入。缺少 CLI 時，**OpenAI** 子分頁會顯示 *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is needed.*（需要 GitHub Copilot CLI：OpenAI 對話在它的 worker 中執行。不需要登入 Copilot。），並附有 **Install**（安裝）按鈕。

<a id="worker"></a>

## Copilot 如何執行

每個 Copilot 對話在中繼主機上都有自己的 worker 處理程序，在沒有終端機的情況下驅動 Copilot CLI 的 runtime。在它上面你可以使用：

- <kbd>0.9.3 新增</kbd> [**Steer**](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#sending)（導正）：回合進行中送出的訊息會進入執行中的回合。當提問卡片或核准開啟、回合正在壓縮，或工具呼叫正在執行時，按鈕會顯示 **Queue**（加入佇列）。
- <kbd>0.9.3 新增</kbd> 輸入區[任務面板](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#panel)中的背景 agent 和分離的 shell，每個都有可用的 **Stop**（停止）。回覆上的 **Stop** 只會結束回覆；背景 agent 會繼續執行，各有自己的 **Stop**。
- <kbd>0.9.3 新增</kbd> 多選提問：模型可以把提問標示為多選，選擇卡片也有 **Select several**（多選）開關。卡片會等待回答 8 小時。
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 是一個工具。至於 [`preview`](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，agent 會被告知如何呼叫中繼的 preview API。
- 原生的 plan 和 autopilot 模式：*plan* 會拒絕任何非唯讀的動作，*ask* 會在每個這類動作前詢問。見[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- 上下文視窗用到 80% 時於背景壓縮，到 95% 時進行阻擋式壓縮。見[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- 靜默監看：靜默 120 秒、模型請求期間 300 秒、工具執行期間 30 分鐘後讓回合失敗。見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。
- **Check Usage** 的 Copilot 卡片上的 **Last SDK worker turn**（SDK worker 的上一回合）。

worker 沒有終端機（TUI）畫面，也沒有內建的 Copilot CLI 斜線指令。它的輸出寫入[記錄資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#logs)中自己的 `worker-<session>.log`。

<a id="settings"></a>

## 設定

**Settings → Providers → Copilot** 中有 <kbd>0.9.30 新增</kbd> **Enable GitHub Copilot**（見[開啟與關閉 Copilot](#switch)）和 **GitHub Copilot CLI** 列，見[從設定安裝與更新 CLI](#install)。0.9.28 之前，這裡還有 **Copilot engine**（Copilot 引擎）下拉選單和 **Save Copilot settings**（儲存 Copilot 設定）；見 [0.9.28 移除的項目](#removed)。

其他會影響 Copilot session 的設定在別處：

| 設定 | 預設 | 對 Copilot 的影響 |
|---|---|---|
| [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#timeout)（設定 → 一般 → 背景任務逾時） | 4 小時 | 回覆結束後，僅剩背景 agent 和分離的 shell 時，session 還能繼續執行多久。時間到就會停止它們。0 表示沒有上限；最大值是 10 小時。 |
| [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)（設定 → 一般 → 回合最長時間） | 60 分鐘 | 一個回合在中繼將它重新排入佇列之前，最多能執行多久。 |

<a id="models"></a>

## 模型

中繼啟動幾秒後，會從已安裝的 Copilot CLI runtime 讀取模型清單。每個模型都會顯示 runtime 回報的 reasoning effort 等級和上下文視窗。清單以 `auto` 開頭，接著依廠商分組（OpenAI、Anthropic、Google、xAI、Microsoft、Azure OpenAI、Moonshot AI，其餘依字母順序），各組中最新的版本排在前面。

在第一次探索之前，新的中繼會提供 `gpt-5.4`、`gpt-5.4-mini`（預設）、`gpt-5.3-codex`、`claude-sonnet-4.6` 和 `claude-haiku-4.5`。

<kbd>0.9.25 新增</kbd> runtime 也會列出圖片模型 `gpt-image-*` 和 `dall-e-*`，但它無法執行這些模型。它們不會出現在 Copilot 的清單中；以這類模型開始的 Copilot 對話，或切換到這類模型的 Copilot 對話，都會被拒絕，並顯示 `"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` 圖片要在 [OpenAI Image 對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)中產生。

在對話的 `︙` 選單中用 [**🤗 Select Models → Copilot**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#select-models)（選擇模型 → Copilot）選擇哪些模型要出現在輸入區，然後按 **💾 Save enabled models**（儲存已啟用的模型）。**Refresh**（重新整理）會重新讀取清單。如果清單看起來過時了，請按 **Refresh**。

<a id="usage"></a>

## 用量

- **在回覆下方**，Copilot 回合會顯示它用了多少：`+N` 是點數，括號中是占你每月方案的比例，另有 `month N% left`。`stale` 標記表示該回合的數字無法更新。只有 Copilot 回合有這一行；其他供應商（包括 OpenAI）不使用 Copilot 點數。
- **在標題列中**，session 行會加總整個對話的用量，例如 `Session: 1.25 AIC used`。
- **在 Check Usage 中**，從 `︙` 選單開啟 [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#copilot)，選擇 Copilot 分頁即可查看即時配額（AI 點數或進階請求、對話和方案）。它會加上 **Last SDK worker turn**：該回合實際花費的點數、token 和模型呼叫次數。這些是單一回合的數字，不是累計總數，這個區塊會在七天後消失。
- <kbd>0.9.20 新增</kbd> **Token**：Copilot 分頁也有每個分頁都有的 [Tokens 區塊](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tokens)：此中繼的 Copilot 回合依今天、本月和全部期間列出，也依模型列出，快取寫入和快取讀取分開。使用你自己 OpenAI 金鑰的回合自成一組，即 **Tokens — own OpenAI key**（token，自有 OpenAI 金鑰）。
- <kbd>0.9.28 新增</kbd> **圖表。** Copilot 不回報每個回合的費用，所以這個分頁的[圖表](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#charts)顯示 **Daily tokens**（每日 token）和 **Where the tokens go**（token 用在哪裡），另有一組是你自己的 OpenAI 金鑰的。

Copilot 卡片透過 `gh` 讀取你的帳戶。如果你不使用 `gh`，請在中繼的環境中設定 `GH_TOKEN` 或 `GITHUB_TOKEN`。

<a id="import"></a>

## 匯入你已有的 session

中繼啟動時，會匯入主機上儲存的 Copilot session，讓它們連同歷史記錄出現在[你的清單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#import)中。它透過已安裝的 Copilot runtime 讀取這些 session。如果無法使用 runtime，匯入會回報失敗。中繼不會從檔案自行推測。<kbd>0.9.30 新增</kbd> Copilot 關閉期間，不會匯入任何內容。

刪除這類 session 只會把它隱藏起來：Copilot CLI 自己的 session 仍會保留，因為它從來不是由中繼執行的。

<kbd>0.9.28 新增</kbd> 刪除中繼執行過的 Copilot、OpenAI 或 OpenAI Image 對話時，也會刪除它的 Copilot CLI session，只試一次。如果刪除失敗，對話照樣會被刪除，中繼記錄會寫著 *[delete] Copilot session … was not deleted: …*，該 session 的狀態則留在 `~/.copilot/session-state/` 下。不會重試。

<a id="environment"></a>

## 環境變數

在中繼處理程序的環境中設定這些變數，然後重新啟動中繼。

| 變數 | 作用 |
|---|---|
| `COPILOT_SDK_PATH` | Copilot CLI runtime 的 `copilot-sdk` 目錄，取代套件快取中最新的那一個 |
| `COPILOT_PKG_DIR` | 額外一個用來搜尋 runtime 的套件快取 |
| `GH_TOKEN`、`GITHUB_TOKEN` | 供 **Check Usage** 中 Copilot 卡片使用的 GitHub token，取代 `gh auth token` |

<a id="limits"></a>

## 限制

- 沒有可以連接的終端機。
- 中繼會在讓回合失敗之前給予以下的靜默時間：沒有任何東西在執行時 2 分鐘、模型請求期間 5 分鐘、工具執行期間 30 分鐘。正在等待提問卡片的回合絕不會被視為卡住。時間窗請見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。
- 使用你自己金鑰的 OpenAI 對話在同一個 worker 上執行，但花的是你的金鑰，所以它的回合沒有 Copilot 用量行。

<a id="removed"></a>

## 0.9.28 移除的項目

- **擴充功能引擎**，以及 **Copilot engine** 下拉選單和 **Save Copilot settings**。Copilot 只在上面說明的 worker 上執行。原本設為 Extension（擴充功能）的中繼會改在 worker 上執行，並在啟動時於記錄中說明一次。更新後仍在執行的舊引擎 Copilot CLI session 不會再收到任何回合；它的對話收到下一個回合時，它就會被停止。更新前載入的頁面在重新載入前仍會顯示這個下拉選單，變更它會顯示 *Failed to update Copilot settings*。
- **找不到 SDK 時改用擴充功能引擎的備援。** 這種中繼在安裝 CLI 並執行一次之前，都沒有 Copilot 可用。
- **`oar copilot`**，也就是附帶中繼的 Copilot 終端機 session。請用 `oar start` 或服務啟動中繼；見 [`oar copilot`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#copilot)。
- **Copilot session 的終端機畫面**和 **🖥️ Inspect tmux console**（檢視 tmux 主控台）；見 [tmux 主控台](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tmux)。
- 輸入區中的 **Copilot CLI 斜線指令**，以及把你自己的 Copilot CLI session 接到對話上的功能。

<a id="troubleshooting"></a>

## 無法正常運作時

| 發生的狀況 | 原因與處理方式 |
|---|---|
| Copilot、OpenAI 或 OpenAI Image 對話失敗，顯示 *Copilot SDK not found* | 中繼在訊息列出的資料夾中找不到 Copilot CLI 的 runtime。在 [**Settings → Providers → Copilot**](#install) 中按 **Install** 或 **Update**，它們也會執行一次 CLI；或用 npm 安裝後執行 `copilot --version`。然後再傳送一次；不必重新啟動中繼。 |
| <kbd>0.9.33 新增</kbd> 一個回合失敗，顯示 *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* | 中繼主機上的 Copilot CLI 比 1.0.113 舊。更新它（設定中的 [**Update**](#install)，或 `copilot update`），然後再傳送一次。請見[你需要什麼](#needs)。 |
| Copilot CLI 更新後，對話馬上就失敗 | SDK 是在中繼自己的 Node.js 上執行 CLI 的 runtime。請確認它的版本夠新，符合該 CLI 版本的需求。 |
| **Install** 失敗，顯示 *did not check the download against its checksum file* 或 *neither sha256sum nor shasum is installed* | 中繼只安裝經過腳本驗證的下載。請在中繼主機上安裝 `sha256sum`（coreutils）或 `shasum`，或等 GitHub 有回應時再試一次。先前的 `copilot` 會維持原樣。 |
| 回覆說 Copilot runtime 無法驗證身分 | 在中繼主機上執行 `copilot` 並登入，然後重新傳送訊息。 |
| 回覆說 GitHub Copilot 在這個計費時段已沒有 AI 點數 | 方案額度已用完。開啟 **Check Usage** 查看重設時間，等重設後再試，或把對話改用其他供應商。中繼不會自動重試這種情況。 |
| <kbd>0.9.30 新增</kbd> Copilot 對話顯示 *Copilot is switched off on this relay* | Copilot 的開關是關閉的。在 [**Settings → Providers → Copilot**](#switch) 中開啟它，然後重新傳送訊息。在新的中繼上，如果第一次啟動時沒有安裝 CLI，或它還沒有執行過一次，Copilot 一開始就是關閉的。 |
| <kbd>0.9.30 新增</kbd> **New Chat** 中沒有 Copilot | Copilot 已關閉；見[開啟與關閉 Copilot](#switch)。 |
| `oar copilot` 說這個指令已被移除 | Copilot 在中繼的網頁中執行。請用 `oar start` 啟動中繼。 |
| 模型清單過時或不正確 | **🤗 Select Models → Refresh**（選擇模型 → 重新整理）。 |
| 回覆下方沒有用量行 | 只有 Copilot 回合會記錄用量行。 |

agent session、中繼模式和其他與供應商無關的行為，都依 [session](https://github.com/oar-sh/oar/wiki/Session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 和 [agent 協作](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)相關頁面的說明運作。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/providers/github-copilot/">oar.sh/zh-tw/docs/providers/github-copilot/</a> 的副本。在此處所做的變更會被覆寫。</sub>
