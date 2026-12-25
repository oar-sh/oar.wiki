<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/relay_tool) · [Deutsch](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Avec `relay_tool`, un agent travaille avec [*d’autres sessions*](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) : il les liste et
les lit, envoie un prompt à l’une d’elles, en démarre une nouvelle, attend la
réponse, répond à une question posée par l’autre agent, arrête ou archive une
session, et peut demander à être réveillé quand quelque chose se passe dans les
sessions qu’il surveille. <kbd>Ajouté en 0.9.39</kbd> Il travaille aussi dans les onglets que vous partagez
depuis votre propre Chrome ([`browser`](#browser)).

Il atteint deux sortes de relais :

- **Ce relais**, celui sur lequel l’agent lui-même tourne. Un agent peut confier
  des parties de sa tâche à d’autres sessions ici. Désactivé tant que vous ne
  l’activez pas. <kbd>Ajouté en 0.9.7</kbd>
- **Les relais associés**, d’autres relais OAR que vous avez [associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#pairing) à
  celui-ci, par exemple le relais de votre poste de travail et celui d’un
  serveur. Verrouillés dans chaque conversation tant que vous ne mentionnez pas
  le relais.

L’outil est le même pour tous les fournisseurs qui le proposent ; voir
[Par fournisseur](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29#by-provider) pour savoir
lesquels, et sous quel nom.

<a id="name"></a>

## Le nom <kbd>Ajouté en 0.9.18</kbd>

Jusqu’à 0.9.17, l’outil s’appelait `remote_relay`. Il est désormais listé sous
`relay_tool` chez tous les fournisseurs (l’agent de Claude voit `mcp__relay__relay_tool`),
avec les mêmes actions et les mêmes champs. Les lignes d’outil écrites sous
l’ancien nom s’affichent toujours comme cet outil.

- **Les sessions qui tournaient pendant la mise à jour.** L’agent d’une session
  reçoit sa liste d’outils au démarrage de son worker, et les workers continuent
  de tourner pendant le redémarrage du relais. L’agent d’une telle session a
  toujours l’outil sous le nom `remote_relay` jusqu’au prochain démarrage de son
  worker, par exemple après
  [**Kill session**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#kill) (Tuer la session). Ses appels continuent de
  fonctionner : ils atteignent le relais de la même façon sous l’un ou l’autre
  nom. Là où le relais tourne comme service Linux, les workers peuvent s’arrêter
  avec le relais, puis revenir avec le nouveau nom.
- **Le serveur MCP propre à OAR**, qu’utilise Grok, exécute toujours un appel
  à `remote_relay`, mais ne le liste plus.
- **Vos propres instructions.** Si vos instructions, vos règles de permission
  ou vos hooks nomment `remote_relay` ou `mcp__relay__remote_relay`,
  remplacez-les par `relay_tool` ou `mcp__relay__relay_tool` : en dehors du
  serveur MCP d’OAR, l’ancien nom est refusé.

<a id="what-you-see"></a>

## Ce que vous voyez

- **Cartes d’approbation.** Une [carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals) demande avant la première session
  qu’un agent démarre dans une conversation, avant qu’il surveille des sessions
  pour la première fois, et avant chaque action d’écriture tant que la
  conversation est dans le [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools) *ask* ou *plan*.
- **L’appel d’outil dans la réponse.** L’activité de l’agent affiche chaque
  appel avec un 🛰️, l’action, le relais et la session.
- **"via agent"** (via un agent). Une session qu’un agent a démarrée porte
  **via agent · "title"** dans la [liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#row) et sous son titre, qui nomme
  la conversation dans laquelle l’agent tourne. <kbd>Ajouté en 0.9.11</kbd> Elle se trouve
  dans un [groupe de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) sous cette conversation, <kbd>Ajouté en 0.9.16</kbd> ou dans le
  groupe que l’agent a nommé.
- **"↗ from …"** (de …). Un prompt envoyé par un agent porte, côté
  destinataire, un badge avec le relais, la session et le modèle qui l’ont
  envoyé.
- **Surveillance.** Une conversation qui en surveille d’autres affiche **watching N
  sessions** (surveille N sessions) dans son en-tête ; la [puce](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#chip) liste ses
  abonnements, chacun avec un bouton **Unsubscribe** (Se désabonner). Une
  session surveillée affiche un [badge **watched**](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#badge) (surveillé).

<a id="setup"></a>

## L’activer

<kbd>Ajouté en 0.9.44</kbd> `relay_tool` est présent dans chaque session, chez chaque
fournisseur sauf Claude Cloud (son sandbox n’en a pas, comme avant), et le relais juge chaque appel. Ce que l’agent peut atteindre avec
lui dépend de ceci :

| Pour laisser les agents travailler sur | Faites ceci |
|---|---|
| ce relais | Activez **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay** (Réglages → Relais → Sessions d’agents → Les agents peuvent démarrer et utiliser des sessions sur ce relais). Désactivé par défaut. |
| un autre relais | [Associez-le](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#pairing) sous **Settings → Relays**, puis [mentionnez-le](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#unlock) dans la conversation (`@name`). |
| <kbd>Ajouté en 0.9.39</kbd> votre propre Chrome | Activez **Settings → Browser link → Agents may use linked browsers** (Réglages → Liaison du navigateur → Les agents peuvent utiliser les navigateurs liés) et liez un navigateur. `relay_tool` l’atteint alors même sans relais associé et avec les sessions d’agent désactivées. Voir [Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29). |

Sans rien d’associé et avec les sessions d’agent désactivées,
[`list_relays`](#list-relays) le dit.

Avant 0.9.44, le CLI d’une session demandait au relais à son démarrage s’il
devait lister l’outil, et ne le listait que si l’une des lignes ci-dessus
s’appliquait. Une conversation qui tournait déjà quand vous l’activiez ne
l’avait qu’une fois son agent redémarré, et un CLI démarré pendant que le
relais redémarrait ou était occupé restait sans lui jusqu’au redémarrage du
CLI.

<a id="relay"></a>

## Nommer un relais

Toutes les actions sauf `list_relays` travaillent sur un seul relais, nommé
dans `relay` :

- `"this"`, ou le nom propre de ce relais, désigne le relais sur lequel tourne
  l’agent. Il n’a pas besoin d’être mentionné.
- Un relais associé est désigné par son nom de relais ou son hôte, tels que
  `list_relays` les affiche.

Pour les quatre actions d’abonnement, <kbd>Ajouté en 0.9.16</kbd> les trois actions de
planification et les trois actions de question, `relay` peut être omis et vaut
alors `"this"`. Les planifications ne fonctionnent que sur ce relais.

<a id="locked"></a>

### Verrouillé et déverrouillé

Un [relais associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#unlock) reste **verrouillé** dans une conversation jusqu’à ce que l’une de ces choses se produise :

- Vous le mentionnez dans l’un de vos messages : tapez `@` et choisissez-le, ou
  écrivez son nom ou son nom d’hôte. Un relais dont le nom est une adresse IP
  ou `localhost` ne compte qu’avec un `@` devant.
- Un agent de ce relais-là écrit dans la conversation. Le relais est alors ouvert
  pour que l’agent d’ici puisse répondre.

Une fois déverrouillé, il reste ouvert pour le reste de la conversation. Un
relais verrouillé refuse toute action sauf `list_relays` ; l’agent reçoit la
consigne de vous demander de mentionner le relais.

<a id="permissions"></a>

## Permissions et approbations

<a id="agents-may"></a>

### Ce qu’autorise un relais associé

Chaque relais associé a un niveau [**Agents may**](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#agents-may) (Les agents peuvent) sous **Settings → Relays**. Les
nouvelles associations commencent à **Full** (Accès complet).

| Niveau | Actions |
|---|---|
| **Read only** (Lecture seule) (`read`) | `relay_info`, `usage`, `list_sessions`, `read_session`, `read_task_output`, `wait`, `subscribe`, `unsubscribe`, `list_subscriptions`, `transfer_subscriptions` |
| **Read and prompt** (Lecture et prompts) (`prompt`) | les précédentes, et `send` |
| **Full** (`full`) | les précédentes, et `create_session`, <kbd>Ajouté en 0.9.16</kbd> `update_session`, `stop`, `archive`, <kbd>Ajouté en 0.9.39</kbd> `browser` ; `answer_question` aussi, mais <kbd>Ajouté en 0.9.27</kbd> il est refusé pour toute question ([ci-dessous](#answer-question)) |

`list_relays` ne demande aucun niveau. Ce relais lui-même compte toujours comme **Full**.

De l’autre côté, [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#inbound) (Accepter les prompts des agents d’autres relais) (**Settings →
Relays** sur le relais associé) désactive tout ce que les agents d’un autre
relais pourraient y modifier ou surveiller : envoyer des prompts, démarrer,
répondre, arrêter et archiver des sessions, et s’y abonner. Lister et lire les
sessions, lire la sortie des tâches, attendre, `relay_info` et `usage`
fonctionnent toujours.

<a id="approvals"></a>

### Quand on vous demande

| Situation | Ce qui se passe |
|---|---|
| La conversation est dans le [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools) *ask* ou *plan* et l’agent appelle une action d’écriture (`send`, `create_session`, `update_session`, `answer_question`, `stop`, `archive`) | Une carte de question vous demande à chaque fois. |
| <kbd>Ajouté en 0.9.16</kbd> Premier `update_session` d’une conversation sur une session d’un relais que cette conversation n’a pas démarrée (la vôtre, celle d’un autre agent, ou celle qui a démarré l’agent) | Une carte nomme la session et ce qui changerait. **Allow** (Autoriser) couvre les modifications ultérieures de cette conversation sur de telles sessions de ce relais-là. **Deny** (Refuser) refuse l’appel. Voir [`update_session`](#update-session). |
| Premier `create_session` sur ce relais dans une conversation | Une [carte d’approbation](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#approval) affiche le fournisseur, le dossier ou le dépôt, <kbd>Ajouté en 0.9.16</kbd> le groupe qu’il nomme, et le prompt. **Allow** couvre toutes les sessions que l’agent de cette conversation démarrera ensuite, y compris après un redémarrage du relais. **Deny** refuse ce seul appel. |
| <kbd>Ajouté en 0.9.34</kbd> `create_session` ou `update_session` nomme un groupe de sessions qui n’existe pas encore, alors que **Create session groups** (Créer des groupes de sessions) est sur **Ask** (Demander) et que la conversation n’a pas d’**Allow for this session** (Autoriser pour cette session) pour cela | Une carte sur le turn de l’agent : **Allow once** (Autoriser une fois), **Allow for this session**, **Always allow** (Toujours autoriser) ou **No** (Non). Voir [Créer un groupe](#create-group-new). |
| Premier `subscribe` d’une conversation sur un relais, et chaque `subscribe` à `all` | Une [carte d’approbation](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#approval) nomme les sessions et le relais. |
| `transfer_subscriptions` | Demande toujours. |
| L’agent a envoyé 30 prompts à d’autres agents sans message de votre part : le [garde-fou anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard) | Le suivant demande d’abord, dans tous les modes. **Allow** relance le décompte. <kbd>Ajouté en 0.9.28</kbd> **Allow for this session** (Autoriser pour cette session) cesse en outre de demander dans cette conversation jusqu’à ce que vous le révoquiez dans **Settings → Relays** ; le nombre est le réglage **Loop guard** (Garde-fou anti-boucle) de cet onglet, et 0 ne demande jamais. <kbd>Ajouté en 0.9.16</kbd> Seul un message que vous avez écrit remet le décompte à zéro ; les événements du relais, le message de reprise après une limite d’utilisation et la note après un redémarrage, non. Les planifications vers d’autres sessions comptent aussi ([Planifications](#schedules)). <kbd>Ajouté en 0.9.28</kbd> Un `send` vers la session dont l’agent a démarré l’appelant n’est pas compté tant que le turn de l’appelant ne contient que des prompts de cette session et vos propres messages. |
| <kbd>Ajouté en 0.9.16</kbd> `schedule` pour une autre session dans le mode *ask* ou *plan* | Une carte de question nomme l’heure et le prompt. Une planification pour la propre conversation de l’agent ne demande rien. |

<kbd>Ajouté en 0.9.20</kbd> L’agent d’une conversation [en plan uniquement](#plan-only)
compte comme étant en *plan* pour ces règles, y compris pendant l’unique turn
*agent* qui suit **Approve plan** (Approuver le plan). Son `create_session` se
fait lui aussi en *plan* par défaut. Une carte pour un `send` n’affiche un mode
que si l’agent en a nommé un.

<a id="local-rules"></a>

### Règles pour les sessions sur ce relais

- **Au plus 4 au travail.** Parmi les sessions démarrées par l’agent d’une
  conversation, 4 peuvent avoir un [turn en file ou en cours](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#queue) en même temps. Une
  cinquième est refusée jusqu’à ce que l’une d’elles ait terminé.
- **Un seul niveau.** Une session créée par un agent ne peut pas créer de
  sessions elle-même, <kbd>Ajouté en 0.9.16</kbd> sauf si vous avez activé [**Agents in this conversation
  may start sessions**](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#may-create) (Les agents de cette conversation peuvent démarrer des sessions) pour elle. `list_sessions` et `read_session`
  affichent alors `"mayCreateSessions": true`. Aucun agent ne peut régler cet
  interrupteur.
- **Pas sur elle-même.** Un agent ne peut pas utiliser `send`, `wait`, `stop`
  ni `archive` sur la conversation dans laquelle il tourne, ni répondre à sa
  propre question, <kbd>Ajouté en 0.9.16</kbd> ni modifier ses réglages.
- **Vos comptes.** Les sessions qu’un agent démarre utilisent les comptes
  fournisseur de ce relais et entrent dans leur [consommation](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29).
- Le relais n’archive jamais ces sessions de lui-même. Elles restent dans votre
  liste jusqu’à ce que vous les archiviez ou les supprimiez, ou que l’agent en
  archive une.

<a id="across-relays"></a>

### D’un relais à l’autre

- Un prompt qui a déjà traversé deux relais n’est pas transmis à un troisième,
  sauf si vous avez déverrouillé ce relais-là vous-même. La lecture et l’attente ne
  sont jamais limitées par cette règle.
- <kbd>Ajouté en 0.9.26</kbd> Une session qu’un agent d’un relais associé a démarrée peut
  toujours utiliser `send` vers la session qui l’a démarrée, même quand son
  turn traite aussi des prompts de sessions de son propre relais. Une autre
  session de ce relais, un troisième relais et `create_session` restent soumis
  à la limite.
- Le prompt que reçoit l’autre agent commence par une ligne qui indique qu’un
  autre agent lui parle :
  `[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`.
- Les turns démarrés ainsi n’envoient aucune [notification](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events) « reply ready » sur
  l’autre relais. Les cartes de question notifient toujours.
- Les [adresses](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#addresses) distantes doivent utiliser `https://`. Le simple `http://` n’est accepté que pour
  l’adresse de bouclage et les plages de réseau privé.

<a id="actions"></a>

## Actions

Chaque appel nomme une `action`. Le tableau montre ce dont chacune a besoin ;
le niveau est le réglage **Agents may** le plus bas qui l’autorise sur un
relais associé.

| Action | Ce qu’elle fait | Requiert | Niveau |
|---|---|---|---|
| [`list_relays`](#list-relays) | les relais et si chacun est déverrouillé | | aucun |
| [`relay_info`](#relay-info) | fournisseurs, modèles et dossiers d’un relais, en résumé ou en entier | `relay` | read |
| [`usage`](#usage) | ce qui reste au forfait de chaque fournisseur | `relay` | read |
| [`list_sessions`](#list-sessions) | trouver des sessions | `relay` | read |
| [`read_session`](#read-session) | lire les messages récents d’une session | `relay`, `session` | read |
| [`read_task_output`](#read-task-output) | lire la fin de la sortie d’une commande de fond | `relay`, `session`, `task_id` | read |
| [`read_worker_log`](#read-worker-log) | <kbd>Ajouté en 0.9.30</kbd> lire la fin du journal du worker de la session appelante elle-même | `relay` `"this"` | ce relais seulement |
| [`send`](#send) | envoyer un prompt à une session existante | `relay`, `session`, `text` | prompt |
| [`create_session`](#create-session) | démarrer une session avec un premier prompt | `relay`, `text` | full |
| [`update_session`](#update-session) | <kbd>Ajouté en 0.9.16</kbd> modifier les réglages d’une session pour ses prochains turns | `relay`, `session`, un réglage | full |
| [`wait`](#wait) | continuer d’attendre une réponse | `relay`, `session`, `message_id` | read |
| [`answer_question`](#answer-question) | répondre à une question posée par l’autre agent | `relay`, `question_id`, `answer` ou `choices` | full |
| [`stop`](#stop) | arrêter le turn en cours | `relay`, `session` | full |
| [`archive`](#archive) | archiver une session | `relay`, `session` | full |
| [`subscribe`](#subscribe) | être réveillé par les événements de sessions | `sessions` | read |
| [`unsubscribe`](#unsubscribe) | mettre fin à un abonnement | `subscription_id` | read |
| [`list_subscriptions`](#list-subscriptions) | afficher les abonnements | | read |
| [`transfer_subscriptions`](#transfer-subscriptions) | reprendre les abonnements d’une autre conversation | `from` | read |
| [`schedule`](#schedule) | <kbd>Ajouté en 0.9.16</kbd> faire mettre en file un prompt plus tard par ce relais, une fois ou de façon répétée | `text`, `at` ou `every_minutes` | ce relais uniquement |
| [`list_schedules`](#list-schedules) | <kbd>Ajouté en 0.9.16</kbd> afficher les planifications d’une conversation | | ce relais uniquement |
| [`unschedule`](#unschedule) | <kbd>Ajouté en 0.9.16</kbd> mettre fin à une planification | `schedule_id` | ce relais uniquement |
| [`ask`](#ask) | <kbd>Ajouté en 0.9.16</kbd> vous poser une question sans attendre la réponse | `question` | aucun pour sa propre session ; prompt pour une autre |
| [`list_questions`](#list-questions) | <kbd>Ajouté en 0.9.16</kbd> afficher les questions non bloquantes de la conversation | | read |
| [`withdraw`](#withdraw) | <kbd>Ajouté en 0.9.16</kbd> retirer une question non bloquante | `question_id` | read |
| [`list_projects`](#projects) | <kbd>Ajouté en 0.9.35</kbd> lister les projets | | read |
| [`read_project`](#projects) | <kbd>Ajouté en 0.9.35</kbd> lire les jalons, tranches, liens et l’historique récent d’un projet | `project` | read |
| [`next_slice`](#projects) | <kbd>Ajouté en 0.9.35</kbd> nommer la première tranche prête dont les dépendances sont vérifiées | `project` | read |
| [`update_slice`](#projects) | <kbd>Ajouté en 0.9.35</kbd> faire avancer une tranche, changer ses notes ou ajouter un lien | `project`, `slice` | prompt |
| [`update_project`](#projects) | <kbd>Ajouté en 0.9.35</kbd> créer un projet, le modifier, planifier ses jalons et ses tranches, clore un jalon | `project` | full |
| [`browser`](#browser) | <kbd>Ajouté en 0.9.39</kbd> travailler dans un onglet que vous avez partagé depuis votre propre Chrome | `relay`, `op` | full |
| [`list_pipelines`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> lister les pipelines, chacun avec sa ligne `use` | | read |
| [`read_pipeline`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> lire un pipeline : son texte, ses problèmes, ses révisions, ses interrupteurs et ses appels | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> créer, modifier, activer, supprimer ou rétablir un pipeline | `pipeline`, `version` (pas avec `create`) | full |
| [`run_pipeline`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> lancer une exécution, et l’attendre avec `wait_seconds` | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> lire une exécution et ses étapes, ou lister les exécutions d’un pipeline | `run` ou `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> mettre en pause, reprendre, annuler, arrêter ou relancer une exécution, renvoyer du travail et régler les interrupteurs d’un pipeline | `run` et `control`, ou `pipeline` et `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>Ajouté en 0.9.45</kbd> rendre le résultat de la propre étape de pipeline de la session ; seule la session de cette étape le peut | `run`, `step` | read |

<kbd>Ajouté en 0.9.45</kbd> Pour les projets et les pipelines, le relais qui les garde
vérifie aussi le niveau : il limite les appels d’un relais associé à son
propre niveau **Agents may** pour ce relais, quoi qu’autorise le relais
appelant, selon les niveaux de ce tableau ; le résultat de la vérification
d’un commit demande *prompt*, et déménager un projet, libérer des
réservations et rattacher un groupe n’en demandent aucun. En dessous du
niveau, la réponse est `REMOTE_RELAY_FORBIDDEN`, qui nomme la permission et
le niveau nécessaire, et rien n’est lu ni changé ; l’agent appelant le voit
comme interdit par ce relais. Une association enregistrée sans permission
garde *full* ; une permission inconnue se lit comme *read*.

Un résultat est du JSON, <kbd>Ajouté en 0.9.32</kbd> sans indentation. Un appel réussi contient `"ok": true`, le `relay` sur
lequel il a travaillé et un `summary` d’une ligne ; un appel échoué contient
`"ok": false`, un `code` et un texte `error` ([Erreurs](#errors)). Les exemples
ci-dessous montrent les champs principaux, avec des noms et des ids inventés.

<kbd>Ajouté en 0.9.16</kbd> Un argument qu’une action ne prend pas n’est jamais écarté en
silence. `create_session` et `update_session` refusent l’appel avec
`REMOTE_RELAY_INVALID_INPUT`, nomment leurs propres arguments et ne changent rien :
`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.`
Toutes les autres actions s’exécutent quand même et listent les arguments
qu’elles n’ont pas pris dans le champ `ignored` de leur résultat, jusqu’à 20.
Une valeur vide (`null`, `""`, `false` ou une liste vide) compte comme une
absence d’argument, car certains fournisseurs envoient tous les champs.

<a id="finding"></a>

### Trouver relais et sessions

<a id="list-relays"></a>

#### `list_relays`

Liste les relais associés avec `name`, `url`, `online`, `version`, `permission`
et `unlocked`. Quand les sessions d’agent sont activées, ce relais vient en
premier, marqué `"self": true`. Renvoie aussi la limite d’attente de ce relais.
C’est la seule action qui fonctionne sans mention et sans `relay`.
<kbd>Ajouté en 0.9.44</kbd> Sur un relais sans rien d’associé et avec les sessions d’agent
désactivées, elle le dit.
<kbd>Ajouté en 0.9.46</kbd> `list_relays` et `relay_info` montrent aussi `storageHold` pour
un relais : `null`, ou la [pause](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold) avec sa
cause, l’espace libre et depuis quand.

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

Ce qu’offre un relais, pour que l’agent puisse choisir un fournisseur, un modèle
et un dossier pour une nouvelle session : son nom, sa version et sa plateforme,
s’il accepte les prompts d’agents, chaque fournisseur avec ses modèles et ses
efforts de raisonnement, les dossiers de travail par
défaut et récents, et les [modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#modes).
<kbd>Ajouté en 0.9.30</kbd> Un relais où Copilot est [désactivé](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch)
liste Copilot (`github`) comme non configuré. Vu depuis un relais encore en
0.9.29, il est listé comme configuré, mais un `create_session` pour lui y est
refusé quand même, et rien n’est créé.
<kbd>Ajouté en 0.9.46</kbd> Il liste `toolKeys`, les clés que les [`tools`](#session-tools)
d’une session peuvent nommer.

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>Ajouté en 0.9.32</kbd> Sans autre argument, il répond par un résumé : par fournisseur,
`modelCount` et les `efforts` que prennent ses modèles, mais aucune liste de
modèles (<kbd>Ajouté en 0.9.43</kbd> et aucun `defaultModel` : aucun fournisseur n’en a ;
avant 0.9.43, le résumé le nommait, avec les efforts que prenait ce modèle) ; les 15 groupes de sessions à l’activité la plus
récente, `moreGroups` comptant les autres ; huit dossiers récents ; et un `hint`
qui indique comment en obtenir davantage. `provider` liste les modèles de ce
seul fournisseur et les efforts de raisonnement que prend chacun, et `verbose: true`
renvoie chaque liste en entier, comme avant 0.9.32. Un fournisseur inconnu est
refusé avec la liste des noms. C’est le relais sur lequel tourne l’agent qui
construit la réponse : elle est donc la même face à un relais associé en 0.9.31.

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>Ajouté en 0.9.16</kbd> Il liste aussi les [groupes de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) du relais dans `groups`, ceux
qu’un [`create_session`](#create-session) sur ce relais peut nommer : chacun avec `id`, `name` (ce
qu’affiche la barre latérale ; le titre de la session de tête pour un groupe que
personne n’a nommé) et `memberCount`, le groupe à l’activité la plus récente en
premier. Seuls les groupes ayant au moins une session non supprimée sont
listés, 50 au plus ; `groupsTotal` indique leur nombre quand il y en a
davantage. <kbd>Ajouté en 0.9.32</kbd> Le résumé en liste 15 ; `verbose: true` les liste
tous. Les ids et les titres des membres n’y figurent pas. Quand les groupes
du relais ne peuvent pas être lus, par exemple parce qu’il fait tourner un OAR
plus ancien, `groups` vaut `null` et `groupsNote` indique pourquoi, et que
`create_session` ne peut pas y prendre `group`.

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>Ajouté en 0.9.25</kbd> Pour les [chats d’image](#images), il dit aussi si le relais
accepte des images dans un prompt (`imageInputs`), et liste dans `imagePresets`
les préréglages qu’un prompt peut nommer : les cinq intégrés et ceux du
propriétaire.

<a id="usage"></a>

#### `usage` <kbd>Ajouté en 0.9.10</kbd>

Ce qui reste au forfait de chaque fournisseur sur un relais, comme dans [Check Usage (Vérifier la consommation)](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29), pour
qu’un agent puisse vérifier avant de lancer un travail qui coûte : par
fournisseur, un statut et ses compteurs (consommé, allocation, restant, taux
d’utilisation, heure de remise à zéro), et si une [limite d’utilisation de Claude a
mis les turns en pause](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) sur ce relais. Les fournisseurs non configurés ou non
suivis l’indiquent.
<kbd>Ajouté en 0.9.30</kbd> Tant que Copilot est [désactivé](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch)
sur le relais, la réponse n’a pas d’entrée Copilot.
<kbd>Ajouté en 0.9.25</kbd> `openaiImages` donne la dépense d’images OpenAI du relais
aujourd’hui, son [plafond journalier](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap) et ce
qui reste, par exemple `today USD 1.20 of the daily cap of USD 5.00 (24 %), USD
3.80 left`.
Les noms de compte, les adresses et les tokens ne sont
jamais inclus.

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

Liste les sessions avec `id`, `title`, `provider`, `model`, `state`, `cwd`,
l’heure de la dernière activité et un nombre de messages. `state` vaut
`running_turn`, `background_only` (l’agent a répondu, un [travail de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) tourne encore) ou
`idle` ; `tasks` liste les agents en arrière-plan et les tâches shell.

<kbd>Ajouté en 0.9.11</kbd> Une session d’un [groupe de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) a aussi `group` : son `id`,
son `name` et le `role` de la session dans le groupe, `head` ou `member`.
<kbd>Ajouté en 0.9.16</kbd> `create_session` peut placer la session qu’il crée dans un
groupe existant, et [`update_session`](#update-session) peut déplacer une session dans un groupe
ou l’en sortir. <kbd>Ajouté en 0.9.34</kbd> L’un comme l’autre ne crée un nouveau groupe
qu’avec votre [accord](#create-group-new). Renommer, dissoudre et réorganiser les
groupes restent de votre ressort.

<kbd>Ajouté en 0.9.20</kbd> Une session [en plan uniquement](#plan-only) a
`"planOnly": true`, ici et dans `read_session`.

<kbd>Ajouté en 0.9.21</kbd> Une session qui a un processus worker a `worker`, ici et dans
`read_session` : son `kind`, le `buildId` sur lequel il a démarré, et `stale`,
`true` tant qu’il exécute un autre code que ce relais. Le relais remplace un
tel worker dès que la session est inactive ; voir [Les workers après une mise
à jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle). Un relais associé
antérieur à 0.9.21 donne `buildId` à `null` et jamais `stale`. <kbd>Ajouté en 0.9.48</kbd> Tant
qu’un worker périmé attend, `worker.hold` dit pourquoi : `turn`, `question`,
`compaction`, `background`, `settle` (les quelques secondes après un turn) ou
`quiet`.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active` : en train de travailler. `recent` : les plus récentes d’abord. `all` : parcourir tout, page par page. |
| `query` | texte | | seulement les sessions dont le titre contient ce texte |
| `limit` | 1–100 | 20 | taille de page. <kbd>Ajouté en 0.9.43</kbd> Avec `scope` `all`, une page va jusqu’à la fin du groupe où se trouve sa dernière session, même au-delà de `limit`, pour qu’aucune session d’un grand groupe ne soit sautée |
| `cursor` | texte | | le `nextCursor` de la page précédente |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

Lit les messages les plus récents d’une session, avec ce qui s’y passe : son
`state`, une réponse encore en cours d’écriture (`inFlight`), et les
`pendingQuestions` qui attendent une réponse (<kbd>Ajouté en 0.9.16</kbd> chacune avec `kind` :
`ask` pour une [question non bloquante](#asks), `ask_user` pour une carte sur laquelle la session attend). <kbd>Ajouté en 0.9.11</kbd> Pour une session d’un groupe, `group`
ajoute les autres membres, jusqu’à 50, chacun avec `id`, `title`, `role`,
`state` et `archived` quand il est archivé.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `session` | id | requis | depuis `list_sessions` ou `create_session` |
| `last` | 1–50 | 10 | combien de messages récents |
| `before` | texte | | le `olderCursor` de la lecture précédente, pour remonter page par page |
| `include_activity` | true \| false | false | inclure les lignes d’activité des outils de chaque réponse |
| `max_chars` | 500–50000 | 12000 | budget de texte pour tout le résultat ; les longs messages sont coupés et marqués `truncated` |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>Ajouté en 0.9.12</kbd> Chacune des `tasks` de la session a aussi son `taskId`, `output`
(s’il y a une sortie à lire avec [`read_task_output`](#read-task-output))
et, pour une commande dont la sortie est dans un fichier, `health` :
`minutesSinceOutput`, `quiet` et `quietAfterMinutes` (le [réglage de
silence](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#quiet) du relais) tant qu’elle
tourne, et les `counts` de l’exécution de tests quand il y en a.

<a id="read-task-output"></a>

#### `read_task_output` <kbd>Ajouté en 0.9.12</kbd>

Lit la fin de la sortie d’une commande shell de fond ou d’un moniteur, la même
sortie que celle qu’affiche la [console de tâche](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#console) :
pendant que la tâche tourne, et pendant une heure après sa fin. Un agent peut
ainsi vérifier si une compilation sur un autre relais est encore occupée, est
devenue silencieuse ou a des tests en échec, sans demander à l’agent qui l’a
lancée.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `session` | id | requis | la session qui exécute la tâche |
| `task_id` | id | requis | le `taskId` des `tasks` de `read_session` |
| `lines` | 1–500 | 200 | combien des dernières lignes |

Le résultat contient `task` (description, type, début, `status` et `exitCode`),
`tail` (les lignes, en texte brut sans couleurs, une ligne répétée étant marquée
`[×N]`), `truncated` quand il y a davantage avant elles, `stall` (les minutes
depuis la dernière sortie, et `quiet` par rapport au réglage du relais) tant que
la tâche tourne, et `counts` avec l’exécuteur de tests et ses tests réussis,
échoués et ignorés quand la sortie est une [exécution de tests](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#test-runs).
Les identifiants sont masqués comme dans la console. Une `note` indique quand
seule la fin de la sortie existe, quand la sortie n’est plus là, ou quand le
processus de l’agent a été sollicité et que l’appel doit être répété dans
quelques secondes.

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

Une tâche qui ne tourne pas et ne s’est pas terminée dans la dernière heure
renvoie `REMOTE_RELAY_NOT_FOUND` ; un relais antérieur à 0.9.12 renvoie
`REMOTE_RELAY_UNSUPPORTED`.

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>Ajouté en 0.9.30</kbd>

Lit la fin du journal du worker de la session appelante elle-même, sur le relais
où elle tourne : le journal que vous montre
[**📜 Worker log**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#worker-log), avec les identifiants
masqués. Un agent peut ainsi chercher pourquoi son propre worker a signalé une
erreur sans vous demander d’ouvrir le journal.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `relay` | `"this"` | requis | seulement le relais sur lequel tourne la session |
| `lines` | 1–500 | 200 | combien des dernières lignes |

Le résultat contient `tail` (les lignes, en texte brut sans couleurs, une ligne
répétée étant marquée `[×N]`), `truncated` quand il y a davantage avant elles,
et `log` avec le fournisseur, la session, le `path` du fichier, `size` et
`lastWriteAt`, et dans `previous` le fichier précédent (`.1`) dans lequel
une relance a déplacé l’ancien journal. Un worker qui n’a encore rien écrit donne un `tail` vide,
le dossier des journaux et une `note`.

Il ne prend pas de `session` : un journal de worker n’est lu que par sa propre
conversation, donc en nommer une est refusé avec `REMOTE_RELAY_INVALID_INPUT`,
et un autre relais avec `REMOTE_RELAY_UNSUPPORTED`. On peut demander à une
session sur un autre relais de lire et de citer le sien. Il ne nécessite aucun
réglage **Agent sessions**.

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### Envoyer des prompts

<a id="send"></a>

#### `send`

Met un prompt en file dans une session existante et attend la réponse.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `session` | id | requis | |
| `text` | texte, jusqu’à 100 000 caractères | requis | le prompt |
| `wait_seconds` | 0–3600 | 120 | combien de temps attendre la réponse ; `0` rend la main aussitôt. Voir [L’attente](#waiting). |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` ajoute le prompt derrière le turn en cours, ou l’injecte dans ce turn pour le piloter là où le fournisseur le permet. `fail` refuse quand la session est occupée. |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | le mode propre de la session | [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) pour ce turn. <kbd>Ajouté en 0.9.20</kbd> Sans lui, le mode de la session reste tel quel ; auparavant, le turn tournait dans le mode de la session appelante. Refusé sur une session [en plan uniquement](#plan-only), sauf s’il vaut `plan` |
| `model` | texte | la session garde le sien | fait passer la session sur ce [modèle](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29). <kbd>Ajouté en 0.9.13</kbd> Vérifié d’abord : voir [Quels modèles sont acceptés](#models). <kbd>Ajouté en 0.9.43</kbd> Une session sans modèle propre prend le modèle que ses messages ont nommé en dernier ; s’il n’y en a aucun, un envoi vers une session Copilot est refusé (409 `CONVERSATION_MODEL_REQUIRED`, « Choose a model in ⚙ and send again. Nothing was sent. ») <kbd>Ajouté en 0.9.45</kbd> Une session Claude, Claude API ou DeepSeek sans modèle propre tourne sur son modèle figé, sinon sur sa préférence de modèle enregistrée, et l’épingle ; sans l’un ni l’autre, l’envoi est refusé avec 409 `CONVERSATION_MODEL_REQUIRED` et les modèles de ce fournisseur. Un `auto` enregistré ou figé compte là comme aucun modèle |
| `effort` | texte | la session garde le sien | [effort de raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#effort), par exemple `low`, `medium`, `high` ; l’autre relais décide si son modèle le prend. Une session DeepSeek tourne en `low`, `high` ou `max` et ramène les autres noms sur ceux-ci, `medium` sur `high` par exemple ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#reasoning-effort)) |
| `images` | jusqu’à 4 chemins absolus | aucun | <kbd>Ajouté en 0.9.25</kbd> seulement pour une [session d’image](#images) : des fichiers PNG, JPEG ou WebP sur le relais cible que le modèle modifie ou dont il part, le premier comme base |
| `image` | objet | les valeurs par défaut de la session | <kbd>Ajouté en 0.9.25</kbd> seulement pour une [session d’image](#images) : `size`, `quality`, `count`, `output_format`, `background` et `preset` pour ce turn |
| `provider` | `claude` \| `claude-api` | la session garde sa facturation | <kbd>Ajouté en 0.9.18</kbd> seulement pour une session Claude : `claude` (l’abonnement) ou `claude-api` (la clé d’API). Nommer l’autre facturation [fait basculer la session](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing) à partir de son prochain turn, en même temps que ce message. Voir [Changer de facturation](#send-billing) |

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

#### Changer la facturation d’une session Claude <kbd>Ajouté en 0.9.18</kbd>

`send` avec `provider` fait passer une session Claude de l’abonnement à la clé
Claude API, ou l’inverse, et envoie le message, en un seul appel : un
changement refusé n’envoie rien, et un message refusé ne change rien. L’autre
facturation doit être configurée sur le relais cible. La carte d’approbation,
quand il y en a une, indique `Switches billing to API key` ou
`Switches billing to subscription`.

- Un changement que le relais cible refuse revient avec
  `REMOTE_RELAY_PROVIDER_UNAVAILABLE` quand Claude API ou Claude n’y est pas
  configuré ou que le [plafond mensuel](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap) est
  atteint, et avec `REMOTE_RELAY_UNKNOWN_MODEL` quand le modèle de la session ne
  figure pas dans la liste de l’autre côté. `remoteCode` porte le code propre au
  relais, par exemple `CLAUDE_API_CAP_REACHED`.
- Un relais antérieur à 0.9.18 ne peut pas changer de facturation : l’appel est
  refusé avec `REMOTE_RELAY_UNSUPPORTED`, et rien n’est envoyé.
- Sans `provider`, la session garde sa facturation. Un `send` à une session sur
  la clé alors que le plafond est atteint est refusé, et rien n’est mis en
  file : envoyez avec `provider: "claude"` pour la faire passer sur
  l’abonnement, ou demandez à l’utilisateur de relever le plafond.

<a id="create-session"></a>

#### `create_session`

Démarre une nouvelle session et lui donne son premier prompt. La nouvelle
session ne sait rien de la conversation depuis laquelle elle a été démarrée : le
prompt doit donc se suffire à lui-même.

Prend `text`, `wait_seconds`, `mode`, `model` et `effort` comme `send`, et
les paramètres ci-dessous. Contrairement à `send`, un `mode` omis est le mode
de la session appelante.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>Ajouté en 0.9.17</kbd> \| `claude-api` <kbd>Ajouté en 0.9.18</kbd> | le fournisseur de l’appelant | doit être [activé](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#switching-on) sur le relais cible. <kbd>Ajouté en 0.9.19</kbd> L’outil accepte n’importe quel id de fournisseur ; le relais sur lequel tourne la session appelante le vérifie par rapport aux fournisseurs qu’il a maintenant, tels que [`relay_info`](#relay-info) les liste, et les nomme quand il en refuse un. Le fournisseur doit toujours être activé sur le relais cible. Une session démarrée avec 0.9.19 ou une version plus récente peut donc utiliser les fournisseurs qu’une mise à jour ultérieure ajoute, sans redémarrage. <kbd>Ajouté en 0.9.30</kbd> Là où Copilot est [désactivé](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch), un `create_session` qui y aboutit, que Copilot soit nommé ou soit le fournisseur de l’appelant, est refusé avec `REMOTE_RELAY_PROVIDER_UNAVAILABLE`, `remoteCode` `COPILOT_NOT_ENABLED` et les fournisseurs proposés. Rien d’autre n’est choisi à la place de l’agent : il nomme donc l’un d’eux |
| `model` | texte | le modèle de l’appelant quand la cible le propose pour ce fournisseur, pour Claude Cloud et les sessions d’image aussi | <kbd>Ajouté en 0.9.13</kbd> vérifié d’abord : voir [Quels modèles sont acceptés](#models). <kbd>Ajouté en 0.9.43</kbd> Quand la cible ne propose pas le modèle de l’appelant, un `create_session` sans `model` est refusé avec `REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode` `MODEL_REQUIRED` et les modèles proposés : `Name a model: <the ids on offer>. No session was created.` Aucun modèle par défaut n’est choisi ; avant 0.9.43, le modèle par défaut de la cible prenait sa place |
| `cwd` | chemin | le dossier par défaut de la cible | dossier de travail. Pas avec `claude-cloud`. |
| `repo` | `owner/repo` ou une URL GitHub | | seulement avec `claude-cloud`, et obligatoire dans ce cas : le dépôt que la session cloud [clone](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#start) |
| `branch` | nom de branche | la branche par défaut du dépôt | seulement avec `claude-cloud` |
| `title` | texte | la première ligne du prompt | titre de la session |
| `group` | un id de groupe (`grp_…`) ou un nom, jusqu’à 200 caractères | voir ci-dessous | <kbd>Ajouté en 0.9.16</kbd> un [groupe de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) sur le relais cible, où placer la nouvelle session ; <kbd>Ajouté en 0.9.34</kbd> un nouveau nom n’en crée un qu’avec votre accord. Voir [La placer dans un groupe](#create-group) |
| `planOnly` | true \| false | false | <kbd>Ajouté en 0.9.20</kbd> démarre une session [en plan uniquement](#plan-only). Sans `mode`, elle démarre en *plan* ; un autre mode est refusé et rien n’est créé |

Ce que l’agent omet suit la session dans laquelle il travaille, dans la mesure
où le relais cible le propose. <kbd>Ajouté en 0.9.25</kbd> `images` et `image` agissent comme
dans `send` et démarrent une [session d’image](#images) ; avant 0.9.25, un [chat
OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image) ne pouvait pas être démarré de cette
façon.

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

Une session Claude Cloud prend un dépôt au lieu d’un dossier :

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

Le résultat est le même que pour `send`, plus ce avec quoi la session a été
démarrée : `provider`, `model`, `mode`, `effort`, `title`, et `repo` / `branch`
pour une session cloud. <kbd>Ajouté en 0.9.16</kbd> Il contient aussi `group`, le groupe de
sessions dans lequel la nouvelle session est allée, tel que [`list_sessions`](#list-sessions) l’affiche (`id`, `name`, `role`), ou `null`.

<a id="create-group"></a>

#### La placer dans un groupe <kbd>Ajouté en 0.9.16</kbd>

Sans `group`, une session démarrée sur ce relais rejoint le groupe de la
session qui l’a démarrée, ou crée un groupe dont cette session est la tête. Une
session démarrée sur un relais associé ne va dans aucun groupe.

Avec `group`, la nouvelle session va plutôt dans ce groupe existant, sur ce
relais ou sur un relais associé. L’agent désigne le groupe par son `id`, ou par
son nom tel que [`relay_info`](#relay-info) le liste, sans tenir compte de la casse. Un `group` vide compte comme aucun.

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

Le relais recherche le groupe sur la cible avant d’afficher toute carte
d’approbation, comme il le fait pour le modèle, et la carte le nomme (`Group: Release 2.4 (grp_…)`).
Rien n’est créé quand :

- le nom correspond à plus d’un groupe. L’appel est refusé avec
  `REMOTE_RELAY_UNKNOWN_GROUP`, et `error` et `groups` listent les groupes de
  ce nom : `… Pass the id.`
- le groupe a été dissous entre la recherche et le démarrage. Même code.
- les groupes de la cible ne peuvent pas être lus. Un relais trop ancien pour
  `group` renvoie `REMOTE_RELAY_UNSUPPORTED` (`The target relay doesn't support groups on
  create_session yet: …`) ; un relais qui ne répond pas ou refuse le token
  renvoie son code habituel.

<kbd>Ajouté en 0.9.27</kbd> De la 0.9.27 à la 0.9.33, un groupe que la cible n’avait pas
n’arrêtait pas l’appel : vous seul créiez des groupes, donc la session
démarrait hors de tout groupe, et le résultat contenait `groupWarning` : `The session was created in no group: … has no session group
"Relase", and only the owner makes groups. Tell the user; name an existing
group next time (relay_info with verbose true lists them all).`
Avant la 0.9.27, un tel appel était refusé avec
`REMOTE_RELAY_UNKNOWN_GROUP`.

Quand la session a été créée mais n’a pas atterri dans le groupe demandé, le
résultat contient `groupWarning`, son `summary` se termine par `(no group: …)`,
et la `note` demande à l’agent de vous le dire. Vous pouvez alors déplacer la
session à la main.

<a id="create-group-new"></a>

#### Créer un groupe <kbd>Ajouté en 0.9.34</kbd>

Rejoindre un groupe qui existe ne demande rien de plus. Un nom qui n’est pas un
groupe là-bas n’en crée un que si vous permettez aux agents de créer des
groupes de sessions :

- **Create session groups** est sur **Always allow** dans
  [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups-setting) ;
- vous avez répondu **Allow for this session** plus tôt dans cette
  conversation ;
- ou une carte sur le turn en cours de l’agent vous demande : **Allow once**,
  **Allow for this session**, **Always allow** ou **No**. Voir
  [la carte](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups-card).

Vous répondez sur le relais où tourne l’agent, aussi pour un groupe sur un
relais associé. Sans votre accord, rien n’est créé ni démarré : l’appel est
refusé avec `403 AGENT_RIGHT_REQUIRED`, ou avec `REMOTE_RELAY_NO_ACTIVE_TURN`
quand aucun turn ne tournait pour poser la question. Un id qui n’existe pas, ou
un nom que partagent plusieurs groupes, est refusé, et rien n’est créé.

Un relais associé qui fait tourner un OAR plus ancien ne crée pas de groupes
pour les agents : la session y démarre hors de tout groupe, et `groupWarning`
le dit.

Un groupe créé par un agent disparaît dès que sa dernière session le quitte.
Renommer, dissoudre et réorganiser les groupes restent de votre ressort.

<a id="update-session"></a>

#### `update_session` <kbd>Ajouté en 0.9.16</kbd>

Modifie les réglages d’une autre session pour ses prochains turns, sans lui
envoyer de prompt, et renvoie les réglages qu’elle a maintenant et ce qui a
changé. Fonctionne sur ce relais et sur un relais associé.

| Paramètre | Type | |
|---|---|---|
| `session` | id, requis | la session à modifier |
| `model` | texte | le modèle de la session désormais. Vérifié comme pour `send` : voir [Quels modèles sont acceptés](#models). Une session Grok garde le modèle avec lequel elle a été démarrée |
| `effort` | texte | l’[effort de raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#effort) désormais ; un effort que son modèle accepte. Pas pour Claude Cloud |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | le [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) de la session |
| `auto_compact_window` | tokens, ou `0` | la [fenêtre de compactage auto](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#slider) : 100 000, 150 000, 200 000, 300 000, 500 000 ou 1 000 000 ; un autre nombre va à la plus proche, et `0` est la valeur par défaut du modèle |
| `title` | texte | le nouveau titre |
| `group` | id ou nom de groupe, ou `"none"` | déplace la session dans ce [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) ; <kbd>Ajouté en 0.9.34</kbd> un nom que le relais n’a pas ne crée un groupe qu’avec votre accord, comme pour [`create_session`](#create-group-new) ; `"none"` (ou `null`) sort la session de son groupe |
| `thinking_enabled` | true \| false | si une session Claude utilise le thinking lors de ses prochains turns ([thinking](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#thinking-control)) |
| `thinking_display` | `summarized` \| `omitted` | si le texte du thinking d’une session Claude s’affiche dans le fil de la conversation |
| `cwd` | chemin | le dossier de travail de la session. Sa CLI y redémarre |
| `planOnly` | true \| false | <kbd>Ajouté en 0.9.20</kbd> `true` met la session [en plan uniquement](#plan-only), avec `mode: "plan"` sauf si elle est déjà en *plan*. `false` ne compte qu’accompagné d’un autre mode |
| `keepAwake` | true \| false | <kbd>Ajouté en 0.9.48</kbd> `true` garde le worker de la session en marche quand le relais [arrête les workers inactifs](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#idle-stop) ; `false` laisse l’arrêt sur inactivité s’appliquer de nouveau. Ne le posez que si l’utilisateur le demande, ou sur une session que vous avez démarrée et qui doit continuer de tourner. `list_sessions` et `read_session` montrent `"keepAwake": true` |
| `image` | objet | <kbd>Ajouté en 0.9.25</kbd> les valeurs par défaut propres d’une [session d’image](#images) : `size`, `quality`, `count`, `output_format`, `background`. Les champs nommés remplacent les valeurs par défaut ; `auto`, `1` et `png` en rétablissent une. Pas de `preset` : un préréglage vaut pour un turn |

Il faut au moins un réglage. Tout autre argument est refusé et rien n’est
modifié. `mayCreateSessions` ne fait pas partie des réglages : `Whether a session may
start sessions is the owner's setting alone.`

<kbd>Ajouté en 0.9.46</kbd> `update_session` est le seul moyen pour un agent de changer le
mode, le modèle, l’effort, la fenêtre de compactage auto ou le thinking
d’une session : la route qu’utilise la zone de saisie du navigateur
(`PATCH /api/conversation/:id/preferences`) répond 403
`AUTH_RELAY_TOOL_REQUIRED` au token d’un agent.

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

Un changement de dossier indique aussi si la CLI a été redémarrée
(`relaunched`). Un
appel qui ne changerait rien renvoie `changed: []` et ne demande rien à
personne. `note` porte ce que l’agent doit savoir, par exemple une fenêtre
ramenée à la plus proche, ou que la fenêtre et le thinking ne s’appliquent
qu’aux sessions Claude (<kbd>Ajouté en 0.9.18</kbd> sessions Claude API comprises) et ne
changent rien chez un autre fournisseur. <kbd>Ajouté en 0.9.17</kbd> Une session DeepSeek reçoit aussi cette note, mais
la fenêtre y prend bien effet, et `0` y signifie 400 000 tokens ;
`thinking_enabled` non, car une session DeepSeek utilise toujours le thinking.

**Qui peut modifier quoi.** Un agent ne modifie librement qu’une session que sa
propre conversation a démarrée : sur ce relais, ou sur un relais associé quand
ce relais-là a enregistré cette conversation comme celle qui l’a démarrée. Toute
autre session, la vôtre, celle d’un autre agent ou celle qui a démarré l’agent,
demande d’abord votre **Allow**. Une carte de question demande une fois par
conversation et par relais, nomme la session et liste la modification
(`Model: … · Effort: … · Group: …`) ; **Allow** couvre les modifications
ultérieures de cette conversation sur de telles sessions de ce relais-là. **Deny**
refuse l’appel avec `REMOTE_RELAY_PERMISSION` ; une conversation sans turn en
cours dans lequel demander reçoit `REMOTE_RELAY_NO_ACTIVE_TURN`. L’autre relais
applique lui-même la même règle. Un agent ne modifie jamais la conversation dans
laquelle il tourne. Dans les modes *ask* et *plan*, la carte habituelle d’une
action d’écriture s’applique en plus.

**Avant toute modification**, le relais vérifie l’appel entier sur la cible :
le modèle et l’effort, le groupe, le dossier, et s’il faut vous demander. Un
modèle inconnu, un id de groupe inconnu, un nom de groupe qui correspond à deux
groupes, un dossier que le relais n’a pas le droit d’utiliser, ou un nouveau
dossier pour une session occupée font refuser l’appel avant toute carte, et
rien n’est modifié.

**Groupes.**

- <kbd>Ajouté en 0.9.34</kbd> Un groupe existant est rejoint librement. Un nouveau nom ne
  crée un groupe qu’avec votre accord, comme pour
  [`create_session`](#create-group-new) ; sans lui, rien ne change :
  `403 AGENT_RIGHT_REQUIRED`. De la 0.9.27 à la 0.9.33, un nouveau nom était
  refusé avec `403 AUTH_PERSON_REQUIRED`, et avant la 0.9.27 il créait un
  nouveau groupe. Un id de groupe inconnu est refusé avec
  `REMOTE_RELAY_UNKNOWN_GROUP`.
- <kbd>Ajouté en 0.9.34</kbd> Un relais associé qui fait tourner un OAR plus ancien ne crée
  pas de groupes pour les agents : déplacer une session de ce relais dans un
  groupe qu’il n’a pas est refusé, et rien ne change.
- Un groupe que vous avez créé n’est jamais supprimé de cette façon. Quand un
  agent en retire la dernière session, le groupe reste et s’affiche dans votre
  barre latérale comme **group · empty** (groupe · vide) : renommez-le ou
  dissolvez-le depuis son menu, ou laissez un agent le nommer à nouveau. Rien ne
  le supprime de lui-même.
- Un groupe formé quand un agent a démarré des sessions disparaît dès qu’il est vide.

**Le dossier.** Un nouveau `cwd` redémarre la CLI de la session dans ce
dossier. Il est refusé avec `REMOTE_RELAY_BUSY` tant qu’un turn y est en file ou
en cours, ou qu’une tâche de fond tourne : `The session cannot move to another folder now: …`.
Le dossier doit être un dossier que le relais a le droit d’utiliser. Une
session qui n’a pas encore démarré garde le dossier pour son premier démarrage.
Si la CLI ne redémarre pas, le dossier est quand même enregistré pour son
prochain démarrage, et la réponse le dit. Pas pour Claude Cloud, qui travaille
sur un clone de son dépôt.

**Le mode** réglé ainsi dure jusqu’au prochain `update_session` qui nomme un
autre mode. <kbd>Ajouté en 0.9.20</kbd> Un `send` qui nomme un mode n’exécute que ce turn
dans ce mode ; sans `mode`, il laisse le mode de la session tel quel.
Avant 0.9.20, un `send` sans `mode` transmettait le mode propre de l’appelant.

<a id="session-tools"></a>

#### Les outils d’une session <kbd>Ajouté en 0.9.46</kbd>

`create_session` et `update_session` acceptent `tools` : une table de
`relay_tool`, `preview` et des types intégrés (`builtin.shell`,
`builtin.edit`, `builtin.read`, `builtin.web`, `builtin.subagents`,
`builtin.skills`), chacun à `true` ou `false` (`null` : selon les valeurs par
défaut), ou `"default"` pour tous. C’est la même sélection que
l'[onglet 🧰 Tools](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#tools) de la session.

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **Jamais au-delà des valeurs par défaut.** Les valeurs par défaut du relais
  cible (fournisseur, sinon global, sinon activé ; voir
  [Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#tools)) sont le plafond : `true`
  pour un outil qu’elles désactivent est refusé avec 403
  `TOOL_ABOVE_DEFAULT`, et rien ne change. `false` et `"default"` passent
  toujours.
- **Les clés qu’un fournisseur ne peut pas basculer** (`builtin.skills` de
  Cursor, les types intégrés de Grok) sont enregistrées mais ne changent
  rien ; la réponse les nomme dans `toolsIgnored`.
- **Relais plus anciens.** Vers un relais associé sans `toolKeys` dans
  [`relay_info`](#relay-info) (un OAR plus ancien), l’appel continue sans
  `tools` et répond `toolsWarning`.
- **Le lire.** `list_sessions` et `read_session` montrent `tools` quand l’un
  est désactivé, et `toolsSetBy`, la session de l’agent qui l’a réglé.

<a id="plan-only"></a>

#### Sessions en plan uniquement <kbd>Ajouté en 0.9.20</kbd>

`planOnly: true` verrouille une session en *plan* face aux agents. Les agents
ne le posent que si vous le demandez ; le mode *plan* seul ne le pose jamais.
Vous le voyez sous la forme **Plan 🔒** dans le libellé de la zone de saisie et
dans son champ **Mode**, et pouvez le
lever à tout moment dans la boîte de dialogue de la session, voir
[Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#plan-only).

- **Le poser.** `create_session` avec `planOnly: true` et sans `mode` démarre
  en *plan* ; avec un autre mode, il est refusé avant que quoi que ce soit ne
  soit créé. `update_session` avec `planOnly: true` le pose sur une session
  existante, avec `mode: "plan"` sauf si la session est déjà en *plan*.
- **Tant qu’il est posé**, un `send` ou un `update_session` qui nomme un autre
  mode est refusé avec le code `plan_only` (HTTP 409), et rien n’est mis en
  file ni modifié. Le refus intervient avant toute carte d’approbation. Pour
  `update_session`, la raison se lit :

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  Pour `send`, l’erreur nomme la session et son relais, et indique d’envoyer
  sans `mode`, de lever d’abord `planOnly` avec `update_session`, ou de
  demander à l’utilisateur.

  Un `send` sans `mode` tourne dans le mode enregistré de la session.
- **Le lever.** `planOnly: false` ne compte que dans le même `update_session`
  qui nomme un mode autre que *plan* :

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  Seul, ou avec `mode: "plan"`, il est ignoré. Sur une session en plan
  uniquement, la réponse indique alors `planOnly unchanged: clear it in the same call as the new
  mode.` Un client qui envoie chaque propriété à `false` ne peut donc pas
  faire tomber le verrou.
- **Relais plus anciens.** Un `create_session` avec `planOnly` vers un relais
  antérieur à 0.9.20 crée la session sans le verrou et le signale dans
  `planOnlyWarning`. Un relais en 0.9.19 envoie encore le mode de son appelant
  avec chaque `send` : un `send` venant d’un appelant en 0.9.19 qui n’est pas
  en *plan* vers une session en plan uniquement est donc refusé.

Si une étape échoue après que d’autres ont été écrites, la réponse liste quand
même dans `changed` ce qui a été écrit. Une page ouverte affiche toutes les
modifications d’un coup. Un relais qui fait tourner un OAR plus ancien renvoie
`REMOTE_RELAY_UNSUPPORTED`.

<a id="models"></a>

#### Quels modèles sont acceptés <kbd>Ajouté en 0.9.13</kbd>

Un `model` dans `send` ou `create_session` est vérifié par rapport à la liste
que **New Chat** (Nouveau chat) propose pour le fournisseur sur le relais cible, la même liste
que celle qu’affiche [`relay_info`](#relay-info) avec `provider`, avant toute carte
d’approbation. Un modèle qui n’y figure pas est refusé avec
`REMOTE_RELAY_UNKNOWN_MODEL`, et rien n’est créé ni envoyé :

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

Le résultat contient aussi `suggestions`, les correspondances proches, et
`models`, les ids valides. Avant 0.9.13, un tel id créait une session sur un
autre modèle, que les appels `send` suivants avec cet id ne pouvaient pas
atteindre.

<kbd>Ajouté en 0.9.19</kbd> Les ids de modèle de Copilot utilisent des points : `claude-opus-5.5`, et non le `claude-opus-5-5` de Claude. Copilot refuse l’id d’un autre fournisseur avant de créer quoi que ce soit : avec `COPILOT_MODEL_UNAVAILABLE` et la correspondance la plus proche ou, dans `create_session`, avec le code du seul autre fournisseur qui liste cet id, comme `CLAUDE_PROVIDER_REQUIRED`. Une session Copilot ne passe jamais à un autre fournisseur à cause du nom de son modèle.

| L’agent passe | Ce qui tourne |
|---|---|
| Un id de la liste, quelle que soit la casse | Ce modèle, avec la casse de la liste |
| `opus`, `sonnet` ou `haiku` (Claude) | Le modèle Claude listé le plus récent de ce nom. Avec `[1m]`, sa variante à long contexte quand elle est listée |
| Un id Copilot avec son effort, comme `gpt-5.4-high` | `gpt-5.4` avec l’effort `high`, quand la liste propose cet effort pour le modèle. Un `effort` passé en plus l’emporte |
| `auto` | Transmis tel quel |

Quand le modèle qui tourne diffère de celui demandé, le `modelNote` du résultat
le signale. Quand le relais cible n’a pas encore de liste pour le fournisseur
(sa découverte des modèles n’a pas tourné ou a échoué), le modèle passe sans
vérification et `modelNote` le signale aussi. Un relais refuse aussi un modèle
Copilot inconnu quand l’agent d’un autre relais y démarre une session.

<a id="images"></a>

#### Sessions d’image <kbd>Ajouté en 0.9.25</kbd>

Une session d’image est un [chat OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image) :
le fournisseur `openai` avec un modèle `gpt-image-*` ou `dall-e-*`.
`create_session` avec le fournisseur `openai`, `images` ou `image` et sans
`model` <kbd>Ajouté en 0.9.43</kbd> prend le modèle de la session appelante seulement quand
ce modèle fait des images ; sinon il est refusé avec
`REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode: "MODEL_REQUIRED"` et les modèles
d’image proposés, et aucune session n’est créée. Avant 0.9.43, il démarrait sur
le modèle d’image par défaut du relais (voir [En démarrer
un](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-start)), et un relais sans modèle
`gpt-image-*` le refusait avec `remoteCode: "OPENAI_IMAGE_NO_MODEL"`.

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

**`image`**, pour un turn, par-dessus les valeurs par défaut de la session :

| Champ | Valeurs |
|---|---|
| `size` | `auto`, ou `WIDTHxHEIGHT` comme `1536x1024`, dans les limites du modèle : voir [le tableau](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-composer) |
| `quality` | `auto`, `low`, `medium`, `high` ; `xhigh` et `max` sur les modèles `gpt-image-2.5` et `2.6` ; `standard` ou `hd` sur `dall-e-3` |
| `count` | 1 à 4 (`dall-e-3` : 1). Par défaut 1 |
| `output_format` | `png` (par défaut), `webp` ou `jpeg` ; `gpt-image-*` seulement |
| `background` | `auto` (par défaut), `transparent` (avec `png` ou `webp`) ou `opaque` ; `gpt-image-*` seulement |
| `preset` | un nom de `imagePresets` dans [`relay_info`](#relay-info). Les valeurs par défaut de la session sont en dessous, et les champs nommés à côté l’emportent sur lui. Un nom inconnu est refusé avec la liste, et rien n’est envoyé |

Chaque champ est vérifié par rapport au modèle de la session avant tout envoi.
`update_session` avec `image` règle les valeurs dont partent les turns de la
session.

**`images`**, les images dont partir : jusqu’à 4 chemins absolus sur le relais
cible, en liste ou un chemin en texte, chacun un fichier PNG, JPEG ou WebP de
20 Mo, 16 384 pixels de côté et 64 mégapixels au plus. Le relais cible les lit
lui-même et n’accepte que :

- des fichiers dans le dossier de travail de la session, tel qu’il était avant
  le message : un `cd` dans le même message ne compte pas ;
- des images qu’une session de ce relais a générées, archivées comprises.

Il suit les liens jusqu’au vrai fichier et refuse un lien qui mène ailleurs. Il
ne lit jamais son propre dossier de données, les envois, sa base de données ou
son fichier de configuration, les chemins réseau (`\\host\share`), ni un
fichier dont les premiers octets ne sont pas du PNG, du JPEG ou du WebP, quoi
que dise son nom (ni un PNG ou WebP animé). Un chemin donné deux fois, ou deux
copies d’un fichier, comptent une fois. Un refus nomme la raison et n’envoie
rien : `REMOTE_RELAY_INVALID_INPUT` avec `remoteCode: "IMAGE_INPUT_REFUSED"`.

- `images` ou `image` avec un autre fournisseur, ou pour un modèle qui ne crée
  pas d’images, est refusé avant toute création.
- Les chemins sont vérifiés par rapport au dossier de la nouvelle session, donc
  avec `create_session` la session existe déjà à ce moment-là : un chemin refusé, un préréglage
  ou une option que le modèle n’accepte pas la laissent sans son premier prompt, la réponse la nomme, et un
  `send` vers elle continue à partir de là. Les options de forme incorrecte,
  comme un `count` de 5, un format inconnu ou une taille mal formée, sont
  refusées avant toute création.

**La réponse** (`send`, `create_session`, `wait`, `read_session`) liste les
images du turn sous la forme `images: [{ path, width, height, mime }]`, avec les
chemins des fichiers sur ce relais, qu’un `send` ultérieur peut joindre pour
itérer. Quand le modèle n’a écrit aucun texte, le texte de la réponse est une
ligne comme `1 image · 1536x1024 · gpt-image-2`, avec le coût à la fin quand le
relais le connaît. Les aperçus n’atteignent jamais les agents.

**Échecs.** Un appel d’image en échec est essayé au plus deux fois, et la note
dit s’il a pu être facturé : l’agent ne réessaie donc que si vous acceptez le
coût ; voir [Quand une requête échoue](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-failures).

**Le plafond journalier.** Les turns d’image comptent dans le [plafond
journalier](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap) du relais. Une fois atteint,
`send` est refusé (`Nothing was sent.`), et `create_session` pour une session
d’image en temps normal avant que la session soit créée (`No session was created.`), avec
`REMOTE_RELAY_PROVIDER_UNAVAILABLE` et `remoteCode:
"OPENAI_IMAGE_DAILY_CAP_REACHED"` ; un turn déjà dans la file se termine sur
cette note. Si le relais ne peut pas lire la dépense, ou met plus de 5 s à le
faire, la session est créée d’abord et le refus arrive à l’envoi. L’agent est invité à vous demander d’autoriser davantage pour la
journée, ce qu’il ne peut pas faire lui-même. [`usage`](#usage) montre la
dépense.

**Relais appairés.** Le relais cible doit tourner en 0.9.25 ou plus récent
(`imageInputs: true` dans `relay_info`) ; avec un plus ancien, `images` et
`image` sont refusés avant toute création, tout envoi ou tout changement, avec
`REMOTE_RELAY_UNSUPPORTED`.

<a id="wait"></a>

#### `wait`

Continue d’attendre une réponse que `send` ou `create_session` n’a pas obtenue
à temps.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `session` | id | requis | |
| `message_id` | id | requis | le `message_id` renvoyé par `send` ou `create_session` |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### L’attente et ce qui revient

`send`, `create_session` et `wait` attendent la réponse aussi longtemps que
l’agent le demande dans `wait_seconds`, jusqu’à **Longest wait per tool call** (Attente maximale par appel d’outil) sur
le relais où tourne l’agent (**Settings → Relays → Agent sessions**) : 10 minutes par défaut, réglable de 2 à 60 minutes. Quand un appel a demandé plus
que ce que le relais permet, le résultat le dit dans une `note`. Quand le temps
est écoulé, l’agent reçoit ce qu’il y a jusque-là et peut rappeler `wait`.
<kbd>Ajouté en 0.9.28</kbd> Une réponse que l’agent n’a pas attendue n’est pas perdue : elle
arrive plus tard d’elle-même dans la conversation de l’agent, comme
[réponse tardive](#late-replies).

Un turn qui attend compte quand même dans **Max turn duration** (Durée maximale d’un turn) sous **Settings →
General** (Réglages → Général).

Le `status` du résultat indique où en est l’autre session :

| `status` | Signification |
|---|---|
| `queued` | Le prompt est accepté, rien ne tourne encore. C’est aussi ce que renvoie `wait_seconds: 0`. |
| `running` | Le temps était écoulé alors que le turn tournait encore (`progress` contient la réponse jusque-là et son activité), ou l’agent a répondu mais continue de travailler en arrière-plan (`reply` contient sa dernière réponse). |
| `waiting_for_answer` | L’autre agent a posé une question. `pendingQuestions` la liste avec son `id`, son texte et ses options. |
| `done` | Terminé. `reply` contient la réponse. |
| `failed` | Le turn a échoué ; la réponse est le texte d’échec du relais. |
| `stopped` | Le turn a été arrêté avant de répondre. |
| `cancelled` | Rien n’est en file ni en cours, et il n’y a pas de réponse. |
| `duplicate` | L’autre relais a pris le message pour la répétition d’un message qu’il a déjà. |

Chacun de ces résultats porte `session` et `message_id`, ainsi que `openUrl`, un
lien qui ouvre la session, quand le relais en a un.

<a id="late-replies"></a>

#### Réponses tardives <kbd>Ajouté en 0.9.28</kbd>

Un prompt envoyé avec `send` ou `create_session` reste ouvert jusqu’à ce qu’une
attente remette à l’agent son issue : `done`, `failed`, `stopped` ou
`cancelled`. Quand aucune ne le fait, parce que l’agent a envoyé avec
`wait_seconds: 0`, que son attente s’est écoulée ou que son appel d’outil a été
abandonné, le relais sur lequel tourne l’agent cherche lui-même la réponse,
avec les mêmes lectures qu’un `wait`. Il remet la réponse dans la conversation
de l’agent sous la forme de l’événement du relais `late_reply`, comme
[arrivent les événements](#delivery) : comme nouveau turn quand l’agent est
inactif, injectée dans un turn en cours là où le fournisseur le permet, comme
turn suivant sinon. Il ne faut aucun abonnement, et on ne peut pas s’y abonner.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **La réponse** est ce qu’un `wait` aurait renvoyé : celle d’un prompt injecté,
  la dernière relance d’un agent en arrière-plan une fois son travail terminé,
  jusqu’à 8 000 caractères, et les chemins des images qu’il a produites. Pour un
  turn arrêté ou en échec, la première ligne le dit à la place de « its reply
  follows ». Un `wait` appelé après le départ de la réponse tardive répond
  quand même, avec la `note` *Also delivered to your conversation as a late
  reply at HH:MMZ.*
- **Les accusés de réception ne réveillent personne.** Une réponse de
  80 caractères au plus qui commence par `[ack]`, ou qui n’est faite que de mots
  comme « ok », « received », « noted », « thanks », « got it », « erhalten »,
  « danke », « verstanden » ou « alles klar », arrive sous la forme d’une ligne
  `ack` avec le prochain message d’événement du relais de l’agent, ou est
  abandonnée au bout d’un jour. De même pour un prompt qui n’a pas reçu de
  réponse là-bas (annulé) ou dont la session n’existe plus. Une réponse plus
  longue est une réponse tardive comme une autre, `[ack]` ou non.
- **Un seul saut.** La réponse tardive n’est pas un prompt. Ce que l’agent y
  répond ne va nulle part, et le turn qu’elle lance n’avertit aucun agent qui
  surveille. Pour répondre, l’agent rappelle `send`, ce qui compte pour le
  garde-fou anti-boucle comme n’importe quel prompt.
- **En combien de temps.** Depuis une session de ce relais, elle arrive dès la
  fin de ce turn. Pour un relais associé, ce relais demande dans les
  15 secondes tant que le prompt est récent, puis chaque minute jusqu’à
  2 heures, toutes les 5 minutes jusqu’à un jour et toutes les 30 minutes
  jusqu’à 7 jours, puis abandonne. Seul le relais de l’expéditeur agit, si bien
  que l’autre relais peut tourner dans n’importe quelle version.
- **Pas de `turn_end` pour elle.** Un agent abonné à la session à laquelle il a
  envoyé le prompt ne reçoit pas le `turn_end` de ce turn : la réponse tardive
  porte toute la réponse.
- **Personne à qui la remettre.** Une réponse tardive destinée à une
  conversation compactée va à la conversation qui lui a succédé. Quand la
  conversation de l’expéditeur a été archivée ou supprimée, une session de ce
  relais qui a répondu reçoit une fois l’événement du relais
  `reply_undelivered`, une ligne qui se termine par *reached nobody: that
  session was archived.* (ou *deleted.*). La session d’un relais associé n’est
  pas prévenue ; ce relais le note dans son journal.

<a id="steering"></a>

### Piloter une autre session

<a id="answer-question"></a>

#### `answer_question`

Répond à une [carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) qui attend dans une autre session. Les agents ont
pour consigne de vous demander d’abord, sauf si vous leur avez dit de décider
eux-mêmes.

| Paramètre | Type | |
|---|---|---|
| `question_id` | id, requis | l’`id` tiré de `pendingQuestions` |
| `choices` | liste de libellés d’options, jusqu’à 50 | pour une question à options |
| `answer` | texte | une réponse libre |

<kbd>Ajouté en 0.9.27</kbd> **Refusé pour toute question.** Vous seul répondez aux cartes de question,
aux questions non bloquantes, aux cartes d’approbation, aux Safety checks et aux cartes de plan, sur ce relais et sur un
relais associé. L’appel répond *Only the person can answer questions; ask them
in the relay UI* (`403 AUTH_PERSON_REQUIRED`) ; un relais associé le refuse
aussi. L’agent doit vous dire quelle question attend, pour que vous y répondiez
dans sa session ou dans l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox). La suite
décrit l’action telle qu’elle était avant 0.9.27, et comme un relais d’une
version plus ancienne la traite encore.

L’un de `choices` et `answer` est requis. Un agent ne peut pas répondre à sa
propre question, ni à la carte d’approbation d’un relais : celles-là vous
reviennent.
<kbd>Ajouté en 0.9.16</kbd> Il ne peut pas non plus répondre à une [question non bloquante](#asks) : `answer_question` la refuse
avec `REMOTE_RELAY_FORBIDDEN` avant d’appeler qui que ce soit.
<kbd>Ajouté en 0.9.22</kbd> Ni à un [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check) :
il est absent de `pendingQuestions`, et `answer_question` le refuse, car c’est
à l’utilisateur d’y répondre.

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

Arrête le turn qui tourne dans une session, comme le fait [**Stop**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stop) (Arrêter) dans l’interface. Le
résultat indique si un arrêt a été demandé ou si rien ne tournait.

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

[Archive](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive) une session.

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>Ajouté en 0.9.44</kbd> Les cartes sans réponse de la session sont conservées, et la
réponse dit combien (« 2 unanswered cards kept »). Une carte conservée quitte
l’Inbox, peut encore recevoir une réponse, et la session archivée n’est pas
réveillée. Les réservations de tranches de la session prennent fin, sur un
relais associé dès que ce relais répond ; voir
[Libérer une réservation](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#release-claim).

<a id="watching"></a>

### Surveiller des sessions

<kbd>Ajouté en 0.9.10</kbd> Au lieu de redemander encore et encore, un agent peut [s’abonner à
des sessions](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) et être réveillé quand quelque chose s’y passe. Cela fonctionne sur ce relais
(avec les sessions d’agent activées) et sur un relais associé.

Un abonnement ne fait que notifier. Il n’approuve rien et ne répond à rien ; ce
que demande un événement est décidé comme avant, par vous ou par l’agent dans
les limites de ce qu’il peut faire de toute façon.

<a id="subscribe"></a>

#### `subscribe`

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `sessions` | jusqu’à 50 ids de session, ou `["all"]` | requis | `all` désigne toutes les sessions du relais, y compris celles créées plus tard |
| `events` | liste de [noms d’événements](#events) | tous sauf `task_started` et `task_finished`, avec `subagent_finished` | <kbd>Ajouté en 0.9.13</kbd> voir [Les événements par défaut](#default-events) |
| `once` | true \| false | false | mettre fin à l’abonnement après son déclenchement. Avec `match` : après la première correspondance. |
| `match` | expression régulière, jusqu’à 200 caractères, insensible à la casse | | une réponse `turn_end`, ou la description et le résumé d’une tâche, doivent correspondre, de même que l’action, le libellé ou le titre de carte d’un événement `board_settled` ; les autres événements passent |
| `stalled_minutes` | 1–1440 | 15 | minutes de silence, pendant que du travail tourne, avant `stalled` |
| `heartbeat_minutes` | 1–1440 | aucun | ajoute un signal de vie à cette fréquence tant qu’un turn ou une tâche surveillés tournent, pour que l’agent qui surveille sache que sa surveillance fonctionne |
| `digest_minutes` | 1–1440 | aucun | <kbd>Ajouté en 0.9.16</kbd> rassemble les événements de l’abonnement en un message toutes les N minutes. Voir [Moins de réveils](#subscribe-options) |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | aucun | <kbd>Ajouté en 0.9.16</kbd> retient les événements de l’abonnement dans cette plage quotidienne et les remet quand elle se termine |
| `exclude` | jusqu’à 50 ids de session | aucun | <kbd>Ajouté en 0.9.16</kbd> seulement avec `sessions: ["all"]` : les sessions que l’abonnement laisse de côté. Un texte séparé par des virgules fonctionne aussi |
| `relay` | nom de relais | `this` | |

Une conversation peut détenir 20 abonnements à la fois. La propre conversation
de l’agent n’est jamais surveillée.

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

#### Moins de réveils <kbd>Ajouté en 0.9.16</kbd>

Chaque réveil est un turn complet de l’agent qui surveille. Trois options de
`subscribe` permettent d’en demander moins. `question_asked`, `question_answered`
et `error` ne sont jamais retenus par aucune d’elles ; tous les autres
événements le sont, `task_failed`, `stalled` et `all_idle` compris.

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`.** Les événements de l’abonnement sont rassemblés et
  arrivent en un seul message toutes les N minutes : le premier au plus tôt N
  minutes après la création de l’abonnement, chacun des suivants N minutes après
  le précédent. Le message dit
  `Digest of 4 events (subscription sub_… every 30 min; questions and errors
  come at once):`. Un récapitulatif d’un seul événement se lit comme cet
  événement.
- **`quiet_hours`.** Une plage quotidienne en heure locale, dans un fuseau
  horaire IANA. `from` et `to` sont des heures de la journée (`HH:MM`, de `00:00`
  à `23:59`) et doivent être différentes ; la plage peut passer minuit. Ce qui
  se passe dedans attend et arrive en un seul message à la fin de la plage, avec
  la ligne `Held during quiet hours
  (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has
  ended; questions and errors came at once.` Aucun signal de vie n’est produit
  dans la plage. Un événement qu’un récapitulatif remettrait dans la plage est
  reporté à sa fin.
- **`exclude`.** Un abonnement à toutes les sessions (`all`) ignore ces
  sessions, y compris pour `all_idle`, `stalled` et le signal de vie. Avec une
  liste de sessions, il est refusé : `exclude goes with sessions ["all"] only; a list of sessions names
  what it watches`.

**Changements d’heure.** La plage suit l’horloge du fuseau horaire. La nuit où
l’on recule les horloges et où `to` survient deux fois, la plage se termine la
première fois et n’est pas rouverte pendant l’heure répétée. La nuit où l’on
avance les horloges et où `to` est sauté, elle se termine au moment du saut.
Une limite connue : un `from` situé dans l’heure répétée ouvre la plage au
premier passage, et au second passage, les minutes avant `from` comptent comme
en dehors de la plage.

Une valeur erronée est refusée avec ce qui ne va pas, par exemple `quiet_hours from and
to must be times of day as "HH:MM" (00:00 to 23:59)`, `quiet_hours from and to
must differ`, ou `quiet_hours tz "Berlin" is not an IANA time zone (for example
"Europe/Berlin", "America/New_York", "UTC")`. Un `quiet_hours` dont tous les
champs sont vides compte comme aucun.

- **Avec `once`.** L’événement qui met fin à un abonnement à usage unique
  respecte quand même son récapitulatif et ses heures calmes : l’abonnement se
  termine aussitôt, l’événement arrive quand ils le permettent.
- **Plusieurs abonnements.** Un événement pris par plusieurs abonnements de
  l’agent qui surveille part dès que le premier d’entre eux le laisse partir ;
  un abonnement sans options le laisse partir aussitôt.
- **Le plafond horaire** de 20 réveils s’applique en plus des options ([Comment
  arrivent les événements](#delivery)).
- Les événements retenus, et leur échéance, survivent à un redémarrage du
  relais.
- La [carte d’approbation](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#approval) nomme les options (`digest every 30 min`, `quiet
  23:00–06:00 Europe/Berlin`, `except 1 it leaves out`).

**Pas d’écho des propres prompts de l’agent qui surveille.** Quand l’agent qui
surveille envoie lui-même un prompt à une session avec [`send`](#send) ou [`create_session`](#create-session) et récupère la
réponse terminée par cet appel ou par un [`wait`](#wait) ultérieur, le `turn_end` de ce turn ne le réveille pas une seconde
fois ; tant qu’il attend encore, le `turn_end` est retenu. Les erreurs et les
questions de ce turn arrivent quand même. <kbd>Ajouté en 0.9.28</kbd> Un prompt qu’il n’a
pas attendu (`wait_seconds: 0`, ou une attente qui s’est écoulée) apporte sa
réponse sous la forme d’une [réponse tardive](#late-replies) au lieu d’un
`turn_end`. Avant 0.9.28, un tel prompt le réveillait avec `turn_end`.

<a id="events"></a>

#### Événements

| Événement | Se déclenche quand | Contient |
|---|---|---|
| `question_asked` | une [question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) ou une approbation attend une réponse ; <kbd>Ajouté en 0.9.16</kbd> aussi une [question non bloquante](#asks), marquée comme ne bloquant pas cette session | la question, ses options et son `question_id` |
| `question_answered` | <kbd>Ajouté en 0.9.16</kbd> vous avez répondu à une [question non bloquante](#asks) ou l’avez ignorée. Pas nommé dans `events` : un abonnement qui prend `question_asked` le prend aussi, et la conversation qui a posé la question le reçoit toujours, sans abonnement | `question_id`, la question, votre réponse, l’option, ou le fait que vous l’avez ignorée, et le relais sur lequel vous avez répondu (`via`) |
| `error` | un turn a échoué, une [limite d’utilisation](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) a été atteinte, ou le processus de l’agent de la session s’est arrêté brutalement | le type et le message |
| `turn_end` | une session a répondu | le début de la réponse |
| `task_started` | un [agent en arrière-plan ou une tâche shell](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) a démarré. Seulement s’il est nommé dans `events`. | la description de la tâche |
| `task_finished` | un agent en arrière-plan ou une tâche shell s’est terminé. Seulement s’il est nommé dans `events`. | description, résultat, résumé |
| `subagent_finished` | <kbd>Ajouté en 0.9.13</kbd> un subagent en arrière-plan s’est terminé. Sa ligne dans le message indique `task_finished` | description, résultat, résumé |
| `task_failed` | un agent en arrière-plan ou une tâche shell a échoué | description, résultat, résumé |
| `stalled` | une session est restée silencieuse pendant `stalled_minutes` alors que du travail tourne encore | les minutes de silence |
| `all_idle` | plus aucun turn ni aucune tâche ne tourne dans les sessions surveillées | |
| `board_settled` | <kbd>Ajouté en 0.9.20</kbd> vous avez réglé une [carte de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) de la session avec l’un de ses boutons, **Stop here** (S’arrêter ici) compris | `boardId`, `boardType`, `action`, `actionLabel`, `title` et `queuedMessageId`, ce dernier à `null` pour **Stop here** |
| `browser_tab_shared` | <kbd>Ajouté en 0.9.39</kbd> vous avez partagé un onglet dans un navigateur lié à ce relais. Seulement s’il est nommé dans `events` ; n’a pas besoin de `sessions`. <kbd>Ajouté en 0.9.41</kbd> Seulement tant que **Agents may use linked browsers** (Les agents peuvent utiliser les navigateurs liés) est activé sur ce relais : voir [Événements d’onglet](#browser) | la liaison, l’id de l’onglet, son adresse, son titre, son site et son mode |
| `browser_tab_unshared` | <kbd>Ajouté en 0.9.39</kbd> un onglet n’est plus partagé. Seulement s’il est nommé dans `events` ; n’a pas besoin de `sessions` | comme ci-dessus, et `reason` : `closed`, `paused`, `expired` ou `disconnected` |
| `pipeline_changed` | <kbd>Ajouté en 0.9.45</kbd> une exécution du pipeline nommé a été mise en file, a démarré, s’est mise en attente, a repris ou s’est terminée. Seulement s’il est nommé dans `events`, avec `pipeline` (ce relais seulement) ; n’a pas besoin de `sessions` | l’id et le numéro de l’exécution, son état, qui a agi, et `parentRun` pour une exécution qu’une autre exécution a appelée |
| `pipeline_step_changed` | <kbd>Ajouté en 0.9.45</kbd> une étape d’une exécution de ce pipeline a démarré, patiente, s’est mise en attente ou a été remplacée. Comme ci-dessus | l’exécution, l’étape, son segment, de et vers, qui a agi |
| `session_idle_stopped` | <kbd>Ajouté en 0.9.48</kbd> le relais a [arrêté le worker d’une session inactive](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#idle-stop), jamais pour un arrêt à la main, un archivage ou un plantage. Seulement s’il est nommé dans `events` | `sessionId`, `title`, `provider`, `model`, `cwd`, `projectId`, `sliceId`, `idleMinutes`, `stoppedAt` |
| `bot_message_received` | <kbd>Ajouté en 0.9.48</kbd> un chat de bot lié (Telegram) a envoyé à ce relais un texte ou appuyé sur le bouton d’une carte. Seulement s’il est nommé dans `events` ; n’a pas besoin de `sessions` ; ce relais seulement | le bot, la session à laquelle il est allé, comment il est arrivé, et le texte, tronqué, avec un aperçu |
| `storage_hold` | <kbd>Ajouté en 0.9.46</kbd> le relais s’est mis en [pause de stockage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold) ou a repris. Seulement s’il est nommé dans `events` ; n’a pas besoin de `sessions` ; aussi sur un relais associé (il arrive aussitôt d’un relais associé, et du relais en pause lui-même quand il reprend) | `state` (`entered` ou `resumed`), `cause`, `freeBytes`, `since` |

<a id="default-events"></a>

#### Les événements par défaut <kbd>Ajouté en 0.9.13</kbd>

Un abonnement qui ne nomme aucun `events` reçoit `question_asked`, `error`,
`turn_end`, `subagent_finished`, `task_failed`, `stalled`, `all_idle` et
`board_settled`. Un
subagent en arrière-plan qui s’est terminé réveille l’agent qui surveille, de
même que toute tâche qui a échoué ou s’est terminée avec un code non nul, mais
pas une commande shell ou un moniteur qui s’est bien terminé. Une session
occupée en termine un à peu près chaque minute, et chacun coûterait à l’agent
qui surveille un turn sur tout son contexte. Pour recevoir chaque fin de tâche,
nommez les événements avec `task_finished` à la place de `subagent_finished`,
et `task_started` pour les démarrages.

Les abonnements créés avant 0.9.13 sans `events` passent d’eux-mêmes à ce
comportement par défaut ; ceux qui nommaient leurs événements les conservent.
`board_settled` a rejoint le comportement par défaut en 0.9.20. Les
abonnements enregistrés avec la liste par défaut de 0.9.19 le reçoivent aussi,
y compris quand ils nommaient exactement cette liste. Une ligne
`board_settled` se lit :

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

Pour **Stop here**, elle se termine par `(action exit_only, board_id brd_…, nothing queued)`.
`match` s’applique à son action, à son libellé et au titre de sa carte. Un relais associé sur un OAR plus ancien applique son propre comportement par
défaut et refuse `subagent_finished` quand il est nommé.

<a id="delivery"></a>

#### Comment arrivent les événements

OAR écrit un court message dans la conversation qui surveille. Il s’affiche
comme une [ligne d’événement compacte](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#rows), jamais comme l’un de vos messages, et
commence par une ligne qui dit ce que c’est :

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- Si l’agent qui surveille est inactif, le message démarre un nouveau turn.
  S’il est au milieu d’un turn, voir le tableau ci-dessous.
- Les événements survenus à moins de 30 secondes d’intervalle arrivent en un
  seul message.
- Au-delà de 20 réveils par heure, le reste arrive en récapitulatif toutes les
  10 minutes. `question_asked` et `error` arrivent toujours aussitôt
  (<kbd>Ajouté en 0.9.16</kbd> ainsi que `question_answered`). Quand ce
  récapitulatif et le `digest_minutes` d’un abonnement se rencontrent, une
  seule ligne `Digest of` nomme les deux.
- <kbd>Ajouté en 0.9.16</kbd> Les [`digest_minutes` et `quiet_hours`](#subscribe-options)
  d’un abonnement retiennent plus longtemps ses autres événements.

| Fournisseur de la session qui surveille | Un événement pendant un turn en cours |
|---|---|
| Claude, DeepSeek, GitHub Copilot et OpenAI | est injecté dans le turn en cours pour le piloter |
| Cursor, Grok, Claude Cloud | devient le turn suivant |

<a id="watching-paired"></a>

#### Sur un relais associé

Le relais doit être [déverrouillé](#locked) dans la conversation et autoriser au moins la lecture, et
l’autre relais doit accepter les agents d’autres relais. Une association dans
un seul sens suffit. Ce relais récupère les événements toutes les quelques
secondes, et leurs lignes commencent par le nom de l’autre relais :

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

Si la liaison tombe, l’autre relais conserve ce qui se passe, jusqu’à 500
événements par abonnement pendant 7 jours, et le remet en une seule ligne
marquée **replayed** (rejoué) dès qu’il répond à nouveau, entre une ligne `link_lost` et
une ligne `link_restored`. Un relais qui fait tourner un OAR plus ancien répond
qu’il a besoin d’une mise à jour.

<kbd>Ajouté en 0.9.16</kbd> Le récapitulatif et les heures calmes d’un abonnement à un relais
associé sont appliqués ici, là où se trouve l’agent qui surveille ; `exclude`
est aussi transmis à l’autre relais, pour `all_idle`, `stalled` et le signal de
vie. Les événements rejoués respectent le récapitulatif et les heures calmes
comme les autres ; la ligne `link_restored` indique alors combien d’entre eux
sont retenus et arriveront plus tard. Un relais associé sur un OAR plus ancien
ne connaît pas `exclude` : ce relais-ci écarte quand même les événements de ces
sessions, mais ce relais-là les compte pour `all_idle`, pour les blocages et
dans la liste du signal de vie.

<a id="unsubscribe"></a>

#### `unsubscribe`

Met fin à un abonnement, ou, avec `"all"`, à tous les abonnements que la
conversation détient sur le relais nommé.

| Paramètre | Type | |
|---|---|---|
| `subscription_id` | id ou `"all"`, requis | l’`id` renvoyé par `subscribe` |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

Affiche les abonnements de la conversation : les actifs et ceux qui ont pris
fin dans la dernière heure, avec la raison. Avec `watcher`, affiche les
abonnements d’une autre conversation ; c’est ainsi qu’un agent regarde avant de
les reprendre.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `watcher` | id de conversation | cette conversation | |

```json
{ "action": "list_subscriptions" }
```

Chaque abonnement affiche ses sessions, ses événements, `once`, `match`,
`stalledMinutes` et `heartbeatMinutes`, <kbd>Ajouté en 0.9.16</kbd> ainsi que `digestMinutes`,
`quietHours` et `exclude` quand il en a. Un abonnement actif indique aussi
combien de ses événements son récapitulatif ou ses heures calmes retiennent en
ce moment (`heldCount`) et quand le premier d’entre eux est dû
(`nextDeliveryAt`, `null` quand aucun n’est retenu). Un abonnement terminé ne
l’indique que tant que son dernier événement est encore retenu, comme après un
`once` qui s’est déclenché pendant les heures calmes.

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

Déplace tous les abonnements d’une autre conversation vers celle-ci, par exemple
quand une nouvelle session remplace un ancien agent qui surveille. Vous demande
toujours votre accord sur une carte d’approbation.

| Paramètre | Type | |
|---|---|---|
| `from` | id de conversation, requis | la conversation dont les abonnements viennent ici |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### Durée de vie d’un abonnement

Les abonnements survivent à un [redémarrage du relais](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart). Un abonnement prend fin quand :

- l’agent appelle `unsubscribe`, ou vous appuyez sur **Unsubscribe** dans la
  [liste](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#chip) de l’agent qui surveille ;
- la conversation qui surveille ou la session surveillée est archivée ;
- il s’est déclenché et a été créé avec `once` ;
- pour un relais associé, l’association est supprimée.

<a id="schedules"></a>

### Planifications <kbd>Ajouté en 0.9.16</kbd>

Un agent peut faire mettre en file un prompt plus tard par ce relais, dans sa
propre conversation ou dans une autre session d’ici. Contrairement à un
minuteur de la CLI de l’agent lui-même, une planification survit aux
redémarrages et aux mises à jour du relais. [Prompts planifiés](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29) l’explique de votre point de vue.

Les planifications demandent **Agents may start and use sessions on this relay**, même pour
la propre conversation de l’agent. Elles sont conservées par le relais sur
lequel tourne l’agent : un appel qui nomme un relais associé est refusé avec
`REMOTE_RELAY_UNSUPPORTED`.

<a id="schedule"></a>

#### `schedule`

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `text` | texte, jusqu’à 20 000 caractères | requis | le prompt à mettre en file |
| `at` | heure ISO avec un fuseau, comme `2026-11-02T06:30:00Z` | | quand le mettre en file ; avec `every_minutes`, la première fois. Pas dans le passé, au plus 366 jours à l’avance. Une heure sans fuseau est refusée |
| `every_minutes` | 5–10080 | | répéter toutes les N minutes ; sans `at`, la première fois est dans N minutes |
| `once` | true \| false | true avec `at` seul, false avec `every_minutes` | terminer après le premier déclenchement. `false` demande `every_minutes` |
| `title` | texte, jusqu’à 100 caractères | | un nom court, affiché dans le message et dans la liste |
| `session` | id de session | la propre conversation de l’agent | une autre session de ce relais à qui envoyer le prompt |

Il faut au moins `at` ou `every_minutes`.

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

À l’échéance, le relais met le texte en file sous forme d’un message qui
commence par `[relay schedule <id> "<title>" · … automated message from OAR, not from the
user; it approves nothing]`. Le turn tourne dans le propre [mode du
relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) de la session cible. Un message qui arrive
pendant qu’un turn tourne est mis en file, ou injecté dans le turn chez les
fournisseurs qui permettent de piloter, mais jamais avec la note de pilotage
qui parle au nom de l’utilisateur.

- **Heures manquées.** Une heure passée pendant que le relais était arrêté se
  déclenche une seule fois à son retour, pas une fois par intervalle manqué ;
  une planification répétée garde ensuite sa grille (la première heure plus des
  intervalles entiers).
- **Pas d’accumulation.** Une répétition est sautée tant que le message du
  déclenchement précédent attend encore dans la queue (`skippedCount` dans la
  liste).
- **Sauts.** Le message porte la provenance du turn qui a créé la
  planification, sauts compris ; une planification ne transmet donc aucun prompt
  avec moins de sauts qu’un prompt direct de ce turn n’en aurait ([D’un relais à l’autre](#across-relays)).

**Une autre session.** Avec `session`, la planification envoie le prompt à
cette session. Elle est soumise aux mêmes contrôles qu’un `send` : dans les
modes *ask* et *plan*, vous l’approuvez sur une carte, et elle compte dans les
prompts à d’autres agents avant que le [garde-fou
anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard) vous demande,
une fois à sa création et une fois à chaque déclenchement. Une fois ce décompte épuisé, un déclenchement
est retenu : `list_schedules` affiche `heldForApproval` et `heldSince`. Il part
dès que vous écrivez dans la conversation qui l’a créée, ou que vous choisissez
**Allow** sur la carte que son agent affiche pour son prochain prompt à un autre
agent ; le relais revérifie chaque minute. <kbd>Ajouté en 0.9.28</kbd> La première retenue
place aussi une carte dans la conversation qui l’a créée, avec **Allow once**
(Autoriser une fois), **Allow for this session** et **Leave held** (Laisser
retenu) ; voir [Une planification
retenue](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard-schedule). Une
planification pour la propre conversation de l’agent n’est ni comptée ni
retenue.

<a id="list-schedules"></a>

#### `list_schedules`

Liste les planifications qui se déclenchent dans la conversation ou qu’elle a
créées : les actives et celles qui ont pris fin dans la dernière heure, avec
`endReason` (`unscheduled`, `fired`, `archived` ou `deleted`).

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `session` | id de session | cette conversation | une autre conversation dont lister les planifications |

Chaque planification a `id`, `session` (id et titre), `setBy` quand une autre
conversation l’a créée, `title`, le début de son `text`, `at`, `everyMinutes`,
`once`, `nextFireAt`, `lastFiredAt`, `firedCount`, `skippedCount` quand elle en
a sauté, et `heldForApproval` avec `heldSince` tant qu’elle est retenue.

<a id="unschedule"></a>

#### `unschedule`

Met fin à une planification de la conversation : une qui s’y déclenche ou
qu’elle a créée.

| Paramètre | Type | |
|---|---|---|
| `schedule_id` | id, requis | l’id renvoyé par `schedule` ou `list_schedules` |

<a id="schedule-lifetime"></a>

#### Quand une planification prend fin

Une planification prend fin après son déclenchement si elle est `once`, sur
`unschedule` ou **Cancel** (Annuler) dans la liste **⏰** de l’en-tête, et quand la
session dans laquelle elle se déclenche ou la conversation qui l’a créée est
archivée ou supprimée. Un [compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29) déplace plutôt les deux sortes vers la
nouvelle conversation. Une conversation détient au plus 20 planifications
actives qui s’y déclenchent, et peut en créer au plus 20 pour d’autres
sessions ; au-delà, `REMOTE_RELAY_SCHEDULE_LIMIT`.

<a id="asks"></a>

### Les questions non bloquantes <kbd>Ajouté en 0.9.16</kbd>

Un agent peut vous poser une question et continuer à travailler : la question
s’affiche comme une carte dans sa session et dans votre Inbox (Boîte de réception), et l’agent
apprend la réponse plus tard. [Questions et Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) l’explique de votre point de vue.

<a id="ask"></a>

#### `ask`

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `question` | texte, jusqu’à 500 caractères | requis | la question ; le contexte va dans `detail` |
| `options` | jusqu’à 8 libellés, de 120 caractères au plus chacun | | réponses affichées comme boutons ; vous pouvez toujours saisir la vôtre |
| `recommendation` | texte, jusqu’à 300 caractères | | la réponse que l’agent recommande : l’une des options, ou du texte libre |
| `detail` | texte, jusqu’à 2 000 caractères | | le contexte, affiché replié, en texte brut |
| `urgency` | `normal` \| `now` | `normal` | `now` vous envoie aussi une notification push |
| `session` | id de session | la propre conversation de l’agent | une session au nom de laquelle demander, sur le relais nommé |
| `stub` | true \| false | false | <kbd>Ajouté en 0.9.40</kbd> classe aussi la propre question de l’agent comme [ébauche de plan](#ask-stub) de `project` |
| `project` | clé ou id d’un projet | | <kbd>Ajouté en 0.9.40</kbd> avec `stub` : un projet de ce relais |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` rend la main aussitôt avec `question_id` et `status: "pending"`. L’agent
doit poursuivre ce qui ne dépend pas de la réponse et ne pas reposer la même
question tant qu’elle est en attente.

**La réponse.** Quand vous répondez à la question ou l’ignorez, l’agent reçoit
l’événement du relais `question_answered`, avec `question_id`, votre `answer`,
le `choice` que vous avez choisi, `dismissed` quand vous l’avez ignorée, et
`via`, le relais sur lequel vous avez répondu : celui où la question est
conservée, ou un relais associé dont vous avez utilisé l’Inbox. Il n’a besoin
d’aucun abonnement. L’événement est urgent : aucun récapitulatif ni aucunes
heures calmes ne le retiennent. Il est automatique et n’approuve rien d’autre,
et il ne compte pas comme un message de votre part pour le [garde-fou anti-boucle](#approvals) :
répondre à une question non bloquante ne remet pas à zéro le décompte des
prompts que les agents peuvent s’envoyer.

**Qui répond.** Vous seul, dans la session ou dans l’Inbox de ce relais.
<kbd>Ajouté en 0.9.27</kbd> Une question sur un relais associé reçoit sa réponse sur ce relais-là ; l’Inbox d’ici
l’affiche avec **Open there** (Ouvrir là-bas). <kbd>Ajouté en 0.9.44</kbd> Quand ce relais
permet à celui-ci d’y répondre, on y répond aussi dans l’Inbox d’ici ; voir
[Cartes d’un relais associé](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#paired-answers).
`answer_question` refuse une
question non bloquante.

**Contrôles.**

- Une question sur la propre conversation de l’agent, `list_questions` et `withdraw`
  ne demandent ni réglage ni mention.
- Avec `session`, l’agent demande au nom d’une autre session : sur ce relais
  avec **Agents may start and use sessions on this relay**, sur un relais associé
  avec **Agents may** au moins à **Read and prompt** et le relais déverrouillé. Une
  telle question est une écriture : dans les modes *ask* et *plan*, vous
  l’approuvez sur une carte, et elle respecte la limite de sauts ([D’un relais à l’autre](#across-relays)). Le garde-fou
  anti-boucle ne la compte pas. La carte s’affiche dans cette session, et
  celle-ci comme la conversation qui demande reçoivent la réponse.
- Une question sur une session d’un relais associé est conservée sur ce relais-là ;
  ce relais-ci vérifie toutes les 5 secondes si elle a une réponse tant qu’elle
  est ouverte (toutes les 30 secondes tant que ce relais-là ne répond pas). Un
  relais qui fait tourner un OAR plus ancien renvoie
  `REMOTE_RELAY_UNSUPPORTED`.

Au plus 20 questions non bloquantes peuvent être en attente par conversation
qui demande, et 20 par session concernée ; au-delà,
`REMOTE_RELAY_QUESTION_LIMIT`. Les questions non bloquantes n’expirent pas.

<a id="ask-stub"></a>

#### Comme ébauche de plan <kbd>Ajouté en 0.9.40</kbd>

Avec `stub: true` et `project`, un projet de ce relais, et le droit de
planifier jalons et tranches, la propre question de l’agent est aussi classée
comme tranche planifiée du premier jalon mis de côté du projet : avec la clé
`ps-NNNN`, le prochain numéro d’ébauche du relais, la question pour titre et
le détail pour notes. La réponse la nomme sous `stub` (`key`, `number`,
`sliceId`). Votre réponse, ou le rejet de la carte, est écrite dans la
tranche, et `read_project` la montre dans le `stub` de la tranche.
<kbd>Ajouté en 0.9.41</kbd> Tant que le projet de l’ébauche est archivé ou en cours de
déplacement, la réponse de l’utilisateur est refusée et la carte reste en
attente : `POST /api/relay-question/:id/answer` (et
`POST /api/relay-asks/remote/answer`, l’Inbox d’un relais associé) répondent
409 avec le code du projet, `PROJECT_ARCHIVED` (désarchivez le projet pour
répondre, ou rejetez la carte) ou `PROJECT_MOVING` (réessayez sous peu). Un
rejet passe toujours ; sur un tel projet, la tranche n’en garde alors aucune
note. Un projet sans jalon mis de côté la refuse, et rien n’est demandé. Voir
[Ébauches de plan](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#stubs).

<a id="list-questions"></a>

#### `list_questions`

Liste les questions non bloquantes de la conversation : celles en attente, et
celles auxquelles vous avez répondu, que vous avez ignorées ou qui ont été retirées dans la dernière journée, avec leur statut et leur réponse. Avec
`session`, les questions sur une autre session. Sur un relais associé, liste les
questions que cette conversation y a posées ; `read_session` sur ce relais liste
toutes les questions en attente d’une session.

| Paramètre | Type | Défaut | |
|---|---|---|---|
| `session` | id de session | cette conversation | une autre session dont lister les questions |

<a id="withdraw"></a>

#### `withdraw`

Retire une question non bloquante encore en attente. Seule la conversation qui
l’a posée peut la retirer.

| Paramètre | Type | |
|---|---|---|
| `question_id` | id, requis | l’id renvoyé par `ask` |

Une question non bloquante prend aussi fin quand sa session est supprimée
(personne n’est prévenu), et quand l’association avec le relais où elle est
conservée est supprimée. <kbd>Ajouté en 0.9.44</kbd> Archiver sa session la conserve ;
avant 0.9.44, un archivage y mettait fin aussi. Un [compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29) déplace
ses questions vers la nouvelle conversation.

<a id="projects"></a>

### Projets <kbd>Ajouté en 0.9.35</kbd>

Les [projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) de ce relais et des relais
associés se lisent et se mettent à jour avec cinq actions, et <kbd>Ajouté en 0.9.36</kbd>
avec une sixième un agent peut proposer une règle permanente. Le relais qui tient
un projet le lit, décide et écrit. Elles ne demandent aucun réglage et
n’affichent pas de carte d’approbation, même en mode ask ou plan ; ce qui
demande votre aval demande à la place un
[droit d’agent](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#rights), et sans lui rien
n’est écrit (`AGENT_RIGHT_REQUIRED`).

| Action | Ce qu’elle fait |
|---|---|
| `list_projects` | liste les projets ; avec `relay` `"all"`, ceux de ce relais, ceux de chaque relais associé ouvert à la session et le projet propre de la session |
| `read_project` | montre les jalons et les tranches d’un projet, ses liens, son historique récent et les vérifications qui vous attendent ; <kbd>Ajouté en 0.9.36</kbd> aussi ses règles permanentes, ses avertissements et la consommation de ses turns au total, par jalon, par tranche et pour cette semaine et la précédente ; <kbd>Ajouté en 0.9.40</kbd> avec `view: "compact"`, seulement le plan d’ensemble |
| `next_slice` | nomme la première tranche prête dont les dépendances sont vérifiées |
| `update_slice` | fait passer une tranche par planifiée, prête, en cours, implémentée, vérifiée ou abandonnée, change ses notes ou ajoute un lien ; <kbd>Ajouté en 0.9.40</kbd> ajoute un paragraphe à ses notes, la marque merged |
| `update_project` | crée un projet, change son nom ou son objectif, ajoute et ordonne des jalons et des tranches, clôt un jalon ; <kbd>Ajouté en 0.9.36</kbd> met des jalons de côté et les reprend ; <kbd>Ajouté en 0.9.37</kbd> déplace des tranches vers un autre jalon ; <kbd>Ajouté en 0.9.38</kbd> propose le dépôt du projet ; <kbd>Ajouté en 0.9.40</kbd> renomme des jalons |
| `propose_rule` | <kbd>Ajouté en 0.9.36</kbd> vous soumet une règle permanente comme carte **Rule · waits on you** (Règle · vous attend) dans la boîte de réception ; rien ne change avant votre réponse |

<kbd>Ajouté en 0.9.46</kbd> `read_project` avec `slice` (sa clé ou son id) répond
`view: "slice"` : l’en-tête du projet, le jalon de la tranche et cette seule
tranche en entier (sa version, son état, ses notes, ses liens, `dependencies`
avec leur clé et leur état, la session qui l’a prise et ses
avertissements), et aucune autre tranche, aucun historique ni aucune
consommation. Les agents la lisent avant `update_slice`. Une tranche inconnue
donne 404 `PROJECT_SLICE_NOT_FOUND` ; `slice` ne va pas avec `view`, `states`
ou `milestone`. La vue compacte montre aussi la version de chaque tranche.

Sans `relay`, les actions vont au relais du projet propre de la session,
sinon à ce relais. `create_session` et `update_session` acceptent `project`
et `slice` pour fixer le projet et la tranche sur lesquels une session
travaille ; le relais cible les contrôle avant de créer ou de changer quoi
que ce soit. Un projet en pause retient `create_session` jusqu’à ce que vous
répondiez à une carte sur le turn de l’agent (`PROJECT_PAUSED` si vous
refusez). Pendant qu’un projet déménage, les écritures répondent 503
`PROJECT_MOVING`, et <kbd>Ajouté en 0.9.44</kbd> rien n’attend ; avant 0.9.44, une mise à
jour de tranche qui ne demandait pas votre accord attendait. Sur une tranche
que vous vérifiez vous-même, un deuxième « verified » pendant que votre carte
attend répond `PROJECT_AWAITING_OWNER`. Un relais associé sans projets répond
`REMOTE_RELAY_UNSUPPORTED`.

<kbd>Ajouté en 0.9.44</kbd> **Une seule attache par projet.** Un projet vit sur un seul
relais, et une écriture venue d’un autre relais va là ou nulle part. Quand le
relais associé qui garde le projet ne répond pas, l’appel échoue aussitôt avec
503 `PROJECT_HOME_OFFLINE`, en nommant le relais et le moment où il a été vu
pour la dernière fois (`details.lastSeenAt`) ; le corps garde
`relayCode: "REMOTE_RELAY_OFFLINE"`, le code qu’une telle réponse avait
avant. Rien n’est envoyé, changé ni gardé sur ce relais, et les lectures
échouent de la même façon : aucune copie n’est servie comme actuelle. Une
écriture envoyée restée sans réponse est peut-être déjà appliquée là-bas :
elle répond de même avec `details.outcome: "unknown"` et son `writeId`.
L’agent lit le projet avant d’écrire de nouveau ; un nouvel essai avec le même
id d’écriture reçoit là-bas une réponse de doublon. Avant 0.9.44, certaines écritures
vers un relais absent répondaient `"status": "queued"` et attendaient sur ce
relais ; un script qui comptait là-dessus reçoit maintenant
`PROJECT_HOME_OFFLINE` et réessaie une fois que ce relais répond.

Les mises à jour qu’un OAR plus ancien a mises en file sur ce relais sont
toujours livrées, une fois chacune et dans l’ordre. `read_project` depuis ce
relais les liste sous `pendingWrites` et marque leur tranche `updatePending`,
et une nouvelle écriture vers ce projet est refusée tant qu’elles ne sont pas
parties. Une mise à jour en file dont la version ne correspond plus est
refusée là-bas, jamais appliquée. Une mise à jour refusée là-bas, ou qui
attend encore après 14 jours, est signalée une fois à la session qui l’a
faite, si elle est encore ouverte, par un événement de relais
`project_outbox` qui nomme ids, clés, états et codes.

<kbd>Ajouté en 0.9.44</kbd> **Écrire avec la version lue.** `update_slice` et les étapes
de `update_project` prennent une `version` facultative : celle que l’agent a
lue, passée avec un changement d’état, un remplacement des notes, un
déplacement ou un renommage. Quand la tranche, le jalon ou le projet a changé
depuis, rien n’est écrit, et 409 `PROJECT_CONFLICT` dit qui l’a changé
et quand, avec la tranche actuelle pour une écriture de tranche. Un relais d’attache sous un OAR plus
ancien ne peut pas la contrôler : une écriture avec une `version` vers lui est
donc refusée ici avec 409 `PROJECT_HOME_OUTDATED` et rien n’est envoyé.
Omettez la version ou mettez ce relais à jour.

<kbd>Ajouté en 0.9.46</kbd> Pour une écriture de tranche, `PROJECT_CONFLICT` porte la
tranche actuelle dans `details.slice`, et la réponse dit de réessayer avec sa
version si le changement tient toujours.

<kbd>Ajouté en 0.9.44</kbd> **Réservations.** Réserver une tranche en cours sous une autre
session est refusé avec 409 `PROJECT_CLAIMED`, qui nomme le détenteur. Quand
une session est archivée ou supprimée, ses réservations prennent fin : sur ce
relais aussitôt, et sur un relais associé dès que ce relais répond, quel que
soit le temps que cela prend. Les réservations sur un projet en déménagement,
terminé ou archivé restent, et sur un relais associé seules les réservations
faites depuis 0.9.44 prennent fin. La libération d’une réservation pour un relais
en 0.9.43 ou plus ancien attend qu’il tourne en 0.9.44. Vous pouvez libérer
une réservation vous-même avec
[**Release claim…**](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#release-claim)
(Libérer la réservation…).

<kbd>Ajouté en 0.9.44</kbd> **Réservé au propriétaire.** Un agent d’un relais associé ne
clôt jamais un jalon et ne change jamais le nom ou l’objectif du projet sur le
relais qui le garde, quels que soient les droits que son relais a accordés.
Un tel appel est refusé avec 403 `PROJECT_OWNER_ONLY` sur le relais appelant,
avant qu’aucune carte ne s’affiche ou que rien ne soit envoyé, et aussi par le
relais du projet ; rien n’est changé. Il peut toujours proposer un dépôt,
créer un projet avec le droit de créer, et mettre de côté, reprendre et
déplacer une tranche vers un jalon mis de côté avec le droit de clore, mettre
de côté et reprendre. Les agents du relais même du projet gardent ces deux
étapes avec leurs droits.

<kbd>Ajouté en 0.9.40</kbd> Pour une session sur un relais associé, `project_relay: "this"`
la lie à un projet que ce relais garde : ce relais contrôle le projet et la
tranche, et le relais associé n’accepte ce lien que du relais même du projet.
Cela vaut pour une session que la conversation appelante y a démarrée ; les
propres sessions de ce relais-là sont liées depuis ce relais. Sans lui, le
relais associé cherche un projet à lui, et quand ce relais en garde un de ce
nom, le refus dit de passer `project_relay: "this"`. Un contrôle de commit en
attente depuis un dossier qui n’est pas un checkout en nomme la cause
(`no_checkout`, `not_a_repo`) : pointez la session vers un checkout avec
`update_session` `cwd` depuis son propre relais, faites un fetch là et
renvoyez la vérification.

<kbd>Ajouté en 0.9.36</kbd> `list_projects` donne le nombre d’avertissements de chaque
projet, et `read_project` les liste, chacun avec son type :
`stale_in_progress`, `stale_implemented`, `commit_check`, `commit_drift`,
`unverified_dependency` et `working_while_paused` ; <kbd>Ajouté en 0.9.38</kbd> aussi
`commit_pending` (une tranche vérifiée dont le contrôle du commit est encore
en attente 2 heures après la vérification), `reopened` (vous avez rouvert la
tranche vérifiée et elle n’a été ni vérifiée ni abandonnée depuis ; montré,
pas signalé) et `verified_before_dependency` (une tranche vérifiée avec une
dépendance, dans n’importe quel jalon, qui n’est pas vérifiée, une tranche
abandonnée comprise). Un agent empêche sa tranche
de devenir inactive en la portant : sa session est réglée sur ce projet et
cette tranche avec `create_session` ou `update_session`. Un jalon est mis de
côté avec `update_project` et `milestones: {park: ["m3"]}`, et repris avec
`{unpark: ["m3"]}` ; `close_milestone` le refuse tant qu’il est mis de côté
(`PROJECT_MILESTONE_PARKED`). Un `update_project` qui nomme `rules` les laisse
telles quelles. `propose_rule` prend `project` et `text`, une règle de
1 000 caractères au plus ; au plus 10 propositions attendent par projet et 3
par session, sinon il répond `PROJECT_PROPOSALS_FULL`. Voir
[Projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#warnings).

<kbd>Ajouté en 0.9.37</kbd> Une tranche est déplacée vers un autre jalon de son projet avec
`update_project` et `"slices": {"move": [{"slice", "milestone", "after"}]}`.
Il faut le droit de planifier jalons et tranches et, d’un jalon ouvert vers un
jalon mis de côté, aussi le droit de clore, mettre de côté et reprendre des
jalons. La tranche garde son id, son état, son historique, ses liens, ses
contrôles, sa consommation et ses dépendances. Un jalon clos, d’un côté ou de
l’autre, refuse le déplacement avec `PROJECT_MILESTONE_CLOSED` et
`details.side` `from` ou `to` ; dans un jalon, `after` ne change que l’ordre.
Après un déplacement dans le même appel, `order` liste les tranches de ce
jalon telles qu’elles sont après le déplacement. Un relais d’attache sur un
OAR plus ancien ne connaît pas le déplacement : l’appel répond « the home relay
is older: slices.move was not applied », avec les autres parties qu’il a
faites dans `details.done`. Une carte Verify qui vous attend
reste quand sa tranche est déplacée ; un changement d’état de la tranche, son
abandon compris, la retire. Voir
[Déplacer une tranche](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#move-slice).

<kbd>Ajouté en 0.9.46</kbd> Un jalon ou une tranche ajouté sans `after` va à la fin de sa
liste, ou en haut quand le propriétaire du relais qui garde le projet a réglé
**Settings → General → Projects** (Réglages → Général → Projets) sur Top
(jalons et tranches séparément). Plusieurs ajouts d’un même appel sans
`after` restent un bloc dans l’ordre donné. Un `after` l’emporte toujours, une
tranche déplacée sans `after` va quand même en dernier, et un import garde
l’ordre qu’il a lu. Avec Top, un nouveau jalon ouvert devient le jalon en
cours : un plan qui doit garder M1 avant M2 nomme donc `after`.

<kbd>Ajouté en 0.9.38</kbd> **Proposer le dépôt.** `update_project` avec `repo` et `branch`
ensemble dépose une proposition de dépôt : une URL complète ou
`user@host:path`, pas `owner/repo`, et la branche. Une URL perd son nom
d’utilisateur, son mot de passe, sa requête et son fragment ; un
`user@host:path` garde son utilisateur et ne perd qu’un mot de passe. Une
ligne avec un caractère de contrôle invisible ou bidirectionnel, ou une
branche avec une espace, est refusée. Cela ne demande aucun droit d’agent, et
sur un relais associé la permission *Full* comme tout `update_project`. La
proposition est enregistrée mais pas active tant que vous ne l’avez pas
confirmée ; la réponse porte `repoProposal` avec son `status` : `pending`,
`unchanged` (cette ligne attend déjà) ou `current` (c’est déjà la ligne du
projet). Une création sans `repo` répond par `repoHint` avec l’avertissement
« no repository proposed » et, quand la session a un checkout git sur son
relais, l’origin et la branche actuelle de ce checkout comme suggestion. Un
relais d’origine sur un OAR plus ancien répond « the home relay is older: the
repository proposal was not applied », avec ce qu’il y a fait dans
`details.done`. Voir
[Proposer le dépôt](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#repo-proposal).

<kbd>Ajouté en 0.9.38</kbd> **Contrôler maintenant un commit en attente.** Après un fetch
dans un checkout du dépôt, un agent envoie de nouveau `verified` sur la
tranche, avec son `commit` vérifié ou sans. Son relais lance le contrôle dans
le checkout de cette session, et le relais qui garde le projet ne
l’enregistre que s’il répond ok. Tout autre résultat, un autre commit, une
session qui a implémenté la tranche ou fait partie de sa lignée, ou une
vérification plus récente que celle sur laquelle le contrôle a commencé
répond inchangé avec une note sur la raison, jamais par un refus. Chaque
`verified` dans un projet avec un dépôt renvoie le contrôle qu’il a lancé
comme `commitCheck`. Un `verified` sur une tranche dont les dépendances ne
sont pas toutes vérifiées est accepté, et sa réponse porte une `note` qui les
nomme. Un commit doit être son id complet : un hash court est refusé, en
nommant `git rev-parse <hex>`, de même qu’un id de pleine longueur qui finit
par 12 zéros ou plus.

<kbd>Ajouté en 0.9.38</kbd> Quand vous rouvrez une tranche vérifiée, la session qui l’a
implémentée et celle qui l’a vérifiée, ou qui vous a demandé de le faire,
reçoivent un événement de relais `project_reopened` avec la tranche, son
nouvel état et sa version, et votre note ; une session sur un relais associé
est prévenue par l’association, une session archivée ou supprimée pas du
tout. Les propres changements d’état d’un agent ne préviennent personne.

<kbd>Ajouté en 0.9.40</kbd> **Un gros projet lu en bref.** `read_project` avec
`view: "compact"` répond par jalon sa clé, son titre, son état et le compte de
ses tranches par état, et par tranche sa clé, son titre, son état, la session
qui l’a prise (tant qu’elle est en cours ou implémentée) et les types de ses
avertissements, avec les avertissements du projet comptés par type. Ni notes,
ni liens, ni historique, ni consommation. `states: ["ready", "in_progress"]`
ne liste que les tranches dans ces états, tandis que les comptes les comptent
toutes, et `milestone` la limite à un jalon. Une réponse complète de plus de
100 000 caractères porte `sizeNote` tout en haut, qui nomme la vue compacte
et la lecture d’un seul jalon, et reste entière. Un relais associé sous un OAR
plus ancien répond en entier, et ce relais en fait la réponse compacte.

<kbd>Ajouté en 0.9.40</kbd> **Ajouter aux notes d’une tranche.** `update_slice` avec
`append_note: "Checked the migration on a copy."` ajoute le texte à la fin
des notes comme paragraphe à part, daté et signé de la session qui l’a écrit.
Cela ne demande aucun droit d’agent, et les ajouts de deux agents arrivent
tous les deux ; `notes` remplace toujours le texte entier, et les deux ne vont
pas ensemble dans un appel. Un ajout qui ferait passer les notes au-delà de
20 000 caractères est refusé avec 400 `PROJECT_TOO_LONG` et la place qui
reste dans `details.remaining`. Un relais d’attache sous un OAR plus ancien
répond « the home relay is older: append_note was not applied ».

<kbd>Ajouté en 0.9.40</kbd> **Marquer une tranche merged.** `update_slice` avec
`merged: {commit}`, sur une tranche implémentée ou vérifiée, avec le droit de
planifier et pas avec `state`, marque la tranche comme fusionnée dans la
branche cible du projet. Ce relais contrôle le commit dans le checkout de la
session comme pour une vérification : ok est enregistré, en attente est
enregistré comme en attente (faites un fetch et renvoyez-le pour contrôler
maintenant), et absent ou pas sur la branche cible est refusé avec 409
`PROJECT_COMMIT_CHECK_FAILED`. Une tranche vérifiée dont le contrôle du
commit répond ok est marquée d’elle-même. La marque (`commit`, `branch`,
`at`, `by`, `check`) reste quand la tranche est rouverte ; `read_project` la
montre comme `merged`. Un relais d’attache sous un OAR plus ancien répond « the home relay is older: the
merged mark was not applied ». Voir
[La marque merged](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#merged).

<kbd>Ajouté en 0.9.48</kbd> **La branche cible propre d’une tranche.** `update_slice` avec
`target_branch` (un nom de branche ; `""` ou `null` l’efface), ou
`target_branch` sur un élément de `update_project` `slices.add`, avec le droit
de planifier : les contrôles du commit de vérifiée et de merged portent alors
sur cette branche au lieu de la cible du projet, un refus nomme la branche
contrôlée, et un `state` dans le même appel est contrôlé sur la nouvelle
branche. `read_project` la montre comme `targetBranch` (`null` : la cible du
projet). La changer retire une vérification qui attend le propriétaire. Un
relais d’attache sous un OAR plus ancien refuse le champ et rien n’est envoyé.

<kbd>Ajouté en 0.9.40</kbd> **Renommer un jalon.** `update_project` avec
`milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths",
goal: "Gravel by spring"}]}` change la clé, le titre ou l’objectif d’un jalon
(par clé ou id ; `goal: ""` le vide), avec le droit de planifier. Il passe
après le `add` de l’appel, si bien que les parties suivantes du même appel
nomment le jalon par sa nouvelle clé. Un jalon clos garde sa clé (409
`PROJECT_MILESTONE_CLOSED`) et prend un nouveau titre et un nouvel objectif ;
une clé qu’a un autre jalon donne 409 `PROJECT_KEY_TAKEN`. L’historique garde
les valeurs d’avant et d’après. Un relais d’attache sous un OAR plus ancien
répond 409 « the home relay is older: milestones.update was not applied »,
avec ce qu’il a fait dans `details.done`.

<kbd>Ajouté en 0.9.40</kbd> **Corriger un commit implémenté.** `implemented` de nouveau
sur une tranche implémentée avec un autre `commit` ou `branch` met à jour ses
preuves. La session qui l’a implémentée n’a besoin de rien de plus. Quand
cette session n’est plus là (archivée, par exemple), une autre session la
corrige avec `update_slice {state: "implemented", commit, branch, note}` et le
droit de planifier : l’enregistrement d’implémentation garde l’implémenteur et
nomme qui l’a corrigé, l’historique garde le commit et la branche d’avant et
d’après, et l’étape d’état de la réponse dit `corrected: true`. Celle qui a
corrigé ne peut pas vérifier la tranche, comme son implémenteur ; une autre
session ou vous le faites. Une vérification qui vous attend déjà reste
(`verificationKept`). Une tranche vérifiée n’est pas changée ainsi : vous la
rouvrez d’abord.

<kbd>Ajouté en 0.9.36</kbd> Une session d’import n’écrit que dans son propre brouillon,
sans carte. De `relay_tool`, elle a `list_relays`, `list_projects`,
`read_project`, `next_slice`, `update_project` et `update_slice` sur ce
relais ; tout le reste répond `PROJECT_IMPORT_ONLY`. Elle remet le brouillon
avec `update_project` et `propose: true` ; avant cela, **Confirm**
(Confirmer) est refusé. <kbd>Ajouté en 0.9.38</kbd> Son brouillon ne prend pas de
proposition de dépôt : ses `repo` et `branch` reviennent sous `ignored`. Voir
[Importer un projet](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#import).

`subscribe` avec `events` `["project_changed"]` et `project` réveille l’agent
quand ce projet change, <kbd>Ajouté en 0.9.36</kbd> et une fois pour chaque nouvel avertissement,
<kbd>Ajouté en 0.9.37</kbd> et quand une tranche est déplacée vers un autre jalon, en
nommant le jalon qu’elle a quitté et celui où elle est allée (un observateur
sur un OAR plus ancien lit le déplacement comme un avertissement sur la
tranche) ; voir [Surveiller un projet](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#watching).

<a id="pipelines"></a>

### Pipelines <kbd>Ajouté en 0.9.45</kbd>

Ces actions travaillent avec les [pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) de ce relais
ou d’un relais associé, le relais d’attache du pipeline ; `relay` peut être
omis pour `"this"`.

| Action | Arguments | Ce qu’elle fait |
|---|---|---|
| `list_pipelines` | | Les pipelines : clé, titre, état, problèmes, et la ligne `use`, une phrase de l’auteur du pipeline sur quand le lancer et avec quelles entrées (un relais associé sur un OAR plus ancien n’a pas de pipelines et refuse l’appel avec 409 `REMOTE_RELAY_UNSUPPORTED`) |
| `read_pipeline` | `pipeline`, `view?`, `rev?`, `before?`, `script?` | La version, les problèmes, l’autorisation de la session, les révisions (`before` remonte d’une page) et les interrupteurs avec leurs valeurs ; le texte, le modèle et la table des propriétés sauf si `view` vaut `compact`. `rev` lit une révision avec son diff. `calls` et `calledBy` listent les pipelines qu’il appelle et ceux qui l’appellent. <kbd>Ajouté en 0.9.46</kbd> `scripts` liste les scripts propres du pipeline ; avec `script`, l’un d’eux (voir [Les scripts propres d’un pipeline](#pipeline-scripts)) |
| `update_pipeline` | `pipeline` ou `create`, `version`, `text?`, `state?`, `delete?`, `revert?`, `note?`, `script?`, `name?` | `text` est le fichier entier ; `state` vaut `draft` ou `active` ; `create: true` avec `text` (ou `pipeline` comme clé d’un brouillon vide) en crée un nouveau. Un pipeline modifié depuis la `version` que l’agent a lue est refusé avec `PIPELINE_CONFLICT`, en nommant qui l’a modifié, et rien n’est écrit. <kbd>Ajouté en 0.9.46</kbd> Avec `script`, il écrit à la place l’un des scripts propres du pipeline (voir [Les scripts propres d’un pipeline](#pipeline-scripts)) |
| `run_pipeline` | `pipeline`, `inputs?`, `dedupe_key?`, `wait_seconds?` | Lance une exécution d’un pipeline actif et répond avec son id. Une exécution avec la même `dedupe_key` encore conservée n’est pas relancée. Avec `run.autostart: false`, l’exécution attend dans la queue que vous la lanciez |
| `read_run` | `run`, `view?`, ou `pipeline`, `before?`, `limit?` | Avec `run` : l’exécution, ses étapes et leurs sorties (une étape de script aussi les dernières lignes de son journal, ou le relais qui l’exécute) et son arbre des appels (`parent`, `root`, `children`) ; `compact` regroupe les éléments d’un fan-out en comptes. Avec `pipeline` : une page de ses exécutions, 20 par défaut |
| `control_run` | `run`, `control`, `step?`, `segment?`, `item?` | `pause`, `resume`, `cancel` (se termine comme annulée), `stop` (se termine comme échouée), `retry_step` (une nouvelle tentative de l’étape échouée), `send_back` (vers `segment`), `cancel_step` (termine une étape en cours comme tentative échouée), `retry_item` et `drop_item` (un élément d’un fan-out, comme `split#3`) |
| `control_run` | `pipeline`, `controls` | Règle les interrupteurs du pipeline, `{"window": "on"}`, tous ou aucun. Ses exécutions les lisent au début d’une étape |
| `step_result` | `run`, `step`, `outputs`, `status?`, `note?` | Rend le résultat d’une étape confiée à cette session : `ok` (par défaut) avec `outputs` par ports de sortie de l’étape, ou `failed` avec une `note`. Des sorties qui ne conviennent pas sont refusées avec les problèmes, et l’agent peut les corriger dans le même turn |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**Autorisations.** Lire ne demande rien. Créer un pipeline demande le droit
d’agent **Create pipelines** (Créer des pipelines) ; la session qui en a créé
un peut le modifier, le lancer et le piloter jusqu’à la fin de cette session. Toute autre
écriture, `run_pipeline` et `control_run` demandent l’autorisation de la
session pour ce pipeline, votre **Allow** sur une carte, une fois ou pour la
session : une *autorisation d’exécution* couvre `run_pipeline` et
`control_run`, une *autorisation de modification* en plus chaque écriture.
Sans elle, l’appel montre la carte et revient avec `PIPELINE_GRANT_REQUIRED`
si vous ne l’autorisez pas. Enregistrer un pipeline qui en appelle d’autres
demande une autorisation d’exécution pour chacun ; un enregistrement qui
appelle une clé sans pipeline sur le relais est refusé avec
`PIPELINE_UNUSABLE`, celui d’un brouillon aussi, et sur un relais associé un
enregistrement qui ajoute un appel est refusé. Voir
[L’autorisation d’exécution](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#grant). Lier un pipeline à un
projet, c’est-à-dire ajouter ou changer `project:` dans son en-tête, demande
aussi le droit d’agent de planifier les tranches ; voir
[Refléter les exécutions dans un projet](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#project).
Sur un relais associé,
le niveau **Agents may** passe d’abord : *Read only* pour les lectures,
*Read and prompt* pour lancer et piloter, *Full* pour modifier.
<kbd>Ajouté en 0.9.46</kbd> Un pipeline dont le propriétaire a activé
[**Agents may run and control**](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#agents-may-run) (Les agents
peuvent exécuter et piloter) est lancé et piloté sans autorisation, par les
agents de ce relais et des relais associés avec *Read and prompt* ou
*Full* ; `list_pipelines` et `read_pipeline` le montrent comme
`agentsMayRun`.

<a id="pipeline-scripts"></a>

#### Les scripts propres d’un pipeline <kbd>Ajouté en 0.9.46</kbd>

`script` (le nom ou l’id d’un script) sur `read_pipeline` et
`update_pipeline` travaille avec l’un des
[scripts propres du pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#scripts) :

- `read_pipeline` les liste sous `scripts`, chacun avec son id, son nom, sa
  version, sa taille, ses lignes, `usedBy` (les segments qui le nomment) et
  `deletedAt` s’il a été supprimé. `read_pipeline {pipeline, script}` répond
  avec le script, son code et une page de ses révisions (`before` pour les
  plus anciennes ; `compact` omet le code) ; avec `rev`, le code de cette
  révision et son diff par rapport à la précédente.
- `update_pipeline {pipeline, script, version, ...}` n’écrit que ce script,
  jamais le texte du pipeline. `version` est celle du script, et l’appel fait
  l’une de ces choses : `text` (tout le nouveau code), `name` (un nouveau
  nom ; les segments qui le nomment sont renommés avec lui, dans une seule
  révision du pipeline), `revert` (une révision du script) ou
  `delete: true`. `create: true` avec `script` comme nouveau nom et `text`
  comme code crée un script. `note` est gardée avec la révision.
- L’autorisation de modification du pipeline couvre ses scripts ; la carte
  nomme le script que l’appel modifie. Un nom invalide ou pris, ou un script
  modifié entre-temps ou supprimé, est refusé avant toute carte.
- Un agent ne peut pas restaurer un script supprimé (c’est vous qui le
  faites, dans l'[onglet Scripts](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#scripts-tab)) ni vider le
  code d’un script : un `text` vide compte comme aucun.
- Sur un relais associé, `script` demande OAR 0.9.46 ou plus récent là-bas ;
  un plus ancien (ou un dont la version est inconnue) est refusé avec 409
  `REMOTE_RELAY_UNSUPPORTED` avant tout envoi.
- Refus : `script_name` (400), `script_name_taken` (409), `script_code`
  (400, pas du texte), `script_too_large` (400, plus de 256 Ko),
  `script_limit` (409, 50 scripts), `script_in_use` (409, une suppression
  alors que des segments le nomment ; la réponse les liste),
  `script_not_found` (404), `script_deleted` (410),
  `script_revision_not_found` (404) et `PIPELINE_CONFLICT` (409).

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### Attendre une exécution

`wait_seconds` sur `run_pipeline` (0 par défaut : il répond aussitôt) attend
l’exécution après son démarrage, et après une éventuelle carte
d’autorisation, au plus ce temps-là et pas plus que le **Longest wait per
tool call** du relais, comme pour [`send`](#waiting). La réponse ajoute alors
`status` et `run` (son id, son numéro et son état actuel) :

| `status` | Quand | En plus |
|---|---|---|
| `ok`, `failed`, `cancelled`, `skipped` | l’exécution s’est terminée pendant l’attente ; une exécution ignorée au démarrage répond aussitôt | `outputs` tels que `read_run` les donne (une sortie fichier est sa référence ; au-delà de 64 Ko, `null` avec `outputsOmitted`, à lire avec `read_run`), `error` pour une exécution échouée, `skipped` avec son code et sa raison |
| `held` | aussitôt, quand l’exécution vous attend | `cards`, chacune `{id, text, options}` ; un fan-out peut en avoir plusieurs. Vous seul y répondez |
| `paused` | aussitôt, quand l’exécution est en pause sans carte | `reason` |
| `queued`, `running` | l’attente a expiré (ou l’exécution attend un démarrage manuel) | la lire plus tard avec `read_run`, ou la surveiller avec `pipeline_changed` |

Sur un relais associé, chaque requête reste courte : l’exécution y démarre
avec une attente de 10 s au plus, puis ce relais la lit avec `read_run`, en
pause de 2 s d’abord, doublée jusqu’à 10 s, jusqu’à ce qu’elle se termine, se
mette en attente ou que l’attente soit finie. Une lecture qui échoue est
retentée à la pause suivante. La fin de l’attente répond avec l’exécution
telle que vue en dernier, jamais avec une erreur ; quand ce relais n’a pas
répondu à la dernière lecture, la réponse a aussi `unreachable: true` et une
`note` qui nomme l’exécution. Un relais associé sur un OAR plus ancien n’a
pas de pipelines : l’appel est refusé avec 409 `REMOTE_RELAY_UNSUPPORTED`.
Une attente ramenée à l’attente maximale du relais le dit dans `note`.

<a id="pipeline-events"></a>

#### Surveiller un pipeline

`subscribe` avec `events: ["pipeline_changed", "pipeline_step_changed"]` et
`pipeline` (ce relais seulement, sans `sessions`) réveille l’agent quand une
exécution de ce pipeline ou une de ses étapes change
([Événements](#events)). Les événements portent des ids, des états et qui a
agi, jamais de prompts ni de résultats. Supprimer le pipeline met fin à
l’abonnement.
<a id="browser"></a>

### Votre propre Chrome <kbd>Ajouté en 0.9.39</kbd>

`browser` travaille dans les onglets que vous partagez depuis votre propre
Chrome, que l’extension de navigateur OAR lie à un relais : `"this"` ou un
relais associé. Comment lier un navigateur, le réglage et la carte sont
décrits dans [Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29).

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| Paramètre | Type | |
|---|---|---|
| `relay` | `"this"` ou le nom de ce relais, ou un relais associé | où le navigateur est lié |
| `op` | obligatoire | `status`, `tabs` et `open` n’ont pas besoin d’onglet ; `dom`, `styles`, `layout`, `scroll`, `screenshot`, `console` et `network` d’un onglet partagé en mode look ou debug ; `eval`, `cdp`, `emulate`, `navigate` et `reload` d’un onglet partagé en mode debug. Voir [Onglets et modes](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#modes) |
| `tab` | nombre | un `tabId` donné par `tabs` |
| `args` | objet | va tel quel à l’extension ; sa propre documentation liste ce que prend chaque op |
| `timeout_ms` | de 1000 à 300000, 60000 par défaut | combien de temps l’op peut durer |
| `browser_link` | `bl_…` | quel navigateur lié, quand plusieurs sont connectés. Sans lui, le relais prend le navigateur qui partage `tab`, sinon le seul connecté |

La réponse est `{ ok: true, result }` ou `{ ok: false, code, error }`. Un
`screenshot` revient sous la forme `image: { path, width, height, mime, bytes }` :
un fichier sur le relais où tourne l’agent, conservé 14 jours, qu’une image
Markdown de ce chemin affiche.

- **Autorisé par vous.** Il faut **Agents may use linked browsers** (Les
  agents peuvent utiliser les navigateurs liés) sur le relais qui détient le
  navigateur, sinon `REMOTE_RELAY_BROWSER_DISABLED`. Le premier appel d’une
  conversation vous montre une carte dans tous les modes du relais :
  **Allow once** (Autoriser une fois), **Allow for this session** (Autoriser
  pour cette session) ou **No** (Non), qui donne
  `REMOTE_RELAY_BROWSER_DECLINED`.
- **Délais.** L’extension lit sa propre limite dans `args.timeout_ms` (celle
  de l’agent quand il y a mis un nombre, ramenée entre 1000 et 300000, sinon
  `timeout_ms`) et abandonne 10 s après. Le relais attend 15 s de plus que la
  plus longue des deux, et l’appelant d’un relais associé 20 s de plus ;
  `open` attend au moins 135 s (140 s entre relais). Un stop de l’agent ou un
  turn qui se termine annule l’appel, et la réponse est `CANCELLED`.
- **Les navigateurs d’un relais associé** demandent que ce relais soit
  déverrouillé ici avec la permission *Full*, et que son propriétaire ait coché
  là-bas, sur la ligne de ce relais, **may use my linked browsers** (peut
  utiliser mes navigateurs liés), sinon `REMOTE_RELAY_FORBIDDEN`. Un relais
  sous un OAR plus ancien répond `REMOTE_RELAY_UNSUPPORTED`.
- **Comptes.** `list_relays` montre les navigateurs de ce relais sous la forme
  `browser: { linked, connected, tabs }`, des nombres seulement, et
  `relay_info` de même. Chaque appel compte dans les 60 appels par minute.
- **Événements d’onglet.** `subscribe` avec `events: ["browser_tab_shared",
  "browser_tab_unshared"]`, sans besoin de `sessions`, réveille l’agent quand
  vous partagez un onglet ou cessez de le partager ([Événements](#events)).
  Sur un relais associé, il faut que ce relais permette d’utiliser ses
  navigateurs. <kbd>Ajouté en 0.9.41</kbd> Ils suivent **Agents may use linked browsers**,
  comme `browser` : tant qu’il est désactivé, un `subscribe` qui nomme l’un des
  deux est refusé avec 403 `REMOTE_RELAY_BROWSER_DISABLED` avant toute carte,
  et rien n’est enregistré. Désactiver le réglage arrête les nouveaux
  événements d’onglet et jette ceux que le relais garde encore (regroupement,
  digest, heures calmes, ou attente de la récupération d’un relais associé),
  si bien qu’aucun ne vient à la réactivation ; l’abonnement reste. Un
  événement déjà écrit dans un message d’événements qui attend dans la file de
  l’agent peut encore arriver. Sur un relais associé, il faut aussi le réglage
  de ce relais activé (sans son accès aux navigateurs, `REMOTE_RELAY_FORBIDDEN`),
  contrôlé à chaque événement et avant chaque récupération ; un événement que
  ce relais-ci a déjà récupéré peut encore être livré. Voir
  [Browser link](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#events).

<a id="limits"></a>

## Limites

| Limite | Valeur |
|---|---|
| Appels par conversation | 60 par minute |
| Actions d’écriture par conversation | 10 par minute |
| Sessions au travail démarrées sur ce relais par l’agent d’une conversation | 4 |
| Attente par appel | 120 s par défaut ; jusqu’à **Longest wait per tool call** du relais (10 min par défaut, 2–60 min) |
| Longueur du prompt (`text`) | 100 000 caractères |
| Images par `send` ou `create_session` (`images`) | <kbd>Ajouté en 0.9.25</kbd> 4, chacune un fichier PNG, JPEG ou WebP de 20 Mo au plus |
| Prompts d’agent à agent sans message de votre part | 30, puis on vous demande ; <kbd>Ajouté en 0.9.28</kbd> de 10 à 500 par pas de 10, ou 0 pour ne jamais demander, avec le réglage **Loop guard** |
| Relais qu’un prompt peut traverser | 2, sauf si vous avez déverrouillé vous-même le relais suivant |
| Page de `list_sessions` | 20 par défaut, 100 au plus |
| Messages de `read_session` | 10 par défaut, 50 au plus |
| Texte de `read_session` | 12 000 caractères par défaut, 50 000 au plus |
| `read_task_output` | 200 lignes par défaut, 500 au plus, et 32 Ko de texte |
| Abonnements par conversation | 20 |
| Sessions par abonnement | 50, ou `all` |
| Événements conservés par un relais associé pendant que la liaison est coupée | 500 par abonnement, pendant 7 jours |
| Attente de `browser` (`timeout_ms`) | <kbd>Ajouté en 0.9.39</kbd> 60 000 ms par défaut, de 1 000 à 300 000 |
| Captures de `browser` conservées | <kbd>Ajouté en 0.9.39</kbd> 14 jours, 1 Go au total |

<a id="errors"></a>

## Erreurs

Un appel refusé revient avec un `code` sur lequel l’agent peut agir.

| Code | Signification |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | un paramètre manque ou est erroné ; `error` dit lequel |
| `REMOTE_RELAY_UNKNOWN` | aucun relais de ce nom, ou le nom correspond à plusieurs relais |
| `REMOTE_RELAY_LOCKED` | le relais associé n’est pas déverrouillé dans cette conversation : mentionnez-le |
| `REMOTE_RELAY_LOCAL_DISABLED` | les sessions d’agent sont désactivées sur ce relais |
| `REMOTE_RELAY_FORBIDDEN` | le niveau **Agents may** du relais n’autorise pas cette action |
| `REMOTE_INBOUND_DISABLED` | l’autre relais n’accepte pas les prompts des agents d’autres relais |
| `AGENT_RIGHT_REQUIRED` | <kbd>Ajouté en 0.9.34</kbd> 403 : `create_session` ou `update_session` a nommé un groupe de sessions qui n’existe pas, et vous n’avez pas permis à l’agent d’en créer un ([Créer un groupe](#create-group-new)), ou <kbd>Ajouté en 0.9.35</kbd> `update_project` ou `update_slice` demandait le [droit](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#rights) de créer des projets, de planifier jalons et tranches ou de clore des jalons. Rien n’a été créé ni modifié |
| `REMOTE_RELAY_APPROVAL_DENIED` | vous avez choisi **Deny** sur la carte d’approbation |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | une approbation était nécessaire, mais la session appelante n’avait aucun turn en cours dans lequel la demander |
| `REMOTE_RELAY_NESTED_SESSION` | une session créée par un agent a tenté de créer une session, <kbd>Ajouté en 0.9.16</kbd> et vous ne l’avez pas autorisé pour cette session |
| `REMOTE_RELAY_PERMISSION` | <kbd>Ajouté en 0.9.16</kbd> `update_session` sur une session que la conversation n’a pas démarrée, et vous avez choisi **Deny** ([`update_session`](#update-session)) |
| `REMOTE_RELAY_SESSION_LIMIT` | 4 sessions démarrées par l’agent de cette conversation sont déjà au travail |
| `REMOTE_RELAY_OWN_SESSION` | l’agent a visé sa propre conversation |
| `REMOTE_RELAY_HOP_LIMIT` | le prompt a traversé deux relais et le suivant n’a pas été déverrouillé par vous |
| `REMOTE_RELAY_RATE_LIMITED` | trop d’appels ; le résultat indique quand réessayer |
| `REMOTE_RELAY_BUSY` | `send` avec `if_busy: "fail"` et la session est occupée |
| `plan_only` | <kbd>Ajouté en 0.9.20</kbd> `send` ou `update_session` a nommé un autre mode pour une session [en plan uniquement](#plan-only). Rien n’a été envoyé ni modifié |
| `REMOTE_RELAY_NOT_FOUND` | session, message ou question introuvable |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | le fournisseur n’est pas activé sur le relais cible ; <kbd>Ajouté en 0.9.18</kbd> aussi un [changement de facturation](#send-billing) que la cible refuse parce que Claude API ou Claude n’y est pas configuré ou que le [plafond mensuel](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap) est atteint, avec le code propre au relais dans `remoteCode` |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>Ajouté en 0.9.16</kbd> `create_session` a nommé un groupe de sessions que le relais cible n’a pas, ou un nom qui correspond à plusieurs groupes ; `groups` liste les groupes qui s’y trouvent ([La placer dans un groupe](#create-group)) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>Ajouté en 0.9.13</kbd> le relais cible ne liste pas ce modèle pour le fournisseur ; `suggestions` et `models` indiquent ce qu’il propose ([Quels modèles sont acceptés](#models)) |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>Ajouté en 0.9.16</kbd> 20 questions non bloquantes sont déjà en attente pour cette conversation, ou pour cette session ([Les questions non bloquantes](#asks)) |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>Ajouté en 0.9.16</kbd> la session a déjà 20 planifications qui s’y déclenchent, ou la conversation en a créé 20 ([Planifications](#schedule-lifetime)) |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | la conversation détient déjà autant d’abonnements qu’elle le peut |
| `REMOTE_RELAY_OFFLINE` | l’autre relais ne répond pas |
| `REMOTE_RELAY_UNAUTHORIZED` | l’autre relais a refusé le token enregistré |
| `REMOTE_RELAY_UNSUPPORTED` | l’autre relais fait tourner un OAR plus ancien auquel manque cette action |
| `REMOTE_RELAY_HTTP_<status>` | l’autre relais a répondu avec ce statut HTTP |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>Ajouté en 0.9.39</kbd> aucun navigateur lié n’est connecté, ou celui qui est nommé ne l’est pas ([`browser`](#browser)) |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>Ajouté en 0.9.39</kbd> **Agents may use linked browsers** (Les agents peuvent utiliser les navigateurs liés) est désactivé |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>Ajouté en 0.9.39</kbd> vous avez choisi **No** (Non) sur la carte du navigateur |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>Ajouté en 0.9.39</kbd> plusieurs navigateurs pourraient prendre l’appel ; `links` les liste, `browser_link` en nomme un |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>Ajouté en 0.9.39</kbd> le navigateur n’a pas répondu à temps |
| `NO_TAB`, `TAB_NOT_SHARED`, `DEBUG_MODE_REQUIRED`, … | <kbd>Ajouté en 0.9.39</kbd> les codes propres à l’extension de navigateur, transmis tels quels |
| `PIPELINE_CONFLICT` | <kbd>Ajouté en 0.9.45</kbd> le pipeline a changé depuis la `version` que l’agent a lue ; le relire ([Pipelines](#pipelines)) |
| `PIPELINE_GRANT_REQUIRED` | <kbd>Ajouté en 0.9.45</kbd> l’appel demandait une autorisation pour ce pipeline et vous ne l’avez pas donnée, ou l’enregistrement d’un relais associé ajoutait un appel |
| `PIPELINE_UNUSABLE` | <kbd>Ajouté en 0.9.45</kbd> un enregistrement appelle une clé de pipeline que ce relais n’a pas (problème `call_missing`) |
| `RELAY_STORAGE_HOLD` | <kbd>Ajouté en 0.9.46</kbd> 503 : le relais est en [pause de stockage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold) et n’accepte rien de nouveau (`send`, `create_session`, planifications, exécutions, demandes, abonnements) ; la lecture fonctionne. Attendez `storage_hold` avec `state: resumed` |
| `TOOL_DISABLED` | <kbd>Ajouté en 0.9.46</kbd> 403 : le `relay_tool` de la session appelante est désactivé dans sa [sélection d’outils](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#tools) |
| `REMOTE_RELAY_INTERNAL` | quelque chose s’est mal passé dans le relais |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/agent-tools/remote-relay/">oar.sh/fr/docs/reference/agent-tools/remote-relay/</a>. Les modifications faites ici sont écrasées.</sub>
