<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%B0%86-OAR-%E5%AE%89%E8%A3%85%E4%B8%BA%E5%BA%94%E7%94%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The OAR web UI is a Progressive Web App (PWA). Installed, it gets its own icon
and its own window, and it starts without the browser's address bar and tabs.
It is the same web UI the browser shows, served by your relay: there is
nothing else to install on the device, and the relay keeps all sessions.

<a id="needs"></a>

## What it needs

Installing, and [push notifications](https://github.com/oar-sh/oar/wiki/Push-notifications), need a secure context: the relay must be
reached over HTTPS, or through `localhost`. A relay on your network at a plain
`http` address does not qualify, which is the usual reason to set up a tunnel
for a phone: see [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel),
[SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel) or
[Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy). Whether and how the
browser then offers the install is the browser's rule.

<a id="install"></a>

## Installing

Open the relay in the browser of the device and sign in first (see
[First run](https://github.com/oar-sh/oar/wiki/First-run#open)). Then:

| Device and browser | How |
|---|---|
| Android, Chrome | Open the browser menu (**⋮**) and choose **Install app** or **Add to Home screen**. If Chrome says the app is already installed, open it from the launcher or uninstall the old copy first. |
| iPhone and iPad, Safari | Open the relay in Safari, tap **Share**, then choose **Add to Home Screen**. |
| Desktop browsers | Open the browser menu and choose **Install app** (or **Add to Home screen**, where the browser words it so). |

OAR also has its own **⬇** button, at the right of the header of the
conversation list, next to **+ New Chat** and **Status** (on a narrow screen, open the list with **☰**):

- When the browser has offered its install prompt, the button's tooltip reads
  *Install app to home screen*. Pressing it opens that prompt. After you
  accept, OAR shows *Install accepted. The app will appear on your home
  screen.*, and *App installed.* once the browser reports it.
- When the browser has offered none, the tooltip reads *Show install
  instructions*, and pressing the button shows a message with the steps for
  your platform (iPhone and iPad, Android, or any other device), the same as
  the table above.

The button is hidden in the installed app, and in a [shared
conversation](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation), where installing is not offered.

<a id="name"></a>

## Name and icon

The installed app is named by **Settings → Relays → Relay name** (see
[Settings](https://github.com/oar-sh/oar/wiki/Settings#relays)). It holds up to 60 characters;
while it is empty the app is called `OAR`. The label under the icon is the
name's first word, or its first 12 characters when that word is longer. The
same name is what [paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) call
this relay.

The name is stored on the relay and served in the app's manifest to every
browser and address, so the LAN address and a tunnel address agree. The app
belongs to the address it was installed from: a relay behind a reverse proxy
under a path prefix (`remotePath`, see [config.json](https://github.com/oar-sh/oar/wiki/config.json))
is its own app. A new
install uses the name at the time you install. An app that is already
installed on Android gets a new name through Chrome's normal manifest update:
one confirmation prompt shows the new name, then the launcher label changes.
What other systems do with a changed name is up to them.

The icon follows [**Theme**](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#theme): Day mode uses the light icon and a white launch
background, Night mode the dark icon and a dark one. After you change the
theme, the installed app's own launch screen updates when the system refreshes
the app, which on Android can take a day.

To keep several relays apart on one device, install each from its own address
and give each a different **Relay name**: each address is a separate app with
its own icon and label.

<a id="sign-in"></a>

## Signing in inside the app

The relay keeps a browser signed in with a cookie (see
[First run](https://github.com/oar-sh/oar/wiki/First-run#open)). When the installed app
has no valid sign-in, it shows the sign-in box, **Enter your access token to
connect**. Paste the [token](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay#token) into the **Access token** field and press **Connect**. <kbd>Added in 0.9.27</kbd> The box is a form, so your
password manager can fill it. To sign the app in without the token, make a
link on a browser that is signed in, under **Settings → Security → Sign in
another device**, and open it in the app; see
[Sign in another device](https://github.com/oar-sh/oar/wiki/Security#another-device). A new relay token
does not sign the app out: each browser and installed app has its own session,
which **Settings → Security** lists.

<a id="behaviour"></a>

## How the app behaves

<a id="back"></a>

### Back button and back gesture

The system back button or gesture never closes the installed app at once. Back
closes the open file viewer (<kbd>Added in 0.9.9</kbd>) or sub-agent viewer. <kbd>Added in 0.9.21</kbd>
It also closes an open menu, dialog, the composer's chat settings or the
conversation list, and then walks back through the conversations you opened;
on a phone, back from the first one shows the conversation list. See
[Back and forward](https://github.com/oar-sh/oar/wiki/Back-and-forward). When there is nothing
left to go back to, the app shows *Press back
again to close the app*; a second press, without touching the app in between,
closes it. The
file viewer is described under [Back on a phone and in the installed
app](https://github.com/oar-sh/oar/wiki/The-file-viewer#back), the sub-agent viewer under
[The sub-agent viewer](https://github.com/oar-sh/oar/wiki/Sub-agents#viewer).

Before your first touch, the browser lets back leave the app, and a page cannot
change that. In a browser tab the back button stays the browser's.

<a id="fullscreen"></a>

### Fullscreen

The app opens in its own standalone window. On a narrow screen it also asks
the system for fullscreen at your first touch, where the system allows it.
OAR's own **⬇** install button and its fullscreen button are hidden in the app.
The page uses the whole screen, notch included, and keeps its header below the
top safe area.

<a id="background"></a>

### Coming back from the background

A brief app switch changes nothing: the app keeps its connection to the relay
for 45 seconds after it goes to the background. After that it closes the
connection. When you return, it reconnects at
once and re-reads the conversation list and the current conversation, the model
list, the state of the session workers, and open [questions](https://github.com/oar-sh/oar/wiki/Question-cards) and [plan boards](https://github.com/oar-sh/oar/wiki/The-plan-board), so what happened while you were away
appears without you doing anything. The same happens when the device comes back
online or wakes from sleep. While the relay cannot be reached, the [status dot](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard#status-dot)
at the left of the conversation list header is grey and its tooltip reads *Web
relay unreachable*; the app keeps trying.

While the app is in the foreground it tells the relay so, and the relay sends
push notifications only when no device has the app in front.

<a id="updates"></a>

## Updates

The web UI is served by the relay, so an update of OAR on the relay host
changes the UI too. The installed app keeps a copy of its shell, but loads the page and its
scripts from the relay first whenever it can reach it. When it starts and finds
a newer version, it switches to it without asking you; if that fails once, it
removes its stored shell and reloads. You do not reinstall.

<a id="limits"></a>

## Limits

- Offline, the app can open its stored shell, but everything that needs the
  relay does not work: conversations, the file browser, sending a message. The
  app's calls to the relay are never stored.
- The install needs the secure context described under
  [What it needs](#needs).

---

<sub>This page mirrors <a href="https://oar.sh/docs/devices/install-as-app/">oar.sh/docs/devices/install-as-app/</a>. Changes made here are overwritten.</sub>
