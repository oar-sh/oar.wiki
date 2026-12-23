<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Remote-access-and-security) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Acceso-remoto-y-seguridad-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Acc%C3%A8s-%C3%A0-distance-et-s%C3%A9curit%C3%A9-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E4%B8%8E%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E5%AD%98%E5%8F%96%E8%88%87%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Das Relay lauscht auf dem Rechner, auf dem es läuft. Damit du es unterwegs vom
Handy aus nutzen kannst, muss etwas die Verbindung dorthin tragen. Diese Seiten
erklären, wie du dich anmeldest, auf welchen Wegen das Relay erreichbar wird
und was das offenlegt.

<kbd>Neu in 0.9.27</kbd> Sobald dein Handy das Relay erreicht, meldest du es an, ohne das
Relay-Token einzutippen: **Settings → Security → Sign in another device**
(Einstellungen → Sicherheit → Weiteres Gerät anmelden) in einem angemeldeten
Browser erzeugt einen Link, der einmal funktioniert, für 10 Minuten, mit einem
QR-Code, und `oar url --sign-in` gibt einen in einem Terminal auf dem
Relay-Host aus. Siehe [Weiteres Gerät anmelden](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device).
Wer nach der Anmeldung was darf, steht auf [Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29).

[Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) erreichen einander
unter der **Public address** (Öffentliche Adresse), die jedes unter **Settings →
Relays** (Einstellungen → Relays) hat: Setz sie vor dem Koppeln auf beiden
Relays auf die öffentliche Adresse des Tunnels oder Proxys. Ändert sich diese
Adresse, werden die Keys eines Relays mit Key festgehalten, bis du die neue
unter **Settings → Relays** bestätigst, dann **Re-pair** (Neu koppeln).

- **[Zugriff und Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29)**: Wie das Relay entscheidet, wer hineinkommt — das Relay-Token, das Anmelde-Cookie, das Rotieren des Tokens, nur dieser Rechner oder LAN und was ohne Token offen ist.
- **[SSH-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29)**: Lass das Relay einen Reverse-SSH-Tunnel zu einem Server öffnen, den du kontrollierst, damit du es von überall erreichst, ohne zu Hause einen Port zu öffnen.
- **[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29)**: Gib dem Relay eine öffentliche HTTPS-Adresse ohne eigenen Server: Das Relay betreibt Cloudflares cloudflared für dich. Einrichtung, Verhalten und Fehlerbehebung.
- **[Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29)**: Caddy, nginx oder den Edge eines Tunnels vor das OAR-Relay stellen - was der Proxy durchlassen muss, die Config-Keys für einen Proxy auf einem anderen Host (trustProxy, allowedOrigins, localhostOnly) und welche Endpunkte nur dem eigenen Rechner des Relays antworten.
- **[Sicherheit im Überblick](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29)**: Eine Seite für den Besitzer, der ein Relay ins Internet stellt - das Vertrauensmodell, was öffentlich ist, was ein angemeldeter Browser erreicht, wo Geheimnisse liegen, was den Rechner verlässt.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/remote-access/">oar.sh/de/docs/remote-access/</a>. Änderungen hier werden überschrieben.</sub>
