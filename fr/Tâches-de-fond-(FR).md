<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Background-tasks) · [Deutsch](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un agent peut laisser du travail tourner après avoir répondu : un serveur de
dev, un long build ou un subagent qui travaille de son côté. OAR appelle cela
une tâche de fond. Le panneau des tâches, au-dessus de la zone de saisie, liste
ces tâches, vous permet d’arrêter chacune d’elles et d’ouvrir la sortie d’une
commande, et le compte rendu de l’agent sur une tâche terminée arrive sous
forme de réponse à part entière.

<a id="what"></a>

## Ce qui compte comme tâche de fond

- **Une commande shell** que l’agent a laissée tourner, comme un serveur de dev
  ou un long build. <kbd>Ajouté en 0.9.12</kbd> Sur Grok, toute commande qui tourne plus de
  deux secondes.
- **Un subagent** qui travaille en arrière-plan. Les [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29) ont leur propre page ;
  ici, ce n’est qu’une ligne de plus dans le panneau.
- **Un moniteur** et, sur Claude, un workflow **Ultracode** (voir
  [Workflows Ultracode](#workflows)).

Quand l’agent a répondu et qu’il ne reste que de telles tâches, la
conversation n’exécute plus de turn, mais elle n’est pas inactive pour autant.
Les autres agents y voient l’état `background_only` (voir [Comment les autres agents la voient](#agents)).
Vous, vous le voyez au panneau des tâches, qui reste affiché tant qu’une tâche
tourne. La liste des conversations le montre par la couleur du titre : une session où tourne un turn ou du travail de fond garde son titre vert vif (voir [Ce que montre une ligne](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#row)).

<a id="panel"></a>

## Le panneau des tâches

Le panneau se trouve juste au-dessus du champ de message. <kbd>Ajouté en 0.9.42</kbd> Son
résumé est une puce dans la [rangée du libellé](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#controls) de la zone de saisie,
comme **2 finished**, et un appui sur la puce ouvre le panneau. Avant 0.9.42,
le panneau était replié sur une ligne au-dessus du champ de message, comme
**2 background tasks running** (2 tâches de fond en cours), avec
`· 1 finished` quand des [commandes terminées](#finished) étaient listées.
Le panneau est masqué quand il n’y
a rien à montrer, et la liste défile quand elle contient plus de lignes qu’il
n’en tient.

Chaque ligne affiche :

| Élément | Ce que c’est |
|---|---|
| Icône et badge de type | **Bash** pour une commande shell, **Subagent** (ou le type propre de l’agent, comme `Explore`) pour un subagent, **Workflow** (Flux de travail), **Monitor** |
| Description | Le nom que l’agent a donné à la tâche. Sur Claude et DeepSeek, la description d’un subagent ouvre son enregistrement. <kbd>Ajouté en 0.9.12</kbd> Celle d’une commande shell ou d’un moniteur ouvre sa [console](#console) |
| Ligne d’activité | L’appel d’outil que la tâche exécute en ce moment, sinon son résumé de progression |
| Modèle et tokens | Là où le fournisseur les communique |
| Étapes | <kbd>Ajouté en 0.9.12</kbd> Pour un subagent, le nombre d’appels d’outil qu’il a faits, comme `22 steps`, là où le fournisseur le communique |
| Puce de tests | <kbd>Ajouté en 0.9.12</kbd> `✓ 412 ✘ 2` quand la sortie d’une commande est une [exécution de tests](#test-runs) |
| Indication de silence | <kbd>Ajouté en 0.9.12</kbd> `no output for 12 min` quand une commande est [devenue silencieuse](#quiet). <kbd>Ajouté en 0.9.13</kbd> Pour une commande redirigée vers `tail`, son info-bulle dit pourquoi ([Commandes redirigées vers tail](#tail)) |
| Temps écoulé | Avance tant que le panneau est ouvert, sous la forme `42s`, `4m 20s` ou `1h 5m` |
| **Stop** (Arrêter) | Arrête cette seule tâche |

Une ligne en cours n’a pas d’étiquette d’état distincte : une tâche présente
dans le panneau tourne. Un subagent quitte le panneau quand il se termine ;
une commande shell ou un moniteur peut y rester une heure sous forme de
[ligne terminée](#finished). Après **Stop**, le bouton affiche
**Stopping…** (Arrêt en cours…) jusqu’à la prochaine mise à jour du panneau,
pendant 15 secondes au plus.

Sur Copilot, un shell n’a pas de bouton **Stop** quand la
runtime Copilot ne peut pas lister ses tâches de fond. Un tel shell, vous ne
pouvez y mettre fin qu’avec [**Kill session**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#kill) (Tuer la session) ; voir [Ce qui met fin à une tâche](#ends).

Les cartes d’aperçu se trouvent dans le même panneau, au-dessus des tâches.
Voir [Ce que vous voyez](https://github.com/oar-sh/oar/wiki/preview-%28FR%29#what-you-see).
Un aperçu garde le panneau ouvert après la fin de la tâche qui a démarré son
serveur.

<a id="console"></a>

## La console de tâche <kbd>Ajouté en 0.9.12</kbd>

Cliquez sur la description d’une commande shell ou d’un moniteur dans le
panneau, et sa console s’ouvre : la sortie de la commande, pour voir ce que
fait un build, un serveur de dev ou une exécution de tests sans le demander à
l’agent. Elle occupe tout l’écran sur un téléphone. <kbd>Ajouté en 0.9.13</kbd> Sur un
écran plus large, elle s’arrête au-dessus de la ligne de la tâche dans le
panneau, de sorte que la puce de tests, le chronomètre et le bouton **Stop**
de la ligne restent visibles et actifs à côté d’elle. Escape, **×**, un clic à
l’extérieur ou le bouton retour la ferment.

- **Les 2 000 dernières lignes** s’affichent à l’ouverture, et la nouvelle
  sortie suit en direct. Si vous avez remonté, vous restez où vous êtes, et
  **Jump to end ↓** (Aller à la fin) vous ramène en bas.
- **Load earlier** (Charger les précédentes), en haut, remonte dans tout le
  journal, jusqu’à 2 000 lignes à la fois, jusqu’à ce qu’environ 5 Mo soient
  chargés. Au-delà, le bouton affiche *older output not loaded* (sortie plus
  ancienne non chargée). <kbd>Ajouté en 0.9.13</kbd> L’en-tête de la console a le même
  bouton dès qu’il existe une sortie antérieure, pour qu’il reste à portée
  pendant que vous suivez la fin d’un long journal.
- **Les barres de progression** qui redessinent une ligne n’affichent que leur
  dernier état, et une ligne répétée plusieurs fois de suite s’affiche une
  seule fois avec `×N`.
- **Les couleurs restent**, si bien qu’un échec en rouge reste rouge.
  <kbd>Ajouté en 0.9.13</kbd> Le texte inversé échange ses couleurs, si bien que les badges
  RUN, PASS et FAIL de vitest s’affichent pleins. Les autres codes de contrôle
  sont supprimés, et une ligne est coupée à 4 000 caractères.
- **Les identifiants sont caviardés** : les tokens et clés aux formes
  habituelles, les en-têtes `Bearer` et `Basic`, un mot de passe dans une
  adresse et une valeur après un nom comme `API_TOKEN=` ou `password:`
  deviennent `[redacted]`. <kbd>Ajouté en 0.9.13</kbd> De même pour le mot de passe de
  `curl -u name:password`, les valeurs de `--password`, `--token` et
  `--secret`, `mysql -p…`, `docker login -p`, `sshpass -p`, `redis-cli -a`,
  une clé d’accès secrète AWS, un chemin de webhook Slack, les valeurs
  `?key=`, `&sig=` et `&token=` dans une adresse, et un en-tête
  `Authorization` avec n’importe quel schéma. Une référence comme
  `$API_TOKEN` ou `$(cat ~/.token)` est laissée telle quelle. Les lignes de
  tâche du panneau sont nettoyées de la même façon : la description, le
  résumé et la ligne d’activité d’une tâche.

L’en-tête indique le nom de la tâche, son type (**Shell** ou **Monitor**), sa
durée d’exécution et si elle est `running`, `completed`, `stopped` ou `failed, exit
code 1`, ou <kbd>Ajouté en 0.9.13</kbd> `waiting for its worker after the relay restart`
(voir [Après un redémarrage du relais](#restart)). Il porte aussi
l’[indication de silence](#quiet) et la [puce de tests](#test-runs), ainsi que
son propre bouton **Stop** tant que la tâche tourne.

Les agents de ce relais ou d’un autre peuvent lire la même sortie avec
[`read_task_output`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#read-task-output).
Ce que propose chaque fournisseur figure dans [Par fournisseur](#by-provider).

| La console affiche | Pourquoi |
|---|---|
| *No output yet. Lines appear as the task writes them.* (Pas encore de sortie. Les lignes apparaissent à mesure que la tâche les écrit.) | La tâche n’a encore rien écrit |
| *This task wrote no output.* (Cette tâche n’a écrit aucune sortie.) | Elle s’est terminée sans sortie |
| *This session did not report an output file for this task.* (Cette session n’a signalé aucun fichier de sortie pour cette tâche.) *Sessions started before the task console need a restart to show output.* (Les sessions démarrées avant la console de tâche doivent redémarrer pour afficher la sortie.) | Une session Claude, DeepSeek, Copilot ou Grok n’a indiqué aucun fichier pour la tâche : son agent a démarré avant la mise à jour vers 0.9.12, ou c’est un shell Copilot sans **Stop** |
| *Output is not available for this provider.* (La sortie n’est pas disponible pour ce fournisseur.) | Le fournisseur ne donne au relais aucune sortie pour cette tâche. <kbd>Ajouté en 0.9.13</kbd> L’info-bulle de la ligne dit la même chose |
| *Output is not available for this task.* (La sortie n’est pas disponible pour cette tâche.) | Le relais connaît la tâche mais n’a aucun fichier où lire sa sortie |
| *Sub-agents have no shell output; open the sub-agent view.* (Les subagents n’ont pas de sortie shell ; ouvrez la vue du subagent.) | La tâche est un subagent : son titre ouvre [son enregistrement](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29) |
| *Waiting for the worker to send the output…* (En attente de l’envoi de la sortie par le worker…) | La sortie vient du processus de l’agent, qui n’a pas encore répondu |
| *The session's worker is not connected, so the output cannot be read now.* (Le worker de la session n’est pas connecté ; la sortie ne peut pas être lue pour l’instant.) | Le processus de l’agent ne tourne pas |
| *This task's output is no longer available.* (La sortie de cette tâche n’est plus disponible.) | La tâche s’est terminée il y a plus d’une heure, ou elle a tourné avant la mise à jour vers 0.9.13 et le relais a redémarré depuis |

<a id="quiet"></a>

### Tâches silencieuses

Une commande shell ou un moniteur en cours qui n’a rien écrit depuis une
minute ou plus l’indique sur sa ligne et dans l’en-tête de sa console :
`no output for 12 min`. À partir de la valeur de [**Settings → General → Mark a background task as quiet after**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général → Marquer une tâche de fond comme silencieuse après),
l’indication devient ambre. C’est 10 minutes par défaut, de 1 à 120 minutes,
et cela s’applique à tous les navigateurs du relais.

Silencieuse ne veut pas dire bloquée : certaines étapes n’affichent rien
pendant longtemps. Ouvrez la console pour voir les dernières lignes, puis
attendez, augmentez le réglage ou arrêtez la tâche avec **Stop**. Le relais
examine la sortie toutes les 10 secondes, l’indication peut donc avoir
jusqu’à ce retard.

<a id="tail"></a>

### Commandes redirigées vers tail <kbd>Ajouté en 0.9.13</kbd>

Une commande redirigée vers `tail`, comme `npm test 2>&1 | tail -40`, n’écrit
rien avant de se terminer : `tail` retient les dernières lignes jusque-là. Sa
console aurait l’air bloquée. Quand la ligne de commande de la tâche montre un
tel pipe, la console marque l’endroit où la sortie s’arrête, jusqu’à ce que
d’autres sorties arrivent ou que la tâche se termine :

```text
Output stops here: this command pipes into tail, so the rest arrives when it ends.
Logging to a file instead (> run.log 2>&1) and following that file shows it live.
```

L’indication `no output for N min` de la ligne dit la même chose au survol.
`tail -f` et `head` transmettent les lignes au fur et à mesure et ne sont pas
marqués. Pour suivre une exécution en direct, demandez à l’agent d’écrire dans
un fichier (`> run.log 2>&1`) et suivez ce fichier.

Claude, DeepSeek, Copilot et Grok communiquent pour cela la ligne de commande d’une tâche shell. Le
relais y caviarde les identifiants, comme dans la sortie, et en garde les
2 000 premiers caractères. Une session dont l’agent a démarré avant la mise à
jour vers 0.9.13 n’en communique aucune.

<a id="test-runs"></a>

### Exécutions de tests

Quand la sortie d’une commande ressemble à une exécution de tests de vitest,
Playwright, node:test, jest, pytest ou turbo (y compris lancée via pnpm), sa
ligne et l’en-tête de sa console affichent une puce avec les décomptes :
`✓ 412 ✘ 2` en rouge quand des tests ont échoué, ou `✓ 38` quand aucun n’a
échoué. Survolez la puce pour voir le lanceur et les nombres de tests réussis,
échoués et ignorés. Les décomptes suivent l’exécution pendant qu’elle avance.
<kbd>Ajouté en 0.9.13</kbd> Une exécution en cours est comptée sur tout son journal, quelle
que soit sa longueur, lu au fur et à mesure qu’il grandit, si bien que la puce
garde chaque test même quand la sortie dépasse ce que la console affiche. Dès
que le lanceur affiche son résumé final, c’est lui qui fait foi.

Dans la console, la puce et le bouton **first failure** (premier échec) à
côté, affiché quand des tests ont échoué, sautent au premier test en échec
dans la sortie chargée. S’il se trouve dans une sortie plus ancienne, la
console le dit ; **Load earlier** le fait apparaître.

<a id="finished"></a>

### Commandes terminées

Une commande shell ou un moniteur dont le relais lit la sortie dans un fichier
reste dans le panneau pendant une heure après sa fin, sous forme de ligne
estompée : `✓` quand la commande s’est terminée normalement, `✘` quand elle a
échoué, `■` quand elle a été arrêtée, <kbd>Ajouté en 0.9.13</kbd> `?` quand le
relais ne peut pas savoir comment elle s’est terminée ([Après un redémarrage du relais](#restart)), avec sa durée d’exécution et sa puce
de tests. Sa console s’ouvre toujours, si bien que vous pouvez lire pourquoi
une exécution a échoué après que l’agent est passé à autre chose. **×** masque
la ligne jusqu’à ce que vous rechargiez la page. Au plus 20 lignes de ce type
sont conservées par conversation. <kbd>Ajouté en 0.9.13</kbd> Elles survivent à un
redémarrage du relais (voir [Après un redémarrage du relais](#restart)).

<a id="finish"></a>

## Quand une tâche se termine

Quand une tâche se termine, elle quitte le panneau, ou bien une commande reste
sous forme de [ligne terminée](#finished). L’agent est réveillé, examine le
résultat et répond. Cette réponse est une **réponse de suite** : elle ne
répond pas à un de vos messages, et son en-tête porte un badge
**background continuation** (suite en arrière-plan). Vous pouvez la lire comme
n’importe quelle autre réponse.

Pour les notifications, une suite est une réponse comme une autre : un
appareil qui vous notifie à la fin d’un turn le fait donc ici aussi, avec
[**Turn completed**](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events) (Turn terminé) dans
**Settings → Notifications** (Réglages → Notifications). Un agent qui surveille
la session reçoit à la place un événement `task_finished` ou `task_failed`
(voir [Comment les autres agents la voient](#agents)).

Si un redémarrage du relais survient entre la fin d’une tâche et sa suite, la
suite est abandonnée, pas relancée. Voir
[Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29).

<a id="workflows"></a>

## Workflows Ultracode

Les workflows Ultracode sont une fonctionnalité de Claude. Le panneau en
affiche un sous forme de ligne **Workflow** avec un chevron. Ouvrez le chevron
pour voir l’arbre de progression.

- **Les phases** sont des en-têtes, et les agents du workflow se rangent
  dessous.
- **Chaque agent** affiche une icône d’état (`○` en file, `◐` en cours, `✓`
  terminé, `✗` échoué ou tué), son libellé et une ligne avec le modèle, les
  tokens, le nombre d’appels d’outil, la durée et, après une nouvelle
  tentative, `attempt 2`. Un agent en cours ajoute l’outil qu’il utilise.
- **Les lignes de journal**, les cinq dernières, se trouvent au-dessus des
  phases.
- Un arbre de plus de 100 agents se termine par **+N more agents** (+N autres agents).

L’arbre est ouvert pendant que le workflow tourne et replié une fois qu’il
s’est achevé. Un choix que vous faites avec le chevron est conservé tant que la
ligne reste dans le panneau. Pendant que le workflow tourne, l’arbre peut ne
pas avoir de titres de phase ni de lignes de journal ; l’arbre final les
contient.

Quand le workflow se termine, la réponse qui le résume garde une carte repliée
dans le fil de la conversation :

```text
🧩 Finished background task — review-shared-modules · 20 agents · 1.2M tok · 28m
```

Ouvrez-la pour voir l’arbre final. Les champs inconnus sont omis, et un
workflow qui ne s’est pas terminé normalement indique comment entre
parenthèses, comme dans `Finished background task (failed)`, ou
`(unconfirmed)` quand le résultat n’est jamais arrivé. La carte est enregistrée
avec la réponse et reste après un rechargement.

<a id="timeout"></a>

## Background task timeout (Délai des tâches de fond)

[**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général → Délai des tâches de fond)
définit combien de temps les tâches de fond peuvent, à elles seules, garder
une session active après sa réponse. C’est un curseur de 0 à 10 heures par
pas de 5 minutes. La valeur par défaut est de 4 heures. 0 signifie aucune
limite : les tâches tournent alors jusqu’à ce qu’elles se terminent ou que
vous les arrêtiez.

Quand le temps est écoulé, le relais arrête les tâches, et l’agent en rend
compte dans une réponse de suite, comme pour toute tâche qui se termine. Sur Claude et DeepSeek, le chronomètre ne
compte que tant que rien d’autre que des tâches ne maintient la session
active, et repart de zéro chaque fois qu’un turn tourne entre-temps. Sur
Copilot, chaque tâche a son propre chronomètre, qui démarre avec
elle. La place de ce délai parmi les autres minuteries est décrite dans
[Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).

| Fournisseur | Quand le temps est écoulé |
|---|---|
| Claude, DeepSeek | Toutes les tâches actives sont arrêtées. Si l’une d’elles est encore listée une minute plus tard, le relais la retire de sa liste et laisse la session se terminer |
| GitHub Copilot et OpenAI | Le relais annule chaque tâche qui a dépassé le délai. Une tâche dont la runtime refuse plusieurs fois l’annulation est retirée du panneau. Un shell sans bouton **Stop** ne peut pas être annulé : le relais cesse de l’attendre, et 0 compte alors comme 30 minutes |
| Claude Cloud | Le réglage décide seulement combien de temps le turn attend le travail, 60 minutes s’il vaut 0. Ensuite, le turn se termine avec une note invitant à envoyer un message pour savoir comment cela s’est passé |

<a id="ends"></a>

## Ce qui met fin à une tâche

| Ce que vous faites | Ce qui arrive aux tâches |
|---|---|
| **Stop** sur la réponse en cours | La réponse se termine. Sur Copilot, les tâches qu’elle a lancées continuent normalement de tourner, chacune avec son propre **Stop** ; si la runtime ne peut pas interrompre la réponse seule, le Stop annule aussi les agents en arrière-plan. Sur Claude et DeepSeek, le relais interrompt la réponse et le processus de l’agent poursuit ses tâches ; ce n’est que si l’interruption échoue que le relais met fin au processus, et aux tâches avec lui |
| **Stop** sur une ligne | Cette tâche se termine |
| [Archiver ou supprimer](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive) la conversation | Refusé tant que des tâches tournent, avec un avis. Arrêtez d’abord les tâches dans le panneau, ou utilisez **Kill session** pour une tâche sans bouton **Stop** |
| **Kill session** | Arrête le worker de la session et, avec lui, toutes ses tâches. Le panneau se vide. Le message suivant redémarre l’agent |
| Le délai | Voir [plus haut](#timeout) |
| Un redémarrage du relais | Rien, tant que le worker continue de tourner. Voir [plus bas](#restart) |

<a id="restart"></a>

### Après un redémarrage du relais <kbd>Ajouté en 0.9.11</kbd>

Un worker qui continue de tourner pendant un redémarrage du relais garde ses
tâches, et le relais les lui redemande au prochain signal de vie du worker.
Elles reviennent dans le panneau avec leur heure de début d’origine, si bien
que la session apparaît toujours au travail : **Suspend host** (Mettre l’hôte
en veille) les attend, et une session qui surveille ne reçoit pas `all_idle`.
Une tâche qui s’est terminée pendant l’absence du relais signale quand même sa
fin.

Une session dont le worker a été démarré avant la mise à jour vers 0.9.11 ne
sait pas encore répondre à cette demande. Elle affiche une seule ligne,
*background work, details not reported since the relay restarted (Kill session in its ︙ menu ends it)* (travail de fond, détails non transmis depuis le redémarrage du relais ; Kill session dans son menu ︙ y met fin),
jusqu’à ce qu’elle signale un changement. Pendant les 45 premières secondes
après le démarrage du relais, une mise en veille attend aussi les sessions qui
n’ont pas encore répondu.

<kbd>Ajouté en 0.9.12</kbd> Les consoles des tâches qui reviennent s’ouvrent de nouveau,
avec tout le journal, et une indication de silence réapparaît dès que le
relais a examiné la sortie.

<kbd>Ajouté en 0.9.13</kbd> Le relais garde les lignes de console dans sa base de données,
si bien que les consoles survivent aussi au redémarrage :

- Les [lignes terminées](#finished) reviennent avec leur ✓ ou leur ✘ pour le
  reste de leur heure.
- La console d’une commande en cours lit sa sortie tout de suite, avant que
  son worker ait répondu. Tant que le worker n’a pas confirmé que la commande
  tourne encore, la console indique qu’elle attend son worker et n’a pas de
  bouton **Stop**.
- Une commande dont le worker n’est pas revenu (il est tombé avec le relais,
  par exemple lors d’un redémarrage de la machine) est marquée terminée après
  environ une minute et demie, et jamais de nouveau comme en cours. Le relais ne peut
  pas savoir comment elle s’est terminée, si bien que sa ligne affiche un `?`
  neutre au lieu de ✓ ou ✘, avec le titre *ended, result unknown* (terminée, résultat inconnu). Sa sortie reste lisible
  pour le reste de l’heure.

Les commandes qui ont tourné avant la mise à jour vers 0.9.13 n’ont pas de
ligne enregistrée ; elles reviennent quand leur worker répond, comme ci-dessus.

Sous le service Linux, un redémarrage arrête les workers, et leurs tâches avec
eux ; voir [Ce qu’un redémarrage conserve](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#survives).

<a id="agents"></a>

## Comment les autres agents la voient

[`list_sessions` et `read_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#list-sessions)
donnent à chaque session un `state` : `running_turn`, `background_only`
(l’agent a répondu, du travail de fond tourne encore) ou `idle`. Ils listent
aussi ses `tasks`, les agents en arrière-plan et les tâches shell, avec le
moment où chacune a démarré, celui où elle a fait quelque chose pour la
dernière fois, la façon dont elle s’est terminée et le code de sortie quand il
est connu. Une session qui n’a que des tâches de fond n’apparaît donc pas
comme inactive.
<kbd>Ajouté en 0.9.12</kbd> Sur Copilot, une tâche terminée signale
`completed`, `failed` ou `stopped`, un shell son code de sortie, et un subagent
son résultat (ou son erreur) comme résumé ; auparavant, ces tâches se
terminaient en `unknown`.

Un agent qui [surveille la session](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29)
peut être réveillé par les
[événements](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#events) `task_finished` et
`task_failed`, chacun avec la description, le résultat et le résumé de la
tâche. Une tâche qui a été arrêtée, ou qui s’est terminée avec un code non
nul, compte comme échouée. Il peut aussi demander `task_started`.
<kbd>Ajouté en 0.9.13</kbd> Par défaut, un agent qui surveille est informé d’un subagent
qui s’est terminé et de toute tâche qui a échoué, mais pas d’une commande
shell ou d’un moniteur qui s’est bien terminé ; il doit nommer
`task_finished` pour les recevoir.

<kbd>Ajouté en 0.9.12</kbd> `read_session` donne aussi pour chaque tâche son `taskId`, si
elle a une sortie à lire et, pour une commande, sa durée de silence et ses
décomptes de tests.
<kbd>Ajouté en 0.9.13</kbd> Il donne aussi la ligne de commande d’une tâche shell, quand le
fournisseur la communique. La description, le résumé, le dernier appel d’outil
et la ligne de commande d’une tâche ont leurs identifiants caviardés, comme
dans la console.
[`read_task_output`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#read-task-output)
lit ensuite la fin de cette sortie, nettoyée comme celle de la console.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | Panneau des tâches et **Stop** par tâche | Console <kbd>Ajouté en 0.9.12</kbd> |
|---|---|---|
| Claude | Oui : commandes shell, subagents, moniteurs et workflows Ultracode | Le fichier que la CLI Claude écrit pour la commande. Tant que ce fichier n’est pas connu, les 8 derniers Ko, relus toutes les 3 secondes |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude, sans les workflows Ultracode : DeepSeek n’a pas d’effort Ultracode | Comme Claude |
| GitHub Copilot et OpenAI | Oui : agents en arrière-plan et shells. Certains shells n’ont pas de **Stop** | Le journal propre d’un shell détaché. Pour un autre shell, sa sortie récente telle que la runtime la communique, copiée à chaque changement ; l’en-tête indique *output mirrored from the runtime's recent window* (sortie reprise de la fenêtre récente du runtime). Un shell sans **Stop** n’a pas de sortie à afficher |
| Claude Cloud | Pas de panneau. Le turn reste ouvert pendant la durée de **Background task timeout** tant que le travail tourne, et le résultat arrive sous forme de réponse de suite | |
| Cursor | Pas de panneau | |
| Grok | <kbd>Ajouté en 0.9.12</kbd> Oui : chaque terminal que l’agent ouvre et qui tourne plus de deux secondes, sous forme de ligne **Bash** avec **Stop**. Il quitte le panneau quand l’agent en a fini avec le terminal ou que la commande se termine | La sortie du terminal, conservée depuis son premier octet, jusqu’à 50 Mo |
| OpenAI Image | Ne s’applique pas | |

L’arbre Ultracode et la carte **Finished background task** (Tâche de fond
terminée) n’existent que sur Claude. Le tableau complet des capacités se
trouve dans [Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#matrix).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/background-tasks/">oar.sh/fr/docs/conversation/background-tasks/</a>. Les modifications faites ici sont écrasées.</sub>
