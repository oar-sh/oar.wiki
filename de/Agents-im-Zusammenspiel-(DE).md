<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agents-working-together) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Agentes-que-trabajan-juntos-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Agent in OAR muss nicht allein arbeiten. Mit deiner Erlaubnis kann er
andere Sessions starten und ihnen Teile seiner Aufgabe übergeben, mit einer
Session auf einem anderen deiner [Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) sprechen und [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29), damit er geweckt wird, sobald eine davon
etwas braucht. <kbd>Neu in 0.9.16</kbd> Er kann das Relay auch [einen Prompt später senden lassen](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29),
einmal oder immer wieder, auch über Neustarts hinweg, und
[dir eine Frage stellen, ohne auf die Antwort zu warten](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29).
<kbd>Neu in 0.9.45</kbd> Agents können außerdem [Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) bauen
und ausführen: Arbeit in festen Schritten, die das Relay selbst erledigt.

All das läuft über ein einziges Agent-Tool,
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29). Die Seiten hier
erklären die Funktionen aus deiner Sicht: wie du sie einschaltest, was du
gefragt wirst und was du siehst. Die Seite des Tools nennt die genauen Aktionen
und Grenzen.

- **[Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29)**: Einen Agent andere Sessions auf demselben Relay starten und nutzen lassen — Einschalten, die Freigabekarte, die Regeln und was du siehst.
- **[Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29)**: OAR-Relays koppeln, damit ein Agent auf dem einen auf einem anderen arbeiten kann — Kopplung, ein Relay per Erwähnung freischalten, was Agents dort dürfen, die Grenzen und was du siehst.
- **[Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29)**: Einen Agent andere Sessions beobachten und wecken lassen, wenn eine eine Rückfrage stellt, fehlschlägt, antwortet oder still wird — was ihn weckt, die Freigabekarte, die Taktung und die Lebensdauer.
- **[Geplante Prompts](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29)**: Einen Agent das Relay einen Prompt später senden lassen, einmal oder alle N Minuten, in seine eigene Konversation oder eine andere Session, und ihn über Neustarts hinweg behalten. Die Einstellung, der Schleifenschutz, was du siehst und wann ein Zeitplan endet.
- **[Fragen und die Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29)**: Einen Agent dir eine Frage stellen lassen, während er weiterarbeitet — die Ask-Karte, deine Antwort als Relay-Ereignis, Fragen für eine andere Session, Plan-Stubs, über gekoppelte Relays hinweg, und die Inbox, die jede Frage auflistet, die auf dich wartet.
- **[Nachrichten zwischen Agents](https://github.com/oar-sh/oar/wiki/Nachrichten-zwischen-Agents-%28DE%29)**: Wie Prompts, die Agents einander senden, in einer Konversation aussehen, von der Badge bis zur zugeklappten Notizzeile, und was der empfangende Agent sieht.
- **[Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29)**: Agents die Tabs ansehen lassen, die du in deinem eigenen Chrome freigibst - die OAR-Browser-Erweiterung verknüpfen, Einstellung und Karte, die Modi look und debug, Screenshots und gekoppelte Relays.
- **[Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29)**: Einen Plan aus Meilensteinen und Slices in OAR führen, den Agents abarbeiten, auf diesem Relay und auf gekoppelten Relays — die Projektansicht, ein Projekt importieren, die Seite eines Projekts, sie filtern und umsortieren und Änderungen dort, die Projektseite eines gekoppelten Relays hier, eine Slice verschieben, die Merged-Markierung, sein Verbrauch und seine Warnungen, ständige Regeln, ein Projekt umziehen, pausieren, und was Agents dürfen.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/">oar.sh/de/docs/agents-together/</a>. Änderungen hier werden überschrieben.</sub>
