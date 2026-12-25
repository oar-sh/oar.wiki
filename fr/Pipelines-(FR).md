<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Pipelines) · [Deutsch](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un pipeline est un travail en étapes fixes que le relais exécute pour vous :
un agent rédige, un script fait le rendu, un second agent vérifie, vous
validez, un appel HTTP publie. Vous le construisez une fois dans le
navigateur, en graphe ou en texte, et le relais l’exécute à la main, selon une
planification, depuis un webhook ou sur un événement du relais, et garde
chaque exécution, chaque étape et chaque tentative. Les agents lisent,
modifient et lancent des pipelines avec
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#pipelines), avec
votre accord.

Cette page est le guide de l’utilisateur. La référence complète, avec chaque
type de segment, chaque propriété, chaque limite et deux exemples détaillés,
est le [guide des pipelines dans le dépôt](https://github.com/oar-sh/oar/blob/v0.9.48/docs/pipelines.md).

<a id="concepts"></a>

## Ce qu’est un pipeline

- **Pipeline** : un fichier nommé, enregistré avec chaque révision. Sa *clé*
  est son nom court, comme `nightly-report`. Un pipeline est un
  **brouillon** ou il est **actif** : un brouillon peut encore avoir des
  problèmes et ne s’exécute jamais ; un pipeline actif n’en a aucun et
  s’exécute quand quelque chose le lance.
- **Segment** : une partie du travail, avec un type : `agent`, `check`,
  `script`, `image`, `audio` <kbd>Ajouté en 0.9.46</kbd>, `owner_gate`, `branch`, `http`, `fanout`, `join`,
  `pipeline` (exécute un autre pipeline), `wait_control` (attend un
  interrupteur), `resources` (lit ce que le relais a de libre) ou `pick`
  (choisit une de ses entrées).
- **Port** : une valeur nommée et typée qu’un segment reçoit ou fournit :
  du texte, un nombre, du JSON, un fichier, une image, une liste et plus. Une
  *liaison* relie une entrée à une entrée du pipeline ou à la sortie d’un
  autre segment.
- **Route** : un saut sur une décision : la condition d’un branch, l’option
  que vous choisissez à un point de validation, ou là où va une étape qui a
  échoué. Une route vers un segment antérieur le relance avec un retour.
- **Exécution** : un passage dans le pipeline, numéroté par pipeline. Une
  exécution garde la révision avec laquelle elle a commencé ; une
  modification du fichier ne touche pas les exécutions déjà en cours.
- **Étape** : le travail d’un segment dans une exécution. Chaque essai est
  une *tentative* ; les tentatives précédentes restent enregistrées.
- **Exécuteur** : qui fait une étape d’agent ou de vérification : une
  nouvelle session par étape, une session pour toute l’exécution, une session
  que le pipeline garde, ou une de vos sessions existantes.

**Ressources, choix et la queue du GPU.** Une étape `resources` lit ce que ce
relais a de libre maintenant (mémoire, CPU, la charge sur 1 minute, l’espace
disque libre à un chemin, la place GPU et sa queue) et peut vérifier des
minimums, avec `enough` et `why` comme sorties. Un `pick` choisit un
candidat parmi plusieurs selon une condition `where`, `order_by` et
`prefer` ; chaque entrée est facultative, c’est donc là que les branches se
rejoignent, et il réussit quand même, avec `none`, quand il ne reste rien.
Les étapes qui ont besoin du GPU attendent dans une seule queue par relais :
un segment de script avec `needs: [gpu]` attend l’unique place GPU du
relais, dans l’ordre entre pipelines et exécutions, même après un
redémarrage, et affiche *waiting for GPU (2nd in line)* pendant qu’il attend.

<a id="view"></a>

## La vue Pipelines

**🔀 Pipelines** dans l’en-tête, ou dans le menu **︙**, ouvre la liste des
pipelines de ce relais : chacun avec son état (*draft*, *active* ou *active
· paused*), sa révision, ses problèmes, quand il a changé, sa dernière
exécution (*last run succeeded …*), combien d’exécutions attendent, et
*queue full (N)* quand la queue est pleine. Un pipeline avec des
interrupteurs les montre sous sa ligne. **+ New pipeline** (Nouveau pipeline)
demande une clé et un titre et crée un brouillon vide. Une adresse avec
`?pipeline=<key>` ouvre un pipeline, et `?pipeline=<key>&run=<run id>` une de
ses exécutions.

<a id="editor"></a>

## L’éditeur

Un pipeline ouvert a six onglets :

- **Canvas** (Canevas) : les segments en graphe. La **palette** au-dessus a
  une entrée par type de segment, chacune avec une icône et une infobulle qui
  dit ce qu’il fait : appuyez sur une entrée pour ajouter un segment, ou
  faites-la glisser sur le canevas. Tracez une liaison d’un port de sortie à
  un port d’entrée ; une liaison que le pipeline ne peut pas accepter est
  refusée avec la raison (*Not wired: …*). Sélectionnez un segment pour le
  modifier dans le **panneau des propriétés** à côté du canevas, qui affiche
  un court texte d’aide sous chaque libellé. **Delete** ou **Backspace**
  supprime la liaison ou le segment sélectionné.
- **Text** (Texte) : le fichier lui-même, vérifié pendant la saisie, chaque
  erreur et chaque problème marqué sur sa ligne. Tant que le texte a des
  erreurs, le canevas est en lecture seule jusqu’à ce qu’il se lise à nouveau.
- **Scripts** <kbd>Ajouté en 0.9.46</kbd> : les scripts propres du pipeline ; voir
  [L’onglet Scripts](#scripts-tab).
- **History** (Historique) : chaque révision avec son diff et qui l’a faite,
  et **Revert to revision N** (Revenir à la révision N).
- **Triggers** (Déclencheurs) : les planifications, les webhooks avec leurs
  secrets, et les déclencheurs ignorés.
- **Runs** (Exécutions) : les exécutions du pipeline ; voir
  [Suivre les exécutions](#runs).

<kbd>Ajouté en 0.9.47</kbd> Les liaisons sur le canevas évitent les cartes : une courbe
douce là où elle tient, sinon à angle droit autour d’elles, et tout droit dans
la carte pour le dernier tronçon. **Arrange** (Disposer), à côté des boutons
de zoom, dispose de nouveau tous les segments en colonnes, à partir des
entrées à gauche ; **Save** garde cette disposition. Un pipeline sans positions, nouveau ou
importé en texte, est disposé à son ouverture ; les positions que vous avez
placées restent jusqu’à ce que vous appuyiez sur **Arrange**. Dans des
dispositions très grandes ou très chargées, quelques liaisons peuvent encore
croiser une carte ; **Arrange** y remédie.

<kbd>Ajouté en 0.9.48</kbd> Chaque appui sur **Arrange** donne une autre disposition
compacte. **Arrange+**, à côté, prend plus de place et place les segments de
sorte que les liaisons puissent courir en simples courbes sans carte sur leur
chemin. Il ne peut pas toujours dégager toutes les liaisons (segments câblés
en cercle, beaucoup de liaisons vers un segment, des centaines de segments),
mais il ne retient jamais un placement où plus de liaisons ont une carte sur
leur chemin qu’à présent. Appuyez sur l’un ou l’autre quelques fois pour
trouver la disposition la plus facile à lire.

Le cadre **Executor** (Exécuteur) du panneau des propriétés fixe qui fait les
étapes d’agent et de vérification, pour tout le pipeline ou pour un segment :
son type (*temporary*, *spawned* ou *permanent*), le relais, et le
fournisseur, le modèle, l’effort de raisonnement et le mode, tirés des mêmes
listes que **New Chat** (Nouveau chat). Choisir un fournisseur efface un
modèle ou un effort qu’il ne propose pas ; une valeur du fichier absente des
listes reste, marquée comme non disponible. Nommez un modèle : une étape dont
l’exécuteur n’en nomme aucun échoue sans créer de session. Le dossier de
travail (`cwd`) se règle ici aussi ; avec des espaces réservés, il doit se
trouver dans le [dossier des pipelines](#folder).

**Save** (Enregistrer) garde votre modification comme nouvelle révision.
**Make active** et **Make draft** (Activer / Repasser en brouillon) changent
l’état ; seul un pipeline sans problème peut être actif. Si quelqu’un a
enregistré entre-temps, l’éditeur propose **Load theirs (drop mine)**
(Charger la leur, abandonner la mienne) ou **Keep mine** (Garder la mienne).
La section **Controls** (Interrupteurs) du panneau des propriétés ajoute,
renomme et supprime des [interrupteurs](#controls), et son champ **Use**
(Usage) contient une ligne pour les agents : quand lancer le pipeline et avec
quelles entrées.

**Sur un téléphone tenu droit** (un écran de 600 pixels de large au plus),
l’éditeur est en lecture seule : vous pouvez regarder le canevas, le texte et
l’historique, et **Run…** (Exécuter…) et les interrupteurs fonctionnent
toujours. **+ New pipeline** est masqué, et la liste dit *To create or edit a
pipeline, turn your phone sideways or use a wider screen.* Un téléphone tenu
de côté peut créer et modifier. L’onglet Runs montre la liste,
puis l’exécution avec ses étapes, puis le détail de l’étape, sans canevas, et
les boutons d’une exécution en attente prennent toute la largeur.

<a id="file"></a>

## Le fichier en bref

Un pipeline est un fichier Markdown : un en-tête entre deux lignes `---`, dans
un petit sous-ensemble strict de YAML, qui nomme les segments, leurs liaisons
et leurs réglages, puis une section `##` par segment qui contient son prompt.

```markdown
---
pipeline: nightly-report
title: Nightly report from the build log
version: 1
use: Run after the nightly build; give the log as inputs.log.
executor:
  kind: temporary
  provider: claude
  model: claude-sonnet-5-5
inputs:
  - name: log
    type: text
segments:
  draft:
    type: agent
    inputs: { log: inputs.log }
    outputs:
      - name: report
        type: text
    timeout_minutes: 30
  review:
    type: check
    inputs: { report: draft.report }
    executor_must_differ_from: draft
    timeout_minutes: 20
    failure: { then: draft }
  approve:
    type: owner_gate
    inputs: { report: draft.report }
    options: [Send, Drop]
    on: { Send: post }
  post:
    type: http
    method: POST
    url: https://reports.example.com/api/nightly
    headers:
      authorization: "Bearer {{ secret.REPORT_TOKEN }}"
    body: { text: "{{ draft.report }}" }
---
Writes the nightly report and has a second agent check it.

## draft
Summarise the build log below for the team: what failed, what is new, in
at most ten lines.

## review
Check that the report matches the log and leaves nothing that failed out.

## approve
Send the nightly report?
```

- `{{ inputs.<port> }}`, `{{ <segment>.<port> }}`, `{{ run.id }}` et
  `{{ run.marker }}` (comme `nightly-report#12`) sont remplis au début d’une
  étape. `{{ secret.NAME }}` ne fonctionne que dans `url`, `headers` et
  `body` d’un segment http ; vous définissez les secrets dans **⚙️ Settings →
  Security → Secrets** (Réglages → Sécurité → Secrets), et la valeur d’un
  secret est remplacée par `[secret NAME]` partout où elle apparaîtrait.
  <kbd>Ajouté en 0.9.47</kbd> Chaque secret peut y porter une description de votre choix,
  par exemple le bot ou la plateforme auquel il sert ; elle ne fait pas
  partie de la valeur.
- Une étape d’agent ou de vérification rend son résultat avec `relay_tool`
  `step_result` ; le relais le vérifie par rapport aux ports de sortie. Un
  turn qui se termine sans résultat laisse l’étape en cours, donnez donc aux
  segments d’agent et de vérification un `timeout_minutes`.
- Une vérification répond `{ "ok": true or false, "findings": [...] }`. Un
  résultat non ok fait échouer la tentative, et `failure: { then: draft }`
  renvoie le travail à `draft` avec les constats comme retour.
- <kbd>Ajouté en 0.9.47</kbd> `failure: { skip: true }` permet à une exécution de
  continuer après une étape qui a échoué : une fois ses nouvelles tentatives
  épuisées, l’étape se termine comme *skipped after failure* au lieu de
  retenir l’exécution. Elle garde son erreur, et ses sorties sont omises,
  donc les étapes qui en ont besoin sont aussi ignorées, et une entrée
  marquée `required: false` s’exécute sans la valeur. Il ne peut pas être
  combiné avec `then`. Certains échecs retiennent encore l’exécution, comme
  une annulation, un enfant arrêté, une perte au redémarrage ou une limite.
  L’en-tête de l’exécution, `read_run` et `run_pipeline` avec `wait_seconds`
  comptent ces étapes (`skippedAfterFailure`).
- Un point de validation met une carte dans votre boîte de réception ;
  l’option que vous choisissez décide où va l’exécution. Dans l’exemple,
  **Drop** n’a pas de route, donc `post` est omis et l’exécution se termine
  sans rien envoyer.
- Un fichier illisible est refusé et n’est pas enregistré. Un fichier avec des
  *problèmes*, comme une liaison vers un port qui n’existe pas, peut être
  enregistré comme brouillon, mais pas activé. Chaque problème indique sa
  ligne.

<a id="running"></a>

## Lancer un pipeline

**Run…** dans l’éditeur ouvre un formulaire avec un champ par entrée du
pipeline, la valeur par défaut en texte indicatif, et **Start run** (Lancer
l’exécution). La ligne en dessous dit si l’exécution a démarré, attend dans
la queue ou a été ignorée, et pourquoi. Votre propre **Run…** lance toujours
un pipeline actif.

Les autres façons de lancer une exécution sont des entrées sous `triggers:`
dans le fichier :

- **planification** : à une heure avec fuseau horaire, puis toutes les 5 à
  10 080 minutes. Une heure manquée pendant que le relais était arrêté se
  déclenche une fois à son retour.
- **webhook** : dans l’onglet **Triggers**, saisissez un nom de hook et
  appuyez sur **Make hook** (Créer le hook). Le secret n’est montré qu’une
  fois ; conservez-le et appuyez sur **Done, I kept it** (C’est fait, je l’ai
  conservé). Un autre programme lance alors une exécution avec un `POST` à
  l’adresse que montre l’onglet, le secret dans l’en-tête
  `X-OAR-Hook-Secret`. **New secret** (Nouveau secret) le remplace,
  **Delete…** (Supprimer…) met fin au hook.
- **événement** : un événement du relais, comme le `turn_end` d’une session
  ou une tranche d’un projet passée à `verified`. <kbd>Ajouté en 0.9.48</kbd> Aussi
  `session_idle_stopped`, quand le relais [arrête le worker d’une session
  inactive](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#idle-stop) (son détail nomme
  la session, son fournisseur, son modèle, son dossier, son projet et sa
  tranche, et les minutes d’inactivité), et `bot_message_received`, un message
  ou un appui sur un bouton depuis un [chat Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29)
  lié, filtré avec `bot` et `session`. Les événements ne peuvent
  pas boucler : un pipeline n’est pas lancé par ses propres changements, et
  une chaîne de pipelines lancés par des événements s’arrête après 3.

Les réglages de `run:` disent comment les exécutions s’alignent :
`parallel` (1 par défaut) exécutions à la fois, `queue_cap` (10 par défaut)
exécutions peuvent attendre, et `max_steps` (1–16, 4 par défaut) étapes d’une
exécution travaillent à la fois. Un déclencheur qui ne peut pas lancer
d’exécution en enregistre quand même une comme **ignorée**, avec la raison :
un brouillon, en pause, des entrées qui ne conviennent pas, ou une queue
pleine.

**Démarrage automatique.** Avec `run.autostart: false`, les exécutions venant
de planifications, de webhooks, d’événements et d’agents attendent dans la
queue, *waiting for a manual start* ; la liste des exécutions les marque
*waits for Start*. Votre propre **Run…** démarre toujours.

<a id="grant"></a>

### L’autorisation d’exécution

Un agent peut lire les pipelines et les exécutions sans demander. Pour
lancer ou piloter un pipeline existant, il lui faut une autorisation pour ce
pipeline, et une carte dans son turn vous la demande, au niveau le plus
étroit dont l’appel a besoin :

- Une **autorisation d’exécution** couvre `run_pipeline` et `control_run`.
  Sa carte dit *Allow this agent ("…") to run and control the pipeline "…"
  on …?* Elle laisse le pipeline tel quel : quand le pipeline a des segments
  de script, la carte dit qu’elle exécute leurs commandes telles quelles et ne
  laisse pas l’agent les changer.
- Une **autorisation de modification**, sur la carte *… to edit, run and
  control …*, laisse en plus l’agent modifier, supprimer et rétablir le
  pipeline, commandes de script comprises. <kbd>Ajouté en 0.9.46</kbd> Elle couvre aussi
  les scripts propres du pipeline : l’agent peut les créer, les modifier, les
  renommer, les rétablir et les supprimer sans redemander, et la carte le
  dit.

Les réponses sont **Allow once** (Autoriser une fois), **Allow for this
session** (Autoriser pour cette session) et **No** (Non) ; une autorisation
prend fin avec la session de l’agent. Créer un nouveau pipeline demande le
droit d’agent **Create pipelines** (Créer des pipelines) dans **⚙️ Settings
→ Relays → Agent rights** (Réglages → Relais → Droits des agents), avec
**Ask** (Demander) ou **Always allow** (Toujours autoriser) ; la session qui
a créé un pipeline peut le modifier, le lancer et le piloter jusqu’à la fin de cette session. Un agent qui enregistre un pipeline qui appelle d’autres pipelines a
aussi besoin d’une autorisation d’exécution pour chacun d’eux. Lier un
pipeline à un [projet](#project), c’est-à-dire ajouter ou changer
`project:`, demande aussi le droit d’agent de planifier les tranches,
**Plan milestones and slices** (Planifier jalons et tranches).

<a id="agents-may-run"></a>

### Les agents peuvent exécuter et piloter <kbd>Ajouté en 0.9.46</kbd>

**Agents may run and control** (Les agents peuvent exécuter et piloter) est
un interrupteur sur la page d’un pipeline, sous son titre, désactivé par
défaut. Activé, il permet aux agents de lancer le pipeline et de piloter ses
exécutions sans carte et sans autorisation : chaque agent de ce relais, et
les agents des relais associés dont l’association a la permission *prompt*
ou *full*.

<a href="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-agents-may-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47" alt="Un pipeline actif, Benchmark report, ouvert dans l’éditeur de pipelines d’OAR : sous son titre, l’interrupteur Agents may run and control est activé, avec la ligne qui dit ce qu’il fait et la note It has script segments (collect, render): agents run its commands as they are ; en dessous, le canevas avec ses trois segments, collect, render et review, et l’encadré Pipeline inputs"></picture></a>

- Modifier, supprimer et rétablir demandent toujours une autorisation de
  modification ; la lecture reste libre.
- Quand le pipeline a des segments de script, la page le dit : les agents
  exécutent alors leurs commandes telles quelles.
- Seul le propriétaire règle l’interrupteur, dans le navigateur ; aucun
  agent ne le peut, ni aucun champ du fichier du pipeline.
- Quand un agent modifie, supprime ou rétablit le pipeline, ou un pipeline
  qu’il appelle sur ce relais, l’interrupteur se désactive, et la page dit
  quelle session l’a fait et quand. Vos propres modifications le laissent
  activé.
- L’interrupteur ne donne aucun droit nouveau sur les pipelines qu’il
  appelle : un appel sur un relais associé est toujours vérifié par ce relais
  à chaque exécution.
- `list_pipelines` et `read_pipeline` le montrent comme `agentsMayRun`.

<a id="runs"></a>

## Suivre les exécutions

L’onglet **Runs** liste les exécutions du pipeline, les plus récentes en
premier, avec **Load older runs** (Charger les exécutions plus anciennes) à
la fin. Chaque ligne montre *Run n*, son état (*queued*, *running*, *held*,
*ok*, *failed*, *cancelled* ou *skipped*), comment elle a démarré, quand,
combien de temps elle a pris, sa révision, et pourquoi elle est en attente,
patiente ou a échoué.

Ouvrez une exécution pour la voir dessinée sur le canevas, comme la révision
qu’elle exécute : chaque segment montre l’état et la tentative de son étape.
Les étapes en cours ont une bordure colorée, celles réussies verte, celles
échouées rouge ; celles qui patientent une bordure en pointillés ; les
étapes ignorées et annulées sont estompées ; une étape en attente a une
bordure d’avertissement, et un point de validation qui vous attend brille.
L’en-tête de l’exécution dit quelle révision elle exécute, quand elle a
commencé et fini, pourquoi elle patiente, son erreur et ses entrées.
**← Runs** (← Exécutions) revient à la liste.

Choisissez un segment, ou une étape dans la liste à côté du canevas, pour
son détail : la tentative, l’élément du fan-out, le relais associé où elle a
tourné, la route qu’elle a prise, ce qu’elle attend, son erreur, le retour
pour la tentative suivante, et ses entrées et sorties. **Refused N×** (Refusé
N×) liste les résultats que son agent a envoyés et qui ne correspondaient pas
aux sorties. **Open session** (Ouvrir la session) ouvre la session de
l’étape ; **Log** (Journal) montre les 80 dernières lignes du journal d’un
script et suit une étape en cours. Une session qui travaille sur une étape
affiche dans son en-tête une pastille (*Started by pipeline K for run n,
step s*) qui ouvre le pipeline.

**La pastille du pipeline.** Tant qu’une session tient une étape d’une
exécution qui n’est pas terminée, une pastille nomme le pipeline pour lequel
elle travaille : dans sa ligne de la liste des conversations, avec *+N*
quand elle travaille pour plusieurs, et en premier parmi les pastilles de son
en-tête. Un appui sur la pastille ouvre cette exécution.

**L’arbre des appels.** Une exécution qui appelle d’autres pipelines, ou qui
a été appelée, montre son **Call tree** (Arbre des appels), chaque exécution
un lien avec son état ; la ligne et l’en-tête d’une exécution enfant nomment
l’exécution qui l’a appelée, et le détail d’une étape pipeline a **Open child
run** (Ouvrir l’exécution enfant).

<a id="holds"></a>

### Les attentes et comment y répondre

Une exécution *se met en attente* quand elle a besoin de vous : un point de
validation attend votre choix, une étape a échoué après ses nouvelles
tentatives et ses renvois, un branch est revenu en arrière 20 fois, ou une
[étape d’image](#images) dépasserait une limite. Une carte va alors à la
session de l’étape, ou à la conversation qui a lancé l’exécution. Une
exécution sans l’une ni l’autre, une que vous avez lancée avec **Run…** ou
qu’une planification, un webhook ou un événement a lancée, met sa carte dans
la boîte de réception comme *Not in a session*. Une attente sans carte
reçoit sa carte au démarrage du relais, une fois.

- La carte d’un point de validation demande *Pipeline \<key\>, run \<n\>:
  \<segment\> — …* avec les entrées du point de validation et ses options ;
  son détail liste chaque entrée d’image avec un lien vers son fichier. Taper
  un autre texte l’ajoute à la note du point de validation et repose la
  question.
- La carte d’une étape échouée propose **Retry \<segment\>** (Réessayer
  \<segment\>), **Send back to \<segment\>** (Renvoyer à \<segment\>) pour
  les segments précédents, et **Stop run** (Arrêter l’exécution).
- Un élément d’un fan-out qui n’a plus de tentatives met l’exécution en
  attente comme une étape échouée : sa carte propose **Retry this item**
  (Réessayer cet élément), **Drop this item and go on** (Écarter cet élément
  et continuer) et **Stop run**.
- Après 20 retours en arrière par des règles de branch : **Continue (20
  more)** (Continuer, 20 de plus) ou **Stop run**.

La même question apparaît dans l’en-tête de l’exécution ouverte dans
l’onglet Runs, *Held: … Answer here or on its card in the Inbox.*, avec les
mêmes boutons et un champ pour une réponse tapée. Répondez à l’un ou l’autre
endroit : l’autre se ferme, et une seconde réponse est refusée avec *This was
answered already*. Une carte ignorée ne termine pas l’exécution ; elle reste
en attente jusqu’à ce que vous répondiez dans la vue de l’exécution. Vous
seul répondez aux attentes ; les agents et les relais associés agissent sur
les exécutions avec `control_run`.

À part pour répondre, l’onglet Runs ne fait que montrer les exécutions.
Mettre en pause, reprendre, annuler, arrêter, relancer une étape, renvoyer
du travail, ou relancer et écarter un élément d’un fan-out, c’est un agent
qui le fait avec `control_run`.
Quand un agent relance ou écarte un élément avec `control_run`, c’est sa
propre commande, pas la réponse à l’attente.

<a id="controls"></a>

## Interrupteurs

Un pipeline peut déclarer des interrupteurs sous `controls:` dans son
en-tête, chacun activé ou désactivé, comme une *fenêtre de maintenance*.
Leurs valeurs vivent sur le relais, pas dans le fichier, donc en basculer un
ne crée pas de nouvelle révision.

- Chaque interrupteur, même renommé, commence désactivé jusqu’à ce que
  quelqu’un l’active ; un `default:` dans le fichier ne l’active pas.
- La liste Pipelines les montre sous la ligne du pipeline, et le pipeline
  ouvert sous son titre. Un appui en bascule un ; si le relais refuse, il
  revient en arrière et une courte note dit pourquoi. Chaque bascule est
  gardée dans l’historique du pipeline.
- Un segment lit un interrupteur comme l’entrée `controls.<key>` au début de
  son étape. Un segment `wait_control` met l’exécution en attente jusqu’à ce
  que l’interrupteur ait la valeur qu’il attend ; le basculer laisse
  l’exécution repartir aussitôt.
- Un agent bascule les interrupteurs avec `control_run` et `controls`, sous
  son autorisation d’exécution.

<a id="paired"></a>

## Étapes sur un relais associé

Un exécuteur avec `relay:` fait tourner sa session sur un
[relais associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29), et un segment de
script avec `relay:` y exécute son programme. Les deux demandent ici la
permission *Full* de l’association. Un script là-bas demande *Full* dans les
deux sens : la permission de ce relais pour celui-ci doit être *Full* elle
aussi, et son propriétaire coche **run pipeline scripts for it** (exécuter
des scripts de pipeline pour lui) sur la ligne de ce relais dans **⚙️
Settings → Relays** (Réglages → Relais). Avant qu’une étape d’agent ou de
vérification démarre ici, ses entrées de fichier venant de l’autre relais
sont copiées ici, 2 Gio au plus chacune et vérifiées par rapport à leur hash.

<a id="remote-call"></a>

### Y appeler un pipeline

Un segment `pipeline` avec `relay:` exécute un pipeline de ce relais associé
et en prend les sorties :

```yaml
resize:
  type: pipeline
  pipeline: resize-photos
  relay: relay-b
  inputs: { folder: inputs.folder }
  offline: skip
  timeout_minutes: 60
```

- Il suit le chemin des scripts là-bas : la permission *Full* dans les deux
  sens et **run pipeline scripts for it** cochée là-bas sur la ligne de ce
  relais dans **⚙️ Settings → Relays**, vérifiées à chaque appel.
- L’exécution enfant est une exécution de ce relais : son démarrage
  automatique, sa queue, ses attentes et ses cartes restent là-bas, et
  l’étape d’ici patiente avec la raison (*waiting for start on relay "…"*,
  *held on relay "…": …*). Ses sorties reviennent quand elle réussit.
- Le délai de l’étape, une annulation et la fin de l’exécution annulent
  l’exécution enfant là-bas ; une annulation que ce relais ne peut pas
  prendre maintenant est envoyée dès qu’il répond à nouveau, même après un
  redémarrage d’ici, pendant 24 heures au plus.
- Les niveaux d’appel se comptent à travers les relais : trois niveaux en
  tout, et aucun pipeline qui figure déjà parmi les exécutions appelantes.

<a id="offline"></a>

### Quand l’autre relais est hors ligne

`offline: fail`, la valeur par défaut, fait échouer une étape dont le relais
ne répond pas au démarrage (ses nouvelles tentatives s’appliquent).
`offline: skip` termine plutôt l’étape comme **ignorée**, sans nouvelle
tentative, sans attente et sans carte ; les étapes qui ont besoin de ses
sorties sont ignorées aussi. Une sortie de l’exécution lue directement sur
une telle étape est laissée hors des sorties de l’exécution, même requise,
au lieu de faire échouer l’exécution ; une sortie requise de l’exécution lue
sur une étape ignorée parce qu’elle avait besoin de cette étape fait toujours
échouer l’exécution, déclarez donc une telle sortie `required: false`.
Pendant qu’un script tourne, l’étape n’est
ignorée qu’une fois l’association affichée hors ligne ou ses vérifications
en échec depuis 90 secondes. Un refus de ce relais, comme une permission
inférieure à *Full*, fait toujours échouer l’étape.

Une règle de branch peut aussi demander avant : `if: "relay relay-b online"`
(ou `offline`) est vraie tant que ce relais répond.

<a id="images"></a>

## Étapes d’image

Un segment `image` envoie son prompt à une session d’image (un exécuteur
avec le fournisseur `openai` et un modèle gpt-image ou dall-e) et fournit
comme sorties les images que le turn a produites. `preset`, `size`, `quality`
et `count` sont les options d’image du turn, comme dans un chat d’image. Les
entrées d’image (PNG, JPEG ou WebP) partent avec le prompt pour que le modèle
les retouche ou s’en serve, 4 au plus par étape.

Les limites, dans cet ordre :

1. Le plafond quotidien d’images du relais, dans les réglages d’image : une
   étape qui le dépasserait échoue avec le texte du plafond, sans carte.
2. Les limites propres du pipeline sous `limits:` : `images_per_run` et
   `image_spend_per_day_usd`. Une étape qui en dépasserait une met
   l’exécution en attente avec une carte : **Allow N more images for this
   run** (Autoriser N images de plus pour cette exécution), **Raise the
   pipeline limit to M images** (Relever la limite du pipeline à M images ;
   une nouvelle révision pour les exécutions suivantes) ou **Stop run** ; la
   limite de dépenses propose la même chose en dollars. **Allow** et
   **Raise** ne comptent que si vous répondez sur la page propre de ce
   relais ; **Stop run** compte depuis n’importe où.

Une étape d’image ne tourne que sur ce relais ; une étape sur un relais
associé échoue.

<a id="audio"></a>

## Étapes audio <kbd>Ajouté en 0.9.46</kbd>

Un segment `audio` dit son prompt à voix haute avec la Realtime API
d’OpenAI, avec la clé OpenAI du relais, et transmet l’extrait sous forme de
fichier.

```yaml
narrate:
  type: audio
  outputs: [{ name: clip, type: audio }, { name: transcript, type: text }]
  voice: marin
  instructions: Warm and calm, a little slower than usual.
```

- Le prompt, ce sont les mots, 4 096 caractères au plus ; découpez un
  texte plus long avec un fan-out. Une voix par étape : un dialogue est un
  fan-out d’étapes audio et une étape de script qui assemble les extraits.
- `model` vaut par défaut `gpt-realtime-2.1-mini`, le modèle qu’OpenAI
  désigne pour remplacer les modèles de son point de terminaison de synthèse
  vocale, qui ferment le 2027-01-06. `voice` (par défaut `marin`),
  `instructions` (ton, émotion, rythme) et `speed` (0,25 à 1,5, par défaut 1 ;
  1,1 est un peu plus rapide).
- `format` vaut `wav` (par défaut) ou `pcm` (audio brut sans en-tête). Pour
  du MP3 ou d’autres formats, convertissez dans une étape de script.
- Une sortie `text` nommée `transcript` reçoit ce que le modèle dit avoir
  prononcé. OpenAI prévient que la parole peut ne pas correspondre mot pour
  mot au texte.
- Chaque extrait est comptabilisé selon la consommation qu’OpenAI annonce,
  sur le plafond propre du relais, **Daily audio cap (USD)** (Plafond
  journalier de l’audio, USD), dans **⚙️ Settings → Providers → OpenAI**
  (Réglages → Fournisseurs → OpenAI), USD 2 par défaut, avec **Allow past the
  cap for today** (Autoriser au-delà du plafond pour aujourd’hui). Une étape
  au-delà du plafond échoue avec `OPENAI_AUDIO_DAILY_CAP_REACHED` et sa règle
  d’échec s’applique. `limits: audio_per_run` du pipeline met une exécution en
  attente avec la même carte que `images_per_run`. Les compteurs d’une
  exécution additionnent son audio : `audio: { clips, seconds, usd }`.
- Pas de musique : la Realtime API ne produit que de la parole. Les modèles
  audio locaux tournent comme étapes de script.

<kbd>Ajouté en 0.9.46</kbd> Les fichiers sont reconnus à leurs octets comme MP3, AAC, OGG,
FLAC, WAV, WebM/Matroska et texte brut, si bien que les ports audio avec une
limite `mime` n’échouent plus avec `file_unmeasured`. La durée des fichiers
WAV, FLAC, MP3, OGG et WebM est lue dans leurs en-têtes, et `maxSeconds` est
vérifié par rapport à elle plutôt qu’à la durée annoncée.

<a id="scripts"></a>

## Les scripts propres d’un pipeline <kbd>Ajouté en 0.9.46</kbd>

Un pipeline peut garder ses scripts lui-même, au lieu de dépendre de
fichiers sur le disque du relais. Un segment de script en nomme alors un avec
`script` au lieu de `command` :

```yaml
render:
  type: script
  script: render_sheet.py
  args: [--ref, "{{ inputs.ref }}", --out, sheet.png]
  needs: [gpu]
  outputs:
    - name: sheet
      type: image
```

- Un script est un nom et son code, avec ses propres révisions, à part du
  texte du pipeline : enregistrer un script ne crée pas de nouvelle révision
  du pipeline ; seul un renommage le fait, puisqu’il renomme aussi le script
  dans les segments. Un pipeline a au plus 50 scripts, chacun d’au plus
  256 Ko de texte.
- Un nom fait au plus 64 caractères : lettres, chiffres, `_` et `-`, avec des
  points entre eux, comme `render_sheet.py` ou `tools.sh` ; il commence par
  une lettre ou un chiffre. Sont aussi refusés : `..`, les noms de
  périphériques Windows (`con`, `prn`, `aux`, `nul`, `com0`–`com9`,
  `lpt0`–`lpt9`, aussi avec une extension, comme `con.txt`, quelle que soit la
  casse) et les noms qui commencent par `psc_`, qui commence l’id d’un
  script. Son extension choisit le programme et les couleurs dans l’éditeur.
  `script` est toujours un nom, jamais un espace réservé ; `script` et
  `command` s’excluent l’un l’autre.
- **Quel code s’exécute.** Une exécution prend, à son démarrage, la révision
  la plus récente de chaque script que ses segments nomment, et ses étapes
  exécutent ce code, y compris lors d’une nouvelle tentative, d’un renvoi ou
  après un redémarrage du relais. Une modification d’un script compte à
  partir de l’exécution suivante. Les exécutions qu’une exécution appelle sur
  ce relais prennent leurs scripts tels qu’ils étaient au démarrage de la
  première exécution de l’arbre d’appels.
- **Valeurs.** `args` sont les arguments du script et acceptent des espaces
  réservés. Le code lui-même n’est jamais rempli : un `{{ ... }}` dans un
  script reste tel qu’écrit. Un script lit ses valeurs comme arguments, dans
  le fichier `OAR_STEP_INPUTS` ou dans l’environnement, et écrit son résultat
  dans `OAR_STEP_OUTPUTS`, comme toute étape de script.
- **Programme.** `program` dit ce qui exécute le script, sans shell : `auto`
  (par défaut : `.py` Python, `.sh` et `.bash` Bash, `.js`, `.mjs` et `.cjs`
  le Node.js propre du relais, `.ps1` PowerShell, `.cmd` et `.bat` cmd),
  `python`, `bash`, `node`, `powershell`, `cmd` (Windows seulement), ou une
  liste pour votre propre ligne de commande, comme
  `[/home/dev/venv/bin/python, -u]`. <kbd>Ajouté en 0.9.47</kbd> Sous Windows, un Python
  installé depuis le Microsoft Store est aussi trouvé. Sous Windows, `auto` ne choisit jamais
  Bash : choisissez-le. Ailleurs, un script dont `auto` ne connaît pas
  l’extension mais dont le code commence par une ligne `#!` s’exécute comme
  son propre programme. Un programme absent fait échouer l’étape avec
  `script_program` ; ce qui ne peut pas du tout tourner sur le relais est un
  problème à l’enregistrement.
- **cmd** relit sa ligne de commande : pour un script que cmd exécute, aucun
  argument ne peut contenir `&`, `|`, `<`, `>`, `^`, `%`, `!`, `"` ni un saut
  de ligne. Un tel argument est refusé (`script_args_cmd`), pas mis entre
  guillemets au jugé. Passez plutôt ces valeurs dans `OAR_STEP_INPUTS`.
- **Fichiers.** À chaque tentative, les scripts de l’exécution sont écrits
  côte à côte dans un dossier `<step id>.scripts` du dossier de l’exécution,
  pour qu’un script puisse en appeler ou en importer un autre. Le dossier de
  travail reste le `cwd` du pipeline.
- **Relais.** Les scripts d’un pipeline ne tournent que sur son propre
  relais ; un segment qui en nomme un et tourne sur un relais associé est un
  problème (`script_ref_relay`). Pour faire ce travail là-bas, donnez à ce
  relais un pipeline avec le script et [appelez-le](#remote-call).
- `script-programs`, comme `check` et `schema`, ne peut pas être la clé d’un
  pipeline (`PIPELINE_KEY_RESERVED`).

<a id="scripts-tab"></a>

### L’onglet Scripts

- La liste montre chaque script avec ses lignes et les segments qui
  l’utilisent (*used by render, pack* ou *not used*). **+ New script**
  (Nouveau script) demande un nom.
- Choisissez un script pour modifier son code, coloré selon son extension.
  **Tab** indente et **Shift+Tab** retire l’indentation ; appuyez sur
  **Escape**, puis **Tab**, pour quitter le champ.
- **Save script** (Enregistrer le script) garde le code comme prochaine
  révision du script, avec une note facultative ; le **Save** propre du
  pipeline en est séparé. Si quelqu’un d’autre a modifié le script entre-temps,
  l’onglet propose **Load theirs (drop mine)** (Charger la leur, abandonner la
  mienne) ou **Keep mine** (Garder la mienne).
- **History** liste les révisions du script avec leurs diffs ; rétablir l’une
  d’elles fait de son code une nouvelle révision.
- **Rename…** (Renommer…) renomme le script et les segments qui le nomment.
  **Delete…** (Supprimer…) est refusé tant qu’un segment utilise le script.
- Les scripts supprimés gardent leur historique et sont listés sous
  **Deleted (n)** (Supprimés, n) ; **Restore** (Restaurer) en ramène un sous
  son nom tant qu’aucun autre script ne le porte.

Dans les propriétés d’un segment de script, choisissez **Script of this
pipeline** (Script de ce pipeline) ou **Program on this relay** (Programme
sur ce relais). Pour un script, **Script** en choisit un ; à côté se trouvent
**New script** et **Edit script** (Modifier le script). **Program**
(Programme) propose **Automatic** (Automatique), qui montre ce que ce relais
trouve, comme *Automatic (python3)*, puis **Python**, **Bash**, **Node.js**,
**PowerShell**, **Windows batch** (Batch Windows) ou **Own** (Personnalisé),
votre propre ligne de commande, un argument par ligne.

<a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46" alt="L’éditeur de pipelines d’OAR sur l’onglet Scripts : + New script au-dessus de la liste avec collect_numbers.mjs, 9 lignes, used by collect, et render_sheet.py, 17 lignes, used by render ; render_sheet.py est ouvert dans l’éditeur de code coloré avec History, Rename et Delete au-dessus et Save script en dessous"></picture></a>

Les agents lisent et écrivent les scripts d’un pipeline par `relay_tool` ;
voir [Pour les agents](#agents).

<a id="project"></a>

## Refléter les exécutions dans un projet

Un pipeline peut refléter ses exécutions dans un
[projet](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) de ce relais. Avec `project:` dans
son en-tête, chaque exécution reçoit un jalon et une tranche par segment,
réservées et implémentées par les sessions des étapes, vérifiées par une
vérification réussie ou par le propriétaire qui a répondu à un point de
validation.

```yaml
project:
  key: website
  milestone: per_run     # or the key of an open milestone
```

- `milestone: per_run` crée un jalon par exécution, de clé
  `<pipeline>-<run number>` ; avec la clé d’un jalon, les tranches vont dans
  ce jalon ouvert.
- L’exécution est la source : modifier une tranche ne pilote pas
  l’exécution. Si le projet ou le jalon est introuvable, ou si le jalon n’est
  pas ouvert, l’exécution continue sans le reflet.
- Lier un pipeline à un projet, c’est-à-dire ajouter ou changer `project:`,
  demande le droit d’agent de planifier les tranches ; voir
  [L’autorisation d’exécution](#grant).

<a id="folder"></a>

## Le dossier des pipelines

Sans lui, le travail des pipelines a lieu dans la racine du workspace du
relais. Pour le garder dans un dossier à lui, réglez **⚙️ Settings →
Security → Pipeline folder** (Réglages → Sécurité → Dossier des pipelines)
sur le chemin absolu d’un dossier existant, comme `/home/dev/pipelines` ou
`C:\oar-pipelines`, et appuyez sur **Save**. Videz le champ pour revenir à la
racine du workspace.

- Une fois réglé, le `cwd` d’une étape de script, le `cwd` d’un exécuteur
  avec des espaces réservés et le dossier du fichier miroir d’un pipeline
  (`mirror:`, le fichier dans lequel chaque révision enregistrée est aussi
  écrite) doivent se trouver dedans. Un `cwd` relatif se lit depuis lui. Les liens
  qui en sortent sont refusés.
- Dès que le dossier est réglé, une étape de script dont le `cwd` était dans
  la racine du workspace mais hors du nouveau dossier échoue avec
  `cwd_refused`, et une étape d’agent ou de vérification dont le `cwd`
  d’exécuteur a des espaces réservés et se trouve hors du dossier échoue avec
  `executor_cwd_refused` : déplacez le travail dans le dossier ou donnez-lui
  un `cwd` dedans. Un `cwd` d’exécuteur sans espaces réservés n’est pas
  vérifié par rapport au dossier.
- Un chemin relatif, un fichier ou un dossier absent est refusé à
  l’enregistrement ; sous Windows, le chemin doit avoir une lettre de lecteur
  ou un partage réseau. Si le dossier disparaît plus tard, les étapes de
  script échouent avec `cwd_refused` et les étapes d’agent ou de vérification
  avec des espaces réservés dans le `cwd` de leur exécuteur avec
  `executor_cwd_refused` ; le relais ne revient jamais à la racine du
  workspace.
- Un changement s’applique aux étapes qui démarrent ensuite, sans
  redémarrage.
- `COPILOT_PIPELINE_ROOT` dans l’environnement du relais l’emporte sur le
  réglage (voir [Variables d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#relay)),
  et Settings l’affiche alors en lecture seule.
- Vous seul le réglez. Les agents et les relais associés ne peuvent ni le
  lire ni le changer. Un script que ce relais exécute pour un relais associé
  utilise le dossier de ce relais.
- Les sessions ne sont pas concernées : les nouveaux chats, l’explorateur de
  fichiers et les aperçus gardent la racine du workspace.

<a id="agents"></a>

## Pour les agents

Les agents travaillent avec les pipelines par `relay_tool`, sur ce relais ou
sur un relais associé ; les détails sont sur
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#pipelines).

- `list_pipelines` : les pipelines, chacun avec sa ligne `use`.
- `read_pipeline` : le texte, les problèmes, les révisions et les
  interrupteurs d’un pipeline, et les pipelines qu’il appelle et qui
  l’appellent.
- `update_pipeline` : en créer un, le modifier, l’activer, le supprimer ou
  le rétablir.
- <kbd>Ajouté en 0.9.46</kbd> Avec `script`, `read_pipeline` lit l’un des scripts propres
  du pipeline et ses révisions, et `update_pipeline` en crée un, le modifie,
  le renomme, le rétablit ou le supprime, sous l’autorisation de
  modification du pipeline. Un agent ne peut pas restaurer un script
  supprimé ni vider le code d’un script ; sur un relais associé, cela demande
  0.9.46 ou plus récent là-bas.
- `run_pipeline` : lancer une exécution ; avec `wait_seconds`, il répond
  ensuite par la fin de l’exécution avec ses sorties, ou par *held* avec ses
  cartes ou *paused* dès que l’exécution se met en attente ou en pause, ou
  par *queued* ou *running* quand l’attente arrive à son terme.
- `read_run` : une exécution, ses étapes et ses sorties, et son arbre des
  appels ; ou les exécutions d’un pipeline.
- `control_run` : mettre en pause, reprendre, annuler, arrêter, relancer ou
  renvoyer une exécution, et régler les interrupteurs d’un pipeline.
- `step_result` : rendre le résultat de la propre étape de l’agent.

`subscribe` avec `pipeline_changed` et `pipeline_step_changed` réveille un
agent quand une exécution de ce pipeline ou une de ses étapes change.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/pipelines/">oar.sh/fr/docs/pipelines/</a>. Les modifications faites ici sont écrasées.</sub>
