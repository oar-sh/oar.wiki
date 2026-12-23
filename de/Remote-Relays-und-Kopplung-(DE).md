<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Betreibst du mehr als ein OAR-Relay, zum Beispiel eines auf deinem
Arbeitsrechner und eines auf einem Server, kannst du sie koppeln. Ein Agent in
jeder Konversation kann dann die Sessions des anderen Relays auflisten und
lesen, einer davon einen Prompt schicken, eine neue starten, auf die Antwort
warten und eine Rückfrage, die der andere Agent gestellt hat, zu dir
zurückbringen. Du entscheidest, welche Relays ein Agent anfassen darf und wie weit.

Die Agents nutzen dafür das Tool `relay_tool`. Seine Aktionen sind in der
[Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) beschrieben; diese Seite
handelt davon, was du einrichtest und was du siehst. Für Sessions auf
*demselben* Relay siehe [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29).

<a id="pairing"></a>

## Kopplung

1. Öffne [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) (Einstellungen → Relays).
2. Füge unter **Add a relay** (Relay hinzufügen) den Kopplungslink des anderen
   Relays ein: seine Webadresse mit `?token=`, wie **Copy pairing link**
   (Kopplungslink kopieren) auf jenem Relay sie liefert (siehe
   [Ein neues Relay-Token erzeugen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#rotate)). Seine einfache
   Webadresse funktioniert auch; dann fügst du im nächsten Schritt sein Token ein.
3. Lass **Also add this relay there** (Dieses Relay auch dort hinzufügen)
   angehakt, wenn das andere Relay auch dieses auflisten soll. Drück **Add** (Hinzufügen).

OAR prüft die Adresse mit dem `?token=`, das der eingefügte Link mitbringt.
Fehlt es oder nimmt das andere Relay es nicht an, erscheint ein Feld
**Token of the other relay** (Token des anderen Relays); füge dort das Token des
anderen Relays ein und drück erneut **Add**. Du kannst das Feld auch vorher mit
**Use a different token** (Anderes Token verwenden) öffnen. Das Token wird
einmal gesendet und nicht in der Seite behalten. <kbd>Neu in 0.9.27</kbd> Dieses Relay
sendet nie sein eigenes Token: Es behält nur dessen Hash.

Das Relay liest den Namen des anderen Relays von diesem selbst. Ist **Also add
this relay there** angehakt, stellt es sich danach mit seiner **Public
address** (Öffentliche Adresse) vor, damit die Kopplung in beide Richtungen
funktioniert. <kbd>Neu in 0.9.27</kbd> Die Vorstellung enthält kein Token: Mit 0.9.27
oder neuer auf beiden Relays bekommt jedes einen [eigenen Key](#keys); ein
älteres Relay wird gebeten, dieses von Hand hinzuzufügen. Die Statuszeile unter dem Formular sagt dir, wie es gelaufen ist,
zum Beispiel, dass das Relay hinzugefügt wurde und dieses ebenfalls hinzugefügt
hat, oder dass das Hinzufügen dort fehlgeschlagen ist und warum. Das Relay auf
der anderen Seite zeigt den Eintrag mit der Markierung **Paired automatically** (Automatisch gekoppelt). Jenes Relay behält den Eintrag auch,
wenn es die Adresse noch nicht erreichen kann.

<kbd>Neu in 0.9.45</kbd> Die ID eines gekoppelten Relays darf nicht leer, `self` oder
`this` sein: Eine Kopplung oder ein Key nur für eingehende Aufrufe, der eine
solche ID nennt, in beliebiger Schreibweise, wird abgelehnt.

<a id="identity"></a>

### Name und Adresse dieses Relays

Unter **Settings → Relays** zeigt der obere Teil des Tabs den Namen dieses
Relays und die Felder, die andere Relays brauchen:

- **Relay name** (Relay-Name) ist der Name, unter dem gekoppelte Relays dieses
  Relay kennen, und der Name der [installierten App](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#name).
  Ist er leer, wird der Hostname des Rechners verwendet. <kbd>Neu in 0.9.26</kbd> Er wird
  hier gesetzt, oben im Tab; vorher wurde er unter **General** (Allgemein)
  gesetzt, und der Tab Relays zeigte ihn nur an. Das leere Feld zeigt den
  Hostnamen, unter dem das Relay dann läuft, und eine Umbenennung auf einem
  anderen Gerät erscheint sofort in offenen Settings.
- **Public address** ist der Weg, auf dem andere Relays dieses erreichen: die
  Adresse, unter der du dieses Relay von einem anderen Gerät aus öffnest. Sie
  wird für **Also add this relay there** gebraucht. Ist sie leer, wenn du ein
  Relay hinzufügst, speichert OAR die Adresse der Seite, von der aus du
  koppelst, als öffentliche Adresse, außer diese Seite liegt auf einer
  Loopback-Adresse wie `localhost`; dann schlägt die Kopplung in Gegenrichtung
  fehl, bis du eine einträgst.
- **Accept prompts from other relays' agents** (Prompts von Agents anderer Relays annehmen) ist
  [unten](#inbound) beschrieben.

<a id="removing"></a>

### Eine Kopplung entfernen

**Remove** (Entfernen) in der Zeile eines Relays beendet die Seite dieses
Relays: Agents hier können nicht mehr auf jenem Relay arbeiten. Die andere
Seite macht es nicht rückgängig:

- Das andere Relay behält seinen eigenen Eintrag für dieses. Entferne ihn dort
  ebenfalls, um die Kopplung in beide Richtungen aufzuheben.
- <kbd>Neu in 0.9.27</kbd> Das andere Relay besitzt weiterhin den Key, den dieses Relay
  ihm gegeben hat. **Revoke key** (Key widerrufen) in seiner Zeile stoppt
  diesen Key, bis du ihn erneuerst oder bis jemand mit dem Kopplungslink
  dieses Relays es erneut hinzufügt. Nur das Relay zu entfernen *und* hier
  [ein neues Relay-Token zu erzeugen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#rotate), sperrt es
  endgültig aus. Ein Relay älter als 0.9.27 besitzt vielleicht noch ein Token
  dieses Relays aus einer früheren Kopplung; das neue Token macht auch dieses
  ungültig.

> [!WARNING]
> **Das Relay-Token ist die eigentliche Grenze**
>
> Wer das Token eines Relays besitzt, hat vollen Zugriff darauf. **Agents may**
> (Agents dürfen) und **Accept prompts from other relays' agents** begrenzen, was
> *Agents* über das Tool tun; sie begrenzen nicht, was jemand mit dem Token direkt tut. <kbd>Neu in 0.9.27</kbd>
> Der Key eines gekoppelten Relays reicht weniger weit: Er öffnet nur die Routen,
> über die Relays einander aufrufen.

<a id="keys"></a>

### Eigene Keys <kbd>Neu in 0.9.27</kbd>

Mit 0.9.27 oder neuer auf beiden Relays behalten gekoppelte Relays das
Relay-Token des anderen nicht mehr. Die Kopplung nutzt das Token aus dem Link
einmal: Jedes Relay schickt dem anderen einen Key, den es dafür erzeugt hat,
jeder Key wird unter der Adresse gegengeprüft, die das empfangende Relay
gespeichert hat, und das Token wird nur im Speicher gehalten, solange das
Hinzufügen läuft: Sobald der Key funktioniert, wird es nie in die Datenbank
geschrieben. Danach meldet sich jedes Relay mit seinem Key beim anderen an. Früher
gekoppelte Relays wechseln von selbst zu Keys, innerhalb etwa einer Minute,
nachdem beide aktualisiert sind, ohne dein Zutun.

- **Was ein Key öffnet.** Nur die Routen, über die Relays einander aufrufen:
  Identität und Status, Modelle, Verbrauch, die Einstellungen jedes Providers
  zum Lesen, Sessions (auflisten, lesen, Prompt senden, starten, stoppen,
  archivieren, die Einstellungen einer Session, die jenes Relay gestartet hat,
  die Ausgabe eines Hintergrund-Tasks), Rückfragen, Beobachtungen und das Lesen
  der Inbox. Kopplung, Änderungen an Einstellungen, Dateien, die Abrechnung einer Session und das
  Beantworten einer Karte oder Rückfrage über deren eigene Route antworten mit
  `403 REMOTE_RELAY_PEER_SCOPE`. Ein Key zählt nie als du. <kbd>Neu in 0.9.44</kbd>
  Deine Antworten aus der Inbox eines gekoppelten Relays kommen über die
  Antwort-Route des Relays herein, nach der Stufe seines Eintrags hier; siehe
  [Karten eines gekoppelten Relays](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#paired-answers).
- **Das Token eines Relays zu ersetzen** bricht keine Kopplung mit Keys. Nur
  Relays ohne Key brauchen den neuen Kopplungslink; der Dialog des Tokens
  listet sie auf.
- **Einseitig.** Mit ausgeschaltetem **Also add this relay there** hinzugefügt,
  wird das Token aus dem Link nur für das Hinzufügen genutzt und nie behalten.
  Das andere Relay gibt diesem einen Key und führt es als **Inbound only** (Nur
  eingehend): Es ruft dieses Relay nie auf, und sein **Remove** widerruft den
  Key sofort. Prompts von hier kommen dort verifiziert an, und seine Inbox,
  Rückfragen und Beobachtungen funktionieren. Schlägt ein Schritt fehl, wird
  nichts gespeichert, und das Formular sagt, warum; füge es erneut hinzu. Um es
  beidseitig zu machen, füge das Relay mit angehaktem Kästchen erneut hinzu,
  was **Re-pair** (Neu koppeln) öffnet, oder füge dieses Relay drüben hinzu;
  der Eintrag „nur eingehend“ wird zu einem normalen, ohne zweite Zeile.
- **Mit einem Relay älter als 0.9.27** gibt es keine Keys: Dieses Relay behält
  das Token jenes Relays, das dort alles öffnet, und seine Prompts kommen dort
  als *claimed* (nicht verifiziert) an (unten).
- **Renew key** (Key erneuern) schickt einen neuen Key, **Revoke key** macht
  ihn sofort ungültig, und auch seine früheren Prompts verlieren ihr Gewicht,
  bis du ihn erneuerst oder jenes Relay dieses über dessen Kopplungslink erneut
  hinzufügt. Keys erneuern sich alle 30 Tage von selbst.
- **Eine geänderte Identität wird festgehalten.** Sobald ein Relay einen Key
  hat oder dieses Relay einen Key von ihm hält, auch einseitig, sind seine
  Adresse und seine Relay-ID festgeschrieben. Antwortet ein anderes Relay unter
  seiner Adresse oder änderst du die Adresse, werden seine Keys widerrufen,
  nichts, was dieses Relay für es hält (den Key, den es diesem Relay gegeben
  hat, oder ein Token), wird dorthin geschickt, und nichts wird ausgegeben, bis
  du **Confirm** (Bestätigen) in seiner Zeile drückst, die dann **Identity
  changed** (Identität geändert) sagt. Setzt du die Adresse auf die zurück,
  unter der es den Key bekam, hebt das eine Sperre auf, die nur die
  Adressänderung gesetzt hat.

Jede Zeile sagt, wie sich das Relay anmeldet:

| Markierung | Bedeutung | Was zu tun ist |
|---|---|---|
| **Keyed** (Per Key gekoppelt) | Keys in beide Richtungen | Nichts |
| **Legacy token** (Altes Token) | Es ruft noch mit dem Token dieses Relays auf, oder sein Key ist noch nicht bestätigt | **Re-pair** |
| **Old version** (Alte Version) | Ein OAR vor 0.9.27 | Aktualisiere es, dann **Re-pair** |
| **One way** (Einseitig) | Mit ausgeschaltetem **Also add this relay there** hinzugefügt | **Re-pair**, um es beidseitig zu machen |
| **Inbound only** | Es hat dieses Relay einseitig hinzugefügt und meldet sich hier mit einem Key an, den dieses Relay ihm gegeben hat; dieses Relay ruft es nie auf | **Remove** widerruft seinen Key |
| **Re-add from link** (Über Link neu hinzufügen) | Es nimmt nicht mehr an, was dieses Relay besitzt: Sein Key wurde dort widerrufen, es führt dieses Relay nicht mehr, oder dieses Relay besitzt keinen | Füge seinen Kopplungslink unter **Add a relay** ein |

**Re-pair** ist ein Klick: wieder Keys in beide Richtungen. Besitzt dieses
Relay nichts mehr, das dort funktioniert, oder ist das andere Relay älter,
öffnet es **Add a relay** mit ausgefüllter Adresse: Füge den Kopplungslink ein,
und der Eintrag wird an Ort und Stelle aktualisiert.

<a id="origins"></a>

### Verifizierte und nicht verifizierte Prompts <kbd>Neu in 0.9.27</kbd>

Ein Prompt, eine neue Session, eine Rückfrage oder eine Beobachtung von einem
gekoppelten Relay nennt das Relay, dem sein Key gehört, unter dem Namen, den du
ihm hier gegeben hast. Was die Anfrage über ihr Relay sagt, wird nicht genutzt.

- **Nicht verifiziert.** Ein Relay ohne bestätigten Key hier (ein OAR vor 0.9.27 oder
  ein noch nicht bestätigter Key) erreicht seine Sessions hier weiterhin, und
  seine Prompts kommen an. Sie zeigen eine Markierung **claimed** an der Badge
  **↗ from …** (von …), der Agent liest „(unverified)“ in der ersten Zeile des
  Prompts, und sie öffnen nichts: kein Antwortrecht, kein Hop-Kontingent, keine
  Antwort zurück an die Session, die ihn gestartet hat, kein Unterdrücken von
  Push. Rückfragen und Beobachtungen von einem solchen Relay werden abgelehnt.
  Der sendende Agent erfährt, warum und was es behebt. Prompts, die vor 0.9.27
  gespeichert wurden, gelten ebenfalls als nicht verifiziert.
- **Abgelehnte Behauptungen.** Ein Key, der behauptet, ein anderes Relay zu
  sein, wird abgelehnt (`REMOTE_RELAY_ORIGIN_MISMATCH`), ebenso eine Anfrage
  mit irgendwelchen anderen Zugangsdaten, die behauptet, ein Relay zu sein,
  das einen Key hat (`REMOTE_RELAY_PEER_KEY_REQUIRED`). Jede Ablehnung wird
  protokolliert und in der Zeile jenes Relays gezählt, *N refused claims since
  start*, bis dieses Relay neu startet, und die erste pro Relay legt einen
  Hinweis in die Inbox.

Siehe auch [Gekoppelte Relays auf der Seite Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#paired-relays).

<a id="status"></a>

## Online oder offline

Jedes gekoppelte Relay zeigt einen Punkt und eine Zeile mit seinem Hostnamen,
seiner OAR-Version (sofern bekannt) und wann es zuletzt gesehen wurde, oder
*not reached yet* (noch nicht erreicht). Bei einem anderen Punkt als Online oder
Not checked yet (Noch nicht geprüft) steht der Grund unter dem Namen. Dieses Relay prüft jedes gekoppelte Relay einmal pro Minute.
**Check** (Prüfen) prüft eines sofort. **Open** (Öffnen) öffnet das Relay in einem neuen Tab.

| Punkt | Bedeutung |
|---|---|
| Online | Das Relay hat geantwortet. |
| Offline | Es war nicht erreichbar, oder ein Gateway davor meldet, dass es nicht läuft. |
| Token not accepted (Token nicht akzeptiert) | Es hat geantwortet, aber das dafür gespeicherte Token oder den Key abgelehnt. <kbd>Neu in 0.9.27</kbd> Die Zeile unter dem Namen sagt, was davon: *Rejected the key it gave this relay (401)* oder *Rejected the token (401)*. |
| Error (Fehler) | Etwas anderes ist schiefgegangen; die Zeile unter dem Namen sagt, was. |
| Not checked yet | Noch keine Prüfung ist abgeschlossen. |

<a id="unlock"></a>

## Ein Relay per Erwähnung freischalten

Agents sehen immer, welche Relays gekoppelt sind. Aber ein gekoppeltes Relay
ist in einer Konversation *gesperrt*, bis du es öffnest, damit ein Agent nicht
in ein Relay hineingreift, das du nicht gemeint hast. Zwei Dinge öffnen es:

- **Du erwähnst es** in einer deiner Nachrichten. Tippe `@` und wähl das Relay
  aus der [Liste](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#mentions), oder schreib seinen Namen oder seinen Hostnamen. Ein Hostname, der eine
  IP-Adresse oder `localhost` ist, zählt nie, und ein Relay, dessen Name eine
  Adresse ist, zählt nur mit vorangestelltem `@`.
- **Ein Agent auf jenem Relay schreibt in die Konversation.** Das Relay ist
  dann für die Konversation offen, im Rahmen dessen, was **Agents may** erlaubt,
  damit der gefragte Agent antworten, zurückfragen oder später berichten kann.

Einmal freigeschaltet, bleibt ein Relay für den Rest der Konversation offen.
Ein Prompt von einem Agent schaltet nie ein *anderes* Relay frei. Ein
gesperrtes Relay lehnt alles ab außer dem Auflisten der Relays; der Agent wird
angewiesen, dich zu bitten, es zu erwähnen. Dieses Relay selbst braucht keine
Erwähnung.

<a id="agents-may"></a>

## Was Agents dürfen

Jedes gekoppelte Relay hat in seiner Zeile ein Menü **Agents may**. Neue
Kopplungen beginnen mit **Full** (Vollzugriff).

| Stufe | Was ein Agent auf jenem Relay tun kann |
|---|---|
| **Read only** (Nur lesen) | Schauen: Sessions auflisten und lesen, die Ausgabe eines Hintergrundbefehls lesen, die Provider sehen und was von den Plänen übrig ist, auf eine Antwort warten, Sessions beobachten. |
| **Read and prompt** (Lesen und Prompts senden) | Alles oben Genannte, und einer bestehenden Session einen Prompt schicken. |
| **Full** | Alles oben Genannte, und Sessions starten, <kbd>Neu in 0.9.16</kbd> ihre Einstellungen ändern, Turns stoppen und archivieren. <kbd>Neu in 0.9.27</kbd> Kein Agent beantwortet eine Rückfrage auf einem anderen Relay: Das tust nur du, dort angemeldet. |

Die Referenz listet die [Aktionen pro Stufe](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#agents-may).

<kbd>Neu in 0.9.45</kbd> **Deine Stufe gilt auch für die Aufrufe jenes Relays hier.**
Dieses Relay hält die Aufrufe eines gekoppelten Relays an seine
[Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#paired) und
[Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) auf seine eigene Stufe unter **Agents may** für
jenes Relay, egal was das aufrufende Relay erlaubt: *Read only* für das Lesen
und `step_result`, *Read and prompt* für `update_slice`, `propose_rule`, das
Ergebnis einer Commit-Prüfung, `run_pipeline` und `control_run`, *Full* für
`update_project` und `update_pipeline`. Unter dieser Stufe lautet die Antwort
`REMOTE_RELAY_FORBIDDEN`, mit der Berechtigung und der nötigen Stufe, und
nichts wird gelesen oder geändert. Eine Kopplung, die hier auf *Read only*
oder *Read and prompt* steht, lehnt also jetzt Projektänderungen jenes Relays
ab, die 0.9.44 durchgelassen hat; heb sie an, wo seine Agents sie brauchen.

<kbd>Neu in 0.9.39</kbd> **may use my linked browsers** (darf meine verknüpften
Browser nutzen) auf der Zeile eines Relays, standardmäßig aus und auch auf
einer Zeile „Nur eingehend“, lässt die Agents dieses Relays die mit diesem
Relay verknüpften Browser nutzen, solange hier **Agents may use linked
browsers** (Agents dürfen verknüpfte Browser nutzen) an ist. Ihr eigener
Benutzer erlaubt dort trotzdem jede Konversation auf einer Karte, und sie
brauchen dieses Relay entsperrt mit **Full**. Siehe
[Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#paired).

<a id="inbound"></a>

### Accept prompts from other relays' agents (Prompts von Agents anderer Relays annehmen)

Dieser Schalter sitzt auf diesem Relay und entscheidet, was Agents von
*anderen* Relays hier dürfen. Standardmäßig ist er an. Schaltest du ihn aus,
können deren Agents hier weiterhin Sessions und die Ausgabe von
Hintergrundbefehlen auflisten und lesen, auf Antworten warten und die Provider
und den Plan-Verbrauch dieses Relays sehen. Alles, was etwas ändert, wird abgelehnt: Prompts senden,
Sessions starten, Rückfragen beantworten, Turns stoppen, archivieren und aus
dem Archiv holen und hier Sessions beobachten. Die Ablehnung, die sie bekommen,
lautet: *This relay does not accept prompts from other relays' agents* (Dieses
Relay nimmt keine Prompts von Agents anderer Relays an).

Der Schalter betrifft nur Agents anderer Relays. Für Agents dieses Relays, die
an Sessions hier arbeiten, gilt die Einstellung **Agents may start and use
sessions on this relay** (Agents dürfen auf diesem Relay Sessions starten und nutzen), nicht dieser Schalter.

Es ist eine eigene Entscheidung, getrennt von **Agents may**: Jene begrenzt
deine Agents auf einem anderen Relay, diese begrenzt deren Agents auf deinem.

<a id="limits"></a>

## Grenzen, die dich schützen

- **Zwei Relays, nicht drei.** Ein Prompt, der schon zwei Relays überquert hat,
  wird nicht an ein drittes weitergegeben, außer du hast dieses Relay selbst
  mit einer Erwähnung freigeschaltet. Dem Relay, von dem der Prompt kam, kann
  immer geantwortet werden. Lesen und Warten sind nie so begrenzt. <kbd>Neu in 0.9.26</kbd>
  Eine Session, die ein Agent auf einem gekoppelten Relay gestartet hat, kann
  immer an die Session senden, die sie gestartet hat, auch wenn ihr Turn
  zusätzlich auf Prompts von Sessions ihres eigenen Relays reagiert. So kommt
  ihr Bericht auf demselben Weg zurück wie ihre Arbeit. Eine andere Session
  auf diesem Relay, ein drittes Relay und eine neue Session bleiben an die
  Grenze gebunden.
- **Der Schleifenschutz.** Hat der Agent einer Konversation 30 Prompts an
  andere Agents gesendet, ohne dass dazwischen eine Nachricht von dir kam,
  fragt der nächste dich auf einer Karte, in jedem Relay-Modus. Einen Prompt
  senden, eine Session starten und eine Rückfrage beantworten zählt jeweils,
  ebenso bei Sessions auf diesem Relay. **Allow** (Erlauben) startet die
  Zählung neu. <kbd>Neu in 0.9.28</kbd> Die Zahl ist die Einstellung **Loop guard**
  (Schleifenschutz), und die Karte bietet auch **Allow for this session** (Für
  diese Session erlauben). Eine Session, die ein Agent gestartet hat, darf an
  die Session, die sie gestartet hat, berichten, ohne zu zählen. Siehe [Der
  Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard).
- **Freigabe in *ask* und *plan*.** In diesen [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools) fragt jede Aktion, die
  auf einem anderen Relay etwas ändert, dich zuerst auf einer [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals):
  Prompt schicken, Session starten, Rückfrage beantworten, stoppen und archivieren.
- **Der Agent auf der anderen Seite erfährt es.** Der Prompt, den er empfängt,
  beginnt mit einer Zeile, die sagt, dass ein anderer Agent mit ihm spricht,
  und das sendende Relay und die Session nennt.
- **Deine Konten bleiben, wo sie sind.** Eine Session, die auf einem anderen
  Relay gestartet wird, nutzt die Provider-Konten jenes Relays, nicht deine hier.

<a id="what-you-see"></a>

## Was du siehst

Auf dem Relay, das den Prompt eines Agents *empfängt*:

- **↗ from …** an der Nachricht: eine Badge, die das sendende Relay,
  seine Session und das Modell des Agents nennt. Sie verlinkt zurück zur
  Ausgangssession.
- <kbd>Neu in 0.9.21</kbd> Ein **ⓘ** in der Zeile der Session in der [Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#info),
  dessen Menü *Started by an agent on relay “name”* (Von einem Agent auf Relay
  „name“ gestartet) zeigt und die Session des Agents dort öffnet. Vor 0.9.21
  zeigte die Zeile **↗ name**.
- **Keine [Benachrichtigung „Antwort bereit“](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events)** für einen Turn, den ein Agent gestartet hat. Der Agent, der
  auf die Antwort wartet, berichtet seinem Nutzer selbst. Benachrichtigungen zu
  Rückfragen kommen weiterhin an.

Auf dem Relay, auf dem der Agent *läuft*, erscheint der Aufruf als
Aktivitätszeile mit einem 🛰️, und eine Rückfrage des entfernten Agents kommt
als Karte in deiner Konversation an. Längere Wartezeiten stellt **Longest wait
per tool call** (Längste Wartezeit pro Tool-Aufruf) unter
[Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#waiting) ein; dieser
Regler gilt auch für gekoppelte Relays.

<kbd>Neu in 0.9.20</kbd> Dieses Relay prüft außerdem etwa alle 20 Sekunden die
[Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox) jedes gekoppelten Relays, auch
wenn kein Browser offen ist. Das Badge **Inbox** (Posteingang) folgt den Karten
dort dann innerhalb von etwa 20 Sekunden, die Freigabekarte eines gekoppelten
Relays sagt, [worum es geht](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#paired-approvals),
und eine Karte, auf die dort ein Turn wartet, kann [deine Geräte benachrichtigen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#paired-relays),
einmal, auch wenn jenes Relay keine Benachrichtigungen eingerichtet hat.

Ein Agent kann auch darum bitten, geweckt zu werden, wenn in Sessions auf
einem gekoppelten Relay etwas passiert. Das heißt [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29);
die Seite des Tools steht in der
[Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#watching).

<a id="addresses"></a>

## Adressen und Tokens

- Entfernte Adressen müssen `https://` verwenden. Eine Adresse, die ohne Schema
  eingefügt wird, wird als `https://` gelesen. Ein eingefügter Link zum
  Web-Client funktioniert; OAR kürzt ihn auf die Basisadresse des Relays.
- Einfaches `http://` wird nur für Loopback-Adressen (zum Beispiel eine
  SSH-Portweiterleitung) und private Netzbereiche akzeptiert: `10.x.x.x`, `172.16.x.x` bis
  `172.31.x.x`, `192.168.x.x`, `100.64.x.x` bis `100.127.x.x` und der IPv6-Bereich
  `fc00::/7`. Ein so erreichtes Relay ist mit einer Warnung markiert. Bei einem
  privaten Bereich sagt sie, dass das Token unverschlüsselt durch dein Netz geht.
- Ein `?token=` in einem eingefügten Link wird für die Kopplung verwendet und
  nicht als Teil der gespeicherten Adresse behalten.
- <kbd>Neu in 0.9.27</kbd> Der Key des anderen Relays, oder das Token eines Relays älter
  als 0.9.27, wird auf diesem Relay gespeichert. Er erscheint nie in der Liste
  in den Einstellungen oder in der Webseite. Das Tool gibt einem Agent nie einen
  Key oder ein Token: Seine Aufrufe
  gehen über dieses Relay, das es hinzufügt. Ein Agent läuft allerdings als
  Benutzer des Relays und könnte lesen, was auf der Festplatte gespeichert ist: siehe
  [Geheimnisse](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29#secrets).

<a id="troubleshooting"></a>

## Wenn es nicht funktioniert

| Was passiert | Warum, und was zu tun ist |
|---|---|
| Der Agent sagt, das Relay sei gesperrt (`REMOTE_RELAY_LOCKED`) | Du hast es in dieser Konversation nicht erwähnt. Tippe `@` und wähl das Relay. |
| Die Zeile zeigt **Offline** (oder der Agent bekommt `REMOTE_RELAY_OFFLINE`) | Das andere Relay läuft nicht oder ist unter der gespeicherten Adresse nicht erreichbar. Drück **Check**, sobald es wieder da ist. |
| **Token not accepted** (oder `REMOTE_RELAY_UNAUTHORIZED`) | Das Token des anderen Relays hat sich geändert, oder es nimmt den Key nicht mehr an, den es diesem Relay gegeben hat. Füge seinen Kopplungslink unter **Add a relay** ein; die bestehende Zeile wird aktualisiert. |
| Die Zeile sagt **Re-add from link**, oder der Agent bekommt *Relay "…" refused this call … Ask the person to re-add relay "…" from its link* | <kbd>Neu in 0.9.27</kbd> Das andere Relay lehnt dieses ab, weil ihm ein Key fehlt, den es annimmt (`REMOTE_RELAY_PEER_KEY_REQUIRED`): ein zurückgespieltes Backup, der Key dort widerrufen oder der Eintrag dort entfernt. Füge seinen Kopplungslink unter **Add a relay** ein; Keys folgen in beide Richtungen, auch nach einem **Revoke key** dort. Oder drück auf dem anderen Relay **Renew key** in der Zeile dieses Relays; das schickt ihm einen neuen Key. |
| Nach der Rückkehr zu 0.9.26 oder älter zeigen gekoppelte Relays *unauthorized* (nicht autorisiert) | <kbd>Neu in 0.9.27</kbd> Diese Version kann keine Keys nutzen. Entferne jedes gekoppelte Relay unter **Settings → Relays**, bevor du zurückgehst, und kopple danach neu. Siehe [Zurück zu 0.9.26](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-26). |
| Ein Prompt zeigt **claimed**, oder der sendende Agent bekam *Arrived unverified: …* | <kbd>Neu in 0.9.27</kbd> Jenes Relay hat hier keinen bestätigten Key. Aktualisiere beide Relays auf 0.9.27 oder neuer und nutze **Re-pair**. Siehe [Verifizierte und nicht verifizierte Prompts](#origins). |
| `REMOTE_RELAY_ORIGIN_MISMATCH` im Log oder in einer Antwort | <kbd>Neu in 0.9.27</kbd> Der Key eines gekoppelten Relays hat behauptet, ein anderes Relay zu sein, und wurde abgelehnt. Ein ehrliches OAR tut das nie: Prüf, was dort läuft, und nutze im Zweifel **Revoke key** in seiner Zeile. |
| `REMOTE_RELAY_PEER_SCOPE` | <kbd>Neu in 0.9.27</kbd> Der Key eines gekoppelten Relays wurde auf einer Route außerhalb der Relay-Routen genutzt, etwa Einstellungen, Dateien oder die eigene Antwort-Route einer Karte. Das ist so gewollt; erledige es auf dem Relay selbst. |
| Einseitiges Hinzufügen sagt *Nothing was saved here* | <kbd>Neu in 0.9.27</kbd> Der Key-Austausch ist auf halbem Weg gescheitert (das andere Relay ging offline, ein Proxy hat geantwortet, oder es hat das Token aus dem Link abgelehnt). Nichts wurde gespeichert. Drück erneut **Add**. |
| Beim Hinzufügen heißt es, das andere Relay habe das Token nicht akzeptiert | Füge sein Token in **Token of the other relay** ein und drück erneut **Add**. |
| Das Hinzufügen hat geklappt, aber „adding this relay there failed“ | Oft ist **Public address** leer, oder das andere Relay läuft mit einem älteren OAR. Füge dieses Relay auf der anderen Seite von Hand hinzu. <kbd>Neu in 0.9.27</kbd> Ein Relay älter als 0.9.27 bekommt von diesem kein Token: Füge dieses Relay dort mit dem Kopplungslink dieses Relays hinzu. |
| Das andere Relay läuft mit einem älteren OAR | Ein Relay aus der Zeit vor der Kopplung lässt sich von hier aus trotzdem hinzufügen, und seine Zeile zeigt seine OAR-Version, aber es kann nicht zurückkoppeln. Manche Aktionen, etwa Plan-Verbrauch und Sessions beobachten, brauchen ein neueres Relay und sagen das. |
| Agents auf dem anderen Relay können hier keine Prompts senden (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** ist auf diesem Relay aus. |
| Ein Agent wird mit `REMOTE_RELAY_HOP_LIMIT` abgelehnt | Der Prompt, an dem er arbeitet, kam von einem anderen Relay und würde zu einem dritten weiterreisen. Erwähne dieses dritte Relay selbst, um es zu erlauben. <kbd>Neu in 0.9.26</kbd> Eine Session, die von einem gekoppelten Relay aus gestartet wurde, wird nicht mehr abgelehnt, wenn sie an die Session berichtet, die sie gestartet hat; ihr eigenes Relay braucht dafür 0.9.26. |
| Diese Adresse ist dieses Relay | Du hast die eigene Adresse dieses Relays eingefügt. Füge die Adresse eines anderen Relays ein. |

Alle Fehlercodes stehen unter
[Fehler](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#errors).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/remote-relays/">oar.sh/de/docs/agents-together/remote-relays/</a>. Änderungen hier werden überschrieben.</sub>
