<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Troubleshooting) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Fang hier an, wenn etwas nicht funktioniert. Die ersten Abschnitte sind die
Prüfungen, die für fast alles gelten. Die Tabellen danach führen von dem, was
du siehst, zu der Seite mit der Lösung. Die meisten dieser Seiten enden mit
einem eigenen Abschnitt zur Fehlerbehebung; diese Seite wiederholt sie nicht.

<a id="first-steps"></a>

## Erste Schritte

Auf dem Rechner des Relays, in einem Terminal:

```bash
oar status
oar doctor
```

1. **`oar status`** sagt, ob das Relay antwortet. Lies die ersten Zeilen
   anhand der Tabelle unten.
2. **`oar doctor`** gibt die Installation, die Config und die Provider-CLIs
   aus, die es findet. Es ändert nichts und endet immer mit 0, lies also die
   Zeilen.
3. **Schau in den Browser.** Der Statuspunkt und die Banner zeigen, ob das
   Problem zwischen Browser und Relay liegt oder hinter dem Relay.
4. **Lies das Log**, das zum Problem gehört ([Logs](#logs)).
5. **Starte das Kleinste neu**, das helfen könnte ([Neu starten](#restarting)).

Beide Befehle sind unter [Der Befehl `oar`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#status) beschrieben.

<a id="status"></a>

### `oar status` lesen

| Zeile | Worauf sie hinweist |
|---|---|
| `Not set up yet — run: oar setup` | Keine Config in dieser Installation. Führ `oar setup` aus. [Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#setup) |
| `The relay is running on port <port> (<access>): <url>` | Das Relay ist in Ordnung. Öffne die URL und melde dich mit deinem Relay-Token an oder mit einem [Anmeldelink](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device). Ein Problem liegt dann im Browser, bei der Anmeldung oder in einer Session |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Auf dem Port antwortet nichts. Führ `oar start` aus und lies [Installieren und starten](#starting), wenn es fehlschlägt |
| `Port <port> is held by another program, or by a relay with another token.` | Ein anderes Programm nutzt den Port, oder ein altes Relay mit einem früheren Token läuft noch. Siehe [Wenn es nicht startet](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#troubleshooting) |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | Du hast Port, Token oder Zugriff mit `oar setup` geändert. Führ `oar restart` aus |
| `Service: <state>` | Der Dienst für den Start bei der Anmeldung. Siehe [Start bei der Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#troubleshooting) |
| `Tunnel: <state>` | Der eingebaute Cloudflare-Tunnel. Siehe [Cloudflare-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29#troubleshooting) |
| `The relay is not answering (…): process <pid> holds its lock …` | <kbd>Neu in 0.9.46</kbd> Das Relay startet, erholt sich nach einem Absturz, übernimmt eine Datenbank oder scheitert immer wieder beim Start. Warte eine Minute und frag erneut; bleibt es so, lies das Ende der `relay-console.log`, die die Zeile nennt. `oar status` startet oder stoppt nie etwas und lässt den Lock in Ruhe |
| `The relay is on hold …` | <kbd>Neu in 0.9.46</kbd> Seine Platte nimmt keine Schreibvorgänge an. Siehe [Relay pausiert](#storage-hold) |
| `This oar (…) is older than …` oder `is newer than …` | <kbd>Neu in 0.9.46</kbd> Dieses `oar` passt nicht zum Relay. Siehe [Ein anderes oar auf diesem Rechner](#another-oar) |

Exit-Code 3 heißt, dass das Relay nicht läuft, der Port von etwas anderem
belegt ist oder es keine Config gibt. Exit-Code 0 heißt, dass das Relay läuft
(<kbd>Neu in 0.9.46</kbd> auch pausiert). <kbd>Neu in 0.9.46</kbd> Exit-Code 4 heißt, dass ein
lebender Relay-Prozess den Lock hält, aber nicht antwortet.

<a id="doctor"></a>

### `oar doctor` lesen

| Zeile | Was sie dir sagt |
|---|---|
| `OAR <version>` und `node` | Die OAR-Version und das Node.js, auf dem `oar` läuft. Nimm beides in einen Bericht auf |
| `mode` | *git checkout*: `oar update` und `oar service` verweigern dort die Arbeit. *global install* ist der Normalfall |
| `state root` und `config` | Welche Installation der Befehl betrachtet. Zwei Installationen auf einem Rechner haben von beidem zwei. `(missing — run: oar setup)` hinter dem Config-Pfad heißt, dass es keine Config gibt; `port`, `auth token` und `tunnel` fehlen dann |
| `port` | Der Port und wer ihn erreicht. `localhostOnly: yes` heißt nur dieser Rechner; andere Geräte brauchen `oar setup --lan` oder einen Tunnel |
| `auth token` | `MISSING` heißt, dass kein Token gesetzt ist. Führ `oar setup` aus |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` oder `managed, cannot start: <reason>`. Der Grund nennt, was falsch ist, zum Beispiel ein fehlendes `cloudflared` |
| `database` | Die Datenbank, die diese Installation nutzt, mit ihrer Größe: <kbd>Neu in 0.9.20</kbd> `oar.db`, oder `copilot.db` bei einer Installation von vor 0.9.20. `(not created yet)` heißt, dass das Relay nie aus dieser Installation lief. Fehlen deine Konversationen oder bleiben Nachrichten ausstehend, prüf, ob das die Datenbank ist, die du erwartest ([Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock)). Eine Zeile darunter nennt eine zweite Datenbankdatei oder eine verirrte `-wal`, die den nächsten Start verhindert ([Installieren und starten](#starting)) |
| `backups` | <kbd>Neu in 0.9.20</kbd> Der Backup-Ordner, das Ergebnis des letzten Backups und die Backups dort. `skipped:` oder `failed:` heißt, dass die letzte neue Version ohne Kopie gestartet ist ([Installieren und starten](#starting)) |
| `provider CLIs` | `gh (Copilot)`, `claude` und `grok` zeigen ihre Version oder `not found`. Doctor sucht mit dem `PATH` deines Terminals; ein Dienst hat den `PATH` von seiner Installation ([Start bei der Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#troubleshooting)). <kbd>Neu in 0.9.24</kbd> Cursor braucht keine CLI und hat hier keine Zeile |
| `agent SDKs` | <kbd>Neu in 0.9.24</kbd> Der SDK-Ordner und für `claude`, `cursor` und auf Windows `koffi` die festgelegte Version und ihr Zustand: `ready`, `not installed …` oder `not available on this platform`. Siehe [Agent-SDKs](#agent-sdks) |
| `warning` | In WSL belegt Windows den Port des Relays. Wähl mit `oar setup --port <port>` einen anderen |

Doctor gibt den Zustandsordner aus, nicht den Log-Ordner, und sagt nicht, ob
das Relay läuft: Das macht `oar status`. Wo die Logs liegen, steht unter
[Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs).

<a id="logs"></a>

## Logs

| Problem | Lies |
|---|---|
| Das Relay startet nicht oder stoppt | `server-err.log` im Log-Ordner, aber nur, wenn `oar start` das Relay selbst im Hintergrund gestartet hat. Unter dem Linux-Dienst stehen die Startfehler im Journal (`journalctl --user -u oar`), nicht in `server-err.log`; siehe [Status und Logs](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux-logs) |
| Alles, was das Relay getan hat: Previews, Tunnel, Updates, Neustarts | `relay-console.log`. Es zeigt dein Zugriffstoken als `[token]` |
| Eine Konversation antwortet nicht, oder ihr Agent stoppt | `worker-<session>.log`, der Worker dieser Konversation |
| Der Dienst startet nicht | `systemctl --user status oar`, dann `journalctl --user -u oar` |

Alle Log-Dateien, ihre Rotation und den Ordner bei einem git-Checkout findest
du unter [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs).

<a id="browser"></a>

### Im Browser

- **Der Statuspunkt** oben in der Konversationsliste: Grau ist *Web relay
  unreachable* (Web-Relay nicht erreichbar; der Browser erreicht das Relay nicht), Grün ist *Web relay
  reachable* (Web-Relay erreichbar), Bernstein ist das Relay, erreicht über einen verbundenen
  Cloudflare-Tunnel. Der Tooltip sagt mehr, zum Beispiel wie viele Worker
  beschäftigt sind.
  [Der Statuspunkt](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#dot)
- **Das Banner** `CLI is offline — messages will queue until it reconnects`
  und **CLI offline** in der Seitenleiste heißen, dass sich 10 Sekunden lang
  kein Session-Worker gemeldet hat. Bei einem untätigen Relay ist das normal:
  Schick eine Nachricht, und das Banner verschwindet. Bleibt es, lies das
  Worker-Log (<kbd>Neu in 0.9.30</kbd>
  [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#worker-log) im `︙`-Menü).
  [Wenn der Agent nicht erreichbar ist](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#offline)
- <kbd>Neu in 0.9.26</kbd> **Formeln so angezeigt, wie sie geschrieben sind**, etwa
  `$x^2$`: Der Browser konnte KaTeX nicht laden.
  <kbd>Neu in 0.9.33</kbd> Es kommt vom Relay selbst (`vendor/` unter der Adresse des
  Relays), also braucht es keinen Internetzugang: Ein Proxy oder Inhaltsblocker
  dazwischen sperrt diese Dateien oder schreibt sie so um, dass ihr
  Integritäts-Hash nicht mehr passt, oder die Seite ist eine Kopie von vor einem
  Update, dann lade sie neu. Eine
  einzelne Formel, die wie geschrieben erscheint, während andere gesetzt
  werden, ließ sich nicht lesen.
  [Formeln](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#formulas)

<a id="restarting"></a>

### Neu starten

| Was | Wann | Wie |
|---|---|---|
| Der Agent einer Konversation | Eine Konversation hängt, **Stop** (Stoppen) wirkt nicht, oder der Agent soll neue Einstellungen übernehmen | **☠️ Kill session** (Session beenden) im `︙`-Menü. Verlauf und Queue bleiben; die nächste Nachricht startet einen frischen Worker. [Kill session](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#kill) |
| Das Relay | Eine neue Version, eine geänderte Config, eine neu installierte Provider-CLI | `oar restart` auf dem Rechner des Relays oder **🌄 Restart web relay** (Web-Relay neu starten) im `︙`-Menü. Beide warten auf laufende Turns, <kbd>Neu in 0.9.20</kbd> auch unter dem Linux-Dienst; `oar restart --now` nicht. [Das Relay neu starten](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart) |

<a id="symptoms"></a>

## Symptome

<a id="starting"></a>

### Installieren und starten

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Das Relay startet nicht: *…relay-secrets.json exists but cannot be read* (Exit-Code 78) | <kbd>Neu in 0.9.27</kbd> Die Datei mit dem Hash des Relay-Tokens ist da, aber der Benutzer des Relays kann sie nicht lesen, oder ein anderes Programm hält sie offen. Das Relay erzeugt kein neues Token darüber | Korrigiere Besitzer und Rechte der Datei (`chmod 600`, im Besitz des Benutzers des Relays) oder schließ, was sie offen hält, dann `oar start`. Der Supervisor und der systemd-Dienst versuchen es bei Exit-Code 78 nicht erneut. [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#contents) |
| Das Relay startet nicht: *Not starting (DB_SCHEMA_NEWER): this database was written by a newer OAR* (Exit-Code 78) | <kbd>Neu in 0.9.46</kbd> Ein älteres OAR wurde auf einer Datenbank gestartet, die ein neueres geschrieben hat, meist ein altes globales `oar` oder ein alter Checkout. Es hat nichts an der Datenbank geändert | Starte das neuere OAR (siehe [Ein anderes oar auf diesem Rechner](#another-oar)), oder, um zum älteren zurückzukehren, stell ein Backup wieder her, das vor dem ersten Lauf der neueren Version gemacht wurde ([Ein Datenbank-Backup wiederherstellen](#restore-backup)). Der Supervisor und der systemd-Dienst versuchen es bei Exit-Code 78 nicht erneut |
| `oar` sagt *CLI_VERSION_MISMATCH* (Exit-Code 78) | <kbd>Neu in 0.9.46</kbd> Dieses `oar` ist älter als das Schema des Relays oder der Datenbank und verweigert daher die Befehle, die das Relay laufen lassen oder seine Daten schreiben; oder es ist neuer als ein laufendes Relay und verweigert, ein zweites daneben zu starten | Ein älteres kann sich nicht selbst aktualisieren: Installier es noch einmal mit dem npm seines eigenen Node.js (`npm install -g @oar-sh/oar`) oder mach `git pull` in einem Checkout. Ein neueres: `oar restart` bringt das Relay auf diese Version (`--force` startet trotzdem ein zweites Relay). [Ein anderes oar auf diesem Rechner](#another-oar), [Versionsprüfung](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#version-check) |
| Ein roter Balken sagt *Relay on hold* (Relay pausiert) | <kbd>Neu in 0.9.46</kbd> Die Platte mit der Datenbank des Relays ist fast voll oder nimmt keine Schreibvorgänge an | [Relay pausiert](#storage-hold) |
| `oar copilot` oder `oar -- <args>` sagt `oar copilot was removed` | <kbd>Neu in 0.9.28</kbd> Die Copilot-Session im Terminal gibt es nicht mehr; Copilot läuft in der Webseite des Relays | Starte das Relay mit `oar start` oder dem Dienst. [`oar copilot`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#copilot) |
| `npm install -g @oar-sh/oar` schlägt mit `EACCES` fehl | Der globale Ordner von npm braucht Root-Rechte | Nutze den Installer, nicht `sudo`. [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#troubleshooting) |
| Node.js zu alt oder nicht gefunden; `oar: command not found`; `oar` in PowerShell blockiert | Node.js unter 22.13, oder der `PATH` ist nicht neu geladen | [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#troubleshooting) |
| Die Installation von 0.9.22 oder älter schlägt mit Fehlern von node-gyp oder prebuild fehl | Kein vorgebautes `better-sqlite3` für deine Plattform | [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#troubleshooting) |
| `[startup] better-sqlite3 has no prebuilt SQLite binding for <platform>-<arch>, and it has not been built here yet.` und das Relay beendet sich | <kbd>Neu in 0.9.23</kbd> Termux, 32-Bit-ARM oder FreeBSD: Dort kommt kein vorgebautes Binding mit, und es wurde nicht gebaut | Führe `oar build-native` aus und starte das Relay dann erneut. Dafür braucht es Python 3, make und einen C++-Compiler; unter Termux führst du zuerst `pkg install python clang make` aus. [Termux, 32-Bit-ARM, FreeBSD](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#build-native). Die Zeilen stehen in `server-err.log`, wenn `oar start` das Relay gestartet hat, sonst im Journal |
| `[startup] The SQLite binding that better-sqlite3 ships for <platform>-<arch> does not load on this system …` und `Update the operating system, or run the relay on a supported one.` | <kbd>Neu in 0.9.23</kbd> Das mitgelieferte Binding lädt nicht, unter Linux meist, weil glibc älter als 2.34 ist | Aktualisiere das Betriebssystem, oder bleib bei 0.9.22, bis es aktualisiert ist; `oar build-native` hilft dort nicht. [Linux braucht glibc 2.34](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#glibc), [Zurück zu 0.9.22](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade) |
| `Port 3333 is in use by another program ...` | Ein anderes Programm oder ein altes Relay belegt den Port | [Wenn es nicht startet](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#troubleshooting) |
| `The relay did not come up — see …/server-err.log` | Das Relay ist gestartet und hat sich beendet | [Wenn es nicht startet](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#troubleshooting) |
| `Relay already running` oder `Relay appears to be owned by another live process`, Exit-Code 78 | Ein zweites Relay auf demselben Datenordner | Folg dem Hinweis am Ende der Zeile (`oar stop, or end process <pid>`). [Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock) |
| `[data] Not starting: each database has changes newer than the other's` | <kbd>Neu in 0.9.14</kbd> Das Relay hat eine frühere Datenbank gefunden, auf der es lief, und beide enthalten Arbeit | Behalte eine, verschieb `copilot.db`, `-wal` und `-shm` der anderen in einen eigenen Ordner, dann `oar start`. [Upgrade-Hinweise für 0.9.14](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14) |
| `[data] Not starting: …` und `Both …copilot.db and …oar.db are there; nothing was changed in either.`, Exit-Code 78 | <kbd>Neu in 0.9.20</kbd> Der Datenordner enthält beide Datenbanknamen, und `copilot.db` hat neuere Arbeit, oder jede hat welche, die der anderen fehlt; meist nach der Rückkehr zu einer Version vor 0.9.20, ohne `oar.db` zurückzubenennen | Behalte die, mit der du weitermachst: Stoppe das Relay, verschieb die drei Dateien der anderen (`copilot.db`, `copilot.db-wal`, `copilot.db-shm`, oder dieselben von `oar.db`) in einen eigenen Ordner und starte dann wieder. Eine `copilot.db` ohne Arbeit wird von selbst beiseitegelegt. [Zwei Datenbankdateien](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#two-databases) |
| `[data] Not starting: …oar.db-wal is there without …oar.db`, Exit-Code 78 | <kbd>Neu in 0.9.20</kbd> Eine `-wal` oder `-shm` einer Datenbank ist nach einer Umbenennung von Hand liegen geblieben. Eine Datenbank, die später in `oar.db` umbenannt wird, würde ihre Seiten übernehmen und die seither geschriebenen Zeilen verlieren | Verschieb die Datei in einen eigenen Ordner und starte wieder. Bevor du eine Datenbank von Hand umbenennst, stell sicher, dass keine `-wal` oder `-shm` des neuen Namens da ist |
| `[backup] skipped: …` oder `[backup] failed: …` im Log, in **ℹ️ About OAR** (Über OAR) oder in `oar doctor` | <kbd>Neu in 0.9.20</kbd> Eine neue Version ist ohne Kopie der vorherigen Version gestartet: zu wenig Speicherplatz, ein Backup-Ordner mit einer Datei `DO_NOT_TOUCH` oder ein relatives `dbBackups.dir` | Behebe die Ursache und führe `oar backup` aus. [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup) |
| `[oar] The relay … is bringing over the database it ran on until now …` | <kbd>Neu in 0.9.14</kbd> Der erste Start nach dem Update kopiert eine große Datenbank | Warte; es antwortet, sobald das erledigt ist. Starte kein zweites Relay. [Upgrade-Hinweise für 0.9.14](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14) |
| Nach dem Update sind die Konversationen eines Relays aus dem Windows-Autostart oder von `gh copilot` weg | Vor 0.9.14 hielt dieses Relay seine Daten im Paket | [Upgrade-Hinweise für 0.9.14](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14) |
| `[startup] Cannot create …` oder `… is a file, not a folder`, Exit-Code 78 | <kbd>Neu in 0.9.14</kbd> Der Daten- oder Upload-Ordner kann nicht angelegt werden, zum Beispiel weil sein Laufwerk fehlt | Mach das Laufwerk oder den Ordner verfügbar. [Warten auf TEMP und das Datenlaufwerk](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-wait) |
| `No systemd user session here`, `Could not enable lingering`, das Relay ist nach einem Neustart weg | Keine systemd-Benutzersitzung, oder Lingering ist aus | [Start bei der Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#troubleshooting) |
| WSL: Der Windows-Browser zeigt eine andere Seite oder lehnt das Token ab | Windows belegt den Port | `oar setup --port <port>`. [Wenn es nicht startet](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#troubleshooting) |
| Unter dem Dienst wird ein Tool oder `node` in Sessions nicht gefunden | Der Dienst behält den `PATH` von seiner Installation | [Start bei der Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#troubleshooting) |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | <kbd>Neu in 0.9.15</kbd> Ein Autostart-Eintrag, Start-Task oder Launcher, von Hand angelegt oder bearbeitet, steht dem Wechsel im Weg | Entferne ihn selbst, oder führ den Wechsel mit `--replace` aus, das eine Kopie behält. [Einträge, die OAR nicht angelegt hat](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-hand-made) |
| `Nothing changed: the boot task could not be read (…)` (Windows) | <kbd>Neu in 0.9.15</kbd> Der Task ist da, aber OAR kann ihn nicht lesen, oft *Access is denied*, weil er das Passwort eines anderen Kontos speichert | Sieh ihn dir in der Aufgabenplanung als Administrator an. [Einträge, die OAR nicht angelegt hat](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-hand-made) |
| `oar uninstall` stoppt mit `Not done: …` | <kbd>Neu in 0.9.15</kbd> Ein Schritt ist fehlgeschlagen: Das Relay hat nicht gestoppt, eine Administrator-Abfrage wurde abgelehnt, ein Ordner ließ sich nicht löschen | Kläre die Zeile davor und führ denselben Befehl erneut aus. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#uninstall) |
| Ein versteckter Ordner `.oar-*` bleibt neben dem entfernten Paket zurück | <kbd>Neu in 0.9.15</kbd> Ein Session-Worker lief noch aus dem Paket, während npm es entfernte | Lösch den Ordner, sobald diese Programme beendet sind, spätestens nach einem Neustart. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#uninstall) |

<a id="reaching"></a>

### Anmelden und das Relay erreichen

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| *Invalid token* (Ungültiges Token) im Anmeldefeld | Ein altes oder falsches Token | Nutze das Token aus deinem Passwortmanager. <kbd>Neu in 0.9.27</kbd> `oar url` gibt es nicht mehr aus. [Wenn du das Token verlierst](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#lost-token) |
| `oar url` gibt keinen Link mit `?token=` aus | <kbd>Neu in 0.9.27</kbd> Das Relay behält nur den Hash des Tokens | Melde dich mit dem Token aus deinem Passwortmanager an oder nutze `oar url --sign-in`. [`oar url`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#url) |
| Kein Browser ist angemeldet, und das Token ist verloren oder wurde nie angezeigt (das Relay wurde ohne Terminal eingerichtet) | <kbd>Neu in 0.9.27</kbd> Ohne Terminal gibt nichts ein Token aus, mit Absicht | Um einen Browser ohne das Token anzumelden, führ `oar url --sign-in` in einem Terminal auf dem Relay-Host aus, während das Relay läuft. Um stattdessen ein neues Token zu erzeugen, führ dort `oar setup --new-token` aus und tippe `NEW`: Es zeigt ein neues Token einmal an und startet das Relay neu. [Das Relay-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#relay-token) |
| `oar url --sign-in` gibt keinen Link aus | <kbd>Neu in 0.9.27</kbd> Es sagt, warum: kein Terminal, `OAR_AGENT_TOKEN` gesetzt (die Shell eines Agents), das Relay läuft nicht oder noch mit seinen früheren Einstellungen, mehr als 3 Links in 10 Minuten, oder ein Relay, das älter ist oder über einen Proxy erreicht wird | Nutze ein eigenes Terminal, `oar start` oder `oar restart`, wie es sagt, oder warte die Minuten, die es nennt; sonst nutze **Settings → Security → Sign in another device** (Einstellungen → Sicherheit → Weiteres Gerät anmelden). Ein Link funktioniert nicht mehr, sobald ein neuerer erzeugt wird. [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#sign-in) |
| Die Anmeldeseite sagt *This browser was signed out*, oder eine Antwort aus einer Benachrichtigung sagt *Signed out, open OAR* | <kbd>Neu in 0.9.27</kbd> Die Session dieses Browsers ist beendet: Er wurde unter **Settings → Security** abgemeldet, 30 Tage nicht benutzt, hat seine 400 Tage erreicht oder war der am wenigsten benutzte von mehr als 50; oder die Website-Daten wurden gelöscht | Melde dich erneut an, mit dem Token oder einem Anmeldelink. [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions) |
| *Too many failed sign-in attempts. Try again in … seconds.* (Zu viele fehlgeschlagene Anmeldeversuche. Versuch es in … Sekunden erneut.) | Zehn falsche Tokens von dieser Adresse innerhalb einer Minute | Warte, bis die Minute um ist, und nutze dann das richtige Token. Hinter einem Proxy auf einem anderen Rechner setz `trustProxy`, sonst teilen sich alle Besucher eine Sperre. [Schutz bei der Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#protections) |
| Ein Skript bekommt `401` auf API- oder Dateiadressen mit `?token=` | Seit 0.9.11 meldet `?token=` nur die Seite an | Schick `Authorization: Bearer <token>`. [Wie du es vorzeigst](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#present) |
| Jedes Gerät fragt erneut nach dem Token | Vor 0.9.27 hat `oar setup --new-token` alle Geräte abgemeldet. <kbd>Neu in 0.9.27</kbd> Ein neues Token meldet keinen Browser ab | [Wenn du das Token verlierst](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#lost-token) |
| Nach einem neuen Relay-Token bekommt ein Skript, ein gekoppeltes Relay oder ein seit 0.9.26 offener Tab `401` | <kbd>Neu in 0.9.27</kbd> Das alte Token funktioniert sofort nicht mehr | Ein Skript braucht das neue Token oder besser `OAR_AGENT_TOKEN`; ein gekoppeltes Relay braucht den neuen Kopplungslink; ein alter Tab muss neu geladen werden. [Ein neues Relay-Token erzeugen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#rotate) |
| Ein Banner sagt *The relay token was changed outside OAR* | <kbd>Neu in 0.9.27</kbd> Der Hash des Tokens weicht von der Kopie in der Datenbank ab, ohne dass OAR rotiert hat: ein `authToken`, das wieder in `config.json` steht, eine geänderte `relay-secrets.json`, eine aus einem Backup zurückgespielte Datenbank oder eine Rückkehr von 0.9.26 | Schließ es, wenn du es warst; erzeuge sonst ein neues Token und sieh unter **Browsers signed in** (Angemeldete Browser) nach. [Das Banner](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#banner) |
| Der Statuspunkt ist grau: *Web relay unreachable* | Das Relay ist gestoppt, oder die Adresse ist falsch | Führ `oar status` auf dem Rechner des Relays aus. [Der Statuspunkt](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#dot) |
| Ein Handy kann die Adresse nicht öffnen | Der Zugriff ist *this machine only* (nur dieser Rechner) | `oar setup --lan` oder ein Tunnel. [Vom Handy aus](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#phone) |
| Der Tunnel ist aus (`cloudflared is not installed`) oder verbindet sich ständig neu | `cloudflared` fehlt, das Token ist falsch, oder die SSH-Anmeldung schlägt fehl | [Cloudflare-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29#troubleshooting), [SSH-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29#troubleshooting) |
| Nachrichten bleiben eingereiht, und die Queue ist pausiert | Der Tunnel ist als `required` eingestellt und nicht verbunden | Dieselben zwei Abschnitte |
| Hinter Caddy oder nginx verbindet sich die Seite endlos neu, ist unter einem Präfix leer oder fragt immer wieder nach dem Token | Der Proxy blockiert WebSockets, entfernt ein Präfix oder braucht mehr Einstellungen | [Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#troubleshooting) |
| Hinter einem Proxy lädt die Seite, aber nichts aktualisiert sich live, und das Relay-Log sagt `Refused a handshake from origin` | Der Proxy schreibt den Header `Host` um | Trag die öffentliche Herkunft in `allowedOrigins` ein. [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#allowedorigins) |
| Zwei Relays auf einem Host mit verschiedenen Ports melden sich gegenseitig ab | <kbd>Neu in 0.9.27</kbd> Ein Browser hat ein Anmelde-Cookie pro Host, egal welcher Port | Erreiche jedes unter seinem eigenen Hostnamen, zum Beispiel `localhost` für das eine und `127.0.0.1` für das andere, oder jedes über einen eigenen Tunnel. [Weiteres Gerät anmelden](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device) |

<a id="security"></a>

### Agent-Tokens, Browser-Sessions und Keys <kbd>Neu in 0.9.27</kbd>

Die Antworten, die OAR 0.9.27 hinzugefügt hat. Was alle Zugangsdaten jeweils
dürfen, steht auf [Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29).

| Code oder Meldung | Was es bedeutet | Lösung |
|---|---|---|
| `403 AUTH_PERSON_REQUIRED`: *Only the person signed in to this relay can do this*, oder *Only the person can answer questions; ask them in the relay UI* | Ein Agent-Token (`OAR_AGENT_TOKEN` oder das von `oar agent-token`) hat eine Route aufgerufen, die dir gehört: eine Karte beantworten oder verwerfen, eine Plan-Karte, die Inbox, Einstellungen, Kopplungen, Push-Geräte, geteilte Links, eine Session löschen, Gruppen anlegen oder umbenennen, ein sofortiger Neustart oder ein einfaches Herunterfahren | Erledige es selbst in der Web-Oberfläche. Ein Agent darf einen Neustart einreihen (`{ "restart": true, "reason": "…" }`) und eine Session in eine bestehende Gruppe verschieben; <kbd>Neu in 0.9.34</kbd> über `relay_tool` legt er eine neue Gruppe nur mit deiner [Erlaubnis](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups) an. [Was Agents dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens) |
| `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN* | Ein Skript auf dem Relay-Host hat kein Token geschickt; die Config enthält keins mehr | Schick `Authorization: Bearer $OAR_AGENT_TOKEN`; außerhalb einer Session nutze das Token, das `oar agent-token` ausgibt. [`oar agent-token`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#agent-token) |
| `403 AUTH_SESSION_PROOF` | Eine Anfrage kam mit dem Session-Cookie, aber ohne den Proof-Key der Session. In der eigenen Seite des Relays: Der Key dieses Browsers ist weg, seine Website-Daten wurden gelöscht. Von einer Seite auf einem anderen Port des Relay-Hosts (der Preview oder dem Dev-Server eines Agents) oder einem Skript, das das Cookie kopiert hat: Der Schutz wirkt | In der Seite des Relays meldest du dich erneut an. Gib Skripten `OAR_AGENT_TOKEN` statt eines Cookies. [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions) |
| `403 AUTH_FILE_CAPABILITY` | Eine Datei nach Pfad kam mit einem falschen oder abgelaufenen `k`: Ein aus der Seite kopierter Dateilink funktioniert 10 Minuten, nur in diesem Browser | Öffne die Datei erneut aus der Seite. [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions) |
| `403 FILE_PROTECTED` | Die Datei gehört dem Relay selbst: `relay-secrets.json`, die Datenbank oder `config.json`, oder ein Ordner, der eine davon enthält | Absichtlich so, egal mit welchen Zugangsdaten. [Dateien, die das Relay nie ausliefert](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#protected-files) |
| `403 AUTH_COOKIE_UPGRADE` | Ein Cookie von vor 0.9.27 enthält noch das Token. Die Seite tauscht es von selbst gegen eine Session | Nichts, in einem Browser. Ein Tab, der seit vor dem Update offen ist, muss einmal neu geladen werden. `409 AUTH_UPGRADE_PENDING` ist ein zweiter Tausch innerhalb von 10 Sekunden, aus einem anderen Tab |
| `403 AUTH_CROSS_SITE` | Ein Schreibzugriff kam mit dem Cookie von einer anderen Seite als der eigenen des Relays: einer Seite auf einem anderen Port desselben Hosts (etwa der Preview eines Agents) oder einem anderen Host derselben Domain | Öffne die eigene Adresse des Relays. Hinter einem Proxy, der das Relay unter einem anderen Origin ausliefert, trag diesen in [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#allowedorigins) ein |
| `403 AUTH_CONVERSATION_MISMATCH`, `403 AUTH_RELAY_TOOL_REQUIRED` | Das Agent-Token einer Session wurde für eine andere Konversation genutzt oder um eine Session an `create_session` von `relay_tool` vorbei zu starten. <kbd>Neu in 0.9.47</kbd> Auch ein direktes `POST /api/message` mit einem Agent-Token oder eine Änderung an einer Session, die nicht die eigene des Agents ist oder eine, die er gestartet hat | Agents handeln für ihre eigene Session; neue Sessions laufen über `create_session`, wo dein **Allow** (Erlauben) gilt. Prompts laufen über `relay_tool` `send`; für deine eigenen Skripte siehe [Prompts von Agents und Skripten](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#prompts) |
| `409 HOST_SCRIPT_SEND_CHANGE`, `409 HOST_SCRIPT_SEND_ARCHIVED` | <kbd>Neu in 0.9.47</kbd> Ein direkter Prompt aus einem Host-Skript nannte ein Modell, eine Effort-Stufe, einen Modus, einen Provider, eine Abrechnung oder eine Bildoption, die von denen der Session abweichen, oder ging an eine archivierte Session | Schick den Prompt ohne diese Felder, oder ändere die Session zuerst in der Web-Oberfläche. [Direkte Prompts aus Host-Skripten](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#prompts) |
| `REMOTE_RELAY_PEER_KEY_REQUIRED` | Auf dem Relay, das abgelehnt hat: Eine Anfrage hat behauptet, ein gekoppeltes Relay zu sein, das sich mit einem Key anmeldet, ohne diesen Key. Auf dem abgelehnten Relay: Es besitzt keinen Key, den das andere Relay annimmt, und seine Zeile sagt **Re-add from link** (Über Link neu hinzufügen) | Füge den Kopplungslink des anderen Relays unter **Settings → Relays → Add a relay** (Einstellungen → Relays → Relay hinzufügen) ein; der Eintrag wird an Ort und Stelle aktualisiert, auch nach einem **Revoke key** (Key widerrufen) dort. Oder drück auf dem anderen Relay **Renew key** (Key erneuern) in der Zeile dieses Relays. [Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#troubleshooting) |
| `REMOTE_RELAY_PEER_SCOPE` | Der Key eines gekoppelten Relays wurde außerhalb der Routen genutzt, über die Relays einander aufrufen: Einstellungen, Dateien, Kopplung, die Abrechnung einer Session, das Beantworten einer Karte oder eines Asks | So gewollt. Erledige es auf dem Relay selbst |
| `REMOTE_RELAY_ORIGIN_MISMATCH` | Der Key eines gekoppelten Relays hat behauptet, ein anderes Relay zu sein; abgelehnt und in seiner Zeile gezählt | Ein ehrliches OAR tut das nie. Prüf, was dort läuft, und nutze im Zweifel **Revoke key** in seiner Zeile |
| `oar stop`, `oar stop --now`, `oar restart --now` oder `oar uninstall` sagt *The relay refused: … is for you to do in the web UI* | Das Relay läuft mit einer früheren Version, oder der Aufruf ging über einen Proxy oder Tunnel | Nutze **︙ → 🌄 Restart web relay**; unter dem systemd-Dienst gehen `oar stop` und `--now` über systemd. Ein einfaches `oar restart` wartet auf Turns und funktioniert. [`oar stop`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#stop) |
| *No terminal to ask on. To go ahead without the question, run: … --yes* | `oar stop --now`, `oar restart --now` und `oar uninstall` fragen zuerst und brauchen ohne Terminal `--yes` | Antworte in einem Terminal mit `y` oder füge in einem Skript `--yes` hinzu. [`oar stop`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#stop) |

<a id="provider"></a>

### Eine Konversation startet nicht, oder der Agent antwortet nicht

Jede Provider-Seite endet mit den Fehlern, die dieser Provider erzeugen kann.
Eine fehlgeschlagene Antwort nennt meist ihre Ursache und hat oft einen Button,
der sie behebt.

| Provider | Typische Fehler | Lösung |
|---|---|---|
| GitHub Copilot | <kbd>Neu in 0.9.28</kbd> *Copilot SDK not found* (auch bei OpenAI- und OpenAI-Image-Chats), die Installation der CLI aus den Einstellungen scheitert an der Prüfsummenprüfung, die Runtime konnte sich nicht authentifizieren, kein KI-Guthaben mehr, <kbd>Neu in 0.9.30</kbd> *Copilot is switched off on this relay* | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#troubleshooting) |
| OpenAI | `OpenAI API key is not configured`, die Modellerkennung ist fehlgeschlagen, `OpenAI image API failed (401)` | [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#troubleshooting) |
| Claude | Fehlt in **New Chat** (Neuer Chat), `Not logged in`, eine Antwort, die auf die Abrechnung verweist, <kbd>Neu in 0.9.18</kbd> `relay.subscription-key-source` | [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#troubleshooting) |
| Claude API | <kbd>Neu in 0.9.18</kbd> Der Key liegt außerhalb eines Workspace (HTTP 400), das [Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap) ist erreicht, erkennbar an `relay.claude-api-cap-reached` oder daran, dass New Chat **Start on subscription** (Mit Abo starten) anbietet, der Key wird nicht akzeptiert (`relay.claude-api-key`), das Guthaben- oder Ausgabenlimit des Kontos (`relay.claude-api-credit`, `relay.claude-api-spend-limit`), die Karte zeigt `no price known` für ein Modell | [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#troubleshooting), [Fehler](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#errors) |
| Claude Cloud | Die Anmeldung ist abgelaufen, GitHub ist nicht verbunden, keine Cloud-Umgebung | [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#troubleshooting) |
| Cursor | `Cursor API key is not configured`, `Cursor model "…" is not available` | [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29#troubleshooting) |
| Grok | `Grok CLI was not found on PATH`, `Grok authentication failed` | [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#troubleshooting) |
| DeepSeek | <kbd>Neu in 0.9.17</kbd> Das Guthaben ist aufgebraucht (`relay.deepseek-balance`), der Key wird nicht akzeptiert (`relay.deepseek-api-key`), zu viele Anfragen gleichzeitig (`relay.deepseek-rate-limit`); andere Fehler erscheinen als `relay.deepseek-…`, zum Beispiel `relay.deepseek-api-error` | [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#troubleshooting), [Fehler](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#errors) |

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Ein Copilot-, OpenAI- oder OpenAI-Image-Chat schlägt fehl mit *Copilot SDK not found. Install the GitHub Copilot CLI and run it once …* | <kbd>Neu in 0.9.28</kbd> Das Relay hat in den Ordnern, die die Meldung aufzählt, keine Runtime der Copilot CLI gefunden | **Install** (Installieren) oder **Update** (Aktualisieren) in **Settings → Providers → Copilot** (Einstellungen → Provider → Copilot), was die CLI auch einmal ausführt, oder installiere sie mit npm und führ `copilot --version` aus. Schick dann erneut; ein Neustart des Relays ist nicht nötig. [Wie OAR die CLI findet](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#finding) |
| **Install** der Copilot CLI schlägt fehl mit *did not check the download against its checksum file* oder *neither sha256sum nor shasum is installed* | <kbd>Neu in 0.9.28</kbd> Das Relay installiert nur einen Download, den das Skript von GitHub geprüft hat | Installiere `sha256sum` oder `shasum` auf dem Host des Relays oder versuch es später erneut. Ein früheres `copilot` bleibt. [Die CLI aus den Einstellungen installieren](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install) |
| Ein Provider fehlt in **New Chat** | Er ist abgeschaltet oder hat keinen Key oder keine Anmeldung. <kbd>Neu in 0.9.30</kbd> Ein neues Relay startet mit ausgeschaltetem Copilot, wenn die Copilot CLI bei seinem ersten Start nicht installiert war oder noch nie gelaufen war | Die Seite des Providers oben; [Ein ausgeschalteter Provider](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#switched-off), [Copilot ein- und ausschalten](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) |
| <kbd>Neu in 0.9.30</kbd> Ein Copilot-Chat sagt *Copilot is switched off on this relay* | Der Schalter von Copilot ist aus. <kbd>Neu in 0.9.31</kbd> Auf einem Relay, das in Gebrauch ist, auch dann, wenn das Datenbank-Update, das Copilot eingeschaltet hält, bei diesem Start fehlgeschlagen ist (das Log des Relays sagt *migration 0043 failed*; der nächste Start versucht es erneut) | Schalte ihn in **Settings → Providers → Copilot** ein und sende die Nachricht erneut. [Copilot ein- und ausschalten](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) |
| **Set up a provider** (Provider einrichten) auf dem ersten Bildschirm | Kein Provider ist bereit | [Der erste Blick](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#first-look) |
| <kbd>Neu in 0.9.21</kbd> Die Dropdowns für Modus, Modell und Reasoning-Effort oder der Abrechnungsschalter fehlen im Eingabebereich | Sie sind in die Chat-Einstellungen des Eingabebereichs umgezogen | **⚙** oder die Beschriftung über dem Nachrichtenfeld. [Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) |
| Ein Header-Button wie **🔍** oder **📍** fehlt | Der Header hat keinen Platz für ihn | Er ist im **︙**-Menü. [Die Icon-Buttons](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons) |
| Die Modellliste ist alt oder falsch | Die Erkennung muss noch einmal laufen | **[🤗 Select Models](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) → Refresh** (Modelle auswählen → Aktualisieren); pro Provider auf seiner Seite oben |
| Keine Verbrauchszeile unter einer Antwort | Nur Copilot-Turns zeichnen Plan-Verbrauch auf | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#troubleshooting) |
| Eine Karte in **Check Usage** (Verbrauch prüfen) zeigt **Error** (Fehler), **Unavailable** (Nicht verfügbar) oder nur Schätzungen | Das Live-Auslesen ist fehlgeschlagen; die Karte greift auf das zurück, was sie hat | [Aktualisieren und wie frisch die Zahlen sind](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#refresh) |

<a id="agent-sdks"></a>

### Agent-SDKs <kbd>Neu in 0.9.24</kbd>

Chats mit Claude, Claude API, DeepSeek und Cursor laufen auf einem Agent-SDK,
das das Relay von npm lädt; siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks).
Die Zeile jedes SDKs steht auf seinem Tab in **Settings → Providers**
(Einstellungen → Provider), mit ihrem **Install log** (Installationslog).

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Ein Chat zeigt lange `⏳ Installing the Claude Agent SDK on the relay host, once for this version.`, oder dasselbe für das Cursor SDK | Das Relay lädt das SDK einmal pro Version, vor dem ersten Turn des Chats: etwa 370 MB für Claude, 40–50 MB für Cursor | Warte. Der Chat bleibt nutzbar, und deine Nachricht wird zugestellt, wenn die Installation endet. *Installing by another OAR process* (Wird von einem anderen OAR-Prozess installiert) heißt, dass ein anderes Relay oder `oar sdk install` auf demselben SDK-Ordner gerade dabei ist, und dieses Relay wartet darauf |
| Das **Install log** wächst langsam | Eine langsame Leitung | Nichts zu tun, solange es vorangeht: Erst 5 Minuten ohne Fortschritt stoppen die Installation, als Netzwerkfehler, der nach 1, 5 und 15 Minuten erneut versucht wird. Eine Installation dauert höchstens 2 Stunden, wofür das Claude SDK etwa 0,4 Mbit/s braucht. Bei einer langsameren Leitung richte npm auf einen Registry-Mirror näher am Host (`npm config set registry …`), oder führe die Installation aus, während die Leitung schneller ist; `oar sdk install` nutzt dieselben Limits |
| *Install failed* (Installation fehlgeschlagen) mit `No connection to the npm registry. OAR needs it once per SDK version.` | Der Relay-Host konnte die npm-Registry nicht erreichen | Das Relay versucht es nach 1, 5 und 15 Minuten von selbst erneut, und bei seinem nächsten Start. Drück **Retry** (Erneut versuchen), sobald der Host online ist. Die Einstellungen von npm für Registry, Proxy und `cafile` gelten |
| *Install failed* mit `The proxy asks for a login: set it in your npm config (npm config set proxy …).` | Der Proxy will Zugangsdaten, `E407` | Trag den Proxy mit seiner Anmeldung in die npm-Config des Benutzers des Relays ein, `proxy` und `https-proxy`, dann drück **Retry** |
| *Install failed* mit `The disk is full.` | `ENOSPC` | Das Claude Agent SDK braucht etwa 370 MB im SDK-Ordner, plus Platz im Cache von npm. Schaff Platz, oder verschieb den Ordner mit `OAR_SDK_DIR` und starte das Relay neu, dann drück **Retry** |
| *Install failed* mit `npm's cache holds a damaged copy: run npm cache verify, then try again.` | `EINTEGRITY` | Führe `npm cache verify` als Benutzer des Relays auf dem Relay-Host aus, dann drück **Retry** |
| *Install failed* mit `npm installed … without …; check the npm config for omit, os or cpu settings.` | Deine npm-Config lässt das Plattformpaket des Herstellers weg, das das Binary des SDKs enthält: `omit=optional`, oder eine Einstellung `os` oder `cpu` für eine andere Plattform | Prüf mit `npm config get omit`, `npm config get os` und `npm config get cpu`, entferne die Einstellung aus deiner `.npmrc`, dann drück **Retry** |
| `The SDK folder … is a network path; set OAR_SDK_DIR to a local folder.` oder `… is longer than 120 characters` | Beide Grenzen gelten nur auf Windows | Setz `OAR_SDK_DIR` in der Umgebung des Relays auf einen kurzen Ordner auf einer lokalen Festplatte und starte das Relay neu |
| *Not available on this platform* (Auf dieser Plattform nicht verfügbar), oder der Hinweis eines Chats sagt `… is not available on this platform` | Der Hersteller veröffentlicht keinen Build für den Relay-Host. Es wird nicht erneut versucht | Das Cursor SDK hat keinen für Windows auf arm64; keins der beiden SDKs hat einen für Android unter Termux, 32-Bit-ARM oder FreeBSD. Auf Android führst du OAR in einem Debian in Termux aus, das als Linux arm64 zählt. Siehe [Plattformen](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks-platforms) |
| Der Hinweis eines Chats sagt `The worker for this conversation could not be started` und nennt ein SDK, das sich nicht installieren ließ | Das SDK des Providers ließ sich nicht installieren; die Ursache folgt im Hinweis | Behebe sie wie in den Zeilen oben und drück **Retry** in der Zeile des SDKs. Die Nachricht bleibt eingereiht: Wenn dieses **Retry** oder der automatische neue Versuch das SDK installiert, wird sie zugestellt |
| Eine Installation oder ein Update eines SDK scheitert mit `ENOENT` auf einem Relay mit 0.9.26 oder älter, das nach `npm i -g @oar-sh/oar` weitergelaufen ist | <kbd>Neu in 0.9.27</kbd> Das neue Paket liefert die Pins der SDKs unter neuen Namen, und das alte Relay sucht noch die alten | Starte das Relay neu. [Upgrade-Hinweise](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-27) |
| **Reinstall** (Neu installieren) sagt `Reinstall failed: <reason>. <folder> stays in use.`, oder `oar sdk install … --reinstall` endet mit 1 und *the reinstall failed* | <kbd>Neu in 0.9.27</kbd> npm ist gescheitert; das SDK, das installiert war, bleibt in Gebrauch | Behebe die Ursache wie in den Zeilen oben und installiere dann erneut. Vor 0.9.27 wurde der Fehlschlag als bereit gemeldet |
| **Reinstall** auf Windows sagt `The folder … is in use; stop the sessions that use it, then try again.` | Laufende Claude- oder Cursor-Sessions halten Dateien des installierten SDKs offen | Das Relay versucht es etwa 30 Sekunden lang. Warte, bis diese Sessions untätig sind, oder stopp sie mit **☠️ Kill session**, dann drück erneut **Reinstall** |

<a id="turns"></a>

### Ein Turn hängt, schlägt fehl oder startet neu

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Das Banner `CLI is offline` | Kein Worker hat sich gemeldet | [Wenn der Agent nicht erreichbar ist](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#offline) |
| Ein langer Turn geht zurück in die Queue und startet neu | **Max turn duration** (Maximale Turn-Dauer) (standardmäßig 60 Minuten) oder das Inaktivitätsfenster (10 Minuten) ist abgelaufen | Erhöhe oder leere **Max turn duration** in **Settings → General** (Einstellungen → Allgemein). [Wenn ein Turn hängt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck) |
| `System note: the … runtime sent nothing for Ns ...` | Die Stille-Überwachung von Copilot, Cursor oder Grok hat den Turn beendet, <kbd>Neu in 0.9.32</kbd> oder die von Claude, Claude API oder DeepSeek (`relay.claude-turn-stalled`, `relay.claude-api-turn-stalled`, `relay.deepseek-turn-stalled`), etwa nach einer Anfrage, die nie eine Verbindung bekam, als der Rechner aus dem Ruhezustand aufwachte | Schick die Nachricht erneut. Bei Claude geht die Session weiter, auf einem neu gestarteten Claude Code, wenn die Notiz sagt, dass es gestoppt wurde; Nachrichten, mit denen du in diesen Turn nachgesteuert hattest, laufen von selbst, oder sie stehen als gestoppt da, mit **Resend** (Erneut senden), wenn Claude Code den Turn beendet hat, aber noch Hintergrund-Tasks der Session laufen. [Wenn ein Turn hängt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck) |
| `Relay timeout after 5 attempts` oder `Relay recovery limit reached` | Der Turn wurde neu eingereiht, bis die Versuche aufgebraucht waren | [Wenn ein Turn fehlschlägt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#failed) |
| Eine Konversation scheint festzustecken; **Stop** tut nichts | Der Worker hängt. <kbd>Neu in 0.9.32</kbd> Bei Claude, Claude API und DeepSeek stoppt das Relay Claude Code selbst, eine Minute nach einem **Stop**, den Claude Code ignoriert hat | **☠️ Kill session**, dann schick die Nachricht erneut. [Kill session](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#kill) |
| Nachrichten bleiben ausstehend | Ein Neustart ist eingereiht und hält neue Nachrichten zurück, oder ein anderes Relay nutzt die Datenbank | [Der Neustart wartet](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#queued), [Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock) |
| Neue Nachrichten bleiben eingereiht, und ein Banner sagt *Relay restart queued — waiting for N sessions* | Ein Neustart ist eingereiht und wartet auf die laufenden Turns der Sessions, die er nennt; bis dahin wird keine Nachricht an eine Session übergeben | Warte, oder drück **Restart now** (Jetzt neu starten) oder **Cancel restart** (Neustart abbrechen) im Banner. Nach **Ask after a queued relay restart has waited** (Nachfragen, nachdem ein eingereihter Relay-Neustart gewartet hat) (standardmäßig 30 Minuten) fragt das Banner, statt weiter zu warten. [Der Neustart wartet](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#queued) |
| Nachrichten an eine Konversation bleiben nach einem Neustart des Relays eingereiht | Ihr Worker hat sich noch nicht wieder verbunden. Er versucht es von selbst erneut, höchstens 8 Sekunden auseinander, und seit 0.9.13 auch, wenn sein Verbindungsaufbau hängt | Ihr `worker-<session>.log` hat pro fehlgeschlagenem Versuch eine Zeile `worker ws disconnected` (die ersten drei, dann eine pro Minute), die sagt, warum. **☠️ Kill session** startet einen neuen Worker. [Wenn der Agent nicht erreichbar ist](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#offline) |
| Nach einem Neustart des Relays hat eine Session mitten im Turn aufgehört und nichts mehr getan | Ihr Turn konnte nicht erneut laufen: Der Agent hatte die Nachricht schon übernommen | Schick ein kurzes „carry on“, oder schalte **After a relay restart, tell interrupted sessions to carry on** (Nach einem Relay-Neustart unterbrochene Sessions weitermachen lassen) in **Settings → Relays** (Einstellungen → Relays) ein. Eine Zeile **relay**, die sagt, dass das Relay neu gestartet ist, ist diese Notiz. [Einer unterbrochenen Session sagen, dass sie weitermachen soll](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#carry-on) |
| Ein Senden schlägt fehl mit *This conversation's model "…" is no longer available. Choose a model and send again.* | Das Senden nannte kein Modell, und das Copilot-Modell, auf das die Konversation eingestellt war, ist aus dem Katalog verschwunden. Seit 0.9.13 wechselt das Relay nicht mehr von selbst auf ein anderes Modell | Wähl im Eingabebereich ein Modell und sende erneut. [Modelle und Reasoning](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29) |
| Ein geplanter Turn oder einer aus einem Relay-Ereignis schlägt fehl mit *This conversation has no model of its own, so this turn did not run. Choose a model in ⚙ and send the message again.* | <kbd>Neu in 0.9.43</kbd> Die Nachricht nannte kein Modell, und weder der Chat noch seine früheren Nachrichten haben eins. Copilot-Chats von vor 0.9.43 können solche Chats sein | Öffne den Chat, wähl in ⚙ sein Modell und sende erneut. [Upgrade-Hinweise zu 0.9.43](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-43) |
| Ein Skript oder Agent bekommt `MODEL_REQUIRED`, wenn er einen Chat startet | <kbd>Neu in 0.9.43</kbd> Ein neuer Chat startet nur auf einem Modell, das er nennt | Nenn eines der Modelle, die die Ablehnung listet. [Wenn ein Agent eine Session startet](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#agents) |
| **Restart web relay** oder **Empty queue** (Queue leeren) zeigt einen Fehler | Das Relay hat die Anfrage abgewiesen und nennt den Grund, oder es hat nicht geantwortet | [Restart web relay](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart), [Empty queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#empty) |
| Eine für das Relay gesetzte Variable wirkt nicht auf die Agents | Unter tmux erreicht sie nur eine feste Liste von Variablen | [Welche Variablen die Agents erreichen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers) |
| Ein Chat sagt *⚠️ The relay could not stop this chat's old worker (pid …)* | <kbd>Neu in 0.9.27</kbd> Nach einem Update konnte das Relay den alten Worker dreimal nicht stoppen | Stopp diesen Prozess von Hand. [Wenn der alte Worker nicht stoppt](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle-stuck) |
| Eine Antwort hat mit einer Notiz *Paused* (Pausiert) aufgehört | Ein Nutzungslimit | [Wenn ein Nutzungslimit erreicht ist](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) |
| Ein Hintergrund-Agent oder eine Shell hat von selbst aufgehört | Er hat den **Background task timeout** (Timeout für Hintergrund-Tasks) erreicht (standardmäßig 4 Stunden) | [Timeout für Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) |
| Eine Task-Zeile zeigt in Bernstein `no output for N min` | Der Befehl hat länger als **Mark a background task as quiet after** (Hintergrund-Task als still markieren nach) (standardmäßig 10 Minuten) nichts geschrieben | Öffne seine Konsole, um die letzten Zeilen zu sehen. Manche Schritte sind lange still; erhöhe die Einstellung, oder stoppe den Task mit **Stop**, wenn er hängt. [Stille Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#quiet) |
| Die Konsole eines Befehls sagt *This session did not report an output file for this task.* | Eine Session, deren Agent vor dem Update auf 0.9.12 gestartet ist, oder eine Shell ohne **Stop** auf Copilot | Im zweiten Fall **☠️ Kill session** auf einer untätigen Session; die nächsten Befehle haben eine Konsole. [Nach Provider](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#by-provider) |
| Eine Konsole sagt *This task's output is no longer available.* | Der Task ist vor mehr als einer Stunde zu Ende gegangen, oder er lief vor dem Update auf 0.9.13, und das Relay hat seitdem neu gestartet | [Abgeschlossene Befehle](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#finished), [Nach einem Neustart des Relays](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#restart) |
| Eine Konsole endet bei *Output stops here: this command pipes into tail* | Ein Befehl, der in `tail` geleitet wird, schreibt nichts, bis er endet; die Ausgabe kommt dann | Um einen solchen Lauf live zu verfolgen, lass ihn in eine Datei loggen (`> run.log 2>&1`) und verfolge diese Datei. [Befehle, die in tail geleitet werden](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#tail) |
| Nach einem Neustart des Relays sagt eine Konsole, dass sie auf ihren Worker wartet, ohne **Stop** | Das Relay hat die Ausgabe des Befehls behalten, aber nur sein Worker kann sagen, ob er noch läuft | Warte ein paar Sekunden. Ein Befehl, dessen Worker nicht zurückgekommen ist, wird nach etwa anderthalb Minuten als beendet markiert. [Nach einem Neustart des Relays](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#restart) |
| Der Wechsel zurück zu einer langen Konversation bringt nicht alle älteren Nachrichten zurück, die du geladen hattest | Nur **Messages kept per conversation for switching back** (Pro Konversation behaltene Nachrichten fürs Zurückwechseln) (standardmäßig 200) bleiben um deine Stelle herum erhalten, für die letzten acht Konversationen | Erhöhe den Wert in **Settings → General**. [Neu laden, wechseln, drehen](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#position) |
| Eine Konversation lässt sich nicht löschen oder archivieren | Ein Turn oder ein Hintergrund-Task läuft noch | [Löschen](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#delete) |
| *Couldn't stop this conversation's session, so it was not archived* oder *… so nothing was deleted* | Ein Prozess des Workers der Konversation lief noch, nachdem das Relay ihn gestoppt hatte. <kbd>Neu in 0.9.26</kbd> Ein Worker, der schon beendet ist, löst das nicht mehr aus | Versuch es gleich noch einmal; scheitert es weiter, beende diesen Prozess selbst. [Wenn die Session nicht stoppt](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#stop-failed) |
| Eine fehlgeschlagene Antwort zeigt einen Button | Das Relay kennt die Lösung | [Buttons an einer fehlgeschlagenen Antwort](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#failed-buttons) |
| Das Relay hat angehalten oder neu gestartet, und sein Log sagt *JavaScript heap out of memory* | <kbd>Neu in 0.9.19</kbd> Der Speicher des Relays hat sein Heap-Limit erreicht | Das Relay startet von selbst wieder. [Das Relay hatte keinen Speicher mehr](#out-of-memory) |

<a id="questions"></a>

### Fragen und Freigaben

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Der Agent wartet, und nichts passiert | Eine Rückfrage- oder Freigabekarte ist offen, vielleicht auf einem anderen Gerät. Ein Turn, der auf eine Karte wartet, gilt nie als hängend | Beantworte die Karte oder drück **Stop**. [Während eine Karte offen ist](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#waiting) |
| Eine Freigabekarte nimmt deine getippte Antwort nicht an | Getippter Text ist kein Weg, Ja zu sagen | Nutze **Allow** (Erlauben) oder **Deny** (Ablehnen). [Freigabekarten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals) |
| Die Karte ist verschwunden, und der Agent hat weitergemacht | Niemand hat in 8 Stunden geantwortet, oder **Stop** hat sie geschlossen | [Während eine Karte offen ist](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#waiting) |
| Der Senden-Button lautet [**Queue**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#held) (Einreihen) | Eine Karte ist offen; die Nachricht geht hinein, nachdem du geantwortet hast | [Während eine Karte offen ist](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#waiting) |
| `You are offline. Answer queued` | Keine Verbindung, als du geantwortet hast | [Von woanders antworten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#elsewhere) |
| Eine Claude-Session wartet auf einen **Safety check** (Sicherheitsprüfung) für eine Datei wie `.bashrc`, `.npmrc` oder eine unter `.git/` oder `.claude/`, sogar in *autopilot* | <kbd>Neu in 0.9.27</kbd> Claude Code markiert die Datei als sensibel, und nur du genehmigst eine solche Änderung, einmal | Prüf die Datei und die Änderung, dann **Allow once** (Einmal erlauben) oder **Deny**. Eine Änderung mit mehr als 8.000 Zeichen wird ohne Karte abgelehnt. [Änderungen an sensiblen Dateien](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#sensitive-files) |
| Ein Grok-Agent stellt eine Frage, und keine Karte erscheint | Grok hat keine [Karten](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29#by-provider) | Antworte im Eingabebereich. [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#troubleshooting) |
| In einer Benachrichtigung fehlt ein Antwort-Button | Die Frage hat keine Auswahlmöglichkeiten, oder sie sind zu lang | [Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#troubleshooting) |

<a id="together"></a>

### Agents, die mit anderen Sessions und Relays arbeiten

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Der Agent hat kein [Tool für Sessions](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#setup) oder meldet `REMOTE_RELAY_SESSION_LIMIT`, `REMOTE_RELAY_NESTED_SESSION` oder `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | Der Schalter ist aus, oder ein Limit greift | [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#troubleshooting) |
| `REMOTE_RELAY_LOCKED` | Du hast das Relay in dieser Konversation nicht erwähnt | [Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#troubleshooting) |
| Ein Relay zeigt **Offline** oder **Token not accepted** (Token nicht akzeptiert) | Das andere Relay ist aus, sein Token hat sich geändert, oder <kbd>Neu in 0.9.27</kbd> es nimmt den Key nicht mehr an, den es diesem Relay gegeben hat | [Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#troubleshooting) |
| Die Zeile eines gekoppelten Relays sagt **Legacy token** (Altes Token), **Old version** (Alte Version) oder **Re-add from link**, oder ein Prompt zeigt **claimed** (nicht verifiziert) | <kbd>Neu in 0.9.27</kbd> Jenes Relay hat hier keinen bestätigten Key, oder es lehnt den dieses Relays ab | Aktualisiere beide auf 0.9.27 oder neuer und nutze **Re-pair** (Neu koppeln). [Eigene Keys](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#keys) |
| Das `answer_question` eines Agents wird abgelehnt | <kbd>Neu in 0.9.27</kbd> Nur du beantwortest Fragen | Beantworte sie in ihrer Session oder in der Inbox. [Was Agents dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens) |
| Die Agents eines anderen Relays können hier keine Prompts senden (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** (Prompts von Agents anderer Relays annehmen) ist aus | [Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#troubleshooting) |
| Das Beobachten einer Session auf einem gekoppelten Relay sagt, dass es ein Update braucht | Das andere Relay läuft mit einem älteren OAR | [Sessions auf einem gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#paired) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | Der Agent hat ein Modell genannt, das das Ziel-Relay für den Provider nicht listet, zum Beispiel `gpt-5-4` für `gpt-5.4` | Die Antwort nennt die ähnlichen Treffer und die gültigen IDs. [Welche Modelle akzeptiert werden](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#models) |
| Ein beobachtender Agent wird nicht mehr geweckt, wenn ein Shell-Befehl endet | Seit 0.9.13 lassen die Standard-Ereignisse Shell-Befehle weg, die gut geendet haben; Fehler wecken ihn weiterhin | Abonniere mit `task_finished` in `events`. [Die Standard-Ereignisse](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#default-events) |
| Zusammenarbeitende Agents halten zu oft an einer Karte **Loop guard** (Schleifenschutz) an, oder gar nicht | Der [Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard) fragt nach 30 Prompts ohne eine Nachricht von dir | <kbd>Neu in 0.9.28</kbd> Ändere die Zahl unter **Settings → Relays → Agent sessions → Loop guard** (Einstellungen → Relays → Agent-Sessions → Schleifenschutz), oder antworte **Allow for this session** (Für diese Session erlauben); **Revoke** (Widerrufen) dort macht das rückgängig |
| Ein beobachtender Agent bekommt ein Ereignis `late_reply` statt eines `turn_end` | <kbd>Neu in 0.9.28</kbd> Er hat diese Session gepromptet, ohne auf die Antwort zu warten, oder sein Warten ist abgelaufen | Nichts: Die verspätete Antwort trägt die ganze Antwort. [Verspätete Antworten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#late-replies) |
| Jeder andere Code `REMOTE_…` | | [Fehler](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#errors) |

<a id="files"></a>

### Dateien, Previews und Teilen

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| *File not found* (Datei nicht gefunden) beim Klick auf einen Pfad in einer Antwort | Ein absoluter Pfad außerhalb des Workspace wird als Workspace-Pfad gelesen | [Wohin ein Link in einer Antwort führt](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29#links), [Was der Viewer öffnen kann](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29#access) |
| Ein Dateilink schlägt fehl, oder eine Datei öffnet sich nicht | Die Datei liegt außerhalb dessen, was der Viewer lesen darf | [Was der Viewer öffnen kann](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29#access) |
| Ein aus der Seite kopierter Dateilink funktioniert nicht mehr | <kbd>Neu in 0.9.27</kbd> Eine Datei nach Pfad öffnet sich mit einer Dateiberechtigung, die 10 Minuten gilt, nur in diesem Browser | Öffne sie erneut aus der Seite. [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions) |
| Ein Ordner im Dateibrowser öffnet sich leer | Das Relay kann ihn nicht lesen | [Grenzen](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#limits) |
| Der Agent soll committen, rückgängig machen oder pushen, aber **Git changes** (Git-Änderungen) hat keinen Button | Diese Ansicht zeigt nur Änderungen | [Was es nicht tut](https://github.com/oar-sh/oar/wiki/Git-%C3%84nderungen-%28DE%29#limits) |
| Ein [Preview](https://github.com/oar-sh/oar/wiki/preview-%28DE%29)-Link öffnet sich nicht, zeigt `No such preview` oder `Preview upstream unreachable`, oder die Seite ist leer | Die Lane ist aus, der Dev-Server ist gestoppt, oder die App schreibt absolute Pfade | [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#troubleshooting) |
| `Preview lane is disabled` oder `Preview lane failed its startup checks` | Die Lane ist aus, oder eine Prüfung ist fehlgeschlagen | [Wenn die Lane nicht starten will](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#interlocks) |
| `Too many live previews (max 8, set in Settings → Previews)` oder `No new previews` | Das Limit, oder ein Limit von 0 | [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#troubleshooting) |
| Ein geteilter Link verlangt vom Betrachter eine Anmeldung, zeigt einen alten Stand oder lässt sich von niemand anderem öffnen | Cloudflare Access, eine Cache-Regel oder ein Relay, das nur auf diesem Rechner lauscht | [Das Relay erreichen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#reach) |
| Ein geteilter Link antwortet `404` | Das Teilen wurde beendet, der Link erneuert oder die Konversation gelöscht | **Settings → Sharing** (Einstellungen → Teilen) listet die Links, die funktionieren. [Deine geteilten Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#manage) |
| Ein Pfad erscheint noch in einer geteilten Ansicht | Ein relativer Pfad oder einer in einem Bild | [Pfade und Dateinamen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#paths) |
| Eine Preview erscheint in **Settings → Previews** (Einstellungen → Previews) als nicht ausgeliefert | Das Relay konnte sie bei seinem Start nicht prüfen | Sie wird alle 15 Sekunden erneut geprüft. [Previews nach einem Neustart](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#restart) |

<a id="devices"></a>

### Benachrichtigungen und die installierte App

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| Der Schalter für Benachrichtigungen ist ausgegraut | Die Seite läuft nicht über HTTPS oder `localhost` | [Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#troubleshooting) |
| Benachrichtigungen haben aufgehört oder kommen nur auf einem Gerät an | Im Browser blockiert, Gerät deaktiviert, oder ein anderes Gerät hat OAR im Vordergrund offen | [Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#troubleshooting) |
| Der Browser bietet keine Installation an | Das Relay läuft nicht über HTTPS oder `localhost` | [Was es braucht](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#needs) |
| Die App zeigt **Enter your access token to connect** (Gib dein Zugriffstoken ein, um dich zu verbinden) | Keine gültige Anmeldung in der App | [In der App anmelden](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#sign-in) |
| **Suspend host** (Host in den Ruhezustand versetzen) fehlt oder tut nichts | Seine Einstellung ist aus, das Relay läuft nicht unter Windows, oder es läuft noch etwas | [Den Host in den Ruhezustand versetzen](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29#troubleshooting) |

<a id="updates"></a>

### Updates

| Was du siehst | Übliche Ursache | Lösung |
|---|---|---|
| **Update** fehlt, oder die Prüfung findet nichts | Ein git-Checkout, eine ausgeblendete Version, oder keine neuere Version bekannt | [Wenn es nicht funktioniert](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#troubleshooting) |
| **Check for updates** (Nach Updates suchen) ist ausgegraut | `OAR_NO_UPDATE_CHECK` ist beim Relay gesetzt | [Wenn es nicht funktioniert](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#troubleshooting) |
| `oar update` endet mit 1 und `Could not fetch …` oder verweist auf `--to` | Das Manifest lässt sich nicht abrufen, oder die Prüfung ist abgeschaltet | `oar update --to X.Y.Z` funktioniert weiterhin. [Wenn es nicht funktioniert](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#troubleshooting) |
| `oar update --to=0.9.2` installiert das neueste Release | `--to=` wird ignoriert | Schreib `--to 0.9.2` mit Leerzeichen. [`oar update`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#update) |
| Ein Update schlägt mit `EACCES` fehl | npm kann nicht in den Ordner des Pakets schreiben | [Wenn es nicht funktioniert](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#troubleshooting) |
| Nach einem Update läuft noch die alte Version | Der Neustart wartet auf laufende Turns, oder das Update wurde nicht angewendet | [Der Neustart wartet](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#queued), [Wenn es nicht funktioniert](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#troubleshooting) |
| Die installierte App zeigt eine alte Seite | Sie wechselt beim Start auf die neue Version | [Updates](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#updates) |
| Nach dem Update auf 0.9.27 bittet ein Banner, das Relay einmal zu stoppen und zu starten | <kbd>Neu in 0.9.27</kbd> Ein Relay ohne den systemd-Dienst läuft noch unter einem Prozess, der das alte Token in seiner Befehlszeile hat | `oar stop`, dann `oar start`; auf Windows kannst du dich auch ab- und wieder anmelden. Siehe [Upgrade-Hinweise](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-27) |
| Nach der Rückkehr zu 0.9.26 oder früher antwortet das Relay mit `401` | Diese Version liest ihr Token aus `config.json`, die keins enthält | Führ dort `oar setup --new-token` aus. [Zurück zu 0.9.26](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-26) |
| Nach der Rückkehr zu 0.9.26 oder früher zeigen gekoppelte Relays *unauthorized* (nicht autorisiert) | Diese Version kann keine Keys nutzen, und diese hier hat ihre Kopplungen so gespeichert, dass die ältere einen Platzhalter statt ihres Relay-Tokens schickt | Entferne jedes gekoppelte Relay unter **Settings → Relays** und kopple es neu. Entferne sie, bevor du zurückgehst. [Zurück zu 0.9.26](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-26) |
| **Settings → Features** (Einstellungen → Funktionen) sagt *Failed to load feature flags from the relay.*, oder eine Änderung an **Copilot engine** (Copilot-Engine) sagt *Failed to update Copilot settings* | <kbd>Neu in 0.9.28</kbd> Die Seite wurde vor dem Update geladen; beides gibt es nicht mehr | Lade die Seite neu. [Upgrade-Hinweise für 0.9.28](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-28) |
| Nach dem Update auf 0.9.28 läuft eine eingereihte Nachricht nie | <kbd>Neu in 0.9.28</kbd> Eine frühere Version hat sie während eines Session-Neustarts geparkt, und nichts gibt sie frei | Brich sie in der Konversation ab und schick sie erneut. [Upgrade-Hinweise für 0.9.28](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-28) |
| **ℹ️ About OAR** sagt *Workers: N, M on an older build* (Worker: N, M auf einem älteren Build) | <kbd>Neu in 0.9.21</kbd> Eine Weile normal: Das Relay ersetzt sie, sobald ihre Sessions untätig sind, meist etwa 10 Minuten nach dem letzten Turn; <kbd>Neu in 0.9.48</kbd> die einer beschäftigten Session ein paar Sekunden nach dem Ende eines Turns | Nichts zu tun. Eine Zahl, die viel länger bleibt: [Worker nach einem Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle) |

<a id="storage-hold"></a>

## Relay pausiert <kbd>Neu in 0.9.46</kbd>

Ist die Platte mit der Datenbank des Relays fast voll (unter 512 MB frei) oder
scheitert ein Schreibvorgang in die Datenbank, weil die Platte voll ist oder
nicht beschrieben werden kann (`SQLITE_FULL`, `SQLITE_IOERR`,
`SQLITE_CANTOPEN`), geht das Relay in die Speicherpause, statt Schreibvorgänge
einzeln scheitern zu lassen oder in einer Absturzschleife zu landen. Jede
Seite zeigt einen roten Balken: *Relay on hold: <cause>. Nothing new is
accepted; reading works.* (Relay pausiert: <Ursache>. Nichts Neues wird
angenommen; Lesen funktioniert.)

<a href="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/storage-hold-bar.png?v=0.9.46"><img src="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46" alt="OAR mit einer offenen Unterhaltung und dem roten Balken oben quer: Relay on hold: the disk with the database has 300 MB free. Nothing new is accepted; reading works. Mit dem Knopf Check now and resume"></picture></a>

- **Was es bedeutet.** Neue Prompts, neue Sessions, Uploads, Zeitpläne,
  Pipeline-Läufe und `send`, `create_session`, `ask` und `subscribe` von
  Agents werden abgelehnt (HTTP 503 `RELAY_STORAGE_HOLD`); die Queue gibt
  nichts heraus. Lesen funktioniert: Konversationen, die Inbox, `/api/status`,
  `oar status`. Offene Karten lassen sich beantworten, und Turns, die schon
  liefen, laufen weiter. Nichts schlägt fehl oder wird doppelt gesendet: Was
  gewartet hat, wird aufgenommen, wenn das Relay weiterläuft. Eine
  Push-Benachrichtigung sagt, dass das Relay pausiert (höchstens eine alle 15
  Minuten), und eine, dass es weiterläuft.
- **Platz schaffen.** Mach Platz auf der Platte des Datenordners: alte eigene
  Dateien, Backups, die du nicht mehr brauchst (behalte das neueste), große
  Uploads. Die temporären Dateien von SQLite liegen in `tmp/` im Datenordner,
  nicht im Temp-Ordner des Systems, sodass ein voller oder kleiner Temp-Ordner
  des Systems keine Pause auslöst und nur diese Platte Platz braucht. Siehe
  [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29).
- **Fortsetzen.** Das Relay prüft alle 30 Sekunden selbst und läuft nach zwei
  gelungenen Testschreibvorgängen hintereinander weiter, sobald mindestens 1 GB
  frei ist. **Check now and resume** (Jetzt prüfen und fortsetzen) im roten
  Balken macht sofort einen Testschreibvorgang und setzt fort, wenn er gelingt;
  sonst sagt es, warum (etwa wie viel Platz frei ist). Ein kurzer grüner
  Hinweis *Relay resumed* (Relay wieder aufgenommen) folgt.
- **Agents.** `relay_info` und `list_relays` zeigen `storageHold` für ein
  Relay, und ein Agent, der das Ereignis `storage_hold` abonniert hat, erfährt,
  wenn das Relay pausiert und wenn es weiterläuft (bei einem gekoppelten Relay
  sofort; beim pausierten Relay selbst, wenn es weiterläuft).

<a id="another-oar"></a>

## Ein anderes oar auf diesem Rechner <kbd>Neu in 0.9.46</kbd>

Ein `oar` aus einer älteren Installation (ein globales `npm install -g` einer
früheren Version, ein alter Checkout, ein `oar.cmd` unter Windows, das `PATH`
zuerst findet) lässt sich auf einem Rechner, dessen Relay eine neuere Version
fährt, noch aufrufen. Seit 0.9.46 prüft ein `oar` zuerst seine Version und
sagt *CLI_VERSION_MISMATCH* mit dem Pfad des `oar`, das lief; ältere prüfen
nicht, und ein sehr altes startet bei jedem Befehl, den es nicht kennt, ein
Relay, `oar status` eingeschlossen.

1. Finde jedes `oar` im `PATH`: `which -a oar` (Linux, macOS, WSL) oder
   `where oar` (Windows). `oar --version` von jedem oder der Pfad in der Zeile
   *CLI_VERSION_MISMATCH* unterscheidet sie.
2. Behalte das, das mit dem Relay kam, und entferne das alte globale:
   `npm uninstall -g @oar-sh/oar` mit dem Node.js jener Installation (sein
   `npm` liegt neben dem alten `oar`), oder nimm den Link des alten Checkouts
   aus dem `PATH`. Führ nicht das alte `oar uninstall` aus: Es würde den
   Autostart des Relays entfernen, das du behältst.
3. Führ `oar status` mit dem verbliebenen aus: Es zeigt seine Version neben
   der des Relays.

Ein neueres `oar` neben einem älteren laufenden Relay ist der normale Zustand
direkt nach `npm install -g`: `oar restart` (oder `oar update`) bringt das
Relay auf die neue Version.

<a id="restore-backup"></a>

## Ein Datenbank-Backup wiederherstellen <kbd>Neu in 0.9.20</kbd>

Die [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup) des Relays liegen in
`backups/` im Zustandsordner, in `server/backups/` in einem Git-Checkout oder
in `dbBackups.dir`; `oar doctor` listet sie auf. Jedes ist nach der Version
benannt, die auf den Daten lief, also der, zu der du zurückkehrst. Ein Backup
`pre-update-from-unknown` enthält die Daten der Version vor der in seinem Namen.

1. Stoppe das Relay vollständig: `oar stop`, und den systemd-Dienst oder den
   Autostart, damit nichts es wieder startet.
2. Verschieb die aktiven Datenbankdateien aus dem Datenordner in einen eigenen
   Ordner: `oar.db`, `oar.db-wal`, `oar.db-shm`, `copilot.db`, `copilot.db-wal`
   und `copilot.db-shm`, welche davon da sind.
3. Kopier das Backup in den Datenordner, unter dem Namen, auf dem die Version
   läuft, die du startest: `copilot.db` für eine Version vor 0.9.20; für 0.9.20
   und neuer der Name, auf dem das Relay lief und den `oar doctor` gezeigt hat.
   Das Backup ist eine einzige Datei: Keine `-wal` oder `-shm` gehört dazu.
4. Starte die Version, von der die Daten stammen: Installiere sie bei Bedarf
   zuerst, mit `oar update --to <version>` oder diesem Commit in einem
   Git-Checkout, dann `oar start`.

<kbd>Neu in 0.9.27</kbd> Eine wiederhergestellte Datenbank enthält eine ältere Kopie des
Hashs des Relay-Tokens. Wurde das Token nach dem Backup mit
`oar setup --new-token` ersetzt oder außerhalb von OAR geändert, zeigt der
nächste Start *The relay token was changed outside OAR*: Nach einer
Wiederherstellung, die du selbst gemacht hast, ist das zu erwarten, also
schließ es. Es gilt das Token in `relay-secrets.json`.

Die wiederhergestellte Datenbank nennt die alte Version als die letzte, die auf
ihr lief, daher sichert ein späterer Start einer neueren Version sie vor seinen
Migrationen erneut. Öffne ein Backup nur lesend
(`sqlite3 'file:<backup>?immutable=1'`): Es zum Schreiben zu öffnen, legt
`-wal`- und `-shm`-Dateien daneben an und kann es verändern.

<a id="out-of-memory"></a>

## Das Relay hatte keinen Speicher mehr <kbd>Neu in 0.9.19</kbd>

Das Relay startet mit einem festen Heap-Limit: 60 % des RAM des Rechners, in Schritten von 64 MB, mindestens 2.048 MB und höchstens 8.192 MB, und nie unter dem eigenen Standard von Node.js, aber nie über dem vorhandenen Speicher. In einem Container mit Speicherlimit zählt dieses Limit statt des RAM. Auf einem Rechner mit 4 GB sind das etwa 2,3 GB. Jeder Start schreibt das Limit und seine Herkunft ins Log:

```text
[relay] heap limit 2368 MB (default: 60% of 3.9 GB RAM)
```

Beim Start und alle 10 Minuten bekommt das Log eine Zeile wie `[relay] memory rss=812 heapUsed=640 heapLimit=2560`, und eine zusätzliche Zeile `[relay] memory high: …`, wenn der belegte Heap 80 % des Limits überschreitet. <kbd>Neu in 0.9.43</kbd> Die Zeile nennt zusätzlich den externen und den Array-Buffer-Speicher, den freien und gesamten Speicher des Rechners, die längste Verzögerung der Event-Loop und unter Windows die Commit-Ladung; solange diese über 90 % ihres Limits liegt, kommt die Zeile jede Minute.

Hat das Relay keinen Speicher mehr, startet es von selbst wieder, wie nach jedem Absturz: bis zu 2-mal hintereinander, und der 3. Absturz in Folge beendet es mit Exit-Code 1, worauf der systemd-Dienst unter Linux es wieder startet. Ein Lauf von 10 Minuten oder mehr setzt die Zählung zurück. <kbd>Neu in 0.9.20</kbd> Der Dienst startet es nach 2 Sekunden, dann mit längeren Wartezeiten bis zu 5 Minuten, und gibt nie auf (systemd vor 254: alle 10 Sekunden); siehe [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux). Vor 0.9.19 blieb ein Relay, dem der Speicher ausging, gestoppt. Nach einem Update von einer früheren Version wirken das Heap-Limit und dieser Neustart erst, wenn `oar` selbst einmal gestoppt und wieder gestartet wurde ([Upgrade-Hinweise für 0.9.19](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-19)).

Um das Limit selbst zu setzen, trag `heapLimitMb` (ganze MB, mindestens 512) in [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29#memory) ein und starte das Relay neu. Ein `--max-old-space-size` in `NODE_OPTIONS` oder auf der `node`-Befehlszeile, die `server.js` startet, hat Vorrang vor `heapLimitMb`. Anders als `heapLimitMb` geht ein in einer Shell gesetztes `NODE_OPTIONS` verloren, wenn etwas anderes das Relay neu startet.

<a id="heap-snapshot"></a>

### Der Heap-Snapshot

Nähert sich der Heap seinem Limit, schreibt Node.js einen Heap-Snapshot (`Heap.<date>.<time>.<pid>.….heapsnapshot`) in den Ordner `diagnostics` im Datenordner des Relays ([Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#contents)). Das Relay legt den Ordner an und schreibt beim Start seinen Pfad ins Log; unter Linux und macOS kannst nur du ihn öffnen.

- **Datenträger:** Ein Snapshot ist etwa so groß wie der belegte Heap, also bis zum Limit groß. Hat das Laufwerk des Datenordners weniger als das Doppelte des Heap-Limits frei, startet das Relay ohne Snapshot und schreibt ins Log, warum.
- **Speicher:** Das Schreiben kann bis zu etwa das Doppelte des belegten Heaps brauchen, und das Relay antwortet währenddessen nicht. Auf einem kleinen Rechner kann das Schreiben scheitern oder dazu führen, dass der Prozess beendet wird; das Relay endet dann so, wie es ohne Snapshot geendet hätte.
- **Lesen:** Kopier ihn vom Rechner, öffne ihn in Chrome DevTools unter **Memory** → **Load** (Speicher → Laden) und sortier nach *Retained size* (beibehaltene Größe), um zu sehen, was den Speicher belegt. Ein Snapshot aus einem früheren, gesunden Lauf zeigt, was gewachsen ist.

> [!WARNING]
> **Ein Snapshot enthält deine Geheimnisse**
>
> Ein Heap-Snapshot enthält alles, was im Speicher des Relays war, auch das Zugriffstoken und die API-Keys der Provider. Teile nie einen unverändert, und lösch ihn, sobald er gelesen ist: Das Relay löscht Snapshots nie.

<a id="report"></a>

## Ein Problem melden

Wenn nichts von oben hilft, eröffne ein Issue unter
[github.com/oar-sh/oar/issues](https://github.com/oar-sh/oar/issues). Gib an:

- die Ausgabe von `oar --version`;
- die Ausgabe von `oar doctor` und von `oar status`;
- was du getan hast, was du erwartet hast und was passiert ist, mit der
  genauen Meldung;
- die relevanten Zeilen des Logs, das zum Problem passt ([Logs](#logs)), nicht
  die ganze Datei.

> [!WARNING]
> **Entferne zuerst Geheimnisse**
>
> Bevor du etwas postest, entferne Zugriffstokens (auch den Teil `?token=` einer
> Adresse), API-Keys und Tunnel-Tokens, und ersetze persönliche Pfade, Hostnamen
> und Kontonamen. Das Issue ist öffentlich.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/troubleshooting/">oar.sh/de/docs/troubleshooting/</a>. Änderungen hier werden überschrieben.</sub>
