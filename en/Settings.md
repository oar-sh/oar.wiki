<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Settings** is the dialog where you turn providers on, set the limits a relay
works under, pair relays and choose how a device notifies you. This page is the
lookup table: one row per control. How a feature works is explained on the page
each row links to.

<a id="opening"></a>

## Opening it

Open the `︙` menu in the chat header and choose **⚙️ Settings**. You do not
need an open conversation. On a fresh install the empty screen has an **Open
Settings** button, and **New Chat** shows **Open Settings → Providers** while no
provider is ready, so you can turn a provider on before the first chat.

The dialog has eleven tabs, in this order: **General**, **Appearance**
<kbd>Added in 0.9.26</kbd>, **Providers**, **Tools** <kbd>Added in 0.9.46</kbd>, **Relays**, **Security** <kbd>Added in 0.9.27</kbd>,
**Browser link** <kbd>Added in 0.9.39</kbd>, **Previews**, **Sharing** <kbd>Added in 0.9.11</kbd>,
**Notifications** and **Bots** <kbd>Added in 0.9.42</kbd>. <kbd>Added in 0.9.42</kbd> The tab strips
scroll sideways, with a fade at the edge, at every window width, so in a
narrow window or at a larger text size the last tab is no longer cut off.
Before 0.9.28
there was a ninth, [**Features**](#features). It reopens on the
tab you used last, and **Providers** on the sub-tab you used last. Both are
remembered by the browser. The read-only view of a shared conversation has no
Settings.

<kbd>Added in 0.9.26</kbd> How the web UI looks has a tab of its own,
[Appearance](#appearance), and the relay's name and its two restart settings
are at the top of [Relays](#relays). Before 0.9.26 all of them were on
**General**. Every setting kept its value and its default.

<a id="stored"></a>

## Where a setting is kept

| Stored | Meaning |
|---|---|
| **Relay** | Saved in the relay's database. It applies to every browser that connects to this relay. |
| **This browser** | Saved in the browser you are using. Another browser or device keeps its own value. |
| **Relay, per device** | Saved on the relay, but separately for each device that subscribed to notifications. |

Only eight controls are kept in the browser: **Theme**, **Text scaling**,
<kbd>Added in 0.9.22</kbd> **Expand thoughts while an agent works**, **Tool lines shown
while an agent works**, **Stream view: thoughts, tool calls and the reply in
order**, **Show Suspend host action**, **Jump to the end when I send a
message** and **Messages kept per conversation for switching back**. The first
six make up the [Appearance](#appearance) tab, the last two are on
**General**. Everything else is a relay setting.

<a id="saving"></a>

## How a change is saved

- Switches, sliders, selects and options on **General**, **Appearance**,
  **Relays**, **Sharing** and **Notifications** save the moment
  you change them. A short notice or a line under the control confirms it.
- Text fields save when you leave the field: **Default CWD for new sessions**
  on **General**, **Relay name** and **Public address** on **Relays**.
- On the **Providers** sub-tabs, text fields and selects need the sub-tab's own
  **Save …** button. The enable switches there save at once.

<a id="general"></a>

## General

<kbd>Added in 0.9.22</kbd> The tab is in headed sections: **Reading**, **Turns and
tasks**, <kbd>Added in 0.9.24</kbd> **Models**, <kbd>Added in 0.9.26</kbd> **This computer** and
**Updates**. Most rows say where they are kept: the help line of a relay
setting ends with "A setting of this relay.", that of a browser setting with
"Saved in this browser."

<kbd>Added in 0.9.26</kbd> The section **Appearance** became a tab of its own,
[Appearance](#appearance). **Relay name**, **After a relay restart, tell
interrupted sessions to carry on** and **Ask after a queued relay restart has
waited** moved to [Relays](#relays), and what stayed of the section **This
relay** is headed **This computer**.

<a id="general-reading"></a>

### Reading

| Control | Kind, stored | Default | Range or options | What it does |
|---|---|---|---|---|
| **Jump to the end when I send a message** | Switch, this browser | On | | <kbd>Added in 0.9.11</kbd> Sending a message takes you to the end of the conversation. Off, you stay where you are reading. The transcript never moves by itself while you read further up; see [Scrolling](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#scrolling). |
| **Messages kept per conversation for switching back** | Slider, this browser | 200 messages | 100 to 1,000 in steps of 100, then *No limit* | <kbd>Added in 0.9.12</kbd> How many loaded messages each of the last eight conversations keeps around the place you were reading, so that [switching back](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#position) returns there with the older messages you had loaded. *No limit* keeps them all, at the cost of the page's memory. |

<a id="general-turns"></a>

### Turns and tasks

| Control | Kind, stored | Default | Range or options | What it does |
|---|---|---|---|---|
| **Max turn duration** | Slider, relay | 60 min | 0 to 600 min, steps of 5; 0 shows *No limit* | The longest one turn may run before the relay puts it back in the queue. See [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck). |
| **Background task timeout** | Slider, relay | 4 h | 0 to 600 min, steps of 5; 0 shows *No limit* | How long [background work](https://github.com/oar-sh/oar/wiki/Background-tasks#timeout) alone may keep a session alive after its reply. Then the tasks are stopped. See [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck). |
| **Mark a background task as quiet after** | Slider, relay | 10 min | 1 to 120 min, steps of 1 | <kbd>Added in 0.9.12</kbd> A running shell command or monitor that has written nothing for this long gets an amber `no output for N min` on its row and in its console. See [Quiet tasks](https://github.com/oar-sh/oar/wiki/Background-tasks#quiet). |
| **Stop idle session workers after** | Slider, relay | Never | 1 to 24 h, steps of 1 h; one step past 24 h is *Never* | <kbd>Added in 0.9.48</kbd> Stops the worker of a session that has been idle this long, to free memory; the session stays and wakes on its next message. Sessions with **Keep awake** in their 🧠 settings, and sessions that watch others or get relay schedules, are never stopped. See [Stopping idle workers](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#idle-stop). |
| **Keep sub-agent tool output** | Select, relay | 90 days | 7 days, 14 days, 30 days, 90 days, Always | After this many days the relay removes the tool inputs and results from finished [sub-agents'](https://github.com/oar-sh/oar/wiki/Sub-agents#retention) records, once a day. Thoughts, replies, notes and the one-line summary of each call stay. |

<a id="general-models"></a>

### Models <kbd>Added in 0.9.24</kbd>

| Control | Kind, stored | Default | Range or options | What it does |
|---|---|---|---|---|
| **Check for new models** | Switch, relay | On | | The relay asks each switched-on provider for its model list by itself. See [Checking for new models](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#model-refresh). |
| **How often** | Select, relay | Every 24 h | Every 6 h, Every 12 h, Every 24 h, Every 3 days, Every 7 days | How long a provider's list may stay unchanged before the relay asks again. Disabled while the switch is off. |
| **Check …** | One checkbox per switched-on provider, relay | On | | Leaves a provider out of the check when unticked. Beside each: `Last checked …`, such as `Last checked 3 h ago`, `Last check failed …: <error>`, `Not checked yet`, or `Not set up` for a provider without its key or CLI, which is not checked until it has them. |

Whether a new model starts on is set per provider in
[**Select Models**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#new-models).

<a id="general-projects"></a>

### Projects <kbd>Added in 0.9.46</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="OAR Settings on the General tab at Projects: New milestones set to Top, New slices set to Bottom, and the help text under them on where a new milestone or slice goes"></picture></a>

| Control | Kind, stored | Default | Range or options | What it does |
|---|---|---|---|---|
| **New milestones** | Select, relay | Bottom | Bottom, Top | Where a milestone goes in the project's list when it is added without a place: from a project's page, by an agent or by a pipeline. |
| **New slices** | Select, relay | Bottom | Bottom, Top | The same for a new slice in its milestone. |

A place an agent names (`after`) always wins; a slice moved to another
milestone still goes last, and an import keeps the order it read. The
current milestone and the next slice an agent is given follow the list, so
with Top a new milestone becomes the current one. For a project kept on
another relay, that relay's setting counts. See
[Changing a project on its page](https://github.com/oar-sh/oar/wiki/Projects#edit).

<a id="general-computer"></a>

### This computer

| Control | Kind, stored | Default | Range or options | What it does |
|---|---|---|---|---|
| **Default CWD for new sessions** | Text, relay | empty (the relay's workspace root) | a folder path on the relay's machine | The working directory new sessions start in when you pick none. See [Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation). |
| **Autostart (Windows)** | Three options, relay | Off | Off; At sign-in — visible terminal after you log on; At system startup — headless, no logon needed | Starts the relay by itself. Shown only when the relay runs on Windows (a radio group; it is hidden on other systems). Switching to or from *At system startup* asks for one admin confirmation on the PC itself; a declined one changes nothing. <kbd>Added in 0.9.15</kbd> The same rules as [`oar autostart`](https://github.com/oar-sh/oar/wiki/The-oar-command#autostart): an entry OAR did not make (a boot task or launcher edited by hand, a task someone else made, a hand-made Startup entry) is never deleted or replaced, and a switch it stands in is refused with the reason; `oar autostart <mode> --replace` replaces it, keeping a copy. See [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows). |
| **Windows helper (koffi)** | Status row | | | <kbd>Added in 0.9.24</kbd> Windows only: the state of koffi, which the relay's [lock check](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock) downloads on demand, with **Retry** after a failed install. See [Agent SDK rows](#agent-sdk-rows). |

<a id="general-updates"></a>

### Updates

| Control | Kind, stored | Default | Range or options | What it does |
|---|---|---|---|---|
| **Check for updates automatically** | Switch, relay | Off | | When on, the relay [asks oar.sh](https://github.com/oar-sh/oar/wiki/Updating-OAR#check) for the latest version about twice a day. With it off, OAR sends nothing. Locked when `OAR_NO_UPDATE_CHECK` is set in the relay's environment. |
| **Check for updates** | Button | | | Checks now, whatever the switch says. The line next to it shows when the last check ran. Disabled when `OAR_NO_UPDATE_CHECK` is set. |
| **Update** | Button | | | Appears when a newer version is found, with a **release notes** link. Installs it with npm and restarts the relay once no turn is running ([Updating OAR](https://github.com/oar-sh/oar/wiki/Updating-OAR#web)). Shown only for a global npm install; a git checkout shows a hint to pull and restart instead. |
| **Dismiss** | Button | | | Hides the found version until a newer one appears. Not offered for a critical update. |
| **Cancel update** | Button | | | Appears while an update installs. Stops it. An **Update log** folds out below. |

After an update, a line says `Updated to <version>.` or that the update did not
apply; **Dismiss** clears it. The terminal twin of the update buttons is
[`oar update`](https://github.com/oar-sh/oar/wiki/The-oar-command#update).

The auto-compact window is not here. It belongs to each conversation; see
[Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#window).

<a id="appearance"></a>

## Appearance <kbd>Added in 0.9.26</kbd>

How the web UI looks on this device, and how a running turn is shown. The tab
opens with the line *These settings are kept in this browser; other devices
keep their own.*

<a href="https://oar.sh/assets/shots/settings-appearance.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.light.png?v=0.9.46" alt="OAR Settings on the Appearance tab: Theme set to Dark, Text scaling at 100%, Expand thoughts while an agent works on, Tool lines shown while an agent works at 50 lines, Stream view off and Show Suspend host action on"></picture></a>

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Theme** | Select | Dark | Dark, Light | Colors of the web UI ([Appearance](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#theme)). Also sets the installed app's icon and toolbar color. |
| **Text scaling** | Select | 100% | 50% to 150% in 10% steps | <kbd>Added in 0.9.21</kbd> [Zooms the whole interface](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#text-size): text, buttons, spacing, menus and dialogs. Ctrl (or Cmd) with the mouse wheel, or a two-finger pinch, change it too, in the same 50% to 150% range; then the select shows the in-between value. |
| **Expand thoughts while an agent works** | Switch | On | | <kbd>Added in 0.9.22</kbd> Opens thoughts in the live turn, in sub-agent bubbles and in the sub-agent viewer. Off, they start folded. A thought you fold or open by hand stays that way. The **🧠** dialog has the same choice as **💭 Thoughts**. See [Thoughts while the agent works](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#thoughts). |
| **Tool lines shown while an agent works** | Slider | 50 lines | 10 to 500 lines in steps of 10, then *No limit* | <kbd>Added in 0.9.22</kbd> Per agent: the main agent and each sub-agent keep this many of their newest tool lines in the live bubble. The relay keeps up to 500 per agent. See [Tool lines](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#tool-lines). |
| **Stream view: thoughts, tool calls and the reply in order** | Switch | Off | | <kbd>Added in 0.9.22</kbd> Shows a turn's thoughts and tool calls as one list in the order they happened, with the reply last. Turns recorded before 0.9.22 keep the grouped layout. The **🧠** dialog has the same choice as **🧵 Stream view**. See [Stream view](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stream-view). |
| **Show Suspend host action** | Switch | On | | Shows or hides **💤 Suspend host** ([Suspending the host](https://github.com/oar-sh/oar/wiki/Suspending-the-host#entry)) in the `︙` menu. The entry is shown by default whatever the relay runs on, and nothing hides it for you: the action works only when the relay runs on Windows, and on another system its window says "Host suspend is only available when the relay runs on Windows." with only a **Close** button. Switch this off on such a relay. |

<a id="providers"></a>

## Providers

One sub-tab per provider, in this order: **Copilot**, **OpenAI**, **Claude**,
**Claude API** <kbd>Added in 0.9.18</kbd>, **Claude Cloud**, **Grok**, **Cursor**, **DeepSeek** <kbd>Added in 0.9.17</kbd>. Each provider's page explains its
controls in depth. [Providers](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#switching-on) shows how
to switch them on.

All controls on these sub-tabs are stored on the relay.

<a id="agent-sdk-rows"></a>

### Agent SDK rows <kbd>Added in 0.9.24</kbd>

The **Claude**, **Claude API** and **DeepSeek** sub-tabs have a **Claude Agent
SDK** row, the **Cursor** sub-tab a **Cursor SDK** row. They show the SDK the
relay downloads for the provider; see
[Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks). The three Claude rows
show one and the same SDK.

| State | Button | Note |
|---|---|---|
| **Not installed** | **Install** | The relay also installs it when you set the provider up, or at its first chat |
| **Installing…** | **Cancel** | **Installing by another OAR process (pid …)…** when another relay or `oar sdk install` on the same SDK folder installs it |
| **Installed** | **Reinstall** | |
| **Install failed** | **Retry** | The error, and `Next automatic retry at <time>.` after a network failure |
| **Not available on this platform** | none | No vendor build for the relay host; never retried |

After the state, the line names the version this release pins and the one
installed, for example `Installed · pinned 1.3.1 · installed 1.3.1`. An
**Install log** folds out below with npm's output. <kbd>Added in 0.9.27</kbd> A
**Reinstall** that fails says so under the row, `Reinstall failed: <reason>.
<folder> stays in use.`, keeps the row at **Installed** and opens the install
log. The **Windows helper (koffi)** row
under **General** works the same, but has no **Reinstall**.

<a id="copilot"></a>

### Copilot

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Enable GitHub Copilot** <kbd>Added in 0.9.30</kbd> | Switch | On; a new relay: on when the Copilot CLI is installed and has run once at its first start | | Offers Copilot in **New Chat**, the model lists and **Check Usage**. Off, Copilot chats keep their history but take no message. See [Switching Copilot on and off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch). |
| **GitHub Copilot CLI** | Status row with buttons | | **Install**, **Update**, **Cancel**, **Dismiss** | Shows whether the CLI is [found](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#finding), its version and where it is. <kbd>Added in 0.9.28</kbd> **Install** when it is missing, **Update** when it is there, each after a confirmation that names the command; the output folds out as **Install log**. See [Installing and updating the CLI from Settings](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install). |

Before 0.9.28 the sub-tab also had **Copilot engine** and **Save Copilot
settings**; Copilot now runs on one worker only. See [GitHub
Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#removed).

<a id="openai"></a>

### OpenAI

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI* <kbd>Added in 0.9.30</kbd> | Status row with **Install** | | shown while the Copilot CLI is missing | OpenAI chats run in the Copilot CLI's worker, so they need the CLI, but no Copilot login and not Copilot's switch. **Install** works as on the [Copilot sub-tab](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install). |
| **OpenAI API key** | Password field | empty | | Your key. Leave it empty to keep the saved key. |
| **Enable OpenAI API key for New Chat model selection** | Switch | on after the first save | unavailable until a key is saved | Offers OpenAI and [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image) in [**New Chat**](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider). |
| **Base URL** | Text | `https://api.openai.com/v1` | optional | [Another](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#base-url) OpenAI-compatible endpoint. |
| **Save OpenAI settings** | Button | | | Saves the fields and reads the endpoint's model list. |
| Key status <kbd>Added in 0.9.46</kbd> | Status line | | | Whether the key works: *saved, not tested yet* until a call is made with it, then the result of the last real call (the model list, an image turn or a pipeline's audio step), with OpenAI's error when it failed, never any part of the key. A new key or base URL is untested again. |
| **Remove saved key** | Button | | | After a confirmation, deletes the key and switches OpenAI off. Refused while an OpenAI conversation has a message. <kbd>Added in 0.9.24</kbd> Which models were on is kept for a key added later. |
| **Daily image cap (USD)** <kbd>Added in 0.9.25</kbd> | Number | 5 | 0, or <kbd>Added in 0.9.46</kbd> 0.01 to 10,000, at most two decimals; 0 is no cap | What image turns may cost this relay per day, relay time, estimates included. Once today's spend reaches it, new image turns are refused. See [The daily cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap). |
| **Save cap** <kbd>Added in 0.9.25</kbd> | Button | | | Saves the cap: `Daily image cap saved: USD 5.00.`, or `Daily image cap off: image turns are not stopped by spend.` for 0. |
| Today's spend <kbd>Added in 0.9.25</kbd> | Status line | | | Today against the cap and this month, for example `Today USD 1.20 of 5.00 · this month USD 7.80`; amber from 80 %, red at the cap. |
| **Allow past the cap for today** <kbd>Added in 0.9.25</kbd> | Button | | shown while there is a cap and today is not allowed; **Allow for today** once it is reached | Lets image turns run past the cap until midnight, relay time. |
| **Stop allowing** <kbd>Added in 0.9.25</kbd> | Button | | shown alone while today is allowed | Image turns stop at the cap again. While today is allowed, the spend line stays amber, also past the cap. |
| **Daily audio cap (USD)** <kbd>Added in 0.9.46</kbd> | Number with **Save cap** | 2 | 0, or 0.01 to 10,000, at most two decimals; 0 is no cap | What the pipelines' [audio steps](https://github.com/oar-sh/oar/wiki/Pipelines#audio) may cost this relay per day, relay time, estimates included. Past it, audio steps fail until midnight or until you allow more for today. It has its own *Today USD x of y* line and **Allow past the cap for today**, as the image cap does. |
| **Image presets** <kbd>Added in 0.9.25</kbd> | List | the five built-ins | your own: at most 30 | The [presets](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-presets) image chats and agents can name. Your own ones have **Delete**; you save them from an image chat's ⚙ settings with **Save as preset…**. |

Before 0.9.43 the sub-tab also had **OpenAI model ID**, the default model.
<kbd>Added in 0.9.43</kbd> No provider has a default model: a chat starts on the
[model](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#sources) it names.

See [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#setup).

<a id="claude"></a>

### Claude

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Claude Code CLI** | Status row | | | Shows the CLI's state. Buttons **Install**, **Update**, **Switch to native installer**, **Cancel** and **Dismiss** appear as the state needs; an **Install log** folds out. |
| **Claude Agent SDK** | Status row | | | <kbd>Added in 0.9.24</kbd> The SDK Claude chats run on. See [Agent SDK rows](#agent-sdk-rows). |
| **Relogin** | Button | | | Starts a [login](https://github.com/oar-sh/oar/wiki/Claude#relogin) to a Claude account from the browser: open the login page, paste the code into the field **Paste the code from claude.ai**, **Submit code**. **Copy link** and **Cancel** are in the same area. |
| **Logout** | Button | | | After a confirmation, [logs](https://github.com/oar-sh/oar/wiki/Claude#logout) the relay host out of Claude. |
| **Enable Claude for New Chat model selection** | Switch | Off | | Offers Claude in **New Chat**. Applies at once. |
| **Commit attribution** | Select | OAR | OAR — Co-authored-by: Open Agent Relay (model); Vanilla — Claude Code's own attribution; Off — no attribution | What [commits and pull requests](https://github.com/oar-sh/oar/wiki/Claude#attribution) made by Claude say about their author. |
| **Claude background command limit** <kbd>Added in 0.9.12</kbd> | Slider | 2 h | 30 min to 8 h, in 30-minute steps | How long a command Claude runs in the background may take before Claude Code stops it, when Claude gives it no timeout of its own. <kbd>Added in 0.9.17</kbd> It applies to DeepSeek chats too, which run Claude Code as well, and <kbd>Added in 0.9.18</kbd> to Claude API chats. See [Background command limit](https://github.com/oar-sh/oar/wiki/Claude#background-limit). |
| **Save Claude settings** | Button | | | Saves the attribution and the background command limit. |

Before 0.9.43 the sub-tab also had **Claude model ID**.

See [Claude](https://github.com/oar-sh/oar/wiki/Claude#setup) and its
[CLI row](https://github.com/oar-sh/oar/wiki/Claude#cli).

<a id="claude-api"></a>

### Claude API <kbd>Added in 0.9.18</kbd>

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Claude Agent SDK** | Status row | | | <kbd>Added in 0.9.24</kbd> The SDK Claude API chats run on, the same as on the **Claude** sub-tab. See [Agent SDK rows](#agent-sdk-rows). |
| **Enable Claude API for New Chat and the billing switch** | Switch | on after the first save | unavailable until a key is saved | Offers Claude API in [**New Chat**](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider) and the [billing toggle](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) in Claude chats. Applies at once. |
| The key field under **Claude API** (*Claude Console API key…*) | Password field | empty | | Your key. Stored on the relay and never sent to browsers. Once a key is saved the field reads *Saved API key (enter to replace)*; leave it empty to keep the saved key. |
| **Monthly cap in US dollars (optional)** | Number | empty (*No cap*) | 0.01 to 1,000,000 | Refuses new turns on the key once this month's estimated spend reaches it. See [Monthly cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap). |
| **Save Claude API settings** | Button | | | Saves the fields. A new key reads the models the key may use. |
| **Refresh models** | Button | | | Asks Anthropic again which models the key may use. |
| **Remove saved key** | Button | | | After a confirmation, deletes the key and switches Claude API off. Refused while a Claude API conversation has a message or a queued one. <kbd>Added in 0.9.24</kbd> Which models were on is kept for a key added later. |
| **Claude tab** | Button | | | Opens the **Claude** sub-tab. Commit attribution, the background command limit, the effort levels and the compaction window are shared with Claude and set there. |

Before 0.9.43 the sub-tab also had **Default model**.

See [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#api-key).

<a id="claude-cloud"></a>

### Claude Cloud

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat** | Switch | Off | refused while the host has no Claude login | Offers Claude Cloud in **New Chat** and turns on the live account figures in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#claude-cloud). |
| **Claude login** | Button | | | Jumps to the **Claude** sub-tab, where the login is changed. Shown, with the account line, once the settings loaded. |
| **Cloud environment** | Select | the account's first active environment, stored when you switch Claude Cloud on | the account's environments, shown as name and id | The environment new cloud sessions [run in](https://github.com/oar-sh/oar/wiki/Claude-Cloud#start). |
| **Save Claude Cloud settings** | Button | | | Saves the environment. |
| **Open claude.ai/code** | Link | | | Opens claude.ai/code in a new tab. |

Before 0.9.43 the sub-tab also had **Default model**.

See [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#setup).

<a id="grok"></a>

### Grok

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Grok CLI** | Status row | | | Shows the CLI's state, with **Install**, **Update**, **Switch to native installer**, **Cancel** and **Dismiss** as the state needs. |
| **Sign in** | Button | | | Starts a [device-code sign-in](https://github.com/oar-sh/oar/wiki/Grok#login) on the relay host. The area shows a link, **Copy link**, the code to confirm and **Cancel**. |
| **Sign out** | Button | | | After a confirmation, [signs](https://github.com/oar-sh/oar/wiki/Grok#logout) the relay host out of Grok. |
| **xAI API key** | Password field | empty | 8 to 512 printable ASCII characters, no spaces | <kbd>Added in 0.9.41</kbd> An [xAI API key](https://github.com/oar-sh/oar/wiki/Grok#api-key) for Grok chats, used before `XAI_API_KEY` and the `grok login`. **Save key** saves it; **Remove saved key** (shown once a key is saved) asks first. The key stays on the relay and is never shown back; the line under the field says whether one is saved and which credential is in use. Saving another key or removing it restarts the running Grok chats with their next message. |
| **Enable Grok for New Chat model selection** | Switch | Off | | Offers Grok in **New Chat**. Applies at once. |
| **Monthly allowance (USD)** | Number | empty | 0 or more, cents | Your monthly budget, for the estimated remaining meter in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#grok). |
| **Billing resets on day of month** | Number | 1 | 1 to 31 | The day the billing cycle starts. |
| **Save allowances** | Button | | | Saves both fields. |
| **Reset tracked spend** | Button | | | After a confirmation, clears the spend counted for the cycle. Use it after a change of plan or account. |

Before 0.9.43 the sub-tab also had **Grok model ID** and **Save Grok
settings**.

See [Grok](https://github.com/oar-sh/oar/wiki/Grok#setup) and its
[allowance](https://github.com/oar-sh/oar/wiki/Grok#allowance).

<a id="cursor"></a>

### Cursor

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Cursor SDK** | Status row | | | <kbd>Added in 0.9.24</kbd> The SDK Cursor chats run on. See [Agent SDK rows](#agent-sdk-rows). |
| **Cursor API key** | Password field | empty | | Your key. Stored on the relay and never sent to browsers. Leave it empty to keep the saved key. |
| **Enable Cursor for New Chat model selection** | Switch | on after the first save | unavailable until a key is saved | Offers Cursor in **New Chat**. |
| **Save Cursor settings** | Button | | | Saves the key and reads the models the key can use. |
| **Remove saved key** | Button | | | After a confirmation, deletes the key and switches Cursor off. Refused while a Cursor conversation has a message. <kbd>Added in 0.9.24</kbd> Which models were on is kept for a key added later. |
| **Cursor Models pool (USD)** | Number | empty | 0 or more, cents | Monthly allowance of the Cursor Models pool. |
| **Other Models pool (USD)** | Number | empty | 0 or more, cents | Monthly allowance of the Other Models pool. |
| **Billing resets on day of month** | Number | 1 | 1 to 31 | The day the billing cycle starts. |
| **Save allowances** | Button | | | Saves the three fields. |
| **Reset tracked spend** | Button | | | After a confirmation, re-baselines the tracking. Use it after a change of plan or account. |
| **Dashboard session token (live plan bars)** | Password field | empty, or found on the host | | The `WorkosCursorSessionToken` cookie value. Unlocks the live *Included in plan* bars in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#cursor). |
| **Save token** / **Remove** | Buttons | | | Save the token, or delete it after a confirmation. |

Before 0.9.43 the sub-tab also had **Cursor model ID**.

See [Cursor](https://github.com/oar-sh/oar/wiki/Cursor#setup) and its
[usage](https://github.com/oar-sh/oar/wiki/Cursor#usage).

<a id="deepseek"></a>

### DeepSeek <kbd>Added in 0.9.17</kbd>

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Claude Agent SDK** | Status row | | | <kbd>Added in 0.9.24</kbd> The SDK DeepSeek chats run on, the same as on the **Claude** sub-tab. See [Agent SDK rows](#agent-sdk-rows). |
| **Enable DeepSeek for New Chat model selection** | Switch | on after the first save | unavailable until a key is saved | Offers DeepSeek in [**New Chat**](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider). Applies at once. |
| The key field under **DeepSeek** (*DeepSeek API key…*) | Password field | empty | | Your key. Stored on the relay and never sent to browsers. Once a key is saved the field reads *Saved API key (enter to replace)*; leave it empty to keep that key. See [API key](https://github.com/oar-sh/oar/wiki/DeepSeek#api-key). |
| **Commit attribution** | Select | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)*; *Off: no attribution* | What commits made in DeepSeek chats say about their author. |
| **Monthly budget (optional)** | Number | empty | 0 or more, cents; empty or 0 for no budget | The budget the [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#deepseek) card measures this calendar month's estimated spend (UTC) against. See [Monthly budget](https://github.com/oar-sh/oar/wiki/DeepSeek#monthly-budget). |
| **Budget currency** | Select | USD ($) for a new budget | USD ($); CNY (¥); The balance's currency (may change) | The currency of the monthly budget. |
| **Starting balance (optional)** | Number | empty | 0 or more, cents; empty or 0 to measure from the balance after the last top-up the relay has seen | The amount, in the balance's currency, the card's balance bar measures from, for example your first top-up. Saving it reads the balance. A later top-up replaces it; the tab then says it is no longer used until you type an amount in again. See [Starting balance](https://github.com/oar-sh/oar/wiki/DeepSeek#starting-balance). |
| **Advanced → Base URL** | URL | empty: `https://api.deepseek.com` | `https://`, or `http://` on this machine only; no user name, password, query or fragment | Another address for DeepSeek's API, for example a proxy. The key is sent there and nowhere else. |
| **Save DeepSeek settings** | Button | | | Saves the fields. A new key or base URL reads the models DeepSeek lists. |
| **Remove saved key** | Button | | | After a confirmation, deletes the key and switches DeepSeek off. Refused while a DeepSeek conversation has a message or a queued one. <kbd>Added in 0.9.24</kbd> Which models were on is kept for a key added later. |
| **Import usage export** | Two file fields (**Amount file**, **Cost file**) and a button | | the two CSV files of DeepSeek's usage export | Imports DeepSeek's own figures for the usage card's days they cover. The line under it says what was imported. See [Import usage export](https://github.com/oar-sh/oar/wiki/DeepSeek#import-usage-export). |

Before 0.9.43 the sub-tab also had **Default model**.

See [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek).

<a id="tools"></a>

## Tools <kbd>Added in 0.9.46</kbd>

Which tools new sessions get: OAR's own tools (`relay_tool` and `preview`) and
the kinds of the CLI's built-in tools (**Shell**, **Edit files**, **Read
files**, **Web**, **Sub-agents**, **Skills**). A table has a row per tool and
a column for **Global** and for each provider that is set up (Claude, Claude
API, DeepSeek, Copilot, Cursor, Grok); a provider's cell is **On**, **Off** or
**Global** (follow the global column), and **—** where that provider's
built-in tools cannot be switched. Claude Cloud and OpenAI image sessions
have no OAR tools and so no tool selection. Stored on the relay.

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="OAR Settings on the Tools tab: a table with the rows relay_tool, preview, Shell, Edit files, Read files, Web, Sub-agents and Skills and the columns Global, Claude, Claude API, DeepSeek, Copilot, Cursor and Grok; DeepSeek has Shell set to Off, Grok shows a dash for its built-in tools and Cursor for Skills, an Apply button under each provider and Set all sessions to default below"></picture></a>

- **Changes apply to new sessions.** A session keeps the tools it was made
  with. **Set all sessions to default** (and **Apply to <provider>
  sessions**) gives the open sessions these defaults, after a confirmation
  that says how many change; running turns keep their tools until they end.
- Each provider's sub-tab under [Providers](#providers) says what a new
  session gets, for example *Tools for new sessions: built-in tools on*.
- One session's tools are switched in the **🧰 Tools** tab of its 🧠 modal;
  see [Context window](https://github.com/oar-sh/oar/wiki/The-context-window#tools).
- The relay refuses `relay_tool` and `preview` calls of a session that has
  them off (403 `TOOL_DISABLED`); the owner's calls are not affected.
  Claude, Claude API and DeepSeek sessions also hide the tools that are off
  from the agent; their CLI restarts once, resuming, when the selection
  changes.
- **Copilot, Cursor and Grok** leave out what is off too, from the next
  turn of the same session. Copilot leaves out the built-in tools of the
  kinds that are off and refuses their calls. Cursor takes them out of the
  agent's toolset; its sub-agents keep their own tools unless **Sub-agents**
  is off too, and **Skills** cannot be switched there; its image generation
  counts as **Edit files**, since it writes the picture into the workspace.
  Grok's own built-in tools cannot be switched; its `relay_tool` and
  `preview` can.
- **Agents** can set a session's tools with `relay_tool`, never above these
  defaults; see [A session's tools](https://github.com/oar-sh/oar/wiki/relay_tool#session-tools).
- **A selection, not a sandbox.** The relay enforces the switches above;
  a session with **Shell** on can still do much of the same work with
  commands. See [What this does not close](https://github.com/oar-sh/oar/wiki/Security#not-closed).

<a id="relays"></a>

## Relays

This relay's own settings, pairing with other OAR relays, and what agents may
do across relays. All controls are stored on the relay. <kbd>Added in 0.9.26</kbd> The
tab starts with this relay's name and address and the two restart settings.

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Relay name** | Text | empty | up to 60 characters | The [installed app's](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#name) name on every device, and the name [paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#identity) know this relay by. While it is empty, the app is called `OAR` and paired relays see the machine's host name. <kbd>Added in 0.9.26</kbd> The empty field shows that host name as its placeholder, where it showed `OAR` before, and a rename made on another device shows in an open Settings without reopening it. Saved when you leave the field; emptying it resets it. |
| **Public address** | Text | empty; the field's placeholder shows the address of the page you have open, unless it is `localhost` | an `https://` address (plain `http://` only on loopback and private networks) | How other relays reach this one. Saved when you leave the field. Needed for **Also add this relay there**; if it is still empty when you add a relay, the address of the page you pair from is stored. See [Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#identity). |
| **After a relay restart, tell interrupted sessions to carry on** | Switch | Off | | <kbd>Added in 0.9.13</kbd> A session whose turn a relay restart cut off for good gets one note from the relay once it is back, asking the agent to check what it was doing and carry on. Your message is never sent again; idle, archived and paused sessions get nothing. See [Telling an interrupted session to carry on](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#carry-on). |
| **Ask after a queued relay restart has waited** | Select | 30 min | 5 min, 10 min, 15 min, 30 min, 1 h, 2 h, 4 h, No limit | <kbd>Added in 0.9.13</kbd> A queued relay restart waits for the running turns and holds new messages meanwhile. After this long the banner asks whether to restart now, keep waiting or cancel; it never restarts while turns run, and still restarts as soon as they end. *No limit* waits until the turns end. See [When the wait is long](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#max-wait). |
| **Accept prompts from other relays' agents** | Switch | On | | When off, agents on paired relays can still read sessions here but cannot send prompts, start sessions, answer questions or stop turns. See [Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#inbound). |
| **Agents may start and use sessions on this relay** | Switch | Off | | Lets agents start and use other sessions on this relay with the `relay_tool` tool. The first one in a conversation asks for your [approval](https://github.com/oar-sh/oar/wiki/Agent-sessions#approval). Shown once the relay answers with its settings. See [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#setup). |
| **Longest wait per tool call** | Slider | 10 min | 2 to 60 min, steps of 1 min | How long an agent may [wait for a session](https://github.com/oar-sh/oar/wiki/relay_tool#waiting) in one call, on this relay or a paired one. Works whether or not the switch above is on. A note beside the switch states how many sessions may work at once per conversation. |
| **Loop guard** | Number | 30 (*Ask after 30 prompts*) | 0, or 10 to 500 in steps of 10; 0 is *Never ask* | <kbd>Added in 0.9.28</kbd> How many prompts a conversation's agent may send to other agents, here or on a paired relay, without a message from you before the next one asks you. A change applies at once. Works whether or not the switch above is on. See [The loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard-setting). |
| **Loop guard off for:** | List | empty | | <kbd>Added in 0.9.28</kbd> The conversations you answered **Allow for this session** for on a loop guard card, each with **Revoke**, which makes the loop guard ask there again. |
| **Agent rights: Create session groups** | Two options | Ask | Ask, Always allow | <kbd>Added in 0.9.34</kbd> Whether an agent may make a session group that is not there yet when it starts or moves a session. **Ask** shows a card on the agent's turn (**Allow once**, **Allow for this session**, **Always allow**, **No**); **Always allow** lets every agent on this relay do it without asking. See [Session groups for agents](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups). |
| **Create session groups allowed for:** | List | empty | | <kbd>Added in 0.9.34</kbd> The sessions you answered **Allow for this session** for on that card, newest first, each with **Revoke**, which makes the card ask there again. Such a session ends with its conversation (archived or deleted). |
| **Agent rights: Create projects** | Two options | Ask | Ask, Always allow | <kbd>Added in 0.9.35</kbd> Whether an agent may create a project on this relay. **Ask** shows a card on the agent's turn; **Always allow** lets every agent on this relay do it without asking. Below it, the sessions you answered **Allow for this session** for, newest first, each with **Revoke**. See [What needs your leave](https://github.com/oar-sh/oar/wiki/Projects#rights). |
| **Agent rights: Plan milestones and slices** | Two options | Ask | Ask, Always allow | <kbd>Added in 0.9.35</kbd> Whether an agent may plan a project: change its name or goal, add, reorder and drop its milestones and slices, take a dropped slice back, and change a slice's notes; <kbd>Added in 0.9.45</kbd> and link a pipeline to a project with `project:` in its header; see [Mirroring runs into a project](https://github.com/oar-sh/oar/wiki/Pipelines#project). **Ask** and **Always allow** work as above. Below it, the sessions you answered **Allow for this session** for, newest first, each with **Revoke**. See [What needs your leave](https://github.com/oar-sh/oar/wiki/Projects#rights). |
| **Agent rights: Close, park and unpark milestones** | Two options | Ask | Ask, Always allow | <kbd>Added in 0.9.35</kbd> Whether an agent may close a milestone, and <kbd>Added in 0.9.36</kbd> park and unpark one. Before 0.9.36 it read **Close milestones**. **Ask** and **Always allow** work as above. Below it, the sessions you answered **Allow for this session** for, newest first, each with **Revoke**. See [What needs your leave](https://github.com/oar-sh/oar/wiki/Projects#rights). |
| **Agent rights: Create pipelines** | Two options | Ask | Ask, Always allow | <kbd>Added in 0.9.45</kbd> Whether an agent may create a pipeline on this relay. **Ask** shows a card on the agent's turn (**Allow once**, **Allow for this session**, **Always allow**, **No**); **Always allow** lets every agent on this relay do it without asking. Changing, running or controlling an existing pipeline asks on a card of its own. See [The run grant](https://github.com/oar-sh/oar/wiki/Pipelines#grant). |
| **Remote relays** | List | empty | | The paired relays. Each row has an **Agents may** menu (*Read only*, *Read and prompt*, *Full*) and the buttons **Check** and **Remove**, plus an **Open** link when the relay has a usable address. See [Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#agents-may). <kbd>Added in 0.9.27</kbd> A tag says how the relay signs in: **Keyed**, **Legacy token**, **Old version**, **One way**, **Inbound only** or **Re-add from link**, with *N refused claims since start* when there were any; the buttons **Re-pair**, **Renew key** and **Revoke key** act on its keys, and **Confirm** takes a changed address or relay id. See [Keys and re-pairing](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#keys). <kbd>Added in 0.9.39</kbd> Each row, inbound-only rows included, has **may use my linked browsers** (off by default): that relay's agents may use the browsers linked to this relay, and their own user still allows each conversation on a card there. See [Browser link](https://github.com/oar-sh/oar/wiki/Browser-link#paired). <kbd>Added in 0.9.45</kbd> Each row also has **run pipeline scripts for it** (off by default): that relay's pipelines may run their script steps, and call this relay's pipelines, here, as this relay's user; it needs *Full* both ways: the permission *Full* for that relay here, and that relay's permission for this one *Full* too. See [Steps on a paired relay](https://github.com/oar-sh/oar/wiki/Pipelines#paired). |
| **This browser on your paired relays** | List | | | <kbd>Added in 0.9.27</kbd> Per paired relay, **Sign in there** and **Turn on push there**, each in a new window: every relay keeps its own sign-in and its own push devices. A relay on this page's host with another port is flagged: the two share one sign-in cookie and sign each other out. |
| **Add a relay** | Text | empty | | The other relay's web address. Press Enter or **Add**. |
| **Token of the other relay** | Password field | hidden | | Shown after **Use a different token**, or when the other relay did not accept what this relay sent. <kbd>Added in 0.9.27</kbd> Needed when the pasted address carries no `?token=`: this relay never sends its own token. Used once, never kept. |
| **Use a different token** | Button | | | Shows the token field. |
| **Also add this relay there** | Checkbox | Checked | | Pairs both ways: the other relay gets this relay's public address. <kbd>Added in 0.9.27</kbd> With 0.9.27 or later on both, each relay then signs in to the other with a key of its own. Unchecked, the pairing is one way: the other relay gives this one a key and lists it as **Inbound only**. |
| **Add** | Button | | | Pairs the relay. |

<a id="security"></a>

## Security <kbd>Added in 0.9.27</kbd>

Who can use this relay: the signed-in browsers, a sign-in link for one more
device, and the relay token; <kbd>Added in 0.9.45</kbd> also the secrets of pipelines and
the pipeline folder. Agents and paired relays cannot open this tab.
How it works is on [Security](https://github.com/oar-sh/oar/wiki/Security).

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Browsers signed in** | List | | | Every browser with a session here, this one first, tagged *this browser*: name, when and how it signed in, last seen, last address, or *this host (forwarded for …)* for one that came through a proxy or tunnel on the relay host. Per row: **Rename** and **Sign out**. See [Browser sessions](https://github.com/oar-sh/oar/wiki/Security#settings). |
| **Sign out all other browsers** | Button | | | Ends every session but this browser's, after a confirmation. |
| **Sign out this browser** | Button | | | Ends this browser's session and shows the sign-in box, after a confirmation. |
| **Make a sign-in link** | Button | | | Makes a link that signs one more browser in, once, within 10 minutes, with **Copy** and **Show QR code**. A new link ends the previous one. See [Sign in another device](https://github.com/oar-sh/oar/wiki/Security#another-device). |
| **Generate new relay token** | Button | | | Asks first, then shows a new relay token once, with **Show**, **Save in password manager**, **Copy** and **Copy pairing link**, and the paired relays that still need it. The old token stops working at once. A *Recommended* tag sits beside it while a new token is recommended. See [Generating a new relay token](https://github.com/oar-sh/oar/wiki/Security#rotate). |
| **Secrets** | List and form | empty | **Name**: a capital letter, then up to 63 capital letters, digits or `_`; **Value**: up to 8192 characters; 200 secrets | <kbd>Added in 0.9.45</kbd> Values that a pipeline's http steps use as `{{ secret.NAME }}`. **Save** stores a name and its value, and saving an existing name replaces its value. The list shows only the names and when each was set, changed and last used; a value is never shown again. <kbd>Added in 0.9.47</kbd> Under each name a description of your own (which bot, which platform), plain text up to 200 characters: click it to edit; Enter or leaving the field saves, Escape keeps what was there, and an empty one clears it. See [Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines#file). |
| **Safe folders** <kbd>Added in 0.9.46</kbd> | List and form (**Folder**, **Label**, **Add**) | empty | full paths (on Windows with the drive); no network or device path, no `.git` segment, not a root, your home folder or a folder holding it, nor the relay's data or config folder | Folders in which a delete that Claude Code asks you to approve (`rm`, `rmdir`, `Remove-Item`) runs without the Safety check card, when every path it names is a full path strictly below one of them. Every other Safety check keeps its card. Claude, Claude API and DeepSeek sessions only. See [Safe folders](https://github.com/oar-sh/oar/wiki/Security#safe-folders). |
| **Pipeline folder** | Text | empty: the workspace root | the absolute path of an existing folder; on Windows with a drive letter or a network share | <kbd>Added in 0.9.45</kbd> The folder pipeline work is confined to: script steps, executor working directories with placeholders and mirror files must lie inside it, instead of the workspace root. **Save** applies it to the steps that start from then on; emptying it goes back to the workspace root. Read only when `COPILOT_PIPELINE_ROOT` sets it. Stored in `config.json` as `pipelineRoot`. See [The pipeline folder](https://github.com/oar-sh/oar/wiki/Pipelines#folder). |
| **Direct prompts from host scripts** <kbd>Added in 0.9.47</kbd> | Switch | Off | | Lets a script on this machine that uses the CLI token (`oar agent-token`) prompt a session with `POST /api/message`, without `relay_tool`. Such prompts skip the loop guard, the hop and rate limits, the ask-mode card and the model check, and are queued as the session stands. A session's own agent token stays refused. An agent with a shell on this machine can print a CLI token too. See [Prompts from agents and scripts](https://github.com/oar-sh/oar/wiki/Security#prompts). |

<a id="browser-link"></a>

## Browser link <kbd>Added in 0.9.39</kbd>

Links the OAR browser extension on this machine to the relay, so that agents
can look at the tabs you share in it. How it works is on
[Browser link](https://github.com/oar-sh/oar/wiki/Browser-link).

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Agents may use linked browsers** | Switch | Off | | Stored on the relay. With it on, an agent's first `browser` call in a conversation still asks you on a card: **Allow once**, **Allow for this session** or **No**. With it off, every call is refused. <kbd>Added in 0.9.41</kbd> The tab events (`browser_tab_shared`, `browser_tab_unshared`) follow it too: while it is off no agent subscribes to them, and switching it off drops the ones still waiting on this relay. See [The setting and the card](https://github.com/oar-sh/oar/wiki/Browser-link#allow). |
| **Make a pairing code** | Button | | | Under **Link a browser**. Makes a code for the extension, with **Copy**; it works once, for 10 minutes, and a new one replaces the last. |
| **Relay URL for the extension** | Text | | | The address to enter in the extension, on `127.0.0.1`: the extension links over loopback only. |
| **Linked browsers** | List | empty | | Each linked browser: its label, *Connected* or *Not connected*, when it was linked and last seen, its extension id and, while connected, the tabs it shares with their site, title and mode (*look* or *debug*, *paused*). **Revoke** removes the link and closes its connection. <kbd>Added in 0.9.44</kbd> An entry that is not connected, with a later pairing of the same browser name, shows *replaced* with the time of that pairing. Every other entry says *Share from the copy with this ID. Another copy of the extension cannot reach agents.* Two connected browsers with the same name are both working, and neither is marked. See [Linking a browser](https://github.com/oar-sh/oar/wiki/Browser-link#linking). |

<a id="previews"></a>

## Previews

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Maximum live previews** <kbd>Added in 0.9.32</kbd> | Slider | 8, or `previews.maxLive` | 0 to 128 | How many [previews](https://github.com/oar-sh/oar/wiki/Previews#manage) may be live at once, for the whole relay. Applies at once, without a restart. Lowering it closes none: new ones are refused until fewer are live. At 0 no new preview is published. Once saved, it wins over `previews.maxLive` in `config.json`. Only you can change it. |
| **Live previews** | List | empty | | Every [preview](https://github.com/oar-sh/oar/wiki/Previews#manage) published on this relay, across all conversations. Each row has **Open**, **Copy link** and **Close**, and <kbd>Added in 0.9.11</kbd> says when the preview was published and last opened. A preview the relay could not check at its start is listed as not served. Previews do not expire by themselves and survive a relay restart; they live until you close them or delete their conversation. Every link is public. |

<a id="sharing"></a>

## Sharing <kbd>Added in 0.9.11</kbd>

Your [shared conversations](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) and what their links show. All controls are
stored on the relay and apply to every link.

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Shared conversations** | List | empty | | Every conversation that has a link, with when it was shared and last opened, how often and by how many viewers. Per row: **Copy link**, **Renew link**, **Stop sharing** and **Access log**. See [Your shared links](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#manage). |
| **Store viewer IP addresses** | Switch | On | | Whether new [access log](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#access-log) entries keep the viewer's IP address. Switching it off offers to remove the addresses already stored. |
| **Paths and file names** | Three options | Hide the path, show the file name | Show every path and file name; Hide the path, show the file name; Hide paths and file names | What shared links show of the relay host's paths. See [Paths and file names](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#paths). |

Previews need setup on the relay first; see
[preview](https://github.com/oar-sh/oar/wiki/preview#setup).

<a id="notifications"></a>

## Notifications

[Push notifications](https://github.com/oar-sh/oar/wiki/Push-notifications) are set per device. The page must be opened over HTTPS (or
`localhost`) and the browser must support Web Push, or the section says why it
cannot be used. Notifications are sent only while no device has the app in the
foreground. All controls are stored on the relay, separately for each device.

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Enable push notifications on this device** | Switch | Off | | Asks the browser for permission and subscribes this device. Switching it off keeps the subscription and stops sending. |
| **Include conversation title** | Switch | Off | | Adds the conversation's title to the notification. |
| **Message preview** | Select | None (generic text) | None (generic text); Truncated; Full text | How much of the message the notification shows. |
| **Preview length (characters)** | Number | 80 | 20 to 500 | Length of a truncated preview. Active only with **Truncated**. |
| **Questions from the agent** | Switch | On | | Notify when an agent asks you a [question](https://github.com/oar-sh/oar/wiki/Question-cards). Short choices (up to three) become buttons on the notification. |
| **Turn completed** | Switch | On | | Notify when a turn finishes. Not sent for a turn that another relay's agent started, or for a turn that answers a relay event. |
| **Turn failed** | Switch | On | | Notify when a turn fails. Same exceptions as **Turn completed**. |
| **Boards (plan reviews)** | Switch | On | | Notify when a [plan board](https://github.com/oar-sh/oar/wiki/The-plan-board#notifications) waits for review. |
| **CLI went offline** | Switch | Off | | Notify when the relay loses its connection to the CLI host. Always generic text. |
| **Host suspend fired or was dropped** | Switch | On | | Notify when a queued [host suspend](https://github.com/oar-sh/oar/wiki/Suspending-the-host#notification) fires or is dropped. Its text is shown whatever **Message preview** says. |
| **A new browser signed in (sent even while the app is open)** | Switch | On | | <kbd>Added in 0.9.27</kbd> Notify when another browser signs in to this relay, even while a device has the app open, never to the new browser. It has a **Sign it out** action. See [New sign-in notices](https://github.com/oar-sh/oar/wiki/Security#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** | Switch | On | | <kbd>Added in 0.9.46</kbd> Notify when the relay goes on hold (at most once every 15 minutes) and when it resumes. See [Relay on hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold). |
| **Queued relay restart waited its maximum time** | Switch | On | | <kbd>Added in 0.9.13</kbd> Notify when a queued relay restart has waited [**Ask after a queued relay restart has waited**](#relays) and asks what to do. Its text is shown whatever **Message preview** says. |
| **Devices** | List | empty | | Every subscribed device with its last delivery. Per row: **Rename** and **Revoke**. |

The event switches and the content controls are disabled until this device is
enabled.

<a id="bots"></a>

## Bots <kbd>Added in 0.9.42</kbd>

The [Telegram bots](https://github.com/oar-sh/oar/wiki/Telegram-bots) of this relay, one card per
bot. Everything here is stored on the relay; a bot's token is kept in its
secrets file.

| Control | Kind | Default | Range or options | What it does |
|---|---|---|---|---|
| **Bot token**, **Add bot** | Password field, button | empty | `<digits>:<secret>` | Adds a bot with its token. The relay checks the token with Telegram; it is never shown again, and the field is emptied at once. |
| **Name (optional)** <kbd>Added in 0.9.43</kbd> | Text | empty: the bot's name in Telegram | at most 60 characters | A name of your own for the bot, under **Bot token**. Left empty, the bot takes the name set in BotFather, else its username. Before 0.9.43 the form had **Name** first. |
| **Make a start code** | Button | | | A code that works once, for 10 minutes, with its `t.me` link, to [link your chat](https://github.com/oar-sh/oar/wiki/Telegram-bots#link). A linked bot has **Unlink chat** instead. |
| Polling state, **Restart polling** | Status line, button | | | Whether the bot polls Telegram; a stopped poll says why and since when. |
| **Forward urgent cards** | Switch | On | | Questions an agent marked urgent. See [What the bot sends](https://github.com/oar-sh/oar/wiki/Telegram-bots#notices). |
| **Forward all ask cards** | Switch | Off | | Every question an agent asks you. |
| **Forward errors** | Switch | Off | | Failed turns and stopped workers. |
| **Skip while the app is open** | Switch | Off | | Nothing is sent while OAR is open in a browser. |
| **Linked sessions** <kbd>Added in 0.9.47</kbd> | List of choices | **Every reply** | **Every reply**, **Agent decides** | One row per session linked to the bot: what that session sends. See [Link mode](https://github.com/oar-sh/oar/wiki/Telegram-bots#link-mode). |
| **Switch to webhook**, **Switch to polling** | Button | polling | | See [Webhook mode](https://github.com/oar-sh/oar/wiki/Telegram-bots#webhook). |
| **Replace token** | Button | | | The bot's new token after a revoke in BotFather; the chat stays linked. |
| **Remove bot** | Button | | | Deletes the bot, its token and its links, after a question. |

<a id="features"></a>

## Features

The **Features** tab was removed in 0.9.28. Its switches, **Session worker
routing**, **Continuation answer routing** and **Generated-image continuity**,
are always on: every conversation has a [worker
process](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#worker) of its own, an answer
to a question is checked against the question's conversation, continuation and
worker, and [**Edit this
image**](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-edit) is always there. The reserved
**Worker fallback restart** had no effect and is gone too.

A value you had stored, a `COPILOT_REMOTE_…` variable and a `features` key in
`config.json` are ignored. A relay that had a switch set to off runs with it on
and says so once in its log at start. A page loaded before the update shows
*Failed to load feature flags from the relay.* in its Features tab until you
reload it. See [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#flags).

<a id="restart"></a>

## What needs a restart

| Change | Takes effect |
|---|---|
| **Loop guard** <kbd>Added in 0.9.28</kbd> | At once, also for a count already running. |
| **Relogin**, **Logout**, **Sign in**, **Sign out** | For new sessions. Running Claude or Grok sessions keep the previous account until their workers restart. |
| **Max turn duration**, **Background task timeout** | At once, without a restart. A running worker picks the new timeout up with its next message. |
| **Commit attribution** | With the next message of a running Claude, Claude API or DeepSeek session. |
| A new **DeepSeek API key** <kbd>Added in 0.9.17</kbd> | Running DeepSeek workers are stopped, also in the middle of a turn, and their next message starts them with the new key. |
| A new **Claude API key** <kbd>Added in 0.9.18</kbd> | Running Claude API workers are stopped, also in the middle of a turn, and their next message starts them with the new key. |
| **Enable … for New Chat**, keys | For new conversations. What happens to conversations that have not sent a message yet is on each provider's page. |
| **Update** | The relay restarts itself once no turn is running. |
| Everything else | At once. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/settings/">oar.sh/docs/reference/settings/</a>. Changes made here are overwritten.</sub>
