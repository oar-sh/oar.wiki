<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`config.json` is the relay's own configuration file: its port, who may reach
it, the timers that decide when a turn counts as stuck, and
the optional tunnels and [preview lane](https://github.com/oar-sh/oar/wiki/Previews). `oar setup` creates it. You edit it by
hand for everything setup does not ask about.

Most of what you set in the web UI is not in this file. See [Settings in the
web UI and the environment](#ui-and-env).

<a id="location"></a>

## Where the file is

| Install | Path |
|---|---|
| Global install on macOS, Linux and WSL | `~/.oar/config.json` |
| Global install on Windows | `%APPDATA%\oar\config.json` |
| Global install with `OAR_STATE_ROOT` set | `config.json` in that folder |
| Git checkout | `server/config.json` in the checkout |

`OAR_STATE_ROOT` moves the whole state folder of a global install (config,
data and logs); see [Where OAR keeps its files](https://github.com/oar-sh/oar/wiki/Install#files).

`COPILOT_WEB_RELAY_CONFIG` points the relay at one file, wherever it is, but
only where the relay is started without `oar`'s own launcher, with `node
server/server.js`. `oar setup`, `oar start`, `oar restart` and the service
always use the install's own `config.json`, whatever the variable says. See [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables).

The relay keeps the file readable by its owner only (mode `0600` on macOS and
Linux). <kbd>Added in 0.9.27</kbd> It holds no token: the relay keeps only the token's
hash, in `relay-secrets.json` in the data folder (see
[The relay token](https://github.com/oar-sh/oar/wiki/Security#relay-token)). A copy of the file from an
earlier version still holds the token in plain text: treat such a copy like a
password.

<a id="writers"></a>

## Who writes it

- **`oar setup`** writes `localhostOnly` and `port`, and keeps every
  other key as it finds it. A file it creates, or one that lacks them, also gets
  `pollIntervalMs`, `processingTimeoutMs` (`600000`) and `conversationSessionMode`.
  See [`oar setup`](https://github.com/oar-sh/oar/wiki/The-oar-command#setup) and
  [first run](https://github.com/oar-sh/oar/wiki/First-run#setup).
- **The relay** writes `cliBinaries` when you install or update a provider CLI
  from **Settings**. It changes only that key. If it cannot read the file as
  JSON, it refuses to write and keeps the binding for the running process only.
- **The relay** creates the file when none exists at start-up, with port `3333`, `localhostOnly: true`, `pollIntervalMs` and
  `conversationSessionMode`. <kbd>Added in 0.9.28</kbd> It no longer removes a `features`
  key left over from older releases (see
  [Deprecated, ignored and internal keys](#legacy)).
- **You**, in any text editor.

<a id="editing"></a>

## Editing it by hand

The file is one JSON object. Keys you leave out take their defaults, and a
nested block such as `previews` is read as a whole. Edit it, then restart the
relay: **the relay reads the file once, at start-up.** Nothing a running relay
holds changes when you save the file. Restart with `oar restart` (global
installs), or with
**🌄 Restart web relay** in a conversation's [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart).

- **An unknown key** is ignored and kept. Setup and the relay's own writes
  leave it in place.
- **Invalid JSON** does not stop the relay. It logs `Failed to read
  config.json, using defaults.` and runs with the defaults: port 3333 and this
  machine only. <kbd>Added in 0.9.27</kbd> The token is not affected: it is not in this
  file. A second
  reader, the one that chooses the data folder, falls back to the default
  folder. The relay does not touch the broken file.
- **A wrong value** is handled key by key. The defaults below are what the
  relay uses when a timer or limit is missing or unusable. The tunnels and the
  preview lane stay off and log the reason; the relay itself keeps running.
- **The command line wins over the file** for one run: `--port <number>` on
  `node server/server.js` overrides `port` and is never saved to the file. A
  `--port` that is not a number from 1 to 65535 is ignored with a warning.
  <kbd>Added in 0.9.27</kbd> A `--token <value>` is read on the very first start only,
  when no token is stored yet, and becomes the relay token; after that it is
  ignored with a warning.

> [!WARNING]
> **Do not run oar setup on a file that is not valid JSON**
>
> `oar setup` reads a file it cannot parse as missing. It then writes a new
> `config.json` over it, and every other key in the old file is
> lost. Fix the JSON first. Keep a copy of a file you edit by hand.

<a id="network"></a>

## Network and access

| Key | Type | Default | What it does |
|---|---|---|---|
| `authToken` | string | none | <kbd>Added in 0.9.27</kbd> Gone. One found here at a start, from an earlier version or put back by hand, is moved into `relay-secrets.json` as a hash and taken out of the file; one put back by hand is reported as *The relay token was changed outside OAR*. See [The relay token](https://github.com/oar-sh/oar/wiki/Security#relay-token). |
| `port` | number | `3333` | The HTTP and WebSocket port, a whole number from 1 to 65535. |
| `localhostOnly` | boolean | `true` | `true` binds the relay to `127.0.0.1` so only this machine reaches it. Any other value, including `false`, `null`, `1` and `"yes"`, binds to all interfaces (`0.0.0.0`) so your LAN can reach it. Only `true` and the text `"true"` (any case) count as on; the default applies only when the key is missing. It does not affect the tunnels below. |
| `remotePath` | string | `""` | A path prefix, when a [reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy) serves the relay under a subpath, for example `/oar`. A leading slash is added and trailing slashes are removed. The relay takes the prefix off incoming requests, and puts it into the sign-in cookie's path, the socket path, and the addresses of files and [shared links](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation). |
| `trustProxy` | Express `trust proxy` value | `"loopback"` | Which proxies may set the `X-Forwarded-*` headers the relay believes. The client address (rate limits, the [sign-in lockout](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections), the [share access log](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#access-log)) and the host and scheme of new share links are read through it, so a direct client cannot forge them. <kbd>Added in 0.9.27</kbd> So is whether the sign-in cookie is marked `Secure`: behind a proxy that ends HTTPS, only when the proxy is trusted here and sends `X-Forwarded-Proto: https`. The default suits a proxy or tunnel on the same machine. Use a hop count (`1`), an address or subnet (`"10.0.0.0/8"`), or a list of them when a proxy on another host forwards to the relay ([Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#trustproxy)). |
| `allowedOrigins` | string array | `[]` | <kbd>Added in 0.9.11</kbd> Extra browser origins (scheme, host, and a port other than the default, such as `"https://relay.example.com"`) that the live Socket.IO connection accepts besides the relay's own, and <kbd>Added in 0.9.27</kbd> that may write with the sign-in cookie. Needed for a proxy that rewrites the `Host` header. See [Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#allowedorigins). |
| `publicHostnames` | string array | `[]` | Hostnames that reach the relay itself. The preview lane refuses a `previews.publicBaseUrl` on one of them (also `localhost` and `127.0.0.1`), so a previewed app never shares a login cookie with the relay. |
| `tunnelMarkerHeaders` | string array | `[]` | Extra header names that a [tunnel's](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel) edge adds to traffic. A request that carries `cf-ray` or one of these headers cannot reach the session-worker paths (the sockets your own agents' workers use, which only run on this machine). `cf-ray` is always on the list. A comma-separated string works too. The names in the environment variable `COPILOT_TUNNEL_MARKER_HEADERS` (comma separated) are added to these; an empty list here does not switch them off. |
| `pushVapidSubject` | string | `mailto:copilot-remote@example.com` | The contact address the relay sends to push services with Web Push requests ([notifications](https://github.com/oar-sh/oar/wiki/Push-notifications)). Set it to a `mailto:` address of your own. |
| `sharedPresenceMaxPerConversation` | number | `200` | Most live viewers counted for one [shared conversation](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#watchers) link. At least 1. When it is reached, the longest-idle viewer is dropped to make room. |
| `sharedPresenceMaxGlobal` | number | `5000` | Most live shared-link viewers counted in total, same rule. Never lower than the per-conversation limit. |

For the first connection, the token and LAN access, see
[first run](https://github.com/oar-sh/oar/wiki/First-run).

<a id="turns"></a>

## Turns and timers

| Key | Type | Default | What it does |
|---|---|---|---|
| `processingTimeoutMs` | number, ms | `600000` | How long a turn may go without a sign of life from its worker before the relay puts it back in the queue. It is not a limit on a turn's length. A value of 0 or less uses the default. See [When a turn is stuck](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck). |
| `maxRequeueRetries` | number | `5` | How often one message may be attempted before it fails for good. At least 1. See [Requeueing](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#requeue). |
| `openaiImageGenerateTimeoutMs` | number, ms | `180000` | <kbd>Added in 0.9.25</kbd> How long an [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-failures) turn waits for OpenAI to make a new picture, its stream of previews included, before it tries once more and then gives up. Above `300000`, Node's HTTP client may end a request first: it waits at most 5 minutes for the answer's headers. A value of 0 or less uses the default. Read when the relay starts. |
| `openaiImageEditTimeoutMs` | number, ms | `300000` | <kbd>Added in 0.9.25</kbd> The same for an edit: a turn with attached or generated images. |
| `contextIndicatorMode` | `"default"` or `"bar"` | `"default"` | How the composer shows how full the [context](https://github.com/oar-sh/oar/wiki/The-context-window#indicator) is, as a line along its top edge. `default` is a full-width line whose colour moves from green to red as the context fills. `bar` is the same line growing from the left to the share of context used. Any other value, in any case, is `default`. |

The max turn duration, the background task timeout and the stall watches are
not here: see [When a turn is stuck](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).

<a id="restart"></a>

## Restarts and shutdown

No key here shapes the relay's own restart ([**🌄 Restart web
relay**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart), `oar restart`); see
[Restarts and resume](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming).

Before 0.9.28, `restartShutdownTimeoutMs`, `restartGracefulTimeoutMs`,
`restartSpawnTimeoutMs`, `restartRebindTimeoutMs`, `restartReadyCooldownMs`,
`restartMaxAttempts` and `restartRetryBackoffMs` tuned the restart of a
session's Copilot CLI, which only the removed Extension engine used. They are
ignored now, without a warning; you can delete them.

<a id="memory"></a>

## Memory <kbd>Added in 0.9.19</kbd>

| Key | Type | Default | What it does |
|---|---|---|---|
| `heapLimitMb` | number, MB | 60 % of RAM, from 2048 to 8192 | The relay's heap limit, a whole number of at least 512. Every way of starting the relay reads it: `oar start`, the systemd service and Windows autostart. It applies from the next start. A value that is not a whole number of at least 512 is ignored with a line in the log; one above the machine's RAM, or above a container's memory limit, is lowered to that. A `--max-old-space-size` in `NODE_OPTIONS`, or on the `node` command line that starts `server.js`, wins. See [The relay ran out of memory](https://github.com/oar-sh/oar/wiki/Troubleshooting#out-of-memory). |

<a id="workspace"></a>

## Workspace and data

| Key | Type | Default | What it does |
|---|---|---|---|
| `workspaceRootAllowList` | string array | unset | Absolute folders that [conversations may start in](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#folder), together with everything inside them. Unset or empty allows any existing folder. An entry that is not an existing folder is logged and left out. The environment variable `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` wins when set. See [Limiting where chats may start](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#allow-list). |
| `pipelineRoot` | string | unset | <kbd>Added in 0.9.45</kbd> The [pipeline folder](https://github.com/oar-sh/oar/wiki/Pipelines#folder): an absolute path of an existing folder (such as `/home/dev/pipelines`; on Windows with a drive letter or a network share) that pipeline script steps, executor working directories with placeholders and mirror files must lie inside, instead of the workspace root. Unset: the workspace root. **Settings → Security → Pipeline folder** writes it and applies it at once; edited by hand, it is read at the next start. The environment variable `COPILOT_PIPELINE_ROOT` wins when set. |
| `dataDir` | string | `data/` beside the server | Where the database and the relay's lock file live, and <kbd>Added in 0.9.17</kbd> `deepseek-claude`, the Claude Code state of [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session) chats. A relative path counts from the folder that holds `config.json`. Uploads follow it into `uploads/` inside it; only a relay on the default `data/` beside the server, without `COPILOT_WEB_RELAY_DATA_DIR`, keeps them in `uploads/` beside the server. `COPILOT_WEB_RELAY_DATA_DIR` wins when set. `oar start`, `oar restart` and the Linux systemd service always set it (to `~/.oar/data`, `%APPDATA%\oar\data`, or your own value), so for a relay started that way this key has no effect. It is for a checkout started directly. The Windows startup launcher pins only the config file, not this variable. |

<a id="db-backups"></a>

## Database backups <kbd>Added in 0.9.20</kbd>

The relay backs up its database at the first start of each new version, before
the migrations; see [Backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup). The
keys sit in one object, `dbBackups`:

```json
{
  "dbBackups": { "enabled": true, "keep": 2 }
}
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `dbBackups.enabled` | boolean | `true` | `false` stops the backup at a new version's start. `oar backup` still works. Any value but `true` or `false` is used as `true`, with a line in the log. |
| `dbBackups.keep` | number | `2` | How many of the relay's own backups stay, a whole number of at least 1. Another value uses 2, with a line in the log. Only files the relay wrote itself are deleted. |
| `dbBackups.dir` | string | `backups/` in the state folder; `server/backups/` in a git checkout | Another backup folder, as an absolute path. A relative path is refused: no backup is written, and the log, **ℹ️ About OAR** and `oar doctor` say why. The data folder itself is never written to. `oar uninstall --purge` does not delete a folder outside the state folder. |

<a id="providers"></a>

## Provider CLIs

| Key | Type | Default | What it does |
|---|---|---|---|
| `cliBinaries` | object | written by the relay | Paths to provider CLIs, by provider: `claude` and `grok`. The relay writes it when an install from **Settings** resolves a path, and uses it at the next start so the same program is found again. You can set a path by hand. An entry that is not an executable file is logged and ignored. Other names, `copilot` included, are not used. |
| `sdkPath` | string | detected | Path to the Copilot SDK's `index.js`. The search for an installed Copilot CLI is skipped only when `sdkPath` and `cliPath` are both set. Alone, it also picks the version whose SDK the Copilot workers get. A `COPILOT_SDK_PATH` in the relay's environment wins over both for the workers. |
| `cliPath` | string | detected | Path to the Copilot CLI's runtime entry (`app.js`). Used with `sdkPath`, for the relay's own use of the runtime. The workers do not take it: they start the `app.js` beside their SDK folder. |
| `sdkVersion` | string | newest found | An exact version such as `1.0.63`. The search for an installed Copilot CLI then accepts only that version. Ignored when `sdkPath` and `cliPath` are both set. |

These matter where the relay talks to the installed Copilot CLI itself, for
example to [import existing Copilot sessions](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#import) and to list models. The search
looks in the Copilot CLI's package cache (`COPILOT_PKG_DIR` adds one folder
to search first). See [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot).

<a id="previews"></a>

## Previews

The `previews` block turns on the [preview lane](https://github.com/oar-sh/oar/wiki/Previews#config): a second listener on its own
port and hostname that publishes local dev servers and folders. Setup,
hostnames and the front proxy are on the
[preview tool's page](https://github.com/oar-sh/oar/wiki/preview#setup).

| Key | Type | Default | What it does |
|---|---|---|---|
| `previews.enabled` | boolean | `false` | Turns the lane on. Only `true` counts. |
| `previews.port` | number | relay `port` + 1 | The port of the preview listener. At least 1024, and not the relay's port; `0` picks a free port each start. |
| `previews.bindHost` | string | `127.0.0.1` | The address the listener binds to. An address that is not loopback needs `previews.allowPublicBind`. |
| `previews.allowPublicBind` | boolean | `false` | Allows a `previews.bindHost` that is not loopback. Every preview is then reachable from the network without the front proxy. |
| `previews.publicBaseUrl` | string | none | The public `http(s)` address of the lane. Required when previews are on. Its hostname must differ from the relay's (see `publicHostnames`). A trailing slash is removed. |
| `previews.allowedTargetHosts` | string array | `[]` | Hosts, besides this machine, that a port preview may point at, such as the address of a container or VM. |
| `previews.maxLive` | number | `8` | Most previews at one time for the whole relay. A value that is not a whole number of 0 or more uses 8. <kbd>Added in 0.9.32</kbd> `0` means no new previews; before, it meant 8. It is only the starting value of **Maximum live previews** in **Settings → Previews**: once you save that slider, the slider wins. |

If one of these rules fails while previews are on, the relay logs `PREVIEW
LANE disabled` with the reason, leaves the lane off and keeps running.

These environment variables override the matching keys:
`COPILOT_PREVIEWS_ENABLED` (`1`, `true`, `0`, `false`), `COPILOT_PREVIEWS_PORT`,
`COPILOT_PREVIEWS_BIND_HOST`, `COPILOT_PREVIEWS_PUBLIC_BASE_URL` and
`COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` (comma separated).

<a id="tunnels"></a>

## Tunnels

Two tunnels can reach the relay from outside your network. They are
independent and can run at the same time. Both are off by default, and a
managed tunnel that is missing a required value stays off and logs why.

<a id="ssh-tunnel"></a>

### sshTunnel

A reverse SSH tunnel to a server of yours. See [SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel).

| Key | Type | Default | What it does |
|---|---|---|---|
| `sshTunnel.mode` | `"disabled"` or `"managed"` | `"disabled"` | `managed` makes the relay run and restart the tunnel. |
| `sshTunnel.required` | boolean | `false` | While the managed tunnel is not connected, including before it first connects and when a required value is missing, the relay pauses taking messages from the queue. |
| `sshTunnel.user` | string | none | The SSH user on the server. Required when managed. |
| `sshTunnel.host` | string | none | The server's host name or address. Required when managed. |
| `sshTunnel.remotePort` | number | none | The port that opens on the server (1 to 65535). Required when managed. |
| `sshTunnel.remoteBind` | `"loopback"` or `"public"` | `"loopback"` | Whether the remote port is open only on the server itself or on all its interfaces. Independent of `localhostOnly`. |
| `sshTunnel.command` | string | `ssh` | The SSH program. Use a name on `PATH` or an absolute path: a relative path counts from the relay's program folder. |
| `sshTunnel.identityFile` | string | none | The private key to use; `~` is expanded. Without it SSH uses its agent or default keys. |
| `sshTunnel.autoReclaimPort` | boolean | `true` | When the remote port is already held, run a cleanup on the server and try again. Only `false` turns it off. |
| `sshTunnel.reclaimStaleSshSessions` | boolean | `false` | As part of that cleanup, also end your own SSH sessions on the server that run nothing. |
| `sshTunnel.remoteCleanupCommand` | string | built in | Your own cleanup command to run on the server instead of the built-in one. |

<a id="cloudflared-tunnel"></a>

### cloudflaredTunnel

Runs Cloudflare's `cloudflared`, which you install yourself; OAR ships none. See [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel).

| Key | Type | Default | What it does |
|---|---|---|---|
| `cloudflaredTunnel.mode` | `"disabled"` or `"managed"` | `"disabled"` | `managed` makes the relay run `cloudflared`. `COPILOT_CLOUDFLARED_MODE` overrides it. |
| `cloudflaredTunnel.required` | boolean | `false` | While the managed tunnel is not connected, including when a required value is missing, the relay pauses taking messages from the queue. |
| `cloudflaredTunnel.token` | string | none | The token of your own Cloudflare tunnel. Required when managed. `COPILOT_CLOUDFLARED_TOKEN` overrides it. |
| `cloudflaredTunnel.binary` | string | `cloudflared` | The program, as an absolute path or a name looked up on `PATH`. `COPILOT_CLOUDFLARED_BINARY` overrides it. |
| `cloudflaredTunnel.extraArgs` | string array | `[]` | Arguments added after `cloudflared tunnel run --token <token>`. |

<a id="ui-and-env"></a>

## Settings in the web UI and the environment

**Settings in the web UI are not in this file.** Provider switches and keys,
the model lists and the [max turn duration and the background task
timeout](https://github.com/oar-sh/oar/wiki/Settings#general) are stored in the relay's
database, in the data folder. The file holds what the relay needs before the
database opens (the data folder, the port, the token) and facts about the
machine (CLI paths, tunnels). The one thing the UI writes into the file is
`cliBinaries`. <kbd>Added in 0.9.17</kbd> DeepSeek has no key here either: its API key,
base URL and budget are saved from **Settings → Providers → DeepSeek** into
the database.

**Environment variables.** The full list is on
[Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables). Where a
variable exists for a key, the variable wins over the file: `COPILOT_WEB_RELAY_DATA_DIR`
(`dataDir`), `COPILOT_WORKSPACE_ROOT_ALLOW_LIST`, `COPILOT_CLOUDFLARED_*` and
`COPILOT_PREVIEWS_*` (listed in their sections). `COPILOT_TUNNEL_MARKER_HEADERS`
is the exception: its names are added to `tunnelMarkerHeaders`. The
`--port` option wins over both for one run.
`COPILOT_WEB_RELAY_CONFIG` itself is covered under [Where the file is](#location).

<a id="example"></a>

## An example

All values are made up. Delete the blocks you do not use.

```json
{
  "port": 3333,
  "localhostOnly": false,
  "remotePath": "",
  "trustProxy": "loopback",
  "allowedOrigins": [],
  "publicHostnames": ["relay.example.com"],
  "tunnelMarkerHeaders": ["x-edge-request-id"],
  "processingTimeoutMs": 600000,
  "maxRequeueRetries": 5,
  "contextIndicatorMode": "bar",
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"],
  "dataDir": "data",
  "cliBinaries": {
    "claude": "/home/dev/.local/bin/claude",
    "grok": "/home/dev/.grok/bin/grok"
  },
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "allowPublicBind": false,
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  },
  "sshTunnel": {
    "mode": "managed",
    "required": false,
    "user": "ubuntu",
    "host": "vps.example.com",
    "remotePort": 4444,
    "remoteBind": "loopback",
    "identityFile": "~/.ssh/id_ed25519"
  },
  "cloudflaredTunnel": {
    "mode": "disabled",
    "token": "",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

<a id="legacy"></a>

## Deprecated, ignored and internal keys

If you find one of these in a file, you can leave it or delete it:

| Key | What it is |
|---|---|
| `features` | Ignored since 0.9.28: the switches it held are always on, and a relay whose key still says off says so once in its log at start. Earlier versions copied it into the database and removed it from the file. See [Features](https://github.com/oar-sh/oar/wiki/Settings#features). |
| `sshTunnel.enabled`, `cloudflaredTunnel.enabled` | Old form of `mode`. `true` means `managed`, and is read only when `mode` is not `disabled` or `managed`. |
| `pollIntervalMs` | Written into new files, but the relay does not read it. It has no effect. |
| `conversationSessionMode` | `isolated` or `shared`. Written into new files. The relay stores the value on each session record and reports it in its status, but nothing in OAR behaves differently for either value. It has no effect for you. |
| `cliPort`, `model` | Ignored since 0.9.28, without a warning. They were read by a standalone mode started by hand, which was removed. A `cliPort` no longer keeps the preview lane off its port. |
| `restartShutdownTimeoutMs`, `restartGracefulTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`, `restartReadyCooldownMs`, `restartMaxAttempts`, `restartRetryBackoffMs` | Ignored since 0.9.28, without a warning; see [Restarts and shutdown](#restart). |
| `host` | Read only by the session workers, to build the address they use; the relay's own listener ignores it (see `localhostOnly`). Leave it out. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/config-json/">oar.sh/docs/reference/config-json/</a>. Changes made here are overwritten.</sub>
