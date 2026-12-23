<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR offers two providers that run on your own OpenAI API key, and you save
the key once for both.

- **OpenAI (BYOK)** is a coding agent. It is the GitHub Copilot runtime, pointed
  at the OpenAI API (or a compatible endpoint) with your key instead of a
  Copilot plan's models. It reads files, runs commands and edits code like a
  Copilot conversation.
- **OpenAI Image (BYOK)** is not an agent. It is a chat in which every message
  becomes a request to the OpenAI Images API, and every reply is one or more
  pictures. <kbd>Added in 0.9.25</kbd> An agent in another session can drive one too; see
  [Agents in image chats](#image-agents).

Both bill your OpenAI account. Both need the GitHub Copilot CLI installed on
the relay host and run once, not signed in, <kbd>Added in 0.9.33</kbd> in version 1.0.113
or later: the OpenAI agent runs on the
Copilot runtime, and an image chat's worker is the Copilot one, although its
pictures come from the relay. **Settings → Providers → Copilot** can install
it; see [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install).

<a id="setup"></a>

## Setting it up

Open [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings#openai).

| Field | What it is | Default |
|---|---|---|
| **OpenAI API key** | Your key. Until a key is saved, the placeholder shows the start of an OpenAI key; afterwards it reads `Saved API key (enter to replace)`. | none |
| **Enable OpenAI API key for New Chat model selection** | Offers OpenAI (BYOK) and OpenAI Image (BYOK) in **New Chat**. It is on as soon as you save a key, and unavailable until a key exists. | on after the first save |
| **Base URL** (optional) | Where requests go. Leave it empty for OpenAI itself. | `https://api.openai.com/v1` |

<kbd>Added in 0.9.43</kbd> There is no **OpenAI model ID** field any more: a chat starts on
the model it names. Before 0.9.43 that field set the default model, `gpt-4o`.

Press **Save OpenAI settings**. The relay then asks the endpoint for its model
list (`/models` under the base URL) and adds what it finds to the model pickers.
If that fails, the settings are still saved and a notice says why; the models
from earlier stay.

The key is stored in the relay's [database](https://github.com/oar-sh/oar/wiki/Files-and-folders#database) on the host. The field never shows it
again: once a key is saved, its placeholder reads `Saved API key (enter to
replace)`. Leave it blank to keep the saved key, or type a new one to replace
it.

The status line under the fields tells you where you are:

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>Added in 0.9.46</kbd> The status under the key says whether the key works:
*saved, not tested yet* until a call is made with it, then the result of the
last real call (the model list, an image turn or a pipeline's audio step),
with OpenAI's error when it failed. A new key or base URL is untested again.
OpenAI's errors never show any part of the key: its wrong-key answer quotes
the key masked, and that quote is cut, as is any longer piece of the saved
key.

<kbd>Added in 0.9.30</kbd> While the Copilot CLI is missing, the sub-tab also says *Needs
the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is
needed.* with an **Install** button, which installs the CLI as the
[Copilot sub-tab](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install) does. OpenAI does
not need Copilot's [switch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch).

<a id="off"></a>

### Switching it off or removing the key

| You do | What happens |
|---|---|
| Turn the enable switch off | **New Chat** stops offering both providers. The key and the model list stay saved. Conversations that have not sent a message yet stay where they are. |
| Press **Remove saved key** | After a confirmation, the key and the model list are deleted and OpenAI is switched off. <kbd>Added in 0.9.24</kbd> Which models were on is kept for a key added later. <kbd>Added in 0.9.30</kbd> No conversation moves: one that has not sent a message yet keeps OpenAI, and its first message fails at the worker until a key is saved again. Before 0.9.30 such conversations moved to Copilot. |
| Press **Remove saved key** while an OpenAI conversation has a message or a queued item | Refused. An alert shows `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.` and the key stays. |

Image chats count as OpenAI conversations here. In practice the key can only be
removed once every OpenAI or OpenAI Image conversation that has a message has
been deleted. If you only want to stop new OpenAI chats, turn the switch off
instead. Conversations of other providers do not matter.

<a id="base-url"></a>

## Another endpoint

Put the address of any endpoint that speaks the OpenAI API in **Base URL**, for
example `https://llm.example.com/v1`, and the key that endpoint expects in
**OpenAI API key**. The agent talks to it for conversations, the relay for model
discovery and for images. Saving the default address again clears the stored
value.

The agent needs a model that supports tool calling and streaming, with a context
window of at least 128k tokens for the best results. That is the Copilot CLI's
requirement for any bring-your-own-key model; OAR does not check it. An image
chat needs an endpoint with the image generation route and, for edits, the image
edit route, and that lists an image model.

<a id="agent"></a>

## OpenAI, the agent

Choose **OpenAI (BYOK)** as the **Provider** in **New Chat**. The model list is
the one saved for your key. <kbd>Added in 0.9.24</kbd> [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models)
chooses which of its models the pickers offer. The conversation then behaves like a Copilot
conversation: the same **Mode** field, queue, steering, question cards and file
tools. See [Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation)
for the dialog and [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes) for the modes.

What follows from running on the Copilot runtime:

- **The same worker as Copilot.** Each conversation runs in a headless
  worker on the SDK that comes with the Copilot CLI, so it has
  [steering](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending), the [background task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel) and
  [question cards](https://github.com/oar-sh/oar/wiki/Question-cards) as Copilot does; see
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#worker).
- **The model is pinned.** After the first message, the composer is locked to the
  model the conversation started with, and the lock note under **Model** in
  the composer's settings names it.
- **Reasoning effort depends on the model.** The **Reasoning effort** options
  follow the model's name. The first option is preselected unless you used
  another one last.

  | Model name starts with | Options |
  |---|---|
  | `gpt-5`, `codex` | `none`, `low`, `medium`, `high`, `xhigh` |
  | `o1`, `o3`, `o4` | `low`, `medium`, `high` |
  | anything else | `none` |

- **Wire format.** `gpt-5`, `codex-`, `o1`, `o1-`, `o3`, `o3-` and `o4-` models
  use the Responses API; others use Chat Completions. This matters if your
  endpoint supports only one of the two.
- **No plan usage.** OpenAI turns have no usage line under the reply and no
  entry in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#openai); those are for Copilot only. Compaction, restarts and
  resume work as for Copilot: see [Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation) and
  [Restarts and resume](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming).

<a id="image"></a>

## OpenAI Image, the image chat

An image chat is for making and reworking pictures from a description. There is
no agent: the relay sends your message to the Images API and shows what comes
back in the chat.

<a id="image-start"></a>

### Starting one

1. Open **New Chat** and set **Provider** to **OpenAI Image (BYOK)**. It appears
   next to **OpenAI (BYOK)** once OpenAI is enabled.
2. Choose a **Model**. Only image models are listed: those whose name starts with
   `gpt-image-` or `dall-e-`. The relay's model discovery keeps only names that
   start with `gpt-`, `chatgpt-`, `o1`, `o3`, `o4-`, `codex-` or `openai/`, so
   `gpt-image-*` models are found from your endpoint, and a `dall-e-*` model
   is not. Before 0.9.43 a `dall-e-*` model appeared when you entered its ID
   as the **OpenAI model ID**. If no image model is listed, there is nothing
   to choose.
3. Set **Quality** and **Size**.
4. Press **Start chat**, then describe the picture.

A chat with a non-image model is refused: `OpenAI image provider requires an
image model (received "model-name")`.

| Picker | Options | Default |
|---|---|---|
| **Quality** | `auto`, `low`, `medium`, `high` | The option you used last (it shares the memory of **Reasoning effort**), otherwise `auto` |
| **Size**, `gpt-image-*` and other image models | `auto`, `1024x1024`, `1536x1024`, `1024x1536` | The size you used last, otherwise `auto` |
| **Size**, `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` | The size you used last if offered, otherwise `1024x1024` |
| **Size**, `dall-e-2` | `256x256`, `512x512`, `1024x1024` | The size you used last if offered, otherwise `256x256` |

"Used last" is remembered per browser. In the open chat, the composer's
[settings](#image-composer) take over from there, with more sizes, more
qualities on the newest models, and up to four pictures per message. Quality
and size are also set in
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#image).

<kbd>Added in 0.9.43</kbd> An agent that starts an image chat without a model gets its own
session's model when that model makes images; otherwise nothing is created and
the refusal lists the image models on offer. Before 0.9.43 such a chat ran on
the first of `gpt-image-2.5-flare`, its dated snapshot and `gpt-image-2` that
your key's model list had, else on the first `gpt-image-*` model listed.

<a id="image-composer"></a>

### The composer in an image chat <kbd>Added in 0.9.25</kbd>

Open **⚙** in the composer of an image chat. Next to **Mode** and **Model**,
[Chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) hold the image fields:

| Field | Options | What it sets |
|---|---|---|
| **Preset** | **None**, the five built-ins, your own | Fills the fields below in one pick, and **Save as preset…** keeps the fields as they are. See [Presets](#image-presets). |
| **Quality**, in the place of **Effort** | `auto`, `low`, `medium`, `high`; also `xhigh` and `max` on the `gpt-image-2.5` and `gpt-image-2.6` models | How much work goes into each picture. |
| **Image size**, in the place of **Context window** | The model's sizes, and **Custom…** on `gpt-image-*` models | The size of each picture. |
| **Count** | 1 to 4 | Pictures per message. Not shown for `dall-e-3`, which makes one. |
| **Format** | **PNG**, **WebP**, **JPEG** | The file type OpenAI sends back. `gpt-image-*` models only. |
| **Background** | **Auto**, **Transparent**, **Opaque** | Whether the picture may have a transparent background. **Transparent** needs PNG or WebP: with JPEG it is greyed out, and choosing JPEG sets **Auto**. `gpt-image-*` models only. |

**Custom…** opens a field under the select with the hint `2048x1152`. Type
the width and height in pixels, joined by an `x`; the field checks the size
as you type and says what is wrong, for example `Enter WIDTHxHEIGHT, e.g.
2048x1152`. A message sent with a size the model does not take is not sent:
it stays in the composer, and the field says why.

What each model family takes, in the composer and from agents alike:

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| Size | `auto`, or any width × height with both edges multiples of 16, the longer edge at most 3840, at most 3840 × 2160 pixels in all, and an aspect between 1:3 and 3:1. `gpt-image-2` and the later 2.x models take at least 655,360 pixels, such as 1024x640 | `1024x1024`, `1792x1024`, `1024x1792` | `256x256`, `512x512`, `1024x1024` |
| Quality | `auto`, `low`, `medium`, `high`; `xhigh` and `max` on the 2.5 and 2.6 models | `standard`, `hd` | `standard` |
| Pictures per message | 1 to 4 | 1 | 1 to 4 |
| Format and background | PNG, WebP or JPEG; auto, transparent (PNG or WebP) or opaque | none | none |

On a `dall-e-*` model, `auto` as the size or the quality sends none, so
OpenAI's own default applies.

This browser keeps the size, count, format, background and preset per chat,
so a chat opens with what you used in it last. The quality is saved with the
chat itself.

<a id="image-presets"></a>

### Presets <kbd>Added in 0.9.25</kbd>

A preset is a named set of image options. Five are built in:

| Preset | Size | Quality | Format and background |
|---|---|---|---|
| **Draft square** | `1024x1024` | `low` | |
| **Photo landscape** | `1536x1024` | `medium` | |
| **Portrait** | `1024x1536` | `medium` | |
| **Wallpaper 4K** | `3840x2160` | `high` | |
| **Sticker** | `1024x1024` | `medium` | PNG, transparent background |

Picking one in **Preset** sets the fields it names, and a note under the
select says what it set. A field the chat's model does not take keeps its
value, and the note names it: `Not for dall-e-3: size 3840x2160. Those fields
keep what they show.` What you change after picking a preset wins over it.

**Save as preset…** asks for a name and saves the size, quality, count,
format and background the fields show. A name you used before asks first:
`A preset "Name" exists. Replace it with the options shown now?`

- At most 30 presets of your own, with names of up to 40 characters.
- A name may not be a built-in's, in any case, and may not hold control or
  invisible characters.
- Your presets are kept on the relay, so every browser and every image chat
  offers them, and agents can name them.
- Delete them under [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings#openai),
  in the list **Image presets**, with **Delete** beside each one. The
  built-ins carry the tag *built-in* and cannot be deleted.

A message keeps the options it was sent with: a preset changed or deleted
later does not change a message that is still waiting in the queue.

<a id="image-progress"></a>

### While the image is made <kbd>Added in 0.9.25</kbd>

The reply's bubble shows the picture coming:

1. **Making the image**, a timer (`0:12`) and a line with the size, quality,
   count and model, for example `1536x1024 · high · 2 images ·
   gpt-image-2.5-flare`. Below it a tile per picture, in the shape of the size
   asked for, so nothing moves when the picture arrives.
2. Two previews per picture, as OpenAI streams them. Each one takes the place
   of the last in its tile. `dall-e-*` models send no previews.
3. The finished pictures, as the reply.

If the first try fails and a second one starts, *trying again* shows next to
the timer, and the tiles start over.

Previews are for your open browsers only. They are not part of the
transcript, of a [shared view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation), of the
[media gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery), or of what agents read,
and their files are deleted when the turn ends, whether it worked or not.

<a id="image-edit"></a>

### Editing and follow-ups

A new message is a fresh picture. To rework one you already have, use **Edit
this image** under it:

1. Press **Edit this image** under the picture. A chip above the composer reads
   *Editing* and the image's name, with a button to cancel, and the input asks
   `Describe how to edit this image…`.
2. Type what to change and send. The relay sends that exact image and your text
   to the Images API's edit route, and the new picture appears as the reply.
3. The new picture has **Edit this image** too, and a link **Edited from
   previous image** that jumps back to the one it came from.

Because the edit starts from the picture you pressed the button under, you can
branch: edit an older image again without the later ones coming along. The
chip clears after the message is sent.

You can also [attach images](https://github.com/oar-sh/oar/wiki/The-composer#attachments) of your
own to a message in an image chat. <kbd>Added in 0.9.25</kbd> All of them go to the edit,
in the order you attached them, the first as the base; before 0.9.25 only the
first was used. The format and background you set reach OpenAI as well.

Before 0.9.28 **Edit this image** could be switched off with *Generated-image
continuity* in [**Settings → Features**](https://github.com/oar-sh/oar/wiki/Settings#features).
That switch is gone, and the button is always there.

<a id="image-storage"></a>

### Where the pictures live

The relay saves each generated picture as a file on the host, in the Copilot
CLI's session-state folder (`~/.copilot/session-state`, or the folder named by
`COPILOT_SESSION_STATE_DIR`), under the conversation. It shows them in the chat
from there, and a [shared read-only link](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) shows them too. They stay as long as the
conversation does; deleting the conversation deletes its pictures.
<kbd>Added in 0.9.25</kbd> The previews of a running turn sit beside them, in a
`partials` folder, until the turn ends. The pictures also appear in the
[media gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery), marked ✨.

<a id="image-failures"></a>

### When a request fails <kbd>Added in 0.9.25</kbd>

One message costs at most two requests to OpenAI.

- **Time.** OpenAI gets 3 minutes for a new picture and 5 minutes for an
  edit, the stream of previews included. The two limits are
  [`openaiImageGenerateTimeoutMs` and `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json#turns)
  in `config.json`.
- **Tried once more.** A timeout, a server error, or a connection or stream of
  previews that breaks off is tried a second time. If that fails too, the turn
  ends with a note that says whether the request may have been billed, such
  as `OpenAI did not answer within 180 s (tried twice); the request may have
  been billed; retry the message.`
- **Not tried again.** A refusal from OpenAI, a rate limit or a used-up quota
  among them, ends the turn at once with OpenAI's message:
  `OpenAI refused the image request (400): …`. One exception: an
  OpenAI-compatible endpoint that refuses the stream fields gets the request
  once more without them, and that is the second request.
- **Both may have been billed.** When the second try works after a first that
  may have reached OpenAI, the reply says so after its line: `Note: OpenAI did
  not answer the first try within 180 s; it was sent once more and the first
  try may have been billed as well.` An endpoint that cannot be reached is tried once more as well; when OpenAI could not be reached at all,
  there is no such note: `OpenAI could not be reached; nothing was billed;
  retry the message.`
- **Never queued again.** An image turn whose request went out does not go
  back into the queue, and a relay restart during the call ends it with a
  "may have been billed" note.
  Before 0.9.25 a failed image turn went back into the queue up to five
  times, each time a new request, and ended as "Relay timeout after 5
  attempts".

<a id="image-not"></a>

### What an image chat does not have

The request is only your text and, for an edit, the images. So there is no
working folder to read or write, no tools, no questions from an agent, no
steering of a running turn, no background tasks and no compacting. The **Mode**
field still shows but has no effect; see
[Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#openai-image). Nothing runs on the
relay host except the request.

<a id="image-agents"></a>

### Agents in image chats <kbd>Added in 0.9.25</kbd>

An agent in another session, on this relay or on a paired one, can start an
image chat and prompt it with the `relay_tool`, with the size, quality, count,
format, background or a preset for each turn, and with pictures from the
relay's files to edit. Its turns cost and count toward the
[daily cap](#daily-cap) like yours. See
[Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#images) and the
[`relay_tool` reference](https://github.com/oar-sh/oar/wiki/relay_tool#images).

<a id="costs"></a>

## Costs

Both providers bill your OpenAI account, or whatever account your endpoint
belongs to. The OpenAI agent is not metered by OAR: its turns have no cost
line, and their tokens are on the **Copilot** tab of
[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens). Watch that spend in your
provider's dashboard. An agent turn can make many model requests, because
every tool step is another round trip.

<a id="image-costs"></a>

### What image turns cost <kbd>Added in 0.9.25</kbd>

The relay prices every try of an image turn as it ends, from the usage OpenAI
reports and OpenAI's published rates for that model, which OAR keeps in a
table of its own. You see it in three places:

- **The reply line** ends with the cost:
  `2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`. It adds
  *(estimate)* when part of it is an estimate, and *(price unknown,
  estimated)* for a model the table does not know. From 80 % of the
  [daily cap](#daily-cap) it also names today's spend: `· today USD 4.10 of
  5.00 (82 %)`.
- **The conversation's `︙` menu** has a line with what the chat's pictures
  cost: `OpenAI images: USD 0.84 in this chat (4 images)`.
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage#openai-images)** has an **OpenAI
  images** tab with today, this month and the cap.

Where OpenAI reports no usage for a try that may still have been billed (a
timeout, a server error, a broken connection or stream), the relay books an
estimate from the model, size and quality: the picture's output, 100 output
tokens for each preview that arrived, and an allowance for the input, 500
tokens for the prompt and 4,000 for each attached image, since OpenAI
publishes no input counts. A model the table does not know is booked at the
dearest price the table has for that size and quality. These are OAR's
figures, not OpenAI's bill: OpenAI's usage page has every request on the key.

<a id="daily-cap"></a>

### The daily cap <kbd>Added in 0.9.25</kbd>

The relay stops image turns once they have cost **USD 5** in a day, unless you
change the cap under [**Settings → Providers → OpenAI → Daily image cap
(USD)**](https://github.com/oar-sh/oar/wiki/Settings#openai). `0` means no cap; <kbd>Added in 0.9.46</kbd>
any other cap is at least USD 0.01 (a smaller one was rounded to 0, no cap,
before). The day is the relay's local day, and it starts over at midnight.
<kbd>Added in 0.9.46</kbd> A pipeline's [audio steps](https://github.com/oar-sh/oar/wiki/Pipelines#audio) have a cap
of their own, **Daily audio cap (USD)**, USD 2 by default, which works the
same way.

- **Before each request** the relay adds that request's estimate to what
  today already cost, estimates and requests still running included. If the
  sum would pass the cap, the request is not sent, and the turn ends with a
  note such as `Today's estimated OpenAI image spend on this relay, USD 4.95,
  and this turn's estimate, USD 0.17, would pass the daily cap of USD 5.00, so
  nothing was sent to OpenAI.`, with a button **OpenAI image cap** that opens
  the setting.
- **Once the cap is reached**, a new message to an image model is refused
  before it is queued, from you and from agents alike, and it says `Nothing
  was sent.` A turn that is already running finishes. Chats on other models
  are never affected.
- **Warnings.** From 80 % of the cap, an image chat shows today's spend above
  the composer, `Today's OpenAI image spend: USD 4.10 of 5.00`, in amber; at
  the cap it turns red: `Daily image cap reached: image turns are refused
  until tomorrow (relay time) or until you allow more today in Settings →
  Providers → OpenAI`.
- **Allow for today.** Under the cap field, below its help text and today's spend, **Allow past the cap for today**
  (**Allow for today** once the cap is reached) lets image turns run until
  midnight, relay time. **Stop allowing** takes it back. Only you can do
  that, in the settings: neither an agent nor a paired relay can.

<a id="compare"></a>

## Side by side

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| What runs | The Copilot runtime, with your key | The relay, calling the Images API |
| Needs the Copilot CLI | Installed and run once | Installed and run once |
| Reply | Text, code, tool activity | 1 to 4 pictures per message, with a cost line |
| Models | The discovered chat models | `gpt-image-*` and `dall-e-*` |
| New Chat pickers | **Reasoning effort** | **Quality** and **Size** |
| Composer settings | **Effort** | **Preset**, **Quality**, **Image size**, **Count**, **Format**, **Background** |
| Tools, working folder, relay modes | Yes | No (the **Mode** field has no effect) |
| Steering, background tasks, question cards | Yes | No |
| Follow-up | The conversation continues | **Edit this image**, or attached images |
| Spend | Not metered by OAR | Priced per turn, with a [daily cap](#daily-cap) |

<a id="troubleshooting"></a>

## When it does not work

| You see | Cause and fix |
|---|---|
| OpenAI (BYOK) and OpenAI Image (BYOK) are missing from **Provider** | No key is saved, or the enable switch is off. Open **Settings → Providers → OpenAI**. |
| `OpenAI API key is not configured` when starting a chat | No key is saved. Save one again. |
| `Save an OpenAI API key before enabling OpenAI.` | You turned the switch on with no key saved. Enter a key and press **Save OpenAI settings**. |
| A notice after saving that model discovery failed, such as `OpenAI model discovery failed (401)` | The endpoint refused the key, or the base URL is wrong. The settings are saved; fix the key or URL and save again. |
| `OpenAI model "name" is not available` | The model is not in the saved list. Check the endpoint's model list, or press **Refresh** in [**Select Models**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models). |
| An image chat has no model to choose | The endpoint lists no `gpt-image-*` or `dall-e-*` model. |
| `Name a model: … No session was created.` | <kbd>Added in 0.9.43</kbd> An agent started an image chat without a model, and its own session's model makes no images. Name one of the image models the refusal lists, or turn one on in [**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models). |
| `OpenAI refused the image request (401): …` or another status | The endpoint rejected the request. OpenAI's message follows the status. A bad key, no access to that model, or a refused size or quality are the usual causes. |
| `OpenAI could not be reached; nothing was billed; retry the message.` | The relay could not reach the endpoint. Check the base URL and the host's network. |
| A reply that ends with `the request may have been billed; retry the message.`, such as `OpenAI did not answer within 180 s (tried twice); …` | OpenAI did not answer in time, answered with a server error, or the connection broke, or the relay restarted during the call. The relay tries at most twice, never a third time: retry only if the cost is fine. A slow endpoint can get more time with [`openaiImageGenerateTimeoutMs` and `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json#turns), up to 5 minutes. See [When a request fails](#image-failures). |
| A red line under **Custom…**, and the message stays in the composer | The size is not one the model takes. See the table in [The composer](#image-composer). |
| `Not for <model>: …` under **Preset** | The preset names a field that model does not take; the field keeps its value. |
| *Daily image cap reached* above the composer, a reply that ends `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.`, or an agent's send refused with `OPENAI_IMAGE_DAILY_CAP_REACHED` | Today's image spend has reached the [daily cap](#daily-cap). Press **OpenAI image cap** on the failed reply, or open **Settings → Providers → OpenAI**: raise **Daily image cap (USD)**, or press **Allow for today**. The cap starts over at midnight, relay time. |
| A Copilot chat on a `gpt-image-*` model is refused: `"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>Added in 0.9.25</kbd> The Copilot runtime cannot make images. Copilot's model list leaves those models out; start an OpenAI Image chat. |
| An edit says `The parent generated image is unavailable` | The picture's file is gone from the host. Start from a new picture. |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | See [Switching it off or removing the key](#off). |
| The OpenAI agent fails to start | Check that the Copilot CLI is installed on the host (see [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install)) and that the model fits the endpoint, including the wire format above. |
| A chat fails with *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* | <kbd>Added in 0.9.28</kbd> The relay found no Copilot CLI runtime, which OpenAI and OpenAI Image chats need too. Install the CLI from **Settings → Providers → Copilot**, or install it yourself and run `copilot --version` once, then send again. See [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install). |

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/openai/">oar.sh/docs/providers/openai/</a>. Changes made here are overwritten.</sub>
