<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The sidebar lists every conversation on the relay, newest activity first. A
row tells you what the conversation is called, which provider runs it and
whether it needs you. From the row you open a conversation, stop it, tidy it
away with **Archive**, or remove it with **Delete**.

<a id="row"></a>

## What a row shows

| Part | What it tells you |
|---|---|
| Title | The conversation's title. Its colour is the state of its session: see [Title colours](#colours). |
| Date and count | When the conversation last changed (the time today, the date and time for an earlier day), and how many messages it has (`1 msg`, `12 msgs`). |
| Provider | [Copilot, OpenAI, Claude, Cursor, Grok or DeepSeek](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance). A Claude Cloud conversation reads **☁ Claude Cloud**. An OpenAI Image conversation reads OpenAI. A conversation whose provider is not known yet carries no label. |
| **N open** | The conversation has N [question cards](https://github.com/oar-sh/oar/wiki/Question-cards) that wait for an answer. |
| **ⓘ** | <kbd>Added in 0.9.21</kbd> An agent started this conversation, another conversation watches it, or a schedule fires into it. See [The ⓘ button](#info). |
| **›** and a pill such as `3 · 1 running` | <kbd>Added in 0.9.11</kbd> The row heads a group of sessions. See [Session groups](https://github.com/oar-sh/oar/wiki/Session-groups#look). |

The list is ordered by the time of the last change, newest first. Archiving
and unarchiving count as a change. Sessions that an agent started sit
indented under the session that started them, in a
[group](https://github.com/oar-sh/oar/wiki/Session-groups) that moves as one. The
relay sends the list in pages of 40: the next page loads as you scroll down.
The conversation you have open is highlighted.

<a id="info"></a>

### The ⓘ button <kbd>Added in 0.9.21</kbd>

A row has one **ⓘ** in its second line when an agent started the
conversation, when another conversation watches it, or when a schedule fires
into it. Its tooltip names which, for example *Details: started by an agent,
watched*. A click opens a menu with one line for each:

| Line | What it means |
|---|---|
| *Started by an agent in “title”* | An agent in the conversation `title` on this relay started this one. The line opens that conversation while it is still in your list. See [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#what-you-see). |
| *Started by an agent on relay “name”* | An agent on the paired relay `name` started it. The line opens the agent's session there. See [Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#what-you-see). |
| *Watched by …* | Another conversation watches this one by name. See [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions#badge). |
| *Scheduled · next …* | A schedule fires into this conversation, with the next time. See [Scheduled prompts](https://github.com/oar-sh/oar/wiki/Scheduled-prompts#see). |

A member of a [group](https://github.com/oar-sh/oar/wiki/Session-groups) under the session that
started it leaves the first line out: the group already says it. Before
0.9.21 the row showed **via agent · "title"**, **↗ name**, **watched** and
**scheduled** as separate labels.

<a id="colours"></a>

### Title colours

The title colour follows the conversation's session:

| Colour | State |
|---|---|
| Plain text | *Offline*: no session process is running. The conversation is at rest. |
| Bright green | *Ready* and working: the session process runs a turn or background work. |
| Darker green | *Ready* and idle: the session process is running and waits for a message. In the light theme a muted green. |
| Red | *Question*: the session waits for input, such as an answer to a question card. |
| Amber | *Error*: the session reported a problem. |

<kbd>Added in 0.9.12</kbd> The open conversation's title in the header follows the same rule. Before 0.9.12, every ready session's title was the same green and a working one had animated dots after it.

<a id="find"></a>

## Finding a conversation

- **Filter conversations…** above the list matches titles and ignores case.
  While a filter is active the list also loads the older pages, so it
  searches every conversation, not only the ones already loaded. **×** or
  Escape clears it.
- <kbd>Added in 0.9.27</kbd> **🔥** left of the filter shows only the active sessions:
  those working (a turn running or queued, or background work), those active
  within the window (a turn ended or streamed), and those with a card
  waiting for you (a question, a Safety check, a plan card, a relay ask).
  <kbd>Added in 0.9.32</kbd> While 🔥 is on, a slider under the filter sets the window:
  1, 2, 5, 10, 15 or 30 minutes, or 1, 2, 4, 8, 12 or 24 hours. It starts at
  5 minutes, the window before 0.9.32, and is kept per browser. Working and
  waiting sessions show whatever it is set to. The button counts the rows it
  shows, and its tooltip names the window. It combines with the title filter
  and keeps matching sessions under their group's head, and whether it is on
  is remembered per browser. The list follows along: sessions come in as
  they start or ask, and drop out once their last activity is older than the
  window. With nothing active the list says **Nothing active right now**,
  with **Show all sessions** to turn 🔥 off. Older pages load only as far as
  needed to find every active session; with a wide window, that can be many
  pages. Archived sessions never show; in the archived view 🔥 is off.
- **🔍** in the conversation header [searches](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#search) the text of messages,
  <kbd>Added in 0.9.44</kbd> in the open conversation (**This conversation**) or across
  all conversations, archived ones included (**Whole relay**). Before 0.9.44
  it always searched all conversations. <kbd>Added in 0.9.21</kbd> When the header has
  no room for it, it is **🔍 Search messages** in the **︙** menu. It needs at least 2 characters.
  <kbd>Added in 0.9.45</kbd> A search that runs past 20 seconds is stopped with *Search
  took longer than 20 s and was stopped. Try more specific words.* Searches
  run one at a time, in order.
- The **🗄️** button next to the filter switches the list to the archived
  conversations. A banner, **Archived conversations**, says so; **Back to the
  list** returns. The filter works in both views.
- <kbd>Added in 0.9.21</kbd> While the list has [groups](https://github.com/oar-sh/oar/wiki/Session-groups),
  the same row has a fold-all button: **➖** folds every group, **➕** opens
  them all again. See [Fold all](https://github.com/oar-sh/oar/wiki/Session-groups#fold-all).

<a id="menu"></a>

## The row's menu

Right-click a row, or press and hold it on a phone, to open its menu. You can
use these entries without opening the conversation first.

<kbd>Added in 0.9.11</kbd> On a phone the menu opens when your finger lifts. A press that
moves drags the row instead (see [Moving rows](https://github.com/oar-sh/oar/wiki/Session-groups#moving)). Where rows cannot move,
in the archived view, while a filter is active and on a group's own name line,
the menu opens while you still hold.

| Entry | What it does |
|---|---|
| **Open** | Opens the conversation. |
| **Edit title** | Opens the conversation and puts its title in edit mode. |
| **Stop turn** | Stops the running turn after a confirmation. Greyed out when no turn runs. |
| **Kill session** | Stops the conversation's [session process](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#kill) after a confirmation. Greyed out when it has none. |
| **Add to group…**, or **Move to another group…** and **Remove from group** | Puts the session into a [group](https://github.com/oar-sh/oar/wiki/Session-groups#menu), moves it or takes it out. A member also has **Move up** and **Move down**, and a group's head row has the [group's own entries](https://github.com/oar-sh/oar/wiki/Session-groups#head-menu). |
| **Link to bot**, **Make default for bot**, **Unlink from bot** | <kbd>Added in 0.9.42</kbd> Links the session to a [Telegram bot](https://github.com/oar-sh/oar/wiki/Telegram-bots#sessions), makes it the bot's default or unlinks it; the menu says which session is a bot's default. With several bots one entry, **Telegram bots…**, lists them. |
| **Archive** or **Unarchive** | See below. |
| **Delete** | See below. Shown in red. |

Arrow keys move through the menu, Escape or a click elsewhere closes it.

<a id="archive"></a>

## Archive and unarchive

Archiving takes a conversation out of the list without deleting anything. Use
it for conversations you are done with but may want to read again.

Start it with the **🗄️** button on the row (it shows while the pointer is over
the row), **Archive** in the row's menu, or **🗄️ Archive conversation** in the
conversation's [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu). In the archived view the same places say
**Unarchive**, with **📂** on the row.

What archiving does:

- The conversation leaves the list and appears under **🗄️**. Its history,
  title and settings stay.
- Its session process is stopped, and nothing starts it again while it is
  archived. A process that another live conversation still uses stays, and so
  does the Copilot process of an imported session the relay never ran.
- Watching ends: subscriptions of the archived conversation, and ones that
  watch it, end. See [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions).
- A Claude Cloud conversation's session at Anthropic is archived with it, and
  brought back by **Unarchive**.
- <kbd>Added in 0.9.29</kbd> Its queued messages are cancelled: a scheduled prompt, an
  event or a follow-up that was waiting for it, and a follow-up held at the
  [usage limit](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached), so none of them starts the
  archived conversation again. One note in the chat says what was cancelled.
  **Unarchive** does not bring them back; send them again.
- <kbd>Added in 0.9.44</kbd> Its unanswered asks are kept, unless you withdraw them when
  archiving asks. They leave the Inbox and its count, can still be answered,
  and come back to the Inbox with **Unarchive**. See [Cards of archived
  sessions](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#archived). Before 0.9.44
  archiving ended them.

What it does not do: it deletes no history and no files, and the provider's
own session record stays.

An archived conversation can be read, but its composer is disabled: *This
conversation is archived. Unarchive it to continue.* A message that reaches it
anyway, such as one from an agent on a paired relay, unarchives it.

<a id="archive-confirm"></a>

### The confirmation

<kbd>Added in 0.9.10</kbd> Archiving a conversation whose session process is still running (green in the
list, idle or working) asks first, because archiving stops the process:

```text
Archive this session? Its process is still active.
```

**Archive** goes on; **Cancel** or Escape keeps the conversation. A
conversation with no running process archives at once, <kbd>Added in 0.9.44</kbd> unless
it has unanswered asks.

<kbd>Added in 0.9.44</kbd> When the conversation has unanswered asks, **Archive** asks
first what becomes of them: keep them, withdraw them (they close, and nobody
is told), or cancel, which archives nothing. See [Cards of archived
sessions](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#archived).

A conversation that is still working is not archived. If a turn is running
(this includes a turn that waits on a question card or an approval), the
question reads *Archive this session? It is still working on a reply.* Even if
you confirm, the relay refuses with a notice and does not archive later. The
same happens while background tasks of the conversation run. Stop the turn or the tasks first, or use
**Kill session**, then archive. If the session process cannot be stopped,
nothing is archived; see [When the session will not stop](#stop-failed).

<a id="delete"></a>

## Delete

**🗑** on the row, or **Delete** in the row's menu, removes a conversation for
good. The browser asks *Delete this conversation?* and nothing is removed
before you confirm.

Delete removes:

- the conversation, its messages, its question cards and plan boards, and its
  [preview](https://github.com/oar-sh/oar/wiki/Previews) cards;
- files you [attached](https://github.com/oar-sh/oar/wiki/The-composer#attachments) that no other conversation uses, and images the agent
  generated for it;
- the conversation's session process, which is stopped first;
- the provider's own session record, where there is one: see
  [By provider](#by-provider).

None of this can be undone. Deleting is also not archiving: use
[Archive](#archive) if you may want the conversation back.

A conversation that is still working is not deleted, and a notice says why:
a turn is running, or background tasks are. Stop the turn, stop the tasks in
the [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel), or use **Kill session** for a task without a **Stop** button,
then delete. If the session process cannot be stopped, nothing is deleted and
the notice asks you to try again; see [When the session will not stop](#stop-failed).

A deleted conversation does not come back from the host's Copilot sessions
the next time the relay starts.

<a id="stop-failed"></a>

### When the session will not stop

Archive and delete stop the conversation's session process first. When a
process of it still runs after the relay has stopped it, nothing is changed,
and the notice says so:

```text
Couldn't stop this conversation's session, so it was not archived. Try again in a moment.
Couldn't stop this conversation's session, so nothing was deleted. Try again in a moment.
```

On Linux and macOS such a process is one whose command line names the
session, also one of another user, which the relay may not stop. Try again in
a moment; if it keeps failing, end that process yourself.

<kbd>Added in 0.9.26</kbd> A worker that has already ended no longer blocks archive or
delete, also when its old process id now belongs to another program, and
neither do processes that were ending by themselves. A process the relay may
not stop no longer keeps it from stopping the others. Before 0.9.26 an idle
conversation on Linux and macOS could get this notice again and again.

<a id="import"></a>

## Imported Copilot sessions

When the relay starts, it imports the GitHub Copilot sessions stored on the
host, through the installed Copilot runtime. They appear in the list with
their history, so sessions you began in the Copilot CLI can be continued
here. The import runs once, at startup: there is no button for it in the app. If
the runtime is not available, the import fails and the relay does not guess the
sessions from files. A session you delete is not imported again.

An imported session the relay has never run is only hidden when you delete it:
its Copilot session stays on the host, and no process is stopped for it. Once
the relay has run it, delete treats it like any other conversation.

<a id="by-provider"></a>

## By provider

The list and the menu are the same for every provider. What differs is what
**Delete** removes besides the relay's own copy:

| Provider | Delete also removes |
|---|---|
| GitHub Copilot, OpenAI | The Copilot session, through the runtime. If the runtime cannot remove it at once, the request is kept and tried again. <kbd>Added in 0.9.31</kbd> While [Copilot is switched off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch), a Copilot chat's session stays in the Copilot CLI's session folder, and Copilot is not started. |
| Claude | The session's transcript files under the Claude project folder of its working directory. |
| DeepSeek | <kbd>Added in 0.9.17</kbd> The Claude Code session in the relay's own DeepSeek folder: its transcript, its session folders, the files its stopped Claude Code left behind, and the project folder once no other session uses it. The spend it added stays in the DeepSeek card's totals. See [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session). |
| Claude Cloud | Nothing: the session at Anthropic is archived, not deleted. Archiving a Claude Cloud conversation archives it there too. |
| Cursor, Grok | Nothing beyond the relay's own copy. |
| OpenAI Image | The conversation's generated pictures, which are files on the relay's machine. |

Archiving and unarchiving work the same for all of them, apart from the
Claude Cloud session noted above.

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/conversation-list/">oar.sh/docs/sessions/conversation-list/</a>. Changes made here are overwritten.</sub>
