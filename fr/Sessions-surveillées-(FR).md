<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Watching-sessions) · [Deutsch](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un agent peut surveiller d’autres sessions au lieu d’aller voir où elles en
sont encore et encore. Il s’abonne, poursuit son propre travail ou attend, et
OAR le réveille quand quelque chose se passe dans les sessions surveillées :
une question attend une réponse, un turn échoue, une session répond, une tâche
de fond se termine. Le réveil est un court message qu’OAR écrit dans la
conversation de l’agent qui surveille.

Demandes typiques :

- **Garder un œil sur un lot.** « Surveille les trois sessions de relecture.
  Réveille-moi quand l’une pose une question ou échoue, et résume les réponses
  quand elles ont toutes fini. »
- **Attendre une longue tâche.** « Lance la suite de tests complète dans une
  session et surveille-la. Dis-moi quand sa tâche de fond se termine, et
  préviens-moi si elle échoue. »
- **Surveiller une autre machine.** « Surveille la session de déploiement
  nocturne sur `build-box` et signale-moi les erreurs. »

Les sessions peuvent se trouver sur ce relais (avec les
[sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) activées) ou sur un
[relais associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29). Tous les fournisseurs peuvent surveiller, sauf Claude Cloud et OpenAI Image, dont
les sessions ne peuvent pas s’abonner (voir [Par fournisseur](#by-provider)). L’outil lui-même,
`subscribe` de `relay_tool`, est décrit dans
[Sessions surveillées](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#subscribe) dans
la référence ; cette page explique ce que vous voyez et ce que vous contrôlez.

<a id="events"></a>

## Ce qui réveille un agent qui surveille

Un abonnement nomme les sessions à surveiller, ou *toutes* les sessions d’un
relais, y compris celles créées plus tard. Il peut demander à être prévenu
de :

| Événement | En clair |
|---|---|
| Question | Une session surveillée attend une réponse ou une approbation. Le message contient la question et ses options. <kbd>Ajouté en 0.9.16</kbd> Pour une [question non bloquante](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29), l’abonnement est aussi informé plus tard de votre réponse. |
| Error (Erreur) | Un turn a échoué, une [limite d’utilisation](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) a été atteinte, ou le processus de l’agent de la session s’est arrêté brutalement. |
| Reply (Réponse) | Une session a terminé un turn. Le message contient le début de la réponse. |
| Task started, finished, failed (Tâche démarrée, terminée, échouée) | Un [agent en arrière-plan ou une tâche shell](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) d’une session surveillée a démarré (seulement si l’abonnement le demande), s’est terminé ou a échoué. Une commande shell qui se termine avec un code non nul compte comme un échec. |
| Stalled (Bloquée) | Une session est silencieuse alors qu’elle travaille encore. |
| All idle (Toutes inactives) | Plus rien ne tourne dans les sessions surveillées. |
| <kbd>Ajouté en 0.9.20</kbd> Plan card settled (Carte de plan réglée) | Vous avez réglé une [carte de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) d’une session surveillée avec l’un de ses boutons, **Stop here** (S’arrêter ici) compris. Le message nomme la carte, le bouton et le message mis en file. |
| <kbd>Ajouté en 0.9.48</kbd> Session arrêtée pour inactivité | Le relais a [arrêté le worker d’une session inactive](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#idle-stop). Seulement si l’abonnement le demande. |
| <kbd>Ajouté en 0.9.48</kbd> Message du bot | Un [chat Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) lié a envoyé un texte ou appuyé sur le bouton d’une carte. Seulement si l’abonnement le demande ; il n’a pas besoin de sessions, et seulement pour ce relais. Le message parvient quand même à sa session. |
| <kbd>Ajouté en 0.9.39</kbd> Onglet partagé, onglet qui ne l’est plus | Vous avez partagé un onglet dans un [navigateur lié](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#events), ou un onglet a cessé d’être partagé : fermé, en pause, expiré ou déconnecté. Seulement si l’abonnement le demande ; il n’a pas besoin de sessions. Sur un relais associé, seulement tant que ce relais permet à celui-ci d’utiliser ses navigateurs liés. |

<kbd>Ajouté en 0.9.13</kbd> Un abonnement qui ne nomme aucun événement n’est pas réveillé
par une commande shell ou un moniteur qui s’est bien terminé : une session
occupée en termine un à peu près chaque minute, et chacun coûterait à l’agent
qui surveille un turn sur tout son contexte. Les subagents terminés et les
tâches échouées le réveillent toujours. Un agent qui doit suivre chaque
commande demande chaque fin de tâche. Les abonnements créés auparavant sans
nommer d’événements passent d’eux-mêmes à ce comportement par défaut ; ceux qui
nommaient leurs événements les conservent.

Une carte de plan réglée fait aussi partie du comportement par défaut. Les
abonnements créés avec l’ancien comportement par défaut la reçoivent aussi.
Sa ligne se lit par exemple :

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

Après **Stop here**, la ligne se termine par `nothing queued)` au lieu de
nommer un message.

Les noms exacts des événements, et les options d’un abonnement (une expression
régulière à laquelle les réponses et les résultats de tâche doivent
correspondre, la fin après un premier déclenchement, le temps de silence avant
*stalled*), se trouvent dans la
[référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#events).

La conversation de l’agent qui surveille n’est jamais surveillée, ses propres
turns ne peuvent donc pas le réveiller.

> [!NOTE]
> **Un abonnement ne fait que notifier**
>
> Il n’approuve rien et ne répond à rien. La question d’une session surveillée
> reste ouverte jusqu’à ce que vous, ou l’agent autorisé à y répondre, le
> fassiez, exactement comme avant. Une carte d’approbation dans une session
> surveillée ne peut recevoir de réponse que de vous ; l’événement le précise.

<a id="approval"></a>

## La carte d’approbation

La première fois qu’un agent d’une conversation s’abonne à des sessions d’un
relais, il doit vous le demander. Une [carte d’approbation](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals) apparaît dans cette conversation :

```text
This agent wants to watch “Review: server/” (3f9c…), “Review: web/” (a12b…) and be woken by their events.

Events: question_asked, error, turn_end, subagent_finished, task_failed, stalled, all_idle, board_settled
```

| Votre choix | Ce qui se passe |
|---|---|
| **Allow** (Autoriser) | L’abonnement est créé. Les abonnements ultérieurs de la conversation à des sessions du même relais n’ont pas besoin d’une nouvelle carte. |
| **Deny** (Refuser) | L’abonnement est refusé. L’agent en est informé et continue sans lui. |

Cas particuliers :

- **Toutes les sessions.** Un abonnement à `all` est toujours écrit en toutes
  lettres : « ALL sessions of this relay, including ones created later » (TOUTES les sessions de ce relais, y compris celles créées plus tard) ;
  <kbd>Ajouté en 0.9.16</kbd> avec « except N it leaves out » (sauf N qu’il laisse de côté) quand il
  [laisse des sessions de côté](#fewer-wakeups). Si la première carte ne
  portait pas sur `all`, un abonnement ultérieur à `all` redemande. Si c’était
  le cas, Allow couvre tous les abonnements ultérieurs, `all` compris.
- **Un relais associé.** La carte nomme le relais. Chaque relais est demandé
  séparément, et rien n’est demandé sur l’autre relais.
- **Reprise.** Un agent qui remplace un autre agent qui surveille peut
  reprendre tous les abonnements de l’ancien. Cela demande toujours, quel que
  soit le nombre de cartes que vous avez autorisées auparavant. La carte
  indique combien d’abonnements sont transférés et depuis quelle session ;
  l’ancienne session cesse de recevoir leurs événements, et les abonnements
  gardent leurs réglages. Votre Allow vaut aussi approbation pour les
  abonnements sur les relais concernés, `all` compris si l’un d’eux surveillait
  toutes les sessions.

<kbd>Ajouté en 0.9.16</kbd> La carte nomme aussi les options d’un abonnement : *once* (une
fois), *heartbeat every N min* (battement toutes les N min), *digest every N
min* (résumé toutes les N min) et *quiet HH:MM–HH:MM* (calme HH:MM–HH:MM) avec
le fuseau horaire.

La carte s’affiche dans tous les [modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) : elle ne dépend pas de *ask*, *plan* ou
*agent*. L’approbation appartient à la conversation et est conservée après un
redémarrage du relais.

<a id="see"></a>

## Ce que vous voyez

<a id="chip"></a>

### La puce et sa liste

Tant qu’une conversation a des abonnements, son en-tête affiche **watching N
sessions** (surveille N sessions), en comptant chaque session distincte
qu’elle surveille. Avec un abonnement à toutes les sessions, il affiche
**watching all sessions** (surveille toutes les sessions), suivi de **(+N
listed)** (+N listées) quand la conversation nomme aussi des sessions.
<kbd>Ajouté en 0.9.16</kbd> Une petite indication à côté montre les options d’un
abonnement, **digest N min** (récapitulatif N min) ou
**quiet HH:MM–HH:MM**, deux au plus. Cliquez sur la puce pour ouvrir la
liste : une ligne par abonnement, avec les sessions (ou le relais), les
événements, et s’il est *once* ou a un signal de vie, <kbd>Ajouté en 0.9.16</kbd> un
récapitulatif, des heures calmes ou des sessions laissées de côté, *N left
out* (N omises). **Unsubscribe** (Se désabonner) met fin à cet abonnement
immédiatement, sans demander à l’agent.

<a id="badge"></a>

### Le badge watched

Une session qu’une autre conversation surveille nommément porte un badge
**watched** (surveillé) dans son en-tête. Survolez-le pour voir qui surveille ; un
agent sur un relais associé apparaît sous la forme de sa session et de son
relais. <kbd>Ajouté en 0.9.21</kbd> Dans la [liste des sessions](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#info),
sa ligne a un **ⓘ** dont le menu indique *Watched by …* (surveillée par …) ;
avant 0.9.21, la ligne portait le badge. Un abonnement à *toutes* les sessions
n’ajoute rien dans la liste des sessions, seulement le badge dans l’en-tête de
chaque session. Un abonnement
de votre part sur un relais associé n’ajoute pas de badge de votre côté.
<kbd>Ajouté en 0.9.16</kbd> Une session qu’un abonnement à toutes les sessions laisse de
côté n’affiche pas de badge pour lui.

<a id="rows"></a>

### Lignes d’événement

Dans le fil de la conversation de l’agent qui surveille, un événement est une
ligne compacte marquée **relay event** (événement du relais), jamais l’un de
vos messages. Elle est repliée sur une ligne comme :

```text
relay event   3 events · question, reply
```

Ouvrez-la pour lire les lignes, par exemple :

```text
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
```

Une ligne avec une question ou une erreur reste ouverte. Une ligne qui
rassemble des événements retenus par la limite horaire commence par
**Digest** (Récapitulatif) ; <kbd>Ajouté en 0.9.16</kbd> c’est aussi le cas de celle qu’a
rassemblée le récapitulatif d’un abonnement, et celle retenue pendant les
heures calmes commence par **After quiet hours** (Après les heures calmes).
Une ligne marquée **replayed** (rejoué) contient les événements qu’un relais
associé a conservés pendant que la liaison était coupée.

Derrière la ligne se trouve un message qui commence par une ligne indiquant
qu’il est automatique, qu’il ne vient pas de vous et qu’il n’approuve rien.
L’agent lit aussi cette ligne.

<a id="delivery"></a>

### Quand l’agent qui surveille est occupé

- **Inactif.** Le message démarre un nouveau turn.
- **Au milieu d’un turn.** Sur Claude, sur DeepSeek et sur GitHub Copilot
  et OpenAI, le message est injecté dans le turn en cours pour le piloter. Sur les autres fournisseurs, il attend et devient le turn
  suivant. Les événements qui arrivent pendant qu’un message attend encore y
  sont ajoutés, si bien qu’un agent occupé reçoit une seule relance, et non
  une par événement.

<a id="pacing"></a>

## Rythme

Chaque réveil coûte un turn à l’agent qui surveille, c’est pourquoi OAR les
limite.

- **Regroupement.** Les événements survenus en 30 secondes arrivent en un seul
  message.
- **Plafond horaire.** Après 20 réveils au cours de la dernière heure, le
  reste est retenu et envoyé sous forme de récapitulatif toutes les
  10 minutes. Les réveils par lots de 30 secondes reprennent dès que moins de
  20 réveils tombent dans la dernière heure.
- **Jamais retenus.** Une question, <kbd>Ajouté en 0.9.16</kbd> votre réponse à une
  question posée, et une erreur arrivent toujours immédiatement, même au-delà
  du plafond. Elles comptent quand même dans celui-ci.
- **Bloquée.** Une session est considérée comme bloquée quand elle est
  silencieuse depuis 15 minutes (ou la durée choisie par l’abonnement) alors
  qu’un turn ou une tâche de fond tourne encore. C’est signalé une fois par
  période de silence. Une session qui attend une réponse n’est pas bloquée :
  sa question a déjà été signalée.
- **Signal de vie.** Si l’agent en a demandé un, il reçoit un message à cet
  intervalle tant qu’un turn ou une tâche surveillés tourne, et aucun tant que
  tout est inactif. Cela indique à l’agent que sa surveillance fonctionne. Un
  signal de vie n’est pas retenu pour le récapitulatif et ne compte pas dans
  le plafond.

Les mêmes valeurs figurent dans
[Comment arrivent les événements](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#delivery) dans la
référence.

<a id="fewer-wakeups"></a>

### Moins de réveils <kbd>Ajouté en 0.9.16</kbd>

Un agent peut demander moins de réveils par abonnement. Une question et une
erreur arrivent toujours immédiatement ; tout le reste attend.

| Option | Ce qu’elle fait |
|---|---|
| **Récapitulatif** (`digest_minutes`, de 1 à 1440) | Les événements de l’abonnement arrivent en un seul message toutes les N minutes, le suivant au plus tôt N minutes après le précédent. |
| **Heures calmes** (`quiet_hours`, par exemple `{"from":"23:00","to":"06:00","tz":"Europe/Berlin"}`) | Une plage quotidienne dans un fuseau horaire, qui peut passer minuit et suit les changements d’heure. Ce qui se passe pendant cette plage arrive en un seul message à sa fin, marqué comme retenu pendant les heures calmes. Aucun signal de vie n’est envoyé pendant la plage. |
| **Sessions laissées de côté** (`exclude`, jusqu’à 50 ids de session) | Un abonnement à toutes les sessions les ignore, y compris pour « plus rien ne tourne » et pour le signal de vie. |

La nuit où l’on recule les horloges et où l’heure de fin revient deux fois, la
plage se termine la première fois et n’est pas reprise pendant l’heure
répétée ; la nuit où l’on avance les horloges et où l’heure de fin est
sautée, elle se termine au moment du saut. Une limite : une heure de début
située dans l’heure répétée démarre la plage au premier passage, et au second
passage, les minutes avant l’heure de début comptent comme hors de la plage.

**Pas d’écho.** Quand l’agent qui surveille envoie lui-même un prompt à une
session et attend la réponse terminée (avec `send`, `create_session` ou un
`wait` ultérieur), la réponse de ce turn ne le réveille pas une seconde fois.
Ses erreurs et ses questions le réveillent toujours.
<kbd>Ajouté en 0.9.28</kbd> Un prompt dont il n’a pas attendu la réponse lui apporte cette
réponse sous forme de [réponse tardive](#late-replies) au lieu d’un
`turn_end`. Avant 0.9.28, un tel prompt réveillait l’agent qui surveille avec
le `turn_end` du turn.

Les événements retenus survivent à un redémarrage du relais, et le plafond
horaire s’applique toujours en plus. Avec [`list_subscriptions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#list-subscriptions), l’agent voit combien d’événements chaque abonnement
retient et quand ils sont dus. Les détails se trouvent dans
[Moins de réveils](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#subscribe-options) dans la référence.

<a id="lifetime"></a>

## Durée d’un abonnement

Un abonnement prend fin quand :

- l’agent ou vous vous désabonnez ;
- la conversation de l’agent qui surveille est archivée ou supprimée ;
- une session surveillée est archivée ou supprimée. Un abonnement qui liste
  plusieurs sessions garde les autres, et prend fin avec la dernière ;
- c’était un abonnement *once* et il s’est déclenché (avec une expression
  régulière, à sa première correspondance) ;
- pour un relais associé, l’association est supprimée : les abonnements sur ce
  relais prennent fin immédiatement.

Les abonnements et les événements pas encore remis survivent à un redémarrage
du relais.

Une conversation peut avoir 20 abonnements à la fois.

<a id="paired"></a>

## Sessions sur un relais associé

Surveiller une session sur un relais associé demande la même chose que tout
appel `relay_tool` vers ce relais :

- le relais est [déverrouillé](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#locked)
  dans la conversation ;
- son niveau **Agents may** (Les agents peuvent) pour ce relais est au moins
  la lecture
  ([ce qu’autorise un relais associé](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#agents-may)) ;
- l’autre relais accepte les agents d’autres relais, avec **Accept prompts from other
  relays' agents** (Accepter les prompts des agents d’autres relais).

La carte est demandée ici, comme décrit plus haut. L’association n’a besoin
d’exister que dans un sens. Votre relais récupère les événements de l’autre
toutes les quelques secondes, et leurs lignes commencent par le nom de l’autre
relais :

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

Si l’autre relais ne répond pas pendant une minute, la liaison est considérée
comme perdue. L’autre relais conserve ce qui se passe : jusqu’à 500 événements
par abonnement, pendant 7 jours au plus. Quand il répond de nouveau, une seule
ligne marquée **replayed** les apporte, questions et erreurs en premier, entre
une ligne `link_lost` et une ligne `link_restored`. S’il s’est passé plus de
choses qu’il ne pouvait en garder, la dernière ligne indique combien ont été
perdues. Un abonnement que personne n’a récupéré pendant 7 jours prend fin
là-bas. <kbd>Ajouté en 0.9.16</kbd> Les événements rejoués respectent le récapitulatif et
les heures calmes de l’abonnement comme les autres ; la dernière ligne indique
alors combien d’entre eux arriveront plus tard.

<kbd>Ajouté en 0.9.16</kbd> Le récapitulatif et les heures calmes d’un abonnement à un
relais associé s’appliquent ici, là où se trouve l’agent qui surveille ;
l’autre relais est informé des sessions laissées de côté. Un relais associé
sous une ancienne version d’OAR ne connaît pas `exclude` : votre relais écarte
quand même les événements de ces sessions, mais ce relais les compte pour
« plus rien ne tourne », pour les blocages et dans la liste du signal de vie.

Un relais associé sous une ancienne version d’OAR répond qu’il a besoin d’une
mise à jour.

<a id="late-replies"></a>

## Réponses tardives <kbd>Ajouté en 0.9.28</kbd>

Un agent n’attend pas toujours la session à laquelle il envoie un prompt : il
peut envoyer avec `wait_seconds: 0`, ou son attente peut expirer avant que la
réponse soit là. La réponse n’est pas perdue. Le relais sur lequel tourne
l’agent la cherche de lui-même et la livre dans la conversation de l’agent
comme un événement du relais, `late_reply`, à la manière des événements d’une
session surveillée : elle démarre un nouveau turn quand l’agent est inactif,
est injectée dans le turn en cours quand le fournisseur le permet, et devient
le turn suivant sinon. Aucun abonnement n’est nécessaire.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **La réponse** est celle qu’un `wait` aurait renvoyée, jusqu’à 8 000
  caractères. Quand le turn de l’autre côté a été arrêté ou a échoué, la
  première ligne le dit au lieu de « its reply follows ».
- **Les accusés de réception ne réveillent personne.** Une réponse courte qui
  ne fait qu’accuser réception, comme `[ack] …` ou « Received. », arrive en une
  ligne avec le message d’événement du relais suivant de l’agent, et ne
  réveille personne.
- **Un seul saut.** La réponse tardive n’est pas un prompt : ce que l’agent y
  répond ne va nulle part, et le turn qu’elle démarre n’avertit aucun agent qui
  surveille. Pour répondre à l’autre session, l’agent envoie un nouveau prompt, et
  celui-ci compte pour le [garde-fou
  anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard) comme
  n’importe quel prompt.
- **À quelle vitesse.** Depuis une session de ce relais, elle arrive dès que ce
  turn se termine. Depuis un relais associé, en moins de 15 secondes tant que
  le prompt est récent, puis moins souvent, pendant 7 jours au plus. L’autre
  relais peut tourner dans n’importe quelle version.
- **Personne à qui la remettre.** Quand la conversation de l’agent a été archivée ou
  supprimée, une session de ce relais qui a répondu est informée une fois que
  sa réponse n’a atteint personne. Une conversation compactée transmet ses
  réponses tardives à la nouvelle.

Les règles et les délais exacts sont dans la
[référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#late-replies).

<a id="by-provider"></a>

## Par fournisseur

Les sessions qui peuvent être surveillées ne dépendent pas du fournisseur :
toute session du relais peut l’être. Ce qui diffère, c’est la session qui
surveille.

| Fournisseur de la session qui surveille | Peut s’abonner | Événement pendant un turn |
|---|---|---|
| Claude | oui | injecté dans le turn en cours pour le piloter |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | oui | injecté dans le turn en cours pour le piloter |
| GitHub Copilot, OpenAI | oui | injecté dans le turn en cours pour le piloter |
| Cursor | oui | devient le turn suivant |
| Grok | oui | devient le turn suivant |
| Claude Cloud | non : il n’a pas `relay_tool` | |
| OpenAI Image | non : il appelle l’API Images et ne fait tourner aucun agent | |

Quels fournisseurs reçoivent `relay_tool` est indiqué dans
[Outils d’agent](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29#by-provider).

> [!NOTE]
> **Sessions démarrées avant la mise à jour**
>
> Un worker de session construit ses outils au démarrage. Une conversation dont
> l’agent tournait déjà quand vous êtes passé à 0.9.10 n’a pas `subscribe`
> tant qu’elle n’a pas été redémarrée : [**Kill session**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#kill) (Tuer la session) sur une session inactive suffit.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/watching-sessions/">oar.sh/fr/docs/agents-together/watching-sessions/</a>. Les modifications faites ici sont écrasées.</sub>
