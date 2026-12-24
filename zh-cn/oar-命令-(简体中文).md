<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-oar-command) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · **简体中文** · [繁體中文](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`oar` 是中继所在机器上的命令行。它写入配置文件，启动和停止中继，打印你在浏览器中打开的地址，安装登录时启动的服务，[更新 OAR](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，检查安装情况，也能把它再卸载掉。它作用于启动它的那个安装，并且只在它运行的那台机器上起作用；它不会与另一台机器上的中继通信。

不带任何参数运行 `oar` 会显示一个菜单，运行 `oar help` 会显示用法说明。如何安装 OAR 见[安装](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)，首次启动见[首次运行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)。

<a id="commands"></a>

## 命令

| 命令 | 作用 |
|---|---|
| [`oar`](#menu) | 在终端中显示菜单；在其他地方显示状态和用法说明 |
| [`oar setup`](#setup) | 写入配置文件：访问范围（仅本机或局域网）和端口，并生成中继令牌；在 Windows 上还有自启动模式 |
| [`oar start`](#start) | 在后台启动中继；<kbd>0.9.46 新增</kbd> `--force` 会在一个正在运行的较旧中继旁边启动它 |
| [`oar stop`](#stop) | 在没有正在运行的轮次时停止中继 |
| [`oar restart`](#restart) | 重启正在运行的中继，或启动已停止的中继 |
| [`oar status`](#status) | 报告中继是否在运行，以及 <kbd>0.9.46 新增</kbd> 它的版本与这个 `oar` 的版本；退出代码为 0、3 或 4 |
| [`oar url`](#url) | 打印中继地址，并在手机可以使用该地址时打印二维码；`--sign-in` 会打印一次性登录链接 |
| [`oar agent-token`](#agent-token) | <kbd>0.9.27 新增</kbd> 为中继主机上的脚本打印一个智能体令牌 |
| [`oar update`](#update) | 安装最新版本或你指定的版本，并重启中继 |
| [`oar build-native`](#build-native) | <kbd>0.9.23 新增</kbd> 在没有附带预构建 SQLite 绑定的平台上构建它：Termux、32 位 ARM、FreeBSD |
| [`oar sdk`](#sdk) | <kbd>0.9.24 新增</kbd> 显示中继按需下载的智能体 SDK，或不经过中继安装一个 SDK |
| [`oar service`](#service) | 安装、移除或报告登录时启动的服务 |
| [`oar autostart`](#autostart) | <kbd>0.9.15 新增</kbd> 切换中继自行启动的方式：登录时、开机时或关闭 |
| [`oar uninstall`](#uninstall) | <kbd>0.9.15 新增</kbd> 移除自启动条目和软件包；数据会保留，除非你加上 `--purge` |
| [`oar doctor`](#doctor) | 打印安装情况、配置文件和它找到的提供商 CLI |
| [`oar backup`](#backup) | <kbd>0.9.20 新增</kbd> 把数据库复制到备份文件夹，中继运行时也可以 |
| [`oar help`](#help) | 打印用法说明 |
| [`oar version`](#help) | 打印版本 |

大多数消息以 `[oar]` 开头。错误输出到标准错误，正常输出到标准输出。

<a id="version-check"></a>

## 版本检查 <kbd>0.9.46 新增</kbd>

在执行每个命令之前，`oar` 会把自己与中继进行比较：与正在运行的中继的版本和 schema 比较，或者在没有中继应答时，与数据库中盖章的 schema 版本比较，读取时不做任何改动。

- 比中继或数据库的 schema **更旧**的 `oar` 会拒绝 `start`、`restart`、`update`、`backup`、`setup`、`service`、`autostart`、`uninstall`、`build-native` 和 `sdk`。它以代码 78 和 `CLI_VERSION_MISMATCH` 退出，并写出两个版本和这个 `oar` 的路径。没有覆盖的办法：请使用随中继一起提供的 `oar`，或用它自己的 Node.js 的 npm 重新安装这一个（`npm install -g @oar-sh/oar`；在检出中则 `git pull`）。参见[这台机器上的另一个 oar](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#another-oar)。
- 比正在运行的中继**更新**的 `oar` 只拒绝 `start`，因为那会在它旁边再运行一个中继（`--force` 仍会启动）。`restart` 和 `update` 会继续：它们正是中继升级到新版本的方式。在已停止、且数据库更旧的中继上，`start` 照常运行，中继会迁移数据库。
- 一个较旧 OAR 的中继在不应答期间仍持有它的锁、且其进程还活着，就算作一个正在运行的较旧中继：`start`（包括带 `--force` 的）、`restart` 和 `update` 都会以代码 78 和 `CLI_VERSION_MISMATCH` 拒绝，写出它的进程和锁文件，并保留锁不动。请用启动它的那个 `oar` 停止那个中继；如果那个进程不是中继，就删除锁文件。
- 其他所有不匹配，以及其他所有命令（`status`、`stop`、`url`、`agent-token`、`doctor`、`help`、`--version`、菜单），都会显示一行警告然后继续。菜单会在你选择每个条目时检查它。

0.9.45 或更旧的 `oar` 不会检查。

<a id="parsing"></a>

## 如何解析命令行

- 命令是第一个不是选项的词。选项可以出现在它前面：`oar --port 3400 setup` 等同于 `oar setup --port 3400`。
- `--port`、`--migrate-from`、`--to`、`--autostart` 和 <kbd>0.9.20 新增</kbd> `--reason` 需要一个值，可以作为下一个词，也可以写成 `--port=3400`。缺少值时，`oar` 会打印 `--port needs a value.` 并以 2 退出。对于 `oar update --to`，请使用以空格分隔的写法；参见该命令下的说明。
- 出现在 `--` 之前的 `--help` 或 `-h` 会打印用法说明并以 0 退出，无论这一行上还有什么。
- 没有给出其他命令时，`--setup`、`--start`、`--stop` 和 `--status` 表示对应的命令：`oar --setup --start` 等同于 `oar setup --start`。
- 没有命令时，`--version` 或 `-v` 打印版本。<kbd>0.9.28 新增</kbd> 没有命令时，`--migrate-from` 会打印 `--migrate-from needs a command.`（它属于 `oar setup`）。没有命令时，`--` 部分、`--install-extension` 或 `--no-install-extension` 会得到已移除的 [`oar copilot`](#copilot) 的那一行提示。
- 每个命令只接受自己的选项；否则会（向标准错误）打印下列消息之一，再打印用法说明，退出代码为 2：

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

没有任何命令接受 `--` 部分。

<a id="menu"></a>

## 菜单：`oar`

在终端中，`oar` 会显示版本、中继是否在运行、URL（不带令牌）、端口、访问范围、服务状态和任何警告，然后是以下条目：

| 键 | 条目 | 运行 |
|---|---|---|
| `1` | Start（启动） | `oar start` |
| `2` | Stop（停止） | `oar stop` |
| `3` | Restart（重启） | `oar restart` |
| `4` | Show URL and QR code（显示 URL 和二维码） | `oar url` |
| `5` | Settings（设置） | `oar setup`，包括它的提问 |
| `6` | Install or remove the service（安装或移除服务） | 未安装服务时运行 `oar service install`；已安装时，在 `Remove the service? [y/N]` 之后运行 `oar service remove`；在不支持服务的地方运行 `oar service status` |
| `7` | Update（更新） | `oar update`。更新成功后菜单会关闭，因为它自己的文件已被替换 |
| `8` | Doctor（诊断） | `oar doctor` |
| `q` | Quit（退出） | |

用方向键（或 `j` 和 `k`）移动并按 Enter，或者按数字键或 `q`；<kbd>0.9.28 新增</kbd> 超出最后一个条目的数字不起作用。某个条目运行完后，按任意键返回菜单。在提问中按 Ctrl+C 会返回菜单；在菜单中按 Ctrl+C 会以退出代码 130 结束 `oar`。环境变量 `NO_COLOR` 会关闭颜色。无法读取单个按键的终端会得到同样的列表，并带有 `Choose (1-8, q):` 提示。0.9.28 之前，菜单还有第九个条目 **Copilot session**（Copilot 会话，即 `oar copilot`）。

当标准输入或输出不是终端时，`oar` 会打印 [`oar status`](#status) 所打印的内容、一个空行和用法说明，并以 0 退出，无论状态如何。

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

在 OAR 的状态文件夹中写入 `config.json`（[`oar` 在哪里保存它的文件](#files)；各个键见 [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)）。安装之后运行它，以后每当你想换一个端口、访问范围或令牌时也运行它。该命令不涉及的设置在现有配置文件中保持原样。

在终端中，并且你没有传入 `--port`、`--lan`、`--local`、`--new-token`、`--autostart` 或 `--defaults` 中的任何一个时，它会提出三个问题，并在方括号中显示当前值；按 Enter 保留该值。<kbd>0.9.15 新增</kbd> 在 Windows 上，第四个问题询问中继如何启动，默认值是当前生效的模式；无法读取开机任务时会省略这个问题。[首次运行](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)会逐一讲解这些问题。

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| 选项 | 值 | 默认值 | 效果 |
|---|---|---|---|
| `--port` | 数字，1 到 65535 | 配置文件中的端口；对新配置文件，是从 3333 往上的第一个空闲端口（尝试 20 个，否则为 3333） | 不经询问直接设置端口。被其他程序占用的端口会被拒绝 |
| `--lan` | 无 | 配置文件中的访问范围 | 允许你网络中的其他设备访问（`localhostOnly: false`）。不能与 `--local` 同时使用 |
| `--local` | 无 | 配置文件中的访问范围；新配置文件为 *this machine only*（仅本机） | 只允许本机访问 |
| `--new-token` | 无 | 保留令牌；新安装会得到一个随机令牌 | 生成新的中继令牌。<kbd>0.9.27 新增</kbd> 它的输入和输出都需要终端，并询问 `Type NEW to make a new relay token (the current one stops working):`；输入 `NEW` 以外的任何内容都不会做改动（以 1 退出）。旧令牌立即失效；已登录的浏览器保持登录，智能体继续工作 |
| `--autostart` | `signin`、`boot` 或 `off` | 当前生效的模式 | <kbd>0.9.15 新增</kbd> 不经询问直接切换自启动，与 [`oar autostart`](#autostart) 相同：在 Windows 上是登录条目或开机任务（一次管理员提示），在 Linux 上是服务。仅限全局安装：git 检出会被拒绝，并且不写入任何内容 |
| `--defaults` | 无 | 关闭 | 什么都不问，即使在终端中也是如此，并且不经询问就重启正在运行的中继 |
| `--start` | 无 | 关闭 | 仅限全局安装（安装程序会使用它）。存在 systemd 用户会话时，它还会写入服务 unit；然后启动中继，有服务时通过服务启动。在 git 检出中会被忽略 |
| `--migrate-from` | 一个文件夹 | 无 | 把项目改名之前的 git 检出的状态（`<folder>/server`）复制到 OAR 的状态文件夹中。源文件夹从不会被更改。仍从该处运行的中继会阻止复制。仅限全局安装。每次你指定一个文件夹时它都会运行：已经迁移过且其数据库仍在的文件夹只会显示 `<state folder> is already migrated from <folder>; nothing to do.`；没有可迁移内容的文件夹会报错（`Nothing to migrate from <folder>: <reason>.`）；数据库中已有对话的状态文件夹会拒绝迁移，且不会覆盖任何内容。参见[文件与文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#migrate) |

当端口上没有任何程序应答，并且可以在本机上绑定它时，该端口即为空闲。本安装自己正在运行的中继所用的端口算作空闲。在 WSL 中，Windows 占用的端口也会被拒绝。对于端口 3333 已被占用的新配置文件，setup 会显示 `Port 3333 is in use — using <port>.` 全局安装还会自动从之前的托管配置文件夹接管一次状态，无需该选项。

它的执行步骤：

1. 迁移旧状态（全局安装）：自动迁移一次之前的托管配置文件夹，或迁移 `--migrate-from` 指定的文件夹。`[oar] Migrated <folder or "earlier relay state"> into <state folder> (<n> items, sources untouched; receipt in backups/MIGRATION.md).`
2. 写入 `config.json`（在 Windows 以外的系统上权限为 600）并打印 `[oar] Wrote <path>`。新配置文件包含 `port`、`localhostOnly`、`pollIntervalMs`（3000）、`processingTimeoutMs`（600000）和 `conversationSessionMode`（`isolated`）。<kbd>0.9.27 新增</kbd> 它不含令牌：setup 把中继令牌的哈希保存在数据文件夹中的 `relay-secrets.json` 里，并把早期版本的 `authToken` 从配置文件中删除。
3. <kbd>0.9.15 新增</kbd> 按 `--autostart` 或提问的回答切换自启动（全局安装）。它以该模式运行 [`oar autostart`](#autostart) 并打印其输出行。
4. 如果中继正在运行，并且令牌、端口或访问范围发生了变化，它会重启中继，并等待中继以新设置应答。在终端中，它会询问 `The relay is running. Restart it now to apply the change? [Y/n]`；回答否时，它会打印 `The running relay keeps its earlier settings until it restarts: oar restart`。没有终端时，它不经询问直接重启。
5. 打印中继 URL，并在手机能访问该地址时打印二维码（局域网访问，且网络地址不是 WSL 内部地址）。<kbd>0.9.27 新增</kbd> 它刚生成的令牌会在该地址中出现一次，并单独跟在一行中：`Relay token (shown once, keep it in your password manager): <token>`。输出没有连接终端时，setup 不打印令牌：`A new relay token was made and stored as a hash; it is not printed without a terminal. To get one you can see, run in a terminal on this host: oar setup --new-token`。如果自启动步骤没有成功，它随后会显示 `The config is written; the autostart step did not go through (see above).` 并以 1 退出。
6. 中继未运行时，说明如何启动它：`oar start`（不存在服务时附带关于 `oar service install` 的提示）；在 git 检出中则是 `npm start`。

| 退出代码 | 情形 |
|---|---|
| 0 | 配置文件已写入，并且所要求的重启或启动成功 |
| 1 | 端口被占用；中继没有重启或没有启动起来；迁移被拒绝或失败（有中继从源文件夹或在状态文件夹上运行、数据库中已有对话、你指定的文件夹中没有可迁移的内容）；自启动步骤没有成功；在 git 检出中使用 `--autostart` |
| 2 | `--port` 不是 1 到 65535 之间的数字（`--port expects a number from 1 to 65535.`）、`--autostart` 不是 `signin`、`boot` 或 `off`（`--autostart expects signin, boot or off.`），或同时给出了 `--lan` 和 `--local` |
| 130 | 在提问中按 Ctrl+C |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

在后台启动中继，并打印中继 URL（<kbd>0.9.27 新增</kbd> 不带令牌，也不带二维码）。<kbd>0.9.46 新增</kbd> 在一个正在运行的较旧中继旁边，它会以代码 78 拒绝：请改用这个 `oar` 重启那个中继，或加 `--force` 仍要启动（参见[版本检查](#version-check)）。它需要配置文件：没有配置文件时，它会打印 `No config yet — run: oar setup`。没有自己的服务的 git 检出会被拒绝（`This is a git checkout — start the relay with: npm start, or run it as a service: node bin/oar.js service install`）。两者都以 1 退出。<kbd>0.9.20 新增</kbd> 在已安装了服务的检出中，`node bin/oar.js start` 会启动该服务，参见 [`oar service`](#service-linux)。

- 已经在应答的中继不会被改动：`The relay is already running. It keeps the version and settings it started with until you restart it: oar restart`。
- 如果中继仍以某次 `oar setup` 之前的设置运行，`oar start` 会说明这一点并指向 `oar restart`。
- 安装了 systemd 用户服务时（Linux），会启用并启动该服务。否则中继会作为后台进程启动，该进程在终端关闭后继续存在，并把 `server.log` 和 `server-err.log` 写入日志文件夹。重启机器后，请再次运行 `oar start`，或设置[登录时启动](#service)。
- 它最多等待 20 秒让中继应答；如果它启动的进程结束了，就提前停止等待。随后显示：`The relay did not come up — see <log folder>/server-err.log`（通过服务启动时：`see journalctl --user -u oar`）。<kbd>0.9.14 新增</kbd> 当一个存活的中继持有锁时，第二行会指出该锁并说明该怎么做：`The lock <path> is held by relay process <pid> (started <time>): oar stop, or end process <pid>.` 当锁中记录的进程无法确认是中继时：`The lock <path> names process <pid>, which cannot be told to be a relay: if no relay is running, end process <pid> or delete the lock.`
- <kbd>0.9.14 新增</kbd> 仍在迁移它此前所用数据库的中继（更新到 0.9.14 后的首次启动）不算作启动失败：`oar start` 会显示 `The relay (process <pid>) is bringing over the database it ran on until now (…) and is still running; it answers once that is done.` 并指出它的日志。<kbd>0.9.20 新增</kbd> 中继在新版本迁移之前备份数据库时（`is backing up its database … before this version's migrations`），或等待正在写副本的 [`oar backup`](#backup) 时，也是如此。
- 对于其中继仍在启动的锁，会最多等待 5 秒。旧版本留下的、其中继不应答的锁会被删除（`Removing a leftover relay lock`）；<kbd>0.9.14 新增</kbd> 本版本写入的锁则留给中继处理，中继自己会识别过时的锁（参见[每个数据文件夹一个中继](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#lock)）。
- 被其他程序占用的端口，或使用其他令牌的中继：`Port <port> is in use by another program, or by a relay with another token.`，并提示用 `oar setup --port <port>` 换一个端口。
- 在 WSL 中，Windows 占用该端口时它会发出警告（[WSL](#wsl)）。

退出代码 0：中继在运行，或仍在迁移其数据库。退出代码 1：没有配置文件、git 检出、端口被占用，或中继没有启动起来。

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

需要配置文件（没有时以 1 退出）。

- 中继会通过它自己的接口收到停止请求，并在没有正在运行的轮次时停止。如果有轮次正在运行，会打印 `Waiting for the relay's running turns to finish …`。`oar stop` 最多等待 30 秒，然后打印 `The relay is stopped.` 或 `The relay is still busy; it stops by itself when its running turns finish (at once: oar stop --now).` 两种情况都以 0 退出。
- <kbd>0.9.20 新增</kbd> 在 systemd 服务下也是如此。单元保持启用，这一行还会加上 `The service stays enabled: it starts again at the next boot, or with: oar start`。在 0.9.20 之前，服务会立即停止。
- `--now` 不等待。在服务下，它运行 `systemctl --user stop oar`，这会结束正在运行的轮次，并显示 `The relay service is stopped. It starts again at the next boot (without lingering: at the next login); to take it out: oar service remove`。没有服务时，它请求中继立即停止。在服务下，没有响应的中继也会以同样的方式通过 `systemctl` 停止。
- <kbd>0.9.27 新增</kbd> 在终端中，`--now` 会先询问 `Stop the relay now? Running turns are cut off. [y/N]`。没有终端时，它需要 `--yes`，否则会显示 `No terminal to ask on. To go ahead without the question, run: oar stop --now --yes`（以 1 退出）。这只是防止误操作，并不是一种保护。
- <kbd>0.9.27 新增</kbd> 没有服务时，`oar` 会用它自己的[智能体令牌](#agent-token)直接通过环回地址请求中继。早期版本的中继，或经过代理的调用，会应答 `The relay refused: stopping it is for you to do in the web UI (︙ → Restart web relay), since the oar command holds an agent token, not the relay token.`
- 没有中继在运行：`The relay is not running.`，以 0 退出。
- 端口被其他程序占用：`Port <port> is in use by another program, or by a relay with another token.`，以 1 退出。如果锁文件记录的是本安装的一个存活进程，第二行会给出它的进程 id，并让你从它的网页界面用 [**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)（︙ → 重启网页中继）重启它，或结束该进程。
- `The relay did not accept the stop request.` 或 `systemctl` 失败：以 1 退出。

在 Windows 上，以及在服务已安装但未运行的地方，中继通过它自己的接口停止；在那里，`--now` 会请求它不要等待。停止对正在运行的轮次有什么影响，参见[重启中继](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)。

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

重启正在运行的中继，使它加载新版本并重新读取配置文件，然后打印中继 URL。已停止的中继会改为启动，与 [`oar start`](#start) 相同。需要配置文件。

- <kbd>0.9.20 新增</kbd> systemd 服务正在运行时，中继同样会收到请求，并等待其正在运行的轮次。然后它把重启交给 systemd，由它用磁盘上的代码重新启动整个服务。在 0.9.20 之前，systemd 会立即重启它，正在运行的轮次会结束。
- `--now` 不等待。在服务下，它先清除单元的重启退避，然后运行 `systemctl --user restart oar`，正在运行的轮次会结束（[重启中继](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)）。没有服务时，中继会立即重启，与 **Restart now**（立即重启）一样。在服务下，没有响应或拒绝请求的中继也会以同样的方式通过 `systemctl` 重启。<kbd>0.9.27 新增</kbd> 与 `oar stop --now` 一样，它在终端中会询问 `Restart the relay now? Running turns are cut off. [y/N]`，没有终端时需要 `--yes`。
- 中继会收到重启请求，并等待其正在运行的轮次。该命令最多等待 60 秒，直到中继在配置文件的端口上以配置文件的令牌应答，然后打印 `The relay restarted.` 如果仍有轮次在运行：`The relay is still busy; it restarts by itself when its running turns finish.`，以 0 退出。<kbd>0.9.13 新增</kbd> 这次重启会像 **🌄 Restart web relay** 一样排队：浏览器会显示它的横幅，并在 **Ask after a queued relay restart has waited**（排队的中继重启等待多久后询问）之后，在那里询问是立即重启、继续等待还是取消（[重启会等待](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#queued)）。
- 以 1 退出并显示 `The relay came back on its earlier port and token: it was started with fixed ones (on its command line). Stop it, then run: oar start`：在命令行上指定了端口和令牌启动的中继（例如由旧版本的 [`oar copilot`](#copilot) 启动的中继）会保留它们。
- 以 1 退出并显示 `The relay did not accept the restart request. Restart it from the web UI (︙ → Restart web relay).`（[Restart web relay](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#restart)）、`systemctl --user restart oar failed` 或 `The relay did not come back — see <log folder>/server-err.log`（通过服务时：`see journalctl --user -u oar`）。
- 端口被其他程序占用：与 [`oar stop`](#stop) 相同的消息，以 1 退出。

<a id="status"></a>

## `oar status`

```bash
oar status
```

打印中继的状态，并以脚本可以检测的代码退出。<kbd>0.9.46 新增</kbd> 它只读取：不启动任何东西，也不写入或删除任何文件，包括中继的锁。

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| 行 | 含义 |
|---|---|
| `Not set up yet — run: oar setup` | 没有配置文件；它前面只有版本行 |
| `OAR <version>, schema <n>` | <kbd>0.9.46 新增</kbd> 这个 `oar` 的版本和它认识的 schema |
| `Relay: <version>, schema <n>` | <kbd>0.9.46 新增</kbd> 正在运行的中继的。没有中继应答时：`Database: schema <n> (<path>)`，读取时不做改动；schema 0 是一个还没有 0.9.46 或更新版本在其上启动过的数据库。对于持有锁、但不应答的较旧中继：`Relay: an older OAR, version unknown (process <pid> holds its lock)` |
| `The relay is running on port <port> (<access>): <url>` | 中继接受 `oar` 的令牌并应答。访问范围为 *LAN access*（局域网访问）或 *this machine only*。URL 不带令牌 |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>0.9.46 新增</kbd> 一个存活的进程持有中继的锁，但中继不应答：它正在启动、恢复或一直启动失败。这一行会指出它的 `relay-console.log` |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>0.9.46 新增</kbd> 中继在运行，但它的磁盘不接受写入；参见[中继暂停受理](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#storage-hold) |
| `This oar (…) is older than …` / `is newer than …` | <kbd>0.9.46 新增</kbd> 版本不匹配；参见[版本检查](#version-check) |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | 端口上没有任何程序应答 |
| `Port <port> is in use by another program, or by a relay with another token.` | 有程序应答，但不是使用此令牌的本中继 |
| `Owner token: <state>` | <kbd>0.9.27 新增</kbd> 是否设置了中继令牌：`set (hashed)`。从不显示令牌本身 |
| `Service: <state>` | *installed, running*（已安装，运行中）、*installed* 或 *not installed*（未安装）；<kbd>0.9.20 新增</kbd> 单元属于另一个安装时为 *not installed (oar.service belongs to another OAR install)*，即未安装，oar.service 属于另一个 OAR 安装。没有可报告的内容时会省略：macOS、没有 systemd 用户会话的 Linux、Linux 以外的 git 检出 |
| `Tunnel: <state>` | 仅当配置文件中开启了内置的 Cloudflare 隧道时显示。对于正在运行的中继：`running`、`not connected`、`not connected (<reason>)` 或 `off: <reason>`。否则为 `managed (cloudflared: <path>)` 或 `managed, cannot start: <reason>` |
| 一条警告 | 在更改了端口或令牌的 `oar setup` 之后显示 `The relay runs with its earlier settings; restart it to apply the new ones.`；在 WSL 中，警告 Windows 占用了该端口 |

退出代码 0：中继在运行（<kbd>0.9.46 新增</kbd> 处于存储保护时也是）。退出代码 3：中继已停止、端口被其他程序占用，或没有配置文件。<kbd>0.9.46 新增</kbd> 退出代码 4：一个存活的中继进程持有锁但不应答。

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

打印要在浏览器中打开的地址，与 `oar setup` 结束时的方式相同。<kbd>0.9.27 新增</kbd> 它不打印令牌：中继只保存令牌的哈希，因此没有任何文件保存着可供打印的令牌。需要配置文件（没有时以 1 退出）。其他情况以 0 退出。

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- 启用局域网访问时，地址是本机第一个非内部 IPv4 地址，第一行之后会跟着它的二维码。
- 启用了局域网访问但没有网络地址时：`LAN access is on, but this machine has no network address.` 在 WSL 默认的（NAT）网络模式下，地址是 WSL 内部地址；输出会说明这一点，并给出隧道或镜像网络模式作为解决办法。这些情况下没有二维码。
- 当正在运行的中继报告了隧道地址时，后面会跟一行 `Tunnel URL:`，以及它的二维码。
- 最后一行显示 `The relay is not running. Start it with: oar start`，或者在设置更改之后，说明中继在 `oar restart` 之前仍以之前的设置运行。

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>0.9.27 新增</kbd>

打印一个登录链接及其二维码，可在 10 分钟内让一个浏览器登录一次，无需中继令牌：

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- 该链接针对手机能访问的地址：隧道地址，否则是局域网地址。访问范围为仅本机时，它会显示 `That address is this machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.`
- 它只在终端中有效：输入和输出没有连接终端时，它会显示 `oar url --sign-in prints a sign-in link only in a terminal (stdin and stdout); --yes does not change that. In the web UI: Settings → Security → Sign in another device.` 设置了 `OAR_AGENT_TOKEN` 时（智能体的 shell），以及中继未运行时，它也会拒绝。
- 新链接会取代之前的那个，之前的链接随即失效；命令会说明这一点。
- 中继在 10 分钟内最多生成 3 个这样的链接。其他每个已登录的浏览器都会收到这次新登录的提醒（[新登录提醒](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#new-signins)），浏览器列表中会为它标注 *from the terminal (oar url --sign-in)*。
- 这些都不能把同一台机器上的智能体挡在外面；参见[这些防护的局限](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#not-closed)。

<a id="agent-token"></a>

## `oar agent-token` <kbd>0.9.27 新增</kbd>

```bash
oar agent-token
```

为中继主机上的脚本打印一个智能体令牌（`oara1_…`）。以 `Authorization: Bearer <token>` 发送它：它能打开智能体可以使用的路由，例如 `relay_tool` 或排队一次重启，但从不打开属于你的路由（参见[智能体可以做什么](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-tokens)）。<kbd>0.9.47 新增</kbd> 它通过 `relay_tool` `send` 向会话发送提示；直接的 `POST /api/message` 只在 **Settings → Security → Direct prompts from host scripts**（设置 → 安全 → 来自主机脚本的直接提示）打开时才可用（参见[来自智能体和脚本的提示](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#prompts)）。它不是中继令牌，中继令牌不保存在任何文件中。在会话内部，`OAR_AGENT_TOKEN` 已经设置好了。在中继第一次启动之前，它会显示 `No agent token yet: the relay makes its agent key at its first start (oar start).` 并以 1 退出。

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

从 npm 安装更新的 OAR 版本，并请求正在运行的中继重启。它是 **Settings → General**（设置 → 常规）中 **Update** 按钮在终端里的对应物（[更新 OAR](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#web)）。git 检出会打印 `This install runs from a git checkout — update with git pull, then restart the relay.` 并以 1 退出。

| 选项 | 值 | 默认值 | 效果 |
|---|---|---|---|
| `--beta` | 无 | 关闭 | 从更新清单中取 beta 通道的版本（[通道](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#channels)）。不加该选项时，beta 版本跟随 beta 通道，其他版本跟随 stable。没有版本的通道会回退到 stable |
| `--to` | `X.Y.Z`，可以带预发布后缀（`X.Y.Z-beta.N`） | 该通道的最新版本 | 不经清单，直接从 npm 安装这个确切的版本。较旧的版本也可以；它不会与正在运行的版本比较 |

> [!WARNING]
> **--to 后面要用空格**
>
> `--to 0.9.2` 可以。`--to=0.9.2` 能通过命令行检查，但会被忽略：`oar update` 随后会安装该通道的最新版本。

它的执行步骤：

1. 不带 `--to` 时，每次运行都会获取 `https://oar.sh/latest.json`（5 秒），无论网页界面中的[自动检查](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#check)是否开启。
2. 如果该通道的版本不比正在运行的版本新：`Already up to date (<version>).`，以 0 退出。
3. 打印 `Updating @oar-sh/oar <old> -> <new> ...` 并运行 `npm install -g @oar-sh/oar@<version>`。在 Windows 以外，它运行与运行 `oar` 的 Node.js 位于同一处的 npm，安装到软件包所在的前缀中；在 Windows 上则运行 `npm.cmd`。npm 会打印它自己的输出；然后显示 `Installed @oar-sh/oar@<version>.` <kbd>0.9.24 新增</kbd> 它不传入 `--allow-scripts`，因为 0.9.24 的包都没有安装脚本；0.9.23 传入 `--allow-scripts=koffi`。<kbd>0.9.33 新增</kbd> 它传入 `--ignore-scripts`。参见 [npm 12 与安装脚本](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#allow-scripts)，对于 `--to 0.9.23`，另见[退回 0.9.23](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#downgrade-0-9-23)。
4. <kbd>0.9.23 新增</kbd> 在 Termux、32 位 ARM 和 FreeBSD 上，像 [`oar build-native`](#build-native) 那样构建 SQLite 绑定。<kbd>0.9.33 新增</kbd> 在第 3 步之前，它会检查是否有 node-gyp、Python 3、make（FreeBSD 上是 `gmake`）和 C++ 编译器；缺少其中之一时：`Not updated to <version>: its SQLite binding could not be built here (…).`，以及需要安装什么，以 1 退出，且什么都没有安装。构建失败时，如果 better-sqlite3 版本相同，它会保留正在使用的绑定，否则会重新安装正在运行的版本：`Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.`，以 1 退出。只有这也失败时：`The relay keeps running the version it has loaded. Run oar build-native, then restart it.`，以 1 退出。失败之后都不会请求重启。
5. <kbd>0.9.28 新增</kbd> 删除旧版本的 `oar copilot` 写入 `~/.copilot/extensions/web-relay/` 的 Copilot CLI 扩展包装器，因为它现在会让 Copilot CLI 每次启动都失败：`Removed the Copilot CLI wrapper an earlier version wrote: <path>`。手动编辑过的包装器，或其扩展仍然存在的包装器（属于另一个旧版本的安装），会保留。
6. 如果有中继在运行，请求它在队列空闲后重启（`Relay restart requested — it restarts once the queue is idle.`）；没有中继时显示 `No running relay detected — the update loads on the next start.` 请求被拒绝时会打印 `Could not request a relay restart; restart it manually to load the update.` <kbd>0.9.27 新增</kbd> 它用 `oar` 自己的[智能体令牌](#agent-token)发出请求。

> [!NOTE]
> **在没有 systemd 服务的情况下从 0.9.26 或更早版本更新**
>
> 更新到 0.9.27 之后，用 `oar start` 启动的中继（macOS，或没有用户服务的 Linux）、由 Windows 自启动启动的中继，或由旧版本的 `oar copilot` 启动的中继，需要单独停止并启动一次：它的监视进程的命令行中仍带着旧的中继令牌。参见 [0.9.27 的升级说明](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#upgrade-0-9-27)。

退出代码 0：已安装，或已是最新版本。退出代码 1：git 检出；`--to` 不是 `0.9.2` 这样的版本；无法获取清单（`Could not fetch <url>.`）、清单的 `schemaVersion` 不是 1，或其中没有可用的版本；`npm install` 失败（`the running install is unchanged`）；<kbd>0.9.23 新增</kbd> SQLite 绑定没有构建成功。

| 变量 | 效果 |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | 阻止清单请求。`oar update` 随后会以 1 退出并指向 `oar update --to X.Y.Z`，后者仍然可用 |
| `OAR_UPDATE_MANIFEST_URL` | 改为从这个 URL 读取清单 |

<a id="build-native"></a>

## `oar build-native` <kbd>0.9.23 新增</kbd>

```bash
oar build-native [--force]
```

在已安装的包中构建 better-sqlite3 的 SQLite 绑定。better-sqlite3 为 x64 和 arm64 上的 Linux、macOS 和 Windows 附带预构建的绑定；在这些平台上，该命令打印 `better-sqlite3 ships a prebuilt SQLite binding for <platform>-<arch>; nothing to build.` 并以 0 退出，因此安装程序可以在任何地方运行它。在其他任何地方，即 Android 上的 Termux、32 位 ARM 和 FreeBSD，它用 node-gyp 编译绑定：优先使用 npm 自带的 node-gyp，否则<kbd>0.9.33 新增</kbd> 使用全局安装的那个（`npm install -g --ignore-scripts node-gyp`）；它不再回退到 `npx --yes node-gyp`。它需要 Python 3、make 和 C++ 编译器；在 Termux 上运行 `pkg install python clang make`。在 git 检出中是 `node bin/oar.js build-native`。

| 选项 | 值 | 默认值 | 效果 |
|---|---|---|---|
| `--force` | 无 | 关闭 | 在附带预构建绑定的平台上也进行构建。这只用于测试构建工具：better-sqlite3 会优先加载它的预构建绑定 |

它打印 `Building the SQLite binding of better-sqlite3 for <platform>-<arch> in <folder>; this takes a few minutes.`，接着是构建本身的输出，然后用新绑定打开一个数据库进行检查，最后打印 `The SQLite binding is built.` 构建最多进行 30 分钟，超时会被停止。失败时，它打印 `The build of the SQLite binding failed: <reason>.`；缺少工具时，还会说明要安装什么：在 Termux 上是 `Install the build tools first: pkg install python clang make, then run oar build-native again.`，在其他地方是 `Install Python 3, make and a C++ compiler (build-essential on Debian and Ubuntu), then run oar build-native again.` 没有这类提示时，它会打印构建输出的末尾部分。

**Update** 按钮和 [`oar update`](#update) 在这些平台上会在中继重启之前自行执行同样的构建。没有绑定就启动的中继会打印以下内容，然后退出：

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

退出代码 0：已构建，或无需构建。退出代码 1：构建失败，或构建出的绑定无法加载。

<a id="sdk"></a>

## `oar sdk` <kbd>0.9.24 新增</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

中继按需下载[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks)。`oar sdk` 和 `oar sdk status` 打印与 [`oar doctor`](#doctor) 中智能体 SDK 部分相同的行，只从磁盘读取，并以 0 退出。

`oar sdk install` 会立即安装一个 SDK，不经过中继，用于网页界面本身出了问题的无头主机：`claude` 是 Claude、Claude API 和 DeepSeek 对话使用的 Claude Agent SDK，`cursor` 是 Cursor SDK，`koffi` 是 Windows 辅助组件，仅限 Windows。它使用与中继相同的文件夹、版本、限制和锁，因此如果中继在此期间安装同一个 SDK，它会等待中继完成。npm 的输出会实时显示在终端中。在 git 检出中是 `node bin/oar.js sdk install …`。

| 选项 | 值 | 默认值 | 效果 |
|---|---|---|---|
| `--reinstall` | 无 | 关闭 | 再次安装固定版本，即使它已经安装 |

它以 `[oar] <SDK> <version> is ready in <folder>.` 结束，并以 0 退出。安装失败时，它打印 SDK 和错误并以 1 退出，例如 `[oar] Windows helper (koffi) is not available on this platform (linux-x64).` 没有指定 SDK 时，它打印 `[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` 并以 2 退出。<kbd>0.9.27 新增</kbd> `--reinstall` 失败时会如实说明，并写出仍在使用的文件夹：`[oar] <SDK>: the reinstall failed: <reason>. The installed folder <folder> stays in use.`，并以 1 退出；在此之前，它会说该 SDK 已就绪。

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

在每次登录时启动中继。单独的 `oar service` 等同于 `oar service status`。git 检出会被拒绝（以 1 退出），<kbd>0.9.20 新增</kbd> Linux 除外。[登录时启动](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)页面从所有者的角度说明这项服务。

<a id="service-linux"></a>

### Linux

一个 systemd *用户* unit，即 `~/.config/systemd/user/` 中的 `oar.service`。它以本安装的配置、数据和日志文件夹，以及你的 shell 的 `PATH`（加上 `~/.local/bin` 和所用 Node.js 的文件夹）运行中继。<kbd>0.9.20 新增</kbd> 崩溃后，中继自己的看护进程会再启动它两次；之后由 systemd 在 2 秒后启动它，然后等待时间逐渐变长，最长 5 分钟，并且从不放弃；254 之前的 systemd 则是每 10 秒一次。到 0.9.19 为止，systemd 在崩溃 5 秒后重启它。

| 词 | 作用 |
|---|---|
| `install` | 需要配置文件。写入 unit；运行 `loginctl enable-linger`，使中继在退出登录后继续运行（如果失败，会打印需要你自己运行的命令）；重新加载 systemd；停止你手动启动的中继，让服务可以接管端口；启用并启动服务。如果那个中继没有停止，服务会被启用，并在下次开机时接管（没有 lingering 时则在下次登录时），或者在那个中继停止并且你运行 `oar start` 之后接管。服务已在运行且单元有变化时：`The new unit applies at the next restart: oar restart --now` |
| `remove` | 禁用并停止服务，删除 unit，重新加载 systemd。没有服务时显示 `The service is not installed.` |
| `status` | `Service: installed, running`、`installed, not running`、`not installed`，或 <kbd>0.9.20 新增</kbd> `not installed for this install`。然后是 `Unit: <path> (<whose>)`，`oar.service.d/` 中每个文件一行 `Drop-in: <file> (your own settings, kept)`，lingering 关闭时还有 `Lingering is off: the relay stops when you log out.` |

<kbd>0.9.20 新增</kbd> *Whose* 是 `written by OAR for this install`、`written by an earlier OAR version`、`written by OAR for another install (<folder>)` 或 `hand-made`。手写的单元或属于另一个安装的单元，`install`、`remove` 和 `oar setup --start` 会保留它不动，并写出它；之后 `install` 和 `remove` 以 1 退出：

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| 选项 | 效果 |
|---|---|
| `--replace` | <kbd>0.9.20 新增</kbd> 用本安装的单元替换手写单元（`install`），或删除它（`remove`），之前先在它旁边保存一份副本 `oar.service.bak`，该名称已被占用时为 `oar.service.bak-2`：`Kept a copy of <unit> as <copy>` |

<kbd>0.9.20 新增</kbd> 在 git 检出中，`node bin/oar.js service install` 写入的单元会在检出中运行 `node server/server.js`，使用检出自己的配置、数据和日志，与 `npm start` 一样。在你的 shell 中设置的变量，例如 `COPILOT_WEB_RELAY_DATA_DIR`，不会被带过去；`install` 会逐个写出它们，并说明应把它们放进 `oar.service.d/` 中的某个文件。只有当手写单元的 `ExecStart` 运行 `<checkout>/server/server.js` 时，它才算检出的服务。

没有 systemd 用户会话时，该命令会说明这一点并以 1 退出。在 WSL 中，消息还会说明如何开启 systemd：在 `/etc/wsl.conf` 的 `[boot]` 下设置 `systemd=true`，然后在 Windows 中运行 `wsl --terminate <distro>`。

<a id="service-windows"></a>

### Windows

你的 Startup 文件夹中的一个条目会在你登录时启动中继。

| 词 | 作用 |
|---|---|
| `install` | 需要配置文件。开启登录时启动；它不会立即启动中继（`Start it now with: oar start`） |
| `remove` | 关闭登录时启动：`Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`、`on, at boot (scheduled task)` 或 `off` |

通过计划任务实现的开机启动，可以用 [`oar autostart boot`](#autostart) 设置，也可以在网页界面的 **Settings → General → Autostart (Windows)**（设置 → 常规 → 自启动，Windows）中设置（[Windows](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows-boot)）。只要该任务处于就绪状态，`install` 和 `remove` 就会拒绝执行（以 1 退出），并显示 `The relay starts at boot through a scheduled task. Change that with oar autostart signin|off, or in the web UI: Settings → General → Autostart (Windows).`；`status` 会报告它。

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start`，每个词都以 1 退出。

退出代码 0：完成，或 `status`。退出代码 1：Linux 以外的 git 检出、macOS、没有 systemd 用户会话、`install` 时没有配置文件、没有 `--replace` 时的手写单元、Windows 上有计划的开机任务，或 `install` 之后中继没有启动起来。退出代码 2：这三个词以外的词，或第二个词。

<a id="autostart"></a>

## `oar autostart` <kbd>0.9.15 新增</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

切换本安装的中继自行启动的方式。单独的 `oar autostart` 等同于 `oar autostart status`。git 检出会被拒绝（`This is a git checkout — autostart is for global installs.`，以 1 退出）。`signin` 和 `boot` 需要配置文件；`off` 和 `status` 不需要。[自启动](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows)从所有者的角度说明各种模式。

<a id="autostart-windows"></a>

### Windows

| 词 | 作用 |
|---|---|
| `signin` | 在你的 Startup 文件夹中写入条目；如果有开机任务，则将其删除（一次管理员提示）。打印 `The relay starts when you sign in to Windows.` 它不会立即启动中继 |
| `boot` | 注册计划任务 `oar-relay` 及其启动器（一次管理员提示：`Confirm the administrator prompt to register the boot task …`），并删除登录条目。打印 `The relay starts at boot, before anyone signs in (scheduled task \oar-relay).` 已处于开机模式时，它不做任何更改，也不请求提示；如果生成的启动器缺失或来自较早的版本，它会重新注册任务，需要一次管理员提示 |
| `off` | 删除开机任务（一次管理员提示）和登录条目。`Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | 模式和每个条目，每个条目标为 `(generated by OAR)` 或 `(hand-made)`；参见[状态](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows-status) |

管理员提示出现在这台电脑自己的桌面上，最多等待 2 分钟。只有 `schtasks` 调用以提升的权限运行。拒绝提示不会更改任何内容（`Nothing changed: the administrator prompt was declined.`）。使用 `--replace` 切换后，每份副本都会被列出：`Kept a copy of <entry> as <copy>`。在提示之后失败的切换会恢复它删除的任务，其错误行以 `Copies kept: …` 结尾。

只有 OAR 生成的条目才会被删除或覆盖。只要某个手动创建或编辑过的条目会留在新模式旁边，或会被新模式替换，就不会做任何更改，并会指出该条目；参见[不是 OAR 创建的条目](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#windows-hand-made)。

| 选项 | 效果 |
|---|---|
| `--replace` | 用 OAR 自己的条目替换手动创建的条目。它会先为每个条目保留一份副本，即 OAR 文件夹中的 `<name>.bak`：启动器的副本在启动器旁边，任务的副本是导出的 XML（`<task>.task.xml.bak`），Startup 条目也有副本。不加 `--replace` 时，手动创建的条目永远不会被更改 |

无法读取的开机任务，例如 *Access is denied*（拒绝访问），会阻止每一次切换，包括 `--replace`：`Nothing changed: the boot task could not be read (<reason>).`

<a id="autostart-other"></a>

### Linux 和 macOS

在 Linux 上，这些词对应 [`oar service`](#service)：`signin` 和 `boot` 运行 `oar service install`，`off` 运行 `oar service remove`，`status` 运行 `oar service status`。有 lingering 时，服务会在开机时启动。在 macOS 上：`Autostart is not supported on macOS yet. Start the relay with: oar start`，以 1 退出。

退出代码 0：完成，或 `status`。退出代码 1：git 检出、macOS、`signin` 或 `boot` 时没有配置文件、有手动创建的条目挡路、管理员提示被拒绝或失败、无法读取开机任务，或无法更改登录条目；在 Linux 上，还有 `oar service` 的那些情形。退出代码 2：其他词、第二个词或其他选项。

<a id="uninstall"></a>

## `oar uninstall` <kbd>0.9.15 新增</kbd>

```bash
oar uninstall [--purge] [--yes]
```

把 OAR 从这台机器上移除，同时保留你的数据。git 检出会被拒绝（`This is a git checkout — there is no global package to uninstall.`，以 1 退出）。<kbd>0.9.27 新增</kbd> 在终端中它会先询问 `Uninstall OAR? The relay stops and the package is removed (the data stays unless --purge). [y/N]`；没有终端时它需要 `--yes`。使用 `--purge` 时，它接着会提出它的问题（见下文）；然后依次：

1. 停止中继，与 [`oar stop`](#stop) 相同：它会等待正在运行的轮次。之后仍然繁忙的中继会让命令结束（`The relay finishes its running turns first; it stops by itself after them.`），其他任何内容都不会被更改。持有锁却不应答的中继（正在迁移数据库或正在启动）也会让命令结束：`The relay (process <pid>) is bringing over its database and does not answer yet; once oar status says it runs, run oar uninstall again.`，或 `A relay (process <pid>) holds <lock> without answering; stop it (oar stop, or end process <pid>).`
2. 删除 OAR 为本安装生成的自启动条目：在 Windows 上是开机任务（一次管理员提示）及其启动器和任务 XML，以及登录条目；在 Linux 上是 systemd unit，前提是它就是 `oar service install` 写入的那个。然后删除旧版本的 `oar copilot` 为本安装写入的、位于 `~/.copilot/extensions/web-relay/` 中的 Copilot CLI 扩展包装器。手动创建或更改过的条目或包装器，或属于另一个安装的，会保留并被指出（`Left as it is: <path> (hand-made)`）。
3. 使用 `--purge` 时，删除数据（见下文）。
4. 在后台启动 `npm uninstall -g @oar-sh/oar`，使用与运行 `oar` 的 Node.js 位于同一处的 npm，作用于软件包所在的前缀（在 Windows 上是 `npm.cmd`）。npm 无法移除正在运行的软件包，因此它会等到 `oar` 结束（最多 2 分钟），然后把 npm 的结果写入 `oar-uninstall.log`：位于 OAR 的 `logs` 文件夹中，使用 `--purge` 时位于临时文件夹中。

最后它会列出它做了什么：

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

当数据文件夹位于状态文件夹之外时，这一行会同时列出两者。中继停止时，会话 worker 会继续运行，而 npm 无法移除正在运行的程序所占用的文件。当仍有程序从该软件包运行时，命令会列出它们的进程 id，npm 会把它们的文件留在软件包原来位置旁边的一个隐藏 `.oar-*` 文件夹中；日志会指出该文件夹。等它们结束后删除它，最迟在重启机器之后。

如果某个步骤失败，命令会停止并说明原因（例如 `Uninstall stopped: <reason>.` 或 `The relay did not stop.`），然后显示 `Done: …` 和 `Not done: the autostart entries; the package.`（使用 `--purge` 时还有 `the data`），以及 `Run oar uninstall again once that is sorted out.`（使用 `--purge` 时：`oar uninstall --purge`）。

| 选项 | 效果 |
|---|---|
| `--purge` | 还会永久删除状态文件夹：配置文件、包含所有对话的数据库、<kbd>0.9.20 新增</kbd> 它的备份、上传的文件和日志，<kbd>0.9.24 新增</kbd> 以及 `sdks/` 中的智能体 SDK；`OAR_SDK_DIR` 放在状态文件夹之外的文件夹会保留。它会先显示 `--purge deletes <folder> for good: …`，然后要求你输入 `delete`（`Type "delete" to confirm: `）；输入其他任何内容都会以 `Not confirmed. Nothing was changed.` 结束。按 Ctrl+C 或没有可读取的输入时，以退出代码 130 结束，且不更改任何内容 |

使用 `--purge` 时，有些文件夹会在输入 `delete` 之后单独询问一次（`[y/N]`）：位于 git 检出内的状态文件夹、`rescued-package-data`（较早版本保存在其软件包内的数据），以及状态文件夹之外的数据文件夹（配置文件中的 `dataDir`，或 `COPILOT_WEB_RELAY_DATA_DIR`）。无论你输入什么，对于以下状态文件夹，`--purge` 都不会删除其中的任何内容：驱动器或文件系统的根目录、你的主文件夹或其上级文件夹、系统文件夹或其上级文件夹、Windows 文件夹内的文件夹、git 检出，或者其中没有 OAR 配置文件或数据库的文件夹：`--purge deletes nothing in <folder> (<reason>). Nothing was changed.` 这样的额外文件夹不会被列为可删除项（`Not deleted, and not offered: …`）。<kbd>0.9.20 新增</kbd> 位于状态文件夹之外的 `dbBackups.dir` 中的备份不会被删除：`Not deleted: the database backups in <folder> (dbBackups.dir in the config); delete them yourself if you want them gone.`

退出代码 0：已开始移除软件包。退出代码 1：git 检出；`--purge` 拒绝的状态文件夹；没有输入 `delete`；中继没有停止，或持有锁却不应答；无法删除某个自启动条目（提示被拒绝、无法读取开机任务）；无法删除某个文件夹；无法启动 npm（`remove it yourself: npm uninstall -g @oar-sh/oar`）。退出代码 2：其他选项。退出代码 130：在提问时按 Ctrl+C。

<a id="copilot"></a>

## `oar copilot`

已在 0.9.28 中移除，连同它打开的 Copilot 终端会话。Copilot 在中继的网页中运行；请用 [`oar start`](#start) 或[服务](#service)启动中继。`oar copilot`、`oar -- <args>`、`--install-extension` 和 `--no-install-extension` 现在会先打印下面这一行，再打印用法说明，并以 2 退出：

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) 和中继的首次启动会删除 `oar copilot` 写入 `~/.copilot/extensions/web-relay/` 的包装器；参见[文件与文件夹](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#outside)。

<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

打印 `oar` 找到的内容。没有选项，不更改任何内容，以 0 退出。

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| 行 | 含义 |
|---|---|
| `mode` | `global install` 或 `git checkout` |
| `state root` | 状态文件夹；在 git 检出中为 `(repo-local server/)` |
| `config` | 配置文件路径，没有配置文件时附带 `(missing — run: oar setup)`；此时会省略 `port`、`owner token` 和 `tunnel` |
| `port` | 配置文件中的端口；`localhostOnly: yes` 表示仅本机，`no` 表示网络 |
| `owner token` | <kbd>0.9.27 新增</kbd> 中继保存了令牌的哈希时为 `set (hashed)`；从不显示令牌本身。在 0.9.27 之前，这一行是 `auth token`，值为 `set` 或 `MISSING` |
| `tunnel` | `disabled`、`managed (cloudflared: <path>)` 或 `managed, cannot start: <reason>` |
| `database` | 路径和以 MB 为单位的大小，或 `(not created yet)`。<kbd>0.9.20 新增</kbd> 文件是 `oar.db`，在 0.9.20 之前的安装上是 `copilot.db`。它下面的行会写出异常情况：`oar.db` 旁边的 `copilot.db`，下一次启动会比较两者；或者没有对应数据库的 `-wal` 或 `-shm` |
| `backups` | <kbd>0.9.20 新增</kbd> 备份文件夹，或者为什么不往那里写入。下面依次是：中继是否在启动时备份以及保留多少份、最近一次的结果（`written <file>`，或带原因的 `skipped:` 或 `failed:`）、此中继自己的备份，以及该文件夹中的其他文件，它们从不轮换。参见[备份](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup) |
| `provider CLIs` | `copilot`、`claude` 和 `grok`：`<cli> --version` 输出的第一行（截断到 60 个字符），没有输出时为 `installed`，命令失败或不存在时为 `not found`（5 秒限制；<kbd>0.9.28 新增</kbd> `copilot` 为 30 秒，因为它在安装或更新后的首次运行会解包自身）。0.9.28 之前，第一行是 GitHub CLI 的 `gh (Copilot)`。<kbd>0.9.24 新增</kbd> Cursor 在这里没有一行：它不需要 CLI，它的 SDK 列在 `agent SDKs` 下 |
| `agent SDKs` | <kbd>0.9.24 新增</kbd> SDK 文件夹，然后每个 SDK 一行，列出本版本固定的版本及其状态：`ready`；`not installed (installs on first setup or first chat)`；更新后为 `<version> installed; the relay installs <pinned> at its next start or first chat`；`not available on this platform`。`koffi` 只在 Windows 上列出。在运行其 devDependencies 的 git 检出中，第一行显示 `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)`，每个 SDK 显示 `from the checkout (devDependency)`。参见[智能体 SDK](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#agent-sdks) |
| `warning` | 在 WSL 中，Windows 占用了中继的端口时显示 |

<a id="backup"></a>

## `oar backup` <kbd>0.9.20 新增</kbd>

```bash
oar backup [--reason <text>]
```

把中继的数据库复制到备份文件夹，中继运行时也能安全进行。副本命名为 `oar-<version>-<time>-manual.db`，或者用你给出的原因代替 `manual`：`--reason before-cleanup` 或 `--reason=before-cleanup`，只保留小写字母、数字和连字符。它与中继在新版本启动时所做的副本一样计入 `dbBackups.keep`，同样的轮换和跳过规则也适用；参见[备份](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29#backup)。它在 git 检出中也可用，即 `node bin/oar.js backup`。

它从不创建数据库：`No database in <folder> to back up (neither oar.db nor copilot.db).` 同一数据库的另一次备份正在进行时：`Not backing up now: another backup of this database is running (process <pid>); run oar backup again once it is done.`

退出代码 0：写入了副本，或带警告跳过，例如磁盘已满、文件夹中有 `DO_NOT_TOUCH` 文件。退出代码 1：无法做出副本。

<a id="help"></a>

## `oar help` 和 `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` 打印用法说明。`version` 打印已安装的版本，例如 `0.9.20`。两者都以 0 退出。`--version` 和 `-v` 只在没有命令时有效。

<a id="files"></a>

## `oar` 在哪里保存它的文件

`oar` 作用于一个安装：启动它的软件包及其状态文件夹。

| 安装 | 状态文件夹 | 配置文件 | 数据 | 日志 |
|---|---|---|---|---|
| 全局安装，macOS 和 Linux | `~/.oar` | 其中的 `config.json` | `data/` | `logs/` |
| 全局安装，Windows | `%APPDATA%\oar` | 其中的 `config.json` | `data\` | `logs\` |
| git 检出 | 检出目录中的 `server/` | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs`（Windows：`%LOCALAPPDATA%\copilot-remote\logs`）；`npm start` 写入 `server/logs` |

`OAR_STATE_ROOT` 会移动全局安装的状态文件夹。包含 `.git` 的软件包文件夹算作 git 检出。数据文件夹中有数据库，即 <kbd>0.9.20 新增</kbd> `oar.db`，在较旧的安装上为 `copilot.db`，以及锁文件 `relay-server.lock`，以及在某次 `oar setup` 与应用它的重启之间存在的 `relay-previous.json`。日志是 `server.log` 和 `server-err.log`。`oar` 写入的其他位置：`~/.config/systemd/user/oar.service`（Linux 服务）、Windows Startup 文件夹中的 `oar-web-relay.cmd`，以及 `%APPDATA%\oar` 中的 `oar-web-relay-launcher.cmd`、开机任务的 XML、`oar-relay-elevate.ps1`、`oar-web-relay.log` 和 `oar-web-relay-launcher.log`。`oar update` 和 `oar uninstall` 会删除旧版本的 `oar copilot` 写入的 `~/.copilot/extensions/web-relay/extension.mjs`。<kbd>0.9.15 新增</kbd> `oar autostart --replace` 把它的副本作为 `<name>.bak` 保存在状态文件夹中，<kbd>0.9.20 新增</kbd> `oar service --replace` 把它的副本作为 `oar.service.bak` 保存在单元旁边，`oar backup` 写入状态文件夹中的 `backups/`，`oar uninstall` 把 `oar-uninstall.log` 写入日志文件夹（使用 `--purge` 时写入临时文件夹）。

<a id="env"></a>

### 环境变量

| 变量 | 使用者 | 效果 |
|---|---|---|
| `OAR_STATE_ROOT` | 全部 | 全局安装的状态文件夹 |
| `OAR_SDK_DIR` | `sdk`、`doctor` | <kbd>0.9.24 新增</kbd> 使用这个智能体 SDK 文件夹，而不是状态文件夹中的 `sdks`，与中继相同 |
| `OAR_AGENT_SDK_SOURCE` | `sdk`、`doctor` | <kbd>0.9.24 新增</kbd> `store` 让 git 检出使用 SDK 文件夹，并忽略手动安装到其 `node_modules` 中的 SDK 包。<kbd>0.9.42 新增</kbd> 没有这类包时，检出本来就使用 SDK 文件夹 |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` 阻止清单请求；`--to` 仍然可用 |
| `OAR_UPDATE_MANIFEST_URL` | `update` | 清单的另一个 URL |
| `COPILOT_WEB_RELAY_LOG_DIR` | 全部 | 另一个日志文件夹 |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`、`restart`、`setup`、`uninstall`、Windows 自启动 | 这些命令启动中继时，作为数据文件夹交给中继，但由 Linux 服务启动时除外。`setup` 会迁移到其中，`uninstall` 会指出它并在 `--purge` 下将其列为可删除项。`oar` 自己在默认数据文件夹中查找锁文件 |
| `COPILOT_CLOUDFLARED_MODE`、`COPILOT_CLOUDFLARED_TOKEN`、`COPILOT_CLOUDFLARED_BINARY` | `status`、`doctor` | 改变 `status` 的 `Tunnel:` 行和 `doctor` 的 `tunnel` 行，就像它们改变中继的[隧道](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)一样 |
| `COPILOT_CONFIG_HOME` | `update`、`uninstall` | 它们在其中查找旧版本 `oar copilot` 所写包装器的 Copilot 主文件夹，默认为 `~/.copilot` |
| `APPDATA`、`USERPROFILE`、`LOCALAPPDATA`、`XDG_CONFIG_HOME` | 全部 | Windows 和旧版的文件夹位置 |
| `NO_COLOR` | 菜单 | 关闭颜色 |
| `PATH` | `service install` | 服务会得到这个 `PATH`（加上 `~/.local/bin` 和 Node.js 文件夹） |

<a id="finding"></a>

### `oar` 如何找到中继

`oar` 从本安装的 `config.json` 读取端口，并带着一个令牌请求 `http://localhost:<port>/api/status`：<kbd>0.9.27 新增</kbd> 这是它自己的[智能体令牌](#agent-token)，由中继数据文件夹中的一个密钥生成，因为没有任何文件保存中继令牌：

| 应答 | `oar` 将其理解为 |
|---|---|
| 中继的状态 | 中继在运行 |
| 任何其他应答（令牌错误、其他程序），或 2.5 秒内没有回复 | 端口被其他程序占用，或被使用其他令牌的中继占用 |
| 连接被拒绝 | 中继已停止 |

锁文件不能作为证据：它可能比它的中继存在得更久。`oar start` 会等待持有锁但尚未应答的中继，并且只删除旧版本写入的锁。`oar update` 把存活的锁视为正在运行的中继。只要有存活的进程持有锁，`oar uninstall` 就不会继续。在更改了端口或令牌的 `oar setup` 与应用它的重启之间，中继仍在旧的端口和令牌上应答；`oar` 通过 `relay-previous.json` 找到它，并说明它仍以之前的设置运行。

在 Linux 上安装了服务时，`start` 通过 systemd 执行，<kbd>0.9.20 新增</kbd> `stop` 和 `restart` 也通过中继自己的接口发出请求，它会等到没有轮次在运行；只有 `--now`，或者没有响应的中继，才会立即通过 systemd 执行。没有服务时，`start` 启动一个分离的进程，`stop` 和 `restart` 使用中继自己的接口。在 Windows 上，自启动从不参与 `start`；当自启动或开机任务开启时，`status` 显示 `Service: installed`。

<a id="wsl"></a>

### WSL

在 WSL 中，`oar` 会检测发行版（`WSL_DISTRO_NAME` 或 `WSL_INTEROP`，或内核版本），并询问 Windows 哪个程序占用了某个端口。`oar setup` 会拒绝 Windows 占用的端口。`oar setup`、`start`、`status` 和 `doctor` 会打印 `Windows holds port <port> (<program>): a browser on Windows reaches that program, not this relay. Pick another port: oar setup --port N`。在 WSL 默认网络模式下开启局域网访问时，`oar url` 会说明该地址是 WSL 内部地址。

<a id="exit-codes"></a>

## 退出代码

| 代码 | 含义 | 命令 |
|---|---|---|
| 0 | 完成；对于 `stop` 和 `restart`，中继仍然繁忙、之后会自行完成时也是 0 | 全部；`status` 仅在中继运行时 |
| 1 | 命令无法完成你要求的操作：没有配置文件、git 检出、端口被占用、中继没有启动起来或不接受请求、`npm install` 失败、<kbd>0.9.23 新增</kbd> SQLite 绑定没有构建成功、<kbd>0.9.24 新增</kbd> 某个智能体 SDK 没有安装成功、管理员提示被拒绝、有手动创建的自启动条目或单元挡路、`--purge` 未被确认、无法做出备份；也包括意外错误 | `setup`、`start`、`stop`、`restart`、`url`、`update`、`build-native`、`sdk install`、`service`、`autostart`、`uninstall`、`backup` |
| 2 | 用法错误：未知的命令或选项、缺少值、错误的 `--port` 或 `--autostart`、`--lan` 与 `--local` 同时使用、<kbd>0.9.24 新增</kbd> `oar sdk install` 没有指定 SDK、<kbd>0.9.28 新增</kbd> 已移除的 `oar copilot` | 全部 |
| 3 | 中继未运行（已停止、被其他程序占用，或尚未设置） | 仅 `status` |
| 4 | <kbd>0.9.46 新增</kbd> 一个存活的中继进程持有锁但不应答 | 仅 `status` |
| 78 | <kbd>0.9.46 新增</kbd> `CLI_VERSION_MISMATCH`：这个 `oar` 与中继或数据库不匹配（参见[版本检查](#version-check)） | `start`、`restart`、`update`、`backup`、`setup`、`service`、`autostart`、`uninstall`、`build-native`、`sdk` |
| 130 | 在提问中或菜单中按 Ctrl+C | `setup`、`uninstall`、菜单 |

---

<sub>本页是 <a href="https://oar.sh/zh-cn/docs/reference/oar-command/">oar.sh/zh-cn/docs/reference/oar-command/</a> 的副本。在此处所做的更改会被覆盖。</sub>
