<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

If you run more than one OAR relay, for example one on your workstation and
one on a server, you can pair them. An agent in any conversation can then
list and read the sessions of the other relay, prompt one, start a new one,
wait for the reply and bring a question the other agent asked back to you.
You decide which relays an agent may touch, and how far.

The agents use the `relay_tool` tool for this. Its actions are described in
the [reference](https://github.com/oar-sh/oar/wiki/relay_tool); this page is about
what you set up and what you see. For sessions on the *same* relay, see
[Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions).

<a id="pairing"></a>

## Pairing

1. Open [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings#relays).
2. Under **Add a relay**, paste the other relay's pairing link: its web
   address with `?token=`, as **Copy pairing link** on that relay gives it
   (see [Generating a new relay token](https://github.com/oar-sh/oar/wiki/Security#rotate)). Its plain web
   address works too; then you paste its token in the next step.
3. Leave **Also add this relay there** checked if the other relay should list
   this one too. Press **Add**.

OAR checks the address with the `?token=` the pasted link carries. Without
one, or when the other relay does not accept it, a field **Token of the other
relay** appears; paste the other relay's token there and press **Add** again.
You can also open the field first with **Use a different token**. The token is
sent once and is not kept in the page. <kbd>Added in 0.9.27</kbd> This relay never sends
its own token: it keeps only its hash.

The relay reads the other relay's name from the other relay. With **Also add
this relay there** checked, it then introduces itself using its **Public
address**, so the pairing works in both directions. <kbd>Added in 0.9.27</kbd> The
introduction carries no token: with 0.9.27 or later on both relays each one
gets a [key of its own](#keys); an older relay is told to add this one by
hand. The status line under the
form tells you how it went, for example that the relay was added and added
this one too, or that adding it there failed and why. The relay on the other
side shows the entry with a **Paired automatically** tag. That relay keeps the entry even
when it cannot reach the address yet.

<kbd>Added in 0.9.45</kbd> A paired relay's id cannot be empty, `self` or `this`: a
pairing or an inbound-only key naming such an id, in any case, is refused.

<a id="identity"></a>

### This relay's name and address

Under **Settings → Relays**, the top of the tab shows this relay's name and the
fields other relays need:

- **Relay name** is the name paired relays know this relay by, and the
  [installed app's](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app#name) name. When it is
  empty, the machine's host name is used. <kbd>Added in 0.9.26</kbd> It is set here, at
  the top of the tab; before, it was set under **General** and the Relays tab
  only showed it. The empty field shows the host name the relay then goes by,
  and a rename made on another device shows in an open Settings at once.
- **Public address** is how other relays reach this one: the address you open
  this relay at from another device. It is needed for **Also add this relay
  there**. If it is empty when you add a relay, OAR stores the address of the
  page you pair from as the public address, unless that page is on a loopback
  address such as `localhost`; then the pairing back fails until you enter one.
- **Accept prompts from other relays' agents** is described
  [below](#inbound).

<a id="removing"></a>

### Removing a pairing

**Remove** on a relay's row ends this relay's side: agents here can no longer
work on that relay. It does not undo the other side:

- The other relay keeps its own entry for this one. Remove it there too to
  unpair both ways.
- <kbd>Added in 0.9.27</kbd> The other relay still holds the key this relay gave it.
  **Revoke key** on its row stops that key until you renew it, or until
  someone with this relay's pairing link adds it again. Only removing the
  relay *and* [generating a new relay token](https://github.com/oar-sh/oar/wiki/Security#rotate) here
  locks it out for good. A relay older than 0.9.27 may still hold a token of
  this relay from an earlier pairing; the new token voids that too.

> [!WARNING]
> **The relay token is the real boundary**
>
> Anyone who holds a relay's token has full access to it. **Agents may** and
> **Accept prompts from other relays' agents** limit what *agents* do through
> the tool; they do not limit what a token holder does directly. <kbd>Added in 0.9.27</kbd>
> A paired relay's key is narrower: it opens only the routes relays call each
> other on.

<a id="keys"></a>

### Keys of their own <kbd>Added in 0.9.27</kbd>

With 0.9.27 or later on both relays, paired relays no longer keep each
other's relay token. Pairing uses the token from the link once: each relay
sends the other a key it made for it, each key is checked back at the address
the receiving relay has stored, and the token is held in memory only while
the add runs: once the key works, it is never written to the database.
From then on each relay signs in to the other with its key. Relays paired
before switch to keys by themselves within about a minute of both being
updated, with no step of yours.

- **What a key opens.** Only the routes relays call each other on: identity
  and status, models, usage, each provider's settings to read, sessions
  (list, read, prompt, create, stop, archive, the settings of a session that
  relay started, a background task's output), asks, watches and the Inbox
  read. Pairing, settings changes, files, a session's billing and answering
  any card or ask through its own route answer `403 REMOTE_RELAY_PEER_SCOPE`.
  A key never counts as you. <kbd>Added in 0.9.44</kbd> Your answers from a paired relay's
  Inbox come in on the relay's answer route, by the level of its entry here;
  see [A paired relay's cards](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#paired-answers).
- **Replacing a relay's token** does not break a keyed pairing. Only relays
  without a key need the new pairing link; the token's dialog lists them.
- **One way.** Added with **Also add this relay there** off, the token from the
  link is used for the add alone and never kept. The other relay gives this
  one a key and lists it as **Inbound only**: it never calls this relay, and
  its **Remove** revokes the key at once. Prompts from here arrive there
  verified, and its Inbox, asks and watches work. If any step fails, nothing
  is stored and the form says why; add again. To make it two-way, add the
  relay again with the box checked (**Re-pair** opens that), or add this relay
  over there; the inbound-only entry becomes a normal one, with no second row.
- **With a relay older than 0.9.27** there are no keys: this relay keeps that
  relay's token, which opens everything there, and its prompts arrive there as
  *claimed* (below).
- **Renew key** sends a new key, **Revoke key** voids it at once, and its
  earlier prompts lose their weight too, until you renew it or that relay adds
  this one again from its pairing link. Keys renew by themselves every 30
  days.
- **A changed identity is held.** Once a relay has a key, or this relay holds
  a key from it, one way included, its address and relay id are pinned. If
  another relay answers at its address, or you change the address, its keys
  are revoked, nothing this relay holds for it (the key it gave this relay, or
  a token) is sent there, and nothing is issued until you press **Confirm** on
  its row, which says **Identity changed**. Setting the address back to the
  one it was keyed at lifts a hold that only the address change set.

Each row says how the relay signs in:

| Tag | Meaning | What to do |
|---|---|---|
| **Keyed** | Keys both ways | Nothing |
| **Legacy token** | It still calls with this relay's token, or its key is not confirmed yet | **Re-pair** |
| **Old version** | An OAR before 0.9.27 | Update it, then **Re-pair** |
| **One way** | Added with **Also add this relay there** off | **Re-pair** to make it two-way |
| **Inbound only** | It added this relay one way and signs in here with a key this relay gave it; this relay never calls it | **Remove** revokes its key |
| **Re-add from link** | It no longer takes what this relay holds: its key was revoked there, it no longer lists this relay, or this relay holds none | Paste its pairing link under **Add a relay** |

**Re-pair** is one click: keys both ways again. When this relay holds nothing
that works there any more, or the other relay is older, it opens **Add a
relay** with the address filled in: paste the pairing link, and the entry is
updated in place.

<a id="origins"></a>

### Verified and claimed prompts <kbd>Added in 0.9.27</kbd>

A prompt, a new session, an ask or a watch from a paired relay names the
relay its key belongs to, under the name you gave it here. What the request
says about its relay is not used.

- **Claimed.** A relay without a confirmed key here (an OAR before 0.9.27, or a
  key not confirmed yet) still reaches its sessions here, and its prompts
  arrive. They show a **claimed** tag on the **↗ from …** badge, the agent
  reads "(unverified)" in the prompt's first line, and they open nothing: no
  reply access, no hop allowance, no reply back to the session that started
  it, no push suppression. Asks and watches from such a relay are refused. The
  sending agent is told why and what fixes it. Prompts stored before 0.9.27
  read as unverified too.
- **Refused claims.** A key that claims to be another relay is refused
  (`REMOTE_RELAY_ORIGIN_MISMATCH`), and so is a request on any other
  credential that claims to be a relay that has a key
  (`REMOTE_RELAY_PEER_KEY_REQUIRED`). Each refusal is logged and counted on
  that relay's row, *N refused claims since start*, until this relay restarts,
  and the first one per relay puts a notice in the Inbox.

See also [Paired relays on the Security page](https://github.com/oar-sh/oar/wiki/Security#paired-relays).

<a id="status"></a>

## Online or offline

Each paired relay shows a dot and a line with its host name, its OAR version
(when known) and when it was last seen, or *not reached yet*. For a dot other
than Online or Not checked yet, the reason is shown under the name. This relay checks every paired relay once a minute.
**Check** checks one now. **Open** opens the relay in a new tab.

| Dot | Meaning |
|---|---|
| Online | The relay answered. |
| Offline | It could not be reached, or a gateway in front of it reports it is down. |
| Token not accepted | It answered, but refused the token or key stored for it. <kbd>Added in 0.9.27</kbd> The line under the name says which: *Rejected the key it gave this relay (401)* or *Rejected the token (401)*. |
| Error | Something else went wrong; the line under the name says what. |
| Not checked yet | No check has finished. |

<a id="unlock"></a>

## Mention a relay to unlock it

Agents can always see which relays are paired. But a paired relay is *locked*
in a conversation until you open it, so that an agent does not reach into a
relay you did not mean. Two things open it:

- **You mention it** in one of your messages. Type `@` and pick the relay from
  the [list](https://github.com/oar-sh/oar/wiki/The-composer#mentions), or write its name or its host name. A host name that is an IP
  address or `localhost` never counts, and a relay whose name is an address
  only counts with a leading `@`.
- **An agent on that relay writes to the conversation.** The relay is then open
  to the conversation, within what **Agents may** allows, so the agent that
  was asked can answer, ask back or report later.

Once unlocked, a relay stays open for the rest of the conversation. A prompt
from an agent never unlocks any *other* relay. A locked relay refuses
everything except listing the relays; the agent is told to ask you to mention
it. This relay itself needs no mention.

<a id="agents-may"></a>

## What agents may do

Each paired relay has an **Agents may** menu in its row. New pairings start at
**Full**.

| Level | What an agent can do on that relay |
|---|---|
| **Read only** | Look: list and read sessions, read a background command's output, see the providers and what the plans have left, wait for a reply, watch sessions. |
| **Read and prompt** | Everything above, and prompt an existing session. |
| **Full** | Everything above, and start sessions, <kbd>Added in 0.9.16</kbd> change their settings, stop turns and archive. <kbd>Added in 0.9.27</kbd> No agent answers a question on another relay: only you do, signed in there. |

The reference lists the [actions per level](https://github.com/oar-sh/oar/wiki/relay_tool#agents-may).

<kbd>Added in 0.9.45</kbd> **Your level also holds that relay's calls here.** This relay
holds a paired relay's calls to its [projects](https://github.com/oar-sh/oar/wiki/Projects#paired)
and [pipelines](https://github.com/oar-sh/oar/wiki/Pipelines) to its own **Agents may** level for that
relay, whatever the calling relay allows: *Read only* for the reads and
`step_result`, *Read and prompt* for `update_slice`, `propose_rule`, a commit
check's result, `run_pipeline` and `control_run`, *Full* for
`update_project` and `update_pipeline`. Below the level the answer is
`REMOTE_RELAY_FORBIDDEN`, naming the permission and the level needed, and
nothing is read or changed. So a pairing set to *Read only* or *Read and
prompt* here now refuses project changes from that relay that 0.9.44 let
through; raise it where its agents need them.

<kbd>Added in 0.9.39</kbd> **may use my linked browsers** on a relay's row (off by
default; an inbound-only row has it too) lets that relay's agents use the
browsers linked to this relay, as long as **Agents may use linked browsers**
is on here. Their own user still allows each conversation on a card there,
and they need this relay unlocked with **Full**. See
[Browser link](https://github.com/oar-sh/oar/wiki/Browser-link#paired).

<a id="inbound"></a>

### Accept prompts from other relays' agents

This switch is on this relay and decides what agents from *other* relays may do
here. It is on by default. When you turn it off, their agents can still list
and read sessions and background commands' output here, wait for replies, and
see this relay's providers and plan usage. Everything that changes something is refused: sending prompts,
starting sessions, answering questions, stopping turns, archiving and
unarchiving, and watching sessions here. The refusal they get reads: *This
relay does not accept prompts from other relays' agents*.

The switch is about agents of other relays only. Agents of this relay that work
on sessions here are governed by the setting **Agents may start and use
sessions on this relay**, not by this switch.

It is a separate decision from **Agents may**: that one limits your agents on
another relay, this one limits theirs on yours.

<a id="limits"></a>

## Limits that protect you

- **Two relays, not three.** A prompt that has already crossed two relays is
  not passed on to a third unless you unlocked that relay yourself with a
  mention. The relay the prompt came from can always be answered. Reading and
  waiting are never limited this way. <kbd>Added in 0.9.26</kbd> A session that an agent
  on a paired relay started can always send to the session that started it,
  also when its turn acts on prompts from sessions on its own relay too, so its
  report gets back the way its work came. Another session on that relay, a
  third relay and a new session are still held to the limit.
- **The loop guard.** When the agent of a conversation has sent 30 prompts to
  other agents without a message from you in between, the next one asks you on
  a card, in any relay mode. Sending a prompt, starting a session and answering
  a question each count, and so do those to sessions on this relay. **Allow**
  starts the count again. <kbd>Added in 0.9.28</kbd> The number is the **Loop guard**
  setting, and the card also offers **Allow for this session**. A session that
  an agent started may report to the session that started it without counting.
  See [The loop guard](https://github.com/oar-sh/oar/wiki/Agent-sessions#loop-guard).
- **Approval in *ask* and *plan*.** In these [relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools) every action that
  changes something on another relay asks you first on a [question card](https://github.com/oar-sh/oar/wiki/Question-cards#approvals):
  prompting, starting a session, answering a question, stopping and archiving.
- **The agent on the other side is told.** The prompt it receives starts with a
  line saying that another agent is talking to it, naming the sending relay and
  session.
- **Your accounts stay put.** A session started on another relay uses that
  relay's provider accounts, not yours here.

<a id="what-you-see"></a>

## What you see

On the relay that *receives* an agent's prompt:

- **↗ from …** on the message: a badge naming the sending relay, its session
  and the agent's model. It links back to the source session.
- <kbd>Added in 0.9.21</kbd> An **ⓘ** in the session's row in the [conversation list](https://github.com/oar-sh/oar/wiki/The-conversation-list#info),
  whose menu reads *Started by an agent on relay “name”* and opens the agent's
  session there. Before 0.9.21 the row showed **↗ name**.
- **No ["reply ready" notification](https://github.com/oar-sh/oar/wiki/Push-notifications#events)** for a turn an agent started. The agent that
  waits for the reply reports back to its user itself. Notifications for
  questions still arrive.

On the relay where the agent *runs*, the call shows as an activity line with a
🛰️, and a question from the remote agent comes as a card in your conversation.
Longer waits are set by **Longest wait per tool call** under
[Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions#waiting); that slider
applies to paired relays too.

<kbd>Added in 0.9.20</kbd> This relay also checks every paired relay's
[Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#inbox) about every 20 seconds, even
with no browser open. The **Inbox** badge then follows the cards there within
about 20 seconds, a paired relay's approval card says
[what it is about](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#paired-approvals), and a
card a turn there waits on can [notify your devices](https://github.com/oar-sh/oar/wiki/Push-notifications#paired-relays)
once, also when that relay has none set up.

An agent can also ask to be woken when something happens in sessions on a
paired relay. That is called [watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions);
the tool side is in the
[reference](https://github.com/oar-sh/oar/wiki/relay_tool#watching).

<a id="addresses"></a>

## Addresses and tokens

- Remote addresses must use `https://`. An address pasted without a scheme is
  read as `https://`. A pasted web-client link works; OAR reduces it to the
  relay's base address.
- Plain `http://` is accepted only for loopback addresses (an SSH port forward,
  for example) and private network ranges: `10.x.x.x`, `172.16.x.x` to
  `172.31.x.x`, `192.168.x.x`, `100.64.x.x` to `100.127.x.x` and the IPv6
  `fc00::/7` range. A relay reached this way is marked with a warning. On a
  private range it says the token crosses your network unencrypted.
- A `?token=` in a pasted link is used for the pairing and is not kept as part
  of the stored address.
- <kbd>Added in 0.9.27</kbd> The other relay's key, or the token of a relay older than
  0.9.27, is stored on this relay. It never appears in the settings list or in
  the web page. The tool never gives an agent a key or token: its calls go
  through this relay, which adds it. An agent runs as the relay's user,
  though, and could read what is stored on disk: see
  [Secrets](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not#secrets).

<a id="troubleshooting"></a>

## If it does not work

| What happens | Why, and what to do |
|---|---|
| The agent says the relay is locked (`REMOTE_RELAY_LOCKED`) | You have not mentioned it in this conversation. Type `@` and pick the relay. |
| The row shows **Offline** (or the agent gets `REMOTE_RELAY_OFFLINE`) | The other relay is not running or not reachable at the stored address. Press **Check** once it is back. |
| **Token not accepted** (or `REMOTE_RELAY_UNAUTHORIZED`) | The other relay's token changed, or it no longer takes the key it gave this relay. Paste its pairing link under **Add a relay**; the existing row is updated. |
| The row says **Re-add from link**, or the agent gets *Relay "…" refused this call … Ask the person to re-add relay "…" from its link* | <kbd>Added in 0.9.27</kbd> The other relay refuses this one for want of a key it takes (`REMOTE_RELAY_PEER_KEY_REQUIRED`): a restored backup, the key revoked or the entry removed there. Paste its pairing link under **Add a relay**; keys follow both ways, also after a **Revoke key** there. Or, on the other relay, **Renew key** on this relay's row sends it a new key. |
| After going back to 0.9.26 or earlier, paired relays show *unauthorized* | <kbd>Added in 0.9.27</kbd> That version cannot use keys. Remove each paired relay in **Settings → Relays** before you go back, and pair again afterwards. See [Going back to 0.9.26](https://github.com/oar-sh/oar/wiki/Updating-OAR#downgrade-0-9-26). |
| A prompt shows **claimed**, or the sending agent got *Arrived unverified: …* | <kbd>Added in 0.9.27</kbd> That relay holds no confirmed key here. Update both relays to 0.9.27 or later and use **Re-pair**. See [Verified and claimed prompts](#origins). |
| `REMOTE_RELAY_ORIGIN_MISMATCH` in the log or an answer | <kbd>Added in 0.9.27</kbd> A paired relay's key claimed to be another relay, and was refused. An honest OAR never does this: check what runs there, and **Revoke key** on its row if in doubt. |
| `REMOTE_RELAY_PEER_SCOPE` | <kbd>Added in 0.9.27</kbd> A paired relay's key was used on a route outside the relay routes, such as settings, files or a card's own answer route. That is by design; do it on the relay itself. |
| Adding one way says *Nothing was saved here* | <kbd>Added in 0.9.27</kbd> The key exchange failed halfway (the other relay went offline, a proxy answered, or it refused the token from the link). Nothing was stored. Press **Add** again. |
| Adding says the other relay did not accept the token | Paste its token into **Token of the other relay** and press **Add** again. |
| Adding worked, but "adding this relay there failed" | Often **Public address** is empty, or the other relay runs an older OAR. Add this relay on the other side by hand. <kbd>Added in 0.9.27</kbd> A relay older than 0.9.27 gets no token from this one: add this relay there with this relay's pairing link. |
| The other relay runs an older OAR | A relay from before pairing can still be added from here, and its row shows its OAR version, but it cannot pair back. Some actions, such as plan usage and watching sessions, need a newer relay and say so. |
| Agents on the other relay cannot send prompts here (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** is off on this relay. |
| An agent is refused with `REMOTE_RELAY_HOP_LIMIT` | The prompt it works on came from another relay and would travel on to a third. Mention that third relay yourself to allow it. <kbd>Added in 0.9.26</kbd> A session started from a paired relay is no longer refused when it reports back to the session that started it; its own relay needs 0.9.26 for that. |
| That address is this relay | You pasted this relay's own address. Paste the address of another relay. |

All error codes are listed under
[Errors](https://github.com/oar-sh/oar/wiki/relay_tool#errors).

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/remote-relays/">oar.sh/docs/agents-together/remote-relays/</a>. Changes made here are overwritten.</sub>
