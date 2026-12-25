<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/relay_tool) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Mit `relay_tool` arbeitet ein Agent mit [*anderen Sessions*](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29): Er listet und liest
sie, schickt einer einen Prompt, startet eine neue, wartet auf die Antwort, beantwortet eine
Frage, die der andere Agent gestellt hat, stoppt oder archiviert eine Session und kann
sich wecken lassen, wenn in Sessions, die er beobachtet, etwas passiert. <kbd>Neu in 0.9.39</kbd> Es arbeitet auch in den Tabs, die du aus deinem
eigenen Chrome freigibst ([`browser`](#browser)).

Es erreicht zwei Arten von Relays:

- **Dieses Relay**, das, auf dem der Agent selbst läuft. Ein Agent kann Teile
  seiner Aufgabe an andere Sessions hier abgeben. Aus, bis du es einschaltest. <kbd>Neu in 0.9.7</kbd>
- **Gekoppelte Relays**, andere OAR-Relays, die du mit diesem [gekoppelt](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#pairing) hast, zum
  Beispiel das Relay auf deiner Workstation und das auf einem Server. In
  jeder Konversation gesperrt, bis du das Relay erwähnst.

Das Tool ist bei jedem Provider gleich, der es hat; unter
[Nach Provider](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29#by-provider) steht, wer es hat und unter
welchem Namen.

<a id="name"></a>

## Der Name <kbd>Neu in 0.9.18</kbd>

Bis 0.9.17 hieß das Tool `remote_relay`. Jetzt erscheint es bei jedem Provider als
`relay_tool` (der Agent von Claude sieht `mcp__relay__relay_tool`),
mit denselben Aktionen und Feldern. Tool-Zeilen, die unter dem alten Namen geschrieben wurden,
erscheinen weiterhin als dieses Tool.

- **Sessions, die liefen, als du aktualisiert hast.** Der Agent einer Session bekommt seine
  Tool-Liste, wenn ihr Worker startet, und Worker laufen über den Neustart des
  Relays hinweg weiter. Der Agent einer solchen Session hat das Tool noch als `remote_relay`,
  bis ihr Worker wieder startet, zum Beispiel nach
  [**Kill session**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#kill) (Session beenden). Seine Aufrufe funktionieren weiter:
  Sie erreichen das Relay unter beiden Namen auf dieselbe Weise. Wo das Relay als
  Linux-Dienst läuft, können die Worker mit dem Relay stoppen und kommen dann
  mit dem neuen Namen zurück.
- **Der eigene MCP-Server von OAR**, den Grok nutzt, führt einen Aufruf von
  `remote_relay` noch aus, listet es aber nicht mehr.
- **Deine eigenen Anweisungen.** Wenn deine Anweisungen, Berechtigungsregeln oder Hooks
  `remote_relay` oder `mcp__relay__remote_relay` nennen, ändere sie auf
  `relay_tool` oder `mcp__relay__relay_tool`: Außerhalb des MCP-Servers von OAR wird der alte
  Name abgelehnt.

<a id="what-you-see"></a>

## Was du siehst

- **Freigabekarten.** Eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals) fragt vor der ersten Session, die ein Agent
  in einer Konversation startet, bevor er zum ersten Mal Sessions beobachtet, und vor jeder schreibenden Aktion, solange die
  Konversation im [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools) *ask* oder *plan* ist.
- **Der Tool-Aufruf in der Antwort.** Die Aktivität des Agents zeigt jeden Aufruf mit einem
  🛰️, der Aktion, dem Relay und der Session.
- **„via agent“.** Eine Session, die ein Agent gestartet hat, trägt **via agent · "title"** (über Agent · „Titel“)
  in der [Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#row) und unter ihrem Titel, mit der Konversation, in der der
  Agent läuft. <kbd>Neu in 0.9.11</kbd> Sie steht in einer [Session-Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) unter dieser
  Konversation, <kbd>Neu in 0.9.16</kbd> oder in der Gruppe, die der Agent genannt hat.
- **„↗ from …“** (von …). Ein Prompt, den ein Agent gesendet hat, trägt auf der empfangenden Seite eine Badge mit dem sendenden
  Relay, der Session und dem Modell.
- **Beobachten.** Eine Konversation, die andere beobachtet, zeigt **watching N
  sessions** (beobachtet N Sessions) in ihrem Header; der [Chip](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#chip) listet ihre Abonnements auf, jedes mit einem
  Button **Unsubscribe** (Abbestellen). Eine beobachtete Session zeigt eine [Badge **watched**](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#badge) (beobachtet).

<a id="setup"></a>

## Einschalten

<kbd>Neu in 0.9.44</kbd> `relay_tool` ist in jeder Session, bei jedem Provider außer
Claude Cloud (dessen Sandbox hat es nicht, wie bisher), und das Relay beurteilt jeden Aufruf. Was der Agent damit erreicht, hängt hiervon ab:

| Damit Agents arbeiten können auf | Tu das |
|---|---|
| diesem Relay | Schalte **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay** (Einstellungen → Relays → Agent-Sessions → Agents dürfen auf diesem Relay Sessions starten und nutzen) ein. Standardmäßig aus. |
| einem anderen Relay | [Kopple es](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#pairing) unter **Settings → Relays** und [erwähne es](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#unlock) dann in der Konversation (`@name`). |
| <kbd>Neu in 0.9.39</kbd> deinem eigenen Chrome | Schalte **Settings → Browser link → Agents may use linked browsers** (Einstellungen → Browser-Verknüpfung → Agents dürfen verknüpfte Browser nutzen) ein und verknüpfe einen Browser. `relay_tool` erreicht ihn dann auch, wenn kein Relay gekoppelt ist und Agent-Sessions aus sind. Siehe [Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29). |

Ist nichts gekoppelt und sind Agent-Sessions aus, sagt
[`list_relays`](#list-relays) das.

Vor 0.9.44 fragte die CLI einer Session das Relay bei ihrem Start, ob sie das
Tool auflisten soll, und listete es nur, wenn eine der Zeilen oben zutraf. Eine
Konversation, die schon lief, als du es eingeschaltet hast, hatte es erst,
wenn ihr Agent neu startete, und eine CLI, die startete, während das Relay neu
startete oder beschäftigt war, blieb ohne es, bis die CLI neu gestartet wurde.

<a id="relay"></a>

## Ein Relay benennen

Jede Aktion außer `list_relays` arbeitet auf einem Relay, das in `relay` genannt wird:

- `"this"` oder der eigene Name dieses Relays ist das Relay, auf dem der Agent läuft. Es braucht
  keine Erwähnung.
- Ein gekoppeltes Relay wird über seinen Relay-Namen oder seinen Host benannt, so wie `list_relays`
  es zeigt.

Bei den vier Abonnement-Aktionen, <kbd>Neu in 0.9.16</kbd> den drei Zeitplan-Aktionen
und den drei Frage-Aktionen darf `relay` fehlen und bedeutet dann
`"this"`. Zeitpläne funktionieren nur auf diesem Relay.

<a id="locked"></a>

### Gesperrt und entsperrt

Ein [gekoppeltes Relay](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#unlock) bleibt in einer Konversation **gesperrt**, bis eines davon passiert:

- Du erwähnst es in einer deiner Nachrichten: Tippe `@` und wähle es, oder schreib seinen
  Namen oder Host-Namen. Ein Relay, dessen Name eine IP-Adresse oder `localhost` ist, zählt nur
  mit einem vorangestellten `@`.
- Ein Agent auf jenem Relay schreibt in die Konversation. Das Relay ist dann offen, damit
  der Agent hier antworten kann.

Einmal entsperrt, bleibt es für den Rest der Konversation offen. Ein gesperrtes Relay
lehnt jede Aktion außer `list_relays` ab; der Agent soll dich bitten, das Relay
zu erwähnen.

<a id="permissions"></a>

## Berechtigungen und Freigaben

<a id="agents-may"></a>

### Was ein gekoppeltes Relay erlaubt

Jedes gekoppelte Relay hat unter **Settings → Relays** eine Stufe [**Agents may**](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#agents-may) (Agents dürfen). Neue
Kopplungen beginnen mit **Full** (Vollzugriff).

| Stufe | Aktionen |
|---|---|
| **Read only** (Nur lesen; `read`) | `relay_info`, `usage`, `list_sessions`, `read_session`, `read_task_output`, `wait`, `subscribe`, `unsubscribe`, `list_subscriptions`, `transfer_subscriptions` |
| **Read and prompt** (Lesen und Prompts senden; `prompt`) | die obigen und `send` |
| **Full** (`full`) | die obigen und `create_session`, <kbd>Neu in 0.9.16</kbd> `update_session`, `stop`, `archive`, <kbd>Neu in 0.9.39</kbd> `browser`; auch `answer_question`, aber <kbd>Neu in 0.9.27</kbd> es wird für jede Frage abgelehnt ([unten](#answer-question)) |

`list_relays` braucht keine Stufe. Dieses Relay selbst zählt immer als **Full**.

Auf der anderen Seite schaltet [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#inbound) (Prompts von Agents anderer Relays annehmen) (**Settings →
Relays** auf dem gekoppelten Relay) alles ab, was die Agents eines anderen Relays dort
ändern oder beobachten könnten: Sessions prompten, starten, beantworten, stoppen und
archivieren und sie abonnieren. Sessions auflisten und lesen,
Task-Ausgaben lesen, warten, `relay_info` und `usage` funktionieren weiter.

<a id="approvals"></a>

### Wann du gefragt wirst

| Situation | Was passiert |
|---|---|
| Die Konversation ist im [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools) *ask* oder *plan*, und der Agent ruft eine schreibende Aktion auf (`send`, `create_session`, `update_session`, `answer_question`, `stop`, `archive`) | Eine Rückfrage-Karte fragt dich jedes Mal. |
| <kbd>Neu in 0.9.16</kbd> Erstes `update_session` einer Konversation an einer Session eines Relays, die diese Konversation nicht gestartet hat (deine, die eines anderen Agents oder die, die den Agent gestartet hat) | Eine Karte nennt die Session und was sich ändern würde. **Allow** (Erlauben) deckt die späteren Änderungen dieser Konversation an solchen Sessions auf jenem Relay ab. **Deny** (Ablehnen) lehnt den Aufruf ab. Siehe [`update_session`](#update-session). |
| Erstes `create_session` auf diesem Relay in einer Konversation | Eine [Freigabekarte](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#approval) zeigt den Provider, den Ordner oder das Repository, <kbd>Neu in 0.9.16</kbd> die genannte Gruppe und den Prompt. **Allow** deckt jede Session ab, die der Agent dieser Konversation später startet, auch nach einem Neustart des Relays. **Deny** lehnt diesen einen Aufruf ab. |
| <kbd>Neu in 0.9.34</kbd> `create_session` oder `update_session` nennt eine Session-Gruppe, die es noch nicht gibt, während **Create session groups** (Session-Gruppen anlegen) auf **Ask** (Fragen) steht und die Konversation dafür kein **Allow for this session** (Für diese Session erlauben) hat | Eine Karte im Turn des Agents: **Allow once** (Einmal erlauben), **Allow for this session**, **Always allow** (Immer erlauben) oder **No** (Nein). Siehe [Eine Gruppe anlegen](#create-group-new). |
| Erstes `subscribe` einer Konversation auf einem Relay und jedes `subscribe` auf `all` | Eine [Freigabekarte](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#approval) nennt die Sessions und das Relay. |
| `transfer_subscriptions` | Fragt immer. |
| Der Agent hat 30 Prompts an andere Agents gesendet, ohne dass eine Nachricht von dir kam — der [Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard) | Der nächste fragt zuerst, in jedem Modus. **Allow** startet die Zählung neu. <kbd>Neu in 0.9.28</kbd> **Allow for this session** (Für diese Session erlauben) hört außerdem auf, in dieser Konversation zu fragen, bis du es unter **Settings → Relays** widerrufst; die Zahl ist dort die Einstellung **Loop guard** (Schleifenschutz), 0 fragt nie. <kbd>Neu in 0.9.16</kbd> Nur eine Nachricht, die du geschrieben hast, setzt die Zählung zurück; Relay-Ereignisse, die Folgenachricht nach einem Nutzungslimit und die Notiz nach einem Neustart tun es nicht. Zeitpläne in andere Sessions zählen auch ([Zeitpläne](#schedules)). <kbd>Neu in 0.9.28</kbd> Ein `send` an die Session, deren Agent den Aufrufer gestartet hat, zählt nicht, solange der Turn des Aufrufers nur Prompts dieser Session und deine eigenen Nachrichten enthält. |
| <kbd>Neu in 0.9.16</kbd> `schedule` für eine andere Session im Modus *ask* oder *plan* | Eine Rückfrage-Karte nennt die Zeit und den Prompt. Ein Zeitplan für die eigene Konversation des Agents fragt nichts. |

<kbd>Neu in 0.9.20</kbd> Der Agent einer [Plan-only](#plan-only)-Konversation gilt für
diese Regeln als in *plan*, auch während des einen *agent*-Turns nach
**Approve plan** (Plan genehmigen). Sein `create_session` startet
standardmäßig ebenfalls in *plan*. Eine Karte für ein `send` zeigt einen Modus
nur, wenn der Agent einen genannt hat.

<a id="local-rules"></a>

### Regeln für Sessions auf diesem Relay

- **Höchstens 4 bei der Arbeit.** Von den Sessions, die der Agent einer Konversation gestartet hat, dürfen 4
  gleichzeitig einen [Turn eingereiht oder laufend](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#queue) haben. Eine fünfte wird abgelehnt, bis
  eine fertig ist.
- **Nur eine Ebene.** Eine Session, die ein Agent erstellt hat, kann selbst keine Sessions
  erstellen, <kbd>Neu in 0.9.16</kbd> es sei denn, du hast [**Agents in this conversation
  may start sessions**](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#may-create) (Agents in dieser Konversation dürfen Sessions starten) für sie eingeschaltet. `list_sessions` und `read_session` zeigen dann
  `"mayCreateSessions": true`. Kein Agent kann diesen Schalter setzen.
- **Nicht auf sich selbst.** Ein Agent kann die Konversation, in der er läuft, nicht mit `send` prompten, nicht mit `wait` auf sie warten, sie nicht mit `stop` stoppen oder mit `archive`
  archivieren, seine eigene Frage nicht beantworten <kbd>Neu in 0.9.16</kbd> und
  ihre Einstellungen nicht ändern.
- **Deine Konten.** Sessions, die ein Agent startet, nutzen die Provider-Konten dieses Relays
  und zählen gegen deren [Verbrauch](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29).
- Das Relay archiviert diese Sessions nie von selbst. Sie bleiben in deiner Liste,
  bis du sie archivierst oder löschst oder der Agent eine archiviert.

<a id="across-relays"></a>

### Über Relays hinweg

- Ein Prompt, der schon zwei Relays überquert hat, wird nicht an ein drittes
  weitergegeben, es sei denn, du hast jenes Relay selbst entsperrt. Lesen und Warten sind dadurch nie
  begrenzt.
- <kbd>Neu in 0.9.26</kbd> Eine Session, die ein Agent auf einem gekoppelten Relay
  gestartet hat, kann immer per `send` an die Session senden, die sie
  gestartet hat, auch wenn ihr Turn zusätzlich auf Prompts von Sessions ihres
  eigenen Relays reagiert. Eine andere Session auf diesem Relay, ein drittes
  Relay und `create_session` bleiben an die Grenze gebunden.
- Der Prompt, den der andere Agent bekommt, beginnt mit einer Zeile, die sagt, dass ein anderer
  Agent mit ihm spricht:
  `[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`.
- Turns, die so gestartet wurden, senden auf dem anderen Relay keine [Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events) „Antwort bereit“.
  Rückfrage-Karten benachrichtigen weiterhin.
- Entfernte [Adressen](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#addresses) müssen `https://` verwenden. Einfaches `http://` wird nur für
  Loopback-Adressen und private Netzbereiche akzeptiert.

<a id="actions"></a>

## Aktionen

Jeder Aufruf nennt eine `action`. Die Tabelle zeigt, was jede braucht; die Stufe ist
die niedrigste Einstellung von **Agents may**, die sie auf einem gekoppelten Relay erlaubt.

| Aktion | Was sie tut | Braucht | Stufe |
|---|---|---|---|
| [`list_relays`](#list-relays) | die Relays und ob jedes entsperrt ist | | keine |
| [`relay_info`](#relay-info) | Provider, Modelle und Ordner eines Relays, als Übersicht oder vollständig | `relay` | read |
| [`usage`](#usage) | was der Plan jedes Providers noch übrig hat | `relay` | read |
| [`list_sessions`](#list-sessions) | Sessions finden | `relay` | read |
| [`read_session`](#read-session) | die letzten Nachrichten einer Session lesen | `relay`, `session` | read |
| [`read_task_output`](#read-task-output) | das Ende der Ausgabe eines Hintergrundbefehls lesen | `relay`, `session`, `task_id` | read |
| [`read_worker_log`](#read-worker-log) | <kbd>Neu in 0.9.30</kbd> das Ende des eigenen Worker-Logs der aufrufenden Session lesen | `relay` `"this"` | nur dieses Relay |
| [`send`](#send) | eine bestehende Session prompten | `relay`, `session`, `text` | prompt |
| [`create_session`](#create-session) | eine Session mit einem ersten Prompt starten | `relay`, `text` | full |
| [`update_session`](#update-session) | <kbd>Neu in 0.9.16</kbd> die Einstellungen einer Session für ihre nächsten Turns ändern | `relay`, `session`, eine Einstellung | full |
| [`wait`](#wait) | weiter auf eine Antwort warten | `relay`, `session`, `message_id` | read |
| [`answer_question`](#answer-question) | eine Frage beantworten, die der andere Agent gestellt hat | `relay`, `question_id`, `answer` oder `choices` | full |
| [`stop`](#stop) | den laufenden Turn stoppen | `relay`, `session` | full |
| [`archive`](#archive) | eine Session archivieren | `relay`, `session` | full |
| [`subscribe`](#subscribe) | sich von Ereignissen von Sessions wecken lassen | `sessions` | read |
| [`unsubscribe`](#unsubscribe) | ein Abonnement beenden | `subscription_id` | read |
| [`list_subscriptions`](#list-subscriptions) | Abonnements zeigen | | read |
| [`transfer_subscriptions`](#transfer-subscriptions) | die Abonnements einer anderen Konversation übernehmen | `from` | read |
| [`schedule`](#schedule) | <kbd>Neu in 0.9.16</kbd> dieses Relay einen Prompt später einreihen lassen, einmal oder wiederholt | `text`, `at` oder `every_minutes` | nur dieses Relay |
| [`list_schedules`](#list-schedules) | <kbd>Neu in 0.9.16</kbd> die Zeitpläne einer Konversation zeigen | | nur dieses Relay |
| [`unschedule`](#unschedule) | <kbd>Neu in 0.9.16</kbd> einen Zeitplan beenden | `schedule_id` | nur dieses Relay |
| [`ask`](#ask) | <kbd>Neu in 0.9.16</kbd> dir eine Frage stellen, ohne auf die Antwort zu warten | `question` | keine für die eigene Session; prompt für eine andere |
| [`list_questions`](#list-questions) | <kbd>Neu in 0.9.16</kbd> die Asks der Konversation zeigen | | read |
| [`withdraw`](#withdraw) | <kbd>Neu in 0.9.16</kbd> einen Ask zurückziehen | `question_id` | read |
| [`list_projects`](#projects) | <kbd>Neu in 0.9.35</kbd> die Projekte auflisten | | read |
| [`read_project`](#projects) | <kbd>Neu in 0.9.35</kbd> Meilensteine, Slices, Links und jüngsten Verlauf eines Projekts lesen | `project` | read |
| [`next_slice`](#projects) | <kbd>Neu in 0.9.35</kbd> die erste fertige Slice nennen, deren Abhängigkeiten geprüft sind | `project` | read |
| [`update_slice`](#projects) | <kbd>Neu in 0.9.35</kbd> eine Slice weiterbewegen, ihre Notizen ändern oder einen Link hinzufügen | `project`, `slice` | prompt |
| [`update_project`](#projects) | <kbd>Neu in 0.9.35</kbd> ein Projekt anlegen, ändern, seine Meilensteine und Slices planen, einen Meilenstein abschließen | `project` | full |
| [`browser`](#browser) | <kbd>Neu in 0.9.39</kbd> in einem Tab arbeiten, den du aus deinem eigenen Chrome freigegeben hast | `relay`, `op` | full |
| [`list_pipelines`](#pipelines) | <kbd>Neu in 0.9.45</kbd> die Pipelines auflisten, jede mit ihrer `use`-Zeile | | read |
| [`read_pipeline`](#pipelines) | <kbd>Neu in 0.9.45</kbd> eine Pipeline lesen: Text, Probleme, Revisionen, Schalter und Aufrufe | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>Neu in 0.9.45</kbd> eine Pipeline anlegen, ändern, aktiv schalten, löschen oder zurücksetzen | `pipeline`, `version` (nicht mit `create`) | full |
| [`run_pipeline`](#pipelines) | <kbd>Neu in 0.9.45</kbd> einen Lauf starten und mit `wait_seconds` auf ihn warten | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>Neu in 0.9.45</kbd> einen Lauf und seine Schritte lesen oder die Läufe einer Pipeline auflisten | `run` oder `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>Neu in 0.9.45</kbd> einen Lauf pausieren, fortsetzen, abbrechen, stoppen oder wiederholen, Arbeit zurückschicken und die Schalter einer Pipeline setzen | `run` und `control`, oder `pipeline` und `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>Neu in 0.9.45</kbd> das Ergebnis des eigenen Pipeline-Schritts der Session abgeben; nur die Session dieses Schritts kann das | `run`, `step` | read |

<kbd>Neu in 0.9.45</kbd> Bei Projekten und Pipelines prüft auch das Relay, das sie hält,
die Stufe: Es hält die Aufrufe eines gekoppelten Relays auf seine eigene Stufe
unter **Agents may** für jenes Relay, egal was das aufrufende Relay erlaubt,
nach den Stufen in dieser Tabelle; das Ergebnis einer Commit-Prüfung braucht
*prompt*, und ein Projekt umziehen, Beanspruchungen freigeben und eine Gruppe
anhängen brauchen keine. Unter der Stufe lautet die Antwort
`REMOTE_RELAY_FORBIDDEN`, mit der Berechtigung und der nötigen Stufe, und
nichts wird gelesen oder geändert; der aufrufende Agent sieht das als von
jenem Relay verboten. Eine Kopplung, die ohne Berechtigung gespeichert ist,
behält *full*; eine unbekannte gilt als *read*.

Ein Ergebnis ist JSON, <kbd>Neu in 0.9.32</kbd> ohne Einrückung. Ein Aufruf, der geklappt hat, hat `"ok": true`, das `relay`, auf dem er
gearbeitet hat, und eine einzeilige `summary`; ein Aufruf, der fehlgeschlagen ist, hat `"ok": false`, einen `code`
und einen Text in `error` ([Fehler](#errors)). Die Beispiele unten zeigen die wichtigsten
Felder, mit erfundenen Namen und IDs.

<kbd>Neu in 0.9.16</kbd> Ein Argument, das eine Aktion nicht annimmt, wird nie stillschweigend
verworfen. `create_session` und `update_session` lehnen den Aufruf mit
`REMOTE_RELAY_INVALID_INPUT` ab, nennen ihre eigenen Argumente und ändern nichts:
`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.`
Jede andere Aktion läuft trotzdem und listet die Argumente, die sie nicht angenommen hat, in
`ignored` in ihrem Ergebnis auf, bis zu 20. Ein leerer Wert (`null`, `""`, `false` oder eine
leere Liste) zählt als kein Argument, weil manche Provider jedes Feld senden.

<a id="finding"></a>

### Relays und Sessions finden

<a id="list-relays"></a>

#### `list_relays`

Listet die gekoppelten Relays mit `name`, `url`, `online`, `version`, `permission`
und `unlocked` auf. Wenn Agent-Sessions eingeschaltet sind, kommt dieses Relay zuerst, markiert mit
`"self": true`. Gibt auch die Wartegrenze dieses Relays zurück. Es ist die einzige
Aktion, die ohne Erwähnung und ohne `relay` funktioniert. <kbd>Neu in 0.9.44</kbd> Auf
einem Relay, auf dem nichts gekoppelt ist und Agent-Sessions aus sind, sagt sie
das.
<kbd>Neu in 0.9.46</kbd> `list_relays` und `relay_info` zeigen für ein Relay außerdem
`storageHold`: `null` oder die [Pause](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold) mit
Ursache, freiem Platz und seit wann.

```json
{ "action": "list_relays" }
```

```json
{
  "ok": true,
  "summary": "list_relays: 2 relays, 1 unlocked",
  "self": { "name": "desk" },
  "relays": [
    { "name": "desk", "self": true, "online": true, "version": "0.9.19", "permission": "full", "unlocked": true },
    { "name": "build-box", "url": "https://build-box.example.com", "online": true, "version": "0.9.19", "permission": "full", "unlocked": false }
  ],
  "limits": { "maxWaitSeconds": 600, "maxActiveSessions": 4 }
}
```

<a id="relay-info"></a>

#### `relay_info`

Was ein Relay bietet, damit der Agent einen Provider, ein Modell und einen Ordner für
eine neue Session wählen kann: seinen Namen, seine Version und Plattform, ob es Prompts von Agents
annimmt, jeden Provider mit seinen Modellen und Reasoning-Efforts,
den Standard-Arbeitsordner und die zuletzt genutzten Arbeitsordner und die [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#modes).
<kbd>Neu in 0.9.30</kbd> Ein Relay, auf dem Copilot [ausgeschaltet](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) ist,
listet Copilot (`github`) als nicht eingerichtet. Von einem Relay aus gesehen,
das noch auf 0.9.29 läuft, ist es als eingerichtet gelistet, aber ein
`create_session` dafür wird dort trotzdem abgelehnt, und es wird nichts
angelegt.
<kbd>Neu in 0.9.46</kbd> Es listet `toolKeys`, die Keys, die die
[`tools`](#session-tools) einer Session nennen dürfen.

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>Neu in 0.9.32</kbd> Ohne weitere Argumente antwortet es mit einer Übersicht: pro
Provider `modelCount` und die `efforts`, die seine Modelle annehmen, aber keine
Modellliste (<kbd>Neu in 0.9.43</kbd> und kein `defaultModel`: Kein Provider hat eins;
vor 0.9.43 nannte die Übersicht es, mit den Efforts, die dieses Modell
annahm); die 15 Session-Gruppen mit der jüngsten
Aktivität, wobei `moreGroups` den Rest zählt; acht zuletzt genutzte Ordner; und
einen `hint`, wie man mehr bekommt. `provider` listet die Modelle dieses einen
Providers und die Reasoning-Efforts, die jedes annimmt, und `verbose: true` gibt jede
Liste vollständig zurück, wie vor 0.9.32. Ein unbekannter Provider wird mit der
Liste der Namen abgelehnt. Das Relay, auf dem der Agent läuft, baut die
Antwort, sie ist also auch gegenüber einem gekoppelten Relay auf 0.9.31
dieselbe.

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>Neu in 0.9.16</kbd> Es listet auch die [Session-Gruppen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) des Relays in `groups` auf, also die, die ein
[`create_session`](#create-session) dort nennen darf: jede mit `id`, `name` (was die Seitenleiste zeigt; der
Titel der Kopf-Session bei einer Gruppe, die niemand benannt hat) und `memberCount`, die Gruppe
mit der jüngsten Aktivität zuerst. Aufgeführt sind nur Gruppen mit mindestens einer Session, die
nicht gelöscht ist, höchstens 50; `groupsTotal` sagt, wie viele es gibt, wenn
es mehr sind. <kbd>Neu in 0.9.32</kbd> Die Übersicht listet 15 davon; `verbose: true`
listet alle. IDs und Titel der Mitglieder stehen nicht darin. Wenn die Gruppen des Relays
nicht gelesen werden können, zum Beispiel weil es ein älteres OAR ausführt, ist `groups` `null`,
und `groupsNote` sagt, warum, und dass `create_session` dort kein `group` annehmen kann.

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>Neu in 0.9.25</kbd> Für [Bild-Chats](#images) sagt es außerdem, ob das Relay Bilder
in einem Prompt annimmt (`imageInputs`), und listet in `imagePresets` die
Presets, die ein Prompt nennen darf: die fünf eingebauten und die eigenen des
Besitzers.

<a id="usage"></a>

#### `usage` <kbd>Neu in 0.9.10</kbd>

Was der Plan jedes Providers auf einem Relay noch übrig hat (siehe [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29)), damit ein Agent nachsehen kann, bevor er
Arbeit beginnt, die etwas kostet: je Provider einen Status und seine Anzeigen (verbraucht, Kontingent,
verbleibend, Auslastung, Zeitpunkt des Zurücksetzens) und ob ein [Nutzungslimit von Claude dort Turns
pausiert hat](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29). Provider, die nicht eingerichtet sind oder nicht erfasst werden, sagen das.
<kbd>Neu in 0.9.30</kbd> Solange Copilot auf dem Relay [ausgeschaltet](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch)
ist, hat die Antwort keinen Eintrag für Copilot.
<kbd>Neu in 0.9.25</kbd> `openaiImages` gibt die heutigen OpenAI-Bildausgaben des Relays
an, sein [Tageslimit](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap) und was übrig ist, etwa
`today USD 1.20 of the daily cap of USD 5.00 (24 %), USD 3.80 left`.
Kontonamen, Adressen und Tokens sind nie enthalten.

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

Listet Sessions mit `id`, `title`, `provider`, `model`, `state`, `cwd`, dem
Zeitpunkt der letzten Aktivität und einer Nachrichtenzahl auf. `state` ist `running_turn`,
`background_only` (der Agent hat geantwortet, [Hintergrundarbeit](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) läuft noch) oder
`idle`; `tasks` listet die Hintergrund-Agents und Shell-Tasks auf.

<kbd>Neu in 0.9.11</kbd> Eine Session in einer [Session-Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) hat auch `group`: deren `id`, deren `name`
und die `role` der Session darin, `head` oder `member`. <kbd>Neu in 0.9.16</kbd>
`create_session` kann die Session, die es erstellt, in eine bestehende Gruppe setzen, und
[`update_session`](#update-session) kann eine Session in eine Gruppe verschieben oder aus ihr
herausnehmen. <kbd>Neu in 0.9.34</kbd> Beide legen eine neue Gruppe nur mit deiner
[Erlaubnis](#create-group-new) an. Gruppen umbenennen, auflösen und neu ordnen bleibt dir überlassen.

<kbd>Neu in 0.9.20</kbd> Eine [Plan-only](#plan-only)-Session hat `"planOnly": true`, hier
und in `read_session`.

<kbd>Neu in 0.9.21</kbd> Eine Session mit einem Worker-Prozess hat `worker`, hier und in
`read_session`: dessen `kind`, den `buildId`, mit dem er gestartet ist, und
`stale`, `true`, solange er anderen Code als dieses Relay ausführt. Das Relay
ersetzt einen solchen Worker, sobald die Session untätig ist; siehe [Worker
nach einem Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle). Ein
gekoppeltes Relay mit einer Version vor 0.9.21 gibt `buildId` als `null` und nie `stale`. <kbd>Neu in 0.9.48</kbd> Solange
ein veralteter Worker wartet, sagt `worker.hold`, worauf: `turn`, `question`,
`compaction`, `background`, `settle` (die paar Sekunden nach einem Turn) oder
`quiet`.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active`: arbeitet gerade. `recent`: neueste zuerst. `all`: alles seitenweise durchgehen. |
| `query` | Text | | nur Sessions, deren Titel dies enthält |
| `limit` | 1–100 | 20 | Seitengröße. <kbd>Neu in 0.9.43</kbd> Mit `scope` `all` läuft eine Seite bis zum Ende der Gruppe, in der ihre letzte Session liegt, auch über `limit` hinaus, damit keine Session einer großen Gruppe übersprungen wird |
| `cursor` | Text | | der `nextCursor` der vorigen Seite |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

Liest die letzten Nachrichten einer Session, zusammen mit dem, was dort
gerade passiert: ihren `state`, eine Antwort, die noch geschrieben wird (`inFlight`), und alle
`pendingQuestions`, die auf eine Antwort warten (<kbd>Neu in 0.9.16</kbd> jede mit `kind`:
`ask` für einen [Ask](#asks), `ask_user` für eine Karte, auf die die Session wartet). <kbd>Neu in 0.9.11</kbd> Bei einer Session in einer Gruppe fügt `group`
die anderen Mitglieder hinzu, bis zu 50, jedes mit `id`, `title`, `role`, `state` und
`archived`, wenn es archiviert ist.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `session` | ID | Pflicht | aus `list_sessions` oder `create_session` |
| `last` | 1–50 | 10 | wie viele der letzten Nachrichten |
| `before` | Text | | der `olderCursor` des vorigen Lesens, um zurückzublättern |
| `include_activity` | true \| false | false | die Zeilen der Tool-Aktivität jeder Antwort einschließen |
| `max_chars` | 500–50000 | 12000 | Textbudget für das ganze Ergebnis; lange Nachrichten werden gekürzt und mit `truncated` markiert |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>Neu in 0.9.12</kbd> Jeder der `tasks` der Session hat auch seine `taskId`, `output`
(ob es Ausgabe gibt, die man mit [`read_task_output`](#read-task-output) lesen kann)
und, bei einem Befehl, dessen Ausgabe in einer Datei steht, `health`: `minutesSinceOutput`,
`quiet` und `quietAfterMinutes` (die [Einstellung für
stille Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#quiet) des Relays), während er läuft, und die
`counts` des Testlaufs, wenn es welche gibt.

<a id="read-task-output"></a>

#### `read_task_output` <kbd>Neu in 0.9.12</kbd>

Liest das Ende der Ausgabe eines Shell-Befehls oder Monitors im Hintergrund, dieselbe
Ausgabe, die die [Task-Konsole](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#console) zeigt:
während der Task läuft und noch eine Stunde, nachdem er geendet hat. Ein Agent kann prüfen,
ob ein Build auf einem anderen Relay noch beschäftigt ist, still geworden ist oder fehlgeschlagene
Tests hat, ohne den Agent zu fragen, der ihn gestartet hat.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `session` | ID | Pflicht | die Session, die den Task ausführt |
| `task_id` | ID | Pflicht | die `taskId` aus den `tasks` von `read_session` |
| `lines` | 1–500 | 200 | wie viele der letzten Zeilen |

Das Ergebnis hat `task` (Beschreibung, Typ, Start, `status` und `exitCode`),
`tail` (die Zeilen, als reiner Text ohne Farben, eine wiederholte Zeile markiert mit
`[×N]`), `truncated`, wenn davor noch mehr kommt, `stall` (Minuten seit
der letzten Ausgabe und `quiet` gemessen an der Einstellung des Relays), während der Task läuft,
und `counts` mit dem Test-Runner und seinen bestandenen, fehlgeschlagenen und übersprungenen Tests, wenn die
Ausgabe ein [Testlauf](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#test-runs) ist.
Zugangsdaten werden wie in der Konsole unkenntlich gemacht. Eine `note` sagt, wenn nur das Ende der
Ausgabe existiert, wenn die Ausgabe nicht mehr da ist oder wenn der Prozess des Agents
danach gefragt wurde und der Aufruf in ein paar Sekunden wiederholt werden sollte.

```json
{ "action": "read_task_output", "relay": "build-box", "session": "3f9c…", "task_id": "b7k2…", "lines": 50 }
```

```json
{
  "ok": true,
  "summary": "read_task_output → build-box session 3f9c2a1e task b7k2m9q4: 50 lines, running, last output 14 min ago, 412 passed, 2 failed",
  "task": { "id": "b7k2…", "description": "npm test", "type": "local_bash", "status": "running", "exitCode": null },
  "stall": { "minutes": 14, "since": "2026-10-18T09:12:00.000Z", "quiet": true, "quietAfterMinutes": 10 },
  "counts": { "runner": "vitest", "passed": 412, "failed": 2, "skipped": 0, "final": false },
  "tail": ["…"],
  "truncated": true
}
```

Ein Task, der nicht läuft und nicht innerhalb der letzten Stunde geendet hat, antwortet mit
`REMOTE_RELAY_NOT_FOUND`; ein Relay älter als 0.9.12 antwortet mit
`REMOTE_RELAY_UNSUPPORTED`.

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>Neu in 0.9.30</kbd>

Liest das Ende des eigenen Worker-Logs der aufrufenden Session auf dem Relay,
auf dem sie läuft, also das Log, das dir [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#worker-log)
zeigt, mit unkenntlich gemachten Zugangsdaten. Ein Agent kann nachsehen, warum
sein eigener Worker einen Fehler gemeldet hat, ohne dich zu bitten, das Log zu
öffnen.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `relay` | `"this"` | erforderlich | nur das Relay, auf dem die Session läuft |
| `lines` | 1–500 | 200 | wie viele der letzten Zeilen |

Das Ergebnis hat `tail` (die Zeilen, als reiner Text ohne Farben, eine
wiederholte Zeile markiert mit `[×N]`), `truncated`, wenn davor noch mehr
kommt, und `log` mit dem Provider, der Session, `path`, `size` und
`lastWriteAt` der Datei und in `previous` der früheren Datei (`.1`), in die ein
Neustart des Workers das bisherige Log verschoben hat. Ein Worker, der noch nichts
geschrieben hat, liefert ein leeres `tail`, den Log-Ordner und eine `note`.

Es nimmt kein `session`: Ein Worker-Log wird nur von seiner eigenen
Konversation gelesen, daher wird das Nennen einer Session mit `REMOTE_RELAY_INVALID_INPUT`
abgelehnt und das eines anderen Relays mit `REMOTE_RELAY_UNSUPPORTED`. Eine Session auf
einem anderen Relay kann man bitten, ihr eigenes zu lesen und daraus zu
zitieren. Es braucht keine Einstellung unter **Agent sessions**.

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### Prompten

<a id="send"></a>

#### `send`

Reiht einen Prompt in einer bestehenden Session ein und wartet auf die Antwort.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `session` | ID | Pflicht | |
| `text` | Text, bis zu 100.000 Zeichen | Pflicht | der Prompt |
| `wait_seconds` | 0–3600 | 120 | wie lange auf die Antwort gewartet wird; `0` kehrt sofort zurück. Siehe [Warten](#waiting). |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` reiht den Prompt hinter dem laufenden Turn ein oder steuert ihn hinein, wo der Provider das unterstützt. `fail` lehnt ab, wenn die Session beschäftigt ist. |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | der eigene Modus der Session | [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) für diesen Turn. <kbd>Neu in 0.9.20</kbd> Ohne ihn bleibt der Modus der Session unberührt; früher lief der Turn im Modus der aufrufenden Session. Bei einer [Plan-only](#plan-only)-Session abgelehnt, außer er ist `plan` |
| `model` | Text | die Session behält ihr eigenes | stellt die Session auf dieses [Modell](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29) um. <kbd>Neu in 0.9.13</kbd> Wird zuerst geprüft: siehe [Welche Modelle angenommen werden](#models). <kbd>Neu in 0.9.43</kbd> Eine Session ohne eigenes Modell nimmt das Modell, das ihre Nachrichten zuletzt nannten; gibt es keins, wird ein Senden an eine Copilot-Session abgelehnt (409 `CONVERSATION_MODEL_REQUIRED`, „Choose a model in ⚙ and send again. Nothing was sent.“) <kbd>Neu in 0.9.45</kbd> Eine Claude-, Claude-API- oder DeepSeek-Session ohne eigenes Modell läuft auf ihrem festgelegten Modell, sonst auf ihrer gespeicherten Modellvorgabe, und legt es fest; gibt es keins von beiden, wird das Senden mit 409 `CONVERSATION_MODEL_REQUIRED` und den Modellen dieses Providers abgelehnt. Ein gespeichertes oder festgelegtes `auto` zählt dort als kein Modell |
| `effort` | Text | die Session behält ihren eigenen | [Reasoning-Effort](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#effort), zum Beispiel `low`, `medium`, `high`; das andere Relay entscheidet, ob sein Modell ihn annimmt. Eine DeepSeek-Session läuft mit `low`, `high` oder `max` und bildet andere Namen darauf ab, zum Beispiel `medium` auf `high` ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#reasoning-effort)) |
| `images` | bis zu 4 absolute Pfade | keine | <kbd>Neu in 0.9.25</kbd> nur für eine [Bild-Session](#images): PNG-, JPEG- oder WebP-Dateien auf dem Ziel-Relay, die das Modell bearbeitet oder von denen es ausgeht, die erste als Grundlage |
| `image` | Objekt | die Standards der Session | <kbd>Neu in 0.9.25</kbd> nur für eine [Bild-Session](#images): `size`, `quality`, `count`, `output_format`, `background` und `preset` für diesen Turn |
| `provider` | `claude` \| `claude-api` | die Session behält ihre Abrechnung | <kbd>Neu in 0.9.18</kbd> nur für eine Claude-Session: `claude` (das Abo) oder `claude-api` (der API-Key). Die andere Abrechnung zu nennen [stellt die Session um](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing), ab ihrem nächsten Turn, zusammen mit dieser Nachricht. Siehe [Die Abrechnung umstellen](#send-billing) |

```json
{ "action": "send", "relay": "build-box", "session": "3f9c…", "text": "Did last night's deploy go through? Answer in two lines." }
```

```json
{
  "ok": true,
  "relay": "build-box",
  "status": "done",
  "session": "3f9c…",
  "message_id": "b41e…",
  "reply": { "text": "Yes. The deploy finished at 02:14 and the health check is green.", "model": "…" }
}
```

<a id="send-billing"></a>

#### Die Abrechnung einer Claude-Session umstellen <kbd>Neu in 0.9.18</kbd>

`send` mit `provider` verschiebt eine Claude-Session zwischen dem Abo und dem
API-Key für Claude API und sendet die Nachricht, in einem Aufruf: Eine abgelehnte Umstellung sendet
nichts, und eine abgelehnte Nachricht stellt nichts um. Die andere Abrechnung muss auf dem
Ziel-Relay eingerichtet sein. Die Freigabekarte, wo eine gefragt wird, sagt
`Switches billing to API key` oder `Switches billing to subscription`.

- Eine Umstellung, die das Ziel-Relay ablehnt, kommt mit
  `REMOTE_RELAY_PROVIDER_UNAVAILABLE` zurück, wenn Claude API oder Claude dort nicht
  eingerichtet ist oder das [Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap)
  erreicht ist, und mit `REMOTE_RELAY_UNKNOWN_MODEL`, wenn das Modell der Session nicht auf
  der Liste der anderen Seite steht. `remoteCode` trägt den eigenen Code des Relays, zum
  Beispiel `CLAUDE_API_CAP_REACHED`.
- Ein Relay vor 0.9.18 kann nicht umstellen: Der Aufruf wird mit
  `REMOTE_RELAY_UNSUPPORTED` abgelehnt, und nichts wird gesendet.
- Ohne `provider` behält die Session ihre Abrechnung. Ein `send` an eine Session, die
  über den Key läuft, während das Limit erreicht ist, wird abgelehnt, und nichts wird eingereiht: Sende mit
  `provider: "claude"`, um sie auf das Abo zu verschieben, oder bitte den Benutzer, das
  Limit anzuheben.

<a id="create-session"></a>

#### `create_session`

Startet eine neue Session und gibt ihr ihren ersten Prompt. Die neue Session weiß
nichts von der Konversation, aus der sie gestartet wurde, daher muss der Prompt für
sich allein stehen.

Nimmt `text`, `wait_seconds`, `mode`, `model` und `effort` wie `send` an, und dazu
die Parameter unten. Anders als bei `send` ist ein weggelassener `mode` der Modus
der aufrufenden Session.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>Neu in 0.9.17</kbd> \| `claude-api` <kbd>Neu in 0.9.18</kbd> | der Provider des Aufrufers | muss auf dem Ziel-Relay [aktiviert](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#switching-on) sein. <kbd>Neu in 0.9.19</kbd> Das Tool nimmt jede Provider-ID; das Relay, auf dem die aufrufende Session läuft, prüft sie gegen die Provider, die es jetzt hat, wie [`relay_info`](#relay-info) sie auflistet, und nennt sie, wenn es eine ablehnt. Auf dem Ziel-Relay muss der Provider weiterhin aktiviert sein. Eine Session, die mit 0.9.19 oder später gestartet wurde, kann deshalb die Provider eines späteren Updates nutzen, ohne Neustart. <kbd>Neu in 0.9.30</kbd> Wo Copilot [ausgeschaltet](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) ist, wird ein `create_session`, das dort auf Copilot landet, ob genannt oder als Provider des Aufrufers, mit `REMOTE_RELAY_PROVIDER_UNAVAILABLE`, `remoteCode` `COPILOT_NOT_ENABLED` und den angebotenen Providern abgelehnt. Für den Agent wird nichts anderes gewählt, er nennt also einen davon |
| `model` | Text | das Modell des Aufrufers, wenn das Ziel es für diesen Provider anbietet, auch bei Claude Cloud und Bild-Sessions | <kbd>Neu in 0.9.13</kbd> wird zuerst geprüft: siehe [Welche Modelle angenommen werden](#models). <kbd>Neu in 0.9.43</kbd> Bietet das Ziel das Modell des Aufrufers nicht an, wird ein `create_session` ohne `model` mit `REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode` `MODEL_REQUIRED` und den angebotenen Modellen abgelehnt: `Name a model: <the ids on offer>. No session was created.` Kein Standardmodell wird gewählt; vor 0.9.43 sprang das Standardmodell des Ziels ein |
| `cwd` | Pfad | der Standardordner des Ziels | Arbeitsordner. Nicht mit `claude-cloud`. |
| `repo` | `owner/repo` oder eine GitHub-URL | | nur mit `claude-cloud`, und dort Pflicht: das Repository, das die Cloud-Session [klont](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#start) |
| `branch` | Branch-Name | der Standard-Branch des Repositorys | nur mit `claude-cloud` |
| `title` | Text | die erste Zeile des Prompts | Titel der Session |
| `group` | eine Gruppen-ID (`grp_…`) oder ein Name, bis zu 200 Zeichen | siehe unten | <kbd>Neu in 0.9.16</kbd> eine [Session-Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) auf dem Ziel-Relay, in die die neue Session kommt; <kbd>Neu in 0.9.34</kbd> ein neuer Name legt nur mit deiner Erlaubnis eine an. Siehe [In eine Gruppe setzen](#create-group) |
| `planOnly` | true \| false | false | <kbd>Neu in 0.9.20</kbd> startet eine [Plan-only](#plan-only)-Session. Ohne `mode` startet sie in *plan*; ein anderer Modus wird abgelehnt, und nichts wird angelegt |

Was der Agent weglässt, folgt der Session, in der er arbeitet, soweit das
Ziel-Relay es anbietet. <kbd>Neu in 0.9.25</kbd> `images` und `image` wirken wie bei `send`
und starten eine [Bild-Session](#images); vor 0.9.25 konnte ein
[OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image) so nicht gestartet werden.

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

Eine Claude-Cloud-Session nimmt statt eines Ordners ein Repository:

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "claude-cloud",
  "repo": "example-org/sample-repo",
  "branch": "feature/banner",
  "text": "On branch feature/banner, change the sample banner text to \"Hello\" and push. Report what changed.",
  "wait_seconds": 60
}
```

Das Ergebnis ist dasselbe wie bei `send`, dazu das, womit die Session gestartet wurde:
`provider`, `model`, `mode`, `effort`, `title` und `repo` / `branch` bei einer
Cloud-Session. <kbd>Neu in 0.9.16</kbd> Es hat auch `group`, die Session-Gruppe, in die die neue
Session gekommen ist, so wie [`list_sessions`](#list-sessions) sie zeigt (`id`, `name`, `role`), oder `null`.

<a id="create-group"></a>

#### In eine Gruppe setzen <kbd>Neu in 0.9.16</kbd>

Ohne `group` kommt eine Session, die auf diesem Relay gestartet wird, in die Gruppe der
Session, die sie gestartet hat, oder gründet eine Gruppe mit dieser Session als Kopf. Eine
Session, die auf einem gekoppelten Relay gestartet wird, kommt in keine Gruppe.

Mit `group` kommt die neue Session stattdessen in diese bestehende Gruppe, auf diesem
Relay oder auf einem gekoppelten. Der Agent nennt die Gruppe über ihre `id` oder über ihren Namen,
so wie [`relay_info`](#relay-info) ihn auflistet, in beliebiger Groß- und Kleinschreibung. Ein leeres `group` zählt als keine Gruppe.

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

Das Relay schlägt die Gruppe auf dem Ziel nach, bevor es eine Freigabekarte zeigt,
wie beim Modell, und die Karte nennt sie (`Group: Release 2.4 (grp_…)`).
Nichts wird erstellt, wenn:

- der Name auf mehr als eine Gruppe passt. Der Aufruf wird mit
  `REMOTE_RELAY_UNKNOWN_GROUP` abgelehnt, und `error` und `groups` listen die
  Gruppen dieses Namens auf: `… Pass the id.`
- die Gruppe zwischen dem Nachschlagen und dem Start aufgelöst wurde. Derselbe Code.
- die Gruppen des Ziels nicht gelesen werden können. Ein Relay, das zu alt für `group` ist, antwortet mit
  `REMOTE_RELAY_UNSUPPORTED` (`The target relay doesn't support groups on create_session yet: …`);
  eines, das nicht antwortet oder das Token ablehnt,
  antwortet mit seinem üblichen Code.

<kbd>Neu in 0.9.27</kbd> Von 0.9.27 bis 0.9.33 stoppte eine Gruppe, die das Ziel nicht
hatte, den Aufruf nicht: Nur du hast Gruppen angelegt, also startete die
Session in keiner Gruppe, und das Ergebnis hatte `groupWarning`: `The session was created in no group: … has no session group
"Relase", and only the owner makes groups. Tell the user; name an existing
group next time (relay_info with verbose true lists them all).`
Vor 0.9.27 wurde ein solcher Aufruf mit `REMOTE_RELAY_UNKNOWN_GROUP`
abgelehnt.

Wenn die Session erstellt wurde, aber nicht in der gewünschten Gruppe gelandet ist, hat das
Ergebnis `groupWarning`, seine `summary` endet mit `(no group: …)`, und die
`note` bittet den Agent, es dir zu sagen. Du kannst die Session dann von Hand verschieben.

<a id="create-group-new"></a>

#### Eine Gruppe anlegen <kbd>Neu in 0.9.34</kbd>

Einer Gruppe beizutreten, die da ist, braucht nichts weiter. Ein Name, der dort
keine Gruppe ist, legt nur dann eine an, wenn du Agents erlaubst,
Session-Gruppen anzulegen:

- **Create session groups** steht auf **Always allow** in
  [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups-setting);
- du hast früher in dieser Konversation **Allow for this session** gewählt;
- oder eine Karte im laufenden Turn des Agents fragt dich: **Allow once**,
  **Allow for this session**, **Always allow** oder **No**. Siehe
  [die Karte](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups-card).

Du antwortest auf dem Relay, auf dem der Agent läuft, auch für eine Gruppe auf
einem gekoppelten Relay. Ohne deine Erlaubnis wird nichts angelegt oder
gestartet: Der Aufruf wird mit `403 AGENT_RIGHT_REQUIRED` abgelehnt, oder mit
`REMOTE_RELAY_NO_ACTIVE_TURN`, wenn kein Turn lief, in dem gefragt werden
konnte. Eine ID, die es nicht gibt, oder ein Name, den mehrere Gruppen teilen,
wird abgelehnt, und nichts wird angelegt.

Ein gekoppeltes Relay mit einem älteren OAR legt keine Gruppen für Agents an:
Die Session startet dort in keiner Gruppe, und `groupWarning` sagt das.

Eine Gruppe, die ein Agent angelegt hat, verschwindet, sobald ihre letzte
Session sie verlässt. Gruppen umbenennen, auflösen und neu ordnen bleibt dir
überlassen.

<a id="update-session"></a>

#### `update_session` <kbd>Neu in 0.9.16</kbd>

Ändert die Einstellungen einer anderen Session für ihre nächsten Turns, ohne sie zu prompten,
und antwortet mit den Einstellungen, die sie jetzt hat, und dem, was sich geändert hat. Es funktioniert auf diesem Relay
und auf einem gekoppelten.

| Parameter | Typ | |
|---|---|---|
| `session` | ID, Pflicht | die Session, die geändert wird |
| `model` | Text | das Modell der Session ab jetzt. Geprüft wie bei `send`: siehe [Welche Modelle angenommen werden](#models). Eine Grok-Session behält das Modell, mit dem sie gestartet wurde |
| `effort` | Text | der [Reasoning-Effort](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#effort) ab jetzt; einer, den ihr Modell annimmt. Nicht für Claude Cloud |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | der [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) der Session |
| `auto_compact_window` | Tokens oder `0` | das [Auto-Kompaktierungsfenster](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#slider): 100.000, 150.000, 200.000, 300.000, 500.000 oder 1.000.000; eine andere Zahl geht auf die nächstliegende, und `0` ist der Standard des Modells |
| `title` | Text | der neue Titel |
| `group` | Gruppen-ID oder Name oder `"none"` | verschiebt die Session in diese [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29); <kbd>Neu in 0.9.34</kbd> ein Name, den das Relay nicht hat, legt nur mit deiner Erlaubnis eine Gruppe an, wie bei [`create_session`](#create-group-new); `"none"` (oder `null`) nimmt die Session aus ihrer Gruppe |
| `thinking_enabled` | true \| false | ob eine Claude-Session in ihren nächsten Turns denkt ([Thinking](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#thinking-control)) |
| `thinking_display` | `summarized` \| `omitted` | ob der Thinking-Text einer Claude-Session in ihrem Verlauf erscheint |
| `cwd` | Pfad | der Arbeitsordner der Session. Ihre CLI startet dort neu |
| `planOnly` | true \| false | <kbd>Neu in 0.9.20</kbd> `true` macht die Session zu einer [Plan-only](#plan-only)-Session, mit `mode: "plan"`, sofern sie nicht schon in *plan* ist. `false` zählt nur zusammen mit einem anderen Modus |
| `keepAwake` | true \| false | <kbd>Neu in 0.9.48</kbd> `true` hält den Worker der Session am Laufen, wenn das Relay [Worker im Leerlauf stoppt](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#idle-stop); `false` lässt den Leerlauf-Stopp wieder gelten. Setz es nur, wenn der Nutzer darum bittet, oder an einer Session, die du gestartet hast und die laufen bleiben muss. `list_sessions` und `read_session` zeigen `"keepAwake": true` |
| `image` | Objekt | <kbd>Neu in 0.9.25</kbd> die eigenen Standards einer [Bild-Session](#images): `size`, `quality`, `count`, `output_format`, `background`. Die genannten Felder ersetzen die Standards; `auto`, `1` und `png` setzen eins zurück. Kein `preset`: Ein Preset gilt pro Turn |

Mindestens eine Einstellung ist nötig. Jedes andere Argument wird abgelehnt, und nichts wird
geändert. `mayCreateSessions` gehört nicht zu den Einstellungen: `Whether a session may start sessions is the owner's setting alone.`

<kbd>Neu in 0.9.46</kbd> `update_session` ist der einzige Weg, auf dem ein Agent Modus,
Modell, Reasoning-Effort, Auto-Kompaktierungsfenster oder Thinking einer
Session ändert: Die Route, die der Eingabebereich des Browsers benutzt
(`PATCH /api/conversation/:id/preferences`), antwortet dem Token eines Agents
mit 403 `AUTH_RELAY_TOOL_REQUIRED`.

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "model": "claude-sonnet-5-5", "effort": "low", "group": "Release 2.4" }
```

```json
{
  "ok": true,
  "summary": "update_session → desk session 3f9c2a1e: model, effort, group",
  "session": "3f9c…",
  "settings": {
    "model": "claude-sonnet-5-5", "effort": "low", "mode": "agent", "auto_compact_window": "auto",
    "title": "Review: server/", "group": { "id": "grp_…", "name": "Release 2.4", "role": "member" },
    "thinking_enabled": true, "thinking_display": "summarized", "cwd": "/home/dev/projects/shop"
  },
  "changed": ["model", "effort", "group"]
}
```

Ein Wechsel in einen neuen Ordner sagt auch, ob die CLI neu gestartet wurde
(`relaunched`). Ein Aufruf, der
nichts ändern würde, antwortet mit `changed: []` und fragt niemanden. `note` trägt, was
der Agent wissen sollte, zum Beispiel ein Fenster, das auf das nächstliegende gesetzt wurde, oder dass
das Fenster und das Thinking nur für Claude-Sessions gelten (<kbd>Neu in 0.9.18</kbd> Sessions mit Claude
API eingeschlossen) und bei einem anderen Provider nichts ändern. <kbd>Neu in 0.9.17</kbd> Eine DeepSeek-Session bekommt diese Notiz auch, aber
dort wirkt das Fenster sehr wohl, und `0` bedeutet 400.000 Tokens;
`thinking_enabled` wirkt nicht, da eine DeepSeek-Session immer denkt.

**Wer was ändern darf.** Ein Agent ändert frei nur eine Session, die seine eigene
Konversation gestartet hat: auf diesem Relay oder auf einem gekoppelten Relay, wenn jenes Relay
diese Konversation als Starter vermerkt hat. Jede andere Session, deine, die eines anderen
Agents oder die, die den Agent gestartet hat, braucht zuerst dein **Allow**. Eine
Rückfrage-Karte fragt einmal pro Konversation und Relay, nennt die Session und
listet die Änderung auf (`Model: … · Effort: … · Group: …`); **Allow** deckt die späteren
Änderungen dieser Konversation an solchen Sessions dort ab. **Deny** lehnt den Aufruf
mit `REMOTE_RELAY_PERMISSION` ab; eine Konversation ohne laufenden Turn, in dem gefragt werden kann,
bekommt `REMOTE_RELAY_NO_ACTIVE_TURN`. Das andere Relay hält sich selbst an dieselbe Regel. Ein
Agent ändert nie die Konversation, in der er läuft. In den Modi *ask* und *plan*
gilt zusätzlich die übliche Karte für eine schreibende Aktion.

**Bevor sich etwas ändert**, prüft das Relay den ganzen Aufruf auf dem Ziel:
das Modell und den Effort, die Gruppe, den Ordner und ob du gefragt werden musst.
Ein unbekanntes Modell, eine unbekannte Gruppen-ID, ein Gruppenname, der auf zwei
Gruppen passt, ein Ordner, den das Relay nicht verwenden darf, oder ein neuer Ordner für eine beschäftigte Session
lehnt den Aufruf vor jeder Karte ab, und nichts wird geändert.

**Gruppen.**

- <kbd>Neu in 0.9.34</kbd> Einer bestehenden Gruppe tritt die Session ohne Weiteres
  bei. Ein neuer Name legt nur mit deiner Erlaubnis eine Gruppe an, wie bei
  [`create_session`](#create-group-new); ohne sie ändert sich nichts:
  `403 AGENT_RIGHT_REQUIRED`. Von 0.9.27 bis 0.9.33 wurde ein neuer Name mit
  `403 AUTH_PERSON_REQUIRED` abgelehnt, und vor 0.9.27 legte er eine neue
  Gruppe an. Eine unbekannte Gruppen-ID wird mit
  `REMOTE_RELAY_UNKNOWN_GROUP` abgelehnt.
- <kbd>Neu in 0.9.34</kbd> Ein gekoppeltes Relay mit einem älteren OAR legt keine
  Gruppen für Agents an: Eine Session dort in eine Gruppe zu verschieben, die
  dieses Relay nicht hat, wird abgelehnt, und nichts ändert sich.
- Eine Gruppe, die du angelegt hast, wird auf diesem Weg nie entfernt. Wenn ein Agent ihre letzte
  Session herausnimmt, bleibt die Gruppe und erscheint in deiner Seitenleiste als **group · empty** (Gruppe · leer):
  Benenne sie über ihr Menü um oder löse sie auf, oder lass einen Agent sie wieder nennen. Nichts
  entfernt sie von selbst.
- Eine Gruppe, die entstand, als ein Agent Sessions startete, verschwindet,
  sobald sie leer ist.

**Der Ordner.** Ein neues `cwd` startet die CLI der Session in diesem Ordner neu. Es wird
mit `REMOTE_RELAY_BUSY` abgelehnt, solange dort ein Turn eingereiht ist oder läuft oder ein
Hintergrund-Task läuft: `The session cannot move to another folder now: …`. Der
Ordner muss einer sein, den das Relay verwenden darf. Eine Session, die noch nicht gestartet ist, behält
den Ordner für ihren ersten Start. Startet die CLI nicht neu, wird der Ordner
trotzdem für ihren nächsten Start gespeichert, und die Antwort sagt das. Nicht für Claude Cloud,
das auf einem Klon seines Repositorys arbeitet.

**Der Modus**, der so gesetzt wird, gilt bis zum nächsten `update_session`, das
einen anderen Modus nennt. <kbd>Neu in 0.9.20</kbd> Ein `send`, das einen Modus nennt,
führt nur diesen Turn darin aus, und eines ohne `mode` lässt den Modus der
Session, wie er ist. Vor 0.9.20 gab ein `send` ohne `mode` den eigenen Modus
des Aufrufers weiter.

<a id="session-tools"></a>

#### Die Tools einer Session <kbd>Neu in 0.9.46</kbd>

`create_session` und `update_session` nehmen `tools`: eine Map aus
`relay_tool`, `preview` und den eingebauten Arten (`builtin.shell`,
`builtin.edit`, `builtin.read`, `builtin.web`, `builtin.subagents`,
`builtin.skills`), jede `true` oder `false` (`null`: wie die Standards es
vorgeben), oder `"default"` für alle. Es ist dieselbe Auswahl wie im
[Tab 🧰 Tools](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#tools) der Session.

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **Nie über den Standards.** Die Standards des Ziel-Relays (Provider, sonst
  global, sonst an; siehe [Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#tools))
  sind die Obergrenze: `true` für ein Tool, das dort aus ist, wird mit 403
  `TOOL_ABOVE_DEFAULT` abgelehnt, und nichts ändert sich. `false` und
  `"default"` gehen immer durch.
- **Keys, die ein Provider nicht schalten kann** (`builtin.skills` bei Cursor,
  die eingebauten Arten bei Grok), werden gespeichert, ändern aber nichts; die
  Antwort nennt sie in `toolsIgnored`.
- **Ältere Relays.** Gegenüber einem gekoppelten Relay ohne `toolKeys` in
  [`relay_info`](#relay-info) (ein älteres OAR) läuft der Aufruf ohne `tools`
  weiter und antwortet mit `toolsWarning`.
- **Auslesen.** `list_sessions` und `read_session` zeigen `tools`, wenn eines
  aus ist, und `toolsSetBy`, die Session des Agents, die es gesetzt hat.

<a id="plan-only"></a>

#### Plan-only-Sessions <kbd>Neu in 0.9.20</kbd>

`planOnly: true` sperrt eine Session gegenüber Agents in *plan*. Agents setzen
es nur, wenn du darum bittest; der Modus *plan* allein setzt es nie. Du siehst
es als **Plan 🔒** in der Beschriftung des Eingabebereichs und in seinem Feld
**Mode** (Modus) und kannst es jederzeit im Dialog der
Session aufheben, siehe [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#plan-only).

- **Setzen.** `create_session` mit `planOnly: true` und ohne `mode` startet in
  *plan*; mit einem anderen Modus wird es abgelehnt, bevor etwas angelegt wird.
  `update_session` mit `planOnly: true` setzt es auf einer bestehenden Session,
  zusammen mit `mode: "plan"`, sofern die Session nicht schon in *plan* ist.
- **Solange es gesetzt ist**, wird ein `send` oder `update_session`, das einen
  anderen Modus nennt, mit dem Code `plan_only` (HTTP 409) abgelehnt, und nichts
  wird eingereiht oder geändert. Die Ablehnung kommt vor jeder Freigabekarte.
  Bei `update_session` lautet der Grund:

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  Bei `send` nennt der Fehler die Session und ihr Relay und sagt, ohne `mode`
  zu senden, `planOnly` zuerst mit `update_session` aufzuheben oder den
  Nutzer zu fragen.

  Ein `send` ohne `mode` läuft im gespeicherten Modus der Session.
- **Aufheben.** `planOnly: false` zählt nur im selben `update_session`, das
  einen anderen Modus als *plan* nennt:

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  Allein oder mit `mode: "plan"` wird es ignoriert. Bei einer Plan-only-Session
  sagt die Antwort dann `planOnly unchanged: clear it in the same call as the new
  mode.` Ein Client, der jede Eigenschaft als `false` sendet, kann die Sperre
  also nicht aufheben.
- **Ältere Relays.** Ein `create_session` mit `planOnly` an ein Relay vor 0.9.20
  legt die Session ohne Sperre an und sagt das in `planOnlyWarning`. Ein Relay
  auf 0.9.19 sendet bei jedem `send` weiterhin den Modus seines Aufrufers, daher
  wird ein `send` eines Aufrufers auf 0.9.19, der nicht in *plan* ist, an eine
  Plan-only-Session abgelehnt.

Schlägt ein Schritt fehl, nachdem andere geschrieben wurden, listet die Antwort in `changed` trotzdem
auf, was geschrieben wurde. Eine offene Seite zeigt jede Änderung sofort. Ein Relay, das
ein älteres OAR ausführt, antwortet mit `REMOTE_RELAY_UNSUPPORTED`.

<a id="models"></a>

#### Welche Modelle angenommen werden <kbd>Neu in 0.9.13</kbd>

Ein `model` in `send` oder `create_session` wird gegen die Liste geprüft, die **New
Chat** (Neuer Chat) für den Provider auf dem Ziel-Relay anbietet, dieselbe Liste, die
[`relay_info`](#relay-info) mit `provider` zeigt, und zwar vor jeder Freigabekarte. Ein Modell, das
nicht darauf steht, wird mit `REMOTE_RELAY_UNKNOWN_MODEL` abgelehnt, und nichts wird erstellt
oder gesendet:

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

Das Ergebnis trägt auch `suggestions`, die ähnlichen Treffer, und `models`, die
gültigen IDs. Vor 0.9.13 erstellte eine solche ID eine Session mit einem anderen Modell, die
spätere `send`-Aufrufe mit dieser ID nicht erreichen konnten.

<kbd>Neu in 0.9.19</kbd> Copilot-Modell-IDs schreiben sich mit Punkten: `claude-opus-5.5`, nicht Claudes `claude-opus-5-5`. Copilot lehnt die ID eines anderen Providers ab, bevor etwas angelegt wird: mit `COPILOT_MODEL_UNAVAILABLE` und dem ähnlichsten Treffer oder, bei `create_session`, mit dem Code des einen anderen Providers, der die ID führt, etwa `CLAUDE_PROVIDER_REQUIRED`. Eine Copilot-Session wechselt nie wegen ihres Modellnamens zu einem anderen Provider.

| Der Agent übergibt | Was läuft |
|---|---|
| Eine ID aus der Liste, in beliebiger Groß- und Kleinschreibung | Dieses Modell, in der Schreibweise der Liste |
| `opus`, `sonnet` oder `haiku` (Claude) | Das neueste aufgeführte Claude-Modell dieses Namens. Mit `[1m]` seine Variante mit langem Kontext, wenn sie aufgeführt ist |
| Eine Copilot-ID mit ihrem Effort, etwa `gpt-5.4-high` | `gpt-5.4` mit Effort `high`, wenn die Liste diesen Effort für das Modell anbietet. Ein zusätzlich übergebener `effort` hat Vorrang |
| `auto` | Wird weitergegeben |

Wo das Modell, das läuft, von dem gewünschten abweicht, sagt die `modelNote`
des Ergebnisses das. Wenn das Ziel-Relay noch keine Liste für den Provider hat
(seine Modellerkennung ist nicht gelaufen oder fehlgeschlagen), geht das Modell ungeprüft weiter, und
`modelNote` sagt auch das. Ein Relay lehnt ein unbekanntes Copilot-Modell auch ab,
wenn der Agent eines anderen Relays eine Session darauf startet.

<a id="images"></a>

#### Bild-Sessions <kbd>Neu in 0.9.25</kbd>

Eine Bild-Session ist ein [OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image):
Provider `openai` mit einem `gpt-image-*`- oder `dall-e-*`-Modell.
`create_session` mit Provider `openai`, `images` oder `image` und ohne `model`
<kbd>Neu in 0.9.43</kbd> nimmt das Modell der aufrufenden Session nur, wenn dieses Modell
Bilder macht; sonst wird es mit `REMOTE_RELAY_UNKNOWN_MODEL`,
`remoteCode: "MODEL_REQUIRED"` und den angebotenen Bildmodellen abgelehnt, und
keine Session entsteht. Vor 0.9.43 startete es auf dem Bild-Standard des
Relays (siehe [Einen starten](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-start)), und ein
Relay ohne `gpt-image-*`-Modell lehnte es mit
`remoteCode: "OPENAI_IMAGE_NO_MODEL"` ab.

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "openai",
  "title": "Hero art for the docs",
  "image": { "preset": "Photo landscape", "quality": "high", "count": 2 },
  "text": "A paper boat on a sea of printed pages at dawn, flat illustration, calm colours."
}
```

**`image`**, für einen Turn, über den Standards der Session:

| Feld | Werte |
|---|---|
| `size` | `auto` oder `WIDTHxHEIGHT` wie `1536x1024`, im Rahmen dessen, was das Modell nimmt: siehe [die Tabelle](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-composer) |
| `quality` | `auto`, `low`, `medium`, `high`; `xhigh` und `max` auf den Modellen `gpt-image-2.5` und `2.6`; `standard` oder `hd` auf `dall-e-3` |
| `count` | 1 bis 4 (`dall-e-3`: 1). Standard 1 |
| `output_format` | `png` (Standard), `webp` oder `jpeg`; nur `gpt-image-*` |
| `background` | `auto` (Standard), `transparent` (mit `png` oder `webp`) oder `opaque`; nur `gpt-image-*` |
| `preset` | ein Name aus `imagePresets` in [`relay_info`](#relay-info). Die Standards der Session liegen darunter, und die daneben genannten Felder gewinnen darüber. Ein unbekannter Name wird mit der Liste abgelehnt, und nichts wird gesendet |

Jedes Feld wird gegen das Modell der Session geprüft, bevor etwas gesendet
wird. `update_session` mit `image` setzt die Standards, von denen die Turns der
Session ausgehen.

**`images`**, die Bilder, von denen ausgegangen wird: bis zu 4 absolute Pfade
auf dem Ziel-Relay, als Liste oder ein Pfad als Text, jeder eine PNG-, JPEG-
oder WebP-Datei von höchstens 20 MB, 16.384 Pixeln je Seite und 64 Megapixeln.
Das Ziel-Relay liest sie selbst und nimmt nur:

- Dateien im Arbeitsordner der Session, wie er vor der Nachricht war: ein `cd`
  in derselben Nachricht zählt nicht;
- Bilder, die irgendeine Session auf diesem Relay generiert hat, archivierte
  eingeschlossen.

Es folgt Links zur echten Datei und lehnt einen ab, der woandershin führt. Es
liest nie seinen eigenen Datenordner, Uploads, seine Datenbank oder
Konfigurationsdatei, Netzwerkpfade (`\\host\share`) oder eine Datei, deren
erste Bytes kein PNG, JPEG oder WebP sind, was auch immer ihr Name sagt
(ebenso wenig ein animiertes PNG oder WebP). Ein zweimal genannter Pfad oder
zwei Kopien einer Datei zählen einmal. Eine Ablehnung nennt den Grund und
sendet nichts: `REMOTE_RELAY_INVALID_INPUT` mit `remoteCode:
"IMAGE_INPUT_REFUSED"`.

- `images` oder `image` mit einem anderen Provider oder für ein Modell, das
  keine Bilder erzeugt, wird abgelehnt, bevor etwas entsteht.
- Die Pfade werden gegen den Ordner der neuen Session geprüft, also gibt es die
  Session bei `create_session` dann schon: Ein abgelehnter Pfad, ein Preset
  oder eine Option, die das Modell nicht nimmt, lässt sie ohne ihren ersten Prompt, die Antwort nennt sie,
  und ein `send` an sie macht von da aus weiter. Optionen in falscher Form,
  etwa ein `count` von 5, ein unbekanntes Format oder eine verformte Größe,
  werden abgelehnt, bevor etwas entsteht.

**Die Antwort** (`send`, `create_session`, `wait`, `read_session`) listet die
Bilder des Turns als `images: [{ path, width, height, mime }]`, mit den Pfaden
der Dateien auf diesem Relay, die ein späteres `send` anhängen kann, um
weiterzuarbeiten. Hat das Modell keinen Text geschrieben, ist der Antworttext
eine Zeile wie `1 image · 1536x1024 · gpt-image-2`, mit den Kosten am Ende, wo
das Relay sie kennt. Vorschauen erreichen Agents nie.

**Fehler.** Ein gescheiterter Bildaufruf wird höchstens zweimal versucht, und
die Notiz sagt, ob er berechnet worden sein könnte, sodass der Agent es nur
erneut versucht, wenn du die Kosten willst; siehe [Wenn eine Anfrage
scheitert](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-failures).

**Das Tageslimit.** Bild-Turns zählen zum [Tageslimit](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap)
des Relays. Ist es erreicht, wird `send` abgelehnt (`Nothing was sent.`) und
`create_session` für eine Bild-Session, normalerweise, bevor die Session entsteht (`No session
was created.`), mit `REMOTE_RELAY_PROVIDER_UNAVAILABLE` und `remoteCode:
"OPENAI_IMAGE_DAILY_CAP_REACHED"`; ein schon wartender Turn endet mit dieser
Notiz. Kann das Relay die Ausgaben nicht lesen oder braucht es dafür mehr als
5 s, entsteht die Session zuerst, und die Ablehnung kommt beim Senden. Der Agent soll dich bitten, für den Tag mehr zu erlauben, was er selbst
nicht kann. [`usage`](#usage) zeigt die Ausgaben.

**Gekoppelte Relays.** Das Ziel-Relay muss mit 0.9.25 oder neuer laufen
(`imageInputs: true` in `relay_info`); bei einem älteren werden `images` und
`image` abgelehnt, bevor etwas entsteht, gesendet oder geändert wird, mit
`REMOTE_RELAY_UNSUPPORTED`.

<a id="wait"></a>

#### `wait`

Wartet weiter auf eine Antwort, die `send` oder `create_session` nicht rechtzeitig bekommen hat.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `session` | ID | Pflicht | |
| `message_id` | ID | Pflicht | die `message_id`, die `send` oder `create_session` zurückgegeben hat |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### Warten und was zurückkommt

`send`, `create_session` und `wait` warten so lange auf die Antwort, wie der
Agent in `wait_seconds` verlangt, bis zu **Longest wait per tool call** (Längste Wartezeit pro Tool-Aufruf) auf dem Relay,
auf dem der Agent läuft (**Settings → Relays → Agent sessions**): standardmäßig 10 Minuten,
einstellbar von 2 bis 60 Minuten. Hat ein Aufruf mehr verlangt, als das
Relay erlaubt, sagt das Ergebnis das in einer `note`. Wenn die Zeit abgelaufen ist, bekommt der Agent,
was bis dahin da ist, und kann `wait` erneut aufrufen. <kbd>Neu in 0.9.28</kbd> Eine Antwort,
auf die der Agent nicht gewartet hat, geht nicht verloren: Sie kommt später von
selbst in die Konversation des Agents, als [verspätete Antwort](#late-replies).

Ein Turn, der wartet, zählt trotzdem zur **Max turn duration** (Maximale Turn-Dauer) unter **Settings →
General** (Einstellungen → Allgemein).

Der `status` des Ergebnisses sagt, wo die andere Session steht:

| `status` | Bedeutung |
|---|---|
| `queued` | Der Prompt ist angenommen, noch läuft nichts. Auch das, was `wait_seconds: 0` zurückgibt. |
| `running` | Die Zeit war abgelaufen, während der Turn noch lief (`progress` enthält die bisherige Antwort und ihre Aktivität), oder der Agent hat geantwortet, arbeitet aber im Hintergrund weiter (`reply` enthält seine letzte Antwort). |
| `waiting_for_answer` | Der andere Agent hat eine Frage gestellt. `pendingQuestions` listet sie mit ihrer `id`, ihrem Text und ihren Optionen auf. |
| `done` | Fertig. `reply` enthält die Antwort. |
| `failed` | Der Turn ist fehlgeschlagen; die Antwort ist der Fehlertext des Relays. |
| `stopped` | Der Turn wurde gestoppt, bevor er geantwortet hat. |
| `cancelled` | Nichts ist eingereiht oder läuft, und es gibt keine Antwort. |
| `duplicate` | Das andere Relay hat die Nachricht als Wiederholung einer bereits vorhandenen gewertet. |

Jedes solche Ergebnis trägt `session` und `message_id` sowie `openUrl`, einen Link,
der die Session öffnet, wenn das Relay einen hat.

<a id="late-replies"></a>

#### Verspätete Antworten <kbd>Neu in 0.9.28</kbd>

Ein Prompt, der mit `send` oder `create_session` gesendet wurde, bleibt offen,
bis ein Warten dem Agent sein Ende übergibt: `done`, `failed`, `stopped` oder
`cancelled`. Geschieht das nicht, weil der Agent mit `wait_seconds: 0` gesendet
hat, sein Warten abgelaufen ist oder sein Tool-Aufruf aufgegeben wurde, sucht
das Relay, auf dem der Agent läuft, die Antwort von selbst, mit denselben
Abfragen, die ein `wait` nutzt. Es stellt die Antwort als Relay-Ereignis
`late_reply` in die Konversation des Agents zu, so wie [Ereignisse
ankommen](#delivery): als neuer Turn, wenn der Agent nichts tut, in den
laufenden Turn gesteuert, wo der Provider das zulässt, sonst als nächster Turn.
Dafür ist kein Abonnement nötig, und man kann es nicht abonnieren.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **Die Antwort** ist das, was ein `wait` zurückgegeben hätte: die eines
  gesteuerten Prompts, die letzte Folgenachricht eines Hintergrund-Agents, sobald
  seine Arbeit abgeschlossen ist, bis zu 8.000 Zeichen, und die Pfade der Bilder,
  die er erzeugt hat. Ein Turn, der gestoppt wurde oder fehlgeschlagen ist, sagt
  das in der ersten Zeile statt „its reply follows“. Ein `wait`, das aufgerufen
  wird, nachdem die verspätete Antwort zugestellt wurde, antwortet trotzdem, mit
  der `note` *Also delivered to your conversation as a late reply at HH:MMZ.*
- **Bestätigungen wecken niemanden.** Eine Antwort von höchstens 80 Zeichen, die
  mit `[ack]` beginnt oder nur aus Wörtern wie „ok“, „received“, „noted“,
  „thanks“, „got it“, „erhalten“, „danke“, „verstanden“ oder „alles klar“
  besteht, kommt als eine `ack`-Zeile mit der nächsten Relay-Ereignis-Nachricht
  des Agents oder wird nach einem Tag verworfen. Ebenso ein Prompt, der dort
  keine Antwort bekam (abgebrochen) oder dessen Session nicht mehr existiert.
  Eine längere Antwort ist eine verspätete Antwort wie jede andere, ob mit
  `[ack]` oder ohne.
- **Nur ein Hop.** Die verspätete Antwort ist kein Prompt. Die Antwort des
  Agents darauf geht nirgendwohin, und der Turn, den sie startet, benachrichtigt
  keinen beobachtenden Agent. Um zu antworten, ruft der Agent erneut `send` auf,
  und das zählt für den Schleifenschutz wie jeder Prompt.
- **Wie schnell.** Von einer Session auf diesem Relay kommt sie, sobald jener
  Turn endet. Bei einem gekoppelten Relay fragt dieses Relay innerhalb von 15
  Sekunden nach, solange der Prompt jung ist, dann jede Minute bis 2 Stunden,
  alle 5 Minuten bis zu einem Tag und alle 30 Minuten bis 7 Tage, und gibt dann
  auf. Nur das Relay des Absenders tut etwas, daher darf das andere Relay jede
  Version haben.
- **Kein `turn_end` dafür.** Ein beobachtender Agent, der die Session abonniert
  hat, die er gepromptet hat, bekommt das `turn_end` dieses Turns nicht: Die
  verspätete Antwort trägt die ganze Antwort.
- **Kein Empfänger.** Eine verspätete Antwort für eine
  Konversation, die kompaktiert wurde, geht an die Konversation, die ihr gefolgt
  ist. Wurde die Konversation des Absenders archiviert oder gelöscht, bekommt
  eine Session auf diesem Relay, die geantwortet hat, einmal das Relay-Ereignis
  `reply_undelivered`, eine Zeile, die mit *reached nobody: that session was
  archived.* (oder *deleted.*) endet. Die Session eines gekoppelten Relays
  erfährt es nicht; dieses Relay vermerkt es in seinem Log.

<a id="steering"></a>

### Eine andere Session steuern

<a id="answer-question"></a>

#### `answer_question`

Beantwortet eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29), die in einer anderen Session wartet. Agents sollen
dich zuerst fragen, es sei denn, du hast ihnen gesagt, sie sollen selbst entscheiden.

| Parameter | Typ | |
|---|---|---|
| `question_id` | ID, Pflicht | die `id` aus `pendingQuestions` |
| `choices` | Liste von Options-Beschriftungen, bis zu 50 | für eine Frage mit Optionen |
| `answer` | Text | eine Antwort als freier Text |

<kbd>Neu in 0.9.27</kbd> **Für jede Frage abgelehnt.** Nur du beantwortest Rückfrage-Karten,
Asks, Freigabekarten, Safety checks und Plan-Karten, auf diesem Relay und auf
einem gekoppelten. Der Aufruf antwortet *Only the person can answer questions; ask them
in the relay UI* (`403 AUTH_PERSON_REQUIRED`); ein gekoppeltes Relay lehnt ihn
ebenfalls ab. Der Agent soll dir sagen, welche Frage wartet, damit du sie in
ihrer Session oder in der [Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox)
beantwortest. Was folgt, beschreibt die Aktion, wie sie vor 0.9.27 war und wie
ein Relay einer älteren Version sie noch behandelt.

Eines von `choices` und `answer` ist Pflicht. Ein Agent kann seine eigene
Frage nicht beantworten, und er kann keine Freigabekarte eines Relays beantworten: Die gehören dir.
<kbd>Neu in 0.9.16</kbd> Auch einen [Ask](#asks) kann er nicht beantworten: `answer_question` lehnt
ihn mit `REMOTE_RELAY_FORBIDDEN` ab, bevor es irgendwen aufruft.
<kbd>Neu in 0.9.22</kbd> Auch keinen [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check):
Er fehlt in `pendingQuestions`, und `answer_question` lehnt ihn ab, weil nur der
Benutzer ihn beantworten darf.

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

Stoppt den Turn, der in einer Session läuft, so wie [**Stop**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stop) (Stoppen) es in der Oberfläche tut. Das
Ergebnis sagt, ob ein Stopp angefordert wurde oder nichts lief.

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

[Archiviert](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#archive) eine Session.

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>Neu in 0.9.44</kbd> Die unbeantworteten Karten der Session bleiben erhalten, und die
Antwort sagt, wie viele („2 unanswered cards kept“). Eine behaltene Karte
verlässt die Inbox, kann weiter beantwortet werden, und die archivierte
Session wird nicht geweckt. Die Beanspruchungen der Session auf Slices von
Projekten enden, auf einem gekoppelten Relay, sobald jenes Relay antwortet;
siehe [Eine Beanspruchung freigeben](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#release-claim).

<a id="watching"></a>

### Sessions beobachten

<kbd>Neu in 0.9.10</kbd> Statt immer wieder nachzufragen, kann ein Agent [Sessions
abonnieren](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29) und sich wecken lassen, wenn dort etwas passiert. Das funktioniert auf diesem Relay
(mit eingeschalteten Agent-Sessions) und auf einem gekoppelten Relay.

Ein Abonnement benachrichtigt nur. Es genehmigt nichts und beantwortet nichts; was ein
Ereignis verlangt, wird wie bisher entschieden, von dir oder vom Agent im Rahmen dessen, was er
ohnehin darf.

<a id="subscribe"></a>

#### `subscribe`

| Parameter | Typ | Standard | |
|---|---|---|---|
| `sessions` | bis zu 50 Session-IDs oder `["all"]` | Pflicht | `all` ist jede Session des Relays, spätere eingeschlossen |
| `events` | Liste von [Ereignisnamen](#events) | alle außer `task_started` und `task_finished`, mit `subagent_finished` | <kbd>Neu in 0.9.13</kbd> siehe [Die Standard-Ereignisse](#default-events) |
| `once` | true \| false | false | das Abonnement beenden, nachdem es ausgelöst hat. Mit `match`: nach dem ersten Treffer. |
| `match` | regulärer Ausdruck, bis zu 200 Zeichen, ohne Beachtung der Groß- und Kleinschreibung | | eine Antwort bei `turn_end` oder die Beschreibung und Zusammenfassung eines Tasks muss passen, ebenso Aktion, Beschriftung oder Kartentitel eines Ereignisses `board_settled`; andere Ereignisse gehen durch |
| `stalled_minutes` | 1–1440 | 15 | stille Minuten, während Arbeit läuft, bis `stalled` kommt |
| `heartbeat_minutes` | 1–1440 | keiner | fügt in diesem Abstand einen Heartbeat hinzu, solange ein beobachteter Turn oder Task läuft, damit der beobachtende Agent erkennt, dass sein Beobachten funktioniert |
| `digest_minutes` | 1–1440 | keiner | <kbd>Neu in 0.9.16</kbd> sammelt die Ereignisse des Abonnements zu einer Nachricht alle N Minuten. Siehe [Seltener geweckt werden](#subscribe-options) |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | keine | <kbd>Neu in 0.9.16</kbd> hält die Ereignisse des Abonnements innerhalb dieses täglichen Zeitfensters zurück und stellt sie zu, wenn es endet |
| `exclude` | bis zu 50 Session-IDs | keine | <kbd>Neu in 0.9.16</kbd> nur mit `sessions: ["all"]`: Sessions, die das Abonnement auslässt. Ein durch Kommas getrennter Text funktioniert auch |
| `relay` | Relay-Name | `this` | |

Eine Konversation kann 20 Abonnements gleichzeitig haben. Die eigene
Konversation des Agents wird nie beobachtet.

```json
{ "action": "subscribe", "sessions": ["3f9c…", "a12b…"], "events": ["question_asked", "error", "all_idle"] }
```

```json
{
  "ok": true,
  "summary": "subscribe → desk: 2 sessions (sub_ab12cd34ef)",
  "subscription": {
    "id": "sub_ab12cd34ef",
    "sessions": [ { "id": "3f9c…", "title": "Review: server/" }, { "id": "a12b…", "title": "Review: web/" } ],
    "events": ["question_asked", "error", "all_idle"],
    "once": false,
    "stalledMinutes": 15
  }
}
```

<a id="subscribe-options"></a>

#### Seltener geweckt werden <kbd>Neu in 0.9.16</kbd>

Jedes Wecken ist ein voller Turn des beobachtenden Agents. Drei Optionen von `subscribe` sorgen
für weniger davon. `question_asked`, `question_answered` und `error` hält keine
von ihnen je zurück; jedes andere Ereignis, auch `task_failed`, `stalled` und
`all_idle`, schon.

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`.** Die Ereignisse des Abonnements werden gesammelt und kommen als eine
  Nachricht alle N Minuten: frühestens N Minuten, nachdem das Abonnement angelegt wurde,
  jede weitere N Minuten nach der letzten. Die Nachricht sagt
  `Digest of 4 events (subscription sub_… every 30 min; questions and errors come at once):`.
  Eine Zusammenfassung mit einem einzigen Ereignis liest sich wie dieses Ereignis.
- **`quiet_hours`.** Ein tägliches Zeitfenster in Ortszeit einer IANA-Zeitzone. `from`
  und `to` sind Uhrzeiten (`HH:MM`, `00:00` bis `23:59`) und müssen sich unterscheiden; das
  Fenster darf über Mitternacht reichen. Was darin passiert, wartet und kommt als eine
  Nachricht, wenn das Fenster endet, mit der Zeile
  `Held during quiet hours (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has ended; questions and errors came at once.`
  Innerhalb des Fensters gibt es keinen Heartbeat.
  Ein Ereignis, das eine Zusammenfassung innerhalb des Fensters zustellen würde, rückt an sein Ende.
- **`exclude`.** Ein Abonnement auf `all` Sessions ignoriert diese Sessions, auch
  für `all_idle`, `stalled` und den Heartbeat. Mit einer Liste von Sessions wird es
  abgelehnt: `exclude goes with sessions ["all"] only; a list of sessions names what it watches`.

**Zeitumstellungen.** Das Fenster folgt der Uhr der Zeitzone. In der Nacht, in der die
Uhren zurückgestellt werden und `to` zweimal vorkommt, endet das Fenster beim ersten Mal und wird in der
wiederholten Stunde nicht erneut betreten. In der Nacht, in der sie vorgestellt werden und
`to` überspringen, endet es im Moment des Sprungs. Eine bekannte Grenze: Ein `from` innerhalb der
wiederholten Stunde startet das Fenster beim ersten Durchlauf, und beim zweiten Durchlauf zählen die
Minuten vor `from` als außerhalb.

Ein falscher Wert wird mit der Angabe abgelehnt, was falsch ist, zum Beispiel
`quiet_hours from and to must be times of day as "HH:MM" (00:00 to 23:59)`, `quiet_hours from and to must differ`
oder `quiet_hours tz "Berlin" is not an IANA time zone (for example "Europe/Berlin", "America/New_York", "UTC")`.
Ein `quiet_hours`, bei dem jedes Feld
leer ist, zählt als keines.

- **Mit `once`.** Das Ereignis, das ein einmaliges Abonnement beendet, hält sich trotzdem an
  dessen Zusammenfassung und Ruhezeiten: Das Abonnement endet sofort, das Ereignis kommt,
  wenn sie es zulassen.
- **Mehrere Abonnements.** Ein Ereignis, das mehrere Abonnements des beobachtenden Agents
  aufgenommen haben, geht, sobald das erste von ihnen es freigibt; ein Abonnement
  ohne Optionen gibt es sofort frei.
- **Das Stundenlimit** von 20 Weckvorgängen gilt zusätzlich zu den Optionen ([Wie Ereignisse
  ankommen](#delivery)).
- Zurückgehaltene Ereignisse und ihre Fälligkeit überstehen einen Neustart des Relays.
- Die [Freigabekarte](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#approval) nennt die Optionen (`digest every 30 min`, `quiet 23:00–06:00 Europe/Berlin`,
  `except 1 it leaves out`).

**Kein Echo der eigenen Prompts des beobachtenden Agents.** Wenn der beobachtende Agent eine Session
selbst mit [`send`](#send) oder [`create_session`](#create-session) promptet und die fertige Antwort aus diesem
Aufruf oder einem späteren [`wait`](#wait) zurückbekommt, weckt ihn das `turn_end` dieses Turns kein zweites Mal;
solange er noch wartet, wird das `turn_end` zurückgehalten. Die Fehler und Fragen des Turns
kommen weiterhin. <kbd>Neu in 0.9.28</kbd> Ein Prompt, auf den er nicht gewartet hat (`wait_seconds: 0`
oder ein abgelaufenes Warten), bringt seine Antwort als [verspätete
Antwort](#late-replies) statt als `turn_end`. Vor 0.9.28 weckte ihn ein solcher
Prompt mit `turn_end`.

<a id="events"></a>

#### Ereignisse

| Ereignis | Löst aus, wenn | Enthält |
|---|---|---|
| `question_asked` | eine [Rückfrage](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) oder Freigabe auf eine Antwort wartet; <kbd>Neu in 0.9.16</kbd> auch ein [Ask](#asks), markiert als einer, der diese Session nicht blockiert | die Frage, ihre Optionen und ihre `question_id` |
| `question_answered` | <kbd>Neu in 0.9.16</kbd> du hast einen [Ask](#asks) beantwortet oder verworfen. Wird nicht in `events` genannt: Ein Abonnement, das `question_asked` aufnimmt, nimmt es auch auf, und die Konversation, die gefragt hat, bekommt es immer, ohne Abonnement | `question_id`, die Frage, deine Antwort, die Option oder dass du sie verworfen hast, und das Relay, auf dem du geantwortet hast (`via`) |
| `error` | ein Turn ist fehlgeschlagen, ein [Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) wurde erreicht, oder der Agent-Prozess der Session ist abgestürzt | die Art und die Meldung |
| `turn_end` | eine Session hat geantwortet | den Anfang der Antwort |
| `task_started` | ein [Hintergrund-Agent oder Shell-Task](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) ist gestartet. Nur wenn in `events` genannt. | die Beschreibung des Tasks |
| `task_finished` | ein Hintergrund-Agent oder Shell-Task ist fertig. Nur wenn in `events` genannt. | Beschreibung, Ergebnis, Zusammenfassung |
| `subagent_finished` | <kbd>Neu in 0.9.13</kbd> ein Subagent im Hintergrund ist fertig. Seine Zeile in der Nachricht sagt `task_finished` | Beschreibung, Ergebnis, Zusammenfassung |
| `task_failed` | ein Hintergrund-Agent oder Shell-Task ist fehlgeschlagen | Beschreibung, Ergebnis, Zusammenfassung |
| `stalled` | eine Session war `stalled_minutes` lang still, während noch Arbeit läuft | die stillen Minuten |
| `all_idle` | in den beobachteten Sessions läuft kein Turn und kein Task mehr | |
| `board_settled` | <kbd>Neu in 0.9.20</kbd> du hast eine [Plan-Karte](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) der Session mit einem beliebigen Button erledigt, **Stop here** (Hier aufhören) eingeschlossen | `boardId`, `boardType`, `action`, `actionLabel`, `title` und `queuedMessageId` (`null` bei **Stop here**) |
| `browser_tab_shared` | <kbd>Neu in 0.9.39</kbd> du hast in einem mit diesem Relay verknüpften Browser einen Tab freigegeben. Nur wenn in `events` genannt; braucht keine `sessions`. <kbd>Neu in 0.9.41</kbd> Nur solange **Agents may use linked browsers** (Agents dürfen verknüpfte Browser nutzen) auf diesem Relay an ist: siehe [Tab-Ereignisse](#browser) | die Verknüpfung, die Tab-ID, seine Adresse, sein Titel, seine Site und sein Modus |
| `browser_tab_unshared` | <kbd>Neu in 0.9.39</kbd> ein Tab ist nicht mehr freigegeben. Nur wenn in `events` genannt; braucht keine `sessions` | wie oben, und `reason`: `closed`, `paused`, `expired` oder `disconnected` |
| `pipeline_changed` | <kbd>Neu in 0.9.45</kbd> ein Lauf der genannten Pipeline wurde eingereiht, gestartet, angehalten, fortgesetzt oder beendet. Nur wenn in `events` genannt, mit `pipeline` (nur dieses Relay); braucht keine `sessions` | ID und Nummer des Laufs, sein Zustand, wer gehandelt hat, und `parentRun` für einen Lauf, den ein anderer Lauf aufgerufen hat |
| `pipeline_step_changed` | <kbd>Neu in 0.9.45</kbd> ein Schritt eines Laufs dieser Pipeline startete, wartet, hält an oder wurde ersetzt. Wie oben | der Lauf, der Schritt, sein Segment, von und nach, wer gehandelt hat |
| `session_idle_stopped` | <kbd>Neu in 0.9.48</kbd> das Relay hat [den Worker einer Session im Leerlauf gestoppt](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#idle-stop), nie bei einem Stopp von Hand, einem Archivieren oder einem Absturz. Nur wenn in `events` genannt | `sessionId`, `title`, `provider`, `model`, `cwd`, `projectId`, `sliceId`, `idleMinutes`, `stoppedAt` |
| `bot_message_received` | <kbd>Neu in 0.9.48</kbd> ein verknüpfter Bot-Chat (Telegram) hat diesem Relay einen Text geschickt oder den Button einer Karte gedrückt. Nur wenn in `events` genannt; braucht keine `sessions`; nur dieses Relay | der Bot, die Session, an die es ging, wie es kam, und der Text, gekürzt, mit einer Vorschau |
| `storage_hold` | <kbd>Neu in 0.9.46</kbd> das Relay ging in die [Speicherpause](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold) oder läuft weiter. Nur wenn in `events` genannt; braucht keine `sessions`; auch auf einem gekoppelten Relay (es kommt von einem gekoppelten Relay sofort an und vom pausierten Relay selbst, wenn es weiterläuft) | `state` (`entered` oder `resumed`), `cause`, `freeBytes`, `since` |

<a id="default-events"></a>

#### Die Standard-Ereignisse <kbd>Neu in 0.9.13</kbd>

Ein Abonnement, das keine `events` nennt, bekommt `question_asked`, `error`,
`turn_end`, `subagent_finished`, `task_failed`, `stalled`, `all_idle` und
`board_settled`. Ein
Subagent im Hintergrund, der fertig ist, weckt den beobachtenden Agent, ebenso jeder Task,
der fehlgeschlagen ist oder mit einem anderen Code als null geendet hat, aber ein Shell-Befehl oder Monitor, der gut ausgegangen ist,
nicht. Eine geschäftige Session beendet etwa jede Minute einen, und jeder würde den
beobachtenden Agent einen Turn auf seinem ganzen Kontext kosten. Um jedes Task-Ende zu bekommen, nenne die Ereignisse
mit `task_finished` anstelle von `subagent_finished` und `task_started` für
die Starts.

Abonnements, die vor 0.9.13 ohne `events` angelegt wurden, wechseln von
selbst auf diesen Standard; die, die ihre Ereignisse genannt haben, behalten sie.
`board_settled` kam in 0.9.20 zum Standard hinzu. Abonnements, die mit der
Standardliste von 0.9.19 gespeichert sind, bekommen es auch, ebenso wenn sie
genau diese Liste genannt haben. Eine Zeile `board_settled` lautet:

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

Bei **Stop here** endet sie mit `(action exit_only, board_id brd_…, nothing queued)`.
`match` gilt für ihre Aktion, Beschriftung und den Kartentitel. Ein gekoppeltes Relay mit
einem älteren OAR wendet seinen eigenen Standard an und lehnt `subagent_finished` beim Namen ab.

<a id="delivery"></a>

#### Wie Ereignisse ankommen

OAR schreibt eine kurze Nachricht in die beobachtende Konversation. Sie erscheint als
[kompakte Ereigniszeile](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#rows), nie als eine deiner Nachrichten, und beginnt mit einer Zeile, die
sagt, was sie ist:

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- Ist der beobachtende Agent untätig, startet die Nachricht einen neuen Turn. Ist er mitten
  in einem Turn, siehe die Tabelle unten.
- Ereignisse innerhalb von 30 Sekunden kommen als eine Nachricht.
- Nach 20 Weckvorgängen in einer Stunde kommt der Rest als Zusammenfassung alle 10 Minuten.
  `question_asked` und `error` kommen weiterhin sofort (<kbd>Neu in 0.9.16</kbd> und
  `question_answered`). Treffen diese
  Zusammenfassung und das `digest_minutes` eines Abonnements zusammen, nennt eine `Digest of`-Zeile
  beide.
- <kbd>Neu in 0.9.16</kbd> Das [`digest_minutes` und die `quiet_hours`](#subscribe-options) eines Abonnements
  halten seine anderen Ereignisse länger zurück.

| Provider der beobachtenden Session | Ein Ereignis während eines laufenden Turns |
|---|---|
| Claude, DeepSeek, GitHub Copilot und OpenAI | wird in den laufenden Turn gesteuert |
| Cursor, Grok, Claude Cloud | wird zum nächsten Turn |

<a id="watching-paired"></a>

#### Auf einem gekoppelten Relay

Das Relay muss in der Konversation [entsperrt](#locked) sein und mindestens Lesen erlauben, und
das andere Relay muss Agents anderer Relays annehmen. Eine Kopplung in eine Richtung
genügt. Dieses Relay holt die Ereignisse alle paar Sekunden ab, und ihre Zeilen
beginnen mit dem Namen des anderen Relays:

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

Bricht die Verbindung ab, behält das andere Relay, was passiert, bis zu 500 Ereignisse pro
Abonnement für 7 Tage, und stellt es als eine Zeile mit der Markierung **replayed** (erneut zugestellt) zu, sobald es
wieder antwortet, zwischen einer Zeile `link_lost` und einer Zeile `link_restored`. Ein Relay, das
ein älteres OAR ausführt, antwortet, dass es ein Update braucht.

<kbd>Neu in 0.9.16</kbd> Die Zusammenfassung und die Ruhezeiten eines Abonnements auf ein gekoppeltes Relay
werden hier angewandt, wo der beobachtende Agent ist; `exclude` wird auch an das andere
Relay weitergegeben, für `all_idle`, `stalled` und den Heartbeat. Erneut zugestellte Ereignisse halten sich an
die Zusammenfassung und die Ruhezeiten wie jedes andere; die Zeile `link_restored` sagt dann,
wie viele von ihnen zurückgehalten werden und später kommen. Ein gekoppeltes Relay mit einem älteren OAR
kennt `exclude` nicht: Dieses Relay verwirft die Ereignisse dieser Sessions trotzdem, aber
jenes Relay zählt sie für `all_idle`, für Stillstände und in der Liste des Heartbeats mit.

<a id="unsubscribe"></a>

#### `unsubscribe`

Beendet ein Abonnement, oder mit `"all"` jedes Abonnement, das die Konversation
auf dem genannten Relay hat.

| Parameter | Typ | |
|---|---|---|
| `subscription_id` | ID oder `"all"`, Pflicht | die `id`, die `subscribe` zurückgegeben hat |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

Zeigt die Abonnements der Konversation: die aktiven und die, die in der
letzten Stunde geendet haben, mit dem Grund. Mit `watcher` zeigt es die Abonnements einer anderen
Konversation; so sieht ein Agent nach, bevor er sie
übernimmt.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `watcher` | Konversations-ID | diese Konversation | |

```json
{ "action": "list_subscriptions" }
```

Jedes Abonnement zeigt seine Sessions, Ereignisse, `once`, `match`,
`stalledMinutes` und `heartbeatMinutes`, <kbd>Neu in 0.9.16</kbd> sowie `digestMinutes`,
`quietHours` und `exclude`, wenn es sie hat. Ein aktives Abonnement sagt auch,
wie viele seiner Ereignisse seine Zusammenfassung oder seine Ruhezeiten gerade zurückhalten (`heldCount`),
und wann das erste davon fällig ist (`nextDeliveryAt`, `null`, wenn keines
zurückgehalten wird). Ein beendetes sagt das nur, solange sein letztes Ereignis noch zurückgehalten wird, wie nach
einem `once`, das innerhalb der Ruhezeiten ausgelöst hat.

```json
{
  "id": "sub_ab12cd34ef",
  "scope": "all",
  "sessions": "all",
  "digestMinutes": 30,
  "quietHours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" },
  "exclude": ["77aa…"],
  "heldCount": 3,
  "nextDeliveryAt": "2026-10-24T04:00:00.000Z"
}
```

<a id="transfer-subscriptions"></a>

#### `transfer_subscriptions`

Verschiebt jedes Abonnement einer anderen Konversation in diese, zum Beispiel wenn
eine neue Session einen alten beobachtenden Agent ersetzt. Fragt dich immer auf einer Freigabekarte.

| Parameter | Typ | |
|---|---|---|
| `from` | Konversations-ID, Pflicht | die Konversation, deren Abonnements hierher wandern |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### Wie lange ein Abonnement lebt

Abonnements überstehen einen [Neustart des Relays](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart). Eines endet, wenn:

- der Agent `unsubscribe` aufruft oder du in der [Liste](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#chip) des beobachtenden Agents
  **Unsubscribe** drückst;
- der beobachtende Agent oder die beobachtete Session archiviert wird;
- es ausgelöst hat und mit `once` angelegt wurde;
- bei einem gekoppelten Relay die Kopplung entfernt wird.

<a id="schedules"></a>

### Zeitpläne <kbd>Neu in 0.9.16</kbd>

Ein Agent kann dieses Relay einen Prompt später einreihen lassen, in seine eigene Konversation
oder eine andere Session hier. Anders als ein Timer der eigenen CLI des Agents
übersteht ein Zeitplan Neustarts und Updates des Relays. [Geplante Prompts](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29) erklärt es aus deiner Sicht.

Zeitpläne brauchen **Agents may start and use sessions on this relay**, auch für
die eigene Konversation des Agents. Sie werden von dem Relay verwaltet, auf dem der Agent läuft: Ein
Aufruf, der ein gekoppeltes Relay nennt, wird mit `REMOTE_RELAY_UNSUPPORTED` abgelehnt.

<a id="schedule"></a>

#### `schedule`

| Parameter | Typ | Standard | |
|---|---|---|---|
| `text` | Text, bis zu 20.000 Zeichen | Pflicht | der Prompt, der eingereiht wird |
| `at` | ISO-Zeit mit Zone, etwa `2026-11-02T06:30:00Z` | | wann er eingereiht wird; mit `every_minutes` das erste Mal. Nicht in der Vergangenheit, höchstens 366 Tage im Voraus. Eine Zeit ohne Zone wird abgelehnt |
| `every_minutes` | 5–10080 | | alle N Minuten wiederholen; ohne `at` ist das erste Mal N Minuten ab jetzt |
| `once` | true \| false | true nur mit `at`, false mit `every_minutes` | nach dem ersten Auslösen enden. `false` braucht `every_minutes` |
| `title` | Text, bis zu 100 Zeichen | | ein kurzer Name, in der Nachricht und in der Liste angezeigt |
| `session` | Session-ID | die eigene Konversation des Agents | eine andere Session auf diesem Relay, die gepromptet wird |

Mindestens `at` oder `every_minutes` ist nötig.

```json
{ "action": "schedule", "title": "Nightly review", "at": "2026-11-02T02:00:00Z", "every_minutes": 1440, "text": "Review yesterday's merged changes under server/ and list anything risky." }
```

```json
{
  "ok": true,
  "summary": "schedule → desk: every 1440 min, next 2026-11-02T02:00:00.000Z (sch_3f9c2a1e7b04)",
  "schedule_id": "sch_3f9c2a1e7b04",
  "schedule": { "id": "sch_3f9c2a1e7b04", "title": "Nightly review", "everyMinutes": 1440, "once": false, "nextFireAt": "2026-11-02T02:00:00.000Z" }
}
```

Wenn er fällig ist, reiht das Relay den Text als Nachricht ein, die mit
`[relay schedule <id> "<title>" · … automated message from OAR, not from the user; it approves nothing]`
beginnt. Der Turn läuft im eigenen [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) der Ziel-Session.
Eine Nachricht, die ankommt, während ein Turn läuft, wird
eingereiht oder bei Providern, die nachsteuern, hineingesteuert, aber nie mit dem Nachsteuer-Hinweis,
der als Benutzer spricht.

- **Verpasste Zeiten.** Eine Zeit, die verstrichen ist, während das Relay aus war, löst einmal aus,
  wenn es wieder da ist, nicht einmal pro verpasstem Intervall; ein wiederholter Zeitplan hält sich dann
  an sein Raster (das erste Mal plus ganze Intervalle).
- **Kein Aufstauen.** Eine Wiederholung wird übersprungen, solange die Nachricht des vorigen Auslösens
  noch in der Queue wartet (`skippedCount` in der Liste).
- **Hops.** Die Nachricht trägt die Herkunft des Turns, der den
  Zeitplan gesetzt hat, seine Hops eingeschlossen, sodass ein Zeitplan keinen Prompt mit weniger
  Hops weitergibt, als ein direkter Prompt aus diesem Turn hätte ([Über Relays hinweg](#across-relays)).

**Eine andere Session.** Mit `session` promptet der Zeitplan diese Session. Er wird
wie ein `send` behandelt: In den Modi *ask* und *plan* genehmigst du ihn auf einer Karte,
und er zählt zu den Prompts an andere Agents, bevor der
[Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard) dich fragt,
einmal beim Setzen und einmal bei jedem Auslösen. Ist diese Zählung aufgebraucht,
wird ein Auslösen zurückgehalten: `list_schedules` zeigt `heldForApproval` und `heldSince`.
Es geht los, sobald du in der Konversation schreibst, die ihn gesetzt hat, oder **Allow**
auf der Karte wählst, die ihr Agent für seinen nächsten Prompt an einen anderen Agent zeigt; das Relay
sieht jede Minute erneut nach. <kbd>Neu in 0.9.28</kbd> Das erste Zurückhalten bringt außerdem eine Karte
in die Konversation, die ihn gesetzt hat, mit **Allow once** (Einmal erlauben), **Allow for this
session** und **Leave held** (Zurückgehalten lassen); siehe [Ein zurückgehaltener
Zeitplan](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard-schedule). Ein
Zeitplan für die eigene Konversation des Agents wird weder gezählt noch zurückgehalten.

<a id="list-schedules"></a>

#### `list_schedules`

Listet die Zeitpläne auf, die in die Konversation auslösen oder die sie gesetzt hat: die aktiven
und die, die in der letzten Stunde geendet haben, mit `endReason` (`unscheduled`,
`fired`, `archived` oder `deleted`).

| Parameter | Typ | Standard | |
|---|---|---|---|
| `session` | Session-ID | diese Konversation | eine andere Konversation, deren Zeitpläne aufgelistet werden |

Jeder Zeitplan hat `id`, `session` (ID und Titel), `setBy`, wenn eine andere
Konversation ihn gesetzt hat, `title`, den Anfang seines `text`, `at`, `everyMinutes`,
`once`, `nextFireAt`, `lastFiredAt`, `firedCount`, `skippedCount`, wenn er
welche übersprungen hat, und `heldForApproval` mit `heldSince`, solange er zurückgehalten wird.

<a id="unschedule"></a>

#### `unschedule`

Beendet einen Zeitplan der Konversation: einen, der in sie auslöst oder den sie gesetzt hat.

| Parameter | Typ | |
|---|---|---|
| `schedule_id` | ID, Pflicht | die ID, die `schedule` oder `list_schedules` zurückgegeben hat |

<a id="schedule-lifetime"></a>

#### Wann ein Zeitplan endet

Ein Zeitplan endet nach dem Auslösen, wenn `once` gilt, bei `unschedule` oder **Cancel** (Abbrechen) in der
Liste **⏰** im Header, und wenn die Session, in die er auslöst, oder die Konversation,
die ihn gesetzt hat, archiviert oder gelöscht wird. Eine [Kompaktierung](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) verschiebt stattdessen beide Arten in die neue
Konversation. Eine Konversation hat höchstens 20 aktive Zeitpläne, die
in sie auslösen, und darf höchstens 20 für andere Sessions setzen; darüber hinaus
`REMOTE_RELAY_SCHEDULE_LIMIT`.

<a id="asks"></a>

### Fragen, die nicht blockieren <kbd>Neu in 0.9.16</kbd>

Ein Agent kann dir eine Frage stellen und weiterarbeiten: Die Frage erscheint als
Karte in seiner Session und in deiner Inbox, und der Agent erfährt die Antwort später.
[Fragen und die Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) erklärt es aus deiner Sicht.

<a id="ask"></a>

#### `ask`

| Parameter | Typ | Standard | |
|---|---|---|---|
| `question` | Text, bis zu 500 Zeichen | Pflicht | die Frage; Hintergrund gehört in `detail` |
| `options` | bis zu 8 Optionen, jede bis zu 120 Zeichen | | Antworten, als Buttons angezeigt; du kannst immer eine eigene tippen |
| `recommendation` | Text, bis zu 300 Zeichen | | die Antwort, die der Agent empfiehlt: eine der Optionen oder freier Text |
| `detail` | Text, bis zu 2000 Zeichen | | Hintergrund, zugeklappt angezeigt, als reiner Text |
| `urgency` | `normal` \| `now` | `normal` | `now` schickt dir zusätzlich eine Push-Benachrichtigung |
| `session` | Session-ID | die eigene Konversation des Agents | eine Session, in deren Auftrag gefragt wird, auf dem genannten Relay |
| `stub` | true \| false | false | <kbd>Neu in 0.9.40</kbd> legt den eigenen Ask des Agents zusätzlich als [Plan-Stub](#ask-stub) von `project` ab |
| `project` | Key oder ID eines Projekts | | <kbd>Neu in 0.9.40</kbd> mit `stub`: ein Projekt auf diesem Relay |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` kehrt sofort mit `question_id` und `status: "pending"` zurück. Der Agent
soll mit dem weitermachen, was nicht von der Antwort abhängt, und nicht dasselbe
noch einmal fragen, solange die Frage offen ist.

**Die Antwort.** Wenn du die Frage beantwortest oder verwirfst, bekommt der Agent das
Relay-Ereignis `question_answered`, mit `question_id`, deiner `answer`, der
`choice`, die du gewählt hast, `dismissed`, wenn du sie verworfen hast, und `via`, dem Relay,
auf dem du geantwortet hast: dem, auf dem der Ask verwaltet wird, oder einem gekoppelten Relay, dessen Inbox du
benutzt hast. Dafür ist kein Abonnement nötig. Das Ereignis ist dringend: Keine Zusammenfassung und keine Ruhezeiten
halten es zurück. Es ist automatisch und genehmigt sonst nichts, und es
zählt nicht als Nachricht von dir für den [Schleifenschutz](#approvals): Einen Ask zu beantworten
setzt die Zählung der Prompts, die Agents einander senden dürfen, nicht zurück.

**Wer antwortet.** Nur du, in der Session oder in der Inbox dieses Relays.
<kbd>Neu in 0.9.27</kbd> Ein Ask auf einem gekoppelten Relay wird auf jenem Relay
beantwortet; die Inbox hier zeigt ihn mit **Open there** (Dort öffnen).
<kbd>Neu in 0.9.44</kbd> Lässt jenes Relay dieses ihn beantworten, wird er auch in der
Inbox hier beantwortet; siehe
[Karten eines gekoppelten Relays](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#paired-answers).
`answer_question` lehnt einen Ask ab.

**Freigaben.**

- Ein Ask zur eigenen Konversation des Agents, `list_questions` und `withdraw`
  brauchen keine Einstellung und keine Erwähnung.
- Mit `session` fragt der Agent im Auftrag einer anderen Session: auf diesem Relay
  mit **Agents may start and use sessions on this relay**, auf einem gekoppelten Relay
  mit **Agents may** mindestens auf **Read and prompt** und entsperrtem Relay. Ein solcher
  Ask ist eine schreibende Aktion: In den Modi *ask* und *plan* genehmigst du ihn auf einer Karte,
  und er hält sich an die Hop-Grenze ([Über Relays hinweg](#across-relays)). Der Schleifenschutz
  zählt ihn nicht. Die Karte erscheint in dieser Session, und sowohl sie als auch die
  fragende Konversation bekommen die Antwort.
- Ein Ask zu einer Session auf einem gekoppelten Relay wird auf jenem Relay verwaltet; dieses Relay
  sieht alle 5 Sekunden nach seiner Antwort, solange er offen ist (alle 30 Sekunden,
  solange jenes Relay nicht antwortet). Ein Relay, das ein älteres OAR ausführt, antwortet mit
  `REMOTE_RELAY_UNSUPPORTED`.

Höchstens 20 Asks dürfen pro fragender Konversation offen sein, und 20 pro Session,
die sie betreffen; darüber hinaus `REMOTE_RELAY_QUESTION_LIMIT`. Asks verfallen nicht.

<a id="ask-stub"></a>

#### Als Plan-Stub <kbd>Neu in 0.9.40</kbd>

Mit `stub: true` und `project`, einem Projekt auf diesem Relay, und dem Recht,
Meilensteine und Slices zu planen, wird der eigene Ask des Agents zusätzlich
als geplante Slice im ersten geparkten Meilenstein des Projekts abgelegt: mit
dem Key `ps-NNNN`, der nächsten Stub-Nummer des Relays, der Frage als Titel
und dem Detail als Notizen. Die Antwort nennt sie unter `stub` (`key`,
`number`, `sliceId`). Deine Antwort, oder dass du die Karte verworfen hast,
wird in die Slice geschrieben, und `read_project` zeigt sie im `stub` der
Slice. <kbd>Neu in 0.9.41</kbd> Solange das Projekt des Stubs archiviert ist oder umzieht,
wird die Antwort des Benutzers abgelehnt, und die Karte bleibt offen:
`POST /api/relay-question/:id/answer` (und `POST /api/relay-asks/remote/answer`,
die Inbox eines gekoppelten Relays) antworten 409 mit dem Code des Projekts,
`PROJECT_ARCHIVED` (hol das Projekt aus dem Archiv, um zu antworten, oder
verwirf die Karte) oder `PROJECT_MOVING` (versuch es gleich noch einmal). Ein
Verwerfen geht immer durch; bei einem solchen Projekt behält die Slice dann
keine Notiz davon. Ein Projekt ohne geparkten Meilenstein lehnt es ab, und
nichts wird gefragt. Siehe [Plan-Stubs](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#stubs).

<a id="list-questions"></a>

#### `list_questions`

Listet die Asks der Konversation auf: die offenen und die, die am letzten Tag beantwortet,
verworfen oder zurückgezogen wurden, mit ihrem Status und ihrer Antwort. Mit `session` die
Asks zu einer anderen Session. Auf einem gekoppelten Relay listet es die Asks auf, die diese
Konversation dort gestellt hat; `read_session` dort listet jede offene Frage
einer Session auf.

| Parameter | Typ | Standard | |
|---|---|---|---|
| `session` | Session-ID | diese Konversation | eine andere Session, deren Asks aufgelistet werden |

<a id="withdraw"></a>

#### `withdraw`

Zieht einen Ask zurück, der noch offen ist. Nur die Konversation, die gefragt hat, darf
ihn zurückziehen.

| Parameter | Typ | |
|---|---|---|
| `question_id` | ID, Pflicht | die ID, die `ask` zurückgegeben hat |

Ein Ask endet auch, wenn seine Session gelöscht wird (niemand wird
benachrichtigt), und wenn die Kopplung mit dem Relay, auf dem er verwaltet
wird, entfernt wird. <kbd>Neu in 0.9.44</kbd> Das Archivieren seiner Session behält ihn;
vor 0.9.44 beendete ihn auch ein Archivieren. Eine [Kompaktierung](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) verschiebt
seine Asks in die neue Konversation.

<a id="projects"></a>

### Projekte <kbd>Neu in 0.9.35</kbd>

Die [Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29) dieses Relays und gekoppelter
Relays werden mit fünf Aktionen gelesen und geändert, und <kbd>Neu in 0.9.36</kbd> mit
einer sechsten kann ein Agent eine ständige Regel vorschlagen. Das Relay, das ein
Projekt hält, liest es, entscheidet und schreibt. Sie brauchen keine
Einstellung und zeigen keine Freigabekarte, auch nicht im Modus ask oder
plan; was deine Zustimmung braucht, fragt stattdessen nach einem
[Agent-Recht](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#rights), und ohne es wird nichts
geschrieben (`AGENT_RIGHT_REQUIRED`).

| Aktion | Was sie tut |
|---|---|
| `list_projects` | listet die Projekte; mit `relay` `"all"` die dieses Relays, die jedes gekoppelten Relays, das der Session offensteht, und das eigene Projekt der Session |
| `read_project` | zeigt Meilensteine und Slices eines Projekts, Links, den jüngsten Verlauf und die Prüfungen, die auf dich warten; <kbd>Neu in 0.9.36</kbd> auch seine ständigen Regeln, seine Warnungen und den Verbrauch seiner Turns insgesamt, je Meilenstein, je Slice und für diese und die letzte Woche; <kbd>Neu in 0.9.40</kbd> mit `view: "compact"` nur den Umriss |
| `next_slice` | nennt die erste fertige Slice, deren Abhängigkeiten geprüft sind |
| `update_slice` | bewegt eine Slice durch geplant, fertig, in Arbeit, umgesetzt, geprüft oder verworfen, ändert ihre Notizen oder fügt einen Link hinzu; <kbd>Neu in 0.9.40</kbd> hängt einen Absatz an ihre Notizen an, markiert sie als merged |
| `update_project` | legt ein Projekt an, ändert Name oder Ziel, fügt Meilensteine und Slices hinzu und ordnet sie, schließt einen Meilenstein ab; <kbd>Neu in 0.9.36</kbd> parkt Meilensteine und nimmt sie wieder auf; <kbd>Neu in 0.9.37</kbd> verschiebt Slices in einen anderen Meilenstein; <kbd>Neu in 0.9.38</kbd> schlägt das Repository des Projekts vor; <kbd>Neu in 0.9.40</kbd> benennt Meilensteine um |
| `propose_rule` | <kbd>Neu in 0.9.36</kbd> legt dir eine ständige Regel als Karte **Rule · waits on you** (Regel · wartet auf dich) in die Inbox; nichts ändert sich, bis du antwortest |

<kbd>Neu in 0.9.46</kbd> `read_project` mit `slice` (ihrem Key oder ihrer ID) antwortet
mit `view: "slice"`: dem Kopf des Projekts, dem Meilenstein der Slice und
genau dieser einen Slice vollständig (ihre Version, ihr Zustand, Notizen,
Links, `dependencies` mit Key und Zustand, die Session, die sie beansprucht,
und Warnungen), und keiner anderen Slice, keinem Verlauf und keinem
Verbrauch. Agents lesen sie vor `update_slice`. Eine unbekannte Slice ergibt
404 `PROJECT_SLICE_NOT_FOUND`; `slice` geht nicht zusammen mit `view`,
`states` oder `milestone`. Auch die kompakte Ansicht zeigt die Version jeder
Slice.

Fehlt `relay`, gehen die Aktionen an das Relay des eigenen Projekts der
Session, sonst an dieses Relay. `create_session` und `update_session` nehmen
`project` und `slice`, um Projekt und Slice festzulegen, an denen eine
Session arbeitet; das Ziel-Relay prüft sie, bevor etwas angelegt oder
geändert wird. Ein pausiertes Projekt hält `create_session` an, bis du eine
Karte im Turn des Agents beantwortest (`PROJECT_PAUSED`, wenn du ablehnst).
Während ein Projekt umzieht, antworten Schreibzugriffe mit 503
`PROJECT_MOVING`, und <kbd>Neu in 0.9.44</kbd> nichts wartet; vor 0.9.44 wartete eine
Slice-Änderung, die keine Erlaubnis von dir brauchte. Auf einer Slice, die du
selbst prüfst, antwortet ein zweites „verified“, während deine Karte wartet,
mit `PROJECT_AWAITING_OWNER`. Ein gekoppeltes Relay ohne Projekte antwortet
mit `REMOTE_RELAY_UNSUPPORTED`.

<kbd>Neu in 0.9.44</kbd> **Eine Heimat je Projekt.** Ein Projekt lebt auf einem Relay,
und ein Schreibzugriff von einem anderen Relay geht dorthin oder nirgendwohin.
Antwortet das gekoppelte Relay, das das Projekt hält, nicht, schlägt der
Aufruf sofort fehl, mit 503 `PROJECT_HOME_OFFLINE`, das das Relay nennt und
wann es zuletzt gesehen wurde (`details.lastSeenAt`); der Body behält
`relayCode: "REMOTE_RELAY_OFFLINE"`, den Code, den eine solche Antwort vorher
hatte. Nichts wird auf diesem Relay gesendet, geändert oder behalten, und
Lesezugriffe schlagen ebenso fehl: Keine Kopie wird als aktuell ausgegeben.
Ein Schreibzugriff, der gesendet wurde und keine Antwort bekam, ist dort
vielleicht schon angewendet: Er antwortet genauso, mit
`details.outcome: "unknown"` und seiner `writeId`. Der Agent liest das
Projekt, bevor er wieder schreibt; eine Wiederholung mit derselben Write-ID
wird dort als Duplikat beantwortet. Vor 0.9.44 antworteten manche Schreibzugriffe
an ein Relay, das weg war, mit `"status": "queued"` und wartete auf diesem
Relay; ein Skript, das sich darauf verließ, bekommt jetzt
`PROJECT_HOME_OFFLINE` und versucht es erneut, sobald jenes Relay antwortet.

Änderungen, die ein älteres OAR auf diesem Relay in die Warteschlange gestellt
hat, werden weiter zugestellt, jede einmal und in Reihenfolge. `read_project`
von diesem Relay listet sie unter `pendingWrites` und markiert ihre Slice mit
`updatePending`, und ein neuer Schreibzugriff auf dieses Projekt wird
abgelehnt, bis sie hinaus sind. Eine wartende Änderung, deren Version nicht
mehr passt, wird dort abgelehnt, nie angewendet. Eine, die dort abgelehnt
wurde oder nach 14 Tagen noch wartet, wird einmal der Session gemeldet, die
sie gemacht hat, falls sie noch offen ist, als Relay-Ereignis
`project_outbox`, das IDs, Keys, Zustände und Codes nennt.

<kbd>Neu in 0.9.44</kbd> **Mit der gelesenen Version schreiben.** `update_slice` und die
Schritte von `update_project` nehmen eine optionale `version`: die, die der
Agent gelesen hat, mitgegeben mit einem Zustandswechsel, einem Ersetzen der
Notizen, einem Verschieben oder einem Umbenennen. Haben sich Slice,
Meilenstein oder Projekt inzwischen geändert, wird nichts geschrieben, und
409 `PROJECT_CONFLICT` sagt, wer es geändert hat und wann, bei einem
Schreibzugriff auf eine Slice mit der aktuellen Slice. Ein Heimat-Relay mit älterem OAR kann sie nicht prüfen, daher wird
ein Schreibzugriff mit einer `version` dorthin hier mit 409
`PROJECT_HOME_OUTDATED` abgelehnt, und nichts wird gesendet: Lass die Version
weg oder aktualisiere jenes Relay.

<kbd>Neu in 0.9.46</kbd> Bei einem Schreibzugriff auf eine Slice trägt
`PROJECT_CONFLICT` die aktuelle Slice in `details.slice`, und die Antwort sagt,
es mit deren Version erneut zu versuchen, wenn die Änderung noch passt.

<kbd>Neu in 0.9.44</kbd> **Beanspruchungen.** Eine Beanspruchung einer Slice, die unter
einer anderen Session in Arbeit ist, wird mit 409 `PROJECT_CLAIMED`
abgelehnt, mit dem Namen der haltenden Session. Wird eine Session archiviert
oder gelöscht, enden ihre Beanspruchungen: auf diesem Relay sofort und auf
einem gekoppelten Relay, sobald jenes Relay antwortet, wie lange das auch
dauert. Beanspruchungen auf einem Projekt im Umzug, fertig oder archiviert
bleiben, und auf einem gekoppelten Relay enden nur Beanspruchungen ab 0.9.44.
Eine Freigabe für ein Relay mit 0.9.43 oder älter wartet, bis es
0.9.44 ausführt. Du kannst eine Beanspruchung selbst mit
[**Release claim…**](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#release-claim)
(Beanspruchung freigeben…) freigeben.

<kbd>Neu in 0.9.44</kbd> **Dem Eigentümer vorbehalten.** Ein Agent eines gekoppelten Relays
schließt nie einen Meilenstein ab und ändert nie Name oder Ziel des Projekts
auf dem Relay, das es hält, welche Rechte sein Relay auch gewährt hat. Ein
solcher Aufruf wird mit 403 `PROJECT_OWNER_ONLY` auf dem aufrufenden Relay
abgelehnt, bevor eine Karte erscheint oder etwas gesendet wird, und auch vom
Relay des Projekts; nichts wird geändert. Er darf weiterhin ein Repository
vorschlagen, mit dem Recht zum Anlegen ein Projekt anlegen, und mit dem Recht
zum Abschließen, Parken und Wiederaufnehmen Meilensteine parken und wieder
aufnehmen und eine Slice in einen geparkten Meilenstein verschieben. Die Agents auf dem
eigenen Relay des Projekts behalten beide Schritte mit ihren Rechten.

<kbd>Neu in 0.9.40</kbd> Für eine Session auf einem gekoppelten Relay verknüpft
`project_relay: "this"` sie mit einem Projekt, das dieses Relay hält: Dieses
Relay prüft Projekt und Slice, und das gekoppelte Relay nimmt die Verknüpfung
nur vom eigenen Relay des Projekts an. Das gilt für eine Session, die die
aufrufende Konversation dort gestartet hat; die eigenen Sessions jenes Relays
werden von jenem Relay aus verknüpft. Ohne es sucht das gekoppelte Relay ein
eigenes Projekt, und hält dieses Relay eines mit dem Namen, sagt die
Ablehnung, dass `project_relay: "this"` zu übergeben ist. Eine ausstehende
Commit-Prüfung aus einem Ordner, der kein Checkout ist, nennt die Ursache
(`no_checkout`, `not_a_repo`): Richte die Session mit `update_session` `cwd`
von ihrem eigenen Relay aus auf einen Checkout, hole dort neu und schicke die
Prüfung noch einmal.

<kbd>Neu in 0.9.36</kbd> `list_projects` gibt für jedes Projekt die Zahl seiner
Warnungen an, und `read_project` listet sie, jede mit ihrer Art:
`stale_in_progress`, `stale_implemented`, `commit_check`, `commit_drift`,
`unverified_dependency` und `working_while_paused`; <kbd>Neu in 0.9.38</kbd> dazu
`commit_pending` (eine geprüfte Slice, deren Commit-Prüfung 2 Stunden nach dem
Prüfen noch aussteht), `reopened` (du hast die geprüfte Slice wieder geöffnet,
und sie ist seitdem weder geprüft noch verworfen; gezeigt, nicht gemeldet)
und `verified_before_dependency` (eine geprüfte Slice mit einer Abhängigkeit,
in irgendeinem Meilenstein, die nicht geprüft ist, eine verworfene
eingeschlossen). Ein Agent bewahrt seine
Slice davor, als veraltet zu gelten, indem er sie trägt: Seine Session ist mit
`create_session` oder `update_session` auf dieses Projekt und diese Slice
gesetzt. Ein Meilenstein wird mit `update_project` und
`milestones: {park: ["m3"]}` geparkt und mit `{unpark: ["m3"]}` wieder
aufgenommen; `close_milestone` lehnt ihn ab, solange er geparkt ist
(`PROJECT_MILESTONE_PARKED`). Ein `update_project`, das `rules` nennt, lässt
sie, wie sie sind. `propose_rule` nimmt `project` und `text`, eine Regel von
höchstens 1.000 Zeichen; höchstens 10 Vorschläge warten je Projekt und 3 je
Session, sonst antwortet es mit `PROJECT_PROPOSALS_FULL`. Siehe
[Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#warnings).

<kbd>Neu in 0.9.37</kbd> Eine Slice wird mit `update_project` und
`"slices": {"move": [{"slice", "milestone", "after"}]}` in einen anderen
Meilenstein ihres Projekts verschoben. Das braucht das Recht, Meilensteine und
Slices zu planen, und aus einem offenen Meilenstein in einen geparkten
zusätzlich das Recht, Meilensteine abzuschließen, zu parken und wieder
aufzunehmen. Die Slice behält ihre ID, ihren Zustand, ihre Historie, Links,
Prüfungen, ihren Verbrauch und ihre Abhängigkeiten. Ein abgeschlossener
Meilenstein auf einer der beiden Seiten lehnt das Verschieben ab, mit
`PROJECT_MILESTONE_CLOSED` und `details.side` `from` oder `to`; innerhalb
eines Meilensteins ändert `after` nur die Reihenfolge. Nach einem Verschieben
im selben Aufruf listet `order` die Slices jenes Meilensteins so, wie sie nach
dem Verschieben sind. Ein Heimat-Relay mit älterem OAR kennt das Verschieben
nicht: Der Aufruf antwortet mit „the home relay is older: slices.move was not
applied“, mit den übrigen Teilen, die es gemacht hat, in `details.done`. Eine Verify-Karte, die auf dich
wartet, bleibt, wenn ihre Slice verschoben wird; eine Änderung des Zustands
der Slice, auch ihr Verwerfen, zieht sie zurück. Siehe
[Eine Slice verschieben](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#move-slice).

<kbd>Neu in 0.9.46</kbd> Ein Meilenstein oder eine Slice, die ohne `after` hinzugefügt
wird, kommt ans Ende ihrer Liste, oder an den Anfang, wenn der Besitzer des
Relays, das das Projekt hält, **Settings → General → Projects**
(Einstellungen → Allgemein → Projekte) auf Top gestellt hat (Meilensteine und
Slices getrennt). Mehrere Hinzufügungen eines Aufrufs ohne `after` bleiben ein
Block in ihrer angegebenen Reihenfolge. Ein `after` gewinnt immer, eine
Slice, die ohne `after` verschoben wird, kommt trotzdem ans Ende, und ein
Import behält die Reihenfolge, die er gelesen hat. Mit Top wird ein neuer
offener Meilenstein der aktuelle, daher nennt ein Plan, der M1 vor M2 halten
muss, `after`.

<kbd>Neu in 0.9.38</kbd> **Das Repository vorschlagen.** `update_project` mit `repo` und
`branch` zusammen legt einen Repository-Vorschlag an: eine volle URL oder
`user@host:path`, nicht `owner/repo`, und den Branch. Eine URL verliert
Benutzername, Passwort, Query und Fragment; ein `user@host:path` behält seinen
Benutzer und verliert nur ein Passwort. Eine Zeile mit einem unsichtbaren
oder bidirektionalen Steuerzeichen, oder ein Branch mit einem Leerzeichen,
wird abgelehnt. Es braucht kein Agent-Recht und auf einem gekoppelten Relay
die Berechtigung *Full* wie jedes `update_project`. Der Vorschlag wird
gespeichert, ist aber nicht aktiv, bis du ihn bestätigst; die Antwort trägt
`repoProposal` mit seinem `status`: `pending`, `unchanged` (diese Zeile wartet
schon) oder `current` (sie ist schon die Zeile des Projekts). Ein Anlegen ohne
`repo` antwortet mit `repoHint` und der Warnung „no repository proposed“ und,
wenn die Session auf ihrem Relay einen Git-Checkout hat, mit Origin und
aktuellem Branch dieses Checkouts als Vorschlag. Ein Heimat-Relay mit älterem
OAR antwortet mit „the home relay is older: the repository proposal was not
applied“, mit dem, was es dort gemacht hat, in `details.done`. Siehe
[Das Repository vorschlagen](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#repo-proposal).

<kbd>Neu in 0.9.38</kbd> **Einen ausstehenden Commit jetzt prüfen.** Nach einem Fetch in
einem Checkout des Repositorys sendet ein Agent `verified` erneut an die
Slice, mit ihrem geprüften `commit` oder ohne. Sein Relay führt die Prüfung im
Checkout dieser Session aus, und das Relay, das das Projekt hält, speichert
sie nur, wenn sie ok ergibt. Jedes andere Ergebnis, ein anderer Commit, eine
Session, die die Slice umgesetzt hat oder zu ihrer Linie gehört, oder ein
Prüfen, das neuer ist als das, mit dem die Prüfung begann, antwortet
unverändert mit einer Notiz zum Grund, nie mit einer Ablehnung. Jedes
`verified` in einem Projekt mit Repository gibt die Prüfung, die es
ausgeführt hat, als `commitCheck` zurück. Ein `verified` auf einer Slice,
deren Abhängigkeiten nicht alle geprüft sind, wird angenommen, und seine
Antwort trägt eine `note`, die sie nennt. Ein Commit muss seine volle ID sein:
Ein kurzer Hash wird abgelehnt, mit dem Hinweis auf `git rev-parse <hex>`,
ebenso eine ID voller Länge, die auf 12 oder mehr Nullen endet.

<kbd>Neu in 0.9.38</kbd> Öffnest du eine geprüfte Slice wieder, bekommen die Session,
die sie umgesetzt hat, und die, die sie geprüft hat oder dich darum gebeten
hat, ein Relay-Ereignis `project_reopened` mit der Slice, ihrem neuen Zustand
und ihrer Version und deiner Notiz; eine Session auf einem gekoppelten Relay
erfährt es über die Kopplung, eine archivierte oder gelöschte gar nicht. Die
eigenen Zustandswechsel eines Agents melden niemandem etwas.

<kbd>Neu in 0.9.40</kbd> **Ein großes Projekt kurz gelesen.** `read_project` mit
`view: "compact"` antwortet je Meilenstein mit Key, Titel, Zustand und der
Zahl seiner Slices je Zustand, und je Slice mit Key, Titel, Zustand, der
Session, die sie beansprucht hat (solange sie in Arbeit oder umgesetzt ist),
und den Arten ihrer Warnungen, dazu die Warnungen des Projekts nach Art
gezählt. Keine Notizen, Links, Verlauf oder Verbrauch.
`states: ["ready", "in_progress"]` listet nur die Slices in diesen Zuständen,
während die Zahlen alle zählen, und `milestone` beschränkt es auf einen
Meilenstein. Eine volle Antwort über 100.000 Zeichen trägt `sizeNote` ganz
oben, das die kompakte Ansicht und das Lesen eines Meilensteins nennt, und
bleibt ganz. Ein gekoppeltes Relay mit älterem OAR antwortet vollständig, und
dieses Relay macht daraus die kompakte Antwort.

<kbd>Neu in 0.9.40</kbd> **Etwas an die Notizen einer Slice anhängen.** `update_slice`
mit `append_note: "Checked the migration on a copy."` hängt den Text als
eigenen Absatz ans Ende der Notizen, datiert und gezeichnet mit der Session,
die ihn schrieb. Das braucht kein Agent-Recht, und die Anhänge zweier Agents
landen beide; `notes` ersetzt weiter den ganzen Text, und beide gehen nicht
zusammen in einem Aufruf. Ein Anhang, der die Notizen über 20.000 Zeichen
brächte, wird mit 400 `PROJECT_TOO_LONG` abgelehnt, mit dem verbleibenden
Platz in `details.remaining`. Ein Heimat-Relay mit älterem OAR antwortet
„the home relay is older: append_note was not applied“.

<kbd>Neu in 0.9.40</kbd> **Eine Slice als merged markieren.** `update_slice` mit
`merged: {commit}`, an einer umgesetzten oder geprüften Slice, mit dem Recht
zu planen und nicht zusammen mit `state`, markiert die Slice als in den
Ziel-Branch des Projekts gemergt. Dieses Relay prüft den Commit im Checkout
der Session wie bei einer Prüfung: ok wird gespeichert, ausstehend wird als
ausstehend gespeichert (hole neu und schicke es noch einmal, um jetzt zu
prüfen), und fehlend oder nicht auf dem Ziel-Branch wird mit 409
`PROJECT_COMMIT_CHECK_FAILED` abgelehnt. Eine geprüfte Slice, deren
Commit-Prüfung ok antwortet, wird von selbst markiert. Die Markierung
(`commit`, `branch`, `at`, `by`, `check`) bleibt, wenn die Slice wieder
geöffnet wird; `read_project` zeigt sie als `merged`. Ein Heimat-Relay mit älterem OAR
antwortet „the home relay is older: the merged mark was not applied“. Siehe
[Die Merged-Markierung](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#merged).

<kbd>Neu in 0.9.48</kbd> **Der eigene Ziel-Branch einer Slice.** `update_slice` mit
`target_branch` (ein Branch-Name; `""` oder `null` löscht ihn), oder
`target_branch` an einem Eintrag von `update_project` `slices.add`, mit dem
Recht zu planen: Die Commit-Prüfungen für geprüft und merged laufen dann gegen
diesen Branch statt gegen das Ziel des Projekts, eine Ablehnung nennt den
Branch, den sie geprüft hat, und ein `state` im selben Aufruf wird auf dem
neuen Branch geprüft. `read_project` zeigt ihn als `targetBranch` (`null`: das
Ziel des Projekts). Ihn zu ändern zieht eine Prüfung zurück, die auf den
Besitzer wartet. Ein Heimat-Relay mit älterem OAR lehnt das Feld ab, und
nichts wird gesendet.

<kbd>Neu in 0.9.40</kbd> **Einen Meilenstein umbenennen.** `update_project` mit
`milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths",
goal: "Gravel by spring"}]}` ändert Key, Titel oder Ziel eines Meilensteins
(nach Key oder ID; `goal: ""` leert es), mit dem Recht zu planen. Es läuft
nach dem `add` des Aufrufs, sodass spätere Teile desselben Aufrufs den
Meilenstein bei seinem neuen Key nennen. Ein abgeschlossener Meilenstein
behält seinen Key (409 `PROJECT_MILESTONE_CLOSED`) und nimmt einen neuen Titel
und ein neues Ziel; ein Key, den ein anderer Meilenstein hat, ist 409
`PROJECT_KEY_TAKEN`. Die Historie hält die Werte davor und danach. Ein
Heimat-Relay mit älterem OAR antwortet 409 „the home relay is older:
milestones.update was not applied“, mit dem, was es gemacht hat, in
`details.done`.

<kbd>Neu in 0.9.40</kbd> **Einen umgesetzten Commit berichtigen.** `implemented` noch
einmal an einer umgesetzten Slice mit einem anderen `commit` oder `branch`
aktualisiert ihre Belege. Die Session, die sie umgesetzt hat, braucht nichts
weiter. Ist diese Session weg (archiviert etwa), berichtigt eine andere
Session sie mit `update_slice {state: "implemented", commit, branch, note}`
und dem Recht zu planen: Der Umsetzungseintrag behält den Umsetzer und nennt,
wer berichtigt hat, die Historie hält Commit und Branch davor und danach, und
der Zustandsschritt der Antwort sagt `corrected: true`. Wer berichtigt hat,
darf die Slice nicht prüfen, wie ihr Umsetzer; eine andere Session oder du
prüfen sie. Eine Prüfung, die schon auf dich wartet, bleibt
(`verificationKept`). Eine geprüfte Slice wird so nicht geändert: Du öffnest
sie zuerst wieder.

<kbd>Neu in 0.9.36</kbd> Eine Import-Session schreibt nur in ihren eigenen Entwurf, ohne
Karte. Von `relay_tool` bekommt sie `list_relays`, `list_projects`,
`read_project`, `next_slice`, `update_project` und `update_slice` auf diesem
Relay; alles andere antwortet mit `PROJECT_IMPORT_ONLY`. Sie übergibt den
Entwurf mit `update_project` und `propose: true`; vorher wird **Confirm**
(Bestätigen) abgelehnt. <kbd>Neu in 0.9.38</kbd> Ihr Entwurf nimmt keinen
Repository-Vorschlag: Ihre `repo` und `branch` kommen unter `ignored`
zurück. Siehe
[Ein Projekt importieren](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#import).

`subscribe` mit `events` `["project_changed"]` und `project` weckt den Agent,
wenn sich dieses Projekt ändert, <kbd>Neu in 0.9.36</kbd> und einmal für jede neue Warnung,
<kbd>Neu in 0.9.37</kbd> und wenn eine Slice in einen anderen Meilenstein verschoben
wird, mit dem Meilenstein, den sie verlassen hat, und dem, in den sie kam (ein
Beobachter mit älterem OAR liest das Verschieben als Warnung an der Slice);
siehe [Ein Projekt beobachten](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#watching).

<a id="pipelines"></a>

### Pipelines <kbd>Neu in 0.9.45</kbd>

Diese Aktionen arbeiten mit den [Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) dieses Relays
oder eines gekoppelten, der Heimat der Pipeline; `relay` darf für `"this"`
fehlen.

| Aktion | Argumente | Was sie tut |
|---|---|---|
| `list_pipelines` | | Die Pipelines: Key, Titel, Zustand, Probleme und die `use`-Zeile, ein Satz des Autors der Pipeline dazu, wann sie laufen soll und welche Eingänge sie braucht (ein gekoppeltes Relay auf einem älteren OAR hat keine Pipelines und lehnt den Aufruf mit 409 `REMOTE_RELAY_UNSUPPORTED` ab) |
| `read_pipeline` | `pipeline`, `view?`, `rev?`, `before?`, `script?` | Die Version, die Probleme, die Freigabe der Session, die Revisionen (`before` blättert zurück) und die Schalter mit ihren Werten; Text, Modell und Eigenschaftstabelle, außer `view` ist `compact`. `rev` liest eine Revision mit ihrem Diff. `calls` und `calledBy` listen die Pipelines, die sie aufruft, und die, die sie aufrufen. <kbd>Neu in 0.9.46</kbd> `scripts` listet die eigenen Skripte der Pipeline; mit `script` eines davon (siehe [Die eigenen Skripte einer Pipeline](#pipeline-scripts)) |
| `update_pipeline` | `pipeline` oder `create`, `version`, `text?`, `state?`, `delete?`, `revert?`, `note?`, `script?`, `name?` | `text` ist die ganze Datei; `state` ist `draft` oder `active`; `create: true` mit `text` (oder `pipeline` als Key eines leeren Entwurfs) legt eine neue an. Eine Pipeline, die sich seit der `version` geändert hat, die der Agent gelesen hat, wird mit `PIPELINE_CONFLICT` abgelehnt, mit dem Namen dessen, der sie geändert hat, und nichts wird geschrieben. <kbd>Neu in 0.9.46</kbd> Mit `script` schreibt es stattdessen eines der eigenen Skripte der Pipeline (siehe [Die eigenen Skripte einer Pipeline](#pipeline-scripts)) |
| `run_pipeline` | `pipeline`, `inputs?`, `dedupe_key?`, `wait_seconds?` | Startet einen Lauf einer aktiven Pipeline und antwortet mit seiner ID. Ein Lauf mit demselben `dedupe_key`, der noch aufgehoben wird, startet nicht noch einmal. Mit `run.autostart: false` wartet der Lauf in der Queue auf deinen Start |
| `read_run` | `run`, `view?`, oder `pipeline`, `before?`, `limit?` | Mit `run`: der Lauf, seine Schritte und ihre Ausgänge (ein Skript-Schritt auch die letzten Zeilen seines Logs oder das Relay, das ihn ausführt) und sein Aufrufbaum (`parent`, `root`, `children`); `compact` fasst Fan-out-Elemente zu Zahlen zusammen. Mit `pipeline`: eine Seite ihrer Läufe, standardmäßig 20 |
| `control_run` | `run`, `control`, `step?`, `segment?`, `item?` | `pause`, `resume`, `cancel` (endet als abgebrochen), `stop` (endet als gescheitert), `retry_step` (ein neuer Anlauf des gescheiterten Schritts), `send_back` (an `segment`), `cancel_step` (beendet einen laufenden Schritt als gescheiterten Versuch), `retry_item` und `drop_item` (ein Fan-out-Element, etwa `split#3`) |
| `control_run` | `pipeline`, `controls` | Setzt die Schalter der Pipeline, `{"window": "on"}`, alle oder keinen. Ihre Läufe lesen sie, wenn ein Schritt startet |
| `step_result` | `run`, `step`, `outputs`, `status?`, `note?` | Gibt das Ergebnis eines Schritts ab, den diese Session bekommen hat: `ok` (der Standard) mit `outputs`, nach den Ausgangs-Ports des Schritts benannt, oder `failed` mit einer `note`. Ausgänge, die nicht passen, werden mit den Problemen abgelehnt, und der Agent kann sie im selben Turn korrigieren |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**Freigaben.** Lesen braucht nichts. Eine Pipeline anzulegen braucht das
Agent-Recht **Create pipelines** (Pipelines anlegen); die Session, die eine
angelegt hat, darf sie bearbeiten, ausführen und steuern, bis diese Session endet.
Jedes andere Schreiben, `run_pipeline` und `control_run` brauchen die
Freigabe der Session für diese Pipeline, dein **Allow** auf einer Karte,
einmal oder für die Session: Eine *Ausführungsfreigabe* deckt `run_pipeline`
und `control_run`, eine *Bearbeitungsfreigabe* zusätzlich jedes Schreiben.
Ohne eine zeigt der Aufruf die Karte und kommt mit `PIPELINE_GRANT_REQUIRED`
zurück, wenn du es nicht erlaubst. Das Speichern einer Pipeline, die andere
aufruft, braucht für jede davon eine Ausführungsfreigabe; ein Speichern, das
einen Key aufruft, zu dem es auf dem Relay keine Pipeline gibt, wird mit
`PIPELINE_UNUSABLE` abgelehnt, auch das eines Entwurfs, und auf einem
gekoppelten Relay wird ein Speichern abgelehnt, das einen Aufruf hinzufügt.
Siehe [Die Ausführungsfreigabe](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#grant). Eine Pipeline mit
einem Projekt zu verknüpfen, also `project:` in ihrem Header hinzuzufügen oder
zu ändern, braucht außerdem das Agent-Recht, Slices zu planen; siehe
[Läufe in ein Projekt spiegeln](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#project).
Auf einem gekoppelten
Relay kommt zuerst die Stufe **Agents may**: *Read only* für das Lesen,
*Read and prompt* zum Ausführen und Steuern, *Full* zum Bearbeiten.
<kbd>Neu in 0.9.46</kbd> Eine Pipeline, bei der ihr Besitzer
[**Agents may run and control**](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#agents-may-run) (Agents
dürfen ausführen und steuern) eingeschaltet hat, wird ohne Freigabe
ausgeführt und gesteuert, von Agents dieses Relays und gekoppelter Relays mit
*Read and prompt* oder *Full*; `list_pipelines` und `read_pipeline` zeigen
das als `agentsMayRun`.

<a id="pipeline-scripts"></a>

#### Die eigenen Skripte einer Pipeline <kbd>Neu in 0.9.46</kbd>

`script` (Name oder ID eines Skripts) bei `read_pipeline` und
`update_pipeline` arbeitet mit einem der
[eigenen Skripte der Pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#scripts):

- `read_pipeline` listet sie unter `scripts`, jedes mit ID, Name, Version,
  Größe, Zeilen, `usedBy` (die Segmente, die es nennen) und `deletedAt`, wenn
  es gelöscht wurde. `read_pipeline {pipeline, script}` antwortet mit dem
  Skript, seinem Code und einer Seite seiner Revisionen (`before` für ältere;
  `compact` lässt den Code weg); mit `rev` den Code dieser Revision und ihren
  Diff zur vorigen.
- `update_pipeline {pipeline, script, version, ...}` schreibt nur dieses
  Skript, nie den Text der Pipeline. `version` ist die des Skripts, und der
  Aufruf tut eines davon: `text` (der ganze neue Code), `name` (ein neuer
  Name; die Segmente, die es nennen, werden mit umbenannt, in einer
  Pipeline-Revision), `revert` (eine Revision des Skripts) oder
  `delete: true`. `create: true` mit `script` als neuem Namen und `text` als
  Code legt ein Skript an. `note` wird mit der Revision gespeichert.
- Die Bearbeitungsfreigabe der Pipeline deckt ihre Skripte; die Karte nennt
  das Skript, das der Aufruf ändert. Ein ungültiger oder vergebener Name oder
  ein Skript, das sich inzwischen geändert hat oder gelöscht wurde, wird vor
  jeder Karte abgelehnt.
- Ein Agent kann ein gelöschtes Skript nicht wiederherstellen (das tust du im
  [Tab Scripts](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#scripts-tab)) und den Code eines Skripts
  nicht leeren: Ein leerer `text` gilt als keiner.
- Auf einem gekoppelten Relay braucht `script` dort OAR 0.9.46 oder neuer;
  ein älteres (oder eines mit unbekannter Version) wird mit 409
  `REMOTE_RELAY_UNSUPPORTED` abgelehnt, bevor etwas gesendet wird.
- Ablehnungen: `script_name` (400), `script_name_taken` (409), `script_code`
  (400, kein Text), `script_too_large` (400, über 256 KB), `script_limit`
  (409, 50 Skripte), `script_in_use` (409, ein Löschen, während Segmente es
  nennen; die Antwort listet sie), `script_not_found` (404), `script_deleted`
  (410), `script_revision_not_found` (404) und `PIPELINE_CONFLICT` (409).

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### Auf einen Lauf warten

`wait_seconds` bei `run_pipeline` (Standard 0: es antwortet sofort) wartet
auf den Lauf, nachdem er gestartet ist, und nach einer möglichen
Freigabekarte, höchstens so lange und nicht länger als die **Longest wait per
tool call** des Relays, wie bei [`send`](#waiting). Die Antwort enthält dann
zusätzlich `status` und `run` (ID, Nummer und aktueller Zustand):

| `status` | Wann | Außerdem |
|---|---|---|
| `ok`, `failed`, `cancelled`, `skipped` | der Lauf endete innerhalb der Wartezeit; ein Lauf, der beim Start übersprungen wurde, antwortet sofort | `outputs` so, wie `read_run` sie liefert (eine Datei-Ausgabe ist ihre Referenz; über 64 KB `null` mit `outputsOmitted`, mit `read_run` zu lesen), `error` für einen gescheiterten Lauf, `skipped` mit Code und Grund |
| `held` | sofort, wenn der Lauf auf dich wartet | `cards`, jede `{id, text, options}`; ein Fan-out kann mehrere haben. Nur du beantwortest sie |
| `paused` | sofort, wenn der Lauf ohne Karte pausiert ist | `reason` |
| `queued`, `running` | die Wartezeit ist abgelaufen (oder der Lauf wartet auf einen Start von Hand) | später mit `read_run` lesen oder mit `pipeline_changed` beobachten |

Auf einem gekoppelten Relay bleibt jede Anfrage kurz: Der Lauf startet dort
mit einer Wartezeit von höchstens 10 s, dann liest dieses Relay ihn mit
`read_run`, zuerst mit 2 s Pause, verdoppelt bis 10 s, bis er endet, anhält
oder die Wartezeit vorbei ist. Ein Lesen, das scheitert, wird bei der nächsten
Pause wiederholt. Das Ende der Wartezeit antwortet mit dem Lauf, wie er
zuletzt gesehen wurde, nie mit einem Fehler; hat jenes Relay das letzte Lesen
nicht beantwortet, enthält die Antwort außerdem `unreachable: true` und eine
`note`, die den Lauf nennt. Ein gekoppeltes Relay auf einem älteren OAR hat
keine Pipelines: Der Aufruf wird mit 409 `REMOTE_RELAY_UNSUPPORTED`
abgelehnt. Eine Wartezeit, die auf die längste Wartezeit des Relays gekürzt
wurde, sagt das in `note`.

<a id="pipeline-events"></a>

#### Eine Pipeline beobachten

`subscribe` mit `events: ["pipeline_changed", "pipeline_step_changed"]` und
`pipeline` (nur dieses Relay, keine `sessions`) weckt den Agent, wenn sich
ein Lauf dieser Pipeline oder einer seiner Schritte ändert
([Ereignisse](#events)). Die Ereignisse tragen IDs, Zustände und wer
gehandelt hat, nie Prompts oder Ergebnisse. Das Löschen der Pipeline beendet
das Abonnement.
<a id="browser"></a>

### Dein eigenes Chrome <kbd>Neu in 0.9.39</kbd>

`browser` arbeitet in den Tabs, die du aus deinem eigenen Chrome freigibst,
das die OAR-Browser-Erweiterung mit einem Relay verknüpft: `"this"` oder ein
gekoppeltes Relay. Wie du einen Browser verknüpfst, die Einstellung und die
Karte stehen unter [Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29).

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| Parameter | Typ | |
|---|---|---|
| `relay` | `"this"` oder der Name dieses Relays, oder ein gekoppeltes Relay | wo der Browser verknüpft ist |
| `op` | Pflicht | `status`, `tabs` und `open` brauchen keinen Tab; `dom`, `styles`, `layout`, `scroll`, `screenshot`, `console` und `network` einen im Modus look oder debug freigegebenen Tab; `eval`, `cdp`, `emulate`, `navigate` und `reload` einen im Modus debug freigegebenen. Siehe [Tabs und Modi](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#modes) |
| `tab` | Zahl | eine `tabId` aus `tabs` |
| `args` | Objekt | geht unverändert an die Erweiterung; deren eigene Dokumentation listet, was jede Op annimmt |
| `timeout_ms` | 1000 bis 300000, Standard 60000 | wie lange die Op dauern darf |
| `browser_link` | `bl_…` | welcher verknüpfte Browser, wenn mehrere verbunden sind. Ohne ihn nimmt das Relay den Browser, der `tab` freigibt, sonst den einzigen verbundenen |

Die Antwort ist `{ ok: true, result }` oder `{ ok: false, code, error }`. Ein
`screenshot` kommt als `image: { path, width, height, mime, bytes }` zurück:
eine Datei auf dem Relay, auf dem der Agent läuft, 14 Tage aufbewahrt, die ein
Markdown-Bild mit diesem Pfad zeigt.

- **Von dir erlaubt.** Es braucht **Agents may use linked browsers** (Agents
  dürfen verknüpfte Browser nutzen) auf dem Relay, das den Browser hält, sonst
  `REMOTE_RELAY_BROWSER_DISABLED`. Der erste Aufruf einer Konversation zeigt
  dir in jedem Relay-Modus eine Karte: **Allow once** (Einmal erlauben),
  **Allow for this session** (Für diese Session erlauben) oder **No** (Nein),
  das ergibt `REMOTE_RELAY_BROWSER_DECLINED`.
- **Zeitlimits.** Die Erweiterung liest ihr eigenes Limit aus
  `args.timeout_ms` (das des Agents, wenn er dort eine Zahl gesetzt hat,
  begrenzt auf 1000 bis 300000, sonst `timeout_ms`) und gibt 10 s danach auf.
  Das Relay wartet 15 s länger als das längere der beiden, der Aufrufer eines
  gekoppelten Relays 20 s länger; `open` wartet mindestens 135 s (140 s über
  Relays hinweg). Ein Stopp des Agents oder ein endender Turn bricht den Aufruf
  ab, und die Antwort ist `CANCELLED`.
- **Die Browser eines gekoppelten Relays** brauchen dieses Relay hier
  entsperrt mit der Berechtigung *Full*, und sein Besitzer muss dort auf der
  Zeile dieses Relays **may use my linked browsers** (darf meine verknüpften
  Browser nutzen) angehakt haben, sonst `REMOTE_RELAY_FORBIDDEN`. Ein Relay mit
  einem älteren OAR antwortet `REMOTE_RELAY_UNSUPPORTED`.
- **Zähler.** `list_relays` zeigt die Browser dieses Relays als `browser:
  { linked, connected, tabs }`, nur Anzahlen, und `relay_info` dasselbe. Jeder
  Aufruf zählt zu den 60 Aufrufen pro Minute.
- **Tab-Ereignisse.** `subscribe` mit `events: ["browser_tab_shared",
  "browser_tab_unshared"]`, ohne nötige `sessions`, weckt den Agent, wenn du
  einen Tab freigibst oder die Freigabe endet ([Ereignisse](#events)). Auf
  einem gekoppelten Relay braucht es dessen Erlaubnis, seine Browser zu nutzen.
  <kbd>Neu in 0.9.41</kbd> Sie folgen **Agents may use linked browsers**, wie `browser`:
  Solange die Einstellung aus ist, wird ein `subscribe`, das eines davon nennt,
  vor jeder Karte mit 403 `REMOTE_RELAY_BROWSER_DISABLED` abgelehnt, und nichts
  wird gespeichert. Ausschalten stoppt neue Tab-Ereignisse und verwirft die, die
  das Relay noch hält (Bündelung, Digest, Ruhezeiten oder das Warten auf den
  Abruf eines gekoppelten Relays), sodass beim Wiedereinschalten keines kommt;
  das Abonnement bleibt. Eines, das schon in eine Ereignisnachricht in der
  Warteschlange des Agents geschrieben ist, kann noch ankommen. Auf einem
  gekoppelten Relay muss auch dessen Einstellung an sein (ohne seine
  Browser-Erlaubnis `REMOTE_RELAY_FORBIDDEN`), geprüft bei jedem Ereignis und vor
  jedem Abruf; ein Ereignis, das dieses Relay schon abgerufen hat, kann noch
  zugestellt werden. Siehe [Browser-Link](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#events).

<a id="limits"></a>

## Grenzen

| Grenze | Wert |
|---|---|
| Aufrufe pro Konversation | 60 pro Minute |
| Schreibende Aktionen pro Konversation | 10 pro Minute |
| Sessions bei der Arbeit, die der Agent einer Konversation auf diesem Relay gestartet hat | 4 |
| Warten pro Aufruf | standardmäßig 120 s; bis zu **Longest wait per tool call** des Relays (standardmäßig 10 Min., 2–60 Min.) |
| Länge des Prompts (`text`) | 100.000 Zeichen |
| Bilder pro `send` oder `create_session` (`images`) | <kbd>Neu in 0.9.25</kbd> 4, jedes eine PNG-, JPEG- oder WebP-Datei von höchstens 20 MB |
| Prompts von Agent zu Agent ohne eine Nachricht von dir | 30, dann wirst du gefragt; <kbd>Neu in 0.9.28</kbd> 10 bis 500 in Schritten von 10 oder 0, um nie zu fragen, mit der Einstellung **Loop guard** |
| Relays, die ein Prompt überqueren darf | 2, es sei denn, du hast das nächste Relay selbst entsperrt |
| Seite von `list_sessions` | standardmäßig 20, höchstens 100 |
| Nachrichten von `read_session` | standardmäßig 10, höchstens 50 |
| Text von `read_session` | standardmäßig 12.000 Zeichen, höchstens 50.000 |
| `read_task_output` | standardmäßig 200 Zeilen, höchstens 500, und 32 KB Text |
| Abonnements pro Konversation | 20 |
| Sessions pro Abonnement | 50 oder `all` |
| Ereignisse, die ein gekoppeltes Relay behält, während die Verbindung unterbrochen ist | 500 pro Abonnement, für 7 Tage |
| `browser`: Wartezeit (`timeout_ms`) | <kbd>Neu in 0.9.39</kbd> 60.000 ms als Standard, 1.000 bis 300.000 |
| `browser`: aufbewahrte Screenshots | <kbd>Neu in 0.9.39</kbd> 14 Tage, insgesamt 1 GB |

<a id="errors"></a>

## Fehler

Ein abgelehnter Aufruf kommt mit einem `code` zurück, auf den der Agent reagieren kann.

| Code | Bedeutung |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | ein Parameter fehlt oder ist falsch; `error` sagt, welcher |
| `REMOTE_RELAY_UNKNOWN` | kein Relay mit diesem Namen, oder der Name passt auf mehr als eines |
| `REMOTE_RELAY_LOCKED` | das gekoppelte Relay ist in dieser Konversation nicht entsperrt: Erwähne es |
| `REMOTE_RELAY_LOCAL_DISABLED` | Agent-Sessions sind auf diesem Relay ausgeschaltet |
| `REMOTE_RELAY_FORBIDDEN` | die Stufe **Agents may** des Relays erlaubt diese Aktion nicht |
| `REMOTE_INBOUND_DISABLED` | das andere Relay nimmt keine Prompts von Agents anderer Relays an |
| `AGENT_RIGHT_REQUIRED` | <kbd>Neu in 0.9.34</kbd> 403: `create_session` oder `update_session` hat eine Session-Gruppe genannt, die es nicht gibt, und du hast dem Agent nicht erlaubt, eine anzulegen ([Eine Gruppe anlegen](#create-group-new)), oder <kbd>Neu in 0.9.35</kbd> `update_project` oder `update_slice` brauchte das [Recht](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#rights), Projekte anzulegen, Meilensteine und Slices zu planen oder Meilensteine abzuschließen. Nichts wurde angelegt oder geändert |
| `REMOTE_RELAY_APPROVAL_DENIED` | du hast auf der Freigabekarte **Deny** gewählt |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | eine Freigabe war nötig, aber die aufrufende Session hatte keinen laufenden Turn, in dem gefragt werden konnte |
| `REMOTE_RELAY_NESTED_SESSION` | eine Session, die ein Agent erstellt hat, wollte eine Session erstellen, <kbd>Neu in 0.9.16</kbd> und du hast es für diese Session nicht erlaubt |
| `REMOTE_RELAY_PERMISSION` | <kbd>Neu in 0.9.16</kbd> `update_session` an einer Session, die die Konversation nicht gestartet hat, und du hast **Deny** gewählt ([`update_session`](#update-session)) |
| `REMOTE_RELAY_SESSION_LIMIT` | 4 Sessions, die der Agent dieser Konversation gestartet hat, sind schon bei der Arbeit |
| `REMOTE_RELAY_OWN_SESSION` | der Agent hat die Aktion auf seine eigene Konversation gerichtet |
| `REMOTE_RELAY_HOP_LIMIT` | der Prompt hat zwei Relays überquert, und das nächste hast du nicht entsperrt |
| `REMOTE_RELAY_RATE_LIMITED` | zu viele Aufrufe; das Ergebnis sagt, wann es erneut versucht werden kann |
| `REMOTE_RELAY_BUSY` | `send` mit `if_busy: "fail"`, und die Session ist beschäftigt |
| `plan_only` | <kbd>Neu in 0.9.20</kbd> `send` oder `update_session` hat für eine [Plan-only](#plan-only)-Session einen anderen Modus genannt. Nichts wurde gesendet oder geändert |
| `REMOTE_RELAY_NOT_FOUND` | keine solche Session, Nachricht oder Frage |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | der Provider ist auf dem Ziel-Relay nicht aktiviert; <kbd>Neu in 0.9.18</kbd> auch eine [Umstellung der Abrechnung](#send-billing), die das Ziel ablehnt, weil Claude API oder Claude dort nicht eingerichtet ist oder das [Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap) erreicht ist, mit dem eigenen Code des Relays in `remoteCode` |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>Neu in 0.9.16</kbd> `create_session` hat eine Session-Gruppe genannt, die das Ziel-Relay nicht hat, oder einen Namen, der auf mehr als eine passt; `groups` listet die Gruppen dort auf ([In eine Gruppe setzen](#create-group)) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>Neu in 0.9.13</kbd> das Ziel-Relay führt dieses Modell für den Provider nicht; `suggestions` und `models` sagen, was es anbietet ([Welche Modelle angenommen werden](#models)) |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>Neu in 0.9.16</kbd> 20 Asks sind für diese Konversation oder für diese Session schon offen ([Fragen, die nicht blockieren](#asks)) |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>Neu in 0.9.16</kbd> die Session hat schon 20 Zeitpläne, die in sie auslösen, oder die Konversation hat 20 gesetzt ([Zeitpläne](#schedule-lifetime)) |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | die Konversation hat schon so viele Abonnements, wie sie darf |
| `REMOTE_RELAY_OFFLINE` | das andere Relay antwortet nicht |
| `REMOTE_RELAY_UNAUTHORIZED` | das andere Relay hat das gespeicherte Token abgelehnt |
| `REMOTE_RELAY_UNSUPPORTED` | das andere Relay führt ein älteres OAR aus, dem diese Aktion fehlt |
| `REMOTE_RELAY_HTTP_<status>` | das andere Relay hat mit diesem HTTP-Status geantwortet |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>Neu in 0.9.39</kbd> kein verknüpfter Browser ist verbunden, oder der genannte nicht ([`browser`](#browser)) |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>Neu in 0.9.39</kbd> **Agents may use linked browsers** (Agents dürfen verknüpfte Browser nutzen) ist aus |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>Neu in 0.9.39</kbd> du hast auf der Browser-Karte **No** (Nein) gewählt |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>Neu in 0.9.39</kbd> mehrere Browser kämen für den Aufruf in Frage; `links` listet sie, `browser_link` nennt einen |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>Neu in 0.9.39</kbd> der Browser hat nicht rechtzeitig geantwortet |
| `NO_TAB`, `TAB_NOT_SHARED`, `DEBUG_MODE_REQUIRED`, … | <kbd>Neu in 0.9.39</kbd> die eigenen Codes der Browser-Erweiterung, unverändert weitergereicht |
| `PIPELINE_CONFLICT` | <kbd>Neu in 0.9.45</kbd> die Pipeline hat sich seit der `version` geändert, die der Agent gelesen hat; neu lesen ([Pipelines](#pipelines)) |
| `PIPELINE_GRANT_REQUIRED` | <kbd>Neu in 0.9.45</kbd> der Aufruf brauchte eine Freigabe für diese Pipeline, und du hast sie nicht gegeben, oder das Speichern eines gekoppelten Relays hat einen Aufruf hinzugefügt |
| `PIPELINE_UNUSABLE` | <kbd>Neu in 0.9.45</kbd> ein Speichern ruft einen Pipeline-Key auf, den dieses Relay nicht hat (Problem `call_missing`) |
| `RELAY_STORAGE_HOLD` | <kbd>Neu in 0.9.46</kbd> 503: Das Relay ist in der [Speicherpause](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold) und nimmt nichts Neues an (`send`, `create_session`, Zeitpläne, Läufe, Asks, Abonnements); Lesen funktioniert. Warte auf `storage_hold` mit `state: resumed` |
| `TOOL_DISABLED` | <kbd>Neu in 0.9.46</kbd> 403: Das `relay_tool` der aufrufenden Session ist in ihrer [Tool-Auswahl](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#tools) ausgeschaltet |
| `REMOTE_RELAY_INTERNAL` | im Relay ist etwas schiefgegangen |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/agent-tools/remote-relay/">oar.sh/de/docs/reference/agent-tools/remote-relay/</a>. Änderungen hier werden überschrieben.</sub>
