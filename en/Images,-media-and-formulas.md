<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Replies in OAR are more than text. An agent can show you a screenshot or play
a clip it made, formulas come out typeset, code blocks have a **Copy** button,
and you can mark up a screenshot before you send it back. <kbd>Added in 0.9.25</kbd> The
media gallery collects every picture of a conversation, or of the whole relay,
in one grid. This page covers each of these.

<kbd>Added in 0.9.33</kbd> The Markdown, formula and code highlighting libraries (marked,
KaTeX 0.19.1 with mhchem and its fonts, highlight.js) come with OAR. The page
loads them from the relay itself, each with an integrity hash, so neither your
browser nor the relay host needs internet access for them. Before 0.9.33 the
browser loaded them from `cdn.jsdelivr.net` and `cdnjs.cloudflare.com`.

<a id="media-in-replies"></a>

## Media in an agent's reply <kbd>Added in 0.9.2</kbd>
An agent can put an image, a video or an audio file in its reply by writing a
Markdown image whose target is the file's absolute path on the relay's
machine:

```text
![the failing page](/home/dev/projects/shop/shots/checkout.png)
![demo clip](C:\Users\dev\Videos\demo.mp4)
```

You do not upload anything and the agent needs no extra tool. The relay reads
the file when your browser asks for it.

| File type | What you see |
|---|---|
| Images | The picture inline, scaled to fit the message. |
| `mp4`, `webm`, `m4v`, `mov` | A video player with controls. |
| `mp3`, `m4a`, `ogg`, `opus`, `wav`, `flac` | An audio player with controls. |

Whether an image or a player appears depends on the file name's ending, not
on what the agent wrote as the description. The description becomes the
tooltip of a player.

Click an image to open it in the [viewer](https://github.com/oar-sh/oar/wiki/The-file-viewer), with the other media of the
conversation to swipe through. Players keep their own controls. Write the path
the way the relay's machine does: `/home/…` on Linux and macOS, `C:\…` on
Windows.

<kbd>Added in 0.9.33</kbd> **A picture, video or sound on another site is not loaded.** When
an agent's Markdown image points to an `http` or `https` address, the reply
shows a link instead: the description as its text, or the address when there
is none. It opens in a new tab only when you click it. The page loads nothing
from other sites (see [The page's own origin only](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not#page-policy)),
because an address an agent picked can carry data out. A file on the relay's
machine, an upload and a `data:` image show as before.

<a id="limits"></a>

### What can be shown

- **Only for you.** The relay serves a file only to a request that carries its
  token or a session, which a browser signed in to the relay does. A [shared
  read-only link](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) has no token, so it does not show the media, and a click on
  an image does nothing there.
- **Folders.** There is no list of allowed folders on Linux and macOS: any
  absolute path to a file that the user running the relay can read is served,
  inside the workspace or not, and `..` segments are resolved. On Windows the
  file must be on one of the drives the relay lists under [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/The-file-browser#roots).
  A reply cannot read a file for the agent, but it makes your browser ask for
  one, so anything the relay's user can read can appear on your screen.
- **Missing file, or a folder.** The relay refuses the request, and the
  picture or player does not load.
- **Safe types.** HTML and XML files are served as plain text so that they
  cannot run in the relay's page. SVG images are shown, but cannot run script.
- **Size.** OAR sets no size limit. Video and audio are streamed in parts, so
  a player can seek.
- **No raw HTML.** HTML an agent writes in a reply appears as text, not as a
  page.

Nothing is copied: if the file changes on disk, the next load shows the new
version.

<a id="by-provider"></a>

### By provider

Agents have to know the trick. OAR tells them in the instructions it gives the
agent, once per provider. That is the only difference: what you see is the
same.

| Provider | Told to embed media |
|---|---|
| GitHub Copilot | Yes |
| OpenAI (your own key) | Yes |
| Claude | Yes |
| DeepSeek <kbd>Added in 0.9.17</kbd> | Yes |
| Claude Cloud | No |
| Cursor | Yes |
| Grok | Yes |

OpenAI Image chats have no agent, so there is nothing to tell.

See
[Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) for the rest of the
provider differences, and
[Not tools](https://github.com/oar-sh/oar/wiki/Agent-tools#not-tools) for why this is an
instruction and not a tool.

<a id="sent-images"></a>

## Images you send

An image you attach shows as a thumbnail in your message. Click it to open the
viewer. How images are attached, shrunk before they upload and passed to each
provider is on [Composer](https://github.com/oar-sh/oar/wiki/The-composer#attachments).

<a id="annotate"></a>

## Annotating an image <kbd>Added in 0.9.2</kbd>
Use the highlighter to point at the part of a screenshot you mean.

- **Before you send.** Click an image in the composer. Images you can mark up
  carry a 🖍️ badge. GIF and SVG images cannot be marked up.
- **From the viewer.** Open an image, from a message or from **📁 Browse
  files**, and click **🖍️ Annotate**. The button is not there for GIF and SVG,
  or in a shared view.

An editor titled *Annotate image* opens over the page, showing the image. Its
buttons carry icons only; the names below are their accessible labels.

| Control | What it does |
|---|---|
| Four colors | Yellow (the default), red, green, blue. |
| Three widths | Thin, medium (the default), thick. The width is a share of the image's longest side, so a mark looks the same on a phone screenshot and a large capture. |
| ↩️ **Undo** | Takes back the last stroke or the last clear. |
| 🗑️ **Clear all** | Removes every stroke. Undo brings them back. |
| ✅ **Accept** | Saves. Disabled until you have drawn something. |
| ✖ | Closes without saving. It asks *Discard annotations?* if you have drawn something. Escape does the same. |

Strokes are translucent, so text under a mark stays readable. A tap leaves a
dot.

**Touch.** One finger draws. A second finger switches to pinch zoom and drops
the stroke you had started. Double-tap to zoom in and double-tap again to fit
the image. **Mouse.** Left-drag draws, the wheel zooms, and a right-button or
middle-button drag pans. A double-click zooms.

<a id="annotate-saving"></a>

### Saving

**Accept** flattens the strokes into a PNG at the image's full size, named
like `screenshot-annotated.png` (the original name, then `-annotated.png`).
The original is never changed. The copy then goes through the same steps as any
attachment, so a large one is shrunk before it uploads.

- Started from the composer, the annotated copy takes the place of that
  attachment, and is uploaded.
- Started from the viewer, the annotated copy is added to the composer as a new
  attachment, and is uploaded, for your next message. The message already sent
  stays as it was. If the composer is full, the editor stays open so you can
  free a slot and accept again.

If the image cannot be opened or saved, a short notice says so (*Could not open
the annotation editor* or *Could not save annotations*) and the editor stays as
it is.

<a id="generated-images"></a>

## Generated images

In an OpenAI Image chat the replies are images the model generated. They are
described on [OpenAI and OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image).
<kbd>Added in 0.9.25</kbd> While a picture is made, its bubble shows a timer and two
previews before the finished picture, and the reply line ends with what the
turn cost; see [While the image is made](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-progress)
and [What image turns cost](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-costs).

<a id="gallery"></a>

## The media gallery <kbd>Added in 0.9.25</kbd>

The gallery shows the pictures and videos that conversations produced or
received, as a grid, and the other attached files as a list. There are two
ways in:

- **The 🖼️ Media tab** of a conversation. Open the [🧠 dialog](https://github.com/oar-sh/oar/wiki/The-context-window#dialog):
  it now has two tabs, **🧠 Context**, where it always opens, and **🖼️ Media**,
  with the number of pictures and videos of the conversation on the tab.
- **The 🖼️ Media view** of the whole relay. Choose **🖼️ Media** in the
  [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu), which has it with or without a
  conversation open. It takes the place of the conversation, as the
  [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) does, without the composer; on a
  desktop the sidebar stays. The back button, **🖼️ Media** again, or picking
  a conversation leaves it.

<a id="gallery-grid"></a>

### What it shows

**Media** is a grid of square tiles under month headers, newest first, three
columns on a phone. A video carries ▶ and plays in the viewer. A badge in the
corner of each tile says where it came from:

| Badge | From |
|---|---|
| 👤 | You: an upload, or a picture you attached with `@file:` |
| 🤖 | An agent, which put the picture in a reply |
| ✨ | An [OpenAI Image chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image), which generated it |
| 🌐 | Another site: a picture or video an agent linked from the web. <kbd>Added in 0.9.33</kbd> It is not loaded: the tile is a placeholder with the site's name, as the chat shows a link |

**Files** lists the uploaded files that are not pictures or videos: PDFs 📄,
audio 🎵 and other files 📎, each with its size, date and conversation.
<kbd>Added in 0.9.27</kbd> A file that a message names by its path, such as a text or a
PDF, opens from the chat, not from here; the gallery serves such a file only
as a picture or a video.

Conversations in the archive are included, their tiles dimmed. The gallery
loads 60 at a time and more as you scroll, or with **Load more**. With nothing
to show, it says `No pictures or videos yet.`, `No files yet.`, or with
filters set `Nothing matches these filters.`

<a id="gallery-sources"></a>

### What it collects

- Files you uploaded or attached to a message, and pictures you named with
  `@file:`.
- Pictures and videos an agent put in a reply as a [Markdown image](#media-in-replies):
  a file on the relay's machine, an `http` or `https` link, or a `data:`
  image. Markdown in code spans and code blocks does not count, since the chat
  shows it as code.
- The pictures of OpenAI Image chats.

Images an agent only read or wrote with its tools, without showing them in a
reply, are not collected, and neither are the previews of a running image
turn. Which file is a picture, a video or audio is decided by the ending of
its name, as in a reply.

- **Once.** A picture that appears in several messages shows once, at its
  newest message.
- **Missing files.** A file on the relay's machine that was deleted or moved
  is left out, and so is a file that is no longer what its name says, such as
  a `.png` that is not a picture. Under the grid a line counts them: `2
  missing files are not shown.` A file whose drive does not answer within 1.5
  seconds, an offline network drive for example, counts as missing for that
  page.

<a id="gallery-filters"></a>

### Filters

The **🖼️ Media** view has filters; the tab of one conversation has none.

| Filter | Options |
|---|---|
| Chips | **All**, **Mine** (👤), **Agent** (🤖), **Generated** (✨) |
| Provider | **All providers**, or one provider |
| Session | **All sessions**, or one conversation, with its count, and *(archived)* after an archived one |
| **Hide archived** | Leaves out conversations in the archive |
| Search | *Search name, alt text, session*: the file name, the description an agent gave the picture, and the conversation's title |

<a id="gallery-open"></a>

### Opening a picture

A tap opens the picture or video in the [file viewer](https://github.com/oar-sh/oar/wiki/The-file-viewer#gallery),
full screen. Swipe, or use the arrow keys, to move through the whole gallery;
the viewer loads more as you reach the end, and its counter reads like `60 /
60+` while more follow. Its caption names the conversation, the date and who
sent it, and *in 3 messages* for a picture shown more than once.
<kbd>Added in 0.9.33</kbd> A 🌐 item opens a card instead of the picture: **Open on
*site*** opens its address in a new tab (only `http` and `https` addresses are
links), and **Copy link** copies it.

- **Open in session** closes the gallery and jumps to the message the picture
  came from.
- **Copy path** copies where a file on the relay's machine lives, and **Copy
  link** the address of a picture from the web. Uploads, generated images and
  `data:` images have neither.

From the 🖼️ Media tab the viewer opens over the 🧠 dialog, and
[🖍️ Annotate](#annotate) works there as from a message.

<a id="gallery-index"></a>

### Who sees it, and how it fills

- **Only you.** The gallery is for the relay's owner. A [shared read-only
  link](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) has no 🖼️ Media, and no agent can read
  it through `relay_tool`, on this relay or on a paired one.
- **Only what a message named.** The gallery serves a file only through its
  entry in the index, so only a file a message referred to. It checks the
  path again on every request, and does not serve a local picture or video
  whose first bytes are not what its name says.
- **The index.** The relay keeps an index of the media in its
  [database](https://github.com/oar-sh/oar/wiki/Files-and-folders#database) and adds a message
  to it when the message is written. After the update to 0.9.25 it indexes the
  older messages in the background, in short slices; until it is done, the
  gallery shows what is indexed and says how much is left: `Indexing older
  messages… (1250 left)`.
- **After a lost connection.** Pictures on screen that could not load while
  the relay was away load again once it is back. One scrolled out of view
  waits for the next reconnect.

<a id="formulas"></a>

## Formulas

Mathematics and chemistry are typeset with KaTeX, in replies and in
thoughts. Chemical formulas use `\ce{…}`, from KaTeX's mhchem extension, which
the page loads with KaTeX. <kbd>Added in 0.9.26</kbd> A formula is read from its
delimiters only, never guessed from the text inside a parenthesis or a
bracket.

<a href="https://oar.sh/assets/shots/maths-reply.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/maths-reply.png?v=0.9.46"><img src="https://oar.sh/assets/shots/maths-reply.light.png?v=0.9.46" alt="OAR desktop view of a reply that explains how a docs search ranks its results: the BM25 scoring formula as one centered display equation, and its terms as inline formulas in three bullet points"></picture></a>

| You write | Result |
|---|---|
| `$E = mc^2$` or `\(E = mc^2\)` | Inline formula in the line of text. |
| `$$\int_0^1 x\,dx$$` or `\[ … \]` | A display formula on its own line, centered. |
| A code block with the language `math` <kbd>Added in 0.9.26</kbd> | A display formula, once the block is closed. |
| `$\ce{2H2 + O2 -> 2H2O}$` | A chemical equation. |

A fenced `math` block holds the formula alone:

~~~text
```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```
~~~

A display formula opens with `$$` or `\[` at the start of a line and runs to
the line that ends with `$$` or `\]`, on one line or over several.
<kbd>Added in 0.9.26</kbd> It may also open at the end of a line, as in `So: $$`, and close on a
line of its own. Inside a sentence, `$$x^2$$` with no spaces inside is a
display too. `\[ x^2 \]` on one line needs a space inside both ends, wherever
it stands; `\[x^2\]` without them is text. Before 0.9.26 every one-line
`\[…\]` was a formula.

<kbd>Added in 0.9.27</kbd> An environment KaTeX sets as a display, written at the start
of a line without `$$` around it, is a display formula up to the line that
ends with its `\end{…}`: `align`, `align*`, `equation`, `gather`, `alignat`,
`cases`, the matrices (`matrix`, `pmatrix`, `bmatrix`, `Bmatrix`, `vmatrix`,
`Vmatrix`, `smallmatrix`), `array`, `CD` and their variants. Only those
count: `\begin{itemize}` or `\begin{document}` is text, and so is a `\begin`
inside a sentence. Before 0.9.27 such an environment showed raw, and lost its
`\\`.

~~~text
\begin{align*}
  a &= b + c \\
  d &= e - f
\end{align*}
~~~

<kbd>Added in 0.9.27</kbd> A full stop, comma or closing quote straight behind an inline
formula stays on the formula's line.

<kbd>Added in 0.9.27</kbd> `\def`, `\gdef` and `\newcommand` in a formula hold for the
later formulas of the same message, in reading order, and for that message
only. Redefining one of KaTeX's own commands is refused, as KaTeX does.

<kbd>Added in 0.9.26</kbd> A percent sign in a one-line formula is shown, as in `$50%$`;
in TeX it would start a comment.

<kbd>Added in 0.9.26</kbd> TeX in bare parentheses or brackets is no longer typeset. Before
0.9.26 a formula in plain parentheses was typeset when it looked like TeX, and
so were lines between a bare `[` and `]` that used a TeX command. Older replies
follow the new rules when they are shown again, so such text in them shows as
written.

<a id="dollars"></a>

### Dollar signs and prices

<kbd>Added in 0.9.26</kbd> A single `$` opens a formula only where math is written that
way: at the start of the text, or after a space, an opening bracket or brace,
a quote, a hyphen or a non-ASCII character such as CJK text, and with no space
after it. The next `$` closes it, directly after the formula and before a space,
punctuation, a hyphen, a non-ASCII character, an HTML tag or the end; `$n$th`
works too. A formula may run over one line break.

So prices such as `it cost $5 and $9`, `$5/$10` and `$5 or 10$`, and shell
variables such as `$HOME/$PATH` and `$(date)` stay plain text, and `$x^2$` is
a formula. `\$` is always a plain dollar sign.

<a id="not-formulas"></a>

### What stays text <kbd>Added in 0.9.26</kbd>

- Anything in a code span or a code block, other than a block with the
  language `math`.
- A Windows path such as `C:\Program Files\(x86)`.
- Escaped brackets: `\[1\]`, `\[x\]` and `## \[Unreleased\]`.
- `$...$` with nothing but dots between the signs.
- A `$` or `$$` that is not closed. A reply that is still coming in shows it
  as text until the closing sign arrives.
- TeX in bare parentheses or brackets.
- Every formula in a message of more than 100,000 characters.

<a id="formula-errors"></a>

### Invalid input

A formula KaTeX cannot read does not break the reply. <kbd>Added in 0.9.26</kbd> It is
shown as it was written, in the normal text color. Before 0.9.26 the source
text appeared in the error color.

<a id="formulas-agents"></a>

### What agents are told <kbd>Added in 0.9.26</kbd>

Once per session, the agent is told which notation renders:
`$…$` in a sentence and `$$…$$` on lines of their own, `\(…\)` and `\[…\]`
too, that TeX in bare parentheses or brackets does not, and that a dollar
amount stays text. So a model that would write TeX in bare parentheses uses
`$…$` instead. Claude, Claude API, DeepSeek, Cursor, Grok, GitHub Copilot and
OpenAI get this note; Claude Cloud does not. The prompt a transcript shows leaves this note out. A session
whose worker started before the update to 0.9.26 learns it when it gets a new
worker.

<a id="code-blocks"></a>

## Code blocks

A fenced block with a language name is highlighted. Without one, highlighting
guesses the language. Every block has a **Copy** button in its top right
corner, <kbd>Added in 0.9.26</kbd> in a strip of its own above the first line, so a long
line no longer runs under it. It copies the code only, and the label changes to **✓ Copied** for
a moment, or to **Copy failed**. Long lines are not wrapped: the block scrolls
sideways.

<a id="links"></a>

## Links

- A link to a web address opens in a new tab. The page that opens cannot reach
  back to OAR.
- A file name or path written in plain text in a reply (not in a code span or
  a link), with an ending of a known file type such as `src/app.js`, becomes a
  link that opens the file in the app's [viewer](https://github.com/oar-sh/oar/wiki/The-file-viewer#links) instead of a new tab.
- Only `http`, `https` and `mailto` links and addresses inside OAR are kept.
  Other kinds are removed.

<a id="markdown"></a>

## Other Markdown

Replies use standard Markdown: headings, bold and italic, strike-through,
quotes, bulleted and numbered lists, tables, horizontal rules and inline code.
Tables fill the width of the message. HTML in a reply shows as text.

---

<sub>This page mirrors <a href="https://oar.sh/docs/conversation/media/">oar.sh/docs/conversation/media/</a>. Changes made here are overwritten.</sub>
