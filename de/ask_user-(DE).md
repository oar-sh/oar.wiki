<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/ask_user) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/ask_user-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Wenn ein Agent eine Entscheidung von dir braucht, fragt er mit einer [**Rückfrage-Karte**](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29): die
Frage, ein Button pro Auswahl und Platz für eine Antwort als freier Text. Du antwortest
mit einem Tippen, von jedem Gerät aus, und der Agent macht mit deiner Antwort weiter.

Hinter der Karte steht ein Tool, das der Agent aufruft. Welches, hängt vom
Provider ab: Manche bringen ein eigenes Frage-Tool mit, das OAR in eine Karte verwandelt;
für die anderen stellt OAR eines namens `ask_user` bereit. Es ist das einzige
Agent-Tool, bei dem sich die Provider in mehr als dem Namen unterscheiden.

<a id="what-you-see"></a>

## Was du siehst

- Eine Karte in der Konversation mit der Frage und ihren Auswahlmöglichkeiten. Eine Auswahl
  antwortet mit einem Klick.
- Eine Frage, die mehrere Antworten erlaubt, zeigt Häkchen und einen Button **Reply with
  selection** (Mit Auswahl antworten). Die Antwort listet jede angehakte Auswahl auf, dazu alles, was du
  getippt hast.
- Eine Anfrage nach mehreren Werten auf einmal erscheint als Formular mit je einem Feld.
- Eine [Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29), wenn du sie für Fragen eingeschaltet hast.
- Der Turn wartet, solange die Karte offen ist. Ein Turn, der auf eine Karte wartet, wird nie
  [als hängend behandelt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).

<a id="by-provider"></a>

## Nach Provider

| Provider | Das Tool hinter der Karte | Mehrere Antworten | Mehrere Fragen in einem Aufruf |
|---|---|---|---|
| Claude, Claude Cloud | Claudes eigenes `AskUserQuestion` | ja | ja, eine Karte nach der anderen |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | `AskUserQuestion` von Claude Code, wie bei Claude | ja | ja, eine Karte nach der anderen |
| GitHub Copilot und OpenAI | `ask_user` von OAR, anstelle des eingebauten | ja, mit `multi_select` <kbd>Neu in 0.9.3</kbd> oder wenn die Frage „select all that apply“ sagt | nein |
| Cursor | `ask_user` von OAR | ja, mit `multiSelect` | ja, 1 bis 4, eine Karte nach der anderen |
| Grok | keins | | |

**Grok hat keine Rückfrage-Karten.** Sein Agent-Protokoll bietet keinen Weg, den
Benutzer zu fragen, daher kann ein Grok-Agent nur im Text seiner Antwort fragen und auf deine nächste
Nachricht warten.

Auf Copilot hat jede Karte mit zwei oder mehr Auswahlmöglichkeiten auch einen
Schalter **Select several** (Mehrere auswählen), sodass du mehr als eine Antwort geben kannst, auch wenn der
Agent nicht danach gefragt hat.

<a id="timeout"></a>

## Wie lange eine Karte wartet

Eine Karte wartet 8 Stunden auf eine Antwort. Vor 0.9.28 wartete eine Karte der
Extension-Engine von Copilot 2 Stunden.
Danach erfährt der Agent, dass niemand geantwortet hat, und macht gemäß dem
[Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools) der Konversation weiter.

<a id="guidance"></a>

## Was Agents gesagt bekommen

- Über das Frage-Tool zu fragen, nie als einfacher Text in einer Antwort. Eine Frage
  als einfacher Text zeigt keine Buttons und beendet den Turn.
- Eine kurze Liste von Auswahlmöglichkeiten anzugeben und sie nur wegzulassen, wenn die Antwort
  freier Text sein muss.
- Auch im *autopilot* ([Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#modes)) zu fragen, wenn deine Eingabe wirklich nötig ist.

<a id="parameters"></a>

## Parameter

<a id="copilot"></a>

### `ask_user` von OAR auf Copilot

| Parameter | Typ | |
|---|---|---|
| `question` | Text, Pflicht | die Frage |
| `choices` | Liste von Texten | ein Button pro Auswahl; das Relay behält die ersten 8 und verwirft den Rest |
| `multi_select` | true \| false | du darfst mehrere wählen; die Antwort listet jede Wahl auf, getrennt durch `, ` |

```json
{
  "question": "Which database should the new service use?",
  "choices": ["PostgreSQL", "SQLite", "Keep the current one"]
}
```

Der Agent bekommt `User selected: PostgreSQL` zurück, oder `User responded: …` für eine
Antwort als freier Text.

<a id="cursor"></a>

### `ask_user` von OAR auf Cursor

| Parameter | Typ | |
|---|---|---|
| `questions` | Liste von 1 bis 4 Fragen, Pflicht | |
| `questions[].question` | Text, Pflicht | die Frage |
| `questions[].header` | Text | eine kurze Beschriftung über der Frage |
| `questions[].options` | Liste von 2 bis 6, Pflicht | jede mit einem `label` (Pflicht) und einer `description` |
| `questions[].multiSelect` | true \| false, Standard false | du darfst mehrere wählen |

```json
{
  "questions": [
    {
      "header": "Database",
      "question": "Which database should the new service use?",
      "options": [
        { "label": "PostgreSQL", "description": "What the other services use" },
        { "label": "SQLite", "description": "No server to run" }
      ]
    }
  ]
}
```

Du kannst immer als freier Text antworten, statt eine Option zu wählen. Der Agent
bekommt jede Frage mit ihrer Antwort zurück.

<a id="own-tools"></a>

### Die eigenen Tools der Provider

Claudes `AskUserQuestion` (auch von DeepSeek-Chats genutzt, die Claude
Code ausführen) und Copilots eingebautes `ask_user` gehören diesen Providern; ihre Parameter legen diese fest, und sie können sich mit einem
Update des Providers ändern. OAR nimmt die Frage so, wie der Provider sie übergibt, zeigt
die Karte und gibt deine Antwort in der Form zurück, die der Provider erwartet.

<a id="other-sessions"></a>

## Fragen aus anderen Sessions

Eine Rückfrage-Karte kann auch ein anderer Agent beantworten, wenn du [Agents
mit anderen Sessions arbeiten lässt](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29): mit
[`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#answer-question) aus `relay_tool`.
Agents sollen dich zuerst fragen, es sei denn, du hast ihnen gesagt, sie sollen selbst entscheiden. Die eigenen
[Freigabekarten](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#approval) eines Relays (für das Starten von Sessions, für das [Beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#approval) und die Freigaben in *ask* und *plan*)
kannst nur du beantworten.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/agent-tools/ask-user/">oar.sh/de/docs/reference/agent-tools/ask-user/</a>. Änderungen hier werden überschrieben.</sub>
