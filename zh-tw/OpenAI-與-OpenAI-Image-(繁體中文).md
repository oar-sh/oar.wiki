<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) · [Deutsch](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · **繁體中文**

---

OAR 提供兩個使用你自己 OpenAI API 金鑰的供應商，金鑰只要儲存一次，兩者都能使用。

- **OpenAI (BYOK)** 是 coding agent。它就是 GitHub Copilot 的 runtime，只是改為用你的金鑰連到 OpenAI API（或相容的端點），而不是使用 Copilot 方案的模型。它會讀取檔案、執行指令和編輯程式碼，和 Copilot 對話一樣。
- **OpenAI Image (BYOK)** 不是 agent。它是一種對話，你的每則訊息都會變成一個送往 OpenAI Images API 的請求，每則回覆都是一張或多張圖片。<kbd>0.9.25 新增</kbd> 其他 session 中的 agent 也可以操作它；見[圖片對話中的 agent](#image-agents)。

兩者都會向你的 OpenAI 帳戶計費。兩者都需要中繼主機上已安裝並執行過一次的 GitHub Copilot CLI，但不必登入，<kbd>0.9.33 新增</kbd> 版本為 1.0.113 或更新：OpenAI agent 在 Copilot runtime 上執行，而圖片對話的 worker 也是 Copilot 的那一個，雖然它的圖片是由中繼產生的。**Settings → Providers → Copilot**（設定 → 供應商 → Copilot）可以安裝它；見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)。

<a id="setup"></a>

## 設定

開啟 [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai)（設定 → 供應商 → OpenAI）。

| 欄位 | 說明 | 預設 |
|---|---|---|
| **OpenAI API key**（OpenAI API 金鑰） | 你的金鑰。儲存金鑰之前，預留位置文字會顯示 OpenAI 金鑰的開頭；儲存之後則顯示 `Saved API key (enter to replace)`。 | 無 |
| **Enable OpenAI API key for New Chat model selection**（在新對話的模型選擇中啟用 OpenAI API key） | 在 **New Chat**（新對話）中提供 OpenAI (BYOK) 和 OpenAI Image (BYOK)。儲存金鑰後會立即開啟，在有金鑰之前無法使用。 | 第一次儲存後開啟 |
| **Base URL**（基礎 URL）（選填） | 請求送往的位址。使用 OpenAI 本身時請留空。 | `https://api.openai.com/v1` |

<kbd>0.9.43 新增</kbd> **OpenAI model ID**（OpenAI 模型 ID）欄位已移除。對話會以你指定的模型開始。在 0.9.43 之前，這個欄位設定預設模型 `gpt-4o`。

按 **Save OpenAI settings**（儲存 OpenAI 設定）。接著中繼會向端點查詢模型清單（基礎 URL 下的 `/models`），並把找到的模型加到模型選擇器中。如果查詢失敗，設定仍會儲存，並有一則通知說明原因；先前的模型會保留。

金鑰儲存在主機上的中繼[資料庫](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#database)中。欄位不會再顯示它：金鑰一旦儲存，預留位置文字就會顯示 `Saved API key (enter to replace)`。留空即保留已儲存的金鑰，輸入新金鑰則會取代它。

欄位下方的狀態行會告訴你目前的狀態：

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>0.9.46 新增</kbd> 金鑰下方的狀態會說明金鑰是否有效：在用它發起一次呼叫之前是 *saved, not tested yet*（已儲存，尚未測試），之後則是上一次真實呼叫的結果（模型清單、圖片回合或管線的音訊步驟），失敗時還會附上 OpenAI 的錯誤。新的金鑰或基礎 URL 會再次變為未測試。OpenAI 的錯誤絕不會顯示金鑰的任何部分：它的金鑰錯誤回答會以遮罩形式引用金鑰，這段引用會被截斷，已儲存金鑰中任何更長的片段也一樣會被截斷。

<kbd>0.9.30 新增</kbd> 缺少 Copilot CLI 時，這個子分頁還會顯示 *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is needed.*（需要 GitHub Copilot CLI：OpenAI 對話在它的 worker 中執行。不需要登入 Copilot。），並附有 **Install**（安裝）按鈕，它會像 [Copilot 子分頁](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)一樣安裝 CLI。OpenAI 不需要 Copilot 的[開關](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#switch)。

<a id="off"></a>

### 關閉或移除金鑰

| 你的操作 | 結果 |
|---|---|
| 關閉啟用開關 | **New Chat** 不再提供這兩個供應商。金鑰和模型清單仍保持儲存。尚未送出訊息的對話維持原狀。 |
| 按 **Remove saved key**（移除已儲存的金鑰） | 確認之後，金鑰和模型清單會被刪除，OpenAI 也會關閉。<kbd>0.9.24 新增</kbd> 已開啟哪些模型的設定會保留，供之後加入的金鑰使用。<kbd>0.9.30 新增</kbd> 不會移動任何對話：尚未送出訊息的對話會繼續使用 OpenAI，在重新儲存金鑰之前，它的第一則訊息會在 worker 中失敗。在 0.9.30 之前，這類對話會移到 Copilot。 |
| 在某個 OpenAI 對話有訊息或排入佇列的項目時按 **Remove saved key** | 會被拒絕。警示會顯示 `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.`，金鑰保持不變。 |

在這裡，圖片對話也算是 OpenAI 對話。實際上，只有在所有含訊息的 OpenAI 或 OpenAI Image 對話都已刪除之後，才能移除金鑰。如果你只是想停止新的 OpenAI 對話，請改為關閉開關。其他供應商的對話不受影響。

<a id="base-url"></a>

## 其他端點

在 **Base URL** 中填入任何支援 OpenAI API 的端點位址，例如 `https://llm.example.com/v1`，並在 **OpenAI API key** 中填入該端點要求的金鑰。agent 會與它進行對話，中繼則用它做模型探索和產生圖片。再次儲存預設位址會清除已儲存的值。

agent 需要支援工具呼叫和串流的模型，而且上下文視窗至少要有 128k token，效果才會最好。這是 Copilot CLI 對任何自備金鑰（bring-your-own-key）模型的要求；OAR 不會檢查。圖片對話需要一個具有圖片生成路由的端點，如果要編輯圖片，還需要圖片編輯路由，而且端點必須列出圖片模型。

<a id="agent"></a>

## OpenAI agent

在 **New Chat** 中，把 **Provider**（供應商）選為 **OpenAI (BYOK)**。模型清單就是為你的金鑰儲存的那一份。<kbd>0.9.24 新增</kbd> [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#select-models)（選擇模型 → OpenAI）決定選擇器提供其中哪些模型。之後的對話行為和 Copilot 對話相同：相同的 **Mode**（模式）欄位、佇列、導正、提問卡片和檔案工具。對話框的說明請見[開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)，模式的說明請見[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

在 Copilot runtime 上執行帶來以下結果：

- **與 Copilot 使用同一個 worker。** 每個對話都在一個無介面 worker 中執行，跑在 Copilot CLI 隨附的 SDK 上，所以它和 Copilot 一樣有[導正](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#sending)、[背景任務面板](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#panel)和[提問卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)；見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#worker)。
- **模型會被鎖定。** 送出第一則訊息後，輸入區會鎖定在對話開始時使用的模型，輸入區設定中 **Model**（模型）下方的鎖定註記會顯示模型名稱。
- **Reasoning effort 取決於模型。** **Reasoning effort** 的選項依模型名稱而定。除非你上次用的是其他選項，否則會預先選取第一個選項。

  | 模型名稱開頭 | 選項 |
  |---|---|
  | `gpt-5`、`codex` | `none`、`low`、`medium`、`high`、`xhigh` |
  | `o1`、`o3`、`o4` | `low`、`medium`、`high` |
  | 其他 | `none` |

- **傳輸格式。** `gpt-5`、`codex-`、`o1`、`o1-`、`o3`、`o3-` 和 `o4-` 模型使用 Responses API；其他模型使用 Chat Completions。如果你的端點只支援其中一種，這點就很重要。
- **沒有方案用量。** OpenAI 回合的回覆下方沒有用量行，[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai)（檢查用量）中也沒有對應項目；這些只適用於 Copilot。壓縮、重新啟動和繼續的運作方式和 Copilot 相同：見[壓縮](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)和[重新啟動與繼續](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)。

<a id="image"></a>

## OpenAI Image 圖片對話

圖片對話用來依描述產生和修改圖片。這裡沒有 agent：中繼會把你的訊息送到 Images API，並在對話中顯示傳回的結果。

<a id="image-start"></a>

### 開始圖片對話

1. 開啟 **New Chat**，把 **Provider** 設為 **OpenAI Image (BYOK)**。啟用 OpenAI 後，它會出現在 **OpenAI (BYOK)** 旁邊。
2. 選擇 **Model**。清單中只會列出圖片模型：名稱以 `gpt-image-` 或 `dall-e-` 開頭的模型。中繼的模型探索只保留名稱以 `gpt-`、`chatgpt-`、`o1`、`o3`、`o4-`、`codex-` 或 `openai/` 開頭的模型，所以 `gpt-image-*` 模型可以從你的端點找到，但 `dall-e-*` 模型不會被找到。在 0.9.43 之前，把 `dall-e-*` 模型的 ID 填為 **OpenAI model ID**，它就會出現。如果沒有列出任何圖片模型，就沒有可選的項目。
3. 設定 **Quality**（品質）和 **Size**（尺寸）。
4. 按 **Start chat**（開始對話），然後描述你要的圖片。

使用非圖片模型的對話會被拒絕：`OpenAI image provider requires an image model (received "model-name")`。

| 選擇器 | 選項 | 預設 |
|---|---|---|
| **Quality** | `auto`、`low`、`medium`、`high` | 你上次使用的選項（它和 **Reasoning effort** 共用同一份記憶），否則為 `auto` |
| **Size**，`gpt-image-*` 和其他圖片模型 | `auto`、`1024x1024`、`1536x1024`、`1024x1536` | 你上次使用的尺寸，否則為 `auto` |
| **Size**，`dall-e-3` | `1024x1024`、`1792x1024`、`1024x1792` | 你上次使用的尺寸（若有提供），否則為 `1024x1024` |
| **Size**，`dall-e-2` | `256x256`、`512x512`、`1024x1024` | 你上次使用的尺寸（若有提供），否則為 `256x256` |

「上次使用」是依瀏覽器分別記住的。在開啟的對話中，之後就由輸入區的[設定](#image-composer)接手：尺寸更多，最新模型上的品質選項更多，每則訊息最多可產生四張圖片。品質和尺寸也可以在[開始對話](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#image)時設定。

<kbd>0.9.43 新增</kbd> agent 沒有指定模型就啟動圖片對話時，如果它自己 session 的模型能產生圖片，就使用這個模型。否則不會建立任何對話，拒絕的回應會列出可用的圖片模型。在 0.9.43 之前，這樣的對話會使用你金鑰的模型清單中 `gpt-image-2.5-flare`、它附日期的快照和 `gpt-image-2` 裡第一個存在的模型，否則使用清單中第一個 `gpt-image-*` 模型。

<a id="image-composer"></a>

### 圖片對話中的輸入區 <kbd>0.9.25 新增</kbd>

在圖片對話的輸入區中開啟 **⚙**。在 **Mode** 和 **Model** 旁邊，[對話設定](https://github.com/oar-sh/oar/wiki/%E8%BC%B8%E5%85%A5%E5%8D%80-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#settings)中有這些圖片欄位：

| 欄位 | 選項 | 設定的內容 |
|---|---|---|
| **Preset**（預設） | **None**（無）、五個內建預設、你自己的預設 | 選一次就能填好下面的欄位；**Save as preset…**（另存為預設…）會依欄位目前的值儲存它們。見[預設](#image-presets)。 |
| **Quality**，位於 **Effort** 的位置 | `auto`、`low`、`medium`、`high`；在 `gpt-image-2.5` 和 `gpt-image-2.6` 模型上還有 `xhigh` 和 `max` | 每張圖片投入多少工夫。 |
| **Image size**（圖片尺寸），位於 **Context window**（上下文視窗）的位置 | 該模型的尺寸，在 `gpt-image-*` 模型上還有 **Custom…**（自訂…） | 每張圖片的尺寸。 |
| **Count**（數量） | 1 到 4 | 每則訊息的圖片數。`dall-e-3` 只產生一張，所以不顯示。 |
| **Format**（格式） | **PNG**、**WebP**、**JPEG** | OpenAI 傳回的檔案類型。僅限 `gpt-image-*` 模型。 |
| **Background**（背景） | **Auto**（自動）、**Transparent**（透明）、**Opaque**（不透明） | 圖片是否可以有透明背景。**Transparent** 需要 PNG 或 WebP：選 JPEG 時它會變成灰色，而選擇 JPEG 會把背景設為 **Auto**。僅限 `gpt-image-*` 模型。 |

**Custom…** 會在選擇器下方開啟一個欄位，提示文字為 `2048x1152`。輸入以像素為單位的寬和高，用 `x` 連接；欄位會在你輸入時檢查尺寸並指出問題，例如 `Enter WIDTHxHEIGHT, e.g. 2048x1152`。使用模型不接受的尺寸的訊息不會送出：它會留在輸入區，欄位會說明原因。

各模型系列接受的值如下，在輸入區和來自 agent 時都相同：

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| 尺寸 | `auto`，或任意寬 × 高：兩邊都是 16 的倍數，長邊最多 3840，總像素最多 3840 × 2160，長寬比介於 1:3 到 3:1 之間。`gpt-image-2` 及之後的 2.x 模型至少需要 655,360 像素，例如 1024x640 | `1024x1024`、`1792x1024`、`1024x1792` | `256x256`、`512x512`、`1024x1024` |
| 品質 | `auto`、`low`、`medium`、`high`；2.5 和 2.6 模型上還有 `xhigh` 和 `max` | `standard`、`hd` | `standard` |
| 每則訊息的圖片數 | 1 到 4 | 1 | 1 到 4 |
| 格式和背景 | PNG、WebP 或 JPEG；自動、透明（PNG 或 WebP）或不透明 | 無 | 無 |

在 `dall-e-*` 模型上，把尺寸或品質設為 `auto` 時不會送出該值，因此會套用 OpenAI 自己的預設值。

這個瀏覽器會依對話保存尺寸、數量、格式、背景和預設，所以對話開啟時會使用你上次在其中用過的值。品質則與對話本身一起儲存。

<a id="image-presets"></a>

### 預設 <kbd>0.9.25 新增</kbd>

預設是一組有名稱的圖片選項。內建的有五個：

| 預設 | 尺寸 | 品質 | 格式和背景 |
|---|---|---|---|
| **Draft square**（草稿方圖） | `1024x1024` | `low` | |
| **Photo landscape**（橫向照片） | `1536x1024` | `medium` | |
| **Portrait**（直向） | `1024x1536` | `medium` | |
| **Wallpaper 4K**（4K 桌布） | `3840x2160` | `high` | |
| **Sticker**（貼圖） | `1024x1024` | `medium` | PNG，透明背景 |

在 **Preset** 中選擇一個預設，會設定它指定的欄位，選擇器下方的註記會說明設定了什麼。對話的模型不接受的欄位會保留原值，註記會寫出它：`Not for dall-e-3: size 3840x2160. Those fields keep what they show.` 選了預設之後你再變更的值，會優先於預設。

**Save as preset…** 會詢問名稱，並儲存欄位中顯示的尺寸、品質、數量、格式和背景。如果名稱以前用過，會先詢問：`A preset "Name" exists. Replace it with the options shown now?`

- 你自己的預設最多 30 個，名稱最多 40 個字元。
- 名稱不能與內建預設相同（不分大小寫），也不能包含控制字元或不可見字元。
- 你的預設儲存在中繼上，所以每個瀏覽器、每個圖片對話都會提供它們，agent 也可以指定它們。
- 要刪除它們，請在 [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai) 下的 **Image presets**（圖片預設）清單中，按每個預設旁邊的 **Delete**（刪除）。內建預設帶有 *built-in*（內建）標籤，無法刪除。

一則訊息會保留它送出時的選項：之後變更或刪除預設，不會改變仍在佇列中等待的訊息。

<a id="image-progress"></a>

### 圖片產生期間 <kbd>0.9.25 新增</kbd>

回覆的對話泡泡會顯示圖片產生的過程：

1. **Making the image**（正在產生圖片）、一個計時器（`0:12`），以及一行寫有尺寸、品質、數量和模型的文字，例如 `1536x1024 · high · 2 images · gpt-image-2.5-flare`。下方每張圖片有一個預留框，形狀與要求的尺寸相同，所以圖片送達時版面不會移動。
2. OpenAI 以串流傳送的預覽，每張圖片兩張。每張預覽都會在它的預留框中取代上一張。`dall-e-*` 模型不會傳送預覽。
3. 完成的圖片，作為回覆。

如果第一次嘗試失敗、第二次開始，計時器旁會顯示 *trying again*（正在重試），預留框也會重新開始。

預覽只會顯示在你開啟的瀏覽器中。它們不屬於對話紀錄、[分享檢視](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)、[媒體庫](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#gallery)，也不屬於 agent 讀取的內容；不論回合成功與否，它們的檔案都會在回合結束時刪除。

<a id="image-edit"></a>

### 編輯與後續訊息

新訊息會產生一張全新的圖片。要修改已有的圖片，請使用圖片下方的 **Edit this image**（編輯此圖片）：

1. 按圖片下方的 **Edit this image**。輸入區上方會出現一個小標籤，顯示 *Editing*（正在編輯）和圖片名稱，並附有取消按鈕，輸入框則會提示 `Describe how to edit this image…`。
2. 輸入要修改的內容並送出。中繼會把那張圖片和你的文字送到 Images API 的編輯路由，新圖片會顯示為回覆。
3. 新圖片同樣有 **Edit this image**，還有一個 **Edited from previous image**（由上一張圖片編輯而來）連結，可以跳回它的來源圖片。

因為編輯是從你按下按鈕的那張圖片開始，所以你可以分支：再次編輯較早的圖片，而不會連帶後來的圖片。訊息送出後，小標籤就會清除。

你也可以在圖片對話中，為訊息[附加你自己的圖片](https://github.com/oar-sh/oar/wiki/%E8%BC%B8%E5%85%A5%E5%8D%80-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#attachments)。<kbd>0.9.25 新增</kbd> 所有附加的圖片都會依你附加的順序用於編輯，第一張作為基礎；在 0.9.25 之前只會使用第一張。你設定的格式和背景也會一併送到 OpenAI。

0.9.28 之前，可以用 [**Settings → Features**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#features)（設定 → 功能）中的 *Generated-image continuity*（生成圖片連續性）關閉 **Edit this image**。這個開關已經移除，按鈕現在一律存在。

<a id="image-storage"></a>

### 圖片存放在哪裡

中繼會把每張生成的圖片以檔案形式存放在主機上的 Copilot CLI session-state 資料夾中（`~/.copilot/session-state`，或 `COPILOT_SESSION_STATE_DIR` 指定的資料夾），位於該對話之下。對話中的圖片就是從那裡顯示的，[唯讀分享連結](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)也會顯示它們。只要對話還在，圖片就會保留；刪除對話會一併刪除它的圖片。<kbd>0.9.25 新增</kbd> 執行中回合的預覽在回合結束前，會放在它們旁邊的 `partials` 資料夾中。這些圖片也會出現在[媒體庫](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#gallery)中，並標有 ✨。

<a id="image-failures"></a>

### 請求失敗時 <kbd>0.9.25 新增</kbd>

一則訊息最多會向 OpenAI 發出兩個請求。

- **時間。** OpenAI 產生新圖片有 3 分鐘，編輯有 5 分鐘，都包含預覽的串流。這兩個限制是 `config.json` 中的 [`openaiImageGenerateTimeoutMs` 和 `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#turns)。
- **再試一次。** 逾時、伺服器錯誤，或是連線或預覽串流中途中斷，都會再試第二次。如果仍然失敗，回合就會結束，並附上一則註記，說明這個請求是否可能已被計費，例如 `OpenAI did not answer within 180 s (tried twice); the request may have been billed; retry the message.`
- **不再重試。** OpenAI 的拒絕（包括速率限制或配額用盡）會立即結束回合，並顯示 OpenAI 的訊息：`OpenAI refused the image request (400): …`。只有一個例外：拒絕串流欄位的 OpenAI 相容端點，會再收到一次不含這些欄位的請求，這就是第二個請求。
- **兩次都可能被計費。** 如果第一次嘗試可能已送達 OpenAI，而第二次嘗試成功，回覆會在它那一行之後說明：`Note: OpenAI did not answer the first try within 180 s; it was sent once more and the first try may have been billed as well.` 無法連線的端點也會再試一次；如果完全無法連到 OpenAI，就不會有這樣的註記：`OpenAI could not be reached; nothing was billed; retry the message.`
- **絕不重新排入佇列。** 請求已送出的圖片回合不會回到佇列；呼叫期間中繼重新啟動會結束該回合，並附上「may have been billed」註記。在 0.9.25 之前，失敗的圖片回合最多會回到佇列五次，每次都是新的請求，最後以「Relay timeout after 5 attempts」結束。

<a id="image-not"></a>

### 圖片對話沒有的功能

請求只包含你的文字，編輯時再加上那些圖片。因此沒有可讀寫的工作資料夾、沒有工具、沒有 agent 的提問、無法導正執行中的回合、沒有背景任務，也沒有壓縮。**Mode** 欄位仍會顯示，但沒有作用；見[中繼模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai-image)。除了請求本身，中繼主機上不會執行任何東西。

<a id="image-agents"></a>

### 圖片對話中的 agent <kbd>0.9.25 新增</kbd>

其他 session 中的 agent，不論在這個中繼還是配對的中繼上，都可以用 `relay_tool` 啟動圖片對話並對它下提示：每個回合都可以指定尺寸、品質、數量、格式、背景或預設，還可以提供中繼檔案中的圖片來編輯。它的回合和你的一樣會產生費用，並計入[每日上限](#daily-cap)。見 [Agent session](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#images) 和 [`relay_tool` 參考資料](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#images)。

<a id="costs"></a>

## 費用

兩個供應商都會向你的 OpenAI 帳戶計費，或向你的端點所屬的帳戶計費。OAR 不會計量 OpenAI agent：它的回合沒有費用行，token 則顯示在 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#tokens) 的 **Copilot** 分頁上。請在供應商的儀表板中查看這部分花費。一個 agent 回合可能發出許多模型請求，因為每個工具步驟都是一次往返。

<a id="image-costs"></a>

### 圖片回合的費用 <kbd>0.9.25 新增</kbd>

中繼會在圖片回合的每次嘗試結束時為它計價，依據是 OpenAI 回報的用量和 OpenAI 公布的該模型價格，OAR 把這些價格保存在自己的一張表中。你會在三個地方看到費用：

- **回覆行**結尾會顯示費用：`2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`。其中一部分是估算時會加上 *(estimate)*（估算），表中沒有的模型會加上 *(price unknown, estimated)*（價格未知，估算）。從[每日上限](#daily-cap)的 80% 起，它也會寫出今天的花費：`· today USD 4.10 of 5.00 (82 %)`
- **對話的 `︙` 選單**中有一行顯示該對話的圖片花了多少：`OpenAI images: USD 0.84 in this chat (4 images)`
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai-images)** 有一個 **OpenAI images**（OpenAI 圖片）分頁，顯示今天、本月和上限。

如果某次嘗試可能仍被計費，但 OpenAI 沒有回報用量（逾時、伺服器錯誤、連線或串流中斷），中繼會依模型、尺寸和品質記入估算值：圖片的輸出、每張已送達的預覽 100 個輸出 token，以及對輸入的預估（提示 500 個 token，每張附加圖片 4,000 個 token），因為 OpenAI 不公布輸入數量。表中沒有的模型，會以表中該尺寸和品質的最高價格記帳。這些是 OAR 的數字，不是 OpenAI 的帳單：OpenAI 的用量頁面列有這把金鑰上的每個請求。

<a id="daily-cap"></a>

### 每日上限 <kbd>0.9.25 新增</kbd>

圖片回合一天的費用達到 **USD 5** 後，中繼就會停止圖片回合，除非你在 [**Settings → Providers → OpenAI → Daily image cap (USD)**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#openai)（設定 → 供應商 → OpenAI → 每日圖片上限，美元）中變更上限。`0` 表示無上限；<kbd>0.9.46 新增</kbd> 其他任何上限都至少為 USD 0.01（以前更小的值會被四捨五入為 0，即無上限）。一天以中繼的當地日期計算，在午夜重新開始。<kbd>0.9.46 新增</kbd> 管線的[音訊步驟](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#audio)有它自己的上限 **Daily audio cap (USD)**（每日音訊上限，美元），預設 USD 2，運作方式相同。

- **每次請求之前**，中繼會把該請求的估算值加到今天已產生的費用上，包括估算值和仍在執行的請求。如果總和會超過上限，請求就不會送出，回合會以一則註記結束，例如 `Today's estimated OpenAI image spend on this relay, USD 4.95, and this turn's estimate, USD 0.17, would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.`，並附有一個開啟該設定的 **OpenAI image cap**（OpenAI 圖片上限）按鈕。
- **達到上限後**，送往圖片模型的新訊息會在排入佇列之前被拒絕，不論來自你還是 agent，並顯示 `Nothing was sent.` 已在執行的回合會完成。使用其他模型的對話絕不受影響。
- **警告。** 從上限的 80% 起，圖片對話會在輸入區上方以琥珀色顯示今天的花費：`Today's OpenAI image spend: USD 4.10 of 5.00`；達到上限時變成紅色：`Daily image cap reached: image turns are refused until tomorrow (relay time) or until you allow more today in Settings → Providers → OpenAI`
- **今天放行。** 在上限欄位下方、其說明文字和今天花費那一行之下，**Allow past the cap for today**（今天允許超出上限）讓圖片回合可以執行到中繼時間的午夜；達到上限後，這個按鈕會變成 **Allow for today**（今天允許）。**Stop allowing**（停止允許）會撤銷它。只有你能在設定中這樣做：agent 和配對的中繼都不行。

<a id="compare"></a>

## 並列比較

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| 執行者 | Copilot runtime，使用你的金鑰 | 中繼，呼叫 Images API |
| 需要 Copilot CLI | 已安裝並執行過一次 | 已安裝並執行過一次 |
| 回覆 | 文字、程式碼、工具活動 | 每則訊息 1 到 4 張圖片，附有費用行 |
| 模型 | 探索到的對話模型 | `gpt-image-*` 和 `dall-e-*` |
| New Chat 中的選擇器 | **Reasoning effort** | **Quality** 和 **Size** |
| 輸入區設定 | **Effort** | **Preset**、**Quality**、**Image size**、**Count**、**Format**、**Background** |
| 工具、工作資料夾、中繼模式 | 是 | 否（**Mode** 欄位沒有作用） |
| 導正、背景任務、提問卡片 | 是 | 否 |
| 後續訊息 | 對話繼續進行 | **Edit this image**，或附加的圖片 |
| 花費 | OAR 不計量 | 依回合計價，有[每日上限](#daily-cap) |

<a id="troubleshooting"></a>

## 無法正常運作時

| 你看到的狀況 | 原因與解法 |
|---|---|
| **Provider** 中沒有 OpenAI (BYOK) 和 OpenAI Image (BYOK) | 尚未儲存金鑰，或啟用開關已關閉。請開啟 **Settings → Providers → OpenAI**。 |
| 開始對話時出現 `OpenAI API key is not configured` | 尚未儲存金鑰。請重新儲存一把金鑰。 |
| `Save an OpenAI API key before enabling OpenAI.` | 你在沒有儲存金鑰的情況下開啟了開關。請輸入金鑰並按 **Save OpenAI settings**。 |
| 儲存後出現模型探索失敗的通知，例如 `OpenAI model discovery failed (401)` | 端點拒絕了金鑰，或基礎 URL 錯誤。設定已經儲存；請修正金鑰或 URL 後再儲存一次。 |
| `OpenAI model "name" is not available` | 該模型不在已儲存的清單中。請檢查端點的模型清單，或在 [**Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#select-models) 中按 **Refresh**（重新整理）。 |
| 圖片對話沒有可選的模型 | 端點沒有列出任何 `gpt-image-*` 或 `dall-e-*` 模型。 |
| `Name a model: … No session was created.` | <kbd>0.9.43 新增</kbd> agent 沒有指定模型就啟動圖片對話，而它自己 session 的模型不能產生圖片。請指定拒絕回應中列出的其中一個圖片模型，或在 [**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#select-models) 中開啟模型。 |
| `OpenAI refused the image request (401): …` 或其他狀態碼 | 端點拒絕了請求。狀態碼後面會附上 OpenAI 的訊息。常見原因是金鑰錯誤、沒有該模型的存取權，或尺寸或品質被拒絕。 |
| `OpenAI could not be reached; nothing was billed; retry the message.` | 中繼無法連到端點。請檢查基礎 URL 和主機的網路。 |
| 回覆以 `the request may have been billed; retry the message.` 結尾，例如 `OpenAI did not answer within 180 s (tried twice); …` | OpenAI 沒有及時回應、回傳了伺服器錯誤或連線中斷，或是中繼在呼叫期間重新啟動。中繼最多嘗試兩次，絕不會有第三次：只有在費用可以接受時才重試。較慢的端點可以用 [`openaiImageGenerateTimeoutMs` 和 `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#turns) 取得更多時間，最多 5 分鐘。見[請求失敗時](#image-failures)。 |
| **Custom…** 下方出現一行紅字，訊息留在輸入區 | 該尺寸不是模型接受的尺寸。見[圖片對話中的輸入區](#image-composer)中的表格。 |
| **Preset** 下方出現 `Not for <model>: …` | 該預設指定了該模型不接受的欄位；該欄位會保留原值。 |
| 輸入區上方出現 *Daily image cap reached*（已達每日圖片上限）、回覆以 `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.` 結尾，或 agent 的傳送被拒絕並收到 `OPENAI_IMAGE_DAILY_CAP_REACHED` | 今天的圖片花費已達到[每日上限](#daily-cap)。在失敗的回覆上按 **OpenAI image cap**，或開啟 **Settings → Providers → OpenAI**：提高 **Daily image cap (USD)**，或按 **Allow for today**。上限會在中繼時間的午夜重新開始。 |
| 使用 `gpt-image-*` 模型的 Copilot 對話被拒絕：`"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>0.9.25 新增</kbd> Copilot runtime 無法產生圖片。Copilot 的模型清單不包含這些模型；請開始一個 OpenAI Image 對話。 |
| 編輯時顯示 `The parent generated image is unavailable` | 圖片檔案已不在主機上。請從一張新圖片開始。 |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | 見[關閉或移除金鑰](#off)。 |
| OpenAI agent 無法啟動 | 請確認主機上已安裝 Copilot CLI（見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)），並確認模型與端點相符，包括上面提到的傳輸格式。 |
| 對話失敗，顯示 *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* | <kbd>0.9.28 新增</kbd> 中繼找不到 Copilot CLI 的 runtime，而 OpenAI 和 OpenAI Image 對話也需要它。請從 **Settings → Providers → Copilot** 安裝 CLI，或自行安裝後執行一次 `copilot --version`，然後再傳送一次。見 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29#install)。 |

---

<sub>本頁是 <a href="https://oar.sh/zh-tw/docs/providers/openai/">oar.sh/zh-tw/docs/providers/openai/</a> 的副本。在此處所做的變更會被覆寫。</sub>
