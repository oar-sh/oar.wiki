<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

While the agent works on a turn, its reply bubble shows what it does: the text
as it is written, its thoughts and one line per tool call. You can read along,
add a message, or stop the turn. This page covers those three things and what
the transcript offers once the turn is over.

<a id="live"></a>

## The live reply

The running turn has one bubble at the bottom of the transcript. From top to
bottom it holds:

- a header with **Stop** on the left and three follow buttons on the right,
- **💭 Thoughts**, a section with the agent's reasoning as it arrives,
  open unless you [chose otherwise](#thoughts),
- the reply text, which grows as the agent writes it,
- three moving dots while the turn is working,
- the tool activity: one line per tool call, such as `Tool (Bash): npm test`,
  with an emoji for the kind of tool (🛠️ for a tool without one of its own).
  <kbd>Added in 0.9.22</kbd> It shows each agent's newest [50 lines](#tool-lines) by default,
- a nested bubble for every [sub-agent](https://github.com/oar-sh/oar/wiki/Sub-agents) the turn starts, with its own thoughts,
  activity and text.

A long reply keeps its header, and so **Stop**, pinned at the top of the chat
while it scrolls.

The transcript follows new rows while you are at its end, and nowhere else.
Scrolled up, you stay where you are reading while the turn goes on, and a
round **⌄** button above the composer shows what arrived below and takes you
back to the end. See [Scrolling](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#scrolling).
<kbd>Added in 0.9.12</kbd> Opened far up in the history, at a pin or a search result, the
reply waits below until you scroll down to it; see
[Reading far up](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#far-up).

When the turn ends, the bubble becomes the reply. The thoughts stay in a folded
**💭 Thoughts (3)** section above it, with the number of thought blocks, and the
tool lines stay in a folded **🔧 Tool activity (5)** section below it.
<kbd>Added in 0.9.22</kbd> A finished reply shows the main agent's newest 200 tool lines
and each sub-agent's newest 50. When the main agent ran more than 200, a line
such as *… 120 earlier tool lines omitted* says how many it left out; the count
in **🔧 Tool activity** does not include that line. Before 0.9.22 a finished
reply showed the first 48 lines of the whole turn.

<a id="thoughts"></a>

### Thoughts while the agent works <kbd>Added in 0.9.22</kbd>

**Expand thoughts while an agent works**, under [**Settings →
Appearance**](https://github.com/oar-sh/oar/wiki/Settings#appearance), decides whether
thoughts start open while an agent works: in the live turn, in live
[sub-agent](https://github.com/oar-sh/oar/wiki/Sub-agents) bubbles and in the sub-agent
viewer, finished thoughts there included. It is on by default and saved in
this browser. The [**🧠** dialog](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) has the
same choice as **💭 Thoughts**, with **Expanded** and **Collapsed**; changing
one changes the other.

An open live thought keeps a one-line header, 💭 and its first words, to fold
it by. A thought you fold or open by hand stays that way while more text
streams in. A finished reply's **💭 Thoughts** section stays folded, as
before.

<a id="tool-lines"></a>

### Tool lines <kbd>Added in 0.9.22</kbd>

The live bubble counts tool lines per agent: the main agent and each
sub-agent keep their own newest lines, so a busy sub-agent no longer pushes
the main agent's lines out. **Tool lines shown while an agent works**, under
[**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings#appearance),
sets how many: 50 by default, 10 to 500 in steps of 10, or *No limit*. It is
saved in this browser. The relay sends at most 500 lines per agent of a
running turn, whatever the setting. A sub-agent bubble that holds as many
lines as the setting allows says so in its header, such as **50+ steps**.
Before 0.9.22 the live bubble showed 24 lines for the whole turn.

<a id="follow"></a>

### Following a section

A long thought stream pushes the answer and the tool lines away. The three
buttons in the bubble's header keep one section in view as the reply grows:

| Button | Tooltip | Keeps in view |
|---|---|---|
| 💭 | Follow the thoughts | The thoughts list |
| 📃 | Follow the streamed answer | The reply text |
| 🛠️ | Follow the tool list | The tool activity |

The followed section's bottom edge stays just above the composer. Press the
lit button again to switch following off, or press another one to switch to it.
Scrolling the transcript by hand, with the wheel, touch, the keys or the
scrollbar, also switches it off; typing in the composer does not.

The choice is remembered per conversation, but only until you reload the page.

<a id="poll"></a>

### How the page keeps up <kbd>Added in 0.9.22</kbd>

While a turn runs, the page asks the relay for the conversation about once a
second. It now names the finished replies whose tool lines and thoughts it
already holds, and the relay leaves those out unless they changed since. On a
busy conversation a poll is then about 6 KB instead of over 200 KB. Opening a
conversation, paging back and every other load still get everything. There is
nothing to set.

<a id="stream-view"></a>

## Stream view <kbd>Added in 0.9.22</kbd>

By default a turn's bubble groups what the agent did: the thoughts on top, the
reply, the tool lines below it. **Stream view: thoughts, tool calls and the
reply in order**, under [**Settings →
Appearance**](https://github.com/oar-sh/oar/wiki/Settings#appearance), shows them as
one list in the order they happened instead, with the reply last: live while
the turn runs, and in the finished message. It is off by default and saved in
this browser. The [**🧠** dialog](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) has the
same choice as **🧵 Stream view**, with **On** and **Off**.

- Each thought is a fold that starts with 💭 and its first line. In a
  finished turn the folds are closed.
- The list holds the main agent's thoughts and tool lines. Sub-agents keep
  their own bubbles and the [sub-agent viewer](https://github.com/oar-sh/oar/wiki/Sub-agents#viewer).
- For Copilot, Cursor and Grok, tool calls and thoughts stream in the order
  they arrive, and the reply comes after them.
- A finished turn that [left tool lines out](#live) shows the line *… 120
  earlier tool lines omitted* where the cut was.
- From 0.9.22 on, the relay numbers a turn's thoughts and tool lines in one
  sequence. Turns recorded before that keep the grouped layout, with stream
  view on too.

<a id="sending"></a>

## Sending while the agent works

You can type while a turn runs. What the send button reads tells you what will
happen to the message:

| Button | What happens |
|---|---|
| **Steer** | The message goes into the running turn. The agent takes it up in the same turn, at its next step. Tooltip: *Steer message into the running turn*. |
| **Queue** | The message waits behind the turn and starts as the next one. Tooltip: *Queue message behind current turn*. |

With an empty composer the button reads **Send** and is disabled. The send
button never turns into **Stop**; that button is on the reply bubble.

Which providers steer is in [By provider](#by-provider). A message that is queued waits and runs next; the queue is on [Sending while a turn runs](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#queue). A message that steers
carries a hidden note telling the model to deal with it in addition to the
request it is already working on; you see only your own text.

<a id="steered"></a>

### What a steered message looks like

The agent decides how it takes a steered message, and the transcript shows
which of three things happened:

- **Folded in.** The agent answered it inside the running turn. Your message
  stays where you sent it, and a compact marker under it reads *Handled
  together with the previous reply — this message was steered into that turn.*
  The answer is in the reply of the turn.
- **Answered on its own.** The agent finished the running reply first and then
  answered your message. The reply is split around your message, and the
  steered message and its answer are drawn together with the part before it.
- **Cut off.** You pressed **Stop**, or the turn failed, before the agent got
  to it. The marker reads *Stopped with the turn — not answered.* or *Steered
  into the turn above, which failed — not answered.* and offers
  [**Resend**](#resend).

You can steer more than one message into the same turn. After a reload the
transcript draws them the same way.

<a id="held"></a>

### When the button reads Queue

Sometimes a turn cannot take a message right now. The button then reads
**Queue** and its tooltip says why:

| Tooltip | The turn is |
|---|---|
| Will steer in after you answer the question | Waiting on a [question card](https://github.com/oar-sh/oar/wiki/Question-cards) or a [plan approval](https://github.com/oar-sh/oar/wiki/The-plan-board) |
| Will steer in once the conversation finishes compacting | [Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) its context |
| Will steer in once the compaction recovery finishes | Recovering after a compaction |
| Will steer in once the running tool call finishes | Running a tool call (Copilot only) |
| Will steer in once steering resumes | Not taking a message for another reason, for example while it is being stopped |

The message does not get lost or skip the card. It sits in the transcript as
an ordinary queued message with **Cancel**, and goes into the turn on its own
once the hold ends. A question card is
never answered or dropped because you sent a message; answer it as usual.

The button follows the agent within about a second.

<a id="unsteer"></a>

### Taking a steer back

A message that waits as a queued message has **Cancel** until the agent picks it
up; see [Cancelling one queued message](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#cancel).

On Copilot, the newest message you steered into the turn keeps its
**Cancel** until the runtime takes it up. Cancelling pulls it back out, so the
agent never answers it. Older steered messages lose **Cancel** once they are
pushed. On Claude and DeepSeek, a message loses **Cancel** as soon as it is
pushed into the turn. <kbd>Added in 0.9.29</kbd> Cancelling a message also closes the
question cards an earlier attempt of it asked.

<a id="stop"></a>

## Stopping a turn

**Stop** is on the running reply's bubble. A conversation's [right-click menu](https://github.com/oar-sh/oar/wiki/The-conversation-list#menu) in
the list has **Stop turn** too, so you can stop one without opening it.

1. Press **Stop**. A window asks *Stop this turn?*, with the note *The agent
   stops after its current step*, and explains: *Work already done stays;
   anything the agent was about to do is cut short.*
2. Press **⏹ Stop turn**, or **Keep running** to leave things as they are.
3. The button reads **Stopping…** until the agent has stopped.

The turn then ends with a short system note as its reply:

```text
System note: This turn was stopped from the relay UI before completion. Error code: relay.turn-aborted. Send a new message to continue when you are ready.
```

The text the agent had streamed so far is not kept: the note is the whole saved
reply. The thoughts and tool lines of the turn stay, in their folded sections.
Files the agent changed and commands it ran before the stop stay as they are.
The conversation itself goes on: a new message starts a new turn in the same
session.

What a stop leaves running depends on the provider:

- **Background work.** On Claude, DeepSeek and Copilot, **Stop** ends
  only the reply. Background tasks the turn started, such as a command running
  in the background or a background agent, keep running. Each has its own
  **Stop** in the composer's [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel). On Copilot, if the runtime cannot
  interrupt the reply on its own, the fallback also cancels its background
  agents.
- **Steered messages.** A message you steered into the turn before the stop is
  not run later by itself. It settles as *Stopped with the turn — not
  answered.* with [**Resend**](#resend).

On a turn that is stuck, **Stop** still works. On Copilot, a
runtime that does not answer the stop within 10 seconds is not waited for any
longer: the turn ends as stopped. <kbd>Added in 0.9.32</kbd> On Claude, Claude API and
DeepSeek, Claude Code confirms a stop at once, but a stuck turn may never end.
A minute after a **Stop** that did not end the turn, the relay stops Claude
Code, with the session's background tasks, and the next message starts it
again on the same session. Before, the reply showed as stopped while every
later message stayed queued behind it.

<a id="after"></a>

## After the turn

<a id="resend"></a>

### Resend

**Resend** appears under a steered message that the agent never answered
because the turn was stopped or failed. One press sends the original text and
attachments again as a new message, with the model, reasoning effort, context
size and mode that are selected in the composer now. Attachments that are no
longer available are left out, and a notice says so. If another message with
the same text was sent a few minutes ago, nothing is sent and the button
stays. The button then reads **Resent**, on every
device and after a reload. Each message can be resent once; if that Resend is
cancelled or fails, the button is available again.

Resend is not offered on an ordinary failed turn. There you send the message
again yourself. See [When a turn fails](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#failed).

<a id="failed-buttons"></a>

### Buttons on a failed reply

Where a failure has a fix in the OAR interface, the failed reply carries a
button for it:

| Button | Shown when |
|---|---|
| **Claude settings** | The Claude account refused the turn: sign-in failed, a billing problem, an organization that is not allowed, an account on hold, a verification required or no access. See [Claude](https://github.com/oar-sh/oar/wiki/Claude). |
| **Install Grok CLI**, **Grok settings** | A Grok turn could not start because the CLI is missing. |
| **Sign in to Grok**, **Grok settings** | A Grok turn could not start because it is not signed in. See [Grok](https://github.com/oar-sh/oar/wiki/Grok). |
| **Top up DeepSeek**, **DeepSeek settings** | <kbd>Added in 0.9.17</kbd> DeepSeek refused a turn because the account balance is used up (`relay.deepseek-balance`). **Top up DeepSeek** opens DeepSeek's top-up page in a new tab. |
| **DeepSeek settings** | <kbd>Added in 0.9.17</kbd> DeepSeek did not accept the API key (`relay.deepseek-api-key`). It opens **Settings → Providers → DeepSeek**. See [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#errors). |
| **Retry** | A note from the relay says it stopped trying to start the conversation's session worker. It starts the worker again. |

<a id="copy"></a>

### Copying

Every code block in a reply or in the thoughts has a
**Copy** button in its corner. It copies the block's text and reads **✓ Copied**
for a moment, or **Copy failed** when the browser refuses. To copy a whole
reply, select its text.

<a id="away"></a>

### When a turn ends while you are away

With [push notifications](https://github.com/oar-sh/oar/wiki/Push-notifications#events) on for a device (**Settings → Notifications**), a
finished turn sends a *Turn completed* notification, and a failed one *Turn
failed*; a turn you stopped counts as failed. They are sent only while no device has OAR in the foreground, and show
generic text unless you allow message previews on that device.

<a id="by-provider"></a>

## By provider

| Provider | Message during a turn | Thoughts | Stop |
|---|---|---|---|
| GitHub Copilot and OpenAI | **Steer**; **Queue** while a question card, an approval, a compaction or a running tool call holds it | Streamed when the model sends readable reasoning; hosted Copilot reasoning can be encrypted, and then no thought appears | Ends the reply only; background agents keep running |
| Claude | **Steer**; **Queue** while a question card, a plan approval or a compaction holds it | Streamed. **Thinking** and **Thinking text** in the **🧠** panel can turn them off or hide the text; see [Claude](https://github.com/oar-sh/oar/wiki/Claude#thinking-control) | Ends the reply only; background tasks keep running |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude | Streamed. DeepSeek always thinks, and the **🧠** panel has no **Thinking** control for it; see [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#reasoning-effort) | As Claude |
| Claude Cloud | **Queue** | Arrive as whole blocks, not word by word | Interrupts the cloud turn. If the cloud does not confirm within 30 seconds, the turn ends in OAR with a note that the agent may still be working there |
| Cursor | **Queue** | Streamed | Ends the turn, also while a question card waits |
| Grok | **Queue** | Streamed | Cancels the turn |

Steering is the same on Copilot and on OpenAI, because OpenAI is the Copilot
agent pointed at your own endpoint. The reply text of Claude Cloud also arrives
a block at a time. The other differences in what the live bubble shows, such as
how much of a sub-agent is recorded, are in
[Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#matrix).

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/while-a-turn-runs/">oar.sh/docs/conversation/while-a-turn-runs/</a>. Changes made here are overwritten.</sub>
