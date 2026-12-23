<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-plan-board) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Hat ein Agent im Modus *plan* einen Plan, zeigt OAR ihn mit einem Board: dem
Plantext und ein paar Buttons, die entscheiden, wie es weitergeht. Du liest den
Plan und lässt ihn dann entweder ausführen oder übernimmst selbst. Über das
Board wird ein Plan zu Arbeit, ohne dass du etwas neu tippen musst.

Das Board trägt bei jedem Provider die Überschrift **Plan ready for review** (Plan bereit zur Prüfung). Es sitzt
in der Antwort des Agents, unter dem Text und über ihren Anhängen und
Tool-Zeilen. Solange der Turn noch läuft, sitzt es in der Blase des laufenden
Turns und wandert in die Antwort, wenn die Antwort ankommt. Enthält die Antwort
den Plan schon, wird der Plan einmal gezeigt, als Antwort, und das Board fügt
nur seine Buttons hinzu.

Was der Modus *plan* ist und wie streng sich jeder Provider daran hält, steht
unter [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29).

<a id="actions"></a>

## Die Buttons

Die Buttons kommen bei jedem Provider in dieser Reihenfolge:

| Button | Was er tut |
|---|---|
| **Approve plan** (Plan genehmigen) <kbd>Neu in 0.9.20</kbd> | Markiert den Plan als genehmigt, ohne die Arbeit zu starten. Sendet für dich eine Nachricht: „Plan approved by the user. Do not implement. Finish only the plan-only steps you were given, then stop.“ Dieser eine Turn läuft im Modus *agent*, weil *plan* Schreiben blockiert und das Plandokument vielleicht einen Commit braucht. Die Session bleibt in *plan*, deine nächste Nachricht plant also wieder. |
| **Implement in autopilot** (Im Autopilot umsetzen) | Sendet für dich eine Nachricht im Modus *autopilot*: „Please implement the approved plan now.“ Der Eingabebereich wechselt auf **Autopilot**. |
| **Stop here and prompt myself** (Hier aufhören, ich prompte selbst) | Sendet für dich eine Nachricht im Modus *agent*: „I approved the plan. Let's proceed interactively with implementation.“ Der Eingabebereich wechselt auf **Agent**. |
| **Stop here** (Hier aufhören) | Schließt das Board. Sendet nichts und lässt den Modus, wie er ist (weiter *plan*). |

Die Nachrichten erscheinen im Verlauf als deine eigenen Nachrichten und
laufen als gewöhnliche Turns. Sie nutzen das zuletzt verwendete Modell der
Konversation. <kbd>Neu in 0.9.20</kbd> Sie tragen nur ihre Zeile, nicht den Plan: Die
Session hat den Plan geschrieben und kennt ihn schon. Karten, die noch
warteten, als das Relay auf 0.9.20 aktualisiert wurde, bekommen ebenfalls
**Approve plan**.

Auf dem Board gibt es kein Feld für Anweisungen. Um den Plan zu ändern, tipp
wie gewohnt eine Nachricht in den [Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29), etwa „Lass Schritt 3 weg
und nimm stattdessen den vorhandenen Helper“. Steht der Eingabebereich noch auf
**Plan**, überarbeitet der Agent den Plan, und ein neues Board kann folgen.

Ein Board nimmt eine Wahl an. Nach deinem Klick weichen die Buttons einer
Zeile, die sagt, was gewählt wurde, etwa `Chosen: Implement in autopilot`. Der
Plan bleibt in der Antwort. Wurde das Board ohne erfasste Wahl geschlossen,
lautet die Zeile `Dismissed` oder `Closed`. In einer [geteilten Nur-Lese-Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#viewer) werden die
Buttons nicht gezeigt.

<a id="waiting"></a>

## Solange das Board offen ist

Bei Claude, DeepSeek und Copilot wartet der Agent nicht. Das
Plan-Tool wird absichtlich abgelehnt, damit der Agent nicht einfach mit der
Umsetzung weitermacht, und der Agent wird angewiesen, den Turn mit einer kurzen
Schlussnachricht zu beenden: Deine Entscheidung kommt als neue Nachricht. Bei
Cursor und Grok entsteht das Board aus der fertigen Antwort, der Turn ist also
schon vorbei. In jedem Fall ist der Turn vorbei, wenn du das Board siehst, und
die Konversation ist untätig.

Das Board hat kein Zeitlimit, und nichts schließt es von selbst. Es bleibt, bis
du einen Button nutzt oder die Konversation löschst. Eine normale Nachricht zu
tippen schließt es nicht, und seine Buttons funktionieren danach weiter. Die
Konversationsliste zeigt für ein offenes Board keinen besonderen Zustand: Die
Farbe des Titels folgt der Session, wie unter [Die Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29) beschrieben.

Drückst du einen Button, während der Plan-Turn noch läuft, steuert seine
Nachricht nicht in diesen Turn nach: Sie wartet und läuft als eigener Turn,
sobald der Plan-Turn beendet ist.

Jedes am Relay angemeldete Gerät kann auf das Board antworten, und jede offene
Seite aktualisiert sich. <kbd>Neu in 0.9.20</kbd> Das Board steht auch in der
[Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#plan-cards), mit denselben Buttons. Die
erste Antwort gewinnt: Eine zweite wird abgelehnt,
weil das Board nicht mehr offen ist.

<a id="recognized"></a>

## Wie ein Plan erkannt wird

Ein Plan-Board kommt aus einer von zwei Quellen:

- **Das eigene Plan-Tool des Providers.** Der Agent ruft es auf, wenn er mit
  dem Planen fertig ist. OAR nimmt den Plantext aus dem Aufruf.
- **Der Text der Antwort.** Hat der Provider kein Plan-Tool oder lieferte das
  Tool keinen Text, sieht sich OAR die letzte Antwort eines Turns im Modus
  *plan* an. Beginnen mindestens zwei Zeilen mit `- `, `* ` oder einer Zahl
  und einem Punkt (`1. `), wird die Antwort als Plan behandelt, und ihr Text
  wird zum Board. Führende Leerzeichen spielen keine Rolle, eingerückte Zeilen
  zählen also. Ein Plan in Fließtext bekommt kein Board.
  <kbd>Neu in 0.9.26</kbd> Diese Regel gilt bei Claude, Claude API und DeepSeek nicht
  mehr; siehe [unten](#hand-over-only).

Jeder Turn bekommt höchstens ein Board.

<a id="hand-over-only"></a>

### Claude, Claude API und DeepSeek: nur eine Übergabe <kbd>Neu in 0.9.26</kbd>

Bei Claude, Claude API und DeepSeek kommt ein Board nur aus einem Plan, den
der Agent mit seinem Plan-Tool übergibt. Eine Antwort in *plan*, die ohne
Übergabe endet, bekommt kein Board, auch wenn eine Liste darin steht. So hat
eine Session, die in *plan* bleibt, nicht mehr unter jeder Statusantwort
Buttons. Boards, die eine frühere Version aus solchen Antworten gemacht hat,
bleiben offen, bis du einen Button nutzt.

<a id="long-plans"></a>

## Lange Pläne <kbd>Neu in 0.9.26</kbd>

Das Board zeigt den ganzen Plan, bis zu 200.000 Zeichen. Ein längerer Plan
wird gekürzt, wo möglich an einem Zeilenumbruch, und endet mit einer Zeile,
die sagt, wie viel fehlt und, wenn der Agent eine genannt hat, in welcher
Datei der ganze Plan steht. Ein Schnitt in einem Codeblock schließt den Block
zuerst, damit diese Zeile nicht als Code erscheint. Vor 0.9.26 wurde jeder
Plan bei 12.000 Zeichen gekürzt, ohne Hinweis.

<a id="by-provider"></a>

## Nach Provider

| Provider | Board kommt aus | Wann |
|---|---|---|
| GitHub Copilot und OpenAI | Dem Exit-Plan-Aufruf der Runtime, sonst dem Antworttext | Die Textregel gilt in *plan* und in *ask*, wenn in diesem Turn keine Aktion genehmigt wurde, die etwas ändert |
| Claude | Nur dem Plan-Tool von Claude (`ExitPlanMode`) | Immer, wenn der Agent einen Plan übergibt. <kbd>Neu in 0.9.26</kbd> Die Textregel gilt nicht mehr; vorher galt sie in *plan* |
| Claude API <kbd>Neu in 0.9.18</kbd> | Wie Claude | Wie Claude |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude | Wie Claude |
| Claude Cloud | Kein Board | Ein [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29)-Chat hat keine Relay-Modi |
| Cursor | Nur dem Antworttext | Nur *plan*. Siehe [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29) |
| Grok | Nur dem Antworttext | Nur *plan*. Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29) |
| OpenAI Image | Kein Board | Modi haben dort keine Wirkung |

Bei Claude, Claude API und DeepSeek wird ein Plan, der als Dateipfad statt
als Text kommt, aus dieser Datei gelesen. Lässt sich kein Plantext finden,
wird der Agent angewiesen, den vollständigen Plan als letzte Nachricht noch
einmal zu schreiben. <kbd>Neu in 0.9.26</kbd> Diese Antwort steht dann auf dem Board für
den Plan; vorher bekam die Textregel ihre Chance.

<a id="plan-only"></a>

## In einer Plan-only-Session <kbd>Neu in 0.9.20</kbd>

Eine [Plan-only-Session](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#plan-only) ist gegenüber
Agents in *plan* gesperrt. Ihr Board markiert **Approve plan** als empfohlenen
Button. Vor **Implement in autopilot**, **Implement with autopilot fleet** und
**Stop here and prompt myself**, die *plan* verlassen, fragt es:

```text
This session is plan-only. Implement in autopilot leaves plan mode. Go on?
```

**Approve plan** und **Stop here** fragen nie. Die Sperre bleibt nach deiner
Bestätigung bestehen; nur der Modus der Session ändert sich.

<a id="notifications"></a>

## Benachrichtigungen

Ein fertiger Plan sendet eine [Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events) mit dem Titel **Plan ready for review**.
Ist auf dem Gerät keine Nachrichtenvorschau eingeschaltet, lautet der Text
„The agent posted a board for review.“; mit Vorschau zeigt sie den Titel des
Boards. Der Schalter ist **Boards (plan reviews)** (Boards, Plan-Prüfungen)
unter **Settings → Notifications** (Einstellungen → Benachrichtigungen),
standardmäßig an. Wie jeder Push wird sie nur gesendet, solange kein Gerät die
App im Vordergrund hat. Siehe [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#notifications).

<a id="transcript"></a>

## Später im Verlauf

Das Board bleibt in seiner Antwort: der Plan, dann die Zeile `Chosen: ...`. Es
wird wieder geladen, wenn du die Konversation erneut öffnest. Die Nachricht,
die ein Button gesendet hat, ist danach eine normale Benutzernachricht. Nach
**Stop here** gibt es keine Nachricht; das Board zeigt `Chosen: Stop here`.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/plan-board/">oar.sh/de/docs/conversation/plan-board/</a>. Änderungen hier werden überschrieben.</sub>
