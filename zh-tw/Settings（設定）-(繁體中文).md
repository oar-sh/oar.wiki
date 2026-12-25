<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Settings) · [Deutsch](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

**Settings**（設定）是一個對話框，你在這裡啟用供應商、設定中繼運作時的各項上限、配對中繼，並選擇裝置如何通知你。本頁是查詢用的表格：每個控制項一列。各功能如何運作，請見每一列連結的頁面。

<a id="opening"></a>

## 開啟方式

開啟對話標題列中的 `︙` 選單，選擇 **⚙️ Settings**。不需要先開啟對話。全新安裝時，空白畫面上有一個 **Open Settings**（開啟設定）按鈕；還沒有任何供應商就緒時，**New Chat**（新對話）會顯示 **Open Settings → Providers**（開啟設定 → 供應商），讓你在第一次對話之前就能啟用供應商。

對話框有十一個分頁，依序為：**General**（一般）、**Appearance**（外觀） <kbd>0.9.26 新增</kbd>、**Providers**（供應商）、**Tools**（工具） <kbd>0.9.46 新增</kbd>、**Relays**（中繼）、**Security**（安全性） <kbd>0.9.27 新增</kbd>、**Browser link**（瀏覽器連結） <kbd>0.9.39 新增</kbd>、**Previews**（預覽）、**Sharing**（分享） <kbd>0.9.11 新增</kbd>、**Notifications**（通知）和 **Bots**（機器人） <kbd>0.9.42 新增</kbd>。<kbd>0.9.42 新增</kbd> 分頁列在任何視窗寬度下都可以橫向捲動，邊緣帶有淡出效果，因此在窄視窗中或較大字級下，最後一個分頁不再被截斷。0.9.28 之前還有第九個：[**Features**](#features)（功能）。它會在你上次使用的分頁上重新開啟，**Providers** 則會停在你上次使用的子分頁。兩者都由瀏覽器記住。分享對話的唯讀檢視沒有 Settings。

<kbd>0.9.26 新增</kbd> 網頁介面的外觀有了自己的分頁 [Appearance](#appearance)，中繼的名稱和它的兩個重新啟動設定則位於 [Relays](#relays) 的最上方。0.9.26 之前，它們全都在 **General** 上。每個設定都保留了原本的值和預設值。

<a id="stored"></a>

## 設定存放在哪裡

| 存放位置 | 意義 |
|---|---|
| **中繼** | 儲存在中繼的資料庫中。適用於連到此中繼的每個瀏覽器。 |
| **此瀏覽器** | 儲存在你使用的瀏覽器中。其他瀏覽器或裝置各自保留自己的值。 |
| **中繼，依裝置** | 儲存在中繼上，但每個訂閱了通知的裝置各自分開存放。 |

只有八個控制項存放在瀏覽器中：**Theme**（主題）、**Text scaling**（文字縮放）、<kbd>0.9.22 新增</kbd> **Expand thoughts while an agent works**（agent 工作時展開思考）、**Tool lines shown while an agent works**（agent 工作時顯示的工具行數）、**Stream view: thoughts, tool calls and the reply in order**（串流檢視：依序顯示思考、工具呼叫和回覆）、**Show Suspend host action**（顯示「讓主機休眠」動作）、**Jump to the end when I send a message**（傳送訊息時跳到最後）和 **Messages kept per conversation for switching back**（每個對話保留的訊息數，用於切回）。前六個組成 [Appearance](#appearance) 分頁，後兩個在 **General** 上。其他全部都是中繼設定。

<a id="saving"></a>

## 變更如何儲存

- **General**、**Appearance**、**Relays**、**Sharing** 和 **Notifications** 上的開關、滑桿、下拉選單和選項，在你變更的當下就會儲存。一則簡短通知或控制項下方的一行文字會確認已儲存。
- 文字欄位會在你離開欄位時儲存：**General** 上的 **Default CWD for new sessions**（新 session 的預設工作資料夾），以及 **Relays** 上的 **Relay name**（中繼名稱）和 **Public address**（公開位址）。
- 在 **Providers** 的子分頁上，文字欄位和下拉選單需要按該子分頁自己的 **Save …**（儲存 …）按鈕。那裡的啟用開關則會立即儲存。

<a id="general"></a>

## General（一般）

<kbd>0.9.22 新增</kbd> 這個分頁分成幾個有標題的區段：**Reading**（閱讀）、**Turns and tasks**（回合與任務）、<kbd>0.9.24 新增</kbd> **Models**（模型）、<kbd>0.9.26 新增</kbd> **This computer**（這台電腦）和 **Updates**（更新）。大多數列都會說明它存放在哪裡：中繼設定的說明行以「A setting of this relay.」（此中繼的設定。）結尾，瀏覽器設定的說明行則以「Saved in this browser.」（儲存在此瀏覽器中。）結尾。

<kbd>0.9.26 新增</kbd> **Appearance** 區段成了獨立的分頁 [Appearance](#appearance)。**Relay name**、**After a relay restart, tell interrupted sessions to carry on**（中繼重新啟動後，讓中斷的 session 繼續）和 **Ask after a queued relay restart has waited**（排入佇列的中繼重新啟動等待多久後詢問）移到了 [Relays](#relays)，**This relay**（此中繼）區段留下的部分則改以 **This computer** 為標題。

<a id="general-reading"></a>

### Reading（閱讀）

| 控制項 | 種類、存放位置 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Jump to the end when I send a message** | 開關，此瀏覽器 | On | | <kbd>0.9.11 新增</kbd> 傳送訊息會帶你到對話的最後。關閉時，你會停留在正在閱讀的位置。你在上方閱讀時，對話紀錄絕不會自行移動；見[捲動](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#scrolling)。 |
| **Messages kept per conversation for switching back** | 滑桿，此瀏覽器 | 200 則訊息 | 100 到 1,000，每級 100，最後是 *No limit* | <kbd>0.9.12 新增</kbd> 最近八個對話各自在你閱讀的位置周圍保留多少則已載入的訊息，讓你[切回](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#position)時回到原處，並保有你先前載入的較早訊息。*No limit* 會全部保留，代價是頁面的記憶體。 |

<a id="general-turns"></a>

### Turns and tasks（回合與任務）

| 控制項 | 種類、存放位置 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Max turn duration**（回合最長時間） | 滑桿，中繼 | 60 分鐘 | 0 到 600 分鐘，每級 5；0 顯示 *No limit* | 一個回合在中繼把它放回佇列之前最多可以執行多久。見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。 |
| **Background task timeout**（背景任務逾時） | 滑桿，中繼 | 4 小時 | 0 到 600 分鐘，每級 5；0 顯示 *No limit* | 回覆之後，單靠[背景工作](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#timeout)可以讓 session 維持多久。之後任務會被停止。見[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stuck)。 |
| **Mark a background task as quiet after**（背景任務多久無輸出後標記為靜默） | 滑桿，中繼 | 10 分鐘 | 1 到 120 分鐘，每級 1 | <kbd>0.9.12 新增</kbd> 執行中的 shell 指令或 monitor 在這段時間內沒有寫出任何東西，它的列和主控台上就會出現琥珀色的 `no output for N min`。見[靜默任務](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#quiet)。 |
| **Stop idle session workers after**（閒置多久後停止 session worker） | 滑桿，中繼 | Never（永不） | 1 到 24 小時，每級 1 小時；超過 24 小時再一級為 *Never* | <kbd>0.9.48 新增</kbd> 停止已閒置這麼久的 session 的 worker，以釋放記憶體；session 會保留，並在下一則訊息時喚醒。在 🧠 設定中開啟 **Keep awake**（保持喚醒）的 session，以及監看其他 session 或接收中繼排程的 session，永遠不會被停止。見[停止閒置的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#idle-stop)。 |
| **Keep sub-agent tool output**（保留 subagent 的工具輸出） | 下拉選單，中繼 | 90 天 | 7 天、14 天、30 天、90 天、Always（永久） | 超過這個天數後，中繼每天一次從已結束的 [subagent](https://github.com/oar-sh/oar/wiki/Subagent-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#retention) 紀錄中移除工具的輸入和結果。思考、回覆、註記和每次呼叫的單行摘要會保留。 |

<a id="general-models"></a>

### Models（模型） <kbd>0.9.24 新增</kbd>

| 控制項 | 種類、存放位置 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Check for new models**（檢查新模型） | 開關，中繼 | On | | 中繼會自行向每個已開啟的供應商查詢它的模型清單。見[檢查新模型](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#model-refresh)。 |
| **How often**（頻率） | 下拉選單，中繼 | 每 24 小時 | 每 6 小時、每 12 小時、每 24 小時、每 3 天、每 7 天 | 供應商的清單可以維持多久不變，中繼才會再次查詢。開關關閉時停用。 |
| **Check …**（檢查 …） | 每個已開啟的供應商一個核取方塊，中繼 | On | | 取消勾選時，該供應商不參與檢查。每個核取方塊旁邊會顯示 `Last checked …`，例如 `Last checked 3 h ago`、`Last check failed …: <error>`、`Not checked yet`，或者對沒有金鑰或 CLI 的供應商顯示 `Not set up`，這樣的供應商在具備它們之前不會被檢查。 |

新模型是否一開始就開啟，是在 [**Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#new-models)（選擇模型）中依供應商設定的。

<a id="general-projects"></a>

### Projects（專案） <kbd>0.9.46 新增</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="OAR 設定的 General 分頁中的 Projects：New milestones 設為 Top，New slices 設為 Bottom，下方的說明文字說明新里程碑或切片會加到哪裡"></picture></a>

| 控制項 | 種類、存放位置 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **New milestones**（新里程碑） | 下拉選單，中繼 | Bottom | Bottom、Top | 里程碑在沒有指定位置就被加入時，放進專案清單的哪個位置：從專案頁面、由 agent 或由管線。 |
| **New slices**（新切片） | 下拉選單，中繼 | Bottom | Bottom、Top | 對里程碑中的新切片同理。 |

agent 指定的位置（`after`）始終優先；移到另一個里程碑的切片仍然排在最後，匯入會保留它讀取到的順序。目前里程碑和 agent 拿到的下一個切片都跟隨清單，所以設為 Top 時，一個新里程碑會成為目前里程碑。對於保存在另一台中繼上的專案，以那台中繼的設定為準。參見[在專案頁面上更改專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#edit)。

<a id="general-computer"></a>

### This computer（這台電腦）

| 控制項 | 種類、存放位置 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Default CWD for new sessions** | 文字，中繼 | 空白（中繼的 workspace 根目錄） | 中繼機器上的資料夾路徑 | 你沒有選擇工作資料夾時，新 session 開始時所在的資料夾。見[開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。 |
| **Autostart (Windows)**（自動啟動，Windows） | 三個選項，中繼 | Off | Off；At sign-in（登入時）——登入後顯示終端機視窗；At system startup（開機時）——無介面，不需登入 | 讓中繼自行啟動。只在中繼於 Windows 上執行時顯示（一組選項按鈕；在其他系統上會隱藏）。切換到 *At system startup* 或從它切換出來，需要在那台電腦本身上做一次系統管理員確認；拒絕確認則不會有任何變更。<kbd>0.9.15 新增</kbd> 規則與 [`oar autostart`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#autostart) 相同：不是 OAR 建立的項目（手動編輯過的開機任務或啟動器、別人建立的任務、手動建立的「啟動」資料夾項目）絕不會被刪除或取代，被它擋住的切換會遭拒並說明原因；`oar autostart <mode> --replace` 會取代它，並保留一份副本。見[自動啟動](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#windows)。 |
| **Windows helper (koffi)**（Windows 輔助元件，koffi） | 狀態列 | | | <kbd>0.9.24 新增</kbd> 僅限 Windows：koffi 的狀態，koffi 由中繼的[鎖定檢查](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#lock)隨需下載；安裝失敗後會有 **Retry**（重試）。見 [Agent SDK 列](#agent-sdk-rows)。 |

<a id="general-updates"></a>

### Updates（更新）

| 控制項 | 種類、存放位置 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Check for updates automatically**（自動檢查更新） | 開關，中繼 | Off | | 開啟時，中繼大約每天兩次[向 oar.sh 查詢](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#check)最新版本。關閉時，OAR 不會傳送任何東西。中繼的環境中設定了 `OAR_NO_UPDATE_CHECK` 時會鎖定。 |
| **Check for updates**（檢查更新） | 按鈕 | | | 不管開關怎麼設定，立即檢查。旁邊的一行文字會顯示上次檢查的時間。設定了 `OAR_NO_UPDATE_CHECK` 時停用。 |
| **Update**（更新） | 按鈕 | | | 找到較新版本時出現，並附有 **release notes**（版本說明）連結。用 npm 安裝新版本，並在沒有回合執行時重新啟動中繼（[更新 OAR](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#web)）。只在全域 npm 安裝時顯示；git 檢出則改為顯示提示，請你 pull 後重新啟動。 |
| **Dismiss**（關閉） | 按鈕 | | | 隱藏找到的版本，直到出現更新的版本為止。關鍵更新不提供這個按鈕。 |
| **Cancel update**（取消更新） | 按鈕 | | | 更新安裝期間出現。停止更新。下方可展開 **Update log**（更新記錄）。 |

更新之後，會有一行文字顯示 `Updated to <version>.`，或說明更新沒有套用；**Dismiss** 會清除它。更新按鈕在終端機中的對應指令是 [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#update)。

自動壓縮視窗不在這裡。它屬於每個對話；見[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#window)。

<a id="appearance"></a>

## Appearance（外觀） <kbd>0.9.26 新增</kbd>

網頁介面在這台裝置上的外觀，以及執行中的回合如何顯示。這個分頁的開頭有一行 *These settings are kept in this browser; other devices keep their own.*（這些設定存放在此瀏覽器中；其他裝置各自保留自己的設定。）

<a href="https://oar.sh/assets/shots/settings-appearance.zh.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.zh.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.zh.light.png?v=0.9.46" alt="OAR 設定的 Appearance 分頁：Theme 為 Dark，Text scaling 為 100%，Expand thoughts while an agent works 已開啟，Tool lines shown while an agent works 為 50 行，Stream view 已關閉，Show Suspend host action 已開啟"></picture></a>

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Theme** | 下拉選單 | Dark（深色） | Dark、Light（淺色） | 網頁介面的配色（[外觀](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#theme)）。也會設定已安裝 App 的圖示和工具列顏色。 |
| **Text scaling** | 下拉選單 | 100% | 50% 到 150%，每級 10% | <kbd>0.9.21 新增</kbd> [縮放整個介面](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#text-size)：文字、按鈕、間距、選單和對話框。按住 Ctrl（或 Cmd）滾動滑鼠滾輪，或用兩指縮放，也能在同樣的 50% 到 150% 範圍內調整；這時下拉選單會顯示介於兩級之間的值。 |
| **Expand thoughts while an agent works** | 開關 | On（開啟） | | <kbd>0.9.22 新增</kbd> 在即時的回合、subagent 泡泡和 subagent 檢視器中展開思考。關閉時，思考一開始是摺疊的。你手動摺疊或展開的思考會維持原樣。**🧠** 對話框中也有相同的選項，名為 **💭 Thoughts**（思考）。見 [agent 工作時的思考](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#thoughts)。 |
| **Tool lines shown while an agent works** | 滑桿 | 50 行 | 10 到 500 行，每級 10，最後是 *No limit*（無上限） | <kbd>0.9.22 新增</kbd> 依 agent 計算：主 agent 和每個 subagent 在即時泡泡中各自保留這麼多行最新的工具行。中繼為每個 agent 最多保留 500 行。見[工具行](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tool-lines)。 |
| **Stream view: thoughts, tool calls and the reply in order** | 開關 | Off（關閉） | | <kbd>0.9.22 新增</kbd> 把回合的思考和工具呼叫依發生的順序顯示成一個清單，回覆放在最後。0.9.22 之前記錄的回合維持分組版面。**🧠** 對話框中也有相同的選項，名為 **🧵 Stream view**（串流檢視）。見[串流檢視](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#stream-view)。 |
| **Show Suspend host action** | 開關 | On | | 在 `︙` 選單中顯示或隱藏 **💤 Suspend host**（讓主機休眠）項目，見[讓主機休眠](https://github.com/oar-sh/oar/wiki/%E8%AE%93%E4%B8%BB%E6%A9%9F%E4%BC%91%E7%9C%A0-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#entry)。不論中繼在什麼系統上執行，這個項目預設都會顯示，也不會有任何機制替你隱藏它：這個動作只在中繼於 Windows 上執行時有效，在其他系統上，它的視窗會顯示「Host suspend is only available when the relay runs on Windows.」（僅當中繼在 Windows 上執行時才能讓主機休眠。），而且只有 **Close**（關閉）按鈕。在這樣的中繼上請把這個開關關掉。 |

<a id="providers"></a>

## Providers（供應商）

每個供應商一個子分頁，依序為：**Copilot**、**OpenAI**、**Claude**、**Claude API** <kbd>0.9.18 新增</kbd>、**Claude Cloud**、**Grok**、**Cursor**、**DeepSeek** <kbd>0.9.17 新增</kbd>。各供應商的頁面會深入說明它的控制項。[供應商](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switching-on)說明如何啟用它們。

這些子分頁上的所有控制項都存放在中繼上。

<a id="agent-sdk-rows"></a>

### Agent SDK 列 <kbd>0.9.24 新增</kbd>

**Claude**、**Claude API** 和 **DeepSeek** 子分頁有一個 **Claude Agent SDK** 列，**Cursor** 子分頁有一個 **Cursor SDK** 列。它們顯示中繼為該供應商下載的 SDK；見 [Agent SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-sdks)。三個 Claude 列顯示的是同一個 SDK。

| 狀態 | 按鈕 | 備註 |
|---|---|---|
| **Not installed**（未安裝） | **Install**（安裝） | 你設定該供應商時，或在它第一次對話時，中繼也會安裝它 |
| **Installing…**（正在安裝…） | **Cancel**（取消） | 當同一個 SDK 資料夾上的另一個中繼或 `oar sdk install` 正在安裝它時，顯示 **Installing by another OAR process (pid …)…**（另一個 OAR 處理程序正在安裝，pid …） |
| **Installed**（已安裝） | **Reinstall**（重新安裝） | |
| **Install failed**（安裝失敗） | **Retry** | 錯誤，以及網路失敗後的 `Next automatic retry at <time>.` |
| **Not available on this platform**（此平台無法使用） | 無 | 中繼主機沒有廠商的建置版本；絕不重試 |

狀態之後，那一行會列出這個版本固定的版本和已安裝的版本，例如 `Installed · pinned 1.3.1 · installed 1.3.1`。下方可展開 **Install log**（安裝記錄），內含 npm 的輸出。<kbd>0.9.27 新增</kbd> **Reinstall** 失敗時，列的下方會說明，`Reinstall failed: <reason>. <folder> stays in use.`，列會維持在 **Installed**，並開啟安裝記錄。**General** 底下的 **Windows helper (koffi)** 列運作方式相同，但沒有 **Reinstall**。

<a id="copilot"></a>

### Copilot

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Enable GitHub Copilot**（啟用 GitHub Copilot） <kbd>0.9.30 新增</kbd> | 開關 | 開啟；新的中繼：第一次啟動時已安裝 Copilot CLI 且它已執行過一次才開啟 | | 在 **New Chat**、模型清單和 **Check Usage** 中提供 Copilot。關閉時，Copilot 對話會保留歷史記錄，但不接受訊息。見[開啟與關閉 Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)。 |
| **GitHub Copilot CLI** | 附按鈕的狀態列 | | **Install**、**Update**、**Cancel**、**Dismiss** | 顯示是否[找到](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#finding) CLI、它的版本和位置。<kbd>0.9.28 新增</kbd> 不存在時為 **Install**，已存在時為 **Update**，兩者都會先請你確認，並列出指令；輸出會展開為 **Install log**。見[從設定安裝與更新 CLI](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)。 |

0.9.28 之前，這個子分頁還有 **Copilot engine**（Copilot 引擎）和 **Save Copilot settings**（儲存 Copilot 設定）；現在 Copilot 只在一種 worker 上執行。見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#removed)。

<a id="openai"></a>

### OpenAI

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI*（需要 GitHub Copilot CLI） <kbd>0.9.30 新增</kbd> | 附 **Install** 的狀態列 | | 缺少 Copilot CLI 時顯示 | OpenAI 對話在 Copilot CLI 的 worker 中執行，所以需要這個 CLI，但不需要登入 Copilot，也不需要 Copilot 的開關。**Install** 的作用和 [Copilot 子分頁](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)上相同。 |
| **OpenAI API key**（OpenAI API 金鑰） | 密碼欄位 | 空白 | | 你的金鑰。留空即保留已儲存的金鑰。 |
| **Enable OpenAI API key for New Chat model selection**（在新對話的模型選擇中啟用 OpenAI API key） | 開關 | 第一次儲存後開啟 | 儲存金鑰之前無法使用 | 在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#provider) 中提供 OpenAI 和 [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)。 |
| **Base URL**（基礎 URL） | 文字 | `https://api.openai.com/v1` | 選填 | [另一個](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#base-url)相容 OpenAI 的端點。 |
| **Save OpenAI settings**（儲存 OpenAI 設定） | 按鈕 | | | 儲存欄位，並讀取端點的模型清單。 |
| Key status（金鑰狀態） <kbd>0.9.46 新增</kbd> | 狀態列 | | | 金鑰是否有效：在用它發起一次呼叫之前是 *saved, not tested yet*（已儲存，尚未測試），之後則是上一次真實呼叫的結果（模型清單、圖片回合或管線的音訊步驟），失敗時還會附上 OpenAI 的錯誤，但絕不顯示金鑰的任何部分。新的金鑰或基礎 URL 會再次變為未測試。 |
| **Remove saved key**（移除已儲存的金鑰） | 按鈕 | | | 確認後，刪除金鑰並關閉 OpenAI。OpenAI 對話中有訊息時會拒絕。<kbd>0.9.24 新增</kbd> 已開啟哪些模型的設定會保留，供之後加入的金鑰使用。 |
| **Daily image cap (USD)**（每日圖片上限，美元） <kbd>0.9.25 新增</kbd> | 數字 | 5 | 0，或 <kbd>0.9.46 新增</kbd> 0.01 到 10,000，最多兩位小數；0 表示無上限 | 圖片回合每天在這個中繼上最多可以花費的金額，以中繼的時間計算，包含估算。今天的花費達到這個金額後，新的圖片回合會被拒絕。見[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#daily-cap)。 |
| **Save cap**（儲存上限） <kbd>0.9.25 新增</kbd> | 按鈕 | | | 儲存上限：顯示 `Daily image cap saved: USD 5.00.`，設為 0 時則顯示 `Daily image cap off: image turns are not stopped by spend.` |
| 今天的花費 <kbd>0.9.25 新增</kbd> | 狀態列 | | | 今天相對於上限的花費，以及本月的花費，例如 `Today USD 1.20 of 5.00 · this month USD 7.80`；從 80% 起顯示為琥珀色，達到上限時為紅色。 |
| **Allow past the cap for today**（今天允許超出上限） <kbd>0.9.25 新增</kbd> | 按鈕 | | 有上限且今天未放行時顯示；達到上限後為 **Allow for today**（今天允許） | 讓圖片回合可以超出上限執行，直到中繼時間的午夜。 |
| **Stop allowing**（停止允許） <kbd>0.9.25 新增</kbd> | 按鈕 | | 今天放行期間只顯示這一個按鈕 | 圖片回合再次於達到上限時停止。今天放行期間，即使超出上限，花費那一行也維持琥珀色。 |
| **Daily audio cap (USD)**（每日音訊上限，美元） <kbd>0.9.46 新增</kbd> | 帶 **Save cap**（儲存上限）的數字 | 2 | 0，或 0.01 到 10,000，最多兩位小數；0 表示無上限 | 管線的[音訊步驟](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#audio)每天在這個中繼上最多可以花費的金額，以中繼的時間計算，包含估算。超過它後，音訊步驟會失敗，直到午夜或直到你為今天放行更多。它有自己的 *Today USD x of y* 行和 **Allow past the cap for today**，與圖片上限一樣。 |
| **Image presets**（圖片預設） <kbd>0.9.25 新增</kbd> | 清單 | 五個內建預設 | 你自己的最多 30 個 | 圖片對話和 agent 可以指定的[預設](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-presets)。你自己的預設有 **Delete**（刪除）；它們是在圖片對話的 ⚙ 設定中用 **Save as preset…**（另存為預設…）儲存的。 |

在 0.9.43 之前，這個子分頁還有設定預設模型的 **OpenAI model ID**（OpenAI 模型 ID）。<kbd>0.9.43 新增</kbd> 沒有任何供應商有預設模型：對話會以你指定的[模型](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#sources)開始。

見 [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)。

<a id="claude"></a>

### Claude

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Claude Code CLI** | 狀態列 | | | 顯示 CLI 的狀態。依狀態需要，會出現 **Install**、**Update**、**Switch to native installer**（切換至原生安裝程式）、**Cancel** 和 **Dismiss** 按鈕；並可展開 **Install log**。 |
| **Claude Agent SDK** | 狀態列 | | | <kbd>0.9.24 新增</kbd> Claude 對話所執行的 SDK。見 [Agent SDK 列](#agent-sdk-rows)。 |
| **Relogin**（重新登入） | 按鈕 | | | 從瀏覽器開始[登入](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relogin) Claude 帳戶：開啟登入頁面，把代碼貼到 **Paste the code from claude.ai**（貼上 claude.ai 的代碼）欄位，再按 **Submit code**（提交代碼）。**Copy link**（複製連結）和 **Cancel** 在同一個區域。 |
| **Logout**（登出） | 按鈕 | | | 確認後，讓中繼主機[登出](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#logout) Claude。 |
| **Enable Claude for New Chat model selection**（在新對話的模型選擇中啟用 Claude） | 開關 | Off | | 在 **New Chat** 中提供 Claude。立即生效。 |
| **Commit attribution**（提交署名） | 下拉選單 | OAR | OAR——Co-authored-by: Open Agent Relay (model)；Vanilla（原版）——Claude Code 自己的署名；Off——不署名 | 由 Claude 建立的[提交和 pull request](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#attribution) 如何描述其作者。 |
| **Claude background command limit**（Claude 背景指令上限） <kbd>0.9.12 新增</kbd> | 滑桿 | 2 小時 | 30 分鐘到 8 小時，每級 30 分鐘 | Claude 沒有自行指定逾時時，Claude 在背景執行的指令最多可以執行多久，超過後 Claude Code 會停止它。<kbd>0.9.17 新增</kbd> 這也適用於同樣執行 Claude Code 的 DeepSeek 對話，以及 <kbd>0.9.18 新增</kbd> Claude API 對話。見[背景指令上限](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#background-limit)。 |
| **Save Claude settings**（儲存 Claude 設定） | 按鈕 | | | 儲存署名和背景指令上限。 |

在 0.9.43 之前，這個子分頁還有 **Claude model ID**（Claude 模型 ID）。

見 [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup) 和它的 [CLI 列](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cli)。

<a id="claude-api"></a>

### Claude API <kbd>0.9.18 新增</kbd>

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Claude Agent SDK** | 狀態列 | | | <kbd>0.9.24 新增</kbd> Claude API 對話所執行的 SDK，與 **Claude** 子分頁上的相同。見 [Agent SDK 列](#agent-sdk-rows)。 |
| **Enable Claude API for New Chat and the billing switch**（在新對話與計費切換中啟用 Claude API） | 開關 | 第一次儲存後開啟 | 儲存金鑰之前無法使用 | 在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#provider) 中提供 Claude API，並在 Claude 對話中提供[計費切換](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch-billing)。立即生效。 |
| **Claude API** 下方的金鑰欄位（*Claude Console API key…*） | 密碼欄位 | 空白 | | 你的金鑰。存放在中繼上，絕不會傳送給瀏覽器。儲存金鑰後，欄位會顯示 *Saved API key (enter to replace)*（已儲存的 API 金鑰，輸入以取代）；留空即保留已儲存的金鑰。 |
| **Monthly cap in US dollars (optional)**（每月上限，美元，選填） | 數字 | 空白，顯示為 *No cap*（無上限） | 0.01 到 1,000,000 | 本月的估算花費達到這個金額後，拒絕用這把金鑰開始新的回合。見[每月上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#monthly-cap)。 |
| **Save Claude API settings**（儲存 Claude API 設定） | 按鈕 | | | 儲存欄位。新的金鑰會讀取它可以使用的模型。 |
| **Refresh models**（重新整理模型） | 按鈕 | | | 再次向 Anthropic 查詢這把金鑰可以使用哪些模型。 |
| **Remove saved key** | 按鈕 | | | 確認後，刪除金鑰並關閉 Claude API。Claude API 對話中有訊息或排入佇列的訊息時會拒絕。<kbd>0.9.24 新增</kbd> 已開啟哪些模型的設定會保留，供之後加入的金鑰使用。 |
| **Claude tab**（Claude 分頁） | 按鈕 | | | 開啟 **Claude** 子分頁。提交署名、背景指令上限、reasoning effort 等級和壓縮視窗都與 Claude 共用，並在那裡設定。 |

在 0.9.43 之前，這個子分頁還有 **Default model**（預設模型）。

見 [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#api-key)。

<a id="claude-cloud"></a>

### Claude Cloud

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat**（在新對話中啟用 Claude Cloud） | 開關 | Off | 主機沒有 Claude 登入時會拒絕 | 在 **New Chat** 中提供 Claude Cloud，並開啟 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#claude-cloud)（檢查用量）中的即時帳戶數字。 |
| **Claude login**（Claude 登入） | 按鈕 | | | 跳到 **Claude** 子分頁，在那裡變更登入。設定載入後才會顯示，並附有帳戶那一行。 |
| **Cloud environment**（雲端環境） | 下拉選單 | 帳戶的第一個作用中環境，在你開啟 Claude Cloud 時存入 | 帳戶的環境，以名稱和 id 顯示 | 新的雲端 session [在哪個環境中執行](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#start)。 |
| **Save Claude Cloud settings**（儲存 Claude Cloud 設定） | 按鈕 | | | 儲存環境。 |
| **Open claude.ai/code**（開啟 claude.ai/code） | 連結 | | | 在新分頁中開啟 claude.ai/code。 |

在 0.9.43 之前，這個子分頁還有 **Default model**（預設模型）。

見 [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)。

<a id="grok"></a>

### Grok

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Grok CLI** | 狀態列 | | | 顯示 CLI 的狀態，並依狀態需要提供 **Install**、**Update**、**Switch to native installer**、**Cancel** 和 **Dismiss**。 |
| **Sign in**（登入） | 按鈕 | | | 在中繼主機上開始[裝置碼登入](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#login)。這個區域會顯示一個連結、**Copy link**、要確認的代碼和 **Cancel**。 |
| **Sign out**（登出） | 按鈕 | | | 確認後，讓中繼主機[登出](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#logout) Grok。 |
| **xAI API key**（xAI API 金鑰） | 密碼欄位 | 空白 | 8 到 512 個可列印的 ASCII 字元，不含空格 | <kbd>0.9.41 新增</kbd> 供 Grok 對話使用的 [xAI API 金鑰](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#api-key)，會比 `XAI_API_KEY` 和 `grok login` 優先使用。**Save key**（儲存金鑰）會儲存它；**Remove saved key**（移除已儲存的金鑰）在儲存金鑰後出現，會先詢問。金鑰留在中繼上，永遠不會再顯示出來；欄位下方的一行會說明是否已儲存金鑰，以及目前使用哪一種憑證。儲存另一組金鑰或移除它，會讓執行中的 Grok 對話在下一則訊息時重新啟動。 |
| **Enable Grok for New Chat model selection**（在新對話的模型選擇中啟用 Grok） | 開關 | Off | | 在 **New Chat** 中提供 Grok。立即生效。 |
| **Monthly allowance (USD)**（每月額度，USD） | 數字 | 空白 | 0 或以上，精確到分 | 你的每月預算，用於 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#grok) 中估算剩餘額度的計量條。 |
| **Billing resets on day of month**（每月計費重設日） | 數字 | 1 | 1 到 31 | 計費週期開始的日子。 |
| **Save allowances**（儲存額度） | 按鈕 | | | 儲存這兩個欄位。 |
| **Reset tracked spend**（重設已記錄的花費） | 按鈕 | | | 確認後，清除本週期已計算的花費。在變更方案或帳戶後使用。 |

在 0.9.43 之前，這個子分頁還有 **Grok model ID**（Grok 模型 ID）和 **Save Grok settings**（儲存 Grok 設定）。

見 [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup) 和它的[額度](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allowance)。

<a id="cursor"></a>

### Cursor

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Cursor SDK** | 狀態列 | | | <kbd>0.9.24 新增</kbd> Cursor 對話所執行的 SDK。見 [Agent SDK 列](#agent-sdk-rows)。 |
| **Cursor API key**（Cursor API 金鑰） | 密碼欄位 | 空白 | | 你的金鑰。存放在中繼上，絕不會傳送給瀏覽器。留空即保留已儲存的金鑰。 |
| **Enable Cursor for New Chat model selection**（在新對話的模型選擇中啟用 Cursor） | 開關 | 第一次儲存後開啟 | 儲存金鑰之前無法使用 | 在 **New Chat** 中提供 Cursor。 |
| **Save Cursor settings**（儲存 Cursor 設定） | 按鈕 | | | 儲存金鑰，並讀取這把金鑰可以使用的模型。 |
| **Remove saved key** | 按鈕 | | | 確認後，刪除金鑰並關閉 Cursor。Cursor 對話中有訊息時會拒絕。<kbd>0.9.24 新增</kbd> 已開啟哪些模型的設定會保留，供之後加入的金鑰使用。 |
| **Cursor Models pool (USD)**（Cursor Models 額度池，USD） | 數字 | 空白 | 0 或以上，精確到分 | Cursor Models 額度池的每月額度。 |
| **Other Models pool (USD)**（Other Models 額度池，USD） | 數字 | 空白 | 0 或以上，精確到分 | Other Models 額度池的每月額度。 |
| **Billing resets on day of month** | 數字 | 1 | 1 到 31 | 計費週期開始的日子。 |
| **Save allowances** | 按鈕 | | | 儲存這三個欄位。 |
| **Reset tracked spend** | 按鈕 | | | 確認後，重新設定追蹤的基準。在變更方案或帳戶後使用。 |
| **Dashboard session token (live plan bars)**（儀表板 session token，即時方案進度條） | 密碼欄位 | 空白，或在主機上找到的值 | | `WorkosCursorSessionToken` cookie 的值。可解鎖 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#cursor) 中即時的 *Included in plan*（方案內含）進度條。 |
| **Save token**（儲存 token） / **Remove**（移除） | 按鈕 | | | 儲存 token，或在確認後刪除它。 |

在 0.9.43 之前，這個子分頁還有 **Cursor model ID**（Cursor 模型 ID）。

見 [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup) 和它的[用量](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#usage)。

<a id="deepseek"></a>

### DeepSeek <kbd>0.9.17 新增</kbd>

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Claude Agent SDK** | 狀態列 | | | <kbd>0.9.24 新增</kbd> DeepSeek 對話所執行的 SDK，與 **Claude** 子分頁上的相同。見 [Agent SDK 列](#agent-sdk-rows)。 |
| **Enable DeepSeek for New Chat model selection**（在新對話的模型選擇中啟用 DeepSeek） | 開關 | 第一次儲存後開啟 | 儲存金鑰之前無法使用 | 在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#provider) 中提供 DeepSeek。立即生效。 |
| **DeepSeek** 下方的金鑰欄位（*DeepSeek API key…*） | 密碼欄位 | 空白 | | 你的金鑰。存放在中繼上，絕不會傳送給瀏覽器。儲存金鑰後，欄位會顯示 *Saved API key (enter to replace)*；留空即保留該金鑰。見 [API 金鑰](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#api-key)。 |
| **Commit attribution** | 下拉選單 | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)*；*Off: no attribution*（關閉：不署名） | 在 DeepSeek 對話中建立的提交如何描述其作者。 |
| **Monthly budget (optional)**（每月預算，選填） | 數字 | 空白 | 0 或以上，精確到分；空白或 0 表示不設預算 | [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#deepseek) 卡片用來衡量本日曆月（UTC）估算花費的預算。見[每月預算](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#monthly-budget)。 |
| **Budget currency**（預算幣別） | 下拉選單 | 新預算為 USD ($) | USD ($)；CNY (¥)；The balance's currency (may change)（餘額幣別，可能變更） | 每月預算的幣別。 |
| **Starting balance (optional)**（初始餘額，選填） | 數字 | 空白 | 0 或以上，精確到分；空白或 0 表示從中繼看到的最後一次儲值後的餘額開始計算 | 卡片的餘額條起算的金額，以餘額的幣別計，例如你的第一次儲值。儲存時會讀取餘額。之後的儲值會取代它；分頁接著會說明它已不再使用，直到你再次輸入金額為止。見[初始餘額](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#starting-balance)。 |
| **Advanced → Base URL**（進階 → 基礎 URL） | URL | 空白：`https://api.deepseek.com` | `https://`，或僅限本機的 `http://`；不可含使用者名稱、密碼、查詢字串或片段 | DeepSeek API 的另一個位址，例如 proxy。金鑰會傳送到那裡，不會傳到其他地方。 |
| **Save DeepSeek settings**（儲存 DeepSeek 設定） | 按鈕 | | | 儲存欄位。新的金鑰或基礎 URL 會讀取 DeepSeek 列出的模型。 |
| **Remove saved key** | 按鈕 | | | 確認後，刪除金鑰並關閉 DeepSeek。DeepSeek 對話中有訊息或排入佇列的訊息時會拒絕。<kbd>0.9.24 新增</kbd> 已開啟哪些模型的設定會保留，供之後加入的金鑰使用。 |
| **Import usage export**（匯入用量匯出檔） | 兩個檔案欄位 **Amount file**（金額檔案）和 **Cost file**（費用檔案），以及一個按鈕 | | DeepSeek 用量匯出的兩個 CSV 檔案 | 為用量卡片中這些檔案涵蓋的日期，匯入 DeepSeek 自己的數字。下方的一行文字會說明匯入了什麼。見[匯入用量匯出檔](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#import-usage-export)。 |

在 0.9.43 之前，這個子分頁還有 **Default model**（預設模型）。

見 [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="tools"></a>

## Tools（工具） <kbd>0.9.46 新增</kbd>

新 session 獲得哪些工具：OAR 自己的工具（`relay_tool` 和 `preview`）以及 CLI 內建工具的種類：**Shell**、**Edit files**（編輯檔案）、**Read files**（讀取檔案）、**Web**（網路）、**Sub-agents**、**Skills**（技能）。一張表格中每個工具一列，**Global**（全域）一欄，以及每個已設定好的供應商一欄（Claude、Claude API、DeepSeek、Copilot、Cursor、Grok）；供應商的儲存格為 **On**（開啟）、**Off**（關閉）或 **Global**（跟隨全域欄），在該供應商的內建工具無法切換處顯示 **—**。Claude Cloud 和 OpenAI 圖片 session 沒有 OAR 工具，因此沒有工具選擇。儲存在中繼上。

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="OAR 設定的 Tools 分頁：一張表格，列為 relay_tool、preview、Shell、Edit files、Read files、Web、Sub-agents 和 Skills，欄為 Global、Claude、Claude API、DeepSeek、Copilot、Cursor 和 Grok；DeepSeek 的 Shell 設為 Off，Grok 的內建工具和 Cursor 的 Skills 顯示一條短橫線，每個提供者下方有一個 Apply 按鈕，最下方是 Set all sessions to default"></picture></a>

- **變更適用於新 session。** session 會保留建立它時所用的工具。**Set all sessions to default**（將所有 session 設為預設值），以及 **Apply to <provider> sessions**（套用到 <供應商> session），會把已開啟的 session 設為這些預設值，先有一個說明會更改多少的確認；正在執行的回合會保留它們的工具直到結束。
- [Providers](#providers) 下每個供應商的子分頁都會說明新 session 獲得什麼，例如 *Tools for new sessions: built-in tools on*。
- 單一 session 的工具在它 🧠 對話框的 **🧰 Tools**（工具）分頁中切換；參見[上下文視窗](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tools)。
- 中繼會拒絕關閉了 `relay_tool` 和 `preview` 的 session 對它們的呼叫（403 `TOOL_DISABLED`）；擁有者的呼叫不受影響。Claude、Claude API 和 DeepSeek session 還會向 agent 隱藏被關閉的工具；當選擇變化時，它們的 CLI 會重新啟動一次並恢復。
- **Copilot、Cursor 和 Grok** 也會從同一 session 的下一回合開始省略被關閉的工具。Copilot 會省略被關閉種類中的內建工具，並拒絕它們的呼叫。Cursor 會把它們移出 agent 的工具集；它的 subagent 保留自己的工具，除非 **Sub-agents** 也被關閉，而 **Skills** 在 Cursor 上無法切換；它的圖片生成計入 **Edit files**，因為它把圖片寫進了 workspace。Grok 自己的內建工具無法切換；它的 `relay_tool` 和 `preview` 可以。
- **agent** 可以用 `relay_tool` 設定 session 的工具，但絕不超過這些預設值；參見[session 的工具](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#session-tools)。
- **一種選擇，而不是沙盒。** 中繼強制執行上面的開關；**Shell** 開啟的 session 仍能用指令完成許多相同的工作。參見[這些防護的限制](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#not-closed)。

<a id="relays"></a>

## Relays（中繼）

此中繼自己的設定、與其他 OAR 中繼配對，以及 agent 可以跨中繼做什麼。所有控制項都存放在中繼上。<kbd>0.9.26 新增</kbd> 這個分頁一開始是此中繼的名稱和位址，以及兩個重新啟動設定。

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Relay name** | 文字 | 空白 | 最多 60 個字元 | 每台裝置上[已安裝 App](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#name) 的名稱，也是[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#identity)用來認識此中繼的名稱。留空時，App 叫做 `OAR`，配對的中繼看到的則是機器的主機名稱。<kbd>0.9.26 新增</kbd> 空白欄位會以那個主機名稱作為預留位置文字，以前顯示的是 `OAR`；在另一台裝置上改的名稱，也會直接出現在已開啟的 Settings 中，不必重新開啟。離開欄位時儲存；清空即可重設。 |
| **Public address** | 文字 | 空白；欄位的預留位置文字會顯示你開啟的頁面位址，除非它是 `localhost` | `https://` 位址（純 `http://` 只能用於迴路位址和私人網路） | 其他中繼如何連到這個中繼。離開欄位時儲存。**Also add this relay there**（同時在對方新增此中繼）需要它；如果你新增中繼時它仍是空白，會存入你用來配對的頁面位址。見[遠端中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#identity)。 |
| **After a relay restart, tell interrupted sessions to carry on**（中繼重新啟動後，讓中斷的 session 繼續） | 開關 | Off | | <kbd>0.9.13 新增</kbd> 回合被中繼重新啟動永久中斷的 session，會在中繼恢復後收到一則來自中繼的註記，請 agent 檢查它原本在做什麼並繼續下去。你的訊息絕不會再次傳送；閒置、已封存和已暫停的 session 不會收到任何東西。見[告訴中斷的 session 繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#carry-on)。 |
| **Ask after a queued relay restart has waited**（排入佇列的中繼重新啟動等待多久後詢問） | 下拉選單 | 30 分鐘 | 5 分鐘、10 分鐘、15 分鐘、30 分鐘、1 小時、2 小時、4 小時、No limit | <kbd>0.9.13 新增</kbd> 排入佇列的中繼重新啟動會等待執行中的回合，並在這段期間暫緩新訊息。等待這麼久之後，橫幅會詢問要立即重新啟動、繼續等待還是取消；回合執行期間它絕不會重新啟動，而回合一結束仍會立即重新啟動。*No limit* 會一直等到回合結束。見[等待很久時](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#max-wait)。 |
| **Accept prompts from other relays' agents**（接受其他中繼 agent 的提示） | 開關 | On | | 關閉時，配對的中繼上的 agent 仍然可以讀取這裡的 session，但不能傳送提示、啟動 session、回答提問或停止回合。見[遠端中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#inbound)。 |
| **Agents may start and use sessions on this relay**（agent 可在此中繼上啟動並使用 session） | 開關 | Off | | 讓 agent 用 `relay_tool` 工具在此中繼上啟動並使用其他 session。對話中的第一次會請求你的[核准](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)。中繼回傳它的設定後才會顯示。見 [Agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)。 |
| **Longest wait per tool call**（每次工具呼叫的最長等待） | 滑桿 | 10 分鐘 | 2 到 60 分鐘，每級 1 分鐘 | agent 在一次呼叫中最多可以[等待一個 session](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#waiting) 多久，不論是在此中繼或配對的中繼上。不論上方的開關是否開啟都有效。開關旁的一則說明會指出每個對話同時最多可以有多少個 session 在工作。 |
| **Loop guard**（迴圈保護） | 數字 | 30（*Ask after 30 prompts*，30 則提示後詢問） | 0，或 10 到 500，每級 10；0 為 *Never ask*（永不詢問） | <kbd>0.9.28 新增</kbd> 對話的 agent 在沒有你的訊息的情況下，最多可以向其他 agent（在這裡或配對的中繼上）傳送幾則提示，之後下一則提示就會詢問你。變更立即生效。不論上方的開關是否開啟都有效。見[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard-setting)。 |
| **Loop guard off for:**（已關閉迴圈保護的對話） | 清單 | 空白 | | <kbd>0.9.28 新增</kbd> 你在迴圈保護卡片上回答 **Allow for this session**（在此 session 中一律允許）的對話，每個都附有 **Revoke**（撤銷），按下後迴圈保護會在那裡再次詢問。 |
| **Agent rights: Create session groups**（agent 權限：建立 session 群組） | 兩個選項 | Ask（詢問） | Ask、Always allow（一律允許） | <kbd>0.9.34 新增</kbd> agent 啟動或移動 session 時，是否可以建立一個還不存在的 session 群組。**Ask** 會在 agent 的回合上顯示一張卡片（**Allow once**、**Allow for this session**、**Always allow**、**No**）；**Always allow** 讓此中繼上的每個 agent 都可以不經詢問這樣做。請參閱 [agent 與 Session 群組](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#groups)。 |
| **Create session groups allowed for:**（已允許建立 session 群組的 session） | 清單 | 空白 | | <kbd>0.9.34 新增</kbd> 你在那張卡片上回答 **Allow for this session** 的 session，最新的在前，各自附有 **Revoke**，按下後卡片會在那裡再次詢問。這樣的 session 隨其對話結束：在對話被封存或刪除時。 |
| **Agent rights: Create projects**（agent 權限：建立專案） | 兩個選項 | Ask | Ask、Always allow | <kbd>0.9.35 新增</kbd> agent 是否可以在此中繼上建立專案。**Ask** 會在 agent 的回合上顯示一張卡片；**Always allow** 讓此中繼上的每個 agent 都可以不經詢問這樣做。 下方列出你回答 **Allow for this session** 的 session，最新的在前，各自附有 **Revoke**。請參閱[需要你許可的事項](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rights)。 |
| **Agent rights: Plan milestones and slices**（agent 權限：規劃里程碑和切片） | 兩個選項 | Ask | Ask、Always allow | <kbd>0.9.35 新增</kbd> agent 是否可以規劃專案：變更其名稱或目標，新增、重新排序和捨棄其里程碑和切片，找回已捨棄的切片，以及變更切片的備註；<kbd>0.9.45 新增</kbd> 還包括用標頭中的 `project:` 把管線連結到專案，請參閱[把執行鏡像到專案](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#project)。**Ask** 和 **Always allow** 的作用同上。 下方列出你回答 **Allow for this session** 的 session，最新的在前，各自附有 **Revoke**。請參閱[需要你許可的事項](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rights)。 |
| **Agent rights: Close, park and unpark milestones**（agent 權限：關閉、擱置和取消擱置里程碑） | 兩個選項 | Ask | Ask、Always allow | <kbd>0.9.35 新增</kbd> agent 是否可以關閉里程碑，<kbd>0.9.36 新增</kbd> 以及擱置和取消擱置里程碑。0.9.36 之前它叫 **Close milestones**（關閉里程碑）。**Ask** 和 **Always allow** 的作用同上。 下方列出你回答 **Allow for this session** 的 session，最新的在前，各自附有 **Revoke**。請參閱[需要你許可的事項](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rights)。 |
| **Agent rights: Create pipelines**（agent 權限：建立管線） | 二選一 | Ask | Ask、Always allow | <kbd>0.9.45 新增</kbd> agent 是否可以在此中繼上建立管線。**Ask**（詢問）會在 agent 的回合中顯示一張卡片（**Allow once**、**Allow for this session**、**Always allow**、**No**）；**Always allow**（一律允許）讓此中繼上的每個 agent 不必詢問即可建立。變更、執行或控制現有管線會透過另一張卡片詢問；請參閱[執行授權](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#grant)。 |
| **Remote relays**（遠端中繼） | 清單 | 空白 | | 配對的中繼。每一列都有 **Agents may**（agent 可以）選單，選項為 *Read only*（唯讀）、*Read and prompt*（讀取並傳送提示）和 *Full*（完整存取）；另有 **Check**（檢查）和 **Remove** 按鈕；中繼有可用的位址時，還有 **Open**（開啟）連結。見[遠端中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents-may)。<kbd>0.9.27 新增</kbd> 一個標籤說明該中繼如何登入：**Keyed**（金鑰配對）、**Legacy token**（舊式 token）、**Old version**（舊版本）、**One way**（單向）、**Inbound only**（僅接收）或 **Re-add from link**（從連結重新新增），有被拒絕的身分聲明時另附 *N refused claims since start*；**Re-pair**（重新配對）、**Renew key**（更新金鑰）和 **Revoke key**（撤銷金鑰）按鈕作用於它的金鑰，**Confirm**（確認）則接受變更後的位址或中繼 id。見[金鑰與重新配對](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#keys)。 <kbd>0.9.39 新增</kbd> 每一列，包括僅接收的列，都有 **may use my linked browsers**（可使用我已連結的瀏覽器），預設關閉：開啟後，該中繼的 agent 可以使用連結到此中繼的瀏覽器，而那邊它們自己的使用者仍要在卡片上逐一允許每個對話。見[瀏覽器連結](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired)。 <kbd>0.9.45 新增</kbd> 每一列還有 **run pipeline scripts for it**（為它執行管線腳本，預設關閉）：讓那台中繼的管線以此中繼的使用者身分在這裡執行 script 步驟，並呼叫此中繼的管線；它需要雙向都是 *Full*：此處對那台中繼的權限 *Full*，以及那台中繼對此中繼的權限也是 *Full*。請參閱[配對的中繼上的步驟](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired)。 |
| **This browser on your paired relays**（此瀏覽器在你配對的中繼上） | 清單 | | | <kbd>0.9.27 新增</kbd> 每個配對的中繼各有 **Sign in there**（在該處登入）和 **Turn on push there**（在該處開啟推播），都在新視窗中開啟：每個中繼都有自己的登入和自己的推播裝置。與此頁面同一台主機、但使用另一個連接埠的中繼會被標示出來：兩者共用一個登入 cookie，會互相把對方登出。 |
| **Add a relay**（新增中繼） | 文字 | 空白 | | 另一個中繼的網址。按 Enter 或 **Add**（新增）。 |
| **Token of the other relay**（另一個中繼的 token） | 密碼欄位 | 隱藏 | | 按下 **Use a different token**（使用其他 token）後，或另一個中繼不接受此中繼送出的內容時顯示。<kbd>0.9.27 新增</kbd> 貼上的位址不含 `?token=` 時需要：此中繼絕不會送出自己的 token。只使用一次，絕不保存。 |
| **Use a different token** | 按鈕 | | | 顯示 token 欄位。 |
| **Also add this relay there** | 核取方塊 | 已勾選 | | 雙向配對：另一個中繼會取得此中繼的公開位址。<kbd>0.9.27 新增</kbd> 兩邊都是 0.9.27 或更新版本時，之後每個中繼都會用自己的金鑰登入另一個。取消勾選時，配對是單向的：另一個中繼會給這個中繼一把金鑰，並把它列為 **Inbound only**。 |
| **Add** | 按鈕 | | | 配對該中繼。 |

<a id="security"></a>

## Security（安全性） <kbd>0.9.27 新增</kbd>

誰可以使用這個中繼：已登入的瀏覽器、讓多一台裝置登入的登入連結，以及中繼 token。agent 和配對的中繼無法開啟這個分頁。運作方式請見[安全性](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。 <kbd>0.9.45 新增</kbd> 管線的機密和管線資料夾也在這裡。

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Browsers signed in**（已登入的瀏覽器） | 清單 | | | 在此處有 session 的每個瀏覽器，這個瀏覽器排第一個並標示 *this browser*：名稱、何時及如何登入、最後一次出現的時間、最後的位址，或對於經由中繼主機上的 proxy 或 tunnel 連進來的瀏覽器，顯示 *this host (forwarded for …)*（本主機，轉送自 …）。每一列：**Rename**（重新命名）和 **Sign out**（登出）。見[瀏覽器 session](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#settings)。 |
| **Sign out all other browsers**（登出其他所有瀏覽器） | 按鈕 | | | 確認後，結束除了這個瀏覽器以外的每個 session。 |
| **Sign out this browser**（登出此瀏覽器） | 按鈕 | | | 確認後，結束這個瀏覽器的 session 並顯示登入框。 |
| **Make a sign-in link**（產生登入連結） | 按鈕 | | | 產生一個讓多一個瀏覽器登入的連結，只能使用一次、10 分鐘內有效，附有 **Copy**（複製）和 **Show QR code**（顯示 QR 碼）。新的連結會讓前一個失效。見[登入另一台裝置](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#another-device)。 |
| **Generate new relay token**（產生新的中繼 token） | 按鈕 | | | 先詢問，然後顯示新的中繼 token 一次，附有 **Show**（顯示）、**Save in password manager**（儲存到密碼管理器）、**Copy** 和 **Copy pairing link**（複製配對連結），以及仍需要它的配對中繼。舊 token 會立即失效。建議換新 token 期間，旁邊會有 *Recommended* 標籤。見[產生新的中繼 token](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rotate)。 |
| **Secrets**（機密） | 清單和表單 | 空 | **Name**（名稱）：一個大寫字母，後接最多 63 個大寫字母、數字或 `_`；**Value**（值）：最多 8192 個字元；最多 200 個機密 | <kbd>0.9.45 新增</kbd> 管線的 http 步驟以 `{{ secret.NAME }}` 使用的值。**Save**（儲存）會儲存名稱和值；儲存已有的名稱會替換其值。清單只顯示名稱，以及各自設定、變更和最後使用的時間；值不會再顯示。<kbd>0.9.47 新增</kbd> 每個名稱下方是你自己的描述（哪個機器人、哪個平台），最多 200 個字元的純文字：點一下即可編輯；按 Enter 或離開欄位即儲存，按 Escape 保留原本的內容，清空則刪除描述。請參閱[管線](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#file)。 |
| **Safe folders**（安全資料夾） <kbd>0.9.46 新增</kbd> | 清單和表單，欄位為 **Folder**（資料夾）、**Label**（標籤）和 **Add**（新增） | 空 | 完整路徑（在 Windows 上附磁碟機代號）；不接受網路路徑或裝置路徑、含 `.git` 段的路徑、根目錄、你的主資料夾或包含它的資料夾，也不接受中繼的資料或設定資料夾 | 這些資料夾中的刪除操作（Claude Code 會請你批准的 `rm`、`rmdir`、`Remove-Item`）在它命名的每條路徑都是嚴格位於其中之一之下的完整路徑時，執行時不會顯示 Safety check 卡片。其他所有 Safety check 都保留它的卡片。僅限 Claude、Claude API 和 DeepSeek session。參見[安全資料夾](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#safe-folders)。 |
| **Pipeline folder**（管線資料夾） | 文字 | 空：workspace 根目錄 | 一個現有資料夾的絕對路徑；在 Windows 上需有磁碟機代號或網路共用 | <kbd>0.9.45 新增</kbd> 把管線的工作限制在其中的資料夾：script 步驟、含預留位置的執行者工作資料夾和鏡像檔案必須位於其中，而不是 workspace 根目錄中。**Save** 之後會套用到之後開始的步驟；清空即回到 workspace 根目錄。由 `COPILOT_PIPELINE_ROOT` 設定時為唯讀。儲存在 `config.json` 中，名稱為 `pipelineRoot`。請參閱[管線資料夾](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder)。 |
| **Direct prompts from host scripts**（來自主機腳本的直接提示） <kbd>0.9.47 新增</kbd> | 開關 | 關 | | 讓這台機器上使用 CLI token（`oar agent-token`）的腳本以 `POST /api/message` 對 session 下提示詞，不經 `relay_tool`。這類提示詞會略過迴圈保護、跳數和速率限制、ask 模式卡片以及模型檢查，並依 session 目前的狀態排入佇列。session 自己的 agent token 仍會被拒絕。在這台機器上有 shell 的 agent 也能印出 CLI token。見[來自 agent 和腳本的提示](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#prompts)。 |

<a id="browser-link"></a>

## Browser link（瀏覽器連結） <kbd>0.9.39 新增</kbd>

把這台機器上的 OAR 瀏覽器擴充功能連結到中繼，讓 agent 能查看你在其中分享的分頁。運作方式見[瀏覽器連結](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

| 控制項 | 類型 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Agents may use linked browsers**（agent 可使用已連結的瀏覽器） | 開關 | 關 | | 儲存在中繼上。開啟時，agent 在一個對話中第一次呼叫 `browser` 仍會用卡片問你：**Allow once**（僅允許一次）、**Allow for this session**（在此 session 中一律允許）或 **No**（否）。關閉時，每次呼叫都會被拒絕。<kbd>0.9.41 新增</kbd> 分頁事件（`browser_tab_shared`、`browser_tab_unshared`）也遵循它：關閉期間，沒有 agent 能訂閱它們，關閉它會丟棄仍在此中繼上等待的事件。見[設定與卡片](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allow)。 |
| **Make a pairing code**（產生配對碼） | 按鈕 | | | 在 **Link a browser**（連結瀏覽器）底下。為擴充功能產生一組代碼，附 **Copy**（複製）；它只能用一次，有效 10 分鐘，新代碼會取代上一組。 |
| **Relay URL for the extension**（供擴充功能使用的中繼 URL） | 文字 | | | 要填進擴充功能的網址，位於 `127.0.0.1`：擴充功能只透過迴路連結。 |
| **Linked browsers**（已連結的瀏覽器） | 清單 | 空白 | | 每個已連結的瀏覽器：它的標籤、*Connected* 或 *Not connected*（已連線或未連線）、連結時間與最後出現的時間、它的擴充功能 ID，以及連線期間它分享的分頁，含網站、標題和模式：*look* 或 *debug*、*paused*。**Revoke**（撤銷）會刪除這個連結並關閉它的連線。<kbd>0.9.44 新增</kbd> 一個未連線的項目，若之後有同一個瀏覽器名稱的新配對，會顯示 *replaced*（已取代）和那次配對的時間。其他每個項目都會顯示 *Share from the copy with this ID. Another copy of the extension cannot reach agents.* 兩個名稱相同的已連線瀏覽器都在運作，兩者都不會被標記。見[連結瀏覽器](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#linking)。 |

<a id="previews"></a>

## Previews（預覽）

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Maximum live previews**（即時預覽上限） <kbd>0.9.32 新增</kbd> | 滑桿 | 8，或 `previews.maxLive` | 0 到 128 | 整個中繼同時可以運作的[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#manage)數。立即生效，不必重新啟動。調低它不會關閉任何預覽：新的預覽會被拒絕，直到運作中的預覽數降到上限以下。設為 0 時不會發布任何新的預覽。儲存後，它會優先於 `config.json` 中的 `previews.maxLive`。只有你能變更它。 |
| **Live previews**（即時預覽） | 清單 | 空白 | | 此中繼上發布的每個[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#manage)，涵蓋所有對話。每一列都有 **Open**、**Copy link** 和 **Close**，並且 <kbd>0.9.11 新增</kbd> 會顯示預覽的發布時間和上次開啟時間。中繼啟動時無法檢查的預覽會列為未提供服務。預覽不會自行過期，並且在中繼重新啟動後仍然存在；它們會一直存在，直到你關閉它們或刪除它們的對話為止。每個連結都是公開的。 |

<a id="sharing"></a>

## Sharing（分享） <kbd>0.9.11 新增</kbd>

你的[分享對話](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，以及它們的連結會顯示什麼。所有控制項都存放在中繼上，並套用到每個連結。

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Shared conversations**（已分享的對話） | 清單 | 空白 | | 每個有連結的對話，附上分享時間、上次開啟時間、開啟次數和觀看者人數。每一列：**Copy link**、**Renew link**（更新連結）、**Stop sharing**（停止分享）和 **Access log**（存取紀錄）。見[你的分享連結](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#manage)。 |
| **Store viewer IP addresses**（儲存觀看者的 IP 位址） | 開關 | On | | 新的[存取紀錄](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#access-log)項目是否保留觀看者的 IP 位址。關閉時會提議移除已儲存的位址。 |
| **Paths and file names**（路徑和檔名） | 三個選項 | Hide the path, show the file name（隱藏路徑，顯示檔名） | Show every path and file name（顯示所有路徑和檔名）；Hide the path, show the file name；Hide paths and file names（隱藏路徑和檔名） | 分享連結會顯示多少中繼主機的路徑。見[路徑和檔名](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paths)。 |

預覽需要先在中繼上設定；見 [preview](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup)。

<a id="notifications"></a>

## Notifications（通知）

[推播通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)是依裝置設定的。頁面必須透過 HTTPS（或 `localhost`）開啟，而且瀏覽器必須支援 Web Push，否則這個區段會說明為什麼無法使用。只有在沒有任何裝置把 App 開在前景時，才會傳送通知。所有控制項都存放在中繼上，每個裝置各自分開存放。

| 控制項 | 種類 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Enable push notifications on this device**（在此裝置上啟用推播通知） | 開關 | Off | | 向瀏覽器要求權限，並讓此裝置訂閱。關閉時會保留訂閱，但停止傳送。 |
| **Include conversation title**（包含對話標題） | 開關 | Off | | 在通知中加入對話的標題。 |
| **Message preview**（訊息預覽） | 下拉選單 | None (generic text)（無，通用文字） | None (generic text)；Truncated（截斷）；Full text（全文） | 通知會顯示多少訊息內容。 |
| **Preview length (characters)**（預覽長度，字元） | 數字 | 80 | 20 到 500 | 截斷預覽的長度。只在選擇 **Truncated** 時有作用。 |
| **Questions from the agent**（agent 的提問） | 開關 | On | | agent 向你[提問](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)時通知。簡短的選項（最多三個）會變成通知上的按鈕。 |
| **Turn completed**（回合已完成） | 開關 | On | | 回合結束時通知。由另一個中繼的 agent 啟動的回合，或回應中繼事件的回合，不會傳送通知。 |
| **Turn failed**（回合失敗） | 開關 | On | | 回合失敗時通知。例外情況與 **Turn completed** 相同。 |
| **Boards (plan reviews)**（看板，計畫審閱） | 開關 | On | | [計畫看板](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notifications)等待審閱時通知。 |
| **CLI went offline**（CLI 已離線） | 開關 | Off | | 中繼與 CLI 主機失去連線時通知。一律使用通用文字。 |
| **Host suspend fired or was dropped**（主機休眠已觸發或已捨棄） | 開關 | On | | 排入佇列的[主機休眠](https://github.com/oar-sh/oar/wiki/%E8%AE%93%E4%B8%BB%E6%A9%9F%E4%BC%91%E7%9C%A0-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notification)觸發或被捨棄時通知。不論 **Message preview** 怎麼設定，都會顯示它的文字。 |
| **A new browser signed in (sent even while the app is open)**（有新的瀏覽器登入，即使 App 開著也會傳送） | 開關 | On | | <kbd>0.9.27 新增</kbd> 另一個瀏覽器登入此中繼時通知，即使有裝置開著 App 也會傳送，但絕不會傳給新的瀏覽器。它有一個 **Sign it out**（將它登出）動作。見[新登入通知](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#new-signins)。 |
| **Relay on hold (its disk does not take writes) and resumed**（中繼因磁碟不接受寫入而停止接受新工作，及恢復） | 開關 | On | | <kbd>0.9.46 新增</kbd> 中繼進入儲存保護（每 15 分鐘最多一次）以及恢復時通知。見[中繼停止接受新工作](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#storage-hold)。 |
| **Queued relay restart waited its maximum time**（排入佇列的中繼重新啟動已等待最長時間） | 開關 | On | | <kbd>0.9.13 新增</kbd> 排入佇列的中繼重新啟動已等待了 [**Ask after a queued relay restart has waited**](#relays) 所設定的時間、並詢問該怎麼做時通知。不論 **Message preview** 怎麼設定，都會顯示它的文字。 |
| **Devices**（裝置） | 清單 | 空白 | | 每個已訂閱的裝置，以及它的上次傳送時間。每一列：**Rename**（重新命名）和 **Revoke**。 |

在此裝置啟用之前，事件開關和內容控制項都會停用。

<a id="bots"></a>

## Bots（機器人） <kbd>0.9.42 新增</kbd>

此中繼的 [Telegram 機器人](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，每個機器人一張卡片。這裡的一切都儲存在中繼上；機器人的權杖存放在中繼的機密檔案中。

| 控制項 | 類型 | 預設值 | 範圍或選項 | 作用 |
|---|---|---|---|---|
| **Bot token**（機器人權杖）、**Add bot**（新增機器人） | 密碼欄位、按鈕 | 空白 | `<digits>:<secret>` | 用權杖新增一個機器人。中繼會向 Telegram 驗證權杖；權杖不會再顯示，欄位會立即清空。 |
| **Name (optional)**（名稱，選填） <kbd>0.9.43 新增</kbd> | 文字 | 空白：機器人在 Telegram 中的名稱 | 最多 60 個字元 | 你為機器人取的名稱，位於 **Bot token** 下方。保持空白時，機器人會使用在 BotFather 中設定的名稱，否則使用它的使用者名稱。在 0.9.43 之前，表單的第一個欄位是 **Name**。 |
| **Make a start code**（產生啟動碼） | 按鈕 | | | 產生一個只能用一次、10 分鐘內有效的代碼，附上它的 `t.me` 連結，用來[連結你的聊天](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#link)。已連結的機器人會改為顯示 **Unlink chat**（解除聊天連結）。 |
| 輪詢狀態、**Restart polling**（重新開始輪詢） | 狀態列、按鈕 | | | 機器人是否在輪詢 Telegram；輪詢停止時會說明原因和起始時間。 |
| **Forward urgent cards**（轉發緊急卡片） | 開關 | 開 | | agent 標為緊急的提問。見[機器人會傳送什麼](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#notices)。 |
| **Forward all ask cards**（轉發所有提問卡片） | 開關 | 關 | | agent 向你提出的每個提問。 |
| **Forward errors**（轉發錯誤） | 開關 | 關 | | 失敗的回合和已停止的 worker。 |
| **Skip while the app is open**（App 開啟時略過） | 開關 | 關 | | OAR 在瀏覽器中開啟時不傳送任何內容。 |
| **Linked sessions**（已連結的 session） <kbd>0.9.47 新增</kbd> | 選項清單 | **Every reply**（每則回覆） | **Every reply**、**Agent decides**（由 agent 決定） | 每個連結到機器人的 session 一列：該 session 傳送什麼。見[連結模式](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#link-mode)。 |
| **Switch to webhook**（切換到 webhook）、**Switch to polling**（切換到輪詢） | 按鈕 | 輪詢 | | 見 [webhook 模式](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#webhook)。 |
| **Replace token**（替換權杖） | 按鈕 | | | 在 BotFather 撤銷後機器人的新權杖；聊天維持連結。 |
| **Remove bot**（移除機器人） | 按鈕 | | | 確認後刪除機器人、它的權杖和它的連結。 |

<a id="features"></a>

## Features（功能）

**Features** 分頁已在 0.9.28 移除。它的開關 **Session worker routing**（Session worker 路由）、**Continuation answer routing**（接續回覆路由）和 **Generated-image continuity**（生成圖片連續性）一律開啟：每個對話都有自己的 [worker 處理程序](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#worker)，對提問的回答會與提問所屬的對話、接續和 worker 比對，而 [**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image-edit)（編輯此圖片）一律存在。保留用的 **Worker fallback restart**（Worker 備援重新啟動）原本就沒有作用，也一併移除。

你先前儲存的值、`COPILOT_REMOTE_…` 變數，以及 `config.json` 中的 `features` key 都會被忽略。原本把某個開關設為關閉的中繼，會以開啟的狀態執行，並在啟動時於記錄中說明一次。更新前載入的頁面，在你重新載入之前，會在它的 Features 分頁中顯示 *Failed to load feature flags from the relay.*。見[環境變數](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#flags)。

<a id="restart"></a>

## 哪些變更需要重新啟動

| 變更 | 生效時機 |
|---|---|
| **Loop guard** <kbd>0.9.28 新增</kbd> | 立即生效，對已在進行的計數也一樣。 |
| **Relogin**、**Logout**、**Sign in**、**Sign out** | 適用於新的 session。執行中的 Claude 或 Grok session 會保留先前的帳戶，直到它們的 worker 重新啟動。 |
| **Max turn duration**、**Background task timeout** | 立即生效，不需要重新啟動。執行中的 worker 會在下一則訊息時採用新的逾時。 |
| **Commit attribution** | 在執行中的 Claude、Claude API 或 DeepSeek session 的下一則訊息時生效。 |
| 新的 **DeepSeek API key**（DeepSeek API 金鑰） <kbd>0.9.17 新增</kbd> | 執行中的 DeepSeek worker 會被停止，即使正在回合中也一樣，它們的下一則訊息會以新的金鑰啟動它們。 |
| 新的 **Claude API key**（Claude API 金鑰） <kbd>0.9.18 新增</kbd> | 執行中的 Claude API worker 會被停止，即使正在回合中也一樣，它們的下一則訊息會以新的金鑰啟動它們。 |
| **Enable … for New Chat**（為新對話啟用 …）、金鑰 | 適用於新的對話。尚未傳送訊息的對話會如何處理，請見各供應商的頁面。 |
| **Update** | 沒有回合執行時，中繼會自行重新啟動。 |
| 其他所有設定 | 立即生效。 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/reference/settings/">oar.sh/zh-tw/docs/reference/settings/</a> 的副本。在此處所做的變更會被覆寫。</sub>
