<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A relay has one owner and one relay token (the sign-in box calls it the
access token). Whoever holds it has full control of the relay and, through its
agents, of the user account the relay runs as. <kbd>Added in 0.9.27</kbd> Browsers, agents
and paired relays no longer hold it: each gets a credential of its own with
less reach, described on [Security](https://github.com/oar-sh/oar/wiki/Security). This page says where the
token comes from, how a browser or a script presents it, who can connect at
all, what is reachable without it, and what to do if it leaks.

<a id="token"></a>

## The token

`oar setup` creates the token (43 random letters, digits, `-` and `_`, since
0.9.27 after the prefix `oaro1_`). <kbd>Added in 0.9.27</kbd> The relay keeps only its
SHA-256 hash, in `relay-secrets.json` in its data folder, readable by you only
outside Windows: not in `config.json`, the environment, the command line or the
logs. A token from an earlier version keeps working; the first start of 0.9.27
moves an `authToken` it finds in `config.json` there and takes it out of the
config. See [Where secrets live](https://github.com/oar-sh/oar/wiki/Files-and-folders#secrets).

`oar setup` in a terminal shows a new token once, with a sign-in address and a
QR code: keep it in your password manager. Without a terminal (a service, a script, an agent) nothing prints a token, because that
output goes to logs agents can read. [`oar url`](https://github.com/oar-sh/oar/wiki/The-oar-command#url)
prints the address without a token; `oar url --sign-in` prints a single-use
sign-in link instead. If you have no token and no browser still signed in, run
`oar setup --new-token` in a terminal on the relay host.

A `--token <value>` on the relay's command line is read on the very first
start only, when no token is stored yet. After that it is ignored with a
warning, since other processes on the host can read a command line.

<a id="present"></a>

### Ways to present it

| Way | Used by |
|---|---|
| The sign-in box, **Enter your access token to connect**, then **Connect** | A browser that is not signed in. A wrong token shows *Invalid token*; an empty box shows *Please enter a token*. The box is a form your password manager can fill |
| The `?token=` part of the page's address | A browser, the first time. The page takes the token out of the address bar and exchanges it for a [browser session](https://github.com/oar-sh/oar/wiki/Security#browser-sessions). <kbd>Added in 0.9.11</kbd> It works on the page address only: API, file and asset addresses do not accept a `?token=` |
| A sign-in link, `?signin=…` | <kbd>Added in 0.9.27</kbd> One more browser, once, within 10 minutes, without the token. See [Sign in another device](https://github.com/oar-sh/oar/wiki/Security#another-device) |
| An `Authorization: Bearer <token>` header | Scripts and API calls. It makes no browser session. On the relay host, scripts use an [agent token](https://github.com/oar-sh/oar/wiki/Security#agent-tokens) instead |

The token is never read from a request body or, since 0.9.11, from the query
of a request. If a request carries both a header and the cookie, the relay
uses the header. A wrong value is not skipped: a wrong header is refused even
when the cookie is right.

> [!WARNING]
> **A token in the address**
>
> The first request for the page, `/?token=...`, carries the token in its
> address. So the token can end up in the browser's history, in the logs of a
> reverse proxy or tunnel in front of the relay, and in anything you copy the
> address into. The page removes it from the address bar after loading, and no
> other request takes the token from the address. Prefer the sign-in box or a
> [sign-in link](https://github.com/oar-sh/oar/wiki/Security#another-device) where you can.

> [!NOTE]
> **Scripts that used `?token=`**
>
> Up to 0.9.10 the relay accepted `?token=` on every request. A script that
> fetches API, file or asset addresses with it now gets `401`: send
> `Authorization: Bearer <token>` instead. See
> [Upgrade notes](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-11).

<a id="cookie"></a>

### The sign-in cookie

<kbd>Added in 0.9.27</kbd> The cookie, `copilot_auth`, holds the browser's session, never
the token. It is HttpOnly, so page scripts cannot read it, `SameSite=Lax`,
host-only (other hosts of the same domain do not get it), and `Secure` when
the relay is reached over HTTPS, also behind a TLS proxy the relay
[trusts](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#trustproxy). A session lasts 30
days after its last use and 400 days at most. With the cookie the page also
sends the session's proof key; the cookie alone opens only the attachments,
generated pictures and media a browser loads by itself. A file by path needs
the proof key or a file capability, `k`, which the page adds to the file's
address for at most 10 minutes. See [Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions).

A write that comes with the cookie from another site, a page on another port
of the relay host or a sibling host of the same domain included, gets `403
AUTH_CROSS_SITE`. List extra origins a proxy serves the relay under in
[`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#allowedorigins).

<a id="revoke"></a>

### Signing out and revoking a device

<kbd>Added in 0.9.27</kbd> **Settings → Security** lists every signed-in browser, with
**Sign out** per browser, **Sign out all other browsers** and **Sign out this
browser**. A browser signed out there loses its live connection and its push
notifications at once. See [Settings → Security](https://github.com/oar-sh/oar/wiki/Security#settings).
Signing out does not change the token.

<a id="rotate"></a>

### Rotating the token

<kbd>Added in 0.9.27</kbd> Use **Generate new relay token** in **Settings → Security**,
or in a terminal on the relay host:

```bash
oar setup --new-token
```

`oar setup --new-token` needs a terminal, asks you to type `NEW`, shows the new
token once and restarts the relay (see [oar setup](https://github.com/oar-sh/oar/wiki/The-oar-command#setup)).
Either way:

- **The old token stops working at once.** A script or a paired relay that
  still sends it gets `401`.
- **Signed-in browsers stay signed in**, and agents, their tokens and the
  session workers carry on.
- **Paired relays** that sign in with a key of their own keep working. A
  relay that still calls with this relay's token (an OAR before 0.9.27) needs
  the new pairing link; see [Generating a new relay token](https://github.com/oar-sh/oar/wiki/Security#rotate).
- **Share links and preview links** have their own tokens and are not
  affected.

To lock out every browser as well, generate the new token, sign in with it,
then use **Sign out all other browsers**.

<a id="network"></a>

## Who can connect at all

`localhostOnly` in the config decides where the relay listens:

| `localhostOnly` | Setup option | The relay listens on | Reachable from |
|---|---|---|---|
| `true` (the default) | `oar setup --local`, or answer 1 | `127.0.0.1` | This machine only |
| anything else | `oar setup --lan`, or answer 2 | `0.0.0.0` (all interfaces) | Every device that can reach the machine's address and port |

Only the boolean `true` and the text `"true"` (any case) count as local.
`false`, `null`, `1`, `"yes"` and every other value open the relay to the
network; the default applies only when the key is missing. `oar setup` writes
the key as `true` or `false`. A change needs `oar restart`.

`oar setup`, `oar url` and `oar status` read the key differently: only the
boolean `false` counts as LAN access for them, and `oar doctor` shows
`localhostOnly: no` only for `false`. With a value such as `null` or `"no"`
the relay listens on all interfaces while those commands report *this machine
only*. Keep the key to `true` or `false`. See
[config.json](https://github.com/oar-sh/oar/wiki/config.json).

On a LAN, the token is the only gate: the relay does not check where a
request came from. With access *this machine only*, a phone cannot connect
until you switch on LAN access or use a [tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel). `localhostOnly` does not
affect the managed tunnels, which connect outward from the machine.

A relay that sits behind a [proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy) or tunnel on the same machine can stay
*this machine only*. Which proxies' `X-Forwarded-*` headers the relay
believes is set by `trustProxy` (default `loopback`); that decides whether it
treats a connection as HTTPS and marks the cookie `Secure`.

<a id="table"></a>

## What needs the token

Everything that reads or changes your conversations, files, settings or
agents needs the token, or since 0.9.27 a credential the relay gave out
instead: a browser session, an agent token or a paired relay's key. Below,
"the token" stands for any of them. These are the exceptions, and the whole
list.

| Path | Needs the token? | What it gives |
|---|---|---|
| `/` and `/index.html` | No | The web app and its sign-in box |
| The web app's script, style and icon files, `/sw.js`, `/socket.io/socket.io.js` | No | The app itself, which holds none of your data |
| `/manifest.webmanifest` | No | The install manifest. It carries the [app name](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#name) you set in **Settings** |
| `/shared/<link token>` | No | The page of a [shared conversation](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) |
| `/api/shared/<link token>` and its presence, upload and generated-image routes | No, but a valid, unrevoked link token | Read-only access to that one conversation. See [Sharing](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) |
| Preview links on the preview host | No, but a valid preview token | The previewed app only; the preview host does not serve the relay. See [Previews](https://github.com/oar-sh/oar/wiki/Previews) |
| `POST /api/telegram/<bot id>/webhook` | <kbd>Added in 0.9.42</kbd> No, but a bot in webhook mode and its secret header | A Telegram update for that bot. Anything else, a bot in polling mode included, gets the same empty 401. See [Webhook mode](https://github.com/oar-sh/oar/wiki/Telegram-bots#webhook) |
| `/api/...` (all other routes) | Yes | Conversations, settings, files, status, previews, [pairing](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#pairing) |
| The live connection (Socket.IO) | Yes, and <kbd>Added in 0.9.11</kbd> a browser must open it from the relay's own address | The app's live updates. See [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#allowedorigins) for a proxy that rewrites the host |
| The workers' connection to the relay | Yes | Used by your agents' own processes on this machine |
| Files from your drives and workspace, uploads and generated images by their own address | Yes | A shared viewer cannot load them this way; the shared routes above serve the ones that conversation uses. See [Media and files](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas) |

There is no unauthenticated health or version endpoint: `/api/status`, which
`oar status` calls, needs the token.

Share links and preview links are public by design. The link's random token
is its only protection, so close or revoke them when you are done. Files the
relay serves are sent with a sandbox policy, so a served HTML or SVG file cannot
run script on the relay's origin.

The workers' connection only answers requests from the relay's own machine
that no proxy or tunnel forwarded; anything else is refused with `403` before
the token is checked. Shared links through a tunnel are not affected. See
[The session-worker path guard](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#path-guard).

<a id="protections"></a>

## Protections on sign-in

- For sign-in and the live connection the relay compares tokens in constant
  time.
- <kbd>Added in 0.9.11</kbd> **Ten wrong tokens lock an address out for a minute.** Ten
  wrong tokens from one client address within a minute, in a header, the
  cookie, the sign-in box or a live-connection handshake, make the relay
  answer that address `429` with `Retry-After` until the minute is over, the
  right token included. The sign-in box says *Too many failed sign-in
  attempts. Try again in 42 seconds.* The same wrong value repeated counts
  once, so a tab with an old cookie does not lock you out. <kbd>Added in 0.9.27</kbd> Of
  several sign-in cookies in one request only the first two are read, and each
  that matches nothing counts, so many values in one request are ten guesses
  like any other. The relay logs a line starting with `[auth]` when it refuses
  an address.
- Requests from the relay's own machine that no proxy or tunnel forwarded are
  never counted and never locked out, so the relay's workers and the agents'
  tools keep working.
- The client address is the one the relay [trusts](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#trustproxy). Behind a proxy on
  another machine that the relay does not trust, every client has the proxy's
  address, and one client's wrong tokens lock all of them out.
- The lockout slows guessing; it does not replace a good token. Keep the
  token long and random: `oar setup` generates one; do not replace it with a
  short word.
- The one rate limit on routes that need no token is for shared-conversation
  presence pings: 24 per 10 seconds for each share link and client address.
  <kbd>Added in 0.9.11</kbd> The client address follows `trustProxy`, like the lockout, so
  a client cannot pick its own by sending `X-Forwarded-For`.
- <kbd>Added in 0.9.27</kbd> A wrong or used sign-in link counts toward the lockout like
  a wrong token, and so does a wrong paired relay's key.
- The token is not written to the log. <kbd>Added in 0.9.27</kbd> Every credential of the
  relay (`oaro1_`, `oara1_`, `oars1_`, `oarc1_`, `oarp1_`) is cut out of its
  log by its shape, and the preview proxy never forwards one.

<a id="agents"></a>

## Agents and the token

<kbd>Added in 0.9.27</kbd> Agents do not get the relay token. Every session gets an agent
token of its own, `OAR_AGENT_TOKEN`, which opens the routes agents need and
none of yours: answering question cards, settings, pairings and the like stay
with you. See [What agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens).

An agent still runs as the user the relay runs as, on the relay's machine, so
anything that user can do on the machine, an agent can be asked to do. What
that leaves open is on [What this does not close](https://github.com/oar-sh/oar/wiki/Security#not-closed).

The relay does not tell agents the key or token of a paired relay: agents
reach a paired relay through this relay, which adds it
([Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#addresses)).

<a id="http"></a>

## Plain HTTP on a LAN

With LAN access and an `http://` address, the token and the cookie cross the
network unencrypted. Anyone who can watch that traffic can read the token. Use
it on a network you trust, or put HTTPS in front. The cookie is not marked
`Secure` on plain HTTP.

Installing OAR as an app and push notifications need HTTPS or `localhost`, so
neither works on a plain LAN address: see
[Install as an app](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app) and
[Notifications](https://github.com/oar-sh/oar/wiki/Push-notifications).

<a id="leaked"></a>

## If you think the token leaked

1. Generate a new token: **Settings → Security → Generate new relay token**,
   or `oar setup --new-token` in a terminal on the relay host. The old one
   stops working at once.
2. Sign in with the new token if you need to, then look at **Browsers signed
   in** and sign out every browser you do not recognize, or **Sign out all
   other browsers**.
3. On every relay paired with this one that still calls with the token (an OAR
   before 0.9.27), paste the new pairing link
   ([Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#troubleshooting)).
4. Check where the token was stored: scripts, shell history, the address you
   pasted into a chat, and copies or backups of `config.json` from before
   0.9.27.
5. Stop or renew shared links in **Settings → Sharing**
   ([Your shared links](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#manage)) and close previews you do not recognize. Those
   have their own tokens.
6. If someone could have used the relay while it was exposed, look at what
   its agents did. A token holder can start agents that run commands as the
   relay's user.

---

<sub>This page mirrors <a href="https://oar.sh/docs/remote-access/access/">oar.sh/docs/remote-access/access/</a>. Changes made here are overwritten.</sub>
