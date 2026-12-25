<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

With `relay_tool` an agent works with [*other sessions*](https://github.com/oar-sh/oar/wiki/Agent-sessions): it lists and reads
them, sends one a prompt, starts a new one, waits for the reply, answers a
question the other agent asked, stops or archives a session, and can ask to be
woken when something happens in sessions it watches. <kbd>Added in 0.9.39</kbd> It also
works in the tabs you share from your own Chrome ([`browser`](#browser)).

It reaches two kinds of relay:

- **This relay**, the one the agent itself runs on. An agent can hand parts of
  its task to other sessions here. Off until you switch it on. <kbd>Added in 0.9.7</kbd>
- **Paired relays**, other OAR relays you have [paired](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#pairing) with this one, for
  example the relay on your workstation and the one on a server. Locked in
  each conversation until you mention the relay.

The tool is the same for every provider that has it; see
[By provider](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider) for who does and under
which name.

<a id="name"></a>

## The name <kbd>Added in 0.9.18</kbd>

Up to 0.9.17 the tool was called `remote_relay`. It is now listed as
`relay_tool` on every provider (Claude's agent sees `mcp__relay__relay_tool`),
with the same actions and fields. Tool lines written under the old name still
show as this tool.

- **Sessions that were running when you updated.** A session's agent gets its
  tool list when its worker starts, and workers keep running across the
  relay's restart. Such a session's agent still has the tool as `remote_relay`
  until its worker starts again, for example after
  [**Kill session**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#kill). Its calls keep working:
  they reach the relay the same way under either name. Where the relay runs as
  the Linux service, the workers may stop with the relay, and then come back
  with the new name.
- **OAR's own MCP server**, which Grok uses, still runs a call to
  `remote_relay`, but no longer lists it.
- **Your own instructions.** If your instructions, permission rules or hooks
  name `remote_relay` or `mcp__relay__remote_relay`, change them to
  `relay_tool` or `mcp__relay__relay_tool`: outside OAR's MCP server the old
  name is refused.

<a id="what-you-see"></a>

## What you see

- **Approval cards.** A [question card](https://github.com/oar-sh/oar/wiki/Question-cards#approvals) asks before the first session an agent
  starts in a conversation, before it first watches sessions, and before every write action while the
  conversation is in the *ask* or *plan* [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools).
- **The tool call in the reply.** The agent's activity shows each call with a
  🛰️, the action, the relay and the session.
- **"via agent".** A session an agent started carries **via agent · "title"**
  in the [conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#row) and under its title, naming the conversation the
  agent runs in. <kbd>Added in 0.9.11</kbd> It sits in a [session group](https://github.com/oar-sh/oar/wiki/Session-groups) under that
  conversation, <kbd>Added in 0.9.16</kbd> or in the group the agent named.
- **"↗ from …".** A prompt that an agent sent carries a badge with the sending
  relay, session and model on the receiving side.
- **Watching.** A conversation that watches others shows **watching N
  sessions** in its header; the [chip](https://github.com/oar-sh/oar/wiki/Watching-sessions#chip) lists its subscriptions, each with an
  **Unsubscribe** button. A watched session shows a [**watched** badge](https://github.com/oar-sh/oar/wiki/Watching-sessions#badge).

<a id="setup"></a>

## Switching it on

<kbd>Added in 0.9.44</kbd> `relay_tool` is in every session, on every provider but Claude
Cloud (its sandbox has none, as before), and the relay judges every call. What the agent can reach with it depends on these:

| To let agents work on | Do this |
|---|---|
| this relay | Turn on **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay**. Off by default. |
| another relay | [Pair it](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#pairing) under **Settings → Relays**, then [mention it](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#unlock) in the conversation (`@name`). |
| <kbd>Added in 0.9.39</kbd> your own Chrome | Turn on **Settings → Browser link → Agents may use linked browsers** and link a browser. `relay_tool` reaches it then even with no relay paired and agent sessions off. See [Browser link](https://github.com/oar-sh/oar/wiki/Browser-link). |

With nothing paired and agent sessions off, [`list_relays`](#list-relays)
says so.

Before 0.9.44 a session's CLI asked the relay at its start whether to list the
tool, and listed it only when one of the rows above applied. A conversation
that was already running when you switched it on had it only once its agent
started again, and a CLI that started while the relay restarted or was busy
went without it until the CLI was restarted.

<a id="relay"></a>

## Naming a relay

Every action except `list_relays` works on one relay, named in `relay`:

- `"this"`, or this relay's own name, is the relay the agent runs on. It needs
  no mention.
- A paired relay is named by its relay name or its host, as `list_relays`
  shows it.

For the four subscription actions, <kbd>Added in 0.9.16</kbd> the three schedule
actions and the three question actions, `relay` may be left out and means
`"this"`. Schedules work on this relay only.

<a id="locked"></a>

### Locked and unlocked

A [paired relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#unlock) stays **locked** in a conversation until one of these happens:

- You mention it in one of your messages: type `@` and pick it, or write its
  name or host name. A relay whose name is an IP address or `localhost` only
  counts with a leading `@`.
- An agent on that relay writes to the conversation. The relay is then open so
  the agent here can answer.

Once unlocked, it stays open for the rest of the conversation. A locked relay
refuses every action except `list_relays`; the agent is told to ask you to
mention the relay.

<a id="permissions"></a>

## Permissions and approvals

<a id="agents-may"></a>

### What a paired relay allows

Each paired relay has an [**Agents may**](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#agents-may) level under **Settings → Relays**. New
pairings start at **Full**.

| Level | Actions |
|---|---|
| **Read only** (`read`) | `relay_info`, `usage`, `list_sessions`, `read_session`, `read_task_output`, `wait`, `subscribe`, `unsubscribe`, `list_subscriptions`, `transfer_subscriptions` |
| **Read and prompt** (`prompt`) | the above, and `send` |
| **Full** (`full`) | the above, and `create_session`, <kbd>Added in 0.9.16</kbd> `update_session`, `stop`, `archive`, <kbd>Added in 0.9.39</kbd> `browser`; `answer_question` too, but <kbd>Added in 0.9.27</kbd> it is refused for every question ([below](#answer-question)) |

`list_relays` needs no level. This relay itself always counts as **Full**.

On the other side, [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#inbound) (**Settings →
Relays** on the paired relay) switches off everything another relay's agents
could change or watch there: prompting, starting, answering, stopping and
archiving sessions, and subscribing to them. Listing and reading sessions,
reading task output, waiting, `relay_info` and `usage` still work.

<a id="approvals"></a>

### When you are asked

| Situation | What happens |
|---|---|
| The conversation is in the *ask* or *plan* [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools) and the agent calls a write action (`send`, `create_session`, `update_session`, `answer_question`, `stop`, `archive`) | A question card asks you every time. |
| <kbd>Added in 0.9.16</kbd> First `update_session` of a conversation on a session of a relay that this conversation did not start (yours, another agent's, or the one that started the agent) | A card names the session and what would change. **Allow** covers that conversation's later changes to such sessions on that relay. **Deny** refuses the call. See [`update_session`](#update-session). |
| First `create_session` on this relay in a conversation | An [approval card](https://github.com/oar-sh/oar/wiki/Agent-sessions#approval) shows the provider, the folder or repository, <kbd>Added in 0.9.16</kbd> the group it names, and the prompt. **Allow** covers every session that conversation's agent starts later, also after a relay restart. **Deny** refuses that one call. |
| <kbd>Added in 0.9.34</kbd> `create_session` or `update_session` names a session group that is not there yet, while **Create session groups** is at **Ask** and the conversation has no **Allow for this session** for it | A card on the agent's turn: **Allow once**, **Allow for this session**, **Always allow** or **No**. See [Making a group](#create-group-new). |
| First `subscribe` of a conversation on a relay, and every `subscribe` to `all` | An [approval card](https://github.com/oar-sh/oar/wiki/Watching-sessions#approval) names the sessions and the relay. |
| `transfer_subscriptions` | Always asks. |
| The agent has sent 30 prompts to other agents without a message from you, the [loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard) | The next one asks first, in any mode. **Allow** starts the count again. <kbd>Added in 0.9.28</kbd> **Allow for this session** also stops asking in that conversation until you revoke it in **Settings → Relays**; the number is the **Loop guard** setting there, 0 never asks. <kbd>Added in 0.9.16</kbd> Only a message you wrote resets the count; relay events, the usage-limit follow-up and the note after a restart do not. Schedules into other sessions count too ([Schedules](#schedules)). <kbd>Added in 0.9.28</kbd> A `send` to the session whose agent started the caller is not counted while the caller's turn holds only that session's prompts and your own messages. |
| <kbd>Added in 0.9.16</kbd> `schedule` for another session in the *ask* or *plan* mode | A question card names the time and the prompt. A schedule for the agent's own conversation asks nothing. |

<kbd>Added in 0.9.20</kbd> The agent of a [plan-only](#plan-only) conversation counts as
in *plan* for these rules, also during the one *agent* turn after **Approve
plan**. Its `create_session` defaults to *plan* too. A card for a `send` shows
a mode only when the agent named one.

<a id="local-rules"></a>

### Rules for sessions on this relay

- **At most 4 at work.** Of the sessions one conversation's agent started, 4
  may have a [turn queued or running](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#queue) at the same time. A fifth is refused until
  one has finished.
- **One level only.** A session that an agent created cannot create sessions
  itself, <kbd>Added in 0.9.16</kbd> unless you switched on [**Agents in this conversation
  may start sessions**](https://github.com/oar-sh/oar/wiki/Agent-sessions#may-create) for it. `list_sessions` and `read_session` then
  show `"mayCreateSessions": true`. No agent can set that switch.
- **Not on itself.** An agent cannot `send` to, `wait` for, `stop` or `archive`
  the conversation it runs in, nor answer its own question, <kbd>Added in 0.9.16</kbd> nor
  change its settings.
- **Your accounts.** Sessions an agent starts use this relay's provider
  accounts and count against their [usage](https://github.com/oar-sh/oar/wiki/Check-Usage).
- The relay never archives these sessions by itself. They stay in your list
  until you archive or delete them, or the agent archives one.

<a id="across-relays"></a>

### Across relays

- A prompt that has already crossed two relays is not passed on to a third
  one unless you unlocked that relay yourself. Reading and waiting are never
  limited by this.
- <kbd>Added in 0.9.26</kbd> A session that an agent on a paired relay started can always
  `send` to the session that started it, also when its turn acts on prompts
  from sessions on its own relay too. Another session on that relay, a third
  relay and `create_session` are still held to the limit.
- The prompt the other agent receives starts with a line that says another
  agent is talking to it:
  `[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`.
- Turns started this way send no "reply ready" [notification](https://github.com/oar-sh/oar/wiki/Push-notifications#events) on the other
  relay. Question cards still notify.
- Remote [addresses](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#addresses) must use `https://`. Plain `http://` is accepted only for
  loopback and private network ranges.

<a id="actions"></a>

## Actions

Every call names an `action`. The table shows what each needs; the level is
the lowest **Agents may** setting that allows it on a paired relay.

| Action | What it does | Needs | Level |
|---|---|---|---|
| [`list_relays`](#list-relays) | the relays and whether each is unlocked | | none |
| [`relay_info`](#relay-info) | providers, models and folders of a relay, as a summary or in full | `relay` | read |
| [`usage`](#usage) | what each provider's plan has left | `relay` | read |
| [`list_sessions`](#list-sessions) | find sessions | `relay` | read |
| [`read_session`](#read-session) | read a session's recent messages | `relay`, `session` | read |
| [`read_task_output`](#read-task-output) | read the end of a background command's output | `relay`, `session`, `task_id` | read |
| [`read_worker_log`](#read-worker-log) | <kbd>Added in 0.9.30</kbd> read the end of the calling session's own worker log | `relay` `"this"` | this relay only |
| [`send`](#send) | prompt an existing session | `relay`, `session`, `text` | prompt |
| [`create_session`](#create-session) | start a session with a first prompt | `relay`, `text` | full |
| [`update_session`](#update-session) | <kbd>Added in 0.9.16</kbd> change a session's settings for its next turns | `relay`, `session`, one setting | full |
| [`wait`](#wait) | keep waiting for a reply | `relay`, `session`, `message_id` | read |
| [`answer_question`](#answer-question) | answer a question the other agent asked | `relay`, `question_id`, `answer` or `choices` | full |
| [`stop`](#stop) | stop the running turn | `relay`, `session` | full |
| [`archive`](#archive) | archive a session | `relay`, `session` | full |
| [`subscribe`](#subscribe) | be woken by events of sessions | `sessions` | read |
| [`unsubscribe`](#unsubscribe) | end a subscription | `subscription_id` | read |
| [`list_subscriptions`](#list-subscriptions) | show subscriptions | | read |
| [`transfer_subscriptions`](#transfer-subscriptions) | take over another conversation's subscriptions | `from` | read |
| [`schedule`](#schedule) | <kbd>Added in 0.9.16</kbd> have this relay queue a prompt later, once or repeated | `text`, `at` or `every_minutes` | this relay only |
| [`list_schedules`](#list-schedules) | <kbd>Added in 0.9.16</kbd> show the schedules of a conversation | | this relay only |
| [`unschedule`](#unschedule) | <kbd>Added in 0.9.16</kbd> end a schedule | `schedule_id` | this relay only |
| [`ask`](#ask) | <kbd>Added in 0.9.16</kbd> ask you a question without waiting for the answer | `question` | none for its own session; prompt for another |
| [`list_questions`](#list-questions) | <kbd>Added in 0.9.16</kbd> show the conversation's asks | | read |
| [`withdraw`](#withdraw) | <kbd>Added in 0.9.16</kbd> take an ask back | `question_id` | read |
| [`list_projects`](#projects) | <kbd>Added in 0.9.35</kbd> list the projects | | read |
| [`read_project`](#projects) | <kbd>Added in 0.9.35</kbd> read a project's milestones, slices, links and recent history | `project` | read |
| [`next_slice`](#projects) | <kbd>Added in 0.9.35</kbd> name the first ready slice whose dependencies are verified | `project` | read |
| [`update_slice`](#projects) | <kbd>Added in 0.9.35</kbd> move a slice, change its notes or add a link | `project`, `slice` | prompt |
| [`update_project`](#projects) | <kbd>Added in 0.9.35</kbd> create a project, change it, plan its milestones and slices, close a milestone | `project` | full |
| [`browser`](#browser) | <kbd>Added in 0.9.39</kbd> work in a tab you shared from your own Chrome | `relay`, `op` | full |
| [`list_pipelines`](#pipelines) | <kbd>Added in 0.9.45</kbd> list the pipelines, each with its `use` line | | read |
| [`read_pipeline`](#pipelines) | <kbd>Added in 0.9.45</kbd> read a pipeline: its text, problems, revisions, switches and calls | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>Added in 0.9.45</kbd> create, change, activate, delete or revert a pipeline | `pipeline`, `version` (not with `create`) | full |
| [`run_pipeline`](#pipelines) | <kbd>Added in 0.9.45</kbd> start a run, and wait for it with `wait_seconds` | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>Added in 0.9.45</kbd> read a run and its steps, or list a pipeline's runs | `run` or `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>Added in 0.9.45</kbd> pause, resume, cancel, stop or retry a run, send work back, and set a pipeline's switches | `run` and `control`, or `pipeline` and `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>Added in 0.9.45</kbd> hand in the result of the session's own pipeline step; only that step's session can | `run`, `step` | read |

<kbd>Added in 0.9.45</kbd> For projects and pipelines the relay that keeps them checks
the level as well: it holds a paired relay's calls to its own **Agents may**
level for that relay, whatever the calling relay allows, by the levels in
this table; a commit check's result needs *prompt*, and moving a project,
releasing claims and attaching a group need none. Below the level the answer
is `REMOTE_RELAY_FORBIDDEN`, naming the permission and the level needed, and
nothing is read or changed; the calling agent sees it as forbidden by that
relay. A pairing stored without a permission keeps *full*; an unknown one
reads as *read*.

A result is JSON, <kbd>Added in 0.9.32</kbd> without indentation. A call that worked has `"ok": true`, the `relay` it worked
on and a one-line `summary`; a call that failed has `"ok": false`, a `code`
and an `error` text ([Errors](#errors)). The examples below show the main
fields, with made-up names and ids.

<kbd>Added in 0.9.16</kbd> An argument an action does not take is never dropped without a
word. `create_session` and `update_session` refuse the call with
`REMOTE_RELAY_INVALID_INPUT`, name their own arguments and change nothing:
`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.`
Every other action still runs and lists the arguments it did not take in
`ignored` on its result, up to 20. An empty value (`null`, `""`, `false` or an
empty list) counts as no argument, because some providers send every field.

<a id="finding"></a>

### Finding relays and sessions

<a id="list-relays"></a>

#### `list_relays`

Lists the paired relays with `name`, `url`, `online`, `version`, `permission`
and `unlocked`. When agent sessions are on, this relay comes first, marked
`"self": true`. Also returns the wait limit of this relay. It is the one
action that works without a mention and without a `relay`. <kbd>Added in 0.9.44</kbd> On
a relay with nothing paired and agent sessions off, it says so.
<kbd>Added in 0.9.46</kbd> `list_relays` and `relay_info` also show `storageHold` for a
relay: `null`, or the [hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold) with its
cause, free space and since when.

```json
{ "action": "list_relays" }
```

```json
{
  "ok": true,
  "summary": "list_relays: 2 relays, 1 unlocked",
  "self": { "name": "desk" },
  "relays": [
    { "name": "desk", "self": true, "online": true, "version": "0.9.19", "permission": "full", "unlocked": true },
    { "name": "build-box", "url": "https://build-box.example.com", "online": true, "version": "0.9.19", "permission": "full", "unlocked": false }
  ],
  "limits": { "maxWaitSeconds": 600, "maxActiveSessions": 4 }
}
```

<a id="relay-info"></a>

#### `relay_info`

What a relay offers, so the agent can choose a provider, model and folder for
a new session: its name, version and platform, whether it accepts agent
prompts, each provider with its models and reasoning efforts,
the default and recent working folders, and the [relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#modes).
<kbd>Added in 0.9.30</kbd> A relay where Copilot is [switched off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch)
lists Copilot (`github`) as not set up. Seen from a relay still on 0.9.29 it
is listed as set up, but a `create_session` for it there is refused all the
same, and nothing is created.
<kbd>Added in 0.9.46</kbd> It lists `toolKeys`, the keys a session's
[`tools`](#session-tools) may name.

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>Added in 0.9.32</kbd> Without more arguments it answers a summary: per provider
`modelCount` and the `efforts` its models take, but no model list
(<kbd>Added in 0.9.43</kbd> and no `defaultModel`: no provider has one; before 0.9.43 the
summary named it, with the efforts that model took); the 15 session groups with the latest activity, with `moreGroups`
counting the rest; eight recent folders; and a `hint` on how to get more.
`provider` lists that one provider's models and the efforts each takes, and
`verbose: true` returns every list in full, as before 0.9.32. An unknown
provider is refused with the list of names. The relay the agent runs on
builds the answer, so it is the same toward a paired relay on 0.9.31.

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>Added in 0.9.16</kbd> It also lists the relay's [session groups](https://github.com/oar-sh/oar/wiki/Session-groups) in `groups`, the ones a
[`create_session`](#create-session) there may name: each with `id`, `name` (what the sidebar shows; the
head session's title for a group nobody named) and `memberCount`, the group
with the latest activity first. Only groups with at least one session that is
not deleted are listed, at most 50; `groupsTotal` says how many there are when
there are more. <kbd>Added in 0.9.32</kbd> The summary lists 15 of them; `verbose: true`
lists them all. Member ids and titles are not in it. When the relay's groups
cannot be read, for example because it runs an older OAR, `groups` is `null`
and `groupsNote` says why and that `create_session` cannot take `group` there.

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>Added in 0.9.25</kbd> For [image chats](#images) it also says whether the relay takes
pictures in a prompt (`imageInputs`), and lists the presets a prompt may name
in `imagePresets`: the five built-ins and the owner's own.

<a id="usage"></a>

#### `usage` <kbd>Added in 0.9.10</kbd>

What each provider's plan has left on a relay (see [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage)), so an agent can check before it
starts work that costs: per provider a status and its meters (used, allowance,
remaining, utilization, reset time), and whether a Claude [usage limit has
paused turns](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) there. Providers that are not set up or not tracked say so.
<kbd>Added in 0.9.30</kbd> While Copilot is [switched off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch)
on the relay, the answer has no Copilot entry.
<kbd>Added in 0.9.25</kbd> `openaiImages` gives the relay's OpenAI image spend today, its
[daily cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap) and what is left, for example
`today USD 1.20 of the daily cap of USD 5.00 (24 %), USD 3.80 left`.
Account names, addresses and tokens are never included.

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

Lists sessions with `id`, `title`, `provider`, `model`, `state`, `cwd`, the
time of the last activity and a message count. `state` is `running_turn`,
`background_only` (the agent has answered, [background work](https://github.com/oar-sh/oar/wiki/Background-tasks) still runs) or
`idle`; `tasks` lists the background agents and shell tasks.

<kbd>Added in 0.9.11</kbd> A session in a [session group](https://github.com/oar-sh/oar/wiki/Session-groups) also has `group`: its `id`, its `name`
and the session's `role` in it, `head` or `member`. <kbd>Added in 0.9.16</kbd>
`create_session` can put the session it creates into an existing group, and
[`update_session`](#update-session) can move a session into a group or out of
it. <kbd>Added in 0.9.34</kbd> Either makes a new group only with your
[leave](#create-group-new). Renaming, dissolving and rearranging groups stay with you.

<kbd>Added in 0.9.20</kbd> A [plan-only](#plan-only) session has `"planOnly": true`, here
and in `read_session`.

<kbd>Added in 0.9.21</kbd> A session that has a worker process has `worker`, here and in
`read_session`: its `kind`, the `buildId` it started on, and `stale`, `true`
while it runs other code than that relay. The relay replaces such a worker
once the session is idle; see [Workers after an
update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle). A paired relay older
than 0.9.21 gives `buildId` as `null` and never `stale`. <kbd>Added in 0.9.48</kbd> While
an outdated worker waits, `worker.hold` says for what: `turn`, `question`,
`compaction`, `background`, `settle` (the few seconds after a turn) or
`quiet`.

| Parameter | Type | Default | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active`: working now. `recent`: newest first. `all`: page through everything. |
| `query` | text | | only sessions whose title contains this |
| `limit` | 1–100 | 20 | page size. <kbd>Added in 0.9.43</kbd> With `scope` `all`, a page runs to the end of the group its last session is in, even past `limit`, so no session of a large group is skipped |
| `cursor` | text | | the `nextCursor` of the previous page |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

Reads the most recent messages of a session, together with what is going on
there: its `state`, a reply still being written (`inFlight`), and any
`pendingQuestions` waiting for an answer (<kbd>Added in 0.9.16</kbd> each with `kind`:
`ask` for an [ask](#asks), `ask_user` for a card the session waits on). <kbd>Added in 0.9.11</kbd> For a session in a group, `group`
adds the other members, up to 50, each with `id`, `title`, `role`, `state` and
`archived` when it is archived.

| Parameter | Type | Default | |
|---|---|---|---|
| `session` | id | required | from `list_sessions` or `create_session` |
| `last` | 1–50 | 10 | how many recent messages |
| `before` | text | | the `olderCursor` of the previous read, to page back |
| `include_activity` | true \| false | false | include the tool activity lines of each reply |
| `max_chars` | 500–50000 | 12000 | text budget for the whole result; long messages are cut and marked `truncated` |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>Added in 0.9.12</kbd> Each of the session's `tasks` also has its `taskId`, `output`
(whether there is output to read with [`read_task_output`](#read-task-output))
and, for a command whose output is in a file, `health`: `minutesSinceOutput`,
`quiet` and `quietAfterMinutes` (the relay's [quiet
setting](https://github.com/oar-sh/oar/wiki/Background-tasks#quiet)) while it runs, and the
test-run `counts` when there are any.

<a id="read-task-output"></a>

#### `read_task_output` <kbd>Added in 0.9.12</kbd>

Reads the end of a background shell command's or monitor's output, the same
output the [task console](https://github.com/oar-sh/oar/wiki/Background-tasks#console) shows:
while the task runs, and for an hour after it ended. An agent can check
whether a build on another relay is still busy, has gone quiet or has failed
tests, without asking the agent that started it.

| Parameter | Type | Default | |
|---|---|---|---|
| `session` | id | required | the session that runs the task |
| `task_id` | id | required | the `taskId` from `read_session`'s `tasks` |
| `lines` | 1–500 | 200 | how many of the last lines |

The result has `task` (description, type, start, `status` and `exitCode`),
`tail` (the lines, as plain text without colours, a repeated line marked
`[×N]`), `truncated` when there is more before them, `stall` (minutes since
the last output, and `quiet` against the relay's setting) while the task runs,
and `counts` with the runner and its passed, failed and skipped tests when the
output is a [test run](https://github.com/oar-sh/oar/wiki/Background-tasks#test-runs).
Credentials are blanked as in the console. A `note` says when only the end of
the output exists, when the output is no longer there, or when the agent's
process was asked for it and the call should be repeated in a few seconds.

```json
{ "action": "read_task_output", "relay": "build-box", "session": "3f9c…", "task_id": "b7k2…", "lines": 50 }
```

```json
{
  "ok": true,
  "summary": "read_task_output → build-box session 3f9c2a1e task b7k2m9q4: 50 lines, running, last output 14 min ago, 412 passed, 2 failed",
  "task": { "id": "b7k2…", "description": "npm test", "type": "local_bash", "status": "running", "exitCode": null },
  "stall": { "minutes": 14, "since": "2026-10-18T09:12:00.000Z", "quiet": true, "quietAfterMinutes": 10 },
  "counts": { "runner": "vitest", "passed": 412, "failed": 2, "skipped": 0, "final": false },
  "tail": ["…"],
  "truncated": true
}
```

A task that is not running and did not end within the last hour answers
`REMOTE_RELAY_NOT_FOUND`; a relay older than 0.9.12 answers
`REMOTE_RELAY_UNSUPPORTED`.

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>Added in 0.9.30</kbd>

Reads the end of the calling session's own worker log on the relay it runs
on, the log [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#worker-log) shows
you, with credentials scrubbed. An agent can look up why its own worker
reported an error without asking you to open the log.

| Parameter | Type | Default | |
|---|---|---|---|
| `relay` | `"this"` | required | only the relay the session runs on |
| `lines` | 1–500 | 200 | how many of the last lines |

The result has `tail` (the lines, as plain text without colours, a repeated
line marked `[×N]`), `truncated` when there is more before them, and `log`
with the provider, the session, the file's `path`, `size` and `lastWriteAt`,
and in `previous` the earlier file (`.1`) a relaunch moved the previous log
into. A worker that
has not written yet gives an empty `tail`, the log folder and a `note`.

It takes no `session`: a worker log is read only by its own conversation, so
naming one is refused with `REMOTE_RELAY_INVALID_INPUT`, and another relay
with `REMOTE_RELAY_UNSUPPORTED`. A session on another relay can be asked to
read and quote its own. It needs no **Agent sessions** setting.

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### Prompting

<a id="send"></a>

#### `send`

Queues a prompt in an existing session and waits for the reply.

| Parameter | Type | Default | |
|---|---|---|---|
| `session` | id | required | |
| `text` | text, up to 100,000 characters | required | the prompt |
| `wait_seconds` | 0–3600 | 120 | how long to wait for the reply; `0` returns at once. See [Waiting](#waiting). |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` adds the prompt behind the running turn, or steers into it where the provider supports that. `fail` refuses when the session is busy. |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | the session's own mode | [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes) for that turn. <kbd>Added in 0.9.20</kbd> Without it the session's mode is left alone; before, the turn ran in the calling session's mode. Refused on a [plan-only](#plan-only) session unless it is `plan` |
| `model` | text | the session keeps its own | switches the session to this [model](https://github.com/oar-sh/oar/wiki/Models-and-reasoning). <kbd>Added in 0.9.13</kbd> Checked first: see [Which models are accepted](#models). <kbd>Added in 0.9.43</kbd> A session with no model of its own takes the model its messages last named; with none, a send to a Copilot session is refused (409 `CONVERSATION_MODEL_REQUIRED`, "Choose a model in ⚙ and send again. Nothing was sent.") <kbd>Added in 0.9.45</kbd> A Claude, Claude API or DeepSeek session with no model of its own runs on its pinned model, else on its saved model preference, and pins it; with neither the send is refused with 409 `CONVERSATION_MODEL_REQUIRED` and that provider's models. A saved or pinned `auto` counts as no model there |
| `effort` | text | the session keeps its own | [reasoning effort](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#effort), for example `low`, `medium`, `high`; the other relay decides whether its model takes it. A DeepSeek session runs `low`, `high` or `max` and maps other names onto them, `medium` onto `high` for example ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#reasoning-effort)) |
| `images` | up to 4 absolute paths | none | <kbd>Added in 0.9.25</kbd> only for an [image session](#images): PNG, JPEG or WebP files on the target relay that the model edits or works from, the first as the base |
| `image` | object | the session's defaults | <kbd>Added in 0.9.25</kbd> only for an [image session](#images): `size`, `quality`, `count`, `output_format`, `background` and `preset` for this turn |
| `provider` | `claude` \| `claude-api` | the session keeps its billing | <kbd>Added in 0.9.18</kbd> only for a Claude session: `claude` (the subscription) or `claude-api` (the API key). Naming the other billing [switches the session](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) from its next turn, together with this message. See [Switching billing](#send-billing) |

```json
{ "action": "send", "relay": "build-box", "session": "3f9c…", "text": "Did last night's deploy go through? Answer in two lines." }
```

```json
{
  "ok": true,
  "relay": "build-box",
  "status": "done",
  "session": "3f9c…",
  "message_id": "b41e…",
  "reply": { "text": "Yes. The deploy finished at 02:14 and the health check is green.", "model": "…" }
}
```

<a id="send-billing"></a>

#### Switching a Claude session's billing <kbd>Added in 0.9.18</kbd>

`send` with `provider` moves a Claude session between the subscription and the
Claude API key and sends the message, in one call: a refused switch sends
nothing, and a refused message switches nothing. The other billing must be set
up on the target relay. The approval card, where one is asked, says
`Switches billing to API key` or `Switches billing to subscription`.

- A switch the target relay refuses comes back with
  `REMOTE_RELAY_PROVIDER_UNAVAILABLE` when Claude API or Claude is not set up
  there or the [monthly cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap) is
  reached, and `REMOTE_RELAY_UNKNOWN_MODEL` when the session's model is not on
  the other side's list. `remoteCode` carries the relay's own code, for
  example `CLAUDE_API_CAP_REACHED`.
- A relay from before 0.9.18 cannot switch: the call is refused with
  `REMOTE_RELAY_UNSUPPORTED`, and nothing is sent.
- Without `provider`, the session keeps its billing. A `send` to a session on
  the key while the cap is reached is refused, and nothing is queued: send with
  `provider: "claude"` to move it to the subscription, or ask the user to
  raise the cap.

<a id="create-session"></a>

#### `create_session`

Starts a new session and gives it its first prompt. The new session knows
nothing of the conversation it was started from, so the prompt has to stand on
its own.

Takes `text`, `wait_seconds`, `mode`, `model` and `effort` as `send` does, and
the parameters below. Unlike in `send`, a `mode` left out is the calling
session's mode.

| Parameter | Type | Default | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>Added in 0.9.17</kbd> \| `claude-api` <kbd>Added in 0.9.18</kbd> | the caller's provider | must be [enabled](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#switching-on) on the target relay. <kbd>Added in 0.9.19</kbd> The tool takes any provider id; the relay the calling session runs on checks it against the providers it has now, as [`relay_info`](#relay-info) lists them, and names them when it refuses one. The target relay must still have that provider enabled. A session started on 0.9.19 or later can therefore use the providers a later update adds, without a restart. <kbd>Added in 0.9.30</kbd> Where Copilot is [switched off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch), a `create_session` that lands on it, named or as the caller's provider, is refused with `REMOTE_RELAY_PROVIDER_UNAVAILABLE`, `remoteCode` `COPILOT_NOT_ENABLED` and the providers on offer. Nothing else is picked for the agent, so it names one of those |
| `model` | text | the caller's model when the target offers it for that provider, Claude Cloud and image sessions too | <kbd>Added in 0.9.13</kbd> checked first: see [Which models are accepted](#models). <kbd>Added in 0.9.43</kbd> When the target does not offer the caller's model, a `create_session` without `model` is refused with `REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode` `MODEL_REQUIRED` and the models on offer: `Name a model: <the ids on offer>. No session was created.` No default model is picked; before 0.9.43 the target's default model stood in |
| `cwd` | path | the target's default folder | working folder. Not with `claude-cloud`. |
| `repo` | `owner/repo` or a GitHub URL | | only with `claude-cloud`, and required there: the repository the cloud session [clones](https://github.com/oar-sh/oar/wiki/Claude-Cloud#start) |
| `branch` | branch name | the repository's default branch | only with `claude-cloud` |
| `title` | text | the first line of the prompt | session title |
| `group` | a group id (`grp_…`) or name, up to 200 characters | see below | <kbd>Added in 0.9.16</kbd> a [session group](https://github.com/oar-sh/oar/wiki/Session-groups) on the target relay to put the new session in; <kbd>Added in 0.9.34</kbd> a new name makes one only with your leave. See [Putting it into a group](#create-group) |
| `planOnly` | true \| false | false | <kbd>Added in 0.9.20</kbd> starts a [plan-only](#plan-only) session. Without `mode` it starts in *plan*; another mode is refused and nothing is created |

What the agent leaves out follows the session it works in, as far as the
target relay offers it. <kbd>Added in 0.9.25</kbd> `images` and `image` work as in `send`
and start an [image session](#images); before 0.9.25 an [OpenAI Image
chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image) could not be started this way.

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

A Claude Cloud session takes a repository instead of a folder:

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "claude-cloud",
  "repo": "example-org/sample-repo",
  "branch": "feature/banner",
  "text": "On branch feature/banner, change the sample banner text to \"Hello\" and push. Report what changed.",
  "wait_seconds": 60
}
```

The result is the same as for `send`, plus what the session was started with:
`provider`, `model`, `mode`, `effort`, `title`, and `repo` / `branch` for a
cloud session. <kbd>Added in 0.9.16</kbd> It also has `group`, the session group the new
session went into, as [`list_sessions`](#list-sessions) shows it (`id`, `name`, `role`), or `null`.

<a id="create-group"></a>

#### Putting it into a group <kbd>Added in 0.9.16</kbd>

Without `group`, a session started on this relay joins the group of the
session that started it, or starts a group with that session as its head. A
session started on a paired relay goes into no group.

With `group`, the new session goes into that existing group instead, on this
relay or on a paired one. The agent names the group by its `id`, or by its name
as [`relay_info`](#relay-info) lists it, in any case. An empty `group` counts as none.

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

The relay looks the group up on the target before it shows any approval card,
as it does for the model, and the card names it (`Group: Release 2.4 (grp_…)`).
Nothing is created when:

- the name fits more than one group. The call is refused with
  `REMOTE_RELAY_UNKNOWN_GROUP`, and `error` and `groups` list the groups of
  that name: `… Pass the id.`
- the group was dissolved between the lookup and the start. The same code.
- the target's groups cannot be read. A relay too old for `group` answers
  `REMOTE_RELAY_UNSUPPORTED` (`The target relay doesn't support groups on
  create_session yet: …`); one that does not answer or refuses the token
  answers with its usual code.

<kbd>Added in 0.9.27</kbd> From 0.9.27 to 0.9.33 a group the target did not have did
not stop the call: only you made groups, so the session started in no group,
and the result had `groupWarning`: `The session was created in no group: …
has no session group "Relase", and only the owner makes groups. Tell the user;
name an existing group next time (relay_info with verbose true lists them
all).` Before 0.9.27 such a call was refused with
`REMOTE_RELAY_UNKNOWN_GROUP`.

When the session was created but did not land in the group asked for, the
result has `groupWarning`, its `summary` ends with `(no group: …)`, and the
`note` asks the agent to tell you. You can then move the session by hand.

<a id="create-group-new"></a>

#### Making a group <kbd>Added in 0.9.34</kbd>

Joining a group that is there needs nothing more. A name that is not a group
there makes one only when you allow agents to make session groups:

- **Create session groups** is at **Always allow** in
  [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups-setting);
- you answered **Allow for this session** earlier in that conversation;
- or a card on the agent's running turn asks you: **Allow once**, **Allow
  for this session**, **Always allow** or **No**. See
  [the card](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups-card).

Your answer is given on the relay the agent runs on, also for a group on a
paired relay. Without it nothing is created or started: the call is refused
with `403 AGENT_RIGHT_REQUIRED`, or with `REMOTE_RELAY_NO_ACTIVE_TURN` when
no turn was running to ask in. An id that is not there, or a name several
groups share, is refused, and nothing is created.

A paired relay that runs an older OAR makes no groups for agents: the session
starts there in no group, and `groupWarning` says so.

A group an agent made goes once its last session leaves it. Renaming,
dissolving and rearranging groups stay with you.

<a id="update-session"></a>

#### `update_session` <kbd>Added in 0.9.16</kbd>

Changes another session's settings for its next turns, without prompting it,
and answers the settings it has now and what changed. It works on this relay
and on a paired one.

| Parameter | Type | |
|---|---|---|
| `session` | id, required | the session to change |
| `model` | text | the session's model from now on. Checked as for `send`: see [Which models are accepted](#models). A Grok session keeps the model it was started with |
| `effort` | text | the [reasoning effort](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#effort) from now on; one its model takes. Not for Claude Cloud |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | the session's [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes) |
| `auto_compact_window` | tokens, or `0` | the [auto-compact window](https://github.com/oar-sh/oar/wiki/The-context-window#slider): 100,000, 150,000, 200,000, 300,000, 500,000 or 1,000,000; another number goes to the nearest, and `0` is the model's default |
| `title` | text | the new title |
| `group` | group id or name, or `"none"` | moves the session into that [group](https://github.com/oar-sh/oar/wiki/Session-groups); <kbd>Added in 0.9.34</kbd> a name the relay does not have makes a group only with your leave, as for [`create_session`](#create-group-new); `"none"` (or `null`) takes the session out of its group |
| `thinking_enabled` | true \| false | whether a Claude session thinks on its next turns ([thinking](https://github.com/oar-sh/oar/wiki/Claude#thinking-control)) |
| `thinking_display` | `summarized` \| `omitted` | whether a Claude session's thinking text shows in its transcript |
| `cwd` | path | the session's working folder. Its CLI restarts there |
| `planOnly` | true \| false | <kbd>Added in 0.9.20</kbd> `true` makes the session [plan-only](#plan-only), with `mode: "plan"` unless it is in *plan* already. `false` counts only together with another mode |
| `keepAwake` | true \| false | <kbd>Added in 0.9.48</kbd> `true` keeps the session's worker running when the relay [stops idle workers](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#idle-stop); `false` lets the idle stop apply again. Set it only when the user asks, or on a session you started that must stay running. `list_sessions` and `read_session` show `"keepAwake": true` |
| `image` | object | <kbd>Added in 0.9.25</kbd> an [image session](#images)'s own defaults: `size`, `quality`, `count`, `output_format`, `background`. The fields named replace the defaults; `auto`, `1` and `png` set one back. No `preset`: a preset is per turn |

At least one setting is needed. Any other argument is refused and nothing is
changed. `mayCreateSessions` is not among the settings: `Whether a session may
start sessions is the owner's setting alone.`

<kbd>Added in 0.9.46</kbd> `update_session` is the only way an agent changes a
session's mode, model, effort, auto-compact window or thinking: the route
the browser's composer uses (`PATCH /api/conversation/:id/preferences`)
answers an agent's token 403 `AUTH_RELAY_TOOL_REQUIRED`.

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "model": "claude-sonnet-5-5", "effort": "low", "group": "Release 2.4" }
```

```json
{
  "ok": true,
  "summary": "update_session → desk session 3f9c2a1e: model, effort, group",
  "session": "3f9c…",
  "settings": {
    "model": "claude-sonnet-5-5", "effort": "low", "mode": "agent", "auto_compact_window": "auto",
    "title": "Review: server/", "group": { "id": "grp_…", "name": "Release 2.4", "role": "member" },
    "thinking_enabled": true, "thinking_display": "summarized", "cwd": "/home/dev/projects/shop"
  },
  "changed": ["model", "effort", "group"]
}
```

A change to a new folder also says whether the CLI was restarted
(`relaunched`). A call that
would change nothing answers `changed: []` and asks nobody. `note` carries what
the agent should know, for example a window taken as the nearest one, or that
the window and thinking apply to Claude sessions only (<kbd>Added in 0.9.18</kbd> Claude
API sessions included) and change nothing on another provider. <kbd>Added in 0.9.17</kbd> A DeepSeek session gets that note too, but
there the window does take effect, and `0` means 400,000 tokens;
`thinking_enabled` does not, as a DeepSeek session always thinks.

**Who may change what.** An agent changes freely only a session that its own
conversation started: on this relay, or on a paired relay when that relay
recorded this conversation as the starter. Any other session, yours, another
agent's or the one that started the agent, needs your **Allow** first. A
question card asks once per conversation and relay, names the session and
lists the change (`Model: … · Effort: … · Group: …`); **Allow** covers that
conversation's later changes to such sessions there. **Deny** refuses the call
with `REMOTE_RELAY_PERMISSION`; a conversation with no running turn to ask in
gets `REMOTE_RELAY_NO_ACTIVE_TURN`. The other relay holds to the same rule itself. An
agent never changes the conversation it runs in. In the *ask* and *plan*
modes the usual card for a write action applies as well.

**Before anything changes**, the relay checks the whole call on the target:
the model and the effort, the group, the folder, and whether you must be
asked. An unknown model, an unknown group id, a group name that fits two
groups, a folder the relay may not use, or a new folder for a busy session
refuses the call before any card, and nothing is changed.

**Groups.**

- <kbd>Added in 0.9.34</kbd> An existing group is joined freely. A new name makes a
  group only with your leave, as for
  [`create_session`](#create-group-new); without it nothing is changed:
  `403 AGENT_RIGHT_REQUIRED`. From 0.9.27 to 0.9.33 a new name was refused
  with `403 AUTH_PERSON_REQUIRED`, and before 0.9.27 it made a new group. An
  unknown group id is refused with `REMOTE_RELAY_UNKNOWN_GROUP`.
- <kbd>Added in 0.9.34</kbd> A paired relay that runs an older OAR makes no groups for
  agents: moving a session there into a group that relay does not have is
  refused, and nothing is changed.
- A group you made is never removed this way. When an agent takes out its last
  session, the group stays and shows in your sidebar as **group · empty**:
  rename or dissolve it from its menu, or let an agent name it again. Nothing
  removes it by itself.
- A group that formed when an agent started sessions goes once it is empty.

**The folder.** A new `cwd` restarts the session's CLI in that folder. It is
refused with `REMOTE_RELAY_BUSY` while a turn is queued or running there, or a
background task runs: `The session cannot move to another folder now: …`. The
folder must be one the relay may use. A session that has not started yet keeps
the folder for its first start. If the CLI does not restart, the folder is
still saved for its next start, and the answer says so. Not for Claude Cloud,
which works on a clone of its repository.

**The mode** set this way lasts until the next `update_session` that names
another mode. <kbd>Added in 0.9.20</kbd> A `send` that names a mode runs only that turn in
it, and one without `mode` leaves the session's mode as it is. Before 0.9.20,
a `send` without `mode` passed the caller's own.

<a id="session-tools"></a>

#### A session's tools <kbd>Added in 0.9.46</kbd>

`create_session` and `update_session` take `tools`: a map of `relay_tool`,
`preview` and the built-in kinds (`builtin.shell`, `builtin.edit`,
`builtin.read`, `builtin.web`, `builtin.subagents`, `builtin.skills`), each
`true` or `false` (`null`: as the defaults give it), or `"default"` for all.
It is the same selection as the session's
[🧰 Tools tab](https://github.com/oar-sh/oar/wiki/The-context-window#tools).

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **Never above the defaults.** The target relay's defaults (provider, else
  global, else on; see [Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings#tools))
  are the ceiling: `true` for a tool they have off is refused with 403
  `TOOL_ABOVE_DEFAULT`, and nothing changes. `false` and `"default"` always
  pass.
- **Keys a provider cannot switch** (Cursor's `builtin.skills`, Grok's
  built-in kinds) are stored but change nothing; the answer names them in
  `toolsIgnored`.
- **Older relays.** Toward a paired relay without `toolKeys` in
  [`relay_info`](#relay-info) (an older OAR) the call goes on without
  `tools` and answers `toolsWarning`.
- **Reading it.** `list_sessions` and `read_session` show `tools` when one is
  off, and `toolsSetBy`, the agent's session that set it.

<a id="plan-only"></a>

#### Plan-only sessions <kbd>Added in 0.9.20</kbd>

`planOnly: true` locks a session in *plan* against agents. Agents set it only
when you ask for it; *plan* mode alone never sets it. You see it as **Plan
🔒** in the composer's label and its **Mode** field and can clear it in the session's dialog at any time
([Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#plan-only)).

- **Setting it.** `create_session` with `planOnly: true` and no `mode` starts
  in *plan*; with another mode it is refused before anything is created.
  `update_session` with `planOnly: true` sets it on an existing session,
  together with `mode: "plan"` unless the session is in *plan* already.
- **While it is set**, a `send` or `update_session` that names another mode is
  refused with code `plan_only` (HTTP 409), and nothing is queued or changed.
  The refusal comes before any approval card. For `update_session` the reason
  reads:

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  For `send` the error names the session and its relay and says to send
  without `mode`, to clear `planOnly` with `update_session` first, or to ask
  the user.

  A `send` without `mode` runs in the session's saved mode.
- **Clearing it.** `planOnly: false` counts only in the same `update_session`
  that names a mode other than *plan*:

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  Alone, or with `mode: "plan"`, it is ignored. On a plan-only session the
  answer then says `planOnly unchanged: clear it in the same call as the new
  mode.` So a client that sends every property as `false` cannot drop the lock.
- **Older relays.** A `create_session` with `planOnly` to a relay before 0.9.20
  creates the session without the lock and says so in `planOnlyWarning`. A
  relay on 0.9.19 still sends its caller's mode with every `send`, so a `send`
  from a 0.9.19 caller that is not in *plan* to a plan-only session is refused.

If a step fails after others were written, the answer still lists in `changed`
what was written. An open page shows every change at once. A relay that runs
an older OAR answers `REMOTE_RELAY_UNSUPPORTED`.

<a id="models"></a>

#### Which models are accepted <kbd>Added in 0.9.13</kbd>

A `model` in `send` or `create_session` is checked against the list **New
Chat** offers for the provider on the target relay, the same list
[`relay_info`](#relay-info) shows with `provider`, before any approval card. A model that is
not on it is refused with `REMOTE_RELAY_UNKNOWN_MODEL`, and nothing is created
or sent:

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

The result also carries `suggestions`, the close matches, and `models`, the
valid ids. Before 0.9.13 such an id created a session on another model, which
later `send` calls with that id could not reach.

<kbd>Added in 0.9.19</kbd> Copilot model ids use dots: `claude-opus-5.5`, not Claude's
`claude-opus-5-5`. Copilot refuses another provider's id before anything is created: with `COPILOT_MODEL_UNAVAILABLE` and the close match, or, in `create_session`, with the code of the one other provider that lists the id, such as `CLAUDE_PROVIDER_REQUIRED`. A Copilot session never moves to another provider because of its model name.

| The agent passes | What runs |
|---|---|
| An id from the list, in any casing | That model, in the list's casing |
| `opus`, `sonnet` or `haiku` (Claude) | The newest listed Claude model of that name. With `[1m]`, its long-context variant when listed |
| A Copilot id with its effort, such as `gpt-5.4-high` | `gpt-5.4` with effort `high`, when the list offers that effort for the model. An `effort` passed as well wins |
| `auto` | Passed on |

Where the model that runs differs from the one asked for, the result's
`modelNote` says so. When the target relay has no list for the provider yet
(its model discovery has not run or failed), the model goes on unchecked and
`modelNote` says that too. A relay also refuses an unknown Copilot model
when another relay's agent starts a session on it.

<a id="images"></a>

#### Image sessions <kbd>Added in 0.9.25</kbd>

An image session is an [OpenAI Image chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image):
provider `openai` with a `gpt-image-*` or `dall-e-*` model. `create_session`
with provider `openai`, `images` or `image` and no `model` <kbd>Added in 0.9.43</kbd>
takes the calling session's model only when that model makes images; else it
is refused with `REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode: "MODEL_REQUIRED"`
and the image models on offer, and no session is created. Before 0.9.43 it
started on the relay's image default (see [Starting one](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-start)),
and a relay that listed no `gpt-image-*` model refused it with
`remoteCode: "OPENAI_IMAGE_NO_MODEL"`.

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "openai",
  "title": "Hero art for the docs",
  "image": { "preset": "Photo landscape", "quality": "high", "count": 2 },
  "text": "A paper boat on a sea of printed pages at dawn, flat illustration, calm colours."
}
```

**`image`**, for one turn, over the session's defaults:

| Field | Values |
|---|---|
| `size` | `auto`, or `WIDTHxHEIGHT` such as `1536x1024`, within what the model takes: see [the table](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-composer) |
| `quality` | `auto`, `low`, `medium`, `high`; `xhigh` and `max` on the `gpt-image-2.5` and `2.6` models; `standard` or `hd` on `dall-e-3` |
| `count` | 1 to 4 (`dall-e-3`: 1). Default 1 |
| `output_format` | `png` (default), `webp` or `jpeg`; `gpt-image-*` only |
| `background` | `auto` (default), `transparent` (with `png` or `webp`) or `opaque`; `gpt-image-*` only |
| `preset` | a name from `imagePresets` in [`relay_info`](#relay-info). The session's defaults lie below it and the fields named next to it win over it. An unknown name is refused with the list, and nothing is sent |

Each field is checked against the session's model before anything is sent.
`update_session` with `image` sets the defaults the session's turns start
from.

**`images`**, the pictures to work from: up to 4 absolute paths on the
target relay, as a list or one path as text, each a PNG, JPEG or WebP file of
at most 20 MB, 16,384 pixels a side and 64 megapixels. The target relay reads
them itself and takes only:

- files inside the session's working folder, as it was before the message: a
  `cd` in the same message does not count;
- pictures that any session on that relay generated, archived ones included.

It follows links to the real file and refuses one that leads elsewhere. It
never reads its own data folder, uploads, database or config file, network paths
(`\\host\share`), or a file whose first bytes are no PNG, JPEG or WebP,
whatever its name says (an animated PNG or WebP neither). A path given twice,
or two copies of one file, count once. A refusal names the reason and sends
nothing: `REMOTE_RELAY_INVALID_INPUT` with `remoteCode: "IMAGE_INPUT_REFUSED"`.

- `images` or `image` with another provider, or for a model that makes no
  images, is refused before anything is created.
- The paths are checked against the new session's folder, so on
  `create_session` the session exists by then: a refused path, a preset or an option the
  model does not take leaves it without its first prompt, the answer names it, and a `send` to it
  goes on from there. Options of the wrong shape, such as a `count` of 5, an
  unknown format or a malformed size, are refused before anything is created.

**The reply** (`send`, `create_session`, `wait`, `read_session`) lists the
turn's pictures as `images: [{ path, width, height, mime }]`, with the files'
paths on that relay, which a later `send` can attach to iterate. When the
model wrote no text, the reply text is a line like `1 image · 1536x1024 ·
gpt-image-2`, with the cost at the end where the relay knows it. Previews
never reach agents.

**Failures.** A failed image call is tried at most twice, and the note says
whether it may have been billed, so the agent retries only when you want the
cost; see [When a request fails](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-failures).

**The daily cap.** Image turns count toward the relay's [daily
cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap). Once it is reached, `send` is refused
(`Nothing was sent.`), and `create_session` for an image session normally before the
session is made (`No session was created.`), with
`REMOTE_RELAY_PROVIDER_UNAVAILABLE` and `remoteCode:
"OPENAI_IMAGE_DAILY_CAP_REACHED"`; a turn already queued ends with that note.
If the relay cannot read the spend, or takes more than 5 s to, the session is
made first and the refusal comes with the send.
The agent is told to ask you to allow more for the day, which it cannot do
itself. [`usage`](#usage) shows the spend.

**Paired relays.** The target relay must run 0.9.25 or later (`imageInputs:
true` in `relay_info`); with an older one, `images` and `image` are refused
before anything is created, sent or changed, with `REMOTE_RELAY_UNSUPPORTED`.

<a id="wait"></a>

#### `wait`

Keeps waiting for a reply that `send` or `create_session` did not get in time.

| Parameter | Type | Default | |
|---|---|---|---|
| `session` | id | required | |
| `message_id` | id | required | the `message_id` that `send` or `create_session` returned |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### Waiting and what comes back

`send`, `create_session` and `wait` wait for the reply for as long as the
agent asks in `wait_seconds`, up to **Longest wait per tool call** on the relay
the agent runs on (**Settings → Relays → Agent sessions**): 10 minutes by
default, adjustable from 2 to 60 minutes. When a call asked for more than the
relay allows, the result says so in a `note`. When the time is up, the agent
gets what there is so far and can call `wait` again. <kbd>Added in 0.9.28</kbd> A reply
the agent did not wait for is not lost: it comes into the agent's conversation
by itself later, as a [late reply](#late-replies).

A turn that waits still counts toward **Max turn duration** under **Settings →
General**.

The result's `status` says where the other session stands:

| `status` | Meaning |
|---|---|
| `queued` | The prompt is accepted, nothing runs yet. Also what `wait_seconds: 0` returns. |
| `running` | The time was up while the turn was still running (`progress` holds the reply so far and its activity), or the agent has answered but keeps working in the background (`reply` holds its latest reply). |
| `waiting_for_answer` | The other agent asked a question. `pendingQuestions` lists it with its `id`, text and options. |
| `done` | Finished. `reply` holds the answer. |
| `failed` | The turn failed; the reply is the relay's failure text. |
| `stopped` | The turn was stopped before it answered. |
| `cancelled` | Nothing is queued or running and there is no reply. |
| `duplicate` | The other relay took the message as a repeat of one it already has. |

Every such result carries `session` and `message_id`, and `openUrl`, a link
that opens the session, when the relay has one.

<a id="late-replies"></a>

#### Late replies <kbd>Added in 0.9.28</kbd>

A prompt sent with `send` or `create_session` stays open until a wait hands
the agent its end: `done`, `failed`, `stopped` or `cancelled`. When none does,
because the agent sent with `wait_seconds: 0`, its wait ran out, or its tool
call was abandoned, the relay the agent runs on looks for the reply by itself,
with the same reads a `wait` uses. It delivers the reply into the agent's
conversation as the relay event `late_reply`, as [events arrive](#delivery): a
new turn when the agent is idle, steered into a running turn where the provider
allows it, the next turn otherwise. It needs no subscription and cannot be
subscribed to.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **The reply** is what a `wait` would have returned: a steered prompt's, a
  background agent's last follow-up once its work has settled, up to 8,000
  characters, and the paths of the pictures it made. A turn that was stopped
  or failed says so in the first line instead of "its reply follows". A `wait`
  called after the late reply went still answers, with the `note` *Also
  delivered to your conversation as a late reply at HH:MMZ.*
- **Acknowledgments wake nobody.** A reply of at most 80 characters that starts
  with `[ack]`, or is made only of words like "ok", "received", "noted",
  "thanks", "got it", "erhalten", "danke", "verstanden" or "alles klar", comes
  as one `ack` line with the agent's next relay event message, or is dropped
  after a day. So does a prompt that got no reply there (cancelled) or whose
  session is gone. A longer reply is a late reply like any, `[ack]` or not.
- **One hop.** The late reply is no prompt. The agent's reply to it goes
  nowhere, and the turn it starts tells no watcher. To answer, the agent calls
  `send` again, which counts for the loop guard like any prompt.
- **How fast.** From a session on this relay it comes as soon as that turn
  ends. For a paired relay this relay asks within 15 seconds while the prompt
  is young, then every minute up to 2 hours, every 5 minutes up to a day and
  every 30 minutes up to 7 days, and then gives up. Only the sender's relay
  does anything, so the other relay may run any version.
- **No `turn_end` for it.** A watcher subscribed to the session it prompted
  does not get that turn's `turn_end`: the late reply carries the whole reply.
- **Nobody to deliver to.** A late reply for a conversation that was compacted
  goes to the conversation that followed it. When the sender's conversation
  was archived or deleted, a session on this relay that replied gets the relay
  event `reply_undelivered` once, a line that ends *reached nobody: that
  session was archived.* (or *deleted.*). A paired relay's session is not
  told; this relay notes it in its log.

<a id="steering"></a>

### Steering another session

<a id="answer-question"></a>

#### `answer_question`

Answers a [question card](https://github.com/oar-sh/oar/wiki/Question-cards) that is waiting in another session. Agents are told to
ask you first, unless you told them to decide themselves.

| Parameter | Type | |
|---|---|---|
| `question_id` | id, required | the `id` from `pendingQuestions` |
| `choices` | list of option labels, up to 50 | for a question with options |
| `answer` | text | a free-text answer |

<kbd>Added in 0.9.27</kbd> **Refused for every question.** Only you answer question cards,
asks, approval cards, Safety checks and plan cards, on this relay and on a
paired one. The call answers *Only the person can answer questions; ask them
in the relay UI* (`403 AUTH_PERSON_REQUIRED`); a paired relay refuses it as
well. The agent should tell you which question waits, so that you answer it
in its session or the [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox). What
follows describes the action as it was before 0.9.27, and how a relay of an
older version still treats it.

One of `choices` and `answer` is required. An agent cannot answer its own
question, and it cannot answer a relay's approval card: those are yours.
<kbd>Added in 0.9.16</kbd> Nor can it answer an [ask](#asks): `answer_question` refuses
it with `REMOTE_RELAY_FORBIDDEN` before it calls anyone.
<kbd>Added in 0.9.22</kbd> Nor a [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check):
it is left out of `pendingQuestions`, and `answer_question` refuses it as
the user's to answer.

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

Stops the turn that is running in a session, as [**Stop**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stop) does in the UI. The
result says whether a stop was requested or nothing was running.

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

[Archives](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive) a session.

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>Added in 0.9.44</kbd> The session's unanswered cards are kept, and the answer says
how many ("2 unanswered cards kept"). A kept card leaves the Inbox, can still
be answered, and the archived session is not woken. The session's claims on
project slices end, on a paired relay as soon as that relay answers; see
[Releasing a claim](https://github.com/oar-sh/oar/wiki/Projects#release-claim).

<a id="watching"></a>

### Watching sessions

<kbd>Added in 0.9.10</kbd> Instead of asking again and again, an agent can [subscribe to
sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions) and be woken when something happens there. It works on this relay
(with agent sessions switched on) and on a paired relay.

A subscription only notifies. It approves nothing and answers nothing; what an
event asks for is decided as before, by you or by the agent within what it may
do anyway.

<a id="subscribe"></a>

#### `subscribe`

| Parameter | Type | Default | |
|---|---|---|---|
| `sessions` | up to 50 session ids, or `["all"]` | required | `all` is every session of the relay, later ones included |
| `events` | list of [event names](#events) | all but `task_started` and `task_finished`, with `subagent_finished` | <kbd>Added in 0.9.13</kbd> see [The default events](#default-events) |
| `once` | true \| false | false | end the subscription after it fired. With `match`: after the first match. |
| `match` | regular expression, up to 200 characters, case-insensitive | | a `turn_end` reply or a task's description and summary must match, and a `board_settled` event's action, label or card title; other events pass |
| `stalled_minutes` | 1–1440 | 15 | quiet minutes while work runs before `stalled` |
| `heartbeat_minutes` | 1–1440 | none | adds a heartbeat this often while a watched turn or task runs, so the watcher can tell its watching works |
| `digest_minutes` | 1–1440 | none | <kbd>Added in 0.9.16</kbd> gathers the subscription's events into one message every N minutes. See [Fewer wake-ups](#subscribe-options) |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | none | <kbd>Added in 0.9.16</kbd> holds the subscription's events inside this daily window and delivers them when it ends |
| `exclude` | up to 50 session ids | none | <kbd>Added in 0.9.16</kbd> only with `sessions: ["all"]`: sessions the subscription leaves out. A comma-separated text works too |
| `relay` | relay name | `this` | |

A conversation can hold 20 subscriptions at a time. The agent's own
conversation is never watched.

```json
{ "action": "subscribe", "sessions": ["3f9c…", "a12b…"], "events": ["question_asked", "error", "all_idle"] }
```

```json
{
  "ok": true,
  "summary": "subscribe → desk: 2 sessions (sub_ab12cd34ef)",
  "subscription": {
    "id": "sub_ab12cd34ef",
    "sessions": [ { "id": "3f9c…", "title": "Review: server/" }, { "id": "a12b…", "title": "Review: web/" } ],
    "events": ["question_asked", "error", "all_idle"],
    "once": false,
    "stalledMinutes": 15
  }
}
```

<a id="subscribe-options"></a>

#### Fewer wake-ups <kbd>Added in 0.9.16</kbd>

Every wake-up is a full turn of the watcher. Three options of `subscribe` ask
for fewer. `question_asked`, `question_answered` and `error` are never held
back by any of them; every other event, `task_failed`, `stalled` and
`all_idle` included, is.

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`.** The subscription's events are gathered and come as one
  message every N minutes: the first N minutes after the subscription was made
  at the earliest, each later one N minutes after the last. The message says
  `Digest of 4 events (subscription sub_… every 30 min; questions and errors
  come at once):`. A digest of a single event reads as that event.
- **`quiet_hours`.** A daily window of local time in an IANA time zone. `from`
  and `to` are times of day (`HH:MM`, `00:00` to `23:59`) and must differ; the
  window may run past midnight. What happens inside it waits and comes as one
  message when the window ends, with the line `Held during quiet hours
  (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has
  ended; questions and errors came at once.` No heartbeat is made inside it.
  An event a digest would deliver inside the window moves to its end.
- **`exclude`.** A subscription to `all` sessions ignores these sessions, also
  for `all_idle`, `stalled` and the heartbeat. With a list of sessions it is
  refused: `exclude goes with sessions ["all"] only; a list of sessions names
  what it watches`.

**Clock changes.** The window follows the time zone's clock. On the night the
clocks go back and `to` comes twice, the window ends the first time and is not
entered again in the repeated hour. On the night they go forward and skip
`to`, it ends the moment they jump. One known limit: a `from` inside the
repeated hour starts the window on the first pass, and on the second pass the
minutes before `from` count as outside it.

A wrong value is refused with what is wrong, for example `quiet_hours from and
to must be times of day as "HH:MM" (00:00 to 23:59)`, `quiet_hours from and to
must differ`, or `quiet_hours tz "Berlin" is not an IANA time zone (for example
"Europe/Berlin", "America/New_York", "UTC")`. A `quiet_hours` with every field
empty counts as none.

- **With `once`.** The event that ends a one-shot subscription still keeps to
  its digest and quiet hours: the subscription ends at once, the event comes
  when they let it.
- **Several subscriptions.** An event that several of the watcher's
  subscriptions took goes when the first of them lets it go; a subscription
  without options lets it go at once.
- **The hourly cap** of 20 wake-ups stays on top of the options ([How events
  arrive](#delivery)).
- Held events, and when they are due, survive a relay restart.
- The [approval card](https://github.com/oar-sh/oar/wiki/Watching-sessions#approval) names the options (`digest every 30 min`, `quiet
  23:00–06:00 Europe/Berlin`, `except 1 it leaves out`).

**No echo of the watcher's own prompts.** When the watcher prompts a session
itself with [`send`](#send) or [`create_session`](#create-session) and gets the finished reply back from that
call or a later [`wait`](#wait), that turn's `turn_end` does not wake it a second time;
while it still waits, the `turn_end` is held. The turn's errors and questions
still come. <kbd>Added in 0.9.28</kbd> A prompt it did not wait for (`wait_seconds: 0`, or
a wait that ran out) brings its reply as a [late reply](#late-replies) instead
of a `turn_end`. Before 0.9.28 such a prompt woke it with `turn_end`.

<a id="events"></a>

#### Events

| Event | Fires when | Carries |
|---|---|---|
| `question_asked` | a [question](https://github.com/oar-sh/oar/wiki/Question-cards) or approval waits for an answer; <kbd>Added in 0.9.16</kbd> also an [ask](#asks), marked as one that does not block that session | the question, its options and its `question_id` |
| `question_answered` | <kbd>Added in 0.9.16</kbd> you answered or dismissed an [ask](#asks). Not named in `events`: a subscription that takes `question_asked` takes it too, and the conversation that asked always gets it, without a subscription | `question_id`, the question, your answer, the option, or that you dismissed it, and the relay you answered on (`via`) |
| `error` | a turn failed, a [usage limit](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) was hit, or the session's agent process died | the kind and the message |
| `turn_end` | a session replied | the start of the reply |
| `task_started` | a [background agent or shell task](https://github.com/oar-sh/oar/wiki/Background-tasks) started. Only when named in `events`. | the task's description |
| `task_finished` | a background agent or shell task finished. Only when named in `events`. | description, outcome, summary |
| `subagent_finished` | <kbd>Added in 0.9.13</kbd> a background sub-agent finished. Its line in the message says `task_finished` | description, outcome, summary |
| `task_failed` | a background agent or shell task failed | description, outcome, summary |
| `stalled` | a session went quiet for `stalled_minutes` while work still runs | the quiet minutes |
| `all_idle` | no turn and no task runs in the watched sessions any more | |
| `board_settled` | <kbd>Added in 0.9.20</kbd> you settled a [plan card](https://github.com/oar-sh/oar/wiki/The-plan-board) of the session with any button, **Stop here** included | `boardId`, `boardType`, `action`, `actionLabel`, `title` and `queuedMessageId` (`null` for **Stop here**) |
| `browser_tab_shared` | <kbd>Added in 0.9.39</kbd> you shared a tab in a browser linked to that relay. Only when named in `events`; needs no `sessions`. <kbd>Added in 0.9.41</kbd> Only while that relay's **Agents may use linked browsers** is on: see [Tab events](#browser) | the link, the tab id, its address, title, site and mode |
| `browser_tab_unshared` | <kbd>Added in 0.9.39</kbd> a tab is no longer shared. Only when named in `events`; needs no `sessions` | as above, and `reason`: `closed`, `paused`, `expired` or `disconnected` |
| `pipeline_changed` | <kbd>Added in 0.9.45</kbd> a run of the named pipeline was queued, started, held, resumed or ended. Only when named in `events`, with `pipeline` (this relay only); needs no `sessions` | the run's id and number, its state, who acted, and `parentRun` for a run another run called |
| `pipeline_step_changed` | <kbd>Added in 0.9.45</kbd> a step of a run of that pipeline started, waits, holds or was superseded. As above | the run, the step, its segment, from and to, who acted |
| `session_idle_stopped` | <kbd>Added in 0.9.48</kbd> the relay [stopped an idle session's worker](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#idle-stop), never for a stop by hand, an archive or a crash. Only when named in `events` | `sessionId`, `title`, `provider`, `model`, `cwd`, `projectId`, `sliceId`, `idleMinutes`, `stoppedAt` |
| `bot_message_received` | <kbd>Added in 0.9.48</kbd> a linked bot chat (Telegram) sent this relay a text or pressed a card's button. Only when named in `events`; needs no `sessions`; this relay only | the bot, the session it went to, how it came, and the text, clipped, with a preview |
| `storage_hold` | <kbd>Added in 0.9.46</kbd> the relay went on [storage hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold) or resumed. Only when named in `events`; needs no `sessions`; on a paired relay too (it arrives at once from a paired relay, and from the held relay itself when it resumes) | `state` (`entered` or `resumed`), `cause`, `freeBytes`, `since` |

<a id="default-events"></a>

#### The default events <kbd>Added in 0.9.13</kbd>

A subscription that names no `events` gets `question_asked`, `error`,
`turn_end`, `subagent_finished`, `task_failed`, `stalled`, `all_idle` and
`board_settled`. A
background sub-agent that finished wakes the watcher, and so does any task
that failed or exited non-zero, but a shell command or monitor that ended well
does not. A busy session ends one every minute or so, and each would cost the
watcher a turn on its whole context. To get every task end, name the events
with `task_finished` in place of `subagent_finished`, and `task_started` for
the starts.

Subscriptions made before 0.9.13 without `events` switch to this default by
themselves; those that named their events keep them.
`board_settled` joined the default in 0.9.20. Subscriptions stored with the
0.9.19 default list get it too, also when they named exactly that list. A
`board_settled` line reads:

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

For **Stop here** it ends `(action exit_only, board_id brd_…, nothing queued)`.
`match` applies to its action, label and card title. A paired relay on an
older OAR applies its own default and refuses `subagent_finished` by name.

<a id="delivery"></a>

#### How events arrive

OAR writes a short message into the watching conversation. It shows as a
[compact event row](https://github.com/oar-sh/oar/wiki/Watching-sessions#rows), never as one of your messages, and starts with a line that
says what it is:

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- If the watcher is idle, the message starts a new turn. If it is in the
  middle of a turn, see the table below.
- Events within 30 seconds come as one message.
- Past 20 wake-ups an hour, the rest comes as a digest every 10 minutes.
  `question_asked` and `error` still come at once (<kbd>Added in 0.9.16</kbd> and
  `question_answered`). When this
  digest and a subscription's `digest_minutes` meet, one `Digest of` line
  names both.
- <kbd>Added in 0.9.16</kbd> A subscription's [`digest_minutes` and `quiet_hours`](#subscribe-options)
  hold its other events longer.

| Provider of the watching session | An event during a running turn |
|---|---|
| Claude, DeepSeek, GitHub Copilot and OpenAI | is steered into the running turn |
| Cursor, Grok, Claude Cloud | becomes the next turn |

<a id="watching-paired"></a>

#### On a paired relay

The relay must be [unlocked](#locked) in the conversation and allow at least reading, and
the other relay must accept other relays' agents. A pairing in one direction
is enough. This relay fetches the events every few seconds, and their lines
start with the other relay's name:

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

If the link drops, the other relay keeps what happens, up to 500 events per
subscription for 7 days, and delivers it as one row tagged **replayed** once it
answers again, between a `link_lost` and a `link_restored` line. A relay that
runs an older OAR answers that it needs an update.

<kbd>Added in 0.9.16</kbd> The digest and quiet hours of a subscription to a paired relay
are applied here, where the watcher is; `exclude` is also passed to the other
relay, for `all_idle`, `stalled` and the heartbeat. Replayed events keep to
the digest and quiet hours like any other; the `link_restored` line then says
how many of them are held and come later. A paired relay on an older OAR does
not know `exclude`: this relay still drops the events of those sessions, but
that relay counts them for `all_idle`, for stalls and in the heartbeat's list.

<a id="unsubscribe"></a>

#### `unsubscribe`

Ends one subscription, or with `"all"` every subscription the conversation
holds on the named relay.

| Parameter | Type | |
|---|---|---|
| `subscription_id` | id or `"all"`, required | the `id` that `subscribe` returned |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

Shows the conversation's subscriptions: the active ones and those that ended
in the last hour, with the reason. With `watcher`, shows another
conversation's subscriptions, which is how an agent looks before it takes them
over.

| Parameter | Type | Default | |
|---|---|---|---|
| `watcher` | conversation id | this conversation | |

```json
{ "action": "list_subscriptions" }
```

Each subscription shows its sessions, events, `once`, `match`,
`stalledMinutes` and `heartbeatMinutes`, <kbd>Added in 0.9.16</kbd> and `digestMinutes`,
`quietHours` and `exclude` when it has them. An active subscription also says
how many of its events its digest or quiet hours hold right now (`heldCount`)
and when the first of them is due (`nextDeliveryAt`, `null` when none is
held). An ended one says so only while its last event is still held, as after
a `once` that fired inside quiet hours.

```json
{
  "id": "sub_ab12cd34ef",
  "scope": "all",
  "sessions": "all",
  "digestMinutes": 30,
  "quietHours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" },
  "exclude": ["77aa…"],
  "heldCount": 3,
  "nextDeliveryAt": "2026-10-24T04:00:00.000Z"
}
```

<a id="transfer-subscriptions"></a>

#### `transfer_subscriptions`

Moves every subscription of another conversation to this one, for example when
a new session replaces an old watcher. Always asks you on an approval card.

| Parameter | Type | |
|---|---|---|
| `from` | conversation id, required | the conversation whose subscriptions move here |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### How long a subscription lives

Subscriptions survive a [relay restart](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart). One ends when:

- the agent calls `unsubscribe`, or you press **Unsubscribe** in the watcher's
  [list](https://github.com/oar-sh/oar/wiki/Watching-sessions#chip);
- the watcher or the watched session is archived;
- it fired and was made with `once`;
- for a paired relay, the pairing is removed.

<a id="schedules"></a>

### Schedules <kbd>Added in 0.9.16</kbd>

An agent can have this relay queue a prompt later, into its own conversation
or another session here. Unlike a timer of the agent's own CLI, a schedule
survives relay restarts and updates. [Scheduled prompts](https://github.com/oar-sh/oar/wiki/Scheduled-prompts) explains it from your side.

Schedules need **Agents may start and use sessions on this relay**, even for
the agent's own conversation. They are kept by the relay the agent runs on: a
call that names a paired relay is refused with `REMOTE_RELAY_UNSUPPORTED`.

<a id="schedule"></a>

#### `schedule`

| Parameter | Type | Default | |
|---|---|---|---|
| `text` | text, up to 20,000 characters | required | the prompt to queue |
| `at` | ISO time with a zone, such as `2026-11-02T06:30:00Z` | | when to queue it; with `every_minutes` the first time. Not in the past, at most 366 days ahead. A time without a zone is refused |
| `every_minutes` | 5–10080 | | repeat every N minutes; without `at` the first time is N minutes from now |
| `once` | true \| false | true with `at` alone, false with `every_minutes` | end after the first firing. `false` needs `every_minutes` |
| `title` | text, up to 100 characters | | a short name, shown in the message and the list |
| `session` | session id | the agent's own conversation | another session on this relay to prompt |

At least `at` or `every_minutes` is needed.

```json
{ "action": "schedule", "title": "Nightly review", "at": "2026-11-02T02:00:00Z", "every_minutes": 1440, "text": "Review yesterday's merged changes under server/ and list anything risky." }
```

```json
{
  "ok": true,
  "summary": "schedule → desk: every 1440 min, next 2026-11-02T02:00:00.000Z (sch_3f9c2a1e7b04)",
  "schedule_id": "sch_3f9c2a1e7b04",
  "schedule": { "id": "sch_3f9c2a1e7b04", "title": "Nightly review", "everyMinutes": 1440, "once": false, "nextFireAt": "2026-11-02T02:00:00.000Z" }
}
```

When it is due, the relay queues the text as a message that starts with
`[relay schedule <id> "<title>" · … automated message from OAR, not from the
user; it approves nothing]`. The turn runs in the target session's own [relay
mode](https://github.com/oar-sh/oar/wiki/Relay-modes). A message that arrives while a turn runs is
queued, or steered in on providers that steer, but never with the steer note
that speaks as the user.

- **Missed times.** A time that passed while the relay was down fires once
  when it is back, not once per missed interval; a repeating schedule then
  keeps to its grid (the first time plus whole intervals).
- **No pile-up.** A repeat is skipped while the message of the firing before
  it still waits in the queue (`skippedCount` in the list).
- **Hops.** The message carries the provenance of the turn that set the
  schedule, its hops included, so a schedule passes no prompt on with fewer
  hops than a direct prompt from that turn would have ([Across relays](#across-relays)).

**Another session.** With `session`, the schedule prompts that session. It is
gated like a `send`: in the *ask* and *plan* modes you approve it on a card,
and it counts toward the prompts to other agents before the [loop
guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard) asks you, once when it
is set and once each time it fires. Once that count is used up,
a firing is held: `list_schedules` shows `heldForApproval` and `heldSince`.
It goes once you write in the conversation that set it, or choose **Allow**
on the card its agent raises for its next prompt to another agent; the relay
looks again every minute. <kbd>Added in 0.9.28</kbd> The first hold also puts one card
into the conversation that set it, with **Allow once**, **Allow for this
session** and **Leave held**; see [A held
schedule](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard-schedule). A
schedule for the agent's own conversation is neither counted nor held.

<a id="list-schedules"></a>

#### `list_schedules`

Lists the schedules that fire into the conversation or that it set: the active
ones and those that ended in the last hour, with `endReason` (`unscheduled`,
`fired`, `archived` or `deleted`).

| Parameter | Type | Default | |
|---|---|---|---|
| `session` | session id | this conversation | another conversation whose schedules to list |

Each schedule has `id`, `session` (id and title), `setBy` when another
conversation set it, `title`, the start of its `text`, `at`, `everyMinutes`,
`once`, `nextFireAt`, `lastFiredAt`, `firedCount`, `skippedCount` when it
skipped any, and `heldForApproval` with `heldSince` while it is held.

<a id="unschedule"></a>

#### `unschedule`

Ends one schedule of the conversation: one that fires into it or that it set.

| Parameter | Type | |
|---|---|---|
| `schedule_id` | id, required | the id `schedule` or `list_schedules` returned |

<a id="schedule-lifetime"></a>

#### When a schedule ends

A schedule ends after firing when `once`, on `unschedule` or **Cancel** in the
header's **⏰** list, and when the session it fires into or the conversation
that set it is archived or deleted. A [compaction](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) moves both kinds to the new
conversation instead. A conversation holds at most 20 active schedules that
fire into it, and may set at most 20 for other sessions; past that,
`REMOTE_RELAY_SCHEDULE_LIMIT`.

<a id="asks"></a>

### Questions that don't block <kbd>Added in 0.9.16</kbd>

An agent can ask you a question and go on working: the question shows as a
card in its session and in your Inbox, and the agent learns the answer later.
[Questions and the Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) explains it from your side.

<a id="ask"></a>

#### `ask`

| Parameter | Type | Default | |
|---|---|---|---|
| `question` | text, up to 500 characters | required | the question; background goes in `detail` |
| `options` | up to 8 labels, each up to 120 characters | | answers shown as buttons; you can always type one of your own |
| `recommendation` | text, up to 300 characters | | the answer the agent recommends: one of the options, or free text |
| `detail` | text, up to 2000 characters | | background, shown folded, as plain text |
| `urgency` | `normal` \| `now` | `normal` | `now` also sends you a push notification |
| `session` | session id | the agent's own conversation | a session to ask on behalf of, on the named relay |
| `stub` | true \| false | false | <kbd>Added in 0.9.40</kbd> also files the agent's own ask as a [plan stub](#ask-stub) of `project` |
| `project` | project key or id | | <kbd>Added in 0.9.40</kbd> with `stub`: a project on this relay |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` returns at once with `question_id` and `status: "pending"`. The agent
should go on with what does not depend on the answer and not ask the same
thing again while it is pending.

**The answer.** When you answer or dismiss the question, the agent gets the
relay event `question_answered`, with `question_id`, your `answer`, the
`choice` you picked, `dismissed` when you dismissed it, and `via`, the relay
you answered on: the one the ask is kept on, or a paired relay whose Inbox you
used. It needs no subscription. The event is urgent: no digest or quiet hours
hold it back. It is automated and approves nothing else, and it does not
count as a message from you for the [loop guard](#approvals): answering an ask
does not reset the count of prompts agents may send each other.

**Who answers.** Only you, in the session or in this relay's Inbox.
<kbd>Added in 0.9.27</kbd> An ask on a paired relay is answered on that relay; the Inbox here
shows it with **Open there**. <kbd>Added in 0.9.44</kbd> When that relay lets this one answer
it, it is answered in the Inbox here too; see
[A paired relay's cards](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#paired-answers).
`answer_question` refuses an ask.

**Gating.**

- An ask about the agent's own conversation, `list_questions` and `withdraw`
  need no setting and no mention.
- With `session`, the agent asks on behalf of another session: on this relay
  with **Agents may start and use sessions on this relay**, on a paired relay
  with **Agents may** at least **Read and prompt** and the relay unlocked. Such
  an ask is a write: in the *ask* and *plan* modes you approve it on a card,
  and it keeps to the hop limit ([Across relays](#across-relays)). The loop
  guard does not count it. The card shows in that session, and both it and the
  asking conversation get the answer.
- An ask about a session on a paired relay is kept on that relay; this relay
  checks every 5 seconds for its answer while it is open (every 30 seconds
  while that relay does not answer). A relay that runs an older OAR answers
  `REMOTE_RELAY_UNSUPPORTED`.

At most 20 asks may be pending per conversation that asks, and 20 per session
they are about; past that, `REMOTE_RELAY_QUESTION_LIMIT`. Asks do not expire.

<a id="ask-stub"></a>

#### As a plan stub <kbd>Added in 0.9.40</kbd>

With `stub: true` and `project`, a project on this relay, and the right to plan
milestones and slices, the agent's own ask is also filed as a planned slice of
the project's first parked milestone: keyed `ps-NNNN`, the relay's next stub
number, with the question as its title and the detail as its notes. The
answer names it under `stub` (`key`, `number`, `sliceId`). Your answer or
dismissal is written into the slice, and `read_project` shows it in the
slice's `stub`. <kbd>Added in 0.9.41</kbd> While the stub's project is archived or
moving, the user's answer is refused and the card stays pending:
`POST /api/relay-question/:id/answer` (and `POST
/api/relay-asks/remote/answer`, a paired relay's Inbox) answer 409 with the
project's code, `PROJECT_ARCHIVED` (unarchive the project to answer, or
dismiss the card) or `PROJECT_MOVING` (try again shortly). A dismissal always
goes through; on such a project the slice then keeps no note of it. A project
without a parked milestone refuses it, and nothing is asked. See
[Plan stubs](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#stubs).

<a id="list-questions"></a>

#### `list_questions`

Lists the conversation's asks: the pending ones, and those answered or
dismissed or withdrawn in the last day, with their status and answer. With `session`, the
asks about another session. On a paired relay it lists the asks this
conversation asked there; `read_session` there lists every pending question
of a session.

| Parameter | Type | Default | |
|---|---|---|---|
| `session` | session id | this conversation | another session whose asks to list |

<a id="withdraw"></a>

#### `withdraw`

Takes back an ask that is still pending. Only the conversation that asked may
withdraw it.

| Parameter | Type | |
|---|---|---|
| `question_id` | id, required | the id `ask` returned |

An ask also ends when its session is deleted (nobody is told), and when the
pairing with the relay it is kept on is removed. <kbd>Added in 0.9.44</kbd> Archiving its
session keeps it; before 0.9.44 an archive ended it too. A [compaction](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) moves
its asks to the new conversation.

<a id="projects"></a>

### Projects <kbd>Added in 0.9.35</kbd>

The [projects](https://github.com/oar-sh/oar/wiki/Projects) of this relay and of paired
relays are read and updated with five actions, and <kbd>Added in 0.9.36</kbd> an agent
can propose a standing rule with a sixth. The relay that keeps a project
reads it, decides and writes. They need no setting and show no approval card,
also in ask or plan mode; what needs your say asks for an
[agent right](https://github.com/oar-sh/oar/wiki/Projects#rights) instead, and without it
nothing is written (`AGENT_RIGHT_REQUIRED`).

| Action | What it does |
|---|---|
| `list_projects` | lists the projects; with `relay` `"all"`, this relay's, those of every paired relay open to the session, and the session's own project |
| `read_project` | shows a project's milestones and slices, links, recent history and the verifications waiting on you; <kbd>Added in 0.9.36</kbd> also its standing rules, its warnings, and the usage of its turns in all, per milestone, per slice and for this week and the last; <kbd>Added in 0.9.40</kbd> with `view: "compact"`, only the outline |
| `next_slice` | names the first ready slice whose dependencies are verified |
| `update_slice` | moves a slice through planned, ready, in progress, implemented, verified or dropped, changes its notes, or adds a link; <kbd>Added in 0.9.40</kbd> adds a paragraph to its notes, marks it merged |
| `update_project` | creates a project, changes its name or goal, adds and orders milestones and slices, closes a milestone; <kbd>Added in 0.9.36</kbd> parks and unparks milestones; <kbd>Added in 0.9.37</kbd> moves slices to another milestone; <kbd>Added in 0.9.38</kbd> proposes the project's repository; <kbd>Added in 0.9.40</kbd> renames milestones |
| `propose_rule` | <kbd>Added in 0.9.36</kbd> puts a standing rule before you as a **Rule · waits on you** card in the Inbox; nothing changes until you answer |

<kbd>Added in 0.9.46</kbd> `read_project` with `slice` (its key or id) answers
`view: "slice"`: the project's head, the slice's milestone and that one slice
in full (its version, state, notes, links, `dependencies` with their key and
state, claimer and warnings), and no other slice, history or usage. Agents
read it before `update_slice`. An unknown slice is 404
`PROJECT_SLICE_NOT_FOUND`; `slice` does not go with `view`, `states` or
`milestone`. The compact view shows each slice's version too.

When `relay` is left out, the actions go to the relay of the session's own
project, else to this relay. `create_session` and `update_session` take
`project` and `slice` to set the project and slice a session works on; the
target relay checks them before anything is created or changed. A paused
project holds `create_session` until you answer a card on the agent's turn
(`PROJECT_PAUSED` when you deny it). While a project moves, writes answer 503
`PROJECT_MOVING`, and <kbd>Added in 0.9.44</kbd> nothing waits; before 0.9.44 a slice
update that needed none of your leave waited. On a slice you verify yourself,
a second "verified" while your card waits answers `PROJECT_AWAITING_OWNER`. A
paired relay without projects answers `REMOTE_RELAY_UNSUPPORTED`.

<kbd>Added in 0.9.44</kbd> **One home per project.** A project lives on one relay, and a
write from another relay goes there or nowhere. When the paired relay that
keeps the project does not answer, the call fails at once with 503
`PROJECT_HOME_OFFLINE`, naming the relay and when it was last seen
(`details.lastSeenAt`); the body keeps `relayCode: "REMOTE_RELAY_OFFLINE"`,
the code such an answer had before. Nothing is sent, changed or kept on this
relay, and reads fail the same way: no copy is served as current. A write that
was sent and got no answer may already be applied there: it answers the same
with `details.outcome: "unknown"` and its `writeId`. The agent reads the
project before it writes again; a retry with the same write id is answered as
a duplicate there. Before 0.9.44 some writes to a relay that was away answered
`"status": "queued"` and waited on this relay; a script that relied on that
gets `PROJECT_HOME_OFFLINE` now and tries again once that relay answers.

Updates an older OAR queued on this relay are still delivered, once each and
in order. `read_project` from this relay lists them under `pendingWrites` and
marks their slice `updatePending`, and a new write to that project is refused
until they are out. A queued update whose version no longer matches is
refused there, never applied. One refused there, or still waiting after 14
days, is told once to the session that made it, if it is still open, as a
`project_outbox` relay event naming ids, keys, states and codes.

<kbd>Added in 0.9.44</kbd> **Writing with the version read.** `update_slice` and the steps
of `update_project` take an optional `version`: the one the agent read, passed
with a state change, a notes replace, a move or a rename. When the slice,
milestone or project changed since, nothing is written, and 409
`PROJECT_CONFLICT` says who changed it and when, with the current slice for a
slice write. A home
relay on an older OAR cannot check it, so a write with a `version` to it is
refused here with 409 `PROJECT_HOME_OUTDATED` and nothing is sent: leave the
version out or update that relay.

<kbd>Added in 0.9.46</kbd> For a slice write, `PROJECT_CONFLICT` carries the current slice
in `details.slice`, and the answer says to retry with its version if the
change still holds.

<kbd>Added in 0.9.44</kbd> **Claims.** A claim of a slice in progress under another
session is refused with 409 `PROJECT_CLAIMED`, naming the holder. When a
session is archived or deleted, its claims end: on this relay at once, and on
a paired relay as soon as that relay answers, however long that takes. Claims
on a project that is moving, done or archived stay, and on a paired relay only
claims made from 0.9.44 on end. A claim release for a relay on 0.9.43 or older waits until it runs 0.9.44. You
can release a claim yourself with
[**Release claim…**](https://github.com/oar-sh/oar/wiki/Projects#release-claim).

<kbd>Added in 0.9.44</kbd> **Owner only.** An agent of a paired relay never closes a
milestone or changes the project's name or goal on the relay that keeps it,
whatever rights its relay granted. Such a call is refused with 403
`PROJECT_OWNER_ONLY` on the calling relay, before any card is shown or
anything is sent, and by the project's relay too; nothing is changed. It may
still propose a repository, create a project with the right to create, and
park, unpark and move a slice into a parked milestone with the right to
close, park and unpark. The agents on the project's own relay keep both steps
with their rights.

<kbd>Added in 0.9.40</kbd> For a session on a paired relay, `project_relay: "this"` links
it to a project kept on this relay: this relay checks the project and slice,
and the paired relay takes the link only from the project's own relay. It
works for a session the calling conversation started there; that relay's own
sessions are linked from that relay. Without it, the paired relay looks for a
project of its own, and when this relay keeps one by that name the refusal
says to pass `project_relay: "this"`. A pending commit check from a folder
that is not a checkout names the cause (`no_checkout`, `not_a_repo`): point
the session at a checkout with `update_session` `cwd` from its own relay,
fetch there and send the verify again.

<kbd>Added in 0.9.36</kbd> `list_projects` gives each project's number of warnings, and
`read_project` lists them, each with its kind: `stale_in_progress`,
`stale_implemented`, `commit_check`, `commit_drift`, `unverified_dependency`
and `working_while_paused`; <kbd>Added in 0.9.38</kbd> also `commit_pending` (a verified
slice whose commit check is still pending 2 hours after the verify),
`reopened` (you reopened the verified slice and it is not verified or dropped
since; shown, not told) and `verified_before_dependency` (a verified slice
with a dependency, in any milestone, that is not verified, a dropped one
included). An agent keeps its slice from going stale by
carrying it: its session is set to that project and slice with
`create_session` or `update_session`. A milestone is parked with
`update_project` and `milestones: {park: ["m3"]}` and opened again with
`{unpark: ["m3"]}`; `close_milestone` refuses it while it is parked
(`PROJECT_MILESTONE_PARKED`). An `update_project` that names `rules` leaves
them as they are. `propose_rule` takes `project` and `text`, one rule of at
most 1,000 characters; at most 10 proposals wait per project and 3 per
session, else it answers `PROJECT_PROPOSALS_FULL`. See
[Projects](https://github.com/oar-sh/oar/wiki/Projects#warnings).

<kbd>Added in 0.9.37</kbd> A slice moves to another milestone of its project with
`update_project` and `"slices": {"move": [{"slice", "milestone", "after"}]}`.
It needs the right to plan milestones and slices, and from an open milestone
into a parked one the right to close, park and unpark milestones as well. The
slice keeps its id, state, history, links, checks, usage and dependencies. A
closed milestone on either side refuses the move with
`PROJECT_MILESTONE_CLOSED` and `details.side` `from` or `to`; within a
milestone, `after` only changes the order. After a move in the same call,
`order` lists that milestone's slices as they are after the move. A home
relay on an older OAR does not know the move: the call answers "the home
relay is older: slices.move was not applied", with the other parts it made in
`details.done`. A Verify card waiting on you stays when its slice moves; a
change of the slice's state, dropping it too, withdraws it. See
[Moving a slice](https://github.com/oar-sh/oar/wiki/Projects#move-slice).

<kbd>Added in 0.9.46</kbd> A milestone or slice added without `after` goes to the end
of its list, or to the top when the owner of the relay that keeps the
project set **Settings → General → Projects** to Top (milestones and slices
apart). Several adds of one call without `after` stay one block in their
given order. An `after` always wins, a slice moved without `after` still
goes last, and an import keeps the order it read. With Top a new open
milestone becomes the current one, so a plan that must keep M1 before M2
names `after`.

<kbd>Added in 0.9.38</kbd> **Proposing the repository.** `update_project` with `repo` and
`branch` together files a repository proposal: a full URL or
`user@host:path` (not `owner/repo`), and the branch. A URL loses its user
name, password, query and fragment; a `user@host:path` keeps its user and
loses only a password. A line with an invisible or bidi control character,
or a branch with a space, is refused. It needs no agent right, and on a
paired relay the *Full* permission like any `update_project`. The proposal is
stored but not active until you confirm it; the answer carries `repoProposal`
with its `status`: `pending`, `unchanged` (that line waits already) or
`current` (it is the project's line already). A create without `repo`
answers `repoHint` with the warning "no repository proposed" and, when the
session has a git checkout on its relay, that checkout's origin and current
branch as a suggestion. A home relay on an older OAR answers "the home relay
is older: the repository proposal was not applied", with what it made there
in `details.done`. See
[Proposing the repository](https://github.com/oar-sh/oar/wiki/Projects#repo-proposal).

<kbd>Added in 0.9.38</kbd> **Checking a pending commit now.** After a fetch in a checkout
of the repository, an agent sends `verified` again on the slice, with its
verified `commit` or none. Its relay runs the check in that session's
checkout, and the relay that keeps the project stores it only when it answers
ok. Any other result, another commit, a session that implemented the slice or
is of its line, or a verify newer than the one the check began on answers
unchanged with a note on why, never a refusal. Every `verified` in a project
with a repository answers the check it ran as `commitCheck`. A `verified` on
a slice whose dependencies are not all verified is taken, and its answer
carries a `note` naming them. A commit must be its full id: a short hash is
refused, naming `git rev-parse <hex>`, and so is a full-length id ending in 12
or more zeros.

<kbd>Added in 0.9.38</kbd> When you reopen a verified slice, the session that implemented
it and the one that verified it (or asked you to) get a `project_reopened`
relay event with the slice, its new state and version, and your note; a
session on a paired relay is told through the pairing, an archived or deleted
one not at all. An agent's own state changes tell nobody.

<kbd>Added in 0.9.40</kbd> **A big project read briefly.** `read_project` with `view:
"compact"` answers per milestone its key, title, state and the count of its
slices by state, and per slice its key, title, state, the session that claimed
it (while it is in progress or implemented) and the kinds of its warnings,
with the project's warnings counted by kind. No notes, links, history or
usage. `states: ["ready", "in_progress"]` lists only the slices in those
states, while the counts count them all, and `milestone` narrows it to one
milestone. A full answer longer than 100,000 characters carries `sizeNote` at
its top, naming the compact view and the read of one milestone, and stays
whole. A paired relay on an older OAR answers in full, and this relay makes
the compact answer of it.

<kbd>Added in 0.9.40</kbd> **Adding to a slice's notes.** `update_slice` with
`append_note: "Checked the migration on a copy."` adds the text at the end of
the notes as a paragraph of its own, dated and signed with the session that
wrote it. It needs no agent right, and two agents' appends both land; `notes`
still replaces the whole text, and the two do not go together in one call. An
append that would take the notes past 20,000 characters is refused with 400
`PROJECT_TOO_LONG` and the room left in `details.remaining`. A home relay on
an older OAR answers "the home relay is older: append_note was not applied".

<kbd>Added in 0.9.40</kbd> **Marking a slice merged.** `update_slice` with `merged:
{commit}`, on an implemented or verified slice, with the right to plan and not
together with `state`, marks the slice merged into the project's target
branch. This relay checks the commit in the session's checkout as for a
verify: ok is stored, pending is stored as pending (fetch and send it again to
check now), and missing or not on the target branch is refused with 409
`PROJECT_COMMIT_CHECK_FAILED`. A verified slice whose commit check answers ok
is marked by itself. The mark (`commit`, `branch`, `at`, `by`, `check`) stays
when the slice is reopened; `read_project` shows it as `merged`. A home relay
on an older OAR answers "the home relay
is older: the merged mark was not applied". See
[The merged mark](https://github.com/oar-sh/oar/wiki/Projects#merged).

<kbd>Added in 0.9.48</kbd> **A slice's own target branch.** `update_slice` with
`target_branch` (a branch name; `""` or `null` clears it), or `target_branch`
on an item of `update_project` `slices.add`, with the right to plan: the
commit checks of verified and merged then run against that branch instead of
the project's target, a refusal names the branch it checked, and a `state` in
the same call is checked on the new branch. `read_project` shows it as
`targetBranch` (`null`: the project's target). Changing it withdraws a
verification waiting on the owner. A home relay on an older OAR refuses the
field and nothing is sent.

<kbd>Added in 0.9.40</kbd> **Renaming a milestone.** `update_project` with
`milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths",
goal: "Gravel by spring"}]}` changes a milestone's key, title or goal (by key
or id; `goal: ""` clears it), with the right to plan. It runs after the
call's `add`, so later parts of the same call name the milestone by its new
key. A closed milestone keeps its key (409 `PROJECT_MILESTONE_CLOSED`) and
takes a new title and goal; a key another milestone has is 409
`PROJECT_KEY_TAKEN`. The history keeps the values before and after. A home
relay on an older OAR answers 409 "the home relay is older: milestones.update
was not applied", with what it made in `details.done`.

<kbd>Added in 0.9.40</kbd> **Correcting an implemented commit.** `implemented` again on
an implemented slice with another `commit` or `branch` updates its evidence.
The session that implemented it needs nothing more. When that session is gone
(archived, say), another session corrects it with
`update_slice {state: "implemented", commit, branch, note}` and the right to
plan: the implemented record keeps the implementer and names who corrected
it, the history keeps the commit and branch before and after, and the answer's
state step says `corrected: true`. The corrector may not verify the slice,
like its implementer; another session or you do. A verification already
waiting on you stays (`verificationKept`). A verified slice is not changed
this way: you reopen it first.

<kbd>Added in 0.9.36</kbd> An import session writes to its own draft only, with no card.
Of `relay_tool` it gets `list_relays`, `list_projects`, `read_project`,
`next_slice`, `update_project` and `update_slice` on this relay; anything else
answers `PROJECT_IMPORT_ONLY`. It hands the draft over with `update_project`
and `propose: true`; before that, **Confirm** is refused. <kbd>Added in 0.9.38</kbd> Its
draft takes no repository proposal: its `repo` and `branch` come back under
`ignored`. See
[Importing a project](https://github.com/oar-sh/oar/wiki/Projects#import).

`subscribe` with `events` `["project_changed"]` and `project` wakes the agent
when that project changes, <kbd>Added in 0.9.36</kbd> and once for each new warning,
<kbd>Added in 0.9.37</kbd> and when a slice moves to another milestone, naming the
milestone it left and the one it went to (a watcher on an older OAR reads the
move as a warning on the slice); see [Watching a project](https://github.com/oar-sh/oar/wiki/Projects#watching).

<a id="pipelines"></a>

### Pipelines <kbd>Added in 0.9.45</kbd>

These actions work with the [pipelines](https://github.com/oar-sh/oar/wiki/Pipelines) of this relay or
of a paired one, the pipeline's home; `relay` may be left out for `"this"`.

| Action | Arguments | What it does |
|---|---|---|
| `list_pipelines` | | The pipelines: key, title, state, problems, and the `use` line, one sentence by the pipeline's author on when to run it and which inputs to give (a paired relay on an older OAR has no pipelines and refuses the call with 409 `REMOTE_RELAY_UNSUPPORTED`) |
| `read_pipeline` | `pipeline`, `view?`, `rev?`, `before?`, `script?` | The version, the problems, the session's grant, the revisions (`before` pages back) and the switches with their values; the text, the model and the property table unless `view` is `compact`. `rev` reads one revision with its diff. `calls` and `calledBy` list the pipelines it calls and those that call it. <kbd>Added in 0.9.46</kbd> `scripts` lists the pipeline's own scripts; with `script`, one of them (see [A pipeline's own scripts](#pipeline-scripts)) |
| `update_pipeline` | `pipeline` or `create`, `version`, `text?`, `state?`, `delete?`, `revert?`, `note?`, `script?`, `name?` | `text` is the whole file; `state` is `draft` or `active`; `create: true` with `text` (or `pipeline` as the key of an empty draft) makes a new one. A pipeline changed since the `version` the agent read is refused with `PIPELINE_CONFLICT`, naming who changed it, and nothing is written. <kbd>Added in 0.9.46</kbd> With `script`, it writes one of the pipeline's own scripts instead (see [A pipeline's own scripts](#pipeline-scripts)) |
| `run_pipeline` | `pipeline`, `inputs?`, `dedupe_key?`, `wait_seconds?` | Starts a run of an active pipeline and answers its id. A run with the same `dedupe_key` that is still kept is not started again. With `run.autostart: false` the run waits queued for your start |
| `read_run` | `run`, `view?`, or `pipeline`, `before?`, `limit?` | With `run`: the run, its steps and their outputs (a script step also the last lines of its log, or the relay that runs it), and its call tree (`parent`, `root`, `children`); `compact` folds fan-out items into counts. With `pipeline`: a page of its runs, 20 by default |
| `control_run` | `run`, `control`, `step?`, `segment?`, `item?` | `pause`, `resume`, `cancel` (ends as cancelled), `stop` (ends as failed), `retry_step` (a fresh try of the failed step), `send_back` (to `segment`), `cancel_step` (ends a running step as a failed attempt), `retry_item` and `drop_item` (a fan-out item, such as `split#3`) |
| `control_run` | `pipeline`, `controls` | Sets the pipeline's switches, `{"window": "on"}`, all or none. Its runs read them when a step starts |
| `step_result` | `run`, `step`, `outputs`, `status?`, `note?` | Hands in the result of a step this session was given: `ok` (the default) with `outputs` keyed by the step's output ports, or `failed` with a `note`. Outputs that do not fit are refused with the problems, and the agent may fix them in the same turn |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**Grants.** Reading needs nothing. Creating a pipeline needs the agent right
**Create pipelines**; the session that created one may edit, run and control it for the rest of its session. Every other write, `run_pipeline` and `control_run` need the
session's grant for that pipeline, your **Allow** on a card, once or for the
session: a *run grant* covers `run_pipeline` and `control_run`, an *edit
grant* every write as well. Without one the call shows the card and comes back
with `PIPELINE_GRANT_REQUIRED` when you do not allow it. A save of a pipeline
that calls others needs a run grant for each of them; a save that calls a key
with no pipeline on the relay is refused with `PIPELINE_UNUSABLE`, a draft's
too, and on a paired relay a save that adds a call is refused. See
[The run grant](https://github.com/oar-sh/oar/wiki/Pipelines#grant). Linking a pipeline to a project
(adding or changing `project:` in its header) needs the agent right to plan
slices as well; see [Mirroring runs into a project](https://github.com/oar-sh/oar/wiki/Pipelines#project).
On a paired relay the **Agents may**
level comes first: *Read only* for the reads, *Read and prompt* to run and
control, *Full* to edit. <kbd>Added in 0.9.46</kbd> A pipeline whose owner turned on
[**Agents may run and control**](https://github.com/oar-sh/oar/wiki/Pipelines#agents-may-run) runs and
is controlled without a grant, by agents of this relay and of paired relays
with *Read and prompt* or *Full*; `list_pipelines` and `read_pipeline` show
it as `agentsMayRun`.

<a id="pipeline-scripts"></a>

#### A pipeline's own scripts <kbd>Added in 0.9.46</kbd>

`script` (a script's name or id) on `read_pipeline` and `update_pipeline`
works with one of the [pipeline's own scripts](https://github.com/oar-sh/oar/wiki/Pipelines#scripts):

- `read_pipeline` lists them under `scripts`, each with its id, name,
  version, size, lines, `usedBy` (the segments that name it) and
  `deletedAt` when it was deleted. `read_pipeline {pipeline, script}`
  answers the script with its code and a page of its revisions (`before` for
  older ones; `compact` leaves the code out); with `rev`, that revision's
  code and its diff from the one before.
- `update_pipeline {pipeline, script, version, ...}` writes that script
  only, never the pipeline's text. `version` is the script's, and the call
  does one of: `text` (the whole new code), `name` (a new name; the segments
  that name it are renamed with it, in one pipeline revision), `revert` (a
  revision of the script) or `delete: true`. `create: true` with `script` as
  the new name and `text` as its code makes a script. `note` is kept with
  the revision.
- The pipeline's edit grant covers its scripts; the card names the script
  the call changes. A bad or taken name, or a script that changed since or
  was deleted, is refused before any card.
- An agent cannot restore a deleted script (you do, in the
  [Scripts tab](https://github.com/oar-sh/oar/wiki/Pipelines#scripts-tab)) and cannot empty one's code:
  an empty `text` counts as none.
- On a paired relay `script` needs OAR 0.9.46 or later there; an older one
  (or one whose version is unknown) is refused with 409
  `REMOTE_RELAY_UNSUPPORTED` before anything is sent.
- Refusals: `script_name` (400), `script_name_taken` (409), `script_code`
  (400, not text), `script_too_large` (400, over 256 KB), `script_limit`
  (409, 50 scripts), `script_in_use` (409, a delete while segments name it;
  the answer lists them), `script_not_found` (404), `script_deleted` (410),
  `script_revision_not_found` (404) and `PIPELINE_CONFLICT` (409).

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### Waiting for a run

`wait_seconds` on `run_pipeline` (default 0: it answers at once) waits for
the run after it started, and after any grant card, at most that long and no
longer than the relay's **Longest wait per tool call**, as for
[`send`](#waiting). The answer then adds `status` and `run` (its id, number
and state):

| `status` | When | Also |
|---|---|---|
| `ok`, `failed`, `cancelled`, `skipped` | the run ended within the wait; a run skipped at its start answers at once | `outputs` as `read_run` gives them (a file output is its reference; over 64 KB `null` with `outputsOmitted`, to read with `read_run`), `error` for a failed run, `skipped` with its code and reason |
| `held` | at once, when the run waits on you | `cards`, each `{id, text, options}`; a fan-out can hold several. Only you answer them |
| `paused` | at once, when the run is paused without a card | `reason` |
| `queued`, `running` | the wait ran out (or the run waits for a manual start) | read it later with `read_run`, or watch it with `pipeline_changed` |

On a paired relay every request stays short: the run starts there with a wait
of at most 10 s, then this relay reads it with `read_run`, pausing 2 s at
first and doubling up to 10 s, until it ends, holds or the wait is over. A
read that fails is tried again at the next pause. The end of the wait answers
the run as last seen, never an error; when that relay did not answer the last
read, the answer also has `unreachable: true` and a `note` naming the run. A
paired relay on an older OAR has no pipelines: the call is refused with 409
`REMOTE_RELAY_UNSUPPORTED`. A
wait cut to the relay's longest wait says so in `note`.

<a id="pipeline-events"></a>

#### Watching a pipeline

`subscribe` with `events: ["pipeline_changed", "pipeline_step_changed"]` and
`pipeline` (this relay only, no `sessions`) wakes the agent when a run of
that pipeline or one of its steps changes ([Events](#events)). The events
carry ids, states and who acted, never prompts or results. Deleting the
pipeline ends the subscription.

<a id="browser"></a>

### Your own Chrome <kbd>Added in 0.9.39</kbd>

`browser` works in the tabs you share from your own Chrome, which the OAR
browser extension links to a relay: `"this"`, or a paired relay. How you link
a browser, the setting and the card are on
[Browser link](https://github.com/oar-sh/oar/wiki/Browser-link).

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| Parameter | Type | |
|---|---|---|
| `relay` | `"this"` (or this relay's name), or a paired relay | where the browser is linked |
| `op` | required | `status`, `tabs` and `open` need no tab; `dom`, `styles`, `layout`, `scroll`, `screenshot`, `console` and `network` need a tab shared in look or debug mode; `eval`, `cdp`, `emulate`, `navigate` and `reload` one shared in debug mode. See [Tabs and modes](https://github.com/oar-sh/oar/wiki/Browser-link#modes) |
| `tab` | number | a `tabId` from `tabs` |
| `args` | object | goes to the extension as it is; the extension's own documentation lists what each op takes |
| `timeout_ms` | 1000 to 300000, default 60000 | how long the op may take |
| `browser_link` | `bl_…` | which linked browser, when several are connected. Without it the relay takes the browser that shares `tab`, else the only connected one |

The answer is `{ ok: true, result }` or `{ ok: false, code, error }`. A
`screenshot` comes back as `image: { path, width, height, mime, bytes }`: a
file on the relay the agent runs on, kept 14 days, which a Markdown image of
that path shows.

- **Allowed by you.** It needs **Agents may use linked browsers** on the relay
  that holds the browser (else `REMOTE_RELAY_BROWSER_DISABLED`), and the first
  call of a conversation shows you a card: **Allow once**, **Allow for this
  session** or **No** (`REMOTE_RELAY_BROWSER_DECLINED`), in every relay mode.
- **Timeouts.** The extension reads its own limit from `args.timeout_ms` (the
  agent's own when it set a number there, kept within 1000 to 300000, else
  `timeout_ms`) and gives up 10 s after it. The relay waits 15 s longer than
  the longer of the two, and a paired relay's caller 20 s longer; `open`
  waits at least 135 s (140 s across relays). An agent's stop or a turn that
  ends cancels the call, and the answer is `CANCELLED`.
- **A paired relay's browsers** need that relay unlocked here with the
  permission *Full*, and its owner must have ticked **may use my linked
  browsers** on this relay's row there (else `REMOTE_RELAY_FORBIDDEN`). A
  relay on an older OAR answers `REMOTE_RELAY_UNSUPPORTED`.
- **Counts.** `list_relays` shows this relay's browsers as `browser:
  { linked, connected, tabs }`, counts only, and `relay_info` the same. Each
  call counts toward the 60 calls a minute.
- **Tab events.** `subscribe` with `events: ["browser_tab_shared",
  "browser_tab_unshared"]`, no `sessions` needed, wakes the agent when you
  share a tab or stop sharing one ([Events](#events)). On a paired relay they
  need that relay's leave to use its browsers. <kbd>Added in 0.9.41</kbd> They follow
  **Agents may use linked browsers**, as `browser` does: while it is off, a
  `subscribe` that names either is refused with 403
  `REMOTE_RELAY_BROWSER_DISABLED` before any card, and nothing is stored.
  Switching the setting off stops new tab events and drops the ones the relay
  still holds (batching, digest, quiet hours, or waiting for a paired relay's
  fetch), so none comes when it is on again; the subscription stays. One
  already written into an event message waiting in the agent's queue can
  still arrive. On a paired relay they need that relay's setting on too
  (without its browser access, `REMOTE_RELAY_FORBIDDEN`), checked at each
  event and before each fetch; an event this relay has already fetched may
  still be delivered. See [Browser link](https://github.com/oar-sh/oar/wiki/Browser-link#events).

<a id="limits"></a>

## Limits

| Limit | Value |
|---|---|
| Calls per conversation | 60 a minute |
| Write actions per conversation | 10 a minute |
| Sessions at work that one conversation's agent started on this relay | 4 |
| Wait per call | 120 s by default; up to the relay's **Longest wait per tool call** (10 min by default, 2–60 min) |
| Prompt length (`text`) | 100,000 characters |
| Pictures per `send` or `create_session` (`images`) | <kbd>Added in 0.9.25</kbd> 4, each a PNG, JPEG or WebP file of at most 20 MB |
| Agent-to-agent prompts without a message from you | 30, then you are asked; <kbd>Added in 0.9.28</kbd> 10 to 500 in steps of 10, or 0 to never ask, with the **Loop guard** setting |
| Relays a prompt may cross | 2, unless you unlocked the next relay yourself |
| `list_sessions` page | 20 by default, 100 at most |
| `read_session` messages | 10 by default, 50 at most |
| `read_session` text | 12,000 characters by default, 50,000 at most |
| `read_task_output` | 200 lines by default, 500 at most, and 32 KB of text |
| Subscriptions per conversation | 20 |
| Sessions per subscription | 50, or `all` |
| Events kept by a paired relay while the link is down | 500 per subscription, for 7 days |
| `browser` wait (`timeout_ms`) | <kbd>Added in 0.9.39</kbd> 60,000 ms by default, 1,000 to 300,000 |
| `browser` screenshots kept | <kbd>Added in 0.9.39</kbd> 14 days, 1 GB in all |

<a id="errors"></a>

## Errors

A refused call comes back with a `code` the agent can act on.

| Code | Meaning |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | a parameter is missing or wrong; `error` says which |
| `REMOTE_RELAY_UNKNOWN` | no relay by that name, or the name fits more than one |
| `REMOTE_RELAY_LOCKED` | the paired relay is not unlocked in this conversation: mention it |
| `REMOTE_RELAY_LOCAL_DISABLED` | agent sessions are switched off on this relay |
| `REMOTE_RELAY_FORBIDDEN` | the relay's **Agents may** level does not allow this action |
| `REMOTE_INBOUND_DISABLED` | the other relay does not accept prompts from other relays' agents |
| `AGENT_RIGHT_REQUIRED` | <kbd>Added in 0.9.34</kbd> 403: an [agent right](https://github.com/oar-sh/oar/wiki/Projects#rights) was needed and you did not give it: `create_session` or `update_session` named a session group that is not there ([Making a group](#create-group-new)), or <kbd>Added in 0.9.35</kbd> `update_project` or `update_slice` needed the right to create projects, plan milestones and slices, or close milestones. Nothing was created or changed |
| `REMOTE_RELAY_APPROVAL_DENIED` | you chose **Deny** on the approval card |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | an approval was needed, but the calling session had no turn running to ask it in |
| `REMOTE_RELAY_NESTED_SESSION` | a session that an agent created tried to create a session, <kbd>Added in 0.9.16</kbd> and you have not allowed it for that session |
| `REMOTE_RELAY_PERMISSION` | <kbd>Added in 0.9.16</kbd> `update_session` on a session the conversation did not start, and you chose **Deny** ([`update_session`](#update-session)) |
| `REMOTE_RELAY_SESSION_LIMIT` | 4 sessions this conversation's agent started are already at work |
| `REMOTE_RELAY_OWN_SESSION` | the agent aimed the action at its own conversation |
| `REMOTE_RELAY_HOP_LIMIT` | the prompt has crossed two relays and the next one is not unlocked by you |
| `REMOTE_RELAY_RATE_LIMITED` | too many calls; the result says when to try again |
| `REMOTE_RELAY_BUSY` | `send` with `if_busy: "fail"` and the session is busy |
| `plan_only` | <kbd>Added in 0.9.20</kbd> `send` or `update_session` named another mode for a [plan-only](#plan-only) session. Nothing was sent or changed |
| `REMOTE_RELAY_NOT_FOUND` | no such session, message or question |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | the provider is not enabled on the target relay; <kbd>Added in 0.9.18</kbd> also a [billing switch](#send-billing) the target refuses because Claude API or Claude is not set up there or the [monthly cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap) is reached, with the relay's own code in `remoteCode` |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>Added in 0.9.16</kbd> `create_session` named a session group the target relay does not have, or a name that fits more than one; `groups` lists the groups there ([Putting it into a group](#create-group)) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>Added in 0.9.13</kbd> the target relay does not list that model for the provider; `suggestions` and `models` say what it offers ([Which models are accepted](#models)) |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>Added in 0.9.16</kbd> 20 asks are already pending for this conversation, or for that session ([Questions that don't block](#asks)) |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>Added in 0.9.16</kbd> the session already has 20 schedules firing into it, or the conversation has set 20 ([Schedules](#schedule-lifetime)) |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | the conversation already holds as many subscriptions as it may |
| `REMOTE_RELAY_OFFLINE` | the other relay does not answer |
| `REMOTE_RELAY_UNAUTHORIZED` | the other relay refused the stored token |
| `REMOTE_RELAY_UNSUPPORTED` | the other relay runs an older OAR that lacks this action |
| `REMOTE_RELAY_HTTP_<status>` | the other relay answered with this HTTP status |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>Added in 0.9.39</kbd> no linked browser is connected (or the named one is not) ([`browser`](#browser)) |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>Added in 0.9.39</kbd> **Agents may use linked browsers** is off |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>Added in 0.9.39</kbd> you said **No** on the browser card |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>Added in 0.9.39</kbd> several browsers could take the call; `links` lists them, `browser_link` names one |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>Added in 0.9.39</kbd> the browser did not answer in time |
| `NO_TAB`, `TAB_NOT_SHARED`, `DEBUG_MODE_REQUIRED`, … | <kbd>Added in 0.9.39</kbd> the browser extension's own codes, passed on as they are |
| `PIPELINE_CONFLICT` | <kbd>Added in 0.9.45</kbd> the pipeline changed since the `version` the agent read; read it again ([Pipelines](#pipelines)) |
| `PIPELINE_GRANT_REQUIRED` | <kbd>Added in 0.9.45</kbd> the call needed a grant for that pipeline and you did not give it, or a paired relay's save added a call |
| `PIPELINE_UNUSABLE` | <kbd>Added in 0.9.45</kbd> a save calls a pipeline key this relay does not have (problem `call_missing`) |
| `RELAY_STORAGE_HOLD` | <kbd>Added in 0.9.46</kbd> 503: the relay is on [storage hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold) and accepts nothing new (`send`, `create_session`, schedules, runs, asks, subscriptions); reading works. Wait for `storage_hold` with `state: resumed` |
| `TOOL_DISABLED` | <kbd>Added in 0.9.46</kbd> 403: the calling session's `relay_tool` is switched off in its [tool selection](https://github.com/oar-sh/oar/wiki/The-context-window#tools) |
| `REMOTE_RELAY_INTERNAL` | something went wrong inside the relay |

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/agent-tools/remote-relay/">oar.sh/docs/reference/agent-tools/remote-relay/</a>. Changes made here are overwritten.</sub>
