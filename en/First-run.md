<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Once the `oar` command is installed (see
[Install](https://github.com/oar-sh/oar/wiki/Install)), three things stand between you and
a conversation: the relay needs a config (a port and who may reach it) and a
[relay token](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#token), it needs to be running, and your browser needs to sign in with
the token. This page walks through them in that order.

<a id="setup"></a>

## Setup

`oar setup` writes the config file, [`config.json`](https://github.com/oar-sh/oar/wiki/config.json) in OAR's state folder
(`~/.oar` on macOS and Linux, `%APPDATA%\oar` on Windows; the [environment
variable](https://github.com/oar-sh/oar/wiki/Environment-variables) `OAR_STATE_ROOT` moves it). It sets three things, and on Windows also the autostart:

| Setting | Meaning | Default for a new config |
|---|---|---|
| Relay token | The secret you sign a browser in with. <kbd>Added in 0.9.27</kbd> It is not part of the config: the relay keeps only its hash. | A random one, generated for you and shown once. |
| Access | *This machine only*, or *LAN* (other devices on your network). | This machine only. |
| Port | The port the relay listens on. | 3333, or the first free port from 3333 on. |
| Autostart (Windows) | <kbd>Added in 0.9.15</kbd> Whether the relay starts by itself: at sign-in, at boot before anyone signs in, or not at all. Not part of the config. | The mode in force; off on a new install. |

The installer for macOS and Linux has already run `oar setup --defaults
--start` for you, so a relay is running with those defaults and the installer
printed its address. The Windows installer ends by running `oar setup`, which
asks the questions below but does not start the relay: run `oar start` next.
After a manual `npm install -g`, run `oar setup` yourself, then `oar start`.

In a terminal, `oar setup` asks three questions and shows the current value
each time, so Enter keeps it. <kbd>Added in 0.9.15</kbd> On Windows it asks a fourth, how
the relay starts ([Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows)):

```text
New relay token? The current one stops working.
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

*At boot* asks for one administrator confirmation on the PC; a declined
prompt changes nothing, and setup still writes the config.

<kbd>Added in 0.9.27</kbd> The token question comes only when a token exists. A yes asks
you to type `NEW`. A new token is shown once, at the end, in the sign-in
address and on a line of its own:

```text
[oar] Relay token (shown once, keep it in your password manager): oaro1_…
```

Keep it in your password manager: no file holds it afterwards. Setup run
without a terminal (by a service or a script) prints no token at all; then
run `oar setup --new-token` in a terminal on the relay host to get one you can
see.

The port you choose must be free. Setup does not accept a port that another
program holds, and on WSL one that Windows holds: with `--port` it stops, and
at the question it asks again. The relay of this same install may keep its own
port.

Setup also takes options. Give any of `--port`, `--lan`, `--local`,
`--new-token` or `--autostart` and setup asks nothing at all; whatever you did not give keeps
its current value.

| Option | What it does |
|---|---|
| `--port <port>` | Uses this port (a number from 1 to 65535). |
| `--lan` | Makes the relay reachable from other devices on your network. |
| `--local` | Keeps the relay to this machine only. Cannot be combined with `--lan`. |
| `--new-token` | Replaces the relay token. <kbd>Added in 0.9.27</kbd> It needs a terminal and asks you to type `NEW`; the old token stops working, signed-in browsers stay signed in, agents carry on. |
| `--autostart signin\|boot\|off` | <kbd>Added in 0.9.15</kbd> Switches how the relay starts by itself, as [`oar autostart`](https://github.com/oar-sh/oar/wiki/The-oar-command#autostart) does. Global installs only. |
| `--defaults` | Asks nothing. An existing config is kept as it is; a new one gets this machine only and the first free port from 3333. |
| `--start` | Also starts the relay, and on Linux with a systemd user session installs the service that starts it at every login. The installer uses it. |
| `--migrate-from <dir>` | For an earlier git checkout of OAR, from before the rename: copies the relay state of the checkout in `<dir>` into OAR's state folder. The checkout is never changed. It is refused while a relay still runs from it. It runs each time you name a folder: one already brought over only says so, and one with nothing to bring over is an error. See [Moving an old install](https://github.com/oar-sh/oar/wiki/Files-and-folders#migrate). |

When a relay is running and you change the token, the port or the access,
setup restarts it so the change takes effect. In a terminal it asks first
(*The relay is running. Restart it now to apply the change?*); with
`--defaults`, or without a terminal, it restarts at once. If you answer no, the
running relay keeps its earlier settings until `oar restart`.

At the end, setup prints the relay address, and a QR code when a phone can
reach it (see [From a phone](#phone)).

<a id="start"></a>

## Starting and stopping

Run `oar` with no arguments in a terminal to get a [menu](https://github.com/oar-sh/oar/wiki/The-oar-command#menu): a header with the
relay's status (running or stopped, version, address, port, access, service)
and an entry for each command. Use the arrow keys or a digit and Enter; `q`
quits. Outside a terminal, `oar` prints the status and the usage instead.

The commands you need first:

| Command | What it does |
|---|---|
| [`oar start`](https://github.com/oar-sh/oar/wiki/The-oar-command#start) | Starts the relay in the background and prints its address. A relay that already runs is left alone. |
| [`oar status`](https://github.com/oar-sh/oar/wiki/The-oar-command#status) | Says whether the relay runs, on which port and with which access. Its exit code is 0 when the relay runs and 3 when it does not. |
| [`oar url`](https://github.com/oar-sh/oar/wiki/The-oar-command#url) | Prints the address again, without the token, and a QR code where a phone can use it. `oar url --sign-in` prints a single-use sign-in link. |
| [`oar stop`](https://github.com/oar-sh/oar/wiki/The-oar-command#stop) | Stops the relay. It waits until no turn is running. |
| [`oar restart`](https://github.com/oar-sh/oar/wiki/The-oar-command#restart) | Restarts it, also waiting for running turns. |

`oar start` prints lines like these:

```text
[oar] Relay URL: http://localhost:3333/
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

<kbd>Added in 0.9.27</kbd> The address carries no token: the relay keeps only its hash.
Only `oar setup` puts a token it has just made into the address, once, and
that address is a password. With access set to this machine only, a line says
so and names the two ways to reach it from a phone: LAN access or a tunnel.

<a id="open"></a>

## Opening the relay

Open the printed address in a browser on the machine that runs the relay. The
relay shows a sign-in box that says **Enter your access token to connect**.
Paste the relay token and press **Connect**; a wrong one shows *Invalid
token*. An address with `?token=`, as `oar setup` prints it with a new token,
signs you in without the box, and the address bar drops the token.

<kbd>Added in 0.9.27</kbd> Signing in gives the browser a session of its own, kept in an
HttpOnly cookie, not the token. It lasts 30 days after its last use, and
**Settings → Security** lists every signed-in browser. See
[Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions).

<a id="phone"></a>

### From a phone

For a phone or another computer on the same network, switch on LAN access:

```bash
oar setup --lan
```

If the relay runs, setup restarts it (in a terminal it asks first). It prints
an address with your machine's network address in place of `localhost`,
together with a QR code. Scan it with the
phone. `oar url` prints the same address and code later. The QR code appears
only when the relay has LAN access and the machine has a network address; with
LAN access on and no network address, the command says so. On WSL with its default networking the address is internal to WSL and other
devices cannot reach it, so setup prints no code: use a tunnel, or switch WSL
to mirrored networking (`networkingMode=mirrored` in `.wslconfig`).

The address is plain `http`. Beyond your own network, use one of OAR's
tunnels, which add HTTPS (see [From outside your network](#outside)).

<kbd>Added in 0.9.27</kbd> To sign the phone in without typing the token, open
**Settings → Security → Sign in another device** on a browser that is signed
in, press **Make a sign-in link**, then **Show QR code**, and scan it with the
phone. In a terminal on the relay host, `oar url --sign-in` prints such a link
and QR code. Either link works once, for 10 minutes. See
[Sign in another device](https://github.com/oar-sh/oar/wiki/Security#another-device).

<a id="lost-token"></a>

### If you lose the token

<kbd>Added in 0.9.27</kbd> No file holds the token, so nothing can print it again. From a
browser that is still signed in, use **Settings → Security**: **Sign in
another device** for one more device, or **Generate new relay token**. With no
browser signed in, run `oar setup --new-token` in a terminal on the relay
host: type `NEW`, and it shows a new token once and restarts the relay.
Browsers that are still signed in stay signed in.

<a id="first-look"></a>

## The first look

The first screen is the empty conversation view. What it says depends on the
relay:

- **Set up a provider**, when no provider is ready. It offers **Open
  Settings** and **+ New chat**. Every provider is switched on under
  **Settings → Providers**. <kbd>Added in 0.9.30</kbd> A new relay starts with GitHub
  Copilot on only when the Copilot CLI is installed and has run once at its
  first start;
  Copilot needs that CLI signed in on the relay host, and <kbd>Added in 0.9.28</kbd>
  **Settings → Providers → Copilot** can install it.
  [Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) says what each one needs.
- **Start your first chat**, when a provider is ready. **+ New chat** is the
  main button.

**⚙️ Settings** is in the `︙` menu at the top of a conversation, and the empty
screen has a button for it too. On a narrow screen, the **☰** button shows the
conversation list.

**+ New Chat** in the sidebar opens the dialog where you choose provider,
model and working folder. [Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation)
describes it field by field.

<a id="service"></a>

## Keeping it running

`oar start` runs the relay until you stop it or the machine restarts. To start
it at every login, [`oar service install`](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically) sets that up on Linux with a systemd
user session and on Windows; the menu has an entry for it. <kbd>Added in 0.9.15</kbd> On
Windows, `oar autostart boot` starts it at boot instead, before anyone signs
in. It is not available
on macOS yet: start the relay with `oar start` there.

<a id="outside"></a>

## From outside your network

OAR has built-in tunnel support for reaching the relay from outside your
network over HTTPS: a [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel)
or an [SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel). Read
[What OAR exposes](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) first.

<a id="troubleshooting"></a>

## If it does not start

| What you see | What to do |
|---|---|
| `Port 3333 is in use by another program (or by a relay with another token).` from `oar start` | Another program uses the port, or a relay with an earlier token is still running. The message suggests `oar setup --port <port>`. |
| `Port 3333 is held by another program, or by a relay with another token.` from `oar status`, `oar stop` or `oar restart` | Same cause. `oar stop` and `oar restart` add a second line when a relay of this install seems to run, with its process id: restart it from its web UI (the `︙` menu, **🌄 Restart web relay**) or end that process, then run `oar start`. `oar status` gives no such hint. |
| `Port 3333 is in use by another program.` from `oar setup` | Same cause. Setup asks for another port, or with `--port` tells you to pick one. |
| `The relay did not come up — see …/server-err.log` | The relay started and exited. The message names the log file in OAR's `logs` folder; read the last lines. `oar doctor` shows the install, state folder and config in use. |
| A server you started by hand exits at once with *Relay already running* or *Relay appears to be owned by another live process* | Only one relay may run per data folder. The message appears in that terminal, or in the `server-err.log` when `oar` started it, and names the process id of the relay that holds the lock and the lock file. <kbd>Added in 0.9.14</kbd> It ends with what to do (`oar stop, or end process <pid>`), and the relay exits with code 78. Stop that relay with `oar stop`, then start again. See [One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock). |
| WSL: the browser on Windows shows another page, or refuses the token | In WSL's default networking a port can be free in the distro while a Windows program listens on it, and `localhost:<port>` in a Windows browser then reaches that program. `oar setup` picks a port that is free on both sides, and `oar status`, `oar start` and `oar doctor` warn when Windows holds the port. Choose another with `oar setup --port <port>`. |
| *Invalid token* in the sign-in box | Use the token from your password manager. After a new token, old tokens and old `?token=` addresses stop working. Lost it? See [If you lose the token](#lost-token). |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | You changed the token, port or access while the relay ran. `oar restart` applies them. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/getting-started/first-run/">oar.sh/docs/getting-started/first-run/</a>. Changes made here are overwritten.</sub>
