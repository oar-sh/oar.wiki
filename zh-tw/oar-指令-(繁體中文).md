<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-oar-command) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

`oar` 是中繼所在機器上的命令列工具。它會寫入設定檔、啟動和停止中繼、印出你要在瀏覽器中開啟的位址、安裝登入時啟動的服務、[更新 OAR](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)、檢查安裝狀態，也能再把它移除。它作用於啟動它的那個安裝，在它執行的那台機器上；它不會和另一台機器上的中繼溝通。

不加任何參數執行 `oar` 會出現選單，`oar help` 則印出用法說明。如何安裝 OAR 請見[安裝](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，第一次啟動請見[首次執行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="commands"></a>

## 指令

| 指令 | 作用 |
|---|---|
| [`oar`](#menu) | 在終端機中是選單；在其他地方則印出狀態和用法說明 |
| [`oar setup`](#setup) | 寫入設定檔：存取範圍（僅限本機或區域網路）和連接埠，並產生中繼 token；在 Windows 上還有自動啟動模式 |
| [`oar start`](#start) | 在背景啟動中繼；<kbd>0.9.46 新增</kbd> `--force` 會在一個正在執行的較舊中繼旁邊啟動它 |
| [`oar stop`](#stop) | 在沒有回合執行時停止中繼 |
| [`oar restart`](#restart) | 重新啟動執行中的中繼，或啟動已停止的中繼 |
| [`oar status`](#status) | 告訴你中繼是否在執行，以及 <kbd>0.9.46 新增</kbd> 它的版本，與這個 `oar` 的版本並列；結束代碼為 0、3 或 4 |
| [`oar url`](#url) | 印出中繼位址，在手機可以使用它時也印出 QR 碼；`--sign-in` 會印出一個只能使用一次的登入連結 |
| [`oar agent-token`](#agent-token) | <kbd>0.9.27 新增</kbd> 為中繼主機上的腳本印出一個 agent token |
| [`oar update`](#update) | 安裝最新版本或你指定的版本，並重新啟動中繼 |
| [`oar build-native`](#build-native) | <kbd>0.9.23 新增</kbd> 在沒有附帶預先建置 SQLite 綁定的平台上建置它：Termux、32 位元 ARM、FreeBSD |
| [`oar sdk`](#sdk) | <kbd>0.9.24 新增</kbd> 顯示中繼隨需下載的 agent SDK，或不經中繼安裝其中一個 |
| [`oar service`](#service) | 安裝、移除或回報登入時啟動的服務 |
| [`oar autostart`](#autostart) | <kbd>0.9.15 新增</kbd> 切換中繼自行啟動的方式：登入時、開機時或關閉 |
| [`oar uninstall`](#uninstall) | <kbd>0.9.15 新增</kbd> 移除自動啟動項目和套件；除非加上 `--purge`，否則資料會保留 |
| [`oar doctor`](#doctor) | 印出安裝、設定檔以及它找到的供應商 CLI |
| [`oar backup`](#backup) | <kbd>0.9.20 新增</kbd> 把資料庫複製到備份資料夾，中繼執行時也可以 |
| [`oar help`](#help) | 印出用法說明 |
| [`oar version`](#help) | 印出版本 |

大多數訊息以 `[oar]` 開頭。錯誤會寫到標準錯誤，一般輸出則寫到標準輸出。

<a id="version-check"></a>

## 版本檢查 <kbd>0.9.46 新增</kbd>

在執行每個指令之前，`oar` 會把自己與中繼進行比較：與正在執行的中繼的版本和 schema 比較，或者在沒有中繼回應時，與資料庫中記錄的 schema 版本比較，讀取時不做任何改動。

- 比中繼或資料庫的 schema **更舊**的 `oar` 會拒絕 `start`、`restart`、`update`、`backup`、`setup`、`service`、`autostart`、`uninstall`、`build-native` 和 `sdk`。它會以結束代碼 78 和 `CLI_VERSION_MISMATCH` 退出，並寫出兩個版本和這個 `oar` 的路徑。沒有覆寫的辦法：請使用隨中繼一起提供的 `oar`，或用它自己的 Node.js 的 npm 重新安裝這一個（`npm install -g @oar-sh/oar`；在檢出中則 `git pull`）。參見[這台機器上的另一個 oar](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#another-oar)。
- 比正在執行的中繼**更新**的 `oar` 只拒絕 `start`，因為那會在它旁邊再執行一個中繼（`--force` 仍會啟動）。`restart` 和 `update` 會繼續：它們正是中繼升級到新版本的方式。在已停止、且資料庫更舊的中繼上，`start` 照常執行，中繼會遷移資料庫。
- 一個較舊 OAR 的中繼在不回應期間仍持有它的鎖、且其處理程序還活著，就算作一個正在執行的較舊中繼：`start`（包括帶 `--force` 的）、`restart` 和 `update` 都會以結束代碼 78 和 `CLI_VERSION_MISMATCH` 拒絕，寫出它的處理程序和鎖定檔，並保留鎖不動。請用啟動它的那個 `oar` 停止那個中繼；如果那個處理程序不是中繼，就刪除鎖定檔。
- 其他所有不相符的情況，以及其他所有指令（`status`、`stop`、`url`、`agent-token`、`doctor`、`help`、`--version`、選單），都會顯示一行警告然後繼續。選單會在你選擇每個項目時檢查它。

0.9.45 或更舊的 `oar` 不會檢查。

<a id="parsing"></a>

## 命令列的解讀方式

- 指令是第一個不是選項的字。選項可以放在它前面：`oar --port 3400 setup` 等同於 `oar setup --port 3400`。
- `--port`、`--migrate-from`、`--to`、`--autostart` 和 <kbd>0.9.20 新增</kbd> `--reason` 需要一個值，可以寫成下一個字，也可以寫成 `--port=3400`。沒有值時，`oar` 會印出 `--port needs a value.` 並以 2 結束。`oar update --to` 請使用以空格分隔的寫法；見該指令下方的說明。
- 出現在 `--` 之前的 `--help` 或 `-h` 會印出用法說明並以 0 結束，不論這一行還有什麼。
- 沒有指定其他指令時，`--setup`、`--start`、`--stop` 和 `--status` 就代表該指令：`oar --setup --start` 等同於 `oar setup --start`。
- 沒有指令時，`--version` 或 `-v` 會印出版本。<kbd>0.9.28 新增</kbd> 沒有指令時，`--migrate-from` 會印出 `--migrate-from needs a command.`（它屬於 `oar setup`）。沒有指令的 `--` 部分、`--install-extension` 或 `--no-install-extension`，會得到已移除的 [`oar copilot`](#copilot) 的那一行訊息。
- 每個指令只接受自己的選項，遇到其他選項時會印出下列其中一則訊息（到標準錯誤），再印出用法說明，結束代碼為 2：

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

沒有任何指令接受 `--` 部分。

<a id="menu"></a>

## 選單：`oar`

在終端機中，`oar` 會顯示版本、中繼是否在執行、URL（不含 token）、連接埠、存取範圍、服務狀態和任何警告，然後列出這些項目：

| 按鍵 | 項目 | 執行 |
|---|---|---|
| `1` | Start（啟動） | `oar start` |
| `2` | Stop（停止） | `oar stop` |
| `3` | Restart（重新啟動） | `oar restart` |
| `4` | Show URL and QR code（顯示 URL 與 QR 碼） | `oar url` |
| `5` | Settings（設定） | `oar setup`，包含它的問題 |
| `6` | Install or remove the service（安裝或移除服務） | 沒有安裝服務時為 `oar service install`；已安裝服務時，在 `Remove the service? [y/N]` 之後執行 `oar service remove`；無法使用服務的環境則為 `oar service status` |
| `7` | Update（更新） | `oar update`。更新成功後選單會關閉，因為它自己的檔案已被取代 |
| `8` | Doctor（診斷） | `oar doctor` |
| `q` | Quit（結束） | |

用方向鍵（或 `j` 和 `k`）移動並按 Enter，或直接按數字或 `q`；<kbd>0.9.28 新增</kbd> 超過最後一個項目的數字不會有任何作用。項目執行完後，按任意鍵即可回到選單。在問題中按 Ctrl+C 會回到選單；在選單中按 Ctrl+C 則會結束 `oar`，結束代碼為 130。`NO_COLOR` 環境變數會關閉色彩。無法讀取單一按鍵的終端機會看到同一份清單，並出現 `Choose (1-8, q):` 提示。0.9.28 之前，選單有第九個項目 **Copilot session**，也就是 `oar copilot`。

當標準輸入或輸出不是終端機時，`oar` 會印出 [`oar status`](#status) 印出的內容、一個空行和用法說明，並以 0 結束，不論狀態為何。

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

在 OAR 的狀態資料夾中寫入 `config.json`（[`oar` 把檔案放在哪裡](#files)；各個 key 請見 [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。請在安裝之後，以及每當你想換連接埠、存取範圍或 token 時執行它。這個指令不處理的設定，在現有設定檔中保持原樣。

在終端機中，且你沒有傳入 `--port`、`--lan`、`--local`、`--new-token`、`--autostart` 或 `--defaults` 中的任何一個時，它會問三個問題，並在方括號中顯示目前的值；按 Enter 會保留這個值。<kbd>0.9.15 新增</kbd> 在 Windows 上還有第四個問題，詢問中繼如何啟動，預設值是目前生效的模式；無法讀取開機任務時會略過這個問題。[首次執行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)會逐一說明這些問題。

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| 選項 | 值 | 預設值 | 效果 |
|---|---|---|---|
| `--port` | 數字，1 到 65535 | 設定檔中的連接埠；新的設定檔則是從 3333 起第一個空閒的連接埠（最多嘗試 20 個，否則為 3333） | 不經詢問直接設定連接埠。其他程式占用的連接埠會被拒絕 |
| `--lan` | 無 | 設定檔中的存取範圍 | 讓你網路上的其他裝置可以存取（`localhostOnly: false`）。不能和 `--local` 一起使用 |
| `--local` | 無 | 設定檔中的存取範圍；新的設定檔為 *this machine only*（僅限本機） | 僅限本機存取 |
| `--new-token` | 無 | 保留 token；新的安裝會得到隨機的 token | 產生新的中繼 token。<kbd>0.9.27 新增</kbd> 它的輸入和輸出都需要終端機，並會詢問 `Type NEW to make a new relay token (the current one stops working):`；輸入 `NEW` 以外的任何內容都不會變更任何東西（以 1 結束）。舊 token 會失效；已登入的瀏覽器保持登入，agent 也會繼續運作 |
| `--autostart` | `signin`、`boot` 或 `off` | 目前生效的模式 | <kbd>0.9.15 新增</kbd> 不經詢問直接切換自動啟動，和 [`oar autostart`](#autostart) 的作用相同：在 Windows 上是登入項目或開機任務（一次系統管理員提示），在 Linux 上是服務。僅限全域安裝：git 檢出會被拒絕，且不會寫入任何東西 |
| `--defaults` | 無 | 關閉 | 什麼都不問，即使在終端機中也一樣，並且不經詢問就重新啟動執行中的中繼 |
| `--start` | 無 | 關閉 | 僅限全域安裝（安裝程式會使用它）。在有 systemd 使用者 session 的環境中，它也會寫入服務 unit；接著啟動中繼，有服務時透過服務啟動。在 git 檢出中會被忽略 |
| `--migrate-from` | 一個資料夾 | 無 | 把專案改名之前的 git 檢出的狀態（`<folder>/server`）複製到 OAR 的狀態資料夾。來源絕不會被更動。仍有中繼從那裡執行時，複製會被擋下。僅限全域安裝。每次你指定資料夾它都會執行：已經搬過、資料庫仍在的資料夾只會顯示 `<state folder> is already migrated from <folder>; nothing to do.`；沒有東西可搬的資料夾會報錯（`Nothing to migrate from <folder>: <reason>.`）；狀態資料夾的資料庫中已經有對話時，它會拒絕，不會覆寫任何東西。見[檔案與資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#migrate) |

沒有任何東西在某個連接埠上回應、而且這台機器可以綁定它時，該連接埠就是空閒的。這個安裝自己正在執行的中繼所用的連接埠也算空閒。在 WSL 中，Windows 占用的連接埠也會被拒絕。對於連接埠 3333 已被占用的新設定檔，setup 會顯示 `Port 3333 is in use — using <port>.`。全域安裝也會從先前的受管理設定資料夾自動搬入一次狀態，不需要這個選項。

它的步驟：

1. 搬移舊狀態（全域安裝）：先前的受管理設定資料夾會自動搬一次，或者搬 `--migrate-from` 指定的資料夾。`[oar] Migrated <folder or "earlier relay state"> into <state folder> (<n> items, sources untouched; receipt in backups/MIGRATION.md).`
2. 寫入 `config.json`（在 Windows 以外權限為 600），並印出 `[oar] Wrote <path>`。新的設定檔包含 `port`、`localhostOnly`、`pollIntervalMs`（3000）、`processingTimeoutMs`（600000）和 `conversationSessionMode`（`isolated`）。<kbd>0.9.27 新增</kbd> 它不含 token：setup 會把中繼 token 的雜湊存放在資料目錄的 `relay-secrets.json` 中，並把舊版本的 `authToken` 從設定檔中移除。
3. <kbd>0.9.15 新增</kbd> 依 `--autostart` 或問題的答案切換自動啟動（全域安裝）。它會以該模式執行 [`oar autostart`](#autostart)，並印出它的輸出行。
4. 如果中繼正在執行，且 token、連接埠或存取範圍有變更，它會重新啟動中繼，並等待中繼以新設定回應。在終端機中它會詢問 `The relay is running. Restart it now to apply the change? [Y/n]`；回答否時印出 `The running relay keeps its earlier settings until it restarts: oar restart`。沒有終端機時，它不經詢問直接重新啟動。
5. 印出中繼 URL，並在手機能連到該位址時印出 QR 碼（區域網路存取，且網路位址不是 WSL 內部的位址）。<kbd>0.9.27 新增</kbd> 它剛產生的 token 會放進那個位址一次，並在單獨的一行接著列出：`Relay token (shown once, keep it in your password manager): <token>`。輸出端沒有終端機時，setup 不會印出 token：`A new relay token was made and stored as a hash; it is not printed without a terminal. To get one you can see, run in a terminal on this host: oar setup --new-token`。如果自動啟動步驟沒有成功，它接著會顯示 `The config is written; the autostart step did not go through (see above).` 並以 1 結束。
6. 中繼沒有在執行時，說明如何啟動它：`oar start`（沒有服務時會附上 `oar service install` 的提示）；在 git 檢出中則是 `npm start`。

| 結束代碼 | 時機 |
|---|---|
| 0 | 設定檔已寫入，且要求的重新啟動或啟動已成功 |
| 1 | 連接埠被占用；中繼沒有重新啟動或沒有啟動起來；搬移被拒絕或失敗（有中繼從來源或在狀態資料夾上執行、那裡的資料庫已有對話、你指定的資料夾沒有東西可搬）；自動啟動步驟沒有成功；在 git 檢出中使用 `--autostart` |
| 2 | `--port` 不是 1 到 65535 的數字（`--port expects a number from 1 to 65535.`）、`--autostart` 不是 `signin`、`boot` 或 `off`（`--autostart expects signin, boot or off.`），或同時指定了 `--lan` 和 `--local` |
| 130 | 在問題中按 Ctrl+C |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

在背景啟動中繼，並印出中繼 URL（<kbd>0.9.27 新增</kbd> 不含 token，也不含 QR 碼）。<kbd>0.9.46 新增</kbd> 在一個正在執行的較舊中繼旁邊，它會以結束代碼 78 拒絕：請改用這個 `oar` 重新啟動那個中繼，或加 `--force` 仍要啟動（參見[版本檢查](#version-check)）。它需要設定檔：沒有設定檔時會印出 `No config yet — run: oar setup`。沒有自己服務的 git 檢出會被拒絕（`This is a git checkout — start the relay with: npm start, or run it as a service: node bin/oar.js service install`）。兩者都以 1 結束。<kbd>0.9.20 新增</kbd> 在已安裝服務的檢出中，`node bin/oar.js start` 會啟動該服務（[`oar service`](#service-linux)）。

- 已經有回應的中繼不會被動到：`The relay is already running. It keeps the version and settings it started with until you restart it: oar restart`。
- 如果中繼以 `oar setup` 之前的設定執行，`oar start` 會說明這一點，並指向 `oar restart`。
- 安裝了 systemd 使用者服務時（Linux），會啟用並啟動該服務。否則中繼會以背景處理程序啟動，在終端機關閉後繼續執行，並把 `server.log` 和 `server-err.log` 寫到記錄資料夾。重新開機後，請再執行一次 `oar start`，或設定[登入時啟動](#service)。
- 它最多等待 20 秒讓中繼回應，如果它啟動的處理程序結束了，就提早停止等待。接著顯示：`The relay did not come up — see <log folder>/server-err.log`（透過服務時為 `see journalctl --user -u oar`）。<kbd>0.9.14 新增</kbd> 當有存活的中繼持有鎖定檔時，第二行會指出該鎖定檔並說明該怎麼做：`The lock <path> is held by relay process <pid> (started <time>): oar stop, or end process <pid>.`。當鎖定檔指向一個無法判斷是否為中繼的處理程序時：`The lock <path> names process <pid>, which cannot be told to be a relay: if no relay is running, end process <pid> or delete the lock.`
- <kbd>0.9.14 新增</kbd> 仍在把它至今使用的資料庫搬過來的中繼（更新到 0.9.14 後的第一次啟動）不算失敗：`oar start` 會顯示 `The relay (process <pid>) is bringing over the database it ran on until now (…) and is still running; it answers once that is done.`，並指出它的記錄檔。<kbd>0.9.20 新增</kbd> 中繼在新版本的遷移之前備份資料庫時（`is backing up its database … before this version's migrations`），或在等待正在寫入副本的 [`oar backup`](#backup) 時，也是如此。
- 對於中繼仍在啟動中的鎖定檔，會最多等待 5 秒。較早版本留下、且中繼沒有回應的鎖定檔會被移除（`Removing a leftover relay lock`）；<kbd>0.9.14 新增</kbd> 這個版本寫入的鎖定檔則交給中繼處理，中繼會自己辨認過時的鎖定檔（見[每個資料目錄一個中繼](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#lock)）。
- 連接埠被其他程式占用，或被使用其他 token 的中繼占用時：`Port <port> is in use by another program, or by a relay with another token.`，並提示用 `oar setup --port <port>` 選擇其他連接埠。
- 在 WSL 中，Windows 占用該連接埠時會發出警告（[WSL](#wsl)）。

結束代碼 0：中繼正在執行，或仍在搬移它的資料庫。結束代碼 1：沒有設定檔、git 檢出、連接埠被占用，或中繼沒有啟動起來。

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

需要設定檔（沒有時以 1 結束）。

- 中繼會透過它自己的介面被要求停止，並在沒有回合執行時停止。如果有回合在執行，會印出 `Waiting for the relay's running turns to finish …`。`oar stop` 最多等待 30 秒，然後印出 `The relay is stopped.`，或 `The relay is still busy; it stops by itself when its running turns finish (at once: oar stop --now).`。兩者都以 0 結束。
- <kbd>0.9.20 新增</kbd> 在 systemd 服務下也是如此。unit 仍保持啟用，那一行還會加上 `The service stays enabled: it starts again at the next boot, or with: oar start`。在 0.9.20 之前，服務會立即被停止。
- `--now` 不會等待。在服務下，它會執行 `systemctl --user stop oar`，這會結束執行中的回合，並顯示 `The relay service is stopped. It starts again at the next boot (without lingering: at the next login); to take it out: oar service remove`。沒有服務時，它會要求中繼立即停止。在服務下，沒有回應的中繼也會以相同方式透過 `systemctl` 停止。
- <kbd>0.9.27 新增</kbd> `--now` 在終端機上會先詢問 `Stop the relay now? Running turns are cut off. [y/N]`。沒有終端機時，它需要 `--yes`，否則會顯示 `No terminal to ask on. To go ahead without the question, run: oar stop --now --yes`（以 1 結束）。這是為了防止手誤，並不是一種保護。
- <kbd>0.9.27 新增</kbd> 沒有服務時，`oar` 會用它自己的 [agent token](#agent-token)，直接經由迴路位址向中繼提出要求。舊版本的中繼，或經過 proxy 的呼叫，會回應 `The relay refused: stopping it is for you to do in the web UI (︙ → Restart web relay), since the oar command holds an agent token, not the relay token.`
- 沒有中繼在執行：`The relay is not running.`，以 0 結束。
- 連接埠被其他東西占用：`Port <port> is in use by another program, or by a relay with another token.`，以 1 結束。如果鎖定檔指向這個安裝的一個存活處理程序，第二行會列出它的處理程序 ID，並請你用 [**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)（︙ → 重新啟動網頁中繼）從它的網頁介面重新啟動它，或結束該處理程序。
- `The relay did not accept the stop request.` 或 `systemctl` 失敗：以 1 結束。

在 Windows 上，以及服務已安裝但未執行時，中繼會透過它自己的介面停止；在那裡，`--now` 會要求它不要等待。停止對執行中的回合有什麼影響，請見[重新啟動中繼](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)。

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

重新啟動執行中的中繼，讓它載入新版本並重新讀取設定檔，然後印出中繼 URL。已停止的中繼則會被啟動，和 [`oar start`](#start) 一樣。需要設定檔。

- <kbd>0.9.20 新增</kbd> systemd 服務正在執行時，中繼同樣會被要求重新啟動，並等待它執行中的回合。接著它會把重新啟動交給 systemd，由 systemd 以磁碟上的程式碼重新啟動整個服務。在 0.9.20 之前，systemd 會立即重新啟動它，執行中的回合會結束。
- `--now` 不會等待。在服務下，它會在清除 unit 的重新啟動退避之後執行 `systemctl --user restart oar`，執行中的回合會結束（[重新啟動中繼](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)）。沒有服務時，中繼會立即重新啟動，就像 **Restart now**（立即重新啟動）一樣。在服務下，沒有回應或拒絕要求的中繼也會以相同方式透過 `systemctl` 重新啟動。<kbd>0.9.27 新增</kbd> 和 `oar stop --now` 一樣，它在終端機上會詢問 `Restart the relay now? Running turns are cut off. [y/N]`，沒有終端機時則需要 `--yes`。
- 中繼會被要求重新啟動，並等待它執行中的回合。指令最多等待 60 秒，直到中繼在設定檔的連接埠上以設定檔的 token 回應，然後印出 `The relay restarted.`。如果仍有回合在執行：`The relay is still busy; it restarts by itself when its running turns finish.`，以 0 結束。<kbd>0.9.13 新增</kbd> 這次重新啟動會像 **🌄 Restart web relay** 一樣排入佇列：瀏覽器會顯示它的橫幅，並在 **Ask after a queued relay restart has waited**（排入佇列的中繼重新啟動等待多久後詢問）設定的時間過後，在那裡詢問要立即重新啟動、繼續等待還是取消（[重新啟動會等待](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#queued)）。
- 以 1 結束並顯示 `The relay came back on its earlier port and token: it was started with fixed ones (on its command line). Stop it, then run: oar start`：在命令列上指定了連接埠和 token 啟動的中繼（例如由舊版的 [`oar copilot`](#copilot) 啟動）會保留它們。
- 以 1 結束並顯示 `The relay did not accept the restart request. Restart it from the web UI (︙ → Restart web relay).`（[Restart web relay](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)）、`systemctl --user restart oar failed`，或 `The relay did not come back — see <log folder>/server-err.log`（透過服務時為 `see journalctl --user -u oar`）。
- 連接埠被其他東西占用：與 [`oar stop`](#stop) 相同的訊息，以 1 結束。

<a id="status"></a>

## `oar status`

```bash
oar status
```

印出中繼的狀態，並以腳本可以檢查的代碼結束。<kbd>0.9.46 新增</kbd> 它只讀取：不啟動任何東西，也不寫入或刪除任何檔案，包括中繼的鎖。

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| 行 | 意義 |
|---|---|
| `Not set up yet — run: oar setup` | 沒有設定檔；前面只有版本那一行 |
| `OAR <version>, schema <n>` | <kbd>0.9.46 新增</kbd> 這個 `oar` 的版本和它認識的 schema |
| `Relay: <version>, schema <n>` | <kbd>0.9.46 新增</kbd> 正在執行的中繼的。沒有中繼回應時：`Database: schema <n> (<path>)`，讀取時不做改動；schema 0 是一個還沒有 0.9.46 或更新版本在其上啟動過的資料庫。對於持有鎖、但不回應的較舊中繼：`Relay: an older OAR, version unknown (process <pid> holds its lock)` |
| `The relay is running on port <port> (<access>): <url>` | 中繼接受 `oar` 的 token 並回應。*Access* 為 *LAN access*（區域網路存取）或 *this machine only*。URL 不含 token |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>0.9.46 新增</kbd> 一個存活的處理程序持有中繼的鎖，但中繼不回應：它正在啟動、恢復或一直啟動失敗。這一行會指出它的 `relay-console.log` |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>0.9.46 新增</kbd> 中繼在執行，但它的磁碟不接受寫入；參見[中繼停止接受新工作](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#storage-hold) |
| `This oar (…) is older than …` / `is newer than …` | <kbd>0.9.46 新增</kbd> 版本不相符；參見[版本檢查](#version-check) |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | 連接埠上沒有任何回應 |
| `Port <port> is in use by another program, or by a relay with another token.` | 有東西回應，但不是這個中繼搭配這個 token |
| `Owner token: <state>` | <kbd>0.9.27 新增</kbd> 是否已設定中繼 token：`set (hashed)`。絕不會顯示 token 本身 |
| `Service: <state>` | *installed, running*（已安裝，執行中）、*installed* 或 *not installed*（未安裝）；<kbd>0.9.20 新增</kbd> unit 屬於另一個安裝時為 *not installed (oar.service belongs to another OAR install)*（未安裝，oar.service 屬於另一個 OAR 安裝）。沒有可回報的內容時省略：macOS、沒有 systemd 使用者 session 的 Linux、Linux 以外的 git 檢出 |
| `Tunnel: <state>` | 只在設定檔中開啟了內建的 Cloudflare tunnel 時出現。中繼執行中時：`running`、`not connected`、`not connected (<reason>)` 或 `off: <reason>`。否則為 `managed (cloudflared: <path>)` 或 `managed, cannot start: <reason>` |
| 警告 | 在變更了連接埠或 token 的 `oar setup` 之後顯示 `The relay runs with its earlier settings; restart it to apply the new ones.`；在 WSL 中，則是 Windows 占用了該連接埠 |

結束代碼 0：中繼正在執行（<kbd>0.9.46 新增</kbd> 處於儲存保護時也是）。結束代碼 3：中繼已停止、連接埠被其他東西占用，或沒有設定檔。<kbd>0.9.46 新增</kbd> 結束代碼 4：一個存活的中繼處理程序持有鎖但沒有回應。

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

印出要在瀏覽器中開啟的位址，方式與 `oar setup` 的結尾相同。<kbd>0.9.27 新增</kbd> 它不會印出 token：中繼只保存 token 的雜湊，所以沒有任何檔案存有可以印出的 token。需要設定檔（沒有時以 1 結束）。其他情況以 0 結束。

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- 使用區域網路存取時，位址是這台機器第一個非內部的 IPv4 位址，第一行之後會接著它的 QR 碼。
- 使用區域網路存取但沒有網路位址時：`LAN access is on, but this machine has no network address.`。在 WSL 預設的（NAT）網路模式中，位址是 WSL 內部的位址；輸出會說明這一點，並提出 tunnel 或鏡像網路模式作為解法。這些情況下不會有 QR 碼。
- 執行中的中繼回報 tunnel 位址時，接著會有一行 `Tunnel URL:`，以及它的 QR 碼。
- 最後一行會顯示 `The relay is not running. Start it with: oar start`，或在設定變更後，說明中繼會以先前的設定執行，直到 `oar restart`。

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>0.9.27 新增</kbd>

印出一個登入連結和它的 QR 碼，讓一個瀏覽器不需要中繼 token 就能登入，只能使用一次，10 分鐘內有效：

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- 連結是給手機能連到的位址用的：tunnel，否則是區域網路位址。存取範圍僅限本機時，它會顯示 `That address is this machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.`
- 它只能在終端機中運作：輸入和輸出都沒有終端機時，它會顯示 `oar url --sign-in prints a sign-in link only in a terminal (stdin and stdout); --yes does not change that. In the web UI: Settings → Security → Sign in another device.` 設定了 `OAR_AGENT_TOKEN` 時（agent 的 shell），以及中繼沒有在執行時，它也會拒絕。
- 新的連結會取代前一個，前一個就此失效；指令會告訴你這一點。
- 中繼在 10 分鐘內最多產生 3 個這樣的連結。其他每個已登入的瀏覽器都會被告知這次新的登入（[新登入通知](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#new-signins)），瀏覽器清單會為它顯示 *from the terminal (oar url --sign-in)*。
- 這些都不是防範同一台機器上 agent 的界線；見[這些防護的限制](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#not-closed)。

<a id="agent-token"></a>

## `oar agent-token` <kbd>0.9.27 新增</kbd>

```bash
oar agent-token
```

為中繼主機上的腳本印出一個 agent token（`oara1_…`）。請以 `Authorization: Bearer <token>` 送出它：它能開啟 agent 可以使用的路由，例如 `relay_tool`，或將重新啟動排入佇列，但絕不包含屬於你的路由（見 [agent 可以做什麼](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tokens)）。<kbd>0.9.47 新增</kbd> 它透過 `relay_tool` `send` 對 session 下提示詞；直接的 `POST /api/message` 只在 **Settings → Security → Direct prompts from host scripts**（設定 → 安全性 → 來自主機腳本的直接提示）開啟時才可以（見[來自 agent 和腳本的提示](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#prompts)）。它不是中繼 token，中繼 token 不存在任何檔案中。在 session 中，`OAR_AGENT_TOKEN` 已經設定好了。中繼第一次啟動之前，它會顯示 `No agent token yet: the relay makes its agent key at its first start (oar start).` 並以 1 結束。

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

從 npm 安裝較新的 OAR 版本，並要求執行中的中繼重新啟動。它相當於 **Settings → General**（設定 → 一般）中 **Update** 按鈕的終端機版本（[更新 OAR](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#web)）。git 檢出會印出 `This install runs from a git checkout — update with git pull, then restart the relay.` 並以 1 結束。

| 選項 | 值 | 預設值 | 效果 |
|---|---|---|---|
| `--beta` | 無 | 關閉 | 從更新 manifest 取用 beta 通道的版本（[通道](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#channels)）。沒有這個選項時，beta 版本會跟隨 beta 通道，其他版本則跟隨 stable。沒有版本的通道會退回 stable |
| `--to` | `X.Y.Z`，可加上預發行標記（`X.Y.Z-beta.N`） | 該通道的最新版本 | 直接從 npm 安裝這個確切的版本，不經過 manifest。較舊的版本也可以；它不會和執行中的版本比較 |

> [!WARNING]
> **--to 要用空格分隔**
>
> `--to 0.9.2` 可以運作。`--to=0.9.2` 能通過命令列的檢查，但會被忽略：`oar update` 接著會安裝該通道的最新版本。

它的步驟：

1. 沒有 `--to` 時，取得 `https://oar.sh/latest.json`（5 秒）；每次執行都會這麼做，不論網頁介面中的[自動檢查](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#check)是否開啟。
2. 如果通道的版本沒有比執行中的版本新：`Already up to date (<version>).`，以 0 結束。
3. 印出 `Updating @oar-sh/oar <old> -> <new> ...` 並執行 `npm install -g @oar-sh/oar@<version>`。在 Windows 以外，它會執行與執行 `oar` 的 Node.js 位於同處的 npm，安裝到套件所在的 prefix；在 Windows 上則是 `npm.cmd`。npm 會印出它自己的輸出；接著是 `Installed @oar-sh/oar@<version>.` <kbd>0.9.24 新增</kbd> 它不傳入任何 `--allow-scripts`，因為 0.9.24 沒有任何套件有安裝腳本；0.9.23 會傳入 `--allow-scripts=koffi`。<kbd>0.9.33 新增</kbd> 它會傳入 `--ignore-scripts`。見 [npm 12 與安裝腳本](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allow-scripts)；`--to 0.9.23` 則見[退回 0.9.23](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#downgrade-0-9-23)。
4. <kbd>0.9.23 新增</kbd> 在 Termux、32 位元 ARM 和 FreeBSD 上，會像 [`oar build-native`](#build-native) 那樣建置 SQLite 綁定。<kbd>0.9.33 新增</kbd> 在第 3 步之前，它會檢查有沒有 node-gyp、Python 3、make（FreeBSD 上是 `gmake`）和 C++ 編譯器；缺少其中之一時：`Not updated to <version>: its SQLite binding could not be built here (…).`，以及該安裝什麼，以 1 結束，而且什麼都沒有安裝。建置失敗時，如果 better-sqlite3 版本相同，它會保留正在使用的綁定，否則會重新安裝執行中的版本：`Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.`，以 1 結束。只有這也失敗時：`The relay keeps running the version it has loaded. Run oar build-native, then restart it.`，以 1 結束。失敗之後都不會要求重新啟動。
5. <kbd>0.9.28 新增</kbd> 移除舊版 `oar copilot` 寫入 `~/.copilot/extensions/web-relay/` 的 Copilot CLI 擴充功能包裝程式，因為它現在會讓 Copilot CLI 每次啟動都失敗：`Removed the Copilot CLI wrapper an earlier version wrote: <path>`。手動編輯過的包裝程式，或它的擴充功能仍然存在的包裝程式（屬於另一個舊版的安裝），會保留下來。
6. 如果有中繼在執行，會要求它在佇列閒置時重新啟動（`Relay restart requested — it restarts once the queue is idle.`）；沒有中繼時則顯示 `No running relay detected — the update loads on the next start.`。要求被拒絕時會印出 `Could not request a relay restart; restart it manually to load the update.` <kbd>0.9.27 新增</kbd> 它會用 `oar` 自己的 [agent token](#agent-token) 提出要求。

> [!NOTE]
> **從 0.9.26 或更舊的版本更新，且沒有 systemd 服務時**
>
> 更新到 0.9.27 之後，由 `oar start`（macOS，或沒有使用者服務的 Linux）、Windows 自動啟動或舊版 `oar copilot` 啟動的中繼，需要自己停止並啟動一次：它的監看處理程序的命令列上仍然帶著舊的中繼 token。見 [0.9.27 的升級說明](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#upgrade-0-9-27)。

結束代碼 0：已安裝，或已是最新版本。結束代碼 1：git 檢出；`--to` 不是像 `0.9.2` 這樣的版本；無法取得 manifest（`Could not fetch <url>.`）、它的 `schemaVersion` 不是 1，或它沒有可用的版本；`npm install` 失敗（`the running install is unchanged`）；<kbd>0.9.23 新增</kbd> SQLite 綁定沒有建置成功。

| 變數 | 效果 |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | 封鎖 manifest 請求。`oar update` 接著會以 1 結束，並指向仍然可用的 `oar update --to X.Y.Z` |
| `OAR_UPDATE_MANIFEST_URL` | 改從這個 URL 讀取 manifest |

<a id="build-native"></a>

## `oar build-native` <kbd>0.9.23 新增</kbd>

```bash
oar build-native [--force]
```

在已安裝的套件中建置 better-sqlite3 的 SQLite 綁定。better-sqlite3 為 x64 和 arm64 上的 Linux、macOS 和 Windows 附帶預先建置的綁定；在這些平台上，這個指令會印出 `better-sqlite3 ships a prebuilt SQLite binding for <platform>-<arch>; nothing to build.` 並以 0 結束，所以安裝程式可以在任何地方執行它。在其他任何地方，也就是 Android 上的 Termux、32 位元 ARM 和 FreeBSD，它會用 node-gyp 編譯綁定：優先使用 npm 附帶的 node-gyp，否則<kbd>0.9.33 新增</kbd> 使用全域安裝的那個（`npm install -g --ignore-scripts node-gyp`）；它不再退而使用 `npx --yes node-gyp`。它需要 Python 3、make 和 C++ 編譯器；在 Termux 上請執行 `pkg install python clang make`。在 git 檢出中則是 `node bin/oar.js build-native`。

| 選項 | 值 | 預設值 | 效果 |
|---|---|---|---|
| `--force` | 無 | 關閉 | 在附帶預先建置綁定的平台上也進行建置。這只用來測試建置工具：better-sqlite3 會優先載入它預先建置的綁定 |

它會印出 `Building the SQLite binding of better-sqlite3 for <platform>-<arch> in <folder>; this takes a few minutes.`，接著是建置本身的輸出，然後用新的綁定開啟一個資料庫來檢查，最後印出 `The SQLite binding is built.` 建置最多可進行 30 分鐘，逾時就會被停止。失敗時，它會印出 `The build of the SQLite binding failed: <reason>.`；缺少工具時，還會說明要安裝什麼：在 Termux 上是 `Install the build tools first: pkg install python clang make, then run oar build-native again.`，在其他地方是 `Install Python 3, make and a C++ compiler (build-essential on Debian and Ubuntu), then run oar build-native again.` 沒有這類提示時，它會印出建置輸出的結尾。

**Update** 按鈕和 [`oar update`](#update) 在這些平台上會在中繼重新啟動之前自行執行同樣的建置。沒有綁定就啟動的中繼會印出以下內容，然後結束：

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

結束代碼 0：已建置，或不需要建置。結束代碼 1：建置失敗，或建置出的綁定無法載入。

<a id="sdk"></a>

## `oar sdk` <kbd>0.9.24 新增</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

中繼會隨需下載 [agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks)。`oar sdk` 和 `oar sdk status` 會印出與 [`oar doctor`](#doctor) 中 agent SDK 部分相同的幾行，只從磁碟讀取，並以 0 結束。

`oar sdk install` 會立刻安裝其中一個，不經中繼，適用於網頁介面出了問題的無介面主機：`claude` 是 Claude、Claude API 和 DeepSeek 對話所用的 Claude Agent SDK，`cursor` 是 Cursor SDK，`koffi` 是 Windows 輔助元件，僅限 Windows。它使用與中繼相同的資料夾、版本、限制和鎖定，所以如果中繼在此期間正在安裝同一個 SDK，它會等待中繼完成。npm 的輸出會即時顯示在終端機上。在 git 檢出中則是 `node bin/oar.js sdk install …`。

| 選項 | 值 | 預設值 | 效果 |
|---|---|---|---|
| `--reinstall` | 無 | 關閉 | 再次安裝固定的版本，即使它已經安裝 |

它最後會印出 `[oar] <SDK> <version> is ready in <folder>.` 並以 0 結束。安裝失敗時，它會印出 SDK 和錯誤，並以 1 結束，例如 `[oar] Windows helper (koffi) is not available on this platform (linux-x64).` 沒有指定 SDK 時，它會印出 `[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` 並以 2 結束。<kbd>0.9.27 新增</kbd> `--reinstall` 失敗時會說明這一點，並指出仍在使用的資料夾：`[oar] <SDK>: the reinstall failed: <reason>. The installed folder <folder> stays in use.`，並以 1 結束；以前它會說 SDK 已就緒。

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

讓中繼在每次登入時啟動。單獨的 `oar service` 等同於 `oar service status`。git 檢出會被拒絕（以 1 結束），<kbd>0.9.20 新增</kbd> Linux 例外。[自動啟動中繼](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)頁面從擁有者的角度說明這個服務。

<a id="service-linux"></a>

### Linux

一個 systemd *使用者* unit，也就是 `~/.config/systemd/user/` 中的 `oar.service`。它以這個安裝的設定檔、資料目錄和記錄資料夾，以及你 shell 的 `PATH` 加上 `~/.local/bin` 和目前使用的 Node.js 所在資料夾來執行中繼。<kbd>0.9.20 新增</kbd> 當機之後，中繼自己的監督程序會再啟動它兩次；之後由 systemd 在 2 秒後啟動它，接著等待時間逐漸加長，最長 5 分鐘，而且絕不放棄（systemd 254 之前：每 10 秒一次）。到 0.9.19 為止，systemd 會在當機 5 秒後重新啟動它。

| 子指令 | 作用 |
|---|---|
| `install` | 需要設定檔。寫入 unit；執行 `loginctl enable-linger`，讓中繼在登出後繼續執行（若失敗，會印出讓你自己執行的指令）；重新載入 systemd；停止你手動啟動的中繼，讓服務可以使用該連接埠；啟用並啟動服務。如果那個中繼沒有停止，服務會被啟用，並在下次開機時接手（沒有 lingering 時則是下次登入時），或在那個中繼停止、你執行 `oar start` 之後接手。服務已在執行而 unit 有變更時：`The new unit applies at the next restart: oar restart --now` |
| `remove` | 停用並停止服務、刪除 unit、重新載入 systemd。沒有服務時顯示 `The service is not installed.` |
| `status` | `Service: installed, running`、`installed, not running`、`not installed`，或 <kbd>0.9.20 新增</kbd> `not installed for this install`。接著是 `Unit: <path> (<whose>)`、`oar.service.d/` 中每個檔案各一行 `Drop-in: <file> (your own settings, kept)`，以及 lingering 關閉時的 `Lingering is off: the relay stops when you log out.` |

<kbd>0.9.20 新增</kbd> *Whose* 是 `written by OAR for this install`、`written by an earlier OAR version`、`written by OAR for another install (<folder>)` 或 `hand-made`。手動建立或屬於另一個安裝的 unit，`install`、`remove` 和 `oar setup --start` 都會讓它保持原樣，並寫出它的路徑；接著 `install` 和 `remove` 會以 1 結束：

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| 選項 | 效果 |
|---|---|
| `--replace` | <kbd>0.9.20 新增</kbd> 先在旁邊保留一份副本 `oar.service.bak`（該名稱已被使用時為 `oar.service.bak-2`），再以這個安裝的 unit 取代手動建立的 unit（`install`），或移除它（`remove`）：`Kept a copy of <unit> as <copy>` |

<kbd>0.9.20 新增</kbd> 在 git 檢出中，`node bin/oar.js service install` 會寫入一個 unit，在檢出中執行 `node server/server.js`，使用檢出自己的設定檔、資料和記錄，和 `npm start` 一樣。你在 shell 中設定的變數，例如 `COPILOT_WEB_RELAY_DATA_DIR`，不會被帶過去；`install` 會逐一寫出它們，並說明要把它們放進 `oar.service.d/` 中的檔案。只有當手動建立的 unit 的 `ExecStart` 執行 `<checkout>/server/server.js` 時，它才算作檢出的服務。

沒有 systemd 使用者 session 時，指令會說明這一點並以 1 結束。在 WSL 中，訊息還會說明如何開啟 systemd：在 `/etc/wsl.conf` 的 `[boot]` 下加入 `systemd=true`，然後從 Windows 執行 `wsl --terminate <distro>`。

<a id="service-windows"></a>

### Windows

你啟動資料夾中的一個項目會在你登入時啟動中繼。

| 子指令 | 作用 |
|---|---|
| `install` | 需要設定檔。開啟登入時啟動；它不會立即啟動中繼（`Start it now with: oar start`） |
| `remove` | 關閉登入時啟動：`Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`、`on, at boot (scheduled task)` 或 `off` |

透過排程工作在開機時啟動，要用 [`oar autostart boot`](#autostart) 設定，或在網頁介面的 **Settings → General → Autostart (Windows)**（設定 → 一般 → 自動啟動，Windows）中設定（[Windows](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows-boot)）。只要該工作處於就緒狀態，`install` 和 `remove` 就會拒絕執行（以 1 結束），並顯示 `The relay starts at boot through a scheduled task. Change that with oar autostart signin|off, or in the web UI: Settings → General → Autostart (Windows).`；`status` 會回報它。

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start`，每個子指令都以 1 結束。

結束代碼 0：完成，或 `status`。結束代碼 1：Linux 以外的 git 檢出、macOS、沒有 systemd 使用者 session、`install` 時沒有設定檔、沒有 `--replace` 的手動建立 unit、Windows 上有排程的開機任務，或 `install` 之後中繼沒有啟動起來。結束代碼 2：這三個以外的子指令，或第二個子指令。

<a id="autostart"></a>

## `oar autostart` <kbd>0.9.15 新增</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

切換這個安裝的中繼如何自行啟動。單獨的 `oar autostart` 等同於 `oar autostart status`。git 檢出會被拒絕（`This is a git checkout — autostart is for global installs.`，以 1 結束）。`signin` 和 `boot` 需要設定檔；`off` 和 `status` 不需要。[自動啟動](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows)從擁有者的角度說明這些模式。

<a id="autostart-windows"></a>

### Windows

| 子指令 | 作用 |
|---|---|
| `signin` | 在你的啟動資料夾中寫入項目，若有開機任務則將它移除（一次系統管理員提示）。印出 `The relay starts when you sign in to Windows.`。它不會立即啟動中繼 |
| `boot` | 註冊排程工作 `oar-relay` 和它的啟動器（一次系統管理員提示：`Confirm the administrator prompt to register the boot task …`），並移除登入項目。印出 `The relay starts at boot, before anyone signs in (scheduled task \oar-relay).`。已經處於開機模式時，它不做任何變更，也不會要求提示；如果產生的啟動器不見了或來自較早的版本，它會再次註冊工作，需要一次系統管理員提示 |
| `off` | 移除開機任務（一次系統管理員提示）和登入項目。`Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | 模式和每個項目，各自標示 `(generated by OAR)` 或 `(hand-made)`；見[狀態](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows-status) |

系統管理員提示會出現在這台電腦本機的桌面上，最多等待 2 分鐘。只有 `schtasks` 呼叫以提升的權限執行。拒絕提示不會變更任何東西（`Nothing changed: the administrator prompt was declined.`）。使用 `--replace` 切換後，每份副本都會列出名稱：`Kept a copy of <entry> as <copy>`。在提示之後失敗的切換，會把它刪除的工作放回去，它的錯誤行以 `Copies kept: …` 結尾。

只有 OAR 產生的項目會被刪除或覆寫。如果手動建立或編輯過的項目會留在新模式旁邊，或會被新模式取代，就不做任何變更，並列出該項目的名稱；見[非 OAR 建立的項目](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows-hand-made)。

| 選項 | 效果 |
|---|---|
| `--replace` | 以 OAR 自己的項目取代手動建立的項目。它會先為每個項目保留一份副本，以 `<name>.bak` 的形式存放在 OAR 資料夾中：啟動器的副本放在它旁邊，工作的副本是匯出的 XML（`<task>.task.xml.bak`），啟動資料夾項目也一樣保留副本。沒有 `--replace` 時，手動建立的項目絕不會被變更 |

無法讀取的開機任務，例如 *Access is denied*（拒絕存取），會擋下每次切換，包括 `--replace`：`Nothing changed: the boot task could not be read (<reason>).`

<a id="autostart-other"></a>

### Linux 與 macOS

在 Linux 上，這些子指令對應到 [`oar service`](#service)：`signin` 和 `boot` 執行 `oar service install`，`off` 執行 `oar service remove`，`status` 執行 `oar service status`。有 lingering 時，服務會在開機時啟動。在 macOS 上：`Autostart is not supported on macOS yet. Start the relay with: oar start`，以 1 結束。

結束代碼 0：完成，或 `status`。結束代碼 1：git 檢出、macOS、`signin` 或 `boot` 沒有設定檔、有手動建立的項目擋路、系統管理員提示被拒絕或失敗、無法讀取的開機任務，或無法變更的登入項目；在 Linux 上則是 `oar service` 的那些情況。結束代碼 2：其他子指令、第二個子指令，或其他選項。

<a id="uninstall"></a>

## `oar uninstall` <kbd>0.9.15 新增</kbd>

```bash
oar uninstall [--purge] [--yes]
```

把 OAR 從這台機器上移除，並保留你的資料。git 檢出會被拒絕（`This is a git checkout — there is no global package to uninstall.`，以 1 結束）。<kbd>0.9.27 新增</kbd> 在終端機上它會先詢問 `Uninstall OAR? The relay stops and the package is removed (the data stays unless --purge). [y/N]`；沒有終端機時則需要 `--yes`。加上 `--purge` 時，它接著會問它的問題（見下方）；然後依序：

1. 停止中繼，和 [`oar stop`](#stop) 一樣：它會等待執行中的回合。之後仍在忙碌的中繼會讓指令結束（`The relay finishes its running turns first; it stops by itself after them.`），其他東西都不會變更。持有鎖定檔卻不回應的中繼（正在搬移資料庫或正在啟動）也會讓指令結束：`The relay (process <pid>) is bringing over its database and does not answer yet; once oar status says it runs, run oar uninstall again.`，或 `A relay (process <pid>) holds <lock> without answering; stop it (oar stop, or end process <pid>).`
2. 移除 OAR 為這個安裝產生的自動啟動項目：在 Windows 上是開機任務（一次系統管理員提示）以及它的啟動器和工作 XML，還有登入項目；在 Linux 上是 systemd unit，前提是它是 `oar service install` 寫入的那一個。接著是舊版 `oar copilot` 為這個安裝寫入的 Copilot CLI 擴充功能包裝程式，位於 `~/.copilot/extensions/web-relay/`。手動建立或修改過的項目或包裝程式，或屬於另一個安裝的項目，會保留下來並列出名稱（`Left as it is: <path> (hand-made)`）。
3. 加上 `--purge` 時，刪除資料（見下方）。
4. 在背景啟動 `npm uninstall -g @oar-sh/oar`，使用與執行 `oar` 的 Node.js 位於同處的 npm，作用於套件所在的 prefix（在 Windows 上是 `npm.cmd`）。npm 無法在套件執行時移除它，所以這一步會等到 `oar` 結束（最多 2 分鐘），然後把 npm 的結果寫入 `oar-uninstall.log`：位於 OAR 的 `logs` 資料夾，或在使用 `--purge` 時位於暫存資料夾。

最後它會列出它做了什麼：

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

當資料目錄位於狀態資料夾之外時，那一行會列出兩者。中繼停止時，session worker 會繼續執行，而 npm 無法移除執行中程式所持有的檔案。仍有程式從套件執行時，指令會列出它們的處理程序 ID，npm 會把它們的檔案留在原本套件位置旁的隱藏 `.oar-*` 資料夾中；記錄檔會指出那個資料夾。請在那些程式結束後刪除它，最晚在重新開機之後。

如果某個步驟失敗，指令會停止並說明原因（例如 `Uninstall stopped: <reason>.` 或 `The relay did not stop.`），接著是 `Done: …` 和 `Not done: the autostart entries; the package.`（使用 `--purge` 時還有 `the data`），以及 `Run oar uninstall again once that is sorted out.`（使用 `--purge` 時為 `oar uninstall --purge`）。

| 選項 | 效果 |
|---|---|
| `--purge` | 同時永久刪除狀態資料夾：設定檔、含所有對話的資料庫、<kbd>0.9.20 新增</kbd> 它的備份、上傳的檔案和記錄，<kbd>0.9.24 新增</kbd> 以及 `sdks/` 中的 agent SDK；`OAR_SDK_DIR` 放到狀態資料夾之外的資料夾會保留。它會先顯示 `--purge deletes <folder> for good: …`，然後請你輸入 `delete`（`Type "delete" to confirm: `）；輸入其他任何內容都會以 `Not confirmed. Nothing was changed.` 結束。按 Ctrl+C，或沒有可讀取的輸入時，會以結束代碼 130 結束，不做任何變更 |

使用 `--purge` 時，有些資料夾在 `delete` 之後會有自己的問題 `[y/N]`：位於 git 檢出內的狀態資料夾、`rescued-package-data`（較早版本存放在套件內的資料），以及位於狀態資料夾之外的資料目錄（設定檔中的 `dataDir`，或 `COPILOT_WEB_RELAY_DATA_DIR`）。不論你輸入什麼，`--purge` 都不會刪除下列狀態資料夾中的任何東西：磁碟機或檔案系統的根目錄、你的家目錄或它上層的資料夾、系統資料夾或它上層的資料夾、Windows 資料夾內的資料夾、git 檢出，或裡面沒有 OAR 設定檔或資料庫的資料夾：`--purge deletes nothing in <folder> (<reason>). Nothing was changed.`。像這樣的額外資料夾不會提供給你選擇（`Not deleted, and not offered: …`）。<kbd>0.9.20 新增</kbd> 位於狀態資料夾之外的 `dbBackups.dir` 中的備份不會被刪除：`Not deleted: the database backups in <folder> (dbBackups.dir in the config); delete them yourself if you want them gone.`

結束代碼 0：已開始移除套件。結束代碼 1：git 檢出；`--purge` 拒絕的狀態資料夾；沒有輸入 `delete`；沒有停止、或持有鎖定檔卻不回應的中繼；無法移除的自動啟動項目（被拒絕的提示、無法讀取的開機任務）；無法刪除的資料夾；無法啟動 npm（`remove it yourself: npm uninstall -g @oar-sh/oar`）。結束代碼 2：其他選項。結束代碼 130：在問題中按 Ctrl+C。

<a id="copilot"></a>

## `oar copilot`

已在 0.9.28 移除，連同它開啟的 Copilot 終端機 session。Copilot 在中繼的網頁中執行；請用 [`oar start`](#start) 或[服務](#service)啟動中繼。`oar copilot`、`oar -- <args>`、`--install-extension` 和 `--no-install-extension` 現在會先印出這一行，再印出用法說明，並以 2 結束：

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) 和中繼的第一次啟動會移除 `oar copilot` 寫入 `~/.copilot/extensions/web-relay/` 的包裝程式；見[檔案與資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#outside)。

<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

印出 `oar` 找到的內容。沒有選項，不變更任何東西，以 0 結束。

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| 行 | 意義 |
|---|---|
| `mode` | `global install` 或 `git checkout` |
| `state root` | 狀態資料夾；在 git 檢出中為 `(repo-local server/)` |
| `config` | 設定檔路徑；沒有設定檔時附上 `(missing — run: oar setup)`，並省略 `port`、`owner token` 和 `tunnel` |
| `port` | 設定檔中的連接埠；`localhostOnly: yes` 表示僅限本機，`no` 表示網路 |
| `owner token` | <kbd>0.9.27 新增</kbd> 中繼保存了 token 的雜湊時為 `set (hashed)`；絕不會顯示 token 本身。在 0.9.27 之前，這一行是 `auth token`，值為 `set` 或 `MISSING` |
| `tunnel` | `disabled`、`managed (cloudflared: <path>)` 或 `managed, cannot start: <reason>` |
| `database` | 路徑和以 MB 為單位的大小，或 `(not created yet)`。<kbd>0.9.20 新增</kbd> 檔案是 `oar.db`，在 0.9.20 之前的安裝上則是 `copilot.db`。下方的幾行會寫出不尋常的地方：`oar.db` 旁邊有 `copilot.db`（下次啟動時會比較兩者），或沒有資料庫卻有 `-wal` 或 `-shm` |
| `backups` | <kbd>0.9.20 新增</kbd> 備份資料夾，或為什麼那裡不會寫入任何東西。下方依序是：中繼是否在啟動時備份、保留幾份，上一次的結果（`written <file>`，或附上原因的 `skipped:` 或 `failed:`），這個中繼自己的備份，以及資料夾中的其他檔案，這些檔案絕不會被輪替。見[備份](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup) |
| `provider CLIs` | `copilot`、`claude` 和 `grok`：`<cli> --version` 輸出的第一行（截斷在 60 個字元），沒有輸出時為 `installed`，指令失敗或不存在時為 `not found`（5 秒限制；<kbd>0.9.28 新增</kbd> `copilot` 為 30 秒，因為它在安裝或更新後的第一次執行會解開自己）。0.9.28 之前，第一行是 `gh (Copilot)`，也就是 GitHub CLI。<kbd>0.9.24 新增</kbd> Cursor 在這裡沒有任何一行：它不需要 CLI，而它的 SDK 列在 `agent SDKs` 底下 |
| `agent SDKs` | <kbd>0.9.24 新增</kbd> SDK 資料夾，接著每個 SDK 一行，列出這個版本固定的版本及其狀態：`ready`；`not installed (installs on first setup or first chat)`；更新之後為 `<version> installed; the relay installs <pinned> at its next start or first chat`；`not available on this platform`。`koffi` 只在 Windows 上列出。在執行其 devDependencies 的 git 檢出中，第一行是 `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)`，每個 SDK 則是 `from the checkout (devDependency)`。見 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks) |
| `warning` | 在 WSL 中，Windows 占用了中繼的連接埠時 |

<a id="backup"></a>

## `oar backup` <kbd>0.9.20 新增</kbd>

```bash
oar backup [--reason <text>]
```

把中繼的資料庫複製到備份資料夾，中繼執行時也能安全地這麼做。副本命名為 `oar-<version>-<time>-manual.db`，或以你提供的原因取代 `manual`：`--reason before-cleanup` 或 `--reason=before-cleanup`，只保留小寫字母、數字和連字號。它和中繼在新版本啟動時做的副本一樣計入 `dbBackups.keep`，也適用相同的輪替和略過規則；見[備份](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。它在 git 檢出中也能使用，寫成 `node bin/oar.js backup`。

它絕不會建立資料庫：`No database in <folder> to back up (neither oar.db nor copilot.db).` 當同一個資料庫的另一次備份正在執行時：`Not backing up now: another backup of this database is running (process <pid>); run oar backup again once it is done.`

結束代碼 0：已寫入副本，或略過並顯示警告，例如磁碟已滿，或資料夾中有 `DO_NOT_TOUCH` 檔案。結束代碼 1：無法做出副本。

<a id="help"></a>

## `oar help` 與 `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` 印出用法說明。`version` 印出已安裝的版本，例如 `0.9.20`。兩者都以 0 結束。`--version` 和 `-v` 只在沒有指令時有效。

<a id="files"></a>

## `oar` 把檔案放在哪裡

`oar` 只處理一個安裝：啟動它的那個套件，以及它的狀態資料夾。

| 安裝 | 狀態資料夾 | 設定檔 | 資料 | 記錄 |
|---|---|---|---|---|
| 全域，macOS 和 Linux | `~/.oar` | 其中的 `config.json` | `data/` | `logs/` |
| 全域，Windows | `%APPDATA%\oar` | 其中的 `config.json` | `data\` | `logs\` |
| git 檢出 | 檢出中的 `server/` | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs`（Windows：`%LOCALAPPDATA%\copilot-remote\logs`）；`npm start` 會寫到 `server/logs` |

`OAR_STATE_ROOT` 會移動全域安裝的狀態資料夾。包含 `.git` 的套件資料夾算是 git 檢出。資料目錄中存放資料庫，<kbd>0.9.20 新增</kbd> 也就是 `oar.db`，在較舊的安裝上則是 `copilot.db`，還有鎖定檔 `relay-server.lock`，以及在 `oar setup` 與套用它的重新啟動之間存在的 `relay-previous.json`。記錄檔是 `server.log` 和 `server-err.log`。`oar` 會寫入的其他位置：`~/.config/systemd/user/oar.service`（Linux 服務）、Windows 啟動資料夾中的 `oar-web-relay.cmd`，`%APPDATA%\oar` 中的 `oar-web-relay-launcher.cmd`、開機任務的 XML、`oar-relay-elevate.ps1`、`oar-web-relay.log` 和 `oar-web-relay-launcher.log`。`oar update` 和 `oar uninstall` 會移除舊版 `oar copilot` 寫入的 `~/.copilot/extensions/web-relay/extension.mjs`。<kbd>0.9.15 新增</kbd> `oar autostart --replace` 會把它的副本以 `<name>.bak` 保留在狀態資料夾中，<kbd>0.9.20 新增</kbd> `oar service --replace` 會把它的副本以 `oar.service.bak` 保留在 unit 旁邊，`oar backup` 會寫入狀態資料夾中的 `backups/`，`oar uninstall` 則把 `oar-uninstall.log` 寫到記錄資料夾（使用 `--purge` 時寫到暫存資料夾）。

<a id="env"></a>

### 環境變數

| 變數 | 使用的指令 | 效果 |
|---|---|---|
| `OAR_STATE_ROOT` | 全部 | 全域安裝的狀態資料夾 |
| `OAR_SDK_DIR` | `sdk`、`doctor` | <kbd>0.9.24 新增</kbd> 用來取代狀態資料夾中 `sdks` 的 agent SDK 資料夾，與中繼相同 |
| `OAR_AGENT_SDK_SOURCE` | `sdk`、`doctor` | <kbd>0.9.24 新增</kbd> `store` 讓 git 檢出使用 SDK 資料夾，並忽略手動安裝到其 `node_modules` 中的 SDK 套件。<kbd>0.9.42 新增</kbd> 沒有這類套件時，檢出本來就使用 SDK 資料夾 |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` 會封鎖 manifest 請求；`--to` 仍然可用 |
| `OAR_UPDATE_MANIFEST_URL` | `update` | manifest 的另一個 URL |
| `COPILOT_WEB_RELAY_LOG_DIR` | 全部 | 另一個記錄資料夾 |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`、`restart`、`setup`、`uninstall`、Windows 自動啟動 | 由這些項目啟動中繼時，作為資料目錄傳給中繼，Linux 服務除外。`setup` 會把狀態搬移到這裡，`uninstall` 會列出它，並在 `--purge` 時提供刪除選項。`oar` 本身會在預設的資料目錄中尋找鎖定檔 |
| `COPILOT_CLOUDFLARED_MODE`、`COPILOT_CLOUDFLARED_TOKEN`、`COPILOT_CLOUDFLARED_BINARY` | `status`、`doctor` | 改變 `status` 的 `Tunnel:` 行和 `doctor` 的 `tunnel` 行，就像它們改變中繼的 [tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 一樣 |
| `COPILOT_CONFIG_HOME` | `update`、`uninstall` | 它們在這個 Copilot 主資料夾中尋找舊版 `oar copilot` 寫入的包裝程式，預設為 `~/.copilot` |
| `APPDATA`、`USERPROFILE`、`LOCALAPPDATA`、`XDG_CONFIG_HOME` | 全部 | Windows 和舊版的資料夾位置 |
| `NO_COLOR` | 選單 | 關閉色彩 |
| `PATH` | `service install` | 服務會取得這個 `PATH`（加上 `~/.local/bin` 和 Node.js 的資料夾） |

<a id="finding"></a>

### `oar` 如何找到中繼

`oar` 從該安裝的 `config.json` 讀取連接埠，並帶著 token 詢問 `http://localhost:<port>/api/status`：<kbd>0.9.27 新增</kbd> 也就是它自己的 [agent token](#agent-token)，由中繼資料目錄中的金鑰產生，因為沒有任何檔案保存中繼 token：

| 回應 | `oar` 的解讀 |
|---|---|
| 中繼的狀態 | 中繼正在執行 |
| 其他任何回應（錯誤的 token、其他程式），或 2.5 秒內沒有回覆 | 連接埠被其他程式占用，或被使用其他 token 的中繼占用 |
| 連線被拒絕 | 中繼已停止 |

鎖定檔不能當作證據：它可能在中繼結束後仍然存在。`oar start` 會等待持有鎖定檔但尚未回應的中繼，並且只移除較早版本寫入的鎖定檔。`oar update` 會把存活的鎖定檔視為執行中的中繼。只要有存活的處理程序持有鎖定檔，`oar uninstall` 就不會繼續。在變更了連接埠或 token 的 `oar setup` 與套用它的重新啟動之間，中繼仍會以舊的連接埠和 token 回應；`oar` 會透過 `relay-previous.json` 找到它，並說明它以先前的設定執行。

在 Linux 上安裝了服務時，`start` 會透過 systemd 執行，而 <kbd>0.9.20 新增</kbd> `stop` 和 `restart` 同樣會透過中繼自己的介面提出要求，它會等到沒有回合在執行；只有 `--now`，或沒有回應的中繼，才會立即透過 systemd 執行。沒有服務時，`start` 會啟動一個分離的處理程序，`stop` 和 `restart` 則使用中繼自己的介面。在 Windows 上，`start` 從不涉及自動啟動；當自動啟動或開機任務開啟時，`status` 會顯示 `Service: installed`。

<a id="wsl"></a>

### WSL

在 WSL 中，`oar` 會偵測發行版（`WSL_DISTRO_NAME` 或 `WSL_INTEROP`，或核心版本），並詢問 Windows 哪個程式占用了某個連接埠。`oar setup` 會拒絕 Windows 占用的連接埠。`oar setup`、`start`、`status` 和 `doctor` 會印出 `Windows holds port <port> (<program>): a browser on Windows reaches that program, not this relay. Pick another port: oar setup --port N`。在 WSL 預設的網路模式中開啟區域網路存取時，`oar url` 會說明該位址是 WSL 內部的位址。

<a id="exit-codes"></a>

## 結束代碼

| 代碼 | 意義 | 指令 |
|---|---|---|
| 0 | 完成；`stop` 和 `restart` 在中繼仍在忙碌、之後會自行完成時也是 0 | 全部；`status` 只在中繼執行時 |
| 1 | 指令無法完成你要求的事：沒有設定檔、git 檢出、連接埠被占用、中繼沒有啟動起來或不接受要求、`npm install` 失敗、<kbd>0.9.23 新增</kbd> SQLite 綁定沒有建置成功、<kbd>0.9.24 新增</kbd> agent SDK 沒有安裝成功、系統管理員提示被拒絕、有手動建立的自動啟動項目或 unit 擋路、`--purge` 沒有被確認、無法做出備份；也包括非預期的錯誤 | `setup`、`start`、`stop`、`restart`、`url`、`update`、`build-native`、`sdk install`、`service`、`autostart`、`uninstall`、`backup` |
| 2 | 用法錯誤：未知的指令或選項、缺少值、錯誤的 `--port` 或 `--autostart`、`--lan` 搭配 `--local`、<kbd>0.9.24 新增</kbd> `oar sdk install` 沒有指定 SDK、<kbd>0.9.28 新增</kbd> 已移除的 `oar copilot` | 全部 |
| 3 | 中繼沒有在執行（已停止、被其他東西占用，或尚未設定） | 僅 `status` |
| 4 | <kbd>0.9.46 新增</kbd> 一個存活的中繼處理程序持有鎖但沒有回應 | 僅 `status` |
| 78 | <kbd>0.9.46 新增</kbd> `CLI_VERSION_MISMATCH`：這個 `oar` 與中繼或資料庫不相符（參見[版本檢查](#version-check)） | `start`、`restart`、`update`、`backup`、`setup`、`service`、`autostart`、`uninstall`、`build-native`、`sdk` |
| 130 | 在問題中或選單中按 Ctrl+C | `setup`、`uninstall`、選單 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/reference/oar-command/">oar.sh/zh-tw/docs/reference/oar-command/</a> 的副本。在此處所做的變更會被覆寫。</sub>
