<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming) · [Deutsch](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Chaque conversation a son propre agent, qui tourne dans un processus en
arrière-plan sur la machine du relais. La conversation elle-même, son
historique, sa queue et son brouillon, vit dans le relais. Cette page explique
comment les deux s’articulent, pour que vous sachiez ce que vous coûte un
**Kill session** (Tuer la session), un redémarrage du relais ou un redémarrage
de la machine, et ce qui revient tout seul.

En bref : rien de ce que vous avez écrit n’est perdu. Le message suivant envoyé
à une conversation redémarre son agent s’il ne tourne pas, et l’agent poursuit
la session du fournisseur, pas une session vierge.

<a id="worker"></a>

## Le processus d’agent d’une conversation

OAR appelle ce processus le worker de session. Vous ne le démarrez pas. Le
relais le démarre quand une conversation en a besoin, en général avec votre
premier message, et le worker se reconnecte au relais pour recevoir les
messages et transmettre la réponse. Sous Linux et macOS avec `tmux` installé,
les workers tournent dans des sessions tmux détachées ; sans tmux, ils tournent
comme de simples processus en arrière-plan. Chaque worker écrit sa sortie dans
son propre [fichier journal](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs),
`worker-<session>.log`.

<kbd>Ajouté en 0.9.11</kbd> Les workers tournent sur le Node.js du relais lui-même, par son
chemin complet, sur toutes les plateformes. Ils démarrent donc même quand le
`PATH` du relais ne contient pas de `node`, comme pour un relais démarré par la
tâche de démarrage de Windows avant que quiconque ne se soit connecté.
`COPILOT_WEB_RELAY_NODE` en définit un autre ([Variables d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#relay)). Quand le
`PATH` d’un worker ne contient pas de `node`, ce dossier Node.js est ajouté à la
fin, pour que les CLI et les commandes qu’un worker démarre en trouvent un eux
aussi.

Si le worker ne peut pas être démarré, la conversation affiche une note :

```text
The worker for this conversation could not be started (2 tries). Cause: <reason>. Your message stays queued; the relay tries again every 1 minute until 14:20 UTC.
```

Le relais réessaie toutes les minutes pendant 10 minutes. Ensuite, la note
indique qu’il a cessé d’essayer et affiche un bouton **Retry** (Réessayer).
Votre message reste en file pendant tout ce temps, et il est remis dès qu’un
worker démarre. Sous Windows, un lancement qui échoue ou ne rend jamais la main
échoue immédiatement et nomme le programme, et le journal du relais nomme la
commande et le `PATH` avec lequel elle a été lancée.

<a id="idle"></a>

### Arrêt automatique

Une conversation Claude ou DeepSeek, et une conversation GitHub Copilot ou
OpenAI, libèrent leur mémoire quand il ne se passe rien.
Après 10 minutes sans activité, le programme de l’agent se termine, et le
message suivant le redémarre et poursuit la même session du fournisseur. Le
processus worker reste et garde sa liaison avec le relais. L’app n’a pas de
réglage pour ces 10 minutes.

L’agent n’est pas arrêté tant que l’une de ces choses est en cours :

- un turn tourne ou est en file pour lui,
- une [carte de question ou de permission](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) attend votre réponse,
- une tâche de fond tourne, ou la suite d’une tâche qui vient de se terminer
  est encore attendue.

Les tâches de fond seules ne peuvent le maintenir ouvert que jusqu’au [**Background task
timeout**](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#timeout) (Délai des tâches de fond) dans **Settings → General** (Réglages → Général) (4 heures par défaut ; 0 signifie sans limite).

<kbd>Ajouté en 0.9.17</kbd> Une conversation DeepSeek redémarre aussi le programme de son
agent quand vous changez son modèle ou son effort de raisonnement, car Claude
Code ne lit les deux qu’au démarrage. Le redémarrage a lieu avant le turn
suivant, quand rien ne tourne dans le programme, et poursuit la même session.
Tant que du travail de fond y tourne encore, le turn s’exécute dans le
programme tel qu’il est : un nouveau modèle y est basculé, un nouvel effort
attend le redémarrage.

Les autres fournisseurs n’ont pas cet arrêt sur inactivité. Un worker Claude
Cloud, Cursor ou Grok continue de tourner jusqu’à ce que vous tuiez la
session, archiviez la conversation ou que la machine s’arrête. Un worker
Cursor inutilisé depuis 30 minutes ferme son handle d’agent et rouvre le même
agent Cursor au message suivant.

<a id="idle-stop"></a>

### Arrêter les workers inactifs <kbd>Ajouté en 0.9.48</kbd>

**Settings → General → Stop idle session workers after** (Réglages → Général →
Arrêter les workers des sessions inactives après ; 1 à 24 heures, **Never**
par défaut) arrête le worker entier d’une session inactive depuis ce temps,
chez tous les fournisseurs, pour libérer sa mémoire. La session reste dans la
liste avec sa conversation ; son message suivant démarre un nouveau worker
sur la même session du fournisseur, avec un démarrage à froid.

Ces sessions ne sont jamais arrêtées ainsi :

- une session avec **Keep awake** (Garder éveillée) activé dans ses réglages
  🧠 (il reste activé quand la session est compactée ; un agent le pose avec
  [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#update-session)
  `keepAwake`),
- une session qui surveille d’autres sessions (un abonnement aux événements
  du relais),
- une session à laquelle une planification du relais envoie des prompts.

Un **☀** à côté d’une session dans la liste en signale une ; son infobulle
dit laquelle. Chaque arrêt déclenche l’événement du relais
`session_idle_stopped`, sur lequel le [déclencheur par événement d’un
pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#running) peut démarrer et que reçoit un abonnement
qui le nomme. Les minuteurs qu’une session a posés dans Claude Code lui-même
(CronCreate, ScheduleWakeup) prennent fin avec son worker ; les planifications
du relais restent.

<a id="kill"></a>

### Kill session

**Kill session** dans le menu `︙` de la conversation, ou dans le menu de sa
ligne dans la liste, arrête le worker et les processus qu’il a démarrés.
Utilisez-le quand une conversation est bloquée, quand l’agent ne réagit pas à [**Stop**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stop) (Arrêter), ou quand vous
voulez que l’agent reparte de zéro pour prendre en compte de nouveaux outils
ou réglages, par exemple après avoir activé les [sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#setup).

Une confirmation s’ouvre d’abord :

```text
Kill the session for <title>?
This stops the current worker and any active turn will need a manual retry or a new message.
```

Ensuite, une courte notification indique **Session killed.** (Session tuée.)
Si aucun processus actif n’a été trouvé, elle indique à la place *Session state
cleared; no live worker process was found.* Si un processus survit à la
tentative, une alerte indique *Failed to kill session* (Impossible de tuer la
session) et rien n’est effacé.

Un turn qui tournait se termine par une note dans la conversation : *This session was
killed from the relay UI before the turn completed.* Renvoyez le message, ou
écrivez-en un nouveau. La conversation, son historique et ses messages en file
restent. Le message suivant démarre un nouveau worker, et la session du
fournisseur est reprise.

Archiver une conversation arrête aussi son worker. Voir
[La liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive).

<a id="offline"></a>

### Quand l’agent est injoignable

Quand aucun worker ne s’est manifesté depuis 10 secondes, une bannière apparaît
au-dessus de la conversation et la ligne d’état de la barre latérale indique
**CLI offline** (CLI hors ligne). <kbd>Ajouté en 0.9.22</kbd> Tant que la connexion d’un
worker au relais est ouverte, le relais attend plutôt 45 secondes, car un worker
inactif ne se manifeste que toutes les 30 secondes ; voir
[Un relais inactif](#idle-relay) :

```text
⚠️ CLI is offline — messages will queue until it reconnects
```

La bannière appartient au relais, pas à une conversation, et elle peut être
normale sur un relais resté inactif. Les messages que vous envoyez sont
conservés. Envoyez-en un : le relais démarre le worker de la conversation et la
bannière disparaît dès qu’il se connecte. Si elle reste, regardez
`worker-<session>.log` dans le dossier de journaux du relais ; voir
[Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29) pour savoir où il se trouve.

Un worker qui a perdu sa connexion, par exemple pendant un redémarrage du
relais, continue d’essayer de se reconnecter, en attendant jusqu’à 8 secondes
entre deux tentatives. <kbd>Ajouté en 0.9.13</kbd>
Il abandonne aussi une connexion qui n’a pas abouti en 15 secondes, et
n’attend pas qu’un relais en train de s’arrêter ferme la liaison : un
redémarrage qui se bloque ne le laisse donc plus sans tentative suivante.
Chaque tentative échouée écrit une ligne `worker ws disconnected` avec la raison
dans son `worker-<session>.log` : les trois premières, puis au plus une par minute. <kbd>Ajouté en 0.9.11</kbd>
Par sécurité, le relais remplace un worker resté sans connexion pendant 60
secondes alors qu’un message l’attend : il arrête l’ancien processus et en
démarre un nouveau, qui prend le message. Il ne le fait jamais pendant qu’un
turn ou du travail de fond de cette session tourne, et il écrit une ligne
`WORKER DETACHED` dans le journal quand il le fait.

<a id="idle-relay"></a>

### Un relais inactif <kbd>Ajouté en 0.9.22</kbd>

Un relais inactif et ses workers se réveillent bien moins souvent qu’avant. Le
relais ne vérifie plus sa queue deux fois par seconde : un message qui devient
distribuable réveille aussitôt la distribution, par des triggers sur la table
de la queue. Une nouvelle tentative ou une mise en attente pour limite
d’utilisation reçoit un minuteur pour le moment où elle prend fin, et une
vérification toutes les 10 secondes reste en filet de sécurité. La
distribution se réveille aussi quand le relais reprend, qu’un redémarrage en
file est annulé, qu’un tunnel se connecte, que le délai de grâce d’un kill est
écoulé ou qu’un remplacement de worker est terminé. Chaque worker a un seul keepalive, toutes les 30 secondes tant qu’il
est inactif, au lieu de deux minuteurs toutes les 10 secondes, et le relais
considère un worker silencieux comme parti après 90 secondes au lieu de 30. Les
workers et relais de versions plus anciennes continuent de fonctionner avec les
nouveaux ; un worker émet un signal de vie toutes les 10 secondes sur un relais
qui ne propose pas le rythme plus lent. Quand les triggers ne peuvent pas être
installés, le journal indique
`[queue-wake] queue wake triggers not installed, the queue is polled instead: …`
et le relais vérifie la queue deux fois par seconde, comme avant.

<a id="restart"></a>

## Redémarrer le relais

Redémarrez le relais pour charger une nouvelle version, un fichier de config
modifié ou une CLI de fournisseur fraîchement installée. Choisissez
[**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#restart) (Redémarrer le relais web) dans le menu `︙` de la conversation, ou lancez [`oar restart`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#restart) sur la machine du relais. [`oar update`](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#cli) et le
[bouton **Update**](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#web) (Mettre à jour) dans **Settings → General** le redémarrent pour vous après une
installation.

<a id="preview"></a>

### Ce que le redémarrage attendrait <kbd>Ajouté en 0.9.13</kbd>

**🌄 Restart web relay** montre d’abord ce qu’un redémarrage attendrait et ce
qu’il laisserait tourner :

- les sessions avec un turn en cours, chacune avec son titre ;
- combien de messages il retiendrait jusque-là ;
- les sessions avec des tâches de fond (commandes, moniteurs, subagents),
  chacune marquée comme continuant de tourner ou comme *may stop* (peut
  s’arrêter). Une tâche que le relais a gardée d’un redémarrage précédent, et
  que son worker n’a pas encore confirmée, est listée comme pas encore
  confirmée.

Quand un turn tourne, la fenêtre propose **🌄 Restart when idle** (Redémarrer
une fois inactif), qui met le redémarrage en file, et **Restart now**
(Redémarrer maintenant), qui n’attend pas. Quand rien ne tourne, le bouton est
**🌄 Restart web relay** et le relais redémarre aussitôt.

<a id="queued"></a>

### Le redémarrage attend les turns en cours

Le redémarrage n’interrompt pas un turn. **Restart when idle** le met en file,
et chaque page sur chaque appareil connecté affiche une bannière :

```text
🌄 Relay restart queued — waiting for 2 sessions · waited 4 min of 30 min
Waiting for: Review: server/, Build docs (2 turns)
New messages are held until the restart: 3 messages waiting.
```

Les noms de session sont des liens qui ouvrent la conversation. Une ligne **Background
tasks:** (Tâches de fond :) suit quand des sessions ont du travail de fond,
avec pour chacune l’indication qu’elle continue de tourner ou non. La bannière
a deux boutons :

- **Restart now** demande d’abord confirmation, nomme les sessions qu’il
  n’attend pas, puis redémarre. Leurs workers continuent de tourner et se
  manifestent auprès du relais redémarré ; la sortie en direct de leurs turns
  est en pause pendant l’absence du relais, et un turn dont la réponse
  n’arrive pas doit être renvoyé. <kbd>Ajouté en 0.9.20</kbd> Sous le service Linux, cela
  vaut aussi. Là où le relais n’a pas pu démarrer ses workers en dehors du
  service, ils peuvent s’arrêter avec lui, et la fenêtre le signale.
- **Cancel restart** (Annuler le redémarrage) retire le redémarrage. Les
  messages retenus partent aussitôt.

Seuls les turns en cours retiennent le redémarrage. Tant qu’il est en file, les
messages que vous envoyez attendent dans la queue et ne sont remis à aucun
agent, pour qu’un relais occupé ne puisse pas repousser le redémarrage encore et
encore. Ils s’exécutent après le redémarrage. Un turn dont l’agent est devenu
silencieux est abandonné après la [fenêtre
d’inactivité](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck) du relais, 10 minutes par défaut
(`processingTimeoutMs`), et ne le retient alors plus.

<a id="max-wait"></a>

#### Quand l’attente est longue <kbd>Ajouté en 0.9.13</kbd>

Un redémarrage en file attend au plus [**Ask after a queued relay restart has
waited**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays) (Demander quand un redémarrage du relais en file a attendu) dans **Settings → Relays** (Réglages → Relais) : 30
minutes par défaut ; 5, 10, 15 ou 30 minutes, 1, 2 ou 4 heures, ou *No limit*
(Sans limite). La bannière se transforme alors en question :

```text
🌄 The relay restart has waited 30 min for 2 sessions — restart now, keep waiting or cancel?
```

Elle propose **Restart now**, **Keep waiting (30 min)** (Continuer d’attendre,
30 min) et **Cancel restart**. **Keep waiting** attend une nouvelle période
complète, comptée à partir de ce moment, et redemande. Les appareils qui ont
les [notifications](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events) activées en reçoivent
aussi une, intitulée *Relay restart waiting* (Redémarrage du relais en attente).

Le relais ne redémarre jamais tout seul pendant que des turns tournent, question
ou non, et il redémarre quand même dès que le dernier se termine. Avec *No limit*,
un redémarrage en file, et les messages qu’il retient, attendent que les turns
en cours se terminent ou que vous décidiez. Un réglage modifié s’applique à un
redémarrage déjà en file.

Quand rien ne tourne, la bannière indique *Relay restarting now…* et le relais
est de retour en quelques instants. Un appareil ouvert peut montrer une brève
coupure de connexion et, jusqu’à ce que le premier worker se soit manifesté,
la bannière *CLI is offline*.

`oar restart` se comporte de la même façon : il met le redémarrage en file, si
bien que la bannière et la question après l’attente maximale s’appliquent
aussi. Il attend jusqu’à une minute, puis indique que le relais est encore
occupé et qu’il redémarrera de lui-même quand ses turns seront terminés.
`oar stop` attend jusqu’à 30 secondes de la même façon. Avec `--now`, aucun des
deux n’attend, comme **Restart now**.

<kbd>Ajouté en 0.9.20</kbd> Cela vaut aussi sous le service systemd
([`oar service install`](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux-control)).
Une fois les turns terminés, le relais confie le redémarrage à systemd, qui
redémarre tout le service avec le code présent sur le disque. Là,
`oar restart --now` et `oar stop --now` passent aussitôt par systemd, et les
deux font de même quand le relais ne répond pas : un turn en cours se termine
alors, et il est traité comme décrit [plus bas](#crash). Avant 0.9.20,
`oar restart` et `oar stop` agissaient toujours aussitôt sous le service.

<kbd>Ajouté en 0.9.11</kbd> N’importe quel navigateur connecté peut mettre le redémarrage en
file ou l’annuler ; il lui faut une connexion et rien d’autre. Si le relais
refuse, la page affiche sa raison. Depuis un terminal sur l’hôte, `oar restart`
fonctionne toujours.

<kbd>Ajouté en 0.9.13</kbd> Un agent à qui vous demandez de redémarrer le relais met le
redémarrage en file de la même façon, et il apprend ce que le redémarrage
attend, quels messages il retient et quelles tâches de fond continuent de
tourner, pour pouvoir vous le dire. Les agents ont pour consigne de ne jamais
sauter l’attente : redémarrer sans elle, c’est **Restart now**, et c’est votre
décision. <kbd>Ajouté en 0.9.27</kbd> Le relais les y tient : un [token
d’agent](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens) peut mettre un redémarrage en file avec une raison, que
le journal enregistre avec la session qui l’a demandé, et l’annuler ; un redémarrage immédiat et
un simple arrêt reçoivent la réponse `403 AUTH_PERSON_REQUIRED`.

<a id="survives"></a>

### Ce qu’un redémarrage conserve et ce qu’il perd

**Conservé :**

- Les conversations et leur historique
- Les messages en file, y compris ceux qui ont attendu le redémarrage
- Les [brouillons de la zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#drafts) et les pièces jointes
- <kbd>Ajouté en 0.9.11</kbd> Les [aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#restart), vérifiés à nouveau au démarrage
- <kbd>Ajouté en 0.9.11</kbd> Les [tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#restart) des workers qui continuent de tourner
- <kbd>Ajouté en 0.9.13</kbd> Les [consoles de tâche](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#restart) : les lignes terminées pour le reste de leur heure, et la sortie des commandes en cours
- Les abonnements que les agents ont mis en place pour [surveiller d’autres sessions](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29)
- L’approbation qu’un agent a obtenue pour démarrer des sessions
- Une [pause à la limite d’utilisation](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29)
- Les sessions de fournisseur des conversations

**Perdu :**

- Un [**Suspend host**](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29) (Mettre l’hôte en veille) en file (Windows), que le relais abandonne en le signalant
- Les tâches de fond des workers que le redémarrage a arrêtés (sous le service Linux, voir plus bas)

Le relais n’arrête pas les workers en se terminant. Ils remarquent que la
liaison a disparu et se reconnectent au nouveau relais. Sous le service de
`oar service install`, systemd arrête tout ce qui se trouve dans le service.
<kbd>Ajouté en 0.9.20</kbd> Le relais démarre ses workers dans des scopes à eux, en dehors
du service : ils continuent donc de tourner là aussi. Un worker sur un serveur
tmux, ou démarré avant 0.9.20, reste dans le service et peut s’arrêter à son
premier redémarrage complet, une seule fois ; jusqu’à 0.9.19, tous les workers
s’arrêtaient. Le message suivant envoyé à une telle conversation démarre un
nouveau worker, et la conversation continue comme décrit ci-dessous.

<a id="recycle"></a>

### Les workers après une mise à jour <kbd>Ajouté en 0.9.21</kbd>

Un worker charge son code au démarrage. Un redémarrage après une mise à jour
donne au relais un nouveau code, mais les workers qui continuent de tourner ont
toujours l’ancien. Chaque worker indique donc le build sur lequel il a démarré,
et le relais remplace un worker sur un autre build, ou trop ancien pour
l’indiquer, de la même façon que [**🗂️ Change
CWD**](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#change-cwd) (Changer le dossier de travail)
le relance : il arrête le worker et en démarre un nouveau sur la même
conversation. Vous n’avez pas besoin de tuer les sessions après une mise à
jour.

Le relais attend que la session soit inactive (aucun turn en cours, aucune
carte de question ouverte, aucun compactage, aucune tâche de fond ni aucun
message en route) et que le programme de son agent se soit
[arrêté de lui-même](#idle), environ 10 minutes après le dernier turn. Un
worker qui ne signale pas son programme attend plutôt 10 minutes sans turn.
Une session est donc en général remplacée une dizaine de minutes après son
dernier turn, pas juste après la mise à jour. Le worker d’une conversation
archivée est arrêté et n’est pas redémarré.

<kbd>Ajouté en 0.9.48</kbd> Une session toujours occupée est remplacée aussi : quelques
secondes après la fin d’un turn, ou dans les 10 secondes environ quand le
message suivant attend déjà, jamais pendant un turn, une question, une tâche
de fond ou un compactage. Un message envoyé entre-temps attend le nouveau
worker et est remis une seule fois. Le programme de son agent redémarre sur la
même conversation, donc les minuteurs qu’il a posés dans Claude Code lui-même
(CronCreate, ScheduleWakeup) prennent fin ; les planifications du relais
restent.

Les workers qui tournent sur un SDK d’agent que le relais télécharge
n’attendent pas leur programme : une mise à jour peut supprimer les fichiers à
partir desquels il démarrerait. Les workers Claude, Claude API et DeepSeek, et
<kbd>Ajouté en 0.9.28</kbd> les workers Cursor, sont remplacés dès que la session est
inactive, et rien ne leur est transmis entre-temps. Un checkout git qui fait
tourner un tel SDK depuis son propre `node_modules` attend comme ci-dessus, de
même qu’un worker Cursor démarré par une version antérieure à 0.9.28.

- **La conversation et ses messages** sont conservés. Le nouveau worker
  reprend la session du fournisseur, et un message envoyé entre-temps va au
  nouveau worker.
- **Les tâches de fond** retardent le remplacement, chez tous les fournisseurs
  sauf Cursor, dont l’agent ne les signale pas. Les shells et tâches de fond
  d’un worker Cursor s’arrêtent avec lui ; là où il attend les 10 minutes
  calmes, celles-ci les protègent.
- **Le coût** est un démarrage à froid au message suivant de la session.

[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#about) (À propos d’OAR) indique où
on en est, par exemple *Workers: 14, 3 on an older build* (Workers : 14, dont
3 sur un build plus ancien). Un nombre qui reste au-dessus de zéro bien plus
longtemps signale une session qui ne devient jamais inactive, comme une tâche
de fond qui tourne pendant des heures ou une carte de question à laquelle
personne ne répond : terminez-la ou arrêtez-la, ou utilisez
[**Kill session**](#kill).

Les remplacements sont espacés : au plus deux à la fois, un démarrage toutes les
3 secondes, et chaque session une fois par build du relais. Pour y regarder de
plus près :

- **`/api/status`** donne, sous `sessionWorker`, le `buildId` du relais et,
  pour chaque worker dans `workers`, son `buildId`, son `startedAt` et son
  `stale` (`true` tant qu’il exécute un autre code que le relais). Son
  `recycle` donne `staleCount`, les remplacements en cours (`inFlight`) et
  faits (`recycled`), et dans `waiting` chaque session qu’il attend, avec la
  raison (`hold`) : `turn`, `question`, `compaction`, `background`, `cli` tant
  que le programme de l’agent tourne encore, ou `quiet` tant qu’un worker qui
  ne signale pas son programme attend ses 10 minutes.
- **Le journal du relais** a une ligne `[worker-recycle]` pour chaque
  remplacement et, au plus une fois par minute et par session, une pour ce
  qu’il attend.
- **Les agents** voient la même chose dans [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#list-sessions) :
  chaque élément de session porte `worker` avec `kind`, `buildId` et `stale`,
  et <kbd>Ajouté en 0.9.48</kbd> `hold` tant qu’un worker périmé attend.

<a id="recycle-stuck"></a>

#### Quand l’ancien worker ne s’arrête pas <kbd>Ajouté en 0.9.27</kbd>

Quand un remplacement échoue trois fois de suite, parce que l’ancien worker ne
s’arrête pas ou que le nouveau ne démarre pas, une note apparaît dans le chat :
*⚠️ The relay could not stop this chat's old worker (pid …) to restart it on
the updated code*, et elle indique comment arrêter le worker à la main. Le
journal du relais contient `[worker-recycle] session <session> is stuck: 3
recycle attempts failed (last: stop: …)`. Les raisons habituelles
dans la note sont `worker-not-in-process-list` (le worker tourne encore,
mais la liste des processus que lit le relais ne le montre pas comme le worker de cette
session) et `worker-survived-stop`. La note ne nomme un pid que lorsque le relais a vérifié
que le processus est toujours le worker de ce chat ; une note sans pid signifie que le relais
n’a pas pu savoir ce qui tourne sous l’ancien pid. Avant 0.9.27, le relais comptait le premier
de ces cas comme un arrêt réussi, alors que l’ancien worker continuait de prendre les
messages de la session.

Tant que l’arrêt n’aboutit pas, l’ancien worker peut continuer de servir le chat avec
l’ancien code, et un message peut échouer quand la mise à jour a supprimé des fichiers
depuis lesquels ce worker tourne, comme l’ancien dossier d’un SDK d’agent. Après une mise à jour, les messages de la session
attendent pendant les trois premiers essais, environ 15 secondes entre eux plus le temps que
prennent les arrêts ; ensuite, l’ancien worker les reçoit de nouveau. Le relais réessaie au plus une fois par
minute. Arrêtez vous-même l’ancien worker, et l’essai suivant en démarre un nouveau sur le
code actuel en moins d’une minute :

- La note donne le pid. Sous Linux et macOS, `kill <pid>`, puis `kill -9
  <pid>` s’il est encore là après quelques secondes ; sous Windows, `taskkill /PID
  <pid> /T /F`.
- Sans le pid, cherchez l’id de session dans les lignes de commande : chaque worker
  tourne avec `--session-id <session id>`. Sous Linux et macOS,
  `ps -eo pid,args | grep -- '--session-id <session id>'` ; sous Windows, dans
  PowerShell, `Get-CimInstance Win32_Process | Where-Object CommandLine -like '*<session id>*' | Select-Object ProcessId, CommandLine`.
  `/api/status` liste chaque worker avec son `sdkSessionId` et son `pid` sous
  `sessionWorker.workers`.
- Vérifiez le processus avant de l’arrêter : sa ligne de commande doit porter le
  `--session-id` du chat. Un pid est réattribué une fois son processus terminé : un pid
  qui exécute autre chose n’est donc plus le worker ; laissez-le tranquille.
- Un worker d’un autre utilisateur de l’hôte demande cet utilisateur, ou `sudo`.

Un redémarrage du relais ne met pas fin au worker, puisque les workers continuent
de tourner pendant celui-ci ; il ne fait que recommencer les essais.

<a id="crash"></a>

## Un turn qui tournait quand tout s’est arrêté

Un redémarrage planifié attend les turns, donc ceci concerne **Restart now**,
un plantage, un kill, une coupure de courant ou un redémarrage de la machine.

Le relais marque un turn comme en cours jusqu’à ce que son worker se
manifeste. Si le worker cesse de se manifester, le relais attend sa fenêtre
d’inactivité (10 minutes par défaut, `processingTimeoutMs` ; 45 secondes au
plus quand aucun worker n’est connecté) puis remet le message dans la queue. Le
message est remis à un nouveau worker, qui reprend la session du fournisseur :
l’agent dispose donc de sa conversation antérieure. Les fichiers que l’agent a
déjà modifiés restent modifiés.

- Un message est remis en file au plus `maxRequeueRetries` fois (5 par défaut).
  Ensuite, il échoue avec *Relay recovery limit reached … Send it again to retry.*
- Un turn que l’agent a démarré lui-même après une tâche de fond, une suite,
  n’est pas remis en file. Il est abandonné, car le relancer donnerait à
  l’agent sa propre notification comme si c’était votre prompt.
- Copilot garde une réponse terminée que le relais n’a pas pu
  recevoir pendant son redémarrage, et la propose de nouveau pendant cinq
  minutes au plus : la réponse n’est pas perdue et le prompt ne s’exécute pas
  deux fois. <kbd>Ajouté en 0.9.46</kbd> L’agent de chaque fournisseur le fait désormais :
  il garde la réponse terminée et la renvoie jusqu’à ce que le relais la
  reçoive, y compris quand le relais n’a pas pu l’enregistrer à cause d’un
  disque plein, et le prompt ne retourne pas dans la queue.
- <kbd>Ajouté en 0.9.46</kbd> Un message dont le worker s’est arrêté après le démarrage
  d’un outil n’est pas remis en file : il a peut-être déjà changé quelque
  chose hors du modèle. Il échoue avec *may have run partly* (a peut-être
  été exécuté en partie), pour que vous décidiez de le renvoyer ou non. Un
  message dont le worker s’est arrêté avant le démarrage de tout outil est
  remis en file comme ci-dessus.
- <kbd>Ajouté en 0.9.46</kbd> Le turn de suite d’une tâche de fond attend jusqu’à 30
  minutes un relais absent, au lieu d’être abandonné après quelques secondes.

Un worker qui a continué de tourner pendant le redémarrage garde son turn : il
se manifeste auprès du nouveau relais et le turn continue.

<kbd>Ajouté en 0.9.20</kbd> Sur une session en plan uniquement, un turn interrompu par un
redémarrage reprend en *plan*, sauf le turn de **Approve plan** (Approuver le
plan) lui-même.

<a id="carry-on"></a>

### Demander à une session interrompue de continuer <kbd>Ajouté en 0.9.13</kbd>

Quelques turns ne peuvent pas être relancés, parce que l’agent avait déjà pris
le message : un message que vous avez envoyé pendant qu’il travaillait, une
suite, ou un turn déjà commencé quand son worker est revenu sans lui. Un tel
turn s’arrête simplement, et l’agent n’apprend jamais qu’il a été coupé.

Activez [**After a relay restart, tell interrupted sessions to carry
on**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays) (Après un redémarrage du relais, demander aux sessions interrompues de continuer) dans **Settings → Relays** (désactivé par
défaut, un réglage du relais) et une telle session reçoit une note du relais
une fois celui-ci revenu. Elle s’affiche comme une ligne compacte **relay**
(relais) dans la conversation, et l’agent lit :

```text
Automatic message from OAR, not from the user: the relay restarted at 2026-10-20 14:05 UTC, and the turn you were working on was interrupted before it finished. Check where you were (the files you changed, the commands and background tasks you started) and carry on from there. Do not repeat steps that already completed; if the work was already done, say so briefly.
```

- Votre message n’est jamais renvoyé, et une session reçoit au plus une note
  par redémarrage.
- Rien n’est envoyé aux sessions inactives, pour les turns qui se relancent
  d’eux-mêmes, aux conversations archivées, ni pendant qu’une [pause à la limite
  d’utilisation](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) retient la session (sa
  propre relance fait continuer le turn).
- Un message que vous avez mis en file entre-temps passe en premier ; la note
  attend derrière lui.
- La note démarre l’agent de la session comme n’importe quel message. Les turns
  coupés dans les 30 minutes qui suivent le démarrage du relais sont pris en
  compte.

Sans ce réglage, envoyez vous-même un court message comme « continue ».

<a id="by-provider"></a>

## Par fournisseur

La conversation et la queue sont conservées par le relais pour tous les
fournisseurs. Ce que le fournisseur conserve, et donc ce à partir de quoi une
conversation reprise continue, diffère. Les conversations OpenAI Image n’ont pas
de worker : le relais appelle lui-même l’API Images, donc rien sur cette page
ne s’applique à elles.

| | Ce qui est repris | Si ce n’est pas possible |
|---|---|---|
| GitHub Copilot et OpenAI | La session propre de la runtime Copilot, retrouvée par l’id de session de la conversation. Le programme de l’agent se ferme après 10 minutes d’inactivité et se rouvre au message suivant. | Une session que la runtime ne connaît pas est créée à neuf. Toute autre erreur fait échouer le turn, et vous pouvez le réessayer. |
| Claude | La session Claude Code, dont le relais enregistre l’id et qu’il repasse comme session à reprendre. Le programme de l’agent se termine après 10 minutes d’inactivité et redémarre au message suivant. | Le turn échoue avec l’erreur *No conversation found with session ID* (Aucune conversation trouvée avec l’ID de session) de la CLI Claude. OAR ne démarre pas de session vierge à la place. |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude : la session Claude Code, conservée dans le dossier Claude Code propre à DeepSeek sur l’hôte du relais (voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session)). Le programme de l’agent se termine après 10 minutes d’inactivité et redémarre au message suivant. | Comme Claude. |
| Claude Cloud | La session cloud chez Anthropic. Le relais enregistre son id et jusqu’où il a lu le journal de la session. Un nouveau worker reprend la lecture à partir de là. La session cloud continue de tourner pendant l’absence du worker. | Le turn est suivi ou obtient sa réponse à partir du journal d’événements, il n’est jamais envoyé deux fois. |
| Cursor | L’agent Cursor, dont le relais enregistre l’id. | Un nouvel agent est créé, pour que la conversation ne reste pas bloquée. |
| Grok | La session Grok, chargée à partir de l’id que le relais enregistre, si la CLI Grok prend en charge le chargement. | Une note apparaît : *the previous Grok session could not be restored; this turn starts a fresh agent session without the earlier context.* (la session Grok précédente n’a pas pu être restaurée ; ce turn démarre une nouvelle session d’agent sans le contexte antérieur.) |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/sessions/restarts-and-resume/">oar.sh/fr/docs/sessions/restarts-and-resume/</a>. Les modifications faites ici sont écrasées.</sub>
