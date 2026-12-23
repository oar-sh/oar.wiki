<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

Cloudflare Tunnel 讓你的中繼擁有公開的 HTTPS 位址，不需要自己的伺服器，也不必在路由器上開放連接埠。OAR 可以替你執行 Cloudflare 的 `cloudflared` 程式：它會隨中繼一起啟動、在斷線時重新啟動，並在[狀態點](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#status-dot)中顯示它的狀態。如果你在 Cloudflare 上有網域，並想從手機或其他網路連到中繼，或是你需要 HTTPS 來[把頁面安裝成 App](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 和使用[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，就選擇這種方式。

`cloudflared` 會向外連線到 Cloudflare。中繼仍然只在這台機器上監聽（`localhostOnly` 維持 `true`），Cloudflare 則把傳給你主機名稱的請求，經由這條連線送到中繼的連接埠。

<a id="requirements"></a>

## 你需要什麼

- 一個啟用 Zero Trust 的 Cloudflare 帳戶，以及帳戶中一個用於公開主機名稱的網域（zone）。
- 在執行中繼的機器上安裝 `cloudflared`。OAR 不包含它，也不會安裝它。
- 一個你在 Cloudflare 中建立的 tunnel。OAR 會用該 tunnel 的 token 執行它。

中繼會執行 `cloudflaredTunnel.binary` 中指定的程式，否則就執行它在 `PATH` 上找到的 `cloudflared`。安裝方式：

| 系統 | 安裝 |
|---|---|
| Windows | `winget install --id Cloudflare.cloudflared` |
| macOS | `brew install cloudflared` |
| Linux | Cloudflare 的套件儲存庫（Debian、Ubuntu、RHEL）：[pkg.cloudflare.com](https://pkg.cloudflare.com/) |

在 Windows 上，`.cmd` 或 `.bat` 啟動器無法使用。OAR 只會啟動 `.exe` 或 `.com` 檔案。

> [!NOTE]
> **只支援一種 tunnel**
>
> OAR 支援以 token 執行的 tunnel，也就是 Cloudflare 所稱的遠端管理 tunnel。沒有用於憑證檔案或 tunnel 名稱的設定，也沒有用於隨機位址快速 tunnel 的設定。如果你自己執行這類 tunnel，請在 OAR 之外啟動 `cloudflared`。這樣 OAR 就完全不知道它的存在。

<a id="setup"></a>

## 設定

1. 在你的 Cloudflare Zero Trust 帳戶中建立一個 tunnel。複製它的 token。
2. 在你的網域上為這個 tunnel 設定一個公開主機名稱，例如 `relay.example.com`，並把它指向 `http://localhost:3333`。如果你變更過 `config.json` 中的 `port`，請使用那個連接埠。這項路由設定存放在 Cloudflare，而不是在你的機器上。
3. 把含有 token 的 `cloudflaredTunnel` 區塊加到 `config.json`（見[設定的 key](#config)）。
4. 用 [`oar restart`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart) 重新啟動中繼。

在瀏覽器中開啟 `https://relay.example.com/`。你像平常一樣用[存取 token](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#present) 登入，或 <kbd>0.9.27 新增</kbd> 用[登入連結](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#another-device)登入：`oar url --sign-in` 會為 tunnel 的網址產生一個。

<a id="config"></a>

## 設定區塊

```json
{
  "cloudflaredTunnel": {
    "mode": "managed",
    "required": false,
    "token": "<tunnel token>",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

| Key | 類型 | 預設值 | 作用 |
|---|---|---|---|
| `mode` | `"disabled"` 或 `"managed"` | `"disabled"` | `managed` 會讓中繼執行 `cloudflared`。 |
| `token` | 字串 | 無 | tunnel 的 token。`managed` 時為必填；沒有它，tunnel 會保持關閉，記錄中會說明原因。 |
| `required` | 布林值 | `false` | tunnel 未連線時，中繼會暫停從佇列中取出訊息。見[必要的 tunnel](#required)。 |
| `binary` | 字串 | `cloudflared` | 要執行的程式：絕對路徑，或在 `PATH` 上查找的名稱。路徑必須指向可執行檔。含有資料夾的相對路徑會從中繼的程式資料夾算起，所以請使用絕對路徑。 |
| `extraArgs` | 字串陣列 | `[]` | 加在 `cloudflared tunnel run --token <token>` 後面的參數。空白項目會被捨棄。 |

舊的寫法 `"enabled": true` 仍然等同於 `mode: "managed"`。有三個環境變數會覆寫檔案中的設定：`COPILOT_CLOUDFLARED_MODE`、`COPILOT_CLOUDFLARED_TOKEN` 和 `COPILOT_CLOUDFLARED_BINARY`。[config.json 參考資料](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cloudflared-tunnel)會把這些 key 與其他 tunnel 設定一起列出，[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)頁面則列出這些變數。

中繼會以命令列參數（`cloudflared tunnel run --token <token>`）把 token 交給 `cloudflared`，而不是透過環境。因此在有其他使用者的機器上，token 可能會出現在執行中處理程序的清單裡。中繼的記錄則會把它顯示為 `<redacted>`。

<a id="behavior"></a>

## 運作方式

- **啟動與停止。** 中繼啟動時會啟動 `cloudflared`，關閉時則停止它（傳送終止訊號）。
- **已連線。** 當 `cloudflared` 回報已註冊的連線時，tunnel 就算已連線；如果沒有這種回報，則在它執行滿五秒時算已連線。
- **斷線。** `cloudflared` 結束時，中繼會在等待大約 5、10、20、40 秒，之後每次 60 秒後再次啟動它，每次等待最多再加上 20%。連線持續超過 30 秒後，這些間隔會從頭開始。
- **token 錯誤或 tunnel 已刪除。** 如果 `cloudflared` 連續三次在 10 秒內結束，中繼會回報錯誤 `auth-or-config`，之後只會大約每分鐘重試一次。
- **沒有 `cloudflared`。** 中繼照常啟動，tunnel 保持關閉。中繼每分鐘重新查找一次，程式出現後就會啟動 tunnel。如果你把它安裝到不在中繼 `PATH` 上的資料夾，請重新啟動中繼。

<a id="required"></a>

### 必要的 tunnel

設定 `required: true` 時，tunnel 未連線期間中繼不會從佇列中取出訊息。這包括第一次連線之前的時間，以及缺少 `cloudflared` 或 token 的情況。如果只有從外部能連到中繼時它才有用，就使用這個設定。訊息會在佇列中等待，並在 tunnel 連線後執行（見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。

<a id="state"></a>

### 查看狀態

| 位置 | 顯示內容 |
|---|---|
| 狀態點 | tunnel 連線期間為琥珀色，提示為 *Web relay reachable via Cloudflare Tunnel*（可透過 Cloudflare Tunnel 連到網頁中繼）。已設定但未連線時為綠色：提示為 *Web relay reachable; Cloudflare tunnel disconnected (<error>)*（網頁中繼可連線；Cloudflare tunnel 已中斷，<error>），缺少 `cloudflared` 時則為 *Cloudflare tunnel off: <reason>*（Cloudflare tunnel 已關閉：<reason>）。中繼仍然會回應。見[對話選單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)和[外觀](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。 |
| `oar status` | tunnel 開啟時會有一行 `Tunnel:`：`running`、`not connected`、`not connected (<reason>)` 或 `off: <reason>`。中繼停止時，它顯示的文字與 `oar doctor` 相同。見 [`oar status`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#status)。 |
| `oar doctor` | `disabled`、`managed (cloudflared: <path>)` 或 `managed, cannot start: <reason>`。它只讀取設定檔，不會變更任何東西。見 [`oar doctor`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#doctor)。 |
| 記錄 | 以 `[cloudflared-tunnel]` 開頭的行：執行的指令（token 顯示為 `<redacted>`）、`Tunnel connected`、結束與重新連線的延遲，以及 `cloudflared` 自己的輸出。 |

因為路由設定存放在 Cloudflare，中繼並不知道你的公開主機名稱，所以以上都不會顯示它。

<a id="marker"></a>

## 區分 tunnel 流量

Cloudflare 會在它轉送的每個請求中加上 `cf-ray` 標頭。中繼用它來區分經由 tunnel 傳來的請求和在這台機器上發出的請求。如果你也想讓你自己的邊緣節點加上的標頭被這樣看待，請把它們列在 `tunnelMarkerHeaders` 中。`publicHostnames` 列出可連到中繼的主機名稱，`trustProxy` 則決定中繼相信哪些 proxy 提供的轉送位址。預設值 `"loopback"` 適合在同一台機器上執行的 `cloudflared`。這三個都在 [config.json 參考資料](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)中。

<a id="previews"></a>

## 預覽用的第二個主機名稱

[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)需要自己的主機名稱，這樣被預覽的 App 就絕不會和中繼共用登入 cookie。把它加到同一個 tunnel，作為第二個公開主機名稱，並指向預覽監聽程式（預設為 `http://127.0.0.1:3334`）。[預覽頁面](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#proxy)有 ingress 範例和 `previews` 區塊。請把中繼的主機名稱放進 `publicHostnames`。

<a id="access"></a>

## 中繼前面的 Cloudflare Access

套用在中繼主機名稱上的 Cloudflare Access 應用程式，會作用於每個訪客，包括[分享的對話](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的觀看者。如果沒有設定例外，他們會被要求登入，連結也就無法使用。請讓 `/shared/*` 和 `/api/shared/*` 不需登入即可通過。

不要為 `/api/shared/*` 加上 Cloudflare 快取規則。分享的頁面會重新載入這個位址來追蹤對話，而快取的回應會一直顯示舊的狀態。中繼會在每個 API 回應中加上 `Cache-Control: no-store`，並在每個回應中把 `CDN-Cache-Control` 和 `Cloudflare-CDN-Cache-Control` 設為 `no-store`。Cloudflare 會優先遵守這兩個標頭，而不是你網域中的快取規則。

<a id="security"></a>

## 安全性

tunnel 會把中繼放到公開的網際網路上。能把其他人擋在外面的是存取 token。見[存取 token 與誰能連到中繼](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)和 [OAR 會暴露什麼](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

中繼的 session worker 透過只在這台機器上運作的 socket 連線。因為公開的 tunnel 會轉送每個路徑，中繼對這些路徑上帶有 `cf-ray` 或你的任一 `tunnelMarkerHeaders` 的請求，會回應 `403`，並在記錄中以 `[tunnel-guard]` 註明。分享連結雖然不需登入就經由 tunnel 傳來，但不受影響。

<a id="troubleshooting"></a>

## 疑難排解

| 你看到的情況 | 處理方式 |
|---|---|
| 提示顯示 *Cloudflare tunnel off: cloudflared is not installed*（Cloudflare tunnel 已關閉：未安裝 cloudflared），後面接著安裝方式；或 `oar doctor` 顯示 `cloudflared is not installed` | 安裝 `cloudflared`（見[你需要什麼](#requirements)）。tunnel 會在一分鐘內啟動。 |
| `cloudflared was not found as configured (<path>)` | `cloudflaredTunnel.binary` 指向不存在的東西。請修正路徑，或清除這個 key，改用 `PATH` 上的 `cloudflared`。 |
| `cloudflaredTunnel.token is required when cloudflaredTunnel.mode is "managed"` | 把 token 加到設定檔中，或設定 `COPILOT_CLOUDFLARED_TOKEN`。 |
| `Tunnel: not connected (auth-or-config)` | `cloudflared` 一啟動就一直結束。請檢查 token，以及這個 tunnel 是否仍存在於 Cloudflare 中。記錄中有 `cloudflared` 自己的訊息。 |
| `Tunnel: not connected (exit:<code>)` | `cloudflared` 以該結束碼結束。中繼正在重試；請查看記錄。 |
| 你明明是透過 tunnel 開啟中繼，狀態點卻維持綠色 | 從中繼這一端來看，tunnel 並未連線。請查看提示和 `oar status`。 |
| 訊息沒有執行，佇列已暫停 | `required` 為 `true`，而 tunnel 未連線。請修好 tunnel，或把 `required` 設為 `false`。 |
| 分享連結要求觀看者登入 | Cloudflare Access 擋住了。請讓 `/shared/*` 和 `/api/shared/*` 通過。 |
| 分享的頁面顯示舊的狀態 | 有快取規則涵蓋了 `/api/shared/*`。請移除它。 |
| session worker 路徑回應 `403` | 這是預期的：這些路徑不接受 tunnel 流量。 |
| 已安裝 `cloudflared`，但 tunnel 沒有啟動 | 中繼可能在它的 `PATH` 上看不到它。把 `binary` 設為完整路徑，然後執行 `oar restart`。 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/remote-access/cloudflare-tunnel/">oar.sh/zh-tw/docs/remote-access/cloudflare-tunnel/</a> 的副本。在此處所做的變更會被覆寫。</sub>
