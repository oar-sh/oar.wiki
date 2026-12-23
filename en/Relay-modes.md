<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A relay mode tells the agent how to work on your next message: ask first,
only plan, work as a normal coding agent, or keep going without stopping. You
pick the mode in the composer's [chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) for every message, so you can plan in one
message and let the agent implement in the next.

<a id="modes"></a>

## The four modes

| Mode | What the agent does |
|---|---|
| *ask* | Asks clarifying questions before it starts to implement, and does not guess where an answer would change the result. |
| *plan* | Drafts a plan and does not implement it unless you ask. Reading the code is allowed. |
| *agent* | Works as an interactive coding agent and uses its tools. When it needs clarification, it asks through a question card. This is the default. |
| *autopilot* | Acts directly on the request and keeps going. It asks only when your input is truly blocking. |

A question in any mode shows as a [question card](https://github.com/oar-sh/oar/wiki/ask_user).
Even in *autopilot* the agent is told to ask this way when it truly needs you.

In *plan*, the reply ends with a **Plan ready for review** board under the
plan, with the actions **Approve plan**, **Implement in autopilot**, **Stop here and prompt
myself** and **Stop here**. <kbd>Added in 0.9.20</kbd> **Approve plan** runs one turn in *agent*
mode and leaves the conversation in *plan*. The next two set the conversation's mode, *autopilot*
for the first and *agent* for the second, and send a message that carries the plan
out. **Stop here** sends nothing and leaves the mode as *plan*. See
[The plan board](https://github.com/oar-sh/oar/wiki/The-plan-board).

<a id="choosing"></a>

## Choosing a mode

- <kbd>Added in 0.9.21</kbd> The composer's **⚙** opens its settings, whose **Mode**
  field offers **Agent**, **Ask**, **Plan** and **Autopilot**. A tap on the
  mode in the composer's label opens them at that field. The mode applies to
  the message you send next.
- The label shows the mode as the last of model · effort · mode;
  **Autopilot** reads **Auto** there.
- You can change it between any two messages. Each message carries the mode
  that was selected when you sent it.
- The choice is kept per conversation. When you open a conversation again, the
  field shows the mode it was last used with.
- A new conversation starts with the mode you last picked in this browser, or
  **Agent** if you never picked one.
- The field is hidden in a [shared, read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) and in a [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#limits) chat. An [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-not) chat still shows all four modes, but they have no effect there.

<a id="plan-only"></a>

## Plan-only sessions <kbd>Added in 0.9.20</kbd>

A session can be locked in *plan* so that agents cannot take it out of it. You
use this for a session that should only plan, while other agents prompt it or
change its settings.

- **Setting it.** In the session's [**🧠** dialog](https://github.com/oar-sh/oar/wiki/The-context-window#dialog),
  switch on **Plan only: agents can't take this session out of plan mode**.
  The switch is there for every session, and you can switch it off at any
  time. An agent can set the lock with
  [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#plan-only) when you
  ask it to. Choosing *plan* alone never sets it.
- **What you see.** The composer's label and its **Mode** field read
  **Plan 🔒**, the field with a dashed border. Its tooltip reads "Mode · plan-only: agents can't take this session
  out of plan mode".
- **What agents can't do.** A message or settings change from an agent that
  names another mode is refused, and nothing is queued or changed. A message
  that names no mode runs in the session's own mode. The lock guards against
  mistakes: an agent can still clear it, but only in the same settings change
  that names the new mode.
- **What you can still do.** Change the mode yourself, with the **Mode** field or a
  [plan board](https://github.com/oar-sh/oar/wiki/The-plan-board#plan-only) button. The board asks
  before a button that leaves *plan*.

A compaction keeps the lock. A turn cut off by a usage limit or a relay
restart goes on in *plan*, except the **Approve plan** turn itself, which
finishes in *agent*.

<a id="agent-tools"></a>

## What a mode changes for agent tools

- **`relay_tool`.** In *ask* and *plan*, every write action of
  [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool#approvals) (`send`,
  `create_session`, `answer_question`, `stop`, `archive`) asks you with a
  question card first. In *agent* and *autopilot* it does not, unless another
  rule of that tool applies. <kbd>Added in 0.9.20</kbd> The agent of a plan-only session
  counts as in *plan* here, also during the one *agent* turn after **Approve
  plan**.
- **A question card that nobody answers.** After the card's timeout, the agent
  is told: "[No user response before timeout — continue according to the current
  relay mode.]" What it does then is up to the agent and the mode's
  instructions. The timeout itself is on the
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user#timeout) page.

<a id="by-provider"></a>

## By provider

Every mode is a request to the agent; some providers also enforce part of it.
The table shows how each provider carries a mode out.

| Provider | *plan* | *ask* | *autopilot* | *agent* |
|---|---|---|---|---|
| GitHub Copilot and OpenAI | Native plan mode, plus a prompt instruction. Anything that is not read-only is refused. | Prompt instruction. Each action that is not read-only asks you first. | Native autopilot mode, plus a prompt instruction. | Normal mode, plus a prompt instruction. |
| Claude | The Agent SDK's plan permission mode. | Added to the system prompt. | Added to the system prompt. | Default behavior. |
| Claude Cloud | No modes. | No modes. | No modes. | The only mode. |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude. | As Claude. | As Claude. | As Claude. |
| Cursor | The SDK's native plan mode. | Instruction in the message text. | Instruction in the message text. | Default, nothing added. |
| Grok | Instruction in the message text. | Instruction in the message text. | Instruction in the message text. | Default, nothing added. |
| OpenAI Image | No effect. | No effect. | No effect. | No effect. |

<a id="copilot-sdk"></a>

### GitHub Copilot and OpenAI

These providers hold the most strictly. Besides the instruction, OAR passes the
mode to the Copilot runtime (*plan* as plan mode, *autopilot* as autopilot
mode, the others as the normal interactive mode) and decides every permission
request itself:

- A request that only reads is approved in every mode.
- In *agent* and *autopilot*, everything else is approved.
- In *plan*, anything else is refused. The agent is told that the conversation
  is in plan mode, that reading is allowed, and that it should describe the
  change instead or ask you to switch to agent mode.
- In *ask*, anything else shows a question card, "Copilot wants to run: ...
  Approve this action?", with **Approve** and **Deny**. You can type a reason
  instead of pressing **Deny**, and the agent receives it. If the card times out
  unanswered, the agent is told that nobody was available.

On these providers a [**Plan ready**](https://github.com/oar-sh/oar/wiki/The-plan-board#recognized) board also comes from a reply in *ask* when
nothing was approved in that turn and the reply reads as a plan.

The permission check follows the mode of the message that opened the running
turn. If you send a message in another mode while that turn is running, the
agent is told the new mode, but approvals and refusals stay on the first mode
until the turn ends. A message across the *plan* boundary waits instead
([below](#changing)).

<a id="claude"></a>

### Claude

- *plan* uses the Agent SDK's own plan permission mode, so the provider
  enforces it. When the agent finishes its plan, the board appears and the
  turn ends for your review. The agent does not roll into implementation.
- *ask* and *autopilot* are sentences added to the system prompt. *agent* adds
  nothing.
- Claude runs every tool without asking you, in all modes. *ask* does not
  turn tool use into approvals; it makes the agent ask questions.
  <kbd>Added in 0.9.22</kbd> The one exception is a call Claude Code marks as
  person-only, such as an `rm -rf` of the working folder: it waits on a
  [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check) card.

A mode change takes effect with the next message that starts a turn. A message
you send into a turn that is still running does not change the mode, whatever
the **Mode** field says; the new mode applies from the turn after. A message across the
*plan* boundary is not sent into the running turn at all
([below](#changing)). The system prompt is
fixed when the session process starts. A change to or from *ask* or *autopilot*
starts a fresh process at once if nothing is running there. While background
tasks or queued follow-ups are alive, the turn runs with the earlier prompt
instead, so *ask* and *autopilot* may take effect only after those finish
(*plan* switches at once either way).

<a id="claude-cloud"></a>

### Claude Cloud

A Claude Cloud chat has no relay modes. The session runs under the cloud's own
permission mode, and the composer's settings have no **Mode** field.

<a id="deepseek"></a>

### DeepSeek

<kbd>Added in 0.9.17</kbd> A DeepSeek chat runs Claude Code on the relay host, so it takes
the mode exactly as a [Claude](#claude) chat does: *plan* is Claude Code's plan
permission mode and ends with the **Plan ready for review** board, *ask* and *autopilot*
are added to the system prompt, and a mode change takes effect at the same
moments.

<a id="cursor"></a>

### Cursor

- *plan* runs the message in the SDK's native plan mode. Every other mode runs
  as the normal agent mode.
- The SDK has no place for standing instructions, so for *ask* and *autopilot*
  OAR puts a line starting `[Relay mode: ...]` in front of your message. It does
  this only when the mode changes. When you move from one of these modes to
  another mode, the next message carries a line that says the earlier mode's
  instructions no longer apply.
- A plan turn shows a **Plan ready** board when the final reply looks like a
  plan.

<a id="grok"></a>

### Grok

Grok has no mode that OAR can set. All three modes other than *agent* work
through a `[Relay mode: ...]` line in front of your message, added when the mode
changes. This includes *plan*: the agent is asked to produce a plan before it
changes code and to outline steps rather than implement. Nothing stops it from
editing files anyway, and OAR approves every permission request Grok makes in
every mode. A plan turn shows a **Plan ready** board when the final reply looks
like a plan.

<a id="openai-image"></a>

### OpenAI Image

An image chat sends your prompt to the OpenAI Images API, which has no
notion of modes. The mode has no effect there.

<a id="changing"></a>

## When the mode changes

A mode applies from the next message on.

<kbd>Added in 0.9.20</kbd> A message whose mode is on the other side of *plan* from the
running turn waits and runs as its own turn once the running one ends: *plan*
on one side, *agent*, *ask* and *autopilot* on the other. Steered in, it
would give a *plan* turn write access halfway through, or take it from a
writing turn. The send button then reads **Queue**, with the tooltip
"Queued behind the running turn: plan mode and the writing modes do not steer
into each other". Messages on the same side steer in as before, on the
providers that [steer](https://github.com/oar-sh/oar/wiki/While-a-turn-runs).

On the providers that add an
instruction when the mode changes (Copilot, Cursor, Grok), the instruction
stays in force until you change the mode again; repeat messages in the same
mode do not carry it again. For a turn that is already running, see the notes
under Claude (which apply to DeepSeek too) and under GitHub Copilot and
OpenAI above. For the
other providers this page does not say.

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/relay-modes/">oar.sh/docs/sessions/relay-modes/</a>. Changes made here are overwritten.</sub>
