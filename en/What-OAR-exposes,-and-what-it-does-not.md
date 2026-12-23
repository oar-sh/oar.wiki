<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

This page collects, in one place, what OAR exposes and what it does not. Each
fact has its home on another page; every section ends with a link to it. The
short version: a relay acts as you, the relay token is full control of it,
and a few links you create are public on purpose. <kbd>Added in 0.9.27</kbd> Who holds
which credential, and what agents may not do, is on
[Security](https://github.com/oar-sh/oar/wiki/Security).

<a id="trust"></a>

## The trust model

A relay runs as an operating-system user, and its agents run as that user with
that user's rights. Whatever you can do on the machine, an agent can be asked
to do. Nothing confines an agent's shell. An agent can read the database (with
the provider keys and the credentials for paired relays) and the login files
of the providers. <kbd>Added in 0.9.27</kbd> It no longer finds the relay token: the relay
keeps only its hash and gives each session an [agent
token](https://github.com/oar-sh/oar/wiki/Security#agent-tokens) of its own, which cannot answer your
cards or change settings and pairings. The relay token gives full control of
the relay, and so of what its agents can do: whoever holds it can have an
agent run commands on the host. OAR adds reach to those agents. It adds no
sandbox; see [What this does not close](https://github.com/oar-sh/oar/wiki/Security#not-closed).

The one exception is Claude Cloud, whose agent works on a clone of a GitHub
repository in a sandbox at Anthropic, not on your machine (see
[What leaves your machine](#leaves)).

<a id="touch"></a>

### What an agent may touch

The working folder is where an agent works. It is not a wall. This is what OAR
enforces and what it does not:

| OAR enforces | OAR does not enforce |
|---|---|
| `workspaceRootAllowList` limits which folders a conversation can be started in, and moved to with [**Change CWD**](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#change-cwd). Unset, any existing folder is allowed. | Nothing confines an agent's shell to the working folder. It can read and write wherever the relay's user can. |
| Relay modes tell the agent how freely to act. Some providers enforce part of it: GitHub Copilot and OpenAI refuse anything that is not read-only in *plan* and ask you first in *ask*. | Claude, and <kbd>Added in 0.9.17</kbd> DeepSeek, run every tool without asking you, in all modes, <kbd>Added in 0.9.22</kbd> except a call Claude Code marks as person-only and, <kbd>Added in 0.9.27</kbd> in every mode, an edit to a file it marks as sensitive, which wait on a [Safety check](https://github.com/oar-sh/oar/wiki/Question-cards#safety-check). Grok's permission requests are all approved. |
| <kbd>Added in 0.9.45</kbd> With a [pipeline folder](https://github.com/oar-sh/oar/wiki/Pipelines#folder) set, pipeline script steps, executor working directories with placeholders and mirror files must lie inside it; without one, inside the workspace root. Only you set it. | The pipeline folder confines a step's working directory, not its program or what that program does: a script runs as the relay's user. Sessions, the file browser and previews keep the workspace root. |
| A [static preview](https://github.com/oar-sh/oar/wiki/Previews#static) can only serve a folder inside the working folder. | The allow list does not check the **Default** folder, and it does not limit what you can browse. |

Details: [Limiting where chats may start](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#allow-list),
[Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#by-provider) and
[Agents and the token](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#agents).

<a id="public"></a>

## Reachable without signing in

Everything that reads or changes your conversations, files, settings or agents
needs the relay token or a credential the relay gave out. These are the
exceptions:

| What | What it exposes | How to switch it off |
|---|---|---|
| The sign-in page and the static app | The web app and its sign-in box. It holds none of your data. | It cannot be switched off. Keep the relay off the internet (`localhostOnly`) or put access rules in front. |
| A share link (`/shared/…`) | The conversation's transcript, read only, with the model of each message. The relay host's paths are [filtered](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#paths) (file names only, by default), and messages you [hid](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#hide) are not sent. Each open is [logged](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#access-log). | **Stop sharing** or **Renew link** in **Settings → Sharing**, or delete the conversation. The old address then answers a plain 404. A link never expires. |
| A pipeline webhook (`/api/pipelines/hooks/…`) | <kbd>Added in 0.9.45</kbd> Starts a run of that [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines#running) with the JSON body as its inputs, at most 256 KB and 30 calls a minute per hook. It needs the hook's secret in the `X-OAR-Hook-Secret` header; a wrong or missing secret, an unknown hook and one the pipeline's file does not name all get the same empty `401`. | There is none until you make a hook in the pipeline's **Triggers** tab. **New secret** replaces the secret, **Delete…** ends the hook. |
| A preview link | The previewed dev server or folder. The link's random token is its only protection. | **Close** the preview, or `/preview close`. The lane is off until you configure it. A preview survives a relay restart, and ends when you close it or delete its conversation. |

A Cloudflare Access application in front of the relay also stops viewers of a
share link unless `/shared/*` and `/api/shared/*` are let through, which makes
those two paths public on purpose
([Cloudflare Access](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel#access)).

Details: [Your shared links](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#manage),
[what a viewer sees](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer),
[Previews](https://github.com/oar-sh/oar/wiki/Previews) and
[What needs the token](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#table).

<a id="signed-in"></a>

## What a signed-in browser can reach

A signed-in browser can open every conversation on the relay, and it has the
file browser. On Linux and macOS the drives root serves any file the
relay's user can read, inside the working folder or not. Rename and delete act
wherever that user may write, and a delete does not go to a trash. On Windows
the browser is limited to the drives the relay lists. The media route that
shows an agent's images works the same way: it serves any absolute path the
relay's user can read, but only to a request that carries the token or a
browser's session cookie.

Details: [The file browser](https://github.com/oar-sh/oar/wiki/The-file-browser#drives),
[Images and media](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#limits).

<a id="secrets"></a>

## Secrets

| Secret | Where it lives |
|---|---|
| The relay token | <kbd>Added in 0.9.27</kbd> Only its hash, in `relay-secrets.json` in the data folder, owner-only. Keep the token in your password manager. Browsers hold a session of their own, agents an agent token, never the relay token. |
| A Cloudflare tunnel token | `config.json` (`cloudflaredTunnel.token`) or the environment. |
| OpenAI, Cursor, <kbd>Added in 0.9.17</kbd> DeepSeek and <kbd>Added in 0.9.18</kbd> Claude API keys | The database. They are never sent to browsers. Each reaches only its own provider's workers; the DeepSeek key leaves the machine only for the DeepSeek base URL, the Claude API key only for `https://api.anthropic.com`. |
| A paired relay's key, or the token of a relay older than 0.9.27 | The database. It is never sent to browsers or agents. A key opens only the relay routes there. A token the relay stored and later dropped can stay readable in the database's free pages until SQLite reuses them. |
| Share link tokens, push keys | The database. |
| Pipeline secrets | <kbd>Added in 0.9.45</kbd> The database, as they are, not encrypted. Set in **Settings → Security → Secrets** and never shown again; only http steps fill them in, and they never leave the relay. Agents and paired relays cannot set, read or list them, but an agent can read the database. See [Pipelines](https://github.com/oar-sh/oar/wiki/Security#pipelines). |
| Claude, Grok and GitHub Copilot logins | The providers' own folders on the machine (`~/.claude`, `~/.grok`, the Copilot CLI's login). OAR stores none of them. DeepSeek chats use none of them. <kbd>Added in 0.9.18</kbd> Claude API chats share the Claude folder but run on the saved key, not on the login. |
| A Claude login token in the relay's environment (`CLAUDE_CODE_OAUTH_TOKEN`) | <kbd>Added in 0.9.17</kbd> Handed only to Claude and Claude Cloud workers, on every platform. Before, other workers could get it too. |
| An Anthropic key or token in the relay's environment (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`) | <kbd>Added in 0.9.17</kbd> Handed to no worker. Before, every worker got it, and a Claude chat ran on it instead of the Claude login. <kbd>Added in 0.9.18</kbd> A Claude chat on the subscription that comes up on an API key from Claude Code's own settings is stopped too; see [Claude](https://github.com/oar-sh/oar/wiki/Claude#environment). |

Agents run as the same user as the relay. File modes that say "owner only"
therefore do not keep an agent out: it can read `config.json`, the database
and the provider folders. Nothing in OAR hides them from it. <kbd>Added in 0.9.27</kbd>
OAR's file routes never serve the relay's secrets, database or config, so a
file link or a paired relay cannot fetch them; an agent's shell still can. See
[Files the relay never serves](https://github.com/oar-sh/oar/wiki/Security#protected-files). The relay's own workers and the tools that agents use to reach the relay call
it with the session's agent token. `relay_tool` never gives an agent the key
or token of another relay: the call goes through your relay, which adds it. An
agent could still read it from the database. A backup of the database holds the keys and tokens above, so keep
it as private as the state folder.

<kbd>Added in 0.9.17</kbd> A DeepSeek chat's agent can read the DeepSeek key from its
environment. The relay replaces the key with `[redacted]` in whatever a
session worker posts before it stores or shows it, which keeps it out of the
transcript, but that does not stop an agent that wants the key. See [Where
the key is kept](https://github.com/oar-sh/oar/wiki/DeepSeek#key-storage).

<kbd>Added in 0.9.18</kbd> The same holds for the Claude API key in a Claude API chat. That
chat shares the Claude folder where your Claude login lives, so the relay pins
the saved key over any credential in its settings and stops a turn whose
Claude Code reports another source for its key. Claude Code sends its first
model request a moment after that report, so one model request may already
have gone out on the other credential before the stop: the check limits a
wrong credential to that one model request, it does not prevent it. See
[Claude API → Security](https://github.com/oar-sh/oar/wiki/Claude-API#security).

<kbd>Added in 0.9.18</kbd> In DeepSeek and Claude API chats, which run on a key the relay
holds, Claude Code starts with all hooks and the status line off, yours and
the chat folder's, so they cannot run with the key in their environment.
Hooks in managed settings still run. Chats on your Claude login keep theirs.

<kbd>Added in 0.9.17</kbd> A relay started from inside a Claude Code session (an agent's
shell, for example) no longer hands that session's variables, its session id
and messaging socket and token among them, to its workers. See
[A relay started from inside Claude Code](https://github.com/oar-sh/oar/wiki/Environment-variables#host-session).

Details: [Where secrets live](https://github.com/oar-sh/oar/wiki/Files-and-folders#secrets),
[Which variables reach the agents' workers](https://github.com/oar-sh/oar/wiki/Environment-variables#workers).

<a id="relays"></a>

## Between relays

<kbd>Added in 0.9.27</kbd> Paired relays sign in to each other with keys of their own,
which open only the routes relays call each other on, never settings, files,
pairing or an answer to a card. Pairing hands no token over, and a prompt's
origin is the relay whose key signed it in; a relay without a key shows as
*claimed* and opens nothing. See [Paired relays](https://github.com/oar-sh/oar/wiki/Security#paired-relays). The [**Agents may**](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#agents-may) level (**Read only**, **Read and prompt**,
**Full**; new pairings start at **Full**) and [**Accept prompts from other
relays' agents**](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#inbound) limit what agents do through the tool, not what a token holder
does directly. A paired relay is [locked in a conversation until you mention it](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#unlock).
A prompt that has crossed two relays is not passed on to a third, and after 30
prompts without a message from you (the [loop
guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard)) the next one asks
you on a card.

<kbd>Added in 0.9.45</kbd> A paired relay's pipelines run script steps here, or call this
relay's pipelines, only when you tick **run pipeline scripts for it** on its
row, with **Full** both ways (**Full** for it here, and its permission for
this relay **Full** too); see [Pipelines](https://github.com/oar-sh/oar/wiki/Security#pipelines).

Details: [Remote relays and pairing](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing).

<a id="sessions"></a>

## Between agents on one relay

[Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#setup) are off by default. When you turn them on, an agent must ask
you before it starts its first session in a conversation, at most 4 of its
sessions may be at work at once, and a session an agent started cannot start
sessions itself. In the *ask* and *plan* modes every write action asks first.

Answer approval cards with their buttons. OAR's own approval cards have no
reply box, and the relay refuses typed text for them.

Details: [Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#rules) and
[Approval cards](https://github.com/oar-sh/oar/wiki/Question-cards#approvals).

<a id="network"></a>

## Network

- **Who can connect.** `localhostOnly` is `true` by default and binds the relay
  to `127.0.0.1`. Any other value binds all interfaces, and the relay does not
  check where a request comes from. LAN access is plain `http`, so the token
  crosses your network unencrypted ([Who can connect](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#network)).
- **Tunnels.** Beyond your network, use HTTPS through a tunnel or proxy:
  [SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel),
  [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel),
  [Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy).
- **Sign-in.** <kbd>Added in 0.9.11</kbd> Ten wrong tokens from one address within a
  minute lock that address out for the rest of the minute (`429`), and the
  refusal is logged. Requests from the relay's own machine that nothing
  forwarded are never locked out. The lockout slows guessing; a long random
  token is still the protection
  ([Protections](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#protections)). <kbd>Added in 0.9.27</kbd> The
  cookie holds a browser session, not the token, and needs the session's proof
  key; a write with it from another site gets `403`
  ([Browser sessions](https://github.com/oar-sh/oar/wiki/Security#browser-sessions)).
- **A token in an address.** `?token=` works on the page address only; the
  page signs in with a header and removes it. That first address can still end
  up in browser history and in the logs of a proxy or tunnel
  ([Ways to present it](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#present)).
- **The live connection.** <kbd>Added in 0.9.11</kbd> It accepts a browser only from the
  relay's own origin, so a page on another site cannot ride your sign-in
  cookie into it. Behind a proxy that rewrites the `Host` header, list the
  public origin in [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#allowedorigins).
- **Forwarded headers.** <kbd>Added in 0.9.11</kbd> `X-Forwarded-For`, `X-Forwarded-Host`,
  `X-Forwarded-Proto` and `X-Real-IP` count only from a proxy the relay trusts
  through [`trustProxy`](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#trustproxy), by default one on loopback. The client address
  (lockout, rate limits, the share access log) and the host and scheme of new
  share links are read through it, so a direct client cannot choose them.
- **Restart and empty queue.** Restart, cancelling a restart and
  [**Empty queue**](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#empty) need only the token, from any device. If remote users
  must not use them, refuse them at the proxy
  ([Endpoints only the relay's machine may use](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#localhost-only)).
- **The session-worker path guard.** The path your agents' workers use, and
  the run of image operations, answer only a loopback peer whose request
  carries no tunnel marker (`cf-ray`, or one in `tunnelMarkerHeaders`) and no
  `X-Forwarded-For`, `Forwarded` or `X-Real-IP`. A forwarder that adds none of
  these, such as an SSH reverse tunnel, looks local; then only the token
  protects the path ([path guard](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#path-guard)).
- **The Cloudflare tunnel token.** It is passed to `cloudflared` on the command
  line, so other users of the machine can see it in the process list
  ([Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel)).
- **SSH tunnel cleanup.** `autoReclaimPort` (on by default) ends the process of
  your SSH login that holds the remote port; `reclaimStaleSshSessions` also
  ends your idle SSH sessions there
  ([remote port taken](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel#reclaim)).

<a id="page-policy"></a>

## The page's own origin only <kbd>Added in 0.9.33</kbd>

- **A page policy.** The app's page, a shared link's reader and **Preview as
  shared** send a `Content-Security-Policy` that lets the page load and
  connect to its own origin only: scripts, styles, fonts, pictures, requests,
  the live connection, the service worker and forms, plus `data:` and `blob:`
  pictures for the page's own use. It names no host, address or port, and
  reads no setting, so it works the same at an IP address, a single-word host
  name, behind HTTPS with a self-signed certificate or under a path prefix.
  The page's own inline scripts still run. What it blocks is the page being
  made to load code from another site, or to send data there.
- **No framing by other sites.** The same policy has `frame-ancestors 'self'`,
  next to `X-Frame-Options: SAMEORIGIN` on every answer, so another site
  cannot lay the app under a decoy and have it clicked.
- **Pictures on other sites are links.** A picture, video or sound at another
  site's address in an agent's reply is not loaded, because the address can
  carry data out; the reply shows a link
  ([Images, media and formulas](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#media-in-replies)).
- **Libraries with integrity hashes.** marked, KaTeX and highlight.js come
  with OAR and load from the relay, each checked against its hash. A proxy or
  tunnel that rewrites JavaScript breaks Markdown rendering
  ([Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy)).
- **The page template.** The relay serves its page only through the app's own
  routes, and the page takes its base path only from an address on the
  relay's own host. Before 0.9.33 a crafted link to a relay could make the page
  load its scripts from another site. A path with a `:` is not served from the
  page's folder (on Windows it can name a stream of a file).

<a id="leaves"></a>

## What leaves your machine

OAR has no telemetry. The relay sends no usage data to OAR or anyone else. It
contacts these hosts, and only for these reasons:

- **oar.sh, only if you opt in.** **Check for updates automatically** in
  **Settings → General** is off by default. When you turn it on, the relay
  asks `https://oar.sh/latest.json` at once, at each start and then about every
  12 hours. The request is a plain `GET` with `Accept: application/json` and,
  once there is an answer, `If-None-Match`. It carries no version, token,
  account or machine information. The **Check for updates** button and `oar
  update` without `--to` read the same file. `OAR_NO_UPDATE_CHECK=1` in the
  relay's environment stops all of it. See
  [The update check](https://github.com/oar-sh/oar/wiki/Updating-OAR#check).
- **npm, when you update.** `npm install -g` talks to the npm registry.
- **Each provider, for every turn.** Your messages and whatever the agent reads
  for the task go to the provider behind the conversation: GitHub Copilot,
  OpenAI (or the base URL you set), Claude, Claude API, Cursor, Grok or
  DeepSeek (or the base URL you set). Their terms apply, not OAR's.
- **DeepSeek.** <kbd>Added in 0.9.17</kbd> The relay sends the DeepSeek key to
  `https://api.deepseek.com`, or to the base URL set under **Advanced** in
  **Settings → Providers → DeepSeek** (`https`, or `http` on the same machine
  only), and to no other host: to list the models when you save the key or
  the base URL or refresh the list in **🤗 Select Models**, and to read the
  balance (below). A DeepSeek chat's Claude Code sends its turns to
  `/anthropic` under that address, with the same session context as any
  Claude Code chat. OAR switches off Claude Code's own traffic to Anthropic
  (updates, telemetry). See
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session).
- **Claude API.** <kbd>Added in 0.9.18</kbd> The relay sends the Claude API key to
  `https://api.anthropic.com` and to no other host: to list the key's models
  when you save it, switch Claude API on or refresh the list. A Claude API
  chat's Claude Code sends its turns there with the key. See
  [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#security).
- **Claude Cloud.** The agent runs at Anthropic, on a clone of your repository.
  The relay sends the Claude login token to `https://api.anthropic.com` and to
  no other host. See [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud).
- **Plan usage, when you open Check Usage.** The relay reads your accounts
  with the logins it finds on the machine: GitHub (`api.github.com`, with
  `GH_TOKEN`, `GITHUB_TOKEN` or the login of `gh`), Grok (`cli-chat-proxy.grok.com`,
  with the Grok CLI's login), Anthropic (with Claude Cloud on), <kbd>Added in 0.9.17</kbd>
  DeepSeek (the balance, at the DeepSeek base URL with the saved key, while
  DeepSeek is on) and, only if you entered a dashboard session token,
  `cursor.com`. See
  [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage).
- **GitHub Actions.** For the suspend check, the relay runs `gh run list` for
  the repositories of your working folders ([Host suspend](https://github.com/oar-sh/oar/wiki/Suspending-the-host)).
- **Paired relays.** What an agent sends through `relay_tool` goes to that
  relay's address with its token ([Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing)).
- **Provider installers, when you confirm.** **Install** for Claude or Grok
  runs the provider's own installer script (`claude.ai`, `x.ai`) as the relay's
  user ([Claude](https://github.com/oar-sh/oar/wiki/Claude), [Grok](https://github.com/oar-sh/oar/wiki/Grok)).
  <kbd>Added in 0.9.28</kbd> **Install** for GitHub Copilot runs GitHub's install script
  from `raw.githubusercontent.com` on Linux and macOS, and `npm install -g
  @github/copilot` on Windows; **Update** runs `copilot update`
  ([GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#install)).
- **Push notifications.** They go through the push service of your browser's
  vendor, and the text is generic unless you choose otherwise
  ([What a notification shows](https://github.com/oar-sh/oar/wiki/Push-notifications#content)).

<kbd>Added in 0.9.33</kbd> The Markdown, math and highlighting libraries come with OAR, and
the page loads them from the relay, so opening the app contacts no other
host. Before 0.9.33 every browser that opened the app loaded them from
`cdn.jsdelivr.net` and `cdnjs.cloudflare.com`. See
[Images, media and formulas](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas).

<a id="logs"></a>

## Logs

The relay copies its console to `logs/relay-console.log` in the state folder,
with a time stamp per line. It rotates at 5 MB and keeps three older files.
Before a line is written, the relay replaces your relay token, and any value
after `?token=` or `&token=`, with `[token]`. <kbd>Added in 0.9.27</kbd> It also cuts out
every credential it gave out (agent tokens, browser sessions, sign-in links,
relay keys) by its shape. `OAR_NO_CONSOLE_LOG=1` switches
the file off. A single wrong token is not logged; an address that is locked
out is, with a line starting `[auth]`. A preview is named by a short hash,
never by its token. A shared read is logged with the viewer's address, or
`not stored` when **Store viewer IP addresses** is off.

The worker logs (`worker-<session>.log`) hold the output of each session worker
and are written by the workers, not through that masking. Files of deleted
conversations stay. A reverse proxy or tunnel in front of the relay keeps its
own logs, which can hold `?token=` addresses, and the managed Cloudflare tunnel
shows its token as `<redacted>`. Treat all logs as private, and read them
before you post them anywhere.

Details: [Logs](https://github.com/oar-sh/oar/wiki/Files-and-folders#logs).

<a id="checklist"></a>

## Before you expose a relay

1. Keep the token random, in your password manager and out of addresses you
   share. If it leaked, [generate a new one](https://github.com/oar-sh/oar/wiki/Security#rotate) and sign
   out the browsers you do not recognize in **Settings → Security**. After
   the update to 0.9.27, replace it once if agents ran on the relay before.
2. Reach the relay over HTTPS: a tunnel or a reverse proxy. Keep `localhostOnly`
   on when the proxy or tunnel runs on the same machine.
3. Behind a proxy on another machine, set `trustProxy` to it, and
   `allowedOrigins` if it rewrites `Host`
   ([A proxy on another machine](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#other-host)). A forwarder that adds no
   header at all needs a marker header in `tunnelMarkerHeaders`. If remote
   users must not restart the relay, have the proxy refuse those endpoints.
4. Run the relay as a user whose rights, files and logins you would give the
   agents. Set `workspaceRootAllowList` if conversations should start only in
   certain folders, and remember that it does not confine a shell.
5. Share a conversation only after you read it with
   [**Preview as shared**](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#preview), and hide what must not be there. Path filtering
   is a best effort in free text. Stop links you no longer need in
   **Settings → Sharing**.
6. Publish a [preview](https://github.com/oar-sh/oar/wiki/Previews#keep-in-mind) only for something you can show to anyone with the link,
   and close it when you are done. It survives a relay restart.
7. Leave [agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions) off unless you need them. For [paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#limits), choose the
   **Agents may** level on purpose and turn off **Accept prompts from other
   relays' agents** where you do not need it. Re-pair relays still marked
   **Legacy token** or **Old version** once both run 0.9.27.
8. Click the buttons on [approval cards](https://github.com/oar-sh/oar/wiki/Question-cards#approvals).
9. If you want no contact with oar.sh at all, set `OAR_NO_UPDATE_CHECK=1`.

---

<sub>This page mirrors <a href="https://oar.sh/docs/remote-access/security/">oar.sh/docs/remote-access/security/</a>. Changes made here are overwritten.</sub>
