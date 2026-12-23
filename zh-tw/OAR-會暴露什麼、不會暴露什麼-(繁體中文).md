<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) · [Deutsch](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

本頁把 OAR 會暴露什麼、不會暴露什麼集中在一個地方說明。每一項事實都有它主要所在的頁面；每一節最後都會連到那裡。簡單來說：中繼以你的身分行事，中繼 token 就是對它的完全控制權，而你建立的少數幾種連結是刻意公開的。<kbd>0.9.27 新增</kbd> 誰持有哪一種憑證，以及 agent 不能做什麼，請見[安全性](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="trust"></a>

## 信任模型

中繼以某個作業系統使用者的身分執行，它的 agent 也以該使用者的身分、帶著該使用者的權限執行。凡是你能在這台機器上做的事，都可以要求 agent 去做。沒有任何東西會限制 agent 的 shell。agent 可以讀取資料庫（其中有供應商金鑰和配對中繼的憑證），以及各供應商的登入檔案。<kbd>0.9.27 新增</kbd> 它再也找不到中繼 token：中繼只保存 token 的雜湊，並給每個 session 一個自己的 [agent token](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agent-tokens)，它無法回答你的卡片，也無法變更設定和配對。中繼 token 能完全控制中繼，因此也能控制它的 agent 能做的事：持有它的人就能讓 agent 在主機上執行指令。OAR 擴大了這些 agent 能觸及的範圍，但沒有加上任何沙箱；見[這些防護的限制](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#not-closed)。

唯一的例外是 Claude Cloud：它的 agent 在 Anthropic 的沙箱中處理 GitHub 儲存庫的複本，而不是在你的機器上工作（見[什麼會離開你的機器](#leaves)）。

<a id="touch"></a>

### Agent 可以碰觸什麼

工作資料夾是 agent 工作的地方，但它不是一道牆。以下是 OAR 會強制執行和不會強制執行的事：

| OAR 會強制執行 | OAR 不會強制執行 |
|---|---|
| `workspaceRootAllowList` 會限制對話可以在哪些資料夾中開始，以及可以用 [**Change CWD**](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#change-cwd)（變更工作資料夾）移到哪些資料夾。未設定時，任何現有的資料夾都允許。 | 沒有任何東西會把 agent 的 shell 限制在工作資料夾中。凡是中繼的使用者能讀寫的地方，它都能讀寫。 |
| 中繼模式告訴 agent 可以多自由地行動。有些供應商會強制執行其中一部分：GitHub Copilot 和 OpenAI 在 *plan* 中會拒絕任何非唯讀的動作，在 *ask* 中會先詢問你。 | Claude，以及 <kbd>0.9.17 新增</kbd> DeepSeek，在所有模式中執行每個工具時都不會詢問你，<kbd>0.9.22 新增</kbd> 但 Claude Code 標記為只能由本人核准的呼叫，以及 <kbd>0.9.27 新增</kbd> 在每種模式中對它標記為敏感之檔案的編輯除外，這些會在 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#safety-check)（安全檢查）上等待。Grok 的權限請求全部都會被核准。 |
| <kbd>0.9.45 新增</kbd> 設定了[管線資料夾](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder)時，管線的 script 步驟、含預留位置的執行者工作資料夾和鏡像檔案必須位於其中，否則必須位於 workspace 根目錄中。只有你能設定它。 | 管線資料夾限制的是步驟的工作資料夾，而不是其程式或程式的行為；腳本以中繼的使用者身分執行。session、檔案瀏覽器和預覽仍使用 workspace 根目錄。 |
| [靜態預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#static)只能提供工作資料夾內的資料夾。 | 允許清單不會檢查 **Default**（預設）資料夾，也不會限制你能瀏覽的內容。 |

詳情：[限制對話可以從哪裡開始](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allow-list)、[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#by-provider)和 [Agent 與 token](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents)。

<a id="public"></a>

## 不登入也能存取的內容

凡是讀取或變更你的對話、檔案、設定或 agent 的東西，都需要中繼 token 或中繼發出的憑證。以下是例外：

| 項目 | 暴露什麼 | 如何關閉 |
|---|---|---|
| 登入頁面和靜態 App | 網頁 App 和它的登入框。其中不含你的任何資料。 | 無法關閉。讓中繼不要連上網際網路（`localhostOnly`），或在它前面加上存取規則。 |
| 分享連結（`/shared/…`） | 對話的對話紀錄，唯讀，並附上每則訊息使用的模型。中繼主機的路徑會被[過濾](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paths)（預設只顯示檔名），你[隱藏](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#hide)的訊息不會送出。每次開啟都會被[記錄](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#access-log)。 | 在 **Settings → Sharing**（設定 → 分享）中按 **Stop sharing**（停止分享）或 **Renew link**（更新連結），或刪除對話。之後舊位址只會回應單純的 404。連結永遠不會過期。 |
| 管線 webhook（`/api/pipelines/hooks/…`） | <kbd>0.9.45 新增</kbd> 以 JSON 本文作為輸入，啟動其[管線](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#running)的一次執行；本文最多 256 KB，每個 hook 每分鐘最多 30 次。需要在 `X-OAR-Hook-Secret` 標頭中附上 hook 的機密：機密錯誤或缺少、未知的 hook，以及管線檔案未宣告的 hook，都會得到同樣的空白 `401`。 | 在管線的 **Triggers**（觸發條件）分頁中建立 hook 之前不存在；**New secret**（新機密）會替換機密，**Delete…**（刪除…）會結束 hook。 |
| 預覽連結 | 被預覽的 dev server 或資料夾。連結中的隨機 token 是它唯一的保護。 | **Close**（關閉）預覽，或執行 `/preview close`。在你設定之前，預覽通道是關閉的。預覽在中繼重新啟動後仍然存在，直到你關閉它或刪除它的對話時才會結束。 |

中繼前方的 Cloudflare Access 應用程式也會擋住分享連結的觀看者，除非放行 `/shared/*` 和 `/api/shared/*`，而這會刻意讓這兩個路徑公開（[Cloudflare Access](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#access)）。

詳情：[你的分享連結](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#manage)、[觀看者會看到什麼](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#viewer)、[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)和[哪些需要 token](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#table)。

<a id="signed-in"></a>

## 已登入的瀏覽器能存取什麼

已登入的瀏覽器可以開啟中繼上的每個對話，而且能使用檔案瀏覽器。在 Linux 和 macOS 上，磁碟機根目錄會提供中繼的使用者能讀取的任何檔案，不論是否在工作資料夾內。重新命名和刪除會在該使用者有寫入權限的任何地方生效，而且刪除不會移到垃圾桶。在 Windows 上，瀏覽器僅限於中繼列出的磁碟機。顯示 agent 圖片的媒體路由也是一樣：它會提供中繼的使用者能讀取的任何絕對路徑，但只提供給帶有 token 或瀏覽器 session cookie 的請求。

詳情：[檔案瀏覽器](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E7%80%8F%E8%A6%BD%E5%99%A8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#drives)、[圖片與媒體](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#limits)。

<a id="secrets"></a>

## 機密

| 機密 | 存放位置 |
|---|---|
| 中繼 token | <kbd>0.9.27 新增</kbd> 只存放它的雜湊，位於資料目錄的 `relay-secrets.json`，只有擁有者能存取。請把 token 保存在你的密碼管理器中。瀏覽器持有自己的 session，agent 持有 agent token，都絕不是中繼 token。 |
| Cloudflare tunnel token | `config.json`（`cloudflaredTunnel.token`）或環境中。 |
| OpenAI、Cursor、<kbd>0.9.17 新增</kbd> DeepSeek 和 <kbd>0.9.18 新增</kbd> Claude API 的金鑰 | 資料庫。它們絕不會傳送給瀏覽器。每個金鑰只會到達它自己供應商的 worker；DeepSeek 金鑰只會為了送往 DeepSeek 基礎 URL 而離開這台機器，Claude API 金鑰則只會送往 `https://api.anthropic.com`。 |
| 配對中繼的金鑰，或早於 0.9.27 之中繼的 token | 資料庫。它絕不會傳送給瀏覽器或 agent。金鑰只能開啟那裡的中繼路由。中繼保存後又刪除的 token，可能仍然可以在資料庫的閒置頁中讀到，直到 SQLite 重新使用它們為止。 |
| 分享連結 token、推播金鑰 | 資料庫。 |
| 管線機密 | <kbd>0.9.45 新增</kbd> 以明文存放在資料庫中，沒有加密；在 **Settings → Security → Secrets**（設定 → 安全性 → 機密）中設定，之後不會再顯示。只有 http 步驟會填入它們，它們不會離開中繼。agent 和配對的中繼無法設定、讀取或列出它們，但 agent 可以讀取資料庫。請參閱[管線](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#pipelines)。 |
| Claude、Grok 和 GitHub Copilot 的登入 | 各供應商在這台機器上自己的資料夾（`~/.claude`、`~/.grok`、Copilot CLI 的登入）。OAR 不儲存其中任何一個。DeepSeek 對話不使用其中任何一個。<kbd>0.9.18 新增</kbd> Claude API 對話共用 Claude 資料夾，但以已儲存的金鑰執行，而不是用登入。 |
| 中繼環境中的 Claude 登入 token（`CLAUDE_CODE_OAUTH_TOKEN`） | <kbd>0.9.17 新增</kbd> 在每個平台上都只交給 Claude 和 Claude Cloud 的 worker。以前其他 worker 也可能拿到它。 |
| 中繼環境中的 Anthropic 金鑰或 token（`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`） | <kbd>0.9.17 新增</kbd> 不交給任何 worker。以前每個 worker 都會拿到它，而且 Claude 對話會用它執行，而不是用 Claude 登入。<kbd>0.9.18 新增</kbd> 以訂閱執行的 Claude 對話，如果啟動後用的是 Claude Code 自己設定中的 API 金鑰，也會被停止；見 [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#environment)。 |

agent 以和中繼相同的使用者身分執行。因此，標示「只有擁有者」的檔案模式擋不住 agent：它可以讀取 `config.json`、資料庫和供應商資料夾。OAR 中沒有任何東西會對它隱藏這些。<kbd>0.9.27 新增</kbd> OAR 的檔案路由絕不會提供中繼的機密、資料庫或設定檔，所以檔案連結或配對的中繼都無法擷取它們；agent 的 shell 仍然可以。見[中繼從不提供的檔案](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#protected-files)。中繼自己的 worker，以及 agent 用來連到中繼的工具，都用該 session 的 agent token 呼叫中繼。`relay_tool` 絕不會把另一個中繼的金鑰或 token 交給 agent：呼叫會經過你的中繼，由它加上。但 agent 仍然可以從資料庫讀到它。資料庫的備份含有上述的金鑰和 token，所以請像對待狀態資料夾一樣，讓它保持私密。

<kbd>0.9.17 新增</kbd> DeepSeek 對話的 agent 可以從它的環境中讀到 DeepSeek 金鑰。在儲存或顯示 session worker 送出的任何內容之前，中繼會把其中的金鑰替換成 `[redacted]`，讓它不會出現在對話紀錄中，但這擋不住想拿到金鑰的 agent。見[金鑰存放在哪裡](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#key-storage)。

<kbd>0.9.18 新增</kbd> Claude API 對話中的 Claude API 金鑰也是如此。這種對話共用存放你 Claude 登入的 Claude 資料夾，所以中繼會固定使用已儲存的金鑰，蓋過該資料夾設定中的任何憑證，並且在 Claude Code 回報它的金鑰來自其他來源時停止該回合。Claude Code 會在回報之後片刻送出它的第一個模型請求，所以在停止之前，可能已經有一個模型請求用另一個憑證送出了：這項檢查會把錯誤的憑證限制在那一個模型請求，但無法防止它。見 [Claude API → 安全性](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#security)。

<kbd>0.9.18 新增</kbd> 在 DeepSeek 和 Claude API 對話中（它們以中繼持有的金鑰執行），Claude Code 啟動時會關閉所有 hook 和狀態列，包括你的和對話資料夾的，讓它們無法在環境中帶著金鑰執行。受管理設定中的 hook 仍會執行。以你的 Claude 登入執行的對話則保留它們。

<kbd>0.9.17 新增</kbd> 從 Claude Code session 內部（例如 agent 的 shell）啟動的中繼，不再把該 session 的變數（其中包括它的 session id、訊息 socket 和 token）交給它的 worker。見[從 Claude Code 內部啟動的中繼](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#host-session)。

詳情：[機密存放在哪裡](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#secrets)、[哪些變數會傳到 agent 的 worker](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#workers)。

<a id="relays"></a>

## 中繼之間

<kbd>0.9.27 新增</kbd> 配對的中繼用各自的金鑰互相登入，這些金鑰只能開啟中繼之間互相呼叫的路由，絕不包括設定、檔案、配對或回答卡片。配對不會交出任何 token，而提示的來源就是用金鑰登入的那個中繼；沒有金鑰的中繼會顯示為 *claimed*（未驗證），而且什麼都無法開啟。見[配對的中繼](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#paired-relays)。[**Agents may**](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#agents-may)（agent 可以）等級有 **Read only**（唯讀）、**Read and prompt**（讀取並傳送提示）和 **Full**（完整存取），新的配對從 **Full** 開始。這個等級和 [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#inbound)（接受其他中繼 agent 的提示）限制的是 agent 透過工具能做的事，而不是 token 持有者直接能做的事。配對的中繼[在對話中會保持鎖定，直到你提及它](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#unlock)。跨過兩個中繼的提示不會再傳給第三個，而且在沒有你的訊息的情況下累積 30 則提示後（即[迴圈保護](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#loop-guard)），下一個提示會以卡片詢問你。

<kbd>0.9.45 新增</kbd> 只有當你在某台配對的中繼那一列勾選了 **run pipeline scripts for it**（為它執行管線腳本）並且雙向都是 **Full**（此處對它為 **Full**，它對此中繼的權限也是 **Full**）時，它的管線才能在這裡執行 script 步驟或呼叫此中繼的管線；請參閱[管線](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#pipelines)。

詳情：[遠端中繼與配對](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="sessions"></a>

## 同一個中繼上的 agent 之間

[Agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#setup) 預設為關閉。開啟後，agent 在一個對話中啟動第一個 session 之前必須先詢問你，它的 session 同時最多只能有 4 個在工作，而且由 agent 啟動的 session 本身不能再啟動 session。在 *ask* 和 *plan* 模式中，每個寫入動作都會先詢問。

請用按鈕回答核准卡片。OAR 自己的核准卡片沒有回覆輸入框，中繼會拒絕為它們輸入的文字。

詳情：[Agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rules) 和[核准卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approvals)。

<a id="network"></a>

## 網路

- **誰能連線。** `localhostOnly` 預設為 `true`，會把中繼綁定到 `127.0.0.1`。其他任何值都會綁定所有介面，而且中繼不會檢查請求來自哪裡。區域網路存取是純 `http`，所以 token 會以未加密的方式經過你的網路（[誰能連線](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#network)）。
- **Tunnel。** 在你的網路之外，請透過 tunnel 或 proxy 使用 HTTPS：[SSH tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-SSH-tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)、[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)、[反向 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **登入。** <kbd>0.9.11 新增</kbd> 一分鐘內來自同一個位址的十個錯誤 token，會把該位址鎖在外面，直到這一分鐘結束（`429`），而且這次拒絕會被記錄。來自中繼本機、且沒有經過任何轉送的請求永遠不會被鎖住。鎖定能減慢猜測；真正的保護仍是一個夠長的隨機 token（[登入的防護](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#protections)）。<kbd>0.9.27 新增</kbd> cookie 保存的是瀏覽器 session，而不是 token，而且需要 session 的證明金鑰；從其他網站帶著它進行的寫入會得到 `403`（[瀏覽器 session](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#browser-sessions)）。
- **位址中的 token。** `?token=` 只對頁面位址有效；頁面會以標頭登入，並把它從位址中移除。那第一個位址仍可能留在瀏覽器歷史記錄中，以及 proxy 或 tunnel 的記錄中（[出示 token 的方式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#present)）。
- **即時連線。** <kbd>0.9.11 新增</kbd> 它只接受來自中繼自己來源的瀏覽器，所以其他網站上的頁面無法搭你登入 cookie 的便車連進來。在會改寫 `Host` 標頭的 proxy 後面，請把公開的來源列在 [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#allowedorigins) 中。
- **轉送標頭。** <kbd>0.9.11 新增</kbd> `X-Forwarded-For`、`X-Forwarded-Host`、`X-Forwarded-Proto` 和 `X-Real-IP` 只有來自中繼透過 [`trustProxy`](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#trustproxy) 信任的 proxy 時才算數，預設是迴路位址上的 proxy。用戶端位址（鎖定、速率限制、分享存取紀錄）以及新分享連結的主機和協定，都是透過它讀取的，所以直接連線的用戶端無法自己選擇它們。
- **重新啟動和清空佇列。** 重新啟動、取消重新啟動和 [**Empty queue**](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#empty)（清空佇列）只需要 token，可以從任何裝置執行。如果遠端使用者不得使用它們，請在 proxy 上拒絕這些請求（[只有中繼所在機器能使用的端點](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#localhost-only)）。
- **Session worker 路徑保護。** 你的 agent 的 worker 使用的路徑，以及影像操作的執行，只回應來自迴路位址、且請求中不帶 tunnel 標記（`cf-ray`，或 `tunnelMarkerHeaders` 中的某個標頭），也不帶 `X-Forwarded-For`、`Forwarded` 或 `X-Real-IP` 的對端。不加上任何這些標頭的轉送者，例如 SSH 反向 tunnel，看起來就像本機；這時只有 token 在保護這個路徑（[路徑保護](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#path-guard)）。
- **Cloudflare tunnel token。** 它是透過指令列傳給 `cloudflared` 的，所以這台機器上的其他使用者可以在處理程序清單中看到它（[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。
- **SSH tunnel 清理。** `autoReclaimPort`（預設開啟）會結束你的 SSH 登入中佔用遠端連接埠的處理程序；`reclaimStaleSshSessions` 還會結束你在那裡閒置的 SSH session（[遠端連接埠被佔用](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-SSH-tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#reclaim)）。

<a id="page-policy"></a>

## 頁面只使用它自己的來源 <kbd>0.9.33 新增</kbd>

- **頁面政策。** App 的頁面、分享連結的檢視頁面和 **Preview as shared** 會送出 `Content-Security-Policy`，讓頁面只能向它自己的來源載入內容和建立連線：指令碼、樣式、字型、圖片、請求、即時連線、service worker 和表單，再加上頁面自己使用的 `data:` 和 `blob:` 圖片。它不指名任何主機、位址或連接埠，也不讀取任何設定，所以無論透過 IP 位址或單一單字的主機名稱存取，還是位於使用自簽憑證的 HTTPS 後面或路徑前綴之下，運作方式都一樣。頁面自己的內嵌指令碼仍會執行。它阻擋的是讓頁面從其他網站載入程式碼，或把資料送到那裡。
- **其他網站不能嵌入頁面。** 同一份政策帶有 `frame-ancestors 'self'`，再加上每個回應上的 `X-Frame-Options: SAMEORIGIN`，所以其他網站無法把 App 放在一個誘餌頁面下面，誘使你去點選。
- **其他網站上的圖片是連結。** agent 回覆中指向其他網站位址的圖片、影片或音訊不會被載入，因為這個位址可能把資料帶出去；回覆會顯示連結（[圖片、媒體與公式](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#media-in-replies)）。
- **附完整性雜湊值的函式庫。** marked、KaTeX 和 highlight.js 隨 OAR 一起提供，並從中繼載入，每個都用它的雜湊值檢查。改寫 JavaScript 的 proxy 或 tunnel 會破壞 Markdown 的呈現（[反向 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。
- **頁面範本。** 中繼只透過 App 自己的路由提供它的頁面，頁面的基底路徑也只取自中繼自己主機上的位址。0.9.33 之前，指向某個中繼的精心構造的連結可以讓頁面從其他網站載入它的指令碼。帶有 `:` 的路徑不會從頁面所在的資料夾提供（在 Windows 上它可以指向檔案的一個資料流）。

<a id="leaves"></a>

## 什麼會離開你的機器

OAR 沒有遙測。中繼不會把任何用量資料傳給 OAR 或其他任何人。它只會連絡以下這些主機，而且只為了以下這些原因：

- **oar.sh，僅在你選擇加入時。** **Settings → General**（設定 → 一般）中的 **Check for updates automatically**（自動檢查更新）預設為關閉。開啟後，中繼會立即向 `https://oar.sh/latest.json` 查詢，之後在每次啟動時，以及大約每 12 小時查詢一次。請求是一個單純的 `GET`，帶有 `Accept: application/json`，在有過回應之後還會帶上 `If-None-Match`。它不帶任何版本、token、帳戶或機器資訊。**Check for updates**（檢查更新）按鈕和不帶 `--to` 的 `oar update` 讀取的是同一個檔案。中繼環境中的 `OAR_NO_UPDATE_CHECK=1` 會停止這一切。見[更新檢查](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#check)。
- **npm，在你更新時。** `npm install -g` 會和 npm registry 通訊。
- **每個供應商，每個回合。** 你的訊息，以及 agent 為了任務讀取的任何內容，都會送到對話背後的供應商：GitHub Copilot、OpenAI（或你設定的基礎 URL）、Claude、Claude API、Cursor、Grok 或 DeepSeek（或你設定的基礎 URL）。適用的是它們的條款，而不是 OAR 的。
- **DeepSeek。** <kbd>0.9.17 新增</kbd> 中繼會把 DeepSeek 金鑰送到 `https://api.deepseek.com`，或送到 **Settings → Providers → DeepSeek**（設定 → 供應商 → DeepSeek）中 **Advanced**（進階）下設定的基礎 URL（`https`，或僅限同一台機器上的 `http`），不會送到其他主機：用途是在你儲存金鑰或基礎 URL、或在 **🤗 Select Models**（選擇模型）中重新整理清單時列出模型，以及讀取餘額（見下文）。DeepSeek 對話的 Claude Code 會把它的回合送到該位址下的 `/anthropic`，並帶著和任何 Claude Code 對話相同的 session 上下文。OAR 會關閉 Claude Code 自己連往 Anthropic 的流量（更新、遙測）。見 [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#folder-and-session)。
- **Claude API。** <kbd>0.9.18 新增</kbd> 中繼會把 Claude API 金鑰送到 `https://api.anthropic.com`，不會送到其他主機：用途是在你儲存金鑰、開啟 Claude API 或重新整理清單時，列出該金鑰可用的模型。Claude API 對話的 Claude Code 會帶著金鑰把它的回合送到那裡。見 [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#security)。
- **Claude Cloud。** agent 在 Anthropic 執行，處理你儲存庫的複本。中繼會把 Claude 登入 token 送到 `https://api.anthropic.com`，不會送到其他主機。見 [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **方案用量，在你開啟 Check Usage（檢查用量）時。** 中繼會用它在這台機器上找到的登入讀取你的帳戶：GitHub（`api.github.com`，使用 `GH_TOKEN`、`GITHUB_TOKEN` 或 `gh` 的登入）、Grok（`cli-chat-proxy.grok.com`，使用 Grok CLI 的登入）、Anthropic（開啟 Claude Cloud 時）、<kbd>0.9.17 新增</kbd> DeepSeek（餘額，在 DeepSeek 啟用期間以已儲存的金鑰向 DeepSeek 基礎 URL 讀取），以及只有在你輸入了儀表板 session token 時才會連絡的 `cursor.com`。見 [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。
- **GitHub Actions。** 為了休眠檢查，中繼會對你的工作資料夾所在的儲存庫執行 `gh run list`（[主機休眠](https://github.com/oar-sh/oar/wiki/%E8%AE%93%E4%B8%BB%E6%A9%9F%E4%BC%91%E7%9C%A0-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。
- **配對的中繼。** agent 透過 `relay_tool` 送出的內容，會帶著該中繼的 token 送到它的位址（[遠端中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。
- **供應商安裝程式，在你確認時。** Claude 或 Grok 的 **Install**（安裝）會以中繼的使用者身分執行供應商自己的安裝腳本（`claude.ai`、`x.ai`）（[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)、[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)）。<kbd>0.9.28 新增</kbd> GitHub Copilot 的 **Install** 在 Linux 和 macOS 上會執行來自 `raw.githubusercontent.com` 的 GitHub 安裝腳本，在 Windows 上則執行 `npm install -g @github/copilot`；**Update**（更新）會執行 `copilot update`（[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)）。
- **推播通知。** 它們會經過你瀏覽器廠商的推播服務，而且除非你另作選擇，內容都是通用文字（[通知會顯示什麼](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#content)）。

<kbd>0.9.33 新增</kbd> Markdown、數學和語法標示函式庫隨 OAR 一起提供，頁面從中繼載入它們，所以開啟 App 不會連絡任何其他主機。0.9.33 之前，每個開啟 App 的瀏覽器都會從 `cdn.jsdelivr.net` 和 `cdnjs.cloudflare.com` 載入它們。見[圖片、媒體與公式](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="logs"></a>

## 記錄

中繼會把它的主控台輸出複製到狀態資料夾中的 `logs/relay-console.log`，每一行都附有時間戳記。檔案達到 5 MB 時會輪替，並保留三個較舊的檔案。寫入一行之前，中繼會把你的中繼 token，以及 `?token=` 或 `&token=` 之後的任何值，替換成 `[token]`。<kbd>0.9.27 新增</kbd> 它也會依格式剪除它發出的每一種憑證（agent token、瀏覽器 session、登入連結、中繼金鑰）。`OAR_NO_CONSOLE_LOG=1` 會關閉這個檔案。單一個錯誤 token 不會被記錄；被鎖住的位址則會，以一行開頭為 `[auth]` 的記錄。預覽以一個短雜湊命名，絕不會用它的 token。分享的讀取會連同觀看者的位址一起記錄，或在 **Store viewer IP addresses**（儲存觀看者的 IP 位址）關閉時記為 `not stored`。

worker 記錄（`worker-<session>.log`）存放每個 session worker 的輸出，由 worker 自己寫入，不經過上述的遮蔽。已刪除對話的檔案會保留下來。中繼前方的反向 proxy 或 tunnel 會保留它自己的記錄，其中可能含有帶 `?token=` 的位址，而受管理的 Cloudflare tunnel 會把它的 token 顯示為 `<redacted>`。請把所有記錄都視為私密，並在貼到任何地方之前先讀過。

詳情：[記錄](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#logs)。

<a id="checklist"></a>

## 在暴露中繼之前

1. 讓 token 保持隨機，保存在你的密碼管理器中，也不要放進你分享的位址中。如果它外洩了，請[產生一個新的](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#rotate)，並在 **Settings → Security**（設定 → 安全性）中把你不認得的瀏覽器登出。更新到 0.9.27 之後，如果之前有 agent 在這個中繼上執行過，請更換一次 token。
2. 透過 HTTPS 連到中繼：使用 tunnel 或反向 proxy。當 proxy 或 tunnel 在同一台機器上執行時，讓 `localhostOnly` 保持開啟。
3. 在另一台機器上的 proxy 後面時，把 `trustProxy` 設為該 proxy，如果它會改寫 `Host`，也要設定 `allowedOrigins`（[另一台機器上的 proxy](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#other-host)）。完全不加任何標頭的轉送者，需要在 `tunnelMarkerHeaders` 中設定一個標記標頭。如果遠端使用者不得重新啟動中繼，請讓 proxy 拒絕這些端點。
4. 以一個你願意把它的權限、檔案和登入交給 agent 的使用者身分執行中繼。如果對話只應在某些資料夾中開始，請設定 `workspaceRootAllowList`，並記得它不會限制 shell。
5. 只有在用 [**Preview as shared**](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#preview)（預覽分享後的樣子）讀過對話之後才分享它，並隱藏不該出現的內容。在自由文字中，路徑過濾只能盡力而為。在 **Settings → Sharing** 中停止你不再需要的連結。
6. 只為你可以給任何持有連結的人看的東西發布[預覽](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#keep-in-mind)，用完就關閉它。它在中繼重新啟動後仍會存在。
7. 除非需要，否則讓 [agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29) 保持關閉。對於[配對的中繼](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#limits)，請刻意選擇 **Agents may** 等級，並在不需要的地方關閉 **Accept prompts from other relays' agents**。兩邊都執行 0.9.27 之後，請重新配對仍標示為 **Legacy token**（舊式 token）或 **Old version**（舊版本）的中繼。
8. 點選[核准卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#approvals)上的按鈕。
9. 如果你完全不想和 oar.sh 有任何連絡，請設定 `OAR_NO_UPDATE_CHECK=1`。

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/remote-access/security/">oar.sh/zh-tw/docs/remote-access/security/</a> 的副本。在此處所做的變更會被覆寫。</sub>
