<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Updating-OAR) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR ne se met pas à jour tout seul en arrière-plan. Un relais peut chercher une
version plus récente, vous la signaler dans **Settings** (Réglages) et l’installer
quand vous appuyez sur **Update** (Mettre à jour) ou lancez
[`oar update`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#update). Rien ne s’installe sans vous, et la vérification qui trouve
une version reste désactivée tant que vous ne l’activez pas.

<a id="check"></a>

## La vérification des mises à jour

La vérification est désactivée par défaut. Un relais à qui l’on n’a jamais dit
le contraire n’envoie rien à oar.sh.

1. Ouvrez [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général).
2. Activez **Check for updates automatically** (Rechercher automatiquement les mises à jour).

Une fois l’interrupteur activé, le relais demande à oar.sh la version la plus
récente environ deux fois par jour : toutes les 12 heures, à une heure près,
pour que de nombreux relais ne demandent pas tous en même temps. Il demande aussi
une fois quand vous activez l’interrupteur, et une fois à chaque démarrage du
relais avec l’interrupteur activé. Désactiver l’interrupteur arrête les demandes.

Le bouton **Check for updates** (Rechercher des mises à jour) vérifie une fois,
quel que soit l’état de l’interrupteur. La ligne à côté affiche
`Last checked <date and time>`, ou `Never checked.`

<a id="request"></a>

### Ce que demande la vérification

Le relais demande un seul fichier, le manifeste `https://oar.sh/latest.json` : un
simple `GET` avec un en-tête `Accept: application/json`, et un en-tête
`If-None-Match` qui contient l’étiquette de la dernière réponse dès qu’il y en a
une, pour qu’un manifeste inchangé ne coûte aucun téléchargement. La requête ne
transporte ni version, ni token, ni compte, ni information sur la machine. Elle
attend au plus 5 secondes. Il n’y a aucun autre contact avec oar.sh.
L’installation d’une mise à jour s’adresse au registre npm, pas à oar.sh.

Le manifeste a une entrée par canal avec la version la plus récente, sa date de
publication, un lien vers ses notes de version et un indicateur `critical` :

```json
{
  "schemaVersion": 1,
  "channels": {
    "stable": {
      "version": "0.9.26",
      "publishedAt": "2026-11-11T21:47:17.741Z",
      "notesUrl": "https://github.com/oar-sh/oar/releases/tag/v0.9.26",
      "minNode": "22.13",
      "critical": false
    }
  }
}
```

Le relais lit l’entrée de son propre canal (voir [Canaux](#channels)), ou
l’entrée stable quand son canal n’en a pas. `minNode` indique la plus ancienne
version de Node.js sur laquelle la version publiée tourne ; ni le relais ni les installateurs
ne le lisent.

Une vérification automatique qui échoue (pas de réseau, un délai dépassé, une
réponse invalide) ne dit rien et réessaie à l’intervalle suivant. Un clic sur
**Check for updates** qui n’obtient aucune réponse exploitable affiche l’avis `Update check failed — the update
server could not be reached.` Un manifeste dont le `schemaVersion` n’est pas 1
arrête les vérifications jusqu’au redémarrage du relais et ajoute ` The relay could not read
the update feed — try updating manually.` à la ligne à côté du bouton.

<a id="found"></a>

### Quand une version est trouvée

Une version plus récente apparaît sous forme de ligne sous **Check for updates**
dans **Settings → General** :

```text
OAR 0.9.19 available
```

avec un lien **release notes** (notes de version) et les boutons **Update** et
**Dismiss** (Ignorer). Il n’y a ni bannière ni badge ailleurs, et quand la
vérification est désactivée, rien n’apparaît, car aucune version plus récente
n’est connue. **Dismiss** masque cette version jusqu’à ce qu’une version encore
plus récente apparaisse. Une version marquée `critical` affiche `OAR 0.9.19
available — critical update`, ne peut pas être ignorée, et ne s’installe
toujours jamais d’elle-même. Sur un checkout git, la ligne n’a pas de bouton
**Update** ; elle indique `This relay
runs from a git checkout — pull and restart to update.`

<a id="kill"></a>

### Désactiver la vérification pour de bon

Définissez `OAR_NO_UPDATE_CHECK=1` dans l’[environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#relay) du relais. Le relais ne fait
alors plus aucune requête, pas même quand vous appuyez sur **Check for updates** :
l’interrupteur et le bouton sont désactivés et une ligne indique `Update checks are disabled by
OAR_NO_UPDATE_CHECK in this relay's environment.` `oar update` sans
`--to` refuse aussi. `OAR_UPDATE_MANIFEST_URL` fait pointer le relais et `oar
update` vers un autre manifeste. Voir
[Variables d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29).

<a id="web"></a>

## Mettre à jour depuis l’interface web

Appuyez sur **Update** dans **Settings → General**. Cela fonctionne sur une
installation globale, celle que font l’installateur et `npm install -g`.

1. Le relais lance `npm install -g @oar-sh/oar@<version>`, <kbd>Ajouté en 0.9.24</kbd>
   sans `--allow-scripts` et <kbd>Ajouté en 0.9.33</kbd> avec `--ignore-scripts` ; voir
   [npm 12 et les scripts d’installation](#allow-scripts). Sous macOS et Linux, il
   utilise le npm situé à côté du Node.js qui fait tourner le relais, et installe
   dans le dossier où se trouve déjà le paquet. Cela couvre les trois
   dispositions de l’[installateur](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#unix-where) : votre
   propre dossier npm global, `~/.oar/npm` quand votre dossier npm exigeait root,
   et `~/.oar/npm` avec le Node.js propre à OAR. Sous Windows, il lance `npm.cmd`
   depuis le `PATH`. npm dispose de 10 minutes. <kbd>Ajouté en 0.9.20</kbd> Avant que npm ne
   tourne, l’**Update log** (Journal de mise à jour) indique si le premier démarrage de la nouvelle
   version sauvegardera la base de données, et où, ou pourquoi non : `[backup] The next start backs up the
   database (<size>) to <folder> before the new version's migrations.`
2. La ligne d’état affiche `Updating to <version>…`, et un **Update log** se
   déplie avec la sortie de npm. **Cancel update**
   (Annuler la mise à jour) arrête npm.
3. <kbd>Ajouté en 0.9.23</kbd> Sous Android avec Termux, sur ARM 32 bits et sous FreeBSD, le
   relais compile ensuite le binding SQLite dans le nouveau paquet, comme le
   fait [`oar build-native`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#build-native), et sa
   sortie va dans l’**Update log**. Ailleurs, il n’y a rien à compiler.
   <kbd>Ajouté en 0.9.33</kbd> Là, avant que npm ne tourne, le relais vérifie la présence de
   node-gyp, de Python 3, de make (`gmake` sous FreeBSD) et d’un compilateur C++,
   et garde une copie du binding sur lequel il tourne. S’il en manque un, rien
   n’est installé : `Update failed: @oar-sh/oar@<version> was not installed: its
   SQLite binding could not be built here (<what is missing>). Install <what>,
   then update again. @oar-sh/oar@<running> keeps running, unchanged.` Si la
   compilation échoue malgré tout :
   - si la nouvelle version vient avec le même better-sqlite3, le relais garde le
     binding sur lequel il tourne, et la mise à jour continue ;
   - sinon la version en cours est réinstallée, avec son binding :
     `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding
     did not build (<reason>), so @oar-sh/oar@<running> is installed again
     and keeps running.` ;
   - seulement si cette réinstallation échoue aussi, la mise à jour se termine
     sur `… is installed, but its SQLite binding did not build …` et nomme
     `oar build-native`.

   Avant 0.9.33, une compilation qui échouait terminait la mise à jour sur cette
   dernière erreur, avec la nouvelle version installée et sans binding.
4. Quand npm a terminé, la ligne affiche `npm finished — the relay restarts
   once the running turns finish.` Le relais se demande à lui-même de redémarrer.
   Il attend les turns en cours ; les messages que vous envoyez entre-temps
   attendent dans la queue et s’exécutent après le redémarrage. Une bannière sur
   chaque appareil connecté montre l’attente, avec **Restart now** (Redémarrer
   maintenant) et **Cancel restart** (Annuler le redémarrage). <kbd>Ajouté en 0.9.13</kbd> Une
   fois écoulé le délai **Ask after a queued relay restart has waited** (Demander
   quand un redémarrage du relais en file a attendu), 30 minutes par défaut, il
   demande s’il faut redémarrer maintenant, continuer d’attendre ou annuler. Voir
   [Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#queued).
5. Le relais redémarre et la page se reconnecte d’elle-même. <kbd>Ajouté en 0.9.20</kbd>
   Sous le service systemd de Linux, le relais confie le redémarrage à
   systemd, qui redémarre tout le service avec le nouveau code ; voir
   [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#updates).

Si npm échoue, la ligne affiche `Update failed: <reason>` et le journal montre
pourquoi. Le relais continue de faire tourner l’ancienne version.

> [!NOTE]
> **Si vous annulez le redémarrage**
>
> **Cancel restart** dans la bannière n’arrête que le redémarrage. La nouvelle version est installée,
> mais le relais continue de faire tourner l’ancienne, et la ligne d’état affiche toujours `npm
> finished — the relay restarts once the running turns finish.` Redémarrez le relais
> vous-même pour la charger.

<a id="allow-scripts"></a>

### npm 12 et les scripts d’installation <kbd>Ajouté en 0.9.23</kbd>

npm 12 ne lance aucun script d’installation qu’on ne lui a pas dit d’autoriser.
<kbd>Ajouté en 0.9.24</kbd> Aucun paquet de 0.9.24 n’en a : koffi est parti avec le SDK
Copilot, et sous Windows le relais le télécharge lui-même sans scripts (voir
[SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks-koffi)). Le bouton
**Update** et `oar update` de 0.9.24 ne passent aucun `--allow-scripts`, et une
installation avec `strict-allow-scripts` n’a plus rien à autoriser.

La mise à jour de 0.9.23 vers 0.9.24 lance la mise à jour propre à 0.9.23, qui
passe `--allow-scripts=koffi` ; le nom n’y change rien. En 0.9.23, koffi,
qu’apportait le SDK Copilot, était le seul paquet avec un script d’installation,
et la mise à jour depuis 0.9.22 passait la liste plus longue de 0.9.22,
`--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`. Une entrée `allow-scripts`
dans `.npmrc` ne change pas ce que passent ces mises à jour, car leur propre
`--allow-scripts` la remplace.

<kbd>Ajouté en 0.9.33</kbd> Le bouton **Update** et `oar update` installent avec
`--ignore-scripts` : aucun script d’installation ne s’exécute pendant une mise à
jour, quoi que dise `.npmrc`. Aucun paquet qu’OAR installe n’en a. Sous Termux,
sur ARM 32 bits et sous FreeBSD, le relais compile ensuite lui-même le binding
SQLite, avec le node-gyp fourni avec npm ; il n’en télécharge plus avec `npx`.
Là où npm n’en a pas, installez-le une fois avec
`npm install -g --ignore-scripts node-gyp`. La mise à jour vers 0.9.33 est
toujours exécutée par celle de 0.9.32, qui ne passe pas `--ignore-scripts` ; voir
[0.9.33](#upgrade-0-9-33).

<kbd>Ajouté en 0.9.34</kbd> Le paquet contient un `npm-shrinkwrap.json`. Avec npm 11, une
mise à jour installe exactement l’arbre de dépendances avec lequel la version a
été testée, dépendances des dépendances comprises. npm 12 ignore ce fichier :
les dépendances propres d’OAR sont installées dans leurs versions exactes, et
les leurs dans les versions les plus récentes que leurs plages autorisent.
Voir [npm](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#npm).

<a id="verify"></a>

### Comment le relais vérifie le résultat

Avant de redémarrer, le relais note la version qu’il a tenté d’installer. Au
démarrage suivant, il la compare à la version qu’il fait tourner. Si elles
correspondent, il affiche `Updated to <version>.` Si elles diffèrent, par exemple
parce que npm n’a pas remplacé le paquet, il affiche `Update to <version> did not apply.` avec la fin du
journal npm. Une note de plus de 7 jours est abandonnée sans message.
**Dismiss** à côté de la ligne l’efface.

<a id="cli"></a>

## Mettre à jour depuis un terminal

```bash
oar update
```

La commande cherche la version la plus récente de votre canal dans le manifeste,
l’installe avec `npm install -g` (<kbd>Ajouté en 0.9.33</kbd> `--ignore-scripts`) et demande à un relais en cours d’exécution de
redémarrer dès que sa queue est inactive. Elle affiche `Already up to date (<version>).`
quand il n’y a rien de plus récent. Les options et les codes de sortie sont dans
[`oar update`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#update).

Pour installer une version précise, même plus ancienne, nommez-la après une
espace derrière l’option :

```bash
oar update --to 0.9.9
```

`--to` lit le registre npm et ignore le manifeste, donc cela fonctionne aussi avec
`OAR_NO_UPDATE_CHECK=1`. Écrivez `--to 0.9.9`, pas `--to=0.9.9` : la seconde
forme est ignorée et installe la version la plus récente de votre canal.

L’installateur est une autre possibilité. Il réinstalle le paquet, donc le
relancer met à jour ; voir [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#unix-again).

<kbd>Ajouté en 0.9.23</kbd> Sous Termux, ARM 32 bits et FreeBSD, `oar update` compile le
binding SQLite après npm, avant de demander au relais de redémarrer. <kbd>Ajouté en 0.9.33</kbd>
Elle vérifie d’abord la présence des outils de compilation comme le fait le bouton
**Update** ; s’il en manque un, elle affiche `Not updated to <version>: its
SQLite binding could not be built here (…).` et ce qu’il faut installer, puis
sort avec le code 1 sans rien installer. Si la compilation échoue, elle garde le
binding en cours d’exécution quand better-sqlite3 est le même, ou réinstalle la
version en cours : `Not updated: <version> cannot run here without that build,
so <running> is installed again, whole. The relay keeps running it.`, code 1.
Seulement si cela échoue aussi, elle affiche `The relay keeps running the
version it has loaded. Run oar build-native, then restart it.`

<a id="downgrade-0-9-47"></a>

### Revenir à 0.9.47 <kbd>Ajouté en 0.9.48</kbd>

Revenir est possible : `oar update --to 0.9.47` ou `npm install -g
@oar-sh/oar@0.9.47`. Dans un checkout git : `git checkout v0.9.47`, `npm ci`,
puis un redémarrage du relais. 0.9.47 lit la version de schéma : sur une base
de données sur laquelle 0.9.48 a tourné (schéma 80), il ne démarre pas,
s’arrête avec le code de sortie 78 et `DB_SCHEMA_NEWER`, et ne change rien.
Donc [restaurez la sauvegarde](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#restore-backup) que le
relais a écrite avant le premier lancement de 0.9.48,
`oar-0.9.47-<date and time>-pre-update.db` (depuis un checkout git, le nom se
termine par `-pre-update-<7 hex>.db`), puis démarrez 0.9.47. Ce qui s’est
passé depuis cette sauvegarde n’y est pas : nouvelles sessions et nouveaux
messages, changements de projets, de tranches et de pipelines. Ce qui change
aussi :

- **Pas d’arrêt sur inactivité ni de Keep awake :** chaque worker tourne
  jusqu’à ce qu’il s’arrête de lui-même, comme dans 0.9.47.
- **Les tranches sont de nouveau contrôlées sur la branche cible du projet.**
- **Pas d’événements `session_idle_stopped` ni `bot_message_received` :** les
  pipelines avec un tel déclencheur ne démarrent pas, et les abonnements à
  ces événements ne reçoivent rien.
- **Une session occupée garde son ancien worker** après une mise à jour
  jusqu’à ce qu’elle se repose.
- **Pas d’Arrange+** sur le canevas du pipeline.
- **En revenant à 0.9.46 ou plus ancien,** les
  [notes de 0.9.47](#downgrade-0-9-46) s’appliquent aussi.

<a id="downgrade-0-9-46"></a>

### Revenir à 0.9.46 <kbd>Ajouté en 0.9.47</kbd>

Revenir est possible : `oar update --to 0.9.46` ou `npm install -g
@oar-sh/oar@0.9.46`. Dans un checkout git : `git checkout v0.9.46`, `npm ci`,
puis un redémarrage du relais. 0.9.46 lit la version de schéma : sur une base
de données sur laquelle 0.9.47 a tourné (schéma 78), il ne démarre pas,
s’arrête avec le code de sortie 78 et `DB_SCHEMA_NEWER`, et ne change rien.
Donc [restaurez la sauvegarde](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#restore-backup) que le
relais a écrite avant le premier lancement de 0.9.47,
`oar-0.9.46-<date and time>-pre-update.db` (depuis un checkout git, le nom se
termine par `-pre-update-<7 hex>.db`), puis démarrez 0.9.46. Ce qui s’est
passé depuis cette sauvegarde n’y est pas : nouvelles sessions et nouveaux
messages, secrets définis ou décrits, liaisons des bots et leurs modes,
changements de projets et de pipelines. Ce qui change aussi :

- **Les tokens d’agent envoient de nouveau directement des prompts aux
  sessions** avec `POST /api/message`, et changent le titre, le groupe, le
  dossier et le reste des autres sessions comme dans 0.9.46. L’interrupteur
  **Direct prompts from host scripts** (Prompts directs des scripts de
  l’hôte) n’est pas lu ; sa valeur reste.
- **`failure: { skip: true }` est inconnu de 0.9.46,** qui le compte comme
  une propriété inconnue, un problème : un tel pipeline n’est pas utilisable
  là-bas tant que vous n’avez pas retiré la clé.
- **Running now** (En cours) montre de nouveau comme inactive une session qui
  attend une tâche d’arrière-plan.
- **Les bots Telegram envoient de nouveau tout** depuis chaque session liée,
  sans mise en forme, et laissent le message d’une carte tel qu’il était
  quand elle se ferme dans OAR. Les agents n’ont pas `notify`.
- **Les secrets n’ont pas de description.**
- **En revenant à 0.9.45 ou plus ancien,** les
  [notes de 0.9.46](#downgrade-0-9-45) s’appliquent aussi.

<a id="downgrade-0-9-45"></a>

### Revenir à 0.9.45 <kbd>Ajouté en 0.9.46</kbd>

Revenir est possible : `oar update --to 0.9.45` ou `npm install -g
@oar-sh/oar@0.9.45`. Dans un checkout git : `git checkout v0.9.45`, `npm ci`,
puis un redémarrage du relais. 0.9.45 ne lit pas la version de schéma que
0.9.46 inscrit dans la base de données, et les migrations de 0.9.46 n’ont
fait qu’ajouter des tables, des colonnes et un index, que 0.9.45 ne lit pas :
0.9.45 démarre sur la base telle qu’elle est. Ce qui change :

- **Chaque session tourne de nouveau avec tous les outils.** Les sélections
  d’outils des sessions et les valeurs par défaut restent dans la base ; de
  retour sur 0.9.46, elles s’appliquent de nouveau.
- **Les pipelines demandent de nouveau une autorisation.** 0.9.45 ne lit pas
  les interrupteurs **Agents may run and control** (Les agents peuvent
  exécuter et piloter) ; leurs valeurs restent.
- **Les dossiers sûrs ne sont pas lus :** chaque suppression sur laquelle
  Claude Code pose la question retrouve sa carte Safety check. La liste reste
  pour 0.9.46.
- **Pas de pause de stockage.** Un disque plein fait échouer les écritures
  comme avant, et les fichiers temporaires de la base retournent dans le
  dossier TEMP du système.
- **Un turn dont le worker s’est arrêté après le démarrage d’un outil
  s’exécute de nouveau** lors de la reprise, au lieu d’échouer avec « may
  have run partly ».
- **Les pipelines avec un segment `audio` ne tournent pas sur 0.9.45,** qui
  ne connaît pas ce type de segment ; le plafond journalier de l’audio et sa
  dépense restent dans la base.
- **0.9.45 ne lit pas les scripts propres d’un pipeline :** une étape
  `script` qui en nomme un (`script: <name>`) échoue comme une étape sans
  `command`. Les scripts et leurs révisions restent dans la base pour 0.9.46.
- **Votre `oar` cesse de vérifier les versions :** l'`oar` de 0.9.45 n’a pas
  de vérification.
- **En revenant à 0.9.44 ou plus ancien,** les
  [notes de 0.9.45](#downgrade-0-9-44) s’appliquent aussi.

<a id="downgrade-0-9-44"></a>

### Revenir à 0.9.44 <kbd>Ajouté en 0.9.45</kbd>

Revenir est possible : `oar update --to 0.9.44` ou `npm install -g
@oar-sh/oar@0.9.44`. Dans un checkout git : `git checkout v0.9.44`, `npm ci`,
puis un redémarrage du relais. Les migrations de 0.9.45 n’ont fait qu’ajouter
des tables et des colonnes, que 0.9.44 ne lit pas : 0.9.44 démarre sur la
base de données telle qu’elle est, sans avertissement. Ce qui change :

- **Les pipelines disparaissent de l’app et de `relay_tool` ;** eux et leurs
  exécutions restent dans la base de données. Les exécutions en attente ou en
  cours s’arrêtent là où elles sont, et les appels de webhook ne reçoivent
  aucune réponse d’un pipeline. Annulez les exécutions qui doivent se
  terminer avant de revenir.
- **Les horaires des pipelines prennent fin.** 0.9.44 y met fin. 0.9.45 les
  recrée à son premier démarrage. Un horaire ponctuel dont l’heure est passée
  n’est pas recréé.
- **Archivez les sessions que des pipelines ont créées avec `tools:
  decision` ou `tools: false` avant de revenir :** 0.9.44 les exécute avec
  tous les outils du relais.
- **Les cartes de pipeline ouvertes restent dans l’Inbox.** Y répondre ou
  en écarter une ne fait avancer aucune exécution en 0.9.44, mais de retour
  en 0.9.45 cette réponse est appliquée au démarrage. Laissez les cartes
  ouvertes si vous voulez décider plus tard.
- **0.9.44 abandonne l’option run pipeline scripts** de chaque relais
  associé : il ne garde que les champs d’association qu’il connaît. De
  retour en 0.9.45, l’option est désactivée pour chaque relais associé, donc
  leurs étapes de script ici échouent jusqu’à ce que vous la réactiviez dans
  **⚙️ Settings → Relays**.
- **0.9.44 et plus ancien ne lisent pas les interrupteurs (migration
  0072) ;** leurs valeurs et leurs bascules restent dans la base de données.
  De retour en 0.9.45, chaque interrupteur a la valeur qu’il avait, et un
  interrupteur jamais réglé est éteint.
- **La page du projet d’un relais associé ne s’ouvre de nouveau que sur son
  attache,** et les groupes rattachés au projet d’un relais associé ne
  l’affichent plus.
- **0.9.44 ne soumet plus les appels de projet d’un relais associé à la
  permission de ce relais-ci pour cette association ;** le *full* écrit dans
  les associations enregistrées sans permission reste.
- **Un chat Claude, Claude API ou DeepSeek qui n’a qu’une préférence
  enregistrée** échoue de nouveau à l’envoi tant que vous ne choisissez pas
  de modèle.
- **Pour revenir à 0.9.43 ou plus ancien,** les
  [notes de 0.9.44](#downgrade-0-9-43) s’appliquent aussi.

<a id="downgrade-0-9-43"></a>

### Revenir à 0.9.43 <kbd>Ajouté en 0.9.44</kbd>

Revenir est possible : `oar update --to 0.9.43` ou `npm install -g
@oar-sh/oar@0.9.43`. Dans un checkout git : `git checkout v0.9.43`, `npm ci`,
puis un redémarrage du relais. Les migrations 0059 et 0060 n’ont fait
qu’ajouter des tables, que 0.9.43 ne lit pas : 0.9.43 démarre sur la base de
données telle qu’elle est, sans avertissement. Ce qui change :

- **Les cartes que 0.9.44 a conservées pour des sessions archivées
  réapparaissent dans l’Inbox** et comptent dans son badge, puisque 0.9.43
  liste toutes les cartes sans réponse ; répondez-y ou ignorez-les là.
- **Les libérations de réservations pas encore livrées restent non
  envoyées.** Le relais associé qui garde le projet tient ces réservations ;
  son propriétaire les libère là-bas avec **Release claim…** (Libérer la
  réservation…) une fois qu’il tourne en 0.9.44.
- **Cancel move (Annuler le déménagement) peut de nouveau annuler ici de
  force** quand l’autre relais ne peut pas être interrogé. Ne l’utilisez pas
  pour un déménagement que ce relais a peut-être accepté : le projet serait
  alors sur les deux relais.
- **Certaines écritures vers le projet d’un relais associé attendent de
  nouveau dans une file** (jusqu’à 14 jours) tant que ce relais est absent, et les relais associés en
  0.9.44 refusent une écriture avec une `version` vers ce relais
  (`PROJECT_HOME_OUTDATED`).
- **`relay_tool` est de nouveau décidé au démarrage du CLI d’une session**,
  si bien qu’un CLI qui démarre pendant que le relais redémarre peut rester
  sans lui jusqu’à son propre redémarrage.
- **Les réponses retenues pour un relais associé ne sont pas envoyées,** et
  on répond de nouveau aux cartes de ce relais là-bas. Retirez les réponses
  retenues avant de revenir, ou répondez à ces cartes sur leur propre relais.
- **L’écran de démarrage attend de nouveau le service worker,** sans limite
  de temps, comme en 0.9.43.
- **La recherche 🔍 perd ses onglets** et cherche dans toutes les
  conversations.
- **Pour revenir à 0.9.42 ou plus ancien,** les
  [notes de 0.9.43](#downgrade-0-9-42) s’appliquent aussi : les champs Default
  model des onglets des fournisseurs reviennent, sous Windows avec le
  démarrage automatique activé, désactivez-le (`oar autostart off`) avant de
  revenir, et pour 0.9.41 ou plus ancien
  gardez les jetons de vos bots sous la main.

<a id="downgrade-0-9-42"></a>

### Revenir à 0.9.42 <kbd>Ajouté en 0.9.43</kbd>

Revenir est possible : `oar update --to 0.9.42` ou `npm install -g
@oar-sh/oar@0.9.42`. Dans un checkout git : `git checkout v0.9.42`, `npm ci`,
puis un redémarrage du relais. La migration 0056 n’a changé que des données :
0.9.42 démarre sur la base de données telle qu’elle est, sans avertissement.
Ce qui change :

- **Les chats gardent les modèles que 0056 leur a donnés.** 0.9.42 lit ce
  modèle comme celui du chat, comme 0.9.43.
- **Les champs Default model des onglets des fournisseurs reviennent**, avec
  les valeurs enregistrées avant 0.9.43 (0.9.43 les a laissées dans la base de
  données et a ignoré tout changement), et 0.9.42 les utilise de nouveau pour un
  chat ou un envoi qui ne nomme aucun modèle.
- **Sous Windows avec le démarrage automatique activé, désactivez-le avant de
  revenir.** 0.9.42 ne reconnaît pas le lanceur écrit par 0.9.43 et le laisse
  en place : il continue de redémarrer 0.9.42 après chaque sortie autre qu’un
  arrêt propre, sans les attentes entre les démarrages, si bien qu’un
  `oar stop --now` forcé peut voir le relais revenir. Lancez
  `oar autostart off` sur 0.9.43, revenez, puis réactivez le démarrage
  automatique sur 0.9.42 (`oar autostart signin` ou `boot`).
  `relay-supervisor.log` et le fichier d’état du superviseur restent et ne
  gênent pas.
- **Pour revenir à 0.9.41 ou plus ancien,** les
  [notes de 0.9.42](#downgrade-0-9-41) s’appliquent aussi : les bots se
  taisent, et cette version retire les jetons des bots de `relay-secrets.json`
  la prochaine fois qu’elle écrit ce fichier. Gardez les jetons de vos bots
  sous la main avant de revenir.

<a id="downgrade-0-9-41"></a>

### Revenir à 0.9.41 <kbd>Ajouté en 0.9.42</kbd>

Revenir est possible : `oar update --to 0.9.41` ou `npm install -g
@oar-sh/oar@0.9.41`. Dans un checkout git : `git checkout v0.9.41`, `npm ci`,
puis un redémarrage du relais. La base de données reste à la migration 0055 :
rien n’est défait, et 0.9.41 démarre dessus en ignorant les tables des bots.
Ce qui change :

- **Les bots se taisent.** 0.9.41 n’a pas de bots : pas d’interrogation, pas
  de messages vers Telegram, rien du chat lié n’atteint une session, et les
  réglages n’ont pas d’onglet **Bots**. Leurs lignes restent dans la base et
  refonctionnent après la mise à jour.
- **0.9.41 peut perdre les jetons des bots de `relay-secrets.json`.** Il lit
  ce fichier sans les bots, et la prochaine fois qu’il l’écrit, les jetons et
  les secrets de webhook des bots ont disparu : lors d’une rotation du jeton du
  propriétaire dans les réglages ou avec `oar setup --new-token`, ou quand un
  jeton est remis dans `config.json`. Un démarrage qui ne fait que lire le
  fichier les garde. De retour sur 0.9.42, un tel bot affiche "Not polling:
  the bot has no token." et a de nouveau besoin de son jeton avec
  **Replace token** (Remplacer le jeton) ; son nom, ses interrupteurs de
  messages, son chat lié et ses liens de session sont toujours là. Gardez les
  jetons de vos bots sous la main avant de revenir.
- **Un bot en mode webhook reste enregistré chez Telegram** tant que 0.9.41
  tourne, qui répond aux livraisons de Telegram par une erreur, faute de
  cette route. 0.9.42 ne demande jamais à Telegram d’abandonner les mises à
  jour en attente : de retour sur 0.9.42, le bot reçoit celles que Telegram
  garde encore quand Telegram les renvoie. Combien de temps Telegram les garde
  relève de ses propres règles.

<a id="downgrade-0-9-40"></a>

### Revenir à 0.9.40 <kbd>Ajouté en 0.9.41</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.40` ou
`npm install -g @oar-sh/oar@0.9.40`. Dans un checkout git :
`git checkout v0.9.40`, `npm ci`, puis un redémarrage du relais. Il n’y a
aucune migration à défaire ; 0.9.40 démarre sur la base de données telle que
0.9.41 l’a laissée. Ce qui change en retour :

- **Une clé d’API xAI enregistrée n’est pas utilisée.** Elle reste dans la
  base de données, mais 0.9.40 ne la lit ni ne l’affiche, et n’a pas de champ
  pour la supprimer : Grok se connecte avec `XAI_API_KEY` de l’environnement
  du relais ou le `grok login` de l’hôte. Après la prochaine mise à jour vers
  0.9.41, la clé enregistrée sert de nouveau.
- **`XAI_API_KEY` de l’environnement du relais atteint de nouveau tous les
  workers**, comme avant 0.9.41.
- **Les événements d’onglet atteignent les abonnements quoi que dise Agents
  may use linked browsers**, et un abonnement à eux n’est plus refusé tant
  qu’il est désactivé.
- **Une réponse à la carte d’une ébauche de plan d’un projet archivé ou en
  cours de déplacement ferme la carte et n’est pas écrite dans la tranche**,
  comme avant 0.9.41. Le plancher des stubs d’un projet accepte de nouveau
  `true`, `"12"` ou `""`.

<a id="downgrade-0-9-39"></a>

### Revenir à 0.9.39 <kbd>Ajouté en 0.9.40</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.39` ou
`npm install -g @oar-sh/oar@0.9.39`. Dans un checkout git :
`git checkout v0.9.39`, `npm ci`, puis un redémarrage du relais. 0.9.39
démarre sur la base de données mise à jour telle qu’elle est : il ignore les
nouvelles colonnes et la nouvelle table et les laisse en l’état. Ce qui
revient en arrière :

- **Les marques merged ne sont ni montrées ni posées.** 0.9.39 ne montre
  aucune marque **merged** et n’en pose aucune quand un contrôle de commit
  répond ok. Les marques restent dans la base de données et se montrent de
  nouveau sous 0.9.40.
- **Une ébauche de plan est une tranche planifiée ordinaire.** Elle garde sa
  clé `ps-NNNN`, son titre, ses notes et son jalon, sans la question ni la
  réponse de sa carte. Une réponse que vous donnez à sa carte sous 0.9.39
  n’est pas écrite dans la tranche, pas non plus après être repassé à la
  version suivante ; la carte la garde. De retour sous 0.9.40, les ébauches se
  montrent de nouveau avec ce qui y a été écrit, et la prochaine ébauche est
  numérotée au-delà de chaque clé `ps-`, si bien qu’aucun numéro n’est donné
  deux fois.
- **La page du projet n’a pas de menus « … »**, pas de **Add milestone**
  (Ajouter un jalon) ni de **Remove** sur les liens ; **Reopen** et **Move**
  d’une tranche sont de nouveau dans sa partie dépliée.
- **Un projet qui déménage vers ou depuis un relais sous 0.9.39** arrive sans
  ses marques merged, les cartes de ses ébauches ni son plancher des stubs ;
  ses tranches restent avec leurs clés, titres et notes.

<a id="downgrade-0-9-37"></a>

### Revenir à 0.9.37 <kbd>Ajouté en 0.9.38</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.37` ou
`npm install -g @oar-sh/oar@0.9.37`. Dans un checkout git :
`git checkout v0.9.37`, `npm ci`, puis un redémarrage du relais. Il n’y a
aucun changement de base de données à défaire. Ce qui revient en arrière :

- **Une proposition de dépôt attend sans être vue.** 0.9.37 ne montre pas de
  **Proposed by …** (Proposé par …) sur la page du projet ni de carte
  **Repository · waits on you** (Dépôt · vous attend), et elle ne peut pas y
  être confirmée ni ignorée. Les contrôles de commit continuent d’utiliser le
  dépôt que vous avez confirmé. De retour sur 0.9.38, la proposition en
  attente réapparaît telle qu’elle était. Sous 0.9.37, les `repo` et `branch`
  d’un agent reviennent de nouveau sous `ignored`, et un appel sans rien
  d’autre est refusé comme n’ayant rien à faire.
- **Les nouveaux avertissements disparaissent.** Une tranche vérifiée dont le
  contrôle du commit est encore en attente montre de nouveau `commit_check`
  (« The commit check is still pending. »), signalé une fois après son
  premier nouveau contrôle horaire, et il n’y a pas de carte **Commit check ·
  waits on you** (Contrôle du commit · vous attend) ; `reopened` et
  `verified_before_dependency` ne sont pas montrés. Le `verified` d’un agent
  sur une tranche vérifiée reçoit la réponse inchangé et ne lance aucun
  contrôle.
- **Une ligne de dépôt avec un caractère de contrôle invisible ou
  bidirectionnel**, ou une branche avec une espace non ASCII, peut de nouveau
  être enregistrée sous 0.9.37.
- **La page d’un projet ouverte par un lien avec la clé du projet** garde de
  nouveau ses jalons dépliés, ses tranches dépliées et sa dernière visite à
  part de la page ouverte depuis la liste ; ce que 0.9.38 a déjà réuni reste
  avec la page de la liste.
- **Les lignées de créateurs que 0.9.38 a complétées restent**, et 0.9.37 les
  utilise.

<a id="downgrade-0-9-36"></a>

### Revenir à 0.9.36 <kbd>Ajouté en 0.9.37</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.36` ou `npm install -g
@oar-sh/oar@0.9.36`. Dans un checkout git : `git checkout v0.9.36`, `npm ci`,
puis un redémarrage du relais. Il n’y a aucun changement de base de données à
défaire. Ce qui change en retour :

- **Une tranche déplacée reste là où elle a été déplacée.** 0.9.36 la montre
  dans le jalon où elle est allée, à sa place dans ce jalon, avec son id, son
  état, son historique, ses liens, ses contrôles et ses dépendances ; les deux
  jalons gardent leur ordre.
- **Les modifications du projet ne nomment que l’endroit où une tranche est
  allée :** un déplacement s’affiche comme « Slice <key> moved to
  <milestone> », sans le jalon d’où elle venait.
- **Les tranches ne peuvent pas être déplacées sous 0.9.36.** Sa page n’a pas
  de **Move to milestone…** (Déplacer vers un jalon…), et le `update_project`
  d’un agent laisse `slices.move` de côté : un appel qui ne fait que déplacer
  est refusé avec « update_project needs something to do: create, name, goal,
  milestones, slices, close_milestone or propose », et un appel qui fait plus
  fait ses autres changements et liste `slices.move` comme ignoré.
- **Un déplacement dans le projet d’un relais associé** qui fait tourner
  0.9.37 arrive ici à un abonnement `project_changed` comme
  `warning on slice "<key>" (<id>)`.

<a id="downgrade-0-9-35"></a>

### Revenir à 0.9.35 <kbd>Ajouté en 0.9.36</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.35` ou `npm install -g
@oar-sh/oar@0.9.35`. Dans un checkout git : `git checkout v0.9.35`, `npm ci`,
puis un redémarrage du relais. 0.9.35 démarre sur la base de données mise à
jour telle quelle : il ignore les nouvelles tables et colonnes et n’y touche
pas. Ce qui change en retour :

- **Terminez ou abandonnez d’abord les imports de projets.** 0.9.35 n’a pas
  d’imports. Un brouillon fait par un import apparaît dans **Projects**
  (Projets) comme un simple brouillon, sans **Confirm** (Confirmer) ni
  **Discard** (Abandonner), et sa clé reste prise. La session de l’import
  continue comme une session d’agent ordinaire, sans les limites d’un import.
  De retour sur 0.9.36, le brouillon retrouve son **Confirm** et son
  **Discard**.
- **Reprenez d’abord un jalon mis de côté, ou terminez-le.** 0.9.35 montre un
  jalon mis de côté comme un jalon ouvert, sans la marque **parked** (mis de
  côté). Ses tranches comptent de nouveau dans l’avancement du projet, et un
  agent qui demande la tranche suivante peut recevoir l’une d’elles. Un agent
  ne peut ni mettre de côté ni reprendre : un appel qui ne fait que cela est
  refusé avec « update_project needs something to do: create, name, goal,
  milestones, slices or close_milestone », et une mise de côté dans un appel
  qui fait davantage est ignorée. De retour sur 0.9.36, le jalon est
  de nouveau mis de côté.
- **La consommation n’est pas comptée sous 0.9.35.** La page d’un projet n’a
  pas de partie **Usage** (Consommation), et les turns exécutés sous 0.9.35
  ne sont jamais comptés, pas même après une nouvelle mise à jour. Ce qui a
  été compté avant reste dans la base de données et réapparaît sur 0.9.36.
- **Les règles permanentes sont gardées, pas transmises.** 0.9.35 ne met pas
  les règles d’un projet dans le premier prompt d’une session ; les agents les
  lisent toujours avec `read_project`. Une règle proposée par un agent n’a pas
  de carte sous 0.9.35 et attend ; de retour sur 0.9.36, sa carte réapparaît.
- **Répondez d’abord à un déménagement qui attend votre accord.** 0.9.35 ne
  peut ni le montrer ni l’accepter. Le relais d’où vient le projet s’enquiert
  du déménagement, apprend que ce relais ne le connaît pas, et y met fin : le
  projet reste là-bas et accepte de nouveau les écritures, et rien n’arrive
  ici. De retour sur 0.9.36, sa carte réapparaît, et **Accept** (Accepter) ne
  fait alors que le retirer.

<a id="downgrade-0-9-34"></a>

### Revenir à 0.9.34 <kbd>Ajouté en 0.9.35</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.34` ou `npm install -g
@oar-sh/oar@0.9.34`. Dans un checkout git : `git checkout v0.9.34`, `npm ci`,
puis un redémarrage du relais. 0.9.34 démarre sur la base de données mise à
jour telle quelle : il ignore les nouvelles tables et colonnes et n’y touche
pas. Ce qui change en retour :

- **Les projets sont hors de vue, pas perdus.** 0.9.34 n’a ni vue des
  projets, ni page de projet, ni actions de projet dans `relay_tool`. Les
  projets, leur historique, le projet des sessions et les cartes classées
  restent dans la base de données. Une carte créée sous 0.9.34 dans une
  session qui travaille sur un projet est toujours classée sous sa tranche. De
  retour sur 0.9.35, ils sont de nouveau là.
- **Les mises à jour en attente d’un relais associé restent en attente.**
  0.9.34 ne les livre pas. De retour sur 0.9.35, elles partent à son
  démarrage, dans l’ordre ; une mise à jour qui attend depuis plus de 14 jours
  est abandonnée à la place, et la session qui l’a faite en est informée.
- **Réglez un déménagement avant de revenir en arrière.** Un déménagement non
  réglé reste ouvert sous 0.9.34, et rien n’interroge l’autre relais à son
  sujet. De retour sur 0.9.35, le déménagement est repris à son démarrage et
  réglé comme d’habitude. Réglez ou terminez d’abord un déménagement si vous
  le pouvez.
- **Un projet en pause ne retient plus les sessions d’agents** sous 0.9.34 ;
  il n’y a pas de carte, et la session démarre.

<a id="downgrade-0-9-33"></a>

### Revenir à 0.9.33 <kbd>Ajouté en 0.9.34</kbd>

Revenir en arrière est sans risque : `oar update --to 0.9.33` ou
`npm install -g @oar-sh/oar@0.9.33`. Dans un checkout git :
`git checkout v0.9.33`, `npm ci`, puis un redémarrage du relais. 0.9.34
n’ajoute ni migration ni table. Ce qui revient en arrière :

- **0.9.33 garde les droits enregistrés et les ignore.** Le niveau de
  **Create session groups** (Créer des groupes de sessions) reste dans la base
  de données, et chaque **Allow for this session** (Autoriser pour cette
  session) reste à côté des déverrouillages de relais de la conversation.
  0.9.33 ne les montre nulle part, ni dans Settings ni dans `list_relays`, ne
  les compte pas comme un relais déverrouillé (un relais verrouillé le reste)
  et ne les retire qu’avec les déverrouillages de cette conversation. De retour
  sur 0.9.34, le niveau et les sessions autorisées sont de nouveau là.
- **Les agents ne créent pas de groupes sur 0.9.33.** Un agent qui démarre une
  session en nommant un groupe qui n’existe pas obtient la session hors de tout
  groupe, avec une note disant que vous seul créez les groupes ; aucune carte
  n’apparaît, quel que soit le niveau enregistré. Les groupes créés par des
  agents sur 0.9.34 restent ; 0.9.33 aussi en retire un dès que sa dernière
  session le quitte.

<a id="downgrade-0-9-32"></a>

### Revenir à 0.9.32 <kbd>Ajouté en 0.9.33</kbd>

`oar update --to 0.9.32` suffit, et `npm install -g @oar-sh/oar@0.9.32`
fonctionne aussi. Dans un checkout git : `git checkout v0.9.32`, `npm ci`, puis
un redémarrage du relais.

- **Aucune étape sur la base de données.** 0.9.33 n’ajoute ni migration ni
  réglage, et ne stocke aucune option Copilot : elle prépare chaque session
  Copilot au moment où elle démarre.
- **Copilot casse de nouveau avec Copilot CLI 1.0.113 et plus récente.** 0.9.32
  démarre le runtime Copilot comme les CLI plus anciennes l’exigent, ce que
  celles-ci refusent : chaque turn Copilot et OpenAI échoue, et la liste des
  modèles et l’import de sessions échouent aussi. Seule une Copilot CLI en
  1.0.112 ou plus ancienne fonctionne avec 0.9.32, et 0.9.33 refuse de nouveau
  celle-là.
- **`oar update --to 0.9.32` est exécuté par 0.9.33.** Elle installe avec `--ignore-scripts`,
  et sous Termux, sur ARM 32 bits et sous FreeBSD, elle vérifie d’abord les
  outils de compilation. Quand le binding de 0.9.32 ne compile pas, elle garde
  le binding sur lequel le relais tourne (les deux viennent avec better-sqlite3
  13.0.3), et 0.9.32 démarre avec lui. Les mises à jour suivantes sont de
  nouveau exécutées par 0.9.32, sans cette vérification. Après `npm install -g @oar-sh/oar@0.9.32` à la place, lancez
  `oar build-native` sous Termux, sur ARM 32 bits et sous FreeBSD.
- **La page charge de nouveau ses bibliothèques depuis jsDelivr et cdnjs**, sans la
  politique de page, et les images et vidéos qu’un agent lie depuis un autre
  site se chargent de nouveau, dans le chat et dans **🖼️ Media**.
- **Une ligne d’état du SDK vide** peut être de nouveau écrite par un démarrage
  de 0.9.32 ; 0.9.32 la lit comme avant.

<a id="downgrade-0-9-31"></a>

### Revenir à 0.9.31 <kbd>Ajouté en 0.9.32</kbd>

`oar update --to 0.9.31` suffit, et `npm install -g @oar-sh/oar@0.9.31`
fonctionne aussi. Dans une copie git : `git checkout v0.9.31`, `npm ci`, puis
un redémarrage du relais.

- **Aucune étape de base de données.** 0.9.32 n’ajoute aucune migration et ne
  stocke rien que 0.9.31 ne puisse lire. Un turn qui a échoué pour blocage garde
  sa note.
- **La limite des aperçus redevient `previews.maxLive`.** 0.9.31 ne lit pas
  **Maximum live previews** (Nombre maximal d’aperçus en direct) ; la valeur
  enregistrée reste dans la base de données et ne fait rien. La limite est
  `previews.maxLive` de `config.json`, ou 8 sans lui, et `previews.maxLive: 0`
  signifie de nouveau 8. Les aperçus actifs le restent jusqu’à leur fermeture.
  De retour sur 0.9.32, la valeur enregistrée du curseur s’applique de nouveau.
- **Les barres de Claude peuvent de nouveau disparaître.** 0.9.31 affiche la
  lecture Claude stockée telle quelle, y compris une barre conservée d’un turn
  précédent, sans la note sur son âge, et une barre dont la fenêtre a déjà été
  réinitialisée, jusqu’à ce que le turn Claude suivant la remplace. Dès lors,
  un turn qui ne lit qu’une partie des limites remplace de nouveau les barres,
  et chaque turn Claude parcourt de nouveau les fils de conversation à sa fin.
  Une carte sans barres dit de nouveau que la session se connecte avec une clé
  d’API ou un fournisseur tiers, même quand la lecture stockée est une lecture
  des limites qui a échoué ou expiré.
- **`relay_info` liste de nouveau tout.** Il nomme `provider` et `verbose`,
  quand un agent les passe, dans `ignored`, et les résultats de `relay_tool`
  sont de nouveau indentés.
- **Grok** coupe de nouveau les résultats d’outil à 20 000 octets, sauf si
  l’environnement du worker définit `GROK_MAX_MCP_OUTPUT_BYTES` ou
  `MAX_MCP_OUTPUT_BYTES`. Le premier
  appel d’un outil du relais dans un nouveau chat peut de nouveau échouer, le
  texte autour d’un appel d’outil est de nouveau collé, et la carte de
  consommation ne dit plus pourquoi elle n’a pas de chiffre.
- **L’Inbox s’ouvre sur All.** 0.9.31 ne lit pas la vue de l’Inbox que 0.9.32
  conserve dans le navigateur, et l’ancienne clé qui portait votre choix
  **Mine** (Les miennes) ou **Agents** a été supprimée par 0.9.32.
  **Unanswered** (Sans réponse), **This relay** (Ce relais), les groupes et le
  repli n’y sont pas. De retour sur 0.9.32, l’Inbox revient telle que vous
  l’aviez laissée ; un **Mine** ou **Agents** choisi entre-temps sous 0.9.31
  est abandonné.
- **🔥 revient à 5 minutes.** 0.9.31 ignore la fenêtre que vous avez réglée
  et utilise ses 5 minutes fixes ; le fait que 🔥 soit activé ou non est
  conservé. De retour sur 0.9.32, la fenêtre que vous aviez réglée revient.
- **Un turn Claude silencieux bloque de nouveau le chat** jusqu’à ce que vous
  appuyiez sur **Stop** (Arrêter) et, quand Claude Code ignore l’arrêt,
  jusqu’à **☠️ Kill session** (Tuer la session). 0.9.31 se contente d’écrire
  un tel silence dans le journal du worker.
- **Relais associés :** une Inbox en 0.9.32 liste sans groupes les éléments
  d’un relais en 0.9.31, et une Inbox en 0.9.31 ignore les groupes qu’envoie
  un relais en 0.9.32.

<a id="downgrade-0-9-30"></a>

### Revenir à 0.9.30 <kbd>Ajouté en 0.9.31</kbd>

`oar update --to 0.9.30` suffit, et `npm install -g @oar-sh/oar@0.9.30`
fonctionne aussi. Dans une copie git : `git checkout v0.9.30`, `npm ci`, puis
un redémarrage du relais.

- **Aucune étape de base de données.** 0.9.31 n’ajoute aucune migration et ne
  stocke rien que 0.9.30 ne lise pas. Les chats compactés restent sur le
  fournisseur sur lequel ils ont été créés.
- **L’interrupteur de Copilot garde sa valeur.** Un cas diffère : quand la
  mise à jour de la base de données qui garde Copilot activé pour un relais
  déjà utilisé a échoué sous 0.9.31, l’interrupteur n’est toujours pas défini.
  0.9.30 relance cette mise à jour à son démarrage et, si elle réussit, garde
  Copilot activé, comme le ferait le prochain démarrage de 0.9.31. Si elle
  échoue de nouveau, 0.9.30 ne maintient pas Copilot désactivé : il décide de
  l’interrupteur d’après la Copilot CLI (activé si elle est installée et a été
  lancée une fois, désactivé sinon) et enregistre cette réponse. Si cette
  réponse ne peut pas non plus être enregistrée, 0.9.30 s’arrête juste après
  son démarrage, car sa première lecture de l’interrupteur lève une erreur.
- **De retour sur 0.9.31,** l’interrupteur a la valeur qu’il avait.

<a id="downgrade-0-9-29"></a>

### Revenir à 0.9.29 <kbd>Ajouté en 0.9.30</kbd>

`oar update --to 0.9.29` suffit, et `npm install -g @oar-sh/oar@0.9.29`
fonctionne aussi. Dans une copie git : `git checkout v0.9.29`, `npm ci`, puis
un redémarrage du relais.

- **Aucune étape de base de données.** 0.9.29 démarre et tourne sur la base de
  données telle qu’elle est. Le réglage que stocke l’interrupteur de Copilot
  est un réglage que 0.9.29 ne lit jamais.
- **Copilot est de nouveau activé,** quel que soit l’état de son interrupteur,
  comme il l’a toujours été en 0.9.29, et les chats Copilot acceptent de
  nouveau des messages.
- **Les chats vides sont de nouveau déplacés**, lors d’un enregistrement de
  réglages, jamais au démarrage. Chaque enregistrement dans l’onglet Grok fait
  passer les chats qui n’ont pas encore envoyé de message de Copilot à Grok
  tant que Grok est activé, et de Grok à Copilot tant qu’il est désactivé. La
  désactivation de Claude ou de Claude API et la suppression de la clé OpenAI,
  Cursor, DeepSeek ou Claude API font passer sur Copilot les chats vides de ce
  fournisseur. Un chat vide resté sur Grok pendant qu’il était désactivé sous
  0.9.30 est donc déplacé au prochain enregistrement dans l’onglet Grok, pas
  seulement lors d’une nouvelle désactivation ; sur les autres fournisseurs, il
  ne l’est que lors d’une nouvelle désactivation ou de la suppression de la
  clé.
- **De retour sur 0.9.30,** l’interrupteur a la valeur qu’il avait.

<a id="downgrade-0-9-28"></a>

### Revenir à 0.9.28 <kbd>Ajouté en 0.9.29</kbd>

`oar update --to 0.9.28` suffit, et `npm install -g @oar-sh/oar@0.9.28`
fonctionne aussi. Dans une copie git : `git checkout v0.9.28`, `npm ci`, puis
un redémarrage du relais.

- **Aucune étape de base de données.** Les deux versions utilisent le même
  schéma.
- **Les notifications push continuent de fonctionner.** 0.9.28 ramène le
  paquet `web-push` et signe avec les mêmes clés de la base de données : les
  mêmes appareils continuent donc de recevoir des notifications.
- **L’archivage n’annule plus les messages en file** : un prompt planifié, un
  événement ou une relance en file pour une conversation que vous archivez sous
  0.9.28 peut la redémarrer.

<a id="downgrade-0-9-27"></a>

### Revenir à 0.9.27 <kbd>Ajouté en 0.9.28</kbd>

`oar update --to 0.9.27` suffit, et `npm install -g @oar-sh/oar@0.9.27`
fonctionne aussi. Dans une copie git : `git checkout v0.9.27`, puis un
redémarrage du relais.

- **Aucune étape de base de données.** 0.9.27 ignore les trois colonnes
  ajoutées par la migration 0042.
- **Les réponses tardives s’arrêtent.** Une réponse tardive enregistrée mais
  pas encore remise reste non remise. Un prompt envoyé sans attendre réveille de
  nouveau un agent qui surveille avec `turn_end`, comme avant 0.9.28.
- **Le garde-fou anti-boucle est de nouveau fixé à 30.** 0.9.27 ignore le
  réglage **Loop guard** (Garde-fou anti-boucle) et les conversations pour
  lesquelles vous avez répondu **Allow for this session** (Autoriser pour cette
  session) : il demande après 30 prompts dans toutes les conversations. Les deux
  restent enregistrés pour une mise à jour ultérieure.
- **Les interrupteurs reviennent tels qu’ils étaient.** 0.9.27 relit ses
  valeurs de fonctionnalités enregistrées, puisque rien n’a été supprimé : un
  interrupteur que vous aviez désactivé y est de nouveau désactivé.
- **Le moteur d’extension revient.** 0.9.27 relit le réglage **Copilot engine**
  (Moteur Copilot) enregistré, et son `oar copilot` écrit de nouveau le wrapper global
  dans `~/.copilot/extensions/web-relay/` à sa prochaine exécution.
- **La Copilot CLI reste.** Une CLI installée depuis **Settings → Providers →
  Copilot** (Réglages → Fournisseurs → Copilot) reste installée, et 0.9.27
  l’utilise. La ligne y est de nouveau en lecture seule, et une CLI installée ou
  mise à jour pendant que le relais tourne demande un redémarrage du relais. Sur
  macOS, 0.9.27 ne cherche que dans `~/Library/Application Support/copilot/pkg`,
  pas dans `~/Library/Caches/copilot/pkg` où la CLI range ses versions, et se
  rabat donc sur le moteur d’extension.
- **Revenir ensuite à 0.9.28** : un prompt que 0.9.27 a envoyé, et dont aucune
  attente n’a reçu la réponse, obtient alors sa réponse tardive, tant que 0.9.27
  l’a encore gardé (un jour). Celui dont une attente a reçu la réponse, non.

<a id="downgrade-0-9-26"></a>

### Revenir à 0.9.26 <kbd>Ajouté en 0.9.27</kbd>

`oar update --to 0.9.26` suffit, même sous npm 12 : 0.9.26 n’exécute aucun
script d’installation. `npm install -g @oar-sh/oar@0.9.26` fonctionne aussi,
et là où l’installeur a mis OAR dans `~/.oar/npm`, `curl -fsSL oar.sh/install |
OAR_VERSION=0.9.26 sh` de même. Dans une copie git : `git checkout v0.9.26`,
puis un redémarrage du relais.

- **Retirez d’abord les relais associés.** Dans **Settings → Relays** (Réglages → Relais), retirez chaque
  relais associé avant de revenir en arrière, et associez-les de nouveau ensuite. 0.9.26 ne connaît pas
  les clés, et une fois par minute il envoie son propre token du relais à chaque relais associé
  qu’il considère comme utilisant ce token. 0.9.27 enregistre plutôt ses associations à clés et
  sans token avec une valeur de substitution fixe : 0.9.26 envoie donc celle-ci, l’autre relais la
  refuse et la ligne affiche *unauthorized* (non autorisé) ; mais une entrée modifiée à la main
  recevrait encore le token.
- **Le token du relais.** 0.9.26 lit son token dans `config.json`, qui n’en
  contient plus : il en invente donc un à chaque démarrage et répond `401` à
  tout le monde. Exécutez-y `oar setup --new-token` : il écrit un nouveau token dans
  `config.json` et l’affiche.
- **Les navigateurs se reconnectent.** 0.9.26 ne connaît pas les sessions de navigateur : il ignore
  la table ajoutée par la migration 0041, et chaque navigateur reçoit la boîte de connexion. Connectez-vous
  avec le token d’`oar setup --new-token`.
- **Aucune étape de base de données.** 0.9.26 ignore ce que 0.9.27 a ajouté à la base de données.
- **Revenir ensuite à 0.9.27** : le token qu’`oar setup --new-token` a
  écrit dans `config.json` redevient le token du relais, sous forme de hash, et
  l’interface web affiche *The relay token was changed outside OAR* : ignorez l’avertissement si c’était
  vous. Le token que vous aviez créé en 0.9.27 avant le retour en arrière ne fonctionne
  plus.

<a id="downgrade-0-9-25"></a>

### Revenir à 0.9.25 <kbd>Ajouté en 0.9.26</kbd>

`oar update --to 0.9.25` suffit, même sous npm 12 : 0.9.25 n’exécute aucun
script d’installation. `npm install -g @oar-sh/oar@0.9.25` fonctionne aussi,
et là où l’installeur a mis OAR dans `~/.oar/npm`, `curl -fsSL oar.sh/install |
OAR_VERSION=0.9.25 sh` de même. Dans une copie git : `git checkout v0.9.25`,
puis un redémarrage du relais.

- **Aucune étape sur la base de données.** 0.9.26 n’a pas de migration.
- **Ce que 0.9.25 fait autrement.** Les réglages retrouvent leur ancienne
  place sur **General**, avec leurs valeurs, et un navigateur qui avait
  **Appearance** (Apparence) ouvert en dernier ouvre **General**. Les formules
  suivent de nouveau les règles de 0.9.25, et les réponses de Claude, Claude
  API et DeepSeek en *plan* avec des lignes de liste obtiennent de nouveau des
  tableaux de plan. Les tableaux créés en 0.9.26 gardent leur plan entier.

<a id="downgrade-0-9-24"></a>

### Revenir à 0.9.24 <kbd>Ajouté en 0.9.25</kbd>

`oar update --to 0.9.24` suffit, même sous npm 12 : 0.9.24 n’exécute aucun
script d’installation. Là où l’installeur a mis OAR dans `~/.oar/npm`,
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.24 sh` fait de même. Dans une copie
git : `git checkout v0.9.24`, puis `npm ci`.

- **Aucune étape sur la base de données.** 0.9.24 ignore les nouvelles tables et
  colonnes. Les triggers de la migration 0039 restent et continuent de noter les
  nouveaux messages pour l’index, que 0.9.25 traite quand vous remettez à jour. Si vous retirez un jour l’index
  à la main, supprimez d’abord ses deux triggers, puis ses trois tables : une
  table supprimée avant son trigger fait échouer chaque nouveau message.
- **Ce que 0.9.24 n’a pas.** Il n’y a ni galerie ni plafond journalier des
  images : les turns d’image tournent de nouveau sans plafond, et un turn en
  échec retourne dans la file comme avant 0.9.25. Vos préréglages d’image et le
  plafond restent enregistrés pour une mise à jour ultérieure.

<a id="downgrade-0-9-23"></a>

### Revenir à 0.9.23 <kbd>Ajouté en 0.9.24</kbd>

0.9.23 a besoin du script d’installation de koffi, et `oar update --to 0.9.23`
de 0.9.24 ne passe aucun `--allow-scripts`. Sous npm 12, koffi en est alors
privé. Revenez plutôt en arrière avec npm :

```bash
npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi
```

Là où l’installateur a mis OAR dans `~/.oar/npm`, relancez l’installateur,
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.23 sh`, qui autorise lui-même les
scripts. Avec npm 10 ou 11, `oar update --to 0.9.23` suffit. Dans un checkout
git : `git checkout v0.9.23`, puis `npm ci`.

- **Aucune étape pour la base de données.**
- **Les choix de modèles faits sous 0.9.24 ne reviennent pas en arrière.** Pour
  Claude, Claude API, Cursor, Grok et DeepSeek, 0.9.23 affiche les modèles qui
  étaient activés au moment de la mise à jour, et OpenAI propose de nouveau tous
  les modèles. Copilot garde ses choix.
- **Le dossier des SDK.** 0.9.23 n’utilise pas `sdks/` dans le dossier d’état.
  Supprimez-le dès qu’aucun relais 0.9.24 ne tourne.

<a id="downgrade"></a>

### Revenir à 0.9.22 <kbd>Ajouté en 0.9.23</kbd>

0.9.22 a besoin des scripts d’installation de `@oar-sh/oar`, better-sqlite3 et
koffi, et `oar update --to 0.9.22` de 0.9.23 ne nomme que koffi. Sous npm 12,
l’ancien module SQLite n’a alors pas de binding, et le relais ne démarre pas.
Revenez en arrière avec npm, qui garde l’ancienne liste :

```bash
npm install -g @oar-sh/oar@0.9.22 --allow-scripts=@oar-sh/oar,better-sqlite3,koffi
```

Là où l’installateur a mis OAR dans `~/.oar/npm`, relancez plutôt
l’installateur, `curl -fsSL oar.sh/install | OAR_VERSION=0.9.22 sh` : il passe
la même liste. Avec npm 10 ou 11, `oar update --to 0.9.22` suffit. La base de
données ne demande aucune étape.

<a id="channels"></a>

## Canaux

Il y a deux canaux, *stable* et *beta*. Une version beta ressemble à
`0.9.19-beta.1` et se classe avant la version stable de même numéro.

Un relais n’a pas de réglage de canal. Il suit le canal de la version qu’il fait
tourner : une version beta suit beta, toute autre suit stable. Cela vaut pour sa
propre vérification et pour `oar update`.

| Vous voulez | Faites ceci |
|---|---|
| La beta dès le départ | Installez avec `OAR_CHANNEL=beta` ; voir [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#unix-options) |
| Faire passer une installation stable en beta | `oar update --beta` une fois |
| Rester en beta | Rien |
| Revenir en stable | `oar update --to <stable version>`, par exemple `oar update --to 0.9.10`. Un relais sur une version stable suit de nouveau stable |

Un relais beta se voit proposer la version que le manifeste indique sous beta,
quelle qu’elle soit, tant qu’elle est plus récente que celle qui tourne. Quand
l’entrée beta indique une version stable, comme les deux entrées le font pour
0.9.19, un relais beta y passe et suit stable à partir de là. Revenir à une
version plus ancienne demande `--to`.

<a id="touches"></a>

## Ce qu’une mise à jour laisse intact

| | Après une mise à jour |
|---|---|
| Dossier d’état, config, fichiers envoyés, journaux | Intacts. Voir [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29) |
| Données qu’une version antérieure gardait dans le paquet | <kbd>Ajouté en 0.9.14</kbd> Copiées dans `data/rescued-package-data/<time>/` pendant l’installation de la mise à jour, avant que npm supprime l’ancienne version, puis reprises au démarrage suivant. <kbd>Ajouté en 0.9.23</kbd> Plus copiées : depuis 0.9.13 ou antérieure, copiez-les d’abord vous-même. Voir [Notes de mise à niveau pour 0.9.23](#upgrade-0-9-23) |
| Base de données | Conservée. Les migrations dont une version a besoin s’exécutent d’elles-mêmes au premier démarrage. <kbd>Ajouté en 0.9.20</kbd> Avant elles, le premier démarrage d’une nouvelle version copie la base de données dans `backups/` et conserve les deux dernières copies. Voir [Sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) |
| App installée | L’interface web vient du relais, elle change donc avec lui. L’app installée passe à la nouvelle version à son démarrage ; vous ne la réinstallez pas. Voir [Installer comme app](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#updates) |
| Sessions en cours | Voir ci-dessous |
| SDK d’agent | <kbd>Ajouté en 0.9.24</kbd> Les versions de la nouvelle version sont téléchargées à son premier démarrage, en arrière-plan, pour les fournisseurs utilisés. Le relais garde aussi la version d’avant et supprime les plus anciennes. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks) |
| CLI des fournisseurs | Pas mises à jour. Voir ci-dessous |

<a id="sessions"></a>

### Sessions qui tournaient

Le redémarrage attend qu’aucun turn ne tourne, puis le relais redémarre avec le
nouveau code. Les processus d’agent démarrés avant la mise à jour gardent
l’ancien code jusqu’à leur prochain démarrage. L’agent d’une session apprend ses
outils quand il démarre. La version 0.9.10 en est un exemple : une session qui
tournait déjà avant la mise à jour ne propose ni `subscribe` ni `usage` de
[`remote_relay`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) (aujourd’hui `relay_tool`)
tant que son agent ne redémarre pas. En 0.9.11, un worker démarré avant la mise à jour ne peut pas signaler ses
[tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#restart) au relais redémarré. En 0.9.12, la
[console](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#console) d’une commande nécessite un
agent démarré après la mise à jour, tout comme les terminaux de Grok dans le panneau des tâches.
En 0.9.13, le [marquage d’une commande redirigée vers
`tail`](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#tail) nécessite un agent démarré
après la mise à jour, car c’est l’agent qui signale la ligne de commande.
[**Kill session**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#kill) (Tuer la session) sur une session inactive la redémarre, et le message suivant
démarre un nouvel agent. Voir
[Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29).

<kbd>Ajouté en 0.9.21</kbd> À partir de 0.9.21, le relais s’en charge lui-même : une fois
une session inactive, il remplace un processus d’agent qui exécute un code
plus ancien par un processus sur le nouveau code, en général une dizaine de
minutes après le dernier turn de la session. La conversation et ses messages
sont conservés ; rien n’est à faire à la main. Cela couvre aussi les
processus démarrés avant la mise à jour vers 0.9.21. <kbd>Ajouté en 0.9.48</kbd> Une
session toujours occupée est remplacée aussi, quelques secondes après la fin
de l’un de ses turns. Voir
[Les workers après une mise à jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle).

<a id="provider-clis"></a>

### CLI des fournisseurs

OAR ne met à jour que lui-même. Les outils en ligne de commande de [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#cli), [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#cli) et [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#needs)
sont des programmes distincts ; voir
[Installer ou mettre à jour la CLI d’un fournisseur](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#cli).

<a id="caveats"></a>

## Bon à savoir

- **Cursor sur une installation globale.** <kbd>Ajouté en 0.9.14</kbd> Les stockages d’agents
  Cursor se trouvent dans `cursor-agents` du dossier de données du relais, si
  bien qu’une mise à jour ne les remplace plus. Avant 0.9.14, ils se trouvaient
  par défaut dans le dossier du paquet, et une conversation dont une mise à jour
  supprimait le stockage recevait un nouvel agent. Voir
  [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#outside) et
  [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29).
- **Windows.** Une installation globale fait tourner le relais depuis le dossier
  d’état d’OAR (`%APPDATA%\oar`), et non depuis le dossier du paquet, si bien
  qu’une mise à jour peut remplacer le paquet pendant que le relais tourne. Les
  entrées de démarrage automatique démarrent le paquet installé ; voir
  [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29).

<a id="checkout"></a>

## Un checkout git

Un checkout ne se met jamais à jour tout seul, et ni **Update** ni `oar update`
ne fonctionnent dessus. Faites un pull, installez, puis redémarrez le relais avec
[**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#restart) (Redémarrer le relais web) dans le
menu `︙` d’une conversation :

```bash
git pull
npm install
```

<kbd>Ajouté en 0.9.20</kbd> Le premier démarrage de chaque nouveau commit sauvegarde la base
de données dans `server/backups/` avant les migrations, comme le fait une
nouvelle version sur une installation globale. Voir [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#checkout).

<a id="upgrade-notes"></a>

## Notes de mise à niveau

Les étapes qu’une mise à jour attend de vous, de la version la plus récente à la
plus ancienne. Les versions absentes de la liste n’en demandent aucune.

<a id="upgrade-0-9-48"></a>

### 0.9.48 <kbd>Ajouté en 0.9.48</kbd>

0.9.48 ne demande rien sur une installation globale. Ce qui change :

- **Deux migrations de la base de données, 0079 et 0080 ;** la version de
  schéma est 80. Elles ajoutent des colonnes et ne changent aucune donnée :
  la branche cible propre d’une tranche (vide pour chaque tranche existante,
  qui garde la branche cible du projet) et **Keep awake** (désactivé pour
  chaque session existante). Avec les sauvegardes activées, le relais écrit
  d’abord une copie de la base nommée d’après 0.9.47
  (`oar-0.9.47-<date and time>-pre-update.db`) ; c’est elle que
  [revenir à 0.9.47](#downgrade-0-9-47) utilise. Avec les sauvegardes
  désactivées, lancez d’abord [`oar backup`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#backup).
- **Les workers des sessions occupées redémarrent une fois** entre deux turns
  après la mise à jour, pour [exécuter le nouveau
  code](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle). Les minuteurs posés avec
  CronCreate ou ScheduleWakeup de Claude Code lui-même prennent fin à ce
  moment ; utilisez les planifications du relais pour tout ce qui doit
  survivre à un redémarrage.
- **Aucun réglage par défaut ne change pour ce que vous avez :** **Stop idle
  session workers after** démarre à **Never**.
- **Relais associés :** la branche cible d’une tranche demande que le relais
  d’attache du projet soit en 0.9.48 ; un plus ancien la refuse.

<a id="upgrade-0-9-47"></a>

### 0.9.47 <kbd>Ajouté en 0.9.47</kbd>

0.9.47 ne demande rien sur une installation globale, sauf si vos scripts ou
vos agents envoient des prompts aux sessions avec un token d’agent. Ce qui
change :

- **Deux migrations de la base de données, 0077 et 0078 ;** la version de
  schéma est 78. Elles ajoutent des colonnes et ne changent aucune donnée :
  une description par secret, le mode d’une liaison de bot (*all* pour chaque
  liaison existante) et le canal d’où vient un message. Avec les sauvegardes
  activées, le relais écrit d’abord une copie de la base nommée d’après
  0.9.46 (`oar-0.9.46-<date and time>-pre-update.db`) ; c’est elle que
  [revenir à 0.9.46](#downgrade-0-9-46) utilise. Avec les sauvegardes
  désactivées, lancez d’abord [`oar backup`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#backup).
- **Un prompt direct avec un token d’agent est refusé** avec 403
  `AUTH_RELAY_TOOL_REQUIRED`. Utilisez `relay_tool` `send`, ou, pour vos
  propres scripts avec `oar agent-token`, activez **Direct prompts from host
  scripts** (Prompts directs des scripts de l’hôte). Voir
  [Prompts des agents et des scripts](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#prompts).
- **`notify` n’apparaît dans une session qu’après un redémarrage de son
  worker une fois un bot lié.** Une session dont le worker a démarré avant
  qu’un bot soit lié à un chat ne le propose qu’à son prochain démarrage.
- **Aucun réglage par défaut ne change pour ce que vous avez :** **Direct
  prompts from host scripts** démarre désactivé, chaque liaison de bot
  continue d’envoyer chaque réponse, et aucun pipeline n’ignore une étape
  échouée sauf s’il indique `failure: { skip: true }`.

<a id="upgrade-0-9-46"></a>

### 0.9.46 <kbd>Ajouté en 0.9.46</kbd>

0.9.46 ne demande rien sur une installation globale, mais désormais un OAR
plus ancien refuse une base de données qu’un plus récent a écrite, et un
`oar` plus ancien dans votre `PATH` refuse de faire tourner le relais. Ce qui
change :

- **Quatre migrations de la base de données, 0073–0076, s’exécutent au
  premier démarrage.** 0073 ajoute la table de l’interrupteur **Agents may
  run and control** (Les agents peuvent exécuter et piloter) des pipelines
  (un pipeline sans ligne l’a désactivé) ; 0074 ajoute à la queue deux
  colonnes pour le moment où un turn et son premier outil ont démarré, un
  compteur aux événements du relais et un index ; 0075 ajoute la sélection
  d’outils d’une session (vide pour chaque session antérieure : tous ses
  outils restent activés) ; 0076 ajoute les tables des scripts propres d’un
  pipeline et de leurs révisions (`pipeline_scripts`,
  `pipeline_script_revisions`) et la colonne `pipeline_runs.scripts_json`
  (vide pour chaque exécution antérieure). Elles ajoutent des tables, des
  colonnes et un index et ne changent aucune donnée.
- **La base de données inscrit sa version de schéma** (76 pour 0.9.46), et
  `/api/status` la montre comme `schemaVersion`. Un OAR plus ancien que ce
  schéma refuse de démarrer sur la base : il n’y change rien et s’arrête avec
  le code de sortie 78 et `DB_SCHEMA_NEWER`. 0.9.45 et plus anciens ne la
  lisent pas, donc [revenir à 0.9.45](#downgrade-0-9-45) fonctionne toujours ;
  revenir à 0.9.46 depuis une version ultérieure qui ajoute des migrations
  demande de restaurer une sauvegarde faite avant le premier lancement de
  cette version. Voir
  [Installation et démarrage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#starting).
- **Faites une sauvegarde avant la mise à jour.** Avec les sauvegardes
  activées, le relais copie la base avant le premier lancement d’une nouvelle
  version, en la nommant d’après la version qui tournait avant
  (`oar-0.9.45-<date and time>-pre-update.db`). Avec les sauvegardes
  désactivées, ou pour une copie à vous, lancez d’abord
  [`oar backup`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#backup).
- **Un `oar` vérifie sa version par rapport au relais** avant chaque
  commande (seuls 0.9.46 et plus récents le font). Celui qui est plus ancien
  que le schéma du relais ou de la base refuse les commandes qui font tourner le
  relais ou écrivent ses données, avec le code de sortie 78 et
  `CLI_VERSION_MISMATCH`. Juste après `npm install -g`, le nouvel `oar` à côté
  de l’ancien relais encore en marche ne refuse que `start` ; `oar update` et
  `oar restart` font passer le relais à la nouvelle version comme avant. Voir
  [Vérification de version](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#version-check) et
  [Un autre oar sur cette machine](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#another-oar).
- **Les fichiers temporaires de la base passent dans `tmp/` du dossier de
  données,** sur le disque de la base, qui a désormais besoin de cette
  place ; un lecteur TEMP système plein ne fait plus échouer les écritures
  dans la base. Voir [Relais en pause](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold).
- **Le relais télécharge Claude Agent SDK 0.3.354** à son premier démarrage,
  comme à chaque changement de version du SDK.
- **Relais associés :** un agent ne lit ou n’écrit les
  [scripts propres d’un pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#scripts) sur un relais
  associé que si ce relais tourne en 0.9.46 ou plus récent ; un plus ancien
  est refusé avec 409 `REMOTE_RELAY_UNSUPPORTED` avant tout envoi.
- **Rien de ce que vous avez ne change par défaut :** chaque session garde
  tous ses outils, les valeurs par défaut des outils sont toutes activées, la
  liste des dossiers sûrs est vide, **Agents may run and control** est
  désactivé sur chaque pipeline, et le nouveau plafond journalier de l’audio
  est de USD 2.
- **Pas de nouveaux paquets.** Les `package.json` et `package-lock.json` à la
  racine ne changent que leur version. Le bouton **Update** de 0.9.45 et
  `oar update` installent 0.9.46 comme avant.
- **En venant de 0.9.44 ou plus ancien,** les
  [notes de 0.9.45](#upgrade-0-9-45) s’appliquent aussi.
- **Revenir à 0.9.45** est possible. Voir
  [Revenir à 0.9.45](#downgrade-0-9-45).

<a id="upgrade-0-9-45"></a>

### 0.9.45 <kbd>Ajouté en 0.9.45</kbd>

0.9.45 ne demande rien sur une installation globale, mais une association
en dessous de *full* refuse davantage, et lancer un chat Claude, Claude API
ou DeepSeek sur `auto` est refusé. Ce qui change :

- **Neuf migrations de la base de données, 0061–0064, 0066–0068, 0070 et
  0072, s’exécutent au premier démarrage.** 0061 ajoute les pipelines, leurs
  révisions et autorisations ; 0062 leurs exécutions et étapes ; 0063 les
  sessions que les étapes de pipeline réutilisent, une référence de pipeline
  sur une session et la file GPU ; 0064 le magasin des secrets ; 0066 les
  webhooks des pipelines et un type de cible sur les horaires du relais ;
  0067 les fichiers que les étapes se transmettent et leurs copies entre
  relais, ainsi que des colonnes de pipeline sur les réservations d’images ;
  0068 les groupes que ce relais a rattachés aux projets de relais associés ;
  0070 la politique d’outils d’une session (définie seulement pour les
  sessions qu’un pipeline crée) ; 0072 deux tables pour les interrupteurs :
  la valeur donnée à chaque interrupteur et le journal de ses bascules (un
  interrupteur sans valeur là est éteint). Elles ajoutent des tables et des
  colonnes et ne changent aucune donnée.
- **Aucun dossier des pipelines n’est défini au départ,** les étapes de
  script s’exécutent donc dans la racine du workspace (un relais qui n’a ni
  l’un ni l’autre n’exécute aucun script). Définissez **⚙️ Settings →
  Security → Pipeline folder** (Réglages → Sécurité → Dossier des pipelines)
  pour garder le travail des pipelines dans un dossier à part. Voir
  [Le dossier des pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#folder).
- **Relais associés de versions différentes.** Les étapes de script, les
  appels et `offline: skip` sur un relais associé demandent que ce relais
  tourne en 0.9.45, *Full* dans les deux sens et **run pipeline scripts**
  activé là-bas pour ce relais-ci ; un relais plus ancien fait échouer
  l’étape. La page du projet d’un relais associé et le rattachement d’un
  groupe à son projet le demandent aussi en 0.9.45 (`PROJECT_HOME_OUTDATED`).
  Un relais plus ancien n’a pas de pipelines : les appels de pipeline de
  `relay_tool` vers lui sont refusés avec 409 `REMOTE_RELAY_UNSUPPORTED`.
  Voir
  [Étapes sur un relais associé](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#paired).
- **Les associations en dessous de *full* refusent davantage.** Les agents
  d’un relais associé ne peuvent plus modifier un projet d’ici au-delà de la
  permission de ce relais-ci pour cette association. Relevez l’association
  dans **⚙️ Settings → Relays** là où ils en ont besoin.
- **Lancer un chat Claude, Claude API ou DeepSeek sur `auto` est refusé**
  avec `MODEL_REQUIRED` : `auto` n’y nomme aucun modèle, donc les scripts et
  les agents doivent en nommer un. Un démarrage sans modèle était déjà
  refusé ; le `create_session` de `relay_tool` sans modèle prend toujours le
  modèle de la session appelante quand ce fournisseur le propose.
- **Aucun nouveau paquet.** Le `package.json` racine et `package-lock.json`
  ne changent que leur version. Le bouton **Update** de 0.9.44 et
  `oar update` installent 0.9.45 comme avant.
- **Pour venir de 0.9.43 ou plus ancien,** les
  [notes de 0.9.44](#upgrade-0-9-44) s’appliquent aussi.
- **Revenir à 0.9.44** est possible ; annulez d’abord les exécutions qui
  doivent se terminer, et les valeurs des interrupteurs restent dans la base
  de données. Voir [Revenir à 0.9.44](#downgrade-0-9-44).

<a id="upgrade-0-9-44"></a>

### 0.9.44 <kbd>Ajouté en 0.9.44</kbd>

0.9.44 ne vous demande rien sur une installation globale, mais les scripts et
les agents qui écrivent dans les projets d’un relais associé reçoivent de
nouvelles réponses. Ce qui change :

- **Deux migrations de la base de données, 0059 et 0060, s’exécutent au
  premier démarrage.** 0059 ajoute `project_claim_releases` (les
  réservations que les sessions de ce relais tiennent sur les projets des
  relais associés, et leur libération). 0060 ajoute `relay_held_answers` (les
  réponses que vous avez données aux cartes d’un relais associé pendant son
  absence) et `relay_answer_receipts` (les réponses que des relais associés
  ont livrées ici). Aucune ne change de données.
- **Des relais associés en versions différentes.** Une écriture avec une
  `version` vers un relais en 0.9.43 ou plus ancien est refusée avec
  `PROJECT_HOME_OUTDATED` ; omettez la version ou mettez ce relais à jour. La
  libération d’une réservation pour un tel relais attend qu’il tourne en
  0.9.44. Les cartes des sessions archivées ne s’affichent que depuis les
  relais associés en 0.9.44. Voir
  [Les projets d’un relais associé](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#paired).
- **Les deux relais d’une paire doivent tourner en 0.9.44 avant qu’on
  réponde aux cartes de l’un depuis l’autre.** D’ici là, on répond à chaque
  carte sur son propre relais, comme avant.
- **Répondre ici aux cartes d’un relais associé suit son niveau pour ce
  relais-ci.** Pour répondre depuis cette Inbox à ses questions, cartes de
  question, cartes de plan et déménagements, l’entrée de ce relais-là pour ce
  relais-ci doit avoir **prompt** ou **full** ; pour les approbations et les
  autorisations Claude Cloud, **full** réglé par son propriétaire. Avec
  **read**, ou là où ce relais-ci a ajouté celui-là dans un seul sens, on y
  répond toujours là-bas. Voir [Cartes d’un relais associé](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#paired-answers).
- **Les prompts Telegram enregistrés avant ce changement gardent l’ancien
  badge,** celui du prompt d’un agent qui n’a pas pu être vérifié. Seuls les
  messages envoyés après la mise à niveau s’affichent comme vos propres mots.
- **Les scripts et les agents qui écrivaient dans le projet d’un relais
  associé pendant son absence** recevaient avant `"status": "queued"` pour certaines écritures ; ils
  reçoivent maintenant `PROJECT_HOME_OFFLINE` et doivent réessayer une fois
  que ce relais répond. Les mises à jour que 0.9.43 a mises en file avant la
  mise à niveau sont livrées une fois chacune, dans l’ordre, sauf si elles ont
  attendu 14 jours et ont expiré.
- **Les cartes qu’un archivage antérieur a annulées restent annulées.** Seuls
  les archivages à partir de 0.9.44 conservent les cartes d’une session.
- **Aucun nouveau paquet.** Le `package.json` racine et `package-lock.json` ne
  changent que leur version, et les versions épinglées des SDK d’agent sont
  inchangées. Le bouton **Update** de 0.9.43 et `oar update` installent
  0.9.44 comme avant.
- **Pour venir de 0.9.42 ou plus ancien,** les
  [notes de 0.9.43](#upgrade-0-9-43) s’appliquent aussi : la migration 0056,
  les chats Copilot sans modèle, nommer un modèle dans les scripts, et les
  lanceurs Windows réécrits au premier démarrage.
- **Revenir à 0.9.43** est possible ; n’utilisez pas son **Cancel move**
  forcé sur un déménagement que l’autre relais a peut-être accepté. Voir
  [Revenir à 0.9.43](#downgrade-0-9-43).

<a id="upgrade-0-9-43"></a>

### 0.9.43 <kbd>Ajouté en 0.9.43</kbd>

0.9.43 ne vous demande rien sur une installation globale, mais les scripts qui
démarrent des chats doivent nommer un modèle. Ce qui change :

- **Une migration de la base de données, 0056, s’exécute au premier
  démarrage.** Elle ne change aucune table : elle donne seulement un modèle aux
  anciens chats actifs. Un chat actif sans modèle propre reçoit le modèle par
  défaut qu’avait l’onglet de son fournisseur : le dernier enregistré, sinon
  celui qu’il prenait sans valeur enregistrée. Les chats archivés restent tels
  quels. Le journal du relais compte les chats par fournisseur.
- **Les chats Copilot ne sont pas marqués.** Copilot n’avait pas de modèle par
  défaut propre, donc la migration 0056 laisse tels quels ses chats actifs
  sans modèle. Depuis l’interface web, un tel chat prend à son prochain envoi
  le modèle qu’affiche la zone de saisie. Une planification, un événement du
  relais ou l’envoi d’un agent qui ne nomme aucun modèle prend le modèle que
  les messages du chat ont nommé en dernier ; s’il n’y en a aucun, rien ne
  tourne et il est demandé de choisir un modèle dans ⚙. Pour qu’un tel chat
  continue de fonctionner avec les planifications, les événements et les
  agents, ouvrez-le et choisissez son modèle dans ⚙.
- **Nommez un modèle dans les scripts.** Les appelants de l’API et les agents
  qui démarrent des chats sans modèle reçoivent `MODEL_REQUIRED` avec la liste
  parmi laquelle choisir. Voir [Quand un agent démarre une session](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#agents).
- **Aucun nouveau paquet.** Le `package.json` racine et `package-lock.json`
  sont inchangés. Le SDK d’agent Claude reste en 0.3.319 ; son lock épinglé
  fait passer dix de ses dépendances à des versions correctives ou mineures
  plus récentes. Le bouton **Update** de 0.9.42 et `oar update` installent
  0.9.43 comme avant.
- **Démarrage automatique sous Windows :** à son premier démarrage, 0.9.43
  réécrit les lanceurs qu’OAR a écrits auparavant (un lanceur modifié à la
  main reste tel quel) ; la [boucle de redémarrage](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-restart)
  tourne à partir de la prochaine ouverture de session ou du prochain
  démarrage du système.
- **Développeurs, après le pull :** le lock du SDK Claude a changé ; relancez
  `npm run test:sdks` quand `npm test` le demande.
- **Revenir à 0.9.42** est possible ; sous Windows avec le démarrage
  automatique activé, désactivez-le d’abord. Voir
  [Revenir à 0.9.42](#downgrade-0-9-42).

<a id="upgrade-0-9-42"></a>

### 0.9.42 <kbd>Ajouté en 0.9.42</kbd>

0.9.42 ne vous demande rien sur une installation globale. Ce qui change :

- **Deux migrations de la base de données s’exécutent au premier
  démarrage** : 0054 ajoute les tables des [bots Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) et de leurs
  liens de session, 0055 la table des messages envoyés par les bots. Les deux
  ne font qu’ajouter des tables. Le jeton d’un bot n’est pas dans la base de
  données mais dans le `relay-secrets.json` du relais, sous le bot.
- **Aucun nouveau paquet.** Les dépendances d’exécution sont inchangées ; six
  paquets de développement, dont les SDK d’agent, ont quitté le
  `package.json` racine. Le bouton **Update** de 0.9.41 et `oar update`
  installent 0.9.42 comme avant.
- **Un checkout git n’installe plus les SDK d’agent avec `npm install`.** Son
  relais les télécharge dans le même dossier qu’une installation globale. Voir
  [Les SDK d’agent dans un checkout git](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks-checkout).
- **Développeurs, après le pull :** lancez `npm ci`, qui retire les copies des
  SDK de `node_modules`, puis `npm run test:sdks` une fois par checkout ;
  `npm test` nomme cette commande quand le dossier manque ou que les versions
  épinglées ont changé. Un relais qui tourne depuis un checkout : lancez
  `node bin/oar.js sdk install claude` et `cursor`, sous Windows aussi `koffi`,
  avant son redémarrage, pour qu’aucun chat n’attende un téléchargement.
- **Revenir à 0.9.41** est possible, mais peut perdre les jetons des bots.
  Voir [Revenir à 0.9.41](#downgrade-0-9-41).

<a id="upgrade-0-9-41"></a>

### 0.9.41 <kbd>Ajouté en 0.9.41</kbd>

0.9.41 ne vous demande rien. Ce qui change :

- **Aucune mise à jour de la base de données ne s’exécute** : 0.9.41
  n’apporte aucune migration. Une clé d’API xAI enregistrée est une ligne de
  plus dans la table des réglages que le relais a déjà. Il n’y a pas de
  nouveaux paquets et les dépendances d’exécution ne changent pas, donc rien
  n’est réinstallé.
- **La mise à jour vers 0.9.41 est faite par l’outil de mise à jour de
  0.9.40**, le bouton **Update** comme `oar update` : `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.41` avec le npm que trouve le relais, puis
  un redémarrage du relais, comme avant.
- **Les workers autres que ceux de Grok ne reçoivent plus `XAI_API_KEY`** de
  l’environnement du relais. Un chat Grok se connecte comme avant : avec
  `XAI_API_KEY` s’il est défini, sinon avec le `grok login` de l’hôte. Voir
  [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#credential).
- **Un abonnement qui nomme `browser_tab_shared` ou `browser_tab_unshared`**
  reste tel quel, mais n’apporte d’événements d’onglet que tant que
  **Agents may use linked browsers** est activé. Voir
  [Événements d’onglet](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#events).
- **Un relais associé qui fait encore tourner 0.9.40** garde ses propres
  règles : il envoie ses événements d’onglet aux relais auxquels il a donné
  l’accès à ses navigateurs quoi que dise son réglage, et une réponse à la
  carte d’une de ses ébauches de plan ferme la carte même quand le projet de
  l’ébauche est archivé ou en cours de déplacement.
- **Revenir à 0.9.40** est sans risque ; il n’y a aucune migration à défaire.
  Voir [Revenir à 0.9.40](#downgrade-0-9-40).

<a id="upgrade-0-9-40"></a>

### 0.9.40 <kbd>Ajouté en 0.9.40</kbd>

0.9.40 ne vous demande rien. Ce qui change :

- **Deux mises à jour de la base de données s’exécutent au premier
  démarrage**, les migrations 0052 et 0053. Elles ne font qu’ajouter : deux
  colonnes des tranches de projet (la marque merged et l’ébauche de plan),
  une colonne des projets (le plancher des stubs, 0 pour chaque projet) et une
  table avec le dernier numéro d’ébauche du relais. Rien de ce qui existe déjà
  n’est changé. Il n’y a pas de nouveaux paquets et les dépendances
  d’exécution ne changent pas, donc rien n’est réinstallé.
- **La mise à jour vers 0.9.40 est faite par l’outil de mise à jour de
  0.9.39**, le bouton **Update** comme `oar update` : `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.40` avec le npm que trouve le relais, puis
  un redémarrage du relais, comme avant.
- **Un relais associé qui fait encore tourner 0.9.39** et garde un projet
  n’accepte ni renommage de jalon, ni `append_note`, ni marque merged :
  l’appel répond que le relais d’attache est plus ancien et que cela n’a pas
  été appliqué, et les autres changements du même appel y sont faits. Un
  `read_project` compact de son projet revient compact quand même : ce
  relais-là répond en entier et ce relais-ci fait la réponse compacte. Une
  session sur lui n’est pas liée à un projet de ce relais avec
  `project_relay: "this"` : elle ne trouve pas un tel projet et refuse ;
  liez-la depuis ce relais-là. Voir
  [Les projets d’un relais associé](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#paired).
- **Revenir à 0.9.39** est sans risque ; 0.9.39 ignore ce que les mises à
  jour de la base de données ont ajouté. Voir
  [Revenir à 0.9.39](#downgrade-0-9-39).

<a id="upgrade-0-9-39"></a>

### 0.9.39 <kbd>Ajouté en 0.9.39</kbd>

Les notes de version de 0.9.39 n’indiquent aucune étape pour la mise à jour ni
pour revenir en arrière. Ce qui change :

- **La liaison du navigateur reste désactivée tant que vous ne l’activez
  pas.** **Agents may use linked browsers** (Les agents peuvent utiliser les
  navigateurs liés) est désactivé par défaut, tout comme **may use my linked
  browsers** (peut utiliser mes navigateurs liés) sur la ligne de chaque
  relais associé. Voir [Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29).
- **Un téléchargement plus léger.** Le paquet npm ne contient plus les polices
  `.woff` et `.ttf` de KaTeX ; les maths sont dessinées avec ses polices
  `.woff2`, que tous les navigateurs où tourne l’interface web utilisent déjà.

<a id="upgrade-0-9-38"></a>

### 0.9.38 <kbd>Ajouté en 0.9.38</kbd>

0.9.38 ne vous demande rien. Ce qui change :

- **Aucune mise à jour de la base de données et aucun nouveau paquet.**
  0.9.38 démarre sur la base de données de 0.9.37 telle quelle, et ses
  dépendances d’exécution sont dans les mêmes versions que celles de 0.9.37.
  Les nouveaux avertissements sont calculés à la lecture d’un projet, pas
  enregistrés ; une proposition de dépôt est gardée dans les modifications du
  projet.
- **La mise à jour vers 0.9.38 est faite par l’outil de mise à jour de
  0.9.37**, le bouton **Update** comme `oar update` : `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.38` avec le npm que trouve le relais, puis
  un redémarrage du relais, comme avant.
- **Une ligne de dépôt enregistrée sous 0.9.37 reste telle quelle**, même une
  ligne avec un caractère de contrôle invisible ou bidirectionnel ou avec une
  espace non ASCII dans sa branche, et les contrôles de commit continuent de
  l’utiliser. Enregistrer de nouveau une telle ligne, ou la proposer, est
  refusé.
- **Un relais associé qui fait encore tourner 0.9.37** et qui garde un projet
  n’accepte pas de proposition de dépôt : le `update_project` d’un agent avec
  `repo` et `branch` reçoit la réponse « the home relay is older: the
  repository proposal was not applied », et les autres changements du même
  appel y sont faits (la réponse les liste). Voir
  [Proposer le dépôt](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#repo-proposal).
- **Une session sur un relais associé qui fait encore tourner 0.9.37** n’est
  pas prévenue quand vous rouvrez une tranche sur laquelle elle a travaillé :
  ce relais ne prend pas le message. La page la compte quand même comme « on
  a paired relay being told » ; qu’elle ait été sautée parce que ce relais
  est plus ancien n’apparaît que dans le journal de ce relais-ci.
- **Un relais sur 0.9.37 qui surveille un projet d’ici** avec
  `project_changed` lit les nouveaux avertissements par leur nom, par exemple
  `warning verified_before_dependency on slice "<key>" (<id>)`.
- **Revenir à 0.9.37** est sans risque ; il n’y a aucun changement de base de
  données à défaire. Voir [Revenir à 0.9.37](#downgrade-0-9-37).

<a id="upgrade-0-9-37"></a>

### 0.9.37 <kbd>Ajouté en 0.9.37</kbd>

0.9.37 ne vous demande rien. Ce qui change :

- **Aucune mise à jour de la base de données et aucun nouveau paquet.**
  0.9.37 démarre sur la base de données de 0.9.36 telle quelle, et ses
  dépendances d’exécution sont dans les mêmes versions que celles de 0.9.36.
- **La mise à jour vers 0.9.37 est faite par l’outil de mise à jour de
  0.9.36**, le bouton **Update** comme `oar update` : `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.37` avec le npm que trouve le relais, puis
  un redémarrage du relais, comme avant.
- **Un relais associé qui fait encore tourner 0.9.36** et qui garde un projet
  laisse un déplacement de côté : le `slices.move` d’un agent y reçoit la
  réponse « the home relay is older: slices.move was not applied », et les
  autres changements du même appel y sont faits (la réponse les liste). Un
  appel qui ne fait que déplacer n’y change rien. Les déplacements dans les
  projets de ce relais ne sont pas concernés. Voir
  [Déplacer une tranche](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#move-slice).
- **Un relais sous 0.9.36 qui surveille un projet d’ici** avec
  `project_changed` lit un déplacement vers un autre jalon comme
  `warning on slice "<key>" (<id>)`.
- **Une session qu’un relais sous 0.9.36 a créée** ne peut toujours pas
  vérifier de tranches quand la lignée de ses créateurs manque : le refus dit
  que ce relais fait tourner un OAR plus ancien qui ne donne pas la lignée
  d’une session, et elle le pourra dès que ce relais sera mis à jour.
- **Revenir à 0.9.36** est sans risque ; il n’y a aucun changement de base de
  données à défaire. Voir [Revenir à 0.9.36](#downgrade-0-9-36).

<a id="upgrade-0-9-36"></a>

### 0.9.36 <kbd>Ajouté en 0.9.36</kbd>

0.9.36 ne vous demande rien. Ce qui change :

- **Deux mises à jour de la base de données s’exécutent au premier
  démarrage**, les migrations 0049 et 0050. Elles ne font qu’ajouter : une
  table pour les déménagements qui attendent votre **Accept** (Accepter), deux
  colonnes des déménagements, le motif donné avec un **Refuse** (Refuser) et
  combien de temps un **Accept** garde un déménagement ouvert, et deux tables
  pour la consommation des projets. Rien de ce qui existe déjà n’est changé.
  Il n’y a pas de nouveaux paquets et les dépendances d’exécution ne changent
  pas, donc rien n’est réinstallé.
- **La mise à jour vers 0.9.36 est faite par l’outil de mise à jour de
  0.9.35**, le bouton **Update** comme `oar update` : `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.36` avec le npm que trouve le relais, puis
  un redémarrage du relais, comme avant.
- **La consommation des projets est comptée à partir de cette version.** Les
  turns exécutés avant la mise à jour ne sont pas comptés.
- **Un relais associé qui fait encore tourner 0.9.35** accueille tout de
  suite un projet qui déménage vers lui, sans **Accept**, comme avant ; la
  liste des relais vers lesquels déménager le dit. Il ignore une mise de
  côté, et refuse un projet avec un jalon mis de côté qui déménage vers
  lui. Voir [Projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#accept).
- **Revenir à 0.9.35** est sans risque ; terminez ou abandonnez d’abord les
  imports, reprenez les jalons mis de côté et répondez aux déménagements qui
  attendent votre **Accept**. Voir [Revenir à 0.9.35](#downgrade-0-9-35).

<a id="upgrade-0-9-35"></a>

### 0.9.35 <kbd>Ajouté en 0.9.35</kbd>

0.9.35 ne vous demande rien. Ce qui change :

- **Cinq mises à jour de la base de données s’exécutent au premier
  démarrage**, les migrations 0044 à 0048. Elles ne font qu’ajouter : les
  tables des projets, les cartes classées sous une tranche, la file des mises
  à jour pour les relais associés et les déménagements. Elles ajoutent une
  colonne aux conversations, le projet sur lequel travaille une session, et
  une aux abonnements aux événements, le projet que surveille un abonnement.
  Rien de ce qui existe déjà n’est changé. Les dépendances d’exécution ne
  changent pas.
- **La mise à jour vers 0.9.35 est faite par l’outil de mise à jour de
  0.9.34**, le bouton **Update** comme `oar update` : `npm install -g
  --ignore-scripts @oar-sh/oar@0.9.35` avec le npm que trouve le relais, puis
  un redémarrage du relais, comme avant.
- **Un relais associé qui fait encore tourner 0.9.34 n’a pas de projets.** Sa
  ligne dans **Projects** (Projets) indique *unavailable (OAR too old)* ;
  **Settings → Home relay** (Réglages → Relais d’attache), sur la page d’un
  projet, dit qu’il ne peut pas accueillir le projet, si bien qu’un
  déménagement vers lui est refusé et que le projet reste où il est ; et les
  actions de projet d’un agent sur lui sont refusées, en disant que ce relais
  fait tourner un OAR plus ancien. Les sessions, les groupes et tout le reste
  entre les deux relais fonctionnent comme avant. Voir
  [Projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29).
- **Revenir à 0.9.34** est sans risque ; les projets restent dans la base de
  données, hors de vue. Voir [Revenir à 0.9.34](#downgrade-0-9-34).

<a id="upgrade-0-9-34"></a>

### 0.9.34 <kbd>Ajouté en 0.9.34</kbd>

0.9.34 ne vous demande rien. Ce qui change :

- **Pas de migration** ni de nouvelle table. 0.9.34 tourne sur une base de
  données de 0.9.33 telle quelle. Le nouveau droit loge dans ce qui existe
  déjà : son niveau dans le réglage d’application
  `remote_relay_agent_right_levels`, chaque **Allow for this session** comme
  une ligne des déverrouillages de relais de la conversation (`right:groups`).
  Les dépendances d’exécution ne changent pas.
- **Les agents peuvent créer des groupes de sessions si vous le permettez.**
  Par défaut, **Create session groups** est sur **Ask** (Demander) : un agent
  qui nomme un groupe qui n’existe pas encore vous le demande sur une carte.
  Voir [Groupes de sessions pour les agents](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups).
- **La mise à jour vers 0.9.34 est faite par l’outil de mise à jour de
  0.9.33**, le bouton **Update** comme `oar update` :
  `npm install -g --ignore-scripts @oar-sh/oar@0.9.34` avec le npm que le
  relais trouve, puis un redémarrage du relais, comme avant. Avec npm 11, cela
  installe déjà l’arbre du shrinkwrap de la version. npm 12 ignore le
  shrinkwrap : les dépendances propres d’OAR sont installées dans leurs
  versions exactes, et les leurs dans les versions les plus récentes que leurs
  plages autorisent, comme avec 0.9.33.
- **Un relais associé qui fait encore tourner 0.9.33 ne crée pas de groupes
  pour les agents.** Une session qu’un agent y démarre n’est dans aucun groupe,
  et l’agent en est informé ; déplacer une session de ce relais dans un groupe
  qu’il n’a pas est refusé, et rien ne change. Rejoindre un groupe existant
  fonctionne comme avant.
- **Revenir à 0.9.33** est sans risque ; il garde les droits enregistrés et
  les ignore. Voir [Revenir à 0.9.33](#downgrade-0-9-33).

<a id="upgrade-0-9-33"></a>

### 0.9.33 <kbd>Ajouté en 0.9.33</kbd>

0.9.33 demande Copilot CLI 1.0.113 ou plus récente, si vous utilisez Copilot,
OpenAI ou OpenAI Image. Ce qui change :

- **Aucune migration** et aucun nouveau réglage. La base de données reste telle
  quelle.
- **Copilot CLI 1.0.113 ou plus récente.** Mettez-la à jour avec **Update** dans
  [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install),
  ou avec `copilot update` sur l’hôte du relais. Le relais trouve la nouvelle CLI sans
  redémarrage. Avec une plus ancienne, un turn échoue avec *The installed Copilot
  SDK … is older than 1.0.113, which this OAR needs*. Voir
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#needs).
- **Un proxy ne doit pas réécrire le JavaScript.** La page vérifie marked, KaTeX
  et highlight.js par rapport à leurs hachages d’intégrité ; un proxy inverse ou
  un tunnel qui réécrit les réponses JavaScript ou y injecte quelque chose casse
  le rendu du Markdown. Voir [Proxy inverse](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29).
- **La page ne charge rien depuis d’autres sites.** Les bibliothèques viennent du
  relais, et les images qu’un agent lie depuis un autre site sont des liens. Voir
  [Uniquement l’origine de la page](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29#page-policy).
- **La mise à jour vers 0.9.33 est exécutée par 0.9.32.** Le bouton **Update** et
  `oar update` de 0.9.32 installent avec `npm install -g` sans
  `--ignore-scripts` ; aucun paquet qu’OAR installe n’a de script d’installation,
  donc aucun ne s’exécute dans les deux cas. Sous Termux, sur ARM 32 bits et sous
  FreeBSD, 0.9.32 compile ensuite le binding comme avant, sans vérification
  préalable et sans retour possible : quand la compilation échoue, le relais
  continue de tourner jusqu’à son prochain démarrage, qui s’arrête et demande
  `oar build-native`. Le `oar build-native` de 0.9.33 ne télécharge aucun
  node-gyp ; là où npm n’en a pas, lancez d’abord
  `npm install -g --ignore-scripts node-gyp`. La vérification des outils de
  compilation et le retour s’appliquent dès la première mise à jour qu’exécute
  0.9.33 elle-même.
- **Termux, ARM 32 bits, FreeBSD :** une mise à jour exécutée par 0.9.33 est
  refusée tant que node-gyp, Python 3, make et un compilateur C++ ne sont pas là.
  Un hôte qui comptait sur le téléchargement de node-gyp par `npx` de 0.9.32
  l’installe une fois avec `npm install -g --ignore-scripts node-gyp`.
- **Dépendances :** aucun changement à l’exécution ; une nouvelle devDependency,
  qu’installe seulement un checkout git (`npm ci`).
- **Revenir à 0.9.32** est sans risque, mais Copilot casse de nouveau avec
  Copilot CLI 1.0.113 et plus récente ; voir
  [Revenir à 0.9.32](#downgrade-0-9-32).

<a id="upgrade-0-9-32"></a>

### 0.9.32 <kbd>Ajouté en 0.9.32</kbd>

0.9.32 ne vous demande rien, sauf si votre `config.json` contient
`previews.maxLive: 0`. Ce qui change :

- **Aucune migration.** La base de données reste telle qu’elle est.
- **Un nouveau réglage pour les aperçus.** **Maximum live previews** dans
  **Settings → Previews** (Réglages → Aperçus) fixe combien d’aperçus peuvent
  être actifs, de 0 à 128. Tant que vous ne l’avez pas enregistré, la limite est
  `previews.maxLive` de `config.json`, ou 8 sans lui, comme avant ; une fois
  enregistré, le curseur l’emporte. `previews.maxLive: 0` signifie désormais
  aucun nouvel aperçu, là où il signifiait 8 : supprimez-le, ou mettez-y un
  nombre. Voir [Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#manage).
- **`relay_info` répond par un résumé.** Les agents et les scripts qui y lisent
  des ids de modèles ou des efforts de raisonnement passent `provider` pour un seul
  fournisseur, ou `verbose: true` pour chaque liste, comme avant. Les résultats
  de `relay_tool` sont le même JSON, sans indentation. Voir
  [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#relay-info).
- **Grok transmet des résultats d’outil plus longs.** OAR démarre la Grok CLI
  avec `GROK_MAX_MCP_OUTPUT_BYTES=65536`, sauf si l’environnement du worker
  définit déjà cette variable ou `MAX_MCP_OUTPUT_BYTES`. Voir [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#environment).
- **Un turn Claude silencieux se termine de lui-même.** Après 10 minutes sans
  signe de vie de Claude Code, 30 pendant qu’un outil tourne, le turn échoue
  avec une note, et un **Stop** que Claude Code ignore libère le chat une
  minute plus tard. Deux variables facultatives changent les fenêtres,
  `OAR_TURN_STALL_MODEL_MS` et `OAR_TURN_STALL_TOOL_MS` ; voir [Quand un turn
  est bloqué](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).
- **L’Inbox garde votre filtre.** Un **Mine** ou **Agents** que vous aviez
  choisi est repris dans les nouveaux [filtres et le
  repli](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#filters).
- **Aucun changement de dépendances.**
- **Revenir à 0.9.31** est sans risque ; voir [Revenir à
  0.9.31](#downgrade-0-9-31).

<a id="upgrade-0-9-31"></a>

### 0.9.31 <kbd>Ajouté en 0.9.31</kbd>

0.9.31 ne vous demande rien. Ce qui change :

- **Aucune migration, aucun réglage modifié.** La base de données reste telle
  qu’elle est, et l’[interrupteur de Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch)
  garde sa valeur.
- **`/compact` garde le fournisseur.** La nouvelle conversation reste sur le
  fournisseur, le modèle et l’effort de raisonnement de l’ancienne, et
  `/compact` est refusé, sans rien changer, tant que ce fournisseur est
  désactivé ou n’est pas configuré. Voir
  [Quand `/compact` est refusé](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#refused).
- **Aucun changement de dépendances.**
- **Revenir à 0.9.30** est sans risque ; voir [Revenir à
  0.9.30](#downgrade-0-9-30).

<a id="upgrade-0-9-30"></a>

### 0.9.30 <kbd>Ajouté en 0.9.30</kbd>

0.9.30 ne vous demande rien. Ce qui change :

- **Une migration, sans changement de schéma.** Au premier démarrage, elle
  enregistre l’[interrupteur de Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch)
  comme activé pour un relais déjà utilisé : un relais qui a une conversation,
  ou un réglage que vous avez fait. Copilot reste activé et rien ne change. Une
  valeur déjà présente n’est jamais écrasée.
- **Une nouvelle installation** décide une seule fois, à son premier démarrage :
  Copilot activé si la Copilot CLI est installée et a été lancée une fois,
  désactivé sinon. Installer la CLI plus tard ne l’active pas ; activez-le dans
  **Settings → Providers → Copilot**.
- **Désactiver un fournisseur ne fait plus passer de chat sur un autre
  fournisseur.** Une conversation qui
  n’a pas encore envoyé de message garde son fournisseur quand celui-ci est
  désactivé ou perd sa clé. Voir
  [Un fournisseur désactivé](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#switched-off).
- **Aucun changement de dépendances.**
- **Revenir à 0.9.29** est sans risque ; voir [Revenir à
  0.9.29](#downgrade-0-9-29).

<a id="upgrade-0-9-29"></a>

### 0.9.29 <kbd>Ajouté en 0.9.29</kbd>

0.9.29 ne vous demande rien. Ce qui change :

- **Aucune migration.** La base de données reste telle quelle.
- **Le paquet `web-push` quitte les dépendances,** et avec lui 13 paquets au
  total. Le relais envoie lui-même les [notifications
  push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29), avec les clés et les abonnements
  d’appareils déjà présents dans sa base de données. Dans une copie git,
  `npm ci` après le pull retire le paquet ; le relais ne le charge plus, donc
  rien ne casse d’ici là.
- **L’archivage annule les messages en file.** Une conversation que vous
  archivez emporte ses messages en file, et **Unarchive** ne les restaure pas.
  Voir [Archiver et désarchiver](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive).
- **Revenir à 0.9.28** est sans risque ; voir [Revenir à
  0.9.28](#downgrade-0-9-28).

<a id="upgrade-0-9-28"></a>

### 0.9.28 <kbd>Ajouté en 0.9.28</kbd>

0.9.28 retire le moteur d’extension de Copilot et tout ce que lui seul
utilisait, fait du garde-fou anti-boucle un réglage, remet désormais les
réponses tardives et ajoute des graphiques à **Check Usage** (Vérifier la
consommation). Ce qui change pour vous :

- **Copilot tourne sur un seul worker.** Les chats Copilot, OpenAI et OpenAI
  Image tournent chacun dans un worker sans interface sur le SDK fourni avec la
  Copilot CLI. La liste **Copilot engine**, `oar copilot`, la vue terminal de
  Copilot avec **🖥️ Inspect tmux console** (Inspecter la console tmux) et les
  commandes slash de la Copilot CLI ont disparu. Voir
  [Retiré en 0.9.28](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#removed).
- **L’onglet Features a disparu.** Ses interrupteurs sont toujours activés.
  Voir [Features](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#features).
- **Le garde-fou anti-boucle** demande après 30 prompts entre agents sans
  message de votre part, comme avant, mais le nombre est désormais **Loop
  guard** sous **Settings → Relays → Agent sessions** (Réglages → Relais →
  Sessions d’agents), de 10 à 500, ou 0 pour ne jamais demander, et sa carte
  propose **Allow for this session**. Voir [Le garde-fou
  anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard).
- **Réponses tardives.** Une réponse qu’un agent n’a pas attendue arrive
  d’elle-même dans sa conversation, et un agent qui surveille ne reçoit plus le
  `turn_end` de ce turn. Voir [Réponses
  tardives](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#late-replies).

Ce que fait le premier démarrage, et ce qui vous reste à faire :

- **Une migration.** 0042 ajoute trois colonnes pour les réponses tardives. Les
  prompts envoyés dans l’heure qui précède la mise à jour peuvent encore
  recevoir une réponse tardive ; les plus anciens gardent leur `turn_end` comme
  avant. Comme avant, le premier démarrage d’une nouvelle version copie d’abord
  la base de données dans le [dossier des
  sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup).
- **Démarrez le relais avec `oar start` ou le service.** Le relais n’est plus
  démarré par la Copilot CLI, par `oar copilot`, par `npm run copilot:relay`, ni
  par `node server/relay.mjs`, qui a disparu. Modifiez les scripts, fichiers
  d’unité et tâches planifiées qui lançaient l’un d’eux pour qu’ils lancent
  `oar start`, ou installez le service avec
  [`oar service install`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#service). Le redémarrage
  propre du relais (**🌄 Restart web relay**, `oar restart`) ne change pas. Dans
  un checkout git, démarrez le relais avec `npm start` ou
  `node server/server.js`.
- **Installez la Copilot CLI et exécutez-la une fois.** Les chats Copilot,
  OpenAI et OpenAI Image en ont besoin sur l’hôte du relais. Sans elle, ils
  échouent avec *Copilot SDK not found. Install the GitHub Copilot CLI and run
  it once (copilot --version); no relay restart is needed. Looked in: …*.
  **Install** (Installer) dans [**Settings → Providers →
  Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install) fait les deux ; pour les
  chats Copilot, vous devez encore vous connecter une fois dans un terminal avec
  `copilot`.
- **Les anciens réglages sont ignorés.** Un relais réglé sur le moteur
  d’extension tourne sur le worker et le signale une fois dans son journal au
  démarrage. Une session Copilot CLI de l’ancien moteur qui tourne encore ne
  reçoit plus de turn et est arrêtée quand sa conversation reçoit le suivant.
  Un interrupteur de fonctionnalité désactivé, une variable `COPILOT_REMOTE_…`
  ou une clé `features` dans `config.json` est ignoré, et le journal le signale
  une fois. Les clés de [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29)
  `cliPort` et `restartGracefulTimeoutMs`, `restartReadyCooldownMs`,
  `restartShutdownTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`,
  `restartMaxAttempts` et `restartRetryBackoffMs` sont ignorées sans
  avertissement ; vous pouvez les supprimer.
- **Rechargez les pages ouvertes.** Une page chargée avant la mise à jour
  affiche *Failed to load feature flags from the relay.* dans son onglet
  Features, et *Failed to update Copilot settings* quand vous changez l’ancienne
  liste de moteur, jusqu’à ce qu’elle soit rechargée.
- **L’ancien wrapper de la Copilot CLI disparaît.**
  `~/.copilot/extensions/web-relay/`, qu’écrivait `oar copilot`, échouerait
  désormais à chaque démarrage de la Copilot CLI. Le relais le supprime à son
  premier démarrage quand c’est celui qu’OAR a généré. Celui que vous avez
  modifié à la main reste ; supprimez-le vous-même.
- **Messages mis de côté par une version antérieure.** Un message qu’une
  version antérieure a mis de côté pendant un redémarrage de session le reste :
  le relais journalise leur nombre à son démarrage. Annulez un tel message dans
  sa conversation et renvoyez-le.
- **Le garde-fou anti-boucle.** Rien à faire : la valeur par défaut est 30,
  comme avant. Pour la changer, ou pour le désactiver avec 0, voir [Le
  réglage](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard-setting).
- **Vos scripts.** `POST /api/settings/copilot` et `/api/settings/features`
  n’existent plus, et `/api/status` n’a plus `features`, `restartOrchestrator`
  ni `readyBanner.pollingUrl`. Les scripts qui appelaient les routes de
  redémarrage supprimées (`/api/restart-orchestrator…`,
  `POST /api/relay/recover-processing`) redémarrent le relais avec `oar restart`
  ou avec `POST /api/relay/shutdown` et `{"restart": true}`.
- **Revenir à 0.9.27** ne demande aucune étape de base de données ; voir
  [Revenir à 0.9.27](#downgrade-0-9-27).

<a id="upgrade-0-9-27"></a>

### 0.9.27 <kbd>Ajouté en 0.9.27</kbd>

0.9.27 change qui peut faire quoi sur un relais ; voir [Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29).
Ce que fait le premier démarrage, et ce qui vous reste à faire :

- **Une migration.** 0041 ajoute la table des [sessions de
  navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions), avec seulement des hashes de leurs
  secrets. Comme avant, le premier démarrage d’une nouvelle version copie d’abord la base de données dans le
  [dossier des sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup).
- **Le token du relais quitte la config.** À son premier démarrage, le relais
  déplace `authToken` de `config.json` (et de `relay-previous.json`)
  vers `relay-secrets.json` dans le dossier de données, sous forme de hash SHA-256. Le même
  token continue de fonctionner. Gardez-le dans votre gestionnaire de mots de passe : aucun fichier ne le contient
  ensuite, et `oar url` ne l’affiche plus.
- **Les navigateurs passent une fois aux sessions.** Un navigateur connecté auparavant échange le
  token de son cookie contre une session à lui au démarrage de la page, sans
  la boîte de connexion. Un onglet resté ouvert depuis avant la mise à jour exécute l’ancienne page :
  rechargez-le une fois.
- **Une bannière recommande un nouveau token.** Les agents pouvaient lire l’ancien dans
  `config.json`, et des copies peuvent traîner dans l’historique du shell ou des sauvegardes. Générez-en
  un nouveau dans **Settings → Security** (Réglages → Sécurité) ; les navigateurs restent connectés et les agents
  continuent. Faites-le après le redémarrage ci-dessous, là où votre installation en a besoin, et de préférence
  une fois que [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#about) (À propos d’OAR) n’affiche plus de workers sur
  un build plus ancien : le worker d’une session d’avant la mise à jour joint le relais
  avec l’ancien token jusqu’à ce que le relais le [remplace](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle),
  et un nouveau token coupe ce worker. Voir [La bannière](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#banner).
- **Les relais associés passent aux clés** d’eux-mêmes en une minute environ une fois que
  les deux tournent en 0.9.27. Un relais associé dans une version plus ancienne continue de fonctionner avec le token
  de ce relais, mais ses prompts arrivent comme *claimed* (non vérifiés) et ses questions non bloquantes et ses surveillances
  sont refusées jusqu’à ce qu’il soit mis à jour et réassocié avec **Re-pair** (Réassocier). Après que vous avez
  généré un nouveau token, un tel relais a besoin du nouveau lien d’association. Une association
  à sens unique ajoutée désormais reçoit de l’autre relais une clé entrante uniquement au lieu de
  garder son token. Voir [Des clés
  à eux](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#keys).
- **Redémarrez après une mise à jour par npm.** Un relais 0.9.26 ou plus ancien resté en marche
  après `npm i -g @oar-sh/oar`, quand rien ne l’a redémarré, cherche encore les pins des SDK
  d’agent sous leurs anciens noms ; ils sont désormais livrés comme `pin.json` et
  `pin-lock.json`. Tant qu’il n’a pas redémarré, une installation ou une mise à jour de SDK y
  échoue avec `ENOENT`. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks).
- **Vos scripts.** Un script qui lisait `authToken` dans la config utilise
  `OAR_AGENT_TOKEN` à la place (`oar agent-token` hors d’une session) ; un script qui
  n’envoie aucun token reçoit `401` *The relay token is no longer in the config; use
  OAR_AGENT_TOKEN*. Un script qui appelle l’API avec le cookie d’un navigateur a aussi besoin
  de la clé de preuve de ce navigateur ; donnez-lui plutôt `OAR_AGENT_TOKEN`.
- **Les agents ne répondent plus à aucune question,** ne démarrent des sessions que par
  `create_session`, ne nomment que des groupes existants, et ne peuvent que mettre un redémarrage en file.
  Voir [Ce que les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens).

**Le redémarrage, selon le type d’installation.** La mise à jour redémarre le relais une fois qu’aucun turn
ne tourne, comme avant. Là où le relais n’a pas été démarré par le service utilisateur systemd,
le processus qui le surveille a été démarré par la 0.9.26 et peut encore garder le
token du relais sur sa ligne de commande, où les autres programmes de la machine peuvent le
lire. Arrêtez et démarrez un tel relais une fois de plus avant de générer un nouveau token,
surtout s’il a été démarré par `oar copilot` ou avec un `--token` manuel ; d’ici là, un avis
dans l’interface web le signale. Le nouveau superviseur ne transmet aucun `--token`, et une fois
que `relay-secrets.json` existe, un `--token` est ignoré avec un avertissement : l’ancien token
ne reprend donc jamais effet.

| Installation | Après la mise à jour |
|---|---|
| Linux, installation globale ou copie git, sous le service utilisateur systemd | Rien de plus : le redémarrage de la mise à jour relance tout le service, et le service n’a jamais eu le token sur sa ligne de commande |
| Installation globale démarrée avec `oar start` (macOS, Linux sans le service utilisateur) | `oar stop`, puis `oar start` |
| Android sous Termux | `oar stop`, puis `oar start`. La mise à jour compile d’abord le binding SQLite, comme avant |
| Windows, démarrage automatique à l’ouverture de session ou au démarrage du système | `oar stop`, puis `oar start` ; ou démarrez le relais depuis son entrée de démarrage automatique : fermez la session Windows et rouvrez-la (à l’ouverture de session), ou redémarrez l’ordinateur (au démarrage du système) |
| Un relais démarré par `oar copilot` | Terminez la session Copilot, puis redémarrez-la |
| Une copie git lancée avec `npm start` | Redémarrez-la comme d’habitude après `git pull` et `npm install` (Ctrl+C, puis `npm start`), si vous l’avez démarrée avec `--token` |

- **Si `relay-secrets.json` ne peut pas être lu** (son propriétaire ou ses permissions, un
  programme qui le tient ouvert), le relais s’arrête avec le code de sortie 78 et une ligne
  qui nomme le fichier, et ne crée jamais de nouveau token par-dessus ; voir
  [Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#starting).
- **Revenir à 0.9.26** demande de retirer d’abord les relais associés, un nouveau token là-bas
  et une nouvelle connexion dans chaque navigateur ; voir [Revenir à
  0.9.26](#downgrade-0-9-26).

<a id="upgrade-0-9-26"></a>

### 0.9.26 <kbd>Ajouté en 0.9.26</kbd>

- **Aucune migration.** Comme avant, le premier démarrage d’une nouvelle
  version copie la base de données dans le [dossier des
  sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) ; rien d’autre
  n’attend.
- **La mise à jour.** Sur une installation globale, [**Update**](#web) dans
  **Settings → General** ou [`oar update`](#cli) installe 0.9.26 et redémarre
  le relais dès qu’aucun turn ne tourne ; sous Termux, sur ARM 32 bits et sous
  FreeBSD, il compile d’abord la liaison SQLite, comme avant. Dans un checkout
  git : `git pull`, `npm install`, puis **🌄 Restart web relay** ; voir [Un
  checkout git](#checkout).
- **Un redémarrage du relais suffit** sur tous les types d’installation. La
  partie qui démarre et surveille le relais et la commande `oar` n’ont pas
  changé : le service systemd et le démarrage automatique de Windows n’ont
  besoin d’aucun redémarrage propre, et `oar service install` n’a pas à être
  relancé.
- **Les sessions encore sur le worker de 0.9.25 attendent un démarrage de
  worker.** Une session dont le worker exécute encore l’ancien code reçoit un
  nouveau worker entre deux turns, comme en 0.9.25 : une session Claude,
  Claude API, DeepSeek ou Cursor hors d’un checkout git avant son prochain
  message, toute autre une fois son agent inactif depuis environ 10 minutes ;
  voir [Les workers après une mise à
  jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle). Son agent apprend la
  [notation des formules](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#formulas-agents) avec le
  nouveau worker, sauf sur Claude Cloud et le moteur d’extension, et les chats
  Claude, Claude API et DeepSeek reçoivent avec lui la [nouvelle règle des
  tableaux de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29#hand-over-only).
- **Vos réglages restent tels quels.** Les réglages
  [Appearance](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#appearance) sont conservés dans le
  navigateur sous les mêmes clés, et les réglages propres au relais dans sa
  base de données ; seule leur place dans Settings change.
- **Les réponses plus anciennes suivent les nouvelles règles des formules**
  quand elles sont affichées de nouveau : une parenthèse que 0.9.25 dessinait
  comme une formule est maintenant du texte, tout comme un `\[x\]` sur une
  seule ligne sans espace à l’intérieur aux deux bouts, et le TeX écrit entre
  simples
  parenthèses s’affiche tel qu’il a été écrit. Voir
  [Formules](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#formulas).
- **KaTeX et xterm.js se chargent dans le navigateur,** depuis
  `cdn.jsdelivr.net`, et les scripts de xterm.js aussi depuis `unpkg.com`, pas depuis le
  relais ; aucun des deux n’est dans le paquet npm. Un navigateur sans accès à
  eux affiche les formules telles qu’écrites et la [console
  tmux](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#tmux) en texte brut, quoi que l’hôte du
  relais puisse joindre.
- **Des versions différentes fonctionnent ensemble.** La [règle du compte
  rendu](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#limits) est vérifiée par le
  relais sur lequel tourne la session démarrée : celui-ci a besoin de 0.9.26,
  et le relais de la session qui l’a démarrée peut tourner en 0.9.25.
- **Aucune nouvelle dépendance dans le paquet.** Revenir à 0.9.25 ne demande
  aucune étape sur la base de données ; voir [Revenir à
  0.9.25](#downgrade-0-9-25).

<a id="upgrade-0-9-25"></a>

### 0.9.25 <kbd>Ajouté en 0.9.25</kbd>

- **Deux migrations.** 0039 ajoute l’index de la [galerie de
  médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery) : trois tables,
  `media_items` pour les images, vidéos et fichiers de chaque message,
  `media_index_queue` pour les messages restant à indexer et
  `media_index_meta` pour sa version, et deux
  triggers sur la table des messages qui y ajoutent un message quand il est
  écrit ou modifié. 0040 ajoute les valeurs par défaut propres d’un chat d’image
  et les options d’image d’un message en file, une colonne chacune. Les deux ne
  font qu’ajouter ; aucune ne réécrit les lignes existantes. Comme avant, le
  premier démarrage d’une nouvelle version copie la base de données dans le
  [dossier des sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) avant les
  migrations.
- **La galerie se remplit en arrière-plan.** Après le premier démarrage, le
  relais indexe les messages d’avant la mise à jour, quelques-uns à la fois :
  une grande base de données prend donc un moment. Tant que ce n’est pas fini,
  la galerie dit combien il en reste : `Indexing older messages… (1250 left)`.
- **Les chats d’image ont maintenant un plafond journalier de USD 5.** Il compte
  dès le premier démarrage, sur ce que coûtent les turns d’image à partir de là.
  Si vous créez plus d’images que cela par jour, relevez le plafond ou mettez-le
  à 0 dans [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#openai)
  (Réglages → Fournisseurs → OpenAI) avant de commencer. Voir [Le plafond
  journalier](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap).
- **Un turn d’image en échec n’est plus renvoyé encore et encore.** Il coûte au
  plus deux requêtes, et la note dit s’il a pu être facturé. Voir [Quand une
  requête échoue](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-failures).
- **Les modèles d’image de Copilot disparaissent de Copilot.** Un chat Copilot
  qui était sur un modèle `gpt-image-*` ou `dall-e-*` est refusé à son message
  suivant, avec un renvoi vers un [chat OpenAI
  Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image).
- **La route d’image propre au relais n’accepte que les appels locaux.** Le
  token d’un relais appairé ne peut plus l’appeler directement, en contournant
  la file. Les agents des relais appairés utilisent `relay_tool`, comme avant.
- **Les agents voient les paramètres d’image une fois leur worker en 0.9.25.**
  Le worker de chaque session est remplacé une fois après la mise à jour, une
  dizaine de minutes après son dernier turn (voir [Les workers après une mise à
  jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle)) ; jusque-là, le
  `relay_tool` de son agent n’a ni `images` ni `image`. Un relais appairé doit
  tourner en 0.9.25 pour les [images](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#images) ;
  tout le reste fonctionne entre versions comme avant.
- **Aucune nouvelle dépendance.** Revenir à 0.9.24 ne demande aucune étape sur
  la base de données ; voir [Revenir à 0.9.24](#downgrade-0-9-24).

<a id="upgrade-0-9-24"></a>

### 0.9.24 <kbd>Ajouté en 0.9.24</kbd>

- **Le premier chat Claude ou Cursor après la mise à jour peut attendre.** Le
  nouveau relais télécharge les SDK d’agent des fournisseurs utilisés à son
  premier démarrage, en arrière-plan, une fois : environ 360–370 Mo pour
  Claude, 345–350 Mo sous macOS arm64, et 40–50 Mo pour Cursor. Un chat qui
  arrive avant affiche `Installing the … SDK` et tourne une fois le
  téléchargement terminé. Un hôte qui ne peut joindre ni le registre npm ni un
  miroir défini dans sa config npm ne peut pas faire tourner de chats Claude,
  Claude API, DeepSeek ou Cursor sur cette version. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks).
- **Les sessions encore sur le worker de 0.9.23 attendent un démarrage de
  worker.** Une session dont le worker fait encore tourner l’ancien code reçoit
  un nouveau worker avant son message suivant, si bien que le premier message
  après la mise à jour attend ce démarrage au lieu d’échouer.
- **Aucune migration.** Comme avant, le relais copie sa base de données dans le
  dossier des [sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) avant le
  premier démarrage d’une nouvelle version.
- **Revenir à 0.9.23** ne demande aucune étape pour la base de données, mais
  npm 12 doit autoriser le script d’installation de koffi, et les choix de
  modèles faits sous 0.9.24 ne reviennent pas en arrière. Voir
  [Revenir à 0.9.23](#downgrade-0-9-23).

<a id="upgrade-0-9-23"></a>

### 0.9.23 <kbd>Ajouté en 0.9.23</kbd>

- **Depuis 0.9.13 ou antérieure, copiez d’abord les données hors du paquet.** Un
  relais antérieur à 0.9.14 pouvait garder sa base de données, ses fichiers
  envoyés et sa config dans le dossier du paquet, que `npm install -g` supprime,
  et 0.9.23 ne les copie plus. Copiez `data/`, `uploads/` et `config.json` depuis
  le dossier `server` du paquet installé, `<npm root -g>/@oar-sh/oar/server`,
  dans un nouveau dossier sous `rescued-package-data` dans le dossier de
  données, par exemple `~/.oar/data/rescued-package-data/before-update/` ou,
  sous Windows, `%APPDATA%\oar\data\rescued-package-data\before-update\`.
  Le premier démarrage les reprend. À partir de 0.9.14, il n’y a rien à faire.
- **Termux, ARM 32 bits, FreeBSD : la mise à jour depuis 0.9.22 demande une fois
  `oar build-native`.** Le bouton **Update** et `oar update` de 0.9.22
  installent 0.9.23 mais ne compilent pas le binding SQLite, si bien que le
  relais s’arrête à son premier démarrage sous 0.9.23 : son journal nomme la
  commande, et la page ne joint pas le relais. Dans Termux, lancez :

  ```sh
  pkg install python clang make
  oar build-native
  oar start
  ```

  Sur ARM 32 bits et sous FreeBSD, installez plutôt Python 3, make et un
  compilateur C++ avec les paquets du système. Les mises à jour suivantes
  compilent le binding d’elles-mêmes, avant que le relais ne redémarre. Voir
  [Termux, ARM 32 bits, FreeBSD](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#build-native).
- **Linux exige glibc 2.34 ou plus récent,** par exemple Debian 12, Ubuntu 22.04
  ou RHEL 9. Le binding SQLite que better-sqlite3 13 fournit pour Linux sur x64
  et arm64 en a besoin, et un binding compilé avec `oar build-native` n’y serait
  pas utilisé. Sur un système plus ancien, un relais qui passe à 0.9.23 reste
  arrêté à son premier démarrage et demande de mettre à jour le système
  d’exploitation. Restez sur 0.9.22 jusqu’à ce que le système soit mis à jour ;
  pour revenir en arrière, voir [Revenir à 0.9.22](#downgrade).
- **Aucune migration.** Revenir à 0.9.22 ne demande aucune étape pour la base de
  données.

<a id="upgrade-0-9-22"></a>

### 0.9.22 <kbd>Ajouté en 0.9.22</kbd>

- **Deux petites migrations.** 0037 ajoute à chaque question le turn qui l’a
  posée, pour la [ligne dans ce turn](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#notebook-line).
  0038 ajoute le numéro d’ordre des réflexions et des lignes d’outils d’un turn,
  avec deux index, un sur chacune de ses deux tables, pour la
  [vue en flux](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stream-view).
  Aucune ne réécrit les enregistrements déjà présents ; les questions plus anciennes se
  présentent donc comme une ligne à la fin de leur conversation, et les turns
  plus anciens gardent la disposition groupée. Comme avant, le premier démarrage
  d’une nouvelle version copie la base de données dans le dossier des
  [sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) avant les
  migrations.
- **Chaque worker de session est remplacé une fois après la mise à jour**,
  comme en 0.9.21 : dès que sa session est inactive et que le programme de son
  agent s’est terminé, en général une dizaine de minutes après son dernier
  turn. Voir [Les workers après une mise à
  jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle). Une session Claude
  affiche le [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check) dès
  que son worker exécute 0.9.22. Rien n’est à faire.
- **Les versions mélangées fonctionnent ensemble.** Un worker 0.9.21 sur un
  relais 0.9.22 garde son rythme de 10 secondes, et un worker 0.9.22 sur un
  relais 0.9.21 émet un signal de vie toutes les 10 secondes ; voir
  [Un relais inactif](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#idle-relay). Les
  relais associés des deux versions continuent de fonctionner ensemble.
- **Aucune nouvelle dépendance.** Revenir à 0.9.21 ne demande aucune étape sur
  la base de données : cette version laisse intacts les nouvelles colonnes et
  les nouveaux index.

<a id="upgrade-0-9-21"></a>

### 0.9.21 <kbd>Ajouté en 0.9.21</kbd>

- **Chaque worker de session est remplacé une fois après la mise à jour.** Les
  workers de 0.9.20 n’indiquent aucun build : le relais les compte donc comme
  sur un build plus ancien et remplace chacun dès que sa session est inactive,
  en général une dizaine de minutes après son dernier turn. D’ici là,
  [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#about) affiche
  *M on an older build* (M sur un build plus ancien). Rien n’est à faire ;
  chaque remplacement coûte un démarrage à froid au message suivant de la
  session. Voir [Les workers après une mise à
  jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle).
- **Aucune migration ni nouvelle dépendance.** Revenir à 0.9.20 ne demande
  aucune étape sur la base de données.

<a id="upgrade-0-9-20"></a>

### 0.9.20 <kbd>Ajouté en 0.9.20</kbd>

- **Sous le service systemd, lancez `oar service install` après la mise à
  jour**, `node bin/oar.js service install` dans un checkout git, pour obtenir
  la nouvelle unité. Une unité faite à la main est signalée et conservée ;
  `oar service install --replace` met celle d’OAR à sa place, en gardant une
  copie sous le nom `oar.service.bak`. Les drop-ins dans `oar.service.d/`
  restent et continuent de s’appliquer. Voir [Les unités qu’OAR n’a pas
  écrites](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux-hand-made).
- **L’unité faite à la main d’un checkout qui ne fait que tourner dans le
  checkout n’est pas son service.** Une unité avec `WorkingDirectory=<checkout>`
  dont l’`ExecStart` ne nomme pas `<checkout>/server/server.js`, comme
  `npm start` ou un `server/server.js` relatif, est conservée comme faite à la
  main : `node bin/oar.js start` et `restart` refusent, et `status` indique
  qu’elle n’est pas destinée à ce checkout. Lancez
  `node bin/oar.js service install --replace` pour mettre l’unité d’OAR à sa place.
- **Ensuite, à un moment calme, lancez une fois `oar restart --now`.** Le
  superviseur de 0.9.19 continue de tourner jusqu’à ce que systemd redémarre
  le service. Ce redémarrage met fin une fois aux turns en cours ; après lui,
  les redémarrages les attendent. Les workers de session démarrés avant lui
  peuvent s’arrêter à ce moment, une fois ; ceux démarrés ensuite tournent dans
  des scopes à eux et continuent de tourner.
- **Le premier démarrage en 0.9.20 sauvegarde la base de données.** Après
  `oar update` ou un `git pull`, le nom de la copie porte la version en cours
  et indique `pre-update-from-unknown`, par exemple
  `oar-0.9.20-20261103-091500-pre-update-from-unknown.db`, bien qu’elle
  contienne les données de la version précédente : les versions antérieures
  n’enregistraient pas quelle version tournait sur les données. Après une mise
  à jour par le bouton **Update**, elle porte la version précédente. La copie
  a besoin de place libre pour une copie de plus de la base de données. Quand
  le disque garderait trop peu d’espace libre, ou que le dossier de sauvegarde
  contient un fichier `DO_NOT_TOUCH`, elle est sautée avec un avertissement et
  le démarrage continue ; `oar doctor` affiche le résultat. Voir [Sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup). Les sauvegardes que vous avez faites à la main auparavant
  (`copilot-pre-*`, `main-*`, `oar-pre-*`) restent où elles sont et ne sont
  jamais comptées ni supprimées.
- **Rien à faire pour le nouveau nom de la base de données.** Un relais qui
  tournait sur `copilot.db` continue de tourner dessus ; seule la base de
  données d’une nouvelle installation s’appelle `oar.db`. Pour lui donner le
  nouveau nom, à la main et relais arrêté :
  1. Faites une sauvegarde : `oar backup --reason pre-rename`.
  2. Arrêtez complètement le relais : `oar stop`, ainsi que le service systemd
     ou le démarrage automatique, pour que rien ne le relance.
  3. Vérifiez qu’aucun programme ne tient les fichiers. Sous Linux :
     `fuser copilot.db*`. Sous Windows, fermez les navigateurs de bases de
     données et les aperçus de l’Explorateur.
  4. Assurez-vous qu’aucun `oar.db-wal` ni `oar.db-shm` n’est déjà présent ;
     déplacez celui qui l’est dans un dossier à vous.
  5. Renommez `copilot.db` en `oar.db`, et `copilot.db-wal` et
     `copilot.db-shm`, s’ils sont présents, en `oar.db-wal` et `oar.db-shm`.
  6. Redémarrez le relais. `oar doctor` affiche alors `oar.db`. Vos propres
     scripts qui ouvrent `copilot.db` par son chemin doivent d’abord recevoir
     le nouveau nom.
- **Revenir à 0.9.19 sur `copilot.db` ne demande aucune étape.** Les
  migrations 0035 et 0036 ne font qu’ajouter une colonne, deux tables et un
  index. 0.9.19 ouvre la base de données telle quelle et les ignore : le
  verrou en plan uniquement d’une session ne tient donc pas sur 0.9.19, et les
  décomptes de tokens conservés jusque-là sont de nouveau là au démarrage
  suivant en 0.9.20. Les turns exécutés sur 0.9.19 ne comptabilisent aucun
  token.
- **Revenir à une version antérieure à 0.9.20 sur `oar.db`**, une nouvelle
  installation 0.9.20 ou une base renommée à la main : arrêtez complètement le
  relais, assurez-vous qu’aucun `copilot.db-wal` ni `copilot.db-shm` n’est déjà
  présent, renommez `oar.db`, `oar.db-wal` et `oar.db-shm`, ceux qui sont
  présents, en `copilot.db`, `copilot.db-wal` et `copilot.db-shm`, puis
  démarrez la version antérieure. Sans cela, la version antérieure démarre sur
  un `copilot.db` neuf et vide. De retour sur 0.9.20, celui-ci est mis de côté
  si rien n’y a été fait, et le démarrage s’arrête avec les deux noms, code de
  sortie 78, si quelque chose y a été fait ; voir
  [Deux fichiers de base de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#two-databases).
- **Après un retour à une version antérieure puis une nouvelle mise à niveau,
  lancez `oar backup` avant la mise à niveau.** Les versions antérieures à
  0.9.20 n’enregistrent pas qu’elles ont tourné : la seconde mise à niveau ne
  voit donc aucun changement de version et ne fait pas de copie.
- **Pour restaurer une sauvegarde**, voir [Restaurer une sauvegarde de la base
  de données](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#restore-backup).
- Node.js 22.13 ou plus récent suffit toujours.

<a id="upgrade-0-9-19"></a>

### 0.9.19 <kbd>Ajouté en 0.9.19</kbd>

- **Aucune migration.** Revenir à 0.9.18 ne demande aucune étape : 0.9.18 ignore `heapLimitMb`, et le dossier `diagnostics` reste tel quel.
- **Le relais a désormais une [limite de heap](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#out-of-memory)** et écrit un instantané du heap dans `diagnostics`, dans le dossier de données, quand il en approche. Un instantané contient le token d’accès et les clés d’API : ne le partagez jamais tel quel.
- **Arrêtez `oar` puis redémarrez-le une fois après la mise à jour.** Le processus qui démarre et surveille le relais garde le code avec lequel il a démarré : un redémarrage par la mise à jour, depuis l’interface web ou avec `oar restart` sans le service systemd ne redémarre que le relais qu’il contient. Tant que ce processus n’a pas démarré sur 0.9.19, le relais tourne sans la limite de heap, sans `heapLimitMb` et sans l’instantané du heap, et un relais à court de mémoire reste toujours arrêté. Avec le service systemd de Linux, lancez `oar restart` ; sinon `oar stop`, puis `oar start`. Pour un relais démarré par `oar copilot`, terminez cette session et relancez-la.
- **Les sessions d’agents démarrées avant 0.9.19 gardent leur liste de fournisseurs.** Leurs workers continuent de tourner pendant la mise à jour, avec le `relay_tool` avec lequel ils ont démarré. Cette liste est celle de 0.9.19, donc rien ne change pour l’instant ; il lui manque les fournisseurs qu’une mise à jour ultérieure ajoute, jusqu’à ce que le worker de la session redémarre, par exemple après **☠️ Kill session** dans le menu `⋯`.
- Node.js 22.13 ou plus récent suffit toujours.

<a id="upgrade-0-9-18"></a>

### 0.9.18 <kbd>Ajouté en 0.9.18</kbd>

- **Les migrations 0031 à 0034** s’exécutent d’elles-mêmes au premier
  démarrage : 0031 marque chaque message en file avec son fournisseur, 0032
  ajoute les colonnes du [sélecteur de facturation](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing),
  et 0033 et 0034 ajoutent les tables de la [carte de consommation
  Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#usage-card). Une version plus ancienne
  ignore les nouvelles colonnes et tables. Les deux déclencheurs que 0031 pose
  sur la table de la queue continuent d’y renseigner sa nouvelle colonne, ce qui
  ne fait aucun mal.
- **L’outil d’agent s’appelle désormais `relay_tool`.** Si vos propres
  instructions, règles de permission ou hooks nomment `remote_relay` ou
  `mcp__relay__remote_relay`, remplacez-les par `relay_tool` ou
  `mcp__relay__relay_tool`. Voir [Le
  nom](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#name).
- **Avant de revenir à 0.9.17, repassez sur Subscription (Abonnement) les chats
  Claude qui utilisent la clé Claude API.** 0.9.17 ne connaît pas Claude API :
  elle rattache à Copilot un chat d’un fournisseur qu’elle ne connaît pas, si
  bien qu’un chat laissé sur la clé y tourne comme un chat Copilot. Cela inclut
  un chat qui a démarré sur l’abonnement puis est passé à la clé.
- **Revenir à 0.9.17 réactive les hooks dans les chats DeepSeek.** Ils
  exécutent de nouveau les hooks et la ligne d’état de leurs dossiers de
  réglages ; voir
  [Les réglages du dossier ne peuvent pas rediriger DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#settings-pin).
- Node.js 22.13 ou plus récent suffit toujours.

<a id="upgrade-0-9-17"></a>

### 0.9.17 <kbd>Ajouté en 0.9.17</kbd>

- **Les migrations 0024 à 0030** ajoutent les tables de la [carte de
  consommation DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#usage-card) : les dépenses par
  modèle et par jour, le solde par rapport auquel elle mesure et, dans 0030, les
  chiffres d’un [export de consommation
  importé](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#import-usage-export). Elles s’exécutent
  d’elles-mêmes au premier démarrage, y compris sur un relais qui n’utilise
  jamais DeepSeek, et ne touchent aucune table qu’utilise une version plus
  ancienne. Une version plus ancienne les ignore.
- **Un token de connexion Claude dans l’environnement du relais
  (`CLAUDE_CODE_OAUTH_TOKEN`) n’atteint que les workers Claude et Claude Cloud.**
  Les workers Copilot, OpenAI, Cursor, Grok et DeepSeek sont démarrés sans lui,
  avec ou sans tmux. Voir [Quelles variables atteignent les
  agents](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#workers).
- **`ANTHROPIC_API_KEY` et `ANTHROPIC_AUTH_TOKEN` dans l’environnement du relais
  n’atteignent aucun worker.** Les chats Claude qui tournaient avec une telle
  clé tournent désormais avec la connexion Claude de l’hôte. Si l’hôte n’en a
  pas, connectez-vous avec [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#relogin) (Se
  reconnecter) sous **Settings → Providers → Claude** (Réglages → Fournisseurs →
  Claude). Voir [Variables d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#claude).
- **Un relais démarré depuis une session Claude Code ne transmet plus cette
  session à ses workers.** Ses variables sont retirées pour chaque worker, y
  compris sous un serveur tmux qui les porte encore. Vos propres réglages
  `CLAUDE_CODE_*` restent. Voir [Quelles variables atteignent les
  agents](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#workers).
- **Une session qui rejoint un groupe que vous avez ordonné à la main arrive en
  premier** dans le groupe, et non plus en dernier. Voir [Groupes de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#order).
- Node.js 22.13 ou plus récent suffit toujours, et aucun réglage ni aucune clé
  de `config.json` n’a besoin d’être modifié.

<a id="upgrade-0-9-16"></a>

### 0.9.16 <kbd>Ajouté en 0.9.16</kbd>

- **Trois migrations de base de données** s’exécutent d’elles-mêmes au premier
  démarrage : 0019 pour les [options d’abonnement](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#subscribe-options)
  et les prompts propres à l’agent qui surveille, 0020 pour l’interrupteur [**Agents in this
  conversation may start sessions**](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#may-create) (Les agents de cette
  conversation peuvent démarrer des sessions) et 0021 pour savoir quels
  [groupes de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#agents) un agent a créés, et quels groupes à vous un agent a vidés.
  Elles ne font qu’ajouter des colonnes et une table. Revenir à une version plus
  ancienne ne demande aucune modification des données : elle les ignore, garde
  la règle à un seul niveau et supprime un groupe vide à son démarrage, comme
  avant.
- **La migration 0022** ajoute la table des [prompts planifiés](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29), avec l’origine
  des messages de chaque planification (`origin_json`, avec leurs sauts) et le
  moment où un déclenchement a été retenu pour vous (`held_since`). Elle
  s’exécute d’elle-même au premier démarrage, en même temps que 0019 à 0021.
- **La migration 0023** ajoute la table des [questions non bloquantes](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29)
  (`relay_asks`). Elle s’exécute aussi d’elle-même au premier démarrage. Une
  version plus ancienne l’ignore.
- **Les abonnements qui prennent `question_asked`** reçoivent désormais aussi
  `question_answered`, votre réponse à une question.
- **Le garde-fou anti-boucle ne compte comme vôtres que vos propres messages.**
  Avant 0.9.16, un événement du relais, la relance après une limite
  d’utilisation ou la note après un redémarrage remettait à zéro le compte des
  prompts qu’un agent peut envoyer à d’autres agents avant qu’on vous demande,
  si bien que deux agents qui se surveillaient l’un l’autre pouvaient continuer
  sans vous. Désormais, seul un message que vous écrivez le remet à zéro, et les
  agents pris dans une telle boucle vous demandent plus tôt. Voir
  [les règles](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#rules).
- **Agents qui passent des arguments qu’une action ne prend pas :**
  `create_session` et `update_session` refusent désormais l’appel et ne changent
  rien ; les autres actions s’exécutent toujours et les nomment dans `ignored`.
  Voir [Actions](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#actions).
- **Un agent qui surveille et attendait la réponse à son propre prompt** ne
  reçoit plus, en plus, le `turn_end` de ce turn sous forme d’événement.
- Node.js 22.13 ou plus récent suffit toujours, et aucun réglage ni aucune clé
  de `config.json` n’a besoin d’être modifié.

<a id="upgrade-0-9-15"></a>

### 0.9.15

- **Depuis 0.9.14 avec une tâche de démarrage automatique faite à la main sous
  Windows :** passer au mode « au démarrage » dans 0.9.14 pouvait supprimer une
  tâche existante du même nom (`oar-relay`, ou celle d’avant le renommage) sans
  en faire de copie. 0.9.15 conserve une telle tâche et demande `--replace`, qui
  en enregistre d’abord une copie. Si une de vos tâches a déjà disparu, OAR n’en
  a aucune copie.
- **Changer de mode de démarrage automatique ne remplace plus rien de ce qu’OAR
  n’a pas créé.** Une tâche de démarrage ou un lanceur modifié à la main, une
  tâche créée par quelqu’un d’autre, la tâche de démarrage d’avant le renommage
  et une entrée du dossier Démarrage faite à la main bloquent désormais le
  changement, dans l’interface web comme dans `oar autostart`, là où 0.9.14 les
  remplaçait. `oar autostart <mode> --replace` les remplace en gardant une copie
  de chacun. Voir
  [Entrées qu’OAR n’a pas créées](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-hand-made).
- **Nouvelles commandes :** `oar autostart` et `oar uninstall`, et `oar setup`
  demande le mode de démarrage automatique sous Windows. Voir [La commande oar](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#autostart).
- **Le paquet est plus petit :** les README pour développeurs, `server/README.md`
  avec l’API HTTP et celui de l’extension du relais web, n’y sont plus. Ils sont
  dans le [dépôt sur GitHub](https://github.com/oar-sh/oar).
- Node.js 22.13 ou plus récent suffit toujours, et aucun réglage ni aucune clé
  de `config.json` n’a besoin d’être modifié.

<a id="upgrade-0-9-14"></a>

### 0.9.14

> [!WARNING]
> **Démarrage automatique Windows, ou relais lancé par un simple gh copilot : sauvegardez d’abord vos données**
>
> Avant 0.9.14, un relais démarré par le démarrage automatique de Windows, ou par
> un simple `gh copilot` après que `oar copilot` avait installé son extension,
> tournait sur la base de données et les fichiers envoyés *à l’intérieur du paquet
> installé*, et `npm install -g` les supprime avec l’ancienne version. Un relais
> que vous n’avez démarré qu’avec `oar start`, `oar restart` ou le service Linux
> tournait déjà sur le dossier de données d’OAR et n’a besoin d’aucune des étapes
> ci-dessous.

0.9.14 copie d’abord ces données, pendant l’installation, dans
`rescued-package-data/<time>/` du dossier de données d’OAR (`%APPDATA%\oar\data`,
`~/.oar/data`), et le relais reprend la copie à son démarrage suivant. npm 10
et 11 exécutent cette copie (11.21 avec un avertissement), et si elle échoue, ils
remettent l’ancienne version avec ses données. npm 12 la saute, sauf si
`@oar-sh/oar` est autorisé : l’installation réussit alors et les anciennes
données sont perdues. Avec `strict-allow-scripts`, npm 11 et 12 refusent
l’installation et ne changent rien. Une entrée `allow-scripts` dans `.npmrc`
n’aide ni le bouton **Update** ni `oar update` de 0.9.13, car leur propre
`--allow-scripts` la remplace. Par sécurité, faites cette mise à jour à la main :

1. Fermez toutes les sessions `gh copilot` (leur extension redémarre le relais),
   puis lancez `oar stop` et attendez que `oar status` indique qu’il ne tourne
   pas. Si le `oar stop` de 0.9.13 n’arrête pas un relais démarré par le lanceur
   du démarrage système, arrêtez le relais avant d’installer : mettez fin à ses
   processus dans le Gestionnaire des tâches (node.exe qui fait tourner OAR).
2. Lancez `npm root -g` et ouvrez `<that folder>/@oar-sh/oar/server` (en général
   `%APPDATA%\npm\node_modules\@oar-sh\oar\server`). Copiez **les deux** dossiers
   `data` et `uploads`, avec tous leurs fichiers, en lieu sûr.
3. Mettez à jour en autorisant les scripts d’installation de npm :
   `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   Ne mettez jamais à jour avec `--ignore-scripts` : cette option saute la copie
   et les modules natifs (better-sqlite3, koffi), et le relais ne peut plus
   démarrer ensuite.
4. Avant de démarrer le relais, recopiez les deux dossiers dans le même dossier
   `server`.
5. Lancez `oar start`. Dans `relay-console.log`, dans le dossier `logs` d’OAR,
   cherchez `[data] Brought over the database …` : vos conversations devraient
   être revenues. Une base de données qui se trouvait déjà dans le dossier de
   données d’OAR est conservée dans `backups/<time>/` du dossier OAR
   (`%APPDATA%\oar`, `~/.oar`). Le dossier repris garde sa base sous le nom
   `copilot.db.adopted-<time>` ; les autres dossiers examinés gardent la leur
   sous le nom `copilot.db.older-<time>`. Rien n’est supprimé.
6. Si le relais s’arrête avec `[data] Not starting: each database has changes
   newer than the other's`, les deux contiennent du travail. La ligne nomme les
   deux dossiers ; l’un peut se trouver sous `rescued-package-data/<time>/data`.
   Choisissez celui à garder, déplacez les fichiers `copilot.db`, `copilot.db-wal`
   et `copilot.db-shm` de l’autre dans un dossier à vous (ne les supprimez pas),
   puis relancez `oar start`.
7. Si vous avez déjà mis à jour sans sauvegarder et que rien n’a été copié, OAR
   ne peut pas récupérer la base de données depuis le paquet.

Aussi dans 0.9.14 :

- **Un relais qui ne peut pas tourner sur ses données s’arrête avec le code de
  sortie 78** : quand un autre relais détient son verrou, quand deux bases de
  données contiennent chacune du travail plus récent, ou quand son dossier de
  données ou d’envoi ne peut pas être créé. La ligne avant la sortie dit lequel
  de ces cas se présente et ce qu’il faut faire. Une unité systemd écrite par
  `oar service install` de 0.9.14 ne le redémarre pas ; relancez
  `oar service install` pour obtenir cette unité. Voir
  [Un relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock).
- **Une grande base de données met plusieurs minutes à être reprise.** Le relais
  journalise sa taille, la progression au moins une fois par minute et la durée
  de chaque étape, et `oar start` indique entre-temps qu’il est toujours en train
  de la reprendre. Ne démarrez pas un second relais.
- **Le démarrage automatique Windows** attend désormais jusqu’à 5 minutes
  `%TEMP%` et le lecteur de données, et le premier démarrage après la mise à
  jour met à niveau une entrée ou un lanceur générés. Voir
  [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-data).
- **Les stockages d’agents Cursor** passent dans `cursor-agents` du dossier de
  données, et **les fichiers envoyés suivent `dataDir`** ; les fichiers envoyés
  qu’une version antérieure a laissés dans `server/uploads` ou dans `uploads/`
  du dossier d’état sont toujours lus là où ils sont. Voir
  [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#outside).
- Node.js 22.13 ou plus récent suffit toujours.

<a id="upgrade-0-9-13"></a>

### 0.9.13

- **La migration 0018** ajoute la table qui conserve les consoles de tâche
  d’un redémarrage du relais à l’autre, et s’exécute d’elle-même au premier
  démarrage. Les lignes terminées que le relais d’avant cette mise à jour
  gardait en mémoire sont perdues une dernière fois au redémarrage vers cette
  version. Node.js 22.13 ou plus récent suffit toujours.
- **Nouveaux réglages** dans **Settings → General** : **Ask after a queued relay
  restart has waited** (30 minutes par défaut) et **After a relay restart,
  tell interrupted sessions to carry on** (Après un redémarrage du relais,
  demander aux sessions interrompues de continuer), désactivé par défaut. Une
  nouvelle notification, **Queued relay restart waited its maximum time** (Le
  redémarrage du relais en file a attendu le délai maximal), est activée par
  défaut. Voir [Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) et [Quand
  l’attente est longue](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#max-wait).
- **Agents qui surveillent :** un abonnement qui n’a nommé aucun événement
  laisse désormais de côté les commandes shell qui se sont bien terminées ; les
  subagents terminés et les échecs le réveillent toujours. Un abonnement qui a
  nommé ses événements les garde. Nommez `task_finished` pour recevoir chaque fin
  de tâche. Voir [Les événements par défaut](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#default-events).
- **Les scripts qui publient un message sans modèle** dans une conversation
  existante reçoivent désormais le modèle, l’effort et le mode propres à la
  conversation au lieu du premier modèle du relais, ou un `409` avec le code
  `CONVERSATION_MODEL_UNAVAILABLE` quand ce modèle a quitté le catalogue. Voir
  [Modèles et raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#agents).
- **Les agents qui passent un modèle** à `relay_tool` doivent utiliser un id que
  la cible liste ; un id inconnu est désormais refusé avec
  `REMOTE_RELAY_UNKNOWN_MODEL`. Voir
  [Quels modèles sont acceptés](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#models).

<a id="upgrade-0-9-12"></a>

### 0.9.12

- **La migration 0017** ajoute deux index pour l’historique des longues
  conversations et s’exécute d’elle-même au premier démarrage. Node.js 22.13 ou
  plus récent suffit toujours, et aucun réglage ni aucune clé de `config.json`
  n’a besoin d’être modifié.
- **Deux nouveaux réglages** dans **Settings → General** : **Mark a background
  task as quiet after** (Marquer une tâche de fond comme silencieuse après),
  10 minutes par défaut, pour le relais, et **Messages kept per conversation
  for switching back** (Messages conservés par conversation pour y revenir),
  200 par défaut, dans chaque navigateur. Voir
  [Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general).
- **Les commandes de fond de Claude** peuvent tourner 2 heures par défaut, et
  jusqu’à 8 quand Claude le demande : **Settings → Providers → Claude → Claude
  background command limit** (Réglages → Fournisseurs → Claude → Limite des
  commandes de fond Claude). OAR définit désormais `BASH_DEFAULT_TIMEOUT_MS`,
  `BASH_MAX_TIMEOUT_MS` et `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` pour ses
  sessions Claude, si bien que les valeurs de ces variables dans l’environnement
  du relais ne s’appliquent plus. Voir
  [Limite des commandes de fond](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#background-limit).
- **Les sessions qui tournent pendant la mise à jour** gardent leur agent
  jusqu’à son prochain démarrage, et n’affichent d’ici là aucune sortie dans la
  console d’une commande. Voir [Sessions qui tournaient](#sessions).

<a id="upgrade-0-9-11"></a>

### 0.9.11

- **Derrière un proxy inverse sur une autre machine, définissez `trustProxy` et
  `allowedOrigins`.** 0.9.11 est la première version qui vérifie l’origine de
  la connexion en direct et qui ne lit l’adresse du client, l’hôte et le schéma
  dans les en-têtes `X-Forwarded-*` que si le proxy est de confiance. Un proxy
  ou un tunnel sur la machine du relais est déjà de confiance. Pour un proxy sur
  une autre machine, ou un proxy qui réécrit l’en-tête `Host`, ajoutez les deux
  clés à `config.json` et redémarrez le relais. Sans elles, la page se charge
  mais ne reçoit aucune mise à jour en direct, et tous les clients partagent
  l’adresse du proxy et son blocage de connexion. Voir
  [Un proxy sur une autre machine](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#other-host).
- **Dix tokens erronés depuis une même adresse en une minute reçoivent `429`**
  jusqu’à la fin de la minute. Les requêtes venant de la machine du relais que
  rien n’a relayées ne sont jamais comptées. Voir
  [Les protections à la connexion](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#protections).
- **`?token=` ne fonctionne que sur l’adresse de la page.** Les scripts qui
  récupèrent des adresses d’API, de fichier ou de ressource avec `?token=`
  doivent envoyer `Authorization: Bearer <token>` à la place, ou le cookie ; un
  client Socket.IO le passe comme `auth.token`. Voir
  [Les façons de le présenter](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#present).
- **Restart web relay, l’annulation d’un redémarrage en file et Empty queue
  (Vider la file) n’ont besoin que du token**, depuis n’importe quel appareil
  connecté. Le socket du worker de session et l’exécution des opérations d’image
  ne répondent qu’aux requêtes de la machine du relais qu’aucun tunnel ni proxy
  n’a relayées. Voir
  [Les points d’accès réservés à la machine du relais](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#localhost-only).
- **Quatre migrations de base de données** (aperçus, groupes de sessions, place
  dans un groupe, journal d’accès des partages) s’exécutent d’elles-mêmes au
  premier démarrage. Node.js 22.13 ou plus récent suffit toujours.
- **Les dépendances sont épinglées.** Les paquets qu’OAR utilise directement,
  dont les SDK Claude, Copilot et Cursor, sont installés dans les versions
  exactes avec lesquelles cette version d’OAR a été testée ; une version plus
  récente arrive avec une mise à jour d’OAR.

<a id="changelog"></a>

## Ce qui a changé

Le journal des modifications se trouve sur [oar.sh](https://oar.sh/fr/#changelog) et dans le
dépôt sous le nom `CHANGELOG.md`. Chaque version a aussi des notes de version sur
GitHub, que le lien **release notes** de **Settings → General** ouvre. Les étapes
qu’une mise à jour attend de vous figurent sous *Upgrade notes* (Notes de mise à
niveau) dans l’entrée d’une version, quand elle en a.

<a id="troubleshooting"></a>

## Si ça ne marche pas

| Ce que vous voyez | Que faire |
|---|---|
| La vérification ne trouve rien | Appuyez sur **Check for updates** et lisez la ligne à côté. `Update check failed — the update server could not be reached` signifie que l’hôte du relais n’a pas reçu de réponse d’oar.sh en 5 secondes ; vérifiez son réseau et son proxy. `Never checked.` après avoir appuyé signifie la même chose |
| L’interrupteur et le bouton sont désactivés | `OAR_NO_UPDATE_CHECK=1` est défini pour le relais. Retirez-le et redémarrez le relais, ou utilisez `oar update --to <version>` |
| `Could not fetch <url>.` depuis `oar update` | Le terminal ne peut pas joindre le manifeste, ou `OAR_UPDATE_MANIFEST_URL` est erroné. Essayez `oar update --to <version>` |
| La mise à jour échoue avec une erreur de droits (`EACCES`) | npm ne peut pas écrire dans le dossier où se trouve le paquet. N’utilisez pas `sudo`. Lancez l’installateur sous macOS ou Linux, ou donnez à votre utilisateur un dossier npm global qui lui appartient ; voir [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#npm) |
| La mise à jour a tourné mais le relais n’est pas revenu | Le redémarrage attend les turns en cours ; cherchez la bannière, puis attendez ou annulez le redémarrage. Si le relais est arrêté, démarrez-le avec `oar start` et lisez le journal dans le [dossier des journaux](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs) du relais |
| La version est inchangée après une mise à jour | La ligne `Update to <version> did not apply.` et le journal en dessous disent pourquoi. Lancez `oar update` depuis un terminal, ou `oar update --to <version>`, et suivez la sortie de npm |
| `oar update` indique `Already up to date` sur une beta que vous voulez quitter | Utilisez `oar update --to <stable version>` |
| `Update failed: @oar-sh/oar@<version> is installed, but its SQLite binding did not build …` | <kbd>Ajouté en 0.9.23</kbd> Termux, ARM 32 bits ou FreeBSD : les outils de compilation manquent ou la compilation a échoué. Le relais continue de tourner. Installez Python 3, make et un compilateur C++, sous Termux avec `pkg install python clang make`, lancez `oar build-native`, puis redémarrez le relais |
| <kbd>Ajouté en 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (…)`, ou de `oar update` `Not updated to <version>: its SQLite binding could not be built here (…).` | Termux, ARM 32 bits ou FreeBSD : un outil de compilation manque. Rien n’a été installé et le relais continue de tourner. Installez ce que le message nomme (node-gyp avec `npm install -g --ignore-scripts node-gyp` ; Python 3, make et un compilateur C++, sous Termux `pkg install python clang make`), puis mettez à jour de nouveau |
| <kbd>Ajouté en 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (…)`, ou de `oar update` `Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.` | Le binding de la nouvelle version n’a pas compilé et son better-sqlite3 diffère de celui en cours d’exécution ; la version en cours a donc été réinstallée avec son binding, et le relais continue de tourner. La sortie de la compilation est dans l’**Update log**. Corrigez ce qu’elle nomme, puis mettez à jour de nouveau |
| **Update** est absent | Le relais tourne depuis un checkout git, la mise à jour a été ignorée, ou aucune version plus récente n’est encore connue. Appuyez d’abord sur **Check for updates** |
| Après la mise à jour, un chat Claude ou Cursor affiche `Installing the … SDK` | <kbd>Ajouté en 0.9.24</kbd> Le relais télécharge une fois le SDK d’agent de la nouvelle version. Le message part une fois le téléchargement terminé. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#agent-sdks) dans Dépannage |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/updates/">oar.sh/fr/docs/updates/</a>. Les modifications faites ici sont écrasées.</sub>
