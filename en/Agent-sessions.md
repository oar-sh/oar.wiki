<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

With agent sessions switched on, an agent can hand parts of its task to other
sessions on the same relay. It starts them, gives each a prompt, waits for
them and reads what they answer. Every session it starts is an ordinary
conversation in your list: you can open it, read along, answer its questions
and stop it.

Typical uses:

- **Split a job.** "Start one session per package that updates its
  dependencies and runs the tests, then tell me which ones failed."
- **Get a second opinion.** "Have a session with another model review this
  plan before you start."
- **Use another provider.** "Let a Cursor session write the migration, and
  check its result yourself."
- **Work in another folder.** "Start a session in the docs repository and have
  it update the install page to match."

No second relay is needed for this. For sessions on *another* relay, the relays
have to be [paired](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#pairing); see
[Naming a relay](https://github.com/oar-sh/oar/wiki/relay_tool#relay).

<a id="setup"></a>

## Switching it on

It is off by default.

1. Open [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings#relays).
2. Under **Agent sessions**, turn on **Agents may start and use sessions on
   this relay**.

The relay needs at least one enabled provider for this. From then on, agents
on this relay can list and read every session here, prompt one, start one,
wait for it, answer its question, stop its turn and archive it. Turning the
switch off closes the relay to them again.

> [!NOTE]
> **A conversation that was already open**
>
> <kbd>Added in 0.9.44</kbd> `relay_tool` is in every session, on every provider but Claude
> Cloud (its sandbox has none, as before), and the relay judges each call when
> it comes. A conversation that was running before
> you turned the switch on can start sessions without a restart. Before 0.9.44
> a session learned whether it had the tool when its agent process started, and
> such a conversation needed its agent started again: [**Kill session**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#kill) in the
> conversation's `︙` menu did that, and so did a relay restart. A session
> whose agent started while the relay restarted or was busy could also be
> without the tool until its agent started again.

<a id="approval"></a>

## The approval card

The first time an agent in a conversation wants to start a session, it has to
ask you. An [approval card](https://github.com/oar-sh/oar/wiki/Question-cards#approvals) appears in that conversation and names the
provider, the folder or repository, and the prompt:

```text
This agent wants to start sessions on this relay (claude, the default folder).
Sessions it starts use this relay's accounts.
```

| You choose | What happens |
|---|---|
| **Allow** | The session starts. The agent of this conversation may start further sessions without asking again, also after a relay restart. |
| **Deny** | That one call is refused. |

<kbd>Added in 0.9.16</kbd> When the agent names a [session group](https://github.com/oar-sh/oar/wiki/Session-groups#agents) for the new session, the
card's details line says where it goes, for example `Group: Release 2.4 (grp_…)`.
The group is looked up before the card appears; one that does not exist is
refused without a card. <kbd>Added in 0.9.34</kbd> A name that is not a group yet makes
one only with your leave; see [Session groups for agents](#groups).

The approval belongs to the conversation, not to the relay: an agent in
another conversation asks for its own.

In the *ask* and *plan* [relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools) you are asked more often. There, every
action that changes something asks first: starting a session, prompting one,
answering its question, <kbd>Added in 0.9.16</kbd> changing its settings, stopping and
archiving it.

<a id="rules"></a>

## The rules

| Rule | |
|---|---|
| At most 4 at work | Of the sessions one conversation's agent started, 4 may have a turn queued or running at the same time. A fifth is refused until one of them has finished. |
| One level only | A session that an agent started cannot start sessions itself, <kbd>Added in 0.9.16</kbd> unless you allow it for that session ([below](#may-create)). |
| Not on itself | An agent cannot prompt, stop, archive, wait for or answer the conversation it runs in, <kbd>Added in 0.9.16</kbd> nor change its settings. |
| <kbd>Added in 0.9.16</kbd> Changing settings | An agent changes the settings of the sessions its own conversation started freely. Any other session, yours or another agent's, needs your **Allow** once per conversation. See [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool#update-session). |
| The loop guard | When an agent has sent 30 prompts to other agents without a message from you in between, the next one asks you on a card. <kbd>Added in 0.9.28</kbd> The number is a setting. See [The loop guard](#loop-guard). |
| Your accounts | Sessions an agent starts run on this relay's provider accounts and count against their [usage](https://github.com/oar-sh/oar/wiki/Check-Usage). |
| Nothing is cleaned up for you | The relay never archives these sessions by itself. They stay in your list until you archive or delete them, or the agent archives one. |

<a id="may-create"></a>

## Letting a started session start sessions <kbd>Added in 0.9.16</kbd>

A session that an agent started cannot start sessions of its own. To lift
that for one such session, open its [**🧠** dialog](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) and switch on **Agents in this
conversation may start sessions (even though an agent started it)**. The
switch shows only for sessions an agent started.

The other rules still apply to it: at most 4 at work, your **Allow** for the
first session, and **Agents may start and use sessions on this relay**. Only
you can set the switch: an agent, of this relay or of a paired one, is
refused. Agents see it as `"mayCreateSessions": true` in `list_sessions` and
`read_session`.

<a id="what"></a>

## What an agent can start

A session with any [provider](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) that is enabled on the relay: GitHub Copilot,
OpenAI, Claude, Claude API, Cursor, Grok, DeepSeek or Claude Cloud. <kbd>Added in 0.9.25</kbd> An OpenAI Image
chat too: see [Images](#images). Before 0.9.25 an agent could not start one.

- **In a folder.** The agent can name the working folder. If it names none,
  the session gets the relay's default folder.
- **In a repository, for Claude Cloud.** A cloud session takes a GitHub
  repository and optionally a branch instead of a folder. It works on a fresh
  clone in a sandbox at Anthropic, so the agent has to tell it which branch to
  work on and to push.

The agent can also choose the model, the relay mode and the reasoning effort.
What it leaves out follows the session it works in.

<kbd>Added in 0.9.20</kbd> When you ask for it, the agent can start a session as
[plan-only](https://github.com/oar-sh/oar/wiki/Relay-modes#plan-only), or lock an existing one:
agents then cannot take it out of *plan*, and an agent that names
another mode for it is refused with `plan_only`. The agent of a plan-only
conversation counts as in *plan* itself, so its write actions ask you first
and a session it starts without naming a mode begins in *plan*. Details are in
[the reference](https://github.com/oar-sh/oar/wiki/relay_tool#plan-only).

<kbd>Added in 0.9.20</kbd> A prompt to an existing session keeps that session's relay mode
unless the agent names one. Before 0.9.20 it ran in the agent's own mode, so a
*plan* agent put the sessions it prompted into *plan*.

A new session knows nothing of the conversation it was started from. It gets
only the prompt the agent writes for it. If a started session seems to lack
context, that is the place to look: open it and read the first message.

<a id="images"></a>

## Images <kbd>Added in 0.9.25</kbd>

An agent can start an [OpenAI Image chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image),
on this relay or on a paired one, and prompt it: "Have an image session draw
two hero pictures for the docs site in landscape, then put the better one into
`docs/assets/`." It is the same chat you would start yourself, so you can open
it and watch the pictures come, with their previews and the cost line.

- **The chat.** The agent asks for provider `openai` and passes `images` or
  `image`: an `image` with only a preset, or even `{}`, is enough. Without a
  model the chat then runs on the relay's image default (see [Starting
  one](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-start)). Provider `openai` alone starts a
  text chat with the OpenAI agent instead.
- **The options.** For each prompt it can set the size, quality, count (1 to
  4), format and background, or name a [preset](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-presets),
  yours included. It can also set a chat's own defaults, which every later
  prompt starts from.
- **Pictures to work from.** It can attach up to 4 PNG, JPEG or WebP files of
  up to 20 MB each, as paths on the relay that runs the image chat. A refused
  file sends nothing; when the agent was starting a new image chat, the chat
  is there without its first prompt, and the agent can send to it again. Only two
  kinds of file are taken: files inside the image chat's working folder, and
  pictures that a session on that relay generated. The relay follows links to
  the real file and refuses one that leads elsewhere. It never reads its own
  data folder, uploads, database or config file, network paths, or a file whose first bytes
  are not a PNG, JPEG or WebP, whatever its name says.
- **What comes back.** The reply lists the pictures with their paths on that
  relay, so the agent can attach one to its next prompt or copy it into the
  project. When the model wrote no text, the reply reads like `1 image ·
  1536x1024 · gpt-image-2`. Previews never reach the agent.
- **Cost.** The agent's image turns count toward the relay's [daily
  cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap). Once it is reached, the agent's
  prompt is refused and nothing is sent; the agent is told to ask you, and only
  you can allow more for the day. It can read today's image spend with the
  `usage` action.

A paired relay must run 0.9.25 or later for this; an older one is refused
before anything is created or sent. The parameters are in [the
reference](https://github.com/oar-sh/oar/wiki/relay_tool#images).

<a id="what-you-see"></a>

## What you see

- **In the header**, a session an agent started carries **via agent ·
  "title"** under its title, with the title of the conversation the agent runs
  in; clicking it opens that conversation. <kbd>Added in 0.9.21</kbd> **In the
  [conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#info)** its row has an
  **ⓘ** whose menu reads *Started by an agent in “title”* and opens that
  conversation too. Before 0.9.21 the row carried the **via agent** line.
- <kbd>Added in 0.9.11</kbd> **In a group.** The session sits indented under the
  conversation that started it, in a [session group](https://github.com/oar-sh/oar/wiki/Session-groups) whose head row sums up
  what runs and what waits for you. <kbd>Added in 0.9.16</kbd> When the agent named an
  existing group, the session sits in that group instead. <kbd>Added in 0.9.34</kbd> With
  your leave, an agent can also [make a new group](#groups) for it.
- **On the messages**, a prompt the agent sent carries a badge with the same
  marker and the agent's model, so you can tell it from a message of your own.
- **In the agent's reply**, each call shows as an activity line with a 🛰️:
  the action and the session it went to.
- **Questions.** If a started session asks a question, its card waits in that
  session as usual. The agent that started it is told about the question; it
  is instructed to bring it to you rather than answer it, unless you told it
  to decide by itself.

<a id="waiting"></a>

## How long an agent waits

When an agent prompts a session, it waits for the reply for a while and gets
whatever is there when the time is up; it can then wait again. The slider
**Longest wait per tool call**, under the switch, sets the longest single
wait: 10 minutes by default, from 2 to 60 minutes.

The limit also applies when this relay's agents wait for a session on a paired
relay, which is why the slider can be moved whether or not the switch is on.

A turn that waits still counts toward **Max turn duration** under [**Settings →
General**](https://github.com/oar-sh/oar/wiki/Settings#general). For work that takes longer than a turn should, an agent can
[watch the sessions](https://github.com/oar-sh/oar/wiki/relay_tool#watching)
instead and be woken when they are done.

<kbd>Added in 0.9.28</kbd> A reply the agent did not wait for is not lost. When it sent
the prompt without waiting, or its wait ran out, the reply comes into its
conversation by itself later, as a
[late reply](https://github.com/oar-sh/oar/wiki/Watching-sessions#late-replies).

<a id="loop-guard"></a>

## The loop guard

Agents that prompt each other could go on without end. The loop guard stops
that: once the agent of a conversation has sent a number of prompts to other
agents without a message from you in between, its next one waits for your
go. It counts prompts to sessions on this relay and on paired relays, whether
or not **Agents may start and use sessions on this relay** is on. Sending a
prompt, starting a session and a [scheduled
prompt](https://github.com/oar-sh/oar/wiki/Scheduled-prompts#target) into another session
each count. <kbd>Added in 0.9.16</kbd> Only a message you wrote counts as yours: relay
events, the usage-limit follow-up and the note after a restart do not reset
the count.

<a id="loop-guard-setting"></a>

### The setting <kbd>Added in 0.9.28</kbd>

<a href="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-loop-guard.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46" alt="OAR Settings on the Relays tab, Agent sessions: the switch for agent sessions, Longest wait per tool call, the Loop guard field set to ask after 30 prompts, and a Loop guard off for row with a Revoke button"></picture></a>

**Loop guard** under **Agent sessions** in [**Settings →
Relays**](https://github.com/oar-sh/oar/wiki/Settings#relays) sets after how many prompts the
next one asks you: 30 by default, from 10 to 500 in steps of 10, or 0 to never
ask. The label beside it reads *Ask after 30 prompts*, or *Never ask* at 0. A
change applies at once, also to a count already running. The count itself is
kept in memory: a relay restart starts it at 0 for every conversation. Before
0.9.28 the limit was 30 and could not be changed.

<a id="loop-guard-card"></a>

### The card

The card appears in the conversation of the agent that wants to go on, in any
[relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools):

```text
The agent has sent 30 prompts to other agents since your last message. Let it go on?
```

| You choose | What happens |
|---|---|
| **Allow** | That prompt goes through, and the count starts again. |
| **Allow for this session** <kbd>Added in 0.9.28</kbd> | The same, and the loop guard stops asking in that conversation until you revoke it. This holds across relay restarts, moves with the conversation when it is [compacted](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation), and ends when the conversation is archived or deleted. |
| **Deny** | That prompt is refused. |

<kbd>Added in 0.9.28</kbd> Under the **Loop guard** setting, **Loop guard off for:** lists
every conversation you answered **Allow for this session** for, each with
**Revoke**. **Revoke** makes the loop guard count and ask in it again.

<kbd>Added in 0.9.28</kbd> A loop guard card always sends a
[push notification](https://github.com/oar-sh/oar/wiki/Push-notifications) from the relay it is on,
also while an OAR tab is open. Before 0.9.28 a tab open on any session counted
as having seen it, so neither that relay nor a paired one pushed it, and the
agent could wait on the card unnoticed.

<a id="loop-guard-reports"></a>

### Reports to the session that started it <kbd>Added in 0.9.28</kbd>

A session that an agent started may report back without counting. Its `send`
to the session whose agent started it is not counted while its turn holds at
least one prompt of that session and nothing but those prompts and your own
messages. A turn with a relay event, a scheduled prompt or a continuation in
it still counts, and so do the starting session's own prompts to it.

<a id="loop-guard-schedule"></a>

### A held schedule <kbd>Added in 0.9.28</kbd>

A [schedule](https://github.com/oar-sh/oar/wiki/Scheduled-prompts) that fires into another
session counts like a prompt. When the loop guard holds it, one card appears in
the conversation that set the schedule. It is an urgent
[ask](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox), so it is also in the
[Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox) and sends a push notification:

```text
Schedule '<schedule>' into '<session>' is held by the loop guard (30 prompts since your last message).
```

| You choose | What happens |
|---|---|
| **Allow once** | The count starts again, so the held firing can go. |
| **Allow for this session** | The loop guard stops asking in that conversation, as above. |
| **Leave held** | The firing stays held until you write in the conversation that set it. |

The card does not block that conversation's agent. It is withdrawn when a
firing of that conversation goes again; after an `unschedule` it stays until
you answer or dismiss it.

<a id="groups"></a>

## Session groups for agents <kbd>Added in 0.9.34</kbd>

An agent that starts a session or moves one with `relay_tool` may name a
[session group](https://github.com/oar-sh/oar/wiki/Session-groups#agents) that is not there yet.
Joining a group that is already there needs nothing more. A new group is made
only with your leave, given in one of three ways:

- **Create session groups** at **Always allow** in
  [**Settings → Relays → Agent sessions**](#groups-setting);
- an earlier **Allow for this session** in that conversation;
- a card on the agent's running turn.

Without your leave nothing is created, started or changed, and the agent is
told why. Your answer is given on the relay the agent runs on, also for a
group on a paired relay.

<a id="groups-card"></a>

### The card

While **Create session groups** is at **Ask**, the card appears in the
conversation of the agent that wants to make the group:

| You choose | What happens |
|---|---|
| **Allow once** | That one group is made. |
| **Allow for this session** | That group is made, and this conversation's agents may make groups from now on without asking. |
| **Always allow** | That group is made, and every agent on this relay may make groups without asking: **Create session groups** is set to **Always allow**. |
| **No** | Nothing is created, started or changed. |

**Allow for this session** ends with its conversation, when you archive or
delete it.

<a id="groups-setting"></a>

### The setting

Under **Agent sessions** in [**Settings →
Relays**](https://github.com/oar-sh/oar/wiki/Settings#relays), **Agent rights** holds this right:

- **Create session groups**: **Ask** (the default) shows the card above;
  **Always allow** lets every agent on this relay make groups without asking.
- Below it, the sessions you answered **Allow for this session** for, newest
  first, each with **Revoke**. **Revoke** makes the card ask in that session
  again.

<a id="groups-rules"></a>

### What stays the same

- An id that is not there, or a name several groups share, is refused, and
  nothing is created.
- A paired relay that runs an older OAR makes no groups for agents: a session
  started there lands in no group, and the agent is told so; moving a session
  there into a group that relay does not have is refused, and nothing is
  changed.
- A group an agent made goes once its last session leaves it.
- Renaming, dissolving and rearranging groups stay yours.

<a id="by-provider"></a>

## By provider

| Provider | Can start and use other sessions | Can be started by an agent |
|---|---|---|
| Claude | yes | yes |
| GitHub Copilot and OpenAI | yes | yes |
| Cursor | yes | yes |
| Grok | yes | yes |
| DeepSeek <kbd>Added in 0.9.17</kbd> | yes | yes |
| Claude Cloud | no: the relay's tools do not reach into the cloud sandbox | yes, with a repository instead of a folder |
| OpenAI Image | no | <kbd>Added in 0.9.25</kbd> yes, see [Images](#images) |

Apart from that, agent sessions work the same for every provider.

<a id="troubleshooting"></a>

## If it does not work

| What happens | Why, and what to do |
|---|---|
| The agent says it has no tool for this | The switch is off, or the conversation's agent started before you turned it on. See [Switching it on](#setup). |
| The agent reports `REMOTE_RELAY_SESSION_LIMIT` | Four of its sessions are still at work. It has to wait for one to finish. |
| The agent reports `REMOTE_RELAY_NESTED_SESSION` | The agent itself runs in a session that an agent started. Only your own conversations' agents can start sessions. |
| The agent reports `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | The provider it asked for is not enabled on this relay. <kbd>Added in 0.9.18</kbd> On a [billing switch](https://github.com/oar-sh/oar/wiki/relay_tool#send-billing), also: Claude API or Claude is not set up, or this month's [cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap) is reached; `remoteCode` names which. |
| <kbd>Added in 0.9.34</kbd> The agent reports `AGENT_RIGHT_REQUIRED` | It named a session group that is not there, and you did not allow it to make one. Nothing was changed. See [Session groups for agents](#groups). |
| The agent's turn ends while it waits | The wait ran into **Max turn duration**. Ask it to use shorter waits, or to watch the sessions instead. |

All codes are listed under
[Errors](https://github.com/oar-sh/oar/wiki/relay_tool#errors).

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/agent-sessions/">oar.sh/docs/agents-together/agent-sessions/</a>. Changes made here are overwritten.</sub>
