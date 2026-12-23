<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The context window is the amount of text a model can read at once. It holds
the system prompt, the tool definitions, any memory files, and every message,
tool result and reply of the conversation so far. In a long conversation it
fills up, and a fuller window means slower and more expensive turns until the
history is shortened; see [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation).

OAR shows how full the window is in two places: a thin line along the top edge
of the [composer](https://github.com/oar-sh/oar/wiki/The-composer), which you can always see, and the **🧠** context dialog,
which breaks the figure down.

<a id="indicator"></a>

## The line above the composer

The line runs along the top edge of the composer. It tells you at a glance how
much of the window the conversation uses. It has two display modes, set in
`config.json` with `contextIndicatorMode` (see
[config.json](https://github.com/oar-sh/oar/wiki/config.json)):

| Mode | What you see |
|---|---|
| `default` | A line across the full width. Its colour runs from green when the window is empty to red when it is full. |
| `bar` | The same line, growing from the left to the share of the window in use. |

When OAR has no figure for the conversation, the line is a neutral grey. That
is the case before the first turn, and for providers that report nothing (see
[By provider](#by-provider)).

The line is updated:

- when you open a conversation;
- shortly after a message arrives in the conversation you are looking at;
- when a turn ends.

On Claude, DeepSeek, Claude Cloud, Cursor and Grok the figure is recorded
when a turn ends, so the line moves once per turn.

<a id="dialog"></a>

## The 🧠 context dialog

Click **🧠** in the [conversation header](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons) (its tooltip reads *Check current
context*). <kbd>Added in 0.9.21</kbd> When the header has no room for it, it is **🧠
Context usage** in the **︙** menu, and the composer's [chat
settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) have the same entry. The dialog is titled **Context usage**. Its subtitle reads
like `Claude session 1a2b3c4d`: the provider and the first eight characters of
the session id (OpenAI conversations say *Copilot*, because the Copilot agent
runs them). Before a session exists it reads `Conversation` and the first eight
characters of the conversation id. Without an open conversation the dialog says
*Open a conversation to see its context usage.*

<kbd>Added in 0.9.25</kbd> With a conversation open, tabs sit at the top: **🧠
Context**, which the dialog opens on and which this page describes, and
**🖼️ Media**, with the number of the conversation's pictures and videos on the
tab. **🖼️ Media** shows them as a grid; see [The media
gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery). <kbd>Added in 0.9.46</kbd> A third tab,
**🧰 Tools**, switches the session's tools ([below](#tools)); the composer's
**🧰 N off** opens the dialog there.

What the **🧠 Context** tab shows, from the top:

- **The model**, and a headline with the total and the window. On Claude and
  DeepSeek the headline reads like `60.9k used · compaction window 100.0k · model limit 1M`;
  the model limit appears when it is known. On the other providers it reads
  like `221.3k / 1.0M tokens (22%)`.
- **A bar** with one coloured part per category.
- **A table** with the columns **Category**, **Tokens** and **Usage** (the
  share of the window).
- **Notes** under the bar: *As of the last completed turn*, followed by the
  time and the model, tells you when the figures were taken. Other notes say
  when a figure is an estimate (see [By provider](#by-provider)).
- On Claude, the [auto-compact window](#slider) slider, the thinking controls
  and the **Commit attribution** row. See
  [Claude](https://github.com/oar-sh/oar/wiki/Claude#thinking-control). Claude Cloud chats started
  from a folder show the attribution row too. <kbd>Added in 0.9.17</kbd> DeepSeek chats
  show the slider only: DeepSeek always thinks, and its commit attribution is
  set on its settings tab. See
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#reasoning-effort).
- <kbd>Added in 0.9.22</kbd> On every provider, **💭 Thoughts** (**Expanded** or
  **Collapsed**) and **🧵 Stream view** (**On** or **Off**): the same choices
  as [**Expand thoughts while an agent works**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#thoughts)
  and [**Stream view**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stream-view) in
  **Settings → Appearance**, saved in this browser for every conversation.
- <kbd>Added in 0.9.16</kbd> For a session an agent started, on any provider, the switch
  **Agents in this conversation may start sessions**. See
  [Letting a started session start sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#may-create).
- A folded **Raw details** block with the runtime's own text, where there is
  one.

**Refresh** at the top right reads the figures again. On Claude, DeepSeek,
Claude Cloud, Cursor and Grok they only change when a turn ends, so it matters mainly after a
turn that finished while the dialog was open.

<a id="categories"></a>

### The categories

The rows of the table depend on the provider. On Claude and DeepSeek, both
run by Claude Code, they are the categories Claude Code itself reports, under the names it gives them, for
example **System prompt**,
**System tools**, **Skills** and **Messages**, and **MCP tools**, **Memory
files** and **Custom agents** where the session has them. Two more rows
describe the rest of the window:

| Row | Meaning |
|---|---|
| **Free space** | The part of the window that is still unused and that the conversation can fill. |
| **Auto-compact reserve** | The part of the window above the auto-compact threshold. The conversation compacts before it gets there, so it never fills. Shown only when auto-compact is on and the threshold is known. |

A tool that Claude Code lists but has not loaded is marked *(deferred)*. It is
shown in the table but not counted in the total, and a note says so. For that
reason the rows can add up to more than the headline.

<a id="tools"></a>

## The 🧰 Tools tab <kbd>Added in 0.9.46</kbd>

The **🧰 Tools** tab lists the session's tools in two groups, **OAR tools**
(`relay_tool`, `preview`) and **Built-in tools** (**Shell**, **Edit files**,
**Read files**, **Web**, **Sub-agents**, **Skills**), each with a switch. A
tool that is not as the defaults say is marked with a blue dot (its
tooltip reads *Differs from the default*), and **Reset to default** puts
the session back on the defaults of [Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings#tools).

<a href="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/session-tools-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46" alt="OAR's 🧠 dialog of a Claude conversation on its 🧰 Tools tab: the groups OAR tools and Built-in tools with a switch per tool, Shell and Web switched off and each marked with a dot as differing from the default, and Reset to default; the composer behind it reads 🧰 2 off"></picture></a>

A change applies from the next turn. A switched-off `relay_tool` or
`preview` is refused if the agent calls it. Claude, Claude API and DeepSeek
sessions also hide the switched-off tools from the agent, and so do
Copilot, Cursor and Grok sessions (see below). While any tool is off, the
composer's label shows **🧰 N off**. Where a provider's built-in tools cannot
be switched, the tab says so; Claude Cloud and OpenAI image sessions have no
OAR tools. The sessions a pipeline step makes keep their own fixed tools.

Claude, Claude API, DeepSeek, Copilot, Cursor and Grok sessions all hide what
the tab switches off. On Cursor, a sub-agent keeps its own tools unless **Sub-agents** is off
too, **Skills** cannot be switched, and image generation counts as **Edit
files**; on Grok only `relay_tool` and `preview` can. The selection is not a
sandbox: a session with **Shell** on can do much of the same work with
commands (see [What this does not close](https://github.com/oar-sh/oar/wiki/Security#not-closed)).

<a id="slider"></a>

## The auto-compact window slider

On Claude and DeepSeek, the dialog holds the **Auto-compact window** slider.
It sets how many tokens of context the conversation may collect before Claude
Code compacts it. The setting belongs to the conversation, not to the relay.
Other providers have no such control.

The slider has seven stops: **Auto**, 100k, 150k, 200k, 300k, 500k and 1M.
**Auto** is the default and leaves the choice to Claude Code, which picks a
window suited to the model. 100k is the floor: Claude Code ignores anything
smaller. <kbd>Added in 0.9.17</kbd> In a DeepSeek chat **Auto** means 400k tokens: the
relay hands Claude Code that window unless you pick another stop, so a long
DeepSeek chat compacts well before its 1M window is full. Compacting itself, and what each stop means, is on
[Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#window).

What the dialog tells you around the slider:

- **The line under it** starts with *Effective:* and gives the threshold in
  force, for example `compacts at 967.0k of 1.0M tokens · auto (model-tuned)`.
  The last part says where it comes from: *auto (model-tuned)*, *model
  default*, *from settings* (your slider), *from
  CLAUDE_CODE_AUTO_COMPACT_WINDOW*, or *from client data*. Before the first
  turn it reads *— (known after the first turn)*. The environment variable is described in
  [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables).
- *Auto-compact is disabled for this session.* appears when Claude Code reports
  that auto-compact is off.
- A note says when a new setting takes hold: *Applies after the current turn.*,
  *Applies when background work has finished.* or *Applies on the next message
  (the session restarts once).*
- *The conversation will be compacted on the next message.* warns you when you
  pick a window smaller than what the conversation already uses.

Moving the slider only changes the label and the notes. The setting is saved
when you close the dialog (with **×**, Escape or a click outside it), and a
short notice confirms it, for example *Auto-compact window set to 200k tokens.*
(choosing **Auto** gives *Auto-compact window back to the model default.*)
Claude Code reads the window only when it starts, so the session restarts once
before your next message to apply it; see
[Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#window).

<a id="size"></a>

## The size of the window

The window size depends on the model. Some models offer a second, larger
window, for example `1M`; you choose it in the **Context window** field of the composer's
[chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) before you send. See
[Context size](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#context-size).

On Claude and DeepSeek the headline shows two figures: the *compaction window*, which is
where the conversation will be compacted, and the *model limit*, which is what
the model can hold at most. The compaction window cannot be larger than the
model limit. On the other providers the headline shows the model's window. When
a provider does not tell OAR the window, OAR uses a built-in table of known
models, which has DeepSeek's models at 1M; a model that is in neither has no window figure. For Cursor and Grok the dialog
then shows only a plain text block with the token counts, without a bar, table or
percentage.

<a id="by-provider"></a>

## By provider

| | Where the figures come from | What the dialog shows |
|---|---|---|
| GitHub Copilot and OpenAI | The session record the Copilot runtime keeps. Measured. | A coarser split: **System/Tools** and **Messages**, then **Free space** and, where the runtime reports one, **Auto-compact reserve**. |
| Claude | Claude Code reports the breakdown after each turn. Measured. | The exact categories, the window headline, the slider. |
| DeepSeek | As on Claude: Claude Code reports the breakdown after each turn. Measured. | The same as Claude, without the thinking controls and the attribution row. |
| Claude Cloud | The cloud session reports used and maximum tokens after each turn. | The total, the window and the percentage, with no categories. |
| Cursor | Computed from the token counts of the last turn. | The total and the percentage of the window, with no categories. |
| Grok | Computed from the token counts of the last turn. | The same as Cursor: a total, and a percentage when the window is known. |
| OpenAI Image | Nothing. | No context data. |

Some details:

- **Copilot.** If the runtime no longer reports the full breakdown, OAR shows
  only a lower bound from the tokens the model has written so far, labelled
  *Estimated lower bound — this runtime does not report a full breakdown.* The
  prompt, system, tools and cache parts are missing from it.
- **Cursor.** Every model call of a turn re-sends the context, and Cursor
  reports the sum. OAR divides the prompt side by the number of calls and adds
  the output. When a turn made more than one call, the dialog says the figure
  is estimated from the turn's aggregate token usage.
- **Grok.** The total is the input, the cached tokens and the output of the
  last turn, and it is not marked as an estimate. The percentage appears only
  when the model's window is known.
- **Claude Cloud.** The figures are read from the session after the turn ends.
  If the session reports no usage, the dialog has nothing to show.

Before the first turn of a Claude, DeepSeek, Claude Cloud, Cursor or Grok
conversation the dialog has no figures. It shows a plain text block with the model as
*unavailable* and a **Note** line: *No context data captured yet for this
session; it is recorded when a turn completes.*

<a id="full"></a>

## When the window is nearly full

| Provider | What happens |
|---|---|
| Claude | Claude Code compacts the conversation at the auto-compact threshold, by default close to the model's limit. |
| DeepSeek | Claude Code compacts the conversation at the auto-compact threshold: 400k tokens of the 1M window unless you choose another window. |
| Copilot and OpenAI | The runtime compacts in the background at 80% of the window and blocks for a compaction at 95%. |
| Claude Cloud | OAR sets nothing; the transcript shows a line when the session reports a compaction. |
| Cursor, Grok | OAR sets and shows nothing. |

On every provider you can start a fresh conversation that carries a summary
with [`/compact`](https://github.com/oar-sh/oar/wiki/The-composer#slash). All of this is described on
[Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#by-provider).

---

<sub>This page mirrors <a href="https://oar.sh/docs/usage/context-window/">oar.sh/docs/usage/context-window/</a>. Changes made here are overwritten.</sub>
