<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%8E%8B%E7%BC%A9%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%A3%93%E7%B8%AE%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A model can only read so much at once. In a long conversation the history
fills its context window, and sooner or later something has to give. OAR gives
you two ways out: you can start a fresh conversation that carries a summary
with `/compact`, and some providers shrink their own context automatically.

The context-window display (the **🧠** button) is on
[The context window](https://github.com/oar-sh/oar/wiki/The-context-window); this page only covers
compacting.

<a id="manual"></a>

## `/compact`

Type `/compact` in the [composer](https://github.com/oar-sh/oar/wiki/The-composer#slash) and send it. The command is also offered by
the composer's autocomplete when you type `/`. OAR asks you to confirm
(*Compact this conversation into a new one with carry-over summary?*), then:

1. It creates a **new conversation**, titled like the old one with
   *(compacted)* added, <kbd>Added in 0.9.31</kbd> on the old one's provider, model and
   reasoning effort.
2. It **archives the old conversation**. The old one is kept in full and stays
   readable in the archived list, see
   [Conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive).
3. It opens the new conversation, empty, with the summary waiting. Any other
   browser that has the old conversation open is moved to the new one too.
   <kbd>Added in 0.9.43</kbd> Its links to [Telegram bots](https://github.com/oar-sh/oar/wiki/Telegram-bots#sessions),
   and its place as a bot's default, move to the new one as well.

The summary is put in front of the **first message you send** in the new
conversation: the agent receives it under *[Carry-over context from previous
compacted conversation]*, followed by your text under *[New user request]*.
Your own bubble shows only what you typed. After that first message the
summary is used up; later turns carry whatever the agent itself keeps in its
history.

`/compact` takes no instruction. It only works as the whole message, without
attachments, in a conversation that is not archived. If you add text after it,
the message is not treated as a command and goes to the agent as ordinary
text. OAR does not wait for a running turn or stop it, so send `/compact` when
the agent is idle.

> [!NOTE]
> **The new conversation is a fresh start**
>
> Only the title and the summary are copied, <kbd>Added in 0.9.31</kbd> and the provider,
> model and reasoning effort are the old conversation's. The new conversation
> does not continue the old agent session, so the agent has no memory of the old
> conversation beyond the summary. Nothing in the app links the two
> conversations; to find the old one, look in the archived list. The folder is
> not copied.
> [Pinned messages](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#pins) are not copied either.

<a id="refused"></a>

### When `/compact` is refused <kbd>Added in 0.9.31</kbd>

The new conversation needs its provider to be able to take a new chat now. When
it cannot, `/compact` is refused before anything happens: no conversation is
created, the old one is not archived, and `/compact` stays in the composer. A
notice says why and where to fix it, for example *Copilot is switched off on
this relay, so this chat was not compacted. Nothing was changed. Switch it on in
Settings → Providers → Copilot.* That happens when:

- the provider is switched off, or has no key or login on the relay (see
  [A provider that is switched off](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#switched-off));
- a Claude API chat has reached this month's cap: [move the chat to the
  Claude subscription](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) first, or
  raise [the cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap);
- a Claude Cloud chat names no repository.

Nothing moves the chat to another provider instead. Switch the provider on, or
start a new conversation on another one.

<a id="claude-cloud"></a>

### Claude Cloud <kbd>Added in 0.9.31</kbd>

Compacting a [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud) chat starts a new
cloud session on the same repository and branch. The summary names the branches
the old session pushed, so the new session can check them out.

<a id="summary"></a>

### What the summary holds

The summary is built from the old conversation's text messages, without asking
a model to write it:

- the conversation title;
- up to 16 messages, yours and the agent's, oldest first, each reduced to one
  line and cut to 260 characters;
- at most 3,500 characters in all, so a long summary loses its end.

The 16 are chosen from the **24 most recent** messages, and the oldest of
those come first. In a conversation with more than 24 messages, the newest 8
are therefore left out of the summary. Messages without text use up a place
but add nothing.

Nothing else travels: no tool output, files, images, thinking or the agent's
plans. If the old conversation had no text, the summary says so. The new
conversation gets a rough reminder of the topic, not a faithful record. Tell
the agent again in your first message anything important, in particular the
latest steps.

<a id="automatic"></a>

## Automatic compaction

Some providers compact a long conversation on their own, in place. The
conversation stays the same one, with the same agent session; the provider
replaces older history with a shorter version when the window nears its limit.
No confirmation is asked.

| Provider | When it compacts |
|---|---|
| Claude | When the context reaches the **auto-compact window**, see below. By default that is close to the model's own limit (around 967k tokens on a 1M-context model), so long conversations rarely get there. |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude, at the **auto-compact window**. Left at **Auto**, a DeepSeek chat compacts at 400k tokens, well below the models' 1M window. |
| GitHub Copilot and OpenAI | In the background at 80% of the context window, and as a blocking compaction at 95%. |

While it runs, a message you send is held in the queue (the send button reads
[**Queue**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#held)) and goes in once the compaction has ended.

<a id="indicator"></a>

### What you see

On Claude, DeepSeek and Claude Cloud, the [transcript](https://github.com/oar-sh/oar/wiki/Reading-the-transcript) shows a compaction as a full-width
line, and the same point appears as a dot beside the scrollbar:

- <kbd>Added in 0.9.8</kbd> While it runs (Claude and DeepSeek only), the line reads *Compacting context…* above the running turn,
  and the turn's bubble says *Compacting the conversation…*.
- When it ends, the same line becomes *Context compacted · 120k → 40k tokens*
  with the real numbers. If only the earlier size is known, it reads *Context
  compacted · was 120k tokens*.
- A compaction that ends without a result leaves no line.

On Claude Cloud the line appears only when the compaction has ended, and shows
what the session reports.

On GitHub Copilot and OpenAI the progress shows as activity
lines in the running turn instead: *Compacting the conversation context…*,
then *Context compacted (removed 12 messages, 30k tokens)* with the real
numbers, or *Context compaction failed: reason*.

<a id="window"></a>

## The auto-compact window

On Claude and DeepSeek, you can choose how much context a conversation may
collect before it compacts. Smaller windows compact sooner and keep each turn cheaper. The
setting belongs to the conversation.

Open the conversation's [**🧠** context button](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) and move the [**Auto-compact
window** slider](https://github.com/oar-sh/oar/wiki/The-context-window#slider). It has seven stops:

| Stop | Meaning |
|---|---|
| Auto | The default. Claude Code chooses a window suited to the model. On DeepSeek, Auto means 400k: the relay sets that window unless you choose another stop. |
| 100k, 150k, 200k, 300k, 500k, 1M | The conversation compacts when its context reaches this many tokens. |

Things to know:

- **The smallest window is 100k.** Claude Code ignores anything lower and
  falls back to its own default, so the slider does not offer it.
- **The window cannot exceed the model's own limit.** A 1M window on a model
  with a smaller context window has no effect beyond that smaller limit.
- **The slider saves when you close the modal.** Moving it only changes the
  label and the notes under it.
- **A running session restarts once to apply it.** Claude Code reads the
  window only when it starts. Before your next message OAR restarts the agent
  process, when nothing is running in it, and the reply says so: *Restarted
  the session to apply the compaction window (Auto → 100k)*. The note under
  the slider tells you what the change waits for: *Applies after the current
  turn.*, *Applies when background work has finished.* or *Applies on the next
  message (the session restarts once).*
- **A window below what the conversation already uses compacts it at once.**
  The slider warns you: *The conversation will be compacted on the next
  message.*
- **The line under the slider shows the window in force** and where it came
  from: your setting, the model default or the environment. It fills in after
  the conversation's first turn.

The environment variable [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://github.com/oar-sh/oar/wiki/Claude#environment) can also set the
window. When Claude Code reports that it took the window from there, the line
under the slider reads *from CLAUDE_CODE_AUTO_COMPACT_WINDOW*.
Where sessions run under tmux (Linux and macOS), setting the variable for the
relay does not hand it on to Claude Code: see
[which variables reach the agents](https://github.com/oar-sh/oar/wiki/Environment-variables#workers).

<a id="kept"></a>

## What is lost and what is kept

| | `/compact` | Automatic compaction |
|---|---|---|
| Conversation | A new one; the old one is archived whole. | The same one. |
| Transcript | The old transcript stays in the archived conversation; the new one starts empty. | Unchanged. Every message stays in the transcript, with the compaction line where it happened (Claude, DeepSeek, Claude Cloud). |
| What the agent knows | The summary only: a few messages from the recent past, at most 3,500 characters. | A shorter version of its history, written by the provider. |
| Pinned messages | Stay with the old conversation. | Stay. |
| Provider, model, folder | <kbd>Added in 0.9.31</kbd> Provider, model and effort kept; the folder is not copied. | Unchanged. |

<a id="by-provider"></a>

## By provider

| | `/compact` | Automatic compaction |
|---|---|---|
| GitHub Copilot and OpenAI | Yes | Yes, at 80% and 95% of the window. Activity lines show it. |
| Claude | Yes | Yes. Auto-compact window, transcript line, dot beside the scrollbar. |
| DeepSeek <kbd>Added in 0.9.17</kbd> | Yes | As Claude; the window is 400k unless you choose another one. |
| Claude Cloud | Yes | The transcript line, when the session reports a compaction; no window setting. |
| Cursor | Yes | OAR sets and shows nothing; no window setting. |
| Grok | Yes | OAR sets and shows nothing; no window setting. |

`/compact` works the same everywhere because it never uses a provider's own
compaction: it only starts a new conversation. "OAR sets and shows nothing"
means OAR neither triggers a compaction nor marks one in the transcript; the
provider's own agent may still manage its context.

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/compacting/">oar.sh/docs/sessions/compacting/</a>. Changes made here are overwritten.</sub>
