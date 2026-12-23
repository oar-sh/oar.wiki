<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Install) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR ist ein Relay, das du auf deinem eigenen Rechner betreibst. Die
Installation bringt den Befehl `oar` auf diesen Rechner. Auf macOS und Linux
erledigt eine Zeile alles: Sie findet oder holt Node.js, installiert OAR,
schreibt die Config und startet das Relay. Auf Windows muss Node.js für den
Installer schon vorhanden sein, und du kannst immer auch mit npm oder aus einem
Git-Checkout installieren.

<a id="requirements"></a>

## Voraussetzungen

| Voraussetzung | Nötig für | Hinweise |
|---|---|---|
| macOS, Linux, Windows oder WSL | den Relay-Host | Der Installer für macOS und Linux kann Node.js für x64- und arm64-CPUs holen. WSL nutzt den Linux-Installer. <kbd>Neu in 0.9.23</kbd> Auf Linux glibc 2.34 oder neuer, zum Beispiel Debian 12, Ubuntu 22.04 oder RHEL 9; siehe [Linux braucht glibc 2.34](#glibc) |
| Node.js 22.13 oder neuer | immer | Der Installer für macOS und Linux lädt eine eigene Kopie, wenn deine fehlt oder zu alt ist. Der Windows-Installer prüft nur |
| tmux (optional) | Linux und macOS | Session-Worker laufen in abgekoppelten tmux-Sessions. Ohne tmux laufen sie als einfache Hintergrundprozesse. Windows nutzt tmux nie |
| `cloudflared` (optional) | den eingebauten [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) | OAR liefert keins mit; installiere es selbst |
| Die CLI oder ein Key eines Providers (optional) | Chats mit diesem Provider | Jeder Provider hat seine eigene Anmeldung; siehe die [Provider-Seiten](https://github.com/oar-sh/oar/wiki/Provider-%28DE%29) |
| Die npm-Registry, einmal pro Version eines Agent-SDKs | Chats mit Claude, Claude API, DeepSeek und Cursor | <kbd>Neu in 0.9.24</kbd> Das Relay lädt das Agent-SDK, das ein solcher Chat braucht, wenn du den Provider einrichtest oder zum ersten Mal nutzt: etwa 360–370 MB für Claude, 40–50 MB für Cursor. Siehe [Agent-SDKs](#agent-sdks) |
| Python 3, make und ein C++-Compiler | nur auf Android unter Termux, 32-Bit-ARM und FreeBSD | <kbd>Neu in 0.9.23</kbd> [`oar build-native`](#build-native) baut dort damit das SQLite-Binding. Unter Termux: `pkg install python clang make` |

Mehr braucht die Installation nicht. Provider fügst du hinzu, wenn OAR läuft.

<a id="unix"></a>

## macOS und Linux

```bash
curl -fsSL oar.sh/install | sh
```

Du kannst das Skript vorher unter [oar.sh/install](https://oar.sh/install)
lesen. Es braucht `curl` oder `wget`, und `tar`, wenn es Node.js holen muss. Als
root läuft es nicht: OAR wird pro Benutzer installiert, und nichts braucht root.

<a id="unix-steps"></a>

### Was es tut

1. Es sieht nach, was der Rechner hat, und gibt einen Plan aus: welches Node.js
   es nutzt, wohin es OAR installiert, was es in dein Shell-Profil schreibt und
   wie das Relay gestartet wird.
2. Es fragt `Continue? [Y/n]`. Enter oder `y` macht weiter; jede andere Antwort
   ändert nichts.
3. Es installiert das Paket `@oar-sh/oar` (das neueste Release, sofern du keine
   Version oder keinen Kanal festlegst).
4. Es führt `oar setup --defaults --start` aus: Es schreibt die Config
   (Zugriff nur von diesem Rechner, den ersten freien Port ab 3333 oder den
   Port, den du mit `OAR_PORT` setzt), erzeugt ein Relay-Token und startet das
   Relay. Es gibt die Relay-URL und einen QR-Code aus. <kbd>Neu in 0.9.27</kbd> Ein neues
   Token wird einmal angezeigt, in dieser Adresse und in einer eigenen Zeile:
   Bewahre es in deinem Passwortmanager auf, denn danach enthält es keine Datei
   mehr.
5. Es gibt die Version aus, meldet, dass das Relay läuft, und nennt die Befehle
   `oar`, `oar setup` und `oar doctor`.

<kbd>Neu in 0.9.23</kbd> Zwischen Schritt 3 und 4 führt es [`oar build-native`](#build-native)
aus, das nichts zu tun hat, wo ein vorgefertigtes SQLite-Binding mitkommt.
Scheitert der Build, hält der Installer dort an und sagt, wie du das Binding
baust. Ein festgelegtes Release vor 0.9.23 hat diesen Befehl nicht, und der
Installer überspringt den Schritt.

Auf Linux mit einer systemd-Benutzersitzung wird das Relay als [systemd-Benutzerdienst](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux) gestartet und ist so nach einem Neustart wieder da. Anderswo (macOS, Container, WSL
ohne systemd) wird es im Hintergrund gestartet, und `oar start` startet es
nach einem Neustart wieder.

<a id="unix-where"></a>

### Wohin es installiert

Welcher von drei Fällen gilt, hängt vom Node.js auf dem Rechner ab.

| Der Rechner hat | Was der Installer tut |
|---|---|
| Node.js 22.13 oder neuer und einen globalen npm-Ordner, in den du schreiben kannst (nvm, fnm, Homebrew, ein Benutzer-Prefix) | Führt `npm install -g` aus, wie du es von Hand tun würdest |
| Node.js 22.13 oder neuer, aber einen globalen npm-Ordner, der root braucht (ein Paket der Distribution oder von NodeSource) | Installiert das Paket mit deinem Node.js nach `~/.oar/npm` und legt einen Befehl `oar` in `~/.local/bin` ab. Dein npm-Setup bleibt unverändert |
| Kein Node.js, eins älter als 22.13, ein Node.js ohne npm oder `OAR_NODE=private` | Lädt das aktuelle Node.js 24 von nodejs.org nach `~/.oar/runtime/node` (Prüfsumme geprüft, etwa 30 MB), installiert damit das Paket nach `~/.oar/npm` und legt einen Befehl `oar` in `~/.local/bin` ab |

Nur OAR nutzt sein eigenes Node.js. Der Befehl `oar` in `~/.local/bin` setzt
dieses Node.js ans Ende von `PATH`, sodass ein eigenes Node.js in den Sessions
des Relays weiterhin zuerst kommt.

In den letzten beiden Fällen, wenn `~/.local/bin` nicht in deinem `PATH` liegt,
nennt der Installer die Änderung in seinem Plan und hängt dann eine
Kommentarzeile (`# added by the OAR installer`) und eine Zeile `export PATH` an
die Startdatei deiner Shell an: `~/.zshrc` für zsh, `~/.bash_profile` für bash
auf macOS, `~/.bashrc` für bash auf Linux, sonst `~/.profile`. Neue Terminals
finden `oar`; im aktuellen führst du die Zeile `export PATH=...` aus, die der
Installer ausgibt.

<a id="unix-options"></a>

### Optionen

Flags stehen nach `sh -s --`. Variablen stehen vor `sh`.

| Option | Wirkung |
|---|---|
| `--yes`, `-y` | Überspringt die Frage. Für Skripte und CI |
| `OAR_YES=1` | Dasselbe wie `--yes` |
| `OAR_VERSION=x.y.z` | Installiert diese Version statt der neuesten |
| `OAR_CHANNEL=beta` | Installiert aus dem Beta-Kanal statt aus dem stabilen. Jeder andere Wert bedeutet stabil. `OAR_VERSION` hat Vorrang |
| `OAR_PORT=n` | Setzt den Relay-Port in der Config |
| `OAR_NODE=private` | Nutzt OARs eigenes Node.js in `~/.oar/runtime/node`, auch wenn deins reichen würde |
| `OAR_DRY_RUN=1` | Gibt den Plan aus und installiert nichts |

Jedes andere Flag beendet den Installer mit `unknown option`.

```bash
curl -fsSL oar.sh/install | sh -s -- --yes
curl -fsSL oar.sh/install | OAR_VERSION=0.9.19 OAR_PORT=3400 sh
curl -fsSL oar.sh/install | OAR_DRY_RUN=1 sh
```

<a id="unix-again"></a>

### Erneut ausführen

Der Installer kann jederzeit erneut laufen. Er installiert das Paket noch einmal
(das neueste Release, sofern du keins festlegst) und dient so auch als Update.
Er behält eine vorhandene Config, nutzt OARs eigenes Node.js weiter, wenn es
noch neu genug ist, schreibt den Starter `oar` neu und fügt die `PATH`-Zeilen
nur einmal in dein Profil ein.

<a id="unix-no-tty"></a>

### Ohne Terminal ausführen

Per Pipe aus `curl` stellt das Skript seine Frage im Terminal. Ohne Terminal,
etwa in einem CI-Job, bricht es mit `no terminal to ask on` ab und ändert
nichts. Gib in diesem Fall `--yes` mit.

<a id="unix-limits"></a>

### Wo es aufhört

- Es hat kein Node.js-Build für musl-Systeme wie Alpine und keins für andere
  CPUs als x64 und arm64. Installiere Node.js 22.13 oder neuer selbst und führe
  den Installer dann erneut aus.
- Wenn nodejs.org nicht erreichbar ist, ein Download oder eine Prüfsumme
  fehlschlägt oder das geladene Node.js nicht läuft, bricht es ab und
  installiert nichts.
- Releases vor 0.9.8 installieren genauso, aber ihr `oar setup` kann das Relay
  nicht starten. Der Installer schreibt dann nur die Config und startet das
  Relay nicht.

<a id="windows"></a>

## Windows

```powershell
irm oar.sh/install.ps1 | iex
```

Dafür brauchst du PowerShell 5 oder neuer und ein bereits installiertes
Node.js 22.13 oder neuer. Anders als der Installer für macOS und Linux holt er
kein Node.js, fragt nicht nach einer Bestätigung und startet das Relay nicht.
Er tut Folgendes:

1. Prüft, dass `node` und `npm` vorhanden sind und Node.js neu genug ist.
2. Gibt den Plan aus.
3. Führt `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar` aus.
   <kbd>Neu in 0.9.24</kbd> Das aktuelle Release braucht kein `--allow-scripts`: Die
   Liste ist für ein festgelegtes älteres Release da, und ihre Namen ändern an
   einem neueren nichts. <kbd>Neu in 0.9.23</kbd> Danach führt es [`oar build-native`](#build-native) aus, das unter Windows
   auf x64 und arm64 nichts zu tun hat, und hält an, wenn es scheitert.
4. Führt `oar setup` aus. In einem Terminal fragt es, ob ein neues Relay-Token
   erzeugt werden soll, nach dem Zugriff (nur dieser Rechner oder LAN), dem Port
   und, <kbd>Neu in 0.9.15</kbd> wie das Relay startet: bei der Anmeldung, beim
   Hochfahren, bevor sich jemand anmeldet (eine Administrator-Abfrage), oder gar
   nicht. Dann schreibt es die Config und gibt die Relay-URL aus.

Führe danach `oar start` aus, um das Relay zu starten; der gewählte Autostart
startet es bei der nächsten Anmeldung oder beim nächsten Hochfahren.
[`oar autostart`](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows) ändert den Modus
später. Wie es weitergeht, steht unter
[Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29).

| Option | Wirkung |
|---|---|
| `$env:OAR_VERSION = '0.9.19'` | Installiert diese Version statt der neuesten |
| `$env:OAR_CHANNEL = 'beta'` | Installiert aus dem Beta-Kanal statt aus dem stabilen |
| `$env:OAR_DRY_RUN = '1'` | Gibt den Plan aus und installiert nichts |

Setz die Variable im selben PowerShell-Fenster vor dem Befehl. Der
Windows-Installer kennt kein `OAR_PORT`; `oar setup` fragt nach dem Port, oder
du führst `oar setup --port <port>` aus.

> [!NOTE]
> **PowerShell blockiert Skripte**
>
> Der Installer ruft die `.cmd`-Shims von `npm` und `oar` auf, weil die
> Standard-Ausführungsrichtlinie von Windows PowerShell die `.ps1`-Varianten
> ablehnt. Ist deine Richtlinie `Restricted` oder `AllSigned`, sagt er dir das am
> Ende. Tipp `oar.cmd` statt `oar`, oder erlaube lokale Skripte einmalig:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

Wenn die Installation klappt, `oar` aber nicht gefunden wird, öffne ein neues
Terminal und führe dann `oar.cmd setup` aus.

<a id="npm"></a>

## npm

```bash
npm install -g @oar-sh/oar
oar setup
```

<kbd>Neu in 0.9.24</kbd> Das Paket belegt auf Linux x64 etwa 50 MB, und keine seiner
Abhängigkeiten hat ein Installationsskript, also braucht npm 12 kein
`--allow-scripts`. Die Agent-SDKs von Claude und Cursor sind nicht darin: Das
Relay lädt das SDK, das ein Provider braucht, bei der ersten Nutzung; siehe
[Agent-SDKs](#agent-sdks).

<kbd>Neu in 0.9.34</kbd> Das Paket enthält eine `npm-shrinkwrap.json`. Mit npm 11
installiert `npm install -g @oar-sh/oar` (auch über die Installer von oar.sh
und `oar update`) genau die Versionen, mit denen das Release getestet wurde,
die Abhängigkeiten der Abhängigkeiten eingeschlossen. npm 12 ignoriert diese
Datei; dort bleiben die eigenen Abhängigkeiten von OAR in ihren exakten
Versionen, und deren Abhängigkeiten kommen in den neuesten Versionen, die ihre
Bereiche erlauben, wie bisher.

Ein älteres Release braucht unter npm 12 die Erlaubnis für seine
Installationsskripte. 0.9.23 braucht `--allow-scripts=koffi`, 0.9.22 oder
älter die längere Liste `--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`;
siehe [Zurück zu 0.9.23](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-23). npm 10 und 11
akzeptieren das Flag und brauchen keins.

> [!WARNING]
> **Releases vor 0.9.24: nie mit --ignore-scripts**
>
> `--ignore-scripts` überspringt jedes Installationsskript. In 0.9.23 ist das
> das von koffi, bis 0.9.22 außerdem das des nativen SQLite-Moduls, sodass das
> Relay nicht starten kann, und die Kopie der Daten einer früheren Version.

<a id="build-native"></a>

### Termux, 32-Bit-ARM, FreeBSD <kbd>Neu in 0.9.23</kbd>

better-sqlite3, OARs SQLite-Modul, bringt sein Binding für Linux, macOS und
Windows auf x64 und arm64 mit. Überall sonst, auf Android unter Termux, auf
32-Bit-ARM und auf FreeBSD, kompiliert `oar build-native` es einmal im
installierten Paket. Dafür braucht es Python 3, make und einen C++-Compiler. In
Termux:

```sh
pkg install nodejs python clang make
npm install -g @oar-sh/oar
oar build-native
oar setup
```

Der Build dauert ein paar Minuten. Ein Relay, das ohne das Binding startet,
nennt den Befehl, den du ausführen musst, und beendet sich. Spätere Updates mit
dem Button **Update** (Aktualisieren) oder mit `oar update` bauen das Binding
selbst, bevor das Relay neu startet; siehe
[Aus der Weboberfläche aktualisieren](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#web).
<kbd>Neu in 0.9.33</kbd> `oar build-native` nimmt das node-gyp, das zu npm gehört, oder
eines, das du mit `npm install -g --ignore-scripts node-gyp` installiert hast;
selbst lädt es keines herunter. Ein Update prüft, bevor es irgendetwas
installiert, ob diese Werkzeuge da sind; fehlt eines, lehnt es ab und nennt,
was zu installieren ist.

<kbd>Neu in 0.9.24</kbd> Keines der beiden Agent-SDKs hat einen Build für Android unter
Termux, 32-Bit-ARM oder FreeBSD. Dort melden Chats mit Claude, Claude API,
DeepSeek und Cursor, dass das SDK auf dieser Plattform nicht verfügbar ist;
Chats mit Copilot und OpenAI funktionieren. Auf Android zählt OAR in einem
Debian, das in Termux läuft, als Linux arm64, wo sich beide SDKs installieren.
Siehe [Agent-SDKs](#agent-sdks-platforms).

<a id="glibc"></a>

### Linux braucht glibc 2.34 <kbd>Neu in 0.9.23</kbd>

Das Binding, das better-sqlite3 für Linux auf x64 und arm64 mitbringt, braucht
glibc 2.34 oder neuer, zum Beispiel Debian 12, Ubuntu 22.04 oder RHEL 9. Auf
einem älteren System hält das Relay bei seinem ersten Start an und sagt, dass du
das Betriebssystem aktualisieren sollst. Ein mit `oar build-native` gebautes
Binding würde dort nicht genutzt. Bleib bei 0.9.22, bis das System aktualisiert
ist.

`oar setup` legt die Config an und gibt die Relay-URL aus, startet das Relay
aber nur, wenn du `--start` mitgibst. Nutze danach `oar start`. Der globale
Ordner von npm muss beschreibbar sein und sein `bin`-Ordner in deinem `PATH`
liegen; `npm prefix -g` zeigt, wo er ist. Wenn er root braucht, nimm kein
`sudo`: Führe stattdessen auf macOS oder Linux den Installer aus. Für spätere
Updates führst du [`oar update`](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#cli) aus.

<a id="checkout"></a>

## Aus einem Git-Checkout

```bash
git clone https://github.com/oar-sh/oar
cd oar
npm install
node bin/oar.js setup   # writes server/config.json and makes a relay token, shown once
npm start               # the same as: node server/server.js
```

Ein Checkout unterscheidet sich in diesen Punkten von einer globalen Installation:

- **Der Zustand liegt im Repository:** `server/config.json`, `server/data/`,
  `server/uploads/`, `server/logs/` und <kbd>Neu in 0.9.20</kbd> `server/backups/`. Eine globale Installation hält ihren
  Zustand in `~/.oar` (siehe [Wo OAR seine Dateien ablegt](#files) und [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#state-folder)).
- **Er aktualisiert sich nie selbst.** Aktualisiere mit `git pull`, `npm install`
  und starte das Relay dann mit [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart) (Web-Relay neu starten) im Menü `︙` einer Konversation neu.
  `oar update` ist für globale Installationen.
- **`oar start`, `oar stop` und `oar restart` gibt es nur für globale Installationen.**
  In einem Checkout führt `npm start` das Relay im Vordergrund aus. <kbd>Neu in 0.9.23</kbd>
  Ein Relay, das in einem Terminal gestartet wurde, gibt seine Log-Zeilen mit
  ihrer Uhrzeit aus, wie unter einem Dienst. <kbd>Neu in 0.9.20</kbd>
  Unter Linux führt `node bin/oar.js service install` den Checkout stattdessen
  als systemd-User-Service aus, und `node bin/oar.js start`, `stop`, `restart`
  und `status` laufen dann darüber. Siehe [In einem
  Git-Checkout](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux-checkout).
- <kbd>Neu in 0.9.42</kbd> **Er lädt die Agent-SDKs wie eine globale Installation**, in
  denselben Ordner: `npm install` installiert sie nicht. Siehe [In einem
  Git-Checkout](#agent-sdks-checkout).

`node server/server.js --port <port>` überschreibt den Port der Config für
einen Lauf, ohne ihn zu speichern. <kbd>Neu in 0.9.27</kbd> `server/config.json` enthält
kein Token: Das Relay behält den Hash des Tokens in seinem Datenordner, und
`node bin/oar.js setup` erzeugt eines und zeigt es einmal an. Ein
`--token <token>` wird nur beim allerersten Start gelesen, wenn noch kein
Token gespeichert ist, und danach mit einer Warnung ignoriert, denn andere
Prozesse auf dem Host können eine Befehlszeile lesen.

<a id="agent-sdks"></a>

## Agent-SDKs <kbd>Neu in 0.9.24</kbd>

Chats mit Claude, Claude API und DeepSeek laufen auf dem Claude Agent SDK,
Chats mit Cursor auf dem Cursor SDK. Keins von beiden ist im Paket: Das Relay
lädt das SDK, das ein Provider braucht, aus der npm-Registry, in genau der
Version, die dieses Release von OAR festlegt. Ein Provider, den du nie nutzt,
kostet keinen Download und keinen Speicherplatz. Chats mit Copilot und OpenAI
brauchen keinen Download: Sie laufen auf der Runtime, die mit der Copilot CLI
kommt. Auch Claude Cloud und Grok brauchen kein SDK.

<a id="agent-sdks-when"></a>

### Wann das Relay eins lädt

Immer im Hintergrund:

- wenn du seinen Provider einrichtest: eine Claude-Anmeldung, oder Claude,
  Claude API, DeepSeek oder Cursor eingeschaltet oder mit einem Key versehen in
  [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#providers) (Einstellungen → Provider);
- beim ersten Chat eines Providers, dessen SDK fehlt. Der Chat öffnet sich
  sofort und zeigt den Hinweis unten; deine Nachricht wartet in der Queue und
  wird zugestellt, wenn die Installation endet;
- wenn das Relay startet, für jeden Provider, der in Gebrauch ist:
  eingeschaltet, angemeldet oder mit einer Konversation, die nicht archiviert
  ist. Nach einem Update sind das die Versionen des neuen Release, sodass der
  erste Chat mit Claude oder Cursor nach einem Update auf diesen Download
  warten kann. Das Relay läuft währenddessen; der Start wartet nie darauf.

```text
⏳ Installing the Claude Agent SDK on the relay host, once for this version. Your message is delivered when it is ready.
```

Wenn die Installation scheitert, zeigt der Chat die Ursache, und die Nachricht
bleibt in der Queue, bis das SDK installiert ist, durch ein **Retry** (Erneut
versuchen) in den Einstellungen oder durch den automatischen neuen Versuch.
Siehe [Fehlerbehebung](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#agent-sdks).

<a id="agent-sdks-row"></a>

### Verfolgen und erneut versuchen

Die Tabs **Claude**, **Claude API**, **DeepSeek** und **Cursor** in
**Settings → Providers** haben jeweils eine Zeile für ihr SDK,
**Claude Agent SDK** oder **Cursor SDK**: seinen Zustand, die festgelegte und die installierte
Version, ein **Install log** (Installationslog) und **Install** (Installieren),
**Cancel** (Abbrechen), **Retry** oder **Reinstall** (Neu installieren), je
nachdem, was der Zustand braucht. Die
[Referenz der Einstellungen](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#agent-sdk-rows) listet
die Zustände.

Der Fortschritt einer Installation, die Ausgabe von npm und die Bytes, die es
lädt, wird alle 15 Sekunden geprüft; 5 Minuten ohne Fortschritt gelten als
Netzwerkfehler. Eine Installation dauert höchstens 2 Stunden, was für das
Claude SDK bei einer Leitung bis hinunter zu etwa 0,4 Mbit/s reicht. Ein
Download, der mangels Verbindung scheitert oder so hängen bleibt, wird nach 1,
5 und 15 Minuten erneut versucht. Jeder andere Fehler wartet auf **Retry** oder
den nächsten Start des Relays.

Auf einem Headless-Host zeigen [`oar sdk`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#sdk) und
`oar doctor` den SDK-Ordner und für jedes SDK die festgelegte Version, die
installierte Version und den Zustand, und `oar sdk install claude` installiert
eins ohne das Relay.

<a id="agent-sdks-network"></a>

### Netzwerk

Diese Provider funktionieren nicht offline: OAR braucht die npm-Registry einmal
pro SDK-Version. Der Download führt das npm neben dem Node.js des Relays mit
deiner npm-Config aus, sodass ein Registry-Mirror, ein Proxy, `cafile`, der
Cache von npm und seine Einstellungen `offline` und `prefer-offline` gelten.
Andere npm-Einstellungen, die nur ein Elternprozess in die Umgebung des Relays
gelegt hat, bleiben außen vor.

<a id="agent-sdks-space"></a>

### Speicherplatz

Die SDKs liegen in `sdks/` im Zustandsordner, `~/.oar/sdks` oder auf Windows
`%APPDATA%\oar\sdks`; `OAR_SDK_DIR` verschiebt diesen Ordner. Auf Windows muss
es ein lokaler Ordner sein, kein Netzwerkpfad, und höchstens 120 Zeichen lang.

| SDK | Größe |
|---|---|
| Claude Agent SDK | etwa 360–370 MB auf Windows und Linux x64, etwa 345–350 MB auf macOS arm64, das meiste davon das Binary von Claude Code |
| Cursor SDK | 40–50 MB |
| Windows-Hilfsmodul, koffi | etwa 3 MB, nur Windows |

Das Relay behält die festgelegte Version, die davor und jeden Ordner, den eine
laufende Session noch nutzt; ältere werden beim nächsten Start oder bei der
nächsten Installation gelöscht. Nach einem Update kann ein SDK deshalb eine
Weile doppelt so viel Platz belegen. `oar uninstall --purge` löscht den Ordner
mit dem Zustandsordner, aber ein Ordner, den `OAR_SDK_DIR` woanders hinlegt,
bleibt. Der Aufbau steht unter
[Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#sdks).

Jedes SDK wird mit `npm ci` aus einem Lockfile installiert, das mit OAR kommt,
in exakten Versionen und mit abgeschalteten Skripten von npm, in einen neuen
Ordner, der an seinen Platz verschoben wird, sobald er vollständig ist.
<kbd>Neu in 0.9.27</kbd> Das Paket liefert jede Festlegung als
`server/agent-sdks/<sdk>/pin.json` und `pin-lock.json` aus, nicht als
`package.json` und `package-lock.json`, die Abhängigkeitsscanner als eigene
Abhängigkeiten von OAR lesen; das Relay schreibt sie unter den Namen, die
`npm ci` braucht, in den neuen Ordner. Installierte SDKs werden nicht erneut
heruntergeladen. Ein Ordner gilt nur als installiert, wenn die zuletzt geschriebene Marker-Datei
seine Dateien mit ihren Größen auflistet und diese übereinstimmen; ein halb
fertiger oder beschädigter wird erneut installiert.

<a id="agent-sdks-koffi"></a>

### Das Windows-Hilfsmodul

Auf Windows liest die Prüfung des Relays, dass pro Datenordner nur ein Relay
läuft, die Startzeiten von Prozessen über koffi, das auf dieselbe Weise geladen
wird, bei jedem Start, solange es fehlt. Seine Zeile ist
**Settings → General → This computer → Windows helper (koffi)** (Einstellungen →
Allgemein → Dieser Computer → Windows-Hilfsmodul, koffi). Sein natives Binary kommt vorgefertigt in
`@koromix/koffi-win32-x64` oder `@koromix/koffi-win32-arm64`, sodass es kein
Installationsskript braucht. Bis koffi da ist, nutzt die Prüfung einen
einfacheren Test; siehe
[Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock).

<a id="agent-sdks-platforms"></a>

### Plattformen

Ein SDK gibt es nur, wo sein Hersteller einen Build veröffentlicht. Ohne einen
zeigt die Zeile des Providers *Not available on this platform* (Auf dieser
Plattform nicht verfügbar), und nichts wird erneut versucht. *Hat einen Build*
bedeutet, dass der Hersteller einen veröffentlicht und npm ihn für
diese Plattform wählt, das Herunterladen bei Bedarf dort aber noch nicht
ausprobiert wurde.

| Plattform | Claude Agent SDK | Cursor SDK |
|---|---|---|
| Windows x64 | mit einem Turn getestet | hat einen Build |
| Linux x64, glibc | getestet: installiert sich, und sein Claude-Code-Binary läuft | hat einen Build |
| Linux arm64, glibc | getestet: installiert sich und lädt, und ein Turn lief auf der Claude Code CLI des Hosts | getestet: installiert sich und lädt |
| macOS arm64 und x64 | hat einen Build | hat einen Build |
| Linux mit musl, etwa Alpine | hat einen Build | kein musl-Build: npm installiert den für glibc, ungetestet |
| Windows arm64 | hat einen Build | nicht verfügbar |
| Android unter Termux, 32-Bit-ARM, FreeBSD | nicht verfügbar | nicht verfügbar |

Auf Android führst du OAR in einem Debian in Termux aus, das als Linux arm64
zählt.

<a id="agent-sdks-checkout"></a>

### In einem Git-Checkout

<kbd>Neu in 0.9.42</kbd> Das Relay eines Checkouts lädt und nutzt die SDKs wie eine
globale Installation: `npm install` im Checkout installiert sie nicht. Sie
kommen nach `~/.oar/sdks`, auf Windows `%APPDATA%\oar\sdks`, wie bei einer
globalen Installation, nicht in das `server/` des Checkouts, sofern
`OAR_SDK_DIR` keinen anderen Ordner nennt. Der erste Chat eines Providers lädt
dessen SDK, oder führ vorher `node bin/oar.js sdk install claude` aus,
beziehungsweise `cursor`. Die Unit-Tests des Checkouts nutzen einen eigenen
Ordner, `.oar-test-sdks` in seiner Wurzel, den `npm run test:sdks` füllt.

Vor 0.9.42 bekam ein Checkout beide SDKs und koffi als devDependencies mit
`npm install` und führte sie aus seinem `node_modules` aus, außer wenn
`OAR_AGENT_SDK_SOURCE=store` gesetzt war oder sie fehlten, zum Beispiel nach
`npm install --omit=dev`.

<a id="platform"></a>

## Nach Plattform

| | macOS | Linux | Windows | WSL |
|---|---|---|---|---|
| Installer | `curl -fsSL oar.sh/install \| sh` | derselbe | `irm oar.sh/install.ps1 \| iex` | der Linux-Installer, in der Distribution |
| Holt Node.js | ja | ja | nein, vorher installieren | ja |
| Startet das Relay | im Hintergrund | als systemd-Benutzerdienst, wenn es eine Benutzersitzung gibt, sonst im Hintergrund | nein, `oar start` ausführen | als systemd-Dienst, wenn systemd an ist, sonst im Hintergrund |
| Start bei der Anmeldung | noch nicht | `oar service install` | `oar autostart signin` oder `boot` | nur mit systemd |
| Zustandsordner | `~/.oar` | `~/.oar` | `%APPDATA%\oar` | `~/.oar` in der Distribution |
| tmux für Session-Worker | optional | optional | nicht genutzt | optional |

Nach einem Neustart startet `oar start` ein Relay, das im Hintergrund läuft.

<a id="wsl"></a>

### WSL

Führe den Linux-Installer in der Distribution aus, nicht in Windows. Im
Standard-Netzwerkmodus von WSL kann ein Port in der Distribution frei sein,
während ein Windows-Programm auf ihm lauscht, und `localhost:<port>` in einem
Windows-Browser erreicht dann dieses Programm. Eine neue Config nimmt deshalb
den ersten Port, der auf beiden Seiten frei ist, und `oar setup` lehnt einen
Port ab, den Windows belegt. `oar status`, `oar start` und `oar doctor` warnen,
wenn Windows den Port des Relays belegt. Zur Abhilfe wählst du einen anderen
Port:

```bash
oar setup --port 3400
```

Eine LAN-Adresse in WSL ist WSL-intern. Für den Zugriff vom Handy nutze einen
Tunnel oder den Mirrored-Netzwerkmodus von WSL.

<a id="remove"></a>

## OAR entfernen

<kbd>Neu in 0.9.15</kbd> `oar uninstall` entfernt OAR vom Rechner und behält deine Daten:

```bash
oar uninstall
```

Es stoppt das Relay (und wartet auf laufende Turns), entfernt die
Autostart-Einträge, die OAR erzeugt hat (die systemd-Unit oder den
Windows-Anmeldeeintrag und den Start-Task, mit einer Administrator-Abfrage
für den Start-Task) und den Wrapper der Copilot-CLI-Erweiterung, den `oar copilot`
einer früheren Version geschrieben hat, und lässt npm das Paket entfernen, sobald der Befehl beendet
ist. Einträge, die du von Hand angelegt oder bearbeitet hast, bleiben und
werden genannt. Deine Config, Datenbank, Uploads und Logs bleiben im
Zustandsordner, und der Befehl gibt aus, wo; eine spätere Installation
übernimmt sie wieder. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#uninstall)
hat die Details und jede Meldung.

Um auch die Daten zu löschen:

```bash
oar uninstall --purge
```

Es löscht den Zustandsordner, nachdem du `delete` eingetippt hast, <kbd>Neu in 0.9.20</kbd>
die Datenbank-Backups in seinem Ordner `backups/` eingeschlossen, und fragt
gesondert, bevor es einen Datenordner außerhalb davon, einen in einem
Git-Checkout oder `rescued-package-data` löscht. Es lehnt ein
Laufwerks-Stammverzeichnis, deinen Home-Ordner, einen Systemordner und jeden
Ordner ohne OARs Config oder Datenbank ab. Damit löschst du deine
Konversationen.

`oar uninstall` macht nicht rückgängig, was der Installer für macOS und Linux
außerhalb des Pakets angelegt hat:

- das Skript `oar` in `~/.local/bin`, wenn der Installer es dort abgelegt hat
  (sein zweiter und dritter Fall);
- die zwei Zeilen, die er an die Startdatei deiner Shell angehängt hat, falls
  vorhanden (den Kommentar `# added by the OAR installer` und die Zeile
  `export PATH` darunter);
- `~/.oar/runtime`, OARs eigenes Node.js, falls vorhanden. Es liegt im
  Zustandsordner und bleibt deshalb ohne `--purge` erhalten.

Vor 0.9.15, oder wenn `oar` nicht mehr läuft, entfernst du die Teile von Hand:
Stopp das Relay mit `oar stop` und führe [`oar service remove`](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#commands)
aus, wo ein Dienst oder ein Windows-Autostart eingerichtet ist; entferne das
Paket mit `npm uninstall -g @oar-sh/oar` oder lösche nach den anderen beiden
Fällen des Installers `~/.oar/npm`; dann die Teile oben, und `~/.oar` oder
`%APPDATA%\oar` nur, wenn deine Daten weg sollen.

<a id="files"></a>

## Wo OAR seine Dateien ablegt

Eine globale Installation hält ihren Zustand in `~/.oar` (`%APPDATA%\oar` auf
Windows; `OAR_STATE_ROOT` verschiebt ihn):

- `config.json`
- `data/`, mit der Datenbank und den Uploads. <kbd>Neu in 0.9.20</kbd> Die Datenbank ist
  `oar.db`, oder `copilot.db` bei einer Installation von vor 0.9.20
- <kbd>Neu in 0.9.20</kbd> `backups/`, mit den [Datenbank-Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup),
  die das Relay vor den Migrationen einer neuen Version anlegt, und denen von
  `oar backup`
- `logs/`, mit `server.log` und `server-err.log`, wenn `oar` das Relay gestartet
  hat, und einem `worker-<session>.log` für jeden Node-Session-Worker
- <kbd>Neu in 0.9.24</kbd> `sdks/`, mit den [Agent-SDKs](#agent-sdks), die das Relay
  geladen hat (`OAR_SDK_DIR` verschiebt es)

Ein Update des Pakets mit npm rührt diese nie an. Der Installer für macOS und
Linux kann dort zwei Ordner anlegen, die kein Zustand sind: `npm/` (das Paket,
wenn der globale Ordner von npm nicht beschreibbar war) und `runtime/node/`
(OARs eigenes Node.js). `oar doctor` gibt die genutzten Pfade aus.

<a id="afterwards"></a>

## Was du danach hast

- Den Befehl `oar`. In einem Terminal [öffnet `oar` allein ein Menü](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#menu) mit dem
  Status des Relays und den anderen Befehlen. [`oar setup`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#setup) ändert die Einstellungen (Zugriff für
  andere Geräte, Port, Token), und [`oar url`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#url) gibt die Relay-URL erneut aus.
- Eine Config und ein Relay-Token, das einmal angezeigt wurde. Mit dem Standardzugriff ist das
  Relay nur auf diesem Rechner erreichbar, unter `http://localhost:3333/` oder
  dem nächsten freien Port.
- Auf macOS und Linux: ein laufendes Relay. Auf Windows und nach einer
  npm-Installation von Hand: ein Relay, das du mit `oar start` startest.

Prüfen, was installiert ist:

```bash
oar --version
oar doctor
```

[`oar doctor`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#doctor) gibt die Version, Node.js, die Installationsart, den Zustandsordner, den
Config-Pfad, den Port, ob ein Relay-Token gesetzt ist (<kbd>Neu in 0.9.27</kbd> `set (hashed)`), Pfad und Größe der Datenbank,
<kbd>Neu in 0.9.20</kbd> den Backup-Ordner und seine Backups, die Provider-CLIs, die
antworten, und <kbd>Neu in 0.9.24</kbd> den Ordner der Agent-SDKs mit dem Zustand jedes
SDKs aus. Es ändert nichts.

<a id="troubleshooting"></a>

## Fehlerbehebung

Für Probleme nach der Installation siehe [Fehlerbehebung](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#starting).

| Symptom | Was zu tun ist |
|---|---|
| `npm install -g @oar-sh/oar` schlägt mit `EACCES` fehl | Der globale Ordner von npm braucht root, wie bei einem Node.js der Distribution oder von NodeSource. Nimm kein `sudo`. Führe den Installer für macOS und Linux aus, der stattdessen nach `~/.oar/npm` installiert |
| Der Windows-Installer meldet, dein Node.js sei zu alt | OAR braucht 22.13 oder neuer. Installiere ein aktuelles Node.js von nodejs.org und führe den Installer erneut aus. (Der Installer für macOS und Linux lädt stattdessen sein eigenes Node.js und nennt den Grund in seinem Plan) |
| `Node.js not found` auf Windows | Installiere Node.js 22.13 oder neuer von nodejs.org, öffne ein neues Terminal und führe den Installer erneut aus |
| `oar: command not found` nach dem Installer | Öffne ein neues Terminal oder führe die Zeile `export PATH=...` aus, die der Installer ausgegeben hat. Auf Windows öffnest du ein neues Terminal und führst dann `oar.cmd setup` aus |
| `oar` wird in PowerShell blockiert | Tipp `oar.cmd`, oder führe einmal `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` aus |
| Die Installation von 0.9.22 oder älter scheitert mit node-gyp- oder prebuild-Fehlern | `better-sqlite3` hat kein vorgefertigtes Binary für deine Plattform. Installiere eine C/C++-Build-Toolchain und Python und versuch es erneut |
| Das Relay hält beim Start an mit `better-sqlite3 has no prebuilt SQLite binding for …` | <kbd>Neu in 0.9.23</kbd> Termux, 32-Bit-ARM oder FreeBSD: Führe `oar build-native` aus und starte das Relay dann erneut. Siehe [Termux, 32-Bit-ARM, FreeBSD](#build-native) |
| Das Relay hält beim Start an mit `The SQLite binding that better-sqlite3 ships for … does not load on this system` | <kbd>Neu in 0.9.23</kbd> Die glibc des Systems ist älter als 2.34. Aktualisiere das Betriebssystem oder bleib bei 0.9.22. Siehe [Linux braucht glibc 2.34](#glibc) |
| Ein `koffi`-Fehler nach der Installation von 0.9.23 mit npm 12 | Nur 0.9.23: npm 12 hat das Installationsskript von koffi übersprungen. Installiere es neu mit `npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi`, oder installiere das aktuelle Release, das kein Flag braucht |
| Ein Chat mit Claude, Claude API, DeepSeek oder Cursor wartet mit `Installing the … SDK`, oder seine SDK-Zeile zeigt *Install failed* (Installation fehlgeschlagen) | <kbd>Neu in 0.9.24</kbd> Das Relay lädt das Agent-SDK einmal pro Version. Siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#agent-sdks) in der Fehlerbehebung |
| Der Installer meldet `no terminal to ask on` | Gib `--yes` mit: `curl -fsSL oar.sh/install \| sh -s -- --yes` |
| Der Installer meldet `refusing to run as root` | Führe ihn erneut als dein eigener Benutzer aus, ohne `sudo` |
| Kein Node.js-Download für dein System (musl, andere CPU) | Installiere Node.js 22.13 oder neuer selbst und führe den Installer dann erneut aus |
| WSL: Der Windows-Browser zeigt eine andere Seite oder lehnt das Token ab | Windows belegt den Port. Führe `oar setup --port <port>` mit einem anderen aus |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/getting-started/install/">oar.sh/de/docs/getting-started/install/</a>. Änderungen hier werden überschrieben.</sub>
