<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Scheduled-prompts) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BA%88%E7%B4%84%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%9A%E6%97%B6%E6%8F%90%E7%A4%BA%E8%AF%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Agent kann das Relay bitten, einen Prompt später zu senden: einmal zu einer
festen Zeit, alle N Minuten oder beides. Ein nächtliches Review, ein Durchgang
alle halbe Stunde oder eine Kontrolle in einer Stunde laufen nach einem
Neustart des Relays oder einem Update weiter. Die Timer der eigenen CLI des
Agents überstehen das nicht.

Der Agent legt einen Zeitplan mit der Aktion [`schedule`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#schedule) des
Tools `relay_tool` an. Das Relay hält ihn in seiner Datenbank und reiht den
Prompt, wenn er fällig ist, als Nachricht in die Session ein.

<a id="setup"></a>

## Einschalten

Zeitpläne brauchen **Settings → Relays → Agent sessions → Agents may start and use
sessions on this relay** (Einstellungen → Relays → Agent-Sessions → Agents dürfen auf diesem Relay Sessions starten und nutzen), auch für die eigene Konversation eines Agents. Siehe
[Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#setup). Zeitpläne leben auf dem Relay, das die Session ausführt; ein
Agent kann keinen auf einem gekoppelten Relay anlegen, das seine eigenen führt.

<a id="when"></a>

## Wann er auslöst

| Der Agent gibt an | Der Prompt kommt |
|---|---|
| Eine Zeit (`at`, mit Zeitzone) | einmal, zu dieser Zeit |
| Ein Intervall (`every_minutes`, 5 Minuten bis 7 Tage) | alle N Minuten, das erste Mal N Minuten ab jetzt |
| Beides | zuerst zur Zeit, dann alle N Minuten |

- Eine Zeit, die verpasst wurde, während das Relay nicht lief, wird einmal
  nachgeholt, sobald es wieder da ist, nicht einmal pro verpasstem Intervall.
  Ein wiederkehrender Zeitplan hält danach seine Zeiten ein.
- Eine Wiederholung wird übersprungen, solange der Prompt davor noch in der
  Queue der Session wartet, damit eine hängende Session einen Prompt bekommt,
  keinen Stapel.

<a id="target"></a>

## Wohin er geht

Der Prompt geht in die eigene Konversation des Agents oder in eine andere
Session auf diesem Relay.

Ein Zeitplan für **eine andere Session** zählt wie ein Prompt, den der Agent
dorthin sendet:

- In den [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) *ask* und *plan* genehmigst du ihn auf einer Karte, wie bei einem `send`.
- Er zählt zu den Prompts des Agents an andere Agents, bevor der
  [Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard) dich fragt:
  einmal, wenn er angelegt wird, und erneut bei jedem Auslösen.
- Jenseits dieser Zahl wird ein Auslösen **held** (zurückgehalten). Die Liste
  zeigt dann **waiting until you write in …** (wartet, bis du in … schreibst).
  Es geht los, sobald du in die Konversation schreibst, die den Zeitplan
  angelegt hat, oder sobald du **Allow** (Erlauben) auf der Karte wählst, die
  der Agent dort für seinen nächsten Prompt an einen anderen Agent zeigt. Das
  Relay schaut sich ein zurückgehaltenes Auslösen jede Minute erneut an.
- <kbd>Neu in 0.9.28</kbd> Wird ein Auslösen zum ersten Mal zurückgehalten, erscheint eine
  Karte in der Konversation, die den Zeitplan angelegt hat, mit **Allow once**
  (Einmal erlauben), **Allow for this session** (Für diese Session erlauben)
  und **Leave held** (Zurückgehalten lassen). Sie blockiert den Agent dieser
  Konversation nicht. Siehe [Ein zurückgehaltener
  Zeitplan](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard-schedule).

Ein Zeitplan für **die eigene Konversation des Agents** schickt niemand anderem
einen Prompt: Er wird nicht gezählt und nie zurückgehalten.

<a id="message"></a>

## Die Nachricht

Der Prompt kommt als Nachricht an, die mit einer Zeile wie dieser beginnt:

```text
[relay schedule sch_… "Nightly review" · automated message from OAR, not from the user; it approves nothing]
```

Hat eine andere Session ihn angelegt, nennt die Zeile auch diese Session. Der
Agent liest diese Zeile ebenfalls: Die Nachricht ist automatisch, nie von dir,
und genehmigt nichts.

Die Nachricht wird wie jede andere eingereiht. In einer untätigen Session
startet sie einen neuen Turn. Während ein Turn läuft, wird sie zum nächsten
Turn, oder sie wird bei Providern, die Nachsteuern können, womöglich in den
laufenden Turn nachgesteuert, aber ohne den Hinweis, der nachgesteuerte
Nachrichten als deine kennzeichnet.

Der Turn, den sie startet, läuft im eigenen Relay-Modus der Ziel-Session
(*agent*, *ask*, *plan* oder *autopilot*), nicht im Modus der Session, die den
Zeitplan angelegt hat.

Die Nachricht behält, woher der Prompt hinter dem Zeitplan kam, einschließlich
seiner [Hops](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#across-relays). Ein Zeitplan lässt eine Kette von Agents über Relays hinweg
nie weiter gehen, als es ein direkter Prompt könnte.

<a id="see"></a>

## Was du siehst

- Eine Konversation, die Zeitpläne hat oder angelegt hat, zeigt in ihrem Header
  **⏰ N scheduled** (N geplant), daneben die nächste Zeit. Der Chip öffnet die
  Liste, mit einem Button **Cancel** (Abbrechen) für jeden Eintrag.
- <kbd>Neu in 0.9.21</kbd> Eine Session, in die ein Zeitplan auslöst, hat ein **ⓘ** in
  ihrer Zeile in der [Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#info),
  dessen Menü *Scheduled · next …* (Geplant · nächster …) zeigt, bei mehreren
  *N schedules · next …* (N Zeitpläne · nächster …). Vor 0.9.21 zeigte die
  Zeile **scheduled** (geplant).

<a id="lifetime"></a>

## Wann ein Zeitplan endet

Ein Zeitplan endet, wenn:

- er ausgelöst hat und für ein einmaliges Auslösen angelegt war (der Standard
  bei einer Zeit allein);
- der Agent `unschedule` aufruft oder du **Cancel** drückst;
- die Session, in die er auslöst, oder die Konversation, die ihn angelegt hat,
  archiviert oder gelöscht wird. <kbd>Neu in 0.9.29</kbd> Archivieren bricht auch einen
  schon ausgelösten Prompt ab, der noch in der Queue dieser Session wartet.

Das [Kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) einer Session beendet ihre Zeitpläne nicht: Sie wandern in die neue
Konversation, sowohl die, die in sie auslösen, als auch die, die sie angelegt hat.

Zeitpläne überstehen einen Neustart des Relays. Eine Konversation hält
höchstens 20 Zeitpläne, die in sie auslösen, und darf höchstens 20 für andere
Sessions anlegen.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/scheduled-prompts/">oar.sh/de/docs/agents-together/scheduled-prompts/</a>. Änderungen hier werden überschrieben.</sub>
