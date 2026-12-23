<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%AA%AD%E3%82%80-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%98%85%E8%AF%BB%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BD%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The transcript is the scrolling part of a conversation: everything you and the
agent said, in order. This page covers how it is laid out and how you get
around in it when it is long: scrolling, search, pinned messages and links that
open a conversation.

<a id="layout"></a>

## What the transcript shows

Rows run from the oldest loaded message at the top to the newest at the bottom.

- **Your messages** are labelled **You**.
- **Replies** carry no name. Their label shows the model, the reasoning effort
  when there is one, the relay mode and the time (see [Labels](#labels)).
- **Tool activity, thoughts and [sub-agents](https://github.com/oar-sh/oar/wiki/Sub-agents)** sit inside the reply they belong
  to. See [While a turn runs](https://github.com/oar-sh/oar/wiki/While-a-turn-runs).
- **Event rows** are the compact rows tagged **relay event**. See
  [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions#rows).
- **Agent notes** from other sessions are folded into one row; the reply to
  them shows as usual. See [Agent notes](https://github.com/oar-sh/oar/wiki/Messages-between-agents#fold).
- **Day separators** are a full-width line with the date, at the top of the
  transcript and again each time the local day changes. The label reads
  `Today`, `Yesterday`, then a date such as `Mon, 18 Aug`, with the year added
  for earlier years.
- **A compaction marker** is a full-width line where a Claude or DeepSeek session compacted
  its context, for example `Context compacted · 410k → 38k tokens`. When the
  size afterwards is not known it reads `Context compacted · was 410k tokens`.
  While the compaction runs it reads `Compacting context…`. See
  [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation).

Day separators and compaction markers also appear as small dots beside the
scrollbar, at their place in the conversation. Hover a dot to see its label.
The dots cover the messages that are loaded; a conversation with neither
kind of line has none. <kbd>Added in 0.9.35</kbd> Each message you sent gets a dark green
dot there too; hovering it shows how the message starts, and messages close
together share one dot. The dots move while a reply is being written, not
only when the turn ends.

<a id="older"></a>

### Older messages

A conversation opens on its newest 20 messages. Scroll up and the next 20
older ones load by themselves just before you reach the top, and the view stays
on the message you were reading. A **Load older messages** button at the top
does the same when you click it.

<kbd>Added in 0.9.12</kbd> The relay reads only the page you ask for from its database, so
opening a conversation and paging back take as long in a conversation of a few
thousand messages as in a short one.

<a id="scrolling"></a>

## Scrolling

<kbd>Added in 0.9.11</kbd> The transcript moves by itself in two cases only: while you are
at its end, and right after you sent a message yourself. Anywhere else it stays
exactly where you are reading, whatever lands below: a reply, a relay event,
another agent's note, a question, an approval or a plan board. The
[**⌄** button](#jump) tells you that something arrived.

**Jump to the end when I send a message** in
[**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings#general) decides the second
case. It is on by default and saved in the browser. Switched off, your own
message leaves you where you are as well.

<a id="jump"></a>

### Jump to the latest message <kbd>Added in 0.9.10</kbd>

A round **⌄** button fades in above the composer once you are about a screen
above the end, or as soon as something new lands below you. Once it shows, it
stays until you are back at the end.

| The button | Means |
|---|---|
| Plain | You are far from the end; nothing new arrived since you scrolled away. |
| Blue with a count | <kbd>Added in 0.9.11</kbd> That many rows arrived below since you scrolled away, up to `99+`. An agent's note and the reply to it count as two rows. |
| Blue with a dot | <kbd>Added in 0.9.11</kbd> A reply below is still being written, so there is no new row to count yet. |
| Amber with **?** | <kbd>Added in 0.9.11</kbd> A question or an approval below waits for your answer. |

Screen readers announce the button as *Jump to the latest message*, with the
count added when there is one, and hear *New messages below.* or *A question
is waiting for your answer below.* when that changes.

- A click scrolls to the end, smoothly when you are up to three screens away
  and at once when you are further away (and at once if your system asks for
  reduced motion). The transcript then follows new rows again.
- If you reached an old message from a search result or a pin, the newest
  messages are not loaded yet. The button then loads the end of the
  conversation first. See [Reading far up](#far-up).
- A click also switches off a followed section of a running reply (see
  [Following a section](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#follow)).

<a id="position"></a>

### Reload, switching, rotating

<kbd>Added in 0.9.12</kbd> The browser remembers, per conversation, the message you were
reading, or that you were at the end.

- **Switching back** to a conversation you viewed in this tab draws it at once
  as you left it: at the same message, with the older messages you had loaded,
  and with what was written meanwhile. The relay's fresh copy is merged in when
  it arrives. At the end, it opens at the end. The page keeps this for the
  last eight conversations, up to **Messages kept per conversation for
  switching back** around your place (200 by default; see
  [Settings](https://github.com/oar-sh/oar/wiki/Settings#general)).
- **A reload** brings the last conversation you had open back, opened at the
  message you were reading with the messages around it. The rest loads as you
  scroll, up or down.
- **Turning a phone**, opening the keyboard or resizing the window keeps the
  message you were reading in place, and keeps you at the end if you were
  there.

<kbd>Added in 0.9.11</kbd> The text you are reading also keeps its place when the reply you
are in the middle of finishes, and when the conversation reloads.
<kbd>Added in 0.9.12</kbd> Pictures above your place that load late no longer push it
down, also in a browser without scroll anchoring such as Safari. The
transcript holds your place while they load, and lets go as soon as you
scroll.

<a id="far-up"></a>

### Reading far up <kbd>Added in 0.9.12</kbd>

A conversation opened at a pin, at a search result, or after a reload at the
place you were reading, shows the messages around that place, not those at
the end. While you read there:

- A message or reply that arrives is not put under what is loaded. It waits,
  and the [**⌄** button](#jump) counts it.
- Scrolling down loads every message in between, in order, and the waiting
  ones after them. A reply still being written shows once you are there.
- **⌄** loads the end and takes you there.
- A message you send from there loads the end and takes you to it, where your
  message, its reply and everything in between show. This happens even when
  **Jump to the end when I send a message** is off.

The view is not replaced by the newest messages when the page refreshes, until
you reach the end in one of these ways.

<a id="search"></a>

## Search

**🔍 Search messages** in the conversation header (<kbd>Added in 0.9.21</kbd> in the **︙**
menu when the header has no room for it) opens a search over the text of
messages. <kbd>Added in 0.9.44</kbd> Two tabs above its field pick what it covers:

- **This conversation**: the conversation that is open.
- **Whole relay**: all your conversations, archived ones included.

The tab you used last is remembered in this browser. With no conversation
open, the search covers the whole relay. Before 0.9.44 the search always
covered all conversations, and there was no search inside a single one.

- Type at least 2 characters. Results appear after a short pause, or at once
  with Enter. The box says *Type at least 2 characters to search message
  history.* until then.
- The search reads the text of messages, not conversation titles. Deleted
  conversations are not searched. What to type is [below](#search-words).
- The best matches come first; <kbd>Added in 0.9.44</kbd> among equally good ones, the
  newest message comes first.
- Each result shows the conversation title, the role (`user` or `assistant`),
  the time and a snippet with the words found marked. Results load 40 at a
  time; scroll the list for more.
- A click closes the search, opens that conversation around the message, and
  scrolls to it with a short highlight. A message inside a folded agent
  exchange opens the row first.
- Escape or the close button hides the search and keeps your query and results
  for the next time you open it. The clear button empties them.
- <kbd>Added in 0.9.44</kbd> A new search no longer waits for one that is still running,
  and the search is faster on a large relay.
- <kbd>Added in 0.9.44</kbd> The search stays open when the page reconnects: it keeps
  what you typed and searches again. Before, a reconnect closed it and
  dropped your text. A field you empty shows the hint again, not the last
  results.

<a id="search-words"></a>

### Words and phrases

Every word you type must appear in a message, anywhere and in any order. Up
to 12 words count.

- <kbd>Added in 0.9.44</kbd> Text in "double quotes" is an exact phrase: those words next
  to each other, in that order, like `"target language"`. Words and phrases
  mix: `German "target language"`.
- There is no OR: to find either of two words, search for one, then the
  other. <kbd>Added in 0.9.44</kbd> `OR`, `NOT` and `NEAR` are plain words.
- A word matches the start of a word: `deploy` finds *deployment*, and `lang`
  finds *language* but not *metalanguage*. <kbd>Added in 0.9.44</kbd> A phrase's words are
  whole words, except the last one while the closing quote is still missing:
  that one matches the start of a word.
- Case, umlauts and accents do not matter: `schon` also finds *schön*.
  <kbd>Added in 0.9.44</kbd> Punctuation between a phrase's words does not count.

To find a conversation by its title, use the filter above the list. See
[The conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#find).

<a id="pins"></a>

## Pinned messages <kbd>Added in 0.9.9</kbd>

A pin is a bookmark on a message in a long conversation.

- Hover a message, or tap it on a phone, to show **Pin** next to **Hide**. A
  pinned message is marked *📍 Pinned* and offers **Unpin**.
- Once a conversation has pins, a **📍** button with their count appears in its
  header. It opens **📍 Pinned messages**: the pins in conversation order, each
  with who wrote it (**You** or **Agent**), the time and a short preview.
  <kbd>Added in 0.9.21</kbd> When the header has no room for the button, the same list is
  **📍 Pinned messages** in the [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons).
- A click on a row closes the list and scrolls to the message, also when it is
  far up in the history. If the message is gone, a note says *That message is no
  longer in this conversation.* **🗑** in a row unpins it.
- A conversation holds at most 100 pins. At the limit, **Pin** answers *This
  conversation already has 100 pinned messages. Unpin one first.*
- Pins are kept on the relay, so every device that has the conversation open
  shows them at once. The shared view does not show them.
- A conversation continued with `/compact` starts without pins; they stay with
  the archived original. See
  [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation).

Queued messages and the message of the running turn have no **Pin** button until
they are settled.

<a id="actions"></a>

## Buttons on a message

A message has no menu. These are all the buttons it can carry:

| Button | Where | What it does |
|---|---|---|
| **Pin** / **Unpin** | Next to **Hide**, on hover or tap | Bookmarks the message. |
| **Hide** / **Unhide** | Next to **Pin** | Keeps the message out of the [shared view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#hide); you still see it, marked *Hidden from shared viewers*. |
| **Cancel** | On a queued message | Takes it out of the queue before it is picked up. |
| **Stop** | On the running reply | [Stops the turn](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stop). |
| **Resend** | On a steered message that a Stop cut off | Sends it again as a new turn; it then reads **Resent** on every device. |
| **Retry** | On a note saying a worker could not be started, once the relay has stopped trying | Starts the conversation's worker again. |

Code blocks in a reply carry their own copy button. There is no button to copy
a whole message or to quote one into your next reply.

<a id="labels"></a>

## Labels, times and usage

The line under a message shows the time. Today it is the time of day; on an
earlier day it is the date and the time. The format follows your browser's
language.

Your messages show **You** and the relay mode. A reply's line adds, in this
order, where they apply:

- the model, and the reasoning effort when it is not *none*,
- the [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes), such as *agent*,
- *auto* when OAR chose the model,
- *background continuation* when the agent carried on by itself after a
  [background task](https://github.com/oar-sh/oar/wiki/Background-tasks#finish),
- *ran on* a provider, when the turn ran on another provider than the
  conversation's,
- a usage figure.

Only GitHub Copilot turns carry a usage figure: the credits the turn used
(for example `+1`), the share of the month it used in brackets, and `month 62.4% left`
when the plan figure is known, with *stale* when that figure is old. See
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot).

<a id="links"></a>

## Links that open a conversation

Two addresses open one conversation when the app loads:

- `?conv=<id>` is the address of the open conversation. <kbd>Added in 0.9.21</kbd> The
  address bar shows it for every conversation you open, so a reload opens the
  same conversation and back and forward walk through the ones you opened
  ([Back and forward](https://github.com/oar-sh/oar/wiki/Back-and-forward)). The origin badge on
  an agent's note links to it when the note came from a paired relay.
- `?push_conv=<id>` is what a tap on a [push notification](https://github.com/oar-sh/oar/wiki/Push-notifications#tapping) opens.

The app reads `?push_conv=<id>` once and turns it into `?conv=<id>`. Before
0.9.21 it removed both from the address bar, so a reload did not open that
conversation again.

<a id="text-size"></a>

## Text size

The transcript follows the **Text scaling** setting (see [Zoom](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#text-size)), from 50% to 150%. <kbd>Added in 0.9.21</kbd> It
zooms the whole interface, not only the text. Ctrl (or
Cmd) with the mouse wheel and a two-finger pinch change it too. See
[Settings](https://github.com/oar-sh/oar/wiki/Settings#appearance).

<a id="by-provider"></a>

## By provider

The transcript works the same for every provider. Only the usage figure under
a reply differs (see [Labels, times and usage](#labels)); context compaction
markers come from Claude and DeepSeek sessions.

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/transcript/">oar.sh/docs/conversation/transcript/</a>. Changes made here are overwritten.</sub>
