<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Nachrichten-zwischen-Agents-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Mensajes-entre-agentes-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Messages-entre-agents-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E9%96%93%E3%81%AE%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%B9%8B%E9%97%B4%E7%9A%84%E6%B6%88%E6%81%AF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E4%B9%8B%E9%96%93%E7%9A%84%E8%A8%8A%E6%81%AF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

When an agent prompts another session, either on the same relay or on a [paired
relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing), the message lands in that session as a prompt like any other. This page
shows how you tell it from your own messages, how the exchange is folded so
it does not crowd the transcript, and what happens with the reply.

How an agent sends such a prompt is described under
[agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions) (sessions on this
relay) and [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool) (the
tool, and sessions on paired relays).

<a id="badge"></a>

## Where a prompt came from

A prompt that an agent sent carries a badge above its text, so you can tell it
from a message of your own.

| Sent by | The badge reads |
|---|---|
| An agent on a paired relay | `↗ from relay-name · “session title” · model` |
| An agent on this relay | `via agent · “session title” · model` |

The session title is the one of the conversation the agent runs in. Parts the
relay does not know are left out. Hover the badge for a sentence that says
who sent it.

- **From a paired relay**, the badge is a link to the sending session on that
  relay, when the relay's address is known. It opens in a new tab.
- **From this relay**, the badge opens the conversation the agent runs in,
  as long as that conversation is still in your list. It shows that
  conversation's current title. If it is gone, the badge stays as plain text.
- **In a [shared read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer)**, the badge is plain text and does not link.

<a id="started"></a>

### Sessions an agent started

A session that an agent created carries a marker too:

- **From this relay:** **via agent · “title”** under the title in the
  header. Clicking it opens the conversation of the agent that started it.
  <kbd>Added in 0.9.21</kbd> In the conversation list, the row's
  [**ⓘ**](https://github.com/oar-sh/oar/wiki/The-conversation-list#info) menu says *Started by an
  agent in “title”*.
- **From a paired relay:** the row's **ⓘ** menu says *Started by an agent on
  relay “relay-name”*; before 0.9.21 the row showed **↗ relay-name**. The
  header shows no marker for these.

<a id="fold"></a>

## The folded note <kbd>Added in 0.9.10</kbd>

An agent's prompt is folded into one row, so a session that other agents talk
to a lot stays readable:

```text
note from build-box · report builder · answered below
```

The row names the sender, the session it came from, how the turn stands and
the time of the prompt. For an agent on this relay the sender is the name of
this relay (`this relay` if it has none); the session is the current title of
the conversation the agent runs in. On a phone the row looks the same.

<kbd>Added in 0.9.11</kbd> Only the note itself folds. The session's reply to it always
shows, like a reply to you, because it may hold a line for you; so do the
running turn and every card of that turn. In 0.9.10 the reply was folded into
the row as well.

| Status | Meaning |
|---|---|
| `working…` | The turn is still running. |
| `answered below` | The session answered; the reply follows the row. |
| `failed` | The turn ended with an error. |
| `stopped` | The turn was stopped. |
| `no reply yet` | No turn is running for the prompt and none has answered, for example while it is queued or after it was cancelled. |

Click the row to open the note, with its badge, as it would look unfolded.
Click again to fold it. Only the transcript is shown differently; nothing is
deleted. A jump to the note, from search, a pin or an image's parent, opens
the row.

The [**⌄** button](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#jump) counts the note and its reply as two rows.

<a id="working"></a>

### While the turn works

A note that is still being worked on is open, so you can read along. When the
turn is answered, failed or stopped, the row folds by itself. If you opened or
folded the row yourself, it stays as you left it, also when the transcript is
drawn again or you leave the conversation and come back. A reload of the page
resets this.

<a id="never-folded"></a>

### What is never folded

Nothing addressed to you is folded away: your own messages, the replies to
them and the replies to agents' notes always show. An agent's prompt that was
steered into a running turn is not folded either; it shows as part of that
turn. A turn you steered one of your messages into folds its note like any
other, since nothing of yours is behind the row.

<a id="reply"></a>

## How the reply goes back

You do not reply to the agent. The session works on the prompt like on any
other, and its reply is handed back to the agent that asked, which waits for
it with `send` or `wait`, or reads it later. The session's agent is told so,
and is told where the prompt came from, so it ends with the result the other
agent needs.

The receiving agent also sees a line at the start of the prompt that says
another agent is talking to it:

```text
[Remote prompt from an agent on relay "build-box" · session "nightly digest" · claude-sonnet-5 · acting for the user]
```

The line is part of what the agent reads. The conversation does not show it
on the message, because the badge carries the same facts.

<a id="questions"></a>

## Questions

If the session asks a question while it works on an agent's prompt, the
[question card](https://github.com/oar-sh/oar/wiki/Question-cards) waits in that session, like any other. You can answer it there.
The agent that asked also learns about the question, and a paired agent with
the **Full** level, or an agent on this relay, can answer it with
[`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool#answer-question).
Agents are told to ask you first, unless you told them to decide for
themselves. An agent cannot answer a question of its own session. The approval card for a
call that a session's agent makes to another relay is always yours to answer.

<a id="notifications"></a>

## Notifications

A turn that an agent started sends no "reply ready" and no "failed"
[notification](https://github.com/oar-sh/oar/wiki/Push-notifications#events): the agent is the one waiting for the reply, and it reports to
you itself. Question notifications are unchanged, so a question that waits for
an answer still reaches you.

<a id="switching-off"></a>

## Switching it off

**Accept prompts from other relays' agents** under [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings#relays)
switches off the incoming prompts from paired relays. It does not apply to
agents on this relay; those are governed by the switch described under
[agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#setup).

<a id="by-provider"></a>

## By provider

Nothing here depends on the provider of the session that receives the prompt.
The badge, the note row and the notifications work the same for every
provider.

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/agent-notes/">oar.sh/docs/agents-together/agent-notes/</a>. Changes made here are overwritten.</sub>
