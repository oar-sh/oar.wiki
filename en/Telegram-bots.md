<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A Telegram bot of your own connects your sessions to a chat in Telegram. Your
sessions send their replies, ask cards and errors there, and what you write
in that chat goes to a session. The relay talks to Telegram itself, by long
poll or, per bot, by webhook. Bots live in **⚙️ Settings → Bots**.

The web push of [Push notifications](https://github.com/oar-sh/oar/wiki/Push-notifications) is
unchanged, and a Telegram failure never holds it up.

<a id="add"></a>

## Adding a bot

1. Make a bot with @BotFather in Telegram and copy its token. BotFather gives
   it as `<digits>:<secret>`.
2. Open **⚙️ Settings → Bots** and paste the token into **Bot token**, the
   only field needed. <kbd>Added in 0.9.43</kbd> **Name (optional)**, under it, sets a
   name of your own; left empty, the bot takes the name it has in Telegram,
   the one set in BotFather, else its username. Before 0.9.43 the form asked
   for a name first.
3. Press **Add bot**. The field is emptied at once. The relay checks the token
   with Telegram and keeps it in its secrets file, `relay-secrets.json`, under
   the bot. It is never shown again.

<a id="link"></a>

## Linking your chat

**Make a start code** gives a code that works once, for 10 minutes, with its
`t.me` link. Open the link on the phone with Telegram and press “Start”, or
send the bot `/start CODE`. That chat is linked, and every other chat is
ignored.

A linked bot has **Unlink chat** instead. To link another chat, unlink first.

<a id="polling"></a>

## Polling and its state

Each bot shows whether it polls Telegram, such as "Running: listening to
Telegram." right after **Add bot**, **Restart polling** or **Replace token**.
A first round that fails moves it on to its stopped or retrying line.

A stopped poll says why and since when: another poller or a webhook uses the
bot, or Telegram refuses its token. **Restart polling** starts it again.

<a id="notices"></a>

## What the bot sends

- **A session linked to the bot** sends its final reply of each turn, its ask
  cards and its errors to the bot's chat. A link set to **Agent decides**
  <kbd>Added in 0.9.47</kbd> sends less; see [Link mode](#link-mode).
- **Other sessions** send by the bot's flags under **Send to Telegram**:

| Switch | Default | What it sends |
|---|---|---|
| **Forward urgent cards** | On | Questions an agent marked urgent. |
| **Forward all ask cards** | Off | Every question an agent asks you. |
| **Forward errors** | Off | Failed turns and stopped workers. |
| **Skip while the app is open** | Off | Nothing is sent while OAR is open in a browser. |

What a card looks like in Telegram:

- **An agent's `relay_tool` ask card** comes with its text and one button per
  option.
- **An agent's own question** comes with its text and a note to answer it in
  OAR.
- **Approvals, Safety checks, tool permissions and every other card** come
  with no buttons and none of their text, only a note to open OAR to answer
  them.

Messages are split at Telegram's 4096 characters. <kbd>Added in 0.9.47</kbd> Final
replies, errors and `notify` texts keep their Markdown as Telegram formatting:
bold, italic, strikethrough, code, code blocks, links and quotes. A heading
becomes a bold line, a table one plain line per row. A piece Telegram refuses
is sent again as plain text, with a link as *label (url)*. Card texts and
buttons stay as they are.

<kbd>Added in 0.9.47</kbd> **A card closed in OAR** updates its Telegram message once:
when you answer or dismiss it in OAR, or its agent withdraws it, the line
*Answered in OAR: …*, *Dismissed in OAR* or *Withdrawn by the agent* is added
and the buttons go. Only messages in the bot's linked chat are edited.

<a id="link-mode"></a>

### Link mode <kbd>Added in 0.9.47</kbd>

Each link of a session to a bot has a mode. **Every reply**, the mode every
link starts with, sends as above. **Agent decides** sends:

- the final reply and the error of a turn you started from Telegram, or that
  a Telegram message was steered into;
- urgent cards always, even with **Forward urgent cards** off;
- other ask cards and errors by the bot's **Send to Telegram** switches;
- what the agent sends itself with [`notify`](#notify).

Switch it under **Linked sessions** on the bot's card in Settings → **Bots**,
or in the session's row menu: **Let the agent decide for bot** and **Send
every reply to bot**. Only you can change it; an agent cannot.

<a id="notify"></a>

### Agents writing to Telegram <kbd>Added in 0.9.47</kbd>

On a relay with a bot linked to a chat, agents have `relay_tool` `notify`, in
either link mode:

- `{text}` sends one message through the bots linked to the agent's own
  session, headed with the session's title, with *Urgent ·* before it for
  `urgency: "now"`. A reply to it in Telegram comes back to that session as a
  prompt.
- `{forward_reply: true}` sends the running turn's final reply when the turn
  ends, once.

At most 10 texts per session in an hour; a send that failed counts none.
Refusals: `NO_BOT_LINKED`, `SESSION_ARCHIVED`, `NO_RUNNING_TURN`,
`NOTIFY_RATE_LIMITED`, `BOT_SEND_FAILED`. Without a bot linked to a chat,
agents are not shown `notify`. A session whose worker started before a bot
was linked sees it from its next start. When to use it is yours to tell your
agents, for example in your own instructions.

<a id="sessions"></a>

## Sessions and bots

A session's [row menu](https://github.com/oar-sh/oar/wiki/The-conversation-list#menu) (a right-click,
or a long press on a phone) has **Link to bot**, then **Make default for bot**
and **Unlink from bot**, and says which session is the bot's default. With
several bots it has one entry, **Telegram bots…**, which lists each bot with
what it is to the session. The header's [**︙** menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu)
has **Telegram bots…** too, for the open session, while the relay has a bot.

- **The default session.** A bot's first session is its default. When the
  default is unlinked, the oldest session left takes over, a live session
  before an archived one.
- **A compacted session** <kbd>Added in 0.9.43</kbd> keeps its bots: its links, and its
  place as a bot's default, move to the new session. Before 0.9.43 the old,
  archived session kept them and the bot went quiet.
- **An archived session** is not offered for linking or as a default, and
  keeps the links it has. While it is archived, the bots it is linked to skip
  it: no notices, and a message to it gets a short answer that it is archived,
  and nothing is queued. The menu says *skipped while archived*. On unarchive
  it works again. A link it has can be undone. Other bots keep their usual
  notices.

<a id="chat"></a>

## What you write in the chat

- **A message** in the linked chat is a prompt to the bot's default session.
- **A reply to one of the bot's messages** is a prompt to that message's
  session; on an ask card's message, it is a typed answer to the card.
- A prompt goes in as an agent's send does and steers a running turn. A
  failure is told in the chat.
- <kbd>Added in 0.9.47</kbd> When a plain message went to the default session while
  another linked session wrote last, the bot answers with one line naming the
  default and how to reach the other session: reply to its message, or
  `/use`.
- **A button press** answers a `relay_tool` ask card while it is still open.
  Every other card is left open, and the press says to answer it in OAR.
- Only text messages are taken.

| Command | What it does |
|---|---|
| `/sessions` | Lists the linked sessions. |
| `/use` | With a number or a name, picks the default session. |
| `/status` | Says what the default session is doing. |
| `/help` | Lists the commands. |

An archived session gets a short "archived" answer and nothing is queued:
a plain message to an archived default, a reply to its message, or `/use` on
it by number or by a name only it matches. A live session the name matches
wins. `/sessions` and `/status` mark it.

<a id="webhook"></a>

## Webhook mode

**Switch to webhook** has Telegram post the bot's updates to the relay's
public https address instead of being polled. **Switch to polling** removes
the webhook with Telegram and polls again. A bot never polls and takes
webhooks at once.

- **It needs the relay's public https address**: the one set in
  **Settings → Remote relays**, or OAR opened over https.
- **The route** `POST /api/telegram/:botId/webhook` is public. It takes an
  update only for a bot in webhook mode whose secret header matches, checked
  in constant time against a hash; the secret itself is kept nowhere.
  Everything else, a bot in polling mode included, gets the same empty 401,
  so in polling mode the route accepts nothing. See
  [What needs the token](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#table).
- **An update Telegram delivers twice** is handled once.
- **A new token** in webhook mode removes the webhook and polls again.

<a id="manage"></a>

## Replacing the token, removing the bot

- **Replace token** takes the bot's new token after a revoke in BotFather and
  keeps the chat linked. A token of another bot is refused.
- **Remove bot** deletes the bot, its token and its links.

Going back to 0.9.41 can drop the bots' tokens; see
[Going back to 0.9.41](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-41).

<a id="routes"></a>

## Routes

| Route | What it does |
|---|---|
| `GET /api/bots` | Lists the bots, each with its sessions and whether each is archived. |
| `PATCH /api/bots/:id` | Changes a bot's settings. |
| `POST /api/bots/:id/token` | Replaces a bot's token. |
| `POST /api/bots/:id/mode` | Switches a bot between polling and webhook. |
| `POST` and `DELETE /api/bots/:id/sessions/:conversationId` | Links a session to a bot, or unlinks it. |
| `POST /api/bots/:id/sessions/:conversationId/default` | Makes a session the bot's default. |
| `POST /api/bots/:id/sessions/:conversationId/mode` | <kbd>Added in 0.9.47</kbd> Sets a link's mode, `all` or `agent`. |
| `POST /api/telegram/:botId/webhook` | Telegram's updates in webhook mode. The only one that needs no token. |

All but the last are owner routes.

---

<sub>This page mirrors <a href="https://oar.sh/docs/devices/telegram-bots/">oar.sh/docs/devices/telegram-bots/</a>. Changes made here are overwritten.</sub>
