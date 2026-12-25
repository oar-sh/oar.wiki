<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Every conversation has its own agent, running in a background process on the
relay's machine. The conversation itself, its history, queue and draft, lives
in the relay. This page explains how the two fit together, so you know what a
**Kill session**, a relay restart or a reboot costs you and what comes back by
itself.

The short version: nothing you wrote is lost. The next message to a
conversation starts its agent again if it is not running, and the agent
continues the provider's own session, not a blank one.

<a id="worker"></a>

## The agent process of a conversation

OAR calls this process the session worker. You do not start it. The relay
starts it when a conversation needs it, usually with your first message, and
the worker connects back to the relay to receive messages and report the
reply. On Linux and macOS with `tmux` installed, workers run in detached tmux
sessions; without tmux they run as plain background processes. Each worker
writes its output to its own [log file](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs),
`worker-<session>.log`.

<kbd>Added in 0.9.11</kbd> Workers run on the relay's own Node.js, by its full path, on
every platform, so they start even when the relay's `PATH` has no `node`, as
for a relay started by the Windows startup task before anyone signed in.
`COPILOT_WEB_RELAY_NODE` sets another one ([Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#relay)). When a
worker's `PATH` has no `node`, that Node.js folder is added at its end, so the
CLIs and commands a worker starts find one too.

If the worker cannot be started, the conversation shows a note:

```text
The worker for this conversation could not be started (2 tries). Cause: <reason>. Your message stays queued; the relay tries again every 1 minute until 14:20 UTC.
```

The relay retries every minute for 10 minutes. After that the note says it
stopped trying and shows a **Retry** button. Your message stays queued the
whole time, and it is delivered as soon as a worker starts. On Windows a
launch that fails or never returns fails at once and names the program, and
the relay log names the command and the `PATH` it was started with.

<a id="idle"></a>

### Stopping by itself

A Claude or DeepSeek conversation and a GitHub Copilot or OpenAI conversation
free their memory when nothing happens. After 10 minutes with no
activity the agent's own program exits, and the next message starts it again
and continues the same provider session. The worker process stays and keeps
its link to the relay. The app has no setting for the 10 minutes.

The agent is not stopped while any of these is going on:

- a turn is running or queued for it,
- a [question or permission card](https://github.com/oar-sh/oar/wiki/Question-cards) waits for your answer,
- a background task is running, or the continuation of one that just ended is
  still due.

Background tasks alone can hold it open only until the [**Background task
timeout**](https://github.com/oar-sh/oar/wiki/Background-tasks#timeout) in **Settings → General** (default 4 hours; 0 means no limit).

<kbd>Added in 0.9.17</kbd> A DeepSeek conversation also restarts its agent's program when
you change its model or reasoning effort, because Claude Code reads both only
when it starts. The restart happens before the next turn, when nothing is
running in the program, and continues the same session. While background work
still runs in it, the turn runs in the program as it is: a new model is
switched there, a new effort waits for the restart.

The other providers have no such idle stop. A Claude Cloud, Cursor or Grok
worker keeps running until you kill the session, archive the conversation or
the machine stops. A Cursor worker that has been unused for 30 minutes closes its agent
handle and reopens the same Cursor agent on the next message.

<a id="idle-stop"></a>

### Stopping idle workers <kbd>Added in 0.9.48</kbd>

**Settings → General → Stop idle session workers after** (1 to 24 hours,
**Never** by default) stops the whole worker of a session that has been idle
that long, on every provider, to free its memory. The session stays in the
list with its conversation; its next message starts a new worker on the same
provider session, with one cold start.

These sessions are never stopped this way:

- a session with **Keep awake** on in its 🧠 settings (it stays on when the
  session is compacted; an agent sets it with
  [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool#update-session)
  `keepAwake`),
- a session that watches other sessions (a relay event subscription),
- a session a relay schedule prompts.

A **☀** beside a session in the list marks one of these; its tooltip says
which. Each stop raises the relay event `session_idle_stopped`, which a
[pipeline's event trigger](https://github.com/oar-sh/oar/wiki/Pipelines#running) can start on and a
subscription that names it gets. Timers a session set inside Claude Code
itself (CronCreate, ScheduleWakeup) end with its worker; relay schedules stay.

<a id="kill"></a>

### Kill session

**Kill session** in the conversation's `︙` menu, or in the menu of its row in
the list, stops the worker and the processes it started. Use it when a
conversation is stuck, when the agent does not react to [**Stop**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stop), or when you
want the agent to start fresh so that it picks up new tools or settings, for
example after you switched on [agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#setup).

A confirmation opens first:

```text
Kill the session for <title>?
This stops the current worker and any active turn will need a manual retry or a new message.
```

Afterwards a short notice says **Session killed.** If no live process was
found it says *Session state cleared; no live worker process was found.*
instead. If a process survives the attempt, an alert says *Failed to kill
session* and nothing is cleared.

A turn that was running ends with a note in the conversation: *This session was
killed from the relay UI before the turn completed.* Send the message again,
or write a new one. The conversation, its history and its queued messages stay.
The next message starts a new worker, and the provider session is resumed.

Archiving a conversation also stops its worker. See
[The conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive).

<a id="offline"></a>

### When the agent is not reachable

When no worker has reported in for 10 seconds, a banner appears above the
conversation and the status line in the sidebar reads **CLI offline**.
<kbd>Added in 0.9.22</kbd> While a worker's connection to the relay is open, the relay
waits 45 seconds instead, because an idle worker reports only every 30
seconds ([An idle relay](#idle-relay)):

```text
⚠️ CLI is offline — messages will queue until it reconnects
```

The banner belongs to the relay, not to one conversation, and it can be normal
on a relay that has been idle. Messages you send are kept. Send one: the relay
starts the conversation's worker and the banner clears once it connects. If it
stays, look at `worker-<session>.log` in the relay's log folder; see
[Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders) for where that is.

A worker that lost its connection, for example during a relay restart, keeps
trying to reconnect, waiting up to 8 seconds between attempts. <kbd>Added in 0.9.13</kbd>
It also gives up a connect that has not completed within 15 seconds, and does
not wait for a relay that is shutting down to close the link, so a restart
that hangs no longer leaves it without a next attempt. Each failed attempt
writes a `worker ws disconnected` line with the reason to its
`worker-<session>.log`: the first three, then at most one a minute. <kbd>Added in 0.9.11</kbd>
As a safety net, the relay replaces a worker that has had no connection for 60
seconds while a message waits for it: it stops the old process and starts a
new one, which takes the message. It never does so while a turn or background
work of that session runs, and it logs a `WORKER DETACHED` line when it does.

<a id="idle-relay"></a>

### An idle relay <kbd>Added in 0.9.22</kbd>

An idle relay and its workers wake far less often than before. The relay no
longer checks its queue twice a second: a message that becomes deliverable
wakes delivery at once, through triggers on the queue table. A retry or a
usage-limit hold gets a timer for the moment it ends, and a check every 10
seconds stays as a backstop. Delivery also wakes when the relay is resumed, a
queued restart is cancelled, a tunnel connects, a kill's grace is over or a
worker replacement is done. Each worker has one keepalive, every 30 seconds while it is idle, instead
of two timers every 10 seconds, and the relay counts a silent worker as gone
after 90 seconds instead of 30. Workers and relays of older versions keep
working with the new ones; a worker beats every 10 seconds on a relay that
does not offer the slower beat. When the triggers cannot be installed, the log
says `[queue-wake] queue wake triggers not installed, the queue is polled
instead: …` and the relay checks the queue twice a second, as before.

<a id="restart"></a>

## Restarting the relay

Restart the relay to load a new version, a changed config file or a newly
installed provider CLI. Choose [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart) in the conversation's `︙`
menu, or run [`oar restart`](https://github.com/oar-sh/oar/wiki/The-oar-command#restart) on the relay machine. [`oar update`](https://github.com/oar-sh/oar/wiki/Updating-OAR#cli) and the
[**Update** button](https://github.com/oar-sh/oar/wiki/Updating-OAR#web) in **Settings → General** restart it for you after an
install.

<a id="preview"></a>

### What the restart would wait for <kbd>Added in 0.9.13</kbd>

**🌄 Restart web relay** first shows what a restart would wait for and what
it would leave running:

- the sessions with a running turn, each with its title;
- how many messages it would hold until then;
- the sessions with background tasks (commands, monitors, sub-agents), each
  marked as keeping running or as *may stop*. A task the relay kept from an
  earlier restart, whose worker has not confirmed it yet, is listed as not yet
  confirmed.

When a turn runs, the window offers **🌄 Restart when idle**, which queues the
restart, and **Restart now**, which does not wait. When nothing runs, the
button is **🌄 Restart web relay** and the relay restarts at once.

<a id="queued"></a>

### The restart waits for running turns

The restart does not interrupt a turn. **Restart when idle** queues it, and
every page on every connected device shows a banner:

```text
🌄 Relay restart queued — waiting for 2 sessions · waited 4 min of 30 min
Waiting for: Review: server/, Build docs (2 turns)
New messages are held until the restart: 3 messages waiting.
```

The session names are links that open the conversation. A line **Background
tasks:** follows when sessions have background work, with whether each keeps
running. The banner has two buttons:

- **Restart now** asks first, names the sessions it does not wait for, and
  then restarts. Their workers keep running and report back to the restarted
  relay; the live output of their turns pauses while the relay is away, and a
  turn whose reply does not arrive has to be sent again. <kbd>Added in 0.9.20</kbd> Under
  the Linux service this holds too. Where the relay could not start its
  workers outside the service, they may stop with it, and the window says so.
- **Cancel restart** withdraws the restart. The held messages go out at once.

Only running turns hold the restart. While it is queued, messages you send
wait in the queue and are not handed to an agent, so a busy relay cannot
postpone the restart again and again. They run after the restart. A turn whose
agent has gone silent is given up after the relay's [inactivity
window](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck), 10 minutes by default
(`processingTimeoutMs`), and then no longer holds it.

<a id="max-wait"></a>

#### When the wait is long <kbd>Added in 0.9.13</kbd>

A queued restart waits at most [**Ask after a queued relay restart has
waited**](https://github.com/oar-sh/oar/wiki/Settings#relays) in **Settings → Relays**: 30
minutes by default; 5, 10, 15 or 30 minutes, 1, 2 or 4 hours, or *No limit*.
Then the banner turns into a question:

```text
🌄 The relay restart has waited 30 min for 2 sessions — restart now, keep waiting or cancel?
```

It offers **Restart now**, **Keep waiting (30 min)** and **Cancel restart**.
**Keep waiting** waits another full period, counted from then, and asks again.
Devices with [notifications](https://github.com/oar-sh/oar/wiki/Push-notifications#events) on also get
one, titled *Relay restart waiting*.

The relay never restarts by itself while turns run, question or not, and it
still restarts as soon as the last one ends. With *No limit* a queued restart,
and the messages it holds, wait until the running turns end or you decide.
A changed setting applies to a restart that is already queued.

When nothing is running, the banner reads *Relay restarting now…* and the relay
is back within moments. A device that is open may show a short connection drop
and, until the first worker has reported in, the *CLI is offline* banner.

`oar restart` behaves the same way: it queues the restart, so the banner and
the question after the maximum wait apply to it too. It waits up to a minute
and then says the relay is still busy and restarts by itself when its turns
finish. `oar stop` waits up to 30 seconds in the same way. With `--now`
neither waits, like **Restart now**.

<kbd>Added in 0.9.20</kbd> That holds under the systemd service
([`oar service install`](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux-control)) too.
Once the turns are done, the relay hands the restart to systemd, which starts
the whole service afresh with the code on disk. There `oar restart --now` and
`oar stop --now` go through systemd at once, and so do both when the relay
does not answer: a turn that is running then ends, and is handled as described
[below](#crash). Before 0.9.20, `oar restart` and `oar stop` under the service
always acted at once.

<kbd>Added in 0.9.11</kbd> Any signed-in browser can queue or cancel the restart; it
needs a sign-in and nothing else. If the relay refuses, the page shows
its reason. From a terminal on the host, `oar restart` always works.

<kbd>Added in 0.9.13</kbd> An agent you ask to restart the relay queues the restart the
same way, and is told what the restart waits for, which messages it holds and
which background tasks keep running, so it can tell you. Agents are told
never to skip the wait: restarting without it is **Restart now**, and that is
your decision. <kbd>Added in 0.9.27</kbd> The relay holds them to it: an [agent
token](https://github.com/oar-sh/oar/wiki/Security#agent-tokens) may queue a restart with a reason, which
the log records with the session that asked, and cancel it; a restart now and
a plain shutdown answer it `403 AUTH_PERSON_REQUIRED`.

<a id="survives"></a>

### What a restart keeps and what it loses

**Kept:**

- Conversations and their history
- Queued messages, including those that waited for the restart
- [Composer drafts](https://github.com/oar-sh/oar/wiki/The-composer#drafts) and attachments
- <kbd>Added in 0.9.11</kbd> [Previews](https://github.com/oar-sh/oar/wiki/Previews#restart), checked again at the start
- <kbd>Added in 0.9.11</kbd> The [background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks#restart) of workers that keep running
- <kbd>Added in 0.9.13</kbd> The [task consoles](https://github.com/oar-sh/oar/wiki/Background-tasks#restart): finished rows for the rest of their hour, and the output of running commands
- Subscriptions that agents set up to [watch other sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions)
- The approval an agent got to start sessions
- A [usage limit pause](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached)
- The provider sessions of the conversations

**Lost:**

- A queued [**Suspend host**](https://github.com/oar-sh/oar/wiki/Suspending-the-host) (Windows), which the relay drops and says so
- Background tasks of workers that the restart stopped (under the Linux service, see below)

The relay does not stop the workers when it exits. They notice the link has
gone and connect again to the new relay. Under the service of
`oar service install`, systemd stops everything inside the service.
<kbd>Added in 0.9.20</kbd> The relay starts its workers in scopes of their own, outside
the service, so they keep running there too. A worker on a tmux server, or
one started before 0.9.20, is still inside the service and may stop at its
first full restart, once; up to 0.9.19 every worker stopped. The next message
to such a conversation starts a new worker, and the conversation continues as
described below.

<a id="recycle"></a>

### Workers after an update <kbd>Added in 0.9.21</kbd>

A worker loads its code when it starts. A restart after an update gives the
relay new code, but the workers that keep running still have the old one. So
each worker states the build it started on, and the relay replaces a worker on
another build, or one too old to say, the way [**🗂️ Change
CWD**](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#change-cwd) relaunches it: it
stops the worker and starts a new one on the same conversation. You do not
need to kill sessions after an update.

The relay waits until the session is idle (no running turn, open question
card, compaction, background task or message on its way in) and until its
agent's program has [stopped by itself](#idle), about 10 minutes after the
last turn. A worker that does not report its program waits for 10 minutes
without a turn instead. So a session is usually replaced some 10 minutes after
its last turn, not right after the update. The worker of an
archived conversation is stopped and not started again.

<kbd>Added in 0.9.48</kbd> A session that is always busy is replaced too: a few seconds
after a turn ends, or within about 10 seconds when the next message already
waits, never during a turn, a question, a background task or a compaction. A
message sent meanwhile waits for the new worker and is delivered once. Its
agent's program restarts on the same conversation, so timers it set inside
Claude Code itself (CronCreate, ScheduleWakeup) end; relay schedules stay.

Workers on an agent SDK the relay downloads do not wait for their program: an
update can remove the files it would start from. Claude, Claude API and
DeepSeek workers, and <kbd>Added in 0.9.28</kbd> Cursor workers, are replaced as soon as
the session is idle, and nothing is handed to them meanwhile. A git checkout
that runs such an SDK from its own `node_modules` waits as above, and so does
a Cursor worker that a version before 0.9.28 started.

- **The conversation and its messages** are kept. The new worker resumes the
  provider's session, and a message sent meanwhile goes to the new worker.
- **Background tasks** hold the replacement off, on every provider but
  Cursor, whose agent does not report them. A Cursor worker's background
  shells and tasks end with it; where it waits the 10 quiet minutes, those
  protect them.
- **The cost** is one cold start on the session's next message.

[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#about) shows where it stands, for
example *Workers: 14, 3 on an older build*. A count that stays above zero for
much longer means a session that never goes idle, such as a background task
that runs for hours or a question card nobody answers: finish or stop it, or
use [**Kill session**](#kill).

The replacements are paced: at most two at a time, one start every 3
seconds, and each session once per relay build. For a closer look:

- **`/api/status`** has, under `sessionWorker`, the relay's `buildId` and,
  per worker in `workers`, its `buildId`, `startedAt` and `stale` (`true`
  while it runs other code than the relay). Its `recycle` gives `staleCount`,
  the replacements under way (`inFlight`) and done (`recycled`), and in
  `waiting` each session it waits on with the reason (`hold`): `turn`,
  `question`, `compaction`, `background`, `cli` while the agent's program
  still runs, or `quiet` while a worker that does not report its program
  waits out its 10 minutes.
- **The relay log** has a `[worker-recycle]` line for each replacement and,
  at most once a minute per session, one for what it waits on.
- **Agents** see the same in [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#list-sessions):
  each session item carries `worker` with `kind`, `buildId` and `stale`, and
  <kbd>Added in 0.9.48</kbd> `hold` while an outdated worker waits.

<a id="recycle-stuck"></a>

#### When the old worker does not stop <kbd>Added in 0.9.27</kbd>

When a replacement fails three times in a row, because the old worker does
not stop or the new one does not launch, a note appears in the chat: *⚠️ The
relay could not stop this chat's old worker (pid …) to restart it on the
updated code*, and it says how to stop the worker by hand. The relay's log
has `[worker-recycle] session <session> is stuck: 3 recycle attempts failed
(last: stop: …)`. The usual
reasons in the note are `worker-not-in-process-list` (the worker still runs,
but the process list the relay reads does not show it as that session's
worker) and `worker-survived-stop`. The note names a pid only when the relay
checked that the process is still that chat's worker; a note without a pid
means the relay could not tell what runs under the old pid. Before 0.9.27 the
relay counted the first of these as a finished stop, while the old worker went
on taking the session's messages.

Until the stop goes through, the old worker may go on serving the chat on the
old code, and a message can fail when the update removed files that worker
runs from, such as an agent SDK's old folder. After an update, the session's
messages wait for the first three tries, about 15 seconds between them plus
the time the stops take; after that the old worker gets them again. The relay
retries at most once a minute. Stop the old worker yourself, and the next try
starts a new one on the current code within a minute:

- The note gives the pid. On Linux and macOS, `kill <pid>`, and `kill -9
  <pid>` if it is still there after a few seconds; on Windows, `taskkill /PID
  <pid> /T /F`.
- Without the pid, look for the session id in the command lines: every worker
  runs with `--session-id <session id>`. On Linux and macOS,
  `ps -eo pid,args | grep -- '--session-id <session id>'`; on Windows, in
  PowerShell, `Get-CimInstance Win32_Process | Where-Object CommandLine -like '*<session id>*' | Select-Object ProcessId, CommandLine`.
  `/api/status` lists every worker with its `sdkSessionId` and `pid` under
  `sessionWorker.workers`.
- Check the process before you stop it: its command line must carry the
  chat's `--session-id`. A pid is handed out again once its process ends, so a
  pid that runs something else is no longer the worker; leave it alone.
- A worker of another user on the host needs that user, or `sudo`.

A relay restart does not end the worker, since workers keep running through
it; it only starts the tries over.

<a id="crash"></a>

## A turn that was running when things went down

A planned restart waits for turns, so this concerns **Restart now**, a crash,
a kill, a power loss or a reboot.

The relay marks a turn as running until its worker reports. If the worker
stops reporting, the relay waits for its inactivity window (10 minutes by
default, `processingTimeoutMs`; 45 seconds at most when no worker is connected
at all) and then puts the message back in the queue. The message is delivered again to a new
worker, which resumes the provider session, so the agent has its earlier
conversation. Files the agent already changed stay changed.

- A message is put back at most `maxRequeueRetries` times (default 5). Then it
  fails with *Relay recovery limit reached … Send it again to retry.*
- A turn that the agent started itself after a background task, a
  continuation, is not put back. It is dropped, because running it again would
  hand the agent its own notification as if it were your prompt.
- Copilot keeps a finished reply that the relay could not take while it
  restarted, and offers it again for up to five minutes, so the answer is not
  lost and the prompt does not run twice. <kbd>Added in 0.9.46</kbd> Every provider's
  agent does so now: it keeps the finished answer and sends it again until
  the relay takes it, also when the relay could not save it because of a
  full disk, and the prompt does not go back into the queue.
- <kbd>Added in 0.9.46</kbd> A message whose worker stopped after a tool had started is
  not put back: it may have changed something outside the model already. It
  fails with *may have run partly*, so you decide whether to send it again.
  A message whose worker stopped before any tool started is put back as
  above.
- <kbd>Added in 0.9.46</kbd> A background task's follow-up turn waits up to 30 minutes
  for a relay that is away, instead of being dropped after a few seconds.

A worker that kept running through the restart keeps its turn: it reports back
to the new relay and the turn goes on.

<kbd>Added in 0.9.20</kbd> On a plan-only session, a turn cut off by a restart goes on in
*plan*, except the **Approve plan** turn itself.

<a id="carry-on"></a>

### Telling an interrupted session to carry on <kbd>Added in 0.9.13</kbd>

A few turns cannot run again, because the agent had already taken the message:
a message you sent while it was working, a continuation, or a turn that had
already started when its worker came back without it. Such a turn just stops,
and the agent never hears that it was cut off.

Switch on [**After a relay restart, tell interrupted sessions to carry
on**](https://github.com/oar-sh/oar/wiki/Settings#relays) in **Settings → Relays** (off by
default, a setting of the relay) and such a session gets one note from the
relay once it is back. It shows as a compact **relay** row in the
conversation, and the agent reads:

```text
Automatic message from OAR, not from the user: the relay restarted at 2026-10-20 14:05 UTC, and the turn you were working on was interrupted before it finished. Check where you were (the files you changed, the commands and background tasks you started) and carry on from there. Do not repeat steps that already completed; if the work was already done, say so briefly.
```

- Your message is never sent again, and a session gets at most one note per
  restart.
- Nothing is sent to idle sessions, for turns that run again by themselves,
  to archived conversations, or while a [usage limit
  pause](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) holds the session (its own
  follow-up carries the turn on).
- A message you queued meanwhile goes first; the note waits behind it.
- The note starts the session's agent like any message. Turns cut off within
  30 minutes of the relay's start count.

Without the setting, send a short message such as "carry on" yourself.

<a id="by-provider"></a>

## By provider

The conversation and queue are kept by the relay for every provider. What the
provider keeps, and so what a resumed conversation continues from, differs.
OpenAI Image conversations have no worker: the relay calls the Images API
itself, so nothing on this page applies to them.

| | What is resumed | If it cannot be |
|---|---|---|
| GitHub Copilot and OpenAI | The Copilot runtime's own session, found by the conversation's session id. The agent's program closes after 10 idle minutes and reopens on the next message. | A session that the runtime does not know is created new. Any other error fails the turn, and you can retry it. |
| Claude | The Claude Code session, whose id the relay stores and passes back as the session to resume. The agent's program exits after 10 idle minutes and starts again on the next message. | The turn fails with the Claude CLI's *No conversation found with session ID* error. OAR does not start a blank session in its place. |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude: the Claude Code session, kept in DeepSeek's own Claude Code folder on the relay host (see [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session)). The agent's program exits after 10 idle minutes and starts again on the next message. | As Claude. |
| Claude Cloud | The cloud session at Anthropic. The relay stores its id and how far it has read the session's log. A new worker reads on from there. The cloud session keeps running while the worker is away. | The turn is followed or answered from the event log, never sent twice. |
| Cursor | The Cursor agent, whose id the relay stores. | A new agent is created, so that the conversation does not get stuck. |
| Grok | The Grok session, loaded from the id the relay stores, if the Grok CLI supports loading. | A note appears: *the previous Grok session could not be restored; this turn starts a fresh agent session without the earlier context.* |

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/restarts-and-resume/">oar.sh/docs/sessions/restarts-and-resume/</a>. Changes made here are overwritten.</sub>
