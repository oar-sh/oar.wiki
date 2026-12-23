<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

When an agent in *plan* mode has a plan, OAR shows it with a board: the plan
text and a few buttons that decide what happens next. You read the plan, then
either have it carried out or take over yourself. The board is how a plan turns
into work without you retyping anything.

The board is headed **Plan ready for review** on every provider. It sits inside the agent's
reply, below the text and above its attachments and tool lines. While the turn
is still running it sits in the running turn's bubble, and moves into the
reply when the reply arrives. If the reply already contains the plan, the plan
is shown once, as the reply, and the board adds only its buttons.

For what *plan* mode is and how firmly each provider holds to it, see
[Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes).

<a id="actions"></a>

## The buttons

The buttons come in this order on every provider:

| Button | What it does |
|---|---|
| **Approve plan** <kbd>Added in 0.9.20</kbd> | Marks the plan approved without starting the work. Sends a message for you: "Plan approved by the user. Do not implement. Finish only the plan-only steps you were given, then stop." That one turn runs in *agent* mode, because *plan* blocks writes and the plan document may need a commit. The session stays in *plan*, so your next message plans again. |
| **Implement in autopilot** | Sends a message for you in *autopilot* mode: "Please implement the approved plan now." The composer switches to **Autopilot**. |
| **Stop here and prompt myself** | Sends a message for you in *agent* mode: "I approved the plan. Let's proceed interactively with implementation." The composer switches to **Agent**. |
| **Stop here** | Closes the board. Sends nothing, and leaves the mode as it is (still *plan*). |

The messages appear in the transcript as your own messages and run as
ordinary turns. They use the conversation's latest model. <kbd>Added in 0.9.20</kbd> They
carry only their line, not the plan: the session wrote the plan and has it
already. Cards that were still waiting when the relay was updated to 0.9.20
get **Approve plan** too.

There is no field for instructions on the board. To change the plan, type a
message in the [composer](https://github.com/oar-sh/oar/wiki/The-composer) as usual, for example "Drop step 3 and use the existing
helper instead". With the composer still on **Plan**, the agent revises the plan
and a new board can follow.

A board takes one choice. After you click, the buttons give way to a line that
says what was chosen, for example `Chosen: Implement in autopilot`. The plan
stays in the reply. If the board was closed without a recorded choice, the line
reads `Dismissed` or `Closed`. In a [shared read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer) the buttons are not
shown.

<a id="waiting"></a>

## While the board is open

On Claude, DeepSeek and Copilot the agent is not waiting. The plan tool
is refused on purpose, so the agent does not roll on into implementing, and the
agent is told to end the turn with a short closing message: your decision
arrives as a new message. On Cursor and Grok the board is made from the
finished reply, so the turn is already over. So the turn is over when you see
the board, and the conversation is idle.

The board has no time limit and nothing closes it on its own. It stays until
you use a button or delete the conversation. Typing a normal message does not
close it, and its buttons keep working afterwards. The conversation list shows
no special state for a pending board: the title colour follows the session, as
described in [The conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list).

If you press a button while the plan turn is still running, its message does
not steer into that turn: it waits and runs as its own turn once the plan turn
has ended.

Any device signed in to the relay can answer the board, and every open page
updates. <kbd>Added in 0.9.20</kbd> The board is also in the [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#plan-cards),
with the same buttons. The first answer wins: a second one is refused because the board is
no longer pending.

<a id="recognized"></a>

## How a plan is recognized

A plan board comes from one of two sources:

- **The provider's own plan tool.** The agent calls it when it has finished
  planning. OAR takes the plan text from the call.
- **The text of the reply.** When the provider has no plan tool, or the tool
  gave no text, OAR looks at the final reply of a *plan* turn. If at least two
  lines start with `- `, `* ` or a number and a dot (`1. `), the reply is
  treated as a plan and the reply's text becomes the board. Leading spaces do
  not matter, so indented lines count. A plan written as prose gets no board.
  <kbd>Added in 0.9.26</kbd> This rule no longer applies on Claude, Claude API and
  DeepSeek; see [below](#hand-over-only).

Each turn gets at most one board.

<a id="hand-over-only"></a>

### Claude, Claude API and DeepSeek: a hand-over only <kbd>Added in 0.9.26</kbd>

On Claude, Claude API and DeepSeek a board comes only from a plan the agent
hands over with its plan tool. A *plan* reply that ends without a hand-over
gets no board, even with a list in it, so a session that stays in *plan* no
longer has buttons under every status reply. Boards an earlier version made
from such replies stay pending until you use a button.

<a id="long-plans"></a>

## Long plans <kbd>Added in 0.9.26</kbd>

The board shows the whole plan, up to 200,000 characters. A longer plan is
cut, at a line break where it can, and ends with a line that says how much is
missing and, where the agent named one, the file that holds the whole plan. A
cut inside a code block closes the block first, so that line is not shown as
code. Before 0.9.26 every plan was cut at 12,000 characters, without a mark.

<a id="by-provider"></a>

## By provider

| Provider | Board comes from | When |
|---|---|---|
| GitHub Copilot and OpenAI | The runtime's exit-plan call, else the reply text | Text rule applies in *plan*, and in *ask* if no action that changes something was approved in that turn |
| Claude | Claude's plan tool (`ExitPlanMode`) only | Whenever the agent hands a plan over. <kbd>Added in 0.9.26</kbd> The text rule no longer applies; before, it did in *plan* |
| Claude API <kbd>Added in 0.9.18</kbd> | As Claude | As Claude |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude | As Claude |
| Claude Cloud | No board | A [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud) chat has no relay modes |
| Cursor | The reply text only | *plan* only. See [Cursor](https://github.com/oar-sh/oar/wiki/Cursor) |
| Grok | The reply text only | *plan* only. See [Grok](https://github.com/oar-sh/oar/wiki/Grok) |
| OpenAI Image | No board | Modes have no effect there |

On Claude, Claude API and DeepSeek, a plan that arrives as a file path instead of inline text is read
from that file. If no plan text can be found, the agent is told to restate the
full plan as its final message. <kbd>Added in 0.9.26</kbd> That reply then stands in for
the plan on the board; before, the text rule got its chance.

<a id="plan-only"></a>

## On a plan-only session <kbd>Added in 0.9.20</kbd>

A [plan-only session](https://github.com/oar-sh/oar/wiki/Relay-modes#plan-only) is locked in
*plan* against agents. Its board marks **Approve plan** as the recommended
button. Before **Implement in autopilot**, **Implement with autopilot fleet**
and **Stop here and prompt myself**, which leave *plan*, it asks:

```text
This session is plan-only. Implement in autopilot leaves plan mode. Go on?
```

**Approve plan** and **Stop here** never ask. The lock stays on after you
confirm; only the session's mode changes.

<a id="notifications"></a>

## Notifications

A ready plan sends a [push notification](https://github.com/oar-sh/oar/wiki/Push-notifications#events) titled **Plan ready for review**. With
no message preview enabled on the device, the text is "The agent posted a board
for review."; with a preview, it shows the board's title. The switch is
**Boards (plan reviews)** under **Settings → Notifications**, on by default.
Like every push, it is sent only while no device has the app in the foreground.
See [Settings](https://github.com/oar-sh/oar/wiki/Settings#notifications).

<a id="transcript"></a>

## In the transcript afterwards

The board stays in its reply: the plan, then the line `Chosen: ...`. It is
loaded again when you reopen the conversation. The message a button sent is a
normal user message after it. After **Stop here** there is no message; the
board shows `Chosen: Stop here`.

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/plan-board/">oar.sh/docs/conversation/plan-board/</a>. Changes made here are overwritten.</sub>
