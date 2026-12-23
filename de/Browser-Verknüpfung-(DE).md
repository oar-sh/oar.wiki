<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Browser-link) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Mit der Browser-Verknüpfung sehen sich Agents die Seiten an, an denen du in
deinem eigenen Chrome arbeitest. Die OAR-Browser-Erweiterung verknüpft ein
Chrome-Profil mit dem Relay auf demselben Rechner, du gibst darin einzelne
Tabs frei, und ein Agent untersucht sie mit der Aktion `browser` von
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#browser). Er sieht
nur die Tabs, die du freigibst, in dem Modus, den du jedem gibst, und erst,
nachdem du es auf einer Karte erlaubt hast.

Die Erweiterung ist ein eigenes Programm: Installiere sie in Chrome auf dem
Rechner, auf dem das Relay läuft. Diese Seite behandelt die Seite des Relays:
einen Browser verknüpfen, die Einstellung und die Karte, was Agents tun können
und was zu gekoppelten Relays hinübergeht.

Typische Anwendungen:

- **Ein Layoutfehler.** „Sieh dir die Checkout-Seite an, die ich freigegeben
  habe, und sag mir, warum der Button in einem schmalen Fenster umbricht.“
- **Eine fehlschlagende Anfrage.** „Prüfe die Konsole und das Netzwerk des
  freigegebenen Tabs, während ich das Formular absende.“

<a id="linking"></a>

## Einen Browser verknüpfen

1. Öffne **⚙️ Settings → Browser link** (Einstellungen → Browser-Verknüpfung)
   und tippe auf **Make a pairing code** (Kopplungscode erstellen). Der Code
   (`oarbc1_…`) gilt einmal, 10 Minuten lang; ein neuer Code ersetzt den
   letzten.
2. Trage in der Erweiterung die Relay-URL ein, die der Tab unter **Relay URL
   for the extension** (Relay-URL für die Erweiterung) zeigt
   (`http://127.0.0.1:<port>`, zum Beispiel `http://127.0.0.1:3333`), dazu den
   Code.
3. Die Erweiterung tauscht den Code gegen einen eigenen Key (`oarb1_…`) und
   verbindet sich. **Linked browsers** (Verknüpfte Browser) listet sie: ihre
   Bezeichnung, *Connected* oder *Not connected* (verbunden oder nicht
   verbunden), wann sie verknüpft und zuletzt gesehen wurde, ihre
   Erweiterungs-ID und die Tabs, die sie freigibt. **Revoke** (Widerrufen)
   entfernt die Verknüpfung und schließt ihre Verbindung.

<kbd>Neu in 0.9.44</kbd> Die Liste kennzeichnet auch ihre Einträge:

- **Ein ersetzter Eintrag**: Ein Eintrag, der nicht verbunden ist und zu dessen
  Browsernamen es eine spätere Kopplung gibt, zeigt *replaced* (ersetzt) mit
  dem Zeitpunkt dieser Kopplung, bis er widerrufen wird oder sich wieder
  verbindet.
- **Derselbe Name zweimal**: Zwei verbundene Browser mit demselben Namen, der
  Standard der Erweiterung ist „Chrome“, arbeiten beide, und keiner wird
  gekennzeichnet.
- **Der Hinweis**: Jeder Eintrag, der nicht ersetzt ist, sagt *Share from the
  copy with this ID. Another copy of the extension cannot reach agents.*

Das Manifest der Erweiterung hat einen festen Key, daher ist ihre ID in jedem
Ordner dieselbe. Eine Kopie mit einer anderen ID, eine, die geladen wurde,
bevor der Key hinzukam, oder eine mit bearbeitetem Manifest, ist für dieses
Relay ein anderer Browser, und ihre Freigaben erreichen es nie. All das wird
aus der Liste abgelesen; nichts wird zusätzlich gespeichert.

Verknüpfen und Verbindung laufen nur über Loopback: Die Erweiterung muss auf
dem Rechner des Relays laufen. Das Relay lehnt beides ab, wenn eine Anfrage
über einen Tunnel oder einen Proxy kam, auch über einen auf demselben Rechner.
Dieselbe Erweiterung erneut zu verknüpfen ersetzt ihre Verknüpfung und ihren
Key.

<a id="allow"></a>

## Die Einstellung und die Karte

Zweierlei muss Ja sagen, bevor ein Agent einen Browser erreicht:

- **Agents may use linked browsers** (Agents dürfen verknüpfte Browser
  nutzen), eine Einstellung des Relays unter **Settings → Browser link**,
  standardmäßig aus. Ist sie aus, antwortet jeder Aufruf
  `REMOTE_RELAY_BROWSER_DISABLED`, und <kbd>Neu in 0.9.41</kbd> kein Agent bekommt die
  [Tab-Ereignisse](#events).
- **Die Karte.** Der erste `browser`-Aufruf einer Konversation zeigt eine
  Karte mit der Op und dem Tab. **Allow once** (Einmal erlauben) gilt nur für
  diesen Aufruf. Nach **Allow for this session** (Für diese Session erlauben)
  fragen die späteren Aufrufe dieser Konversation nichts mehr, welche Op und
  welcher Tab auch immer, Debug-Ops eingeschlossen. **No** (Nein) ergibt
  `REMOTE_RELAY_BROWSER_DECLINED`. Die Karte erscheint in jedem
  [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29): *plan*, *ask*, *agent* und
  *autopilot*. Aufrufe, die kommen, während die Karte offen ist, warten auf
  sie: **Allow for this session** lässt sie durch, **No** lehnt sie ab, und
  nach **Allow once** fragt jeder auf einer eigenen Karte. Eine Op, die den
  Modus debug braucht, sagt auf der Karte, dass sie Code in der Seite
  ausführen und sie ändern kann.

`relay_tool` erreicht einen verknüpften Browser, wenn die Einstellung an ist,
auch wenn kein Relay gekoppelt ist und Agent-Sessions aus sind.
<kbd>Neu in 0.9.44</kbd> Jede Session hat `relay_tool`, bei jedem Provider außer
Claude Cloud (dessen Sandbox hat es nicht, wie bisher).
`list_relays` zeigt das Relay dann mit
`browser: { linked, connected, tabs }`, nur Anzahlen; `relay_info` zeigt
dasselbe.

<a id="modes"></a>

## Tabs und Modi

Die Erweiterung entscheidet, was freigegeben ist: Ein Tab ist freigegeben,
wenn du ihn dort freigibst, in einem von zwei Modi, und bleibt es, bis du die
Freigabe beendest, sie pausierst oder sie abläuft. Das Relay hält die
freigegebenen Tabs aus der letzten Meldung der Erweiterung fest: `tabId`,
`url`, `title`, `site`, `mode`, `paused` und `expiresAt`.

| Op | Modus, den der Tab braucht | Wofür |
|---|---|---|
| `status` | keiner | die Erweiterung und ihre Verknüpfung |
| `tabs` | keiner | die freigegebenen Tabs; das Relay beantwortet es selbst |
| `open` | keiner | dich bitten, einen Tab freizugeben (wartet bis zu 2 Minuten auf dich) |
| `dom` | look | die Elemente der Seite |
| `styles` | look | berechnete Stile |
| `layout` | look | Größen und Positionen |
| `scroll` | look | die Seite oder ein Element scrollen |
| `screenshot` | look | ein Bild des Tabs |
| `console` | look | die Konsolenmeldungen der Seite |
| `network` | look | die Anfragen der Seite |
| `eval` | debug | JavaScript in der Seite ausführen |
| `cdp` | debug | ein Befehl des Chrome DevTools Protocol |
| `emulate` | debug | ein Gerät, einen Viewport oder ein Media-Feature emulieren |
| `navigate` | debug | eine andere Adresse im Tab laden |
| `reload` | debug | den Tab neu laden |

Ein im Modus debug freigegebener Tab nimmt auch die Look-Ops an. Eine
Debug-Op in einem Tab, den die Erweiterung zuletzt im Modus look gemeldet hat,
lehnt das Relay selbst mit dem Code der Erweiterung `DEBUG_MODE_REQUIRED` ab,
und nichts geht an den Browser. Die Karte kommt zuerst: Das Relay prüft den
Modus nach deinem Erlauben, ein Tab, den du bei offener Karte auf debug
umstellst, zählt also. Was jede Op annimmt, steht in der eigenen Dokumentation
der Erweiterung.

Der genaue Aufruf, seine Zeitlimits und seine Fehlercodes stehen in der
[Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#browser).

<a id="screenshots"></a>

## Screenshots

Ein `screenshot` wird als Datei auf dem Relay gespeichert, dessen Agent
gefragt hat, und die Antwort trägt `image: { path, width, height, mime, bytes }`
statt des Bildes. Der Agent zeigt es mit einem Markdown-Bild dieses Pfads. Die
Dateien liegen in `<data folder>/browser-screenshots/<conversation>/`, nur für
den Benutzer des Relays lesbar (PNG, JPEG oder WebP, an ihren ersten Bytes
geprüft). Sie werden nach jeder neuen Datei und beim Start des Relays
aufgeräumt: Dateien älter als 14 Tage, dann die ältesten zuerst, solange alle
zusammen über 1 GB liegen.

<a id="paired"></a>

## Über Relays hinweg

Ein Agent auf Relay A kann einen Browser nutzen, der mit Relay B verknüpft ist:

- **Auf Relay B**, wo der Browser ist: Sein Besitzer hakt auf der Zeile von
  Relay A in [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#agents-may)
  (Einstellungen → Relays) **may use my linked browsers** (darf meine
  verknüpften Browser nutzen) an, standardmäßig aus und auch auf einer Zeile
  „Nur eingehend“ vorhanden, und hat **Agents may use linked browsers** an.
- **Auf Relay A**, wo der Agent läuft: Relay B ist in der Konversation
  [entsperrt](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#unlock) und hat die
  Berechtigung **Full** (Vollzugriff). Die Karte erscheint auf A, bei dir, wie
  für die eigenen Browser dieses Relays.

Relay B nimmt einen solchen Aufruf nur aus einer gültigen Kopplung an, mit
**Accept prompts from other relays' agents** (Prompts von Agents anderer
Relays annehmen) an, seiner Einstellung an und A erlaubt, und zeigt keine
eigene Karte. Ein Screenshot kommt als Daten zurück und wird auf A
gespeichert. Ohne **may use my linked browsers** für A lautet die Antwort
`REMOTE_RELAY_FORBIDDEN`; ein Relay mit einem älteren OAR antwortet
`REMOTE_RELAY_UNSUPPORTED`.

<a id="events"></a>

## Tab-Ereignisse

Ein Agent, der mit den Ereignissen `browser_tab_shared` und
`browser_tab_unshared` [beobachtet](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29),
wird geweckt, wenn du einen Tab freigibst oder eine Freigabe beendest. Die
Ereignisse kommen nur, wenn sie genannt sind, und brauchen keine Sessions. Ein
nicht mehr freigegebener Tab sagt, warum: `closed`, `paused`, `expired` oder
`disconnected`, ein Browser, der länger als 30 Sekunden fortbleibt.

<kbd>Neu in 0.9.41</kbd> Sie folgen **Agents may use linked browsers**, wie ein
`browser`-Aufruf, denn Adresse und Titel eines Tabs können so viel verraten wie
die Seite selbst. Eine eigene Karte brauchen sie nicht: Ein Abonnement, das nur
sie nennt, beobachtet keine Session.

- **Einstellung aus:** Ein Abonnement, das eines der beiden Ereignisse nennt,
  wird mit 403 `REMOTE_RELAY_BROWSER_DISABLED` abgelehnt, vor jeder Karte, und
  nichts wird gespeichert. Das gilt auch, wenn daneben andere Ereignisse
  genannt sind.
- **Später ausgeschaltet:** Ausschalten stoppt neue Tab-Ereignisse und verwirft
  die, die dieses Relay noch hält: solche, die in der 30-Sekunden-Bündelung,
  einem Digest oder Ruhezeiten warten oder auf den nächsten Abruf eines
  gekoppelten Relays. Wieder einschalten, bevor sie hinausgegangen wären, bringt
  keines davon zurück. Das Abonnement bleibt. Jedes Ereignis wird geprüft, wenn
  es geschieht, und noch einmal, wenn es hinausginge.
- **Schon unterwegs:** Ein Tab-Ereignis, das schon in eine Ereignisnachricht
  geschrieben ist, die in der Warteschlange des Agents wartet, kann den Agent
  nach dem Umschalten noch erreichen.
- **Wieder eingeschaltet:** Spätere Ereignisse kommen; die aus der Zeit, in der
  sie aus war, nicht.
- **Auf einem gekoppelten Relay:** Dessen eigene Einstellung muss an sein, und
  es muss diesem Relay erlauben, seine verknüpften Browser zu nutzen. Ohne die
  Einstellung lautet die Antwort `REMOTE_RELAY_BROWSER_DISABLED`, ohne die
  Erlaubnis `REMOTE_RELAY_FORBIDDEN`. Beides wird bei jedem Ereignis und vor
  jedem Abruf erneut geprüft. Die Prüfung erfasst nur Ereignisse, die noch auf
  dem Relay mit dem Browser liegen: Ein Ereignis, das das beobachtende Relay
  schon abgerufen hat, kann dort noch zugestellt werden, mit dessen eigener
  Bündelung, Digest oder Ruhezeiten. Die Einstellung des beobachtenden Relays
  betrifft dessen eigene Browser und ändert hier nichts.

Vor 0.9.41 erreichten die Tab-Ereignisse ein Abonnement, egal was die
Einstellung sagte.

<a id="log"></a>

## Was das Relay behält und protokolliert

Jeder Aufruf hinterlässt eine Zeile im Protokoll des Relays, das den Browser
hält, und ein Aufruf, der abgelehnt wurde, bevor er dort ankam (die
Einstellung, die Karte, das Ratenlimit, ein gesperrtes Relay), eine im
Protokoll des Relays, das ihn abgelehnt hat:

```text
[browser-link] <op> tab=<id> link=<id> conv=<8 characters> from=<relay> → ok|<code> <ms>ms
```

Sie enthält nie die Argumente der Op oder ihr Ergebnis. Vom Key der
Erweiterung behält das Relay nur einen Hash; siehe
[Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-link).

<a id="limits"></a>

## Grenzen

| Grenze | Wert |
|---|---|
| Ein Kopplungscode | einmal, 10 Minuten lang |
| Falsche Kopplungscodes oder Nachweise | 10 innerhalb einer Minute sperren Verknüpfen und neue Verbindungen für den Rest dieser Minute (429 `BROWSER_LINK_LOCKED` mit `Retry-After`); diese Sperre zählt nicht zu der des Relay-Tokens |
| `browser`-Aufrufe | zählen zu den 60 `relay_tool`-Aufrufen pro Minute einer Konversation |
| Eine Nachricht der Erweiterung | 48 MB; ein Screenshot von etwa 25 MB passt |
| Screenshots | 14 Tage, insgesamt 1 GB |

<details>
<summary>Das Protokoll in Kürze</summary>

Für alle, die eine Erweiterung bauen oder prüfen:

- **Koppeln:** `POST /api/browser-link/pair` mit `{ code, extensionId,
  userAgent?, label? }` und dem eigenen `Origin` der Erweiterung
  (`chrome-extension://<id>`, 32 Buchstaben von a bis p) antwortet
  `{ key, linkId, relay: { id, name } }`. Das Relay behält nur den SHA-256 des
  Keys.
- **Der Socket:** `GET /api/browser-link/socket` (ein WebSocket-Upgrade), nur
  vom `Origin` einer verknüpften Erweiterung. Innerhalb von 5 s: Das Relay
  sendet `challenge` mit einer Nonce, die Erweiterung antwortet `hello` mit
  einem HMAC-Nachweis darüber, gebildet mit dem Hash des Keys, und das Relay
  antwortet `welcome` mit seinem eigenen Nachweis über die Nonce der
  Erweiterung. Der Key selbst reist nach dem Koppeln nie mehr.
- **Frames nach `welcome`:** Die Erweiterung sendet `state` (ihre
  freigegebenen Tabs), `result`, `ping` (alle 20 s; das Relay antwortet
  `pong`) und `bye`; das Relay sendet `call` und `cancel`. Eine Verknüpfung
  ohne jeden Frame für 60 s ist tot.
- **Close-Codes:** 4400 Protokollfehler, 4401 nicht autorisiert (ein falscher
  Nachweis, oder die Verknüpfung wurde widerrufen), 4403 verboten (ein anderer
  Origin), 4409 ersetzt (ein lebender Socket pro Verknüpfung: ein neuer
  schließt den alten), 4429 gesperrt.
- **Über Relays hinweg:** Relay A sendet den Aufruf mit seinem Key an B
  (`POST /api/remote-browser/call`); B braucht `browserAccess` für A. Ein
  Relay, das solche Aufrufe annimmt, nennt `remoteRelays.browser: 1` in seiner
  Identität.

</details>

<a id="by-provider"></a>

## Nach Provider

Nichts unterscheidet sich: Jeder Provider, dessen Agents
[`relay_tool`](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29#by-provider) haben, kann
`browser` nutzen.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/browser-link/">oar.sh/de/docs/agents-together/browser-link/</a>. Änderungen hier werden überschrieben.</sub>
