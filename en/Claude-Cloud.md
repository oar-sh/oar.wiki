<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A Claude Cloud chat runs Claude Code in a sandbox at Anthropic instead of on
your relay host. The sandbox works on its own clone of a GitHub repository. It
sees what is pushed to GitHub and nothing on your machine, and its results come
back as branches the agent pushes. The chat is billed to the Claude account the
relay host's Claude CLI is logged in to.

In OAR it is a conversation like the others: the reply streams in, questions
arrive as [cards](https://github.com/oar-sh/oar/wiki/Question-cards), and it works from your phone.

> [!WARNING]
> **Experimental, and off by default**
>
> Claude Cloud uses the login the Claude CLI keeps on the relay host to call API
> endpoints that the Claude CLI itself uses. **These endpoints are not a
> documented public API.** Anthropic can change them without notice; cloud chats
> and the live usage figures then fail with a note until OAR is updated. If you
> are not comfortable with a program other than the CLI using its login this way,
> leave the provider off.

<a id="needs"></a>

## What it needs

- The Claude CLI on the relay host, logged in with a claude.ai account
  ([**Settings → Providers → Claude → Relogin**](https://github.com/oar-sh/oar/wiki/Claude#relogin), or run `claude` on the host).
  The same login serves Claude chats.
- GitHub connected to that Claude account:
  [claude.ai/connect-github](https://claude.ai/connect-github).
- The Claude GitHub app allowed on every repository a cloud chat should work
  on (GitHub → Settings → Applications → Claude → Configure).
- An environment on the Claude account. An account without one gets its
  default one when you open [claude.ai/code](https://claude.ai/code) once.

<a id="setup"></a>

## Switching it on

Open [**Settings → Providers → Claude Cloud**](https://github.com/oar-sh/oar/wiki/Settings#claude-cloud).

| Control | Default | What it does |
|---|---|---|
| **Enable Claude Cloud for New Chat** | off | Offers Claude Cloud in **New Chat** and turns on the live account figures in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#claude-cloud). It is refused while the host has no Claude login. |
| **Claude login** | | Jumps to the Claude tab, where the login is changed. |
| **Cloud environment** | the account's first active environment | The environment new cloud sessions run in. With none saved, the relay takes the first active one and saves it. |
| **Save Claude Cloud settings** | | Saves the environment. The switch takes effect at once. |

<kbd>Added in 0.9.43</kbd> There is no **Default model** any more: a cloud chat starts on
the model it names, from the Claude provider's models without their `[1m]`
variants. Before 0.9.43 it was `claude-sonnet-5-5` unless you chose another.

The tab also shows the account the chats are billed to, and where the relay
reads the login from and until when it is valid.

Switching the provider on is your consent to the use of the Claude login
described above:

- The relay and its cloud workers only read the access token. It is sent to
  `https://api.anthropic.com` and to no other host.
- It is held in memory only. It is not written to the database or to a log,
  not sent to the browser and not put into an error message.
- OAR never refreshes it and never uses the refresh token. The CLI keeps its
  own login fresh. When the token has run out, the relay reads the file again
  and, at most once in five minutes, has the CLI check its own login. A login
  that is still expired ends the turn with a note to log in again.
- While the switch is off, the relay asks Anthropic for nothing with this
  login: it lists no environments and reads no account usage.

Switching Claude Cloud off takes it out of **New Chat**. Cloud conversations
that already exist keep working.

<a id="start"></a>

## Starting a cloud chat

Choose **+ New Chat → Provider → Claude Cloud**. The **Working directory**
stays, but here it only fills in two fields, which you can also pick from a
list or type yourself. There is no reasoning effort to choose. The cloud
session itself is created by your first message. The dialog is described in
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#cloud).

<a id="repository"></a>

### Repository

Read from the folder's `origin` remote, or the remote of its upstream branch.
With the field focused, OAR lists the repositories the Claude GitHub app can
reach for the account. The list is read from Anthropic and kept for a minute;
**↻** next to the label reads it again. If it cannot be read, the reason is
shown under the repositories used before. Repositories used in earlier cloud
chats on this relay come first and are marked "used here"; other marks are
"private", "public", "archived" and "no access". Typing filters the list by
`owner/name`; the arrow keys and Enter pick, Escape closes it.

You can also type or paste `owner/repo` or a GitHub URL, https or ssh. Only
GitHub repositories are accepted.

<a id="branch"></a>

### Branch

The folder's current branch; a repository picked from the list brings its
default branch. With the field focused, OAR offers the repository's branches as
the relay host's git sees them (`git ls-remote`, with the host's own GitHub
login). When the host cannot read them, the field is a plain text field. Leave
it empty for the repository's default branch.

<a id="warnings"></a>

### Warnings

Under the fields OAR warns about what the cloud clone will not have:

| Warning | Meaning |
|---|---|
| `1 commit not pushed — the cloud clone will not have it.` | The folder's branch is ahead of its upstream. Shown with a count for several commits. |
| `Branch main has no upstream — push it first, the cloud clone only sees GitHub.` | The branch was never pushed. |
| `Uncommitted changes stay local.` | The folder has changes that are not committed. |
| `This folder is not a git repository — enter the repository by hand.` | The folder gave nothing to fill in. |
| `No GitHub remote in this folder — enter the repository by hand.` | Shown as `The remote of this folder is not on GitHub — cloud sessions need a GitHub repository.` when there is a remote, but not a GitHub one. |
| `Could not read git details for this folder — enter the repository by hand.` | The relay could not read the folder. |
| `The Claude GitHub app has no access to example-org/sample-repo — add it under GitHub → Settings → Applications → Claude, or pick another repository.` | The cloud would refuse the first message. |
| `No cloud environment is set — choose one in Settings → Providers → Claude Cloud.` | Choose an environment in the settings. |

The first two warnings only appear while the fields still name the folder's own
repository and branch.

If **Start chat** is refused, an error line under the fields says why: for
example `Enter a GitHub repository.`, `Not a GitHub repository. Use owner/repo
or a github.com URL.`, `Not a valid branch name.`, `Claude Cloud is not enabled
on this relay`, or `No cloud environment is set.` with the advice to pick one
in the settings.

<a id="working"></a>

## Working in a cloud chat

The reply streams in as the agent writes it, with thoughts, tool activity and
subagent bubbles. While the sandbox starts, the tool activity shows its steps
as lines starting with `Cloud:`, then `Claude Code running in the cloud` with
the model.

- **The cloud line.** Above the composer: the repository, the branch, a
  **claude.ai ↗** link to the session, one **⇡ branch** link per branch the
  agent pushed (the newest 20), and what the session has cost so far as
  Anthropic reports it. A pushed branch opens GitHub's comparison with the
  branch the chat started from (the branch itself, when the agent pushed to
  it).
- **Open on claude.ai.** **☁️ Open on claude.ai** in the chat's [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu)
  opens the session on claude.ai, once the session exists.
- **Questions.** The agent's questions (`AskUserQuestion`) arrive as question
  cards, multi-select included. A tool that asks for permission gets an
  **Allow** / **Deny** card. A card you answer on claude.ai closes in OAR.
- **Stop.** [**Stop**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stop) interrupts the cloud turn. If the cloud does not confirm
  within 30 seconds, the turn ends in OAR with a note that the agent may still
  be working there, with the link to the session.
- **Images.** JPEG, PNG, GIF or WebP, up to 5 MB each, sent [inline](https://github.com/oar-sh/oar/wiki/The-composer#attachments). Other
  attachments are refused: the sandbox cannot read the relay host's files.
- **Follow-ups.** A message goes into the same cloud session, also after it
  has been idle for a long time. A message sent during a turn waits for the
  turn to end.
- **Changing the model.** The model can be changed between turns in the
  [composer](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#mid-conversation), as in a local Claude chat. The sandbox switches before the next
  message.
- **Commit attribution.** Commits and pull requests the agent makes in the
  sandbox end with the lines the Claude tab's attribution setting says; see
  [Commit attribution](https://github.com/oar-sh/oar/wiki/Claude#attribution). The commit's
  author is still the sandbox's git identity (`Claude`).
- **Background work.** A turn stays open while the agent's background work
  (a [subagent](https://github.com/oar-sh/oar/wiki/Sub-agents), a [long command](https://github.com/oar-sh/oar/wiki/Background-tasks)) runs, so the closing reply arrives in the same
  turn.
- **Turns the session starts by itself.** When the agent's background work
  outlives the turn, or when you send a message on claude.ai, the answer
  appears in the chat as a continuation reply, with a line saying where it
  came from.
- **Archiving and deleting.** [Archiving or deleting](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive) the conversation archives
  the cloud session at Anthropic; unarchiving brings it back. Nothing is
  deleted there.

<a id="away"></a>

### When the browser or the relay is away

The agent keeps working in the cloud. A restart of the relay or of the
conversation's worker in the middle of a turn does not send your message twice:
the new worker finds the turn in the session's event log and follows it, and a
turn that finished in the meantime is answered from the log. A dropped
connection to the session is reopened where it broke off. See
[Restarts and resume](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming) for the same in
general.

<a id="usage-limit"></a>

### At the usage limit

A turn the cloud refuses at the Claude usage limit is paused like a local
Claude turn: a note with the reset time, the banner, and the work carries on by
itself after the reset. See
[When a usage limit is reached](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached). The warning
before the limit is a line in the tool activity, `Claude usage limit warning
(...)`, not a banner.

<a id="limits"></a>

## What a cloud chat does not have

Nothing from the relay host reaches the sandbox.

- **Relay tools.** No [`preview`](https://github.com/oar-sh/oar/wiki/preview), no
  [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool), and no media
  embedded by host path. See
  [By provider](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider).
- **Folders.** No working directory to change (**Change CWD** is missing from
  the `︙` menu) and no **Session** folder to [browse](https://github.com/oar-sh/oar/wiki/The-file-browser).
- **Relay modes.** No [relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes), no reasoning
  effort and no context size: the composer's [settings](https://github.com/oar-sh/oar/wiki/The-composer#settings)
  show only **Model**, and its label only the model.
- **Steering and tasks.** No [mid-turn steering](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending) and no [background task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel).
- **Attachments.** Only images.

<a id="usage"></a>

## Usage

With Claude Cloud on, **Check Usage** has a **Claude Cloud** card:

- a meter per dollar credit the account holds, with what is used, what is left
  and when it expires;
- **Cloud spend (OAR sessions)**: the cost Anthropic reports for the cloud
  sessions this relay still has, with this conversation's own cost when you
  open the modal from a cloud chat;
- the latest cloud session report: its cost, and cost and tokens by model.

These figures are Anthropic's reported cost, not a billing statement, and
sessions started elsewhere are not counted. A credit that is offered but not
yet claimed is mentioned with a link to claude.ai. Cloud turns spend the cloud
credit first; without a credit they count against the Claude limits.

<kbd>Added in 0.9.20</kbd> The card also has the [Tokens sections](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens) every tab has: this relay's cloud turns by today, this month and all time, and by model, with cache writes and cache reads apart.

The Claude card in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#claude) also reads its limits live from the account
while Claude Cloud is on. The [**🧠** button](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) shows how much of the session's
context window is used, without categories. No usage line is attached to the
replies.

<a id="from-agents"></a>

## Starting a cloud session from an agent

An agent can start a cloud chat with `create_session`, using
`provider: "claude-cloud"`, a `repo` and optionally a `branch`; see
[create_session](https://github.com/oar-sh/oar/wiki/relay_tool#create-session). It
works for an agent on a paired relay (under the rules for starting any session
from there) and for an agent on this relay once
[agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions) are switched on. The
same checks apply as in **New Chat**: the provider is on, an environment is
set, the repository is on GitHub. <kbd>Added in 0.9.43</kbd> A chat without a requested
model gets the model of the agent's own session when Claude Cloud offers it;
else nothing is created and the refusal names the models on offer. Before
0.9.43 it started with the tab's default model. An agent can also read, prompt, wait for and stop a
cloud chat you created.

<a id="environment"></a>

## Environment variables

| Name | What it does |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | A Claude login token used instead of the CLI's credentials file, by the relay and by its cloud workers. <kbd>Added in 0.9.17</kbd> Only Claude Cloud and [Claude](https://github.com/oar-sh/oar/wiki/Claude#environment) workers get it, with or without tmux; under tmux it goes through a file only the relay's user can read, which the worker's shell reads once and deletes. |
| `CLAUDE_CONFIG_DIR` | The Claude configuration directory, instead of `~/.claude`. The CLI's login (`.credentials.json`) is read from it. |
| `OAR_CLAUDE_CLOUD_BRANCH_LOOKUP` | Set to `off` on the relay host to stop the branch list in **New Chat** from asking git. The branch field is then a plain text field. |

<a id="troubleshooting"></a>

## If it does not work

If Claude Cloud is missing from **New Chat**, enable it in **Settings →
Providers → Claude Cloud**.

When a failure has a known cause, the reply is a system note that says what
happened and what to do. Then send the message again.

| What you see | Why, and what to do |
|---|---|
| The switch is refused: `Claude Cloud needs the Claude CLI login on this host. Log in on Settings → Providers → Claude, then switch it on.` | Log in on the Claude tab first. |
| `Claude Cloud needs the Claude login of this relay host, and there is none.` | Log in on **Settings → Providers → Claude**. |
| `The Claude login of this relay host has expired.` | Log in again on **Settings → Providers → Claude**. The API refusing the login gives the same note. |
| `GitHub is not connected to the Claude account of this relay host.` | Connect it at [claude.ai/connect-github](https://claude.ai/connect-github). |
| `The Claude GitHub app has no access to this repository.` | Add the repository to the app's repository access (GitHub → Settings → Applications → Claude → Configure). |
| `The cloud environment of this conversation is missing.` | Choose an environment in **Settings → Providers → Claude Cloud**. If the list is empty, open [claude.ai/code](https://claude.ai/code) once with this account. |
| `Claude Cloud refused the request because of a rate limit.` | Wait a little. If the cloud names a wait, the note says `Wait about N s`. |
| `The cloud session of this conversation was not found.` | It may have been deleted on claude.ai, or the relay host is logged in to another Claude account. Start a new Claude Cloud chat. |
| `Claude Cloud takes images only, sent inline (JPEG, PNG, GIF or WebP, up to 5 MB each). Not sent: ...` | Remove the attachment, or put what the agent needs into the repository or the message. The message was not sent. |
| `the Claude Cloud turn failed (...)` | A failure the relay cannot name, for example after Anthropic changed its interface. Retry or send a new message; if it keeps failing, update OAR. |
| The environment list says `Could not list the cloud environments: ...` | The relay could not read the list from Anthropic. The saved environment stays selectable. |

A connection problem that may pass does not fail the turn: the message goes
back into the queue and is delivered again.

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/claude-cloud/">oar.sh/docs/providers/claude-cloud/</a>. Changes made here are overwritten.</sub>
