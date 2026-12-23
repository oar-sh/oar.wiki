<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Sessions) · [Deutsch](https://github.com/oar-sh/oar/wiki/Sessions-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

一個 session 就是與一個 agent 的一段對話：你用一個供應商和一個工作資料夾開始它，傳送提示給它，它會保留自己的歷史記錄，直到你封存或刪除它為止。這些頁面會跟著一個 session 走過它的一生。

- **[開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 逐欄說明 New chat 對話框：供應商、模型、reasoning effort、工作資料夾、Claude Cloud 儲存庫，以及開始時會發生什麼。
- **[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 四種中繼模式（ask、plan、agent、autopilot）決定 agent 能多自由地行動，以及何時詢問你。說明在哪裡選擇模式，以及各供應商如何執行它。
- **[回合與佇列](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 什麼是回合、回合期間傳送的訊息如何排入佇列、OAR 如何判定回合卡住、每一種逾時及其預設值，以及失敗的回合提供哪些選項。
- **[重新啟動與繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 中是什麼讓對話持續存在、Kill session 與中繼重新啟動如何運作、重新啟動會保留和失去什麼，以及各供應商如何繼續。
- **[對話清單](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 側邊欄的對話清單：每一列顯示什麼、如何找到對話、列選單、封存、刪除，以及中繼匯入的 Copilot session。
- **[Session 群組](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 如何把 agent 啟動的 session 歸到啟動它們的 session 之下、群組的標題列、名稱和標籤顯示什麼、摺疊、群組選單，以及用拖放或鍵盤移動列。
- **[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: /compact 會做什麼、Claude 和 Copilot 如何自行壓縮很長的對話、自動壓縮視窗設定，以及哪些內容會保留。
- **[用量上限暫停](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 當 Claude 方案的用量上限擋下回合時，OAR 會怎麼做——暫停、橫幅、Resume now 與 Cancel，以及達到上限前的警告。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/sessions/">oar.sh/zh-tw/docs/sessions/</a> 的副本。在此處所做的變更會被覆寫。</sub>
