<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Cursor-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Cursor-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The Cursor provider runs Cursor's agent on the relay's machine, through the
Cursor Agent SDK. OAR starts one worker process per conversation. The agent
works in the conversation's working folder, with your Cursor account's models.
Unlike Claude, it does not use a login on the machine: you give OAR a Cursor
API key.

This page covers what is particular to Cursor. The chat, the queue and the file
browser work as for every provider; see
[Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) for how Cursor compares.

<a id="need"></a>

## What you need

- A Cursor API key. You paste it into OAR once; see
  [Switching it on](#setup).
- Nothing to install yourself. Cursor needs no CLI and no Cursor app on the
  machine, so the **Cursor** sub-tab has no CLI row. <kbd>Added in 0.9.24</kbd> The
  relay downloads the Cursor SDK, 40–50 MB, when you save a key or switch
  Cursor on, at the first Cursor chat, and at a start of the relay while
  Cursor is in use. A first chat opens at once and runs when the download is
  done. The **Cursor SDK** row at the top of the sub-tab shows its state. The
  SDK has no build for Windows on arm64, Android under Termux, 32-bit ARM and
  FreeBSD; there Cursor chats are not available. See
  [Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks).

Where things live:

| What | Where |
|---|---|
| The agent | A worker process on the relay's machine, one per conversation, in the conversation's working folder. |
| The API key | In the relay's [database](https://github.com/oar-sh/oar/wiki/Files-and-folders#database) on that machine. The panel never shows it again, and it is not sent to browsers. |
| The agent's own state | A folder per conversation, created on the conversation's first turn. **Session** in the [file browser](https://github.com/oar-sh/oar/wiki/The-file-browser#drives) opens it. |

By default the state folders are under `cursor-agents` in the relay's data
folder: `~/.oar/data/cursor-agents` (`%APPDATA%\oar\data\cursor-agents` on
Windows) on a global install, `server/data/cursor-agents` in a git checkout.
<kbd>Added in 0.9.14</kbd> Before 0.9.14 a global install kept them inside the package
folder, which an update replaces, so a conversation could lose its agent; a
conversation whose folder is still there keeps using it.
`CURSOR_AGENT_STORE_DIR` moves them; see [Environment variables](#env).

<a id="setup"></a>

## Switching it on

Open [**Settings → Providers → Cursor**](https://github.com/oar-sh/oar/wiki/Settings#cursor). The panel is headed **Cursor SDK**.

| Control | Default | What it does |
|---|---|---|
| **Enable Cursor for New Chat model selection** | on once a key is saved | Offers Cursor in **New Chat**. It cannot be ticked before a key is saved. |
| **Cursor API key** (the field shows `Cursor API key…`) | empty | Your key. Once saved, the field reads `Saved API key (enter to replace)`. Leave it empty to keep the saved key. |
| **Save Cursor settings** | | Saves the key. A new key switches Cursor on the first time. |
| **Remove saved key** | | Asks to confirm, then deletes the key and the discovered models, and switches Cursor off. <kbd>Added in 0.9.24</kbd> Which models were on is kept: a key added again finds them as they were. |

<kbd>Added in 0.9.43</kbd> There is no **Cursor model ID** any more: a chat starts on the
model it names. Before 0.9.43 it set the default model, `composer-2.5`.

The status line under the fields says where you are:

| Status | Meaning |
|---|---|
| `Not configured. New conversations use GitHub Copilot.` | No key is saved. |
| `API key saved but currently disabled. Enable it to allow Cursor selection in New Chat.` | A key is saved and the switch is off. |
| `Cursor is enabled. Select Cursor in New Chat to use it.` | Ready. |

What saving does:

- **Model discovery.** When Cursor is switched on and you save a new key, or
  switch it on again, OAR asks Cursor for the models your
  key can use, and for each model's reasoning options. The request gives up
  after 20 seconds. A failure shows as a warning in the notice, for example
  `Cursor model discovery failed: …`. <kbd>Added in 0.9.43</kbd> Discovery adds no default
  model to the list; before 0.9.43, until a discovery succeeded, the list held
  only the default model.
- **Changing the key.** Saving a new key clears the discovered models and, if
  Cursor is on, runs discovery again. When a key was already saved, the relay
  also stops every Cursor worker, including one in the middle of a turn, so
  save a new key between turns. The workers start again with the new key on
  the next message.
- **Removing the key** is refused while any Cursor conversation has sent a
  message or has messages queued: `Cannot remove Cursor API key while N active
  Cursor conversation(s) still exist. Disable Cursor for new conversations
  instead.` So no running turn is affected by a removal. Switch Cursor off
  instead. <kbd>Added in 0.9.30</kbd> When the removal goes through, conversations that
  have not sent a message yet keep Cursor, and their first message fails at
  the worker until a key is saved again; before 0.9.30 they moved to Copilot.
  Switching Cursor off does not move them either.

Then start a conversation as usual: in **New Chat**, pick the provider
**Cursor SDK**. See
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider).

<a id="models"></a>

## Models and effort

**Where the list comes from.** From Cursor itself, through your key, at the
moments listed above. [**🤗 Select Models → Cursor SDK**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models) chooses which of them
the composer offers; **💾 Save enabled models** keeps the choice, and
**Refresh** runs discovery again. <kbd>Added in 0.9.24</kbd> Each model keeps the state
you gave it. A model found later is on or off as **Turn new models on
automatically** says. <kbd>Added in 0.9.43</kbd> Unticking every model leaves none on.
See [Remembered per model](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#remembered).
Before 0.9.43 the model in **Cursor model ID** was always offered.

**Per message.** A conversation can change model and effort from one message to
the next; Cursor model IDs are used as Cursor spells them. An ID that is not
among the models offered to you (the enabled ones, plus the conversation's
own model) is refused with `Cursor model "…" is not
available`.

**Effort.** The effort choices come from the model, as it lists them. OAR knows
these levels: `none`, `low`, `medium`, `high`, `xhigh` and `max`. Cursor's
`extra-high` appears as `xhigh`. A level OAR does not know is not offered.

- `none` is always in the list. If the model can switch reasoning off, `none`
  does that. If it cannot, the composer shows the entry as **default**, and the
  model runs as it normally does.
- A model that lists no effort has only `none`, shown as **default**.
- On a model that has a thinking switch, choosing a level turns thinking on and
  `none` turns it off.

**Sub-agents on other models.** Cursor's built-in sub-agent menu offers only a
couple of models. OAR therefore declares one sub-agent per model you have
enabled in **Select Models**, so the agent can hand a task to, say, a Grok or
GPT model. Names use dashes (`grok-4.5` becomes `grok-4-5`). A sub-agent runs
its model's default variant: it cannot be given an effort. Changing the
selection takes effect on the next message.

<a id="features"></a>

## How OAR's features work on Cursor

| Feature | On Cursor |
|---|---|
| Relay modes | *plan* runs in the SDK's own plan mode. *agent* is the normal mode. *ask* and *autopilot* put a `[Relay mode: …]` line in front of your message when the mode changes. See [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#cursor). |
| Question cards | Through OAR's own `ask_user` tool, which the agent is told is the only way to ask you anything. Up to 4 questions, 2 to 6 options each, optional multi-select. A question written as plain reply text does not become a card. See [`ask_user`](https://github.com/oar-sh/oar/wiki/ask_user#cursor). |
| Plan board | Cursor has no exit-plan step. In *plan* mode, when the final reply has at least two bullet or numbered lines, OAR shows **Plan ready for review** with **Implement in autopilot**, **Stop here and prompt myself** and **Stop here**. A plan written as prose gets no board. |
| Steering and queueing | No steering. A message sent during a turn waits behind it, and the send button reads [**Queue**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#held). See [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue). **Stop** ends the running turn, also while the agent waits for your answer to a question. |
| Background tasks | No [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel). When the agent starts background work, an activity line reads `Background task <status>: …`. |
| Sub-agents | Each shows as a sub-agent with its start and end, and its text, thoughts and tool calls appear in the [viewer](https://github.com/oar-sh/oar/wiki/Sub-agents#viewer). One level only: a sub-agent's own sub-agents are not shown. **Stop** ends the whole turn, not one sub-agent. |
| Attachments | Images up to 5 MB go to the agent inside the message. Larger images and other files are given as a path in the message for the agent to read. |
| Context display | The [**🧠** button](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) shows a total and a percentage of the model's window, with no categories. When a turn made several model calls, the figure is an estimate and says so. The window comes from the model's listing, or from a built-in table when the listing has none. |
| Compaction | OAR neither sets nor shows an automatic compaction. [`/compact`](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#manual) works as on every provider. See [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#by-provider). |
| Resuming | The relay stores the Cursor agent's ID and resumes that agent after a restart or after the worker's handle was closed. If the agent cannot be resumed, a new one is created. See [Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#by-provider). |
| Agent tools | `preview` and `relay_tool` are given to the agent as tools. `relay_tool` is there only when the relay has paired relays or agent sessions are switched on. See [Agent tools](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider) and [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions). |

Cursor's own project rules, sub-agent files and MCP servers in the working
folder's `.cursor` folder are not loaded. OAR defines the agent's tools and
sub-agents itself.

<a id="idle"></a>

### A long-idle agent

A Cursor agent that has not been used for 30 minutes is closed and reopened on
the next message, because its sign-in goes stale after a few idle hours. You do
not see this. If the sign-in has gone stale anyway, OAR rebuilds the agent and
sends the message again, up to twice, and adds the activity line `Cursor
session re-authenticated; retrying this message on a fresh agent handle.` A
third failure ends the turn with the sign-in message in
[If it does not work](#troubleshooting).

<a id="usage"></a>

## Usage

Cursor turns have no usage line under the reply. [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#cursor) has a
**Cursor** card. While Cursor is off it reads `Cursor is not enabled in
provider settings.` Its figures come from two sources, and the card says which
one it used.

<kbd>Added in 0.9.20</kbd> The card also has the [Tokens sections](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens) every tab has: this relay's Cursor turns by today, this month and all time, and by model, with cache writes and cache reads apart.

**Spend from OAR, an estimate.** After each turn OAR reads the agent's billed
spend from Cursor and books the increase to the current billing cycle. It
files each turn under the pool of the model that ran it:

| Pool | Models |
|---|---|
| **Cursor Models** | Names that start with `composer`, `cursor-`, `cheetah` or `sonic`, or contain `grok`. |
| **Other Models** | Names that contain `claude`, `sonnet`, `opus`, `haiku`, `fable`, `codex`, `gemini`, `deepseek`, `kimi`, `qwen`, `llama`, `mistral` or `minimax`, or start with `gpt`, `glm`, or `o` and a digit. |
| **Unclassified** | `auto`, `cost`, `balance`, `intelligence`, any name containing `router`, and every name that fits neither pool above. Shown only when there is spend, with a note that Cursor does not say which pool served it. |

Matching ignores case, and the router names are checked first.

Cursor does not tell the SDK what your plan includes. You enter that:

| Control | Default | What it does |
|---|---|---|
| **Cursor Models pool (USD)** | empty | The monthly allowance of that pool. An empty field clears it, and the card shows spend only. |
| **Other Models pool (USD)** | empty | The same for the other pool. |
| **Billing resets on day of month** | `1` | The day the cycle restarts, 1 to 31. In a month with fewer days, the last day of the month is used. |
| **Save allowances** | | Saves the three fields. |
| **Reset tracked spend** | | Asks to confirm, saves the three fields, then clears the current cycle's totals. Use it after changing plan or account. OAR starts counting from the agent's current totals, so past spend is not counted twice. |

The meters measure the raw model cost against your allowance. The card also
lists what Cursor actually charged, which is often zero for plan-included use.
All of these figures are estimates. A cost that Cursor reports late is booked
with the turn that sees it. Cursor's own Spending dashboard is the
authoritative source, and the card links to it.

**Live plan bars, from the dashboard.** With a dashboard session token, the
card adds *Plan usage (total)*, *Auto + Composer* and *API* bars read live from
Cursor's dashboard, the plan name, the included and on-demand spend, and the
cycle's real dates. The local pool meters then move back to secondary. The
token is a session cookie, not the API key, and the API key cannot read these
figures.

| Control | What it does |
|---|---|
| **Dashboard session token (live plan bars)** | The `WorkosCursorSessionToken` cookie value from a logged-in cursor.com tab (in the browser's developer tools under Application → Cookies). |
| **Save token** | Saves it. The field takes no spaces and at most 8192 characters. |
| **Remove** | Asks to confirm, then deletes the token you saved. A token from the environment or the Cursor app stays in use. |

OAR looks for a token in this order:

1. The one you saved.
2. `CURSOR_SESSION_TOKEN` in the relay's environment, for hosts with no Cursor
   app.
3. The login of the Cursor app on the relay's machine, read from its local
   state with no setup.

The status line under the field names the source in use. The token stays on
the relay and is never sent to a browser. If Cursor does not accept the token, the card falls back to the estimates and says which
source was rejected, or that no token was found.

An agent can read the same figures with
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool)'s `usage` action.

<a id="env"></a>

## Environment variables

Set these in the environment the relay starts in.

| Variable | Effect |
|---|---|
| `CURSOR_SESSION_TOKEN` | The dashboard session token for the live plan bars. A token you saved in the panel wins over it; it wins over the Cursor app's login. |
| `CURSOR_AGENT_STORE_DIR` | The folder that holds the per-conversation agent state, instead of `cursor-agents` in the relay's data folder. The **Session** button follows it. |
| `OAR_TURN_STALL_IDLE_MS`, `OAR_TURN_STALL_MODEL_MS`, `OAR_TURN_STALL_TOOL_MS` | How long a Cursor turn may be silent before it fails: 120 s with nothing in flight, 5 minutes during a model request, 30 minutes during a tool call; 0 means no limit. See [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue). Not handed on to the agent where sessions run under tmux: see [which variables reach the agents](https://github.com/oar-sh/oar/wiki/Environment-variables#workers). |

The API key cannot be set this way: the relay passes its workers the key from
the panel and ignores a `CURSOR_API_KEY` in its own environment.

<a id="limits"></a>

## Limits

Beyond the gaps in the table above (no steering, no task panel, no compaction
setting, one sub-agent level):

- Question cards depend on the agent calling `ask_user`.
- Spend and allowances are estimates. Only the dashboard bars come from
  Cursor.
- A usage limit on your Cursor plan does not pause the conversation. The turn
  fails like any failed turn, and you send the message again.

<a id="troubleshooting"></a>

## If it does not work

| What you see | Why, and what to do |
|---|---|
| The reply says `System note: the Cursor runtime could not authenticate (…). Set or renew the Cursor API key in provider settings, then retry.` | Cursor refused the key, also after OAR rebuilt the agent twice. Paste a valid key under **Settings → Providers → Cursor** and save. |
| **New Chat** has no Cursor, or starting fails with `Cursor API key is not configured` | No key is saved. Save one. |
| The status line reads `API key saved but currently disabled.` | Tick **Enable Cursor for New Chat model selection**. |
| `Cursor model discovery failed: …` or `Cursor model discovery returned no models` after saving | The key is wrong, or Cursor did not answer within 20 seconds. Check the key and save again, or use **Refresh** in **🤗 Select Models**. A refresh that fails there says `Cursor model discovery failed. Cached Cursor models were kept: …`. |
| `Cursor model "…" is not available` | The model is not on the list for your key. Refresh the list, or pick another model. |
| A chat waits with `Installing the Cursor SDK`, or the **Cursor SDK** row says *Install failed* or *Not available on this platform* | <kbd>Added in 0.9.24</kbd> See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Troubleshooting#agent-sdks) in Troubleshooting. |
| `Invalid Cursor model ID` | **Cursor model ID** holds characters that are not allowed in a model ID. Copy the ID from the model list. |
| `System note: the Cursor runtime sent nothing for Ns while a model request was running, so the relay ended the turn.` | The turn was silent past its window (see [Environment variables](#env)) and OAR cancelled it. Send the message again. See [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue). |
| The same, `… while a tool was running (…)` | A command ran silently for 30 minutes. Raise `OAR_TURN_STALL_TOOL_MS`, or set it to 0 for no limit. |
| `System note: the turn completed without a text reply.` | The agent finished without writing anything. Ask it what it did. |
| `Cannot remove Cursor API key while N active Cursor conversation(s) still exist.` | Archive or delete those conversations, or switch Cursor off instead. |
| The Cursor card in Check Usage shows only estimates, and says no token was found | The relay's machine has no Cursor app login. Paste a token under **Dashboard session token**, or set `CURSOR_SESSION_TOKEN`. |
| `Live plan bars unavailable — Cursor did not accept …` | The token has expired. Sign in to the Cursor app again, or save a fresh token. |
| `That does not look like a WorkosCursorSessionToken cookie value` | The pasted text has a space or line break in it, or is longer than 8192 characters. Copy only the cookie's value. |
| The **Session** button is greyed out | The conversation has not had a turn yet. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/cursor/">oar.sh/docs/providers/cursor/</a>. Changes made here are overwritten.</sub>
