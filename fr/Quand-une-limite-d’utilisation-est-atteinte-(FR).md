<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) · [Deutsch](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%BE%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%97%B6-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un abonnement [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29) a des limites d’utilisation : une fenêtre de quelques heures et une
fenêtre hebdomadaire. Quand un turn en atteint une, OAR ne fait pas échouer le
turn. Il le met en pause, vous indique quand la limite repart à zéro, et
renvoie le travail de lui-même après la remise à zéro. Vous pouvez aussi
l’envoyer plus tôt ou l’abandonner.

<a id="turn"></a>

## Ce qui arrive au turn

Quand Claude refuse un turn à la limite :

1. La réponse de l’agent se termine par une note. Ce que le turn avait écrit
   avant le refus reste au-dessus.
2. Le relais ajoute à la conversation un message de son cru, retenu jusqu’à la
   remise à zéro. Il commence par `Automatic message from OAR: the work was paused at
   the Claude usage limit.`, cite ce qui a été refusé (jusqu’aux 5 dernières
   demandes, dans l’ordre où vous les avez envoyées, chacune tronquée à 4 000 caractères) et demande à Claude de reprendre là où il
   s’était arrêté, [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29) et [tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) compris.
3. Une bannière apparaît au-dessus de la zone de saisie avec **Resume now**
   (Reprendre maintenant) et **Cancel** (Annuler).

La note indique de quelle limite il s’agissait et quand le turn reprend. Les
fenêtres s’appellent *5-hour limit* (limite de 5 heures), *weekly limit*
(limite hebdomadaire), *weekly Opus limit* (limite hebdomadaire Opus), *weekly
Sonnet limit* (limite hebdomadaire Sonnet) et *extra usage limit* (limite
d’utilisation supplémentaire) :

```text
⏸ Paused: the Claude 5-hour limit is reached. The turn carries on by itself at 22:01 UTC.
```

La bannière au-dessus de la zone de saisie dit la même chose :

```text
⏸ Paused at the Claude 5-hour limit — carries on at 22:01
```

Dans la bannière, les heures sont dans le fuseau horaire de votre navigateur.
La note est rédigée par le relais ; ses heures sont donc dans le fuseau
horaire de l’hôte du relais et se terminent par l’abréviation du fuseau. Une
heure située un autre jour porte le jour, par exemple
`Thu 2 Oct, 09:00`.

<a id="resume"></a>

## Quand il reprend

| La remise à zéro est | Ce qui se passe |
|---|---|
| Dans 6 heures au plus | Le message retenu est envoyé 1 minute après la remise à zéro. Rien à faire. |
| Dans plus de 6 heures, par exemple pour une limite hebdomadaire | Le turn vous attend. La note indique quand la limite repart à zéro et vous demande de reprendre le turn une fois que c’est fait. La bannière affiche `⏸ Paused at the Claude weekly limit — resets Thu 2 Oct, 09:00`. |
| Non indiquée, ou déjà passée | Claude peut refuser encore une fois juste après une remise à zéro. Le relais réessaie au bout de 5 minutes, jusqu’à 6 fois de suite, puis vous attend. La note affiche alors `⏸ Paused: the Claude 5-hour limit is still reached. Resume the turn once it has reset.` et la bannière n’a pas d’heure. |

Une pause survit à un redémarrage du relais. Si le relais est arrêté à l’heure
de la remise à zéro, le message retenu est envoyé dès son retour.

<a id="no-pause"></a>

### Quand une limite ne met pas le turn en pause

Une remise à zéro à plus de 8 jours n’est pas prise pour une fenêtre
d’utilisation. Le turn n’est pas mis en pause et échoue comme un turn en échec
ordinaire. Il en va de même pour une simple erreur d’API, comme le nombre de
requêtes par minute d’une clé d’API, et pour une fenêtre que couvre
l’utilisation supplémentaire du compte : celle-ci ne met fin à aucun turn.

<a id="buttons"></a>

### Resume now et Cancel

| Bouton | Ce qu’il fait |
|---|---|
| **Resume now** | Envoie aussitôt le message retenu, quoi qu’indique la remise à zéro. Si la limite est toujours atteinte, le turn est de nouveau mis en pause. Un avis indique `Paused turn resumed.` |
| **Cancel** | Abandonne le message retenu. Rien n’est envoyé à la remise à zéro. La note dans la conversation reste ; le message propre du relais est retiré. Un avis indique `Paused turn cancelled.` |
| **Switch this chat to API key** (Passer ce chat sur la clé d’API) | <kbd>Ajouté en 0.9.18</kbd> Seulement quand [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) est activé avec une clé enregistrée et que le chat peut y passer. Fait passer le chat sur la clé Claude API, et le turn en pause y reprend aussitôt. Un avis indique `This chat now runs on the Claude API key; the paused turn carries on there.` Quand le plafond Claude API de ce mois est atteint, la bannière indique plutôt `No switch to the API key: this month's Claude API cap is reached.` Voir [Faire passer un chat](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing). |

La bannière appartient à la conversation mise en pause. Pour une pause qui
reprend d’elle-même, la bannière disparaît le moment venu. Une pause qui vous
attend reste jusqu’à ce que vous utilisiez un bouton ; après la remise à zéro,
sa bannière affiche `⏸ Paused at the Claude weekly limit — the limit has reset`.
Si plus aucun turn n’était en pause, l’avis indique `No turn was paused.`

<a id="meanwhile"></a>

### Les messages que vous envoyez entre-temps

Une conversation retient un seul message de ce type. Un message que vous
envoyez pendant la pause est remis aussitôt, comme n’importe quel autre. Si
Claude le refuse aussi, le message retenu revient à la fin de la conversation,
cite aussi cette demande, et l’attente recommence avec la nouvelle heure de
remise à zéro.

<a id="warning"></a>

## L’avertissement avant la limite

À partir de 90 % d’une fenêtre, les conversations Claude affichent une bannière au-dessus de la zone de saisie.
Elle s’appuie sur les rapports que Claude envoie au début de chaque turn ; elle
n’apparaît donc que pour un abonnement. <kbd>Ajouté en 0.9.21</kbd> La bannière tient en une
courte ligne :

```text
⚠ Claude 96 % 5-hour · resets 22:01
```

Un appui dessus, ou le pointeur au-dessus, affiche la phrase complète :

```text
Claude usage at 96 % of the 5-hour limit — resets 22:01
```

Elle concerne le compte ; elle s’affiche donc dans toutes les conversations
Claude, pas seulement dans celle qui a consommé le forfait. Une conversation
avec un turn en pause affiche plutôt la bannière de pause. **✕** (info-bulle
**Hide**, Masquer) la retire jusqu’au rapport suivant (une autre fenêtre, une autre heure de
remise à zéro, ou la limite atteinte). Quand la limite est atteinte et
qu’aucun turn n’est encore en pause, la ligne indique
`⚠ Claude 5-hour limit reached · resets 22:01`, et en entier :

```text
Claude 5-hour limit reached — resets 22:01. A turn sent before that is paused until then.
```

Aucune de ces lignes ne s’affiche tant que le compte utilise son utilisation
supplémentaire, et les deux disparaissent à l’heure de la remise à zéro.

<a id="agents"></a>

## Pour les agents et les autres sessions

- **Surveillance.** Une session qui
  [surveille](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) une session en pause
  reçoit un événement `error` de type `usage_limit`, avec la note comme
  message. Un turn en pause n’est pas terminé ; il ne reçoit donc pas
  d’événement de fin de turn.
- **Pas au travail.** Tant que le message retenu attend, la session ne compte
  pas comme exécutant un turn, et elle ne compte pas comme travail en file dans
  l’état du relais.
- **Vérifier d’abord.** L’action [`usage`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#usage)
  de `relay_tool` liste les sessions en pause d’un relais avec leur fenêtre,
  l’heure de la remise à zéro, l’heure à laquelle elles reprennent (`resumeAt`)
  et si elles le font d’elles-mêmes (`auto`), à côté du dernier rapport du
  compte.

<a id="notifications"></a>

## Notifications et mise en veille de l’hôte

Le turn en pause est signalé comme un turn terminé : il envoie la [notification
push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events) d’un turn terminé, avec la note comme texte. Le turn suivant, une fois le message retenu envoyé, reçoit la sienne.
Une [mise en veille de l’hôte](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29#waiting) en file attend une pause qui reprend d’elle-même, mais pas une pause
qui vous attend.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | À une limite d’utilisation |
|---|---|
| Claude | Mis en pause comme décrit ici. La bannière d’avertissement s’affiche. <kbd>Ajouté en 0.9.18</kbd> La bannière peut faire passer le chat sur la clé Claude API. Rien ne bascule de lui-même. |
| [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) <kbd>Ajouté en 0.9.18</kbd> | Pas de pause : la clé n’a pas de limites d’abonnement. Un turn qu’Anthropic refuse échoue avec une note et des boutons ; voir [Erreurs de Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#errors). |
| [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#usage-limit) <kbd>Ajouté en 0.9.7</kbd> | Mis en pause de la même façon, avec la même bannière et les mêmes boutons. L’avertissement avant la limite est une ligne dans l’activité des outils (`Claude usage limit warning (...)`, ou `Claude usage limit reached, resets ...`), pas une bannière. |
| GitHub Copilot | Pas de pause. Un turn qui atteint le quota du forfait échoue avec une note indiquant que le forfait n’a plus de crédits d’IA pour cette fenêtre de facturation, et renvoie à [Check Usage (Vérifier la consommation)](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#copilot) pour la remise à zéro. |
| OpenAI, Cursor, Grok | Pas de pause. Un turn arrêté par une limite échoue comme n’importe quel turn en échec, et vous renvoyez le message. |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Pas de pause ni de bannière d’avertissement, bien qu’un chat DeepSeek fasse tourner Claude Code : les limites du forfait Claude ne s’y appliquent pas. Un turn que DeepSeek refuse, pour un solde épuisé ou à sa limite de requêtes simultanées, échoue avec une note, et vous renvoyez le message. Voir [Erreurs de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#errors). |

La pause ne couvre que les fenêtres de l’abonnement Claude.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/sessions/usage-limit-pause/">oar.sh/fr/docs/sessions/usage-limit-pause/</a>. Les modifications faites ici sont écrasées.</sub>
