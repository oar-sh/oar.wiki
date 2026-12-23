<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/config.json) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`config.json` ist die eigene Konfigurationsdatei des Relays: sein Port, wer es
erreichen darf, die Timer, die entscheiden, wann ein Turn
als hängend gilt, und die optionalen Tunnel und die [Preview-Lane](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29). `oar setup` legt sie an. Alles, wonach
das Setup nicht fragt, bearbeitest du von Hand.

Das meiste, was du in der Weboberfläche einstellst, steht nicht in dieser
Datei. Siehe [Einstellungen in der Weboberfläche und der
Umgebung](#ui-and-env).

<a id="location"></a>

## Wo die Datei liegt

| Installation | Pfad |
|---|---|
| Globale Installation unter macOS, Linux und WSL | `~/.oar/config.json` |
| Globale Installation unter Windows | `%APPDATA%\oar\config.json` |
| Globale Installation mit gesetztem `OAR_STATE_ROOT` | `config.json` in diesem Ordner |
| Git-Checkout | `server/config.json` im Checkout |

`OAR_STATE_ROOT` verschiebt den ganzen Zustandsordner einer globalen
Installation (Config, Daten und Logs); siehe [Wo OAR seine Dateien ablegt](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#files).

`COPILOT_WEB_RELAY_CONFIG` richtet das Relay auf eine bestimmte Datei aus, egal
wo sie liegt, aber nur dort, wo das Relay ohne den eigenen Starter von `oar`
gestartet wird, mit `node
server/server.js`. `oar setup`, `oar start`, `oar restart` und der Dienst
nutzen immer die eigene `config.json` der Installation, egal was die Variable
sagt. Siehe [Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29).

Das Relay hält die Datei nur für ihren Besitzer lesbar (Modus `0600` unter
macOS und Linux). <kbd>Neu in 0.9.27</kbd> Sie enthält kein Token: Das Relay behält nur
den Hash des Tokens, in `relay-secrets.json` im Datenordner (siehe
[Das Relay-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#relay-token)). Eine Kopie der Datei aus einer
früheren Version enthält das Token noch im Klartext: Behandle eine solche Kopie
wie ein Passwort.

<a id="writers"></a>

## Wer sie schreibt

- **`oar setup`** schreibt `localhostOnly` und `port` und lässt
  jeden anderen Key so, wie es ihn vorfindet. Eine Datei, die es anlegt, oder
  eine, der sie fehlen, bekommt außerdem `pollIntervalMs`,
  `processingTimeoutMs` (`600000`) und `conversationSessionMode`.
  Siehe [`oar setup`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#setup) und
  [Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#setup).
- **Das Relay** schreibt `cliBinaries`, wenn du eine Provider-CLI aus
  **Settings** (Einstellungen) installierst oder aktualisierst. Es ändert nur
  diesen Key. Kann es die Datei nicht als JSON lesen, verweigert es das
  Schreiben und behält die Zuordnung nur für den laufenden Prozess.
- **Das Relay** legt die Datei an, wenn beim Start keine existiert, mit
  Port `3333`, `localhostOnly: true`, `pollIntervalMs` und
  `conversationSessionMode`. <kbd>Neu in 0.9.28</kbd> Einen `features`-Key, der von
  älteren Releases übrig ist, entfernt es nicht mehr (siehe
  [Veraltete, ignorierte und interne Keys](#legacy)).
- **Du**, in einem beliebigen Texteditor.

<a id="editing"></a>

## Von Hand bearbeiten

Die Datei ist ein einziges JSON-Objekt. Keys, die du weglässt, bekommen ihren
Standardwert, und ein verschachtelter Block wie `previews` wird als Ganzes
gelesen. Bearbeite sie und starte dann das Relay neu: **Das Relay liest die
Datei einmal, beim Start.** Nichts, was ein laufendes Relay hält, ändert sich,
wenn du die Datei speicherst. Starte neu mit `oar restart` (globale
Installationen) oder mit
**🌄 Restart web relay** (Web-Relay neu starten) im [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart) einer Konversation.

- **Ein unbekannter Key** wird ignoriert und bleibt erhalten. Das Setup und
  die eigenen Schreibvorgänge des Relays lassen ihn stehen.
- **Ungültiges JSON** hält das Relay nicht auf. Es loggt `Failed to read
  config.json, using defaults.` und läuft mit den Standardwerten: Port 3333 und
  nur dieser Rechner. <kbd>Neu in 0.9.27</kbd> Das Token ist nicht betroffen: Es steht
  nicht in dieser Datei. Ein zweiter Leser, der den Datenordner wählt, fällt auf
  den Standardordner zurück. Das Relay rührt die kaputte Datei nicht an.
- **Ein falscher Wert** wird Key für Key behandelt. Die Standardwerte unten
  nutzt das Relay, wenn ein Timer oder ein Limit fehlt oder unbrauchbar ist.
  Die Tunnel und die Preview-Lane bleiben aus und loggen den Grund; das Relay
  selbst läuft weiter.
- **Die Befehlszeile gewinnt gegen die Datei**, für einen Lauf: `--port <number>`
  bei `node server/server.js` überschreibt `port` und wird nie in die Datei
  gespeichert. Ein `--port`, der keine Zahl von 1 bis 65535 ist, wird mit einer
  Warnung ignoriert. <kbd>Neu in 0.9.27</kbd> Ein `--token <value>` wird nur beim
  allerersten Start gelesen, wenn noch kein Token gespeichert ist, und wird zum
  Relay-Token; danach wird es mit einer Warnung ignoriert.

> [!WARNING]
> **Führ oar setup nicht auf einer Datei aus, die kein gültiges JSON ist**
>
> `oar setup` behandelt eine Datei, die es nicht parsen kann, als fehlend. Dann
> schreibt es eine neue `config.json` darüber, und jeder
> andere Key der alten Datei geht verloren. Repariere zuerst das JSON. Behalte
> eine Kopie einer Datei, die du von Hand bearbeitest.

<a id="network"></a>

## Netzwerk und Zugriff

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `authToken` | String | keiner | <kbd>Neu in 0.9.27</kbd> Entfallen. Eines, das hier bei einem Start gefunden wird, aus einer früheren Version oder von Hand wieder eingetragen, wird als Hash nach `relay-secrets.json` verschoben und aus der Datei genommen; eines, das von Hand wieder eingetragen wurde, wird als *The relay token was changed outside OAR* gemeldet. Siehe [Das Relay-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#relay-token). |
| `port` | Zahl | `3333` | Der HTTP- und WebSocket-Port, eine ganze Zahl von 1 bis 65535. |
| `localhostOnly` | Boolean | `true` | `true` bindet das Relay an `127.0.0.1`, sodass nur dieser Rechner es erreicht. Jeder andere Wert, auch `false`, `null`, `1` und `"yes"`, bindet an alle Schnittstellen (`0.0.0.0`), sodass dein LAN es erreicht. Nur `true` und der Text `"true"` (in beliebiger Schreibung) gelten als an; der Standardwert gilt nur, wenn der Key fehlt. Auf die Tunnel unten wirkt er nicht. |
| `remotePath` | String | `""` | Ein Pfadpräfix, wenn ein [Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29) das Relay unter einem Unterpfad ausliefert, z. B. `/oar`. Ein führender Schrägstrich wird ergänzt, abschließende Schrägstriche werden entfernt. Das Relay nimmt das Präfix von eingehenden Anfragen ab und setzt es in den Pfad des Anmelde-Cookies, den Socket-Pfad und die Adressen von Dateien und [geteilten Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29). |
| `trustProxy` | Express-Wert für `trust proxy` | `"loopback"` | Welche Proxys die `X-Forwarded-*`-Header setzen dürfen, denen das Relay glaubt. Die Client-Adresse (Rate-Limits, die [Anmeldesperre](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#protections), das [Zugriffsprotokoll geteilter Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#access-log)) sowie Host und Schema neuer geteilter Links werden darüber gelesen, sodass ein direkter Client sie nicht fälschen kann. <kbd>Neu in 0.9.27</kbd> Ebenso, ob das Anmelde-Cookie als `Secure` markiert wird: hinter einem Proxy, der HTTPS beendet, nur dann, wenn der Proxy hier vertrauenswürdig ist und `X-Forwarded-Proto: https` sendet. Der Standard passt zu einem Proxy oder Tunnel auf demselben Rechner. Nutze eine Hop-Anzahl (`1`), eine Adresse oder ein Subnetz (`"10.0.0.0/8"`) oder eine Liste davon, wenn ein Proxy auf einem anderen Host an das Relay weiterleitet ([Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#trustproxy)). |
| `allowedOrigins` | String-Array | `[]` | <kbd>Neu in 0.9.11</kbd> Zusätzliche Browser-Origins (Schema, Host und ein Port, der nicht der Standardport ist, z. B. `"https://relay.example.com"`), die die Live-Verbindung über Socket.IO neben der eigenen des Relays annimmt und die <kbd>Neu in 0.9.27</kbd> mit dem Anmelde-Cookie schreiben dürfen. Nötig für einen Proxy, der den `Host`-Header umschreibt. Siehe [Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#allowedorigins). |
| `publicHostnames` | String-Array | `[]` | Hostnamen, die das Relay selbst erreichen. Die Preview-Lane lehnt eine `previews.publicBaseUrl` auf einem davon ab (auch `localhost` und `127.0.0.1`), damit eine Preview-App nie ein Anmelde-Cookie mit dem Relay teilt. |
| `tunnelMarkerHeaders` | String-Array | `[]` | Zusätzliche Header-Namen, die der Edge eines [Tunnels](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) dem Verkehr hinzufügt. Eine Anfrage mit `cf-ray` oder einem dieser Header kann die Session-Worker-Pfade nicht erreichen (die Sockets, die die Worker deiner eigenen Agents nutzen und die nur auf diesem Rechner laufen). `cf-ray` steht immer auf der Liste. Ein kommagetrennter String geht auch. Die Namen in der Umgebungsvariable `COPILOT_TUNNEL_MARKER_HEADERS` (kommagetrennt) kommen hinzu; eine leere Liste hier schaltet sie nicht ab. |
| `pushVapidSubject` | String | `mailto:copilot-remote@example.com` | Die Kontaktadresse, die das Relay mit Web-Push-Anfragen an Push-Dienste schickt ([Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29)). Setz sie auf eine eigene `mailto:`-Adresse. |
| `sharedPresenceMaxPerConversation` | Zahl | `200` | Höchstzahl gezählter Live-Betrachter für den Link einer [geteilten Konversation](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#watchers). Mindestens 1. Ist sie erreicht, wird der am längsten untätige Betrachter entfernt, um Platz zu machen. |
| `sharedPresenceMaxGlobal` | Zahl | `5000` | Höchstzahl gezählter Live-Betrachter geteilter Links insgesamt, gleiche Regel. Nie niedriger als das Limit pro Konversation. |

Zur ersten Verbindung, zum Token und zum LAN-Zugriff siehe
[Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29).

<a id="turns"></a>

## Turns und Timer

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `processingTimeoutMs` | Zahl, ms | `600000` | Wie lange ein Turn ohne Lebenszeichen seines Workers bleiben darf, bevor das Relay ihn zurück in die Queue stellt. Es ist kein Limit für die Länge eines Turns. Ein Wert von 0 oder weniger nutzt den Standard. Siehe [Wenn ein Turn hängt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck). |
| `maxRequeueRetries` | Zahl | `5` | Wie oft eine Nachricht versucht werden darf, bevor sie endgültig fehlschlägt. Mindestens 1. Siehe [Erneutes Einreihen](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#requeue). |
| `openaiImageGenerateTimeoutMs` | Zahl, ms | `180000` | <kbd>Neu in 0.9.25</kbd> Wie lange ein [OpenAI-Image](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-failures)-Turn darauf wartet, dass OpenAI ein neues Bild erzeugt, den Stream der Vorschauen eingeschlossen, bevor er es noch einmal versucht und dann aufgibt. Über `300000` kann der HTTP-Client von Node eine Anfrage zuerst beenden: Er wartet höchstens 5 Minuten auf die Header der Antwort. Ein Wert von 0 oder weniger nimmt den Standard. Wird beim Start des Relays gelesen. |
| `openaiImageEditTimeoutMs` | Zahl, ms | `300000` | <kbd>Neu in 0.9.25</kbd> Dasselbe für eine Bearbeitung: einen Turn mit angehängten oder generierten Bildern. |
| `contextIndicatorMode` | `"default"` oder `"bar"` | `"default"` | Wie der Eingabebereich zeigt, wie voll der [Kontext](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#indicator) ist, als Linie entlang seiner Oberkante. `default` ist eine Linie über die volle Breite, deren Farbe von Grün nach Rot wandert, während sich der Kontext füllt. `bar` ist dieselbe Linie, die von links bis zum genutzten Anteil des Kontexts wächst. Jeder andere Wert, in beliebiger Schreibung, ist `default`. |

Die maximale Turn-Dauer, das Timeout für Hintergrund-Tasks und die
Stillstand-Überwachungen stehen nicht hier: siehe [Wenn ein Turn hängt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).

<a id="restart"></a>

## Neustarts und Herunterfahren

Kein Key hier steuert den eigenen Neustart des Relays ([**🌄 Restart web
relay**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart), `oar restart`); siehe
[Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29).

Vor 0.9.28 stellten `restartShutdownTimeoutMs`, `restartGracefulTimeoutMs`,
`restartSpawnTimeoutMs`, `restartRebindTimeoutMs`, `restartReadyCooldownMs`,
`restartMaxAttempts` und `restartRetryBackoffMs` den Neustart der Copilot CLI
einer Session ein, den nur die entfernte Extension-Engine nutzte. Sie werden
jetzt ohne Warnung ignoriert; du kannst sie löschen.

<a id="memory"></a>

## Arbeitsspeicher <kbd>Neu in 0.9.19</kbd>

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `heapLimitMb` | Zahl, MB | 60 % des RAM, von 2.048 bis 8.192 | Das Heap-Limit des Relays, eine ganze Zahl von mindestens 512. Jede Art, das Relay zu starten, liest es: `oar start`, der systemd-Dienst und der Windows-Autostart. Es gilt ab dem nächsten Start. Ein Wert, der keine ganze Zahl von mindestens 512 ist, wird mit einer Zeile im Log ignoriert; einer über dem RAM des Rechners oder über dem Speicherlimit eines Containers wird auf diesen Wert gesenkt. Ein `--max-old-space-size` in `NODE_OPTIONS` oder auf der `node`-Befehlszeile, die `server.js` startet, hat Vorrang. Siehe [Das Relay hatte keinen Speicher mehr](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#out-of-memory). |

<a id="workspace"></a>

## Workspace und Daten

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `workspaceRootAllowList` | String-Array | nicht gesetzt | Absolute Ordner, in denen [Konversationen starten dürfen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#folder), samt allem darin. Nicht gesetzt oder leer erlaubt jeden existierenden Ordner. Ein Eintrag, der kein existierender Ordner ist, wird geloggt und ausgelassen. Die Umgebungsvariable `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` gewinnt, wenn sie gesetzt ist. Siehe [Begrenzen, wo Chats starten dürfen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#allow-list). |
| `pipelineRoot` | string | nicht gesetzt | <kbd>Neu in 0.9.45</kbd> Der [Pipeline-Ordner](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#folder): der absolute Pfad eines vorhandenen Ordners (etwa `/home/dev/pipelines`; unter Windows mit Laufwerksbuchstaben oder Netzwerkfreigabe), in dem Skript-Schritte von Pipelines, Arbeitsordner von Executors mit Platzhaltern und Spiegeldateien liegen müssen, statt im Workspace-Stammordner. Nicht gesetzt: der Workspace-Stammordner. **Settings → Security → Pipeline folder** (Einstellungen → Sicherheit → Pipeline-Ordner) schreibt ihn und wendet ihn sofort an; von Hand bearbeitet, wird er beim nächsten Start gelesen. Die Umgebungsvariable `COPILOT_PIPELINE_ROOT` hat Vorrang, wenn sie gesetzt ist. |
| `dataDir` | String | `data/` neben dem Server | Wo die Datenbank und die Lock-Datei des Relays liegen, und <kbd>Neu in 0.9.17</kbd> `deepseek-claude`, der Claude-Code-Zustand von [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session)-Chats. Ein relativer Pfad zählt ab dem Ordner, der `config.json` enthält. Uploads folgen ihm nach `uploads/` darin; nur ein Relay auf dem Standard `data/` neben dem Server, ohne `COPILOT_WEB_RELAY_DATA_DIR`, behält sie in `uploads/` neben dem Server. `COPILOT_WEB_RELAY_DATA_DIR` gewinnt, wenn sie gesetzt ist. `oar start`, `oar restart` und der systemd-Dienst unter Linux setzen sie immer (auf `~/.oar/data`, `%APPDATA%\oar\data` oder deinen eigenen Wert), daher hat dieser Key für ein so gestartetes Relay keine Wirkung. Er ist für einen direkt gestarteten Checkout gedacht. Der Windows-Starter für den Autostart legt nur die Config-Datei fest, nicht diese Variable. |

<a id="db-backups"></a>

## Datenbank-Backups <kbd>Neu in 0.9.20</kbd>

Das Relay sichert seine Datenbank beim ersten Start jeder neuen Version, vor
den Migrationen; siehe [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
Die Keys stehen in einem Objekt, `dbBackups`:

```json
{
  "dbBackups": { "enabled": true, "keep": 2 }
}
```

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `dbBackups.enabled` | boolean | `true` | `false` stoppt das Backup beim Start einer neuen Version. `oar backup` funktioniert weiterhin. Jeder Wert außer `true` oder `false` wird als `true` verwendet, mit einer Zeile im Log. |
| `dbBackups.keep` | number | `2` | Wie viele der eigenen Backups des Relays bleiben, eine ganze Zahl von mindestens 1. Ein anderer Wert verwendet 2, mit einer Zeile im Log. Gelöscht werden nur Dateien, die das Relay selbst geschrieben hat. |
| `dbBackups.dir` | string | `backups/` im Zustandsordner; `server/backups/` in einem Git-Checkout | Ein anderer Backup-Ordner, als absoluter Pfad. Ein relativer Pfad wird abgelehnt: Es wird kein Backup geschrieben, und das Log, **ℹ️ About OAR** (Über OAR) und `oar doctor` sagen, warum. In den Datenordner selbst wird nie geschrieben. `oar uninstall --purge` löscht keinen Ordner außerhalb des Zustandsordners. |

<a id="providers"></a>

## Provider-CLIs

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `cliBinaries` | Objekt | vom Relay geschrieben | Pfade zu Provider-CLIs, nach Provider: `claude` und `grok`. Das Relay schreibt ihn, wenn eine Installation aus **Settings** einen Pfad ermittelt, und nutzt ihn beim nächsten Start, damit dasselbe Programm wieder gefunden wird. Du kannst einen Pfad von Hand setzen. Ein Eintrag, der keine ausführbare Datei ist, wird geloggt und ignoriert. Andere Namen, auch `copilot`, werden nicht genutzt. |
| `sdkPath` | String | erkannt | Pfad zur `index.js` des Copilot SDK. Die Suche nach einer installierten Copilot CLI entfällt nur, wenn `sdkPath` und `cliPath` beide gesetzt sind. Allein wählt er außerdem die Version, deren SDK die Copilot-Worker bekommen. Ein `COPILOT_SDK_PATH` in der Umgebung des Relays hat für die Worker Vorrang vor beiden. |
| `cliPath` | String | erkannt | Pfad zum Runtime-Einstieg der Copilot CLI (`app.js`). Wird mit `sdkPath` genutzt, für die eigene Nutzung der Runtime durch das Relay. Die Worker übernehmen ihn nicht: Sie starten die `app.js` neben ihrem SDK-Ordner. |
| `sdkVersion` | String | neueste gefundene | Eine genaue Version wie `1.0.63`. Die Suche nach einer installierten Copilot CLI akzeptiert dann nur diese Version. Wird ignoriert, wenn `sdkPath` und `cliPath` beide gesetzt sind. |

Diese Keys zählen dort, wo das Relay selbst mit der installierten Copilot CLI
spricht, z. B. um [vorhandene Copilot-Sessions zu importieren](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#import) und Modelle aufzulisten. Die Suche
schaut in den Paket-Cache der Copilot CLI (`COPILOT_PKG_DIR` fügt einen Ordner
hinzu, der zuerst durchsucht wird). Siehe [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29).

<a id="previews"></a>

## Previews

Der Block `previews` schaltet die [Preview-Lane](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#config) ein: einen zweiten Listener auf eigenem
Port und Hostnamen, der lokale Dev-Server und Ordner veröffentlicht. Einrichtung,
Hostnamen und der vorgelagerte Proxy stehen auf der
[Seite des Preview-Tools](https://github.com/oar-sh/oar/wiki/preview-%28DE%29#setup).

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `previews.enabled` | Boolean | `false` | Schaltet die Lane ein. Nur `true` zählt. |
| `previews.port` | Zahl | `port` des Relays + 1 | Der Port des Preview-Listeners. Mindestens 1024 und nicht der Port des Relays; `0` wählt bei jedem Start einen freien Port. |
| `previews.bindHost` | String | `127.0.0.1` | Die Adresse, an die der Listener bindet. Eine Adresse, die kein Loopback ist, braucht `previews.allowPublicBind`. |
| `previews.allowPublicBind` | Boolean | `false` | Erlaubt einen `previews.bindHost`, der kein Loopback ist. Jede Preview ist dann ohne den vorgelagerten Proxy aus dem Netzwerk erreichbar. |
| `previews.publicBaseUrl` | String | keiner | Die öffentliche `http(s)`-Adresse der Lane. Pflicht, wenn Previews an sind. Ihr Hostname muss sich von dem des Relays unterscheiden (siehe `publicHostnames`). Ein abschließender Schrägstrich wird entfernt. |
| `previews.allowedTargetHosts` | String-Array | `[]` | Hosts außer diesem Rechner, auf die eine Port-Preview zeigen darf, z. B. die Adresse eines Containers oder einer VM. |
| `previews.maxLive` | Zahl | `8` | Höchstzahl gleichzeitiger Previews für das ganze Relay. Ein Wert, der keine ganze Zahl ab 0 ist, nutzt 8. <kbd>Neu in 0.9.32</kbd> `0` heißt: keine neuen Previews; vorher hieß es 8. Der Wert ist nur der Startwert von **Maximum live previews** (Maximale Zahl an Live-Previews) in **Settings → Previews** (Einstellungen → Previews): Sobald du diesen Schieberegler speicherst, gilt der Schieberegler. |

Schlägt eine dieser Regeln fehl, während Previews an sind, loggt das Relay
`PREVIEW
LANE disabled` mit dem Grund, lässt die Lane aus und läuft weiter.

Diese Umgebungsvariablen überschreiben die passenden Keys:
`COPILOT_PREVIEWS_ENABLED` (`1`, `true`, `0`, `false`), `COPILOT_PREVIEWS_PORT`,
`COPILOT_PREVIEWS_BIND_HOST`, `COPILOT_PREVIEWS_PUBLIC_BASE_URL` und
`COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` (kommagetrennt).

<a id="tunnels"></a>

## Tunnel

Zwei Tunnel können das Relay von außerhalb deines Netzwerks erreichbar machen.
Sie sind unabhängig voneinander und können gleichzeitig laufen. Beide sind
standardmäßig aus, und ein verwalteter Tunnel, dem ein Pflichtwert fehlt,
bleibt aus und loggt den Grund.

<a id="ssh-tunnel"></a>

### sshTunnel

Ein Reverse-SSH-Tunnel zu einem Server von dir. Siehe [SSH-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29).

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `sshTunnel.mode` | `"disabled"` oder `"managed"` | `"disabled"` | Mit `managed` startet das Relay den Tunnel und startet ihn bei Bedarf neu. |
| `sshTunnel.required` | Boolean | `false` | Solange der verwaltete Tunnel nicht verbunden ist, auch bevor er sich zum ersten Mal verbindet und wenn ein Pflichtwert fehlt, nimmt das Relay keine Nachrichten aus der Queue. |
| `sshTunnel.user` | String | keiner | Der SSH-Benutzer auf dem Server. Pflicht im verwalteten Modus. |
| `sshTunnel.host` | String | keiner | Hostname oder Adresse des Servers. Pflicht im verwalteten Modus. |
| `sshTunnel.remotePort` | Zahl | keiner | Der Port, der sich auf dem Server öffnet (1 bis 65535). Pflicht im verwalteten Modus. |
| `sshTunnel.remoteBind` | `"loopback"` oder `"public"` | `"loopback"` | Ob der entfernte Port nur auf dem Server selbst offen ist oder auf allen seinen Schnittstellen. Unabhängig von `localhostOnly`. |
| `sshTunnel.command` | String | `ssh` | Das SSH-Programm. Nutze einen Namen auf dem `PATH` oder einen absoluten Pfad: Ein relativer Pfad zählt ab dem Programmordner des Relays. |
| `sshTunnel.identityFile` | String | keiner | Der private Key, der genutzt wird; `~` wird aufgelöst. Ohne ihn nutzt SSH seinen Agent oder die Standard-Keys. |
| `sshTunnel.autoReclaimPort` | Boolean | `true` | Ist der entfernte Port schon belegt, auf dem Server aufräumen und es erneut versuchen. Nur `false` schaltet es ab. |
| `sshTunnel.reclaimStaleSshSessions` | Boolean | `false` | Beim Aufräumen auch deine eigenen SSH-Sessions auf dem Server beenden, in denen nichts läuft. |
| `sshTunnel.remoteCleanupCommand` | String | eingebaut | Dein eigener Aufräumbefehl, der statt des eingebauten auf dem Server läuft. |

<a id="cloudflared-tunnel"></a>

### cloudflaredTunnel

Führt Cloudflares `cloudflared` aus, das du selbst installierst; OAR liefert es nicht mit. Siehe [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29).

| Key | Typ | Standard | Was er tut |
|---|---|---|---|
| `cloudflaredTunnel.mode` | `"disabled"` oder `"managed"` | `"disabled"` | Mit `managed` führt das Relay `cloudflared` aus. `COPILOT_CLOUDFLARED_MODE` überschreibt ihn. |
| `cloudflaredTunnel.required` | Boolean | `false` | Solange der verwaltete Tunnel nicht verbunden ist, auch wenn ein Pflichtwert fehlt, nimmt das Relay keine Nachrichten aus der Queue. |
| `cloudflaredTunnel.token` | String | keiner | Das Token deines eigenen Cloudflare-Tunnels. Pflicht im verwalteten Modus. `COPILOT_CLOUDFLARED_TOKEN` überschreibt ihn. |
| `cloudflaredTunnel.binary` | String | `cloudflared` | Das Programm, als absoluter Pfad oder als Name, der auf dem `PATH` gesucht wird. `COPILOT_CLOUDFLARED_BINARY` überschreibt ihn. |
| `cloudflaredTunnel.extraArgs` | String-Array | `[]` | Argumente, die nach `cloudflared tunnel run --token <token>` angehängt werden. |

<a id="ui-and-env"></a>

## Einstellungen in der Weboberfläche und der Umgebung

**Einstellungen in der Weboberfläche stehen nicht in dieser Datei.**
Provider-Schalter und Keys, die Modelllisten sowie die [maximale Turn-Dauer und das Timeout für Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) liegen in der
Datenbank des Relays, im Datenordner. Die Datei enthält, was das Relay braucht,
bevor sich die Datenbank öffnet (den Datenordner, den Port, das Token), und
Fakten über den Rechner (CLI-Pfade, Tunnel). Das Einzige, was die
Oberfläche in die Datei schreibt, ist `cliBinaries`. <kbd>Neu in 0.9.17</kbd> Auch
DeepSeek hat hier keinen Key: Sein API-Key, seine Basis-URL und sein Budget
werden aus **Settings → Providers → DeepSeek** (Einstellungen → Provider →
DeepSeek) in die Datenbank gespeichert.

**Umgebungsvariablen.** Die vollständige Liste steht unter
[Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29). Wo es für einen
Key eine Variable gibt, gewinnt die Variable gegen die Datei: `COPILOT_WEB_RELAY_DATA_DIR`
(`dataDir`), `COPILOT_WORKSPACE_ROOT_ALLOW_LIST`, `COPILOT_CLOUDFLARED_*` und
`COPILOT_PREVIEWS_*` (in ihren Abschnitten aufgeführt). `COPILOT_TUNNEL_MARKER_HEADERS`
ist die Ausnahme: Ihre Namen kommen zu `tunnelMarkerHeaders` hinzu. Die
Option `--port` gewinnt für einen Lauf gegen beide.
`COPILOT_WEB_RELAY_CONFIG` selbst ist unter [Wo die Datei liegt](#location) beschrieben.

<a id="example"></a>

## Ein Beispiel

Alle Werte sind erfunden. Lösch die Blöcke, die du nicht nutzt.

```json
{
  "port": 3333,
  "localhostOnly": false,
  "remotePath": "",
  "trustProxy": "loopback",
  "allowedOrigins": [],
  "publicHostnames": ["relay.example.com"],
  "tunnelMarkerHeaders": ["x-edge-request-id"],
  "processingTimeoutMs": 600000,
  "maxRequeueRetries": 5,
  "contextIndicatorMode": "bar",
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"],
  "dataDir": "data",
  "cliBinaries": {
    "claude": "/home/dev/.local/bin/claude",
    "grok": "/home/dev/.grok/bin/grok"
  },
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "allowPublicBind": false,
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  },
  "sshTunnel": {
    "mode": "managed",
    "required": false,
    "user": "ubuntu",
    "host": "vps.example.com",
    "remotePort": 4444,
    "remoteBind": "loopback",
    "identityFile": "~/.ssh/id_ed25519"
  },
  "cloudflaredTunnel": {
    "mode": "disabled",
    "token": "",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

<a id="legacy"></a>

## Veraltete, ignorierte und interne Keys

Findest du einen davon in einer Datei, kannst du ihn stehen lassen oder löschen:

| Key | Was er ist |
|---|---|
| `features` | Seit 0.9.28 ignoriert: Die Schalter, die er enthielt, sind immer an, und ein Relay, dessen Key noch „aus“ sagt, meldet das einmal beim Start in seinem Log. Frühere Versionen kopierten ihn in die Datenbank und entfernten ihn aus der Datei. Siehe [Funktionen](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#features). |
| `sshTunnel.enabled`, `cloudflaredTunnel.enabled` | Alte Form von `mode`. `true` bedeutet `managed` und wird nur gelesen, wenn `mode` weder `disabled` noch `managed` ist. |
| `pollIntervalMs` | Wird in neue Dateien geschrieben, aber das Relay liest ihn nicht. Er hat keine Wirkung. |
| `conversationSessionMode` | `isolated` oder `shared`. Wird in neue Dateien geschrieben. Das Relay speichert den Wert in jedem Session-Datensatz und meldet ihn in seinem Status, aber nichts in OAR verhält sich bei einem der Werte anders. Für dich hat er keine Wirkung. |
| `cliPort`, `model` | Seit 0.9.28 ohne Warnung ignoriert. Sie wurden von einem eigenständigen, von Hand gestarteten Modus gelesen, der entfernt wurde. Ein `cliPort` hält die Preview-Lane nicht mehr von seinem Port fern. |
| `restartShutdownTimeoutMs`, `restartGracefulTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`, `restartReadyCooldownMs`, `restartMaxAttempts`, `restartRetryBackoffMs` | Seit 0.9.28 ohne Warnung ignoriert; siehe [Neustarts und Herunterfahren](#restart). |
| `host` | Nur von den Session-Workern gelesen, um die Adresse zu bilden, die sie nutzen; der eigene Listener des Relays ignoriert ihn (siehe `localhostOnly`). Lass ihn weg. |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/config-json/">oar.sh/de/docs/reference/config-json/</a>. Änderungen hier werden überschrieben.</sub>
