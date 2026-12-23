<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OAR-documentation) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-Dokumentation-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Documentaci%C3%B3n-de-OAR-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Documentation-d%E2%80%99OAR-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%96%87%E6%A1%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

OAR 是一個自架的中繼，讓你從任何瀏覽器操控自己機器上的 coding agent。這些頁面說明它如何運作，並提供它的指令、設定與 agent 工具的精確參考資料。

<a id="start-here"></a>

## 從這裡開始

- [安裝](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：把 `oar` 指令裝到你的機器上。
- [首次執行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：完成設定、啟動中繼並登入。
- [供應商一覽](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：OAR 能執行哪些 agent，以及各自需要什麼。
- [開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：逐欄說明 New chat（新對話）對話框。
- [Agent 協作](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：彼此啟動、互傳訊息、互相監看的 agent。
- [疑難排解](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)：初步排查步驟，以及依症狀分類的修正方法。

<a id="sections"></a>

## 章節

- **[入門](https://github.com/oar-sh/oar/wiki/%E5%85%A5%E9%96%80-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 安裝 OAR、啟動中繼、在瀏覽器中開啟它並讓它持續執行——從第一個指令到第一個對話。
- **[供應商](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 可以執行的八種 agent——GitHub Copilot、OpenAI（含 OpenAI Image）、Claude、Claude API、Claude Cloud、Cursor、Grok 和 DeepSeek——每一種如何設定，以及它們有何不同。
- **[Session](https://github.com/oar-sh/oar/wiki/Session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 中的對話從頭到尾——開始對話、中繼模式、回合與佇列、重新啟動、對話清單與它的 session 群組、封存與壓縮。
- **[在對話中](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%B0%8D%E8%A9%B1%E4%B8%AD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 在 OAR 中與 agent 協作——追蹤回合、導正它、回答提問、計畫、背景工作、輸入區和對話紀錄。
- **[檔案與預覽](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 在 OAR 中瀏覽 workspace、檢視檔案、審閱 Git 變更，以及為 agent 建置的成果發布網頁預覽。
- **[Agent 協作](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 中的 agent 如何與其他 session 協作——在同一個中繼上分派部分任務、跨配對的中繼協作，以及監看 session。
- **[管線](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 中的管線——管線是什麼、Pipelines 檢視和編輯器、檔案概要、開始執行和執行授權、查看執行並回覆擱置、開關、在配對的中繼上呼叫管線、圖片步驟、管線自己的腳本、管線資料夾，以及 agent 工具。
- **[用量與上下文](https://github.com/oar-sh/oar/wiki/%E7%94%A8%E9%87%8F%E8%88%87%E4%B8%8A%E4%B8%8B%E6%96%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 你的供應商方案和餘額還剩多少、對話的上下文視窗有多滿，以及 OAR 對這兩者顯示些什麼。
- **[裝置](https://github.com/oar-sh/oar/wiki/%E8%A3%9D%E7%BD%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 從手機或第二台電腦使用 OAR——把它安裝成 App、推播通知、外觀，以及讓主機休眠。
- **[遠端存取與安全性](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E5%AD%98%E5%8F%96%E8%88%87%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 從你的網路外部連到你的中繼——中繼 token、tunnel 和反向 proxy——以及這樣做時會暴露什麼。
- **[安全性](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 誰可以在中繼上做什麼——agent token、瀏覽器 session 與登入連結、只以雜湊保存的中繼 token、配對中繼各自的金鑰，以及這些防護的限制。
- **[更新](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: 中繼如何得知新的 OAR 版本並安裝它——需要你自行開啟的更新檢查、Update 按鈕、oar update、通道，以及更新不會動到的東西。
- **[參考資料](https://github.com/oar-sh/oar/wiki/%E5%8F%83%E8%80%83%E8%B3%87%E6%96%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 的精確查詢資料——它提供給 agent 的工具，以及每個動作、參數、限制和錯誤。
- **[疑難排解](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)**: OAR 無法正常運作時從哪裡開始：oar status 和 oar doctor、記錄、重新啟動 session 或中繼，以及一張從症狀對應到解法的表格。

<a id="about-these-pages"></a>

## 關於這些頁面

- 這些頁面說明的是最新版本，也就是頂端列 **Docs**（文件）旁顯示的版本。像 <kbd>0.9.10 新增</kbd> 這樣的徽章標示某項功能從哪個版本開始提供。
- OAR 能執行八家供應商的 agent：GitHub Copilot、OpenAI（含 OpenAI Image）、Claude、Claude API、Claude Cloud、Cursor、Grok 和 DeepSeek。各頁面說明對所有供應商都相同的部分，並在有差異的地方附上**依供應商**表格。
- 按鈕與設定的名稱一律照 App 顯示的樣子書寫，例如 **Settings → Relays**（設定 → 中繼）。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/">oar.sh/zh-tw/docs/</a> 的副本。在此處所做的變更會被覆寫。</sub>
