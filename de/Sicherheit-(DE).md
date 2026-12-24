<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Security) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Für ein Relay steht eine Person ein: du. Seit 0.9.27 hat alles andere, was mit
dem Relay spricht, eigene Zugangsdaten mit weniger Reichweite. Agents bekommen
ein eigenes Token, jeder Browser hält eine Session statt des Relay-Tokens, und
gekoppelte Relays melden sich mit Keys an. Diese Seite sagt, was jedes davon
darf, was du unter **Settings → Security** (Einstellungen → Sicherheit) siehst
und was noch offen ist. Was ein Relay überhaupt offenlegt, steht in
[Sicherheit im Überblick](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29).

<a id="credentials"></a>

## Wer was besitzt

| Zugangsdaten | Wer sie besitzt | Was sie öffnen |
|---|---|---|
| Das Relay-Token | Du, in deinem Passwortmanager. Das Relay behält nur seinen Hash | Alles. Du meldest damit einen Browser an und koppelst damit Relays |
| Eine Browser-Session | Jeder angemeldete Browser, in seinem Cookie, mit einem Proof-Key im Speicher der Seite | Was du in der Web-Oberfläche tun kannst |
| Ein Agent-Token | Jede Session (`OAR_AGENT_TOKEN`) und der Befehl `oar` | Die Routen, die Agents brauchen, keine von deinen |
| Ein Relay-Key | Ein gekoppeltes Relay, ein Key pro Richtung | Nur die Routen, über die Relays einander aufrufen |
| Ein Anmeldelink | Wem du ihn gibst, einmal, für 10 Minuten | Eine neue Browser-Session |
| <kbd>Neu in 0.9.39</kbd> Ein Browser-Verknüpfungs-Key | Eine [verknüpfte Browser-Erweiterung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29) auf dem Rechner des Relays. Das Relay behält nur seinen Hash | Den Socket der Erweiterung, sonst nichts |

<a id="agent-tokens"></a>

## Was Agents dürfen und was deins ist

Die Umgebung jeder Session bekommt `OAR_AGENT_TOKEN`, ein Token, das an die
Konversation dieser Session gebunden ist. Der Worker der Session, ihre CLI und
ihre Tools sowie die eigenen Agent-Tools von OAR rufen das Relay damit auf.
Agents finden das Relay-Token nirgends mehr: nicht in der Umgebung, der
Befehlszeile, `config.json`, den Logs oder einem Verlauf.

Ein Agent-Token darf:

- Sessions, Einstellungen und Verbrauch lesen;
- <kbd>Neu in 0.9.47</kbd> einer Session Prompts nur über `relay_tool` `send` schicken
  (siehe [Prompts von Agents und Skripten](#prompts));
- <kbd>Neu in 0.9.47</kbd> nur für seine eigene Session und die Sessions, die es
  gestartet hat: einen Turn, einen Sub-Agent oder eine Hintergrundaufgabe
  stoppen, sie archivieren, kompaktieren, neu starten und umbenennen, ihren
  Workspace-Stammordner oder Entwurf ändern und sie in eine bestehende
  [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) verschieben oder aus einer heraus.
  Bei jeder anderen Session antworten diese mit 403 und ändern nichts:
  `AUTH_RELAY_TOOL_REQUIRED` nennt die Aktion von `relay_tool`, die es nach
  der Regel für Agents tut (`update_session`, `archive`, `stop`), der Rest
  gehört dir;
- seine eigenen Turns ausführen;
- <kbd>Neu in 0.9.46</kbd> Modus, Modell, Reasoning-Effort, Auto-Kompaktierungsfenster
  oder Thinking einer Session nur über `relay_tool` `update_session` ändern,
  nach der Regel für Agents: Die Route, die der Eingabebereich benutzt,
  antwortet einem Agent-Token mit 403 `AUTH_RELAY_TOOL_REQUIRED`;
- eigene Rückfrage- und Plan-Karten aufstellen;
- <kbd>Neu in 0.9.47</kbd> dir mit `relay_tool` `notify` in Telegram schreiben, nur
  über die [Bots, die mit seiner eigenen Session verknüpft sind](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#notify),
  höchstens 10 Nachrichten pro Session in einer Stunde (429
  `NOTIFY_RATE_LIMITED`). Eine archivierte oder Import-Session wird
  abgelehnt. Welche Verknüpfung was schickt, stellst allein du ein;
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29), Relay-Ereignisse
  und Zeitpläne nutzen;
- Dateien, Laufwerke, Git und Uploads nutzen, und die
  [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29) seiner eigenen Konversation;
- <kbd>Neu in 0.9.34</kbd> über `relay_tool` eine neue Gruppe nur mit deiner
  [Erlaubnis](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups) anlegen;
- [einen Neustart des Relays einreihen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#queued),
  mit einem Grund, und ihn abbrechen.

Diese Dinge gehören nur dir, und ein Agent-Token bekommt
`403 AUTH_PERSON_REQUIRED`:

- **jede Rückfrage-Karte beantworten oder schließen**, auch eine gewöhnliche
  aus einer anderen Konversation, eine
  [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check) (Sicherheitsprüfung),
  eine Freigabekarte oder eine Plan-Karte. `answer_question` von `relay_tool`
  sagt *Only the person can answer questions; ask them in the relay UI*;
- die [Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox);
- Einstellungen, Provider-Anmeldungen, Kopplungen, Push-Geräte und geteilte
  Links;
- eine Session löschen sowie Gruppen anlegen, umbenennen oder löschen;
- ein sofortiger Neustart, ein einfaches Herunterfahren, Updates und
  Installationen;
- die Live-Verbindung der Web-Oberfläche.

Das Token einer Session handelt nur für diese Session: `relay_tool` lehnt einen
Aufruf für eine andere Konversation ab (`AUTH_CONVERSATION_MISMATCH`), und ein
Agent startet neue Sessions nur über `create_session` von `relay_tool`, wo dein
**Allow** (Erlauben) und die Obergrenze für Sessions gelten. Setzt ein Agent
`owner_approved`, ignoriert das Relay es.

Skripte, die du auf dem Relay-Host ausführst, nutzen dieselben Tokens:
innerhalb einer Session `Authorization: Bearer $OAR_AGENT_TOKEN`; außerhalb
gibt [`oar agent-token`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#agent-token) ein Token
aus. Keins von beiden ist das Relay-Token. Ein Skript, das kein Token schickt,
bekommt `401` *The relay token is no longer in the config; use
OAR_AGENT_TOKEN*.

<a id="prompts"></a>

### Prompts von Agents und Skripten <kbd>Neu in 0.9.47</kbd>

Ein Agent schickt einer Session Prompts nur über `relay_tool` `send` (Relay
"this" und die ID der Session), wo der Schleifenschutz, die Hop- und
Ratenlimits, die Karte des Ask-Modus und die Modellprüfung gelten. Ein
direktes `POST /api/message` mit einem Agent-Token und ein Wechsel der
Abrechnung mit einer Nachricht antworten `403
AUTH_RELAY_TOOL_REQUIRED`, bevor irgendetwas gespeichert, umgeschaltet oder
aus dem Archiv geholt wird: für jede Session, die eigene des Agents
eingeschlossen, und für das Token, das `oar agent-token` ausgibt. Eine
Nachricht `cd …` an eine Session, die nicht die eigene des Agents ist oder
eine, die er gestartet hat, wird genauso abgelehnt.

Ein Skript auf dem Relay-Host kann `relay_tool` ebenfalls nutzen: das Token
von `oar agent-token` auf `POST /api/remote-relays/tool` mit
`{ "conversationId": "<the session it acts for>", "action": "send", "args": { "relay": "this", "session": "<the target>", "text": "…" } }`.
Das funktioniert, solange **Agents may start and use sessions on this relay**
an ist.

**Direct prompts from host scripts** (Direkte Prompts aus Host-Skripten) in
**Settings → Security** (Einstellungen → Sicherheit), standardmäßig aus,
lässt dieses Token, und kein Token einer Session, einer Session selbst mit
`POST /api/message` Prompts schicken. Ein solcher Prompt umgeht den
Schleifenschutz, die Hop- und Ratenlimits, die Karte des Ask-Modus und die
Modellprüfung. Er wird so eingereiht, wie die Session steht: Ein Modell, eine
Effort-Stufe, ein Modus, ein Provider oder eine Abrechnung, die von denen der
Session abweichen, eine Kontextstufe oder Bildoptionen antworten `409
HOST_SCRIPT_SEND_CHANGE`, eine archivierte Session `409 HOST_SCRIPT_SEND_ARCHIVED`,
und nichts wird gespeichert. Eine beschäftigte Session bekommt ihn so, wie
sie einen Prompt von dir bekommt. Das Relay liest den Schalter bei jedem
Senden, also gilt eine Änderung sofort; nur du kannst ihn sehen oder ändern.
Solange er an ist, kann jeder Prozess auf dem Host, der `oar agent-token`
ausführen kann, deinen Sessions Prompts schicken, darunter ein Agent mit einer
Shell.

<a id="browser-sessions"></a>

## Browser-Sessions

Bei der Anmeldung wird das Relay-Token einmal, im Anmeldefeld oder über eine
Anmeldeadresse, gegen eine Session dieses Browsers getauscht. Danach hält das
Cookie des Browsers die Session, nie das Token, und das Relay behält davon nur
einen Hash.

- **Lebensdauer.** Eine Session hält 30 Tage nach ihrer letzten Nutzung und
  höchstens 400 Tage. Das Relay behält höchstens 50; eine neue verdrängt die,
  die am längsten nicht benutzt wurde.
- **Der Proof-Key.** Bei der Anmeldung bekommt die Seite außerdem ein
  zweites Geheimnis, das sie in ihrem eigenen Speicher behält und mit jeder
  Anfrage schickt. Ein Browser schickt das Cookie des Relays an jeden Port des
  Relay-Hosts, ein Dev-Server, den ein Agent dort betreibt, bekommt es also,
  wenn du diesen Server öffnest. Ohne den Proof-Key öffnet das Cookie nichts
  außer den Anhängen, erzeugten Bildern und Medien, die ein Browser von sich
  aus lädt (siehe [Grenzen dieses Schutzes](#not-closed)). Löschst du die
  Website-Daten im Browser, ist der Key weg: Dieser Browser meldet sich erneut
  an.
- **Der Key bleibt beim Relay.** Die Seite schickt den Proof-Key nur an die
  eigene Adresse des Relays, Port eingeschlossen, unter `/api/`. Ein Bild, das
  ein Agent von einer anderen Adresse in eine Antwort setzt, auch von einem
  anderen Port des Relay-Hosts, bekommt ihn nie und hat im Viewer kein 🖍️.
- **Dateien nach Pfad.** Eine Datei, die die Seite über ihren Pfad öffnet (ein
  Bild, ein Video, ein Download, ein PDF in einem neuen Tab), trägt eine
  Dateiberechtigung, `k`, in ihrer Adresse. Die Seite fordert sie mit ihrem
  Proof-Key an. Sie öffnet genau diese eine Datei, nur zusammen mit dem Cookie
  dieses Browsers, für höchstens 10 Minuten, und die Seite erneuert sie bei
  Bedarf, ein langes Video läuft also weiter. Ein aus der Seite kopierter
  Dateilink funktioniert danach nicht mehr. Ein falsches oder abgelaufenes `k`
  bekommt `403
  AUTH_FILE_CAPABILITY`, dieselbe Antwort für jeden Pfad, und verrät so nichts
  über die Dateien.
- **Medienadressen tragen ein Tag.** Die
  [Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery) gibt jede Adresse mit
  einem Tag `t` aus; eine Medienadresse ohne ihr Tag bekommt `404`, egal wer
  fragt, ein kopiertes Cookie kann also nicht durch die Medien wandern. Das Tag
  läuft nicht ab, aber wird `relay-secrets.json` ersetzt, funktionieren alte
  Medienadressen nicht mehr und die Galerie gibt neue aus.
- **Browser aus der Zeit vor 0.9.27** halten das Token in ihrem Cookie. Dieses
  Cookie öffnet nichts mehr: Beim Start der Seite tauscht sie das Cookie einmal
  gegen eine Session und ihren Proof-Key, ohne das Anmeldefeld. Ein Tab, der
  seit der Zeit vor dem Update offen ist, führt die alte Seite aus und muss
  einmal neu geladen werden.
- **Abgemeldet.** Ein Browser, dessen Session nicht mehr gilt, zeigt auf seiner
  Anmeldeseite *This browser was signed out*; eine Benachrichtigung, die du von
  dort aus beantwortest, sagt *Signed out, open OAR*.
- **Skripte erzeugen keine Sessions.** Eine Anfrage mit dem Relay-Token in
  einem Header `Authorization` handelt als du, ohne Session, und fügt der Liste
  nie einen Browser hinzu.

<a id="settings"></a>

### Settings → Security

Bei **Settings → Security** geht es darum, wer dieses Relay nutzen kann.
Agents und gekoppelte Relays können es nicht öffnen.

- **Browsers signed in** (Angemeldete Browser) listet jeden Browser mit einer
  Session hier, diesen zuerst und markiert mit *this browser* (dieser Browser):
  seinen Namen, der aus dem Browser und dem System stammt, die er gemeldet hat,
  bis du ihn mit **Rename** (Umbenennen) änderst; wann und wie er sich angemeldet hat
  (das Relay-Token, ein Anmeldelink, das Terminal oder übernommen aus der Zeit
  vor den Sessions), wann er zuletzt gesehen wurde und seine letzte Adresse.
  Ein Browser, dessen letzte Anfrage das Relay von dessen eigenem Host über
  einen Proxy oder Tunnel dort erreicht hat, zeigt *this host (forwarded for
  …)* (dieser Host, weitergeleitet für …), mit der weitergeleiteten Adresse in
  Klammern.
- **Sign out** (Abmelden) in einer Zeile beendet die Session dieses Browsers
  sofort, schließt seine Live-Verbindung und stoppt seine
  Push-Benachrichtigungen. **Sign out all other browsers** (Alle anderen
  Browser abmelden) behält nur diesen; **Sign out this browser** (Diesen
  Browser abmelden) zeigt hier das Anmeldefeld. Jeder fragt vorher.

<a id="new-signins"></a>

### Hinweise auf neue Anmeldungen

Meldet sich ein Browser mit dem Relay-Token, einem Anmeldelink oder über das
Terminal an, erfährt das jeder andere angemeldete Browser, bevor die Anmeldung
abgeschlossen ist:

- eine einzige Zeile im Banner unter dem Header, egal wie viele es sind: *New
  browser signed in: <name>, <address>, via …*, mit **Sign it out** (Abmelden)
  und **Got it** (Verstanden), oder *3 new browsers signed in (latest: …)*.
  **Show all** (Alle zeigen) öffnet die Liste über der Konversation, jeden
  Browser damit, wie und wann er sich angemeldet hat, und mit **Sign it out**;
  ein einziges **Got it** blendet sie alle aus;
- eine Push-Benachrichtigung *New browser signed in*, auch während ein Gerät
  die App offen hat, an jedes Gerät, das eine andere Session als die neue hält.
  Sie hat eine Aktion **Sign it out**, und ein Tippen öffnet **Settings →
  Security**. Mehrere innerhalb von 5 Minuten ersetzen einander. Der Schalter
  heißt **A new browser signed in** (Ein neuer Browser hat sich angemeldet)
  unter [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29) (Einstellungen → Benachrichtigungen).

Eine Anmeldung, die das Relay von dessen eigenem Host über einen Proxy oder
Tunnel dort erreicht, zeigt *this host*, mit der weitergeleiteten Adresse in
Klammern, nie diese Adresse allein.

Das Relay behält die Hinweise 7 Tage. Jeder Browser blendet sie nur für sich
selbst aus, eine neue Session kann ihre eigene Anmeldung also nicht vor den
anderen verbergen. Ein Browser, der sich erneut anmeldet, sieht die Hinweise
der letzten 7 Tage wieder, auch die, die er ausgeblendet hatte. Der Hinweis auf
eine Anmeldung über das Terminal bleibt, solange jener Browser angemeldet ist,
egal wie viele Anmeldungen folgen.

<a id="another-device"></a>

## Weiteres Gerät anmelden

Auf einem Handy musst du das Relay-Token nicht mehr eintippen.

1. Öffne in einem angemeldeten Browser **Settings → Security → Sign in another
   device** (Einstellungen → Sicherheit → Weiteres Gerät anmelden) und drück
   **Make a sign-in link** (Anmeldelink erstellen).
2. Öffne den Link auf dem anderen Gerät, oder drück **Show QR code** (QR-Code
   zeigen) und scanne ihn mit der Kamera jenes Geräts.

Der Link (`…/?signin=…`) meldet einen Browser an, einmal, innerhalb von
10 Minuten. Der Tab zeigt, wie lange er noch gilt. Wer ihn zuerst öffnet, wird
angemeldet, zeig oder schick ihn also nur dorthin, wo nur du ihn sehen kannst.
Der QR-Code verschwindet wieder nach einer Minute, wenn du die Seite verlässt
oder die Einstellungen schließt, sobald der Link benutzt oder abgelaufen ist,
und bei **Hide QR code** (QR-Code ausblenden). Ein neuer Link beendet den
vorigen, und ein Neustart des Relays beendet ihn ebenfalls.

Auf dem Relay-Host gibt [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#url)
einen solchen Link und seinen QR-Code in einem Terminal aus, für die Adresse,
die ein Handy erreicht. Das Relay erzeugt höchstens 3 davon in 10 Minuten, und
ein neuer ersetzt den vorigen, der dann nicht mehr funktioniert; der Befehl
sagt das. Die Liste der Browser sagt *from the terminal (oar url --sign-in)*
bei einem Browser, der sich so angemeldet hat.

Zwei Relays, die unter demselben Hostnamen mit verschiedenen Ports erreicht
werden (`host:3333`, `host:3334`), teilen sich in einem Browser ein
Anmelde-Cookie und melden sich gegenseitig ab. Gib jedem einen eigenen
Hostnamen.

<a id="relay-token"></a>

## Das Relay-Token

Das Relay-Token sind die Zugangsdaten der Person: Bewahre es in deinem
Passwortmanager auf. Das Relay behält nur seinen Hash, in `relay-secrets.json`
im Datenordner; siehe
[Wo Geheimnisse liegen](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#secrets). Neue
Tokens beginnen mit `oaro1_`; ein Token aus einer früheren Version funktioniert
weiter.

- **Es wird einmal angezeigt.** [`oar setup`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#setup)
  zeigt in einem Terminal ein neues Token einmal an, mit einem Anmeldelink und
  einem QR-Code. Ohne Terminal (ein Dienst, ein Skript, ein Agent) gibt nichts
  ein Token aus, denn diese Ausgabe landet in Logs, die Agents lesen können.
- **`oar url` gibt kein Token aus.** Das Relay kann es nicht: Es hat nur den
  Hash.
- **Verloren?** Melde ein weiteres Gerät von einem Browser aus an, der noch
  angemeldet ist, oder ersetze das Token. Ist kein Browser mehr angemeldet,
  führ `oar setup --new-token` in einem Terminal auf dem Relay-Host aus.

<a id="rotate"></a>

### Ein neues Relay-Token erzeugen

**Settings → Security → Relay token** (Einstellungen → Sicherheit → Relay-Token)
sagt, ob ein Token gesetzt ist, dass das Relay nur seinen Hash behält und wann
es erzeugt oder zuletzt ersetzt wurde. **Generate new relay token** (Neues
Relay-Token erzeugen) fragt erst, *The current token stops working at once.
Signed-in browsers stay signed in; agents keep working.*, und zeigt dann das
neue Token einmal an:

- verborgen, bis du **Show** (Anzeigen) drückst, mit **Save in password
  manager** (Im Passwortmanager speichern), worauf dein Passwortmanager
  anbietet, es unter dem Namen des Relays zu behalten, mit **Copy** (Kopieren)
  und mit **Copy pairing link** (Kopplungslink kopieren);
- wann das alte Token zuletzt von etwas anderem als einer Browserseite benutzt
  wurde, etwa einem Skript oder einem älteren gekoppelten Relay, und von
  welcher Adresse;
- die gekoppelten Relays, die noch mit dem alten Token aufrufen, jedes mit
  **Open there** (Dort öffnen), das unter **Settings → Relays** jenes Relays
  **Add a relay** (Relay hinzufügen) bereit für den Kopplungslink öffnet.
  Relays, die sich mit einem Key anmelden, funktionieren weiter und stehen
  nicht in der Liste.

Schließt du den Dialog, wird das Token aus der Seite entfernt. Leere deine
Zwischenablage nach dem Einfügen: Der Verlauf der Zwischenablage behält es.

Was sich sofort ändert: Das alte Token funktioniert nicht mehr. Angemeldete
Browser bleiben angemeldet, Agents, ihre Tokens und die Session-Worker laufen
weiter, und gekoppelte Relays mit Key funktionieren weiter. Ein Skript, das das
alte Token geschickt hat, braucht das neue, oder besser `OAR_AGENT_TOKEN`. In
einem Terminal tut `oar setup --new-token` dasselbe, nachdem du `NEW` getippt
hast, und startet das Relay neu.

Ein Relay, das 0.9.26 oder älter über `oar copilot` gestartet hat, oder eines,
das mit einem manuellen `--token` gestartet wurde, behält das alte Token in der
Befehlszeile seines Supervisors, bis es einmal gestoppt und gestartet wird. Tu
das, bevor du ein neues Token erzeugst; siehe
[Upgrade-Hinweise](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-27).

<a id="banner"></a>

### Das Banner und der Punkt bei Recommended

Nach dem Update auf 0.9.27 sagt ein Banner unter dem Header *Your relay token
was readable by agents until this version. Generate a new one.* **Generate new
token** (Neues Token erzeugen) öffnet den Dialog oben; **Dismiss** (Schließen)
blendet es aus, einmal für das ganze Relay. Solange ein neues Token noch
empfohlen ist, nachdem du das Banner geschlossen hast, behält der Tab
**Security** einen kleinen Punkt und die Zeile des Tokens eine Markierung
*Recommended* (Empfohlen), bis du das Token ersetzt.

Das Banner sagt auch *The relay token was changed outside OAR*, wenn sich das
Token geändert hat, ohne dass das Relay es getan hat: ein `authToken`, das
wieder in `config.json` steht, oder eine geänderte `relay-secrets.json`.
Schließ es, wenn du es warst; erzeuge sonst ein neues Token. Nur deine eigene
angemeldete Seite zeigt es, nie eine geteilte Ansicht.

<a id="protected-files"></a>

## Dateien, die das Relay nie ausliefert

Egal mit welchen Zugangsdaten, das Relay-Token eingeschlossen: Die Dateirouten
von OAR liefern die eigenen Dateien des Relays nie aus und ändern sie nie:
`relay-secrets.json`, die Datenbank (`oar.db` mit ihren Dateien `-wal` und
`-shm`, ihren Backups und einem Backup, das gerade geschrieben wird) und
`config.json`. Sie antworten mit `403 FILE_PROTECTED`. Der
[Dateibrowser](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#changes) kann sie nicht umbenennen,
verschieben oder löschen, ebenso wenig einen Ordner, der eine davon enthält,
und die Mediengalerie liefert nie eine aus, die eine Nachricht nennt. Ein Link
oder ein Hardlink auf eine davon wird ebenfalls abgelehnt. Das hält sie nur aus
den Dateirouten heraus: Die eigene Shell eines Agents kann sie weiterhin lesen
(siehe [Grenzen dieses Schutzes](#not-closed)).

<a id="paired-relays"></a>

## Gekoppelte Relays

[Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) behalten das
Relay-Token des anderen nicht mehr. Mit 0.9.27 oder neuer auf beiden nutzt die
Kopplung das Token aus dem Kopplungslink des anderen Relays einmal, um Keys
auszutauschen. Danach meldet sich jedes Relay mit seinem eigenen Key beim
anderen an, und der öffnet nur die Routen, über die Relays einander aufrufen:
nie Einstellungen, Dateien, Kopplung, die Abrechnung einer Session oder das
Beantworten einer Karte oder Rückfrage über deren eigene Route (`403
REMOTE_RELAY_PEER_SCOPE`). <kbd>Neu in 0.9.44</kbd> Deine Antworten aus der Inbox eines
gekoppelten Relays kommen nur über seine Antwort-Route herein, geprüft nach
der Art der Karte gegen die Stufe, die dieses Relay jenem gibt: **prompt** für
Asks, Rückfragen, Plan-Karten und Projektumzüge, **full**, gesetzt vom
Besitzer dieses Relays, für Freigabekarten und Claude-Cloud-Berechtigungen.
Der Aufruf eines Agents dort wird abgelehnt, und ein Safety check wird dort
nie beantwortet. Das
Token eines Relays zu ersetzen bricht keine Kopplung mit Keys mehr. Früher
gekoppelte Relays wechseln von selbst innerhalb etwa einer Minute zu Keys,
sobald beide 0.9.27 nutzen.

- **Beidseitig.** Mit angehaktem **Also add this relay there** (Dieses Relay
  auch dort hinzufügen) bekommt jedes Relay einen Key vom anderen.
- **Einseitig.** Ohne Haken wird das Token aus dem Link nur für das Hinzufügen
  genutzt, im Speicher, und nie behalten. Das andere Relay gibt diesem den Key
  einer nur eingehenden Kopplung und führt es als **Inbound only** (Nur
  eingehend): Es ruft dieses Relay nie auf, und sein **Remove** (Entfernen)
  widerruft den Key sofort. Hier sagt die Zeile **One way** (Einseitig).
- **Das Token beim Hinzufügen.** Mit 0.9.27 auf beiden wird das Token aus dem
  Link nur im Speicher gehalten, solange das Hinzufügen läuft, und nie in die
  Datenbank geschrieben, sobald ein Key funktioniert. Nur ein Hinzufügen, das
  ohne funktionierenden Key endet (ein älteres Relay oder ein gescheiterter
  Austausch), speichert es, bis ein Key funktioniert. Ein so gespeichertes und
  wieder verworfenes Token kann in den freien Seiten der Datenbank und in ihrer
  `oar.db-wal` lesbar bleiben, bis SQLite sie wiederverwendet; ist dir das
  wichtig, ersetze das Token jenes Relays.
- **Re-pair** (Neu koppeln) unter **Settings → Relays** (Einstellungen →
  Relays) tauscht die Keys mit einem Klick neu aus. Funktioniert nichts mehr
  dort, was dieses Relay besitzt, oder ist das andere Relay älter, öffnet es
  **Add a relay** mit ausgefüllter Adresse: Füge den Kopplungslink jenes Relays
  ein, und der Eintrag wird an Ort und Stelle aktualisiert.
- **Renew key** (Key erneuern) und **Revoke key** (Key widerrufen) wirken auf
  ein Relay. Keys erneuern sich alle 30 Tage von selbst. Ein widerrufener Key
  bleibt ungültig, bis du ihn erneuerst oder bis jenes Relay über den
  Kopplungslink dieses Relays erneut hinzugefügt wird, was ihm wieder einen
  funktionierenden Key gibt. Nur das Relay zu entfernen *und* ein neues
  Relay-Token zu erzeugen, sperrt es endgültig aus.

<a id="origins"></a>

### Verifizierte und nicht verifizierte Herkunft

Ein Prompt von einem gekoppelten Relay nennt das Relay, dessen Key ihn
angemeldet hat, unter dem Namen, den du ihm hier gegeben hast, nie das, was die
Anfrage über sich selbst sagt.

- **Verifiziert.** Ein Prompt, der über einen Key hereinkam. Er darf, was die
  [Grenzen](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#limits) erlauben.
- **Nicht verifiziert.** Ein Relay ohne bestätigten Key hier (ein OAR älter als 0.9.27
  oder ein noch nicht bestätigter Key) erreicht seine Sessions weiterhin, aber
  sein Prompt zeigt eine Markierung **claimed** (nicht verifiziert), der Agent liest
  „(unverified)“ in seiner Kopfzeile, und er öffnet nichts: kein Antwortrecht,
  kein Hop-Kontingent, kein Unterdrücken von Push, keine Rückfragen oder
  Beobachtungen. Der sendende Agent erfährt, warum. Prompts, die vor 0.9.27
  gespeichert wurden, gelten ebenfalls als nicht verifiziert.
- **Abgelehnte Behauptungen.** Ein Key, der behauptet, ein anderes Relay zu
  sein, wird abgelehnt (`REMOTE_RELAY_ORIGIN_MISMATCH`), ebenso alle anderen
  Zugangsdaten, die behaupten, ein Relay zu sein, das einen Key hat
  (`REMOTE_RELAY_PEER_KEY_REQUIRED`). Jede Ablehnung wird protokolliert und in
  der Zeile jenes Relays gezählt, *N refused claims since start*, und die erste
  pro Relay legt einen Hinweis in die Inbox.
- **Eine geänderte Identität wird festgehalten.** Sobald ein Relay einen Key
  hat oder dieses Relay einen Key von ihm hält, sind seine Adresse und seine
  Relay-ID festgeschrieben. Ändern sie sich oder antwortet ein anderes Relay
  unter seiner Adresse, werden seine Keys widerrufen, dieses Relay schickt ihm
  nichts, was es für es hält (den Key, den es diesem Relay gegeben hat, oder
  ein Token), und nichts Neues wird ausgegeben, bis du in seiner Zeile
  **Confirm** (Bestätigen) drückst. Setzt du die Adresse auf die zurück, unter
  der es den Key bekam, hebt das eine Sperre auf, die nur die Adressänderung
  gesetzt hat.

Die Rückfragen eines gekoppelten Relays werden auf jenem Relay beantwortet,
dort angemeldet. Die Inbox zeigt sie schreibgeschützt mit **Open there**, und
für ein Relay mit 0.9.27 mit Options-Buttons, die die Rückfrage dort in einem
kleinen Fenster öffnen; siehe
[Fragen und die Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox).
<kbd>Neu in 0.9.44</kbd> Lässt jenes Relay dieses sie beantworten, werden sie auch in
der Inbox hier beantwortet; siehe [Karten eines gekoppelten
Relays](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#paired-answers).

<a id="browser-link"></a>

## Browser-Verknüpfung <kbd>Neu in 0.9.39</kbd>

Eine [verknüpfte Browser-Erweiterung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29)
hält einen eigenen Key, `oarb1_…`, den sie einmal gegen einen Kopplungscode
bekommt, `oarbc1_…`.

- **Der Code** liegt nur im Speicher des Relays, gilt einmal, 10 Minuten lang,
  und ein neuer ersetzt den letzten.
- **Der Key.** Das Relay speichert nur seinen SHA-256, und dieser Hash ist
  selbst ein Zugangsnachweis: Der Handshake des Sockets beweist, dass man ihn
  kennt, mit einem HMAC über eine frische Nonce in jede Richtung. Darum wird er
  nie protokolliert, exportiert oder von einer Route beantwortet. Der Key
  öffnet den Socket der Erweiterung und sonst nichts: Keine API-Route nimmt ihn
  an.
- **Nur lokal.** Das Koppeln und der Socket der Erweiterung antworten nur auf
  Anfragen vom Relay-Host selbst, die kein Proxy und kein Tunnel weitergeleitet
  hat, nie über die Tunnel, und nur vom eigenen `Origin` der Erweiterung
  (`chrome-extension://<id>`), den der Socket an eine verknüpfte
  Erweiterungs-ID bindet. Falsche Codes und falsche Nachweise zählen zu einer
  eigenen Sperre, zehn pro Minute, nicht zu der des Relay-Tokens.
- **Was Agents erreichen.** Agents erreichen einen Browser nur, wenn die
  Einstellung **Agents may use linked browsers** (Agents dürfen verknüpfte
  Browser nutzen) an ist und du auf einer Karte erlaubst. Sie sehen nur die
  Tabs, die du in der Erweiterung freigibst, und handeln auf einer Seite, also
  Code ausführen oder navigieren, nur in einem Tab, den du im Modus debug
  freigegeben hast; die Agents eines gekoppelten Relays nur, wenn du diesem
  Relay erlaubst, deine verknüpften Browser zu nutzen.
- **Die Prüfzeile.** Das Relay protokolliert eine Zeile pro Aufruf, Ablehnungen
  eingeschlossen: Op, Tab, Verknüpfung, eine kurze Konversations-ID, das
  aufrufende Relay und den Code der Antwort, nie die Argumente oder das
  Ergebnis. Jedes Feld behält nur Buchstaben, Ziffern, `_`, `.`, `:` und `-`,
  sodass nichts, was ein gekoppeltes Relay oder die Erweiterung sendet, eine
  eigene Zeile beginnen kann.

<a id="pipelines"></a>

## Pipelines <kbd>Neu in 0.9.45</kbd>

Eine [Pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) führt Arbeit auf dem Relay aus, ohne dass
du jeden Schritt verfolgst; darum legst du ihre Reichweite fest, nicht die
Agents, die sie nutzen.

- **Freigaben je Pipeline.** Ein Agent liest Pipelines und Läufe frei. Eine
  auszuführen oder zu steuern braucht dein **Allow** auf ihrer Karte: Eine
  *Ausführungsfreigabe* führt sie aus, wie sie ist, Skript-Befehle
  eingeschlossen, und lässt den Agent sie nicht ändern; eine
  *Bearbeitungsfreigabe* lässt ihn außerdem ändern, was die Skripte
  ausführen, ohne erneut zu fragen. Eine Freigabe endet mit der Session des
  Agents. Eine Pipeline anzulegen braucht das Agent-Recht **Create
  pipelines** (Pipelines anlegen). Siehe [Die Ausführungsfreigabe](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#grant).
- **Halte gehören dir.** Nur du beantwortest das Gate eines Laufs, die Karte eines gescheiterten Schritts, die Karte eines Fan-out-Elements ohne verbleibende Versuche und eine Bildlimit-Karte, auf der Karte oder
  im Tab Runs; ein Agent-Token und ein gekoppeltes Relay können das nicht.
  **Allow** und **Raise** auf einer Bildlimit-Karte zählen nur, wenn du auf
  der eigenen Seite dieses Relays antwortest.
- **Der Pipeline-Ordner** beschränkt, wo Pipeline-Arbeit läuft: Der
  Arbeitsordner eines Skript-Schritts, der Arbeitsordner eines Executors mit
  Platzhaltern und die Spiegeldatei müssen darin liegen, Links aus ihm heraus
  werden abgelehnt, und das Relay fällt nie auf den Workspace-Stammordner
  zurück, wenn er weg ist. Beschränkt ist nur der Arbeitsordner: Das Programm
  eines Skripts darf überall liegen, und es läuft als Benutzer des Relays. Nur
  du setzt den Ordner; Agents und gekoppelte Relays können ihn weder lesen
  noch ändern. Siehe [Der Pipeline-Ordner](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#folder).
- **Was ein Skript bekommt.** Ein Skript läuft ohne Shell, mit einer kurzen
  Liste der Variablen des Relays (`PATH`, Temp- und Home-Ordner, Locale,
  `CUDA_*`, `NVIDIA_*`, einige Systemnamen) und seinen eigenen `OAR_*`-Pfaden;
  API-Keys und alles andere bleiben draußen. Was es gestartet hat, endet mit
  dem Schritt.
- **Secrets** für http-Schritte werden unter **Settings → Security →
  Secrets** (Einstellungen → Sicherheit → Secrets) gesetzt und nie wieder
  gezeigt. Ihre Werte verlassen das Relay nie, werden in Ausgängen, Fehlern
  und Antworten durch `[secret NAME]` ersetzt, und Agents und gekoppelte
  Relays können sie weder setzen noch lesen noch auflisten. Sie liegen so,
  wie sie sind, in der Datenbank des Relays, nicht verschlüsselt: Schütze den
  Datenordner so wie die Tokens selbst.
- **Gekoppelte Relays.** *Read only* lässt die Agents des anderen Relays
  Pipelines und Läufe auflisten und lesen, *Read and prompt* auch Läufe
  ausführen und steuern, *Full* auch Pipelines bearbeiten; die Freigaben
  gelten für sie ebenso. Die Pipelines eines gekoppelten Relays führen hier
  nur dann Skript-Schritte aus oder rufen die Pipelines dieses Relays auf,
  wenn du in seiner Zeile **run pipeline scripts for it** (Pipeline-Skripte
  dafür ausführen) ankreuzt, mit *Full* in beide Richtungen: *Full* für jenes
  Relay hier, und seine Berechtigung für dieses Relay ebenfalls *Full*. Ein
  solches Skript nutzt den Pipeline-Ordner dieses Relays, und seine
  Ablehnungen nennen dieses Relay, nicht den Pfad des Ordners.
<a id="sensitive-files"></a>

## Änderungen an sensiblen Dateien

Sessions mit Claude, Claude API und DeepSeek fragen dich vor einer Änderung an
einer Datei, die Claude Code als sensibel markiert, weil eine Änderung dort
verändern kann, wie sich Git, eine Shell oder ein Tool verhält:
Shell-Startdateien wie `.bashrc`, `.npmrc` und alles unter `.git/` oder
`.claude/`, neben anderen. Eine solche Änderung wartet auf eine Karte
[Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#sensitive-files), in jedem
Relay-Modus, *autopilot* eingeschlossen, mit der Datei und der ganzen Änderung
und mit **Allow once** (Einmal erlauben) und **Deny** (Ablehnen). Nur du kannst
sie beantworten: Ein Agent-Token und der Key eines gekoppelten Relays werden
abgelehnt. Sie erlaubt nie mehr als diese eine Änderung, und eine
unbeantwortete Karte lässt die Datei unverändert. Ein Agent oder ein
gekoppeltes Relay, das die Session beobachtet, bekommt nur die feste erste
Zeile der Karte und die Zeile `File:`, nie die Änderung.

Eine solche Datei zu lesen oder über das Relay zu senden fragt nichts, ebenso
wenig ein Befehl, der sie auf eine Weise schreibt, die Claude Code nicht
markiert. Die Karte prüft die Änderungen des Agents, sie ist keine Sandbox.

<a id="safe-folders"></a>

## Sichere Ordner <kbd>Neu in 0.9.46</kbd>

Claude Code fragt vor manchen Befehlen eine Person, etwa vor einem `rm -rf`
des Arbeitsordners; OAR zeigt solche Fragen als Karte
[Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check).
**Settings → Security → Safe folders** (Einstellungen →
Sicherheit → Sichere Ordner) listet Ordner, in denen eine solche Frage ohne
Karte durchläuft, wenn sie ein Löschen ist und jeder Pfad, den sie nennt,
echt unterhalb eines davon liegt. Anfangs ist keiner eingetragen.

<a href="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-safe-folders.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46" alt="OAR-Einstellungen auf dem Tab Security bei Safe folders: zwei Ordner aufgeführt, Agent worktrees unter /home/dev/worktrees und /home/dev/scratch, jeder mit Remove, und darunter das Formular mit Folder, Label und Add"></picture></a>

- **Wer sie festlegt.** Nur du. Ein Agent dieses Relays oder eines gekoppelten
  Relays liest diese Einstellungen ohne die Liste, und eine Änderung von ihm
  wird abgelehnt (403), ohne dass etwas davon übernommen wird.
- **Welche Ordner.** Ein vollständiger Pfad (unter Windows mit Laufwerk).
  Beim Speichern abgelehnt werden: ein Netzwerk- oder Gerätepfad, ein Pfad mit
  einem Segment `.git`, eine Wurzel, dein Home-Ordner oder ein Ordner, der ihn
  enthält, und der Daten- oder Config-Ordner des Relays oder ein Ordner darin
  oder darüber.
- **Welche Befehle.** Ein einzelnes schlichtes `rm` oder `rmdir` (Flags nur
  `-r -R -f -d -v`, `--recursive --force --dir`) oder ein einzelnes
  PowerShell-`Remove-Item` (unter Windows auch `rm`, `del`, `ri`, `rd`,
  `rmdir`) mit genau einem Pfad und nur `-Recurse` und `-Force`. Kein zweiter
  Befehl, keine Pipe, keine Umleitung, keine Variable und kein Glob.
  `git clean`, `find -delete` und `cmd /c` sind nicht abgedeckt.
- **Welche Pfade.** Jeder Pfad muss absolut sein, ohne Segment `.`, `..` oder
  `.git`, und echt unterhalb eines sicheren Ordners liegen, sowohl wie
  geschrieben als auch nach dem Auflösen seiner Links: nie der sichere Ordner
  selbst. Die Prüfung erfasst die Pfade, die der Befehl nennt, nicht, was
  darin liegt: Eine Junction oder ein Symlink im Baum kann aus dem sicheren
  Ordner hinausführen, und von Windows PowerShell 5.1 wurde berichtet, dass
  es löscht, worauf eine Junction im Baum zeigt. Halte einen Ordner mit
  Junctions (etwa ein verlinktes `node_modules`) aus deinen sicheren Ordnern
  heraus, oder entferne zuerst seine Junctions.
- **Was bleibt.** Karten für sensible Dateien, jede andere Frage, die nur eine
  Person beantworten darf, und die festen Ablehnungen von Claude Code selbst
  bleiben unberührt. Ein so erlaubtes Löschen wird im Log des Session-Workers
  mit der Bezeichnung des Ordners vermerkt.
- **Welche Sessions.** Nur Claude, Claude API und DeepSeek; Sessions von
  Copilot, Cursor und Grok stellen keine solche Karte.

<a id="not-closed"></a>

## Grenzen dieses Schutzes

Agent-Tokens halten die Tools der Agents von deinen getrennt. Sie sind keine
Sandbox: Ein Agent läuft als derselbe Betriebssystembenutzer wie das Relay, und
dieser Benutzer kann weiterhin Folgendes tun.

- **Die Dateien des Relays ändern.** Ein Agent kann `relay-secrets.json`,
  `config.json`, die Datenbank oder den Code des Relays schreiben, dann einen
  Neustart einreihen und so ein eigenes Token einsetzen. Das Relay bemerkt es
  nur: Beim Start vergleicht es den Hash des Tokens mit einer Kopie in seiner
  Datenbank und meldet *The relay token was changed outside OAR*. Ein Agent,
  der beides ändert, kommt daran vorbei. Aus derselben Datei kann er auch das
  Agent-Token jeder Session erzeugen. Die Dateirouten lehnen diese Dateien ab,
  aber die Shell eines Agents nutzt diese Routen nicht.
- **Die Terminal-Wege nutzen.** Die Terminal-Prüfungen von
  `oar setup --new-token` und `oar url --sign-in` sind eine Hürde, keine
  Grenze: Ein Agent kann ein Terminal vortäuschen oder die Route mit
  `oar agent-token` aufrufen. Eine so erfolgte Anmeldung wird jedem anderen
  Browser angekündigt, wie oben, und zeigt in der Liste der Browser „via the
  terminal“. Melde einen solchen Browser ab und ersetze dann das Token.
- **Die Session eines Browsers auf dem Relay-Host übernehmen.** Ein Browser
  auf demselben Rechner und unter demselben Benutzer bewahrt sein Cookie und
  seinen Proof-Key dort auf, wo dieser Benutzer sie lesen kann. Beide
  zusammen sind eine vollständige Session: Wer sie hat, kann in der
  Web-Oberfläche tun, was du kannst, auch ein neues Token erzeugen. Zur
  Wiederherstellung erzeuge ein neues Relay-Token, melde dich damit an und
  nutze dann **Sign out all other browsers**. Ein neues Token allein meldet
  keinen Browser ab.
- **Die Inhalte lesen, die nur das Cookie brauchen.** Anhänge, erzeugte Bilder
  und indizierte Medien, die ein Browser von sich aus lädt, über ihre ID oder
  ihren Hash, öffnen sich weiterhin allein mit dem Cookie, ohne den Proof-Key,
  ein Server auf einem anderen Port des Hosts, der dein Cookie bekommt, kann
  sie also abrufen. Dateien nach Pfad gehören nicht dazu: Sie brauchen den
  Proof-Key oder eine Dateiberechtigung. Ein Agent-Token liest all das ohnehin.
- **Die Zugangsdaten für gekoppelte Relays lesen**, die dieses Relay in seiner
  Datenbank behält, und ein Token, das es einmal für eines gespeichert hat und
  das in den freien Seiten der Datenbank zurückbleiben kann. Ein Key öffnet
  dort nur die Relay-Routen, und **Revoke key** auf jenem Relay macht ihn
  ungültig.
- **Eine alte Kopie des Tokens finden** aus der Zeit vor 0.9.27:
  Shell-Verlauf, ein Backup, eine kopierte `config.json` oder die Befehlszeile
  des Supervisors eines Relays, das `oar copilot` einer früheren Version oder
  ein manuelles `--token` gestartet hat, bis jenes Relay einmal gestoppt und gestartet wird. Liefen auf
  diesem Relay schon vorher Agents, erzeuge nach dem Update ein neues Token.
- **Das Relay stoppen.** Ein Prozess desselben Benutzers kann es beenden, die
  Prüfungen des Befehls `oar` vor einem Stopp sind also eine Bequemlichkeit,
  kein Schutz.
- <kbd>Neu in 0.9.46</kbd> **Die Tool-Auswahl einer Session umgehen.** Die Auswahl
  [🧰 Tools](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#tools) ist eine Auswahl, keine
  Sandbox. Ist `relay_tool` oder `preview` aus, lehnt das Relay das
  Agent-Token dieser Session bei diesen beiden ab (403 `TOOL_DISABLED`); dich,
  das Token `cli`, das Token eines Pipeline-Schritts oder den Key eines
  gekoppelten Relays prüft es nicht. Das eigene Token der Session erreicht
  weiterhin, was es ohne `relay_tool` erreicht, darunter eine Nachricht an
  eine bestehende Session, die Einstellungen einer Session nach den üblichen
  Regeln, das Archivieren, Gruppen und seine Abonnements und Zeitpläne. Ein
  eingebautes Tool, das aus ist, wird dem Agent vorenthalten, so weit sein
  Provider das zulässt, aber eine Session mit eingeschalteter Shell kann
  dieselbe Arbeit mit Befehlen erledigen oder das Token `cli` erzeugen
  (`oar agent-token`) und jede Route aufrufen, die ein Agent darf.

Das Relay-Token selbst öffnet weiterhin alles, für jeden, der es hat.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/security/">oar.sh/de/docs/security/</a>. Änderungen hier werden überschrieben.</sub>
