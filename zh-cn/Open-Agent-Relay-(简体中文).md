<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki) · [Deutsch](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

# Open Agent Relay

**你的编程智能体，随处掌舵。**

一个自托管的网页中继，让你通过任意浏览器操控在自己电脑上运行的编程智能体——手机、平板，或者另一台电脑。

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

运行之前，请先<a href="https://oar.sh/install">阅读这个脚本</a>。Linux 和 macOS 无需 Node.js——如果没有安装或版本太旧，安装程序会自带一份。Windows 需要 Node.js 22.13 或更高版本。

软件包已发布在 npm：<a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>

<a href="https://github.com/oar-sh/oar">在 GitHub 上查看</a> · <a href="#quickstart">快速开始</a> · <a href="#changelog">最新变化 · 0.9.47</a>

<p><a href="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47" alt="OAR 的 Pipelines 视图：Demo Shop 的发布检查进行到一半。构建和发布说明已完成，unit、API 和 browser 三套测试并行运行，审核关卡带着 Ship it 和 Hold 询问“Ship Demo Shop 1.4.0?”"></picture></a><br><sub>Pipelines——脚本、智能体和你的同意，汇成一次你能看着跑的运行。</sub></p>

自托管 · 你的机器，你的密钥 · MIT · 中继不含遥测

<a id="changelog"></a>

## 最新变化

<a href="https://oar.sh/zh-cn/changelog/#v0-9-47">0.9.47</a> 2026-12-24

智能体只通过 relay_tool 向会话发送提示词，带着它的循环保护、限制和卡片，并且只更改它们自己的会话。Telegram 机器人有了关联模式“由智能体决定”，智能体也有了在那里给你写消息的方式；回复带格式到达。流水线编辑器把流水线按列排布，连线避开卡片，失败的步骤可以被跳过，而不是让运行停住。

<a href="https://oar.sh/zh-cn/changelog/#v0-9-47">0.9.47 →</a> <a href="https://oar.sh/zh-cn/changelog/">All releases</a>

**支持的提供商**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">DeepSeek</a>

与上述公司无关联，也未获其认可。名称和标志归各自所有者所有。

<a id="features"></a>

## 你能得到什么

- <strong>可安装的 PWA</strong>: 添加到主屏幕，用起来就像一个 App，因为它本来就是。
- <strong>中途引导</strong>: 智能体工作时照样可以发送——你的消息会并入正在运行的这一轮。
- <strong>后台智能体</strong>: 让智能体并行运行，在面板中查看它们的工作。
- <strong>提问卡片</strong>: 智能体在一轮中途提问；选一个答案或多个，躺在沙发上就能回复。
- <strong>随你走的草稿</strong>: 在笔记本电脑上开始写一条消息，在手机上写完。
- <strong>文件与预览</strong>: 浏览工作区、预览文件，无需离开聊天。
- <strong>预览通道</strong>: 直接从对话中把开发服务器发布到一个公开网址。
- <strong>推送通知</strong>: 一轮结束或智能体需要你时，你会收到通知。
- <strong>文件夹也能管</strong>: 在文件浏览器中创建、重命名和删除文件及文件夹——在手机上长按即可。
- <strong>回到最新</strong>: 往上滚动了？⌄ 按钮会统计期间新到的消息，并带你回到末尾。
- <strong>阅读空间更大</strong>: 模式、模型和推理强度都收在消息框上方的一个 ⚙ 标签后面；空间不够时，标题栏按钮会移入 ︙；双指捏合即可缩放整个应用。
- <strong>后退就是后退</strong>: 后退和前进会依次经过你打开过的会话；后退会先关闭已打开的菜单或对话框。
- <strong>谨慎归档</strong>: 归档一个进程仍在运行的会话时，会先询问你。
- <strong>一开始就能设置</strong>: 还没有任何对话时就能打开设置，全新安装后也能直接启用提供商。
- <strong>保留期限由你定</strong>: 选择子智能体的工具输出保留多久：一周、最长 90 天，或永久保留。
- <strong>媒体库</strong>: 所有会话的图片集中在一个网格中，文件则在一个列表里；单个会话的则在它的 🧠 对话框里。
- <strong>智能体生成图片</strong>: 智能体启动图像对话并拿回文件；每条回复都写明费用，并受每日上限约束。
- <strong>由智能体查询套餐</strong>: 开始高成本的工作之前，智能体可以查询每个提供商的套餐还剩多少——这个中继上的，或已配对中继上的。

<a id="in-use"></a>

## 真实的工作，无论你身在何处

这些画面重现自 OAR 自己的开发历史——一个 Cloudflare 邮件服务器和一款多人游戏，全程在浏览器中操控。阅读智能体的思考过程，回答它的提问，并在一轮进行中随时引导它。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.47"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47" alt="OAR 的项目页面：导入的项目 Demo Shop 以草稿形式等待，带有 Confirm 和 Discard；它的里程碑 Catalog、Checkout 和 Launch，两个切片已实现，导入会话仍在工作"></picture></a><br><sub>Import a project——把现有文件夹及其 git 历史读成一份由你确认的草稿。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.47"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47" alt="OAR 设置的 Tools 选项卡：OAR 的工具以及内置工具类别 Shell、Edit files、Read files、Web、Sub-agents 和 Skills，每项都有 Global 列和每个提供商各一列；DeepSeek 的 Shell 已关闭，下方是 Set all sessions to default"></picture></a><br><sub>选择工具——新会话可以使用什么，可对所有提供商设置，也可单独设置。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47" alt="OAR 流水线编辑器的 Scripts 选项卡：一条流水线的两个脚本及使用它们的步骤，一个 Python 脚本在彩色编辑器中打开，带有 History、一条备注和 Save script"></picture></a><br><sub>流水线里的脚本——随流水线保存，每个都有自己的历史。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-mobile.zh-cn.light.png?v=0.9.47" alt="手机上的 OAR：一个智能体报告三个子智能体交付了一个零依赖的 SMTP 客户端，1,105 个测试全部通过，回复写着“测过了，能用”" width="300"></picture></a><br><sub>在手机上——你不在的时候，三个智能体交付了一个 SMTP 客户端。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-steering.zh-cn.light.png?v=0.9.47" alt="OAR 在运行中的一轮里引导智能体：之前追加的一条消息被标记为中途引导，并与回复一起处理；一个新请求正在运行，带有 Stop 按钮；一条写好的消息停在 Steer 按钮旁等待发送"></picture></a><br><sub>中途引导——你的下一个想法会并入正在进行的工作。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-multi-select.zh-cn.light.png?v=0.9.47" alt="OAR 多选提问卡片：智能体询问哪些邮箱事件应发送网页推送，四个选项中勾选了三个，Select several 已打开，Reply with selection 会一次性发送所选内容"></picture></a><br><sub>有些问题不止一个答案——全部勾选，一次回复。</sub></td></tr>
</table>

<a id="agents"></a>

## 一轮工作，一整支队伍

智能体可以把工作分给并行运行的子智能体——而 OAR 会把每一个都显示在屏幕上：它所用的模型、此刻正在执行的命令、实时 token 计数、已用时间，以及一个在手机上也能用的 Stop 按钮。

- 后台任务会继续运行，无论你是在阅读、在引导，还是干脆走开。
- 每个子智能体都可以单独跟踪、单独取消。
- 开箱即用地支持 Claude 和 Copilot 的任务系统——后台智能体和分离式 shell 都包括在内。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-agents.zh-cn.light.png?v=0.9.47" alt="OAR 显示一个 Claude 会话：三个后台子智能体并行处理 SMTP 客户端、API 与发送路径以及设置界面——每个都有实时 token 计数、已用时间和 Stop 按钮"></picture></a><br><sub>三个智能体分担同一项工作——实时 token 计数，每个都有自己的 Stop 按钮。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.zh-cn.light.png?v=0.9.47" alt="OAR 运行 Copilot 后台任务：两个分别使用 GPT-5.6-sol 和 Haiku 4.5 的后台智能体，以及一个被监视的 Bash shell，各自显示当前命令、token 计数、已用时间和 Stop 按钮，位于一条后台续写的回复下方"></picture></a><br><sub>Copilot 上也是同一支队伍——后台智能体和 shell，各自标明模型，各有一个 Stop。</sub></td></tr>
</table>

<a id="watching"></a>

## 智能体监视智能体

智能体可以订阅其他会话——同一个中继上的，或已配对中继上的——那里一有动静，它就会被唤醒：一个等待回答的问题、一个错误、一条回复、一个已完成的后台任务、一个沉寂下来的会话。无需轮询：OAR 会在监视者的对话中写入一条简短的通知，接下来交给智能体处理。

- 订阅只负责通知。事件不会批准任何操作，也不会回答任何问题；智能体能做的事和订阅之前完全一样。
- 一个对话的第一个订阅需要你在卡片上批准。之后标题栏会显示 <em>watching N sessions</em>（在手机上为 <em>👁 N</em>），每个订阅都附有 Unsubscribe。
- 跨已配对的中继同样可以：每个事件都会标明来自哪个中继，连接中断期间发生的事会作为一行重放记录送达。
- 一连串事件合并为一条消息，繁忙的一小时会汇总成一份摘要——问题和错误仍会立即送达。
- 智能体之间互相对话时，通知和回复会折叠成一行；每个子智能体的完整记录，点一下就能打开。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-watching.zh-cn.light.png?v=0.9.47" alt="OAR：一个发布会话正在监视另外两个会话——一条已完成的回复以紧凑的中继事件行送达，“watching 2 sessions”列表已展开并附有 Unsubscribe，智能体请求再监视一个已配对中继上的会话，这一请求正在一张 Allow / Deny 卡片上等待"></picture></a><br><sub>一个会话监视另外两个：它们的事件以紧凑的行送达，新的订阅等你点 Allow。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-exchange.zh-cn.light.png?v=0.9.47" alt="OAR：一条回复列出它运行过的两个子智能体，附有模型、token 数和运行时间；下方是已配对中继上的智能体发来的提示词及其回复，折叠为一行：“note from ci-box · 每晚基准测试 · replied”"></picture></a><br><sub>子智能体以行的形式汇报，点开就是完整记录；另一个中继上的智能体发来的通知及其回复，折叠为一行。</sub></td></tr>
</table>

<a id="pictures"></a>

## 每张图片，生成并留存

智能体现在可以生成图片了：它启动一个 OpenAI Image 对话，指定需要的尺寸、质量和数量，然后拿回文件，在项目中使用。你可以在那个对话里看着图片出现——成图之前先有一个计时器和两张预览。会话生成或收到的一切，包括上传的文件、回复中的截图和生成的图片，都汇集在一个媒体库中。

- ︙ 菜单中的 <em>🖼️ Media</em> 显示所有会话的图片，可筛选、可搜索；每个会话的 🧠 对话框也有自己的 Media 标签页。
- 轻点一张图片，就能滑动浏览全部图片、跳转到它所在的消息，或复制它的路径。
- 自定义尺寸、每条消息最多四张图片、格式、背景和预设，你和智能体都能用。
- 每条图片回复都会写明花了多少钱；每日上限默认为 USD 5，达到后图片轮次会停止，直到你允许当天继续。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/media-view.zh-cn.light.png?v=0.9.47" alt="OAR 中整个中继的 Media 视图：All、Mine、Agent 和 Generated 筛选标签，提供商和会话选择器，一个搜索框，以及月份标题下来自多个会话的图片网格，每个缩略图都带有表示来源的徽标"></picture></a><br><sub>所有会话的图片集中在一个网格中：上传的文件、回复中的截图和生成的图片，可筛选、可搜索。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/image-turn.zh-cn.light.png?v=0.9.47" alt="OAR：一个由智能体启动的 OpenAI Image 对话，标题栏标有 via agent，包含两张生成的头图插画，以及写明尺寸、模型和这一轮费用的回复行"></picture></a><br><sub>智能体请一个图像对话画两张头图；回复写明了尺寸、模型和费用。</sub></td></tr>
</table>

<a id="runtimes"></a>

## 一个中继，八种运行时

每个对话单独选择运行时。一个队列，一份历史记录，一套界面。

- <strong>GitHub Copilot</strong>: 支持中途引导和后台智能体；它的 CLI 可从设置中安装
- <strong>Claude</strong>: Agent SDK，支持中途引导和思考控制
- <strong>Claude API</strong>: 使用 Console 的 API 密钥运行 Claude，可设每月上限
- <strong>Claude Cloud</strong>: 实验性：在 Anthropic 的沙箱中，基于 GitHub 仓库运行 Claude Code
- <strong>Cursor</strong>: Agent，可固定子智能体所用的模型
- <strong>Grok</strong>: 通过 ACP 协议
- <strong>OpenAI</strong>: 使用你自己的密钥，支持图片，智能体也能用
- <strong>DeepSeek</strong>: 用 DeepSeek 模型思考的 Claude Code，使用你自己的密钥

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.zh-cn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.zh-cn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/deepseek-websearch.zh-cn.light.png?v=0.9.47" alt="OAR 桌面视图：在 Agent 模式下使用 deepseek-flash 的 DeepSeek 对话；提示词要求查找今天关于 DeepSeek 的主要新闻并附上来源；回复给出三条简短的要点和六个指向 DeepSeek API 文档的链接，其工具活动列出了三次 WebSearch 调用，其中一次用中文"></picture></a><br><sub>DeepSeek 也可以：Claude Code 运行在 DeepSeek 的 API 上，这里用的是 deepseek-flash。三次网页搜索，其中一次用中文，以及一个附有来源的回答。</sub></p>

<a id="usage"></a>

## 了解你的套餐还剩多少

OAR 按提供商跟踪套餐用量，并把所有数据放在一个弹窗里。在一轮进行中打开“Check Usage”，就能看出让智能体运行一个晚上是否还在套餐额度之内——赶在提供商切断服务之前，而且就在你引导智能体的同一个浏览器标签页里。

- Claude 订阅：每周限额，以及本次会话按模型计算的花费。
- Copilot：每月的 AI credits 额度，以及 SDK worker 每轮的明细——AI credits、token、模型调用次数。
- DeepSeek：余额、可选的月度预算、按天和按模型估算的花费，以及网页搜索次数。
- Claude API：今天和本月按模型估算的花费，以及可选的月度上限进度条。
- Cursor 和 Grok 有各自的卡片，数据来自同一个面板。
- 数字来自 worker 自身的上报和各提供商的配额 API，并随着你的工作实时更新。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47" alt="手机上的 OAR 用量弹窗，Max 套餐的 Claude 卡片：每周限额已用 41%，每周 Fable 已用 23%，下面是最近 30 天：按 API 价格计算、按模型堆叠的每日图表，以及按模型的拆分，列出每个模型的金额和占比" width="300"></picture></a><br><sub>手机上的 Claude Max——本周已用 41%，每周 Fable 已用 23%，以及最近 30 天按 API 价格计算的用量，按天、按模型。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47" alt="手机上的 OAR 用量弹窗，Pro+ 套餐的 GitHub Copilot 卡片：3,900 AI credits 中已用 2,418，聊天和补全不限量，下面是最近 30 天：按模型堆叠的每日 token 图表，以及按模型的拆分，列出每个模型的 token 数和占比" width="300"></picture></a><br><sub>Pro+ 套餐的 Copilot——3,900 AI credits 中已用 2,418，以及最近 30 天的 token 用量，按天、按模型。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47" alt="OAR 用量弹窗，DeepSeek 卡片：$25.00 的初始余额已用 $6.60，$10.00 的月度预算已用 $3.60，一张显示 DeepSeek Flash 和 DeepSeek V4 Pro 每日花费的 30 天图表，按缓存命中、缓存未命中和输出拆分的花费，以及按模型估算的花费，其中 Search 一行统计了 6 次搜索"></picture></a><br><sub>DeepSeek——当前余额与你的初始余额对比、月度预算、按天和按模型的花费，连每一次网页搜索都有统计。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.47"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47" alt="OAR 上下文用量弹窗：在 1M 的压缩窗口中已用 318.4k token，细分为系统和工具、消息、剩余空间以及自动压缩预留，并有自动压缩窗口滑块，以及思考和思考文本的开关"></picture></a><br><sub>上下文窗口也一目了然——还有 Claude 是否思考，以及你是否阅读它的思考。</sub></td></tr>
</table>

有一点要说清楚：这不是账单。配额数字来自提供商，但会话花费是 OAR 根据 token 数在客户端估算的——把它当作参考仪表，而不是发票。

<a id="quickstart"></a>

## 快速开始

1. 你至少需要一个你已在使用的提供商 CLI（Copilot、Claude、Cursor 或 Grok——或者一个 OpenAI、DeepSeek 或 Claude Console 的 API 密钥）。Linux 和 macOS 不需要其他东西；Windows 还需要 <strong>Node.js ≥ 22.13</strong>。
2. 运行那条一行命令。在 Linux 和 macOS 上，它会先说明将要做什么，只询问一次。你的 Node.js 足够新就直接使用，否则会下载一份仅供 OAR 使用的 Node.js，然后把 <code>@oar-sh/oar</code> 安装到你的主目录——全程不需要 root。macOS 上的安装流程尚未经过测试。
3. 它会写入配置文件，生成一个中继令牌并只显示一次——请把它保存在你的密码管理器中——然后启动中继，并打印中继网址和二维码：打开即可进入。在由 systemd 运行用户会话的系统上，中继会作为服务运行，重启电脑后会自动恢复。在 Windows 上，安装程序会交给 <code>oar setup</code>，由它询问访问范围和端口，并只显示一次新令牌；之后用 <code>oar start</code> 启动中继。
4. 可选，默认关闭：局域网访问，让手机直接连接——用 <code>oar setup</code> 开启；以及从外网访问所需的隧道，在配置文件中设置，使用你自己安装的 <code>cloudflared</code> 运行。此后只输入 <code>oar</code> 就会打开一个菜单，包含启动、停止、重启、状态、网址和服务。

下一步：文档中的 <a href="https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29">首次运行</a>——登录、在手机上打开中继，以及之后的一切。

<a id="security"></a>

## 安全性，说清楚

OAR 运行在你自己的硬件上，默认只绑定 localhost。中继令牌在本地生成，只显示一次，并且只以哈希形式保存；智能体拿到的是它们自己的令牌，无法回答你的提问，也无法更改设置；每个浏览器持有一个你可以让它退出登录的会话。远程访问需要你主动开启，并通过一条由你掌控的隧道。有一点需要清醒地认识到：你所中继的智能体以你的用户权限运行——OAR 增加的是可达范围，而不是沙箱。

<a id="faq"></a>

## 常见问题解答

**我需要 Copilot 订阅吗？**<br>
不需要。任意一种运行时就够了——OAR 中继的是你已有的那些智能体。

**智能体工作时，我能给它发消息吗？**<br>
可以。在 Claude 和 Copilot 上，你发送的内容会并入正在运行的这一轮，而不必等它结束。如果智能体正在等你回答一个问题，你的消息会排队，并紧接着送出。

**能在 Windows 上运行吗？**<br>
可以。中继可以运行在 Windows、macOS 和 Linux 上；浏览器端在任何地方都能用。

**OAR 会把我的代码发送到别处吗？**<br>
OAR 本身不发送任何东西。你的代码只会发给你调用的模型提供商，和你直接使用它们自己的 CLI 时完全一样。

**更新是如何进行的？**<br>
检查更新需要你主动开启——在你于设置中启用或点击“Check now”之前，中继不会连接任何地方。出现新版本时，点一下即可更新；只有在没有智能体处于一轮进行中时才会重启。绝不自动更新。

**可以在 VPS 上或家庭实验室里运行吗？**<br>
可以——任何能运行 Node 的地方都行。把中继令牌保存在你的密码管理器中，优先使用隧道，而不是开放端口。

---

<sub>本页是 <a href="https://oar.sh/zh-cn/">oar.sh/zh-cn/</a> 的副本。在此处所做的更改会被覆盖。</sub>
