<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Fernzugriff-und-Sicherheit-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Acceso-remoto-y-seguridad-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Acc%C3%A8s-%C3%A0-distance-et-s%C3%A9curit%C3%A9-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E4%B8%8E%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E5%AD%98%E5%8F%96%E8%88%87%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The relay listens on the machine it runs on. To use it from a phone on the
road, something has to carry the connection there. These pages cover how you
sign in, the ways to make the relay reachable, and what that exposes.

<kbd>Added in 0.9.27</kbd> Once your phone reaches the relay, sign it in without typing
the relay token: **Settings → Security → Sign in another device** on a browser
that is signed in makes a link that works once, for 10 minutes, with a QR
code, and `oar url --sign-in` prints one in a terminal on the relay host. See
[Sign in another device](https://github.com/oar-sh/oar/wiki/Security#another-device). Who may do what
once signed in is on [Security](https://github.com/oar-sh/oar/wiki/Security).

[Paired relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) reach each other at the
**Public address** each one has in **Settings → Relays**: set it to the
tunnel's or proxy's public address on both relays before pairing. When that
address changes, a keyed relay's keys are held until you confirm the new one
in **Settings → Relays**, then **Re-pair**.

- **[Access and sign-in](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay)**: How the relay decides who gets in — the relay token, the sign-in cookie, rotating the token, this machine only versus LAN, and what is open without a token.
- **[SSH tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-an-SSH-tunnel)**: Let the relay open a reverse SSH tunnel to a server you control, so you can reach it from anywhere without opening a port at home.
- **[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel)**: Give the relay a public HTTPS address without a server of your own: the relay runs Cloudflare's cloudflared for you. Set-up, behavior and troubleshooting.
- **[Reverse proxy](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy)**: Put Caddy, nginx or a tunnel's edge in front of the OAR relay - what the proxy must pass, the config keys for a proxy on another host (trustProxy, allowedOrigins, localhostOnly), and which endpoints answer only the relay's own machine.
- **[Security overview](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not)**: One page for the owner who puts a relay on the internet - the trust model, what is public, what a signed-in browser reaches, where secrets live, what leaves the machine.

---

<sub>This page mirrors <a href="https://oar.sh/docs/remote-access/">oar.sh/docs/remote-access/</a>. Changes made here are overwritten.</sub>
