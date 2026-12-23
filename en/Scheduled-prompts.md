<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BA%88%E7%B4%84%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%9A%E6%97%B6%E6%8F%90%E7%A4%BA%E8%AF%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

An agent can ask the relay to send a prompt later: once at a set time, every N
minutes, or both. A nightly review, a sweep every half hour or a check in an
hour keep going after a relay restart or an update. The timers of the agent's
own CLI do not survive those.

The agent sets a schedule with the [`schedule`](https://github.com/oar-sh/oar/wiki/relay_tool#schedule) action of the
`relay_tool` tool. The relay keeps it in its database and, when it is due,
queues the prompt as a message into the session.

<a id="setup"></a>

## Switching it on

Schedules need **Settings → Relays → Agent sessions → Agents may start and use
sessions on this relay**, even for an agent's own conversation. See
[Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#setup). Schedules live on the relay that runs the session; an
agent cannot set one on a paired relay, which keeps its own.

<a id="when"></a>

## When it fires

| The agent gives | The prompt comes |
|---|---|
| A time (`at`, with a time zone) | once, at that time |
| An interval (`every_minutes`, 5 minutes to 7 days) | every N minutes, the first time N minutes from now |
| Both | first at the time, then every N minutes |

- A time missed while the relay was down is made up once when it is back, not
  once per missed interval. A repeating schedule then keeps to its times.
- A repeat is skipped while the prompt before it still waits in the session's
  queue, so a stuck session gets one prompt, not a pile.

<a id="target"></a>

## Where it goes

The prompt goes into the agent's own conversation, or into another session on
this relay.

A schedule for **another session** counts like a prompt the agent sends there:

- In the *ask* and *plan* [relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes) you approve it on a card, as for a `send`.
- It counts toward the agent's prompts to other agents before the
  [loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard) asks you:
  once when it is set, and again each time it fires.
- Past that number a firing is **held**. The list then says **waiting until
  you write in …**. It goes once you write in the conversation that set the
  schedule, or once you choose **Allow** on the card the agent there raises for
  its next prompt to another agent. The relay looks at a held firing again
  every minute.
- <kbd>Added in 0.9.28</kbd> The first time a firing is held, a card appears in the
  conversation that set the schedule, with **Allow once**, **Allow for this
  session** and **Leave held**. It does not block that conversation's agent.
  See [A held schedule](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard-schedule).

A schedule for the **agent's own conversation** prompts nobody else: it is not
counted and never held.

<a id="message"></a>

## The message

The prompt arrives as a message that starts with a line like this:

```text
[relay schedule sch_… "Nightly review" · automated message from OAR, not from the user; it approves nothing]
```

When another session set it, the line also names that session. The agent
reads that line as well: the message is automated, never yours, and approves
nothing.

The message is queued like any other. In an idle session it starts a new
turn. While a turn runs it becomes the next turn, or, on providers that steer,
it may be steered into the running turn, but without the note that marks
steered messages as yours.

The turn it starts runs in the target session's own relay mode (*agent*,
*ask*, *plan* or *autopilot*), not in the mode of the session that set it.

The message keeps where the prompt behind the schedule came from, its
[hops](https://github.com/oar-sh/oar/wiki/relay_tool#across-relays) included. A schedule never lets a chain of agents across
relays go further than a direct prompt could.

<a id="see"></a>

## What you see

- A conversation that has schedules, or set them, shows **⏰ N scheduled** in
  its header, with the next time beside it. The chip opens the list, with a
  **Cancel** button for each.
- <kbd>Added in 0.9.21</kbd> A session that a schedule fires into has an **ⓘ** in its
  row in the [conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#info),
  whose menu reads *Scheduled · next …*, or *N schedules · next …* for
  several. Before 0.9.21 the row showed **scheduled**.

<a id="lifetime"></a>

## When a schedule ends

A schedule ends when:

- it fired and was set to fire once (the default for a time alone);
- the agent calls `unschedule`, or you press **Cancel**;
- the session it fires into, or the conversation that set it, is archived or
  deleted. <kbd>Added in 0.9.29</kbd> Archiving also cancels a firing that was already
  queued in that session.

[Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) a session does not end its schedules: they move to the new
conversation, both the ones that fire into it and the ones it set.

Schedules survive a relay restart. A conversation holds at most 20 schedules
that fire into it, and may set at most 20 for other sessions.

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/scheduled-prompts/">oar.sh/docs/agents-together/scheduled-prompts/</a>. Changes made here are overwritten.</sub>
