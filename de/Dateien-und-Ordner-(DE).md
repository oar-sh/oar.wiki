<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Files-and-folders) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR legt alles, was ihm gehört, in einem Ordner ab, dem Zustandsordner: die
Config-Datei, die Datenbank mit deinen Konversationen, die Logs und die
[hochgeladenen Dateien](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#attachments). Diese Seite
sagt, wo dieser Ordner liegt, was darin ist, welche Teile du löschen kannst,
welche Geheimnisse enthalten und was das Relay von selbst entfernt. Manche
Daten liegen gar nicht im Zustandsordner: Jeder Provider hält seine eigenen
Session-Daten und Anmeldungen in eigenen Ordnern.

<a id="state-folder"></a>

## Der Zustandsordner

| Installation | Zustandsordner |
|---|---|
| Installer oder `npm install -g`, macOS, Linux und WSL | `~/.oar` |
| Installer oder `npm install -g`, Windows | `%APPDATA%\oar` |
| Globale Installation mit gesetztem `OAR_STATE_ROOT` | der Ordner, den sie nennt |
| Git-Checkout | im Checkout: `server/config.json`, `server/data/`, `server/uploads/`, `server/logs/`, <kbd>Neu in 0.9.20</kbd> `server/backups/` |

`npm install -g` und `oar update` ersetzen das Paket, fassen den
Zustandsordner aber nie an. `OAR_STATE_ROOT` muss in jeder Shell gesetzt sein,
in der du `oar` ausführst, sonst sucht der Befehl im Standardordner; siehe
[Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29). [`oar doctor`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#doctor)
gibt die verwendeten Pfade aus: den Zustandsordner, die Config-Datei, die
Datenbank und ihre Größe, und <kbd>Neu in 0.9.20</kbd> den Backup-Ordner mit den Backups
darin. Dieselben Pfade stehen für jede Installationsart
unter [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#files).

Drei Umgebungsvariablen verschieben einzelne Teile: `COPILOT_WEB_RELAY_CONFIG`
die Config-Datei, `COPILOT_WEB_RELAY_DATA_DIR` den Datenordner (Datenbank,
Lock und Uploads) und `COPILOT_WEB_RELAY_LOG_DIR` den Log-Ordner. <kbd>Neu in 0.9.24</kbd>
`OAR_SDK_DIR` verschiebt den [Ordner der Agent-SDKs](#sdks). In
`config.json` verschiebt der Key `dataDir` den Datenordner ebenfalls; die
Umgebungsvariable hat Vorrang. Ein relatives `dataDir` gilt ab dem Ordner von
`config.json`.

<kbd>Neu in 0.9.14</kbd> Auch Uploads folgen dem Datenordner: `<dataDir>/uploads`.
Uploads, die frühere Versionen in `server/uploads` hinterlassen haben oder die
eine Migration in `uploads/` des Zustandsordners kopiert hat, werden weiter an
Ort und Stelle gelesen.

<kbd>Neu in 0.9.14</kbd> Das Relay einer globalen Installation läuft auf dem Datenordner
des Zustandsordners, egal, wie es gestartet wird: `oar start`, der
Linux-Dienst, beide Windows-Autostart-Modi und vor 0.9.28 ein einfaches
`gh copilot` mit OARs Extension. Aus einem `dataDir` in `config.json`, das ein früheres
Autostart-Relay genutzt hat, wird einmal kopiert; der Ordner selbst bleibt, wie er ist.

> [!WARNING]
> **Vor 0.9.14: Windows-Autostart und gh copilot**
>
> Bis 0.9.13 setzten die zwei Windows-Autostart-Einträge und das Relay, das ein
> einfaches `gh copilot` startete, nur die Config-Datei (`gh copilot` nicht
> einmal die). Ein so gestartetes Relay hielt seine Datenbank, Lock-Datei,
> Uploads und Logs in `server\data`, `server\uploads` und `server\logs` im
> installierten Paketordner, den `npm install -g` und `oar update` ersetzen. Das
> Update auf 0.9.14 kopiert diese Daten, bevor npm sie entfernt; siehe den
> [Upgrade-Hinweis](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-14).

Unter macOS und Linux macht das Relay den Datenordner nur für dich lesbar
(Modus 700) und die Config-Datei und die Datenbankdateien nur für den
Besitzer zugänglich (Modus 600).

<a id="migrate"></a>

### Eine alte Installation umziehen

Vor der Umbenennung des Projekts lag der Zustand im Ordner `server/` eines
git-Checkouts, und Config-Datei und Logs des Launchers eines Checkouts in
`~/.config/copilot-remote` (`$XDG_CONFIG_HOME/copilot-remote`, wenn das gesetzt
ist; Windows: `%LOCALAPPDATA%\copilot-remote`). Eine globale Installation
kopiert Config-Datei und Logs dieses Ordners einmal in den Zustandsordner, bei
ihrem ersten `oar setup` (vor 0.9.28 auch `oar copilot`). `oar start` migriert nicht. Um
den Zustand eines Checkouts samt Datenbank zu importieren:

```bash
oar setup --migrate-from /home/dev/projects/old-oar
```

Der Ordner ist der Checkout selbst, nicht sein Ordner `server/`. Was passiert:

- Es kopiert die Datenbank (mit ihren Dateien `-wal` und `-shm`), die
  Config-Datei, die Cursor-Agent-Speicher, die in `data/` lagen (nur wenn es
  eine Datenbank gab), den Ordner `uploads` und den Ordner `logs`, wenn dieser
  50 MB oder kleiner ist.
- Es ändert die Quelle nie. Lösch den alten Ordner selbst, wenn du zufrieden
  bist.
- Es verweigert, solange noch ein Relay aus der Quelle läuft, und sagt das.
- Es prüft die Kopie, bevor sie zählt: Die Datenbank muss die
  Integritätsprüfung von SQLite bestehen und dieselbe Zahl an Konversationen
  und Nachrichten enthalten. Wenn nicht, entfernt es, was es kopiert hat,
  <kbd>Neu in 0.9.14</kbd> nicht mehr den ganzen Zustandsordner, und hinterlässt eine
  Meldung.
- <kbd>Neu in 0.9.14</kbd> Es überschreibt nie. Eine `config.json`, die schon im
  Zustandsordner liegt, bleibt. Die leere Datenbank, die das Relay eines
  Installers angelegt hat, wird nach `backups/` verschoben (stopp vorher das
  Relay: `oar stop`); eine Datenbank mit Konversationen lässt es verweigern
  und sagen, was du stattdessen tun kannst. Während es eine Datenbank kopiert,
  hält es den Lock des Relays, damit währenddessen kein Relay darauf startet.
- Es schreibt eine Quittung nach `backups/MIGRATION.md` und eine Markerdatei
  `.migrated` in den Zustandsordner.

> [!NOTE]
> **Nach dem Installer <kbd>Neu in 0.9.14</kbd>**
>
> Der Marker wird nur nach einer echten Kopie geschrieben, und ein Ordner, den
> du mit `--migrate-from` nennst, wird immer migriert, mit einer Zeile, die
> sagt, was kopiert wurde oder warum nichts. Die Option funktioniert also auch,
> nachdem ein Installer `oar setup` ausgeführt hat. Derselbe Ordner ein zweites
> Mal meldet nur, dass er schon migriert ist. Vor 0.9.14 schrieb das erste
> `oar setup` oder `oar copilot` den Marker auch, wenn es nichts zu importieren
> gab, und ein späteres `--migrate-from` tat wortlos nichts.

<kbd>Neu in 0.9.14</kbd> Migrierte Uploads landen in `data/uploads/`, wo das Relay sie
liest, und die Cursor-Agent-Speicher in `data/cursor-agents/`, das das Relay
standardmäßig liest. Uploads, die eine frühere Migration in `uploads/` des
Zustandsordners hinterlassen hat, werden beim nächsten Start des Relays in
`data/uploads/` zusammengeführt; nichts wird überschrieben oder gelöscht.
Ordner im Checkout, die Symlinks sind, werden als echte Ordner kopiert.

<a id="contents"></a>

## Was darin liegt

Die Pfade sind relativ zum Zustandsordner. „Gefahrlos löschbar“ heißt, dass
das Relay danach funktioniert; es sagt nichts darüber, was du verlierst.

| Pfad | Was er enthält | Gefahrlos löschbar? |
|---|---|---|
| `config.json` | Port, Zugriff, Timer und optional Tunnel und Previews. <kbd>Neu in 0.9.27</kbd> Kein Token. Siehe [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) | Stopp zuerst das Relay. `oar setup` schreibt eine neue. Tunnel-Einstellungen darin gehen verloren |
| `data/relay-secrets.json` | <kbd>Neu in 0.9.27</kbd> Der Hash des Relay-Tokens und der Key, aus dem das Relay Agent-Tokens erzeugt. Nur für dich lesbar. Siehe [Das Relay-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#relay-token) | Nein. Ohne sie erzeugt das Relay bei seinem nächsten Start ein neues Relay-Token und einen neuen Agent-Key; `oar setup --new-token` in einem Terminal gibt dir dann ein Token, das du sehen kannst. Eine Datei, die das Relay nicht lesen kann, stoppt seinen Start (Exit-Code 78) |
| `data/oar.db`, oder `data/copilot.db` | Die Datenbank: deine Konversationen und Einstellungen. <kbd>Neu in 0.9.20</kbd> Bei einer neuen Installation ist es `oar.db`; eine Installation von vor 0.9.20 behält `copilot.db`. Siehe [Die Datenbank](#database) | Nein: Das ist dein Verlauf. Sichere ihn vorher |
| `data/oar.db-wal`, `data/oar.db-shm` | Das Write-Ahead-Log der Datenbank und sein Index, vorhanden, während das Relay läuft. Bei `copilot.db` heißen sie `copilot.db-wal` und `copilot.db-shm` | Nie allein. Lösch sie nur zusammen mit ihrer Datenbank |
| `data/db-backups.json` | <kbd>Neu in 0.9.20</kbd> Die Liste der Backups, die das Relay selbst geschrieben hat, und das Ergebnis des letzten. Siehe [Backups](#backup) | Ja, aber die Backups, die sie auflistet, werden dann nie mehr aussortiert; sie bleiben |
| `data/copilot.db.older-<time>` | <kbd>Neu in 0.9.20</kbd> Eine `copilot.db`, die das Relay beiseitegelegt hat, weil eine `oar.db` daneben neuer war oder sie keine Arbeit enthielt. Siehe [Zwei Datenbankdateien](#two-databases) | Sobald du sicher bist, dass du sie nicht brauchst |
| `data/uploads/<sha256>` | Eine Datei pro hochgeladenem oder eingefügtem Anhang, benannt nach ihrem SHA-256-Hash, sodass dieselbe Datei nur einmal gespeichert wird. Eine Datei `<sha256>.<pid>.<number>.tmp` existiert, während ein Upload geschrieben wird | Nicht von Hand: Die Datenbank verweist auf diese Dateien, und eine Konversation, die eine davon genutzt hat, zeigt einen fehlenden Anhang. Das Relay entfernt ungenutzte, siehe [Aufbewahrung](#retention) |
| `data/relay-server.lock` | Der Lock für ein Relay pro Ordner, siehe [Ein Relay pro Datenordner](#lock) | Nur, wenn kein Relay läuft |
| `data/tmp/` | <kbd>Neu in 0.9.46</kbd> Die temporären Dateien von SQLite, auf der eigenen Platte der Datenbank statt im Temp-Ordner des Systems, damit ein volles oder fehlendes TEMP-Laufwerk Schreibvorgänge in die Datenbank nicht scheitern lässt. Dateien, die ein früherer Lauf hinterlassen hat, werden beim Start entfernt | Nur, wenn kein Relay läuft; das Relay entfernt Reste selbst |
| `data/cursor-agents/` | <kbd>Neu in 0.9.14</kbd> Ein Ordner pro Cursor-Konversation: der Zustand ihres Agents. Siehe [Außerhalb des Zustandsordners](#outside) | Nicht, solange du Cursor nutzt: Eine Konversation ohne ihren Speicher bekommt einen neuen Agent |
| `data/deepseek-claude/` | <kbd>Neu in 0.9.17</kbd> Der Claude-Code-Zustand von [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session)-Chats: Verläufe und Session-Ordner unter `projects/`, was jeder Claude-Code-Prozess hinterlässt (`sessions/`, `session-env/`, `shell-snapshots/`), die eigenen Einstellungen von Claude Code und `oar-cli-starts.json`, die Aufzeichnung des Relays über jeden Start von Claude Code, mit der ein Löschen die richtigen Shell-Snapshots findet. Keine Claude-Anmeldung. Nur für dich lesbar (Modus 700 unter macOS und Linux). Das Löschen einer DeepSeek-Konversation entfernt ihren Teil, siehe [Aufbewahrung](#retention) | Nicht, solange du DeepSeek-Chats nutzt: Deren Claude-Code-Sessions liegen hier. Der Worker legt den Ordner beim Start neu an |
| `data/diagnostics/` | <kbd>Neu in 0.9.19</kbd> Heap-Snapshots (`*.heapsnapshot`), die das Relay schreibt, wenn sein Heap sich dem Limit nähert, siehe [Das Relay hatte keinen Speicher mehr](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#out-of-memory). Nur für dich lesbar (Modus 700 unter macOS und Linux). Ein Snapshot enthält die API-Keys und alle Zugangsdaten, die das Relay im Speicher hatte | Ja. Das Relay löscht Snapshots nie: Lösch jeden, sobald er gelesen ist |
| `data/rescued-package-data/<time>/` | <kbd>Neu in 0.9.14</kbd> Die Daten, die eine Version vor 0.9.14 im Paket hielt, dorthin kopiert vom Update, bevor npm sie entfernte. Das Relay übernimmt sie bei seinem nächsten Start. <kbd>Neu in 0.9.23</kbd> Nichts schreibt mehr hinein, weil das Paket kein Installationsskript hat; eine Kopie, die ein früheres Update oder du dort abgelegt hast, wird beim nächsten Start trotzdem übernommen. Siehe [Upgrade-Hinweise für 0.9.23](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-23) | Sobald das Relay sie übernommen hat (`[data] Brought over the database …` in `relay-console.log`) |
| `backups/oar-<version>-<time>-<reason>.db` | <kbd>Neu in 0.9.20</kbd> Die [Datenbank-Backups](#backup) des Relays, je eine Datei | Ja. Das Relay löscht seine eigenen über die letzten zwei hinaus selbst |
| `backups/<time>/` | <kbd>Neu in 0.9.14</kbd> Eine Datenbank, die das Relay durch eine neuere, übernommene ersetzt hat; außerdem die leere Datenbank, die eine Migration beiseitegelegt hat | Sobald du sicher bist, dass du sie nicht brauchst |
| `data/relay-previous.json` | Der Port, mit dem das laufende Relay gestartet ist, aufbewahrt zwischen einem `oar setup`, das ihn geändert hat, und dem Neustart, der ihn anwendet. <kbd>Neu in 0.9.27</kbd> Kein Token: Der erste Start von 0.9.27 nimmt ein Token einer früheren Version daraus heraus. Wird von selbst entfernt | Ja |
| `logs/server.log`, `logs/server-err.log` | Was `oar start` ausgegeben hat, als es das Relay selbst gestartet hat, Standardausgabe und Fehler. Wird nur geschrieben, wenn `oar` das Relay selbst startet; der Dienst und ein Relay, das in einem Terminal läuft, schreiben sie nicht | Ja. Sie rotieren nie und wachsen |
| `logs/relay-console.log` | Eine Kopie der Konsole des Relays mit Zeitstempel pro Zeile, geschrieben von jedem Relay | Ja |
| `logs/relay-supervisor.log` | <kbd>Neu in 0.9.43</kbd> Das eigene Log des Supervisors des Relays: jedes Ende des Relays mit Code, Signal und Laufzeit, ein fehlgeschlagener Start und das eigene Ende des Supervisors mit seinem Grund | Ja |
| `logs/worker-<session>.log` | Ausgabe eines Session-Workers, siehe [Logs](#logs) | Ja |
| `logs/worker-<session>.mcp.json` | Die Tool-Konfiguration einer Session. Sie enthält keine Geheimnisse | Ja. Das Relay schreibt eine neue, wenn der Worker der Session startet |
| `logs/ext-debug.log`, `logs/relay-banner-state.json` | Vor 0.9.28 von der Extension-Engine von Copilot geschrieben. Nichts schreibt sie mehr; alte Dateien bleiben, bis du sie löschst | Ja |
| `sdks/<sdk>/<version>-<hash>/` | <kbd>Neu in 0.9.24</kbd> Ein [Agent-SDK](#sdks), das das Relay geladen hat, `claude`, `cursor` oder auf Windows `koffi`, mit seinem Marker `oar-sdk.json` | Nicht, solange ein Relay läuft. Das Relay löscht alte Versionen selbst; ein von Hand gelöschter Ordner wird erneut geladen, wenn er gebraucht wird |
| `npm/` | Das OAR-Paket, wenn der Installer es hier abgelegt hat, weil der globale Ordner von npm Root-Rechte brauchte | Nicht, solange du diese Installation nutzt. Es ist das Programm |
| `runtime/node/` | OARs eigenes Node.js, wenn der Rechner keines hatte, das neu genug war | Nicht, solange `oar` darauf läuft |
| `logs/oar-uninstall.log` | <kbd>Neu in 0.9.15</kbd> Das Ergebnis von npm nach [`oar uninstall`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#uninstall) und jeder versteckte Ordner `.oar-*`, den npm zurückgelassen hat. Mit `--purge` landet es stattdessen im Temp-Ordner des Systems | Ja |
| `oar-web-relay-launcher.cmd`, `oar-relay-task.xml` (Windows) | Der Launcher, den der Start-Task ausführt, und die Task-Definition, die OAR registriert. Siehe [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-boot) | Nicht, solange das Relay beim Hochfahren startet. `oar autostart off` entfernt beide |
| `*.bak`, `*.bak-2`, `<task>.task.xml.bak` (Windows) | <kbd>Neu in 0.9.15</kbd> Kopien von selbst angelegten Autostart-Einträgen, die `oar autostart --replace` ersetzt hat, und der Tasks, die ein fehlgeschlagener Wechsel zurückgestellt hat: ein Launcher, ein Autostart-Eintrag, das exportierte XML eines Tasks (`schtasks /create /xml` nimmt es zurück). Kopien von Einträgen, die OAR erzeugt hat, verschwinden, sobald ein Wechsel geklappt hat | Ja, sobald du den Eintrag nicht zurückwillst |
| `backups/MIGRATION.md`, `.migrated` | Quittung und Marker [einer Migration](#migrate) | Die Quittung: ja. Den Marker: lass ihn liegen, sonst könnte die automatische Migration aus dem früheren Config-Ordner noch einmal laufen |

Außerhalb des Zustandsordners liegt der Launcher `oar` des Installers in
`~/.local/bin/oar` (nur in den Fällen, in denen er nach `~/.oar/npm`
installiert), und der Linux-Dienst ist `~/.config/systemd/user/oar.service`.
<kbd>Neu in 0.9.20</kbd> Daneben enthält `oar.service.d/*.conf` deine eigenen
Einstellungen für den Dienst, die OAR nie schreibt oder löscht, und
`oar.service.bak` die Kopie einer selbst gemachten Unit, die `--replace`
ersetzt hat, siehe [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux-hand-made).
Wie du sie entfernst, steht unter [OAR entfernen](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#remove).
<kbd>Neu in 0.9.15</kbd> [`oar uninstall`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#uninstall) entfernt den Dienst und das Paket und
lässt den Zustandsordner, wie er ist; `oar uninstall --purge` löscht ihn,
nachdem du `delete` eingetippt hast, die Datenbank-Backups in `backups/`
eingeschlossen.

Ein git-Checkout hält dieselben Dateien in `server/`. Generierte Bilder liegen
nicht im Zustandsordner, siehe [Außerhalb des Zustandsordners](#outside).

<a id="sdks"></a>

## Der Ordner der Agent-SDKs <kbd>Neu in 0.9.24</kbd>

Das Relay lädt das Claude Agent SDK, das Cursor SDK und auf Windows koffi,
wenn ein Provider sie braucht; siehe
[Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks). Sie liegen in `sdks/`
im Zustandsordner oder in dem Ordner, den `OAR_SDK_DIR` nennt. Auf Windows muss
dieser Ordner lokal und höchstens 120 Zeichen lang sein.

| Pfad | Was es ist |
|---|---|
| `sdks/<sdk>/<version>-<hash>/` | Ein installiertes SDK: die Version, die dieses Release festlegt, und die ersten 8 Hex-Ziffern eines Hashs über seine festgelegten Dateien und die Plattform, sodass ein Ordner, den Windows und WSL teilen, nie für die jeweils andere Seite wiederverwendet wird |
| `sdks/<sdk>/<version>-<hash>/oar-sdk.json` | Der Marker, zuletzt geschrieben: die Dateien der Installation mit ihren Größen. Ein Ordner ohne ihn, oder dessen Dateien nicht zu ihm passen, gilt nicht als installiert und wird erneut installiert |
| `sdks/<sdk>/.leases/` | Eine kleine Datei pro Prozess, der einen Ordner nutzt, damit kein Aufräumen ihn löscht, während eine Session darauf läuft |
| `sdks/<sdk>/.store.lock` | Wird gehalten, während ein Prozess installiert oder löscht, damit ein Relay und `oar sdk install` nicht gleichzeitig am selben SDK arbeiten |

Das Relay behält die festgelegte Version, die neueste andere, also die Version
davor, und jeden Ordner, den ein laufender Prozess per Lease belegt. Ältere
Ordner werden beim nächsten Start oder bei der nächsten Installation gelöscht,
und Reste einer abgebrochenen Installation beim nächsten Start. <kbd>Neu in 0.9.42</kbd> Ein
Relay, das aus einem Git-Checkout gestartet ist, nutzt denselben Ordner; vor
0.9.42 führte ein Checkout stattdessen seine devDependencies aus und ließ den
Ordner in Ruhe.

<a id="database"></a>

## Die Datenbank

Die Datenbank ist eine einzelne SQLite-Datei im Datenordner. Das Relay legt sie
beim ersten Start an. <kbd>Neu in 0.9.20</kbd> Eine Datenbank, die 0.9.20 oder neuer
anlegt, ist `oar.db`, mit `oar.db-wal` und `oar.db-shm`. Eine Installation von
vor 0.9.20 läuft weiter auf `copilot.db`: Nichts wird umbenannt, und
`oar doctor` und [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#about) (Über OAR)
zeigen, auf welcher Datei ein Relay läuft. Eine Datenbank, die von anderswo
übernommen wurde, etwa mit `oar setup --migrate-from`, behält ihren eigenen
Namen. Die [Upgrade-Hinweise für 0.9.20](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-20) sagen,
wie du sie von Hand umbenennst. Die Datenbank enthält, was du deine Daten
nennen würdest:

- Konversationen und ihre Nachrichten, mit dem [Verlauf](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29), dem Index der Anhänge
  und [angepinnten Nachrichten](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#pins)
- die Nachrichten-Queue, eingereihte und wartende Nachrichten und Fragen, die
  ein Agent gestellt hat
- die Einstellungen des Relays, die du in der Weboberfläche änderst (die
  App-weiten Schalter, Provider-Einstellungen, die Wahl der Aufbewahrung,
  Update-Vorlieben, die Modelllisten)
- die API-Keys von OpenAI, Cursor, <kbd>Neu in 0.9.17</kbd> DeepSeek und <kbd>Neu in 0.9.41</kbd> xAI,
  wenn du sie eingegeben hast
- gekoppelte Relays und ihre Tokens und die [Abonnements, die Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29), auf
  diesem und auf [gekoppelten Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29)
- die [Web-Push](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29)-Abonnements deiner Geräte und die Push-Keys des Relays
- Links [geteilter Konversationen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29)
- Aufzeichnungen von [Subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29) und Workflows, Aktivität und Überlegungen pro Konversation
- den Index der hochgeladenen Dateien und welche Nachrichten sie nutzen
- Verbrauchs-Snapshots für die Plan-Anzeigen in [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29) (Verbrauch prüfen), und <kbd>Neu in 0.9.17</kbd> was
  die [DeepSeek-Karte](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#usage-card) zählt: die Tokens und Suchen von
  DeepSeek-Turns pro Modell und Tag, die letzten Summen, die jede
  DeepSeek-Session gemeldet hat, und die Guthabenstände, an denen ihr Balken
  gemessen wird
- Bild-Chats: ihre Operationen und die Verbindungen zwischen generierten Bildern,
  <kbd>Neu in 0.9.25</kbd> die eigenen Standards jedes Bild-Chats und deine
  [Bild-Presets](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-presets), das
  [Tageslimit für Bilder](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap) und was Bild-Turns kosten
- <kbd>Neu in 0.9.25</kbd> der Index der [Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery):
  eine Zeile pro Bild, Video oder angehängter Datei einer Nachricht, und die
  Liste der Nachrichten, die noch indexiert werden müssen
- [Preview](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29)-Karten

Migrationen laufen bei jedem Start des Relays von selbst. Sie legen an, was
fehlt, und fügen Spalten hinzu, und ein erneuter Lauf ändert nichts. Du führst
sie nicht aus und kannst sie nicht überspringen. <kbd>Neu in 0.9.20</kbd> Vor den
Migrationen einer neuen Version sichert das Relay die Datenbank, siehe den
nächsten Abschnitt.

<a id="backup"></a>

### Backups <kbd>Neu in 0.9.20</kbd>

Beim ersten Start jeder neuen Version, und in einem Git-Checkout jedes neuen
Commits, kopiert das Relay die Datenbank in den Backup-Ordner, bevor die
Migrationen laufen. Einfache Neustarts legen keine Kopie an. Um selbst eine
anzulegen, auch während das Relay läuft:

```bash
oar backup
oar backup --reason before-cleanup
```

| | |
|---|---|
| Ordner | `backups/` im Zustandsordner, also `~/.oar/backups` oder `%APPDATA%\oar\backups`, in einem Git-Checkout `server/backups/`; oder `dbBackups.dir` in der [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29#db-backups) |
| Name | `oar-<version>-<time>-<reason>.db`, zum Beispiel `oar-0.9.19-20261103-091500-pre-update.db`. Die Version ist die, die auf den Daten lief, also die, zu der du zurückkehrst. Die Zeit ist UTC. Der Grund ist `pre-update` beim Start einer neuen Version, `pre-update-<commit>` in einem Git-Checkout mit dem Commit, der auf den Daten lief, `manual` für `oar backup` oder der Text von `--reason`, gekürzt auf Kleinbuchstaben, Ziffern und Bindestriche. [Der erste Start von 0.9.20](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-20) schreibt `pre-update-from-unknown` |
| Form | Eine geprüfte Datei, ohne `-wal` oder `-shm`. Unter macOS und Linux nur für dich lesbar |
| Behalten | Die letzten zwei der eigenen Backups des Relays (`dbBackups.keep`). Es löscht nur Dateien, die es selbst geschrieben hat, wie in `data/db-backups.json` aufgeführt. Selbst angelegte Backups, `MIGRATION.md` und die Ordner `backups/<time>/` bleiben, und `oar doctor` listet sie als nicht rotiert |

Die Kopie wird übersprungen, mit einer Warnung im Log, in **ℹ️ About OAR**, in
`oar doctor` und im Log des Updates in der App, wenn auf der Platte danach
weniger als max(1 GiB, 5 % der Platte) frei bliebe oder wenn der Ordner oder
einer darüber eine Datei enthält, deren Name mit `DO_NOT_TOUCH` beginnt. Der
Start geht ohne sie weiter. Ein Start, der `oar backup` beim Schreiben einer
Kopie antrifft, wartet darauf, bis zu 15 Minuten, und legt dann seine eigene
an. `oar start` sagt währenddessen, dass das Relay seine Datenbank sichert.

Ein Backup enthält deine API-Keys und Tokens, siehe [Wo Geheimnisse
liegen](#secrets); halte es so privat wie den Zustandsordner. Öffne eines nur
lesend (`sqlite3 'file:<backup>?immutable=1'`). Wie du eines zurückspielst,
steht unter [Ein Datenbank-Backup wiederherstellen](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#restore-backup).

<a id="two-databases"></a>

### Zwei Datenbankdateien <kbd>Neu in 0.9.20</kbd>

Liegen `oar.db` und `copilot.db` beide im Datenordner, meist nach der Rückkehr
zu einer früheren Version, liest der Start beide. Eine `copilot.db`, die nicht
neuer ist, leer ist oder nur enthält, was ein Start einer früheren Version
schreibt, wird als `copilot.db.older-<time>` beiseitegelegt, nie gelöscht, und
das Relay läuft auf `oar.db`. Hat `copilot.db` neuere Arbeit, oder hat jede
irgendwo neuere Arbeit, hält der Start mit Exit-Code 78 an und ändert nichts.
Eine `oar.db-wal` oder `oar.db-shm` ohne `oar.db` hält den Start ebenfalls an.
Was zu tun ist, steht unter [Fehlerbehebung](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#starting).

<a id="logs"></a>

## Logs

| Datei | Geschrieben von | Rotation |
|---|---|---|
| `relay-console.log` | dem Relay, immer | Bei 5 MB wird die Datei zu `relay-console.log.1`, die älteren rücken nach `.2` und `.3`, und die älteste fällt weg. Zeilen zeigen dein Relay-Token als `[token]`; <kbd>Neu in 0.9.27</kbd> Agent-Tokens, Browser-Sessions, Anmeldelinks und Relay-Keys werden anhand ihrer Form herausgeschnitten. `OAR_NO_CONSOLE_LOG=1` schaltet die Datei ab |
| `server.log`, `server-err.log` | der Shell von `oar start`, wenn sie das Relay im Hintergrund startet | keine |
| `worker-<session>.log` | jedem Node-Session-Worker (Copilot, OpenAI und OpenAI Image, Claude, Claude Cloud, Cursor, Grok, <kbd>Neu in 0.9.17</kbd> DeepSeek), über Worker-Neustarts hinweg fortgeschrieben | Bei jedem Start wird eine Datei über 10 MB zu `worker-<session>.log.1` und ersetzt die vorige. Dateien gelöschter Konversationen bleiben |

<kbd>Neu in 0.9.43</kbd> Der Supervisor des Relays führt `relay-supervisor.log` neben
`relay-console.log`. Es nennt jedes Ende des Relays mit Code, Signal und
Laufzeit, einen fehlgeschlagenen Start und das eigene Ende des Supervisors mit
seinem Grund. Eine unterbrochene Konsolen-Pipe stoppt das Relay nicht mehr.

Der Worker jeder Konversation schreibt ein `worker-<session>.log`. Vor 0.9.28
hatte eine Copilot-Konversation auf der Extension-Engine keines und schrieb
stattdessen in `ext-debug.log`. Ein Relay, das als systemd-Dienst läuft, schreibt außerdem
ins Journal, siehe [Das Relay automatisch starten](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux-logs).

Ein git-Checkout, der mit `npm start` gestartet wurde, hält seine Logs in
`server/logs`. Einer, der mit `oar start` gestartet wurde,
hält sie in `~/.config/copilot-remote/logs` (Windows:
`%LOCALAPPDATA%\copilot-remote\logs`), sofern `COPILOT_WEB_RELAY_LOG_DIR`
keinen anderen Ordner nennt.

<a id="secrets"></a>

## Wo Geheimnisse liegen

| Geheimnis | Wo es gespeichert ist |
|---|---|
| Das Relay-Token | <kbd>Neu in 0.9.27</kbd> Nur sein SHA-256-Hash, in `data/relay-secrets.json`, nur für dich lesbar, und eine Kopie des Hashs in der Datenbank, um eine Änderung außerhalb von OAR zu bemerken. Bewahre das Token in deinem Passwortmanager auf; behandle die Anmeldeadresse (`?token=`) wie ein Passwort. Vor 0.9.27 stand es im Klartext in `config.json`: Alte Kopien und Backups dieser Datei enthalten es noch |
| Der Agent-Key | <kbd>Neu in 0.9.27</kbd> `data/relay-secrets.json`. Agent-Tokens werden daraus erzeugt und nirgends gespeichert; sie überstehen ein neues Relay-Token |
| Telegram-Bot-Tokens | <kbd>Neu in 0.9.42</kbd> `data/relay-secrets.json`, unter dem Bot, nicht in der Datenbank. Nach **Add bot** (Bot hinzufügen) oder **Replace token** (Token ersetzen) nie wieder angezeigt. Siehe [Telegram-Bots](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#add) |
| Browser-Sessions | <kbd>Neu in 0.9.27</kbd> Das Cookie des Browsers enthält die Session, der Speicher der Seite ihren Proof-Key; die Datenbank behält nur Hashes von beiden |
| Ein Cloudflare-Tunnel-Token (verwalteter Tunnel) | `config.json`, Key `cloudflaredTunnel.token`, oder die Umgebungsvariable `COPILOT_CLOUDFLARED_TOKEN` |
| OpenAI-API-Key | Die Datenbank. Das Panel zeigt ihn nie wieder an, und er wird nicht an Browser geschickt |
| Cursor-API-Key | Die Datenbank, auf dieselbe Weise |
| DeepSeek-API-Key | <kbd>Neu in 0.9.17</kbd> Die Datenbank, auf dieselbe Weise (Einstellung `deepseek_api_key`). Das Relay schickt ihn nur an die DeepSeek-Basis-URL und gibt ihn nur an die Worker von DeepSeek-Chats. Siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#api-key) |
| Der Key eines gekoppelten Relays | <kbd>Neu in 0.9.27</kbd> Die Datenbank. Wird nie an Browser oder Agents geschickt. Das Relay, das ihn ausgegeben hat, behält nur seinen Hash. Für ein Relay älter als 0.9.27 enthält die Datenbank stattdessen dessen Token; ein Token, das es gespeichert und später verworfen hat, kann in den freien Seiten der Datenbank und in `oar.db-wal` lesbar bleiben, bis SQLite sie wiederverwendet |
| Link-Tokens geteilter Konversationen | Die Datenbank |
| Web-Push-Keys und Geräte-Abonnements | Die Datenbank |
| Datenbank-Backups | <kbd>Neu in 0.9.20</kbd> `backups/`: vollständige Kopien der Datenbank, mit jedem Key und Token, den die Datenbank enthält |
| Heap-Snapshots | <kbd>Neu in 0.9.19</kbd> `data/diagnostics/`: alles, was im Speicher des Relays war, auch die API-Keys. Teile nie einen unverändert. Siehe [Das Relay hatte keinen Speicher mehr](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#out-of-memory) |
| Claude-Anmeldung | Der eigene Ordner der Claude CLI auf dem Rechner des Relays: `~/.claude` oder der Ordner in `CLAUDE_CONFIG_DIR`. Das Relay speichert keine. Claude Cloud liest dieselbe Anmeldung und hält sie im Speicher. DeepSeek-Chats nutzen sie nicht |
| xAI-API-Key | <kbd>Neu in 0.9.41</kbd> Die Datenbank, auf dieselbe Weise, als eine Zeile mehr in den Einstellungen des Relays. Die Seite erfährt nur, ob einer gespeichert ist, und das Relay gibt ihn nur an die Worker von Grok-Chats. Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#api-key) |
| Grok-Anmeldung | Der eigene Ordner der Grok CLI: `~/.grok/auth.json` |
| GitHub-Copilot-Anmeldung | Die eigene Anmeldung der Copilot CLI auf dem Rechner des Relays |

<kbd>Neu in 0.9.27</kbd> Die Dateirouten von OAR liefern `relay-secrets.json`, die
Datenbank oder `config.json` nie aus und ändern sie nie, egal mit welchen
Zugangsdaten; siehe [Dateien, die das Relay nie
ausliefert](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#protected-files). Die eigene Shell eines Agents
kann sie weiterhin lesen.

Während ein Worker unter tmux startet, schreibt das Relay seinen Provider-Key
(den Key von OpenAI, Cursor oder <kbd>Neu in 0.9.17</kbd> DeepSeek oder ein
`CLAUDE_CODE_OAUTH_TOKEN` aus der Umgebung des Relays für einen
Claude-Cloud- oder, <kbd>Neu in 0.9.17</kbd>, einen Claude-Worker, oder <kbd>Neu in 0.9.41</kbd> für
einen Grok-Worker `XAI_API_KEY`: den in den Einstellungen gespeicherten Key,
sonst den des Relays) in eine temporäre
Datei im Temp-Ordner des Systems, nur für dich lesbar. Die Shell des Workers
liest sie einmal und löscht sie. Jeder Worker bekommt nur den Key seines
eigenen Providers.

<a id="retention"></a>

## Aufbewahrung

Das Relay entfernt Folgendes von selbst. Sonst wird nichts gelöscht, außer du
löschst eine Konversation.

| Was | Regel |
|---|---|
| Ungenutzte Uploads | Eine Datei, auf die keine Nachricht und kein Entwurf verweist, wird entfernt, sobald sie älter als 24 Stunden ist. Die Prüfung läuft beim Start des Relays und alle 6 Stunden. Es gibt keine Einstellung. Das Löschen einer Konversation entfernt auch die Dateien, die nur sie genutzt hat |
| Aufzeichnungen von Subagents | Die Tool-Eingaben und -Ergebnisse abgeschlossener Subagents werden nach [**Keep sub-agent tool output**](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#retention) (Tool-Ausgaben von Subagents behalten) Tagen entfernt, in **Settings → General** (Einstellungen → Allgemein): 7, 14, 30 oder 90 Tage oder Always (Immer). Der Standard ist 90. Überlegungen, Antworten, Notizen und die einzeilige Zusammenfassung jedes Aufrufs bleiben. Die Prüfung läuft 30 Sekunden nach dem Start, einmal am Tag und 5 Sekunden, nachdem du die Einstellung änderst. Die Datenbankdatei schrumpft nicht; SQLite verwendet den frei gewordenen Platz wieder |
| Relay-Ereignisse für beobachtete Sessions | Ereignisse, die die beobachtende Konversation bekommen hat, werden nach 2 Stunden entfernt. Ein beendetes Abonnement wird nach 7 Tagen entfernt. Details unter [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29). Das Aufräumen läuft alle 10 Minuten |
| Ereignisse, die ein gekoppeltes Relay nicht abgeholt hat | Pro Abonnement bleiben die neuesten 500, keines älter als 7 Tage, und ein Abonnement, das 7 Tage lang niemand abgeholt hat, endet. Fragen und Fehler fallen zuletzt weg. Siehe [Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) |
| Datenbank-Backups | <kbd>Neu in 0.9.20</kbd> Die letzten zwei der eigenen Backups des Relays bleiben (`dbBackups.keep`); ein älteres wird gelöscht, wenn ein neues geschrieben wird. Sonst wird im Backup-Ordner nichts angefasst |
| Agent-SDKs | <kbd>Neu in 0.9.24</kbd> Die festgelegte Version, die davor und jeder Ordner, den eine laufende Session nutzt, bleiben; ältere verschwinden beim nächsten Start oder bei der nächsten Installation. Siehe [Der Ordner der Agent-SDKs](#sdks) |
| `relay-console.log` | Rotiert bei 5 MB und behält drei ältere Dateien, siehe [Logs](#logs) |
| `worker-<session>.log` | Wird beim Start über 10 MB zu `.1`. Nichts entfernt die Logs gelöschter Konversationen |
| Generierte Bilder | Nie nach Alter. Das Löschen der Konversation löscht ihre Bilder |
| Die Lock-Datei | Wird entfernt, wenn das Relay stoppt. Nach einem Absturz ersetzt der nächste Start sie, siehe [Ein Relay pro Datenordner](#lock) |

Das Löschen einer Konversation entfernt ihre Nachrichten, Queue-Einträge,
Fragen und Subagent-Aufzeichnungen aus der Datenbank sowie den
Claude-Verlauf und die generierten Bilder, die zu ihr gehören. <kbd>Neu in 0.9.17</kbd>
Bei einer DeepSeek-Konversation entfernt es außerdem in
`data/deepseek-claude/` den Verlauf, die Ordner der Session, was ihr
gestopptes Claude Code hinterlassen hat (seine Registrierung, die
Hook-Umgebung und den Shell-Snapshot) und den Projektordner, sobald keine
andere Session ihn nutzt, und aus der Datenbank die letzten Summen, die ihre
Sessions gemeldet haben. Was sie zu den Summen und Tagen der DeepSeek-Karte
beigetragen hat, bleibt. Was jeder Provider selbst aufbewahrt, steht im
nächsten Abschnitt.

<a id="outside"></a>

## Außerhalb des Zustandsordners

| Was | Wo |
|---|---|
| Claude-Verläufe und Session-Ordner | Unter `projects` im Claude-Konfigurationsordner (`~/.claude` oder `CLAUDE_CONFIG_DIR`). Das Löschen einer Konversation löscht ihren Verlauf. Siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#session). <kbd>Neu in 0.9.17</kbd> DeepSeek-Chats halten ihre stattdessen im Datenordner: `data/deepseek-claude/` oben |
| Session-Zustand von GitHub Copilot | `~/.copilot/session-state` oder der Ordner in `COPILOT_SESSION_STATE_DIR` |
| Bilder aus OpenAI-Image-Chats | Im Session-State-Ordner von Copilot, in `<session>/generated-images/` unter der Konversation. <kbd>Neu in 0.9.25</kbd> Die Vorschauen eines laufenden Turns liegen dort in einem Ordner `partials`, bis der Turn endet. Siehe [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-storage) |
| Cursor-Agent-Speicher | <kbd>Neu in 0.9.14</kbd> Ein Ordner pro Konversation, in `cursor-agents` im Datenordner des Relays (`~/.oar/data/cursor-agents`, `%APPDATA%\oar\data\cursor-agents`) oder in dem Ordner, den `CURSOR_AGENT_STORE_DIR` nennt. Bei einer globalen Installation im Zustandsordner; hier aufgeführt, weil frühere Versionen sie anderswo hielten. Siehe [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29) |
| Die Grok CLI und ihre Anmeldung | `~/.grok` |
| Der Extension-Wrapper der Copilot CLI | `~/.copilot/extensions/web-relay/`, geschrieben von `oar copilot` einer früheren Version. Er würde jetzt bei jedem Start der Copilot CLI fehlschlagen. <kbd>Neu in 0.9.28</kbd> Das Relay entfernt ihn bei seinem ersten Start, und `oar update` ebenso, wenn es der ist, den OAR erzeugt hat, und die Extension, die er lädt, nicht mehr da ist; ein von Hand bearbeiteter Wrapper bleibt. <kbd>Neu in 0.9.15</kbd> `oar uninstall` entfernt ihn, wenn es der ist, den OAR für diese Installation geschrieben hat |
| Claude Cloud | Nichts auf der Platte. Eine Cloud-Session läuft bei Anthropic; ihre Ergebnisse kommen als gepushte Branches zurück |
| Temporäre Dateien | Die kurzlebige Provider-Key-Datei oben, im Temp-Ordner des Systems. <kbd>Neu in 0.9.46</kbd> Die temporären Dateien der Datenbank liegen stattdessen in `data/tmp/`; Sessions und die Tools, die sie starten, nutzen weiter den Temp-Ordner des Systems |

Vor 0.9.14 lagen die Cursor-Speicher standardmäßig in
`server/data/cursor-agents` im Paketordner, den ein Update ersetzt, sodass eine
Konversation ihren gespeicherten Agent verlieren und einen neuen bekommen
konnte (siehe [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29#features)). Eine Konversation,
deren Speicher noch am alten Ort liegt, nutzt ihn dort weiter, und eine mit
einem Speicher an beiden Orten nutzt den zuletzt geänderten; nichts wird
verschoben oder gelöscht.

Die Arbeit deiner Agents, die Dateien in deinen Projektordnern, liegt ganz
außerhalb von OARs Speicher.

<a id="lock"></a>

## Ein Relay pro Datenordner

Das Relay legt beim Start `relay-server.lock` im Datenordner an und entfernt
die Datei, wenn es stoppt. Die Datei enthält die Prozessnummer des Relays,
einen Hash seines Tokens und seine Startzeit.

Startet ein zweites Relay auf demselben Datenordner, während das erste läuft,
gibt das zweite eine Zeile aus und beendet sich, <kbd>Neu in 0.9.14</kbd> mit Code 78
(vorher Code 1), den der Linux-Dienst nicht neu versucht:

```text
Relay already running (pid=4242, startedAt=2026-01-05T09:12:40.000Z; lock /home/dev/.oar/data/relay-server.lock). It is held by relay process 4242: oar stop, or end process 4242.
```

`Relay appears to be owned by another live process` statt `Relay already
running` heißt, dass das laufende Relay ein anderes Token hat. Lässt sich vom
Halter nicht sagen, ob er ein Relay ist, lautet der Hinweis `If no relay is running, end process 4242
or delete the lock.` `oar start` gibt denselben Hinweis nach `The relay did not
come up` aus. Das erste Relay wird nicht angefasst. Nachrichten bleiben
ausstehend, wenn das Relay, das du erwartest, nicht das ist, das läuft;
`oar doctor` zeigt die verwendete Config und Datenbank.

Nach einem Absturz oder Stromausfall bleibt die Lock-Datei liegen.
<kbd>Neu in 0.9.14</kbd> Ein Lock von vor dem letzten Hochfahren, oder dessen
Prozessnummer jetzt einem später gestarteten Prozess gehört, ist veraltet: Der
nächste Start legt ihn beiseite, protokolliert `Recovered stale singleton lock`
und übernimmt den Lock. Das richtet sich nicht mehr nach der Uhr, ein Sprung
der Uhr lässt ein laufendes Relay also nicht wie verschwunden aussehen, und
zwei Starts, die denselben Lock übernehmen, laufen nicht beide. Ein Lock, der
sich nicht lesen lässt (ein leerer, den ein Stromausfall hinterlassen hat),
wird noch einmal gelesen und gilt als gehalten, außer seine Zeit weicht um
mehr als 10 Sekunden ab. `oar start` entfernt einen Lock, den diese Version
geschrieben hat, nicht mehr; einen einer früheren Version entfernt es weiter,
wenn auf dem Port des Relays nichts antwortet.

<kbd>Neu in 0.9.24</kbd> Auf Windows liest die Prüfung die Startzeiten von Prozessen über
koffi, das das Relay bei Bedarf herunterlädt. Bis koffi da ist, gilt ein Lock,
dessen Halter eine unbekannte Startzeit hat, als veraltet, wenn er vor dem
letzten Hochfahren geschrieben wurde oder wenn unter seiner Prozessnummer jetzt
ein anderes Programm als Node.js läuft. Ein Lock, den ein Absturz oder ein
Neustart hinterlassen hat und dessen Prozessnummer Windows weitergegeben hat,
hält das Relay also nicht mehr vom Start ab. Der Start, nachdem koffi
angekommen ist, hat wieder die volle Prüfung.

Zwei Relays können nebeneinander laufen, wenn sie getrennte Datenordner und
Ports haben. Wie `oar` das Relay findet, steht unter
[Der Befehl `oar`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29), und was ein Neustart
behält, unter [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/files-and-folders/">oar.sh/de/docs/reference/files-and-folders/</a>. Änderungen hier werden überschrieben.</sub>
