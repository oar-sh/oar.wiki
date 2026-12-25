<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR does not update itself in the background. A relay can look for a newer
release, tell you in **Settings**, and install it when you press **Update**
or run [`oar update`](https://github.com/oar-sh/oar/wiki/The-oar-command#update). Nothing is installed without you, and the check that finds
a release is off until you switch it on.

<a id="check"></a>

## The update check

The check is off by default. A relay that has never been told otherwise sends
nothing to oar.sh.

1. Open [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings#general).
2. Turn on **Check for updates automatically**.

With it on, the relay asks oar.sh for the newest version about twice a day:
every 12 hours, give or take up to an hour so that many relays do not ask at
once. It also asks once when you turn the switch on and once each time the
relay starts with the switch on. Turning the switch off stops the asking.

The button **Check for updates** checks once, whatever the switch says. The line
next to it reads `Last checked <date and time>`, or `Never checked.`

<a id="request"></a>

### What the check asks for

The relay requests one file, the manifest `https://oar.sh/latest.json`: a plain
`GET` with an `Accept: application/json` header, and an `If-None-Match` header
holding the tag of the last answer once there is one, so that an unchanged
manifest costs no download. The request carries no version, token, account or
machine information. It waits at most 5 seconds. There is no other contact with
oar.sh. Installing an update talks to the npm registry, not to oar.sh.

The manifest has an entry per channel with the newest version, its release
date, a link to its release notes and a flag `critical`:

```json
{
  "schemaVersion": 1,
  "channels": {
    "stable": {
      "version": "0.9.26",
      "publishedAt": "2026-11-11T21:47:17.741Z",
      "notesUrl": "https://github.com/oar-sh/oar/releases/tag/v0.9.26",
      "minNode": "22.13",
      "critical": false
    }
  }
}
```

The relay reads the entry of its own channel (see [Channels](#channels)), or the
stable entry when its channel has none. `minNode` names the oldest Node.js the
release runs on; neither the relay nor the installers read it.

An automatic check that fails (no network, a timeout, a bad answer) says
nothing and tries again at the next interval. A click on **Check for updates**
that gets no usable answer shows the notice `Update check failed — the update
server could not be reached.` A manifest with another `schemaVersion` than 1
stops the checking until the relay restarts and adds ` The relay could not read
the update feed — try updating manually.` to the line next to the button.

<a id="found"></a>

### When a version is found

A newer version shows as a row under **Check for updates** in **Settings →
General**:

```text
OAR 0.9.19 available
```

with a **release notes** link, and the buttons **Update** and **Dismiss**.
There is no banner and no badge elsewhere, and with the check off nothing
shows, because no newer version is known. **Dismiss** hides that version until a
still newer one appears. A release marked `critical` reads `OAR 0.9.19
available — critical update`, cannot be dismissed, and still never installs by
itself. On a git checkout the row has no **Update** button; it says `This relay
runs from a git checkout — pull and restart to update.`

<a id="kill"></a>

### Turning the check off for good

Set `OAR_NO_UPDATE_CHECK=1` in the relay's [environment](https://github.com/oar-sh/oar/wiki/Environment-variables#relay). The relay then makes
no request at all, not even when you press **Check for updates**: the switch
and the button are disabled and a line says `Update checks are disabled by
OAR_NO_UPDATE_CHECK in this relay's environment.` `oar update` without
`--to` refuses as well. `OAR_UPDATE_MANIFEST_URL` points the relay and `oar
update` at another manifest. See
[Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables).

<a id="web"></a>

## Updating from the web UI

Press **Update** in **Settings → General**. It works on a global install, the
kind the installer and `npm install -g` make.

1. The relay runs `npm install -g @oar-sh/oar@<version>`, <kbd>Added in 0.9.24</kbd>
   without `--allow-scripts` and <kbd>Added in 0.9.33</kbd> with `--ignore-scripts`; see
   [npm 12 and install scripts](#allow-scripts). On macOS and Linux it
   uses the npm that sits beside the Node.js running the relay, and installs
   into the folder the package already sits in. That covers all three layouts
   of the [installer](https://github.com/oar-sh/oar/wiki/Install#unix-where): your own
   global npm folder, `~/.oar/npm` when your npm folder needed root, and
   `~/.oar/npm` with OAR's own Node.js. On Windows it runs `npm.cmd` from the
   `PATH`. npm gets 10 minutes. <kbd>Added in 0.9.20</kbd> Before npm runs, the
   **Update log** says whether the new version's first start will back up the
   database, and where, or why not: `[backup] The next start backs up the
   database (<size>) to <folder> before the new version's migrations.`
2. The status line reads `Updating to <version>…`, and an **Update log**
   folds out with npm's output. **Cancel update** stops npm.
3. <kbd>Added in 0.9.23</kbd> On Android under Termux, on 32-bit ARM and on FreeBSD, the
   relay then builds the SQLite binding in the new package, as
   [`oar build-native`](https://github.com/oar-sh/oar/wiki/The-oar-command#build-native) does, and
   its output goes to the **Update log**. Elsewhere there is nothing to
   build. <kbd>Added in 0.9.33</kbd> There, before npm runs, the relay checks for
   node-gyp, Python 3, make (`gmake` on FreeBSD) and a C++ compiler, and
   keeps a copy of the binding it runs on. When one is missing, nothing is
   installed: `Update failed: @oar-sh/oar@<version> was not installed: its
   SQLite binding could not be built here (<what is missing>). Install <what>,
   then update again. @oar-sh/oar@<running> keeps running, unchanged.` When
   the build fails anyway:
   - if the new version comes with the same better-sqlite3, it keeps the
     binding the relay runs on, and the update goes on;
   - otherwise the running version is installed again, with its binding:
     `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding
     did not build (<reason>), so @oar-sh/oar@<running> is installed again
     and keeps running.`;
   - only when that reinstall fails too does the update end in `… is
     installed, but its SQLite binding did not build …` and name
     `oar build-native`.

   Before 0.9.33 a failed build ended the update in that last error, with the
   new version installed and no binding.
4. When npm has finished, the line reads `npm finished — the relay restarts
   once the running turns finish.` The relay asks itself to restart. It waits
   for turns that are running; messages you send meanwhile wait in the queue
   and run after the restart. A banner on every connected device shows the
   wait, with **Restart now** and **Cancel restart**. <kbd>Added in 0.9.13</kbd> After
   **Ask after a queued relay restart has waited** (30 minutes by default) it
   asks whether to restart now, keep waiting or cancel. See
   [Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#queued).
5. The relay restarts and the page reconnects by itself. <kbd>Added in 0.9.20</kbd>
   Under the Linux systemd service the relay hands the restart to systemd,
   which starts the whole service with the new code; see
   [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#updates).

If npm fails, the line reads `Update failed: <reason>` and the log shows why.
The relay keeps running the old version.

> [!NOTE]
> **If you cancel the restart**
>
> **Cancel restart** in the banner stops only the restart. The new version is installed
> but the relay keeps running the old one, and the status line still reads `npm
> finished — the relay restarts once the running turns finish.` Restart the relay
> yourself to load it.

<a id="allow-scripts"></a>

### npm 12 and install scripts <kbd>Added in 0.9.23</kbd>

npm 12 runs no install script it was not told to allow. <kbd>Added in 0.9.24</kbd> No
package of 0.9.24 has one: koffi left with the Copilot SDK, and on Windows the
relay downloads it itself without scripts (see
[Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks-koffi)). The
**Update** button and `oar update` of 0.9.24 pass no `--allow-scripts`, and an
install with `strict-allow-scripts` has nothing left to allow.

The update from 0.9.23 to 0.9.24 runs 0.9.23's own update, which passes
`--allow-scripts=koffi`; the name changes nothing there. In 0.9.23 koffi,
which the Copilot SDK brought, was the one package with an install script,
and the update from 0.9.22 passed 0.9.22's longer list,
`--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`. An `allow-scripts` entry
in `.npmrc` does not change what those updates pass, because their own
`--allow-scripts` replaces it.

<kbd>Added in 0.9.33</kbd> The **Update** button and `oar update` install with
`--ignore-scripts`, so no install script runs during an update, whatever
`.npmrc` says. No package OAR installs has one. On Termux, 32-bit ARM and
FreeBSD the relay builds the SQLite binding itself afterwards, with the
node-gyp that comes with npm; it no longer downloads one with `npx`. Where
npm has none, install it once with `npm install -g --ignore-scripts
node-gyp`. The update into 0.9.33 is still run by 0.9.32's own update,
which passes no `--ignore-scripts`; see [0.9.33](#upgrade-0-9-33).

<kbd>Added in 0.9.34</kbd> The package carries an `npm-shrinkwrap.json`. With npm 11, an
update installs exactly the dependency tree the release was tested with,
dependencies of dependencies included. npm 12 ignores that file: OAR's own
dependencies are installed at their exact versions, and theirs at the newest
versions their ranges allow. See [npm](https://github.com/oar-sh/oar/wiki/Install#npm).

<a id="verify"></a>

### How the relay checks the result

Before it restarts, the relay writes down which version it tried to install.
On the next start it compares that with the version it runs. A match shows
`Updated to <version>.` A mismatch, for example because npm did not replace
the package, shows `Update to <version> did not apply.` with the end of the
npm log. A note older than 7 days is dropped without a message. **Dismiss** next
to the line clears it.

<a id="cli"></a>

## Updating from a terminal

```bash
oar update
```

It looks up the newest version of your channel in the manifest, installs it
with `npm install -g` (<kbd>Added in 0.9.33</kbd> `--ignore-scripts`), and asks a running relay to restart once its queue is
idle. It prints `Already up to date (<version>).` when there is nothing newer.
Options and exit codes are in
[`oar update`](https://github.com/oar-sh/oar/wiki/The-oar-command#update).

To install one exact version, also an older one, name it with a space after
the flag:

```bash
oar update --to 0.9.9
```

`--to` reads the npm registry and skips the manifest, so it works with
`OAR_NO_UPDATE_CHECK=1` too. Write `--to 0.9.9`, not `--to=0.9.9`: the second
form is ignored and installs the newest release of your channel.

The installer is another way. It installs the package again, so running it
again updates; see [Install](https://github.com/oar-sh/oar/wiki/Install#unix-again).

<kbd>Added in 0.9.23</kbd> On Termux, 32-bit ARM and FreeBSD, `oar update` builds the SQLite
binding after npm, before it asks the relay to restart. <kbd>Added in 0.9.33</kbd> It
first checks for the build tools as the **Update** button does; when one is
missing it prints `Not updated to <version>: its SQLite binding could not be
built here (…).` and what to install, and exits 1 with nothing installed.
When the build fails, it keeps the running binding if better-sqlite3 is the
same, or installs the running version again: `Not updated: <version> cannot
run here without that build, so <running> is installed again, whole. The
relay keeps running it.`, exit 1. Only when that fails too does it print `The
relay keeps running the version it has loaded. Run oar build-native, then
restart it.`

<a id="downgrade-0-9-47"></a>

### Going back to 0.9.47 <kbd>Added in 0.9.48</kbd>

Going back is possible: `oar update --to 0.9.47` or `npm install -g
@oar-sh/oar@0.9.47`. In a git checkout: `git checkout v0.9.47`, `npm ci`, then
a relay restart. 0.9.47 reads the schema version: on a database 0.9.48 has
run on (schema 80) it does not start, stops with exit code 78 and
`DB_SCHEMA_NEWER`, and changes nothing. So
[restore the backup](https://github.com/oar-sh/oar/wiki/Troubleshooting#restore-backup) the relay wrote
before 0.9.48 first ran, `oar-0.9.47-<date and time>-pre-update.db` (from a
git checkout the name ends in `-pre-update-<7 hex>.db`), then start 0.9.47.
What happened since that backup is not in it: new sessions and messages,
project, slice and pipeline changes. What else changes:

- **No idle stop and no Keep awake:** every worker runs until it stops by
  itself, as in 0.9.47.
- **Slices check against the project's target branch** again.
- **No `session_idle_stopped` or `bot_message_received` events:** pipelines
  with such a trigger do not start, and subscriptions to them get nothing.
- **A busy session keeps its old worker** after an update until it rests.
- **No Arrange+** on the pipeline canvas.
- **Going back to 0.9.46 or older,** the [0.9.47 notes](#downgrade-0-9-46)
  apply as well.

<a id="downgrade-0-9-46"></a>

### Going back to 0.9.46 <kbd>Added in 0.9.47</kbd>

Going back is possible: `oar update --to 0.9.46` or `npm install -g
@oar-sh/oar@0.9.46`. In a git checkout: `git checkout v0.9.46`, `npm ci`, then
a relay restart. 0.9.46 reads the schema version: on a database 0.9.47 has
run on (schema 78) it does not start, stops with exit code 78 and
`DB_SCHEMA_NEWER`, and changes nothing. So
[restore the backup](https://github.com/oar-sh/oar/wiki/Troubleshooting#restore-backup) the relay wrote
before 0.9.47 first ran, `oar-0.9.46-<date and time>-pre-update.db` (from a
git checkout the name ends in `-pre-update-<7 hex>.db`), then start 0.9.46.
What happened since that backup is not in it: new sessions and messages,
secrets set or described, bot links and their modes, project and pipeline
changes. What else changes:

- **Agent tokens prompt sessions directly again** with `POST /api/message`,
  and change other sessions' title, group, folder and the rest as in 0.9.46.
  The **Direct prompts from host scripts** switch is not read; its value
  stays.
- **`failure: { skip: true }` is unknown to 0.9.46,** which counts it as an
  unknown property, a problem: such a pipeline is not usable there until you
  take the key out.
- **Running now** shows a session that waits on a background task as idle
  again.
- **Telegram bots send everything again** from every linked session, with
  no formatting, and leave a card's message as it was when it closes in OAR.
  Agents have no `notify`.
- **Secrets have no descriptions.**
- **Going back to 0.9.45 or older,** the [0.9.46 notes](#downgrade-0-9-45)
  apply as well.

<a id="downgrade-0-9-45"></a>

### Going back to 0.9.45 <kbd>Added in 0.9.46</kbd>

Going back is possible: `oar update --to 0.9.45` or `npm install -g
@oar-sh/oar@0.9.45`. In a git checkout: `git checkout v0.9.45`, `npm ci`, then
a relay restart. 0.9.45 does not read the schema version 0.9.46 stamps into
the database, and the 0.9.46 migrations only added tables, columns and an
index, which 0.9.45 does not read: 0.9.45 starts on the database as it is.
What changes:

- **Every session runs with every tool again.** The tool selections of
  sessions and the defaults stay in the database; back on 0.9.46 they apply
  again.
- **Pipelines ask for a grant again.** 0.9.45 does not read the **Agents may
  run and control** switches; their values stay.
- **Safe folders are not read:** every delete Claude Code asks about gets
  its Safety check card again. The list stays for 0.9.46.
- **No storage hold.** A full disk makes writes fail as before, and the
  database's temporary files go to the system TEMP folder again.
- **A turn whose worker stopped after a tool had started runs again** on
  recovery, instead of failing with "may have run partly".
- **Pipelines with an `audio` segment do not run on 0.9.45,** which does not
  know that segment type; the daily audio cap and its spend stay in the
  database.
- **A pipeline's own scripts are not read by 0.9.45:** a `script` step that
  names one of them (`script: <name>`) fails as a step without `command`.
  The scripts and their revisions stay in the database for 0.9.46.
- **Your `oar` stops checking versions:** 0.9.45's `oar` has no check.
- **Going back to 0.9.44 or older,** the [0.9.45 notes](#downgrade-0-9-44)
  apply as well.

<a id="downgrade-0-9-44"></a>

### Going back to 0.9.44 <kbd>Added in 0.9.45</kbd>

Going back is possible: `oar update --to 0.9.44` or `npm install -g
@oar-sh/oar@0.9.44`. In a git checkout: `git checkout v0.9.44`, `npm ci`, then
a relay restart. The 0.9.45 migrations only added tables and columns, which
0.9.44 does not read: 0.9.44 starts on the database as it is, without a
warning. What changes:

- **Pipelines are gone from the app and from `relay_tool`;** they and their
  runs stay in the database. Runs that hold or run stop where they are, and
  webhook calls get no answer from a pipeline. Cancel runs you need ended
  before you go back.
- **The pipelines' schedules end.** 0.9.44 ends them. 0.9.45 makes them
  again at its first start. A one-time schedule whose time has passed is not
  made again.
- **Archive the sessions pipelines made with `tools: decision` or `tools:
  false` before going back:** 0.9.44 runs them with the relay's full tool
  set.
- **Open pipeline cards stay in the Inbox.** Answering or dismissing one
  there moves no run on 0.9.44, but back on 0.9.45 that answer is applied at
  the start. Leave the cards open if you want to decide later.
- **0.9.44 drops the run pipeline scripts toggle** of every paired relay: it
  keeps only the pairing fields it knows. Back on 0.9.45 the toggle is off
  for every paired relay, so their script steps here fail until you turn it
  on again in **⚙️ Settings → Relays**.
- **Switches (migration 0072) are not read by 0.9.44 or older;** their
  values and flips stay in the database. Back on 0.9.45, each switch has the
  value it had before, and one never set is off.
- **A paired relay's project page opens only on its home again,** and
  groups attached to a paired relay's project no longer show it.
- **0.9.44 no longer holds a paired relay's project calls to this relay's
  permission for that pairing;** the *full* written into pairings stored
  without a permission stays.
- **A Claude, Claude API or DeepSeek chat with only a saved preference**
  fails its send again until you pick a model.
- **Going back to 0.9.43 or older,** the [0.9.44 notes](#downgrade-0-9-43)
  apply as well.

<a id="downgrade-0-9-43"></a>

### Going back to 0.9.43 <kbd>Added in 0.9.44</kbd>

Going back is possible: `oar update --to 0.9.43` or `npm install -g
@oar-sh/oar@0.9.43`. In a git checkout: `git checkout v0.9.43`, `npm ci`, then
a relay restart. Migrations 0059 and 0060 only added tables, which 0.9.43
does not read: 0.9.43 starts on the database as it is, without a warning.
What changes:

- **Cards 0.9.44 kept for archived sessions show in the Inbox again** and
  count in its badge, since 0.9.43 lists every unanswered card; answer or
  dismiss them there.
- **Claim releases not yet delivered stay unsent.** The paired relay that
  keeps the project holds those claims; its owner releases them there with
  **Release claim…** once it runs 0.9.44.
- **Cancel move can cancel here by force again** when the other relay
  cannot be asked. Do not use it for a move that relay may have accepted:
  the project would then be on both relays.
- **Some writes to a paired relay's project wait in a queue again** (for
  up to 14 days) while that relay is away, and the paired relays that run 0.9.44 refuse a write with a
  `version` to this relay (`PROJECT_HOME_OUTDATED`).
- **`relay_tool` is decided again when a session's CLI starts**, so a CLI
  that starts while the relay restarts can be without it until it restarts.
- **Answers held for a paired relay are not sent,** and that relay's cards
  are answered there again. Withdraw held answers before going back, or
  answer those cards on their own relay.
- **The start screen waits on the service worker again,** with no time
  limit, as in 0.9.43.
- **The 🔍 search loses its tabs** and searches every conversation.
- **Going back to 0.9.42 or older,** the [0.9.43 notes](#downgrade-0-9-42)
  apply as well: the provider tabs' Default model fields come back, on
  Windows with autostart on, turn autostart off (`oar autostart off`) before
  you go back, and for 0.9.41 or older keep your bot tokens at hand.

<a id="downgrade-0-9-42"></a>

### Going back to 0.9.42 <kbd>Added in 0.9.43</kbd>

Going back is possible: `oar update --to 0.9.42` or `npm install -g
@oar-sh/oar@0.9.42`. In a git checkout: `git checkout v0.9.42`, `npm ci`, then
a relay restart. Migration 0056 changed only data: 0.9.42 starts on the
database as it is, without a warning. What changes:

- **Chats keep the models 0056 gave them.** 0.9.42 reads that model as the
  chat's own, as 0.9.43 does.
- **The provider tabs' Default model fields come back** with the values
  saved before 0.9.43 (0.9.43 left them in the database and ignored any
  change), and 0.9.42 again uses them for a chat or a send that names no
  model.
- **On Windows with autostart on, turn autostart off before you go back.**
  0.9.42 does not recognise the launcher 0.9.43 wrote and leaves it in place:
  it keeps starting 0.9.42 again after every exit but a clean stop, without
  the waits between starts, so a forced `oar stop --now` can see the relay
  come back. Run `oar autostart off` on 0.9.43, go back, then turn autostart
  on again on 0.9.42 (`oar autostart signin` or `boot`).
  `relay-supervisor.log` and the supervisor's state file stay behind and do
  no harm.
- **Going back to 0.9.41 or older,** the [0.9.42 notes](#downgrade-0-9-41)
  apply as well: the bots go quiet, and that version drops the bot tokens
  from `relay-secrets.json` the next time it writes that file. Keep your bot
  tokens at hand before you go back.

<a id="downgrade-0-9-41"></a>

### Going back to 0.9.41 <kbd>Added in 0.9.42</kbd>

Going back is possible: `oar update --to 0.9.41` or `npm install -g
@oar-sh/oar@0.9.41`. In a git checkout: `git checkout v0.9.41`, `npm ci`, then
a relay restart. The database stays at migration 0055: nothing is undone, and
0.9.41 starts on it and ignores the bot tables. What changes:

- **The bots go quiet.** 0.9.41 has no bots: no poll, no notices to
  Telegram, nothing from the linked chat reaches a session, and Settings has
  no **Bots** tab. Their rows stay in the database and work again on
  upgrading.
- **0.9.41 can drop the bot tokens from `relay-secrets.json`.** It reads that
  file without the bots, and the next time it writes the file the bots'
  tokens and webhook secrets are gone: an owner-token rotation in Settings or
  with `oar setup --new-token`, or a token put back into `config.json`. A
  start that only reads the file keeps them. Back on 0.9.42 such a bot shows
  "Not polling: the bot has no token." and needs its token again with
  **Replace token**; its name, notice flags, linked chat and session links
  are still there. Keep your bot tokens at hand before you go back.
- **A bot in webhook mode stays registered with Telegram** while 0.9.41 runs,
  which answers Telegram's deliveries with an error, as it has no such
  route. 0.9.42 never asks Telegram to drop waiting updates: back on 0.9.42
  the bot takes the updates Telegram still holds when Telegram sends them
  again. How long Telegram keeps them is Telegram's rule.

<a id="downgrade-0-9-40"></a>

### Going back to 0.9.40 <kbd>Added in 0.9.41</kbd>

Going back is safe: `oar update --to 0.9.40` or `npm install -g
@oar-sh/oar@0.9.40`. In a git checkout: `git checkout v0.9.40`, `npm ci`, then
a relay restart. There is no migration to undo; 0.9.40 starts on the database
as 0.9.41 left it. What changes back:

- **A saved xAI API key is not used.** It stays in the database, but 0.9.40
  neither reads nor shows it, and has no field to remove it: Grok signs in
  with `XAI_API_KEY` in the relay's environment or the host's `grok login`.
  After the next update to 0.9.41 the saved key is in use again.
- **`XAI_API_KEY` in the relay's environment reaches every worker again**,
  as before 0.9.41.
- **Tab events reach subscriptions whatever Agents may use linked browsers
  says**, and a subscription to them is no longer refused while it is off.
- **An answer to a plan stub's card on an archived or moving project closes
  the card and is not written into the slice**, as before 0.9.41. A
  project's stub floor takes `true`, `"12"` or `""` again.

<a id="downgrade-0-9-39"></a>

### Going back to 0.9.39 <kbd>Added in 0.9.40</kbd>

Going back is safe: `oar update --to 0.9.39` or `npm install -g
@oar-sh/oar@0.9.39`. In a git checkout: `git checkout v0.9.39`, `npm ci`, then
a relay restart. 0.9.39 starts on the updated database as it is: it ignores
the new columns and the new table and leaves them alone. What changes back:

- **Merged marks are not shown and not set.** 0.9.39 shows no **merged** mark
  and sets none when a commit check answers ok. The marks stay in the
  database and show again on 0.9.40.
- **A plan stub is an ordinary planned slice.** It keeps its `ps-NNNN` key,
  title, notes and milestone, without its card's question and answer. An
  answer you give its card under 0.9.39 is not written into the slice, also
  not after going forward again; the card keeps it. Back on 0.9.40 the stubs
  show again with what was written into them, and the next stub is numbered
  past every `ps-` key, so no number is given twice.
- **The project's page has no "…" menus**, no **Add milestone** and no link
  **Remove**; a slice's **Reopen** and **Move** are in its folded body again.
- **A project moved to or from a relay on 0.9.39** arrives without its merged
  marks, its stubs' cards and its stub floor; its slices stay with their
  keys, titles and notes.

<a id="downgrade-0-9-37"></a>

### Going back to 0.9.37 <kbd>Added in 0.9.38</kbd>

Going back is safe: `oar update --to 0.9.37` or `npm install -g
@oar-sh/oar@0.9.37`. In a git checkout: `git checkout v0.9.37`, `npm ci`, then
a relay restart. There is no database change to undo. What changes back:

- **A repository proposal waits unseen.** 0.9.37 shows no **Proposed by …**
  on the project's page and no **Repository · waits on you** card, and it
  cannot be confirmed or dismissed there. Commit checks keep using the
  repository you confirmed. Back on 0.9.38 the waiting proposal shows again
  as it was. Under 0.9.37 an agent's `repo` and `branch` come back under
  `ignored` again, and a call with nothing else is refused as having nothing
  to do.
- **The new warnings go.** A verified slice whose commit check is still
  pending shows `commit_check` ("The commit check is still pending.") again,
  told once after its first hourly re-check, and there is no **Commit check ·
  waits on you** card; `reopened` and `verified_before_dependency` are not
  shown. An agent's `verified` on a verified slice is answered as unchanged
  and runs no check.
- **A repository line with an invisible or bidi control character**, or a
  branch with a non-ASCII space, can be saved again under 0.9.37.
- **A project's page opened by a link with the project's key** keeps its
  opened milestones, unfolded slices and last visit apart from the page
  opened from the list again; what 0.9.38 already joined stays with the page
  from the list.
- **Lines of creators 0.9.38 filled in stay**, and 0.9.37 uses them.

<a id="downgrade-0-9-36"></a>

### Going back to 0.9.36 <kbd>Added in 0.9.37</kbd>

Going back is safe: `oar update --to 0.9.36` or `npm install -g
@oar-sh/oar@0.9.36`. In a git checkout: `git checkout v0.9.36`, `npm ci`, then
a relay restart. There is no database change to undo. What changes back:

- **A moved slice stays where it was moved.** 0.9.36 shows it in the
  milestone it went to, at its place there, with its id, state, history,
  links, checks and dependencies; both milestones keep their order.
- **The project's changes name only where a slice went:** a move shows as
  "Slice <key> moved to <milestone>", without the milestone it came from.
- **Slices cannot be moved under 0.9.36.** Its page has no **Move to
  milestone…**, and an agent's `update_project` leaves `slices.move` out: a
  call that only moves is refused with "update_project needs something to do:
  create, name, goal, milestones, slices, close_milestone or propose", and a
  call that does more makes its other changes and lists `slices.move` as
  ignored.
- **A move on a paired relay's project** that runs 0.9.37 reaches a
  `project_changed` subscription here as `warning on slice "<key>" (<id>)`.

<a id="downgrade-0-9-35"></a>

### Going back to 0.9.35 <kbd>Added in 0.9.36</kbd>

Going back is safe: `oar update --to 0.9.35` or `npm install -g
@oar-sh/oar@0.9.35`. In a git checkout: `git checkout v0.9.35`, `npm ci`, then
a relay restart. 0.9.35 starts on the updated database as it is: it ignores
the new tables and columns and leaves them alone. What changes back:

- **Finish or discard project imports first.** 0.9.35 has no imports. A draft
  an import made shows in **Projects** as a plain draft, with no **Confirm** or
  **Discard**, and its key stays taken. The import's session runs on as an
  ordinary agent session, without an import's limits. Back on 0.9.36 the draft
  has its **Confirm** and **Discard** again.
- **Unpark a parked milestone, or finish it, first.** 0.9.35 shows a parked
  milestone like an open one, without the **parked** mark. Its slices count in
  the project's progress again, and an agent asking for the next slice may be
  given one of them. An agent cannot park or unpark: a call that only parks or
  unparks is refused with "update_project needs something to do: create, name,
  goal, milestones, slices or close_milestone", and a park in a call that does
  more is left out. Back on 0.9.36 the milestone is parked again.
- **Usage is not counted under 0.9.35.** A project's page has no **Usage**
  part, and turns run under 0.9.35 are never counted, also not after going
  forward again. What was counted before stays in the database and shows again
  on 0.9.36.
- **Standing rules are kept, not given.** 0.9.35 does not put a project's rules
  into a session's first prompt; agents still read them with `read_project`. A
  rule an agent proposed has no card under 0.9.35 and waits; back on 0.9.36 its
  card shows again.
- **Answer a move that waits for your Accept first.** 0.9.35 cannot show or
  take it. The relay the project comes from asks about the move, hears that
  this relay does not know it, and ends it: the project stays there and takes
  writes again, and nothing lands here. Back on 0.9.36 its card shows again,
  and **Accept** then only withdraws it.

<a id="downgrade-0-9-34"></a>

### Going back to 0.9.34 <kbd>Added in 0.9.35</kbd>

Going back is safe: `oar update --to 0.9.34` or `npm install -g
@oar-sh/oar@0.9.34`. In a git checkout: `git checkout v0.9.34`, `npm ci`, then
a relay restart. 0.9.34 starts on the updated database as it is: it ignores
the new tables and columns and leaves them alone. What changes back:

- **Projects are out of sight, not gone.** 0.9.34 has no Projects view, no
  project page and no project actions in `relay_tool`. The projects, their
  history, the sessions' project and the filed cards stay in the database. A
  card made under 0.9.34 in a session that works on a project is still filed
  under its slice. Back on 0.9.35, they are there again.
- **Updates waiting for a paired relay stay waiting.** 0.9.34 does not
  deliver them. Back on 0.9.35 they go out at its start, in order; one that
  has waited more than 14 days is dropped instead, and the session that made
  it is told.
- **Settle a move before going back.** A move that has not settled stays open
  under 0.9.34, and nothing asks the other relay about it. Back on 0.9.35 the
  move is taken up again at its start and settled as usual. Resolve or finish
  a move first if you can.
- **A paused project no longer holds agent sessions** under 0.9.34; there is
  no card, and the session starts.

<a id="downgrade-0-9-33"></a>

### Going back to 0.9.33 <kbd>Added in 0.9.34</kbd>

Going back is safe: `oar update --to 0.9.33` or `npm install -g
@oar-sh/oar@0.9.33`. In a git checkout: `git checkout v0.9.33`, `npm ci`, then
a relay restart. 0.9.34 adds no migration and no table. What changes back:

- **0.9.33 keeps the stored rights and ignores them.** The **Create session
  groups** level stays in the database, and each **Allow for this session**
  stays beside the conversation's relay unlocks. 0.9.33 shows them nowhere
  (not in Settings, not in `list_relays`), does not count them as an
  unlocked relay (a locked relay stays locked), and removes them only
  together with that conversation's unlocks. Back on 0.9.34, the level and
  the allowed sessions are there again.
- **Agents make no groups on 0.9.33.** An agent that starts a session naming
  a group that is not there gets the session in no group, with a note that
  only you make groups; no card is shown, whatever the stored level. Groups
  agents made on 0.9.34 stay; 0.9.33 too lets one go once its last session
  leaves it.

<a id="downgrade-0-9-32"></a>

### Going back to 0.9.32 <kbd>Added in 0.9.33</kbd>

`oar update --to 0.9.32` is enough, and `npm install -g @oar-sh/oar@0.9.32`
works as well. In a git checkout: `git checkout v0.9.32`, `npm ci`, then a
relay restart.

- **No database step.** 0.9.33 adds no migration and no setting, and stores
  no Copilot option: it sets each Copilot session up when it starts.
- **Copilot breaks again on Copilot CLI 1.0.113 and later.** 0.9.32 starts
  the Copilot runtime the way older CLIs need, which these refuse: every
  Copilot and OpenAI turn fails, and the model list and the session import
  fail too. Only a Copilot CLI of 1.0.112 or older works with 0.9.32, and
  0.9.33 refuses that one again.
- **`oar update --to 0.9.32` is run by 0.9.33.** It installs with
  `--ignore-scripts`, and on Termux, 32-bit ARM and FreeBSD it checks for the
  build tools first. When 0.9.32's binding does not build, it keeps the
  binding the relay runs on (both come with better-sqlite3 13.0.3), and
  0.9.32 starts on it. Updates after that are run by 0.9.32 again, without
  that check. After `npm install -g @oar-sh/oar@0.9.32` instead, run
  `oar build-native` on Termux, 32-bit ARM and FreeBSD.
- **The page loads its libraries from jsDelivr and cdnjs again**, without the
  page policy, and pictures and videos an agent links from another site load
  again, in the chat and in **🖼️ Media**.
- **An empty SDK status row** may be written again by a 0.9.32 start; 0.9.32
  reads it as before.

<a id="downgrade-0-9-31"></a>

### Going back to 0.9.31 <kbd>Added in 0.9.32</kbd>

`oar update --to 0.9.31` is enough, and `npm install -g @oar-sh/oar@0.9.31`
works as well. In a git checkout: `git checkout v0.9.31`, `npm ci`, then a
relay restart.

- **No database step.** 0.9.32 adds no migration and stores nothing 0.9.31
  cannot read. A turn that failed as stalled keeps its note.
- **The preview limit is `previews.maxLive` again.** 0.9.31 does not read
  **Maximum live previews**; the saved value stays in the database and does
  nothing. The limit is `previews.maxLive` from `config.json`, or 8 without
  it, and `previews.maxLive: 0` means 8 again. Previews that are live stay
  until closed. Back on 0.9.32, the saved slider value applies again.
- **Claude's bars can vanish again.** 0.9.31 shows the stored Claude reading
  as it is, a bar kept from an earlier turn included, without the note on
  its age, and one whose window has reset, until the next Claude turn
  replaces it. From then on a turn that reads only some of the limits
  replaces the bars again, and every Claude turn scans the transcripts again
  when it ends. A card without bars again says the session signs in with an
  API key or a third-party provider, also when the stored reading is a read
  of the limits that failed or timed out.
- **`relay_info` lists everything again.** It names `provider` and `verbose`,
  when an agent passes them, in `ignored`, and the results of `relay_tool` are
  indented again.
- **Grok** cuts tool results at 20,000 bytes again, unless the worker's
  environment sets `GROK_MAX_MCP_OUTPUT_BYTES` or `MAX_MCP_OUTPUT_BYTES`. The first relay tool call of
  a new chat can fail again, text around a tool call is glued together again,
  and the usage card no longer says why it has no figure.
- **The Inbox opens on All.** 0.9.31 does not read the Inbox view 0.9.32
  keeps in the browser, and the older key with your **Mine** or **Agents**
  choice was removed by 0.9.32. **Unanswered**, **This relay**, groups and
  folds are not there. Back on 0.9.32, the Inbox comes back as you had left
  it; a **Mine** or **Agents** you chose under 0.9.31 in the meantime is
  dropped.
- **🔥 goes back to 5 minutes.** 0.9.31 ignores the window you set and uses
  its fixed 5 minutes; whether 🔥 is on is kept. Back on 0.9.32, the window
  you had set returns.
- **A silent Claude turn holds the chat again** until you press **Stop**, and
  when Claude Code ignores the Stop, until **☠️ Kill session**. 0.9.31 only
  writes such a silence to the worker's log.
- **Paired relays:** an Inbox on 0.9.32 lists a 0.9.31 relay's items without
  groups, and an Inbox on 0.9.31 ignores the groups a 0.9.32 relay sends.

<a id="downgrade-0-9-30"></a>

### Going back to 0.9.30 <kbd>Added in 0.9.31</kbd>

`oar update --to 0.9.30` is enough, and `npm install -g @oar-sh/oar@0.9.30`
works as well. In a git checkout: `git checkout v0.9.30`, `npm ci`, then a
relay restart.

- **No database step.** 0.9.31 adds no migration and stores nothing 0.9.30
  does not read. Compacted chats stay on the provider they were created on.
- **The Copilot switch keeps its value.** One case differs: when the database
  update that keeps Copilot on for a relay in use failed under 0.9.31, the
  switch is still unset. 0.9.30 runs that update again at its start and, when
  it works, keeps Copilot on, as 0.9.31's next start would. When it fails
  again, 0.9.30 does not hold Copilot off: it decides the switch from the
  Copilot CLI (on when it is installed and has run once, off otherwise) and
  stores that answer. If that answer cannot be stored either, 0.9.30 stops
  right after it starts, because its first read of the switch throws.
- **Back on 0.9.31,** the switch has the value it had.

<a id="downgrade-0-9-29"></a>

### Going back to 0.9.29 <kbd>Added in 0.9.30</kbd>

`oar update --to 0.9.29` is enough, and `npm install -g @oar-sh/oar@0.9.29`
works as well. In a git checkout: `git checkout v0.9.29`, `npm ci`, then a
relay restart.

- **No database step.** 0.9.29 starts and runs on the database as it is. The
  setting the Copilot switch stores is one 0.9.29 never reads.
- **Copilot is on again,** whatever its switch said, as it always was in
  0.9.29, and Copilot chats take messages again.
- **Empty chats move again,** at a settings save, never at start. Every save
  on the Grok tab moves chats that have not sent a message yet from Copilot to
  Grok while Grok is on, and from Grok to Copilot while it is off. Switching
  Claude or Claude API off, and removing the OpenAI, Cursor, DeepSeek or
  Claude API key move that provider's empty chats to Copilot. So an empty chat
  left on Grok while it was off under 0.9.30 moves at the next save on the
  Grok tab, not only at a new switch-off; on the other providers it moves only
  at a new switch-off or a key removal.
- **Back on 0.9.30,** the switch has the value it had.

<a id="downgrade-0-9-28"></a>

### Going back to 0.9.28 <kbd>Added in 0.9.29</kbd>

`oar update --to 0.9.28` is enough, and `npm install -g @oar-sh/oar@0.9.28`
works as well. In a git checkout: `git checkout v0.9.28`, `npm ci`, then a
relay restart.

- **No database step.** Both versions use the same schema.
- **Push notifications keep working.** 0.9.28 brings the `web-push` package
  back and signs with the same keys from the database, so the same devices
  keep getting notifications.
- **Archiving no longer cancels queued messages:** a scheduled prompt, an
  event or a follow-up queued for a conversation you archive there can start
  it again.

<a id="downgrade-0-9-27"></a>

### Going back to 0.9.27 <kbd>Added in 0.9.28</kbd>

`oar update --to 0.9.27` is enough, and `npm install -g @oar-sh/oar@0.9.27`
works as well. In a git checkout: `git checkout v0.9.27`, then a relay
restart.

- **No database step.** 0.9.27 ignores the three columns migration 0042
  added.
- **Late replies stop.** A late reply that was recorded but not delivered yet
  stays undelivered. A prompt sent without waiting wakes a watcher with
  `turn_end` again, as before 0.9.28.
- **The loop guard is fixed at 30 again.** 0.9.27 ignores the **Loop guard**
  setting and the conversations you answered **Allow for this session** for:
  it asks after 30 prompts in every conversation. Both stay saved for a later
  update.
- **The switches come back as they were.** 0.9.27 reads its stored feature
  values again, since nothing was deleted: a switch you had set to off is off
  again there.
- **The Extension engine comes back.** 0.9.27 reads the stored **Copilot
  engine** again, and its `oar copilot` writes the global wrapper in
  `~/.copilot/extensions/web-relay/` again on its next run.
- **The Copilot CLI stays.** A CLI installed from **Settings → Providers →
  Copilot** stays installed, and 0.9.27 uses it. There the row is read-only
  again, and a CLI installed or updated while the relay runs needs a relay
  restart. On macOS, 0.9.27 looks only in
  `~/Library/Application Support/copilot/pkg`, not in
  `~/Library/Caches/copilot/pkg` where the CLI puts its versions, and so falls
  back to the Extension engine.
- **Coming back to 0.9.28** after that: a prompt that 0.9.27 sent, and whose
  reply no wait received, gets its late reply then, as long as 0.9.27 still
  kept it (a day). One whose reply a wait received does not.

<a id="downgrade-0-9-26"></a>

### Going back to 0.9.26 <kbd>Added in 0.9.27</kbd>

`oar update --to 0.9.26` is enough, also under npm 12: 0.9.26 runs no
install script. `npm install -g @oar-sh/oar@0.9.26` works as well, and where
the installer put OAR into `~/.oar/npm`, so does `curl -fsSL oar.sh/install |
OAR_VERSION=0.9.26 sh`. In a git checkout: `git checkout v0.9.26`, then a
relay restart.

- **Remove paired relays first.** In **Settings → Relays**, remove every
  paired relay before you go back, and pair again afterwards. 0.9.26 knows no
  keys, and once a minute it sends its own relay token to every paired relay
  it reads as using that token. 0.9.27 stores its keyed and tokenless pairings
  with a fixed placeholder instead, so 0.9.26 sends that, the other relay
  refuses it and the row shows *unauthorized*; but an entry edited by hand
  would still get the token.
- **The relay token.** 0.9.26 reads its token from `config.json`, which holds
  none any more, so it makes one up at each start and answers `401` to
  everyone. Run `oar setup --new-token` there: it writes a new token into
  `config.json` and shows it.
- **Browsers sign in again.** 0.9.26 knows no browser sessions: it ignores
  the table migration 0041 added, and every browser gets the sign-in box. Sign
  in with the token from `oar setup --new-token`.
- **No database step.** 0.9.26 ignores what 0.9.27 added to the database.
- **Coming back to 0.9.27** after that: the token `oar setup --new-token`
  wrote into `config.json` becomes the relay token again, as a hash, and the
  web UI says *The relay token was changed outside OAR*: dismiss it if this
  was you. The token you had made on 0.9.27 before going back no longer
  works.

<a id="downgrade-0-9-25"></a>

### Going back to 0.9.25 <kbd>Added in 0.9.26</kbd>

`oar update --to 0.9.25` is enough, also under npm 12: 0.9.25 runs no
install script. `npm install -g @oar-sh/oar@0.9.25` works as well, and where
the installer put OAR into `~/.oar/npm`, so does `curl -fsSL oar.sh/install |
OAR_VERSION=0.9.25 sh`. In a git checkout: `git checkout v0.9.25`, then a
relay restart.

- **No database step.** 0.9.26 has no migration.
- **What 0.9.25 does differently.** The settings go back to their old places
  on **General**, with their values, and a browser that last had
  **Appearance** open opens **General**. Formulas follow 0.9.25's rules
  again, and Claude, Claude API and DeepSeek replies in *plan* with list lines
  get plan boards again. Boards made on 0.9.26 keep their whole plan.

<a id="downgrade-0-9-24"></a>

### Going back to 0.9.24 <kbd>Added in 0.9.25</kbd>

`oar update --to 0.9.24` is enough, also under npm 12: 0.9.24 runs no
install script. Where the installer put OAR into `~/.oar/npm`, `curl -fsSL
oar.sh/install | OAR_VERSION=0.9.24 sh` does the same. In a git checkout:
`git checkout v0.9.24`, then `npm ci`.

- **No database step.** 0.9.24 ignores the new tables and columns. The
  triggers of migration 0039 stay and keep noting new messages for the index,
  which 0.9.25 works through when you update again. If you ever remove the
  index by hand, drop its two triggers first and then its three tables: a
  table dropped before its trigger breaks every new message.
- **What 0.9.24 does not have.** There is no gallery and no daily image cap:
  image turns run without a cap again, and a failed one goes back into the
  queue as before 0.9.25. Your image presets and the cap stay saved for a
  later update.

<a id="downgrade-0-9-23"></a>

### Going back to 0.9.23 <kbd>Added in 0.9.24</kbd>

0.9.23 needs koffi's install script, and `oar update --to 0.9.23` of 0.9.24
passes no `--allow-scripts`. Under npm 12 koffi is then left without it. Go
back with npm instead:

```bash
npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi
```

Where the installer put OAR into `~/.oar/npm`, run the installer again,
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.23 sh`, which allows the
scripts itself. With npm 10 or 11, `oar update --to 0.9.23` is enough. In a
git checkout: `git checkout v0.9.23`, then `npm ci`.

- **No database step.**
- **Model choices made on 0.9.24 do not go back.** For Claude, Claude API,
  Cursor, Grok and DeepSeek, 0.9.23 shows the models that were on at the
  update, and OpenAI offers every model again. Copilot keeps its choices.
- **The SDK folder.** 0.9.23 does not use `sdks/` in the state folder.
  Delete it once no 0.9.24 relay runs.

<a id="downgrade"></a>

### Going back to 0.9.22 <kbd>Added in 0.9.23</kbd>

0.9.22 needs the install scripts of `@oar-sh/oar`, better-sqlite3 and
koffi, and `oar update --to 0.9.22` of 0.9.23 names koffi only. Under npm
12 the old SQLite module then has no binding, and the relay does not start.
Go back with npm, which keeps the old list:

```bash
npm install -g @oar-sh/oar@0.9.22 --allow-scripts=@oar-sh/oar,better-sqlite3,koffi
```

Where the installer put OAR into `~/.oar/npm`, run the installer again
instead, `curl -fsSL oar.sh/install | OAR_VERSION=0.9.22 sh`: it passes the
same list. With npm 10 or 11,
`oar update --to 0.9.22` is enough. The database needs no step.

<a id="channels"></a>

## Channels

There are two channels, *stable* and *beta*. A beta version looks like
`0.9.19-beta.1` and sorts below the stable release with the same number.

A relay has no channel setting. It follows the channel of the version it runs: a
beta version follows beta, any other follows stable. That holds for its own check
and for `oar update`.

| You want | Do this |
|---|---|
| Beta from the start | Install with `OAR_CHANNEL=beta`; see [Install](https://github.com/oar-sh/oar/wiki/Install#unix-options) |
| To move a stable install to beta | `oar update --beta` once |
| To stay on beta | Nothing |
| To go back to stable | `oar update --to <stable version>`, for example `oar update --to 0.9.10`. A relay on a stable version follows stable again |

A beta relay is offered whatever version the manifest lists under beta, as long
as it is newer than the running one. When the beta entry lists a stable release,
as both entries do for 0.9.19, a beta relay moves to it and follows stable from
then on. Going to an older version needs `--to`.

<a id="touches"></a>

## What an update leaves alone

| | After an update |
|---|---|
| State folder, config, uploads, logs | Untouched. See [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders) |
| Data an earlier version kept inside the package | <kbd>Added in 0.9.14</kbd> Copied to `data/rescued-package-data/<time>/` while the update installs, before npm removes the old version, and taken over at the next start. <kbd>Added in 0.9.23</kbd> Not copied any more: from 0.9.13 or older, copy it out first. See [Upgrade notes for 0.9.23](#upgrade-0-9-23) |
| Database | Kept. Migrations that a release needs run by themselves on the first start. <kbd>Added in 0.9.20</kbd> Before them, the first start of a new version copies the database into `backups/` and keeps the last two copies. See [Backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) |
| Installed app | The web UI comes from the relay, so it changes with it. The installed app switches to the new version when it starts; you do not reinstall. See [Install as an app](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#updates) |
| Running sessions | See below |
| Agent SDKs | <kbd>Added in 0.9.24</kbd> The new release's versions are downloaded at its first start, in the background, for the providers in use. The relay keeps the version before as well and deletes older ones. See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks) |
| Provider CLIs | Not updated. See below |

<a id="sessions"></a>

### Sessions that were running

The restart waits until no turn is running, then the relay starts again with
the new code. Agent processes that were started before the update have the
old code until they start again. A session's agent learns its tools when it
starts. The 0.9.10 release is an example: a session that was already running
before the update offers neither `subscribe` nor `usage` of
[`remote_relay`](https://github.com/oar-sh/oar/wiki/relay_tool) (now `relay_tool`)
until its agent restarts. In 0.9.11, a worker started before the update cannot report its
[background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks#restart) to the restarted relay. In 0.9.12, the
[console](https://github.com/oar-sh/oar/wiki/Background-tasks#console) of a command needs an
agent started after the update, and so do Grok's terminals in the task panel.
In 0.9.13, the [mark for a command piped into
`tail`](https://github.com/oar-sh/oar/wiki/Background-tasks#tail) needs an agent started
after the update, because the agent reports the command line.
[**Kill session**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#kill) on an idle session restarts it, and the next message
starts a new agent. See
[Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming).

<kbd>Added in 0.9.21</kbd> From 0.9.21 on, the relay does this by itself: once a session
is idle, it replaces an agent process that runs older code with one on the new
code, usually some 10 minutes after the session's last turn. The conversation
and its messages are kept; nothing needs to be done by hand. This also covers
the processes started before the update to 0.9.21. <kbd>Added in 0.9.48</kbd> A session
that is always busy is replaced too, a few seconds after one of its turns
ends. See
[Workers after an update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle).

<a id="provider-clis"></a>

### Provider CLIs

OAR updates only itself. The [Claude](https://github.com/oar-sh/oar/wiki/Claude#cli), [Grok](https://github.com/oar-sh/oar/wiki/Grok#cli) and [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#needs) command-line
tools are separate programs; see
[Installing or updating a provider's CLI](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#cli).

<a id="caveats"></a>

## Good to know

- **Cursor on a global install.** <kbd>Added in 0.9.14</kbd> The Cursor agent stores
  live in `cursor-agents` in the relay's data folder, so an update no longer
  replaces them. Before 0.9.14 they sat inside the package folder by default,
  and a conversation whose store an update removed got a new agent. See
  [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#outside) and
  [Cursor](https://github.com/oar-sh/oar/wiki/Cursor).
- **Windows.** A global install runs the relay from the OAR state folder
  (`%APPDATA%\oar`), not from the package folder, so an update can replace the
  package while the relay runs. The autostart entries start the installed
  package; see [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically).

<a id="checkout"></a>

## A git checkout

A checkout never updates itself, and neither **Update** nor `oar update` work
on it. Pull, install, then restart the relay with [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#restart) in a
conversation's `︙` menu:

```bash
git pull
npm install
```

<kbd>Added in 0.9.20</kbd> The first start of each new commit backs up the database into
`server/backups/` before the migrations, as a new version does on a global
install. See [Install](https://github.com/oar-sh/oar/wiki/Install#checkout).

<a id="upgrade-notes"></a>

## Upgrade notes

Steps an update needs from you, newest release first. Releases not listed
need none.

<a id="upgrade-0-9-48"></a>

### 0.9.48 <kbd>Added in 0.9.48</kbd>

0.9.48 needs nothing from you on a global install. What changes:

- **Two database migrations, 0079 and 0080;** the schema version is 80.
  They add columns and change no data: a slice's own target branch (empty
  for every existing slice, which keeps the project's target) and **Keep
  awake** (off for every existing session). With backups on, the relay first
  writes a copy of the database named for 0.9.47
  (`oar-0.9.47-<date and time>-pre-update.db`); it is what [going back to
  0.9.47](#downgrade-0-9-47) takes. With backups off, run
  [`oar backup`](https://github.com/oar-sh/oar/wiki/The-oar-command#backup) first.
- **Busy sessions' workers restart once** between two turns after the
  update, so they [run the new code](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle).
  Timers set with Claude Code's own CronCreate or ScheduleWakeup end then;
  use relay schedules for anything that must outlive a restart.
- **No default changes for what you have:** **Stop idle session workers
  after** starts at **Never**.
- **Paired relays:** a slice target needs the project's home relay on
  0.9.48; an older one refuses it.

<a id="upgrade-0-9-47"></a>

### 0.9.47 <kbd>Added in 0.9.47</kbd>

0.9.47 needs nothing from you on a global install, unless scripts or agents
of yours prompt sessions with an agent token. What changes:

- **Two database migrations, 0077 and 0078;** the schema version is 78.
  They add columns and change no data: a description per secret, a bot
  link's mode (*all* for every existing link) and the channel a message came
  from. With backups on, the relay first writes a copy of the database named
  for 0.9.46 (`oar-0.9.46-<date and time>-pre-update.db`); it is what
  [going back to 0.9.46](#downgrade-0-9-46) takes. With backups off, run
  [`oar backup`](https://github.com/oar-sh/oar/wiki/The-oar-command#backup) first.
- **A direct prompt with an agent token is refused** with 403
  `AUTH_RELAY_TOOL_REQUIRED`. Use `relay_tool` `send`, or, for your own
  scripts with `oar agent-token`, turn on **Direct prompts from host
  scripts**. See [Prompts from agents and scripts](https://github.com/oar-sh/oar/wiki/Security#prompts).
- **`notify` shows in a session only after its worker restarts once a bot is
  linked.** A session whose worker started before a bot was linked to a chat
  does not offer it until its next start.
- **No default changes for what you have:** **Direct prompts from host
  scripts** starts off, every bot link keeps sending every reply, and no
  pipeline skips a failed step unless it says `failure: { skip: true }`.

<a id="upgrade-0-9-46"></a>

### 0.9.46 <kbd>Added in 0.9.46</kbd>

0.9.46 needs nothing from you on a global install, but from now on an older
OAR refuses a database a newer one has written, and an older `oar` on your
`PATH` refuses to run the relay. What changes:

- **Four database migrations, 0073–0076, run at the first start.** 0073
  adds the table for the pipelines' **Agents may run and control** switch (a
  pipeline without a row has it off); 0074 adds two columns to the queue for
  when a turn and its first tool started, a counter to the relay events and
  an index; 0075 adds a session's tool selection (empty for every session
  from before: all its tools stay on); 0076 adds the tables for a
  pipeline's own scripts and their revisions (`pipeline_scripts`,
  `pipeline_script_revisions`) and the column `pipeline_runs.scripts_json`
  (empty for every run from before). They add tables, columns and an index
  and change no data.
- **The database records its schema version** (76 for 0.9.46) and
  `/api/status` shows it as `schemaVersion`. An OAR older than that schema
  refuses to start on the database: it changes nothing in it and stops with
  exit code 78 and `DB_SCHEMA_NEWER`. 0.9.45 and older do not read it, so
  [going back to 0.9.45](#downgrade-0-9-45) still works; going back to
  0.9.46 from a later version that adds migrations means restoring a backup
  made before that version first ran. See
  [Installing and starting](https://github.com/oar-sh/oar/wiki/Troubleshooting#starting).
- **Back up before you update.** With backups on, the relay copies the
  database before a new version first runs, named for the version that ran
  before (`oar-0.9.45-<date and time>-pre-update.db`). With backups off, or
  for a copy of your own, run [`oar backup`](https://github.com/oar-sh/oar/wiki/The-oar-command#backup)
  first.
- **An `oar` checks its version against the relay** before every command
  (only 0.9.46 and newer do). One older than the relay's or the database's
  schema refuses the commands that run the relay or write its data, with
  exit code 78 and `CLI_VERSION_MISMATCH`. Right after `npm install -g`, the
  new `oar` beside the old relay that still runs refuses only `start`;
  `oar update` and `oar restart` move the relay to the new version as
  before. See [Version check](https://github.com/oar-sh/oar/wiki/The-oar-command#version-check)
  and [Another oar on this machine](https://github.com/oar-sh/oar/wiki/Troubleshooting#another-oar).
- **The database's temporary files move to `tmp/` in the data folder,** on
  the database's own disk, which now needs the room; a full system TEMP
  drive no longer makes database writes fail. See
  [Relay on hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold).
- **The relay downloads Claude Agent SDK 0.3.354** at its first start, as
  for every SDK bump.
- **Paired relays:** an agent reads or writes a
  [pipeline's own scripts](https://github.com/oar-sh/oar/wiki/Pipelines#scripts) on a paired relay only
  when that relay runs 0.9.46 or later; an older one is refused with 409
  `REMOTE_RELAY_UNSUPPORTED` before anything is sent.
- **Nothing you have changes by default:** every session keeps every tool,
  the tool defaults are all on, the list of safe folders is empty,
  **Agents may run and control** is off on every pipeline, and the new
  daily audio cap is USD 2.
- **No new packages.** The root `package.json` and `package-lock.json`
  change only their version. 0.9.45's **Update** button and `oar update`
  install 0.9.46 as before.
- **Coming from 0.9.44 or older,** the [0.9.45 notes](#upgrade-0-9-45) apply
  as well.
- **Going back to 0.9.45** is possible. See
  [Going back to 0.9.45](#downgrade-0-9-45).

<a id="upgrade-0-9-45"></a>

### 0.9.45 <kbd>Added in 0.9.45</kbd>

0.9.45 needs nothing from you on a global install, but a pairing below
*full* refuses more, and starting a Claude, Claude API or DeepSeek chat on
`auto` is refused. What changes:

- **Nine database migrations, 0061–0064, 0066–0068, 0070 and 0072, run at
  the first start.** 0061 adds the pipelines, their revisions and grants;
  0062 their runs and steps; 0063 the sessions pipeline steps reuse, a
  pipeline reference on a session and the GPU queue; 0064 the secret store;
  0066 the pipelines' webhooks and a target kind on relay schedules; 0067 the
  files steps hand on and their copies between relays, and pipeline columns
  on image bookings; 0068 the groups this relay has attached to paired
  relays' projects; 0070 a session's tools policy (set only for sessions a
  pipeline makes); 0072 two tables for the switches: the value each switch
  was set to, and the log of its flips (a switch with no value there is
  off). They add tables and columns and change no data.
- **No pipeline folder is set at first,** so script steps run in the
  workspace root (a relay with neither runs no scripts). Set **⚙️ Settings →
  Security → Pipeline folder** to keep pipeline work in a folder of its own.
  See [The pipeline folder](https://github.com/oar-sh/oar/wiki/Pipelines#folder).
- **Paired relays on different versions.** Script steps, calls and
  `offline: skip` on a paired relay need that relay on 0.9.45, *Full* both
  ways and **run pipeline scripts** turned on for this relay there; an older
  one fails the step.
  A paired relay's project page and attaching a group to its project need it
  on 0.9.45 too (`PROJECT_HOME_OUTDATED`). An older relay has no
  pipelines: `relay_tool` pipeline calls to it are refused with 409
  `REMOTE_RELAY_UNSUPPORTED`. See
  [Steps on a paired relay](https://github.com/oar-sh/oar/wiki/Pipelines#paired).
- **Pairings below *full* refuse more.** A paired relay's agents can no
  longer change a project here beyond this relay's permission for that
  pairing. Raise the pairing in **⚙️ Settings → Relays** where they need to.
- **Starting a Claude, Claude API or DeepSeek chat on `auto` is refused**
  with `MODEL_REQUIRED`: `auto` names no model there, so scripts and agents
  must name one. A start with no model was refused before; `relay_tool`'s
  `create_session` without a model still takes the calling session's model
  when that provider offers it.
- **No new packages.** The root `package.json` and `package-lock.json`
  change only their version. 0.9.44's **Update** button and `oar update`
  install 0.9.45 as before.
- **Coming from 0.9.43 or older,** the [0.9.44 notes](#upgrade-0-9-44) apply
  as well.
- **Going back to 0.9.44** is possible; cancel the runs you need ended
  first, and switch values stay in the database. See
  [Going back to 0.9.44](#downgrade-0-9-44).

<a id="upgrade-0-9-44"></a>

### 0.9.44 <kbd>Added in 0.9.44</kbd>

0.9.44 needs nothing from you on a global install, but scripts and agents
that write to a paired relay's projects see new answers. What changes:

- **Two database migrations, 0059 and 0060, run at the first start.** 0059
  adds `project_claim_releases` (the claims this relay's sessions hold on
  paired relays' projects, and their release). 0060 adds
  `relay_held_answers` (answers you gave to a paired relay's cards while it
  was away) and `relay_answer_receipts` (the answers paired relays delivered
  here). Neither changes data.
- **Paired relays on different versions.** A write with a `version` to a
  relay that runs 0.9.43 or older is refused with `PROJECT_HOME_OUTDATED`;
  leave the version out or update that relay. A claim release for such a
  relay waits until it runs 0.9.44. Cards of archived sessions show only from
  paired relays that run 0.9.44. See
  [Projects on a paired relay](https://github.com/oar-sh/oar/wiki/Projects#paired).
- **Both relays of a pair need 0.9.44 before cards are answered across
  them.** Until then each card is answered on its own relay, as before.
- **Answering a paired relay's cards here follows its level for this
  relay.** To answer its asks, questions, plan cards and moves from this
  Inbox, that relay's entry for this relay needs **prompt** or **full**; for
  approvals and Claude Cloud permissions, **full** set by its owner. With
  **read**, or where this relay added that one one way, they stay answered
  there. See [A paired relay's cards](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#paired-answers).
- **Telegram prompts stored before this change keep the old badge,** that of
  an agent's prompt that could not be checked. Only messages sent after the
  upgrade show as your own words.
- **Scripts and agents that wrote to a paired relay's project while it was
  away** got `"status": "queued"` for some writes before; they now get
  `PROJECT_HOME_OFFLINE` and should try again once that relay answers.
  Updates 0.9.43 queued before the upgrade are delivered once each, in
  order, unless they waited 14 days and expired.
- **Cards that an earlier archive cancelled stay cancelled.** Only archives
  from 0.9.44 on keep a session's cards.
- **No new packages.** The root `package.json` and `package-lock.json`
  change only their version, and the agent SDK pins are unchanged. 0.9.43's
  **Update** button and `oar update` install 0.9.44 as before.
- **Coming from 0.9.42 or older,** the [0.9.43 notes](#upgrade-0-9-43) apply
  as well: migration 0056, Copilot chats without a model, naming a model in
  scripts, and the Windows launchers rewritten at the first start.
- **Going back to 0.9.43** is possible; do not use its forced **Cancel
  move** on a move the other relay may have accepted. See
  [Going back to 0.9.43](#downgrade-0-9-43).

<a id="upgrade-0-9-43"></a>

### 0.9.43 <kbd>Added in 0.9.43</kbd>

0.9.43 needs nothing from you on a global install, but scripts that start
chats must name a model. What changes:

- **One database migration, 0056, runs at the first start.** It changes no
  table: it only gives old live chats a model. A live chat with no model of
  its own gets the default its provider tab had in effect: the one it last
  saved, else the one it fell back to without a saved one. Archived chats are
  left as they are. The relay log counts the chats by provider.
- **Copilot chats are not stamped.** Copilot had no default model of its own,
  so migration 0056 leaves its live chats with no model as they are. From the
  web UI such a chat takes the model the composer shows on its next send. A
  schedule, a relay event or an agent's send that names no model takes the
  model the chat's messages last named; with none, it does not run and asks
  to choose a model in ⚙. To keep such a chat working from schedules, events
  and agents, open it and choose its model in ⚙.
- **Name a model in scripts.** Callers of the API and agents that start chats
  without a model get `MODEL_REQUIRED` with the list to choose from. See
  [When an agent starts a session](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#agents).
- **No new packages.** The root `package.json` and `package-lock.json` are
  unchanged. The Claude agent SDK stays at 0.3.319; its pinned lock moves ten
  of its dependencies to newer patch or minor releases. 0.9.42's **Update**
  button and `oar update` install 0.9.43 as before.
- **Windows autostart:** at its first start 0.9.43 rewrites the launchers OAR
  wrote earlier (a hand-edited one stays as it is); the
  [restart loop](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-restart) runs from
  the next sign-in or system start.
- **Developers, after pulling:** the Claude SDK's lock changed; run
  `npm run test:sdks` again when `npm test` asks for it.
- **Going back to 0.9.42** is possible; on Windows with autostart on, turn
  autostart off first. See [Going back to 0.9.42](#downgrade-0-9-42).

<a id="upgrade-0-9-42"></a>

### 0.9.42 <kbd>Added in 0.9.42</kbd>

0.9.42 needs nothing from you on a global install. What changes:

- **Two database migrations run at the first start**: 0054 adds the tables
  of the [Telegram bots](https://github.com/oar-sh/oar/wiki/Telegram-bots) and their session
  links, 0055 the table of the messages the bots sent. Both only add tables.
  A bot's token is not in the database but in the relay's
  `relay-secrets.json`, under the bot.
- **No new packages.** The runtime dependencies are unchanged; six
  development packages, the agent SDKs among them, left the root
  `package.json`. 0.9.41's **Update** button and `oar update` install 0.9.42
  as before.
- **A git checkout no longer installs the agent SDKs with `npm install`.**
  Its relay downloads them into the same folder as a global install. See
  [Agent SDKs in a git checkout](https://github.com/oar-sh/oar/wiki/Install#agent-sdks-checkout).
- **Developers, after pulling:** run `npm ci`, which removes the SDK copies
  from `node_modules`, then `npm run test:sdks` once per checkout; `npm test`
  names that command when the folder is missing or the pins changed. A relay
  running from a checkout: run `node bin/oar.js sdk install claude` and
  `cursor`, on Windows also `koffi`, before its restart, so no chat waits for
  a download.
- **Going back to 0.9.41** is possible, but it can drop the bots' tokens.
  See [Going back to 0.9.41](#downgrade-0-9-41).

<a id="upgrade-0-9-41"></a>

### 0.9.41 <kbd>Added in 0.9.41</kbd>

0.9.41 needs nothing from you. What changes:

- **No database update runs**: 0.9.41 adds no migration. A saved xAI API
  key is one more row of the relay's existing settings table. There are no
  new packages and the runtime dependencies are unchanged, so nothing is
  reinstalled.
- **The update into 0.9.41 is run by 0.9.40's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.41` with the npm the relay finds, then a relay restart, as
  before.
- **Workers other than Grok's no longer get `XAI_API_KEY`** from the relay's
  environment. A Grok chat signs in as before: with `XAI_API_KEY` if it is
  set, else with the host's `grok login`. See
  [Grok](https://github.com/oar-sh/oar/wiki/Grok#credential).
- **A subscription that names `browser_tab_shared` or
  `browser_tab_unshared`** stays as it is, but brings tab events only while
  **Agents may use linked browsers** is on. See
  [Tab events](https://github.com/oar-sh/oar/wiki/Browser-link#events).
- **A paired relay that still runs 0.9.40** keeps its own rules: it sends
  its tab events to the relays it gave browser access whatever its setting,
  and an answer to one of its plan stubs' cards closes the card even while
  the stub's project is archived or moving.
- **Going back to 0.9.40** is safe; there is no migration to undo. See
  [Going back to 0.9.40](#downgrade-0-9-40).

<a id="upgrade-0-9-40"></a>

### 0.9.40 <kbd>Added in 0.9.40</kbd>

0.9.40 needs nothing from you. What changes:

- **Two database updates run at the first start** (migrations 0052 and
  0053). They only add things: two columns of the project slices (the merged
  mark and the plan stub), one column of the projects (the stub floor, 0 for
  every project) and a table with the relay's last stub number. Nothing that
  is there already is changed. There are no new packages and the runtime
  dependencies are unchanged, so nothing is reinstalled.
- **The update into 0.9.40 is run by 0.9.39's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.40` with the npm the relay finds, then a relay restart, as
  before.
- **A paired relay that still runs 0.9.39** and keeps a project takes no
  milestone rename, no `append_note` and no merged mark: the call answers
  that the home relay is older and that it was not applied, with the other
  changes of the same call made there. A compact `read_project` of its
  project comes back compact all the same: that relay answers in full and
  this relay makes the compact answer. A session on it is not linked to a
  project of this relay with `project_relay: "this"`: it finds no such
  project and refuses; link it from that relay's side. See
  [Projects on a paired relay](https://github.com/oar-sh/oar/wiki/Projects#paired).
- **Going back to 0.9.39** is safe; 0.9.39 ignores what the database updates
  added. See [Going back to 0.9.39](#downgrade-0-9-39).

<a id="upgrade-0-9-39"></a>

### 0.9.39 <kbd>Added in 0.9.39</kbd>

The release notes of 0.9.39 list no steps for an update and none for going
back. What changes:

- **Browser link is off until you turn it on.** **Agents may use linked
  browsers** is off by default, and so is **may use my linked browsers** on
  each paired relay's row. See [Browser link](https://github.com/oar-sh/oar/wiki/Browser-link).
- **A smaller download.** The npm package no longer carries KaTeX's `.woff`
  and `.ttf` fonts; math is drawn with its `.woff2` fonts, which every
  browser the web app runs in uses already.

<a id="upgrade-0-9-38"></a>

### 0.9.38 <kbd>Added in 0.9.38</kbd>

0.9.38 needs nothing from you. What changes:

- **No database update and no new packages.** 0.9.38 starts on 0.9.37's
  database as it is, and its runtime dependencies are the same versions as
  0.9.37's. The new warnings are worked out when a project is read, not
  stored; a repository proposal is kept in the project's changes.
- **The update into 0.9.38 is run by 0.9.37's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.38` with the npm the relay finds, then a relay restart, as
  before.
- **A repository line saved under 0.9.37 stays as it is**, also one with an
  invisible or bidi control character or with a non-ASCII space in its
  branch, and commit checks keep using it. Saving such a line again, or
  proposing one, is refused.
- **A paired relay that still runs 0.9.37** and keeps a project does not take
  a repository proposal: an agent's `update_project` with `repo` and `branch`
  is answered with "the home relay is older: the repository proposal was not
  applied", and the other changes of the same call are made there (the answer
  lists them). See [Proposing the repository](https://github.com/oar-sh/oar/wiki/Projects#repo-proposal).
- **A session on a paired relay that still runs 0.9.37** is not told when you
  reopen a slice it worked on: that relay does not take the message. The page
  still counts it as "on a paired relay being told"; that it was skipped
  because that relay is older shows only in this relay's log.
- **A relay on 0.9.37 that watches a project here** with `project_changed`
  reads the new warnings by their names, for example `warning
  verified_before_dependency on slice "<key>" (<id>)`.
- **Going back to 0.9.37** is safe; there is no database change to undo. See
  [Going back to 0.9.37](#downgrade-0-9-37).

<a id="upgrade-0-9-37"></a>

### 0.9.37 <kbd>Added in 0.9.37</kbd>

0.9.37 needs nothing from you. What changes:

- **No database update and no new packages.** 0.9.37 starts on 0.9.36's
  database as it is, and its runtime dependencies are the same versions as
  0.9.36's.
- **The update into 0.9.37 is run by 0.9.36's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.37` with the npm the relay finds, then a relay restart, as
  before.
- **A paired relay that still runs 0.9.36** and keeps a project leaves a move
  out: an agent's `slices.move` there is answered with "the home relay is
  older: slices.move was not applied", and the other changes of the same call
  are made there (the answer lists them). A call that only moves changes
  nothing there. Moves on this relay's own projects are not affected. See
  [Moving a slice](https://github.com/oar-sh/oar/wiki/Projects#move-slice).
- **A relay on 0.9.36 that watches a project here** with `project_changed`
  reads a move to another milestone as `warning on slice "<key>" (<id>)`.
- **A session a relay on 0.9.36 created** still cannot verify slices when its
  line of creators is missing: the refusal says that relay runs an older OAR
  that does not give a session's line, and it can once that relay is updated.
- **Going back to 0.9.36** is safe; there is no database change to undo. See
  [Going back to 0.9.36](#downgrade-0-9-36).

<a id="upgrade-0-9-36"></a>

### 0.9.36 <kbd>Added in 0.9.36</kbd>

0.9.36 needs nothing from you. What changes:

- **Two database updates run at the first start** (migrations 0049 and 0050).
  They only add things: a table for the moves that wait for your **Accept**,
  two columns of the moves, the reason given with a **Refuse** and how long an
  **Accept** holds a move open, and two tables for project usage. Nothing that
  is there already is changed. There are no new packages and the runtime
  dependencies are unchanged, so nothing is reinstalled.
- **The update into 0.9.36 is run by 0.9.35's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.36` with the npm the relay finds, then a relay restart, as
  before.
- **Project usage counts from this version on.** Turns run before the update
  are not counted.
- **A paired relay that still runs 0.9.35** takes a project moved to it at
  once, without an **Accept**, as before; the list of relays to move to says
  so. It leaves a park out, and refuses a project with a parked milestone that
  moves to it. See [Projects](https://github.com/oar-sh/oar/wiki/Projects#accept).
- **Going back to 0.9.35** is safe; finish or discard imports, unpark parked
  milestones and answer moves that wait for your **Accept** first. See
  [Going back to 0.9.35](#downgrade-0-9-35).

<a id="upgrade-0-9-35"></a>

### 0.9.35 <kbd>Added in 0.9.35</kbd>

0.9.35 needs nothing from you. What changes:

- **Five database updates run at the first start** (migrations 0044 to
  0048). They only add things: the project tables, the cards filed under a
  slice, the queue of updates for paired relays, and the moves. They add one
  column to the conversations, the project a session works on, and one to the
  event subscriptions, the project a subscription watches. Nothing that is
  there already is changed. Runtime dependencies are unchanged.
- **The update into 0.9.35 is run by 0.9.34's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.35` with the npm the relay finds, then a relay restart, as
  before.
- **A paired relay that still runs 0.9.34 has no projects.** Its line in
  **Projects** reads *unavailable (OAR too old)*, **Settings → Home relay**
  on a project's page says it cannot take the project, so a move to it is
  refused and the project stays where it is, and an agent's project actions
  on it are refused, saying that relay runs an older OAR. Sessions, groups and
  everything else between the two relays work as before. See
  [Projects](https://github.com/oar-sh/oar/wiki/Projects).
- **Going back to 0.9.34** is safe; projects stay in the database, out of
  sight. See [Going back to 0.9.34](#downgrade-0-9-34).

<a id="upgrade-0-9-34"></a>

### 0.9.34 <kbd>Added in 0.9.34</kbd>

0.9.34 needs nothing from you. What changes:

- **No migration** and no new table. 0.9.34 runs on a 0.9.33 database as it
  is. The new right lives in what is there: its level in the app setting
  `remote_relay_agent_right_levels`, each **Allow for this session** as a row
  of the conversation's relay unlocks (`right:groups`). Runtime dependencies
  are unchanged.
- **Agents can make session groups when you allow it.** By default
  **Create session groups** is at **Ask**, so an agent that names a group that
  is not there yet asks you on a card. See
  [Session groups for agents](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups).
- **The update into 0.9.34 is run by 0.9.33's updater**, the **Update**
  button and `oar update` alike: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.34` with the npm the relay finds, then a relay restart, as
  before. With npm 11 that already installs the tree in the release's
  shrinkwrap. npm 12 ignores the shrinkwrap: OAR's own dependencies are
  installed at their exact versions and theirs at the newest versions their
  ranges allow, as with 0.9.33.
- **A paired relay that still runs 0.9.33 makes no groups for agents.** A
  session an agent starts there lands in no group, and the agent is told so;
  moving a session there into a group that relay does not have is refused,
  and nothing is changed. Joining a group that is there works as before.
- **Going back to 0.9.33** is safe; it keeps the stored rights and ignores
  them. See [Going back to 0.9.33](#downgrade-0-9-33).

<a id="upgrade-0-9-33"></a>

### 0.9.33 <kbd>Added in 0.9.33</kbd>

0.9.33 needs Copilot CLI 1.0.113 or later, if you use Copilot, OpenAI or
OpenAI Image. What changes:

- **No migration** and no new setting. The database stays as it is.
- **Copilot CLI 1.0.113 or later.** Update it with **Update** in
  [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install),
  or with `copilot update` on the relay host. The relay finds the new CLI
  without a restart. With an older one a turn fails with *The installed Copilot SDK …
  is older than 1.0.113, which this OAR needs*. See
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#needs).
- **A proxy must not rewrite JavaScript.** The page checks marked, KaTeX and
  highlight.js against their integrity hashes; a reverse proxy or tunnel
  that rewrites or injects into JavaScript answers breaks Markdown
  rendering. See [Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy).
- **The page loads nothing from other sites.** The libraries come from the
  relay, and pictures an agent links from another site are links. See
  [The page's own origin only](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not#page-policy).
- **The update into 0.9.33 is run by 0.9.32.** The **Update** button and
  `oar update` of 0.9.32 install with `npm install -g` without
  `--ignore-scripts`; no package OAR installs has an install script, so none
  runs either way. On Termux, 32-bit ARM and FreeBSD, 0.9.32 then builds the
  binding as before, with no check first and no way back: when the build
  fails, the relay runs on until its next start, which stops and asks for
  `oar build-native`. 0.9.33's `oar build-native` downloads no node-gyp;
  where npm has none, run `npm install -g --ignore-scripts node-gyp` first.
  The check for the build tools and the way back apply from the first
  update 0.9.33 runs itself.
- **Termux, 32-bit ARM, FreeBSD:** an update run by 0.9.33 is refused until
  node-gyp, Python 3, make and a C++ compiler are there. A host that relied
  on 0.9.32's `npx` download of node-gyp installs it once with
  `npm install -g --ignore-scripts node-gyp`.
- **Dependencies:** no runtime change; one new devDependency, which only a
  git checkout installs (`npm ci`).
- **Going back to 0.9.32** is safe, but Copilot breaks again on Copilot CLI
  1.0.113 and later; see [Going back to 0.9.32](#downgrade-0-9-32).

<a id="upgrade-0-9-32"></a>

### 0.9.32 <kbd>Added in 0.9.32</kbd>

0.9.32 needs nothing from you, unless your `config.json` has
`previews.maxLive: 0`. What changes:

- **No migration.** The database stays as it is.
- **A new setting for previews.** **Maximum live previews** in
  **Settings → Previews** sets how many previews may be live, from 0 to 128.
  Until you save it, `previews.maxLive` from `config.json` is the limit, or
  8 without it, as before; once saved, the slider wins. `previews.maxLive: 0`
  now means no new previews, where it meant 8: remove it, or put a number
  there. See [Previews](https://github.com/oar-sh/oar/wiki/Previews#manage).
- **`relay_info` answers a summary.** Agents and scripts that read model ids
  or efforts from it pass `provider` for one provider, or `verbose: true` for
  every list as before. The results of `relay_tool` are the same JSON without
  indentation. See [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool#relay-info).
- **Grok passes longer tool results.** OAR starts the Grok CLI with
  `GROK_MAX_MCP_OUTPUT_BYTES=65536`, unless the worker's environment sets it
  or `MAX_MCP_OUTPUT_BYTES`. See [Grok](https://github.com/oar-sh/oar/wiki/Grok#environment).
- **A silent Claude turn ends by itself.** After 10 minutes without a sign of
  life from Claude Code, 30 while a tool runs, the turn fails with a note,
  and a **Stop** Claude Code ignores frees the chat a minute later. Two
  optional variables change the windows, `OAR_TURN_STALL_MODEL_MS` and
  `OAR_TURN_STALL_TOOL_MS`; see [When a turn is
  stuck](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).
- **The Inbox keeps your filter.** A **Mine** or **Agents** you had chosen
  carries over into the new [filters and folds](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#filters).
- **No dependency changes.**
- **Going back to 0.9.31** is safe; see [Going back to
  0.9.31](#downgrade-0-9-31).

<a id="upgrade-0-9-31"></a>

### 0.9.31 <kbd>Added in 0.9.31</kbd>

0.9.31 needs nothing from you. What changes:

- **No migration, no setting changes.** The database stays as it is, and the
  [Copilot switch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch) keeps its value.
- **`/compact` keeps the provider.** The new conversation stays on the old
  one's provider, model and reasoning effort, and `/compact` is refused,
  changing nothing, while that provider is switched off or not set up. See
  [When `/compact` is refused](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#refused).
- **No dependency changes.**
- **Going back to 0.9.30** is safe; see [Going back to
  0.9.30](#downgrade-0-9-30).

<a id="upgrade-0-9-30"></a>

### 0.9.30 <kbd>Added in 0.9.30</kbd>

0.9.30 needs nothing from you. What changes:

- **One migration, no schema change.** At the first start it stores the
  [Copilot switch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch) as on for a relay
  that is in use: one with a conversation, or a setting you made. Copilot
  stays on and nothing changes. A value already there is never overwritten.
- **A fresh install** decides once, at its first start: Copilot on when the
  Copilot CLI is installed and has run once, off otherwise. Installing the CLI
  later does not switch it on; switch it on in **Settings → Providers →
  Copilot**.
- **Switching a provider off moves no chat** any more. A conversation that has
  not sent a message yet keeps its provider when that provider is switched off
  or loses its key. See
  [A provider that is switched off](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#switched-off).
- **No dependency changes.**
- **Going back to 0.9.29** is safe; see [Going back to
  0.9.29](#downgrade-0-9-29).

<a id="upgrade-0-9-29"></a>

### 0.9.29 <kbd>Added in 0.9.29</kbd>

0.9.29 needs nothing from you. What changes:

- **No migration.** The database stays as it is.
- **The `web-push` package leaves the dependencies,** with 13 packages in
  all. The relay sends [push notifications](https://github.com/oar-sh/oar/wiki/Push-notifications)
  itself, with the keys and device subscriptions that are already in its
  database. In a git checkout, `npm ci` after the pull removes the package;
  the relay no longer loads it, so nothing breaks before that.
- **Archiving cancels queued messages.** A conversation you archive takes its
  queued messages with it, and **Unarchive** does not bring them back. See
  [Archive and unarchive](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive).
- **Going back to 0.9.28** is safe; see [Going back to
  0.9.28](#downgrade-0-9-28).

<a id="upgrade-0-9-28"></a>

### 0.9.28 <kbd>Added in 0.9.28</kbd>

0.9.28 removes the Copilot Extension engine and everything that only it used,
makes the loop guard a setting, delivers late replies and adds charts to
**Check Usage**. What changes for you:

- **Copilot runs on one worker.** Copilot, OpenAI and OpenAI Image chats each
  run in a headless worker on the SDK that comes with the Copilot CLI. The
  **Copilot engine** select, `oar copilot`, the Copilot terminal view with
  **🖥️ Inspect tmux console**, and Copilot CLI slash commands are gone. See
  [Removed in 0.9.28](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#removed).
- **The Features tab is gone.** Its switches are always on. See
  [Features](https://github.com/oar-sh/oar/wiki/Settings#features).
- **The loop guard** asks after 30 prompts between agents without a message
  from you, as before, but the number is now **Loop guard** under **Settings →
  Relays → Agent sessions** (10 to 500, or 0 to never ask), and its card offers
  **Allow for this session**. See [The loop
  guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard).
- **Late replies.** A reply an agent did not wait for comes into its
  conversation by itself, and a watcher no longer gets that turn's `turn_end`.
  See [Late replies](https://github.com/oar-sh/oar/wiki/Watching-sessions#late-replies).

What the first start does, and what is left to you:

- **One migration.** 0042 adds three columns for late replies. Prompts sent in
  the hour before the update can still get a late reply; older ones keep their
  `turn_end` as before. As before, the first start of a new version copies the
  database to the [backups folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup)
  first.
- **Start the relay with `oar start` or the service.** The relay is no longer
  started by the Copilot CLI, by `oar copilot`, by `npm run copilot:relay`, or
  by `node server/relay.mjs`, which is gone. Change scripts, unit files and
  scheduled tasks that ran one of these to `oar start`, or install the service
  with [`oar service install`](https://github.com/oar-sh/oar/wiki/The-oar-command#service). The
  relay's own restart (**🌄 Restart web relay**, `oar restart`) is unchanged. In
  a git checkout, start the relay with `npm start` or `node server/server.js`.
- **Install the Copilot CLI and run it once.** Copilot, OpenAI and OpenAI
  Image chats need it on the relay host. Without it they fail with *Copilot
  SDK not found. Install the GitHub Copilot CLI and run it once (copilot
  --version); no relay restart is needed. Looked in: …*. **Install** in
  [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install)
  does both; you still sign in once in a terminal with `copilot` for Copilot
  chats.
- **Old settings are ignored.** A relay set to the Extension engine runs on
  the worker and says so once in its log at start. A Copilot CLI session of
  the old engine that still runs is handed no further turn and is stopped when
  its conversation gets its next one. A feature switch set to off, a
  `COPILOT_REMOTE_…` variable or a `features` key in `config.json` is ignored,
  and the log says so once. The [`config.json`](https://github.com/oar-sh/oar/wiki/config.json)
  keys `cliPort` and `restartGracefulTimeoutMs`, `restartReadyCooldownMs`,
  `restartShutdownTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`,
  `restartMaxAttempts` and `restartRetryBackoffMs` are ignored without a
  warning; you can delete them.
- **Reload open pages.** A page loaded before the update shows *Failed to load
  feature flags from the relay.* in its Features tab, and *Failed to update
  Copilot settings* when you change the old engine select, until it reloads.
- **The old Copilot CLI wrapper goes.** `~/.copilot/extensions/web-relay/`,
  which `oar copilot` wrote, would now fail on every start of the Copilot CLI.
  The relay removes it at its first start when it is the one OAR generated. One
  you edited by hand stays; delete it yourself.
- **Messages parked by an earlier version.** A message an earlier version
  parked during a session restart stays parked: the relay logs how many there
  are when it starts. Cancel such a message in its conversation and send it
  again.
- **The loop guard.** Nothing to do: the default is 30, as before. To change
  it, or to switch it off with 0, see [The
  setting](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard-setting).
- **Your scripts.** `POST /api/settings/copilot` and `/api/settings/features`
  are gone, and `/api/status` has no `features`, `restartOrchestrator` or
  `readyBanner.pollingUrl` any more. Scripts that called the removed restart
  routes (`/api/restart-orchestrator…`, `POST /api/relay/recover-processing`)
  restart the relay with `oar restart` or `POST /api/relay/shutdown` with
  `{"restart": true}`.
- **Going back to 0.9.27** needs no database step; see [Going back to
  0.9.27](#downgrade-0-9-27).

<a id="upgrade-0-9-27"></a>

### 0.9.27 <kbd>Added in 0.9.27</kbd>

0.9.27 changes who may do what on a relay; see [Security](https://github.com/oar-sh/oar/wiki/Security).
What the first start does, and what is left to you:

- **One migration.** 0041 adds the table of [browser
  sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions), with only hashes of their
  secrets. As before, the first start of a new version copies the database to
  the [backups folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) first.
- **The relay token moves out of the config.** At its first start the relay
  moves `authToken` out of `config.json` (and out of `relay-previous.json`)
  into `relay-secrets.json` in the data folder, as a SHA-256 hash. The same
  token keeps working. Keep it in your password manager: no file holds it
  afterwards, and `oar url` no longer prints it.
- **Browsers move to sessions once.** A browser signed in before trades the
  token in its cookie for a session of its own when the page starts, without
  the sign-in box. A tab left open from before the update runs the old page:
  reload it once.
- **A banner recommends a new token.** Agents could read the old one in
  `config.json`, and copies may sit in shell history or backups. Generate a
  new one in **Settings → Security**; browsers stay signed in and agents carry
  on. Do it after the restart below, where your install needs one, and best
  once [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#about) shows no workers on
  an older build: a session's worker from before the update reaches the relay
  with the old token until the relay [replaces
  it](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle), and a new token cuts that
  worker off. See [The banner](https://github.com/oar-sh/oar/wiki/Security#banner).
- **Paired relays switch to keys** by themselves within about a minute once
  both run 0.9.27. A paired relay on an older version keeps working on this
  relay's token, but its prompts arrive as *claimed* and its asks and watches
  are refused until it is updated and re-paired with **Re-pair**. After you
  generate a new token, such a relay needs the new pairing link. A one-way
  pairing added from now on gets an inbound-only key from the other relay
  instead of keeping its token. See [Keys of
  their own](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#keys).
- **Restart after updating with npm.** A relay of 0.9.26 or older left
  running after `npm i -g @oar-sh/oar`, when nothing restarted it, still
  looks for the agent SDK pins under their old names; they now ship as
  `pin.json` and `pin-lock.json`. Until it restarts, an SDK install or update
  fails there with `ENOENT`. See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks).
- **Your scripts.** A script that read `authToken` from the config uses
  `OAR_AGENT_TOKEN` instead (`oar agent-token` outside a session); one that
  sends no token gets `401` *The relay token is no longer in the config; use
  OAR_AGENT_TOKEN*. A script that calls the API with a browser's cookie needs
  that browser's proof key too; give it `OAR_AGENT_TOKEN` instead.
- **Agents answer no questions any more,** start sessions only through
  `create_session`, name existing groups only, and may only queue a restart.
  See [What agents may do](https://github.com/oar-sh/oar/wiki/Security#agent-tokens).

**The restart, by kind of install.** Updating restarts the relay once no turn
runs, as before. Where the relay was not started by the systemd user service,
the process that watches it was started by 0.9.26 and may still hold the
relay token on its command line, where other programs of the machine can read
it. Stop and start such a relay once more before you generate a new token,
above all one started by `oar copilot` or with a manual `--token`; until then
a notice in the web UI says so. The new supervisor passes no `--token` on, and
once `relay-secrets.json` exists a `--token` is ignored with a warning, so the
old token never comes back into force.

| Install | After the update |
|---|---|
| Linux, global install or git checkout, under the systemd user service | Nothing more: the update's restart starts the whole service afresh, and the service never had the token on its command line |
| Global install started with `oar start` (macOS, Linux without the user service) | `oar stop`, then `oar start` |
| Android under Termux | `oar stop`, then `oar start`. The update builds the SQLite binding first, as before |
| Windows, autostart at sign-in or at system startup | `oar stop`, then `oar start`; or start the relay from its autostart entry: sign out of Windows and in again (at sign-in), or restart the computer (at system startup) |
| A relay started by `oar copilot` | End the Copilot session, then start it again |
| A git checkout run with `npm start` | Restart it as usual after `git pull` and `npm install` (Ctrl+C, then `npm start`), if you started it with `--token` |

- **If `relay-secrets.json` cannot be read** (its owner or permissions, a
  program holding it open), the relay stops with exit code 78 and a line
  naming the file, and never makes a new token over it; see
  [Troubleshooting](https://github.com/oar-sh/oar/wiki/Troubleshooting#starting).
- **Going back to 0.9.26** needs paired relays removed first, a new token
  there and a new sign-in in every browser; see [Going back to
  0.9.26](#downgrade-0-9-26).

<a id="upgrade-0-9-26"></a>

### 0.9.26 <kbd>Added in 0.9.26</kbd>

- **No migration.** As before, the first start of a new version copies the
  database to the [backups folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup);
  nothing else waits.
- **Updating.** On a global install, [**Update**](#web) in **Settings →
  General** or [`oar update`](#cli) installs 0.9.26 and restarts the relay
  once no turn runs; on Termux, 32-bit ARM and FreeBSD it builds the SQLite
  binding first, as before. In a git checkout: `git pull`, `npm install`,
  then **🌄 Restart web relay**; see [A git checkout](#checkout).
- **A relay restart is enough** on every kind of install. The part that
  starts and watches over the relay and the `oar` command did not change, so
  the systemd service and the Windows autostart need no restart of their own,
  and `oar service install` need not run again.
- **Sessions still on 0.9.25's worker wait one worker start.** A session whose
  worker still runs the old code is given a new worker between turns, as in
  0.9.25: a Claude, Claude API, DeepSeek or Cursor session outside a git
  checkout before its next message, any other once its agent has been idle for
  about 10 minutes; see [Workers after an
  update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle). Its agent learns the
  [formula notation](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#formulas-agents) with the new
  worker, except on Claude Cloud and the Extension engine, and Claude, Claude
  API and DeepSeek chats get the [new plan board
  rule](https://github.com/oar-sh/oar/wiki/The-plan-board#hand-over-only) with it.
- **Your settings stay as they were.** The
  [Appearance](https://github.com/oar-sh/oar/wiki/Settings#appearance) settings are kept in the
  browser under the same keys, and the relay's own settings in its database;
  only their place in Settings changes.
- **Older replies follow the new formula rules** when they are shown again: a
  parenthesis 0.9.25 drew as a formula is text now, and so is a one-line
  `\[x\]` without a space inside both ends; TeX written in bare parentheses
  shows as written. See [Formulas](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#formulas).
- **KaTeX and xterm.js load in the browser,** from `cdn.jsdelivr.net`, and
  the xterm.js scripts also from `unpkg.com`, not from the relay; neither is in the npm
  package. A browser without access to them shows formulas as written and the
  [tmux console](https://github.com/oar-sh/oar/wiki/The-conversation-menu#tmux) as plain text, whatever the
  relay host can reach.
- **Mixed versions work together.** The [report-back
  rule](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#limits) is checked by the relay
  the started session runs on: that one needs 0.9.26, and the relay of the
  session that started it may run 0.9.25.
- **No new dependency in the package.** Going back to 0.9.25 needs no
  database step; see [Going back to 0.9.25](#downgrade-0-9-25).

<a id="upgrade-0-9-25"></a>

### 0.9.25 <kbd>Added in 0.9.25</kbd>

- **Two migrations.** 0039 adds the index of the [media
  gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery): three tables, `media_items` for the
  pictures, videos and files of each message, `media_index_queue` for the
  messages still to be indexed and `media_index_meta` for its version, and two
  triggers on the messages table that add a message to that list when it is
  written or changed. 0040 adds an image chat's own defaults and the image
  options of a queued message, one column each. Both only add; neither
  rewrites the rows already there. As before, the first start of a new
  version copies the database to the [backups
  folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) before the migrations.
- **The gallery fills in the background.** After the first start, the relay
  indexes the messages from before the update, a few at a time, so a large
  database takes a while. Until it is done, the gallery says how many are
  left: `Indexing older messages… (1250 left)`.
- **Image chats now have a daily cap of USD 5.** It counts from the first
  start, on what image turns cost from then on. If you make more pictures than
  that in a day, raise the cap or set it to 0 under [**Settings → Providers →
  OpenAI**](https://github.com/oar-sh/oar/wiki/Settings#openai) before you start. See [The daily
  cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap).
- **A failed image turn is no longer sent again and again.** It costs at most
  two requests, and the note says whether it may have been billed. See [When a
  request fails](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-failures).
- **Copilot's image models are gone from Copilot.** A Copilot chat that was on
  a `gpt-image-*` or `dall-e-*` model is refused at its next message, with a
  pointer to an [OpenAI Image chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image).
- **The relay's own image route takes local calls only.** A paired relay's
  token can no longer call it directly, past the queue. Agents on paired
  relays use `relay_tool`, as before.
- **Agents see the image parameters once their worker runs 0.9.25.** Every
  session's worker is replaced once after the update, some 10 minutes after
  its last turn (see [Workers after an
  update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle)); until then its agent's
  `relay_tool` has no `images` or `image`. A paired relay must run 0.9.25 for
  [images](https://github.com/oar-sh/oar/wiki/Agent-sessions#images); everything else
  works across versions as before.
- **No new dependency.** Going back to 0.9.24 needs no database step; see
  [Going back to 0.9.24](#downgrade-0-9-24).

<a id="upgrade-0-9-24"></a>

### 0.9.24 <kbd>Added in 0.9.24</kbd>

- **The first Claude or Cursor chat after the update may wait.** The new
  relay downloads the agent SDKs of the providers in use at its first start,
  in the background, once: about 360–370 MB for Claude, 345–350 MB on macOS
  arm64, and 40–50 MB for Cursor. A chat that comes first shows `Installing
  the … SDK` and runs once the download is done. A host that cannot reach the
  npm registry, or a mirror set in its npm config, cannot run Claude, Claude
  API, DeepSeek or Cursor chats on this version. See
  [Agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks).
- **Sessions still on 0.9.23's worker wait one worker start.** A session
  whose worker still runs the old code is given a new worker before its next
  message, so the first message after the update waits for that start
  instead of failing.
- **No migration.** As before, the relay copies its database to the
  [backups folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup) before the first
  start of a new version.
- **Going back to 0.9.23** needs no database step, but npm 12 needs koffi's
  install script allowed, and model choices made on 0.9.24 do not go back.
  See [Going back to 0.9.23](#downgrade-0-9-23).

<a id="upgrade-0-9-23"></a>

### 0.9.23 <kbd>Added in 0.9.23</kbd>

- **From 0.9.13 or older, copy the data out of the package first.** A relay
  before 0.9.14 could keep its database, uploads and config inside the
  package folder, which `npm install -g` deletes, and 0.9.23 no longer copies
  them out. Copy `data/`, `uploads/` and `config.json` from the installed
  package's `server` folder, `<npm root -g>/@oar-sh/oar/server`, into a new
  folder under `rescued-package-data` in the data folder, for example
  `~/.oar/data/rescued-package-data/before-update/` or, on Windows,
  `%APPDATA%\oar\data\rescued-package-data\before-update\`. The first start
  takes them over. From 0.9.14 on there is nothing to do.
- **Termux, 32-bit ARM, FreeBSD: the update from 0.9.22 needs
  `oar build-native` once.** The **Update** button and `oar update` of 0.9.22
  install 0.9.23 but do not build the SQLite binding, so the relay stops at
  its first start on 0.9.23: its log names the command, and the page cannot
  reach the relay. In Termux run:

  ```sh
  pkg install python clang make
  oar build-native
  oar start
  ```

  On 32-bit ARM and FreeBSD, install Python 3, make and a C++ compiler with
  the system's packages instead. Later updates build the binding themselves,
  before the relay restarts. See
  [Termux, 32-bit ARM, FreeBSD](https://github.com/oar-sh/oar/wiki/Install#build-native).
- **Linux needs glibc 2.34 or newer,** for example Debian 12, Ubuntu 22.04 or
  RHEL 9. The SQLite binding better-sqlite3 13 ships for Linux on x64 and
  arm64 needs it, and a binding built with `oar build-native` would not be
  used there. On an older system a relay that updates to 0.9.23 stays down at
  its first start and says to update the operating system. Stay on 0.9.22
  until the system is updated; to go back, see
  [Going back to 0.9.22](#downgrade).
- **No migration.** Going back to 0.9.22 needs no database step.

<a id="upgrade-0-9-22"></a>

### 0.9.22 <kbd>Added in 0.9.22</kbd>

- **Two small migrations.** 0037 adds to each ask the turn that asked it, for
  the [one line in that turn](https://github.com/oar-sh/oar/wiki/Question-cards#notebook-line).
  0038 adds the sequence number of a turn's thoughts and tool lines, with two
  indexes, one on each of its two tables, for the [stream view](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stream-view).
  Neither rewrites the rows already there, so asks from before stand as one
  line at the end of their conversation and turns from before keep the
  grouped layout. As before, the first start of a new version copies the
  database to the [backups folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup)
  before the migrations.
- **Every session worker is replaced once after the update**, as in 0.9.21:
  once its session is idle and its agent's program has ended, usually some
  10 minutes after its last turn. See [Workers after an
  update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle). A Claude session shows
  the [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check) once its
  worker runs 0.9.22. Nothing needs to be done.
- **Mixed versions work together.** A 0.9.21 worker on a 0.9.22 relay keeps
  its 10 second beat, and a 0.9.22 worker on a 0.9.21 relay beats every 10
  seconds; see [An idle relay](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#idle-relay).
  Paired relays of both versions keep working with each other.
- **No new dependency.** Going back to 0.9.21 needs no database step: it
  leaves the new columns and indexes alone.

<a id="upgrade-0-9-21"></a>

### 0.9.21 <kbd>Added in 0.9.21</kbd>

- **Every session worker is replaced once after the update.** Workers from
  0.9.20 state no build, so the relay counts them as on an older build and
  replaces each one once its session is idle, usually some 10 minutes after
  its last turn. Until then [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#about)
  shows *M on an older build*. Nothing needs to be done; each replacement
  costs one cold start on the session's next message. See [Workers after an
  update](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#recycle).
- **No migration and no new dependency.** Going back to 0.9.20 needs no
  database step.

<a id="upgrade-0-9-20"></a>

### 0.9.20 <kbd>Added in 0.9.20</kbd>

- **Under the systemd service, run `oar service install` after updating**,
  `node bin/oar.js service install` in a git checkout, to get the new unit. A
  hand-made unit is reported and kept; `oar service install --replace` puts
  OAR's in its place, keeping a copy as `oar.service.bak`. Drop-ins in
  `oar.service.d/` stay and keep applying. See [Units OAR did not
  write](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux-hand-made).
- **A checkout's hand-made unit that only runs in the checkout is not its
  service.** A unit with `WorkingDirectory=<checkout>` whose `ExecStart` does
  not name `<checkout>/server/server.js`, such as `npm start` or a relative
  `server/server.js`, is kept as hand-made: `node bin/oar.js start` and
  `restart` refuse, and `status` says it is not for this checkout. Run
  `node bin/oar.js service install --replace` to put OAR's unit in its place.
- **Then, at an idle moment, run `oar restart --now` once.** The supervisor of
  0.9.19 keeps running until systemd restarts the service. That restart ends
  running turns once; after it, restarts wait for them. Session workers
  started before it may stop at it, once; those started afterwards run in
  scopes of their own and keep running.
- **The first 0.9.20 start backs up the database.** After `oar update` or a
  `git pull` the copy's name carries the running version and says
  `pre-update-from-unknown`, such as
  `oar-0.9.20-20261103-091500-pre-update-from-unknown.db`, though it holds the
  data of the version before: earlier versions did not record which version
  ran on the data. After an update with the **Update** button it carries the
  version before. The copy needs free space for one more copy of the database.
  When the disk would keep too little free, or the backup folder holds a
  `DO_NOT_TOUCH` file, it is skipped with a warning and the start goes on;
  `oar doctor` shows the result. See [Backups](https://github.com/oar-sh/oar/wiki/Files-and-folders#backup). Backups you made by hand before
  (`copilot-pre-*`, `main-*`, `oar-pre-*`) stay where they are and are never
  counted or deleted.
- **Nothing to do for the new database name.** A relay that ran on
  `copilot.db` goes on running on it; only a new install's database is
  `oar.db`. To give it the new name, by hand and with the relay stopped:
  1. Take a backup: `oar backup --reason pre-rename`.
  2. Stop the relay fully: `oar stop`, and the systemd service or autostart,
     so nothing starts it again.
  3. Check that no program holds the files. On Linux: `fuser copilot.db*`. On
     Windows, close database browsers and Explorer previews.
  4. Make sure no `oar.db-wal` or `oar.db-shm` is there already; move one
     that is into a folder of your own.
  5. Rename `copilot.db` to `oar.db`, and `copilot.db-wal` and
     `copilot.db-shm`, where they are there, to `oar.db-wal` and `oar.db-shm`.
  6. Start the relay again. `oar doctor` then shows `oar.db`. Scripts of your
     own that open `copilot.db` by path need the new name first.
- **Going back to 0.9.19 on `copilot.db` needs no step.** Migrations 0035 and
  0036 only add a column, two tables and an index. 0.9.19 opens the database
  as it is and ignores them, so a session's plan-only lock does not hold on
  0.9.19, and the token counts kept so far are there again at the next 0.9.20
  start. Turns run on 0.9.19 book no tokens.
- **Going back to a version before 0.9.20 on `oar.db`**, a new 0.9.20 install
  or one renamed by hand: stop the relay fully, make sure no `copilot.db-wal`
  or `copilot.db-shm` is there already, rename `oar.db`, `oar.db-wal` and
  `oar.db-shm`, those that are there, to `copilot.db`, `copilot.db-wal` and
  `copilot.db-shm`, then start the earlier version. Skipped, the earlier
  version starts on a new, empty `copilot.db`. Back on 0.9.20, that one is set
  aside if nothing was done on it, and the start stops with both names, exit
  code 78, if something was; see
  [Two database files](https://github.com/oar-sh/oar/wiki/Files-and-folders#two-databases).
- **After going back to an earlier version and up again, run `oar backup`
  before the upgrade.** Versions before 0.9.20 do not record that they ran, so
  the second upgrade sees no version change and takes no copy.
- **To restore a backup**, see [Restore a database
  backup](https://github.com/oar-sh/oar/wiki/Troubleshooting#restore-backup).
- Node.js 22.13 or newer is still enough.

<a id="upgrade-0-9-19"></a>

### 0.9.19 <kbd>Added in 0.9.19</kbd>

- **No migrations.** Going back to 0.9.18 needs no step: 0.9.18 ignores
  `heapLimitMb`, and the `diagnostics` folder stays as it is.
- **The relay now has a [heap limit](https://github.com/oar-sh/oar/wiki/Troubleshooting#out-of-memory)**
  and writes a heap snapshot to `diagnostics` in the data folder when it nears
  it. A snapshot holds the access token and the API keys: never share one as
  it is.
- **Stop `oar` and start it again once after the update.** The process that starts and watches the relay keeps the code it started with: a restart by the update, from the web UI, or by `oar restart` without the systemd service only starts the relay inside it again. Until that process starts on 0.9.19, the relay runs without the heap limit, `heapLimitMb` and the heap snapshot, and a relay that runs out of memory still stays down. Under the Linux systemd service, run `oar restart`; otherwise run `oar stop`, then `oar start`. For a relay that `oar copilot` started, end that session and start it again.
- **Agent sessions started before 0.9.19 keep their provider list.** Their
  workers keep running through the update, with the `relay_tool` they started
  with. That list is the one 0.9.19 has, so nothing changes now; it lacks the
  providers a later update adds until the session's worker restarts, for
  example after **☠️ Kill session** in the `⋯` menu.
- Node.js 22.13 or newer is still enough.

<a id="upgrade-0-9-18"></a>

### 0.9.18 <kbd>Added in 0.9.18</kbd>

- **Migrations 0031 to 0034** run by themselves on the first start: 0031
  stamps each queued message with its provider, 0032 adds the columns of the
  [billing switch](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing), and 0033 and
  0034 add the tables of the [Claude API usage
  card](https://github.com/oar-sh/oar/wiki/Claude-API#usage-card). An older version ignores the
  new columns and tables. The two triggers 0031 puts on the queue table keep
  stamping its new column there, which does no harm.
- **The agent tool is now called `relay_tool`.** If your own instructions,
  permission rules or hooks name `remote_relay` or `mcp__relay__remote_relay`,
  change them to `relay_tool` or `mcp__relay__relay_tool`. See [The
  name](https://github.com/oar-sh/oar/wiki/relay_tool#name).
- **Before you go back to 0.9.17, switch Claude chats on the Claude API key
  back to Subscription.** 0.9.17 does not know Claude API: it binds a chat
  of a provider it does not know to Copilot, so a chat left on the key runs
  as a Copilot chat there. That includes a chat that started on the
  subscription and was switched to the key.
- **Going back to 0.9.17 turns hooks back on in DeepSeek chats.** They run
  the hooks and status line of their settings folders again; see
  [Folder settings cannot reroute DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#settings-pin).
- Node.js 22.13 or newer is still enough.

<a id="upgrade-0-9-17"></a>

### 0.9.17 <kbd>Added in 0.9.17</kbd>

- **Migrations 0024 to 0030** add the tables of the [DeepSeek usage
  card](https://github.com/oar-sh/oar/wiki/DeepSeek#usage-card): the spend by model and by day,
  the balance it measures against and, in 0030, the figures of an [imported
  usage export](https://github.com/oar-sh/oar/wiki/DeepSeek#import-usage-export). They run by
  themselves on the first start, also on a relay that never uses DeepSeek,
  and touch no table an older version uses. An older version ignores them.
- **A Claude login token in the relay's environment
  (`CLAUDE_CODE_OAUTH_TOKEN`) reaches only Claude and Claude Cloud workers.**
  Copilot, OpenAI, Cursor, Grok and DeepSeek workers are started without it,
  with or without tmux. See [Which variables reach the
  agents](https://github.com/oar-sh/oar/wiki/Environment-variables#workers).
- **`ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` in the relay's environment
  reach no worker.** Claude chats that ran on such a key now run on the
  host's Claude login. If the host has none, sign in with
  [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude#relogin) under **Settings → Providers
  → Claude**. See [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#claude).
- **A relay started from inside a Claude Code session no longer hands that
  session to its workers.** Its variables are dropped for every worker, also
  under a tmux server that still carries them. Your own `CLAUDE_CODE_*`
  settings stay. See [Which variables reach the
  agents](https://github.com/oar-sh/oar/wiki/Environment-variables#workers).
- **A session that joins a group you ordered by hand comes first** in the
  group, no longer last. See [Session groups](https://github.com/oar-sh/oar/wiki/Session-groups#order).
- Node.js 22.13 or newer is still enough, and no setting or `config.json` key
  needs changing.

<a id="upgrade-0-9-16"></a>

### 0.9.16 <kbd>Added in 0.9.16</kbd>

- **Three database migrations** run by themselves on the first start: 0019
  (the [subscription options](https://github.com/oar-sh/oar/wiki/relay_tool#subscribe-options)
  and the watcher's own prompts), 0020 (the switch [**Agents in this
  conversation may start sessions**](https://github.com/oar-sh/oar/wiki/Agent-sessions#may-create)) and 0021 (which
  [session groups](https://github.com/oar-sh/oar/wiki/Session-groups#agents) an agent made, and your groups an agent emptied).
  They only add columns and a table. Going back to an older version needs no
  data change: it ignores them, keeps the one-level rule, and removes an
  empty group at its start as before.
- **Migration 0022** adds the table for [scheduled prompts](https://github.com/oar-sh/oar/wiki/Scheduled-prompts), with where
  each schedule's messages come from (`origin_json`, with their hops) and when
  a firing was held for you (`held_since`). It runs by itself on the first
  start, together with 0019 to 0021.
- **Migration 0023** adds the table for [questions that don't block](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox)
  (`relay_asks`). It runs by itself on the first start as well. Going back to
  an older version ignores it.
- **Subscriptions that take `question_asked`** also get `question_answered`,
  your answer to an ask, from now on.
- **The loop guard counts only your own messages as yours.** Before 0.9.16 a
  relay event, the usage-limit follow-up or the note after a restart reset the
  count of prompts an agent may send other agents before you are asked, so two
  agents that watched each other could go on without you. Now only a message
  you write resets it, and agents in such a loop ask you sooner. See
  [the rules](https://github.com/oar-sh/oar/wiki/Agent-sessions#rules).
- **Agents passing arguments an action does not take:** `create_session` and
  `update_session` now refuse the call and change nothing; the other actions
  still run and name them in `ignored`. See [Actions](https://github.com/oar-sh/oar/wiki/relay_tool#actions).
- **A watcher that waited for its own prompt's reply** no longer gets that
  turn's `turn_end` as an event as well.
- Node.js 22.13 or newer is still enough, and no setting or `config.json` key
  needs changing.

<a id="upgrade-0-9-15"></a>

### 0.9.15

- **From 0.9.14 with a hand-made autostart task on Windows:** switching to
  boot mode in 0.9.14 could delete an existing task of the same name
  (`oar-relay`, or the one from before the rename) without a copy. 0.9.15
  keeps such a task and asks for `--replace`, which saves a copy first. If a
  task of yours is already gone, OAR has no copy of it.
- **Switching autostart no longer replaces anything OAR did not make.** A
  boot task or launcher edited by hand, a task someone else made, the boot
  task from before the rename and a hand-made Startup entry now stop the
  switch, in the web UI as in `oar autostart`, where 0.9.14 replaced them.
  `oar autostart <mode> --replace` replaces them, keeping a copy of each. See
  [Entries OAR did not make](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-hand-made).
- **New commands:** `oar autostart` and `oar uninstall`, and `oar setup` asks
  for the autostart mode on Windows. See [The oar command](https://github.com/oar-sh/oar/wiki/The-oar-command#autostart).
- **The package is smaller:** the developer READMEs, `server/README.md` with
  the HTTP API and the web-relay extension's, are no longer in it. They are in
  the [repository on GitHub](https://github.com/oar-sh/oar).
- Node.js 22.13 or newer is still enough, and no setting or `config.json` key
  needs changing.

<a id="upgrade-0-9-14"></a>

### 0.9.14

> [!WARNING]
> **Windows autostart, or a relay a plain gh copilot started: save your data first**
>
> Before 0.9.14, a relay that Windows autostart started, or that a plain
> `gh copilot` started after `oar copilot` had installed its extension, ran on
> the database and uploads *inside the installed package*, and `npm install -g`
> deletes them with the old version. A relay you only started with
> `oar start`, `oar restart` or the Linux service already ran on the OAR data
> folder and needs none of the steps below.

0.9.14 copies that data first, while it installs, to
`rescued-package-data/<time>/` in the OAR data folder (`%APPDATA%\oar\data`,
`~/.oar/data`), and the relay takes the copy over at its next start. npm 10
and 11 run that copy (11.21 with a warning), and if it fails they put the old
version back with its data. npm 12 skips it unless `@oar-sh/oar` is allowed:
the install then succeeds and the old data is gone. With
`strict-allow-scripts`, npm 11 and 12 refuse the install and change nothing.
An `allow-scripts` entry in `.npmrc` does not help the **Update** button or
`oar update` of 0.9.13, because their own `--allow-scripts` replaces it. To
be safe, do this update by hand:

1. Close every `gh copilot` session (its extension starts the relay again),
   then run `oar stop` and wait until `oar status` says it is not running. If
   0.9.13's `oar stop` does not stop a relay the system-startup launcher
   started, end the relay before installing: end the relay's processes in Task
   Manager (node.exe running OAR).
2. Run `npm root -g` and open `<that folder>/@oar-sh/oar/server` (usually
   `%APPDATA%\npm\node_modules\@oar-sh\oar\server`). Copy **both** the `data`
   and the `uploads` folders, with every file in them, to a safe place.
3. Update with npm's install scripts allowed:
   `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   Never update with `--ignore-scripts`: it skips the copy and the native
   modules (better-sqlite3, koffi), so the relay cannot start afterwards.
4. Before you start the relay, copy both folders back into the same `server`
   folder.
5. Run `oar start`. In `relay-console.log` in the OAR `logs` folder, look for
   `[data] Brought over the database …`: your conversations should be back. A
   database that was already in the OAR data folder is kept in
   `backups/<time>/` in the OAR folder (`%APPDATA%\oar`, `~/.oar`). The folder
   brought over keeps its database as `copilot.db.adopted-<time>`; the others
   looked at keep theirs as `copilot.db.older-<time>`. Nothing is deleted.
6. If the relay stops with `[data] Not starting: each database has changes
   newer than the other's`, both hold work. The line names both folders; one
   may be under `rescued-package-data/<time>/data`. Pick the one to keep, move
   the other one's `copilot.db`, `copilot.db-wal` and `copilot.db-shm` into a
   folder of your own (do not delete them), then run `oar start` again.
7. If you already updated without saving and nothing was copied, OAR cannot
   recover the database from the package.

Also in 0.9.14:

- **A relay that cannot run on its data stops with exit code 78**: when
  another relay holds its lock, when two databases both hold newer work, or
  when its data or upload folder cannot be created. The line before the exit
  says which and what to do. A systemd unit written by `oar service install`
  of 0.9.14 does not restart it; run `oar service install` again to get that
  unit. See [One relay per data folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#lock).
- **A large database takes minutes to bring over.** The relay logs its size,
  progress at least once a minute and each step's time, and `oar start` says
  meanwhile that it is still bringing it over. Do not start a second relay.
- **Windows autostart** now waits up to 5 minutes for `%TEMP%` and the data
  drive, and the first start after the update brings a generated entry or
  launcher up to date. See [Autostart](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#windows-data).
- **Cursor agent stores** move to `cursor-agents` in the data folder, and
  **uploads follow `dataDir`**; uploads an earlier version left in
  `server/uploads` or in the state folder's `uploads/` are still read where
  they are. See [Files and folders](https://github.com/oar-sh/oar/wiki/Files-and-folders#outside).
- Node.js 22.13 or newer is still enough.

<a id="upgrade-0-9-13"></a>

### 0.9.13

- **Migration 0018** adds the table that keeps the task consoles across a
  relay restart, and runs by itself on the first start. The finished rows the
  relay before this update held in memory are lost one last time at the
  restart into it. Node.js 22.13 or newer is still enough.
- **New settings** in **Settings → General**: **Ask after a queued relay
  restart has waited** (30 minutes by default) and **After a relay restart,
  tell interrupted sessions to carry on** (off by default). A new
  notification, **Queued relay restart waited its maximum time**, is on by
  default. See [Settings](https://github.com/oar-sh/oar/wiki/Settings#general) and [When the
  wait is long](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#max-wait).
- **Watching agents:** a subscription that named no events now leaves out
  shell commands that ended well; finished sub-agents and failures still wake
  it. One that named its events keeps them. Name `task_finished` to get every
  task end. See [The default events](https://github.com/oar-sh/oar/wiki/relay_tool#default-events).
- **Scripts that post a message without a model** to an existing
  conversation now get the conversation's own model, effort and mode instead
  of the relay's first model, or a `409` with the code
  `CONVERSATION_MODEL_UNAVAILABLE` when that model has left the catalog. See
  [Models and reasoning](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#agents).
- **Agents that pass a model** to `relay_tool` must use an id the target
  lists; an unknown one is now refused with `REMOTE_RELAY_UNKNOWN_MODEL`. See
  [Which models are accepted](https://github.com/oar-sh/oar/wiki/relay_tool#models).

<a id="upgrade-0-9-12"></a>

### 0.9.12

- **Migration 0017** adds two indexes for the history of long conversations
  and runs by itself on the first start. Node.js 22.13 or newer is still
  enough, and no setting or `config.json` key needs changing.
- **Two new settings** in **Settings → General**: **Mark a background task as
  quiet after** (10 minutes by default, for the relay) and **Messages kept per
  conversation for switching back** (200 by default, in each browser). See
  [Settings](https://github.com/oar-sh/oar/wiki/Settings#general).
- **Claude background commands** may run for 2 hours by default and up to 8
  when Claude asks: **Settings → Providers → Claude → Claude background
  command limit**. OAR now sets `BASH_DEFAULT_TIMEOUT_MS`,
  `BASH_MAX_TIMEOUT_MS` and `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` for its
  Claude sessions, so values of these in the relay's environment no longer
  apply. See [Background command limit](https://github.com/oar-sh/oar/wiki/Claude#background-limit).
- **Sessions that run while you update** keep their agent until it starts
  again, and show no output in a command's console until then. See
  [Sessions that were running](#sessions).

<a id="upgrade-0-9-11"></a>

### 0.9.11

- **Behind a reverse proxy on another machine, set `trustProxy` and
  `allowedOrigins`.** 0.9.11 is the first release that checks the origin of
  the live connection and reads the client address, host and scheme from
  `X-Forwarded-*` headers only when the proxy is trusted. A proxy or tunnel on
  the relay's own machine is trusted already. For one on another machine, or
  one that rewrites the `Host` header, add the two keys to `config.json` and
  restart the relay. Without them the page loads but gets no live updates,
  and every client shares the proxy's address and its sign-in lockout. See
  [A proxy on another machine](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#other-host).
- **Ten wrong tokens from one address within a minute answer `429`** until
  the minute is over. Requests from the relay's own machine that nothing
  forwarded are never counted. See [Protections on sign-in](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections).
- **`?token=` works on the page address only.** Scripts that fetch API, file
  or asset addresses with `?token=` must send `Authorization: Bearer <token>`
  instead, or the cookie; a Socket.IO client passes it as `auth.token`. See
  [Ways to present it](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#present).
- **Restart web relay, cancelling a queued restart and Empty queue need only
  the token**, from any signed-in device. The session-worker socket and the
  run of image operations answer only requests from the relay's machine that
  no tunnel or proxy forwarded. See
  [Endpoints only the relay's machine may use](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#localhost-only).
- **Four database migrations** (previews, session groups, the place in a
  group, the share access log) run by themselves on the first start. Node.js
  22.13 or newer is still enough.
- **Dependencies are pinned.** The packages OAR uses directly, the Claude,
  Copilot and Cursor SDKs among them, are installed in the exact versions the
  release was tested with; a newer one arrives with an OAR update.

<a id="changelog"></a>

## What changed

The changelog is on [oar.sh](https://oar.sh/#changelog) and in the repository as
`CHANGELOG.md`. Each release also has release notes on GitHub, which the
**release notes** link in **Settings → General** opens. Steps an update needs
from you are under *Upgrade notes* in a release's entry, when it has any.

<a id="troubleshooting"></a>

## If it does not work

| What you see | What to do |
|---|---|
| The check finds nothing | Press **Check for updates** and read the line next to it. `Update check failed — the update server could not be reached` means the relay host did not get an answer from oar.sh within 5 seconds; check its network and proxy. `Never checked.` after pressing it means the same |
| The switch and the button are disabled | `OAR_NO_UPDATE_CHECK=1` is set for the relay. Unset it and restart the relay, or use `oar update --to <version>` |
| `Could not fetch <url>.` from `oar update` | The terminal cannot reach the manifest, or `OAR_UPDATE_MANIFEST_URL` is wrong. Try `oar update --to <version>` |
| The update fails with a permissions error (`EACCES`) | npm cannot write to the folder the package is in. Do not use `sudo`. Run the installer on macOS or Linux, or give your user a global npm folder it owns; see [Install](https://github.com/oar-sh/oar/wiki/Install#npm) |
| The update ran but the relay did not come back | The restart waits for running turns; look for the banner and wait or cancel it. If the relay is down, start it with `oar start` and read the log in the relay's [log folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs) |
| The version is unchanged after an update | The line `Update to <version> did not apply.` and the log under it say why. Run `oar update` from a terminal, or `oar update --to <version>`, and watch npm's output |
| `oar update` says `Already up to date` on a beta you want to leave | Use `oar update --to <stable version>` |
| `Update failed: @oar-sh/oar@<version> is installed, but its SQLite binding did not build …` | <kbd>Added in 0.9.23</kbd> Termux, 32-bit ARM or FreeBSD: the build tools are missing or the build broke. The relay keeps running. Install Python 3, make and a C++ compiler, on Termux `pkg install python clang make`, run `oar build-native`, then restart the relay |
| <kbd>Added in 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (…)`, or from `oar update` `Not updated to <version>: its SQLite binding could not be built here (…).` | Termux, 32-bit ARM or FreeBSD: a build tool is missing. Nothing was installed and the relay runs on. Install what the message names (node-gyp with `npm install -g --ignore-scripts node-gyp`; Python 3, make and a C++ compiler, on Termux `pkg install python clang make`), then update again |
| <kbd>Added in 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (…)`, or from `oar update` `Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.` | The new version's binding failed to build and its better-sqlite3 differs from the running one, so the running version was installed again with its binding; the relay runs on. The build's output is in the **Update log**. Fix what it names, then update again |
| **Update** is missing | The relay runs from a git checkout, the update was dismissed, or no newer version is known yet. Press **Check for updates** first |
| After the update, a Claude or Cursor chat shows `Installing the … SDK` | <kbd>Added in 0.9.24</kbd> The relay downloads the new release's agent SDK once. The message runs when the download is done. See [Agent SDKs](https://github.com/oar-sh/oar/wiki/Troubleshooting#agent-sdks) in Troubleshooting |

---

<sub>This page mirrors <a href="https://oar.sh/docs/updates/">oar.sh/docs/updates/</a>. Changes made here are overwritten.</sub>
