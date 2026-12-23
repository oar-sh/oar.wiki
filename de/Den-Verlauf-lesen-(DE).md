<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Reading-the-transcript) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%AA%AD%E3%82%80-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%98%85%E8%AF%BB%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BD%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Verlauf ist der scrollende Teil einer Konversation: alles, was du und der
Agent gesagt habt, der Reihe nach. Diese Seite beschreibt, wie er aufgebaut ist
und wie du dich darin bewegst, wenn er lang ist: Scrollen, Suche, angepinnte
Nachrichten und Links, die eine Konversation öffnen.

<a id="layout"></a>

## Was der Verlauf zeigt

Die Zeilen laufen von der ältesten geladenen Nachricht oben bis zur neuesten
unten.

- **Deine Nachrichten** sind mit **You** (Du) beschriftet.
- **Antworten** tragen keinen Namen. Ihre Beschriftung zeigt das Modell, den
  Reasoning-Effort, wenn es einen gibt, den Relay-Modus und die Uhrzeit (siehe
  [Beschriftungen](#labels)).
- **Tool-Aktivität, Überlegungen und [Subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29)** stehen in der Antwort, zu der
  sie gehören. Siehe [Während ein Turn läuft](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29).
- **Ereigniszeilen** sind die kompakten Zeilen mit der Marke **relay event**
  (Relay-Ereignis). Siehe
  [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#rows).
- **Agent-Notizen** aus anderen Sessions werden in eine Zeile eingeklappt; die
  Antwort darauf erscheint wie üblich. Siehe [Agent-Notizen](https://github.com/oar-sh/oar/wiki/Nachrichten-zwischen-Agents-%28DE%29#fold).
- **Tagestrenner** sind eine Linie über die volle Breite mit dem Datum, oben im
  Verlauf und erneut jedes Mal, wenn der lokale Tag wechselt. Die Beschriftung
  lautet `Today`, `Yesterday`, dann ein Datum wie `Mon, 18 Aug`, bei früheren
  Jahren mit Jahreszahl.
- **Eine Kompaktierungsmarke** ist eine Linie über die volle Breite, wo eine
  Session von Claude oder DeepSeek ihren Kontext kompaktiert hat, z. B.
  `Context compacted · 410k → 38k tokens`. Ist die Größe danach nicht bekannt,
  lautet sie `Context compacted · was 410k tokens`. Während die Kompaktierung
  läuft, lautet sie `Compacting context…`. Siehe
  [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29).

Tagestrenner und Kompaktierungsmarken erscheinen außerdem als kleine Punkte
neben der Scrollleiste, an ihrer Stelle in der Konversation. Fahr mit der Maus
über einen Punkt, um seine Beschriftung zu sehen. Die Punkte decken die
geladenen Nachrichten ab; eine Konversation ohne beide Arten von Linien hat
keine. <kbd>Neu in 0.9.35</kbd> Jede Nachricht, die du geschickt hast,
bekommt dort ebenfalls einen dunkelgrünen Punkt; fährst du mit der Maus
darüber, siehst du, wie die Nachricht beginnt, und dicht beieinander liegende
Nachrichten teilen sich einen Punkt. Die Punkte wandern mit, während eine
Antwort geschrieben wird, nicht erst, wenn der Turn endet.

<a id="older"></a>

### Ältere Nachrichten

Eine Konversation öffnet mit ihren neuesten 20 Nachrichten. Scrollst du nach
oben, laden die nächsten 20 älteren von selbst, kurz bevor du oben ankommst,
und die Ansicht bleibt bei der Nachricht, die du gerade gelesen hast. Ein
Button **Load older messages** (Ältere Nachrichten laden) oben tut dasselbe,
wenn du ihn klickst.

<kbd>Neu in 0.9.12</kbd> Das Relay liest nur die Seite aus seiner Datenbank, nach der du
fragst, deshalb dauern das Öffnen einer Konversation und das Zurückblättern in
einer Konversation mit ein paar tausend Nachrichten so lange wie in einer
kurzen.

<a id="scrolling"></a>

## Scrollen

<kbd>Neu in 0.9.11</kbd> Der Verlauf bewegt sich nur in zwei Fällen von selbst: solange
du an seinem Ende bist und direkt nachdem du selbst eine Nachricht gesendet
hast. Überall sonst bleibt er genau dort, wo du liest, egal was darunter
eintrifft: eine Antwort, ein Relay-Ereignis, die Notiz eines anderen Agents,
eine Rückfrage, eine Freigabe oder ein Plan-Board. Der
[Button **⌄**](#jump) sagt dir, dass etwas angekommen ist.

**Jump to the end when I send a message** (Beim Senden ans Ende springen) in
[**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen →
Allgemein) bestimmt den zweiten Fall. Es ist standardmäßig an und wird im
Browser gespeichert. Ausgeschaltet lässt dich auch deine eigene Nachricht, wo
du bist.

<a id="jump"></a>

### Zur neuesten Nachricht springen <kbd>Neu in 0.9.10</kbd>

Ein runder Button **⌄** wird über dem Eingabebereich eingeblendet, sobald du
etwa einen Bildschirm über dem Ende bist oder sobald unter dir etwas Neues
eintrifft. Ist er einmal sichtbar, bleibt er, bis du wieder am Ende bist.

| Der Button | Bedeutet |
|---|---|
| Schlicht | Du bist weit vom Ende entfernt; seit du weggescrollt hast, ist nichts Neues angekommen. |
| Blau mit einer Zahl | <kbd>Neu in 0.9.11</kbd> So viele Zeilen sind unten angekommen, seit du weggescrollt hast, bis `99+`. Die Notiz eines Agents und die Antwort darauf zählen als zwei Zeilen. |
| Blau mit einem Punkt | <kbd>Neu in 0.9.11</kbd> Eine Antwort darunter wird noch geschrieben, es gibt also noch keine neue Zeile zum Zählen. |
| Bernsteinfarben mit **?** | <kbd>Neu in 0.9.11</kbd> Eine Rückfrage oder eine Freigabe darunter wartet auf deine Antwort. |

Screenreader sagen den Button als *Jump to the latest message* an, mit der
Zahl, wenn es eine gibt, und lesen *New messages below.* oder *A question is
waiting for your answer below.* vor, wenn sich das ändert.

- Ein Klick scrollt ans Ende, sanft, wenn du bis zu drei Bildschirme entfernt
  bist, und sofort, wenn du weiter weg bist (und sofort, wenn dein System
  reduzierte Bewegung verlangt). Der Verlauf folgt dann wieder neuen Zeilen.
- Bist du über ein Suchergebnis oder einen Pin zu einer alten Nachricht
  gekommen, sind die neuesten Nachrichten noch nicht geladen. Der Button lädt
  dann zuerst das Ende der Konversation. Siehe [Weit oben lesen](#far-up).
- Ein Klick schaltet außerdem einen verfolgten Abschnitt einer laufenden
  Antwort ab (siehe
  [Einem Abschnitt folgen](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#follow)).

<a id="position"></a>

### Neu laden, wechseln, drehen

<kbd>Neu in 0.9.12</kbd> Der Browser merkt sich pro Konversation die Nachricht, die du
gelesen hast, oder dass du am Ende warst.

- **Zurückwechseln** zu einer Konversation, die du in diesem Tab angesehen
  hast, zeichnet sie sofort so, wie du sie verlassen hast: bei derselben
  Nachricht, mit den älteren Nachrichten, die du geladen hattest, und mit dem,
  was inzwischen geschrieben wurde. Die frische Kopie des Relays wird
  eingemischt, wenn sie ankommt. Am Ende öffnet sie am Ende. Die Seite behält
  das für die letzten acht Konversationen, bis zu **Messages kept per
  conversation for switching back** (Pro Konversation behaltene Nachrichten
  fürs Zurückwechseln) rund um deine Stelle (standardmäßig 200). Siehe
  [Settings (Einstellungen)](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general).
- **Neu laden** bringt die letzte Konversation zurück, die du offen hattest,
  geöffnet bei der Nachricht, die du gelesen hast, mit den Nachrichten darum
  herum. Der Rest lädt, während du scrollst, nach oben oder unten.
- **Das Drehen eines Handys**, das Öffnen der Tastatur oder das Ändern der
  Fenstergröße hält die Nachricht, die du gelesen hast, an ihrem Platz und
  lässt dich am Ende, wenn du dort warst.

<kbd>Neu in 0.9.11</kbd> Der Text, den du liest, behält seinen Platz auch, wenn die
Antwort, in deren Mitte du bist, fertig wird, und wenn die Konversation neu
lädt. <kbd>Neu in 0.9.12</kbd> Bilder über deiner Stelle, die spät laden, schieben sie
nicht mehr nach unten, auch in einem Browser ohne Scroll-Anchoring wie Safari.
Der Verlauf hält deine Stelle, während sie laden, und lässt los, sobald du
scrollst.

<a id="far-up"></a>

### Weit oben lesen <kbd>Neu in 0.9.12</kbd>

Eine Konversation, die bei einem Pin, bei einem Suchergebnis oder nach einem
Neuladen an der Stelle geöffnet wurde, an der du gelesen hast, zeigt die
Nachrichten um diese Stelle, nicht die am Ende. Während du dort liest:

- Eine Nachricht oder Antwort, die ankommt, wird nicht unter das Geladene
  gesetzt. Sie wartet, und der [Button **⌄**](#jump) zählt sie.
- Scrollen nach unten lädt jede Nachricht dazwischen, der Reihe nach, und
  danach die wartenden. Eine Antwort, die noch geschrieben wird, erscheint,
  sobald du dort bist.
- **⌄** lädt das Ende und bringt dich dorthin.
- Eine Nachricht, die du von dort sendest, lädt das Ende und bringt dich zu
  ihr, wo deine Nachricht, ihre Antwort und alles dazwischen erscheinen. Das
  geschieht auch, wenn **Jump to the end when I send a message** aus ist.

Die Ansicht wird beim Aktualisieren der Seite nicht durch die neuesten
Nachrichten ersetzt, bis du auf einem dieser Wege das Ende erreichst.

<a id="search"></a>

## Suche

**🔍 Search messages** (Nachrichten durchsuchen) im Header der Konversation
(<kbd>Neu in 0.9.21</kbd> im **︙**-Menü, wenn der Header keinen Platz für ihn hat)
öffnet eine Suche über den Text der Nachrichten. <kbd>Neu in 0.9.44</kbd> Zwei Tabs
über ihrem Feld wählen, was sie umfasst:

- **This conversation** (Diese Konversation): die Konversation, die offen ist.
- **Whole relay** (Ganzes Relay): alle deine Konversationen, archivierte
  eingeschlossen.

Dieser Browser merkt sich den Tab, den du zuletzt benutzt hast. Ist keine
Konversation offen, umfasst die Suche das ganze Relay. Vor 0.9.44 umfasste
die Suche immer alle Konversationen, und eine Suche innerhalb einer einzelnen
gab es nicht.

- Tippe mindestens 2 Zeichen. Ergebnisse erscheinen nach einer kurzen Pause
  oder sofort mit Enter. Bis dahin sagt das Feld *Type at least 2 characters
  to search message history.*
- Die Suche liest den Text der Nachrichten, nicht die Titel der Konversationen.
  Gelöschte Konversationen werden nicht durchsucht. Was du tippen kannst,
  steht [weiter unten](#search-words).
- Die besten Treffer kommen zuerst; <kbd>Neu in 0.9.44</kbd> unter gleich guten kommt
  die neueste Nachricht zuerst.
- Jedes Ergebnis zeigt den Titel der Konversation, die Rolle (`user` oder
  `assistant`), die Uhrzeit und einen Ausschnitt mit markierten Fundwörtern.
  Ergebnisse laden 40 auf einmal; scroll die Liste für mehr.
- Ein Klick schließt die Suche, öffnet die Konversation um die Nachricht herum
  und scrollt mit einer kurzen Hervorhebung zu ihr. Eine Nachricht in einem
  eingeklappten Austausch zwischen Agents öffnet zuerst die Zeile.
- Escape oder der Schließen-Button blendet die Suche aus und behält deine
  Anfrage und die Ergebnisse für das nächste Öffnen. Der Leeren-Button
  entfernt sie.
- <kbd>Neu in 0.9.44</kbd> Eine neue Suche wartet nicht mehr auf eine, die noch läuft,
  und die Suche ist auf einem großen Relay schneller.
- <kbd>Neu in 0.9.44</kbd> Die Suche bleibt offen, wenn sich die Seite neu verbindet:
  Sie behält, was du getippt hast, und sucht erneut. Vorher schloss ein
  Neuverbinden sie und verwarf deinen Text. Ein Feld, das du leerst, zeigt
  wieder den Hinweis, nicht die letzten Ergebnisse.

<a id="search-words"></a>

### Wörter und Wortfolgen

Jedes Wort, das du tippst, muss in einer Nachricht vorkommen, an beliebiger
Stelle und in beliebiger Reihenfolge. Bis zu 12 Wörter zählen.

- <kbd>Neu in 0.9.44</kbd> Text in doppelten Anführungszeichen ist eine genaue
  Wortfolge: diese Wörter nebeneinander, in dieser Reihenfolge, etwa
  `"target language"`. Wörter und Wortfolgen lassen sich mischen:
  `German "target language"`.
- Ein ODER gibt es nicht: Um eines von zwei Wörtern zu finden, suche nach dem
  einen, dann nach dem anderen. <kbd>Neu in 0.9.44</kbd> `OR`, `NOT` und `NEAR` sind
  gewöhnliche Wörter.
- Ein Wort passt auf den Anfang eines Wortes: `deploy` findet *deployment*,
  und `lang` findet *language*, aber nicht *metalanguage*. <kbd>Neu in 0.9.44</kbd> Die
  Wörter einer Wortfolge sind ganze Wörter, außer dem letzten, solange das
  schließende Anführungszeichen noch fehlt: Dieses passt auf den Anfang eines
  Wortes.
- Groß- und Kleinschreibung, Umlaute und Akzente spielen keine Rolle: `schon`
  findet auch *schön*. <kbd>Neu in 0.9.44</kbd> Satzzeichen zwischen den Wörtern einer
  Wortfolge zählen nicht.

Um eine Konversation über ihren Titel zu finden, nutze den Filter über der
Liste. Siehe
[Die Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#find).

<a id="pins"></a>

## Angepinnte Nachrichten <kbd>Neu in 0.9.9</kbd>

Ein Pin ist ein Lesezeichen an einer Nachricht in einer langen Konversation.

- Fahr mit der Maus über eine Nachricht oder tippe auf einem Handy darauf, um
  **Pin** (Anpinnen) neben **Hide** (Ausblenden) zu zeigen. Eine angepinnte
  Nachricht ist mit *📍 Pinned* markiert und bietet **Unpin** (Lösen).
- Sobald eine Konversation Pins hat, erscheint in ihrem Header ein Button
  **📍** mit ihrer Anzahl. Er öffnet **📍 Pinned messages** (Angepinnte
  Nachrichten): die Pins in der Reihenfolge der Konversation, jeder mit dem,
  der ihn geschrieben hat (**You** oder **Agent**), der Uhrzeit und einer
  kurzen Vorschau.
  <kbd>Neu in 0.9.21</kbd> Hat der Header keinen Platz für den Button, ist dieselbe
  Liste **📍 Pinned messages** im [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons).
- Ein Klick auf eine Zeile schließt die Liste und scrollt zur Nachricht, auch
  wenn sie weit oben im Verlauf liegt. Ist die Nachricht weg, sagt ein Hinweis
  *That message is no longer in this conversation.* **🗑** in einer Zeile löst
  den Pin.
- Eine Konversation hat höchstens 100 Pins. Am Limit antwortet **Pin** mit
  *This conversation already has 100 pinned messages. Unpin one first.*
- Pins liegen auf dem Relay, deshalb zeigt jedes Gerät, das die Konversation
  offen hat, sie sofort. Die geteilte Ansicht zeigt sie nicht.
- Eine Konversation, die mit `/compact` fortgesetzt wurde, beginnt ohne Pins;
  sie bleiben beim archivierten Original. Siehe
  [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29).

Eingereihte Nachrichten und die Nachricht des laufenden Turns haben keinen
Button **Pin**, bis sie erledigt sind.

<a id="actions"></a>

## Buttons an einer Nachricht

Eine Nachricht hat kein Menü. Das sind alle Buttons, die sie tragen kann:

| Button | Wo | Was er tut |
|---|---|---|
| **Pin** / **Unpin** | Neben **Hide**, beim Darüberfahren oder Tippen | Setzt ein Lesezeichen an die Nachricht. |
| **Hide** / **Unhide** (Einblenden) | Neben **Pin** | Hält die Nachricht aus der [geteilten Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#hide) heraus; du siehst sie weiter, markiert mit *Hidden from shared viewers* (Für Betrachter der Freigabe ausgeblendet). |
| **Cancel** (Abbrechen) | An einer eingereihten Nachricht | Nimmt sie aus der Queue, bevor sie übernommen wird. |
| **Stop** (Stoppen) | An der laufenden Antwort | [Stoppt den Turn](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stop). |
| **Resend** (Erneut senden) | An einer nachgesteuerten Nachricht, die ein Stop abgeschnitten hat | Sendet sie erneut als neuen Turn; danach zeigt sie auf jedem Gerät **Resent** (Erneut gesendet). |
| **Retry** (Erneut versuchen) | An einer Notiz, die sagt, dass ein Worker nicht gestartet werden konnte, sobald das Relay aufgehört hat, es zu versuchen | Startet den Worker der Konversation erneut. |

Codeblöcke in einer Antwort tragen einen eigenen Kopier-Button. Es gibt keinen
Button, um eine ganze Nachricht zu kopieren oder sie in deiner nächsten Antwort
zu zitieren.

<a id="labels"></a>

## Beschriftungen, Zeiten und Verbrauch

Die Zeile unter einer Nachricht zeigt die Zeit. Heute ist es die Uhrzeit; an
einem früheren Tag sind es Datum und Uhrzeit. Das Format folgt der Sprache
deines Browsers.

Deine Nachrichten zeigen **You** und den Relay-Modus. Die Zeile einer Antwort
fügt, in dieser Reihenfolge und wo sie zutreffen, hinzu:

- das Modell und den Reasoning-Effort, wenn er nicht *none* ist,
- den [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29), etwa *agent*,
- *auto*, wenn OAR das Modell gewählt hat,
- *background continuation* (Hintergrund-Fortsetzung), wenn der Agent nach
  einem [Hintergrund-Task](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#finish) von
  selbst weitergemacht hat,
- *ran on* (lief auf) mit einem Provider, wenn der Turn auf einem anderen
  Provider lief als dem der Konversation,
- eine Verbrauchsangabe.

Nur Turns von GitHub Copilot tragen eine Verbrauchsangabe: die Credits, die
der Turn verbraucht hat (z. B. `+1`), den Anteil am Monat, den er verbraucht
hat, in Klammern und `month 62.4% left`, wenn die Zahl des Plans bekannt ist,
mit *stale* (veraltet), wenn diese Zahl alt ist. Siehe
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29).

<a id="links"></a>

## Links, die eine Konversation öffnen

Zwei Adressen öffnen eine Konversation, wenn die App lädt:

- `?conv=<id>` ist die Adresse der offenen Konversation. <kbd>Neu in 0.9.21</kbd> Die
  Adressleiste zeigt sie für jede Konversation, die du öffnest, sodass ein
  Neuladen dieselbe Konversation öffnet und Zurück und Vorwärts durch die
  geöffneten gehen ([Zurück und vorwärts](https://github.com/oar-sh/oar/wiki/Zur%C3%BCck-und-vorw%C3%A4rts-%28DE%29)).
  Das Herkunfts-Badge an der Notiz eines Agents verlinkt darauf, wenn die
  Notiz von einem gekoppelten Relay kam.
- `?push_conv=<id>` ist das, was ein Tippen auf eine [Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#tapping) öffnet.

Die App liest `?push_conv=<id>` einmal und macht daraus `?conv=<id>`. Vor
0.9.21 entfernte sie beide aus der Adressleiste, sodass ein Neuladen diese
Konversation nicht wieder öffnete.

<a id="text-size"></a>

## Textgröße

Der Verlauf folgt der Einstellung **Text scaling** (Textskalierung) (siehe [Zoom](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#text-size)), von 50 % bis 150 %. <kbd>Neu in 0.9.21</kbd> Sie
zoomt die ganze Oberfläche, nicht nur den Text. Strg (oder
Cmd) mit dem Mausrad und ein Zwei-Finger-Zoom ändern sie ebenfalls. Siehe
[Settings (Einstellungen)](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance).

<a id="by-provider"></a>

## Nach Provider

Der Verlauf funktioniert bei jedem Provider gleich. Nur die Verbrauchsangabe
unter einer Antwort unterscheidet sich (siehe [Beschriftungen, Zeiten und
Verbrauch](#labels)); Kompaktierungsmarken kommen von Sessions von Claude und
DeepSeek.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/transcript/">oar.sh/de/docs/conversation/transcript/</a>. Änderungen hier werden überschrieben.</sub>
