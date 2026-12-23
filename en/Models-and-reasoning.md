<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Two choices shape what a turn costs and how good it is: the model, and how much
it reasons. You make both in the **New chat** dialog and again in the composer's
[chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) before any message. This page covers the pickers, where each provider's model
list comes from, and what the effort values mean. Provider setup is on the
provider pages, and the dialog field by field is on
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#dialog).

<a id="where"></a>

## Where you choose

| Place | What you set |
|---|---|
| **New chat** dialog | Model and **Reasoning effort** for a conversation that does not exist yet. |
| **Model** in the composer's **⚙** settings | The model of the next message. |
| **Effort** in the same settings | The reasoning effort of the next message. Its tooltip reads **Reasoning effort**; image models call it **Quality**. |
| **Context window** in the same settings | The context size of the model, where the model has more than one. For image models it is **Image size**. |
| **🤗 Select Models** in the conversation's [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu) | Which models appear in all of these lists. |

<kbd>Added in 0.9.21</kbd> The composer's label shows the model and the effort, for
example `🔒 Opus 5.5 · high · Auto`; a tap on either opens the settings at that
field. See [The composer](https://github.com/oar-sh/oar/wiki/The-composer#settings).

A conversation uses one provider, so the composer lists only the models that
provider serves. Model and effort apply per message: the choice you make
before pressing send is the one that message goes out with. A conversation
remembers its last model and effort, and the browser remembers the last ones you
picked anywhere. A new chat starts from the browser's. If a remembered effort is
not offered by the model you move to, the nearest effort that model offers takes its place;
**Ultracode** is never chosen that way.

On a conversation that has no message yet, the **Model** field also offers **Auto**,
where the provider has it. After the first message **Auto** is disabled, with
the tooltip "Auto is available only for a new conversation".

<a id="mid-conversation"></a>

### Can the model change mid-conversation?

It depends on the provider. Where it is pinned, the **Model** field shows the
model as a locked entry (🔒) and cannot be changed.

| Provider | Change the model between messages |
|---|---|
| GitHub Copilot | Yes. |
| OpenAI | Until the first message. After it, the model is pinned. |
| Claude | Yes. |
| Claude API <kbd>Added in 0.9.18</kbd> | Yes. A [billing switch](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) keeps the model, and is refused when the other side does not list it. |
| Claude Cloud | Yes. The sandbox switches before the next message. |
| Cursor | Yes. |
| Grok | No. The model is fixed when the chat is created. |
| DeepSeek | Yes. The chat's Claude Code restarts with the new model before the next message. A model without image input is refused once the chat holds images. |

OpenAI and Grok lock the **Model** field from the first message on. The relay refuses a
different Grok model with "Grok model switching requires creating a new Grok
conversation". To use another model on a pinned provider, start a new
conversation. The note under **Model** in the composer's settings names the
pinned model; see
[One provider per conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider).

<a id="select-models"></a>

## Select Models

**🤗 Select Models** (subtitle: "Choose model variants shown in the composer
selector") decides which of the discovered models show up in the **Model**
lists. The
choice is saved for the whole relay, not per browser or per conversation. The
dialog also shows when the lists were last refreshed.

The dialog has one tab per runtime: **Copilot**, **OpenAI**, **Claude SDK**,
<kbd>Added in 0.9.18</kbd> **Claude API**, **Cursor SDK**, **Grok** and <kbd>Added in 0.9.17</kbd> **DeepSeek**. A tab is disabled when it has no models to show,
for example while its provider is switched off. Claude Cloud has no tab: its
list follows the Claude provider's (see below). Each model has a header with its
name, its context window and a **Reasoning** line of chips, one per effort it
offers. Below the header are the model's rows with a checkbox.

- **💾 Save enabled models** saves the ticks of the open tab. Other tabs keep
  what they had. A notice says "Saved model selection."
- On a tab with Copilot models at least one has to stay ticked: "Select at
  least one model variant."
- <kbd>Added in 0.9.43</kbd> Every model can be unticked. Before 0.9.43 a Claude, Claude
  API, Cursor, Grok, DeepSeek or OpenAI model marked **default model** was
  fixed and could not be unticked. A model marked
  **unavailable** was ticked earlier and is no longer reported; it is kept, so
  an update does not reset your choice.
- <kbd>Added in 0.9.24</kbd> The **OpenAI** tab lists the key's models with a checkbox
  each, like the other providers. After the upgrade all of them stay on.
- **Refresh** reads the model lists again, not only the open tab's: the Copilot
  CLI's, and those of every other provider that is switched on. A failed OpenAI,
  Claude, Claude API, Cursor, Grok or DeepSeek read shows a notice such as "Claude model discovery
  failed. Cached Claude models were kept: …".

When the model data cannot be loaded at all, the composer shows "Model metadata
is unavailable. Refresh to choose a model and reasoning effort." with a
**Refresh models** button, and the pickers stay disabled until it works.

<a id="remembered"></a>

### Remembered per model <kbd>Added in 0.9.24</kbd>

Each provider remembers every model it has offered and whether it is on.

- A model you turn off stays off. One that leaves the list and comes back
  keeps its state.
- <kbd>Added in 0.9.43</kbd> Unticking every model leaves none on: no default model
  stands in. Before 0.9.43 the default model stayed on, and before 0.9.24
  every model was turned back on.
- Removing a Cursor, DeepSeek, Claude API or OpenAI key and adding one again
  finds the models as they were.
- When every model you turned on has left the list, the provider's tab says
  so: <kbd>Added in 0.9.43</kbd> "⚠️ None of the models you turned on are offered any
  more. Turn on others." Before 0.9.43 the default model stood in for them.

The pickers show the same models after the upgrade to 0.9.24 as before.

<a id="new-models"></a>

### New models <kbd>Added in 0.9.24</kbd>

Every tab, Copilot and OpenAI included, starts with the switch **Turn new
models on automatically**, on by default: "While this is on, a … model found
from now on starts on. A model you turned off stays off either way." It is
saved with **💾 Save enabled models**. Models that were off at the upgrade
stay off; only models found from then on follow the switch. A new effort
level of a Copilot model follows the model's other levels.

A refresh that finds models the relay has not seen before shows a toast for
10 seconds, such as `2 new Cursor models (on)`, with several providers in one
line. Its **Show** opens **Select Models** on the first provider named. The
`︙` menu's **🤗 Select Models** has a dot, and each new model a **New** tag,
until **Select Models** is opened.

<a id="sources"></a>

## Where each model list comes from

The relay reads each provider's list, and **Select Models** narrows it.
<kbd>Added in 0.9.43</kbd> There is no default model: a new chat starts only on the model
it names, and the provider tabs have no **model ID** or **Default model**
field. Discovery no longer adds such a model to a provider's list. Before
0.9.43 a provider's **model ID** setting was its default model, the one a
conversation started with when you chose nothing else.

| Provider | The list comes from | When it is read |
|---|---|---|
| GitHub Copilot | The installed Copilot CLI | A few seconds after the relay starts, by sessions that run, and on **Refresh**. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |
| OpenAI | The endpoint's `/models` list | When you save the key or switch OpenAI on again, and on **Refresh**. The list is kept when a read fails. Starting a chat uses the saved list. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |
| Claude | The Claude Agent SDK | When you switch Claude on, after a login, and on **Refresh**. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |
| Claude API <kbd>Added in 0.9.18</kbd> | Anthropic's `GET /v1/models` with the saved key | When you save the key or switch Claude API on again, and on **Refresh** or the tab's **Refresh models**. Until the first read: the Claude provider's list. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |
| Claude Cloud | The Claude provider's models. Before 0.9.43, plus the tab's **Default model** | No reading of its own. |
| Cursor | The Cursor Agent SDK | When you save the API key or switch Cursor on again, and on **Refresh**. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |
| Grok | The Grok CLI | When you switch Grok on, after a sign-in, after a CLI install from the panel, and on **Refresh**. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |
| DeepSeek | DeepSeek's `/models` list, its `deepseek-*` IDs | When you save the key, switch DeepSeek on again or change its base URL, and on **Refresh**. Until the first read: `deepseek-flash` and `deepseek-v4-pro`. <kbd>Added in 0.9.24</kbd> And by the [check for new models](#model-refresh). |

If a read fails, the relay keeps the last list it had. When the Copilot list is
the stale one, the composer shows a banner, "Model list is cached from CLI;
selection may be stale." Press **Refresh** when a list looks old.

Copilot's list starts with `auto`, then groups models by vendor, newest version
first. Until the first read, a new relay offers a short built-in list; see
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#models). What to do when a
model of another provider is missing is on its page:
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image), [Claude](https://github.com/oar-sh/oar/wiki/Claude#models),
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#models),
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud),
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#models).

<a id="model-refresh"></a>

### Checking for new models <kbd>Added in 0.9.24</kbd>

With **Check for new models** in [**Settings → General → Models**](https://github.com/oar-sh/oar/wiki/Settings#general-models)
on, which is the default, the relay asks each switched-on provider for its
model list by itself: a minute after it starts for the providers that are
due, then whenever a provider's list is older than **How often**, every 6 h,
12 h, 24 h, 3 days or 7 days, by default 24 h. Claude and Grok are asked only
when their CLI is installed or they are signed in.

- A list refreshed some other way, by **Refresh**, a settings save, a
  sign-in, or for Copilot the look it takes when the relay starts, waits a
  full interval again. <kbd>Added in 0.9.30</kbd> While Copilot is switched off, its list
  is not read at all.
- A failed check is tried again after an hour at the earliest.
- One **Check …** box per provider, such as **Check Cursor**, leaves that
  provider out. Beside it is its last check, or `Not set up`.

Models the check finds are announced as described under
[New models](#new-models).

<a id="context-size"></a>

## Context size

The **Context window** field shows the windows a model offers, for example
`400K` and `1M`. It has one entry for most models, and the field then only
reports the window.

For Claude, a long-context model such as `claude-opus-5[1m]` is not listed as a
second model. Choosing `1M` in the field runs the base model with the
long-context variant. Claude's catalog carries no figure for the default
window, so that entry reads `—`. A model that exists only as a `[1m]` variant
offers just `1M`. The conversation remembers the window you chose. More on [Claude](https://github.com/oar-sh/oar/wiki/Claude#context).
<kbd>Added in 0.9.18</kbd> A Claude API chat offers `1M` for a model whose window Anthropic
reports as 1M tokens or more, or whose 1M variant the Claude provider lists;
see [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#models).

For Copilot models that have a long-context window, the field offers it as a
second entry, and the pricing details under the composer follow the entry you
pick. The choice is stored with the message. The **New chat** dialog shows the
window read-only. A Claude Cloud chat
has no size to choose; the field is hidden.

A DeepSeek chat has one window, 1,048,576 tokens, which the field shows as
`1.05M` with nothing to choose. It compacts at 400K unless the
[auto-compact window](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#window) is set; see
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session).

<a id="effort"></a>

## Reasoning effort

The **Effort** field says how much the model may think before it answers. Higher
values mean more thinking before the answer. Its options are the ones the chosen
model supports, so they change when you change the model. The values below are
all there is; a model offers some of them:

| Value | Meaning |
|---|---|
| `none` | No effort is requested. Where the model lists `none` it is sent as such; otherwise the model runs with its own default. |
| `minimal` | The lowest tier a model offers, below `low`. |
| `low`, `medium`, `high` | Increasing effort. |
| `xhigh`, `max` | The highest tiers. |
| **Ultracode** | Claude only. See below. |

DeepSeek's levels are `low`, `high` (the default) and `max`, for every model;
see [below](#deepseek-controls).

**default.** A model that cannot turn reasoning off shows `none` as **default**.
Choosing it sends `none`, and the model runs with its own default reasoning.
Cursor models do this.

An effort is sent with each message. The field only offers values the model
takes. If a message names an effort the model does not take (an agent can do
this), Claude, Cursor, Grok and Claude Cloud use `none`. GitHub Copilot and
OpenAI refuse the message with an error. DeepSeek maps it to its own levels.
A message that names no effort gets `none`, or the first value of the list if
the model has no `none`; on DeepSeek it keeps the conversation's effort, or
`high`.

<a id="claude-controls"></a>

### Claude

Claude's **Effort** field offers `none` and the levels the model reports (`low`,
`medium`, `high`, `xhigh`, `max`). `none` requests no effort level.
**Ultracode** is added on models that support `xhigh`. Its tooltip reads
"xhigh effort plus multi-agent workflow orchestration — expect much higher
token use". It is not a level but a mode: the relay asks for `xhigh` effort and
turns on the session's [workflow orchestration](https://github.com/oar-sh/oar/wiki/Background-tasks#workflows), and leaving it turns that off.

Thinking has two switches of its own, per conversation, in the [**🧠** context
panel](https://github.com/oar-sh/oar/wiki/The-context-window#dialog): **Thinking** (on or off, default on) and **Thinking text**
(**Summarized** or **Hidden**, default summarized). **Hidden** only hides the
text. Turning thinking off is the control that saves tokens, and it applies to
the next CLI session, not mid-session. See
[Claude](https://github.com/oar-sh/oar/wiki/Claude#thinking-control).

<kbd>Added in 0.9.18</kbd> A Claude API chat has the same field and controls. Its levels
come from Anthropic's model list for the key: `none` and what the model
reports, plus **Ultracode** on `xhigh` models, or only `none` for a model that
reports no effort support. See [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#reasoning-effort).

<a id="deepseek-controls"></a>

### DeepSeek <kbd>Added in 0.9.17</kbd>

DeepSeek's models always think, so there is no `none`. The field offers
`low`, `high` and `max`; `high` is the default. A different effort restarts
the chat's Claude Code between turns. An effort from elsewhere, such as
`medium`, is mapped onto these three. There are no **Thinking** controls. The
mapping and the rest are on
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#reasoning-effort).

<a id="agents"></a>

## When an agent starts a session

An agent that starts a session on a relay with
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool#create-session)
can pass `model` and `effort`. If it passes no model, the new session takes
the model of the session the agent works in when the target relay offers it
for that provider (a `[1m]` Claude model matches its base model), Claude Cloud
and image sessions too. <kbd>Added in 0.9.43</kbd> Otherwise nothing is created: "Name a
model: <the ids on offer>. No session was created." Before 0.9.43 the
target's default model stood in, and a Claude Cloud session got the Claude
Cloud tab's **Default model**. A Claude Cloud session takes no effort. If the
target does not offer the caller's effort for that model, the session uses
the target's default effort.
[`send`](https://github.com/oar-sh/oar/wiki/relay_tool#send) takes the same two
parameters; without them the session keeps its own model and effort.

<kbd>Added in 0.9.13</kbd> A model the target relay does not list for the provider is
refused before anything is created or sent, with the close matches; Claude
also takes `opus`, `sonnet` and `haiku`, and a Copilot id with its effort,
such as `gpt-5.4-high`, runs as that model with that effort. See [Which
models are accepted](https://github.com/oar-sh/oar/wiki/relay_tool#models).

<kbd>Added in 0.9.13</kbd> Any message that reaches a conversation without a model, from
an agent or a script rather than the composer, runs on the conversation's
model, effort and [mode](https://github.com/oar-sh/oar/wiki/Relay-modes), and changes none of
them. Before, a Copilot conversation got the first model of the catalog for
such a message and kept it. When a Copilot conversation's model has left the
catalog, such a message is refused with *This conversation's model "…" is no
longer available. Choose a model and send again.* instead of switching to
another model.

<kbd>Added in 0.9.43</kbd> A message never runs on a default model. A message that names
no model keeps the chat's own. An old chat with no model of its own takes,
from the web UI, the model the composer shows. A schedule, a relay event or
an agent's `send` that names no model takes the model the chat's messages
last named; with none, it does not run. An agent's send to such a Copilot
chat is refused at once (`CONVERSATION_MODEL_REQUIRED`, "Choose a model in ⚙
and send again. Nothing was sent."), and a schedule's or a relay event's turn
fails with "This conversation has no model of its own, so this turn did not
run. Choose a model in ⚙ and send the message again." See [Upgrade notes for
0.9.43](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-43).

<kbd>Added in 0.9.45</kbd> A Claude, Claude API or DeepSeek chat with no model of its
own runs on its saved model preference. A send without a model the chat
offers runs on its pinned model, else on its saved preference (an old chat
may have only that), and pins it. A chat with neither is refused with 409
`CONVERSATION_MODEL_REQUIRED` and that provider's models, instead of a 400
*Claude model is not configured*. A saved or pinned `auto` counts as no model
for these providers, and starting such a chat on `auto` is refused with
`MODEL_REQUIRED`. Copilot's `auto` is unchanged.

<a id="by-provider"></a>

## By provider

| Provider | Model list | Change mid-conversation | Reasoning values | Extra controls |
|---|---|---|---|---|
| GitHub Copilot | Copilot CLI runtime | Yes | What the runtime reports for the model: `none` and `minimal` to `xhigh`, as the model has them | **Context window**, where the model has a long window |
| OpenAI | Endpoint's `/models` | Until the first message | By the model's name: `gpt-5*`, `codex*`: `none`, `low`, `medium`, `high`, `xhigh`; `o1*`, `o3*`, `o4*`: `low`, `medium`, `high`; others: `none` | None |
| OpenAI Image | Image models of the endpoint | Until the first message | **Quality**: `auto`, `low`, `medium`, `high` | **Size** instead of context window |
| Claude | Claude Agent SDK | Yes | `none` and what the model reports, plus **Ultracode** on `xhigh` models | `1M` context, **Thinking**, **Thinking text** |
| Claude API <kbd>Added in 0.9.18</kbd> | Anthropic's `/v1/models` for the key | Yes | As Claude, from Anthropic's list | As Claude |
| Claude Cloud | Claude's list | Yes | None to choose | None |
| Cursor | Cursor Agent SDK | Yes | What each model reports; some show `none` as **default** | None |
| Grok | Grok CLI | No | What the model reports, otherwise `none`, `low`, `medium`, `high`. Any value but `none` is passed to the Grok CLI as a hint, which may ignore it | None |
| DeepSeek | DeepSeek's `/models` | Yes, between turns | `low`, `high` (default), `max` for every model | None; one window, shown as `1.05M` |

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/models-and-reasoning/">oar.sh/docs/providers/models-and-reasoning/</a>. Changes made here are overwritten.</sub>
