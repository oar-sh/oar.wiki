<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR is a relay you run on your own machine. Installing it puts the `oar`
command on that machine. On macOS and Linux one line does the whole job: it
finds or fetches Node.js, installs OAR, writes the config and starts the
relay. On Windows the installer needs Node.js to be there already, and you can
always install with npm or from a git checkout.

<a id="requirements"></a>

## Requirements

| Requirement | Needed for | Notes |
|---|---|---|
| macOS, Linux, Windows, or WSL | the relay host | The macOS and Linux installer can fetch Node.js for x64 and arm64 CPUs. WSL uses the Linux installer. <kbd>Added in 0.9.23</kbd> On Linux, glibc 2.34 or newer, for example Debian 12, Ubuntu 22.04 or RHEL 9; see [Linux needs glibc 2.34](#glibc) |
| Node.js 22.13 or newer | always | The macOS and Linux installer downloads its own copy when yours is missing or too old. The Windows installer only checks |
| tmux (optional) | Linux and macOS | Session workers run in detached tmux sessions. Without tmux they run as plain background processes. Windows never uses tmux |
| `cloudflared` (optional) | the built-in [Cloudflare tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel) | OAR ships none; install it yourself |
| A provider's CLI or key (optional) | chats with that provider | Each provider has its own sign-in; see the [provider pages](https://github.com/oar-sh/oar/wiki/Providers) |
| The npm registry, once per agent SDK version | Claude, Claude API, DeepSeek and Cursor chats | <kbd>Added in 0.9.24</kbd> The relay downloads the agent SDK such a chat needs when you set the provider up or first use it: about 360–370 MB for Claude, 40–50 MB for Cursor. See [Agent SDKs](#agent-sdks) |
| Python 3, make and a C++ compiler | only on Android under Termux, 32-bit ARM and FreeBSD | <kbd>Added in 0.9.23</kbd> [`oar build-native`](#build-native) builds the SQLite binding with them there. On Termux: `pkg install python clang make` |

Nothing else is required to install. You add providers after OAR runs.

<a id="unix"></a>

## macOS and Linux

```bash
curl -fsSL oar.sh/install | sh
```

You can read the script first at [oar.sh/install](https://oar.sh/install).
It needs `curl` or `wget`, and `tar` when it has to fetch Node.js. It refuses
to run as root: OAR installs per user, and nothing needs root.

<a id="unix-steps"></a>

### What it does

1. It looks at what the machine has and prints a plan: which Node.js it uses,
   where it installs OAR, what it writes to your shell profile, and how the
   relay will be started.
2. It asks `Continue? [Y/n]`. Enter or `y` goes on; any other answer changes
   nothing.
3. It installs the package `@oar-sh/oar` (the latest release unless you pin a
   version or channel).
4. It runs `oar setup --defaults --start`: it writes the config (access for
   this machine only, the first free port from 3333 on, or the port you set
   with `OAR_PORT`), makes a relay token and starts the relay. It prints the
   relay URL and a QR code. <kbd>Added in 0.9.27</kbd> A new token is shown once, in that
   address and on a line of its own: keep it in your password manager, since
   no file holds it afterwards.
5. It prints the version, tells you the relay is running and lists the
   commands `oar`, `oar setup` and `oar doctor`.

<kbd>Added in 0.9.23</kbd> Between steps 3 and 4 it runs [`oar build-native`](#build-native),
which has nothing to do where a prebuilt SQLite binding ships. If the build
fails, the installer stops there and says how to build the binding. A pinned
release before 0.9.23 has no such command, and the installer skips the step.

On Linux with a systemd user session, the relay is started as a [systemd user
service](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux), so it is back after a reboot. Elsewhere (macOS, containers, WSL
without systemd) it is started in the background, and `oar start` starts it
again after a reboot.

<a id="unix-where"></a>

### Where it installs

Which of three cases applies depends on the Node.js the machine has.

| The machine has | What the installer does |
|---|---|
| Node.js 22.13 or newer, and a global npm folder you can write (nvm, fnm, Homebrew, a user prefix) | Runs `npm install -g`, as you would by hand |
| Node.js 22.13 or newer, but a global npm folder that needs root (a distribution or NodeSource package) | Installs the package into `~/.oar/npm` with your Node.js and puts an `oar` command into `~/.local/bin`. Your npm setup is not changed |
| No Node.js, one older than 22.13, a Node.js without npm, or `OAR_NODE=private` | Downloads the current Node.js 24 from nodejs.org into `~/.oar/runtime/node` (checksum verified, about 30 MB), installs the package into `~/.oar/npm` with it and puts an `oar` command into `~/.local/bin` |

Only OAR uses its own Node.js. The `oar` command in `~/.local/bin` puts that
Node.js last on `PATH`, so a Node.js of your own still comes first in the
relay's sessions.

In the last two cases, when `~/.local/bin` is not on your `PATH`, the installer
lists the change in its plan and then appends a comment line
(`# added by the OAR installer`) and an `export PATH` line to your shell's
startup file: `~/.zshrc` for zsh, `~/.bash_profile` for bash on macOS,
`~/.bashrc` for bash on Linux, `~/.profile` otherwise. New terminals find
`oar`; in the current one, run the `export PATH=...` line the installer prints.

<a id="unix-options"></a>

### Options

Flags go after `sh -s --`. Variables go before `sh`.

| Option | Effect |
|---|---|
| `--yes`, `-y` | Skips the question. Use it in scripts and CI |
| `OAR_YES=1` | The same as `--yes` |
| `OAR_VERSION=x.y.z` | Installs that version instead of the latest |
| `OAR_CHANNEL=beta` | Installs from the beta channel instead of the stable one. Any other value means stable. `OAR_VERSION` wins over it |
| `OAR_PORT=n` | Sets the relay port in the config |
| `OAR_NODE=private` | Uses OAR's own Node.js in `~/.oar/runtime/node` even when yours would do |
| `OAR_DRY_RUN=1` | Prints the plan and installs nothing |

Any other flag stops the installer with `unknown option`.

```bash
curl -fsSL oar.sh/install | sh -s -- --yes
curl -fsSL oar.sh/install | OAR_VERSION=0.9.19 OAR_PORT=3400 sh
curl -fsSL oar.sh/install | OAR_DRY_RUN=1 sh
```

<a id="unix-again"></a>

### Running it again

The installer can run again at any time. It installs the package again (the
latest release unless you pin one), so it also serves as an update. It keeps
an existing config, reuses OAR's own Node.js if it is still new enough,
rewrites the `oar` launcher, and adds the `PATH` lines to your profile only
once.

<a id="unix-no-tty"></a>

### Running it without a terminal

Piped from `curl`, the script asks its question on the terminal. Without
one, for example in a CI job, it stops with `no terminal to ask on` and
changes nothing. Pass `--yes` in that case.

<a id="unix-limits"></a>

### Where it stops

- It has no Node.js build for musl systems such as Alpine, nor for CPUs other
  than x64 and arm64. Install Node.js 22.13 or newer yourself, then run the
  installer again.
- If nodejs.org cannot be reached, a download or checksum fails, or the
  downloaded Node.js does not run, it stops and installs nothing.
- Releases before 0.9.8 install the same way, but their `oar setup` cannot
  start the relay. The installer then only writes the config and does not
  start the relay.

<a id="windows"></a>

## Windows

```powershell
irm oar.sh/install.ps1 | iex
```

This needs PowerShell 5 or newer and Node.js 22.13 or newer already installed.
Unlike the macOS and Linux installer it does not fetch Node.js, does not ask
to confirm and does not start the relay. It does this:

1. Checks that `node` and `npm` exist and that Node.js is new enough.
2. Prints the plan.
3. Runs `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   <kbd>Added in 0.9.24</kbd> The current release needs no `--allow-scripts`: the list is
   there for a pinned older release, and its names change nothing on a newer
   one. <kbd>Added in 0.9.23</kbd> Then it
   runs [`oar build-native`](#build-native), which has nothing to do on
   Windows on x64 and arm64, and stops if it fails.
4. Runs `oar setup`. In a terminal it asks whether to make a new relay token,
   the access (this machine only, or LAN), the port and, <kbd>Added in 0.9.15</kbd> how the
   relay starts: at sign-in, at boot before anyone signs in (one administrator
   prompt), or not at all. It then writes the config and prints the relay URL.

Run `oar start` afterwards to start the relay; the autostart you picked starts
it at the next sign-in or boot. [`oar autostart`](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows)
changes the mode later. What comes next is on
[First run](https://github.com/oar-sh/oar/wiki/First-run).

| Option | Effect |
|---|---|
| `$env:OAR_VERSION = '0.9.19'` | Installs that version instead of the latest |
| `$env:OAR_CHANNEL = 'beta'` | Installs from the beta channel instead of the stable one |
| `$env:OAR_DRY_RUN = '1'` | Prints the plan and installs nothing |

Set the variable in the same PowerShell window before the command. The
Windows installer has no `OAR_PORT`; `oar setup` asks for the port, or you
run `oar setup --port <port>`.

> [!NOTE]
> **PowerShell blocks scripts**
>
> The installer calls the `.cmd` shims of `npm` and `oar`, because Windows
> PowerShell's default execution policy refuses the `.ps1` ones. If your policy
> is `Restricted` or `AllSigned`, it tells you so at the end. Type `oar.cmd`
> instead of `oar`, or allow local scripts once:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

If the install works but `oar` is not found, open a new terminal, then run
`oar.cmd setup`.

<a id="npm"></a>

## npm

```bash
npm install -g @oar-sh/oar
oar setup
```

<kbd>Added in 0.9.24</kbd> The package takes about 50 MB on Linux x64, and none of its
dependencies has an install script, so npm 12 needs no `--allow-scripts`. The
Claude and Cursor agent SDKs are not in it: the relay downloads the one a
provider needs on first use; see [Agent SDKs](#agent-sdks).

<kbd>Added in 0.9.34</kbd> The package carries an `npm-shrinkwrap.json`. With npm 11,
`npm install -g @oar-sh/oar` (also through the oar.sh installers and
`oar update`) installs exactly the versions the release was tested with,
dependencies of dependencies included. npm 12 ignores that file; there OAR's
own dependencies stay at their exact versions, and theirs come at the newest
versions their ranges allow, as before.

An older release needs npm 12 to allow its install scripts. 0.9.23 needs
`--allow-scripts=koffi`, and 0.9.22 or older the longer list
`--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`; see
[Going back to 0.9.23](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-23). npm 10 and 11 accept
the flag and need none.

> [!WARNING]
> **Releases before 0.9.24: never with --ignore-scripts**
>
> `--ignore-scripts` skips every install script. In 0.9.23 that is koffi's, and
> up to 0.9.22 also the native SQLite module's, so the relay cannot start, and
> the copy of an earlier version's data.

<a id="build-native"></a>

### Termux, 32-bit ARM, FreeBSD <kbd>Added in 0.9.23</kbd>

better-sqlite3, OAR's SQLite module, ships its binding for Linux, macOS and
Windows on x64 and arm64. Anywhere else, on Android under Termux, on 32-bit
ARM and on FreeBSD, `oar build-native` compiles it once in the installed
package. It needs Python 3, make and a C++ compiler. In Termux:

```sh
pkg install nodejs python clang make
npm install -g @oar-sh/oar
oar build-native
oar setup
```

The build takes a few minutes. A relay started without the
binding says which command to run and exits. Later updates with the
**Update** button or `oar update` build the binding themselves before the
relay restarts; see [Updating from the web UI](https://github.com/oar-sh/oar/wiki/Updating-OAR#web).
<kbd>Added in 0.9.33</kbd> `oar build-native` uses the node-gyp that comes with npm, or
one installed with `npm install -g --ignore-scripts node-gyp`; it downloads
none itself. An update checks for these tools before it installs anything,
and refuses with what to install when one is missing.

<kbd>Added in 0.9.24</kbd> Neither agent SDK has a build for Android under Termux, 32-bit
ARM or FreeBSD. There, Claude, Claude API, DeepSeek and Cursor chats say the
SDK is not available on this platform; Copilot and OpenAI chats work. On
Android, OAR in a Debian that runs inside Termux counts as Linux arm64, where
both SDKs install. See [Agent SDKs](#agent-sdks-platforms).

<a id="glibc"></a>

### Linux needs glibc 2.34 <kbd>Added in 0.9.23</kbd>

The binding better-sqlite3 ships for Linux on x64 and arm64 needs glibc 2.34
or newer, for example Debian 12, Ubuntu 22.04 or RHEL 9. On an older system the
relay stops at its first start and says to update the operating system. A
binding built with `oar build-native` would not be used there. Stay on 0.9.22
until the system is updated.

`oar setup` creates the config and prints the relay URL, but it does not start
the relay unless you pass `--start`. Use `oar start` afterwards. The global
folder of npm must be writable and its `bin` folder must be on your `PATH`;
`npm prefix -g` shows where it is. If it needs root, do not use `sudo`: run
the installer on macOS or Linux instead. To update later, run [`oar update`](https://github.com/oar-sh/oar/wiki/Updating-OAR#cli).

<a id="checkout"></a>

## From a git checkout

```bash
git clone https://github.com/oar-sh/oar
cd oar
npm install
node bin/oar.js setup   # writes server/config.json and makes a relay token, shown once
npm start               # the same as: node server/server.js
```

A checkout differs from a global install in these ways:

- **State lives inside the repository:** `server/config.json`, `server/data/`,
  `server/uploads/`, `server/logs/` and <kbd>Added in 0.9.20</kbd> `server/backups/`. A global install keeps its state in
  `~/.oar` (see [Where OAR keeps its files](#files) and [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#state-folder)).
- **It never updates itself.** Update with `git pull`, `npm install`, then
  restart the relay with [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart) in a conversation's `︙` menu.
  `oar update` is for global installs.
- **`oar start`, `oar stop` and `oar restart` are for global installs only.**
  In a checkout, `npm start` runs the relay in the foreground. <kbd>Added in 0.9.23</kbd>
  A relay started in a terminal prints its log lines, each with its time, as
  under a service. <kbd>Added in 0.9.20</kbd>
  On Linux, `node bin/oar.js service install` runs the checkout as a systemd
  user service instead, and `node bin/oar.js start`, `stop`, `restart` and
  `status` then go through it. See [In a git
  checkout](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux-checkout).
- <kbd>Added in 0.9.42</kbd> **It downloads the agent SDKs like a global install**, into
  the same folder: `npm install` does not install them. See [In a git
  checkout](#agent-sdks-checkout).

`node server/server.js --port <port>` overrides the config's port for one run
without saving it. <kbd>Added in 0.9.27</kbd> `server/config.json` holds no token: the
relay keeps the token's hash in its data folder, and `node bin/oar.js setup`
makes one and shows it once. A `--token <token>` is read on the very first
start only, when no token is stored yet, and is ignored with a warning after
that, since other processes on the host can read a command line.

<a id="agent-sdks"></a>

## Agent SDKs <kbd>Added in 0.9.24</kbd>

Claude, Claude API and DeepSeek chats run on the Claude Agent SDK, Cursor
chats on the Cursor SDK. Neither comes in the package: the relay downloads the
SDK a provider needs from the npm registry, at the exact version this release
of OAR pins. A provider you never use costs no download and no disk space.
Copilot and OpenAI chats need nothing downloaded: they run on the runtime that
comes with the Copilot CLI. Claude Cloud and Grok need no SDK either.

<a id="agent-sdks-when"></a>

### When the relay downloads one

Always in the background:

- when you set its provider up: a Claude login, or Claude, Claude API,
  DeepSeek or Cursor switched on or given a key in
  [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings#providers);
- at the first chat of a provider whose SDK is missing. The chat opens at
  once and shows the note below; your message waits in the queue and is
  delivered when the install ends;
- when the relay starts, for each provider in use: switched on, logged in, or
  with a conversation that is not archived. After an update these are the new
  release's versions, so the first Claude or Cursor chat after an update may
  wait for this download. The relay is up meanwhile; the start never waits
  for it.

```text
⏳ Installing the Claude Agent SDK on the relay host, once for this version. Your message is delivered when it is ready.
```

If the install fails, the chat shows the cause, and the message stays queued
until the SDK is installed, by a **Retry** in Settings or by the automatic
retry. See [Troubleshooting](https://github.com/oar-sh/oar/wiki/Troubleshooting#agent-sdks).

<a id="agent-sdks-row"></a>

### Watching and retrying

The **Claude**, **Claude API**, **DeepSeek** and **Cursor** tabs in
**Settings → Providers** each have a row for their SDK, **Claude Agent SDK**
or **Cursor SDK**: its state, the pinned and the installed version, an
**Install log**, and **Install**, **Cancel**, **Retry** or **Reinstall**,
whichever the state needs. The [settings reference](https://github.com/oar-sh/oar/wiki/Settings#agent-sdk-rows)
lists the states.

An install's progress, npm's output and the bytes it downloads, is checked
every 15 seconds; 5 minutes without any counts as a network failure. An
install takes at most 2 hours, which is enough for the Claude SDK on a link
down to about 0.4 Mbit/s. A download that fails for want of a connection, or
stalls like that, is tried again after 1, 5 and 15 minutes. Any other failure
waits for **Retry** or the next relay start.

On a headless host, [`oar sdk`](https://github.com/oar-sh/oar/wiki/The-oar-command#sdk) and
`oar doctor` show the SDK folder and each SDK's pinned version, installed
version and state, and `oar sdk install claude` installs one without the
relay.

<a id="agent-sdks-network"></a>

### Network

These providers do not work offline: OAR needs the npm registry once per SDK
version. The download runs the npm beside the relay's Node.js with your npm
config, so a registry mirror, a proxy, `cafile`, npm's cache and its
`offline` and `prefer-offline` settings apply. Other npm settings that only a
parent process put into the relay's environment are left out.

<a id="agent-sdks-space"></a>

### Disk space

The SDKs live in `sdks/` in the state folder, `~/.oar/sdks` or
`%APPDATA%\oar\sdks` on Windows; `OAR_SDK_DIR` moves that folder. On Windows
it must be a local folder, not a network path, and at most 120 characters
long.

| SDK | Size |
|---|---|
| Claude Agent SDK | about 360–370 MB on Windows and Linux x64, about 345–350 MB on macOS arm64, most of it the Claude Code binary |
| Cursor SDK | 40–50 MB |
| Windows helper, koffi | about 3 MB, Windows only |

The relay keeps the pinned version, the one before it and any folder a
running session still uses; older ones are deleted at the next start or
install. After an update an SDK can therefore take twice its size for a
while. `oar uninstall --purge` deletes the folder with the state folder, but
a folder that `OAR_SDK_DIR` puts elsewhere stays. The layout is on
[Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#sdks).

Each SDK is installed with `npm ci` from a lockfile that comes with OAR, at
exact versions and with npm's scripts disabled, into a new folder that is
moved into place once it is complete. <kbd>Added in 0.9.27</kbd> The package ships each
pin as `server/agent-sdks/<sdk>/pin.json` and `pin-lock.json`, not as
`package.json` and `package-lock.json`, which dependency scanners read as
OAR's own dependencies; the relay writes them into the new folder under the
names `npm ci` needs. Installed SDKs are not downloaded again. A folder counts as installed only when
the marker file written last lists its files with their sizes and they match;
a half-finished or damaged one is installed again.

<a id="agent-sdks-koffi"></a>

### The Windows helper

On Windows the relay's check that only one relay runs per data folder reads
process start times through koffi, which is downloaded the same way, at every
start while it is missing. Its row is **Settings → General → This computer →
Windows helper (koffi)**. Its native binary comes prebuilt in
`@koromix/koffi-win32-x64` or `@koromix/koffi-win32-arm64`, so it needs no
install script. Until koffi is there, the check uses a simpler test; see
[One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock).

<a id="agent-sdks-platforms"></a>

### Platforms

An SDK is there only where its vendor publishes a build. Without one, the
provider's row says *Not available on this platform* and nothing is retried.
*Has a build* means that the vendor publishes one and npm picks it for that
platform, but the download on demand has not been tried there yet.

| Platform | Claude Agent SDK | Cursor SDK |
|---|---|---|
| Windows x64 | tested with a turn | has a build |
| Linux x64, glibc | tested: installs, and its Claude Code binary runs | has a build |
| Linux arm64, glibc | tested: installs and loads, and a turn ran on the host's Claude Code CLI | tested: installs and loads |
| macOS arm64 and x64 | has a build | has a build |
| Linux with musl, such as Alpine | has a build | no musl build: npm installs the glibc one, untested |
| Windows arm64 | has a build | not available |
| Android under Termux, 32-bit ARM, FreeBSD | not available | not available |

On Android, run OAR in a Debian inside Termux, which counts as Linux arm64.

<a id="agent-sdks-checkout"></a>

### In a git checkout

<kbd>Added in 0.9.42</kbd> A checkout's relay downloads and uses the SDKs as a global
install does: `npm install` in the checkout does not install them. They go
into `~/.oar/sdks`, `%APPDATA%\oar\sdks` on Windows, as for a global
install, not into the checkout's `server/`, unless `OAR_SDK_DIR` names another
folder. The first chat for a provider downloads its SDK, or run
`node bin/oar.js sdk install claude` (or `cursor`) beforehand. The checkout's
unit tests use a folder of their own, `.oar-test-sdks` at its root, filled
with `npm run test:sdks`.

Before 0.9.42 a checkout got both SDKs, and koffi, as devDependencies with
`npm install` and ran them from its `node_modules`, unless
`OAR_AGENT_SDK_SOURCE=store` was set or they were missing, after
`npm install --omit=dev` for example.

<a id="platform"></a>

## By platform

| | macOS | Linux | Windows | WSL |
|---|---|---|---|---|
| Installer | `curl -fsSL oar.sh/install \| sh` | the same | `irm oar.sh/install.ps1 \| iex` | the Linux one, inside the distro |
| Fetches Node.js | yes | yes | no, install it first | yes |
| Starts the relay | in the background | as a systemd user service if there is a user session, else in the background | no, run `oar start` | as the systemd service if systemd is on, else in the background |
| Start at login | not yet | `oar service install` | `oar autostart signin` or `boot` | with systemd only |
| State folder | `~/.oar` | `~/.oar` | `%APPDATA%\oar` | `~/.oar` inside the distro |
| tmux for session workers | optional | optional | not used | optional |

After a reboot, `oar start` starts a relay that runs in the background.

<a id="wsl"></a>

### WSL

Run the Linux installer inside the distro, not in Windows. In WSL's default
networking a port can be free inside the distro while a Windows program
listens on it, and `localhost:<port>` in a Windows browser then reaches that
program. A new config therefore takes the first port that is free on both
sides, and `oar setup` refuses a port Windows holds. `oar status`, `oar start`
and `oar doctor` warn when Windows holds the relay's port. To fix it, choose
another port:

```bash
oar setup --port 3400
```

A LAN address inside WSL is internal to WSL. For phone access use a tunnel or
WSL's mirrored networking.

<a id="remove"></a>

## Removing OAR

<kbd>Added in 0.9.15</kbd> `oar uninstall` takes OAR off the machine and keeps your data:

```bash
oar uninstall
```

It stops the relay (waiting for running turns), removes the autostart entries
OAR generated (the systemd unit, or the Windows sign-in entry and boot task,
with one administrator prompt for the boot task) and the Copilot CLI extension
wrapper that `oar copilot` of an earlier version wrote, and has npm remove the package once the command has ended.
Entries you made or edited by hand stay and are named. Your config, database,
uploads and logs stay in the state folder, and the command prints where; a
later install picks them up again. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/The-oar-command#uninstall)
has the details and every message.

To delete the data as well:

```bash
oar uninstall --purge
```

It deletes the state folder after you type `delete`, <kbd>Added in 0.9.20</kbd> the
database backups in its `backups/` folder included, and asks separately
before it deletes a data folder outside it, one in a git checkout, or
`rescued-package-data`. It refuses a drive root, your home folder, a system
folder and any folder without OAR's config or database in it. This deletes
your conversations.

`oar uninstall` does not undo what the macOS and Linux installer added outside
the package:

- the `oar` script in `~/.local/bin`, when the installer put it there (its
  second and third case);
- the two lines it added to your shell's startup file, if any (the comment
  `# added by the OAR installer` and the `export PATH` line below it);
- `~/.oar/runtime`, OAR's own Node.js, if it is there. It sits in the state
  folder, so it stays without `--purge`.

Before 0.9.15, or when `oar` no longer runs, take the parts out by hand: stop
the relay with `oar stop` and run [`oar service remove`](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#commands)
where a service or Windows autostart is set up; remove the package with
`npm uninstall -g @oar-sh/oar`, or after the installer's other two cases
delete `~/.oar/npm`; then the parts above, and `~/.oar` or `%APPDATA%\oar`
only if you want your data gone.

<a id="files"></a>

## Where OAR keeps its files

A global install keeps its state in `~/.oar` (`%APPDATA%\oar` on Windows;
`OAR_STATE_ROOT` moves it):

- `config.json`
- `data/`, with the database and uploads. <kbd>Added in 0.9.20</kbd> The database is
  `oar.db`, or `copilot.db` on an install from before 0.9.20
- <kbd>Added in 0.9.20</kbd> `backups/`, with the [database
  backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) the relay makes before a
  new version's migrations, and those of `oar backup`
- `logs/`, with `server.log` and `server-err.log` when `oar` started the relay
  and a `worker-<session>.log` for each Node session worker
- <kbd>Added in 0.9.24</kbd> `sdks/`, with the [agent SDKs](#agent-sdks) the relay
  downloaded (`OAR_SDK_DIR` moves it)

Updating the package with npm never touches these. The macOS and Linux
installer may add two folders there that are not state: `npm/` (the package,
when npm's global folder was not writable) and `runtime/node/` (OAR's own
Node.js). `oar doctor` prints the paths in use.

<a id="afterwards"></a>

## What you have afterwards

- The `oar` command. In a terminal, [`oar` alone opens a menu](https://github.com/oar-sh/oar/wiki/The-oar-command#menu) with the relay's
  status and the other commands. [`oar setup`](https://github.com/oar-sh/oar/wiki/The-oar-command#setup) changes the settings (access for
  other devices, port, token), and [`oar url`](https://github.com/oar-sh/oar/wiki/The-oar-command#url) prints the relay URL again.
- A config, and a relay token that was shown once. With the default access, the relay is
  reachable on this machine only, at `http://localhost:3333/` or the next
  free port.
- On macOS and Linux: a running relay. On Windows and after a manual npm
  install: a relay you start with `oar start`.

Check what is installed:

```bash
oar --version
oar doctor
```

[`oar doctor`](https://github.com/oar-sh/oar/wiki/The-oar-command#doctor) prints the version, Node.js, install mode, state folder, config
path, port, whether a relay token is set (<kbd>Added in 0.9.27</kbd> `set (hashed)`), the database path and size, <kbd>Added in 0.9.20</kbd>
the backup folder and its backups, which provider CLIs answer and,
<kbd>Added in 0.9.24</kbd> the agent SDK folder with each SDK's state. It changes
nothing.

<a id="troubleshooting"></a>

## Troubleshooting

For problems after the install, see [Troubleshooting](https://github.com/oar-sh/oar/wiki/Troubleshooting#starting).

| Symptom | What to do |
|---|---|
| `npm install -g @oar-sh/oar` fails with `EACCES` | npm's global folder needs root, as with a distribution or NodeSource Node.js. Do not use `sudo`. Run the macOS and Linux installer, which installs into `~/.oar/npm` instead |
| The Windows installer says your Node.js is too old | OAR needs 22.13 or newer. Install a current Node.js from nodejs.org and run the installer again. (The macOS and Linux installer downloads its own Node.js instead and notes why in its plan) |
| `Node.js not found` on Windows | Install Node.js 22.13 or newer from nodejs.org, open a new terminal, and run the installer again |
| `oar: command not found` after the installer | Open a new terminal, or run the `export PATH=...` line the installer printed. On Windows, open a new terminal, then run `oar.cmd setup` |
| `oar` is blocked in PowerShell | Type `oar.cmd`, or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once |
| The install of 0.9.22 or older fails with node-gyp or prebuild errors | `better-sqlite3` has no prebuilt binary for your platform. Install a C/C++ build toolchain and Python, then try again |
| The relay stops at start with `better-sqlite3 has no prebuilt SQLite binding for …` | <kbd>Added in 0.9.23</kbd> Termux, 32-bit ARM or FreeBSD: run `oar build-native`, then start the relay again. See [Termux, 32-bit ARM, FreeBSD](#build-native) |
| The relay stops at start with `The SQLite binding that better-sqlite3 ships for … does not load on this system` | <kbd>Added in 0.9.23</kbd> The system's glibc is older than 2.34. Update the operating system, or stay on 0.9.22. See [Linux needs glibc 2.34](#glibc) |
| A `koffi` error after installing 0.9.23 with npm 12 | Only 0.9.23: npm 12 skipped koffi's install script. Reinstall it with `npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi`, or install the current release, which needs no flag |
| A Claude, Claude API, DeepSeek or Cursor chat waits with `Installing the … SDK`, or its SDK row says *Install failed* | <kbd>Added in 0.9.24</kbd> The relay downloads the agent SDK once per version. See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Troubleshooting#agent-sdks) in Troubleshooting |
| The installer says `no terminal to ask on` | Add `--yes`: `curl -fsSL oar.sh/install \| sh -s -- --yes` |
| The installer says `refusing to run as root` | Run it again as your own user, without `sudo` |
| No Node.js download for your system (musl, other CPU) | Install Node.js 22.13 or newer yourself, then run the installer again |
| WSL: the Windows browser shows another page or refuses the token | Windows holds the port. Run `oar setup --port <port>` with another one |

---

<sub>This page mirrors <a href="https://oar.sh/docs/getting-started/install/">oar.sh/docs/getting-started/install/</a>. Changes made here are overwritten.</sub>
