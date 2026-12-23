<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/preview) · [Deutsch](https://github.com/oar-sh/oar/wiki/preview-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/preview-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

借助 `preview`，智能体可以把带网页界面的东西放到公开链接上，这样你就能在手机上打开它，或把它发给别人：可以是监听中继机器某个端口的开发服务器，也可以是一个存放普通文件的文件夹。它还可以列出和关闭自己所在对话的预览。

用日常语言提出请求：“启动开发服务器并给我一个链接”、“给我看看构建好的站点”。智能体会被告知，每当你想查看、试用或分享网页界面时就使用该工具，并且绝不让你去访问 `localhost`。

> [!WARNING]
> **预览链接是公开的**
>
> 任何拥有该链接的人都无需登录即可打开应用。链接中的令牌是唯一的保护。智能体被告知在给你链接时要说明这一点。用完后关闭预览。

<a id="what-you-see"></a>

## 你会看到什么

- 对话的[后台任务面板](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#panel)中有一张预览卡片，带有 **Open**（打开）、**Copy link**（复制链接）和 **Close**（关闭）。
- 对话记录中的一张链接卡片，位于智能体发布它的那条回复上。预览消失后它会显示一个 `closed` 徽标。对话的分享视图只显示卡片标签，绝不显示链接。
- 中继上所有对话的全部预览都列在 **Settings → Previews**（设置 → 预览）下，每个都带有一个关闭按钮。
- 当端口预览背后的开发服务器停止响应时，卡片上会出现一个 `offline` 徽标。链接仍然保留登记：在同一端口再次启动服务器，同一链接就会再次生效。

你无需智能体也能做同样的事，在[输入区](https://github.com/oar-sh/oar/wiki/%E8%BE%93%E5%85%A5%E5%8C%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#slash)输入 `/preview` 即可：

```text
/preview 5173 web app        publish a port
/preview ./dist built site   publish a folder
/preview list                list the previews
/preview close               close one
```

<a id="setup"></a>

## 设置

在中继的运维者设置之前，[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)是关闭的。预览需要一个独立于中继的主机名，这样被预览的应用就永远无法访问中继本身。需要三样东西：

1. 一个由你控制的主机名，它与中继的主机名不同，而不只是端口不同。
2. 一个把该主机名指向预览端口的前置代理（Caddy、Cloudflare Tunnel 等）。
3. 中继的 [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) 中的一个 `previews` 块：

```json
{
  "publicHostnames": ["relay.example.com"],
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  }
}
```

无论是否完成这些设置，智能体都拥有该工具。没有完成时，`create` 调用会返回原因，智能体会被告知把原因转告你：这需要运维者来解决。

<a id="by-provider"></a>

## 按提供商

| 提供商 | |
|---|---|
| Claude、Claude API <kbd>0.9.18 新增</kbd>、DeepSeek <kbd>0.9.17 新增</kbd>、Cursor | 拥有 `preview` 工具 |
| Grok | 拥有 `preview` 工具，通过 OAR 的 MCP 服务器 <kbd>0.9.4 新增</kbd> |
| GitHub Copilot 和 OpenAI | 无工具。预览设置好后，智能体会被告知如何调用中继的预览 API，规则相同，调用中已写好它所在的对话。你看到的效果相同。 |
| Claude Cloud | 无：云端会话在 Anthropic 的沙箱中运行，你的机器上没有可发布的端口或文件夹 |

<a id="actions"></a>

## 操作

| 操作 | 它做什么 | 参数 |
|---|---|---|
| [`create`](#create) | 发布一个端口或一个文件夹 | `port` 或 `dir`，可选 `label` |
| [`list`](#list) | 列出此对话的预览 | |
| [`close`](#close) | 关闭此对话的一个预览 | `token`，当对话恰好只有一个预览时可省略 |

结果是 JSON，带有 `"ok": true`，或者带有 `"ok": false` 和一条 `error` 文本。该工具不会以其他方式失败；错误的参数会以智能体可读的 `error` 返回。

<a id="create"></a>

### `create`

发布一个端口或一个文件夹，绝不在一次调用中同时发布两者。<kbd>0.9.11 新增</kbd> 在同一对话中再次发布同一端口或文件夹，会返回已在运行的那个预览，链接相同，标签不变；此时结果中带有 `"existing": true`。

| 参数 | 类型 | |
|---|---|---|
| `port` | 1024–65535 | 开发服务器的本地端口 |
| `dir` | 路径 | 作为纯文件提供的文件夹：绝对路径，或相对于对话工作目录的路径 |
| `label` | 文本，最多 120 个字符 | 预览卡片上的名称 |

<a id="create-port"></a>

#### 开发服务器（`port`）

中继把请求转发给监听该端口的服务器。中继不会启动、监视或重启该服务器；它仍是智能体的一个普通后台任务，有自己的停止按钮。

每个预览都位于预览主机名上自己的路径下。浏览器请求 `/test_<token>/…`；中继在转发请求之前去掉该前缀，并通过 `X-Forwarded-Prefix` 把前缀告知应用。它不会改写页面。因此，应用要正常工作，它发出的链接和资源地址必须是相对地址或带有该前缀，而它本身响应的是不带前缀的请求。从主机根路径请求 `/assets/app.js` 的应用会找不到该文件。

这就是为什么智能体会被告知要**先**调用 `create`，并在启动开发服务器之前从结果中读取 `basePath`。

<kbd>0.9.44 新增</kbd> 该工具自身的描述说明了代理的做法：它在转发请求之前去掉前缀，所以设置为期望每个请求都带有前缀的开发服务器永远匹配不上。在 0.9.44 之前，它建议在启动服务器时设置基础路径，例如 Vite `--base`、Next.js `basePath` 或 Express 挂载前缀，而这并不适用。[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#base-path)说明了哪些做法可行：以文件夹形式发布的构建，适用于 Vite 以及 Next.js 静态导出；放在一个把前缀加回去的小代理后面的 Vite 和 Next.js 开发服务器；以及路由挂载在 `/` 的 Express。

```json
{ "action": "create", "port": 5173, "label": "web app" }
```

```json
{
  "ok": true,
  "existing": false,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "token": "0123456789abcdef0123456789abcdef",
  "mode": "port",
  "hint": "Serve the app under /test_0123456789abcdef0123456789abcdef/ (the proxy strips the prefix and sends X-Forwarded-Prefix). Bind the dev server to 127.0.0.1, not 0.0.0.0: the relay's proxy reaches it there and nothing else should. Tell the user the URL and that the link is public."
}
```

<kbd>0.9.17 新增</kbd> `hint` 还告诉智能体把开发服务器绑定到 `127.0.0.1`，而不是 `0.0.0.0`：中继的代理在那里访问它，其他任何东西都不应访问它。只有拥有 `preview` 工具的会话会得到这一行（参见[按提供商](#by-provider)）。被教会使用预览 API 而非该工具的智能体则不会得到：GitHub Copilot 和 OpenAI，以及当中继以 `OAR_MCP_SERVER=0` 运行时的 Grok。

<a id="create-dir"></a>

#### 文件夹（`dir`）

中继自己提供该文件夹中的文件。不需要运行任何程序：适合构建产物、设计稿、单个 HTML 文件或覆盖率报告。

- 文件夹必须位于对话的工作目录内。每个请求都会重新检查这一点，因此链接以后也无法被引向目录之外。
- 名称以点开头的文件和文件夹（`.git`、`.env`）永远不会提供，密钥文件（`*.pem`、`*.key`、`id_rsa…`）也不会。
- 请求文件夹路径时提供其中的 `index.html`。
- 相对资源路径无需改动即可使用，带有该前缀的路径（`/test_<token>/assets/app.js`）也可以。从主机根路径开始且不带前缀的路径（`/assets/app.js`）则不行。因此，以该前缀为基础路径构建的产物是适用的：参见[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#frameworks)。
- 不支持 WebSocket 连接。

```json
{ "action": "create", "dir": "./dist", "label": "built site" }
```

结果的字段相同，只是带有 `"mode": "static"`。

<a id="list"></a>

### `list`

列出智能体自己对话的预览，包含 `token`、`label`、`url`、`target`（文件夹，或 `localhost:<port>`）、`online` 和对话。<kbd>0.9.14 新增</kbd> 在 0.9.14 之前，该列表涵盖中继的所有预览；预览的令牌是它唯一的保护，因此智能体现在只能看到自己对话的预览。整个中继的列表归你查看，见 **Settings → Previews** 和 `/preview list`。中继重启后无法检查的预览带有 `"unverified": true`，在检查得到回应之前不会提供服务（参见[中继重启后](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)）。

```json
{ "action": "list" }
```

```json
{
  "ok": true,
  "enabled": true,
  "previews": [
    { "token": "0123456789abcdef0123456789abcdef", "label": "web app", "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/", "target": "localhost:5173", "online": true, "conversationId": "3f9c…" }
  ]
}
```

<a id="close"></a>

### `close`

关闭链接。链接背后的开发服务器会继续运行。

| 参数 | 类型 | |
|---|---|---|
| `token` | 32 个十六进制字符 | 来自 `create` 或 `list` 的 `token`。当对话恰好只有一个预览时可省略。 |

在没有 `token` 且对话中有多个预览时，调用会返回一个 `error` 以及可供选择的列表。

<kbd>0.9.14 新增</kbd> 智能体只能关闭自己对话的预览。其他对话预览的令牌会被拒绝：

```json
{ "ok": false, "error": "This preview belongs to another conversation; a conversation can close only its own previews. The owner can close it in Settings → Previews." }
```

```json
{ "action": "close", "token": "0123456789abcdef0123456789abcdef" }
```

```json
{ "ok": true, "closed": { "token": "0123456789abcdef0123456789abcdef", "label": "web app" } }
```

<a id="limits"></a>

## 限制

| 限制 | 值 |
|---|---|
| 整个中继同一时间的预览数 | 8，或 <kbd>0.9.32 新增</kbd> **Settings → Previews** 中 **Maximum live previews**（实时预览上限）设置的值，0 到 128；保存之前为 `previews.maxLive`。设为 0 时，每次发布都会被拒绝 |
| 智能体可以列出和关闭哪些预览 | 它自己对话的 <kbd>0.9.14 新增</kbd> |
| 端口 | 1024–65535，且绝不是中继自己的端口之一 |
| 端口预览可以指向哪里 | 中继自己的机器（环回），加上运维者在 `previews.allowedTargetHosts` 中列出的主机 |
| 文件夹预览可以指向哪里 | 对话工作目录之内 |
| 生命周期 | 直到它被关闭或其对话被删除。<kbd>0.9.11 新增</kbd> 中继重启后它仍然保留；端口预览在机器重启时结束，文件夹预览在其文件夹离开工作目录时结束。预览不会自行过期。 |
| 标签 | 120 个字符 |

预览与中继相互隔离：它们在独立的端口、独立的主机名下提供，那里没有中继自己的任何页面或 API。各预览共用这个主机名，每个位于自己的路径下。

> [!NOTE]
> **对话范围不是一堵墙**
>
> 中继把预览请求限定在请求所指定的对话内，对话由 `conversationId` 查询参数或对话请求头指定，每个会话 worker 和 OAR 的 MCP 服务器都会发送该请求头。<kbd>0.9.27 新增</kbd> 智能体用它所在会话的智能体令牌（`OAR_AGENT_TOKEN`）调用，这个令牌绑定到它的对话，因此中继从令牌而不是从请求中得出范围：未指定对话时，它只列出、发布和关闭该对话的预览，指定另一个对话则会得到 `403 AUTH_PERSON_REQUIRED`。`oar agent-token` 的 `cli` 智能体令牌完全得不到预览。<kbd>0.9.46 新增</kbd> 在其[工具选择](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tools)中关闭了预览工具的会话会得到 `403 TOOL_DISABLED`，每次请求都会重新读取；你自己的调用不受影响。只有中继令牌和你已登录的浏览器能看到所有预览。这让各个智能体的工具互不干扰；但对于存心冒充另一个会话的智能体，它并不是一道墙。参见[这些防护的局限](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#not-closed)。

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/reference/agent-tools/preview/">oar.sh/zh-cn/docs/reference/agent-tools/preview/</a> 的副本。在此处所做的更改会被覆盖。</sub>
