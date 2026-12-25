<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Start here when something does not work. The first sections are the checks
that apply to almost everything. The tables after them lead from what you see
to the page that has the fix. Most of those pages end with their own
troubleshooting section; this page does not repeat them.

<a id="first-steps"></a>

## First steps

On the relay's machine, in a terminal:

```bash
oar status
oar doctor
```

1. **`oar status`** says whether the relay answers. Read its first lines
   against the table below.
2. **`oar doctor`** prints the install, the config and the provider CLIs it
   finds. It changes nothing and always exits 0, so read the lines.
3. **Look at the browser.** The status dot and the banners tell whether the
   problem is between the browser and the relay or behind the relay.
4. **Read the log** that belongs to the problem ([Logs](#logs)).
5. **Restart the smallest thing** that could help ([Restarting](#restarting)).

Both commands are described on [The `oar` command](https://github.com/oar-sh/oar/wiki/The-oar-command#status).

<a id="status"></a>

### Reading `oar status`

| Line | What it points to |
|---|---|
| `Not set up yet — run: oar setup` | No config in this install. Run `oar setup`. [First run](https://github.com/oar-sh/oar/wiki/First-run#setup) |
| `The relay is running on port <port> (<access>): <url>` | The relay is fine. Open the URL and sign in with your relay token, or with a [sign-in link](https://github.com/oar-sh/oar/wiki/Security#another-device). A problem is then in the browser, the sign-in or a session |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Nothing answers on the port. Run `oar start` and read [Installing and starting](#starting) if it fails |
| `Port <port> is held by another program, or by a relay with another token.` | Another program uses the port, or an old relay with an earlier token is still running. See [If it does not start](https://github.com/oar-sh/oar/wiki/First-run#troubleshooting) |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | You changed the port, token or access with `oar setup`. Run `oar restart` |
| `Service: <state>` | The start-at-login service. See [Start at login](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#troubleshooting) |
| `Tunnel: <state>` | The built-in Cloudflare tunnel. See [Cloudflare tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel#troubleshooting) |
| `The relay is not answering (…): process <pid> holds its lock …` | <kbd>Added in 0.9.46</kbd> The relay is starting, recovering after a crash, bringing over a database, or failing to start over and over. Wait a minute and ask again; if it stays, read the end of the `relay-console.log` the line names. `oar status` never starts or stops anything and leaves the lock alone |
| `The relay is on hold …` | <kbd>Added in 0.9.46</kbd> Its disk does not take writes. See [Relay on hold](#storage-hold) |
| `This oar (…) is older than …` or `is newer than …` | <kbd>Added in 0.9.46</kbd> This `oar` does not match the relay. See [Another oar on this machine](#another-oar) |

Exit code 3 means the relay is not running, the port is held by something
else, or there is no config. Exit code 0 means the relay runs (<kbd>Added in 0.9.46</kbd>
on hold too). <kbd>Added in 0.9.46</kbd> Exit code 4 means a live relay process holds the
lock but does not answer.

<a id="doctor"></a>

### Reading `oar doctor`

| Line | What it tells you |
|---|---|
| `OAR <version>` and `node` | The OAR version and the Node.js that runs `oar`. Put both in a report |
| `mode` | *git checkout*: `oar update` and `oar service` refuse to work there. *global install* is the normal case |
| `state root` and `config` | Which install the command looks at. Two installs on one machine have two of each. `(missing — run: oar setup)` after the config path means there is no config; `port`, `auth token` and `tunnel` are then left out |
| `port` | The port and who can reach it. `localhostOnly: yes` means only this machine; other devices need `oar setup --lan` or a tunnel |
| `auth token` | `MISSING` means no token is set. Run `oar setup` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` or `managed, cannot start: <reason>`. The reason names what is wrong, for example a missing `cloudflared` |
| `database` | The database this install uses, with its size: <kbd>Added in 0.9.20</kbd> `oar.db`, or `copilot.db` on an install from before 0.9.20. `(not created yet)` means the relay never ran from this install. If your conversations are missing, or messages stay pending, check that this is the database you expect ([One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock)). A line below it names a second database file or a stray `-wal` that stops the next start ([Installing and starting](#starting)) |
| `backups` | <kbd>Added in 0.9.20</kbd> The backup folder, the last backup's result and the backups there. `skipped:` or `failed:` means the last new version started without a copy ([Installing and starting](#starting)) |
| `provider CLIs` | `gh (Copilot)`, `claude` and `grok` show their version, or `not found`. Doctor looks with your terminal's `PATH`; a service has the `PATH` from when it was installed ([Start at login](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#troubleshooting)). <kbd>Added in 0.9.24</kbd> Cursor needs no CLI and has no line here |
| `agent SDKs` | <kbd>Added in 0.9.24</kbd> The SDK folder, and for `claude`, `cursor` and, on Windows, `koffi` the pinned version and its state: `ready`, `not installed …` or `not available on this platform`. See [Agent SDKs](#agent-sdks) |
| `warning` | In WSL, Windows holds the relay's port. Choose another with `oar setup --port <port>` |

Doctor prints the state folder, not the log folder, and it does not say whether
the relay runs: that is `oar status`. Where the logs are is on
[Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs).

<a id="logs"></a>

## Logs

| Problem | Read |
|---|---|
| The relay does not start, or stops | `server-err.log` in the log folder, but only when `oar start` started the relay itself in the background. Under the Linux service the start-up errors are in the journal (`journalctl --user -u oar`), not in `server-err.log`; see [Status and logs](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux-logs) |
| Anything the relay did: previews, tunnels, updates, restarts | `relay-console.log`. It shows your access token as `[token]` |
| One conversation does not answer, or its agent stops | `worker-<session>.log`, the worker of that conversation |
| The service does not start | `systemctl --user status oar`, then `journalctl --user -u oar` |

All log files, their rotation and the folder in a git checkout are on
[Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs).

<a id="browser"></a>

### In the browser

- **The status dot** at the top of the conversation list: grey is *Web relay
  unreachable* (the browser cannot reach the relay), green is *Web relay
  reachable*, amber is the relay reached through a connected Cloudflare
  tunnel. The tooltip says more, for example how many workers are busy.
  [The status dot](https://github.com/oar-sh/oar/wiki/The-conversation-menu#dot)
- **The banner** `CLI is offline — messages will queue until it reconnects`
  and **CLI offline** in the sidebar mean no session worker has reported in for
  10 seconds. On an idle relay this is normal: send a message and the banner
  clears. If it stays, read the worker log (<kbd>Added in 0.9.30</kbd>
  [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#worker-log) in the `︙` menu).
  [When the agent is not reachable](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#offline)
- <kbd>Added in 0.9.26</kbd> **Formulas shown as written**, such as `$x^2$`: the browser
  could not load KaTeX. <kbd>Added in 0.9.33</kbd> It comes from the relay itself
  (`vendor/` under the relay's address), so no internet access is needed: a
  proxy or a content blocker in between stops those files, or rewrites them so
  that their integrity hash no longer matches, or the page is a copy from
  before an update, so reload it. A single formula shown as written while
  others render could not be read. [Formulas](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#formulas)

<a id="restarting"></a>

### Restarting

| What | When | How |
|---|---|---|
| One conversation's agent | A conversation is stuck, **Stop** does not work, or the agent should pick up new settings | **☠️ Kill session** in the `︙` menu. History and queue stay; the next message starts a fresh worker. [Kill session](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#kill) |
| The relay | A new version, a changed config, a newly installed provider CLI | `oar restart` on the relay's machine, or **🌄 Restart web relay** in the `︙` menu. Both wait for running turns, <kbd>Added in 0.9.20</kbd> under the Linux service too; `oar restart --now` does not. [Restarting the relay](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#restart) |

<a id="symptoms"></a>

## Symptoms

<a id="starting"></a>

### Installing and starting

| What you see | Usual cause | Fix |
|---|---|---|
| The relay does not start: *…relay-secrets.json exists but cannot be read* (exit code 78) | <kbd>Added in 0.9.27</kbd> The file with the relay token's hash is there, but the relay's user cannot read it, or another program holds it open. The relay does not make a new token over it | Fix the file's owner and permissions (`chmod 600`, owned by the relay's user), or close what holds it, then `oar start`. The supervisor and the systemd service do not retry exit code 78. [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#contents) |
| The relay does not start: *Not starting (DB_SCHEMA_NEWER): this database was written by a newer OAR* (exit code 78) | <kbd>Added in 0.9.46</kbd> An older OAR was started on a database a newer one has written, usually an old global `oar` or an old checkout. It changed nothing in the database | Start the newer OAR (see [Another oar on this machine](#another-oar)), or, to go back to the older one, restore a backup made before the newer version first ran ([Restore a database backup](#restore-backup)). The supervisor and the systemd service do not retry exit code 78 |
| `oar` says *CLI_VERSION_MISMATCH* (exit code 78) | <kbd>Added in 0.9.46</kbd> This `oar` is older than the relay's or the database's schema, so it refuses the commands that run the relay or write its data; or it is newer than a running relay and refuses to start a second one beside it | An older one cannot update itself: install it again with the npm of its own Node.js (`npm install -g @oar-sh/oar`), or `git pull` a checkout. A newer one: `oar restart` moves the relay to this version (`--force` starts a second relay anyway). [Another oar on this machine](#another-oar), [Version check](https://github.com/oar-sh/oar/wiki/The-oar-command#version-check) |
| A red bar says *Relay on hold* | <kbd>Added in 0.9.46</kbd> The disk with the relay's database is nearly full or does not take writes | [Relay on hold](#storage-hold) |
| `oar copilot` or `oar -- <args>` says `oar copilot was removed` | <kbd>Added in 0.9.28</kbd> The Copilot terminal session is gone; Copilot runs in the relay's web page | Start the relay with `oar start`, or the service. [`oar copilot`](https://github.com/oar-sh/oar/wiki/The-oar-command#copilot) |
| `npm install -g @oar-sh/oar` fails with `EACCES` | npm's global folder needs root | Use the installer, not `sudo`. [Install](https://github.com/oar-sh/oar/wiki/Install#troubleshooting) |
| Node.js too old or not found; `oar: command not found`; `oar` blocked in PowerShell | Node.js below 22.13, or the `PATH` is not reloaded | [Install](https://github.com/oar-sh/oar/wiki/Install#troubleshooting) |
| The install of 0.9.22 or older fails with node-gyp or prebuild errors | No prebuilt `better-sqlite3` for your platform | [Install](https://github.com/oar-sh/oar/wiki/Install#troubleshooting) |
| `[startup] better-sqlite3 has no prebuilt SQLite binding for <platform>-<arch>, and it has not been built here yet.` and the relay exits | <kbd>Added in 0.9.23</kbd> Termux, 32-bit ARM or FreeBSD: no prebuilt binding ships there, and it has not been built | Run `oar build-native`, then start the relay again. It needs Python 3, make and a C++ compiler; on Termux run `pkg install python clang make` first. [Termux, 32-bit ARM, FreeBSD](https://github.com/oar-sh/oar/wiki/Install#build-native). The lines are in `server-err.log` if `oar start` started the relay, else in the journal |
| `[startup] The SQLite binding that better-sqlite3 ships for <platform>-<arch> does not load on this system …` and `Update the operating system, or run the relay on a supported one.` | <kbd>Added in 0.9.23</kbd> The shipped binding does not load, on Linux usually because glibc is older than 2.34 | Update the operating system, or stay on 0.9.22 until it is updated; `oar build-native` does not help there. [Linux needs glibc 2.34](https://github.com/oar-sh/oar/wiki/Install#glibc), [Going back to 0.9.22](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade) |
| `Port 3333 is in use by another program ...` | Another program or an old relay holds the port | [If it does not start](https://github.com/oar-sh/oar/wiki/First-run#troubleshooting) |
| `The relay did not come up — see …/server-err.log` | The relay started and exited | [If it does not start](https://github.com/oar-sh/oar/wiki/First-run#troubleshooting) |
| `Relay already running` or `Relay appears to be owned by another live process`, exit code 78 | A second relay on the same data folder | Follow the hint at the end of the line (`oar stop, or end process <pid>`). [One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock) |
| `[data] Not starting: each database has changes newer than the other's` | <kbd>Added in 0.9.14</kbd> The relay found an earlier database it ran on, and both hold work | Keep one, move the other one's `copilot.db`, `-wal` and `-shm` into a folder of your own, then `oar start`. [Upgrade notes for 0.9.14](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14) |
| `[data] Not starting: …` and `Both …copilot.db and …oar.db are there; nothing was changed in either.`, exit code 78 | <kbd>Added in 0.9.20</kbd> The data folder holds both database names, and `copilot.db` has newer work, or each has some the other lacks, usually after going back to a version before 0.9.20 without renaming `oar.db` back | Keep the one to go on with: stop the relay, move the other one's three files (`copilot.db`, `copilot.db-wal`, `copilot.db-shm`, or the same of `oar.db`) into a folder of your own, then start again. A `copilot.db` without work is set aside by itself. [Two database files](https://github.com/oar-sh/oar/wiki/Files-and-folders#two-databases) |
| `[data] Not starting: …oar.db-wal is there without …oar.db`, exit code 78 | <kbd>Added in 0.9.20</kbd> A database's `-wal` or `-shm` was left behind by a rename by hand. A database renamed to `oar.db` later would take its pages in and lose the rows written since | Move the file into a folder of your own and start again. Before you rename a database by hand, make sure no `-wal` or `-shm` of the new name is there |
| `[backup] skipped: …` or `[backup] failed: …` in the log, in **ℹ️ About OAR** or in `oar doctor` | <kbd>Added in 0.9.20</kbd> A new version started without a copy of the version before: too little disk space, a backup folder with a `DO_NOT_TOUCH` file, or a relative `dbBackups.dir` | Fix the cause and run `oar backup`. [Backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) |
| `[oar] The relay … is bringing over the database it ran on until now …` | <kbd>Added in 0.9.14</kbd> The first start after the update copies a large database | Wait; it answers once that is done. Do not start a second relay. [Upgrade notes for 0.9.14](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14) |
| After updating, the conversations of a Windows autostart or `gh copilot` relay are gone | Before 0.9.14 that relay kept its data inside the package | [Upgrade notes for 0.9.14](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-14) |
| `[startup] Cannot create …` or `… is a file, not a folder`, exit code 78 | <kbd>Added in 0.9.14</kbd> The data or upload folder cannot be created, for example its drive is missing | Make the drive or folder available. [Waiting for TEMP and the data drive](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-wait) |
| `No systemd user session here`, `Could not enable lingering`, the relay is gone after a reboot | No systemd user session, or lingering is off | [Start at login](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#troubleshooting) |
| WSL: the Windows browser shows another page or refuses the token | Windows holds the port | `oar setup --port <port>`. [If it does not start](https://github.com/oar-sh/oar/wiki/First-run#troubleshooting) |
| Under the service a tool or `node` is not found in sessions | The service keeps the `PATH` from when it was installed | [Start at login](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#troubleshooting) |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | <kbd>Added in 0.9.15</kbd> A Startup entry, boot task or launcher made or edited by hand stands in the way of the switch | Remove it yourself, or run the switch with `--replace`, which keeps a copy. [Entries OAR did not make](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-hand-made) |
| `Nothing changed: the boot task could not be read (…)` (Windows) | <kbd>Added in 0.9.15</kbd> The task is there but OAR cannot read it, often *Access is denied* because it stores another account's password | Look at it in Task Scheduler as an administrator. [Entries OAR did not make](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-hand-made) |
| `oar uninstall` stops with `Not done: …` | <kbd>Added in 0.9.15</kbd> A step failed: the relay did not stop, an administrator prompt was declined, a folder could not be deleted | Sort out the line before it, then run the same command again. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/The-oar-command#uninstall) |
| A hidden `.oar-*` folder is left beside the removed package | <kbd>Added in 0.9.15</kbd> A session worker still ran from the package while npm removed it | Delete the folder once those programs have ended, at the latest after a reboot. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/The-oar-command#uninstall) |

<a id="reaching"></a>

### Signing in and reaching the relay

| What you see | Usual cause | Fix |
|---|---|---|
| *Invalid token* in the sign-in box | An old or wrong token | Use the token from your password manager. <kbd>Added in 0.9.27</kbd> `oar url` no longer prints it. [If you lose the token](https://github.com/oar-sh/oar/wiki/First-run#lost-token) |
| `oar url` prints no `?token=` link | <kbd>Added in 0.9.27</kbd> The relay keeps only the token's hash | Sign in with the token from your password manager, or use `oar url --sign-in`. [`oar url`](https://github.com/oar-sh/oar/wiki/The-oar-command#url) |
| No browser is signed in and the token is lost, or was never shown (the relay was set up without a terminal) | <kbd>Added in 0.9.27</kbd> Nothing prints a token without a terminal, on purpose | To sign one browser in without the token, run `oar url --sign-in` in a terminal on the relay host while the relay runs. To make a new token instead, run `oar setup --new-token` there and type `NEW`: it shows a new token once and restarts the relay. [The relay token](https://github.com/oar-sh/oar/wiki/Security#relay-token) |
| `oar url --sign-in` prints no link | <kbd>Added in 0.9.27</kbd> It says why: no terminal, `OAR_AGENT_TOKEN` set (an agent's shell), the relay not running or on its earlier settings, more than 3 links in 10 minutes, or a relay that is older or reached through a proxy | Use a terminal of your own, `oar start` or `oar restart` as it says, or wait the minutes it names; otherwise use **Settings → Security → Sign in another device**. A link stops working once a newer one is made. [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/The-oar-command#sign-in) |
| The sign-in page says *This browser was signed out*, or a notification answer says *Signed out, open OAR* | <kbd>Added in 0.9.27</kbd> This browser's session ended: it was signed out in **Settings → Security**, went unused for 30 days, reached its 400 days, or was the least used of more than 50; or the site's data was cleared | Sign in again, with the token or a sign-in link. [Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions) |
| *Too many failed sign-in attempts. Try again in … seconds.* | Ten wrong tokens from this address within a minute | Wait for the minute to pass, then use the right token. Behind a proxy on another machine, set `trustProxy`, or all visitors share one lockout. [Protections on sign-in](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections) |
| A script gets `401` on API or file addresses that carry `?token=` | Since 0.9.11 `?token=` signs in the page only | Send `Authorization: Bearer <token>`. [Ways to present it](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#present) |
| Every device asks for the token again | Before 0.9.27, `oar setup --new-token` signed all devices out. <kbd>Added in 0.9.27</kbd> A new token signs no browser out | [If you lose the token](https://github.com/oar-sh/oar/wiki/First-run#lost-token) |
| After a new relay token, a script, a paired relay or a tab left open from 0.9.26 gets `401` | <kbd>Added in 0.9.27</kbd> The old token stops working at once | A script needs the new token, or better `OAR_AGENT_TOKEN`; a paired relay needs the new pairing link; an old tab needs a reload. [Generating a new relay token](https://github.com/oar-sh/oar/wiki/Security#rotate) |
| A banner says *The relay token was changed outside OAR* | <kbd>Added in 0.9.27</kbd> The token's hash differs from the copy in the database without an OAR rotation: an `authToken` put back into `config.json`, a changed `relay-secrets.json`, a database restored from a backup, or a return from 0.9.26 | Dismiss it if it was you; otherwise generate a new token and look at **Browsers signed in**. [The banner](https://github.com/oar-sh/oar/wiki/Security#banner) |
| The status dot is grey: *Web relay unreachable* | The relay is stopped, or the address is wrong | Run `oar status` on the relay's machine. [The status dot](https://github.com/oar-sh/oar/wiki/The-conversation-menu#dot) |
| A phone cannot open the address | Access is *this machine only* | `oar setup --lan`, or a tunnel. [From a phone](https://github.com/oar-sh/oar/wiki/First-run#phone) |
| The tunnel is off (`cloudflared is not installed`) or keeps reconnecting | `cloudflared` missing, token wrong, or the SSH login fails | [Cloudflare tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel#troubleshooting), [SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel#troubleshooting) |
| Messages stay queued and the queue is paused | The tunnel is set as `required` and is not connected | The same two sections |
| Behind Caddy or nginx the page reconnects forever, is blank under a prefix, or asks for the token again and again | The proxy blocks WebSockets, strips a prefix or needs more settings | [Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#troubleshooting) |
| Behind a proxy the page loads but nothing updates live, and the relay log says `Refused a handshake from origin` | The proxy rewrites the `Host` header | List the public origin in `allowedOrigins`. [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#allowedorigins) |
| Two relays on one host with different ports keep signing each other out | <kbd>Added in 0.9.27</kbd> A browser keeps one sign-in cookie per host, whatever the port | Reach each under its own host name, for example `localhost` for one and `127.0.0.1` for the other, or a tunnel each. [Sign in another device](https://github.com/oar-sh/oar/wiki/Security#another-device) |

<a id="security"></a>

### Agent tokens, browser sessions and keys <kbd>Added in 0.9.27</kbd>

The answers OAR 0.9.27 added. What each credential may do is on
[Security](https://github.com/oar-sh/oar/wiki/Security).

| Code or message | What it means | Fix |
|---|---|---|
| `403 AUTH_PERSON_REQUIRED`: *Only the person signed in to this relay can do this*, or *Only the person can answer questions; ask them in the relay UI* | An agent token (`OAR_AGENT_TOKEN`, or `oar agent-token`'s) called a route that is yours: answering or dismissing a card, a plan card, the Inbox, settings, pairings, push devices, shares, deleting a session, making or renaming groups, a restart now or a plain shutdown | Do it yourself in the web UI. An agent may queue a restart (`{ "restart": true, "reason": "…" }`) and move a session into an existing group; <kbd>Added in 0.9.34</kbd> through `relay_tool` it makes a new group only with your [leave](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups). [What agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens) |
| `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN* | A script on the relay host sent no token; the config holds none any more | Send `Authorization: Bearer $OAR_AGENT_TOKEN`; outside a session, use the token `oar agent-token` prints. [`oar agent-token`](https://github.com/oar-sh/oar/wiki/The-oar-command#agent-token) |
| `403 AUTH_SESSION_PROOF` | A request came with the session cookie but without the session's proof key. In the relay's own page: this browser's key is gone, its site data was cleared. From a page on another port of the relay host (an agent's preview or dev server) or a script that copied the cookie: the protection working | In the relay's page, sign in again. Give scripts `OAR_AGENT_TOKEN` instead of a cookie. [Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions) |
| `403 AUTH_FILE_CAPABILITY` | A file by path came with a wrong or expired `k`: a file link copied out of the page works for 10 minutes, in that browser only | Open the file from the page again. [Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions) |
| `403 FILE_PROTECTED` | The file is the relay's own: `relay-secrets.json`, the database or `config.json`, or a folder that holds one | By design, whatever the credential. [Files the relay never serves](https://github.com/oar-sh/oar/wiki/Security#protected-files) |
| `403 AUTH_COOKIE_UPGRADE` | A cookie from before 0.9.27 still holds the token. The page trades it for a session by itself | Nothing, in a browser. A tab left open from before the update needs one reload. `409 AUTH_UPGRADE_PENDING` is a second trade within 10 seconds, from another tab |
| `403 AUTH_CROSS_SITE` | A write came with the cookie from another page than the relay's own: a page on another port of the same host (an agent's preview, say), or another host of the same domain | Open the relay's own address. Behind a proxy that serves the relay under another origin, list it in [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#allowedorigins) |
| `403 AUTH_CONVERSATION_MISMATCH`, `403 AUTH_RELAY_TOOL_REQUIRED` | A session's agent token was used for another conversation, or to start a session past `relay_tool`'s `create_session`. <kbd>Added in 0.9.47</kbd> Also a direct `POST /api/message` with an agent token, or a change to a session that is not the agent's own or one it started | Agents act for their own session; new sessions go through `create_session`, where your **Allow** applies. Prompts go through `relay_tool` `send`; for your own scripts, see [Prompts from agents and scripts](https://github.com/oar-sh/oar/wiki/Security#prompts) |
| `409 HOST_SCRIPT_SEND_CHANGE`, `409 HOST_SCRIPT_SEND_ARCHIVED` | <kbd>Added in 0.9.47</kbd> A direct prompt from a host script named a model, effort, mode, provider, billing or image option other than the session's, or went to an archived session | Send the prompt without those fields, or change the session in the web UI first. [Direct prompts from host scripts](https://github.com/oar-sh/oar/wiki/Security#prompts) |
| `REMOTE_RELAY_PEER_KEY_REQUIRED` | On the relay that refused: a request claimed to be a paired relay that signs in with a key, without that key. On the relay that was refused: it holds no key the other relay takes, and its row says **Re-add from link** | Paste the other relay's pairing link under **Settings → Relays → Add a relay**; the entry is updated in place, also after a **Revoke key** there. Or, on the other relay, **Renew key** on this relay's row. [Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#troubleshooting) |
| `REMOTE_RELAY_PEER_SCOPE` | A paired relay's key was used outside the routes relays call each other on: settings, files, pairing, a session's billing, answering a card or an ask | By design. Do it on the relay itself |
| `REMOTE_RELAY_ORIGIN_MISMATCH` | A paired relay's key claimed to be another relay; refused and counted on its row | An honest OAR never does this. Check what runs there, and **Revoke key** on its row if in doubt |
| `oar stop`, `oar stop --now`, `oar restart --now` or `oar uninstall` says *The relay refused: … is for you to do in the web UI* | The relay runs an earlier version, or the call passed a proxy or tunnel | Use **︙ → 🌄 Restart web relay**; under the systemd service `oar stop` and `--now` go through systemd. A plain `oar restart` waits for turns and works. [`oar stop`](https://github.com/oar-sh/oar/wiki/The-oar-command#stop) |
| *No terminal to ask on. To go ahead without the question, run: … --yes* | `oar stop --now`, `oar restart --now` and `oar uninstall` ask first, and need `--yes` without a terminal | Answer `y` on a terminal, or add `--yes` in a script. [`oar stop`](https://github.com/oar-sh/oar/wiki/The-oar-command#stop) |

<a id="provider"></a>

### A conversation does not start or the agent does not answer

Each provider page ends with the failures that provider can produce. A failed
reply usually names its cause and often carries a button that fixes it.

| Provider | Typical failures | Fix |
|---|---|---|
| GitHub Copilot | <kbd>Added in 0.9.28</kbd> *Copilot SDK not found* (also for OpenAI and OpenAI Image chats), installing the CLI from Settings fails its checksum check, the runtime could not authenticate, no AI credits left, <kbd>Added in 0.9.30</kbd> *Copilot is switched off on this relay* | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#troubleshooting) |
| OpenAI | `OpenAI API key is not configured`, model discovery failed, `OpenAI image API failed (401)` | [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#troubleshooting) |
| Claude | Missing from **New Chat**, `Not logged in`, a reply that points at billing, <kbd>Added in 0.9.18</kbd> `relay.subscription-key-source` | [Claude](https://github.com/oar-sh/oar/wiki/Claude#troubleshooting) |
| Claude API | <kbd>Added in 0.9.18</kbd> The key is outside a workspace (HTTP 400), the [monthly cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap) is reached (`relay.claude-api-cap-reached`, or New Chat offers **Start on subscription**), the key is not accepted (`relay.claude-api-key`), the account's credit or spend limit (`relay.claude-api-credit`, `relay.claude-api-spend-limit`), the card shows `no price known` for a model | [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#troubleshooting), [Errors](https://github.com/oar-sh/oar/wiki/Claude-API#errors) |
| Claude Cloud | The login expired, GitHub is not connected, no cloud environment | [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#troubleshooting) |
| Cursor | `Cursor API key is not configured`, `Cursor model "…" is not available` | [Cursor](https://github.com/oar-sh/oar/wiki/Cursor#troubleshooting) |
| Grok | `Grok CLI was not found on PATH`, `Grok authentication failed` | [Grok](https://github.com/oar-sh/oar/wiki/Grok#troubleshooting) |
| DeepSeek | <kbd>Added in 0.9.17</kbd> The balance is used up (`relay.deepseek-balance`), the key is not accepted (`relay.deepseek-api-key`), too many requests at once (`relay.deepseek-rate-limit`); other failures print as `relay.deepseek-…`, for example `relay.deepseek-api-error` | [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#troubleshooting), [Errors](https://github.com/oar-sh/oar/wiki/DeepSeek#errors) |

| What you see | Usual cause | Fix |
|---|---|---|
| A Copilot, OpenAI or OpenAI Image chat fails with *Copilot SDK not found. Install the GitHub Copilot CLI and run it once …* | <kbd>Added in 0.9.28</kbd> The relay found no Copilot CLI runtime in the folders the message lists | **Install** or **Update** in **Settings → Providers → Copilot**, which also runs the CLI once, or install it with npm and run `copilot --version`. Send again; no relay restart is needed. [How OAR finds the CLI](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#finding) |
| **Install** of the Copilot CLI fails with *did not check the download against its checksum file* or *neither sha256sum nor shasum is installed* | <kbd>Added in 0.9.28</kbd> The relay installs only a download GitHub's script checked | Install `sha256sum` or `shasum` on the relay host, or try again later. An earlier `copilot` stays. [Installing the CLI from Settings](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install) |
| A provider is missing from **New Chat** | It is switched off, or has no key or login. <kbd>Added in 0.9.30</kbd> A new relay starts with Copilot off when the Copilot CLI was not installed, or had not run once, at its first start | The provider's page above; [A provider that is switched off](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#switched-off), [Switching Copilot on and off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch) |
| <kbd>Added in 0.9.30</kbd> A Copilot chat says *Copilot is switched off on this relay* | Copilot's switch is off. <kbd>Added in 0.9.31</kbd> On a relay in use, also when the database update that keeps it on failed at this start (the relay's log says *migration 0043 failed*; the next start retries it) | Switch it on in **Settings → Providers → Copilot** and send the message again. [Switching Copilot on and off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch) |
| **Set up a provider** on the first screen | No provider is ready | [The first look](https://github.com/oar-sh/oar/wiki/First-run#first-look) |
| <kbd>Added in 0.9.21</kbd> The mode, model and effort dropdowns or the billing toggle are gone from the composer | They moved into the composer's chat settings | **⚙** or the label above the message box. [Chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) |
| A header button such as **🔍** or **📍** is missing | The header has no room for it | It is in the **︙** menu. [The icon buttons](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons) |
| The model list is old or wrong | Discovery has to run again | **[🤗 Select Models](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models) → Refresh**; per provider on its page above |
| No usage line under a reply | Only Copilot turns record plan usage | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#troubleshooting) |
| A **Check Usage** card shows **Error**, **Unavailable** or only estimates | The live read failed; the card falls back to what it has | [Refresh and how fresh the numbers are](https://github.com/oar-sh/oar/wiki/Check-Usage#refresh) |

<a id="agent-sdks"></a>

### Agent SDKs <kbd>Added in 0.9.24</kbd>

Claude, Claude API, DeepSeek and Cursor chats run on an agent SDK that the
relay downloads from npm; see [Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks).
Each SDK's row is on its tab in **Settings → Providers**, with its
**Install log**.

| What you see | Usual cause | Fix |
|---|---|---|
| A chat shows `⏳ Installing the Claude Agent SDK on the relay host, once for this version.`, or the Cursor SDK, for a long time | The relay downloads the SDK once per version, before the chat's first turn: about 370 MB for Claude, 40–50 MB for Cursor | Wait. The chat stays usable, and your message is delivered when the install ends. *Installing by another OAR process* means another relay, or `oar sdk install`, on the same SDK folder is at it, and this relay waits for it |
| The **Install log** grows slowly | A slow link | Nothing to do while it moves: only 5 minutes without progress stop the install, as a network failure that is tried again after 1, 5 and 15 minutes. An install takes at most 2 hours, which needs about 0.4 Mbit/s for the Claude SDK. On a slower link, point npm at a registry mirror closer to the host (`npm config set registry …`), or run the install while the link is faster; `oar sdk install` uses the same limits |
| *Install failed* with `No connection to the npm registry. OAR needs it once per SDK version.` | The relay host could not reach the npm registry | The relay tries again by itself after 1, 5 and 15 minutes, and at its next start. Press **Retry** once the host is online. npm's registry, proxy and `cafile` settings apply |
| *Install failed* with `The proxy asks for a login: set it in your npm config (npm config set proxy …).` | The proxy wants credentials, `E407` | Put the proxy with its login into the npm config of the relay's user, `proxy` and `https-proxy`, then press **Retry** |
| *Install failed* with `The disk is full.` | `ENOSPC` | The Claude Agent SDK needs about 370 MB in the SDK folder, plus room in npm's cache. Free space, or move the folder with `OAR_SDK_DIR` and restart the relay, then press **Retry** |
| *Install failed* with `npm's cache holds a damaged copy: run npm cache verify, then try again.` | `EINTEGRITY` | Run `npm cache verify` as the relay's user on the relay host, then press **Retry** |
| *Install failed* with `npm installed … without …; check the npm config for omit, os or cpu settings.` | Your npm config leaves out the vendor's platform package, which holds the SDK's binary: `omit=optional`, or an `os` or `cpu` setting for another platform | Check with `npm config get omit`, `npm config get os` and `npm config get cpu`, remove the setting from your `.npmrc`, then press **Retry** |
| `The SDK folder … is a network path; set OAR_SDK_DIR to a local folder.`, or `… is longer than 120 characters` | Both limits apply on Windows only | Set `OAR_SDK_DIR` in the relay's environment to a short folder on a local disk and restart the relay |
| *Not available on this platform*, or a chat's note says `… is not available on this platform` | The vendor publishes no build for the relay host. It is not retried | The Cursor SDK has none for Windows on arm64; neither SDK has one for Android under Termux, 32-bit ARM or FreeBSD. On Android, run OAR in a Debian inside Termux, which counts as Linux arm64. See [Platforms](https://github.com/oar-sh/oar/wiki/Install#agent-sdks-platforms) |
| A chat's note says `The worker for this conversation could not be started` and names an SDK that could not be installed | The provider's SDK failed to install; the cause follows in the note | Fix it as in the rows above and press **Retry** in the SDK's row. The message stays queued: when that **Retry**, or the automatic retry, installs the SDK, it is delivered |
| An SDK install or update fails with `ENOENT` on a relay of 0.9.26 or older that kept running after `npm i -g @oar-sh/oar` | <kbd>Added in 0.9.27</kbd> The new package ships the SDK pins under new names, and the old relay still looks for the old ones | Restart the relay. [Upgrade notes](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-27) |
| **Reinstall** says `Reinstall failed: <reason>. <folder> stays in use.`, or `oar sdk install … --reinstall` exits 1 with *the reinstall failed* | <kbd>Added in 0.9.27</kbd> npm failed; the SDK that was installed stays in use | Fix the cause as in the rows above, then reinstall again. Before 0.9.27 the failure was reported as ready |
| **Reinstall** on Windows says `The folder … is in use; stop the sessions that use it, then try again.` | Running Claude or Cursor sessions hold files of the installed SDK open | The relay tries for about 30 seconds. Wait until those sessions are idle, or stop them with **☠️ Kill session**, then press **Reinstall** again |

<a id="turns"></a>

### A turn is stuck, fails or restarts

| What you see | Usual cause | Fix |
|---|---|---|
| The banner `CLI is offline` | No worker has reported in | [When the agent is not reachable](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#offline) |
| A long turn goes back to the queue and starts again | **Max turn duration** (60 minutes by default) or the inactivity window (10 minutes) ran out | Raise or clear **Max turn duration** in **Settings → General**. [When a turn is stuck](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck) |
| `System note: the … runtime sent nothing for Ns ...` | The silence watch of Copilot, Cursor or Grok ended the turn, <kbd>Added in 0.9.32</kbd> or of Claude, Claude API or DeepSeek (`relay.claude-turn-stalled`, `relay.claude-api-turn-stalled`, `relay.deepseek-turn-stalled`), for example after a request that never connected when the computer woke from sleep | Send the message again. On Claude the session continues, on a newly started Claude Code when the note says it was stopped; messages you had steered into that turn run by themselves, or show as stopped with **Resend** when Claude Code ended the turn but still runs the session's background tasks. [When a turn is stuck](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck) |
| `Relay timeout after 5 attempts` or `Relay recovery limit reached` | The turn was requeued until the attempts ran out | [When a turn fails](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#failed) |
| A conversation seems wedged; **Stop** does nothing | The worker hangs. <kbd>Added in 0.9.32</kbd> On Claude, Claude API and DeepSeek the relay stops Claude Code itself a minute after a **Stop** it ignored | **☠️ Kill session**, then send the message again. [Kill session](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#kill) |
| Messages stay pending | A restart is queued and holds new messages, or another relay uses the database | [The restart waits](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#queued), [One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock) |
| New messages stay queued and a banner says *Relay restart queued — waiting for N sessions* | A restart is queued and waits for the running turns of the sessions it links; until then no message is handed to a session | Wait, or press **Restart now** or **Cancel restart** in the banner. After **Ask after a queued relay restart has waited** (30 minutes by default) the banner asks instead of waiting on. [The restart waits](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#queued) |
| Messages to one conversation stay queued after a relay restart | Its worker has not reconnected yet. It retries by itself, at most 8 seconds apart, and since 0.9.13 also when its connect hangs | Its `worker-<session>.log` has a `worker ws disconnected` line per failed attempt (the first three, then one a minute) that says why. **☠️ Kill session** starts a new worker. [When the agent is not reachable](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#offline) |
| After a relay restart a session stopped mid-turn and did nothing more | Its turn could not run again: the agent had already taken the message | Send a short "carry on", or switch on **After a relay restart, tell interrupted sessions to carry on** in **Settings → Relays**. A **relay** row that says the relay restarted is that note. [Telling an interrupted session to carry on](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#carry-on) |
| A send fails with *This conversation's model "…" is no longer available. Choose a model and send again.* | The send named no model, and the Copilot model the conversation was set to has left the catalog. Since 0.9.13 the relay no longer switches to another model by itself | Pick a model in the composer and send again. [Models and reasoning](https://github.com/oar-sh/oar/wiki/Models-and-reasoning) |
| A scheduled or relay-event turn fails with *This conversation has no model of its own, so this turn did not run. Choose a model in ⚙ and send the message again.* | <kbd>Added in 0.9.43</kbd> The message named no model, and neither the chat nor its earlier messages have one. Copilot chats from before 0.9.43 can be such chats | Open the chat, choose its model in ⚙ and send again. [Upgrade notes for 0.9.43](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-43) |
| A script or agent gets `MODEL_REQUIRED` when it starts a chat | <kbd>Added in 0.9.43</kbd> A new chat starts only on a model it names | Name one of the models the refusal lists. [When an agent starts a session](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#agents) |
| **Restart web relay** or **Empty queue** shows an error | The relay refused the request and names its reason, or did not answer | [Restart web relay](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart), [Empty queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#empty) |
| A variable set for the relay has no effect on the agents | Under tmux only a fixed list of variables reaches them | [Which variables reach the agents](https://github.com/oar-sh/oar/wiki/Environment-variables#workers) |
| A chat says *⚠️ The relay could not stop this chat's old worker (pid …)* | <kbd>Added in 0.9.27</kbd> After an update the relay failed three times to stop the old worker | Stop that process by hand. [When the old worker does not stop](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle-stuck) |
| A reply stopped with a *Paused* note | A usage limit | [When a usage limit is reached](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) |
| A background agent or shell stopped on its own | It reached the **Background task timeout** (4 hours by default) | [Background task timeout](https://github.com/oar-sh/oar/wiki/Background-tasks#timeout) |
| A task row says `no output for N min` in amber | The command has written nothing for longer than **Mark a background task as quiet after** (10 minutes by default) | Open its console to see the last lines. Some steps are silent for long; raise the setting, or **Stop** the task if it hangs. [Quiet tasks](https://github.com/oar-sh/oar/wiki/Background-tasks#quiet) |
| A command's console says *This session did not report an output file for this task.* | A session whose agent started before the update to 0.9.12, or a shell without **Stop** on Copilot | For the second, **☠️ Kill session** on an idle session; the next commands have a console. [By provider](https://github.com/oar-sh/oar/wiki/Background-tasks#by-provider) |
| A console says *This task's output is no longer available.* | The task ended more than an hour ago, or it ran before the update to 0.9.13 and the relay restarted since | [Finished commands](https://github.com/oar-sh/oar/wiki/Background-tasks#finished), [After a relay restart](https://github.com/oar-sh/oar/wiki/Background-tasks#restart) |
| A console stops at *Output stops here: this command pipes into tail* | A command piped into `tail` writes nothing until it ends; the output arrives then | To follow such a run live, have it log to a file (`> run.log 2>&1`) and follow that file. [Commands piped into tail](https://github.com/oar-sh/oar/wiki/Background-tasks#tail) |
| After a relay restart a console says it is waiting for its worker, without **Stop** | The relay kept the command's output, but only its worker can say whether it still runs | Wait a few seconds. A command whose worker did not come back is marked finished after about a minute and a half. [After a relay restart](https://github.com/oar-sh/oar/wiki/Background-tasks#restart) |
| Switching back to a long conversation does not bring back all the older messages you had loaded | Only **Messages kept per conversation for switching back** (200 by default) are kept around your place, for the last eight conversations | Raise it in **Settings → General**. [Reload, switching, rotating](https://github.com/oar-sh/oar/wiki/Reading-the-transcript#position) |
| A conversation will not delete or archive | A turn or a background task still runs | [Delete](https://github.com/oar-sh/oar/wiki/The-conversation-list#delete) |
| *Couldn't stop this conversation's session, so it was not archived*, or *… so nothing was deleted* | A process of the conversation's worker still ran after the relay had stopped it. <kbd>Added in 0.9.26</kbd> A worker that has already ended no longer causes this | Try again in a moment; if it keeps failing, end that process yourself. [When the session will not stop](https://github.com/oar-sh/oar/wiki/The-conversation-list#stop-failed) |
| A failed reply shows a button | The relay knows the fix | [Buttons on a failed reply](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#failed-buttons) |
| The relay stopped or restarted, and its log says *JavaScript heap out of memory* | <kbd>Added in 0.9.19</kbd> The relay's memory reached its heap limit | The relay starts again by itself. [The relay ran out of memory](#out-of-memory) |

<a id="questions"></a>

### Questions and approvals

| What you see | Usual cause | Fix |
|---|---|---|
| The agent waits and nothing happens | A question or approval card is open, perhaps on another device. A turn that waits on a card is never treated as stuck | Answer the card, or press **Stop**. [While a card is open](https://github.com/oar-sh/oar/wiki/Question-cards#waiting) |
| An approval card does not take your typed answer | Typed text is not a way to say yes | Use **Allow** or **Deny**. [Approval cards](https://github.com/oar-sh/oar/wiki/Question-cards#approvals) |
| The card disappeared and the agent went on | Nobody answered in 8 hours, or **Stop** closed it | [While a card is open](https://github.com/oar-sh/oar/wiki/Question-cards#waiting) |
| The send button reads [**Queue**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#held) | A card is open; the message goes in after you answer | [While a card is open](https://github.com/oar-sh/oar/wiki/Question-cards#waiting) |
| `You are offline. Answer queued` | No connection when you answered | [Answering from somewhere else](https://github.com/oar-sh/oar/wiki/Question-cards#elsewhere) |
| A Claude session waits on a **Safety check** for a file such as `.bashrc`, `.npmrc`, or one under `.git/` or `.claude/`, even in *autopilot* | <kbd>Added in 0.9.27</kbd> Claude Code marks the file as sensitive, and only you approve such an edit, once | Check the file and the change, then **Allow once** or **Deny**. A change over 8,000 characters is refused without a card. [Edits to sensitive files](https://github.com/oar-sh/oar/wiki/Question-cards#sensitive-files) |
| A Grok agent asks a question and no card appears | Grok has no [cards](https://github.com/oar-sh/oar/wiki/ask_user#by-provider) | Answer in the composer. [Grok](https://github.com/oar-sh/oar/wiki/Grok#troubleshooting) |
| An answer button is missing in a notification | The question has no choices, or they are too long | [Notifications](https://github.com/oar-sh/oar/wiki/Push-notifications#troubleshooting) |

<a id="together"></a>

### Agents working with other sessions and relays

| What you see | Usual cause | Fix |
|---|---|---|
| The agent has no [tool for sessions](https://github.com/oar-sh/oar/wiki/relay_tool#setup), or reports `REMOTE_RELAY_SESSION_LIMIT`, `REMOTE_RELAY_NESTED_SESSION` or `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | The switch is off, or a limit applies | [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#troubleshooting) |
| `REMOTE_RELAY_LOCKED` | You have not mentioned the relay in this conversation | [Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#troubleshooting) |
| A relay shows **Offline** or **Token not accepted** | The other relay is down, its token changed, or <kbd>Added in 0.9.27</kbd> it no longer takes the key it gave this relay | [Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#troubleshooting) |
| A paired relay's row says **Legacy token**, **Old version** or **Re-add from link**, or a prompt shows **claimed** | <kbd>Added in 0.9.27</kbd> That relay has no confirmed key here, or refuses this relay's | Update both to 0.9.27 or later and use **Re-pair**. [Keys of their own](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#keys) |
| An agent's `answer_question` is refused | <kbd>Added in 0.9.27</kbd> Only you answer questions | Answer it in its session or the Inbox. [What agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens) |
| Another relay's agents cannot send prompts here (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** is off | [Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#troubleshooting) |
| Watching a session on a paired relay says it needs an update | The other relay runs an older OAR | [Sessions on a paired relay](https://github.com/oar-sh/oar/wiki/Watching-sessions#paired) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | The agent named a model the target relay does not list for the provider, for example `gpt-5-4` for `gpt-5.4` | The answer names the close matches and the valid ids. [Which models are accepted](https://github.com/oar-sh/oar/wiki/relay_tool#models) |
| A watching agent is no longer woken when a shell command ends | Since 0.9.13 the default events leave out shell commands that ended well; failures still wake it | Subscribe with `task_finished` in `events`. [The default events](https://github.com/oar-sh/oar/wiki/relay_tool#default-events) |
| Agents that work together stop on a **Loop guard** card too often, or not at all | The [loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard) asks after 30 prompts without a message from you | <kbd>Added in 0.9.28</kbd> Change the number under **Settings → Relays → Agent sessions → Loop guard**, or answer **Allow for this session**; **Revoke** there undoes that |
| A watching agent gets a `late_reply` event instead of a `turn_end` | <kbd>Added in 0.9.28</kbd> It prompted that session without waiting for the reply, or its wait ran out | Nothing: the late reply carries the whole reply. [Late replies](https://github.com/oar-sh/oar/wiki/Watching-sessions#late-replies) |
| Any other `REMOTE_…` code | | [Errors](https://github.com/oar-sh/oar/wiki/relay_tool#errors) |

<a id="files"></a>

### Files, previews and sharing

| What you see | Usual cause | Fix |
|---|---|---|
| *File not found* when a path in a reply is clicked | An absolute path outside the workspace is read as a workspace path | [Where a link in a reply leads](https://github.com/oar-sh/oar/wiki/The-file-viewer#links), [What the viewer can open](https://github.com/oar-sh/oar/wiki/The-file-viewer#access) |
| A file link fails or a file will not open | The file is outside what the viewer may read | [What the viewer can open](https://github.com/oar-sh/oar/wiki/The-file-viewer#access) |
| A file link copied out of the page stops working | <kbd>Added in 0.9.27</kbd> A file by path opens with a file capability that lasts 10 minutes, in this browser only | Open it from the page again. [Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions) |
| A folder in the file browser opens empty | The relay cannot read it | [Limits](https://github.com/oar-sh/oar/wiki/The-file-browser#limits) |
| The agent should commit, undo or push, but **Git changes** has no button | That view only shows changes | [What it does not do](https://github.com/oar-sh/oar/wiki/Git-changes#limits) |
| A [preview](https://github.com/oar-sh/oar/wiki/preview) link does not open, shows `No such preview` or `Preview upstream unreachable`, or the page is blank | The lane is off, the dev server stopped, or the app writes absolute paths | [Previews](https://github.com/oar-sh/oar/wiki/Previews#troubleshooting) |
| `Preview lane is disabled` or `Preview lane failed its startup checks` | The lane is off or a check failed | [When the lane refuses to start](https://github.com/oar-sh/oar/wiki/Previews#interlocks) |
| `Too many live previews (max 8, set in Settings → Previews)` or `No new previews` | The limit, or a limit of 0 | [Previews](https://github.com/oar-sh/oar/wiki/Previews#troubleshooting) |
| A shared link asks the viewer to sign in, shows an old state, or cannot be opened by anyone else | Cloudflare Access, a cache rule, or a relay that listens on this machine only | [Reaching the relay](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#reach) |
| A shared link answers `404` | Sharing was stopped, the link renewed, or the conversation deleted | **Settings → Sharing** lists the links that work. [Your shared links](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#manage) |
| A path still shows in a shared view | A relative path, or one in a picture | [Paths and file names](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#paths) |
| A preview shows as not served in **Settings → Previews** | The relay could not check it at its start | It is checked again every 15 seconds. [Previews after a restart](https://github.com/oar-sh/oar/wiki/Previews#restart) |

<a id="devices"></a>

### Notifications and the installed app

| What you see | Usual cause | Fix |
|---|---|---|
| The notification switch is greyed out | The page is not on HTTPS or `localhost` | [Notifications](https://github.com/oar-sh/oar/wiki/Push-notifications#troubleshooting) |
| Notifications stopped, or arrive on one device only | Blocked in the browser, disabled device, or another device has OAR open in front | [Notifications](https://github.com/oar-sh/oar/wiki/Push-notifications#troubleshooting) |
| The browser offers no install | The relay is not on HTTPS or `localhost` | [What it needs](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#needs) |
| The app shows **Enter your access token to connect** | No valid sign-in in the app | [Signing in inside the app](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#sign-in) |
| **Suspend host** is missing or does nothing | Its setting is off, the relay is not on Windows, or something still runs | [Suspend host](https://github.com/oar-sh/oar/wiki/Suspending-the-host#troubleshooting) |

<a id="updates"></a>

### Updates

| What you see | Usual cause | Fix |
|---|---|---|
| **Update** is missing, or the check finds nothing | A git checkout, a dismissed version, or no newer version known | [If it does not work](https://github.com/oar-sh/oar/wiki/Updating-OAR#troubleshooting) |
| **Check for updates** is greyed out | `OAR_NO_UPDATE_CHECK` is set on the relay | [If it does not work](https://github.com/oar-sh/oar/wiki/Updating-OAR#troubleshooting) |
| `oar update` exits 1 with `Could not fetch …` or points to `--to` | The manifest cannot be fetched, or the check is switched off | `oar update --to X.Y.Z` still works. [If it does not work](https://github.com/oar-sh/oar/wiki/Updating-OAR#troubleshooting) |
| `oar update --to=0.9.2` installs the newest release | `--to=` is ignored | Write `--to 0.9.2` with a space. [`oar update`](https://github.com/oar-sh/oar/wiki/The-oar-command#update) |
| An update fails with `EACCES` | npm cannot write to the package's folder | [If it does not work](https://github.com/oar-sh/oar/wiki/Updating-OAR#troubleshooting) |
| The old version still runs after an update | The restart waits for running turns, or the update did not apply | [The restart waits](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#queued), [If it does not work](https://github.com/oar-sh/oar/wiki/Updating-OAR#troubleshooting) |
| The installed app shows an old page | It switches to the new version when it starts | [Updates](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#updates) |
| After the update to 0.9.27 a banner asks you to stop and start the relay once | <kbd>Added in 0.9.27</kbd> A relay without the systemd service still runs under a process that holds the old token on its command line | `oar stop`, then `oar start`; on Windows you can also sign out and in again. See [Upgrade notes](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-27) |
| After going back to 0.9.26 or earlier, the relay answers `401` | That version reads its token from `config.json`, which holds none | Run `oar setup --new-token` there. [Going back to 0.9.26](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-26) |
| After going back to 0.9.26 or earlier, paired relays show *unauthorized* | That version cannot use keys, and this one stored its pairings so that the older one sends a placeholder instead of its relay token | Remove each paired relay in **Settings → Relays** and pair it again. Remove them before you go back. [Going back to 0.9.26](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-26) |
| **Settings → Features** says *Failed to load feature flags from the relay.*, or changing **Copilot engine** says *Failed to update Copilot settings* | <kbd>Added in 0.9.28</kbd> The page was loaded before the update; both are gone | Reload the page. [Upgrade notes for 0.9.28](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-28) |
| After the update to 0.9.28 a queued message never runs | <kbd>Added in 0.9.28</kbd> An earlier version parked it during a session restart, and nothing releases it | Cancel it in the conversation and send it again. [Upgrade notes for 0.9.28](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-28) |
| **ℹ️ About OAR** says *Workers: N, M on an older build* | <kbd>Added in 0.9.21</kbd> Normal for a while: the relay replaces them once their sessions are idle, usually some 10 minutes after the last turn; <kbd>Added in 0.9.48</kbd> a busy session's a few seconds after a turn ends | Nothing to do. A count that stays for much longer: [Workers after an update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle) |

<a id="storage-hold"></a>

## Relay on hold <kbd>Added in 0.9.46</kbd>

When the disk that holds the relay's database is nearly full (under 512 MB
free), or a database write fails because the disk is full or cannot be
written (`SQLITE_FULL`, `SQLITE_IOERR`, `SQLITE_CANTOPEN`), the relay goes on
hold instead of failing writes one by one or crash-looping. Every page shows
a red bar: *Relay on hold: <cause>. Nothing new is accepted; reading works.*

<a href="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/storage-hold-bar.png?v=0.9.46"><img src="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46" alt="OAR with a conversation open and the red bar across the top: Relay on hold: the disk with the database has 300 MB free. Nothing new is accepted; reading works. With the button Check now and resume"></picture></a>

- **What it means.** New prompts, new sessions, uploads, schedules, pipeline
  runs, and agents' `send`, `create_session`, `ask` and `subscribe` are
  refused (HTTP 503 `RELAY_STORAGE_HOLD`); the queue hands out nothing.
  Reading works: conversations, the Inbox, `/api/status`, `oar status`. Open
  cards can be answered, and turns that were already running go on. Nothing
  is failed or sent twice: what waited is picked up when the relay resumes.
  One push notification says the relay is on hold (at most one every 15
  minutes) and one that it resumed.
- **Free space.** Make room on the disk of the data folder: old files of your
  own, backups you no longer need (keep the newest), large uploads. SQLite's
  temporary files are in `tmp/` inside the data folder, not in the system's
  temp folder, so a full or small system temp folder does not cause a hold,
  and only this disk needs room. See
  [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders).
- **Resume.** The relay checks by itself every 30 seconds and resumes after
  two good test writes in a row, once at least 1 GB is free. **Check now and
  resume** in the red bar runs one test write at once and resumes when it
  passes; if not, it says why (for example how much space is free). A short
  green *Relay resumed* note follows.
- **Agents.** `relay_info` and `list_relays` show `storageHold` for a relay,
  and an agent that subscribed to the `storage_hold` event is told when the
  relay goes on hold and when it resumes (on a paired relay at once; on the
  held relay itself when it resumes).

<a id="another-oar"></a>

## Another oar on this machine <kbd>Added in 0.9.46</kbd>

An `oar` from an older install (a global `npm install -g` of an earlier
version, an old checkout, a Windows `oar.cmd` that `PATH` finds first) can
still be called on a machine whose relay runs a newer version. Since 0.9.46
an `oar` checks its version first and says *CLI_VERSION_MISMATCH* with the
path of the `oar` that ran; older ones do not check, and a very old one
starts a relay for any command it does not know, `oar status` included.

1. Find every `oar` on `PATH`: `which -a oar` (Linux, macOS, WSL) or
   `where oar` (Windows). `oar --version` of each, or the path in the
   *CLI_VERSION_MISMATCH* line, tells them apart.
2. Keep the one that came with the relay, and remove the old global one:
   `npm uninstall -g @oar-sh/oar` with the Node.js of that install (its `npm`
   sits beside the old `oar`), or take the old checkout's link off `PATH`. Do
   not run the old `oar uninstall`: it would remove the autostart of the
   relay you keep.
3. Run `oar status` with the one left: it shows its version beside the
   relay's.

A newer `oar` beside an older running relay is the normal state right after
`npm install -g`: `oar restart` (or `oar update`) moves the relay to the new
version.

<a id="restore-backup"></a>

## Restore a database backup <kbd>Added in 0.9.20</kbd>

The relay's [backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) are in
`backups/` in the state folder, `server/backups/` in a git checkout, or in
`dbBackups.dir`; `oar doctor` lists them. Each is named after the version that
ran on the data, the one to go back to. A `pre-update-from-unknown` backup
holds the data of the version before the one in its name.

1. Stop the relay fully: `oar stop`, and the systemd service or autostart, so
   nothing starts it again.
2. Move the live database files out of the data folder into a folder of your
   own: `oar.db`, `oar.db-wal`, `oar.db-shm`, `copilot.db`, `copilot.db-wal`
   and `copilot.db-shm`, whichever are there.
3. Copy the backup into the data folder under the name the version you start
   runs on: `copilot.db` for a version before 0.9.20; for 0.9.20 and later the
   name the relay ran on, which `oar doctor` showed. The backup is one file: no
   `-wal` or `-shm` belongs to it.
4. Start the version the data is of: install it first if needed, with
   `oar update --to <version>` or that commit in a git checkout, then
   `oar start`.

<kbd>Added in 0.9.27</kbd> A restored database holds an older copy of the relay token's
hash. If the token was replaced with `oar setup --new-token`, or changed
outside OAR, after the backup was made, the next start shows *The relay token
was changed outside OAR*: expected after a restore you did yourself, so
dismiss it. The token in force is the one in `relay-secrets.json`.

The restored database names the old version as the last one that ran on it,
so a later start of a newer version backs it up again before its migrations.
Open a backup only read-only (`sqlite3 'file:<backup>?immutable=1'`): opening
it to write makes `-wal` and `-shm` files beside it and can change it.

<a id="out-of-memory"></a>

## The relay ran out of memory <kbd>Added in 0.9.19</kbd>

The relay starts with a fixed heap limit: 60 % of the machine's RAM, in 64 MB
steps, at least 2048 MB and at most 8192 MB, and never below Node.js's own default, but never above the memory there is. In a container with a memory limit, that limit counts instead of the RAM. On a machine with 4 GB that is about 2.3 GB. Each start logs the
limit and where it came from:

```text
[relay] heap limit 2368 MB (default: 60% of 3.9 GB RAM)
```

At start and every 10 minutes the log gets a line such as
`[relay] memory rss=812 heapUsed=640 heapLimit=2560`, and one extra
`[relay] memory high: …` line when the heap in use passes 80 % of the limit.
<kbd>Added in 0.9.43</kbd> The line adds external and array-buffer memory, the machine's
free and total memory, the longest event-loop delay and, on Windows, the
commit charge; while that charge is over 90 % of its limit, the line comes
every minute.

When the relay runs out of memory, it starts again by itself, as after any
crash: up to 2 times in a row, and the 3rd crash in a row stops it with exit
code 1, after which the Linux systemd service starts it again. A run of 10
minutes or more starts the count afresh. <kbd>Added in 0.9.20</kbd> The service starts it
after 2 seconds, then with longer waits up to 5 minutes, and never gives up
(systemd before 254: every 10 seconds); see [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux). Before 0.9.19 a relay that ran out of memory stayed down. After an update from an earlier version, the heap limit and this relaunch work only once `oar` itself has been stopped and started again ([Upgrade notes for 0.9.19](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-19)).

To set the limit yourself, put `heapLimitMb` (whole MB, at least 512) in
[`config.json`](https://github.com/oar-sh/oar/wiki/config.json#memory) and restart the relay. A
`--max-old-space-size` in `NODE_OPTIONS`, or on the `node` command line that
starts `server.js`, wins over `heapLimitMb`. Unlike `heapLimitMb`, a
`NODE_OPTIONS` set in a shell is lost when something else restarts the relay.

<a id="heap-snapshot"></a>

### The heap snapshot

When the heap nears its limit, Node.js writes one heap snapshot
(`Heap.<date>.<time>.<pid>.….heapsnapshot`) to the `diagnostics` folder in the
relay's data folder ([Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#contents)).
The relay creates that folder and logs its path at start; on Linux and macOS
only you can open it.

- **Disk:** a snapshot is about as large as the heap in use, so up to the
  limit. When the drive of the data folder has less than twice the heap limit
  free, the relay starts without a snapshot and logs why.
- **Memory:** writing it can take up to about twice the heap in use, and the
  relay does not answer while it writes. On a small machine writing it can
  fail or get the process ended; the relay then ends as it would have without
  it.
- **Reading it:** copy it off the machine, open it in Chrome DevTools
  (**Memory** → **Load**) and sort by *Retained size* to see what holds the
  memory. A snapshot from an earlier, healthy run shows what grew.

> [!WARNING]
> **A snapshot holds your secrets**
>
> A heap snapshot holds everything that was in the relay's memory, the access
> token and the provider API keys included. Never share one as it is, and
> delete it once it has been read: the relay never deletes snapshots.

<a id="report"></a>

## Reporting a problem

If nothing above helps, file an issue at
[github.com/oar-sh/oar/issues](https://github.com/oar-sh/oar/issues). Include:

- the output of `oar --version`;
- the output of `oar doctor`, and of `oar status`;
- what you did, what you expected and what happened, with the exact message;
- the relevant lines of the log that fits the problem ([Logs](#logs)), not the
  whole file.

> [!WARNING]
> **Remove secrets first**
>
> Before you post, remove access tokens (also the `?token=` part of an address),
> API keys and tunnel tokens, and replace personal paths, host names and
> account names. The issue is public.

---

<sub>This page mirrors <a href="https://oar.sh/docs/troubleshooting/">oar.sh/docs/troubleshooting/</a>. Changes made here are overwritten.</sub>
