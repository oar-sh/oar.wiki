<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

[`oar start`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#start) lässt das Relay im Hintergrund laufen, bis du es stoppst oder der Rechner
neu startet. Damit das Relay von selbst wiederkommt, installiere den Autostart:
[`oar service install`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#service) <kbd>Neu in 0.9.9</kbd> richtet ihn auf Linux und Windows ein.
<kbd>Neu in 0.9.15</kbd> [`oar autostart`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#autostart) wählt einen der beiden Windows-Modi, bei
der Anmeldung oder beim Hochfahren, und `oar setup` fragt auf Windows danach.
Danach brauchst du kein offenes Terminal mehr, und auf einem Host ohne
Bildschirm musst du dich nicht anmelden.

Der Dienst betreibt dasselbe Relay wie `oar start`: dieselbe Config, denselben
Datenordner und denselben Log-Ordner. An deinen Konversationen ändert sich
nichts. <kbd>Neu in 0.9.14</kbd> Auf Windows gilt das auch für beide Autostart-Modi; vor
0.9.14 hielten sie die Daten im installierten Paket (siehe
[Datenordner der Windows-Einträge](#windows-data)).

<a id="commands"></a>

## Die Befehle

```bash
oar service install
oar service status
oar service remove
```

`oar service status` ist der Standard, wenn du kein Wort angibst. Die Befehle
sind für globale Installationen; in einem Git-Checkout sagen sie das und tun
nichts, <kbd>Neu in 0.9.20</kbd> außer unter Linux, siehe [In einem Git-Checkout](#linux-checkout). `oar` allein öffnet ein Menü mit einem Eintrag für dasselbe (*Install
or remove the service*, Dienst installieren oder entfernen). [`oar setup --start`](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#setup) und der Installer für macOS und Linux installieren den
Linux-Dienst für dich, wo es eine systemd-Benutzersession gibt.

| Befehl | Linux | Windows |
|---|---|---|
| `oar service install` | Schreibt und aktiviert den systemd-Benutzerdienst, aktiviert Lingering, startet das Relay | Schaltet den Autostart bei der Anmeldung ein. Startet das Relay nicht sofort: Führe `oar start` aus |
| `oar service remove` | Stoppt und deaktiviert den Dienst und löscht seine Unit-Datei. Das Relay wird gestoppt | Schaltet den Autostart bei der Anmeldung aus. Ein laufendes Relay läuft weiter |
| `oar service status` | Gibt `Service: installed, running`, `installed, not running` oder `not installed` aus, und <kbd>Neu in 0.9.20</kbd> wem die Unit gehört, ihre Drop-ins und ob Lingering aus ist | Gibt `Autostart: on, at boot (scheduled task)`, `on, at sign-in` oder `off` aus |

`oar service install` braucht eine Config: Führe vorher [`oar setup`](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#setup) aus.

<kbd>Neu in 0.9.15</kbd> `oar autostart` nennt den Modus statt eines Dienstes:

```bash
oar autostart signin    # Windows: at sign-in
oar autostart boot      # Windows: at boot, before anyone signs in
oar autostart off
oar autostart status    # the default when you give no word
```

Auf Windows ist es der Befehl für [beide Modi](#windows), mit denselben Regeln
wie das Steuerelement **Autostart (Windows)** in **Settings** (Einstellungen). Auf Linux ist es
`oar service`: `signin` und `boot` führen beide `oar service install` aus, `off` führt
`oar service remove` aus und `status` führt `oar service status` aus. Auf macOS meldet es
`Autostart is not supported on macOS yet. Start the relay with: oar start`.
In einem Git-Checkout sagt es, dass es für globale Installationen ist. `signin`
und `boot` brauchen eine Config; `off` und `status` nicht.

<a id="linux"></a>

## Linux: der systemd-Benutzerdienst

<kbd>Neu in 0.9.8</kbd>

Der Dienst heißt `oar`. `oar service install` schreibt seine Unit-Datei nach
`~/.config/systemd/user/oar.service`, aktiviert und startet ihn. Außerdem führt
es `loginctl enable-linger` für deinen Benutzer aus. Lingering hält deine
Benutzerdienste aktiv, während niemand angemeldet ist, sodass das Relay nach
einem Neustart wieder da ist und nach dem Abmelden weiterläuft. Nichts davon
braucht `sudo`. Lässt sich Lingering nicht aktivieren, sagt der Befehl das und
nennt die Zeile, die du selbst ausführen musst, denn ohne Lingering stoppt das
Relay beim Abmelden:

```bash
loginctl enable-linger "$USER"
```

Die Unit startet das Relay mit dem Node.js, das den Befehl ausgeführt hat, und
startet es nach einem Absturz wieder. <kbd>Neu in 0.9.20</kbd> Der eigene Supervisor des
Relays startet es nach den ersten beiden Abstürzen selbst neu; nach dem
dritten Absturz in 10 Minuten startet systemd es nach 2 Sekunden wieder, dann
mit längeren Wartezeiten bis zu 5 Minuten, und gibt nie auf (systemd vor 254:
alle 10 Sekunden). Die Unit hat `KillMode=mixed`, damit kein Relay-Prozess eines
toten Supervisors den Port belegt hält. Bis 0.9.19 startete die Unit das Relay
5 Sekunden nach einem Absturz neu. <kbd>Neu in 0.9.14</kbd> Ein Relay,
das mit Exit-Code 78 beendet wurde, startet sie nicht neu
(`RestartPreventExitStatus=78`): Das Relay nutzt diesen Code, wenn es nicht
auf seinen Daten laufen kann, zum Beispiel wenn ein anderes Relay seine Sperre
hält (siehe [Wenn es nicht funktioniert](#troubleshooting)). Einer Unit, die
eine frühere Version geschrieben hat, fehlt die Zeile, bis du
`oar service install` erneut ausführst. Die Unit übernimmt den `PATH` der
Shell, die `oar service install` ausgeführt hat, plus `~/.local/bin` und den
Ordner dieses Node.js, weil ein systemd-Benutzerdienst sonst mit einem kahlen
`PATH` startet. Die Sessions des Relays finden die Provider-CLIs und `node`
darüber; führe den Befehl also aus einer eigenen Login-Shell aus, nicht aus
einer Agent-Session heraus. Haben sich dein `PATH` oder dein Node.js geändert,
führe `oar service install` erneut aus und dann <kbd>Neu in 0.9.20</kbd> `oar restart --now`:
install schreibt die Unit neu, startet einen bereits laufenden Dienst aber
nicht neu und sagt `The new unit applies at the next restart: oar restart --now`.

Läuft ein Relay, das du von Hand gestartet hast, stoppt install es zuerst,
damit der Dienst den Port übernehmen kann. Ist dieses Relay beschäftigt und
stoppt nicht sofort, wird der Dienst installiert und übernimmt bei der
nächsten Anmeldung, oder wenn du `oar start` ausführst, sobald das Relay
gestoppt ist.

<a id="linux-control"></a>

### Starten, stoppen und neu starten

Mit installiertem Dienst läuft `oar start` über systemd. <kbd>Neu in 0.9.20</kbd>
`oar stop` und `oar restart` fragen das Relay, wie ohne den Dienst, und warten
auf laufende Turns.

| Befehl | Was er tut |
|---|---|
| `oar start` | Aktiviert und startet den Dienst und gibt die Relay-URL aus |
| `oar stop` | Das Relay stoppt, sobald seine laufenden Turns fertig sind. Der Dienst bleibt aktiviert und startet daher wieder, wenn deine Benutzersession das nächste Mal startet: beim Hochfahren mit Lingering, sonst bei der Anmeldung, oder mit `oar start`. `oar service remove` entfernt ihn endgültig |
| `oar restart` | Sobald seine laufenden Turns fertig sind, übergibt das Relay den Neustart an systemd, das den ganzen Dienst frisch mit dem Code auf der Platte startet. Dann gibt es die Relay-URL aus |
| `oar stop --now`, `oar restart --now` | Laufen sofort über `systemctl --user`: Ein laufender Turn endet. Ein Relay, das nicht antwortet, wird auf diese Weise ebenfalls gestoppt oder neu gestartet |
| `oar status` | Sagt, ob das Relay läuft, und zeigt den Dienst als `installed, running`, `installed` oder `not installed` |

**🌄 Restart web relay** (Web-Relay neu starten), der Button **Update**
(Aktualisieren) und `oar update` starten den Dienst auf dieselbe Weise neu.
<kbd>Neu in 0.9.20</kbd> Wo `systemd-run` funktioniert, startet das Relay seine
Session-Worker in eigenen Scopes
(`systemd-run --user --scope`), sodass ein Stopp oder Neustart des Dienstes sie
nicht beendet und ihre Hintergrund-Tasks weiterlaufen. Ein Worker auf einem
tmux-Server oder einer, der vor 0.9.20 gestartet wurde, steckt noch im Dienst
und kann bei dessen erstem vollständigen Neustart stoppen, einmal.
Hilfsprozesse, die das Relay eine Weile laufen lässt, etwa eine Provider-CLI,
die gerade installiert wird, oder eine Provider-Anmeldung, enden weiterhin mit
einem vollständigen Neustart.

> [!WARNING]
> **Vor 0.9.20 stoppte der Dienst sofort**
>
> Bis 0.9.19 liefen `oar stop` und `oar restart` mit dem Dienst sofort über
> systemd: Ein laufender Turn endete, und die Session-Worker und ihre
> Hintergrundprozesse endeten mit dem Dienst. Ein Neustart aus der Web-Oberfläche
> startete nur das Relay im Dienst neu, das seinen alten Code behielt. Nach dem
> Update auf 0.9.20 siehe die [Upgrade-Hinweise](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-20).
> [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart) sagt,
> was nach einem Neustart zurückkommt.

<a id="linux-hand-made"></a>

### Units, die OAR nicht geschrieben hat <kbd>Neu in 0.9.20</kbd>

OAR ändert nur eine Unit, die es für diese Installation geschrieben hat, so wie
diese Version oder 0.9.19 sie schreibt. Eine Unit, die von Hand bearbeitet oder
geschrieben wurde oder für eine andere Installation geschrieben wurde, etwa die
globale Installation neben einem Git-Checkout, ist *hand-made* (selbst
gemacht). `oar service install`, `oar service remove`, `oar setup --start` und
`oar autostart` lassen sie, wie sie ist, und nennen sie:

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

`--replace` ersetzt sie, oder löscht sie zusammen mit `remove`, nachdem eine
Kopie als `oar.service.bak` daneben abgelegt wurde, `oar.service.bak-2`, wenn
dieser Name belegt ist.

Eigene Einstellungen, etwa eine Umgebungsvariable oder ein Speicherlimit,
gehören in ein Drop-in: eine Datei `~/.config/systemd/user/oar.service.d/<name>.conf`.
OAR schreibt oder löscht diese nie, sie gelten nach `--replace` weiter, und
`oar service status` listet sie auf:

```text
[oar] Service: installed, running
[oar] Unit: /home/dev/.config/systemd/user/oar.service (written by OAR for this install)
[oar] Drop-in: /home/dev/.config/systemd/user/oar.service.d/memory.conf (your own settings, kept)
[oar] Lingering is off: the relay stops when you log out. Switch it on with: loginctl enable-linger "$USER"
```

<a id="linux-checkout"></a>

### In einem Git-Checkout <kbd>Neu in 0.9.20</kbd>

```bash
node bin/oar.js service install
```

installiert den Dienst für den Checkout. Seine Unit führt
`node server/server.js` im Checkout aus, mit der `server/config.json`, den
Daten und den Logs des Checkouts, wie `npm start`. Variablen wie
`COPILOT_WEB_RELAY_DATA_DIR`, die in deiner Shell gesetzt sind, werden nicht
übernommen; `install` nennt jede einzelne, und du trägst sie in ein Drop-in
ein. `node bin/oar.js start`, `stop`, `restart` und `status` laufen dann über
den Dienst.

Eine selbst gemachte Unit gilt nur dann als Dienst des Checkouts, wenn ihr
`ExecStart` `<checkout>/server/server.js` ausführt. Eine mit
`WorkingDirectory=<checkout>`, die `npm start` oder ein relatives
`server/server.js` ausführt, gilt nicht: `node bin/oar.js start` und `restart`
lehnen ab, und `status` sagt, dass sie nicht für diesen Checkout ist.
`node bin/oar.js service install --replace` setzt die Unit von OAR an ihre
Stelle.

<a id="linux-logs"></a>

### Status und Logs

```bash
systemctl --user status oar
```

zeigt, ob der Dienst läuft. Die Unit leitet die Ausgabe des Relays nicht um,
daher hält systemd sie im Journal: `journalctl --user -u oar` liest es.

Die Unit setzt den Log-Ordner des Relays außerdem auf den Ordner `logs` im
[Zustandsordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs) von OAR (standardmäßig `~/.oar/logs`). Das Relay legt dort eine Kopie seiner Konsole
in `relay-console.log` ab, und jeder Session-Worker schreibt ein `worker-<session>.log`.
[`oar doctor`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#doctor) gibt den Zustandsordner aus, unter dem sie liegen.

> [!NOTE]
> **server-err.log**
>
> Scheitert `oar start`, meldet es `The relay did not come up — see …/server-err.log`.
> Diese Datei wird nur geschrieben, wenn `oar start` das Relay selbst im
> Hintergrund startet, nicht vom Dienst. Mit installiertem Dienst liest du
> stattdessen das Journal oder `relay-console.log`.

<a id="windows"></a>

## Windows

<kbd>Neu in 0.9.2</kbd>

Windows hat zwei Autostart-Modi. Beide betreiben dasselbe Relay mit derselben Config.

| | At sign-in (Bei der Anmeldung) | At system startup (Beim Hochfahren) |
|---|---|---|
| Was es ist | Ein Skript in deinem Autostart-Ordner, das bei der Anmeldung ein sichtbares Terminalfenster mit dem Titel *OAR Web Relay* öffnet | Eine geplante Aufgabe namens `oar-relay`, die das Relay als du ausführt, ohne Fenster, bevor sich jemand anmeldet. Sie startet 30 Sekunden nach dem Hochfahren und wird, wenn das Relay scheitert, bis zu 5-mal im Abstand von einer Minute neu gestartet |
| Wann das Relay erreichbar ist | Nach deiner Anmeldung | Etwa 60 Sekunden nach dem Hochfahren, ohne dass jemand angemeldet ist |
| Gesetzt mit | `oar autostart signin`, `oar service install`, `oar setup` oder dem Steuerelement **Autostart (Windows)** | `oar autostart boot`, `oar setup` oder dem Steuerelement **Autostart (Windows)** |
| Rechte | Keine über deine eigenen hinaus | Eine Admin-Bestätigung (UAC), zum Einschalten und zum Ausschalten |
| Was im Hintergrund bleibt | Das Terminalfenster | Die Aufgabe. Kein Fenster, nichts zu schließen |

Das Steuerelement ist unter [**⚙️ Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen → Allgemein) und heißt **Autostart (Windows)**.
Es erscheint nur auf einem Windows-Relay und hat drei Optionen:

```text
Off
At sign-in — visible terminal after you log on
At system startup — headless, no logon needed
```

<kbd>Neu in 0.9.15</kbd> In einem Terminal auf Windows fragt [`oar setup`](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#setup) als letzte
Frage nach dem Modus, mit dem aktiven Modus als Standard:

```text
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

Enter behält den Modus, wie er ist. `oar setup --autostart signin|boot|off`
setzt ihn ohne die Frage. Kann der Start-Task nicht gelesen werden, fragt setup
nicht. Geht die Umstellung nicht durch, schreibt setup die Config trotzdem,
meldet `The config is written; the autostart step did not go through (see above).`
und beendet sich mit 1.

Jede Umstellung entfernt den Eintrag des anderen Modus, aber nur einen, den
OAR erzeugt hat (siehe [Einträge, die OAR nicht angelegt hat](#windows-hand-made)).

<a id="windows-signin"></a>

### At sign-in

Wähle **At sign-in**, oder führe `oar autostart signin` oder `oar service install` aus.
Alle schreiben denselben Eintrag, `oar-web-relay.cmd` in deinem Autostart-Ordner,
sodass Befehle und Steuerelement übereinstimmen. `oar autostart off`,
`oar service remove` oder **Off** (Aus) löscht ihn. Keiner davon startet das Relay
sofort: Das Relay startet bei deiner nächsten Anmeldung, oder jetzt mit
`oar start`. Der Wechsel vom Boot-Modus zur Anmeldung braucht die
Admin-Bestätigung, die den Start-Task entfernt.

<a id="windows-boot"></a>

### At system startup

Wähle **At system startup**, oder führe `oar autostart boot` aus. Das
Registrieren eines Start-Tasks braucht Administratorrechte, und das Relay läuft
ohne sie, daher fragt Windows nach einer Admin-Bestätigung; erhöht läuft nur
der Aufruf von `schtasks`. Die Abfrage erscheint nur auf dem Desktop des PCs
selbst. `oar autostart` gibt
`Confirm the administrator prompt to register the boot task …` aus und wartet. In
einem Browser auf einem anderen Gerät zeigt **Settings** *Confirm the admin prompt on
the PC…*. Beide warten bis zu zwei Minuten; eine Abfrage, die bis dahin
niemand beantwortet hat, gilt als gescheitert. Die Aufgabe läuft als dein
Benutzer ohne gespeichertes Passwort. Lokale Dateien und der Tunnel
funktionieren wie gewohnt; für Netzwerkfreigaben hat die Aufgabe keine
Zugangsdaten.

Der Wechsel zurück zu **Off** oder **At sign-in** (`oar autostart off`,
`oar autostart signin`) braucht dieselbe Bestätigung, um die Aufgabe zu
entfernen. <kbd>Neu in 0.9.15</kbd> Das Steuerelement schaltet den Anmeldeeintrag erst
ein, wenn diese Abfrage bestätigt wurde und die Aufgabe weg ist.

<kbd>Neu in 0.9.15</kbd> Eine abgelehnte Abfrage ändert nichts: `Nothing changed: the
administrator prompt was declined.` Der vorherige Modus bleibt, wie er war,
und keine Datei bleibt zurück. Scheitert die Umstellung selbst nach der
Abfrage, stellt sie die gelöschten Aufgaben aus ihren Kopien wieder her
(`<task>.task.xml.bak` im OAR-Ordner, `%APPDATA%\oar`), behält die Kopien und
meldet den Fehler. Wurde die Abfrage bestätigt, aber die Aufgabe lässt sich
danach nicht zurücklesen, sagt OAR das, nennt die Kopien und macht nichts
rückgängig. In der Web-Oberfläche zeigt ein Fehler das Problem und einen
Befehl, den du stattdessen in einer PowerShell mit Administratorrechten
ausführen kannst.

<kbd>Neu in 0.9.15</kbd> Der Boot-Modus lässt sich auch mit einem Leerzeichen, einem
Apostroph oder Nicht-ASCII-Zeichen in deinem Profilpfad ein- und ausschalten,
zum Beispiel `C:\Users\Jürgen`. Frühere Versionen scheiterten dort oder
hielten OARs eigene Aufgabe für eine von Hand angelegte.

Der Start-Task startet ein Launcher-Skript, das OAR erzeugt,
`oar-web-relay-launcher.cmd` im OAR-Ordner. <kbd>Neu in 0.9.11</kbd> Der Launcher
hängt den Ordner von Node.js ans Ende von `PATH`. Das Relay startet seine
Worker mit seinem eigenen Node.js über den vollen Pfad, sodass sie starten,
obwohl der `PATH` der Aufgabe kein `node` enthält ([Der Agent-Prozess](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#worker)).

Fehlt ein erzeugter Launcher oder stammt er von einer früheren Version, nennt
**Settings** den Unterschied, statt einen Fehler zu melden, und erneutes
Wählen von **At system startup** (oder `oar autostart boot`) erzeugt ihn neu.
Scheitert eine Änderung der Einstellung, zeigt **Settings** den Grund des
Relays. Gibt es neben dem Start-Task einen Anmeldeeintrag, warnt die
Einstellung, dass das Relay doppelt starten kann; wähle **At system startup**
erneut, um aufzuräumen.

`oar service` meldet diesen Modus nur. Solange der Start-Task besteht, lehnen
`oar service install` und `oar service remove` ab und verweisen dich auf
`oar autostart signin|off` oder **Settings**; `oar service status` gibt
`on, at boot (scheduled task)` aus.

<a id="windows-restart"></a>

### Neu starten nach einem Ende <kbd>Neu in 0.9.43</kbd>

Der Starter beider Modi, bei der Anmeldung aus dem Autostart-Ordner oder beim
Systemstart aus der Aufgabe `oar-relay`, startet das Relay etwa 2 Sekunden
nach seinem Ende wieder, außer nach einem sauberen Stopp, einem gewollten
Stopp oder bei fehlendem Node. Jedes Mal schreibt er eine Zeile in sein Log,
`oar-web-relay.log` bei der Anmeldung und `oar-web-relay-launcher.log` beim
Systemstart:

```text
relay exited with code N; starting it again
```

Ein Relay, das innerhalb von 10 Minuten immer wieder unsauber endet, wartet
vor jedem neuen Start länger: 10 s, 30 s, 1 min, 2 min, dann jedes Mal 5 min.
Der Starter gibt nie auf, und ein sauberes Ende setzt die Zählung zurück.

- **Nichts zu installieren.** Autostart wird eingeschaltet wie bisher. Beim
  ersten Start bringt 0.9.43 die Starter, die ein früheres OAR geschrieben
  hat, auf den neuen Stand; ein von Hand bearbeiteter bleibt, wie er ist
  (siehe [Einträge, die OAR nicht angelegt hat](#windows-hand-made)). Die
  Schleife läuft ab der nächsten Anmeldung oder dem nächsten Systemstart.
- **Ein Stopp bleibt ein Stopp.** `oar stop` und `oar restart --now` beenden
  zuerst die Schleife des Starters. `oar start` hat keine solche Schleife.
- **Bevor du zu 0.9.42 zurückgehst,** schalte Autostart aus. Siehe
  [Zurück zu 0.9.42](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-42).

<kbd>Neu in 0.9.43</kbd> Ein Relay, das gleich nach dem Stopp eines anderen startet,
lehnt nicht mehr mit „Relay already running“ ab: Beim Start wartet es bis zu
5 Sekunden, bis das alte Relay seine Sperre freigibt, und das erste Öffnen der
Datenbank versucht es bis zu 5 Sekunden lang erneut, solange das alte Relay
seine Dateien noch hält. Ein Relay, das danach noch läuft, wird wie bisher
abgelehnt. Andere Systeme warten nicht.

<a id="windows-status"></a>

### Status <kbd>Neu in 0.9.15</kbd>

`oar autostart status` gibt den Modus aus, dann jeden vorhandenen Eintrag und
ob OAR ihn erzeugt hat:

```text
[oar] Autostart: at boot, before anyone signs in (scheduled task)
[oar]   scheduled task \oar-relay (generated by OAR)
[oar]   C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (generated by OAR)
```

Der Modus ist `at sign-in (Startup folder)`, `at boot, before anyone signs in
(scheduled task)`, `off` oder `unknown, the boot task could not be read
(<reason>)`. Ein von Hand angelegter Eintrag lautet `<path> (hand-made)`, und
einer, den eine andere OAR-Installation hinterlassen hat, `<path> (hand-made: it starts the OAR install in <folder>)`.
Gibt es einen, sagt eine letzte Zeile, wie du ihn ersetzt.

<a id="windows-hand-made"></a>

### Einträge, die OAR nicht angelegt hat <kbd>Neu in 0.9.15</kbd>

OAR ändert nur Autostart-Einträge, die genau so sind, wie eine OAR-Version sie
für diese Installation erzeugt hat, in der Web-Oberfläche wie in
`oar autostart`. Jeder andere Eintrag ist *hand-made* (von Hand angelegt) und
wird nie gelöscht oder überschrieben:

- ein Autostart-Eintrag, den du bearbeitet hast, oder einer einer anderen
  OAR-Installation oder Config;
- der Start-Task, wenn er von dem abweicht, den OAR registriert, im Konto, in
  der Ausführungsebene, in seiner einen Aktion, seinem einen Boot-Trigger oder
  seinen Einstellungen;
- ein Launcher, den du bearbeitet hast;
- eine Aufgabe namens `oar-relay`, die jemand anderes angelegt hat, und der
  Start-Task aus der Zeit vor der Umbenennung.

Solange ein von Hand angelegter Eintrag neben dem neuen Modus bliebe oder von
ihm ersetzt würde, ändert eine Umstellung nichts und nennt den Eintrag:

```text
[oar] Nothing changed: OAR does not delete or overwrite an autostart entry it did not make. Remove it yourself, or replace it keeping a copy: oar autostart boot --replace.
[oar] Left as it is: C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (hand-made).
```

Die Web-Oberfläche zeigt dieselbe Meldung. Ein von Hand angelegter Eintrag des
gewählten Modus dient diesem Modus und bleibt (`Left as it is: …`). Um von
Hand angelegte Einträge durch OARs eigene zu ersetzen, führe die Umstellung
mit `--replace` aus:

```bash
oar autostart boot --replace
```

Sie legt zuerst eine Kopie jedes Eintrags an, als `<name>.bak` im OAR-Ordner
(`%APPDATA%\oar`): die des Launchers daneben, das exportierte XML einer
Aufgabe als `<task>.task.xml.bak`, das `schtasks /create /xml` zurücknimmt,
und die eines Autostart-Eintrags ebenfalls dort, weil Windows eine im
Autostart-Ordner gelassene Kopie bei der Anmeldung öffnen würde. Eine frühere
Kopie wird nie überschrieben: Die nächste heißt `.bak-2`. Nur `--replace`
ersetzt einen von Hand angelegten Eintrag.

Ein Start-Task, den OAR nicht lesen kann, zum Beispiel einer, der das Passwort
eines anderen Kontos speichert und mit *Access is denied* antwortet, gilt nie
als fehlend. Status meldet `unknown, the boot task could not be read (<reason>)`,
und jede Umstellung, `--replace` eingeschlossen, bricht mit `Nothing changed: the boot task could not be
read (<reason>).` ab.

<a id="windows-wait"></a>

### Warten auf TEMP und das Datenlaufwerk <kbd>Neu in 0.9.14</kbd>

Beide Modi warten, bevor sie das Relay starten: insgesamt bis zu 5 Minuten auf
den Ordner `%TEMP%` und auf das Laufwerk des Datenordners, zum Beispiel eine
RAM-Disk oder ein Laufwerk, das ein Startskript später einbindet. Vor 0.9.14
wartete der Launcher für den Systemstart 2 Minuten nur auf `%TEMP%` und der
Anmeldeeintrag gar nicht. Auf einen Datenordner auf einer Netzwerkfreigabe
wird nicht gewartet. Ein mit Anführungszeichen gesetztes `TEMP` oder `TMP`
(`"D:\My Temp"`) oder eines, das einen nicht vorhandenen Ordner nennt, wird
für das Relay korrigiert: Die Anführungszeichen fallen weg, oder es nutzt
deinen eigenen Temp-Ordner.

Läuft die Wartezeit ab, nennt eine Zeile, was noch fehlt, und das Relay
startet trotzdem:

```text
[<date> <time>] Still missing after 300 s: data drive "R:\"; starting the relay anyway.
```

Die Zeile geht nach `oar-web-relay-launcher.log` neben dem Launcher für den
Systemstart, oder für den Anmeldeeintrag nach `oar-web-relay.log` im
OAR-Ordner (`%APPDATA%\oar`). Ein Relay, dessen Datenordner sich dann immer
noch nicht anlegen lässt, beendet sich mit einer Zeile, die den Ordner nennt,
und Exit-Code 78, statt mit einem Fehler-Trace.

<a id="windows-data"></a>

### Datenordner der Windows-Einträge <kbd>Neu in 0.9.14</kbd>

Beide Einträge starten das Relay mit der Config, dem Datenordner und dem
Log-Ordner, die `oar start` nutzt: `%APPDATA%\oar\config.json`,
`%APPDATA%\oar\data` und `%APPDATA%\oar\logs` bei einer globalen Installation.
Vor 0.9.14 setzten sie nur die Config-Datei, sodass ein von ihnen gestartetes
Relay seine Datenbank, Uploads und Logs in `server\data`, `server\uploads`
und `server\logs` im installierten Paket hielt: andere Konversationen als mit
`oar start`, und mit dem nächsten Update weg. Aktualisiere von diesen
Versionen so, wie es der
[Upgrade-Hinweis](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14) beschreibt.

Das Relay bringt einen Eintrag oder Launcher, den OAR erzeugt hat (ab 0.9.0,
auch das `copilot-remote-web-relay.cmd` aus der Zeit vor der Umbenennung), bei
seinem ersten Start nach dem Update von selbst auf den neuesten Stand, ohne
Admin-Bestätigung. Ein Eintrag, den du bearbeitet hast, einer, der auf eine
andere Config-Datei zeigt, und einer eines Relays, das mit eigenen
Datenordnern gestartet wurde, bleiben unberührt. <kbd>Neu in 0.9.15</kbd> Sie gelten
als von Hand angelegt: `oar autostart <mode> --replace` ersetzt sie und
behält eine Kopie (siehe
[Einträge, die OAR nicht angelegt hat](#windows-hand-made)). Einen Launcher
neu zu schreiben, während das von ihm gestartete Relay noch läuft, ist
unbedenklich. Die Launcher stellen die Konsole auf UTF-8 um, sodass ein
Benutzerordner mit Nicht-ASCII-Zeichen im Namen seine Pfade unversehrt behält.

<a id="macos"></a>

## macOS

Den Dienst gibt es auf macOS noch nicht. `oar service` sagt das und nennt
`oar start`. Nach einem Neustart führst du `oar start` aus, um das Relay
wieder zu starten. Der Installer startet es im Hintergrund.

<a id="wsl"></a>

## WSL

Der Linux-Dienst braucht eine systemd-Benutzersession. Eine WSL-Distro hat
eine nur, wenn systemd eingeschaltet ist. Ist es das nicht, bricht
`oar service install` mit einem Hinweis ab: Setze `systemd=true` unter
`[boot]` in `/etc/wsl.conf` und starte die Distro dann aus Windows mit
`wsl --terminate <distro>` neu. Bis dahin nutze `oar start`. Dasselbe gilt
für einen Container oder jedes Linux ohne systemd-Benutzersession.

<a id="updates"></a>

## Updates

[`oar update`](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#cli) bittet das laufende Relay, sich selbst neu zu starten, und das tut es, sobald seine
Queue leer ist. Das gilt auch mit dem Linux-Dienst, es schneidet also keine
Turns ab; <kbd>Neu in 0.9.20</kbd> dort übergibt das Relay den Neustart dann an systemd,
sodass der ganze Dienst den neuen Code ausführt. Siehe
[Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart). Der
Dienst und die Autostart-Einträge starten das installierte Paket und laufen
nach diesem Neustart daher mit der neuen Version. Ein Update des Pakets
berührt nie die Config oder die Daten. <kbd>Neu in 0.9.14</kbd> Die einzige Ausnahme ist
das Update *auf* 0.9.14 von einem Windows-Autostart-Relay, dessen Daten im
Paket lagen: siehe den
[Upgrade-Hinweis](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14).

<a id="by-platform"></a>

## Nach Plattform

| | Linux | Windows | macOS | WSL |
|---|---|---|---|---|
| Einrichten | `oar service install` oder `oar autostart` | `oar autostart signin\|boot`, `oar setup`, **Settings** (beide Modi); `oar service install` (Anmeldung) | noch nicht verfügbar | `oar service install` mit eingeschaltetem systemd |
| Was läuft | systemd-Benutzerdienst `oar` | Autostart-Skript oder geplante Aufgabe `oar-relay` | nichts | der Linux-Dienst |
| Läuft ohne Anmeldung | ja, mit Lingering | nur *At system startup* | nein | Lingering wird wie auf Linux aktiviert |
| Rechte | deine eigenen | keine für die Anmeldung; eine Admin-Bestätigung für den Systemstart | entfällt | deine eigenen |
| `oar stop` und `oar restart` | warten auf laufende Turns; `--now` nicht | warten auf laufende Turns | warten auf laufende Turns | wie unter Linux |
| Nach einem Neustart ohne den Dienst | `oar start` | `oar start` | `oar start` | `oar start` |

<a id="troubleshooting"></a>

## Wenn es nicht funktioniert

| Was du siehst | Was du tust |
|---|---|
| `No systemd user session here, so there is no service to install.` | Container oder WSL ohne systemd. Schalte systemd ein (siehe [WSL](#wsl)) oder führe `oar start` aus |
| `The service is not supported on macOS yet.` | Nutze `oar start` |
| `systemctl --user enable --now oar failed` | Lies `systemctl --user status oar` und `journalctl --user -u oar` |
| Der Dienst läuft, aber Sessions melden, ein Tool oder `node` werde nicht gefunden | Die Unit hat den `PATH` vom Zeitpunkt der Installation. Korrigiere deinen `PATH` und führe dann `oar service install` erneut aus |
| `Could not enable lingering`, oder `Lingering is off` in `oar service status` | Führe `loginctl enable-linger "$USER"` aus. Bis dahin stoppt das Relay, wenn du dich abmeldest |
| `Left as it is: …/oar.service (hand-made)` | <kbd>Neu in 0.9.20</kbd> Die Unit ist nicht die, die OAR für diese Installation schreibt. Lass sie oder ersetze sie mit `oar service install --replace`, das eine Kopie behält. Siehe [Units, die OAR nicht geschrieben hat](#linux-hand-made) |
| Ein Relay, das immer wieder abstürzt, wird wieder und wieder gestartet | <kbd>Neu in 0.9.20</kbd> Die Unit gibt nie auf, mit Wartezeiten bis zu 5 Minuten. `systemctl --user status oar` zeigt den Zustand, `journalctl --user -u oar` den Grund |
| `Port 3333 is in use by another program` | Ein anderes Programm oder ein Relay mit einem anderen Token belegt den Port. Stoppe es oder wähle mit `oar setup --port <port>` einen anderen, dann `oar restart` |
| Das Relay ist nach einem Neustart auf einem Linux-Server weg | Lingering ist aus. Führe `oar service status` aus, dann `loginctl enable-linger "$USER"` |
| `The relay starts at boot through a scheduled task` (Windows) | `oar service` ändert den Boot-Modus nicht. Nutze `oar autostart signin` oder `oar autostart off`, oder **⚙️ Settings → General → Autostart (Windows)** |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | Ein von Hand angelegter Eintrag steht im Weg; die Zeilen darunter nennen ihn. Entferne ihn selbst oder führe dieselbe Umstellung mit `--replace` aus. Siehe [Einträge, die OAR nicht angelegt hat](#windows-hand-made) |
| `Nothing changed: the administrator prompt was declined.` (Windows) | Führe den Befehl erneut aus und bestätige die Abfrage auf dem Desktop des PCs selbst |
| `Nothing changed: the boot task could not be read (…)` (Windows) | Oft *Access is denied*: Die Aufgabe speichert das Passwort eines anderen Kontos. Sieh sie dir in der Aufgabenplanung als Administrator an und lösche oder ändere sie selbst |
| `no answer at the administrator prompt within 2 minutes` (Windows) | Niemand hat die Abfrage rechtzeitig bestätigt. Eine später bestätigte Abfrage kann die Umstellung noch ausführen: Prüfe mit `oar autostart status` |
| `Still missing after 300 s: …` in `oar-web-relay-launcher.log` oder `oar-web-relay.log` (Windows) | Das genannte Laufwerk oder der Ordner `%TEMP%` war innerhalb von 5 Minuten nach dem Start nicht da. Prüfe das Skript oder Programm, das es einbindet. Siehe [Warten auf TEMP und das Datenlaufwerk](#windows-wait) |
| Das Relay beendet sich mit Code 78, und der Dienst startet es nicht neu | Es konnte nicht auf seinen Daten laufen: Ein anderes Relay hält die Sperre, zwei Datenbanken enthalten beide neuere Arbeit, oder der Datenordner lässt sich nicht anlegen. Die Zeile vor dem Beenden sagt, was davon und was zu tun ist; siehe [Fehlerbehebung](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#starting) |
| Nach dem Update sind die Konversationen weg, die ein Windows-Autostart-Relay gezeigt hat | Vor 0.9.14 hielt dieses Relay sie im Paket. Siehe den [Upgrade-Hinweis](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14) |

Weitere Startprobleme behandelt
[Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#troubleshooting). Um OAR
überhaupt erst zu installieren, siehe [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/getting-started/autostart/">oar.sh/de/docs/getting-started/autostart/</a>. Änderungen hier werden überschrieben.</sub>
