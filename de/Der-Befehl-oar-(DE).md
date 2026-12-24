<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-oar-command) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`oar` ist die Befehlszeile des Relay-Rechners. Es schreibt die Config, startet
und stoppt das Relay, gibt die Adresse aus, die du im Browser öffnest,
installiert den Dienst für den Start bei der Anmeldung, [aktualisiert OAR](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29),
prüft die Installation und entfernt sie wieder. Es arbeitet mit der
Installation, aus der es gestartet wurde, auf dem Rechner, auf dem es läuft;
mit einem Relay auf einem anderen Rechner spricht es nicht.

Führ `oar` ohne etwas dahinter aus, um ein Menü zu bekommen, oder `oar help`
für den Hilfetext. Wie du OAR installierst, steht unter
[Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29), der erste Start unter
[Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29).

<a id="commands"></a>

## Die Befehle

| Befehl | Was er tut |
|---|---|
| [`oar`](#menu) | Ein Menü in einem Terminal; anderswo der Status und der Hilfetext |
| [`oar setup`](#setup) | Schreibt die Config: Zugriff (dieser Rechner oder LAN) und Port, und erzeugt das Relay-Token; unter Windows auch den Autostart-Modus |
| [`oar start`](#start) | Startet das Relay im Hintergrund; <kbd>Neu in 0.9.46</kbd> `--force` startet es neben einem älteren laufenden Relay |
| [`oar stop`](#stop) | Stoppt das Relay, sobald kein Turn läuft |
| [`oar restart`](#restart) | Startet ein laufendes Relay neu oder startet ein gestopptes |
| [`oar status`](#status) | Sagt, ob das Relay läuft, und <kbd>Neu in 0.9.46</kbd> seine Version neben der dieses `oar`; Exit-Code 0, 3 oder 4 |
| [`oar url`](#url) | Gibt die Relay-Adresse aus und einen QR-Code, wo ein Handy sie nutzen kann; `--sign-in` gibt einen einmaligen Anmeldelink aus |
| [`oar agent-token`](#agent-token) | <kbd>Neu in 0.9.27</kbd> Gibt ein Agent-Token für Skripte auf dem Relay-Host aus |
| [`oar update`](#update) | Installiert das neueste Release oder eines, das du nennst, und startet das Relay neu |
| [`oar build-native`](#build-native) | <kbd>Neu in 0.9.23</kbd> Baut das SQLite-Binding, wo kein vorgefertigtes mitkommt: Termux, 32-Bit-ARM, FreeBSD |
| [`oar sdk`](#sdk) | <kbd>Neu in 0.9.24</kbd> Zeigt die Agent-SDKs, die das Relay bei Bedarf herunterlädt, oder installiert eins ohne das Relay |
| [`oar service`](#service) | Installiert, entfernt oder meldet den Dienst für den Start bei der Anmeldung |
| [`oar autostart`](#autostart) | <kbd>Neu in 0.9.15</kbd> Stellt um, wie das Relay von selbst startet: bei der Anmeldung, beim Hochfahren oder gar nicht |
| [`oar uninstall`](#uninstall) | <kbd>Neu in 0.9.15</kbd> Entfernt die Autostart-Einträge und das Paket; die Daten bleiben, außer du gibst `--purge` an |
| [`oar doctor`](#doctor) | Gibt die Installation, die Config und die Provider-CLIs aus, die es findet |
| [`oar backup`](#backup) | <kbd>Neu in 0.9.20</kbd> Kopiert die Datenbank in den Backup-Ordner, auch während das Relay läuft |
| [`oar help`](#help) | Gibt den Hilfetext aus |
| [`oar version`](#help) | Gibt die Version aus |

Die meisten Meldungen beginnen mit `[oar]`. Fehler gehen auf die
Standardfehlerausgabe, normale Ausgaben auf die Standardausgabe.

<a id="version-check"></a>

## Versionsprüfung <kbd>Neu in 0.9.46</kbd>

Vor jedem Befehl vergleicht sich `oar` mit dem Relay: mit Version und Schema
des laufenden Relays oder, wenn keines antwortet, mit der Schemaversion, die
in der Datenbank steht, gelesen, ohne sie zu ändern.

- Ein `oar`, das **älter** ist als das Schema des Relays oder der Datenbank,
  verweigert `start`, `restart`, `update`, `backup`, `setup`, `service`,
  `autostart`, `uninstall`, `build-native` und `sdk`. Es endet mit Code 78
  und `CLI_VERSION_MISMATCH` und nennt beide Versionen und den Pfad dieses
  `oar`. Es gibt keine Übersteuerung: Nimm das `oar`, das mit dem Relay kam,
  oder installiere dieses noch einmal mit dem npm seines eigenen Node.js
  (`npm install -g
  @oar-sh/oar`; in einem Checkout `git pull`). Siehe
  [Ein anderes oar auf diesem Rechner](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#another-oar).
- Ein `oar`, das **neuer** ist als das laufende Relay, verweigert nur
  `start`, das ein zweites Relay daneben starten würde (`--force` startet
  trotzdem). `restart` und `update` laufen: Über sie kommt das Relay zur
  neuen Version. Bei einem gestoppten Relay mit älterer Datenbank läuft
  `start` wie gewohnt, und das Relay migriert die Datenbank.
- Ein Relay eines älteren OAR, das seinen Lock hält, aber nicht antwortet,
  und dessen Prozess lebt, zählt als älteres laufendes Relay: `start` (auch
  mit `--force`), `restart` und `update` verweigern mit Code 78 und
  `CLI_VERSION_MISMATCH`, nennen seinen Prozess und seine Lock-Datei und
  lassen den Lock in Ruhe. Stopp dieses Relay mit dem `oar`, das es gestartet
  hat; ist der Prozess kein Relay, entferne die Lock-Datei.
- Jede andere Abweichung und jeder andere Befehl (`status`, `stop`, `url`,
  `agent-token`, `doctor`, `help`, `--version`, das Menü) zeigt eine
  Warnzeile und läuft weiter. Das Menü prüft jeden Eintrag, wenn du ihn
  wählst.

Ein `oar` von 0.9.45 oder älter prüft nicht.

<a id="parsing"></a>

## Wie die Befehlszeile gelesen wird

- Der Befehl ist das erste Wort, das keine Option ist. Optionen dürfen davor
  stehen: `oar --port 3400 setup` ist `oar setup --port 3400`.
- `--port`, `--migrate-from`, `--to`, `--autostart` und <kbd>Neu in 0.9.20</kbd> `--reason` nehmen einen Wert, als
  nächstes Wort oder als `--port=3400`. Ohne Wert gibt `oar` `--port needs a value.` aus und
  endet mit 2. Für `oar update --to` nutze die Form mit Leerzeichen; siehe den
  Hinweis bei diesem Befehl.
- `--help` oder `-h` vor einem `--` gibt den Hilfetext aus und endet mit 0,
  egal was sonst in der Zeile steht.
- `--setup`, `--start`, `--stop` und `--status` nennen einen Befehl, wenn kein
  anderer angegeben ist: `oar --setup --start` ist `oar setup --start`.
- `--version` oder `-v` ohne Befehl geben die Version aus. <kbd>Neu in 0.9.28</kbd>
  `--migrate-from` ohne Befehl gibt `--migrate-from needs a command.` aus (es
  gehört zu `oar setup`). Ein `--`-Teil, `--install-extension` oder
  `--no-install-extension` ohne Befehl bekommen die Zeile des entfernten
  [`oar copilot`](#copilot).
- Jeder Befehl akzeptiert nur seine eigenen Optionen und gibt nach einer dieser
  Meldungen (auf die Standardfehlerausgabe) den Hilfetext aus, Exit-Code 2:

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

Kein Befehl nimmt einen `--`-Teil.

<a id="menu"></a>

## Das Menü: `oar`

In einem Terminal zeigt `oar` die Version, ob das Relay läuft, die URL (ohne
das Token), den Port, den Zugriff, den Zustand des Dienstes und jede Warnung,
dann diese Einträge:

| Taste | Eintrag | Führt aus |
|---|---|---|
| `1` | Start (Starten) | `oar start` |
| `2` | Stop (Stoppen) | `oar stop` |
| `3` | Restart (Neu starten) | `oar restart` |
| `4` | Show URL and QR code (URL und QR-Code zeigen) | `oar url` |
| `5` | Settings (Einstellungen) | `oar setup`, mit seinen Fragen |
| `6` | Install or remove the service (Dienst installieren oder entfernen) | `oar service install`, wenn keiner installiert ist; `oar service remove` nach `Remove the service? [y/N]`, wenn einer installiert ist; `oar service status`, wo kein Dienst verfügbar ist |
| `7` | Update (Aktualisieren) | `oar update`. Nach einem erfolgreichen Update schließt sich das Menü, weil seine eigenen Dateien ersetzt wurden |
| `8` | Doctor | `oar doctor` |
| `q` | Quit (Beenden) | |

Bewege dich mit den Pfeiltasten (oder `j` und `k`) und drück Enter, oder drück
eine Ziffer oder `q`; <kbd>Neu in 0.9.28</kbd> eine Ziffer hinter dem letzten Eintrag tut
nichts. Nachdem ein Eintrag gelaufen ist, führt jede Taste
zurück ins Menü. Strg+C in einer Frage führt zurück ins Menü; im Menü beendet
es `oar` mit Exit-Code 130. Die Umgebungsvariable `NO_COLOR` schaltet Farben
ab. Ein Terminal, das keine einzelnen Tasten lesen kann, bekommt dieselbe
Liste mit einer Eingabeaufforderung `Choose (1-8, q):`. Vor 0.9.28 hatte das
Menü einen neunten Eintrag, **Copilot session** (Copilot-Session, `oar copilot`).

Ist die Standardeingabe oder -ausgabe kein Terminal, gibt `oar` aus, was
[`oar status`](#status) ausgibt, eine Leerzeile und den Hilfetext, und endet
mit 0, egal wie der Status ist.

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

Schreibt `config.json` in den Zustandsordner von OAR ([Wo `oar` seine Dateien ablegt](#files);
die Keys stehen unter [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29)). Führ es nach
der Installation aus und immer dann, wenn du einen anderen Port, Zugriff oder
ein anderes Token willst. Einstellungen, die der Befehl nicht anfasst, bleiben
in einer bestehenden Config, wie sie sind.

In einem Terminal und wenn du keine der Optionen `--port`, `--lan`, `--local`,
`--new-token`, `--autostart` oder `--defaults` angibst, stellt es drei Fragen
und zeigt den aktuellen Wert in eckigen Klammern; Enter behält ihn.
<kbd>Neu in 0.9.15</kbd> Unter Windows fragt eine vierte, wie das Relay startet, mit dem
geltenden Modus als Vorgabe; sie entfällt, wenn der Start-Task nicht gelesen
werden kann. [Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29)
geht sie durch.

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| Option | Wert | Standard | Wirkung |
|---|---|---|---|
| `--port` | Ziffern, 1 bis 65535 | der Port der Config; bei einer neuen Config der erste freie Port ab 3333 aufwärts (von 20 probierten, sonst 3333) | Setzt den Port, ohne zu fragen. Ein Port, den etwas anderes belegt, wird abgelehnt |
| `--lan` | keiner | der Zugriff der Config | Zugriff für andere Geräte in deinem Netzwerk (`localhostOnly: false`). Nicht zusammen mit `--local` |
| `--local` | keiner | der Zugriff der Config; bei einer neuen Config *this machine only* (nur dieser Rechner) | Zugriff nur für diesen Rechner |
| `--new-token` | keiner | Token behalten; eine neue Installation bekommt ein zufälliges | Erzeugt ein neues Relay-Token. <kbd>Neu in 0.9.27</kbd> Es braucht ein Terminal für Eingabe und Ausgabe und fragt `Type NEW to make a new relay token (the current one stops working):`; alles außer `NEW` ändert nichts (Exit 1). Das alte Token funktioniert nicht mehr; angemeldete Browser bleiben angemeldet, und Agents arbeiten weiter |
| `--autostart` | `signin`, `boot` oder `off` | der geltende Modus | <kbd>Neu in 0.9.15</kbd> Stellt den Autostart um, ohne zu fragen, wie es [`oar autostart`](#autostart) tut: unter Windows den Anmelde-Eintrag oder den Start-Task (eine Administrator-Abfrage), unter Linux den Dienst. Nur globale Installationen: Ein Git-Checkout wird abgelehnt, und nichts wird geschrieben |
| `--defaults` | keiner | aus | Fragt nichts, auch nicht in einem Terminal, und startet ein laufendes Relay ohne Nachfrage neu |
| `--start` | keiner | aus | Nur globale Installationen (der Installer nutzt es). Wo es eine systemd-Benutzersitzung gibt, schreibt es auch die Unit des Dienstes; dann startet es das Relay, über den Dienst, wenn es einen gibt. Wird in einem Git-Checkout ignoriert |
| `--migrate-from` | ein Ordner | keiner | Kopiert den Zustand eines Git-Checkouts aus der Zeit vor der Umbenennung des Projekts (`<folder>/server`) in den Zustandsordner von OAR. Die Quelle wird nie verändert. Ein Relay, das noch daraus läuft, blockiert das Kopieren. Nur globale Installationen. Es läuft jedes Mal, wenn du einen Ordner nennst: Ein schon übernommener Ordner, dessen Datenbank noch da ist, sagt nur `<state folder> is already migrated from <folder>; nothing to do.`; ein Ordner ohne etwas zu übernehmen ist ein Fehler (`Nothing to migrate from <folder>: <reason>.`); ein Zustandsordner, dessen Datenbank schon Konversationen hat, lehnt es ab, und nichts wird überschrieben. Siehe [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#migrate) |

Ein Port ist frei, wenn nichts auf ihm antwortet und er auf diesem Rechner
gebunden werden kann. Der Port des eigenen laufenden Relays dieser
Installation zählt als frei. In WSL wird auch ein Port abgelehnt, den Windows
belegt. Bei einer neuen Config, deren Port 3333 belegt ist, sagt das Setup
`Port 3333 is in use — using <port>.` Eine globale Installation übernimmt
außerdem einmal den Zustand aus dem früheren verwalteten Config-Ordner, ohne
die Option.

Was es tut:

1. Migriert alten Zustand (globale Installationen): den früheren verwalteten
   Config-Ordner einmal von selbst oder den Ordner, den `--migrate-from` nennt.
   `[oar] Migrated
   <folder or "earlier relay state"> into <state folder> (<n> items, sources
   untouched; receipt in backups/MIGRATION.md).`
2. Schreibt `config.json` (Rechte 600 außerhalb von Windows) und gibt `[oar] Wrote
   <path>` aus. Eine neue Config enthält `port`, `localhostOnly`,
   `pollIntervalMs` (3000), `processingTimeoutMs` (600000) und
   `conversationSessionMode` (`isolated`). <kbd>Neu in 0.9.27</kbd> Sie enthält kein
   Token: Setup legt den Hash des Relay-Tokens in `relay-secrets.json` im
   Datenordner ab und nimmt ein `authToken` einer früheren Version aus der
   Config.
3. <kbd>Neu in 0.9.15</kbd> Stellt den Autostart um, wie `--autostart` oder die Frage es
   sagt (globale Installationen). Es führt [`oar autostart`](#autostart) mit
   diesem Modus aus und gibt dessen Zeilen aus.
4. Läuft das Relay und haben sich Token, Port oder Zugriff geändert, startet es
   das Relay neu und wartet, bis es mit den neuen Einstellungen antwortet. In
   einem Terminal fragt es `The relay is running. Restart it now to apply the change? [Y/n]`;
   bei Nein gibt es `The running relay keeps its earlier settings until it restarts:
   oar restart` aus. Ohne Terminal startet es ohne Nachfrage neu.
5. Gibt die Relay-URL aus und einen QR-Code, wenn ein Handy die
   Adresse erreichen kann (LAN-Zugriff mit einer Netzwerkadresse, die nicht
   WSL-intern ist).
   <kbd>Neu in 0.9.27</kbd> Ein Token, das es gerade erzeugt hat, steht einmal in dieser
   Adresse und folgt in einer eigenen Zeile: `Relay token (shown once, keep it in your password
   manager): <token>`. Ohne Terminal an seiner Ausgabe gibt setup kein Token
   aus: `A new relay token was made and stored as a hash; it is not printed
   without a terminal. To get one you can see, run in a terminal on this
   host: oar setup --new-token`.
   Ist der Autostart-Schritt nicht durchgegangen, sagt es dann
   `The config is
   written; the autostart step did not go through (see above).` und endet mit 1.
6. Läuft das Relay nicht, sagt es, wie du es startest: `oar start` (mit einem
   Hinweis auf `oar service install`, wenn kein Dienst existiert); in einem
   Git-Checkout `npm start`.

| Exit-Code | Wann |
|---|---|
| 0 | Die Config ist geschrieben, und der verlangte Neustart oder Start hat funktioniert |
| 1 | Der Port ist belegt; das Relay ist nicht neu gestartet oder nicht hochgekommen; die Migration wird abgelehnt oder schlägt fehl (ein Relay läuft aus der Quelle oder auf dem Zustandsordner, eine Datenbank mit Konversationen ist schon da, aus dem genannten Ordner gibt es nichts zu migrieren); der Autostart-Schritt ist nicht durchgegangen; `--autostart` in einem Git-Checkout |
| 2 | `--port` ist keine Zahl von 1 bis 65535 (`--port expects a number from 1 to 65535.`), `--autostart` ist nicht `signin`, `boot` oder `off` (`--autostart expects signin, boot or off.`), oder `--lan` und `--local` sind beide angegeben |
| 130 | Strg+C in einer Frage |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

Startet das Relay im Hintergrund und gibt die Relay-URL aus (<kbd>Neu in 0.9.27</kbd>
ohne Token und ohne QR-Code). <kbd>Neu in 0.9.46</kbd> Neben einem älteren Relay, das
läuft, verweigert es mit Code 78: Starte stattdessen jenes Relay mit diesem
`oar` neu, oder häng `--force` an, um trotzdem zu starten (siehe
[Versionsprüfung](#version-check)).
Es braucht eine Config: Ohne eine gibt es
`No config yet — run: oar setup` aus. Ein Git-Checkout ohne eigenen Dienst wird
abgelehnt (`This is a git checkout — start the relay with: npm start,
or run it as a service: node bin/oar.js service install`). Beides endet mit 1.
<kbd>Neu in 0.9.20</kbd> In einem Checkout, dessen Dienst installiert ist, startet
`node bin/oar.js start` diesen Dienst, siehe [`oar service`](#service-linux).

- Ein Relay, das schon antwortet, bleibt unberührt: `The relay is already running.
  It keeps the version and settings it started with until you restart it: oar
  restart`.
- Läuft das Relay mit Einstellungen von vor einem `oar setup`, sagt
  `oar start` das und verweist auf `oar restart`.
- Ist ein systemd-Benutzerdienst installiert (Linux), wird der Dienst aktiviert
  und gestartet. Sonst startet das Relay als Hintergrundprozess, der das
  Terminal überlebt und `server.log` und `server-err.log` in den Log-Ordner
  schreibt. Führ nach einem Neustart des Rechners `oar start` erneut aus oder
  richte den [Start bei der Anmeldung](#service) ein.
- Es wartet bis zu 20 Sekunden, bis das Relay antwortet, und hört früher auf
  zu warten, wenn der Prozess, den es gestartet hat, endet. Dann: `The relay did not come up — see
  <log folder>/server-err.log` (über den Dienst: `see journalctl --user -u
  oar`). <kbd>Neu in 0.9.14</kbd> Hält ein lebendes Relay
  den Lock, nennt eine zweite Zeile den Lock und sagt, was zu tun ist: `The lock
  <path> is held by relay process <pid> (started <time>): oar stop, or end
  process <pid>.` Nennt der Lock einen Prozess, von dem sich nicht sagen
  lässt, ob er ein Relay ist: `The lock <path> names process <pid>, which cannot be told to be a
  relay: if no relay is running, end process <pid> or delete the lock.`
- <kbd>Neu in 0.9.14</kbd> Ein Relay, das noch die Datenbank übernimmt, auf der es bisher
  lief (der erste Start nach dem Update auf 0.9.14), gilt nicht als
  fehlgeschlagen: `oar start` sagt `The relay (process <pid>) is bringing over the
  database it ran on until now (…) and is still running; it answers once that
  is done.` und nennt sein Log. <kbd>Neu in 0.9.20</kbd> Dasselbe gilt, solange das Relay
  seine Datenbank vor den Migrationen einer neuen Version sichert (`is backing up its
  database … before this version's migrations`) oder auf ein
  [`oar backup`](#backup) wartet, das gerade eine Kopie schreibt.
- Auf einen Lock, dessen Relay noch startet, wird bis zu 5 Sekunden gewartet.
  Der Lock einer früheren Version, deren Relay nicht antwortet, wird entfernt
  (`Removing a
  leftover relay lock`); <kbd>Neu in 0.9.14</kbd> einen Lock, den diese Version
  geschrieben hat, überlässt es dem Relay, das einen veralteten selbst erkennt
  (siehe
  [Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock)).
- Ein Port, den ein anderes Programm belegt, oder ein Relay mit einem anderen
  Token: `Port
  <port> is in use by another program, or by a relay with another token.` und
  ein Hinweis, mit `oar setup --port <port>` einen anderen Port zu wählen.
- In WSL warnt es, wenn Windows den Port belegt ([WSL](#wsl)).

Exit-Code 0: Das Relay läuft oder übernimmt noch seine Datenbank. Exit-Code 1:
keine Config, ein Git-Checkout, der Port ist belegt oder das Relay ist nicht
hochgekommen.

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

Braucht eine Config (Exit 1 ohne eine).

- Das Relay wird über seine eigene Schnittstelle gebeten zu stoppen und
  stoppt, sobald kein Turn läuft. Laufen Turns, wird `Waiting for the relay's running turns to
  finish …` ausgegeben. `oar stop` wartet bis zu 30 Sekunden und gibt dann
  `The
  relay is stopped.` oder `The relay is still busy; it stops by itself when its
  running turns finish (at once: oar stop --now).` aus. Beides endet mit 0.
- <kbd>Neu in 0.9.20</kbd> Das gilt auch unter dem systemd-Dienst. Die Unit bleibt
  aktiviert, und die Zeile ergänzt `The service stays enabled: it starts again at
  the next boot, or with: oar start`. Vor 0.9.20 wurde der Dienst sofort
  gestoppt.
- `--now` wartet nicht. Unter dem Dienst führt es `systemctl --user stop oar` aus,
  was laufende Turns beendet, und sagt `The relay service is stopped. It starts
  again at the next boot (without lingering: at the next login); to take it
  out: oar service remove`. Ohne den Dienst bittet es das Relay, sofort zu
  stoppen. Unter dem Dienst wird ein Relay, das nicht antwortet, auf dieselbe
  Weise über `systemctl` gestoppt.
- <kbd>Neu in 0.9.27</kbd> `--now` fragt in einem Terminal zuerst, `Stop the relay now?
  Running turns are cut off. [y/N]`. Ohne Terminal braucht es `--yes` und sagt
  sonst `No terminal to ask on. To go ahead without the question,
  run: oar stop --now --yes` (Exit 1). Das bewahrt vor einem Versehen; es ist
  kein Schutz.
- <kbd>Neu in 0.9.27</kbd> Ohne den Dienst fragt `oar` das Relay mit seinem eigenen
  [Agent-Token](#agent-token), direkt über Loopback. Ein Relay einer früheren
  Version oder ein Aufruf, der über einen Proxy geht, antwortet `The relay refused: stopping
  it is for you to do in the web UI (︙ → Restart web relay), since the oar
  command holds an agent token, not the relay token.`
- Kein Relay läuft: `The relay is not running.`, Exit 0.
- Port von etwas anderem belegt: `Port <port> is in use by another program, or
  by a relay with another token.`, Exit 1. Nennt die Lock-Datei einen lebenden
  Prozess dieser Installation, gibt eine zweite Zeile seine Prozess-ID an und
  sagt dir, ihn aus seiner Weboberfläche neu zu starten, mit [**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart) (︙ → Web-Relay neu starten), oder diesen Prozess zu beenden.
- `The relay did not accept the stop request.` oder ein fehlgeschlagenes
  `systemctl`: Exit 1.

Unter Windows und dort, wo der Dienst installiert ist, aber nicht läuft, wird
das Relay über seine eigene Schnittstelle gestoppt; `--now` bittet es dort, nicht
zu warten. Was ein Stopp mit
laufenden Turns macht, steht unter
[Das Relay neu starten](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart).

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

Startet ein laufendes Relay neu, damit es eine neue Version lädt und die Config
erneut liest, und gibt dann die Relay-URL aus. Ein gestopptes Relay wird
stattdessen gestartet, wie bei [`oar start`](#start). Braucht eine Config.

- <kbd>Neu in 0.9.20</kbd> Läuft der systemd-Dienst, wird das Relay ebenfalls gefragt
  und wartet auf seine laufenden Turns. Dann übergibt es den Neustart an
  systemd, das den ganzen Dienst frisch mit dem Code auf der Platte startet.
  Vor 0.9.20 startete systemd es sofort neu, und laufende Turns endeten.
- `--now` wartet nicht. Unter dem Dienst führt es `systemctl --user restart
  oar` aus, nachdem es den Restart-Backoff der Unit zurückgesetzt hat, und
  laufende Turns enden ([Das Relay neu starten](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart)).
  Ohne den Dienst startet das Relay sofort neu, wie bei **Restart now** (Jetzt
  neu starten). Unter dem Dienst wird ein Relay, das nicht antwortet oder
  ablehnt, auf dieselbe Weise über `systemctl` neu gestartet. <kbd>Neu in 0.9.27</kbd>
  Wie `oar stop --now` fragt es in einem Terminal
  `Restart the relay now? Running turns are cut off. [y/N]` und braucht ohne
  Terminal `--yes`.
- Das Relay wird gebeten neu zu starten und wartet auf seine
  laufenden Turns. Der Befehl wartet bis zu 60 Sekunden, bis das Relay auf dem
  Port der Config mit dem Token der Config antwortet, und gibt dann
  `The relay restarted.` aus. Laufen noch Turns: `The relay is still busy; it restarts by itself when its running
  turns finish.`, Exit 0. <kbd>Neu in 0.9.13</kbd> Der Neustart wird eingereiht wie bei
  **🌄 Restart web relay**: Die Browser zeigen sein Banner, und nach **Ask
  after a queued relay restart has waited** (Nachfragen, nachdem ein
  eingereihter Relay-Neustart gewartet hat) fragt es dort, ob jetzt neu
  gestartet, weiter gewartet oder abgebrochen werden soll ([Der Neustart wartet](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#queued)).
- Exit 1 mit `The relay came back on its earlier port and token: it was
  started with fixed ones (on its command line). Stop it, then run: oar
  start`: Ein Relay, das mit Port und Token auf seiner Befehlszeile gestartet
  wurde, zum Beispiel von [`oar copilot`](#copilot) einer früheren Version,
  behält sie.
- Exit 1 mit `The relay did not accept the restart request. Restart it from
  the web UI (︙ → Restart web relay).` ([Restart web relay](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart)), `systemctl --user restart oar failed`
  oder `The relay did not come back — see <log folder>/server-err.log` (über
  den Dienst: `see journalctl --user -u oar`).
- Ein Port, den etwas anderes belegt: die Meldung von [`oar stop`](#stop), Exit 1.

<a id="status"></a>

## `oar status`

```bash
oar status
```

Gibt den Zustand des Relays aus und endet mit einem Code, den ein Skript
prüfen kann. <kbd>Neu in 0.9.46</kbd> Er liest nur: Er startet nichts und schreibt oder
entfernt keine Datei, auch nicht den Lock des Relays.

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| Zeile | Bedeutung |
|---|---|
| `Not set up yet — run: oar setup` | Keine Config; nur die Versionszeile steht davor |
| `OAR <version>, schema <n>` | <kbd>Neu in 0.9.46</kbd> Die Version dieses `oar` und das Schema, das es kennt |
| `Relay: <version>, schema <n>` | <kbd>Neu in 0.9.46</kbd> Die des laufenden Relays. Solange keines antwortet: `Database: schema <n> (<path>)`, gelesen, ohne sie zu ändern; Schema 0 ist eine Datenbank, auf der noch kein 0.9.46 oder neuer gestartet ist. `Relay: an older OAR, version unknown (process <pid> holds its lock)` für ein älteres Relay, das seinen Lock hält und nicht antwortet |
| `The relay is running on port <port> (<access>): <url>` | Das Relay antwortet auf das Token von `oar`. *Access* ist *LAN access* (LAN-Zugriff) oder *this machine only*. Die URL hat kein Token |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>Neu in 0.9.46</kbd> Ein lebender Prozess hält den Lock des Relays, aber das Relay antwortet nicht: Es startet, erholt sich oder scheitert beim Start. Die Zeile nennt seine `relay-console.log` |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>Neu in 0.9.46</kbd> Das Relay läuft, aber seine Platte nimmt keine Schreibvorgänge an; siehe [Relay pausiert](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold) |
| `This oar (…) is older than …` / `is newer than …` | <kbd>Neu in 0.9.46</kbd> Die Versionen passen nicht zusammen; siehe [Versionsprüfung](#version-check) |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Nichts antwortet auf dem Port |
| `Port <port> is in use by another program, or by a relay with another token.` | Etwas antwortet, aber es ist nicht dieses Relay mit diesem Token |
| `Owner token: <state>` | <kbd>Neu in 0.9.27</kbd> Ob ein Relay-Token gesetzt ist: `set (hashed)`. Nie das Token |
| `Service: <state>` | *installed, running* (installiert, läuft), *installed* (installiert) oder *not installed* (nicht installiert); <kbd>Neu in 0.9.20</kbd> *not installed (oar.service belongs to another OAR install)* (nicht installiert, oar.service gehört zu einer anderen OAR-Installation), wenn die Unit einer anderen Installation gehört. Entfällt, wo es nichts zu melden gibt: unter macOS, unter einem Linux ohne systemd-Benutzersitzung, bei einem Git-Checkout außerhalb von Linux |
| `Tunnel: <state>` | Nur wenn der eingebaute Cloudflare-Tunnel in der Config an ist. Für ein laufendes Relay: `running`, `not connected`, `not connected (<reason>)` oder `off: <reason>`. Sonst `managed (cloudflared: <path>)` oder `managed, cannot start: <reason>` |
| eine Warnung | `The relay runs with its earlier settings; restart it to apply the new ones.` nach einem `oar setup`, das Port oder Token geändert hat; in WSL, dass Windows den Port belegt |

Exit-Code 0: Das Relay läuft (<kbd>Neu in 0.9.46</kbd> auch pausiert). Exit-Code 3: Es
ist gestoppt, der Port ist von etwas anderem belegt oder es gibt keine Config.
<kbd>Neu in 0.9.46</kbd> Exit-Code 4: Ein lebender Relay-Prozess hält den Lock, antwortet
aber nicht.

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

Gibt die Adresse aus, die du im Browser öffnest, so wie `oar setup` endet.
<kbd>Neu in 0.9.27</kbd> Es gibt kein Token aus: Das Relay behält nur dessen Hash, also
enthält keine Datei eines, das sich ausgeben ließe. Braucht eine Config
(Exit 1 ohne eine). Sonst Exit 0.

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- Mit LAN-Zugriff ist die Adresse die erste nicht interne IPv4-Adresse des
  Rechners, und ein QR-Code dafür folgt auf die erste Zeile.
- Mit LAN-Zugriff, aber ohne Netzwerkadresse: `LAN access is on, but this machine
  has no network address.` Im Standard-Netzwerkmodus (NAT) von WSL ist die
  Adresse WSL-intern; die Ausgabe sagt das und nennt einen Tunnel oder den
  Mirrored-Netzwerkmodus als Auswege. In diesen Fällen kein QR-Code.
- Meldet das laufende Relay eine Tunnel-Adresse, folgt eine Zeile
  `Tunnel URL:`, mit einem QR-Code dafür.
- Eine letzte Zeile sagt `The relay is not running. Start it with: oar start`
  oder, nach einer geänderten Einstellung, dass das Relay bis zu
  `oar restart` mit seinen früheren Einstellungen läuft.

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>Neu in 0.9.27</kbd>

Gibt einen Anmeldelink und seinen QR-Code aus, die einen Browser anmelden,
einmal, innerhalb von 10 Minuten, ohne das Relay-Token:

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- Der Link gilt für die Adresse, die ein Handy erreicht: den Tunnel, sonst die
  LAN-Adresse. Mit Zugriff nur für diesen Rechner sagt er `That address is this
  machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.`
- Es funktioniert nur in einem Terminal: Ohne eines an Eingabe und Ausgabe
  sagt es `oar url --sign-in prints a sign-in link only in a terminal (stdin and
  stdout); --yes does not change that. In the web UI: Settings → Security →
  Sign in another device.` Es weigert sich auch, wenn `OAR_AGENT_TOKEN`
  gesetzt ist (die Shell eines Agents), und wenn das Relay nicht läuft.
- Ein neuer Link ersetzt den vorigen, der dann nicht mehr funktioniert; der
  Befehl sagt das.
- Das Relay erzeugt höchstens 3 solche Links in 10 Minuten. Jeder andere
  angemeldete Browser erfährt von der neuen Anmeldung ([Hinweise auf neue
  Anmeldungen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#new-signins)), und die Liste der Browser sagt
  dafür *from the terminal (oar url --sign-in)*.
- Nichts davon ist eine Grenze gegen einen Agent auf demselben Rechner; siehe
  [Grenzen dieses Schutzes](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#not-closed).

<a id="agent-token"></a>

## `oar agent-token` <kbd>Neu in 0.9.27</kbd>

```bash
oar agent-token
```

Gibt ein Agent-Token (`oara1_…`) für Skripte auf dem Relay-Host aus. Schick es
als `Authorization: Bearer <token>`: Es öffnet die Routen, die Agents nutzen
dürfen, etwa `relay_tool` oder einen Neustart einreihen, nie deine (siehe
[Was Agents dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens)). <kbd>Neu in 0.9.47</kbd> Eine
Session promptet es über `relay_tool` `send`; ein direktes
`POST /api/message` nur, solange **Settings → Security → Direct prompts from
host scripts** (Einstellungen → Sicherheit → Direkte Prompts aus
Host-Skripten) an ist (siehe
[Prompts von Agents und Skripten](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#prompts)). Es ist nicht das
Relay-Token, das keine Datei enthält. In einer Session ist `OAR_AGENT_TOKEN`
schon gesetzt. Vor dem ersten Start des Relays sagt es `No agent token yet: the relay
makes its agent key at its first start (oar start).` und endet mit 1.

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

Installiert ein neueres Release von OAR aus npm und bittet ein laufendes Relay,
neu zu starten. Es ist das Gegenstück im Terminal zum Button **Update**
(Aktualisieren) in **Settings → General** (Einstellungen → Allgemein) ([OAR aktualisieren](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#web)). Ein
Git-Checkout gibt `This install runs from a git checkout — update with git
pull, then restart the relay.` aus und endet mit 1.

| Option | Wert | Standard | Wirkung |
|---|---|---|---|
| `--beta` | keiner | aus | Nimmt die Version des Beta-Kanals aus dem Update-Manifest ([Kanäle](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#channels)). Ohne die Option folgt eine Beta-Version dem Beta-Kanal und jede andere dem stabilen Kanal. Ein Kanal ohne Version fällt auf den stabilen zurück |
| `--to` | `X.Y.Z`, optional mit Vorabversion (`X.Y.Z-beta.N`) | die neueste des Kanals | Installiert genau diese Version direkt aus npm, ohne das Manifest. Ältere Versionen gehen auch; es vergleicht nicht mit der laufenden |

> [!WARNING]
> **Schreib --to mit Leerzeichen**
>
> `--to 0.9.2` funktioniert. `--to=0.9.2` besteht die Prüfung der Befehlszeile,
> wird aber ignoriert: `oar update` installiert dann das neueste Release des
> Kanals.

Was es tut:

1. Ohne `--to` holt es `https://oar.sh/latest.json` (5 Sekunden), bei jedem
   Lauf, egal ob die [automatische Prüfung](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#check) in der Weboberfläche an ist.
2. Ist die Version des Kanals nicht neuer als die laufende: `Already up to
   date (<version>).`, Exit 0.
3. Gibt `Updating @oar-sh/oar <old> -> <new> ...` aus und führt `npm install -g
   @oar-sh/oar@<version>` aus. Außerhalb von Windows
   nutzt es das npm neben dem Node.js, das `oar` ausführt, und installiert in
   das Präfix, in dem das Paket liegt; unter Windows `npm.cmd`. npm
   gibt seine eigene Ausgabe aus; dann `Installed @oar-sh/oar@<version>.`
   <kbd>Neu in 0.9.24</kbd> Es gibt kein `--allow-scripts` mit, weil kein Paket von
   0.9.24 ein Installationsskript hat; 0.9.23 gibt `--allow-scripts=koffi`
   mit. <kbd>Neu in 0.9.33</kbd> Es gibt `--ignore-scripts` mit. Siehe
   [npm 12 und Installationsskripte](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#allow-scripts)
   und, für `--to 0.9.23`, [Zurück zu 0.9.23](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-23).
4. <kbd>Neu in 0.9.23</kbd> Auf Termux, 32-Bit-ARM und FreeBSD baut es das
   SQLite-Binding, wie [`oar build-native`](#build-native) es tut. <kbd>Neu in 0.9.33</kbd>
   Vor Schritt 3 prüft es, ob node-gyp, Python 3, make (`gmake` unter FreeBSD)
   und ein C++-Compiler da sind; fehlt eines: `Not updated to <version>: its SQLite
   binding could not be built here (…).`, was zu installieren ist, Exit 1,
   nichts installiert. Scheitert der Build, behält es das laufende Binding, wenn
   better-sqlite3 dieselbe Version hat, oder installiert die laufende Version
   erneut: `Not updated: <version> cannot run here without that build, so
   <running> is installed again, whole. The relay keeps running it.`, Exit 1.
   Nur wenn auch das scheitert: `The relay keeps running the version it has
   loaded. Run oar build-native, then restart it.`, Exit 1. Nach einem Fehler
   wird kein Neustart angefordert.
5. <kbd>Neu in 0.9.28</kbd> Entfernt den Extension-Wrapper der Copilot CLI, den `oar copilot`
   einer früheren Version in `~/.copilot/extensions/web-relay/` geschrieben hat
   und der jetzt bei jedem Start der Copilot CLI fehlschlagen würde: `Removed the Copilot CLI
   wrapper an earlier version wrote: <path>`. Ein von Hand bearbeiteter Wrapper
   oder einer, dessen Extension noch da ist (eine andere Installation einer
   früheren Version), bleibt.
6. Läuft ein Relay, bittet es dieses, neu zu starten, sobald die Queue untätig
   ist (`Relay restart
   requested — it restarts once the queue is idle.`); ohne Relay `No running
   relay detected — the update loads on the next start.` Eine Ablehnung gibt
   `Could
   not request a relay restart; restart it manually to load the update.` aus.
   <kbd>Neu in 0.9.27</kbd> Es fragt mit dem eigenen [Agent-Token](#agent-token) von `oar`.

> [!NOTE]
> **Update von 0.9.26 oder älter ohne den systemd-Dienst**
>
> Nach dem Update auf 0.9.27 braucht ein Relay, das mit `oar start` (macOS oder
> Linux ohne den Benutzerdienst), vom Windows-Autostart oder von `oar copilot`
> einer früheren Version gestartet wurde, einmal ein eigenes Stoppen und Starten: Sein überwachender
> Prozess hat noch das alte Relay-Token in seiner Befehlszeile. Siehe
> [Upgrade-Hinweise für 0.9.27](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-27).

Exit-Code 0: installiert oder schon aktuell. Exit-Code 1: ein Git-Checkout;
`--to` ist keine Version wie `0.9.2`; das Manifest kann nicht geholt werden
(`Could
not fetch <url>.`), hat eine andere `schemaVersion` als 1 oder enthält keine
nutzbare Version; `npm install` ist fehlgeschlagen (`the running install is unchanged`);
<kbd>Neu in 0.9.23</kbd> das SQLite-Binding wurde nicht gebaut.

| Variable | Wirkung |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | Blockiert die Anfrage nach dem Manifest. `oar update` endet dann mit 1 und verweist auf `oar update --to X.Y.Z`, das weiter funktioniert |
| `OAR_UPDATE_MANIFEST_URL` | Liest das Manifest stattdessen von dieser URL |

<a id="build-native"></a>

## `oar build-native` <kbd>Neu in 0.9.23</kbd>

```bash
oar build-native [--force]
```

Baut das SQLite-Binding von better-sqlite3 im installierten Paket.
better-sqlite3 bringt ein vorgefertigtes für Linux, macOS und Windows auf x64
und arm64 mit; dort gibt der Befehl `better-sqlite3 ships a prebuilt SQLite
binding for <platform>-<arch>; nothing to build.` aus und endet mit 0, sodass
ein Installer ihn überall ausführen kann. Überall sonst, auf Android unter
Termux, auf 32-Bit-ARM und auf FreeBSD, kompiliert er das Binding mit node-gyp:
dem, das mit npm kommt, <kbd>Neu in 0.9.33</kbd> sonst einem globalen (`npm install -g
--ignore-scripts node-gyp`); auf `npx --yes node-gyp` weicht er nicht mehr aus.
Er braucht Python 3, make und einen C++-Compiler; unter Termux `pkg install python clang make`. In
einem Git-Checkout heißt er `node bin/oar.js build-native`.

| Option | Wert | Standard | Wirkung |
|---|---|---|---|
| `--force` | keiner | aus | Baut auch dort, wo ein vorgefertigtes Binding mitkommt. Das testet nur die Build-Tools: better-sqlite3 lädt zuerst sein vorgefertigtes Binding |

Er gibt `Building the SQLite binding of better-sqlite3 for <platform>-<arch>
in <folder>; this takes a few minutes.` aus, dann die eigene Ausgabe des
Builds, öffnet anschließend zur Prüfung eine Datenbank mit dem neuen Binding
und endet mit `The SQLite binding
is built.` Ein Build darf bis zu 30 Minuten dauern, bevor er gestoppt wird.
Scheitert er, gibt der Befehl `The build of the SQLite binding failed: <reason>.`
aus und, wenn ein Tool fehlt, was zu installieren ist: `Install the build tools first: pkg
install python clang make, then run oar build-native again.` unter Termux,
sonst `Install Python 3, make and a C++ compiler (build-essential on Debian and
Ubuntu), then run oar build-native again.` Ohne einen solchen Hinweis gibt er
das Ende der Build-Ausgabe aus.

Der Button **Update** und [`oar update`](#update) führen auf
diesen Plattformen denselben Build selbst aus, bevor das Relay neu startet. Ein
Relay, das ohne das Binding startet, gibt Folgendes aus und beendet sich:

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

Exit-Code 0: gebaut, oder nichts zu bauen. Exit-Code 1: Der Build ist
gescheitert, oder das gebaute Binding lädt nicht.

<a id="sdk"></a>

## `oar sdk` <kbd>Neu in 0.9.24</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

Das Relay lädt die [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks)
bei Bedarf herunter. `oar sdk` und `oar sdk status` geben dieselben Zeilen aus
wie der Teil zu den Agent-SDKs von [`oar doctor`](#doctor), allein von der
Festplatte gelesen, und enden mit 0.

`oar sdk install` installiert eins sofort, ohne das Relay, für einen
Headless-Host, dessen Weboberfläche das Problem ist: `claude` ist das Claude
Agent SDK der Chats mit Claude, Claude API und DeepSeek, `cursor` das Cursor
SDK und `koffi` das Windows-Hilfsmodul, nur Windows. Es nutzt denselben Ordner,
dieselben Versionen, Limits und denselben Lock wie das Relay, sodass es auf ein
Relay wartet, das währenddessen dasselbe SDK installiert. Die Ausgabe von npm
läuft ins Terminal. In einem Git-Checkout heißt es
`node bin/oar.js sdk install …`.

| Option | Wert | Standard | Wirkung |
|---|---|---|---|
| `--reinstall` | keiner | aus | Installiert die festgelegte Version erneut, auch wenn sie schon installiert ist |

Es endet mit `[oar] <SDK> <version> is ready in <folder>.` und Exit 0. Eine
gescheiterte Installation gibt das SDK und den Fehler aus und endet mit 1, zum
Beispiel `[oar] Windows helper (koffi) is not available on this platform (linux-x64).`
Ohne das SDK gibt es `[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` aus und endet mit 2. <kbd>Neu in 0.9.27</kbd> Ein `--reinstall`, der
scheitert, sagt das und nennt den Ordner, der in Gebrauch bleibt, `[oar] <SDK>: the reinstall
failed: <reason>. The installed folder <folder> stays in use.`, und endet mit
1; vorher sagte er, das SDK sei bereit.

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

Startet das Relay bei jeder Anmeldung. `oar service` allein ist
`oar service status`. Ein Git-Checkout wird abgelehnt (Exit 1), <kbd>Neu in 0.9.20</kbd>
außer unter Linux. Die Seite
[Das Relay automatisch starten](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29) erklärt den
Dienst aus Sicht des Besitzers.

<a id="service-linux"></a>

### Linux

Eine systemd-*Benutzer*-Unit, `oar.service`, in `~/.config/systemd/user/`. Sie
führt das Relay mit dem Config-, Daten- und Log-Ordner dieser Installation aus
und mit dem `PATH` deiner Shell plus `~/.local/bin` und dem Ordner des
genutzten Node.js.
<kbd>Neu in 0.9.20</kbd> Nach einem Absturz startet der eigene Supervisor des Relays es
zweimal wieder; danach startet systemd es nach 2 Sekunden, dann mit längeren
Wartezeiten bis zu 5 Minuten, und gibt nie auf (systemd vor 254: alle 10
Sekunden). Bis 0.9.19 startete systemd es 5 Sekunden nach einem Absturz neu.

| Wort | Was es tut |
|---|---|
| `install` | Braucht eine Config. Schreibt die Unit; führt `loginctl enable-linger` aus, damit das Relay ein Abmelden überlebt (schlägt das fehl, gibt es den Befehl aus, den du selbst ausführen kannst); lädt systemd neu; stoppt ein Relay, das du von Hand gestartet hast, damit der Dienst den Port übernehmen kann; aktiviert und startet den Dienst. Stoppt dieses Relay nicht, wird der Dienst aktiviert und übernimmt beim nächsten Hochfahren (ohne Lingering bei der nächsten Anmeldung) oder sobald dieses Relay gestoppt ist und du `oar start` ausführst. Läuft der Dienst schon und hat sich die Unit geändert: `The new unit applies at the next restart: oar restart --now` |
| `remove` | Deaktiviert und stoppt den Dienst, löscht die Unit, lädt systemd neu. `The service is not installed.`, wenn es keinen gibt |
| `status` | `Service: installed, running`, `installed, not running`, `not installed` oder <kbd>Neu in 0.9.20</kbd> `not installed for this install`. Dann `Unit: <path> (<whose>)`, eine Zeile `Drop-in: <file> (your own settings, kept)` pro Datei in `oar.service.d/` und `Lingering is off: the relay stops when you log out.`, wenn das zutrifft |

<kbd>Neu in 0.9.20</kbd> *Whose* ist `written by OAR for this install`, `written by an
earlier OAR version`, `written by OAR for another install (<folder>)` oder
`hand-made`. Eine Unit, die selbst gemacht ist oder einer anderen Installation
gehört, lassen `install`, `remove` und `oar setup --start` unverändert und
nennen sie; `install` und `remove` enden dann mit 1:

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| Option | Wirkung |
|---|---|
| `--replace` | <kbd>Neu in 0.9.20</kbd> Ersetzt die selbst gemachte Unit durch die dieser Installation (`install`) oder entfernt sie (`remove`), nachdem eine Kopie als `oar.service.bak` daneben abgelegt wurde, `oar.service.bak-2`, wenn dieser Name belegt ist: `Kept a copy of <unit> as <copy>` |

<kbd>Neu in 0.9.20</kbd> In einem Git-Checkout schreibt `node bin/oar.js service install`
eine Unit, die `node server/server.js` im Checkout ausführt, mit der eigenen
Config, den Daten und den Logs des Checkouts, wie `npm start`. Variablen wie
`COPILOT_WEB_RELAY_DATA_DIR`, die in deiner Shell gesetzt sind, werden nicht
übernommen; `install` nennt jede einzelne und sagt, sie in eine Datei in
`oar.service.d/` zu schreiben. Eine selbst gemachte Unit gilt nur dann als
Dienst des Checkouts, wenn ihr `ExecStart` `<checkout>/server/server.js`
ausführt.

Ohne systemd-Benutzersitzung sagt der Befehl das und endet mit 1. In WSL nennt
die Meldung zusätzlich, wie du systemd einschaltest: `systemd=true` unter
`[boot]` in `/etc/wsl.conf`, dann `wsl --terminate <distro>` aus Windows.

<a id="service-windows"></a>

### Windows

Ein Eintrag in deinem Autostart-Ordner startet das Relay, wenn du dich anmeldest.

| Wort | Was es tut |
|---|---|
| `install` | Braucht eine Config. Schaltet den Start bei der Anmeldung ein; es startet das Relay nicht sofort (`Start it now with: oar start`) |
| `remove` | Schaltet ihn ab: `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`, `on, at boot (scheduled task)` oder `off` |

Ein Start beim Hochfahren über eine geplante Aufgabe wird mit
[`oar autostart boot`](#autostart) eingerichtet oder in der Weboberfläche unter
**Settings → General → Autostart (Windows)** (Einstellungen → Allgemein → Autostart, Windows) ([Windows](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-boot)). Solange diese Aufgabe bereit ist, lehnen `install` und `remove`
ab (Exit 1) mit `The relay starts at boot through a scheduled task. Change
that with oar autostart signin|off, or in the web UI: Settings → General →
Autostart (Windows).`; `status` meldet sie.

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start`,
Exit 1 für jedes Wort.

Exit-Code 0: erledigt oder `status`. Exit-Code 1: ein Git-Checkout außerhalb
von Linux, macOS, keine systemd-Benutzersitzung, keine Config bei `install`,
eine selbst gemachte Unit ohne `--replace`, ein geplanter
Start-Task unter Windows oder das Relay ist nach `install` nicht
hochgekommen. Exit-Code 2: ein anderes Wort als die drei oder ein zweites Wort.

<a id="autostart"></a>

## `oar autostart` <kbd>Neu in 0.9.15</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

Stellt um, wie das Relay dieser Installation von selbst startet.
`oar autostart` allein ist `oar autostart status`. Ein Git-Checkout wird
abgelehnt (`This is a git checkout —
autostart is for global installs.`, Exit 1). `signin` und `boot` brauchen eine
Config; `off` und `status` nicht. [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows)
erklärt die Modi aus Sicht des Besitzers.

<a id="autostart-windows"></a>

### Windows

| Wort | Was es tut |
|---|---|
| `signin` | Schreibt den Eintrag in deinen Autostart-Ordner und entfernt den Start-Task, falls es einen gibt (eine Administrator-Abfrage). Gibt `The relay starts when you sign in to Windows.` aus. Es startet das Relay nicht sofort |
| `boot` | Registriert die geplante Aufgabe `oar-relay` und ihren Starter (eine Administrator-Abfrage: `Confirm the administrator prompt to register the boot task …`) und entfernt den Anmelde-Eintrag. Gibt `The relay starts at boot, before anyone signs in (scheduled task \oar-relay).` aus. Ist es schon im Boot-Modus, ändert es nichts und fragt nichts ab; fehlt der erzeugte Starter oder stammt er aus einer früheren Version, registriert es die Aufgabe erneut, mit einer Administrator-Abfrage |
| `off` | Entfernt den Start-Task (eine Administrator-Abfrage) und den Anmelde-Eintrag. `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | Der Modus und jeder Eintrag, jeweils `(generated by OAR)` oder `(hand-made)`; siehe [Status](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-status) |

Die Administrator-Abfrage erscheint auf dem Desktop des PCs selbst, und es
wird bis zu 2 Minuten auf sie gewartet. Nur der Aufruf von `schtasks` läuft
mit erhöhten Rechten. Eine abgelehnte Abfrage ändert nichts (`Nothing changed: the administrator prompt was declined.`).
Nach einem Wechsel mit `--replace` wird jede Kopie genannt: `Kept a copy of <entry>
as <copy>`. Ein Wechsel, der nach der Abfrage fehlschlägt, stellt die Tasks
wieder her, die er gelöscht hat, und seine Fehlerzeile endet mit `Copies kept: …`.

Nur Einträge, die OAR erzeugt hat, werden gelöscht oder überschrieben. Solange
ein von Hand angelegter oder bearbeiteter Eintrag neben dem neuen Modus
stehen bliebe oder durch ihn ersetzt würde, ändert sich nichts, und der
Eintrag wird genannt; siehe [Einträge, die OAR nicht angelegt hat](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-hand-made).

| Option | Wirkung |
|---|---|
| `--replace` | Ersetzt selbst angelegte Einträge durch die von OAR. Vorher behält es von jedem eine Kopie, als `<name>.bak` im OAR-Ordner: die eines Starters daneben, die exportierte XML einer Aufgabe (`<task>.task.xml.bak`), die eines Autostart-Eintrags. Ohne `--replace` wird ein selbst angelegter Eintrag nie verändert |

Ein Start-Task, der nicht gelesen werden kann (z. B. *Access is denied*),
stoppt jeden Wechsel, auch mit `--replace`: `Nothing changed: the boot task could not be
read (<reason>).`

<a id="autostart-other"></a>

### Linux und macOS

Unter Linux bilden die Wörter auf [`oar service`](#service) ab: `signin` und
`boot` führen `oar service install` aus, `off` führt `oar service remove` aus,
`status` führt `oar service status` aus. Mit Lingering startet der Dienst beim
Hochfahren. Unter macOS:
`Autostart is not supported on macOS yet. Start the relay with: oar start`,
Exit 1.

Exit-Code 0: erledigt oder `status`. Exit-Code 1: ein Git-Checkout, macOS,
keine Config bei `signin` oder `boot`, ein selbst angelegter Eintrag im Weg,
eine abgelehnte oder fehlgeschlagene Administrator-Abfrage, ein Start-Task,
der nicht gelesen werden kann, oder ein Anmelde-Eintrag, der nicht geändert
werden kann; unter Linux die von `oar service`. Exit-Code 2: ein anderes Wort,
ein zweites Wort oder eine andere Option.

<a id="uninstall"></a>

## `oar uninstall` <kbd>Neu in 0.9.15</kbd>

```bash
oar uninstall [--purge] [--yes]
```

Nimmt OAR vom Rechner und behält deine Daten. Ein Git-Checkout wird abgelehnt
(`This is a git checkout — there is no global package to uninstall.`, Exit 1).
<kbd>Neu in 0.9.27</kbd> In einem Terminal fragt es zuerst, `Uninstall OAR? The relay stops
and the package is removed (the data stays unless --purge). [y/N]`; ohne
Terminal braucht es `--yes`. Mit `--purge` stellt es dann seine Fragen (unten);
dann, der Reihe nach:

1. Stoppt das Relay, wie [`oar stop`](#stop) es tut: Es wartet auf laufende
   Turns. Ein Relay, das danach noch beschäftigt ist, beendet den Befehl
   (`The relay finishes
   its running turns first; it stops by itself after them.`), und sonst wird
   nichts geändert. Ein Relay, das seinen Lock hält, ohne zu antworten,
   während es eine Datenbank übernimmt oder startet, beendet ihn auch: `The relay (process <pid>) is
   bringing over its database and does not answer yet; once oar status says it
   runs, run oar uninstall again.` oder `A relay (process <pid>) holds <lock>
   without answering; stop it (oar stop, or end process <pid>).`
2. Entfernt die Autostart-Einträge, die OAR für diese Installation erzeugt hat:
   unter Windows den Start-Task (eine Administrator-Abfrage) mit seinem
   Starter und seiner Task-XML sowie den Anmelde-Eintrag; unter Linux die
   systemd-Unit, wenn es die ist, die `oar service install` geschrieben hat.
   Dann den Extension-Wrapper der Copilot CLI in
   `~/.copilot/extensions/web-relay/`, den `oar copilot` einer früheren
   Version für diese Installation geschrieben hat. Ein Eintrag oder Wrapper, der von Hand angelegt oder
   geändert wurde oder zu einer anderen Installation gehört, bleibt und wird
   genannt (`Left as it is: <path> (hand-made)`).
3. Mit `--purge` löscht es die Daten (unten).
4. Startet `npm uninstall -g @oar-sh/oar` im Hintergrund, mit dem npm
   neben dem Node.js, das `oar` ausführt, und in dem Präfix, in dem das Paket
   liegt (unter Windows `npm.cmd`). npm
   kann ein Paket nicht entfernen, während es läuft, daher wartet das, bis
   `oar` beendet ist (bis zu 2 Minuten), und schreibt dann das Ergebnis von
   npm in `oar-uninstall.log`: im OAR-Ordner `logs` oder mit `--purge` im
   Temp-Ordner.

Es endet mit dem, was es getan hat:

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

Liegt der Datenordner außerhalb des Zustandsordners, nennt die Zeile beide.
Session-Worker laufen weiter, wenn das Relay stoppt, und npm kann die Dateien
nicht entfernen, die ein laufendes Programm hält. Laufen noch Programme aus dem
Paket, nennt der Befehl ihre Prozess-IDs, und npm lässt ihre Dateien in einem
versteckten Ordner `.oar-*` neben dem früheren Ort des Pakets zurück; das Log
nennt diesen Ordner. Lösch ihn, sobald sie beendet sind, spätestens nach einem
Neustart des Rechners.

Schlägt ein Schritt fehl, stoppt der Befehl mit dem Grund (z. B. `Uninstall
stopped: <reason>.` oder `The relay did not stop.`), dann `Done: …` und
`Not done: the autostart entries; the package.` (mit `--purge` auch `the
data`) und `Run oar uninstall again once that is sorted out.` (mit
`--purge`: `oar uninstall --purge`).

| Option | Wirkung |
|---|---|
| `--purge` | Löscht außerdem den Zustandsordner endgültig: die Config, die Datenbank mit jeder Konversation, <kbd>Neu in 0.9.20</kbd> ihre Backups, die Uploads und die Logs, <kbd>Neu in 0.9.24</kbd> und die Agent-SDKs in `sdks/`; ein Ordner, den `OAR_SDK_DIR` außerhalb des Zustandsordners ablegt, bleibt. Es sagt zuerst `--purge deletes <folder> for good: …` und bittet dich dann, `delete` einzutippen (`Type "delete" to confirm: `); alles andere beendet es mit `Not confirmed. Nothing was changed.` Strg+C oder keine lesbare Eingabe beendet es mit Exit-Code 130, und nichts wurde geändert |

Mit `--purge` bekommen manche Ordner nach dem `delete` eine eigene Frage,
`[y/N]`: der Zustandsordner, wenn er in einem Git-Checkout liegt,
`rescued-package-data` (Daten, die eine frühere Version in ihrem Paket
abgelegt hat), und ein Datenordner außerhalb des Zustandsordners (`dataDir` in
der Config oder `COPILOT_WEB_RELAY_DATA_DIR`). Egal was du eingibst, `--purge`
löscht nichts in einem Zustandsordner, der die Wurzel eines Laufwerks oder
Dateisystems ist, dein Home-Ordner oder ein Ordner darüber, ein Systemordner
oder ein Ordner darüber, ein Ordner im Windows-Ordner, ein Git-Checkout oder
ein Ordner ohne OAR-Config oder -Datenbank darin: `--purge deletes nothing in <folder> (<reason>). Nothing was changed.`
Ein zusätzlicher Ordner dieser Art wird nicht angeboten (`Not deleted, and not offered: …`).
<kbd>Neu in 0.9.20</kbd> Backups in einem `dbBackups.dir` außerhalb des Zustandsordners
werden nicht gelöscht: `Not deleted: the database backups in <folder> (dbBackups.dir in the
config); delete them yourself if you want them gone.`

Exit-Code 0: Das Entfernen des Pakets ist gestartet. Exit-Code 1: ein
Git-Checkout; ein Zustandsordner, den `--purge` ablehnt; `delete` nicht
eingetippt; ein Relay, das nicht gestoppt ist oder seinen Lock hält, ohne zu
antworten; ein Autostart-Eintrag, der nicht entfernt werden konnte (eine
abgelehnte Abfrage, ein Start-Task, der nicht gelesen werden kann); ein
Ordner, der nicht gelöscht werden konnte; npm konnte nicht gestartet werden
(`remove it yourself: npm
uninstall -g @oar-sh/oar`). Exit-Code 2: eine andere Option. Exit-Code 130:
Strg+C bei einer Frage.

<a id="copilot"></a>

## `oar copilot`

Entfernt in 0.9.28, mit der Copilot-Session im Terminal, die es geöffnet hat.
Copilot läuft in der Webseite des Relays; starte das Relay mit
[`oar start`](#start) oder dem [Dienst](#service). `oar copilot`,
`oar -- <args>`, `--install-extension` und `--no-install-extension` geben jetzt
nach dieser Zeile den Hilfetext aus und enden mit 2:

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) und der erste Start des Relays entfernen den Wrapper,
den `oar copilot` in `~/.copilot/extensions/web-relay/` geschrieben hat; siehe
[Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#outside).

<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

Gibt aus, was `oar` findet. Keine Optionen, ändert nichts, endet mit 0.

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| Zeile | Bedeutung |
|---|---|
| `mode` | `global install` oder `git checkout` |
| `state root` | Der Zustandsordner; `(repo-local server/)` in einem Git-Checkout |
| `config` | Der Pfad der Config, mit `(missing — run: oar setup)`, wenn es keine gibt; `port`, `owner token` und `tunnel` entfallen dann |
| `port` | Der Port der Config; `localhostOnly: yes` ist nur dieser Rechner, `no` ist das Netzwerk |
| `owner token` | <kbd>Neu in 0.9.27</kbd> `set (hashed)`, wenn das Relay den Hash eines Tokens behält; nie das Token. Vor 0.9.27 hieß die Zeile `auth token`, mit `set` oder `MISSING` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` oder `managed, cannot start: <reason>` |
| `database` | Der Pfad und die Größe in MB oder `(not created yet)`. <kbd>Neu in 0.9.20</kbd> Die Datei ist `oar.db`, oder `copilot.db` bei einer Installation von vor 0.9.20. Zeilen darunter nennen, was auffällt: `copilot.db` neben `oar.db`, dann vergleicht der nächste Start die beiden, oder eine `-wal` oder `-shm` ohne ihre Datenbank |
| `backups` | <kbd>Neu in 0.9.20</kbd> Der Backup-Ordner, oder warum dort nichts geschrieben wird. Darunter: ob das Relay beim Start sichert und wie viele es behält, das letzte Ergebnis (`written <file>`, oder `skipped:` oder `failed:` mit dem Grund), die eigenen Backups dieses Relays und andere Dateien im Ordner, die nie rotiert werden. Siehe [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup) |
| `provider CLIs` | `copilot`, `claude` und `grok`: die erste Zeile von `<cli> --version` (nach 60 Zeichen gekürzt), `installed`, wenn es keine gibt, `not found`, wenn der Befehl fehlschlägt oder fehlt (Limit 5 Sekunden; <kbd>Neu in 0.9.28</kbd> 30 Sekunden für `copilot`, dessen erster Lauf nach einer Installation oder einem Update es entpackt). Vor 0.9.28 war die erste Zeile `gh (Copilot)`, die GitHub CLI. <kbd>Neu in 0.9.24</kbd> Cursor hat hier keine Zeile: Es braucht keine CLI, und sein SDK steht unter `agent SDKs` |
| `agent SDKs` | <kbd>Neu in 0.9.24</kbd> Der SDK-Ordner, dann eine Zeile pro SDK mit der Version, die dieses Release festlegt, und ihrem Zustand: `ready`; `not installed (installs on first setup or first chat)`; nach einem Update `<version> installed; the relay installs <pinned> at its next start or first chat`; `not available on this platform`. `koffi` steht nur auf Windows in der Liste. In einem Git-Checkout, der seine devDependencies ausführt, lautet die erste Zeile `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)` und jedes SDK `from the checkout (devDependency)`. Siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks) |
| `warning` | In WSL, wenn Windows den Port des Relays belegt |

<a id="backup"></a>

## `oar backup` <kbd>Neu in 0.9.20</kbd>

```bash
oar backup [--reason <text>]
```

Kopiert die Datenbank des Relays in den Backup-Ordner, sicher auch während das
Relay läuft. Die Kopie heißt `oar-<version>-<time>-manual.db`, oder statt
`manual` mit dem Grund, den du angibst: `--reason before-cleanup` oder
`--reason=before-cleanup`, gekürzt auf Kleinbuchstaben, Ziffern und
Bindestriche. Sie zählt zu `dbBackups.keep` wie die Kopien, die das Relay beim
Start einer neuen Version anlegt, und dieselbe Rotation und dieselben
Ausnahmen gelten; siehe [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
Es funktioniert auch in einem Git-Checkout, als `node bin/oar.js backup`.

Es legt nie eine Datenbank an: `No database in <folder> to back up (neither
oar.db nor copilot.db).` Läuft ein anderes Backup derselben Datenbank: `Not
backing up now: another backup of this database is running (process <pid>);
run oar backup again once it is done.`

Exit-Code 0: Eine Kopie wurde geschrieben oder mit einer Warnung übersprungen,
etwa bei voller Platte oder einem Ordner mit einer Datei `DO_NOT_TOUCH`.
Exit-Code 1: Es ließ sich keine Kopie anlegen.

<a id="help"></a>

## `oar help` und `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` gibt den Hilfetext aus. `version` gibt die installierte Version aus,
z. B. `0.9.20`. Beide enden mit 0. `--version` und `-v` funktionieren nur ohne
Befehl.

<a id="files"></a>

## Wo `oar` seine Dateien ablegt

`oar` arbeitet mit einer Installation: dem Paket, aus dem es gestartet wurde,
und dessen Zustandsordner.

| Installation | Zustandsordner | Config | Daten | Logs |
|---|---|---|---|---|
| Global, macOS und Linux | `~/.oar` | `config.json` darin | `data/` | `logs/` |
| Global, Windows | `%APPDATA%\oar` | `config.json` darin | `data\` | `logs\` |
| Git-Checkout | `server/` des Checkouts | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs` (Windows: `%LOCALAPPDATA%\copilot-remote\logs`); `npm start` schreibt nach `server/logs` |

`OAR_STATE_ROOT` verschiebt den Zustandsordner einer globalen Installation. Ein
Paketordner, der `.git` enthält, gilt als Git-Checkout. Der Datenordner enthält
die Datenbank, <kbd>Neu in 0.9.20</kbd> `oar.db` oder bei älteren Installationen
`copilot.db`, die Lock-Datei `relay-server.lock` und, zwischen
einem `oar setup` und dem Neustart, der es übernimmt, `relay-previous.json`.
Die Logs sind `server.log` und `server-err.log`. Andere Orte, an die `oar`
schreibt:
`~/.config/systemd/user/oar.service` (Linux-Dienst), `oar-web-relay.cmd` im
Windows-Autostart-Ordner, `oar-web-relay-launcher.cmd`, die XML des
Start-Tasks, `oar-relay-elevate.ps1`, `oar-web-relay.log` und
`oar-web-relay-launcher.log` in `%APPDATA%\oar`.
`oar update` und `oar uninstall` entfernen `~/.copilot/extensions/web-relay/extension.mjs`,
das `oar copilot` einer früheren Version geschrieben hat.
<kbd>Neu in 0.9.15</kbd> `oar autostart --replace` legt seine Kopien als `<name>.bak` im
Zustandsordner ab, <kbd>Neu in 0.9.20</kbd> `oar service --replace` seine Kopie als
`oar.service.bak` neben der Unit, `oar backup` schreibt nach `backups/` im
Zustandsordner, und `oar uninstall` schreibt `oar-uninstall.log` in den
Log-Ordner (mit `--purge` in den Temp-Ordner).

<a id="env"></a>

### Umgebungsvariablen

| Variable | Genutzt von | Wirkung |
|---|---|---|
| `OAR_STATE_ROOT` | allen | Der Zustandsordner einer globalen Installation |
| `OAR_SDK_DIR` | `sdk`, `doctor` | <kbd>Neu in 0.9.24</kbd> Der Ordner der Agent-SDKs statt `sdks` im Zustandsordner, wie für das Relay |
| `OAR_AGENT_SDK_SOURCE` | `sdk`, `doctor` | <kbd>Neu in 0.9.24</kbd> `store` lässt einen Git-Checkout den SDK-Ordner nutzen und SDK-Pakete ignorieren, die von Hand in sein `node_modules` installiert sind. <kbd>Neu in 0.9.42</kbd> Ein Checkout nutzt den SDK-Ordner ohnehin, wenn keine solchen Pakete da sind |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` blockiert die Anfrage nach dem Manifest; `--to` funktioniert weiter |
| `OAR_UPDATE_MANIFEST_URL` | `update` | Eine andere URL für das Manifest |
| `COPILOT_WEB_RELAY_LOG_DIR` | allen | Ein anderer Log-Ordner |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`, `restart`, `setup`, `uninstall`, Windows-Autostart | Wird dem Relay als Datenordner übergeben, wenn diese es starten, außer durch den Linux-Dienst. `setup` migriert hinein, und `uninstall` nennt ihn und bietet ihn unter `--purge` an. `oar` selbst sucht die Lock-Datei im Standard-Datenordner |
| `COPILOT_CLOUDFLARED_MODE`, `COPILOT_CLOUDFLARED_TOKEN`, `COPILOT_CLOUDFLARED_BINARY` | `status`, `doctor` | Ändern die Zeile `Tunnel:` von `status` und die Zeile `tunnel` von `doctor`, so wie sie den [Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) des Relays ändern |
| `COPILOT_CONFIG_HOME` | `update`, `uninstall` | Der Copilot-Home-Ordner, in dem sie nach dem Wrapper suchen, den ein früheres `oar copilot` geschrieben hat, Standard `~/.copilot` |
| `APPDATA`, `USERPROFILE`, `LOCALAPPDATA`, `XDG_CONFIG_HOME` | allen | Ordnerorte unter Windows und ältere Orte |
| `NO_COLOR` | Menü | Schaltet Farben ab |
| `PATH` | `service install` | Der Dienst bekommt diesen `PATH` (plus `~/.local/bin` und den Node.js-Ordner) |

<a id="finding"></a>

### Wie `oar` das Relay findet

`oar` liest den Port aus der `config.json` der Installation und fragt
`http://localhost:<port>/api/status` mit einem Token an: <kbd>Neu in 0.9.27</kbd> mit
seinem eigenen [Agent-Token](#agent-token), erzeugt aus einem Key im
Datenordner des Relays, weil keine Datei das Relay-Token enthält:

| Antwort | `oar` liest sie als |
|---|---|
| Der Status eines Relays | Das Relay läuft |
| Jede andere Antwort (ein falsches Token, ein anderes Programm) oder keine Antwort innerhalb von 2,5 Sekunden | Der Port ist von einem anderen Programm belegt oder von einem Relay mit einem anderen Token |
| Die Verbindung wird abgelehnt | Das Relay ist gestoppt |

Eine Lock-Datei ist kein Beweis: Sie kann ihr Relay überleben. `oar start`
wartet auf ein Relay, das sie hält und noch nicht antwortet, und
entfernt nur einen Lock, den eine frühere Version geschrieben hat.
`oar update` nimmt einen lebenden Lock als laufendes Relay. `oar uninstall`
macht nicht weiter, solange ein lebender Prozess ihn hält. Zwischen einem
`oar setup`, das Port oder Token geändert hat, und dem Neustart, der es
übernimmt, antwortet das Relay noch auf den alten Werten; `oar` findet es über
`relay-previous.json` und sagt, dass es mit seinen früheren Einstellungen läuft.

Ist der Dienst unter Linux installiert, geht `start` über systemd, und
<kbd>Neu in 0.9.20</kbd> `stop` und `restart` fragen das Relay ebenfalls über seine
eigene Schnittstelle, die wartet, bis kein Turn läuft; nur `--now` oder ein
Relay, das nicht antwortet, geht sofort über systemd. Ohne den Dienst startet
`start` einen abgekoppelten Prozess, und `stop` und `restart` nutzen die
eigene Schnittstelle des Relays. Unter Windows ist
der Autostart nie an `start` beteiligt; `status` zeigt `Service: installed`,
wenn der Autostart oder der Start-Task an ist.

<a id="wsl"></a>

### WSL

In WSL erkennt `oar` die Distribution (`WSL_DISTRO_NAME` oder `WSL_INTEROP`
oder das Kernel-Release) und fragt Windows, welches Programm einen Port belegt.
`oar setup` lehnt einen Port ab, den Windows belegt. `oar setup`, `start`,
`status` und `doctor` geben
`Windows holds port <port> (<program>): a browser on Windows reaches that
program, not this relay. Pick another port: oar setup --port N` aus. Mit
LAN-Zugriff im Standard-Netzwerkmodus von WSL sagt `oar url`, dass die Adresse
WSL-intern ist.

<a id="exit-codes"></a>

## Exit-Codes

| Code | Bedeutung | Befehle |
|---|---|---|
| 0 | Erledigt; bei `stop` und `restart` auch, wenn das Relay noch beschäftigt ist und von selbst fertig wird | alle; `status` nur, wenn das Relay läuft |
| 1 | Der Befehl konnte nicht tun, was du verlangt hast: keine Config, ein Git-Checkout, der Port ist belegt, das Relay ist nicht hochgekommen oder hat die Anfrage nicht angenommen, `npm install` ist fehlgeschlagen, <kbd>Neu in 0.9.23</kbd> das SQLite-Binding wurde nicht gebaut, <kbd>Neu in 0.9.24</kbd> ein Agent-SDK hat sich nicht installiert, eine Administrator-Abfrage wurde abgelehnt, ein selbst angelegter Autostart-Eintrag oder eine selbst gemachte Unit ist im Weg, `--purge` wurde nicht bestätigt, es ließ sich kein Backup anlegen; außerdem ein unerwarteter Fehler | `setup`, `start`, `stop`, `restart`, `url`, `update`, `build-native`, `sdk install`, `service`, `autostart`, `uninstall`, `backup` |
| 2 | Bedienfehler: unbekannter Befehl oder unbekannte Option, ein fehlender Wert, ein ungültiger `--port` oder `--autostart`, `--lan` mit `--local`, <kbd>Neu in 0.9.24</kbd> `oar sdk install` ohne das SDK, <kbd>Neu in 0.9.28</kbd> das entfernte `oar copilot` | alle |
| 3 | Das Relay läuft nicht (gestoppt, von etwas anderem belegt oder nicht eingerichtet) | nur `status` |
| 4 | <kbd>Neu in 0.9.46</kbd> Ein lebender Relay-Prozess hält den Lock, antwortet aber nicht | nur `status` |
| 78 | <kbd>Neu in 0.9.46</kbd> `CLI_VERSION_MISMATCH`: Dieses `oar` passt nicht zum Relay oder zur Datenbank (siehe [Versionsprüfung](#version-check)) | `start`, `restart`, `update`, `backup`, `setup`, `service`, `autostart`, `uninstall`, `build-native`, `sdk` |
| 130 | Strg+C in einer Frage oder im Menü | `setup`, `uninstall`, das Menü |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/oar-command/">oar.sh/de/docs/reference/oar-command/</a>. Änderungen hier werden überschrieben.</sub>
