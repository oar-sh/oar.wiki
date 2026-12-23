<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/preview-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/preview-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

With `preview` an agent puts something with a web UI on a public link, so you
can open it from your phone or send it to someone: a dev server that listens
on a port of the relay's machine, or a folder of plain files. It can also list
and close the previews of its own conversation.

Ask in plain words: "start the dev server and give me a link", "show me the
built site". The agent is told to use the tool whenever you want to see, try
or share a web UI, and never to send you to `localhost`.

> [!WARNING]
> **A preview link is public**
>
> Anyone who has the link can open the app without signing in. The link's token
> is the only protection. The agent is told to say so when it gives you a link.
> Close a preview when you are done with it.

<a id="what-you-see"></a>

## What you see

- A card for the preview in the conversation's [background-task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel), with
  **Open**, **Copy link** and **Close**.
- A link card in the transcript, on the reply in which the agent published
  it. It shows a `closed` badge once the preview is gone. A shared view of the
  conversation shows the card's label only, never the link.
- Every preview of the relay, across all conversations, under **Settings →
  Previews**, each with a button to close it.
- An `offline` badge on the card when the dev server behind a port preview
  stops answering. The link stays registered: start the server again on the
  same port and the same link works again.

You can do the same without an agent by typing `/preview` in the [composer](https://github.com/oar-sh/oar/wiki/The-composer#slash):

```text
/preview 5173 web app        publish a port
/preview ./dist built site   publish a folder
/preview list                list the previews
/preview close               close one
```

<a id="setup"></a>

## Setting it up

[Previews](https://github.com/oar-sh/oar/wiki/Previews) are off until the relay's operator sets them up. They need a
hostname of their own, separate from the relay's, so that a previewed app can
never reach the relay itself. Three things:

1. A hostname you control that differs from the relay's by name, not only by
   port.
2. A front proxy (Caddy, a Cloudflare Tunnel, …) that points this hostname at
   the preview port.
3. A `previews` block in the relay's [`config.json`](https://github.com/oar-sh/oar/wiki/config.json):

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

Agents have the tool whether or not this is done. Without it, a `create` call
comes back with the reason, and the agent is told to pass that on to you: it
is the operator's fix.

<a id="by-provider"></a>

## By provider

| Provider | |
|---|---|
| Claude, Claude API <kbd>Added in 0.9.18</kbd>, DeepSeek <kbd>Added in 0.9.17</kbd>, Cursor | has the `preview` tool |
| Grok | has the `preview` tool, through OAR's MCP server <kbd>Added in 0.9.4</kbd> |
| GitHub Copilot and OpenAI | no tool. While previews are set up, the agent is told how to call the relay's preview API, with the same rules and its conversation already written into the calls. What you see is the same. |
| Claude Cloud | none: a cloud session runs in a sandbox at Anthropic, and there is no port or folder on your machine to publish |

<a id="actions"></a>

## Actions

| Action | What it does | Parameters |
|---|---|---|
| [`create`](#create) | publish a port or a folder | `port` or `dir`, optionally `label` |
| [`list`](#list) | list this conversation's previews | |
| [`close`](#close) | close one of this conversation's previews | `token`, optional when the conversation has exactly one |

A result is JSON with `"ok": true`, or `"ok": false` and an `error` text. The
tool never fails in another way; a wrong parameter comes back as an `error`
the agent can read.

<a id="create"></a>

### `create`

Publishes either a port or a folder, never both in one call.
<kbd>Added in 0.9.11</kbd> Publishing the same port or folder again in the same
conversation returns the preview that is already live, with the same link and
the label unchanged; the result then says `"existing": true`.

| Parameter | Type | |
|---|---|---|
| `port` | 1024–65535 | the local port of a dev server |
| `dir` | path | a folder to serve as plain files: absolute, or relative to the conversation's working folder |
| `label` | text, up to 120 characters | the name on the preview card |

<a id="create-port"></a>

#### A dev server (`port`)

The relay passes requests through to a server that listens on that port. It
does not start, watch or restart that server; that stays an ordinary
background task of the agent, with its own stop button.

Every preview lives under its own path on the preview hostname. The browser
asks for `/test_<token>/…`; the relay removes that prefix before it passes
the request on, and tells the app the prefix in `X-Forwarded-Prefix`. It does
not rewrite pages. So an app works when the links and asset addresses it
sends out are relative or carry the prefix, while it answers requests without
the prefix. An app that asks for `/assets/app.js` from the root of the host
will not find it.

That is why the agent is told to call `create` **first** and read the
`basePath` from the result before it starts the dev server.

<kbd>Added in 0.9.44</kbd> The tool's own description says what the proxy does: it takes
the prefix off before it passes a request on, so a dev server set to expect
the prefix on every request never matches. Before 0.9.44 it suggested
starting the server with the base path set, such as Vite `--base`, Next.js
`basePath` or an Express mount prefix, which does not fit.
[Previews](https://github.com/oar-sh/oar/wiki/Previews#base-path) shows what does: a build
published as a folder, for Vite and as a Next.js static export; the Vite and
Next.js dev servers behind a small proxy that puts the prefix back; and
Express with its routes at `/`.

```json
{ "action": "create", "port": 5173, "label": "web app" }
```

```json
{
  "ok": true,
  "existing": false,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "token": "0123456789abcdef0123456789abcdef",
  "mode": "port",
  "hint": "Serve the app under /test_0123456789abcdef0123456789abcdef/ (the proxy strips the prefix and sends X-Forwarded-Prefix). Bind the dev server to 127.0.0.1, not 0.0.0.0: the relay's proxy reaches it there and nothing else should. Tell the user the URL and that the link is public."
}
```

<kbd>Added in 0.9.17</kbd> The `hint` also tells the agent to bind the dev server to
`127.0.0.1`, not `0.0.0.0`: the relay's proxy reaches it there, and nothing
else should. Only sessions with the `preview` tool get this line (see [By
provider](#by-provider)). Agents that are taught the preview API instead of
the tool do not: GitHub Copilot and OpenAI, and Grok when the relay runs with
`OAR_MCP_SERVER=0`.

<a id="create-dir"></a>

#### A folder (`dir`)

The relay serves the folder's files itself. Nothing has to run: good for a
build output, a mockup, a single HTML file or a coverage report.

- The folder must be inside the conversation's working folder. This is checked
  again on every request, so a link cannot be made to lead outside later.
- Files and folders whose names start with a dot (`.git`, `.env`) are never
  served, and neither are key files (`*.pem`, `*.key`, `id_rsa…`).
- `index.html` is served for a folder path.
- Relative asset paths work as they are, and so do paths that carry the
  prefix (`/test_<token>/assets/app.js`). Paths from the root of the host
  without it (`/assets/app.js`) do not. So a build made with the prefix as its
  base fits: see [Previews](https://github.com/oar-sh/oar/wiki/Previews#frameworks).
- No WebSocket connections.

```json
{ "action": "create", "dir": "./dist", "label": "built site" }
```

The result has the same fields, with `"mode": "static"`.

<a id="list"></a>

### `list`

Lists the previews of the agent's own conversation, with `token`, `label`,
`url`, `target` (the folder, or `localhost:<port>`), `online` and the
conversation. <kbd>Added in 0.9.14</kbd> Before 0.9.14 the list covered every preview of
the relay; a preview's token is its only protection, so an agent now sees
only its own. The relay-wide list is yours, in **Settings → Previews** and
with `/preview list`. A preview the relay could not check after a restart carries `"unverified": true`
and is not served until the check answers (see
[After a relay restart](https://github.com/oar-sh/oar/wiki/Previews#restart)).

```json
{ "action": "list" }
```

```json
{
  "ok": true,
  "enabled": true,
  "previews": [
    { "token": "0123456789abcdef0123456789abcdef", "label": "web app", "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/", "target": "localhost:5173", "online": true, "conversationId": "3f9c…" }
  ]
}
```

<a id="close"></a>

### `close`

Closes the link. A dev server behind it keeps running.

| Parameter | Type | |
|---|---|---|
| `token` | 32 hex characters | the `token` from `create` or `list`. May be left out when the conversation has exactly one preview. |

With no `token` and several previews in the conversation, the call comes back
with an `error` and the list to choose from.

<kbd>Added in 0.9.14</kbd> An agent closes only its own conversation's previews. The token
of another conversation's preview is refused:

```json
{ "ok": false, "error": "This preview belongs to another conversation; a conversation can close only its own previews. The owner can close it in Settings → Previews." }
```

```json
{ "action": "close", "token": "0123456789abcdef0123456789abcdef" }
```

```json
{ "ok": true, "closed": { "token": "0123456789abcdef0123456789abcdef", "label": "web app" } }
```

<a id="limits"></a>

## Limits

| Limit | Value |
|---|---|
| Previews at a time, whole relay | 8, or <kbd>Added in 0.9.32</kbd> what **Maximum live previews** in **Settings → Previews** is set to, 0 to 128 (until saved, `previews.maxLive`). At 0 every publish is refused |
| Which previews an agent can list and close | its own conversation's <kbd>Added in 0.9.14</kbd> |
| Port | 1024–65535, and never one of the relay's own ports |
| Where a port preview may point | the relay's own machine (loopback), plus hosts the operator lists in `previews.allowedTargetHosts` |
| Where a folder preview may point | inside the conversation's working folder |
| Lifetime | until it is closed or its conversation is deleted. <kbd>Added in 0.9.11</kbd> It survives a relay restart; a port preview ends when the machine reboots, a folder preview when its folder leaves the working folder. A preview does not expire by itself. |
| Label | 120 characters |

Previews are kept apart from the relay: they are served on a separate port
under a separate hostname, where none of the relay's own pages or API exist.
Previews share that hostname with each other, each under its own path.

> [!NOTE]
> **The conversation scope is not a wall**
>
> The relay scopes a preview request to the conversation it names, in the
> `conversationId` query or the conversation header every session worker and
> OAR's MCP server send. <kbd>Added in 0.9.27</kbd> An agent calls with its session's agent
> token (`OAR_AGENT_TOKEN`), which is bound to its conversation, so the relay
> takes the scope from the token, not from the request: without a conversation
> named it lists, publishes and closes that conversation's previews only, and
> naming another one gets `403 AUTH_PERSON_REQUIRED`. The `cli` agent token of
> `oar agent-token` gets no previews at all. <kbd>Added in 0.9.46</kbd> A session whose
> preview tool is switched off in its
> [tool selection](https://github.com/oar-sh/oar/wiki/The-context-window#tools) gets `403 TOOL_DISABLED`,
> read fresh on every request; your own calls are not affected. Only the relay token and your
> signed-in browser see every preview. This keeps agents' tools apart; it is
> not a wall against an agent that sets out to act as another session. See
> [What this does not close](https://github.com/oar-sh/oar/wiki/Security#not-closed).

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/agent-tools/preview/">oar.sh/docs/reference/agent-tools/preview/</a>. Changes made here are overwritten.</sub>
