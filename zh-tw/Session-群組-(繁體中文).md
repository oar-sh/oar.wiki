<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Session-groups) · [Deutsch](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

當 agent 啟動其他 session 時，對話清單可能會塞滿一堆彼此相關的列。OAR 會把它們放在一起：此中繼上的 agent 用 [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#create-session) 工具啟動的 session，會放在啟動它的 session 之下的群組中，或放在那個 session 已經所在的群組中。<kbd>0.9.16 新增</kbd> agent 也可以為它啟動的 session 指定一個既有的群組，並把 session 移入或移出群組，在此中繼或配對的中繼上都可以。<kbd>0.9.34 新增</kbd> 經你許可，它也可以建立新的群組。你可以手動建立群組、為群組命名，並把 session 移入和移出。

群組只改變清單的外觀。群組中的每個 session 仍是獨立的對話，有自己的 worker、歷史記錄和選單。

<a id="look"></a>

## 群組的樣子

- **標題列**是啟動其他 session 的那個 session。你手動建立的群組，或啟動者已被封存或刪除的群組，則改為顯示一行群組名稱。<kbd>0.9.21 新增</kbd> 名稱下方會說明群組上次活動的時間和它有幾個 session，例如 `14:02 · 4 sessions`。
- **成員**縮排顯示在標題列下方。
- 標題列上的**摺疊箭頭 ›** 可展開和收合群組。群組展開時，它會朝下。0.9.21 之前，它是 ▾ 或 ▸。
- 標題列上的**標籤**彙總成員的狀態，例如：

```text
3 · 1 waiting for you, 2 running
```

第一個數字是 session 的數量。其餘部分列出有幾個在等你回答、有幾個正在執行，以及有幾個失敗（如果有的話）。<kbd>0.9.21 新增</kbd> 在顯示群組名稱的那一行上，名稱已經算出 session 的數量，所以標籤只顯示在等待、正在執行或失敗的數量；這些都沒有時，就不顯示標籤。

<kbd>0.9.21 新增</kbd> **群組的名稱**會帶有其 session 的顏色，就像[對話標題](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#colours)一樣：

| 顏色 | 時機 |
|---|---|
| 紅色 | 群組中有 session 在等你。 |
| 亮綠色 | 有 session 正在工作。 |
| 深綠色 | 有 session 閒置，而且它的 session 處理程序已就緒。 |
| 一般文字 | 以上皆非。 |

以第一個符合的為準。

從未重新命名的群組會顯示啟動者的標題。

<a id="folding"></a>

## 摺疊

只要群組中有東西正在執行或在等你，群組就會保持展開。其中的一切都結束後，它會自行收合，除非你曾自己展開或收合它：瀏覽器會記住你的選擇，並以你的選擇為準。

篩選條件作用期間，每個群組都會保持展開，所以符合的項目絕不會被藏起來。

<kbd>0.9.21 新增</kbd> 群組中有 session 開啟時，你也可以收合這個群組。在你開啟另一個 session 之前，那個 session 會一直顯示在收合的標題列下方；開啟收合群組中的成員，也不會讓群組展開。0.9.21 之前，包含目前開啟之對話的群組一律保持展開。

當某個成員在等待[提問或核准](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)的回答時，標籤會顯示這一點，群組收合時也一樣。點一下標籤就會開啟那個成員。

<a id="fold-all"></a>

### 全部摺疊 <kbd>0.9.21 新增</kbd>

清單中有群組時，**Filter conversations…**（篩選對話…）所在的那一列會有一個全部摺疊按鈕。只要有群組展開，它就顯示 **➖**，工具提示為 **Fold all groups**（摺疊所有群組），按下會收合每個群組。全部收合後，它顯示 **➕**，工具提示為 **Unfold all groups**（展開所有群組），按下會再把它們全部展開。對每個群組來說，這都算是你自己的選擇；篩選條件作用期間，它會呈灰色。

即時清單和[已封存的檢視](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#archive)各自保留摺疊狀態：在其中一個全部摺疊，另一個會維持原樣。

<a id="order"></a>

## 順序

群組在清單中就像單一列一樣，依最新的活動排序。任何成員有活動，都會讓整個群組移到最上方。在群組內，成員會維持你設定的順序（見[移動列](#moving)）。

<kbd>0.9.17 新增</kbd> 加入你手動排序過之群組的 session 會排在最前面，就在標題列正下方：包括 agent 在群組中啟動的 session，以及透過選單或由 agent 移入的 session。以前它會被加在最後面。你為其他成員設定的順序會保留，而你下一次拖曳時，會依你看到的順序重新為成員編號。在沒有人排序過的群組中，成員依最新的活動排序，所以新的 session 本來就會在最上方。

<a id="head-menu"></a>

## 標題列的選單

在標題列上按右鍵，或在手機上長按它。除了[列選單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#menu)本身的項目之外，它還有：

| 項目 | 作用 |
|---|---|
| **Archive group (N)**（封存群組，N） | 確認後封存群組中的 N 個 session。仍在工作的成員會被保留，並在通知中列出名稱；請先停止它們。見[封存](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#archive)。 |
| **Stop all running (N)**（停止所有執行中的 session，N） | 確認後停止群組中每個執行中的回合和背景任務。每個 session 會在它的下一個安全點停止。沒有 **Stop**（停止）按鈕的任務會列出名稱；請在那裡使用 **Kill session**（強制結束 session）。 |
| **Rename group**（重新命名群組） | 為群組取一個自己的名稱，最多 60 個字元。 |
| **Dissolve group**（解散群組） | 確認後結束群組。其中的 session 會保留，成為單一列。 |
| **Attach to project…**（連結到專案…） | <kbd>0.9.35 新增</kbd> 把群組連結到此中繼的一個專案。之後側邊欄會在群組名稱下顯示專案的進度；點一下它會開啟專案頁面。請參閱[專案](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#group)。 <kbd>0.9.45 新增</kbd> 群組中的 session 會顯示在其頁面的 **Running now** 中。清單也包含允許此中繼連結的配對的中繼的專案（兩台都是 0.9.45 或更新的版本）；此時群組列會顯示 *on* 和那台中繼的名稱，並在這裡開啟從那裡載入的專案頁面。與那台中繼的配對不再存在時，會變暗並顯示 *its relay is not paired*。 |
| **Detach from …**（解除與 … 的連結） | <kbd>0.9.35 新增</kbd> 解除群組與該專案的連結，每個已連結的專案一個項目。 <kbd>0.9.45 新增</kbd> 也可以從配對的中繼的專案中解除，但與那台中繼的配對已不再存在的除外。 |

<a id="menu"></a>

## 加入與移動 session

每一列的選單都有群組相關的項目：

| 列 | 項目 |
|---|---|
| 單一 session | **Add to group…**（加入群組…）：選擇一個群組，或在 **New group**（新增群組）下輸入名稱來建立一個。 |
| 群組中的 session | **Move to another group…**（移至其他群組…）、**Remove from group**（從群組移除），成員另外還有 **Move up**（上移）和 **Move down**（下移）。 |

對話 [`︙` 選單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#menu)中的 **🧩 Session group…**（Session 群組…）會為開啟的對話開啟同一個選擇器。

<a id="moving"></a>

## 移動列

把 session 拖進群組、拖出群組，或拖到群組內的另一個位置。你設定的順序會保留，之後加入的 session 會排在最前面（見[順序](#order)）。把一個單一 session 放到另一個單一 session 的中間，兩者就會組成一個新群組。

- **使用滑鼠時**，拖曳該列。
- **在手機上**，長按該列直到它浮起，然後移動手指來拖曳它。沒有移動的長按會在手指放開時開啟該列的選單。
- **使用鍵盤時**，使用成員選單中的 **Move up** 和 **Move down**。

在已封存的檢視中、篩選條件作用期間，或在群組本身的名稱列上，列都無法移動。在這些地方，長按會在你仍按住時開啟選單。

<a id="agents"></a>

## Agent 看到什麼

[`list_sessions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#list-sessions) 會列出每個 session 所在的群組，而 [`read_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#read-session) 會加上群組的其他成員，以及每個成員正在做什麼。

<kbd>0.9.16 新增</kbd> [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#relay-info) 會列出中繼的群組，附上它們的 id、名稱和 session 數量，但不包含成員的標題。<kbd>0.9.32 新增</kbd> 它會列出最近有活動的 15 個群組，搭配 `verbose: true` 則全部列出。此中繼上的 agent 看得到它們，你與此中繼配對的中繼上的 agent 也看得到。有了這份清單，agent 就能把 session 直接啟動到既有的群組中：[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#create-group) 接受 `group`，也就是群組的 id 或名稱，不分大小寫。[核准卡片](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approval)會指出群組。符合兩個群組的名稱會被拒絕，不存在的 id 也一樣；不會建立任何 session。

<kbd>0.9.34 新增</kbd> 在那裡還不是群組的名稱，只有在你允許 agent 建立 session 群組時才會建立群組：在 **Settings → Relays → Agent sessions**（設定 → 中繼 → Agent session）中 **Create session groups**（建立 session 群組）設為 **Always allow**（一律允許）、先前在該對話中回答過 **Allow for this session**（在此 session 中一律允許），或 agent 回合上的卡片，附有 **Allow once**（僅允許一次）、**Allow for this session**、**Always allow** 和 **No**（否）。沒有你的許可，什麼都不會被建立或啟動，agent 會得知原因。執行較舊 OAR 的配對的中繼不會為 agent 建立群組：session 會在不屬於任何群組的情況下啟動，agent 會收到說明。請參閱 [agent 與 Session 群組](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#groups)。從 0.9.27 到 0.9.33，不存在的群組不會讓呼叫失敗：session 在不屬於任何群組的情況下啟動，agent 會被告知要通知你。0.9.27 之前這會被拒絕。

| agent 的新 session | 放入的位置 |
|---|---|
| 在此中繼上，沒有 `group` | 啟動它的 session 所在的群組，或以該 session 為標題列的新群組 |
| 在配對的中繼上，沒有 `group` | 不放入群組 |
| 有 `group` | 指定的群組，在任一個中繼上；<kbd>0.9.34 新增</kbd> 新的群組只有經你許可才會建立 |

<kbd>0.9.16 新增</kbd> agent 可以用 [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#update-session) 把 session 移入群組（依 id 或名稱），或用 `"none"` 把它移出。<kbd>0.9.34 新增</kbd> 新名稱只有經你許可才會建立群組，同上；沒有許可就什麼都不會改變。從 0.9.27 到 0.9.33，新名稱會被拒絕；在 0.9.27 之前，新名稱會建立新群組。移動不是由 agent 自己的對話所啟動的 session，每個對話需要你按一次 **Allow**（允許）。

- **你建立的群組絕不會被 agent 移除。** 當 agent 移出它的最後一個 session 時，群組會以 **group · empty**（群組 · 空）的樣子留在清單中。從它的選單重新命名或解散它（按右鍵，或在手機上長按）；沒有任何東西會自行移除它，agent 也仍然可以指定它。
- **agent 啟動 session 時形成的群組**，在變空後就會消失，<kbd>0.9.34 新增</kbd> agent 經你許可建立的群組也一樣。

重新命名、解散和重新排列群組，仍由你決定。<kbd>0.9.34 新增</kbd> agent 只有經你許可才會建立群組；從 0.9.27 到 0.9.33，只有你能建立群組。

<a id="by-provider"></a>

## 依供應商

不同供應商之間沒有差異。任何 session 都可以在群組中，而任何供應商上擁有 [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 工具的 agent，都會把它啟動的 session 放進群組。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/sessions/session-groups/">oar.sh/zh-tw/docs/sessions/session-groups/</a> 的副本。在此處所做的變更會被覆寫。</sub>
