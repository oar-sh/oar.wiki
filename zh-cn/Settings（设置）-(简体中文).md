<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Settings) · [Deutsch](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Settings**（设置）是一个对话框，你可以在这里启用提供商、设定中继运行时的各项限制、配对中继，以及选择设备如何通知你。本页是一张速查表：每个控件一行。功能如何运作，请参阅每一行链接到的页面。

<a id="opening"></a>

## 打开方式

打开对话标题栏中的 `︙` 菜单，选择 **⚙️ Settings**（设置）。不需要先打开一个对话。在全新安装上，空白屏幕上有一个 **Open Settings**（打开设置）按钮；在还没有任何提供商就绪时，**New Chat**（新建对话）会显示 **Open Settings → Providers**（打开设置 → 提供商），这样你可以在第一次对话之前启用一个提供商。

该对话框有十一个选项卡，顺序如下：**General**（常规）、**Appearance**（外观） <kbd>0.9.26 新增</kbd>、**Providers**（提供商）、**Tools**（工具） <kbd>0.9.46 新增</kbd>、**Relays**（中继）、**Security**（安全） <kbd>0.9.27 新增</kbd>、**Browser link**（浏览器关联） <kbd>0.9.39 新增</kbd>、**Previews**（预览）、**Sharing**（分享） <kbd>0.9.11 新增</kbd>、**Notifications**（通知）和 **Bots**（机器人） <kbd>0.9.42 新增</kbd>。<kbd>0.9.42 新增</kbd> 选项卡栏在任何窗口宽度下都可以横向滚动，边缘带有渐隐效果，因此在窄窗口中或较大字号下，最后一个选项卡不再被截断。0.9.28 之前还有第九个：[**Features**（功能）](#features)。它会在你上次使用的选项卡上重新打开，**Providers** 也会停留在你上次使用的子选项卡上。两者都由浏览器记住。分享对话的只读视图中没有 Settings。

<kbd>0.9.26 新增</kbd> 网页界面的外观有了自己的选项卡 [Appearance](#appearance)，中继名称和两项重启设置位于 [Relays](#relays) 的顶部。0.9.26 之前，它们都在 **General** 上。每项设置都保留了原来的值和默认值。

<a id="stored"></a>

## 设置保存在哪里

| 存储位置 | 含义 |
|---|---|
| **中继** | 保存在中继的数据库中。适用于连接到此中继的每个浏览器。 |
| **此浏览器** | 保存在你正在使用的浏览器中。其他浏览器或设备保留各自的值。 |
| **中继，按设备** | 保存在中继上，但每台订阅了通知的设备各自单独保存。 |

只有八个控件保存在浏览器中：**Theme**（主题）、**Text scaling**（文字缩放）、<kbd>0.9.22 新增</kbd> **Expand thoughts while an agent works**（智能体工作时展开思考）、**Tool lines shown while an agent works**（智能体工作时显示的工具行数）、**Stream view: thoughts, tool calls and the reply in order**（流式视图：按顺序显示思考、工具调用和回复）、**Show Suspend host action**（显示“让主机休眠”操作）、**Jump to the end when I send a message**（发送消息时跳到末尾）和 **Messages kept per conversation for switching back**（每个对话保留的消息数，用于切回）。前六个组成 [Appearance](#appearance) 选项卡，后两个在 **General** 上。其他一切都是中继设置。

<a id="saving"></a>

## 更改如何保存

- **General**、**Appearance**、**Relays**、**Sharing** 和 **Notifications** 上的开关、滑块、下拉框和选项在你更改的那一刻就会保存。一条简短的提示或控件下方的一行文字会确认保存。
- 文本字段会在你离开字段时保存：**General** 上的 **Default CWD for new sessions**（新会话的默认工作目录），**Relays** 上的 **Relay name** 和 **Public address**（公开地址）。
- 在 **Providers** 的各个子选项卡上，文本字段和下拉框需要点击该子选项卡自己的 **Save …**（保存 …）按钮。那里的启用开关会立即保存。

<a id="general"></a>

## General（常规）

<kbd>0.9.22 新增</kbd> 该选项卡分为以下带标题的部分：**Reading**（阅读）、**Turns and tasks**（轮次与任务）、<kbd>0.9.24 新增</kbd> **Models**（模型）、<kbd>0.9.26 新增</kbd> **This computer**（此电脑）和 **Updates**（更新）。大多数行都会说明它保存在哪里：中继设置的帮助行以“A setting of this relay.”（此中继的设置。）结尾，浏览器设置的帮助行以“Saved in this browser.”（保存在此浏览器中。）结尾。

<kbd>0.9.26 新增</kbd> **Appearance** 部分已成为单独的选项卡 [Appearance](#appearance)。**Relay name**（中继名称）、**After a relay restart, tell interrupted sessions to carry on**（中继重启后，让被中断的会话继续）和 **Ask after a queued relay restart has waited**（排队的中继重启等待多久后询问）已移到 [Relays](#relays)，**This relay**（此中继）部分留下的内容现在的标题是 **This computer**。

<a id="general-reading"></a>

### Reading（阅读）

| 控件 | 类型，存储位置 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Jump to the end when I send a message** | 开关，此浏览器 | On | | <kbd>0.9.11 新增</kbd> 发送消息会把你带到对话末尾。关闭时，你会停留在正在阅读的位置。当你在上方阅读时，对话记录从不自行滚动；参见[滚动](https://github.com/oar-sh/oar/wiki/%E9%98%85%E8%AF%BB%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BD%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#scrolling)。 |
| **Messages kept per conversation for switching back** | 滑块，此浏览器 | 200 条消息 | 100 到 1,000，步长 100，然后是 *No limit* | <kbd>0.9.12 新增</kbd> 最近八个对话中，每个对话在你阅读位置周围保留多少条已加载的消息，这样[切回](https://github.com/oar-sh/oar/wiki/%E9%98%85%E8%AF%BB%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BD%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#position)时会回到那里，并带着你之前加载的较早消息。*No limit* 会保留全部消息，代价是占用页面内存。 |

<a id="general-turns"></a>

### Turns and tasks（轮次与任务）

| 控件 | 类型，存储位置 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Max turn duration**（单轮最长时长） | 滑块，中继 | 60 分钟 | 0 到 600 分钟，步长 5；0 显示为 *No limit* | 一轮最多可以运行多久，超时后中继会把它放回队列。参见[轮次与队列](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。 |
| **Background task timeout**（后台任务超时） | 滑块，中继 | 4 小时 | 0 到 600 分钟，步长 5；0 显示为 *No limit* | 回复之后，仅凭[后台工作](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#timeout)可以让会话保持活动多久。之后这些任务会被停止。参见[轮次与队列](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。 |
| **Mark a background task as quiet after**（后台任务多久无输出后标记为静默） | 滑块，中继 | 10 分钟 | 1 到 120 分钟，步长 1 | <kbd>0.9.12 新增</kbd> 正在运行的 shell 命令或 Monitor 如果这么长时间没有写入任何内容，它的行和控制台中会出现琥珀色的 `no output for N min`。参见[静默任务](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#quiet)。 |
| **Stop idle session workers after**（空闲多久后停止会话 worker） | 滑块，中继 | Never（从不） | 1 到 24 小时，步长 1 小时；超过 24 小时再一级为 *Never* | <kbd>0.9.48 新增</kbd> 停止已空闲这么长时间的会话的 worker，以释放内存；会话保留，并在下一条消息到来时唤醒。在 🧠 设置中开启了 **Keep awake**（保持唤醒）的会话，以及监视其他会话或接收中继定时提示词的会话，永远不会被停止。参见[停止空闲的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#idle-stop)。 |
| **Keep sub-agent tool output**（保留子智能体的工具输出） | 下拉框，中继 | 90 天 | 7 天、14 天、30 天、90 天、Always（永久） | 经过这么多天后，中继每天一次从已结束[子智能体](https://github.com/oar-sh/oar/wiki/%E5%AD%90%E6%99%BA%E8%83%BD%E4%BD%93-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#retention)的记录中删除工具输入和结果。思考、回复、留言以及每次调用的单行摘要会保留。 |

<a id="general-models"></a>

### Models（模型） <kbd>0.9.24 新增</kbd>

| 控件 | 类型，存储位置 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Check for new models**（检查新模型） | 开关，中继 | On | | 中继会自行向每个已开启的提供商询问其模型列表。参见[检查新模型](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#model-refresh)。 |
| **How often**（频率） | 下拉框，中继 | 每 24 小时 | 每 6 小时、每 12 小时、每 24 小时、每 3 天、每 7 天 | 提供商的列表可以保持多久不变，之后中继会再次询问。开关关闭时禁用。 |
| **Check …**（检查 …） | 每个已开启的提供商一个复选框，中继 | On | | 取消勾选时，该提供商不参与检查。每个复选框旁边显示 `Last checked …`，例如 `Last checked 3 h ago`、`Last check failed …: <error>`、`Not checked yet`，或者对缺少密钥或 CLI 的提供商显示 `Not set up`，这样的提供商在具备它们之前不会被检查。 |

新模型是否一开始就开启，按提供商在 [**Select Models**](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#new-models)（选择模型）中设置。

<a id="general-projects"></a>

### Projects（项目） <kbd>0.9.46 新增</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="OAR 设置的 General 选项卡中的 Projects 部分：New milestones 设为 Top，New slices 设为 Bottom，下方是说明新里程碑或切片放在哪里的帮助文字"></picture></a>

| 控件 | 类型，存储位置 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **New milestones**（新建里程碑） | 下拉框，中继 | Bottom | Bottom、Top | 里程碑在没有指定位置就被添加时，放进项目列表的哪个位置：从项目页面、由智能体或由流水线。 |
| **New slices**（新建切片） | 下拉框，中继 | Bottom | Bottom、Top | 对里程碑中的新切片同理。 |

智能体指定的位置（`after`）始终优先；移动到另一个里程碑的切片仍然排在最后，导入会保留它读取到的顺序。当前里程碑和智能体拿到的下一个切片都跟随列表，所以设为 Top 时，一个新里程碑会成为当前里程碑。对于保存在另一台中继上的项目，以那台中继的设置为准。参见[在项目页面上更改项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#edit)。

<a id="general-computer"></a>

### This computer（此电脑）

| 控件 | 类型，存储位置 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Default CWD for new sessions** | 文本，中继 | 空（中继的工作区根目录） | 中继所在机器上的文件夹路径 | 当你没有选择工作目录时，新会话启动所在的工作目录。参见[开始对话](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。 |
| **Autostart (Windows)**（自启动，Windows） | 三个选项，中继 | Off | Off；At sign-in（登录时）— visible terminal after you log on；At system startup（开机时）— headless, no logon needed | 自动启动中继。只有当中继运行在 Windows 上时才显示（一组单选按钮；在其他系统上隐藏）。切换到 *At system startup* 或从它切换走时，需要在那台电脑上进行一次管理员确认；拒绝确认则不会有任何改变。<kbd>0.9.15 新增</kbd> 规则与 [`oar autostart`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#autostart) 相同：不是 OAR 创建的条目（手动编辑过的开机任务或启动器、别人创建的任务、手动创建的 Startup 条目）绝不会被删除或替换，被它挡住的切换会被拒绝并说明原因；`oar autostart <mode> --replace` 会替换它，并保留一份副本。参见[自启动](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows)。 |
| **Windows helper (koffi)**（Windows 辅助组件，koffi） | 状态行 | | | <kbd>0.9.24 新增</kbd> 仅限 Windows：koffi 的状态，中继的[锁检查](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#lock)会按需下载它；安装失败后提供 **Retry**（重试）。参见[智能体 SDK 行](#agent-sdk-rows)。 |

<a id="general-updates"></a>

### Updates（更新）

| 控件 | 类型，存储位置 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Check for updates automatically**（自动检查更新） | 开关，中继 | Off | | 开启时，中继大约每天两次[向 oar.sh 查询](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#check)最新版本。关闭时，OAR 不会发送任何内容。当中继环境中设置了 `OAR_NO_UPDATE_CHECK` 时会被锁定。 |
| **Check for updates**（检查更新） | 按钮 | | | 立即检查，无论开关如何设置。旁边的一行显示上次检查的时间。设置了 `OAR_NO_UPDATE_CHECK` 时禁用。 |
| **Update**（更新） | 按钮 | | | 发现较新版本时出现，并附有 **release notes**（发布说明）链接。用 npm 安装新版本，并在没有轮次运行时重启中继（[更新 OAR](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#web)）。只在 npm 全局安装中显示；git 检出则会显示一条提示，让你 pull 并重启。 |
| **Dismiss**（关闭） | 按钮 | | | 隐藏已发现的版本，直到出现更新的版本。关键更新不提供此按钮。 |
| **Cancel update**（取消更新） | 按钮 | | | 在更新安装期间出现。停止更新。下方会展开 **Update log**（更新日志）。 |

更新之后，会有一行显示 `Updated to <version>.`，或者说明更新没有生效；**Dismiss** 会清除这一行。更新按钮在终端中的对应命令是 [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#update)。

自动压缩窗口不在这里。它属于每个对话；参见[压缩](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#window)。

<a id="appearance"></a>

## Appearance（外观） <kbd>0.9.26 新增</kbd>

网页界面在这台设备上的外观，以及正在运行的一轮如何显示。该选项卡开头有一行 *These settings are kept in this browser; other devices keep their own.*（这些设置保存在此浏览器中；其他设备保留各自的设置。）

<a href="https://oar.sh/assets/shots/settings-appearance.zh-cn.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.zh-cn.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.zh-cn.light.png?v=0.9.46" alt="OAR 设置的 Appearance 标签页：Theme 为 Dark，Text scaling 为 100%，Expand thoughts while an agent works 已开启，Tool lines shown while an agent works 为 50 行，Stream view 已关闭，Show Suspend host action 已开启"></picture></a>

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Theme** | 下拉框 | Dark（深色） | Dark、Light（浅色） | 网页界面的配色（[外观](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%82%E4%B8%8E%E9%94%AE%E7%9B%98-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#theme)）。也会设置已安装应用的图标和工具栏颜色。 |
| **Text scaling** | 下拉框 | 100% | 50% 到 150%，步长 10% | <kbd>0.9.21 新增</kbd> [缩放整个界面](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%82%E4%B8%8E%E9%94%AE%E7%9B%98-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#text-size)：文字、按钮、间距、菜单和对话框。按住 Ctrl（或 Cmd）滚动鼠标滚轮，或双指捏合，也能在同样的 50% 到 150% 范围内更改它；此时下拉框会显示中间值。 |
| **Expand thoughts while an agent works** | 开关 | On（开启） | | <kbd>0.9.22 新增</kbd> 在实时的一轮、子智能体气泡和子智能体查看器中展开思考。关闭时，思考一开始是折叠的。你手动折叠或展开的思考会保持原样。**🧠** 对话框中也有同样的选项，名为 **💭 Thoughts**（思考）。参见[智能体工作时的思考](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#thoughts)。 |
| **Tool lines shown while an agent works** | 滑块 | 50 行 | 10 到 500 行，步长 10，然后是 *No limit*（无上限） | <kbd>0.9.22 新增</kbd> 按智能体计算：主智能体和每个子智能体在实时气泡中各自保留这么多条最新的工具行。中继为每个智能体最多保留 500 行。参见[工具行](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tool-lines)。 |
| **Stream view: thoughts, tool calls and the reply in order** | 开关 | Off（关闭） | | <kbd>0.9.22 新增</kbd> 把一轮的思考和工具调用按发生的顺序显示为一个列表，回复放在最后。0.9.22 之前记录的轮次保持分组布局。**🧠** 对话框中也有同样的选项，名为 **🧵 Stream view**（流式视图）。参见[流式视图](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stream-view)。 |
| **Show Suspend host action** | 开关 | On | | 在 `︙` 菜单中显示或隐藏 **💤 Suspend host**（让主机休眠）（[让主机休眠](https://github.com/oar-sh/oar/wiki/%E8%AE%A9%E4%B8%BB%E6%9C%BA%E4%BC%91%E7%9C%A0-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#entry)）。无论中继运行在什么系统上，该菜单项默认都会显示，也不会为你自动隐藏：该操作只有在中继运行于 Windows 时才有效，在其他系统上，它的窗口会显示“Host suspend is only available when the relay runs on Windows.”（仅当中继在 Windows 上运行时才可使主机睡眠。），并且只有一个 **Close**（关闭）按钮。在这样的中继上请关闭此开关。 |

<a id="providers"></a>

## Providers（提供商）

每个提供商一个子选项卡，顺序如下：**Copilot**、**OpenAI**、**Claude**、**Claude API** <kbd>0.9.18 新增</kbd>、**Claude Cloud**、**Grok**、**Cursor**、**DeepSeek** <kbd>0.9.17 新增</kbd>。每个提供商的页面会深入说明其控件。[提供商](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switching-on)说明了如何启用它们。

这些子选项卡上的所有控件都保存在中继上。

<a id="agent-sdk-rows"></a>

### 智能体 SDK 行 <kbd>0.9.24 新增</kbd>

**Claude**、**Claude API** 和 **DeepSeek** 子选项卡有一行 **Claude Agent SDK**，**Cursor** 子选项卡有一行 **Cursor SDK**。它们显示中继为该提供商下载的 SDK；参见[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks)。三个 Claude 行显示的是同一个 SDK。

| 状态 | 按钮 | 说明 |
|---|---|---|
| **Not installed**（未安装） | **Install**（安装） | 当你设置该提供商时，或在它的第一次对话时，中继也会安装它 |
| **Installing…**（正在安装…） | **Cancel**（取消） | 当另一个中继或 `oar sdk install` 在同一个 SDK 文件夹上安装它时，显示 **Installing by another OAR process (pid …)…**（另一个 OAR 进程正在安装，pid …） |
| **Installed**（已安装） | **Reinstall**（重新安装） | |
| **Install failed**（安装失败） | **Retry** | 错误信息；网络故障后还会显示 `Next automatic retry at <time>.` |
| **Not available on this platform**（此平台不可用） | 无 | 厂商没有适用于中继主机的构建；从不重试 |

在状态之后，这一行会写出本版本固定的版本和已安装的版本，例如 `Installed · pinned 1.3.1 · installed 1.3.1`。下方会展开一个 **Install log**（安装日志），显示 npm 的输出。<kbd>0.9.27 新增</kbd> **Reinstall** 失败时，会在该行下方说明：`Reinstall failed: <reason>.
<folder> stays in use.`，该行保持为 **Installed**，并展开安装日志。**General** 下的 **Windows helper (koffi)** 行工作方式相同，但没有 **Reinstall**。

<a id="copilot"></a>

### Copilot

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Enable GitHub Copilot**（启用 GitHub Copilot） <kbd>0.9.30 新增</kbd> | 开关 | 开启；新中继：首次启动时已安装 Copilot CLI 且它已运行过一次则开启 | | 在 **New Chat**、模型列表和 **Check Usage** 中提供 Copilot。关闭时，Copilot 对话保留其历史记录，但不接受消息。参见[开启和关闭 Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)。 |
| **GitHub Copilot CLI** | 带按钮的状态行 | | **Install**、**Update**、**Cancel**、**Dismiss** | 显示是否[找到](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#finding)了该 CLI、它的版本以及它的位置。<kbd>0.9.28 新增</kbd> 缺失时显示 **Install**，已存在时显示 **Update**，每次都会先请你确认，确认框会写明要运行的命令；输出会以 **Install log** 的形式展开。参见[从设置安装和更新 CLI](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)。 |

0.9.28 之前，该子选项卡还有 **Copilot engine**（Copilot 引擎）和 **Save Copilot settings**（保存 Copilot 设置）；现在 Copilot 只运行在一个 worker 上。参见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#removed)。

<a id="openai"></a>

### OpenAI

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI*（需要 GitHub Copilot CLI） <kbd>0.9.30 新增</kbd> | 带 **Install** 的状态行 | | 缺少 Copilot CLI 时显示 | OpenAI 对话在 Copilot CLI 的 worker 中运行，因此需要该 CLI，但不需要 Copilot 登录，也不需要 Copilot 的开关。**Install** 的作用与 [Copilot 子选项卡](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install)上的相同。 |
| **OpenAI API key**（OpenAI API 密钥） | 密码字段 | 空 | | 你的密钥。留空则保留已保存的密钥。 |
| **Enable OpenAI API key for New Chat model selection**（在新建对话的模型选择中启用 OpenAI API 密钥） | 开关 | 首次保存后开启 | 保存密钥之前不可用 | 在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#provider) 中提供 OpenAI 和 [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image)。 |
| **Base URL**（基础 URL） | 文本 | `https://api.openai.com/v1` | 可选 | [另一个](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#base-url)兼容 OpenAI 的端点。 |
| **Save OpenAI settings**（保存 OpenAI 设置） | 按钮 | | | 保存这些字段，并读取端点的模型列表。 |
| Key status（密钥状态） <kbd>0.9.46 新增</kbd> | 状态行 | | | 密钥是否有效：在用它发起一次调用之前是 *saved, not tested yet*（已保存，尚未测试），之后则是上一次真实调用的结果（模型列表、图片轮次或流水线的音频步骤），失败时还会带上 OpenAI 的错误，但绝不显示密钥的任何部分。新的密钥或基础 URL 会再次变为未测试。 |
| **Remove saved key**（删除已保存的密钥） | 按钮 | | | 确认后删除密钥并停用 OpenAI。只要有 OpenAI 对话含有消息，就会被拒绝。<kbd>0.9.24 新增</kbd> 哪些模型曾经开启会被保留，供以后添加的密钥使用。 |
| **Daily image cap (USD)**（每日图片上限，美元） <kbd>0.9.25 新增</kbd> | 数字 | 5 | 0，或 <kbd>0.9.46 新增</kbd> 0.01 到 10,000，最多两位小数；0 表示无上限 | 图片轮次每天在此中继上最多可花费的金额，按中继时间计，包括估算。今天的花费达到该值后，新的图片轮次会被拒绝。参见[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#daily-cap)。 |
| **Save cap**（保存上限） <kbd>0.9.25 新增</kbd> | 按钮 | | | 保存上限：显示 `Daily image cap saved: USD 5.00.`，设为 0 时显示 `Daily image cap off: image turns are not stopped by spend.` |
| 今天的花费 <kbd>0.9.25 新增</kbd> | 状态行 | | | 今天相对上限的花费以及本月的花费，例如 `Today USD 1.20 of 5.00 · this month USD 7.80`；从 80% 起为琥珀色，达到上限时为红色。 |
| **Allow past the cap for today**（今天允许超出上限） <kbd>0.9.25 新增</kbd> | 按钮 | | 有上限且今天未放行时显示；达到上限后为 **Allow for today**（今天允许） | 允许图片轮次超出上限运行，直到中继时间的午夜。 |
| **Stop allowing**（停止允许） <kbd>0.9.25 新增</kbd> | 按钮 | | 今天放行期间只显示这一个按钮 | 图片轮次重新在达到上限时停止。今天放行期间，即使超出上限，花费那一行也保持琥珀色。 |
| **Daily audio cap (USD)**（每日音频上限，美元） <kbd>0.9.46 新增</kbd> | 带 **Save cap**（保存上限）的数字 | 2 | 0，或 0.01 到 10,000，最多两位小数；0 表示无上限 | 流水线的[音频步骤](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#audio)每天在此中继上最多可花费的金额，按中继时间计，包括估算。超过它后，音频步骤会失败，直到午夜或直到你为今天放行更多。它有自己的 *Today USD x of y* 行和 **Allow past the cap for today**，与图片上限一样。 |
| **Image presets**（图片预设） <kbd>0.9.25 新增</kbd> | 列表 | 五个内置预设 | 你自己的最多 30 个 | 图片对话和智能体可以指定的[预设](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-presets)。你自己的预设带有 **Delete**（删除）；它们是在图片对话的 ⚙ 设置中用 **Save as preset…**（另存为预设…）保存的。 |

0.9.43 之前，这个子选项卡还有设置默认模型的 **OpenAI model ID**（OpenAI 模型 ID）。<kbd>0.9.43 新增</kbd> 没有哪个提供商有默认模型：对话以你指定的[模型](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#sources)开始。

参见 [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)。

<a id="claude"></a>

### Claude

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Claude Code CLI** | 状态行 | | | 显示该 CLI 的状态。根据状态需要，会出现 **Install**、**Update**、**Switch to native installer**（切换到原生安装程序）、**Cancel** 和 **Dismiss** 按钮；还会展开 **Install log**。 |
| **Claude Agent SDK** | 状态行 | | | <kbd>0.9.24 新增</kbd> Claude 对话运行所用的 SDK。参见[智能体 SDK 行](#agent-sdk-rows)。 |
| **Relogin**（重新登录） | 按钮 | | | 从浏览器开始[登录](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#relogin) Claude 账户：打开登录页面，把代码粘贴到 **Paste the code from claude.ai**（粘贴来自 claude.ai 的代码）字段中，然后点击 **Submit code**（提交代码）。**Copy link**（复制链接）和 **Cancel** 位于同一区域。 |
| **Logout**（退出登录） | 按钮 | | | 确认后让中继主机[退出](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#logout) Claude 登录。 |
| **Enable Claude for New Chat model selection**（在新建对话的模型选择中启用 Claude） | 开关 | Off | | 在 **New Chat** 中提供 Claude。立即生效。 |
| **Commit attribution**（提交署名） | 下拉框 | OAR | OAR——Co-authored-by: Open Agent Relay (model)；Vanilla（原版）——Claude Code 自己的署名；Off——不署名 | Claude 所做的[提交和拉取请求](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#attribution)如何注明作者。 |
| **Claude background command limit**（Claude 后台命令上限） <kbd>0.9.12 新增</kbd> | 滑块 | 2 小时 | 30 分钟到 8 小时，步长 30 分钟 | 当 Claude 没有给命令设置自己的超时时，Claude 在后台运行的命令最多可以运行多久，之后 Claude Code 会停止它。<kbd>0.9.17 新增</kbd> 它也适用于 DeepSeek 对话（它们同样运行 Claude Code），<kbd>0.9.18 新增</kbd> 以及 Claude API 对话。参见[后台命令上限](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#background-limit)。 |
| **Save Claude settings**（保存 Claude 设置） | 按钮 | | | 保存署名和后台命令上限。 |

0.9.43 之前，这个子选项卡还有 **Claude model ID**（Claude 模型 ID）。

参见 [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup) 及其 [CLI 行](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#cli)。

<a id="claude-api"></a>

### Claude API <kbd>0.9.18 新增</kbd>

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Claude Agent SDK** | 状态行 | | | <kbd>0.9.24 新增</kbd> Claude API 对话运行所用的 SDK，与 **Claude** 子选项卡上的相同。参见[智能体 SDK 行](#agent-sdk-rows)。 |
| **Enable Claude API for New Chat and the billing switch**（在新建对话和计费开关中启用 Claude API） | 开关 | 首次保存后开启 | 保存密钥之前不可用 | 在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#provider) 中提供 Claude API，并在 Claude 对话中提供[计费切换](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch-billing)。立即生效。 |
| **Claude API** 下的密钥字段（*Claude Console API key…*） | 密码字段 | 空 | | 你的密钥。保存在中继上，从不发送给浏览器。保存密钥后，该字段显示 *Saved API key (enter to replace)*（已保存的 API 密钥，输入以替换）；留空则保留已保存的密钥。 |
| **Monthly cap in US dollars (optional)**（每月上限，美元，可选） | 数字 | 空，即 *No cap*（无上限） | 0.01 到 1,000,000 | 本月估算花费达到该值后，拒绝在该密钥上开始新的轮次。参见[每月上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#monthly-cap)。 |
| **Save Claude API settings**（保存 Claude API 设置） | 按钮 | | | 保存这些字段。新密钥会读取该密钥可以使用的模型。 |
| **Refresh models**（刷新模型） | 按钮 | | | 再次询问 Anthropic 该密钥可以使用哪些模型。 |
| **Remove saved key** | 按钮 | | | 确认后删除密钥并停用 Claude API。只要有 Claude API 对话含有消息或排队中的消息，就会被拒绝。<kbd>0.9.24 新增</kbd> 哪些模型曾经开启会被保留，供以后添加的密钥使用。 |
| **Claude tab**（Claude 选项卡） | 按钮 | | | 打开 **Claude** 子选项卡。提交署名、后台命令上限、推理强度等级和压缩窗口与 Claude 共用，在那里设置。 |

0.9.43 之前，这个子选项卡还有 **Default model**（默认模型）。

参见 [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#api-key)。

<a id="claude-cloud"></a>

### Claude Cloud

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat**（在新建对话中启用 Claude Cloud） | 开关 | Off | 主机没有 Claude 登录时会被拒绝 | 在 **New Chat** 中提供 Claude Cloud，并在 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#claude-cloud)（查看用量）中开启实时账户数据。 |
| **Claude login**（Claude 登录） | 按钮 | | | 跳转到 **Claude** 子选项卡，在那里更改登录。设置加载完成后与账户行一起显示。 |
| **Cloud environment**（云端环境） | 下拉框 | 账户中第一个活动的环境，在你启用 Claude Cloud 时保存 | 账户中的环境，显示为名称和 id | 新的云端会话[运行所在](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#start)的环境。 |
| **Save Claude Cloud settings**（保存 Claude Cloud 设置） | 按钮 | | | 保存环境。 |
| **Open claude.ai/code**（打开 claude.ai/code） | 链接 | | | 在新标签页中打开 claude.ai/code。 |

0.9.43 之前，这个子选项卡还有 **Default model**（默认模型）。

参见 [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)。

<a id="grok"></a>

### Grok

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Grok CLI** | 状态行 | | | 显示该 CLI 的状态，并根据状态需要显示 **Install**、**Update**、**Switch to native installer**、**Cancel** 和 **Dismiss**。 |
| **Sign in**（登录） | 按钮 | | | 在中继主机上开始[设备码登录](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#login)。该区域会显示一个链接、**Copy link**、需要确认的代码以及 **Cancel**。 |
| **Sign out**（退出登录） | 按钮 | | | 确认后让中继主机[退出](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#logout) Grok 登录。 |
| **xAI API key**（xAI API 密钥） | 密码字段 | 空 | 8 到 512 个可打印的 ASCII 字符，不含空格 | <kbd>0.9.41 新增</kbd> 用于 Grok 对话的 [xAI API 密钥](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#api-key)，先于 `XAI_API_KEY` 和 `grok login` 使用。**Save key**（保存密钥）保存它；**Remove saved key**（删除已保存的密钥）在保存了密钥后出现，会先询问。密钥留在中继上，永远不会再显示出来；输入框下方的一行说明是否保存了密钥，以及正在使用哪种凭据。保存另一个密钥或删除它，会让正在运行的 Grok 对话在下一条消息时重启。 |
| **Enable Grok for New Chat model selection**（在新建对话的模型选择中启用 Grok） | 开关 | Off | | 在 **New Chat** 中提供 Grok。立即生效。 |
| **Monthly allowance (USD)**（每月额度，USD） | 数字 | 空 | 0 或以上，精确到美分 | 你的每月预算，用于 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#grok) 中估算剩余额度的计量条。 |
| **Billing resets on day of month**（每月计费重置日） | 数字 | 1 | 1 到 31 | 计费周期开始的日期。 |
| **Save allowances**（保存额度） | 按钮 | | | 保存这两个字段。 |
| **Reset tracked spend**（重置已记录的花费） | 按钮 | | | 确认后清除本周期已统计的花费。更换套餐或账户后使用。 |

0.9.43 之前，这个子选项卡还有 **Grok model ID**（Grok 模型 ID）和 **Save Grok settings**（保存 Grok 设置）。

参见 [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup) 及其[额度](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allowance)。

<a id="cursor"></a>

### Cursor

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Cursor SDK** | 状态行 | | | <kbd>0.9.24 新增</kbd> Cursor 对话运行所用的 SDK。参见[智能体 SDK 行](#agent-sdk-rows)。 |
| **Cursor API key**（Cursor API 密钥） | 密码字段 | 空 | | 你的密钥。保存在中继上，从不发送给浏览器。留空则保留已保存的密钥。 |
| **Enable Cursor for New Chat model selection**（在新建对话的模型选择中启用 Cursor） | 开关 | 首次保存后开启 | 保存密钥之前不可用 | 在 **New Chat** 中提供 Cursor。 |
| **Save Cursor settings**（保存 Cursor 设置） | 按钮 | | | 保存密钥，并读取该密钥可以使用的模型。 |
| **Remove saved key** | 按钮 | | | 确认后删除密钥并停用 Cursor。只要有 Cursor 对话含有消息，就会被拒绝。<kbd>0.9.24 新增</kbd> 哪些模型曾经开启会被保留，供以后添加的密钥使用。 |
| **Cursor Models pool (USD)**（Cursor Models 额度池，USD） | 数字 | 空 | 0 或以上，精确到美分 | Cursor Models 额度池的每月额度。 |
| **Other Models pool (USD)**（Other Models 额度池，USD） | 数字 | 空 | 0 或以上，精确到美分 | Other Models 额度池的每月额度。 |
| **Billing resets on day of month** | 数字 | 1 | 1 到 31 | 计费周期开始的日期。 |
| **Save allowances** | 按钮 | | | 保存这三个字段。 |
| **Reset tracked spend** | 按钮 | | | 确认后重新设定统计基准。更换套餐或账户后使用。 |
| **Dashboard session token (live plan bars)**（控制台会话令牌，实时套餐进度条） | 密码字段 | 空，或在主机上找到的值 | | `WorkosCursorSessionToken` Cookie 的值。解锁 [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#cursor) 中实时的 *Included in plan*（套餐内含）进度条。 |
| **Save token**（保存令牌） / **Remove**（移除） | 按钮 | | | 保存令牌，或确认后删除它。 |

0.9.43 之前，这个子选项卡还有 **Cursor model ID**（Cursor 模型 ID）。

参见 [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup) 及其[用量](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#usage)。

<a id="deepseek"></a>

### DeepSeek <kbd>0.9.17 新增</kbd>

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Claude Agent SDK** | 状态行 | | | <kbd>0.9.24 新增</kbd> DeepSeek 对话运行所用的 SDK，与 **Claude** 子选项卡上的相同。参见[智能体 SDK 行](#agent-sdk-rows)。 |
| **Enable DeepSeek for New Chat model selection**（在新建对话的模型选择中启用 DeepSeek） | 开关 | 首次保存后开启 | 保存密钥之前不可用 | 在 [**New Chat**](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#provider) 中提供 DeepSeek。立即生效。 |
| **DeepSeek** 下的密钥字段（*DeepSeek API key…*） | 密码字段 | 空 | | 你的密钥。保存在中继上，从不发送给浏览器。保存密钥后，该字段显示 *Saved API key (enter to replace)*；留空则保留该密钥。参见 [API 密钥](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#api-key)。 |
| **Commit attribution** | 下拉框 | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)*；*Off: no attribution*（关闭：不署名） | 在 DeepSeek 对话中所做的提交如何注明作者。 |
| **Monthly budget (optional)**（每月预算，可选） | 数字 | 空 | 0 或以上，精确到美分；留空或 0 表示不设预算 | [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#deepseek) 卡片用来衡量本日历月（UTC）估算花费的预算。参见[每月预算](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#monthly-budget)。 |
| **Budget currency**（预算币种） | 下拉框 | 新预算为 USD ($) | USD ($)；CNY (¥)；The balance's currency (may change)（余额币种，可能会变） | 每月预算的币种。 |
| **Starting balance (optional)**（初始余额，可选） | 数字 | 空 | 0 或以上，精确到美分；留空或 0 表示从中继看到的最近一次充值后的余额开始计算 | 卡片的余额条开始计算的金额，以余额的币种计，例如你的第一次充值。保存时会读取余额。之后的充值会替换它；此时该选项卡会提示它已不再使用，直到你再次输入金额。参见[初始余额](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#starting-balance)。 |
| **Advanced → Base URL**（高级 → 基础 URL） | URL | 空：`https://api.deepseek.com` | `https://`，或仅限本机的 `http://`；不能包含用户名、密码、查询参数或片段 | DeepSeek API 的另一个地址，例如代理。密钥会发送到那里，不会发送到别处。 |
| **Save DeepSeek settings**（保存 DeepSeek 设置） | 按钮 | | | 保存这些字段。新的密钥或基础 URL 会读取 DeepSeek 列出的模型。 |
| **Remove saved key** | 按钮 | | | 确认后删除密钥并停用 DeepSeek。只要有 DeepSeek 对话含有消息或排队中的消息，就会被拒绝。<kbd>0.9.24 新增</kbd> 哪些模型曾经开启会被保留，供以后添加的密钥使用。 |
| **Import usage export**（导入用量导出文件） | 两个文件字段 **Amount file**（金额文件）和 **Cost file**（费用文件），以及一个按钮 | | DeepSeek 用量导出中的两个 CSV 文件 | 为用量卡片中所涵盖的日期导入 DeepSeek 自己的数据。下方的一行会说明导入了什么。参见[导入用量导出文件](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#import-usage-export)。 |

0.9.43 之前，这个子选项卡还有 **Default model**（默认模型）。

参见 [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="tools"></a>

## Tools（工具） <kbd>0.9.46 新增</kbd>

新会话获得哪些工具：OAR 自己的工具（`relay_tool` 和 `preview`）以及 CLI 内置工具的种类：**Shell**、**Edit files**（编辑文件）、**Read files**（读取文件）、**Web**（网络）、**Sub-agents**（子智能体）、**Skills**（技能）。一张表格中每个工具一行，**Global**（全局）一列，以及每个已设置好的提供商一列（Claude、Claude API、DeepSeek、Copilot、Cursor、Grok）；提供商的单元格为 **On**（开启）、**Off**（关闭）或 **Global**（跟随全局列），在该提供商的内置工具无法切换处显示 **—**。Claude Cloud 和 OpenAI 图片会话没有 OAR 工具，因此没有工具选择。保存在中继上。

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="OAR 设置的 Tools 选项卡：一张表格，行是 relay_tool、preview、Shell、Edit files、Read files、Web、Sub-agents 和 Skills，列是 Global、Claude、Claude API、DeepSeek、Copilot、Cursor 和 Grok；DeepSeek 的 Shell 设为 Off，Grok 的内置工具和 Cursor 的 Skills 显示为短横线，每个提供商下方有一个 Apply 按钮，最下方是 Set all sessions to default"></picture></a>

- **更改适用于新会话。** 会话会保留创建它时所用的工具。**Set all sessions to default**（将所有会话设为默认值），以及 **Apply to <provider> sessions**（应用到 <提供商> 会话），会把已打开的会话设为这些默认值，先有一个说明会更改多少的确认；正在运行的轮次会保留它们的工具直到结束。
- [Providers](#providers) 下每个提供商的子选项卡都会说明新会话获得什么，例如 *Tools for new sessions: built-in tools on*。
- 单个会话的工具在它的 🧠 对话框中的 **🧰 Tools**（工具）标签页中切换；参见[上下文窗口](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tools)。
- 中继会拒绝关闭了 `relay_tool` 和 `preview` 的会话对它们的调用（403 `TOOL_DISABLED`）；所有者的调用不受影响。Claude、Claude API 和 DeepSeek 会话还会向智能体隐藏被关闭的工具；当选择变化时，它们的 CLI 会重启一次并恢复。
- **Copilot、Cursor 和 Grok** 也会从同一会话的下一轮开始省略被关闭的工具。Copilot 会省略被关闭种类中的内置工具，并拒绝它们的调用。Cursor 会把它们移出智能体的工具集；它的子智能体保留自己的工具，除非 **Sub-agents** 也被关闭，那里的 **Skills** 无法切换；它的图片生成计入 **Edit files**，因为它把图片写进了工作区。Grok 自己的内置工具无法切换；它的 `relay_tool` 和 `preview` 可以。
- **智能体** 可以用 `relay_tool` 设置会话的工具，但绝不超过这些默认值；参见[会话的工具](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#session-tools)。
- **一种选择，而不是沙盒。** 中继强制执行上面的开关；**Shell** 开启的会话仍能用命令完成许多相同的工作。参见[这些防护的局限](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#not-closed)。

<a id="relays"></a>

## Relays（中继）

此中继自身的设置、与其他 OAR 中继配对，以及智能体可以跨中继做什么。所有控件都保存在中继上。<kbd>0.9.26 新增</kbd> 该选项卡以此中继的名称和地址以及两项重启设置开头。

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Relay name** | 文本 | 空 | 最多 60 个字符 | [已安装应用](https://github.com/oar-sh/oar/wiki/%E5%B0%86-OAR-%E5%AE%89%E8%A3%85%E4%B8%BA%E5%BA%94%E7%94%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#name)在每台设备上的名称，也是[已配对的中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#identity)识别此中继所用的名称。为空时，应用名为 `OAR`，已配对的中继看到的是机器的主机名。<kbd>0.9.26 新增</kbd> 空字段会以这个主机名作为占位文字，以前显示的是 `OAR`；在另一台设备上所做的重命名会显示在已打开的 Settings 中，无需重新打开。离开字段时保存；清空即可重置。 |
| **Public address** | 文本 | 空；字段的占位文字会显示你当前打开的页面的地址，除非它是 `localhost` | 一个 `https://` 地址（普通 `http://` 仅限环回地址和私有网络） | 其他中继如何访问此中继。离开字段时保存。**Also add this relay there**（同时在对方添加此中继）需要它；如果你添加中继时它仍为空，则会保存你进行配对时所在页面的地址。参见[远程中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#identity)。 |
| **After a relay restart, tell interrupted sessions to carry on** | 开关 | Off | | <kbd>0.9.13 新增</kbd> 如果某个会话的一轮被中继重启彻底中断，中继恢复后会给它发送一条留言，请智能体检查自己之前在做什么并继续。你的消息绝不会被再次发送；空闲、已归档和已暂停的会话什么也收不到。参见[让被中断的会话继续](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#carry-on)。 |
| **Ask after a queued relay restart has waited** | 下拉框 | 30 分钟 | 5 分钟、10 分钟、15 分钟、30 分钟、1 小时、2 小时、4 小时、No limit | <kbd>0.9.13 新增</kbd> 排队的中继重启会等待正在运行的轮次结束，并在此期间暂缓新消息。等待这么久之后，横幅会询问是立即重启、继续等待还是取消；有轮次在运行时它从不重启，而轮次一结束仍会立即重启。*No limit* 会一直等到轮次结束。参见[等待时间较长时](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#max-wait)。 |
| **Accept prompts from other relays' agents**（接受其他中继上智能体的提示词） | 开关 | On | | 关闭时，已配对中继上的智能体仍可读取此处的会话，但不能发送提示词、启动会话、回答提问或停止轮次。参见[远程中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#inbound)。 |
| **Agents may start and use sessions on this relay**（智能体可以在此中继上启动和使用会话） | 开关 | Off | | 允许智能体用 `relay_tool` 工具在此中继上启动和使用其他会话。对话中第一次这样做时会请求你的[批准](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#approval)。中继返回其设置后才显示。参见[智能体会话](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)。 |
| **Longest wait per tool call**（每次工具调用的最长等待） | 滑块 | 10 分钟 | 2 到 60 分钟，步长 1 分钟 | 智能体在一次调用中最多可以[等待一个会话](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#waiting)多久，无论是在此中继还是在已配对的中继上。无论上面的开关是否开启都有效。开关旁边的说明会写明每个对话最多可以同时有多少个会话在工作。 |
| **Loop guard**（循环保护） | 数字 | 30（*Ask after 30 prompts*，30 条提示词后询问） | 0，或 10 到 500，步长 10；0 即 *Never ask*（从不询问） | <kbd>0.9.28 新增</kbd> 一个对话的智能体在你没有发消息的情况下，最多可以向其他智能体（在此中继或已配对的中继上）发送多少条提示词，超过后下一条会先询问你。更改立即生效。无论上面的开关是否开启都有效。参见[循环保护](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard-setting)。 |
| **Loop guard off for:**（已关闭循环保护的对话） | 列表 | 空 | | <kbd>0.9.28 新增</kbd> 你在循环保护卡片上回答了 **Allow for this session**（在此会话中始终允许）的对话，每个都带有 **Revoke**（撤销），它会让循环保护在那里重新询问。 |
| **Agent rights: Create session groups**（智能体权限：创建会话分组） | 两个选项 | Ask（询问） | Ask、Always allow（始终允许） | <kbd>0.9.34 新增</kbd> 智能体启动或移动会话时，是否可以创建一个还不存在的会话分组。**Ask** 会在智能体这一轮上显示一张卡片（**Allow once**、**Allow for this session**、**Always allow**、**No**）；**Always allow** 让此中继上的每个智能体都可以不经询问这样做。参见[智能体与会话分组](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#groups)。 |
| **Create session groups allowed for:**（已允许创建会话分组的会话） | 列表 | 空 | | <kbd>0.9.34 新增</kbd> 你在那张卡片上回答了 **Allow for this session** 的会话，最新的在前，每个都带有 **Revoke**，它会让卡片在那里重新询问。这样的会话随其对话结束：在对话被归档或删除时。 |
| **Agent rights: Create projects**（智能体权限：创建项目） | 两个选项 | Ask | Ask、Always allow | <kbd>0.9.35 新增</kbd> 智能体是否可以在此中继上创建项目。**Ask** 会在智能体这一轮上显示一张卡片；**Always allow** 让此中继上的每个智能体都可以不经询问这样做。 下方列出你回答了 **Allow for this session** 的会话，最新的在前，每个都带有 **Revoke**。参见[需要你许可的事项](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rights)。 |
| **Agent rights: Plan milestones and slices**（智能体权限：规划里程碑和切片） | 两个选项 | Ask | Ask、Always allow | <kbd>0.9.35 新增</kbd> 智能体是否可以规划项目：更改其名称或目标，添加、重新排序和丢弃其里程碑和切片，找回已丢弃的切片，以及更改切片的备注；<kbd>0.9.45 新增</kbd> 还包括用表头中的 `project:` 把流水线关联到项目，参见[把运行镜像到项目](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#project)。**Ask** 和 **Always allow** 的作用同上。 下方列出你回答了 **Allow for this session** 的会话，最新的在前，每个都带有 **Revoke**。参见[需要你许可的事项](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rights)。 |
| **Agent rights: Close, park and unpark milestones**（智能体权限：关闭、搁置和取消搁置里程碑） | 两个选项 | Ask | Ask、Always allow | <kbd>0.9.35 新增</kbd> 智能体是否可以关闭里程碑，<kbd>0.9.36 新增</kbd> 以及搁置和取消搁置里程碑。0.9.36 之前它叫 **Close milestones**（关闭里程碑）。**Ask** 和 **Always allow** 的作用同上。 下方列出你回答了 **Allow for this session** 的会话，最新的在前，每个都带有 **Revoke**。参见[需要你许可的事项](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rights)。 |
| **Agent rights: Create pipelines**（智能体权限：创建流水线） | 二选一 | Ask | Ask、Always allow | <kbd>0.9.45 新增</kbd> 智能体是否可以在此中继上创建流水线。**Ask**（询问）在智能体的轮中显示一张卡片（**Allow once**、**Allow for this session**、**Always allow**、**No**）；**Always allow**（始终允许）让此中继上的每个智能体无需询问即可创建。更改、运行或控制现有流水线会通过另一张卡片询问；参见[运行授权](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#grant)。 |
| **Remote relays**（远程中继） | 列表 | 空 | | 已配对的中继。每一行都有一个 **Agents may**（智能体可以）菜单，选项为 *Read only*（只读）、*Read and prompt*（读取并发送提示词）和 *Full*（完全访问），以及 **Check**（检查）和 **Remove** 按钮；当该中继有可用地址时，还有一个 **Open**（打开）链接。参见[远程中继](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents-may)。<kbd>0.9.27 新增</kbd> 一个标签说明该中继如何登录：**Keyed**（密钥配对）、**Legacy token**（旧式令牌）、**Old version**（旧版本）、**One way**（单向）、**Inbound only**（仅入站）或 **Re-add from link**（从链接重新添加），有被拒绝的身份声明时还会显示 *N refused claims since start*；**Re-pair**（重新配对）、**Renew key**（更新密钥）和 **Revoke key**（撤销密钥）按钮作用于它的密钥，**Confirm**（确认）用于接受变更后的地址或中继 ID。参见[密钥与重新配对](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#keys)。 <kbd>0.9.39 新增</kbd> 每一行，包括仅入站的行，都有 **may use my linked browsers**（可以使用我已关联的浏览器），默认关闭：打开后，该中继的智能体可以使用关联到此中继的浏览器，而那边它们自己的用户仍要在卡片上逐个对话地允许。参见[浏览器关联](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired)。 <kbd>0.9.45 新增</kbd> 每一行还有 **run pipeline scripts for it**（为它运行流水线脚本，默认关闭）：让那台中继的流水线以此中继的用户身份在这里运行 script 步骤，并调用此中继的流水线；它需要双向都是 *Full*：此处对那台中继的权限 *Full*，以及那台中继对此中继的权限也是 *Full*。参见[已配对的中继上的步骤](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired)。 |
| **This browser on your paired relays**（此浏览器在已配对中继上） | 列表 | | | <kbd>0.9.27 新增</kbd> 针对每个已配对的中继，提供 **Sign in there**（在那里登录）和 **Turn on push there**（在那里开启推送），各自在新窗口中打开：每个中继都有自己的登录和自己的推送设备。与此页面位于同一主机、但端口不同的中继会被标出：两者共用一个登录 cookie，会让对方退出登录。 |
| **Add a relay**（添加中继） | 文本 | 空 | | 另一个中继的网址。按 Enter 或点击 **Add**（添加）。 |
| **Token of the other relay**（另一个中继的令牌） | 密码字段 | 隐藏 | | 点击 **Use a different token**（使用其他令牌）后显示，或当另一个中继不接受此中继发送的内容时显示。<kbd>0.9.27 新增</kbd> 当粘贴的地址不带 `?token=` 时需要它：此中继从不发送自己的令牌。只使用一次，从不保存。 |
| **Use a different token** | 按钮 | | | 显示令牌字段。 |
| **Also add this relay there** | 复选框 | 已勾选 | | 双向配对：另一个中继会得到此中继的公开地址。<kbd>0.9.27 新增</kbd> 两边都是 0.9.27 或更高版本时，之后每个中继都用自己的密钥登录到对方。取消勾选时，配对是单向的：另一个中继给此中继一个密钥，并把它列为 **Inbound only**。 |
| **Add** | 按钮 | | | 配对该中继。 |

<a id="security"></a>

## Security（安全） <kbd>0.9.27 新增</kbd>

谁可以使用此中继：已登录的浏览器、用于再登录一台设备的登录链接，以及中继令牌。智能体和已配对的中继无法打开此选项卡。其工作原理见[安全](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。 <kbd>0.9.45 新增</kbd> 流水线的机密和流水线目录也在这里。

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Browsers signed in**（已登录的浏览器） | 列表 | | | 每个在这里有会话的浏览器，当前浏览器排在最前，并标有 *this browser*（此浏览器）：名称、何时以及如何登录、上次出现时间、上次地址；经由中继主机上的代理或隧道而来的浏览器则显示 *this host (forwarded for …)*（本主机，转发自 …）。每一行：**Rename**（重命名）和 **Sign out**。参见[浏览器会话](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#settings)。 |
| **Sign out all other browsers**（让其他所有浏览器退出登录） | 按钮 | | | 确认后，结束除此浏览器之外的所有会话。 |
| **Sign out this browser**（让此浏览器退出登录） | 按钮 | | | 确认后，结束此浏览器的会话并显示登录框。 |
| **Make a sign-in link**（生成登录链接） | 按钮 | | | 生成一个链接，可在 10 分钟内让另一个浏览器登录一次，附带 **Copy**（复制）和 **Show QR code**（显示二维码）。新链接会让之前的链接失效。参见[登录另一台设备](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#another-device)。 |
| **Generate new relay token**（生成新的中继令牌） | 按钮 | | | 先询问，然后只显示一次新的中继令牌，附带 **Show**（显示）、**Save in password manager**（保存到密码管理器）、**Copy** 和 **Copy pairing link**（复制配对链接），以及仍需要它的已配对中继。旧令牌立即失效。在推荐更换新令牌期间，它旁边会有一个 *Recommended*（推荐）标签。参见[生成新的中继令牌](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rotate)。 |
| **Secrets**（机密） | 列表和表单 | 空 | **Name**（名称）：一个大写字母，后跟最多 63 个大写字母、数字或 `_`；**Value**（值）：最多 8192 个字符；最多 200 个机密 | <kbd>0.9.45 新增</kbd> 流水线的 http 步骤以 `{{ secret.NAME }}` 使用的值。**Save**（保存）保存名称和值；保存已有的名称会替换其值。列表只显示名称，以及各自设置、更改和最后使用的时间；值不会再显示。<kbd>0.9.47 新增</kbd> 每个名称下有一段你自己写的描述（哪个机器人、哪个平台），纯文本，最多 200 个字符：点击即可编辑；按 Enter 或离开该字段会保存，Escape 保留原来的内容，留空则清除描述。参见[流水线](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#file)。 |
| **Safe folders**（安全文件夹） <kbd>0.9.46 新增</kbd> | 列表和表单，字段为 **Folder**（文件夹）、**Label**（标签）和 **Add**（添加） | 空 | 完整路径（在 Windows 上带盘符）；不接受网络路径或设备路径、含 `.git` 段的路径、根目录、你的主文件夹或包含它的文件夹，也不接受中继的数据或配置文件夹 | 这些文件夹中的删除操作（Claude Code 会请你批准的 `rm`、`rmdir`、`Remove-Item`）在它命名的每条路径都是严格位于其中之一之下的完整路径时，运行时不会显示 Safety check 卡片。其他所有 Safety check 都保留它的卡片。仅限 Claude、Claude API 和 DeepSeek 会话。参见[安全文件夹](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#safe-folders)。 |
| **Pipeline folder**（流水线目录） | 文本 | 空：工作区根目录 | 一个现有目录的绝对路径；在 Windows 上带盘符或网络共享 | <kbd>0.9.45 新增</kbd> 把流水线的工作限制在其中的目录：script 步骤、含占位符的执行者工作目录和镜像文件必须位于其中，而不是工作区根目录中。**Save** 后对之后开始的步骤生效；清空即回到工作区根目录。由 `COPILOT_PIPELINE_ROOT` 设置时为只读。保存在 `config.json` 中，名为 `pipelineRoot`。参见[流水线目录](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder)。 |
| **Direct prompts from host scripts**（来自主机脚本的直接提示） <kbd>0.9.47 新增</kbd> | 开关 | 关 | | 允许本机上使用 CLI 令牌（`oar agent-token`）的脚本用 `POST /api/message` 向会话发送提示，无需 `relay_tool`。这样的提示会跳过循环保护、跳数和速率限制、ask 模式卡片以及模型检查，并按会话当前的状态排队。会话自己的智能体令牌仍会被拒绝。在本机上有 shell 的智能体同样可以打印出 CLI 令牌。参见[来自智能体和脚本的提示](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#prompts)。 |

<a id="browser-link"></a>

## Browser link（浏览器关联） <kbd>0.9.39 新增</kbd>

把这台机器上的 OAR 浏览器扩展关联到中继，让智能体可以查看你在其中共享的标签页。工作方式见[浏览器关联](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Agents may use linked browsers**（智能体可以使用已关联的浏览器） | 开关 | 关 | | 保存在中继上。打开时，智能体在一个对话中第一次调用 `browser` 仍会用卡片问你：**Allow once**（仅允许一次）、**Allow for this session**（在此会话中始终允许）或 **No**（否）。关闭时，每次调用都会被拒绝。<kbd>0.9.41 新增</kbd> 标签页事件（`browser_tab_shared`、`browser_tab_unshared`）也遵循它：关闭期间，没有智能体能订阅它们，关闭它会丢弃仍在此中继上等待的事件。参见[设置和卡片](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allow)。 |
| **Make a pairing code**（生成配对码） | 按钮 | | | 在 **Link a browser**（关联浏览器）下。为扩展生成一个代码，附带 **Copy**（复制）；它只能用一次，有效 10 分钟，新代码会替换上一个。 |
| **Relay URL for the extension**（供扩展使用的中继 URL） | 文本 | | | 要填进扩展的地址，在 `127.0.0.1` 上：扩展只通过环回关联。 |
| **Linked browsers**（已关联的浏览器） | 列表 | 空 | | 每个已关联的浏览器：它的标签名、*Connected* 或 *Not connected*（已连接或未连接）、关联时间和最后一次出现的时间、它的扩展 ID，以及连接期间它共享的标签页，带站点、标题和模式：*look* 或 *debug*、*paused*。**Revoke**（撤销）删除这个关联并关闭它的连接。<kbd>0.9.44 新增</kbd> 一个未连接的条目，如果同一浏览器名称后来又配对过，就会显示 *replaced*（已替换）以及那次配对的时间。其他每个条目都会写着 *Share from the copy with this ID. Another copy of the extension cannot reach agents.* 两个名称相同的已连接浏览器都能正常工作，两者都不会被标记。参见[关联浏览器](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#linking)。 |

<a id="previews"></a>

## Previews（预览）

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Maximum live previews**（实时预览上限） <kbd>0.9.32 新增</kbd> | 滑块 | 8，或 `previews.maxLive` | 0 到 128 | 整个中继同时最多可以有多少个[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#manage)生效。立即生效，无需重启。调低它不会关闭任何预览：新的预览会被拒绝，直到生效的预览少于上限。设为 0 时不会发布任何新预览。保存后，它优先于 `config.json` 中的 `previews.maxLive`。只有你能更改它。 |
| **Live previews**（实时预览） | 列表 | 空 | | 此中继上发布的每个[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#manage)，涵盖所有对话。每一行都有 **Open**、**Copy link** 和 **Close**，并且 <kbd>0.9.11 新增</kbd> 会显示该预览的发布时间和上次打开时间。中继启动时无法检查的预览会被列为未提供服务。预览不会自行过期，并且在中继重启后仍然保留；它们会一直存在，直到你关闭它们或删除其所属对话。每个链接都是公开的。 |

<a id="sharing"></a>

## Sharing（分享） <kbd>0.9.11 新增</kbd>

你的[分享对话](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)以及它们的链接显示什么。所有控件都保存在中继上，并适用于每个链接。

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Shared conversations**（已分享的对话） | 列表 | 空 | | 每个拥有链接的对话，以及它的分享时间、上次打开时间、打开次数和查看者人数。每一行：**Copy link**、**Renew link**（更新链接）、**Stop sharing**（停止分享）和 **Access log**（访问日志）。参见[你的分享链接](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#manage)。 |
| **Store viewer IP addresses**（保存查看者的 IP 地址） | 开关 | On | | 新的[访问日志](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#access-log)条目是否保存查看者的 IP 地址。关闭它时，会提议删除已经保存的地址。 |
| **Paths and file names**（路径和文件名） | 三个选项 | Hide the path, show the file name（隐藏路径，显示文件名） | Show every path and file name（显示所有路径和文件名）；Hide the path, show the file name；Hide paths and file names（隐藏路径和文件名） | 分享链接会显示中继主机路径中的哪些内容。参见[路径和文件名](https://github.com/oar-sh/oar/wiki/%E5%88%86%E4%BA%AB%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paths)。 |

预览需要先在中继上进行设置；参见 [preview](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#setup)。

<a id="notifications"></a>

## Notifications（通知）

[推送通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)按设备设置。页面必须通过 HTTPS（或 `localhost`）打开，并且浏览器必须支持 Web Push，否则该部分会说明无法使用的原因。只有在没有任何设备把应用置于前台时才会发送通知。所有控件都保存在中继上，每台设备单独保存。

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Enable push notifications on this device**（在此设备上启用推送通知） | 开关 | Off | | 向浏览器请求权限，并为此设备订阅。关闭它会保留订阅并停止发送。 |
| **Include conversation title**（包含对话标题） | 开关 | Off | | 在通知中加入对话的标题。 |
| **Message preview**（消息预览） | 下拉框 | None (generic text)（无，通用文本） | None (generic text)；Truncated（截断）；Full text（全文） | 通知显示消息的多少内容。 |
| **Preview length (characters)**（预览长度，字符） | 数字 | 80 | 20 到 500 | 截断预览的长度。只在选择 **Truncated** 时有效。 |
| **Questions from the agent**（智能体的提问） | 开关 | On | | 当智能体向你[提问](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)时通知你。简短的选项（最多三个）会成为通知上的按钮。 |
| **Turn completed**（本轮已完成） | 开关 | On | | 一轮结束时通知你。由其他中继的智能体启动的轮次，或回应中继事件的轮次，不会发送。 |
| **Turn failed**（本轮失败） | 开关 | On | | 一轮失败时通知你。例外情况与 **Turn completed** 相同。 |
| **Boards (plan reviews)**（看板，计划审阅） | 开关 | On | | 当[计划看板](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notifications)等待审阅时通知你。 |
| **CLI went offline**（CLI 已离线） | 开关 | Off | | 当中继与 CLI 主机的连接断开时通知你。始终为通用文本。 |
| **Host suspend fired or was dropped**（主机休眠已触发或已放弃） | 开关 | On | | 当排队的[主机休眠](https://github.com/oar-sh/oar/wiki/%E8%AE%A9%E4%B8%BB%E6%9C%BA%E4%BC%91%E7%9C%A0-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notification)触发或被放弃时通知你。无论 **Message preview** 如何设置，都会显示其文本。 |
| **A new browser signed in (sent even while the app is open)**（有新浏览器登录，即使应用已打开也会发送） | 开关 | On | | <kbd>0.9.27 新增</kbd> 当另一个浏览器登录此中继时通知你，即使有设备打开着应用也会通知，但从不通知新登录的浏览器。它带有 **Sign it out**（让它退出登录）操作。参见[新登录提醒](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#new-signins)。 |
| **Relay on hold (its disk does not take writes) and resumed**（中继暂停受理，其磁盘不接受写入，及恢复） | 开关 | On | | <kbd>0.9.46 新增</kbd> 当中继进入存储保护（每 15 分钟最多一次）以及恢复时通知你。参见[中继暂停受理](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#storage-hold)。 |
| **Queued relay restart waited its maximum time**（排队的中继重启已等待最长时间） | 开关 | On | | <kbd>0.9.13 新增</kbd> 当排队的中继重启已等待 [**Ask after a queued relay restart has waited**](#relays) 所设的时间、并询问该怎么做时通知你。无论 **Message preview** 如何设置，都会显示其文本。 |
| **Devices**（设备） | 列表 | 空 | | 每台已订阅的设备及其上次推送。每一行：**Rename** 和 **Revoke**。 |

在此设备启用之前，事件开关和内容控件处于禁用状态。

<a id="bots"></a>

## Bots（机器人） <kbd>0.9.42 新增</kbd>

此中继的 [Telegram 机器人](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，每个机器人一张卡片。这里的一切都保存在中继上；机器人的令牌保存在中继的机密文件中。

| 控件 | 类型 | 默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|
| **Bot token**（机器人令牌）、**Add bot**（添加机器人） | 密码框、按钮 | 空 | `<digits>:<secret>` | 用令牌添加一个机器人。中继会向 Telegram 验证令牌；令牌不会再显示，输入框会立即清空。 |
| **Name (optional)**（名称，可选） <kbd>0.9.43 新增</kbd> | 文本 | 空：机器人在 Telegram 中的名称 | 最多 60 个字符 | 你给机器人起的名称，位于 **Bot token** 下方。留空时，机器人使用在 BotFather 中设置的名称，否则使用它的用户名。0.9.43 之前，表单的第一项是 **Name**。 |
| **Make a start code**（生成启动码） | 按钮 | | | 生成一个只能用一次、10 分钟内有效的代码，附带它的 `t.me` 链接，用来[关联你的聊天](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#link)。已关联的机器人会改为显示 **Unlink chat**（解除聊天关联）。 |
| 轮询状态、**Restart polling**（重新开始轮询） | 状态行、按钮 | | | 机器人是否在轮询 Telegram；轮询停止时会说明原因和起始时间。 |
| **Forward urgent cards**（转发紧急卡片） | 开关 | 开 | | 智能体标为紧急的问题。参见[机器人发送什么](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notices)。 |
| **Forward all ask cards**（转发所有提问卡片） | 开关 | 关 | | 智能体向你提出的每个问题。 |
| **Forward errors**（转发错误） | 开关 | 关 | | 失败的轮次和已停止的 worker。 |
| **Skip while the app is open**（应用打开时跳过） | 开关 | 关 | | OAR 在浏览器中打开时不发送任何内容。 |
| **Linked sessions**（已关联的会话） <kbd>0.9.47 新增</kbd> | 选项列表 | **Every reply**（每条回复） | **Every reply**、**Agent decides**（由智能体决定） | 每个关联到该机器人的会话一行：该会话发送什么。参见[关联模式](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#link-mode)。 |
| **Switch to webhook**（切换到 webhook）、**Switch to polling**（切换到轮询） | 按钮 | 轮询 | | 参见 [webhook 模式](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#webhook)。 |
| **Replace token**（替换令牌） | 按钮 | | | 在 BotFather 中撤销后机器人的新令牌；聊天保持关联。 |
| **Remove bot**（删除机器人） | 按钮 | | | 确认后删除机器人、它的令牌和它的关联。 |

<a id="features"></a>

## Features（功能）

**Features** 选项卡已在 0.9.28 中移除。它的开关 **Session worker routing**（会话 worker 路由）、**Continuation answer routing**（续接回复路由）和 **Generated-image continuity**（生成图片连续性）始终开启：每个对话都有自己的 [worker 进程](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#worker)，对提问的回答会按该提问所属的对话、续接和 worker 进行核对，[**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-edit)（编辑此图片）始终存在。保留的 **Worker fallback restart**（worker 回退重启）没有任何作用，也已一并移除。

你之前存储的值、`COPILOT_REMOTE_…` 变量以及 `config.json` 中的 `features` 键都会被忽略。曾把某个开关设为关闭的中继会以开启状态运行，并在启动时在日志中说明一次。更新前加载的页面在你重新加载之前，会在它的 Features 选项卡中显示 *Failed to load feature flags from the relay.*。参见[环境变量](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#flags)。

<a id="restart"></a>

## 哪些更改需要重启

| 更改 | 何时生效 |
|---|---|
| **Loop guard** <kbd>0.9.28 新增</kbd> | 立即生效，也适用于已经在进行的计数。 |
| **Relogin**、**Logout**、**Sign in**、**Sign out** | 对新会话生效。正在运行的 Claude 或 Grok 会话会保留之前的账户，直到它们的 worker 重启。 |
| **Max turn duration**、**Background task timeout** | 立即生效，无需重启。正在运行的 worker 会在下一条消息时采用新的超时。 |
| **Commit attribution** | 在正在运行的 Claude、Claude API 或 DeepSeek 会话的下一条消息时生效。 |
| 新的 **DeepSeek API key**（DeepSeek API 密钥） <kbd>0.9.17 新增</kbd> | 正在运行的 DeepSeek worker 会被停止，即使正处于一轮之中，它们的下一条消息会用新密钥启动它们。 |
| 新的 **Claude API key**（Claude API 密钥） <kbd>0.9.18 新增</kbd> | 正在运行的 Claude API worker 会被停止，即使正处于一轮之中，它们的下一条消息会用新密钥启动它们。 |
| **Enable … for New Chat**（为新建对话启用 …）、密钥 | 对新对话生效。尚未发送过消息的对话会怎样，请参阅各提供商的页面。 |
| **Update** | 没有轮次运行时，中继会自行重启。 |
| 其他一切 | 立即生效。 |

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/reference/settings/">oar.sh/zh-cn/docs/reference/settings/</a> 的副本。在此处所做的更改会被覆盖。</sub>
