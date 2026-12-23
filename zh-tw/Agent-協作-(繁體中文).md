<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agents-working-together) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agents-im-Zusammenspiel-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Agentes-que-trabajan-juntos-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

OAR 中的 agent 不必單打獨鬥。經你允許，它可以啟動其他 session 並把部分任務交給它們、和你另一個[中繼](https://oar.sh/zh-tw/docs/agents-together/remote-relays/)上的 session 對話，以及[監看 session](https://oar.sh/zh-tw/docs/agents-together/watching-sessions/)，在其中某個 session 需要什麼時被喚醒。<kbd>0.9.16 新增</kbd> 它也可以讓中繼[稍後送出提示](https://oar.sh/zh-tw/docs/agents-together/scheduled-prompts/)，送一次或反覆送出，並在重新啟動後保留；還可以[向你提問而不必等待](https://oar.sh/zh-tw/docs/agents-together/questions/)回答。
<kbd>0.9.45 新增</kbd> agent 也可以建立並執行[管線](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：按固定步驟進行、由中繼自己推進的工作。

這一切都透過同一個 agent 工具 [`relay_tool`](https://oar.sh/zh-tw/docs/reference/agent-tools/remote-relay/) 進行。這裡的頁面從你的角度說明這些功能：如何啟用、你會被問到什麼，以及你會看到什麼。工具的頁面則列出確切的動作與限制。

- **[Agent session](https://oar.sh/zh-tw/docs/agents-together/agent-sessions/)**: 讓 agent 在同一個中繼上啟動並使用其他 session——啟用方式、核准卡片、規則，以及你會看到什麼。
- **[遠端中繼](https://oar.sh/zh-tw/docs/agents-together/remote-relays/)**: 配對 OAR 中繼，讓一個中繼上的 agent 能在另一個中繼上工作——配對、用提及解鎖中繼、agent 在那裡可以做什麼、限制，以及你會看到什麼。
- **[監看 session](https://oar.sh/zh-tw/docs/agents-together/watching-sessions/)**: 讓 agent 監看其他 session，並在某個 session 提問、失敗、回覆或沉寂時被喚醒——什麼會喚醒它、核准卡片、頻率控制與有效期間。
- **[排程提示](https://oar.sh/zh-tw/docs/agents-together/scheduled-prompts/)**: 讓 agent 請中繼稍後傳送提示，一次或每 N 分鐘一次，送進它自己的對話或另一個 session，並在重新啟動後保留。包括設定、迴圈保護、你會看到什麼，以及排程何時結束。
- **[提問與 Inbox](https://oar.sh/zh-tw/docs/agents-together/questions/)**: 讓 agent 向你提問，並在等待期間繼續工作——ask 卡片、以中繼事件傳回你的回答、代其他 session 提問、計畫草稿、跨配對的中繼提問，以及列出所有等你回答之問題的 Inbox。
- **[Agent 之間的訊息](https://oar.sh/zh-tw/docs/agents-together/agent-notes/)**: agent 彼此傳送的提示在對話中看起來如何——從徽章到摺疊的註記列——以及接收的 agent 看到什麼。
- **[瀏覽器連結](https://oar.sh/zh-tw/docs/agents-together/browser-link/)**: 讓 agent 查看你在自己的 Chrome 中分享的分頁 - 連結 OAR 瀏覽器擴充功能、設定與卡片、look 與 debug 模式、截圖，以及配對的中繼。
- **[專案](https://oar.sh/zh-tw/docs/agents-together/projects/)**: 在 OAR 中維護一份由里程碑和切片組成、由 agent 逐步完成的計畫，適用於此中繼和配對的中繼——專案檢視、匯入專案、專案頁面及其篩選和重新排序、在頁面上變更專案、配對的中繼的專案頁面、移動切片、merged 標記、專案的用量和警告、常設規則、搬移專案、暫停專案，以及 agent 能做什麼。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/agents-together/">oar.sh/zh-tw/docs/agents-together/</a> 的副本。在此處所做的變更會被覆寫。</sub>
