<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/GitHub-Copilot) · [Deutsch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

GitHub Copilot 使用中继主机上已登录的 Copilot CLI。<kbd>0.9.30 新增</kbd> 它和其他提供商一样有一个开关：已在使用中的中继会让它保持开启，新中继只有在已安装 Copilot CLI 且它已运行过一次时才会开启它（见[开启和关闭 Copilot](#switch)）。每个对话都在一个无头 worker 中运行，基于 Copilot CLI 自带的 SDK。它为你提供引导、[后台任务面板](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#panel)和[多选问题](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#several)。

使用你自己密钥的 OpenAI 以及 OpenAI Image 运行在同一个 worker 上，因此本页关于 CLI 和 worker 的部分同样适用于它们。它们的密钥和模型见 [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) 页面。

<a id="needs"></a>

## 你需要什么

- 中继主机上**已登录的 Copilot CLI**。可以从 [**Settings → Providers → Copilot**（设置 → 提供商 → Copilot）](#install)安装，也可以用 `npm install -g @github/copilot` 安装，然后在中继主机的终端中运行一次 `copilot` 并登录。你的 GitHub 账户需要一个包含 Copilot CLI 的 Copilot 套餐。OpenAI 和 OpenAI Image 对话需要安装 CLI 并运行过一次，但不需要登录。
- **Copilot CLI 1.0.113 或更高版本。** <kbd>0.9.33 新增</kbd> Copilot SDK 在 1.0.113 中改变了会话的设置方式，OAR 只支持新的这种方式。使用更旧的 CLI 时，Copilot、OpenAI 或 OpenAI Image 的一轮会失败，提示 *The installed Copilot SDK … is older than 1.0.113, which this OAR needs. Update the Copilot CLI …*，模型列表和会话导入也会因同样的消息而停止。请在 [**Settings → Providers → Copilot**](#install) 中用 **Update**（更新）更新，或在中继主机上运行 `copilot update`，然后重新发送；无需重启中继。
- **无需重启中继。** <kbd>0.9.28 新增</kbd> 每当 Copilot、OpenAI 或 OpenAI Image 对话的 worker 启动时，中继都会查找 CLI 的运行时，因此在中继运行期间安装或更新的 CLI 会被下一个对话使用。
- **已登录的 GitHub CLI（`gh`）**（可选），只用于 [**Check Usage**（查看用量）](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#copilot)中的 Copilot 卡片。也可以改用 `GH_TOKEN` 或 `GITHUB_TOKEN` 中的令牌。

<a id="install"></a>

### 从设置安装和更新 CLI <kbd>0.9.28 新增</kbd>

在 [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#copilot) 的顶部，**GitHub Copilot CLI** 一行显示 CLI 是否已安装、它的版本和位置。它的按钮取决于当前状态：

| 按钮 | 何时出现 | 作用 |
|---|---|---|
| **Install**（安装） | 没有找到 CLI | 请你确认，并说明要运行的命令和写入的文件夹。在 Linux 和 macOS 上，它运行 GitHub 的安装脚本（`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`），把 `copilot` 放到 `~/.local/bin`。在 Windows 上，它运行 `npm install -g @github/copilot`。 |
| **Update**（更新） | 找到了 CLI | 请你确认，然后运行 `copilot update`。 |
| **Cancel**（取消）/ **Dismiss**（关闭） | 运行进行中 / 运行结束后 | 停止运行 / 清除结果。 |

- **只接受经过校验的下载。** 在 Linux 和 macOS 上，只有当脚本已用该版本的校验和文件核对过下载内容时，才会安装。为此中继主机需要 `sha256sum` 或 `shasum`。如果没有进行校验，安装会失败，之前的 `copilot` 保持原样。在 Windows 上，npm 会用注册表的完整性哈希核对软件包。
- **没有终端，不改配置文件。** 脚本在没有终端的情况下运行，因此从不要求修改你的 shell 配置文件。即使 `~/.local/bin` 不在你的 `PATH` 中，中继也能在那里找到 `copilot`。
- **首次运行。** SDK 只有在 CLI 首次运行之后才存在。安装或更新之后，中继会运行一次 `copilot --version`，这会解包 CLI，可能需要几秒钟；只有随后找到了 SDK，它才把这次运行算作完成。此后启动的 Copilot 对话就会使用它。
- **以其他方式安装的副本。** `copilot update` 写入你的用户缓存，从不写入 CLI 的安装文件夹，因此对于用 npm、Homebrew 安装或安装到系统文件夹中的 CLI，**Update** 同样有效。这样的副本不会在面板中重新安装或删除；该行会说明这一点。不在中继的 `PATH` 中、不在 `~/.local/bin`、不在 `/usr/local/bin`、在 Windows 上也不在 `%APPDATA%\npm` 中的 `copilot` 会显示为未安装，**Install** 会再添加一个副本，与它共用登录和缓存。
- **在终端中登录。** 面板不会替你登录。在中继主机的终端中运行一次 `copilot`，按它的提示登录。

输出会以 **Install log**（安装日志）的形式流式显示在面板中，在其他设备上也能看到。另见[安装或更新提供商的 CLI](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#cli)。

<a id="finding"></a>

### OAR 如何找到 CLI

worker 驱动 Copilot CLI 自带的运行时：CLI 某个版本文件夹中的 `copilot-sdk` 文件夹。中继不会为 Copilot 下载任何东西。它搜索以下文件夹，并采用找到的最新版本：

| 系统 | 文件夹 |
|---|---|
| Linux | `~/.cache/copilot/pkg`、`~/.copilot/pkg`，然后是 `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`、`~/.copilot/pkg`，然后是 `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg`，然后是 `~/.copilot/pkg` |

在 Linux 上，如果你设置了 `XDG_CACHE_HOME` 和 `XDG_DATA_HOME`，这些文件夹会随之变化。设置 `COPILOT_PKG_DIR` 可以添加一个要搜索的文件夹，设置 `COPILOT_SDK_PATH` 则直接指定运行时的 `copilot-sdk` 目录。0.9.28 之前，中继在 macOS 上搜索的是 `~/Library/Application Support/copilot/pkg`，而 CLI 并不把版本放在那里。

如果什么都没找到，worker 不会启动，该轮会失败，并显示一条列出所搜索文件夹的消息：

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## 开启和关闭 Copilot <kbd>0.9.30 新增</kbd>

[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#copilot) 顶部的 **Enable GitHub Copilot**（启用 GitHub Copilot）会像其他提供商的开关一样开启和关闭该提供商。它下方的一行会说明当前状态：

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **更新到 0.9.30 之后**，已在使用中的中继（它有对话，或有你做过的设置）会让 Copilot 保持开启。什么都不会改变。
- **新中继**只在首次启动时决定一次：已安装 Copilot CLI 且它已运行过一次（即它的版本文件夹已解压到 CLI 的[包缓存](#finding)中，`copilot --version` 就会做到这一点）时开启，否则关闭。`COPILOT_SDK_PATH` 不算在内。之后再安装 CLI 不会开启它；这时 CLI 那一行会显示 *Switch Copilot on above to use it.*（在上方开启 Copilot 即可使用它。）在这里开启它就够了。
- <kbd>0.9.31 新增</kbd> 如果在 0.9.31 或更高版本的某次启动时，为使用中的中继保持 Copilot 开启的**数据库更新失败**，Copilot 会保持关闭，直到之后某次启动应用了该更新，或者你在这里开启它；中继的日志会写出 *migration 0043 failed*。在此期间，不会根据 CLI 来决定开关。
- **开启它**会重新读取 Copilot 的模型列表。

Copilot 关闭期间：

- 它不在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#provider) 中，它的模型会从模型列表和 [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#select-models) 中消失，[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#copilot) 也没有 Copilot 选项卡。
- 无论是启动时还是安装 CLI 之后，中继都不会[导入 Copilot 会话](#import)，也不会读取 Copilot 的模型列表。
- Copilot 对话保留其历史记录，但不接受消息。输入区被锁定，显示 *Copilot is switched off on this relay. Switch it on in Settings → Providers → Copilot to continue this chat.*，按钮显示为 **Copilot settings**（Copilot 设置）。智能体的 `send` 会被以 `409 COPILOT_SWITCHED_OFF` 拒绝。以其他方式（定时任务、中继事件、计划卡片的操作、恢复的轮次）排队的消息，或者已在排队的消息，都会失败，并给出同样的建议和一个 **Copilot settings** 按钮。开启 Copilot 后重新发送该消息即可；不会有任何内容被移到另一个提供商。
- 关闭期间不会启动任何 Copilot worker：中继启动时不会，取消归档 Copilot 对话时不会，手动启动时也不会，手动启动会被以 `409 COPILOT_SWITCHED_OFF` 拒绝。该对话中等待的消息会改为失败，并附上开关的说明。<kbd>0.9.31 新增</kbd> 这同样适用于开关关闭前刚接收的消息；中继在更新后替换的 Copilot worker 会被停止，不会再次启动。
- <kbd>0.9.31 新增</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#delete) 会移除 Copilot 对话而不启动 Copilot：它的会话会留在 Copilot CLI 的会话文件夹中。从 Copilot 重新加载对话的历史记录会被拒绝，并说明原因。
- <kbd>0.9.31 新增</kbd> 在 Copilot 对话中使用 [`/compact`](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#refused) 会被拒绝，并说明原因；不会创建或归档任何东西。压缩其他提供商上的对话不受影响。
- 没有打开对话时，输入区不会自行开始对话：它的按钮显示为 **New chat**（新建对话），会打开 New Chat，你在那里选择提供商。
- 0.9.30 或更高版本上的[已配对的中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)及其智能体会把 Copilot 视为未设置。仍在 0.9.29 上的中继会把它列为已设置，但针对 Copilot 的 [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#create-session) 照样会被拒绝，也不会创建任何东西。

[OpenAI 和 OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) 有自己的开关。它们需要安装 Copilot CLI，但不需要 Copilot 的开关或它的登录。缺少 CLI 时，**OpenAI** 子选项卡会显示 *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is needed.*（需要 GitHub Copilot CLI：OpenAI 对话在它的 worker 中运行。不需要 Copilot 登录。），并带有一个 **Install**（安装）按钮。

<a id="worker"></a>

## Copilot 如何运行

每个 Copilot 对话在中继主机上都有自己的 worker 进程，它在没有终端的情况下驱动 Copilot CLI 的运行时。在它上面你可以使用：

- <kbd>0.9.3 新增</kbd> [**Steer**（引导）](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#sending)：一轮期间你发送的消息会进入正在运行的一轮。当提问卡片或审批打开、该轮正在压缩或有工具调用正在运行时，按钮显示 **Queue**（加入队列）。
- <kbd>0.9.3 新增</kbd> 输入区[任务面板](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#panel)中的后台智能体和分离的 shell，每个都有一个可用的 **Stop**（停止）。回复上的 **Stop** 只结束回复；后台智能体继续运行，由它们自己的 **Stop** 控制。
- <kbd>0.9.3 新增</kbd> 多选问题：模型可以把问题标记为多选，选项卡片上有一个 **Select several**（多选）开关。卡片会等待回答 8 小时。
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) 作为一个工具。对于 [`preview`](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，智能体会被告知如何调用中继的预览 API。
- 原生的 plan 和 autopilot 模式：*plan* 拒绝任何非只读操作，*ask* 在每个此类操作之前询问。见[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- 在上下文窗口达到 80% 时在后台压缩，达到 95% 时进行阻塞式压缩。见[压缩](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- 静默监视：静默 120 秒后判定一轮失败，模型请求期间为 300 秒，工具运行期间为 30 分钟。见[轮次与队列](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。
- **Check Usage** 的 Copilot 卡片中的 **Last SDK worker turn**（SDK worker 的上一轮）。

worker 没有终端（TUI）视图，也没有内置的 Copilot CLI 斜杠命令。它的输出写入[日志文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#logs)中它自己的 `worker-<session>.log`。

<a id="settings"></a>

## 设置

**Settings → Providers → Copilot** 中有 <kbd>0.9.30 新增</kbd> **Enable GitHub Copilot**（见[开启和关闭 Copilot](#switch)）和 **GitHub Copilot CLI** 一行，见[从设置安装和更新 CLI](#install)。0.9.28 之前，这里还有 **Copilot engine**（Copilot 引擎）下拉框和 **Save Copilot settings**（保存 Copilot 设置）；见 [0.9.28 中移除的内容](#removed)。

其他影响 Copilot 会话的设置位于别处：

| 设置 | 默认值 | 对 Copilot 的影响 |
|---|---|---|
| [**Settings → General → Background task timeout**（设置 → 常规 → 后台任务超时）](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#timeout) | 4 小时 | 回复之后，仅剩后台智能体和分离的 shell 时，它们还能让会话保持运行多长时间。之后它们会被停止。0 表示没有上限；最大值为 10 小时。 |
| [**Settings → General → Max turn duration**（设置 → 常规 → 单轮最长时长）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#general) | 60 分钟 | 一轮在中继将其重新排队之前最长可以运行的时间。 |

<a id="models"></a>

## 模型

中继在启动几秒后从已安装的 Copilot CLI 运行时读取模型列表。每个模型显示运行时所报告的推理强度和上下文窗口。列表以 `auto` 开头，然后按厂商分组（OpenAI、Anthropic、Google、xAI、Microsoft、Azure OpenAI、Moonshot AI，然后其他厂商按字母顺序），最新版本排在前面。

在第一次发现之前，新的中继提供 `gpt-5.4`、`gpt-5.4-mini`（默认）、`gpt-5.3-codex`、`claude-sonnet-4.6` 和 `claude-haiku-4.5`。

<kbd>0.9.25 新增</kbd> 运行时还会列出图像模型 `gpt-image-*` 和 `dall-e-*`，但它无法运行这些模型。它们不会出现在 Copilot 的列表中；以这类模型开始的 Copilot 对话，或切换到这类模型的 Copilot 对话，会被拒绝，提示 `"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` 图片要在 [OpenAI Image 对话](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image)中生成。

在对话的 `︙` 菜单中使用 [**🤗 Select Models → Copilot**（选择模型 → Copilot）](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#select-models)选择哪些模型出现在输入区中，然后按 **💾 Save enabled models**（保存已启用的模型）。**Refresh**（刷新）会重新读取列表。如果列表看起来过时，请按 **Refresh**。

<a id="usage"></a>

## 用量

- **在回复下方**，Copilot 的一轮会显示它的用量：`+N` 表示额度，括号中是占你每月套餐的比例，以及 `month N% left`。`stale` 标签表示该轮的数字无法刷新。只有 Copilot 的轮次才有这一行；其他提供商（包括 OpenAI）不使用 Copilot 额度。
- **在标题栏中**，会话行会汇总整个对话，例如 `Session: 1.25 AIC used`。
- **在 Check Usage 中**，在 `︙` 菜单中打开 [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#copilot) 并选择 Copilot 选项卡，查看实时配额（AI 额度或高级请求、对话和套餐）。它会添加 **Last SDK worker turn**：该轮实际花费的额度、它的 token 和模型调用。这些是单轮的数字，不是累计总数，并且该部分会在七天后消失。
- <kbd>0.9.20 新增</kbd> **Tokens。** Copilot 选项卡也有每个选项卡都有的 [Tokens 部分](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tokens)：此中继上的 Copilot 轮次按今天、本月和全部时间统计，并按模型分列，缓存写入和缓存读取分开列出。使用你自己的 OpenAI 密钥运行的轮次单独成组，即 **Tokens — own OpenAI key**（Tokens，自己的 OpenAI 密钥）。
- <kbd>0.9.28 新增</kbd> **图表。** Copilot 不报告每轮的花费，因此该选项卡的[图表](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#charts)显示 **Daily tokens**（每日 token）和 **Where the tokens go**（token 用在哪里），并为你自己的 OpenAI 密钥另有一组。

Copilot 卡片通过 `gh` 读取你的账户。如果你不使用 `gh`，请在中继的环境中设置 `GH_TOKEN` 或 `GITHUB_TOKEN`。

<a id="import"></a>

## 导入你已有的会话

中继启动时会导入主机上存储的 Copilot 会话，使它们连同历史记录出现在[你的列表](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#import)中。它通过已安装的 Copilot 运行时读取这些会话。如果运行时不可用，导入会报告为失败。中继不会根据文件进行猜测。<kbd>0.9.30 新增</kbd> Copilot 关闭期间，什么都不会导入。

删除这样的会话只会隐藏它：Copilot CLI 自己的会话会保留，因为中继从未运行过它。

<kbd>0.9.28 新增</kbd> 删除中继运行过的 Copilot、OpenAI 或 OpenAI Image 对话时，也会删除它的 Copilot CLI 会话，只尝试一次。如果删除失败，对话照样会被删除，中继日志会显示 *[delete] Copilot session … was not deleted: …*，该会话的状态留在 `~/.copilot/session-state/` 下。不会重试。

<a id="environment"></a>

## 环境变量

在中继进程的环境中设置这些变量，然后重启中继。

| 变量 | 作用 |
|---|---|
| `COPILOT_SDK_PATH` | Copilot CLI 运行时的 `copilot-sdk` 目录，取代包缓存中最新的那个 |
| `COPILOT_PKG_DIR` | 一个额外的包缓存，用于搜索运行时 |
| `GH_TOKEN`、`GITHUB_TOKEN` | 供 **Check Usage** 中 Copilot 卡片使用的 GitHub 令牌，取代 `gh auth token` |

<a id="limits"></a>

## 限制

- 没有可以连接的终端。
- 中继判定一轮失败之前，会给它 2 分钟无任何运行的静默时间，模型请求期间 5 分钟，工具运行期间 30 分钟。等待提问卡片的一轮永远不会被视为卡住。这些时间窗口见[轮次与队列](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。
- 使用你自己密钥的 OpenAI 对话运行在同一个 worker 上，但花费的是你的密钥，因此它的轮次不带 Copilot 用量行。

<a id="removed"></a>

## 0.9.28 中移除的内容

- **扩展引擎**，以及 **Copilot engine** 下拉框和 **Save Copilot settings**。Copilot 只运行在上文所述的 worker 上。设置为 Extension（扩展）的中继会改在 worker 上运行，并在启动时在日志中说明一次。更新后仍在运行的旧引擎 Copilot CLI 会话不会再收到新的一轮；当它的对话迎来下一轮时，它会被停止。更新前加载的页面在重新加载之前仍会显示该下拉框，更改它会显示 *Failed to update Copilot settings*。
- **找不到 SDK 时回退到扩展引擎。** 这样的中继在安装 CLI 并运行一次之前没有 Copilot。
- **`oar copilot`**，即连接着中继的 Copilot 终端会话。请用 `oar start` 或服务启动中继；见 [`oar copilot`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#copilot)。
- **Copilot 会话的终端视图**和 **🖥️ Inspect tmux console**（查看 tmux 控制台）；见 [tmux 控制台](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tmux)。
- 输入区中的 **Copilot CLI 斜杠命令**，以及把你自己的 Copilot CLI 会话接入某个对话。

<a id="troubleshooting"></a>

## 无法正常工作时

| 发生了什么 | 原因与解决方法 |
|---|---|
| Copilot、OpenAI 或 OpenAI Image 对话失败，提示 *Copilot SDK not found* | 中继在消息列出的文件夹中没有找到 Copilot CLI 运行时。在 [**Settings → Providers → Copilot**](#install) 中按 **Install** 或 **Update**，这也会运行一次 CLI；或者用 npm 安装它并运行 `copilot --version`。然后重新发送；无需重启中继。 |
| <kbd>0.9.33 新增</kbd> 一轮失败，提示 *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* | 中继主机上的 Copilot CLI 比 1.0.113 旧。更新它（设置中的 [**Update**](#install)，或 `copilot update`），然后重新发送。见[你需要什么](#needs)。 |
| Copilot CLI 更新后对话立即失败 | SDK 在中继自己的 Node.js 上运行 CLI 的运行时。检查这个 Node.js 的版本是否达到该 CLI 版本的要求。 |
| **Install** 失败，提示 *did not check the download against its checksum file* 或 *neither sha256sum nor shasum is installed* | 中继只安装经过脚本校验的下载。在中继主机上安装 `sha256sum`（coreutils）或 `shasum`，或者等 GitHub 恢复响应后再试。之前的 `copilot` 保持原样。 |
| 回复说 Copilot 运行时无法认证 | 在中继主机上运行 `copilot` 并登录，然后重新发送消息。 |
| 回复说 GitHub Copilot 在此计费周期内没有剩余的 AI 额度 | 套餐已用完。打开 **Check Usage** 查看重置时间并在之后重试，或把对话切换到另一个提供商。中继不会对此重试。 |
| <kbd>0.9.30 新增</kbd> Copilot 对话显示 *Copilot is switched off on this relay* | Copilot 的开关已关闭。在 [**Settings → Providers → Copilot**](#switch) 中开启它，然后重新发送消息。在新中继上，如果首次启动时没有安装 CLI，或者它还没有运行过一次，Copilot 一开始就是关闭的。 |
| <kbd>0.9.30 新增</kbd> **New Chat** 中没有 Copilot | Copilot 已关闭；见[开启和关闭 Copilot](#switch)。 |
| `oar copilot` 说该命令已被移除 | Copilot 在中继的网页中运行。用 `oar start` 启动中继。 |
| 模型列表过时或有误 | **🤗 Select Models → Refresh**。 |
| 回复下方没有用量行 | 只有 Copilot 的轮次会记录它。 |

不依赖于提供商的智能体会话、中继模式和其他行为，按[会话](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)和[智能体协作](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)各页所述工作。

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/providers/github-copilot/">oar.sh/zh-cn/docs/providers/github-copilot/</a> 的副本。在此处所做的更改会被覆盖。</sub>
