<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/SSH-%E3%83%88%E3%83%B3%E3%83%8D%E3%83%AB%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-SSH-%E9%9A%A7%E9%81%93%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-SSH-tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The relay can open an SSH connection to a server of yours and ask that server
to forward a port back to the relay. You then reach the relay at the server's
address, and nothing at home listens for the internet. The relay starts,
watches and restarts the `ssh` process itself.

Choose this when you already have a server with a public address and SSH
access. If you have no server, the built-in
[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel) needs none.

<a id="needs"></a>

## What you need

- The relay host has an `ssh` program on its `PATH` (or you name another with
  `command`, see below).
- An SSH login on the server that works **with a key and no prompt**. The
  relay runs `ssh` in batch mode, so it cannot type a password or a key
  passphrase. A key with a passphrase works only if an SSH agent holds it.
  Test it first from the relay host: `ssh relay@relay.example.com` must log
  in without asking anything.
- A free port on the server for the tunnel (`remotePort`).
- Something on the server that serves that port over HTTPS: a web server or
  reverse proxy such as Caddy or nginx. The tunnel carries plain HTTP, so
  without it your token and your conversations cross the internet unencrypted
  once the port is reachable. See
  [Running the relay behind a reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy).

The relay needs no special `sshd` setting. With `remoteBind` at `loopback` it
asks for the forward without a bind address, so the server's own `GatewayPorts`
setting decides where the port opens. At its default, `no`, that is the server
itself only, and the reverse proxy is the only thing that faces the internet.
With `public` the relay asks for all interfaces (`*:`), and that request
takes effect only if the server's `sshd` allows it (`GatewayPorts` set to
`clientspecified` or `yes`).

<a id="setup"></a>

## Set it up

Add an `sshTunnel` block to `config.json` (see
[Where the file is](https://github.com/oar-sh/oar/wiki/config.json#location)) and restart the
relay with [`oar restart`](https://github.com/oar-sh/oar/wiki/The-oar-command#restart).

```json
"sshTunnel": {
  "mode": "managed",
  "required": false,
  "user": "relay",
  "host": "relay.example.com",
  "remotePort": 4444,
  "remoteBind": "loopback",
  "identityFile": "~/.ssh/id_ed25519"
}
```

On the server, send HTTPS to the tunnel port. With Caddy:

```text
relay.example.com {
    reverse_proxy localhost:4444
}
```

Open `https://relay.example.com/` in a browser and sign in with your [access
token](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#present). The relay's start-up banner prints a `Remote:` line and [`oar url`](https://github.com/oar-sh/oar/wiki/The-oar-command#url)
prints a `Tunnel URL:` line with a QR code. Both are `https://` plus the `host`
value, with no port and no check that the tunnel is up, so they are right only
when your proxy serves HTTPS on the standard port.

<a id="keys"></a>

## The `sshTunnel` keys

All keys sit in the `sshTunnel` block. The table agrees with
[config.json](https://github.com/oar-sh/oar/wiki/config.json#ssh-tunnel), which has the same list.

| Key | Type | Default | What it does |
|---|---|---|---|
| `mode` | `"disabled"` or `"managed"` | `"disabled"` | `managed` makes the relay start and restart the tunnel. |
| `user` | string | none | The SSH user on the server. Required when managed. |
| `host` | string | none | The server's host name or address. Required when managed. |
| `remotePort` | number | none | The port that opens on the server, 1 to 65535. Required when managed. |
| `remoteBind` | `"loopback"` or `"public"` | `"loopback"` | `loopback` asks for the port without a bind address (the server's `GatewayPorts` decides, see [What you need](#needs)); `public` asks for all interfaces. Any other value counts as `loopback`. Independent of `localhostOnly`. |
| `identityFile` | string | none | The private key file; `~` is expanded. Without it `ssh` uses your agent and its default keys. |
| `command` | string | `ssh` | The SSH program, also used for the cleanup on the server. A name is looked up on the `PATH`; a path with a slash is used as given, and a relative one counts from the relay's program folder. |
| `required` | boolean | `false` | While the tunnel is not connected, the relay takes no messages from the queue. See [Required](#required). |
| `autoReclaimPort` | boolean | `true` | When the remote port is already taken, run a cleanup on the server and try again. Only `false` turns it off. |
| `reclaimStaleSshSessions` | boolean | `false` | As part of that cleanup, also end your own idle SSH sessions on the server. |
| `remoteCleanupCommand` | string | built in | Your own cleanup command, run on the server instead of the built-in one. |

The old form `"enabled": true` still works and means `"mode": "managed"`, but
only when `mode` is not set to `disabled` or `managed`.

The relay forwards the server's `remotePort` to its own port on `127.0.0.1`
(3333 unless you changed `port`). With `public` the forward is requested as
`*:remotePort`, otherwise as `remotePort`.

These settings are fixed and have no keys: the relay runs `ssh -N` with
`ServerAliveInterval=30`, `ServerAliveCountMax=3`, `BatchMode=yes`,
`StrictHostKeyChecking=accept-new` and `ExitOnForwardFailure=yes`. `ssh` gives
up on a connection after three unanswered checks, 30 seconds apart.

If a required value is missing (`user`, `host` or a valid `remotePort` in
managed mode), the relay starts as usual, logs which one, and leaves the tunnel
off.

<a id="behaviour"></a>

## How it behaves

**Start.** The relay starts the tunnel once it is listening. It counts the
tunnel as connected when `ssh` has run for 1.2 seconds and the server has not
refused the forward. The log then says `Tunnel up to user@host remote port N`.

**Reconnecting.** When `ssh` exits, the relay starts it again after a wait that
grows: 5, 10, 20, 40 and then 60 seconds, and stays at 60. The count starts over
once a connection that lasted more than 30 seconds drops. Stopping the relay
stops the tunnel and the retries.

**Host keys.** A server the relay host has never seen is accepted and
remembered on the first connection. After that, a changed host key makes `ssh`
refuse to connect until you remove the old entry from `known_hosts`.

<a id="required"></a>

### Required

With `required: true` the [queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#queue) stays paused from start-up until the tunnel is
connected, and again whenever it drops. Messages you send wait in the queue and
run once the tunnel is up. Use it when the relay is useless to you without the
tunnel. A tunnel that cannot start because of a missing value keeps the queue
paused too.

<a id="reclaim"></a>

### When the remote port is taken

If the server says the port cannot be bound, the usual cause is a leftover
session of an earlier tunnel that the server has not noticed is dead. Unless
`autoReclaimPort` is `false`, the relay then connects to the server a second
time and runs a cleanup command there.

> [!WARNING]
> **These options run commands on your server**
>
> The cleanup runs under your SSH login and kills processes. It ends whatever
> process of that user listens on the remote port, whether or not it is a
> leftover tunnel. With `reclaimStaleSshSessions` it also ends every idle SSH
> session of that user, which includes other `ssh -N -R` tunnels of the same
> login on other ports. `remoteCleanupCommand` runs whatever you write. Read what
> each step does before you leave them on.

The built-in cleanup does this, in order:

1. It checks whether the port is in use (with `ss`, or else by reading the
   kernel's list of listening sockets). If not, it stops and reports success.
2. It finds the processes listening on the port (with `lsof`, or else `fuser`,
   whichever exists), sends them a termination signal (`kill`) and waits one
   second. A process your login may not signal stays. If the port is free now,
   it reports success.
3. Only with `reclaimStaleSshSessions: true`, and only if the port is still in
   use: it sends a termination signal to every `sshd` session of your user that
   has no child processes, then waits one second. These are the sessions an
   `ssh -N -R` leaves behind. Sessions that run a shell, an editor's remote
   server or any other program have children and are skipped, as is the session
   running the cleanup itself.
4. If the port is still in use, the cleanup exits with code 3, which the relay
   logs as `is still held`.

With `remoteCleanupCommand` set, your command runs instead of all of that, and
`reclaimStaleSshSessions` has no effect. The relay runs it as `sh -lc '<command>'` over a
second `ssh` login with the same key, in batch mode. It must exit with 0 when the port is free and with another code when it
is still held.

After a cleanup that freed the port, the relay retries after one second, up to
three times in a row. After a failed cleanup, or with `autoReclaimPort` off, it
uses the normal wait above.

<a id="state"></a>

## Seeing the tunnel's state

The SSH tunnel is not shown in the places the Cloudflare tunnel is:
[`oar status`](https://github.com/oar-sh/oar/wiki/The-oar-command#status) and [`oar doctor`](https://github.com/oar-sh/oar/wiki/The-oar-command#doctor) only report the Cloudflare tunnel, and the status
dot does not turn amber for an SSH tunnel (see
[The status dot](https://github.com/oar-sh/oar/wiki/The-conversation-menu#dot)). Look here instead:

- **The relay's log.** Every line starts with `[ssh-tunnel]`. It shows the
  `ssh` command line it runs, what `ssh` prints, `Tunnel up to ...`,
  `Reconnecting in Ns (attempt N)...` and the reclaim steps. Where the log is
  depends on how the relay runs; see
  [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs).
- **The start-up banner**, with a `Remote:` line and a `Tunnel: mode=loopback`
  (or `public`) line when the managed tunnel is configured. They show the
  configuration, not whether the tunnel is up. `oar url` prints the same
  address as `Tunnel URL:`.
- **`/api/status`**, which has an `sshTunnel` object with `connected`,
  `connectedSince`, `reconnectAttempts`, `lastError`, `blocking`, `required`,
  `mode`, `valid`, `host`, `remotePort` and `remoteBindMode`. Fetch it with a
  token, on the relay host for example with `oar agent-token`'s.

`lastError` is `exit:<code>` after `ssh` ended, `remote-forward-bind-failed:<code>`
after the server refused the port, `invalid-config` or the missing-value message
when the block is incomplete, and empty while the tunnel is up.

<a id="security"></a>

## Security

Once the tunnel is up, the relay can be reached from the internet, and the
access token is all that stands between a stranger and your agents, which run
commands on your machine. So:

- Keep `remoteBind` at `loopback` and put HTTPS in front on the server. With
  `public`, anyone who can reach the server's tunnel port reaches the relay over
  plain HTTP.
- The access token is the only lock. See
  [The access token and who can reach the relay](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay)
  and [What OAR exposes](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not).
- The relay refuses requests to its internal session-worker paths when they
  carry the Cloudflare marker header `cf-ray` or a header you list in
  `tunnelMarkerHeaders`. A plain reverse proxy adds none of these, so list the
  header your proxy adds, if it adds one you would like blocked. See
  [config.json](https://github.com/oar-sh/oar/wiki/config.json).

<a id="troubleshooting"></a>

## Troubleshooting

Look at the `[ssh-tunnel]` lines in the log first. Lines starting `stderr:`
are what `ssh` itself printed.

| You see | What it means | What to do |
|---|---|---|
| `sshTunnel.user is required when sshTunnel.mode is "managed"` (also for `host`) | A required value is missing. The tunnel stays off. | Set it and run `oar restart`. |
| `sshTunnel.remotePort must be a positive integer when sshTunnel.mode is "managed"` | The port is missing or not a number from 1 to 65535. | Fix it and restart. |
| `Tunnel mode disabled; running direct relay only.` | `mode` is not `managed`. | Set `"mode": "managed"`. |
| `stderr: ... Permission denied (publickey)` | The server did not accept your key. Batch mode means no password prompt. | Set `identityFile`, and test the same `ssh user@host` by hand on the relay host. |
| `Process exited (code=N). Scheduling reconnect...` repeating | `ssh` could not connect or log in. | Run the logged `ssh` command by hand and read its error. |
| `stderr: ... remote port forwarding failed for listen port N`, then `Attempting remote reclaim ...` | The port on the server is in use. | Wait for the reclaim. If it ends with `is still held`, free the port yourself or pick another `remotePort`. |
| `Remote reclaim finished: listen port N is still held (code=3)` | The cleanup could not free the port. | Find the holder on the server, try `reclaimStaleSshSessions: true`, or set `remoteCleanupCommand`. |
| `stderr: ... Host key verification failed` or `REMOTE HOST IDENTIFICATION HAS CHANGED` | The server's key differs from the one saved. | If the change is expected, remove the old entry from `known_hosts`. If not, do not connect. |
| `Reconnecting in 60s (attempt N)` over and over, and the tunnel never says `Tunnel up` | The connection fails each time. | Read the `stderr:` lines before each one. |
| The tunnel says `Tunnel up` but the address does not answer | The relay side is fine; the server side is not. | Check that the reverse proxy runs and points to the `remotePort`, and that `remoteBind` matches how the proxy reaches it. |
| The tunnel connects, drops and reconnects in a loop | Something on the server or the network ends the connection. | The log shows the exit code and `ssh` messages. Check the server's `sshd` log. |
| Messages stay queued | `required` is `true` and the tunnel is not connected. | Fix the tunnel, or set `required` to `false`. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/remote-access/ssh-tunnel/">oar.sh/docs/remote-access/ssh-tunnel/</a>. Changes made here are overwritten.</sub>
