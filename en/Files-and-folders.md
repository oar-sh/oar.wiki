<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR keeps everything it owns in one folder, the state folder: the config file,
the database with your conversations, the logs and the [uploaded files](https://github.com/oar-sh/oar/wiki/The-composer#attachments). This
page says where that folder is, what is in it, which parts you can delete,
which hold secrets and what the relay removes by itself. Some data is not in
the state folder at all: each provider keeps its own session data and logins
in its own folders.

<a id="state-folder"></a>

## The state folder

| Install | State folder |
|---|---|
| Installer or `npm install -g`, macOS, Linux and WSL | `~/.oar` |
| Installer or `npm install -g`, Windows | `%APPDATA%\oar` |
| Global install with `OAR_STATE_ROOT` set | the folder it names |
| Git checkout | inside the checkout: `server/config.json`, `server/data/`, `server/uploads/`, `server/logs/`, <kbd>Added in 0.9.20</kbd> `server/backups/` |

`npm install -g` and `oar update` replace the package but never touch the
state folder. `OAR_STATE_ROOT` has to be set in every shell where you run
`oar`, or the command looks in the default folder; see
[Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables). [`oar doctor`](https://github.com/oar-sh/oar/wiki/The-oar-command#doctor)
prints the paths in use: the state folder, the config file, the database and
its size, and <kbd>Added in 0.9.20</kbd> the backup folder with the backups in it. The same paths are listed for each install in
[Install](https://github.com/oar-sh/oar/wiki/Install#files).

Three environment variables move single parts: `COPILOT_WEB_RELAY_CONFIG` the
config file, `COPILOT_WEB_RELAY_DATA_DIR` the data folder (database, lock and
uploads) and `COPILOT_WEB_RELAY_LOG_DIR` the log folder. <kbd>Added in 0.9.24</kbd>
`OAR_SDK_DIR` moves the [agent SDK folder](#sdks). In `config.json` the
key `dataDir` moves the data folder too; the environment variable wins. A
relative `dataDir` counts from the folder of `config.json`.

<kbd>Added in 0.9.14</kbd> Uploads follow the data folder too: `<dataDir>/uploads`.
Uploads that earlier versions left in `server/uploads`, or that a migration
copied into the state folder's `uploads/`, are still read there in place.

<kbd>Added in 0.9.14</kbd> A global install's relay runs on the state folder's data
folder however it is started: `oar start`, the Linux service, both Windows
autostart modes, and before 0.9.28 a plain `gh copilot` with OAR's extension. A `dataDir` in
`config.json` that an earlier autostart relay used is copied from once and
left as it is.

> [!WARNING]
> **Before 0.9.14: Windows autostart and gh copilot**
>
> Up to 0.9.13 the two Windows autostart entries, and the relay a plain
> `gh copilot` started, set only the config file (`gh copilot` not even that).
> A relay they started kept its database, lock file, uploads and logs in
> `server\data`, `server\uploads` and `server\logs` inside the installed package
> folder, which `npm install -g` and `oar update` replace. The update to 0.9.14
> copies that data before npm removes it; see the
> [upgrade note](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14).

On macOS and Linux the relay makes the data folder readable by you only
(mode 700), and the config file and the database files owner-only (mode 600).

<a id="migrate"></a>

### Moving an old install

Before the project was renamed, state lived in a git checkout's `server/`
folder, and the config file and logs of a checkout's launcher in
`~/.config/copilot-remote` (`$XDG_CONFIG_HOME/copilot-remote` when that is set;
Windows: `%LOCALAPPDATA%\copilot-remote`). A global install copies the config
file and logs of that folder into the state folder once, with its first
`oar setup` (before 0.9.28 also `oar copilot`). `oar start` does not migrate. To import the state
of a checkout, which includes its database:

```bash
oar setup --migrate-from /home/dev/projects/old-oar
```

The folder is the checkout itself, not its `server/` folder. What happens:

- It copies the database (with its `-wal` and `-shm` files), the config file,
  the Cursor agent stores that were in `data/` (only when there was a
  database), the `uploads` folder and the `logs` folder when that is 50 MB or
  smaller.
- It never changes the source. Delete the old folder yourself when you are
  satisfied.
- It refuses while a relay still runs from the source, and says so.
- It checks the copy before it counts: the database must pass SQLite's
  integrity check and hold the same number of conversations and messages. If
  not, it removes what it copied, <kbd>Added in 0.9.14</kbd> no longer the whole state
  folder, and leaves a message.
- <kbd>Added in 0.9.14</kbd> It never overwrites. A `config.json` already in the state
  folder is kept. The empty database an installer's relay created is moved
  into `backups/` (stop the relay first: `oar stop`); a database with
  conversations makes it refuse and say what to do instead. While it copies
  a database it holds the relay's lock, so no relay starts on it meanwhile.
- It writes a receipt to `backups/MIGRATION.md` and a marker file
  `.migrated` in the state folder.

> [!NOTE]
> **After the installer <kbd>Added in 0.9.14</kbd>**
>
> The marker is written only after a real copy, and a folder you name with
> `--migrate-from` is always migrated, with a line saying what was copied or why
> nothing was. So the option also works after an installer has run `oar setup`.
> The same folder a second time only says it is already migrated. Before 0.9.14
> the first `oar setup` or `oar copilot` wrote the marker even with nothing to
> import, and a later `--migrate-from` did nothing without a word.

<kbd>Added in 0.9.14</kbd> Migrated uploads land in `data/uploads/`, where the relay reads
them, and the Cursor agent stores in `data/cursor-agents/`, which the relay
reads by default. Uploads an earlier migration left in the state folder's
`uploads/` are merged into `data/uploads/` at the next relay start; nothing is
overwritten or deleted. Symlinked folders in the checkout are copied as real
folders.

<a id="contents"></a>

## What is inside

Paths are relative to the state folder. "Safe to delete" means the relay
works afterwards; it says nothing about what you lose.

| Path | What it holds | Safe to delete? |
|---|---|---|
| `config.json` | Port, access, timers and optional tunnels and previews. <kbd>Added in 0.9.27</kbd> No token. See [config.json](https://github.com/oar-sh/oar/wiki/config.json) | Stop the relay first. `oar setup` writes a new one. Tunnel settings in it are lost |
| `data/relay-secrets.json` | <kbd>Added in 0.9.27</kbd> The hash of the relay token and the key the relay makes agent tokens from. Readable by you only. See [The relay token](https://github.com/oar-sh/oar/wiki/Security#relay-token) | No. Without it the relay makes a new relay token and agent key at its next start; `oar setup --new-token` in a terminal then gives you a token you can see. A file the relay cannot read stops its start (exit code 78) |
| `data/oar.db`, or `data/copilot.db` | The database: your conversations and settings. <kbd>Added in 0.9.20</kbd> A new install's is `oar.db`; an install from before 0.9.20 keeps `copilot.db`. See [The database](#database) | No: this is your history. Back it up first |
| `data/oar.db-wal`, `data/oar.db-shm` | The database's write-ahead log and its index, present while the relay runs. With `copilot.db` they are `copilot.db-wal` and `copilot.db-shm` | Never alone. Delete them only together with their database |
| `data/db-backups.json` | <kbd>Added in 0.9.20</kbd> The list of the backups the relay wrote itself, and the result of the last one. See [Backups](#backup) | Yes, but the backups it lists are then never rotated out; they stay |
| `data/copilot.db.older-<time>` | <kbd>Added in 0.9.20</kbd> A `copilot.db` the relay set aside because an `oar.db` beside it was newer, or it held no work. See [Two database files](#two-databases) | Once you are sure you do not need it |
| `data/uploads/<sha256>` | One file per uploaded or pasted attachment, named by its SHA-256 hash, so the same file is stored once. A `<sha256>.<pid>.<number>.tmp` file exists while an upload is written | Not by hand: the database refers to these files, and a conversation that used one shows a missing attachment. The relay removes unused ones, see [Retention](#retention) |
| `data/relay-server.lock` | The one-relay-per-folder lock, see [One relay per data folder](#lock) | Only when no relay runs |
| `data/tmp/` | <kbd>Added in 0.9.46</kbd> SQLite's temporary files, on the database's own disk instead of the system's temp folder, so a full or missing TEMP drive does not make database writes fail. Files an earlier run left are removed at the start | Only when no relay runs; the relay removes what is left itself |
| `data/cursor-agents/` | <kbd>Added in 0.9.14</kbd> One folder per Cursor conversation: its agent's state. See [Outside the state folder](#outside) | Not while you use Cursor: a conversation without its store gets a new agent |
| `data/deepseek-claude/` | <kbd>Added in 0.9.17</kbd> The Claude Code state of [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session) chats: transcripts and session folders under `projects/`, what each Claude Code process leaves (`sessions/`, `session-env/`, `shell-snapshots/`), Claude Code's own settings, and `oar-cli-starts.json`, the relay's record of each Claude Code start, which a delete uses to find the right shell snapshots. No Claude login. Readable by you only (mode 700 on macOS and Linux). Deleting a DeepSeek conversation removes its part, see [Retention](#retention) | Not while you use DeepSeek chats: their Claude Code sessions are here. The worker creates the folder again when it starts |
| `data/diagnostics/` | <kbd>Added in 0.9.19</kbd> Heap snapshots (`*.heapsnapshot`) the relay writes when its heap nears its limit, see [The relay ran out of memory](https://github.com/oar-sh/oar/wiki/Troubleshooting#out-of-memory). Readable by you only (mode 700 on macOS and Linux). A snapshot holds the API keys and whatever credential the relay had in memory | Yes. The relay never deletes snapshots: delete each one once it has been read |
| `data/rescued-package-data/<time>/` | <kbd>Added in 0.9.14</kbd> The data a version before 0.9.14 kept inside the package, copied there by the update before npm removed it. The relay takes it over at its next start. <kbd>Added in 0.9.23</kbd> Nothing writes it any more, because the package has no install script; a copy an earlier update or you put there is still taken over at the next start. See [Upgrade notes for 0.9.23](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-23) | Once the relay has brought it over (`[data] Brought over the database …` in `relay-console.log`) |
| `backups/oar-<version>-<time>-<reason>.db` | <kbd>Added in 0.9.20</kbd> The relay's [database backups](#backup), one file each | Yes. The relay deletes its own beyond the last two by itself |
| `backups/<time>/` | <kbd>Added in 0.9.14</kbd> A database the relay replaced with a newer one it brought over; also the empty database a migration moved aside | Once you are sure you do not need it |
| `data/relay-previous.json` | The port the running relay started with, kept between an `oar setup` that changed it and the restart that applies it. <kbd>Added in 0.9.27</kbd> No token: the first start of 0.9.27 takes a token of an earlier version out of it. Removed by itself | Yes |
| `logs/server.log`, `logs/server-err.log` | What `oar start` printed when it started the relay itself, standard output and errors. Only written when `oar` starts the relay itself; the service and a relay run in a terminal do not write them | Yes. They never rotate and grow |
| `logs/relay-console.log` | A copy of the relay's console with a time stamp per line, written by every relay | Yes |
| `logs/relay-supervisor.log` | <kbd>Added in 0.9.43</kbd> The relay's supervisor's own log: every exit of the relay with its code, signal and uptime, a launch that failed, and the supervisor's own exit with its reason | Yes |
| `logs/worker-<session>.log` | Output of one session worker, see [Logs](#logs) | Yes |
| `logs/worker-<session>.mcp.json` | The tool configuration of one session. It holds no secrets | Yes. The relay writes a new one when the session's worker starts |
| `logs/ext-debug.log`, `logs/relay-banner-state.json` | Written by the Copilot Extension engine before 0.9.28. Nothing writes them any more; old files stay until you delete them | Yes |
| `sdks/<sdk>/<version>-<hash>/` | <kbd>Added in 0.9.24</kbd> One [agent SDK](#sdks) the relay downloaded, `claude`, `cursor` or, on Windows, `koffi`, with its marker `oar-sdk.json` | Not while a relay runs. The relay deletes old versions by itself; a folder deleted by hand is downloaded again when it is needed |
| `npm/` | The OAR package, when the installer put it here because npm's global folder needed root | Not while you use this install. It is the program |
| `runtime/node/` | OAR's own Node.js, when the machine had none new enough | Not while `oar` runs on it |
| `logs/oar-uninstall.log` | <kbd>Added in 0.9.15</kbd> npm's outcome after [`oar uninstall`](https://github.com/oar-sh/oar/wiki/The-oar-command#uninstall), and any hidden `.oar-*` folder npm left behind. With `--purge` it goes to the system's temp folder instead | Yes |
| `oar-web-relay-launcher.cmd`, `oar-relay-task.xml` (Windows) | The launcher the boot task runs, and the task definition OAR registers. See [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-boot) | Not while the relay starts at boot. `oar autostart off` removes both |
| `*.bak`, `*.bak-2`, `<task>.task.xml.bak` (Windows) | <kbd>Added in 0.9.15</kbd> Copies of hand-made autostart entries that `oar autostart --replace` replaced, and of the tasks a failed switch put back: a launcher, a Startup entry, a task's exported XML (`schtasks /create /xml` takes it back). Copies of entries OAR generated go once a switch has worked | Yes, once you do not want the entry back |
| `backups/MIGRATION.md`, `.migrated` | The receipt and marker of [a migration](#migrate) | The receipt: yes. The marker: leave it, or the automatic migration from the earlier config folder could run again |

Outside the state folder, the installer's `oar` launcher is in
`~/.local/bin/oar` (only in the cases where it installs into `~/.oar/npm`),
and the Linux service is `~/.config/systemd/user/oar.service`. <kbd>Added in 0.9.20</kbd>
Beside it, `oar.service.d/*.conf` holds settings of your own for the service,
which OAR never writes or deletes, and `oar.service.bak` the copy of a
hand-made unit that `--replace` replaced (see
[Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux-hand-made)). Removing them
is described in [Removing OAR](https://github.com/oar-sh/oar/wiki/Install#remove).
<kbd>Added in 0.9.15</kbd> [`oar uninstall`](https://github.com/oar-sh/oar/wiki/The-oar-command#uninstall) removes the service and the package and
leaves the state folder as it is; `oar uninstall --purge` deletes it, after
you type `delete`, the database backups in `backups/` included.

A git checkout keeps the same files in `server/`. Generated images are not in
the state folder, see [Outside the state folder](#outside).

<a id="sdks"></a>

## The agent SDK folder <kbd>Added in 0.9.24</kbd>

The relay downloads the Claude Agent SDK, the Cursor SDK and, on Windows,
koffi when a provider needs them; see
[Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks). They live in `sdks/`
in the state folder, or in the folder `OAR_SDK_DIR` names. On Windows that
folder must be local and at most 120 characters long.

| Path | What it is |
|---|---|
| `sdks/<sdk>/<version>-<hash>/` | One installed SDK: the version this release pins, and the first 8 hex digits of a hash over its pinned files and the platform, so a folder shared by Windows and WSL is never reused for the other |
| `sdks/<sdk>/<version>-<hash>/oar-sdk.json` | The marker, written last: the files of the install with their sizes. A folder without it, or whose files do not match it, does not count as installed and is installed again |
| `sdks/<sdk>/.leases/` | One small file per process that uses a folder, so no clean-up deletes it while a session runs on it |
| `sdks/<sdk>/.store.lock` | Held while one process installs or deletes, so that a relay and `oar sdk install` do not work on the same SDK at once |

The relay keeps the pinned version, the newest other one, which is the
version before, and every folder a running process leases. Older folders are
deleted at the next start or install, and leftovers of an install that was
cut off at the next start. <kbd>Added in 0.9.42</kbd> A relay started from a git checkout
uses the same folder; before 0.9.42 a checkout ran its devDependencies instead
and left the folder alone.

<a id="database"></a>

## The database

The database is one SQLite file in the data folder. The relay creates it on
first start. <kbd>Added in 0.9.20</kbd> A database created by 0.9.20 or later is `oar.db`
(with `oar.db-wal` and `oar.db-shm`). An install from before 0.9.20 keeps
running on `copilot.db`: nothing is renamed, and `oar doctor` and
[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#about) show which file a relay runs on. A
database brought over from elsewhere, with `oar setup --migrate-from` for
example, keeps its own name. The [upgrade notes for
0.9.20](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-20) say how to rename it by hand. The
database holds what you would call your data:

- conversations and their messages, with the [transcript](https://github.com/oar-sh/oar/wiki/Reading-the-transcript), attachments' index
  and [pinned messages](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#pins)
- the message queue, queued and waiting messages, and questions an agent asked
- the relay's settings that you change in the web UI (the app-wide switches,
  provider settings, retention choice, update preferences, the model lists)
- the OpenAI, Cursor, <kbd>Added in 0.9.17</kbd> DeepSeek and <kbd>Added in 0.9.41</kbd> xAI API keys, if you entered them
- paired relays and their tokens, and the [subscriptions that watch sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions) on
  this and on [paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing)
- the [web-push](https://github.com/oar-sh/oar/wiki/Push-notifications) subscriptions of your devices and the relay's push keys
- [shared-conversation](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation) links
- [sub-agent](https://github.com/oar-sh/oar/wiki/Sub-agents) and workflow records, activity and thoughts per conversation
- the index of uploaded files and which messages use them
- usage snapshots for the plan meters ([Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage)), and <kbd>Added in 0.9.17</kbd> what
  the [DeepSeek card](https://github.com/oar-sh/oar/wiki/DeepSeek#usage-card) counts: the tokens and searches of DeepSeek
  turns per model and per day, the last totals each DeepSeek session
  reported, and the balance readings its bar is measured against
- image chats: their operations and the links between generated images,
  <kbd>Added in 0.9.25</kbd> each image chat's own defaults, and your
  [image presets](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-presets), the
  [daily image cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap) and what image turns cost
- <kbd>Added in 0.9.25</kbd> the index of the [media gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery):
  one row per picture, video or attached file of a message, and the list of
  messages still to be indexed
- [preview](https://github.com/oar-sh/oar/wiki/Previews) cards

Migrations run by themselves every time the relay starts. They create what is
missing and add columns, and running them again changes nothing. You do not
run them and cannot skip them. <kbd>Added in 0.9.20</kbd> Before a new version's
migrations, the relay backs the database up (next section).

<a id="backup"></a>

### Backups <kbd>Added in 0.9.20</kbd>

At the first start of each new version, and in a git checkout of each new
commit, the relay copies the database into the backup folder before the
migrations run. Plain restarts take no copy. To take one yourself, also while
the relay runs:

```bash
oar backup
oar backup --reason before-cleanup
```

| | |
|---|---|
| Folder | `backups/` in the state folder (`~/.oar/backups`, `%APPDATA%\oar\backups`; `server/backups/` in a git checkout), or `dbBackups.dir` in [config.json](https://github.com/oar-sh/oar/wiki/config.json#db-backups) |
| Name | `oar-<version>-<time>-<reason>.db`, for example `oar-0.9.19-20261103-091500-pre-update.db`. The version is the one that ran on the data, the one to go back to. The time is UTC. The reason is `pre-update` at a new version's start, `pre-update-<commit>` in a git checkout with the commit that ran on the data, `manual` for `oar backup`, or the text of `--reason`, cut down to lowercase letters, digits and dashes. [The first 0.9.20 start](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-20) writes `pre-update-from-unknown` |
| Form | One checked file, no `-wal` or `-shm`. On macOS and Linux readable by you only |
| Kept | The last two of the relay's own (`dbBackups.keep`). It deletes only files it wrote itself, as listed in `data/db-backups.json`. Hand-made backups, `MIGRATION.md` and the `backups/<time>/` folders stay, and `oar doctor` lists them as not rotated |

The copy is skipped, with a warning in the log, in **ℹ️ About OAR**, in
`oar doctor` and in the in-app update's log, when the disk would keep less
than max(1 GiB, 5 % of the disk) free after it, or when the folder or one
above it holds a file whose name starts with `DO_NOT_TOUCH`. The start goes on without it. A start that finds
`oar backup` writing a copy waits for it, up to 15 minutes, then makes its
own. `oar start` says meanwhile that the relay is backing up its database.

A backup contains your API keys and tokens, see [Where secrets
live](#secrets); keep it as private as the state folder. Open one only
read-only (`sqlite3 'file:<backup>?immutable=1'`). How to put one back is in
[Restore a database backup](https://github.com/oar-sh/oar/wiki/Troubleshooting#restore-backup).

<a id="two-databases"></a>

### Two database files <kbd>Added in 0.9.20</kbd>

When `oar.db` and `copilot.db` are both in the data folder, usually after
going back to an earlier version, the start reads both. A `copilot.db` that is
not newer, is empty, or holds only what a start of an earlier version writes
is set aside as `copilot.db.older-<time>`, never deleted, and the relay runs on
`oar.db`. When `copilot.db` has newer work, or each has newer work somewhere,
the start stops with exit code 78 and changes nothing. An `oar.db-wal` or
`oar.db-shm` without `oar.db` stops the start too. What to do is in
[Troubleshooting](https://github.com/oar-sh/oar/wiki/Troubleshooting#starting).

<a id="logs"></a>

## Logs

| File | Written by | Rotation |
|---|---|---|
| `relay-console.log` | the relay, always | At 5 MB the file becomes `relay-console.log.1`, the older ones shift to `.2` and `.3`, and the oldest is dropped. Lines show your relay token as `[token]`; <kbd>Added in 0.9.27</kbd> agent tokens, browser sessions, sign-in links and relay keys are cut out by their shape. `OAR_NO_CONSOLE_LOG=1` switches the file off |
| `server.log`, `server-err.log` | the shell of `oar start`, when it starts the relay in the background | none |
| `worker-<session>.log` | each Node session worker (Copilot, OpenAI and OpenAI Image, Claude, Claude Cloud, Cursor, Grok, <kbd>Added in 0.9.17</kbd> DeepSeek), appended across worker restarts | At each launch a file over 10 MB becomes `worker-<session>.log.1`, replacing the previous one. Files of deleted conversations stay |

<kbd>Added in 0.9.43</kbd> The relay's supervisor keeps `relay-supervisor.log` next to
`relay-console.log`. It names every exit of the relay with its code, signal
and uptime, a launch that failed, and the supervisor's own exit with its
reason. A broken console pipe no longer stops the relay.

Every conversation's worker writes a `worker-<session>.log`. Before 0.9.28 a Copilot conversation on the Extension engine
had none and wrote to `ext-debug.log` instead. A relay run as a systemd service also writes to the journal, see
[Start the relay automatically](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux-logs).

A git checkout started with `npm start` keeps its logs in `server/logs`. One
started with `oar start` keeps them in
`~/.config/copilot-remote/logs` (Windows: `%LOCALAPPDATA%\copilot-remote\logs`),
unless `COPILOT_WEB_RELAY_LOG_DIR` names another folder.

<a id="secrets"></a>

## Where secrets live

| Secret | Where it is stored |
|---|---|
| The relay token | <kbd>Added in 0.9.27</kbd> Only its SHA-256 hash, in `data/relay-secrets.json`, readable by you only, and a copy of the hash in the database, to notice a change made outside OAR. Keep the token in your password manager; treat the sign-in address (`?token=`) like a password. Before 0.9.27 it was in `config.json` in plain text: old copies and backups of that file still hold it |
| The agent key | <kbd>Added in 0.9.27</kbd> `data/relay-secrets.json`. Agent tokens are made from it and stored nowhere; they survive a new relay token |
| Telegram bot tokens | <kbd>Added in 0.9.42</kbd> `data/relay-secrets.json`, under the bot, not the database. Never shown again after **Add bot** or **Replace token**. See [Telegram bots](https://github.com/oar-sh/oar/wiki/Telegram-bots#add) |
| Browser sessions | <kbd>Added in 0.9.27</kbd> The browser's cookie holds the session, the page's storage its proof key; the database keeps only hashes of both |
| A Cloudflare tunnel token (managed tunnel) | `config.json`, key `cloudflaredTunnel.token`, or the environment variable `COPILOT_CLOUDFLARED_TOKEN` |
| OpenAI API key | The database. The panel never shows it again and it is not sent to browsers |
| Cursor API key | The database, the same way |
| DeepSeek API key | <kbd>Added in 0.9.17</kbd> The database, the same way (setting `deepseek_api_key`). The relay sends it only to the DeepSeek base URL, and hands it only to the workers of DeepSeek chats. See [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#api-key) |
| A paired relay's key | <kbd>Added in 0.9.27</kbd> The database. Never sent to browsers or agents. The relay that issued it keeps only its hash. For a relay older than 0.9.27 the database holds its token instead; a token it stored and later dropped can stay readable in the database's free pages and `oar.db-wal` until SQLite reuses them |
| Shared-conversation link tokens | The database |
| Web-push keys and device subscriptions | The database |
| Database backups | <kbd>Added in 0.9.20</kbd> `backups/`: full copies of the database, with every key and token the database holds |
| Heap snapshots | <kbd>Added in 0.9.19</kbd> `data/diagnostics/`: everything that was in the relay's memory, the API keys included. Never share one as it is. See [The relay ran out of memory](https://github.com/oar-sh/oar/wiki/Troubleshooting#out-of-memory) |
| Claude login | The Claude CLI's own folder on the relay's machine: `~/.claude`, or the folder in `CLAUDE_CONFIG_DIR`. The relay stores none. Claude Cloud reads the same login and keeps it in memory. DeepSeek chats do not use it |
| xAI API key | <kbd>Added in 0.9.41</kbd> The database, the same way, one more row of the relay's settings. The page learns only whether one is saved, and the relay hands it only to the workers of Grok chats. See [Grok](https://github.com/oar-sh/oar/wiki/Grok#api-key) |
| Grok login | The Grok CLI's own folder: `~/.grok/auth.json` |
| GitHub Copilot login | The Copilot CLI's own login on the relay's machine |

<kbd>Added in 0.9.27</kbd> OAR's file routes never serve or change `relay-secrets.json`,
the database or `config.json`, whatever the credential; see [Files the relay
never serves](https://github.com/oar-sh/oar/wiki/Security#protected-files). An agent's own shell can still
read them.

While a worker starts under tmux, the relay writes its provider key (the
OpenAI, Cursor or <kbd>Added in 0.9.17</kbd> DeepSeek key, or a `CLAUDE_CODE_OAUTH_TOKEN`
from the relay's environment for a Claude Cloud or, <kbd>Added in 0.9.17</kbd>, a Claude
worker, or <kbd>Added in 0.9.41</kbd> for a Grok worker `XAI_API_KEY`: the key saved in
Settings, otherwise the relay's own) to a temporary file in the system's temp folder, readable by you
only. The worker's shell reads it once and deletes it. Each worker gets only
its own provider's key.

<a id="retention"></a>

## Retention

The relay removes these by itself. Nothing else is deleted unless you delete
a conversation.

| What | Rule |
|---|---|
| Unused uploads | A file that no message or draft refers to is removed once it is older than 24 hours. The check runs when the relay starts and every 6 hours. There is no setting. Deleting a conversation also removes the files only it used |
| Sub-agent records | The tool inputs and results of finished sub-agents are removed after [**Keep sub-agent tool output**](https://github.com/oar-sh/oar/wiki/Sub-agents#retention) days, in **Settings → General**: 7, 14, 30 or 90 days, or Always. The default is 90. Thoughts, replies, notes and the one-line summary of each call stay. The check runs 30 seconds after start, once a day and 5 seconds after you change the setting. The database file does not shrink; SQLite reuses the freed space |
| Relay events for watching sessions | Events the watching conversation has been given are removed after 2 hours. A subscription that ended is removed after 7 days. Details in [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions). The sweep runs every 10 minutes |
| Events a paired relay has not fetched | Per subscription the newest 500 are kept, none older than 7 days, and a subscription nobody fetched for 7 days ends. Questions and errors are dropped last. See [Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) |
| Database backups | <kbd>Added in 0.9.20</kbd> The last two of the relay's own backups stay (`dbBackups.keep`); an older one is deleted when a new one is written. Nothing else in the backup folder is touched |
| Agent SDKs | <kbd>Added in 0.9.24</kbd> The pinned version, the one before it and every folder a running session uses stay; older ones go at the next start or install. See [The agent SDK folder](#sdks) |
| `relay-console.log` | Rotates at 5 MB and keeps three older files, see [Logs](#logs) |
| `worker-<session>.log` | Moves to `.1` over 10 MB at launch. Nothing removes the logs of deleted conversations |
| Generated images | Never by age. Deleting the conversation deletes its images |
| The lock file | Removed when the relay stops. After a crash, the next start replaces it, see [One relay per data folder](#lock) |

Deleting a conversation removes its messages, queue entries, questions and
sub-agent records from the database, and the Claude transcript and the
generated images belonging to it. <kbd>Added in 0.9.17</kbd> For a DeepSeek
conversation it also removes, in `data/deepseek-claude/`, the transcript, the
session's folders, what its stopped Claude Code left (its registration, hook
environment and shell snapshot) and the project folder once no other session
uses it, and from the database the last totals its sessions reported. What
it added to the DeepSeek card's totals and days stays. What each provider
keeps itself is in the next section.

<a id="outside"></a>

## Outside the state folder

| What | Where |
|---|---|
| Claude transcripts and session folders | Under `projects` in the Claude configuration folder (`~/.claude`, or `CLAUDE_CONFIG_DIR`). Deleting a conversation deletes its transcript. See [Claude](https://github.com/oar-sh/oar/wiki/Claude#session). <kbd>Added in 0.9.17</kbd> DeepSeek chats keep theirs in the data folder instead: `data/deepseek-claude/` above |
| GitHub Copilot session state | `~/.copilot/session-state`, or the folder in `COPILOT_SESSION_STATE_DIR` |
| Pictures from OpenAI Image chats | In the Copilot session-state folder, in `<session>/generated-images/` under the conversation. <kbd>Added in 0.9.25</kbd> The previews of a running turn are in a `partials` folder there until the turn ends. See [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-storage) |
| Cursor agent stores | <kbd>Added in 0.9.14</kbd> One folder per conversation, in `cursor-agents` in the relay's data folder (`~/.oar/data/cursor-agents`, `%APPDATA%\oar\data\cursor-agents`), or in the folder named by `CURSOR_AGENT_STORE_DIR`. In the state folder on a global install; listed here because earlier versions kept them elsewhere. See [Cursor](https://github.com/oar-sh/oar/wiki/Cursor) |
| The Grok CLI and its login | `~/.grok` |
| The Copilot CLI extension wrapper | `~/.copilot/extensions/web-relay/`, written by `oar copilot` of an earlier version. It would now fail on every start of the Copilot CLI. <kbd>Added in 0.9.28</kbd> The relay removes it at its first start, and `oar update` too, when it is the one OAR generated and the extension it loads is gone; a wrapper edited by hand stays. <kbd>Added in 0.9.15</kbd> `oar uninstall` removes it when it is the one OAR wrote for this install |
| Claude Cloud | Nothing on disk. A cloud session runs at Anthropic; its results come back as pushed branches |
| Temporary files | The short-lived provider-key file above, in the system's temp folder. <kbd>Added in 0.9.46</kbd> The database's temporary files are in `data/tmp/` instead; sessions and the tools they start keep using the system's temp folder |

Before 0.9.14 the Cursor stores sat in `server/data/cursor-agents` inside the
package folder by default, which an update replaces, so a conversation could
lose its stored agent and get a new one (see
[Cursor](https://github.com/oar-sh/oar/wiki/Cursor#features)). A conversation whose store is
still at that old place keeps using it there, and one with a store in both
places uses the one changed last; nothing is moved or deleted.

Your agents' work, the files in your project folders, is outside OAR's
storage entirely.

<a id="lock"></a>

## One relay per data folder

The relay creates `relay-server.lock` in the data folder when it starts and
removes it when it stops. The file holds the relay's process number, a hash of
its token and its start time.

If a second relay starts on the same data folder while the first one runs,
the second one prints one line and exits, <kbd>Added in 0.9.14</kbd> with code 78 (code 1
before), which the Linux service does not retry:

```text
Relay already running (pid=4242, startedAt=2026-01-05T09:12:40.000Z; lock /home/dev/.oar/data/relay-server.lock). It is held by relay process 4242: oar stop, or end process 4242.
```

`Relay appears to be owned by another live process` instead of `Relay already
running` means the running relay has another token. When the holder cannot be
told to be a relay, the hint reads `If no relay is running, end process 4242
or delete the lock.` `oar start` prints the same hint after `The relay did not
come up`. The first relay is not touched. Messages stay pending when the relay
you expected is not the one that runs; `oar doctor` shows the config and
database in use.

After a crash or a power loss the lock file is left behind. <kbd>Added in 0.9.14</kbd> A
lock from before the last boot, or whose process number now belongs to a
process started after it, is stale: the next start moves it aside, logs
`Recovered stale singleton lock`, and takes the lock over. This no longer goes
by the clock, so a clock step does not make a running relay look gone, and two
starts recovering the same lock do not both run. A lock that cannot be read
(an empty one a power loss left) is read again and counts as held unless its
time is more than 10 seconds off. `oar start` no longer removes a lock this
version wrote; it still removes one of an earlier version when nothing answers
on the relay's port.

<kbd>Added in 0.9.24</kbd> On Windows the check reads process start times through koffi,
which the relay downloads on demand. Until koffi is there, a lock whose
owner's start time is unknown counts as stale when it was written before the
last boot, or when its process number now runs a program other than Node.js.
So a lock left by a crash or a reboot, whose process number Windows has
handed on, no longer keeps the relay from starting. The start after koffi
arrived has the full check again.

Two relays can run side by side when they have separate data folders and
ports. See [The `oar` command](https://github.com/oar-sh/oar/wiki/The-oar-command) for how `oar`
finds the relay, and [Restarts and resume](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming)
for what a restart keeps.

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/files-and-folders/">oar.sh/docs/reference/files-and-folders/</a>. Changes made here are overwritten.</sub>
