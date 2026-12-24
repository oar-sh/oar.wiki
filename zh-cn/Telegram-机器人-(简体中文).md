<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Telegram-bots) · [Deutsch](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

你自己的 Telegram 机器人把你的会话连接到 Telegram 中的一个聊天。你的会话把它们的回复、提问卡片和错误发送到那里，你在那个聊天中写的内容会发给某个会话。中继自己与 Telegram 通信，使用长轮询，或按机器人使用 webhook。机器人位于 **⚙️ Settings → Bots**（设置 → 机器人）。

[推送通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)的 Web 推送保持不变，Telegram 的故障也从不会耽搁它。

<a id="add"></a>

## 添加机器人

1. 在 Telegram 中用 @BotFather 创建一个机器人，并复制它的令牌。BotFather 以 `<digits>:<secret>` 的形式给出令牌。
2. 打开 **⚙️ Settings → Bots**，把令牌粘贴到 **Bot token**（机器人令牌）中，这是唯一必填的字段。<kbd>0.9.43 新增</kbd> 它下方的 **Name (optional)**（名称，可选）可以设置你自己的名称；留空时，机器人使用它在 Telegram 中的名称，即在 BotFather 中设置的名称，否则使用它的用户名。0.9.43 之前，表单要求先填名称。
3. 按 **Add bot**（添加机器人）。输入框会立即清空。中继向 Telegram 检查令牌，并把它保存在自己的机密文件 `relay-secrets.json` 中该机器人名下。它不会再显示出来。

<a id="link"></a>

## 关联你的聊天

**Make a start code**（生成启动码）会给出一个只能使用一次、10 分钟内有效的代码，以及它的 `t.me` 链接。在装有 Telegram 的手机上打开链接并按“Start”，或者向机器人发送 `/start CODE`。那个聊天就被关联了，其他所有聊天都会被忽略。

已关联的机器人会改为显示 **Unlink chat**（解除聊天关联）。要关联另一个聊天，先解除关联。

<a id="polling"></a>

## 轮询及其状态

每个机器人都会显示它是否在轮询 Telegram，例如在 **Add bot**、**Restart polling**（重新开始轮询）或 **Replace token**（替换令牌）之后会立即显示 "Running: listening to Telegram."。如果第一轮失败，它会转为显示已停止或正在重试。

已停止的轮询会说明原因和开始时间：另一个轮询方或 webhook 正在使用这个机器人，或者 Telegram 拒绝了它的令牌。**Restart polling** 会重新开始轮询。

<a id="notices"></a>

## 机器人发送什么

- **关联到机器人的会话**会把每一轮的最终回复、它的提问卡片和它的错误发送到机器人的聊天中。设为 **Agent decides**（由智能体决定）的关联 <kbd>0.9.47 新增</kbd> 发送得更少；参见[关联模式](#link-mode)。
- **其他会话**按照机器人在 **Send to Telegram**（发送到 Telegram）下的开关发送：

| 开关 | 默认 | 发送什么 |
|---|---|---|
| **Forward urgent cards**（转发紧急卡片） | 开 | 智能体标为紧急的问题。 |
| **Forward all ask cards**（转发所有提问卡片） | 关 | 智能体向你提出的每一个问题。 |
| **Forward errors**（转发错误） | 关 | 失败的轮次和已停止的 worker。 |
| **Skip while the app is open**（应用打开时跳过） | 关 | OAR 在浏览器中打开时不发送任何内容。 |

卡片在 Telegram 中的样子：

- **智能体的 `relay_tool` 提问卡片**带有它的文本，每个选项一个按钮。
- **智能体自己的问题**带有它的文本，以及请在 OAR 中回答的提示。
- **审批、安全检查、工具权限以及其他所有卡片**不带按钮，也不带它们的文本，只有一条提示，请你打开 OAR 来回答。

消息按 Telegram 的 4096 个字符拆分。<kbd>0.9.47 新增</kbd> 最终回复、错误和 `notify` 文本会把它们的 Markdown 保留为 Telegram 格式：粗体、斜体、删除线、代码、代码块、链接和引用。标题变成一行粗体，表格每行变成一行纯文本。Telegram 拒绝的部分会以纯文本重新发送，链接写成 *标签 (url)*。卡片文本和按钮保持原样。

<kbd>0.9.47 新增</kbd> **在 OAR 中关闭的卡片**会更新它的 Telegram 消息一次：当你在 OAR 中回答或忽略它，或者它的智能体撤回它时，会加上一行 *Answered in OAR: …*、*Dismissed in OAR* 或 *Withdrawn by the agent*，按钮也会消失。只有机器人已关联聊天中的消息会被编辑。

<a id="link-mode"></a>

### 关联模式 <kbd>0.9.47 新增</kbd>

会话与机器人的每个关联都有一个模式。**Every reply**（每条回复）是每个关联一开始的模式，按上面所述发送。**Agent decides**（由智能体决定）发送：

- 你从 Telegram 发起的一轮、或有 Telegram 消息引导进去的一轮的最终回复和错误；
- 紧急卡片总会发送，即使 **Forward urgent cards** 已关闭；
- 其他提问卡片和错误按机器人的 **Send to Telegram** 开关发送；
- 智能体自己用 [`notify`](#notify) 发送的内容。

在 Settings → **Bots** 中机器人卡片的 **Linked sessions**（已关联的会话）下切换它，或者在会话的行菜单中切换：**Let the agent decide for bot**（让智能体为机器人决定）和 **Send every reply to bot**（把每条回复发送到机器人）。只有你可以更改它；智能体不能。

<a id="notify"></a>

### 智能体写到 Telegram <kbd>0.9.47 新增</kbd>

在有机器人关联到聊天的中继上，智能体拥有 `relay_tool` `notify`，在两种关联模式下都有：

- `{text}` 通过关联到智能体自己会话的机器人发送一条消息，以会话标题开头，`urgency: "now"` 时前面加上 *Urgent ·*。在 Telegram 中对它的回复会作为提示词回到那个会话。
- `{forward_reply: true}` 在正在运行的一轮结束时发送它的最终回复，只发一次。

每个会话每小时最多 10 条文本；发送失败的不计数。拒绝：`NO_BOT_LINKED`、`SESSION_ARCHIVED`、`NO_RUNNING_TURN`、`NOTIFY_RATE_LIMITED`、`BOT_SEND_FAILED`。没有机器人关联到聊天时，智能体看不到 `notify`。worker 在机器人关联之前启动的会话，从它下一次启动起才能看到它。何时使用它，由你告诉你的智能体，例如写在你自己的指令中。

<a id="sessions"></a>

## 会话和机器人

会话的[行菜单](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#menu)通过右键或在手机上长按打开，其中有 **Link to bot**（关联到机器人），然后是 **Make default for bot**（设为机器人的默认会话）和 **Unlink from bot**（解除与机器人的关联），并显示哪个会话是机器人的默认会话。有多个机器人时，它只有一个条目 **Telegram bots…**（Telegram 机器人…），列出每个机器人以及它对该会话的身份。只要中继有机器人，标题栏的 [**︙** 菜单](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#menu)中也有针对当前打开的会话的 **Telegram bots…**。

- **默认会话。** 机器人的第一个会话就是它的默认会话。默认会话被解除关联时，由剩下的最早的会话接替，活跃的会话优先于已归档的会话。
- **压缩后的会话** <kbd>0.9.43 新增</kbd> 保留它的机器人：它的关联，以及它作为机器人默认会话的位置，都会转到新会话。0.9.43 之前，已归档的旧会话保留着它们，机器人就不再发送任何内容。
- **已归档的会话**不会被提供用于关联或作为默认会话，并保留它已有的关联。在它归档期间，与它关联的机器人会跳过它：不发送通知，发给它的消息会得到一条说明它已归档的简短回复，且不会排入任何内容。菜单会显示 *skipped while archived*。取消归档后它会恢复工作。它已有的关联可以解除。其他机器人照常发送通知。

<a id="chat"></a>

## 你在聊天中写的内容

- 已关联聊天中的**一条消息**是发给机器人默认会话的提示词。
- **对机器人某条消息的回复**是发给那条消息所属会话的提示词；回复提问卡片的消息时，它是对该卡片的文字回答。
- 提示词的进入方式与智能体发送的一样，并会引导正在运行的一轮。失败会在聊天中告知。
- <kbd>0.9.47 新增</kbd> 当一条普通消息发给了默认会话、而最后写消息的是另一个已关联的会话时，机器人会回复一行，指明默认会话以及如何到达另一个会话：回复它的消息，或使用 `/use`。
- **按下按钮**会回答仍处于打开状态的 `relay_tool` 提问卡片。其他所有卡片保持打开，按下按钮会提示你在 OAR 中回答。
- 只接受文本消息。

| 命令 | 作用 |
|---|---|
| `/sessions` | 列出已关联的会话。 |
| `/use` | 用编号或名称选择默认会话。 |
| `/status` | 说明默认会话正在做什么。 |
| `/help` | 列出命令。 |

已归档的会话会得到一条简短的“archived”回复，且不会排入任何内容：发给已归档默认会话的普通消息、对它的消息的回复，或按编号或只匹配它的名称对它使用 `/use`。名称匹配的活跃会话优先。`/sessions` 和 `/status` 会标出它。

<a id="webhook"></a>

## Webhook 模式

**Switch to webhook**（切换到 webhook）让 Telegram 把机器人的更新发送到中继的公开 https 地址，而不是被轮询。**Switch to polling**（切换到轮询）会在 Telegram 处移除 webhook 并重新开始轮询。机器人从不同时轮询和接收 webhook。

- **它需要中继的公开 https 地址**：在 **Settings → Remote relays**（设置 → 远程中继）中设置的地址，或者通过 https 打开的 OAR。
- **路由** `POST /api/telegram/:botId/webhook` 是公开的。它只为处于 webhook 模式、且密钥标头匹配的机器人接受更新，以恒定时间对照一个哈希值检查；密钥本身不保存在任何地方。其他一切，包括处于轮询模式的机器人，都会得到同样的空 401，因此在轮询模式下这个路由不接受任何内容。参见[什么需要令牌](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#table)。
- **Telegram 投递了两次的更新**只处理一次。
- 在 webhook 模式下**换上新令牌**会移除 webhook 并重新开始轮询。

<a id="manage"></a>

## 替换令牌、删除机器人

- **Replace token** 会在你于 BotFather 中撤销令牌之后接受机器人的新令牌，并保持聊天的关联。其他机器人的令牌会被拒绝。
- **Remove bot**（删除机器人）会删除机器人、它的令牌和它的关联。

退回 0.9.41 可能会丢失机器人的令牌；参见[退回 0.9.41](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#downgrade-0-9-41)。

<a id="routes"></a>

## 路由

| 路由 | 作用 |
|---|---|
| `GET /api/bots` | 列出机器人，每个都带有它的会话，以及每个会话是否已归档。 |
| `PATCH /api/bots/:id` | 更改机器人的设置。 |
| `POST /api/bots/:id/token` | 替换机器人的令牌。 |
| `POST /api/bots/:id/mode` | 在轮询和 webhook 之间切换机器人。 |
| `POST` 和 `DELETE /api/bots/:id/sessions/:conversationId` | 把会话关联到机器人，或解除关联。 |
| `POST /api/bots/:id/sessions/:conversationId/default` | 把会话设为机器人的默认会话。 |
| `POST /api/bots/:id/sessions/:conversationId/mode` | <kbd>0.9.47 新增</kbd> 设置关联的模式，`all` 或 `agent`。 |
| `POST /api/telegram/:botId/webhook` | webhook 模式下 Telegram 的更新。唯一不需要令牌的路由。 |

除最后一个外，其余都是所有者路由。

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/devices/telegram-bots/">oar.sh/zh-cn/docs/devices/telegram-bots/</a> 的副本。在此处所做的更改会被覆盖。</sub>
