<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

智能体自带的提问工具（`ask_user`，或[提问卡片](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）会让它停下工作，直到你回答。而使用 `relay_tool` 工具的 [`ask`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#ask)，智能体照样向你提问，同时继续做不依赖答案的工作。提问会以卡片形式显示在它的会话和 [Inbox](#inbox)（收件箱）中，但会话不会等待。<kbd>0.9.22 新增</kbd> 在会话中，这张卡片位于标题栏的 [📓 列表](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notebook)里，提问的那一轮会为它显示一行 **📓 Question for you**（给你的提问）。

<a id="card"></a>

## 提问是什么样子

一个提问包含：

- 问题本身，最多 500 个字符；
- 最多八个选项，显示为按钮；
- 智能体的推荐：标记出其中一个选项，或单独写一行：**Recommended: …**（推荐：…）；
- 详情，折叠显示，最多 2000 个字符；
- 紧急程度：`now` 还会向你发送[推送通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，`normal`（默认）则不会。

你随时可以不选选项而自己输入答案，或者 **Dismiss**（关闭）这个提问。提问中显示的所有内容都由智能体撰写，可能来自另一台中继：OAR 一律以纯文本显示，绝不渲染为格式或链接。

<a id="answer"></a>

## 智能体如何得到你的回答

`ask` 会立即返回，带回该提问的 id。你回答或关闭它时，智能体会立刻得知，形式是一个名为 `question_answered` 的[中继事件](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)：其中有你的答案、你选的选项或你已关闭它，以及你回答时所在的中继。智能体无需订阅即可收到。

这个事件和所有中继事件一样是自动发出的，也不批准其他任何事。其中的答案是你本人对这一个提问的回复，但对于[循环保护](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard)，也就是智能体在你发言前可互发的提示词数量，它绝不算作你发的消息。回答提问不会让智能体在没有你参与的情况下继续得更久。

**只有你能回答提问。** 任何智能体都不能，用 `answer_question` 也不行。你可以在它的会话中回答，也可以在此中继的 Inbox 中回答。<kbd>0.9.27 新增</kbd> 已配对中继上的提问要在那台中继上、登录那里后回答；与它配对的中继的 Inbox 会显示它，并带有 **Open there**（在那里打开），见 [Inbox](#inbox)。<kbd>0.9.44 新增</kbd> 当那台中继允许你的中继回答它时，你也可以在你的 Inbox 中回答它；见[已配对中继的卡片](#paired-answers)。

提问不会过期：它会一直保留，直到你回答或关闭它、智能体撤回它，或者它的会话被删除。<kbd>0.9.44 新增</kbd> 归档会话时它会被保留，除非你撤回它；参见[已归档会话的卡片](#archived)。一个对话最多可有 20 个待处理的提问，一个会话最多可有 20 个在等你回答。

<a id="behalf"></a>

## 代另一个会话提问

牵头智能体可以代它协作的会话向你提问，例如它启动的某个实施者会话：

- 在此中继上，需启用[智能体会话](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)；
- 在[已配对的中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)上，该中继的 **Agents may**（智能体可以）级别必须至少为 **Read and prompt**（读取并发送提示词）。

与向那个会话发送提示词一样，当牵头智能体运行在 *ask* 或 *plan* [中继模式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)下时，需要你先点 **Allow**（允许）。之后卡片显示在那个会话中，那个会话和牵头智能体都会收到答案。关于已配对中继上某个会话的提问保存在那台中继上，即该会话所在的地方；提问未结束期间，此中继每隔几秒去那里查看是否有答案。

智能体就自己的会话提问时，不需要任何设置，也不需要提及。

<a id="stubs"></a>

## 计划草稿 <kbd>0.9.40 新增</kbd>

有规划里程碑和切片权限的智能体，可以把自己的 ask 作为此中继上某个[项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)的计划草稿归档。提问照常显示为卡片，同时成为项目第一个已搁置里程碑中的一个已计划切片：提问是它的标题，详情是它的备注。

- **它的 key** 是 `ps-NNNN`，即中继的下一个草稿编号：中继的所有项目共用一个计数器，编号排在它持有的每个带编号的 `ps-` key（`ps-0001`）之后。如果之前在 OAR 之外分配过编号，项目的草稿编号下限（`stubFloor`，默认为 0）保存其中最后一个，下一个草稿的编号排在它之后。只有你能设置它，用 `PATCH /api/projects/:id`；页面上没有它的输入框。
- **你对卡片的回答**，或你关闭了卡片，会写入该切片。
- <kbd>0.9.41 新增</kbd> **草稿所属的项目已归档或正在迁移时**，回答会被拒绝，卡片保持打开：一条提示说明原因，`PROJECT_ARCHIVED`（取消归档项目后再回答，或关闭卡片）或 `PROJECT_MOVING`（稍后再试）。在已配对中继的 Inbox 中也是如此。关闭卡片总能成功；在这样的项目上，切片随后不会留下关于它的记录。0.9.41 之前，卡片会关闭，回答却从未到达切片。
- **没有已搁置里程碑的项目**会拒绝它，也不会提问：请先搁置一个。

<a id="inbox"></a>

## Inbox

侧边栏顶部、**📋 Status**（状态）旁边的 **📥 Inbox** 显示有多少提问在等你，点开后会以一个列表列出全部提问，取代对话记录的位置。<kbd>0.9.22 新增</kbd> 当有紧急的提问在等待时，即紧急程度为 `now` 的提问，徽标会变红并显示紧急提问的数量；列表标题类似 **Inbox · 1 urgent · 4 waiting**（收件箱 · 1 个紧急 · 4 个等待中）。该列表：

- 包含各个提问，以及会话正在等待的卡片：提问卡片 **Question · the session waits**（提问 · 会话正在等待）和审批卡片 **Approval · the session waits**（审批 · 会话正在等待）；
- <kbd>0.9.20 新增</kbd> 计划卡片 **Plan · ready for review**（计划 · 待审阅），见 [Inbox 中的计划卡片](#plan-cards)；
- <kbd>0.9.28 新增</kbd> 被循环保护暂缓的定时任务的卡片，它是设置该定时任务的对话中的紧急提问，见[被暂缓的定时任务](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard-schedule)；
- 来自此中继以及每个有响应的已配对中继。没有响应的中继显示为 **Not reachable**（无法访问）；
- <kbd>0.9.22 新增</kbd> 包含 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#safety-check)（安全检查），显示为 **Question · the session waits**，带有一行 **Safety check**，并且只有 **Allow once**（仅允许一次）和 **Deny**（拒绝）两个按钮；
- <kbd>0.9.36 新增</kbd> 包含此中继上[项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)的卡片：带 **Confirm**（确认）和 **Discard**（丢弃）的导入卡片；搬迁到这里的项目，显示为 **Move · waits on you**（搬迁 · 等你处理），带 **Accept**（接受）和 **Refuse**（拒绝）；以及智能体提议的规则，显示为 **Rule · waits on you**（规则 · 等你处理），带 **Add**（添加）、**Edit and add**（编辑后添加）和 **Dismiss**（关闭）；
- <kbd>0.9.44 新增</kbd> 打开 **Show cards from archived sessions**（显示已归档会话的卡片）时，包含已归档会话的卡片，见[已归档会话的卡片](#archived)；
- 按中继分组，最新的在前，每一项都显示它的会话（点击链接即可打开）、已等待的时长和所在中继。<kbd>0.9.32 新增</kbd> 在同一个中继下，各项按其会话的[分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)分开，见[筛选、分组与折叠](#filters)。<kbd>0.9.22 新增</kbd> 对于此中继上的提问，该链接会打开会话，并让 [📓 列表](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notebook)停在这个提问处；
- 可按 **All**（全部）、**Mine**（我的）和 **Agents**（智能体）筛选，后两者分别指你启动的会话和智能体启动的会话，<kbd>0.9.32 新增</kbd> 旁边还有 **Unanswered**（未回答）、**This relay**（此中继）和 **Groups ▾**（分组）；
- 在 **Answered in the last day**（过去一天内已回答）下列出你在过去一天内回答或关闭的内容。

**在哪里回答什么：**

| 项目 | 在 Inbox 中 |
|---|---|
| 此中继上的提问 | 选择一个选项、输入答案，或 **Dismiss** |
| 此中继上某个会话正在等待的卡片 | 在这里回答，与在其会话中回答一样；有多个字段或可多选的卡片会显示 **Open the session to answer**（打开会话以回答） |
| 已配对中继上允许此中继回答的提问、提问卡片、计划卡片、项目搬迁或审批卡片 | <kbd>0.9.44 新增</kbd> 卡片自己的按钮，旁边是 **Open there**；见[已配对中继的卡片](#paired-answers) |
| 已配对中继上的 Safety check、那里有多个字段或可多选的卡片，以及不允许此中继回答或运行较旧 OAR 的已配对中继的每张卡片 | <kbd>0.9.27 新增</kbd> 以只读方式显示，带有问题及其详情，以及 **Open there**，它会在那台中继的网页界面中打开该会话。只能在那台中继上、由登录那里的你来回答。那台中继运行 0.9.27 或更高版本时，提问、普通提问卡片或审批还会有选项按钮（审批为 **Answer there**，即“在那里回答”）；见[在弹出窗口中回答](#popup) |
| 此中继上的计划卡片 | 卡片自己的按钮，与在其会话中一样 |

<kbd>0.9.27 新增</kbd> 从 0.9.27 到 0.9.43，配对完全不传递任何回答。0.9.27 之前，Inbox 会通过配对回答已配对中继上的提问。

<a id="paired-answers"></a>

### 已配对中继的卡片 <kbd>0.9.44 新增</kbd>

当那台中继运行 0.9.44 或更高版本，并允许此中继回答时，已配对中继的卡片也可以在这里回答，无需离开页面。在它的 **Settings → Relays**（设置 → 中继）中，它为此中继设置的条目需要：

- **prompt**（发送提示词），用于提问、提问卡片、计划卡片和项目搬迁；
- **full**（完全访问），用于审批卡片和 Claude Cloud 的工具权限。

设为 **read**（只读）的中继不接受从这里发出的回答。审批和 Claude Cloud 的工具权限需要由那台中继的所有者设置的 **full**：如果此中继是以单向方式添加那台中继的，此中继在那里的级别是默认值，因此这些卡片要在那里回答，在这里它们会说明原因，并保留 **Open there**。

回答通过配对发送。那台中继仍会检查每张卡片只被回答一次，因此在此期间已在那里回答的卡片会说明这一点，Inbox 会显示它现在的状态。**Open there** 保留在按钮旁边。Safety check 只能在它自己的中继上回答。任何智能体都不会通过配对回答。

每个已配对中继的标题和卡片都会显示它是 **online**（在线）还是 **offline**（离线），即它是否响应了 Inbox 的上一次读取。

**暂存的回答。** 发给某台中继、而它在 15 秒内没有接收的回答，例如发给离线中继的回答，会保存在这里：

- 卡片显示 **Waiting for <relay>, held since …** 和 **Withdraw**（撤回），不再计为等待中；
- 那台中继恢复后，此中继按顺序发送暂存的回答；
- 在此之前，**Withdraw** 可以收回一个回答，它就永远不会被发送；已在发送途中的回答会显示 **Sending to <relay> now**；
- 那台中继随后拒绝的暂存回答，例如卡片在此期间已在那里被回答，会变为 **Lost**：它的卡片会在一天内说明原因，Inbox 会告诉你一次，<kbd>0.9.47 新增</kbd> 在第一个看到它的浏览器中；
- 如果回答对应的卡片因其中继离线而没有列出，该回答会显示在那台中继的标题下。

提问的会话会一直等待，直到回答送达。

只有你能回答。任何智能体都不能回答或关闭卡片或提问，无论是它自己对话中的还是其他对话中的：`relay_tool` 的 `answer_question` 会被拒绝，并返回 *Only the person can answer questions; ask them in the relay UI*。见[智能体可以做什么](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-tokens)。

<a id="popup"></a>

### 在弹出窗口中回答 <kbd>0.9.27 新增</kbd>

<kbd>0.9.44 新增</kbd> 这适用于不允许此中继在这里回答的已配对中继的卡片；见[已配对中继的卡片](#paired-answers)。这类项目上的选项按钮，会在一个小窗口中打开那台中继的页面，显示完整的卡片、已选好的你的选项以及 **Confirm**（确认）。链接本身不回答任何内容：

- 窗口出现片刻、并且你在窗口中移动指针或按下某个键之后，**Confirm** 才会变为可用，这样在另一个页面上的双击不会落到它上面。它发送的是那台中继自己的选项文本。
- 如果你在那里未登录，窗口会先显示登录框 *Sign in to <relay> to answer*，之后才显示问题。
- 回答后窗口会自行关闭，你回来时 Inbox 会更新。
- 计划卡片、带字段的卡片和多选卡片仍然使用 **Open there**。
- 在 iPhone 或 iPad 上，安装到主屏幕的 OAR 会在 Safari 中打开该窗口，而 Safari 有自己的登录状态：在 Safari 中登录另一台中继一次即可。

要登录你已配对的中继并开启它们的推送通知，请使用 **Settings → Relays → This browser on your paired relays**（设置 → 中继 → 此浏览器在已配对中继上）。

在手机上，Inbox 为单列布局，按钮占满整行宽度。

<kbd>0.9.20 新增</kbd> 你在 Inbox 中展开的折叠部分，即计划或提问的 **Details**（详情），在列表于后台更新时保持展开，直到你把它收起，或它所属的项目离开列表。会话中提问卡片上的 **Details** 也是如此。以前，每次更新都会把它们收起。

<kbd>0.9.32 新增</kbd> 这些更新也不再挪动你正在读的卡片：上方新增一个提问，或上方的某个提问被回答后移到分隔线下方，列表都不会再在你眼前移动。上方新增的提问仍会计入标题和徽标中的数量，向上滚动即可看到。在手机上，打开回答框（键盘随之弹出）时，Inbox 不再跳到别的位置或跳到末尾。

<a id="filters"></a>

### 筛选、分组与折叠 <kbd>0.9.32 新增</kbd>

列表上方的工具栏里有筛选和折叠按钮：

- **All**、**Mine** 和 **Agents**：显示谁的会话。
- **Unanswered** 隐藏过去一天内已回答或已关闭的内容。
- **This relay** 隐藏已配对中继的项目。
- 在每个中继下，各项按其会话的[分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)分开：每个分组一个小标题，按名称排序，**No group**（无分组）排在最后，每个分组都有自己的等待部分和已回答部分。如果一个中继的所有项都属于同一个分组，就没有小标题。
- **Groups ▾** 列出有项目的分组，已配对中继的分组会带上该中继的名称。勾选其中几个，就只显示这些分组；一个都不勾选时，全部显示。
- 工具栏右端的 **➖** 把每张卡片折叠成一行：显示它的类型、**urgent**（紧急）、已等待的时长、提问的第一行和会话。点击这一行会重新展开卡片，**➕** 则展开全部卡片。
- 卡片类型旁边的 **›** 只折叠这一张卡片。中继或分组标题上的 **›** 会把整个部分折叠成只剩名称和数量，例如 *3 waiting · 2 answered*。

新的提问以展开状态出现。筛选和折叠状态保存在这个浏览器中，重新加载后依然保留；0.9.32 之前选择的 **Mine** 或 **Agents** 会沿用下来。会话的 [📓 列表](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notebook-list)中也有 **Unanswered** 和 **➖**，与 Inbox 共用。

已配对中继运行 0.9.32 或更高版本后，它的各项才会按分组分开；更旧的中继会不分组地列出各项。

<a id="plan-cards"></a>

### Inbox 中的计划卡片 <kbd>0.9.20 新增</kbd>

对于每个既没有删除也没有归档的会话，Inbox 会列出它最新的、正在等你处理的[计划卡片](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。计划折叠在 **The plan**（计划）下，卡片有自己的按钮，作用与在会话中一样。在[仅计划会话](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#plan-only)上，对于会离开 plan 模式的按钮，它们会先问同样的问题。计划卡片计入 **Inbox** 徽标。

你在过去一天内处理过的计划卡片保留在分隔线下方，并写明你的选择，例如 **Chosen: Approve plan**（已选择：批准计划）。

<kbd>0.9.44 新增</kbd> 当那台中继允许这一台回答时，已配对中继的计划卡片会显示它的计划和按钮，见[已配对中继的卡片](#paired-answers)；否则只显示标题和状态，带有 **Open there**。

<a id="archived"></a>

### 已归档会话的卡片 <kbd>0.9.44 新增</kbd>

归档会话会保留它未回答的提问。会话有这样的提问时，**Archive**（归档）会先询问：

- 保留它们；
- 撤回它们：它们会关闭，不通知任何人；
- 或者取消。

用 `relay_tool` 归档会话的智能体会保留它们，并被告知保留了多少，例如 `2 unanswered cards kept`。

保留下来的卡片会离开 Inbox 及其计数。**Show cards from archived sessions** 默认关闭，它会再次列出这样的卡片，标记为 **archived session**（已归档会话），同时列出：

- 被归档撤回的卡片，只读，保留大约一周；
- 运行 0.9.44 或更高版本的已配对中继上已归档会话的卡片。

你可以像回答其他提问一样回答保留下来的提问。已归档的会话不会被唤醒，提出提问的会话会在它恢复活动后得到通知。取消归档会话会把它保留的卡片带回 Inbox。

在 0.9.44 之前，归档会取消会话的提问。只有从 0.9.44 起的归档才会保留它们：被更早的归档取消的卡片仍然是取消状态。

<a id="paired-approvals"></a>

### 已配对中继上的审批卡片 <kbd>0.9.20 新增</kbd>

已配对中继的审批卡片会说明它涉及什么，但从不显示智能体将要发送的内容。第一行写出类型，接下来一行写出中继和请求：

```text
New session · the session waits
build-box · New session requested by 'Release lead': Review server, claude-sonnet-5-5
```

其他类型有 **Loop guard**（循环保护，例如 `build-box · Loop guard: 30 prompts by 'Release lead'`）、**Write**（写入）、**Session settings**（会话设置）、**Watch**（监视）和 **Start sessions**（启动会话）。引号中的名称是提出请求的会话。智能体的提示词、回答或提问从不离开它所在的中继，卡片带有 **Open there**。<kbd>0.9.44 新增</kbd> 当那台中继允许这一台回答审批时，卡片还会有它的按钮；见[已配对中继的卡片](#paired-answers)。0.9.20 之前的中继会改为显示“An Allow / Deny card on that relay.”。<kbd>0.9.28 新增</kbd> 循环保护卡片在它自己的中继上回答，那里有它的三个选项，并且总是由那个中继自己推送。

此中继大约每 20 秒检查一次每个已配对中继，即使没有打开任何浏览器，因此 **Inbox** 徽标会在大约 20 秒内跟上。那里某一轮正在等待的卡片还可以[通知你](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired-relays)。

<kbd>0.9.17 新增</kbd> 页面加载后第一次打开 Inbox 时，它从顶部开始显示。之后再打开，它会停在你上次离开时滚动到的位置。在此之前，它会沿用被它取代的对话记录的滚动高度。

<a id="lifetime"></a>

## 提问何时结束

- 你回答或关闭了它。
- 提问的智能体用 `withdraw` 撤回了它。
- 它的会话被删除：会话中待处理的提问随之结束，不通知任何人。<kbd>0.9.44 新增</kbd> 会话被归档时，它们会保留，除非你撤回它们；参见[已归档会话的卡片](#archived)。在 0.9.44 之前，归档也会让它们结束。[压缩](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)则会把它们移到新对话中。
- 与发出该提问的中继之间的配对被移除。

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/agents-together/questions/">oar.sh/zh-cn/docs/agents-together/questions/</a> 的副本。在此处所做的更改会被覆盖。</sub>
