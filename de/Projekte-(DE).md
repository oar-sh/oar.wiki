<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Projects) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Projekt hält einen Plan: Meilensteine, die Arbeitspakete darin (Slices)
und die Sessions, die daran arbeiten. Agents lesen es mit
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#projects), nehmen sich
die nächste fertige Slice und markieren ihre Arbeit als umgesetzt und
geprüft, mit geprüftem Commit. Du verfolgst alles unter **📁 Projects**
(Projekte) und auf der Seite jedes Projekts.

Typische Einsätze:

- **Ein Release in Slices.** „Nimm die nächste fertige Slice von walnut, setz
  sie um und markiere sie mit dem Commit als umgesetzt.“
- **Ein zweites Paar Augen.** „Prüfe die Slices von walnut, die eine andere
  Session umgesetzt hat, und prüfe jeden Commit.“
- **Arbeit auf zwei Rechnern.** Ein Projekt auf einem Relay lesen und ändern
  auch die Agents eines gekoppelten Relays, und es kann ganz dorthin umziehen.
- **Ein Projekt, das du schon hast.** <kbd>Neu in 0.9.36</kbd> Importiere es: Eine
  Session liest seinen Ordner und seine Git-Historie in einen Entwurf, den du
  bestätigst.

<a id="view"></a>

## Die Projektansicht

**📁 Projects** öffnet die Liste der Projekte an der Stelle des Verlaufs, wie
die Inbox: zuerst die Projekte dieses Relays, dann die jedes gekoppelten
Relays. Ein Tipp darauf öffnet die Liste immer, und der Button zeigt, wenn sie
offen ist. <kbd>Neu in 0.9.42</kbd> Er steht unter den [Icon-Buttons im Kopf der
Konversation](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons), gleich nach **📊**, und im
**︙**-Menü nach **📊 Check Usage** (Verbrauch prüfen), wenn der Kopf keinen
Platz für ihn hat, mit oder ohne offene Konversation. Solange Projects zu
sehen ist, hält der Kopf nur **📁**, ein **✕** und **︙**; das **✕** schließt
Projects wie Zurück. Vor 0.9.42 war **📁 Projects** im Kopf der Seitenleiste,
neben **📋 Status** und **📥 Inbox** (Posteingang).

- **Eine Zeile** zeigt den Namen des Projekts, seinen Zustand („Active“,
  „Paused until …“, „Done“, „Draft“), den aktuellen Meilenstein, einen Balken
  mit dem Fortschritt („3 of 8 verified“) und wie viele geprüfte Slices noch
  auf ihre Commit-Prüfung warten. <kbd>Neu in 0.9.36</kbd> Sie zeigt auch, wie viele
  Warnungen das Projekt hat („⚠ 2 warnings“), auch für das Projekt eines
  gekoppelten Relays. Der aktuelle Meilenstein ist der erste offene, nie ein
  geparkter, und der Fortschritt lässt die Slices geparkter Meilensteine weg.
- **Die Projekte eines gekoppelten Relays** sind hier nur lesbar.
  <kbd>Neu in 0.9.36</kbd> Jedes hat sein eigenes **Open there** (Dort öffnen), das die
  Seite dieses Projekts auf seinem Relay öffnet; ein gekoppeltes Relay ohne
  Projekt in der Liste hat stattdessen ein **Open there** zu seiner Seite. Ein
  Projekt, das auf ein anderes Relay umgezogen ist, sagt das auf seiner Seite
  hier, und sein **Open there** öffnet es auf jenem Relay. Ein Relay, das
  nicht binnen weniger Sekunden antwortet, gilt als nicht erreichbar, und
  eines mit älterem OAR sagt das. Entwürfe und archivierte Projekte eines
  gekoppelten Relays werden nicht gelistet.
  <kbd>Neu in 0.9.44</kbd> Jenes Relay ist die Heimat jedes seiner Projekte: Die Zeile
  sagt **Home:** (Heimat:) mit dem Namen des Relays, und du änderst das
  Projekt auf der eigenen Seite der Heimat, nie aus dieser Liste. Die
  Überschrift jedes gekoppelten Relays hat den
  [Punkt aus **Settings → Relays** (Einstellungen → Relays)](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#status)
  und sagt **Online**, oder seinen Zustand und wann es zuletzt gesehen wurde,
  etwa *Offline · last seen 5 min ago* (Offline · zuletzt gesehen vor
  5 Min.). Ein Relay, das nicht erreichbar ist, sagt, wann es zuletzt gesehen
  wurde, sofern das bekannt ist.
  <kbd>Neu in 0.9.45</kbd> Läuft jenes Relay auf 0.9.45 oder neuer, öffnet ein Tippen
  auf eines seiner Projekte die Seite des Projekts hier, von dort gelesen, mit
  **Open there** daneben; siehe [Das Projekt eines gekoppelten Relays hier](#remote-page).
- **Show archived** (Archivierte zeigen) nimmt die archivierten Projekte
  dieses Relays dazu.
- <kbd>Neu in 0.9.46</kbd> **Die Reihenfolge der Liste** bestimmst du. **Order: Manual**
  (Reihenfolge: Manuell) in der Werkzeugleiste wechselt zu **Order: A–Z**
  (Reihenfolge: A–Z, nach Name), **Order: Z–A** (Reihenfolge: Z–A) und zurück.
  In der manuellen Reihenfolge ziehst du eine Zeile an eine andere Stelle in
  der Liste ihres Relays (auf dem Handy hebt ein langer Druck sie an; Esc lässt
  sie, wo sie war), oder du nimmst ihr **⋮**: **Move to top** (Ganz nach
  oben), **Move up** (Nach oben), **Move down** (Nach unten), **Move to
  bottom** (Ganz nach unten). Eine Zeile mit dem Fokus bewegt sich mit Alt+↑
  und Alt+↓. Die Zeilen eines gekoppelten Relays bewegen sich auch. Die
  Reihenfolge wird in diesem Browser gespeichert, je Relay; ein neues Projekt
  kommt ans Ende. Sortiert nach A–Z oder Z–A lässt sich keine Zeile ziehen: Ein
  Druck sagt *Sorted by name. Switch the order to Manual to move projects.*
- **Import a project** (Projekt importieren) <kbd>Neu in 0.9.36</kbd> in der
  Werkzeugleiste der Ansicht startet einen [Import](#import).

Wechselst du zu einer anderen App und zurück, oder bricht die Verbindung ab
und kommt wieder, bleiben Projects und das offene Projekt, wie sie sind; die
Seite aktualisiert sich an Ort und Stelle, mit denselben Meilensteinen
aufgeklappt. Verlässt du Projects, mit Zurück, mit seinem Button oder
<kbd>Neu in 0.9.42</kbd> mit dem **✕** im Kopf, zeigt sich wieder die Konversation der
Session.

<kbd>Neu in 0.9.37</kbd> **Projects merkt sich, wo du warst.** Dieser Browser merkt sich
das Projekt, dessen Seite offen war, als du Projects verlassen hast, und
**📁 Projects** öffnet wieder dort, auch nach einem Neuladen oder einem
Neustart des Relays. Verlässt du ein Projekt mit **← Projects** oder Zurück,
öffnet Projects beim nächsten Mal die Liste. Ein Link zu einem Projekt geht
vor, und ein gemerktes Projekt, das weg, archiviert oder umgezogen ist, öffnet
stattdessen die Liste. Antwortet das Relay nicht, zeigt sich diesmal die
Liste, und das Projekt wird beim nächsten Mal wieder versucht.

<kbd>Neu in 0.9.42</kbd> **Projects öffnet dort, wo du es verlassen hast.** Die Seite
eines Projekts und die Projektliste behalten in diesem Browser ihre
Scrollposition, je Relay und Projekt, und kehren dorthin zurück, sobald die
Seite gezeichnet ist.

<a id="link"></a>

### Ein Link zu einem Projekt <kbd>Neu in 0.9.36</kbd>

`?project=<project id>` hinter der Adresse des Relays öffnet OAR auf der
Seite dieses Projekts. Die Session, die sonst geöffnet worden wäre, die mit
`conv=` im Link oder deine letzte, ist das Ziel, zu dem **Projects** und
Zurück danach führen. Ein Link, der hier kein Projekt nennt, etwa
`?project=.`, öffnet die Liste und sagt das. Ein Relay mit älterem OAR öffnet
stattdessen deine letzte Session.

<kbd>Neu in 0.9.38</kbd> Ein Link darf das Projekt auch per Key nennen. Die Seite, die
er öffnet, merkt sich dasselbe wie die Seite aus der Liste: die auf- oder
zugeklappten Meilensteine, die aufgeklappten Slices und der letzte Besuch
werden einmal je Projekt gespeichert. Was eine per Link geöffnete Seite
vorher gespeichert hatte, kommt beim nächsten Öffnen dazu, und wo sich beide
bei einem Meilenstein widersprechen, gewinnt die Seite aus der Liste.

<a id="page"></a>

## Die Seite eines Projekts

Ein Tipp irgendwo auf die Zeile eines Projekts öffnet seine Seite an der
Stelle der Liste; **← Projects** (← Projekte) führt zur Liste zurück.
<kbd>Neu in 0.9.36</kbd> **← Projects** und **🔄** bleiben oben,
während die Seite darunter scrollt; auf dem Handy oder in einem Fenster bis
680 Pixel Breite ist jeder eine volle Fingerbreite groß. <kbd>Neu in 0.9.42</kbd> Die
angeheftete Leiste hält **← Projects**, den [Trichter](#filter), **⚙** für die
[Projekteinstellungen](#settings) bei einem Projekt dieses Relays, und **🔄**,
das die Seite aktualisiert; vor 0.9.42 war das ein Knopf namens **Refresh**
(Aktualisieren).
<kbd>Neu in 0.9.46</kbd> **+ Add milestone** (Meilenstein hinzufügen) sitzt neben
**← Projects**, auf dem Handy als **+** allein; siehe
[Ein Projekt auf seiner Seite ändern](#edit). Zurück führt von der
Seite zur Liste, dann dorthin, wo du Projects geöffnet hast. Die Seite hat
fünf Teile:

- **Milestones** (Meilensteine), der aktuelle aufgeklappt. <kbd>Neu in 0.9.37</kbd>
  Ein Meilenstein, den du zugeklappt hast, bleibt zu, und einer, den du
  aufgeklappt hast, bleibt offen: Dieser Browser merkt es sich, je Projekt.
  Jede Slice zeigt
  ihren Zustand, die Session, der sie gehört, ihren Commit und die
  Commit-Prüfung. Eine Prüfung, die noch nicht antworten konnte, hat
  **Check again** (Erneut prüfen). Siehe [Slices und Meilensteine](#slices).
- **Waiting on you** (Wartet auf dich): die zu prüfenden Slices, mit
  **Verify** (Bestätigen) und **Reject** (Zurückweisen), und die Rückfragen,
  Asks und Pläne, auf die die Sessions des Projekts warten. Die Karten eines
  gekoppelten Relays zeigen nur Art, Slice und Alter, nie ihren Text, mit
  **Open there**.
- **Running now** (Läuft gerade): die Sessions, die das Projekt tragen, hier
  und auf gekoppelten Relays, arbeitende zuerst. Ein gekoppeltes Relay, das
  nicht antwortet, erscheint so, wie es zuletzt geantwortet hat, mit Zeitpunkt.
  <kbd>Neu in 0.9.45</kbd> Die Sessions der [angehängten Session-Gruppen](#group)
  folgen danach, hier und auf gekoppelten Relays, jede mit dem Namen ihrer
  Gruppe als kleine Beschriftung; archivierte Sessions fehlen. Zeilen eines
  gekoppelten Relays, die nicht aktuell sind, sind ausgegraut, eine
  arbeitende zeigt *was working*, und ein Relay, dessen letzte Antwort zu alt
  ist, zeigt nur *not reachable since …*. <kbd>Neu in 0.9.47</kbd> Eine Session, die
  nach ihrem Turn auf eine laufende Hintergrundaufgabe wartet, zählt als
  arbeitend und zeigt *working: waiting on* mit der Beschreibung der Aufgabe
  (nur ihrer Art, wenn die Beschreibung ihre Befehlszeile ist).
- **Usage** (Verbrauch) <kbd>Neu in 0.9.36</kbd>: die Tokens und Kosten der Turns, die
  die Sessions des Projekts liefen. Siehe [Verbrauch](#usage).
- **Changes** (Änderungen): wer was geändert hat, das Neueste zuerst, und wie
  viele Änderungen seit deinem letzten Besuch kamen.

Das Öffnen der Seite und **🔄** fragen die gekoppelten Relays; eine
Änderung, während sie offen ist, lädt sie von diesem Relay neu. Die Seite
eines Entwurfs oder eines archivierten Projekts ist nur lesbar.
<kbd>Neu in 0.9.36</kbd> Der Kopf der Seite zeigt die [Warnungen](#warnings) des
Projekts.

<kbd>Neu in 0.9.42</kbd> Die Seite filtert aus ihrer angehefteten Leiste, und jeder
Meilenstein filtert seine eigenen Slices; siehe [Die Seite filtern](#filter).
Slices und Meilensteine sortierst du per Ziehen um; siehe
[Umsortieren](#reorder).

<kbd>Neu in 0.9.40</kbd> Du änderst den Plan auf der Seite selbst: Jeder Meilenstein
und jede Slice hat ein **⋮**-Menü. Siehe
[Ein Projekt auf seiner Seite ändern](#edit).

<a id="filter"></a>

### Die Seite filtern <kbd>Neu in 0.9.42</kbd>

**Der Trichter der Seite** sitzt in der angehefteten Leiste neben
**← Projects**, sodass sich die Liste an jeder Scrollposition filtern lässt.
Er öffnet ein kleines Popover:

- **Ein Suchfeld** filtert beim Tippen, über Titel und Keys der Meilensteine
  und Keys, Titel und Besitzer-Sessions der Slices, und klappt die
  Meilensteine auf, die es findet. Die Suche wird nicht behalten.
- **All** (Alle), **Unfinished** (Offen), also offene und geparkte, oder
  **Finished** (Abgeschlossen), also geschlossene Meilensteine, jeweils mit
  ihrer Zahl. Dieser Browser merkt sich die Wahl je Projekt. Unter
  **Unfinished** bleiben offene Meilensteine, auch wenn alle ihre Slices
  geprüft sind.
- Solange die Liste gefiltert ist, leuchtet der Trichter mit der Zahl der
  ausgelassenen Meilensteine.

Vor 0.9.42 hatte der Kopf der Seite **Hide finished** (Abgeschlossene
ausblenden) für die geschlossenen Meilensteine. Ein eingeschaltetes
**Hide finished** gilt als **Unfinished**.

**Der Trichter eines Meilensteins** sitzt neben seinem **⋮** und erscheint,
wenn er Slices hat. Sein Popover hat eine Suche über Keys, Titel und
Besitzer-Sessions der Slices und die sechs Zustände, **Planned** (Geplant),
**Ready** (Bereit), **In progress** (Läuft), **Implemented** (Umgesetzt),
**Verified** (Geprüft) und **Dropped** (Verworfen), mit ihren Zahlen, **All**
und **None** (Keins).

- Der Trichter leuchtet mit der Zahl der ausgelassenen Slices. Der
  Fortschritt des Meilensteins zählt weiter jede Slice, und bleibt keine
  übrig, sagt er *No slice matches*.
- Dieser Browser merkt sich die Zustände je Projekt und Meilenstein; die
  Suche wird nicht behalten.
- Der Trichter der Seite gilt ebenfalls. Eine Slice, die die Inbox öffnet,
  erscheint auch dann, wenn ein Trichter sie auslässt.

<a id="reorder"></a>

### Umsortieren <kbd>Neu in 0.9.42</kbd>

Zieh eine Slice an ihrem Kopf an eine andere Stelle in ihrem Meilenstein, oder
einen Meilenstein an seinem Kopf an eine andere Stelle zwischen den
Meilensteinen. Auf dem Handy hebt ein langer Druck sie an, und eine Bewegung
zieht sie. Eine Linie zeigt, wo sie landet, und Esc oder ein Loslassen
außerhalb der Liste lässt sie, wo sie war. Die neue Reihenfolge erscheint
sofort und wird auf dem Relay gespeichert.

- **Ein geschlossener Meilenstein** und seine Slices bleiben, wo sie sind.
- <kbd>Neu in 0.9.46</kbd> **Solange die Liste gefiltert ist**, durch einen Trichter
  oder die Suche, bewegt sich eine Zeile trotzdem: Sie landet direkt neben der
  Zeile, bei der du sie loslässt (vor der ersten gezeigten oder nach der
  letzten), und die ausgelassenen Zeilen behalten ihre Reihenfolge
  untereinander. Vor 0.9.46 bewegte sich nichts, solange die Liste gefiltert
  war. Unter **Unfinished** behalten die ausgelassenen geschlossenen
  Meilensteine ihre Plätze.
- **Eine Liste, die jemand anderes inzwischen geändert hat**, wird nicht
  überschrieben: Die Seite sagt das und lädt neu.

<a id="edit"></a>

### Ein Projekt auf seiner Seite ändern <kbd>Neu in 0.9.40</kbd>

**Das ⋮-Menü eines Meilensteins** sitzt in seinem Kopf:

- **Rename…** (Umbenennen…) ändert Titel, Ziel und Key. Ein abgeschlossener
  Meilenstein behält seinen Key.
- **Close** (Abschließen) schließt ihn ab. Es ist aus, mit dem Grund darunter,
  solange Slices des Meilensteins offen sind oder eine Prüfung auf dich
  wartet.
- **Reopen** (Wieder öffnen) öffnet einen abgeschlossenen Meilenstein wieder.
- **Park** oder **Unpark** (Parken oder Wieder aufnehmen) legt ihn beiseite
  oder holt ihn zurück; siehe [Geparkte Meilensteine](#parked).
- **Add slice…** (Slice hinzufügen…) fügt ihm eine Slice hinzu, mit Key,
  Titel, Notizen und geplant oder fertig, solange der Meilenstein nicht
  abgeschlossen ist.

**+ Add milestone** <kbd>Neu in 0.9.46</kbd> sitzt in der angehefteten Leiste der Seite,
auf dem Handy als **+** allein; vor 0.9.46 beendete **Add milestone** die
Liste der Meilensteine. Auf einer nur lesbaren Seite fehlt es, ebenso dort, wo
das Heimat-Relay des Projekts diesem Relay nicht erlaubt, einen hinzuzufügen.
Der neue Meilenstein öffnet sich mit dem Fokus auf seinem **⋮** und scrollt
ins Bild.

<a href="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46" alt="Die Seite eines Projekts in OAR, etwas nach unten gescrollt: oben die angeheftete Leiste mit ← Projects, + Add milestone, dem Trichter, ⚙ und 🔄, darunter Milestones and progress mit dem ersten Meilenstein aufgeklappt"></picture></a>

<a href="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header-mobile.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46" alt="Dieselbe Projektseite auf einem Handy: die angeheftete Leiste mit ← Projects und einem + allein für Add milestone, dann der Trichter, ⚙ und 🔄"></picture></a>

<kbd>Neu in 0.9.46</kbd> **Wohin ein neuer Meilenstein oder eine neue Slice kommt.** Ans
Ende ihrer Liste, oder an den Anfang, wenn **⚙️ Settings → General →
Projects** (Einstellungen → Allgemein → Projekte) auf Top (Oben) steht.
**New milestones** (Neue Meilensteine) und **New slices** (Neue Slices) stellst
du getrennt ein; siehe [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general-projects).
Das gilt
für die Seite, für Agents und für Pipelines gleichermaßen, und das Relay, das
das Projekt hält, entscheidet. Eine Stelle, die ein Agent nennt (`after`),
gewinnt immer, eine Slice, die in einen anderen Meilenstein verschoben wird,
kommt trotzdem ans Ende, und ein Import behält die Reihenfolge, die er gelesen
hat. Mehrere Hinzufügungen in einem Agent-Aufruf bleiben ein Block in ihrer
angegebenen Reihenfolge. Der aktuelle Meilenstein und die nächste Slice, die
ein Agent bekommt, folgen der Liste, sodass mit Top ein neuer offener
Meilenstein der aktuelle wird.

**Das ⋮-Menü einer Slice** sitzt neben ihrem Kopf:

- **Edit…** (Bearbeiten…) ändert Titel, Notizen und Spezifikation, und
  geplant oder fertig, solange sie eins von beiden ist.
- **Reopen…** öffnet eine geprüfte Slice wieder; siehe
  [Eine geprüfte Slice wieder öffnen](#reopen).
- **Move to milestone…** verschiebt sie; siehe
  [Eine Slice verschieben](#move-slice).
- **Drop…** (Verwerfen…) verwirft sie und fragt nach dem Grund.
- **Restore to planned** (Zurück auf geplant) holt eine verworfene Slice als
  geplant zurück.
- <kbd>Neu in 0.9.44</kbd> **Release claim…** (Beanspruchung freigeben…) gibt eine
  Slice in Arbeit, die eine Session hält, zurück auf fertig; siehe
  [Eine Beanspruchung freigeben](#release-claim).

Jeder Link einer Slice hat ein **Remove** (Entfernen), das erst nachfragt.

- **Jede Änderung geht mit der Version, die die Seite zeigte.** Hat sich das
  Projekt inzwischen geändert, schließt sich der Dialog, sagt das, und die
  Seite lädt neu.
- **Auf einem Telefon** passt jedes Menü und jeder Dialog auf den Bildschirm.
  **Esc** oder **Cancel** gibt dem **⋮** den Fokus zurück.
- <kbd>Neu in 0.9.42</kbd> **Die Menüknöpfe** eines Meilensteins und einer Slice sind
  beide **⋮**, in einer Größe; vor 0.9.42 waren sie **…**. Ein Tipp neben den
  Trichter oder das **⋮** eines Kopfes klappt ihn nicht mehr auf oder zu.
- <kbd>Neu in 0.9.41</kbd> **Ein zweiter Klick auf ein ⋮** schließt sein Menü; vorher
  öffnete er das Menü erneut.
- **Ein bekanntes Problem:** Auf einem Telefon sind die **⋮**-Knöpfe und der
  Trichter eines Meilensteins kleiner (24 × 38 Pixel) als die übrigen
  Touch-Ziele der Seite mit 44 Pixeln.

<a id="slices"></a>

### Slices und Meilensteine <kbd>Neu in 0.9.36</kbd>

- **Zugeklappte Slices.** Jede Slice beginnt auf eine Zeile zugeklappt: ihr
  Zustand, Key, Titel, „waits on you“ und die Session, der sie gehört, dazu
  ihr Kreisel, während eine Session an ihr arbeitet, und ihr **⚠**-Abzeichen
  mit der Zahl ihrer Warnungen. Ein
  Tipp auf ihren Kopf, oder Enter oder Leertaste, zeigt ihren Commit, die
  Commit-Prüfung mit **Check again**, ihre Warnungen, Notiz und Links.
  <kbd>Neu in 0.9.40</kbd> **Reopen** (Wieder öffnen) und **Move to milestone…** sind
  im [**⋮**-Menü](#edit) der Slice; vorher waren sie Knöpfe in ihrem
  aufgeklappten Teil. Dieser Browser merkt sich die Slices, die du
  aufgeklappt hast, je Relay und Projekt, über Neuladen und spätere Besuche
  hinweg. Eine zugeklappte Slice, deren Commit-Prüfung fehlgeschlagen ist
  oder die auf dich wartet, zeigt ein **!** in ihrem Kopf.
- **Warnungen an einer Slice.** Eine Slice mit Warnungen hat gleich nach
  ihrem Zustand ein Abzeichen mit ihrer Zahl und nennt jede unter ihrem Titel.
- **Was gerade läuft.** Eine Slice in Arbeit zeigt einen kleinen Kreisel,
  während eine Session an ihr arbeitet, auf diesem Relay oder einem
  gekoppelten. <kbd>Neu in 0.9.42</kbd> Eine umgesetzte Slice zeigt den Kreisel auch,
  beschriftet mit *Being verified*, während eine andere Session als die, die
  sie umgesetzt oder beansprucht hat, in ihr arbeitet; im Trichter des
  Meilensteins bleibt sie unter **Implemented**. Ein Meilenstein zeigt einen Kreisel, während eine seiner Slices
  einen zeigt, und einen grünen Haken, sobald er abgeschlossen ist oder alle
  seine nicht verworfenen Slices geprüft sind. Die Zeichen kommen und gehen,
  wenn Turns beginnen und enden; die Sessions eines gekoppelten Relays
  aktualisieren sich mit **🔄**. Bei reduzierter Bewegung ist der Kreisel
  ein stiller Punkt, und die Zeichen verschieben die Zeile nie.
- **Ein Fortschrittsbalken je Meilenstein**, zugeklappt oder nicht.
- <kbd>Neu in 0.9.44</kbd> **Fold all / Unfold all** (Alle einklappen / Alle
  ausklappen), ein Knopf im Kopf jedes Meilensteins, klappt jede Slice dieses
  Meilensteins zu, oder klappt sie alle auf, wenn alle zugeklappt sind. Dieser
  Browser merkt es sich, wie das Zuklappen einer einzelnen Slice.
- **parked** (geparkt) im Kopf eines Meilensteins kennzeichnet einen
  [geparkten Meilenstein](#parked).
- <kbd>Neu in 0.9.37</kbd> **Move to milestone…** (In Meilenstein verschieben…) in einer
  Slice verschiebt sie in einen anderen Meilenstein des Projekts. Siehe
  [Eine Slice verschieben](#move-slice).
- <kbd>Neu in 0.9.40</kbd> **merged** neben dem Zustand einer Slice sagt, dass ihr
  Commit den Ziel-Branch des Projekts erreicht hat; **merged?**, solange
  diese Prüfung aussteht. Siehe [Die Merged-Markierung](#merged).

<a id="merged"></a>

### Die Merged-Markierung <kbd>Neu in 0.9.40</kbd>

Ob der Commit einer Slice den Ziel-Branch des Projekts erreicht hat, ist eine
eigene Markierung, neben ihrem Zustand und getrennt von geprüft.

- **Von selbst.** Antwortet die Commit-Prüfung einer geprüften Slice ok,
  setzt das Relay die Markierung.
- **Durch einen Agent.** Eine Session mit dem Recht zu planen setzt sie an
  einer umgesetzten oder geprüften Slice eines Projekts mit Repository. Das
  Relay prüft den Commit wie bei einer Prüfung: ok wird gespeichert,
  ausstehend wird als ausstehend gespeichert und zeigt sich als **merged?**,
  und ein Commit, der fehlt oder nicht auf dem Ziel-Branch ist, wird
  abgelehnt.
- **Sie bleibt**, wenn die Slice wieder geöffnet wird.

<kbd>Neu in 0.9.48</kbd> **Der eigene Ziel-Branch einer Slice.** Arbeit, die auf einem
anderen Branch als dem des Projekts bleiben soll, kann an der Slice einen
eigenen Ziel-Branch nennen (`target_branch`, gesetzt von einem Agent mit dem
Recht zu planen). Ihre Prüfungen für geprüft und merged laufen dann gegen
diesen Branch, und eine Ablehnung nennt den Branch, den sie geprüft hat. Ihn zu
ändern zieht eine Prüfung zurück, die auf dich wartet. Die Details der Slice
auf der Seite des Projekts zeigen den Branch, wenn er von dem des Projekts
abweicht. Ein Heimat-Relay des Projekts, das älter als 0.9.48 ist, lehnt ihn ab,
und **Check again** sagt, wenn ein älteres Relay stattdessen den Branch des
Projekts geprüft hat, und speichert nichts.

<a id="move-slice"></a>

### Eine Slice in einen anderen Meilenstein verschieben <kbd>Neu in 0.9.37</kbd>

**Move to milestone…** in einer Slice (<kbd>Neu in 0.9.40</kbd> in ihrem **⋮**-Menü) fragt nach dem Meilenstein, einem
offenen oder geparkten desselben Projekts, und nach der Stelle darin: am Ende
oder nach einer seiner Slices. Ein geparkter Meilenstein ist als nirgends
zählend gekennzeichnet. **Esc** oder **Cancel** (Abbrechen) verlässt die
Auswahl. Die Seite öffnet dann diesen Meilenstein und zeigt die Slice dort.

- **Die Slice behält alles:** ihre ID, ihren Zustand, ihre Historie, Links,
  Prüfungen, ihren Verbrauch und ihre Abhängigkeiten.
- **Ein abgeschlossener Meilenstein** auf einer der beiden Seiten lehnt das
  Verschieben ab. Der Button fehlt an einer Slice eines abgeschlossenen
  Meilensteins, und wenn das Projekt keinen anderen offenen oder geparkten
  Meilenstein hat.
- **Hat sich die Slice oder jener Meilenstein geändert**, seit die Seite
  gezeichnet wurde, wird nichts verschoben, und die Seite wird neu gezeichnet.
- **Die Änderungen des Projekts** lesen ein Verschieben als „Slice parser moved
  from m1 to m2“. Ein Meilenstein, den ein Verschieben leer zurücklässt, bleibt
  offen; einen leeren Meilenstein schließt nur du ab.

Agents verschieben Slices ebenfalls, mit dem Recht, Meilensteine und Slices zu
planen; siehe [Was deine Erlaubnis braucht](#rights).

<a id="reopen"></a>

### Eine geprüfte Slice wieder öffnen <kbd>Neu in 0.9.36</kbd>

Eine geprüfte Slice hat **Reopen**, nur für dich. Es fragt, ob die Slice
zurück in Arbeit oder auf umgesetzt geht, und warum, in bis zu 4.000 Zeichen.
<kbd>Neu in 0.9.40</kbd> Es ist **Reopen…** im [**⋮**-Menü](#edit) der Slice, und
**Reopen** in der Inbox öffnet denselben Dialog.

- Die Slice verliert ihren geprüften Commit und ihre Commit-Prüfung. Die
  Änderungen des Projekts behalten beide mit deinem Grund, den die
  Verlaufszeile der Slice zeigt.
- Die tägliche Prüfung des alten Commits endet, und eine spätere Prüfung prüft
  ihren eigenen Commit.
- Eine Slice, die sich inzwischen geändert hat, wird nicht wieder geöffnet;
  die Seite sagt das und zeigt sie, wie sie jetzt ist.
- <kbd>Neu in 0.9.38</kbd> **Die Agents, die an ihr gearbeitet haben, erfahren es.**
  Die Session, die die Slice umgesetzt hat, und die, die sie geprüft hat (bei
  einer Slice, die du geprüft hast, die Session, die dich darum gebeten hat),
  bekommen eine Nachricht mit der Slice, ihrem neuen Zustand und deinem
  Grund, auch auf einem gekoppelten Relay. Ein Hinweis sagt, wie viele es
  erfahren haben: die auf einem gekoppelten Relay als benachrichtigt,
  archivierte als nicht benachrichtigt. Bis die Slice wieder geprüft oder
  verworfen ist, steht unter ihrem Titel **Reopened by the owner** (Vom
  Besitzer wieder geöffnet).

Agents und gekoppelte Relays können keine Slice wieder öffnen.

<a id="release-claim"></a>

### Eine Beanspruchung freigeben <kbd>Neu in 0.9.44</kbd>

Eine Slice in Arbeit, die eine Session hält, hat **Release claim…** in ihrem
[**⋮**-Menü](#edit), nur für dich. Es nennt die Session und fragt nach dem
Grund; der Grund ist optional. Die Slice geht zurück auf fertig, für jede
Session zum Nehmen.

- **Die Änderungen des Projekts** lesen das als „parser: In progress → Ready:
  claim released by the owner“, mit deinem Grund nach einem Doppelpunkt.
- **Hat sich die Slice geändert**, seit die Seite gezeichnet wurde, wird
  nichts freigegeben; die Seite sagt das und zeigt sie, wie sie jetzt ist.
- **Die Beanspruchungen einer Session enden mit ihr.** Wird eine Session
  archiviert oder gelöscht, enden ihre Beanspruchungen: auf diesem Relay
  sofort, und auf einem gekoppelten Relay, sobald jenes Relay antwortet, wie
  lange das auch dauert. Die Änderungen lesen dann „claim released: session
  archived“, oder „deleted“ bei einer gelöschten Session. Beanspruchungen auf
  einem Projekt im Umzug, fertig oder archiviert bleiben, und auf einem
  gekoppelten Relay enden nur Beanspruchungen ab 0.9.44.
- **Ein Relay auf 0.9.43 oder älter**, das das Projekt hält, bekommt die
  Freigabe der Beanspruchungen einer Session erst, sobald es 0.9.44 ausführt.

<a id="parked"></a>

### Geparkte Meilensteine <kbd>Neu in 0.9.36</kbd>

Ein Agent kann einen Meilenstein parken, um ihn für später beiseitezulegen,
und ihn wieder aufnehmen, mit dem Recht, Meilensteine abzuschließen, zu parken
und wieder aufzunehmen (siehe [Was deine Erlaubnis braucht](#rights)).
<kbd>Neu in 0.9.40</kbd> Du parkst einen und nimmst ihn wieder auf mit **Park** und
**Unpark** im [**⋮**-Menü](#edit) des Meilensteins; vorher hatte die Seite
keinen Schalter dafür.

- Ein geparkter Meilenstein zählt nirgends: Seine Slices fehlen im
  Fortschritt des Projekts, auch wenn seine eigene Zeile noch ihre Zahl zeigt.
  Er ist nie der aktuelle Meilenstein, und ein Agent, der nach der nächsten
  Slice fragt, bekommt keine seiner Slices.
- Seine Slices warnen nicht als veraltet; ihre Commit- und
  Abhängigkeitswarnungen bleiben.
- Er lässt sich nicht abschließen, solange er geparkt ist.
- Die Seite zeigt **parked** im Kopf des Meilensteins, und seine Änderungen
  sagen, wer ihn geparkt und wieder aufgenommen hat.

Ein Relay mit älterem OAR lässt ein Parken weg und lehnt ein Projekt mit einem
geparkten Meilenstein ab, das zu ihm umzieht.

<a id="usage"></a>

### Verbrauch <kbd>Neu in 0.9.36</kbd>

Der Teil **Usage** zeigt die Tokens und Kosten der Turns, die die Sessions
des Projekts liefen: insgesamt, je Meilenstein, je Slice und je Woche für die
letzten acht Wochen.

- Ein Meilenstein ist die Summe seiner Slices. Ein Meilenstein oder eine Slice
  erscheint nur mit gezählten Turns; eine Woche seit Beginn der Zählung
  erscheint auch ohne.
- Turns einer Session, die das Projekt trägt, aber keine Slice, zählen in der
  Summe und unter **Without a slice** (Ohne Slice), nie zu einem Meilenstein;
  ebenso Turns, die unter einer Slice abgelegt sind, die es im Projekt nicht
  mehr gibt.
- Unter den Tabellen der Anteil jedes Relays. Ein gekoppeltes Relay, das nicht
  antwortet, zeigt seine letzten bekannten Werte mit ihrem Zeitpunkt, und eines
  mit älterem OAR sagt, dass es ein neueres braucht.
- Kosten auf einem Abo, Claude und Grok, sind Schätzungen und sagen das; eine
  Grok-Kostenangabe lässt sich nicht von einer mit API-Key unterscheiden.
  Turns ohne Kosten werden gezählt, und das wird gesagt.
- Ein Turn, der über Slices oder Wochen verteilt ist, zählt einmal in jeder
  Zeile, die er berührt, und einmal in den Summen; die Turns der Zeilen können
  also mehr ergeben als die Summe, Tokens und Kosten dagegen gehen auf.

Ein Turn zählt dort, wo er lief, unter dem Projekt und der Slice, die seine
Session trug, als das Relay zum ersten Mal von dem Turn erfuhr; verschiebst
du die Session später, bleibt er dort. Eine Woche ist die Woche von Montag
bis Sonntag nach dem Tag des Relays. Gezählt wird ab OAR 0.9.36: Frühere
Turns werden nicht gezählt, und die Seite sagt, seit wann. Die Seite liest den
Verbrauch beim Öffnen, bei **🔄** und bei einer Änderung am Projekt,
nicht mit jedem Turn.

<a id="warnings"></a>

### Warnungen <kbd>Neu in 0.9.36</kbd>

Der Kopf der Seite zeigt, wie viele Warnungen das Projekt hat und was jede
sagt, mit der Slice, um die es geht. Das Relay ermittelt sie jedes Mal, wenn
das Projekt gelesen wird; nichts wird gespeichert. Ein Projekt warnt, wenn:

- eine Slice in Arbeit für die veralteten Tage des Projekts keine Aktivität
  hatte, 3, wenn unter **Project settings** (Projekteinstellungen) nichts anderes steht. Aktivität ist eine
  Änderung an der Slice, eine Notiz oder ein Link der Session, die sie
  übernommen hat, und eine Antwort einer Session, die die Slice trägt, hier
  oder auf einem gekoppelten Relay, wie es zuletzt geantwortet hat; ein
  laufender Turn zählt. Setzt du ein pausiertes Projekt fort, zählen die Tage
  ab dem Fortsetzen;
- eine Slice ebenso viele Tage umgesetzt und nicht geprüft ist;
- die Commit-Prüfung einer geprüften Slice fehlgeschlagen ist oder noch
  aussteht, nur mit Repository. <kbd>Neu in 0.9.38</kbd> Steht sie 2 Stunden nach dem
  Prüfen noch aus, wird daraus „commit check still pending“
  (`commit_pending`), und die Inbox führt sie auf, siehe
  [Eine Commit-Prüfung steht noch aus](#commit-pending);
- ein geprüfter Commit nicht mehr auf dem Ziel-Branch ist. Die Slice bleibt
  geprüft und zählt weiter zum Fortschritt;
- eine Slice in Arbeit von einer Slice abhängt, die weder geprüft noch
  verworfen ist; eine Abhängigkeit, die es nicht mehr gibt, ist in Ordnung;
- <kbd>Neu in 0.9.38</kbd> eine geprüfte Slice von einer Slice abhängt, in irgendeinem
  Meilenstein, die nicht geprüft ist (`verified_before_dependency`); eine
  verworfene zählt, eine, die es nicht mehr gibt, nicht. Die Warnung geht,
  sobald sie geprüft sind oder die Abhängigkeit entfernt ist, und kommt
  wieder, wenn eine von ihnen wieder geöffnet wird;
- <kbd>Neu in 0.9.38</kbd> du eine geprüfte Slice wieder geöffnet hast und sie seitdem
  weder geprüft noch verworfen wurde (`reopened`). Ihr Text nennt den
  jetzigen Zustand: „waits for a checker“, wenn sie umgesetzt ist, „its work
  is not done“, wenn sie in Arbeit ist. Sie wird gezeigt, nicht gemeldet: Die
  Sessions, die an der Slice gearbeitet haben, bekamen ihre eigene Nachricht;
- eine Session auf diesem Relay einen Turn ausführt, während das Projekt
  pausiert ist. Nur die Sessions dieses Relays werden gesehen, und nur die, die
  vor der Pause angelegt wurden; automatische Relay-Ereignisse und geplante
  Prompts zählen nicht.

Ein pausiertes Projekt zeigt nur die letzte davon; die anderen kommen zurück,
sobald es wieder aktiv ist. Ein erledigtes Projekt zeigt nur die zum Commit
<kbd>Neu in 0.9.38</kbd> und die beiden oben: Dort behält eine wieder geöffnete Slice
ihre Warnung, bis du sie prüfst oder verwirfst, und eine Slice, die vor ihrer
Abhängigkeit geprüft wurde, behält sie, bis die Abhängigkeit geprüft oder
entfernt ist. Ein Entwurf, ein archiviertes oder ein umziehendes Projekt
zeigt keine.

Ein geprüfter Commit, dessen Prüfung ok ergab, wird 30 Tage lang etwa täglich
erneut geprüft, auf dem Relay der Session, die ihn geprüft hat, in deren
Checkout, so wie er zuletzt geholt wurde. Nur ein Commit, der nachweislich
nicht auf dem geholten Branch ist, zählt: Ist der Checkout weg, oder der
Branch oder der Commit nicht mehr darin, wird nichts festgestellt und keine
Warnung kommt.

<a id="commit-pending"></a>

### Eine Commit-Prüfung steht noch aus <kbd>Neu in 0.9.38</kbd>

Steht die Commit-Prüfung einer geprüften Slice 2 Stunden nach dem Prüfen noch
aus, zeigt die Inbox für ihr Projekt eine Karte **Commit check · waits on
you** (Commit-Prüfung · wartet auf dich): „Commit check still pending on 2
verified slices“, und jede Slice mit Key und Titel und dem Grund, warum die
Prüfung aussteht, die neueste zuerst (über 20 hinaus „and 3 more“). Sie kommt
binnen etwa 10 Minuten und geht von selbst, sobald jede Prüfung ok ergibt
oder die Slice nicht mehr geprüft ist; nichts schließt sie, und eine Slice,
die dazukommt, holt sie wieder hervor. Je Slice:

- **Check again** führt die Prüfung jetzt aus, wie auf der Seite des
  Projekts, und sagt, was sie ergab. Es ist aus, mit dem Grund darunter,
  sobald die Woche der erneuten Prüfungen der Slice vorbei ist, wenn das
  Relay, das geprüft hat, keinen Checkout des Repositorys hat, oder wenn kein
  Relay für die Prüfung genannt ist.
- **Reopen** öffnet die Seite des Projekts beim Dialog **Reopen** dieser
  Slice und klappt ihren Meilenstein auf, wenn nötig. Hat sich die Slice
  inzwischen geändert und zeigt kein **Reopen**, sagt die Inbox das.
  <kbd>Neu in 0.9.42</kbd> Die Seite öffnet bei dieser Slice, nicht dort, wo du sie
  verlassen hast, auch wenn sich kein **Reopen**-Dialog öffnet.

Die Inbox eines gekoppelten Relays zeigt die Karte nur mit den Keys und
Titeln der Slices und **Open there**.

<a id="group"></a>

### Eine Session-Gruppe und ein Projekt

Das Menü einer Gruppe hat **Attach to project…** (An Projekt anhängen…), für
ein Projekt dieses Relays, und **Detach from …** (Lösen von …) für jedes
Projekt, an dem sie hängt. Unter dem Namen einer angehängten Gruppe zeigt die
Seitenleiste dann den Fortschritt des Projekts mit einem schmalen Balken, mit
„+1“, wenn sie an mehr als einem hängt; ein Tipp darauf öffnet die Seite des
Projekts.
<kbd>Neu in 0.9.45</kbd> Die Sessions der Gruppe erscheinen auf der Seite des
Projekts unter **Running now**.

<kbd>Neu in 0.9.45</kbd> **Eine Gruppe und das Projekt eines gekoppelten Relays.**
**Attach to project…** bietet auch die Projekte gekoppelter Relays an, die
diesem Relay das Anhängen erlauben: beide Relays auf 0.9.45 oder neuer, in
beide Richtungen gekoppelt, und dieses Relay steht auf dem Relay des Projekts
auf *Read and prompt* oder *Full*. Das Anhängen geht an das Relay des
Projekts, das es dann prüft: Ein Relay, das nicht gekoppelt, offline, auf
einem älteren OAR oder ohne diese Gruppe ist, lehnt ab, und nichts wird
gespeichert. Unter dem Namen der Gruppe zeigt die Seitenleiste dann *on* und
den Namen jenes Relays; ein Tippen öffnet die Seite des Projekts hier, von
dort gelesen. **Detach from …** funktioniert genauso.

- Das Relay des Projekts erfährt vom Anhängen und hält es fest; die Sessions
  der Gruppe erscheinen auf seiner Seite unter **Running now**, hier und dort,
  mit Titel, Zustand und Karten, nie dem Text einer Karte.
- Eine Gruppe, die gelöscht wird, verlässt die Projekte, an die sie
  angehängt war, hier und auf gekoppelten Relays.
- Ist das Relay des Projekts nicht mehr gekoppelt, wird die Zeile der Gruppe
  ausgegraut und sagt *its relay is not paired*; sie öffnet die Seite nicht
  mehr und hat kein Lösen. Sie verschwindet 30 Tage später.
- Ein Projekt, das auf ein anderes Relay umzieht, nimmt seine angehängten
  Gruppen mit.

<a id="settings"></a>

## Einstellungen

<kbd>Neu in 0.9.42</kbd> **⚙** in der angehefteten Leiste öffnet **Project settings**
in einem Dialog, für ein Projekt dieses Relays. **✕**, Esc oder ein Druck
außerhalb schließt ihn, und ein Aktualisieren dahinter behält, was du getippt
hast. Vor 0.9.42 war **Settings** (Einstellungen) ein Abschnitt zum Aufklappen
unter dem Kopf der Seite, mit demselben Formular: Name, Ziel, Key, Zustand,
Repository-URL und Branch, und nach wie vielen Tagen ohne Änderung es als
veraltet gilt. Die Zustände sind **Active** (Aktiv), **Paused** (Pausiert)
mit optionalem Datum und Notiz, und **Done** (Erledigt).

- **Save** (Speichern) sendet nur, was du geändert hast. Hat sich das Projekt
  inzwischen geändert, zeigt die Seite die neuen Werte und bittet dich, deine
  Änderung noch einmal zu machen.
- Ein Benutzername oder Passwort in der Repository-URL wird nicht gespeichert.
- <kbd>Neu in 0.9.38</kbd> Eine Repository-URL oder ein Branch mit einem unsichtbaren
  oder bidirektionalen Steuerzeichen, etwa einem Leerzeichen ohne Breite,
  einer Richtungsmarke, einem weichen Trennstrich oder einem Steuerzeichen,
  wird abgelehnt, ebenso ein Branch mit irgendeinem Leerzeichen, weil die
  Karte in der Inbox sie nicht so zeigen kann, wie sie sind. Eine Zeile, die
  unter 0.9.37 gespeichert wurde, bleibt, bis du sie erneut speicherst.
- Ein neues Repository oder ein neuer Branch zieht die Verify-Karten zurück,
  die auf dich warten, weil ihre Commit-Prüfungen gegen das alte liefen; die
  Seite fragt vorher.
- **Standing rules** (Ständige Regeln) <kbd>Neu in 0.9.36</kbd>: siehe
  [Ständige Regeln](#rules).
- **Archive** (Archivieren) fragt vorher und macht das Projekt nur lesbar;
  die Seite eines archivierten Projekts zeigt nur **Unarchive** (Aus dem
  Archiv holen). Die Seite eines Entwurfs hat keine Einstellungen.

<a id="repo-proposal"></a>

### Das Repository vorschlagen <kbd>Neu in 0.9.38</kbd>

Ein Agent kann das Repository des Projekts vorschlagen: eine volle URL oder
`user@host:path`, und den Branch. Der Vorschlag wird gespeichert, aber nicht
benutzt: Commit-Prüfungen verwenden nur die Zeile, die du bestätigt hast. Ein
Vorschlag wartet je Projekt, der neueste.

- **Auf der Seite des Projekts** steht er als **Proposed by …**
  (Vorgeschlagen von …) mit **Confirm** (Bestätigen), **Edit** (Bearbeiten)
  und **Dismiss** (Schließen), und die Inbox des Relays, das das Projekt hält,
  hat eine Karte **Repository · waits on you** (Repository · wartet auf dich).
  Die URL erscheint als Text, nie als Link.
- **Nur du entscheidest**, angemeldet auf jenem Relay: kein Agent, keine CLI
  und kein gekoppeltes Relay. Ein Bestätigen ist eine Änderung des
  Repositorys wie ein Speichern in den Einstellungen: Verify-Karten, die auf
  die alte Zeile warten, werden zurückgezogen. Hat sich die bestätigte Zeile
  geändert, seit die Karte gezeichnet wurde, wird deine Antwort abgelehnt und
  die Karte neu gezeichnet.
- **Eine Zeile, die nach einem Bestätigen erneut vorgeschlagen wird**, wartet
  auf ein neues Bestätigen.
- **Was bleibt.** Eine vorgeschlagene URL verliert Benutzername, Passwort,
  Query und Fragment; eine Zeile `user@host:path` behält ihren Benutzer, das
  SSH-Login, und verliert nur ein Passwort. Abgelehnt werden dieselben Zeichen
  wie in den Einstellungen.

Ein Agent, der ein Projekt aus einem Git-Checkout anlegt, gibt dessen Origin
und aktuellen Branch mit, sodass du sie mit einem Klick bestätigst. Einer,
der ein Projekt ohne Repository anlegt, bekommt die Warnung „no repository
proposed“, mit Origin und Branch seines Checkouts als Vorschlag.

<a id="rules"></a>

## Ständige Regeln <kbd>Neu in 0.9.36</kbd>

**Standing rules** in den Einstellungen eines Projekts ist ein Feld für die
Regeln, die jede Session des Projekts bekommt, bis zu 4.000 Zeichen. Der
Zähler darunter zeigt die Länge beim Tippen; ein Screenreader hört ihn erst ab
3.600 Zeichen und an der Grenze. Hat sich das Projekt geändert, während du
getippt hast, behält die Seite deinen Text im Feld und sagt das; **Save**
setzt ihn an die Stelle der inzwischen gespeicherten Regeln.

- **Einmal je Session.** Jede Session des Projekts bekommt die Regeln einmal,
  in ihrem ersten Prompt oder dem ersten, nachdem sie auf dieses Projekt
  gesetzt wurde, nach der Notiz, die ihr Projekt und ihre Slice nennt, als
  deine Worte zitiert. Das gilt für jeden Provider, Claude Cloud
  eingeschlossen. Zeichen, die nie sichtbar sind, werden entfernt.
- **Eine neue Provider-Session** bekommt sie wieder: eine frische nach einem
  fehlgeschlagenen Resume, und die Session, die OAR nach einer Kompaktierung
  fortsetzt. Eine Kompaktierung, die die CLI in ihrer eigenen Session macht,
  kann sie bei jedem Provider verlieren.
- **Geänderte Regeln** erreichen keine Session, die schon läuft; sie liest die
  aktuellen Regeln mit `read_project`. Eine Claude-Cloud-Session kann sie
  nicht erneut lesen.
- **Das Projekt eines gekoppelten Relays.** Eine Session dort bekommt die
  Regeln aus einer Kopie der Regeln jenes Relays, gelesen, als jenes Relay
  zuletzt antwortete, und im Hintergrund neu gelesen, wenn sie älter als eine
  Minute ist.

Agents können die Regeln nicht ändern.

<a id="propose-rule"></a>

### Eine Regel, die ein Agent vorschlägt

Ein Agent kann eine Regel vorschlagen, auch für das Projekt eines gekoppelten
Relays. Sie wartet als Karte **Rule · waits on you** (Regel · wartet auf
dich) in der Inbox des Relays, das das Projekt hält, auf dich, mit dem
Projekt, der Regel als reinem Text und der Session, die sie vorgeschlagen
hat:

- **Add** (Hinzufügen) fügt die Regel in einer eigenen Zeile am Ende der
  Regeln hinzu;
- **Edit and add** (Bearbeiten und hinzufügen) öffnet ein Feld mit der Regel,
  um sie erst zu ändern; **Cancel** (Abbrechen) schließt es;
- **Dismiss** (Schließen) lässt die Regeln, wie sie sind.

Nichts ändert sich, bevor du antwortest, und jede Antwort wird in den
Änderungen des Projekts festgehalten. Eine Regel, die die Regeln über 4.000
Zeichen brächte, wird abgelehnt, und die Karte bleibt. Höchstens 10
Vorschläge warten je Projekt und 3 je Session; der Agent erfährt es, wenn das
voll ist. Die Inbox eines gekoppelten Relays zeigt die Karte nicht, und nur
du, dort angemeldet, kannst sie beantworten.

<a id="import"></a>

## Ein Projekt importieren <kbd>Neu in 0.9.36</kbd>

**Import a project** in der Werkzeugleiste der Projektansicht öffnet New Chat
(Neuer Chat) für einen Import: Key und Name des Projekts, sein Ordner auf
diesem Relay, Provider und Modell, und optional die URL und der Branch seines
Repositorys. **Start import** (Import starten) legt das Projekt als Entwurf an
und eine Session, die nach dem Key benannt ist, etwa „Project import:
walnut“, und deren erste Nachricht der Import-Prompt ist.

- **Er liest nur.** Die Session läuft im Modus agent, und kein Agent kann
  ihren Modus ändern. Ihr Agent liest den Ordner, nichts außerhalb davon, und
  die Historie des Repositorys über eine kurze Liste nur lesender
  Git-Befehle, einen nach dem anderen. Er ändert keine Datei und schreibt nur
  die Meilensteine und Slices des Entwurfs, ohne Karte. Er fragt dich nur über
  seine Rückfragekarte.
- **Ein Unterordner eines Repositorys.** Ist der Ordner ein Unterordner seines
  Git-Repositorys, liest der Agent nur diesen Ordner, heute und in seiner
  Historie: Git zeigt ihm nur die Commits, die den Ordner ändern, und von jedem
  nur den Teil des Ordners. Vom Rest des Repositorys sieht er nur die Namen
  seiner Branches und Tags, den Commit, auf den jeder zeigt, welcher Commit vor
  welchem kommt, und die Autoren der Commits des Ordners.
- **Zustände kommen als behauptet herein.** Eine Slice, die er geprüft nennt,
  bleibt nur geprüft, wenn die Commit-Prüfung dieses Relays für ihren Commit
  ok ergibt; sonst kommt sie als umgesetzt herein, mit der Notiz „claimed
  verified; not confirmed“.
- **Provider.** Ein Import läuft auf Copilot, OpenAI oder Claude SDK. Auf
  Copilot und OpenAI hat die Session keine Shell: Sie liest nur die Dateien
  des Ordners und von der Historie nur, was diese nennen, und sie legt keine
  Plankarte an. Die Abrechnung eines Claude-Imports lässt sich nicht auf den
  API-Key umstellen, bis sein Entwurf bestätigt oder verworfen ist.
- **Er braucht `relay_tool`** für die Session des Imports, ob Agent-Sessions
  an sind oder nicht. <kbd>Neu in 0.9.47</kbd> Schaltet **⚙️ Settings → Tools**
  (Einstellungen → Tools) es für den Provider aus (OpenAI-Sessions folgen der
  Spalte Global), wird der Import abgelehnt, und die Ablehnung nennt die
  Spalte, die du ändern musst.

**Die Karte des Imports.** Die Inbox zeigt je Import eine Karte mit den Zahlen
des Entwurfs, etwa „Import of walnut: 2 milestones, 5 slices (1 verified, 4
planned)“, und **Open** (Öffnen), **Open the session** (Session öffnen),
**Confirm** (Bestätigen) und **Discard** (Verwerfen). Eine Zeile sagt, wo der
Import steht: arbeitet noch, stellt eine Frage, oder hat aufgehört, bevor er
den Entwurf übergeben hat; die Seite des Entwurfs sagt dasselbe. Die Karte
ändert sich, sobald ein Turn des Imports endet, ohne Neuladen.

- **Confirm** erscheint erst, wenn der Agent den Entwurf übergeben hat. Es
  macht das Projekt aktiv.
- **Discard** fragt vorher und löscht den Entwurf.
- Sagst du ihm nach der Übergabe, er soll weitermachen, arbeitet der Import
  wieder, und **Confirm** wartet, bis er den Entwurf erneut übergibt. Eine
  Frage, die du ihm stellst, oder deine eigenen Änderungen am Entwurf nehmen
  die Übergabe nicht zurück.
- Nach **Confirm** oder **Discard** bekommt der Titel der Session
  „· confirmed“ oder „· discarded“, ihr Agent verliert die Rechte des Imports,
  und die Karte bietet **Archive the import session** (Import-Session
  archivieren) an.

Die Inbox eines gekoppelten Relays zeigt die Karte nicht.

<a id="paused"></a>

## Ein pausiertes Projekt

Die neue Session eines Agents auf einem pausierten Projekt wartet auf deine
Erlaubnis: eine Karte im Turn des Agents, **Allow** (Erlauben) oder **Deny**
(Ablehnen), mit einer zusätzlichen Zeile, die den Key des Projekts und das
Datum nennt, bis zu dem es pausiert ist. **Allow** startet diese eine
Session; **Deny** lehnt sie ab, und nichts wird angelegt. Ein
**Always allow** (Immer erlauben) gibt es dafür nicht, und die Inbox listet
die Karte wie jede andere Karte einer neuen Session.

Dein eigener New Chat, eine Session, die nach einer Kompaktierung, einem
Neustart oder einem Recycle weiterläuft, und das Verschieben einer Session in
das Projekt warten nicht. Ein Agent, der schon an dem Projekt arbeitet, wird
nicht gestoppt, und Schreibzugriffe auf ein pausiertes Projekt werden wie
bisher angenommen. Die Pause ist ein Halt, den du für deine Agents setzt,
keine Sicherheitsgrenze: Ein gekoppeltes Relay, dem du *Full* (Vollzugriff)
gegeben hast, kann dort trotzdem Sessions starten.

<a id="move"></a>

## Ein Projekt auf ein gekoppeltes Relay umziehen

Ein Projekt kann auf ein gekoppeltes Relay umziehen, allein auf deinen Wunsch.
Es geht ganz hinüber, in einem Schritt: Meilensteine, Slices, Links,
Verlauf und Prüfungen.
<kbd>Neu in 0.9.44</kbd> Nur die Heimat startet einen Umzug, durch ihren Besitzer: das
Relay, das das Projekt hält.

1. Öffne die Seite des Projekts, dann **⚙** für **Project settings**, dann
   **Home relay** (Heimat-Relay) und **Move to another relay…** (Auf ein anderes Relay
   umziehen…). Es fragt die gekoppelten Relays, listet die, die das Projekt
   nehmen können, und sagt, warum die anderen es nicht können: keine Antwort,
   ein älteres OAR, dieses Relay nicht gelistet, oder eine geänderte
   Identität, die unter **Remote relays** (Remote-Relays) zu bestätigen ist.
2. **Move** (Umziehen) fragt vorher.

Während das Projekt umzieht, sagt die Seite, wohin und seit wann, und das
Projekt ist hier nur lesbar. <kbd>Neu in 0.9.42</kbd> Sie sagt es unter ihrem Kopf, mit
**Resolve now** (Jetzt klären) und **Cancel move** (Umzug abbrechen), und das
**⚙** hat einen Punkt; vorher sagte es der Abschnitt der Einstellungen.
Agents lesen es weiter. <kbd>Neu in 0.9.44</kbd> Ihre Schreibzugriffe werden mit
`PROJECT_MOVING` abgelehnt, bis der Umzug abgeschlossen ist, und nichts
wartet; vorher wartete eine Slice-Änderung und landete einmal dort, wo das
Projekt am Ende war.
<kbd>Neu in 0.9.36</kbd> Solange der Besitzer des anderen Relays ihn nicht angenommen
hat, sagt die Seite das. Hat das andere Relay eine Stunde lang nicht
geantwortet, sagt die Seite, warum sie wartet.

- **Resolve now** fragt das andere Relay, was aus dem Umzug
  wurde: Hat es das Projekt genommen, schickt dich dieses Relay dorthin; hat
  sein Besitzer ihn abgelehnt oder hat es ihn nie bekommen, wird der Umzug
  abgebrochen und das Projekt bleibt hier, und der Grund einer Ablehnung
  erscheint in den Änderungen; lässt es sich noch nicht fragen, bleibt das
  Projekt im Umzug.
- **Cancel move** <kbd>Neu in 0.9.36</kbd> zieht den Umzug aus der
  Inbox des anderen Relays zurück und behält das Projekt hier.
- <kbd>Neu in 0.9.44</kbd> **Nur die Antwort des anderen Relays beendet einen Umzug**,
  nie dieses Relay allein. Solange sich jenes Relay nicht fragen lässt, weil
  es nicht mehr mit diesem gekoppelt ist oder ein OAR ohne Umzüge ausführt,
  solange es nicht antwortet, und auch sobald sein Besitzer **Accept**
  (Annehmen) gedrückt hat, bleibt das Projekt im Umzug: Jenes Relay hält
  vielleicht das Projekt, und ein Projekt hat eine Heimat. Die Seite sagt,
  warum sie wartet und was das Warten beendet: die Relays wieder koppeln,
  jenes Relay aktualisieren oder auf seine Antwort warten, dann
  **Resolve now** oder **Cancel move**. Vor 0.9.44 konnte **Cancel move** den
  Umzug hier allein beenden, was das Projekt auf beiden Relays ließ, wenn das
  andere es genommen hatte.

Danach zeigt das alte Relay auf das neue. Die Sessions, die an dem Projekt
arbeiten, folgen ihm dorthin, mit den Karten, die sie darunter abgelegt
haben. Agents, die das Projekt beobachtet haben, bekommen eine letzte
Nachricht mit dem neuen Relay. Lehnt das andere Relay das Projekt ab, oder
ist es beim Start des Umzugs nicht erreichbar, bleibt das Projekt, wo es war.
Ein Umzug ist höchstens 16 MiB groß.

<a id="accept"></a>

### Ein Projekt, das hierher umzieht <kbd>Neu in 0.9.36</kbd>

Zieht ein gekoppeltes Relay eines seiner Projekte auf dieses Relay um, zeigt
deine Inbox eine Karte **Move · waits on you** (Umzug · wartet auf dich):
Name und Key des Projekts, das Relay, von dem es kommt, ein Feld für einen
Grund, **Accept** und **Refuse** (Ablehnen). Nichts landet, bevor du annimmst.

- **Accept** holt das Projekt hierher, mit seinem ganzen Verlauf, sobald das
  andere Relay bestätigt, dass der Umzug noch offen ist. Lässt sich jenes
  Relay nicht fragen, oder nimmt es gerade keine Anfragen gekoppelter Relays
  an, sagt **Accept**, was davon, und die Karte bleibt.
- <kbd>Neu in 0.9.44</kbd> **Ein Relay ohne die Umzugsprüfung.** Nimmt das Relay, von
  dem das Projekt kommt, diese Prüfung nicht an, importiert **Accept** das
  Projekt nur, wenn die Identität jenes Relays ein OAR von vor der Prüfung
  zeigt. Antwortet es nicht, bleibt die Karte, und nichts zieht um; so zieht
  ein Projekt nie von einer Heimat weg, die nicht da ist.
- **Refuse** fragt vorher, lässt das Projekt auf dem anderen Relay und schickt
  ihm deinen Grund, falls du einen angegeben hast; jenes Relay zeigt ihn im
  Verlauf des Projekts.
- Ein Umzug, den das andere Relay zurückzieht, verlässt die Inbox von selbst.

Derselbe Umzug zweimal geschickt ergibt eine Karte; ein neuerer Umzug
desselben Projekts vom selben Relay ersetzt die ältere Karte. Ein Relay hält
höchstens 10 solcher Karten je gekoppeltem Relay; darüber hinaus lehnt es
einen neuen Umzug ab, und das Relay, von dem er kommt, sagt, warum. Ein
gekoppeltes Relay mit älterem OAR nimmt ein Projekt sofort, ohne Karte, wie
bisher; die Liste der Relays, auf die es umziehen kann, sagt das.

<a id="agents"></a>

## Was Agents von sich aus dürfen

Mit `relay_tool` listet und liest ein Agent die Projekte, nimmt sich die
nächste fertige Slice und bewegt Slices durch den Plan: geplant, fertig, in
Arbeit, umgesetzt und geprüft. Diese Schritte brauchen keine Einstellung und
zeigen keine Freigabekarte, auch nicht im Modus ask oder plan. Entwürfe
bleiben einem Agent verborgen, archivierte Projekte stehen nicht in seiner
Liste. Jeder Schreibzugriff zählt zum Schreiblimit des Agents und erscheint
in der Aktivität des Relays wie andere Schreibzugriffe von Agents.

- **Prüfen.** Eine Session kann keine Slice prüfen, die sie selbst umgesetzt
  hat; ebenso wenig eine Session, die von der umsetzenden Session gestartet
  wurde, oder eine weiter unten in dieser Linie. In einem Projekt mit
  Repository braucht das Prüfen den Commit, und das Relay prüft ihn im eigenen
  Checkout der prüfenden Session, so wie er zuletzt geholt wurde; die Prüfung
  beweist nicht, dass das Remote den Commit hat. <kbd>Neu in 0.9.38</kbd> Der Commit
  muss seine volle ID sein: Ein kurzer Hash wird abgelehnt, mit dem Hinweis
  auf `git rev-parse` für die volle ID, ebenso eine ID voller Länge, die auf
  12 oder mehr Nullen endet.
- **Eine Prüfung, die noch nicht antworten konnte**, weil die prüfende Session
  keinen Checkout hatte oder den Branch noch nicht geholt hatte, lässt die
  Slice geprüft, mit ausstehender Prüfung. Das Relay der prüfenden Session
  führt sie im selben Checkout stündlich erneut aus, eine Woche lang, gezählt
  ab dem Moment, in dem das Relay des Projekts die Prüfung angenommen hat,
  und das Projekt zeigt das erste echte Ergebnis. Ein Fehlschlag lässt die
  Slice geprüft, zählt sie aber nicht mehr zum Fortschritt. <kbd>Neu in 0.9.38</kbd>
  Ein Agent kann einen ausstehenden Commit sofort prüfen lassen: Nach einem
  Fetch in einem Checkout des Repositorys sendet er `verified` erneut an die
  Slice. Nur ein ok wird gespeichert; jedes andere Ergebnis antwortet
  unverändert mit einer Notiz zum Grund, nie mit einer Ablehnung.
- **Vor den Abhängigkeiten prüfen.** <kbd>Neu in 0.9.38</kbd> Eine Slice, deren
  Abhängigkeiten nicht alle geprüft sind, lässt sich trotzdem prüfen; die
  Antwort nennt die offenen Abhängigkeiten, und die Slice bekommt die Warnung
  `verified_before_dependency`.
- **Eine Slice, die eine andere Session hält.** <kbd>Neu in 0.9.44</kbd> Ein Agent kann
  keine Slice beanspruchen, die unter einer anderen Session in Arbeit ist: Er
  wird mit 409 `PROJECT_CLAIMED` abgelehnt, mit dem Namen der haltenden
  Session. Du kannst eine solche Slice mit
  [**Release claim…**](#release-claim) zurück auf fertig geben.
- **Mit der gelesenen Version schreiben.** <kbd>Neu in 0.9.44</kbd> Ein Agent kann die
  Version, die er gelesen hat, mit einem Zustandswechsel, einem Ersetzen der
  Notizen, einem Verschieben oder einem Umbenennen mitgeben. Haben sich Slice,
  Meilenstein oder Projekt inzwischen geändert, wird nichts geschrieben, und
  der Agent bekommt, wer es geändert hat und wann, bei einem Schreibzugriff
  auf eine Slice mit der Slice, wie sie jetzt ist, mit 409 `PROJECT_CONFLICT`. Siehe die
  [Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#projects).
- **Das Repository vorschlagen.** <kbd>Neu in 0.9.38</kbd> Ein Agent schlägt das
  Repository des Projekts mit `update_project` vor; du bestätigst es. Siehe
  [Das Repository vorschlagen](#repo-proposal).
- **Der erste Prompt einer Session.** Eine Session, die an einem Projekt
  arbeitet, bekommt mit ihrem ersten Prompt eine kurze Notiz, nur für das
  Modell: Projekt, Meilenstein, Slice und Zustand, und das Relay des Projekts.
  Sie wird nicht gespeichert, daher zeigt die Konversation den Prompt so, wie
  du ihn geschrieben hast. <kbd>Neu in 0.9.36</kbd> Eine Session, deren Worker Prompts
  über seine eigene Verbindung annimmt, bekommt die Notiz ebenfalls, und die
  [ständigen Regeln](#rules) des Projekts folgen ihr.
- **Warnungen und Verbrauch.** <kbd>Neu in 0.9.36</kbd> Agents sehen die Warnungen des
  Projekts und den Verbrauch dieser und der letzten Woche in `read_project`.
- **Eine Slice verschieben.** <kbd>Neu in 0.9.37</kbd> Ein Agent verschiebt eine Slice
  mit `update_project` in einen anderen Meilenstein, mit deiner Erlaubnis
  (siehe [Was deine Erlaubnis braucht](#rights)). Ein Verschieben zwischen
  Meilensteinen zählt als Änderung der Slice; ein Verschieben innerhalb ihres
  Meilensteins ändert nur die Reihenfolge. Die Historie hält eine Zeile je
  Verschieben, unter dem Meilenstein, in den die Slice kam.
- **Karten unter ihrer Slice abgelegt.** Asks, Rückfragen und Plankarten,
  die eine Session macht, während sie an einem Projekt arbeitet, werden beim
  Entstehen unter dieser Slice abgelegt und bleiben dort, wenn die Session
  weiterzieht.
- **Eine Slice als merged markieren.** <kbd>Neu in 0.9.40</kbd> Eine Session markiert
  eine umgesetzte oder geprüfte Slice mit dem Recht zu planen als merged;
  siehe [Die Merged-Markierung](#merged).
- **Eine Frage als Plan-Stub.** <kbd>Neu in 0.9.40</kbd> Ein Agent mit dem Recht zu
  planen kann seinen eigenen Ask als geplante Slice im ersten geparkten
  Meilenstein des Projekts ablegen, mit dem Key `ps-NNNN`. Siehe
  [Plan-Stubs](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#stubs).
- **Ein großes Projekt kurz gelesen.** <kbd>Neu in 0.9.40</kbd> `read_project` mit
  `view: "compact"` gibt je Meilenstein Key, Titel, Zustand und die Zahl der
  Slices, und je Slice Key, Titel, Zustand, die Session, die sie beansprucht
  hat, und die Arten ihrer Warnungen. Eine volle Antwort über 100.000 Zeichen
  sagt das ganz oben und nennt die kompakte Ansicht.
  <kbd>Neu in 0.9.46</kbd> Die kompakte Ansicht zeigt die Version jeder Slice, und
  `read_project` mit `slice` liest genau diese eine Slice vollständig (ihre
  Version, Notizen, Links, Abhängigkeiten mit ihrem Zustand, die Session, die
  sie beansprucht, und Warnungen), zusammen mit dem Kopf des Projekts und dem
  Meilenstein der Slice.
- **Etwas an die Notizen einer Slice anhängen.** <kbd>Neu in 0.9.40</kbd> Ein Agent
  hängt einen datierten Absatz, gezeichnet mit seiner Session, ans Ende der
  Notizen einer Slice. Das braucht kein Recht, die Anhänge zweier Agents
  landen beide, und einer, der die Notizen über 20.000 Zeichen brächte, wird
  mit dem verbleibenden Platz abgelehnt.
- **Einen Meilenstein umbenennen.** <kbd>Neu in 0.9.40</kbd> Ein Agent ändert Key,
  Titel oder Ziel eines Meilensteins mit dem Recht zu planen; ein
  abgeschlossener Meilenstein behält seinen Key.
- **Einen umgesetzten Commit berichtigen.** <kbd>Neu in 0.9.40</kbd> Ist die Session
  weg, die eine Slice auf umgesetzt gesetzt hat, schickt eine andere Session
  mit dem Recht zu planen den Commit erneut, mit einer Notiz zum Warum. Die
  Slice bleibt die ihres Umsetzers, der Eintrag nennt, wer berichtigt hat,
  und die Historie hält Commit und Branch davor und danach. Eine Session, die
  eine Slice berichtigt hat, darf sie nicht prüfen, auch nicht, nachdem du sie
  wieder geöffnet hast; du darfst. Eine geprüfte Slice wird so nicht
  geändert.

<a id="owner-verifies"></a>

## Slices, die du selbst prüfst

Auf einer Slice mit der Markierung „owner verifies“ prüft das „verified“
eines Agents nichts: Es legt eine Karte **Verify · waits on you** (Bestätigen
· wartet auf dich) in deine Inbox auf dem Relay, das das Projekt hält. Die
Karte zeigt das Projekt, die Slice, die fragende Session, und Notiz, Commit
und Commit-Prüfung des Agents als reinen Text, nie als Formatierung oder
Links.

- **Verify** setzt die Slice auf von dir geprüft, mit der Session als der,
  die es vorgeschlagen hat.
- **Reject** fragt nach einer Notiz mit dem Grund und schickt die Slice zurück
  in Arbeit.

Nur du kannst sie beantworten: Agents, das Token der `oar`-CLI und gekoppelte
Relays können es nicht. Der fragende Agent erfährt deine Entscheidung, wenn er
auf jenem Relay läuft. Solange eine Karte wartet, lässt sich die Slice nicht
noch einmal als geprüft markieren. Wird die Slice inzwischen wieder geöffnet
oder verworfen, verschwindet die Karte. Hat sich die Slice geändert, nachdem
die Karte gezeichnet wurde, <kbd>Neu in 0.9.37</kbd> auch durch ein Verschieben in einen
anderen Meilenstein, wird deine Antwort abgelehnt und die Karte mit dem
aktuellen Stand neu gezeichnet. Die Inbox eines gekoppelten Relays zeigt die
Karte nur lesbar, mit **Open there**.

<a id="rights"></a>

## Was deine Erlaubnis braucht

Drei Agent-Rechte stehen neben **Create session groups** (Session-Gruppen
anlegen) unter **⚙️ Settings → Relays → Agent sessions**:

| Recht | Was es abdeckt |
|---|---|
| **Create projects** (Projekte anlegen) | ein Projekt anlegen |
| **Plan milestones and slices** (Meilensteine und Slices planen) | Name oder Ziel eines Projekts ändern, Meilensteine und Slices hinzufügen oder umordnen, <kbd>Neu in 0.9.37</kbd> eine Slice in einen anderen Meilenstein verschieben, eine Slice verwerfen, eine verworfene zurückholen, die Notizen einer Slice ändern; <kbd>Neu in 0.9.40</kbd> einen Meilenstein umbenennen, eine Slice als merged markieren, eine Frage als Plan-Stub ablegen, den umgesetzten Commit einer Slice berichtigen, wenn ihr Umsetzer weg ist; <kbd>Neu in 0.9.45</kbd> eine [Pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#project) mit einem Projekt verknüpfen |
| **Close, park and unpark milestones** (Meilensteine abschließen, parken und wieder aufnehmen) | einen Meilenstein abschließen, und <kbd>Neu in 0.9.36</kbd> einen parken und wieder aufnehmen; <kbd>Neu in 0.9.37</kbd> mit dem Recht zu planen eine Slice aus einem offenen Meilenstein in einen geparkten verschieben, da die Slice dann nirgends zählt |

<kbd>Neu in 0.9.44</kbd> Ein Agent eines gekoppelten Relays schließt nie einen
Meilenstein ab und ändert nie Name oder Ziel eines Projekts, das hier gehalten
wird, welche Rechte sein Relay auch gewährt hat: Er wird mit
`PROJECT_OWNER_ONLY` abgelehnt. Siehe
[Projekte auf einem gekoppelten Relay](#paired).

Jedes steht auf **Ask** (Fragen) oder **Always allow**, wie
[Create session groups](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups). **Ask**
zeigt eine Karte im Turn des Agents mit **Allow once** (Einmal erlauben),
**Allow for this session** (Für diese Session erlauben), **Always allow** und
**No** (Nein). Ein Aufruf, der mehrere Rechte braucht, fragt sie nacheinander,
bevor etwas geschrieben wird; das erste **No** beendet ihn, und nichts wird
geändert. Ohne deine Erlaubnis wird nichts geschrieben. Siehe
[Einstellungen](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays).

**Was deins bleibt.** Agents können diese Rechte nicht ändern, ein Projekt
nicht pausieren, archivieren, umziehen oder löschen, sein Repository und
seine ständigen Regeln nicht ändern, keinen Entwurf bestätigen und keine
geprüfte Slice wieder öffnen. <kbd>Neu in 0.9.38</kbd> Sie können ein Repository
vorschlagen; nur du bestätigst es. <kbd>Neu in 0.9.40</kbd> Auch die Stub-Untergrenze
des Projekts (`stubFloor`) gehört dir allein; die Seite hat kein Feld dafür, du
setzt sie mit `PATCH /api/projects/:id`. <kbd>Neu in 0.9.41</kbd> Sie nimmt nur eine
ganze JSON-Zahl ab 0: `true`, `"12"` oder `""` werden abgelehnt, wie schon
`-1` und `1.5`, und `null` setzt sie auf 0 zurück.

<a id="paired"></a>

## Projekte auf einem gekoppelten Relay

Dieselben Aktionen wirken auf die Projekte eines gekoppelten Relays. Das
Relay, das ein Projekt hält, liest es, entscheidet und schreibt; das
aufrufende Relay behält nie eine Kopie.
<kbd>Neu in 0.9.44</kbd> Jenes Relay ist die eine Heimat des Projekts, und ein
Schreibzugriff von einem anderen Relay geht dorthin oder nirgendwohin.

- **Eine Erwähnung öffnet sie.** Die Projekte eines gekoppelten Relays stehen
  einer Session offen, sobald du jenes Relay darin erwähnst (`@name`). Eine
  Session, die an einem Projekt eines gekoppelten Relays arbeitet, erreicht
  dieses Projekt ohne Erwähnung, aber kein anderes Projekt dort.
- **Die Stufe der Kopplung gilt zuerst:** *Read only* (Nur lesen) reicht zum
  Lesen, *Read and prompt* (Lesen und Prompts senden) für Änderungen an Slices
  und vorgeschlagene Regeln, *Full* für Änderungen am Projekt selbst. Ein
  gekoppeltes Relay auf *Read only* lässt die Agents dieses Relays seine
  Projekte lesen, nicht ändern.
- **Die eigene Stufe der Heimat gilt auch.** <kbd>Neu in 0.9.45</kbd> Das Relay, das ein
  Projekt hält, hält die Projektaufrufe eines gekoppelten Relays auf seine
  eigene Stufe unter **Agents may** (Agents dürfen) für jenes Relay, egal was
  das aufrufende Relay erlaubt: Das Lesen (`list_projects`, `read_project`,
  `next_slice`, die Aktivität und die Commit-Prüfungen eines Projekts, die
  Herkunft einer Session) braucht *Read only*; `update_slice`,
  `propose_rule` und das Ergebnis einer Commit-Prüfung brauchen *Read and
  prompt*; `update_project` braucht *Full*. Ein Projekt umziehen,
  Beanspruchungen freigeben und eine Gruppe anhängen betreffen nur die eigenen
  Beanspruchungen, Umzüge, Projekte und Gruppen des aufrufenden Relays und
  brauchen keine Stufe. Unter der Stufe lautet die Antwort
  `REMOTE_RELAY_FORBIDDEN`, mit der Berechtigung und der nötigen Stufe, und
  nichts wird gelesen oder geändert. Eine Kopplung, die auf dem Relay des
  Projekts auf *Read only* oder *Read and prompt* steht, lehnt also jetzt
  Projektänderungen ab, die 0.9.44 durchgelassen hat.
- **Zwei Schritte bleiben dir vorbehalten.** <kbd>Neu in 0.9.44</kbd> Ein Agent eines gekoppelten
  Relays schließt nie einen Meilenstein ab und ändert nie Name oder Ziel des
  Projekts auf dem Relay, das es hält, welche Rechte sein Relay auch gewährt
  hat. Der Aufruf wird mit 403 `PROJECT_OWNER_ONLY` abgelehnt, bevor eine
  Karte erscheint oder etwas gesendet wird, und nichts ändert sich. Er darf
  weiterhin ein Repository vorschlagen, das du bestätigst, mit dem Recht zum
  Anlegen ein Projekt anlegen, und mit dem Recht zum Abschließen, Parken und
  Wiederaufnehmen Meilensteine parken und wieder aufnehmen und eine Slice in
  einen geparkten verschieben. Die Agents auf dem eigenen Relay des Projekts
  behalten beide Schritte mit ihren Rechten, und du schließt ab und benennst
  um auf der Projektseite jenes Relays (**Open there**).
- **Antwortet das andere Relay nicht**, <kbd>Neu in 0.9.44</kbd> schlägt ein
  Schreibzugriff sofort fehl, mit 503 `PROJECT_HOME_OFFLINE`, das das Relay
  nennt und wann es zuletzt gesehen wurde, und nichts wird auf diesem Relay
  gesendet, geändert oder behalten. Lesezugriffe schlagen ebenso fehl: Keine
  Kopie wird als aktuell ausgegeben. Ein Schreibzugriff, der gesendet wurde
  und keine Antwort bekam, ist dort vielleicht schon angewendet: Der Agent
  erfährt, dass sein Ergebnis unbekannt ist, und liest das Projekt, bevor er
  wieder schreibt. Vor 0.9.44 wartete eine Slice-Änderung, die keine Erlaubnis
  von dir brauchte, auf diesem Relay und wurde zugestellt, sobald jenes Relay
  wieder da war.
- **Änderungen, die ein älteres OAR eingereiht hat**, <kbd>Neu in 0.9.44</kbd> auf
  diesem Relay werden weiterhin zugestellt, jede einmal und der Reihe nach,
  und ein neuer Schreibzugriff auf jenes Projekt wird abgelehnt, bis sie
  draußen sind. Eine, die dort abgelehnt wurde oder nach 14 Tagen noch wartet,
  wird der Session, die sie gemacht hat, einmal mitgeteilt, wenn sie noch
  offen ist.
- **Was das andere Relay erfährt.** Für seine Projektseite darf das Relay,
  das ein Projekt hält, fragen, welche Sessions hier es tragen: den Titel
  jeder einzelnen, ob sie arbeitet oder ruht und wann sie zuletzt aktiv war,
  und die Arten der Karten, auf die sie wartet, mit Slice und Alter; nie den
  Text einer Karte. <kbd>Neu in 0.9.36</kbd> Dazu kommen die Tokens und Kosten der
  Turns, die diese Sessions unter dem Projekt liefen, als Zahlen je Slice,
  Woche und Provider, ohne Session, Turn oder Text. Sind Aufrufe gekoppelter
  Relays aus, erfährt es nichts.
- **Eine Session auf einem gekoppelten Relay, ein Projekt hier.**
  <kbd>Neu in 0.9.40</kbd> Ein Agent verknüpft eine Session auf einem gekoppelten Relay
  mit `project_relay: "this"` mit einem Projekt, das dieses Relay hält, für
  eine Session, die seine Unterhaltung dort gestartet hat; das gekoppelte
  Relay nimmt diese Verknüpfung nur vom eigenen Relay des Projekts an. Die
  eigenen Sessions eines gekoppelten Relays werden von jenem Relay aus
  verknüpft. Danach zählen die Turns der Session im Verbrauch des Projekts,
  und ihre Slices zeigen die Session. Ihre Commit-Prüfungen laufen auf ihrem
  eigenen Relay, in ihrem Ordner: Ein Ordner, der kein Checkout des
  Repositorys ist, ergibt eine ausstehende Prüfung, und die Antwort nennt die
  Ursache (`no_checkout`, `not_a_repo`).

Ein gekoppeltes Relay, das noch 0.9.34 ausführt, hat keine Projekte. Seine
Zeile unter **Projects** lautet *unavailable (OAR too old)*, und die
Projektaktionen eines Agents dort werden abgelehnt. <kbd>Neu in 0.9.36</kbd> Ein
gekoppeltes Relay, das noch 0.9.35 ausführt, nimmt ein Projekt, das zu ihm
umzieht, sofort, ohne **Accept**; es lässt ein Parken weg und lehnt ein
Projekt mit einem geparkten Meilenstein ab, das zu ihm umzieht.
<kbd>Neu in 0.9.37</kbd> Ein gekoppeltes Relay mit älterem OAR, das ein Projekt hält,
lehnt das Verschieben einer Slice durch einen Agent ab, mit „the home relay is
older: slices.move was not applied“; die übrigen Änderungen desselben Aufrufs
werden dort gemacht.
<kbd>Neu in 0.9.38</kbd> Ein gekoppeltes Relay mit älterem OAR, das ein Projekt hält,
nimmt keinen Repository-Vorschlag an: Der Aufruf wird mit „the home relay is
older: the repository proposal was not applied“ beantwortet, und seine
übrigen Änderungen werden dort gemacht. Eine Session auf einem gekoppelten
Relay, das noch 0.9.37 ausführt, erfährt nicht, wenn du eine Slice wieder
öffnest, an der sie gearbeitet hat.
<kbd>Neu in 0.9.40</kbd> Ein gekoppeltes Relay, das noch 0.9.39 ausführt und ein
Projekt hält, nimmt keine Umbenennung eines Meilensteins, keine angehängte
Notiz und keine Merged-Markierung an: Der Aufruf antwortet, dass das
Heimat-Relay älter ist und es nicht angewendet wurde, und seine übrigen
Änderungen werden dort gemacht. Ein kompaktes Lesen seines Projekts kommt
trotzdem kompakt zurück, von diesem Relay aus der vollen Antwort jenes Relays
gemacht. Eine Session darauf wird nicht mit `project_relay: "this"` mit einem
Projekt dieses Relays verknüpft; verknüpfe sie von der Seite jenes Relays aus.
<kbd>Neu in 0.9.44</kbd> Ein Schreibzugriff mit einer `version` an ein gekoppeltes
Relay, das 0.9.43 oder älter ausführt, wird hier mit 409
`PROJECT_HOME_OUTDATED` abgelehnt, da jenes Relay sie nicht prüfen kann, und
nichts wird gesendet: Lass die Version weg oder aktualisiere jenes Relay.

<a id="remote-page"></a>

### Das Projekt eines gekoppelten Relays hier <kbd>Neu in 0.9.45</kbd>

Das Projekt eines gekoppelten Relays öffnet sich auf seiner Seite in den
Projekten dieses Relays, gelesen von seiner Heimat, dem Relay, das es führt.
Dafür muss jenes Relay auf 0.9.45 oder neuer laufen; bei einem älteren behält
die Zeile **Open there**. Ein Link mit `?project=<id>&relay=<relay id>`
öffnet eine solche Seite.

- **Dieselben Bedienelemente wie in der Heimat.** Du filterst, sortierst um,
  legst Meilensteine und Slices an und änderst sie, verschiebst eine Slice,
  parkst einen Meilenstein und nimmst ihn wieder auf, bestätigst und lehnst
  ab, beantwortest eine vorgeschlagene Regel, prüfst einen Commit erneut und
  hängst eine Gruppe an oder löst sie, wie auf der eigenen Seite der Heimat.
  Jede Änderung geht mit der Version, die du gesehen hast, an die Heimat, und
  die Heimat entscheidet; eine Änderung, die dort zwischendurch gemacht wurde,
  wird abgelehnt wie auf ihrer eigenen Seite. Was die Heimat nicht erlaubt,
  wird nicht gezeigt: Steht dieses Relay dort auf *Read only* oder wurde es
  nur einseitig hinzugefügt, ist die Seite schreibgeschützt.
- **Was bei der Heimat bleibt.** Die Projekteinstellungen und das Abschließen
  eines Meilensteins erledigst du auf der Seite der Heimat: **Do this on**
  (Auf … erledigen) mit dem Namen der Heimat öffnet sie.
- **Wenn die Heimat nicht antwortet**, wird die Seite so ausgegraut, wie sie
  zuletzt gelesen wurde, *Its home relay is offline: shown as it was,
  read-only.* Eine Änderung, deren Antwort nicht kam, wird unter derselben ID
  noch einmal gesendet und so höchstens einmal angewandt; ist ihr Ergebnis
  weiter unbekannt, liest die Seite das Projekt sofort neu.
- **Aktuell.** Die Seite liest die Heimat alle 30 Sekunden neu, solange sie
  sichtbar ist, und wenn der Browser wieder online ist. Zeitangaben zählen
  nach der Uhr der Heimat. Die eigenen Sessions dieses Relays unter **Running
  now** werden hier gelesen.
<a id="same-name"></a>

### Gleicher Name auf zwei Relays <kbd>Neu in 0.9.44</kbd>

Die Projekte jedes Relays bleiben seine eigenen: Nichts zieht um, jedes
Projekt behält seine eigene ID, und nichts wird zusammengeführt. Einmal je
gekoppeltem Relay vergleicht dieses Relay seine Projekte mit der Liste jenes
Relays. Derselbe Key oder derselbe Name, Groß- und Kleinschreibung und
Leerzeichen am Rand außer Acht gelassen, ergibt ein Paar; Entwürfe,
archivierte und umziehende Projekte bleiben auf beiden Seiten außen vor.

Die Paare, die es findet, erscheinen als eine Karte **Same name** (Gleicher
Name) in der Inbox dieses Relays, nie auf einem gekoppelten Relay: bis zu 20
Paare, jedes mit dem Namen des anderen Relays und Key und Name auf jeder
Seite, dann wie viele weitere. Die Karte informiert dich nur; ihr einziger
Knopf ist **Dismiss**. Eine geschlossene Karte kommt nur wieder,
wenn ein später gekoppeltes Relay Paare bringt, die vorher nicht gefunden
wurden. Ein Relay, das sich noch nicht fragen lässt, weil es offline ist,
einseitig hinzugefügt wurde, seine Identität festgehalten wird oder es ein
älteres OAR ausführt, wird etwa alle zehn Minuten erneut versucht, bis es
antwortet, danach nicht mehr.

<a id="watching"></a>

## Ein Projekt beobachten

Ein Agent kann `project_changed` für ein Projekt abonnieren und wird geweckt,
wenn eine Slice ihren Zustand ändert, <kbd>Neu in 0.9.37</kbd> oder in einen anderen
Meilenstein verschoben wird, ein Meilenstein abgeschlossen wird oder das
Projekt pausiert oder fortgesetzt wird, hier oder von einem gekoppelten Relay
aus. <kbd>Neu in 0.9.36</kbd> Eine neue Warnung weckt ihn ebenfalls, einmal. Die
Nachricht nennt Keys, IDs, den alten und den neuen Zustand und wer die
Änderung gemacht hat, nie einen Titel oder eine Notiz:

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) ready → in_progress, by an agent on the project's home relay
```

<kbd>Neu in 0.9.37</kbd> Eine Slice, die in einen anderen Meilenstein verschoben wurde,
nennt den Meilenstein, den sie verlassen hat, und den, in den sie kam, per
Key; ein Verschieben innerhalb ihres Meilensteins weckt niemanden:

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) moved from milestone "m1" to milestone "m2" (<milestone id>), by the owner
```

Ein Beobachter, dessen Relay ein älteres OAR ausführt, liest ein solches
Verschieben als Warnung an der Slice
(`… warning on slice "parser" (<slice id>), by the owner`); ein Update jenes
Relays zeigt das Verschieben.

<kbd>Neu in 0.9.38</kbd> Eine Commit-Prüfung wird gemeldet, sobald sie
`commit_pending` ist, nicht während sie weniger als 2 Stunden aussteht, und
`verified_before_dependency` wird einmal gemeldet. Ein Wiederöffnen kommt als
Zustandswechsel. Ein Beobachter auf 0.9.37 liest die neuen Warnungen unter
ihren Namen, zum Beispiel `warning verified_before_dependency on slice "parser" (<slice id>)`.

Ein solches Abonnement beobachtet nur dieses Projekt und zeigt keine
Freigabekarte. Das Löschen des Projekts beendet es, mit einer letzten
Nachricht, die das sagt; ein Projekt, das auf ein anderes Relay umzieht,
beendet es ebenso, wobei die letzte Nachricht das Relay nennt, das es jetzt
hält. Siehe [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/projects/">oar.sh/de/docs/agents-together/projects/</a>. Änderungen hier werden überschrieben.</sub>
