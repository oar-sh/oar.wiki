<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/relay_tool) · [Deutsch](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

借助 `relay_tool`，智能体可以与[*其他会话*](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)协作：列出并读取它们、给其中一个发送提示词、启动一个新会话、等待回复、回答另一个智能体提出的问题、停止或归档会话，还可以请求在它所监视的会话中发生事情时被唤醒。<kbd>0.9.39 新增</kbd> 它还能在你从自己的 Chrome 共享的标签页中工作（[`browser`](#browser)）。

它可以访问两种中继：

- **此中继**，即智能体自身运行于其上的中继。智能体可以把任务的一部分交给这里的其他会话。在你开启之前是关闭的。<kbd>0.9.7 新增</kbd>
- **已配对的中继**，即你与此中继[配对](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#pairing)的其他 OAR 中继，例如你工作站上的中继和服务器上的中继。在每个对话中保持锁定，直到你提及该中继。

该工具在拥有它的每个提供商上都相同；参见[按提供商](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%B7%A5%E5%85%B7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#by-provider)了解谁拥有它以及名称。

<a id="name"></a>

## 名称 <kbd>0.9.18 新增</kbd>

在 0.9.17 及更早版本中，该工具名为 `remote_relay`。现在它在每个提供商上都列为 `relay_tool`（Claude 的智能体看到 `mcp__relay__relay_tool`），操作和字段相同。以旧名称写入的工具行仍显示为该工具。

- **更新时正在运行的会话。** 会话的智能体在其 worker 启动时获得工具列表，而 worker 在中继重启期间会继续运行。这样的会话的智能体在它的 worker 再次启动之前，仍以 `remote_relay` 拥有该工具，例如在 [**Kill session**（强制结束会话）](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#kill)之后。它的调用继续有效：无论以哪个名称，调用都以相同方式到达中继。当中继以 Linux 服务运行时，worker 可能随中继停止，随后以新名称回来。
- **OAR 自己的 MCP 服务器**，即 Grok 使用的那个，仍然会执行对 `remote_relay` 的调用，但不再列出它。
- **你自己的指令。** 如果你的指令、权限规则或 hook 中使用了 `remote_relay` 或 `mcp__relay__remote_relay`，请改为 `relay_tool` 或 `mcp__relay__relay_tool`：在 OAR 的 MCP 服务器之外，旧名称会被拒绝。

<a id="what-you-see"></a>

## 你会看到什么

- **审批卡片。** 在智能体于对话中启动第一个会话之前、在它第一次监视会话之前，以及在对话处于 *ask* 或 *plan* [中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-tools)时的每个写入操作之前，都会用一张[提问卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approvals)征询。
- **回复中的工具调用。** 智能体的活动会显示每次调用，带有 🛰️、操作、中继和会话。
- **“via agent”**（经由智能体）。智能体启动的会话会在[对话列表](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#row)中以及其标题下方带有 **via agent · "title"**，指明智能体运行所在的对话。<kbd>0.9.11 新增</kbd> 它位于该对话下的一个[会话分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)中，<kbd>0.9.16 新增</kbd> 或位于智能体指定的分组中。
- **“↗ from …”**（来自 …）。智能体发送的提示词在接收方带有徽标，标明发送的中继、会话和模型。
- **监视。** 监视其他会话的对话会在其标题栏中显示 **watching N sessions**（正在监视 N 个会话）；[小标签](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#chip)列出它的订阅，每个带有一个 **Unsubscribe**（取消订阅）按钮。被监视的会话显示一个 [**watched**（监视）徽标](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#badge)。

<a id="setup"></a>

## 启用

<kbd>0.9.44 新增</kbd> `relay_tool` 存在于每个会话中，适用于除 Claude Cloud 外的每个提供商（它的沙箱和以前一样没有这个工具），中继会判断每一次调用。智能体用它能触及什么，取决于以下各项：

| 让智能体在何处工作 | 这样做 |
|---|---|
| 此中继 | 开启 **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay**（设置 → 中继 → 智能体会话 → 智能体可以在此中继上启动和使用会话）。默认关闭。 |
| 另一个中继 | 在 **Settings → Relays** 下[配对它](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#pairing)，然后在对话中[提及它](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#unlock)（`@name`）。 |
| <kbd>0.9.39 新增</kbd> 你自己的 Chrome | 打开 **Settings → Browser link → Agents may use linked browsers**（设置 → 浏览器关联 → 智能体可以使用已关联的浏览器），并关联一个浏览器。这样即使没有配对任何中继、智能体会话也已关闭，`relay_tool` 也能触及它。参见[浏览器关联](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。 |

没有配对任何中继且智能体会话关闭时，[`list_relays`](#list-relays) 会说明这一点。

在 0.9.44 之前，会话的 CLI 在启动时询问中继是否列出这个工具，只有当上表中某一行适用时才会列出。你开启时已经在运行的对话，要等到它的智能体再次启动才会有这个工具；在中继重启或繁忙时启动的 CLI，在 CLI 重启之前一直没有它。

<a id="relay"></a>

## 命名中继

除 `list_relays` 外的每个操作都作用于一个中继，在 `relay` 中指定：

- `"this"`，或此中继自己的名称，即智能体运行于其上的中继。它无需提及。
- 已配对的中继用其中继名称或主机命名，如 `list_relays` 所示。

对于四个订阅操作、<kbd>0.9.16 新增</kbd> 三个定时操作和三个提问操作，`relay` 可以省略，意为 `"this"`。定时任务只在此中继上生效。

<a id="locked"></a>

### 锁定与解锁

[已配对的中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#unlock)在对话中保持 **locked**（已锁定），直到发生以下情况之一：

- 你在某条消息中提及它：输入 `@` 并选择它，或写出它的名称或主机名。名称为 IP 地址或 `localhost` 的中继只有带前导 `@` 才算数。
- 该中继上的智能体向对话写入。该中继随后打开，这样这里的智能体就能回答。

一旦解锁，它在对话的剩余时间里保持打开。锁定的中继会拒绝除 `list_relays` 外的每个操作；智能体被告知请你在对话中提及该中继。

<a id="permissions"></a>

## 权限与批准

<a id="agents-may"></a>

### 已配对的中继允许什么

每个已配对的中继在 **Settings → Relays** 下都有一个 [**Agents may**（智能体可以）](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents-may)级别。新的配对从 **Full**（完全访问）开始。

| 级别 | 操作 |
|---|---|
| **Read only**（只读）（`read`） | `relay_info`、`usage`、`list_sessions`、`read_session`、`read_task_output`、`wait`、`subscribe`、`unsubscribe`、`list_subscriptions`、`transfer_subscriptions` |
| **Read and prompt**（读取并发送提示词）（`prompt`） | 上述各项，以及 `send` |
| **Full**（`full`） | 上述各项，以及 `create_session`、<kbd>0.9.16 新增</kbd> `update_session`、`stop`、`archive`、<kbd>0.9.39 新增</kbd> `browser`；也包括 `answer_question`，但 <kbd>0.9.27 新增</kbd> 它对每个问题都会被拒绝（[见下文](#answer-question)） |

`list_relays` 不需要级别。此中继本身始终算作 **Full**。

在另一端，[**Accept prompts from other relays' agents**（接受其他中继上智能体的提示词）](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#inbound)（已配对中继上的 **Settings → Relays**）会关闭另一个中继的智能体在那里可以更改或监视的一切：提示、启动、回答、停止和归档会话，以及订阅它们。列出和读取会话、读取任务输出、等待、`relay_info` 和 `usage` 仍然有效。

<a id="approvals"></a>

### 何时征询你

| 情形 | 会发生什么 |
|---|---|
| 对话处于 *ask* 或 *plan* [中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-tools)，且智能体调用一个写入操作（`send`、`create_session`、`update_session`、`answer_question`、`stop`、`archive`） | 每次都会用一张提问卡片征询你。 |
| <kbd>0.9.16 新增</kbd> 一个对话首次对某个中继上并非由该对话启动的会话（你的、另一个智能体的，或启动了该智能体的那一个）执行 `update_session` | 卡片会指明会话以及将要更改的内容。**Allow**（允许）涵盖该对话之后对该中继上此类会话的更改。**Deny**（拒绝）拒绝该调用。参见 [`update_session`](#update-session)。 |
| 对话在此中继上首次 `create_session` | 一张[审批卡片](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approval)显示提供商、文件夹或仓库、<kbd>0.9.16 新增</kbd> 它所指定的分组，以及提示词。**Allow** 涵盖该对话的智能体之后启动的每个会话，中继重启后也是如此。**Deny** 拒绝那一次调用。 |
| <kbd>0.9.34 新增</kbd> `create_session` 或 `update_session` 指定了一个还不存在的会话分组，而 **Create session groups**（创建会话分组）为 **Ask**（询问），且该对话没有对此的 **Allow for this session**（在此会话中始终允许） | 智能体这一轮上出现一张卡片：**Allow once**（仅允许一次）、**Allow for this session**、**Always allow**（始终允许）或 **No**（否）。参见[创建分组](#create-group-new)。 |
| 对话在中继上的首次 `subscribe`，以及每次对 `all` 的 `subscribe` | 一张[审批卡片](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approval)指明会话和中继。 |
| `transfer_subscriptions` | 始终征询。 |
| 智能体在没有你的消息的情况下已向其他智能体发送了 30 条提示词，即[循环保护](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard) | 下一条会先征询，在任何模式下都是如此。**Allow** 重新开始计数。<kbd>0.9.28 新增</kbd> **Allow for this session**（在此会话中始终允许）还会让那个对话不再询问，直到你在 **Settings → Relays** 中撤销；这个数量就是那里的 **Loop guard**（循环保护）设置，0 表示从不询问。<kbd>0.9.16 新增</kbd> 只有你写的消息会重置计数；中继事件、用量上限后的跟进消息和重启后的说明都不会。向其他会话发送的定时任务也计入（[定时任务](#schedules)）。<kbd>0.9.28 新增</kbd> 调用方向启动它的那个智能体所在的会话发出的 `send`，只要调用方这一轮中只有那个会话的提示词和你自己的消息，就不计数。 |
| <kbd>0.9.16 新增</kbd> 在 *ask* 或 *plan* 模式下为另一个会话 `schedule` | 提问卡片指明时间和提示词。为智能体自己的对话设置的定时任务则不会征询。 |

<kbd>0.9.20 新增</kbd> [仅计划](#plan-only)对话的智能体在这些规则中算作处于 *plan*，在 **Approve plan**（批准计划）之后那一轮 *agent* 期间也是如此。它的 `create_session` 默认也是 *plan*。`send` 的卡片只在智能体指定了模式时才显示模式。

<a id="local-rules"></a>

### 此中继上会话的规则

- **最多 4 个在工作。** 一个对话的智能体启动的会话中，同一时间最多 4 个可以有[排队或运行中的轮次](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#queue)。第五个会被拒绝，直到其中一个结束。
- **只有一层。** 智能体创建的会话本身无法再创建会话，<kbd>0.9.16 新增</kbd> 除非你为它开启 [**Agents in this conversation may start sessions**（允许此对话中的智能体启动会话）](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#may-create)。`list_sessions` 和 `read_session` 随后会显示 `"mayCreateSessions": true`。任何智能体都无法设置该开关。
- **不能作用于自身。** 智能体不能对它所运行的对话进行 `send`、`wait`、`stop` 或 `archive`，也不能回答自己的问题，<kbd>0.9.16 新增</kbd> 也不能更改其设置。
- **你的账户。** 智能体启动的会话使用此中继的提供商账户，并计入它们的[用量](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- 中继从不会自行归档这些会话。它们会留在你的列表中，直到你归档或删除它们，或智能体归档其中一个。

<a id="across-relays"></a>

### 跨中继

- 已经跨越两个中继的提示词不会被传递给第三个，除非你自己解锁了那个中继。读取和等待绝不受此限制。
- <kbd>0.9.26 新增</kbd> 由已配对中继上的智能体启动的会话，始终可以向启动它的会话 `send`，即使它这一轮也在处理来自它自己中继上会话的提示词。那个中继上的其他会话、第三个中继以及 `create_session` 仍受此限制。
- 另一个智能体收到的提示词以一行开头，说明另一个智能体正在与它对话：`[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`。
- 以此方式启动的轮次不会在另一个中继上发送“reply ready”[通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#events)。提问卡片仍会通知。
- 远程[地址](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#addresses)必须使用 `https://`。纯 `http://` 仅对环回和私有网络范围接受。

<a id="actions"></a>

## 操作

每次调用都指定一个 `action`。下表显示每个操作需要什么；级别是在已配对的中继上允许它的最低 **Agents may** 设置。

| 操作 | 它做什么 | 需要 | 级别 |
|---|---|---|---|
| [`list_relays`](#list-relays) | 各中继以及每个是否已解锁 | | 无 |
| [`relay_info`](#relay-info) | 一个中继的提供商、模型和文件夹，以摘要或完整形式 | `relay` | 只读 |
| [`usage`](#usage) | 每个提供商的套餐还剩多少 | `relay` | 只读 |
| [`list_sessions`](#list-sessions) | 查找会话 | `relay` | 只读 |
| [`read_session`](#read-session) | 读取会话的最近消息 | `relay`、`session` | 只读 |
| [`read_task_output`](#read-task-output) | 读取后台命令输出的末尾 | `relay`、`session`、`task_id` | 只读 |
| [`read_worker_log`](#read-worker-log) | <kbd>0.9.30 新增</kbd> 读取调用方会话自己的 worker 日志的末尾 | `relay` `"this"` | 仅此中继 |
| [`send`](#send) | 提示一个已有会话 | `relay`、`session`、`text` | 读取并发送提示词 |
| [`create_session`](#create-session) | 以第一条提示词启动会话 | `relay`、`text` | 完全访问 |
| [`update_session`](#update-session) | <kbd>0.9.16 新增</kbd> 为会话的后续轮次更改其设置 | `relay`、`session`、一个设置 | 完全访问 |
| [`wait`](#wait) | 继续等待回复 | `relay`、`session`、`message_id` | 只读 |
| [`answer_question`](#answer-question) | 回答另一个智能体提出的问题 | `relay`、`question_id`、`answer` 或 `choices` | 完全访问 |
| [`stop`](#stop) | 停止运行中的轮次 | `relay`、`session` | 完全访问 |
| [`archive`](#archive) | 归档一个会话 | `relay`、`session` | 完全访问 |
| [`subscribe`](#subscribe) | 被会话的事件唤醒 | `sessions` | 只读 |
| [`unsubscribe`](#unsubscribe) | 结束一个订阅 | `subscription_id` | 只读 |
| [`list_subscriptions`](#list-subscriptions) | 显示订阅 | | 只读 |
| [`transfer_subscriptions`](#transfer-subscriptions) | 接管另一个对话的订阅 | `from` | 只读 |
| [`schedule`](#schedule) | <kbd>0.9.16 新增</kbd> 让此中继稍后将提示词加入队列，一次或重复 | `text`、`at` 或 `every_minutes` | 仅此中继 |
| [`list_schedules`](#list-schedules) | <kbd>0.9.16 新增</kbd> 显示一个对话的定时任务 | | 仅此中继 |
| [`unschedule`](#unschedule) | <kbd>0.9.16 新增</kbd> 结束一个定时任务 | `schedule_id` | 仅此中继 |
| [`ask`](#ask) | <kbd>0.9.16 新增</kbd> 向你提问而不等待回答 | `question` | 自己的会话：无；其他会话：读取并发送提示词 |
| [`list_questions`](#list-questions) | <kbd>0.9.16 新增</kbd> 显示对话的提问 | | 只读 |
| [`withdraw`](#withdraw) | <kbd>0.9.16 新增</kbd> 撤回一个提问 | `question_id` | 只读 |
| [`list_projects`](#projects) | <kbd>0.9.35 新增</kbd> 列出项目 | | 只读 |
| [`read_project`](#projects) | <kbd>0.9.35 新增</kbd> 读取项目的里程碑、切片、链接和近期历史 | `project` | 只读 |
| [`next_slice`](#projects) | <kbd>0.9.35 新增</kbd> 给出第一个依赖均已验证的就绪切片 | `project` | 只读 |
| [`update_slice`](#projects) | <kbd>0.9.35 新增</kbd> 推进切片、更改其备注或添加链接 | `project`、`slice` | 读取并发送提示词 |
| [`update_project`](#projects) | <kbd>0.9.35 新增</kbd> 创建项目、修改项目、规划其里程碑和切片、关闭里程碑 | `project` | 完全访问 |
| [`browser`](#browser) | <kbd>0.9.39 新增</kbd> 在你从自己的 Chrome 共享的标签页中工作 | `relay`、`op` | full |
| [`list_pipelines`](#pipelines) | <kbd>0.9.45 新增</kbd> 列出流水线，每条带有其 `use` 行 | | read |
| [`read_pipeline`](#pipelines) | <kbd>0.9.45 新增</kbd> 读取一条流水线：文本、问题、修订版、开关、调用 | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>0.9.45 新增</kbd> 创建、更改、启用、删除或恢复一条流水线 | `pipeline`、`version`（`create` 时不需要） | full |
| [`run_pipeline`](#pipelines) | <kbd>0.9.45 新增</kbd> 启动一次运行，可用 `wait_seconds` 等待 | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>0.9.45 新增</kbd> 读取一次运行及其步骤，或列出一条流水线的运行 | `run` 或 `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>0.9.45 新增</kbd> 暂停、恢复、取消、停止、重试、退回工作，或设置流水线的开关 | `run` 和 `control`，或 `pipeline` 和 `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>0.9.45 新增</kbd> 提交会话自己的流水线步骤的结果；只有该步骤的会话可以调用 | `run`、`step` | read |

<kbd>0.9.45 新增</kbd> 对于项目和流水线，保存它们的中继也会检查级别：无论发起调用的中继允许什么，它都会按本表中的级别，以自己为那台已配对的中继设置的 **Agents may** 级别来限制其调用；提交检查的结果需要 *读取并发送提示词*，移动项目、释放认领和关联分组不需要级别。低于该级别时，回答是 `REMOTE_RELAY_FORBIDDEN`，写明所需的权限和级别，不会读取或更改任何内容；发起调用的智能体看到的是被那台中继禁止。保存时没有权限的配对保持 *完全访问*；未知的权限按 *只读* 处理。

结果是 JSON，<kbd>0.9.32 新增</kbd> 不带缩进。成功的调用具有 `"ok": true`、它所作用的 `relay` 以及一行 `summary`；失败的调用具有 `"ok": false`、一个 `code` 和一条 `error` 文本（[错误](#errors)）。下面的示例展示主要字段，名称和 id 均为虚构。

<kbd>0.9.16 新增</kbd> 一个操作不接受的参数绝不会被无声丢弃。`create_session` 和 `update_session` 会用 `REMOTE_RELAY_INVALID_INPUT` 拒绝调用，列出它们自己的参数，并且不做任何更改：`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.` 其他每个操作仍会运行，并在其结果的 `ignored` 中列出它不接受的参数，最多 20 个。空值（`null`、`""`、`false` 或空列表）算作没有参数，因为有些提供商会发送每个字段。

<a id="finding"></a>

### 查找中继和会话

<a id="list-relays"></a>

#### `list_relays`

列出已配对的中继，包含 `name`、`url`、`online`、`version`、`permission` 和 `unlocked`。当智能体会话开启时，此中继排在最前，标记为 `"self": true`。还会返回此中继的等待上限。它是唯一一个无需提及、也无需 `relay` 就能工作的操作。<kbd>0.9.44 新增</kbd> 在没有配对任何中继且智能体会话关闭的中继上，它会说明这一点。<kbd>0.9.46 新增</kbd> `list_relays` 和 `relay_info` 还会显示某台中继的 `storageHold`：`null`，或[存储保护](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#storage-hold)及其原因、可用空间和起始时间。

```json
{ "action": "list_relays" }
```

```json
{
  "ok": true,
  "summary": "list_relays: 2 relays, 1 unlocked",
  "self": { "name": "desk" },
  "relays": [
    { "name": "desk", "self": true, "online": true, "version": "0.9.19", "permission": "full", "unlocked": true },
    { "name": "build-box", "url": "https://build-box.example.com", "online": true, "version": "0.9.19", "permission": "full", "unlocked": false }
  ],
  "limits": { "maxWaitSeconds": 600, "maxActiveSessions": 4 }
}
```

<a id="relay-info"></a>

#### `relay_info`

中继提供什么，以便智能体为新会话选择提供商、模型和文件夹：它的名称、版本和平台，是否接受智能体提示词，每个提供商及其模型和推理强度，默认和最近的工作目录，以及[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#modes)。<kbd>0.9.30 新增</kbd> Copilot [已关闭](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)的中继会把 Copilot（`github`）列为未设置。从仍在 0.9.29 上的中继看，它会被列为已设置，但在 Copilot 已关闭的这个中继上，针对 Copilot 的 `create_session` 照样会被拒绝，也不会创建任何东西。<kbd>0.9.46 新增</kbd> 它会列出 `toolKeys`，即会话的 [`tools`](#session-tools) 可以指定的 key。

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>0.9.32 新增</kbd> 不带其他参数时，它返回一份摘要：每个提供商的 `modelCount` 以及它的模型接受的 `efforts`，但没有模型列表（<kbd>0.9.43 新增</kbd> 也没有 `defaultModel`：没有哪个提供商有默认模型；0.9.43 之前，摘要会列出它以及该模型接受的强度）；最近有活动的 15 个会话分组，`moreGroups` 统计其余的数量；八个最近的文件夹；以及一条 `hint`，说明如何获取更多内容。`provider` 会列出该提供商的模型以及每个模型接受的推理强度，`verbose: true` 则像 0.9.32 之前一样返回所有完整列表。未知的提供商会被拒绝，并附上名称列表。答案由智能体所在的中继生成，因此对仍在 0.9.31 上的已配对中继也是一样的。

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>0.9.16 新增</kbd> 它还会在 `groups` 中列出中继的[会话分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，即那里的 [`create_session`](#create-session) 可以指定的分组：每个都有 `id`、`name`（侧边栏显示的内容；对于无人命名的分组，则是头会话的标题）和 `memberCount`，最近有活动的分组排在前面。只有至少包含一个未删除会话的分组才会列出，最多 50 个；当有更多时，`groupsTotal` 会说明有多少。<kbd>0.9.32 新增</kbd> 摘要会列出其中 15 个；`verbose: true` 会列出全部。成员 id 和标题不在其中。当中继的分组无法读取时，例如因为它运行较旧的 OAR，`groups` 为 `null`，`groupsNote` 会说明原因，并说明那里的 `create_session` 不能接收 `group`。

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>0.9.25 新增</kbd> 对于[图像对话](#images)，它还会说明中继是否接受提示词中的图片（`imageInputs`），并在 `imagePresets` 中列出提示词可以指定的预设：五个内置预设和所有者自己的预设。

<a id="usage"></a>

#### `usage` <kbd>0.9.10 新增</kbd>

每个提供商的套餐在中继上还剩多少，这样智能体可以在开始会产生费用的工作之前检查：每个提供商一个状态及其仪表（已用、额度、剩余、利用率、重置时间），以及那里的 Claude [用量上限是否已暂停轮次](https://github.com/oar-sh/oar/wiki/%E8%BE%BE%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%97%B6-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。参见 [Check Usage（查看用量）](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。未设置或未跟踪的提供商会说明这一点。<kbd>0.9.30 新增</kbd> 当中继上的 Copilot [已关闭](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)时，答复中没有 Copilot 条目。<kbd>0.9.25 新增</kbd> `openaiImages` 给出中继今天的 OpenAI 图片花费、它的[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#daily-cap)以及剩余额度，例如 `today USD 1.20 of the daily cap of USD 5.00 (24 %), USD 3.80 left`。账户名、地址和令牌绝不会包含在内。

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

列出会话，包含 `id`、`title`、`provider`、`model`、`state`、`cwd`、最后活动时间和消息计数。`state` 为 `running_turn`、`background_only`（智能体已回答，[后台工作](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)仍在运行）或 `idle`；`tasks` 列出后台智能体和 shell 任务。

<kbd>0.9.11 新增</kbd> 位于[会话分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)中的会话还有 `group`：它的 `id`、`name` 以及会话在其中的 `role`（`head` 或 `member`）。<kbd>0.9.16 新增</kbd> `create_session` 可以把它创建的会话放入已有分组，[`update_session`](#update-session) 可以把会话移入或移出分组。<kbd>0.9.34 新增</kbd> 两者都只有经你[许可](#create-group-new)才会创建新分组。重命名、解散和重排分组都由你来做。

<kbd>0.9.20 新增</kbd> [仅计划](#plan-only)会话带有 `"planOnly": true`，在这里和 `read_session` 中都是如此。

<kbd>0.9.21 新增</kbd> 有 worker 进程的会话带有 `worker`，在这里和 `read_session` 中都是如此：它的 `kind`、它启动时所用的 `buildId`，以及 `stale`，当它运行的代码与那个中继不同时为 `true`。会话空闲后，中继会替换这样的 worker；参见[更新后的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)。版本早于 0.9.21 的已配对中继返回的 `buildId` 为 `null`，也从不标记为 `stale`。<kbd>0.9.48 新增</kbd> 过时的 worker 等待期间，`worker.hold` 说明它在等什么：`turn`、`question`、`compaction`、`background`、`settle`（一轮结束后的几秒）或 `quiet`。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active`：正在工作。`recent`：最新在前。`all`：翻阅所有。 |
| `query` | 文本 | | 仅标题包含此文本的会话 |
| `limit` | 1–100 | 20 | 页面大小。<kbd>0.9.43 新增</kbd> `scope` 为 `all` 时，一页会延续到其最后一个会话所在分组的末尾，即使超过 `limit`，因此大分组中的会话不会被跳过 |
| `cursor` | 文本 | | 上一页的 `nextCursor` |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

读取会话最近的消息，以及那里正在发生的事：它的 `state`、仍在撰写中的回复（`inFlight`），以及等待回答的任何 `pendingQuestions`（<kbd>0.9.16 新增</kbd> 每个都有 `kind`：`ask` 表示一个 [ask](#asks)，`ask_user` 表示会话正在等待的卡片）。<kbd>0.9.11 新增</kbd> 对于分组中的会话，`group` 会加上其他成员，最多 50 个，每个都有 `id`、`title`、`role`、`state`，归档时还有 `archived`。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `session` | id | 必填 | 来自 `list_sessions` 或 `create_session` |
| `last` | 1–50 | 10 | 最近的多少条消息 |
| `before` | 文本 | | 上一次读取的 `olderCursor`，用于向前翻页 |
| `include_activity` | true \| false | false | 是否包含每条回复的工具活动行 |
| `max_chars` | 500–50000 | 12000 | 整个结果的文本预算；长消息会被截断并标记 `truncated` |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>0.9.12 新增</kbd> 会话的每个 `tasks` 还有它的 `taskId`、`output`（是否有输出可供 [`read_task_output`](#read-task-output) 读取），对于输出在文件中的命令，还有 `health`：运行时的 `minutesSinceOutput`、`quiet` 和 `quietAfterMinutes`（中继的[静默设置](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#quiet)），以及有测试运行结果时的 `counts`。

<a id="read-task-output"></a>

#### `read_task_output` <kbd>0.9.12 新增</kbd>

读取后台 shell 命令或监视器输出的末尾，与[任务控制台](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#console)显示的输出相同：在任务运行期间，以及结束后一小时内。智能体可以检查另一个中继上的构建是否仍在忙、已静默或测试失败，而无需询问启动它的智能体。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `session` | id | 必填 | 运行该任务的会话 |
| `task_id` | id | 必填 | `read_session` 的 `tasks` 中的 `taskId` |
| `lines` | 1–500 | 200 | 最后多少行 |

结果包含 `task`（描述、类型、启动、`status` 和 `exitCode`）、`tail`（这些行，作为无颜色的纯文本，重复行标记为 `[×N]`）、`truncated`（当它们之前还有更多内容时）、`stall`（距上次输出的分钟数，以及对照中继设置的 `quiet`，在任务运行期间），当输出是[测试运行](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#test-runs)时，还有 `counts` 及其 runner 和通过、失败、跳过的测试数。凭据会像控制台中一样被遮蔽。`note` 会说明何时只有输出的末尾存在、何时输出已不存在，或何时向智能体的进程请求过输出且调用应在几秒后重试。

```json
{ "action": "read_task_output", "relay": "build-box", "session": "3f9c…", "task_id": "b7k2…", "lines": 50 }
```

```json
{
  "ok": true,
  "summary": "read_task_output → build-box session 3f9c2a1e task b7k2m9q4: 50 lines, running, last output 14 min ago, 412 passed, 2 failed",
  "task": { "id": "b7k2…", "description": "npm test", "type": "local_bash", "status": "running", "exitCode": null },
  "stall": { "minutes": 14, "since": "2026-10-18T09:12:00.000Z", "quiet": true, "quietAfterMinutes": 10 },
  "counts": { "runner": "vitest", "passed": 412, "failed": 2, "skipped": 0, "final": false },
  "tail": ["…"],
  "truncated": true
}
```

一个未运行且未在过去一小时内结束的任务会返回 `REMOTE_RELAY_NOT_FOUND`；早于 0.9.12 的中继会返回 `REMOTE_RELAY_UNSUPPORTED`。

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>0.9.30 新增</kbd>

在调用方会话所运行的中继上，读取该会话自己的 worker 日志的末尾，也就是 [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#worker-log) 向你显示的那份日志，凭据已被遮蔽。智能体可以自己查明它的 worker 为什么报告了错误，而无需请你打开日志。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `relay` | `"this"` | 必填 | 只能是会话运行所在的中继 |
| `lines` | 1–500 | 200 | 最后多少行 |

结果包含 `tail`（这些行，作为无颜色的纯文本，重复行标记为 `[×N]`）、`truncated`（当它们之前还有更多内容时），以及 `log`：其中有提供商、会话、文件的 `path`、`size` 和 `lastWriteAt`，以及在 `previous` 中列出的、重新启动时旧日志被移入的较早文件（`.1`）。尚未写入任何内容的 worker 会给出空的 `tail`、日志文件夹和一个 `note`。

它不接受 `session`：worker 日志只能由它自己的对话读取，因此指定一个会话会以 `REMOTE_RELAY_INVALID_INPUT` 被拒绝，指定另一个中继则以 `REMOTE_RELAY_UNSUPPORTED` 被拒绝。可以请另一个中继上的会话读取并引用它自己的日志。它不需要任何 **Agent sessions** 设置。

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### 提示

<a id="send"></a>

#### `send`

在已有会话中把提示词加入队列，并等待回复。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `session` | id | 必填 | |
| `text` | 文本，最多 100,000 个字符 | 必填 | 提示词 |
| `wait_seconds` | 0–3600 | 120 | 等待回复的时长；`0` 立即返回。参见[等待](#waiting)。 |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` 把提示词排在运行中的轮次之后，或在提供商支持的情况下引导进入其中。`fail` 在会话繁忙时拒绝。 |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | 会话自己的模式 | 该轮的[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。<kbd>0.9.20 新增</kbd> 不带它时，会话的模式保持不变；以前，该轮以发起调用的会话的模式运行。在[仅计划](#plan-only)会话上，除非是 `plan`，否则会被拒绝 |
| `model` | 文本 | 会话保持自己的 | 把会话切换到此[模型](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。<kbd>0.9.13 新增</kbd> 会先检查：参见[接受哪些模型](#models)。<kbd>0.9.43 新增</kbd> 没有自己模型的会话使用其消息最后指定的模型；没有的话，向 Copilot 会话的发送会被拒绝（409 `CONVERSATION_MODEL_REQUIRED`，“Choose a model in ⚙ and send again. Nothing was sent.”） <kbd>0.9.45 新增</kbd> 没有自己模型的 Claude、Claude API 或 DeepSeek 会话，会使用它固定的模型，否则使用它保存的模型偏好，并把它固定下来；两者都没有时，发送会被拒绝，返回 409 `CONVERSATION_MODEL_REQUIRED` 和该提供商的模型。对这些提供商，保存的或固定的 `auto` 视为没有模型 |
| `effort` | 文本 | 会话保持自己的 | [推理强度](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#effort)，例如 `low`、`medium`、`high`；另一个中继决定它的模型是否接受。DeepSeek 会话运行 `low`、`high` 或 `max`，并把其他名称映射到它们上，例如 `medium` 映射到 `high`（[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#reasoning-effort)） |
| `images` | 最多 4 个绝对路径 | 无 | <kbd>0.9.25 新增</kbd> 仅用于[图像会话](#images)：目标中继上的 PNG、JPEG 或 WebP 文件，供模型编辑或作为依据，第一个作为基础 |
| `image` | 对象 | 会话的默认值 | <kbd>0.9.25 新增</kbd> 仅用于[图像会话](#images)：这一轮的 `size`、`quality`、`count`、`output_format`、`background` 和 `preset` |
| `provider` | `claude` \| `claude-api` | 会话保持自己的计费 | <kbd>0.9.18 新增</kbd> 仅用于 Claude 会话：`claude`（订阅）或 `claude-api`（API 密钥）。指定另一种计费会从它的下一轮起[切换会话](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch-billing)，连同此消息一起。参见[切换计费](#send-billing) |

```json
{ "action": "send", "relay": "build-box", "session": "3f9c…", "text": "Did last night's deploy go through? Answer in two lines." }
```

```json
{
  "ok": true,
  "relay": "build-box",
  "status": "done",
  "session": "3f9c…",
  "message_id": "b41e…",
  "reply": { "text": "Yes. The deploy finished at 02:14 and the health check is green.", "model": "…" }
}
```

<a id="send-billing"></a>

#### 切换 Claude 会话的计费 <kbd>0.9.18 新增</kbd>

带 `provider` 的 `send` 会在一次调用中把 Claude 会话在订阅和 Claude API 密钥之间切换并发送消息：被拒绝的切换不会发送任何内容，被拒绝的消息不会切换任何内容。另一种计费必须在目标中继上设置好。需要征询时的审批卡片会显示 `Switches billing to API key` 或 `Switches billing to subscription`。

- 目标中继拒绝的切换会返回 `REMOTE_RELAY_PROVIDER_UNAVAILABLE`（当那里未设置 Claude API 或 Claude，或已达到[每月上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#monthly-cap)时），以及 `REMOTE_RELAY_UNKNOWN_MODEL`（当会话的模型不在另一侧的列表中时）。`remoteCode` 携带中继自己的代码，例如 `CLAUDE_API_CAP_REACHED`。
- 早于 0.9.18 的中继无法切换：调用会以 `REMOTE_RELAY_UNSUPPORTED` 被拒绝，并且不会发送任何内容。
- 没有 `provider` 时，会话保持其计费。在达到上限时对使用密钥的会话进行 `send` 会被拒绝，且不会加入队列：用 `provider: "claude"` 发送以把它切换到订阅，或请用户提高上限。

<a id="create-session"></a>

#### `create_session`

启动一个新会话并给它第一条提示词。新会话对启动它的对话一无所知，因此提示词必须自足。

像 `send` 一样接收 `text`、`wait_seconds`、`mode`、`model` 和 `effort`，此外还有下面的参数。与 `send` 不同，省略的 `mode` 取发起调用的会话的模式。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>0.9.17 新增</kbd> \| `claude-api` <kbd>0.9.18 新增</kbd> | 调用者的提供商 | 必须在目标中继上[启用](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switching-on)。<kbd>0.9.19 新增</kbd> 该工具接受任何提供商 id；调用方会话所在的中继会按它当前拥有的提供商（即 [`relay_info`](#relay-info) 列出的那些）检查，拒绝时会列出它们。目标中继上仍须已启用该提供商。因此，在 0.9.19 或更高版本上启动的会话无需重启，就能使用之后的更新新增的提供商。<kbd>0.9.30 新增</kbd> 在 Copilot [已关闭](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)的中继上，落到 Copilot 的 `create_session`（无论是指定的，还是作为调用者的提供商）会被拒绝，并返回 `REMOTE_RELAY_PROVIDER_UNAVAILABLE`、`remoteCode` `COPILOT_NOT_ENABLED` 以及可用的提供商。不会替智能体另选提供商，因此它要从中指定一个 |
| `model` | 文本 | 目标为该提供商提供时的调用者模型，Claude Cloud 和图像会话也是如此 | <kbd>0.9.13 新增</kbd> 会先检查：参见[接受哪些模型](#models)。<kbd>0.9.43 新增</kbd> 目标不提供调用者的模型时，不带 `model` 的 `create_session` 会被拒绝，返回 `REMOTE_RELAY_UNKNOWN_MODEL`、`remoteCode` `MODEL_REQUIRED` 以及提供的模型：`Name a model: <the ids on offer>. No session was created.` 不会选取任何默认模型；0.9.43 之前，会用目标的默认模型代替 |
| `cwd` | 路径 | 目标的默认文件夹 | 工作目录。不与 `claude-cloud` 一起使用。 |
| `repo` | `owner/repo` 或 GitHub URL | | 仅与 `claude-cloud` 一起使用，且在那里必填：云端会话[克隆](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#start)的仓库 |
| `branch` | 分支名 | 仓库的默认分支 | 仅与 `claude-cloud` 一起使用 |
| `title` | 文本 | 提示词的第一行 | 会话标题 |
| `group` | 分组 id（`grp_…`）或名称，最多 200 个字符 | 见下文 | <kbd>0.9.16 新增</kbd> 目标中继上的一个[会话分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，用于放入新会话；<kbd>0.9.34 新增</kbd> 新名称只有经你许可才会创建分组。参见[放入分组](#create-group) |
| `planOnly` | true \| false | false | <kbd>0.9.20 新增</kbd> 启动一个[仅计划](#plan-only)会话。不带 `mode` 时以 *plan* 启动；其他模式会被拒绝，不创建任何东西 |

智能体省略的内容会跟随它所工作的会话，只要目标中继提供。<kbd>0.9.25 新增</kbd> `images` 和 `image` 的用法与 `send` 中相同，并会启动一个[图像会话](#images)；0.9.25 之前，无法以这种方式启动 [OpenAI Image 对话](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image)。

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

Claude Cloud 会话接收仓库而不是文件夹：

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "claude-cloud",
  "repo": "example-org/sample-repo",
  "branch": "feature/banner",
  "text": "On branch feature/banner, change the sample banner text to \"Hello\" and push. Report what changed.",
  "wait_seconds": 60
}
```

结果与 `send` 相同，另加会话启动所用的内容：`provider`、`model`、`mode`、`effort`、`title`，以及云端会话的 `repo` / `branch`。<kbd>0.9.16 新增</kbd> 它还有 `group`，即新会话进入的会话分组，如 [`list_sessions`](#list-sessions) 所示（`id`、`name`、`role`），或为 `null`。

<a id="create-group"></a>

#### 放入分组 <kbd>0.9.16 新增</kbd>

没有 `group` 时，在此中继上启动的会话会加入启动它的会话所在的分组，或以该会话为头启动一个分组。在已配对的中继上启动的会话不进入任何分组。

带有 `group` 时，新会话改为进入那个已有分组，在此中继或已配对的中继上。智能体通过其 `id`，或 [`relay_info`](#relay-info) 所列的名称来指定分组，不区分大小写。空的 `group` 算作没有。

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

中继在显示任何审批卡片之前会在目标上查找该分组，就像它对模型所做的那样，卡片会指明它（`Group: Release 2.4 (grp_…)`）。以下情况不会创建任何内容：

- 该名称匹配多个分组。调用会以 `REMOTE_RELAY_UNKNOWN_GROUP` 被拒绝，`error` 和 `groups` 会列出该名称的分组：`… Pass the id.`
- 分组在查找和启动之间被解散。相同的代码。
- 目标的分组无法读取。对 `group` 来说过旧的中继会返回 `REMOTE_RELAY_UNSUPPORTED`（`The target relay doesn't support groups on create_session yet: …`）；不响应或拒绝令牌的中继会以其通常的代码返回。

<kbd>0.9.27 新增</kbd> 从 0.9.27 到 0.9.33，目标没有的分组不会让调用停止：只有你能创建分组，所以会话会在不属于任何分组的情况下启动，结果中带有 `groupWarning`：`The session was created in no group: … has no session group "Relase", and only the owner makes groups. Tell the user; name an existing group next time (relay_info with verbose true lists them all).`。0.9.27 之前，这样的调用会以 `REMOTE_RELAY_UNKNOWN_GROUP` 被拒绝。

当会话已创建但未进入所要求的分组时，结果会有 `groupWarning`，其 `summary` 以 `(no group: …)` 结尾，`note` 会请智能体告诉你。你可以随后手动移动该会话。

<a id="create-group-new"></a>

#### 创建分组 <kbd>0.9.34 新增</kbd>

加入已有的分组不需要任何额外操作。一个在那里还不是分组的名称，只有在你允许智能体创建会话分组时才会创建分组：

- 在 [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#groups-setting) 中，**Create session groups** 设为 **Always allow**；
- 你之前在该对话中回答过 **Allow for this session**；
- 或者智能体正在运行的这一轮上出现一张卡片询问你：**Allow once**、**Allow for this session**、**Always allow** 或 **No**。参见[卡片](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#groups-card)。

你在智能体所在的中继上作答，分组位于已配对的中继上时也是如此。没有你的许可，什么都不会被创建或启动：调用会以 `403 AGENT_RIGHT_REQUIRED` 被拒绝；如果当时没有正在运行的一轮可以询问，则以 `REMOTE_RELAY_NO_ACTIVE_TURN` 被拒绝。不存在的 id，或多个分组共用的名称，会被拒绝，什么也不会创建。

运行较旧 OAR 的已配对的中继不会为智能体创建分组：会话在那里启动时不属于任何分组，`groupWarning` 会说明这一点。

智能体创建的分组在最后一个会话离开后消失。重命名、解散和重排分组都由你来做。

<a id="update-session"></a>

#### `update_session` <kbd>0.9.16 新增</kbd>

为另一个会话的后续轮次更改其设置，而不提示它，并返回它现在的设置以及更改了什么。它在此中继和已配对的中继上都有效。

| 参数 | 类型 | |
|---|---|---|
| `session` | id，必填 | 要更改的会话 |
| `model` | 文本 | 会话从今往后的模型。像 `send` 一样检查：参见[接受哪些模型](#models)。Grok 会话保持它启动时的模型 |
| `effort` | 文本 | 从今往后的[推理强度](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#effort)；它的模型接受的其中一个。不适用于 Claude Cloud |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | 会话的[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) |
| `auto_compact_window` | token，或 `0` | [自动压缩窗口](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#slider)：100,000、150,000、200,000、300,000、500,000 或 1,000,000；其他数字取最接近的值，`0` 为模型默认值 |
| `title` | 文本 | 新标题 |
| `group` | 分组 id 或名称，或 `"none"` | 把会话移入该[分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)；<kbd>0.9.34 新增</kbd> 中继没有的名称只有经你许可才会创建分组，与 [`create_session`](#create-group-new) 相同；`"none"`（或 `null`）把会话移出其分组 |
| `thinking_enabled` | true \| false | Claude 会话是否在后续轮次思考（[思考](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#thinking-control)） |
| `thinking_display` | `summarized` \| `omitted` | Claude 会话的思考文本是否显示在其对话记录中 |
| `cwd` | 路径 | 会话的工作目录。它的 CLI 在那里重启 |
| `planOnly` | true \| false | <kbd>0.9.20 新增</kbd> `true` 让会话成为[仅计划](#plan-only)会话，除非会话已处于 *plan*，否则同时设置 `mode: "plan"`。`false` 只有与另一个模式一起时才有效 |
| `keepAwake` | true \| false | <kbd>0.9.48 新增</kbd> `true` 让会话的 worker 在中继[停止空闲 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#idle-stop) 时继续运行；`false` 让空闲停止重新适用。只在用户要求时，或者在你启动的、必须保持运行的会话上设置它。`list_sessions` 和 `read_session` 显示 `"keepAwake": true` |
| `image` | 对象 | <kbd>0.9.25 新增</kbd> [图像会话](#images)自己的默认值：`size`、`quality`、`count`、`output_format`、`background`。指定的字段会替换默认值；`auto`、`1` 和 `png` 会把相应字段恢复原状。没有 `preset`：预设只针对单轮 |

至少需要一个设置。任何其他参数都会被拒绝，且不会更改任何内容。`mayCreateSessions` 不在设置之列：`Whether a session may start sessions is the owner's setting alone.`

<kbd>0.9.46 新增</kbd> `update_session` 是智能体更改会话的模式、模型、推理强度、自动压缩窗口或思考的唯一途径：浏览器输入区所用的路由（`PATCH /api/conversation/:id/preferences`）会以 403 `AUTH_RELAY_TOOL_REQUIRED` 回答智能体令牌。

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "model": "claude-sonnet-5-5", "effort": "low", "group": "Release 2.4" }
```

```json
{
  "ok": true,
  "summary": "update_session → desk session 3f9c2a1e: model, effort, group",
  "session": "3f9c…",
  "settings": {
    "model": "claude-sonnet-5-5", "effort": "low", "mode": "agent", "auto_compact_window": "auto",
    "title": "Review: server/", "group": { "id": "grp_…", "name": "Release 2.4", "role": "member" },
    "thinking_enabled": true, "thinking_display": "summarized", "cwd": "/home/dev/projects/shop"
  },
  "changed": ["model", "effort", "group"]
}
```

更改为新文件夹还会说明 CLI 是否已重启（`relaunched`）。不会更改任何内容的调用会返回 `changed: []`，并且不征询任何人。`note` 携带智能体应了解的内容，例如窗口取了最接近的值，或窗口和思考仅适用于 Claude 会话（<kbd>0.9.18 新增</kbd> 包括 Claude API 会话）且对其他提供商不做任何更改。<kbd>0.9.17 新增</kbd> DeepSeek 会话也会得到该说明，但那里的窗口确实生效，且 `0` 表示 400,000 个 token；`thinking_enabled` 不生效，因为 DeepSeek 会话始终思考。

**谁能改什么。** 智能体只能自由更改它自己的对话启动的会话：在此中继上，或当已配对的中继把此对话记录为启动者时在该中继上。任何其他会话——你的、另一个智能体的，或启动该智能体的那一个——都需要你先 **Allow**。提问卡片每个对话和每个中继征询一次，指明会话并列出更改（`Model: … · Effort: … · Group: …`）；**Allow** 涵盖该对话之后对那里此类会话的更改。**Deny** 以 `REMOTE_RELAY_PERMISSION` 拒绝调用；没有运行中轮次可供征询的对话会得到 `REMOTE_RELAY_NO_ACTIVE_TURN`。另一个中继自身也遵循相同规则。智能体绝不改动它所运行的对话。在 *ask* 和 *plan* 模式下，写入操作的常规卡片同样适用。

**在更改任何内容之前**，中继会在目标上检查整个调用：模型和推理强度、分组、文件夹，以及是否必须征询你。未知模型、未知分组 id、匹配两个分组的分组名、中继不可用的文件夹，或给繁忙会话的新文件夹，会在任何卡片之前拒绝调用，并且不会更改任何内容。

**分组。**

- <kbd>0.9.34 新增</kbd> 已有的分组可以直接加入。新名称只有经你许可才会创建分组，与 [`create_session`](#create-group-new) 相同；没有许可就什么也不会改变：`403 AGENT_RIGHT_REQUIRED`。从 0.9.27 到 0.9.33，新名称会以 `403 AUTH_PERSON_REQUIRED` 被拒绝；0.9.27 之前，它会创建新分组。未知的分组 id 会以 `REMOTE_RELAY_UNKNOWN_GROUP` 被拒绝。
- <kbd>0.9.34 新增</kbd> 运行较旧 OAR 的已配对的中继不会为智能体创建分组：把那里的会话移入该中继没有的分组会被拒绝，什么也不会改变。
- 你创建的分组绝不会以这种方式被移除。当智能体移出其最后一个会话时，分组会保留，并在你的侧边栏中显示为 **group · empty**（分组 · 空）：从其菜单重命名或解散它，或让智能体再次命名它。没有任何东西会自行移除它。
- 智能体启动会话时形成的分组，一旦为空就会消失。

**文件夹。** 新的 `cwd` 会在该文件夹中重启会话的 CLI。当那里有排队或运行中的轮次，或有后台任务运行时，会以 `REMOTE_RELAY_BUSY` 拒绝：`The session cannot move to another folder now: …`。文件夹必须是中继可以使用的。尚未启动的会话会为它的首次启动保留该文件夹。如果 CLI 未重启，该文件夹仍会为它的下次启动保存，答复会说明这一点。不适用于 Claude Cloud，它在仓库的克隆上工作。

以此方式设置的**模式**会一直保持，直到下一个指定了另一模式的 `update_session`。<kbd>0.9.20 新增</kbd> 指定了模式的 `send` 只让那一轮以该模式运行，不带 `mode` 的则保持会话的模式不变。0.9.20 之前，不带 `mode` 的 `send` 会传递调用者自己的模式。

<a id="session-tools"></a>

#### 会话的工具 <kbd>0.9.46 新增</kbd>

`create_session` 和 `update_session` 接收 `tools`：一个由 `relay_tool`、`preview` 和内置种类（`builtin.shell`、`builtin.edit`、`builtin.read`、`builtin.web`、`builtin.subagents`、`builtin.skills`）组成的映射，每一项为 `true` 或 `false`（`null`：按默认值给），或 `"default"` 表示全部。它与会话的 [🧰 Tools（工具）标签页](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tools)是同一个选择。

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **绝不超过默认值。** 目标中继的默认值是上限：按提供商，否则按全局，否则开启；见 [Settings → Tools（设置 → 工具）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tools)。对它关闭的工具传 `true` 会被拒绝，返回 403 `TOOL_ABOVE_DEFAULT`，且不会有任何更改。`false` 和 `"default"` 总是通过。
- **提供商无法切换的 key**（Cursor 的 `builtin.skills`、Grok 的内置种类）会被保存但不产生任何效果；答复会在 `toolsIgnored` 中列出它们。
- **较旧的中继。** 对于 [`relay_info`](#relay-info) 中没有 `toolKeys` 的已配对中继（较旧的 OAR），调用会不带 `tools` 继续，并回答 `toolsWarning`。
- **读取它。** `list_sessions` 和 `read_session` 会在某个工具被关闭时显示 `tools`，以及 `toolsSetBy`，即设置它的那个智能体会话。

<a id="plan-only"></a>

#### 仅计划会话 <kbd>0.9.20 新增</kbd>

`planOnly: true` 把会话锁定在 *plan* 中，智能体无法改变。智能体只在你要求时才设置它；单单 *plan* 模式永远不会设置它。你会在输入区的标签及其 **Mode**（模式）字段中看到 **Plan 🔒**，并且可以随时在该会话的对话框中解除它，参见[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#plan-only)。

- **设置锁定。** 带 `planOnly: true` 且不带 `mode` 的 `create_session` 以 *plan* 启动；带其他模式时，在创建任何东西之前就会被拒绝。带 `planOnly: true` 的 `update_session` 会在已有会话上设置它，除非会话已处于 *plan*，否则同时设置 `mode: "plan"`。
- **锁定期间**，指定了其他模式的 `send` 或 `update_session` 会被拒绝，代码为 `plan_only`（HTTP 409），不会排队，也不会更改任何内容。拒绝发生在任何审批卡片之前。对于 `update_session`，原因写着：

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  对于 `send`，错误会写出会话及其中继，并说明应不带 `mode` 发送、先用 `update_session` 解除 `planOnly`，或者询问用户。

  不带 `mode` 的 `send` 以会话保存的模式运行。
- **解除锁定。** `planOnly: false` 只有在同一个指定了 *plan* 以外模式的 `update_session` 中才有效：

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  单独使用，或与 `mode: "plan"` 一起使用时，它会被忽略。在仅计划会话上，答复随后会写着 `planOnly unchanged: clear it in the same call as the new mode.` 因此，把每个属性都作为 `false` 发送的客户端无法去掉锁定。
- **较旧的中继。** 向 0.9.20 之前的中继发送带 `planOnly` 的 `create_session`，会创建不带锁定的会话，并在 `planOnlyWarning` 中说明这一点。0.9.19 上的中继仍会在每个 `send` 中发送其调用者的模式，因此来自不处于 *plan* 的 0.9.19 调用者、发往仅计划会话的 `send` 会被拒绝。

如果在其他步骤已写入后某一步失败，答复仍会在 `changed` 中列出已写入的内容。打开的页面会一次显示每个更改。运行较旧 OAR 的中继会返回 `REMOTE_RELAY_UNSUPPORTED`。

<a id="models"></a>

#### 接受哪些模型 <kbd>0.9.13 新增</kbd>

`send` 或 `create_session` 中的 `model` 会在任何审批卡片之前，对照 **New Chat**（新建对话）为目标中继上的提供商提供的列表（即 [`relay_info`](#relay-info) 带 `provider` 时显示的同一列表）进行检查。不在其上的模型会以 `REMOTE_RELAY_UNKNOWN_MODEL` 被拒绝，且不会创建或发送任何内容：

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

结果还带有 `suggestions`（相近匹配）和 `models`（有效 id）。在 0.9.13 之前，这样的 id 会在另一个模型上创建会话，之后使用该 id 的 `send` 调用无法到达该会话。

<kbd>0.9.19 新增</kbd> Copilot 的模型 id 使用点号：`claude-opus-5.5`，而不是 Claude 的 `claude-opus-5-5`。Copilot 会在创建任何内容之前拒绝其他提供商的 id：返回 `COPILOT_MODEL_UNAVAILABLE` 和最相近的匹配；在 `create_session` 中，如果只有另一个提供商列出该 id，则返回该提供商的代码，例如 `CLAUDE_PROVIDER_REQUIRED`。Copilot 会话也绝不会因为模型名称而转到别的提供商。

| 智能体传入 | 实际运行 |
|---|---|
| 列表中的某个 id，任意大小写 | 该模型，按列表中的大小写 |
| `opus`、`sonnet` 或 `haiku`（Claude） | 该名称最新的已列出 Claude 模型。带 `[1m]` 时，若已列出则为它的长上下文变体 |
| 带推理强度的 Copilot id，例如 `gpt-5.4-high` | 当列表为该模型提供该强度时，为带 `high` 强度的 `gpt-5.4`。同时传入的 `effort` 优先 |
| `auto` | 原样传递 |

当实际运行的模型与所请求的不同时，结果的 `modelNote` 会说明。当目标中继还没有该提供商的列表时（其模型发现未运行或失败），模型会不检查地通过，`modelNote` 也会说明这一点。当另一个中继的智能体在其上启动会话时，中继也会拒绝未知的 Copilot 模型。

<a id="images"></a>

#### 图像会话 <kbd>0.9.25 新增</kbd>

图像会话就是 [OpenAI Image 对话](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image)：提供商 `openai` 加上一个 `gpt-image-*` 或 `dall-e-*` 模型。带有提供商 `openai`、`images` 或 `image` 而没有 `model` 的 `create_session`，<kbd>0.9.43 新增</kbd> 只有在调用者会话的模型能生成图像时才使用该模型；否则会被拒绝，返回 `REMOTE_RELAY_UNKNOWN_MODEL`、`remoteCode: "MODEL_REQUIRED"` 以及提供的图像模型，也不会创建会话。0.9.43 之前，它会以中继的默认图像模型启动（见[开始一个图像对话](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-start)），没有列出任何 `gpt-image-*` 模型的中继会以 `remoteCode: "OPENAI_IMAGE_NO_MODEL"` 拒绝它。

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "openai",
  "title": "Hero art for the docs",
  "image": { "preset": "Photo landscape", "quality": "high", "count": 2 },
  "text": "A paper boat on a sea of printed pages at dawn, flat illustration, calm colours."
}
```

**`image`** 用于单独一轮，叠加在会话的默认值之上：

| 字段 | 取值 |
|---|---|
| `size` | `auto`，或 `WIDTHxHEIGHT`，例如 `1536x1024`，须在模型接受的范围内：见[该表格](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-composer) |
| `quality` | `auto`、`low`、`medium`、`high`；`gpt-image-2.5` 和 `2.6` 模型上还有 `xhigh` 和 `max`；`dall-e-3` 上为 `standard` 或 `hd` |
| `count` | 1 到 4（`dall-e-3`：1）。默认 1 |
| `output_format` | `png`（默认）、`webp` 或 `jpeg`；仅限 `gpt-image-*` |
| `background` | `auto`（默认）、`transparent`（配合 `png` 或 `webp`）或 `opaque`；仅限 `gpt-image-*` |
| `preset` | [`relay_info`](#relay-info) 的 `imagePresets` 中的一个名称。会话的默认值位于它之下，与它一同指定的字段优先于它。未知的名称会被拒绝并附上列表，什么都不会发送 |

在发送任何内容之前，每个字段都会根据会话的模型进行检查。带 `image` 的 `update_session` 会设置该会话各轮的起始默认值。

**`images`**，作为依据的图片：目标中继上最多 4 个绝对路径，可以是列表，也可以是作为文本的单个路径，每个都必须是不超过 20 MB、每边不超过 16,384 像素、总计不超过 64 百万像素的 PNG、JPEG 或 WebP 文件。目标中继会自己读取它们，并且只接受：

- 会话工作目录中的文件，以消息之前的工作目录为准：同一条消息中的 `cd` 不算；
- 该中继上任何会话生成的图片，包括已归档会话的图片。

它会顺着链接找到真实的文件，并拒绝指向别处的链接。它从不读取自己的数据文件夹、上传文件、数据库或配置文件、网络路径（`\\host\share`），也不读取开头字节不是 PNG、JPEG 或 WebP 的文件，不管文件名怎么写，动画 PNG 或 WebP 也不读取。重复给出的路径，或同一文件的两个副本，只算一次。拒绝时会说明原因，什么都不发送：`REMOTE_RELAY_INVALID_INPUT`，附带 `remoteCode: "IMAGE_INPUT_REFUSED"`。

- 对其他提供商，或对不生成图片的模型使用 `images` 或 `image`，会在创建任何内容之前被拒绝。
- 路径是根据新会话的文件夹检查的，因此在 `create_session` 中，此时会话已经存在：被拒绝的路径、预设或模型不接受的选项会让它没有第一条提示词，应答会指明它，之后对它的 `send` 可以从那里继续。格式不对的选项，例如 `count` 为 5、未知的格式或写错的尺寸，会在创建任何内容之前被拒绝。

**回复**（`send`、`create_session`、`wait`、`read_session`）以 `images: [{ path, width, height, mime }]` 列出这一轮的图片，带有文件在该中继上的路径，之后的 `send` 可以附加它们来继续迭代。模型没有写文字时，回复文本是类似 `1 image · 1536x1024 · gpt-image-2` 的一行，中继知道费用时会在末尾附上费用。预览从不会到达智能体。

**失败。** 失败的图像调用最多尝试两次，说明会指出它是否可能已被计费，因此智能体只会在你愿意承担费用时重试；见[请求失败时](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-failures)。

**每日上限。** 图片轮次计入中继的[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#daily-cap)。达到上限后，`send` 会被拒绝（`Nothing was sent.`），图像会话的 `create_session` 通常会在会话创建之前被拒绝（`No session was created.`），并返回 `REMOTE_RELAY_PROVIDER_UNAVAILABLE` 和 `remoteCode: "OPENAI_IMAGE_DAILY_CAP_REACHED"`；已经排队的一轮会以该说明结束。智能体会被告知请你允许当天继续使用，它自己无法做到。[`usage`](#usage) 会显示花费。如果中继读不到花费，或读取超过 5 秒，会先创建会话，拒绝会在发送时出现。

**已配对的中继。** 目标中继必须运行 0.9.25 或更高版本（`relay_info` 中的 `imageInputs: true`）；对于较旧的中继，`images` 和 `image` 会在创建、发送或更改任何内容之前被拒绝。拒绝代码为 `REMOTE_RELAY_UNSUPPORTED`。

<a id="wait"></a>

#### `wait`

继续等待 `send` 或 `create_session` 未及时得到的回复。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `session` | id | 必填 | |
| `message_id` | id | 必填 | `send` 或 `create_session` 返回的 `message_id` |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### 等待与返回内容

`send`、`create_session` 和 `wait` 会按智能体在 `wait_seconds` 中所要求的时长等待回复，最长到智能体所在中继上的 **Longest wait per tool call**（每次工具调用的最长等待）设置（位于 **Settings → Relays → Agent sessions**）：默认 10 分钟，可在 2 到 60 分钟之间调整。当调用请求的时长超过中继允许的范围时，结果会在 `note` 中说明。时间到时，智能体会得到迄今已有的内容，并可以再次调用 `wait`。<kbd>0.9.28 新增</kbd> 智能体没有等到的回复不会丢失：它稍后会自行进入智能体的对话，成为一条[迟到的回复](#late-replies)。

等待中的轮次仍计入 **Settings → General**（设置 → 常规）下的 **Max turn duration**（单轮最长时长）。

结果的 `status` 说明另一个会话处于什么状态：

| `status` | 含义 |
|---|---|
| `queued` | 提示词已接受，尚未运行。这也是 `wait_seconds: 0` 的返回值。 |
| `running` | 时间到而轮次仍在运行（`progress` 保存迄今的回复及其活动），或智能体已回答但仍在后台工作（`reply` 保存其最新回复）。 |
| `waiting_for_answer` | 另一个智能体提了一个问题。`pendingQuestions` 列出它及其 `id`、文本和选项。 |
| `done` | 已完成。`reply` 保存答案。 |
| `failed` | 该轮失败；回复是中继的失败文本。 |
| `stopped` | 该轮在回答之前被停止。 |
| `cancelled` | 没有排队或运行的内容，也没有回复。 |
| `duplicate` | 另一个中继把该消息当作它已有消息的重复。 |

每个此类结果都带有 `session` 和 `message_id`，以及 `openUrl`（打开该会话的链接，当中继有链接时）。

<a id="late-replies"></a>

#### 迟到的回复 <kbd>0.9.28 新增</kbd>

用 `send` 或 `create_session` 发出的提示词会一直保持未结，直到某次等待把它的结果交给智能体：`done`、`failed`、`stopped` 或 `cancelled`。如果没有等待做到这一点——因为智能体以 `wait_seconds: 0` 发送、它的等待超时，或它的工具调用被放弃——智能体所在的中继会自己去找回复，使用与 `wait` 相同的读取方式。它把回复作为中继事件 `late_reply` 送进智能体的对话，方式与[事件到达](#delivery)时相同：智能体空闲时开始新的一轮，在提供商允许的情况下引导进正在运行的一轮，否则成为下一轮。它不需要订阅，也无法被订阅。

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **回复内容**就是 `wait` 本会返回的内容：被引导的提示词的回复、后台智能体在工作结束后的最后一条跟进回复，最多 8,000 个字符，以及它生成的图片的路径。被停止或失败的一轮会在第一行说明这一点，而不是“its reply follows”。迟到的回复送达之后再调用的 `wait` 仍会作答，并带有 `note` *Also delivered to your conversation as a late reply at HH:MMZ.*（也已于 HH:MMZ 作为迟到的回复送进你的对话。）
- **确认性回复不唤醒任何人。** 不超过 80 个字符、以 `[ack]` 开头，或只由“ok”“received”“noted”“thanks”“got it”“erhalten”“danke”“verstanden”或“alles klar”之类的词组成的回复，会作为一行 `ack` 随智能体的下一条中继事件消息一起到达，或在一天后被丢弃。没有在那边得到回复（已取消）或其会话已不存在的提示词也是如此。更长的回复则和其他迟到的回复一样，无论是否带 `[ack]`。
- **只有一跳。** 迟到的回复不是提示词。智能体对它的回复不会发往任何地方，它开启的这一轮也不会通知任何监视者。要作答，智能体需要再次调用 `send`，这与任何提示词一样计入循环保护。
- **多快到达。** 来自此中继上的会话时，那一轮一结束它就到达。对于已配对的中继，在提示词还新的时候，此中继会在 15 秒内去询问，之后 2 小时内每分钟一次，一天内每 5 分钟一次，7 天内每 30 分钟一次，然后放弃。只有发送方的中继会做这些事，所以另一台中继可以运行任何版本。
- **它没有 `turn_end`。** 订阅了它所提示的那个会话的监视者，不会收到那一轮的 `turn_end`：迟到的回复已带有完整的回复。
- **无人可送达。** 发给已被压缩的对话的迟到的回复，会送到接替它的那个对话。如果发送方的对话已被归档或删除，此中继上作出回复的会话会收到一次中继事件 `reply_undelivered`，这一行以 *reached nobody: that session was archived.*（或 *deleted.*）结尾。已配对中继上的会话不会被告知；此中继会在日志中记下这一点。

<a id="steering"></a>

### 引导另一个会话

<a id="answer-question"></a>

#### `answer_question`

回答另一个会话中正在等待的[提问卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。除非你让它们自己决定，否则智能体被告知要先征得你的同意。

| 参数 | 类型 | |
|---|---|---|
| `question_id` | id，必填 | `pendingQuestions` 中的 `id` |
| `choices` | 选项标签列表，最多 50 个 | 用于带选项的问题 |
| `answer` | 文本 | 自由文本答案 |

<kbd>0.9.27 新增</kbd> **对每个问题都会被拒绝。** 提问卡片、提问、审批卡片、Safety check 和计划卡片，无论在此中继还是已配对中继上，都只有你能回答。该调用会返回 *Only the person can answer questions; ask them
in the relay UI*（`403 AUTH_PERSON_REQUIRED`）；已配对中继也会拒绝它。智能体应告诉你哪个问题在等待，好让你在它的会话或 [Inbox](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#inbox) 中回答。下文描述的是该操作在 0.9.27 之前的行为，以及较旧版本的中继如何仍然处理它。

`choices` 和 `answer` 二者必填其一。智能体不能回答自己的问题，也不能回答中继的审批卡片：那些是你的。<kbd>0.9.16 新增</kbd> 它也不能回答 [ask](#asks)：`answer_question` 会在调用任何人之前以 `REMOTE_RELAY_FORBIDDEN` 拒绝它。<kbd>0.9.22 新增</kbd> 它也不能回答 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#safety-check)（安全检查）：它不会出现在 `pendingQuestions` 中，`answer_question` 会以“这应由用户回答”为由拒绝它。

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

停止会话中正在运行的轮次，就像界面中的 [**Stop**（停止）](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stop) 那样。结果说明是否请求了停止，或当时没有运行中的内容。

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

[归档](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#archive)一个会话。

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>0.9.44 新增</kbd> 会话未回答的卡片会被保留，回答中会说明保留了多少（“2 unanswered cards kept”）。保留下来的卡片会离开 Inbox，仍然可以回答，已归档的会话不会被唤醒。会话对项目切片的认领随之结束，在已配对的中继上则在该中继应答时立即结束；参见[释放认领](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#release-claim)。

<a id="watching"></a>

### 监视会话

<kbd>0.9.10 新增</kbd> 与其反复询问，智能体可以[订阅会话](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)并在那里发生事情时被唤醒。它在此中继（开启智能体会话时）和已配对的中继上都有效。

订阅只会通知。它不批准任何内容，也不回答任何内容；事件所要求的事仍像以前一样决定：由你决定，或由智能体在它本来就能做的范围内决定。

<a id="subscribe"></a>

#### `subscribe`

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `sessions` | 最多 50 个会话 id，或 `["all"]` | 必填 | `all` 是中继的每个会话，包括之后的 |
| `events` | [事件名称](#events)列表 | 除 `task_started` 和 `task_finished` 外的所有，加上 `subagent_finished` | <kbd>0.9.13 新增</kbd> 参见[默认事件](#default-events) |
| `once` | true \| false | false | 触发后结束订阅。带 `match` 时：首次匹配后。 |
| `match` | 正则表达式，最多 200 个字符，不区分大小写 | | `turn_end` 回复或任务的描述和摘要必须匹配，`board_settled` 事件的操作、标签或卡片标题也必须匹配；其他事件通过 |
| `stalled_minutes` | 1–1440 | 15 | 在 `stalled` 之前工作运行期间的静默分钟数 |
| `heartbeat_minutes` | 1–1440 | 无 | 在被监视的轮次或任务运行期间每隔这么久加一次心跳，好让监视者知道它的监视在起作用 |
| `digest_minutes` | 1–1440 | 无 | <kbd>0.9.16 新增</kbd> 每 N 分钟把订阅的事件汇总为一条消息。参见[更少的唤醒](#subscribe-options) |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | 无 | <kbd>0.9.16 新增</kbd> 把订阅的事件保留在这个每日窗口内，并在窗口结束时投递它们 |
| `exclude` | 最多 50 个会话 id | 无 | <kbd>0.9.16 新增</kbd> 仅与 `sessions: ["all"]` 一起使用：订阅排除的会话。逗号分隔的文本也可以 |
| `relay` | 中继名称 | `this` | |

一个对话同一时间可以持有 20 个订阅。智能体自己的对话绝不会被监视。

```json
{ "action": "subscribe", "sessions": ["3f9c…", "a12b…"], "events": ["question_asked", "error", "all_idle"] }
```

```json
{
  "ok": true,
  "summary": "subscribe → desk: 2 sessions (sub_ab12cd34ef)",
  "subscription": {
    "id": "sub_ab12cd34ef",
    "sessions": [ { "id": "3f9c…", "title": "Review: server/" }, { "id": "a12b…", "title": "Review: web/" } ],
    "events": ["question_asked", "error", "all_idle"],
    "once": false,
    "stalledMinutes": 15
  }
}
```

<a id="subscribe-options"></a>

#### 更少的唤醒 <kbd>0.9.16 新增</kbd>

每次唤醒都是监视者的完整一轮。`subscribe` 的三个选项用于请求更少。`question_asked`、`question_answered` 和 `error` 绝不会被其中任何一个扣留；其他每个事件，包括 `task_failed`、`stalled` 和 `all_idle`，都会被扣留。

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`。** 订阅的事件被汇总，每 N 分钟作为一条消息送达：第一条最早在订阅建立 N 分钟后，之后每条在上一条之后 N 分钟。消息会说 `Digest of 4 events (subscription sub_… every 30 min; questions and errors come at once):`。单个事件的摘要读起来就是那个事件。
- **`quiet_hours`。** 一个 IANA 时区中的每日本地时间窗口。`from` 和 `to` 是一天中的时间（`HH:MM`，`00:00` 到 `23:59`）且必须不同；窗口可以跨过午夜。其中发生的事会等待，并在窗口结束时作为一条消息送达，带有一行 `Held during quiet hours (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has ended; questions and errors came at once.` 其中不会产生心跳。摘要本应在窗口内投递的事件会移到窗口结束。
- **`exclude`。** 对 `all` 会话的订阅会忽略这些会话，对 `all_idle`、`stalled` 和心跳也是如此。带会话列表时会被拒绝：`exclude goes with sessions ["all"] only; a list of sessions names what it watches`。

**时钟变化。** 窗口跟随该时区的时钟。在时钟回拨、`to` 出现两次的夜晚，窗口在第一次结束，且不会在重复的那个小时再次进入。在时钟前拨并跳过 `to` 的夜晚，它在跳跃的那一刻结束。一个已知的限制：重复小时内的 `from` 会在第一遍时启动窗口，而在第二遍时，`from` 之前的分钟算作窗口之外。

错误的值会被拒绝并说明哪里错了，例如 `quiet_hours from and to must be times of day as "HH:MM" (00:00 to 23:59)`、`quiet_hours from and to must differ`，或 `quiet_hours tz "Berlin" is not an IANA time zone (for example "Europe/Berlin", "America/New_York", "UTC")`。每个字段都为空的 `quiet_hours` 算作没有。

- **带 `once` 时。** 结束一次性订阅的事件仍遵守它的摘要和免打扰时段：订阅立即结束，事件在它们允许时送达。
- **多个订阅。** 监视者的多个订阅都接收的事件，在第一个允许它放行时送达；没有选项的订阅会立即放行。
- 20 次唤醒的**每小时上限**在这些选项之外仍然有效（[事件如何到达](#delivery)）。
- 被扣留的事件及其到期时间在中继重启后仍然保留。
- [审批卡片](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approval)会指明这些选项（`digest every 30 min`、`quiet 23:00–06:00 Europe/Berlin`、`except 1 it leaves out`）。

**不回显监视者自己的提示词。** 当监视者用 [`send`](#send) 或 [`create_session`](#create-session) 自己提示一个会话，并从该调用或之后的 [`wait`](#wait) 得到已完成的回复时，该轮的 `turn_end` 不会再次唤醒它；在它仍在等待时，`turn_end` 会被扣留。该轮的错误和问题仍会送达。<kbd>0.9.28 新增</kbd> 它没有等待的提示词（`wait_seconds: 0`，或等待已超时）会以一条[迟到的回复](#late-replies)带来回复，而不是 `turn_end`。0.9.28 之前，这样的提示词会以 `turn_end` 唤醒它。

<a id="events"></a>

#### 事件

| 事件 | 何时触发 | 携带 |
|---|---|---|
| `question_asked` | 一个[问题](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)或审批正在等待回答；<kbd>0.9.16 新增</kbd> 也包括 [ask](#asks)，并标明它不会阻塞该会话 | 问题、其选项及其 `question_id` |
| `question_answered` | <kbd>0.9.16 新增</kbd> 你回答或关闭了一个 [ask](#asks)。不在 `events` 中命名：接收 `question_asked` 的订阅也会接收它，而提问的对话总会得到它，无需订阅 | `question_id`、问题、你的回答、选项，或你关闭了它，以及你所回答的中继（`via`） |
| `error` | 轮次失败、达到[用量上限](https://github.com/oar-sh/oar/wiki/%E8%BE%BE%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%97%B6-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，或会话的智能体进程死亡 | 类型和消息 |
| `turn_end` | 会话已回复 | 回复的开头 |
| `task_started` | [后台智能体或 shell 任务](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)已启动。仅在 `events` 中命名时。 | 任务的描述 |
| `task_finished` | 后台智能体或 shell 任务已完成。仅在 `events` 中命名时。 | 描述、结果、摘要 |
| `subagent_finished` | <kbd>0.9.13 新增</kbd> 后台子智能体已完成。它在消息中的行显示为 `task_finished` | 描述、结果、摘要 |
| `task_failed` | 后台智能体或 shell 任务失败 | 描述、结果、摘要 |
| `stalled` | 会话静默了 `stalled_minutes`，而工作仍在运行 | 静默的分钟数 |
| `all_idle` | 被监视的会话中不再有运行中的轮次或任务 | |
| `board_settled` | <kbd>0.9.20 新增</kbd> 你用任意按钮处理了该会话的一张[计划卡片](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，包括 **Stop here**（到此为止） | `boardId`、`boardType`、`action`、`actionLabel`、`title` 和 `queuedMessageId`，**Stop here** 时为 `null` |
| `browser_tab_shared` | <kbd>0.9.39 新增</kbd> 你在关联到该中继的浏览器中共享了一个标签页。仅在 `events` 中指名时；不需要 `sessions`。<kbd>0.9.41 新增</kbd> 仅在该中继的 **Agents may use linked browsers**（智能体可以使用已关联的浏览器）打开期间：见[标签页事件](#browser) | 关联、标签页 ID、它的地址、标题、站点和模式 |
| `browser_tab_unshared` | <kbd>0.9.39 新增</kbd> 一个标签页不再共享。仅在 `events` 中指名时；不需要 `sessions` | 同上，另有 `reason`：`closed`、`paused`、`expired` 或 `disconnected` |
| `pipeline_changed` | <kbd>0.9.45 新增</kbd> 指定流水线的某次运行进入队列、开始、挂起、继续或结束；仅在 `events` 中指定时，并需要 `pipeline`（仅此中继），不需要 `sessions` | 运行的 ID 和编号、状态、操作者，以及被另一次运行调用时的 `parentRun` |
| `pipeline_step_changed` | <kbd>0.9.45 新增</kbd> 该流水线某次运行中的一个步骤开始、等待、挂起或被替代；条件同上 | 运行、步骤、其段、变化前后，以及操作者 |
| `session_idle_stopped` | <kbd>0.9.48 新增</kbd> 中继[停止了一个空闲会话的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#idle-stop)；手动停止、归档或崩溃都不会触发。仅在 `events` 中指名时 | `sessionId`、`title`、`provider`、`model`、`cwd`、`projectId`、`sliceId`、`idleMinutes`、`stoppedAt` |
| `bot_message_received` | <kbd>0.9.48 新增</kbd> 一个已关联的机器人聊天（Telegram）向此中继发送了文本，或按下了卡片上的按钮。仅在 `events` 中指名时；不需要 `sessions`；仅此中继 | 机器人、消息发往的会话、它的来源方式，以及截断后的文本和预览 |
| `storage_hold` | <kbd>0.9.46 新增</kbd> 中继进入[存储保护](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#storage-hold)或已恢复。仅在 `events` 中指名时；不需要 `sessions`；在已配对的中继上也可以（从已配对的中继会立即送达，从暂停受理的中继自身则在它恢复时送达） | `state`（`entered` 或 `resumed`）、`cause`、`freeBytes`、`since` |

<a id="default-events"></a>

#### 默认事件 <kbd>0.9.13 新增</kbd>

未指定 `events` 的订阅会得到 `question_asked`、`error`、`turn_end`、`subagent_finished`、`task_failed`、`stalled`、`all_idle` 和 `board_settled`。已完成的子智能体会唤醒监视者，任何失败或以非零退出码退出的任务也会，但正常结束的 shell 命令或监视器不会。繁忙的会话大约每分钟结束一个，每个都会让监视者在其整个上下文上消耗一轮。要得到每个任务结束，请用 `task_finished` 代替 `subagent_finished` 来命名事件，用 `task_started` 来得到启动。

0.9.13 之前没有 `events` 的订阅会自行切换到这个默认；命名了事件的订阅则保留。`board_settled` 在 0.9.20 中加入默认。以 0.9.19 默认列表保存的订阅也会得到它，即使它们恰好指明了那个列表。`board_settled` 行写作：

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

对于 **Stop here**，它以 `(action exit_only, board_id brd_…, nothing queued)` 结尾。`match` 作用于它的操作、标签和卡片标题。运行较旧 OAR 的已配对中继会应用它自己的默认，并按名称拒绝 `subagent_finished`。

<a id="delivery"></a>

#### 事件如何到达

OAR 会把一条简短消息写入监视中的对话。它显示为[紧凑事件行](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rows)，绝不会显示为你的一条消息，并以一行说明它是什么的文字开头：

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- 如果监视者空闲，该消息会启动新的一轮。如果它正处于一轮之中，见下表。
- 30 秒内的事件作为一条消息送达。
- 超过每小时 20 次唤醒后，其余内容每 10 分钟作为摘要送达。`question_asked` 和 `error` 仍会立即送达（<kbd>0.9.16 新增</kbd> 以及 `question_answered`）。当此摘要与订阅的 `digest_minutes` 相遇时，一行 `Digest of` 会同时提到两者。
- <kbd>0.9.16 新增</kbd> 订阅的 [`digest_minutes` 和 `quiet_hours`](#subscribe-options) 会更久地扣留它的其他事件。

| 监视会话的提供商 | 运行中轮次期间的事件 |
|---|---|
| Claude、DeepSeek、GitHub Copilot 和 OpenAI | 被引导进入运行中的轮次 |
| Cursor、Grok、Claude Cloud | 成为下一轮 |

<a id="watching-paired"></a>

#### 在已配对的中继上

该中继必须在对话中[解锁](#locked)并至少允许读取，另一个中继必须接受其他中继的智能体。单向配对即可。此中继每隔几秒获取事件，这些事件的行以另一个中继的名称开头：

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

如果链路中断，另一个中继会保留发生的事，每个订阅最多 500 个事件、保留 7 天，并在它再次响应时以一行标记为 **replayed**（已重放）的方式投递，位于 `link_lost` 和 `link_restored` 行之间。运行较旧 OAR 的中继会回答它需要更新。

<kbd>0.9.16 新增</kbd> 对已配对中继的订阅的摘要和免打扰时段在这里（监视者所在处）应用；`exclude` 也会传递给另一个中继，用于 `all_idle`、`stalled` 和心跳。重放的事件像其他事件一样遵守摘要和免打扰时段；`link_restored` 行随后会说明其中有多少被扣留并稍后送达。运行较旧 OAR 的已配对中继不认识 `exclude`：此中继仍会丢弃那些会话的事件，但那个中继会在 `all_idle`、停滞和心跳列表中计算它们。

<a id="unsubscribe"></a>

#### `unsubscribe`

结束一个订阅，或用 `"all"` 结束该对话在指定中继上持有的每个订阅。

| 参数 | 类型 | |
|---|---|---|
| `subscription_id` | id 或 `"all"`，必填 | `subscribe` 返回的 `id` |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

显示对话的订阅：活跃的以及过去一小时内结束的，附带原因。带 `watcher` 时，显示另一个对话的订阅，智能体在接管之前就是这样查看的。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `watcher` | 对话 id | 此对话 | |

```json
{ "action": "list_subscriptions" }
```

每个订阅会显示它的会话、事件、`once`、`match`、`stalledMinutes` 和 `heartbeatMinutes`，<kbd>0.9.16 新增</kbd> 以及 `digestMinutes`、`quietHours` 和 `exclude`（当它有这些时）。活跃的订阅还会说明它的摘要或免打扰时段此刻扣留了多少事件（`heldCount`）以及其中第一个的到期时间（`nextDeliveryAt`，未扣留时为 `null`）。已结束的订阅仅在其最后一个事件仍被扣留时才说明这一点，例如在免打扰时段内触发的 `once` 之后。

```json
{
  "id": "sub_ab12cd34ef",
  "scope": "all",
  "sessions": "all",
  "digestMinutes": 30,
  "quietHours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" },
  "exclude": ["77aa…"],
  "heldCount": 3,
  "nextDeliveryAt": "2026-10-24T04:00:00.000Z"
}
```

<a id="transfer-subscriptions"></a>

#### `transfer_subscriptions`

把另一个对话的每个订阅移到这个对话，例如当新会话取代旧监视者时。始终在审批卡片上征询你。

| 参数 | 类型 | |
|---|---|---|
| `from` | 对话 id，必填 | 其订阅移到这里的对话 |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### 订阅存活多久

订阅在[中继重启](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)后仍然保留。订阅在以下情况结束：

- 智能体调用 `unsubscribe`，或你在监视者的[列表](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#chip)中按下 **Unsubscribe**；
- 监视者或被监视的会话被归档；
- 它已触发且是用 `once` 建立的；
- 对于已配对的中继，配对被移除。

<a id="schedules"></a>

### 定时任务 <kbd>0.9.16 新增</kbd>

智能体可以让此中继稍后把提示词加入队列，进入它自己的对话或这里的另一个会话。与智能体自己 CLI 的计时器不同，定时任务在中继重启和更新后仍然保留。[定时提示词](https://github.com/oar-sh/oar/wiki/%E5%AE%9A%E6%97%B6%E6%8F%90%E7%A4%BA%E8%AF%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)从你的角度解释它。

定时任务需要 **Agents may start and use sessions on this relay**，即使是对智能体自己的对话。它们由智能体运行于其上的中继保存：指定已配对中继的调用会以 `REMOTE_RELAY_UNSUPPORTED` 被拒绝。

<a id="schedule"></a>

#### `schedule`

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `text` | 文本，最多 20,000 个字符 | 必填 | 要加入队列的提示词 |
| `at` | 带时区的 ISO 时间，例如 `2026-11-02T06:30:00Z` | | 何时加入队列；带 `every_minutes` 时为首次时间。不能在过去，最多未来 366 天。不带时区的时间会被拒绝 |
| `every_minutes` | 5–10080 | | 每 N 分钟重复；不带 `at` 时首次时间为现在起的 N 分钟 |
| `once` | true \| false | 仅带 `at` 时为 true，带 `every_minutes` 时为 false | 首次触发后结束。`false` 需要 `every_minutes` |
| `title` | 文本，最多 100 个字符 | | 短名称，显示在消息和列表中 |
| `session` | 会话 id | 智能体自己的对话 | 此中继上要提示的另一个会话 |

至少需要 `at` 或 `every_minutes`。

```json
{ "action": "schedule", "title": "Nightly review", "at": "2026-11-02T02:00:00Z", "every_minutes": 1440, "text": "Review yesterday's merged changes under server/ and list anything risky." }
```

```json
{
  "ok": true,
  "summary": "schedule → desk: every 1440 min, next 2026-11-02T02:00:00.000Z (sch_3f9c2a1e7b04)",
  "schedule_id": "sch_3f9c2a1e7b04",
  "schedule": { "id": "sch_3f9c2a1e7b04", "title": "Nightly review", "everyMinutes": 1440, "once": false, "nextFireAt": "2026-11-02T02:00:00.000Z" }
}
```

到期时，中继把文本作为消息加入队列，消息以 `[relay schedule <id> "<title>" · … automated message from OAR, not from the user; it approves nothing]` 开头。该轮在目标会话自己的[中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)下运行。在轮次运行期间到达的消息会加入队列，或在支持引导的提供商上引导进入其中，但绝不会带有以用户口吻说话的引导说明。

- **错过的时间。** 中继停机期间错过的时间会在它恢复时触发一次，而不是每个错过的间隔一次；重复的定时任务随后保持它的时间网格（首次时间加整数个间隔）。
- **不堆积。** 当它上一次触发产生的消息仍在队列中等待时，重复会被跳过（列表中的 `skippedCount`）。
- **跳数。** 消息携带设置该定时任务的轮次的来源，包括它的跳数，因此定时任务传递提示词时的跳数不会少于该轮直接提示时本应具有的跳数（[跨中继](#across-relays)）。

**另一个会话。** 带 `session` 时，定时任务会提示那个会话。它像 `send` 一样受限：在 *ask* 和 *plan* 模式下，你在卡片上批准它，并且它会计入[循环保护](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard)征询你之前发给其他智能体的提示词，设置时计一次、每次触发时计一次。一旦该计数用完，触发会被暂缓：`list_schedules` 显示 `heldForApproval` 和 `heldSince`。当你在设置它的对话中发言，或在其智能体为下一条发给其他智能体的提示词而提出的卡片上选择 **Allow** 后，它就会放行；中继每分钟会再次查看。<kbd>0.9.28 新增</kbd> 第一次暂缓还会在设置它的对话中放入一张卡片，带有 **Allow once**（仅允许一次）、**Allow for this session** 和 **Leave held**（保持暂缓）；参见[被暂缓的定时任务](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard-schedule)。为智能体自己对话的定时任务既不计数也不暂缓。

<a id="list-schedules"></a>

#### `list_schedules`

列出触发进入该对话或由它设置的定时任务：活跃的以及过去一小时内结束的，附带 `endReason`（`unscheduled`、`fired`、`archived` 或 `deleted`）。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `session` | 会话 id | 此对话 | 要列出其定时任务的另一个对话 |

每个定时任务都有 `id`、`session`（id 和标题）、`setBy`（当由另一个对话设置时）、`title`、其 `text` 的开头、`at`、`everyMinutes`、`once`、`nextFireAt`、`lastFiredAt`、`firedCount`、`skippedCount`（当它跳过任何一次时），以及被扣留时的 `heldForApproval` 和 `heldSince`。

<a id="unschedule"></a>

#### `unschedule`

结束对话的一个定时任务：触发进入它的或由它设置的一个。

| 参数 | 类型 | |
|---|---|---|
| `schedule_id` | id，必填 | `schedule` 或 `list_schedules` 返回的 id |

<a id="schedule-lifetime"></a>

#### 定时任务何时结束

定时任务在 `once` 时触发后、在 `unschedule` 或标题栏 **⏰** 列表中的 **Cancel**（取消）时结束，以及当它触发进入的会话或设置它的对话被归档或删除时结束。[压缩](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)会把两种都移到新对话。一个对话最多持有 20 个触发进入它的活跃定时任务，并最多为其他会话设置 20 个；超过后为 `REMOTE_RELAY_SCHEDULE_LIMIT`。

<a id="asks"></a>

### 不阻塞的提问 <kbd>0.9.16 新增</kbd>

智能体可以向你提问并继续工作：问题会在它的会话和你的 Inbox（收件箱）中显示为卡片，智能体稍后得知答案。[提问与 Inbox](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)从你的角度解释它。

<a id="ask"></a>

#### `ask`

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `question` | 文本，最多 500 个字符 | 必填 | 问题；背景放在 `detail` |
| `options` | 最多 8 个标签，每个最多 120 个字符 | | 显示为按钮的答案；你始终可以自己输入一个 |
| `recommendation` | 文本，最多 300 个字符 | | 智能体推荐的答案：选项之一，或自由文本 |
| `detail` | 文本，最多 2000 个字符 | | 背景，折叠显示，作为纯文本 |
| `urgency` | `normal` \| `now` | `normal` | `now` 还会向你发送推送通知 |
| `session` | 会话 id | 智能体自己的对话 | 要代其提问的会话，在指定中继上 |
| `stub` | true \| false | false | <kbd>0.9.40 新增</kbd> 同时把智能体自己的提问作为 `project` 的[计划草稿](#ask-stub)归档 |
| `project` | 项目 key 或 id | | <kbd>0.9.40 新增</kbd> 与 `stub` 一起：此中继上的一个项目 |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` 立即返回 `question_id` 和 `status: "pending"`。智能体应继续做不依赖答案的事，并且在它待处理期间不要再次问同样的事。

**答案。** 当你回答或关闭问题时，智能体会得到中继事件 `question_answered`，附带 `question_id`、你的 `answer`、你选择的 `choice`、关闭时的 `dismissed`，以及 `via`（你回答所在的中继：保存该提问的那个，或你使用其 Inbox 的已配对中继）。它不需要订阅。该事件是紧急的：摘要或免打扰时段都不会扣留它。它是自动的，不批准其他任何内容，并且对于[循环保护](#approvals)来说不算作你的消息：回答一个提问不会重置智能体可以互相发送的提示词计数。

**谁回答。** 只有你，在会话中或在此中继的 Inbox 中。
<kbd>0.9.27 新增</kbd> 已配对中继上的提问要在那台中继上回答；这里的 Inbox 会显示它，并带有 **Open there**（在那里打开）。<kbd>0.9.44 新增</kbd> 当那台中继允许这一台回答它时，也可以在这里的 Inbox 中回答它；见[已配对中继的卡片](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired-answers)。`answer_question` 会拒绝一个提问。

**准入条件。**

- 关于智能体自己对话的提问、`list_questions` 和 `withdraw` 无需设置也无需提及。
- 带 `session` 时，智能体代另一个会话提问：在此中继上需要 **Agents may start and use sessions on this relay**，在已配对的中继上需要 **Agents may** 至少为 **Read and prompt** 且中继已解锁。这样的提问是写入：在 *ask* 和 *plan* 模式下你在卡片上批准它，并且它遵守跳数限制（[跨中继](#across-relays)）。循环保护不计入它。卡片显示在那个会话中，它和提问的对话都会得到答案。
- 关于已配对中继上会话的提问保存在那个中继上；此中继在它打开期间每 5 秒检查一次答案（当那个中继不响应时每 30 秒）。运行较旧 OAR 的中继会返回 `REMOTE_RELAY_UNSUPPORTED`。

每个提问的对话最多可有 20 个待处理提问，它们所关于的每个会话最多 20 个；超过后为 `REMOTE_RELAY_QUESTION_LIMIT`。提问不会过期。

<a id="ask-stub"></a>

#### 作为计划草稿 <kbd>0.9.40 新增</kbd>

带上 `stub: true` 和 `project`（此中继上的一个项目），并有规划里程碑和切片的权限时，智能体自己的提问还会作为项目第一个已搁置里程碑中的已计划切片归档：key 为 `ps-NNNN`，即中继的下一个草稿编号，提问作为标题，详情作为备注。回答在 `stub` 下给出它（`key`、`number`、`sliceId`）。你的回答，或你关闭了卡片，会写入该切片，`read_project` 在切片的 `stub` 中显示它。<kbd>0.9.41 新增</kbd> 草稿所属的项目已归档或正在迁移时，用户的回答会被拒绝，卡片保持待回答：`POST /api/relay-question/:id/answer`（以及已配对中继 Inbox 使用的 `POST /api/relay-asks/remote/answer`）返回 409 和项目的代码，`PROJECT_ARCHIVED`（取消归档项目后再回答，或关闭卡片）或 `PROJECT_MOVING`（稍后再试）。关闭卡片总能成功；在这样的项目上，切片随后不会留下关于它的记录。没有已搁置里程碑的项目会拒绝它，也不会提问。参见[计划草稿](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stubs)。

<a id="list-questions"></a>

#### `list_questions`

列出对话的提问：待处理的，以及过去一天内已回答、已关闭或已撤回的，附带它们的状态和答案。带 `session` 时，列出关于另一个会话的提问。在已配对的中继上，它列出此对话在那里提出的提问；那里的 `read_session` 会列出会话的每个待处理问题。

| 参数 | 类型 | 默认 | |
|---|---|---|---|
| `session` | 会话 id | 此对话 | 要列出其提问的另一个会话 |

<a id="withdraw"></a>

#### `withdraw`

撤回一个仍待处理的提问。只有提问的对话可以撤回它。

| 参数 | 类型 | |
|---|---|---|
| `question_id` | id，必填 | `ask` 返回的 id |

当它的会话被删除时（不会通知任何人），以及当与保存它的中继的配对被移除时，提问也会结束。<kbd>0.9.44 新增</kbd> 归档它的会话会保留它；在 0.9.44 之前，归档也会让它结束。[压缩](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)会把它的提问移到新对话。

<a id="projects"></a>

### 项目 <kbd>0.9.35 新增</kbd>

此中继和已配对的中继的[项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)通过五个操作读取和更新，<kbd>0.9.36 新增</kbd> 智能体还可以用第六个操作提议一条常设规则。保存项目的中继负责读取、决定和写入。它们不需要任何设置，也不显示审批卡片，在 ask 或 plan 模式下也一样；需要你同意的事项会改为请求一项[智能体权限](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rights)，没有它就什么都不会写入（`AGENT_RIGHT_REQUIRED`）。

| 操作 | 作用 |
|---|---|
| `list_projects` | 列出项目；`relay` 为 `"all"` 时，列出此中继的项目、对该会话开放的每个已配对的中继的项目，以及该会话自己的项目 |
| `read_project` | 显示项目的里程碑和切片、链接、近期历史以及等你处理的验证；<kbd>0.9.36 新增</kbd> 还显示它的常设规则、警告，以及它的各轮用量：总计、按里程碑、按切片，以及本周和上周；<kbd>0.9.40 新增</kbd> 带 `view: "compact"` 时只给出概要 |
| `next_slice` | 给出第一个依赖均已验证的就绪切片 |
| `update_slice` | 让切片在已计划、就绪、进行中、已实现、已验证或已丢弃之间推进，更改其备注，或添加链接；<kbd>0.9.40 新增</kbd> 向其备注追加段落，把它标记为 merged |
| `update_project` | 创建项目，更改其名称或目标，添加并排序里程碑和切片，关闭里程碑；<kbd>0.9.36 新增</kbd> 搁置和取消搁置里程碑；<kbd>0.9.37 新增</kbd> 把切片移动到另一个里程碑；<kbd>0.9.38 新增</kbd> 提议项目的仓库；<kbd>0.9.40 新增</kbd> 重命名里程碑 |
| `propose_rule` | <kbd>0.9.36 新增</kbd> 把一条常设规则作为收件箱中的 **Rule · waits on you**（规则 · 等你处理）卡片交给你；在你回答之前什么都不会改变 |

<kbd>0.9.46 新增</kbd> 带 `slice`（其 key 或 id）的 `read_project` 会以 `view: "slice"` 作答：项目的头部、该切片所在的里程碑，以及那一个切片的完整内容（它的版本、状态、备注、链接、带各自 key 和状态的 `dependencies`、认领它的会话和警告），没有任何其他切片、历史或用量。智能体在 `update_slice` 之前读取它。未知的切片返回 404 `PROJECT_SLICE_NOT_FOUND`；`slice` 不能与 `view`、`states` 或 `milestone` 同时使用。紧凑视图也会显示每个切片的版本。

省略 `relay` 时，操作会发往该会话自己项目所在的中继，没有则发往此中继。`create_session` 和 `update_session` 接受 `project` 和 `slice`，用于设定会话所处理的项目和切片；目标中继会在创建或更改任何内容之前检查它们。已暂停的项目会搁置 `create_session`，直到你回答智能体这一轮上的卡片（拒绝时为 `PROJECT_PAUSED`）。项目搬迁期间，写入会返回 503 `PROJECT_MOVING`，<kbd>0.9.44 新增</kbd> 并且不会有任何内容等待；在 0.9.44 之前，不需要你许可的切片更新会等待。在由你亲自验证的切片上，卡片等待期间的第二次“verified”会返回 `PROJECT_AWAITING_OWNER`。没有项目功能的已配对的中继返回 `REMOTE_RELAY_UNSUPPORTED`。

<kbd>0.9.44 新增</kbd> **每个项目一个所属中继。** 项目只存在于一个中继上，来自另一个中继的写入要么到达那里，要么不生效。保存项目的已配对中继不应答时，调用会立即失败，返回 503 `PROJECT_HOME_OFFLINE`，写明该中继以及它最后在线的时间（`details.lastSeenAt`）；回答主体保留 `relayCode: "REMOTE_RELAY_OFFLINE"`，即以前这类回答的代码。不会发送、更改任何内容，也不会在此中继上保留任何内容，读取也以同样方式失败：不会把副本当作最新内容提供。已经发出但没有得到回答的写入，可能已经在那里生效：它会以同样方式回答，带有 `details.outcome: "unknown"` 及其 `writeId`。智能体应先读取项目再写入；用同一个写入 ID 重试，在那里会被当作重复写入来回答。在 0.9.44 之前，部分写给离开的中继的写入会返回 `"status": "queued"` 并在此中继上等待；依赖这一点的脚本现在会收到 `PROJECT_HOME_OFFLINE`，并在该中继应答后重试。

较旧的 OAR 在此中继上排队的更新仍会送达，每条一次，按顺序。从此中继执行的 `read_project` 会在 `pendingWrites` 下列出它们，并把它们的切片标记为 `updatePending`；在它们送出之前，对该项目的新写入会被拒绝。版本已不匹配的排队更新会在那里被拒绝，绝不会生效。在那里被拒绝的更新，或 14 天后仍在等待的更新，会以一个 `project_outbox` 中继事件告知发出它的会话一次（如果该会话仍然打开），事件中写明 ID、key、状态和代码。

<kbd>0.9.44 新增</kbd> **带着读到的版本写入。** `update_slice` 以及 `update_project` 的各个步骤接受一个可选的 `version`：智能体读到的版本，随状态更改、备注替换、移动或重命名一起传入。如果切片、里程碑或项目在此之后有变化，就不会写入任何内容，409 `PROJECT_CONFLICT` 会带回更改者和更改时间，对切片的写入还会带回当前的切片。运行较旧 OAR 的所属中继无法检查它，因此发给它的带 `version` 的写入会在此中继上以 409 `PROJECT_HOME_OUTDATED` 被拒绝，不会发送任何内容：省略版本，或者更新那个中继。<kbd>0.9.46 新增</kbd> 对于切片写入，`PROJECT_CONFLICT` 会在 `details.slice` 中带回当前的切片，答复还会说明，如果更改仍然成立，就用它的版本重试。

<kbd>0.9.44 新增</kbd> **认领。** 认领另一个会话名下进行中的切片会被拒绝，返回 409 `PROJECT_CLAIMED`，写明持有者。会话被归档或删除时，它的认领随之结束：在此中继上立即结束，在已配对的中继上则在该中继应答时立即结束，无论要等多久。处于搬迁中、已完成或已归档的项目上的认领会保留，在已配对的中继上只有从 0.9.44 起做出的认领才会结束。发往运行 0.9.43 或更早版本中继的认领释放，会等到它运行 0.9.44 时才生效。你可以用 [**Release claim…**（释放认领…）](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#release-claim) 亲自释放认领。

<kbd>0.9.44 新增</kbd> **仅限所有者。** 已配对中继的智能体，无论它的中继授予了什么权限，都不能在保存项目的中继上关闭里程碑或更改项目的名称或目标。这样的调用会在发起调用的中继上、在显示任何卡片或发送任何内容之前，以 403 `PROJECT_OWNER_ONLY` 被拒绝，项目所在的中继也会拒绝它；不会更改任何内容。它仍然可以提议仓库，凭创建权限创建项目，并凭关闭、搁置和取消搁置的权限搁置、取消搁置里程碑以及把切片移入已搁置的里程碑。项目自己中继上的智能体凭各自的权限保留这两个步骤。

<kbd>0.9.40 新增</kbd> 对于已配对中继上的会话，`project_relay: "this"` 会把它关联到此中继保存的项目：此中继检查项目和切片，已配对的中继只接受来自项目所属中继的关联。这适用于调用方对话在那里启动的会话；那个中继自己的会话从那个中继关联。不带它时，已配对的中继会找自己的项目，若此中继保存着同名项目，拒绝信息会提示传入 `project_relay: "this"`。来自非检出文件夹的待定提交检查会写明原因（`no_checkout`、`not_a_repo`）：从会话自己的中继用 `update_session` 的 `cwd` 把会话指向一个检出，在那里 fetch，然后再次发送验证。

<kbd>0.9.36 新增</kbd> `list_projects` 给出每个项目的警告数，`read_project` 会列出这些警告，每条都带有类型：`stale_in_progress`、`stale_implemented`、`commit_check`、`commit_drift`、`unverified_dependency` 和 `working_while_paused`；<kbd>0.9.38 新增</kbd> 还有 `commit_pending`（已验证切片的提交检查在验证 2 小时后仍待定）、`reopened`（你重新打开了已验证的切片，而它此后既未被验证也未被丢弃；只显示，不通知）和 `verified_before_dependency`（已验证的切片有一个未验证的依赖，无论它在哪个里程碑，已丢弃的也算）。智能体只要承载自己的切片，就能避免它被视为停滞：用 `create_session` 或 `update_session` 把自己的会话设定到该项目和切片上。里程碑用 `update_project` 加 `milestones: {park: ["m3"]}` 搁置，用 `{unpark: ["m3"]}` 取消搁置；搁置期间，`close_milestone` 会拒绝它（`PROJECT_MILESTONE_PARKED`）。指定了 `rules` 的 `update_project` 会让规则保持原样。`propose_rule` 接受 `project` 和 `text`，即一条最多 1,000 个字符的规则；每个项目最多 10 条、每个会话最多 3 条提议可以同时等待，超出时返回 `PROJECT_PROPOSALS_FULL`。参见[项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#warnings)。

<kbd>0.9.37 新增</kbd> 用 `update_project` 和 `"slices": {"move": [{"slice", "milestone", "after"}]}` 把切片移动到其项目的另一个里程碑。这需要规划里程碑和切片的权限；从未关闭的里程碑移动到已搁置的里程碑时，还需要关闭、搁置和取消搁置里程碑的权限。切片保留它的 ID、状态、历史、链接、检查、用量和依赖。任一侧的里程碑已关闭时，移动会以 `PROJECT_MILESTONE_CLOSED` 被拒绝，`details.side` 为 `from` 或 `to`；在同一个里程碑内，`after` 只改变顺序。同一调用中发生移动后，`order` 按移动后的情况列出那个里程碑的切片。运行较旧 OAR 的所属中继不认识移动：调用会返回“the home relay is older: slices.move was not applied”，并在 `details.done` 中列出它已完成的其他部分。等待你处理的 Verify 卡片在其切片被移动时保留；切片状态的改变（包括丢弃）会撤回它。参见[移动切片](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#move-slice)。

<kbd>0.9.46 新增</kbd> 不带 `after` 添加的里程碑或切片会到其列表的末尾，或者当保存项目的中继的所有者把 **Settings → General → Projects**（设置 → 常规 → 项目）设为 Top 时到顶部（里程碑和切片分开设置）。一次调用中不带 `after` 的多次添加会按给定顺序连成一块。`after` 始终优先，不带 `after` 移动的切片仍然排在最后，导入会保留它读取到的顺序。设为 Top 时，一个新的未完成里程碑会成为当前里程碑，因此必须保持 M1 在 M2 之前的计划要指定 `after`。

<kbd>0.9.38 新增</kbd> **提议仓库。** 同时带有 `repo` 和 `branch` 的 `update_project` 会提交一条仓库提议：完整的 URL 或 `user@host:path`，不能是 `owner/repo`，以及分支。URL 会去掉用户名、密码、查询和片段；`user@host:path` 会保留其用户，只去掉密码。含有不可见字符或双向控制字符的行，或含有空格的分支，会被拒绝。它不需要智能体权限，在已配对的中继上则和任何 `update_project` 一样需要 *Full* 权限。提议会被保存，但在你确认之前不会生效；回答带有 `repoProposal` 及其 `status`：`pending`、`unchanged`（这一行已在等待）或 `current`（它已经是项目的那一行）。不带 `repo` 的创建会回答 `repoHint` 和警告“no repository proposed”；当会话在其中继上有 git 检出时，还会附上该检出的 origin 和当前分支作为建议。运行较旧 OAR 的主中继会回答“the home relay is older: the repository proposal was not applied”，并在 `details.done` 中列出它在那里完成的内容。参见[提议仓库](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#repo-proposal)。

<kbd>0.9.38 新增</kbd> **立即检查待定的提交。** 在仓库的检出中 fetch 之后，智能体对该切片再次发送 `verified`，可以带上它已验证的 `commit`，也可以不带。它的中继在该会话的检出中运行检查，保存项目的中继只在结果为 ok 时保存它。其他任何结果、另一个提交、实现了该切片或属于其谱系的会话，或比检查开始时那次验证更新的验证，都会回答为未更改并附上原因说明，绝不是拒绝。在有仓库的项目中，每个 `verified` 都会把它运行的检查作为 `commitCheck` 返回。对依赖没有全部验证的切片发送的 `verified` 会被接受，其回答带有列出这些依赖的 `note`。提交必须是完整的 ID：短哈希会被拒绝，并提示 `git rev-parse <hex>`；以 12 个或更多零结尾的完整长度 ID 也会被拒绝。

<kbd>0.9.38 新增</kbd> 你重新打开已验证的切片时，实现它的会话和验证它的会话（或请你验证的会话）会收到一个 `project_reopened` 中继事件，包含切片、它的新状态和版本，以及你的说明；已配对的中继上的会话通过配对收到通知，已归档或已删除的会话不会收到。智能体自己的状态变更不会通知任何人。

<kbd>0.9.40 新增</kbd> **简要读取大项目。** 带 `view: "compact"` 的 `read_project` 按里程碑回答它的 key、标题、状态和按状态统计的切片数，按切片回答它的 key、标题、状态、认领它的会话（在进行中或已实现时）和它的警告种类，并按种类统计项目的警告。不含备注、链接、历史或用量。`states: ["ready", "in_progress"]` 只列出处于这些状态的切片，而计数仍统计全部，`milestone` 把范围限定为一个里程碑。超过 100,000 个字符的完整回答会在开头带上 `sizeNote`，指出紧凑视图和只读一个里程碑的读取方式，回答本身保持完整。运行较旧 OAR 的已配对中继会返回完整回答，由此中继生成紧凑回答。

<kbd>0.9.40 新增</kbd> **向切片的备注追加内容。** 带 `append_note: "Checked the migration on a copy."` 的 `update_slice` 把文字作为单独一段追加到备注末尾，带日期，并以写入它的会话署名。它不需要任何智能体权限，两个智能体的追加都会保留；`notes` 仍替换全部文字，两者不能在一次调用中同时使用。会让备注超过 20,000 个字符的追加会被拒绝，返回 400 `PROJECT_TOO_LONG`，剩余空间在 `details.remaining` 中。运行较旧 OAR 的所属中继会回答 “the home relay is older: append_note was not applied”。

<kbd>0.9.40 新增</kbd> **把切片标记为 merged。** 对已实现或已验证的切片使用带 `merged: {commit}` 的 `update_slice`，需有规划权限，且不能与 `state` 同时使用，会把切片标记为已合并到项目的目标分支。此中继像验证时一样在会话的检出中检查提交：ok 会被保存，待定会作为待定保存（要立即检查，请 fetch 后再发送一次），缺失或不在目标分支上会被拒绝，返回 409 `PROJECT_COMMIT_CHECK_FAILED`。提交检查回答 ok 的已验证切片会被自动标记。标记（`commit`、`branch`、`at`、`by`、`check`）在切片被重新打开后仍保留；`read_project` 将它显示为 `merged`。运行较旧 OAR 的所属中继会回答 “the home relay is older: the merged mark was not applied”。参见 [merged 标记](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#merged)。

<kbd>0.9.48 新增</kbd> **切片自己的目标分支。** 有规划权限时，对 `update_slice` 使用 `target_branch`（一个分支名；`""` 或 `null` 清除它），或在 `update_project` `slices.add` 的条目上使用 `target_branch`：已验证和 merged 的提交检查随后会针对那个分支而不是项目的目标分支进行，拒绝时会写明检查的分支，同一次调用中的 `state` 会在新分支上检查。`read_project` 将它显示为 `targetBranch`（`null`：项目的目标分支）。更改它会撤回一个正在等所有者的验证。运行较旧 OAR 的所属中继会拒绝这个字段，不发送任何内容。

<kbd>0.9.40 新增</kbd> **重命名里程碑。** 带 `milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths", goal: "Gravel by spring"}]}` 的 `update_project` 更改里程碑的 key、标题或目标，需有规划权限；按 key 或 id 指定，`goal: ""` 清空目标。它在调用的 `add` 之后执行，因此同一调用中后面的部分用新 key 指代该里程碑。已关闭的里程碑保留它的 key（409 `PROJECT_MILESTONE_CLOSED`），但接受新的标题和目标；其他里程碑已使用的 key 返回 409 `PROJECT_KEY_TAKEN`。历史保留更改前后的值。运行较旧 OAR 的所属中继会回答 409 “the home relay is older: milestones.update was not applied”，已完成的部分在 `details.done` 中。

<kbd>0.9.40 新增</kbd> **更正已实现的提交。** 对已实现的切片再次发送带另一个 `commit` 或 `branch` 的 `implemented`，会更新它的证据。实现它的会话无需其他条件。当那个会话已不在（例如已归档）时，另一个会话可以用 `update_slice {state: "implemented", commit, branch, note}` 并凭规划权限更正它：实现记录保留实现者并写明是谁更正的，历史保留更正前后的提交和分支，回答中的状态步骤写有 `corrected: true`。更正者和实现者一样不能验证该切片；由另一个会话或你来验证。已在等你处理的验证会保留（`verificationKept`）。已验证的切片不能这样更改：请先重新打开它。

<kbd>0.9.36 新增</kbd> 导入会话只写入它自己的草稿，不显示卡片。在 `relay_tool` 中，它只能在此中继上使用 `list_relays`、`list_projects`、`read_project`、`next_slice`、`update_project` 和 `update_slice`；其他一切都返回 `PROJECT_IMPORT_ONLY`。它用 `update_project` 加 `propose: true` 交出草稿；在此之前，**Confirm**（确认）会被拒绝。<kbd>0.9.38 新增</kbd> 它的草稿不接受仓库提议：它的 `repo` 和 `branch` 会在 `ignored` 下返回。参见[导入项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#import)。

`events` 为 `["project_changed"]` 并带有 `project` 的 `subscribe`，会在该项目变化时唤醒智能体，<kbd>0.9.36 新增</kbd> 每出现一条新警告也会唤醒一次，<kbd>0.9.37 新增</kbd> 切片被移动到另一个里程碑时也会唤醒，并写明它离开的里程碑和移入的里程碑（运行较旧 OAR 的监视者会把移动读作切片上的警告）；参见[监视项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#watching)。

<a id="pipelines"></a>

### 流水线 <kbd>0.9.45 新增</kbd>

这些操作处理此中继或某台已配对中继（流水线的所属中继）上的[流水线](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)；为 `"this"` 时可以省略 `relay`。

| 操作 | 参数 | 内容 |
|---|---|---|
| `list_pipelines` | | 流水线列表：key、标题、状态、问题，以及 `use` 行（流水线作者写的一句话，说明何时、用哪些输入运行它；OAR 版本较旧的已配对中继没有流水线，会以 409 `REMOTE_RELAY_UNSUPPORTED` 拒绝该调用） |
| `read_pipeline` | `pipeline`、`view?`、`rev?`、`before?`、`script?` | 版本、问题、会话的授权、修订版（用 `before` 翻到上一页）、开关及其值；`view` 不为 `compact` 时还包括文本、模型和属性表。`rev` 读取单个修订版及其 diff。`calls` 和 `calledBy` 列出它调用的流水线和调用它的流水线。<kbd>0.9.46 新增</kbd> `scripts` 列出流水线自带的脚本；带 `script` 时读取其中一个（见[流水线自带的脚本](#pipeline-scripts)） |
| `update_pipeline` | `pipeline` 或 `create`、`version`、`text?`、`state?`、`delete?`、`revert?`、`note?`、`script?`、`name?` | `text` 是整个文件，`state` 为 `draft` 或 `active`。`create: true` 加 `text`（或用 `pipeline` 作为空草稿的 key）创建新流水线。在智能体读取的 `version` 之后被更改过的流水线会以 `PIPELINE_CONFLICT` 拒绝，并写明是谁更改的，什么也不会写入。<kbd>0.9.46 新增</kbd> 带 `script` 时，它改为写入流水线自己的某个脚本（见[流水线自带的脚本](#pipeline-scripts)） |
| `run_pipeline` | `pipeline`、`inputs?`、`dedupe_key?`、`wait_seconds?` | 启动一条启用的流水线的运行，并返回其 ID。如果带有相同 `dedupe_key` 的运行仍被保留，则不会再次启动。设置 `run.autostart: false` 时，运行在队列中等你启动 |
| `read_run` | `run`、`view?`，或 `pipeline`、`before?`、`limit?` | 用 `run`：运行、它的步骤和输出（script 步骤还包括日志的最后几行，或运行它的中继）、调用树（`parent`、`root`、`children`）；`compact` 把扇出项汇总为数量。用 `pipeline`：它的一页运行，默认 20 条 |
| `control_run` | `run`、`control`、`step?`、`segment?`、`item?` | `pause`、`resume`、`cancel`（以已取消结束）、`stop`（以失败结束）、`retry_step`（失败步骤的新尝试）、`send_back`（退回到 `segment`）、`cancel_step`（把运行中的步骤作为失败的尝试结束）、`retry_item` 和 `drop_item`（扇出项，例如 `split#3`） |
| `control_run` | `pipeline`、`controls` | 设置流水线的开关，例如 `{"window": "on"}`；要么全部设置，要么都不设置。运行在步骤开始时读取它们 |
| `step_result` | `run`、`step`、`outputs`、`status?`、`note?` | 提交分配给此会话的步骤的结果：`ok`（默认）时带上以步骤输出端口为键的 `outputs`，`failed` 时带上 `note`。不符合的输出会连同问题一起被拒绝，智能体可以在同一轮中修正 |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**授权。** 读取无需任何条件。创建流水线需要智能体权限 **Create pipelines**（创建流水线）；创建它的会话在该会话结束之前都可以编辑、运行和控制它。其他每次写入、`run_pipeline` 和 `control_run` 都需要会话对该流水线的授权，即你在卡片上的 **Allow**（仅一次或在此会话中）：*运行授权* 涵盖 `run_pipeline` 和 `control_run`，*编辑授权* 还涵盖所有写入。没有授权时，调用会显示一张卡片，若你不允许，则以 `PIPELINE_GRANT_REQUIRED` 返回。保存一条调用其他流水线的流水线，需要对其中每一条都有运行授权；保存时调用了中继上不存在的流水线 key，即使是草稿也会以 `PIPELINE_UNUSABLE` 拒绝；在已配对的中继上，添加调用的保存会被拒绝。参见[运行授权](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#grant)。把流水线关联到项目，即在其表头中添加或更改 `project:`，还需要规划切片的智能体权限；参见[把运行镜像到项目](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#project)。在已配对的中继上，**Agents may** 的级别优先适用：读取需要 *Read only*，运行和控制需要 *Read and prompt*，编辑需要 *Full*。<kbd>0.9.46 新增</kbd> 所有者开启了 [**Agents may run and control**（允许智能体运行与控制）](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents-may-run)的流水线，无需授权即可由本中继的智能体以及权限为 *Read and prompt* 或 *Full* 的已配对中继的智能体运行和控制；`list_pipelines` 和 `read_pipeline` 把它显示为 `agentsMayRun`。

<a id="pipeline-scripts"></a>

#### 流水线自带的脚本 <kbd>0.9.46 新增</kbd>

`read_pipeline` 和 `update_pipeline` 上的 `script`（脚本的名字或 id）作用于[流水线自带的脚本](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#scripts)之一：

- `read_pipeline` 在 `scripts` 下列出它们，每个带有 id、名字、版本、大小、行数、`usedBy`（指明它的段）和它被删除时的 `deletedAt`。`read_pipeline {pipeline, script}` 以脚本的代码和一页修订版作答（用 `before` 取更旧的；`compact` 省略代码）；带 `rev` 时，回答那一个修订版的代码及其与上一版的 diff。
- `update_pipeline {pipeline, script, version, ...}` 只写入那个脚本，绝不写流水线的文本。`version` 是脚本的，调用会做其一：`text`（全部新代码）、`name`（新名字；指明它的段会随之重命名，算作一次流水线修订版）、`revert`（脚本的一个修订版）或 `delete: true`。`create: true` 加 `script`（新名字）和 `text`（其代码）会创建一个脚本。`note` 随修订版保留。
- 流水线的编辑授权涵盖它的脚本；卡片会写明调用要更改的脚本。错误或已被占用的名字，或此后被更改或删除的脚本，会在任何卡片之前被拒绝。
- 智能体不能恢复已删除的脚本（你在[脚本选项卡](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#scripts-tab)中做），也不能清空某个脚本的代码：空的 `text` 视为没有。
- 在已配对的中继上，`script` 需要那台中继运行 OAR 0.9.46 或更新版本；较旧的（或版本未知的）会在发送任何内容之前以 409 `REMOTE_RELAY_UNSUPPORTED` 被拒绝。
- 拒绝：`script_name`（400）、`script_name_taken`（409）、`script_code`（400，不是文本）、`script_too_large`（400，超过 256 KB）、`script_limit`（409，50 个脚本）、`script_in_use`（409，删除时有段指明它；回答会列出它们）、`script_not_found`（404）、`script_deleted`（410）、`script_revision_not_found`（404）和 `PIPELINE_CONFLICT`（409）。

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### 等待一次运行

`run_pipeline` 上的 `wait_seconds`（默认 0，即立即回答）会在运行启动后，以及有授权卡片时在其之后，最多等待这么长时间；与 [`send`](#waiting) 一样，绝不超过中继的 **Longest wait per tool call**。此时回答中会加上 `status` 和 `run`（ID、编号、当前状态）：

| `status` | 时机 | 还包括 |
|---|---|---|
| `ok`、`failed`、`cancelled`、`skipped` | 运行在等待期间结束；启动时就被跳过的运行会立即回答 | 与 `read_run` 形式相同的 `outputs`（文件输出为其引用；超过 64 KB 时为 `null` 和 `outputsOmitted`，请用 `read_run` 读取），失败的运行带 `error`，`skipped` 带代码和原因 |
| `held` | 运行一开始等你时立即回答 | `cards`，每张为 `{id, text, options}`，扇出时可能有多张；只有你能回答它们 |
| `paused` | 运行在没有卡片的情况下暂停时立即回答 | `reason` |
| `queued`、`running` | 等待时间用完（或运行在等待手动启动） | 稍后用 `read_run` 读取，或用 `pipeline_changed` 关注 |

在已配对的中继上，每个请求都保持简短：运行在那里以最多 10 秒的等待启动，之后由此中继用 `read_run` 读取，间隔从 2 秒开始，每次加倍直到 10 秒，直到运行结束、挂起或等待时间结束。失败的读取会在下一个间隔重试。等待时间结束时，回答最后看到的运行状态，而不是报错；如果那台中继没有应答最后一次读取，回答中还会带有 `unreachable: true` 和一条指明该运行的 `note`。OAR 版本较旧的已配对中继没有流水线：该调用会以 409 `REMOTE_RELAY_UNSUPPORTED` 被拒绝。等待时间被截断为中继的最大值时，`note` 会说明。

<a id="pipeline-events"></a>

#### 关注一条流水线

带 `events: ["pipeline_changed", "pipeline_step_changed"]` 和 `pipeline` 的 `subscribe`（仅此中继，不需要 `sessions`）会在该流水线的某次运行或其某个步骤变化时唤醒智能体（[事件](#events)）。事件包含 ID、状态和操作者，不包含提示词或结果。删除流水线会结束订阅。
<a id="browser"></a>

### 你自己的 Chrome <kbd>0.9.39 新增</kbd>

`browser` 在你从自己的 Chrome 共享的标签页中工作；OAR 浏览器扩展把这个 Chrome 关联到一个中继：`"this"` 或一个已配对的中继。如何关联浏览器、设置和卡片见[浏览器关联](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| 参数 | 类型 | |
|---|---|---|
| `relay` | `"this"` 或此中继的名称，或一个已配对的中继 | 浏览器关联在哪里 |
| `op` | 必填 | `status`、`tabs` 和 `open` 不需要标签页；`dom`、`styles`、`layout`、`scroll`、`screenshot`、`console` 和 `network` 需要以 look 或 debug 模式共享的标签页；`eval`、`cdp`、`emulate`、`navigate` 和 `reload` 需要以 debug 模式共享的标签页。参见[标签页和模式](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#modes) |
| `tab` | 数字 | 来自 `tabs` 的 `tabId` |
| `args` | 对象 | 原样交给扩展；每个 op 接受什么，见扩展自己的文档 |
| `timeout_ms` | 1000 到 300000，默认 60000 | op 最多可以用多久 |
| `browser_link` | `bl_…` | 连接了多个浏览器时，用哪个关联浏览器。不给时，中继选共享 `tab` 的那个浏览器，否则选唯一已连接的那个 |

回答是 `{ ok: true, result }` 或 `{ ok: false, code, error }`。`screenshot` 以 `image: { path, width, height, mime, bytes }` 返回：它是智能体所在中继上的一个文件，保留 14 天，用这个路径的 Markdown 图片即可显示。

- **由你允许。** 持有浏览器的中继上需要打开 **Agents may use linked browsers**（智能体可以使用已关联的浏览器），否则是 `REMOTE_RELAY_BROWSER_DISABLED`。一个对话的第一次调用会在任何中继模式下给你显示一张卡片：**Allow once**（仅允许一次）、**Allow for this session**（在此会话中始终允许）或 **No**（否）；选 **No** 得到 `REMOTE_RELAY_BROWSER_DECLINED`。
- **超时。** 扩展从 `args.timeout_ms` 读取自己的上限（智能体在那里给了数字时用它，限制在 1000 到 300000 之间，否则用 `timeout_ms`），并在其后 10 秒放弃。中继比两者中较长的那个多等 15 秒，已配对中继上的调用方多等 20 秒；`open` 至少等 135 秒（跨中继时 140 秒）。智能体的停止或结束的轮次会取消调用，回答是 `CANCELLED`。
- **已配对中继的浏览器**需要该中继在这里已解锁并有 *Full* 权限，并且它的所有者在那边这台中继的那一行勾选了 **may use my linked browsers**（可以使用我已关联的浏览器），否则是 `REMOTE_RELAY_FORBIDDEN`。运行旧版 OAR 的中继回答 `REMOTE_RELAY_UNSUPPORTED`。
- **计数。** `list_relays` 把此中继的浏览器显示为 `browser: { linked, connected, tabs }`，只有数量，`relay_info` 也一样。每次调用都计入每分钟 60 次调用。
- **标签页事件。** 用 `events: ["browser_tab_shared", "browser_tab_unshared"]` 调用 `subscribe`（不需要 `sessions`），在你共享或停止共享一个标签页时唤醒智能体（[事件](#events)）。在已配对的中继上，需要该中继允许使用它的浏览器。<kbd>0.9.41 新增</kbd> 它们和 `browser` 一样遵循 **Agents may use linked browsers**：关闭期间，指名其中任一事件的 `subscribe` 会在任何卡片之前被拒绝，返回 403 `REMOTE_RELAY_BROWSER_DISABLED`，并且什么都不保存。关闭该设置会停止新的标签页事件，并丢弃中继仍持有的事件（合并、摘要、免打扰时段，或等待已配对中继拉取的），所以再次打开时一个也不会来；订阅保持不变。已经写入一条在智能体队列中等待的事件消息的事件，仍可能到达。在已配对的中继上，还需要该中继的设置打开（没有它的浏览器访问权限时是 `REMOTE_RELAY_FORBIDDEN`），在每个事件发生时和每次拉取前检查；此中继已经拉取的事件仍可能送达。参见 [Browser link](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#events)。

<a id="limits"></a>

## 限制

| 限制 | 值 |
|---|---|
| 每个对话的调用数 | 每分钟 60 次 |
| 每个对话的写入操作数 | 每分钟 10 次 |
| 一个对话的智能体在此中继上启动的正在工作的会话数 | 4 |
| 每次调用的等待 | 默认 120 秒；最长到中继的 **Longest wait per tool call**（默认 10 分钟，2–60 分钟） |
| 提示词长度（`text`） | 100,000 个字符 |
| 每次 `send` 或 `create_session` 的图片（`images`） | <kbd>0.9.25 新增</kbd> 4 个，每个都是不超过 20 MB 的 PNG、JPEG 或 WebP 文件 |
| 没有你的消息时智能体之间的提示词 | 30 条，之后征询你；<kbd>0.9.28 新增</kbd> 可通过 **Loop guard** 设置为 10 到 500（以 10 为步长），或设为 0 表示从不询问 |
| 提示词可以跨越的中继数 | 2，除非你自己解锁了下一个中继 |
| `list_sessions` 页面 | 默认 20，最多 100 |
| `read_session` 消息 | 默认 10，最多 50 |
| `read_session` 文本 | 默认 12,000 个字符，最多 50,000 |
| `read_task_output` | 默认 200 行，最多 500 行，以及 32 KB 文本 |
| 每个对话的订阅数 | 20 |
| 每个订阅的会话数 | 50，或 `all` |
| 链路中断时已配对中继保留的事件 | 每个订阅 500 个，保留 7 天 |
| `browser` 的等待时间（`timeout_ms`） | <kbd>0.9.39 新增</kbd> 默认 60,000 ms，1,000 到 300,000 |
| `browser` 截图的保留 | <kbd>0.9.39 新增</kbd> 14 天，总共 1 GB |

<a id="errors"></a>

## 错误

被拒绝的调用会返回智能体可以据此采取行动的 `code`。

| 代码 | 含义 |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | 参数缺失或错误；`error` 说明是哪个 |
| `REMOTE_RELAY_UNKNOWN` | 没有该名称的中继，或该名称匹配多个 |
| `REMOTE_RELAY_LOCKED` | 已配对的中继未在此对话中解锁：请提及它 |
| `REMOTE_RELAY_LOCAL_DISABLED` | 此中继上的智能体会话已关闭 |
| `REMOTE_RELAY_FORBIDDEN` | 中继的 **Agents may** 级别不允许此操作 |
| `REMOTE_INBOUND_DISABLED` | 另一个中继不接受其他中继智能体的提示词 |
| `AGENT_RIGHT_REQUIRED` | <kbd>0.9.34 新增</kbd> 403：`create_session` 或 `update_session` 指定了一个不存在的会话分组，而你没有允许智能体创建它（[创建分组](#create-group-new)）；或者 <kbd>0.9.35 新增</kbd> `update_project` 或 `update_slice` 需要创建项目、规划里程碑和切片或关闭里程碑的[权限](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rights)。什么也没有创建或更改 |
| `REMOTE_RELAY_APPROVAL_DENIED` | 你在审批卡片上选择了 **Deny** |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | 需要批准，但发起调用的会话没有运行中的轮次可供征询 |
| `REMOTE_RELAY_NESTED_SESSION` | 智能体创建的会话试图创建会话，<kbd>0.9.16 新增</kbd> 且你未为该会话允许 |
| `REMOTE_RELAY_PERMISSION` | <kbd>0.9.16 新增</kbd> 对并非该对话启动的会话进行 `update_session`，且你选择了 **Deny**（[`update_session`](#update-session)） |
| `REMOTE_RELAY_SESSION_LIMIT` | 此对话的智能体启动的 4 个会话已在工作 |
| `REMOTE_RELAY_OWN_SESSION` | 智能体把操作指向它自己的对话 |
| `REMOTE_RELAY_HOP_LIMIT` | 提示词已跨越两个中继，而下一个中继未被你解锁 |
| `REMOTE_RELAY_RATE_LIMITED` | 调用过多；结果会说明何时重试 |
| `REMOTE_RELAY_BUSY` | 带 `if_busy: "fail"` 的 `send` 且会话繁忙 |
| `plan_only` | <kbd>0.9.20 新增</kbd> `send` 或 `update_session` 为[仅计划](#plan-only)会话指定了其他模式。没有发送或更改任何内容 |
| `REMOTE_RELAY_NOT_FOUND` | 没有这样的会话、消息或问题 |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | 提供商未在目标中继上启用；<kbd>0.9.18 新增</kbd> 也是目标拒绝的[计费切换](#send-billing)，因为那里未设置 Claude API 或 Claude，或已达到[每月上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#monthly-cap)，中继自己的代码在 `remoteCode` 中 |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>0.9.16 新增</kbd> `create_session` 指定了目标中继没有的会话分组，或匹配多个的名称；`groups` 列出那里的分组（[放入分组](#create-group)） |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>0.9.13 新增</kbd> 目标中继未为该提供商列出该模型；`suggestions` 和 `models` 说明它提供什么（[接受哪些模型](#models)） |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>0.9.16 新增</kbd> 此对话或该会话已有 20 个待处理提问（[不阻塞的提问](#asks)） |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>0.9.16 新增</kbd> 该会话已有 20 个触发进入它的定时任务，或该对话已设置 20 个（[定时任务](#schedule-lifetime)） |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | 该对话已持有其允许数量的订阅 |
| `REMOTE_RELAY_OFFLINE` | 另一个中继不响应 |
| `REMOTE_RELAY_UNAUTHORIZED` | 另一个中继拒绝了已保存的令牌 |
| `REMOTE_RELAY_UNSUPPORTED` | 另一个中继运行缺少此操作的较旧 OAR |
| `REMOTE_RELAY_HTTP_<status>` | 另一个中继以该 HTTP 状态响应 |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>0.9.39 新增</kbd> 没有已连接的关联浏览器，或者指名的那个未连接（[`browser`](#browser)） |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>0.9.39 新增</kbd> **Agents may use linked browsers**（智能体可以使用已关联的浏览器）已关闭 |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>0.9.39 新增</kbd> 你在浏览器卡片上选择了 **No**（否） |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>0.9.39 新增</kbd> 有多个浏览器可以接这个调用；`links` 列出它们，用 `browser_link` 指定一个 |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>0.9.39 新增</kbd> 浏览器没有及时回答 |
| `NO_TAB`、`TAB_NOT_SHARED`、`DEBUG_MODE_REQUIRED`、… | <kbd>0.9.39 新增</kbd> 浏览器扩展自己的代码，原样传回 |
| `PIPELINE_CONFLICT` | <kbd>0.9.45 新增</kbd> 流水线在智能体读取的 `version` 之后被更改过；请重新读取（[流水线](#pipelines)） |
| `PIPELINE_GRANT_REQUIRED` | <kbd>0.9.45 新增</kbd> 调用需要对该流水线的授权，而你没有允许；或来自已配对中继的保存添加了调用 |
| `PIPELINE_UNUSABLE` | <kbd>0.9.45 新增</kbd> 保存调用了此中继上不存在的流水线 key（问题 `call_missing`） |
| `RELAY_STORAGE_HOLD` | <kbd>0.9.46 新增</kbd> 503：中继处于[存储保护](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#storage-hold)状态，不接受任何新内容（`send`、`create_session`、定时任务、运行、ask、订阅）；读取仍可用。等待 `state: resumed` 的 `storage_hold` |
| `TOOL_DISABLED` | <kbd>0.9.46 新增</kbd> 403：调用会话的 `relay_tool` 在它的[工具选择](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tools)中被关闭 |
| `REMOTE_RELAY_INTERNAL` | 中继内部出了问题 |

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/reference/agent-tools/remote-relay/">oar.sh/zh-cn/docs/reference/agent-tools/remote-relay/</a> 的副本。在此处所做的更改会被覆盖。</sub>
