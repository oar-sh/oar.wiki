<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A reverse proxy is a web server of your own that takes the connection from the
browser and hands it to the relay. You need one when you want HTTPS for a relay
on your LAN or on a server, when the relay should live under a sub-path of a
site you already run (`https://example.com/oar/`), or when a tunnel's edge
(for example Cloudflare) sits between the browser and the relay. A proxy on
the relay's own machine works without any setting. A proxy on another machine
needs two or three, shown [below](#other-host). Five `config.json` keys tell
the relay about the proxy, and each one fixes something specific; they are
explained after that.

<a id="requirements"></a>

## What the proxy must do

The relay's page, its API and its live connection all use one port (`3333`
unless you changed `port`). The proxy must:

- **Pass WebSocket upgrades.** The app keeps a Socket.IO connection open to
  the relay, on the path `/socket.io/` (with a prefix, `<prefix>/socket.io/`).
  If upgrades do not get through, the page loads but never shows live updates.
- **Not buffer or time out long-lived connections.** That socket stays open
  for as long as the page is open, and turns stream to it as they happen. Use
  long read and idle timeouts, and do not buffer responses.
- **Pass the `Host` header**, or send `X-Forwarded-Host`. The relay builds the
  address of a [shared link](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#reach) from it, and
  <kbd>Added in 0.9.11</kbd> accepts the live connection only from a page on that
  address (see [`allowedOrigins`](#allowedorigins)). `X-Forwarded-Host` and
  `X-Forwarded-Proto` count only from a proxy the relay [trusts](#trustproxy).
- **Send `X-Forwarded-Proto`** when the proxy ends TLS, so the relay knows the
  browser used HTTPS (see [Cookies and HTTPS](#cookies)), and
  `X-Forwarded-For`, so it knows the client's address.
- **Keep the path as it is.** Do not rewrite it. If you serve the relay under
  a prefix, the relay removes the prefix itself (see [`remotePath`](#remotepath)).
- **Pass JavaScript unchanged.** <kbd>Added in 0.9.33</kbd> The page checks every library
  it loads (marked, KaTeX, highlight.js) against its integrity hash. A proxy or
  tunnel that rewrites or minifies JavaScript answers, or injects into them,
  breaks Markdown rendering: replies show as plain text.

You do not need a cache rule. The relay sends `Cache-Control: no-store` for its
page, its service worker, its manifest and its API, and also
`CDN-Cache-Control: no-store` and `Cloudflare-CDN-Cache-Control: no-store`.
Do not add a rule that caches `/api/shared/*`: shared views poll for new
content, and a cached answer would show viewers an old snapshot.

A minimal Caddy example for a relay on the same machine. Caddy passes
WebSocket upgrades on its own and adds `X-Forwarded-Proto`:

```text
relay.example.com {
    reverse_proxy 127.0.0.1:3333
}
```

For nginx or any other proxy, check its own documentation for how to pass
upgrades and set timeouts, against the list above. For tunnels, see
[SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel) and
[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel); for the access
token, see [Access](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay).

<a id="other-host"></a>

## A proxy on another machine <kbd>Added in 0.9.11</kbd>

The built-in tunnels and a proxy on the relay's own machine reach the relay
over `127.0.0.1`, and the default `trustProxy` believes their forwarded
headers. A proxy on another host, or in another container or VM, is a
different peer. Until you trust it, the relay ignores its `X-Forwarded-For`,
`X-Forwarded-Host` and `X-Forwarded-Proto`, so:

- every visitor has the proxy's address: one [sign-in lockout](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections)
  for all of them, and one address in every [access log](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#access-log) entry;
- new share links start with `http://` and the host the proxy sent;
- the sign-in cookie is not marked `Secure`.

Set three keys in the config file and restart the relay:

```json
{
  "localhostOnly": false,
  "trustProxy": "192.0.2.10",
  "allowedOrigins": ["https://relay.example.com"]
}
```

- `localhostOnly: false` lets the relay listen beyond loopback. Keep the port
  closed to everything but the proxy.
- `trustProxy` is the proxy's address, its subnet, or the number of proxies
  in front of the relay (`1` for one). See [below](#trustproxy).
- `allowedOrigins` is needed only when the proxy rewrites the `Host` header
  and sends no `X-Forwarded-Host`. See [below](#allowedorigins).

A proxy on the relay's own machine needs neither `trustProxy` nor
`localhostOnly: false`, and `allowedOrigins` only if it rewrites `Host`. Under
a URL prefix, set [`remotePath`](#remotepath) too.

<a id="keys"></a>

## The keys that tell the relay about the proxy

All five are in the table on [config.json](https://github.com/oar-sh/oar/wiki/config.json).
Restart the relay after changing them.

<a id="trustproxy"></a>

### `trustProxy`

Default `"loopback"`. It decides whose `X-Forwarded-*` headers the relay
believes. With the default, only a proxy that connects from the same machine
is believed, which is right for Caddy, nginx or `cloudflared` running next to
the relay.

What the relay takes from the headers of a trusted proxy:

- whether the request came over HTTPS, which decides if the sign-in cookie
  carries the `Secure` flag, and the scheme of a new share link;
- the host the browser addressed (`X-Forwarded-Host`), for new share links
  and for the [origin check](#allowedorigins) of the live connection;
- the client's address, for the [sign-in lockout](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections), the presence limit of
  shared views and the [access log](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#access-log) of shared links. The country in that
  log (`cf-ipcountry`) is also read only from a trusted proxy.

If your proxy runs on another machine, the relay sees a non-local peer and
ignores those headers. Give `trustProxy` what Express's `trust proxy` takes:
a hop count (`1`), an address or subnet (`"10.0.0.0/8"`), a list of them, or
`"loopback"`.

> [!WARNING]
> **Only with a proxy in front**
>
> Set `trustProxy` wider than `"loopback"` only when every connection to the
> relay really comes through your proxy. Otherwise anyone who can reach the port
> can send a forged `X-Forwarded-Proto`.

<kbd>Added in 0.9.11</kbd> Every use of a forwarded header follows `trustProxy`. In 0.9.10
the presence limit of shared views and the address of a new share link read
them from any client.

<a id="allowedorigins"></a>

### `allowedOrigins` <kbd>Added in 0.9.11</kbd>

Default `[]`. The live connection (Socket.IO) accepts a browser's handshake
only from the relay's own origin: the `Origin` the browser sends must have the
host the browser addressed, which is `X-Forwarded-Host` when a trusted proxy
sends one and `Host` otherwise. A page on another site cannot use your sign-in
cookie to open a live connection. Clients that send no `Origin`, such as
scripts, are not affected.

A proxy that rewrites the `Host` header to the relay's internal address and
sends no `X-Forwarded-Host` breaks that comparison. List the public origin
then, exactly as the browser shows it, with scheme, host and any port other
than the default:

```json
"allowedOrigins": ["https://relay.example.com"]
```

<kbd>Added in 0.9.27</kbd> The same list counts for writes made with the sign-in cookie:
a write that comes from another origin gets `403 AUTH_CROSS_SITE`.

Without it the page loads and you can sign in, but nothing updates live, and
the relay logs once per origin:

```text
[socket] Refused a handshake from origin https://relay.example.com (host 127.0.0.1:3333); list it in allowedOrigins if a proxy rewrites the Host header
```

<a id="remotepath"></a>

### `remotePath`

Default `""`. Set it to the prefix when the proxy serves the relay under a
sub-path, for example `"/oar"`. A leading slash is added and trailing slashes
are removed.

With it set, the relay:

- takes the prefix off every incoming request, so the proxy passes the path
  **with** the prefix and does not strip it;
- puts the prefix into the sign-in cookie's path, the socket path
  (`/oar/socket.io/`), and the addresses of files and shared links.

Without it, a relay under a prefix cannot find its own files and its socket,
because the page asks for `/socket.io/` and `/api/...` at the root of the
site. Open the relay with a trailing slash (`https://example.com/oar/`).

An installed app belongs to the address it was installed from, so a relay
under a prefix is its own app. See
[Install as an app](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app).

<a id="publichostnames"></a>

### `publicHostnames`

Default `[]`. List the host names that reach the relay itself, for example
`["relay.example.com"]`. The relay uses them in one place: the preview lane
refuses a `previews.publicBaseUrl` on one of these names (or on `localhost`
or `127.0.0.1`), so a previewed app never shares a login cookie with the
relay. If you put the relay behind a proxy on a new name and use
[previews](https://github.com/oar-sh/oar/wiki/Previews), add that name here.

<a id="tunnelmarkerheaders"></a>

### `tunnelMarkerHeaders`

Default `[]`. The names of headers that your proxy or tunnel's edge adds to
every request it forwards. The relay uses them for the
[session-worker path guard](#path-guard) below. `cf-ray`, which Cloudflare adds,
is always on the list. The value can be an array or a comma-separated string.
The environment variable `COPILOT_TUNNEL_MARKER_HEADERS` (comma separated)
adds more names; <kbd>Added in 0.9.11</kbd> the two lists are merged, so
`tunnelMarkerHeaders: []` no longer switches the variable off. See
[Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#tunnel).

> [!NOTE]
> **The status dot**
>
> `tunnelMarkerHeaders` does not turn the status dot amber. The dot is amber
> while the relay's own managed Cloudflare tunnel is connected (see
> [the conversation menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu)). A proxy you run yourself
> never turns it amber.

<a id="path-guard"></a>

## The session-worker path guard

Each agent session runs in a worker on the machine of the relay, and the worker
talks to the relay over a WebSocket on `/api/session-worker/ws` (with a prefix,
`<prefix>/api/session-worker/ws`). A proxy or tunnel forwards every path of its
host name to the relay, so without a guard that path would be reachable from
the internet. Only local workers should use it.

<kbd>Added in 0.9.11</kbd> The guard lets a request to that path through only when it
comes from the relay's own machine and nothing forwarded it:

- the connecting peer is loopback (`127.0.0.1` or `::1`);
- it carries no marker header: `cf-ray`, or one in `tunnelMarkerHeaders`;
- it carries no `X-Forwarded-For`, `Forwarded` or `X-Real-IP`.

Anything else is refused before sign-in is checked:

- a plain request gets `403` with `{"error":"Session worker endpoints are reachable from this machine only"}`;
- a WebSocket upgrade gets `403 Forbidden` and the connection is closed.

Each refusal is logged as `[tunnel-guard] Blocked session-worker path …: not
local (…)`, naming what gave the request away. Local workers connect to
`127.0.0.1` directly, without any of these headers, and are not affected.
Shared links keep working through the tunnel: the guard keys on the worker
path only, not on a request being anonymous.

Cloudflare adds `cf-ray` and Caddy adds `X-Forwarded-For` on its own, so the
guard works with them without a setting; with nginx, send `X-Forwarded-For`
with `proxy_set_header`. A forwarder that
adds nothing at all, such as an SSH reverse tunnel or a bare TCP proxy, looks
like a local process; the path is then protected only by the access token. With
such a forwarder, make it add a header with a fixed non-empty value, for
example `X-Oar-Edge: 1`, and list its name:
`"tunnelMarkerHeaders": ["x-oar-edge"]`. Or refuse the path in front of the
relay.

<a id="localhost-only"></a>

## Endpoints only the relay's machine may use

<kbd>Added in 0.9.11</kbd> Two things answer only requests from the relay's own machine
that no proxy forwarded, by the same rule as the [path guard](#path-guard):

- the session-worker socket, above;
- running an image operation (`POST /api/image-operations/…/execute`), which
  the relay's own workers call. Anything else gets `403` *Image operation
  execution is reachable from this machine only*.

Everything else needs only the access token or a sign-in, from wherever it comes. That
includes [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart), withdrawing a queued restart (the **Cancel**
button on its banner) and [**🚮 Empty queue**](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#empty): any signed-in browser can use them,
also over the LAN and through any proxy or tunnel.

Up to 0.9.10 these three were meant for the relay's machine only, but the
check let everything through a tunnel or a proxy on the same machine, and
refused a direct LAN connection while the page reported success. If remote
users must not restart the relay or empty its queue, have the proxy refuse
`POST /api/relay/shutdown`, `POST /api/relay/shutdown/cancel` and
`POST /api/queue/empty`. [`oar restart`](https://github.com/oar-sh/oar/wiki/The-oar-command#restart) on the relay machine always works.

<kbd>Added in 0.9.27</kbd> The `oar` command's own agent token may also stop the relay
and restart it without waiting (`oar stop`, `oar stop --now`, `oar restart
--now`, `oar uninstall` on a relay without the systemd service), but only
when its call comes straight over loopback. Here that rule is stricter: a
request with `X-Forwarded-For`, `Forwarded`, `X-Real-IP` or
`X-Forwarded-Proto` is refused (`403`) even from `127.0.0.1`, because a relay
behind a proxy on the same machine sees every public request come from there.

<a id="cookies"></a>

## Cookies and HTTPS

The sign-in cookie is `HttpOnly` and `SameSite=Lax`, has the path `/` (or the
`remotePath` prefix) and <kbd>Added in 0.9.27</kbd> no `Domain`, so other hosts of the
same domain do not get it. It holds a [browser
session](https://github.com/oar-sh/oar/wiki/Security#browser-sessions), which lasts 30 days after its
last use. It carries `Secure` when the relay considers the request secure.

- **Proxy ends TLS on the same machine.** The proxy sends
  `X-Forwarded-Proto: https`, the default `trustProxy` believes it, and the
  cookie is `Secure`.
- **Proxy ends TLS on another machine.** Set `trustProxy` as above. Until you
  do, the cookie has no `Secure` flag, though it still works.
- **Mixed setups.** If you also open the relay directly over plain `http` on
  the LAN, that request is not secure, so its cookie has no `Secure` flag; the
  proxied HTTPS requests get the flag. Browsers keep cookies per address.

<a id="checklist"></a>

## Check the setup

1. Open the proxied address in a browser. The sign-in or the conversation list
   appears.
2. Look at the [status dot](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#status-dot): it turns green and the page shows live updates when
   you start a turn. An endless reconnecting state means the WebSocket does
   not get through.
3. Under a prefix, open the address with the trailing slash. The page, its
   styles and the live connection load, and the cookie's path is the prefix
   (look in the browser's developer tools).
4. Create a shared link ([Sharing](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation)). Its address
   uses the public host name and `https`, and the prefix if you set one.
5. Test the guard from outside: request
   `https://relay.example.com/api/session-worker/ws`. You should see `403` and
   a `[tunnel-guard]` line in the relay's log. If you get another answer, your
   proxy adds neither a marker header nor `X-Forwarded-For`.
6. Behind a proxy on another machine: sign in from two devices, and check in
   **Settings → Sharing** that a shared link's [access log](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#access-log) shows the
   viewers' addresses, not the proxy's. If it shows the proxy's, `trustProxy`
   does not match the proxy.

<a id="troubleshooting"></a>

## When it does not work

| What you see | Likely cause |
|---|---|
| The page loads but reconnects forever, or never updates | The proxy does not pass WebSocket upgrades on `/socket.io/`, or closes idle connections. |
| The page loads but nothing updates live, and the log says `Refused a handshake from origin` | The proxy rewrites the `Host` header. List the public origin in [`allowedOrigins`](#allowedorigins), or have the proxy pass `Host` on. |
| Sign-in says *Too many failed sign-in attempts* for everyone at once | The relay does not trust a proxy on another machine, so all visitors share its address and its [lockout](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections). Set [`trustProxy`](#trustproxy). |
| Under a prefix, the page is blank or files are missing | `remotePath` is not set, or the proxy strips the prefix. The proxy must pass it. |
| Under a prefix, you are asked to sign in again and again | The cookie's path is the `remotePath` prefix, so the browser sends it only under that prefix. Open the relay under that prefix, and with the trailing slash. |
| Shared links or file links have the wrong address or no prefix | `remotePath` is unset, or the proxy sends no `Host` or `X-Forwarded-Host` / `X-Forwarded-Proto`, or the relay does not [trust](#trustproxy) the proxy. |
| Share links start with `http://`, or the cookie has no `Secure` flag, behind a proxy on another machine | `trustProxy` is still `"loopback"`. |
| The worker path answers without a `403` through your proxy | The proxy adds neither a marker header nor `X-Forwarded-For`. See [the path guard](#path-guard). |
| The dot never turns amber | Expected: only the relay's own managed Cloudflare tunnel does that. |
| Previews refuse to start on the new name | Add the relay's host name to `publicHostnames`. |

For the first sign-in and the access token, see
[First run](https://github.com/oar-sh/oar/wiki/First-run).

---

<sub>This page mirrors <a href="https://oar.sh/docs/remote-access/reverse-proxy/">oar.sh/docs/remote-access/reverse-proxy/</a>. Changes made here are overwritten.</sub>
