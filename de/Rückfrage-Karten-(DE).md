<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Question-cards) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Braucht ein Agent eine Entscheidung von dir, fragt er mit einer Rückfrage-Karte
in der Konversation, statt zu raten. Du antwortest auf der Karte, von jedem
Gerät aus, und der Agent macht mit deiner Antwort weiter. Die Karte ist bei
jedem Provider dieselbe; diese Seite handelt davon, wie du sie beantwortest.
Welches Tool ein Agent zum Fragen aufruft und welche Parameter es hat, steht
auf der Seite [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29).

<a id="where"></a>

## Wo du eine Karte siehst

- **In der Konversation.** Die Karte steht am Ende des Verlaufs. Ihre oberste
  Zeile nennt den Provider, der fragt, zum Beispiel *Claude question* (Frage von Claude) oder
  *Cursor question*, den Relay-Modus der Konversation und die Uhrzeit. Unter der
  Frage folgt eine kurze Notiz, warum sie gestellt wurde, und unten die Zeile
  *Waiting for your answer* (Wartet auf deine Antwort) mit der Uhrzeit, zu der die Karte abläuft.
- **In der Konversationsliste.** Die Zeile zeigt **N open** (N offen), und der
  Titel wird rot, solange die Session auf dich wartet. Siehe
  [Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#row).
- **Im Header.** Ein Button zeigt **❓ 1 open question** (1 offene Frage) (oder
  die Anzahl). Liegen die offenen Karten in einer anderen Konversation, fügt er
  *latest in* und den Titel dieser Konversation hinzu. Ein Klick darauf öffnet
  die Konversation mit der neuesten Karte. <kbd>Neu in 0.9.21</kbd> Der Button sitzt
  zwischen dem Titel und den Header-Buttons, sodass **︙** am rechten Rand
  bleibt. Wo der Platz knapp ist, etwa auf einem quer gehaltenen Handy oder in
  einem schmalen Fenster, schrumpft er zu einem Chip **❓ N**; in einem breiteren
  Header nimmt er höchstens 40 % der Zeile ein und endet auf „…“. Passt nicht
  einmal der Chip neben den Titel, bekommt er eine eigene Zeile, und auf einem
  hochkant gehaltenen Handy immer. <kbd>Neu in 0.9.22</kbd> Fragen, die ein Agent stellt,
  ohne zu warten, zählt er nicht mit: Sie liegen hinter
  [📓](#notebook).
- **Als [Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events)**, wenn du **Questions from the agent** (Rückfragen des Agents)
  unter **Settings → Notifications** (Einstellungen → Benachrichtigungen)
  eingeschaltet hast. Benachrichtigungen gehen nur raus, solange kein Gerät OAR
  im Vordergrund hat. Eine Benachrichtigung kann bis zu drei der Auswahlen als
  Buttons tragen, so viele, wie dein Gerät zeigt, sodass du antworten kannst,
  ohne OAR zu öffnen. Eine Auswahl mit mehr als 120 Zeichen bekommt keinen
  Button. Kommt die Antwort nicht an (die Karte wurde anderswo beantwortet,
  ist abgelaufen oder du bist offline), öffnet ein Tippen stattdessen die
  Konversation. Siehe
  [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#notifications).

<a id="answering"></a>

## Eine Karte beantworten

<a id="choices"></a>

### Auswahlen

Eine Frage mit Auswahlen zeigt einen Button pro Auswahl. Ein Klick ist die
Antwort; es gibt keinen zweiten Schritt.

Braucht eine Auswahl mehr Erklärung, kann der Agent sie beschreiben. Die
Beschreibungen erscheinen als Zeilen unter der Frage.

<a id="several"></a>

### Mehrere Antworten

Manche Fragen erlauben mehr als eine Antwort. Die Karte zeigt dann ein
Häkchen pro Auswahl und einen Button **Reply with selection** (Mit Auswahl
antworten). Abhaken beantwortet noch nichts. **Reply with selection** sendet
jede abgehakte Auswahl in der Reihenfolge, in der die Karte sie auflistet, und
alles, was du ins Feld getippt hast, als weiteren Eintrag, getrennt durch `, `:

```text
PostgreSQL, SQLite, needs a read replica
```

Ist nichts abgehakt und nichts getippt, tut der Button nichts.

Claude, DeepSeek, Claude Cloud und Cursor sagen von selbst, wann mehrere
Antworten erlaubt sind. Bei Copilot zeigt die Karte die Häkchen, wenn der Agent
das gesagt oder die Frage mit „select all that apply“ formuliert hat <kbd>Neu in 0.9.3</kbd>. Jede
Copilot-Karte mit zwei oder mehr Auswahlen hat außerdem einen Schalter
**Select several** (Mehrere auswählen) unter den Auswahlen, sodass du mehrere
Antworten geben kannst, wenn der Agent das nicht angeboten hat. Ein- oder
Ausschalten behält, was du abgehakt hast. Eine Copilot-Anfrage, die genau eine
der angebotenen Auswahlen verlangt, hat keinen Schalter. Karten von Claude und
DeepSeek haben den Schalter nie: Sie folgen dem, was der Agent verlangt hat.

<a id="free-text"></a>

### Freitext

Jede Karte außer einem Formular und einer [Freigabekarte](#approvals) hat ein
Feld *Type a reply…* (Antwort eingeben…), sodass du in
eigenen Worten antworten kannst, statt auszuwählen. Tipp und drück **Reply**
(Antworten), oder drück Ctrl+Enter (Cmd+Enter auf dem Mac).
Auf einer Karte mit Häkchen lautet das Feld *Add another answer or a note
(optional)…*, und Ctrl/Cmd+Enter sendet die abgehakten Auswahlen mit deinem
Text, wie es **Reply with selection** tut.

Eine Frage ohne Auswahlen ist reiner Freitext. Freigabekarten haben kein Feld,
außer der Berechtigungskarte von Copilot; siehe [Freigabekarten](#approvals).

<a id="forms"></a>

### Formulare

Braucht ein Agent mehrere Werte auf einmal, ist die Karte ein Formular mit
einem Feld pro Wert und einem Button **Submit** (Absenden). Ein mit `*`
markiertes Feld ist Pflicht. Ein Feld kann unter seinem Namen eine
Beschreibung tragen und einen Standardwert, der schon eingetragen ist.

| Feld | Was du siehst |
|---|---|
| Text | Ein Textfeld. Ein Feld, das der Agent als E-Mail-Adresse oder Link markiert hat, bekommt ein Feld dafür. |
| Zahl | Ein Zahlenfeld. Bei einer ganzen Zahl wird eine Dezimalzahl auf ihren ganzzahligen Teil gekürzt. |
| Ja oder nein | Ein Kontrollkästchen mit der Beschriftung **Yes** (Ja). Nicht abgehakt sendet *no*. |
| Eine von mehreren | Eine Dropdown-Liste. Ihre erste Zeile ist *Select…* bei einem Pflichtfeld und *(none)* bei einem optionalen. |
| Eine Liste | Ein Kontrollkästchen für jeden erlaubten Wert. Ohne Liste von Werten ein Textfeld, in dem du die Einträge mit Kommas trennst. |

**Submit** sendet das Formular an das Relay, das es prüft. Ein Problem
erscheint über dem Button, und nichts wird gesendet: etwa *Port is required*
oder *Environment: value not allowed*. Ein Feld, das du leer lässt, nimmt
seinen Standardwert, falls es einen hat. Der Agent bekommt deine Werte nach
Feld. Deine Eingaben bleiben im Formular, solange die Karte offen ist.

<a id="questions"></a>

### Mehrere Fragen

Claude, DeepSeek, Claude Cloud und Cursor können in einem Tool-Aufruf mehrere
Fragen stellen (bei Cursor bis zu vier). Sie kommen nicht als eine Karte mit
mehreren Teilen. Du bekommst eine Karte nach der anderen: Die nächste Frage
erscheint, wenn du die vorige beantwortet hast, und jede Karte wird wie jede
andere beantwortet und hat ihr eigenes Zeitlimit. Braucht ein Agent mehrere
Werte zusammen, nutzt er ein [Formular](#forms).

<a id="approvals"></a>

## Freigabekarten

OAR selbst und manche Provider bitten dich, eine Aktion zu genehmigen. Diese
Karten bieten zwei Buttons, und die von OAR selbst kannst nur du beantworten:
Ein anderer Agent, auf diesem Relay oder einem anderen, kann sie nicht
beantworten.

| Karte | Gefragt, wenn | Buttons |
|---|---|---|
| Sessions starten | Ein Agent will seine erste Session auf diesem Relay starten. Siehe [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#approval). | **Allow** (Erlauben), **Deny** (Ablehnen) |
| Sessions beobachten | Ein Agent will abonnieren, was in anderen Sessions passiert. Siehe [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29). | **Allow**, **Deny** |
| Schreibende Aktion | Im Modus *ask* oder *plan* will ein Agent in einer anderen Session oder auf einem gekoppelten Relay senden, starten, antworten, stoppen oder archivieren. | **Allow**, **Deny** |
| Schleifenschutz | Ein Agent hat 30 Prompts an andere Agents geschickt, ohne dass eine Nachricht von dir kam, oder <kbd>Neu in 0.9.28</kbd> die Zahl, die unter **Loop guard** (Schleifenschutz) eingestellt ist. Siehe [Der Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard). | **Allow**, <kbd>Neu in 0.9.28</kbd> **Allow for this session** (Für diese Session erlauben), **Deny** |
| Tool-Berechtigung bei Claude Cloud | Der Cloud-Agent bittet darum, ein Tool zu nutzen. | **Allow**, **Deny** |
| Tool-Berechtigung bei Copilot im Modus *ask* | Copilot will ein Tool ausführen, das etwas ändert. Für Lesen wird nicht gefragt. Die Karte beschreibt die Aktion. | **Approve** (Genehmigen), **Deny** |
| **Safety check** (Sicherheitsprüfung) <kbd>Neu in 0.9.22</kbd> | Claude Code markiert einen Tool-Aufruf einer Session mit Claude, Claude API oder DeepSeek als einen, den nur eine Person freigeben darf, oder <kbd>Neu in 0.9.27</kbd> eine Änderung an einer Datei, die er als sensibel markiert. Siehe [Safety check](#safety-check). | **Allow once** (Einmal erlauben), **Deny** |

> [!WARNING]
> **Freigabekarten nehmen nur ihre Buttons**
>
> Die Freigabekarten von OAR selbst, die Karte für Tool-Berechtigungen von Claude
> Cloud und der [Safety check](#safety-check) haben kein Antwortfeld. Sie werden
> allein mit ihren Buttons beantwortet, und das Relay lehnt getippten Text für
> sie ab; die Karte bleibt offen. Klick auf **Allow** oder **Deny**, bei einem
> Safety check auf **Allow once** oder **Deny**.

Die Berechtigungskarte von Copilot ist die eine, die ihr Antwortfeld behält.
Alles, was du dort tippst und was nicht *Approve* ist, lehnt die Aktion ab, und
dein Text geht als Grund an den Agent. Ein einfaches **Deny** sagt ihm nur,
dass du abgelehnt hast.

Wann jede der Relay-Karten erscheint und was **Allow** abdeckt, steht auf der
Seite [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#approvals). Ein
Plan, den der Agent dich prüfen lassen will, ist keine Rückfrage-Karte; siehe
das [Plan-Board](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29).

<a id="safety-check"></a>

### Safety check (Sicherheitsprüfung) <kbd>Neu in 0.9.22</kbd>

Sessions mit [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29), [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29)
und [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29) laufen auf Claude Code, und das Relay
erlaubt die Tool-Aufrufe, nach denen Claude Code fragt. Eine Art von Aufruf
ist davon jetzt ausgenommen: ein Aufruf, den Claude Code als „nur durch eine Person“ markiert,
den also keine Regel und keine automatische Freigabe erlauben darf. Ein `rm -rf`
des Arbeitsordners oder eines Systemordners ist so einer. Ein solcher Aufruf
wartet jetzt auf einer Karte **Safety check**, in seiner Session und in der
[Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox), bis du entscheidest.

Die Karte zeigt, von oben:

- die feste Zeile *Claude Code marks this as person-only: no rule or automatic
  approval may allow it. Allow it once?*;
- `Reason:` und den Grund, den Claude Code angibt, in einer Zeile;
- das Tool und was es ausführen würde, dann den ganzen Befehl, jede Zeile hinter
  `│`, ein Zeilenumbruch als `⏎` markiert. Zeichen, die du nicht sehen könntest
  oder die Text umordnen, etwa Steuerzeichen, Leerzeichen ohne Breite und
  Richtungszeichen, erscheinen als `\u{…}` mit ihrem Code, zum Beispiel
  `\u{200B}`, im Befehl und im Grund. <kbd>Neu in 0.9.27</kbd> Ebenso weiche
  Trennzeichen, die unsichtbaren Operatoren (U+2060 bis U+2064),
  Tag-Zeichen (U+E0000 bis U+E007F), Variantenselektoren (U+FE00 bis U+FE0F,
  U+E0100 bis U+E01EF), der Combining Grapheme Joiner, der mongolische
  Vokaltrenner, die Hangul-Füllzeichen und das leere Braille-Muster;
- den Hinweis *Claude Code needs a person to approve this before it runs. Nothing
  runs until you choose.*

```text
Claude Code marks this as person-only: no rule or automatic approval may allow it. Allow it once?

Reason: Dangerous rm operation on working directory or its ancestor: /home/dev/projects/shop

Bash command:
│ rm -rf /home/dev/projects/shop
```

Was er tut:

- **Allow once** lässt genau diesen einen Aufruf laufen. Er
  legt keine Regel an, der nächste solche Aufruf fragt also wieder.
- **Deny** führt den Befehl nicht aus. Die Karte hat kein Antwortfeld, und eine
  getippte Antwort wird abgelehnt.
- Nur du kannst ihn beantworten. Kein Agent, weder von diesem Relay noch von
  einem anderen, sieht ihn unter den Fragen einer Session, und
  `answer_question` wird für ihn abgelehnt. Ein Agent, der die Session
  [beobachtet](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29), bekommt trotzdem ein
  Event `question_asked` dafür, markiert mit *(a Safety check: the user's to
  answer)* und ohne seine Fragen-ID. <kbd>Neu in 0.9.27</kbd> Das Event trägt nur die
  feste erste Zeile der Karte und bei einer sensiblen Datei die Zeile `File:`,
  nie den Befehl oder die Änderung.
- Der Befehl läuft auch dann nicht, wenn innerhalb des
  [Zeitlimits](#waiting) der Frage keine Antwort kommt, wenn der Turn gestoppt
  wird und wenn das Relay die Karte nicht zeigen kann. Ein Befehl mit mehr als
  8.000 Zeichen wird ohne Karte abgelehnt.
- Der Agent erfährt, dass der Befehl nicht lief und warum, und dass er ihn nicht
  umgehen soll, indem er ihn aufteilt, in ein Skript packt oder über ein anderes
  Tool ausführt.

Was er nicht tut: <kbd>Neu in 0.9.27</kbd> Außer bei Änderungen an sensiblen Dateien
(unten) fragt er nach nichts anderem. Jeder andere Tool-Aufruf dieser
Sessions ist weiterhin erlaubt wie bisher. Claude Cloud hat eigene Karten für
Tool-Berechtigungen und keinen Safety check. Eine Session läuft mit dem Safety
check, sobald ihr Worker 0.9.22 ausführt; siehe die
[Upgrade-Hinweise](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-22).

<a id="sensitive-files"></a>

#### Änderungen an sensiblen Dateien <kbd>Neu in 0.9.27</kbd>

Dieselbe Karte fragt vor einer Änderung (Write, Edit, MultiEdit, NotebookEdit)
an einer Datei, die Claude Code als sensibel markiert, weil eine Änderung dort
verändern kann, wie sich Git, eine Shell oder ein Tool verhält. Sie erscheint
in jedem Relay-Modus: *plan*, *ask*, *agent* und *autopilot*. Vor 0.9.27 war
eine solche Änderung erlaubt. Die Karte zeigt:

- die feste Zeile *Claude Code marks this file as sensitive: a change here can
  alter how git, your shell or your tools behave. Allow this edit once?*;
- `Reason:` und den Grund von Claude Code;
- `File:` und den Pfad der Datei;
- den ganzen neuen Text der Änderung, jede Zeile hinter `│`, mit verborgenen
  oder umordnenden Zeichen als `\u{…}` (`Change, 3 lines:`; ein MultiEdit zeigt
  `Change 1 of 2`, `Change 2 of 2`);
- den Hinweis *Claude Code needs a person to approve a change to a sensitive
  file. Nothing changes until you choose.*

```text
Claude Code marks this file as sensitive: a change here can alter how git, your shell or your tools behave. Allow this edit once?

Reason: …

File: /home/dev/projects/shop/.git/hooks/pre-commit

Change, 2 lines:
│ #!/bin/sh ⏎
│ npm test
```

**Allow once** erlaubt genau diese eine Änderung und sonst nichts: Das legt
keine Regel an und schaltet keinen Modus ein, und die eigenen Angebote von
Claude Code, etwa Änderungen für die Session anzunehmen, werden ignoriert. Die
nächste solche Änderung fragt wieder; ein „immer erlauben“ gibt es nicht.
**Deny**, keine Antwort innerhalb des Zeitlimits, ein gestoppter Turn oder ein
Relay, das die Karte nicht zeigen kann, lassen die Datei unverändert, und der
Agent wird angewiesen, das nicht zu umgehen. Eine Änderung mit mehr als
8.000 Zeichen wird ohne Karte abgelehnt,
`Not changed: too large to show for approval; make the change in smaller
edits.` Ein Shell-Befehl, den Claude Code selbst für eine solche Datei
markiert, bekommt dieselbe Karte, die den Befehl zeigt.

Das Relay führt keine eigene Liste: Es folgt der von Claude Code, im Claude
Agent SDK, das das Relay festlegt. Diese Liste umfasst unter anderem:

- jeden Pfad, der einen dieser Ordner enthält, in beliebiger Groß- und
  Kleinschreibung: `.git`, `.vscode`, `.idea`, `.claude`, `.husky`, `.cargo`,
  `.devcontainer`, `.yarn`, `.mvn` oder `.config/git`. Unter `.claude` wird
  nicht gefragt bei `skills/`, `agents/`, `commands/`, `worktrees/` und einer
  `scheduled_tasks.json` auf oberster Ebene, ebenso wenig bei der Plan-Datei
  der Session unter `~/.claude/plans`;
- Shell-Startdateien wie `.bashrc`, `.bash_profile`, `.zshrc`, `.profile` und
  `.envrc`; `.gitconfig` und `.gitmodules`; Einstellungen von
  Paketmanagern wie `.npmrc`, `.yarnrc` und `bunfig.toml`; `.mcp.json` und
  `.claude.json`; Einstellungen von Hook- und Build-Tools wie
  `.pre-commit-config.yaml`, `lefthook.yml` und `.bazelrc`;
- die Einstellungsdateien von Claude Code.

Nicht abgedeckt: Eine solche Datei zu lesen oder sie als Anhang, als Datei
eines Laufwerks oder als Preview über das Relay zu senden fragt nichts. Ein
Shell-Befehl, der eine solche Datei auf eine Weise
schreibt, die Claude Code nicht markiert, über ein Skript oder ein anderes
Programm, läuft wie jeder andere Befehl. Die Karte prüft die Änderungen des
Agents; sie ist keine Sandbox.

<a id="waiting"></a>

## Solange eine Karte offen ist

- **Der Turn wartet.** Der Agent tut nichts, bis du antwortest. Ein Turn, der
  auf eine Karte wartet, gilt nie als hängend, egal wie lange es dauert.
- **Der Senden-Button.** Bei Claude, DeepSeek und Copilot
  steuert eine Nachricht, die du während eines Turns sendest, normalerweise in
  ihn hinein. Bei offener Karte zeigt der Button stattdessen **Queue**
  (Einreihen), und sein Tooltip sagt *Will steer in after you answer the
  question*. Die Nachricht wird zurückgehalten und geht in den Turn, sobald du
  geantwortet hast. Bei den anderen Providern zeigt der Button ohnehin
  **Queue**. Siehe
  [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29).
- **Wie lange sie wartet.** 8 Stunden;
  siehe [Wie lange eine Karte wartet](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29#timeout).
  Die Karte zeigt, wann sie abläuft. Danach verschwindet sie, und der Agent
  bekommt gesagt:

  ```text
  [No user response before timeout — continue according to the current relay mode.]
  ```

  Was er dann tut, hängt vom Agent und vom
  [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools) ab.
- **Stoppen.** Den Turn zu stoppen beendet das Warten des Agents. Die Karte
  verschwindet und lässt sich nicht mehr beantworten. Ein Turn, der
  abgebrochen wird oder fehlschlägt, schließt seine Karten genauso.
  <kbd>Neu in 0.9.29</kbd> Ebenso das Abbrechen einer eingereihten oder nachgesteuerten
  Nachricht: Eine Karte, die ein früherer Versuch dieser Nachricht gestellt
  hat, erscheint sofort als abgebrochen.
- **Ein Relay-Neustart.** Das Relay behält seine offenen Karten über einen
  Neustart hinweg, und das Warten des Agents überdauert ihn. Eine Karte
  beantwortet sich nicht von selbst, weil das Relay kurz nicht erreichbar war.

<a id="elsewhere"></a>

## Von anderswo antworten

<kbd>Neu in 0.9.16</kbd> Die [Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox) in der Seitenleiste listet jede Karte auf, auf die eine Session wartet, auf
diesem Relay und auf gekoppelten Relays, zusammen mit den Fragen, die Agents
gestellt haben, ohne zu warten. Eine Karte dieses Relays wird dort wie in ihrer
Session beantwortet; die Karte eines gekoppelten Relays öffnet sich dort.

- **Ein anderes Gerät.** Karten gehören dem Relay, nicht dem Browser. Eine
  Antwort auf deinem Handy schließt die Karte auf deinem Laptop. Eine zweite
  Antwort auf eine schon beantwortete Karte wird abgelehnt.
- **Offline.** Hat dein Gerät beim Antworten keine Verbindung, wird die Antwort
  eingereiht, mit dem Hinweis *You are offline. Answer queued — it will send when
  the connection returns.*
- **claude.ai.** Eine Karte einer [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29)-Konversation, eine Frage oder eine
  Tool-Berechtigung, lässt sich auch auf claude.ai beantworten. Die Karte
  verschwindet dann in OAR.
- **Kein anderer Agent.** <kbd>Neu in 0.9.27</kbd> Kein Agent beantwortet oder verwirft
  eine Karte, weder seiner eigenen Session noch einer anderen, auf diesem Relay
  oder einem gekoppelten:
  [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#answer-question)
  wird abgelehnt mit *Only the person can answer questions; ask them in the
  relay UI*. Vor 0.9.27 konnte ein Agent eine gewöhnliche Rückfrage-Karte
  einer anderen Session beantworten. Siehe [Was Agents dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens).
- **Die Karte eines gekoppelten Relays** wird auf jenem Relay beantwortet, dort
  angemeldet. Die Inbox hier zeigt sie mit **Open there** (Dort öffnen), und
  für ein Relay mit 0.9.27 mit Options-Buttons, die sie dort in einem kleinen
  Fenster öffnen; siehe
  [In einem Popup antworten](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#popup).
  <kbd>Neu in 0.9.44</kbd> Lässt jenes Relay dieses sie beantworten, wird sie auch in
  der Inbox hier beantwortet; siehe
  [Karten eines gekoppelten Relays](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#paired-answers).

<a id="after"></a>

## Nachdem du geantwortet hast

Die Karte verschwindet auf jedem Gerät aus der Konversation. Auf dem Gerät, auf
dem du geantwortet hast, erscheint für ein paar Sekunden ein kurzer Hinweis:
*Answer received: …* mit deiner Antwort, dann *Agent continuing…*. Der Agent
bekommt deine Antwort: den Text der Auswahl, die verbundenen Auswahlen, deine
Worte oder die Werte des Formulars. Der Turn geht weiter.

OAR behält weder die Karte noch die Frage noch deine Antwort als Nachricht in
der Konversation, und ein Neuladen zeigt nichts davon. Was der Agent zu deiner
Antwort schreibt, ist Teil seiner Antwort. Karten, die abgelaufen sind oder
durch Stop geschlossen wurden, verschwinden genauso.

Eine Antwort ist endgültig. Eine Karte lässt sich weder wieder öffnen noch
ändern. Hast du falsch gewählt, schick dem Agent eine Nachricht und sag es
ihm; das ist eine gewöhnliche Nachricht in der Konversation.

<a id="notebook"></a>

## 📓 Fragen, die nicht blockieren <kbd>Neu in 0.9.22</kbd>

Eine Frage, die ein Agent mit [`ask`](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) aus
`relay_tool` stellt, hält seinen Turn nicht an, deshalb ist sie keine Karte am
Ende der Konversation. Die Konversation hält sie hinter **📓** im Header bereit,
und der Turn, der gefragt hat, zeigt eine Zeile dafür.

<a id="notebook-button"></a>

### 📓 im Header

- **📓** erscheint, solange in der offenen Konversation eine Frage wartet, mit
  der Anzahl daneben. Es steht als erster der Icon-Buttons im Header. Hat der
  Header keinen Platz dafür, ist es **📓 Questions (2 open)** (Fragen, 2 offen)
  im [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons). Sein Tooltip lautet etwa
  *Questions (2 open)*.
- Solange eine dringende Frage wartet, also eine, die der Agent mit der
  Dringlichkeit `now` gestellt hat, ist die Anzahl die der dringenden, in Rot,
  und der Tooltip lautet etwa *Questions (1 urgent of 3 open)*. Der Eintrag im
  `︙`-Menü lautet dann **📓 Questions (1 urgent)** (Fragen, 1 dringend). Das
  Badge **Inbox** (Posteingang) in der Seitenleiste wird genauso rot und zeigt
  die Zahl der dringenden.
- Es zählen nur die Fragen dieser Konversation, die nicht blockieren. Die
  Karten, auf die ein Turn wartet, behalten den Button **❓** [oben](#where).
  Eine geteilte Nur-Lese-Ansicht hat kein 📓.

<a id="notebook-list"></a>

### Die Liste

Ein Klick auf 📓 öffnet darunter die Liste, mit einer Überschrift wie
**📓 Questions · 1 urgent · 3 open** (Fragen · 1 dringend · 3 offen):

- die wartenden Fragen, dringende zuerst, in jeder Gruppe die neueste zuerst.
  Jede ist die ganze Karte: die Frage, die Empfehlung des Agents, ihre schon
  aufgeklappten **Details**, die Optionen, ein Feld *Or type an answer…* (Oder
  eine Antwort eingeben…), bei einer Frage ohne Optionen *Your answer…* (Deine
  Antwort…), **Answer** (Antworten) und **Dismiss** (Schließen);
- unter **Answered in the last day** (Am letzten Tag beantwortet) die Fragen,
  die in den letzten 24 Stunden beantwortet, verworfen, zurückgezogen oder
  abgebrochen wurden, jede mit ihrem Ausgang, etwa *Answered: Option B*
  (Beantwortet: Option B).

Beim Antworten bleibt die Liste offen, sodass du mehrere Fragen nacheinander
durchgehen kannst. Ein Abschnitt **Details**, den du zuklappst, bleibt zu,
solange die Liste offen ist. **✕**, Esc, ein Klick außerhalb der Liste oder das
Öffnen einer anderen Konversation schließt sie.

<kbd>Neu in 0.9.32</kbd> Im Kopf der Liste stehen **Unanswered** (Unbeantwortet), das
ausblendet, was am letzten Tag beantwortet wurde, und **➖** / **➕**, die jede
Frage auf eine Zeile einklappen und wieder aufklappen. Beides teilt sie mit der
[Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#filters): Eine hier eingeklappte Karte
ist auch dort eingeklappt. Solange der Zeiger oder der Fokus in der Liste ist,
verschiebt sie sich nicht mehr, wenn sich der Header darüber ändert; sie wird
neu platziert, sobald du sie verlässt.

Auf einem Handy, also bei 680 Pixeln Breite oder weniger oder quer gehalten,
reicht die Liste unter dem Header über die ganze Breite, über einer
abgedunkelten Seite, und ein Tippen auf den abgedunkelten Teil schließt sie.
Die Options-Buttons, **Answer** und **Dismiss** nehmen die halbe Breite ein,
sodass die andere Hälfte zum Scrollen frei bleibt.

<a id="notebook-line"></a>

### Eine Zeile im Turn, der gefragt hat

Die Frage erscheint als eine Zeile in der Blase des Turns, der sie gestellt hat:
live, solange dieser Turn läuft, danach in seiner Antwort. Solange sie wartet,
lautet die Zeile **📓 Question for you** (Frage an dich), bei einer dringenden
mit **· urgent** (dringend). Danach lautet sie **📓 Answered: …** (Beantwortet: …)
mit der Option oder dem Anfang deiner Antwort, **📓 Dismissed** (Verworfen) oder
**📓 Withdrawn** (Zurückgezogen). Ein Tippen auf die Zeile öffnet 📓 bei dieser
Frage. Vor 0.9.22 standen die ganzen Karten am Ende der Konversation.
<kbd>Neu in 0.9.32</kbd> Ändert sich eine solche Zeile über dir, von wartend zu
*Answered: …*, verrutscht der Text, den du gerade liest, nicht mehr.

Eine wartende Frage, deren Turn nicht auf der Seite ist, steht stattdessen als
eine Zeile am Ende der Konversation: eine, die für eine andere Session gestellt
wurde, eine, die eine [Kompaktierung](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) übernommen
hat, und eine, die vor 0.9.22 gestellt wurde.

<a id="notebook-inbox"></a>

### Aus der Inbox

In der [Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox) öffnet der Session-Link
einer Frage auf diesem Relay diese Session, mit 📓 bei der Frage aufgeschlagen.

<a id="by-provider"></a>

## Nach Provider

| Provider | Karten |
|---|---|
| Claude, Claude Cloud | Auswahlen, mehrere Antworten und mehrere Fragen, eine Karte nach der anderen. Claude Cloud fragt außerdem nach Tool-Berechtigungen mit **Allow** und **Deny**. <kbd>Neu in 0.9.22</kbd> Claude und Claude API fragen bei einem Aufruf, den nur eine Person freigeben darf, mit einem [Safety check](#safety-check) nach. |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude, samt Safety check. |
| GitHub Copilot und OpenAI | Auswahlen und mehrere Antworten, mit dem Schalter **Select several**; eine Frage auf einmal. Ein Formular, wenn ein verbundener Tool-Server strukturierte Eingaben anfordert. Copilot im Modus *ask* fragt nach Tool-Berechtigungen mit **Approve** und **Deny**. |
| Cursor | Auswahlen, mehrere Antworten und bis zu vier Fragen, eine Karte nach der anderen. |
| Grok | Keine Karten. Sein Agent-Protokoll bietet keinen Weg zu fragen, also fragt ein Grok-Agent im Antworttext und wartet auf deine nächste Nachricht. |

Welches Tool jeder Provider zum Fragen nutzt und welche Parameter es hat, steht
in der [Tabelle auf der Seite ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29#by-provider).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/question-cards/">oar.sh/de/docs/conversation/question-cards/</a>. Änderungen hier werden überschrieben.</sub>
