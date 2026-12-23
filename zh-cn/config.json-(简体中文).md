<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/config.json) · [Deutsch](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`config.json` 是中继自己的配置文件：其中有它的端口、谁可以访问它、决定一轮何时算作卡住的计时器，以及可选的隧道和[预览通道](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。`oar setup` 会创建它。设置向导不会询问的所有内容，都由你手动编辑。

你在网页界面中设置的大部分内容不在这个文件中。见[网页界面中的设置与环境变量](#ui-and-env)。

<a id="location"></a>

## 文件在哪里

| 安装方式 | 路径 |
|---|---|
| 在 macOS、Linux 和 WSL 上全局安装 | `~/.oar/config.json` |
| 在 Windows 上全局安装 | `%APPDATA%\oar\config.json` |
| 设置了 `OAR_STATE_ROOT` 的全局安装 | 该文件夹中的 `config.json` |
| git 检出 | 检出目录中的 `server/config.json` |

`OAR_STATE_ROOT` 会移动全局安装的整个状态文件夹（配置文件、数据和日志）；见 [OAR 在哪里保存它的文件](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#files)。

`COPILOT_WEB_RELAY_CONFIG` 让中继使用某一个文件，无论它在哪里，但仅限于不通过 `oar` 自己的启动器、而是用 `node server/server.js` 启动中继的情况。`oar setup`、`oar start`、`oar restart` 和服务始终使用该安装自己的 `config.json`，不管这个变量怎么写。见[环境变量](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

中继会让该文件只有其所有者可读（在 macOS 和 Linux 上为模式 `0600`）。<kbd>0.9.27 新增</kbd> 它不保存令牌：中继只保存令牌的哈希，位于数据文件夹中的 `relay-secrets.json`（见[中继令牌](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#relay-token)）。早期版本的该文件副本仍以明文保存着令牌：请像对待密码一样对待这样的副本。

<a id="writers"></a>

## 谁写入它

- **`oar setup`** 写入 `localhostOnly` 和 `port`，其他每个键都保持原样。它创建的文件，或缺少以下键的文件，还会得到 `pollIntervalMs`、`processingTimeoutMs`（`600000`）和 `conversationSessionMode`。见 [`oar setup`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup) 和[首次运行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)。
- **中继**在你从 **Settings**（设置）安装或更新提供商 CLI 时写入 `cliBinaries`。它只更改这一个键。如果它无法把文件读取为 JSON，它会拒绝写入，并只为正在运行的进程保留该绑定。
- **中继**在启动时若不存在该文件，会创建它，其中有端口 `3333`、`localhostOnly: true`、`pollIntervalMs` 和 `conversationSessionMode`。<kbd>0.9.28 新增</kbd> 它不再删除旧版本遗留的 `features` 键（见[已弃用、被忽略和内部使用的键](#legacy)）。
- **你**，用任意文本编辑器。

<a id="editing"></a>

## 手动编辑

该文件是一个 JSON 对象。你省略的键取其默认值，而 `previews` 这样的嵌套块会作为一个整体读取。编辑后，重启中继：**中继只在启动时读取一次该文件。** 你保存文件时，正在运行的中继所持有的任何内容都不会改变。用 `oar restart`（全局安装）重启，或用对话 [`︙` 菜单](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)中的 **🌄 Restart web relay**（重启网页中继）重启。

- **未知的键**会被忽略并保留。设置向导和中继自己的写入都会把它留在原处。
- **无效的 JSON** 不会让中继停止。它会记录 `Failed to read config.json, using defaults.`，并以默认值运行：端口 3333 和仅本机。<kbd>0.9.27 新增</kbd> 令牌不受影响：它不在这个文件中。第二个读取者，即选择数据文件夹的那一个，会退回到默认文件夹。中继不会动这个损坏的文件。
- **错误的值**按键逐个处理。下文的默认值是计时器或限制缺失或无法使用时中继所用的值。隧道和预览通道会保持关闭并记录原因；中继本身继续运行。
- **命令行在一次运行中优先于文件**：`node server/server.js` 上的 `--port <number>` 会覆盖 `port`，并且永远不会保存到文件中。不是 1 到 65535 之间数字的 `--port` 会被忽略并给出警告。<kbd>0.9.27 新增</kbd> `--token <value>` 只在第一次启动、尚未保存任何令牌时被读取，并成为中继令牌；之后它会被忽略并给出警告。

> [!WARNING]
> **不要对不是有效 JSON 的文件运行 oar setup**
>
> `oar setup` 会把它无法解析的文件当作不存在。然后它会写一个新的 `config.json` 覆盖它，旧文件中的其他每个键都会丢失。请先修好 JSON。对你手动编辑的文件保留一份副本。

<a id="network"></a>

## 网络与访问

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `authToken` | string | 无 | <kbd>0.9.27 新增</kbd> 已移除。启动时在这里发现的令牌（来自早期版本，或被手动放回）会以哈希形式移入 `relay-secrets.json`，并从文件中删除；被手动放回的会报告为 *The relay token was changed outside OAR*。见[中继令牌](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#relay-token)。 |
| `port` | number | `3333` | HTTP 和 WebSocket 端口，1 到 65535 之间的整数。 |
| `localhostOnly` | boolean | `true` | `true` 把中继绑定到 `127.0.0.1`，因此只有本机能访问它。任何其他值，包括 `false`、`null`、`1` 和 `"yes"`，都会绑定到所有接口（`0.0.0.0`），让你的局域网可以访问它。只有 `true` 和文本 `"true"`（不区分大小写）算作开启；默认值只在该键缺失时适用。它不影响下文的隧道。 |
| `remotePath` | string | `""` | 路径前缀，用于[反向代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)在子路径下提供中继的情况，例如 `/oar`。会补上开头的斜杠，去掉末尾的斜杠。中继会从传入请求中去掉该前缀，并把它加入登录 cookie 的路径、socket 路径，以及文件和[分享链接](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)的地址。 |
| `trustProxy` | Express `trust proxy` 值 | `"loopback"` | 哪些代理可以设置中继所信任的 `X-Forwarded-*` 标头。客户端地址（速率限制、[登录锁定](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#protections)、[分享访问日志](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#access-log)）以及新分享链接的主机和协议都通过它读取，因此直接连接的客户端无法伪造它们。<kbd>0.9.27 新增</kbd> 登录 cookie 是否标记为 `Secure` 也是如此：在终止 HTTPS 的代理之后，只有当该代理在这里受信任并发送 `X-Forwarded-Proto: https` 时才会标记。默认值适合同一台机器上的代理或隧道。当另一台主机上的代理转发到中继时，使用跳数（`1`）、地址或子网（`"10.0.0.0/8"`），或它们的列表（[反向代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#trustproxy)）。 |
| `allowedOrigins` | string array | `[]` | <kbd>0.9.11 新增</kbd> 除中继自身之外，实时 Socket.IO 连接所接受的额外浏览器来源（协议、主机，以及非默认的端口，例如 `"https://relay.example.com"`），<kbd>0.9.27 新增</kbd> 这些来源也可以凭登录 cookie 进行写入。改写 `Host` 标头的代理需要它。见[反向代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allowedorigins)。 |
| `publicHostnames` | string array | `[]` | 访问中继本身的主机名。预览通道会拒绝位于其中某个主机名上的 `previews.publicBaseUrl`（`localhost` 和 `127.0.0.1` 也一样），这样被预览的应用永远不会与中继共享登录 cookie。 |
| `tunnelMarkerHeaders` | string array | `[]` | [隧道](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)边缘添加到流量中的额外标头名称。带有 `cf-ray` 或其中某个标头的请求无法访问会话 worker 路径（你自己的智能体的 worker 使用的 socket，它们只在本机运行）。`cf-ray` 始终在列表中。逗号分隔的字符串也可以。环境变量 `COPILOT_TUNNEL_MARKER_HEADERS` 中的名称（逗号分隔）会添加到这些名称中；这里的空列表不会关闭它们。 |
| `pushVapidSubject` | string | `mailto:copilot-remote@example.com` | 中继在 Web Push 请求中发给推送服务的联系地址（[通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。把它设为你自己的 `mailto:` 地址。 |
| `sharedPresenceMaxPerConversation` | number | `200` | 一个[分享对话](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#watchers)链接最多计入的实时查看者数。至少为 1。达到上限时，空闲最久的查看者会被移除以腾出位置。 |
| `sharedPresenceMaxGlobal` | number | `5000` | 总共最多计入的分享链接实时查看者数，规则相同。不会低于每个对话的上限。 |

关于首次连接、令牌和局域网访问，见[首次运行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="turns"></a>

## 轮次与计时器

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `processingTimeoutMs` | number，毫秒 | `600000` | 一轮在其 worker 没有任何活动迹象的情况下可以持续多久，之后中继会把它放回队列。它不是一轮时长的上限。0 或更小的值使用默认值。见[一轮卡住时](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。 |
| `maxRequeueRetries` | number | `5` | 一条消息最多可以尝试多少次，之后彻底失败。至少为 1。见[重新排队](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#requeue)。 |
| `openaiImageGenerateTimeoutMs` | number，毫秒 | `180000` | <kbd>0.9.25 新增</kbd> 一轮 [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-failures) 等待 OpenAI 生成新图片的时长，包括预览的流，超时后会再试一次，然后放弃。大于 `300000` 时，Node 的 HTTP 客户端可能会先结束请求：它最多等待 5 分钟来接收应答的响应头。0 或更小的值使用默认值。在中继启动时读取。 |
| `openaiImageEditTimeoutMs` | number，毫秒 | `300000` | <kbd>0.9.25 新增</kbd> 编辑时的同一设置：即带有附加图片或生成图片的一轮。 |
| `contextIndicatorMode` | `"default"` 或 `"bar"` | `"default"` | 输入区如何以其上边缘的一条线显示[上下文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#indicator)的占用程度。`default` 是一条全宽的线，颜色随上下文填满从绿色变为红色。`bar` 是同样的线，从左侧增长到已用上下文的比例。任何其他值，无论大小写，都视为 `default`。 |

单轮最长时长、后台任务超时和停滞监视不在这里：见[一轮卡住时](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。

<a id="restart"></a>

## 重启与关闭

这里没有任何键影响中继自身的重启（[**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)、`oar restart`）；见[重启与恢复](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

0.9.28 之前，`restartShutdownTimeoutMs`、`restartGracefulTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartReadyCooldownMs`、`restartMaxAttempts` 和 `restartRetryBackoffMs` 用于调节会话中 Copilot CLI 的重启，而这种重启只有已移除的扩展引擎才会用到。现在它们会被忽略，且没有警告；你可以删除它们。

<a id="memory"></a>

## 内存 <kbd>0.9.19 新增</kbd>

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `heapLimitMb` | number，MB | RAM 的 60%，2,048 到 8,192 | 中继的堆上限，是至少为 512 的整数。启动中继的每种方式都会读取它：`oar start`、systemd 服务和 Windows 自启动。从下次启动起生效。不是整数或小于 512 的值会被忽略，并在日志中记一行；超过机器 RAM 或容器内存限制的值会被降到该大小。`NODE_OPTIONS` 中的 `--max-old-space-size`，或启动 `server.js` 的 `node` 命令行上的该参数，优先于它。见[中继内存耗尽](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#out-of-memory)。 |

<a id="workspace"></a>

## 工作区与数据

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `workspaceRootAllowList` | string array | 未设置 | [对话可以在其中启动](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder)的绝对路径文件夹，连同其中的所有内容。未设置或为空时允许任何已存在的文件夹。不是已存在文件夹的条目会被记录并排除。设置了环境变量 `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` 时，以它为准。见[限制对话可以在哪里启动](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allow-list)。 |
| `pipelineRoot` | string | 未设置 | <kbd>0.9.45 新增</kbd> [流水线目录](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder)：一个现有目录的绝对路径（例如 `/home/dev/pipelines`；在 Windows 上带盘符或网络共享）。流水线的 script 步骤、含占位符的执行者工作目录和镜像文件必须位于其中，而不是工作区根目录中。未设置时为工作区根目录。**Settings → Security → Pipeline folder**（设置 → 安全 → 流水线目录）写入它并立即生效；手动编辑在下次启动时读取。设置了环境变量 `COPILOT_PIPELINE_ROOT` 时，以它为准。 |
| `dataDir` | string | 服务器旁边的 `data/` | 数据库和中继锁文件所在的位置，以及 <kbd>0.9.17 新增</kbd> `deepseek-claude`，即 [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder-and-session) 对话的 Claude Code 状态。相对路径从存放 `config.json` 的文件夹算起。上传文件随它一起放到其中的 `uploads/`；只有使用服务器旁边默认 `data/`、且没有 `COPILOT_WEB_RELAY_DATA_DIR` 的中继，才把它们保存在服务器旁边的 `uploads/` 中。设置了 `COPILOT_WEB_RELAY_DATA_DIR` 时，以它为准。`oar start`、`oar restart` 和 Linux systemd 服务总会设置它（设为 `~/.oar/data`、`%APPDATA%\oar\data` 或你自己的值），因此对以这些方式启动的中继，这个键没有效果。它是给直接启动的检出用的。Windows 开机启动器只固定配置文件，不固定这个变量。 |

<a id="db-backups"></a>

## 数据库备份 <kbd>0.9.20 新增</kbd>

中继会在每个新版本第一次启动时、迁移之前备份它的数据库；参见[备份](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。这些键位于同一个对象 `dbBackups` 中：

```json
{
  "dbBackups": { "enabled": true, "keep": 2 }
}
```

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `dbBackups.enabled` | boolean | `true` | `false` 会停止新版本启动时的备份。`oar backup` 仍然可用。`true` 或 `false` 以外的任何值都按 `true` 处理，并在日志中记一行。 |
| `dbBackups.keep` | number | `2` | 中继自己的备份保留多少份，为不小于 1 的整数。其他值按 2 处理，并在日志中记一行。只会删除中继自己写入的文件。 |
| `dbBackups.dir` | string | 状态文件夹中的 `backups/`；git 检出中为 `server/backups/` | 另一个备份文件夹，使用绝对路径。相对路径会被拒绝：不写入备份，日志、**ℹ️ About OAR**（关于 OAR）和 `oar doctor` 会说明原因。从不写入数据文件夹本身。`oar uninstall --purge` 不会删除状态文件夹之外的文件夹。 |

<a id="providers"></a>

## 提供商 CLI

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `cliBinaries` | object | 由中继写入 | 提供商 CLI 的路径，按提供商：`claude` 和 `grok`。当从 **Settings** 进行的安装解析出路径时，中继会写入它，并在下次启动时使用，以便再次找到同一个程序。你可以手动设置路径。不是可执行文件的条目会被记录并忽略。其他名称，包括 `copilot`，都不会使用。 |
| `sdkPath` | string | 自动检测 | Copilot SDK 的 `index.js` 的路径。只有当 `sdkPath` 和 `cliPath` 都设置时，才会跳过对已安装 Copilot CLI 的搜索。单独设置时，它还决定 Copilot worker 使用哪个版本的 SDK。中继环境中的 `COPILOT_SDK_PATH` 对 worker 而言优先于这两者。 |
| `cliPath` | string | 自动检测 | Copilot CLI 运行时入口（`app.js`）的路径。与 `sdkPath` 一起使用，供中继自己使用运行时。worker 不采用它：它们启动自己 SDK 文件夹旁边的 `app.js`。 |
| `sdkVersion` | string | 找到的最新版本 | 一个确切版本，例如 `1.0.63`。此时对已安装 Copilot CLI 的搜索只接受该版本。当 `sdkPath` 和 `cliPath` 都设置时被忽略。 |

这些键在中继自己与已安装的 Copilot CLI 通信时起作用，例如[导入已有的 Copilot 会话](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#import)和列出模型。搜索会查找 Copilot CLI 的包缓存（`COPILOT_PKG_DIR` 会添加一个优先搜索的文件夹）。见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="previews"></a>

## 预览

`previews` 块会开启[预览通道](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#config)：一个使用自己端口和主机名的第二个监听器，用于发布本地开发服务器和文件夹。设置、主机名和前端代理见 [preview 工具的页面](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)。

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `previews.enabled` | boolean | `false` | 开启该通道。只有 `true` 算数。 |
| `previews.port` | number | 中继 `port` + 1 | 预览监听器的端口。至少为 1024，且不能是中继的端口；`0` 会在每次启动时选一个空闲端口。 |
| `previews.bindHost` | string | `127.0.0.1` | 监听器绑定的地址。不是环回地址的地址需要 `previews.allowPublicBind`。 |
| `previews.allowPublicBind` | boolean | `false` | 允许不是环回地址的 `previews.bindHost`。这样每个预览都可以不经前端代理从网络访问。 |
| `previews.publicBaseUrl` | string | 无 | 该通道公开的 `http(s)` 地址。开启预览时必填。它的主机名必须与中继的不同（见 `publicHostnames`）。末尾的斜杠会被去掉。 |
| `previews.allowedTargetHosts` | string array | `[]` | 除本机之外，端口预览可以指向的主机，例如容器或虚拟机的地址。 |
| `previews.maxLive` | number | `8` | 整个中继同时存在的预览最多数量。不是 0 或更大整数的值使用 8。<kbd>0.9.32 新增</kbd> `0` 表示不再发布新预览；以前它表示 8。它只是 **Settings → Previews**（设置 → 预览）中 **Maximum live previews**（实时预览上限）的初始值：一旦你保存了该滑块，就以滑块为准。 |

如果在预览开启时其中某条规则不满足，中继会记录 `PREVIEW LANE disabled` 及原因，保持该通道关闭并继续运行。

以下环境变量会覆盖对应的键：`COPILOT_PREVIEWS_ENABLED`（`1`、`true`、`0`、`false`）、`COPILOT_PREVIEWS_PORT`、`COPILOT_PREVIEWS_BIND_HOST`、`COPILOT_PREVIEWS_PUBLIC_BASE_URL` 和 `COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS`（逗号分隔）。

<a id="tunnels"></a>

## 隧道

有两种隧道可以从你的网络之外访问中继。它们相互独立，可以同时运行。两者默认都关闭，缺少必填值的托管隧道会保持关闭并记录原因。

<a id="ssh-tunnel"></a>

### sshTunnel

通往你自己服务器的反向 SSH 隧道。见 [SSH 隧道](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-SSH-%E9%9A%A7%E9%81%93%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `sshTunnel.mode` | `"disabled"` 或 `"managed"` | `"disabled"` | `managed` 让中继运行并重启该隧道。 |
| `sshTunnel.required` | boolean | `false` | 当托管隧道未连接时，包括首次连接之前以及缺少必填值时，中继会暂停从队列中取消息。 |
| `sshTunnel.user` | string | 无 | 服务器上的 SSH 用户。托管时必填。 |
| `sshTunnel.host` | string | 无 | 服务器的主机名或地址。托管时必填。 |
| `sshTunnel.remotePort` | number | 无 | 在服务器上打开的端口（1 到 65535）。托管时必填。 |
| `sshTunnel.remoteBind` | `"loopback"` 或 `"public"` | `"loopback"` | 远程端口只在服务器本身上开放，还是在它的所有接口上开放。与 `localhostOnly` 无关。 |
| `sshTunnel.command` | string | `ssh` | SSH 程序。使用 `PATH` 上的名称或绝对路径：相对路径从中继的程序文件夹算起。 |
| `sshTunnel.identityFile` | string | 无 | 要使用的私钥；`~` 会被展开。没有它时，SSH 使用其代理或默认密钥。 |
| `sshTunnel.autoReclaimPort` | boolean | `true` | 当远程端口已被占用时，在服务器上运行清理并重试。只有 `false` 会关闭它。 |
| `sshTunnel.reclaimStaleSshSessions` | boolean | `false` | 作为该清理的一部分，同时结束你自己在服务器上什么都没运行的 SSH 会话。 |
| `sshTunnel.remoteCleanupCommand` | string | 内置 | 在服务器上运行的你自己的清理命令，取代内置命令。 |

<a id="cloudflared-tunnel"></a>

### cloudflaredTunnel

运行 Cloudflare 的 `cloudflared`，由你自己安装；OAR 不附带它。见 [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

| 键 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `cloudflaredTunnel.mode` | `"disabled"` 或 `"managed"` | `"disabled"` | `managed` 让中继运行 `cloudflared`。`COPILOT_CLOUDFLARED_MODE` 会覆盖它。 |
| `cloudflaredTunnel.required` | boolean | `false` | 当托管隧道未连接时，包括缺少必填值时，中继会暂停从队列中取消息。 |
| `cloudflaredTunnel.token` | string | 无 | 你自己的 Cloudflare 隧道的令牌。托管时必填。`COPILOT_CLOUDFLARED_TOKEN` 会覆盖它。 |
| `cloudflaredTunnel.binary` | string | `cloudflared` | 程序，可以是绝对路径，或在 `PATH` 上查找的名称。`COPILOT_CLOUDFLARED_BINARY` 会覆盖它。 |
| `cloudflaredTunnel.extraArgs` | string array | `[]` | 添加在 `cloudflared tunnel run --token <token>` 之后的参数。 |

<a id="ui-and-env"></a>

## 网页界面中的设置与环境变量

**网页界面中的设置不在这个文件中。** 提供商开关和密钥、模型列表，以及[单轮最长时长和后台任务超时](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#general)都保存在中继的数据库中，位于数据文件夹内。这个文件保存的是中继在数据库打开之前就需要的内容（数据文件夹、端口、令牌），以及关于这台机器的信息（CLI 路径、隧道）。界面写入这个文件的唯一内容是 `cliBinaries`。<kbd>0.9.17 新增</kbd> DeepSeek 在这里也没有键：它的 API 密钥、基础 URL 和预算从 **Settings → Providers → DeepSeek**（设置 → 提供商 → DeepSeek）保存到数据库中。

**环境变量。** 完整列表见[环境变量](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。当某个键存在对应的变量时，变量优先于文件：`COPILOT_WEB_RELAY_DATA_DIR`（`dataDir`）、`COPILOT_WORKSPACE_ROOT_ALLOW_LIST`、`COPILOT_CLOUDFLARED_*` 和 `COPILOT_PREVIEWS_*`（列在各自的章节中）。`COPILOT_TUNNEL_MARKER_HEADERS` 是例外：它的名称会添加到 `tunnelMarkerHeaders` 中。`--port` 选项在一次运行中优先于两者。`COPILOT_WEB_RELAY_CONFIG` 本身见[文件在哪里](#location)。

<a id="example"></a>

## 示例

所有值都是虚构的。删除你不用的块。

```json
{
  "port": 3333,
  "localhostOnly": false,
  "remotePath": "",
  "trustProxy": "loopback",
  "allowedOrigins": [],
  "publicHostnames": ["relay.example.com"],
  "tunnelMarkerHeaders": ["x-edge-request-id"],
  "processingTimeoutMs": 600000,
  "maxRequeueRetries": 5,
  "contextIndicatorMode": "bar",
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"],
  "dataDir": "data",
  "cliBinaries": {
    "claude": "/home/dev/.local/bin/claude",
    "grok": "/home/dev/.grok/bin/grok"
  },
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "allowPublicBind": false,
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  },
  "sshTunnel": {
    "mode": "managed",
    "required": false,
    "user": "ubuntu",
    "host": "vps.example.com",
    "remotePort": 4444,
    "remoteBind": "loopback",
    "identityFile": "~/.ssh/id_ed25519"
  },
  "cloudflaredTunnel": {
    "mode": "disabled",
    "token": "",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

<a id="legacy"></a>

## 已弃用、被忽略和内部使用的键

如果你在文件中发现其中某个键，可以保留它，也可以删除它：

| 键 | 它是什么 |
|---|---|
| `features` | 自 0.9.28 起被忽略：它保存的开关始终开启，如果该键中仍有关闭的开关，中继会在启动时在日志中说明一次。更早的版本会把它复制到数据库中，并从文件中删除它。见[功能](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#features)。 |
| `sshTunnel.enabled`、`cloudflaredTunnel.enabled` | `mode` 的旧形式。`true` 表示 `managed`，并且只在 `mode` 不是 `disabled` 或 `managed` 时才会读取。 |
| `pollIntervalMs` | 会写入新文件，但中继不读取它。它没有效果。 |
| `conversationSessionMode` | `isolated` 或 `shared`。会写入新文件。中继会把该值存到每条会话记录上，并在其状态中报告，但 OAR 中没有任何东西会因这两个值而表现不同。它对你没有效果。 |
| `cliPort`、`model` | 自 0.9.28 起被忽略，且没有警告。它们曾由一种手动启动的独立模式读取，该模式已被移除。`cliPort` 不再让预览通道避开它的端口。 |
| `restartShutdownTimeoutMs`、`restartGracefulTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartReadyCooldownMs`、`restartMaxAttempts`、`restartRetryBackoffMs` | 自 0.9.28 起被忽略，且没有警告；见[重启与关闭](#restart)。 |
| `host` | 只由会话 worker 读取，用来构建它们使用的地址；中继自己的监听器会忽略它（见 `localhostOnly`）。请省略它。 |

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/reference/config-json/">oar.sh/zh-cn/docs/reference/config-json/</a> 的副本。在此处所做的更改会被覆盖。</sub>
