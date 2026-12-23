<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

GitHub Copilot uses the Copilot CLI that is signed in on the relay host.
<kbd>Added in 0.9.30</kbd> It has a switch like the other providers: a relay that was in
use keeps it on, and a new relay starts with it on only when the Copilot CLI
is installed and has run once (see [Switching Copilot on and off](#switch)). Each conversation
runs in a headless worker on the SDK that comes with the Copilot CLI. It gives
you steering, a [panel for background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks#panel)
and [multi-select questions](https://github.com/oar-sh/oar/wiki/Question-cards#several).

OpenAI with your own key, and OpenAI Image, run on the same worker, so the
parts of this page about the CLI and the worker apply to them as well. Their
key and models are on the [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) page.

<a id="needs"></a>

## What you need

- **The Copilot CLI**, signed in, on the relay host. Install it from
  [**Settings → Providers → Copilot**](#install), or with
  `npm install -g @github/copilot`, then run `copilot` once in a terminal on
  the relay host and sign in. Your GitHub account needs a Copilot plan that
  includes Copilot CLI. OpenAI and OpenAI Image chats need the CLI installed
  and run once, but not signed in.
- **Copilot CLI 1.0.113 or later.** <kbd>Added in 0.9.33</kbd> The Copilot SDK changed
  how a session is set up in 1.0.113, and OAR drives only that kind. With an
  older CLI a Copilot, OpenAI or OpenAI Image turn fails with *The installed
  Copilot SDK … is older than 1.0.113, which this OAR needs. Update the Copilot
  CLI …*, and the model list and the session import stop with the same
  message. Update with **Update** in [**Settings → Providers → Copilot**](#install),
  or with `copilot update` on the relay host, then send again; the relay
  needs no restart.
- **No relay restart.** <kbd>Added in 0.9.28</kbd> The relay looks for the CLI's runtime
  each time a Copilot, OpenAI or OpenAI Image conversation's worker starts, so
  a CLI installed or updated while the relay runs is used by the next chat.
- **The GitHub CLI (`gh`), signed in** (optional), only for the Copilot card in
  [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#copilot). A token in `GH_TOKEN` or
  `GITHUB_TOKEN` works instead.

<a id="install"></a>

### Installing and updating the CLI from Settings <kbd>Added in 0.9.28</kbd>

At the top of [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings#copilot),
the **GitHub Copilot CLI** row shows whether the CLI is installed, its version
and where it is. Its buttons depend on the state:

| Button | When | What it does |
|---|---|---|
| **Install** | No CLI found | Asks you to confirm, naming the command and the folder it writes to. On Linux and macOS it runs GitHub's install script (`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`) and puts `copilot` into `~/.local/bin`. On Windows it runs `npm install -g @github/copilot`. |
| **Update** | CLI found | Asks you to confirm, then runs `copilot update`. |
| **Cancel** / **Dismiss** | While a run is going / after it ended | Stops the run / clears the result. |

- **Checked downloads only.** On Linux and macOS nothing is installed unless
  the script checked the download against the release's checksum file. The
  relay host needs `sha256sum` or `shasum` for that. If the check did not run,
  the install fails and an earlier `copilot` stays as it was. On Windows npm
  checks the package against the registry's integrity hash.
- **No terminal, no profile edits.** The script runs without a terminal, so it
  never asks to edit your shell profile. The relay finds `copilot` in
  `~/.local/bin` even when that folder is not on your `PATH`.
- **The first run.** The SDK only exists after the CLI's first run. After an
  install or an update the relay runs `copilot --version` once, which unpacks
  the CLI and can take several seconds, and counts the run as done only when it
  then finds the SDK. A Copilot chat started after that uses it.
- **A copy installed another way.** `copilot update` writes to your user cache,
  never to the folder the CLI is installed in, so **Update** works for a CLI
  installed with npm, Homebrew or into a system folder too. Such a copy is not
  reinstalled or removed from the panel; the row says so. A `copilot` that is
  not on the relay's `PATH`, in `~/.local/bin`, in `/usr/local/bin` or, on
  Windows, in `%APPDATA%\npm` shows as not installed, and **Install** adds a
  second copy that shares its login and cache.
- **Log in in a terminal.** The panel does not sign you in. Run `copilot` once
  in a terminal on the relay host and follow its login.

The output streams into the panel as **Install log**, also on other devices.
See also [Installing or updating a provider's CLI](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#cli).

<a id="finding"></a>

### How OAR finds the CLI

The worker drives the runtime that comes with the Copilot CLI: the
`copilot-sdk` folder inside one of the CLI's version folders. The relay
downloads nothing for Copilot. It searches these folders and takes the newest
version it finds:

| System | Folders |
|---|---|
| Linux | `~/.cache/copilot/pkg`, `~/.copilot/pkg`, then `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`, `~/.copilot/pkg`, then `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg`, then `~/.copilot/pkg` |

On Linux the folders follow `XDG_CACHE_HOME` and `XDG_DATA_HOME` when you set
them. Set `COPILOT_PKG_DIR` to add a folder to search, or `COPILOT_SDK_PATH` to
name the runtime's `copilot-sdk` directory directly. Before 0.9.28 the relay
searched `~/Library/Application Support/copilot/pkg` on macOS, where the CLI
does not put its versions.

If nothing is found, the worker does not start and the turn fails with a
message that names the folders it searched:

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## Switching Copilot on and off <kbd>Added in 0.9.30</kbd>

**Enable GitHub Copilot**, at the top of
[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings#copilot),
switches the provider on and off like the other providers' switches. The line
under it says which:

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **After the update to 0.9.30** a relay that was in use (it has a
  conversation, or a setting you made) keeps Copilot on. Nothing changes.
- **A new relay** decides once, at its first start: on when the Copilot CLI is
  installed and has run once, so that its version folder is unpacked in the
  CLI's [package cache](#finding) (`copilot --version` does that), off
  otherwise. `COPILOT_SDK_PATH` does not count. Installing the CLI later does
  not switch it on; the CLI row then says *Switch Copilot on above to use it.*
  Switching it on here is all it takes.
- <kbd>Added in 0.9.31</kbd> **If the database update that keeps Copilot on for a relay in
  use fails** at a start of 0.9.31 or later, Copilot stays off until
  a later start applies it or you switch it on here; the relay's log says
  *migration 0043 failed*. Nothing is decided from the CLI meanwhile.
- **Switching it on** reads Copilot's model list again.

While Copilot is off:

- It is not in [**New Chat**](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider),
  its models leave the model lists and
  [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models),
  and [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#copilot) has no Copilot tab.
- The relay does not [import Copilot sessions](#import) or read Copilot's model
  list, at start or after a CLI install.
- A Copilot chat keeps its history but takes no message. The composer is
  locked with *Copilot is switched off on this relay. Switch it on in Settings
  → Providers → Copilot to continue this chat.*, and its button reads
  **Copilot settings**. An agent's `send` is refused with
  `409 COPILOT_SWITCHED_OFF`. A message queued another way (a schedule, a
  relay event, a plan card's action, a resumed turn), or one already queued,
  fails with the same advice and a **Copilot settings** button. Switch Copilot
  on and send the message again; nothing is moved to another provider.
- No Copilot worker starts while it is off: not at the relay's start, not
  when you unarchive a Copilot chat and not on a launch by hand, which is
  refused with `409 COPILOT_SWITCHED_OFF`. The chat's waiting messages fail
  with the switch's note instead. <kbd>Added in 0.9.31</kbd> That holds for a message
  taken just before the switch went off too, and a Copilot worker the relay
  replaces after an update is stopped and not started again.
- <kbd>Added in 0.9.31</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/The-conversation-list#delete)
  removes a Copilot chat without starting Copilot: its session stays in the
  Copilot CLI's session folder. Reloading a chat's history from Copilot is
  refused with the reason.
- <kbd>Added in 0.9.31</kbd> [`/compact`](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#refused) in a Copilot
  chat is refused with the reason; nothing is created or archived. Compacting
  a chat on another provider is not affected.
- With no chat open, the composer starts no chat by itself: its button reads
  **New chat** and opens New Chat, where you pick the provider.
- [Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) on 0.9.30 or later and
  their agents see Copilot as not set up. One still on 0.9.29 lists it as set
  up, but a [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool#create-session)
  for Copilot is refused all the same, and nothing is created.

[OpenAI and OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) keep their own switch. They
need the Copilot CLI installed, but not Copilot's switch or its login. While
the CLI is missing, the **OpenAI** sub-tab says *Needs the GitHub Copilot CLI:
OpenAI chats run in its worker. No Copilot login is needed.* with an
**Install** button.

<a id="worker"></a>

## How Copilot runs

Each Copilot conversation has a worker process of its own on the relay host,
which drives the Copilot CLI's runtime without a terminal. On it you get:

- <kbd>Added in 0.9.3</kbd> [**Steer**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending): a
  message you send during a turn goes into the running turn. The button reads
  **Queue** while a question card or approval is open, the turn is compacting
  or a tool call is running.
- <kbd>Added in 0.9.3</kbd> Background agents and detached shells in the composer's
  [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel), each with a working
  **Stop**. **Stop** on the reply ends only the reply; background agents keep
  running under their own **Stop**.
- <kbd>Added in 0.9.3</kbd> Multi-select questions: the model can mark a question as
  multi-select, and choice cards have a **Select several** switch. A card waits
  8 hours for an answer.
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool) as a tool. For
  [`preview`](https://github.com/oar-sh/oar/wiki/preview) the agent is told how to
  call the relay's preview API.
- Native plan and autopilot modes: *plan* refuses anything not read-only, *ask*
  asks before each such action. See [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes).
- Compaction in the background at 80% of the context window, and a blocking
  one at 95%. See [Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation).
- A silence watch that fails a turn after 120 s of silence, 300 s during a
  model request and 30 minutes during a tool. See
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).
- **Last SDK worker turn** on the Copilot card in **Check Usage**.

The worker has no terminal (TUI) view and no built-in Copilot CLI slash
commands. Its output goes to its `worker-<session>.log` in the
[log folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs).

<a id="settings"></a>

## Settings

**Settings → Providers → Copilot** holds <kbd>Added in 0.9.30</kbd> **Enable GitHub
Copilot** (see [Switching Copilot on and off](#switch)) and the **GitHub
Copilot CLI** row, see
[Installing and updating the CLI from Settings](#install). Before 0.9.28 it also
had the **Copilot engine** select and **Save Copilot settings**; see
[Removed in 0.9.28](#removed).

Other settings that touch Copilot sessions live elsewhere:

| Setting | Default | Effect on Copilot |
|---|---|---|
| [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Background-tasks#timeout) | 4 h | How long background agents and detached shells alone may keep a session running after its reply. Then they are stopped. 0 means no limit; the largest value is 10 h. |
| [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings#general) | 60 min | The longest one turn may run before the relay requeues it. |

<a id="models"></a>

## Models

The relay reads the model list from the installed Copilot CLI runtime a few
seconds after it starts. Each model
shows the reasoning efforts and the context window the runtime reports. The
list starts with `auto`, then groups models by vendor (OpenAI, Anthropic,
Google, xAI, Microsoft, Azure OpenAI, Moonshot AI, then others alphabetically),
newest version first.

Until the first discovery, a new relay offers `gpt-5.4`, `gpt-5.4-mini` (the
default), `gpt-5.3-codex`, `claude-sonnet-4.6` and `claude-haiku-4.5`.

<kbd>Added in 0.9.25</kbd> The runtime also lists image models, `gpt-image-*` and
`dall-e-*`, which it cannot run. They are left out of Copilot's list, and a
Copilot chat started on one, or switched to one, is refused with
`"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for
it.` Pictures are made in an [OpenAI Image chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image).

Use [**🤗 Select Models → Copilot**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models) in a conversation's `︙` menu to choose which
models appear in the composer, then **💾 Save enabled models**. **Refresh**
reads the list again. If the list looks old, press **Refresh**.

<a id="usage"></a>

## Usage

- **Under a reply**, a Copilot turn shows what it used: `+N` for the credits,
  with the share of your monthly plan in brackets, and `month N% left`. A
  `stale` tag means the numbers could not be refreshed for that turn. Only
  Copilot turns get this line; other providers, OpenAI included, do not use
  Copilot credits.
- **In the header**, a session line adds up the conversation, for example
  `Session: 1.25 AIC used`.
- **In Check Usage**, open [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#copilot) in the `︙` menu and pick the
  Copilot tab for the live quota (AI credits or premium requests, chat and
  plan). It adds **Last SDK worker turn**: the credits that
  turn actually spent, its tokens and model calls. These are one turn's numbers,
  not a running total, and the section disappears after seven days.
- <kbd>Added in 0.9.20</kbd> **Tokens.** The Copilot tab also has the [Tokens sections](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens)
  every tab has: this relay's Copilot turns by today, this month and all time,
  and by model, with cache writes and cache reads apart. Turns on your own
  OpenAI key are a group of their own, **Tokens — own OpenAI key**.
- <kbd>Added in 0.9.28</kbd> **Charts.** Copilot reports no cost per turn, so the tab's
  [charts](https://github.com/oar-sh/oar/wiki/Check-Usage#charts) show **Daily tokens** and **Where
  the tokens go**, with a second pair for your own OpenAI key.

The Copilot card reads your account through `gh`. If you do not use `gh`, set
`GH_TOKEN` or `GITHUB_TOKEN` in the relay's environment.

<a id="import"></a>

## Importing sessions you already have

When the relay starts, it imports the Copilot sessions stored on the host, so
they appear in [your list](https://github.com/oar-sh/oar/wiki/The-conversation-list#import) with their history. It reads them through the
installed Copilot runtime. If the runtime is not available, the import is
reported as failed. The relay does not guess from the files. <kbd>Added in 0.9.30</kbd>
While Copilot is switched off, nothing is imported.

Deleting such a session only hides it: the Copilot CLI's own session stays,
because the relay never ran it.

<kbd>Added in 0.9.28</kbd> Deleting a Copilot, OpenAI or OpenAI Image conversation the
relay ran deletes its Copilot CLI session too, once. When that fails, the
conversation is deleted all the same, the relay log says *[delete] Copilot
session … was not deleted: …*, and the session's state stays under
`~/.copilot/session-state/`. Nothing retries it.

<a id="environment"></a>

## Environment variables

Set these in the environment of the relay process, then restart the relay.

| Variable | What it does |
|---|---|
| `COPILOT_SDK_PATH` | The Copilot CLI runtime's `copilot-sdk` directory, instead of the newest one in the package cache |
| `COPILOT_PKG_DIR` | An extra package cache to search for the runtime |
| `GH_TOKEN`, `GITHUB_TOKEN` | A GitHub token for the Copilot card in **Check Usage**, instead of `gh auth token` |

<a id="limits"></a>

## Limits

- There is no terminal to attach to.
- The relay gives a turn 2 minutes of silence with nothing
  running, 5 minutes during a model request and 30 minutes while a tool runs
  before it fails the turn. A turn that waits on a question card is never
  treated as stuck. The windows are in
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).
- An OpenAI conversation on your own key runs on the same worker, but spends
  your key, so its turns carry no Copilot usage line.

<a id="removed"></a>

## Removed in 0.9.28

- **The Extension engine** and the **Copilot engine** select with **Save
  Copilot settings**. Copilot runs on the worker described above only. A relay
  that was set to Extension runs on it and says so once in its log at start.
  A Copilot CLI session of the old engine that still runs after the update is
  handed no further turn; it is stopped when its conversation gets its next
  turn. A page loaded before the update still shows the select until it
  reloads, and changing it shows *Failed to update Copilot settings*.
- **The fallback to the Extension engine** when the SDK is not found. Such a
  relay has no Copilot until the CLI is installed and run once.
- **`oar copilot`**, the Copilot terminal session with the relay attached.
  Start the relay with `oar start` or the service; see
  [`oar copilot`](https://github.com/oar-sh/oar/wiki/The-oar-command#copilot).
- **The terminal view of a Copilot session** and **🖥️ Inspect tmux console**;
  see [The tmux console](https://github.com/oar-sh/oar/wiki/The-conversation-menu#tmux).
- **Copilot CLI slash commands** in the composer, and attaching a Copilot CLI
  session of your own to a conversation.

<a id="troubleshooting"></a>

## If it does not work

| What happens | Why, and what to do |
|---|---|
| A Copilot, OpenAI or OpenAI Image chat fails with *Copilot SDK not found* | The relay found no Copilot CLI runtime in the folders the message lists. **Install** or **Update** in [**Settings → Providers → Copilot**](#install), which also runs the CLI once, or install it with npm and run `copilot --version`. Then send again; no relay restart is needed. |
| <kbd>Added in 0.9.33</kbd> A turn fails with *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* | The Copilot CLI on the relay host is older than 1.0.113. Update it ([**Update**](#install) in Settings, or `copilot update`), then send again. See [What you need](#needs). |
| Chats fail right after a Copilot CLI update | The SDK runs the CLI's runtime on the relay's own Node.js. Check that it is as new as that CLI release needs. |
| **Install** fails with *did not check the download against its checksum file* or *neither sha256sum nor shasum is installed* | The relay installs only a download the script checked. Install `sha256sum` (coreutils) or `shasum` on the relay host, or try again when GitHub answers. An earlier `copilot` is left as it was. |
| The reply says the Copilot runtime could not authenticate | Run `copilot` on the relay host, sign in, and send the message again. |
| The reply says GitHub Copilot has no AI credits left for this billing window | The plan is used up. Open **Check Usage** for the reset time and retry after it, or switch the conversation to another provider. The relay does not retry this. |
| <kbd>Added in 0.9.30</kbd> A Copilot chat says *Copilot is switched off on this relay* | Copilot's switch is off. Switch it on in [**Settings → Providers → Copilot**](#switch) and send the message again. On a new relay Copilot starts off when the CLI was not installed, or had not run once, at the first start. |
| <kbd>Added in 0.9.30</kbd> Copilot is missing from **New Chat** | Copilot is switched off; see [Switching Copilot on and off](#switch). |
| `oar copilot` says the command was removed | Copilot runs in the relay's web page. Start the relay with `oar start`. |
| The model list is old or wrong | **🤗 Select Models → Refresh**. |
| No usage line under a reply | Only Copilot turns record it. |

Agent sessions, relay modes and other behavior that does not depend on the
provider work as described on the pages for
[sessions](https://github.com/oar-sh/oar/wiki/Sessions) and [agents together](https://github.com/oar-sh/oar/wiki/Agents-working-together).

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/github-copilot/">oar.sh/docs/providers/github-copilot/</a>. Changes made here are overwritten.</sub>
