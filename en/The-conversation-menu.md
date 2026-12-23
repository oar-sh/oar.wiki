<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The header of a conversation tells you which conversation you are in and how it
is doing. Its icon buttons open what you need often, and the `︙` menu at its
right holds everything else you do to the conversation or to the relay that is
not part of writing a message. This page lists them all, one row per item,
with the labels exactly as the app shows them.

<a id="header"></a>

## The header

From left to right:

| Item | What it shows |
|---|---|
| **☰** | Opens and closes the conversation list. On a phone the list slides in over the conversation and this is the way to open it. While the list is closed, the bars carry the relay's colour (see [the status dot](#dot)); on a larger screen they stay plain. |
| Title | The conversation's title. Before you open one it reads *Select or start a conversation*. Change it with **✍️ Edit conversation title** in the menu. |
| **👁** before the title | Shown while at least one person has the conversation's shared link open. Hover it for the number of watchers. See [Watchers](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#watchers). |
| The icon buttons | <kbd>Added in 0.9.21</kbd> **📍**, **🙈**, **🔍**, **🧠**, **📊**, <kbd>Added in 0.9.42</kbd> **📁**, **☀️** or **🌙** and **⛶**, see [below](#icons). |
| **✕** | <kbd>Added in 0.9.42</kbd> Shown while Projects, the Inbox, Status or Media stands in the transcript's place, before **︙**. It closes the view as Back does, back to the conversation it was opened from. |
| **︙** | The menu, see [below](#menu). Before 0.9.21 it was **⋯**. |

Under the title, lines say more about the conversation. Each is hidden when it
has nothing to show:

| Line | What it shows |
|---|---|
| **via agent · "title"** | Shown when an agent in another conversation on this relay started this one. It opens that conversation while it is still in your list; otherwise it is plain text. See [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#what-you-see). |
| **👁 watching N sessions** | A chip shown while this conversation has subscriptions to other sessions; it reads *watching all sessions* for a subscription to all of them. Click it for the list. See [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions#chip). A conversation that others watch shows **watched**. |
| **⏰ N scheduled** | The conversation's schedules, with the next time. See [Scheduled prompts](https://github.com/oar-sh/oar/wiki/Scheduled-prompts#see). |
| Working folder | The folder the conversation works in, on every provider except Claude Cloud. On a Claude Cloud chat the line names the repository and branch instead, written like `☁ example-org/sample-repo · main`. |
| Session usage | A GitHub Copilot line such as `Session: 0.42 AIC used`, joined with ` · ` to the share of the monthly plan and the premium requests when they are known. Other providers have none. See [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot). |

<kbd>Added in 0.9.42</kbd> These chips are one row. It sits beside the title when there is
room, else on a second row; only the folder shrinks. The header never takes
more than two rows.

<kbd>Added in 0.9.21</kbd> On a phone (a window up to 680 px wide) the header has two
rows. **☰**, the title, the icon buttons and **︙** share the first. The lines
under the title share the second, as one row that scrolls sideways, with short
labels: `↗ title` for the agent that started the conversation, `👁 7` for the
sessions it watches, **watched**, `⏰ 04:15` for the next schedule, and the
folder's own name. Tap the folder for its full path. A header with nothing for
the second row stays one row. A phone held sideways has a header of one line,
see [A phone held sideways](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#phone-landscape).

The model, the reasoning effort and the mode are not in the header. They are
in the composer's settings; see [The composer](https://github.com/oar-sh/oar/wiki/The-composer#settings).

<a id="icons"></a>

### The icon buttons <kbd>Added in 0.9.21</kbd>

Each icon button stays in the header while there is room for it. When the
header gets narrow, the buttons move into the **︙** menu under their full
names, the last ones first, so **⛶** goes before **📍**.

| Button | In the menu | What it does |
|---|---|---|
| **📍** | **📍 Pinned messages** | Pinned messages. Shown only once the conversation has pins, with their count. See [Pinned messages](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#pins). |
| **🙈** | **🙈 Hidden from shared viewers** | <kbd>Added in 0.9.11</kbd> Messages hidden from shared viewers. Shown only while the conversation hides some, with their count. See [The 🙈 list](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#hidden-list). |
| **🔍** | **🔍 Search messages** | Searches the text of messages: <kbd>Added in 0.9.44</kbd> in the open conversation with **This conversation**, or in all of them, archived ones included, with **Whole relay**. Before 0.9.44 it always searched all conversations. See [Search](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#search). |
| **🧠** | **🧠 Context usage** | **Check current context**: opens a [*Context usage*](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) window for this conversation. Without an open conversation the window only tells you to open one. |
| **📊** | **📊 Check Usage** | Opens a [*Plan usage*](https://github.com/oar-sh/oar/wiki/Check-Usage#open) window with one tab and card per provider, starting on the tab of the provider you are working with. |
| **📁** | **📁 Projects** | <kbd>Added in 0.9.42</kbd> Opens [Projects](https://github.com/oar-sh/oar/wiki/Projects#view) in the transcript's place, with a conversation open or none. While Projects shows, the header holds only **📁**, its **✕** and **︙**. Before 0.9.42 it was in the head of the conversation list. |
| **☀️** or **🌙** | **☀️ Day mode** or **🌙 Night mode** | Switches between the light and dark theme. The tooltip and the menu entry name the mode you switch to. It sets the same value as **Theme** in [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#theme). There whenever you are signed in, with or without a conversation open, and the one item of the [shared read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer). |
| **⛶** | **⛶ Fullscreen** | Toggles fullscreen. Shown on a phone only, and not in the installed app. |

<a id="dot"></a>

### The status dot

The relay's [status dot](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#status-dot) sits at the top of the conversation list, next to **+ New
Chat**. Hover it for a sentence that says more than the colour.

| Colour | Meaning |
|---|---|
| Grey | The browser cannot reach the web relay. Tooltip: *Web relay unreachable*. |
| Green | The relay answers. Tooltip: *Web relay reachable*. It adds how many session workers are processing, degraded or waiting on a question, or *CLI offline* when no worker is connected. |
| Amber | The relay answers and is also reachable over a connected [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel). Tooltip: *Web relay reachable via Cloudflare Tunnel*. |

A tunnel that is set up but not connected leaves the dot green and says so in
the tooltip, for example *Web relay reachable; Cloudflare tunnel disconnected*.

<a id="menu"></a>

## The `︙` menu

The menu is in the same order everywhere. Some entries need an open
conversation and are left out, not greyed, when none is open; the others are
there whenever you are signed in, so **⚙️ Settings** is reachable on a fresh
install. The first two lines are information; only **🚮 Empty queue** in the second is a control.
<kbd>Added in 0.9.21</kbd> Under **✍️ Edit conversation title** come the [icon buttons](#icons)
that do not fit in the header, in this order: **📍 Pinned messages**,
**🙈 Hidden from shared viewers**, **🔍 Search messages**, **🧠 Context usage**,
**☀️ Day mode** or **🌙 Night mode**, **📊 Check Usage**, <kbd>Added in 0.9.42</kbd>
**📁 Projects** and **⛶ Fullscreen**.

> [!NOTE]
> **This is not the row menu**
>
> Right-clicking a row in the conversation list opens a different, shorter menu.
> See [The conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#menu).

| Entry | Shown | What it does |
|---|---|---|
| PWA shell version | Always | Names the version of the app shell your browser has loaded, for example `v0.9.19`. |
| Queue, **🚮 Empty queue** | Always | The queue counts as `pending=0, processing=0, parked=0`. **🚮 Empty queue** asks *Drop all queue rows in pending, processing, and parked states?*, then drops every pending, processing and parked message of all conversations. It cannot be undone. See [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue). |
| The cost line `OpenAI images: …` | An [OpenAI Image chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image) is open | <kbd>Added in 0.9.25</kbd> What the chat's pictures cost so far, for example `OpenAI images: USD 0.84 in this chat (4 images)`, and how much of it is estimated. See [What image turns cost](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-costs). |
| **✍️ Edit conversation title** | A conversation is open | Turns the title into a field (up to 120 characters) with **Save** and **Cancel**. The menu button is locked while you edit. See [The title](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#title). |
| The icon buttons' entries | While the header has no room for the button | As the [button](#icons). **☀️ Day mode** or **🌙 Night mode** is the only entry in the [shared read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer). |
| **➡️ Share conversation** | A conversation is open | Creates the public read-only link and copies it. See [Sharing](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#create). |
| **⛔ Stop sharing** | The open conversation has a link | <kbd>Added in 0.9.11</kbd> Ends the link after a confirmation, and deletes its access log. See [Your shared links](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#manage). |
| **🔍 Preview as shared** | A conversation is open | <kbd>Added in 0.9.11</kbd> Shows the conversation as its link would, with replaced paths in green and what still looks like a path in amber. Creates no link. See [Preview as shared](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#preview). |
| **🗄️ Archive conversation** | A conversation is open | Archives the conversation. It asks first when the conversation's worker is still running or a turn is working, and <kbd>Added in 0.9.44</kbd> when it has unanswered asks: keep them, withdraw them, or cancel (see [Cards of archived sessions](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#archived)). An offline conversation without unanswered asks is archived at once. On an archived conversation the entry reads **📂 Unarchive conversation**. See [Archive and unarchive](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive). |
| **🧩 Session group…** | A conversation is open | <kbd>Added in 0.9.11</kbd> Opens the group picker for the conversation: add it to a group, make a new one, move it or take it out. See [Session groups](https://github.com/oar-sh/oar/wiki/Session-groups#menu). |
| **🤖 Telegram bots…** | A conversation is open and the relay has a bot | <kbd>Added in 0.9.42</kbd> Links the open session to a [Telegram bot](https://github.com/oar-sh/oar/wiki/Telegram-bots#sessions), makes it the bot's default or unlinks it. |
| **📜 Worker log** | A conversation is open | <kbd>Added in 0.9.30</kbd> Shows what the conversation's worker process wrote to its log, live, with credentials scrubbed. See [below](#worker-log). |
| **🤗 Select Models** | Always | Chooses which discovered models appear in the pickers. Saved for the whole relay. See [Select Models](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models). |
| **🗂️ Change CWD** | A conversation is open, and it is not a Claude Cloud chat | Sets the folder for the next launch, or relaunches the agent in a new folder. See [Changing it later](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#change-cwd). |
| **🌿 Git changes** | A conversation is open | Opens a window with the branch and the changed files of the git repository in the conversation's working folder, a diff for each file and a **⬇ Pull** button. See [Git changes](https://github.com/oar-sh/oar/wiki/Git-changes). |
| **☁️ Open on claude.ai** | A Claude Cloud chat whose cloud session exists | Opens the session on claude.ai. See [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#working). |
| **🖼️ Media** | Always | <kbd>Added in 0.9.25</kbd> Shows the pictures, videos and files of every conversation on the relay, in place of the conversation; choose it again to go back. See [The media gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery). |
| **⚙️ Settings** | Always | Opens the settings dialog, with or without a conversation. See [Settings](https://github.com/oar-sh/oar/wiki/Settings#opening). |
| **ℹ️ About OAR · *version*** | Always, but not in the shared view | <kbd>Added in 0.9.11</kbd> Opens what this relay is and has done. See [About OAR](#about). |
| **🌄 Restart web relay** | Always | Queues a relay restart. While one is queued the label reads **🌄 Restart pending…**. See [below](#restart). |
| **💤 Suspend host** | Unless switched off in Settings | Puts the relay's machine to sleep once the agents are done. While one is queued the label reads **💤 Suspend pending…**. See [below](#suspend). |
| **☠️ Kill session** | A conversation is open; greyed out while it has no worker session | Stops the conversation's worker. See [below](#kill). |

Two actions that older versions had, **🗜️ Compact** and **🔄️ Refresh history**,
are no longer in the menu. Compacting is the `/compact` command in the composer;
see [Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation).

In the shared view only Day or Night is left, as a header button or as the
menu's one entry, and the menu button stays usable even when the shared conversation could not be loaded.

<a id="about"></a>

## About OAR <kbd>Added in 0.9.11</kbd>

**ℹ️ About OAR** names the relay's version in the menu, for example
`ℹ️ About OAR · 0.9.20`, and opens a window with what this relay is and has
done:

- the version, the commit (for a git checkout) and when the relay started;
- each provider that is switched on, with its CLI and SDK version and whether
  it is online. DeepSeek is not in this list, even when it is switched on;
- conversations, turns and messages since the first conversation, turns per
  provider, and the usage the providers report: Copilot premium requests,
  Cursor and Grok tokens and cost, Claude Cloud cost. DeepSeek turns are
  counted, but their spend is on the DeepSeek [usage card](https://github.com/oar-sh/oar/wiki/DeepSeek#usage-card), not here;
- <kbd>Added in 0.9.20</kbd> each provider's tokens of all time, Claude, Claude API and
  DeepSeek included, on a **Tokens (all time)** row: the total, then fresh
  input, output, cache writes and cache reads apart, with `—` where no turn
  reported one. Copilot turns on your own key have a row of their own, such as
  **Tokens (all time), own OpenAI key**. On Claude API and DeepSeek the row
  says until when the days copied from before the upgrade hold cache writes
  inside input. [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens) shows the same
  tokens by day and model;
- <kbd>Added in 0.9.20</kbd> the database file the relay runs on, with its path and size,
  and a **Backups** row: the last backup with its time and size, or why there
  was none, how many are kept of how many, and the folder;
- uptime and the workers that run. <kbd>Added in 0.9.21</kbd> Under the version it says
  whether they all run this relay's build, for example *Workers: 14, all on
  this build* or *Workers: 14, 3 on an older build*; see
  [Workers after an update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle).

With [**Check for updates automatically**](https://github.com/oar-sh/oar/wiki/Updating-OAR#check) on, it names the latest
version; with the check off it says where to turn it on. It sends nothing to
oar.sh itself. Viewers of a shared link do not get the entry.

The window reads `GET /api/about`, which needs a sign-in. The relay
counts a large database in small steps and keeps the totals for a minute, so
reopening the window at once shows the same numbers.

<a id="tmux"></a>

## The tmux console

Before 0.9.28 the menu had **🖥️ Inspect tmux console**, a read-only view of
the conversation's worker drawn with xterm.js. It was removed in 0.9.28.
<kbd>Added in 0.9.30</kbd> **📜 Worker log** shows the worker's output in the page; see
[below](#worker-log). The file itself is the worker's
`worker-<session>.log`; see [Logs](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs).
Session workers still run under tmux where it is installed.

<a id="worker-log"></a>

## Worker log <kbd>Added in 0.9.30</kbd>

**📜 Worker log** shows what the conversation's worker process wrote to its
log: its debug lines, its errors and the provider's output. It is there for
any chat with a worker, Claude Cloud included.

- **Where it opens.** Like a background task's
  [console](https://github.com/oar-sh/oar/wiki/Background-tasks#console): above the composer
  on a wide screen, full screen on a phone. **×**, Escape, a click outside,
  Back or opening another conversation closes it.
- **What it shows.** The last 2,000 lines, and new lines live while it is
  open; **Jump to end ↓** brings you back after you scrolled up. **Load
  earlier** pages back, up to 5 MB.
- **The header** names the provider, the session, the file's size and last
  write, its path on the relay host, and the earlier file (`.1`) a relaunch
  moved the previous log into.
- **Credentials are scrubbed** on the relay before anything reaches the page;
  the file on the host is not changed. The scrubber knows the shapes of keys,
  tokens, headers, cookies and `key=value` pairs, so a secret of an unusual
  shape can still show. There is no download.
- **Who can read it.** You, in the relay's page, and the conversation's own
  agent, with [`read_worker_log`](https://github.com/oar-sh/oar/wiki/relay_tool#read-worker-log).
  No other session and no paired relay.

A chat whose worker has not written anything yet says *No worker log yet* and
names the log folder.

<a id="restart"></a>

## Restart web relay

**🌄 Restart web relay** asks first, then queues a restart of the relay. The
restart waits until no turn is running, so it never interrupts one; a banner on
every device shows the wait. The relay comes back within moments and the open
page reconnects. How long it waits, what survives and what is lost is on
[Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart).

<kbd>Added in 0.9.13</kbd> The window lists first which sessions' turns the restart would
wait for, how many messages it would hold and which background tasks keep
running. **🌄 Restart when idle** queues the restart; **Restart now** does not
wait. The banner names the sessions as links, shows how long it has waited and
has **Restart now** and **Cancel restart**. After [**Ask after a queued relay
restart has waited**](https://github.com/oar-sh/oar/wiki/Settings#relays) (30 minutes by
default) it asks whether to restart now, keep waiting or cancel. Choosing the
menu entry while a restart is queued shows the same choices.

Any signed-in browser can queue the restart: it needs a sign-in and
nothing else. <kbd>Added in 0.9.11</kbd> Before 0.9.11 the relay refused it over the local
network and from a proxy on another machine, yet the page reported success.
When the relay refuses the request now, the page shows the relay's reason, and
a request that got no answer says so. From a terminal on the relay's machine,
`oar restart` does the same.

<a id="suspend"></a>

## Suspend host

**💤 Suspend host** (see also [Suspend host](https://github.com/oar-sh/oar/wiki/Suspending-the-host)) opens a window titled *Suspend host* that lists what is
still running (turns, background agents, open CI runs). With nothing running it
asks *Put this PC to sleep?* and the machine sleeps 30 seconds after you
confirm, with a countdown banner on every device that has a **Cancel** button.
With agents still active it offers **💤 Suspend when idle**: the machine sleeps
once they have finished and everything has been quiet for 2 minutes. Reopen the
entry (now **💤 Suspend pending…**) or use the banner to cancel.

It works only when the relay runs on Windows. On another system the window says
*Host suspend is only available when the relay runs on Windows.* The entry is
shown by default on every system. **Show Suspend host action** in
**Settings → Appearance** shows or hides it in your browser; see
[Settings](https://github.com/oar-sh/oar/wiki/Settings#appearance).

<a id="kill"></a>

## Kill session

**☠️ Kill session** asks for confirmation, then stops the conversation's worker
and the processes it started. A turn that was running ends and needs a retry
or a new message; the conversation, its history and queued messages stay, and
the next message starts a fresh worker that resumes the provider's session.
Use it when a conversation is stuck, when **Stop** does not work, or when the
agent should start again to pick up new tools or settings. The entry is greyed
out while the conversation has no worker session. Details are on
[Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#kill).

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/menu/">oar.sh/docs/conversation/menu/</a>. Changes made here are overwritten.</sub>
