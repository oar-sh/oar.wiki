<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Browser link lets agents look at the pages you are working on in your own
Chrome. The OAR browser extension links a Chrome profile to the relay on the
same machine, you share single tabs in it, and an agent inspects them with
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#browser)'s action
`browser`. It sees only the tabs you share, in the mode you give each, and
only after you allow it on a card.

The extension is a separate program: install it in Chrome on the machine the
relay runs on. This page covers the relay's side: linking a browser, the
setting and the card, what agents can do, and what crosses to paired relays.

Typical uses:

- **A layout bug.** "Look at the checkout page I shared and tell me why the
  button wraps on a narrow window."
- **A failing request.** "Check the console and the network of the shared tab
  while I submit the form."

<a id="linking"></a>

## Linking a browser

1. Open **⚙️ Settings → Browser link** and tap **Make a pairing code**. The
   code (`oarbc1_…`) works once, for 10 minutes; a new code replaces the last.
2. In the extension, enter the relay URL that the tab shows under **Relay URL
   for the extension** (`http://127.0.0.1:<port>`, for example
   `http://127.0.0.1:3333`) and the code.
3. The extension trades the code for a key of its own (`oarb1_…`) and
   connects. **Linked browsers** lists it: its label, *Connected* or *Not
   connected*, when it was linked and last seen, its extension id and the tabs
   it shares. **Revoke** removes the link and closes its connection.

<kbd>Added in 0.9.44</kbd> The list also marks its entries:

- **A replaced entry**: an entry that is not connected, with a later pairing of the
  same browser name, shows *replaced* with the time of that pairing, until it
  is revoked or connects again.
- **The same name twice**: two connected browsers with the same name (the
  extension's default is "Chrome") are both working, and neither is marked.
- **The hint**: every entry that is not replaced says *Share from the copy
  with this ID. Another copy of the extension cannot reach agents.*

The extension's manifest has a fixed key, so its id is the same in every
folder. A copy with another id, one loaded before the key was added or one
with an edited manifest, is another browser to this relay, and its shares
never reach it. All of this is read off the list; nothing extra is stored.

Linking and the connection work over loopback only: the extension must run on
the relay's machine. The relay refuses both when a request came through a
tunnel or a proxy, even one on the same machine. Linking the same extension
again replaces its link (and its key).

<a id="allow"></a>

## The setting and the card

Two things must say yes before an agent reaches a browser:

- **Agents may use linked browsers** (**Settings → Browser link**, off by
  default, a setting of the relay). With it off, every call answers
  `REMOTE_RELAY_BROWSER_DISABLED`, and <kbd>Added in 0.9.41</kbd> no agent gets the
  [tab events](#events).
- **The card.** The first `browser` call of a conversation shows a card with
  the op and the tab: **Allow once** (this call only), **Allow for this
  session** (this conversation's later calls ask nothing, whatever op and
  tab, debug ops included) or **No** (`REMOTE_RELAY_BROWSER_DECLINED`). It
  shows in every [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes): *plan*, *ask*,
  *agent* and *autopilot*. Calls that arrive while the card is open wait for
  it: **Allow for this session** lets them through, **No** refuses them, and
  after **Allow once** each asks on a card of its own. An op that needs debug
  mode says on the card that it can run code in the page and change it.

`relay_tool` reaches a linked browser with the setting on, even when no relay
is paired and agent sessions are off. <kbd>Added in 0.9.44</kbd> Every session has
`relay_tool`, on every provider but Claude Cloud (its sandbox has none, as
before). `list_relays` shows the relay then, with `browser: { linked, connected, tabs }`
(counts only); `relay_info` shows the same.

<a id="modes"></a>

## Tabs and modes

The extension decides what is shared: a tab is shared when you share it
there, in one of two modes, and stays shared until you stop it, pause it or it
expires. The relay keeps the shared tabs from the extension's last report:
`tabId`, `url`, `title`, `site`, `mode`, `paused` and `expiresAt`.

| Op | Mode the tab needs | What it is for |
|---|---|---|
| `status` | none | the extension and its link |
| `tabs` | none | the shared tabs; answered by the relay itself |
| `open` | none | ask you to share a tab (waits up to 2 minutes for you) |
| `dom` | look | the page's elements |
| `styles` | look | computed styles |
| `layout` | look | sizes and positions |
| `scroll` | look | scroll the page or an element |
| `screenshot` | look | a picture of the tab |
| `console` | look | the page's console messages |
| `network` | look | the page's requests |
| `eval` | debug | run JavaScript in the page |
| `cdp` | debug | a Chrome DevTools Protocol command |
| `emulate` | debug | emulate a device, a viewport or a media feature |
| `navigate` | debug | load another address in the tab |
| `reload` | debug | reload the tab |

A tab shared in debug mode takes the look ops as well. A debug op in a tab
the extension last reported in look mode is refused by the relay itself with
the extension's code `DEBUG_MODE_REQUIRED`, and nothing is sent to the
browser. The card comes first: the relay checks the mode after your Allow, so
a tab you switch to debug mode while the card is open counts. What each op
takes is in the extension's own documentation.

The exact call, its timeouts and its error codes are in the
[reference](https://github.com/oar-sh/oar/wiki/relay_tool#browser).

<a id="screenshots"></a>

## Screenshots

A `screenshot` is written to a file on the relay whose agent asked, and the
answer carries `image: { path, width, height, mime, bytes }` instead of the
picture. The agent shows it with a Markdown image of that path. The files
live in `<data folder>/browser-screenshots/<conversation>/`, readable by the
relay's user only (PNG, JPEG or WebP, checked against their first bytes).
They are pruned after each new file and when the relay starts: files older
than 14 days, then the oldest first while all of them together are past 1 GB.

<a id="paired"></a>

## Across relays

An agent on relay A can use a browser linked to relay B:

- **On relay B** (where the browser is): its owner ticks **may use my linked
  browsers** on relay A's row in [**Settings →
  Relays**](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#agents-may) (off by default;
  an inbound-only row has it too), and has **Agents may use linked browsers**
  on.
- **On relay A** (where the agent runs): relay B is
  [unlocked](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#unlock) in the conversation
  and has the permission **Full**. The card shows on A, to you, as for this
  relay's own browsers.

Relay B takes such a call only from a current pairing, with **Accept prompts
from other relays' agents** on, its setting on and A allowed, and shows no
card of its own. A screenshot comes back as data and is written on A. Without
**may use my linked browsers** for A the answer is `REMOTE_RELAY_FORBIDDEN`;
a relay on an older OAR answers `REMOTE_RELAY_UNSUPPORTED`.

<a id="events"></a>

## Tab events

An agent that [watches](https://github.com/oar-sh/oar/wiki/Watching-sessions) with the
events `browser_tab_shared` and `browser_tab_unshared` is woken when you
share a tab or stop sharing one. The events come only when named, and need no
sessions. An unshared tab says why: `closed`, `paused`, `expired` or
`disconnected` (a browser that stays away longer than 30 seconds).

<kbd>Added in 0.9.41</kbd> They follow **Agents may use linked browsers**, like a
`browser` call, because a tab's address and title can say as much as the page
itself. They need no card of their own: a subscribe that names only them
watches no session.

- **Setting off:** a subscribe that names either event is refused with 403
  `REMOTE_RELAY_BROWSER_DISABLED`, before any card, and nothing is stored.
  That holds even when other events are named beside them.
- **Setting switched off later:** switching it off stops new tab events and
  drops the ones this relay still holds: those waiting in the 30-second
  batching, a digest or quiet hours, or for a paired relay's next fetch.
  Switching it on again before they would have gone out brings none of them
  back. The subscription stays. Each event is checked when it happens and
  again when it would go out.
- **Already on its way:** a tab event already written into an event message
  that is waiting in the agent's queue can still reach the agent after the
  switch.
- **Setting on again:** later events come; the ones from while it was off do
  not.
- **On a paired relay:** that relay's own setting must be on, and it must let
  this relay use its linked browsers. Without the setting the answer is
  `REMOTE_RELAY_BROWSER_DISABLED`; without access it is
  `REMOTE_RELAY_FORBIDDEN`. Both are checked again at each event and before
  each fetch. The check covers only events still held on the relay with the
  browser: an event the watching relay has already fetched may still be
  delivered there, with its own batching, digest or quiet hours. The watching
  relay's own setting is about its own browsers and changes nothing here.

Before 0.9.41 the tab events reached a subscription whatever the setting
said.

<a id="log"></a>

## What the relay keeps and logs

Each call leaves one line in the log of the relay that holds the browser, and
a call refused before it got there (the setting, the card, the rate limit, a
locked relay) one in the log of the relay that refused it:

```text
[browser-link] <op> tab=<id> link=<id> conv=<8 characters> from=<relay> → ok|<code> <ms>ms
```

It never holds the op's arguments or its result. Of the extension's key the
relay keeps only a hash; see [Security](https://github.com/oar-sh/oar/wiki/Security#browser-link).

<a id="limits"></a>

## Limits

| Limit | Value |
|---|---|
| A pairing code | once, for 10 minutes |
| Wrong pairing codes or proofs | 10 within a minute lock linking and new connections for the rest of that minute (429 `BROWSER_LINK_LOCKED` with `Retry-After`); this lockout counts nothing toward the relay token's |
| `browser` calls | count toward the 60 `relay_tool` calls a minute of a conversation |
| One message from the extension | 48 MB; a screenshot of about 25 MB fits |
| Screenshots | 14 days, 1 GB in all |

<details>
<summary>The protocol, in short</summary>

For whoever builds or checks an extension:

- **Pairing:** `POST /api/browser-link/pair` with `{ code, extensionId,
  userAgent?, label? }` and the extension's own `Origin`
  (`chrome-extension://<id>`, 32 letters a to p) answers
  `{ key, linkId, relay: { id, name } }`. The relay keeps only the key's
  SHA-256.
- **The socket:** `GET /api/browser-link/socket` (a WebSocket upgrade), from a
  linked extension's `Origin` only. Within 5 s: the relay sends `challenge`
  with a nonce, the extension answers `hello` with an HMAC proof over it made
  with the key's hash, and the relay answers `welcome` with its own proof over
  the extension's nonce. The key itself never travels after pairing.
- **Frames after `welcome`:** the extension sends `state` (its shared tabs),
  `result`, `ping` (every 20 s; the relay answers `pong`) and `bye`; the relay
  sends `call` and `cancel`. A link without any frame for 60 s is dead.
- **Close codes:** 4400 protocol error, 4401 unauthorized (a wrong proof, or
  the link was revoked), 4403 forbidden (another origin), 4409 replaced (one
  live socket per link: a new one closes the old), 4429 locked.
- **Across relays:** relay A sends the call to B with its key
  (`POST /api/remote-browser/call`); B needs `browserAccess` for A. A relay
  that takes such calls says `remoteRelays.browser: 1` in its identity.

</details>

<a id="by-provider"></a>

## By provider

Nothing differs: every provider whose agents have
[`relay_tool`](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider) can use `browser`.

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/browser-link/">oar.sh/docs/agents-together/browser-link/</a>. Changes made here are overwritten.</sub>
