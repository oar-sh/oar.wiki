<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/First-run) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Sobald der Befehl `oar` installiert ist (siehe
[Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29)), trennen dich drei Dinge von
einer Konversation: Das Relay braucht eine Config (einen Port und wer es
erreichen darf) und ein [Relay-Token](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#token), es muss laufen, und dein Browser muss sich mit
dem Token anmelden. Diese Seite geht sie in dieser Reihenfolge durch.

<a id="setup"></a>

## Einrichtung

`oar setup` schreibt die Config-Datei, [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) im Zustandsordner von OAR
(`~/.oar` auf macOS und Linux, `%APPDATA%\oar` auf Windows; die [Umgebungsvariable](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29) `OAR_STATE_ROOT` verlegt ihn). Sie legt drei Dinge fest, auf Windows zusätzlich den Autostart:

| Einstellung | Bedeutung | Standard für eine neue Config |
|---|---|---|
| Relay-Token | Das Geheimnis, mit dem du einen Browser anmeldest. <kbd>Neu in 0.9.27</kbd> Es ist nicht Teil der Config: Das Relay behält nur seinen Hash. | Ein zufälliges, für dich erzeugt und einmal angezeigt. |
| Zugriff | *This machine only* (nur dieser Rechner) oder *LAN* (andere Geräte in deinem Netzwerk). | Nur dieser Rechner. |
| Port | Der Port, auf dem das Relay lauscht. | 3333 oder der erste freie Port ab 3333. |
| Autostart (Windows) | <kbd>Neu in 0.9.15</kbd> Ob das Relay von selbst startet: bei der Anmeldung, beim Hochfahren, bevor sich jemand anmeldet, oder gar nicht. Nicht Teil der Config. | Der aktive Modus; bei einer Neuinstallation aus. |

Der Installer für macOS und Linux hat `oar setup --defaults
--start` bereits für dich ausgeführt; ein Relay läuft also mit diesen
Standardwerten, und der Installer hat seine Adresse ausgegeben. Der
Windows-Installer endet mit `oar setup`, das die Fragen unten stellt, das
Relay aber nicht startet: Führe danach `oar start` aus. Nach einem manuellen
`npm install -g` führst du `oar setup` selbst aus, dann `oar start`.

In einem Terminal stellt `oar setup` drei Fragen und zeigt jedes Mal den
aktuellen Wert, sodass Enter ihn behält. <kbd>Neu in 0.9.15</kbd> Auf Windows stellt es
eine vierte, wie das Relay startet ([Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows)):

```text
New relay token? The current one stops working.
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

*At boot* (Beim Hochfahren) verlangt eine Administrator-Bestätigung am PC; eine
abgelehnte Abfrage ändert nichts, und setup schreibt die Config trotzdem.

<kbd>Neu in 0.9.27</kbd> Die Frage nach dem Token kommt nur, wenn schon ein Token
existiert. Ein Ja verlangt, dass du `NEW` tippst. Ein neues Token wird einmal
angezeigt, am Ende, in der Anmeldeadresse und in einer eigenen Zeile:

```text
[oar] Relay token (shown once, keep it in your password manager): oaro1_…
```

Bewahre es in deinem Passwortmanager auf: Danach enthält es keine Datei mehr.
Läuft setup ohne Terminal (durch einen Dienst oder ein Skript), gibt es gar
kein Token aus; führ dann `oar setup --new-token` in einem Terminal auf dem
Relay-Host aus, um eines zu bekommen, das du sehen kannst.

Der gewählte Port muss frei sein. Setup akzeptiert keinen Port, den ein anderes
Programm belegt, und auf WSL keinen, den Windows belegt: Mit `--port` bricht
es ab, bei der Frage fragt es erneut. Das Relay derselben Installation darf
seinen eigenen Port behalten.

Setup nimmt auch Optionen. Gibst du eine von `--port`, `--lan`, `--local`,
`--new-token` oder `--autostart` an, fragt setup gar nichts; was du nicht
angibst, behält seinen aktuellen Wert.

| Option | Was sie tut |
|---|---|
| `--port <port>` | Nutzt diesen Port (eine Zahl von 1 bis 65535). |
| `--lan` | Macht das Relay von anderen Geräten in deinem Netzwerk erreichbar. |
| `--local` | Beschränkt das Relay auf diesen Rechner. Nicht mit `--lan` kombinierbar. |
| `--new-token` | Ersetzt das Relay-Token. <kbd>Neu in 0.9.27</kbd> Es braucht ein Terminal und verlangt, dass du `NEW` tippst; das alte Token funktioniert nicht mehr, angemeldete Browser bleiben angemeldet, Agents arbeiten weiter. |
| `--autostart signin\|boot\|off` | <kbd>Neu in 0.9.15</kbd> Stellt um, wie das Relay von selbst startet, wie [`oar autostart`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#autostart). Nur für globale Installationen. |
| `--defaults` | Fragt nichts. Eine vorhandene Config bleibt, wie sie ist; eine neue bekommt nur dieser Rechner und den ersten freien Port ab 3333. |
| `--start` | Startet zusätzlich das Relay und installiert auf Linux mit systemd-Benutzersession den Dienst, der es bei jeder Anmeldung startet. Der Installer nutzt das. |
| `--migrate-from <dir>` | Für einen früheren Git-Checkout von OAR aus der Zeit vor der Umbenennung: kopiert den Relay-Zustand des Checkouts in `<dir>` in den Zustandsordner von OAR. Der Checkout wird nie verändert. Abgelehnt, solange noch ein Relay daraus läuft. Es läuft jedes Mal, wenn du einen Ordner nennst: Einer, der schon übernommen wurde, meldet das nur, und einer ohne etwas zu übernehmen ist ein Fehler. Siehe [Eine alte Installation umziehen](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#migrate). |

Läuft ein Relay und du änderst Token, Port oder Zugriff, startet setup es neu,
damit die Änderung greift. In einem Terminal fragt es vorher
(*The relay is running. Restart it now to apply the change?*); mit
`--defaults` oder ohne Terminal startet es sofort neu. Antwortest du mit nein,
behält das laufende Relay seine bisherigen Einstellungen bis `oar restart`.

Am Ende gibt setup die Relay-Adresse aus und einen QR-Code, wenn ein Handy sie
erreichen kann (siehe [Vom Handy aus](#phone)).

<a id="start"></a>

## Starten und stoppen

Führe `oar` ohne Argumente in einem Terminal aus, um ein [Menü](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#menu) zu bekommen: einen Header mit dem
Status des Relays (läuft oder gestoppt, Version, Adresse, Port, Zugriff, Dienst)
und einem Eintrag für jeden Befehl. Nutze die Pfeiltasten oder eine Ziffer und
Enter; `q` beendet. Außerhalb eines Terminals gibt `oar` stattdessen den
Status und die Hilfe aus.

Die Befehle, die du zuerst brauchst:

| Befehl | Was er tut |
|---|---|
| [`oar start`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#start) | Startet das Relay im Hintergrund und gibt seine Adresse aus. Ein bereits laufendes Relay bleibt unberührt. |
| [`oar status`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#status) | Sagt, ob das Relay läuft, auf welchem Port und mit welchem Zugriff. Sein Exit-Code ist 0, wenn das Relay läuft, und 3, wenn nicht. |
| [`oar url`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#url) | Gibt die Adresse erneut aus, ohne das Token, und einen QR-Code, wo ein Handy sie nutzen kann. `oar url --sign-in` gibt einen einmaligen Anmeldelink aus. |
| [`oar stop`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#stop) | Stoppt das Relay. Es wartet, bis kein Turn mehr läuft. |
| [`oar restart`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#restart) | Startet es neu und wartet ebenfalls auf laufende Turns. |

`oar start` gibt Zeilen wie diese aus:

```text
[oar] Relay URL: http://localhost:3333/
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

<kbd>Neu in 0.9.27</kbd> Die Adresse enthält kein Token: Das Relay behält nur dessen
Hash. Nur `oar setup` setzt ein Token, das es gerade erzeugt hat, einmal in die
Adresse, und diese Adresse ist ein Passwort. Ist der Zugriff auf nur diesen
Rechner gesetzt, sagt eine Zeile das und nennt die zwei Wege, es vom Handy aus
zu erreichen: LAN-Zugriff oder einen Tunnel.

<a id="open"></a>

## Das Relay öffnen

Öffne die ausgegebene Adresse in einem Browser auf dem Rechner, auf dem das
Relay läuft. Das Relay zeigt ein Anmeldefeld mit **Enter your access token to
connect** (Gib dein Zugriffstoken ein, um dich zu verbinden). Füge das
Relay-Token ein und drück **Connect** (Verbinden); ein falsches zeigt
*Invalid token* (Ungültiges Token). Eine Adresse mit `?token=`, wie
`oar setup` sie mit einem neuen Token ausgibt, meldet dich ohne das Feld an,
und die Adresszeile verliert das Token.

<kbd>Neu in 0.9.27</kbd> Die Anmeldung gibt dem Browser eine eigene Session, in einem
HttpOnly-Cookie, nicht das Token. Sie gilt 30 Tage nach ihrer letzten Nutzung,
und **Settings → Security** (Einstellungen → Sicherheit) listet jeden
angemeldeten Browser. Siehe [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions).

<a id="phone"></a>

### Vom Handy aus

Für ein Handy oder einen anderen Computer im selben Netzwerk schaltest du den
LAN-Zugriff ein:

```bash
oar setup --lan
```

Läuft das Relay, startet setup es neu (in einem Terminal fragt es vorher). Es
gibt eine Adresse mit der Netzwerkadresse deines Rechners anstelle von
`localhost` aus, zusammen mit einem QR-Code. Scanne ihn mit dem
Handy. `oar url` gibt dieselbe Adresse und denselben Code später aus. Der
QR-Code erscheint nur, wenn das Relay LAN-Zugriff hat und der Rechner eine
Netzwerkadresse hat; mit LAN-Zugriff ohne Netzwerkadresse sagt der Befehl das. Auf WSL mit Standard-Netzwerkmodus ist die Adresse WSL-intern, und andere
Geräte erreichen sie nicht, daher gibt setup keinen Code aus: Nutze einen
Tunnel oder stelle WSL auf den Mirrored-Netzwerkmodus um
(`networkingMode=mirrored` in `.wslconfig`).

Die Adresse ist einfaches `http`. Außerhalb deines eigenen Netzwerks nutze
einen der Tunnel von OAR, die HTTPS hinzufügen (siehe [Von außerhalb deines Netzwerks](#outside)).

<kbd>Neu in 0.9.27</kbd> Um das Handy anzumelden, ohne das Token zu tippen, öffne in
einem angemeldeten Browser **Settings → Security → Sign in another device**
(Einstellungen → Sicherheit → Weiteres Gerät anmelden), drück **Make a sign-in
link** (Anmeldelink erstellen), dann **Show QR code** (QR-Code zeigen), und
scanne ihn mit dem Handy. In einem Terminal auf dem Relay-Host gibt
`oar url --sign-in` einen solchen Link und QR-Code aus. Jeder der beiden Links
funktioniert einmal, für 10 Minuten. Siehe
[Weiteres Gerät anmelden](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device).

<a id="lost-token"></a>

### Wenn du das Token verlierst

<kbd>Neu in 0.9.27</kbd> Keine Datei enthält das Token, also kann es nichts erneut
ausgeben. Nutze in einem Browser, der noch angemeldet ist,
**Settings → Security**: **Sign in another device** für ein weiteres Gerät
oder **Generate new relay token** (Neues Relay-Token erzeugen). Ist kein
Browser angemeldet, führ `oar setup --new-token` in einem Terminal auf dem
Relay-Host aus: Tippe `NEW`, dann zeigt es ein neues Token einmal an und
startet das Relay neu. Browser, die noch angemeldet sind, bleiben angemeldet.

<a id="first-look"></a>

## Der erste Blick

Der erste Bildschirm ist die leere Konversationsansicht. Was dort steht, hängt
vom Relay ab:

- **Set up a provider** (Provider einrichten), wenn kein Provider bereit ist.
  Es bietet **Open Settings** (Einstellungen öffnen) und **+ New chat** (Neuer Chat). Jeden Provider
  schaltest du unter **Settings → Providers** (Einstellungen → Provider) ein.
  <kbd>Neu in 0.9.30</kbd> Ein neues Relay startet nur dann mit eingeschaltetem GitHub
  Copilot, wenn die Copilot CLI bei seinem ersten Start installiert und
  einmal gelaufen ist.
  GitHub Copilot nutzt die Copilot CLI, die auf dem Relay-Host angemeldet ist,
  und <kbd>Neu in 0.9.28</kbd>
  **Settings → Providers → Copilot** (Einstellungen → Provider → Copilot) kann
  sie installieren.
  [Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29)
  sagt, was jeder braucht.
- **Start your first chat** (Starte deinen ersten Chat), wenn ein Provider
  bereit ist. **+ New chat** ist der Hauptbutton.

**⚙️ Settings** ist im `︙`-Menü oben in einer Konversation, und der leere
Bildschirm hat ebenfalls einen Button dafür. Auf einem schmalen Bildschirm
zeigt der Button **☰** die Konversationsliste.

**+ New Chat** in der Seitenleiste öffnet den Dialog, in dem du Provider,
Modell und Arbeitsordner wählst. [Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29)
beschreibt ihn Feld für Feld.

<a id="service"></a>

## Am Laufen halten

`oar start` lässt das Relay laufen, bis du es stoppst oder der Rechner neu
startet. Damit es bei jeder Anmeldung startet, richtet [`oar service install`](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29) das auf Linux mit systemd-Benutzersession
und auf Windows ein; das Menü hat einen Eintrag dafür. <kbd>Neu in 0.9.15</kbd> Auf
Windows startet `oar autostart boot` es stattdessen beim Hochfahren, bevor
sich jemand anmeldet. Auf macOS gibt es das
noch nicht: Starte das Relay dort mit `oar start`.

<a id="outside"></a>

## Von außerhalb deines Netzwerks

OAR hat eingebaute Tunnel-Unterstützung, um das Relay von außerhalb deines
Netzwerks über HTTPS zu erreichen: einen [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29)
oder einen [SSH-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29). Lies vorher
[Was OAR offenlegt](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29).

<a id="troubleshooting"></a>

## Wenn es nicht startet

| Was du siehst | Was du tust |
|---|---|
| `Port 3333 is in use by another program (or by a relay with another token).` von `oar start` | Ein anderes Programm nutzt den Port, oder ein Relay mit einem früheren Token läuft noch. Die Meldung schlägt `oar setup --port <port>` vor. |
| `Port 3333 is held by another program, or by a relay with another token.` von `oar status`, `oar stop` oder `oar restart` | Dieselbe Ursache. `oar stop` und `oar restart` fügen eine zweite Zeile mit der Prozess-ID hinzu, wenn ein Relay dieser Installation zu laufen scheint: Starte es über seine Web-Oberfläche neu, im `︙`-Menü mit **🌄 Restart web relay** (Web-Relay neu starten), oder beende diesen Prozess, dann führe `oar start` aus. `oar status` gibt keinen solchen Hinweis. |
| `Port 3333 is in use by another program.` von `oar setup` | Dieselbe Ursache. Setup fragt nach einem anderen Port oder fordert dich mit `--port` auf, einen zu wählen. |
| `The relay did not come up — see …/server-err.log` | Das Relay ist gestartet und hat sich beendet. Die Meldung nennt die Logdatei im Ordner `logs` von OAR; lies die letzten Zeilen. `oar doctor` zeigt die verwendete Installation, den Zustandsordner und die Config. |
| Ein von Hand gestarteter Server beendet sich sofort mit *Relay already running* oder *Relay appears to be owned by another live process* | Pro Datenordner darf nur ein Relay laufen. Die Meldung erscheint in diesem Terminal oder in `server-err.log`, wenn `oar` es gestartet hat, und nennt die Prozess-ID des Relays, das die Sperre hält, sowie die Sperrdatei. <kbd>Neu in 0.9.14</kbd> Sie endet mit dem, was zu tun ist (`oar stop, or end process <pid>`), und das Relay beendet sich mit Code 78. Stoppe dieses Relay mit `oar stop` und starte dann erneut. Siehe [Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock). |
| WSL: Der Browser unter Windows zeigt eine andere Seite oder lehnt das Token ab | Im Standard-Netzwerkmodus von WSL kann ein Port in der Distro frei sein, während ein Windows-Programm darauf lauscht, und `localhost:<port>` in einem Windows-Browser erreicht dann dieses Programm. `oar setup` wählt einen Port, der auf beiden Seiten frei ist, und `oar status`, `oar start` und `oar doctor` warnen, wenn Windows den Port belegt. Wähle mit `oar setup --port <port>` einen anderen. |
| *Invalid token* im Anmeldefeld | Nutze das Token aus deinem Passwortmanager. Nach einem neuen Token funktionieren alte Tokens und alte `?token=`-Adressen nicht mehr. Verloren? Siehe [Wenn du das Token verlierst](#lost-token). |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | Du hast Token, Port oder Zugriff geändert, während das Relay lief. `oar restart` übernimmt die Änderungen. |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/getting-started/first-run/">oar.sh/de/docs/getting-started/first-run/</a>. Änderungen hier werden überschrieben.</sub>
