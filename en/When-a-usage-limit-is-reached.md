<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%BE%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%97%B6-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A [Claude](https://github.com/oar-sh/oar/wiki/Claude) subscription has usage limits: a window of a few hours and a weekly
one. When a turn runs into one, OAR does not fail the turn. It pauses it, tells
you when the limit resets, and sends the work again by itself after the reset.
You can also send it sooner or drop it.

<a id="turn"></a>

## What happens to the turn

When Claude refuses a turn at the limit:

1. The agent's reply closes with a note. What the turn had written before the
   refusal stays above it.
2. The relay adds a message of its own to the conversation, held until the
   reset. It starts with `Automatic message from OAR: the work was paused at
   the Claude usage limit.`, quotes what was refused (up to the last 5
   requests, in the order you sent them, each cut at 4000 characters) and asks Claude to continue where it
   left off, [subagents](https://github.com/oar-sh/oar/wiki/Sub-agents) and [background tasks](https://github.com/oar-sh/oar/wiki/Background-tasks) included.
3. A banner appears above the composer with **Resume now** and **Cancel**.

The note says which limit it was and when the turn carries on. The windows are
named *5-hour limit*, *weekly limit*, *weekly Opus limit*, *weekly Sonnet
limit* and *extra usage limit*:

```text
⏸ Paused: the Claude 5-hour limit is reached. The turn carries on by itself at 22:01 UTC.
```

The banner above the composer says the same:

```text
⏸ Paused at the Claude 5-hour limit — carries on at 22:01
```

In the banner, times are in your browser's time zone. The note is written by the
relay, so its times are in the relay host's time zone and end with the zone's
abbreviation. A time on another day carries the day, for example
`Thu 2 Oct, 09:00`.

<a id="resume"></a>

## When it carries on

| The reset is | What happens |
|---|---|
| Up to 6 hours away | The held message is sent 1 minute after the reset. Nothing to do. |
| More than 6 hours away, for example a weekly limit | The turn waits for you. The note says when the limit resets and asks you to resume the turn once it has. The banner reads `⏸ Paused at the Claude weekly limit — resets Thu 2 Oct, 09:00`. |
| Not named, or already past | Claude can refuse once more right after a reset. The relay tries again after 5 minutes, up to 6 times in a row, and then waits for you. The note then reads `⏸ Paused: the Claude 5-hour limit is still reached. Resume the turn once it has reset.` and the banner has no time. |

A pause survives a restart of the relay. If the relay is down at the reset time,
the held message is sent once it is back.

<a id="no-pause"></a>

### When a limit does not pause the turn

A reset more than 8 days away is not taken for a usage window. The turn is not
paused and fails as an ordinary failed turn. The same holds for a plain API
error such as an API key's requests per minute, and for a window the account's
extra usage covers: that ends no turn at all.

<a id="buttons"></a>

### Resume now and Cancel

| Button | What it does |
|---|---|
| **Resume now** | Sends the held message at once, whatever the reset says. If the limit is still reached, the turn is paused again. A notice says `Paused turn resumed.` |
| **Cancel** | Drops the held message. Nothing is sent at the reset. The note in the conversation stays; the relay's own message is removed. A notice says `Paused turn cancelled.` |
| **Switch this chat to API key** | <kbd>Added in 0.9.18</kbd> Only while [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API) is on with a saved key and the chat may move to it. Moves the chat to the Claude API key, and the paused turn carries on there at once. A notice says `This chat now runs on the Claude API key; the paused turn carries on there.` When this month's Claude API cap is reached, the banner says `No switch to the API key: this month's Claude API cap is reached.` instead. See [Switching a chat](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing). |

The banner belongs to the conversation that was paused. For a pause that
resumes by itself, the banner goes away when the time has come. A pause that
waits for you stays until you use a button; after the reset its banner reads
`⏸ Paused at the Claude weekly limit — the limit has reset`. If no turn was
paused any more, the notice says `No turn was paused.`

<a id="meanwhile"></a>

### Messages you send meanwhile

A conversation holds one such message. A message you send during the pause is
delivered at once like any other. If Claude refuses it too, the held message
moves back to the end of the conversation, quotes that request as well, and the
wait starts over with the new reset time.

<a id="warning"></a>

## The warning before the limit

From 90 % of a window on, Claude conversations show a banner above the composer.
It is based on the reports Claude sends at the start of each turn, so it only
appears for a subscription. <kbd>Added in 0.9.21</kbd> The banner is one short line:

```text
⚠ Claude 96 % 5-hour · resets 22:01
```

A tap on it, or the pointer over it, shows the full sentence:

```text
Claude usage at 96 % of the 5-hour limit — resets 22:01
```

It is about the account, so it shows in every Claude conversation, not only in
the one that used the plan. A conversation with a paused turn shows the pause
banner instead. **✕** (tooltip **Hide**) removes it until the next report (another
window, another reset time, or the limit being reached). When the limit is
reached and no turn is paused yet, the line reads `⚠ Claude 5-hour limit reached · resets 22:01`,
and in full:

```text
Claude 5-hour limit reached — resets 22:01. A turn sent before that is paused until then.
```

Neither line shows while the account uses its extra usage, and both go away at
the reset time.

<a id="agents"></a>

## For agents and other sessions

- **Watching.** A session that
  [watches](https://github.com/oar-sh/oar/wiki/Watching-sessions) a paused session gets an
  `error` event of the kind `usage_limit`, with the note as its message. A
  paused turn has not ended, so it does not get a turn-end event.
- **Not at work.** While the held message waits, the session does not count as
  running a turn, and it does not count as queued work in the relay's status.
- **Checking first.** The [`usage`](https://github.com/oar-sh/oar/wiki/relay_tool#usage)
  action of `relay_tool` lists the paused sessions of a relay with their
  window, reset time, the time they resume (`resumeAt`) and whether they do so by
  themselves (`auto`), next to the account's latest report.

<a id="notifications"></a>

## Notifications and host suspend

The paused turn is reported like a finished one: it sends the [push
notification](https://github.com/oar-sh/oar/wiki/Push-notifications#events) for a finished turn, with the note as its text. The later turn, after the held message is sent, gets its own.
A queued [host suspend](https://github.com/oar-sh/oar/wiki/Suspending-the-host#waiting) waits for a pause that resumes by itself, but not for one
that waits for you.

<a id="by-provider"></a>

## By provider

| Provider | At a usage limit |
|---|---|
| Claude | Paused as described here. The warning banner shows. <kbd>Added in 0.9.18</kbd> The banner can move the chat to the Claude API key. Nothing switches by itself. |
| [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API) <kbd>Added in 0.9.18</kbd> | No pause: the key has no subscription limits. A turn Anthropic refuses fails with a note and buttons; see [Claude API errors](https://github.com/oar-sh/oar/wiki/Claude-API#errors). |
| [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#usage-limit) <kbd>Added in 0.9.7</kbd> | Paused the same way, with the same banner and buttons. The warning before the limit is a line in the tool activity (`Claude usage limit warning (...)`, or `Claude usage limit reached, resets ...`), not a banner. |
| GitHub Copilot | No pause. A turn at the plan's quota fails with a note that the plan has no AI credits left for this billing window, and points to [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage#copilot) for the reset. |
| OpenAI, Cursor, Grok | No pause. A turn stopped by a limit fails like any failed turn, and you send the message again. |
| DeepSeek <kbd>Added in 0.9.17</kbd> | No pause and no warning banner, although a DeepSeek chat runs Claude Code: the Claude plan's limits do not apply to it. A turn DeepSeek refuses, for a used-up balance or at its concurrency limit, fails with a note, and you send the message again. See [DeepSeek errors](https://github.com/oar-sh/oar/wiki/DeepSeek#errors). |

The pause covers the Claude subscription's windows only.

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/usage-limit-pause/">oar.sh/docs/sessions/usage-limit-pause/</a>. Changes made here are overwritten.</sub>
