<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/config.json) · [Deutsch](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

`config.json` 是中繼自己的設定檔：它的連接埠、誰可以連到它、決定回合何時算是卡住的計時器，以及選用的 tunnel 和[預覽通道](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。`oar setup` 會建立這個檔案。setup 沒有詢問的項目，都要你手動編輯。

你在網頁介面中設定的大部分內容都不在這個檔案裡。見[網頁介面與環境中的設定](#ui-and-env)。

<a id="location"></a>

## 檔案在哪裡

| 安裝方式 | 路徑 |
|---|---|
| macOS、Linux 和 WSL 上的全域安裝 | `~/.oar/config.json` |
| Windows 上的全域安裝 | `%APPDATA%\oar\config.json` |
| 設定了 `OAR_STATE_ROOT` 的全域安裝 | 該資料夾中的 `config.json` |
| Git 檢出 | 檢出目錄中的 `server/config.json` |

`OAR_STATE_ROOT` 會搬移全域安裝的整個狀態資料夾（設定檔、資料和記錄）；見 [OAR 把檔案放在哪裡](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#files)。

`COPILOT_WEB_RELAY_CONFIG` 可以讓中繼使用某一個檔案，不論它放在哪裡，但只適用於不透過 `oar` 自己的啟動器、而是用 `node server/server.js` 啟動中繼的情況。`oar setup`、`oar start`、`oar restart` 和服務一律使用該安裝自己的 `config.json`，不管這個變數怎麼寫。見[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

中繼會讓這個檔案只有擁有者能讀取（macOS 和 Linux 上的模式為 `0600`）。<kbd>0.9.27 新增</kbd> 它不含 token：中繼只保存 token 的雜湊，放在資料目錄的 `relay-secrets.json` 中（見[中繼 token](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relay-token)）。舊版本的檔案副本仍以明文含有 token：請像對待密碼一樣對待這樣的副本。

<a id="writers"></a>

## 由誰寫入

- **`oar setup`** 會寫入 `localhostOnly` 和 `port`，其他每個 key 都維持原樣。它建立的檔案，或缺少這些 key 的檔案，還會加上 `pollIntervalMs`、`processingTimeoutMs`（`600000`）和 `conversationSessionMode`。見 [`oar setup`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup) 和[首次執行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)。
- **中繼**在你從 **Settings**（設定）安裝或更新供應商 CLI 時會寫入 `cliBinaries`。它只會改動這個 key。如果它無法把檔案讀成 JSON，就會拒絕寫入，只在執行中的處理程序內保留這個綁定。
- **中繼**在啟動時若找不到檔案，會建立一個，內容為連接埠 `3333`、`localhostOnly: true`、`pollIntervalMs` 和 `conversationSessionMode`。<kbd>0.9.28 新增</kbd> 它不再移除舊版本留下的 `features` key（見[已淘汰、被忽略與內部使用的 key](#legacy)）。
- **你**，用任何文字編輯器。

<a id="editing"></a>

## 手動編輯

這個檔案是一個 JSON 物件。你省略的 key 會採用預設值，而像 `previews` 這樣的巢狀區塊會整個一起讀取。編輯後請重新啟動中繼：**中繼只在啟動時讀取一次這個檔案**。你儲存檔案時，執行中的中繼所持有的設定都不會改變。用 `oar restart`（全域安裝）重新啟動，或在對話的 [`︙` 選單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)中用 **🌄 Restart web relay**（重新啟動網頁中繼）。

- **不認得的 key** 會被忽略並保留。setup 和中繼自己的寫入都會把它留在原處。
- **無效的 JSON** 不會讓中繼停止。中繼會記錄 `Failed to read config.json, using defaults.`，並以預設值執行：連接埠 3333 和僅限本機。<kbd>0.9.27 新增</kbd> token 不受影響：它不在這個檔案中。第二個讀取者——選擇資料目錄的那一個——會退回預設資料夾。中繼不會動到損壞的檔案。
- **錯誤的值**會逐個 key 處理。下方的預設值，就是計時器或上限缺少或無法使用時中繼採用的值。tunnel 和預覽通道會保持關閉並記錄原因；中繼本身會繼續執行。
- **命令列優先於檔案**，僅限該次執行：`node server/server.js` 上的 `--port <number>` 會覆寫 `port`，而且絕不會存入檔案。不是 1 到 65535 之間數字的 `--port` 會被忽略並發出警告。<kbd>0.9.27 新增</kbd> `--token <value>` 只在第一次啟動、尚未存有任何 token 時才會被讀取，並成為中繼 token；之後它會被忽略並發出警告。

> [!WARNING]
> **不要對不是有效 JSON 的檔案執行 oar setup**
>
> `oar setup` 會把無法解析的檔案視為不存在。接著它會寫一個新的 `config.json` 覆蓋舊檔，舊檔中其他每個 key 都會遺失。請先修好 JSON。手動編輯檔案前，先保留一份副本。

<a id="network"></a>

## 網路與存取

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `authToken` | 字串 | 無 | <kbd>0.9.27 新增</kbd> 已移除。啟動時若在這裡發現一個（來自舊版本，或手動放回的），它會以雜湊形式移入 `relay-secrets.json`，並從檔案中移除；手動放回的會被回報為 *The relay token was changed outside OAR*。見[中繼 token](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relay-token)。 |
| `port` | 數字 | `3333` | HTTP 和 WebSocket 連接埠，1 到 65535 之間的整數。 |
| `localhostOnly` | 布林值 | `true` | `true` 會把中繼綁定到 `127.0.0.1`，只有本機能連到它。其他任何值，包括 `false`、`null`、`1` 和 `"yes"`，都會綁定到所有介面（`0.0.0.0`），讓你的區域網路能連到它。只有 `true` 和文字 `"true"`（不分大小寫）算是開啟；只有在缺少這個 key 時才套用預設值。它不影響下方的 tunnel。 |
| `remotePath` | 字串 | `""` | 路徑前綴，用於[反向 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 在子路徑下提供中繼時，例如 `/oar`。開頭會補上斜線，結尾的斜線會被移除。中繼會從傳入的請求中拿掉這個前綴，並把它放進登入 cookie 的路徑、socket 路徑，以及檔案和[分享連結](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的位址中。 |
| `trustProxy` | Express 的 `trust proxy` 值 | `"loopback"` | 哪些 proxy 可以設定中繼所採信的 `X-Forwarded-*` 標頭。用戶端位址（速率限制、[登入鎖定](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#protections)、[分享存取紀錄](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#access-log)）以及新分享連結的主機和協定都是透過它讀取，所以直接連線的用戶端無法偽造。<kbd>0.9.27 新增</kbd> 登入 cookie 是否標記為 `Secure` 也是如此：在終止 HTTPS 的 proxy 後面時，只有當這裡信任該 proxy，且它傳送 `X-Forwarded-Proto: https` 時才會標記。預設值適合同一台機器上的 proxy 或 tunnel。當另一台主機上的 proxy 轉送到中繼時，請使用跳數（`1`）、位址或子網路（`"10.0.0.0/8"`），或它們的清單（[反向 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#trustproxy)）。 |
| `allowedOrigins` | 字串陣列 | `[]` | <kbd>0.9.11 新增</kbd> 除了中繼自己的來源之外，即時 Socket.IO 連線另外接受的瀏覽器來源（協定、主機，以及非預設的連接埠，例如 `"https://relay.example.com"`），<kbd>0.9.27 新增</kbd> 這些來源也可以用登入 cookie 進行寫入。proxy 會改寫 `Host` 標頭時需要設定。見[反向 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allowedorigins)。 |
| `publicHostnames` | 字串陣列 | `[]` | 連到中繼本身的主機名稱。預覽通道會拒絕位於其中之一（以及 `localhost` 和 `127.0.0.1`）的 `previews.publicBaseUrl`，這樣被預覽的應用程式永遠不會和中繼共用登入 cookie。 |
| `tunnelMarkerHeaders` | 字串陣列 | `[]` | [tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 邊緣節點加到流量上的額外標頭名稱。帶有 `cf-ray` 或其中任一標頭的請求無法到達 session worker 路徑（你自己的 agent 的 worker 所使用的 socket，它們只在本機上執行）。`cf-ray` 一律在清單上。也可以用逗號分隔的字串。環境變數 `COPILOT_TUNNEL_MARKER_HEADERS`（以逗號分隔）中的名稱會加到這些名稱上；這裡的空清單並不會關閉它們。 |
| `pushVapidSubject` | 字串 | `mailto:copilot-remote@example.com` | 中繼在 Web Push 請求中傳給推播服務的聯絡位址（[通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。請設定成你自己的 `mailto:` 位址。 |
| `sharedPresenceMaxPerConversation` | 數字 | `200` | 一個[分享對話](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#watchers)連結最多計入的即時觀看者數。至少為 1。達到上限時，閒置最久的觀看者會被移除以騰出空間。 |
| `sharedPresenceMaxGlobal` | 數字 | `5000` | 總共最多計入的即時分享連結觀看者數，規則相同。絕不會低於每個對話的上限。 |

關於第一次連線、token 和區域網路存取，見[首次執行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="turns"></a>

## 回合與計時器

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `processingTimeoutMs` | 數字，毫秒 | `600000` | 回合可以多久沒有收到 worker 的任何活動跡象，之後中繼就會把它放回佇列。這不是回合長度的上限。0 或更小的值會使用預設值。見[回合卡住時](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。 |
| `maxRequeueRetries` | 數字 | `5` | 一則訊息最多可以嘗試幾次，之後就永久失敗。至少為 1。見[重新排入佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#requeue)。 |
| `openaiImageGenerateTimeoutMs` | 數字，毫秒 | `180000` | <kbd>0.9.25 新增</kbd> [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-failures) 回合等待 OpenAI 產生新圖片的時間，包括預覽的串流；逾時後會再試一次，然後放棄。大於 `300000` 時，Node 的 HTTP 用戶端可能會先結束請求：它最多等待 5 分鐘接收回應的標頭。0 或更小的值會使用預設值。在中繼啟動時讀取。 |
| `openaiImageEditTimeoutMs` | 數字，毫秒 | `300000` | <kbd>0.9.25 新增</kbd> 編輯時的相同設定：也就是帶有附加圖片或生成圖片的回合。 |
| `contextIndicatorMode` | `"default"` 或 `"bar"` | `"default"` | 輸入區如何以沿著上緣的一條線顯示[上下文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#indicator)的填滿程度。`default` 是一條全寬的線，顏色隨上下文填滿從綠色變成紅色。`bar` 是同一條線，從左邊延伸到已使用的上下文比例。其他任何值（不分大小寫）都視為 `default`。 |

回合最長時間、背景任務逾時和停滯監看不在這裡：見[回合卡住時](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。

<a id="restart"></a>

## 重新啟動與關閉

這裡沒有任何 key 會影響中繼自己的重新啟動（[**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)、`oar restart`）；見[重新啟動與繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

0.9.28 之前，`restartShutdownTimeoutMs`、`restartGracefulTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartReadyCooldownMs`、`restartMaxAttempts` 和 `restartRetryBackoffMs` 用來調整 session 的 Copilot CLI 的重新啟動，而只有已移除的擴充功能引擎會用到。現在它們會被忽略，不會有警告；你可以刪除它們。

<a id="memory"></a>

## 記憶體 <kbd>0.9.19 新增</kbd>

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `heapLimitMb` | 數字，MB | RAM 的 60%，2,048 到 8,192 | 中繼的堆積上限，為至少 512 的整數。啟動中繼的每種方式都會讀取它：`oar start`、systemd 服務和 Windows 自動啟動。從下次啟動起生效。不是整數或小於 512 的值會被忽略，並在記錄中留下一行；超過機器 RAM 或容器記憶體限制的值會被降到該大小。`NODE_OPTIONS` 中的 `--max-old-space-size`，或啟動 `server.js` 的 `node` 指令列上的該參數，優先於它。見[中繼記憶體耗盡](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#out-of-memory)。 |

<a id="workspace"></a>

## Workspace 與資料

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `workspaceRootAllowList` | 字串陣列 | 未設定 | [對話可以在其中開始](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder)的絕對資料夾，以及其中的所有內容。未設定或為空時，允許任何現有的資料夾。不是現有資料夾的項目會被記錄並排除。設定了環境變數 `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` 時，以它為準。見[限制對話可以在哪裡開始](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allow-list)。 |
| `pipelineRoot` | string | 未設定 | <kbd>0.9.45 新增</kbd> [管線資料夾](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder)：一個現有資料夾的絕對路徑（例如 `/home/dev/pipelines`；在 Windows 上需有磁碟機代號或網路共用）。管線的 script 步驟、含預留位置的執行者工作資料夾和鏡像檔案必須位於其中，而不是 workspace 根目錄中。未設定時為 workspace 根目錄。**Settings → Security → Pipeline folder**（設定 → 安全性 → 管線資料夾）會寫入它並立即套用；手動編輯會在下次啟動時讀取。設定了環境變數 `COPILOT_PIPELINE_ROOT` 時，以它為準。 |
| `dataDir` | 字串 | 伺服器旁的 `data/` | 資料庫和中繼鎖定檔所在的位置，以及 <kbd>0.9.17 新增</kbd> `deepseek-claude`，即 [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder-and-session) 對話的 Claude Code 狀態。相對路徑從存放 `config.json` 的資料夾算起。上傳的檔案會跟著它放進其中的 `uploads/`；只有使用伺服器旁預設 `data/`、且沒有 `COPILOT_WEB_RELAY_DATA_DIR` 的中繼，才會把它們放在伺服器旁的 `uploads/`。設定了 `COPILOT_WEB_RELAY_DATA_DIR` 時，以它為準。`oar start`、`oar restart` 和 Linux systemd 服務一律會設定它（設為 `~/.oar/data`、`%APPDATA%\oar\data` 或你自己的值），所以對以這些方式啟動的中繼，這個 key 沒有作用。它是給直接啟動的檢出目錄用的。Windows 開機啟動器只固定設定檔，不固定這個變數。 |

<a id="db-backups"></a>

## 資料庫備份 <kbd>0.9.20 新增</kbd>

中繼會在每個新版本第一次啟動時、執行遷移之前備份它的資料庫；見[備份](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。這些 key 位於同一個物件 `dbBackups` 中：

```json
{
  "dbBackups": { "enabled": true, "keep": 2 }
}
```

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `dbBackups.enabled` | 布林值 | `true` | `false` 會停止新版本啟動時的備份。`oar backup` 仍然可用。`true` 或 `false` 以外的任何值都會當作 `true` 使用，並在記錄中寫下一行。 |
| `dbBackups.keep` | 數字 | `2` | 保留多少份中繼自己的備份，為至少 1 的整數。其他值會改用 2，並在記錄中寫下一行。只有中繼自己寫入的檔案才會被刪除。 |
| `dbBackups.dir` | 字串 | 狀態資料夾中的 `backups/`；git checkout 中為 `server/backups/` | 另一個備份資料夾，以絕對路徑指定。相對路徑會被拒絕：不會寫入任何備份，記錄、**ℹ️ About OAR**（關於 OAR）和 `oar doctor` 會說明原因。絕不會寫入資料目錄本身。`oar uninstall --purge` 不會刪除位於狀態資料夾之外的資料夾。 |

<a id="providers"></a>

## 供應商 CLI

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `cliBinaries` | 物件 | 由中繼寫入 | 各供應商 CLI 的路徑，依供應商區分：`claude` 和 `grok`。從 **Settings** 安裝並解析出路徑時，中繼會寫入它，並在下次啟動時使用，以便再次找到同一個程式。你也可以手動設定路徑。不是可執行檔的項目會被記錄並忽略。其他名稱，包括 `copilot`，都不會使用。 |
| `sdkPath` | 字串 | 自動偵測 | Copilot SDK 的 `index.js` 路徑。只有 `sdkPath` 和 `cliPath` 都設定時，才會略過搜尋已安裝的 Copilot CLI。單獨設定時，它也會決定 Copilot worker 取得哪個版本的 SDK。中繼環境中的 `COPILOT_SDK_PATH` 對 worker 而言優先於這兩者。 |
| `cliPath` | 字串 | 自動偵測 | Copilot CLI 的 runtime 進入點（`app.js`）路徑。與 `sdkPath` 搭配使用，供中繼自己使用 runtime 時用。worker 不會採用它：它們會啟動自己 SDK 資料夾旁的 `app.js`。 |
| `sdkVersion` | 字串 | 找到的最新版本 | 精確的版本，例如 `1.0.63`。搜尋已安裝的 Copilot CLI 時就只接受該版本。`sdkPath` 和 `cliPath` 都設定時會被忽略。 |

這些 key 在中繼自己和已安裝的 Copilot CLI 溝通時才有作用，例如[匯入現有的 Copilot session](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#import) 和列出模型。搜尋會查看 Copilot CLI 的套件快取（`COPILOT_PKG_DIR` 會加入一個優先搜尋的資料夾）。見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="previews"></a>

## 預覽

`previews` 區塊會啟用[預覽通道](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#config)：使用自己的連接埠和主機名稱的第二個監聽器，用來發布本機的 dev server 和資料夾。設定、主機名稱和前端 proxy 寫在 [preview 工具的頁面](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)上。

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `previews.enabled` | 布林值 | `false` | 啟用通道。只有 `true` 算數。 |
| `previews.port` | 數字 | 中繼的 `port` + 1 | 預覽監聽器的連接埠。至少為 1024，且不能是中繼的連接埠；`0` 會在每次啟動時挑一個空閒的連接埠。 |
| `previews.bindHost` | 字串 | `127.0.0.1` | 監聽器綁定的位址。不是迴路位址的位址需要 `previews.allowPublicBind`。 |
| `previews.allowPublicBind` | 布林值 | `false` | 允許不是迴路位址的 `previews.bindHost`。這時每個預覽都能不經前端 proxy 從網路上連到。 |
| `previews.publicBaseUrl` | 字串 | 無 | 通道的公開 `http(s)` 位址。預覽開啟時為必填。它的主機名稱必須與中繼的不同（見 `publicHostnames`）。結尾的斜線會被移除。 |
| `previews.allowedTargetHosts` | 字串陣列 | `[]` | 除了本機之外，連接埠預覽可以指向的主機，例如容器或 VM 的位址。 |
| `previews.maxLive` | 數字 | `8` | 整個中繼同時最多的預覽數。不是 0 或以上整數的值會使用 8。<kbd>0.9.32 新增</kbd> `0` 表示不再發布新的預覽；以前它代表 8。它只是 **Settings → Previews**（設定 → 預覽）中 **Maximum live previews**（即時預覽上限）的初始值：一旦你儲存了那個滑桿，就以滑桿為準。 |

預覽開啟時，如果其中一條規則不成立，中繼會記錄 `PREVIEW LANE disabled` 和原因，讓通道保持關閉，並繼續執行。

下列環境變數會覆寫對應的 key：`COPILOT_PREVIEWS_ENABLED`（`1`、`true`、`0`、`false`）、`COPILOT_PREVIEWS_PORT`、`COPILOT_PREVIEWS_BIND_HOST`、`COPILOT_PREVIEWS_PUBLIC_BASE_URL` 和 `COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS`（以逗號分隔）。

<a id="tunnels"></a>

## Tunnel

有兩種 tunnel 可以從你的網路外部連到中繼。它們彼此獨立，可以同時執行。兩者預設都是關閉的，而缺少必要值的受管理 tunnel 會保持關閉並記錄原因。

<a id="ssh-tunnel"></a>

### sshTunnel

連到你自己伺服器的反向 SSH tunnel。見 [SSH tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-SSH-tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `sshTunnel.mode` | `"disabled"` 或 `"managed"` | `"disabled"` | `managed` 會讓中繼執行並重新啟動 tunnel。 |
| `sshTunnel.required` | 布林值 | `false` | 受管理的 tunnel 未連線時，包括第一次連線之前和缺少必要值時，中繼會暫停從佇列中取出訊息。 |
| `sshTunnel.user` | 字串 | 無 | 伺服器上的 SSH 使用者。受管理時為必填。 |
| `sshTunnel.host` | 字串 | 無 | 伺服器的主機名稱或位址。受管理時為必填。 |
| `sshTunnel.remotePort` | 數字 | 無 | 在伺服器上開啟的連接埠（1 到 65535）。受管理時為必填。 |
| `sshTunnel.remoteBind` | `"loopback"` 或 `"public"` | `"loopback"` | 遠端連接埠是只在伺服器本身開放，還是在它的所有介面上開放。與 `localhostOnly` 無關。 |
| `sshTunnel.command` | 字串 | `ssh` | SSH 程式。請使用 `PATH` 上的名稱或絕對路徑：相對路徑會從中繼的程式資料夾算起。 |
| `sshTunnel.identityFile` | 字串 | 無 | 要使用的私密金鑰；`~` 會被展開。沒有設定時，SSH 會使用它的 agent 或預設金鑰。 |
| `sshTunnel.autoReclaimPort` | 布林值 | `true` | 遠端連接埠已被占用時，在伺服器上執行清理後再試一次。只有 `false` 會關閉它。 |
| `sshTunnel.reclaimStaleSshSessions` | 布林值 | `false` | 作為清理的一部分，也結束你自己在伺服器上沒有執行任何東西的 SSH session。 |
| `sshTunnel.remoteCleanupCommand` | 字串 | 內建 | 在伺服器上執行、用來取代內建清理指令的自訂清理指令。 |

<a id="cloudflared-tunnel"></a>

### cloudflaredTunnel

執行 Cloudflare 的 `cloudflared`，需要你自己安裝；OAR 不附帶。見 [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `cloudflaredTunnel.mode` | `"disabled"` 或 `"managed"` | `"disabled"` | `managed` 會讓中繼執行 `cloudflared`。`COPILOT_CLOUDFLARED_MODE` 會覆寫它。 |
| `cloudflaredTunnel.required` | 布林值 | `false` | 受管理的 tunnel 未連線時，包括缺少必要值時，中繼會暫停從佇列中取出訊息。 |
| `cloudflaredTunnel.token` | 字串 | 無 | 你自己的 Cloudflare tunnel 的 token。受管理時為必填。`COPILOT_CLOUDFLARED_TOKEN` 會覆寫它。 |
| `cloudflaredTunnel.binary` | 字串 | `cloudflared` | 程式，可以是絕對路徑，或在 `PATH` 上查找的名稱。`COPILOT_CLOUDFLARED_BINARY` 會覆寫它。 |
| `cloudflaredTunnel.extraArgs` | 字串陣列 | `[]` | 加在 `cloudflared tunnel run --token <token>` 後面的參數。 |

<a id="ui-and-env"></a>

## 網頁介面與環境中的設定

**網頁介面中的設定不在這個檔案裡**。供應商開關和金鑰、模型清單、以及[回合最長時間和背景任務逾時](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)都存放在中繼的資料庫中，位於資料目錄內。這個檔案存放的是中繼在資料庫開啟之前就需要的東西（資料目錄、連接埠、token），以及關於這台機器的資訊（CLI 路徑、tunnel）。介面寫進這個檔案的唯一項目是 `cliBinaries`。<kbd>0.9.17 新增</kbd> DeepSeek 在這裡也沒有 key：它的 API 金鑰、基礎 URL 和預算都是從 **Settings → Providers → DeepSeek**（設定 → 供應商 → DeepSeek）存進資料庫。

**環境變數**。完整清單在[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)頁面。某個 key 有對應的變數時，變數優先於檔案：`COPILOT_WEB_RELAY_DATA_DIR`（`dataDir`）、`COPILOT_WORKSPACE_ROOT_ALLOW_LIST`、`COPILOT_CLOUDFLARED_*` 和 `COPILOT_PREVIEWS_*`（列在各自的章節中）。`COPILOT_TUNNEL_MARKER_HEADERS` 是例外：它的名稱會加到 `tunnelMarkerHeaders` 上。`--port` 選項在該次執行中優先於兩者。`COPILOT_WEB_RELAY_CONFIG` 本身在[檔案在哪裡](#location)中說明。

<a id="example"></a>

## 範例

所有值都是虛構的。請刪除你沒有用到的區塊。

```json
{
  "port": 3333,
  "localhostOnly": false,
  "remotePath": "",
  "trustProxy": "loopback",
  "allowedOrigins": [],
  "publicHostnames": ["relay.example.com"],
  "tunnelMarkerHeaders": ["x-edge-request-id"],
  "processingTimeoutMs": 600000,
  "maxRequeueRetries": 5,
  "contextIndicatorMode": "bar",
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"],
  "dataDir": "data",
  "cliBinaries": {
    "claude": "/home/dev/.local/bin/claude",
    "grok": "/home/dev/.grok/bin/grok"
  },
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "allowPublicBind": false,
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  },
  "sshTunnel": {
    "mode": "managed",
    "required": false,
    "user": "ubuntu",
    "host": "vps.example.com",
    "remotePort": 4444,
    "remoteBind": "loopback",
    "identityFile": "~/.ssh/id_ed25519"
  },
  "cloudflaredTunnel": {
    "mode": "disabled",
    "token": "",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

<a id="legacy"></a>

## 已淘汰、被忽略與內部使用的 key

如果你在檔案中看到其中任何一個，可以保留，也可以刪除：

| Key | 說明 |
|---|---|
| `features` | 自 0.9.28 起會被忽略：它所控制的開關一律開啟，而如果 key 中仍有設為關閉的值，中繼會在啟動時於記錄中說明一次。較早的版本會把它複製到資料庫，並從檔案中移除。見[功能](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#features)。 |
| `sshTunnel.enabled`、`cloudflaredTunnel.enabled` | `mode` 的舊形式。`true` 表示 `managed`，而且只有在 `mode` 既不是 `disabled` 也不是 `managed` 時才會讀取。 |
| `pollIntervalMs` | 會寫入新檔案，但中繼不會讀取。它沒有作用。 |
| `conversationSessionMode` | `isolated` 或 `shared`。會寫入新檔案。中繼會把這個值存在每筆 session 紀錄上，並在狀態中回報，但 OAR 中沒有任何東西會因這兩個值而有不同行為。對你來說它沒有作用。 |
| `cliPort`、`model` | 自 0.9.28 起會被忽略，不會有警告。它們原本由一種手動啟動的獨立模式讀取，而該模式已被移除。`cliPort` 不再讓預覽通道避開它的連接埠。 |
| `restartShutdownTimeoutMs`、`restartGracefulTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartReadyCooldownMs`、`restartMaxAttempts`、`restartRetryBackoffMs` | 自 0.9.28 起會被忽略，不會有警告；見[重新啟動與關閉](#restart)。 |
| `host` | 只有 session worker 會讀取，用來組出它們使用的位址；中繼自己的監聽器會忽略它（見 `localhostOnly`）。請省略它。 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/reference/config-json/">oar.sh/zh-tw/docs/reference/config-json/</a> 的副本。在此處所做的變更會被覆寫。</sub>
