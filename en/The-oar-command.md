<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`oar` is the command line of the relay machine. It writes the config, starts and
stops the relay, prints the address you open in a browser, installs the
start-at-login service, [updates OAR](https://github.com/oar-sh/oar/wiki/Updating-OAR), checks the install and
removes it again. It acts on the
install it was started from, on the machine where it runs; it does not talk to
a relay on another machine.

Run `oar` with nothing after it for a menu, or `oar help` for the usage text.
How to install OAR is on [Install](https://github.com/oar-sh/oar/wiki/Install), the first
start on [First run](https://github.com/oar-sh/oar/wiki/First-run).

<a id="commands"></a>

## The commands

| Command | What it does |
|---|---|
| [`oar`](#menu) | A menu in a terminal; the status and the usage text elsewhere |
| [`oar setup`](#setup) | Writes the config: access (this machine or LAN) and port, and makes the relay token; on Windows also the autostart mode |
| [`oar start`](#start) | Starts the relay in the background; <kbd>Added in 0.9.46</kbd> `--force` starts it beside an older running relay |
| [`oar stop`](#stop) | Stops the relay once no turn is running |
| [`oar restart`](#restart) | Restarts a running relay, or starts a stopped one |
| [`oar status`](#status) | Says whether the relay runs, and <kbd>Added in 0.9.46</kbd> its version beside this `oar`'s; exit code 0, 3 or 4 |
| [`oar url`](#url) | Prints the relay address, and a QR code where a phone can use it; `--sign-in` prints a single-use sign-in link |
| [`oar agent-token`](#agent-token) | <kbd>Added in 0.9.27</kbd> Prints an agent token for scripts on the relay host |
| [`oar update`](#update) | Installs the newest release, or one you name, and restarts the relay |
| [`oar build-native`](#build-native) | <kbd>Added in 0.9.23</kbd> Builds the SQLite binding where no prebuilt one ships: Termux, 32-bit ARM, FreeBSD |
| [`oar sdk`](#sdk) | <kbd>Added in 0.9.24</kbd> Shows the agent SDKs the relay downloads on demand, or installs one without the relay |
| [`oar service`](#service) | Installs, removes or reports the start-at-login service |
| [`oar autostart`](#autostart) | <kbd>Added in 0.9.15</kbd> Switches how the relay starts by itself: at sign-in, at boot, or off |
| [`oar uninstall`](#uninstall) | <kbd>Added in 0.9.15</kbd> Removes the autostart entries and the package; the data stays unless you add `--purge` |
| [`oar doctor`](#doctor) | Prints the install, the config and the provider CLIs it finds |
| [`oar backup`](#backup) | <kbd>Added in 0.9.20</kbd> Copies the database into the backup folder, also while the relay runs |
| [`oar help`](#help) | Prints the usage text |
| [`oar version`](#help) | Prints the version |

Most messages start with `[oar]`. Errors go to standard error, normal output to
standard output.

<a id="version-check"></a>

## Version check <kbd>Added in 0.9.46</kbd>

Before each command `oar` compares itself with the relay: with the running
relay's version and schema, or, when none answers, with the schema version
stamped in the database, read without changing it.

- An `oar` **older** than the relay's or the database's schema refuses
  `start`, `restart`, `update`, `backup`, `setup`, `service`, `autostart`,
  `uninstall`, `build-native` and `sdk`. It exits with code 78 and
  `CLI_VERSION_MISMATCH`, names both versions and the path of this `oar`.
  There is no override: use the `oar` that came with the relay, or install
  this one again with the npm of its own Node.js (`npm install -g
  @oar-sh/oar`; in a checkout, `git pull`). See
  [Another oar on this machine](https://github.com/oar-sh/oar/wiki/Troubleshooting#another-oar).
- An `oar` **newer** than the running relay refuses only `start`, which
  would run a second relay beside it (`--force` starts anyway). `restart`
  and `update` go on: they are how the relay gets to the new version. On a
  stopped relay with an older database, `start` runs as usual and the relay
  migrates the database.
- A relay of an older OAR that holds its lock while it does not answer, and
  whose process is alive, counts as an older running relay: `start` (with
  `--force` too), `restart` and `update` refuse with code 78 and
  `CLI_VERSION_MISMATCH`, name its process and lock file and leave the lock
  alone. Stop that relay with the `oar` that started it; if the process is
  no relay, remove the lock file.
- Every other mismatch, and every other command (`status`, `stop`, `url`,
  `agent-token`, `doctor`, `help`, `--version`, the menu), shows one warning
  line and goes on. The menu checks each entry when you choose it.

An `oar` of 0.9.45 or older does not check.

<a id="parsing"></a>

## How the command line is read

- The command is the first word that is not an option. Options may come before
  it: `oar --port 3400 setup` is `oar setup --port 3400`.
- `--port`, `--migrate-from`, `--to`, `--autostart` and <kbd>Added in 0.9.20</kbd> `--reason` take a value, as the next word or as
  `--port=3400`. Without a value `oar` prints `--port needs a value.` and exits
  2. For `oar update --to` use the space-separated form; see the note under
  that command.
- `--help` or `-h` before a `--` prints the usage text and exits 0, whatever
  else is on the line.
- `--setup`, `--start`, `--stop` and `--status` name a command when no other
  is given: `oar --setup --start` is `oar setup --start`.
- `--version` or `-v` without a command print the version. <kbd>Added in 0.9.28</kbd>
  `--migrate-from` without a command prints `--migrate-from needs a command.`
  (it belongs to `oar setup`). A `--` part, `--install-extension` or
  `--no-install-extension` without a command get the line of the removed
  [`oar copilot`](#copilot).
- Each command accepts only its own options and prints the usage text after
  one of these messages (to standard error), exit code 2:

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

No command takes a `--` part.

<a id="menu"></a>

## The menu: `oar`

In a terminal, `oar` shows the version, whether the relay runs, the URL
(without the token), the port, the access, the service state and any warning,
then these entries:

| Key | Entry | Runs |
|---|---|---|
| `1` | Start | `oar start` |
| `2` | Stop | `oar stop` |
| `3` | Restart | `oar restart` |
| `4` | Show URL and QR code | `oar url` |
| `5` | Settings | `oar setup`, with its questions |
| `6` | Install or remove the service | `oar service install` when none is installed; `oar service remove` after `Remove the service? [y/N]` when one is; `oar service status` where no service is available |
| `7` | Update | `oar update`. After a successful update the menu closes, because its own files were replaced |
| `8` | Doctor | `oar doctor` |
| `q` | Quit | |

Move with the arrow keys (or `j` and `k`) and press Enter, or press a digit or
`q`; <kbd>Added in 0.9.28</kbd> a digit past the last entry does nothing. After an entry has run, any key goes back to the menu. Ctrl+C inside a
question returns to the menu; in the menu it ends `oar` with exit code 130. The
`NO_COLOR` environment variable switches colour off. A terminal that cannot
read single keys gets the same list with a `Choose (1-8, q):` prompt. Before 0.9.28 the menu had a ninth entry,
**Copilot session** (`oar copilot`).

When standard input or output is not a terminal, `oar` prints what
[`oar status`](#status) prints, an empty line and the usage text, and exits 0
whatever the status is.

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

Writes `config.json` in OAR's state folder ([Where `oar` keeps its files](#files);
the keys are on [config.json](https://github.com/oar-sh/oar/wiki/config.json)). Run it after
installing and whenever you want another port, access or token. Settings the
command does not touch stay as they are in an existing config.

In a terminal, and when you pass none of `--port`, `--lan`, `--local`,
`--new-token`, `--autostart` or `--defaults`, it asks three questions and shows
the current value in brackets; Enter keeps it. <kbd>Added in 0.9.15</kbd> On Windows a
fourth asks how the relay starts, with the mode in force as the default; it is
left out when the boot task cannot be read. [First run](https://github.com/oar-sh/oar/wiki/First-run)
walks through them.

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| Option | Value | Default | Effect |
|---|---|---|---|
| `--port` | digits, 1 to 65535 | the config's port; for a new config the first free port from 3333 up (of 20 tried, else 3333) | Sets the port without asking. A port that something else holds is refused |
| `--lan` | none | the config's access | Access for other devices on your network (`localhostOnly: false`). Not together with `--local` |
| `--local` | none | the config's access; *this machine only* for a new config | Access for this machine only |
| `--new-token` | none | keep the token; a new install gets a random one | Makes a new relay token. <kbd>Added in 0.9.27</kbd> It needs a terminal for its input and its output, and asks `Type NEW to make a new relay token (the current one stops working):`; anything but `NEW` changes nothing (exit 1). The old token stops working; signed-in browsers stay signed in and agents carry on |
| `--autostart` | `signin`, `boot` or `off` | the mode in force | <kbd>Added in 0.9.15</kbd> Switches the autostart without asking, as [`oar autostart`](#autostart) does: on Windows the sign-in entry or the boot task (one administrator prompt), on Linux the service. Global installs only: a git checkout is refused and nothing is written |
| `--defaults` | none | off | Asks nothing, even in a terminal, and restarts a running relay without asking |
| `--start` | none | off | Global installs only (the installer uses it). Where a systemd user session exists it also writes the service unit; then it starts the relay, through the service when there is one. Ignored in a git checkout |
| `--migrate-from` | a folder | none | Copies the state of a git checkout from before the project was renamed (`<folder>/server`) into OAR's state folder. The source is never changed. A relay still running from it blocks the copy. Global installs only. It runs every time you name a folder: a folder already brought over whose database is still there only says `<state folder> is already migrated from <folder>; nothing to do.`; a folder with nothing to bring over is an error (`Nothing to migrate from <folder>: <reason>.`); a state folder whose database already has conversations refuses it, and nothing is overwritten. See [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#migrate) |

A port is free when nothing answers on it and it can be bound on this machine.
The port of this install's own running relay counts as free. In WSL a port that
Windows holds is refused too. For a new config whose port 3333 is taken,
setup says `Port 3333 is in use — using <port>.` A global install also picks
up state from the earlier managed config folder once, without the option.

What it does:

1. Migrates old state (global installs): the earlier managed config folder
   once by itself, or the folder `--migrate-from` names. `[oar] Migrated
   <folder or "earlier relay state"> into <state folder> (<n> items, sources
   untouched; receipt in backups/MIGRATION.md).`
2. Writes `config.json` (permission 600 outside Windows) and prints `[oar] Wrote
   <path>`. A new config holds `port`, `localhostOnly`,
   `pollIntervalMs` (3000), `processingTimeoutMs` (600000) and
   `conversationSessionMode` (`isolated`). <kbd>Added in 0.9.27</kbd> It holds no token:
   setup stores the relay token's hash in `relay-secrets.json` in the data
   folder, and takes an `authToken` of an earlier version out of the config.
3. <kbd>Added in 0.9.15</kbd> Switches the autostart, as `--autostart` or the question
   says (global installs). It runs [`oar autostart`](#autostart) with that mode
   and prints its lines.
4. If the relay runs and the token, port or access changed, it restarts the
   relay and waits for it to answer with the new settings. In a terminal it
   asks `The relay is running. Restart it now to apply the change? [Y/n]`; on no
   it prints `The running relay keeps its earlier settings until it restarts:
   oar restart`. Without a terminal it restarts without asking.
5. Prints the relay URL, and a QR code when a phone can reach the
   address (LAN access with a network address that is not internal to WSL).
   <kbd>Added in 0.9.27</kbd> A token it has just made goes into that address once, and
   follows on its own line: `Relay token (shown once, keep it in your password
   manager): <token>`. Without a terminal on its output, setup prints no
   token: `A new relay token was made and stored as a hash; it is not printed
   without a terminal. To get one you can see, run in a terminal on this
   host: oar setup --new-token`.
   If the autostart step did not go through, it then says `The config is
   written; the autostart step did not go through (see above).` and exits 1.
6. When the relay is not running, says how to start it: `oar start` (with a
   hint about `oar service install` when no service exists); in a git checkout,
   `npm start`.

| Exit code | When |
|---|---|
| 0 | The config is written, and the restart or start that was asked for worked |
| 1 | The port is taken; the relay did not restart or come up; the migration is refused or fails (a relay running from the source or on the state folder, a database with conversations already there, nothing to migrate from the folder you named); the autostart step did not go through; `--autostart` in a git checkout |
| 2 | `--port` is not a number from 1 to 65535 (`--port expects a number from 1 to 65535.`), `--autostart` is not `signin`, `boot` or `off` (`--autostart expects signin, boot or off.`), or `--lan` and `--local` are both given |
| 130 | Ctrl+C in a question |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

Starts the relay in the background and prints the relay URL (<kbd>Added in 0.9.27</kbd>
without a token, and without a QR code). <kbd>Added in 0.9.46</kbd> Beside an older relay
that runs it refuses with code 78: restart that relay with this `oar`
instead, or add `--force` to start anyway (see [Version check](#version-check)).
It needs a config: without one it
prints `No config yet — run: oar setup`. A git checkout without its own
service is refused (`This is a git checkout — start the relay with: npm start,
or run it as a service: node bin/oar.js service install`). Both exit 1.
<kbd>Added in 0.9.20</kbd> In a checkout whose service is installed,
`node bin/oar.js start` starts that service ([`oar service`](#service-linux)).

- A relay that already answers is left alone: `The relay is already running.
  It keeps the version and settings it started with until you restart it: oar
  restart`.
- If the relay runs with settings from before a `oar setup`, `oar start` says
  so and points to `oar restart`.
- With a systemd user service installed (Linux), the service is enabled and
  started. Otherwise the relay starts as a background process that outlives the
  terminal and writes `server.log` and `server-err.log` to the log folder. After
  a reboot, run `oar start` again, or set up [start at login](#service).
- It waits up to 20 seconds for the relay to answer, and stops waiting early
  when the process it started ends. Then: `The relay did not come up — see
  <log folder>/server-err.log` (through the service: `see journalctl --user -u
  oar`). <kbd>Added in 0.9.14</kbd> When a live relay
  holds the lock, a second line names the lock and says what to do: `The lock
  <path> is held by relay process <pid> (started <time>): oar stop, or end
  process <pid>.` When the lock names a process that cannot be told to be a
  relay: `The lock <path> names process <pid>, which cannot be told to be a
  relay: if no relay is running, end process <pid> or delete the lock.`
- <kbd>Added in 0.9.14</kbd> A relay that is still bringing over the database it ran on
  until now (the first start after the update to 0.9.14) is not counted as
  failed: `oar start` says `The relay (process <pid>) is bringing over the
  database it ran on until now (…) and is still running; it answers once that
  is done.` and names its log. <kbd>Added in 0.9.20</kbd> The same holds while the relay
  backs up its database before a new version's migrations (`is backing up its
  database … before this version's migrations`), or waits for an
  [`oar backup`](#backup) that is writing a copy.
- A lock whose relay is still starting is waited for, up to 5 seconds. A lock
  of an earlier version whose relay does not answer is removed (`Removing a
  leftover relay lock`); <kbd>Added in 0.9.14</kbd> a lock this version wrote is left to
  the relay, which tells a stale one itself (see
  [One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock)).
- A port that another program holds, or a relay with another token: `Port
  <port> is in use by another program, or by a relay with another token.` and
  a hint to pick another port with `oar setup --port <port>`.
- In WSL it warns when Windows holds the port ([WSL](#wsl)).

Exit code 0: the relay runs, or is still bringing over its database. Exit
code 1: no config, a git checkout, the port is taken, or the relay did not
come up.

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

Needs a config (exit 1 without one).

- The relay is asked to stop through its own interface and stops once no turn
  is running. If turns are running, `Waiting for the relay's running turns to
  finish …` is printed. `oar stop` waits up to 30 seconds, then prints `The
  relay is stopped.`, or `The relay is still busy; it stops by itself when its
  running turns finish (at once: oar stop --now).` Both exit 0.
- <kbd>Added in 0.9.20</kbd> That holds under the systemd service too. The unit stays
  enabled, and the line adds `The service stays enabled: it starts again at
  the next boot, or with: oar start`. Before 0.9.20 the service was stopped at
  once.
- `--now` does not wait. Under the service it runs `systemctl --user stop oar`,
  which ends running turns, and says `The relay service is stopped. It starts
  again at the next boot (without lingering: at the next login); to take it
  out: oar service remove`. Without the service it asks the relay to stop at
  once. Under the service, a relay that does not answer is stopped through
  `systemctl` in the same way.
- <kbd>Added in 0.9.27</kbd> `--now` asks first on a terminal, `Stop the relay now?
  Running turns are cut off. [y/N]`. Without a terminal it needs `--yes` and
  otherwise says `No terminal to ask on. To go ahead without the question,
  run: oar stop --now --yes` (exit 1). This guards against a slip; it is not a
  protection.
- <kbd>Added in 0.9.27</kbd> Without the service, `oar` asks the relay with its own
  [agent token](#agent-token), straight over loopback. A relay of an earlier
  version, or a call that passes a proxy, answers `The relay refused: stopping
  it is for you to do in the web UI (︙ → Restart web relay), since the oar
  command holds an agent token, not the relay token.`
- No relay running: `The relay is not running.`, exit 0.
- Port held by something else: `Port <port> is in use by another program, or
  by a relay with another token.`, exit 1. If the lock file names a live process of
  this install, a second line gives its process id and tells you to restart it
  from its web UI ([**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart)) or to end that process.
- `The relay did not accept the stop request.` or a failed `systemctl`: exit 1.

On Windows, and where the service is installed but not running, the relay is
stopped through its own interface; `--now` there asks it not to wait. See
[Restarting the relay](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart) for what a
stop does to running turns.

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

Restarts a running relay so that it loads a new version and reads the config
again, then prints the relay URL. A stopped relay is started instead, as with
[`oar start`](#start). Needs a config.

- <kbd>Added in 0.9.20</kbd> With the systemd service running, the relay is asked too and
  waits for its running turns. Then it hands the restart to systemd, which
  starts the whole service afresh with the code on disk. Before 0.9.20 systemd
  restarted it at once and running turns ended.
- `--now` does not wait. Under the service it runs `systemctl --user restart
  oar`, after clearing the unit's restart backoff, and running turns end
  ([Restarting the relay](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart)).
  Without the service the relay restarts at once, as with **Restart now**.
  Under the service, a relay that does not answer or refuses is restarted
  through `systemctl` in the same way. <kbd>Added in 0.9.27</kbd> Like `oar stop --now`,
  it asks `Restart the relay now? Running turns are cut off. [y/N]` on a
  terminal and needs `--yes` without one.
- The relay is asked to restart and waits for its running turns. The
  command waits up to 60 seconds for the relay to answer on the config's port
  with the config's token, then prints `The relay restarted.` If turns are still
  running: `The relay is still busy; it restarts by itself when its running
  turns finish.`, exit 0. <kbd>Added in 0.9.13</kbd> The restart is queued as with
  **🌄 Restart web relay**: the browsers show its banner, and after **Ask
  after a queued relay restart has waited** it asks there whether to restart
  now, keep waiting or cancel ([The restart waits](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#queued)).
- Exit 1 with `The relay came back on its earlier port and token: it was
  started with fixed ones (on its command line). Stop it, then run: oar
  start`: a relay started with a port and token on its command line, for
  example by [`oar copilot`](#copilot) of an earlier version, keeps them.
- Exit 1 with `The relay did not accept the restart request. Restart it from
  the web UI (︙ → Restart web relay).` ([Restart web relay](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart)), `systemctl --user restart oar failed`,
  or `The relay did not come back — see <log folder>/server-err.log` (through
  the service: `see journalctl --user -u oar`).
- A port held by something else: the message of [`oar stop`](#stop), exit 1.

<a id="status"></a>

## `oar status`

```bash
oar status
```

Prints the state of the relay and exits with a code a script can test.
<kbd>Added in 0.9.46</kbd> It only reads: it starts nothing and writes or removes no file,
the relay's lock included.

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| Line | Meaning |
|---|---|
| `Not set up yet — run: oar setup` | No config; only the version line comes before it |
| `OAR <version>, schema <n>` | <kbd>Added in 0.9.46</kbd> This `oar`'s version and the schema it knows |
| `Relay: <version>, schema <n>` | <kbd>Added in 0.9.46</kbd> The running relay's. While none answers: `Database: schema <n> (<path>)`, read without changing it; schema 0 is a database no 0.9.46 or newer has started on. `Relay: an older OAR, version unknown (process <pid> holds its lock)` for an older relay that holds its lock and does not answer |
| `The relay is running on port <port> (<access>): <url>` | The relay answers `oar`'s token. *Access* is *LAN access* or *this machine only*. The URL has no token |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>Added in 0.9.46</kbd> A live process holds the relay's lock, but the relay does not answer: it is starting, recovering, or failing to start. The line names its `relay-console.log` |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>Added in 0.9.46</kbd> The relay runs but its disk does not take writes; see [Relay on hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold) |
| `This oar (…) is older than …` / `is newer than …` | <kbd>Added in 0.9.46</kbd> The versions do not match; see [Version check](#version-check) |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Nothing answers on the port |
| `Port <port> is in use by another program, or by a relay with another token.` | Something answers, but it is not this relay with this token |
| `Owner token: <state>` | <kbd>Added in 0.9.27</kbd> Whether a relay token is set: `set (hashed)`. Never the token |
| `Service: <state>` | *installed, running*, *installed* or *not installed*; <kbd>Added in 0.9.20</kbd> *not installed (oar.service belongs to another OAR install)* when the unit is another install's. Left out where there is nothing to report: macOS, a Linux without a systemd user session, a git checkout outside Linux |
| `Tunnel: <state>` | Only when the built-in Cloudflare tunnel is on in the config. For a running relay: `running`, `not connected`, `not connected (<reason>)` or `off: <reason>`. Otherwise `managed (cloudflared: <path>)` or `managed, cannot start: <reason>` |
| a warning | `The relay runs with its earlier settings; restart it to apply the new ones.` after a `oar setup` that changed the port or token; in WSL, that Windows holds the port |

Exit code 0: the relay runs (<kbd>Added in 0.9.46</kbd> on hold too). Exit code 3: it is
stopped, the port is held by something else, or there is no config.
<kbd>Added in 0.9.46</kbd> Exit code 4: a live relay process holds the lock but does not
answer.

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

Prints the address to open in a browser, the same way `oar setup` ends.
<kbd>Added in 0.9.27</kbd> It prints no token: the relay keeps only its hash, so no file
holds one to print. Needs a config (exit 1 without one). Otherwise exit 0.

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- With LAN access, the address is the machine's first non-internal IPv4
  address, and a QR code for it follows the first line.
- With LAN access but no network address: `LAN access is on, but this machine
  has no network address.` In WSL's default (NAT) networking the address is
  internal to WSL; the output says so and names a tunnel or mirrored networking
  as ways out. No QR code in these cases.
- When the running relay reports a tunnel address, a `Tunnel URL:` line
  follows, with a QR code for it.
- A last line says `The relay is not running. Start it with: oar start`, or,
  after a setting change, that the relay runs with its earlier settings until
  `oar restart`.

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>Added in 0.9.27</kbd>

Prints a sign-in link and its QR code that sign one browser in, once, within
10 minutes, without the relay token:

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- The link is for the address a phone reaches: the tunnel, else the LAN
  address. With access for this machine only it says `That address is this
  machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.`
- It works only in a terminal: without one on its input and output it says
  `oar url --sign-in prints a sign-in link only in a terminal (stdin and
  stdout); --yes does not change that. In the web UI: Settings → Security →
  Sign in another device.` It also refuses with `OAR_AGENT_TOKEN` set (an
  agent's shell) and when the relay is not running.
- A new link replaces the one before it, which then no longer works; the
  command says so.
- The relay makes at most 3 such links in 10 minutes. Every other signed-in
  browser is told of the new sign-in ([New sign-in
  notices](https://github.com/oar-sh/oar/wiki/Security#new-signins)), and the list of browsers says *from
  the terminal (oar url --sign-in)* for it.
- None of this is a boundary against an agent on the same machine; see
  [What this does not close](https://github.com/oar-sh/oar/wiki/Security#not-closed).

<a id="agent-token"></a>

## `oar agent-token` <kbd>Added in 0.9.27</kbd>

```bash
oar agent-token
```

Prints an agent token (`oara1_…`) for scripts on the relay host. Send it as
`Authorization: Bearer <token>`: it opens the routes agents may use, such as
`relay_tool` or queuing a restart, never yours (see
[What agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens)). <kbd>Added in 0.9.47</kbd> It prompts
a session through `relay_tool` `send`; a direct `POST /api/message` only while
**Settings → Security → Direct prompts from host scripts** is on (see
[Prompts from agents and scripts](https://github.com/oar-sh/oar/wiki/Security#prompts)). It is not the relay
token, which no file holds. Inside a session, `OAR_AGENT_TOKEN` is set
already. Before the relay's first start it says `No agent token yet: the relay
makes its agent key at its first start (oar start).` and exits 1.

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

Installs a newer release of OAR from npm and asks a running relay to restart.
It is the terminal twin of the **Update** button in **Settings → General** ([Updating OAR](https://github.com/oar-sh/oar/wiki/Updating-OAR#web)). A
git checkout prints `This install runs from a git checkout — update with git
pull, then restart the relay.` and exits 1.

| Option | Value | Default | Effect |
|---|---|---|---|
| `--beta` | none | off | Takes the version of the beta channel from the update manifest ([Channels](https://github.com/oar-sh/oar/wiki/Updating-OAR#channels)). Without it, a beta version follows the beta channel and any other follows stable. A channel with no version falls back to stable |
| `--to` | `X.Y.Z`, optionally with a prerelease (`X.Y.Z-beta.N`) | newest of the channel | Installs exactly this version straight from npm, without the manifest. Older versions work too; it does not compare with the running one |

> [!WARNING]
> **Write --to with a space**
>
> `--to 0.9.2` works. `--to=0.9.2` passes the check on the command line but is
> ignored: `oar update` then installs the newest release of the channel.

What it does:

1. Without `--to`, fetches `https://oar.sh/latest.json` (5 seconds), on every
   run, whether or not the [automatic check](https://github.com/oar-sh/oar/wiki/Updating-OAR#check) is on in the web UI.
2. If the channel's version is not newer than the running one: `Already up to
   date (<version>).`, exit 0.
3. Prints `Updating @oar-sh/oar <old> -> <new> ...` and runs `npm install -g
   @oar-sh/oar@<version>`. Away from Windows it runs the npm beside
   the Node.js that runs `oar`, into the prefix the package sits in; on
   Windows, `npm.cmd`. npm
   prints its own output; then `Installed @oar-sh/oar@<version>.`
   <kbd>Added in 0.9.24</kbd> It passes no `--allow-scripts`, because no package of
   0.9.24 has an install script; 0.9.23 passes `--allow-scripts=koffi`.
   <kbd>Added in 0.9.33</kbd> It passes `--ignore-scripts`. See
   [npm 12 and install scripts](https://github.com/oar-sh/oar/wiki/Updating-OAR#allow-scripts) and, for
   `--to 0.9.23`, [Going back to 0.9.23](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-23).
4. <kbd>Added in 0.9.23</kbd> On Termux, 32-bit ARM and FreeBSD, builds the SQLite
   binding as [`oar build-native`](#build-native) does. <kbd>Added in 0.9.33</kbd> Before
   step 3 it checks for node-gyp, Python 3, make (`gmake` on FreeBSD) and a
   C++ compiler; when one is missing: `Not updated to <version>: its SQLite
   binding could not be built here (…).`, what to install, exit 1, nothing
   installed. When the build fails, it keeps the running binding if
   better-sqlite3 is the same version, or installs the running version
   again: `Not updated: <version> cannot run here without that build, so
   <running> is installed again, whole. The relay keeps running it.`, exit 1.
   Only when that fails too: `The relay keeps running the version it has
   loaded. Run oar build-native, then restart it.`, exit 1. No restart is
   requested after a failure.
5. <kbd>Added in 0.9.28</kbd> Removes the Copilot CLI extension wrapper that `oar copilot`
   of an earlier version wrote into `~/.copilot/extensions/web-relay/`, which
   would now fail on every start of the Copilot CLI: `Removed the Copilot CLI
   wrapper an earlier version wrote: <path>`. A wrapper edited by hand, or one
   whose extension is still there (another install of an earlier version),
   stays.
6. If a relay runs, asks it to restart once the queue is idle (`Relay restart
   requested — it restarts once the queue is idle.`); with none, `No running
   relay detected — the update loads on the next start.` A refusal prints `Could
   not request a relay restart; restart it manually to load the update.`
   <kbd>Added in 0.9.27</kbd> It asks with `oar`'s own [agent token](#agent-token).

> [!NOTE]
> **Updating from 0.9.26 or older without the systemd service**
>
> After the update to 0.9.27, a relay started with `oar start` (macOS, or Linux
> without the user service), by the Windows autostart or by `oar copilot` of an
> earlier version needs
> one stop and start of its own: its watching process still holds the old relay
> token on its command line. See [Upgrade notes for
> 0.9.27](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-27).

Exit code 0: installed, or already up to date. Exit code 1: a git checkout;
`--to` is not a version like `0.9.2`; the manifest cannot be fetched (`Could
not fetch <url>.`), has another `schemaVersion` than 1, or carries no usable
version; `npm install` failed (`the running install is unchanged`);
<kbd>Added in 0.9.23</kbd> the SQLite binding did not build.

| Variable | Effect |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | Blocks the manifest request. `oar update` then exits 1 and points to `oar update --to X.Y.Z`, which still works |
| `OAR_UPDATE_MANIFEST_URL` | Reads the manifest from this URL instead |

<a id="build-native"></a>

## `oar build-native` <kbd>Added in 0.9.23</kbd>

```bash
oar build-native [--force]
```

Builds the SQLite binding of better-sqlite3 in the installed package.
better-sqlite3 ships a prebuilt one for Linux, macOS and Windows on x64 and
arm64; there the command prints `better-sqlite3 ships a prebuilt SQLite
binding for <platform>-<arch>; nothing to build.` and exits 0, so an installer
may run it everywhere. Anywhere else, on Android under Termux, on 32-bit ARM
and on FreeBSD, it compiles the binding with node-gyp: the one that comes with
npm, <kbd>Added in 0.9.33</kbd> else a global one (`npm install -g --ignore-scripts
node-gyp`); it no longer falls back to `npx --yes node-gyp`. It needs Python 3, make and a C++ compiler; on
Termux, `pkg install python clang make`. In a git checkout it is
`node bin/oar.js build-native`.

| Option | Value | Default | Effect |
|---|---|---|---|
| `--force` | none | off | Builds where a prebuilt binding ships too. That only tests the build tools: better-sqlite3 loads its prebuilt binding first |

It prints `Building the SQLite binding of better-sqlite3 for <platform>-<arch>
in <folder>; this takes a few minutes.`, the build's own output, then opens a
database with the new binding to check it, and ends with `The SQLite binding
is built.` A build may take up to 30 minutes before it is stopped. When it
fails, it prints `The build of the SQLite binding failed: <reason>.` and,
when a tool is missing, what to install: `Install the build tools first: pkg
install python clang make, then run oar build-native again.` on Termux, or
`Install Python 3, make and a C++ compiler (build-essential on Debian and
Ubuntu), then run oar build-native again.` elsewhere. Without such a hint it
prints the end of the build's output.

The **Update** button and [`oar update`](#update) run the same build
themselves on these platforms, before the relay restarts. A relay started
without the binding prints, and exits:

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

Exit code 0: built, or nothing to build. Exit code 1: the build failed, or the
built binding does not load.

<a id="sdk"></a>

## `oar sdk` <kbd>Added in 0.9.24</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

The relay downloads the [agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks)
on demand. `oar sdk` and `oar sdk status` print the same lines as the agent
SDK part of [`oar doctor`](#doctor), read from the disk alone, and exit 0.

`oar sdk install` installs one now, without the relay, for a headless host
whose web UI is the problem: `claude` is the Claude Agent SDK of Claude,
Claude API and DeepSeek chats, `cursor` the Cursor SDK, and `koffi` the
Windows helper, Windows only. It uses the same folder, versions, limits and
lock as the relay, so a relay that installs the same SDK meanwhile is waited
for. npm's output streams to the terminal. In a git checkout it is
`node bin/oar.js sdk install …`.

| Option | Value | Default | Effect |
|---|---|---|---|
| `--reinstall` | none | off | Installs the pinned version again, also when it is installed already |

It ends with `[oar] <SDK> <version> is ready in <folder>.` and exit 0. A
failed install prints the SDK and the error and exits 1, for example
`[oar] Windows helper (koffi) is not available on this platform (linux-x64).`
Without the SDK it prints `[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` and exits 2. <kbd>Added in 0.9.27</kbd> A `--reinstall` that fails says
so and names the folder that stays in use, `[oar] <SDK>: the reinstall
failed: <reason>. The installed folder <folder> stays in use.`, and exits 1;
before, it said the SDK was ready.

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

Starts the relay at every login. `oar service` alone is `oar service status`. A
git checkout is refused (exit 1), <kbd>Added in 0.9.20</kbd> except on Linux. The
[Start at login](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically) page explains the service
from the owner's side.

<a id="service-linux"></a>

### Linux

A systemd *user* unit, `oar.service`, in `~/.config/systemd/user/`. It runs the
relay with the config, data and log folders of this install and the `PATH` of
your shell plus `~/.local/bin` and the folder of the Node.js in use.
<kbd>Added in 0.9.20</kbd> After a crash, the relay's own supervisor starts it again
twice; after that systemd starts it after 2 seconds, then with longer waits up
to 5 minutes, and never gives up (systemd before 254: every 10 seconds). Up to
0.9.19 systemd restarted it 5 seconds after a crash.

| Word | What it does |
|---|---|
| `install` | Needs a config. Writes the unit; runs `loginctl enable-linger` so the relay survives a logout (if that fails it prints the command to run yourself); reloads systemd; stops a relay you started by hand so the service can take the port; enables and starts the service. If that relay does not stop, the service is enabled and takes over at the next boot (without lingering, at the next login), or once that relay has stopped and you run `oar start`. When the service already runs and the unit changed: `The new unit applies at the next restart: oar restart --now` |
| `remove` | Disables and stops the service, deletes the unit, reloads systemd. `The service is not installed.` if there is none |
| `status` | `Service: installed, running`, `installed, not running`, `not installed`, or <kbd>Added in 0.9.20</kbd> `not installed for this install`. Then `Unit: <path> (<whose>)`, one `Drop-in: <file> (your own settings, kept)` line per file in `oar.service.d/`, and `Lingering is off: the relay stops when you log out.` when it is |

<kbd>Added in 0.9.20</kbd> *Whose* is `written by OAR for this install`, `written by an
earlier OAR version`, `written by OAR for another install (<folder>)` or
`hand-made`. A unit that is hand-made or another install's is left as it is
by `install`, `remove` and `oar setup --start`, which name it; `install` and
`remove` then exit 1:

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| Option | Effect |
|---|---|
| `--replace` | <kbd>Added in 0.9.20</kbd> Replaces the hand-made unit with this install's (`install`) or removes it (`remove`), after keeping a copy as `oar.service.bak` beside it (`oar.service.bak-2` when that is taken): `Kept a copy of <unit> as <copy>` |

<kbd>Added in 0.9.20</kbd> In a git checkout, `node bin/oar.js service install` writes a
unit that runs `node server/server.js` in the checkout, on the checkout's own
config, data and logs, as `npm start` does. Variables such as
`COPILOT_WEB_RELAY_DATA_DIR` set in your shell are not carried over; `install`
names each one and says to put it in a file in `oar.service.d/`. A hand-made
unit counts as the checkout's service only when its `ExecStart` runs
`<checkout>/server/server.js`.

Without a systemd user session the command says so and exits 1. In WSL the
message adds how to switch systemd on: `systemd=true` under `[boot]` in
`/etc/wsl.conf`, then `wsl --terminate <distro>` from Windows.

<a id="service-windows"></a>

### Windows

An entry in your Startup folder starts the relay when you sign in.

| Word | What it does |
|---|---|
| `install` | Needs a config. Switches the sign-in start on; it does not start the relay now (`Start it now with: oar start`) |
| `remove` | Switches it off: `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`, `on, at boot (scheduled task)` or `off` |

A start at boot through a scheduled task is set up with
[`oar autostart boot`](#autostart) or in the web UI under
**Settings → General → Autostart (Windows)** ([Windows](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-boot)). While that task is ready, `install` and `remove`
refuse (exit 1) with `The relay starts at boot through a scheduled task. Change
that with oar autostart signin|off, or in the web UI: Settings → General →
Autostart (Windows).`; `status` reports it.

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start`,
exit 1 for every word.

Exit code 0: done, or `status`. Exit code 1: a git checkout outside Linux,
macOS, no systemd user session, no config on `install`, a hand-made unit
without `--replace`, a scheduled boot task on Windows, or the relay did not
come up after `install`. Exit code 2: a word other than the
three, or a second word.

<a id="autostart"></a>

## `oar autostart` <kbd>Added in 0.9.15</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

Switches how the relay of this install starts by itself. `oar autostart` alone
is `oar autostart status`. A git checkout is refused (`This is a git checkout —
autostart is for global installs.`, exit 1). `signin` and `boot` need a config;
`off` and `status` do not. [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows)
explains the modes from the owner's side.

<a id="autostart-windows"></a>

### Windows

| Word | What it does |
|---|---|
| `signin` | Writes the entry in your Startup folder, and removes the boot task if there is one (one administrator prompt). Prints `The relay starts when you sign in to Windows.` It does not start the relay now |
| `boot` | Registers the scheduled task `oar-relay` and its launcher (one administrator prompt: `Confirm the administrator prompt to register the boot task …`), and removes the sign-in entry. Prints `The relay starts at boot, before anyone signs in (scheduled task \oar-relay).` In boot mode already, it changes nothing and asks for no prompt; if the generated launcher is missing or from an earlier version, it registers the task again, with one administrator prompt |
| `off` | Removes the boot task (one administrator prompt) and the sign-in entry. `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | The mode and every entry, each `(generated by OAR)` or `(hand-made)`; see [Status](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-status) |

The administrator prompt appears on the PC's own desktop and is waited for up
to 2 minutes. Only the `schtasks` call runs elevated. A declined prompt
changes nothing (`Nothing changed: the administrator prompt was declined.`).
After a switch with `--replace`, each copy is named: `Kept a copy of <entry>
as <copy>`. A switch that failed after the prompt puts back the tasks it
deleted, and its error line ends with `Copies kept: …`.

Only entries that OAR generated are deleted or written over. While an entry
made or edited by hand would stay beside the new mode, or be replaced by it,
nothing changes and the entry is named; see [Entries OAR did not make](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-hand-made).

| Option | Effect |
|---|---|
| `--replace` | Replaces hand-made entries with OAR's own. It keeps a copy of each first, as `<name>.bak` in the OAR folder: a launcher's beside it, a task's exported XML (`<task>.task.xml.bak`), a Startup entry's. Without `--replace`, a hand-made entry is never changed |

A boot task that cannot be read (for example *Access is denied*) stops every
switch, `--replace` included: `Nothing changed: the boot task could not be
read (<reason>).`

<a id="autostart-other"></a>

### Linux and macOS

On Linux the words map onto [`oar service`](#service): `signin` and `boot` run
`oar service install`, `off` runs `oar service remove`, `status` runs
`oar service status`. With lingering the service starts at boot. On macOS:
`Autostart is not supported on macOS yet. Start the relay with: oar start`,
exit 1.

Exit code 0: done, or `status`. Exit code 1: a git checkout, macOS, no config
for `signin` or `boot`, a hand-made entry in the way, a declined or failed
administrator prompt, a boot task that cannot be read, or a sign-in entry that
cannot be changed; on Linux, those of `oar service`. Exit code 2: another
word, a second word, or another option.

<a id="uninstall"></a>

## `oar uninstall` <kbd>Added in 0.9.15</kbd>

```bash
oar uninstall [--purge] [--yes]
```

Takes OAR off the machine and keeps your data. A git checkout is refused
(`This is a git checkout — there is no global package to uninstall.`, exit 1).
<kbd>Added in 0.9.27</kbd> On a terminal it asks first, `Uninstall OAR? The relay stops
and the package is removed (the data stays unless --purge). [y/N]`; without a
terminal it needs `--yes`. With `--purge` it then asks its questions (below);
then, in order:

1. Stops the relay, as [`oar stop`](#stop) does: it waits for running turns.
   A relay that is still busy afterwards ends the command (`The relay finishes
   its running turns first; it stops by itself after them.`), and nothing else
   is changed. A relay that holds its lock without answering, while it brings
   over a database or starts, ends it too: `The relay (process <pid>) is
   bringing over its database and does not answer yet; once oar status says it
   runs, run oar uninstall again.`, or `A relay (process <pid>) holds <lock>
   without answering; stop it (oar stop, or end process <pid>).`
2. Removes the autostart entries OAR generated for this install: on Windows the
   boot task (one administrator prompt) with its launcher and task XML, and the
   sign-in entry; on Linux the systemd unit, if it is the one
   `oar service install` wrote. Then the Copilot CLI extension wrapper in
   `~/.copilot/extensions/web-relay/` that `oar copilot` of an earlier version
   wrote for this install. An entry
   or wrapper made or changed by hand, or one of another install, stays and is
   named (`Left as it is: <path> (hand-made)`).
3. With `--purge`, deletes the data (below).
4. Starts `npm uninstall -g @oar-sh/oar` in the background, with the npm
   beside the Node.js that runs `oar` and into the prefix the package sits in
   (on Windows, `npm.cmd`). npm
   cannot remove a package while it runs, so this waits until `oar` has ended
   (up to 2 minutes), then writes npm's outcome to `oar-uninstall.log`: in the
   OAR `logs` folder, or with `--purge` in the temp folder.

It ends with what it did:

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

When the data folder lies outside the state folder, the line names both.
Session workers keep running when the relay stops, and npm cannot remove the
files a running program holds. When programs still run from the package, the
command names their process ids, and npm leaves their files in a hidden
`.oar-*` folder beside where the package was; the log names that folder.
Delete it once they have ended, at the latest after a reboot.

If a step fails, the command stops with the reason (for example `Uninstall
stopped: <reason>.` or `The relay did not stop.`), then `Done: …` and
`Not done: the autostart entries; the package.` (with `--purge` also `the
data`), and `Run oar uninstall again once that is sorted out.` (with
`--purge`: `oar uninstall --purge`).

| Option | Effect |
|---|---|
| `--purge` | Also deletes the state folder for good: the config, the database with every conversation, <kbd>Added in 0.9.20</kbd> its backups, the uploads and the logs, <kbd>Added in 0.9.24</kbd> and the agent SDKs in `sdks/`; a folder `OAR_SDK_DIR` puts outside the state folder stays. It first says `--purge deletes <folder> for good: …`, then asks you to type `delete` (`Type "delete" to confirm: `); anything else ends it with `Not confirmed. Nothing was changed.` Ctrl+C, or no input to read, ends it with exit code 130 and nothing changed |

With `--purge`, some folders get a question of their own, `[y/N]`, after the
`delete`: the state folder when it lies inside a git checkout,
`rescued-package-data` (data an earlier version kept inside its package), and
a data folder outside the state folder (`dataDir` in the config, or
`COPILOT_WEB_RELAY_DATA_DIR`). Whatever you type, `--purge` deletes nothing in
a state folder that is a drive or file-system root, your home folder or a
folder above it, a system folder or a folder above one, a folder inside the
Windows folder, a git checkout, or a folder without an OAR config or database
in it: `--purge deletes nothing in <folder> (<reason>). Nothing was changed.`
An extra folder like that is not offered (`Not deleted, and not offered: …`).
<kbd>Added in 0.9.20</kbd> Backups in a `dbBackups.dir` outside the state folder are not
deleted: `Not deleted: the database backups in <folder> (dbBackups.dir in the
config); delete them yourself if you want them gone.`

Exit code 0: the package removal is started. Exit code 1: a git checkout; a
state folder `--purge` refuses; `delete` not typed; a relay that did not stop
or holds its lock without answering; an autostart entry that could not be
removed (a declined prompt, a boot task that cannot be read); a folder that
could not be deleted; npm could not be started (`remove it yourself: npm
uninstall -g @oar-sh/oar`). Exit code 2: another option. Exit code 130:
Ctrl+C at a question.

<a id="copilot"></a>

## `oar copilot`

Removed in 0.9.28, with the Copilot terminal session it opened. Copilot runs
in the relay's web page; start the relay with [`oar start`](#start) or the
[service](#service). `oar copilot`, `oar -- <args>`, `--install-extension`
and `--no-install-extension` now print the usage text after this line and
exit 2:

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) and the relay's first start remove the wrapper that
`oar copilot` wrote into `~/.copilot/extensions/web-relay/`; see
[Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#outside).

<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

Prints what `oar` finds. No options, changes nothing, exits 0.

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| Line | Meaning |
|---|---|
| `mode` | `global install` or `git checkout` |
| `state root` | The state folder; `(repo-local server/)` in a git checkout |
| `config` | The config path, with `(missing — run: oar setup)` when there is none; `port`, `owner token` and `tunnel` are then left out |
| `port` | The config's port; `localhostOnly: yes` is this machine only, `no` is the network |
| `owner token` | <kbd>Added in 0.9.27</kbd> `set (hashed)` when the relay keeps a token's hash; never the token. Before 0.9.27 the line was `auth token`, `set` or `MISSING` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)`, or `managed, cannot start: <reason>` |
| `database` | The path and size in MB, or `(not created yet)`. <kbd>Added in 0.9.20</kbd> The file is `oar.db`, or `copilot.db` on an install from before 0.9.20. Lines below it name what is odd: `copilot.db` beside `oar.db` (the next start compares the two), or a `-wal` or `-shm` without its database |
| `backups` | <kbd>Added in 0.9.20</kbd> The backup folder, or why nothing is written there. Below it: whether the relay backs up at start and how many it keeps, the last result (`written <file>`, or `skipped:` or `failed:` with the reason), this relay's own backups, and other files in the folder, which are never rotated. See [Backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) |
| `provider CLIs` | `copilot`, `claude` and `grok`: the first line of `<cli> --version` (cut at 60 characters), `installed` if there is none, `not found` if the command fails or is missing (5 second limit; <kbd>Added in 0.9.28</kbd> 30 seconds for `copilot`, whose first run after an install or an update unpacks it). Before 0.9.28 the first line was `gh (Copilot)`, the GitHub CLI. <kbd>Added in 0.9.24</kbd> Cursor has no line here: it needs no CLI, and its SDK is under `agent SDKs` |
| `agent SDKs` | <kbd>Added in 0.9.24</kbd> The SDK folder, then one line per SDK with the version this release pins and its state: `ready`; `not installed (installs on first setup or first chat)`; `<version> installed; the relay installs <pinned> at its next start or first chat` after an update; `not available on this platform`. `koffi` is listed on Windows only. In a git checkout that runs its devDependencies the first line reads `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)`, and each SDK `from the checkout (devDependency)`. See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks) |
| `warning` | In WSL, when Windows holds the relay's port |

<a id="backup"></a>

## `oar backup` <kbd>Added in 0.9.20</kbd>

```bash
oar backup [--reason <text>]
```

Copies the relay's database into the backup folder, safely also while the
relay runs. The copy is named `oar-<version>-<time>-manual.db`, or with the
reason you give instead of `manual`: `--reason before-cleanup` or
`--reason=before-cleanup`, cut down to lowercase letters, digits and dashes.
It counts toward `dbBackups.keep` like the copies the relay makes at a new
version's start, and the same rotation and skips apply; see
[Backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup). It works in a git checkout too, as `node bin/oar.js backup`.

It never creates a database: `No database in <folder> to back up (neither
oar.db nor copilot.db).` When another backup of the same database runs: `Not
backing up now: another backup of this database is running (process <pid>);
run oar backup again once it is done.`

Exit code 0: a copy was written, or skipped with a warning (a full disk, a
folder with a `DO_NOT_TOUCH` file). Exit code 1: no copy could be made.

<a id="help"></a>

## `oar help` and `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` prints the usage text. `version` prints the installed version, for
example `0.9.20`. Both exit 0. `--version` and `-v` work only without a
command.

<a id="files"></a>

## Where `oar` keeps its files

`oar` works on one install: the package it was started from and its state
folder.

| Install | State folder | Config | Data | Logs |
|---|---|---|---|---|
| Global, macOS and Linux | `~/.oar` | `config.json` in it | `data/` | `logs/` |
| Global, Windows | `%APPDATA%\oar` | `config.json` in it | `data\` | `logs\` |
| Git checkout | `server/` of the checkout | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs` (Windows: `%LOCALAPPDATA%\copilot-remote\logs`); `npm start` writes to `server/logs` |

`OAR_STATE_ROOT` moves the state folder of a global install. A package folder
that contains `.git` counts as a git checkout. The data folder holds the
database, <kbd>Added in 0.9.20</kbd> `oar.db` or on older installs `copilot.db`, the lock file `relay-server.lock` and, between a
`oar setup` and the restart that applies it, `relay-previous.json`. The logs
are `server.log` and `server-err.log`. Other places `oar` writes:
`~/.config/systemd/user/oar.service` (Linux service), `oar-web-relay.cmd` in
the Windows Startup folder, `oar-web-relay-launcher.cmd`, the boot task's XML,
`oar-relay-elevate.ps1`, `oar-web-relay.log` and `oar-web-relay-launcher.log` in `%APPDATA%\oar`.
`oar update` and `oar uninstall` remove `~/.copilot/extensions/web-relay/extension.mjs`,
which `oar copilot` of an earlier version wrote.
<kbd>Added in 0.9.15</kbd> `oar autostart --replace` keeps its copies as `<name>.bak` in
the state folder, <kbd>Added in 0.9.20</kbd> `oar service --replace` its copy as
`oar.service.bak` beside the unit, `oar backup` writes to `backups/` in the
state folder, and `oar uninstall` writes `oar-uninstall.log` to the log
folder (with `--purge`, to the temp folder).

<a id="env"></a>

### Environment variables

| Variable | Used by | Effect |
|---|---|---|
| `OAR_STATE_ROOT` | all | The state folder of a global install |
| `OAR_SDK_DIR` | `sdk`, `doctor` | <kbd>Added in 0.9.24</kbd> The agent SDK folder instead of `sdks` in the state folder, as for the relay |
| `OAR_AGENT_SDK_SOURCE` | `sdk`, `doctor` | <kbd>Added in 0.9.24</kbd> `store` makes a git checkout use the SDK folder and ignore SDK packages installed into its `node_modules` by hand. <kbd>Added in 0.9.42</kbd> A checkout uses the SDK folder anyway unless such packages are there |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` blocks the manifest request; `--to` still works |
| `OAR_UPDATE_MANIFEST_URL` | `update` | Another URL for the manifest |
| `COPILOT_WEB_RELAY_LOG_DIR` | all | Another log folder |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`, `restart`, `setup`, `uninstall`, Windows autostart | Handed to the relay as its data folder when these start it, except by the Linux service. `setup` migrates into it, and `uninstall` names it and offers it under `--purge`. `oar` itself looks for the lock file in the default data folder |
| `COPILOT_CLOUDFLARED_MODE`, `COPILOT_CLOUDFLARED_TOKEN`, `COPILOT_CLOUDFLARED_BINARY` | `status`, `doctor` | Change the `Tunnel:` line of `status` and the `tunnel` line of `doctor`, as they change the relay's [tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel) |
| `COPILOT_CONFIG_HOME` | `update`, `uninstall` | The Copilot home folder in which they look for the wrapper an earlier `oar copilot` wrote, default `~/.copilot` |
| `APPDATA`, `USERPROFILE`, `LOCALAPPDATA`, `XDG_CONFIG_HOME` | all | Windows and legacy folder locations |
| `NO_COLOR` | menu | Switches colour off |
| `PATH` | `service install` | The service gets this `PATH` (plus `~/.local/bin` and the Node.js folder) |

<a id="finding"></a>

### How `oar` finds the relay

`oar` reads the port from the install's `config.json` and asks
`http://localhost:<port>/api/status` with a token: <kbd>Added in 0.9.27</kbd> its own
[agent token](#agent-token), made from a key in the relay's data folder, since
no file holds the relay token:

| Answer | `oar` reads it as |
|---|---|
| The status of a relay | The relay runs |
| Any other answer (a wrong token, another program), or no reply within 2.5 seconds | The port is held by another program, or by a relay with another token |
| The connection is refused | The relay is stopped |

A lock file is no proof: it can outlive its relay. `oar start` waits for a relay that holds it and does not answer yet, and
removes only a lock an earlier version wrote. `oar update` takes a live lock as
a running relay. `oar uninstall` does not go on while a live process holds
it. Between an `oar setup` that changed the port or
token and the restart that applies it, the relay still answers on the old
ones; `oar` finds it through `relay-previous.json` and says it runs with its
earlier settings.

With the service installed on Linux, `start` goes through systemd, and
<kbd>Added in 0.9.20</kbd> `stop` and `restart` ask the relay through its own interface
too, which waits until no turn is running; only `--now`, or a relay that does
not answer, goes through systemd at once. Without the service, `start`
launches a detached process and `stop` and `restart` use the relay's own
interface. On Windows autostart is never involved in
`start`; `status` shows `Service: installed` when autostart or the boot task is
on.

<a id="wsl"></a>

### WSL

In WSL, `oar` detects the distribution (`WSL_DISTRO_NAME` or `WSL_INTEROP`, or
the kernel release) and asks Windows which program holds a port. `oar setup`
refuses a port Windows holds. `oar setup`, `start`, `status` and `doctor` print
`Windows holds port <port> (<program>): a browser on Windows reaches that
program, not this relay. Pick another port: oar setup --port N`. With LAN
access on in WSL's default networking, `oar url` says the address is internal
to WSL.

<a id="exit-codes"></a>

## Exit codes

| Code | Meaning | Commands |
|---|---|---|
| 0 | Done; `stop` and `restart` also when the relay is still busy and finishes by itself | all; `status` only when the relay runs |
| 1 | The command could not do what you asked: no config, a git checkout, the port is taken, the relay did not come up or accept the request, `npm install` failed, <kbd>Added in 0.9.23</kbd> the SQLite binding did not build, <kbd>Added in 0.9.24</kbd> an agent SDK did not install, an administrator prompt was declined, a hand-made autostart entry or unit is in the way, `--purge` was not confirmed, no backup could be made; also an unexpected error | `setup`, `start`, `stop`, `restart`, `url`, `update`, `build-native`, `sdk install`, `service`, `autostart`, `uninstall`, `backup` |
| 2 | Usage error: unknown command or option, a missing value, a bad `--port` or `--autostart`, `--lan` with `--local`, <kbd>Added in 0.9.24</kbd> `oar sdk install` without the SDK, <kbd>Added in 0.9.28</kbd> the removed `oar copilot` | all |
| 3 | The relay is not running (stopped, held by something else, or not set up) | `status` only |
| 4 | <kbd>Added in 0.9.46</kbd> A live relay process holds the lock but does not answer | `status` only |
| 78 | <kbd>Added in 0.9.46</kbd> `CLI_VERSION_MISMATCH`: this `oar` does not match the relay or the database (see [Version check](#version-check)) | `start`, `restart`, `update`, `backup`, `setup`, `service`, `autostart`, `uninstall`, `build-native`, `sdk` |
| 130 | Ctrl+C in a question or in the menu | `setup`, `uninstall`, the menu |

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/oar-command/">oar.sh/docs/reference/oar-command/</a>. Changes made here are overwritten.</sub>
