<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Updating-OAR) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR 不会在后台自我更新。中继可以查找更新的版本，在 **Settings**（设置）中告诉你，并在你按下 **Update**（更新）或运行 [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#update) 时安装它。没有你的参与就不会安装任何东西，而用来发现新版本的检查在你开启之前一直是关闭的。

<a id="check"></a>

## 更新检查

该检查默认关闭。从未被设置为其他状态的中继不会向 oar.sh 发送任何内容。

1. 打开 [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#general)（设置 → 常规）。
2. 开启 **Check for updates automatically**（自动检查更新）。

开启后，中继大约每天两次向 oar.sh 询问最新版本：每 12 小时一次，上下浮动最多一小时，以免许多中继同时询问。你打开开关时它也会询问一次，并且在开关开启的情况下，每次中继启动时都会询问一次。关闭开关就会停止询问。

按钮 **Check for updates**（检查更新）会检查一次，无论开关处于什么状态。它旁边的一行显示 `Last checked <date and time>` 或 `Never checked.`。

<a id="request"></a>

### 检查请求的内容

中继只请求一个文件，即清单 `https://oar.sh/latest.json`：一个普通的 `GET` 请求，带 `Accept: application/json` 请求头；一旦有过应答，还会带上保存上一次应答标签的 `If-None-Match` 请求头，这样清单未变时就不需要下载。该请求不携带任何版本、令牌、账户或机器信息。它最多等待 5 秒。除此之外不会与 oar.sh 有任何联系。安装更新时连接的是 npm 注册表，而不是 oar.sh。

清单为每个通道提供一个条目，包含最新版本、它的发布日期、指向其发布说明的链接以及标志 `critical`：

```json
{
  "schemaVersion": 1,
  "channels": {
    "stable": {
      "version": "0.9.26",
      "publishedAt": "2026-11-11T21:47:17.741Z",
      "notesUrl": "https://github.com/oar-sh/oar/releases/tag/v0.9.26",
      "minNode": "22.13",
      "critical": false
    }
  }
}
```

中继读取它自己通道的条目（参见[通道](#channels)），如果它的通道没有条目，则读取 stable 条目。`minNode` 指出该版本可运行的最低 Node.js 版本；中继和安装程序都不会读取它。

自动检查失败时（没有网络、超时、应答有误）不会有任何提示，并会在下一个间隔再试。点击 **Check for updates** 却没有得到可用的应答时，会显示通知 `Update check failed — the update server could not be reached.`。`schemaVersion` 不是 1 的清单会让检查停止，直到中继重启，并在按钮旁边的那一行追加 ` The relay could not read the update feed — try updating manually.`。

<a id="found"></a>

### 发现新版本时

更新的版本会显示为 **Settings → General** 中 **Check for updates** 下方的一行：

```text
OAR 0.9.19 available
```

附带一个 **release notes**（发布说明）链接，以及 **Update** 和 **Dismiss**（关闭）按钮。其他地方不会出现横幅或徽标；检查关闭时什么都不会显示，因为不知道有更新的版本。**Dismiss** 会隐藏该版本，直到出现比它还新的版本。标记为 `critical` 的版本显示为 `OAR 0.9.19 available — critical update`，无法关闭，但仍然绝不会自行安装。在 git 检出上，这一行没有 **Update** 按钮，而是显示 `This relay runs from a git checkout — pull and restart to update.`

<a id="kill"></a>

### 彻底关闭检查

在中继的[环境](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#relay)中设置 `OAR_NO_UPDATE_CHECK=1`。这样中继完全不会发出请求，即使你按下 **Check for updates** 也不会：开关和按钮都会被禁用，并有一行显示 `Update checks are disabled by OAR_NO_UPDATE_CHECK in this relay's environment.`。不带 `--to` 的 `oar update` 同样会拒绝执行。`OAR_UPDATE_MANIFEST_URL` 会让中继和 `oar update` 改用另一个清单。参见[环境变量](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="web"></a>

## 从网页界面更新

在 **Settings → General** 中按下 **Update**。它适用于全局安装，即安装程序和 `npm install -g` 所做的那种安装。

1. 中继运行 `npm install -g @oar-sh/oar@<version>`，<kbd>0.9.24 新增</kbd> 不带 `--allow-scripts`，<kbd>0.9.33 新增</kbd> 并带 `--ignore-scripts`；参见 [npm 12 与安装脚本](#allow-scripts)。在 macOS 和 Linux 上，它使用运行中继的 Node.js 旁边的 npm，并安装到该包当前所在的文件夹。这涵盖了[安装程序](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#unix-where)的全部三种布局：你自己的全局 npm 文件夹、你的 npm 文件夹需要 root 权限时使用的 `~/.oar/npm`，以及带 OAR 自带 Node.js 的 `~/.oar/npm`。在 Windows 上，它运行 `PATH` 中的 `npm.cmd`。npm 有 10 分钟时间。<kbd>0.9.20 新增</kbd> 在 npm 运行之前，**Update log**（更新日志）会说明新版本第一次启动时是否会备份数据库、备份到哪里，或者为什么不备份：`[backup] The next start backs up the database (<size>) to <folder> before the new version's migrations.`
2. 状态行显示 `Updating to <version>…`，并展开一个 **Update log**，显示 npm 的输出。**Cancel update**（取消更新）会停止 npm。
3. <kbd>0.9.23 新增</kbd> 在 Android 上的 Termux、32 位 ARM 和 FreeBSD 上，中继随后会像 [`oar build-native`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#build-native) 那样在新包中构建 SQLite 绑定，其输出显示在 **Update log** 中。在其他平台上没有需要构建的内容。<kbd>0.9.33 新增</kbd> 在上述平台上，npm 运行之前，中继会检查是否有 node-gyp、Python 3、make（FreeBSD 上是 `gmake`）和 C++ 编译器，并保留一份它正在使用的绑定的副本。缺少其中之一时，什么都不会安装：`Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (<what is missing>). Install <what>, then update again. @oar-sh/oar@<running> keeps running, unchanged.` 如果构建仍然失败：
   - 如果新版本使用相同的 better-sqlite3，它会保留中继正在使用的绑定，更新继续；
   - 否则会重新安装正在运行的版本，连同它的绑定：`Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (<reason>), so @oar-sh/oar@<running> is installed again and keeps running.`；
   - 只有这次重新安装也失败时，更新才会以 `… is installed, but its SQLite binding did not build …` 结束，并指出 `oar build-native`。

   0.9.33 之前，构建失败会以最后那个错误结束更新，新版本已安装但没有绑定。
4. npm 完成后，该行显示 `npm finished — the relay restarts once the running turns finish.`。中继会请求自己重启。它会等待正在运行的轮次；在此期间你发送的消息会在队列中等待，并在重启后运行。每台已连接设备上都会显示一个横幅，提示正在等待，并提供 **Restart now**（立即重启）和 **Cancel restart**（取消重启）。<kbd>0.9.13 新增</kbd> 等待超过 **Ask after a queued relay restart has waited**（排队的中继重启等待多久后询问）设定的时间（默认 30 分钟）后，它会询问是立即重启、继续等待还是取消。参见[重启与恢复](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#queued)。
5. 中继重启，页面会自动重新连接。<kbd>0.9.20 新增</kbd> 在 Linux 的 systemd 服务下，中继会把重启交给 systemd，由它用新代码启动整个服务；参见[自启动](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#updates)。

如果 npm 失败，该行显示 `Update failed: <reason>`，日志会说明原因。中继继续运行旧版本。

> [!NOTE]
> **如果你取消了重启**
>
> 横幅中的 **Cancel restart** 只会停止重启。新版本已经安装，但中继继续运行旧版本，状态行仍显示 `npm finished — the relay restarts once the running turns finish.`。请自己重启中继来加载新版本。

<a id="allow-scripts"></a>

### npm 12 与安装脚本 <kbd>0.9.23 新增</kbd>

npm 12 不会运行未明确允许的安装脚本。<kbd>0.9.24 新增</kbd> 0.9.24 的包都没有安装脚本：koffi 随 Copilot SDK 一起离开了，在 Windows 上由中继自己不经脚本下载它（参见[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks-koffi)）。0.9.24 的 **Update** 按钮和 `oar update` 不传入 `--allow-scripts`，启用 `strict-allow-scripts` 的安装也没有任何需要允许的内容。

从 0.9.23 更新到 0.9.24 时运行的是 0.9.23 自己的更新，它传入 `--allow-scripts=koffi`；这个名称在那里不会产生任何影响。在 0.9.23 中，由 Copilot SDK 带来的 koffi 是唯一带有安装脚本的包，而从 0.9.22 更新时传入的是 0.9.22 的更长列表 `--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`。`.npmrc` 中的 `allow-scripts` 条目不会改变这些更新传入的内容，因为它们自己的 `--allow-scripts` 会取代它。

<kbd>0.9.33 新增</kbd> **Update** 按钮和 `oar update` 使用 `--ignore-scripts` 安装，因此无论 `.npmrc` 怎么写，更新期间都不会运行任何安装脚本。OAR 安装的包都没有安装脚本。在 Termux、32 位 ARM 和 FreeBSD 上，中继之后会用 npm 自带的 node-gyp 自己构建 SQLite 绑定；它不再用 `npx` 下载 node-gyp。如果 npm 没有 node-gyp，请用 `npm install -g --ignore-scripts node-gyp` 安装一次。更新到 0.9.33 仍由 0.9.32 自己的更新运行，它不传入 `--ignore-scripts`；参见 [0.9.33](#upgrade-0-9-33)。

<kbd>0.9.34 新增</kbd> 这个包带有一个 `npm-shrinkwrap.json`。使用 npm 11 时，更新会原样安装发布版测试时使用的依赖树，包括依赖的依赖。npm 12 会忽略这个文件：OAR 自己的依赖按其固定版本安装，而这些依赖自己的依赖按其版本范围允许的最新版本安装。参见 [npm](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#npm)。

<a id="verify"></a>

### 中继如何核对结果

重启之前，中继会记下它尝试安装的版本。下次启动时，它会把该版本与正在运行的版本进行比较。一致时显示 `Updated to <version>.`。不一致时（例如因为 npm 没有替换该包）显示 `Update to <version> did not apply.`，并附上 npm 日志的末尾部分。超过 7 天的记录会被直接丢弃，不显示消息。该行旁边的 **Dismiss** 会清除它。

<a id="cli"></a>

## 从终端更新

```bash
oar update
```

它在清单中查找你所在通道的最新版本，用 `npm install -g`（<kbd>0.9.33 新增</kbd> `--ignore-scripts`）安装，并请求正在运行的中继在其队列空闲后重启。没有更新的版本时，它会打印 `Already up to date (<version>).`。选项和退出代码见 [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#update)。

要安装某个确切的版本（也可以是更旧的版本），在标志后加一个空格写出版本号：

```bash
oar update --to 0.9.9
```

`--to` 读取 npm 注册表并跳过清单，因此在设置了 `OAR_NO_UPDATE_CHECK=1` 时也能使用。请写 `--to 0.9.9`，不要写 `--to=0.9.9`：第二种写法会被忽略，结果会安装你所在通道的最新版本。

安装程序是另一种方式。它会重新安装该包，因此再次运行它就能完成更新；参见[安装](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#unix-again)。

<kbd>0.9.23 新增</kbd> 在 Termux、32 位 ARM 和 FreeBSD 上，`oar update` 会在 npm 之后、请求中继重启之前构建 SQLite 绑定。<kbd>0.9.33 新增</kbd> 它会先像 **Update** 按钮那样检查构建工具；缺少其中之一时，它会打印 `Not updated to <version>: its SQLite binding could not be built here (…).` 以及需要安装什么，并以 1 退出，什么都没有安装。构建失败时，如果 better-sqlite3 相同，它会保留正在使用的绑定，否则会重新安装正在运行的版本：`Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.`，以 1 退出。只有这也失败时，它才会打印 `The relay keeps running the version it has loaded. Run oar build-native, then restart it.`

<a id="downgrade-0-9-47"></a>

### 退回 0.9.47 <kbd>0.9.48 新增</kbd>

可以退回：`oar update --to 0.9.47` 或 `npm install -g @oar-sh/oar@0.9.47`。在 git 检出中：`git checkout v0.9.47`、`npm ci`，然后重启中继。0.9.47 会读取 schema 版本：在 0.9.48 运行过的数据库（schema 80）上，它不会启动，以退出代码 78 和 `DB_SCHEMA_NEWER` 停止，且不改变任何内容。因此，请先[恢复备份](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restore-backup)，即中继在 0.9.48 首次运行之前写下的 `oar-0.9.47-<date and time>-pre-update.db`（从 git 检出时，名称以 `-pre-update-<7 hex>.db` 结尾），然后再启动 0.9.47。那次备份之后发生的事不在其中：新的会话和消息，以及项目、切片和流水线的更改。其他变化如下：

- **没有空闲停止，也没有 Keep awake：** 每个 worker 都运行到它自己停止为止，与 0.9.47 一样。
- **切片重新针对项目的目标分支检查。**
- **没有 `session_idle_stopped` 或 `bot_message_received` 事件：** 带有这类触发器的流水线不会启动，对它们的订阅也收不到任何内容。
- **忙碌的会话在更新后保留旧的 worker**，直到它空闲下来。
- **流水线画布上没有 Arrange+。**
- **退回 0.9.46 或更早版本时，**[0.9.47 的说明](#downgrade-0-9-46)同样适用。

<a id="downgrade-0-9-46"></a>

### 退回 0.9.46 <kbd>0.9.47 新增</kbd>

可以退回：`oar update --to 0.9.46` 或 `npm install -g
@oar-sh/oar@0.9.46`。在 git 检出中：`git checkout v0.9.46`、`npm ci`，然后重启中继。0.9.46 会读取 schema 版本：在 0.9.47 运行过的数据库（schema 78）上，它不会启动，以退出代码 78 和 `DB_SCHEMA_NEWER` 停止，且不改变任何内容。因此，请先[恢复备份](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restore-backup)，即中继在 0.9.47 首次运行之前写下的 `oar-0.9.46-<date and time>-pre-update.db`（从 git 检出时，名称以 `-pre-update-<7 hex>.db` 结尾），然后再启动 0.9.46。那次备份之后发生的事不在其中：新的会话和消息、设置或添加了描述的机密、机器人关联及其模式、项目和流水线的更改。其他变化如下：

- **智能体令牌又可以直接用 `POST /api/message` 向会话发送提示词**，并像在 0.9.46 中一样更改其他会话的标题、分组、文件夹及其余内容。**Direct prompts from host scripts** 开关不会被读取；它的值会保留。
- **0.9.46 不认识 `failure: { skip: true }`**，会把它算作未知属性，即一个问题：这样的流水线在那里无法使用，直到你把这个键去掉。
- **Running now**（正在运行）会再次把等待后台任务的会话显示为空闲。
- **Telegram 机器人又会从每个已关联的会话发送所有内容**，不带格式，卡片在 OAR 中关闭时也不更新它的消息。智能体没有 `notify`。
- **机密没有描述。**
- **退回 0.9.45 或更早版本时，**[0.9.46 的说明](#downgrade-0-9-45)同样适用。

<a id="downgrade-0-9-45"></a>

### 退回 0.9.45 <kbd>0.9.46 新增</kbd>

可以退回：`oar update --to 0.9.45` 或 `npm install -g @oar-sh/oar@0.9.45`。在 git 检出中：`git checkout v0.9.45`、`npm ci`，然后重启中继。0.9.45 不会读取 0.9.46 盖在数据库中的 schema 版本，而 0.9.46 的迁移只添加了表、列和一个索引，0.9.45 也不会读取它们：0.9.45 会在数据库现有状态上启动。变化如下：

- **每个会话都重新以全部工具运行。** 各会话的工具选择和默认值会留在数据库中；回到 0.9.46 后会再次生效。
- **流水线会再次要求授权。** 0.9.45 不会读取 **Agents may run and control**（允许智能体运行与控制）开关；它们的值会保留。
- **不读取安全文件夹：** Claude Code 询问的每次删除都会再次得到它的 Safety check 卡片。列表会为 0.9.46 保留。
- **没有存储保护。** 磁盘已满会让写入像以前一样失败，数据库的临时文件也再次进入系统的 TEMP 文件夹。
- **worker 在工具启动之后停止的一轮**会在恢复时再次运行，而不是以 "may have run partly" 失败。
- **带 `audio` 段的流水线在 0.9.45 上无法运行，**因为它不认识那种段类型；每日音频上限和它的花费会留在数据库中。
- **0.9.45 不会读取流水线自带的脚本：** 指明其中一个脚本的 `script` 步骤（`script: <name>`）会像一个没有 `command` 的步骤一样失败。脚本和它们的修订版会留在数据库中，供 0.9.46 使用。
- **你的 `oar` 停止检查版本：** 0.9.45 的 `oar` 没有检查。
- **退回 0.9.44 或更早版本时，**[0.9.45 的说明](#downgrade-0-9-44)同样适用。

<a id="downgrade-0-9-44"></a>

### 退回 0.9.44 <kbd>0.9.45 新增</kbd>

可以退回：`oar update --to 0.9.44` 或 `npm install -g @oar-sh/oar@0.9.44`。在 git 检出中：`git checkout v0.9.44`、`npm ci`，然后重启中继。0.9.45 的迁移只添加了表和列，0.9.44 不会读取它们：0.9.44 在数据库现有状态上启动，没有任何警告。变化如下：

- **流水线从应用和 `relay_tool` 中消失；** 它们及其运行会留在数据库中。挂起或正在运行的运行会停在原处，webhook 调用得不到任何流水线的应答。请在退回之前取消需要结束的运行。
- **流水线的计划会结束。** 0.9.44 会结束它们。0.9.45 在首次启动时重新创建它们。时间已过的一次性计划不会重新创建。
- **退回之前，请归档流水线以 `tools: decision` 或 `tools: false` 创建的会话：** 0.9.44 会以中继的全部工具运行它们。
- **打开的流水线卡片会留在 Inbox 中。** 在 0.9.44 上，在那里回答或关闭卡片都不会推进任何运行，但回到 0.9.45 后，该回答会在启动时生效。如果想以后再决定，请让卡片保持打开。
- **0.9.44 会丢弃每台已配对中继的 run pipeline scripts（运行流水线脚本）开关：** 它只保留自己认识的配对字段。回到 0.9.45 后，每台已配对中继的这个开关都是关闭的，因此它们在这里的脚本步骤会失败，直到你在 **⚙️ Settings → Relays**（⚙️ 设置 → 中继）中再次开启它。
- **0.9.44 或更早版本不读取开关（迁移 0072）；** 它们的值和切换记录会留在数据库中。回到 0.9.45 后，每个开关保持之前的值，从未设置过的开关是关闭的。
- **已配对中继的项目页面又只能在它的所属中继上打开，** 关联到已配对中继项目的分组也不再显示它。
- **0.9.44 不再按此中继对该配对设置的权限来处理已配对中继的项目调用；** 写入没有保存权限的配对中的 *full* 会保留。
- **只有已保存模型偏好的 Claude、Claude API 或 DeepSeek 对话**会再次发送失败，直到你选择一个模型。
- **退回到 0.9.43 或更早**时，[0.9.44 的说明](#downgrade-0-9-43)同样适用。

<a id="downgrade-0-9-43"></a>

### 退回 0.9.43 <kbd>0.9.44 新增</kbd>

可以退回：`oar update --to 0.9.43` 或 `npm install -g @oar-sh/oar@0.9.43`。在 git 检出中：`git checkout v0.9.43`、`npm ci`，然后重启中继。迁移 0059 和 0060 只添加了表，0.9.43 不会读取它们：0.9.43 在数据库现有状态上启动，没有任何警告。变化如下：

- **0.9.44 为已归档会话保留的卡片会再次显示在 Inbox 中**，并计入它的徽标，因为 0.9.43 会列出每张未回答的卡片；在那里回答或关闭它们。
- **尚未送达的认领释放会保持未发送。** 保存项目的已配对中继持有这些认领；它的所有者可以在它运行 0.9.44 后，在那里用 **Release claim…**（释放认领…）释放它们。
- **Cancel move**（取消搬迁）**又可以在无法询问对方中继时在这里强制取消。** 不要把它用于那个中继可能已经接受的搬迁：项目随后会同时存在于两个中继上。
- **写给已配对中继上项目的部分内容，在该中继离开期间又会在队列中等待**（最多 14 天），运行 0.9.44 的已配对中继会拒绝发给此中继的带 `version` 的写入（`PROJECT_HOME_OUTDATED`）。
- **`relay_tool` 又改为在会话的 CLI 启动时决定**，因此在中继重启时启动的 CLI，在它重启之前可能一直没有这个工具。
- **为已配对中继暂存的回答不会被发送，** 那台中继的卡片又要在那里回答。退回之前先撤回暂存的回答，或者在这些卡片自己的中继上回答它们。
- **启动画面又会等待 service worker，** 没有时间限制，与 0.9.43 一样。
- **🔍 搜索失去它的标签页**，并搜索所有对话。
- **退回到 0.9.42 或更早**时，[0.9.43 的说明](#downgrade-0-9-42)同样适用：提供商选项卡上的 Default model 字段会回来；如果 Windows 上开启了自动启动，退回之前先用 `oar autostart off` 关闭它；退回到 0.9.41 或更早时，请准备好你的机器人令牌。

<a id="downgrade-0-9-42"></a>

### 退回 0.9.42 <kbd>0.9.43 新增</kbd>

可以退回：`oar update --to 0.9.42` 或 `npm install -g @oar-sh/oar@0.9.42`。在 git 检出中：`git checkout v0.9.42`、`npm ci`，然后重启中继。迁移 0056 只改变了数据；0.9.42 在数据库上照常启动，没有任何警告。变化如下：

- **对话保留 0056 给它们的模型。** 0.9.42 和 0.9.43 一样，把它读作对话自己的模型。
- **提供商选项卡上的 Default model 字段会回来**，值是你在 0.9.43 之前保存的（0.9.43 把它留在数据库中，并忽略对它的更改）。0.9.42 会再次把它用于没有指定模型的对话和发送。
- **如果 Windows 上开启了自动启动，退回之前先关闭它。** 0.9.42 不认识 0.9.43 写下的启动器，会把它留着。那个启动器会在每次非正常停止的退出后重新启动 0.9.42，两次启动之间没有等待，因此即使强制的 `oar stop --now`，中继也可能回来。在 0.9.43 上运行 `oar autostart off`，然后退回，再在 0.9.42 上重新开启自动启动（`oar autostart signin` 或 `boot`）。`relay-supervisor.log` 和监督进程的状态文件会留下，但无害。
- **退回到 0.9.41 或更早**时，[0.9.42 的说明](#downgrade-0-9-41)同样适用：机器人会安静下来，那些版本在下次写入 `relay-secrets.json` 时会丢掉机器人的令牌。退回之前，请准备好你的机器人令牌。

<a id="downgrade-0-9-41"></a>

### 退回 0.9.41 <kbd>0.9.42 新增</kbd>

可以退回：`oar update --to 0.9.41` 或 `npm install -g @oar-sh/oar@0.9.41`。在 git 检出中：`git checkout v0.9.41`、`npm ci`，然后重启中继。数据库停留在迁移 0055：不会撤销任何内容，0.9.41 在它上面启动并忽略机器人的表。变化如下：

- **机器人会安静下来。** 0.9.41 没有机器人：没有轮询，没有发往 Telegram 的通知，关联聊天中的内容不会到达任何会话，设置中也没有 **Bots**（机器人）选项卡。它们的行留在数据库中，升级后会重新工作。
- **0.9.41 可能会让 `relay-secrets.json` 丢失机器人令牌。** 它读取该文件时不认识机器人，下次写入该文件时，机器人的令牌和 webhook 密钥就会消失：在设置中或用 `oar setup --new-token` 轮换所有者令牌时，或把令牌放回 `config.json` 时。只读取该文件的启动会保留它们。回到 0.9.42 后，这样的机器人会显示 "Not polling: the bot has no token."，需要用 **Replace token**（替换令牌）重新提供令牌；它的名称、通知开关、关联的聊天和会话关联都还在。退回之前，请准备好你的机器人令牌。
- **处于 webhook 模式的机器人在 0.9.41 运行期间仍在 Telegram 注册**，而 0.9.41 没有这条路由，会以错误回应 Telegram 的投递。0.9.42 从不要求 Telegram 丢弃等待中的更新：回到 0.9.42 后，当 Telegram 重新发送时，机器人会收到 Telegram 仍保留的更新。Telegram 保留多久由 Telegram 的规则决定。

<a id="downgrade-0-9-40"></a>

### 退回 0.9.40 <kbd>0.9.41 新增</kbd>

退回是安全的：`oar update --to 0.9.40` 或 `npm install -g @oar-sh/oar@0.9.40`。在 git 检出中：`git checkout v0.9.40`、`npm ci`，然后重启中继。没有需要撤销的迁移；0.9.40 会在 0.9.41 留下的数据库上照常启动。退回后会变回的内容：

- **已保存的 xAI API 密钥不会被使用。** 它留在数据库中，但 0.9.40 既不读取也不显示它，也没有删除它的输入框：Grok 用中继环境中的 `XAI_API_KEY` 或主机的 `grok login` 登录。下次更新到 0.9.41 后，已保存的密钥会再次被使用。
- **中继环境中的 `XAI_API_KEY` 再次传给每个 worker**，与 0.9.41 之前一样。
- **无论 Agents may use linked browsers 怎么设置，标签页事件都会到达订阅**，设置关闭时对它们的订阅也不再被拒绝。
- **对已归档或正在迁移的项目的计划草稿卡片作答，会关闭卡片，回答不会写入切片**，与 0.9.41 之前一样。项目的草稿编号下限再次接受 `true`、`"12"` 或 `""`。

<a id="downgrade-0-9-39"></a>

### 退回 0.9.39 <kbd>0.9.40 新增</kbd>

退回是安全的：`oar update --to 0.9.39` 或 `npm install -g @oar-sh/oar@0.9.39`。在 git 检出中：`git checkout v0.9.39`、`npm ci`，然后重启中继。0.9.39 会在更新后的数据库上照常启动：它忽略新的列和新的表，也不去动它们。退回后会变回的内容：

- **merged 标记既不显示也不设置。** 0.9.39 不显示 **merged** 标记，提交检查回答 ok 时也不设置。标记留在数据库中，在 0.9.40 上会再次显示。
- **计划草稿是普通的已计划切片。** 它保留 `ps-NNNN` key、标题、备注和里程碑，但没有其卡片的提问和回答。你在 0.9.39 下对其卡片给出的回答不会写入切片，再次升级后也不会；卡片会保留它。回到 0.9.40 后，草稿会连同已写入的内容再次显示，下一个草稿的编号排在每个 `ps-` key 之后，因此不会有编号被分配两次。
- **项目页面没有“…”菜单**，没有 **Add milestone**（添加里程碑），链接也没有 **Remove**；切片的 **Reopen** 和 **Move** 回到它的展开部分。
- **搬迁到运行 0.9.39 的中继或从那里搬迁来的项目**，到达时没有它的 merged 标记、草稿的卡片和草稿编号下限；它的切片保留 key、标题和备注。

<a id="downgrade-0-9-37"></a>

### 退回 0.9.37 <kbd>0.9.38 新增</kbd>

退回是安全的：`oar update --to 0.9.37` 或 `npm install -g @oar-sh/oar@0.9.37`。在 git 检出中：`git checkout v0.9.37`、`npm ci`，然后重启中继。没有需要撤销的数据库变更。退回后会变回的内容：

- **仓库提议会在看不见的情况下等待。** 0.9.37 不会在项目页面上显示 **Proposed by …**（提议者 …），也没有 **Repository · waits on you**（仓库 · 等你处理）卡片，在那里也无法确认或关闭它。提交检查继续使用你确认过的仓库。回到 0.9.38 后，等待中的提议会按原样再次显示。在 0.9.37 下，智能体的 `repo` 和 `branch` 会再次在 `ignored` 下返回，没有其他内容的调用会因无事可做而被拒绝。
- **新的警告会消失。** 提交检查仍待定的已验证切片会再次显示 `commit_check`（“The commit check is still pending.”），在第一次每小时重新检查后通知一次，也没有 **Commit check · waits on you**（提交检查 · 等你处理）卡片；`reopened` 和 `verified_before_dependency` 不会显示。智能体对已验证切片发送的 `verified` 会回答为未更改，不运行检查。
- **含有不可见字符或双向控制字符的仓库行**，或含有非 ASCII 空格的分支，在 0.9.37 下又可以保存。
- **通过带项目 key 的链接打开的项目页面**会再次把展开的里程碑、展开的切片和上次访问与从列表打开的页面分开保存；0.9.38 已经合并的内容留在列表的页面上。
- **0.9.38 补全的创建者谱系会保留**，0.9.37 也会使用它们。

<a id="downgrade-0-9-36"></a>

### 退回 0.9.36 <kbd>0.9.37 新增</kbd>

退回是安全的：`oar update --to 0.9.36` 或 `npm install -g @oar-sh/oar@0.9.36`。在 git 检出中：`git checkout v0.9.36`、`npm ci`，然后重启中继。没有需要撤销的数据库变更。退回后会变回的内容：

- **被移动的切片留在移动后的位置。** 0.9.36 会把它显示在它移入的里程碑中、它在那里的位置上，带着它的 ID、状态、历史、链接、检查和依赖；两个里程碑都保持各自的顺序。
- **项目的变更记录只写明切片去了哪里：** 移动显示为“Slice <key> moved to <milestone>”，不写它来自哪个里程碑。
- **在 0.9.36 下不能移动切片。** 它的页面没有 **Move to milestone…**（移动到里程碑…），智能体的 `update_project` 会忽略 `slices.move`：只做移动的调用会以“update_project needs something to do: create, name, goal, milestones, slices, close_milestone or propose”被拒绝，做更多事的调用会完成其他变更，并把 `slices.move` 列为已忽略。
- **运行 0.9.37 的已配对的中继的项目中发生的移动**，到达此处的 `project_changed` 订阅时显示为 `warning on slice "<key>" (<id>)`。

<a id="downgrade-0-9-35"></a>

### 退回 0.9.35 <kbd>0.9.36 新增</kbd>

退回是安全的：`oar update --to 0.9.35` 或 `npm install -g @oar-sh/oar@0.9.35`。在 git 检出中：`git checkout v0.9.35`、`npm ci`，然后重启中继。0.9.35 会直接在已更新的数据库上启动：它忽略新的表和列，也不去动它们。退回后会变回的内容：

- **先完成或丢弃项目导入。** 0.9.35 没有导入功能。导入生成的草稿在 **Projects**（项目）中显示为普通草稿，没有 **Confirm**（确认）和 **Discard**（丢弃），它的 key 仍被占用。导入会话会作为普通的智能体会话继续运行，不再受导入的限制。回到 0.9.36 后，草稿会重新有 **Confirm** 和 **Discard**。
- **先取消搁置已搁置的里程碑，或者完成它。** 0.9.35 会把已搁置的里程碑显示得像未完成的里程碑一样，没有 **parked**（已搁置）标记。它的切片会重新计入项目进度，请求下一个切片的智能体可能会拿到其中之一。智能体无法搁置或取消搁置：只做搁置或取消搁置的调用会被拒绝，提示“update_project needs something to do: create, name, goal, milestones, slices or close_milestone”，而在做更多事情的调用中，搁置会被忽略。回到 0.9.36 后，该里程碑会重新处于搁置状态。
- **0.9.35 下不统计用量。** 项目页面没有 **Usage**（用量）部分，在 0.9.35 下运行的各轮永远不会被统计，再次升级后也不会。之前统计的数据留在数据库中，在 0.9.36 上会重新显示。
- **常设规则会保留，但不会发给会话。** 0.9.35 不会把项目的规则放进会话的第一条提示词；智能体仍可用 `read_project` 读取它们。智能体提议的规则在 0.9.35 下没有卡片，会一直等待；回到 0.9.36 后，它的卡片会重新出现。
- **先回答等待你接受的搬迁。** 0.9.35 无法显示或接受它。项目来源的中继询问这次搬迁，得知此中继不知道它，于是结束搬迁：项目留在那边并重新接受写入，这里什么都不会落地。回到 0.9.36 后，它的卡片会重新出现，而 **Accept**（接受）此时只会撤回它。

<a id="downgrade-0-9-34"></a>

### 退回 0.9.34 <kbd>0.9.35 新增</kbd>

退回是安全的：`oar update --to 0.9.34` 或 `npm install -g @oar-sh/oar@0.9.34`。在 git 检出中：`git checkout v0.9.34`、`npm ci`，然后重启中继。0.9.34 会直接在已更新的数据库上启动：它忽略新的表和列，也不去动它们。退回后会变回的内容：

- **项目只是看不到，并没有消失。** 0.9.34 没有项目视图、没有项目页面，`relay_tool` 中也没有项目操作。项目、项目历史、会话的项目以及已归类的卡片都留在数据库中。在 0.9.34 下，处理项目的会话所产生的卡片仍会归在其切片下。回到 0.9.35 后，它们会重新出现。
- **等待发往已配对的中继的更新继续等待。** 0.9.34 不会投递它们。回到 0.9.35 后，它们会在启动时按顺序发出；等待超过 14 天的更新则会被丢弃，提出它的会话会收到通知。
- **退回前先确定搬迁。** 未确定的搬迁在 0.9.34 下保持打开，也不会有任何东西去询问对方中继。回到 0.9.35 后，搬迁会在启动时恢复并照常确定。如果可以，请先确定或完成搬迁。
- **在 0.9.34 下，已暂停的项目不再搁置智能体会话**；不会有卡片，会话直接启动。

<a id="downgrade-0-9-33"></a>

### 退回 0.9.33 <kbd>0.9.34 新增</kbd>

退回是安全的：`oar update --to 0.9.33` 或 `npm install -g @oar-sh/oar@0.9.33`。在 git 检出中：先 `git checkout v0.9.33`，再 `npm ci`，然后重启中继。0.9.34 没有添加迁移，也没有添加表。退回后会有这些变化：

- **0.9.33 保留已存储的权限，但会忽略它们。** **Create session groups**（创建会话分组）的级别留在数据库中，每个 **Allow for this session**（在此会话中始终允许）也留在该对话的中继解锁记录旁边。0.9.33 不在任何地方显示它们，Settings 和 `list_relays` 里都没有；不把它们算作已解锁的中继，锁定的中继仍然锁定；只在删除该对话的解锁记录时一并删除它们。回到 0.9.34 后，级别和已允许的会话都会重新出现。
- **在 0.9.33 上，智能体不会创建分组。** 智能体启动会话时如果指定了一个不存在的分组，会话将不属于任何分组，并附带一条说明：只有你才能创建分组；无论存储的级别是什么，都不会显示卡片。智能体在 0.9.34 上创建的分组会保留；在 0.9.33 上，分组的最后一个会话离开后，它同样会消失。

<a id="downgrade-0-9-32"></a>

### 退回 0.9.32 <kbd>0.9.33 新增</kbd>

`oar update --to 0.9.32` 就够了，`npm install -g @oar-sh/oar@0.9.32` 也可以。在 git 检出中：先 `git checkout v0.9.32`，再 `npm ci`，然后重启中继。

- **没有数据库步骤。** 0.9.33 没有添加迁移和设置，也不保存任何 Copilot 选项：它在每个 Copilot 会话启动时对其进行设置。
- **在 Copilot CLI 1.0.113 及更高版本上，Copilot 会再次出问题。** 0.9.32 按旧版 CLI 所需的方式启动 Copilot 运行时，而这些版本会拒绝这种方式：每一轮 Copilot 和 OpenAI 都会失败，模型列表和会话导入也会失败。只有 1.0.112 或更旧的 Copilot CLI 才能配合 0.9.32 工作，而 0.9.33 又会拒绝它。
- **`oar update --to 0.9.32` 由 0.9.33 运行。** 它用 `--ignore-scripts` 安装，在 Termux、32 位 ARM 和 FreeBSD 上会先检查构建工具。如果 0.9.32 的绑定无法构建，它会保留中继正在使用的绑定（两者都带 better-sqlite3 13.0.3），0.9.32 就用它启动。之后的更新又由 0.9.32 运行，没有这项检查。如果改用 `npm install -g @oar-sh/oar@0.9.32`，之后请在 Termux、32 位 ARM 和 FreeBSD 上运行 `oar build-native`。
- **页面会再次从 jsDelivr 和 cdnjs 加载它的库，** 没有页面策略，智能体从其他网站链接的图片和视频也会再次加载，在对话和 **🖼️ Media** 中都是如此。
- **0.9.32 启动时可能再次写入一个空的 SDK 状态记录；** 0.9.32 照常读取它。

<a id="downgrade-0-9-31"></a>

### 退回 0.9.31 <kbd>0.9.32 新增</kbd>

`oar update --to 0.9.31` 就够了，`npm install -g @oar-sh/oar@0.9.31` 也可以。在 git 检出中：先 `git checkout v0.9.31`，再 `npm ci`，然后重启中继。

- **没有数据库步骤。** 0.9.32 没有添加迁移，也不保存任何 0.9.31 无法读取的内容。因停滞而失败的一轮会保留它的系统提示。
- **预览上限重新由 `previews.maxLive` 决定。** 0.9.31 不读取 **Maximum live previews**（实时预览上限）；保存的值留在数据库中，不起任何作用。上限是 `config.json` 中的 `previews.maxLive`，没有该项时为 8，`previews.maxLive: 0` 又表示 8。生效中的预览会一直保留，直到被关闭。回到 0.9.32 后，保存的滑块值会再次生效。
- **Claude 的计量条可能再次消失。** 0.9.31 会原样显示保存的 Claude 读数，包括从更早一轮保留下来的计量条（不带说明其新旧的提示）以及窗口已经重置的计量条，直到下一轮 Claude 替换它。此后，只读到部分上限的一轮会再次替换计量条，每一轮 Claude 结束时也会再次扫描对话记录。没有计量条的卡片会再次说该会话通过 API 密钥或第三方提供商登录，即使保存的读数是一次失败或超时的上限读取也是如此。
- **`relay_info` 再次列出全部内容。** 智能体传入 `provider` 和 `verbose` 时，它会把它们列在 `ignored` 中，`relay_tool` 的结果也会再次带缩进。
- **Grok** 会再次在 20,000 字节处截断工具结果，除非 worker 的环境设置了 `GROK_MAX_MCP_OUTPUT_BYTES` 或 `MAX_MCP_OUTPUT_BYTES`。新对话的第一次中继工具调用可能再次失败，工具调用前后的文本会再次粘在一起，用量卡片也不再说明它为什么没有数字。
- **Inbox 打开时显示 All。** 0.9.31 不读取 0.9.32 保存在浏览器中的 Inbox 视图，而保存你的 **Mine**（我的）或 **Agents**（智能体）选择的旧键已被 0.9.32 删除。**Unanswered**（未回答）、**This relay**（此中继）、分组和折叠都不存在。回到 0.9.32 后，Inbox 会恢复成你离开时的样子；这期间你在 0.9.31 下选择的 **Mine** 或 **Agents** 会被丢弃。
- **🔥 回到 5 分钟。** 0.9.31 会忽略你设置的窗口，使用固定的 5 分钟；🔥 是否开启会保留。回到 0.9.32 后，你设置的窗口会恢复。
- **静默的 Claude 轮次会再次占住对话**，直到你按下 **Stop**（停止）；如果 Claude Code 忽略了 Stop，则直到你使用 **☠️ Kill session**（强制结束会话）。0.9.31 只会把这样的静默写入 worker 的日志。
- **已配对的中继**：0.9.32 上的 Inbox 会不分组地列出 0.9.31 中继的项目，0.9.31 上的 Inbox 会忽略 0.9.32 中继发来的分组。

<a id="downgrade-0-9-30"></a>

### 退回 0.9.30 <kbd>0.9.31 新增</kbd>

`oar update --to 0.9.30` 就够了，`npm install -g @oar-sh/oar@0.9.30` 也可以。在 git 检出中：先 `git checkout v0.9.30`，再 `npm ci`，然后重启中继。

- **没有数据库步骤。** 0.9.31 没有添加迁移，也不保存任何 0.9.30 不读取的内容。压缩后的对话仍留在创建它们时所用的提供商上。
- **Copilot 开关保持原值。** 只有一种情况不同：如果在 0.9.31 下，为使用中的中继保持 Copilot 开启的数据库更新失败了，开关就仍未设置。0.9.30 会在启动时再次运行该更新，成功时会让 Copilot 保持开启，与 0.9.31 下次启动时的做法相同。如果再次失败，0.9.30 不会让 Copilot 保持关闭：它会根据 Copilot CLI 决定开关（已安装且运行过一次时开启，否则关闭），并保存这个结果。如果这个结果也无法保存，0.9.30 会在启动后立即停止，因为它第一次读取开关时就会出错。
- **回到 0.9.31 后**，开关仍是它当时的值。

<a id="downgrade-0-9-29"></a>

### 退回 0.9.29 <kbd>0.9.30 新增</kbd>

`oar update --to 0.9.29` 就够了，`npm install -g @oar-sh/oar@0.9.29` 也可以。在 git 检出中：先 `git checkout v0.9.29`，再 `npm ci`，然后重启中继。

- **没有数据库步骤。** 0.9.29 可以在现有的数据库上启动和运行。Copilot 开关所保存的设置是 0.9.29 从不读取的。
- **Copilot 会重新开启**，无论它的开关原来是什么状态，就像在 0.9.29 中一直那样；Copilot 对话也会重新接受消息。
- **空对话又会被迁移**：迁移发生在保存设置时，而不是启动时。在 Grok 选项卡中每次保存，都会在 Grok 开启时把尚未发送消息的对话从 Copilot 迁移到 Grok，在 Grok 关闭时从 Grok 迁移到 Copilot。关闭 Claude 或 Claude API，以及移除 OpenAI、Cursor、DeepSeek 或 Claude API 的密钥，都会把该提供商的空对话迁移到 Copilot。因此，在 0.9.30 下 Grok 关闭期间留在 Grok 上的空对话，会在下一次于 Grok 选项卡中保存时被迁移，而不只是在再次关闭时；其他提供商上的空对话只会在再次关闭或移除密钥时被迁移。
- **回到 0.9.30 后**，开关会恢复原来的值。

<a id="downgrade-0-9-28"></a>

### 退回 0.9.28 <kbd>0.9.29 新增</kbd>

`oar update --to 0.9.28` 就够了，`npm install -g @oar-sh/oar@0.9.28` 也可以。在 git 检出中：先 `git checkout v0.9.28`，再 `npm ci`，然后重启中继。

- **没有数据库步骤。** 两个版本使用相同的数据库结构。
- **推送通知照常工作。** 0.9.28 会重新用回 `web-push` 包，并用数据库中同样的密钥签名，因此原来那些设备会继续收到通知。
- **归档不再取消排队消息：** 在那个版本中，已为某个对话排队的定时提示词、中继事件或续发消息，可能会在你归档该对话后让它再次启动。

<a id="downgrade-0-9-27"></a>

### 退回 0.9.27 <kbd>0.9.28 新增</kbd>

`oar update --to 0.9.27` 就够了，`npm install -g @oar-sh/oar@0.9.27` 也可以。在 git 检出中：先 `git checkout v0.9.27`，再重启中继。

- **没有数据库步骤。** 0.9.27 会忽略迁移 0042 添加的三列。
- **迟到的回复不再送达。** 已记录但尚未送达的迟到的回复会一直不送达。不等待就发出的提示词会再次以 `turn_end` 唤醒监视者，与 0.9.28 之前一样。
- **循环保护重新固定为 30。** 0.9.27 会忽略 **Loop guard**（循环保护）设置，以及你回答过 **Allow for this session**（在此会话中始终允许）的那些对话：它在每个对话中都在 30 条提示词之后询问。两者都会保存下来，供以后再次更新时使用。
- **各个开关恢复原样。** 0.9.27 会再次读取它保存的功能开关值，因为什么都没有删除：你曾设为关闭的开关在那里又是关闭的。
- **扩展引擎回来了。** 0.9.27 会再次读取保存的 **Copilot engine**（Copilot 引擎），它的 `oar copilot` 下次运行时会再次把全局包装器写入 `~/.copilot/extensions/web-relay/`。
- **Copilot CLI 保留。** 从 **Settings → Providers → Copilot**（设置 → 提供商 → Copilot）安装的 CLI 仍然装着，0.9.27 会使用它。在那里，这一行又变成只读的，而在中继运行期间安装或更新的 CLI 需要重启中继。在 macOS 上，0.9.27 只在 `~/Library/Application Support/copilot/pkg` 中查找，而不在 CLI 存放各个版本的 `~/Library/Caches/copilot/pkg` 中查找，因此会退回到扩展引擎。
- **之后再回到 0.9.28** 时：由 0.9.27 发出、且回复没有被任何等待收到的提示词，会在那时得到它的迟到的回复，只要 0.9.27 仍保留着它（一天）。回复已被某次等待收到的提示词则不会。

<a id="downgrade-0-9-26"></a>

### 退回 0.9.26 <kbd>0.9.27 新增</kbd>

`oar update --to 0.9.26` 就够了，在 npm 12 下也是如此：0.9.26 不运行任何安装脚本。`npm install -g @oar-sh/oar@0.9.26` 也可以；如果安装程序把 OAR 装在 `~/.oar/npm` 中，`curl -fsSL oar.sh/install | OAR_VERSION=0.9.26 sh` 效果相同。在 git 检出中：先 `git checkout v0.9.26`，再重启中继。

- **先移除已配对的中继。** 退回之前，请在 **Settings → Relays**（设置 → 中继）中移除每台已配对的中继，之后再重新配对。0.9.26 不知道密钥，它每分钟都会把自己的中继令牌发给它认为使用该令牌的每台已配对中继。0.9.27 保存密钥配对和不带令牌的配对时，用的是一个固定的占位符，因此 0.9.26 发送的是这个占位符，对方中继会拒绝它，那一行显示 *unauthorized*（未授权）；但手动编辑过的条目仍会收到令牌。
- **中继令牌。** 0.9.26 从 `config.json` 读取令牌，而该文件中已经没有令牌了，因此它每次启动都会临时生成一个，并对所有人应答 `401`。请在那里运行 `oar setup --new-token`：它会把新令牌写入 `config.json` 并显示出来。
- **浏览器需要重新登录。** 0.9.26 不知道浏览器会话：它会忽略迁移 0041 添加的表，每个浏览器都会看到登录框。用 `oar setup --new-token` 给出的令牌登录。
- **没有数据库步骤。** 0.9.26 会忽略 0.9.27 添加到数据库中的内容。
- **之后再回到 0.9.27** 时：`oar setup --new-token` 写入 `config.json` 的令牌会再次成为中继令牌（以哈希形式保存），网页界面会显示 *The relay token was changed outside OAR*：如果是你自己做的，关闭它即可。你在退回之前于 0.9.27 上生成的令牌将不再有效。

<a id="downgrade-0-9-25"></a>

### 退回 0.9.25 <kbd>0.9.26 新增</kbd>

`oar update --to 0.9.25` 就够了，在 npm 12 下也是如此：0.9.25 不运行任何安装脚本。`npm install -g @oar-sh/oar@0.9.25` 也可以；如果安装程序把 OAR 装在 `~/.oar/npm` 中，`curl -fsSL oar.sh/install | OAR_VERSION=0.9.25 sh` 效果相同。在 git 检出中：先 `git checkout v0.9.25`，再重启中继。

- **没有数据库步骤。** 0.9.26 没有迁移。
- **0.9.25 的不同之处。** 这些设置会回到 **General** 上原来的位置，并保留它们的值；上次打开的是 **Appearance**（外观）的浏览器会打开 **General**。公式重新遵循 0.9.25 的规则，Claude、Claude API 和 DeepSeek 在 *plan* 中带列表行的回复又会生成计划看板。在 0.9.26 上生成的看板保留完整的计划。

<a id="downgrade-0-9-24"></a>

### 退回 0.9.24 <kbd>0.9.25 新增</kbd>

`oar update --to 0.9.24` 就够了，在 npm 12 下也是如此：0.9.24 不运行任何安装脚本。如果安装程序把 OAR 装在 `~/.oar/npm` 中，`curl -fsSL oar.sh/install | OAR_VERSION=0.9.24 sh` 效果相同。在 git 检出中：先 `git checkout v0.9.24`，再 `npm ci`。

- **没有数据库步骤。** 0.9.24 会忽略新的表和列。迁移 0039 的触发器会保留，并继续为索引记录新消息；你再次更新时，0.9.25 会处理这些消息。如果你要手动移除索引，请先删除它的两个触发器，再删除它的三张表：在触发器之前删除的表会让每条新消息都失败。
- **0.9.24 没有的功能。** 没有媒体库，也没有每日图片上限：图片轮次重新不受上限限制，失败的图片轮次会像 0.9.25 之前一样回到队列。你的图片预设和上限会保存下来，供以后更新使用。

<a id="downgrade-0-9-23"></a>

### 退回 0.9.23 <kbd>0.9.24 新增</kbd>

0.9.23 需要 koffi 的安装脚本，而 0.9.24 的 `oar update --to 0.9.23` 不传入 `--allow-scripts`。在 npm 12 下，koffi 因此会缺少它。请改用 npm 退回：

```bash
npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi
```

如果安装程序把 OAR 装在 `~/.oar/npm` 中，请再次运行安装程序：`curl -fsSL oar.sh/install | OAR_VERSION=0.9.23 sh`，它会自己允许这些脚本。使用 npm 10 或 11 时，`oar update --to 0.9.23` 就够了。在 git 检出中：先 `git checkout v0.9.23`，再 `npm ci`。

- **数据库不需要任何步骤。**
- **在 0.9.24 上做出的模型选择不会带回去。** 对于 Claude、Claude API、Cursor、Grok 和 DeepSeek，0.9.23 显示的是更新时已开启的模型，OpenAI 则会再次提供所有模型。Copilot 保留它的选择。
- **SDK 文件夹。** 0.9.23 不使用状态文件夹中的 `sdks/`。等不再有 0.9.24 中继运行时删除它。

<a id="downgrade"></a>

### 退回 0.9.22 <kbd>0.9.23 新增</kbd>

0.9.22 需要 `@oar-sh/oar`、better-sqlite3 和 koffi 的安装脚本，而 0.9.23 的 `oar update --to 0.9.22` 只写明了 koffi。在 npm 12 下，旧的 SQLite 模块因此没有绑定，中继无法启动。请直接用 npm 退回，它会保留旧的列表：

```bash
npm install -g @oar-sh/oar@0.9.22 --allow-scripts=@oar-sh/oar,better-sqlite3,koffi
```

如果安装程序把 OAR 装在 `~/.oar/npm` 中，请改为再次运行安装程序：`curl -fsSL oar.sh/install | OAR_VERSION=0.9.22 sh`，它会传入同样的列表。使用 npm 10 或 11 时，`oar update --to 0.9.22` 就够了。数据库不需要任何步骤。

<a id="channels"></a>

## 通道

有两个通道：*stable* 和 *beta*。beta 版本形如 `0.9.19-beta.1`，排序时低于相同编号的 stable 版本。

中继没有通道设置。它跟随所运行版本的通道：beta 版本跟随 beta，其他版本都跟随 stable。这既适用于它自己的检查，也适用于 `oar update`。

| 你想要 | 这样做 |
|---|---|
| 从一开始就使用 beta | 用 `OAR_CHANNEL=beta` 安装；参见[安装](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#unix-options) |
| 把 stable 安装切换到 beta | 运行一次 `oar update --beta` |
| 继续留在 beta | 什么都不用做 |
| 回到 stable | `oar update --to <stable version>`，例如 `oar update --to 0.9.10`。运行 stable 版本的中继会重新跟随 stable |

只要清单在 beta 下列出的版本比正在运行的版本更新，beta 中继就会收到该版本的提示，无论它是什么版本。当 beta 条目列出的是 stable 版本时（例如 0.9.19，两个条目都列出了它），beta 中继会升级到该版本，并从此跟随 stable。要换到更旧的版本，需要使用 `--to`。

<a id="touches"></a>

## 更新不会改动的内容

| | 更新之后 |
|---|---|
| 状态文件夹、配置文件、上传文件、日志 | 不会改动。参见[文件与文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) |
| 早期版本保存在包内的数据 | <kbd>0.9.14 新增</kbd> 在更新安装期间、npm 删除旧版本之前复制到 `data/rescued-package-data/<time>/`，并在下次启动时接管。<kbd>0.9.23 新增</kbd> 现在不再复制：从 0.9.13 或更早版本更新时，请先自己把数据复制出来。参见 [0.9.23 的升级说明](#upgrade-0-9-23) |
| 数据库 | 保留。版本所需的迁移会在首次启动时自动运行。<kbd>0.9.20 新增</kbd> 在迁移之前，新版本的第一次启动会把数据库复制到 `backups/`，并保留最近的两份副本。参见[备份](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup) |
| 已安装的应用 | 网页界面由中继提供，因此会随中继一起变化。已安装的应用在启动时切换到新版本，你无需重新安装。参见[安装为应用](https://github.com/oar-sh/oar/wiki/%E5%B0%86-OAR-%E5%AE%89%E8%A3%85%E4%B8%BA%E5%BA%94%E7%94%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#updates) |
| 正在运行的会话 | 见下文 |
| 智能体 SDK | <kbd>0.9.24 新增</kbd> 新版本的 SDK 版本会在它首次启动时，在后台为正在使用的提供商下载。中继还会保留之前的版本，并删除更旧的版本。参见[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks) |
| 提供商 CLI | 不会更新。见下文 |

<a id="sessions"></a>

### 正在运行的会话

重启会等到没有轮次在运行，然后中继用新代码重新启动。更新之前启动的智能体进程在重新启动之前仍运行旧代码。会话的智能体在启动时获知它的工具。0.9.10 版本就是一个例子：更新之前已在运行的会话，在其智能体重启之前，既不提供 [`remote_relay`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)（现为 `relay_tool`）的 `subscribe`，也不提供其 `usage`。在 0.9.11 中，更新之前启动的 worker 无法向重启后的中继报告它的[后台任务](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)。在 0.9.12 中，命令的[控制台](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#console)需要更新之后启动的智能体，任务面板中 Grok 的终端也一样。在 0.9.13 中，[管道到 `tail` 的命令的标记](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tail)需要更新之后启动的智能体，因为命令行由智能体报告。对空闲会话使用 [**Kill session**](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#kill)（强制结束会话）会重启它，下一条消息会启动一个新的智能体。参见[重启与恢复](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<kbd>0.9.21 新增</kbd> 从 0.9.21 起，中继会自动做这件事：会话一旦空闲，它就会把运行旧代码的智能体进程替换为运行新代码的进程，通常在会话最后一轮之后约 10 分钟。对话及其消息都会保留；无需手动做任何事。这也包括在更新到 0.9.21 之前启动的进程。<kbd>0.9.48 新增</kbd> 始终忙碌的会话也会被替换，在它的某一轮结束几秒后。参见[更新后的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)。

<a id="provider-clis"></a>

### 提供商 CLI

OAR 只更新它自己。[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#cli)、[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#cli) 和 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#needs) 的命令行工具是独立的程序；参见[安装或更新提供商的 CLI](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#cli)。

<a id="caveats"></a>

## 值得了解

- **全局安装上的 Cursor。** <kbd>0.9.14 新增</kbd> Cursor 智能体的存储位于中继数据文件夹中的 `cursor-agents`，因此更新不会再替换它们。在 0.9.14 之前，它们默认位于包文件夹内，存储被更新删除的对话会得到一个新的智能体。参见[文件与文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#outside)和 [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **Windows。** 全局安装从 OAR 状态文件夹（`%APPDATA%\oar`）而不是包文件夹运行中继，因此更新可以在中继运行时替换该包。自启动条目启动的是已安装的包；参见[自启动](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="checkout"></a>

## git 检出

检出从不自我更新，**Update** 和 `oar update` 对它都不起作用。请拉取、安装，然后用对话 `︙` 菜单中的 [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)（重启网页中继）重启中继：

```bash
git pull
npm install
```

<kbd>0.9.20 新增</kbd> 每个新提交第一次启动时，会在迁移之前把数据库备份到 `server/backups/`，与全局安装上的新版本一样。参见[安装](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#checkout)。

<a id="upgrade-notes"></a>

## 升级说明

更新需要你执行的步骤，最新版本排在最前。未列出的版本不需要任何步骤。

<a id="upgrade-0-9-48"></a>

### 0.9.48 <kbd>0.9.48 新增</kbd>

在全局安装上，0.9.48 不需要你做任何事。变化如下：

- **两个数据库迁移，0079 和 0080；** schema 版本为 80。它们添加列，不改变任何数据：切片自己的目标分支（每个已有切片都为空，即沿用项目的目标分支）和 **Keep awake**（每个已有会话都为关闭）。开启备份时，中继会先写一份以 0.9.47 命名的数据库副本（`oar-0.9.47-<date and time>-pre-update.db`）；[退回 0.9.47](#downgrade-0-9-47)用的就是它。备份关闭时，请先运行 [`oar backup`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **忙碌会话的 worker 会在更新后的两轮之间重启一次**，以便[运行新代码](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)。届时用 Claude Code 自己的 CronCreate 或 ScheduleWakeup 设置的计时器会结束；任何必须在重启后继续存在的东西，请使用中继定时提示词。
- **默认情况下你已有的东西都不会改变：** **Stop idle session workers after** 一开始为 **Never**。
- **已配对的中继：** 切片目标分支需要项目的所属中继运行 0.9.48；较旧的中继会拒绝它。

<a id="upgrade-0-9-47"></a>

### 0.9.47 <kbd>0.9.47 新增</kbd>

在全局安装上，0.9.47 不需要你做任何事，除非你的脚本或智能体用智能体令牌向会话发送提示词。变化如下：

- **两个数据库迁移，0077 和 0078；** schema 版本为 78。它们添加列，不改变任何数据：每个机密的描述、机器人关联的模式（每个已有关联为 *all*），以及消息来自的渠道。开启备份时，中继会先写一份以 0.9.46 命名的数据库副本（`oar-0.9.46-<date and time>-pre-update.db`）；[退回 0.9.46](#downgrade-0-9-46)用的就是它。备份关闭时，请先运行 [`oar backup`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **用智能体令牌直接发出的提示会被拒绝**，返回 403 `AUTH_RELAY_TOOL_REQUIRED`。请使用 `relay_tool` `send`；对于你自己使用 `oar agent-token` 的脚本，请打开 **Direct prompts from host scripts**。参见[来自智能体和脚本的提示](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#prompts)。
- **机器人关联之后，`notify` 要在会话的 worker 重启一次后才会出现。** worker 在机器人关联到聊天之前启动的会话，直到下一次启动才提供它。
- **默认情况下你已有的东西都不会改变：** **Direct prompts from host scripts** 一开始是关闭的，每个机器人关联都继续发送每条回复，任何流水线都不会跳过失败的步骤，除非它写明 `failure: { skip: true }`。

<a id="upgrade-0-9-46"></a>

### 0.9.46 <kbd>0.9.46 新增</kbd>

在全局安装上，0.9.46 不需要你做任何事，但从现在起，较旧的 OAR 会拒绝较新版本写过的数据库，你 `PATH` 上的较旧 `oar` 也会拒绝运行中继。变化如下：

- **首次启动时运行四个数据库迁移，0073–0076。** 0073 添加流水线 **Agents may run and control** 开关所用的表（没有行的流水线即为关闭）；0074 给队列添加两列，记录一轮及其第一个工具启动的时间，给中继事件添加一个计数器，并添加一个索引；0075 添加会话的工具选择（此前的每个会话都为空：它们的所有工具都保持开启）；0076 添加流水线自带的脚本及其修订版所用的表（`pipeline_scripts`、`pipeline_script_revisions`），以及列 `pipeline_runs.scripts_json`（此前的每次运行为空）。它们添加表、列和一个索引，不改变任何数据。
- **数据库会记录它的 schema 版本**（0.9.46 为 76），`/api/status` 把它显示为 `schemaVersion`。比该 schema 更旧的 OAR 会拒绝在该数据库上启动：它不改变其中的任何内容，并以退出代码 78 和 `DB_SCHEMA_NEWER` 停止。0.9.45 及更早版本不读取它，因此[退回 0.9.45](#downgrade-0-9-45)仍然有效；从添加了迁移的更高版本退回 0.9.46，则意味着恢复一个在那个版本首次运行之前所做的备份。参见[安装和启动](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#starting)。
- **更新之前先备份。** 开启备份时，中继会在新版本首次运行之前复制数据库，并以之前运行的版本命名（`oar-0.9.45-<date and time>-pre-update.db`）。备份关闭时，或为了你自己的副本，请先运行 [`oar backup`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **`oar` 会在每个命令之前对照中继检查它的版本**（只有 0.9.46 及更新版本这样做）。比中继或数据库的 schema 更旧的会拒绝运行中继或写入其数据的命令，退出代码为 78 和 `CLI_VERSION_MISMATCH`。`npm install -g` 之后立刻，新的 `oar` 配着仍在运行的旧中继只拒绝 `start`；`oar update` 和 `oar restart` 会像以前一样把中继移到新版本。参见[版本检查](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#version-check)和[这台机器上的另一个 oar](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#another-oar)。
- **数据库的临时文件移到数据文件夹中的 `tmp/`，**位于数据库自己的磁盘上，现在那块磁盘需要空间；系统 TEMP 盘已满不再会让数据库写入失败。参见[中继暂停受理](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#storage-hold)。
- **中继会在首次启动时下载 Claude Agent SDK 0.3.354**，与每次 SDK 升级一样。
- **已配对的中继：** 智能体只有在已配对的中继运行 0.9.46 或更新版本时，才能在那里读取或写入[流水线自带的脚本](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#scripts)；较旧的会被拒绝，在发送任何内容之前返回 409 `REMOTE_RELAY_UNSUPPORTED`。
- **默认情况下你的任何东西都不会改变：** 每个会话保留每个工具，工具默认值全部开启，安全文件夹列表为空，每条流水线的 **Agents may run and control** 都是关闭的，新的每日音频上限为 USD 2。
- **没有新的软件包。** 根 `package.json` 和 `package-lock.json` 只更改它们的版本。0.9.45 的 **Update** 按钮和 `oar update` 会像以前一样安装 0.9.46。
- **从 0.9.44 或更早版本升级时，**[0.9.45 的说明](#upgrade-0-9-45)同样适用。
- **可以退回 0.9.45。** 参见[退回 0.9.45](#downgrade-0-9-45)。

<a id="upgrade-0-9-45"></a>

### 0.9.45 <kbd>0.9.45 新增</kbd>

在全局安装上，0.9.45 不需要你做任何事，但低于 *full* 的配对会拒绝更多操作，以 `auto` 启动 Claude、Claude API 或 DeepSeek 对话会被拒绝。变化如下：

- **首次启动时运行九个数据库迁移，0061–0064、0066–0068、0070 和 0072。** 0061 添加流水线、它们的修订版和授权；0062 添加它们的运行和步骤；0063 添加流水线步骤复用的会话、会话上的流水线引用和 GPU 队列；0064 添加机密存储；0066 添加流水线的 webhook 和中继计划上的目标类型；0067 添加步骤传递的文件及其在中继之间的副本，以及图片预订上的流水线列；0068 添加此中继关联到已配对中继项目的分组；0070 添加会话的工具策略（只为流水线创建的会话设置）；0072 添加两张开关用的表：每个开关被设成的值，以及它的切换记录（在那里没有值的开关是关闭的）。它们添加表和列，不改变任何数据。
- **起初没有设置流水线目录，** 所以脚本步骤在工作区根目录中运行（两者都没有的中继不运行脚本）。设置 **⚙️ Settings → Security → Pipeline folder**（⚙️ 设置 → 安全 → 流水线目录），即可把流水线的工作放在专用目录中。参见[流水线目录](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#folder)。
- **运行不同版本的已配对中继。** 已配对中继上的脚本步骤、调用和 `offline: skip`，需要那台中继运行 0.9.45、双向都是 *Full*，并在那里为此中继开启 **run pipeline scripts**（运行流水线脚本）；较旧的中继会让步骤失败。已配对中继的项目页面和把分组关联到它的项目，也需要它运行 0.9.45（`PROJECT_HOME_OUTDATED`）。较旧的中继没有流水线：发给它的 `relay_tool` 流水线调用会以 409 `REMOTE_RELAY_UNSUPPORTED` 被拒绝。参见[已配对中继上的步骤](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired)。
- **低于 *full* 的配对会拒绝更多操作。** 已配对中继的智能体不能再超出此中继对该配对设置的权限去更改这里的项目。需要时，请在 **⚙️ Settings → Relays**（⚙️ 设置 → 中继）中提高该配对的权限。
- **以 `auto` 启动 Claude、Claude API 或 DeepSeek 对话会被拒绝，**错误为 `MODEL_REQUIRED`：在那里 `auto` 不指定任何模型，所以脚本和智能体必须指定一个。不带模型的启动以前就会被拒绝；不带模型的 `relay_tool` `create_session` 仍会在该提供商提供时沿用发起调用的会话的模型。
- **没有新的包。** 根目录的 `package.json` 和 `package-lock.json` 只改变了版本号。0.9.44 的 **Update** 按钮和 `oar update` 会像以前一样安装 0.9.45。
- **从 0.9.43 或更早版本升级时**，[0.9.44 的说明](#upgrade-0-9-44)同样适用。
- **退回 0.9.44** 是可以的；请先取消需要结束的运行，开关的值会留在数据库中。参见[退回 0.9.44](#downgrade-0-9-44)。

<a id="upgrade-0-9-44"></a>

### 0.9.44 <kbd>0.9.44 新增</kbd>

在全局安装上，0.9.44 不需要你做任何事，但写入已配对中继上项目的脚本和智能体会看到新的回答。变化如下：

- **首次启动时运行两个数据库迁移，0059 和 0060。** 0059 添加 `project_claim_releases`（此中继的会话在已配对中继的项目上持有的认领及其释放）。0060 添加 `relay_held_answers`（已配对中继离开期间，你对它的卡片给出的回答）和 `relay_answer_receipts`（已配对中继送达这里的回答）。两者都不改变任何数据。
- **运行不同版本的已配对中继。** 发给运行 0.9.43 或更早版本中继的带 `version` 的写入，会以 `PROJECT_HOME_OUTDATED` 被拒绝；省略版本，或者更新那个中继。发往这样的中继的认领释放，会等到它运行 0.9.44 时才生效。已归档会话的卡片只会从运行 0.9.44 的已配对中继显示。参见[已配对的中继上的项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired)。
- **一对中继的两边都需要 0.9.44，才能跨中继回答卡片。** 在此之前，每张卡片都和以前一样在它自己的中继上回答。
- **在这里回答已配对中继的卡片，取决于那台中继为此中继设置的级别。** 要在这个 Inbox 中回答它的提问、提问卡片、计划卡片和搬迁，那台中继为此中继设置的条目需要 **prompt**（发送提示词）或 **full**（完全访问）；审批和 Claude Cloud 的工具权限需要由它的所有者设置的 **full**。设为 **read**（只读），或者此中继以单向方式添加了那一台时，它们仍在那里回答。参见[已配对中继的卡片](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired-answers)。
- **在此更改之前保存的 Telegram 提示词保留旧的标记，** 即无法核实的智能体提示词的标记。只有升级后发送的消息才会显示为你自己的话。
- **在已配对中继离开期间写入其项目的脚本和智能体**，以前部分写入会得到 `"status": "queued"`；现在会得到 `PROJECT_HOME_OFFLINE`，应在该中继应答后重试。升级前 0.9.43 排队的更新会送达，每条一次，按顺序，除非它们已等待 14 天而过期。
- **被更早的归档取消的卡片仍然是取消状态。** 只有从 0.9.44 起的归档才会保留会话的卡片。
- **没有新的包。** 根目录的 `package.json` 和 `package-lock.json` 只改变了版本号，智能体 SDK 的固定版本没有变化。0.9.43 的 **Update** 按钮和 `oar update` 会像以前一样安装 0.9.44。
- **从 0.9.42 或更早版本升级时**，[0.9.43 的说明](#upgrade-0-9-43)同样适用：迁移 0056、没有模型的 Copilot 对话、在脚本中指定模型，以及首次启动时重写的 Windows 启动器。
- **退回 0.9.43** 是可以的；不要在对方中继可能已经接受的搬迁上使用它强制的 **Cancel move**。参见[退回 0.9.43](#downgrade-0-9-43)。

<a id="upgrade-0-9-43"></a>

### 0.9.43 <kbd>0.9.43 新增</kbd>

在全局安装上，0.9.43 不需要你做任何事，但开始对话的脚本必须指定模型。变化如下：

- **首次启动时运行一个数据库迁移 0056。** 它不改变任何表，只给旧的活跃对话加上模型：每个没有自己模型的活跃对话，会得到其提供商选项卡当时生效的默认模型（最后保存的那个，没有保存过时就是当时使用的那个）。已归档的对话不变。中继的日志会列出每个提供商有多少对话。
- **Copilot 对话不会被加上模型。** Copilot 从来没有自己的默认模型，因此迁移 0056 让没有模型的活跃 Copilot 对话保持原样。从网页界面发送时，这样的对话在下一次发送时使用输入区显示的模型。不带模型的计划任务、中继事件和智能体发送使用该对话的消息最后指定的模型，没有的话就不运行，并要求在 ⚙ 中选择模型。要让计划任务、事件或智能体继续使用这样的对话，请打开它并在 ⚙ 中选择模型。
- **脚本要指定模型。** 不带模型开始对话的 API 调用方和智能体会得到 `MODEL_REQUIRED` 以及可选模型的列表。参见[智能体启动会话时](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents)。
- **没有新的包。** 根目录的 `package.json` 和 `package-lock.json` 没有变化；Claude 智能体 SDK 仍是 0.3.319，它固定的锁文件把 10 个依赖升级到了更新的补丁或次要版本。0.9.42 的 **Update** 按钮和 `oar update` 会像以前一样安装 0.9.43。
- **Windows 自动启动：** 0.9.43 会在第一次启动时重写旧版 OAR 写下的启动器（你编辑过的保持不变）；[重启循环](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows-restart)从下一次登录或开机起生效。
- **开发者在 pull 之后：** Claude SDK 的锁文件变了；当 `npm test` 提示时，再运行一次 `npm run test:sdks`。
- **退回 0.9.42** 是可以的；如果 Windows 上开启了自动启动，先关闭它。参见[退回 0.9.42](#downgrade-0-9-42)。

<a id="upgrade-0-9-42"></a>

### 0.9.42 <kbd>0.9.42 新增</kbd>

在全局安装上，0.9.42 不需要你做任何事。变化如下：

- **首次启动时运行两个数据库迁移**：0054 添加 [Telegram 机器人](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)及其会话关联的表，0055 添加机器人已发送消息的表。两者都只添加表。机器人的令牌不在数据库中，而在中继的 `relay-secrets.json` 里该机器人名下。
- **没有新的包。** 运行时依赖没有变化；六个开发用包，包括智能体 SDK，已从根目录的 `package.json` 中移除。0.9.41 的 **Update** 按钮和 `oar update` 会像以前一样安装 0.9.42。
- **git 检出不再通过 `npm install` 安装智能体 SDK。** 它的中继会把它们下载到与全局安装相同的文件夹中。参见 [git 检出中的智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks-checkout)。
- **开发者在 pull 之后：** 运行 `npm ci`，它会从 `node_modules` 中移除 SDK 副本，然后在每个检出中运行一次 `npm run test:sdks`；文件夹缺失或固定版本变化时，`npm test` 会提示这个命令。从检出运行的中继：在重启前运行 `node bin/oar.js sdk install claude` 和 `cursor`，Windows 上还要运行 `koffi`，这样就没有对话需要等待下载。
- **退回 0.9.41** 是可以的，但可能会丢失机器人的令牌。参见[退回 0.9.41](#downgrade-0-9-41)。

<a id="upgrade-0-9-41"></a>

### 0.9.41 <kbd>0.9.41 新增</kbd>

0.9.41 不需要你做任何事。变化如下：

- **不运行任何数据库更新**：0.9.41 没有迁移。已保存的 xAI API 密钥只是中继现有设置表中多出的一行。没有新的软件包，运行时依赖也不变，因此不会重新安装任何东西。
- **更新到 0.9.41 由 0.9.40 的更新程序运行**，**Update** 按钮和 `oar update` 都一样：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.41`，然后重启中继，和以前一样。
- **Grok 以外的 worker 不再从中继环境中得到 `XAI_API_KEY`。** Grok 对话照旧登录：设置了 `XAI_API_KEY` 时用它，否则用主机的 `grok login`。参见 [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#credential)。
- **指名 `browser_tab_shared` 或 `browser_tab_unshared` 的订阅**保持不变，但只在 **Agents may use linked browsers** 打开期间带来标签页事件。参见[标签页事件](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#events)。
- **仍运行 0.9.40 的已配对的中继**保持自己的规则：无论它的设置如何，它都会把标签页事件发给它授予了浏览器访问权限的中继；对它的某个计划草稿卡片作答时，即使草稿所属的项目已归档或正在迁移，卡片也会关闭。
- **退回 0.9.40** 是安全的；没有需要撤销的迁移。参见[退回 0.9.40](#downgrade-0-9-40)。

<a id="upgrade-0-9-40"></a>

### 0.9.40 <kbd>0.9.40 新增</kbd>

0.9.40 不需要你做任何事。变化如下：

- **首次启动时运行两个数据库更新**（迁移 0052 和 0053）。它们只添加内容：项目切片的两列（merged 标记和计划草稿），项目的一列（草稿编号下限，每个项目为 0），以及一张保存中继最后一个草稿编号的表。已有的内容都不会改变。没有新的软件包，运行时依赖也不变，因此不会重新安装任何东西。
- **更新到 0.9.40 由 0.9.39 的更新程序运行**，**Update** 按钮和 `oar update` 都一样：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.40`，然后重启中继，和以前一样。
- **仍运行 0.9.39 的已配对的中继**如果保存着项目，不接受里程碑重命名、`append_note` 和 merged 标记：调用会回答所属中继较旧、未予应用，同一调用的其他变更会在那里完成。对其项目的紧凑 `read_project` 仍以紧凑形式返回：那个中继返回完整回答，由此中继生成紧凑回答。那个中继上的会话不能用 `project_relay: "this"` 关联到此中继的项目：它找不到这样的项目并拒绝；请从那个中继一侧关联。参见[已配对的中继上的项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#paired)。
- **退回 0.9.39** 是安全的；0.9.39 会忽略数据库更新添加的内容。参见[退回 0.9.39](#downgrade-0-9-39)。

<a id="upgrade-0-9-39"></a>

### 0.9.39 <kbd>0.9.39 新增</kbd>

0.9.39 的发布说明没有列出更新的步骤，也没有列出回退的步骤。会变化的：

- **浏览器关联在你打开之前一直关闭。** **Agents may use linked browsers**（智能体可以使用已关联的浏览器）默认关闭，每个已配对中继那一行上的 **may use my linked browsers**（可以使用我已关联的浏览器）也一样。参见[浏览器关联](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **下载更小。** npm 包不再带有 KaTeX 的 `.woff` 和 `.ttf` 字体；数学公式用它的 `.woff2` 字体绘制，Web 应用运行的每种浏览器本来就在用这些字体。

<a id="upgrade-0-9-38"></a>

### 0.9.38 <kbd>0.9.38 新增</kbd>

0.9.38 不需要你做任何事。变化如下：

- **没有数据库更新，也没有新的软件包。** 0.9.38 直接在 0.9.37 的数据库上启动，运行时依赖的版本与 0.9.37 相同。新的警告在读取项目时算出，不会保存；仓库提议保存在项目的变更记录中。
- **更新到 0.9.38 由 0.9.37 的更新程序运行**，**Update** 按钮和 `oar update` 都一样：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.38`，然后重启中继，和以前一样。
- **在 0.9.37 下保存的仓库行会保持原样**，含有不可见字符或双向控制字符、或分支中含有非 ASCII 空格的行也一样，提交检查会继续使用它。再次保存或提议这样的行会被拒绝。
- **仍在运行 0.9.37、并保存某个项目的已配对的中继**不接受仓库提议：智能体带有 `repo` 和 `branch` 的 `update_project` 会得到“the home relay is older: the repository proposal was not applied”，同一调用中的其他变更会在那里完成（回答中会列出它们）。参见[提议仓库](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#repo-proposal)。
- **仍在运行 0.9.37 的已配对的中继上的会话**在你重新打开它处理过的切片时不会收到通知：那个中继不接受这条消息。页面仍会把它算作“on a paired relay being told”；它因为那个中继较旧而被跳过，这一点只出现在此中继的日志中。
- **用 `project_changed` 监视此处项目的 0.9.37 中继**会按名称读到新的警告，例如 `warning verified_before_dependency on slice "<key>" (<id>)`。
- **退回 0.9.37** 是安全的；没有需要撤销的数据库变更。参见[退回 0.9.37](#downgrade-0-9-37)。

<a id="upgrade-0-9-37"></a>

### 0.9.37 <kbd>0.9.37 新增</kbd>

0.9.37 不需要你做任何事。变化如下：

- **没有数据库更新，也没有新的软件包。** 0.9.37 直接在 0.9.36 的数据库上启动，运行时依赖的版本与 0.9.36 相同。
- **更新到 0.9.37 由 0.9.36 的更新程序运行**，**Update** 按钮和 `oar update` 都一样：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.37`，然后重启中继，和以前一样。
- **仍在运行 0.9.36、并保存某个项目的已配对的中继**不会执行移动：智能体在那里的 `slices.move` 会得到“the home relay is older: slices.move was not applied”，同一调用中的其他变更会在那里完成（回答中会列出它们）。只做移动的调用在那里不会改变任何东西。此中继自己的项目中的移动不受影响。参见[移动切片](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#move-slice)。
- **用 `project_changed` 监视此处项目的 0.9.36 中继**会把移动到另一个里程碑读作 `warning on slice "<key>" (<id>)`。
- **由 0.9.36 中继创建的会话**在缺少其创建者谱系时仍然无法验证切片：拒绝信息会说明那个中继运行的是较旧的 OAR，不提供会话的谱系；那个中继更新后，它就可以验证了。
- **退回 0.9.36** 是安全的；没有需要撤销的数据库变更。参见[退回 0.9.36](#downgrade-0-9-36)。

<a id="upgrade-0-9-36"></a>

### 0.9.36 <kbd>0.9.36 新增</kbd>

0.9.36 不需要你做任何事。变化如下：

- **首次启动时运行两个数据库更新**（迁移 0049 和 0050）。它们只添加内容：一张表，存放等待你 **Accept**（接受）的搬迁；搬迁的两列，即 **Refuse**（拒绝）时给出的理由，以及 **Accept** 让搬迁保持打开的时长；以及两张用于项目用量的表。已有的内容都不会改变。没有新的软件包，运行时依赖也不变，因此不会重新安装任何东西。
- **更新到 0.9.36 由 0.9.35 的更新程序运行**，**Update** 按钮和 `oar update` 都一样：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.36`，然后重启中继，和以前一样。
- **项目用量从这个版本开始统计。** 更新之前运行的各轮不会被统计。
- **仍在运行 0.9.35 的已配对的中继**会像以前一样，立即接收搬迁给它的项目，不需要 **Accept**；可搬迁到的中继列表会注明这一点。它会忽略搁置，并拒绝搬迁给它的、带有已搁置里程碑的项目。参见[项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#accept)。
- **退回 0.9.35** 是安全的；请先完成或丢弃导入、取消搁置已搁置的里程碑，并回答等待你 **Accept** 的搬迁。参见[退回 0.9.35](#downgrade-0-9-35)。

<a id="upgrade-0-9-35"></a>

### 0.9.35 <kbd>0.9.35 新增</kbd>

0.9.35 不需要你做任何事。变化如下：

- **首次启动时运行五个数据库更新**（迁移 0044 至 0048）。它们只添加内容：项目表、归在切片下的卡片、发往已配对的中继的更新队列，以及搬迁记录。它们给对话添加一列，即会话所处理的项目，给事件订阅添加一列，即订阅所监视的项目。已有的内容都不会改变。运行时依赖不变。
- **更新到 0.9.35 由 0.9.34 的更新程序运行**，**Update** 按钮和 `oar update` 都一样：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.35`，然后重启中继，和以前一样。
- **仍在运行 0.9.34 的已配对的中继没有项目。** 它在 **Projects**（项目）中的那一行显示 *unavailable (OAR too old)*；项目页面上的 **Settings → Home relay**（设置 → 所属中继）会说明它无法接收该项目，因此搬迁到它会被拒绝，项目留在原处；智能体在它上面的项目操作会被拒绝，并说明那个中继运行的是较旧的 OAR。会话、分组以及两个中继之间的其他一切照常工作。参见[项目](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **退回 0.9.34** 是安全的；项目留在数据库中，只是看不到。参见[退回 0.9.34](#downgrade-0-9-34)。

<a id="upgrade-0-9-34"></a>

### 0.9.34 <kbd>0.9.34 新增</kbd>

0.9.34 不需要你做任何事。有这些变化：

- **没有迁移**，也没有新表。0.9.34 可以直接在 0.9.33 的数据库上运行。新权限保存在已有的位置：它的级别在应用设置 `remote_relay_agent_right_levels` 中，每个 **Allow for this session** 作为该对话中继解锁记录中的一行（`right:groups`）。运行时依赖没有变化。
- **经你允许，智能体可以创建会话分组。** **Create session groups** 默认为 **Ask**（询问），所以智能体指定一个还不存在的分组时，会通过卡片征求你的同意。参见[智能体与会话分组](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#groups)。
- **更新到 0.9.34 由 0.9.33 的更新程序运行，** **Update** 按钮和 `oar update` 都是如此：用中继找到的 npm 运行 `npm install -g --ignore-scripts @oar-sh/oar@0.9.34`，然后重启中继，和以前一样。使用 npm 11 时，这一步就已经会安装发布版 shrinkwrap 中的依赖树。npm 12 会忽略 shrinkwrap：和 0.9.33 一样，OAR 自己的依赖按其固定版本安装，而这些依赖自己的依赖按其版本范围允许的最新版本安装。
- **仍在运行 0.9.33 的已配对的中继不会为智能体创建分组。** 智能体在那里启动的会话不属于任何分组，智能体会得到说明；把那里的会话移入该中继没有的分组会被拒绝，什么也不会改变。加入已有的分组和以前一样。
- **退回 0.9.33** 是安全的；它会保留已存储的权限，但忽略它们。参见[退回 0.9.33](#downgrade-0-9-33)。

<a id="upgrade-0-9-33"></a>

### 0.9.33 <kbd>0.9.33 新增</kbd>

如果你使用 Copilot、OpenAI 或 OpenAI Image，0.9.33 需要 Copilot CLI 1.0.113 或更高版本。有这些变化：

- **没有迁移**，也没有新设置。数据库保持原样。
- **Copilot CLI 1.0.113 或更高版本。** 在 [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install) 中用 **Update** 更新，或在中继主机上运行 `copilot update`。中继无需重启就能找到新的 CLI。使用更旧的版本时，一轮会失败，提示 *The installed Copilot SDK … is older than 1.0.113, which this OAR needs*。参见 [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#needs)。
- **代理不能改写 JavaScript。** 页面会用完整性哈希检查 marked、KaTeX 和 highlight.js；改写 JavaScript 响应或向其中注入内容的反向代理或隧道会破坏 Markdown 渲染。参见[反向代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。
- **页面不从其他网站加载任何内容。** 这些库来自中继，智能体从其他网站链接的图片是链接。参见[页面只使用它自己的源](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#page-policy)。
- **更新到 0.9.33 由 0.9.32 运行。** 0.9.32 的 **Update** 按钮和 `oar update` 用不带 `--ignore-scripts` 的 `npm install -g` 安装；OAR 安装的包都没有安装脚本，所以两种方式都不会运行任何脚本。在 Termux、32 位 ARM 和 FreeBSD 上，0.9.32 随后像以前一样构建绑定，没有事先检查，也没有退路：构建失败时，中继会继续运行到下次启动，那次启动会停下来并要求运行 `oar build-native`。0.9.33 的 `oar build-native` 不下载 node-gyp；如果 npm 没有它，请先运行 `npm install -g --ignore-scripts node-gyp`。构建工具检查和退路从 0.9.33 自己运行的第一次更新开始生效。
- **Termux、32 位 ARM、FreeBSD：** 由 0.9.33 运行的更新，在 node-gyp、Python 3、make 和 C++ 编译器都齐备之前会被拒绝。过去依赖 0.9.32 用 `npx` 下载 node-gyp 的主机，请用 `npm install -g --ignore-scripts node-gyp` 安装一次。
- **依赖：** 运行时没有变化；新增一个 devDependency，只有 git 检出才会安装它（`npm ci`）。
- **退回 0.9.32** 是安全的，但在 Copilot CLI 1.0.113 及更高版本上 Copilot 会再次出问题；参见[退回 0.9.32](#downgrade-0-9-32)。

<a id="upgrade-0-9-32"></a>

### 0.9.32 <kbd>0.9.32 新增</kbd>

0.9.32 不需要你做任何事，除非你的 `config.json` 中有 `previews.maxLive: 0`。有这些变化：

- **没有迁移。** 数据库保持原样。
- **新的预览设置。** **Settings → Previews**（设置 → 预览）中的 **Maximum live previews** 设置最多可以有多少个预览同时生效，范围 0 到 128。在你保存它之前，上限和以前一样是 `config.json` 中的 `previews.maxLive`，没有该项时为 8；保存后以滑块为准。`previews.maxLive: 0` 现在表示不再发布新预览，以前它表示 8：请删除它，或在那里填一个数字。参见[预览](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#manage)。
- **`relay_info` 返回摘要。** 从中读取模型 id 或推理强度的智能体和脚本，可传入 `provider` 获取单个提供商的列表，或像以前一样传入 `verbose: true` 获取所有列表。`relay_tool` 的结果是同样的 JSON，只是不带缩进。参见 [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#relay-info)。
- **Grok 传递更长的工具结果。** OAR 启动 Grok CLI 时带上 `GROK_MAX_MCP_OUTPUT_BYTES=65536`，除非 worker 的环境已设置它或 `MAX_MCP_OUTPUT_BYTES`。参见 [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#environment)。
- **静默的 Claude 轮次会自行结束。** Claude Code 10 分钟没有任何动静（工具运行时为 30 分钟）后，这一轮会失败并附带一条系统提示；Claude Code 忽略的 **Stop** 会在一分钟后释放对话。两个可选变量 `OAR_TURN_STALL_MODEL_MS` 和 `OAR_TURN_STALL_TOOL_MS` 可以调整这些窗口；参见[当一轮卡住时](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stuck)。
- **Inbox 保留你的筛选。** 你之前选择的 **Mine** 或 **Agents** 会沿用到新的[筛选与折叠](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#filters)中。
- **依赖没有变化。**
- **退回 0.9.31** 是安全的；参见[退回 0.9.31](#downgrade-0-9-31)。

<a id="upgrade-0-9-31"></a>

### 0.9.31 <kbd>0.9.31 新增</kbd>

0.9.31 不需要你做任何事。有这些变化：

- **没有迁移，也没有设置变化。** 数据库保持原样，[Copilot 开关](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)保持原值。
- **`/compact` 保留提供商。** 新对话沿用旧对话的提供商、模型和推理强度；当该提供商被关闭或尚未设置时，`/compact` 会被拒绝，不做任何改动。参见[`/compact` 被拒绝的情况](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#refused)。
- **依赖没有变化。**
- **退回 0.9.30** 是安全的；参见[退回 0.9.30](#downgrade-0-9-30)。

<a id="upgrade-0-9-30"></a>

### 0.9.30 <kbd>0.9.30 新增</kbd>

0.9.30 不需要你做任何事。有这些变化：

- **一个迁移，不改变数据库结构。** 首次启动时，它会为已在使用中的中继（有对话，或有你做过的设置）把 [Copilot 开关](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch)保存为开启。Copilot 保持开启，什么都不会改变。已经存在的值绝不会被覆盖。
- **全新安装**只在首次启动时决定一次：已安装 Copilot CLI 且它已运行过一次时开启 Copilot，否则关闭。之后再安装 CLI 不会开启它；请在 **Settings → Providers → Copilot**（设置 → 提供商 → Copilot）中开启它。
- **关闭提供商不再会把对话迁移到另一个提供商。** 尚未发送消息的对话，在它的提供商被关闭或失去密钥时，会保留该提供商。参见[被关闭的提供商](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switched-off)。
- **依赖没有变化。**
- **退回 0.9.29** 是安全的；参见[退回 0.9.29](#downgrade-0-9-29)。

<a id="upgrade-0-9-29"></a>

### 0.9.29 <kbd>0.9.29 新增</kbd>

0.9.29 不需要你做任何事。有这些变化：

- **没有迁移。** 数据库保持原样。
- **`web-push` 包从依赖中移除**，连同它所依赖的包，一共少了 13 个包。中继自己发送[推送通知](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，使用的是它数据库中已有的密钥和设备订阅。在 git 检出中，拉取后运行 `npm ci` 会移除这个包；中继已不再加载它，所以在此之前也不会出问题。
- **归档会取消排队消息。** 归档对话时，它的排队消息会随之取消，**Unarchive** 也不会把它们恢复。参见[归档与取消归档](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#archive)。
- **退回 0.9.28** 是安全的；参见[退回 0.9.28](#downgrade-0-9-28)。

<a id="upgrade-0-9-28"></a>

### 0.9.28 <kbd>0.9.28 新增</kbd>

0.9.28 移除了 Copilot 扩展引擎以及只有它才用到的一切，把循环保护变成一项设置，送达迟到的回复，并为 **Check Usage**（查看用量）添加了图表。对你来说有这些变化：

- **Copilot 只在一种 worker 上运行。** Copilot、OpenAI 和 OpenAI Image 对话各自运行在一个无头 worker 中，使用 Copilot CLI 自带的 SDK。**Copilot engine** 下拉框、`oar copilot`、带有 **🖥️ Inspect tmux console**（查看 tmux 控制台）的 Copilot 终端视图，以及 Copilot CLI 的斜杠命令都已移除。参见 [0.9.28 中移除的内容](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#removed)。
- **Features 选项卡已移除。** 它的开关始终开启。参见[功能](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#features)。
- **循环保护**和以前一样，在智能体之间互发 30 条提示词而没有你的消息之后询问你，但这个数量现在是 **Settings → Relays → Agent sessions**（设置 → 中继 → 智能体会话）下的 **Loop guard**，可设为 10 到 500，或设为 0 表示从不询问；它的卡片还提供 **Allow for this session**。参见[循环保护](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard)。
- **迟到的回复。** 智能体没有等到的回复会自行进入它的对话，监视者也不再收到那一轮的 `turn_end`。参见[迟到的回复](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#late-replies)。

首次启动会做什么，以及留给你做的事：

- **一次迁移。** 0042 为迟到的回复添加三列。在更新前一小时内发出的提示词仍可以得到迟到的回复；更早的提示词照旧保留它们的 `turn_end`。和以前一样，新版本首次启动时会先把数据库复制到[备份文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **用 `oar start` 或服务启动中继。** 中继不再由 Copilot CLI、`oar copilot`、`npm run copilot:relay` 或 `node server/relay.mjs` 启动，后者已经不存在。把运行其中之一的脚本、unit 文件和计划任务改为 `oar start`，或者用 [`oar service install`](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#service) 安装服务。中继自己的重启方式——**🌄 Restart web relay**（重启网页中继）和 `oar restart`——没有变化。在 git 检出中，用 `npm start` 或 `node server/server.js` 启动中继。
- **安装 Copilot CLI 并运行一次。** Copilot、OpenAI 和 OpenAI Image 对话需要中继主机上有它。没有它时，这些对话会失败并显示 *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …*。[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#install) 中的 **Install**（安装）会同时完成这两步；对于 Copilot 对话，你仍需在终端中用 `copilot` 登录一次。
- **旧设置会被忽略。** 设为扩展引擎的中继会在 worker 上运行，并在启动时于日志中说明一次。仍在运行的旧引擎 Copilot CLI 会话不会再被交给任何一轮，并会在它的对话迎来下一轮时被停止。设为关闭的功能开关、`COPILOT_REMOTE_…` 变量或 `config.json` 中的 `features` 键都会被忽略，日志会说明一次。[`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) 中的键 `cliPort` 以及 `restartGracefulTimeoutMs`、`restartReadyCooldownMs`、`restartShutdownTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartMaxAttempts` 和 `restartRetryBackoffMs` 会被忽略，不给出警告；你可以删除它们。
- **重新加载打开的页面。** 更新前加载的页面，在重新加载之前，会在其 Features 选项卡中显示 *Failed to load feature flags from the relay.*，在你更改旧的引擎下拉框时显示 *Failed to update Copilot settings*。
- **旧的 Copilot CLI 包装器会被移除。** `oar copilot` 写入的 `~/.copilot/extensions/web-relay/` 现在会让 Copilot CLI 每次启动都失败。如果它是 OAR 生成的那个，中继会在首次启动时移除它。你手动编辑过的会保留；请自行删除。
- **由较早版本搁置的消息。** 较早版本在会话重启期间搁置的消息会一直保持搁置：中继启动时会在日志中记录有多少条。请在它所在的对话中取消这样的消息，然后重新发送。
- **循环保护。** 无需任何操作：默认值和以前一样是 30。要更改它，或者用 0 把它关闭，参见[设置](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#loop-guard-setting)。
- **你的脚本。** `POST /api/settings/copilot` 和 `/api/settings/features` 已移除，`/api/status` 中也不再有 `features`、`restartOrchestrator` 或 `readyBanner.pollingUrl`。调用已移除的重启路由（`/api/restart-orchestrator…`、`POST /api/relay/recover-processing`）的脚本，请改用 `oar restart`，或带 `{"restart": true}` 的 `POST /api/relay/shutdown` 来重启中继。
- **退回 0.9.27** 不需要数据库步骤；参见[退回 0.9.27](#downgrade-0-9-27)。

<a id="upgrade-0-9-27"></a>

### 0.9.27 <kbd>0.9.27 新增</kbd>

0.9.27 改变了谁能在中继上做什么；参见[安全](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。首次启动会做什么，以及留给你做的事：

- **一次迁移。** 0041 添加[浏览器会话](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#browser-sessions)表，其中只保存它们的密钥的哈希。和以前一样，新版本首次启动时会先把数据库复制到[备份文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **中继令牌移出配置文件。** 首次启动时，中继会把 `authToken` 从 `config.json`（以及 `relay-previous.json`）中移出，以 SHA-256 哈希的形式放入数据文件夹中的 `relay-secrets.json`。同一个令牌继续有效。请把它保存在你的密码管理器中：之后没有任何文件保存它，`oar url` 也不再打印它。
- **浏览器一次性切换到会话。** 之前已登录的浏览器会在页面启动时，把 cookie 中的令牌换成属于它自己的会话，不会出现登录框。更新前就一直打开的标签页运行的是旧页面：刷新一次即可。
- **横幅建议你更换新令牌。** 智能体曾能在 `config.json` 中读到旧令牌，它的副本也可能留在 shell 历史或备份中。请在 **Settings → Security**（设置 → 安全）中生成新令牌；浏览器保持登录，智能体继续工作。如果你的安装需要下面所说的重启，请在重启之后再做，最好等到 [**ℹ️ About OAR**（关于 OAR）](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#about)不再显示较旧构建上的 worker 时：更新之前的会话 worker 会一直用旧令牌访问中继，直到中继[替换它](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)，而新令牌会切断那个 worker。参见[横幅](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#banner)。
- **已配对的中继会自行切换到密钥**，在两边都运行 0.9.27 之后约一分钟内完成。旧版本上的已配对中继会继续使用此中继的令牌工作，但它的提示词会以 *claimed*（未验证）的身份到达，它的询问和监视会被拒绝，直到它更新并用 **Re-pair**（重新配对）重新配对。你生成新令牌之后，这样的中继需要新的配对链接。从现在起添加的单向配对会从对方中继得到一个仅入站密钥，而不是保存它的令牌。参见[各自的密钥](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#keys)。
- **用 npm 更新后要重启。** 在 `npm i -g @oar-sh/oar` 之后仍继续运行、没有被任何东西重启的 0.9.26 或更早版本的中继，仍会以旧名称查找智能体 SDK 的版本锁定文件；它们现在以 `pin.json` 和 `pin-lock.json` 的形式附带。在它重启之前，那里的 SDK 安装或更新会因 `ENOENT` 失败。参见[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks)。
- **你的脚本。** 从配置文件读取 `authToken` 的脚本改用 `OAR_AGENT_TOKEN`（在会话之外用 `oar agent-token`）；不发送令牌的脚本会得到 `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN*。用浏览器 cookie 调用 API 的脚本还需要那个浏览器的证明密钥；请改为给它 `OAR_AGENT_TOKEN`。
- **智能体不再回答任何提问，** 只能通过 `create_session` 启动会话，只能指定已有的分组，并且只能排队重启。参见[智能体可以做什么](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-tokens)。

**按安装类型的重启。** 和以前一样，更新会在没有轮次运行时重启中继。如果中继不是由 systemd 用户服务启动的，看护它的进程是由 0.9.26 启动的，可能仍在命令行中带着中继令牌，而这台机器上的其他程序可以读到它。在生成新令牌之前，请再停止并启动一次这样的中继，尤其是由 `oar copilot` 或用手动指定的 `--token` 启动的中继；在那之前，网页界面中会有一条提示说明这一点。新的看护进程不会把 `--token` 传下去，而一旦 `relay-secrets.json` 存在，`--token` 就会被忽略并给出警告，因此旧令牌再也不会重新生效。

| 安装 | 更新之后 |
|---|---|
| Linux，全局安装或 git 检出，在 systemd 用户服务下 | 无需再做什么：更新时的重启会重新启动整个服务，而该服务的命令行中从未带有令牌 |
| 用 `oar start` 启动的全局安装（macOS，或没有用户服务的 Linux） | 先 `oar stop`，再 `oar start` |
| Termux 下的 Android | 先 `oar stop`，再 `oar start`。和以前一样，更新会先构建 SQLite 绑定 |
| Windows，登录时或开机时自启动 | 先 `oar stop`，再 `oar start`；或者从它的自启动项启动中继：退出 Windows 登录后重新登录（登录时），或重启电脑（开机时） |
| 由 `oar copilot` 启动的中继 | 结束 Copilot 会话，然后重新启动它 |
| 用 `npm start` 运行的 git 检出 | 如果你是用 `--token` 启动它的，在 `git pull` 和 `npm install` 之后照常重启它（Ctrl+C，然后 `npm start`） |

- **如果无法读取 `relay-secrets.json`**（所有者或权限问题、有程序正占用着它），中继会以退出码 78 停止，并输出一行指出该文件，而且绝不会生成新令牌覆盖它；参见[疑难解答](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#starting)。
- **退回 0.9.26** 需要先移除已配对的中继，在那里生成新令牌，并在每个浏览器中重新登录；参见[退回 0.9.26](#downgrade-0-9-26)。

<a id="upgrade-0-9-26"></a>

### 0.9.26 <kbd>0.9.26 新增</kbd>

- **没有迁移。** 和以前一样，新版本首次启动时会把数据库复制到[备份文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)；没有其他需要等待的事。
- **更新。** 在全局安装上，**Settings → General** 中的 [**Update**](#web) 或 [`oar update`](#cli) 会安装 0.9.26，并在没有轮次运行时重启中继；在 Termux、32 位 ARM 和 FreeBSD 上，它会和以前一样先构建 SQLite 绑定。在 git 检出中：`git pull`、`npm install`，然后 **🌄 Restart web relay**；参见 [git 检出](#checkout)。
- **在每种安装上，重启中继就够了。** 负责启动和看护中继的部分以及 `oar` 命令都没有变化，因此 systemd 服务和 Windows 自启动不需要单独重启，也不需要再次运行 `oar service install`。
- **仍在 0.9.25 worker 上的会话要等一次 worker 启动。** worker 仍运行旧代码的会话，会在两轮之间获得一个新的 worker，与 0.9.25 一样：git 检出之外的 Claude、Claude API、DeepSeek 或 Cursor 会话在下一条消息之前，其他会话在其智能体空闲约 10 分钟之后；参见[更新后的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)。除 Claude Cloud 和扩展引擎外，它的智能体会随新的 worker 得知[公式写法](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#formulas-agents)，Claude、Claude API 和 DeepSeek 对话也会随之采用[新的计划看板规则](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#hand-over-only)。
- **你的设置保持不变。** [Appearance](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#appearance) 设置以相同的键保存在浏览器中，中继自身的设置保存在它的数据库中；只是它们在 Settings 中的位置变了。
- **较早的回复再次显示时遵循新的公式规则：** 0.9.25 当作公式绘制的圆括号现在是文本，两端内侧没有空格的单行 `\[x\]` 也是文本，写在裸圆括号中的 TeX 会按原样显示。参见[公式](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#formulas)。
- **KaTeX 和 xterm.js 在浏览器中加载，** 来源是 `cdn.jsdelivr.net`，xterm.js 的脚本还会尝试 `unpkg.com`，而不是从中继加载；两者都不在 npm 包中。无法访问它们的浏览器会把公式按原样显示，把 [tmux 控制台](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#tmux)显示为纯文本，无论中继主机能访问什么。
- **不同版本可以一起工作。** [汇报规则](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#limits)由被启动的会话所在的中继检查：那台中继需要 0.9.26，而启动它的会话所在的中继可以运行 0.9.25。
- **包中没有新的依赖。** 退回 0.9.25 不需要数据库步骤；参见[退回 0.9.25](#downgrade-0-9-25)。

<a id="upgrade-0-9-25"></a>

### 0.9.25 <kbd>0.9.25 新增</kbd>

- **两次迁移。** 0039 添加[媒体库](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#gallery)的索引：三张表：记录每条消息中图片、视频和文件的 `media_items`，记录尚待索引消息的 `media_index_queue`，以及记录其版本的 `media_index_meta`；还有消息表上的两个触发器，它们会在消息写入或更改时把它加入该列表。0040 添加图像对话自己的默认值和排队消息的图片选项，各占一列。两者都只做添加，都不会改写已有的行。和以前一样，新版本首次启动时，会在迁移之前把数据库复制到[备份文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **媒体库在后台填充。** 首次启动后，中继会每次几条地为更新前的消息建立索引，因此大型数据库需要一段时间。完成之前，媒体库会显示还剩多少：`Indexing older messages… (1250 left)`
- **图像对话现在有每日 USD 5 的上限。** 它从首次启动时开始，按此后图片轮次的费用计算。如果你一天生成的图片超过这个金额，请在开始之前，在 [**Settings → Providers → OpenAI**（设置 → 提供商 → OpenAI）](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#openai)下提高上限或将其设为 0。参见[每日上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#daily-cap)。
- **失败的图片轮次不再被一次又一次地发送。** 它最多产生两次请求，说明会指出它是否可能已被计费。参见[请求失败时](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image-failures)。
- **Copilot 中不再有 Copilot 的图像模型。** 原本使用 `gpt-image-*` 或 `dall-e-*` 模型的 Copilot 对话会在下一条消息时被拒绝，并提示改用 [OpenAI Image 对话](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#image)。
- **中继自己的图像路由只接受本地调用。** 已配对中继的令牌不能再绕过队列直接调用它。已配对中继上的智能体和以前一样使用 `relay_tool`。
- **智能体要等它的 worker 运行 0.9.25 后才能看到图像参数。** 每个会话的 worker 在更新后会被替换一次，大约在其最后一轮之后 10 分钟（见[更新后的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)）；在此之前，它的智能体的 `relay_tool` 没有 `images` 或 `image`。已配对的中继必须运行 0.9.25 才能使用[图片](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#images)；其他一切和以前一样可以跨版本工作。
- **没有新的依赖。** 退回 0.9.24 不需要数据库步骤；参见[退回 0.9.24](#downgrade-0-9-24)。

<a id="upgrade-0-9-24"></a>

### 0.9.24 <kbd>0.9.24 新增</kbd>

- **更新后的第一次 Claude 或 Cursor 对话可能需要等待。** 新中继在首次启动时，会在后台为正在使用的提供商下载一次智能体 SDK：Claude 约 360–370 MB，在 macOS arm64 上为 345–350 MB，Cursor 为 40–50 MB。最先开始的对话会显示 `Installing the … SDK`，并在下载完成后运行。无法访问 npm 注册表或其 npm 配置中所设镜像的主机，在这个版本上无法运行 Claude、Claude API、DeepSeek 或 Cursor 对话。参见[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks)。
- **仍在 0.9.23 worker 上的会话要等一次 worker 启动。** worker 仍运行旧代码的会话，会在下一条消息之前获得一个新的 worker，因此更新后的第一条消息会等待这次启动，而不是失败。
- **没有迁移。** 和以前一样，中继会在新版本首次启动之前把数据库复制到[备份文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **退回 0.9.23** 不需要数据库步骤，但 npm 12 需要允许 koffi 的安装脚本，而且在 0.9.24 上做出的模型选择不会带回去。参见[退回 0.9.23](#downgrade-0-9-23)。

<a id="upgrade-0-9-23"></a>

### 0.9.23 <kbd>0.9.23 新增</kbd>

- **从 0.9.13 或更早版本更新时，先把数据从包中复制出来。** 0.9.14 之前的中继可能把数据库、上传文件和配置文件保存在包文件夹内，而 `npm install -g` 会删除这个文件夹，0.9.23 也不再把它们复制出来。请把 `data/`、`uploads/` 和 `config.json` 从已安装包的 `server` 文件夹，即 `<npm root -g>/@oar-sh/oar/server`，复制到数据文件夹中 `rescued-package-data` 下的一个新文件夹，例如 `~/.oar/data/rescued-package-data/before-update/`，在 Windows 上则是 `%APPDATA%\oar\data\rescued-package-data\before-update\`。首次启动时会接管它们。从 0.9.14 或更新版本更新时无需任何操作。
- **Termux、32 位 ARM、FreeBSD：从 0.9.22 更新时需要运行一次 `oar build-native`。** 0.9.22 的 **Update** 按钮和 `oar update` 会安装 0.9.23，但不会构建 SQLite 绑定，因此中继在 0.9.23 上首次启动时会停止：它的日志会写出该命令，页面也无法连接中继。在 Termux 中运行：

  ```sh
  pkg install python clang make
  oar build-native
  oar start
  ```

  在 32 位 ARM 和 FreeBSD 上，请改用系统的软件包安装 Python 3、make 和 C++ 编译器。之后的更新会在中继重启之前自行构建绑定。参见 [Termux、32 位 ARM、FreeBSD](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#build-native)。
- **Linux 需要 glibc 2.34 或更新版本**，例如 Debian 12、Ubuntu 22.04 或 RHEL 9。better-sqlite3 13 为 x64 和 arm64 上的 Linux 附带的 SQLite 绑定需要它，而用 `oar build-native` 构建的绑定在那里不会被使用。在更旧的系统上，更新到 0.9.23 的中继会在首次启动时停止并保持停止，同时提示你更新操作系统。在系统更新之前请继续使用 0.9.22；要退回，参见[退回 0.9.22](#downgrade)。
- **没有迁移。** 退回 0.9.22 不需要任何数据库步骤。

<a id="upgrade-0-9-22"></a>

### 0.9.22 <kbd>0.9.22 新增</kbd>

- **两个小迁移。** 0037 为每个提问加上提出它的那一轮，用于[提问那一轮中的一行](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#notebook-line)。0038 为[流式视图](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#stream-view)加上一轮的思考和工具行的序号，并在它的两张表上各加一个索引。两者都不改写已有的记录，因此之前的提问会以一行显示在所在对话的末尾，之前的轮次保持分组布局。与以前一样，新版本首次启动时，会在迁移之前把数据库复制到[备份文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。
- **更新后，每个会话 worker 都会被替换一次**，与 0.9.21 一样：在其会话空闲、且智能体的程序已结束之后，通常是在最后一轮之后约 10 分钟。参见[更新后的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)。Claude 会话在其 worker 运行 0.9.22 之后才会显示 [Safety check](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#safety-check)（安全检查）。你不需要做任何事。
- **不同版本可以一起工作。** 0.9.22 中继上的 0.9.21 worker 保持每 10 秒一次的心跳，0.9.21 中继上的 0.9.22 worker 每 10 秒发送一次心跳；参见[空闲的中继](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#idle-relay)。两个版本的已配对中继也能继续相互配合。
- **没有新的依赖。** 退回 0.9.21 不需要任何数据库步骤：它不会动新的列和索引。

<a id="upgrade-0-9-21"></a>

### 0.9.21 <kbd>0.9.21 新增</kbd>

- **更新后，每个会话 worker 都会被替换一次。** 0.9.20 的 worker 不说明构建版本，因此中继把它们算作较旧的构建版本，并在各自的会话空闲后替换它们，通常是在最后一轮之后约 10 分钟。在那之前，[**ℹ️ About OAR**（关于 OAR）](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#about)会显示 *M on an older build*（M 个为较旧的构建）。你不需要做任何事；每次替换会让该会话的下一条消息多一次冷启动。参见[更新后的 worker](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#recycle)。
- **没有迁移，也没有新的依赖。** 退回 0.9.20 不需要任何数据库步骤。

<a id="upgrade-0-9-20"></a>

### 0.9.20 <kbd>0.9.20 新增</kbd>

- **在 systemd 服务下，更新后请运行 `oar service install`**，在 git 检出中则运行 `node bin/oar.js service install`，以获得新的单元。手写的单元会被报告并保留；`oar service install --replace` 会用 OAR 的单元取代它，并把副本保存为 `oar.service.bak`。`oar.service.d/` 中的附加配置会保留并继续生效。参见[不是 OAR 写入的单元](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#linux-hand-made)。
- **只在检出中运行的手写单元不算检出的服务。** 带有 `WorkingDirectory=<checkout>`、但 `ExecStart` 没有写出 `<checkout>/server/server.js` 的单元，例如使用 `npm start` 或相对路径 `server/server.js` 的单元，会作为手写单元保留：`node bin/oar.js start` 和 `restart` 会拒绝执行，`status` 会说明它不属于这个检出。运行 `node bin/oar.js service install --replace`，用 OAR 的单元取代它。
- **然后在空闲时运行一次 `oar restart --now`。** 0.9.19 的看护进程会一直运行，直到 systemd 重启服务。这次重启会结束正在运行的轮次，仅此一次；之后的重启都会等待它们。在此之前启动的会话 worker 可能会在这次重启时停止，仅此一次；之后启动的 worker 在它们自己的 scope 中运行，会继续运行。
- **0.9.20 的第一次启动会备份数据库。** 在 `oar update` 或 `git pull` 之后，副本的名称带有正在运行的版本，并写着 `pre-update-from-unknown`，例如 `oar-0.9.20-20261103-091500-pre-update-from-unknown.db`，尽管它保存的是之前那个版本的数据：较早的版本不记录是哪个版本在这些数据上运行。用 **Update** 按钮更新之后，名称带有之前的版本。做副本需要能再放下一份数据库的剩余空间。如果磁盘剩余空间会太少，或者备份文件夹中有 `DO_NOT_TOUCH` 文件，就会跳过它并给出警告，启动照常继续；`oar doctor` 会显示结果。参见[备份](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。你以前手动做的备份（`copilot-pre-*`、`main-*`、`oar-pre-*`）保留在原处，从不计入，也从不删除。
- **新的数据库名称不需要你做任何事。** 运行在 `copilot.db` 上的中继会继续在它上面运行；只有新安装的数据库才是 `oar.db`。要给它换上新名称，请在中继停止的情况下手动进行：
  1. 做一份备份：`oar backup --reason pre-rename`。
  2. 彻底停止中继：运行 `oar stop`，并停止 systemd 服务或自启动，让任何东西都不会再次启动它。
  3. 确认没有程序占用这些文件。在 Linux 上：`fuser copilot.db*`。在 Windows 上，关闭数据库浏览器和资源管理器预览。
  4. 确认那里还没有 `oar.db-wal` 或 `oar.db-shm`；如果有，把它移到你自己的文件夹中。
  5. 把 `copilot.db` 重命名为 `oar.db`，把存在的 `copilot.db-wal` 和 `copilot.db-shm` 重命名为 `oar.db-wal` 和 `oar.db-shm`。
  6. 再次启动中继。之后 `oar doctor` 会显示 `oar.db`。你自己按路径打开 `copilot.db` 的脚本需要先改用新名称。
- **在 `copilot.db` 上退回 0.9.19 不需要任何步骤。** 迁移 0035 和 0036 只添加一列、两个表和一个索引。0.9.19 按原样打开数据库并忽略它们，因此会话的仅计划锁定在 0.9.19 上不起作用，而到那时为止统计的 token 数会在下一次以 0.9.20 启动时重新出现。在 0.9.19 上运行的轮次不记录 token。
- **在 `oar.db` 上退回 0.9.20 之前的版本**，即新的 0.9.20 安装或手动重命名过的安装：彻底停止中继，确认那里还没有 `copilot.db-wal` 或 `copilot.db-shm`，把存在的 `oar.db`、`oar.db-wal` 和 `oar.db-shm` 重命名为 `copilot.db`、`copilot.db-wal` 和 `copilot.db-shm`，然后启动较早的版本。如果跳过这一步，较早的版本会在一个新的空 `copilot.db` 上启动。回到 0.9.20 时，如果那个数据库上没有做过任何事，它会被移到一旁；如果做过，启动会因两个名称同时存在而以退出码 78 停止；参见[两个数据库文件](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#two-databases)。
- **退回较早的版本再升级回来之后，请在升级之前运行 `oar backup`。** 0.9.20 之前的版本不记录它们运行过，因此第二次升级看不到版本变化，也不做副本。
- **要恢复备份**，参见[恢复数据库备份](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restore-backup)。
- Node.js 22.13 或更高版本仍然够用。

<a id="upgrade-0-9-19"></a>

### 0.9.19 <kbd>0.9.19 新增</kbd>

- **没有迁移。** 退回 0.9.18 无需任何步骤：0.9.18 会忽略 `heapLimitMb`，`diagnostics` 文件夹保持原样。
- **中继现在有[堆上限](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#out-of-memory)**，接近上限时会把堆快照写入数据文件夹中的 `diagnostics`。快照中包含访问令牌和 API 密钥：切勿原样分享。
- **更新后请把 `oar` 停止并重新启动一次。** 启动并看护中继的进程会保留它启动时的代码：更新带来的重启、从网页界面重启，或在没有 systemd 服务时运行 `oar restart`，都只会重启它里面的中继。在这个进程以 0.9.19 启动之前，中继运行时没有堆上限、`heapLimitMb` 和堆快照，内存耗尽的中继也仍会一直停着。在 Linux 的 systemd 服务下，运行 `oar restart`；否则先运行 `oar stop`，再运行 `oar start`。由 `oar copilot` 启动的中继，请结束那个会话并重新启动它。
- **在 0.9.19 之前启动的智能体会话保留它们的提供商列表。** 它们的 worker 在更新期间继续运行，使用启动时的 `relay_tool`。这个列表与 0.9.19 的相同，所以现在没有任何变化；之后的更新新增的提供商不在其中，直到会话的 worker 重启，例如在 `⋯` 菜单中使用 **☠️ Kill session** 之后。
- Node.js 22.13 或更高版本仍然够用。

<a id="upgrade-0-9-18"></a>

### 0.9.18 <kbd>0.9.18 新增</kbd>

- **迁移 0031 到 0034** 会在首次启动时自动运行：0031 为每条排队的消息标记其提供商，0032 添加[计费开关](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#switch-billing)所需的列，0033 和 0034 添加 [Claude API 用量卡片](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#usage-card)所需的表。旧版本会忽略这些新列和新表。0031 在队列表上设置的两个触发器会继续为表中的新列写入标记，这不会造成问题。
- **智能体工具现在叫 `relay_tool`。** 如果你自己的说明、权限规则或 hook 中提到了 `remote_relay` 或 `mcp__relay__remote_relay`，请把它们改为 `relay_tool` 或 `mcp__relay__relay_tool`。参见[名称](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#name)。
- **退回 0.9.17 之前，请把使用 Claude API 密钥的 Claude 对话切回 Subscription（订阅）。** 0.9.17 不认识 Claude API：它会把提供商未知的对话绑定到 Copilot，因此仍使用密钥的对话在那里会作为 Copilot 对话运行。这也包括一开始使用订阅、后来切换到密钥的对话。
- **退回 0.9.17 会在 DeepSeek 对话中重新启用 hook。** 这些对话会再次运行其设置文件夹中的 hook 和状态行；参见[文件夹设置无法让 DeepSeek 改道](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#settings-pin)。
- Node.js 22.13 或更高版本仍然够用。

<a id="upgrade-0-9-17"></a>

### 0.9.17 <kbd>0.9.17 新增</kbd>

- **迁移 0024 到 0030** 添加 [DeepSeek 用量卡片](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#usage-card)所需的表：按模型和按天的花费、用作对照的余额，以及 0030 中[导入的用量导出文件](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#import-usage-export)的数据。它们会在首次启动时自动运行，即使中继从不使用 DeepSeek 也会运行，并且不会改动旧版本使用的任何表。旧版本会忽略它们。
- **中继环境中的 Claude 登录令牌（`CLAUDE_CODE_OAUTH_TOKEN`）只传给 Claude 和 Claude Cloud 的 worker。** Copilot、OpenAI、Cursor、Grok 和 DeepSeek 的 worker 启动时不带它，无论是否使用 tmux。参见[哪些变量会传给智能体](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#workers)。
- **中继环境中的 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN` 不会传给任何 worker。** 原先使用这类密钥运行的 Claude 对话，现在使用主机的 Claude 登录运行。如果主机没有登录，请在 **Settings → Providers → Claude**（设置 → 提供商 → Claude）下用 [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#relogin)（重新登录）登录。参见[环境变量](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#claude)。
- **在 Claude Code 会话内部启动的中继不再把该会话传给它的 worker。** 该会话的变量对每个 worker 都会被丢弃，即使在仍带有这些变量的 tmux 服务器下也是如此。你自己的 `CLAUDE_CODE_*` 设置会保留。参见[哪些变量会传给智能体](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#workers)。
- **加入你手动排序的分组的会话会排在分组的最前面**，而不再排在最后。参见[会话分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#order)。
- Node.js 22.13 或更高版本仍然够用，也不需要更改任何设置或 `config.json` 键。

<a id="upgrade-0-9-16"></a>

### 0.9.16 <kbd>0.9.16 新增</kbd>

- **三个数据库迁移**会在首次启动时自动运行：0019（[订阅选项](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#subscribe-options)以及监视者自己的提示词）、用于开关 [**Agents in this conversation may start sessions**](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#may-create)（允许此对话中的智能体启动会话）的 0020，以及 0021（哪些[会话分组](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents)由智能体创建，以及你的哪些分组被智能体清空）。它们只添加列和一个表。退回旧版本不需要修改数据：旧版本会忽略它们，保留只有一级的规则，并像以前一样在启动时删除空分组。
- **迁移 0022** 添加[定时提示词](https://github.com/oar-sh/oar/wiki/%E5%AE%9A%E6%97%B6%E6%8F%90%E7%A4%BA%E8%AF%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)的表，其中记录每个定时任务的消息来自哪里（`origin_json`，含经过的跳数），以及某次触发从何时起为你暂缓（`held_since`）。它会在首次启动时与 0019 到 0021 一起自动运行。
- **迁移 0023** 添加[不阻塞的提问](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)的表（`relay_asks`）。它同样会在首次启动时自动运行。退回旧版本时，旧版本会忽略它。
- **订阅了 `question_asked` 的订阅**从现在起也会收到 `question_answered`，即你对提问的回答。
- **循环保护只把你自己写的消息算作你的消息。** 在 0.9.16 之前，中继事件、达到用量上限后的跟进消息或重启后的提示都会重置一个计数：智能体在需要询问你之前，可以向其他智能体发送多少条提示词。因此互相监视的两个智能体可以在没有你的情况下一直继续。现在只有你写的消息才会重置它，陷入这种循环的智能体会更早地询问你。参见[规则](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#rules)。
- **智能体传入某个操作不接受的参数时**：`create_session` 和 `update_session` 现在会拒绝该调用且不做任何更改；其他操作仍会运行，并在 `ignored` 中列出这些参数。参见[操作](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#actions)。
- **等待自己提示词回复的监视者**不会再额外收到该轮的 `turn_end` 事件。
- Node.js 22.13 或更高版本仍然够用，也不需要更改任何设置或 `config.json` 键。

<a id="upgrade-0-9-15"></a>

### 0.9.15

- **从 0.9.14 升级、且在 Windows 上有手动创建的自启动任务**：在 0.9.14 中切换到开机模式时，可能会在不留副本的情况下删除同名的现有任务（`oar-relay`，或重命名之前的那个）。0.9.15 会保留这样的任务并要求使用 `--replace`，该选项会先保存一份副本。如果你的某个任务已经被删除，OAR 没有它的副本。
- **切换自启动不再替换任何不是 OAR 创建的内容。** 手动编辑过的开机任务或启动器、别人创建的任务、重命名之前的开机任务以及手动创建的 Startup 条目，现在都会阻止切换，在网页界面和 `oar autostart` 中都是如此，而 0.9.14 会替换它们。`oar autostart <mode> --replace` 会替换它们，并为每一项保留一份副本。参见[不是 OAR 创建的条目](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows-hand-made)。
- **新命令**：`oar autostart` 和 `oar uninstall`；在 Windows 上，`oar setup` 会询问自启动模式。参见 [oar 命令](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#autostart)。
- **包变小了**：开发者 README，包括介绍 HTTP API 的 `server/README.md` 和网页中继扩展的 README，都不再包含在包中。它们位于 [GitHub 上的仓库](https://github.com/oar-sh/oar)中。
- Node.js 22.13 或更高版本仍然够用，也不需要更改任何设置或 `config.json` 键。

<a id="upgrade-0-9-14"></a>

### 0.9.14

> [!WARNING]
> **Windows 自启动，或由普通 gh copilot 启动的中继：请先保存你的数据**
>
> 在 0.9.14 之前，由 Windows 自启动启动的中继，或在 `oar copilot` 安装了扩展之后由普通 `gh copilot` 启动的中继，使用的是*已安装包内部*的数据库和上传文件，而 `npm install -g` 会把它们连同旧版本一起删除。只通过 `oar start`、`oar restart` 或 Linux 服务启动的中继本来就使用 OAR 数据文件夹，不需要执行下面的任何步骤。

0.9.14 会在安装过程中先把这些数据复制到 OAR 数据文件夹（`%APPDATA%\oar\data`、`~/.oar/data`）中的 `rescued-package-data/<time>/`，中继会在下次启动时接管这份副本。npm 10 和 11 会执行该复制（11.21 会显示一条警告），如果复制失败，它们会把旧版本连同其数据恢复回去。npm 12 会跳过复制，除非允许了 `@oar-sh/oar`：这时安装会成功，但旧数据就丢失了。使用 `strict-allow-scripts` 时，npm 11 和 12 会拒绝安装且不做任何更改。`.npmrc` 中的 `allow-scripts` 条目对 0.9.13 的 **Update** 按钮或 `oar update` 没有帮助，因为它们自己的 `--allow-scripts` 会替换该条目。为安全起见，请手动完成这次更新：

1. 关闭所有 `gh copilot` 会话（它的扩展会再次启动中继），然后运行 `oar stop`，等到 `oar status` 显示中继没有在运行。如果 0.9.13 的 `oar stop` 无法停止由开机启动器启动的中继，请在安装之前结束中继：在任务管理器中结束中继的进程（运行 OAR 的 node.exe）。
2. 运行 `npm root -g`，然后按它输出的文件夹打开 `<that folder>/@oar-sh/oar/server`（通常是 `%APPDATA%\npm\node_modules\@oar-sh\oar\server`）。把 `data` 和 `uploads` **两个**文件夹连同其中的所有文件复制到安全的地方。
3. 在允许 npm 安装脚本的情况下更新：`npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`。绝不要用 `--ignore-scripts` 更新：它会跳过复制和原生模块（better-sqlite3、koffi），导致中继之后无法启动。
4. 启动中继之前，把这两个文件夹复制回同一个 `server` 文件夹。
5. 运行 `oar start`。在 OAR `logs` 文件夹的 `relay-console.log` 中查找 `[data] Brought over the database …`：你的对话应该已经回来了。已经位于 OAR 数据文件夹中的数据库会保存在 OAR 文件夹（`%APPDATA%\oar`、`~/.oar`）的 `backups/<time>/` 中。被接管的文件夹会把它的数据库保留为 `copilot.db.adopted-<time>`；检查过的其他文件夹则把各自的数据库保留为 `copilot.db.older-<time>`。不会删除任何内容。
6. 如果中继停止并显示 `[data] Not starting: each database has changes newer than the other's`，说明两个数据库中都有工作内容。该行会列出两个文件夹，其中一个可能位于 `rescued-package-data/<time>/data` 下。选择要保留的那个，把另一个的 `copilot.db`、`copilot.db-wal` 和 `copilot.db-shm` 移到你自己的某个文件夹中（不要删除），然后再次运行 `oar start`。
7. 如果你已经在没有保存的情况下完成了更新，而且没有复制任何内容，OAR 无法从包中恢复数据库。

0.9.14 中还有：

- **无法使用其数据运行的中继会以退出代码 78 停止**：另一个中继持有它的锁时、两个数据库都有更新的工作内容时，或无法创建它的数据或上传文件夹时。退出前的那一行会说明是哪种情况以及该怎么做。0.9.14 的 `oar service install` 写入的 systemd 单元不会重启它；再次运行 `oar service install` 即可得到该单元。参见[每个数据文件夹一个中继](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#lock)。
- **接管大型数据库需要几分钟。** 中继会记录数据库的大小、至少每分钟一次的进度以及每一步的耗时，`oar start` 也会在此期间说明它仍在接管。不要启动第二个中继。
- **Windows 自启动**现在会等待 `%TEMP%` 和数据所在的驱动器就绪，最多 5 分钟；更新后的首次启动会把生成的条目或启动器更新到最新。参见[自启动](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows-data)。
- **Cursor 智能体的存储**移到数据文件夹中的 `cursor-agents`，**上传文件跟随 `dataDir`**；早期版本留在 `server/uploads` 或状态文件夹的 `uploads/` 中的上传文件仍会在原处读取。参见[文件与文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#outside)。
- Node.js 22.13 或更高版本仍然够用。

<a id="upgrade-0-9-13"></a>

### 0.9.13

- **迁移 0018** 添加在中继重启后保留任务控制台的表，并在首次启动时自动运行。更新之前的中继保存在内存中的已结束行，会在重启到新版本时最后一次丢失。Node.js 22.13 或更高版本仍然够用。
- **新设置**位于 **Settings → General**：**Ask after a queued relay restart has waited**（默认 30 分钟）和 **After a relay restart, tell interrupted sessions to carry on**（中继重启后，让被中断的会话继续）（默认关闭）。新通知 **Queued relay restart waited its maximum time**（排队的中继重启已等待最长时间）默认开启。参见[设置](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#general)和[等待时间很长时](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#max-wait)。
- **监视中的智能体**：没有指定事件的订阅现在会略过正常结束的 shell 命令；已结束的子智能体和失败仍会唤醒它。指定了事件的订阅则保持不变。指定 `task_finished` 可获得每个任务的结束事件。参见[默认事件](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#default-events)。
- **不指定模型就向现有对话发送消息的脚本**现在会使用该对话自己的模型、推理强度和模式，而不是中继的第一个模型；如果该模型已从模型目录中移除，则会得到 `409` 和错误码 `CONVERSATION_MODEL_UNAVAILABLE`。参见[模型与推理](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agents)。
- **向 `relay_tool` 传入模型的智能体**必须使用目标列出的 id；未知的 id 现在会被拒绝，并返回 `REMOTE_RELAY_UNKNOWN_MODEL`。参见[接受哪些模型](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#models)。

<a id="upgrade-0-9-12"></a>

### 0.9.12

- **迁移 0017** 为长对话的历史记录添加两个索引，并在首次启动时自动运行。Node.js 22.13 或更高版本仍然够用，也不需要更改任何设置或 `config.json` 键。
- **两个新设置**位于 **Settings → General**：**Mark a background task as quiet after**（后台任务多久无输出后标记为静默）（默认 10 分钟，作用于中继）和 **Messages kept per conversation for switching back**（每个对话保留的消息数，用于切回）（默认 200，作用于每个浏览器）。参见[设置](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#general)。
- **Claude 后台命令**默认可运行 2 小时，Claude 请求时最多可运行 8 小时：**Settings → Providers → Claude → Claude background command limit**（设置 → 提供商 → Claude → Claude 后台命令上限）。OAR 现在会为它的 Claude 会话设置 `BASH_DEFAULT_TIMEOUT_MS`、`BASH_MAX_TIMEOUT_MS` 和 `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`，因此中继环境中这些变量的值不再生效。参见[后台命令上限](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#background-limit)。
- **你更新时正在运行的会话**会保留原来的智能体，直到它重新启动；在此之前，命令的控制台中不会显示输出。参见[正在运行的会话](#sessions)。

<a id="upgrade-0-9-11"></a>

### 0.9.11

- **位于另一台机器上的反向代理之后时，请设置 `trustProxy` 和 `allowedOrigins`。** 0.9.11 是第一个会检查实时连接来源的版本，并且只在代理受信任时才从 `X-Forwarded-*` 请求头读取客户端地址、主机和协议。位于中继所在机器上的代理或隧道本来就受信任。对于另一台机器上的代理，或会重写 `Host` 请求头的代理，请把这两个键添加到 `config.json` 并重启中继。缺少它们时，页面能加载，但收不到实时更新，而且所有客户端共用代理的地址及其登录锁定。参见[另一台机器上的代理](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#other-host)。
- **同一地址在一分钟内输入十次错误令牌后会收到 `429`**，直到这一分钟结束。来自中继所在机器、未经任何转发的请求永远不会被计数。参见[登录保护](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#protections)。
- **`?token=` 只对页面地址有效。** 使用 `?token=` 获取 API、文件或资源地址的脚本必须改为发送 `Authorization: Bearer <token>` 或使用 cookie；Socket.IO 客户端把它作为 `auth.token` 传递。参见[出示令牌的方式](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#present)。
- **Restart web relay、取消排队的重启以及 Empty queue（清空队列）只需要令牌**，可以在任何已登录的设备上执行。会话 worker 套接字和图片操作的执行只响应来自中继所在机器、且未经任何隧道或代理转发的请求。参见[只有中继所在机器才能使用的端点](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#localhost-only)。
- **四个数据库迁移**（预览、会话分组、分组中的位置、分享访问日志）会在首次启动时自动运行。Node.js 22.13 或更高版本仍然够用。
- **依赖版本已固定。** OAR 直接使用的包（其中包括 Claude、Copilot 和 Cursor 的 SDK）会按该版本测试时的确切版本安装；更新的版本会随 OAR 更新一起到来。

<a id="changelog"></a>

## 变更内容

变更日志位于 [oar.sh](https://oar.sh/zh-cn/#changelog)，也以 `CHANGELOG.md` 的形式保存在仓库中。每个版本在 GitHub 上也有发布说明，可通过 **Settings → General** 中的 **release notes** 链接打开。如果某个版本有需要你执行的更新步骤，它们位于该版本条目的 *Upgrade notes*（升级说明）下。

<a id="troubleshooting"></a>

## 无法正常工作时

| 你看到的情况 | 该怎么做 |
|---|---|
| 检查没有发现任何版本 | 按下 **Check for updates**，并查看它旁边的那一行。`Update check failed — the update server could not be reached` 表示中继主机在 5 秒内没有收到 oar.sh 的应答；请检查它的网络和代理。按下按钮后显示 `Never checked.` 也是同样的意思 |
| 开关和按钮被禁用 | 中继设置了 `OAR_NO_UPDATE_CHECK=1`。取消该设置并重启中继，或使用 `oar update --to <version>` |
| `oar update` 显示 `Could not fetch <url>.` | 终端无法访问清单，或 `OAR_UPDATE_MANIFEST_URL` 有误。试试 `oar update --to <version>` |
| 更新因权限错误（`EACCES`）而失败 | npm 无法写入包所在的文件夹。不要使用 `sudo`。在 macOS 或 Linux 上运行安装程序，或者为你的用户提供一个归其所有的全局 npm 文件夹；参见[安装](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#npm) |
| 更新运行了，但中继没有回来 | 重启会等待正在运行的轮次；找到横幅，然后等待或取消重启。如果中继已停止，用 `oar start` 启动它，并查看中继[日志文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#logs)中的日志 |
| 更新后版本没有变化 | `Update to <version> did not apply.` 这一行及其下方的日志会说明原因。在终端中运行 `oar update` 或 `oar update --to <version>`，并查看 npm 的输出 |
| 在想要离开的 beta 版本上，`oar update` 显示 `Already up to date` | 使用 `oar update --to <stable version>` |
| `Update failed: @oar-sh/oar@<version> is installed, but its SQLite binding did not build …` | <kbd>0.9.23 新增</kbd> Termux、32 位 ARM 或 FreeBSD：缺少构建工具，或构建出错。中继继续运行。安装 Python 3、make 和 C++ 编译器，在 Termux 上运行 `pkg install python clang make`，然后运行 `oar build-native`，再重启中继 |
| <kbd>0.9.33 新增</kbd> `Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (…)`，或 `oar update` 的 `Not updated to <version>: its SQLite binding could not be built here (…).` | Termux、32 位 ARM 或 FreeBSD：缺少构建工具。什么都没有安装，中继继续运行。安装消息中指出的东西（node-gyp 用 `npm install -g --ignore-scripts node-gyp`；Python 3、make 和 C++ 编译器，在 Termux 上用 `pkg install python clang make`），然后再次更新 |
| <kbd>0.9.33 新增</kbd> `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (…)`，或 `oar update` 的 `Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.` | 新版本的绑定构建失败，且它的 better-sqlite3 与正在运行的不同，因此重新安装了正在运行的版本及其绑定；中继继续运行。构建输出在 **Update log** 中。修复它指出的问题，然后再次更新 |
| 没有 **Update** 按钮 | 中继从 git 检出运行、该版本已被关闭，或者还不知道有更新的版本。请先按下 **Check for updates** |
| 更新后，Claude 或 Cursor 对话显示 `Installing the … SDK` | <kbd>0.9.24 新增</kbd> 中继会下载一次新版本的智能体 SDK。下载完成后消息就会运行。参见疑难解答中的[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks) |

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/updates/">oar.sh/zh-cn/docs/updates/</a> 的副本。在此处所做的更改会被覆盖。</sub>
