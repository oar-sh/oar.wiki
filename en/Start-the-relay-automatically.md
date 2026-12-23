<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

[`oar start`](https://github.com/oar-sh/oar/wiki/The-oar-command#start) runs the relay in the background until you stop it or the machine
restarts. To have the relay come back by itself, install the autostart:
[`oar service install`](https://github.com/oar-sh/oar/wiki/The-oar-command#service) <kbd>Added in 0.9.9</kbd> sets it up on Linux and Windows.
<kbd>Added in 0.9.15</kbd> [`oar autostart`](https://github.com/oar-sh/oar/wiki/The-oar-command#autostart) picks either Windows mode, at
sign-in or at boot, and `oar setup` asks for it on Windows. After that you do
not need an open terminal, and on a headless host you do not need to log in.

The service runs the same relay as `oar start`: the same config, the same data
folder and the same log folder. Nothing about your conversations changes.
<kbd>Added in 0.9.14</kbd> On Windows that holds for both autostart modes too; before
0.9.14 they kept the data inside the installed package (see
[Data folder of the Windows entries](#windows-data)).

<a id="commands"></a>

## The commands

```bash
oar service install
oar service status
oar service remove
```

`oar service status` is the default when you give no word. The commands are for
global installs; in a git checkout they say so and do nothing, <kbd>Added in 0.9.20</kbd>
except on Linux (see [In a git checkout](#linux-checkout)). `oar` alone
opens a menu with an entry for the same thing (*Install or remove the
service*). [`oar setup --start`](https://github.com/oar-sh/oar/wiki/First-run#setup) and the macOS and Linux installer install the
Linux service for you where a systemd user session exists.

| Command | Linux | Windows |
|---|---|---|
| `oar service install` | Writes and enables the systemd user service, enables lingering, starts the relay | Switches on autostart at sign-in. It does not start the relay now: run `oar start` |
| `oar service remove` | Stops and disables the service and deletes its unit file. The relay is stopped | Switches the sign-in autostart off. A running relay keeps running |
| `oar service status` | Prints `Service: installed, running`, `installed, not running` or `not installed`, and <kbd>Added in 0.9.20</kbd> whose the unit is, its drop-ins, and whether lingering is off | Prints `Autostart: on, at boot (scheduled task)`, `on, at sign-in` or `off` |

`oar service install` needs a config: run [`oar setup`](https://github.com/oar-sh/oar/wiki/First-run#setup) first.

<kbd>Added in 0.9.15</kbd> `oar autostart` names the mode instead of a service:

```bash
oar autostart signin    # Windows: at sign-in
oar autostart boot      # Windows: at boot, before anyone signs in
oar autostart off
oar autostart status    # the default when you give no word
```

On Windows it is the command for [both modes](#windows), with the same rules
as the **Autostart (Windows)** control in **Settings**. On Linux it is
`oar service`: `signin` and `boot` both run `oar service install`, `off` runs
`oar service remove`, and `status` runs `oar service status`. On macOS it says
`Autostart is not supported on macOS yet. Start the relay with: oar start`.
In a git checkout it says it is for global installs. `signin` and `boot` need a
config; `off` and `status` do not.

<a id="linux"></a>

## Linux: the systemd user service

<kbd>Added in 0.9.8</kbd>

The service is called `oar`. `oar service install` writes its unit file to
`~/.config/systemd/user/oar.service`, enables it and starts it. It also runs
`loginctl enable-linger` for your user. Lingering keeps your user services up
while nobody is logged in, so the relay is back after a reboot and keeps
running after you log out. Nothing here needs `sudo`. If lingering cannot be
enabled, the command says so and gives the line to run yourself, because
without it the relay stops when you log out:

```bash
loginctl enable-linger "$USER"
```

The unit starts the relay with the Node.js that ran the command and starts it
again after a crash. <kbd>Added in 0.9.20</kbd> The relay's own supervisor relaunches the
first two crashes itself; after the third crash in 10 minutes systemd starts
it again after 2 seconds, then with longer waits up to 5 minutes, and never
gives up (systemd before 254: every 10 seconds). The unit has
`KillMode=mixed`, so no relay process of a dead supervisor is left holding the
port. Up to 0.9.19 the unit restarted the relay 5 seconds after a crash.
<kbd>Added in 0.9.14</kbd> It does not restart a relay that stopped with exit code 78
(`RestartPreventExitStatus=78`): the relay uses that code when it cannot run
on its data, for example when another relay holds its lock (see
[If it does not work](#troubleshooting)). A unit written by an earlier version
lacks the line until you run `oar service install` again. It carries the
`PATH` of the shell that ran `oar service install`, plus `~/.local/bin` and the
folder of that Node.js, because a systemd user service otherwise starts with a
bare `PATH`. The relay's sessions find the provider CLIs and `node` through
it, so run the command from a login shell of your own, not from inside an
agent session. After your `PATH` or your Node.js has changed, run
`oar service install` again and then <kbd>Added in 0.9.20</kbd> `oar restart --now`:
install rewrites the unit but does not restart a service that is already
running, and says `The new unit applies at the next restart: oar restart --now`.

If a relay that you started by hand is running, install stops it first so the
service can take the port. If that relay is busy and does not stop at once, the
service is installed and takes over at the next login, or when you run
`oar start` once the relay has stopped.

<a id="linux-control"></a>

### start, stop and restart

With the service installed, `oar start` goes through systemd. <kbd>Added in 0.9.20</kbd>
`oar stop` and `oar restart` ask the relay, as without the service, and wait
for running turns.

| Command | What it does |
|---|---|
| `oar start` | Enables and starts the service, and prints the relay URL |
| `oar stop` | The relay stops once its running turns are done. The service stays enabled, so it starts again the next time your user session starts: at boot with lingering, otherwise at login, or with `oar start`. `oar service remove` takes it out for good |
| `oar restart` | Once its running turns are done, the relay hands the restart to systemd, which starts the whole service afresh with the code on disk. Then it prints the relay URL |
| `oar stop --now`, `oar restart --now` | Go through `systemctl --user` at once: a running turn ends. A relay that does not answer is stopped or restarted this way too |
| `oar status` | Says whether the relay runs, and shows the service as `installed, running`, `installed` or `not installed` |

**🌄 Restart web relay**, the **Update** button and `oar update` restart the
service the same way. <kbd>Added in 0.9.20</kbd> Where `systemd-run` works, the relay
starts its session workers in scopes of their own
(`systemd-run --user --scope`), so a stop or restart of the service does not
end them, and their background tasks keep running. A worker on a tmux server,
or one started before 0.9.20, is still inside the service and may stop at its
first full restart, once.
Helpers the relay runs for a while, such as a provider CLI being installed or
a provider login, still end with a full restart.

> [!WARNING]
> **Before 0.9.20 the service stopped at once**
>
> Up to 0.9.19, `oar stop` and `oar restart` under the service went through
> systemd at once: a running turn ended, and the session workers and their
> background processes ended with the service. A restart from the web UI
> relaunched only the relay inside the service, which kept its old code. After
> the update to 0.9.20, see the [upgrade notes](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-20).
> [Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart) says what
> comes back after a restart.

<a id="linux-hand-made"></a>

### Units OAR did not write <kbd>Added in 0.9.20</kbd>

OAR changes only a unit it wrote for this install, as this version or 0.9.19
writes it. A unit edited or written by hand, or written for another install
such as the global install beside a git checkout, is *hand-made*.
`oar service install`, `oar service remove`, `oar setup --start` and
`oar autostart` leave it as it is and name it:

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

`--replace` replaces it, or with `remove` deletes it, after keeping a copy as
`oar.service.bak` beside it (`oar.service.bak-2` when that is taken).

Settings of your own, such as an environment variable or a memory limit, go
in a drop-in: a file `~/.config/systemd/user/oar.service.d/<name>.conf`. OAR
never writes or deletes those, they keep applying after `--replace`, and
`oar service status` lists them:

```text
[oar] Service: installed, running
[oar] Unit: /home/dev/.config/systemd/user/oar.service (written by OAR for this install)
[oar] Drop-in: /home/dev/.config/systemd/user/oar.service.d/memory.conf (your own settings, kept)
[oar] Lingering is off: the relay stops when you log out. Switch it on with: loginctl enable-linger "$USER"
```

<a id="linux-checkout"></a>

### In a git checkout <kbd>Added in 0.9.20</kbd>

```bash
node bin/oar.js service install
```

installs the service for the checkout. Its unit runs `node server/server.js`
in the checkout, on the checkout's `server/config.json`, data and logs, as
`npm start` does. Variables such as `COPILOT_WEB_RELAY_DATA_DIR` set in your
shell are not carried over; `install` names each one, and you put it in a
drop-in. `node bin/oar.js start`, `stop`, `restart` and `status` then go
through the service.

A hand-made unit counts as the checkout's service only when its `ExecStart`
runs `<checkout>/server/server.js`. One with `WorkingDirectory=<checkout>`
that runs `npm start` or a relative `server/server.js` is not:
`node bin/oar.js start` and `restart` refuse, and `status` says it is not for
this checkout. `node bin/oar.js service install --replace` puts OAR's unit in
its place.

<a id="linux-logs"></a>

### Status and logs

```bash
systemctl --user status oar
```

shows whether the service runs. The unit does not redirect the relay's output,
so systemd keeps it in the journal: `journalctl --user -u oar` reads it.

The unit also sets the relay's log folder to the `logs` folder of OAR's [state
folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs) (`~/.oar/logs` by default). The relay keeps a copy of its console there
in `relay-console.log`, and each session worker writes a `worker-<session>.log`.
[`oar doctor`](https://github.com/oar-sh/oar/wiki/The-oar-command#doctor) prints the state folder they sit under.

> [!NOTE]
> **server-err.log**
>
> When `oar start` fails it says `The relay did not come up — see …/server-err.log`.
> That file is written only when `oar start` starts the relay itself in the
> background, not by the service. With the service installed, read the journal
> or `relay-console.log` instead.

<a id="windows"></a>

## Windows

<kbd>Added in 0.9.2</kbd>

Windows has two autostart modes. Both run the same relay with the same config.

| | At sign-in | At system startup |
|---|---|---|
| What it is | A script in your Startup folder that opens a visible terminal window titled *OAR Web Relay* when you sign in | A scheduled task named `oar-relay` that runs the relay as you, headless, before anyone signs in. It starts 30 seconds after boot and, if the relay fails, is restarted up to 5 times, a minute apart |
| When the relay is reachable | After you sign in | About 60 seconds after boot, with no one signed in |
| Set with | `oar autostart signin`, `oar service install`, `oar setup`, or the **Autostart (Windows)** control | `oar autostart boot`, `oar setup`, or the **Autostart (Windows)** control |
| Rights | None beyond your own | One admin confirmation (UAC), to switch it on and to switch it off |
| What stays in the background | The terminal window | The task. No window, nothing to close |

The control is in [**⚙️ Settings → General**](https://github.com/oar-sh/oar/wiki/Settings#general), labeled **Autostart (Windows)**.
It shows only on a Windows relay and has three choices:

```text
Off
At sign-in — visible terminal after you log on
At system startup — headless, no logon needed
```

<kbd>Added in 0.9.15</kbd> In a terminal on Windows, [`oar setup`](https://github.com/oar-sh/oar/wiki/First-run#setup) asks for the mode
as its last question, with the mode in force as the default:

```text
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

Enter keeps the mode as it is. `oar setup --autostart signin|boot|off` sets it
without the question. If the boot task cannot be read, setup does not ask. When
the switch does not go through, setup still writes the config, says
`The config is written; the autostart step did not go through (see above).`
and exits 1.

Each switch takes out the other mode's entry, but only one that OAR generated
(see [Entries OAR did not make](#windows-hand-made)).

<a id="windows-signin"></a>

### At sign-in

Choose **At sign-in**, or run `oar autostart signin` or `oar service install`.
They all write the same entry, `oar-web-relay.cmd` in your Startup folder, so
the commands and the control agree. `oar autostart off`, `oar service remove`
or **Off** deletes it. None of them starts the relay right away: the relay
starts at your next sign-in, or now with `oar start`. Switching from boot mode
to sign-in needs the admin confirmation that removes the boot task.

<a id="windows-boot"></a>

### At system startup

Choose **At system startup**, or run `oar autostart boot`. Registering a boot
task needs administrator rights, and the relay runs without them, so Windows
asks for one admin confirmation; the elevated part is only the `schtasks`
call. The prompt appears on the PC's own desktop only. `oar autostart` prints
`Confirm the administrator prompt to register the boot task …` and waits. From
a browser on another device, **Settings** shows *Confirm the admin prompt on
the PC…*. Both wait up to two minutes; a prompt nobody answered by then counts
as failed. The task runs as your user without a stored password. Local files
and the tunnel work as usual; the task has no credentials for network shares.

Switching back to **Off** or **At sign-in** (`oar autostart off`,
`oar autostart signin`) needs the same confirmation to remove the task.
<kbd>Added in 0.9.15</kbd> The control switches the sign-in entry on only after that
prompt was confirmed and the task is gone.

<kbd>Added in 0.9.15</kbd> A declined prompt changes nothing: `Nothing changed: the
administrator prompt was declined.` The earlier mode stays as it was, and no
file is left behind. If the switch itself fails after the prompt, it puts back
the tasks it deleted from their copies (`<task>.task.xml.bak` in the OAR folder,
`%APPDATA%\oar`), keeps the copies and reports the failure. If the prompt was
confirmed but the task cannot be read back afterwards, OAR says so, names the
copies, and undoes nothing. In the web UI a failure shows the problem and a
command to run from an elevated PowerShell instead.

<kbd>Added in 0.9.15</kbd> Boot mode switches on and off with a space, an apostrophe or
non-ASCII characters in your profile path, for example `C:\Users\Jürgen`.
Earlier versions failed there, or took OAR's own task for a hand-made one.

The boot task starts a launcher script that OAR generates,
`oar-web-relay-launcher.cmd` in the OAR folder. <kbd>Added in 0.9.11</kbd> The launcher
adds Node.js's folder at the end of `PATH`. The relay starts its workers on its
own Node.js by full path, so they start even though the task's `PATH` has no
`node` ([The agent process](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#worker)).

When a generated launcher is missing or comes from an earlier version,
**Settings** names the difference instead of reporting a failure, and choosing
**At system startup** again (or `oar autostart boot`) regenerates it. When a
change of the setting fails, **Settings** shows the relay's reason. If a
sign-in entry exists beside the boot task, the setting warns that it can start
the relay twice; choose **At system startup** again to clean it up.

`oar service` only reports this mode. While the boot task is in place,
`oar service install` and `oar service remove` refuse and point you to
`oar autostart signin|off` or **Settings**; `oar service status` prints
`on, at boot (scheduled task)`.

<a id="windows-restart"></a>

### Starting again after an exit <kbd>Added in 0.9.43</kbd>

The launcher of either mode, at sign-in from the Startup folder or at system
startup from the `oar-relay` task, starts the relay again about 2 seconds
after it exits, unless the exit was a clean stop, a stop on purpose or a
missing Node. Each time it adds a line to its log, `oar-web-relay.log` at
sign-in and `oar-web-relay-launcher.log` at system startup:

```text
relay exited with code N; starting it again
```

A relay that keeps ending uncleanly within 10 minutes waits longer before each
new start: 10 s, 30 s, 1 min, 2 min, then 5 min each time. The launcher never
gives up, and a clean end resets the count.

- **Nothing to install.** Autostart is turned on as before. At its first start
  0.9.43 brings the launchers an earlier OAR wrote up to date; a hand-edited
  one is left alone (see [Entries OAR did not make](#windows-hand-made)). The
  loop runs from the next sign-in or system start.
- **A stop stays a stop.** `oar stop` and `oar restart --now` end the
  launcher's loop first. `oar start` has no such loop.
- **Before you go back to 0.9.42,** turn autostart off. See
  [Going back to 0.9.42](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-42).

<kbd>Added in 0.9.43</kbd> A relay started right after another stopped no longer refuses
with "Relay already running": at its start it waits up to 5 seconds for the
old relay's lock to be let go, and the first open of the database tries again
for up to 5 seconds while the old relay still holds its files. A relay still
running after that is refused as before. Other systems do not wait.

<a id="windows-status"></a>

### Status <kbd>Added in 0.9.15</kbd>

`oar autostart status` prints the mode, then each entry there is, and whether
OAR generated it:

```text
[oar] Autostart: at boot, before anyone signs in (scheduled task)
[oar]   scheduled task \oar-relay (generated by OAR)
[oar]   C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (generated by OAR)
```

The mode is `at sign-in (Startup folder)`, `at boot, before anyone signs in
(scheduled task)`, `off`, or `unknown, the boot task could not be read
(<reason>)`. A hand-made entry reads `<path> (hand-made)`, and one left by
another OAR install `<path> (hand-made: it starts the OAR install in <folder>)`.
When there is one, a last line says how to replace it.

<a id="windows-hand-made"></a>

### Entries OAR did not make <kbd>Added in 0.9.15</kbd>

OAR changes only autostart entries that are exactly as an OAR version
generated them for this install, in the web UI as in `oar autostart`. Any
other entry is *hand-made* and is never deleted or written over:

- a Startup entry you edited, or one of another OAR install or config;
- the boot task when it differs from the one OAR registers in the account, the
  run level, its one action, its one boot trigger or its settings;
- a launcher you edited;
- a task named `oar-relay` that someone else made, and the pre-rebrand boot
  task.

While a hand-made entry would stay beside the new mode, or be replaced by it,
a switch changes nothing and names the entry:

```text
[oar] Nothing changed: OAR does not delete or overwrite an autostart entry it did not make. Remove it yourself, or replace it keeping a copy: oar autostart boot --replace.
[oar] Left as it is: C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (hand-made).
```

The web UI shows the same message. A hand-made entry of the mode you pick
serves that mode and stays (`Left as it is: …`). To replace hand-made entries
with OAR's own, run the switch with `--replace`:

```bash
oar autostart boot --replace
```

It keeps a copy of each entry first, as `<name>.bak` in the OAR folder
(`%APPDATA%\oar`): the launcher's beside it, a task's exported XML as
`<task>.task.xml.bak`, which `schtasks /create /xml` takes back, and a Startup
entry's there too, because Windows would open a copy left in the Startup
folder at sign-in. An earlier copy is never written over: the next one is
`.bak-2`. Nothing but `--replace` replaces a hand-made entry.

A boot task OAR cannot read, for example one that stores another account's
password and answers *Access is denied*, is never taken as missing. Status
says `unknown, the boot task could not be read (<reason>)`, and every switch,
`--replace` included, stops with `Nothing changed: the boot task could not be
read (<reason>).`

<a id="windows-wait"></a>

### Waiting for TEMP and the data drive <kbd>Added in 0.9.14</kbd>

Both modes wait before they start the relay: up to 5 minutes in all for the
`%TEMP%` folder and for the drive of the data folder, for example a RAM disk or
a drive that a startup script mounts later. Before 0.9.14 the system-startup
launcher waited 2 minutes for `%TEMP%` only, and the sign-in entry not at all.
A data folder on a network share is not waited for. A `TEMP` or `TMP` set with
quotes (`"D:\My Temp"`), or one naming a folder that does not exist, is fixed
for the relay: the quotes come off, or it uses your own temp folder.

When the wait runs out, one line names what is still missing and the relay
starts anyway:

```text
[<date> <time>] Still missing after 300 s: data drive "R:\"; starting the relay anyway.
```

The line goes to `oar-web-relay-launcher.log` beside the system-startup
launcher, or to `oar-web-relay.log` in the OAR folder (`%APPDATA%\oar`) for
the sign-in entry. A relay whose data folder still cannot be created then stops
with one line naming the folder, and exit code 78, instead of an error trace.

<a id="windows-data"></a>

### Data folder of the Windows entries <kbd>Added in 0.9.14</kbd>

Both entries start the relay on the config, data folder and log folder that
`oar start` uses: `%APPDATA%\oar\config.json`, `%APPDATA%\oar\data` and
`%APPDATA%\oar\logs` on a global install. Before 0.9.14 they set only the
config file, so a relay they started kept its database, uploads and logs in
`server\data`, `server\uploads` and `server\logs` inside the installed package:
other conversations than with `oar start`, and gone with the next update.
Update from those versions as the
[upgrade note](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14) says.

The relay brings an entry or a launcher that OAR generated (0.9.0 on, also
the pre-rebrand `copilot-remote-web-relay.cmd`) up to date by itself at its
first start after the update, without an admin confirmation. An entry you
edited, one that points at another config file, and one of a relay started on
data folders of its own are left alone. <kbd>Added in 0.9.15</kbd> They count as
hand-made: `oar autostart <mode> --replace` replaces them, keeping a copy (see
[Entries OAR did not make](#windows-hand-made)). Rewriting a launcher while the relay it started
still runs is safe. The launchers switch the console to UTF-8, so a user folder
with non-ASCII characters in its name keeps its paths intact.

<a id="macos"></a>

## macOS

The service is not available on macOS yet. `oar service` says so and names
`oar start`. After a reboot, run `oar start` to start the relay again. The
installer starts it in the background.

<a id="wsl"></a>

## WSL

The Linux service needs a systemd user session. A WSL distro has one only when
systemd is switched on. If it is not, `oar service install` stops with a hint:
set `systemd=true` under `[boot]` in `/etc/wsl.conf`, then restart the distro
from Windows with `wsl --terminate <distro>`. Until then use `oar start`. The
same holds for a container or any Linux without a systemd user session.

<a id="updates"></a>

## Updates

[`oar update`](https://github.com/oar-sh/oar/wiki/Updating-OAR#cli) asks the running relay to restart itself, and it does so once its
queue is idle. That also holds with the Linux service, so it does not cut
turns off; <kbd>Added in 0.9.20</kbd> there the relay then hands the restart to systemd,
so the whole service runs the new code. See
[Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart). The
service and the autostart entries start the installed package, so they run the
new version after that restart. Updating the package never touches the config
or the data. <kbd>Added in 0.9.14</kbd> The one exception is the update *to* 0.9.14 from a
Windows autostart relay, whose data was inside the package: see the
[upgrade note](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14).

<a id="by-platform"></a>

## By platform

| | Linux | Windows | macOS | WSL |
|---|---|---|---|---|
| Install | `oar service install` or `oar autostart` | `oar autostart signin\|boot`, `oar setup`, **Settings** (either mode); `oar service install` (sign-in) | not available yet | `oar service install` with systemd on |
| What runs | systemd user service `oar` | Startup script, or scheduled task `oar-relay` | nothing | the Linux service |
| Runs without login | yes, with lingering | only *At system startup* | no | lingering is enabled as on Linux |
| Rights | your own | none for sign-in; one admin confirmation for boot | n/a | your own |
| `oar stop` and `oar restart` | wait for running turns; `--now` does not | wait for running turns | wait for running turns | as on Linux |
| After a reboot without the service | `oar start` | `oar start` | `oar start` | `oar start` |

<a id="troubleshooting"></a>

## If it does not work

| What you see | What to do |
|---|---|
| `No systemd user session here, so there is no service to install.` | Container, or WSL without systemd. Switch systemd on (see [WSL](#wsl)), or run `oar start` |
| `The service is not supported on macOS yet.` | Use `oar start` |
| `systemctl --user enable --now oar failed` | Read `systemctl --user status oar` and `journalctl --user -u oar` |
| The service runs but sessions say a tool or `node` is not found | The unit has the `PATH` from when you installed it. Fix your `PATH`, then run `oar service install` again |
| `Could not enable lingering`, or `Lingering is off` in `oar service status` | Run `loginctl enable-linger "$USER"`. Until then the relay stops when you log out |
| `Left as it is: …/oar.service (hand-made)` | <kbd>Added in 0.9.20</kbd> The unit is not the one OAR writes for this install. Leave it, or replace it with `oar service install --replace`, which keeps a copy. See [Units OAR did not write](#linux-hand-made) |
| A relay that keeps crashing is started again and again | <kbd>Added in 0.9.20</kbd> The unit never gives up, with waits of up to 5 minutes. `systemctl --user status oar` shows the state, `journalctl --user -u oar` why |
| `Port 3333 is in use by another program` | Another program, or a relay with another token, holds the port. Stop it, or choose another with `oar setup --port <port>`, then `oar restart` |
| The relay is gone after a reboot on a Linux server | Lingering is off. Run `oar service status`, then `loginctl enable-linger "$USER"` |
| `The relay starts at boot through a scheduled task` (Windows) | `oar service` does not change boot mode. Use `oar autostart signin` or `oar autostart off`, or **⚙️ Settings → General → Autostart (Windows)** |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | A hand-made entry stands in the way; the lines below name it. Remove it yourself, or run the same switch with `--replace`. See [Entries OAR did not make](#windows-hand-made) |
| `Nothing changed: the administrator prompt was declined.` (Windows) | Run the command again and confirm the prompt on the PC's own desktop |
| `Nothing changed: the boot task could not be read (…)` (Windows) | Often *Access is denied*: the task stores another account's password. Look at it in Task Scheduler as an administrator, and delete or change it yourself |
| `no answer at the administrator prompt within 2 minutes` (Windows) | Nobody confirmed the prompt in time. A prompt confirmed later may still run the switch: check with `oar autostart status` |
| `Still missing after 300 s: …` in `oar-web-relay-launcher.log` or `oar-web-relay.log` (Windows) | The drive or `%TEMP%` folder it names was not there within 5 minutes of the start. Check the script or program that mounts it. See [Waiting for TEMP and the data drive](#windows-wait) |
| The relay exits with code 78 and the service does not restart it | It could not run on its data: another relay holds the lock, two databases both hold newer work, or the data folder cannot be created. The line before the exit says which and what to do; see [Troubleshooting](https://github.com/oar-sh/oar/wiki/Troubleshooting#starting) |
| After the update, the conversations a Windows autostart relay showed are gone | Before 0.9.14 that relay kept them inside the package. See the [upgrade note](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14) |

More startup problems are covered in
[First run](https://github.com/oar-sh/oar/wiki/First-run#troubleshooting). To install OAR
in the first place, see [Install](https://github.com/oar-sh/oar/wiki/Install).

---

<sub>This page mirrors <a href="https://oar.sh/docs/getting-started/autostart/">oar.sh/docs/getting-started/autostart/</a>. Changes made here are overwritten.</sub>
