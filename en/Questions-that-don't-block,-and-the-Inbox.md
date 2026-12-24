<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

An agent's own question tool (`ask_user`, or a [question card](https://github.com/oar-sh/oar/wiki/Question-cards)) stops its
work until you answer. With the `relay_tool` tool's [`ask`](https://github.com/oar-sh/oar/wiki/relay_tool#ask) an
agent asks you instead and goes on with whatever does not depend on the
answer. The question shows as a card in its session and in the [Inbox](#inbox),
but the session does not wait. <kbd>Added in 0.9.22</kbd> In the session the card is in
the [📓 list](https://github.com/oar-sh/oar/wiki/Question-cards#notebook) in the header, and
the turn that asked shows one line for it, **📓 Question for you**.

<a id="card"></a>

## What an ask looks like

An ask has:

- the question, at most 500 characters;
- up to eight options, shown as buttons;
- the agent's recommendation: one of the options, which is marked, or a line of
  its own (**Recommended: …**);
- a detail, shown folded, at most 2000 characters;
- an urgency: `now` also sends you a [push notification](https://github.com/oar-sh/oar/wiki/Push-notifications), `normal` (the
  default) does not.

You can always type an answer of your own instead of picking an option, or
**Dismiss** the question. Everything an ask shows was written by an agent,
maybe on another relay: OAR shows it as plain text, never as formatting or
links.

<a id="answer"></a>

## How the agent gets your answer

`ask` returns at once with the question's id. When you answer or dismiss it,
the agent is told straight away, as a [relay event](https://github.com/oar-sh/oar/wiki/Watching-sessions) called
`question_answered`: your answer, the option you picked, or that you dismissed
it, and the relay you answered on. The agent needs no subscription for this.

That event is automated, like every relay event, and approves nothing else.
Its answer is your own reply to that one question, but it never counts as a
message from you for the [loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard), the number of prompts agents may send each other
before you write. Answering an ask does not let agents go on longer without
you.

**Only you answer an ask.** No agent can, not with `answer_question` either.
You answer it in its session or in this relay's Inbox. <kbd>Added in 0.9.27</kbd> An ask
on a paired relay is answered on that relay, signed in there; the Inbox of a
relay paired with it shows it with **Open there** (see [The Inbox](#inbox)).
<kbd>Added in 0.9.44</kbd> When that relay lets yours answer it, you answer it in your
Inbox too; see [A paired relay's cards](#paired-answers).

Asks do not expire: one stays until you answer or dismiss it, the agent takes
it back, or its session is deleted. <kbd>Added in 0.9.44</kbd> Archiving the session keeps
it unless you withdraw it; see [Cards of archived sessions](#archived). A conversation can have at
most 20 asks pending, and a session at most 20 waiting for you.

<a id="behalf"></a>

## On behalf of another session

A lead agent can ask you for a session it works with, for example an
implementer it started:

- on this relay, with [agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#setup) switched on;
- on a [paired relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing), where its **Agents may** level must be at least
  **Read and prompt**.

Like a prompt to that session, it needs your **Allow** first when the lead
runs in the *ask* or *plan* [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes). The card then shows in that session,
and both that session and the lead get the answer. An ask about a session on a
paired relay is kept on that relay, where the session lives; this relay checks
there for the answer every few seconds while the ask is open.

An agent's ask about its own session needs no setting and no mention.

<a id="stubs"></a>

## Plan stubs <kbd>Added in 0.9.40</kbd>

An agent can file its own ask as a plan stub of a
[project](https://github.com/oar-sh/oar/wiki/Projects) on this relay, with the right to
plan milestones and slices. The question shows as a card as usual, and at the
same time becomes a planned slice of the project's first parked milestone: the
question is its title and the detail its notes.

- **Its key** is `ps-NNNN`, the relay's next stub number: one counter for all
  projects of the relay, past every `ps-` key with a number (`ps-0001`) it
  holds. When numbers were given outside OAR before, the project's stub floor
  (`stubFloor`, 0 by default) holds the last of them, and the next stub is
  numbered past it. Only you set it, with `PATCH /api/projects/:id`; the page
  has no field for it.
- **Your answer** or dismissal of the card is written into the slice.
- <kbd>Added in 0.9.41</kbd> **While the stub's project is archived or moving**, an
  answer is refused and the card stays open: a toast gives the reason,
  `PROJECT_ARCHIVED` (unarchive the project to answer, or dismiss the card)
  or `PROJECT_MOVING` (try again shortly). The same holds in a paired relay's
  Inbox. A dismissal always goes through; on such a project the slice then
  keeps no note of it. Before 0.9.41 the card closed and the answer never
  reached the slice.
- **A project without a parked milestone** refuses it, and nothing is asked:
  park one first.

<a id="inbox"></a>

## The Inbox

**📥 Inbox** at the top of the sidebar, next to **📋 Status**, shows how many
questions wait for you and opens them all in one list, in place of the
transcript. <kbd>Added in 0.9.22</kbd> While an urgent ask waits, one asked with the
urgency `now`, the badge turns red and shows the number of urgent asks; the
list's title reads like **Inbox · 1 urgent · 4 waiting**. The list has:

- the asks, and the cards sessions wait on: questions (**Question · the
  session waits**) and approval cards (**Approval · the session waits**);
- <kbd>Added in 0.9.20</kbd> plan cards (**Plan · ready for review**), see
  [Plan cards in the Inbox](#plan-cards);
- <kbd>Added in 0.9.28</kbd> the card of a schedule the loop guard holds, an urgent ask in
  the conversation that set it, see [A held
  schedule](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard-schedule);
- on this relay and on every paired relay that answers. A relay that does not
  answer shows as **Not reachable**;
- <kbd>Added in 0.9.22</kbd> a [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check)
  as **Question · the session waits** with the line **Safety check**, and only
  its **Allow once** and **Deny** buttons;
- <kbd>Added in 0.9.36</kbd> the cards of [projects](https://github.com/oar-sh/oar/wiki/Projects) on
  this relay: an import's card with **Confirm** and **Discard**, a project
  moving here as **Move · waits on you** with **Accept** and **Refuse**, and a
  rule an agent proposes as **Rule · waits on you** with **Add**, **Edit and
  add** and **Dismiss**;
- <kbd>Added in 0.9.44</kbd> with **Show cards from archived sessions** on, the cards of
  archived sessions, see [Cards of archived sessions](#archived);
- grouped by relay, newest first, each with its session (a link that opens
  it), its age and its relay. <kbd>Added in 0.9.32</kbd> Within a relay, the items are
  split by the [group](https://github.com/oar-sh/oar/wiki/Session-groups) of their session, see
  [Filters, groups and folds](#filters). <kbd>Added in 0.9.22</kbd> For an ask on this relay the link
  opens the session with its [📓 list](https://github.com/oar-sh/oar/wiki/Question-cards#notebook)
  open at that question;
- **All**, **Mine** (the sessions you started) and **Agents** (the sessions an
  agent started) to filter, <kbd>Added in 0.9.32</kbd> with **Unanswered**, **This
  relay** and **Groups ▾** beside them;
- what you answered or dismissed in the last day, under **Answered in the last
  day**.

**What you answer where:**

| Item | In the Inbox |
|---|---|
| An ask on this relay | Pick an option, type an answer, or **Dismiss** |
| A card a session on this relay waits on | Answered here as in its session; a card with several fields or several picks has **Open the session to answer** |
| An ask, a question, a plan card, a project move or an approval card on a paired relay that lets this relay answer it | <kbd>Added in 0.9.44</kbd> The card's own buttons, with **Open there** beside them; see [A paired relay's cards](#paired-answers) |
| A Safety check on a paired relay, a card there with several fields or several picks, and every card of a paired relay that does not let this relay answer it or runs an older OAR | <kbd>Added in 0.9.27</kbd> Shown read-only, with the question and its details, and **Open there**, which opens that relay's web UI on the session. It is answered only on that relay, by you signed in there. When that relay runs 0.9.27 or later, an ask, a plain question card or an approval also gets option buttons (an approval: **Answer there**); see [Answering in a popup](#popup) |
| A plan card on this relay | The card's own buttons, as in its session |

<kbd>Added in 0.9.27</kbd> From 0.9.27 to 0.9.43 the pairing carried no answers at all.
Before 0.9.27 the Inbox answered a paired relay's asks through the pairing.

<a id="paired-answers"></a>

### A paired relay's cards <kbd>Added in 0.9.44</kbd>

A paired relay's cards are answered here too, without leaving the page, when
that relay runs 0.9.44 or later and lets this relay answer them. In its
**Settings → Relays**, its entry for this relay needs:

- **prompt** for asks, questions, plan cards and project moves;
- **full** for approval cards and Claude Cloud permissions.

A relay with **read** takes no answer from here. Approvals and Claude Cloud
permissions need **full** set by that relay's owner: where this relay added
that one one way, its level there is the default, so those cards are answered
there, and here they say why and keep **Open there**.

The answer goes over the pairing. That relay keeps the single-answer check, so
a card answered there meanwhile says so, and the Inbox shows it as it is now.
**Open there** stays beside the buttons. A Safety check is answered only on
its own relay. No agent answers over the pairing.

Each paired relay's heading and cards say whether it is **online** or
**offline**: it answered the Inbox's last read, or not.

**Held answers.** An answer to a relay that does not take it within 15
seconds, an offline one say, is kept here:

- the card says **Waiting for <relay>, held since …** with **Withdraw**, and
  no longer counts as waiting;
- this relay sends held answers in order once that relay is back;
- until then **Withdraw** takes one back, and it is never sent; one already
  on its way says **Sending to <relay> now**;
- a held answer that relay then refuses, answered there meanwhile say, is
  **Lost**: its card says why for a day, and the Inbox tells you once
  <kbd>Added in 0.9.47</kbd> in the first browser that sees it;
- an answer whose card is not listed, because its relay is offline, shows
  under that relay's heading.

The session that asked stays waiting until the answer arrives.

Only you answer. No agent answers or dismisses a card or an ask, of its own
conversation or another: `relay_tool`'s `answer_question` is refused with
*Only the person can answer questions; ask them in the relay UI*. See [What
agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens).

<a id="popup"></a>

### Answering in a popup <kbd>Added in 0.9.27</kbd>

<kbd>Added in 0.9.44</kbd> This is for the cards of a paired relay that does not let this
relay answer them here; see [A paired relay's cards](#paired-answers). An option button
on such an item opens that relay's page in a small window, with the full card, your option picked and **Confirm**. The link
itself answers nothing:

- **Confirm** becomes active a moment after the window shows and you move the
  pointer or press a key in it, so a double click on another page cannot land
  on it. It sends that relay's own option text.
- Signed out there, the window shows the sign-in box first, *Sign in to
  <relay> to answer*, and the question after it.
- The window closes itself after the answer, and the Inbox updates when you
  come back.
- Plan cards, cards with fields and multi-select cards keep **Open there**.
- On an iPhone or iPad, an OAR installed on the home screen opens the window
  in Safari, which keeps its own sign-in: sign in to the other relay in Safari
  once.

To sign in to your paired relays and turn their push notifications on, use
**Settings → Relays → This browser on your paired relays**.

On a phone the Inbox is one column with full-width buttons.

<kbd>Added in 0.9.20</kbd> A fold you open in the Inbox, a plan or a question's
**Details**, stays open while the list updates in the background, until you
close it or its item leaves the list. The same holds for a question's
**Details** on its card in the session. Before, every update closed them.

<kbd>Added in 0.9.32</kbd> Those updates also leave the card you are reading where it
is: a new question listed above it, or one above it answered and moved under
the divider, no longer moves the list under you. A new question above you
still counts in the title and the badge; scroll up to see it. On a phone,
opening an answer box (the keyboard opens) no longer throws the Inbox to
another place or to its end.

<a id="filters"></a>

### Filters, groups and folds <kbd>Added in 0.9.32</kbd>

The bar above the list holds the filters and the folds:

- **All**, **Mine** and **Agents**: whose sessions to show.
- **Unanswered** hides what was answered or dismissed in the last day.
- **This relay** hides the paired relays.
- Within each relay, the items are split by the
  [group](https://github.com/oar-sh/oar/wiki/Session-groups) of their session: one sub-heading per group,
  by name, with **No group** last, each with its own waiting and answered
  parts. A relay whose items all share one group has no sub-heading.
- **Groups ▾** lists the groups that have items, a paired relay's named with
  that relay. Tick some to see only those; with none ticked, all show.
- **➖** at the right of the bar folds every card to one line: its kind,
  **urgent**, its age, the question's first line and the session. A click on
  that line opens the card again, and **➕** opens them all.
- The **›** beside a card's kind folds that card alone. The **›** of a relay
  or group heading folds the whole section down to its name and counts, like
  *3 waiting · 2 answered*.

A new question comes unfolded. The filters and folds are kept in this browser
across reloads; a **Mine** or **Agents** you had chosen before 0.9.32 carries
over. A session's [📓 list](https://github.com/oar-sh/oar/wiki/Question-cards#notebook-list)
has **Unanswered** and **➖** too, shared with the Inbox.

A paired relay's items are split by group once that relay runs 0.9.32 or
later; an older one lists its items without groups.

<a id="plan-cards"></a>

### Plan cards in the Inbox <kbd>Added in 0.9.20</kbd>

For each session that is neither deleted nor archived, the Inbox lists its
newest [plan card](https://github.com/oar-sh/oar/wiki/The-plan-board) that waits for you. The plan
is folded under **The plan**, and the card has its own buttons, which work as
they do in the session. On a [plan-only session](https://github.com/oar-sh/oar/wiki/Relay-modes#plan-only)
they ask the same question before a button that leaves plan mode. Plan cards
count in the **Inbox** badge.

Plan cards you settled in the last day stay under the divider and say what you
chose, for example **Chosen: Approve plan**.

<kbd>Added in 0.9.44</kbd> A paired relay's plan card shows its plan and buttons when
that relay lets this one answer it (see [A paired relay's
cards](#paired-answers)); otherwise only its title and status, with **Open
there**.

<a id="archived"></a>

### Cards of archived sessions <kbd>Added in 0.9.44</kbd>

Archiving a session keeps its unanswered asks. When the session has any,
**Archive** asks first:

- keep them;
- withdraw them: they close, and nobody is told;
- or cancel.

An agent that archives a session with `relay_tool` keeps them and is told how
many, for example `2 unanswered cards kept`.

A kept card leaves the Inbox and its count. **Show cards from archived
sessions**, off by default, lists such cards again, marked **archived
session**, together with:

- the cards an archive withdrew, read-only, for about a week;
- the cards of archived sessions on paired relays that run 0.9.44 or later.

You answer a kept ask like any other. The archived session is not woken, and
the session that asked is told once it is live. Unarchiving the session
brings its kept cards back to the Inbox.

Before 0.9.44 archiving cancelled a session's asks. Only archives from 0.9.44
on keep them: cards an earlier archive cancelled stay cancelled.

<a id="paired-approvals"></a>

### Approval cards on a paired relay <kbd>Added in 0.9.20</kbd>

A paired relay's approval card says what it is about, never what the agent
would send. Its first line names the kind, then a line names the relay and the
request:

```text
New session · the session waits
build-box · New session requested by 'Release lead': Review server, claude-sonnet-5-5
```

The other kinds are **Loop guard** (for example `build-box · Loop guard: 30
prompts by 'Release lead'`), **Write**, **Session settings**, **Watch** and
**Start sessions**. The name in quotes is the session that asks. The agent's
prompt, answer or question never leaves its relay, and the card has **Open
there**. <kbd>Added in 0.9.44</kbd> It also has its buttons when that relay lets this one
answer approvals; see [A paired relay's cards](#paired-answers). A relay before 0.9.20 shows "An Allow / Deny card on
that relay." instead. <kbd>Added in 0.9.28</kbd> A loop guard card is answered on its own relay,
with its three choices there, and that relay always pushes it itself.

This relay checks each paired relay about every 20 seconds, even with no
browser open, so the **Inbox** badge follows within about 20 seconds. A card a
turn there waits on can also [notify you](https://github.com/oar-sh/oar/wiki/Push-notifications#paired-relays).

<kbd>Added in 0.9.17</kbd> The Inbox opens at the top the first time after the page loads.
Afterwards it opens where you had scrolled it when you last left it. Before,
it opened at the scroll height of the transcript it replaced.

<a id="lifetime"></a>

## When an ask ends

- You answer or dismiss it.
- The agent that asked takes it back with `withdraw`.
- Its session is deleted: its pending asks end without telling anyone.
  <kbd>Added in 0.9.44</kbd> When it is archived, they stay unless you withdraw them; see
  [Cards of archived sessions](#archived). Before 0.9.44 archiving ended them
  too. [Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) moves them to the new conversation instead.
- The pairing with the relay it was asked on is removed.

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/questions/">oar.sh/docs/agents-together/questions/</a>. Changes made here are overwritten.</sub>
