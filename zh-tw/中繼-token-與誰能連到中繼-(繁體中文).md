<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

一個中繼只有一位擁有者和一個中繼 token（登入框稱它為存取 token）。持有它的人就能完全控制中繼，並透過它的 agent 控制中繼執行時所用的使用者帳戶。<kbd>0.9.27 新增</kbd> 瀏覽器、agent 和配對的中繼不再持有它：它們各自得到一個範圍較小的憑證，說明見[安全性](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。本頁說明 token 從哪裡來、瀏覽器或腳本如何出示它、到底誰能連線、哪些內容不需要它就能存取，以及 token 外洩時該怎麼做。

<a id="token"></a>

## Token

`oar setup` 會建立 token（43 個隨機的字母、數字、`-` 和 `_`，自 0.9.27 起前面加上前綴 `oaro1_`）。<kbd>0.9.27 新增</kbd> 中繼只保存它的 SHA-256 雜湊，放在資料目錄的 `relay-secrets.json` 中，在 Windows 以外的系統上只有你能讀取：不在 `config.json`、環境、命令列或記錄中。舊版本的 token 仍然有效；0.9.27 第一次啟動時，會把它在 `config.json` 中找到的 `authToken` 移到那裡，並從設定檔中移除。見[機密存放在哪裡](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#secrets)。

在終端機中執行的 `oar setup` 會顯示新的 token 一次，附上登入位址和 QR 碼：請把它保存在你的密碼管理器中。沒有終端機時（服務、腳本、agent），沒有任何東西會印出 token，因為那些輸出會進入 agent 能讀取的記錄。[`oar url`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#url) 會印出不含 token 的位址；`oar url --sign-in` 則改為印出一個只能使用一次的登入連結。如果你沒有 token，也沒有任何仍然登入的瀏覽器，請在中繼主機的終端機中執行 `oar setup --new-token`。

中繼命令列上的 `--token <value>` 只在第一次啟動、尚未存有任何 token 時才會被讀取。之後它會被忽略並發出警告，因為主機上的其他處理程序可以讀取命令列。

<a id="present"></a>

### 出示 token 的方式

| 方式 | 適用對象 |
|---|---|
| 登入框 **Enter your access token to connect**（輸入你的存取 token 以連線），然後按 **Connect**（連線） | 尚未登入的瀏覽器。token 錯誤時會顯示 *Invalid token*（token 無效）；登入框空白時會顯示 *Please enter a token*（請輸入 token）。登入框是一個你的密碼管理器可以填入的表單 |
| 頁面位址中的 `?token=` 部分 | 瀏覽器，第一次時。頁面會把 token 從網址列取出，換成一個[瀏覽器 session](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#browser-sessions)。<kbd>0.9.11 新增</kbd> 它只對頁面位址有效：API、檔案和資源位址不接受 `?token=` |
| 登入連結 `?signin=…` | <kbd>0.9.27 新增</kbd> 多一個瀏覽器，只能使用一次，10 分鐘內有效，不需要 token。見[登入另一台裝置](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#another-device) |
| `Authorization: Bearer <token>` 標頭 | 腳本和 API 呼叫。它不會建立瀏覽器 session。在中繼主機上，腳本改用 [agent token](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tokens) |

中繼絕不會從請求本文讀取 token，自 0.9.11 起也不會從請求的查詢字串讀取。如果請求同時帶有標頭和 cookie，中繼會使用標頭。錯誤的值不會被略過：即使 cookie 正確，錯誤的標頭也會被拒絕。

> [!WARNING]
> **位址中的 token**
>
> 對頁面的第一個請求 `/?token=...` 會在位址中帶著 token。所以 token 可能會留在瀏覽器的歷史記錄中、中繼前方反向 proxy 或 tunnel 的記錄中，以及你把這個位址複製進去的任何地方。頁面載入後會把它從網址列移除，而且沒有其他請求會從位址取得 token。能用登入框或[登入連結](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#another-device)時，請優先使用。

> [!NOTE]
> **使用 `?token=` 的腳本**
>
> 到 0.9.10 為止，中繼在每個請求上都接受 `?token=`。用它擷取 API、檔案或資源位址的腳本，現在會得到 `401`：請改為傳送 `Authorization: Bearer <token>`。見[升級說明](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#upgrade-0-9-11)。

<a id="cookie"></a>

### 登入 cookie

<kbd>0.9.27 新增</kbd> 這個 cookie，`copilot_auth`，保存的是瀏覽器的 session，絕不是 token。它是 HttpOnly，所以頁面腳本無法讀取它；它是 `SameSite=Lax`、僅限主機（同一網域的其他主機不會收到它）；透過 HTTPS 連到中繼時（包括位於中繼[信任](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#trustproxy)的 TLS proxy 後面時），它會標上 `Secure`。session 在最後一次使用後 30 天內有效，最長 400 天。除了 cookie 之外，頁面還會送出 session 的證明金鑰；只有 cookie 的話，只能開啟瀏覽器自行載入的附件、產生的圖片和媒體。依路徑開啟的檔案需要證明金鑰或檔案授權 `k`，頁面會把它加到檔案的位址上，最多 10 分鐘。見[瀏覽器 session](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#browser-sessions)。

帶著 cookie、來自其他網站的寫入（包括中繼主機上其他連接埠的頁面，或同一網域的相鄰主機），會得到 `403 AUTH_CROSS_SITE`。proxy 用來提供中繼的其他來源，請列在 [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allowedorigins) 中。

<a id="revoke"></a>

### 登出與撤銷裝置

<kbd>0.9.27 新增</kbd> **Settings → Security**（設定 → 安全性）會列出每個已登入的瀏覽器，每個瀏覽器都有 **Sign out**（登出），另有 **Sign out all other browsers**（登出其他所有瀏覽器）和 **Sign out this browser**（登出此瀏覽器）。在那裡被登出的瀏覽器，會立即失去它的即時連線和推播通知。見 [Settings → Security](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#settings)。登出不會變更 token。

<a id="rotate"></a>

### 更換 token

<kbd>0.9.27 新增</kbd> 使用 **Settings → Security** 中的 **Generate new relay token**（產生新的中繼 token），或在中繼主機的終端機中執行：

```bash
oar setup --new-token
```

`oar setup --new-token` 需要終端機，會要你輸入 `NEW`，顯示新的 token 一次，並重新啟動中繼（見 [oar setup](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)）。不論用哪一種方式：

- **舊 token 會立即失效。** 仍然送出它的腳本或配對的中繼會得到 `401`。
- **已登入的瀏覽器保持登入**，agent、它們的 token 和 session worker 也會繼續運作。
- **配對的中繼**如果用自己的金鑰登入，會繼續運作。仍然用此中繼的 token 呼叫的中繼（0.9.27 之前的 OAR）需要新的配對連結；見[產生新的中繼 token](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rotate)。
- **分享連結和預覽連結** 有自己的 token，不受影響。

若要同時把每個瀏覽器都擋在外面，請產生新的 token、用它登入，然後使用 **Sign out all other browsers**。

<a id="network"></a>

## 到底誰能連線

設定檔中的 `localhostOnly` 決定中繼在哪裡監聽：

| `localhostOnly` | 設定選項 | 中繼監聽的位址 | 可以從哪裡連到 |
|---|---|---|---|
| `true`（預設） | `oar setup --local`，或回答 1 | `127.0.0.1` | 只有這台機器 |
| 其他任何值 | `oar setup --lan`，或回答 2 | `0.0.0.0`（所有介面） | 每一台能連到這台機器的位址和連接埠的裝置 |

只有布林值 `true` 和文字 `"true"`（不分大小寫）會被當成本機。`false`、`null`、`1`、`"yes"` 和其他任何值，都會讓中繼對網路開放；只有在缺少這個 key 時才會套用預設值。`oar setup` 會把這個 key 寫成 `true` 或 `false`。變更後需要執行 `oar restart`。

`oar setup`、`oar url` 和 `oar status` 解讀這個 key 的方式不同：對它們來說，只有布林值 `false` 才算區域網路存取，而 `oar doctor` 只在值為 `false` 時才顯示 `localhostOnly: no`。如果值是 `null` 或 `"no"` 之類，中繼會在所有介面上監聽，這些指令卻回報 *this machine only*（僅限本機）。請讓這個 key 保持為 `true` 或 `false`。見 [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

在區域網路上，token 是唯一的關卡：中繼不會檢查請求來自哪裡。存取設為 *this machine only* 時，手機無法連線，除非你開啟區域網路存取，或使用 [tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。`localhostOnly` 不會影響受管理的 tunnel，因為它們是從這台機器向外連線。

位於同一台機器上的 [proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 或 tunnel 後面的中繼，可以維持 *this machine only*。中繼相信哪些 proxy 的 `X-Forwarded-*` 標頭，由 `trustProxy`（預設 `loopback`）決定；這會決定它是否把連線視為 HTTPS，並把 cookie 標上 `Secure`。

<a id="table"></a>

## 哪些需要 token

凡是讀取或變更你的對話、檔案、設定或 agent 的東西，都需要 token，或自 0.9.27 起，需要中繼改為發出的憑證：瀏覽器 session、agent token 或配對中繼的金鑰。以下的「token」代表其中任何一種。以下是例外，而且就是完整的清單。

| 路徑 | 需要 token 嗎？ | 提供什麼 |
|---|---|---|
| `/` 和 `/index.html` | 否 | 網頁 App 和它的登入框 |
| 網頁 App 的腳本、樣式和圖示檔、`/sw.js`、`/socket.io/socket.io.js` | 否 | App 本身，其中不含你的任何資料 |
| `/manifest.webmanifest` | 否 | 安裝資訊清單。它帶有你在 **Settings**（設定）中設定的 [App 名稱](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#name) |
| `/shared/<link token>` | 否 | [分享的對話](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的頁面 |
| `/api/shared/<link token>` 及其線上狀態、上傳和生成圖片的路由 | 否，但需要有效且未撤銷的連結 token | 對那一個對話的唯讀存取。見[分享](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) |
| 預覽主機上的預覽連結 | 否，但需要有效的預覽 token | 只有被預覽的 App；預覽主機不提供中繼。見[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) |
| `POST /api/telegram/<bot id>/webhook` | <kbd>0.9.42 新增</kbd> 否，但需要處於 webhook 模式的機器人及其秘密標頭 | 傳給該機器人的 Telegram 更新。其他所有請求，包括處於輪詢模式的機器人，都會得到同樣的空白 401。見 [webhook 模式](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#webhook) |
| `/api/...`（其他所有路由） | 是 | 對話、設定、檔案、狀態、預覽、[配對](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#pairing) |
| 即時連線（Socket.IO） | 是，而且 <kbd>0.9.11 新增</kbd> 瀏覽器必須從中繼自己的位址開啟它 | App 的即時更新。proxy 會改寫主機時，見 [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allowedorigins) |
| worker 與中繼之間的連線 | 是 | 由這台機器上你的 agent 自己的處理程序使用 |
| 透過各自位址存取的磁碟機和 workspace 中的檔案、上傳的檔案和生成的圖片 | 是 | 分享的觀看者無法用這種方式載入它們；上面的分享路由會提供該對話用到的那些。見[媒體與檔案](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) |

沒有不需驗證的健康檢查或版本端點：`oar status` 呼叫的 `/api/status` 需要 token。

分享連結和預覽連結在設計上就是公開的。連結中的隨機 token 是它唯一的保護，所以用完後請關閉或撤銷它們。中繼提供的檔案會附帶沙箱政策送出，所以被提供的 HTML 或 SVG 檔案無法在中繼的來源上執行腳本。

worker 的連線只回應來自中繼本機、且沒有經過任何 proxy 或 tunnel 轉送的請求；其他請求會在檢查 token 之前就以 `403` 拒絕。透過 tunnel 的分享連結不受影響。見 [session worker 路徑保護](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#path-guard)。

<a id="protections"></a>

## 登入的防護

- 在登入和即時連線上，中繼以固定時間比較 token。
- <kbd>0.9.11 新增</kbd> **錯誤的 token 達十次，就會把一個位址鎖住一分鐘。** 一分鐘內來自同一個用戶端位址的十個錯誤 token（不論是在標頭、cookie、登入框或即時連線的交握中），會讓中繼對該位址回應 `429` 並附上 `Retry-After`，直到這一分鐘結束，即使是正確的 token 也一樣。登入框會顯示 *Too many failed sign-in attempts. Try again in 42 seconds.*（登入失敗次數過多。請在 42 秒後重試。）重複送出同一個錯誤值只算一次，所以帶著舊 cookie 的分頁不會把你鎖在外面。<kbd>0.9.27 新增</kbd> 一個請求中有多個登入 cookie 時，只會讀取前兩個，而每一個沒有比對成功的都會計數，所以一個請求中塞進許多值，也和其他猜測一樣計入那十次。中繼拒絕某個位址時，會記錄一行以 `[auth]` 開頭的記錄。
- 來自中繼本機、且沒有經過任何 proxy 或 tunnel 轉送的請求，永遠不會被計數，也永遠不會被鎖住，所以中繼的 worker 和 agent 的工具能持續運作。
- 用戶端位址是中繼[信任](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#trustproxy)的那個位址。在中繼不信任的另一台機器上的 proxy 後面，每個用戶端的位址都是 proxy 的位址，一個用戶端的錯誤 token 就會把所有用戶端都鎖住。
- 鎖定能減慢猜測，但無法取代好的 token。請讓 token 保持夠長且隨機：`oar setup` 會產生一個；不要把它換成短短的單字。
- 不需要 token 的路由上唯一的速率限制，是分享對話的線上狀態 ping：每個分享連結和用戶端位址每 10 秒 24 次。<kbd>0.9.11 新增</kbd> 用戶端位址和鎖定一樣依循 `trustProxy`，所以用戶端無法藉由傳送 `X-Forwarded-For` 自己挑選位址。
- <kbd>0.9.27 新增</kbd> 錯誤或已使用過的登入連結，和錯誤的 token 一樣會計入鎖定，錯誤的配對中繼金鑰也是。
- token 不會寫入記錄。<kbd>0.9.27 新增</kbd> 中繼的每一種憑證（`oaro1_`、`oara1_`、`oars1_`、`oarc1_`、`oarp1_`）都會依其格式從記錄中剪除，預覽 proxy 也絕不會轉送任何一種。

<a id="agents"></a>

## Agent 與 token

<kbd>0.9.27 新增</kbd> agent 不會取得中繼 token。每個 session 都會得到自己的 agent token，`OAR_AGENT_TOKEN`，它能開啟 agent 需要的路由，但不包含任何屬於你的路由：回答提問卡片、設定、配對等等，都仍由你負責。見 [agent 可以做什麼](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tokens)。

agent 仍然以中繼執行時所用的使用者身分，在中繼的機器上執行，所以那個使用者在這台機器上能做的任何事，都可以要求 agent 去做。這樣仍留下哪些缺口，請見[這些防護的限制](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#not-closed)。

中繼不會把配對中繼的金鑰或 token 告訴 agent：agent 是透過這個中繼連到配對的中繼，由這個中繼加上它（[遠端中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#addresses)）。

<a id="http"></a>

## 區域網路上的純 HTTP

啟用區域網路存取並使用 `http://` 位址時，token 和 cookie 會以未加密的方式經過網路。任何能監看這些流量的人都能讀到 token。請只在你信任的網路上使用，或在前面加上 HTTPS。在純 HTTP 上，cookie 不會標上 `Secure`。

把 OAR 安裝成 App 和推播通知都需要 HTTPS 或 `localhost`，所以在純區域網路位址上兩者都無法運作：見[安裝成 App](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 和[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="leaked"></a>

## 如果你認為 token 外洩了

1. 產生新的 token：**Settings → Security → Generate new relay token**，或在中繼主機的終端機中執行 `oar setup --new-token`。舊的 token 會立即失效。
2. 需要的話用新的 token 登入，然後查看 **Browsers signed in**（已登入的瀏覽器），把每個你不認得的瀏覽器都登出，或使用 **Sign out all other browsers**。
3. 在每個與這個中繼配對、而且仍用 token 呼叫的中繼（0.9.27 之前的 OAR）上，貼上新的配對連結（[遠端中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#troubleshooting)）。
4. 檢查 token 曾被存放在哪裡：腳本、shell 歷史記錄、你貼到聊天訊息中的位址，以及 0.9.27 之前 `config.json` 的副本或備份。
5. 在 **Settings → Sharing**（設定 → 分享）中停止或更新分享連結（[你的分享連結](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#manage)），並關閉你不認得的預覽。它們有自己的 token。
6. 如果中繼暴露期間可能有人使用過它，請查看它的 agent 做了什麼。token 持有者可以啟動 agent，以中繼的使用者身分執行指令。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/remote-access/access/">oar.sh/zh-tw/docs/remote-access/access/</a> 的副本。在此處所做的變更會被覆寫。</sub>
