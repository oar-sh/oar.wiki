<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) · [Deutsch](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR 提供两个运行在你自己 OpenAI API 密钥上的提供商，你只需为两者保存一次密钥。

- **OpenAI (BYOK)** 是一个编程智能体。它就是 GitHub Copilot 运行时，用你的密钥指向 OpenAI API（或兼容的端点），而不是使用 Copilot 套餐的模型。它像 Copilot 对话一样读取文件、运行命令和编辑代码。
- **OpenAI Image (BYOK)** 不是智能体。它是一种对话，其中每条消息都会变成一次对 OpenAI Images API 的请求，每条回复都是一张或多张图片。<kbd>0.9.25 新增</kbd> 其他会话中的智能体也可以驱动它；见[图像对话中的智能体](#image-agents)。

两者都向你的 OpenAI 账户计费。两者都需要中继主机上安装了 GitHub Copilot CLI 并运行过一次，但不需要登录，<kbd>0.9.33 新增</kbd> 版本为 1.0.113 或更高：OpenAI 智能体运行在 Copilot 运行时上，而图像对话的 worker 也是 Copilot 的 worker，尽管图片由中继生成。**Settings → Providers → Copilot**（设置 → 提供商 → Copilot）可以安装它；见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)。

<a id="setup"></a>

## 设置

打开 [**Settings → Providers → OpenAI**（设置 → 提供商 → OpenAI）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai)。

| 字段 | 说明 | 默认值 |
|---|---|---|
| **OpenAI API key**（OpenAI API 密钥） | 你的密钥。在保存密钥之前，占位符显示 OpenAI 密钥的开头部分；保存之后显示为 `Saved API key (enter to replace)`。 | 无 |
| **Enable OpenAI API key for New Chat model selection**（在新建对话的模型选择中启用 OpenAI API 密钥） | 在 **New Chat**（新建对话）中提供 OpenAI (BYOK) 和 OpenAI Image (BYOK)。一旦你保存了密钥它就会开启，在密钥存在之前不可用。 | 首次保存后开启 |
| **Base URL**（基础 URL）（可选） | 请求发往的地址。使用 OpenAI 本身时留空。 | `https://api.openai.com/v1` |

<kbd>0.9.43 新增</kbd> **OpenAI model ID**（OpenAI 模型 ID）字段已经取消。对话以你指定的模型开始。0.9.43 之前，这个字段设置默认模型 `gpt-4o`。

按 **Save OpenAI settings**（保存 OpenAI 设置）。中继随后会向该端点请求它的模型列表（基础 URL 下的 `/models`），并把找到的模型添加到各模型选择器中。如果请求失败，设置仍会保存，并有一条提示说明原因；之前的模型会保留。

密钥存储在主机上中继的[数据库](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#database)中。该字段不会再次显示它：密钥保存后，占位符显示为 `Saved API key (enter to
replace)`。留空即可保留已保存的密钥，或输入新密钥来替换它。

字段下方的状态行会说明当前所处的状态：

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>0.9.46 新增</kbd> 密钥下方的状态会说明密钥是否有效：在用它发起一次调用之前是 *saved, not tested yet*（已保存，尚未测试），之后则是上一次真实调用的结果（模型列表、图片轮次或流水线的音频步骤），失败时还会带上 OpenAI 的错误。新的密钥或基础 URL 会再次变为未测试。OpenAI 的错误绝不会显示密钥的任何部分：它的密钥错误回答会以掩码形式引用密钥，这段引用会被截断，已保存密钥中任何更长的片段也一样会被截断。

<kbd>0.9.30 新增</kbd> 缺少 Copilot CLI 时，该子选项卡还会显示 *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is needed.*（需要 GitHub Copilot CLI：OpenAI 对话在它的 worker 中运行。不需要 Copilot 登录。），并带有一个 **Install**（安装）按钮，它会像 [Copilot 子选项卡](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)那样安装 CLI。OpenAI 不需要 Copilot 的[开关](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)。

<a id="off"></a>

### 关闭或删除密钥

| 你的操作 | 结果 |
|---|---|
| 关闭启用开关 | **New Chat** 不再提供这两个提供商。密钥和模型列表仍然保存着。尚未发送消息的对话保持原样。 |
| 按 **Remove saved key**（删除已保存的密钥） | 确认后，密钥和模型列表会被删除，OpenAI 会被关闭。<kbd>0.9.24 新增</kbd> 哪些模型曾经开启会被保留，供以后添加的密钥使用。<kbd>0.9.30 新增</kbd> 不会移动任何对话：尚未发送消息的对话会保留 OpenAI，在重新保存密钥之前，它的第一条消息会在 worker 中失败。0.9.30 之前，这类对话会被移到 Copilot。 |
| 在某个 OpenAI 对话有消息或排队项时按 **Remove saved key** | 被拒绝。会弹出提示 `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.`，密钥保留。 |

图像对话在这里也算作 OpenAI 对话。实际上，只有在每个含有消息的 OpenAI 或 OpenAI Image 对话都被删除之后，才能删除密钥。如果你只是想停止新的 OpenAI 对话，请改为关闭开关。其他提供商的对话不受影响。

<a id="base-url"></a>

## 其他端点

在 **Base URL** 中填入任何支持 OpenAI API 的端点地址，例如 `https://llm.example.com/v1`，并在 **OpenAI API key** 中填入该端点所需的密钥。智能体与它通信来进行对话，中继与它通信来进行模型发现和生成图片。再次保存默认地址会清除已存储的值。

智能体需要一个支持工具调用和流式传输的模型，上下文窗口至少为 128k token 才能获得最佳效果。这是 Copilot CLI 对任何自带密钥模型的要求；OAR 不会检查。图像对话需要一个具有图像生成路由的端点（如需编辑，还要有图像编辑路由），并且该端点要列出一个图像模型。

<a id="agent"></a>

## OpenAI 智能体

在 **New Chat** 中选择 **OpenAI (BYOK)** 作为 **Provider**（提供商）。模型列表是为你的密钥保存的那份。<kbd>0.9.24 新增</kbd> [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#select-models)（选择模型 → OpenAI）决定各选择器提供其中哪些模型。之后该对话的行为与 Copilot 对话一样：相同的 **Mode**（模式）字段、队列、引导、提问卡片和文件工具。对话框见[开始对话](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，各模式见[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

运行在 Copilot 运行时上带来的结果：

- **与 Copilot 相同的 worker。** 每个对话都在一个无头 worker 中运行，基于 Copilot CLI 自带的 SDK，因此它和 Copilot 一样具有[引导](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#sending)、[后台任务面板](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#panel)和[提问卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)；见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#worker)。
- **模型是固定的。** 发送第一条消息后，输入区会锁定为对话开始时所用的模型，输入区设置中 **Model**（模型）下方的锁定提示会写出它的名称。
- **推理强度取决于模型。** **Reasoning effort**（推理强度）的选项随模型名称而定。默认预选第一个选项，除非你上次用的是另一个。

  | 模型名称开头 | 选项 |
  |---|---|
  | `gpt-5`、`codex` | `none`、`low`、`medium`、`high`、`xhigh` |
  | `o1`、`o3`、`o4` | `low`、`medium`、`high` |
  | 其他任何名称 | `none` |

- **传输格式。** `gpt-5`、`codex-`、`o1`、`o1-`、`o3`、`o3-` 和 `o4-` 模型使用 Responses API；其他模型使用 Chat Completions。如果你的端点只支持两者之一，这一点就很重要。
- **没有套餐用量。** OpenAI 的轮次在回复下方没有用量行，在 [**Check Usage**（查看用量）](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai)中也没有条目；它们只用于 Copilot。压缩、重启和恢复与 Copilot 相同：见[压缩](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)和[重启与恢复](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="image"></a>

## OpenAI Image 图像对话

图像对话用于根据描述生成和修改图片。这里没有智能体：中继把你的消息发送给 Images API，并在对话中显示返回的结果。

<a id="image-start"></a>

### 开始一个图像对话

1. 打开 **New Chat**，把 **Provider** 设为 **OpenAI Image (BYOK)**。OpenAI 启用后，它会出现在 **OpenAI (BYOK)** 旁边。
2. 选择一个 **Model**。只列出图像模型：名称以 `gpt-image-` 或 `dall-e-` 开头的模型。中继的模型发现只保留以 `gpt-`、`chatgpt-`、`o1`、`o3`、`o4-`、`codex-` 或 `openai/` 开头的名称，因此 `gpt-image-*` 模型可以从你的端点发现，而 `dall-e-*` 模型不会被发现。0.9.43 之前，把 `dall-e-*` 模型的 ID 填为 **OpenAI model ID**，它就会出现。如果没有列出任何图像模型，就没有可选的模型。
3. 设置 **Quality**（质量）和 **Size**（尺寸）。
4. 按 **Start chat**（开始对话），然后描述图片。

使用非图像模型的对话会被拒绝：`OpenAI image provider requires an
image model (received "model-name")`。

| 选择器 | 选项 | 默认值 |
|---|---|---|
| **Quality** | `auto`、`low`、`medium`、`high` | 你上次用的选项（它与 **Reasoning effort** 共用记忆），否则为 `auto` |
| **Size**，`gpt-image-*` 及其他图像模型 | `auto`、`1024x1024`、`1536x1024`、`1024x1536` | 你上次用的尺寸，否则为 `auto` |
| **Size**，`dall-e-3` | `1024x1024`、`1792x1024`、`1024x1792` | 如果提供，则为你上次用的尺寸，否则为 `1024x1024` |
| **Size**，`dall-e-2` | `256x256`、`512x512`、`1024x1024` | 如果提供，则为你上次用的尺寸，否则为 `256x256` |

“上次用的”按浏览器记忆。在打开的对话中，之后由输入区的[设置](#image-composer)接手：尺寸更多，最新模型上的质量选项更多，每条消息最多可生成四张图片。质量和尺寸也可以在[开始对话](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image)时设置。

<kbd>0.9.43 新增</kbd> 智能体不指定模型而启动图像对话时，如果它自己会话的模型能生成图像，就使用这个模型。否则不会创建任何对话，拒绝的答复会列出提供的图像模型。0.9.43 之前，这样的对话会使用你的密钥的模型列表中 `gpt-image-2.5-flare`、它带日期的快照和 `gpt-image-2` 里第一个存在的模型，否则使用列表中的第一个 `gpt-image-*` 模型。

<a id="image-composer"></a>

### 图像对话中的输入区 <kbd>0.9.25 新增</kbd>

在图像对话的输入区中打开 **⚙**。在 **Mode** 和 **Model** 旁边，[对话设置](https://github.com/oar-sh/oar/wiki/%E8%BE%93%E5%85%A5%E5%8C%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#settings)中有这些图像字段：

| 字段 | 选项 | 设置的内容 |
|---|---|---|
| **Preset**（预设） | **None**（无）、五个内置预设、你自己的预设 | 选择一次即可填好下面的字段；**Save as preset…**（另存为预设…）会按字段当前的值保存它们。见[预设](#image-presets)。 |
| **Quality**，位于 **Effort** 的位置 | `auto`、`low`、`medium`、`high`；在 `gpt-image-2.5` 和 `gpt-image-2.6` 模型上还有 `xhigh` 和 `max` | 每张图片投入多少工作量。 |
| **Image size**（图片尺寸），位于 **Context window**（上下文窗口）的位置 | 该模型的尺寸，在 `gpt-image-*` 模型上还有 **Custom…**（自定义…） | 每张图片的尺寸。 |
| **Count**（数量） | 1 到 4 | 每条消息的图片数。`dall-e-3` 只生成一张，因此不显示。 |
| **Format**（格式） | **PNG**、**WebP**、**JPEG** | OpenAI 返回的文件类型。仅限 `gpt-image-*` 模型。 |
| **Background**（背景） | **Auto**（自动）、**Transparent**（透明）、**Opaque**（不透明） | 图片是否可以有透明背景。**Transparent** 需要 PNG 或 WebP：选 JPEG 时它会变灰，而选择 JPEG 会把背景设为 **Auto**。仅限 `gpt-image-*` 模型。 |

**Custom…** 会在选择器下方打开一个输入框，提示为 `2048x1152`。输入以像素为单位的宽和高，用 `x` 连接；输入框会在你输入时检查尺寸并指出问题，例如 `Enter WIDTHxHEIGHT, e.g. 2048x1152`。使用模型不接受的尺寸的消息不会发送：它会留在输入区，输入框会说明原因。

各模型系列接受的值如下，在输入区和来自智能体时都一样：

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| 尺寸 | `auto`，或任意宽 × 高：两条边都是 16 的倍数，长边最多 3840，总像素最多 3840 × 2160，宽高比在 1:3 到 3:1 之间。`gpt-image-2` 及之后的 2.x 模型至少需要 655,360 像素，例如 1024x640 | `1024x1024`、`1792x1024`、`1024x1792` | `256x256`、`512x512`、`1024x1024` |
| 质量 | `auto`、`low`、`medium`、`high`；2.5 和 2.6 模型上还有 `xhigh` 和 `max` | `standard`、`hd` | `standard` |
| 每条消息的图片数 | 1 到 4 | 1 | 1 到 4 |
| 格式和背景 | PNG、WebP 或 JPEG；自动、透明（PNG 或 WebP）或不透明 | 无 | 无 |

在 `dall-e-*` 模型上，把尺寸或质量设为 `auto` 时不会发送该值，因此使用 OpenAI 自己的默认值。

此浏览器按对话保存尺寸、数量、格式、背景和预设，因此对话打开时会使用你上次在其中用过的值。质量与对话本身一起保存。

<a id="image-presets"></a>

### 预设 <kbd>0.9.25 新增</kbd>

预设是一组有名称的图像选项。内置的有五个：

| 预设 | 尺寸 | 质量 | 格式和背景 |
|---|---|---|---|
| **Draft square**（草稿方图） | `1024x1024` | `low` | |
| **Photo landscape**（横向照片） | `1536x1024` | `medium` | |
| **Portrait**（竖向） | `1024x1536` | `medium` | |
| **Wallpaper 4K**（4K 壁纸） | `3840x2160` | `high` | |
| **Sticker**（贴纸） | `1024x1024` | `medium` | PNG，透明背景 |

在 **Preset** 中选择一个预设，会设置它指定的字段，选择器下方的提示会说明设置了什么。对话的模型不接受的字段会保留原值，提示会写出它：`Not for dall-e-3: size 3840x2160. Those fields keep what they show.` 选择预设之后你再更改的值优先于预设。

**Save as preset…** 会询问名称，并保存字段中显示的尺寸、质量、数量、格式和背景。如果名称以前用过，会先询问：`A preset "Name" exists. Replace it with the options shown now?`

- 你自己的预设最多 30 个，名称最多 40 个字符。
- 名称不能与内置预设相同（不区分大小写），也不能包含控制字符或不可见字符。
- 你的预设保存在中继上，因此每个浏览器、每个图像对话都会提供它们，智能体也可以指定它们。
- 要删除它们，请在 [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai) 下的 **Image presets**（图片预设）列表中，点击每个预设旁边的 **Delete**（删除）。内置预设带有 *built-in*（内置）标签，不能删除。

一条消息会保留它发送时的选项：之后更改或删除预设，不会改变仍在队列中等待的消息。

<a id="image-progress"></a>

### 图片生成期间 <kbd>0.9.25 新增</kbd>

回复的气泡会显示图片的生成过程：

1. **Making the image**（正在生成图片）、一个计时器（`0:12`），以及一行写有尺寸、质量、数量和模型的文字，例如 `1536x1024 · high · 2 images · gpt-image-2.5-flare`。下方每张图片有一个占位框，形状与请求的尺寸一致，因此图片到达时布局不会移动。
2. OpenAI 以流的方式发送的预览，每张图片两张。每张预览都会在它的占位框中取代上一张。`dall-e-*` 模型不发送预览。
3. 完成的图片，作为回复。

如果第一次尝试失败、第二次开始，计时器旁会显示 *trying again*（正在重试），占位框会重新开始。

预览只显示在你打开的浏览器中。它们不属于对话记录、[分享视图](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)、[媒体库](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#gallery)，也不属于智能体读取的内容；无论这一轮成功与否，它们的文件都会在这一轮结束时删除。

<a id="image-edit"></a>

### 编辑与后续消息

新消息会生成一张全新的图片。要修改已有的图片，请使用它下方的 **Edit this image**（编辑此图片）：

1. 按图片下方的 **Edit this image**。输入区上方会出现一个小标签，显示 *Editing*（正在编辑）和图片的名称，并带有一个取消按钮，输入框会提示 `Describe how to edit this image…`。
2. 输入要更改的内容并发送。中继会把这张图片和你的文字发送到 Images API 的编辑路由，新图片会作为回复出现。
3. 新图片同样有 **Edit this image**，还有一个 **Edited from previous image**（由上一张图片编辑而来）链接，可以跳回它所来自的那张图片。

由于编辑从你按下按钮的那张图片开始，你可以分支：再次编辑较早的图片，而不会把后面的图片带进来。消息发送后，小标签会清除。

你也可以在图像对话中给消息[附加你自己的图片](https://github.com/oar-sh/oar/wiki/%E8%BE%93%E5%85%A5%E5%8C%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#attachments)。<kbd>0.9.25 新增</kbd> 所有附加的图片都会按你附加的顺序用于编辑，第一张作为基础；0.9.25 之前只使用第一张。你设置的格式和背景也会发送给 OpenAI。

0.9.28 之前，**Edit this image** 可以用 [**Settings → Features**（设置 → 功能）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#features)中的 *Generated-image continuity*（生成图片连续性）关闭。该开关已经移除，按钮始终存在。

<a id="image-storage"></a>

### 图片存放在哪里

中继把每张生成的图片作为文件保存在主机上，位于 Copilot CLI 的会话状态文件夹（`~/.copilot/session-state`，或 `COPILOT_SESSION_STATE_DIR` 指定的文件夹）中对应对话的下面。它从那里在对话中显示这些图片，[只读分享链接](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)也会显示它们。只要对话还在，它们就会保留；删除对话会删除它的图片。<kbd>0.9.25 新增</kbd> 正在运行的一轮的预览在这一轮结束前放在它们旁边的 `partials` 文件夹中。这些图片也会出现在[媒体库](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#gallery)中，带有 ✨ 标记。

<a id="image-failures"></a>

### 请求失败时 <kbd>0.9.25 新增</kbd>

一条消息最多向 OpenAI 发出两次请求。

- **时间。** OpenAI 生成新图片有 3 分钟时间，编辑有 5 分钟，都包括预览的流。这两个限制是 `config.json` 中的 [`openaiImageGenerateTimeoutMs` 和 `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#turns)。
- **再试一次。** 超时、服务器错误，或连接、预览流中途断开，都会再试第二次。如果仍然失败，这一轮会结束，并附上一条说明，指出该请求是否可能已被计费，例如 `OpenAI did not answer within 180 s (tried twice); the request may have been billed; retry the message.`
- **不再重试。** OpenAI 的拒绝（包括速率限制或额度用尽）会立即结束这一轮，并显示 OpenAI 的消息：`OpenAI refused the image request (400): …`。只有一个例外：拒绝流相关字段的 OpenAI 兼容端点，会再收到一次不带这些字段的请求，这就是第二次请求。
- **两次都可能被计费。** 如果第一次尝试可能已到达 OpenAI，而第二次尝试成功了，回复会在它的那一行之后说明：`Note: OpenAI did not answer the first try within 180 s; it was sent once more and the first try may have been billed as well.` 无法连接的端点也会再试一次；如果根本无法连接 OpenAI，就没有这样的说明：`OpenAI could not be reached; nothing was billed; retry the message.`
- **绝不重新排队。** 请求已经发出的图片轮次不会回到队列中；调用期间中继重启会结束这一轮，并附上“may have been billed”说明。0.9.25 之前，失败的图片轮次最多会回到队列五次，每次都是一个新请求，最后以“Relay timeout after 5 attempts”结束。

<a id="image-not"></a>

### 图像对话没有什么

请求只包含你的文字，编辑时再加上那些图片。因此没有可读写的工作目录、没有工具、没有来自智能体的提问、不能引导正在运行的一轮、没有后台任务，也没有压缩。**Mode** 字段仍会显示，但没有效果；见[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai-image)。除了请求本身，中继主机上不会运行任何东西。

<a id="image-agents"></a>

### 图像对话中的智能体 <kbd>0.9.25 新增</kbd>

其他会话中的智能体，无论在本中继还是已配对的中继上，都可以用 `relay_tool` 启动一个图像对话并向它发送提示词：每一轮都可以指定尺寸、质量、数量、格式、背景或预设，还可以提供中继文件中的图片来编辑。它的轮次和你的一样会产生费用，并计入[每日上限](#daily-cap)。见[智能体会话](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#images)和 [`relay_tool` 参考](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#images)。

<a id="costs"></a>

## 费用

两个提供商都向你的 OpenAI 账户计费，或者向你的端点所属的账户计费。OAR 不计量 OpenAI 智能体：它的轮次没有费用行，其 token 显示在 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tokens) 的 **Copilot** 选项卡上。请在你的提供商控制台中关注这部分花费。智能体的一轮可能产生许多次模型请求，因为每个工具步骤都是另一次往返。

<a id="image-costs"></a>

### 图片轮次的费用 <kbd>0.9.25 新增</kbd>

中继会在图片轮次的每次尝试结束时为它计价，依据是 OpenAI 报告的用量和 OpenAI 公布的该模型价格，OAR 把这些价格保存在自己的一张表中。你会在三个地方看到费用：

- **回复行**末尾显示费用：`2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`。其中一部分是估算时会加上 *(estimate)*（估算），表中没有的模型会加上 *(price unknown, estimated)*（价格未知，估算）。从[每日上限](#daily-cap)的 80% 起，它还会写出今天的花费：`· today USD 4.10 of 5.00 (82 %)`
- **对话的 `︙` 菜单**中有一行显示该对话的图片的费用：`OpenAI images: USD 0.84 in this chat (4 images)`
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai-images)** 有一个 **OpenAI images**（OpenAI 图片）选项卡，显示今天、本月和上限。

如果某次尝试可能仍被计费，但 OpenAI 没有报告用量（超时、服务器错误、连接或流中断），中继会根据模型、尺寸和质量记入一个估算值：图片的输出、每张已到达的预览 100 个输出 token，以及对输入的预估（提示词 500 个 token，每张附加图片 4,000 个 token），因为 OpenAI 不公布输入数量。表中没有的模型，按表中该尺寸和质量的最高价格记账。这些是 OAR 的数字，不是 OpenAI 的账单：OpenAI 的用量页面列有该密钥上的每个请求。

<a id="daily-cap"></a>

### 每日上限 <kbd>0.9.25 新增</kbd>

图片轮次一天的费用达到 **USD 5** 后，中继就会停止图片轮次，除非你在 [**Settings → Providers → OpenAI → Daily image cap (USD)**（设置 → 提供商 → OpenAI → 每日图片上限，美元）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai)下更改上限。`0` 表示无上限；<kbd>0.9.46 新增</kbd> 其他任何上限都至少为 USD 0.01（此前更小的值会被四舍五入为 0，即无上限）。一天按中继的本地日期计算，在午夜重新开始。<kbd>0.9.46 新增</kbd> 流水线的[音频步骤](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#audio)有它自己的上限 **Daily audio cap (USD)**（每日音频上限，美元），默认 USD 2，工作方式相同。

- **每次请求之前**，中继会把该请求的估算值加到今天已经产生的费用上，包括估算值和仍在运行的请求。如果总和会超过上限，请求就不会发送，这一轮以一条说明结束，例如 `Today's estimated OpenAI image spend on this relay, USD 4.95, and this turn's estimate, USD 0.17, would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.`，并带有一个打开该设置的 **OpenAI image cap**（OpenAI 图片上限）按钮。
- **达到上限后**，发给图像模型的新消息会在排队之前被拒绝，无论来自你还是智能体，并提示 `Nothing was sent.` 已经在运行的一轮会完成。使用其他模型的对话从不受影响。
- **警告。** 从上限的 80% 起，图像对话会在输入区上方以琥珀色显示今天的花费：`Today's OpenAI image spend: USD 4.10 of 5.00`；达到上限时变为红色：`Daily image cap reached: image turns are refused until tomorrow (relay time) or until you allow more today in Settings → Providers → OpenAI`
- **今天放行。** 在上限输入框下方、其说明文字和今天花费的那一行之下，**Allow past the cap for today**（今天允许超出上限）让图片轮次可以运行到中继时间的午夜；达到上限后，这个按钮变为 **Allow for today**（今天允许）。**Stop allowing**（停止允许）会撤销它。只有你能在设置中这样做：智能体和已配对的中继都不能。

<a id="compare"></a>

## 对比

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| 运行的是什么 | Copilot 运行时，使用你的密钥 | 中继，调用 Images API |
| 需要 Copilot CLI | 已安装并运行过一次 | 已安装并运行过一次 |
| 回复 | 文字、代码、工具活动 | 每条消息 1 到 4 张图片，附带费用行 |
| 模型 | 已发现的对话模型 | `gpt-image-*` 和 `dall-e-*` |
| New Chat 中的选择器 | **Reasoning effort** | **Quality** 和 **Size** |
| 输入区设置 | **Effort** | **Preset**、**Quality**、**Image size**、**Count**、**Format**、**Background** |
| 工具、工作目录、中继模式 | 是 | 否（**Mode** 字段没有效果） |
| 引导、后台任务、提问卡片 | 是 | 否 |
| 后续消息 | 对话继续 | **Edit this image**，或附加的图片 |
| 花费 | OAR 不计量 | 按轮计价，有[每日上限](#daily-cap) |

<a id="troubleshooting"></a>

## 无法正常工作时

| 你看到的 | 原因与解决方法 |
|---|---|
| **Provider** 中没有 OpenAI (BYOK) 和 OpenAI Image (BYOK) | 没有保存密钥，或启用开关已关闭。打开 **Settings → Providers → OpenAI**。 |
| 开始对话时出现 `OpenAI API key is not configured` | 没有保存密钥。重新保存一个。 |
| `Save an OpenAI API key before enabling OpenAI.` | 你在没有保存密钥的情况下打开了开关。输入密钥并按 **Save OpenAI settings**。 |
| 保存后出现模型发现失败的提示，例如 `OpenAI model discovery failed (401)` | 端点拒绝了密钥，或基础 URL 有误。设置已保存；修正密钥或 URL 后再次保存。 |
| `OpenAI model "name" is not available` | 该模型不在已保存的列表中。检查端点的模型列表，或在 [**Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#select-models) 中按 **Refresh**（刷新）。 |
| 图像对话没有可选的模型 | 端点没有列出任何 `gpt-image-*` 或 `dall-e-*` 模型。 |
| `Name a model: … No session was created.` | <kbd>0.9.43 新增</kbd> 智能体不指定模型而启动图像对话，而它自己会话的模型不能生成图像。指定拒绝答复中列出的某个图像模型，或在 [**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#select-models) 中开启模型。 |
| `OpenAI refused the image request (401): …` 或其他状态码 | 端点拒绝了请求。状态码后面跟着 OpenAI 的消息。常见原因是密钥错误、无权访问该模型，或尺寸或质量被拒绝。 |
| `OpenAI could not be reached; nothing was billed; retry the message.` | 中继无法连接到端点。检查基础 URL 和主机的网络。 |
| 回复以 `the request may have been billed; retry the message.` 结尾，例如 `OpenAI did not answer within 180 s (tried twice); …` | OpenAI 没有及时应答、返回了服务器错误或连接中断，或者中继在调用期间重启了。中继最多尝试两次，绝不会尝试第三次：只有在费用可以接受时才重试。较慢的端点可以用 [`openaiImageGenerateTimeoutMs` 和 `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#turns) 获得更多时间，最多 5 分钟。见[请求失败时](#image-failures)。 |
| **Custom…** 下方出现一行红字，消息留在输入区 | 该尺寸不是模型接受的尺寸。见[图像对话中的输入区](#image-composer)中的表格。 |
| **Preset** 下方出现 `Not for <model>: …` | 该预设指定了该模型不接受的字段；该字段保留原值。 |
| 输入区上方出现 *Daily image cap reached*（已达每日图片上限），回复以 `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.` 结尾，或智能体的发送被拒绝并返回 `OPENAI_IMAGE_DAILY_CAP_REACHED` | 今天的图片花费已达到[每日上限](#daily-cap)。在失败的回复上按 **OpenAI image cap**，或打开 **Settings → Providers → OpenAI**：提高 **Daily image cap (USD)**，或按 **Allow for today**。上限在中继时间的午夜重新开始。 |
| 使用 `gpt-image-*` 模型的 Copilot 对话被拒绝：`"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>0.9.25 新增</kbd> Copilot 运行时无法生成图片。Copilot 的模型列表不包含这些模型；请开始一个 OpenAI Image 对话。 |
| 编辑时提示 `The parent generated image is unavailable` | 图片的文件已从主机上消失。从一张新图片开始。 |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | 见[关闭或删除密钥](#off)。 |
| OpenAI 智能体无法启动 | 检查主机上是否安装了 Copilot CLI（见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)），以及模型是否适合该端点，包括上面提到的传输格式。 |
| 对话失败，提示 *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* | <kbd>0.9.28 新增</kbd> 中继没有找到 Copilot CLI 运行时，而 OpenAI 和 OpenAI Image 对话也需要它。从 **Settings → Providers → Copilot** 安装 CLI，或者自行安装并运行一次 `copilot --version`，然后重新发送。见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)。 |

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/providers/openai/">oar.sh/zh-cn/docs/providers/openai/</a> 的副本。在此处所做的更改会被覆盖。</sub>
