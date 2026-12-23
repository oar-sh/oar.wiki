<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%85%A5%E5%8A%9B%E6%AC%84-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%93%E5%85%A5%E5%8C%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%BC%B8%E5%85%A5%E5%8D%80-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The composer is the box at the bottom of a conversation. You write the next
message in it, choose how the agent should handle it, attach files and send.
What you have typed but not sent is kept as a draft on the relay, so it is
still there when you reload the page or open the conversation on another
device.

<a id="controls"></a>

## The controls

<kbd>Added in 0.9.21</kbd> A slim row above the text field holds the controls, and
**Send** sits beside the text field:

| Control | What it does |
|---|---|
| **⚙**, tooltip **Chat settings** | Opens the [chat settings](#settings): mode, model, effort, context window and billing. |
| The label | Says what the next message runs with, as model · effort · mode, for example `🔒 Opus 5.5 · high · Auto`. **🔒** shows while the chat is locked to its provider's models, **Auto** stands for the **Autopilot** mode, and the context window is added at the end when it is not the model's default. A tap opens the settings at the part you tapped. |
| **Code** or **API** at the label's end | <kbd>Added in 0.9.42</kbd> The billing of a Claude chat, as a word: **Code** (orange) on the Claude subscription, **API** (yellow) on an API key. Shown while [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) is on with a saved key. A tap on the word opens the settings at **Billing**. Before 0.9.42 it was a pill, **Subscription** or **API key**, beside the label. |
| **🧰 N off** | <kbd>Added in 0.9.46</kbd> Shown while N of the session's tools are switched off. A tap opens the 🧠 dialog on its [🧰 Tools](https://github.com/oar-sh/oar/wiki/The-context-window#tools) tab. |
| The task chip | <kbd>Added in 0.9.42</kbd> A chip in the label row that sums up the [background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks), such as **2 finished**. A tap opens the [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel) above the composer. |
| 📁 (**Browse files**) | Opens the [file browser](https://github.com/oar-sh/oar/wiki/The-file-browser). On a phone it is 🗂️, with the tooltip **Open file explorer**. |
| 📎 (**Attach file**) | Opens your device's file picker. See [Attachments](#attachments). |
| 🙂, tooltip **Emoji picker (Tip: Win + .)** | Opens a grid of 24 emoji. A click inserts one at the caret and closes the grid. The button then shows the one you used last; the browser remembers it. Not on a phone. |
| Text field | Grows with what you type, up to a limit, then scrolls. |
| **Send** | Sends the message. The label changes while a turn runs, see [Sending](#sending). |

Before 0.9.21 the mode, model, effort and context window were dropdowns in the
composer itself, and the billing toggle sat under them.

Above the text field, the composer shows the chips of attached files, a note
when a model may not read images, and the task panel described on
[Background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks) once you open it.
<kbd>Added in 0.9.42</kbd> The row that summed up the background tasks above the composer
is gone; its summary is the task chip in the label row.
A phone held sideways folds the label row away while you type; see
[A phone held sideways](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#phone-landscape).

<a id="settings"></a>

## Chat settings <kbd>Added in 0.9.21</kbd>

**⚙**, or a tap on the label or its billing word, opens **Chat settings**. On
a desktop they open as a small window above the row, on a phone as a sheet
from the bottom of the screen. **✕**, Escape, a tap outside them or the back
button closes them.

| Field | What it sets |
|---|---|
| **Mode** | The relay mode of the next message: **Agent**, **Ask**, **Plan** or **Autopilot**. See [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes). |
| **Model** | The model of the next message. It offers only the models of the conversation's provider, and the note under it says so. See [Models and reasoning](https://github.com/oar-sh/oar/wiki/Models-and-reasoning). |
| **Effort** | How hard the model thinks about the next message. It reads **Unavailable** and is greyed out when the model has no such setting. |
| **Context window** | The [context size](https://github.com/oar-sh/oar/wiki/The-context-window) of the model, where it offers more than one. |
| **Billing** | A Claude chat's `Subscription \| API key` toggle, while Claude API is on with a saved key. See [Switching a chat](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing). |
| **🧠 Context usage** | Opens the [*Context usage*](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) window. |

The values belong to the next message, not to the conversation. An image chat
shows **Quality** and **Image size** in place of **Effort** and **Context
window**, and <kbd>Added in 0.9.25</kbd> **Preset**, **Count**, **Format** and
**Background** besides, where the model takes them; see [The composer in an image
chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-composer). A [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud) conversation has no
mode, no context window and no reasoning effort, so its settings show only
**Model**, and its label only the model.

<a id="usage-warning"></a>

## The Claude usage warning <kbd>Added in 0.9.21</kbd>

Near a Claude usage limit, a Claude conversation shows one short line above the
composer, for example:

```text
⚠ Claude 94 % weekly · resets Tue 04:00
```

A tap on it, or the pointer over it, shows the full sentence. **✕** hides it
until the next report. See
[The warning before the limit](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached#warning).

<a id="sending"></a>

## Writing and sending

**Ctrl+Enter** (**Cmd+Enter** on a Mac) sends the message. A plain **Enter**
does not send: it starts a new line, and so does **Shift+Enter**. You cannot
change this. On a phone the on-screen Enter key adds a line and you tap
**Send**.

After a send on a narrow screen (680 pixels or less) the composer lets go of the keyboard. On a desktop it
keeps the focus.

What the send button reads depends on the state of the conversation:

| State | Button | Tooltip |
|---|---|---|
| No turn is running | **Send** | **Send message** |
| A turn is running and you have typed something, and the provider takes a message into a running turn | **Steer** | **Steer message into the running turn** |
| The same, on a provider that cannot, or while the turn waits for a question or compacts | **Queue** | **Queue message behind current turn**, or the reason the message waits |
| A turn is running and the composer is empty | **Send**, disabled | **Type a message to send** |
| Attachments are still uploading | disabled | **Waiting for attachments to finish uploading** |
| The conversation is archived | disabled | **This conversation is archived. Unarchive it to continue.** |
| <kbd>Added in 0.9.30</kbd> A Copilot chat while Copilot is switched off | **Copilot settings**, which opens Settings → Providers → Copilot | **Copilot is switched off on this relay. Switch it on in Settings → Providers → Copilot to continue this chat.** |
| <kbd>Added in 0.9.30</kbd> No chat is open while Copilot is switched off | **New chat**, which opens [New Chat](https://github.com/oar-sh/oar/wiki/Starting-a-conversation) | **Start a chat with + New Chat: it asks for the provider and the model.** |

What a steered or queued message does is on
[While a turn runs](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending). Which
providers can steer is in the table on
[Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#matrix).

The message is the text of the field with its line breaks, without leading or trailing white space.

<a id="slash"></a>

## Slash commands

A message that starts with `/` can be a command that OAR runs itself, without
asking the agent. OAR has two:

| Command | What it does |
|---|---|
| `/compact` | Continues in a fresh conversation seeded with a summary, on the same provider and model. See [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#manual). |
| `/preview <port\|dir> [label]` | Publishes a running dev server or a folder on the preview host. `/preview list` lists the live previews and `/preview close <token>` closes one. See [What you see](https://github.com/oar-sh/oar/wiki/preview#what-you-see). |

Typing `/` as the first character opens a menu of these commands with a short
description each. Keep typing to narrow it. After `/preview ` the menu offers
`list`, `close` and a hint for each of the two forms; after `/preview close `
it lists the live previews, those of this conversation first. The menu only
completes at the start of a message: a `/` anywhere else is just a character,
and so is one on a later line.

Keys in the menu:

| Key | Does |
|---|---|
| Up / Down | Moves the highlight. Nothing is highlighted at first. |
| Tab | Accepts the highlighted row, or the top one. |
| Enter | Accepts the row only if you moved to it with the arrows. Otherwise it is a new line as usual. |
| Ctrl+Enter / Cmd+Enter | Still sends. |
| Escape | Closes the menu. |

`/compact` runs only when it is the whole message and nothing is attached.
`/preview` runs when nothing is attached. With text after `/compact`, or with
an attachment, the message goes to the agent as ordinary text.

<a id="unknown-command"></a>

### An unknown command

A message that starts with `/` but is not one of OAR's commands is probably a
typo, and sending it would cost the agent a turn. OAR therefore holds a
single-line message like that back once and shows a notice:

```text
Unknown command /compcat — press send again to send as text.
```

Send the same text again within 8 seconds and it goes to the agent as text.
The check does not apply to messages with several lines or with attachments.

OAR does not run a provider's own slash commands and does not list them in the
menu. The text of one is sent to the agent like any other message, after the
hold above.

<a id="mentions"></a>

## Mentions

Typing `@` at the start of a word opens a menu of the relays this relay is
[paired](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#pairing) with. It lists those whose name or host name starts with what you have
typed, with a dot for whether the relay is online. Picking one writes
`@name ` into the message (`@host ` when the name is empty or two relays share it). That mention is what lets the conversation's agent
use that relay. See [Mention a relay to unlock it](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#unlock).

The keys are those of the slash menu: Up and Down to highlight, Tab to accept,
Enter to accept a row you moved to, Escape to close, and Ctrl/Cmd+Enter still
sends. The menu closes when what you typed matches no relay, so `@file:` and
other text after an `@` are left alone. `@` offers nothing else.

<a id="file-references"></a>

## File references

To point the agent at a file or folder in the working directory, put a
reference token in the message:

```text
Please look at `@file:src/app.js` and the tests in `@folder:tests`.
```

You do not have to type them. In the [file browser](https://github.com/oar-sh/oar/wiki/The-file-browser#references), click the title of an open
file preview to copy its token, or the **Copy `@folder`** button above the
folder list to copy the open folder's. Both copy the token wrapped in
backticks; you paste it into the composer. Paths in a repository are relative
to it, and paths on a drive keep their full form, such as `C:/projects/shop`.

The token stays in the message as text, and the agent opens the file itself.
In addition, for an `@file:` token that names an image of up to 1 MB, the relay
attaches the image to the message, so a model that can see images receives its
content. A larger image stays a plain reference. Text and other files are never
attached by a token. A token counts toward the limit of six attachments.

<a id="attachments"></a>

## Attachments

Attach files with the 📎 button, by pasting from the clipboard or by dropping
them onto the composer. While you drag, the composer reads **Drop files to
attach**. A paste that holds a file attaches it and discards any text that came
with it; a paste with text only is an ordinary paste. A pasted image with no
real name is called `pasted-` followed by the date and time.

- **Types.** Any file. A Claude Cloud conversation takes only images, see
  [By provider](#by-provider).
- **Count.** Up to 6 per message. When more arrive, the first ones are kept and
  a notice says how many were dropped: `Only 6 attachments allowed — 2 files were dropped.`
- **Size.** Up to 64 MB per file.
- **Upload.** A file uploads as soon as you add it, not when you send. The chip
  shows a spinner, and **Send** waits until every upload has finished. A chip
  with ⟳ is a failed upload: click it to try again.
- **Remove.** Click the **×** on a chip. The file leaves the draft.
- **Where it is kept.** Uploads are stored on the relay. A file that was sent
  stays with its message until the conversation is deleted. A file that no
  message or draft refers to is removed once it is older than 24 hours. See
  [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#retention).

Images are made smaller before they upload, where the browser can do it. An
image over 2 MB (not a GIF, SVG or APNG) is saved again as JPEG, and scaled
down if its longest side is over 2560 pixels. If the result is not smaller, the
original is used. An image that is not PNG, JPEG, GIF, SVG or APNG, such as
WebP, AVIF, HEIC or BMP, is converted to JPEG at its size, whatever its size. If a
model may not be able to read images, a note above the field says that the image
will go as a file reference instead.

Tapping an image chip (it carries a 🖍️ mark) opens it for marking up, see
[Media](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas).

<a id="by-provider"></a>

### By provider

All providers take attachments, but they differ in how the file reaches the
agent. Except on Claude Cloud, the message text also names each attachment,
with its path where there is one.

| Provider | Images | Other files |
|---|---|---|
| GitHub Copilot and OpenAI | Inline up to 5 MB, as a file path above that | As a file attachment with its path |
| Claude | Inline up to 5 MB (JPEG, PNG, GIF, WebP), as a path above that or for other image types | As a path in the message |
| DeepSeek <kbd>Added in 0.9.17</kbd> | As Claude on a model that takes images (DeepSeek Flash); as a path in the message on one that does not (DeepSeek V4 Pro) | As a path in the message |
| Claude Cloud | Inline, JPEG, PNG, GIF or WebP up to 5 MB | Refused |
| Cursor | Inline up to 5 MB, as a path above that | As a path in the message |
| Grok | As a path in the message | As a path in the message |

On Claude Cloud the composer refuses anything else when you add it, with a
notice such as `Claude Cloud chats take images only (JPEG, PNG, GIF or WebP up to 5 MB). Not attached: notes.pdf.`
The sandbox cannot read the relay's files. See
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud).
On Grok the agent gets a line `[Attached file: <path>]` after your text and has
to read the file itself. See [Grok](https://github.com/oar-sh/oar/wiki/Grok).

<kbd>Added in 0.9.17</kbd> Once a DeepSeek conversation holds an image, a message that
switches it to a model without image input is refused, and the message stays
in the composer. Which models take images: [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#models).

<a id="drafts"></a>

## Drafts

Whatever you type in a conversation, and the files you attach, is saved as that
conversation's draft on the relay. Each conversation has its own. The draft is
there after a reload, and on another device that has the conversation open.

- **When it saves.** About half a second after you stop typing, and only when
  the text or the attachments really changed. A device you are not typing on
  picks up the new draft.
- **Size.** The text of a draft is saved up to 20,000 characters. Past that a
  notice says `Drafts are saved up to 20,000 characters; the rest stays only in this tab until you send.`
  The message itself is not limited.
- **Two devices at once.** Every save is checked against the version it
  started from, so a device that is only looking never overwrites the one you
  type on. If two devices change the draft at the same time, the newest
  keystroke wins. A notice, `Your edit replaced a newer draft from another device.`,
  has a **Restore** button that brings the other text back; the replaced text
  then waits behind an **Undo** on the notice `Draft restored.`
- **Sending clears it.** After a send the composer is empty.

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/composer/">oar.sh/docs/conversation/composer/</a>. Changes made here are overwritten.</sub>
