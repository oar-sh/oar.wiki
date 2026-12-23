<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%BE%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%97%B6-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29)-Abo hat Nutzungslimits: ein Fenster von einigen Stunden und ein
wöchentliches. Läuft ein Turn in eines davon, lässt OAR den Turn nicht
fehlschlagen. Es pausiert ihn, sagt dir, wann das Limit zurückgesetzt wird, und
sendet die Arbeit nach dem Zurücksetzen von selbst erneut. Du kannst sie auch
früher senden oder verwerfen.

<a id="turn"></a>

## Was mit dem Turn passiert

Wenn Claude einen Turn am Limit ablehnt:

1. Die Antwort des Agents schließt mit einer Notiz. Was der Turn vor der
   Ablehnung geschrieben hat, bleibt darüber stehen.
2. Das Relay fügt der Konversation eine eigene Nachricht hinzu, die bis zum
   Zurücksetzen zurückgehalten wird. Sie beginnt mit `Automatic message from OAR: the work was paused at
   the Claude usage limit.`, zitiert, was abgelehnt wurde (bis zu den letzten 5
   Anfragen, in der Reihenfolge, in der du sie gesendet hast, jede bei 4000 Zeichen gekürzt), und bittet Claude, dort
   weiterzumachen, wo es aufgehört hat, [Subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29) und [Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) eingeschlossen.
3. Über dem Eingabebereich erscheint ein Banner mit **Resume now** (Jetzt
   fortsetzen) und **Cancel** (Abbrechen).

Die Notiz sagt, welches Limit es war und wann der Turn weitergeht. Die Fenster
heißen *5-hour limit*, *weekly limit*, *weekly Opus limit*, *weekly Sonnet
limit* und *extra usage limit*:

```text
⏸ Paused: the Claude 5-hour limit is reached. The turn carries on by itself at 22:01 UTC.
```

Das Banner über dem Eingabebereich sagt dasselbe:

```text
⏸ Paused at the Claude 5-hour limit — carries on at 22:01
```

Im Banner stehen die Zeiten in der Zeitzone deines Browsers. Die Notiz schreibt
das Relay, deshalb stehen ihre Zeiten in der Zeitzone des Relay-Hosts und enden
mit der Abkürzung der Zone. Eine Zeit an einem anderen Tag trägt den Tag mit,
z. B. `Thu 2 Oct, 09:00`.

<a id="resume"></a>

## Wann es weitergeht

| Das Zurücksetzen ist | Was passiert |
|---|---|
| Bis zu 6 Stunden entfernt | Die zurückgehaltene Nachricht wird 1 Minute nach dem Zurücksetzen gesendet. Du musst nichts tun. |
| Mehr als 6 Stunden entfernt, z. B. bei einem wöchentlichen Limit | Der Turn wartet auf dich. Die Notiz sagt, wann das Limit zurückgesetzt wird, und bittet dich, den Turn danach fortzusetzen. Das Banner zeigt `⏸ Paused at the Claude weekly limit — resets Thu 2 Oct, 09:00`. |
| Nicht genannt oder schon vorbei | Claude kann direkt nach einem Zurücksetzen noch einmal ablehnen. Das Relay versucht es nach 5 Minuten erneut, bis zu 6-mal hintereinander, und wartet dann auf dich. Die Notiz lautet dann `⏸ Paused: the Claude 5-hour limit is still reached. Resume the turn once it has reset.`, und das Banner hat keine Zeit. |

Eine Pause übersteht einen Neustart des Relays. Ist das Relay zum Zeitpunkt des
Zurücksetzens nicht erreichbar, wird die zurückgehaltene Nachricht gesendet,
sobald es zurück ist.

<a id="no-pause"></a>

### Wenn ein Limit den Turn nicht pausiert

Ein Zurücksetzen, das mehr als 8 Tage entfernt ist, gilt nicht als
Nutzungsfenster. Der Turn wird nicht pausiert und schlägt wie ein gewöhnlicher
fehlgeschlagener Turn fehl. Dasselbe gilt für einen einfachen API-Fehler wie die
Anfragen pro Minute eines API-Keys und für ein Fenster, das die zusätzliche Nutzung
des Kontos abdeckt: Das beendet überhaupt keinen Turn.

<a id="buttons"></a>

### Resume now und Cancel

| Button | Was er tut |
|---|---|
| **Resume now** | Sendet die zurückgehaltene Nachricht sofort, egal was das Zurücksetzen sagt. Ist das Limit noch erreicht, wird der Turn erneut pausiert. Ein Hinweis sagt `Paused turn resumed.` |
| **Cancel** | Verwirft die zurückgehaltene Nachricht. Beim Zurücksetzen wird nichts gesendet. Die Notiz in der Konversation bleibt; die eigene Nachricht des Relays wird entfernt. Ein Hinweis sagt `Paused turn cancelled.` |
| **Switch this chat to API key** (Diesen Chat auf API-Key umstellen) | <kbd>Neu in 0.9.18</kbd> Nur, solange [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29) mit gespeichertem Key eingeschaltet ist und der Chat dorthin wechseln darf. Verlegt den Chat auf den Claude-API-Key, und der pausierte Turn geht dort sofort weiter. Ein Hinweis sagt `This chat now runs on the Claude API key; the paused turn carries on there.` Ist das Monatslimit der Claude API in diesem Monat erreicht, sagt das Banner stattdessen `No switch to the API key: this month's Claude API cap is reached.` Siehe [Einen Chat umstellen](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing). |

Das Banner gehört zur Konversation, die pausiert wurde. Bei einer Pause, die
von selbst weitergeht, verschwindet das Banner, wenn die Zeit gekommen ist.
Eine Pause, die auf dich wartet, bleibt, bis du einen Button nutzt; nach dem
Zurücksetzen zeigt ihr Banner `⏸ Paused at the Claude weekly limit — the limit has reset`. War kein Turn mehr
pausiert, sagt der Hinweis `No turn was paused.`

<a id="meanwhile"></a>

### Nachrichten, die du in der Zwischenzeit sendest

Eine Konversation hält eine solche Nachricht. Eine Nachricht, die du während der
Pause sendest, wird wie jede andere sofort zugestellt. Lehnt Claude auch sie ab,
rückt die zurückgehaltene Nachricht wieder ans Ende der Konversation, zitiert
auch diese Anfrage, und das Warten beginnt mit der neuen Zeit des
Zurücksetzens von vorn.

<a id="warning"></a>

## Die Warnung vor dem Limit

Ab 90 % eines Fensters zeigen Claude-Konversationen ein Banner über dem
Eingabebereich. Es beruht auf den Meldungen, die Claude zu Beginn jedes Turns
schickt, und erscheint deshalb nur bei einem Abo. <kbd>Neu in 0.9.21</kbd> Das Banner ist
eine kurze Zeile:

```text
⚠ Claude 96 % 5-hour · resets 22:01
```

Ein Tippen darauf oder der Mauszeiger darüber zeigt den ganzen Satz:

```text
Claude usage at 96 % of the 5-hour limit — resets 22:01
```

Es betrifft das Konto und erscheint deshalb in jeder Claude-Konversation, nicht
nur in der, die den Plan verbraucht hat. Eine Konversation mit einem pausierten
Turn zeigt stattdessen das Pause-Banner. **✕** (Tooltip **Hide**, Ausblenden) entfernt es bis zur
nächsten Meldung (ein anderes Fenster, eine andere Zeit des Zurücksetzens oder
das Erreichen des Limits). Ist das Limit erreicht und noch kein Turn pausiert,
lautet die Zeile `⚠ Claude 5-hour limit reached · resets 22:01`, und
vollständig:

```text
Claude 5-hour limit reached — resets 22:01. A turn sent before that is paused until then.
```

Keine der beiden Zeilen erscheint, solange das Konto seine zusätzliche Nutzung
verwendet, und beide verschwinden zum Zeitpunkt des Zurücksetzens.

<a id="agents"></a>

## Für Agents und andere Sessions

- **Beobachten.** Eine Session, die eine pausierte Session
  [beobachtet](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29), bekommt ein
  `error`-Ereignis der Art `usage_limit` mit der Notiz als Nachricht. Ein
  pausierter Turn ist nicht beendet, deshalb bekommt sie kein Turn-Ende-Ereignis.
- **Nicht bei der Arbeit.** Solange die zurückgehaltene Nachricht wartet, zählt
  die Session nicht als laufender Turn und nicht als eingereihte Arbeit im
  Status des Relays.
- **Vorher prüfen.** Die Aktion [`usage`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#usage)
  von `relay_tool` listet die pausierten Sessions eines Relays mit ihrem
  Fenster, der Zeit des Zurücksetzens, der Zeit, zu der sie weitergehen (`resumeAt`), und ob sie das von
  selbst tun (`auto`), neben der letzten Meldung des Kontos.

<a id="notifications"></a>

## Benachrichtigungen und Host-Ruhezustand

Der pausierte Turn wird wie ein fertiger gemeldet: Er sendet die [Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events) für einen fertigen Turn, mit der Notiz als Text. Der spätere Turn, nachdem die zurückgehaltene Nachricht gesendet ist, bekommt seine eigene.
Ein eingereihter [Host-Ruhezustand](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29#waiting) wartet auf eine Pause, die von selbst weitergeht, aber nicht auf eine,
die auf dich wartet.

<a id="by-provider"></a>

## Nach Provider

| Provider | An einem Nutzungslimit |
|---|---|
| Claude | Pausiert wie hier beschrieben. Das Warnbanner erscheint. <kbd>Neu in 0.9.18</kbd> Das Banner kann den Chat auf den Claude-API-Key verlegen. Nichts wechselt von selbst. |
| [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29) <kbd>Neu in 0.9.18</kbd> | Keine Pause: Der Key hat keine Abo-Limits. Ein Turn, den Anthropic ablehnt, schlägt mit einer Notiz und Buttons fehl; siehe [Claude-API-Fehler](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#errors). |
| [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#usage-limit) <kbd>Neu in 0.9.7</kbd> | Pausiert auf dieselbe Weise, mit demselben Banner und denselben Buttons. Die Warnung vor dem Limit ist eine Zeile in der Tool-Aktivität (`Claude usage limit warning (...)` oder `Claude usage limit reached, resets ...`), kein Banner. |
| GitHub Copilot | Keine Pause. Ein Turn an der Quote des Plans schlägt mit einer Notiz fehl, dass der Plan für dieses Abrechnungsfenster keine AI Credits mehr hat, und verweist für das Zurücksetzen auf [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#copilot) (Verbrauch prüfen). |
| OpenAI, Cursor, Grok | Keine Pause. Ein Turn, den ein Limit stoppt, schlägt wie jeder fehlgeschlagene Turn fehl, und du sendest die Nachricht erneut. |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Keine Pause und kein Warnbanner, obwohl ein DeepSeek-Chat Claude Code ausführt: Die Limits des Claude-Plans gelten dafür nicht. Ein Turn, den DeepSeek ablehnt, wegen aufgebrauchten Guthabens oder an seinem Limit für gleichzeitige Anfragen, schlägt mit einer Notiz fehl, und du sendest die Nachricht erneut. Siehe [DeepSeek-Fehler](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#errors). |

Die Pause deckt nur die Fenster des Claude-Abos ab.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/usage-limit-pause/">oar.sh/de/docs/sessions/usage-limit-pause/</a>. Änderungen hier werden überschrieben.</sub>
