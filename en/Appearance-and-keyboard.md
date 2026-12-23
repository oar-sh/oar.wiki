<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%82%E4%B8%8E%E9%94%AE%E7%9B%98-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The web UI has a dark and a light theme, a zoom you can change, a status
dot that tells you whether the relay answers, and a layout that switches
between a docked sidebar and a drawer. All of it is kept in your browser, so
each device has its own look. This page also lists the keyboard shortcuts.

<a id="theme"></a>

## Theme

Open [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings#appearance) and pick **Dark** or **Light** under **Theme**.
Dark is the default. The choice is saved in the browser you use: another
browser or device keeps its own. There is no option to follow the system
setting.

The installed app follows the theme too. In **Light** the app icon, the
browser tab icon and the logo in the UI switch to the light set, and the app's
launch background and toolbar color turn white.

<kbd>Added in 0.9.21</kbd> The conversation header has the same switch as a button, **☀️**
or **🌙**, and when the header has no room for it the
[`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons) has it as an entry, **☀️ Day mode** or **🌙 Night
mode**. Both are named after the mode you switch to. <kbd>Added in 0.9.11</kbd> It is there whenever
you are signed in, with or without a conversation open. In the
[shared read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer), which has no
Settings, it is the only action.

<a id="text-size"></a>

## Zoom

**Text scaling** under **Settings → Appearance** zooms the UI. <kbd>Added in 0.9.21</kbd> It
scales the whole interface in proportion: text, buttons, spacing, the
conversation list, menus and dialogs alike, so the layout keeps its shape at
any size. Before 0.9.21 it scaled the text only. It offers 50% to 150% in steps
of 10%. The default is 100%.

Two gestures set it as well, in the same 50% to 150% range:

- Hold **Ctrl** (or **Cmd** on a Mac) and turn the mouse wheel. A slow turn
  moves the size by 1%, a fast spin by more.
- Pinch with two fingers on a touch screen.

A small badge with the percentage shows while you do it. After a gesture the
select shows the in-between value, such as `73%`. Both gestures are ignored
over a picture in the [file viewer](https://github.com/oar-sh/oar/wiki/The-file-viewer), where they zoom
the picture. The value is saved per browser. While you change it, the message
you were reading stays in place.

<a id="status-dot"></a>

## The relay status dot

The dot sits at the top of the conversation list, with the text **CLI online**
or **CLI offline** next to it. Hover it for a tooltip. On a phone the list is
a drawer that is usually closed, so the bars of the ☰ button take the same
color.

| Color | Tooltip | Meaning |
|---|---|---|
| Grey | `Web relay unreachable` | The browser has no connection to the relay. |
| Green | `Web relay reachable` | The relay answers. |
| Green | `Web relay reachable; CLI offline` | The relay answers, but its agent side is offline. A banner reads "CLI is offline — messages will queue until it reconnects". |
| Amber | `Web relay reachable via Cloudflare Tunnel` | The relay answers and is also reachable from the internet through its [Cloudflare tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel). |
| Green | `Web relay reachable; Cloudflare tunnel disconnected` | The tunnel is configured but not connected. The dot stays green, because the relay itself answers. The tooltip adds the error when there is one. |
| Green | `Web relay reachable; Cloudflare tunnel off: cloudflared is not installed` | The tunnel is configured, but `cloudflared` is missing. The relay's own error text can replace the last part. |

When the CLI is online, the tooltip ends with how many session workers are
processing, degraded or waiting on a question, in that order of priority:
for example `2 session workers processing`. The CLI-offline tooltips in the
table keep the dot's color, so the dot is amber when the tunnel is connected.

<a id="layout"></a>

## Layout

<kbd>Added in 0.9.21</kbd> The layout is dense: menus, the sidebar, dialogs, Settings,
cards, bubbles and panels have about half the spacing of earlier versions,
and controls are 28 pixels high, dialog buttons and tabs too. Every
button and field can be hit over at least 28 pixels at 100% zoom; small
labels and links get an invisible hit area of that size.

<a id="desktop"></a>

### Desktop

The conversation list is docked at the left. The ☰ button (**Toggle
conversations sidebar**) collapses and opens it, and the browser remembers
which. Drag the divider between the list and the chat to resize it, from 10%
to 50% of the window width. The width is remembered separately for portrait
and landscape windows.

<kbd>Added in 0.9.36</kbd> The list's own width sets its header. <kbd>Added in 0.9.42</kbd>
**📁 Projects** moved to the [conversation header](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons).
Each of **📋 Status** and **📥 Inbox** shows its icon with its word; a list too
narrow for all the words says **+ New** instead of **+ New Chat**, and
narrower still shows the icons only. The divider goes down to the width where
only the buttons fit. On the way it catches gently where **+ New Chat** with
all the words just fits, and where **+ New** does; once caught, it holds until
you move a little further away. A list caught at one of those widths stays on
it as the Inbox count grows or shrinks, also the next time you open the app,
up to half the window. A drag that ends anywhere else lets it go. A width saved
earlier still loads as it was, within the new limits.

<a id="phone"></a>

### Phone

At 680 pixels of window width or less the list becomes a drawer over the chat,
taking 92% of the width. ☰ opens it, and a tap on the dimmed area outside it
closes it. <kbd>Added in 0.9.36</kbd> Its header shows **📋** and **📥** as icons,
each a full finger's width, with the Inbox count on its icon, and **New**
instead of **+ New Chat**, so the row fits on one line down to a 320 pixels
wide phone at the largest text size. A window resized across 680 pixels
switches the list at once. The text size follows the screen width within a fixed range, and
your **Text scaling** multiplies it.

Differences below 680 pixels:

- The on-screen Enter key adds a line. You send with the **Send** button.
- After a send, the composer lets go of the keyboard. On a wider screen it
  keeps the focus.

<a id="phone-landscape"></a>

### A phone held sideways

A phone turned sideways (a touch screen whose short side is 500 pixels or
less) is often wider than 680 pixels. It still keeps the phone's text size,
based on the screen's short side, so the on-screen keyboard does not shrink
the text. <kbd>Added in 0.9.21</kbd> It also keeps the phone's behaviour, with the room
used for the conversation:

- **The header is one line**: **☰**, the title, the icon buttons and **︙**.
  The lines under the title are left out; the buttons and menus still reach
  what they show.
- **While you type**, the composer's label row folds away, with the
  <kbd>Added in 0.9.42</kbd> task chip in it, such as **2 finished**. A floating **⚙** opens the [chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings)
  and leaves the keyboard up. While background tasks run, a floating **🤖**
  shows the [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel) above
  the composer; a second tap, or a tap elsewhere, hides it. Both come back
  when the keyboard goes down.
- **Picking a conversation** in the list closes the list and does not bring up
  the keyboard.

<a id="keyboard"></a>

## Keyboard

On a Mac, **Cmd** takes the place of **Ctrl**. Nothing here can be rebound.

| Where | Key | What it does |
|---|---|---|
| Composer | **Ctrl+Enter** | Sends the message. |
| Composer | **Enter**, **Shift+Enter** | Adds a new line. |
| `/` and `@` menus | **↑**, **↓** | Move the highlight. **↑** on the top row removes it. |
| `/` and `@` menus | **Tab** | Accepts the highlighted row, or the top one. |
| `/` and `@` menus | **Enter** | Accepts a row you moved to with the arrows. Otherwise it is a new line. |
| `/` and `@` menus | **Esc** | Closes the menu. |
| Question card, text field | **Ctrl+Enter** | Sends the reply. |
| Conversation list filter | **Esc** | Clears the filter. |
| Message search | **Enter** | Runs the search. |
| Message search | **Esc** | Closes the search. |
| Title edit | **Enter** | Saves the title. |
| Title edit | **Esc** | Cancels. |
| File explorer, rename or new folder | **Enter** | Confirms the name. |
| File explorer, rename or new folder | **Esc** | Cancels. |
| File explorer, delete confirmation | **Enter** | Confirms the deletion. |
| **Change CWD** menu | **↑**, **↓**, **Home**, **End** | Move the highlight. |
| **Change CWD** menu | **Enter**, **Space** | Open the menu, or choose the highlighted folder. |
| **Change CWD** menu | **Esc**, **Alt+↑**, **Tab** | Close the menu without choosing. Letter keys jump to a matching folder. |
| Cloud repository and branch fields (new conversation) | **↑**, **↓**, **Enter**, **Esc** | Move through the suggestions, take the highlighted one, close the list. |
| Sub-agent row in the transcript | **Enter**, **Space** | Fold or unfold it (when the row has focus). |
| File viewer | **→**, **←** | Next or previous file in the gallery. |
| File viewer | **Esc** | Closes the viewer. |
| Settings tabs | **←**, **→**, **↑**, **↓**, **Home**, **End** | Move to another tab and open it. |
| [Right-click](https://github.com/oar-sh/oar/wiki/The-conversation-list#menu) menus | **↑**, **↓**, **Esc** | Move through the entries, or close the menu. |
| `︙` menu | **Esc** | Closes it. |
| Chat settings of the composer | **Esc** | Closes them. |
| Other windows | **Esc** | Closes the topmost one: the file viewer, the sub-agent viewer, the git changes window and its diff, the image editor, the emoji picker, the file explorer and the dialogs such as **Suspend host**. |

Details of the composer keys are on [The composer](https://github.com/oar-sh/oar/wiki/The-composer#sending).
For the question cards see [Question cards](https://github.com/oar-sh/oar/wiki/Question-cards),
and for the search [The transcript](https://github.com/oar-sh/oar/wiki/Reading-the-transcript).

<a id="language"></a>

## Language

The web UI is in English. It has no language setting.

---

<sub>This page mirrors <a href="https://oar.sh/docs/devices/appearance/">oar.sh/docs/devices/appearance/</a>. Changes made here are overwritten.</sub>
