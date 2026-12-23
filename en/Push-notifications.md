<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Push notifications tell you when an agent needs you or is done, while OAR is
not open in front of you: a question is waiting, a turn finished, a plan is
ready. They are off by default and you switch them on separately on each
device.

Your own relay sends them to your devices through the push service of your
browser's vendor, with its own Web Push sender and its own VAPID keys. No OAR
server is involved. The relay creates the keys the first time it starts
and keeps them in its database, so they survive restarts. The text of a
notification is only what you allow under
[What a notification shows](#content): by default, a generic line without any
conversation text.

<kbd>Added in 0.9.29</kbd> The relay encrypts and signs the notifications itself, without
the `web-push` package earlier versions used. There is nothing to set up: the
keys stay the ones in the database, and devices that got notifications before
the update keep getting them.

<kbd>Added in 0.9.42</kbd> A [Telegram bot](https://github.com/oar-sh/oar/wiki/Telegram-bots) can send your
sessions' replies, ask cards and errors to a Telegram chat as well. The web
push stays as it is.

<a id="needs"></a>

## What you need

- **A secure page.** Open OAR over HTTPS, or on `localhost`. On any other
  address the browser does not offer push, and the Notifications settings say
  "Push requires a secure context. Open the app over HTTPS (or localhost) to
  enable notifications on this device."
  See [Install as an app](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app) for the same rule.
- **A browser with web push.** It needs service workers, the Push API and the
  Notification API. Otherwise the settings say "This browser does not support
  Web Push notifications." (or "...service workers, which push notifications
  require.").
- **The same on every system.** OAR checks for these browser features and
  nothing else; it has no separate iOS rule. If your iPhone or iPad browser
  does not offer them, the Notifications settings say so.

<a id="setup"></a>

## Switching it on

Do this on every device that should get notifications. The setting is
saved per device, so switching it on in your laptop's browser does nothing for
your phone.

1. Open [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Settings#notifications).
2. Turn on **Enable push notifications on this device**.
3. Allow notifications when the browser asks. The prompt only ever appears
   after you click the switch, never when the page loads.
4. The status line reads "Push notifications are enabled on this device. They
   are only sent while no device has the app open." and the other controls
   unlock. (The exact rule is that no device has OAR visible in the
   foreground; see [When no notification is sent](#suppressed).)
5. Choose the events and what the notifications show (below).

There is no test-notification button. To check that it works, leave OAR in the
background (or close its tab) and let a short turn finish.

Turning the switch off again keeps the device in the list, marked
*disabled*, and stops sending to it. Turning it on again is instant.

<a id="devices"></a>

### The device list

At the bottom of the tab, **Devices** lists every device subscribed on this
relay, newest change first. A row shows:

- the device name (for example `Android Chrome`; it is chosen from the browser
  and system, or *Unnamed device*), with *(this device)* on your own and
  *disabled* where it is switched off;
- **Last delivery**: when a notification last reached it, or *never*, plus the
  last error if the last attempt failed.

**Rename** asks for a new name (up to 80 characters). **Revoke** asks for
confirmation, removes the device from the relay and, on the device you are
using, also removes its subscription from the browser. Another device that you
revoke from here stops receiving at once, but its browser cannot be told from
here: the browser keeps its own subscription until you remove it there. On that
device, open **Settings → Notifications**; the switch shows off. Turn it on
again to receive notifications, or remove the site's notification permission in
that browser's site settings to drop the subscription for good.

<a id="events"></a>

## The events

Each event has its own switch under **Notify about**. The switches belong to
the device, so your phone and your laptop can differ.

| Switch | Default | Title of the notification | Fires when |
|---|---|---|---|
| **Questions from the agent** | On | Claude needs your input | An agent asks you a question and a [question card](https://github.com/oar-sh/oar/wiki/Question-cards) waits for an answer. <kbd>Added in 0.9.20</kbd> Also a card a turn on a [paired relay](#paired-relays) waits on. |
| **Turn completed** | On | Turn completed | A turn finishes (a message folded into a turn that is already running sends none of its own). See [while a turn runs](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#away). |
| **Turn failed** | On | Turn failed | A turn fails. A turn you stopped counts as failed. |
| **Boards (plan reviews)** | On | Plan ready for review | An agent posts a [plan board](https://github.com/oar-sh/oar/wiki/The-plan-board#notifications) for review. |
| **CLI went offline** | Off | CLI offline | The relay loses its connection to the CLI host. |
| **Host suspend fired or was dropped** | On | Host suspend | A queued [host suspend](https://github.com/oar-sh/oar/wiki/Suspending-the-host) fires, or is dropped because the relay shuts down or restarts. |
| **A new browser signed in (sent even while the app is open)** <kbd>Added in 0.9.27</kbd> | On | New browser signed in | Another browser signs in to this relay with the relay token, a sign-in link or the terminal. Sent before the sign-in completes, even while a device has OAR in the foreground, never to the new browser's device. It has a **Sign it out** action, and a tap opens **Settings → Security**. Several within 5 minutes replace one another without ringing again. See [New sign-in notices](https://github.com/oar-sh/oar/wiki/Security#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** <kbd>Added in 0.9.46</kbd> | On | Relay on hold; Relay resumed | The relay goes on [storage hold](https://github.com/oar-sh/oar/wiki/Troubleshooting#storage-hold) (at most one every 15 minutes), and once more when it resumes. |
| **Queued relay restart waited its maximum time** <kbd>Added in 0.9.13</kbd> | On | Relay restart waiting | A queued [relay restart](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#max-wait) has waited its maximum time and asks whether to restart now, keep waiting or cancel. |

> [!NOTE]
> **The title of question notifications**
>
> A question notification names the provider that asks, for example "Claude
> needs your input". When the conversation's provider is not known, it reads "An
> agent needs your input".

<a id="paired-relays"></a>

### Cards on paired relays <kbd>Added in 0.9.20</kbd>

A card that a turn on a [paired relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing)
waits on, an approval or a question the turn is blocked on, notifies you once
in total. A plan card and a question that does not block are not part of this.

- The card's own relay pushes to the devices set up there, as always.
- When that push reached none of your devices, the first paired relay with
  push on that checks the card pushes it instead. That is the case when no
  device is set up on the card's relay, or every send failed. A device with
  that relay open in the foreground counts as reached.
- Its title is `Approval waiting on relay "build-box"` or
  `A question waits on relay "build-box"`. It has no answer buttons; tapping
  it opens the session on that relay.
- It follows the **Questions from the agent** switch and the settings under
  [What a notification shows](#content). With **Message preview** on **None
  (generic text)**, an approval's body names only its kind, such as `New
  session · the session waits`. With a preview, it is the card's summary line,
  such as `New session requested by 'Release lead': Review server, claude-sonnet-5-5`.
  The title names the session only with **Include conversation title** on.

A relay checks its paired relays about every 20 seconds, even with no browser
open. Both relays need OAR 0.9.20 or later: an older relay never pushes
another relay's card.

<kbd>Added in 0.9.27</kbd> Each relay keeps its own sign-in and its own push devices. To
turn push on for a paired relay from this browser, use **Settings → Relays →
This browser on your paired relays → Turn on push there**, which opens that
relay's **Notifications** tab in a new window; **Sign in there** signs in
first. A relay on the same host as this page with another port shares this
browser's sign-in cookie and the two sign each other out; the list warns
about it.

<a id="suppressed"></a>

### When no notification is sent

- **While a device has OAR in the foreground.** If any of your devices shows
  OAR on screen, nothing is sent to any device. <kbd>Added in 0.9.27</kbd> The one
  exception is a new sign-in, which is always sent. A visible page tells the relay
  so every 30 seconds, and the relay counts a device as active for 90 seconds
  after its last report. A page that is hidden reports it at once. If the relay
  cannot tell, it does not send.
- **For a turn another agent started.** When an agent on another relay (or a
  session started by an agent) prompts a session, that turn sends no *Turn
  completed* and no *Turn failed*: the agent is the one waiting and reports to
  you itself. See [agent notes](https://github.com/oar-sh/oar/wiki/Messages-between-agents#notifications).
  Questions still reach you.
- **For a turn that answers relay events.** A turn started by a relay event
  sends neither, for the same reason; a watcher that answers events pushes on
  its own when something matters. Questions are unchanged.
- **Events you switched off** on that device, or a device that is switched off.

A notification that cannot be delivered right away is kept by the push service
for up to 12 hours.

<a id="content"></a>

## What a notification shows

Three settings, also per device, decide how much of the conversation leaves the
relay.

| Setting | Default | Options |
|---|---|---|
| **Include conversation title** | Off | When on, the title reads "Turn completed — *conversation title*", the whole title cut at 120 characters. |
| **Message preview** | None (generic text) | **None (generic text)**, **Truncated**, **Full text**. |
| **Preview length (characters)** | 80 | 20 to 500. Used only with **Truncated**, which adds "…" when it cuts. |

With **Message preview** on **None (generic text)**, the body is a fixed line:

| Event | Body without a preview |
|---|---|
| Question | The agent asked a question. |
| Turn completed | The agent finished its turn. |
| Turn failed | The agent turn failed. |
| Plan ready | The agent posted a board for review. |
| CLI offline | The relay lost its connection to the CLI host. |
| Host suspend | The queued host suspend changed state. |
| Relay restart waiting | The queued relay restart has waited its maximum time. |

With a preview, the body is the question's text, the reply (or the error text
of a failed turn), or the plan board's title. **Full text** is cut at 2000
characters.

The notification also carries a few identifiers the app needs to open the right
conversation (the conversation, question, board or message). A question's
short choices travel with it as well, whatever the preview setting, because
they become the buttons (see [Answering from the notification](#answering)).

Three events ignore the preview setting. **CLI went offline** always shows its
fixed line. **Host suspend fired or was dropped** always shows its own
message ("All agents finished; the host is suspending now." or "Queued host
suspend dropped: relay ..."). **Queued relay restart waited its maximum time**
always shows its own message too, such as "The queued relay restart has
waited 30 min for 2 sessions. Restart now, keep waiting or cancel it.".

For more privacy, leave the title and preview off: then nothing from your
conversations is in the notification.

<a id="tapping"></a>

## Tapping a notification

Tapping a notification opens OAR on that conversation (a notification without
a conversation, such as *CLI offline*, opens OAR itself). If OAR is already open
in a window, that window comes forward and shows the conversation; otherwise
a new window opens. Each event gets its own notification: they stack and do
not replace one another.

<a id="answering"></a>

### Answering from the notification

A question notification can carry buttons for the question's choices:

- up to three choices, and no more buttons than your device shows;
- a choice longer than 120 characters gets no button, and a button's label is
  shortened to 40 characters (the answer sent is the full choice);
- tapping a button sends that answer to the relay without opening OAR, as long
  as the question is still waiting and the browser is signed in to the relay.

If the answer does not land (the question was answered elsewhere, has expired,
or you are offline), the tap opens the conversation instead, so you can see
why. <kbd>Added in 0.9.27</kbd> A browser that was signed out shows *Signed out, open
OAR*: open OAR and sign in again. See [question cards](https://github.com/oar-sh/oar/wiki/Question-cards).

<a id="devices-and-addresses"></a>

## Several devices, expired subscriptions, a new address

- **Several devices.** Every device you switched on gets each notification
  whose event it has switched on. The foreground rule applies to all of them
  together.
- **A subscription that expired.** When the push service reports that a
  subscription no longer exists, the relay removes the device from the list by
  itself. A device that keeps failing for another reason is removed after 8
  failed sends in a row. Switch the setting on again on that device to
  subscribe it afresh.
- **After the relay's address changes.** A subscription belongs to the page
  you switched it on from. Open OAR at the new address on each device and look
  at **Settings → Notifications**: a device that is not subscribed there shows
  the switch off. The old entry stays in the list until you **Revoke** it or
  the push service reports it gone. The relay keeps its push keys across
  restarts, so a restart on the same address does not need a new setup.

<a id="troubleshooting"></a>

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| The switch is greyed out and the status says push needs a secure context | The page is not on HTTPS or `localhost`. Open the relay over HTTPS, for example through a reverse proxy or a tunnel. |
| The status says the browser does not support web push or service workers | Use a browser that supports them. The switch stays off until then. |
| No permission prompt appears | The prompt only appears after you click the switch. If the status says "Notifications are blocked for this site", allow notifications for the site in the browser's site settings, then reopen the Settings dialog. |
| Notifications stopped arriving | Check **Last delivery** and the last error in the device list. Make sure the device is not marked *disabled*, the event switch is on, and the browser still allows notifications. If the device is gone from the list, switch the setting on again. |
| Nothing arrives although the setting is on | Another device may have OAR open in front of you; that suppresses all devices. Close or hide it, and wait a moment. |
| Notifications arrive although OAR is open on another device | The relay counts a device as active only while its page is visible and has reported within the last 90 seconds. A tab that is open but hidden, a phone that is locked, or a connection that dropped does not count. |
| The notification has no conversation text | **Message preview** is on **None (generic text)**, which is the default. Choose **Truncated** or **Full text**. |
| A turn finished and no *Turn completed* arrived | The turn was started by another agent or answered a relay event, or **Turn completed** is off on that device. |
| The answer buttons are missing | The question has no choices, they are longer than 120 characters, or your device shows fewer buttons. A card on a paired relay never has them. Tap the notification and answer in OAR. |

See also [Settings](https://github.com/oar-sh/oar/wiki/Settings#notifications) for the list of
controls, and [usage limit pause](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached#notifications)
for how a paused turn notifies.

---

<sub>This page mirrors <a href="https://oar.sh/docs/devices/notifications/">oar.sh/docs/devices/notifications/</a>. Changes made here are overwritten.</sub>
