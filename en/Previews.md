<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A preview puts something with a web UI on a public link: a dev server that
listens on a port of the relay's machine, or a folder of plain files. You open
the link from any device, and you can send it to anyone. The relay is not
exposed: previews are served by a separate listener on a separate hostname.

Typical uses:

- **Open the app on your phone.** The agent starts the dev server, you tap the
  link and try the layout on the real device.
- **Send a link to someone.** A colleague opens a mockup or a built site
  without access to your machine or your relay.
- **Point a webhook at a dev server.** A service that needs a public address
  can call the app you are building.

This page is the guide for owners and operators. The agent's tool, with its
parameters, results and limits, is described on
[preview](https://github.com/oar-sh/oar/wiki/preview).

> [!WARNING]
> **A preview link is public**
>
> The token in the link (128 bits) is the only protection. Anyone who has the
> link reaches the app without signing in. A preview of something with real data
> is a real exposure. Close a preview when you are done.

<a id="isolation"></a>

## How previews are kept apart from the relay

Previews are served by a second HTTP listener on its own port, published on a
hostname of its own. Two things follow:

- **The relay is not on that port.** Its API, its web app, its live connection
  and its share links are not mounted there. Preview traffic cannot reach them,
  because they do not exist on that listener. Creating or closing a preview
  needs a sign-in or a token of the relay and happens on the relay's own port
  only.
- **The hostname differs.** A previewed app runs in another browser origin than
  the relay. Its JavaScript cannot send your relay login cookie and cannot read
  the relay web app's storage.

The hostname has to differ, not only the port. Cookies ignore ports, so
`relay.example.com:3334` would share the login cookie of `relay.example.com`.
The relay refuses to start the lane when the hostnames match.

On top of that, the lane never forwards the relay's login cookie
(`copilot_auth`) or an `Authorization` header that holds the relay's access
token to a previewed app, even when a hand-made request carries them. An
app's own `Authorization` header passes through. <kbd>Added in 0.9.27</kbd> No credential
of the relay is forwarded either: an agent token, a browser session, a sign-in
link or a relay key, recognized by its shape.

Previews do share one hostname with each other, each under its own path. See
[What to keep in mind](#keep-in-mind).

<a id="setup"></a>

## Setting it up

Previews are off until the operator sets them up. There are three steps.

<a id="hostname"></a>

### 1. A hostname

Pick a hostname you control that differs from the relay's by name, for example
`preview.example.com` next to `relay.example.com`. Point its DNS at your front
proxy or tunnel. Previews are namespaced by path, not by subdomain, so one
single-label hostname under a zone you already have is enough. Under
Cloudflare that name is covered by the Universal certificate. A two-label
wildcard such as `*.preview.example.com` would not be, which is why there is no
subdomain per preview.

<a id="proxy"></a>

### 2. A front proxy

The [proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy) sends the preview hostname to the preview listener, which defaults
to the relay's port plus one (`3334` when the relay uses `3333`). Use a port
you fix with `previews.port`; the proxy needs a stable target.

**Caddy**

```text
preview.example.com {
    reverse_proxy 127.0.0.1:3334
}
```

**Cloudflare Tunnel**

Add a second public hostname to the [tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel#previews) you already use (in the Cloudflare
dashboard under *Public Hostnames → Add*, or in the tunnel's `config.yml`):

```yaml
ingress:
  - hostname: preview.example.com
    service: http://127.0.0.1:3334
  - hostname: relay.example.com
    service: http://127.0.0.1:3333
  - service: http_status:404
```

<a id="config"></a>

### 3. The `previews` block

Add the block to the relay's `config.json` and restart the relay (see
[`oar restart`](https://github.com/oar-sh/oar/wiki/The-oar-command#restart)):

```json
{
  "publicHostnames": ["relay.example.com"],
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  }
}
```

| Key | What to put there |
|---|---|
| `publicHostnames` | Every hostname the relay itself answers on. The check against `publicBaseUrl` uses this list (and always `localhost` and `127.0.0.1`), so a hostname you leave out is not checked. |
| `previews.enabled` | `true` to turn the lane on. It is off by default. |
| `previews.port` | The listener's port. Default: the relay's port plus one. `0` picks a free port at each start, which a front proxy cannot follow. |
| `previews.bindHost` | Where the listener binds. Default `127.0.0.1`. Keep it on loopback: the front proxy runs on the same machine. |
| `previews.allowPublicBind` | Only needed when `bindHost` is not loopback. Every preview is then reachable from the network without the proxy. |
| `previews.publicBaseUrl` | The public address of the lane: `https://preview.example.com`. Links are built from it. |
| `previews.allowedTargetHosts` | Hosts besides this machine that a port preview may point at, such as a container or a VM. |
| `previews.maxLive` | Most previews at once, for the whole relay. Default 8. <kbd>Added in 0.9.32</kbd> Only the starting value of **Maximum live previews** in **Settings → Previews**: once you save that slider, it wins. `0` means no new previews. |

Every key, default and edge case is in the table on
[config.json](https://github.com/oar-sh/oar/wiki/config.json#previews).

<a id="env"></a>

#### Environment overrides

`COPILOT_PREVIEWS_ENABLED`, `COPILOT_PREVIEWS_PORT`,
`COPILOT_PREVIEWS_BIND_HOST`, `COPILOT_PREVIEWS_PUBLIC_BASE_URL` and
`COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` override the matching keys. Their
values and what wins over what are on
[Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#previews).

<a id="interlocks"></a>

### When the lane refuses to start

A misconfigured lane never takes the relay down. The relay keeps running and
the lane stays off. None of these checks becomes a warning, because each one
protects the separation described above.

| Reason | Message |
|---|---|
| `publicBaseUrl` is missing or not an `http(s)` address | `previews.publicBaseUrl is required (an http(s) URL on a hostname of your own)` |
| `publicBaseUrl` uses a relay hostname | `previews.publicBaseUrl must use a different hostname than the relay (got <hostname>)` |
| The port is below 1024 | `previews.port must be >= 1024 (got <port>)` |
| The port is the relay's port or its CLI port | `previews.port <port> collides with a relay port` |
| The port cannot be worked out | `previews.port could not be resolved (set previews.port or config.port)` |
| `bindHost` is not loopback | `previews.bindHost <address> is not loopback; set previews.allowPublicBind to override` |

You see it in two places:

- **The relay log**, at start: one line `PREVIEW LANE disabled: <message>` per
  failed check. When the checks pass, the log says
  `[preview] listener on http://127.0.0.1:3334 → https://preview.example.com`.
  Where the log is: [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders).
- **The answer to a publish request.** The API answers 503 with
  `Preview lane failed its startup checks` and the messages in `details`. The
  agent's `preview` tool passes this on, and the agent is told to tell you.
  When `previews.enabled` is not set the answer is
  `Preview lane is disabled (set previews.enabled and previews.publicBaseUrl)`,
  and the log has no line.

**Settings → Previews** and the `/preview` notice do not show the reason. The
settings tab lists the previews that exist, and the notice says only that the
publish failed (see [`/preview`](#command)). Look in the relay log.

If the port is taken by another program, the checks pass but the listener
cannot bind. The log then says
`PREVIEW LANE failed to bind :<port> — <reason>`. The lane is up as far as the
API is concerned, but nothing answers on the preview port, so the links do not
open. Free the port or set another `previews.port`.

<a id="publish"></a>

## Three ways to publish

<a id="ask"></a>

### Ask the agent

Say what you want: "start the dev server and give me a link", "show me the
built site". The agent uses the `preview` tool, or the relay's preview API
where a provider has no tool. It tells you the link and that the link is
public. Which providers have the tool is in the
[table on the reference page](https://github.com/oar-sh/oar/wiki/preview#by-provider).

<a id="command"></a>

### `/preview` in the composer

The command runs in your browser against the relay. It works with every
provider and costs no agent turn. It runs when nothing is attached to the
message. The notice appears in the conversation.

| You type | What happens |
|---|---|
| `/preview 5173 web app` | Publishes port 5173 with the label "web app". Prints `Preview published: <url>`. |
| `/preview ./dist built site` | Publishes the folder `./dist` as a static preview, label "built site". The first word is the folder, so it cannot contain a space. Prints `Preview published: <url>`. |
| `/preview list` | Lists every preview of the relay, one per line: first 8 characters of the token, the label, the port or folder, ` — offline` if it is, and the link. Prints `No live previews.` if there are none, and `The preview lane is disabled on this relay.` when it is off. |
| `/preview close` | Closes the preview of this conversation. With none, prints `No live previews in this conversation.` With several, prints the matches and asks for a longer prefix. |
| `/preview close 3f9c` | Closes the preview whose token starts with those 4 to 32 hex characters, in any conversation. Prints `Preview closed: <label>`. With no match: `No preview matches "3f9c".` |
| `/preview` | Prints the usage line, as does anything it cannot read. |

A first word made of digits is always a port, and a port outside 1 to 65535
prints the usage line. For a folder named `8080` type `./8080`.

If publishing fails, the notice is the same for every cause (a wrong port, a
folder outside the working folder, a full lane, a disabled lane):

```text
Preview failed — check the port/path, or whether the preview lane is enabled (Settings → Live previews).
```

The exact reason is not shown. The list is on [**Settings → Previews**](https://github.com/oar-sh/oar/wiki/Settings#previews), under
the heading **Live previews**. To see the reason, call the API (below) or
look at the table in [Troubleshooting](#troubleshooting). If the relay cannot
be reached, the notice is `Preview command failed — could not reach the relay.`
The command menu and its keys are on
[Composer](https://github.com/oar-sh/oar/wiki/The-composer#slash).

<a id="api"></a>

### The API

Everything above uses the same API on the relay's port. <kbd>Added in 0.9.27</kbd> An
agent or a script on the relay host sends its [agent
token](https://github.com/oar-sh/oar/wiki/Security#agent-tokens) as a bearer token,
`Authorization: Bearer $OAR_AGENT_TOKEN`; a session's agent token reaches only
its own conversation's previews, and the relay takes the conversation from it.
Register first, so you know the base path,
then start the app so it fits under that path (see
[Making an app work under the preview's path](#base-path)):

```bash
curl -sX POST http://127.0.0.1:3333/api/previews \
  -H "authorization: Bearer $OAR_AGENT_TOKEN" -H 'content-type: application/json' \
  -d '{"port":5173,"label":"web app"}'
```

```json
{
  "ok": true,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "preview": { "token": "0123456789abcdef0123456789abcdef" },
  "existing": false
}
```

`existing` is `true` when the conversation already had a live preview of the
same port or folder and you got that one back.

| Request | Purpose |
|---|---|
| `POST /api/previews` | `port` or `dir` (not both), optionally `conversationId`, `host`, `label`. |
| `GET /api/previews` | All previews. `?conversationId=`, or the conversation header a session worker sends, narrows it to one conversation. |
| `DELETE /api/previews/<token>` | Closes one. The dev server is untouched. <kbd>Added in 0.9.14</kbd> A request that names a conversation (as for `GET`) may close only that conversation's previews; another's is refused (403). |

<a id="base-path"></a>

## Making an app work under the preview's path

Every preview lives under `/test_<token>/` on the shared preview hostname. The
rule that follows from what the proxy does:

- The browser asks for `/test_<token>/…`.
- The app receives the path **without** that prefix.
- So the app must put links and asset URLs in its pages that either carry the
  prefix or are relative, and it must still answer requests that do not carry
  it.

What the proxy does on the way:

| The proxy | |
|---|---|
| Removes the prefix | The app receives the path after `/test_<token>`, with the query. A visit to the bare `/test_<token>` is redirected (301) to the same address with a trailing slash, so relative URLs resolve inside the preview. |
| Sends `X-Forwarded-Prefix` | The prefix without a trailing slash. |
| Sends `X-Forwarded-Host` | The `Host` the preview listener received. |
| Sends `X-Forwarded-Proto` | The one the front proxy sent; `https` if it sent none. |
| Sends `X-Forwarded-For` | The address of whoever connected to the listener. Behind a front proxy on the same machine that is the proxy. |
| Sets `Host` | To the app's own address (`127.0.0.1:5173`), for dev servers that check it. |
| Rewrites `Location` | A redirect to `/x` becomes `/test_<token>/x`, as does an absolute redirect to the app's own address. A redirect that already carries the prefix, a `//` one, a relative one or one to another site is left alone. |
| Scopes `Set-Cookie` | The cookie gets `Path=/test_<token>/` and loses `Domain`, so one preview's cookies do not reach another. A cookie named `copilot_auth` is dropped. |
| Marks responses | `X-Robots-Tag: noindex, nofollow, noarchive`, and it drops `Service-Worker-Allowed`. |

It does **not** rewrite page, stylesheet or script bodies. An app that writes
`/assets/app.js` into its HTML asks the root of the preview hostname, where no
preview lives, and the browser gets the `No such preview` page (404). That is
the sign that the app does not know its prefix.

Below, `PREVIEW_BASE` stands for the `basePath` that publishing returned
(`/test_<token>/`). You set it yourself when you build or start the app.

<a id="frameworks"></a>

### What works

- **Relative URLs.** An app whose pages use `./assets/app.js` style addresses
  works as it is: the page is at `/test_<token>/`, so they resolve inside the
  preview. This follows from how the proxy works; it was not tried per
  framework.
- **Reading the prefix.** An app that routes on unprefixed paths and builds its
  links from `X-Forwarded-Prefix` fits the rule exactly. See
  [Express](#express).
- **A built site.** Build with the prefix as its base, then publish the output
  folder as a [static preview](#static). Requests for
  `/test_<token>/assets/…` are served from the folder, so prefixed and
  relative URLs both work. Publish the output folder first, while it is still
  empty if you like, to learn the prefix, then build into it. See
  [Vite](#vite) and [Next.js](#nextjs).

<a id="frameworks-not"></a>

### What does not work as is

A setting that makes the app expect the prefix on **every** request, such as a
dev server's base path or a router mounted at the prefix, never matches,
because the prefix is gone by the time the request arrives.

- **Vite dev server with `base` set to the prefix (`--base`).** The dev server
  handles only paths that start with `base`. It answers a request for `/` with
  a redirect to `base`, which loops through the proxy. Other unprefixed
  requests get a 404 that says the server has a public base URL. Hot reload
  listens only at the path under `base`, which the stripped request does not
  match. Publish a build as a folder instead, or run the dev server behind the
  [re-prefix proxy](#re-prefix-proxy). See [Vite](#vite).
- **`next dev` with `basePath`.** It answers 404 to every request, because
  none carries the prefix. Publish a static export instead, or run it behind
  the [re-prefix proxy](#re-prefix-proxy). See [Next.js](#nextjs).
- **Express with the router mounted at the prefix**
  (`app.use(PREVIEW_BASE, router)`). The app receives `/x`, not
  `/test_<token>/x`, so the mount never matches. Mount the routes at `/`, as
  under [Express](#express).

SvelteKit sets its base with `kit.paths.base`. It was not checked against the
preview listener. SvelteKit runs on Vite, so expect the same as there: a
static build published as a folder fits, and the dev server needs the
[re-prefix proxy](#re-prefix-proxy).

<a id="vite"></a>

### Vite

Use this config, publish `dist/` as a folder, and build with
`PREVIEW_BASE=/test_<token>/ vite build`:

```js
// vite.config.js
export default defineConfig({ base: process.env.PREVIEW_BASE || '/' });
```

The dev server with `base` set to the prefix does not fit on its own (see
[What does not work as is](#frameworks-not)). Run it behind the
[re-prefix proxy](#re-prefix-proxy): pages, modules and the hot-reload
WebSocket all connect through it. A live update in a browser was not checked.

<a id="nextjs"></a>

### Next.js

A static export, published as a folder:

```js
// next.config.mjs
const base = (process.env.PREVIEW_BASE || '').replace(/\/$/, '');
export default { output: 'export', basePath: base, trailingSlash: true };
```

Create `out/`, publish it with `{"dir": "out"}`, then run
`PREVIEW_BASE=/test_<token>/ next build`. Pages, links and `/_next/` assets
all land under the prefix. Build again after a change. An export has no
server-side features; the Next.js guide to static exports lists them.

`next dev` works behind the [re-prefix proxy](#re-prefix-proxy), with
`basePath` and `assetPrefix` both set to the prefix without its trailing
slash. Hot reload there was not checked.

<a id="express"></a>

### Express

Mount the routes at `/`, since the app receives unprefixed paths, and build
links from `X-Forwarded-Prefix`:

```js
app.use((req, res, next) => {
  res.locals.base = `${req.get('x-forwarded-prefix') || ''}/`;
  next();
});
// in a template: <link rel="stylesheet" href="<%= base %>style.css">
```

Redirects need no prefix: the proxy rewrites `Location`.

<a id="re-prefix-proxy"></a>

### The re-prefix proxy

A dev server that answers only under its base path can run behind a small
proxy that puts `X-Forwarded-Prefix` back in front of the path, for requests
and for WebSocket upgrades (hot reload). Publish the proxy's port, not the dev
server's: publish 5174, start the dev server on 5173 with `PREVIEW_BASE` set
to the returned `basePath`, then run `node preview-prefix.mjs 5174 5173`.

```js
// preview-prefix.mjs <port> <dev-server-port>
import http from 'node:http';
import net from 'node:net';

const [port, target] = process.argv.slice(2).map(Number);
const prefixed = (req) => {
  const prefix = req.headers['x-forwarded-prefix'];
  return prefix && !req.url.startsWith(`${prefix}/`) ? prefix + req.url : req.url;
};

const server = http.createServer((req, res) => {
  const upstream = http.request(
    { host: '127.0.0.1', port: target, method: req.method, path: prefixed(req), headers: req.headers },
    (answer) => { res.writeHead(answer.statusCode, answer.headers); answer.pipe(res); },
  );
  upstream.on('error', () => { res.writeHead(502); res.end(); });
  req.pipe(upstream);
});

server.on('upgrade', (req, socket, head) => {
  const upstream = net.connect(target, '127.0.0.1', () => {
    const lines = [`${req.method} ${prefixed(req)} HTTP/1.1`];
    for (let i = 0; i < req.rawHeaders.length; i += 2) lines.push(`${req.rawHeaders[i]}: ${req.rawHeaders[i + 1]}`);
    upstream.write(`${lines.join('\r\n')}\r\n\r\n`);
    upstream.write(head);
    upstream.pipe(socket).pipe(upstream);
  });
  upstream.on('error', () => socket.destroy());
  socket.on('error', () => upstream.destroy());
});

server.listen(port, '127.0.0.1');
```

> [!NOTE]
> **Publish first when the app needs the prefix**
>
> An agent calls `create` before it starts the dev server, so the app can be
> given the prefix if it needs it. For an app that works with relative URLs the
> order does not matter.

<a id="static"></a>

## Static previews

With `dir` instead of `port` the relay serves a folder itself. Nothing has to
run, which suits a build output, a mockup, a single HTML file or a coverage
report.

- The folder is taken from the conversation's working folder (absolute, or
  relative to it) and must be inside it. A preview published with no
  conversation uses the relay's own working folder. This is checked when you publish and
  on every request, so a symlink made later cannot lead out.
- `index.html` is served for a folder path. Nothing is cached.
- Never served: files and folders whose names start with a dot (`.git`,
  `.env`) and key files (`*.pem`, `*.key`, names starting with `id_rsa`,
  `id_ed25519`, `id_ecdsa` or `id_dsa`).
- Relative asset paths work. So do ones that start with the preview's prefix.
  Root-absolute ones (`/assets/app.js`) do not.
- A folder without an `index.html`, and any missing file, gets a `Not found`
  page (404).
- A static preview is always `online` and refuses WebSocket connections.

<a id="manage"></a>

## Managing previews

- **The card in the background tasks panel.** Each preview of the
  conversation has a card with its label, the port, a note that the link is
  public, an `online` or `offline` badge once the relay has checked it, and the
  buttons **Open**, **Copy link** and **Close**. The panel is
  described on [Background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks).
- **A link card in the transcript.** When a preview is published while a turn
  of the conversation is running, the reply carries a link card, whether the
  agent or you with `/preview` published it. A preview published between turns
  has no transcript card. Once the preview is gone, the card shows a `closed`
  badge and no link.
  A [shared conversation](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer) shows the card with its label only, and
  every preview link quoted in its text reads `[preview link removed]`.
- **Settings → Previews.** The list **Live previews** shows every preview of
  the relay, from all conversations, with the first 8 characters of the
  conversation id and <kbd>Added in 0.9.11</kbd> when it was published and last opened.
  Close one here when you have left its conversation. <kbd>Added in 0.9.32</kbd> The
  slider above it, **Maximum live previews**, sets how many may be live. See
  [Settings](https://github.com/oar-sh/oar/wiki/Settings#previews).

`offline` and `closed` are different. The relay checks every port preview
every 15 seconds, by trying to connect to the port (and once straight away
when you publish). When nothing answers, the card shows an `offline` badge
and the note "offline — dev server not responding". The link stays valid:
start the server again on the same port and the same link works. `closed`
means the preview is gone and the link no longer resolves.

Closing a preview ends the link only. The dev server keeps running as the
background task it is.

A preview does not expire by itself. It ends when you close it, or
<kbd>Added in 0.9.11</kbd> when you delete its conversation (also through a rebuild of the
relay's cache). Archiving a conversation keeps its previews live, in
**Settings → Previews**.

Publishing the same port or folder again in the same conversation returns the
preview that is already live, with the same link and the label unchanged,
instead of a new one.

At most 8 previews live at a time, for the whole relay.
<kbd>Added in 0.9.32</kbd> **Maximum live previews** in **Settings → Previews** changes
that, from 0 to 128, without a restart; until you save it, `previews.maxLive`
is the limit. Lowering it closes nothing: new previews are refused until
fewer are live. At 0 no new preview is published. Only you can change the
limit; an agent can read it but not save it. The refusal names the three
oldest, with when each was published and last opened, and how to close them.

<a id="restart"></a>

### After a relay restart <kbd>Added in 0.9.11</kbd>

Previews survive a relay restart, an update or a crash: the relay keeps them
in its database and restores them when it starts, so a link you handed out
keeps working. Each one is checked again first, and ends when the check finds
it no longer valid:

- a **folder** preview whose folder is gone, or no longer inside its
  conversation's working folder;
- a **port** preview after the machine rebooted: the dev server is gone, and
  the port may later belong to something else;
- a preview whose conversation no longer exists.

Linux and macOS report a reboot reliably. On Windows a **Restart** counts as
one, but with *fast startup* on (the Windows default) **Shut down** and power
on does not: a port preview from before comes back and reaches whatever
listens on its port then. Close previews you no longer need.

A check that cannot answer, because the database is busy or the folder cannot
be read for another reason than being gone, does not end the preview. It is
not served meanwhile: **Settings → Previews** and the tool's `list` show it as
not served (`unverified`), it counts towards the limit, and it can be closed.
The relay checks it again every 15 seconds and serves it again under its link
as soon as the check answers; publishing the same port or folder again in its
conversation does that at once. After ten minutes without an answer the
preview ends, and the log says so.

A port preview is also probed once right after the start, so its `online` or
`offline` badge is current. The relay's log names a preview by a short hash,
never by its token. See also
[What a restart keeps and what it loses](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#survives).

<a id="websockets"></a>

### WebSockets

A port preview passes WebSocket connections through under the same prefix,
with the prefix removed as for any request, so an app's own sockets work when
the browser connects through the preview link. A dev server whose hot reload
listens only under its base path needs the
[re-prefix proxy](#re-prefix-proxy), which puts the prefix back on WebSocket
upgrades too. A static preview, and an unknown or closed
link, answer a WebSocket request with 404. If the app answers the upgrade with
an ordinary response, the browser gets that status. If the app is down, 502.

<a id="keep-in-mind"></a>

## What to keep in mind

- **Previews share an origin with each other.** Cookies are scoped to each
  preview's path and the tokens cannot be guessed, but two previews are not as
  separate from each other as each one is from the relay.
- **Only your own machine, by default.** A port preview may point at loopback
  addresses only, plus the hosts in `previews.allowedTargetHosts`. The relay's
  own ports are always refused, since publishing one would put the relay's
  login page on the public hostname.
- **The relay does not run the app.** It never starts or restarts a dev
  server. If the server stops, the card goes `offline`.

<a id="by-provider"></a>

## By provider

Previews look the same on every provider; only the way an agent publishes
differs, as the [reference page](https://github.com/oar-sh/oar/wiki/preview#by-provider)
shows. `/preview` and **Settings → Previews** work with all of them.

<a id="troubleshooting"></a>

## Troubleshooting

| What you see | Cause and fix |
|---|---|
| The agent or the API answers `Preview lane is disabled` or `Preview lane failed its startup checks` (503) | The lane is off or refused to start. Read the `PREVIEW LANE disabled` lines in the relay log, fix `previews`, restart the relay. See [When the lane refuses to start](#interlocks). |
| The link shows a `Preview upstream unreachable` page (502) | Nothing listens on the port, or the connection failed. Start the dev server again on the same port and reload; the link stays valid. |
| Assets are missing or the page is blank, and requests for `/assets/...` get `No such preview` (404) | The app writes root-absolute paths. Make it emit relative or prefixed URLs ([rule](#base-path)). |
| The page loads in a loop, or the app answers 404 to every request or with a note about a "public base URL" | The app expects the prefix on every request, but the proxy removes it ([what does not work](#frameworks-not)). Publish a build as a folder, or put the [re-prefix proxy](#re-prefix-proxy) in front of the dev server. |
| `No such preview` on the whole link | The link is unknown or closed, its conversation was deleted, or a restart found it no longer valid ([after a restart](#restart)). Publish again. |
| A preview shows as not served (`unverified`) | The relay could not check it at its start. It is checked again every 15 seconds; publishing the same target again in its conversation brings it back at once. |
| The link does not open at all | The front proxy or DNS is not set up, or the listener could not bind its port (`PREVIEW LANE failed to bind` in the log). |
| The card says `offline` | The dev server has stopped answering. Start it again on the same port. |
| `Too many live previews (max 8, set in Settings → Previews); previews stay until closed. Oldest: …` (429) | Close one in **Settings → Previews**, with `/preview close`, or with `DELETE /api/previews/<token>`; an agent can close its own conversation's with the tool's `close` action; or raise **Maximum live previews**. |
| `No new previews: the maximum number of live previews is set to 0, so previews are switched off.` (429) | <kbd>Added in 0.9.32</kbd> **Maximum live previews** is at 0, or `previews.maxLive` is `0` and the slider was never saved. Raise the slider in **Settings → Previews**. |
| `Port <n> belongs to the relay and cannot be previewed` (400) | You gave the relay's port, its CLI port or the preview port. Publish the dev server's port. |
| `Target port must be between 1024 and 65535` (400) | Use a higher port. |
| `Target host ... is not loopback and not in previews.allowedTargetHosts` (400) | Add the host to `previews.allowedTargetHosts`. |
| `dir must live inside the workspace root (...)`, `Directory not found: ...` or `Not a directory: ...` (400) | The folder must exist and be inside the conversation's working folder. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/files/previews/">oar.sh/docs/files/previews/</a>. Changes made here are overwritten.</sub>
