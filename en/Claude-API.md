<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The Claude API provider runs [Claude](https://github.com/oar-sh/oar/wiki/Claude) chats on an API
key from the Claude Console instead of your Claude subscription. The agent is
the same: Claude Code on the relay's machine, with the same tools, modes,
question cards, sub-agents, steering and background tasks. Only the bill
changes. Turns are billed to the Console organisation the key belongs to.

Claude API sits beside your subscription, not in its place. You can start a
chat on the key, start one on the subscription, and move a Claude chat from
one to the other between turns, keeping its session. An optional monthly cap
stops spending on the key once this relay's estimate reaches it. The table of
all providers is on
[Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#matrix).

<a id="api-key"></a>

## The API key

You need an API key from the Claude Console (**API keys** on
platform.claude.com). Create it inside a workspace; see [Limits](#limits).
Open [**Settings → Providers → Claude API**](https://github.com/oar-sh/oar/wiki/Settings#providers),
the sub-tab after **Claude**.

| Control | Default | What it does |
|---|---|---|
| **Enable Claude API for New Chat and the billing switch** | on once a key is saved | Offers **Claude API** in **New Chat**, and the [billing toggle](#switch-billing) in Claude chats. It cannot be ticked before a key is saved, and it applies as soon as you switch it. |
| The key field (`Claude Console API key…`) | empty | Your key. Once a key is saved, the field reads `Saved API key (enter to replace)`. Leave it empty to keep the saved key. |
| **Monthly cap in US dollars (optional)** | empty (`No cap`) | Stops new turns on the key once this month's estimate reaches it. See [Monthly cap](#monthly-cap). |
| **Save Claude API settings** | | Saves the fields above. The first save of a key also switches Claude API on. |
| **Refresh models** | | Asks Anthropic again which models the key may use. |
| **Remove saved key** | | Asks `Remove the saved Claude API key?`, then deletes the key and the key's model list, and switches Claude API off. <kbd>Added in 0.9.24</kbd> Which models were on is kept: a key added again finds them as they were. |
| **Claude tab** | | Opens the **Claude** sub-tab, which holds the settings both share. See [Shared with Claude](#shared). |

<kbd>Added in 0.9.43</kbd> There is no **Default model** any more: a chat starts on the
model it names. Before 0.9.43 it was the **Claude** tab's default model if the
key offered it, else the first Sonnet.

<kbd>Added in 0.9.24</kbd> A **Claude Agent SDK** row at the top of the sub-tab shows the
SDK Claude API chats run on, the same one as Claude's, which the relay
downloads once per OAR version. See
[The Claude Agent SDK](https://github.com/oar-sh/oar/wiki/Claude#agent-sdk).

The line under the fields says where you are:

| Status | Meaning |
|---|---|
| `No API key saved. Claude chats run on the relay host's Claude login.` | No key is saved. |
| `API key saved, Claude API is off. Switch it on to offer it in New Chat.` | A key is saved and the switch is off. |
| `API key saved. Claude API is on: pick it in New Chat, or switch a Claude chat to the API key.` | Ready. |
| `API key saved, but Anthropic refused it: …` | Anthropic did not accept the key when it was saved or its models were refreshed. The key stays saved; the line stays until a save or **Refresh models** goes through. |

Then start a conversation as usual: in **New Chat**, pick **Claude API**. See
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider).
A Claude API chat carries a gold **Claude API** label, and the lock note under
**Model** in the composer's settings reads `🔒 Session locked to Claude API models.`

<a id="key-check"></a>

### Which keys are taken

- A Console API key, a key that starts with `sk-ant-`, of 8 to 512 characters
  without spaces.
- Claude login and session tokens, and Admin keys, are refused when you save,
  with a message that names what was pasted, for example `This is an Anthropic
  Admin API key (it manages an organisation and cannot run models), not an API
  key.` A key of another vendor gets `This does not look like a Claude API
  key.` No message quotes the key.
- Whether Anthropic accepts the key shows when the relay asks for its models
  (see [Models](#models)). A refused key stays saved, and the status line says
  why.

<a id="key-changes"></a>

### Saving, changing and removing the key

- Saving a different key clears the key's model list and stops the Claude API
  workers that are running, including one in the middle of a turn, so change
  the key between turns. The next message starts them with the new key.
- Removing the key is refused while any Claude API chat has sent a message or
  has one queued: `Cannot remove the Claude API key while N Claude API
  conversation(s) still exist. Switch Claude API off for new conversations
  instead.` It is refused too while a worker still runs on the key.
- <kbd>Added in 0.9.30</kbd> Removing the key, or switching Claude API off, moves no
  chat: one that has not sent a message yet stays a Claude API chat, and its
  first message fails with the usual note. Before 0.9.30 such chats moved to
  Copilot. A chat on the key that has started keeps its billing toggle, so you
  can move it to the subscription; its turns on the key do not run while
  Claude API is off.

<a id="switch-billing"></a>

## Switching a chat between subscription and key

<kbd>Added in 0.9.21</kbd> A Claude chat, on either billing, has a **Billing** field in
the composer's [chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings), a
toggle **Subscription** | **API key**. <kbd>Added in 0.9.42</kbd> The composer's label
ends with the side the chat is on, as a word: **Code** (orange) on the
subscription, **API** (yellow) on the key. A tap on the word opens the
settings at **Billing**; before 0.9.42 a pill beside the label, **Subscription**
or **API key**, did that. Both show while Claude API is on with a saved
key. A chat that is on the key keeps it after Claude API is switched off, so it
can move back.

- **From the next turn.** A running turn finishes on the billing it started
  on. Messages already queued run on the new one.
- **The session stays.** The relay restarts the chat's Claude Code between
  turns and resumes the same session. It waits for the running turn, an open
  question, a compaction or background tasks, and the toggle says which, for
  example `Moves to the API key after the running turn.`
- **The first turn on the key costs more.** It has no prompt cache. The toggle
  says so: `The first turn on the API key has no prompt cache and costs more.`
- **The transcript notes each switch**, for example `💳 Billing: this chat
  runs on the Claude API key from the next turn.`, with `(switched by an
  agent)` or `(switched at the usage limit)` where that applies.
- **When a side cannot be chosen**, its button is greyed and its tooltip says
  why. The switch is refused when Claude API has no key or is off, when this
  month's [cap](#monthly-cap) is reached (the toggle then says `This month's
  Claude API cap is reached: the chat stays on the subscription.`), when
  Claude is switched off for a move back to the subscription
  (`CLAUDE_NOT_CONFIGURED`), or when the chat's model is not on the other
  side's model list.
- **A page that is behind.** A message sent from a page that still showed the
  old billing is not sent on the new one: its text goes back into the draft.

Nothing else switches a chat. There are three ways to do it: the toggle, the
usage-limit banner, and an agent's `send`:

- **At the usage limit.** When a subscription chat is
  [paused at the Claude usage limit](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached#by-provider),
  the banner offers **Switch this chat to API key** if the chat may move. The
  paused turn then carries on on the key at once. At the cap the banner says
  `No switch to the API key: this month's Claude API cap is reached.`
- **By an agent.** [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#send)'s
  `send` takes `provider` (`claude` or `claude-api`) for a Claude session and
  switches it together with the message. The approval card then says
  `Switches billing to API key`.

There is no setting per folder for the billing: each chat has its own, chosen
in **New Chat** and changed with the toggle. What a folder sets, its [commit
attribution](https://github.com/oar-sh/oar/wiki/Claude#folder), applies on both billings.

<a id="monthly-cap"></a>

## The monthly cap

**Monthly cap in US dollars (optional)** limits what this relay spends on the
key in a calendar month, by its own [estimate](#usage-card). Amounts above 0,
up to 1,000,000, with at most two decimals; leave it empty for no cap.

Once this month's estimate reaches the cap:

- **A new turn on the key does not run.** The chat gets a note that ends with
  `Error code: relay.claude-api-cap-reached.` and the buttons **Claude API
  settings** (it opens the tab at the cap field) and **Switch to
  subscription**.
- **A switch to the key is refused**, from the toggle, the usage-limit banner
  or an agent.
- **New Chat refuses a Claude API chat.** The dialog stays open with the reason,
  **Claude API settings**, and **Start on subscription**, which starts the same
  chat on Claude instead (offered while Claude is on). On a phone the dialog
  scrolls to it.
- **Agents are refused too.** An agent's `send` to a session on the key, and
  its `create_session` for a Claude API chat, are refused: the relay answers
  409 `CLAUDE_API_CAP_REACHED`, and nothing is queued or created.
- **A turn Claude Code starts by itself** on the key, when a background task
  reports back, gets the note, and the chat's background tasks are stopped,
  since each report would start another such turn. Its first request may
  already be billed. The note comes once per chat until the cap clears, a
  Claude API setting is saved, or a turn of the chat runs on the key again.

A turn that is already running finishes. A turn's cost is booked when it ends,
so turns that were running can take the month past the cap. The cap counts
only the part of the estimate that has a price (see [Limits](#limits)). While a
cap is set and the spend cannot be read, the cap counts as reached. The month is the relay's: it
starts over at midnight on the 1st in the relay's time zone. Spend limits set
in the Console apply on top.

The same note and buttons come when Claude API has no key
(`relay.claude-api-not-configured`) or is switched off: the turn does not run.
New Chat refuses a Claude API chat then too, with `CLAUDE_API_NOT_CONFIGURED`.

<a id="usage-card"></a>

## The usage card

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#claude-api) has a **Claude API**
tab while a key is saved, also with Claude API switched off, so the month's
spend stays in view. It shows what this relay's turns on the key are estimated
to have cost:

| Part | What it shows |
|---|---|
| **Monthly cap** bar | Only when a cap is set: this month's estimate against the cap, marked *estimated*, with when it starts over. |
| **Estimated today**, **Estimated this month** | The spend of the day and of the month so far. |
| **Estimated spend by model, this month** | A row per model, with what it cost today. |
| The note on the estimate | Where the figures come from. |
| **Tokens**, **Tokens by model, this month** | <kbd>Added in 0.9.20</kbd> The [Tokens sections](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens) every tab has, with fresh input, output, cache writes and cache reads apart. They replace the card's earlier **Tokens by model, this month**, which counted cache writes inside other input. The days from before the upgrade are copied in with cache writes inside input. |

The bar changes colour at 50 % and 75 % of the cap and turns red at 90 %, as
every bar does; see [Reading a card](https://github.com/oar-sh/oar/wiki/Check-Usage#card). The card
links to **Console billing** and **Console limits**.

**Where the figures come from.** They are Claude Code's own estimate from its
price table, for the turns on the saved key on this relay, so sub-agents,
compaction and web search are in them. OAR keeps no price table of its own.
Days and the month follow the relay's clock and time zone. Turns paid from the
API credit that comes with a Max or Team plan are counted too; OAR cannot see
that credit, nor the Console balance. The Console's billing page has the real
figures and the balance. <kbd>Added in 0.9.20</kbd> A turn is no longer counted twice when
Claude Code reported one of its results without per-model usage; before, the
next result counted that turn again.

**Tokens without a price.** A model Claude Code has no price for shows `no
price known` instead of an amount, never $0. A total that leaves such tokens
out reads `(estimate incomplete)`.

An agent can read the same card with
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#usage)'s `usage`
action.

<a id="models"></a>

## Models

The relay asks Anthropic which models the key may use (`GET /v1/models`) when
you save a key, when you switch Claude API on again, and on **Refresh models**
(on the tab, or **Refresh** in
[**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models)).
A request gives up after 10 seconds.

- **Until the first answer** the tab offers the **Claude** tab's models, with
  the note `Not listed by Anthropic yet: the Claude tab's models stand in
  until the key's list is read.`
- **A failed request** keeps the list the relay had; **Refresh models** says
  `Claude API model discovery failed. The stored models were kept: …`.
- **Long context.** A model with a window of 1M tokens or more, or one whose
  1M variant the **Claude** tab lists, also gets its `[1m]` variant, offered
  in the [**Context window**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#context-size)
  field as on Claude.
- **Which ones show.** **🤗 Select Models → Claude API** chooses which models
  the composer offers. Before 0.9.43 the **Default model** was always
  offered. <kbd>Added in 0.9.24</kbd>
  Each model keeps the state you gave it; see
  [Remembered per model](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#remembered).
- **Per message.** A chat can change its model between turns, as on Claude.

<a id="reasoning-effort"></a>

## Reasoning effort

The [**Effort** field](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#effort) works as on
[Claude](https://github.com/oar-sh/oar/wiki/Claude#effort). The levels come from Anthropic's
model list: `none` and the levels the model reports, plus **Ultracode** on a
model that has `xhigh`. A model that reports no effort support offers only
`none`. Before the key's list is read, a model has the **Claude** tab's levels
for it. The **🧠** dialog has the same **Thinking** controls as on Claude.

<a id="shared"></a>

## Shared with Claude

Commit attribution, the background command limit, the effort levels and the
compaction window are the **Claude** tab's, so a switch changes only who pays:

- [Commit attribution](https://github.com/oar-sh/oar/wiki/Claude#attribution), with a folder's
  choice from the **🧠** dialog;
- the [background command limit](https://github.com/oar-sh/oar/wiki/Claude#background-limit);
- the [auto-compact window](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#window).

**One Claude configuration folder.** Claude API chats use the same Claude Code
folder as subscription chats (`~/.claude`, or `CLAUDE_CONFIG_DIR`): the same
skills, plugins, MCP servers and transcripts. That is what lets a chat keep its
session when it switches. Settings in that folder or the chat folder's
`.claude/` cannot reroute the key: the relay pins Anthropic's address and the
key over them.

**Not on the key.** Claude's plan meters and the
[usage-limit pause](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) do not apply: a turn
Anthropic refuses fails with a note. Claude API chats run with all hooks and
the status line off; see [Security](#security).

**Everywhere else, read Claude.** Where other pages describe what Claude chats
do, such as sub-agents, background tasks, compaction, the plan board, question
cards or the send button during a turn, a Claude API chat does the same.

<a id="limits"></a>

## Limits

- **A key outside a workspace gets HTTP 400.** Anthropic answers a key that is
  not tied to a workspace with HTTP 400, and the tab says `API key saved, but
  Anthropic refused it: …`. Create the key inside a workspace in the Claude
  Console and save that one. Naming the workspace in OAR is planned.
- **Models without a price.** A model Claude Code has no price for, currently
  Claude Haiku 5.5, shows `no price known` on the card. Its tokens are left out
  of the estimate and of the cap.
- **The estimate is this relay's.** Other use of the key is not in it; the
  Console has every request.
- **No balance.** OAR does not read the Console balance or the plan's API
  credit.
- **No base URL.** The key goes to `https://api.anthropic.com` only. There is
  no setting for another endpoint.
- **The agent can read the key.** See [Security](#security).

<a id="errors"></a>

## Error codes

A failed Claude API reply ends with `Error code: relay.<code>.` and, for some
codes, buttons that go straight to the fix:

| Code | When | Buttons |
|---|---|---|
| `relay.claude-api-cap-reached` | This month's estimate has reached the [cap](#monthly-cap); the turn did not run. | **Claude API settings** (at the cap field), **Switch to subscription** |
| `relay.claude-api-not-configured` | Claude API has no key, is switched off, or the relay could not check; the turn did not run. | **Claude API settings**, **Switch to subscription** |
| `relay.claude-api-key` | Anthropic did not accept the key (HTTP 401 or 403). | **Claude API settings** |
| `relay.claude-api-key-source` | Claude Code started on another credential than the saved key, and the turn was stopped. See [Security](#security). | **Claude API settings** |
| `relay.claude-api-credit` | The account's credit balance is too low. | **Add funds**, **Claude API settings** |
| `relay.claude-api-billing` | Anthropic refused the request for a billing reason (HTTP 402). | **Console billing** |
| `relay.claude-api-spend-limit` | The account reached a spend limit set in the Console. | **Console limits** |
| `relay.claude-api-rate-limit` | Anthropic is rate-limiting the key or is overloaded (HTTP 429 or 529). | **Console limits** |

**Claude API settings** opens **Settings → Providers → Claude API**. **Add
funds** and **Console billing** open the Console's billing page, **Console
limits** its limits page. **Switch to subscription** moves the chat to your
subscription from its next turn; send the message again.

The relay's own refusals have codes too:

| Code | Where | Meaning |
|---|---|---|
| `CLAUDE_API_CAP_REACHED` | New Chat, the billing switch, an agent's `send` or `create_session` | The cap is reached. |
| `CLAUDE_API_NOT_CONFIGURED` | New Chat, the billing switch | Claude API has no key, or is switched off. |
| `CLAUDE_NOT_CONFIGURED` | New Chat, the billing switch | The Claude provider (the subscription) is switched off: a Claude chat cannot be started, and a chat on the key cannot move back. Switch Claude on in **Settings → Providers → Claude**. |
| `CLAUDE_BILLING_MODEL_UNAVAILABLE` | The billing switch | The chat's model is not on the other side's list. Pick a model it has, then switch. |
| `CLAUDE_BILLING_SWITCH_REQUIRED`, `CLAUDE_BILLING_CHANGED` | Sending a message | The message names the other billing, or comes from a page that still shows the old one. Nothing is sent; the text goes back into the draft. |

<a id="troubleshooting"></a>

## Troubleshooting

| Problem | What to do |
|---|---|
| Claude API is missing from **New Chat**, or the toggle refuses **API key** | Save a key in **Settings → Providers → Claude API**, check that **Enable Claude API for New Chat and the billing switch** is ticked, and that the month's spend has not reached the cap. The toggle's tooltip says why. |
| `API key saved, but Anthropic refused it: …` with a 400, or every turn fails with HTTP 400 | The key is not tied to a workspace. Create one inside a workspace in the Claude Console and save it. |
| `relay.claude-api-key` | The key is wrong or was revoked. Paste a valid key and save, between turns. |
| `relay.claude-api-credit`, `relay.claude-api-billing` or `relay.claude-api-spend-limit` | Press **Add funds**, **Console billing** or **Console limits**, fix it in the Claude Console, then send the message again. |
| `relay.claude-api-cap-reached` | Press **Switch to subscription**, or raise the cap with **Claude API settings**. The cap starts over on the 1st. |
| New Chat says the cap is reached | Press **Start on subscription**, or raise the cap. |
| The card shows `no price known` for a model | Claude Code has no price for it yet (currently Claude Haiku 5.5). Its tokens are listed but not in the estimate or the cap. |
| The card's spend is lower than the Console's | The card counts this relay's turns on the key only. |
| `relay.claude-api-key-source` | Remove the `apiKeyHelper` or other credential from the Claude Code settings on the relay's machine (`settings.json`), check the key on the tab, then send the message again. |
| `Cannot remove the Claude API key while …` | Archive or delete those chats, or move them to the subscription, or switch Claude API off instead. |

<a id="security"></a>

## Security

**Where the key is kept.** The key is stored in the relay's
[database](https://github.com/oar-sh/oar/wiki/Files-and-folders#database) on the relay's machine
and never sent to a browser: the tab only says that one is saved. The relay
uses it itself for one request, the model list, and sends it to
`https://api.anthropic.com` and nowhere else. It reaches only the workers of
Claude API chats, where sessions run under tmux through a file only the
relay's user can read. Inside the worker it reaches Claude Code in its
environment and in settings handed over on its standard input, never on its
command line, which other users of the machine can read. A key in the relay's
own environment (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`) reaches no chat.

**What the agent can see.** The agent's own commands can read the key from
their environment, as with any key a CLI holds. The relay replaces the key with
`[redacted]` in everything a worker posts and in the worker's log, from the
moment it is saved, as for [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#key-storage).
That keeps it out of what OAR stores and shows; it is no barrier against the
agent.

**The credential is checked, and one model request can go first.** A Claude
API chat shares the Claude Code folder where your Claude login lives. The
relay pins the saved key above any credential in that folder's or the chat
folder's settings, and when Claude Code's start report names another source
for its key, the relay stops the turn at once (`relay.claude-api-key-source`).
Claude Code does not wait for that check: it sends its first model request
some 50 to 90 ms after the report, so one model request may already have gone
out on the other credential, for example your Claude login, before the stop
lands. The check limits a wrong credential to that one model request; it does
not prevent it. The same check runs the other way in a chat on your
subscription; see [Claude](https://github.com/oar-sh/oar/wiki/Claude#environment).

**No hooks.** Claude Code in a Claude API chat starts with all hooks off:
neither your own (`~/.claude`) nor the chat folder's (`.claude/settings.json`,
`settings.local.json`) nor a plugin's run, and no status line command does.
They would run as the relay's user with the key in their environment. The
setting is on Claude Code's command line, so a settings file cannot turn them
back on. Hooks in managed settings, the machine administrator's, still run.
Chats on your subscription keep their hooks and status line.

**What goes to Anthropic.** Everything the agent reads and writes during a
turn, as in a subscription chat.

More on [Security](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not#secrets).

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/claude-api/">oar.sh/docs/providers/claude-api/</a>. Changes made here are overwritten.</sub>
