<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Updating-OAR) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

OAR 不會在背景自行更新。中繼可以尋找較新的版本、在 **Settings**（設定）中告訴你，並在你按下 **Update**（更新）或執行 [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#update) 時安裝它。沒有你，什麼都不會被安裝，而找出新版本的檢查在你開啟之前都是關閉的。

<a id="check"></a>

## 更新檢查

檢查預設為關閉。從未被告知要檢查的中繼，不會傳送任何東西給 oar.sh。

1. 開啟 [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)（設定 → 一般）。
2. 開啟 **Check for updates automatically**（自動檢查更新）。

開啟後，中繼大約每天兩次向 oar.sh 詢問最新版本：每 12 小時一次，前後最多相差一小時，讓許多中繼不會同時詢問。你開啟開關時它也會詢問一次，之後在開關開啟的情況下，中繼每次啟動時也會詢問一次。關閉開關就會停止詢問。

**Check for updates**（檢查更新）按鈕會檢查一次，不管開關怎麼設定。旁邊的那行文字會顯示 `Last checked <date and time>` 或 `Never checked.`

<a id="request"></a>

### 檢查會請求什麼

中繼只請求一個檔案，也就是 manifest `https://oar.sh/latest.json`：一個單純的 `GET`，帶有 `Accept: application/json` 標頭；有過回應之後，還會帶上存放上次回應標記的 `If-None-Match` 標頭，讓沒有變更的 manifest 不必重新下載。請求不帶任何版本、token、帳戶或機器資訊。它最多等待 5 秒。除此之外不會和 oar.sh 有任何聯繫。安裝更新時連絡的是 npm registry，而不是 oar.sh。

manifest 為每個通道各有一個項目，包含最新版本、它的發布日期、版本說明的連結，以及旗標 `critical`：

```json
{
  "schemaVersion": 1,
  "channels": {
    "stable": {
      "version": "0.9.26",
      "publishedAt": "2026-11-11T21:47:17.741Z",
      "notesUrl": "https://github.com/oar-sh/oar/releases/tag/v0.9.26",
      "minNode": "22.13",
      "critical": false
    }
  }
}
```

中繼讀取自己通道的項目（見[通道](#channels)），自己的通道沒有項目時則讀取 stable 的項目。`minNode` 指出該版本能執行的最舊 Node.js；中繼和安裝程式都不會讀取它。

自動檢查失敗時（沒有網路、逾時、回應有誤），它不會顯示任何訊息，並在下一個間隔再試一次。按下 **Check for updates** 卻沒有得到可用的回應時，會顯示通知 `Update check failed — the update server could not be reached.`。`schemaVersion` 不是 1 的 manifest 會讓檢查停止，直到中繼重新啟動為止，並在按鈕旁的那行文字後面加上 ` The relay could not read the update feed — try updating manually.`。

<a id="found"></a>

### 找到新版本時

較新的版本會在 **Settings → General** 中 **Check for updates** 的下方顯示為一列：

```text
OAR 0.9.19 available
```

附有 **release notes**（版本說明）連結，以及 **Update** 和 **Dismiss**（關閉）按鈕。其他地方沒有橫幅也沒有徽章；檢查關閉時什麼都不會顯示，因為不知道有較新的版本。**Dismiss** 會隱藏該版本，直到出現更新的版本為止。標記為 `critical` 的版本會顯示 `OAR 0.9.19 available — critical update`，無法關閉，而且仍然絕不會自行安裝。在 git 檢出上，這一列沒有 **Update** 按鈕，而是顯示 `This relay runs from a git checkout — pull and restart to update.`

<a id="kill"></a>

### 永久關閉檢查

在中繼的[環境](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relay)中設定 `OAR_NO_UPDATE_CHECK=1`。中繼之後完全不會發出請求，連你按下 **Check for updates** 時也不會：開關和按鈕會停用，並有一行文字顯示 `Update checks are disabled by OAR_NO_UPDATE_CHECK in this relay's environment.`。不帶 `--to` 的 `oar update` 也會拒絕執行。`OAR_UPDATE_MANIFEST_URL` 會讓中繼和 `oar update` 改用另一個 manifest。見[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="web"></a>

## 從網頁介面更新

在 **Settings → General** 中按下 **Update**。它適用於全域安裝，也就是安裝程式和 `npm install -g` 所做的那種安裝。

1. 中繼會執行 `npm install -g @oar-sh/oar@<version>`，<kbd>0.9.24 新增</kbd> 不帶 `--allow-scripts`，<kbd>0.9.33 新增</kbd> 並帶 `--ignore-scripts`；見 [npm 12 與安裝腳本](#allow-scripts)。在 macOS 和 Linux 上，它會使用執行中繼的 Node.js 旁邊的 npm，並安裝到套件原本所在的資料夾。這涵蓋了[安裝程式](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#unix-where)的全部三種配置：你自己的全域 npm 資料夾、你的 npm 資料夾需要 root 時的 `~/.oar/npm`，以及搭配 OAR 自己的 Node.js 的 `~/.oar/npm`。在 Windows 上，它會從 `PATH` 執行 `npm.cmd`。npm 有 10 分鐘的時間。<kbd>0.9.20 新增</kbd> npm 執行之前，**Update log**（更新記錄）會說明新版本第一次啟動時是否會備份資料庫、備份到哪裡，或為什麼不會：`[backup] The next start backs up the database (<size>) to <folder> before the new version's migrations.`
2. 狀態列會顯示 `Updating to <version>…`，並可展開 **Update log**，其中有 npm 的輸出。**Cancel update**（取消更新）會停止 npm。
3. <kbd>0.9.23 新增</kbd> 在 Android 上的 Termux、32 位元 ARM 和 FreeBSD 上，中繼接著會像 [`oar build-native`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#build-native) 那樣，在新套件中建置 SQLite 綁定，輸出會顯示在 **Update log** 中。在其他平台上沒有需要建置的東西。<kbd>0.9.33 新增</kbd> 在上述平台上，npm 執行之前，中繼會檢查有沒有 node-gyp、Python 3、make（FreeBSD 上是 `gmake`）和 C++ 編譯器，並保留一份它正在使用的綁定的複本。缺少其中之一時，什麼都不會安裝：`Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (<what is missing>). Install <what>, then update again. @oar-sh/oar@<running> keeps running, unchanged.` 如果建置仍然失敗：
   - 如果新版本使用相同的 better-sqlite3，它會保留中繼正在使用的綁定，更新繼續；
   - 否則會重新安裝執行中的版本，連同它的綁定：`Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (<reason>), so @oar-sh/oar@<running> is installed again and keeps running.`；
   - 只有這次重新安裝也失敗時，更新才會以 `… is installed, but its SQLite binding did not build …` 結束，並指出 `oar build-native`。

   0.9.33 之前，建置失敗會以最後那個錯誤結束更新，新版本已安裝但沒有綁定。
4. npm 完成後，那行文字會顯示 `npm finished — the relay restarts once the running turns finish.` 中繼會要求自己重新啟動。它會等待正在執行的回合；在此期間你傳送的訊息會在佇列中等待，並在重新啟動後執行。每個已連線裝置上的橫幅都會顯示這段等待，並附有 **Restart now**（立即重新啟動）和 **Cancel restart**（取消重新啟動）。<kbd>0.9.13 新增</kbd> 經過 **Ask after a queued relay restart has waited**（排入佇列的中繼重新啟動等待多久後詢問）所設定的時間（預設 30 分鐘）後，它會詢問要立即重新啟動、繼續等待還是取消。見[重新啟動與繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#queued)。
5. 中繼重新啟動，頁面會自行重新連線。<kbd>0.9.20 新增</kbd> 在 Linux 的 systemd 服務下，中繼會把重新啟動交給 systemd，由 systemd 以新的程式碼啟動整個服務；見[自動啟動](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#updates)。

如果 npm 失敗，那行文字會顯示 `Update failed: <reason>`，記錄會說明原因。中繼會繼續執行舊版本。

> [!NOTE]
> **如果你取消了重新啟動**
>
> 橫幅中的 **Cancel restart** 只會停止重新啟動。新版本已經安裝，但中繼會繼續執行舊版本，狀態列也仍然顯示 `npm finished — the relay restarts once the running turns finish.` 請自行重新啟動中繼以載入新版本。

<a id="allow-scripts"></a>

### npm 12 與安裝腳本 <kbd>0.9.23 新增</kbd>

npm 12 不會執行沒有明確允許的安裝腳本。<kbd>0.9.24 新增</kbd> 0.9.24 沒有任何套件有安裝腳本：koffi 已隨 Copilot SDK 一起移除，而在 Windows 上，中繼會自己下載它，不需要腳本（見 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks-koffi)）。0.9.24 的 **Update** 按鈕和 `oar update` 不傳入任何 `--allow-scripts`，而設定了 `strict-allow-scripts` 的安裝也沒有任何需要允許的東西。

從 0.9.23 更新到 0.9.24 時，執行的是 0.9.23 自己的更新，它會傳入 `--allow-scripts=koffi`；這個名稱在那裡不會造成任何影響。在 0.9.23 中，由 Copilot SDK 帶進來的 koffi 是唯一有安裝腳本的套件，而從 0.9.22 進行的更新傳入的是 0.9.22 較長的清單 `--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`。`.npmrc` 中的 `allow-scripts` 項目不會改變這些更新傳入的內容，因為它們自己的 `--allow-scripts` 會取代它。

<kbd>0.9.33 新增</kbd> **Update** 按鈕和 `oar update` 使用 `--ignore-scripts` 安裝，所以不論 `.npmrc` 怎麼寫，更新期間都不會執行任何安裝腳本。OAR 安裝的套件都沒有安裝腳本。在 Termux、32 位元 ARM 和 FreeBSD 上，中繼之後會用 npm 內建的 node-gyp 自己建置 SQLite 綁定；它不再用 `npx` 下載 node-gyp。如果 npm 沒有 node-gyp，請用 `npm install -g --ignore-scripts node-gyp` 安裝一次。更新到 0.9.33 仍由 0.9.32 自己的更新執行，它不傳入 `--ignore-scripts`；見 [0.9.33](#upgrade-0-9-33)。

<kbd>0.9.34 新增</kbd> 這個套件附有一個 `npm-shrinkwrap.json`。使用 npm 11 時，更新會原樣安裝版本測試時使用的相依性樹，包括相依性的相依性。npm 12 會忽略這個檔案：OAR 自己的相依性以其固定版本安裝，而它們的相依性則以版本範圍允許的最新版本安裝。請參閱 [npm](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#npm)。

<a id="verify"></a>

### 中繼如何確認結果

重新啟動之前，中繼會記下它嘗試安裝的版本。下次啟動時，它會把這個版本與正在執行的版本比較。相符時顯示 `Updated to <version>.`。不相符時，例如因為 npm 沒有取代套件，會顯示 `Update to <version> did not apply.`，並附上 npm 記錄的結尾。超過 7 天的紀錄會直接捨棄，不顯示任何訊息。那行文字旁的 **Dismiss** 會清除它。

<a id="cli"></a>

## 從終端機更新

```bash
oar update
```

它會在 manifest 中查出你所在通道的最新版本，用 `npm install -g`（<kbd>0.9.33 新增</kbd> `--ignore-scripts`）安裝，並要求執行中的中繼在佇列閒置時重新啟動。沒有更新的版本時，它會印出 `Already up to date (<version>).`。選項和結束代碼見 [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#update)。

要安裝某個確切的版本（也可以是較舊的版本），請在旗標後面空一格寫上它：

```bash
oar update --to 0.9.9
```

`--to` 讀取的是 npm registry，會略過 manifest，所以在設定了 `OAR_NO_UPDATE_CHECK=1` 時也能運作。請寫 `--to 0.9.9`，不要寫 `--to=0.9.9`：第二種寫法會被忽略，並安裝你所在通道的最新版本。

安裝程式是另一種方式。它會再次安裝套件，所以再執行一次就能更新；見[安裝](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#unix-again)。

<kbd>0.9.23 新增</kbd> 在 Termux、32 位元 ARM 和 FreeBSD 上，`oar update` 會在 npm 之後、要求中繼重新啟動之前建置 SQLite 綁定。<kbd>0.9.33 新增</kbd> 它會先像 **Update** 按鈕那樣檢查建置工具；缺少其中之一時，它會印出 `Not updated to <version>: its SQLite binding could not be built here (…).` 以及該安裝什麼，並以 1 結束，什麼都沒有安裝。建置失敗時，如果 better-sqlite3 相同，它會保留正在使用的綁定，否則會重新安裝執行中的版本：`Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.`，以 1 結束。只有這也失敗時，它才會印出 `The relay keeps running the version it has loaded. Run oar build-native, then restart it.`

<a id="downgrade-0-9-47"></a>

### 退回 0.9.47 <kbd>0.9.48 新增</kbd>

可以退回：`oar update --to 0.9.47` 或 `npm install -g @oar-sh/oar@0.9.47`。在 git 檢出中：`git checkout v0.9.47`、`npm ci`，然後重新啟動中繼。0.9.47 會讀取 schema 版本：在 0.9.48 執行過的資料庫（schema 80）上，它不會啟動，而是以結束代碼 78 和 `DB_SCHEMA_NEWER` 停止，不變更任何內容。因此請先[還原備份](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restore-backup)，也就是中繼在 0.9.48 第一次執行之前寫入的 `oar-0.9.47-<date and time>-pre-update.db`（從 git 檢出時，名稱以 `-pre-update-<7 hex>.db` 結尾），然後啟動 0.9.47。在那份備份之後發生的事不在其中：新的 session 和訊息，以及專案、切片和管線的變更。其他變化如下：

- **沒有閒置停止，也沒有 Keep awake：** 每個 worker 都會執行到它自己停止為止，和 0.9.47 一樣。
- **切片再次針對專案的目標分支檢查。**
- **沒有 `session_idle_stopped` 或 `bot_message_received` 事件：** 帶有這類觸發器的管線不會啟動，對它們的訂閱也收不到任何東西。
- **忙碌的 session 在更新後會保留舊的 worker**，直到它閒下來。
- **管線畫布上沒有 Arrange+。**
- **退回 0.9.46 或更早版本時，**[0.9.47 的說明](#downgrade-0-9-46)同樣適用。

<a id="downgrade-0-9-46"></a>

### 退回 0.9.46 <kbd>0.9.47 新增</kbd>

可以退回：`oar update --to 0.9.46` 或 `npm install -g @oar-sh/oar@0.9.46`。在 git 檢出中：`git checkout v0.9.46`、`npm ci`，然後重新啟動中繼。0.9.46 會讀取 schema 版本：在 0.9.47 執行過的資料庫（schema 78）上，它不會啟動，而是以結束代碼 78 和 `DB_SCHEMA_NEWER` 停止，不變更任何內容。因此請先[還原備份](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restore-backup)，也就是中繼在 0.9.47 第一次執行之前寫入的 `oar-0.9.46-<date and time>-pre-update.db`（從 git 檢出時，名稱以 `-pre-update-<7 hex>.db` 結尾），然後啟動 0.9.46。在那份備份之後發生的事不在其中：新的 session 和訊息、設定或加上描述的機密、機器人連結及其模式、專案和管線的變更。其他變化如下：

- **agent token 再次直接對 session 傳送提示**，使用 `POST /api/message`，並像 0.9.46 那樣變更其他 session 的標題、群組、資料夾和其餘項目。**Direct prompts from host scripts**（來自主機腳本的直接提示）開關不會被讀取；它的值會保留。
- **0.9.46 不認識 `failure: { skip: true }`**，它會把它算作未知屬性，也就是一個問題：在你拿掉這個鍵之前，這樣的管線在那裡無法使用。
- **Running now**（正在執行）再次把等待背景任務的 session 顯示為閒置。
- **Telegram 機器人再次從每個已連結的 session 傳送所有內容**，不帶格式，卡片在 OAR 中關閉時，它的訊息保持原樣。agent 沒有 `notify`。
- **機密沒有描述。**
- **退回 0.9.45 或更早版本時，**[0.9.46 的說明](#downgrade-0-9-45)同樣適用。

<a id="downgrade-0-9-45"></a>

### 退回 0.9.45 <kbd>0.9.46 新增</kbd>

可以退回：`oar update --to 0.9.45` 或 `npm install -g @oar-sh/oar@0.9.45`。在 git 檢出中：`git checkout v0.9.45`、`npm ci`，然後重新啟動中繼。0.9.45 不會讀取 0.9.46 寫入資料庫的 schema 版本，而 0.9.46 的遷移只新增了資料表、欄位和一個索引，0.9.45 也不會讀取它們：0.9.45 會在資料庫現有狀態上啟動。變化如下：

- **每個 session 都重新以全部工具執行。** 各 session 的工具選擇和預設值會留在資料庫中；回到 0.9.46 後會再次生效。
- **管線會再次要求授權。** 0.9.45 不會讀取 **Agents may run and control**（允許 agent 執行與控制）開關；它們的值會保留。
- **不讀取安全資料夾：** Claude Code 詢問的每次刪除都會再次得到它的 Safety check 卡片。清單會為 0.9.46 保留。
- **沒有儲存保護。** 磁碟已滿會讓寫入像以前一樣失敗，資料庫的暫存檔案也再次進入系統的 TEMP 資料夾。
- **worker 在工具啟動之後停止的回合**會在恢復時再次執行，而不是以 "may have run partly" 失敗。
- **帶 `audio` 段的管線在 0.9.45 上無法執行，**因為它不認識那種段類型；每日音訊上限和它的花費會留在資料庫中。
- **0.9.45 不會讀取管線自己的腳本：** 指明其中一個腳本的 `script` 步驟（`script: <name>`）會像一個沒有 `command` 的步驟一樣失敗。腳本和它們的修訂版會留在資料庫中，供 0.9.46 使用。
- **你的 `oar` 停止檢查版本：** 0.9.45 的 `oar` 沒有檢查。
- **退回 0.9.44 或更早版本時，**[0.9.45 的說明](#downgrade-0-9-44)同樣適用。

<a id="downgrade-0-9-44"></a>

### 退回 0.9.44 <kbd>0.9.45 新增</kbd>

可以退回：`oar update --to 0.9.44` 或 `npm install -g @oar-sh/oar@0.9.44`。在 git 檢出中：`git checkout v0.9.44`、`npm ci`，然後重新啟動中繼。0.9.45 的遷移只新增了資料表和欄位，而 0.9.44 不會讀取它們：0.9.44 會在資料庫上照常啟動，沒有任何警告。變化如下：

- **管線會從 App 和 `relay_tool` 中消失；** 它們和它們的執行紀錄會留在資料庫中。被擱置或正在執行的執行會停在原處，webhook 呼叫不會得到任何管線的回應。請在退回之前取消需要結束的執行。
- **管線的排程會結束。** 0.9.44 會結束它們。0.9.45 會在第一次啟動時重新建立它們。時間已過的一次性排程不會重新建立。
- **退回之前，請封存管線以 `tools: decision` 或 `tools: false` 建立的 session：** 0.9.44 會以中繼的全部工具執行它們。
- **開啟中的管線卡片會留在 Inbox 中。** 在 0.9.44 上，在那裡回答或關閉卡片都不會推進任何執行，但回到 0.9.45 後，該回答會在啟動時套用。如果想之後再決定，請讓卡片保持開啟。
- **0.9.44 會捨棄每個配對的中繼的 run pipeline scripts（執行管線腳本）開關：** 它只保留自己認得的配對欄位。回到 0.9.45 後，每個配對的中繼的這個開關都是關閉的，因此它們在這裡的腳本步驟會失敗，直到你在 **⚙️ Settings → Relays**（⚙️ 設定 → 中繼）中再次開啟它。
- **0.9.44 或更早版本不會讀取開關（遷移 0072）；** 它們的值和切換紀錄會留在資料庫中。回到 0.9.45 後，每個開關會保有之前的值，從未設定過的開關是關閉的。
- **配對的中繼的專案頁面又只能在它的所屬中繼上開啟，** 附加到配對的中繼的專案的群組也不再顯示它。
- **0.9.44 不再依這個中繼對該配對設定的權限處理配對的中繼的專案呼叫；** 寫入沒有儲存權限之配對的 *full* 會保留。
- **只有已儲存模型偏好的 Claude、Claude API 或 DeepSeek 對話**會再次傳送失敗，直到你選擇一個模型。
- **退回到 0.9.43 或更早**時，[0.9.44 的說明](#downgrade-0-9-43)同樣適用。

<a id="downgrade-0-9-43"></a>

### 退回 0.9.43 <kbd>0.9.44 新增</kbd>

可以退回：`oar update --to 0.9.43` 或 `npm install -g @oar-sh/oar@0.9.43`。在 git 檢出中：`git checkout v0.9.43`、`npm ci`，然後重新啟動中繼。遷移 0059 和 0060 只新增了資料表，而 0.9.43 不會讀取它們：0.9.43 會在資料庫上照常啟動，沒有任何警告。變化如下：

- **0.9.44 為已封存 session 保留的卡片會再次出現在 Inbox 中**，並計入它的徽章，因為 0.9.43 會列出每一張未回答的卡片；請在那裡回答或關閉它們。
- **尚未送達的認領釋出會保持未送出。** 保存該專案的配對的中繼持有這些認領；等它執行 0.9.44 後，它的擁有者會在那裡用 **Release claim…**（釋出認領…）釋出它們。
- **無法詢問對方中繼時，又可以用 Cancel move（取消搬移）在這裡強制取消。** 不要把它用在對方中繼可能已經接受的搬移上：那樣專案會同時存在於兩個中繼上。
- **對配對的中繼之專案的部分寫入，在該中繼沒有回應期間會再次在佇列中等待**（最多 14 天），而執行 0.9.44 的配對的中繼會拒絕送往這個中繼、帶有 `version` 的寫入（`PROJECT_HOME_OUTDATED`）。
- **`relay_tool` 會再次在 session 的 CLI 啟動時決定**，所以在中繼重新啟動期間啟動的 CLI，在它自己重新啟動之前可能都沒有這個工具。
- **為配對的中繼暫存的回答不會被傳送**，那個中繼的卡片又要在那裡回答。退回之前先撤回暫存的回答，或在那些卡片自己的中繼上回答它們。
- **開始畫面又會等待 service worker**，沒有時間限制，和 0.9.43 一樣。
- **🔍 搜尋會失去它的分頁**，並搜尋每一個對話。
- **退回到 0.9.42 或更早**時，[0.9.43 的說明](#downgrade-0-9-42)同樣適用：供應商分頁上的 Default model 欄位會回來；如果 Windows 上開啟了自動啟動，退回之前先用 `oar autostart off` 關閉它；退回到 0.9.41 或更早時，請準備好你的機器人權杖。

<a id="downgrade-0-9-42"></a>

### 退回 0.9.42 <kbd>0.9.43 新增</kbd>

可以退回：`oar update --to 0.9.42` 或 `npm install -g @oar-sh/oar@0.9.42`。在 git 檢出中：`git checkout v0.9.42`、`npm ci`，然後重新啟動中繼。遷移 0056 只改變了資料；0.9.42 會在資料庫上照常啟動，沒有任何警告。變化如下：

- **對話會保留 0056 給它們的模型。** 0.9.42 和 0.9.43 一樣，把它讀作對話本身的模型。
- **供應商分頁上的 Default model 欄位會回來**，值是你在 0.9.43 之前儲存的（0.9.43 把它留在資料庫中，並忽略對它的變更）。0.9.42 會再次把它用於沒有指定模型的對話和傳送。
- **如果 Windows 上開啟了自動啟動，退回之前先關閉它。** 0.9.42 不認得 0.9.43 寫下的啟動器，會把它留著。那個啟動器會在每次不是正常停止的結束後重新啟動 0.9.42，兩次啟動之間沒有等待，所以即使是強制的 `oar stop --now`，中繼也可能回來。在 0.9.43 上執行 `oar autostart off`，然後退回，再在 0.9.42 上重新開啟自動啟動（`oar autostart signin` 或 `boot`）。`relay-supervisor.log` 和監督程序的狀態檔會留下，但無害。
- **退回到 0.9.41 或更早**時，[0.9.42 的說明](#downgrade-0-9-41)同樣適用：機器人會安靜下來，那些版本在下次寫入 `relay-secrets.json` 時會丟掉機器人的權杖。退回之前，請準備好你的機器人權杖。

<a id="downgrade-0-9-41"></a>

### 退回 0.9.41 <kbd>0.9.42 新增</kbd>

可以退回：`oar update --to 0.9.41` 或 `npm install -g @oar-sh/oar@0.9.41`。在 git 檢出中：`git checkout v0.9.41`、`npm ci`，然後重新啟動中繼。資料庫停留在遷移 0055：不會復原任何內容，0.9.41 會在它上面啟動並忽略機器人的資料表。變化如下：

- **機器人會安靜下來。** 0.9.41 沒有機器人：沒有輪詢，沒有傳到 Telegram 的通知，連結聊天中的內容不會送達任何 session，設定中也沒有 **Bots**（機器人）分頁。它們的資料列留在資料庫中，升級後會再次運作。
- **0.9.41 可能會讓 `relay-secrets.json` 遺失機器人權杖。** 它讀取該檔案時不認得機器人，下次寫入該檔案時，機器人的權杖和 webhook 密鑰就會消失：在設定中或用 `oar setup --new-token` 輪替擁有者權杖時，或把權杖放回 `config.json` 時。只讀取該檔案的啟動會保留它們。回到 0.9.42 後，這樣的機器人會顯示 "Not polling: the bot has no token."，需要用 **Replace token**（替換權杖）重新提供權杖；它的名稱、通知開關、連結的聊天和 session 連結都還在。退回之前，請準備好你的機器人權杖。
- **處於 webhook 模式的機器人在 0.9.41 執行期間仍在 Telegram 登記**，而 0.9.41 沒有這條路由，會以錯誤回應 Telegram 的投遞。0.9.42 從不要求 Telegram 丟棄等待中的更新：回到 0.9.42 後，當 Telegram 重新傳送時，機器人會收到 Telegram 仍保留的更新。Telegram 保留多久由 Telegram 的規則決定。

<a id="downgrade-0-9-40"></a>

### 退回 0.9.40 <kbd>0.9.41 新增</kbd>

退回是安全的：`oar update --to 0.9.40` 或 `npm install -g @oar-sh/oar@0.9.40`。在 git 檢出中：`git checkout v0.9.40`、`npm ci`，然後重新啟動中繼。沒有需要復原的遷移；0.9.40 會在 0.9.41 留下的資料庫上照常啟動。退回後會變回的內容：

- **已儲存的 xAI API 金鑰不會被使用。** 它留在資料庫中，但 0.9.40 既不讀取也不顯示它，也沒有移除它的欄位：Grok 會用中繼環境中的 `XAI_API_KEY` 或主機的 `grok login` 登入。下次更新到 0.9.41 後，已儲存的金鑰會再次被使用。
- **中繼環境中的 `XAI_API_KEY` 會再次傳給每個 worker**，和 0.9.41 之前一樣。
- **不論 Agents may use linked browsers 如何設定，分頁事件都會送達訂閱**，設定關閉時對它們的訂閱也不再被拒絕。
- **對已封存或正在搬移的專案的計畫草稿卡片作答，會關閉卡片，回答不會寫入切片**，和 0.9.41 之前一樣。專案的草稿編號下限會再次接受 `true`、`"12"` 或 `""`。

<a id="downgrade-0-9-39"></a>

### 退回 0.9.39 <kbd>0.9.40 新增</kbd>

退回是安全的：`oar update --to 0.9.39` 或 `npm install -g @oar-sh/oar@0.9.39`。在 git 檢出中：`git checkout v0.9.39`、`npm ci`，然後重新啟動中繼。0.9.39 會在更新後的資料庫上照常啟動：它會忽略新的欄位和新的資料表，也不會去動它們。退回後會變回的內容：

- **merged 標記既不顯示也不設定。** 0.9.39 不顯示 **merged** 標記，提交檢查回答 ok 時也不會設定。標記留在資料庫中，在 0.9.40 上會再次顯示。
- **計畫草稿是一般的已規劃切片。** 它保留 `ps-NNNN` key、標題、備註和里程碑，但沒有其卡片的提問和回答。你在 0.9.39 下對其卡片給的回答不會寫入切片，再次升級後也不會；卡片會保留它。回到 0.9.40 後，草稿會連同已寫入的內容再次顯示，下一個草稿的編號會排在每個 `ps-` key 之後，因此不會有編號被分配兩次。
- **專案頁面沒有「…」選單**，沒有 **Add milestone**（新增里程碑），連結也沒有 **Remove**；切片的 **Reopen** 和 **Move** 會回到它的展開部分。
- **搬移到執行 0.9.39 的中繼或從那裡搬移過來的專案**，抵達時沒有它的 merged 標記、草稿的卡片和草稿編號下限；它的切片會保留 key、標題和備註。

<a id="downgrade-0-9-37"></a>

### 退回 0.9.37 <kbd>0.9.38 新增</kbd>

退回是安全的：`oar update --to 0.9.37` 或 `npm install -g @oar-sh/oar@0.9.37`。在 git 檢出中：`git checkout v0.9.37`、`npm ci`，然後重新啟動中繼。沒有需要復原的資料庫變更。退回後會變回的內容：

- **儲存庫提議會在看不見的情況下等待。** 0.9.37 不會在專案頁面上顯示 **Proposed by …**（提議者 …），也沒有 **Repository · waits on you**（儲存庫 · 等你處理）卡片，在那裡也無法確認或關閉它。提交檢查會繼續使用你確認過的儲存庫。回到 0.9.38 後，等待中的提議會依原樣再次顯示。在 0.9.37 下，agent 的 `repo` 和 `branch` 會再次在 `ignored` 下傳回，沒有其他內容的呼叫會因無事可做而被拒絕。
- **新的警告會消失。** 提交檢查仍待定的已驗證切片會再次顯示 `commit_check`（「The commit check is still pending.」），在第一次每小時重新檢查後通知一次，也沒有 **Commit check · waits on you**（提交檢查 · 等你處理）卡片；`reopened` 和 `verified_before_dependency` 不會顯示。agent 對已驗證切片傳送的 `verified` 會回答為未變更，不執行檢查。
- **含有不可見字元或雙向控制字元的儲存庫那一行**，或含有非 ASCII 空格的分支，在 0.9.37 下又可以儲存。
- **透過帶有專案 key 的連結開啟的專案頁面**會再次把展開的里程碑、展開的切片和上次造訪與從清單開啟的頁面分開保存；0.9.38 已經合併的內容會留在清單的頁面上。
- **0.9.38 補齊的建立者譜系會保留**，0.9.37 也會使用它們。

<a id="downgrade-0-9-36"></a>

### 退回 0.9.36 <kbd>0.9.37 新增</kbd>

退回是安全的：`oar update --to 0.9.36` 或 `npm install -g @oar-sh/oar@0.9.36`。在 git 檢出中：`git checkout v0.9.36`、`npm ci`，然後重新啟動中繼。沒有需要復原的資料庫變更。退回後會變回的內容：

- **被移動的切片會留在移動後的位置。** 0.9.36 會把它顯示在它移入的里程碑中、它在那裡的位置上，帶著它的 ID、狀態、歷程、連結、檢查和相依性；兩個里程碑都會保持各自的順序。
- **專案的變更紀錄只寫明切片移到哪裡：** 移動會顯示為「Slice <key> moved to <milestone>」，不寫它來自哪個里程碑。
- **在 0.9.36 下無法移動切片。** 它的頁面沒有 **Move to milestone…**（移動到里程碑…），agent 的 `update_project` 會忽略 `slices.move`：只做移動的呼叫會以「update_project needs something to do: create, name, goal, milestones, slices, close_milestone or propose」被拒絕，做更多事的呼叫會完成其他變更，並把 `slices.move` 列為已忽略。
- **執行 0.9.37 的配對的中繼的專案中發生的移動**，抵達此處的 `project_changed` 訂閱時會顯示為 `warning on slice "<key>" (<id>)`。

<a id="downgrade-0-9-35"></a>

### 退回 0.9.35 <kbd>0.9.36 新增</kbd>

退回是安全的：`oar update --to 0.9.35` 或 `npm install -g @oar-sh/oar@0.9.35`。在 git 檢出中：`git checkout v0.9.35`、`npm ci`，然後重新啟動中繼。0.9.35 會直接在已更新的資料庫上啟動：它忽略新的資料表和欄位，也不去動它們。退回後會變回的內容：

- **先完成或捨棄專案匯入。** 0.9.35 沒有匯入功能。匯入產生的草稿在 **Projects**（專案）中顯示為一般草稿，沒有 **Confirm**（確認）和 **Discard**（捨棄），它的 key 仍被占用。匯入 session 會以一般的 agent session 繼續執行，不再受匯入的限制。回到 0.9.36 後，草稿會重新有 **Confirm** 和 **Discard**。
- **先取消擱置已擱置的里程碑，或是完成它。** 0.9.35 會把已擱置的里程碑顯示得和未完成的里程碑一樣，沒有 **parked**（已擱置）標記。它的切片會重新計入專案進度，要求下一個切片的 agent 可能會拿到其中之一。agent 無法擱置或取消擱置：只做擱置或取消擱置的呼叫會被拒絕，訊息為「update_project needs something to do: create, name, goal, milestones, slices or close_milestone」，而在做更多事情的呼叫中，擱置會被忽略。回到 0.9.36 後，該里程碑會重新處於擱置狀態。
- **0.9.35 下不統計用量。** 專案頁面沒有 **Usage**（用量）部分，在 0.9.35 下執行的回合永遠不會被統計，再次升級後也不會。先前統計的資料留在資料庫中，在 0.9.36 上會重新顯示。
- **常設規則會保留，但不會交給 session。** 0.9.35 不會把專案的規則放進 session 的第一則提示；agent 仍可用 `read_project` 讀取它們。agent 提議的規則在 0.9.35 下沒有卡片，會持續等待；回到 0.9.36 後，它的卡片會重新出現。
- **先回答等待你接受的搬移。** 0.9.35 無法顯示或接受它。專案來源的中繼詢問這次搬移，得知此中繼不知道它，於是結束搬移：專案留在原處並重新接受寫入，這裡什麼都不會落地。回到 0.9.36 後，它的卡片會重新出現，而 **Accept**（接受）此時只會撤回它。

<a id="downgrade-0-9-34"></a>

### 退回 0.9.34 <kbd>0.9.35 新增</kbd>

退回是安全的：`oar update --to 0.9.34` 或 `npm install -g @oar-sh/oar@0.9.34`。在 git 檢出中：`git checkout v0.9.34`、`npm ci`，然後重新啟動中繼。0.9.34 會直接在已更新的資料庫上啟動：它忽略新的資料表和欄位，也不去動它們。退回後會變回的內容：

- **專案只是看不到，並沒有消失。** 0.9.34 沒有專案檢視、沒有專案頁面，`relay_tool` 中也沒有專案動作。專案、專案歷程、session 的專案以及已歸類的卡片都留在資料庫中。在 0.9.34 下，處理專案的 session 所產生的卡片仍會歸在其切片下。回到 0.9.35 後，它們會重新出現。
- **等待送往配對的中繼的更新繼續等待。** 0.9.34 不會遞送它們。回到 0.9.35 後，它們會在啟動時依序送出；等待超過 14 天的更新則會被捨棄，提出它的 session 會收到通知。
- **退回前先確定搬移。** 未確定的搬移在 0.9.34 下維持開啟，也不會有任何東西去詢問對方中繼。回到 0.9.35 後，搬移會在啟動時恢復並照常確定。如果可以，請先確定或完成搬移。
- **在 0.9.34 下，已暫停的專案不再擱置 agent session**；不會有卡片，session 直接啟動。

<a id="downgrade-0-9-33"></a>

### 退回 0.9.33 <kbd>0.9.34 新增</kbd>

退回是安全的：`oar update --to 0.9.33` 或 `npm install -g @oar-sh/oar@0.9.33`。在 git checkout 中：先 `git checkout v0.9.33`，再 `npm ci`，然後重新啟動中繼。0.9.34 沒有新增遷移，也沒有新增資料表。退回後的變化如下：

- **0.9.33 保留已儲存的權限，但會忽略它們。** **Create session groups**（建立 session 群組）的層級留在資料庫中，每個 **Allow for this session**（在此 session 中一律允許）也留在該對話的中繼解鎖紀錄旁。0.9.33 不會在任何地方顯示它們，Settings 和 `list_relays` 中都沒有；不會把它們算成已解鎖的中繼，鎖定的中繼仍然鎖定；只有在刪除該對話的解鎖紀錄時才會一併刪除。回到 0.9.34 後，層級和已允許的 session 都會再次出現。
- **在 0.9.33 上，agent 不會建立群組。** agent 啟動 session 時若指定了不存在的群組，session 將不屬於任何群組，並附上一則說明：只有你能建立群組；無論儲存的層級為何，都不會顯示卡片。agent 在 0.9.34 上建立的群組會保留；在 0.9.33 上，群組的最後一個 session 離開後，它同樣會消失。

<a id="downgrade-0-9-32"></a>

### 退回 0.9.32 <kbd>0.9.33 新增</kbd>

`oar update --to 0.9.32` 就夠了，`npm install -g @oar-sh/oar@0.9.32` 也可以。在 git 檢出中：先 `git checkout v0.9.32`，再 `npm ci`，然後重新啟動中繼。

- **沒有資料庫步驟。** 0.9.33 沒有加入遷移和設定，也不儲存任何 Copilot 選項：它在每個 Copilot session 啟動時對其進行設定。
- **在 Copilot CLI 1.0.113 及更新版本上，Copilot 會再次出問題。** 0.9.32 依舊版 CLI 所需的方式啟動 Copilot 執行環境，而這些版本會拒絕這種方式：每個 Copilot 和 OpenAI 回合都會失敗，模型清單和 session 匯入也會失敗。只有 1.0.112 或更舊的 Copilot CLI 才能搭配 0.9.32 運作，而 0.9.33 又會拒絕它。
- **`oar update --to 0.9.32` 由 0.9.33 執行。** 它用 `--ignore-scripts` 安裝，在 Termux、32 位元 ARM 和 FreeBSD 上會先檢查建置工具。如果 0.9.32 的綁定無法建置，它會保留中繼正在使用的綁定（兩者都附 better-sqlite3 13.0.3），0.9.32 就用它啟動。之後的更新又由 0.9.32 執行，沒有這項檢查。如果改用 `npm install -g @oar-sh/oar@0.9.32`，之後請在 Termux、32 位元 ARM 和 FreeBSD 上執行 `oar build-native`。
- **頁面會再次從 jsDelivr 和 cdnjs 載入它的函式庫，** 沒有頁面政策，agent 從其他網站連結的圖片和影片也會再次載入，在對話和 **🖼️ Media** 中都是如此。
- **0.9.32 啟動時可能再次寫入一個空的 SDK 狀態紀錄；** 0.9.32 照常讀取它。

<a id="downgrade-0-9-31"></a>

### 退回 0.9.31 <kbd>0.9.32 新增</kbd>

`oar update --to 0.9.31` 就夠了，`npm install -g @oar-sh/oar@0.9.31` 也可以。在 git 檢出中：先 `git checkout v0.9.31`，再 `npm ci`，然後重新啟動中繼。

- **沒有資料庫步驟。** 0.9.32 沒有加入遷移，也不會儲存任何 0.9.31 無法讀取的內容。因停滯而失敗的回合會保留它的註記。
- **預覽上限再次是 `previews.maxLive`。** 0.9.31 不會讀取 **Maximum live previews**（即時預覽上限）；儲存的值留在資料庫中，不起作用。上限是 `config.json` 中的 `previews.maxLive`，沒有它時為 8，而 `previews.maxLive: 0` 再次表示 8。運作中的預覽會一直存在，直到被關閉。回到 0.9.32 時，儲存的滑桿值會再次生效。
- **Claude 的長條可能再次消失。** 0.9.31 會照原樣顯示儲存的 Claude 讀數，包括從先前回合保留下來的長條（不附說明它有多舊的註記），以及時間窗已經重設的長條，直到下一個 Claude 回合取代它為止。從那之後，只讀到部分上限的回合會再次取代長條，每個 Claude 回合結束時也會再次掃描對話紀錄。沒有長條的卡片會再次說這個 session 是用 API 金鑰或第三方供應商登入，即使儲存的讀數是一次失敗或逾時的上限讀取也一樣。
- **`relay_info` 再次列出所有內容。** agent 傳入 `provider` 和 `verbose` 時，它會把它們列在 `ignored` 中，`relay_tool` 的結果也會再次帶有縮排。
- **Grok** 會再次在 20,000 位元組處截斷工具結果，除非 worker 的環境設定了 `GROK_MAX_MCP_OUTPUT_BYTES` 或 `MAX_MCP_OUTPUT_BYTES`。新對話的第一次中繼工具呼叫可能再次失敗，工具呼叫前後的文字會再次黏在一起，用量卡片也不再說明它為什麼沒有數字。
- **Inbox 會開在 All。** 0.9.31 不會讀取 0.9.32 存在瀏覽器中的 Inbox 檢視，而儲存你的 **Mine**（我的）或 **Agents**（agent）選擇的舊鍵，已被 0.9.32 移除。**Unanswered**（未回答）、**This relay**（此中繼）、群組和摺疊都不存在。回到 0.9.32 時，Inbox 會恢復成你離開時的樣子；這段期間你在 0.9.31 下選擇的 **Mine** 或 **Agents** 會被捨棄。
- **🔥 回到 5 分鐘。** 0.9.31 會忽略你設定的時間窗，使用固定的 5 分鐘；🔥 是否開啟則會保留。回到 0.9.32 時，你設定的時間窗會恢復。
- **沉默的 Claude 回合會再次佔住對話**，直到你按下 **Stop**（停止）；如果 Claude Code 忽略了 Stop，則要等到你使用 **☠️ Kill session**（強制結束 session）。0.9.31 只會把這種沉默寫入 worker 的記錄。
- **配對的中繼**：0.9.32 上的 Inbox 會不分群組地列出 0.9.31 中繼的項目，0.9.31 上的 Inbox 會忽略 0.9.32 中繼送來的群組。

<a id="downgrade-0-9-30"></a>

### 退回 0.9.30 <kbd>0.9.31 新增</kbd>

`oar update --to 0.9.30` 就夠了，`npm install -g @oar-sh/oar@0.9.30` 也可以。在 git 檢出中：先 `git checkout v0.9.30`，再 `npm ci`，然後重新啟動中繼。

- **沒有資料庫步驟。** 0.9.31 沒有加入遷移，也不會儲存任何 0.9.30 不會讀取的內容。壓縮過的對話會留在建立它們時的供應商上。
- **Copilot 開關會保留它的值。** 只有一種情況不同：如果在 0.9.31 下，讓使用中的中繼保持 Copilot 開啟的資料庫更新失敗了，開關就仍然是未設定的。0.9.30 會在啟動時再次執行這項更新，成功時會讓 Copilot 保持開啟，和 0.9.31 下一次啟動時的做法一樣。如果再次失敗，0.9.30 不會讓 Copilot 維持關閉：它會依據 Copilot CLI 決定開關（已安裝且執行過一次時開啟，否則關閉），並儲存這個結果。如果這個結果也無法儲存，0.9.30 會在啟動後立即停止，因為它第一次讀取開關時就會發生錯誤。
- **回到 0.9.31 時**，開關仍是它當時的值。

<a id="downgrade-0-9-29"></a>

### 退回 0.9.29 <kbd>0.9.30 新增</kbd>

`oar update --to 0.9.29` 就夠了，`npm install -g @oar-sh/oar@0.9.29` 也可以。在 git 檢出中：先 `git checkout v0.9.29`，再 `npm ci`，然後重新啟動中繼。

- **沒有資料庫步驟。** 0.9.29 會在資料庫維持原樣的情況下啟動和執行。Copilot 開關所儲存的設定，0.9.29 從來不會讀取。
- **Copilot 會再次開啟**，不管它的開關原本是什麼；在 0.9.29 中它一向是開啟的。Copilot 對話也會再次接受訊息。
- **空的對話會再次被移動**：移動發生在儲存設定時，而不是啟動時。在 Grok 分頁每次儲存，都會在 Grok 開啟時把尚未送出訊息的對話從 Copilot 移到 Grok，在 Grok 關閉時從 Grok 移到 Copilot。關閉 Claude 或 Claude API，以及移除 OpenAI、Cursor、DeepSeek 或 Claude API 的金鑰，都會把該供應商的空對話移到 Copilot。因此，在 0.9.30 下 Grok 關閉期間留在 Grok 上的空對話，會在下一次於 Grok 分頁儲存時被移動，而不只是在再次關閉時；其他供應商上的空對話只會在再次關閉或移除金鑰時被移動。
- **回到 0.9.30 時**，開關會是它原本的值。

<a id="downgrade-0-9-28"></a>

### 退回 0.9.28 <kbd>0.9.29 新增</kbd>

`oar update --to 0.9.28` 就夠了，`npm install -g @oar-sh/oar@0.9.28` 也可以。在 git 檢出中：先 `git checkout v0.9.28`，再 `npm ci`，然後重新啟動中繼。

- **沒有資料庫步驟。** 兩個版本使用相同的資料庫結構。
- **推播通知會繼續運作。** 0.9.28 會重新使用 `web-push` 套件，並以資料庫中同一組金鑰簽章，所以原本那些裝置會繼續收到通知。
- **封存不再取消排隊中的訊息：** 在那個版本中，已為某個對話排入佇列的排程提示、中繼事件或接續訊息，可能會在你封存它之後讓它再次啟動。

<a id="downgrade-0-9-27"></a>

### 退回 0.9.27 <kbd>0.9.28 新增</kbd>

`oar update --to 0.9.27` 就夠了，`npm install -g @oar-sh/oar@0.9.27` 也可以。在 git 檢出中：先 `git checkout v0.9.27`，再重新啟動中繼。

- **沒有資料庫步驟。** 0.9.27 會忽略遷移 0042 新增的三個欄位。
- **遲來的回覆會停止。** 已記錄但尚未送達的遲來回覆會維持未送達。沒有等待就傳送的提示，會再次以 `turn_end` 喚醒監看者，就像 0.9.28 之前一樣。
- **迴圈保護再次固定為 30。** 0.9.27 會忽略 **Loop guard**（迴圈保護）設定，以及你曾回答 **Allow for this session**（在此 session 中一律允許）的對話：它在每個對話中都會於 30 則提示後詢問。這兩者都會保存下來，留待之後的更新使用。
- **開關會恢復原狀。** 因為沒有刪除任何東西，0.9.27 會再次讀取它儲存的功能值：你原本設為關閉的開關，在那裡又會是關閉的。
- **擴充功能引擎會回來。** 0.9.27 會再次讀取儲存的 **Copilot engine**（Copilot 引擎），而它的 `oar copilot` 在下次執行時，會再次把全域包裝程式寫進 `~/.copilot/extensions/web-relay/`。
- **Copilot CLI 會保留。** 從 **Settings → Providers → Copilot**（設定 → 供應商 → Copilot）安裝的 CLI 會維持安裝狀態，0.9.27 也會使用它。在那個版本中，這一列又會變成唯讀，而在中繼執行期間安裝或更新的 CLI，需要重新啟動中繼才會生效。在 macOS 上，0.9.27 只會在 `~/Library/Application Support/copilot/pkg` 中尋找，不會在 CLI 存放各版本的 `~/Library/Caches/copilot/pkg` 中尋找，因此會退回使用擴充功能引擎。
- **之後再回到 0.9.28** 時：0.9.27 傳送、而且回覆沒有被任何等待收到的提示，到時候會收到它的遲來回覆，前提是 0.9.27 仍保留著它（一天）。回覆已被等待收到的提示則不會。

<a id="downgrade-0-9-26"></a>

### 退回 0.9.26 <kbd>0.9.27 新增</kbd>

`oar update --to 0.9.26` 就夠了，在 npm 12 下也一樣：0.9.26 不會執行任何安裝腳本。`npm install -g @oar-sh/oar@0.9.26` 也可以；如果安裝程式把 OAR 裝在 `~/.oar/npm`，`curl -fsSL oar.sh/install | OAR_VERSION=0.9.26 sh` 效果也相同。在 git 檢出中：先 `git checkout v0.9.26`，再重新啟動中繼。

- **先移除配對的中繼。** 退回之前，請在 **Settings → Relays**（設定 → 中繼）中移除每一個配對的中繼，之後再重新配對。0.9.26 不認識金鑰，它每分鐘會把自己的中繼 token 傳給每一個它認為使用那個 token 的配對中繼。0.9.27 改以一個固定的預留值儲存以金鑰配對和沒有 token 的配對，所以 0.9.26 送出的是這個預留值，另一個中繼會拒絕它，那一列會顯示 *unauthorized*（未授權）；但手動編輯過的項目仍然會收到 token。
- **中繼 token。** 0.9.26 從 `config.json` 讀取它的 token，而那裡已經沒有 token 了，所以它每次啟動都會自己產生一個，並對每個人回應 `401`。請在那裡執行 `oar setup --new-token`：它會把新的 token 寫入 `config.json` 並顯示出來。
- **瀏覽器要重新登入。** 0.9.26 不認識瀏覽器 session：它會忽略遷移 0041 新增的資料表，每個瀏覽器都會看到登入框。請用 `oar setup --new-token` 提供的 token 登入。
- **沒有資料庫步驟。** 0.9.26 會忽略 0.9.27 加到資料庫中的內容。
- **之後再回到 0.9.27** 時：`oar setup --new-token` 寫入 `config.json` 的 token 會再次以雜湊形式成為中繼 token，網頁介面會顯示 *The relay token was changed outside OAR*：如果是你做的，就關閉它。你在退回之前於 0.9.27 上產生的 token 不再有效。

<a id="downgrade-0-9-25"></a>

### 退回 0.9.25 <kbd>0.9.26 新增</kbd>

`oar update --to 0.9.25` 就夠了，在 npm 12 下也一樣：0.9.25 不會執行任何安裝腳本。`npm install -g @oar-sh/oar@0.9.25` 也可以；如果安裝程式把 OAR 裝在 `~/.oar/npm`，`curl -fsSL oar.sh/install | OAR_VERSION=0.9.25 sh` 效果也相同。在 git 檢出中：先 `git checkout v0.9.25`，再重新啟動中繼。

- **沒有資料庫步驟。** 0.9.26 沒有遷移。
- **0.9.25 的不同之處。** 設定會回到它們在 **General** 上的舊位置，值都會保留；上次開著 **Appearance**（外觀）的瀏覽器會開啟 **General**。公式會再次依照 0.9.25 的規則處理，Claude、Claude API 和 DeepSeek 在 *plan* 中含有清單行的回覆，也會再次產生計畫看板。在 0.9.26 上產生的看板會保留完整的計畫。

<a id="downgrade-0-9-24"></a>

### 退回 0.9.24 <kbd>0.9.25 新增</kbd>

`oar update --to 0.9.24` 就夠了，在 npm 12 下也一樣：0.9.24 不會執行任何安裝腳本。如果安裝程式把 OAR 裝在 `~/.oar/npm`，`curl -fsSL oar.sh/install | OAR_VERSION=0.9.24 sh` 效果相同。在 git 檢出中：先 `git checkout v0.9.24`，再 `npm ci`。

- **沒有資料庫步驟。** 0.9.24 會忽略新的資料表和欄位。遷移 0039 的觸發程序會保留，並繼續為索引記錄新訊息；你再次更新時，0.9.25 會處理這些訊息。如果你要手動移除索引，請先刪除它的兩個觸發程序，再刪除它的三張資料表：在觸發程序之前刪除的資料表，會讓每則新訊息都失敗。
- **0.9.24 沒有的功能。** 沒有媒體庫，也沒有每日圖片上限：圖片回合會再次不受上限限制，失敗的回合也會像 0.9.25 之前一樣回到佇列。你的圖片預設和上限會保存下來，供之後更新時使用。

<a id="downgrade-0-9-23"></a>

### 退回 0.9.23 <kbd>0.9.24 新增</kbd>

0.9.23 需要 koffi 的安裝腳本，而 0.9.24 的 `oar update --to 0.9.23` 不傳入任何 `--allow-scripts`。在 npm 12 下，koffi 因此會缺少它的安裝腳本。請改用 npm 退回：

```bash
npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi
```

如果安裝程式把 OAR 放在 `~/.oar/npm`，請再次執行安裝程式：`curl -fsSL oar.sh/install | OAR_VERSION=0.9.23 sh`，它會自己允許這些腳本。使用 npm 10 或 11 時，`oar update --to 0.9.23` 就夠了。在 git 檢出中：`git checkout v0.9.23`，然後 `npm ci`。

- **資料庫不需要任何步驟。**
- **在 0.9.24 上所做的模型選擇不會帶回去。** 對於 Claude、Claude API、Cursor、Grok 和 DeepSeek，0.9.23 會顯示更新時已開啟的模型，OpenAI 則會再次提供每個模型。Copilot 會保留它的選擇。
- **SDK 資料夾。** 0.9.23 不使用狀態資料夾中的 `sdks/`。等到沒有任何 0.9.24 中繼在執行時，再刪除它。

<a id="downgrade"></a>

### 退回 0.9.22 <kbd>0.9.23 新增</kbd>

0.9.22 需要 `@oar-sh/oar`、better-sqlite3 和 koffi 的安裝腳本，而 0.9.23 的 `oar update --to 0.9.22` 只指名了 koffi。在 npm 12 下，舊的 SQLite 模組因此沒有綁定，中繼無法啟動。請直接用 npm 退回，它會保留舊的清單：

```bash
npm install -g @oar-sh/oar@0.9.22 --allow-scripts=@oar-sh/oar,better-sqlite3,koffi
```

如果安裝程式把 OAR 放在 `~/.oar/npm`，請改為再次執行安裝程式：`curl -fsSL oar.sh/install | OAR_VERSION=0.9.22 sh`，它會傳入同樣的清單。使用 npm 10 或 11 時，`oar update --to 0.9.22` 就夠了。資料庫不需要任何步驟。

<a id="channels"></a>

## 通道

有兩個通道：*stable* 和 *beta*。beta 版本的樣子像 `0.9.19-beta.1`，排序上低於相同號碼的 stable 版本。

中繼沒有通道設定。它跟隨所執行版本的通道：beta 版本跟隨 beta，其他版本跟隨 stable。這同時適用於它自己的檢查和 `oar update`。

| 你想要 | 這樣做 |
|---|---|
| 從一開始就使用 beta | 以 `OAR_CHANNEL=beta` 安裝；見[安裝](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#unix-options) |
| 把 stable 安裝改為 beta | 執行一次 `oar update --beta` |
| 留在 beta | 什麼都不用做 |
| 回到 stable | `oar update --to <stable version>`，例如 `oar update --to 0.9.10`。執行 stable 版本的中繼會再次跟隨 stable |

只要 manifest 在 beta 下列出的版本比執行中的版本新，beta 中繼就會收到它，不論那是什麼版本。當 beta 項目列出的是 stable 版本時（0.9.19 的兩個項目都是如此），beta 中繼會換到該版本，並從此跟隨 stable。要換到較舊的版本需要 `--to`。

<a id="touches"></a>

## 更新不會動到什麼

| | 更新之後 |
|---|---|
| 狀態資料夾、設定檔、上傳的檔案、記錄 | 不受影響。見[檔案與資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) |
| 較早版本存放在套件內的資料 | <kbd>0.9.14 新增</kbd> 在更新安裝期間、npm 移除舊版本之前，複製到 `data/rescued-package-data/<time>/`，並在下次啟動時接手。<kbd>0.9.23 新增</kbd> 現在不再複製：從 0.9.13 或更早的版本更新時，請先自行把資料複製出來。見 [0.9.23 的升級說明](#upgrade-0-9-23) |
| 資料庫 | 保留。版本需要的遷移會在第一次啟動時自行執行。<kbd>0.9.20 新增</kbd> 在遷移之前，新版本第一次啟動時會把資料庫複製到 `backups/`，並保留最近的兩份副本。見[備份](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup) |
| 已安裝的 App | 網頁介面來自中繼，所以會跟著中繼一起改變。已安裝的 App 會在啟動時切換到新版本；你不需要重新安裝。見[安裝成 App](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#updates) |
| 執行中的 session | 見下文 |
| Agent SDK | <kbd>0.9.24 新增</kbd> 新版本的 SDK 版本會在它第一次啟動時，在背景為使用中的供應商下載。中繼也會保留前一個版本，並刪除更舊的版本。見 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks) |
| 供應商 CLI | 不會更新。見下文 |

<a id="sessions"></a>

### 原本在執行的 session

重新啟動會等到沒有回合在執行，然後中繼以新的程式碼再次啟動。更新之前啟動的 agent 處理程序，在它們再次啟動之前都還是舊的程式碼。session 的 agent 在啟動時得知自己有哪些工具。0.9.10 版本就是一個例子：更新前就已在執行的 session，在它的 agent 重新啟動之前，既不提供 [`remote_relay`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)（現為 `relay_tool`）的 `subscribe`，也不提供 `usage`。在 0.9.11 中，更新前啟動的 worker 無法向重新啟動後的中繼回報它的[背景任務](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)。在 0.9.12 中，指令的[主控台](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#console)需要更新後啟動的 agent，任務面板中 Grok 的終端機也是。在 0.9.13 中，[管線接到 `tail` 的指令的標記](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tail)需要更新後啟動的 agent，因為指令列是由 agent 回報的。在閒置的 session 上執行 [**Kill session**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#kill)（強制結束 session）會重新啟動它，下一則訊息會啟動新的 agent。見[重新啟動與繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<kbd>0.9.21 新增</kbd> 從 0.9.21 起，中繼會自己做這件事：session 一閒置，它就會把執行舊程式碼的 agent 處理程序換成執行新程式碼的處理程序，通常是在 session 最後一個回合之後約 10 分鐘。對話和它的訊息都會保留；不需要手動做任何事。這也涵蓋在更新到 0.9.21 之前啟動的處理程序。<kbd>0.9.48 新增</kbd> 一直忙碌的 session 也會被替換，在它的某個回合結束幾秒後。見[更新後的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)。

<a id="provider-clis"></a>

### 供應商 CLI

OAR 只會更新自己。[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cli)、[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cli) 和 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#needs) 的命令列工具是獨立的程式；見[安裝或更新供應商的 CLI](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cli)。

<a id="caveats"></a>

## 須知

- **全域安裝上的 Cursor。** <kbd>0.9.14 新增</kbd> Cursor agent 存放區位於中繼資料目錄中的 `cursor-agents`，所以更新不再會取代它們。0.9.14 之前，它們預設位於套件資料夾內，存放區被更新移除的對話會得到一個新的 agent。見[檔案與資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#outside)和 [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **Windows。** 全域安裝會從 OAR 狀態資料夾（`%APPDATA%\oar`）而不是從套件資料夾執行中繼，所以更新可以在中繼執行時取代套件。自動啟動項目會啟動已安裝的套件；見[自動啟動](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="checkout"></a>

## git 檢出

檢出絕不會自行更新，**Update** 和 `oar update` 在上面也都無法使用。請 pull、安裝，然後用對話 `︙` 選單中的 [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restart)（重新啟動網頁中繼）重新啟動中繼：

```bash
git pull
npm install
```

<kbd>0.9.20 新增</kbd> 每個新 commit 第一次啟動時，都會在遷移之前把資料庫備份到 `server/backups/`，就像全域安裝上的新版本一樣。見[安裝](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#checkout)。

<a id="upgrade-notes"></a>

## 升級說明

更新需要你執行的步驟，從最新的版本開始列出。未列出的版本不需要任何步驟。

<a id="upgrade-0-9-48"></a>

### 0.9.48 <kbd>0.9.48 新增</kbd>

在全域安裝上，0.9.48 不需要你做任何事。變化如下：

- **兩個資料庫遷移，0079 和 0080**；schema 版本為 80。它們新增欄位，不會變更任何資料：切片自己的目標分支（每個現有切片都是空的，也就是沿用專案的目標分支）和 **Keep awake**（每個現有 session 都為關閉）。開啟備份時，中繼會先寫入一份以 0.9.47 命名的資料庫副本（`oar-0.9.47-<date and time>-pre-update.db`）；[退回 0.9.47](#downgrade-0-9-47)用的就是它。備份關閉時，請先執行 [`oar backup`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **忙碌 session 的 worker 會在更新後的兩個回合之間重新啟動一次**，以便[執行新的程式碼](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)。屆時用 Claude Code 自己的 CronCreate 或 ScheduleWakeup 設定的計時器會結束；任何必須在重新啟動後繼續存在的東西，請使用中繼排程。
- **你現有的設定沒有任何預設值變更：** **Stop idle session workers after** 一開始為 **Never**。
- **配對的中繼：** 切片目標分支需要專案的所屬中繼執行 0.9.48；較舊的中繼會拒絕它。

<a id="upgrade-0-9-47"></a>

### 0.9.47 <kbd>0.9.47 新增</kbd>

在全域安裝上，0.9.47 不需要你做任何事，除非你的腳本或 agent 用 agent token 對 session 傳送提示。變化如下：

- **兩個資料庫遷移，0077 和 0078**；schema 版本為 78。它們新增欄位，不會變更任何資料：每個機密的描述、機器人連結的模式（每個現有連結為 *all*），以及訊息來自的管道。開啟備份時，中繼會先寫入一份以 0.9.46 命名的資料庫副本（`oar-0.9.46-<date and time>-pre-update.db`）；[退回 0.9.46](#downgrade-0-9-46)用的就是它。備份關閉時，請先執行 [`oar backup`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **用 agent token 直接傳送的提示會被拒絕**，回傳 403 `AUTH_RELAY_TOOL_REQUIRED`。請使用 `relay_tool` 的 `send`，或者，對於你自己使用 `oar agent-token` 的腳本，開啟 **Direct prompts from host scripts**。參見[來自 agent 和腳本的提示](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#prompts)。
- **連結機器人後，`notify` 要等 session 的 worker 重新啟動後才會出現**。worker 在機器人連結到聊天之前就已啟動的 session，要到它下次啟動時才會提供它。
- **你現有的設定沒有任何預設值變更：** **Direct prompts from host scripts** 一開始為關閉，每個機器人連結都繼續傳送每則回覆，除非管線寫明 `failure: { skip: true }`，否則沒有管線會略過失敗的步驟。

<a id="upgrade-0-9-46"></a>

### 0.9.46 <kbd>0.9.46 新增</kbd>

在全域安裝上，0.9.46 不需要你做任何事，但從現在起，較舊的 OAR 會拒絕較新版本寫過的資料庫，你 `PATH` 上的較舊 `oar` 也會拒絕執行中繼。變化如下：

- **第一次啟動時執行四個資料庫遷移，0073–0076。** 0073 新增管線 **Agents may run and control** 開關所用的資料表（沒有列的管線即為關閉）；0074 給佇列新增兩個欄位，記錄一個回合及其第一個工具啟動的時間，給中繼事件新增一個計數器，並新增一個索引；0075 新增 session 的工具選擇（先前的每個 session 都為空：它們的所有工具都保持開啟）；0076 新增管線自己的腳本及其修訂版所用的資料表（`pipeline_scripts`、`pipeline_script_revisions`），以及欄位 `pipeline_runs.scripts_json`（先前的每次執行為空）。它們會新增資料表、欄位和一個索引，不會變更任何資料。
- **資料庫會記錄它的 schema 版本**（0.9.46 為 76），`/api/status` 把它顯示為 `schemaVersion`。比該 schema 更舊的 OAR 會拒絕在該資料庫上啟動：它不變更其中的任何內容，並以結束代碼 78 和 `DB_SCHEMA_NEWER` 停止。0.9.45 及更早版本不讀取它，因此[退回 0.9.45](#downgrade-0-9-45)仍然有效；從新增了遷移的更高版本退回 0.9.46，則意味著還原一個在那個版本第一次執行之前所做的備份。參見[安裝和啟動](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#starting)。
- **更新之前先備份。** 開啟備份時，中繼會在新版本第一次執行之前複製資料庫，並以之前執行的版本命名（`oar-0.9.45-<date and time>-pre-update.db`）。備份關閉時，或為了你自己的副本，請先執行 [`oar backup`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **`oar` 會在每個指令之前對照中繼檢查它的版本**（只有 0.9.46 及更新版本這樣做）。比中繼或資料庫的 schema 更舊的會拒絕執行中繼或寫入其資料的指令，結束代碼為 78 和 `CLI_VERSION_MISMATCH`。`npm install -g` 之後立刻，新的 `oar` 配著仍在執行的舊中繼只拒絕 `start`；`oar update` 和 `oar restart` 會像以前一樣把中繼移到新版本。參見[版本檢查](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#version-check)和[這台機器上的另一個 oar](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#another-oar)。
- **資料庫的暫存檔案移到資料資料夾中的 `tmp/`，**位於資料庫自己的磁碟上，現在那塊磁碟需要空間；系統 TEMP 磁碟已滿不再會讓資料庫寫入失敗。參見[中繼停止接受新工作](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#storage-hold)。
- **中繼會在第一次啟動時下載 Claude Agent SDK 0.3.354**，與每次 SDK 升級一樣。
- **已配對的中繼：** agent 只有在已配對的中繼執行 0.9.46 或更新版本時，才能在那裡讀取或寫入[管線自己的腳本](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#scripts)；較舊的會被拒絕，在傳送任何內容之前回傳 409 `REMOTE_RELAY_UNSUPPORTED`。
- **預設情況下你的任何東西都不會改變：** 每個 session 保留每個工具，工具預設值全部開啟，安全資料夾清單為空，每條管線的 **Agents may run and control** 都是關閉的，新的每日音訊上限為 USD 2。
- **沒有新的套件。** 根目錄的 `package.json` 和 `package-lock.json` 只改變它們的版本。0.9.45 的 **Update** 按鈕和 `oar update` 會像以前一樣安裝 0.9.46。
- **從 0.9.44 或更早版本升級時，**[0.9.45 的說明](#upgrade-0-9-45)同樣適用。
- **可以退回 0.9.45。** 參見[退回 0.9.45](#downgrade-0-9-45)。

<a id="upgrade-0-9-45"></a>

### 0.9.45 <kbd>0.9.45 新增</kbd>

在全域安裝上，0.9.45 不需要你做任何事，但低於 *full* 的配對會拒絕更多操作，而以 `auto` 啟動 Claude、Claude API 或 DeepSeek 對話會被拒絕。變化如下：

- **第一次啟動時執行九個資料庫遷移：0061–0064、0066–0068、0070 和 0072。** 0061 新增管線、它們的修訂版和授權；0062 新增它們的執行和步驟；0063 新增管線步驟重複使用的 session、session 上的管線參照和 GPU 佇列；0064 新增機密儲存區；0066 新增管線的 webhook 和中繼排程上的目標類型；0067 新增步驟傳遞的檔案及其在中繼之間的副本，以及圖片預約上的管線欄位；0068 新增這個中繼附加到配對的中繼之專案的群組；0070 新增 session 的工具政策（只為管線建立的 session 設定）；0072 新增兩個開關用的資料表：每個開關被設定的值，以及它的切換紀錄（在那裡沒有值的開關是關閉的）。它們會新增資料表和欄位，不會變更資料。
- **一開始沒有設定管線資料夾，** 所以腳本步驟會在 workspace 根目錄中執行（兩者都沒有的中繼不會執行腳本）。設定 **⚙️ Settings → Security → Pipeline folder**（⚙️ 設定 → 安全性 → 管線資料夾），即可把管線的工作放在專用資料夾中。見[管線資料夾](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder)。
- **不同版本的配對的中繼。** 配對的中繼上的腳本步驟、呼叫和 `offline: skip`，需要那個中繼執行 0.9.45、雙向都是 *Full*，並在那裡為這個中繼開啟 **run pipeline scripts**（執行管線腳本）；較舊的中繼會讓步驟失敗。配對的中繼的專案頁面，以及把群組附加到它的專案，也需要它執行 0.9.45（`PROJECT_HOME_OUTDATED`）。較舊的中繼沒有管線：發給它的 `relay_tool` 管線呼叫會以 409 `REMOTE_RELAY_UNSUPPORTED` 被拒絕。見[配對的中繼上的步驟](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired)。
- **低於 *full* 的配對會拒絕更多操作。** 配對的中繼的 agent 不能再超出這個中繼對該配對設定的權限去變更這裡的專案。需要時，請在 **⚙️ Settings → Relays**（⚙️ 設定 → 中繼）中提高該配對的權限。
- **以 `auto` 啟動 Claude、Claude API 或 DeepSeek 對話會被拒絕，**錯誤為 `MODEL_REQUIRED`：在那裡 `auto` 不指定任何模型，所以腳本和 agent 必須指定一個。不帶模型的啟動以前就會被拒絕；不帶模型的 `relay_tool` `create_session` 仍會在該供應商提供時沿用呼叫端 session 的模型。
- **沒有新的套件。** 根目錄的 `package.json` 和 `package-lock.json` 只改變了版本。0.9.44 的 **Update** 按鈕和 `oar update` 會和以前一樣安裝 0.9.45。
- **從 0.9.43 或更早版本升級時，**[0.9.44 的說明](#upgrade-0-9-44)同樣適用。
- **退回 0.9.44** 是可以的；請先取消需要結束的執行，開關的值會留在資料庫中。見[退回 0.9.44](#downgrade-0-9-44)。

<a id="upgrade-0-9-44"></a>

### 0.9.44 <kbd>0.9.44 新增</kbd>

在全域安裝上，0.9.44 不需要你做任何事，但寫入配對的中繼之專案的腳本和 agent 會看到新的回答。變化如下：

- **第一次啟動時執行兩個資料庫遷移 0059 和 0060。** 0059 新增 `project_claim_releases`，記錄這個中繼的 session 在配對的中繼之專案上持有的認領及其釋出。0060 新增 `relay_held_answers`，即配對的中繼不在線時你對它的卡片所給的回答，以及 `relay_answer_receipts`，即配對的中繼送到這裡的回答。兩者都不改變任何資料。
- **不同版本的配對的中繼。** 送往執行 0.9.43 或更早版本之中繼、帶有 `version` 的寫入會被拒絕，回傳 `PROJECT_HOME_OUTDATED`；請省略版本，或更新那個中繼。給這種中繼的認領釋出會等到它執行 0.9.44。已封存 session 的卡片只會從執行 0.9.44 的配對的中繼顯示。見[配對的中繼上的專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired)。
- **一組配對的兩個中繼都需要 0.9.44，才能跨中繼回答卡片。** 在那之前，每張卡片都和以前一樣在它自己的中繼上回答。
- **在這裡回答配對的中繼的卡片，取決於它為此中繼設的等級。** 若要從這個 Inbox 回答它的 ask 提問、提問卡片、計畫卡片和搬移，那個中繼為此中繼設的項目需要 **prompt**（傳送提示）或 **full**（完整存取）；核准和 Claude Cloud 的工具權限則需要由它的擁有者設定的 **full**。設為 **read**（讀取），或此中繼以單向方式新增了那個中繼時，它們仍要在那裡回答。見[已配對中繼的卡片](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired-answers)。
- **這次變更之前儲存的 Telegram 提示保留舊的標記**，也就是無法檢查的 agent 提示的標記。只有升級後傳送的訊息才會顯示為你自己的話。
- **在配對的中繼沒有回應期間寫入其專案的腳本和 agent**，以前部分寫入會得到 `"status": "queued"`；現在它們會得到 `PROJECT_HOME_OFFLINE`，應該在那個中繼回應後再試一次。升級前 0.9.43 排入佇列的更新，會依序各送達一次，除非它們已等待 14 天而過期。
- **先前的封存所取消的卡片會保持取消。** 只有從 0.9.44 起的封存會保留 session 的卡片。
- **沒有新的套件。** 根目錄的 `package.json` 和 `package-lock.json` 只改變了版本，agent SDK 的固定版本不變。0.9.43 的 **Update** 按鈕和 `oar update` 會和以前一樣安裝 0.9.44。
- **從 0.9.42 或更早版本升級時，**[0.9.43 的說明](#upgrade-0-9-43)同樣適用：遷移 0056、沒有模型的 Copilot 對話、在腳本中指定模型，以及在第一次啟動時重寫的 Windows 啟動器。
- **退回 0.9.43** 是可以的；不要在對方中繼可能已經接受的搬移上使用它的強制 **Cancel move**。見[退回 0.9.43](#downgrade-0-9-43)。

<a id="upgrade-0-9-43"></a>

### 0.9.43 <kbd>0.9.43 新增</kbd>

在全域安裝上，0.9.43 不需要你做任何事，但開始對話的腳本必須指定模型。變化如下：

- **第一次啟動時執行一個資料庫遷移 0056。** 它不改變任何資料表，只為舊的使用中對話加上模型：每個沒有自己模型的使用中對話，會得到它的供應商分頁當時生效的預設模型（最後儲存的那個，沒有儲存過時就是當時使用的那個）。已封存的對話不變。中繼的記錄會列出每個供應商有多少對話。
- **Copilot 對話不會被加上模型。** Copilot 從來沒有自己的預設模型，所以遷移 0056 讓沒有模型的使用中 Copilot 對話維持原樣。從網頁介面傳送時，這樣的對話在下一次傳送時會使用輸入區顯示的模型。沒有指定模型的排程、中繼事件和 agent 傳送會使用該對話的訊息最後指定的模型，沒有的話就不執行，並要求在 ⚙ 中選擇模型。要讓排程、事件或 agent 繼續使用這樣的對話，請開啟它並在 ⚙ 中選擇模型。
- **腳本要指定模型。** 沒有指定模型就開始對話的 API 呼叫端和 agent 會得到 `MODEL_REQUIRED`，以及可選模型的清單。見 [agent 啟動 session 時](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents)。
- **沒有新的套件。** 根目錄的 `package.json` 和 `package-lock.json` 沒有變化；Claude agent SDK 仍是 0.3.319，它固定的鎖定檔把 10 個相依套件升級到較新的修補或次要版本。0.9.42 的 **Update** 按鈕和 `oar update` 會和以前一樣安裝 0.9.43。
- **Windows 自動啟動：** 0.9.43 會在第一次啟動時，重寫舊版 OAR 寫下的啟動器（你手動編輯過的維持不變）；[重新啟動迴圈](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows-restart)從下一次登入或開機起生效。
- **開發者在 pull 之後：** Claude SDK 的鎖定檔變了；`npm test` 提示時，再執行一次 `npm run test:sdks`。
- **退回 0.9.42** 是可以的；如果 Windows 上開啟了自動啟動，先關閉它。見[退回 0.9.42](#downgrade-0-9-42)。

<a id="upgrade-0-9-42"></a>

### 0.9.42 <kbd>0.9.42 新增</kbd>

在全域安裝上，0.9.42 不需要你做任何事。變化如下：

- **首次啟動時執行兩個資料庫遷移**：0054 新增 [Telegram 機器人](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)及其 session 連結的資料表，0055 新增機器人已傳送訊息的資料表。兩者都只新增資料表。機器人的權杖不在資料庫中，而在中繼的 `relay-secrets.json` 裡該機器人名下。
- **沒有新的套件。** 執行時的相依性沒有變化；六個開發用套件，包括 agent SDK，已從根目錄的 `package.json` 中移除。0.9.41 的 **Update** 按鈕和 `oar update` 會和以前一樣安裝 0.9.42。
- **git 檢出不再透過 `npm install` 安裝 agent SDK。** 它的中繼會把它們下載到與全域安裝相同的資料夾。見 [git 檢出中的 agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks-checkout)。
- **開發者在 pull 之後：** 執行 `npm ci`，它會從 `node_modules` 中移除 SDK 副本，然後在每個檢出中執行一次 `npm run test:sdks`；資料夾不存在或固定版本變更時，`npm test` 會提示這個指令。從檢出執行的中繼：在重新啟動前執行 `node bin/oar.js sdk install claude` 和 `cursor`，Windows 上還要執行 `koffi`，這樣就沒有對話需要等待下載。
- **退回 0.9.41** 是可以的，但可能會遺失機器人的權杖。見[退回 0.9.41](#downgrade-0-9-41)。

<a id="upgrade-0-9-41"></a>

### 0.9.41 <kbd>0.9.41 新增</kbd>

0.9.41 不需要你做任何事。變化如下：

- **不執行任何資料庫更新**：0.9.41 沒有遷移。已儲存的 xAI API 金鑰只是中繼現有設定資料表中多出的一列。沒有新的套件，執行時的相依性也沒有變化，因此不會重新安裝任何東西。
- **更新到 0.9.41 由 0.9.40 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.41`，然後重新啟動中繼，和以前相同。
- **Grok 以外的 worker 不再從中繼環境收到 `XAI_API_KEY`。** Grok 對話照舊登入：有設定 `XAI_API_KEY` 時用它，否則用主機的 `grok login`。請參閱 [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#credential)。
- **指名 `browser_tab_shared` 或 `browser_tab_unshared` 的訂閱**會保持原樣，但只在 **Agents may use linked browsers** 開啟期間送來分頁事件。請參閱[分頁事件](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#events)。
- **仍執行 0.9.40 的配對的中繼**保留自己的規則：不論它的設定如何，它都會把分頁事件送給它授予了瀏覽器存取權的中繼；對它的計畫草稿卡片作答時，即使草稿所屬的專案已封存或正在搬移，卡片也會關閉。
- **退回 0.9.40** 是安全的；沒有需要復原的遷移。請參閱[退回 0.9.40](#downgrade-0-9-40)。

<a id="upgrade-0-9-40"></a>

### 0.9.40 <kbd>0.9.40 新增</kbd>

0.9.40 不需要你做任何事。變化如下：

- **首次啟動時執行兩個資料庫更新**（遷移 0052 和 0053）。它們只新增內容：專案切片的兩個欄位（merged 標記和計畫草稿）、專案的一個欄位（草稿編號下限，每個專案都是 0），以及一張保存中繼最後一個草稿編號的資料表。既有的內容都不會改變。沒有新的套件，執行時的相依性也沒有變化，因此不會重新安裝任何東西。
- **更新到 0.9.40 由 0.9.39 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.40`，然後重新啟動中繼，和以前相同。
- **仍執行 0.9.39 的配對的中繼**如果保存著專案，不接受里程碑重新命名、`append_note` 和 merged 標記：呼叫會回應所屬中繼較舊、沒有套用，同一次呼叫的其他變更會在那裡完成。對其專案的精簡 `read_project` 仍會以精簡形式傳回：那個中繼傳回完整回應，由此中繼產生精簡回應。那個中繼上的 session 不能用 `project_relay: "this"` 連結到此中繼的專案：它找不到這樣的專案並拒絕；請從那個中繼那一側連結。請參閱[配對的中繼上的專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired)。
- **退回 0.9.39** 是安全的；0.9.39 會忽略資料庫更新新增的內容。請參閱[退回 0.9.39](#downgrade-0-9-39)。

<a id="upgrade-0-9-39"></a>

### 0.9.39 <kbd>0.9.39 新增</kbd>

0.9.39 的版本說明沒有列出更新的步驟，也沒有列出退回的步驟。會改變的：

- **瀏覽器連結在你開啟之前一直是關閉的。** **Agents may use linked browsers**（agent 可使用已連結的瀏覽器）預設關閉，每個配對中繼那一列上的 **may use my linked browsers**（可使用我已連結的瀏覽器）也一樣。見[瀏覽器連結](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **下載變小了。** npm 套件不再附帶 KaTeX 的 `.woff` 和 `.ttf` 字型；數學式改用它的 `.woff2` 字型繪製，網頁應用程式執行時所用的每種瀏覽器本來就在用這些字型。

<a id="upgrade-0-9-38"></a>

### 0.9.38 <kbd>0.9.38 新增</kbd>

0.9.38 不需要你做任何事。變化如下：

- **沒有資料庫更新，也沒有新的套件。** 0.9.38 直接在 0.9.37 的資料庫上啟動，執行時的相依性版本與 0.9.37 相同。新的警告在讀取專案時算出，不會保存；儲存庫提議保存在專案的變更紀錄中。
- **更新到 0.9.38 由 0.9.37 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.38`，然後重新啟動中繼，和以前相同。
- **在 0.9.37 下儲存的儲存庫那一行會維持原樣**，含有不可見字元或雙向控制字元、或分支中含有非 ASCII 空格的那一行也一樣，提交檢查會繼續使用它。再次儲存或提議這樣的一行會被拒絕。
- **仍在執行 0.9.37、並保存某個專案的配對的中繼**不接受儲存庫提議：agent 帶有 `repo` 和 `branch` 的 `update_project` 會得到「the home relay is older: the repository proposal was not applied」，同一呼叫中的其他變更會在那裡完成（回應中會列出它們）。請參閱[提議儲存庫](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#repo-proposal)。
- **仍在執行 0.9.37 的配對的中繼上的 session** 在你重新開啟它處理過的切片時不會收到通知：那個中繼不接受這則訊息。頁面仍會把它算作「on a paired relay being told」；它因為那個中繼較舊而被略過，這一點只會出現在此中繼的記錄檔中。
- **用 `project_changed` 監看此處專案的 0.9.37 中繼**會依名稱讀到新的警告，例如 `warning verified_before_dependency on slice "<key>" (<id>)`。
- **退回 0.9.37** 是安全的；沒有需要復原的資料庫變更。請參閱[退回 0.9.37](#downgrade-0-9-37)。

<a id="upgrade-0-9-37"></a>

### 0.9.37 <kbd>0.9.37 新增</kbd>

0.9.37 不需要你做任何事。變化如下：

- **沒有資料庫更新，也沒有新的套件。** 0.9.37 直接在 0.9.36 的資料庫上啟動，執行時的相依性版本與 0.9.36 相同。
- **更新到 0.9.37 由 0.9.36 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.37`，然後重新啟動中繼，和以前相同。
- **仍在執行 0.9.36、並保存某個專案的配對的中繼**不會執行移動：agent 在那裡的 `slices.move` 會得到「the home relay is older: slices.move was not applied」，同一呼叫中的其他變更會在那裡完成（回應中會列出它們）。只做移動的呼叫在那裡不會改變任何東西。此中繼自己的專案中的移動不受影響。請參閱[移動切片](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#move-slice)。
- **用 `project_changed` 監看此處專案的 0.9.36 中繼**會把移到另一個里程碑讀成 `warning on slice "<key>" (<id>)`。
- **由 0.9.36 中繼建立的 session** 在缺少其建立者譜系時仍然無法驗證切片：拒絕訊息會說明那個中繼執行的是較舊的 OAR，不提供 session 的譜系；那個中繼更新後，它就可以驗證了。
- **退回 0.9.36** 是安全的；沒有需要復原的資料庫變更。請參閱[退回 0.9.36](#downgrade-0-9-36)。

<a id="upgrade-0-9-36"></a>

### 0.9.36 <kbd>0.9.36 新增</kbd>

0.9.36 不需要你做任何事。變化如下：

- **首次啟動時執行兩個資料庫更新**（遷移 0049 和 0050）。它們只新增內容：一張資料表，存放等待你 **Accept**（接受）的搬移；搬移的兩個欄位，也就是 **Refuse**（拒絕）時附上的理由，以及 **Accept** 讓搬移保持開啟的時間長度；以及兩張用於專案用量的資料表。既有的內容都不會改變。沒有新的套件，執行時的相依性也沒有變化，因此不會重新安裝任何東西。
- **更新到 0.9.36 由 0.9.35 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.36`，然後重新啟動中繼，和以前相同。
- **專案用量從這個版本開始統計。** 更新之前執行的回合不會被統計。
- **仍在執行 0.9.35 的配對的中繼**會和以前一樣，立即接收搬移給它的專案，不需要 **Accept**；可搬移到的中繼清單會註明這一點。它會忽略擱置，並拒絕搬移給它、帶有已擱置里程碑的專案。請參閱[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#accept)。
- **退回 0.9.35** 是安全的；請先完成或捨棄匯入、取消擱置已擱置的里程碑，並回答等待你 **Accept** 的搬移。請參閱[退回 0.9.35](#downgrade-0-9-35)。

<a id="upgrade-0-9-35"></a>

### 0.9.35 <kbd>0.9.35 新增</kbd>

0.9.35 不需要你做任何事。變化如下：

- **首次啟動時執行五個資料庫更新**（遷移 0044 至 0048）。它們只新增內容：專案資料表、歸在切片下的卡片、送往配對的中繼的更新佇列，以及搬移紀錄。它們為對話新增一個欄位，即 session 所處理的專案，為事件訂閱新增一個欄位，即訂閱所監看的專案。既有的內容都不會改變。執行時的相依性沒有變化。
- **更新到 0.9.35 由 0.9.34 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.35`，然後重新啟動中繼，和以前相同。
- **仍在執行 0.9.34 的配對的中繼沒有專案。** 它在 **Projects**（專案）中的那一列顯示 *unavailable (OAR too old)*；專案頁面上的 **Settings → Home relay**（設定 → 所屬中繼）會說明它無法接收該專案，因此搬移到它會被拒絕，專案留在原處；agent 在它上面的專案動作會被拒絕，並說明那個中繼執行的是較舊的 OAR。session、群組以及兩個中繼之間的其他一切照常運作。請參閱[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **退回 0.9.34** 是安全的；專案留在資料庫中，只是看不到。請參閱[退回 0.9.34](#downgrade-0-9-34)。

<a id="upgrade-0-9-34"></a>

### 0.9.34 <kbd>0.9.34 新增</kbd>

0.9.34 不需要你做任何事。變化如下：

- **沒有遷移**，也沒有新的資料表。0.9.34 可以直接在 0.9.33 的資料庫上執行。新的權限存放在既有的位置：層級在應用程式設定 `remote_relay_agent_right_levels` 中，每個 **Allow for this session** 則是該對話中繼解鎖紀錄中的一列（`right:groups`）。執行時的相依性沒有變化。
- **經你允許，agent 可以建立 session 群組。** **Create session groups** 預設為 **Ask**（詢問），因此 agent 指定一個還不存在的群組時，會用卡片詢問你。請參閱[agent 與 Session 群組](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#groups)。
- **更新到 0.9.34 由 0.9.33 的更新程式執行，** **Update** 按鈕和 `oar update` 都一樣：以中繼找到的 npm 執行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.34`，然後重新啟動中繼，和以前相同。使用 npm 11 時，這一步就已安裝版本 shrinkwrap 中的相依性樹。npm 12 會忽略 shrinkwrap：和 0.9.33 一樣，OAR 自己的相依性以其固定版本安裝，而它們的相依性則以版本範圍允許的最新版本安裝。
- **仍在執行 0.9.33 的配對的中繼不會為 agent 建立群組。** agent 在那裡啟動的 session 不屬於任何群組，agent 會收到說明；把那裡的 session 移入該中繼沒有的群組會被拒絕，什麼也不會改變。加入既有的群組和以前一樣。
- **退回 0.9.33** 是安全的；它會保留已儲存的權限，但會忽略它們。請參閱[退回 0.9.33](#downgrade-0-9-33)。

<a id="upgrade-0-9-33"></a>

### 0.9.33 <kbd>0.9.33 新增</kbd>

如果你使用 Copilot、OpenAI 或 OpenAI Image，0.9.33 需要 Copilot CLI 1.0.113 或更新版本。對你來說的改變：

- **沒有遷移**，也沒有新設定。資料庫保持原樣。
- **Copilot CLI 1.0.113 或更新版本。** 在 [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install) 中用 **Update** 更新，或在中繼主機上執行 `copilot update`。中繼不必重新啟動就能找到新的 CLI。使用更舊的版本時，一個回合會失敗，顯示 *The installed Copilot SDK … is older than 1.0.113, which this OAR needs*。見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#needs)。
- **proxy 不能改寫 JavaScript。** 頁面會用完整性雜湊值檢查 marked、KaTeX 和 highlight.js；改寫 JavaScript 回應或在其中注入內容的反向 proxy 或 tunnel 會破壞 Markdown 的呈現。見[反向 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **頁面不從其他網站載入任何內容。** 這些函式庫來自中繼，agent 從其他網站連結的圖片是連結。見[頁面只使用它自己的來源](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#page-policy)。
- **更新到 0.9.33 由 0.9.32 執行。** 0.9.32 的 **Update** 按鈕和 `oar update` 用不帶 `--ignore-scripts` 的 `npm install -g` 安裝；OAR 安裝的套件都沒有安裝腳本，所以兩種方式都不會執行任何腳本。在 Termux、32 位元 ARM 和 FreeBSD 上，0.9.32 接著像以前一樣建置綁定，沒有事先檢查，也沒有退路：建置失敗時，中繼會繼續執行到下次啟動，那次啟動會停下來並要求執行 `oar build-native`。0.9.33 的 `oar build-native` 不下載 node-gyp；如果 npm 沒有它，請先執行 `npm install -g --ignore-scripts node-gyp`。建置工具檢查和退路從 0.9.33 自己執行的第一次更新開始生效。
- **Termux、32 位元 ARM、FreeBSD：** 由 0.9.33 執行的更新，在 node-gyp、Python 3、make 和 C++ 編譯器都齊備之前會被拒絕。過去依賴 0.9.32 用 `npx` 下載 node-gyp 的主機，請用 `npm install -g --ignore-scripts node-gyp` 安裝一次。
- **相依套件：** 執行階段沒有變化；新增一個 devDependency，只有 git 檢出才會安裝它（`npm ci`）。
- **退回 0.9.32** 是安全的，但在 Copilot CLI 1.0.113 及更新版本上 Copilot 會再次出問題；見[退回 0.9.32](#downgrade-0-9-32)。

<a id="upgrade-0-9-32"></a>

### 0.9.32 <kbd>0.9.32 新增</kbd>

0.9.32 不需要你做任何事，除非你的 `config.json` 中有 `previews.maxLive: 0`。對你來說的改變：

- **沒有遷移。** 資料庫維持原樣。
- **預覽的新設定。** **Settings → Previews**（設定 → 預覽）中的 **Maximum live previews** 設定同時可以運作的預覽數，範圍 0 到 128。在你儲存它之前，上限和以前一樣是 `config.json` 中的 `previews.maxLive`，沒有它時為 8；儲存後，以滑桿為準。`previews.maxLive: 0` 現在表示不再發布新的預覽，以前它代表 8：請移除它，或在那裡填入一個數字。見[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#manage)。
- **`relay_info` 會回覆摘要。** 從中讀取模型 id 或 effort 的 agent 和腳本，要傳入 `provider` 取得單一供應商，或傳入 `verbose: true` 像以前一樣取得每份清單。`relay_tool` 的結果是相同的 JSON，只是不帶縮排。見 [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relay-info)。
- **Grok 會傳遞更長的工具結果。** OAR 以 `GROK_MAX_MCP_OUTPUT_BYTES=65536` 啟動 Grok CLI，除非 worker 的環境設定了它或 `MAX_MCP_OUTPUT_BYTES`。見 [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#environment)。
- **沉默的 Claude 回合會自行結束。** Claude Code 10 分鐘沒有任何動靜（工具執行時為 30 分鐘）之後，回合會以一則註記失敗；Claude Code 忽略的 **Stop** 會在一分鐘後釋放對話。兩個選用變數 `OAR_TURN_STALL_MODEL_MS` 和 `OAR_TURN_STALL_TOOL_MS` 可以調整這些時間窗；見[回合卡住時](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。
- **Inbox 會保留你的篩選。** 你先前選擇的 **Mine** 或 **Agents** 會沿用到新的[篩選與摺疊](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#filters)中。
- **相依套件沒有變更。**
- **退回 0.9.31** 是安全的；見[退回 0.9.31](#downgrade-0-9-31)。

<a id="upgrade-0-9-31"></a>

### 0.9.31 <kbd>0.9.31 新增</kbd>

0.9.31 不需要你做任何事。對你來說的改變：

- **沒有遷移，也沒有設定變更。** 資料庫維持原樣，[Copilot 開關](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)會保留它的值。
- **`/compact` 會保留供應商。** 新對話會沿用舊對話的供應商、模型和 reasoning effort；當該供應商已關閉或尚未設定時，`/compact` 會被拒絕，不做任何變更。見[`/compact` 被拒絕的情況](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#refused)。
- **相依套件沒有變更。**
- **退回 0.9.30** 是安全的；見[退回 0.9.30](#downgrade-0-9-30)。

<a id="upgrade-0-9-30"></a>

### 0.9.30 <kbd>0.9.30 新增</kbd>

0.9.30 不需要你做任何事。對你來說的改變：

- **一個遷移，資料庫結構不變。** 第一次啟動時，它會為已在使用中的中繼（有對話，或有你做過的設定）把 [Copilot 開關](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)儲存為開啟。Copilot 保持開啟，什麼都不會改變。已經存在的值絕不會被覆寫。
- **全新安裝**只在第一次啟動時決定一次：已安裝 Copilot CLI 且它已執行過一次時開啟 Copilot，否則關閉。之後才安裝 CLI 不會把它開啟；請在 **Settings → Providers → Copilot**（設定 → 供應商 → Copilot）中開啟它。
- **關閉供應商不再會把對話移到其他供應商。** 尚未送出訊息的對話，在它的供應商被關閉或失去金鑰時，會保留這個供應商。見[已關閉的供應商](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switched-off)。
- **相依套件沒有變更。**
- **退回 0.9.29** 是安全的；見[退回 0.9.29](#downgrade-0-9-29)。

<a id="upgrade-0-9-29"></a>

### 0.9.29 <kbd>0.9.29 新增</kbd>

0.9.29 不需要你做任何事。對你來說的改變：

- **沒有遷移。** 資料庫維持原樣。
- **`web-push` 套件從相依套件中移除**，連同它所相依的套件，一共少了 13 個套件。中繼會自己傳送[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，使用的是它資料庫中已有的金鑰和裝置訂閱。在 git 檢出中，pull 之後執行 `npm ci` 會移除這個套件；中繼已不再載入它，所以在那之前也不會出問題。
- **封存會取消排隊中的訊息。** 封存對話時，它排隊中的訊息會跟著取消，**Unarchive** 也不會把它們帶回來。見[封存與取消封存](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#archive)。
- **退回 0.9.28** 是安全的；見[退回 0.9.28](#downgrade-0-9-28)。

<a id="upgrade-0-9-28"></a>

### 0.9.28 <kbd>0.9.28 新增</kbd>

0.9.28 移除了 Copilot 擴充功能引擎以及只有它用到的所有東西，把迴圈保護改成一項設定，會送達遲來的回覆，並在 **Check Usage**（檢查用量）中加入圖表。對你來說的改變：

- **Copilot 只在一種 worker 上執行。** Copilot、OpenAI 和 OpenAI Image 對話各自在一個無介面 worker 中執行，使用 Copilot CLI 隨附的 SDK。**Copilot engine** 下拉選單、`oar copilot`、帶有 **🖥️ Inspect tmux console**（檢視 tmux 主控台）的 Copilot 終端機檢視，以及 Copilot CLI 的斜線指令都已移除。見 [0.9.28 移除的項目](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#removed)。
- **Features 分頁已移除。** 它的開關一律開啟。見[功能](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#features)。
- **迴圈保護**和以前一樣，會在 agent 之間傳了 30 則提示、而你沒有發言時詢問你，但這個數字現在是 **Settings → Relays → Agent sessions**（設定 → 中繼 → Agent session）下的 **Loop guard**（迴圈保護），可設 10 到 500，或設 0 表示永不詢問，它的卡片也提供 **Allow for this session**。見[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard)。
- **遲來的回覆。** agent 沒有等待的回覆會自行進入它的對話，監看者也不再收到那個回合的 `turn_end`。見[遲來的回覆](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#late-replies)。

第一次啟動會做的事，以及留給你做的事：

- **一個遷移。** 0042 為遲來的回覆新增三個欄位。更新前一小時內傳送的提示仍然可以收到遲來的回覆；更早的提示則和以前一樣保有它們的 `turn_end`。和以前一樣，新版本第一次啟動時會先把資料庫複製到[備份資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **用 `oar start` 或服務來啟動中繼。** 中繼不再由 Copilot CLI、`oar copilot`、`npm run copilot:relay` 或 `node server/relay.mjs` 啟動，後者已經移除。請把執行這些方式之一的腳本、unit 檔和排程工作改為 `oar start`，或用 [`oar service install`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#service) 安裝服務。中繼本身的重新啟動（**🌄 Restart web relay**、`oar restart`）不變。在 git checkout 中，請用 `npm start` 或 `node server/server.js` 啟動中繼。
- **安裝 Copilot CLI 並執行一次。** Copilot、OpenAI 和 OpenAI Image 對話需要中繼主機上有它。沒有的話，它們會以 *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* 失敗。[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install) 中的 **Install**（安裝）兩件事都會做；要使用 Copilot 對話，你仍然需要在終端機中用 `copilot` 登入一次。
- **舊的設定會被忽略。** 設為擴充功能引擎的中繼會在 worker 上執行，並在啟動時於記錄中說明一次。仍在執行的舊引擎 Copilot CLI session 不會再收到任何回合，並會在它的對話收到下一個回合時被停止。設為關閉的功能開關、`COPILOT_REMOTE_…` 變數，或 `config.json` 中的 `features` 鍵都會被忽略，記錄中會說明一次。[`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 的 `cliPort` 鍵，以及 `restartGracefulTimeoutMs`、`restartReadyCooldownMs`、`restartShutdownTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartMaxAttempts` 和 `restartRetryBackoffMs` 鍵，都會被忽略而不發出警告；你可以刪除它們。
- **重新載入開著的頁面。** 更新前就載入的頁面，在重新載入之前，Features 分頁會顯示 *Failed to load feature flags from the relay.*，變更舊的引擎下拉選單時則會顯示 *Failed to update Copilot settings*。
- **舊的 Copilot CLI 包裝程式會被移除。** `oar copilot` 寫入的 `~/.copilot/extensions/web-relay/`，現在會讓 Copilot CLI 每次啟動都失敗。如果它是 OAR 產生的那一個，中繼第一次啟動時就會移除它。你手動編輯過的會保留；請自己刪除。
- **先前版本擱置的訊息。** 先前版本在 session 重新啟動期間擱置的訊息會維持擱置：中繼啟動時會在記錄中寫出有幾則。請在它的對話中取消這樣的訊息，然後再傳送一次。
- **迴圈保護。** 不需要做任何事：預設值和以前一樣是 30。若要變更，或設為 0 把它關閉，見[設定](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard-setting)。
- **你的腳本。** `POST /api/settings/copilot` 和 `/api/settings/features` 已經移除，`/api/status` 也不再有 `features`、`restartOrchestrator` 或 `readyBanner.pollingUrl`。呼叫已移除之重新啟動路由（`/api/restart-orchestrator…`、`POST /api/relay/recover-processing`）的腳本，請改用 `oar restart`，或帶有 `{"restart": true}` 的 `POST /api/relay/shutdown` 來重新啟動中繼。
- **退回 0.9.27** 不需要資料庫步驟；見[退回 0.9.27](#downgrade-0-9-27)。

<a id="upgrade-0-9-27"></a>

### 0.9.27 <kbd>0.9.27 新增</kbd>

0.9.27 改變了誰可以在中繼上做什麼；見[安全性](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。第一次啟動會做的事，以及留給你做的事：

- **一個遷移。** 0041 新增[瀏覽器 session](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#browser-sessions) 的資料表，其中只有它們機密的雜湊。和以前一樣，新版本第一次啟動時會先把資料庫複製到[備份資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **中繼 token 移出設定檔。** 中繼第一次啟動時，會把 `authToken` 從 `config.json`（以及 `relay-previous.json`）移到資料目錄的 `relay-secrets.json` 中，以 SHA-256 雜湊形式存放。同一個 token 仍然有效。請把它保存在你的密碼管理器中：之後沒有任何檔案會保存它，`oar url` 也不再印出它。
- **瀏覽器一次性改用 session。** 之前登入的瀏覽器，會在頁面啟動時把 cookie 中的 token 換成它自己的 session，不會出現登入框。從更新前就一直開著的分頁執行的是舊頁面：請重新載入一次。
- **橫幅建議換新 token。** agent 可以讀到 `config.json` 中的舊 token，而副本可能留在 shell 歷史記錄或備份中。請在 **Settings → Security**（設定 → 安全性）中產生新的 token；瀏覽器會保持登入，agent 也會繼續運作。請在下方所說的重新啟動之後（如果你的安裝需要的話）再做，最好等到 [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#about)（關於 OAR）不再顯示任何較舊建置版本的 worker：更新前的 session worker 在中繼[替換它](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)之前，會用舊 token 連到中繼，而新的 token 會把那個 worker 切斷。見[橫幅](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#banner)。
- **配對的中繼會自行改用金鑰**，在兩者都執行 0.9.27 後大約一分鐘內完成。執行較舊版本的配對中繼會繼續使用此中繼的 token 運作，但它的提示到達時會是 *claimed*（未驗證），它的 ask 提問和監看也會被拒絕，直到它更新並用 **Re-pair**（重新配對）重新配對為止。你產生新的 token 之後，這樣的中繼需要新的配對連結。從現在起新增的單向配對，會從另一個中繼得到一把僅接收金鑰，而不是保存它的 token。見[各自的金鑰](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#keys)。
- **你的腳本。** 從設定檔讀取 `authToken` 的腳本，請改用 `OAR_AGENT_TOKEN`（在 session 之外用 `oar agent-token`）；沒有送出 token 的腳本會得到 `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN*。用瀏覽器 cookie 呼叫 API 的腳本，還需要那個瀏覽器的證明金鑰；請改給它 `OAR_AGENT_TOKEN`。
- **用 npm 更新後要重新啟動。** 在 `npm i -g @oar-sh/oar` 之後，沒有任何東西重新啟動、而仍繼續執行的 0.9.26 或更舊版本中繼，仍會用舊的名稱尋找 agent SDK 的固定版本檔案；它們現在以 `pin.json` 和 `pin-lock.json` 隨附。在它重新啟動之前，那裡的 SDK 安裝或更新會因 `ENOENT` 而失敗。見 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks)。
- **agent 不再回答任何問題，** 只能透過 `create_session` 啟動 session、只能指定既有的群組，而且只能將重新啟動排入佇列。見 [agent 可以做什麼](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tokens)。

**依安裝類型重新啟動。** 和以前一樣，更新會在沒有回合執行時重新啟動中繼。如果中繼不是由 systemd 使用者服務啟動的，看管它的處理程序是由 0.9.26 啟動的，可能仍在命令列上帶著中繼 token，而機器上的其他程式可以讀取命令列。在你產生新的 token 之前，請把這樣的中繼再停止並啟動一次，尤其是由 `oar copilot` 或用手動 `--token` 啟動的中繼；在那之前，網頁介面中會有一則通知說明這一點。新的看管處理程序不會把 `--token` 傳下去，而一旦 `relay-secrets.json` 存在，`--token` 就會被忽略並附上警告，所以舊 token 絕不會再次生效。

| 安裝 | 更新之後 |
|---|---|
| Linux，全域安裝或 git 檢出，在 systemd 使用者服務下 | 不需要再做任何事：更新時的重新啟動會讓整個服務重新啟動，而服務的命令列上從來沒有 token |
| 以 `oar start` 啟動的全域安裝（macOS、沒有使用者服務的 Linux） | `oar stop`，然後 `oar start` |
| Termux 下的 Android | `oar stop`，然後 `oar start`。和以前一樣，更新會先建置 SQLite 綁定 |
| Windows，登入時或系統啟動時自動啟動 | `oar stop`，然後 `oar start`；或從它的自動啟動項目啟動中繼：登出 Windows 再登入（登入時），或重新啟動電腦（系統啟動時） |
| 由 `oar copilot` 啟動的中繼 | 結束 Copilot session，然後再次啟動它 |
| 以 `npm start` 執行的 git 檢出 | 如果你是用 `--token` 啟動它的，請在 `git pull` 和 `npm install` 之後照常重新啟動（Ctrl+C，然後 `npm start`） |

- **如果無法讀取 `relay-secrets.json`**（它的擁有者或權限，或有程式正開著它），中繼會以結束代碼 78 停止，並有一行指出該檔案，而且絕不會產生新的 token 覆蓋它；見[疑難排解](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#starting)。
- **退回 0.9.26** 需要先移除配對的中繼，在那裡產生新的 token，並在每個瀏覽器上重新登入；見[退回 0.9.26](#downgrade-0-9-26)。

<a id="upgrade-0-9-26"></a>

### 0.9.26 <kbd>0.9.26 新增</kbd>

- **沒有遷移。** 和以前一樣，新版本第一次啟動時會把資料庫複製到[備份資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)；沒有其他需要等待的事。
- **更新。** 在全域安裝上，**Settings → General** 中的 [**Update**](#web) 或 [`oar update`](#cli) 會安裝 0.9.26，並在沒有回合執行時重新啟動中繼；在 Termux、32 位元 ARM 和 FreeBSD 上，它會和以前一樣先建置 SQLite 繫結。在 git 檢出中：`git pull`、`npm install`，然後 **🌄 Restart web relay**；見 [git 檢出](#checkout)。
- **重新啟動中繼就夠了**，在每一種安裝上都是如此。負責啟動並看管中繼的部分和 `oar` 指令都沒有變更，所以 systemd 服務和 Windows 自動啟動不需要另外重新啟動，也不必再次執行 `oar service install`。
- **仍在 0.9.25 worker 上的 session 要等一次 worker 啟動。** worker 仍在執行舊程式碼的 session，會在兩個回合之間取得新的 worker，和 0.9.25 一樣：git 檢出之外的 Claude、Claude API、DeepSeek 或 Cursor session 在下一則訊息之前，其他 session 則在其 agent 閒置約 10 分鐘之後；見[更新後的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)。除了 Claude Cloud 和擴充功能引擎，它的 agent 會隨新的 worker 得知[公式寫法](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#formulas-agents)，Claude、Claude API 和 DeepSeek 對話也會隨之套用[新的計畫看板規則](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#hand-over-only)。
- **你的設定維持原樣。** [Appearance](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#appearance) 設定以相同的鍵保存在瀏覽器中，中繼自己的設定則保存在它的資料庫中；只有它們在 Settings 中的位置改變了。
- **較舊的回覆再次顯示時會依照新的公式規則。** 0.9.25 繪製成公式的括號內容現在是文字，兩端內側沒有空格的單行 `\[x\]` 也是文字，寫在單純圓括號中的 TeX 會照原樣顯示。見[公式](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#formulas)。
- **KaTeX 和 xterm.js 在瀏覽器中載入，** 來源是 `cdn.jsdelivr.net`，xterm.js 的腳本也會用 `unpkg.com`，而不是從中繼載入；兩者都不在 npm 套件中。連不到它們的瀏覽器會照原樣顯示公式，並以純文字顯示 [tmux 主控台](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tmux)，不論中繼主機能連到哪裡。
- **不同版本可以一起運作。** [回報規則](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#limits)由被啟動的 session 所在的中繼檢查：那個中繼需要 0.9.26，啟動它的 session 所在的中繼可以執行 0.9.25。
- **套件中沒有新的相依套件。** 退回 0.9.25 不需要資料庫步驟；見[退回 0.9.25](#downgrade-0-9-25)。

<a id="upgrade-0-9-25"></a>

### 0.9.25 <kbd>0.9.25 新增</kbd>

- **兩次遷移。** 0039 會加入[媒體庫](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#gallery)的索引：三張資料表：記錄每則訊息中圖片、影片和檔案的 `media_items`、記錄尚待建立索引訊息的 `media_index_queue`，以及記錄其版本的 `media_index_meta`；還有訊息資料表上的兩個觸發程序，會在訊息寫入或變更時把它加入該清單。0040 會加入圖片對話自己的預設值，以及排入佇列訊息的圖片選項，各佔一欄。兩者都只會新增，都不會改寫已有的列。和以前一樣，新版本第一次啟動時，會在遷移之前把資料庫複製到[備份資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **媒體庫會在背景填入。** 第一次啟動後，中繼會每次幾則地為更新前的訊息建立索引，所以大型資料庫需要一段時間。完成之前，媒體庫會顯示還剩多少：`Indexing older messages… (1250 left)`
- **圖片對話現在有每日 USD 5 的上限。** 它從第一次啟動開始，依之後圖片回合的費用計算。如果你一天產生的圖片超過這個金額，請在開始之前，在 [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai)（設定 → 供應商 → OpenAI）中提高上限或設為 0。見[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#daily-cap)。
- **失敗的圖片回合不再一再重送。** 它最多花費兩個請求，註記會說明它是否可能已被計費。見[請求失敗時](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-failures)。
- **Copilot 中不再有 Copilot 的圖片模型。** 原本使用 `gpt-image-*` 或 `dall-e-*` 模型的 Copilot 對話，會在下一則訊息時被拒絕，並提示改用 [OpenAI Image 對話](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)。
- **中繼自己的圖片路由只接受本機呼叫。** 配對中繼的 token 不能再繞過佇列直接呼叫它。配對中繼上的 agent 和以前一樣使用 `relay_tool`。
- **agent 要等它的 worker 執行 0.9.25 之後，才會看到圖片參數。** 每個 session 的 worker 在更新後會被替換一次，大約在它最後一個回合之後 10 分鐘（見[更新後的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)）；在那之前，它的 agent 的 `relay_tool` 沒有 `images` 或 `image`。配對的中繼必須執行 0.9.25 才能使用[圖片](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#images)；其他一切和以前一樣可以跨版本運作。
- **沒有新的相依套件。** 退回 0.9.24 不需要資料庫步驟；見[退回 0.9.24](#downgrade-0-9-24)。

<a id="upgrade-0-9-24"></a>

### 0.9.24 <kbd>0.9.24 新增</kbd>

- **更新後的第一次 Claude 或 Cursor 對話可能需要等待。** 新的中繼會在第一次啟動時，在背景為使用中的供應商下載一次 agent SDK：Claude 約 360–370 MB，在 macOS arm64 上為 345–350 MB，Cursor 則是 40–50 MB。最先開始的對話會顯示 `Installing the … SDK`，並在下載完成後執行。無法連到 npm registry，也無法連到其 npm 設定中所設鏡像的主機，在這個版本上無法執行 Claude、Claude API、DeepSeek 或 Cursor 對話。見 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks)。
- **仍在 0.9.23 worker 上的 session 會等待一次 worker 啟動。** worker 仍執行舊程式碼的 session，會在下一則訊息之前得到新的 worker，所以更新後的第一則訊息會等待這次啟動，而不是失敗。
- **沒有遷移。** 和以前一樣，中繼會在新版本第一次啟動之前，把資料庫複製到[備份資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **退回 0.9.23** 不需要資料庫步驟，但 npm 12 需要允許 koffi 的安裝腳本，而且在 0.9.24 上所做的模型選擇不會帶回去。見[退回 0.9.23](#downgrade-0-9-23)。

<a id="upgrade-0-9-23"></a>

### 0.9.23 <kbd>0.9.23 新增</kbd>

- **從 0.9.13 或更早的版本更新時，請先把資料從套件中複製出來。** 0.9.14 之前的中繼可能把資料庫、上傳的檔案和設定檔放在套件資料夾內，而 `npm install -g` 會刪除這個資料夾，0.9.23 也不再把它們複製出來。請把 `data/`、`uploads/` 和 `config.json` 從已安裝套件的 `server` 資料夾，也就是 `<npm root -g>/@oar-sh/oar/server`，複製到資料目錄中 `rescued-package-data` 底下的新資料夾，例如 `~/.oar/data/rescued-package-data/before-update/`，在 Windows 上則是 `%APPDATA%\oar\data\rescued-package-data\before-update\`。第一次啟動時會接手它們。從 0.9.14 或更新的版本更新時，不需要做任何事。
- **Termux、32 位元 ARM、FreeBSD：從 0.9.22 更新時需要執行一次 `oar build-native`。** 0.9.22 的 **Update** 按鈕和 `oar update` 會安裝 0.9.23，但不會建置 SQLite 綁定，所以中繼在 0.9.23 上第一次啟動時會停止：它的記錄會寫出該指令，頁面也連不到中繼。在 Termux 中執行：

  ```sh
  pkg install python clang make
  oar build-native
  oar start
  ```

  在 32 位元 ARM 和 FreeBSD 上，請改用系統的套件安裝 Python 3、make 和 C++ 編譯器。之後的更新會在中繼重新啟動之前自行建置綁定。見 [Termux、32 位元 ARM、FreeBSD](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#build-native)。
- **Linux 需要 glibc 2.34 或更新版本**，例如 Debian 12、Ubuntu 22.04 或 RHEL 9。better-sqlite3 13 為 x64 和 arm64 上的 Linux 附帶的 SQLite 綁定需要它，而用 `oar build-native` 建置的綁定在那裡不會被使用。在較舊的系統上，更新到 0.9.23 的中繼會在第一次啟動時停止並維持停止，同時提示你更新作業系統。在系統更新之前請繼續使用 0.9.22；要退回，請見[退回 0.9.22](#downgrade)。
- **沒有遷移。** 退回 0.9.22 不需要任何資料庫步驟。

<a id="upgrade-0-9-22"></a>

### 0.9.22 <kbd>0.9.22 新增</kbd>

- **兩個小型遷移。** 0037 會為每個提問加上提出它的回合，用於[提問回合中的那一行](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notebook-line)。0038 會為[串流檢視](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stream-view)加上一個回合的思考和工具行的序號，並在它的兩個資料表上各加一個索引。兩者都不會改寫已有的資料列，所以先前的提問會以一行顯示在所屬對話的最後，先前的回合則維持分組版面。和以前一樣，新版本第一次啟動時，會在遷移之前把資料庫複製到[備份資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。
- **更新後，每個 session worker 都會被替換一次**，和 0.9.21 一樣：在它的 session 閒置、且 agent 的程式已結束之後，通常是在最後一個回合之後約 10 分鐘。見[更新後的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)。Claude 的 session 要等它的 worker 執行 0.9.22 後，才會顯示 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#safety-check)（安全檢查）。你不需要做任何事。
- **不同版本可以一起運作。** 0.9.22 中繼上的 0.9.21 worker 會維持每 10 秒一次的心跳，0.9.21 中繼上的 0.9.22 worker 則每 10 秒送出一次心跳；見[閒置的中繼](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#idle-relay)。兩個版本的配對中繼也能繼續互相搭配運作。
- **沒有新的相依套件。** 退回 0.9.21 不需要任何資料庫步驟：它不會動新的欄和索引。

<a id="upgrade-0-9-21"></a>

### 0.9.21 <kbd>0.9.21 新增</kbd>

- **更新後，每個 session worker 都會被替換一次。** 0.9.20 的 worker 不會說明建置版本，所以中繼會把它們算作較舊的建置版本，並在各自的 session 閒置後替換，通常是在最後一個回合之後約 10 分鐘。在那之前，[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#about)（關於 OAR）會顯示 *M on an older build*（M 個為較舊的建置版本）。你不需要做任何事；每次替換會讓該 session 的下一則訊息多一次冷啟動。見[更新後的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#recycle)。
- **沒有遷移，也沒有新的相依套件。** 退回 0.9.20 不需要任何資料庫步驟。

<a id="upgrade-0-9-20"></a>

### 0.9.20 <kbd>0.9.20 新增</kbd>

- **在 systemd 服務下，更新後請執行 `oar service install`**，在 git 檢出中則是 `node bin/oar.js service install`，以取得新的 unit。手動建立的 unit 會被回報並保留；`oar service install --replace` 會以 OAR 的 unit 取代它，並保留一份副本 `oar.service.bak`。`oar.service.d/` 中的 drop-in 會保留並繼續生效。見[非 OAR 寫入的 unit](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#linux-hand-made)。
- **只在檢出中執行的手動建立 unit，不算是該檢出的服務。** 帶有 `WorkingDirectory=<checkout>`、而其 `ExecStart` 沒有寫出 `<checkout>/server/server.js` 的 unit，例如 `npm start` 或相對路徑 `server/server.js`，會被當作手動建立的 unit 保留：`node bin/oar.js start` 和 `restart` 會拒絕執行，`status` 會說明它不屬於這個檢出。執行 `node bin/oar.js service install --replace`，以 OAR 的 unit 取代它。
- **接著，在閒置的時候執行一次 `oar restart --now`。** 0.9.19 的監督程序會一直執行，直到 systemd 重新啟動服務。這次重新啟動會結束執行中的回合，但只有這一次；之後的重新啟動都會等待回合。在它之前啟動的 session worker 可能會在這時停止，只會發生一次；在它之後啟動的 worker 會在各自獨立的 scope 中執行，並繼續執行。
- **0.9.20 第一次啟動時會備份資料庫。** 在 `oar update` 或 `git pull` 之後，副本的名稱會帶有執行中的版本，並寫著 `pre-update-from-unknown`，例如 `oar-0.9.20-20261103-091500-pre-update-from-unknown.db`，但它存放的是前一個版本的資料：較早的版本不會記錄是哪個版本在這些資料上執行。使用 **Update** 按鈕更新後，名稱會帶有前一個版本。做副本需要足夠再放一份資料庫的可用空間。如果磁碟剩下的可用空間會太少，或備份資料夾中有 `DO_NOT_TOUCH` 檔案，就會略過備份並顯示警告，啟動照常進行；`oar doctor` 會顯示結果。見[備份](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#backup)。你先前手動做的備份（`copilot-pre-*`、`main-*`、`oar-pre-*`）會留在原處，絕不會被計入或刪除。
- **新的資料庫名稱不需要你做任何事。** 在 `copilot.db` 上執行的中繼會繼續在它上面執行；只有新安裝的資料庫才是 `oar.db`。若要把它改成新名稱，請在中繼停止時手動進行：
  1. 先做備份：`oar backup --reason pre-rename`。
  2. 完全停止中繼：執行 `oar stop`，並停止 systemd 服務或自動啟動，讓任何東西都不會再次啟動它。
  3. 確認沒有任何程式佔用這些檔案。在 Linux 上：`fuser copilot.db*`。在 Windows 上，關閉資料庫瀏覽器和檔案總管的預覽。
  4. 確認那裡還沒有 `oar.db-wal` 或 `oar.db-shm`；如果有，把它移到你自己的資料夾中。
  5. 把 `copilot.db` 重新命名為 `oar.db`；如果有 `copilot.db-wal` 和 `copilot.db-shm`，也分別重新命名為 `oar.db-wal` 和 `oar.db-shm`。
  6. 再次啟動中繼。之後 `oar doctor` 會顯示 `oar.db`。你自己以路徑開啟 `copilot.db` 的腳本，需要先改用新名稱。
- **在 `copilot.db` 上退回 0.9.19 不需要任何步驟。** 遷移 0035 和 0036 只新增一個欄位、兩個資料表和一個索引。0.9.19 會照原樣開啟資料庫並忽略它們，所以 session 的僅限計畫鎖定在 0.9.19 上不會生效，而到目前為止保存的 token 計數會在下一次以 0.9.20 啟動時再次出現。在 0.9.19 上執行的回合不會記錄 token。
- **在 `oar.db` 上退回 0.9.20 之前的版本**，也就是新的 0.9.20 安裝或手動重新命名過的安裝：完全停止中繼，確認那裡還沒有 `copilot.db-wal` 或 `copilot.db-shm`，把 `oar.db`、`oar.db-wal` 和 `oar.db-shm` 中存在的檔案重新命名為 `copilot.db`、`copilot.db-wal` 和 `copilot.db-shm`，然後啟動較早的版本。如果略過這些步驟，較早的版本會以新的空白 `copilot.db` 啟動。回到 0.9.20 時，如果那個資料庫上沒有做過任何事，它會被移到一旁；如果有，啟動會因為兩個名稱並存而停止，結束代碼 78；見[兩個資料庫檔案](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#two-databases)。
- **退回較早的版本後再次升級時，請在升級之前執行 `oar backup`。** 0.9.20 之前的版本不會記錄它們曾經執行，所以第二次升級看不到版本變更，也不會做副本。
- **若要還原備份**，見[還原資料庫備份](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#restore-backup)。
- Node.js 22.13 或更新版本仍然足夠。

<a id="upgrade-0-9-19"></a>

### 0.9.19 <kbd>0.9.19 新增</kbd>

- **沒有遷移。** 退回 0.9.18 不需要任何步驟：0.9.18 會忽略 `heapLimitMb`，`diagnostics` 資料夾維持原樣。
- **中繼現在有[堆積上限](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#out-of-memory)**，接近上限時會把堆積快照寫入資料目錄中的 `diagnostics`。快照中包含存取 token 和 API 金鑰：絕不要原樣分享。
- **更新後請把 `oar` 停止並重新啟動一次。** 啟動並看管中繼的處理程序會保留它啟動時的程式碼：更新帶來的重新啟動、從網頁介面重新啟動，或在沒有 systemd 服務時執行 `oar restart`，都只會重新啟動它裡面的中繼。在這個處理程序以 0.9.19 啟動之前，中繼執行時沒有堆積上限、`heapLimitMb` 和堆積快照，記憶體耗盡的中繼也仍會一直停著。在 Linux 的 systemd 服務下，執行 `oar restart`；否則先執行 `oar stop`，再執行 `oar start`。由 `oar copilot` 啟動的中繼，請結束那個 session 並重新啟動。
- **在 0.9.19 之前啟動的 agent session 會保留它們的供應商清單。** 它們的 worker 在更新期間繼續執行，使用啟動時的 `relay_tool`。這份清單與 0.9.19 的相同，所以現在沒有任何變化；之後的更新新增的供應商不在其中，直到 session 的 worker 重新啟動，例如在 `⋯` 選單中使用 **☠️ Kill session** 之後。
- Node.js 22.13 或更新版本仍然足夠。

<a id="upgrade-0-9-18"></a>

### 0.9.18 <kbd>0.9.18 新增</kbd>

- **遷移 0031 到 0034** 會在第一次啟動時自行執行：0031 為每則排入佇列的訊息標上它的供應商，0032 加入[計費切換](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch-billing)的欄位，0033 和 0034 加入 [Claude API 用量卡片](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#usage-card)的資料表。較舊的版本會忽略新的欄位和資料表。0031 放在佇列資料表上的兩個觸發程序會繼續在那裡為新欄位填值，這不會造成任何問題。
- **agent 工具現在叫做 `relay_tool`。** 如果你自己的指示、權限規則或 hook 提到 `remote_relay` 或 `mcp__relay__remote_relay`，請改成 `relay_tool` 或 `mcp__relay__relay_tool`。見[名稱](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#name)。
- **回到 0.9.17 之前，請把使用 Claude API 金鑰的 Claude 對話切回 Subscription（訂閱）。** 0.9.17 不認識 Claude API：它會把不認識的供應商的對話綁定到 Copilot，所以留在金鑰上的對話在那裡會以 Copilot 對話執行。這也包括在訂閱上開始、之後才切換到金鑰的對話。
- **回到 0.9.17 會讓 DeepSeek 對話中的 hook 重新開啟。** 它們會再次執行其設定資料夾中的 hook 和狀態列；見[資料夾設定無法改變 DeepSeek 流量的去向](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#settings-pin)。
- Node.js 22.13 或更新版本仍然足夠。

<a id="upgrade-0-9-17"></a>

### 0.9.17 <kbd>0.9.17 新增</kbd>

- **遷移 0024 到 0030** 加入 [DeepSeek 用量卡片](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#usage-card)的資料表：依模型和依日的花費、它據以計算的餘額，以及在 0030 中加入的[匯入的用量匯出檔](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#import-usage-export)的數字。它們會在第一次啟動時自行執行，在從不使用 DeepSeek 的中繼上也一樣，而且不會動到較舊版本使用的任何資料表。較舊的版本會忽略它們。
- **中繼環境中的 Claude 登入 token（`CLAUDE_CODE_OAUTH_TOKEN`）只會傳到 Claude 和 Claude Cloud 的 worker。** Copilot、OpenAI、Cursor、Grok 和 DeepSeek 的 worker 啟動時不帶它，不論有沒有 tmux。見[哪些變數會傳到 agent 的 worker](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#workers)。
- **中繼環境中的 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN` 不會傳到任何 worker。** 原本以這類金鑰執行的 Claude 對話，現在會以主機的 Claude 登入執行。如果主機沒有登入，請用 **Settings → Providers → Claude**（設定 → 供應商 → Claude）下的 [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relogin)（重新登入）登入。見[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#claude)。
- **從 Claude Code session 內部啟動的中繼，不再把該 session 交給它的 worker。** 它的變數對每個 worker 都會被捨棄，在仍帶有這些變數的 tmux 伺服器下也一樣。你自己的 `CLAUDE_CODE_*` 設定會保留。見[哪些變數會傳到 agent 的 worker](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#workers)。
- **加入你手動排序的群組的 session，會排在該群組的最前面**，不再排在最後。見 [Session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#order)。
- Node.js 22.13 或更新版本仍然足夠，也不需要變更任何設定或 `config.json` key。

<a id="upgrade-0-9-16"></a>

### 0.9.16 <kbd>0.9.16 新增</kbd>

- **三個資料庫遷移**會在第一次啟動時自行執行：0019 用於[訂閱選項](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#subscribe-options)以及監看者自己的提示；0020 用於開關 [**Agents in this conversation may start sessions**](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#may-create)（允許此對話中的 agent 啟動 session）；0021 用於記錄哪些 [session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents)是 agent 建立的，以及你的哪些群組被 agent 清空。它們只加入欄位和一個資料表。回到較舊的版本不需要變更資料：它會忽略它們、維持單層規則，並和以前一樣在啟動時移除空的群組。
- **遷移 0022** 加入[排程提示](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的資料表，包含每個排程的訊息來自哪裡（`origin_json`，含其跳數），以及某次觸發何時被暫緩等你處理（`held_since`）。它會在第一次啟動時，與 0019 到 0021 一起自行執行。
- **遷移 0023** 加入[不會卡住的提問](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的資料表（`relay_asks`）。它同樣會在第一次啟動時自行執行。回到較舊的版本會忽略它。
- **接收 `question_asked` 的訂閱**從現在起也會收到 `question_answered`，也就是你對提問的回答。
- **迴圈保護只把你自己的訊息算作你的訊息。** 0.9.16 之前，中繼事件、用量上限的後續訊息或重新啟動後的註記，都會重設 agent 在詢問你之前可以傳給其他 agent 的提示數，所以互相監看的兩個 agent 可以在沒有你的情況下一直進行下去。現在只有你寫的訊息會重設它，陷入這種迴圈的 agent 會更早詢問你。見[規則](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rules)。
- **agent 傳入動作不接受的參數時**：`create_session` 和 `update_session` 現在會拒絕該呼叫，不做任何變更；其他動作仍會執行，並在 `ignored` 中列出這些參數。見[動作](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#actions)。
- **等待自己提示的回覆的監看者**，不再同時以事件的形式收到該回合的 `turn_end`。
- Node.js 22.13 或更新版本仍然足夠，也不需要變更任何設定或 `config.json` key。

<a id="upgrade-0-9-15"></a>

### 0.9.15

- **從 0.9.14 升級、且在 Windows 上有手動建立的自動啟動任務時**：在 0.9.14 中切換到開機模式，可能會在沒有留下副本的情況下，刪除同名的現有任務（`oar-relay`，或改名之前的那個）。0.9.15 會保留這樣的任務並要求 `--replace`，它會先儲存一份副本。如果你的任務已經不見了，OAR 也沒有它的副本。
- **切換自動啟動不再取代任何不是 OAR 建立的東西。** 手動編輯過的開機任務或啟動器、別人建立的任務、改名之前的開機任務，以及手動建立的「啟動」資料夾項目，現在都會擋下切換，在網頁介面和 `oar autostart` 中都一樣，而 0.9.14 會取代它們。`oar autostart <mode> --replace` 會取代它們，並各保留一份副本。見[非 OAR 建立的項目](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows-hand-made)。
- **新指令**：`oar autostart` 和 `oar uninstall`，而且 `oar setup` 在 Windows 上會詢問自動啟動模式。見 [oar 指令](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#autostart)。
- **套件變小了**：開發者 README，也就是含 HTTP API 的 `server/README.md` 和網頁中繼擴充功能的 README，不再包含在套件中。它們在 [GitHub 上的儲存庫](https://github.com/oar-sh/oar)中。
- Node.js 22.13 或更新版本仍然足夠，也不需要變更任何設定或 `config.json` key。

<a id="upgrade-0-9-14"></a>

### 0.9.14

> [!WARNING]
> **Windows 自動啟動，或由單純的 gh copilot 啟動的中繼：請先儲存你的資料**
>
> 0.9.14 之前，由 Windows 自動啟動所啟動的中繼，或在 `oar copilot` 安裝其擴充功能之後由單純的 `gh copilot` 所啟動的中繼，使用的是*已安裝套件內*的資料庫和上傳的檔案，而 `npm install -g` 會把它們連同舊版本一起刪除。只用 `oar start`、`oar restart` 或 Linux 服務啟動過的中繼，本來就使用 OAR 資料目錄，不需要下列任何步驟。

0.9.14 會在安裝時先把這些資料複製到 OAR 資料目錄（`%APPDATA%\oar\data`、`~/.oar/data`）中的 `rescued-package-data/<time>/`，中繼會在下次啟動時接手這份副本。npm 10 和 11 會執行這次複製（11.21 會附帶警告），如果複製失敗，它們會把舊版本連同其資料放回去。npm 12 會略過它，除非允許了 `@oar-sh/oar`：這時安裝會成功，舊資料卻不見了。使用 `strict-allow-scripts` 時，npm 11 和 12 會拒絕安裝，不做任何變更。`.npmrc` 中的 `allow-scripts` 項目對 0.9.13 的 **Update** 按鈕或 `oar update` 沒有幫助，因為它們自己的 `--allow-scripts` 會取代它。為了安全起見，請手動進行這次更新：

1. 關閉每個 `gh copilot` session（它的擴充功能會再次啟動中繼），然後執行 `oar stop`，並等到 `oar status` 顯示它沒有在執行。如果 0.9.13 的 `oar stop` 停不了由開機啟動器啟動的中繼，請在安裝之前結束中繼：在工作管理員中結束中繼的處理程序（執行 OAR 的 node.exe）。
2. 執行 `npm root -g`，開啟 `<that folder>/@oar-sh/oar/server`（通常是 `%APPDATA%\npm\node_modules\@oar-sh\oar\server`）。把 `data` 和 `uploads` **兩個**資料夾連同其中的每個檔案，複製到安全的地方。
3. 在允許 npm 安裝腳本的情況下更新：`npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`。絕不要用 `--ignore-scripts` 更新：它會略過複製和原生模組（better-sqlite3、koffi），中繼之後就無法啟動。
4. 啟動中繼之前，把兩個資料夾都複製回同一個 `server` 資料夾。
5. 執行 `oar start`。在 OAR `logs` 資料夾的 `relay-console.log` 中尋找 `[data] Brought over the database …`：你的對話應該回來了。原本已在 OAR 資料目錄中的資料庫，會保存在 OAR 資料夾（`%APPDATA%\oar`、`~/.oar`）中的 `backups/<time>/`。被帶過來的資料夾會把它的資料庫保留為 `copilot.db.adopted-<time>`；其他被檢查過的資料夾則把它們的資料庫保留為 `copilot.db.older-<time>`。不會刪除任何東西。
6. 如果中繼停止並顯示 `[data] Not starting: each database has changes newer than the other's`，表示兩者都保有工作。這行文字會列出兩個資料夾；其中一個可能位於 `rescued-package-data/<time>/data` 下。挑選要保留的那一個，把另一個的 `copilot.db`、`copilot.db-wal` 和 `copilot.db-shm` 移到你自己的資料夾（不要刪除它們），然後再次執行 `oar start`。
7. 如果你已經在沒有儲存的情況下更新，而且什麼都沒有被複製，OAR 無法從套件中救回資料庫。

0.9.14 中還有：

- **無法在其資料上執行的中繼會以結束代碼 78 停止**：當另一個中繼持有它的鎖定、兩個資料庫都保有較新的工作，或無法建立它的資料或上傳資料夾時。結束前的那一行會說明是哪一種情況以及該怎麼做。由 0.9.14 的 `oar service install` 寫入的 systemd unit 不會重新啟動它；請再次執行 `oar service install` 以取得這個 unit。見[每個資料目錄一個中繼](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#lock)。
- **大型資料庫需要好幾分鐘才能帶過來。** 中繼會記錄它的大小、至少每分鐘一次的進度，以及每個步驟花費的時間，`oar start` 也會在這段期間說明它仍在帶過來。不要啟動第二個中繼。
- **Windows 自動啟動**現在最多等待 5 分鐘，讓 `%TEMP%` 和資料磁碟機就緒，而更新後的第一次啟動會把產生的項目或啟動器更新到最新。見[自動啟動](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows-data)。
- **Cursor agent 存放區**移到資料目錄中的 `cursor-agents`，而**上傳的檔案跟隨 `dataDir`**；較早版本留在 `server/uploads` 或狀態資料夾的 `uploads/` 中的上傳檔案，仍會在原處讀取。見[檔案與資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#outside)。
- Node.js 22.13 或更新版本仍然足夠。

<a id="upgrade-0-9-13"></a>

### 0.9.13

- **遷移 0018** 加入在中繼重新啟動之間保留任務主控台的資料表，並在第一次啟動時自行執行。更新前的中繼只存放在記憶體中的已完成列，會在重新啟動到新版本時遺失；這是最後一次。Node.js 22.13 或更新版本仍然足夠。
- **新設定**位於 **Settings → General**：**Ask after a queued relay restart has waited**（預設 30 分鐘），以及預設關閉的 **After a relay restart, tell interrupted sessions to carry on**（中繼重新啟動後，讓中斷的 session 繼續）。新的通知 **Queued relay restart waited its maximum time**（排入佇列的中繼重新啟動已等待最長時間）預設為開啟。見 [Settings（設定）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)和[等待很久時](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#max-wait)。
- **監看的 agent**：沒有指定事件的訂閱，現在會排除順利結束的 shell 指令；結束的 subagent 和失敗仍會喚醒它。有指定事件的訂閱則保留它們。指定 `task_finished` 即可收到每個任務的結束。見[預設事件](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#default-events)。
- **不指定模型就把訊息張貼到現有對話的腳本**，現在會取得該對話自己的模型、effort 和模式，而不是中繼的第一個模型；當該模型已離開目錄時，則會得到代碼為 `CONVERSATION_MODEL_UNAVAILABLE` 的 `409`。見[模型與推理](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents)。
- **向 `relay_tool` 傳入模型的 agent** 必須使用目標列出的 id；不認得的 id 現在會被拒絕，並回傳 `REMOTE_RELAY_UNKNOWN_MODEL`。見[接受哪些模型](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#models)。

<a id="upgrade-0-9-12"></a>

### 0.9.12

- **遷移 0017** 為長對話的歷史記錄加入兩個索引，並在第一次啟動時自行執行。Node.js 22.13 或更新版本仍然足夠，也不需要變更任何設定或 `config.json` key。
- **兩個新設定**位於 **Settings → General**：**Mark a background task as quiet after**（背景任務多久無輸出後標記為靜默），適用於中繼，預設 10 分鐘；以及 **Messages kept per conversation for switching back**（每個對話保留的訊息數，用於切回），適用於各個瀏覽器，預設 200。見 [Settings（設定）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#general)。
- **Claude 背景指令**預設可以執行 2 小時，Claude 要求時最多 8 小時：**Settings → Providers → Claude → Claude background command limit**（設定 → 供應商 → Claude → Claude 背景指令上限）。OAR 現在會為它的 Claude session 設定 `BASH_DEFAULT_TIMEOUT_MS`、`BASH_MAX_TIMEOUT_MS` 和 `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`，所以中繼環境中這些變數的值不再適用。見[背景指令上限](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#background-limit)。
- **你更新時正在執行的 session** 會保留它們的 agent，直到 agent 再次啟動，在那之前指令的主控台中也不會顯示輸出。見[原本在執行的 session](#sessions)。

<a id="upgrade-0-9-11"></a>

### 0.9.11

- **在另一台機器上的反向 proxy 後面時，請設定 `trustProxy` 和 `allowedOrigins`。** 0.9.11 是第一個會檢查即時連線來源的版本，而且只有在 proxy 受信任時，才會從 `X-Forwarded-*` 標頭讀取用戶端位址、主機和協定。中繼自己機器上的 proxy 或 tunnel 本來就受信任。對於另一台機器上的 proxy，或會改寫 `Host` 標頭的 proxy，請把這兩個 key 加到 `config.json` 並重新啟動中繼。沒有它們時，頁面可以載入，但收不到即時更新，而且每個用戶端都共用 proxy 的位址以及它的登入鎖定。見[位於另一台機器上的 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#other-host)。
- **同一個位址在一分鐘內出現十次錯誤的 token，會得到 `429`**，直到那一分鐘結束。來自中繼自己機器、且沒有經過任何轉送的請求絕不會被計算。見[登入的防護](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#protections)。
- **`?token=` 只在頁面位址上有效。** 用 `?token=` 擷取 API、檔案或資源位址的腳本，必須改為傳送 `Authorization: Bearer <token>`，或使用 cookie；Socket.IO 用戶端則以 `auth.token` 傳遞它。見[出示 token 的方式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#present)。
- **Restart web relay、取消排入佇列的重新啟動，以及 Empty queue（清空佇列），都只需要 token**，從任何已登入的裝置都可以。session-worker socket 和圖片操作的執行，只回應來自中繼機器、且沒有經過任何 tunnel 或 proxy 轉送的請求。見[只有中繼所在機器能使用的端點](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#localhost-only)。
- **四個資料庫遷移**（預覽、session 群組、群組中的位置、分享存取紀錄）會在第一次啟動時自行執行。Node.js 22.13 或更新版本仍然足夠。
- **相依套件已固定版本。** OAR 直接使用的套件，包括 Claude、Copilot 和 Cursor 的 SDK，會以該版本測試時的確切版本安裝；較新的版本會隨 OAR 更新一起到來。

<a id="changelog"></a>

## 變更內容

變更記錄在 [oar.sh](https://oar.sh/zh-tw/#changelog) 上，也在儲存庫中的 `CHANGELOG.md`。每個版本在 GitHub 上也有版本說明，**Settings → General** 中的 **release notes** 連結會開啟它。更新需要你執行的步驟（如果有的話）列在該版本項目中的 *Upgrade notes*（升級說明）下。

<a id="troubleshooting"></a>

## 無法正常運作時

| 你會看到什麼 | 該怎麼做 |
|---|---|
| 檢查什麼都沒找到 | 按下 **Check for updates**，並閱讀旁邊的那行文字。`Update check failed — the update server could not be reached` 表示中繼主機在 5 秒內沒有收到 oar.sh 的回應；請檢查它的網路和 proxy。按下之後仍顯示 `Never checked.`，也是同樣的意思 |
| 開關和按鈕都已停用 | 中繼設定了 `OAR_NO_UPDATE_CHECK=1`。取消設定後重新啟動中繼，或使用 `oar update --to <version>` |
| `oar update` 顯示 `Could not fetch <url>.` | 終端機無法連到 manifest，或 `OAR_UPDATE_MANIFEST_URL` 有誤。試試 `oar update --to <version>` |
| 更新因權限錯誤（`EACCES`）而失敗 | npm 無法寫入套件所在的資料夾。不要使用 `sudo`。在 macOS 或 Linux 上執行安裝程式，或給你的使用者一個它自己擁有的全域 npm 資料夾；見[安裝](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#npm) |
| 更新執行了，但中繼沒有回來 | 重新啟動會等待執行中的回合；請找到橫幅，然後等待或取消它。如果中繼已停止，請用 `oar start` 啟動它，並閱讀中繼[記錄資料夾](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#logs)中的記錄 |
| 更新後版本沒有改變 | `Update to <version> did not apply.` 這行文字以及它下方的記錄會說明原因。從終端機執行 `oar update` 或 `oar update --to <version>`，並查看 npm 的輸出 |
| 在你想離開的 beta 上，`oar update` 顯示 `Already up to date` | 使用 `oar update --to <stable version>` |
| `Update failed: @oar-sh/oar@<version> is installed, but its SQLite binding did not build …` | <kbd>0.9.23 新增</kbd> Termux、32 位元 ARM 或 FreeBSD：缺少建置工具，或建置出錯。中繼會繼續執行。請安裝 Python 3、make 和 C++ 編譯器，在 Termux 上執行 `pkg install python clang make`，接著執行 `oar build-native`，再重新啟動中繼 |
| <kbd>0.9.33 新增</kbd> `Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (…)`，或 `oar update` 的 `Not updated to <version>: its SQLite binding could not be built here (…).` | Termux、32 位元 ARM 或 FreeBSD：缺少建置工具。什麼都沒有安裝，中繼繼續執行。安裝訊息中指出的東西（node-gyp 用 `npm install -g --ignore-scripts node-gyp`；Python 3、make 和 C++ 編譯器，在 Termux 上用 `pkg install python clang make`），然後再次更新 |
| <kbd>0.9.33 新增</kbd> `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (…)`，或 `oar update` 的 `Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.` | 新版本的綁定建置失敗，且它的 better-sqlite3 與正在執行的不同，所以重新安裝了執行中的版本及其綁定；中繼繼續執行。建置輸出在 **Update log** 中。修好它指出的問題，然後再次更新 |
| **Update** 不見了 | 中繼從 git 檢出執行、這個更新已被關閉，或者還不知道有較新的版本。請先按下 **Check for updates** |
| 更新之後，Claude 或 Cursor 對話顯示 `Installing the … SDK` | <kbd>0.9.24 新增</kbd> 中繼會下載一次新版本的 agent SDK。下載完成後訊息就會執行。請見疑難排解中的 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks) |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/updates/">oar.sh/zh-tw/docs/updates/</a> 的副本。在此處所做的變更會被覆寫。</sub>
