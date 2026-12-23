<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

When an agent needs a decision from you, it asks with a question card in the
conversation instead of guessing. You answer on the card, from any device, and
the agent carries on with your answer. The card is the same on every provider;
this page is about answering it. Which tool an agent calls to ask, and its
parameters, are on the [ask_user](https://github.com/oar-sh/oar/wiki/ask_user) page.

<a id="where"></a>

## Where you see a card

- **In the conversation.** The card sits at the end of the transcript. Its top
  line names the provider that asks (*Claude question*, *Cursor question*, and
  so on), the conversation's relay mode and the time. Under the question comes
  a short note on why it was asked, and at the bottom the line *Waiting for
  your answer*, with the time the card expires.
- **In the conversation list.** The row shows **N open**, and the title turns
  red while the session waits for you. See
  [Conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#row).
- **In the header.** A button reads **❓ 1 open question** (or the count).
  When the open cards are in another conversation it adds *latest in* and that
  conversation's title. Clicking it opens the conversation with the newest
  card. <kbd>Added in 0.9.21</kbd> The button sits between the title and the header
  buttons, so **︙** stays at the right edge. Where room is short, such as a
  phone held sideways or a narrow window, it shrinks to a **❓ N** chip; on a
  wider header it takes at most 40% of the row and ends in "…". When not
  even the chip fits next to the title, it takes a row of its own, and on a
  phone held upright it always does. <kbd>Added in 0.9.22</kbd> Questions an agent asks
  without waiting are not counted there: they are behind
  [📓](#notebook).
- **As a [push notification](https://github.com/oar-sh/oar/wiki/Push-notifications#events)**, if you switched on **Questions from the agent**
  under **Settings → Notifications**. Notifications go out only while no
  device has OAR in the foreground. A notification can carry up to three of
  the choices as buttons, as many as your device shows, so you can answer
  without opening OAR. A choice longer than 120 characters gets no button. If
  the answer does not land (the card was answered elsewhere, has expired, or
  you are offline), tapping opens the conversation instead. See
  [Settings](https://github.com/oar-sh/oar/wiki/Settings#notifications).

<a id="answering"></a>

## Answering a card

<a id="choices"></a>

### Choices

A question with choices shows one button per choice. A click is the answer;
there is no second step.

If a choice needs more explanation, the agent can describe it. The
descriptions show as lines under the question.

<a id="several"></a>

### Several answers

Some questions allow more than one answer. The card then shows a checkmark per
choice and one **Reply with selection** button. Ticking does not answer
anything. **Reply with selection** sends every ticked choice, in the order the
card lists them, and anything you typed in the box as one more item, separated
by `, `:

```text
PostgreSQL, SQLite, needs a read replica
```

With nothing ticked and nothing typed, the button does nothing.

Claude, DeepSeek, Claude Cloud and Cursor say by themselves when several answers are
allowed. On Copilot the card shows the checkmarks when the agent said so or
worded the question "select all that apply" <kbd>Added in 0.9.3</kbd>. Any Copilot card
with two or more choices also has a **Select several** switch under the
choices, so you can give several answers when the agent did not offer that.
Switching it on or off keeps what you have ticked. A Copilot request that
demands exactly one of the offered choices has no switch. Claude and DeepSeek cards never
have the switch: they follow what the agent asked for.

<a id="free-text"></a>

### Free text

Every card except a form and an [approval card](#approvals) has a box *Type a
reply…*, so you can answer in your own words instead of picking. Type and press **Reply**, or press Ctrl+Enter
(Cmd+Enter on a Mac).
On a card with checkmarks the box reads *Add another answer or a note
(optional)…*, and Ctrl/Cmd+Enter sends the ticked choices with your text, as
**Reply with selection** does.

A question with no choices is free text only. Approval cards have no box,
except Copilot's permission card; see [Approval cards](#approvals).

<a id="forms"></a>

### Forms

When an agent needs several values at once, the card is a form with one field
for each value, and a **Submit** button. A field marked with `*` is required.
A field can carry a description under its name and a default that is already
filled in.

| Field | What you see |
|---|---|
| Text | A text box. A field the agent marked as an email address or a link gets a box for that. |
| Number | A number box. For a whole number, a decimal is cut to its integer part. |
| Yes or no | A checkbox labeled **Yes**. Unticked sends *no*. |
| One of several | A drop-down list. Its first line is *Select…* for a required field and *(none)* for an optional one. |
| A list | A checkbox for each allowed value. Without a list of values, a text box where you separate the entries with commas. |

**Submit** sends the form to the relay, which checks it. A problem shows above
the button and nothing is sent: for example *Port is required*, or
*Environment: value not allowed*. A field you leave empty takes its default,
if it has one. The agent receives your values by field. Your entries stay in
the form while the card is open.

<a id="questions"></a>

### Several questions

Claude, DeepSeek, Claude Cloud and Cursor can ask several questions in one tool call (up
to four on Cursor). They do not arrive as one card with several parts. You get
one card at a time: the next question appears when you have answered the one
before, and each card is answered like any other and has its own time limit.
When an agent needs several values together, it uses a [form](#forms).

<a id="approvals"></a>

## Approval cards

OAR itself, and some providers, ask you to approve an action. These cards
offer two buttons, and OAR's own can be answered only by you: another agent, on
this relay or another, cannot answer them.

| Card | Asked when | Buttons |
|---|---|---|
| Starting sessions | An agent wants to start its first session on this relay. See [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#approval). | **Allow**, **Deny** |
| Watching sessions | An agent wants to subscribe to what happens in other sessions. See [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions). | **Allow**, **Deny** |
| Write action | In *ask* or *plan* mode, an agent wants to send, start, answer, stop or archive in another session or on a paired relay. | **Allow**, **Deny** |
| Loop guard | An agent has sent 30 prompts to other agents without a message from you, or <kbd>Added in 0.9.28</kbd> the number set under **Loop guard**. See [The loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard). | **Allow**, <kbd>Added in 0.9.28</kbd> **Allow for this session**, **Deny** |
| Tool permission on Claude Cloud | The cloud agent asks to use a tool. | **Allow**, **Deny** |
| Tool permission on Copilot in *ask* mode | Copilot wants to run a tool that changes something. Reading is not asked. The card describes the action. | **Approve**, **Deny** |
| **Safety check** <kbd>Added in 0.9.22</kbd> | Claude Code marks a tool call of a Claude, Claude API or DeepSeek session as person-only, or <kbd>Added in 0.9.27</kbd> an edit to a file it marks as sensitive. See [Safety check](#safety-check). | **Allow once**, **Deny** |

> [!WARNING]
> **Approval cards take only their buttons**
>
> OAR's own approval cards, Claude Cloud's tool permission card and the
> [Safety check](#safety-check) have no reply box. They are answered with their
> buttons alone, and the relay refuses typed text for them; the card stays
> open. Click **Allow** or **Deny**, on a Safety check **Allow once** or
> **Deny**.

Copilot's permission card is the one that keeps its reply box. Anything you
type there other than *Approve* denies the action, and your text goes to the
agent as the reason. A plain **Deny** tells it only that you declined.

When each of the relay cards appears, and what **Allow** covers, is on the
[relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool#approvals) page. A
plan the agent wants you to review is not a question card; see the
[plan board](https://github.com/oar-sh/oar/wiki/The-plan-board).

<a id="safety-check"></a>

### Safety check <kbd>Added in 0.9.22</kbd>

[Claude](https://github.com/oar-sh/oar/wiki/Claude), [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API)
and [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek) sessions run on Claude Code, and the
relay allows the tool calls Claude Code asks about. One kind it no longer
allows: a call Claude Code marks as person-only, which no rule and no automatic
approval may allow. An `rm -rf` of the working folder or of a system folder is
one. Such a call now waits on a **Safety check** card, in its session and in
the [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox), until you decide.

The card reads, from the top:

- the fixed line *Claude Code marks this as person-only: no rule or automatic
  approval may allow it. Allow it once?*;
- `Reason:` and the reason Claude Code gives, on one line;
- the tool and what it would run, then the whole command, each line behind
  `│`, with a line break marked `⏎`. Characters you could not see or that
  reorder text, such as control characters, zero-width spaces and direction
  marks, show as `\u{…}` with their code, for example `\u{200B}`, in the
  command and in the reason. <kbd>Added in 0.9.27</kbd> So do soft hyphens, the invisible
  operators (U+2060 to U+2064), tag characters (U+E0000 to U+E007F),
  variation selectors (U+FE00 to U+FE0F, U+E0100 to U+E01EF), the combining
  grapheme joiner, the Mongolian vowel separator, the Hangul fillers and the
  blank braille pattern;
- the note *Claude Code needs a person to approve this before it runs. Nothing
  runs until you choose.*

```text
Claude Code marks this as person-only: no rule or automatic approval may allow it. Allow it once?

Reason: Dangerous rm operation on working directory or its ancestor: /home/dev/projects/shop

Bash command:
│ rm -rf /home/dev/projects/shop
```

What it does:

- **Allow once** lets that one call run. It adds no rule, so the next such call
  asks again.
- **Deny** leaves the command unrun. The card has no reply box, and a typed
  reply is refused.
- Only you can answer it. No agent, of this relay or of another, sees it among
  a session's questions, and `answer_question` is refused for it. An agent
  that [watches](https://github.com/oar-sh/oar/wiki/Watching-sessions) the session still
  gets a `question_asked` event for it, marked *(a Safety check: the user's to
  answer)* and without its question id. <kbd>Added in 0.9.27</kbd> The event carries only
  the card's fixed first line, and for a sensitive file the `File:` line:
  never the command or the change.
- The command stays unrun too when no answer comes within the question's
  [time limit](#waiting), when the turn is stopped, and when the relay cannot
  show the card. A command longer than 8,000 characters is refused without a
  card.
- The agent is told that the command did not run and why, and not to work
  around it by splitting it, scripting it or running it through another tool.

What it does not do: <kbd>Added in 0.9.27</kbd> besides edits to sensitive files
(below), it asks about nothing else. Every other tool call of these
sessions is still allowed as before. Claude Cloud has its
own tool permission cards and no Safety check. A session runs with the Safety
check once its worker runs 0.9.22; see the
[upgrade notes](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-22).

<a id="sensitive-files"></a>

#### Edits to sensitive files <kbd>Added in 0.9.27</kbd>

The same card asks before an edit (Write, Edit, MultiEdit, NotebookEdit) to a
file Claude Code marks as sensitive, because a change there can alter how git,
a shell or a tool behaves. It shows in every relay mode: *plan*, *ask*,
*agent* and *autopilot*. Before 0.9.27 such an edit was allowed. The card
reads:

- the fixed line *Claude Code marks this file as sensitive: a change here can
  alter how git, your shell or your tools behave. Allow this edit once?*;
- `Reason:` and Claude Code's reason;
- `File:` and the file's path;
- the whole new text of the change, each line behind `│`, with hidden or
  reordering characters as `\u{…}` (`Change, 3 lines:`; a MultiEdit shows
  `Change 1 of 2`, `Change 2 of 2`);
- the note *Claude Code needs a person to approve a change to a sensitive
  file. Nothing changes until you choose.*

```text
Claude Code marks this file as sensitive: a change here can alter how git, your shell or your tools behave. Allow this edit once?

Reason: …

File: /home/dev/projects/shop/.git/hooks/pre-commit

Change, 2 lines:
│ #!/bin/sh ⏎
│ npm test
```

**Allow once** allows that one edit and nothing else: it adds no rule and
turns on no mode, and Claude Code's own offers, such as accepting edits for
the session, are ignored. The next such edit asks again; there is no "always
allow". **Deny**, no answer within the time limit, a stopped turn, or a relay
that cannot show the card leave the file unchanged, and the agent is told not
to work around it. A change over 8,000 characters is refused without a card,
`Not changed: too large to show for approval; make the change in smaller
edits.` A shell command that Claude Code itself flags for such a file gets the
same card, showing the command.

The relay keeps no list of its own: it follows Claude Code's, in the Claude
Agent SDK the relay pins. That list covers, among others:

- any path with one of these folders in it, in any letter case: `.git`,
  `.vscode`, `.idea`, `.claude`, `.husky`, `.cargo`, `.devcontainer`,
  `.yarn`, `.mvn` or `.config/git`. Under `.claude`, `skills/`, `agents/`,
  `commands/`, `worktrees/` and a top-level `scheduled_tasks.json` are not
  asked about, nor is the session's plan file under `~/.claude/plans`;
- shell startup files such as `.bashrc`, `.bash_profile`, `.zshrc`,
  `.profile` and `.envrc`; `.gitconfig` and `.gitmodules`; package manager
  settings such as `.npmrc`, `.yarnrc` and `bunfig.toml`; `.mcp.json` and
  `.claude.json`; hook and build tool settings such as
  `.pre-commit-config.yaml`, `lefthook.yml` and `.bazelrc`;
- Claude Code's settings files.

Not covered: reading such a file, or sending one through the relay as an
attachment, a drive file or a preview, asks nothing. A shell command that
writes such a file in a way Claude Code does not flag, through a script or
another program, runs like any other command. The card checks the agent's
edits; it is not a sandbox.

<a id="waiting"></a>

## While a card is open

- **The turn waits.** The agent does nothing until you answer. A turn that
  waits on a card is never treated as stuck, however long it takes.
- **The send button.** On Claude, DeepSeek and Copilot, a message you
  send during a turn normally steers into it. With a card open the button
  reads **Queue** instead, and its tooltip says *Will steer in after you
  answer the question*. The message is held and goes into the turn once you
  have answered. On the other providers the button reads **Queue** anyway. See
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue).
- **How long it waits.** 8 hours;
  see [How long a card waits](https://github.com/oar-sh/oar/wiki/ask_user#timeout).
  The card shows when it expires. After that it disappears, and the agent is
  told:

  ```text
  [No user response before timeout — continue according to the current relay mode.]
  ```

  What it does then depends on the agent and the
  [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools).
- **Stop.** Stopping the turn ends the agent's wait. The card disappears and
  cannot be answered any more. A turn that is cancelled or fails closes its
  cards the same way. <kbd>Added in 0.9.29</kbd> So does cancelling a queued or steered
  message: a card an earlier attempt of it asked shows as cancelled at once.
- **A relay restart.** The relay keeps its open cards across a restart, and
  the agent's wait outlasts it. A card does not answer itself because the relay
  was briefly unreachable.

<a id="elsewhere"></a>

## Answering from somewhere else

<kbd>Added in 0.9.16</kbd> The [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox) in the sidebar lists every card a session waits on, on
this relay and on paired relays, together with the questions agents asked
without waiting. A card of this relay is answered there as in its session;
a paired relay's card opens there.

- **Another device.** Cards are the relay's, not the browser's. An answer on
  your phone closes the card on your laptop. A second answer to a card that is
  already answered is refused.
- **Offline.** If your device has no connection when you answer, the answer is
  queued with the notice *You are offline. Answer queued — it will send when
  the connection returns.*
- **claude.ai.** A card of a [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud) conversation, a question or a tool
  permission, can also be answered on claude.ai. The card disappears in OAR.
- **Not another agent.** <kbd>Added in 0.9.27</kbd> No agent answers or dismisses a
  card, of its own session or another, on this relay or a paired one:
  [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool#answer-question)
  is refused with *Only the person can answer questions; ask them in the
  relay UI*. Before 0.9.27 an agent could answer an ordinary question card of
  another session. See [What agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens).
- **A paired relay's card** is answered on that relay, signed in there. The
  Inbox here shows it with **Open there**, and for a relay on 0.9.27 with
  option buttons that open it there in a small window; see
  [Answering in a popup](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#popup).
  <kbd>Added in 0.9.44</kbd> When that relay lets this one answer it, it is answered in
  the Inbox here as well; see
  [A paired relay's cards](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#paired-answers).

<a id="after"></a>

## After you answer

The card disappears from the conversation on every device. On the device where
you answered, a short notice shows for a few seconds: *Answer received: …* with
your answer, then *Agent continuing…*. The agent gets your answer: the text of
the choice, the joined choices, your words, or the form's values. The turn goes
on.

OAR does not keep the card, the question or your answer as a message in the
conversation, and a reload shows none of them. What the agent writes about your
answer is part of its reply. Cards that expired or were closed by Stop
disappear the same way.

An answer is final. A card cannot be reopened or changed. If you chose wrongly,
send the agent a message and say so; it is an ordinary message in the
conversation.

<a id="notebook"></a>

## 📓 Questions that don't block <kbd>Added in 0.9.22</kbd>

A question an agent asks with `relay_tool`'s
[`ask`](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) does not stop its turn, so it is not
a card at the end of the conversation. The conversation keeps it behind **📓**
in the header, and the turn that asked shows one line for it.

<a id="notebook-button"></a>

### 📓 in the header

- **📓** shows while the open conversation has a question waiting, with the
  count beside it. It comes first among the header's icon buttons. When the
  header has no room for it, it is **📓 Questions (2 open)** in the
  [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons). Its tooltip reads like
  *Questions (2 open)*.
- While an urgent question waits, one the agent asked with the urgency `now`,
  the count is the number of urgent ones, in red, and the tooltip reads like
  *Questions (1 urgent of 3 open)*. The `︙` entry then reads **📓 Questions
  (1 urgent)**. The **Inbox** badge in the sidebar turns red the same way and
  shows the urgent count.
- Only this conversation's questions that don't block count. The cards a turn
  waits on keep the **❓** button [above](#where). A shared read-only view has
  no 📓.

<a id="notebook-list"></a>

### The list

A click on 📓 opens the list under it, headed like **📓 Questions · 1 urgent ·
3 open**:

- the waiting questions, urgent ones first, each group newest first. Each is
  the whole card: the question, the agent's recommendation, its **Details**
  already open, the options, a box *Or type an answer…* (*Your answer…* when
  the question has no options), **Answer** and **Dismiss**;
- under **Answered in the last day**, the questions answered, dismissed,
  withdrawn or cancelled in the last 24 hours, each with its outcome, such as
  *Answered: Option B*.

Answering keeps the list open, so you can go through several questions. A
**Details** fold you close stays closed while the list is open. **✕**, Esc, a
click outside the list or opening another conversation closes it.

<kbd>Added in 0.9.32</kbd> The list's head has **Unanswered**, which hides what was
answered in the last day, and **➖** / **➕**, which fold every question to one
line and open them again. Both are shared with the
[Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#filters): a card folded here is
folded there too. While the pointer or the focus is in the list, it no longer
moves when the header above it changes; it is placed again once you leave it.

On a phone, 680 pixels wide or less or held sideways, the list spans the width
under the header over a dimmed page, and a tap on the dimmed part closes it.
The option buttons, **Answer** and **Dismiss** take half the width, so the
other half is free for scrolling.

<a id="notebook-line"></a>

### One line in the turn that asked

The question shows as one line in the bubble of the turn that asked it: live
while that turn runs, then in its reply. While it waits the line reads **📓
Question for you**, with **· urgent** for an urgent one. Afterwards it reads
**📓 Answered: …** with the option or the start of your answer, **📓
Dismissed** or **📓 Withdrawn**. A tap on the line opens 📓 at that question.
Before 0.9.22 the whole cards sat at the end of the conversation.
<kbd>Added in 0.9.32</kbd> When such a line above you changes, from waiting to *Answered:
…*, the text you are reading no longer moves.

A waiting question whose turn is not on the page stands as one line at the end
of the conversation instead: one asked for another session, one a
[compaction](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) carried over, and one asked before
0.9.22.

<a id="notebook-inbox"></a>

### From the Inbox

In the [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox), the session link of a
question on this relay opens that session with 📓 open at the question.

<a id="by-provider"></a>

## By provider

| Provider | Cards |
|---|---|
| Claude, Claude Cloud | Choices, several answers and several questions, one card after another. Claude Cloud also asks tool permission with **Allow** and **Deny**. <kbd>Added in 0.9.22</kbd> Claude and Claude API ask a person-only call on a [Safety check](#safety-check). |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude, the Safety check included. |
| GitHub Copilot and OpenAI | Choices and several answers, with the **Select several** switch; one question at a time. A form, when a connected tool server asks for structured input. Copilot in *ask* mode asks tool permission with **Approve** and **Deny**. |
| Cursor | Choices, several answers and up to four questions, one card after another. |
| Grok | No cards. Its agent protocol has no way to ask, so a Grok agent asks in its reply text and waits for your next message. |

Which tool each provider asks through, and its parameters, are in the
[table on the ask_user page](https://github.com/oar-sh/oar/wiki/ask_user#by-provider).

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/question-cards/">oar.sh/docs/conversation/question-cards/</a>. Changes made here are overwritten.</sub>
