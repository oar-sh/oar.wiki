<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A relay has one person who answers for it: you. Since 0.9.27 everything else
that talks to the relay has a credential of its own with less reach. Agents
get a token of their own, each browser holds a session instead of the relay
token, and paired relays sign in with keys. This page says what each one may
do, what you see in **Settings → Security**, and what is still open. For what
a relay exposes at all, see the [Security overview](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not).

<a id="credentials"></a>

## Who holds what

| Credential | Who holds it | What it opens |
|---|---|---|
| The relay token | You, in your password manager. The relay keeps only its hash | Everything. You sign a browser in with it and pair relays with it |
| A browser session | Each signed-in browser, in its cookie, with a proof key in the page's storage | What you can do in the web UI |
| An agent token | Every session (`OAR_AGENT_TOKEN`), and the `oar` command | The routes agents need, none of yours |
| A relay key | A paired relay, one key per direction | Only the routes relays call each other on |
| A sign-in link | Whoever you give it to, once, for 10 minutes | One new browser session |
| <kbd>Added in 0.9.39</kbd> A browser link key | A [linked browser extension](https://github.com/oar-sh/oar/wiki/Browser-link), on the relay's machine. The relay keeps only its hash | The extension's socket, nothing else |

<a id="agent-tokens"></a>

## What agents may do, and what is yours

Every session's environment gets `OAR_AGENT_TOKEN`, a token bound to that
session's conversation. The session's worker, its CLI and its tools, and OAR's
own agent tools call the relay with it. Agents no longer find the relay token
anywhere: not in the environment, the command line, `config.json`, the logs or
a transcript.

An agent token may:

- read sessions, settings and usage;
- <kbd>Added in 0.9.47</kbd> prompt a session only through `relay_tool` `send` (see
  [Prompts from agents and scripts](#prompts));
- <kbd>Added in 0.9.47</kbd> for its own session and the sessions it started only: stop
  a turn, a sub-agent or a background task, archive, compact, relaunch and
  rename it, change its workspace root or draft, and move it into an
  existing [group](https://github.com/oar-sh/oar/wiki/Session-groups) or out of one. On any
  other session these answer 403 and change nothing: `AUTH_RELAY_TOOL_REQUIRED`
  names the `relay_tool` action that does it under the rule for agents
  (`update_session`, `archive`, `stop`), the rest is yours;
- run its own turns;
- <kbd>Added in 0.9.46</kbd> change a session's mode, model, effort, auto-compact window
  or thinking only through `relay_tool` `update_session`, under the rule for
  agents: the route the composer uses answers an agent token 403
  `AUTH_RELAY_TOOL_REQUIRED`;
- put up its own question and plan cards;
- <kbd>Added in 0.9.47</kbd> write to you in Telegram with `relay_tool` `notify`,
  through the [bots linked to its own session](https://github.com/oar-sh/oar/wiki/Telegram-bots#notify)
  only, at most 10 messages per session in an hour (429
  `NOTIFY_RATE_LIMITED`). An archived or import session is refused. Which
  link sends what is your setting alone;
- use [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool), relay events
  and schedules;
- use files, drives, git and uploads, and its own conversation's
  [previews](https://github.com/oar-sh/oar/wiki/Previews);
- <kbd>Added in 0.9.34</kbd> through `relay_tool`, make a new group only with your
  [leave](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups);
- [queue a relay restart](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#queued) with a
  reason, and cancel it.

These are yours alone, and an agent token gets `403 AUTH_PERSON_REQUIRED`:

- **answering or dismissing any question card**, an ordinary one of another
  conversation included, a [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check),
  an approval card or a plan card. `relay_tool`'s `answer_question` says *Only
  the person can answer questions; ask them in the relay UI*;
- the [Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox);
- settings, provider logins, pairings, push devices and shared links;
- deleting a session, and making, renaming or deleting groups;
- a restart now, a plain shutdown, updates and installs;
- the live connection of the web UI.

A session's token acts for that session only: `relay_tool` refuses a call for
another conversation (`AUTH_CONVERSATION_MISMATCH`), and an agent starts new
sessions only through `relay_tool`'s `create_session`, where your **Allow**
and the session cap apply. When an agent sets `owner_approved`, the relay
ignores it.

Scripts you run on the relay host use the same tokens: inside a session,
`Authorization: Bearer $OAR_AGENT_TOKEN`; outside one,
[`oar agent-token`](https://github.com/oar-sh/oar/wiki/The-oar-command#agent-token) prints a token.
Neither is the relay token. A script that sends no token gets `401` *The relay
token is no longer in the config; use OAR_AGENT_TOKEN*.

<a id="prompts"></a>

### Prompts from agents and scripts <kbd>Added in 0.9.47</kbd>

An agent prompts a session only through `relay_tool` `send` (relay "this"
and the session's id), where the loop guard, the hop and rate limits, the
ask-mode card and the model check apply. A direct `POST /api/message` with an
agent token, and a billing switch with a message, answer `403
AUTH_RELAY_TOOL_REQUIRED` before anything is stored, switched or unarchived:
for every session, the agent's own included, and for the token
`oar agent-token` prints. A `cd …` message to a session that is not the
agent's own or one it started is refused the same way.

A script on the relay host can use `relay_tool` too: the token of
`oar agent-token` on `POST /api/remote-relays/tool` with
`{ "conversationId": "<the session it acts for>", "action": "send", "args": { "relay": "this", "session": "<the target>", "text": "…" } }`.
This works while **Agents may start and use sessions on this relay** is on.

**Direct prompts from host scripts** in **Settings → Security**, off by
default, lets that token, and no session's token, prompt a session with
`POST /api/message` itself. Such a prompt skips the loop guard, the hop and
rate limits, the ask-mode card and the model check. It is queued as the
session stands: a model, effort, mode, provider or billing other than the
session's, a context tier or image options answer `409
HOST_SCRIPT_SEND_CHANGE`, an archived session `409 HOST_SCRIPT_SEND_ARCHIVED`,
and nothing is stored. A busy session gets it as it gets a prompt of yours.
The relay reads the switch at every send, so a change applies at once; only
you can see or change it. While it is on, any process on the host that can
run `oar agent-token` can prompt your sessions, an agent with a shell among
them.

<a id="browser-sessions"></a>

## Browser sessions

Signing in exchanges the relay token once, at the sign-in box or through a
sign-in address, for a session of that browser. From then on the browser's
cookie holds the session, never the token, and the relay keeps only a hash of
it.

- **Lifetime.** A session lasts 30 days after its last use and 400 days at
  most. The relay keeps at most 50; a new one pushes out the one used least
  recently.
- **The proof key.** Signing in also gives the page a second secret, which it
  keeps in its own storage and sends with every request. A browser sends the
  relay's cookie to every port of the relay host, so a dev server an agent runs
  there receives it when you open that server. Without the proof key the
  cookie opens nothing but the attachments, generated pictures and media a
  browser loads by itself (see [What this does not close](#not-closed)).
  Clearing the site's data in the browser removes the key: that browser signs
  in again.
- **The key stays with the relay.** The page sends the proof key only to the
  relay's own address, port included, under `/api/`. A picture an agent puts
  in a reply from another address, another port of the relay host included,
  never gets it, and has no 🖍️ in the viewer.
- **Files by path.** A file the page opens by its path (a picture, a video, a
  download, a PDF in a new tab) carries a file capability, `k`, in its
  address. The page asks for it with its proof key. It opens that one file,
  only together with this browser's cookie, for at most 10 minutes, and the
  page renews it as needed, so a long video goes on. A file link copied out of
  the page stops working after that. A wrong or expired `k` gets `403
  AUTH_FILE_CAPABILITY`, the same answer whatever the path, so it tells
  nothing about the files.
- **Media addresses carry a tag.** The [media
  gallery](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#gallery) hands out every address with a
  tag `t`; a media address without its tag gets `404`, whoever asks, so a
  copied cookie cannot walk through the media. The tag does not expire, but
  when `relay-secrets.json` is replaced, old media addresses stop working and
  the gallery hands out new ones.
- **Browsers from before 0.9.27** hold the token in their cookie. That cookie
  opens nothing any more: when the page starts, it trades the cookie once for
  a session and its proof key, without the sign-in box. A tab left open from
  before the update runs the old page and needs one reload.
- **Signed out.** A browser whose session no longer counts shows *This
  browser was signed out* on its sign-in page; a notification you answer from
  it says *Signed out, open OAR*.
- **Scripts make no sessions.** A request with the relay token in an
  `Authorization` header acts as you without a session and never adds a
  browser to the list.

<a id="settings"></a>

### Settings → Security

**Settings → Security** is about who can use this relay. Agents and paired
relays cannot open it.

- **Browsers signed in** lists every browser with a session here, this one
  first and tagged *this browser*: its name (from the browser and system it
  reported, until you **Rename** it), when and how it signed in (the relay
  token, a sign-in link, the terminal, or carried over from before sessions),
  when it was last seen and its last address. A browser whose last request
  reached the relay from its own host through a proxy or tunnel there shows
  *this host (forwarded for …)*, with the forwarded address in brackets.
- **Sign out** on a row ends that browser's session at once, closes its live
  connection and stops its push notifications. **Sign out all other
  browsers** keeps only this one; **Sign out this browser** brings up the
  sign-in box here. Each asks first.

<a id="new-signins"></a>

### New sign-in notices

When a browser signs in with the relay token, a sign-in link or the terminal,
every other signed-in browser is told before the sign-in completes:

- one row in the banner under the header, however many there are: *New
  browser signed in: <name>, <address>, via …*, with **Sign it out** and
  **Got it**, or *3 new browsers signed in (latest: …)*. **Show all** opens
  the list over the conversation, each browser with how and when it signed in
  and **Sign it out**; one **Got it** dismisses them all;
- a push notification *New browser signed in*, also while a device has the
  app open, to every device that holds a session other than the new one. It
  has a **Sign it out** action, and a tap opens **Settings → Security**.
  Several within 5 minutes replace one another. The switch is **A new browser
  signed in** in [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Push-notifications).

A sign-in that reaches the relay from its own host through a proxy or tunnel
there shows *this host*, with the forwarded address in brackets, never that
address alone.

The relay keeps the notices for 7 days. Each browser dismisses them for itself
only, so a new session cannot hide its own sign-in from the others. A browser
that signs in again sees the notices of the last 7 days again, the ones it had
dismissed included. A terminal sign-in's notice stays while that browser is
signed in, however many sign-ins follow.

<a id="another-device"></a>

## Sign in another device

You no longer need to type the relay token on a phone.

1. On a signed-in browser, open **Settings → Security → Sign in another
   device** and press **Make a sign-in link**.
2. Open the link on the other device, or press **Show QR code** and scan it
   with that device's camera.

The link (`…/?signin=…`) signs one browser in, once, within 10 minutes. The
tab shows how long it has left. Whoever opens it first is signed in, so show
or send it only where you alone can see it. The QR code hides again after a
minute, when you leave the page or close Settings, once the link is used or
expired, and on **Hide QR code**. A new link ends the previous one, and a
restart of the relay ends it too.

On the relay host, [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/The-oar-command#url)
prints such a link and its QR code in a terminal, for the address a phone
reaches. The relay makes at most 3 of these in 10 minutes, and a new one
replaces the one before it, which then no longer works; the command says so.
The list of browsers says *from the terminal (oar url --sign-in)* for a
browser that signed in this way.

Two relays reached under the same host name with different ports
(`host:3333`, `host:3334`) share one sign-in cookie in a browser and sign each
other out. Give each its own host name.

<a id="relay-token"></a>

## The relay token

The relay token is the person's credential: keep it in your password manager.
The relay keeps only its hash, in `relay-secrets.json` in the data folder; see
[Where secrets live](https://github.com/oar-sh/oar/wiki/Files-and-folders#secrets). New tokens
start with `oaro1_`; a token from an earlier version keeps working.

- **It is shown once.** [`oar setup`](https://github.com/oar-sh/oar/wiki/The-oar-command#setup) in
  a terminal shows a new token once, with a sign-in link and a QR code.
  Without a terminal (a service, a script, an agent)
  nothing prints a token, because that output lands in logs agents can read.
- **`oar url` prints no token.** The relay cannot: it holds only the hash.
- **Lost it?** Sign in another device from a browser that is still signed
  in, or replace the token. With no browser signed in, run `oar setup
  --new-token` in a terminal on the relay host.

<a id="rotate"></a>

### Generating a new relay token

**Settings → Security → Relay token** says whether a token is set, that the
relay keeps only its hash, and when it was made or last replaced.
**Generate new relay token** asks first, *The current token stops working at
once. Signed-in browsers stay signed in; agents keep working.*, then shows
the new token once:

- hidden until you press **Show**, with **Save in password manager** (your
  password manager offers to keep it, under the relay's name), **Copy** and
  **Copy pairing link**;
- when the old token was last used by something other than a browser page,
  such as a script or an older paired relay, and from which address;
- the paired relays that still call with the old token, each with **Open
  there**, which opens that relay's **Settings → Relays** with **Add a relay**
  ready for the pairing link. Relays that sign in with a key keep working and
  are not listed.

Closing the dialog removes the token from the page. Clear your clipboard
after pasting it: clipboard history keeps it.

What changes at once: the old token stops working. Signed-in browsers stay
signed in, agents, their tokens and session workers carry on, and keyed
paired relays keep working. A script that sent the old token needs the new
one, or better `OAR_AGENT_TOKEN`. In a terminal, `oar setup --new-token` does
the same after you type `NEW`, and restarts the relay.

A relay that 0.9.26 or older started through `oar copilot`, or one started
with a manual `--token`, keeps the old token on its supervisor's command line
until it is stopped and started once. Do that before you generate a new token;
see [Upgrade notes](https://github.com/oar-sh/oar/wiki/Updating-OAR#upgrade-0-9-27).

<a id="banner"></a>

### The banner and the Recommended dot

After the update to 0.9.27 a banner under the header says *Your relay token
was readable by agents until this version. Generate a new one.* **Generate new
token** opens the dialog above; **Dismiss** hides it, once for the whole
relay. While a new token is still recommended after you dismissed the banner,
the **Security** tab keeps a small dot and the token row a *Recommended* tag,
until you replace the token.

The banner also says *The relay token was changed outside OAR* when the token
changed without the relay doing it: an `authToken` put back into
`config.json`, or a changed `relay-secrets.json`. Dismiss it if it was you;
otherwise generate a new token. Only your own signed-in page shows it, never
a shared view.

<a id="protected-files"></a>

## Files the relay never serves

Whatever the credential, the relay token included, OAR's file routes never
serve or change the relay's own files: `relay-secrets.json`, the database
(`oar.db` with its `-wal` and `-shm` files, its backups and a backup being
written) and `config.json`. They answer `403 FILE_PROTECTED`. The [file
browser](https://github.com/oar-sh/oar/wiki/The-file-browser#changes) cannot rename, move or delete them,
nor a folder that holds one, and the media gallery never serves one a message
names. A link or a hard link to one of them is refused too. This keeps them
out of the file routes only: an agent's own shell can still read them (see
[What this does not close](#not-closed)).

<a id="paired-relays"></a>

## Paired relays

[Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) no longer keep each
other's relay token. With 0.9.27 or later on both, pairing uses the token from
the other relay's pairing link once, to exchange keys. From then on each relay
signs in to the other with its own key, which opens only the routes relays
call each other on: never settings, files, pairing, a session's billing, or
answering a card or an ask through its own route (`403
REMOTE_RELAY_PEER_SCOPE`). <kbd>Added in 0.9.44</kbd> Your answers from a paired relay's
Inbox come in on its answer route alone, checked by the card's kind
against this relay's level for that relay: **prompt** for asks, questions,
plan cards and project moves, **full** set by this relay's owner for approval
cards and Claude Cloud permissions. An agent's call there is refused, and a
Safety check is never answered there. Replacing a
relay's token no longer breaks a keyed pairing. Relays paired before switch to
keys by themselves within about a minute once both run 0.9.27.

- **Two-way.** With **Also add this relay there** checked, each relay gets a
  key from the other.
- **One way.** Unchecked, the token from the link is used for the add alone,
  in memory, and never kept. The other relay gives this one an inbound-only
  key and lists it as **Inbound only**: it never calls this relay, and its
  **Remove** revokes the key at once. Here the row says **One way**.
- **The token while you add.** With 0.9.27 on both, the token from the link
  is held in memory only while the add runs, and never written to the
  database once a key works. Only an add that ends without a working key (an
  older relay, or a failed exchange) stores it, until a key works. A token
  stored and dropped like that can stay readable in the database's free pages
  and its `oar.db-wal` until SQLite reuses them; if that matters to you,
  replace that relay's token.
- **Re-pair** in **Settings → Relays** exchanges keys again in one click.
  When nothing this relay holds works there any more, or the other relay is
  older, it opens **Add a relay** with the address filled in: paste that
  relay's pairing link and the entry is updated in place.
- **Renew key** and **Revoke key** act on one relay. Keys renew by themselves
  every 30 days. A revoked key stays void until you renew it, or until that
  relay is added again from this relay's pairing link, which gives it a
  working key again. Only removing the relay *and* generating a new relay
  token lock it out for good.

<a id="origins"></a>

### Verified and claimed origins

A prompt from a paired relay names the relay whose key signed it in, under
the name you gave it here, never what the request says about itself.

- **Verified.** A prompt that came in on a key. It may do what the
  [limits](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#limits) allow.
- **Claimed.** A relay without a confirmed key here (an OAR older than
  0.9.27, or a key not confirmed yet) still reaches its sessions, but its
  prompt shows a **claimed** tag, the agent reads "(unverified)" in its header
  line, and it opens nothing: no reply access, no hop allowance, no push
  suppression, no asks or watches. The sending agent is told why. Prompts
  stored before 0.9.27 read as unverified too.
- **Refused claims.** A key that claims to be another relay is refused
  (`REMOTE_RELAY_ORIGIN_MISMATCH`), and so is any other credential that
  claims to be a relay that has a key (`REMOTE_RELAY_PEER_KEY_REQUIRED`).
  Each refusal is logged and counted on that relay's row, *N refused claims
  since start*, and the first one per relay puts a notice in the Inbox.
- **A changed identity is held.** Once a relay has a key, or this relay holds
  a key from it, its address and relay id are pinned. If they change, or
  another relay answers at its address, its keys are revoked, this relay
  sends it nothing it holds for it (the key it gave this relay, or a token),
  and nothing new is issued until you **Confirm** on its row. Setting the
  address back to the one it was keyed at lifts a hold that only the address
  change set.

A paired relay's questions are answered on that relay, signed in there.
The Inbox shows them read-only with **Open there**, and for a relay on 0.9.27
with option buttons that open the question there in a small window; see
[Questions and the Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox).
<kbd>Added in 0.9.44</kbd> When that relay lets this one answer them, they are answered
in the Inbox here as well; see [A paired relay's
cards](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#paired-answers).

<a id="browser-link"></a>

## Browser link <kbd>Added in 0.9.39</kbd>

A [linked browser extension](https://github.com/oar-sh/oar/wiki/Browser-link) holds a key
of its own, `oarb1_…`, which it gets once for a pairing code, `oarbc1_…`.

- **The code** lives in the relay's memory only, works once, for 10 minutes,
  and a new one replaces the last.
- **The key.** The relay stores only its SHA-256, and that hash is a
  credential itself: the socket's handshake proves knowledge of it (an HMAC
  over a fresh nonce each way), so it is never logged, exported or answered
  by any route. The key opens the extension's socket and nothing else: no API
  route takes it.
- **Local only.** Linking and the extension's socket answer only requests
  from the relay host itself that no proxy or tunnel forwarded, never through
  the tunnels, and only from the extension's own `Origin`
  (`chrome-extension://<id>`), which the socket pins to a linked extension
  id. Wrong codes and wrong proofs count toward a lockout of their own (ten a
  minute), not the relay token's.
- **What agents reach.** Agents reach a browser only with the owner's setting
  **Agents may use linked browsers** on and your Allow on a card, see only the
  tabs you share in the extension, and act on a page (run code, navigate) only
  in a tab you shared in debug mode; a paired relay's agents only when you let
  that relay use your linked browsers.
- **The audit line.** The relay logs one line per call, refusals included
  (op, tab, link, a short conversation id, the calling relay and the answer's
  code), never its arguments or result. Each field keeps only letters,
  digits, `_`, `.`, `:` and `-`, so nothing a paired relay or the extension
  sends can start a line of its own.

<a id="pipelines"></a>

## Pipelines <kbd>Added in 0.9.45</kbd>

A [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines) runs work on the relay without you watching
each step, so its reach is set by you, not by the agents that use it.

- **Grants per pipeline.** An agent reads pipelines and runs freely. Running
  or controlling one needs your **Allow** on its card: a *run grant* runs it
  as it is, script commands included, and does not let the agent change
  them; an *edit grant* also lets it change what the scripts run, without
  asking again. A grant ends with the agent's session. Creating a pipeline
  needs the agent right **Create pipelines**. See [The run grant](https://github.com/oar-sh/oar/wiki/Pipelines#grant).
- **Holds are yours.** Only you answer a run's gate, a failed step's card, the card of a fan-out item that is out of retries, and an image-limit card, on the card or in the Runs tab; an agent token
  and a paired relay cannot. **Allow** and **Raise** on an image-limit card
  count only when you answer on this relay's own page.
- **The pipeline folder** confines where pipeline work runs: a script step's
  working directory, an executor's working directory with placeholders and
  the mirror file must lie inside it, links out of it are refused, and the
  relay never falls back to the workspace root when it is gone. Only the
  working directory is confined: a script's program may lie anywhere, and it
  runs as the relay's user. Only you set the folder; agents and paired
  relays can neither read nor change it. See [The pipeline folder](https://github.com/oar-sh/oar/wiki/Pipelines#folder).
- **What a script gets.** A script runs without a shell, with a short list of
  the relay's variables (`PATH`, temp and home folders, locale, `CUDA_*`,
  `NVIDIA_*`, a few system names) and its own `OAR_*` paths; API keys and
  everything else are left out. What it started ends with the step.
- **Secrets** for http steps are set in **Settings → Security → Secrets**
  and never shown again. Their values never leave the relay, are replaced by
  `[secret NAME]` in outputs, errors and answers, and agents and paired
  relays cannot set, read or list them. They are stored in the relay's
  database as they are, not encrypted: protect the data folder as you would
  the tokens themselves.
- **Paired relays.** *Read only* lets the other relay's agents list and read
  pipelines and runs, *Read and prompt* also run and control runs, *Full*
  also edit pipelines; the grants apply to them as well. A paired relay's
  pipelines run script steps here, or call this relay's pipelines, only when
  you tick **run pipeline scripts for it** on its row, with *Full* both ways: *Full* for it
  here, and its permission for this relay *Full* too. Such a
  script uses this relay's pipeline folder, and its refusals name this relay,
  not the folder's path.

<a id="sensitive-files"></a>

## Edits to sensitive files

Claude, Claude API and DeepSeek sessions ask you before an edit to a file that
Claude Code marks as sensitive, because a change there can alter how git, a
shell or a tool behaves: shell startup files such as `.bashrc`, `.npmrc`, and
anything under `.git/` or `.claude/`, among others. Such an edit waits on a
[Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#sensitive-files) card in
every relay mode, autopilot included, with the file and the whole change, and
**Allow once** and **Deny**. Only you can answer it: an agent token and a
paired relay's key are refused. It never allows more than that one edit, and
an unanswered card leaves the file unchanged. An agent or a paired relay that
watches the session gets only the card's fixed first line and the `File:`
line, never the change.

Reading such a file, or sending one through the relay, asks nothing, and
neither does a command that writes it in a way Claude Code does not flag. The
card is a check on the agent's edits, not a sandbox.

<a id="safe-folders"></a>

## Safe folders <kbd>Added in 0.9.46</kbd>

Claude Code asks a person before some commands, such as an `rm -rf` of the
working folder; OAR shows those asks as a
[Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check) card. **Settings
→ Security → Safe folders** lists folders in which such an ask runs without
the card when it is a delete and every path it names lies strictly below one
of them. None are listed at first.

<a href="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-safe-folders.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46" alt="OAR Settings on the Security tab at Safe folders: two folders listed, Agent worktrees at /home/dev/worktrees and /home/dev/scratch, each with Remove, and the Folder, Label and Add form below them"></picture></a>

- **Who sets them.** Only you. An agent of this relay or of a paired relay
  reads these settings without the list, and a change from one is refused
  (403) with nothing of it applied.
- **Which folders.** A full path (on Windows with its drive). Refused when
  saved: a network or device path, a path with a `.git` segment, a root, your
  home folder or a folder that holds it, and the relay's data or config
  folder or a folder in or above them.
- **Which commands.** One plain `rm` or `rmdir` (flags only `-r -R -f -d -v`,
  `--recursive --force --dir`), or one PowerShell `Remove-Item` (also `rm`,
  `del`, `ri`, `rd`, `rmdir` on Windows) with exactly one path and only
  `-Recurse` and `-Force`. No second command, pipe, redirect, variable or
  glob. `git clean`, `find -delete` and `cmd /c` are not covered.
- **Which paths.** Every path must be absolute, with no `.`, `..` or `.git`
  segment, and must lie strictly below a safe folder both as written and
  after its links are resolved: never the safe folder itself.
  The check covers the paths the command names, not what lies inside them:
  a junction or symlink inside the tree can lead out of the safe folder, and
  Windows PowerShell 5.1 has been reported to delete what a junction in the
  tree points to. Keep a folder that holds junctions (a linked
  `node_modules`, say) out of your safe folders, or remove its junctions
  first.
- **What stays.** Sensitive-file cards, every other person-only ask, and
  Claude Code's own hard refusals are untouched. A delete allowed this way is
  logged in the session worker's log with the folder's label.
- **Which sessions.** Claude, Claude API and DeepSeek only; Copilot, Cursor and
  Grok sessions raise no such card.

<a id="not-closed"></a>

## What this does not close

Agent tokens keep agents' tools apart from yours. They are not a sandbox: an
agent runs as the same operating-system user as the relay, and that user can
still do the following.

- **Change the relay's files.** An agent can write `relay-secrets.json`,
  `config.json`, the database or the relay's code, then queue a restart, and
  so install a token of its own. The relay only notices it: at its start it
  compares the token's hash with a copy in its database and reports *The
  relay token was changed outside OAR*. An agent that edits both can get past
  that. From the same file it can also make any session's agent token. The
  file routes refuse these files, but an agent's shell does not use them.
- **Use the terminal paths.** The terminal checks of `oar setup --new-token`
  and `oar url --sign-in` are friction, not a boundary: an agent can fake a
  terminal or call the route with `oar agent-token`. A sign-in made this way
  is announced to every other browser, as above, and shows "via the terminal"
  in the list of browsers. Sign such a browser out, then replace the token.
- **Take a browser's session on the relay host.** A browser on the same
  machine and user keeps its cookie and proof key where that user can read
  them. Both together are a full session: whoever holds them can do what you
  can in the web UI, including making a new token. To recover, generate a new
  relay token, sign in with it, then **Sign out all other browsers**. A new
  token alone signs no browser out.
- **Read the cookie-only content.** Attachments, generated pictures and
  indexed media that a browser loads by itself, by their id or hash, still
  open on the cookie alone, without the proof key, so a server on another port
  of the host that receives your cookie can fetch them. Files by path are not
  among them: they need the proof key or a file capability. An agent token
  reads all of these anyway.
- **Read the credentials for paired relays** that this relay keeps in its
  database, and a token it stored for one once, which can linger in the
  database's free pages. A key opens only the relay routes there, and **Revoke
  key** on that relay voids it.
- **Find an old copy of the token** from before 0.9.27: shell history, a
  backup, a copied `config.json`, or the command line of a relay's supervisor
  that `oar copilot` of an earlier version or a manual `--token` started,
  until that relay is
  stopped and started once. If agents ran on this relay before, generate a new
  token after the update.
- **Stop the relay.** A process of the same user can end it, so the `oar`
  command's checks before a stop are a convenience, not a protection.
- <kbd>Added in 0.9.46</kbd> **Get around a session's tool selection.** The
  [🧰 Tools](https://github.com/oar-sh/oar/wiki/The-context-window#tools) selection is a selection, not
  a sandbox. With `relay_tool` or `preview` off, the relay refuses that
  session's agent token on those two (403 `TOOL_DISABLED`); it does not check
  you, the `cli` token, a pipeline step's token or a paired relay's key. The
  session's own token still reaches what it reaches without `relay_tool`,
  among it a message to an existing session, a session's settings under the
  usual rules, archiving, groups, and its subscriptions and schedules. A
  built-in tool that is off is kept from the agent as far as its provider
  allows, but a session with shell on can do the same work with commands, or
  mint the `cli` token (`oar agent-token`) and call any route an agent may.

The relay token itself still opens everything, for anyone who has it.

---

<sub>This page mirrors <a href="https://oar.sh/docs/security/">oar.sh/docs/security/</a>. Changes made here are overwritten.</sub>
