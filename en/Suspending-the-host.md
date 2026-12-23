<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%9B%E3%82%B9%E3%83%88%E3%81%AE%E3%82%B9%E3%83%AA%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%AE%A9%E4%B8%BB%E6%9C%BA%E4%BC%91%E7%9C%A0-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%AE%93%E4%B8%BB%E6%A9%9F%E4%BC%91%E7%9C%A0-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**💤 Suspend host** puts the machine the relay runs on to sleep. You use it when you start long work in the evening and want the machine
off once it is finished, without waiting up. The relay does not sleep the
machine at once: it queues the request and waits until nothing is running any
more.

It works only when the relay runs on Windows.

<a id="using"></a>

## Using it

1. Open the [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#suspend) in the chat header and choose **💤 Suspend host**. The
   entry belongs to the relay, not to a conversation, so you need no open
   conversation.
2. The dialog **Suspend host** first reads `Checking what is still running…`,
   then shows one of two things:
   - Work is still active. It says **Agents are still active.** and lists
     what the relay waits for. The button reads **💤 Suspend when idle**.
   - Nothing is running. It says that the host suspends 30 seconds after you
     confirm. The button reads **💤 Suspend host**.
3. Confirm. A notice says `Host suspend queued: the PC sleeps once all agents are done.`
   or, when nothing was running, `Host suspend queued: everything is idle, sleeping in 30 seconds. Cancel from the banner.`

While the suspend is queued, the menu entry reads **💤 Suspend pending…**.

<a id="entry"></a>

## Where the entry is

The entry is in the `︙` menu and is on by default. The switch **Show Suspend
host action** under [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings#appearance) hides or shows it. The switch is
saved per browser, so another device keeps its own value. It only controls the
menu entry: the banner of a queued suspend shows on every device.

The entry is shown whatever the relay runs on. On a relay that does not run on
Windows the dialog says `Host suspend is only available when the relay runs on Windows.`
and has only a **Close** button. Switch the action off there.

<a id="waiting"></a>

## How the wait works <kbd>Added in 0.9.4</kbd>

After you confirm, the relay checks every second. It sleeps the machine when
nothing has been running for 2 minutes. If nothing was running when you
confirmed and nothing has run since, the wait is 30 seconds instead. If work
shows up during the 2 minutes, the clock starts again.

The relay waits for:

- **Turns.** A queued, running or parked [turn](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue) in any conversation. A message
  waiting in a conversation's queue counts.
- **Background tasks.** A [background task](https://github.com/oar-sh/oar/wiki/Background-tasks) of an agent process that is still
  alive.
- **GitHub Actions runs.** An open run (not yet completed) in the GitHub
  repository of a conversation that was busy since you asked. The relay reads
  it with the `gh` command on the machine, in the repository's `origin`
  remote, and looks again about every 20 seconds. While it has not looked yet,
  the banner says `Checking CI state` and the suspend waits. If `gh` cannot
  read a repository, that repository blocks for 15 minutes, then is ignored.
- **Failed checks.** If the relay cannot work out what is active, it counts
  that as work and shows `Activity check failed`, so it never sleeps the
  machine under running agents.

A turn paused at the Claude [usage limit](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) counts as work when it resumes by
itself, and does not when it waits for you to send the held message. See
[Usage limit pause](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached#notifications).

<a id="banner"></a>

### What you see

Every device that has the page open shows a banner, also a device where you
hid the entry:

| Banner | Meaning |
|---|---|
| `💤 Suspend queued — waiting for: …` | Work is active. It names the first two items and `+N more`. |
| `💤 Everything is idle — suspending host in 0:27` | The countdown. |
| `💤 Suspending host now…` | The command has been sent. There is no **Cancel** any more. |

<a id="cancel"></a>

### Cancelling

Press **Cancel** in the banner. You can also open the `︙` menu, choose **💤
Suspend pending…** and press **Cancel queued suspend**. A notice says `Queued host suspend cancelled.`

A queued suspend is held in the relay's memory only. If the relay restarts,
for example for an update, the request is dropped, and you must ask again.

<a id="notification"></a>

## The notification

The push notification **Host suspend fired or was dropped** (title *Host
suspend*) is on by default. It says `All agents finished; the host is suspending now.`
when the machine goes to sleep, and `Queued host suspend dropped: relay restarting.`
when a restart cancelled the request. See
[Notifications](https://github.com/oar-sh/oar/wiki/Push-notifications).

<a id="troubleshooting"></a>

## Troubleshooting

| Problem | What to check |
|---|---|
| The entry is missing | **Show Suspend host action** is off in **Settings → Appearance** on this browser. |
| The dialog says it is only available on Windows | The relay does not run on Windows. |
| The suspend never fires | Open the dialog or read the banner: it names what blocks. An open GitHub Actions run, a background task or a message in a queue also counts. |
| A notice says `Host suspend failed: …` | The suspend command failed. The notice carries the reason. |
| Nothing happens, but the log says `DRY RUN` | `OAR_HOST_SUSPEND_DRY_RUN` is set on the relay. See [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables). |
| The suspend vanished | The relay restarted. Ask again. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/devices/host-suspend/">oar.sh/docs/devices/host-suspend/</a>. Changes made here are overwritten.</sub>
