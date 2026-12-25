<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Updating-OAR) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR aktualisiert sich nicht im Hintergrund. Ein Relay kann nach einem neueren
Release suchen, es dir in **Settings** (Einstellungen) anzeigen und es
installieren, wenn du **Update** (Aktualisieren) drückst oder
[`oar update`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#update) ausführst. Nichts wird ohne
dich installiert, und die Prüfung, die ein Release findet, ist aus, bis du sie
einschaltest.

<a id="check"></a>

## Die Update-Prüfung

Die Prüfung ist standardmäßig aus. Ein Relay, dem nie etwas anderes gesagt
wurde, schickt nichts an oar.sh.

1. Öffne [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen → Allgemein).
2. Schalte **Check for updates automatically** (Automatisch nach Updates
   suchen) ein.

Ist sie an, fragt das Relay oar.sh etwa zweimal am Tag nach der neuesten
Version: alle 12 Stunden, plus oder minus bis zu einer Stunde, damit nicht
viele Relays gleichzeitig fragen. Es fragt außerdem einmal, wenn du den
Schalter einschaltest, und einmal bei jedem Start des Relays mit
eingeschaltetem Schalter. Schaltest du den Schalter aus, hört das Fragen auf.

Der Button **Check for updates** (Nach Updates suchen) prüft einmal, egal, was
der Schalter sagt. Die Zeile daneben lautet `Last checked <date and time>`
oder `Never checked.`

<a id="request"></a>

### Was die Prüfung abfragt

Das Relay fragt eine Datei ab, das Manifest `https://oar.sh/latest.json`: ein
einfaches `GET` mit einem Header `Accept: application/json` und, sobald es
eine gibt, einem Header `If-None-Match` mit dem Tag der letzten Antwort, sodass
ein unverändertes Manifest keinen Download kostet. Die Anfrage enthält keine
Version, kein Token, kein Konto und keine Angaben zum Rechner. Sie wartet
höchstens 5 Sekunden. Es gibt keinen anderen Kontakt zu oar.sh. Ein Update zu
installieren spricht mit der npm-Registry, nicht mit oar.sh.

Das Manifest hat einen Eintrag pro Kanal mit der neuesten Version, ihrem
Release-Datum, einem Link zu ihren Release Notes und einem Flag `critical`:

```json
{
  "schemaVersion": 1,
  "channels": {
    "stable": {
      "version": "0.9.26",
      "publishedAt": "2026-11-11T21:47:17.741Z",
      "notesUrl": "https://github.com/oar-sh/oar/releases/tag/v0.9.26",
      "minNode": "22.13",
      "critical": false
    }
  }
}
```

Das Relay liest den Eintrag seines eigenen Kanals (siehe [Kanäle](#channels))
oder den stabilen Eintrag, wenn sein Kanal keinen hat. `minNode` nennt das
älteste Node.js, auf dem das Release läuft; weder das Relay noch die Installer
lesen es.

Eine automatische Prüfung, die fehlschlägt (kein Netz, eine Zeitüberschreitung,
eine fehlerhafte Antwort), sagt nichts und versucht es beim nächsten Intervall
wieder. Ein Klick auf **Check for updates**, der keine brauchbare Antwort
bekommt, zeigt den Hinweis `Update check failed — the update
server could not be reached.` Ein Manifest mit einer anderen `schemaVersion`
als 1 hält die Prüfungen an, bis das Relay neu startet, und hängt ` The relay could not read
the update feed — try updating manually.` an die Zeile neben dem Button an.

<a id="found"></a>

### Wenn eine Version gefunden wird

Eine neuere Version erscheint als Zeile unter **Check for updates** in
**Settings → General**:

```text
OAR 0.9.19 available
```

mit einem Link **release notes** und den Buttons **Update** und **Dismiss**
(Schließen). Es gibt kein Banner und keinen Badge anderswo, und mit
ausgeschalteter Prüfung erscheint nichts, weil keine neuere Version bekannt
ist. **Dismiss** blendet diese Version aus, bis eine noch neuere erscheint. Ein
als `critical` markiertes Release lautet `OAR 0.9.19
available — critical update`, lässt sich nicht ausblenden und installiert sich
trotzdem nie von selbst. Bei einem git-Checkout hat die Zeile keinen Button
**Update**; sie sagt `This relay
runs from a git checkout — pull and restart to update.`

<a id="kill"></a>

### Die Prüfung endgültig abschalten

Setz `OAR_NO_UPDATE_CHECK=1` in der [Umgebung](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#relay) des Relays. Das Relay
stellt dann überhaupt keine Anfrage mehr, auch nicht, wenn du **Check for
updates** drückst: Schalter und Button sind deaktiviert, und eine Zeile sagt
`Update checks are disabled by
OAR_NO_UPDATE_CHECK in this relay's environment.` `oar update` ohne
`--to` verweigert ebenfalls. `OAR_UPDATE_MANIFEST_URL` richtet das Relay und `oar
update` auf ein anderes Manifest aus. Siehe
[Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29).

<a id="web"></a>

## Aus der Weboberfläche aktualisieren

Drück **Update** in **Settings → General**. Das funktioniert bei einer
globalen Installation, wie sie der Installer und `npm install -g` anlegen.

1. Das Relay führt `npm install -g @oar-sh/oar@<version>` aus, <kbd>Neu in 0.9.24</kbd>
   ohne `--allow-scripts` und <kbd>Neu in 0.9.33</kbd> mit `--ignore-scripts`; siehe
   [npm 12 und Installationsskripte](#allow-scripts). Unter macOS
   und Linux nutzt es das npm neben dem Node.js, auf dem das Relay läuft, und
   installiert in den Ordner, in dem das Paket schon liegt. Das deckt alle drei
   Layouts des [Installers](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#unix-where) ab:
   deinen eigenen globalen npm-Ordner, `~/.oar/npm`, wenn dein npm-Ordner
   Root-Rechte brauchte, und `~/.oar/npm` mit OARs eigenem Node.js. Unter
   Windows führt es `npm.cmd` aus dem `PATH` aus. npm hat 10 Minuten Zeit.
   <kbd>Neu in 0.9.20</kbd> Bevor npm läuft, sagt das **Update log** (Update-Log), ob der
   erste Start der neuen Version die Datenbank sichern wird, und wohin, oder
   warum nicht: `[backup] The next start backs up the
   database (<size>) to <folder> before the new version's migrations.`
2. Die Statuszeile lautet `Updating to <version>…`, und ein **Update log**
   klappt mit der Ausgabe von npm auf. **Cancel update** (Update
   abbrechen) stoppt npm.
3. <kbd>Neu in 0.9.23</kbd> Auf Android unter Termux, auf 32-Bit-ARM und auf FreeBSD baut
   das Relay danach das SQLite-Binding im neuen Paket, wie
   [`oar build-native`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#build-native) es tut, und
   seine Ausgabe landet im **Update log**. Anderswo gibt es nichts zu bauen.
   <kbd>Neu in 0.9.33</kbd> Dort prüft das Relay, bevor npm läuft, ob node-gyp, Python 3,
   make (`gmake` unter FreeBSD) und ein C++-Compiler da sind, und behält eine
   Kopie des Bindings, auf dem es läuft. Fehlt eines, wird nichts installiert:
   `Update failed: @oar-sh/oar@<version> was not installed: its
   SQLite binding could not be built here (<what is missing>). Install <what>,
   then update again. @oar-sh/oar@<running> keeps running, unchanged.` Scheitert
   der Build trotzdem:
   - Kommt die neue Version mit demselben better-sqlite3, behält das Relay das
     Binding, auf dem es läuft, und das Update geht weiter;
   - sonst wird die laufende Version mit ihrem Binding erneut installiert:
     `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding
     did not build (<reason>), so @oar-sh/oar@<running> is installed again
     and keeps running.`;
   - nur wenn auch diese Neuinstallation scheitert, endet das Update mit `… is
     installed, but its SQLite binding did not build …` und nennt
     `oar build-native`.

   Vor 0.9.33 endete ein gescheiterter Build in diesem letzten Fehler, mit der
   neuen Version installiert und ohne Binding.
4. Wenn npm fertig ist, lautet die Zeile `npm finished — the relay restarts
   once the running turns finish.` Das Relay fordert seinen eigenen Neustart
   an. Es wartet auf laufende Turns; Nachrichten, die du währenddessen
   schickst, warten in der Queue und laufen nach dem Neustart. Ein Banner auf
   jedem verbundenen Gerät zeigt das Warten an, mit **Restart now** (Jetzt neu
   starten) und **Cancel restart** (Neustart abbrechen). <kbd>Neu in 0.9.13</kbd> Nach
   **Ask after a queued relay restart has waited** (Nachfragen, nachdem ein
   eingereihter Relay-Neustart gewartet hat) (standardmäßig 30 Minuten) fragt
   es, ob es jetzt neu starten, weiter warten oder abbrechen soll. Siehe
   [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#queued).
5. Das Relay startet neu, und die Seite verbindet sich von selbst wieder. <kbd>Neu in 0.9.20</kbd>
   Unter dem systemd-Dienst unter Linux übergibt das Relay den Neustart an
   systemd, das den ganzen Dienst mit dem neuen Code startet; siehe
   [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#updates).

Schlägt npm fehl, lautet die Zeile `Update failed: <reason>`, und das Log
zeigt, warum. Das Relay läuft mit der alten Version weiter.

> [!NOTE]
> **Wenn du den Neustart abbrichst**
>
> **Cancel restart** im Banner stoppt nur den Neustart. Die neue Version ist
> installiert, aber das Relay läuft mit der alten weiter, und die Statuszeile
> lautet weiterhin `npm
> finished — the relay restarts once the running turns finish.` Starte das Relay
> selbst neu, um sie zu laden.

<a id="allow-scripts"></a>

### npm 12 und Installationsskripte <kbd>Neu in 0.9.23</kbd>

npm 12 führt kein Installationsskript aus, das nicht ausdrücklich erlaubt ist.
<kbd>Neu in 0.9.24</kbd> Kein Paket von 0.9.24 hat eins: koffi ist mit dem Copilot SDK
gegangen, und auf Windows lädt das Relay es selbst ohne Skripte (siehe
[Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks-koffi)). Der Button
**Update** und `oar update` von 0.9.24 geben kein `--allow-scripts` mit, und
eine Installation mit `strict-allow-scripts` hat nichts mehr zu erlauben.

Das Update von 0.9.23 auf 0.9.24 führt das eigene Update von 0.9.23 aus, das
`--allow-scripts=koffi` mitgibt; der Name ändert dort nichts. In 0.9.23 war
koffi, das das Copilot SDK mitbrachte, das einzige Paket mit einem
Installationsskript, und das Update von 0.9.22 gab die längere Liste von 0.9.22
mit, `--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`. Ein Eintrag
`allow-scripts` in `.npmrc` ändert nicht, was diese Updates mitgeben, weil ihr
eigenes `--allow-scripts` ihn ersetzt.

<kbd>Neu in 0.9.33</kbd> Der Button **Update** und `oar update` installieren mit
`--ignore-scripts`, also läuft bei einem Update kein Installationsskript,
gleich was `.npmrc` sagt. Kein Paket, das OAR installiert, hat eines. Unter
Termux, auf 32-Bit-ARM und auf FreeBSD baut das Relay das SQLite-Binding danach
selbst, mit dem node-gyp, das zu npm gehört; es lädt keines mehr mit `npx`
herunter. Wo npm keines hat, installiere es einmal mit
`npm install -g --ignore-scripts node-gyp`. Das Update auf 0.9.33 läuft noch
über das eigene Update von 0.9.32, das kein `--ignore-scripts` mitgibt; siehe
[0.9.33](#upgrade-0-9-33).

<kbd>Neu in 0.9.34</kbd> Das Paket enthält eine `npm-shrinkwrap.json`. Mit npm 11
installiert ein Update genau den Abhängigkeitsbaum, mit dem das Release getestet
wurde, die Abhängigkeiten der Abhängigkeiten eingeschlossen. npm 12 ignoriert
diese Datei: Die eigenen Abhängigkeiten von OAR werden in ihren exakten
Versionen installiert, und deren Abhängigkeiten in den neuesten Versionen, die
ihre Bereiche erlauben. Siehe [npm](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#npm).

<a id="verify"></a>

### Wie das Relay das Ergebnis prüft

Bevor es neu startet, notiert das Relay, welche Version es zu installieren
versucht hat. Beim nächsten Start vergleicht es das mit der Version, die es
ausführt. Stimmen sie überein, erscheint `Updated to <version>.` Weichen sie
ab, zum Beispiel weil npm das Paket nicht ersetzt hat, erscheint
`Update to <version> did not apply.` mit dem Ende des npm-Logs. Eine Notiz,
die älter als 7 Tage ist, fällt ohne Meldung weg. **Dismiss** neben der Zeile
entfernt sie.

<a id="cli"></a>

## Aus einem Terminal aktualisieren

```bash
oar update
```

Es sucht die neueste Version deines Kanals im Manifest, installiert sie mit
`npm install -g` (<kbd>Neu in 0.9.33</kbd> `--ignore-scripts`) und bittet ein laufendes Relay, neu zu starten, sobald seine
Queue leer ist. Gibt es nichts Neueres, gibt es `Already up to date (<version>).`
aus. Optionen und Exit-Codes stehen unter
[`oar update`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#update).

Um eine bestimmte Version zu installieren, auch eine ältere, nenn sie mit
einem Leerzeichen hinter dem Flag:

```bash
oar update --to 0.9.9
```

`--to` liest die npm-Registry und überspringt das Manifest, es funktioniert
also auch mit `OAR_NO_UPDATE_CHECK=1`. Schreib `--to 0.9.9`, nicht
`--to=0.9.9`: Die zweite Form wird ignoriert und installiert das neueste
Release deines Kanals.

Der Installer ist ein weiterer Weg. Er installiert das Paket neu, ihn erneut
auszuführen aktualisiert also; siehe [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#unix-again).

<kbd>Neu in 0.9.23</kbd> Auf Termux, 32-Bit-ARM und FreeBSD baut `oar update` das
SQLite-Binding nach npm, bevor es das Relay um einen Neustart bittet. <kbd>Neu in 0.9.33</kbd>
Zuerst prüft es wie der Button **Update**, ob die Build-Tools da sind; fehlt
eines, gibt es `Not updated to <version>: its SQLite binding could not be
built here (…).` aus, nennt, was zu installieren ist, und endet mit Exit-Code 1,
ohne etwas zu installieren. Scheitert der Build, behält es das laufende
Binding, wenn better-sqlite3 dasselbe ist, oder installiert die laufende
Version erneut: `Not updated: <version> cannot run here without that build, so
<running> is installed again, whole. The relay keeps running it.`, Exit-Code 1.
Nur wenn auch das scheitert, gibt es `The relay keeps running the version it
has loaded. Run oar build-native, then restart it.` aus.

<a id="downgrade-0-9-47"></a>

### Zurück zu 0.9.47 <kbd>Neu in 0.9.48</kbd>

Zurück ist möglich: `oar update --to 0.9.47` oder `npm install -g
@oar-sh/oar@0.9.47`. In einem Git-Checkout: `git checkout v0.9.47`, `npm ci`,
dann ein Relay-Neustart. 0.9.47 liest die Schemaversion: Auf einer Datenbank,
auf der 0.9.48 gelaufen ist (Schema 80), startet es nicht, stoppt mit
Exit-Code 78 und `DB_SCHEMA_NEWER` und ändert nichts. Darum
[stell das Backup wieder her](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#restore-backup), das das
Relay geschrieben hat, bevor 0.9.48 zum ersten Mal lief,
`oar-0.9.47-<date and time>-pre-update.db` (aus einem Git-Checkout endet der
Name auf `-pre-update-<7 hex>.db`), und starte dann 0.9.47. Was seit diesem
Backup geschehen ist, steht nicht darin: neue Sessions und Nachrichten,
Änderungen an Projekten, Slices und Pipelines. Was sich sonst ändert:

- **Kein Leerlauf-Stopp und kein Keep awake:** Jeder Worker läuft, bis er von
  selbst stoppt, wie in 0.9.47.
- **Slices prüfen wieder gegen den Ziel-Branch des Projekts.**
- **Keine Ereignisse `session_idle_stopped` oder `bot_message_received`:**
  Pipelines mit einem solchen Auslöser starten nicht, und Subscriptions darauf
  bekommen nichts.
- **Eine beschäftigte Session behält nach einem Update ihren alten Worker**,
  bis sie ruht.
- **Kein Arrange+** auf der Pipeline-Fläche.
- **Gehst du auf 0.9.46 oder älter zurück,** gelten auch die
  [Hinweise zu 0.9.47](#downgrade-0-9-46).

<a id="downgrade-0-9-46"></a>

### Zurück zu 0.9.46 <kbd>Neu in 0.9.47</kbd>

Zurück ist möglich: `oar update --to 0.9.46` oder `npm install -g
@oar-sh/oar@0.9.46`. In einem Git-Checkout: `git checkout v0.9.46`, `npm ci`,
dann ein Relay-Neustart. 0.9.46 liest die Schemaversion: Auf einer Datenbank,
auf der 0.9.47 gelaufen ist (Schema 78), startet es nicht, stoppt mit
Exit-Code 78 und `DB_SCHEMA_NEWER` und ändert nichts. Darum
[stell das Backup wieder her](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#restore-backup), das das
Relay geschrieben hat, bevor 0.9.47 zum ersten Mal lief,
`oar-0.9.46-<date and time>-pre-update.db` (aus einem Git-Checkout endet der
Name auf `-pre-update-<7 hex>.db`), und starte dann 0.9.46. Was seit diesem
Backup geschehen ist, steht nicht darin: neue Sessions und Nachrichten,
gesetzte oder beschriebene Secrets, Bot-Verknüpfungen und ihre Modi,
Änderungen an Projekten und Pipelines. Was sich sonst ändert:

- **Agent-Tokens schicken Sessions wieder direkt Prompts** mit
  `POST /api/message` und ändern Titel, Gruppe, Ordner und den Rest anderer
  Sessions wie in 0.9.46. Der Schalter **Direct prompts from host scripts**
  (Direkte Prompts aus Host-Skripten) wird nicht gelesen; sein Wert bleibt.
- **`failure: { skip: true }` kennt 0.9.46 nicht,** es zählt das als
  unbekannte Eigenschaft, ein Problem: Eine solche Pipeline ist dort nicht
  nutzbar, bis du den Schlüssel herausnimmst.
- **Running now** (Läuft gerade) zeigt eine Session, die auf eine
  Hintergrundaufgabe wartet, wieder als untätig.
- **Telegram-Bots schicken wieder alles** von jeder verknüpften Session, ohne
  Formatierung, und lassen die Nachricht einer Karte, wie sie war, wenn sie in
  OAR geschlossen wird. Agents haben kein `notify`.
- **Secrets haben keine Beschreibungen.**
- **Gehst du auf 0.9.45 oder älter zurück,** gelten auch die
  [Hinweise zu 0.9.46](#downgrade-0-9-45).

<a id="downgrade-0-9-45"></a>

### Zurück zu 0.9.45 <kbd>Neu in 0.9.46</kbd>

Zurück ist möglich: `oar update --to 0.9.45` oder `npm install -g
@oar-sh/oar@0.9.45`. In einem Git-Checkout: `git checkout v0.9.45`, `npm ci`,
dann ein Relay-Neustart. 0.9.45 liest die Schemaversion nicht, die 0.9.46 in
die Datenbank schreibt, und die Migrationen von 0.9.46 haben nur Tabellen,
Spalten und einen Index hinzugefügt, die 0.9.45 nicht liest: 0.9.45 startet
auf der Datenbank, wie sie ist. Was sich ändert:

- **Jede Session läuft wieder mit jedem Tool.** Die Tool-Auswahl der Sessions
  und die Standards bleiben in der Datenbank; zurück auf 0.9.46 gelten sie
  wieder.
- **Pipelines verlangen wieder eine Freigabe.** 0.9.45 liest die Schalter
  **Agents may run and control** (Agents dürfen ausführen und steuern) nicht;
  ihre Werte bleiben.
- **Sichere Ordner werden nicht gelesen:** Jedes Löschen, nach dem Claude
  Code fragt, bekommt wieder seine Karte Safety check. Die Liste bleibt für
  0.9.46.
- **Keine Speicherpause.** Eine volle Platte lässt Schreibvorgänge wie früher
  scheitern, und die temporären Dateien der Datenbank landen wieder im
  TEMP-Ordner des Systems.
- **Ein Turn, dessen Worker nach dem Start eines Tools stehen blieb, läuft**
  bei der Wiederherstellung **erneut,** statt mit „may have run partly“ zu
  scheitern.
- **Pipelines mit einem Segment `audio` laufen auf 0.9.45 nicht,** das diesen
  Segmenttyp nicht kennt; das Tageslimit für Audio und seine Ausgaben bleiben
  in der Datenbank.
- **Die eigenen Skripte einer Pipeline liest 0.9.45 nicht:** Ein Schritt
  `script`, der eines davon nennt (`script: <name>`), scheitert als Schritt
  ohne `command`. Die Skripte und ihre Revisionen bleiben für 0.9.46 in der
  Datenbank.
- **Dein `oar` prüft keine Versionen mehr:** Das `oar` von 0.9.45 hat keine
  Prüfung.
- **Gehst du auf 0.9.44 oder älter zurück,** gelten auch die
  [Hinweise zu 0.9.45](#downgrade-0-9-44).

<a id="downgrade-0-9-44"></a>

### Zurück zu 0.9.44 <kbd>Neu in 0.9.45</kbd>

Zurück ist möglich: `oar update --to 0.9.44` oder `npm install -g
@oar-sh/oar@0.9.44`. In einem Git-Checkout: `git checkout v0.9.44`, `npm ci`,
dann ein Relay-Neustart. Die Migrationen von 0.9.45 haben nur Tabellen und
Spalten hinzugefügt, die 0.9.44 nicht liest: 0.9.44 startet auf der
Datenbank, wie sie ist, ohne Warnung. Was sich ändert:

- **Pipelines verschwinden aus der App und aus `relay_tool`;** sie und ihre
  Läufe bleiben in der Datenbank. Läufe, die angehalten sind oder laufen,
  bleiben stehen, wo sie sind, und Webhook-Aufrufe bekommen keine Antwort von
  einer Pipeline. Brich Läufe, die enden sollen, ab, bevor du zurückgehst.
- **Die Zeitpläne der Pipelines enden.** 0.9.44 beendet sie. 0.9.45 legt
  sie bei seinem ersten Start wieder an. Ein einmaliger Zeitplan, dessen Zeit
  vorbei ist, wird nicht wieder angelegt.
- **Archiviere die Sessions, die Pipelines mit `tools: decision` oder
  `tools: false` angelegt haben, bevor du zurückgehst:** 0.9.44 führt sie mit
  allen Tools des Relays aus.
- **Offene Pipeline-Karten bleiben in der Inbox.** Eine dort zu beantworten
  oder zu verwerfen bewegt auf 0.9.44 keinen Lauf, aber zurück auf 0.9.45
  wird diese Antwort beim Start angewendet. Lass die Karten offen, wenn du
  später entscheiden willst.
- **0.9.44 verwirft die Einstellung run pipeline scripts** jedes gekoppelten
  Relays: Es behält nur die Kopplungsfelder, die es kennt. Zurück auf 0.9.45
  ist die Einstellung für jedes gekoppelte Relay aus, darum scheitern ihre
  Skript-Schritte hier, bis du sie in **⚙️ Settings → Relays** wieder
  einschaltest.
- **Schalter (Migration 0072) liest 0.9.44 oder älter nicht;** ihre Werte
  und Umschaltungen bleiben in der Datenbank. Zurück auf 0.9.45 hat jeder
  Schalter den Wert, den er vorher hatte, und einer, der nie gesetzt wurde,
  ist aus.
- **Die Projektseite eines gekoppelten Relays öffnet sich wieder nur auf
  seiner Heimat,** und Gruppen, die an das Projekt eines gekoppelten Relays
  gehängt sind, zeigen es nicht mehr.
- **0.9.44 misst die Projektaufrufe eines gekoppelten Relays nicht mehr an
  der Berechtigung dieses Relays für diese Kopplung;** das *full*, das in
  Kopplungen ohne gespeicherte Berechtigung geschrieben wurde, bleibt.
- **Ein Claude-, Claude-API- oder DeepSeek-Chat mit nur einer gespeicherten
  Vorgabe** schlägt beim Senden wieder fehl, bis du ein Modell wählst.
- **Gehst du zu 0.9.43 oder älter zurück,** gelten auch die
  [Hinweise zu 0.9.44](#downgrade-0-9-43).

<a id="downgrade-0-9-43"></a>

### Zurück zu 0.9.43 <kbd>Neu in 0.9.44</kbd>

Zurück ist möglich: `oar update --to 0.9.43` oder `npm install -g
@oar-sh/oar@0.9.43`. In einem Git-Checkout: `git checkout v0.9.43`, `npm ci`,
dann ein Relay-Neustart. Die Migrationen 0059 und 0060 haben nur Tabellen
hinzugefügt, die 0.9.43 nicht liest: 0.9.43 startet auf der Datenbank, wie sie
ist, ohne Warnung. Was sich ändert:

- **Karten, die 0.9.44 für archivierte Sessions behalten hat, erscheinen
  wieder in der Inbox** und zählen in ihrer Badge, da 0.9.43 jede
  unbeantwortete Karte listet; beantworte oder verwirf sie dort.
- **Noch nicht zugestellte Freigaben von Beanspruchungen bleiben ungesendet.**
  Das gekoppelte Relay, das das Projekt hält, hält diese Beanspruchungen; sein
  Eigentümer gibt sie dort mit **Release claim…** (Beanspruchung freigeben…)
  frei, sobald es 0.9.44 ausführt.
- **Cancel move** (Umzug abbrechen) **kann hier wieder erzwungen abbrechen**,
  wenn das andere Relay nicht gefragt werden kann. Nutze es nicht für einen
  Umzug, den jenes Relay vielleicht angenommen hat: Das Projekt wäre dann auf
  beiden Relays.
- **Manche Schreibzugriffe auf das Projekt eines gekoppelten Relays warten
  wieder in einer Warteschlange** (bis zu 14 Tage), solange jenes Relay weg ist, und die gekoppelten
  Relays mit 0.9.44 lehnen einen Schreibzugriff mit einer `version` an dieses
  Relay ab (`PROJECT_HOME_OUTDATED`).
- **Über `relay_tool` wird wieder entschieden, wenn die CLI einer Session
  startet**, sodass eine CLI, die startet, während das Relay neu startet, ohne
  es sein kann, bis sie neu startet.
- **Für ein gekoppeltes Relay zurückgehaltene Antworten werden nicht
  gesendet,** und die Karten jenes Relays werden wieder dort beantwortet. Zieh
  zurückgehaltene Antworten zurück, bevor du zurückgehst, oder beantworte diese
  Karten auf ihrem eigenen Relay.
- **Der Startbildschirm wartet wieder auf den Service Worker,** ohne
  Zeitlimit, wie in 0.9.43.
- **Die 🔍-Suche verliert ihre Tabs** und durchsucht jede Konversation.
- **Gehst du auf 0.9.42 oder älter zurück,** gelten auch die
  [Hinweise zu 0.9.43](#downgrade-0-9-42): Die Felder Default model der
  Provider-Tabs kommen zurück, unter Windows mit eingeschaltetem Autostart
  schalte Autostart aus (`oar autostart off`), bevor du zurückgehst, und für 0.9.41 oder älter halte deine Bot-Tokens bereit.

<a id="downgrade-0-9-42"></a>

### Zurück zu 0.9.42 <kbd>Neu in 0.9.43</kbd>

Zurück ist möglich: `oar update --to 0.9.42` oder `npm install -g
@oar-sh/oar@0.9.42`. In einem Git-Checkout: `git checkout v0.9.42`, `npm ci`,
dann ein Relay-Neustart. Migration 0056 hat nur Daten geändert: 0.9.42 startet
auf der Datenbank, wie sie ist, ohne Warnung. Was sich ändert:

- **Chats behalten die Modelle, die 0056 ihnen gab.** 0.9.42 liest dieses
  Modell als das eigene des Chats, wie 0.9.43.
- **Die Felder Default model der Provider-Tabs kommen zurück**, mit den
  Werten, die vor 0.9.43 gespeichert waren (0.9.43 ließ sie in der Datenbank
  und ignorierte jede Änderung), und 0.9.42 nutzt sie wieder für einen Chat
  oder ein Senden ohne Modell.
- **Unter Windows mit eingeschaltetem Autostart: Schalte Autostart aus, bevor
  du zurückgehst.** 0.9.42 erkennt den Starter nicht, den 0.9.43 geschrieben
  hat, und lässt ihn liegen: Er startet 0.9.42 nach jedem Ende außer einem
  sauberen Stopp wieder, ohne die Wartezeiten zwischen den Starts, sodass ein
  erzwungenes `oar stop --now` das Relay zurückkommen sehen kann. Führe auf
  0.9.43 `oar autostart off` aus, geh zurück und schalte Autostart auf 0.9.42
  wieder ein (`oar autostart signin` oder `boot`). `relay-supervisor.log` und
  die Zustandsdatei des Supervisors bleiben liegen und schaden nicht.
- **Gehst du auf 0.9.41 oder älter zurück,** gelten auch die
  [Hinweise zu 0.9.42](#downgrade-0-9-41): Die Bots verstummen, und diese
  Version entfernt die Bot-Tokens aus `relay-secrets.json`, wenn sie die Datei
  das nächste Mal schreibt. Halte deine Bot-Tokens bereit, bevor du
  zurückgehst.

<a id="downgrade-0-9-41"></a>

### Zurück zu 0.9.41 <kbd>Neu in 0.9.42</kbd>

Zurück ist möglich: `oar update --to 0.9.41` oder `npm install -g
@oar-sh/oar@0.9.41`. In einem Git-Checkout: `git checkout v0.9.41`, `npm ci`,
dann ein Relay-Neustart. Die Datenbank bleibt bei Migration 0055: Nichts wird
rückgängig gemacht, und 0.9.41 startet auf ihr und ignoriert die Bot-Tabellen.
Was sich ändert:

- **Die Bots verstummen.** 0.9.41 hat keine Bots: kein Polling, keine
  Nachrichten an Telegram, nichts aus dem verknüpften Chat erreicht eine
  Session, und die Einstellungen haben keinen Tab **Bots**. Ihre Zeilen
  bleiben in der Datenbank und funktionieren nach einem Upgrade wieder.
- **0.9.41 kann die Bot-Tokens aus `relay-secrets.json` verlieren.** Es liest
  die Datei ohne die Bots, und wenn es die Datei das nächste Mal schreibt,
  sind die Tokens und Webhook-Secrets der Bots weg: bei einer Rotation des
  Besitzer-Tokens in den Einstellungen oder mit `oar setup --new-token`, oder
  wenn ein Token zurück in `config.json` kommt. Ein Start, der die Datei nur
  liest, behält sie. Zurück auf 0.9.42 zeigt ein solcher Bot "Not polling:
  the bot has no token." und braucht sein Token wieder über **Replace token**
  (Token ersetzen); sein Name, seine Benachrichtigungsschalter, sein
  verknüpfter Chat und seine Session-Verknüpfungen sind noch da. Halte deine
  Bot-Tokens bereit, bevor du zurückgehst.
- **Ein Bot im Webhook-Modus bleibt bei Telegram registriert**, solange
  0.9.41 läuft, das Telegrams Zustellungen mit einem Fehler beantwortet, weil
  es diese Route nicht hat. 0.9.42 bittet Telegram nie, wartende Updates zu
  verwerfen: Zurück auf 0.9.42 nimmt der Bot die Updates, die Telegram noch
  hält, wenn Telegram sie erneut schickt. Wie lange Telegram sie aufbewahrt,
  ist Telegrams Regel.

<a id="downgrade-0-9-40"></a>

### Zurück zu 0.9.40 <kbd>Neu in 0.9.41</kbd>

Zurück geht ohne Risiko: `oar update --to 0.9.40` oder `npm install -g
@oar-sh/oar@0.9.40`. In einem Git-Checkout: `git checkout v0.9.40`, `npm ci`,
dann ein Relay-Neustart. Es gibt keine Migration rückgängig zu machen; 0.9.40
startet auf der Datenbank, wie 0.9.41 sie hinterlassen hat. Was sich zurück
ändert:

- **Ein gespeicherter xAI-API-Key wird nicht verwendet.** Er bleibt in der
  Datenbank, aber 0.9.40 liest und zeigt ihn nicht und hat kein Feld, um ihn
  zu entfernen: Grok meldet sich mit `XAI_API_KEY` aus der Umgebung des Relays
  oder dem `grok login` des Hosts an. Nach dem nächsten Update auf 0.9.41 ist
  der gespeicherte Key wieder in Gebrauch.
- **`XAI_API_KEY` aus der Umgebung des Relays erreicht wieder jeden Worker**,
  wie vor 0.9.41.
- **Tab-Ereignisse erreichen Abonnements, egal was Agents may use linked
  browsers sagt**, und ein Abonnement darauf wird nicht mehr abgelehnt,
  solange die Einstellung aus ist.
- **Eine Antwort auf die Karte eines Plan-Stubs bei einem archivierten oder
  umziehenden Projekt schließt die Karte und wird nicht in die Slice
  geschrieben**, wie vor 0.9.41. Die Stub-Untergrenze eines Projekts nimmt
  wieder `true`, `"12"` oder `""` an.

<a id="downgrade-0-9-39"></a>

### Zurück zu 0.9.39 <kbd>Neu in 0.9.40</kbd>

Zurück geht ohne Risiko: `oar update --to 0.9.39` oder `npm install -g
@oar-sh/oar@0.9.39`. In einem Git-Checkout: `git checkout v0.9.39`, `npm ci`,
dann ein Relay-Neustart. 0.9.39 startet auf der aktualisierten Datenbank, wie
sie ist: Es übergeht die neuen Spalten und die neue Tabelle und lässt sie in
Ruhe. Was sich zurück ändert:

- **Merged-Markierungen werden weder gezeigt noch gesetzt.** 0.9.39 zeigt
  keine Markierung **merged** und setzt keine, wenn eine Commit-Prüfung ok
  antwortet. Die Markierungen bleiben in der Datenbank und zeigen sich auf
  0.9.40 wieder.
- **Ein Plan-Stub ist eine gewöhnliche geplante Slice.** Er behält Key
  `ps-NNNN`, Titel, Notizen und Meilenstein, ohne Frage und Antwort seiner
  Karte. Eine Antwort, die du seiner Karte unter 0.9.39 gibst, wird nicht in
  die Slice geschrieben, auch nicht nach dem Schritt zurück nach vorn; die
  Karte behält sie. Zurück auf 0.9.40 zeigen sich die Stubs wieder mit dem,
  was in sie geschrieben wurde, und der nächste Stub wird hinter jedem
  `ps-`-Key nummeriert, sodass keine Nummer zweimal vergeben wird.
- **Die Seite des Projekts hat keine „…“-Menüs**, kein **Add milestone**
  (Meilenstein hinzufügen) und kein **Remove** an Links; **Reopen** und
  **Move** einer Slice sind wieder in ihrem aufgeklappten Teil.
- **Ein Projekt, das zu oder von einem Relay auf 0.9.39 umzieht**, kommt ohne
  seine Merged-Markierungen, die Karten seiner Stubs und seine
  Stub-Untergrenze an; seine Slices bleiben mit Keys, Titeln und Notizen.

<a id="downgrade-0-9-37"></a>

### Zurück zu 0.9.37 <kbd>Neu in 0.9.38</kbd>

Zurück geht ohne Risiko: `oar update --to 0.9.37` oder `npm install -g
@oar-sh/oar@0.9.37`. In einem Git-Checkout: `git checkout v0.9.37`, `npm ci`,
dann ein Relay-Neustart. Es gibt keine Datenbankänderung, die rückgängig zu
machen wäre. Was sich zurück ändert:

- **Ein Repository-Vorschlag wartet ungesehen.** 0.9.37 zeigt kein
  **Proposed by …** (Vorgeschlagen von …) auf der Seite des Projekts und keine
  Karte **Repository · waits on you** (Repository · wartet auf dich), und er
  lässt sich dort weder bestätigen noch verwerfen. Commit-Prüfungen verwenden
  weiter das Repository, das du bestätigt hast. Zurück auf 0.9.38 zeigt sich
  der wartende Vorschlag wieder, wie er war. Unter 0.9.37 kommen `repo` und
  `branch` eines Agents wieder unter `ignored` zurück, und ein Aufruf ohne
  sonst etwas wird abgelehnt, weil er nichts zu tun hat.
- **Die neuen Warnungen gehen.** Eine geprüfte Slice, deren Commit-Prüfung
  noch aussteht, zeigt wieder `commit_check` („The commit check is still
  pending.“), einmal gemeldet nach ihrer ersten stündlichen erneuten Prüfung,
  und es gibt keine Karte **Commit check · waits on you** (Commit-Prüfung ·
  wartet auf dich); `reopened` und `verified_before_dependency` werden nicht
  gezeigt. Das `verified` eines Agents auf einer geprüften Slice wird als
  unverändert beantwortet und führt keine Prüfung aus.
- **Eine Repository-Zeile mit einem unsichtbaren oder bidirektionalen
  Steuerzeichen**, oder ein Branch mit einem Nicht-ASCII-Leerzeichen, lässt
  sich unter 0.9.37 wieder speichern.
- **Die Seite eines Projekts, per Link mit dem Key des Projekts geöffnet,**
  hält ihre aufgeklappten Meilensteine, aufgeklappten Slices und den letzten
  Besuch wieder getrennt von der Seite aus der Liste; was 0.9.38 schon
  zusammengeführt hat, bleibt bei der Seite aus der Liste.
- **Linien von Urhebern, die 0.9.38 ergänzt hat, bleiben**, und 0.9.37
  verwendet sie.

<a id="downgrade-0-9-36"></a>

### Zurück zu 0.9.36 <kbd>Neu in 0.9.37</kbd>

Zurück geht ohne Risiko: `oar update --to 0.9.36` oder `npm install -g
@oar-sh/oar@0.9.36`. In einem Git-Checkout: `git checkout v0.9.36`, `npm ci`,
dann ein Relay-Neustart. Es gibt keine Datenbankänderung, die rückgängig zu
machen wäre. Was sich zurück ändert:

- **Eine verschobene Slice bleibt, wohin sie verschoben wurde.** 0.9.36 zeigt
  sie in dem Meilenstein, in den sie kam, an ihrer Stelle dort, mit ihrer ID,
  ihrem Zustand, ihrer Historie, ihren Links, Prüfungen und Abhängigkeiten;
  beide Meilensteine behalten ihre Reihenfolge.
- **Die Änderungen des Projekts nennen nur, wohin eine Slice kam:** Ein
  Verschieben erscheint als „Slice <key> moved to <milestone>“, ohne den
  Meilenstein, aus dem sie kam.
- **Unter 0.9.36 lassen sich Slices nicht verschieben.** Seine Seite hat kein
  **Move to milestone…** (In Meilenstein verschieben…), und das
  `update_project` eines Agents lässt `slices.move` weg: Ein Aufruf, der nur
  verschiebt, wird mit „update_project needs something to do: create, name,
  goal, milestones, slices, close_milestone or propose“ abgelehnt, und ein
  Aufruf, der mehr tut, macht seine übrigen Änderungen und listet
  `slices.move` als ignoriert.
- **Ein Verschieben im Projekt eines gekoppelten Relays**, das 0.9.37
  ausführt, erreicht ein `project_changed`-Abonnement hier als
  `warning on slice "<key>" (<id>)`.

<a id="downgrade-0-9-35"></a>

### Zurück zu 0.9.35 <kbd>Neu in 0.9.36</kbd>

Zurück geht ohne Risiko: `oar update --to 0.9.35` oder `npm install -g
@oar-sh/oar@0.9.35`. In einem Git-Checkout: `git checkout v0.9.35`, `npm ci`,
dann ein Relay-Neustart. 0.9.35 startet auf der aktualisierten Datenbank, wie
sie ist: Es ignoriert die neuen Tabellen und Spalten und lässt sie in Ruhe.
Was sich zurück ändert:

- **Schließ Projektimporte vorher ab oder verwirf sie.** 0.9.35 kennt keine
  Importe. Ein Entwurf, den ein Import angelegt hat, erscheint unter
  **Projects** (Projekte) als einfacher Entwurf, ohne **Confirm** (Bestätigen)
  oder **Discard** (Verwerfen), und sein Key bleibt belegt. Die Session des
  Imports läuft als gewöhnliche Agent-Session weiter, ohne die Grenzen eines
  Imports. Zurück auf 0.9.36 hat der Entwurf wieder sein **Confirm** und
  **Discard**.
- **Nimm einen geparkten Meilenstein vorher wieder auf, oder schließ ihn ab.**
  0.9.35 zeigt einen geparkten Meilenstein wie einen offenen, ohne die
  Markierung **parked** (geparkt). Seine Slices zählen wieder zum Fortschritt
  des Projekts, und ein Agent, der nach der nächsten Slice fragt, kann eine
  davon bekommen. Ein Agent kann nicht parken oder wieder aufnehmen: Ein
  Aufruf, der nur parkt oder wieder aufnimmt, wird mit „update_project needs
  something to do: create, name, goal, milestones, slices or close_milestone“
  abgelehnt, und ein Parken in einem Aufruf, der mehr tut, wird weggelassen.
  Zurück auf 0.9.36 ist der Meilenstein wieder geparkt.
- **Unter 0.9.35 wird kein Verbrauch gezählt.** Die Seite eines Projekts hat
  keinen Teil **Usage** (Verbrauch), und Turns unter 0.9.35 werden nie
  gezählt, auch nicht nach dem nächsten Update. Was vorher gezählt wurde,
  bleibt in der Datenbank und erscheint auf 0.9.36 wieder.
- **Ständige Regeln bleiben erhalten, werden aber nicht mitgegeben.** 0.9.35
  setzt die Regeln eines Projekts nicht in den ersten Prompt einer Session;
  Agents lesen sie weiter mit `read_project`. Eine Regel, die ein Agent
  vorgeschlagen hat, hat unter 0.9.35 keine Karte und wartet; zurück auf
  0.9.36 erscheint ihre Karte wieder.
- **Beantworte vorher einen Umzug, der auf dein Annehmen wartet.** 0.9.35
  kann ihn weder zeigen noch annehmen. Das Relay, von dem das Projekt kommt,
  fragt nach dem Umzug, hört, dass dieses Relay ihn nicht kennt, und beendet
  ihn: Das Projekt bleibt dort und nimmt wieder Schreibzugriffe an, und hier
  landet nichts. Zurück auf 0.9.36 erscheint seine Karte wieder, und
  **Accept** (Annehmen) zieht ihn dann nur zurück.

<a id="downgrade-0-9-34"></a>

### Zurück zu 0.9.34 <kbd>Neu in 0.9.35</kbd>

Zurück geht ohne Risiko: `oar update --to 0.9.34` oder `npm install -g
@oar-sh/oar@0.9.34`. In einem Git-Checkout: `git checkout v0.9.34`, `npm ci`,
dann ein Relay-Neustart. 0.9.34 startet auf der aktualisierten Datenbank, wie
sie ist: Es ignoriert die neuen Tabellen und Spalten und lässt sie in Ruhe.
Was sich zurück ändert:

- **Projekte sind nicht zu sehen, aber nicht weg.** 0.9.34 hat keine
  Projektansicht, keine Projektseite und keine Projektaktionen in
  `relay_tool`. Die Projekte, ihr Verlauf, das Projekt der Sessions und die
  abgelegten Karten bleiben in der Datenbank. Eine Karte, die unter 0.9.34 in
  einer Session entsteht, die an einem Projekt arbeitet, wird trotzdem unter
  ihrer Slice abgelegt. Zurück auf 0.9.35 sind sie wieder da.
- **Änderungen, die auf ein gekoppeltes Relay warten, warten weiter.** 0.9.34
  stellt sie nicht zu. Zurück auf 0.9.35 gehen sie bei seinem Start der Reihe
  nach hinaus; eine, die mehr als 14 Tage gewartet hat, wird stattdessen
  verworfen, und die Session, die sie gemacht hat, erfährt es.
- **Einen Umzug vor dem Zurückgehen abschließen.** Ein Umzug, der nicht
  abgeschlossen ist, bleibt unter 0.9.34 offen, und nichts fragt das andere
  Relay danach. Zurück auf 0.9.35 wird der Umzug bei seinem Start wieder
  aufgenommen und wie üblich abgeschlossen. Kläre oder beende einen Umzug
  vorher, wenn du kannst.
- **Ein pausiertes Projekt hält unter 0.9.34 keine Agent-Sessions mehr an**;
  es gibt keine Karte, und die Session startet.

<a id="downgrade-0-9-33"></a>

### Zurück zu 0.9.33 <kbd>Neu in 0.9.34</kbd>

Der Weg zurück ist sicher: `oar update --to 0.9.33` oder
`npm install -g @oar-sh/oar@0.9.33`. In einem Git-Checkout:
`git checkout v0.9.33`, `npm ci`, dann ein Neustart des Relays. 0.9.34 fügt
keine Migration und keine Tabelle hinzu. Was sich zurück ändert:

- **0.9.33 behält die gespeicherten Rechte und ignoriert sie.** Die Stufe von
  **Create session groups** (Session-Gruppen anlegen) bleibt in der Datenbank,
  und jedes **Allow for this session** (Für diese Session erlauben) bleibt
  neben den Relay-Freischaltungen der Konversation. 0.9.33 zeigt sie nirgends
  an, weder in Settings noch in `list_relays`, zählt sie nicht als
  freigeschaltetes Relay (ein gesperrtes Relay bleibt gesperrt) und entfernt
  sie nur zusammen mit den Freischaltungen dieser Konversation. Zurück auf
  0.9.34 sind die Stufe und die erlaubten Sessions wieder da.
- **Agents legen auf 0.9.33 keine Gruppen an.** Ein Agent, der eine Session
  startet und dabei eine Gruppe nennt, die es nicht gibt, bekommt die Session
  in keiner Gruppe, mit dem Hinweis, dass nur du Gruppen anlegst; es erscheint
  keine Karte, gleich welche Stufe gespeichert ist. Gruppen, die Agents auf
  0.9.34 angelegt haben, bleiben; auch 0.9.33 entfernt eine, sobald ihre letzte
  Session sie verlässt.

<a id="downgrade-0-9-32"></a>

### Zurück zu 0.9.32 <kbd>Neu in 0.9.33</kbd>

`oar update --to 0.9.32` reicht, und `npm install -g @oar-sh/oar@0.9.32`
geht ebenso. In einem Git-Checkout: `git checkout v0.9.32`, `npm ci`, dann ein
Neustart des Relays.

- **Kein Schritt an der Datenbank.** 0.9.33 fügt keine Migration und keine
  Einstellung hinzu und speichert keine Copilot-Option: Es setzt jede
  Copilot-Session beim Start auf.
- **Copilot funktioniert mit Copilot CLI 1.0.113 und neuer wieder nicht.**
  0.9.32 startet die Copilot-Laufzeit so, wie ältere CLIs es brauchen, und
  diese lehnen das ab: Jeder Copilot- und OpenAI-Turn schlägt fehl, und die
  Modellliste und der Import von Sessions schlagen ebenfalls fehl. Nur eine
  Copilot CLI von 1.0.112 oder älter funktioniert mit 0.9.32, und 0.9.33 lehnt
  genau diese wieder ab.
- **`oar update --to 0.9.32` wird von 0.9.33 ausgeführt.** Es installiert mit
  `--ignore-scripts`, und auf Termux, 32-Bit-ARM und FreeBSD prüft es zuerst die
  Build-Tools. Baut sich das Binding von 0.9.32 nicht, behält es das Binding,
  auf dem das Relay läuft (beide kommen mit better-sqlite3 13.0.3), und 0.9.32
  startet damit. Spätere Updates werden wieder von 0.9.32 ausgeführt, ohne
  diese Prüfung. Installierst du stattdessen mit
  `npm install -g @oar-sh/oar@0.9.32`, führe danach auf Termux, 32-Bit-ARM und
  FreeBSD `oar build-native` aus.
- **Die Seite lädt ihre Bibliotheken wieder von jsDelivr und cdnjs**, ohne die
  Seitenrichtlinie, und Bilder und Videos, die ein Agent von einer anderen
  Website verlinkt, werden wieder geladen, im Chat und in **🖼️ Media**.
- **Eine leere SDK-Statuszeile** kann ein Start von 0.9.32 wieder schreiben;
  0.9.32 liest sie wie zuvor.

<a id="downgrade-0-9-31"></a>

### Zurück zu 0.9.31 <kbd>Neu in 0.9.32</kbd>

`oar update --to 0.9.31` reicht, und `npm install -g @oar-sh/oar@0.9.31`
geht ebenso. In einem Git-Checkout: `git checkout v0.9.31`, `npm ci`, dann ein
Neustart des Relays.

- **Kein Schritt an der Datenbank.** 0.9.32 fügt keine Migration hinzu und
  speichert nichts, was 0.9.31 nicht lesen kann. Ein Turn, der als hängend
  fehlgeschlagen ist, behält seine Notiz.
- **Das Preview-Limit ist wieder `previews.maxLive`.** 0.9.31 liest
  **Maximum live previews** (Maximale Zahl an Live-Previews) nicht; der
  gespeicherte Wert bleibt in der Datenbank und bewirkt nichts. Das Limit ist
  `previews.maxLive` aus `config.json`, oder 8 ohne den Eintrag, und
  `previews.maxLive: 0` heißt wieder 8. Aktive Previews bleiben, bis sie
  geschlossen werden. Zurück auf 0.9.32 gilt der gespeicherte Wert des
  Schiebereglers wieder.
- **Claudes Balken können wieder verschwinden.** 0.9.31 zeigt die gespeicherte
  Claude-Messung so, wie sie ist, einen von einem früheren Turn behaltenen
  Balken eingeschlossen, ohne den Hinweis auf sein Alter, und auch einen,
  dessen Zeitfenster schon zurückgesetzt wurde, bis der nächste Claude-Turn
  sie ersetzt. Ab dann ersetzt ein Turn, der nur einige der Limits liest, die
  Balken wieder, und jeder Claude-Turn durchsucht beim Ende wieder die
  Verläufe. Eine Karte ohne Balken sagt wieder, die Session melde sich mit
  einem API-Key oder über einen Drittanbieter an, auch wenn die gespeicherte
  Messung ein Lesen der Limits ist, das fehlschlug oder in ein Timeout lief.
- **`relay_info` listet wieder alles.** Es nennt `provider` und `verbose`,
  wenn ein Agent sie übergibt, in `ignored`, und die Ergebnisse von
  `relay_tool` sind wieder eingerückt.
- **Grok** schneidet Tool-Ergebnisse wieder bei 20.000 Bytes ab, außer die
  Umgebung des Workers setzt `GROK_MAX_MCP_OUTPUT_BYTES` oder
  `MAX_MCP_OUTPUT_BYTES`. Der erste
  Relay-Tool-Aufruf eines neuen Chats kann wieder scheitern, Text rund um einen
  Tool-Aufruf wird wieder zusammengeklebt, und die Verbrauchskarte sagt nicht
  mehr, warum sie keine Zahl hat.
- **Die Inbox öffnet mit All.** 0.9.31 liest die Inbox-Ansicht nicht, die
  0.9.32 im Browser speichert, und den älteren Key mit deiner Wahl **Mine**
  (Meine) oder **Agents** hat 0.9.32 entfernt. **Unanswered** (Unbeantwortet),
  **This relay** (Dieses Relay), Gruppen und Einklappen gibt es dort nicht.
  Zurück auf 0.9.32 erscheint die Inbox wieder so, wie du sie verlassen
  hattest; ein **Mine** oder **Agents**, das du zwischendurch unter 0.9.31
  gewählt hast, geht verloren.
- **🔥 geht zurück auf 5 Minuten.** 0.9.31 ignoriert das Zeitfenster, das du
  eingestellt hast, und nutzt seine festen 5 Minuten; ob 🔥 an ist, bleibt
  erhalten. Zurück auf 0.9.32 ist dein eingestelltes Zeitfenster wieder da.
- **Ein stiller Claude-Turn hält den Chat wieder fest**, bis du **Stop**
  (Stoppen) drückst, und wenn Claude Code den Stopp ignoriert, bis **☠️ Kill
  session** (Session beenden). 0.9.31 schreibt eine solche Stille nur ins Log
  des Workers.
- **Gekoppelte Relays:** Eine Inbox unter 0.9.32 listet die Einträge eines
  Relays mit 0.9.31 ohne Gruppen, und eine Inbox unter 0.9.31 ignoriert die
  Gruppen, die ein Relay mit 0.9.32 schickt.

<a id="downgrade-0-9-30"></a>

### Zurück zu 0.9.30 <kbd>Neu in 0.9.31</kbd>

`oar update --to 0.9.30` reicht, und `npm install -g @oar-sh/oar@0.9.30`
geht ebenso. In einem Git-Checkout: `git checkout v0.9.30`, `npm ci`, dann ein
Neustart des Relays.

- **Kein Schritt an der Datenbank.** 0.9.31 fügt keine Migration hinzu und
  speichert nichts, was 0.9.30 nicht liest. Kompaktierte Chats bleiben auf dem
  Provider, auf dem sie angelegt wurden.
- **Der Schalter von Copilot behält seinen Wert.** Ein Fall ist anders: Ist
  das Datenbank-Update, das Copilot für ein Relay in Gebrauch eingeschaltet
  hält, unter 0.9.31 fehlgeschlagen, ist der Schalter noch nicht gesetzt.
  0.9.30 führt dieses Update bei seinem Start erneut aus und hält Copilot,
  wenn es gelingt, eingeschaltet, wie es der nächste Start von 0.9.31 täte.
  Schlägt es wieder fehl, hält 0.9.30 Copilot nicht aus: Es entscheidet den
  Schalter anhand der Copilot CLI (ein, wenn sie installiert ist und einmal
  gelaufen ist, sonst aus) und speichert diese Antwort. Lässt sich auch diese
  Antwort nicht speichern, bricht 0.9.30 gleich nach dem Start ab, weil sein
  erstes Lesen des Schalters einen Fehler wirft.
- **Zurück auf 0.9.31** hat der Schalter den Wert, den er hatte.

<a id="downgrade-0-9-29"></a>

### Zurück zu 0.9.29 <kbd>Neu in 0.9.30</kbd>

`oar update --to 0.9.29` reicht, und `npm install -g @oar-sh/oar@0.9.29`
geht ebenso. In einem Git-Checkout: `git checkout v0.9.29`, `npm ci`, dann ein
Neustart des Relays.

- **Kein Schritt an der Datenbank.** 0.9.29 startet und läuft auf der
  Datenbank, wie sie ist. Die Einstellung, die der Schalter von Copilot
  speichert, liest 0.9.29 nie.
- **Copilot ist wieder eingeschaltet,** egal was sein Schalter sagte, wie es
  in 0.9.29 immer war, und Copilot-Chats nehmen wieder Nachrichten an.
- **Leere Chats wechseln wieder,** beim Speichern von Einstellungen, nie beim
  Start. Jedes Speichern im Grok-Tab verschiebt Chats, die noch keine
  Nachricht gesendet haben, von Copilot zu Grok, solange Grok eingeschaltet
  ist, und von Grok zu Copilot, solange es ausgeschaltet ist. Das Ausschalten
  von Claude oder Claude API und das Entfernen des Keys von OpenAI, Cursor,
  DeepSeek oder Claude API verschieben die leeren Chats dieses Providers zu
  Copilot. Ein leerer Chat, der unter 0.9.30 bei ausgeschaltetem Grok bei Grok
  geblieben ist, wechselt also beim nächsten Speichern im Grok-Tab, nicht erst
  bei einem neuen Ausschalten; bei den anderen Providern wechselt er nur bei
  einem neuen Ausschalten oder beim Entfernen des Keys.
- **Zurück auf 0.9.30** hat der Schalter den Wert, den er hatte.

<a id="downgrade-0-9-28"></a>

### Zurück zu 0.9.28 <kbd>Neu in 0.9.29</kbd>

`oar update --to 0.9.28` reicht, und `npm install -g @oar-sh/oar@0.9.28`
geht ebenso. In einem Git-Checkout: `git checkout v0.9.28`, `npm ci`, dann ein
Neustart des Relays.

- **Kein Schritt an der Datenbank.** Beide Versionen nutzen dasselbe Schema.
- **Push-Benachrichtigungen funktionieren weiter.** 0.9.28 bringt das Paket
  `web-push` zurück und signiert mit denselben Keys aus der Datenbank, sodass
  dieselben Geräte weiter Benachrichtigungen bekommen.
- **Archivieren bricht eingereihte Nachrichten nicht mehr ab:** Ein geplanter
  Prompt, ein Ereignis oder eine Folgenachricht in der Queue einer
  Konversation, die du unter 0.9.28 archivierst, kann sie wieder starten.

<a id="downgrade-0-9-27"></a>

### Zurück zu 0.9.27 <kbd>Neu in 0.9.28</kbd>

`oar update --to 0.9.27` reicht, und `npm install -g @oar-sh/oar@0.9.27`
geht ebenso. In einem Git-Checkout: `git checkout v0.9.27`, dann ein Neustart
des Relays.

- **Kein Schritt an der Datenbank.** 0.9.27 ignoriert die drei Spalten, die
  Migration 0042 hinzugefügt hat.
- **Verspätete Antworten hören auf.** Eine verspätete Antwort, die erfasst,
  aber noch nicht zugestellt wurde, bleibt unzugestellt. Ein Prompt, der ohne
  Warten gesendet wurde, weckt einen beobachtenden Agent wieder mit
  `turn_end`, wie vor 0.9.28.
- **Der Schleifenschutz steht wieder fest auf 30.** 0.9.27 ignoriert die
  Einstellung **Loop guard** (Schleifenschutz) und die Konversationen, für die
  du **Allow for this session** (Für diese Session erlauben) geantwortet hast:
  Es fragt in jeder Konversation nach 30 Prompts. Beides bleibt für ein
  späteres Update gespeichert.
- **Die Schalter kommen zurück, wie sie waren.** 0.9.27 liest seine
  gespeicherten Feature-Werte wieder, da nichts gelöscht wurde: Ein Schalter,
  den du auf aus gestellt hattest, ist dort wieder aus.
- **Die Extension-Engine kommt zurück.** 0.9.27 liest die gespeicherte
  **Copilot engine** (Copilot-Engine) wieder, und sein `oar copilot` schreibt
  den globalen Wrapper in `~/.copilot/extensions/web-relay/` bei seinem
  nächsten Lauf wieder.
- **Die Copilot CLI bleibt.** Eine CLI, die aus **Settings → Providers →
  Copilot** (Einstellungen → Provider → Copilot) installiert wurde, bleibt
  installiert, und 0.9.27 nutzt sie. Dort ist die Zeile wieder nur lesbar, und
  eine CLI, die installiert oder aktualisiert wird, während das Relay läuft,
  braucht einen Neustart des Relays. Unter macOS sucht 0.9.27 nur in
  `~/Library/Application Support/copilot/pkg`, nicht in
  `~/Library/Caches/copilot/pkg`, wo die CLI ihre Versionen ablegt, und fällt
  deshalb auf die Extension-Engine zurück.
- **Danach zurück zu 0.9.28:** Ein Prompt, den 0.9.27 gesendet hat und dessen
  Antwort keine Wartezeit abgeholt hat, bekommt dann seine verspätete Antwort,
  solange 0.9.27 ihn noch aufbewahrt hat (einen Tag). Einer, dessen Antwort
  ein Warten erhalten hat, bekommt keine.

<a id="downgrade-0-9-26"></a>

### Zurück zu 0.9.26 <kbd>Neu in 0.9.27</kbd>

`oar update --to 0.9.26` reicht, auch unter npm 12: 0.9.26 führt kein
Installationsskript aus. `npm install -g @oar-sh/oar@0.9.26` geht ebenso, und
wo der Installer OAR nach `~/.oar/npm` gelegt hat, auch `curl -fsSL oar.sh/install |
OAR_VERSION=0.9.26 sh`. In einem Git-Checkout: `git checkout v0.9.26`, dann ein
Neustart des Relays.

- **Zuerst gekoppelte Relays entfernen.** Entferne unter **Settings → Relays**
  (Einstellungen → Relays) jedes gekoppelte Relay, bevor du zurückgehst, und
  kopple danach neu. 0.9.26 kennt keine Keys und schickt einmal pro Minute sein
  eigenes Relay-Token an jedes gekoppelte Relay, bei dem es liest, dass es
  dieses Token nutzt. 0.9.27 speichert seine Kopplungen mit Key und ohne Token
  stattdessen mit einem festen Platzhalter, 0.9.26 schickt also diesen, das
  andere Relay lehnt ihn ab, und die Zeile zeigt *unauthorized* (nicht
  autorisiert); ein von Hand geänderter Eintrag bekäme das Token aber weiterhin.
- **Das Relay-Token.** 0.9.26 liest sein Token aus `config.json`, die keins
  mehr enthält; es denkt sich also bei jedem Start eines aus und antwortet
  allen mit `401`. Führ dort `oar setup --new-token` aus: Es schreibt ein neues
  Token in `config.json` und zeigt es an.
- **Browser melden sich erneut an.** 0.9.26 kennt keine Browser-Sessions: Es
  ignoriert die Tabelle, die Migration 0041 hinzugefügt hat, und jeder Browser
  bekommt das Anmeldefeld. Melde dich mit dem Token aus
  `oar setup --new-token` an.
- **Kein Schritt an der Datenbank.** 0.9.26 ignoriert, was 0.9.27 der
  Datenbank hinzugefügt hat.
- **Danach zurück zu 0.9.27:** Das Token, das `oar setup --new-token` in
  `config.json` geschrieben hat, wird wieder zum Relay-Token, als Hash, und die
  Web-Oberfläche sagt *The relay token was changed outside OAR*: Schließ das,
  wenn du es warst. Das Token, das du auf 0.9.27 vor der Rückkehr erzeugt
  hattest, funktioniert nicht mehr.

<a id="downgrade-0-9-25"></a>

### Zurück zu 0.9.25 <kbd>Neu in 0.9.26</kbd>

`oar update --to 0.9.25` reicht, auch unter npm 12: 0.9.25 führt kein
Installationsskript aus. `npm install -g @oar-sh/oar@0.9.25` geht ebenso, und
wo der Installer OAR nach `~/.oar/npm` gelegt hat, auch `curl -fsSL oar.sh/install | OAR_VERSION=0.9.25 sh`.
In einem Git-Checkout: `git checkout v0.9.25`, dann ein Neustart des Relays.

- **Kein Schritt an der Datenbank.** 0.9.26 hat keine Migration.
- **Was 0.9.25 anders macht.** Die Einstellungen kehren mit ihren Werten an
  ihre alten Plätze auf **General** zurück, und ein Browser, der zuletzt
  **Appearance** (Darstellung) offen hatte, öffnet **General**. Formeln folgen
  wieder den Regeln von 0.9.25, und Antworten von Claude, Claude API und
  DeepSeek in *plan* mit Listenzeilen bekommen wieder Plan-Boards. Boards, die
  unter 0.9.26 entstanden sind, behalten ihren ganzen Plan.

<a id="downgrade-0-9-24"></a>

### Zurück zu 0.9.24 <kbd>Neu in 0.9.25</kbd>

`oar update --to 0.9.24` reicht, auch unter npm 12: 0.9.24 führt kein
Installationsskript aus. Wo der Installer OAR nach `~/.oar/npm` gelegt hat, tut
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.24 sh` dasselbe. In einem
Git-Checkout: `git checkout v0.9.24`, dann `npm ci`.

- **Kein Schritt an der Datenbank.** 0.9.24 ignoriert die neuen Tabellen und
  Spalten. Die Trigger der Migration 0039 bleiben und merken weiter neue
  Nachrichten für den Index vor, die 0.9.25 abarbeitet, wenn du wieder
  aktualisierst. Entfernst du den Index je von Hand, lösch zuerst seine zwei
  Trigger und dann seine drei Tabellen: Eine Tabelle, die vor ihrem Trigger
  gelöscht wird, lässt jede neue Nachricht scheitern.
- **Was 0.9.24 nicht hat.** Es gibt keine Galerie und kein Tageslimit für
  Bilder: Bild-Turns laufen wieder ohne Limit, und ein gescheiterter kommt wie
  vor 0.9.25 zurück in die Warteschlange. Deine Bild-Presets und das Limit
  bleiben für ein späteres Update gespeichert.

<a id="downgrade-0-9-23"></a>

### Zurück zu 0.9.23 <kbd>Neu in 0.9.24</kbd>

0.9.23 braucht das Installationsskript von koffi, und `oar update --to 0.9.23`
von 0.9.24 gibt kein `--allow-scripts` mit. Unter npm 12 bleibt koffi dann
ohne es. Geh stattdessen mit npm zurück:

```bash
npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi
```

Wo der Installer OAR nach `~/.oar/npm` gelegt hat, führ den Installer erneut
aus, `curl -fsSL oar.sh/install | OAR_VERSION=0.9.23 sh`, der die Skripte
selbst erlaubt. Mit npm 10 oder 11 reicht `oar update --to 0.9.23`. In einem
Git-Checkout: `git checkout v0.9.23`, dann `npm ci`.

- **Kein Schritt für die Datenbank.**
- **Modellauswahlen, die du auf 0.9.24 triffst, gehen nicht mit zurück.** Für
  Claude, Claude API, Cursor, Grok und DeepSeek zeigt 0.9.23 die Modelle, die
  beim Update an waren, und OpenAI bietet wieder jedes Modell an. Copilot
  behält seine Auswahl.
- **Der SDK-Ordner.** 0.9.23 nutzt `sdks/` im Zustandsordner nicht. Lösch ihn,
  sobald kein Relay mit 0.9.24 mehr läuft.

<a id="downgrade"></a>

### Zurück zu 0.9.22 <kbd>Neu in 0.9.23</kbd>

0.9.22 braucht die Installationsskripte von `@oar-sh/oar`, better-sqlite3 und
koffi, und `oar update --to 0.9.22` von 0.9.23 nennt nur koffi. Unter npm 12
hat das alte SQLite-Modul dann kein Binding, und das Relay startet nicht. Geh
mit npm zurück, das die alte Liste behält:

```bash
npm install -g @oar-sh/oar@0.9.22 --allow-scripts=@oar-sh/oar,better-sqlite3,koffi
```

Wo der Installer OAR nach `~/.oar/npm` gelegt hat, führ stattdessen den
Installer erneut aus, `curl -fsSL oar.sh/install | OAR_VERSION=0.9.22 sh`: Er
gibt dieselbe Liste mit. Mit npm 10 oder 11 reicht `oar update --to 0.9.22`.
Die Datenbank braucht keinen Schritt.

<a id="channels"></a>

## Kanäle

Es gibt zwei Kanäle, *stable* und *beta*. Eine Beta-Version sieht aus wie
`0.9.19-beta.1` und wird unter dem stabilen Release mit derselben Nummer
einsortiert.

Ein Relay hat keine Kanal-Einstellung. Es folgt dem Kanal der Version, die es
ausführt: Eine Beta-Version folgt beta, jede andere folgt stable. Das gilt für
seine eigene Prüfung und für `oar update`.

| Du willst | Mach das |
|---|---|
| Beta von Anfang an | Installiere mit `OAR_CHANNEL=beta`; siehe [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#unix-options) |
| Eine stabile Installation auf Beta umstellen | Einmal `oar update --beta` |
| Auf Beta bleiben | Nichts |
| Zurück zu stable | `oar update --to <stable version>`, zum Beispiel `oar update --to 0.9.10`. Ein Relay auf einer stabilen Version folgt wieder stable |

Einem Beta-Relay wird angeboten, welche Version auch immer das Manifest unter
beta listet, solange sie neuer ist als die laufende. Listet der Beta-Eintrag
ein stabiles Release, wie es beide Einträge für 0.9.19 tun, wechselt ein
Beta-Relay darauf und folgt ab dann stable. Für eine ältere Version brauchst
du `--to`.

<a id="touches"></a>

## Was ein Update unberührt lässt

| | Nach einem Update |
|---|---|
| Zustandsordner, Config, Uploads, Logs | Unberührt. Siehe [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29) |
| Daten, die eine frühere Version im Paket hielt | <kbd>Neu in 0.9.14</kbd> Während das Update installiert, nach `data/rescued-package-data/<time>/` kopiert, bevor npm die alte Version entfernt, und beim nächsten Start übernommen. <kbd>Neu in 0.9.23</kbd> Wird nicht mehr kopiert: Von 0.9.13 oder älter kopiere sie vorher heraus. Siehe [Upgrade-Hinweise für 0.9.23](#upgrade-0-9-23) |
| Datenbank | Bleibt. Migrationen, die ein Release braucht, laufen beim ersten Start von selbst. <kbd>Neu in 0.9.20</kbd> Vor ihnen kopiert der erste Start einer neuen Version die Datenbank nach `backups/` und behält die letzten zwei Kopien. Siehe [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup) |
| Installierte App | Die Weboberfläche kommt vom Relay und ändert sich also mit ihm. Die installierte App wechselt beim Start auf die neue Version; du installierst nichts neu. Siehe [OAR als App installieren](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#updates) |
| Laufende Sessions | Siehe unten |
| Agent-SDKs | <kbd>Neu in 0.9.24</kbd> Die Versionen des neuen Release werden bei seinem ersten Start im Hintergrund für die Provider in Gebrauch geladen. Das Relay behält auch die Version davor und löscht ältere. Siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks) |
| Provider-CLIs | Nicht aktualisiert. Siehe unten |

<a id="sessions"></a>

### Sessions, die liefen

Der Neustart wartet, bis kein Turn mehr läuft, dann startet das Relay mit dem
neuen Code. Agent-Prozesse, die vor dem Update gestartet wurden, haben den
alten Code, bis sie neu starten. Der Agent einer Session lernt seine Tools
beim Start. Das Release 0.9.10 ist ein Beispiel: Eine Session, die schon vor
dem Update lief, bietet weder `subscribe` noch `usage` von
[`remote_relay`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) (jetzt `relay_tool`)
an, bis ihr Agent neu startet. In 0.9.11 kann ein vor dem Update gestarteter
Worker seine [Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#restart) nicht an das neu gestartete Relay melden. In 0.9.12 braucht die
[Konsole](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#console) eines Befehls einen
nach dem Update gestarteten Agent, und dasselbe gilt für die Terminals von Grok
in der Task-Leiste. In 0.9.13 braucht die [Markierung für einen Befehl, der in
`tail` geleitet wird](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#tail), einen nach
dem Update gestarteten Agent, weil der Agent die Befehlszeile meldet.
[**Kill session**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#kill) (Session beenden) auf einer untätigen Session startet sie neu, und die
nächste Nachricht startet einen neuen Agent. Siehe
[Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29).

<kbd>Neu in 0.9.21</kbd> Ab 0.9.21 erledigt das Relay das selbst: Sobald eine Session
untätig ist, ersetzt es einen Agent-Prozess, der älteren Code ausführt, durch
einen mit dem neuen Code, meist etwa 10 Minuten nach dem letzten Turn der
Session. Die Konversation und ihre Nachrichten bleiben erhalten; von Hand ist
nichts zu tun. Das gilt auch für die Prozesse, die vor dem Update auf 0.9.21
gestartet wurden. <kbd>Neu in 0.9.48</kbd> Auch eine Session, die immer beschäftigt
ist, wird ersetzt, ein paar Sekunden nach dem Ende eines ihrer Turns. Siehe
[Worker nach einem Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle).

<a id="provider-clis"></a>

### Provider-CLIs

OAR aktualisiert nur sich selbst. Die Kommandozeilen-Tools von [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#cli), [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#cli) und [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#needs)
sind eigene Programme; siehe
[Die CLI eines Providers installieren oder aktualisieren](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#cli).

<a id="caveats"></a>

## Gut zu wissen

- **Cursor bei einer globalen Installation.** <kbd>Neu in 0.9.14</kbd> Die
  Cursor-Agent-Speicher liegen in `cursor-agents` im Datenordner des Relays,
  ein Update ersetzt sie also nicht mehr. Vor 0.9.14 lagen sie standardmäßig
  im Paketordner, und eine Konversation, deren Speicher ein Update entfernt
  hatte, bekam einen neuen Agent. Siehe
  [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#outside) und
  [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29).
- **Windows.** Eine globale Installation führt das Relay aus dem
  OAR-Zustandsordner (`%APPDATA%\oar`) aus, nicht aus dem Paketordner, ein
  Update kann das Paket also ersetzen, während das Relay läuft. Die
  Autostart-Einträge starten das installierte Paket; siehe
  [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29).

<a id="checkout"></a>

## Ein git-Checkout

Ein Checkout aktualisiert sich nie selbst, und weder **Update** noch
`oar update` funktionieren darauf. Pull, installiere und starte das Relay dann
mit [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart) (Web-Relay neu starten) im `︙`-Menü einer
Konversation neu:

```bash
git pull
npm install
```

<kbd>Neu in 0.9.20</kbd> Der erste Start jedes neuen Commits sichert die Datenbank vor
den Migrationen nach `server/backups/`, wie es eine neue Version bei einer
globalen Installation tut. Siehe [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#checkout).

<a id="upgrade-notes"></a>

## Upgrade-Hinweise

Schritte, die ein Update von dir braucht, das neueste Release zuerst. Nicht
aufgeführte Releases brauchen keine.

<a id="upgrade-0-9-48"></a>

### 0.9.48 <kbd>Neu in 0.9.48</kbd>

0.9.48 braucht bei einer globalen Installation nichts von dir. Was sich
ändert:

- **Zwei Datenbank-Migrationen, 0079 und 0080;** die Schemaversion ist 80.
  Sie fügen Spalten hinzu und ändern keine Daten: den eigenen Ziel-Branch
  einer Slice (leer für jede vorhandene Slice, die den Ziel-Branch des
  Projekts behält) und **Keep awake** (aus für jede vorhandene Session). Mit
  eingeschalteten Backups schreibt das Relay zuerst eine Kopie der Datenbank,
  benannt nach 0.9.47 (`oar-0.9.47-<date and time>-pre-update.db`); sie ist
  das, was [die Rückkehr zu 0.9.47](#downgrade-0-9-47) braucht. Mit
  ausgeschalteten Backups führ zuerst
  [`oar backup`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#backup) aus.
- **Die Worker beschäftigter Sessions starten einmal neu**, zwischen zwei
  Turns nach dem Update, damit sie [den neuen Code
  ausführen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle). Timer, die mit
  CronCreate oder ScheduleWakeup von Claude Code selbst gesetzt wurden, enden
  dann; nimm Relay-Zeitpläne für alles, was einen Neustart überdauern muss.
- **Keine Standards ändern sich für das, was du hast:** **Stop idle session
  workers after** beginnt bei **Never**.
- **Gekoppelte Relays:** Ein Slice-Ziel braucht das Heimat-Relay des Projekts
  auf 0.9.48; ein älteres lehnt es ab.

<a id="upgrade-0-9-47"></a>

### 0.9.47 <kbd>Neu in 0.9.47</kbd>

0.9.47 braucht bei einer globalen Installation nichts von dir, es sei denn,
Skripte oder Agents von dir schicken Sessions mit einem Agent-Token Prompts.
Was sich ändert:

- **Zwei Datenbank-Migrationen, 0077 und 0078;** die Schemaversion ist 78.
  Sie fügen Spalten hinzu und ändern keine Daten: eine Beschreibung je Secret,
  den Modus einer Bot-Verknüpfung (*all* für jede vorhandene Verknüpfung) und
  den Kanal, aus dem eine Nachricht kam. Mit eingeschalteten Backups schreibt
  das Relay zuerst eine Kopie der Datenbank, benannt nach 0.9.46
  (`oar-0.9.46-<date and time>-pre-update.db`); sie ist das, was
  [die Rückkehr zu 0.9.46](#downgrade-0-9-46) braucht. Mit ausgeschalteten
  Backups führ zuerst [`oar backup`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#backup) aus.
- **Ein direkter Prompt mit einem Agent-Token wird abgelehnt** mit 403
  `AUTH_RELAY_TOOL_REQUIRED`. Nutze `relay_tool` `send`, oder schalte für
  deine eigenen Skripte mit `oar agent-token` **Direct prompts from host
  scripts** (Direkte Prompts aus Host-Skripten) ein. Siehe
  [Prompts von Agents und Skripten](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#prompts).
- **`notify` erscheint in einer Session erst, nachdem ihr Worker neu
  gestartet ist, sobald ein Bot verknüpft ist.** Eine Session, deren Worker
  startete, bevor ein Bot mit einem Chat verknüpft wurde, bietet es bis zu
  ihrem nächsten Start nicht an.
- **Keine Standards ändern sich für das, was du hast:** **Direct prompts from
  host scripts** beginnt aus, jede Bot-Verknüpfung schickt weiter jede
  Antwort, und keine Pipeline überspringt einen gescheiterten Schritt, außer
  sie sagt `failure: { skip: true }`.

<a id="upgrade-0-9-46"></a>

### 0.9.46 <kbd>Neu in 0.9.46</kbd>

0.9.46 braucht bei einer globalen Installation nichts von dir, aber von jetzt
an lehnt ein älteres OAR eine Datenbank ab, die ein neueres geschrieben hat,
und ein älteres `oar` in deinem `PATH` verweigert, das Relay laufen zu lassen.
Was sich ändert:

- **Beim ersten Start laufen vier Datenbank-Migrationen, 0073–0076.** 0073
  fügt die Tabelle für den Schalter **Agents may run and control** (Agents
  dürfen ausführen und steuern) der Pipelines hinzu (eine Pipeline ohne Zeile
  hat ihn aus); 0074 fügt der Queue zwei Spalten dafür hinzu, wann ein Turn
  und sein erstes Tool gestartet sind, den Relay-Ereignissen einen Zähler und
  einen Index; 0075 die Tool-Auswahl einer Session (leer für jede Session von
  vorher: Alle ihre Tools bleiben an); 0076 die Tabellen für die eigenen
  Skripte einer Pipeline und ihre Revisionen (`pipeline_scripts`,
  `pipeline_script_revisions`) und die Spalte `pipeline_runs.scripts_json`
  (leer für jeden Lauf von vorher). Sie fügen Tabellen, Spalten und einen
  Index hinzu und ändern keine Daten.
- **Die Datenbank vermerkt ihre Schemaversion** (76 für 0.9.46), und
  `/api/status` zeigt sie als `schemaVersion`. Ein OAR, das älter ist als
  dieses Schema, verweigert den Start auf der Datenbank: Es ändert nichts
  darin und stoppt mit Exit-Code 78 und `DB_SCHEMA_NEWER`. 0.9.45 und älter
  lesen sie nicht, darum funktioniert [die Rückkehr zu 0.9.45](#downgrade-0-9-45)
  weiterhin; zurück zu 0.9.46 von einer späteren Version, die Migrationen
  hinzufügt, heißt, ein Backup wiederherzustellen, das vor dem ersten Lauf
  jener Version gemacht wurde. Siehe
  [Installieren und starten](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#starting).
- **Mach vor dem Update ein Backup.** Mit eingeschalteten Backups kopiert das
  Relay die Datenbank, bevor eine neue Version zum ersten Mal läuft, benannt
  nach der Version, die vorher lief
  (`oar-0.9.45-<date and time>-pre-update.db`). Mit ausgeschalteten Backups,
  oder für eine eigene Kopie, führ zuerst
  [`oar backup`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#backup) aus.
- **Ein `oar` prüft seine Version gegen das Relay,** vor jedem Befehl (nur
  0.9.46 und neuer tun das). Eines, das älter ist als das Schema des Relays
  oder der Datenbank, verweigert die Befehle, die das Relay laufen lassen
  oder seine Daten schreiben, mit Exit-Code 78 und `CLI_VERSION_MISMATCH`.
  Direkt nach `npm install -g` verweigert das neue `oar` neben dem alten
  Relay, das noch läuft, nur `start`; `oar update` und `oar restart` bringen
  das Relay wie bisher auf die neue Version. Siehe
  [Versionsprüfung](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#version-check) und
  [Ein anderes oar auf diesem Rechner](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#another-oar).
- **Die temporären Dateien der Datenbank ziehen nach `tmp/` im
  Datenordner,** auf die eigene Platte der Datenbank, die jetzt den Platz
  braucht; ein volles TEMP-Laufwerk des Systems lässt Schreibvorgänge in die
  Datenbank nicht mehr scheitern. Siehe
  [Relay pausiert](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold).
- **Das Relay lädt Claude Agent SDK 0.3.354** bei seinem ersten Start
  herunter, wie bei jedem SDK-Sprung.
- **Gekoppelte Relays:** Ein Agent liest oder schreibt die
  [eigenen Skripte einer Pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#scripts) auf einem
  gekoppelten Relay nur, wenn jenes Relay 0.9.46 oder neuer fährt; ein
  älteres wird mit 409 `REMOTE_RELAY_UNSUPPORTED` abgelehnt, bevor etwas
  gesendet wird.
- **Standardmäßig ändert sich nichts von dem, was du hast:** Jede Session
  behält jedes Tool, die Tool-Standards sind alle an, die Liste der sicheren
  Ordner ist leer, **Agents may run and control** ist bei jeder Pipeline aus,
  und das neue Tageslimit für Audio beträgt USD 2.
- **Keine neuen Pakete.** Die `package.json` und `package-lock.json` im
  Stammordner ändern nur ihre Version. Der Button **Update** von 0.9.45 und
  `oar update` installieren 0.9.46 wie gewohnt.
- **Kommst du von 0.9.44 oder älter,** gelten auch die
  [Hinweise zu 0.9.45](#upgrade-0-9-45).
- **Zurück zu 0.9.45** ist möglich. Siehe
  [Zurück zu 0.9.45](#downgrade-0-9-45).

<a id="upgrade-0-9-45"></a>

### 0.9.45 <kbd>Neu in 0.9.45</kbd>

0.9.45 braucht bei einer globalen Installation nichts von dir, aber eine
Kopplung unter *full* lehnt mehr ab, und einen Claude-, Claude-API- oder
DeepSeek-Chat mit `auto` zu starten wird abgelehnt. Was sich ändert:

- **Beim ersten Start laufen neun Datenbank-Migrationen, 0061–0064,
  0066–0068, 0070 und 0072.** 0061 fügt die Pipelines, ihre Revisionen und
  Freigaben hinzu; 0062 ihre Läufe und Schritte; 0063 die Sessions, die
  Pipeline-Schritte wiederverwenden, einen Pipeline-Verweis an einer Session
  und die GPU-Warteschlange; 0064 den Secret-Speicher; 0066 die Webhooks der
  Pipelines und eine Zielart an Relay-Zeitplänen; 0067 die Dateien, die
  Schritte weitergeben, und ihre Kopien zwischen Relays, sowie
  Pipeline-Spalten an Bildbuchungen; 0068 die Gruppen, die dieses Relay an
  Projekte gekoppelter Relays gehängt hat; 0070 die Tool-Regel einer Session
  (nur für Sessions gesetzt, die eine Pipeline anlegt); 0072 zwei Tabellen
  für die Schalter: den Wert, auf den jeder Schalter gesetzt wurde, und das
  Protokoll seiner Umschaltungen (ein Schalter ohne Wert dort ist aus). Sie
  fügen Tabellen und Spalten hinzu und ändern keine Daten.
- **Anfangs ist kein Pipeline-Ordner gesetzt,** also laufen Skriptschritte
  im Workspace-Stammordner (ein Relay ohne beides führt keine Skripte aus).
  Setze **⚙️ Settings → Security → Pipeline folder**, um die Arbeit von
  Pipelines in einem eigenen Ordner zu halten. Siehe
  [Der Pipeline-Ordner](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#folder).
- **Gekoppelte Relays mit verschiedenen Versionen.** Skriptschritte, Aufrufe
  und `offline: skip` auf einem gekoppelten Relay brauchen jenes Relay auf
  0.9.45, *Full* in beide Richtungen und dort eingeschaltetes **run pipeline
  scripts** für dieses Relay; ein älteres lässt den Schritt fehlschlagen. Die
  Projektseite eines gekoppelten Relays und das Anhängen einer Gruppe an sein
  Projekt brauchen es ebenfalls auf 0.9.45 (`PROJECT_HOME_OUTDATED`). Ein
  älteres Relay hat keine Pipelines: Pipeline-Aufrufe von `relay_tool` an es
  werden mit 409 `REMOTE_RELAY_UNSUPPORTED` abgelehnt. Siehe
  [Schritte auf einem gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#paired).
- **Kopplungen unter *full* lehnen mehr ab.** Die Agents eines gekoppelten
  Relays können ein Projekt hier nicht mehr über die Berechtigung dieses
  Relays für diese Kopplung hinaus ändern. Hebe die Kopplung in
  **⚙️ Settings → Relays** an, wo sie das brauchen.
- **Einen Claude-, Claude-API- oder DeepSeek-Chat mit `auto` zu starten wird
  abgelehnt,** mit `MODEL_REQUIRED`: `auto` nennt dort kein Modell, darum
  müssen Skripte und Agents eines nennen. Ein Start ohne Modell wurde schon
  vorher abgelehnt; `create_session` von `relay_tool` ohne Modell nimmt
  weiterhin das Modell der aufrufenden Session, wenn jener Provider es
  anbietet.
- **Keine neuen Pakete.** Das Wurzel-`package.json` und `package-lock.json`
  ändern nur ihre Version. Der **Update**-Button von 0.9.44 und `oar update`
  installieren 0.9.45 wie bisher.
- **Kommst du von 0.9.43 oder älter,** gelten auch die
  [Hinweise zu 0.9.44](#upgrade-0-9-44).
- **Zurück zu 0.9.44** ist möglich; brich vorher die Läufe ab, die enden
  sollen, und die Werte der Schalter bleiben in der Datenbank. Siehe
  [Zurück zu 0.9.44](#downgrade-0-9-44).

<a id="upgrade-0-9-44"></a>

### 0.9.44 <kbd>Neu in 0.9.44</kbd>

0.9.44 braucht bei einer globalen Installation nichts von dir, aber Skripte
und Agents, die auf die Projekte eines gekoppelten Relays schreiben, sehen
neue Antworten. Was sich ändert:

- **Zwei Datenbank-Migrationen, 0059 und 0060, laufen beim ersten Start.**
  0059 fügt `project_claim_releases` hinzu (die Beanspruchungen, die die
  Sessions dieses Relays auf Projekten gekoppelter Relays halten, und ihre
  Freigabe). 0060 fügt `relay_held_answers` hinzu (Antworten, die du auf die
  Karten eines gekoppelten Relays gegeben hast, während es weg war) und
  `relay_answer_receipts` (die Antworten, die gekoppelte Relays hier
  zugestellt haben). Keine der beiden ändert Daten.
- **Gekoppelte Relays auf verschiedenen Versionen.** Ein Schreibzugriff mit
  einer `version` an ein Relay, das 0.9.43 oder älter ausführt, wird mit
  `PROJECT_HOME_OUTDATED` abgelehnt; lass die Version weg oder aktualisiere
  jenes Relay. Eine Freigabe für ein solches Relay wartet, bis es 0.9.44
  ausführt. Karten archivierter Sessions erscheinen nur von gekoppelten Relays
  mit 0.9.44. Siehe
  [Projekte auf einem gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#paired).
- **Beide Relays eines Paars brauchen 0.9.44, bevor Karten über sie hinweg
  beantwortet werden.** Bis dahin wird jede Karte auf ihrem eigenen Relay
  beantwortet, wie bisher.
- **Die Karten eines gekoppelten Relays hier zu beantworten, folgt seiner
  Stufe für dieses Relay.** Um seine Asks, Rückfragen, Plan-Karten und Umzüge
  aus dieser Inbox zu beantworten, braucht der Eintrag jenes Relays für dieses
  Relay **prompt** oder **full**; für Freigaben und
  Claude-Cloud-Berechtigungen **full**, gesetzt von seinem Besitzer. Mit
  **read** oder wo dieses Relay jenes einseitig hinzugefügt hat, werden sie
  weiter dort beantwortet. Siehe
  [Karten eines gekoppelten Relays](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#paired-answers).
- **Telegram-Prompts, die vor dieser Änderung gespeichert wurden, behalten die
  alte Markierung,** die eines Agent-Prompts, der nicht geprüft werden konnte.
  Nur Nachrichten, die nach dem Upgrade gesendet werden, erscheinen als deine
  eigenen Worte.
- **Skripte und Agents, die auf das Projekt eines gekoppelten Relays
  schrieben, während es weg war,** bekamen vorher bei manchen Schreibzugriffen `"status": "queued"`; jetzt
  bekommen sie `PROJECT_HOME_OFFLINE` und sollten es erneut versuchen, sobald
  jenes Relay antwortet. Änderungen, die 0.9.43 vor dem Upgrade in die
  Warteschlange gestellt hat, werden jede einmal zugestellt, in Reihenfolge,
  außer sie haben 14 Tage gewartet und sind verfallen.
- **Karten, die ein früheres Archivieren abgebrochen hat, bleiben
  abgebrochen.** Erst Archivierungen ab 0.9.44 behalten die Karten einer
  Session.
- **Keine neuen Pakete.** Das Wurzel-`package.json` und `package-lock.json`
  ändern nur ihre Version, und die gepinnten Agent-SDKs sind unverändert. Der
  **Update**-Button von 0.9.43 und `oar update` installieren 0.9.44 wie
  bisher.
- **Kommst du von 0.9.42 oder älter,** gelten auch die
  [Hinweise zu 0.9.43](#upgrade-0-9-43): Migration 0056, Copilot-Chats ohne
  Modell, ein Modell in Skripten nennen, und die Windows-Starter, die beim
  ersten Start neu geschrieben werden.
- **Zurück zu 0.9.43** ist möglich; nutze sein erzwungenes **Cancel move**
  nicht für einen Umzug, den das andere Relay vielleicht angenommen hat. Siehe
  [Zurück zu 0.9.43](#downgrade-0-9-43).

<a id="upgrade-0-9-43"></a>

### 0.9.43 <kbd>Neu in 0.9.43</kbd>

0.9.43 braucht bei einer globalen Installation nichts von dir, aber Skripte,
die Chats starten, müssen ein Modell nennen. Was sich ändert:

- **Eine Datenbank-Migration, 0056, läuft beim ersten Start.** Sie ändert
  keine Tabelle: Sie gibt nur alten aktiven Chats ein Modell. Ein aktiver Chat
  ohne eigenes Modell bekommt den Standard, den der Tab seines Providers in
  Kraft hatte: den zuletzt gespeicherten, sonst den, auf den er ohne
  gespeicherten zurückfiel. Archivierte Chats bleiben, wie sie sind. Das
  Relay-Log zählt die Chats nach Provider.
- **Copilot-Chats werden nicht gestempelt.** Copilot hatte kein eigenes
  Standardmodell, daher lässt Migration 0056 seine aktiven Chats ohne Modell,
  wie sie sind. Aus der Web-Oberfläche nimmt ein solcher Chat beim nächsten
  Senden das Modell, das der Eingabebereich zeigt. Ein Zeitplan, ein
  Relay-Ereignis oder das Senden eines Agents ohne Modell nimmt das Modell,
  das die Nachrichten des Chats zuletzt nannten; gibt es keins, läuft nichts,
  und es wird darum gebeten, in ⚙ ein Modell zu wählen. Damit ein solcher Chat
  für Zeitpläne, Ereignisse und Agents weiter funktioniert, öffne ihn und wähl
  in ⚙ sein Modell.
- **Nenn in Skripten ein Modell.** Aufrufer der API und Agents, die Chats ohne
  Modell starten, bekommen `MODEL_REQUIRED` mit der Liste zur Auswahl. Siehe
  [Wenn ein Agent eine Session startet](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#agents).
- **Keine neuen Pakete.** Das Wurzel-`package.json` und `package-lock.json`
  sind unverändert. Das Claude Agent SDK bleibt bei 0.3.319; sein gepinnter
  Lock hebt zehn seiner Abhängigkeiten auf neuere Patch- oder Minor-Releases.
  Der **Update**-Button von 0.9.42 und `oar update` installieren 0.9.43 wie
  bisher.
- **Windows-Autostart:** Beim ersten Start schreibt 0.9.43 die Starter neu,
  die OAR früher geschrieben hat (ein von Hand bearbeiteter bleibt, wie er
  ist); die [Neustart-Schleife](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-restart)
  läuft ab der nächsten Anmeldung oder dem nächsten Systemstart.
- **Entwickler, nach dem Pull:** Der Lock des Claude SDK hat sich geändert;
  führt `npm run test:sdks` erneut aus, wenn `npm test` danach fragt.
- **Zurück zu 0.9.42** ist möglich; unter Windows mit eingeschaltetem
  Autostart schalte Autostart vorher aus. Siehe
  [Zurück zu 0.9.42](#downgrade-0-9-42).

<a id="upgrade-0-9-42"></a>

### 0.9.42 <kbd>Neu in 0.9.42</kbd>

0.9.42 braucht bei einer globalen Installation nichts von dir. Was sich
ändert:

- **Zwei Datenbank-Migrationen laufen beim ersten Start**: 0054 legt die
  Tabellen der [Telegram-Bots](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) und ihrer Session-Verknüpfungen an, 0055
  die Tabelle der Nachrichten, die die Bots geschickt haben. Beide fügen nur
  Tabellen hinzu. Das Token eines Bots steht nicht in der Datenbank, sondern
  in `relay-secrets.json` des Relays, unter dem Bot.
- **Keine neuen Pakete.** Die Laufzeit-Abhängigkeiten sind unverändert; sechs
  Entwicklungspakete, darunter die Agent-SDKs, haben das Wurzel-`package.json`
  verlassen. Der **Update**-Button von 0.9.41 und `oar update` installieren
  0.9.42 wie bisher.
- **Ein Git-Checkout installiert die Agent-SDKs nicht mehr mit
  `npm install`.** Sein Relay lädt sie in denselben Ordner wie eine globale
  Installation. Siehe [Agent-SDKs in einem Git-Checkout](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks-checkout).
- **Entwickler, nach dem Pull:** Führt `npm ci` aus, das die SDK-Kopien aus
  `node_modules` entfernt, dann einmal pro Checkout `npm run test:sdks`;
  `npm test` nennt diesen Befehl, wenn der Ordner fehlt oder sich die Pins
  geändert haben. Ein Relay, das aus einem Checkout läuft: Führt vor seinem
  Neustart `node bin/oar.js sdk install claude` und `cursor` aus, auf Windows
  auch `koffi`, damit kein Chat auf einen Download wartet.
- **Zurück zu 0.9.41** ist möglich, kann aber die Tokens der Bots verlieren.
  Siehe [Zurück zu 0.9.41](#downgrade-0-9-41).

<a id="upgrade-0-9-41"></a>

### 0.9.41 <kbd>Neu in 0.9.41</kbd>

0.9.41 braucht nichts von dir. Was sich ändert:

- **Kein Datenbank-Update läuft**: 0.9.41 bringt keine Migration. Ein
  gespeicherter xAI-API-Key ist eine Zeile mehr in der bestehenden
  Einstellungstabelle des Relays. Es gibt keine neuen Pakete, und die
  Laufzeit-Abhängigkeiten sind unverändert, also wird nichts neu installiert.
- **Das Update auf 0.9.41 führt der Updater von 0.9.40 aus**, der
  **Update**-Button und `oar update` gleichermaßen: `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.41` mit dem npm, das das Relay findet,
  dann ein Relay-Neustart, wie bisher.
- **Andere Worker als die von Grok bekommen `XAI_API_KEY` nicht mehr** aus der
  Umgebung des Relays. Ein Grok-Chat meldet sich an wie bisher: mit
  `XAI_API_KEY`, wenn er gesetzt ist, sonst mit dem `grok login` des Hosts.
  Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#credential).
- **Ein Abonnement, das `browser_tab_shared` oder `browser_tab_unshared`
  nennt**, bleibt, wie es ist, bringt Tab-Ereignisse aber nur, solange
  **Agents may use linked browsers** an ist. Siehe
  [Tab-Ereignisse](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#events).
- **Ein gekoppeltes Relay, das noch 0.9.40 ausführt**, behält seine eigenen
  Regeln: Es schickt seine Tab-Ereignisse an die Relays, denen es
  Browser-Zugriff gegeben hat, egal was seine Einstellung sagt, und eine
  Antwort auf die Karte eines seiner Plan-Stubs schließt die Karte auch dann,
  wenn das Projekt des Stubs archiviert ist oder umzieht.
- **Zurück zu 0.9.40** geht ohne Risiko; es gibt keine Migration rückgängig
  zu machen. Siehe [Zurück zu 0.9.40](#downgrade-0-9-40).

<a id="upgrade-0-9-40"></a>

### 0.9.40 <kbd>Neu in 0.9.40</kbd>

0.9.40 braucht nichts von dir. Was sich ändert:

- **Zwei Datenbank-Updates laufen beim ersten Start**, die Migrationen 0052
  und 0053. Sie fügen nur hinzu: zwei Spalten der Slices eines Projekts (die
  Merged-Markierung und der Plan-Stub), eine Spalte der Projekte (die
  Stub-Untergrenze, 0 für jedes Projekt) und eine Tabelle mit der letzten
  Stub-Nummer des Relays. Nichts, was schon da ist, wird geändert. Es gibt
  keine neuen Pakete, und die Laufzeit-Abhängigkeiten sind unverändert, also
  wird nichts neu installiert.
- **Das Update auf 0.9.40 führt der Updater von 0.9.39 aus**, der
  **Update**-Button und `oar update` gleichermaßen: `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.40` mit dem npm, das das Relay findet,
  dann ein Relay-Neustart, wie bisher.
- **Ein gekoppeltes Relay, das noch 0.9.39 ausführt** und ein Projekt hält,
  nimmt keine Umbenennung eines Meilensteins, kein `append_note` und keine
  Merged-Markierung an: Der Aufruf antwortet, dass das Heimat-Relay älter ist
  und es nicht angewendet wurde, und die übrigen Änderungen desselben Aufrufs
  werden dort gemacht. Ein kompaktes `read_project` seines Projekts kommt
  trotzdem kompakt zurück: Jenes Relay antwortet vollständig, und dieses Relay
  macht die kompakte Antwort. Eine Session darauf wird nicht mit
  `project_relay: "this"` mit einem Projekt dieses Relays verknüpft: Sie
  findet kein solches Projekt und lehnt ab; verknüpfe sie von der Seite jenes
  Relays aus. Siehe
  [Projekte auf einem gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#paired).
- **Zurück zu 0.9.39** geht ohne Risiko; 0.9.39 übergeht, was die
  Datenbank-Updates hinzugefügt haben. Siehe
  [Zurück zu 0.9.39](#downgrade-0-9-39).

<a id="upgrade-0-9-39"></a>

### 0.9.39 <kbd>Neu in 0.9.39</kbd>

Die Release Notes von 0.9.39 nennen keine Schritte für das Update und keine für
den Weg zurück. Was sich ändert:

- **Die Browser-Verknüpfung ist aus, bis du sie einschaltest.** **Agents may
  use linked browsers** (Agents dürfen verknüpfte Browser nutzen) ist
  standardmäßig aus, ebenso **may use my linked browsers** (darf meine
  verknüpften Browser nutzen) auf der Zeile jedes gekoppelten Relays. Siehe
  [Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29).
- **Ein kleinerer Download.** Das npm-Paket enthält die Schriften `.woff` und
  `.ttf` von KaTeX nicht mehr; Mathematik wird mit seinen `.woff2`-Schriften
  gesetzt, die jeder Browser, in dem die Weboberfläche läuft, ohnehin nutzt.

<a id="upgrade-0-9-38"></a>

### 0.9.38 <kbd>Neu in 0.9.38</kbd>

0.9.38 braucht nichts von dir. Was sich ändert:

- **Kein Datenbank-Update und keine neuen Pakete.** 0.9.38 startet auf der
  Datenbank von 0.9.37, wie sie ist, und seine Laufzeit-Abhängigkeiten haben
  dieselben Versionen wie die von 0.9.37. Die neuen Warnungen werden beim
  Lesen eines Projekts ermittelt, nicht gespeichert; ein Repository-Vorschlag
  steht in den Änderungen des Projekts.
- **Das Update auf 0.9.38 führt der Updater von 0.9.37 aus**, der
  **Update**-Button und `oar update` gleichermaßen: `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.38` mit dem npm, das das Relay findet,
  dann ein Relay-Neustart, wie bisher.
- **Eine Repository-Zeile, die unter 0.9.37 gespeichert wurde, bleibt, wie
  sie ist**, auch eine mit einem unsichtbaren oder bidirektionalen
  Steuerzeichen oder mit einem Nicht-ASCII-Leerzeichen im Branch, und
  Commit-Prüfungen verwenden sie weiter. Eine solche Zeile erneut zu
  speichern oder vorzuschlagen, wird abgelehnt.
- **Ein gekoppeltes Relay, das noch 0.9.37 ausführt** und ein Projekt hält,
  nimmt keinen Repository-Vorschlag an: Das `update_project` eines Agents mit
  `repo` und `branch` wird mit „the home relay is older: the repository
  proposal was not applied“ beantwortet, und die übrigen Änderungen desselben
  Aufrufs werden dort gemacht (die Antwort listet sie). Siehe
  [Das Repository vorschlagen](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#repo-proposal).
- **Eine Session auf einem gekoppelten Relay, das noch 0.9.37 ausführt,**
  erfährt nicht, wenn du eine Slice wieder öffnest, an der sie gearbeitet hat:
  Jenes Relay nimmt die Nachricht nicht an. Die Seite zählt sie trotzdem als
  „on a paired relay being told“; dass sie übersprungen wurde, weil jenes
  Relay älter ist, steht nur im Log dieses Relays.
- **Ein Relay auf 0.9.37, das ein Projekt hier** mit `project_changed`
  beobachtet, liest die neuen Warnungen unter ihren Namen, zum Beispiel
  `warning verified_before_dependency on slice "<key>" (<id>)`.
- **Zurück zu 0.9.37** geht ohne Risiko; es gibt keine Datenbankänderung,
  die rückgängig zu machen wäre. Siehe [Zurück zu 0.9.37](#downgrade-0-9-37).

<a id="upgrade-0-9-37"></a>

### 0.9.37 <kbd>Neu in 0.9.37</kbd>

0.9.37 braucht nichts von dir. Was sich ändert:

- **Kein Datenbank-Update und keine neuen Pakete.** 0.9.37 startet auf der
  Datenbank von 0.9.36, wie sie ist, und seine Laufzeit-Abhängigkeiten haben
  dieselben Versionen wie die von 0.9.36.
- **Das Update auf 0.9.37 führt der Updater von 0.9.36 aus**, der
  **Update**-Button und `oar update` gleichermaßen: `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.37` mit dem npm, das das Relay findet,
  dann ein Relay-Neustart, wie bisher.
- **Ein gekoppeltes Relay, das noch 0.9.36 ausführt** und ein Projekt hält,
  lässt ein Verschieben weg: Das `slices.move` eines Agents dort wird mit „the
  home relay is older: slices.move was not applied“ beantwortet, und die
  übrigen Änderungen desselben Aufrufs werden dort gemacht (die Antwort listet
  sie). Ein Aufruf, der nur verschiebt, ändert dort nichts. Verschiebungen in
  den eigenen Projekten dieses Relays sind nicht betroffen. Siehe
  [Eine Slice verschieben](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#move-slice).
- **Ein Relay auf 0.9.36, das ein Projekt hier** mit `project_changed`
  beobachtet, liest ein Verschieben in einen anderen Meilenstein als
  `warning on slice "<key>" (<id>)`.
- **Eine Session, die ein Relay auf 0.9.36 angelegt hat,** kann weiterhin
  keine Slices prüfen, wenn die Linie ihrer Urheber fehlt: Die Ablehnung sagt,
  dass jenes Relay ein älteres OAR ausführt, das die Linie einer Session nicht
  liefert, und sie kann es, sobald jenes Relay aktualisiert ist.
- **Zurück zu 0.9.36** geht ohne Risiko; es gibt keine Datenbankänderung,
  die rückgängig zu machen wäre. Siehe [Zurück zu 0.9.36](#downgrade-0-9-36).

<a id="upgrade-0-9-36"></a>

### 0.9.36 <kbd>Neu in 0.9.36</kbd>

0.9.36 braucht nichts von dir. Was sich ändert:

- **Zwei Datenbank-Updates laufen beim ersten Start**, die Migrationen 0049
  und 0050. Sie fügen nur hinzu: eine Tabelle für die Umzüge, die auf dein
  **Accept** (Annehmen) warten, zwei Spalten der Umzüge, den Grund, der mit
  einem **Refuse** (Ablehnen) kommt, und wie lange ein **Accept** einen Umzug
  offen hält, und zwei Tabellen für den Verbrauch der Projekte. Nichts, was
  schon da ist, wird geändert. Es gibt keine neuen Pakete, und die
  Laufzeit-Abhängigkeiten bleiben gleich, also wird nichts neu installiert.
- **Das Update auf 0.9.36 führt der Updater von 0.9.35 aus**, der
  **Update**-Button und `oar update` gleichermaßen: `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.36` mit dem npm, das das Relay findet,
  dann ein Relay-Neustart, wie bisher.
- **Der Verbrauch der Projekte zählt ab dieser Version.** Turns vor dem Update
  werden nicht gezählt.
- **Ein gekoppeltes Relay, das noch 0.9.35 ausführt,** nimmt ein Projekt, das
  zu ihm umzieht, sofort, ohne **Accept**, wie bisher; die Liste der Relays,
  auf die es umziehen kann, sagt das. Es lässt ein Parken weg und lehnt ein
  Projekt mit einem geparkten Meilenstein ab, das zu ihm umzieht. Siehe
  [Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#accept).
- **Zurück zu 0.9.35** geht ohne Risiko; schließ vorher Importe ab oder
  verwirf sie, nimm geparkte Meilensteine wieder auf und beantworte Umzüge,
  die auf dein **Accept** warten. Siehe [Zurück zu 0.9.35](#downgrade-0-9-35).

<a id="upgrade-0-9-35"></a>

### 0.9.35 <kbd>Neu in 0.9.35</kbd>

0.9.35 braucht nichts von dir. Was sich ändert:

- **Fünf Datenbank-Updates laufen beim ersten Start**, die Migrationen 0044
  bis 0048. Sie fügen nur hinzu: die Projekttabellen, die unter einer Slice
  abgelegten Karten, die Warteschlange der Änderungen für gekoppelte Relays
  und die Umzüge. Sie fügen den Konversationen eine Spalte hinzu, das Projekt,
  an dem eine Session arbeitet, und den Ereignis-Abonnements eine, das
  Projekt, das ein Abonnement beobachtet. Nichts, was schon da ist, wird
  geändert. Die Laufzeit-Abhängigkeiten bleiben gleich.
- **Das Update auf 0.9.35 führt der Updater von 0.9.34 aus**, der
  **Update**-Button und `oar update` gleichermaßen: `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.35` mit dem npm, das das Relay findet,
  dann ein Relay-Neustart, wie bisher.
- **Ein gekoppeltes Relay, das noch 0.9.34 ausführt, hat keine Projekte.**
  Seine Zeile unter **Projects** (Projekte) lautet *unavailable (OAR too
  old)*, **Settings → Home relay** (Einstellungen → Heimat-Relay) auf der
  Seite eines Projekts sagt, dass es das Projekt nicht nehmen kann, sodass ein
  Umzug dorthin abgelehnt wird und das Projekt bleibt, wo es ist, und die
  Projektaktionen eines Agents dort werden abgelehnt, mit dem Hinweis, dass
  jenes Relay ein älteres OAR ausführt. Sessions, Gruppen und alles andere
  zwischen den beiden Relays funktionieren wie bisher. Siehe
  [Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29).
- **Zurück zu 0.9.34** geht ohne Risiko; Projekte bleiben in der Datenbank,
  nur nicht zu sehen. Siehe [Zurück zu 0.9.34](#downgrade-0-9-34).

<a id="upgrade-0-9-34"></a>

### 0.9.34 <kbd>Neu in 0.9.34</kbd>

0.9.34 braucht nichts von dir. Was sich ändert:

- **Keine Migration** und keine neue Tabelle. 0.9.34 läuft auf einer
  Datenbank von 0.9.33, so wie sie ist. Das neue Recht steckt in dem, was schon
  da ist: seine Stufe in der App-Einstellung
  `remote_relay_agent_right_levels`, jedes **Allow for this session** als Zeile
  der Relay-Freischaltungen der Konversation (`right:groups`). Die
  Laufzeit-Abhängigkeiten sind unverändert.
- **Agents können Session-Gruppen anlegen, wenn du es erlaubst.**
  Standardmäßig steht **Create session groups** auf **Ask** (Fragen), also
  fragt dich ein Agent, der eine noch nicht vorhandene Gruppe nennt, auf einer
  Karte. Siehe
  [Session-Gruppen für Agents](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups).
- **Das Update auf 0.9.34 führt der Updater von 0.9.33 aus**, der Button
  **Update** und `oar update` gleichermaßen:
  `npm install -g --ignore-scripts @oar-sh/oar@0.9.34` mit dem npm, das das
  Relay findet, dann ein Neustart des Relays, wie bisher. Mit npm 11 installiert
  das bereits den Baum aus der Shrinkwrap des Releases. npm 12 ignoriert die
  Shrinkwrap: Die eigenen Abhängigkeiten von OAR werden in ihren exakten
  Versionen installiert, und deren Abhängigkeiten in den neuesten Versionen,
  die ihre Bereiche erlauben, wie mit 0.9.33.
- **Ein gekoppeltes Relay, das noch 0.9.33 ausführt, legt keine Gruppen für
  Agents an.** Eine Session, die ein Agent dort startet, landet in keiner
  Gruppe, und der Agent erfährt das; eine Session dort in eine Gruppe zu
  verschieben, die dieses Relay nicht hat, wird abgelehnt, und nichts ändert
  sich. Einer vorhandenen Gruppe beizutreten funktioniert wie bisher.
- **Zurück zu 0.9.33** ist sicher; es behält die gespeicherten Rechte und
  ignoriert sie. Siehe [Zurück zu 0.9.33](#downgrade-0-9-33).

<a id="upgrade-0-9-33"></a>

### 0.9.33 <kbd>Neu in 0.9.33</kbd>

0.9.33 braucht Copilot CLI 1.0.113 oder neuer, wenn du Copilot, OpenAI oder
OpenAI Image nutzt. Was sich ändert:

- **Keine Migration** und keine neue Einstellung. Die Datenbank bleibt, wie sie
  ist.
- **Copilot CLI 1.0.113 oder neuer.** Aktualisiere sie mit **Update** in
  [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install),
  oder mit `copilot update` auf dem Relay-Host. Das Relay findet die neue CLI ohne
  Neustart. Mit einer älteren schlägt ein Turn fehl, mit *The installed Copilot
  SDK … is older than 1.0.113, which this OAR needs*. Siehe
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#needs).
- **Ein Proxy darf kein JavaScript umschreiben.** Die Seite prüft marked, KaTeX
  und highlight.js gegen ihre Integritäts-Hashes; ein Reverse Proxy oder
  Tunnel, der JavaScript-Antworten umschreibt oder etwas in sie einfügt, bricht
  das Markdown-Rendering. Siehe [Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29).
- **Die Seite lädt nichts von anderen Websites.** Die Bibliotheken kommen vom
  Relay, und Bilder, die ein Agent von einer anderen Website verlinkt, sind
  Links. Siehe
  [Nur der eigene Origin der Seite](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29#page-policy).
- **Das Update auf 0.9.33 wird noch von 0.9.32 ausgeführt.** Der Button **Update** und
  `oar update` von 0.9.32 installieren mit `npm install -g` ohne
  `--ignore-scripts`; kein Paket, das OAR installiert, hat ein
  Installationsskript, also läuft in beiden Fällen keines. Auf Termux,
  32-Bit-ARM und FreeBSD baut 0.9.32 das Binding danach wie bisher, ohne
  vorherige Prüfung und ohne Weg zurück: Scheitert der Build, läuft das Relay
  weiter bis zu seinem nächsten Start, der anhält und `oar build-native`
  verlangt. Das `oar build-native` von 0.9.33 lädt kein node-gyp herunter; wo
  npm keines hat, führ zuerst `npm install -g --ignore-scripts node-gyp` aus.
  Die Prüfung der Build-Tools und der Weg zurück gelten ab dem ersten Update,
  das 0.9.33 selbst ausführt.
- **Termux, 32-Bit-ARM, FreeBSD:** Ein Update, das 0.9.33 ausführt, wird
  abgelehnt, bis node-gyp, Python 3, make und ein C++-Compiler da sind. Ein
  Host, der sich auf den `npx`-Download von node-gyp durch 0.9.32 verlassen hat,
  installiert es einmal mit `npm install -g --ignore-scripts node-gyp`.
- **Abhängigkeiten:** keine Änderung zur Laufzeit; eine neue devDependency, die
  nur ein Git-Checkout installiert (`npm ci`).
- **Zurück zu 0.9.32** ist sicher, aber Copilot funktioniert mit Copilot CLI
  1.0.113 und neuer wieder nicht; siehe [Zurück zu 0.9.32](#downgrade-0-9-32).

<a id="upgrade-0-9-32"></a>

### 0.9.32 <kbd>Neu in 0.9.32</kbd>

0.9.32 braucht nichts von dir, außer deine `config.json` hat
`previews.maxLive: 0`. Was sich ändert:

- **Keine Migration.** Die Datenbank bleibt, wie sie ist.
- **Eine neue Einstellung für Previews.** **Maximum live previews** in
  **Settings → Previews** (Einstellungen → Previews) legt fest, wie viele
  Previews aktiv sein dürfen, von 0 bis 128. Bis du sie speicherst, ist
  `previews.maxLive` aus `config.json` das Limit, oder 8 ohne den Eintrag, wie
  bisher; einmal gespeichert, gilt der Schieberegler. `previews.maxLive: 0`
  heißt jetzt: keine neuen Previews, wo es 8 hieß. Entferne den Eintrag, oder
  trag dort eine Zahl ein. Siehe [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#manage).
- **`relay_info` antwortet mit einer Übersicht.** Agents und Skripte, die
  Modell-IDs oder Reasoning-Efforts daraus lesen, übergeben `provider` für einen
  Provider oder `verbose: true` für jede Liste wie bisher. Die Ergebnisse von
  `relay_tool` sind dasselbe JSON ohne Einrückung. Siehe
  [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#relay-info).
- **Grok gibt längere Tool-Ergebnisse weiter.** OAR startet die Grok CLI mit
  `GROK_MAX_MCP_OUTPUT_BYTES=65536`, außer die Umgebung des Workers setzt sie
  oder `MAX_MCP_OUTPUT_BYTES`. Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#environment).
- **Ein stiller Claude-Turn endet von selbst.** Nach 10 Minuten ohne
  Lebenszeichen von Claude Code, 30, solange ein Tool läuft, schlägt der Turn
  mit einer Notiz fehl, und ein **Stop**, den Claude Code ignoriert, gibt den
  Chat eine Minute später frei. Zwei optionale Variablen ändern die Fenster,
  `OAR_TURN_STALL_MODEL_MS` und `OAR_TURN_STALL_TOOL_MS`; siehe [Wenn ein Turn
  hängt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).
- **Die Inbox behält deinen Filter.** Ein **Mine** oder **Agents**, das du
  gewählt hattest, wird in die neuen [Filter und das
  Einklappen](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#filters) übernommen.
- **Keine Änderungen an den Abhängigkeiten.**
- **Zurück zu 0.9.31** ist sicher; siehe [Zurück zu
  0.9.31](#downgrade-0-9-31).

<a id="upgrade-0-9-31"></a>

### 0.9.31 <kbd>Neu in 0.9.31</kbd>

0.9.31 braucht nichts von dir. Was sich ändert:

- **Keine Migration, keine Änderung an Einstellungen.** Die Datenbank bleibt,
  wie sie ist, und der [Schalter von Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch)
  behält seinen Wert.
- **`/compact` behält den Provider.** Die neue Konversation bleibt auf dem
  Provider, dem Modell und dem Reasoning-Effort der alten, und `/compact` wird
  abgelehnt, ohne etwas zu ändern, solange dieser Provider ausgeschaltet oder
  nicht eingerichtet ist. Siehe
  [Wann `/compact` abgelehnt wird](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#refused).
- **Keine Änderungen an den Abhängigkeiten.**
- **Zurück zu 0.9.30** ist sicher; siehe [Zurück zu
  0.9.30](#downgrade-0-9-30).

<a id="upgrade-0-9-30"></a>

### 0.9.30 <kbd>Neu in 0.9.30</kbd>

0.9.30 braucht nichts von dir. Was sich ändert:

- **Eine Migration, keine Schemaänderung.** Beim ersten Start speichert sie den
  [Schalter von Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) als
  eingeschaltet für ein Relay, das in Gebrauch ist: eines mit einer
  Konversation oder einer Einstellung, die du vorgenommen hast. Copilot bleibt
  eingeschaltet, und es ändert sich nichts. Ein schon vorhandener Wert wird nie
  überschrieben.
- **Eine frische Installation** entscheidet einmal, bei ihrem ersten Start:
  Copilot ein, wenn die Copilot CLI installiert und einmal gelaufen ist, sonst
  aus. Die CLI später zu installieren schaltet es nicht ein; schalte es in
  **Settings → Providers → Copilot** ein.
- **Einen Provider auszuschalten lässt keinen Chat mehr den Provider
  wechseln.** Eine Konversation, die
  noch keine Nachricht gesendet hat, behält ihren Provider, wenn dieser
  ausgeschaltet wird oder seinen Key verliert. Siehe
  [Ein ausgeschalteter Provider](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#switched-off).
- **Keine Änderungen an den Abhängigkeiten.**
- **Zurück zu 0.9.29** ist sicher; siehe [Zurück zu
  0.9.29](#downgrade-0-9-29).

<a id="upgrade-0-9-29"></a>

### 0.9.29 <kbd>Neu in 0.9.29</kbd>

0.9.29 braucht nichts von dir. Was sich ändert:

- **Keine Migration.** Die Datenbank bleibt, wie sie ist.
- **Das Paket `web-push` fällt aus den Abhängigkeiten,** mit ihm insgesamt 13
  Pakete. Das Relay sendet [Push-Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29)
  selbst, mit den Keys und Geräte-Abonnements, die schon in seiner Datenbank
  stehen. In einem Git-Checkout entfernt `npm ci` nach dem Pull das Paket; das
  Relay lädt es nicht mehr, also geht bis dahin nichts kaputt.
- **Archivieren bricht eingereihte Nachrichten ab.** Eine Konversation, die du
  archivierst, nimmt ihre eingereihten Nachrichten mit, und **Unarchive** holt
  sie nicht zurück. Siehe [Archivieren und aus dem Archiv
  holen](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#archive).
- **Zurück zu 0.9.28** ist sicher; siehe [Zurück zu
  0.9.28](#downgrade-0-9-28).

<a id="upgrade-0-9-28"></a>

### 0.9.28 <kbd>Neu in 0.9.28</kbd>

0.9.28 entfernt die Extension-Engine von Copilot und alles, was nur sie
genutzt hat, macht den Schleifenschutz zu einer Einstellung, stellt
verspätete Antworten zu und bringt Diagramme in **Check Usage** (Verbrauch
prüfen). Was sich für dich ändert:

- **Copilot läuft auf einem Worker.** Copilot-, OpenAI- und OpenAI-Image-Chats
  laufen jeweils in einem Headless-Worker auf dem SDK, das mit der Copilot
  CLI kommt. Die Auswahl **Copilot engine**, `oar copilot`, die
  Terminalansicht von Copilot mit **🖥️ Inspect tmux console** (tmux-Konsole
  ansehen) und die Slash-Befehle der Copilot CLI sind weg. Siehe
  [Entfernt in 0.9.28](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#removed).
- **Der Tab Features ist weg.** Seine Schalter sind immer an. Siehe
  [Funktionen](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#features).
- **Der Schleifenschutz** fragt wie bisher nach 30 Prompts zwischen Agents
  ohne eine Nachricht von dir, aber die Zahl ist jetzt **Loop guard** unter
  **Settings → Relays → Agent sessions** (Einstellungen → Relays →
  Agent-Sessions), 10 bis 500 oder 0, um nie zu fragen, und seine Karte bietet
  **Allow for this session**. Siehe [Der
  Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard).
- **Verspätete Antworten.** Eine Antwort, auf die ein Agent nicht gewartet
  hat, kommt von selbst in seine Konversation, und ein beobachtender Agent
  bekommt das `turn_end` dieses Turns nicht mehr. Siehe [Verspätete
  Antworten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#late-replies).

Was der erste Start tut und was dir bleibt:

- **Eine Migration.** 0042 fügt drei Spalten für verspätete Antworten hinzu.
  Prompts, die in der Stunde vor dem Update gesendet wurden, können noch eine
  verspätete Antwort bekommen; ältere behalten ihr `turn_end` wie bisher. Wie
  bisher kopiert der erste Start einer neuen Version die Datenbank zuerst in
  den [Backup-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
- **Starte das Relay mit `oar start` oder dem Dienst.** Das Relay wird nicht
  mehr von der Copilot CLI, von `oar copilot`, von `npm run copilot:relay` oder
  von `node server/relay.mjs` gestartet, das es nicht mehr gibt. Ändere Skripte,
  Unit-Dateien und geplante Tasks, die eines davon ausgeführt haben, auf
  `oar start`, oder installiere den Dienst mit
  [`oar service install`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#service). Der eigene
  Neustart des Relays (**🌄 Restart web relay**, `oar restart`) bleibt
  unverändert. In einem Git-Checkout startest du das Relay mit `npm start` oder
  `node server/server.js`.
- **Installiere die Copilot CLI und führ sie einmal aus.** Copilot-, OpenAI-
  und OpenAI-Image-Chats brauchen sie auf dem Host des Relays. Ohne sie
  schlagen sie fehl mit *Copilot SDK not found. Install the GitHub Copilot CLI
  and run it once (copilot --version); no relay restart is needed. Looked in:
  …*. **Install** (Installieren) in [**Settings → Providers →
  Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install) erledigt beides; für
  Copilot-Chats meldest du dich trotzdem einmal in einem Terminal mit
  `copilot` an.
- **Alte Einstellungen werden ignoriert.** Ein Relay, das auf die
  Extension-Engine eingestellt war, läuft auf dem Worker und meldet das
  einmal beim Start in seinem Log. Eine Copilot-CLI-Session der alten Engine,
  die noch läuft, bekommt keinen weiteren Turn und wird gestoppt, wenn ihre
  Konversation ihren nächsten bekommt. Ein Feature-Schalter, der auf aus
  steht, eine Variable `COPILOT_REMOTE_…` oder ein Key `features` in
  `config.json` wird ignoriert, und das Log meldet das einmal. Die Keys
  `cliPort` und `restartGracefulTimeoutMs`, `restartReadyCooldownMs`,
  `restartShutdownTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`,
  `restartMaxAttempts` und `restartRetryBackoffMs` in
  [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) werden ohne Warnung
  ignoriert; du kannst sie löschen.
- **Lade offene Seiten neu.** Eine Seite, die vor dem Update geladen wurde,
  zeigt in ihrem Tab Features *Failed to load feature flags from the relay.*
  und *Failed to update Copilot settings*, wenn du die alte Auswahl der
  Engine änderst, bis sie neu geladen wird.
- **Der alte Wrapper der Copilot CLI verschwindet.**
  `~/.copilot/extensions/web-relay/`, das `oar copilot` geschrieben hat,
  würde jetzt bei jedem Start der Copilot CLI fehlschlagen. Das Relay
  entfernt ihn bei seinem ersten Start, wenn es der ist, den OAR erzeugt hat.
  Einen, den du von Hand bearbeitet hast, behält es; lösch ihn selbst.
- **Von einer früheren Version geparkte Nachrichten.** Eine Nachricht, die
  eine frühere Version während eines Session-Neustarts geparkt hat, bleibt
  geparkt: Das Relay protokolliert beim Start, wie viele es sind. Brich eine
  solche Nachricht in ihrer Konversation ab und schick sie erneut.
- **Der Schleifenschutz.** Nichts zu tun: Der Standard ist 30, wie bisher. Um
  ihn zu ändern oder mit 0 abzuschalten, siehe [Die
  Einstellung](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard-setting).
- **Deine Skripte.** `POST /api/settings/copilot` und `/api/settings/features`
  gibt es nicht mehr, und `/api/status` hat kein `features`,
  `restartOrchestrator` und `readyBanner.pollingUrl` mehr. Skripte, die die
  entfernten Neustart-Routen aufgerufen haben (`/api/restart-orchestrator…`,
  `POST /api/relay/recover-processing`), starten das Relay mit `oar restart`
  oder mit `POST /api/relay/shutdown` und `{"restart": true}` neu.
- **Zurück zu 0.9.27** braucht keinen Schritt an der Datenbank; siehe [Zurück
  zu 0.9.27](#downgrade-0-9-27).

<a id="upgrade-0-9-27"></a>

### 0.9.27 <kbd>Neu in 0.9.27</kbd>

0.9.27 ändert, wer auf einem Relay was darf; siehe [Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29).
Was der erste Start tut und was dir bleibt:

- **Eine Migration.** 0041 fügt die Tabelle der
  [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions) hinzu, mit nur Hashes
  ihrer Geheimnisse. Wie bisher kopiert der erste Start einer neuen Version die
  Datenbank zuerst in den [Backup-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
- **Das Relay-Token zieht aus der Config aus.** Bei seinem ersten Start
  verschiebt das Relay `authToken` aus `config.json` (und aus
  `relay-previous.json`) nach `relay-secrets.json` im Datenordner, als
  SHA-256-Hash. Dasselbe Token funktioniert weiter. Bewahre es in deinem
  Passwortmanager auf: Danach enthält es keine Datei mehr, und `oar url` gibt
  es nicht mehr aus.
- **Browser wechseln einmal zu Sessions.** Ein Browser, der vorher angemeldet
  war, tauscht das Token in seinem Cookie beim Start der Seite gegen eine
  eigene Session, ohne das Anmeldefeld. Ein Tab, der seit vor dem Update offen
  ist, läuft mit der alten Seite: Lade ihn einmal neu.
- **Ein Banner empfiehlt ein neues Token.** Agents konnten das alte in
  `config.json` lesen, und Kopien können im Shell-Verlauf oder in Backups
  liegen. Erzeuge ein neues unter **Settings → Security** (Einstellungen →
  Sicherheit); Browser bleiben angemeldet, und Agents arbeiten weiter. Tu es
  nach dem Neustart unten, wo deine Installation einen braucht, und am besten,
  sobald [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#about) (Über OAR) keine
  Worker auf einem älteren Build mehr zeigt: Der Worker einer Session von vor
  dem Update erreicht das Relay mit dem alten Token, bis das Relay [ihn
  ersetzt](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle), und ein neues Token
  schneidet diesen Worker ab. Siehe [Das Banner](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#banner).
- **Gekoppelte Relays wechseln zu Keys**, von selbst innerhalb etwa einer
  Minute, sobald beide 0.9.27 nutzen. Ein gekoppeltes Relay mit einer älteren
  Version funktioniert weiter mit dem Token dieses Relays, aber seine Prompts
  kommen als *claimed* (nicht verifiziert) an, und seine Rückfragen und Beobachtungen
  werden abgelehnt, bis es aktualisiert und mit **Re-pair** (Neu koppeln) neu
  gekoppelt ist. Nachdem du ein neues Token erzeugt hast, braucht ein solches
  Relay den neuen Kopplungslink. Eine einseitige Kopplung, die ab jetzt
  hinzukommt, bekommt vom anderen Relay den Key einer nur eingehenden
  Kopplung, statt dessen Token zu behalten. Siehe
  [Eigene Keys](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#keys).
- **Nach einem Update mit npm neu starten.** Ein Relay mit 0.9.26 oder älter,
  das nach `npm i -g @oar-sh/oar` weiterläuft, weil nichts es neu gestartet
  hat, sucht die Pins der Agent-SDKs noch unter ihren alten Namen; sie kommen
  jetzt als `pin.json` und `pin-lock.json`. Bis es neu startet, scheitert dort
  eine Installation oder ein Update eines SDK mit `ENOENT`. Siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks).
- **Deine Skripte.** Ein Skript, das `authToken` aus der Config gelesen hat,
  nutzt stattdessen `OAR_AGENT_TOKEN` (`oar agent-token` außerhalb einer
  Session); eines, das kein Token schickt, bekommt `401` *The relay token is
  no longer in the config; use OAR_AGENT_TOKEN*. Ein Skript, das die API mit
  dem Cookie eines Browsers aufruft, braucht auch den Proof-Key dieses
  Browsers; gib ihm stattdessen `OAR_AGENT_TOKEN`.
- **Agents beantworten keine Fragen mehr,** starten Sessions nur über
  `create_session`, nennen nur bestehende Gruppen und dürfen einen Neustart
  nur einreihen. Siehe [Was Agents dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens).

**Der Neustart, nach Art der Installation.** Das Update startet das Relay neu,
sobald kein Turn läuft, wie bisher. Wo das Relay nicht vom systemd-Benutzerdienst
gestartet wurde, wurde der Prozess, der es überwacht, von 0.9.26 gestartet und
hat das Relay-Token womöglich noch in seiner Befehlszeile, wo andere Programme
des Rechners es lesen können. Stoppe und starte ein solches Relay noch einmal,
bevor du ein neues Token erzeugst, vor allem eines, das von `oar copilot` oder
mit einem manuellen `--token` gestartet wurde; bis dahin sagt ein Hinweis in
der Web-Oberfläche das. Der neue Supervisor gibt kein `--token` weiter, und
sobald `relay-secrets.json` existiert, wird ein `--token` mit einer Warnung
ignoriert, das alte Token gilt also nie wieder.

| Installation | Nach dem Update |
|---|---|
| Linux, globale Installation oder Git-Checkout, unter dem systemd-Benutzerdienst | Nichts weiter: Der Neustart des Updates startet den ganzen Dienst frisch, und der Dienst hatte das Token nie in seiner Befehlszeile |
| Globale Installation, mit `oar start` gestartet (macOS, Linux ohne den Benutzerdienst) | `oar stop`, dann `oar start` |
| Android unter Termux | `oar stop`, dann `oar start`. Das Update baut wie bisher zuerst das SQLite-Binding |
| Windows, Autostart bei der Anmeldung oder beim Hochfahren | `oar stop`, dann `oar start`; oder das Relay über seinen Autostart-Eintrag starten: bei Windows ab- und wieder anmelden (bei der Anmeldung) oder den Rechner neu starten (beim Hochfahren) |
| Ein Relay, das von `oar copilot` gestartet wurde | Beende die Copilot-Session und starte sie dann erneut |
| Ein Git-Checkout, der mit `npm start` läuft | Starte es nach `git pull` und `npm install` wie gewohnt neu (Strg+C, dann `npm start`), wenn du es mit `--token` gestartet hast |

- **Kann `relay-secrets.json` nicht gelesen werden** (Besitzer oder Rechte,
  ein Programm, das sie offen hält), stoppt das Relay mit Exit-Code 78 und
  einer Zeile, die die Datei nennt, und erzeugt nie ein neues Token darüber;
  siehe [Fehlerbehebung](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#starting).
- **Zurück zu 0.9.26** braucht zuerst entfernte gekoppelte Relays, dort ein
  neues Token und eine neue Anmeldung in jedem Browser; siehe [Zurück zu
  0.9.26](#downgrade-0-9-26).

<a id="upgrade-0-9-26"></a>

### 0.9.26 <kbd>Neu in 0.9.26</kbd>

- **Keine Migration.** Wie bisher kopiert der erste Start einer neuen Version
  die Datenbank in den [Backup-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup);
  sonst wartet nichts.
- **Aktualisieren.** Bei einer globalen Installation installieren
  [**Update**](#web) in **Settings → General** oder [`oar update`](#cli) 0.9.26
  und starten das Relay neu, sobald kein Turn läuft; unter Termux, 32-Bit-ARM
  und FreeBSD bauen sie wie bisher zuerst das SQLite-Binding. In einem
  Git-Checkout: `git pull`, `npm install`, dann **🌄 Restart web relay**;
  siehe [Ein Git-Checkout](#checkout).
- **Ein Neustart des Relays reicht** bei jeder Art von Installation. Der Teil,
  der das Relay startet und überwacht, und der Befehl `oar` haben sich nicht
  geändert. Der systemd-Dienst und der Windows-Autostart brauchen also keinen
  eigenen Neustart, und `oar service install` muss nicht erneut laufen.
- **Sessions, die noch auf dem Worker von 0.9.25 laufen, warten auf einen
  Worker-Start.** Eine Session, deren Worker noch den alten Code ausführt,
  bekommt zwischen zwei Turns einen neuen Worker, wie in 0.9.25: eine Session
  mit Claude, Claude API, DeepSeek oder Cursor außerhalb eines Git-Checkouts
  vor ihrer nächsten Nachricht, jede andere, sobald ihr Agent etwa 10 Minuten
  untätig war; siehe [Worker nach einem
  Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle). Ihr Agent lernt die
  [Formelschreibweise](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#formulas-agents) mit dem
  neuen Worker, außer auf Claude Cloud und der Extension-Engine, und Chats mit
  Claude, Claude API und DeepSeek bekommen damit die [neue Regel für
  Plan-Boards](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29#hand-over-only).
- **Deine Einstellungen bleiben, wie sie waren.** Die Einstellungen von
  [Appearance](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance) werden im Browser unter
  denselben Schlüsseln gespeichert und die eigenen Einstellungen des Relays in
  seiner Datenbank; nur ihr Platz in Settings ändert sich.
- **Ältere Antworten folgen den neuen Formelregeln,** wenn sie wieder angezeigt
  werden: Eine runde Klammer, die 0.9.25 als Formel gezeichnet hat, ist jetzt
  Text, ebenso ein einzeiliges `\[x\]` ohne Leerzeichen innen an beiden Enden,
  und TeX in bloßen runden Klammern erscheint so, wie es geschrieben
  wurde. Siehe [Formeln](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#formulas).
- **KaTeX und xterm.js laden im Browser,** von `cdn.jsdelivr.net` und die Skripte
  von xterm.js auch von `unpkg.com`, nicht vom Relay; keins von beiden ist im npm-Paket. Ein
  Browser ohne Zugang zu ihnen zeigt Formeln wie geschrieben und die
  [tmux-Konsole](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#tmux) als reinen Text, egal was der
  Host des Relays erreichen kann.
- **Gemischte Versionen arbeiten zusammen.** Die
  [Regel für den Bericht zurück](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#limits)
  prüft das Relay, auf dem die gestartete Session läuft: Dieses braucht 0.9.26,
  und das Relay der Session, die sie gestartet hat, darf 0.9.25 laufen.
- **Keine neue Abhängigkeit im Paket.** Zurück zu 0.9.25 braucht keinen
  Schritt an der Datenbank; siehe [Zurück zu 0.9.25](#downgrade-0-9-25).

<a id="upgrade-0-9-25"></a>

### 0.9.25 <kbd>Neu in 0.9.25</kbd>

- **Zwei Migrationen.** 0039 fügt den Index der
  [Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery) hinzu: drei Tabellen,
  `media_items` für die Bilder, Videos und Dateien jeder Nachricht,
  `media_index_queue` für die Nachrichten, die noch indexiert werden müssen,
  und `media_index_meta` für seine Version, und zwei Trigger auf der Tabelle der
  Nachrichten, die eine Nachricht in diese Liste aufnehmen, wenn sie geschrieben
  oder geändert wird. 0040 fügt die eigenen Standards eines Bild-Chats und die
  Bildoptionen einer wartenden Nachricht hinzu, je eine Spalte. Beide fügen nur
  hinzu; keine schreibt die vorhandenen Zeilen um. Wie bisher kopiert der erste
  Start einer neuen Version die Datenbank vor den Migrationen in den
  [Backup-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
- **Die Galerie füllt sich im Hintergrund.** Nach dem ersten Start indexiert das
  Relay die Nachrichten von vor dem Update, einige auf einmal, also dauert eine
  große Datenbank eine Weile. Bis es fertig ist, sagt die Galerie, wie viele
  übrig sind: `Indexing older messages… (1250 left)`.
- **Bild-Chats haben jetzt ein Tageslimit von USD 5.** Es zählt ab dem ersten
  Start, und zwar das, was Bild-Turns von da an kosten. Erzeugst du mehr Bilder an
  einem Tag, erhöh das Limit oder setz es auf 0 unter [**Settings → Providers →
  OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#openai) (Einstellungen → Provider →
  OpenAI), bevor du anfängst. Siehe [Das
  Tageslimit](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap).
- **Ein gescheiterter Bild-Turn wird nicht mehr wieder und wieder gesendet.** Er
  kostet höchstens zwei Anfragen, und die Notiz sagt, ob er berechnet worden
  sein könnte. Siehe [Wenn eine Anfrage
  scheitert](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-failures).
- **Die Bildmodelle von Copilot sind aus Copilot verschwunden.** Ein
  Copilot-Chat, der auf einem `gpt-image-*`- oder `dall-e-*`-Modell war, wird
  bei seiner nächsten Nachricht abgelehnt, mit einem Hinweis auf einen
  [OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image).
- **Die eigene Bildroute des Relays nimmt nur lokale Aufrufe an.** Das Token
  eines gekoppelten Relays kann sie nicht mehr direkt aufrufen, an der
  Warteschlange vorbei. Agents auf gekoppelten Relays nutzen wie bisher
  `relay_tool`.
- **Agents sehen die Bildparameter, sobald ihr Worker 0.9.25 läuft.** Der Worker
  jeder Session wird nach dem Update einmal ersetzt, etwa 10 Minuten nach ihrem
  letzten Turn (siehe [Worker nach einem
  Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle)); bis dahin hat das
  `relay_tool` ihres Agents kein `images` oder `image`. Ein gekoppeltes Relay
  muss für [Bilder](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#images) mit
  0.9.25 oder neuer laufen; alles andere funktioniert wie bisher über Versionen hinweg.
- **Keine neue Abhängigkeit.** Zurück zu 0.9.24 braucht keinen Schritt an der
  Datenbank; siehe [Zurück zu 0.9.24](#downgrade-0-9-24).

<a id="upgrade-0-9-24"></a>

### 0.9.24 <kbd>Neu in 0.9.24</kbd>

- **Der erste Chat mit Claude oder Cursor nach dem Update kann warten.** Das
  neue Relay lädt bei seinem ersten Start die Agent-SDKs der Provider in
  Gebrauch, im Hintergrund, einmal: etwa 360–370 MB für Claude, 345–350 MB auf
  macOS arm64 und 40–50 MB für Cursor. Ein Chat, der zuerst kommt, zeigt
  `Installing the … SDK` und läuft, sobald der Download fertig ist. Ein Host, der die
  npm-Registry nicht erreicht, oder einen in seiner npm-Config gesetzten
  Mirror, kann auf dieser Version keine Chats mit Claude, Claude API, DeepSeek
  oder Cursor ausführen. Siehe
  [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks).
- **Sessions, die noch auf dem Worker von 0.9.23 laufen, warten einen
  Worker-Start ab.** Eine Session, deren Worker noch den alten Code ausführt,
  bekommt vor ihrer nächsten Nachricht einen neuen Worker, sodass die erste
  Nachricht nach dem Update auf diesen Start wartet, statt zu scheitern.
- **Keine Migration.** Wie bisher kopiert das Relay seine Datenbank vor dem
  ersten Start einer neuen Version in den
  [Backup-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
- **Zurück zu 0.9.23** braucht keinen Schritt für die Datenbank, aber npm 12
  muss das Installationsskript von koffi erlauben, und Modellauswahlen, die du
  auf 0.9.24 triffst, gehen nicht mit zurück. Siehe
  [Zurück zu 0.9.23](#downgrade-0-9-23).

<a id="upgrade-0-9-23"></a>

### 0.9.23 <kbd>Neu in 0.9.23</kbd>

- **Von 0.9.13 oder älter: Kopiere die Daten vorher aus dem Paket.** Ein Relay
  vor 0.9.14 konnte seine Datenbank, Uploads und Config im Paketordner halten,
  den `npm install -g` löscht, und 0.9.23 kopiert sie nicht mehr heraus. Kopiere
  `data/`, `uploads/` und `config.json` aus dem Ordner `server` des
  installierten Pakets, `<npm root -g>/@oar-sh/oar/server`, in einen neuen
  Ordner unter `rescued-package-data` im Datenordner, zum Beispiel
  `~/.oar/data/rescued-package-data/before-update/` oder unter Windows
  `%APPDATA%\oar\data\rescued-package-data\before-update\`. Der erste Start
  übernimmt sie. Ab 0.9.14 ist nichts zu tun.
- **Termux, 32-Bit-ARM, FreeBSD: Das Update von 0.9.22 braucht einmal
  `oar build-native`.** Der Button **Update** und `oar update` von 0.9.22
  installieren 0.9.23, bauen aber das SQLite-Binding nicht, sodass das Relay
  bei seinem ersten Start auf 0.9.23 anhält: Sein Log nennt den Befehl, und die
  Seite erreicht das Relay nicht. Führe in Termux aus:

  ```sh
  pkg install python clang make
  oar build-native
  oar start
  ```

  Auf 32-Bit-ARM und FreeBSD installierst du Python 3, make und einen
  C++-Compiler stattdessen mit den Paketen des Systems. Spätere Updates bauen
  das Binding selbst, bevor das Relay neu startet. Siehe
  [Termux, 32-Bit-ARM, FreeBSD](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#build-native).
- **Linux braucht glibc 2.34 oder neuer,** zum Beispiel Debian 12, Ubuntu 22.04
  oder RHEL 9. Das SQLite-Binding, das better-sqlite3 13 für Linux auf x64 und
  arm64 mitbringt, braucht sie, und ein mit `oar build-native` gebautes Binding
  würde dort nicht genutzt. Auf einem älteren System bleibt ein Relay, das auf
  0.9.23 aktualisiert, bei seinem ersten Start aus und sagt, dass du das
  Betriebssystem aktualisieren sollst. Bleib bei 0.9.22, bis das System
  aktualisiert ist; wie du zurückgehst, steht unter
  [Zurück zu 0.9.22](#downgrade).
- **Keine Migration.** Zurück zu 0.9.22 braucht keinen Schritt an der Datenbank.

<a id="upgrade-0-9-22"></a>

### 0.9.22 <kbd>Neu in 0.9.22</kbd>

- **Zwei kleine Migrationen.** 0037 ergänzt jeden Ask um den Turn, der ihn
  gestellt hat, für die
  [eine Zeile in diesem Turn](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#notebook-line).
  0038 ergänzt die laufende Nummer der Überlegungen und Tool-Zeilen eines Turns,
  mit zwei Indizes, einem auf jeder ihrer beiden Tabellen, für die
  [Stream-Ansicht](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stream-view).
  Keine von beiden schreibt die schon vorhandenen Datensätze um, deshalb stehen
  ältere Asks als eine Zeile am Ende ihrer Konversation, und ältere Turns
  behalten die gruppierte Anordnung. Wie bisher kopiert der erste Start einer
  neuen Version die Datenbank vor den Migrationen in den Ordner für
  [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup).
- **Jeder Session-Worker wird nach dem Update einmal ersetzt**, wie bei 0.9.21:
  sobald seine Session untätig ist und das Programm ihres Agents beendet ist,
  meist etwa 10 Minuten nach ihrem letzten Turn. Siehe [Worker nach einem
  Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle). Eine Claude-Session
  zeigt den [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check),
  sobald ihr Worker 0.9.22 ausführt. Zu tun ist nichts.
- **Gemischte Versionen arbeiten zusammen.** Ein Worker von 0.9.21 auf einem
  Relay mit 0.9.22 behält seinen Takt von 10 Sekunden, und ein Worker von 0.9.22
  auf einem Relay mit 0.9.21 meldet sich alle 10 Sekunden; siehe
  [Ein untätiges Relay](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#idle-relay).
  Gekoppelte Relays beider Versionen arbeiten weiter miteinander.
- **Keine neue Abhängigkeit.** Die Rückkehr zu 0.9.21 braucht keinen Schritt an
  der Datenbank: Sie lässt die neuen Spalten und Indizes unberührt.

<a id="upgrade-0-9-21"></a>

### 0.9.21 <kbd>Neu in 0.9.21</kbd>

- **Jeder Session-Worker wird nach dem Update einmal ersetzt.** Worker von
  0.9.20 nennen keinen Build, also zählt das Relay sie als auf einem älteren
  Build und ersetzt jeden, sobald seine Session untätig ist, meist etwa
  10 Minuten nach ihrem letzten Turn. Bis dahin zeigt
  [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#about) (Über OAR)
  *M on an older build* (M auf einem älteren Build). Zu tun ist nichts; jedes
  Ersetzen kostet einen Kaltstart bei der nächsten Nachricht der Session.
  Siehe [Worker nach einem
  Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle).
- **Keine Migration und keine neue Abhängigkeit.** Die Rückkehr zu 0.9.20
  braucht keinen Schritt an der Datenbank.

<a id="upgrade-0-9-20"></a>

### 0.9.20 <kbd>Neu in 0.9.20</kbd>

- **Führe unter dem systemd-Dienst nach dem Update `oar service install` aus**,
  in einem Git-Checkout `node bin/oar.js service install`, um die neue Unit zu
  bekommen. Eine selbst gemachte Unit wird gemeldet und behalten;
  `oar service install --replace` setzt die von OAR an ihre Stelle und behält
  eine Kopie als `oar.service.bak`. Drop-ins in `oar.service.d/` bleiben und
  gelten weiter. Siehe [Units, die OAR nicht geschrieben
  hat](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux-hand-made).
- **Die selbst gemachte Unit eines Checkouts, die nur im Checkout läuft, ist
  nicht sein Dienst.** Eine Unit mit `WorkingDirectory=<checkout>`, deren
  `ExecStart` nicht `<checkout>/server/server.js` nennt, etwa `npm start` oder
  ein relatives `server/server.js`, wird als selbst gemacht behalten:
  `node bin/oar.js start` und `restart` lehnen ab, und `status` sagt, dass sie
  nicht für diesen Checkout ist. Führe `node bin/oar.js service install --replace`
  aus, um die Unit von OAR an ihre Stelle zu setzen.
- **Führe dann in einem ruhigen Moment einmal `oar restart --now` aus.** Der
  Supervisor von 0.9.19 läuft weiter, bis systemd den Dienst neu startet. Dieser
  Neustart beendet laufende Turns einmal; danach warten Neustarts auf sie.
  Session-Worker, die vorher gestartet wurden, können dabei stoppen, einmal;
  die danach gestarteten laufen in eigenen Scopes und laufen weiter.
- **Der erste Start von 0.9.20 sichert die Datenbank.** Nach `oar update` oder
  einem `git pull` trägt der Name der Kopie die laufende Version und sagt
  `pre-update-from-unknown`, etwa
  `oar-0.9.20-20261103-091500-pre-update-from-unknown.db`, obwohl sie die Daten
  der Version davor enthält: Frühere Versionen haben nicht festgehalten, welche
  Version auf den Daten lief. Nach einem Update mit dem Button **Update** trägt
  sie die Version davor. Die Kopie braucht freien Platz für eine weitere Kopie
  der Datenbank. Bliebe auf der Platte zu wenig frei oder enthält der
  Backup-Ordner eine Datei `DO_NOT_TOUCH`, wird sie mit einer Warnung
  übersprungen, und der Start geht weiter; `oar doctor` zeigt das Ergebnis.
  Siehe [Backups](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#backup). Backups, die du
  früher von Hand angelegt hast (`copilot-pre-*`, `main-*`, `oar-pre-*`),
  bleiben, wo sie sind, und werden nie mitgezählt oder gelöscht.
- **Für den neuen Datenbanknamen ist nichts zu tun.** Ein Relay, das auf
  `copilot.db` lief, läuft weiter darauf; nur die Datenbank einer neuen
  Installation ist `oar.db`. Um ihr den neuen Namen zu geben, von Hand und bei
  gestopptem Relay:
  1. Leg ein Backup an: `oar backup --reason pre-rename`.
  2. Stoppe das Relay vollständig: `oar stop`, und den systemd-Dienst oder den
     Autostart, damit nichts es wieder startet.
  3. Prüfe, dass kein Programm die Dateien geöffnet hält. Unter Linux:
     `fuser copilot.db*`. Unter Windows schließ Datenbank-Browser und
     Explorer-Vorschauen.
  4. Stell sicher, dass noch keine `oar.db-wal` oder `oar.db-shm` da ist;
     verschieb eine vorhandene in einen eigenen Ordner.
  5. Benenne `copilot.db` in `oar.db` um, und `copilot.db-wal` und
     `copilot.db-shm`, sofern vorhanden, in `oar.db-wal` und `oar.db-shm`.
  6. Starte das Relay wieder. `oar doctor` zeigt dann `oar.db`. Eigene
     Skripte, die `copilot.db` über den Pfad öffnen, brauchen zuerst den neuen
     Namen.
- **Die Rückkehr zu 0.9.19 auf `copilot.db` braucht keinen Schritt.** Die
  Migrationen 0035 und 0036 fügen nur eine Spalte, zwei Tabellen und einen
  Index hinzu. 0.9.19 öffnet die Datenbank, wie sie ist, und ignoriert sie,
  daher hält die Plan-only-Sperre einer Session unter 0.9.19 nicht, und die
  bis dahin gezählten Tokens sind beim nächsten Start von 0.9.20 wieder da.
  Turns unter 0.9.19 buchen keine Tokens.
- **Die Rückkehr zu einer Version vor 0.9.20 auf `oar.db`**, bei einer neuen
  Installation von 0.9.20 oder einer von Hand umbenannten: Stoppe das Relay
  vollständig, stell sicher, dass noch keine `copilot.db-wal` oder
  `copilot.db-shm` da ist, benenne `oar.db`, `oar.db-wal` und `oar.db-shm`,
  soweit vorhanden, in `copilot.db`, `copilot.db-wal` und `copilot.db-shm` um
  und starte dann die frühere Version. Lässt du das aus, startet die frühere
  Version auf einer neuen, leeren `copilot.db`. Zurück auf 0.9.20 wird diese
  beiseitegelegt, wenn auf ihr nichts getan wurde, und der Start hält mit
  beiden Namen an, Exit-Code 78, wenn doch; siehe
  [Zwei Datenbankdateien](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#two-databases).
- **Nach der Rückkehr zu einer früheren Version und erneutem Upgrade führe vor
  dem Upgrade `oar backup` aus.** Versionen vor 0.9.20 halten nicht fest, dass
  sie liefen, daher sieht das zweite Upgrade keinen Versionswechsel und legt
  keine Kopie an.
- **Um ein Backup wiederherzustellen**, siehe [Ein Datenbank-Backup
  wiederherstellen](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#restore-backup).
- Node.js 22.13 oder neuer reicht weiterhin.

<a id="upgrade-0-9-19"></a>

### 0.9.19 <kbd>Neu in 0.9.19</kbd>

- **Keine Migrationen.** Die Rückkehr zu 0.9.18 braucht keinen Schritt: 0.9.18 ignoriert `heapLimitMb`, und der Ordner `diagnostics` bleibt, wie er ist.
- **Das Relay hat jetzt ein [Heap-Limit](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#out-of-memory)** und schreibt einen Heap-Snapshot nach `diagnostics` im Datenordner, wenn es sich ihm nähert. Ein Snapshot enthält das Zugriffstoken und die API-Keys: Teile nie einen unverändert.
- **Nach dem Update `oar` einmal stoppen und wieder starten.** Der Prozess, der das Relay startet und überwacht, behält den Code, mit dem er gestartet ist: Ein Neustart durch das Update, aus der Weboberfläche oder mit `oar restart` ohne den systemd-Dienst startet nur das Relay in ihm neu. Bis dieser Prozess mit 0.9.19 startet, läuft das Relay ohne Heap-Limit, `heapLimitMb` und Heap-Snapshot, und ein Relay, dem der Speicher ausgeht, bleibt weiterhin gestoppt. Unter dem systemd-Dienst von Linux führ `oar restart` aus, sonst `oar stop` und danach `oar start`. Bei einem Relay, das `oar copilot` gestartet hat, beende diese Session und starte sie neu.
- **Agent-Sessions, die vor 0.9.19 gestartet wurden, behalten ihre Provider-Liste.** Ihre Worker laufen durch das Update weiter, mit dem `relay_tool`, mit dem sie gestartet sind. Diese Liste ist die von 0.9.19, also ändert sich jetzt nichts; ihr fehlen die Provider, die ein späteres Update bringt, bis der Worker der Session neu startet, zum Beispiel nach **☠️ Kill session** im `⋯`-Menü.
- Node.js 22.13 oder neuer reicht weiterhin.

<a id="upgrade-0-9-18"></a>

### 0.9.18 <kbd>Neu in 0.9.18</kbd>

- **Migrationen 0031 bis 0034** laufen beim ersten Start von selbst: 0031
  versieht jede eingereihte Nachricht mit ihrem Provider, 0032 fügt die
  Spalten des [Abrechnungswechsels](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing)
  hinzu, und 0033 und 0034 fügen die Tabellen der [Verbrauchskarte von
  Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#usage-card) hinzu. Eine ältere
  Version ignoriert die neuen Spalten und Tabellen. Die zwei Trigger, die 0031
  auf die Queue-Tabelle setzt, füllen dort weiter ihre neue Spalte, was nicht
  schadet.
- **Das Agent-Tool heißt jetzt `relay_tool`.** Wenn deine eigenen
  Anweisungen, Berechtigungsregeln oder Hooks `remote_relay` oder
  `mcp__relay__remote_relay` nennen, ändere sie auf `relay_tool` oder
  `mcp__relay__relay_tool`. Siehe [Der
  Name](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#name).
- **Bevor du auf 0.9.17 zurückgehst, stell Claude-Chats auf dem
  Claude-API-Key zurück auf Subscription (Abo).** 0.9.17 kennt Claude API
  nicht: Es bindet einen Chat eines Providers, den es nicht kennt, an Copilot,
  ein Chat, der auf dem Key bleibt, läuft dort also als Copilot-Chat. Das gilt
  auch für einen Chat, der auf dem Abo gestartet und auf den Key umgestellt
  wurde.
- **Zurück auf 0.9.17 schaltet Hooks in DeepSeek-Chats wieder ein.** Sie
  führen wieder die Hooks und die Statuszeile ihrer Einstellungsordner aus;
  siehe [Ordner-Einstellungen können DeepSeek nicht umleiten](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#settings-pin).
- Node.js 22.13 oder neuer reicht weiterhin.

<a id="upgrade-0-9-17"></a>

### 0.9.17 <kbd>Neu in 0.9.17</kbd>

- **Migrationen 0024 bis 0030** fügen die Tabellen der [Verbrauchskarte von
  DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#usage-card) hinzu: die Ausgaben nach
  Modell und nach Tag, das Guthaben, an dem sie misst, und, in 0030, die
  Zahlen eines [importierten
  Verbrauchsexports](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#import-usage-export). Sie
  laufen beim ersten Start von selbst, auch auf einem Relay, das DeepSeek nie
  nutzt, und berühren keine Tabelle, die eine ältere Version nutzt. Eine
  ältere Version ignoriert sie.
- **Ein Claude-Login-Token in der Umgebung des Relays
  (`CLAUDE_CODE_OAUTH_TOKEN`) erreicht nur Claude- und Claude-Cloud-Worker.**
  Worker von Copilot, OpenAI, Cursor, Grok und DeepSeek starten ohne es, mit
  oder ohne tmux. Siehe [Welche Variablen die Agents
  erreichen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers).
- **`ANTHROPIC_API_KEY` und `ANTHROPIC_AUTH_TOKEN` in der Umgebung des Relays
  erreichen keinen Worker.** Claude-Chats, die auf einem solchen Key liefen,
  laufen jetzt auf der Claude-Anmeldung des Hosts. Hat der Host keine, melde
  dich mit [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#relogin) (Neu anmelden) unter
  **Settings → Providers → Claude** (Einstellungen → Provider → Claude) an.
  Siehe [Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#claude).
- **Ein Relay, das aus einer Claude-Code-Session heraus gestartet wurde, gibt
  diese Session nicht mehr an seine Worker weiter.** Ihre Variablen werden für
  jeden Worker entfernt, auch unter einem tmux-Server, der sie noch trägt.
  Deine eigenen `CLAUDE_CODE_*`-Einstellungen bleiben. Siehe [Welche
  Variablen die Agents erreichen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers).
- **Eine Session, die einer von Hand sortierten Gruppe beitritt, kommt
  zuerst** in der Gruppe, nicht mehr zuletzt. Siehe [Session-Gruppen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#order).
- Node.js 22.13 oder neuer reicht weiterhin, und keine Einstellung und kein
  Key in `config.json` muss geändert werden.

<a id="upgrade-0-9-16"></a>

### 0.9.16 <kbd>Neu in 0.9.16</kbd>

- **Drei Datenbank-Migrationen** laufen beim ersten Start von selbst: 0019
  (die [Abonnement-Optionen](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#subscribe-options)
  und die eigenen Prompts des beobachtenden Agents), 0020 für den Schalter
  [**Agents in this conversation may start sessions**](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#may-create) (Agents in dieser
  Konversation dürfen Sessions starten) und 0021 (welche
  [Session-Gruppen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#agents) ein Agent angelegt und welche deiner Gruppen ein Agent geleert hat).
  Sie fügen nur Spalten und eine Tabelle hinzu. Zurück auf eine ältere
  Version braucht keine Datenänderung: Sie ignoriert sie, behält die Regel
  mit nur einer Ebene und entfernt eine leere Gruppe wie bisher bei ihrem
  Start.
- **Migration 0022** fügt die Tabelle für [geplante Prompts](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29) hinzu, mit der
  Herkunft der Nachrichten jedes Zeitplans (`origin_json`, mit ihren Hops) und
  dem Zeitpunkt, ab dem eine Auslösung für dich zurückgehalten wurde
  (`held_since`). Sie läuft beim ersten Start von selbst, zusammen mit 0019
  bis 0021.
- **Migration 0023** fügt die Tabelle für [Fragen, die nicht blockieren](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29)
  (`relay_asks`), hinzu. Auch sie läuft beim ersten Start von selbst. Eine
  ältere Version ignoriert sie.
- **Abonnements, die `question_asked` nehmen**, bekommen ab jetzt auch
  `question_answered`, deine Antwort auf eine Frage.
- **Der Schleifenschutz zählt nur deine eigenen Nachrichten als deine.** Vor
  0.9.16 setzten ein Relay-Ereignis, die Nachricht nach einem Nutzungslimit
  oder die Notiz nach einem Neustart den Zähler der Prompts zurück, die ein
  Agent anderen Agents schicken darf, bevor du gefragt wirst, sodass zwei
  Agents, die sich gegenseitig beobachteten, ohne dich weitermachen konnten.
  Jetzt setzt ihn nur eine Nachricht zurück, die du schreibst, und Agents in
  einer solchen Schleife fragen dich früher. Siehe
  [die Regeln](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#rules).
- **Agents, die Argumente übergeben, die eine Aktion nicht nimmt:**
  `create_session` und `update_session` verweigern den Aufruf jetzt und ändern
  nichts; die anderen Aktionen laufen weiter und nennen sie in `ignored`.
  Siehe [Aktionen](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#actions).
- **Ein beobachtender Agent, der auf die Antwort auf seinen eigenen Prompt
  gewartet hat**, bekommt das `turn_end` dieses Turns nicht mehr zusätzlich
  als Ereignis.
- Node.js 22.13 oder neuer reicht weiterhin, und keine Einstellung und kein
  Key in `config.json` muss geändert werden.

<a id="upgrade-0-9-15"></a>

### 0.9.15

- **Von 0.9.14 mit einem selbst angelegten Autostart-Task unter Windows:** Der
  Wechsel in den Modus beim Hochfahren konnte in 0.9.14 einen vorhandenen Task
  mit demselben Namen (`oar-relay` oder den von vor der Umbenennung) ohne Kopie
  löschen. 0.9.15 behält einen solchen Task und verlangt `--replace`, das
  vorher eine Kopie sichert. Ist ein Task von dir schon weg, hat OAR keine
  Kopie davon.
- **Der Autostart-Wechsel ersetzt nichts mehr, was OAR nicht angelegt hat.**
  Ein von Hand bearbeiteter Start-Task oder Launcher, ein Task, den jemand
  anderes angelegt hat, der Start-Task von vor der Umbenennung und ein selbst
  angelegter Autostart-Eintrag halten den Wechsel jetzt an, in der
  Weboberfläche wie in `oar autostart`, wo 0.9.14 sie ersetzt hat.
  `oar autostart <mode> --replace` ersetzt sie und behält von jedem eine
  Kopie. Siehe
  [Einträge, die OAR nicht angelegt hat](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-hand-made).
- **Neue Befehle:** `oar autostart` und `oar uninstall`, und `oar setup` fragt
  unter Windows nach dem Autostart-Modus. Siehe [Der Befehl oar](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#autostart).
- **Das Paket ist kleiner:** Die Entwickler-READMEs, `server/README.md` mit
  der HTTP-API und das der Web-Relay-Extension, sind nicht mehr darin. Sie
  liegen im [Repository auf GitHub](https://github.com/oar-sh/oar).
- Node.js 22.13 oder neuer reicht weiterhin, und keine Einstellung und kein
  Key in `config.json` muss geändert werden.

<a id="upgrade-0-9-14"></a>

### 0.9.14

> [!WARNING]
> **Windows-Autostart oder ein Relay, das ein einfaches gh copilot gestartet hat: sichere zuerst deine Daten**
>
> Vor 0.9.14 lief ein Relay, das der Windows-Autostart gestartet hat oder das
> ein einfaches `gh copilot` gestartet hat, nachdem `oar copilot` seine
> Extension installiert hatte, auf der Datenbank und den Uploads *im
> installierten Paket*, und `npm install -g` löscht sie mit der alten Version.
> Ein Relay, das du nur mit `oar start`, `oar restart` oder dem Linux-Dienst
> gestartet hast, lief schon auf dem OAR-Datenordner und braucht keinen der
> Schritte unten.

0.9.14 kopiert diese Daten zuerst, während es installiert, nach
`rescued-package-data/<time>/` im OAR-Datenordner (`%APPDATA%\oar\data`,
`~/.oar/data`), und das Relay übernimmt die Kopie bei seinem nächsten Start.
npm 10 und 11 führen diese Kopie aus (11.21 mit einer Warnung), und wenn sie
fehlschlägt, stellen sie die alte Version samt Daten wieder her. npm 12
überspringt sie, außer `@oar-sh/oar` ist erlaubt: Die Installation gelingt
dann, und die alten Daten sind weg. Mit `strict-allow-scripts` verweigern
npm 11 und 12 die Installation und ändern nichts. Ein Eintrag
`allow-scripts` in `.npmrc` hilft dem Button **Update** und `oar update` von
0.9.13 nicht, weil ihr eigenes `--allow-scripts` ihn ersetzt. Um sicherzugehen,
mach dieses Update von Hand:

1. Schließ jede `gh copilot`-Session (ihre Extension startet das Relay wieder),
   führ dann `oar stop` aus und warte, bis `oar status` sagt, dass es nicht
   läuft. Wenn das `oar stop` von 0.9.13 ein Relay nicht stoppt, das der
   Launcher für den Start beim Hochfahren gestartet hat, beende das Relay vor
   der Installation: Beende die Prozesse des Relays im Task-Manager (node.exe,
   auf dem OAR läuft).
2. Führ `npm root -g` aus und öffne `<that folder>/@oar-sh/oar/server`
   (meist `%APPDATA%\npm\node_modules\@oar-sh\oar\server`). Kopier **beide**
   Ordner, `data` und `uploads`, mit allen Dateien darin an einen sicheren Ort.
3. Aktualisiere mit erlaubten Installationsskripten von npm:
   `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   Aktualisiere nie mit `--ignore-scripts`: Das überspringt die Kopie und die
   nativen Module (better-sqlite3, koffi), sodass das Relay danach nicht
   starten kann.
4. Bevor du das Relay startest, kopier beide Ordner zurück in denselben
   Ordner `server`.
5. Führ `oar start` aus. Such in `relay-console.log` im OAR-Ordner `logs`
   nach `[data] Brought over the database …`: Deine Konversationen sollten
   wieder da sein. Eine Datenbank, die schon im OAR-Datenordner lag, wird in
   `backups/<time>/` im OAR-Ordner (`%APPDATA%\oar`, `~/.oar`) aufbewahrt. Der
   übernommene Ordner behält seine Datenbank als
   `copilot.db.adopted-<time>`; die anderen geprüften behalten ihre als
   `copilot.db.older-<time>`. Nichts wird gelöscht.
6. Stoppt das Relay mit `[data] Not starting: each database has changes
   newer than the other's`, enthalten beide Arbeit. Die Zeile nennt beide
   Ordner; einer liegt vielleicht unter `rescued-package-data/<time>/data`.
   Wähl den, den du behalten willst, verschieb `copilot.db`, `copilot.db-wal`
   und `copilot.db-shm` des anderen in einen eigenen Ordner (lösch sie nicht)
   und führ dann `oar start` erneut aus.
7. Hast du schon ohne Sichern aktualisiert und wurde nichts kopiert, kann OAR
   die Datenbank nicht aus dem Paket wiederherstellen.

Außerdem in 0.9.14:

- **Ein Relay, das nicht auf seinen Daten laufen kann, stoppt mit Exit-Code
  78**: wenn ein anderes Relay seinen Lock hält, wenn zwei Datenbanken beide
  neuere Arbeit enthalten oder wenn sein Daten- oder Upload-Ordner nicht
  angelegt werden kann. Die Zeile vor dem Beenden sagt, was davon und was zu
  tun ist. Eine systemd-Unit, die `oar service install` von 0.9.14
  geschrieben hat, startet es nicht neu; führ `oar service install` erneut
  aus, um diese Unit zu bekommen. Siehe [Ein Relay pro Datenordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock).
- **Eine große Datenbank zu übernehmen dauert Minuten.** Das Relay
  protokolliert ihre Größe, den Fortschritt mindestens einmal pro Minute und
  die Dauer jedes Schritts, und `oar start` sagt währenddessen, dass es sie
  noch übernimmt. Starte kein zweites Relay.
- **Der Windows-Autostart** wartet jetzt bis zu 5 Minuten auf `%TEMP%` und das
  Datenlaufwerk, und der erste Start nach dem Update bringt einen erzeugten
  Eintrag oder Launcher auf den neuesten Stand. Siehe [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows-data).
- **Cursor-Agent-Speicher** ziehen nach `cursor-agents` im Datenordner um, und
  **Uploads folgen `dataDir`**; Uploads, die eine frühere Version in
  `server/uploads` oder in `uploads/` des Zustandsordners hinterlassen hat,
  werden weiter dort gelesen, wo sie liegen. Siehe [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#outside).
- Node.js 22.13 oder neuer reicht weiterhin.

<a id="upgrade-0-9-13"></a>

### 0.9.13

- **Migration 0018** fügt die Tabelle hinzu, die die Task-Konsolen über einen
  Neustart des Relays hinweg behält, und läuft beim ersten Start von selbst.
  Die abgeschlossenen Zeilen, die das Relay vor diesem Update im Speicher
  hielt, gehen beim Neustart hinein ein letztes Mal verloren. Node.js 22.13
  oder neuer reicht weiterhin.
- **Neue Einstellungen** in **Settings → General**: **Ask after a queued relay
  restart has waited** (standardmäßig 30 Minuten) und **After a relay restart,
  tell interrupted sessions to carry on** (Nach einem Relay-Neustart
  unterbrochene Sessions weitermachen lassen) (standardmäßig aus). Eine neue
  Benachrichtigung, **Queued relay restart waited its maximum time**
  (Eingereihter Relay-Neustart hat die Höchstzeit gewartet), ist
  standardmäßig an. Siehe [Einstellungen](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general)
  und [Wenn das Warten lang wird](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#max-wait).
- **Beobachtende Agents:** Ein Abonnement, das keine Ereignisse genannt hat,
  lässt jetzt Shell-Befehle weg, die gut geendet haben; abgeschlossene
  Subagents und Fehler wecken es weiterhin. Eines, das seine Ereignisse
  genannt hat, behält sie. Nenn `task_finished`, um jedes Task-Ende zu
  bekommen. Siehe [Die Standard-Ereignisse](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#default-events).
- **Skripte, die eine Nachricht ohne Modell** an eine bestehende Konversation
  schicken, bekommen jetzt das eigene Modell, den Effort und den Modus der
  Konversation statt des ersten Modells des Relays, oder ein `409` mit dem
  Code `CONVERSATION_MODEL_UNAVAILABLE`, wenn dieses Modell aus dem Katalog
  verschwunden ist. Siehe
  [Modelle und Reasoning](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#agents).
- **Agents, die ein Modell** an `relay_tool` übergeben, müssen eine ID nutzen,
  die das Ziel listet; eine unbekannte wird jetzt mit
  `REMOTE_RELAY_UNKNOWN_MODEL` abgewiesen. Siehe
  [Welche Modelle akzeptiert werden](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#models).

<a id="upgrade-0-9-12"></a>

### 0.9.12

- **Migration 0017** fügt zwei Indizes für den Verlauf langer Konversationen
  hinzu und läuft beim ersten Start von selbst. Node.js 22.13 oder neuer reicht
  weiterhin, und keine Einstellung und kein Key in `config.json` muss geändert
  werden.
- **Zwei neue Einstellungen** in **Settings → General**: **Mark a background
  task as quiet after** (Hintergrund-Task als still markieren nach)
  (standardmäßig 10 Minuten, für das Relay) und **Messages kept per
  conversation for switching back** (Pro Konversation behaltene Nachrichten
  fürs Zurückwechseln) (standardmäßig 200, in jedem Browser). Siehe
  [Einstellungen](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general).
- **Claude-Hintergrundbefehle** dürfen standardmäßig 2 Stunden laufen und bis
  zu 8, wenn Claude darum bittet: **Settings → Providers → Claude → Claude
  background command limit** (Einstellungen → Provider → Claude → Limit für
  Claude-Hintergrundbefehle). OAR setzt jetzt `BASH_DEFAULT_TIMEOUT_MS`,
  `BASH_MAX_TIMEOUT_MS` und `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` für seine
  Claude-Sessions, Werte davon in der Umgebung des Relays gelten also nicht
  mehr. Siehe [Limit für Hintergrundbefehle](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#background-limit).
- **Sessions, die laufen, während du aktualisierst**, behalten ihren Agent,
  bis er neu startet, und zeigen bis dahin keine Ausgabe in der Konsole eines
  Befehls. Siehe [Sessions, die liefen](#sessions).

<a id="upgrade-0-9-11"></a>

### 0.9.11

- **Hinter einem Reverse Proxy auf einem anderen Rechner setz `trustProxy`
  und `allowedOrigins`.** 0.9.11 ist das erste Release, das die Herkunft der
  Live-Verbindung prüft und Client-Adresse, Host und Schema nur dann aus
  `X-Forwarded-*`-Headern liest, wenn dem Proxy vertraut wird. Einem Proxy
  oder Tunnel auf dem Rechner des Relays wird bereits vertraut. Für einen auf
  einem anderen Rechner oder einen, der den Header `Host` umschreibt, ergänze
  die zwei Keys in `config.json` und starte das Relay neu. Ohne sie lädt die
  Seite, bekommt aber keine Live-Updates, und alle Clients teilen sich die
  Adresse des Proxys und seine Anmeldesperre. Siehe
  [Ein Proxy auf einem anderen Rechner](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#other-host).
- **Zehn falsche Tokens von einer Adresse innerhalb einer Minute ergeben
  `429`**, bis die Minute um ist. Anfragen vom Rechner des Relays, die nichts
  weitergeleitet hat, werden nie gezählt. Siehe [Schutz bei der Anmeldung](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#protections).
- **`?token=` funktioniert nur auf der Seitenadresse.** Skripte, die API-,
  Datei- oder Asset-Adressen mit `?token=` abrufen, müssen stattdessen
  `Authorization: Bearer <token>` schicken, oder das Cookie; ein
  Socket.IO-Client übergibt es als `auth.token`. Siehe
  [Wie du es vorzeigst](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#present).
- **Restart web relay, das Abbrechen eines eingereihten Neustarts und Empty
  queue brauchen nur das Token**, von jedem angemeldeten Gerät. Der Socket
  des Session-Workers und das Ausführen von Bildoperationen beantworten nur
  Anfragen vom Rechner des Relays, die kein Tunnel und kein Proxy
  weitergeleitet hat. Siehe
  [Endpunkte, die nur der Rechner des Relays nutzen darf](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#localhost-only).
- **Vier Datenbank-Migrationen** (Previews, Session-Gruppen, der Platz in
  einer Gruppe, das Zugriffsprotokoll beim Teilen) laufen beim ersten Start
  von selbst. Node.js 22.13 oder neuer reicht weiterhin.
- **Abhängigkeiten sind fest gepinnt.** Die Pakete, die OAR direkt nutzt,
  darunter die SDKs von Claude, Copilot und Cursor, werden in genau den
  Versionen installiert, mit denen das Release getestet wurde; eine neuere
  kommt mit einem OAR-Update.

<a id="changelog"></a>

## Was sich geändert hat

Das Changelog steht auf [oar.sh](https://oar.sh/de/#changelog) und im Repository als
`CHANGELOG.md`. Jedes Release hat außerdem Release Notes auf GitHub, die der
Link **release notes** in **Settings → General** öffnet. Schritte, die ein
Update von dir braucht, stehen im Eintrag eines Releases unter *Upgrade notes*
(Upgrade-Hinweise), wenn es welche hat.

<a id="troubleshooting"></a>

## Wenn es nicht funktioniert

| Was du siehst | Was du tust |
|---|---|
| Die Prüfung findet nichts | Drück **Check for updates** und lies die Zeile daneben. `Update check failed — the update server could not be reached` heißt, dass der Relay-Host innerhalb von 5 Sekunden keine Antwort von oar.sh bekommen hat; prüf sein Netz und seinen Proxy. `Never checked.` nach dem Drücken heißt dasselbe |
| Schalter und Button sind deaktiviert | `OAR_NO_UPDATE_CHECK=1` ist für das Relay gesetzt. Entferne die Variable und starte das Relay neu, oder nutze `oar update --to <version>` |
| `Could not fetch <url>.` von `oar update` | Das Terminal erreicht das Manifest nicht, oder `OAR_UPDATE_MANIFEST_URL` ist falsch. Versuch `oar update --to <version>` |
| Das Update schlägt mit einem Rechtefehler fehl (`EACCES`) | npm kann nicht in den Ordner schreiben, in dem das Paket liegt. Nutze kein `sudo`. Führ unter macOS oder Linux den Installer aus, oder gib deinem Benutzer einen globalen npm-Ordner, der ihm gehört; siehe [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#npm) |
| Das Update lief, aber das Relay kam nicht zurück | Der Neustart wartet auf laufende Turns; such das Banner und warte oder brich ab. Ist das Relay aus, starte es mit `oar start` und lies das Log im [Log-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs) des Relays |
| Die Version ist nach einem Update unverändert | Die Zeile `Update to <version> did not apply.` und das Log darunter sagen, warum. Führ `oar update` aus einem Terminal aus, oder `oar update --to <version>`, und beobachte die Ausgabe von npm |
| `oar update` sagt `Already up to date` auf einer Beta, die du verlassen willst | Nutze `oar update --to <stable version>` |
| `Update failed: @oar-sh/oar@<version> is installed, but its SQLite binding did not build …` | <kbd>Neu in 0.9.23</kbd> Termux, 32-Bit-ARM oder FreeBSD: Die Build-Tools fehlen, oder der Build ist abgebrochen. Das Relay läuft weiter. Installiere Python 3, make und einen C++-Compiler, unter Termux mit `pkg install python clang make`, führ `oar build-native` aus und starte das Relay dann neu |
| <kbd>Neu in 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (…)`, oder von `oar update` `Not updated to <version>: its SQLite binding could not be built here (…).` | Termux, 32-Bit-ARM oder FreeBSD: Ein Build-Tool fehlt. Nichts wurde installiert, und das Relay läuft weiter. Installiere, was die Meldung nennt (node-gyp mit `npm install -g --ignore-scripts node-gyp`; Python 3, make und einen C++-Compiler, unter Termux `pkg install python clang make`), und aktualisiere dann erneut |
| <kbd>Neu in 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (…)`, oder von `oar update` `Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.` | Das Binding der neuen Version ließ sich nicht bauen, und ihr better-sqlite3 weicht vom laufenden ab, also wurde die laufende Version mit ihrem Binding erneut installiert; das Relay läuft weiter. Die Ausgabe des Builds steht im **Update log**. Behebe, was sie nennt, und aktualisiere dann erneut |
| **Update** fehlt | Das Relay läuft aus einem git-Checkout, das Update wurde ausgeblendet, oder es ist noch keine neuere Version bekannt. Drück zuerst **Check for updates** |
| Nach dem Update zeigt ein Chat mit Claude oder Cursor `Installing the … SDK` | <kbd>Neu in 0.9.24</kbd> Das Relay lädt das Agent-SDK des neuen Release einmal. Die Nachricht läuft, wenn der Download fertig ist. Siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#agent-sdks) in der Fehlerbehebung |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/updates/">oar.sh/de/docs/updates/</a>. Änderungen hier werden überschrieben.</sub>
