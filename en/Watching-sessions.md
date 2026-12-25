<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

An agent can watch other sessions instead of checking on them again and
again. It subscribes, goes on with its own work or waits, and OAR wakes it
when something happens in the watched sessions: a question waits for an
answer, a turn fails, a session replies, a background task ends. The wake-up
is a short message that OAR writes into the watcher's conversation.

Typical requests:

- **Babysit a batch.** "Watch the three review sessions. Wake me when one asks
  a question or fails, and sum up the replies when they are all done."
- **Wait for a long job.** "Start the full test run in a session and watch it.
  Tell me when its background task finishes, and say so if it fails."
- **Keep an eye on another machine.** "Watch the nightly deploy session on
  `build-box` and tell me about errors."

The sessions can be on this relay (with
[agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions) switched on) or on a
[paired relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing). Every provider can watch except Claude Cloud and OpenAI Image, whose
sessions cannot subscribe (see [By provider](#by-provider)). The tool itself,
`relay_tool`'s `subscribe`, is listed in
[Watching sessions](https://github.com/oar-sh/oar/wiki/relay_tool#subscribe) in
the reference; this page explains what you see and what you control.

<a id="events"></a>

## What wakes a watcher

A subscription names the sessions to watch, or *all* sessions of a relay,
sessions created later included. It can ask to be told about:

| Event | In your words |
|---|---|
| Question | A watched session waits for an answer or an approval. The message carries the question and its options. <kbd>Added in 0.9.16</kbd> For a [question that does not block](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox), the subscription is told your answer later too. |
| Error | A turn failed, a [usage limit](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) was hit, or the session's agent process died. |
| Reply | A session finished a turn. The message carries the start of the reply. |
| Task started, finished, failed | A [background agent or shell task](https://github.com/oar-sh/oar/wiki/Background-tasks) of a watched session started (only if the subscription asks for it), finished or failed. A shell command that exits non-zero counts as failed. |
| Stalled | A session has been quiet while it still works. |
| All idle | Nothing runs in the watched sessions any more. |
| <kbd>Added in 0.9.20</kbd> Plan card settled | You settled a [plan card](https://github.com/oar-sh/oar/wiki/The-plan-board) of a watched session with one of its buttons, **Stop here** included. The message names the card, the button and the message it queued. |
| <kbd>Added in 0.9.48</kbd> Session stopped while idle | The relay [stopped an idle session's worker](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#idle-stop). Only if the subscription asks for it. |
| <kbd>Added in 0.9.48</kbd> Bot message | A linked [Telegram chat](https://github.com/oar-sh/oar/wiki/Telegram-bots) sent a text or pressed a card's button. Only if the subscription asks for it; it needs no sessions, and only for this relay. The message still reaches its session. |
| <kbd>Added in 0.9.39</kbd> Tab shared, tab no longer shared | You shared a tab in a [linked browser](https://github.com/oar-sh/oar/wiki/Browser-link#events), or a tab stopped being shared: closed, paused, expired or disconnected. Only if the subscription asks for it; it needs no sessions. On a paired relay only while that relay lets this one use its linked browsers. |

<kbd>Added in 0.9.13</kbd> A subscription that names no events is not woken by a shell
command or monitor that ended well: a busy session ends one every minute or
so, and each would cost the watcher a turn on its whole context. Finished
sub-agents and failed tasks still wake it. An agent that must follow every
command asks for every task end. Subscriptions made earlier without naming
events switch to this default by themselves; those that named their events
keep them.

A settled plan card is part of the default too. Subscriptions made with the
earlier default get it as well. Its line reads, for example:

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

After **Stop here** the line ends `nothing queued)` instead of naming a
message.

The exact event names, and the options a subscription has (a regular
expression that replies and task results must match, ending after it fired
once, the quiet time before *stalled*), are in the
[reference](https://github.com/oar-sh/oar/wiki/relay_tool#events).

The watcher's own conversation is never watched, so its own turns cannot wake
it.

> [!NOTE]
> **A subscription only notifies**
>
> It approves nothing and answers nothing. A watched session's question stays
> open until you or the agent that is allowed to answer it does so, exactly as
> before. An approval card in a watched session can only be answered by you; the
> event says so.

<a id="approval"></a>

## The approval card

The first time an agent in a conversation subscribes to sessions of a relay,
it has to ask you. An [approval card](https://github.com/oar-sh/oar/wiki/Question-cards#approvals) appears in that conversation:

```text
This agent wants to watch “Review: server/” (3f9c…), “Review: web/” (a12b…) and be woken by their events.

Events: question_asked, error, turn_end, subagent_finished, task_failed, stalled, all_idle, board_settled
```

| You choose | What happens |
|---|---|
| **Allow** | The subscription is created. The conversation's later subscriptions to sessions of the same relay need no new card. |
| **Deny** | The subscription is refused. The agent is told, and goes on without it. |

Special cases:

- **All sessions.** A subscription to `all` is always spelled out ("ALL
  sessions of this relay, including ones created later"; <kbd>Added in 0.9.16</kbd> with
  "except N it leaves out" when it [leaves sessions out](#fewer-wakeups)). If the first card
  was not for `all`, a later subscription to `all` asks again. If it was,
  Allow covers every later subscription, `all` included.
- **A paired relay.** The card names the relay. Each relay is asked on its
  own, and nothing is asked on the other relay.
- **Taking over.** An agent that replaces another watcher can hand over every
  subscription of the old one. This always asks, however many cards you
  allowed before. The card says how many subscriptions move and from which
  session; the old session stops getting their events, and the subscriptions
  keep their settings. Your Allow also counts as the approval for
  subscriptions on the relays involved, `all` included if one of them watched
  all sessions.

<kbd>Added in 0.9.16</kbd> The card also names a subscription's options: *once*, *heartbeat
every N min*, *digest every N min* and *quiet HH:MM–HH:MM* with the time zone.

The card shows in every [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes): it does not depend on *ask*, *plan* or
*agent*. The approval belongs to the conversation and is kept across a relay
restart.

<a id="see"></a>

## What you see

<a id="chip"></a>

### The chip and its list

While a conversation has subscriptions, its header shows **watching N
sessions**, counting every distinct session it watches. With a subscription
to all sessions it reads **watching all sessions**, followed by **(+N
listed)** when the conversation also lists sessions by name. <kbd>Added in 0.9.16</kbd> A
small hint beside it shows a subscription's options, **digest N min** or
**quiet HH:MM–HH:MM**, at most two. Click the chip to open the
list: one row per subscription, with the sessions (or the relay), the events,
and whether it is *once* or has a heartbeat, <kbd>Added in 0.9.16</kbd> a digest, quiet
hours or sessions left out (*N left out*). **Unsubscribe** ends that
subscription at once, without asking the agent.

<a id="badge"></a>

### The watched badge

A session that another conversation watches by name carries a **watched**
badge in its header. Hover it to see who watches; an
agent on a paired relay shows as its session and relay. <kbd>Added in 0.9.21</kbd> In the
[session list](https://github.com/oar-sh/oar/wiki/The-conversation-list#info) its row has an **ⓘ**
whose menu says *Watched by …*; before 0.9.21 the row carried the badge. A
subscription to *all* sessions adds nothing in the session list, only the
badge in each session's header. A subscription of yours on a paired relay adds no badge on your side.
<kbd>Added in 0.9.16</kbd> A session that a subscription to all leaves out shows no
badge for it.

<a id="rows"></a>

### Event rows

In the watcher's transcript an event is a compact row tagged **relay event**,
never one of your messages. It is folded to one line such as:

```text
relay event   3 events · question, reply
```

Open it to read the lines, for example:

```text
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
```

A row with a question or an error stays open. A row that gathers events held
back by the hourly limit starts with **Digest**; <kbd>Added in 0.9.16</kbd> so does one a
subscription's digest gathered, and one held during quiet hours starts with
**After quiet hours**. A row tagged **replayed**
holds events a paired relay kept while the link was down.

Behind the row is a message that starts with a line saying it is automated, not
from you, and that it approves nothing. The agent reads that line too.

<a id="delivery"></a>

### When the watcher is busy

- **Idle.** The message starts a new turn.
- **In the middle of a turn.** On Claude, on DeepSeek and on GitHub Copilot
  and OpenAI, the message is steered into the running turn. On the
  other providers it waits and becomes the next turn. Events that arrive
  while a message is still waiting are added to it, so a busy watcher gets one
  follow-up, not one per event.

<a id="pacing"></a>

## Pacing

Every wake-up costs the watcher a turn, so OAR limits them.

- **Bundling.** Events within 30 seconds arrive as one message.
- **Hourly cap.** After 20 wake-ups within the last hour, the rest is held and
  sent as a digest every 10 minutes. Wake-ups of 30-second bundles resume as
  soon as fewer than 20 wake-ups fall within the last hour.
- **Never held back.** A question, <kbd>Added in 0.9.16</kbd> your answer to an ask, and an error always come at once, past the
  cap too. They still count toward it.
- **Stalled.** A session counts as stalled when it has been quiet for 15
  minutes (or the time the subscription chose) while a turn or background
  task still runs. It is reported once per quiet spell. A session that waits
  for an answer is not stalled: its question was already reported.
- **Heartbeat.** If the agent asked for one, it gets a message at that
  interval while a watched turn or task runs, and none while everything is
  idle. It tells the watcher that its watching works. A heartbeat is not held
  for the digest and does not count toward the cap.

The same numbers are in
[How events arrive](https://github.com/oar-sh/oar/wiki/relay_tool#delivery) in the
reference.

<a id="fewer-wakeups"></a>

### Fewer wake-ups <kbd>Added in 0.9.16</kbd>

An agent can ask for fewer wake-ups per subscription. A question and an error
still come at once; everything else waits.

| Option | What it does |
|---|---|
| **Digest** (`digest_minutes`, 1 to 1440) | The subscription's events come as one message every N minutes, the next one N minutes after the last at the earliest. |
| **Quiet hours** (`quiet_hours`, for example `{"from":"23:00","to":"06:00","tz":"Europe/Berlin"}`) | A daily window in a time zone, which may run past midnight and follows the clock changes. What happens inside it comes as one message when the window ends, marked as held during quiet hours. No heartbeat is sent inside it. |
| **Leaving sessions out** (`exclude`, up to 50 session ids) | A subscription to all sessions ignores these, also for "nothing runs any more" and the heartbeat. |

On the night the clocks go back and the end time comes twice, the window ends
the first time and is not entered again in the repeated hour; on the night
they go forward and skip the end time, it ends the moment they jump. One
limit: a start time inside the repeated hour starts the window on the first
pass, and on the second pass the minutes before the start time count as
outside it.

**No echo.** When the watcher prompts a session itself and waits for the
finished reply (from `send`, `create_session` or a later `wait`), that turn's
reply does not wake it a second time. Its errors and questions still do.
<kbd>Added in 0.9.28</kbd> A prompt it did not wait for brings its reply as a [late
reply](#late-replies) instead of a `turn_end`. Before 0.9.28 such a prompt woke
the watcher with the turn's `turn_end`.

Held events survive a relay restart, and the hourly cap still applies on top.
The agent sees with [`list_subscriptions`](https://github.com/oar-sh/oar/wiki/relay_tool#list-subscriptions) how many events each subscription
holds and when they are due. The details are in
[Fewer wake-ups](https://github.com/oar-sh/oar/wiki/relay_tool#subscribe-options) in the reference.

<a id="lifetime"></a>

## How long a subscription lasts

A subscription ends when:

- the agent or you unsubscribe;
- the watcher's conversation is archived or deleted;
- a watched session is archived or deleted. A subscription that lists several
  sessions keeps the others, and ends with the last one;
- it was a *once* subscription and fired (with a regular expression, on its
  first match);
- for a paired relay, the pairing is removed: the subscriptions on that relay
  end at once.

Subscriptions and events not yet delivered survive a relay restart.

A conversation can hold 20 subscriptions at a time.

<a id="paired"></a>

## Sessions on a paired relay

Watching a session on a paired relay needs the same as any `relay_tool` call
there:

- the relay is [unlocked](https://github.com/oar-sh/oar/wiki/relay_tool#locked)
  in the conversation;
- its **Agents may** level for this relay is at least reading
  ([what a paired relay allows](https://github.com/oar-sh/oar/wiki/relay_tool#agents-may));
- the other relay accepts other relays' agents (**Accept prompts from other
  relays' agents**).

The card is asked here, as described above. The pairing needs to exist in one
direction only. Your relay fetches the events from the other one every few
seconds, and their lines start with the other relay's name:

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

If the other relay does not answer for a minute, the link counts as lost. The
other relay keeps what happens: up to 500 events per subscription, for up to
7 days. When it answers again, one row tagged
**replayed** brings them in, questions and errors first, between a `link_lost`
and a `link_restored` line. If more happened than it could keep, the last line
says how many were dropped. A subscription that nobody fetched for 7 days ends
there. <kbd>Added in 0.9.16</kbd> Replayed events keep to the subscription's digest and
quiet hours like any other; the last line then says how many of them come
later.

<kbd>Added in 0.9.16</kbd> The digest and quiet hours of a subscription to a paired relay
apply here, where the watcher is; the other relay is told which sessions are
left out. A paired relay on an older OAR does not know `exclude`: your relay
still drops those sessions' events, but that relay counts them for "nothing
runs any more", for stalls and in the heartbeat's list.

A paired relay that runs an older OAR answers that it needs an update.

<a id="late-replies"></a>

## Late replies <kbd>Added in 0.9.28</kbd>

An agent does not always wait for the session it prompts: it may send with
`wait_seconds: 0`, or its wait may run out before the reply is there. The reply
is not lost. The relay the agent runs on looks for it by itself and delivers
it into the agent's conversation as a relay event, `late_reply`, like the
events of a watched session: a new turn when the agent is idle, steered into
the running turn where the provider allows it, the next turn otherwise. No
subscription is needed.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **The reply** is the one a `wait` would have returned, up to 8,000
  characters. When the turn there was stopped or failed, the first line says so
  instead of "its reply follows".
- **Acknowledgments wake nobody.** A short reply that only acknowledges, such
  as `[ack] …` or "Received.", comes as one line with the agent's next relay
  event message, and wakes nobody.
- **One hop.** The late reply is no prompt: what the agent answers to it goes
  nowhere, and the turn it starts tells no watcher. To answer the other
  session, the agent sends again, and that counts for the [loop
  guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard) like any prompt.
- **How fast.** From a session on this relay it comes as soon as that turn
  ends. From a paired relay within 15 seconds while the prompt is young, then
  less often, for up to 7 days. The other relay may run any version.
- **Nobody to deliver to.** When the agent's conversation was archived or
  deleted, a session on this relay that replied is told once that its reply
  reached nobody. A compacted conversation hands its late replies to the new
  one.

The exact rules and timings are in the
[reference](https://github.com/oar-sh/oar/wiki/relay_tool#late-replies).

<a id="by-provider"></a>

## By provider

Which sessions can be watched does not depend on the provider: any session of
the relay can be. What differs is the session that watches.

| Provider of the watching session | Can subscribe | Event while a turn runs |
|---|---|---|
| Claude | yes | steered into the running turn |
| DeepSeek <kbd>Added in 0.9.17</kbd> | yes | steered into the running turn |
| GitHub Copilot, OpenAI | yes | steered into the running turn |
| Cursor | yes | becomes the next turn |
| Grok | yes | becomes the next turn |
| Claude Cloud | no: it has no `relay_tool` | |
| OpenAI Image | no: it calls the Images API and runs no agent | |

Which providers get `relay_tool` at all is in
[Agent tools](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider).

> [!NOTE]
> **Sessions that started before the update**
>
> A session worker builds its tools when it starts. A conversation whose agent
> was already running when you updated to 0.9.10 has no `subscribe` until it is
> restarted: [**Kill session**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#kill) on an idle session is enough.

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/watching-sessions/">oar.sh/docs/agents-together/watching-sessions/</a>. Changes made here are overwritten.</sub>
