<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) · [Deutsch](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

本页把 OAR 暴露什么、不暴露什么集中在一处。每条事实都另有其所属页面，每一节末尾都附有指向该页面的链接。简而言之：中继以你的身份行事，中继令牌意味着对它的完全控制，而你创建的少数几种链接是有意公开的。<kbd>0.9.27 新增</kbd> 谁持有哪种凭据、智能体不能做什么，见[安全](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="trust"></a>

## 信任模型

中继以一个操作系统用户身份运行，它的智能体也以该用户、以该用户的权限运行。你在机器上能做的任何事，都可以要求智能体去做。没有任何东西限制智能体的 shell。智能体可以读取数据库（连同提供商密钥和已配对中继的凭据）以及提供商的登录文件。<kbd>0.9.27 新增</kbd> 它再也找不到中继令牌：中继只保存令牌的哈希，并给每个会话一个自己的[智能体令牌](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-tokens)，这个令牌不能回答你的卡片，也不能更改设置和配对。中继令牌赋予对中继的完全控制，从而也赋予对智能体所能做之事的完全控制：持有它的人可以让智能体在主机上运行命令。OAR 扩大了这些智能体能触及的范围，但没有增加任何沙箱；参见[这些防护的局限](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#not-closed)。

唯一的例外是 Claude Cloud，它的智能体在 Anthropic 的一个沙箱中对 GitHub 仓库的克隆进行工作，而不是在你的机器上（参见[什么会离开你的机器](#leaves)）。

<a id="touch"></a>

### 智能体可以触及什么

工作目录是智能体工作的地方。它并不是一堵墙。以下是 OAR 强制执行的，以及它不强制执行的：

| OAR 强制执行的 | OAR 不强制执行的 |
|---|---|
| `workspaceRootAllowList` 限制可以在哪些文件夹中启动对话，以及可以用 [**Change CWD**](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#change-cwd)（更改工作目录）把对话移到哪些文件夹。未设置时，任何已存在的文件夹都被允许。 | 没有任何东西把智能体的 shell 限制在工作目录内。它可以在中继用户能读写的地方读写。 |
| 中继模式告诉智能体可以多自由地行事。有些提供商会强制执行其中一部分：GitHub Copilot 和 OpenAI 在 *plan* 模式下拒绝任何非只读的操作，在 *ask* 模式下会先问你。 | Claude 以及 <kbd>0.9.17 新增</kbd> DeepSeek 在所有模式下运行每个工具都不询问你，<kbd>0.9.22 新增</kbd> 但 Claude Code 标记为只能由人批准的调用，以及 <kbd>0.9.27 新增</kbd> 在每种模式下对它标记为敏感的文件的编辑除外，它们会在 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#safety-check)（安全检查）上等待。Grok 的权限请求全部被批准。 |
| <kbd>0.9.45 新增</kbd> 设置了[流水线目录](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder)时，流水线的 script 步骤、含占位符的执行者工作目录和镜像文件必须位于其中，否则必须位于工作区根目录中。只有你能设置它。 | 流水线目录限制的是步骤的工作目录，而不是其程序或程序的行为；脚本以中继的用户身份运行。会话、文件浏览器和预览仍使用工作区根目录。 |
| [静态预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#static)只能提供工作目录内的一个文件夹。 | 允许列表不检查 **Default**（默认）文件夹，也不限制你能浏览什么。 |

详情：[限制对话可以从哪里开始](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allow-list)、[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#by-provider)和[智能体与令牌](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents)。

<a id="public"></a>

## 无需登录即可访问的内容

凡是读取或更改你的对话、文件、设置或智能体的操作，都需要中继令牌或中继发出的某种凭据。以下是例外情况：

| 内容 | 它暴露什么 | 如何关闭它 |
|---|---|---|
| 登录页面和静态应用 | 网页应用及其登录框。它不保存你的任何数据。 | 无法关闭。让中继远离互联网（`localhostOnly`），或在前面设置访问规则。 |
| 分享链接（`/shared/…`） | 对话的对话记录，只读，并显示每条消息所用的模型。中继主机的路径会被[过滤](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paths)（默认只显示文件名），你[隐藏](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#hide)的消息不会被发送。每次打开都会被[记录](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#access-log)。 | 在 **Settings → Sharing**（设置 → 分享）中点击 **Stop sharing**（停止分享）或 **Renew link**（更新链接），或删除该对话。之后旧地址只会返回普通的 404。链接永不过期。 |
| 流水线 webhook（`/api/pipelines/hooks/…`） | <kbd>0.9.45 新增</kbd> 以 JSON 请求体作为输入，启动其[流水线](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#running)的一次运行；请求体最多 256 KB，每个 hook 每分钟最多 30 次。需要在 `X-OAR-Hook-Secret` 请求头中带上 hook 的机密：机密错误或缺失、未知的 hook，以及流水线文件未声明的 hook，都会得到同样的空 `401`。 | 在流水线的 **Triggers**（触发器）选项卡中创建 hook 之前不存在；**New secret**（新机密）替换机密，**Delete…**（删除…）结束 hook。 |
| 预览链接 | 被预览的开发服务器或文件夹。链接的随机令牌是它唯一的保护。 | **Close**（关闭）预览，或 `/preview close`。预览通道在你配置之前一直关闭。预览在中继重启后仍然存在，并在你关闭它或删除其对话时结束。 |

中继前面的 Cloudflare Access 应用也会拦截分享链接的查看者，除非放行 `/shared/*` 和 `/api/shared/*`——这会有意让这两条路径公开（[Cloudflare Access](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#access)）。

详情：[你的分享链接](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#manage)、[查看者看到什么](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#viewer)、[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)和[什么需要令牌](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#table)。

<a id="signed-in"></a>

## 已登录的浏览器能访问什么

已登录的浏览器可以打开中继上的每个对话，也能使用文件浏览器。在 Linux 和 macOS 上，驱动器根目录会提供中继用户可读的任何文件，无论是否在工作目录内。重命名和删除作用于该用户可写的任何位置，而且删除不会进入回收站。在 Windows 上，浏览器被限制在中继列出的驱动器内。显示智能体图片的媒体路由以同样方式工作：它提供中继用户可读的任何绝对路径，但只对携带令牌或浏览器会话 cookie 的请求提供。

详情：[文件浏览器](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E6%B5%8F%E8%A7%88%E5%99%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#drives)、[图片与媒体](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#limits)。

<a id="secrets"></a>

## 机密

| 机密 | 它存放在哪里 |
|---|---|
| 中继令牌 | <kbd>0.9.27 新增</kbd> 只保存它的哈希，在数据文件夹的 `relay-secrets.json` 中，仅限所有者访问。把令牌保存在你的密码管理器里。浏览器持有自己的会话，智能体持有智能体令牌，都不持有中继令牌。 |
| Cloudflare 隧道令牌 | `config.json`（`cloudflaredTunnel.token`）或环境变量。 |
| OpenAI、Cursor、<kbd>0.9.17 新增</kbd> DeepSeek 和 <kbd>0.9.18 新增</kbd> Claude API 密钥 | 数据库。它们绝不会被发送给浏览器。每个密钥只交给其自身提供商的 worker；DeepSeek 密钥离开本机时只发往 DeepSeek 基础 URL，Claude API 密钥只发往 `https://api.anthropic.com`。 |
| 已配对中继的密钥，或早于 0.9.27 的中继的令牌 | 数据库。它绝不会被发送给浏览器或智能体。密钥只能打开对方那里的中继路由。中继保存过、后来又丢弃的令牌，可能仍能从数据库的空闲页中读出，直到 SQLite 重新使用这些页。 |
| 分享链接令牌、推送密钥 | 数据库。 |
| 流水线机密 | <kbd>0.9.45 新增</kbd> 以明文保存在数据库中，没有加密；在 **Settings → Security → Secrets**（设置 → 安全 → 机密）中设置，之后不再显示。只有 http 步骤会填入它们，它们不会离开中继。智能体和已配对的中继无法设置、读取或列出它们，但智能体可以读取数据库。参见[流水线](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#pipelines)。 |
| Claude、Grok 和 GitHub Copilot 的登录 | 各提供商自己在本机上的文件夹（`~/.claude`、`~/.grok`、Copilot CLI 的登录）。OAR 不保存其中任何一个。DeepSeek 对话不使用其中任何一个。<kbd>0.9.18 新增</kbd> Claude API 对话共用 Claude 文件夹，但使用已保存的密钥运行，而不是登录。 |
| 中继环境中的 Claude 登录令牌（`CLAUDE_CODE_OAUTH_TOKEN`） | <kbd>0.9.17 新增</kbd> 在所有平台上只交给 Claude 和 Claude Cloud worker。此前，其他 worker 也可能拿到它。 |
| 中继环境中的 Anthropic 密钥或令牌（`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`） | <kbd>0.9.17 新增</kbd> 不交给任何 worker。此前，每个 worker 都会拿到它，Claude 对话会用它运行，而不是用 Claude 登录。<kbd>0.9.18 新增</kbd> 以订阅方式运行、启动后却用上了 Claude Code 自身设置中某个 API 密钥的 Claude 对话，也会被停止；参见 [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#environment)。 |

智能体以与中继相同的用户运行。因此“仅所有者”的文件模式并不能把智能体挡在外面：它可以读取 `config.json`、数据库和提供商文件夹。OAR 中没有任何东西对智能体隐藏它们。<kbd>0.9.27 新增</kbd> OAR 的文件路由绝不会提供中继的机密、数据库或配置文件，因此文件链接或已配对的中继无法获取它们；智能体的 shell 仍然可以。参见[中继从不提供的文件](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#protected-files)。中继自己的 worker 以及智能体用来访问中继的工具，用会话的智能体令牌调用中继。`relay_tool` 绝不会把另一个中继的密钥或令牌交给智能体：调用会经过你的中继，由它加上。但智能体仍可能从数据库读取它。数据库的备份含有上述密钥和令牌，因此要像状态文件夹一样妥善保密。

<kbd>0.9.17 新增</kbd> DeepSeek 对话的智能体可以从其环境读取 DeepSeek 密钥。会话 worker 发来的任何内容，中继在存储或显示之前都会把其中的密钥替换为 `[redacted]`，从而让它不出现在对话记录中，但这挡不住一个想要拿到该密钥的智能体。参见[密钥保存在哪里](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#key-storage)。

<kbd>0.9.18 新增</kbd> Claude API 对话中的 Claude API 密钥同样如此。该对话共享你的 Claude 登录所在的 Claude 文件夹，因此中继会用已保存的密钥覆盖其设置中的任何凭据，并停止 Claude Code 报告其密钥另有来源的那一轮。Claude Code 会在该报告之后片刻发出它的第一个模型请求，因此在停止之前，可能已经有一个模型请求用另一个凭据发出：这项检查把错误凭据的影响限制在这一个模型请求上，但并不能阻止它。参见 [Claude API → 安全](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#security)。

<kbd>0.9.18 新增</kbd> DeepSeek 和 Claude API 对话使用中继持有的密钥运行，在这些对话中，Claude Code 启动时会关闭所有 hook 和状态行，无论是你的还是对话文件夹的，这样它们就无法在带有该密钥的环境中运行。托管设置中的 hook 仍会运行。使用你的 Claude 登录的对话则保留它们。

<kbd>0.9.17 新增</kbd> 从 Claude Code 会话内部（例如智能体的 shell）启动的中继，不再把该会话的变量（其中包括它的会话 id、消息套接字和令牌）交给它的 worker。参见[从 Claude Code 内部启动的中继](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#host-session)。

详情：[机密存放在哪里](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#secrets)、[哪些变量会到达智能体的 worker](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#workers)。

<a id="relays"></a>

## 中继之间

<kbd>0.9.27 新增</kbd> 已配对的中继用各自的密钥互相登录，这些密钥只打开中继之间互相调用的路由，绝不打开设置、文件、配对或对卡片的回答。配对不交出任何令牌，提示词的来源是用密钥登录的那个中继；没有密钥的中继显示为 *claimed*（未验证），什么也打不开。参见[已配对的中继](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired-relays)。[**Agents may**](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents-may)（智能体可以）级别和 [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#inbound)（接受其他中继上智能体的提示词）限制智能体通过该工具能做什么，而不是令牌持有者直接能做什么。级别分为 **Read only**（只读）、**Read and prompt**（读取并发送提示词）和 **Full**（完全访问），新配对从 **Full** 开始。已配对的中继会[在对话中被锁定，直到你提及它](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#unlock)。跨越了两个中继的提示词不会再传递给第三个，而且如果连续 30 条提示词之间都没有你发出的消息（即[循环保护](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard)），下一条会通过卡片先征求你的确认。

<kbd>0.9.45 新增</kbd> 只有当你在某台已配对中继的行上勾选了 **run pipeline scripts for it**（为它运行流水线脚本）并且双向都是 **Full**（此处对它为 **Full**，它对此中继的权限也是 **Full**）时，它的流水线才能在这里运行 script 步骤或调用此中继的流水线；参见[流水线](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#pipelines)。

详情：[远程中继与配对](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="sessions"></a>

## 同一中继上的智能体之间

[智能体会话](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)默认关闭。当你开启它们后，智能体在对话中启动其第一个会话之前必须询问你，它最多可有 4 个会话同时工作，而且智能体启动的会话不能自己再启动会话。在 *ask* 和 *plan* 模式下，每个写操作都会先询问。

用审批卡片上的按钮来回答。OAR 自己的审批卡片没有回复框，中继会拒绝为它们输入的文字。

详情：[智能体会话](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rules)和[审批卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approvals)。

<a id="network"></a>

## 网络

- **谁能连接。** `localhostOnly` 默认为 `true`，并把中继绑定到 `127.0.0.1`。其他任何值都会绑定所有网络接口，而且中继不检查请求来自哪里。局域网访问是明文 `http`，因此令牌会以未加密方式穿过你的网络（[谁能连接](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#network)）。
- **隧道。** 在你的网络之外，通过隧道或代理使用 HTTPS：[SSH 隧道](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-SSH-%E9%9A%A7%E9%81%93%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)、[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)、[反向代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **登录。** <kbd>0.9.11 新增</kbd> 同一地址在一分钟内提交十个错误令牌，就会在该分钟剩余时间内被锁定（`429`），这次拒绝也会被记录。来自中继自己机器、未经任何转发的请求绝不会被锁定。锁定会减缓猜测；一个足够长且随机的令牌仍然是保护（[登录保护](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#protections)）。<kbd>0.9.27 新增</kbd> cookie 保存的是浏览器会话而不是令牌，并且需要该会话的证明密钥；从其他站点用它发起的写操作会得到 `403`（[浏览器会话](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#browser-sessions)）。
- **地址中的令牌。** `?token=` 只作用于页面地址；页面用请求头登录并移除它。但最初那个地址仍可能留在浏览器历史记录以及代理或隧道的日志中（[出示令牌的方式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#present)）。
- **实时连接。** <kbd>0.9.11 新增</kbd> 它只接受来自中继自身来源（origin）的浏览器，因此另一个站点上的页面无法借用你的登录 cookie 进入它。在重写 `Host` 请求头的代理后面，把公开来源列在 [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allowedorigins) 中。
- **转发请求头。** <kbd>0.9.11 新增</kbd> `X-Forwarded-For`、`X-Forwarded-Host`、`X-Forwarded-Proto` 和 `X-Real-IP` 只对中继通过 [`trustProxy`](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#trustproxy) 信任的代理生效，默认是环回地址上的一个。客户端地址（锁定、速率限制、分享访问日志）以及新分享链接的主机和协议都通过它读取，因此直接连接的客户端无法选择它们。
- **重启与清空队列。** 重启、取消重启和 [**Empty queue**](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#empty)（清空队列）只需要令牌，可从任何设备发起。如果不允许远程用户使用它们，请在代理处拒绝它们（[只有中继自己的机器才能使用的端点](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#localhost-only)）。
- **会话 worker 的路径保护。** 你的智能体的 worker 使用的路径，以及图片操作的执行，只回应环回对等方，且其请求不带任何隧道标记（`cf-ray`，或 `tunnelMarkerHeaders` 中的某个）也没有 `X-Forwarded-For`、`Forwarded` 或 `X-Real-IP`。不加任何这些请求头的转发器（例如 SSH 反向隧道）看起来像本地的；那么只有令牌保护该路径（[路径保护](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#path-guard)）。
- **Cloudflare 隧道令牌。** 它在命令行上传递给 `cloudflared`，因此机器上的其他用户可以在进程列表中看到它（[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。
- **SSH 隧道清理。** `autoReclaimPort`（默认开启）会结束你 SSH 登录中占用远程端口的进程；`reclaimStaleSshSessions` 还会结束你在那里的空闲 SSH 会话（[远程端口被占用](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-SSH-%E9%9A%A7%E9%81%93%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#reclaim)）。

<a id="page-policy"></a>

## 页面只使用它自己的源 <kbd>0.9.33 新增</kbd>

- **页面策略。** 应用页面、分享链接的查看页面和 **Preview as shared** 会发送一个 `Content-Security-Policy`，让页面只能向它自己的源加载内容和建立连接：脚本、样式、字体、图片、请求、实时连接、service worker 和表单，外加页面自己使用的 `data:` 和 `blob:` 图片。它不指名任何主机、地址或端口，也不读取任何设置，所以无论通过 IP 地址或单个单词的主机名访问，还是位于使用自签名证书的 HTTPS 后面或路径前缀之下，它的表现都一样。页面自己的内联脚本仍会运行。它阻止的是让页面从其他网站加载代码，或向那里发送数据。
- **其他网站不能嵌入页面。** 同一策略带有 `frame-ancestors 'self'`，再加上每个响应上的 `X-Frame-Options: SAMEORIGIN`，因此其他网站无法把应用放在一个诱饵页面下面，诱使你去点击。
- **其他网站上的图片是链接。** 智能体回复中指向其他网站地址的图片、视频或音频不会被加载，因为这个地址可能把数据带出去；回复会显示一个链接（[图片、媒体与公式](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#media-in-replies)）。
- **带完整性哈希的库。** marked、KaTeX 和 highlight.js 随 OAR 一起提供，并从中继加载，每个都用它的哈希检查。改写 JavaScript 的代理或隧道会破坏 Markdown 渲染（[反向代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。
- **页面模板。** 中继只通过应用自己的路由提供它的页面，页面的基础路径也只取自中继自己主机上的地址。0.9.33 之前，指向某个中继的精心构造的链接可以让页面从其他网站加载它的脚本。带有 `:` 的路径不会从页面所在文件夹提供（在 Windows 上它可以指向文件的一个数据流）。

<a id="leaves"></a>

## 什么会离开你的机器

OAR 没有遥测。中继不会把用量数据发送给 OAR 或任何其他人。它只出于以下原因联系这些主机：

- **oar.sh，只有在你选择加入时。** **Settings → General**（设置 → 常规）中的 **Check for updates automatically**（自动检查更新）默认关闭。当你开启它后，中继会立即、在每次启动时以及此后大约每 12 小时询问一次 `https://oar.sh/latest.json`。该请求是一个普通的 `GET`，带 `Accept: application/json`，并且一旦有了答案，还会带 `If-None-Match`。它不携带任何版本、令牌、账户或机器信息。**Check for updates**（检查更新）按钮和不带 `--to` 的 `oar update` 读取同一个文件。中继环境中的 `OAR_NO_UPDATE_CHECK=1` 会停止这一切。参见[更新检查](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#check)。
- **npm，当你更新时。** `npm install -g` 会与 npm 注册表通信。
- **每个提供商，每一轮。** 你的消息以及智能体为任务读取的任何内容都会发送给对话背后的提供商：GitHub Copilot、OpenAI（或你设置的基础 URL）、Claude、Claude API、Cursor、Grok 或 DeepSeek（或你设置的基础 URL）。适用的是它们的条款，而不是 OAR 的。
- **DeepSeek。** <kbd>0.9.17 新增</kbd> 中继会把 DeepSeek 密钥发送到 `https://api.deepseek.com`，或发送到 **Settings → Providers → DeepSeek**（设置 → 提供商 → DeepSeek）中 **Advanced**（高级）下设置的基础 URL（`https`，或仅在同一台机器上的 `http`），而不会发送到其他主机：在保存密钥或基础 URL、或刷新 **🤗 Select Models**（选择模型）中的列表时列出模型，以及读取余额（见下）。DeepSeek 对话的 Claude Code 会把它的轮次发送到该地址下的 `/anthropic`，带有与任何 Claude Code 对话相同的会话上下文。OAR 会关闭 Claude Code 自身发往 Anthropic 的流量（更新、遥测）。参见 [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder-and-session)。
- **Claude API。** <kbd>0.9.18 新增</kbd> 中继会把 Claude API 密钥发送到 `https://api.anthropic.com`，而不会发送到其他主机：在保存它、开启 Claude API 或刷新列表时列出该密钥的模型。Claude API 对话的 Claude Code 会把它的轮次连同密钥发送到那里。参见 [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#security)。
- **Claude Cloud。** 智能体在 Anthropic、在你仓库的克隆上运行。中继会把 Claude 登录令牌发送到 `https://api.anthropic.com`，而不会发送到其他主机。参见 [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **套餐用量，在你打开 Check Usage（查看用量）时。** 中继用它在机器上找到的登录读取你的账户：GitHub（`api.github.com`，用 `GH_TOKEN`、`GITHUB_TOKEN` 或 `gh` 的登录）、Grok（`cli-chat-proxy.grok.com`，用 Grok CLI 的登录）、Anthropic（在 Claude Cloud 开启时）、<kbd>0.9.17 新增</kbd> DeepSeek（在 DeepSeek 开启时，用已保存的密钥在 DeepSeek 基础 URL 读取余额），以及——只有在你输入了控制台会话令牌时——`cursor.com`。参见 [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **GitHub Actions。** 为了休眠检查，中继会针对你各个工作目录所属的仓库运行 `gh run list`（[让主机休眠](https://github.com/oar-sh/oar/wiki/%E8%AE%A9%E4%B8%BB%E6%9C%BA%E4%BC%91%E7%9C%A0-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。
- **已配对的中继。** 智能体通过 `relay_tool` 发送的内容会连同其令牌发送到那个中继的地址（[远程中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。
- **提供商安装程序，当你确认时。** 针对 Claude 或 Grok 的 **Install**（安装）会以中继用户身份运行提供商自己的安装脚本（`claude.ai`、`x.ai`）（[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)、[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。<kbd>0.9.28 新增</kbd> 针对 GitHub Copilot 的 **Install** 在 Linux 和 macOS 上运行来自 `raw.githubusercontent.com` 的 GitHub 安装脚本，在 Windows 上运行 `npm install -g @github/copilot`；**Update**（更新）运行 `copilot update`（[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)）。
- **推送通知。** 它们经过你浏览器厂商的推送服务，而且除非你另有选择，文本是通用的（[通知显示什么](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#content)）。

<kbd>0.9.33 新增</kbd> Markdown、数学和高亮库随 OAR 一起提供，页面从中继加载它们，所以打开应用不会联系任何其他主机。0.9.33 之前，每个打开应用的浏览器都会从 `cdn.jsdelivr.net` 和 `cdnjs.cloudflare.com` 加载它们。参见[图片、媒体与公式](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="logs"></a>

## 日志

中继会把它的控制台复制到状态文件夹中的 `logs/relay-console.log`，每行带一个时间戳。它在 5 MB 时轮换，并保留三个较旧的文件。在写入一行之前，中继会把你的中继令牌以及 `?token=` 或 `&token=` 之后的任何值替换为 `[token]`。<kbd>0.9.27 新增</kbd> 它还会按形状删去它发出的每一种凭据（智能体令牌、浏览器会话、登录链接、中继密钥）。`OAR_NO_CONSOLE_LOG=1` 会关闭该文件。单个错误令牌不会被记录；被锁定的地址会被记录，带一行以 `[auth]` 开头的内容。预览以短哈希命名，绝不以其令牌命名。分享读取会连同查看者的地址一起记录，当 **Store viewer IP addresses**（保存查看者的 IP 地址）关闭时则为 `not stored`。

worker 日志（`worker-<session>.log`）保存每个会话 worker 的输出，由 worker 自己写入，不经过上述替换。已删除对话的文件会保留。中继前面的反向代理或隧道保留自己的日志，其中可能含有 `?token=` 地址，而托管的 Cloudflare 隧道会把它的令牌显示为 `<redacted>`。请把所有日志都视为隐私，并且在把它们发布到任何地方之前先阅读一遍。

详情：[日志](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#logs)。

<a id="checklist"></a>

## 在暴露中继之前

1. 保持令牌随机，保存在你的密码管理器里，并远离你分享的地址。如果它泄露了，[生成一个新的](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rotate)，并在 **Settings → Security**（设置 → 安全）中让你不认识的浏览器退出登录。更新到 0.9.27 之后，如果此前有智能体在中继上运行过，就更换一次令牌。
2. 通过 HTTPS 访问中继：隧道或反向代理。当代理或隧道在同一台机器上运行时，保持 `localhostOnly` 开启。
3. 在另一台机器上的代理后面，把 `trustProxy` 设置为它，并且如果它重写 `Host`，设置 `allowedOrigins`（[另一台机器上的代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#other-host)）。完全不加任何请求头的转发器需要在 `tunnelMarkerHeaders` 中设置一个标记请求头。如果不允许远程用户重启中继，让代理拒绝那些端点。
4. 以一个你愿意把其权限、文件和登录都交给智能体的用户身份运行中继。如果对话只应在某些文件夹中启动，设置 `workspaceRootAllowList`，并记住它不会限制 shell。
5. 只有在用 [**Preview as shared**](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#preview)（预览分享效果）阅读过对话之后再分享它，并隐藏不该出现的内容。路径过滤对自由文本只能尽力而为。在 **Settings → Sharing** 中停止你不再需要的链接。
6. 只发布你愿意让任何拥有链接的人看到的内容作为[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#keep-in-mind)，并在完成后关闭它。它在中继重启后仍然存在。
7. 除非你需要，否则保持[智能体会话](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)关闭。对于[已配对的中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#limits)，有意识地选择 **Agents may** 级别，并在不需要的地方关闭 **Accept prompts from other relays' agents**。两边都运行 0.9.27 后，对仍标为 **Legacy token**（旧式令牌）或 **Old version**（旧版本）的中继使用 **Re-pair**（重新配对）。
8. 点击[审批卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approvals)上的按钮。
9. 如果你完全不希望与 oar.sh 联系，设置 `OAR_NO_UPDATE_CHECK=1`。

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/remote-access/security/">oar.sh/zh-cn/docs/remote-access/security/</a> 的副本。在此处所做的更改会被覆盖。</sub>
