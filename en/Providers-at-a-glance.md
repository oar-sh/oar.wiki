<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A provider is the agent behind a conversation. OAR runs eight of them: GitHub
Copilot, OpenAI with your own key (with OpenAI Image), Claude, Claude API,
Claude Cloud, Cursor, Grok and DeepSeek. They share the same chat, queue, history and file browser. What
differs is where the agent runs, what it needs from you, and which features it
supports. This page puts the providers side by side.

<a id="providers"></a>

## The providers

**GitHub Copilot.** <kbd>Added in 0.9.30</kbd> Switched on and off like the others: a
relay that was in use keeps it on, and a new relay starts with it on only when
the Copilot CLI is installed and has run once. The agent runs on the
relay's machine, in a headless worker per conversation on the SDK that comes
with the Copilot CLI, and uses the CLI's login there. <kbd>Added in 0.9.28</kbd> The
**Copilot** sub-tab can install and update the CLI. Before 0.9.28 Copilot could
also run on an Extension engine, chosen on that sub-tab; it was removed. See
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot).

**OpenAI (BYOK).** The Copilot agent pointed at an OpenAI-compatible endpoint
with your own API key. It needs the key, and takes an optional
base URL, all on the **OpenAI** sub-tab. It runs on the Copilot worker, so the
Copilot CLI must be installed on the relay's machine and run once. See
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image).

**OpenAI Image (BYOK).** A chat whose replies are images. No agent runs: the
relay calls the OpenAI Images API itself, with the same key. Its worker is the
Copilot one too, so it needs the Copilot CLI installed as well. Under a
generated image, [**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-edit)
iterates on it.

**Claude.** The Claude Agent SDK, in a worker per conversation on the relay's
machine. It uses the Claude login there, which you can switch on the **Claude**
sub-tab, so there is no key to enter. Switch it on with **Enable Claude for New
Chat model selection**. See [Claude](https://github.com/oar-sh/oar/wiki/Claude).

**[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API)** <kbd>Added in 0.9.18</kbd>**.** The same
Claude agent, billed to a Claude Console API key instead of your subscription.
Paste the key into the **Claude API** sub-tab. A Claude chat can move between
the subscription and the key between turns, and an optional monthly cap stops
spending on the key.

**Claude Cloud** <kbd>Added in 0.9.7</kbd>**.** Experimental and off by default. Claude Code
runs in a sandbox at Anthropic, on its own clone of a GitHub repository, and
results come back as branches. Nothing on your machine is visible to it. It
needs the relay machine's Claude login (a claude.ai account) with GitHub
connected, and it is billed to that account. Switch it on with **Enable Claude
Cloud for New Chat**. See [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud).

**[Cursor](https://github.com/oar-sh/oar/wiki/Cursor).** The Cursor Agent SDK, in a worker per conversation on the relay's
machine. It needs your Cursor API key, pasted into the **Cursor** sub-tab, and
**Enable Cursor for New Chat model selection**.

**[Grok](https://github.com/oar-sh/oar/wiki/Grok).** The Grok CLI, driven on the relay's machine with the account the CLI
is signed in to. You can sign in and out from the **Grok** sub-tab, or <kbd>Added in 0.9.41</kbd> save an xAI API
key there. Switch it on
with **Enable Grok for New Chat model selection**.

**[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek)** <kbd>Added in 0.9.17</kbd>**.** Claude Code on the
relay's machine, pointed at DeepSeek's Anthropic-compatible API with your
DeepSeek API key, so it has the Claude features below. It needs no Claude login
and no CLI of its own: paste the key into the **DeepSeek** sub-tab. Turns are
billed to the DeepSeek account.

<a id="sdk-contacts"></a>

## What the agent SDKs contact

OAR itself sends nothing anywhere but the update check, which is off until you
switch it on; see [What leaves your machine](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not#leaves).
The three agent SDKs OAR runs, and the CLIs that come with them, talk to
their own services from the relay's machine whenever a chat of theirs runs:

- **Copilot** (the Copilot CLI and the SDK that comes with it): GitHub's
  Copilot service, on the Copilot CLI's login on the relay's machine. OpenAI
  (BYOK) chats run the same runtime against the OpenAI-compatible endpoint you
  set.
- **Claude, Claude API and DeepSeek** (`@anthropic-ai/claude-agent-sdk`, which
  brings Claude Code): Anthropic's API, on the machine's Claude login or on the
  Claude API key; DeepSeek chats on DeepSeek's endpoint instead. In Claude and
  Claude API chats, Claude Code also makes its own calls to Anthropic, for
  update checks, telemetry and error reports, as it does anywhere. A DeepSeek
  chat switches those off; see [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek).
- **Cursor** (`@cursor/sdk`): Cursor's backend, `api2.cursor.sh`, on your
  Cursor API key. The agent runs there, and its tools run on the relay's
  machine through the SDK. The SDK carries Statsig's JavaScript client, a
  dependency it pins, to read feature flags. In the version OAR ships, that
  client starts with its event logging off and its own network traffic
  blocked, and takes its flags from Cursor's backend. Package scanners still
  list it as telemetry. There is no setting to leave it out short of not
  using Cursor.

<kbd>Added in 0.9.24</kbd> None of them comes in OAR's package. The Copilot CLI is yours
to install, and the relay downloads the Claude and Cursor SDKs from npm only
for a provider you set up or use; see
[Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks).

<a id="switching-on"></a>

## Switching providers on

Open [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings#providers). The tab has one sub-tab per provider, in this
order: **Copilot**, **OpenAI**, **Claude**, **Claude API**, **Claude Cloud**,
**Grok**, **Cursor**, **DeepSeek**. Each holds that provider's settings, login and the switch that
offers it in **New Chat**. OpenAI and OpenAI Image share the **OpenAI** sub-tab.

Each conversation uses one provider. You choose it when you start the
conversation, and it stays with it after the first message. The composer's
label shows **🔒**, its settings say which provider it is and offer only that
provider's models. To use another
provider, start another conversation. <kbd>Added in 0.9.18</kbd> The one exception: a
Claude chat can [switch between the subscription and the Claude API
key](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) and keep its session. See
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider).

<kbd>Added in 0.9.30</kbd> Switching a provider off, or removing its key, moves no
conversation to another provider. Switching a provider off takes it out of
**New Chat**; removing a key does that too. A conversation that has not sent a message yet keeps its provider, and its
first message then goes as in a started chat of that provider. See
[A provider that is switched off](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#switched-off).
Before 0.9.30 such conversations moved to Copilot.

<a id="matrix"></a>

## What each provider can do

OpenAI (BYOK) is the Copilot agent, so it has the Copilot column. OpenAI Image
is not in the table: see the section after the notes.

Claude API is the Claude agent on another bill, so it has the Claude column,
with two differences: no usage-limit pause, and its own card in Check Usage.

| | Copilot | Claude | Claude Cloud | Cursor | Grok | DeepSeek |
|---|---|---|---|---|---|---|
| Steering a running turn | Yes | Yes | No | No | No | Yes |
| Question cards | Yes | Yes | Yes | Yes | No | Yes |
| Multi-select questions | Yes | Yes | Yes | Yes | No | Yes |
| Plan board | Yes | Yes | No | Yes | Yes | Yes |
| Background tasks panel | Yes | Yes | No | No | Yes | Yes |
| Sub-agent viewer | Partial | Yes | Partial | Partial | Partial | Yes |
| Relay modes | Yes | Yes | No | Yes | Prompt only | Yes |
| Attachments | Yes | Yes | Images only | Yes | Paths only | Yes |
| Told to embed media in replies | Yes | Yes | No | Yes | Yes | Yes |
| Context window display | Yes | Yes | Yes | Yes | Yes | Yes |
| Card in Check Usage | Yes | Yes | Yes | Yes | Yes | Yes |
| Automatic compaction | Yes | Yes | Line only | Not shown | Not shown | Yes |
| `relay_tool` | Yes | Yes | No | Yes | Yes | Yes |
| `preview` | API only | Yes | No | Yes | Yes | Yes |
| Working folder and file browser | Yes | Yes | No | Yes | Yes | Yes |
| Resuming after a restart | Yes | Yes | Yes | Yes | Yes | Yes |

Notes on the table:

- **Steering.** On the *Yes* providers, a message sent during a turn goes into
  that turn and the send button reads **Steer**. On the others the message
  waits behind the turn and the button reads **Queue**. See
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue) and
  [While a turn runs](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending).
- **Plan board.** The **Plan ready for review** board appears when an agent
  finishes a plan in *plan* mode. On Copilot it also appears in
  *ask* when nothing was approved in the turn. Of its buttons, **Implement in
  autopilot** switches the conversation to *autopilot*, **Stop here and prompt
  myself** to *agent*, and **Stop here** leaves the mode unchanged. A Claude
  Cloud chat has no relay modes, so it has no plan board. See
  [The plan board](https://github.com/oar-sh/oar/wiki/The-plan-board).
- **Background tasks panel.** The composer's [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel) lists work that outlives
  the reply that started it. A Claude Cloud agent can have background work, and
  its results arrive as continuation replies, but there is no panel.
  <kbd>Added in 0.9.12</kbd> A shell command's row opens its [console](https://github.com/oar-sh/oar/wiki/Background-tasks#console). Grok's panel lists
  its terminals that run longer than two seconds.
- **Sub-agent viewer.** It [opens a sub-agent's](https://github.com/oar-sh/oar/wiki/Sub-agents#viewer) thoughts, tool calls and reply.
  Claude and DeepSeek record everything. On the other providers it shows what
  the provider reports, so the record can have gaps. A Claude Cloud sub-agent's
  own reply text is not published. Stopping a single sub-agent works for
  backgrounded ones on Claude and DeepSeek and for background tasks on
  Copilot.
  Elsewhere you stop the whole turn.
- **Relay modes.** *Prompt only* means the mode reaches the agent as an
  instruction and nothing enforces it. *Yes* on Claude, DeepSeek and Cursor
  means *plan* is the SDK's own plan mode; the other modes are instructions. How each
  provider carries a mode out is on
  [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#by-provider).
- **Attachments.** Claude Cloud takes only images (JPEG, PNG, GIF or WebP, up
  to 5 MB each) and refuses a turn with any other attachment. On Grok, files
  reach the agent as paths in the message text, not as content. On Copilot,
  Claude and Cursor, images up to 5 MB are sent inline and other
  files are passed as references or paths for the agent to read. DeepSeek does
  the same on DeepSeek Flash; DeepSeek V4 Pro takes no images and gets them as
  paths.
- **Told to embed media in replies.** Agents are told they can [show a picture,
  video or audio file inline](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#media-in-replies) by writing its absolute path as a Markdown image.
  Claude Cloud gets no such instruction.
- **Context window display.** The [**🧠** button](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) shows how much of the window is
  used. Claude and DeepSeek show exact categories. Copilot shows a coarser
  split. A Claude
  Cloud chat reports one figure after each turn, without categories.
- **Card in Check Usage.** [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage) has one tab per provider that
  reports usage. OpenAI (BYOK) has no tab of its own: from an OpenAI chat the
  dialog opens on the first tab. Cursor's figures are estimates against
  allowances you enter. Grok shows the live plan usage when the account
  reports it, plus an estimate if you enter a monthly budget. Claude Cloud
  shows the account's cloud credit. DeepSeek shows the account's balance and
  an estimate of this relay's DeepSeek spend, see
  [DeepSeek's usage card](https://github.com/oar-sh/oar/wiki/DeepSeek#usage-card). Claude API
  shows an estimate of this relay's spend on the key, see [Claude API's usage
  card](https://github.com/oar-sh/oar/wiki/Claude-API#usage-card). Per-reply
  usage lines exist only for Copilot.
- **Automatic compaction.** *Yes* on Claude and DeepSeek means an auto-compact
  window you can set; DeepSeek compacts at 400K unless you set one. On
  Copilot, activity lines show it. *Line
  only* means Claude Cloud shows a line when the session reports one. *Not
  shown* means OAR neither triggers nor marks a compaction. `/compact` works
  the same on every provider. See
  [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#by-provider).
- **`relay_tool` and `preview`.** These are OAR's own
  [agent tools](https://github.com/oar-sh/oar/wiki/Agent-tools). On Copilot the
  agent has no `preview` tool and is told how to call the relay's preview API
  instead. See
  [Agent tools → By provider](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider).
  Typing [`/preview`](https://github.com/oar-sh/oar/wiki/Previews#command) in the composer works with every provider.
- **Working folder and file browser.** A Claude Cloud agent works on a clone
  in a sandbox, so there is no working directory to change and no session
  folder to [browse](https://github.com/oar-sh/oar/wiki/The-file-browser). Its **Repository** and **Branch** take the folder's place.
- **Resuming after a restart.** What each provider resumes is on
  [Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#by-provider).

<a id="openai-image"></a>

### OpenAI Image

An image chat has none of the agent features above. The relay generates the
images, so there are no agent tools, no relay modes (they have no effect), no
plan board and no background tasks. **New Chat** asks for **Quality** and
**Size** where other providers ask for reasoning effort.

<a id="cli"></a>

## Installing or updating a provider's CLI

Some providers run a command-line program on the relay's machine. If it is
missing, a turn would otherwise fail and leave you needing a shell on that
machine. The **Copilot**, **Claude** and **Grok** sub-tabs therefore have a CLI
row at the top that shows the installed version and where it is. The rows are
named **GitHub Copilot CLI**, **Claude Code CLI** and **Grok CLI**. Cursor has
no row, because it needs no CLI. DeepSeek and Claude API have none either:
they run the Claude Code build of the Agent SDK, or the one the **Claude Code
CLI** row installed.

| CLI | Buttons |
|---|---|
| **Grok CLI** | **Install** when it is missing, **Update** when it is there |
| **Claude Code CLI** | **Install**, **Update**, and **Switch to native installer** |
| **GitHub Copilot CLI** | <kbd>Added in 0.9.28</kbd> **Install** when it is missing, **Update** when it is there. Before 0.9.28 the row had no buttons. See [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install) |

What the buttons do:

- **Install** and **Update** ask you to confirm first. The confirmation names
  the exact command and the folder it writes into. The commands are the
  vendors' own install one-liners and their own `update` commands, fixed in the
  relay: nothing you type reaches a shell. They run on the relay's machine as
  the relay's user, never with `sudo`.
- The output streams into the panel as it happens. Closing the dialog or
  watching from another device does not lose it. Only one install runs at a
  time on a relay.
- When it finishes, the relay finds the program and uses it for new sessions
  without a restart. Sessions that were already running keep the program they
  started with.
- <kbd>Added in 0.9.28</kbd> For Copilot, **Install** runs GitHub's install script on
  Linux and macOS and installs only a download the script checked against the
  release's checksum file; on Windows it runs `npm install -g
  @github/copilot`. The relay then runs `copilot --version` once, because the
  SDK Copilot chats run on exists only after the CLI's first run. You still
  sign in once in a terminal on the relay's machine with `copilot`.
- **Switch to native installer** appears for Claude only when `claude doctor`
  reports that an npm install sits in a folder the relay's user cannot write
  to. It runs `claude install`. The npm copy stays where it is.

<a id="failure-buttons"></a>

## Buttons on failure replies

When a turn fails for one of a few known reasons, the failure reply carries
buttons that go straight to the fix:

| The reply says | Buttons |
|---|---|
| The Grok CLI is missing | **Install Grok CLI** (opens the same confirmation as the sub-tab), **Grok settings** |
| Grok is not signed in | **Sign in to Grok**, **Grok settings** |
| Claude is not signed in, or the Claude account refused the turn (billing, organization not allowed, account on hold, verification required, no access) | **Claude settings** |
| DeepSeek refused the turn for the balance (`relay.deepseek-balance`) | **Top up DeepSeek**, **DeepSeek settings** |
| DeepSeek did not accept the API key (`relay.deepseek-api-key`) | **DeepSeek settings** |
| <kbd>Added in 0.9.18</kbd> A Claude API turn did not run: no key, Claude API off, or the monthly cap reached (`relay.claude-api-not-configured`, `relay.claude-api-cap-reached`) | **Claude API settings**, **Switch to subscription** |
| <kbd>Added in 0.9.18</kbd> Anthropic refused a Claude API turn: the key, the credit, billing, a spend or rate limit | **Claude API settings**, **Add funds**, **Console billing** or **Console limits**, as fits; see [Claude API's error codes](https://github.com/oar-sh/oar/wiki/Claude-API#errors) |

**Grok settings**, **Claude settings** and **DeepSeek settings** open the
matching sub-tab under **Settings → Providers**. **Top up DeepSeek** opens
DeepSeek's top-up page; see [DeepSeek's error codes](https://github.com/oar-sh/oar/wiki/DeepSeek#errors). For Claude, that is where [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude#relogin) and the account
shown there are. Other failures have no button.

<a id="choosing"></a>

## Choosing a provider

- Pick **Claude Cloud** when the agent should work on a GitHub repository
  without touching your machine. It sees only what is pushed, and its results
  come back as branches.
- Pick **Claude API** to run Claude chats on a Console key, billed per token,
  or to carry on a Claude chat on the key when the subscription's usage limit
  is reached.
- Pick **Claude**, **Claude API**, **DeepSeek** or **GitHub Copilot** when you want to
  steer a turn that is running and watch background tasks in the task panel.
- **Grok** has no question cards: an agent that needs an answer asks in its
  reply text.
- Pick **OpenAI Image** to make or edit pictures.
- Pick **OpenAI (BYOK)** to run the Copilot agent against your own
  OpenAI-compatible endpoint and key.
- Pick **Cursor** to use your Cursor account's models. It needs an API key and
  no CLI.
- Pick **DeepSeek** to run Claude Code's agent on DeepSeek's models, paid from
  a DeepSeek balance. Its thinking cannot be switched off.
- **Claude**, **Claude API** and **DeepSeek** are the only providers with an
  auto-compact window setting and the full record of a sub-agent.

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/overview/">oar.sh/docs/providers/overview/</a>. Changes made here are overwritten.</sub>
