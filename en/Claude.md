<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The Claude provider runs Anthropic's Claude Code agent on the relay's machine,
through the Claude Agent SDK. OAR starts one worker process per conversation.
There is no API key to enter: Claude uses the Claude login of the relay's
machine, and you can change that login from the browser.

[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud) runs Claude Code in a sandbox at
Anthropic instead of on your machine. It is a separate provider with its own
setup. <kbd>Added in 0.9.18</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API) runs the same
Claude chats on a Claude Console API key instead of your subscription, and a
Claude chat can switch between the two.

<a id="need"></a>

## What you need

- A Claude login on the machine the relay runs on. The relay stores no Claude
  key; the Claude CLI keeps the login, and OAR only drives it. You can log in
  from the browser (see [The Claude account](#account)) or by running `claude`
  once on the machine.
- The Claude Code CLI (`claude`) on that machine, for the browser login and the
  account row. Claude turns do not need it: they run on the Claude Code build
  that comes with the Agent SDK. OAR can install the CLI for you, and from then
  on new sessions use that copy.
- <kbd>Added in 0.9.24</kbd> The Claude Agent SDK, which the relay downloads from npm
  once per OAR version; see [The Claude Agent SDK](#agent-sdk).

<a id="cli"></a>

### The Claude Code CLI row

At the top of [**Settings → Providers → Claude**](https://github.com/oar-sh/oar/wiki/Settings#claude) a **Claude Code CLI** row
shows whether the CLI is installed, its version, where it is and whether it is
up to date. Its buttons depend on the state:

| Button | When | What it does |
|---|---|---|
| **Install** | No CLI found | Asks you to confirm, naming the command and the folder it writes to, then runs Anthropic's own installer as the relay's user. On Linux and macOS that is `curl -fsSL https://claude.ai/install.sh \| bash`; on Windows `irm https://claude.ai/install.ps1 \| iex`. |
| **Update** | CLI found | Runs `claude update`. |
| **Switch to native installer** | The CLI was installed with npm into a folder the relay's user cannot write | Runs `claude install`. The npm copy stays where it is; the native build takes precedence on `PATH`. |
| **Cancel** / **Dismiss** | While an install runs / after it ended | Stops the run / clears the result. |

The install output streams into the panel as **Install log**. It survives
closing the settings and can be watched from another device. Only one install
runs at a time on the relay. Nothing you type reaches a shell: the commands are
fixed in the relay.

OAR looks for `claude` on the relay's `PATH`, then in `~/.local/bin` and
`/usr/local/bin`. After an install or update it uses the new binary at once, and
remembers it across restarts, so you do not restart the relay. Sessions that
are already running keep the binary they started with.

<a id="agent-sdk"></a>

### The Claude Agent SDK <kbd>Added in 0.9.24</kbd>

The SDK is not in OAR's package. The relay downloads it, about 360–370 MB
(345–350 MB on macOS arm64), when you log in or switch Claude on, at the first
Claude chat, and at a start of the relay while Claude is in use. A first chat
opens at once, shows `⏳ Installing the Claude Agent SDK on the relay host,
once for this version.` and runs when the download is done. The **Claude
Agent SDK** row under the CLI row shows its state, with **Install**,
**Cancel**, **Retry** or **Reinstall**; Claude API and DeepSeek chats use the
same SDK. On Android under Termux, 32-bit ARM and FreeBSD there is no build,
and Claude chats are not available. See
[Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks).

<a id="setup"></a>

## Switching it on

Claude is off by default. Open **Settings → Providers → Claude**. Under
**Claude SDK**:

| Control | Default | What it does |
|---|---|---|
| **Enable Claude for New Chat model selection** | Off | Makes Claude a choice in **New Chat** and runs model discovery. It applies as soon as you switch it, without **Save Claude settings**. |
| **Commit attribution** | **OAR** | What commits and pull requests say. See [Commit attribution](#attribution). Needs **Save Claude settings** too. |

<kbd>Added in 0.9.43</kbd> There is no **Claude model ID** any more: a chat starts on the
model it names. Before 0.9.43 it set the default model, `claude-sonnet-5`.

A line under the controls says what state Claude is in. Turning Claude off
takes it out of **New Chat**. <kbd>Added in 0.9.30</kbd> It moves no conversation: one
that has not sent a message yet keeps Claude too. Before 0.9.30 those moved to
Copilot.

<a id="models"></a>

### Models

Switching Claude on discovers the models the Agent SDK offers and adds their
`claude-*` IDs to the pickers. Use [**Select Models → Claude SDK**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models) to choose
which of them show in the composer. Before 0.9.43 the default model always
stayed enabled.

Long-context variants such as `claude-opus-5[1m]` do not appear as separate
models. They show as a 1M entry in the [**Context window** field](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#context-size) of the base
model, in **New Chat** and in the composer's settings.

> [!NOTE]
> **A new model comes with an OAR update**
>
> Discovery asks the Claude Code build that is bundled with the Agent SDK, so
> `claude update` alone does not make a new Claude model appear. It arrives with
> an OAR update.

<kbd>Added in 0.9.46</kbd> OAR pins Claude Agent SDK 0.3.354, with Claude Code 2.1.354.
Discovery (at the start, in the background check and with **Refresh** in
**🤗 Select Models**) finds Claude Opus 5.6 and Claude Sonnet 5.6, with the
effort levels Claude Code reports for them; the 5.5 models stay.

<a id="account"></a>

## The Claude account

Under the CLI row, the account row names the signed-in account and its plan,
for example `Account: dev@example.com · Max plan`, or `Not logged in`.

<a id="relogin"></a>

### Relogin

1. Press **Relogin**. The relay runs the Claude CLI's login on its machine.
2. An **Open the Claude login page** link appears, with a **Copy link**
   button. Open the link on any device and authorize on claude.ai.
3. Claude.ai shows a code. Paste it into the field (**Paste the code from
   claude.ai**) and press **Submit code** (or Enter).
4. The panel says `Logged in as …`. A fresh model discovery runs, so you do not
   restart the relay.

**Cancel** abandons the login. A login that nobody finishes ends after 10
minutes. Only one login runs at a time on a relay. It is pushed to every
open browser, so you can start it on one device and finish it on another, and
closing the settings does not lose it.

The relay holds no Claude secret. The CLI writes the new login into the
Claude configuration folder of the relay's machine (`~/.claude`, or the folder
in `CLAUDE_CONFIG_DIR`).

<a id="logout"></a>

### Logout

**Logout** opens **Log out of Claude**, which names the account and says how
many Claude workers are running. Confirm with **Log out**. New Claude turns then
fail until you log in again.

<a id="running"></a>

### Running sessions

Running Claude sessions keep the previous account until their worker process
exits. New sessions use the new account.

<a id="attribution"></a>

## Commit attribution

Claude Code normally adds its own `Co-Authored-By: Claude …` line to the
commits an agent makes, and a line to pull request bodies. OAR lets you choose:

| Choice | Commits | Pull requests |
|---|---|---|
| **OAR** (default) | End with `Co-authored-by: Open Agent Relay (<model>) <no-reply@oar.sh>`, with the model's name in the parentheses, for example `Claude Fable 5.1`. | End with `🤖 Generated with [Open Agent Relay](https://oar.sh)`. |
| **Vanilla** | Claude Code's own lines. | Claude Code's own line. |
| **Off** | No attribution line. | No attribution line. |

OAR and Off also keep a link to the session out of the commit and pull request
text.

Set the choice for the whole relay in **Settings → Providers → Claude →
Commit attribution**. Under the select, an example line shows what commits will
say.

<a id="folder"></a>

### Per folder

The [**🧠** context button](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) of a Claude conversation shows **Commit attribution**
for the conversation's folder, with a select: **Inherit (provider: …)**,
**OAR**, **Vanilla** or **Off**. A choice here holds for every Claude session
in that folder. **Inherit** goes back to the relay-wide setting.

A change reaches a running session with its next message. Switching to vanilla
restarts the session's CLI between turns. Claude Cloud conversations follow the
relay-wide setting too. <kbd>Added in 0.9.18</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#shared)
chats are Claude sessions and follow the folder's choice like any other.
<kbd>Added in 0.9.17</kbd> [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#attribution)
conversations in the folder follow the folder's choice, with **Vanilla** read as
**OAR**; their relay-wide setting is on the **DeepSeek** sub-tab. Other providers
are not affected.

<a id="background-limit"></a>

## Background command limit <kbd>Added in 0.9.12</kbd>

**Settings → Providers → Claude → Claude background command limit** sets how
long a command Claude runs in the background may take before Claude Code
stops it, when Claude does not give the command a timeout of its own. The
slider runs from 30 minutes to 8 hours in 30-minute steps; the default is
2 hours. **Save Claude settings** saves it. Claude can still ask for up to
8 hours for a single command.

- A command Claude runs in the foreground moves to the background after 2
  minutes, so the turn goes on while it runs, and shows in the
  [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks) with its console.
- Commands that start with `sleep`, and commands of sub-agents, stay in the
  foreground and may then hold the turn up to the limit.
- Claude is told the limit, to write the full output of a long command to a
  log file instead of piping it into `tail` or `head`, and to start a run
  that must survive a session restart detached with `nohup`.
- The CLI reads the limit when it starts: a change applies to Claude sessions
  started after you save; a running session keeps its limit until it
  restarts. Claude Cloud chats are not affected; <kbd>Added in 0.9.17</kbd>
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session) and <kbd>Added in 0.9.18</kbd>
  [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#shared) chats, which run Claude Code
  too, use the same limit.

OAR passes the limit to Claude Code as `BASH_DEFAULT_TIMEOUT_MS`, with
`BASH_MAX_TIMEOUT_MS` at 8 hours and `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`
at 2 minutes. These three are set for every Claude session OAR starts, so the
same variables in the relay's environment have no effect.

<a id="thinking"></a>

## Effort and thinking

<a id="effort"></a>

### Reasoning effort

The [reasoning effort](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#effort) is set per message: you can change it between turns.
The **Effort** field
offers `none` and the levels the model reports (`low`, `medium`, `high`,
`xhigh`, `max`). **Ultracode** appears on models that support `xhigh`. It
means `xhigh` effort together with multi-agent workflow orchestration, and
uses much more tokens.

<a id="context"></a>

### Context window

For models that have a 1M variant, the **Context window** field offers the
model's default window (shown as `—`, since the SDK's catalog carries no
figure) and `1M`. A model that ships only as a 1M variant offers just that.

<a id="thinking-control"></a>

### Thinking

The **🧠** context button also holds two Claude-only controls, set per
conversation:

| Control | Choices | Default |
|---|---|---|
| **Thinking** | **On**, **Off** | On |
| **Thinking text** | **Summarized**, **Hidden** | Summarized |

Turning thinking on, and changing the text, apply on the next message. Turning
thinking off applies to the next CLI session. **Hidden** only hides the text;
the model still thinks and the tokens still count. **Off** is the control that
saves tokens.

<a id="features"></a>

## What works especially well on Claude

- **Steering.** A message you send during a running turn goes into that turn;
  the send button reads **Steer**. See
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue) and
  [While a turn runs](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending).
- **Modes.** *plan* uses the SDK's own plan mode and ends with a **Plan ready**
  board from Claude's plan tool. See [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#claude).
- **Question cards.** Claude's `AskUserQuestion` becomes a card, multi-select
  included. See [ask_user](https://github.com/oar-sh/oar/wiki/ask_user).
- **Safety check.** <kbd>Added in 0.9.22</kbd> OAR allows Claude's tool calls, except a
  call Claude Code marks as person-only, such as an `rm -rf` of the working
  folder. That one waits on a **Safety check** card with **Allow once** and
  **Deny**, which only you can answer. See
  [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check).
- **Background tasks and sub-agents.** Backgrounded commands, sub-agents,
  monitors and workflows outlive the reply that started them and show in the
  composer's [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel). A sub-agent's title opens its [whole record](https://github.com/oar-sh/oar/wiki/Sub-agents#viewer). Only a
  backgrounded sub-agent can be stopped on its own; one running inside the
  current turn stops with the turn. [**Settings → General → Background task
  timeout**](https://github.com/oar-sh/oar/wiki/Background-tasks#timeout) (default 4 h) limits how long background tasks alone keep a session
  running.
- **Exact context breakdown.** The **🧠** button shows the categories the SDK
  reports.
- **Automatic compaction.** Claude compacts a long session by itself. The
  **🧠** modal has an **Auto-compact window** slider: **Auto**, 100k, 150k,
  200k, 300k, 500k or 1M. See
  [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#window).
- **Usage-limit pause.** A turn that hits the subscription's usage limit is
  paused and carries on after the reset. See
  [When a usage limit is reached](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached).
- **Session continuity.** The SDK's session id is stored, so a conversation
  resumes after its worker restarts.
- **Attachments.** Images up to 5 MB are sent inline. Larger images and other
  files are passed as paths for Claude to read.

Claude turns have no usage line under the reply. Claude's plan limits are in
[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#claude).

<a id="session"></a>

## Where the session lives

In the [file browser](https://github.com/oar-sh/oar/wiki/The-file-browser#drives), the **Session root** button (🕵️) opens the session's own
folder in the Agent SDK's project area, inside `~/.claude/projects` (or inside
`CLAUDE_CONFIG_DIR`). The transcript is the `.jsonl` file next to that folder.
The folder is created only when the session has sub-agent or tool-result
files, so it can be empty for a young conversation. Deleting a conversation
deletes its transcript.

<a id="environment"></a>

## Environment variables

Set these in the environment the relay starts in.

| Variable | What it does |
|---|---|
| `CLAUDE_CONFIG_DIR` | The Claude configuration folder instead of `~/.claude`: the login, and where session folders are looked up. |
| `CLAUDE_CODE_EXECUTABLE` | The Claude Code binary the workers use instead of the build bundled with the Agent SDK. An install or update from the panel sets it for you. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Overrides the auto-compact window. The line under the slider then names it as the source. Read by Claude Code itself; where sessions run under tmux, setting it for the relay does not reach it (see [which variables reach the agents](https://github.com/oar-sh/oar/wiki/Environment-variables#workers)). |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | <kbd>Added in 0.9.12</kbd> Not read from the relay's environment: OAR sets them for every Claude session from the [background command limit](#background-limit). |
| `CLAUDE_CODE_OAUTH_TOKEN` | A login token instead of the CLI's login file, for [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud) and for local Claude chats, whose CLI prefers it to the login file. <kbd>Added in 0.9.17</kbd> Only Claude and Claude Cloud workers get it, under tmux through a file only the relay's user can read; the workers of other providers, DeepSeek's included, never do. |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` | <kbd>Added in 0.9.17</kbd> Not passed to the workers. A Claude chat runs on the Claude login, never on a key in the relay's environment; before 0.9.17 Claude Code preferred such a key to the login. A Claude API chat runs on the key saved in **Settings → Providers → Claude API**, never on these. |

<kbd>Added in 0.9.18</kbd> **A subscription chat never runs on an API key.** Claude Code
takes an API key over your Claude login when one of its own settings hands it
one: `env.ANTHROPIC_API_KEY` in `~/.claude/settings.json` or in the chat
folder's `.claude/settings*.json`, an `apiKeyHelper`, or a Console login. Such
a chat used to run on that key and bill its owner. Now the turn stops when
Claude Code starts, with a note that names the source and the setting to
remove, and the code `relay.subscription-key-source`. Claude Code sends its
first model request a moment after that start, so at most one model request
can go out on the key first. To run a chat on an API key, use [Claude
API](https://github.com/oar-sh/oar/wiki/Claude-API) and its billing switch.

<a id="troubleshooting"></a>

## Troubleshooting

| Problem | What to do |
|---|---|
| Claude is missing from **New Chat** | Switch on **Enable Claude for New Chat model selection** in **Settings → Providers → Claude**. |
| The CLI row says **Not installed**, or the account row cannot read the account | The browser login and account row need `claude` on the relay's machine. Press **Install**, or install it yourself and reopen the settings. |
| `Not logged in`, or a reply says Claude cannot authenticate | Press **Claude settings** on the failed reply, then **Relogin** (or run `claude` on the machine). Then send the message again. |
| The login expired | Same as above. A running session keeps its old token until its worker exits; send the message again after logging in. |
| The reply points at billing, subscription or the organization | Check the account the panel names: its subscription, its payment method, and whether the organization allows Claude Code. **Relogin** signs in to another account. |
| A turn paused at a usage limit | Wait for the reset, or use **Resume now** or **Cancel** on the banner. See [When a usage limit is reached](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached). |
| A new model is not in the **Model** list | Models come from the SDK's bundled Claude Code build; they arrive with an OAR update, not with `claude update`. |
| A chat waits with `Installing the Claude Agent SDK`, or the **Claude Agent SDK** row says *Install failed* or *Not available on this platform* | <kbd>Added in 0.9.24</kbd> See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Troubleshooting#agent-sdks) in Troubleshooting. |
| <kbd>Added in 0.9.18</kbd> `Claude Code took an API key for this subscription turn (source "…"), so the turn was stopped` (`relay.subscription-key-source`) | Remove `ANTHROPIC_API_KEY` from the `env` of Claude Code's settings (`~/.claude/settings.json`, or the folder's `.claude/settings*.json`), remove an `apiKeyHelper`, or sign the Console login out, then send the message again. To run the chat on the key saved in Settings, [switch it to API key](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing). |
| **Relogin** fails on Windows | The login flow is built for Linux and macOS; on Windows it is best effort. Run `claude` in a terminal instead. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/claude/">oar.sh/docs/providers/claude/</a>. Changes made here are overwritten.</sub>
