<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Files-and-folders) · [Deutsch](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR garde tout ce qui lui appartient dans un seul dossier, le dossier d’état :
le fichier de config, la base de données avec vos conversations, les journaux
et les [fichiers envoyés](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#attachments). Cette page
indique où se trouve ce dossier, ce qu’il contient, quelles parties vous pouvez
supprimer, lesquelles contiennent des secrets et ce que le relais supprime de
lui-même. Certaines données ne sont pas du tout dans le dossier d’état : chaque
fournisseur garde ses propres données de session et ses connexions dans ses
propres dossiers.

<a id="state-folder"></a>

## Le dossier d’état

| Installation | Dossier d’état |
|---|---|
| Installateur ou `npm install -g`, macOS, Linux et WSL | `~/.oar` |
| Installateur ou `npm install -g`, Windows | `%APPDATA%\oar` |
| Installation globale avec `OAR_STATE_ROOT` défini | le dossier qu’elle indique |
| Checkout git | dans le checkout : `server/config.json`, `server/data/`, `server/uploads/`, `server/logs/`, <kbd>Ajouté en 0.9.20</kbd> `server/backups/` |

`npm install -g` et `oar update` remplacent le paquet mais ne touchent jamais
au dossier d’état. `OAR_STATE_ROOT` doit être défini dans chaque shell où vous
lancez `oar`, sinon la commande cherche dans le dossier par défaut ; voir
[Variables d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29). [`oar doctor`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#doctor)
affiche les chemins utilisés : le dossier d’état, le fichier de config, la base
de données et sa taille, et <kbd>Ajouté en 0.9.20</kbd> le dossier de sauvegarde avec les sauvegardes qu’il contient. Les mêmes chemins sont listés pour chaque installation
dans [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#files).

Trois variables d’environnement déplacent des parties isolées :
`COPILOT_WEB_RELAY_CONFIG` le fichier de config, `COPILOT_WEB_RELAY_DATA_DIR`
le dossier de données (base de données, verrou et fichiers envoyés) et
`COPILOT_WEB_RELAY_LOG_DIR` le dossier des journaux. <kbd>Ajouté en 0.9.24</kbd>
`OAR_SDK_DIR` déplace le [dossier des SDK d’agent](#sdks). Dans `config.json`, la clé
`dataDir` déplace aussi le dossier de données ; la variable d’environnement
l’emporte. Un `dataDir` relatif part du dossier de `config.json`.

<kbd>Ajouté en 0.9.14</kbd> Les fichiers envoyés suivent aussi le dossier de données :
`<dataDir>/uploads`. Les fichiers envoyés que des versions antérieures ont
laissés dans `server/uploads`, ou qu’une migration a copiés dans le dossier
`uploads/` du dossier d’état, sont toujours lus là, sur place.

<kbd>Ajouté en 0.9.14</kbd> Le relais d’une installation globale tourne sur le dossier de
données du dossier d’état, quelle que soit la façon dont il est démarré :
`oar start`, le service Linux, les deux modes de démarrage automatique de
Windows et, avant 0.9.28, un simple `gh copilot` avec l’extension d’OAR. Un `dataDir` dans
`config.json` qu’utilisait un ancien relais en démarrage automatique est copié
une fois, puis laissé tel quel.

> [!WARNING]
> **Avant 0.9.14 : démarrage automatique Windows et gh copilot**
>
> Jusqu’à 0.9.13, les deux entrées de démarrage automatique de Windows, et le
> relais démarré par un simple `gh copilot`, ne définissaient que le fichier de
> config (`gh copilot` même pas). Un relais démarré par eux gardait sa base de
> données, son fichier de verrou, ses fichiers envoyés et ses journaux dans
> `server\data`, `server\uploads` et `server\logs`, à l’intérieur du dossier du
> paquet installé, que `npm install -g` et `oar update` remplacent. La mise à
> jour vers 0.9.14 copie ces données avant que npm ne les supprime ; voir la
> [note de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14).

Sous macOS et Linux, le relais rend le dossier de données lisible par vous
seul (mode 700), et le fichier de config et les fichiers de la base de données
accessibles au seul propriétaire (mode 600).

<a id="migrate"></a>

### Déplacer une ancienne installation

Avant le renommage du projet, l’état se trouvait dans le dossier `server/`
d’un checkout git, et le fichier de config et les journaux du lanceur d’un
checkout dans `~/.config/copilot-remote` (`$XDG_CONFIG_HOME/copilot-remote`
quand cette variable est définie ; Windows : `%LOCALAPPDATA%\copilot-remote`).
Une installation globale copie une fois le fichier de config et les journaux de
ce dossier dans le dossier d’état, lors de son premier `oar setup` (avant
0.9.28, aussi `oar copilot`). `oar start` ne migre pas. Pour importer l’état d’un checkout,
base de données comprise :

```bash
oar setup --migrate-from /home/dev/projects/old-oar
```

Le dossier est le checkout lui-même, pas son dossier `server/`. Ce qui se passe :

- La commande copie la base de données (avec ses fichiers `-wal` et `-shm`),
  le fichier de config, les stockages d’agents Cursor qui se trouvaient dans
  `data/` (seulement s’il y avait une base de données), le dossier `uploads` et
  le dossier `logs` s’il fait 50 Mo ou moins.
- Elle ne modifie jamais la source. Supprimez vous-même l’ancien dossier quand
  le résultat vous convient.
- Elle refuse tant qu’un relais tourne encore depuis la source, et le signale.
- Elle vérifie la copie avant de la valider : la base de données doit passer le
  contrôle d’intégrité de SQLite et contenir le même nombre de conversations et
  de messages. Sinon, elle supprime ce qu’elle a copié, <kbd>Ajouté en 0.9.14</kbd> et non
  plus tout le dossier d’état, et laisse un message.
- <kbd>Ajouté en 0.9.14</kbd> Elle n’écrase jamais rien. Un `config.json` déjà présent dans
  le dossier d’état est conservé. La base de données vide créée par le relais
  d’un installateur est déplacée dans `backups/` (arrêtez d’abord le relais :
  `oar stop`) ; une base de données qui contient des conversations la fait
  refuser, et elle indique quoi faire à la place. Pendant qu’elle copie une
  base de données, elle détient le verrou du relais, si bien qu’aucun relais ne
  démarre dessus entre-temps.
- Elle écrit un reçu dans `backups/MIGRATION.md` et un fichier marqueur
  `.migrated` dans le dossier d’état.

> [!NOTE]
> **Après l’installateur <kbd>Ajouté en 0.9.14</kbd>**
>
> Le marqueur n’est écrit qu’après une vraie copie, et un dossier que vous
> indiquez avec `--migrate-from` est toujours migré, avec une ligne qui dit ce
> qui a été copié ou pourquoi rien ne l’a été. L’option fonctionne donc aussi
> après qu’un installateur a lancé `oar setup`. Le même dossier une seconde fois
> indique seulement qu’il est déjà migré. Avant 0.9.14, le premier `oar setup` ou
> `oar copilot` écrivait le marqueur même sans rien à importer, et un
> `--migrate-from` ultérieur ne faisait rien, sans un mot.

<kbd>Ajouté en 0.9.14</kbd> Les fichiers envoyés migrés arrivent dans `data/uploads/`, où
le relais les lit, et les stockages d’agents Cursor dans `data/cursor-agents/`,
que le relais lit par défaut. Les fichiers envoyés qu’une migration antérieure
a laissés dans le dossier `uploads/` du dossier d’état sont fusionnés dans
`data/uploads/` au démarrage suivant du relais ; rien n’est écrasé ni supprimé.
Les dossiers liés par lien symbolique dans le checkout sont copiés comme de
vrais dossiers.

<a id="contents"></a>

## Ce qu’il contient

Les chemins sont relatifs au dossier d’état. « Supprimable sans risque »
signifie que le relais fonctionne ensuite ; cela ne dit rien de ce que vous
perdez.

| Chemin | Ce qu’il contient | Supprimable sans risque ? |
|---|---|---|
| `config.json` | Le port, l’accès, les minuteurs et, en option, les tunnels et les aperçus. <kbd>Ajouté en 0.9.27</kbd> Aucun token. Voir [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) | Arrêtez d’abord le relais. `oar setup` en écrit un nouveau. Les réglages de tunnel qu’il contient sont perdus |
| `data/relay-secrets.json` | <kbd>Ajouté en 0.9.27</kbd> Le hash du token du relais et la clé à partir de laquelle le relais fabrique les tokens d’agent. Lisible par vous seul. Voir [Le token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#relay-token) | Non. Sans lui, le relais crée un nouveau token du relais et une nouvelle clé d’agent à son prochain démarrage ; `oar setup --new-token` dans un terminal vous donne alors un token que vous pouvez voir. Un fichier que le relais ne peut pas lire bloque son démarrage (code de sortie 78) |
| `data/oar.db`, ou `data/copilot.db` | La base de données : vos conversations et vos réglages. <kbd>Ajouté en 0.9.20</kbd> Celle d’une nouvelle installation est `oar.db` ; une installation antérieure à 0.9.20 garde `copilot.db`. Voir [La base de données](#database) | Non : c’est votre historique. Sauvegardez-la d’abord |
| `data/oar.db-wal`, `data/oar.db-shm` | Le journal d’écriture anticipée de la base de données et son index, présents pendant que le relais tourne. Avec `copilot.db`, ce sont `copilot.db-wal` et `copilot.db-shm` | Jamais seuls. Supprimez-les uniquement avec leur base de données |
| `data/db-backups.json` | <kbd>Ajouté en 0.9.20</kbd> La liste des sauvegardes que le relais a écrites lui-même, et le résultat de la dernière. Voir [Sauvegardes](#backup) | Oui, mais les sauvegardes qu’elle liste ne sont alors plus jamais supprimées par rotation ; elles restent |
| `data/copilot.db.older-<time>` | <kbd>Ajouté en 0.9.20</kbd> Un `copilot.db` que le relais a mis de côté parce qu’un `oar.db` à côté de lui était plus récent, ou qu’il ne contenait aucun travail. Voir [Deux fichiers de base de données](#two-databases) | Une fois que vous êtes sûr de ne plus en avoir besoin |
| `data/uploads/<sha256>` | Un fichier par pièce jointe envoyée ou collée, nommé d’après son hash SHA-256, si bien qu’un même fichier n’est stocké qu’une fois. Un fichier `<sha256>.<pid>.<number>.tmp` existe pendant l’écriture d’un envoi | Pas à la main : la base de données renvoie à ces fichiers, et une conversation qui en utilisait un affiche une pièce jointe manquante. Le relais supprime ceux qui ne servent plus, voir [Rétention](#retention) |
| `data/relay-server.lock` | Le verrou « un relais par dossier », voir [Un relais par dossier de données](#lock) | Seulement quand aucun relais ne tourne |
| `data/tmp/` | <kbd>Ajouté en 0.9.46</kbd> Les fichiers temporaires de SQLite, sur le disque de la base de données plutôt que dans le dossier temporaire du système, pour qu’un lecteur TEMP plein ou absent ne fasse pas échouer les écritures dans la base. Les fichiers laissés par une exécution précédente sont supprimés au démarrage | Seulement quand aucun relais ne tourne ; le relais supprime lui-même ce qui reste |
| `data/cursor-agents/` | <kbd>Ajouté en 0.9.14</kbd> Un dossier par conversation Cursor : l’état de son agent. Voir [Hors du dossier d’état](#outside) | Pas tant que vous utilisez Cursor : une conversation privée de son stockage reçoit un nouvel agent |
| `data/deepseek-claude/` | <kbd>Ajouté en 0.9.17</kbd> L’état Claude Code des chats [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session) : les fils de conversation et les dossiers de session sous `projects/`, ce que laisse chaque processus Claude Code (`sessions/`, `session-env/`, `shell-snapshots/`), les réglages propres à Claude Code, et `oar-cli-starts.json`, le registre que tient le relais de chaque démarrage de Claude Code, qui sert lors d’une suppression à trouver les bons instantanés de shell. Aucune connexion Claude. Lisible par vous seul (mode 700 sous macOS et Linux). Supprimer une conversation DeepSeek supprime sa part, voir [Rétention](#retention) | Pas tant que vous utilisez des chats DeepSeek : leurs sessions Claude Code sont ici. Le worker recrée le dossier à son démarrage |
| `data/diagnostics/` | <kbd>Ajouté en 0.9.19</kbd> Les instantanés du heap (`*.heapsnapshot`) que le relais écrit quand son heap approche de sa limite, voir [Le relais a manqué de mémoire](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#out-of-memory). Lisibles par vous seul (mode 700 sous macOS et Linux). Un instantané contient les clés d’API et tout identifiant que le relais avait en mémoire | Oui. Le relais ne supprime jamais les instantanés : supprimez chacun une fois lu |
| `data/rescued-package-data/<time>/` | <kbd>Ajouté en 0.9.14</kbd> Les données qu’une version antérieure à 0.9.14 gardait dans le paquet, copiées là par la mise à jour avant que npm ne le supprime. Le relais les reprend à son démarrage suivant. <kbd>Ajouté en 0.9.23</kbd> Plus rien n’y écrit, car le paquet n’a pas de script d’installation ; une copie qu’une mise à jour antérieure ou vous-même y avez placée est toujours reprise au démarrage suivant. Voir [Notes de mise à niveau pour 0.9.23](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-23) | Une fois que le relais les a reprises (`[data] Brought over the database …` dans `relay-console.log`) |
| `backups/oar-<version>-<time>-<reason>.db` | <kbd>Ajouté en 0.9.20</kbd> Les [sauvegardes de la base de données](#backup) du relais, un fichier chacune | Oui. Le relais supprime de lui-même les siennes au-delà des deux dernières |
| `backups/<time>/` | <kbd>Ajouté en 0.9.14</kbd> Une base de données que le relais a remplacée par une plus récente qu’il a reprise ; aussi la base de données vide qu’une migration a mise de côté | Une fois que vous êtes sûr de ne plus en avoir besoin |
| `data/relay-previous.json` | Le port avec lequel le relais en marche a démarré, conservé entre un `oar setup` qui l’a changé et le redémarrage qui l’applique. <kbd>Ajouté en 0.9.27</kbd> Aucun token : le premier démarrage de la 0.9.27 en retire le token d’une version antérieure. Supprimé automatiquement | Oui |
| `logs/server.log`, `logs/server-err.log` | Ce qu’a affiché `oar start` quand il a démarré lui-même le relais, sortie standard et erreurs. Écrits seulement quand `oar` démarre lui-même le relais ; le service et un relais lancé dans un terminal ne les écrivent pas | Oui. Ils ne font jamais l’objet d’une rotation et grossissent |
| `logs/relay-console.log` | Une copie de la console du relais avec un horodatage par ligne, écrite par chaque relais | Oui |
| `logs/relay-supervisor.log` | <kbd>Ajouté en 0.9.43</kbd> Le journal propre au superviseur du relais : chaque sortie du relais avec son code, son signal et sa durée de fonctionnement, un lancement qui a échoué, et la sortie du superviseur lui-même avec sa raison | Oui |
| `logs/worker-<session>.log` | La sortie d’un worker de session, voir [Journaux](#logs) | Oui |
| `logs/worker-<session>.mcp.json` | La configuration des outils d’une session. Elle ne contient aucun secret | Oui. Le relais en écrit une nouvelle au démarrage du worker de la session |
| `logs/ext-debug.log`, `logs/relay-banner-state.json` | Écrits par le moteur d’extension de Copilot avant 0.9.28. Plus rien ne les écrit ; les anciens fichiers restent jusqu’à ce que vous les supprimiez | Oui |
| `sdks/<sdk>/<version>-<hash>/` | <kbd>Ajouté en 0.9.24</kbd> Un [SDK d’agent](#sdks) que le relais a téléchargé, `claude`, `cursor` ou, sous Windows, `koffi`, avec son marqueur `oar-sdk.json` | Pas tant qu’un relais tourne. Le relais supprime lui-même les anciennes versions ; un dossier supprimé à la main est retéléchargé quand il est nécessaire |
| `npm/` | Le paquet OAR, quand l’installateur l’a mis ici parce que le dossier global de npm demandait les droits root | Pas tant que vous utilisez cette installation. C’est le programme |
| `runtime/node/` | Le Node.js propre à OAR, quand la machine n’en avait pas d’assez récent | Pas tant qu’`oar` tourne dessus |
| `logs/oar-uninstall.log` | <kbd>Ajouté en 0.9.15</kbd> Le résultat de npm après [`oar uninstall`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#uninstall), et tout dossier caché `.oar-*` que npm a laissé. Avec `--purge`, il va plutôt dans le dossier temporaire du système | Oui |
| `oar-web-relay-launcher.cmd`, `oar-relay-task.xml` (Windows) | Le lanceur qu’exécute la tâche de démarrage, et la définition de tâche qu’OAR enregistre. Voir [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-boot) | Pas tant que le relais démarre au démarrage de la machine. `oar autostart off` supprime les deux |
| `*.bak`, `*.bak-2`, `<task>.task.xml.bak` (Windows) | <kbd>Ajouté en 0.9.15</kbd> Les copies des entrées de démarrage automatique faites à la main qu’`oar autostart --replace` a remplacées, et des tâches qu’un changement en échec a remises en place : un lanceur, une entrée du dossier Démarrage, le XML exporté d’une tâche (`schtasks /create /xml` le reprend). Les copies des entrées générées par OAR disparaissent dès qu’un changement a réussi | Oui, une fois que vous ne voulez plus récupérer l’entrée |
| `backups/MIGRATION.md`, `.migrated` | Le reçu et le marqueur d’[une migration](#migrate) | Le reçu : oui. Le marqueur : laissez-le, sinon la migration automatique depuis l’ancien dossier de config pourrait se relancer |

Hors du dossier d’état, le lanceur `oar` de l’installateur se trouve dans
`~/.local/bin/oar` (seulement dans les cas où il installe dans `~/.oar/npm`),
et le service Linux est `~/.config/systemd/user/oar.service`. <kbd>Ajouté en 0.9.20</kbd>
À côté de lui, `oar.service.d/*.conf` contient vos propres réglages pour le
service, qu’OAR n’écrit ni ne supprime jamais, et `oar.service.bak` la copie
d’une unité faite à la main que `--replace` a remplacée, voir
[Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux-hand-made). Leur suppression
est décrite dans [Supprimer OAR](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#remove).
<kbd>Ajouté en 0.9.15</kbd> [`oar uninstall`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#uninstall) supprime le service et le paquet et
laisse le dossier d’état tel quel ; `oar uninstall --purge` le supprime, une
fois que vous avez tapé `delete`, y compris les sauvegardes de la base de
données dans `backups/`.

Un checkout git garde les mêmes fichiers dans `server/`. Les images générées ne
sont pas dans le dossier d’état, voir [Hors du dossier d’état](#outside).

<a id="sdks"></a>

## Le dossier des SDK d’agent <kbd>Ajouté en 0.9.24</kbd>

Le relais télécharge le Claude Agent SDK, le Cursor SDK et, sous Windows, koffi
quand un fournisseur en a besoin ; voir
[SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks). Ils vivent dans `sdks/`
dans le dossier d’état, ou dans le dossier que désigne `OAR_SDK_DIR`. Sous
Windows, ce dossier doit être local et faire au plus 120 caractères.

| Chemin | Ce que c’est |
|---|---|
| `sdks/<sdk>/<version>-<hash>/` | Un SDK installé : la version que fixe cette version d’OAR, et les 8 premiers chiffres hexadécimaux d’un hash calculé sur ses fichiers fixés et la plateforme, si bien qu’un dossier partagé par Windows et WSL n’est jamais réutilisé pour l’autre |
| `sdks/<sdk>/<version>-<hash>/oar-sdk.json` | Le marqueur, écrit en dernier : les fichiers de l’installation avec leur taille. Un dossier sans lui, ou dont les fichiers ne lui correspondent pas, ne compte pas comme installé et est réinstallé |
| `sdks/<sdk>/.leases/` | Un petit fichier par processus qui utilise un dossier, pour qu’aucun nettoyage ne le supprime pendant qu’une session tourne dessus |
| `sdks/<sdk>/.store.lock` | Détenu pendant qu’un processus installe ou supprime, pour qu’un relais et `oar sdk install` ne travaillent pas sur le même SDK en même temps |

Le relais garde la version fixée, la plus récente des autres, qui est la
version d’avant, et chaque dossier qu’un processus en cours a réservé. Les
dossiers plus anciens sont supprimés au prochain démarrage ou à la prochaine
installation, et les restes d’une installation interrompue au prochain
démarrage. <kbd>Ajouté en 0.9.42</kbd> Un relais démarré depuis un checkout git utilise le même
dossier ; avant 0.9.42, un checkout faisait plutôt tourner ses devDependencies
et laissait le dossier tranquille.

<a id="database"></a>

## La base de données

La base de données est un unique fichier SQLite dans le dossier de données. Le
relais la crée à son premier démarrage. <kbd>Ajouté en 0.9.20</kbd> Une base de données
créée par 0.9.20 ou une version plus récente s’appelle `oar.db`, avec
`oar.db-wal` et `oar.db-shm`. Une installation antérieure à 0.9.20 continue de
tourner sur `copilot.db` : rien n’est renommé, et `oar doctor` et
[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#about) (À propos d’OAR) indiquent
sur quel fichier tourne un relais. Une base de données reprise d’ailleurs, par
exemple avec `oar setup --migrate-from`, garde son propre nom. Les [notes de
mise à jour de 0.9.20](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-20) expliquent comment la
renommer à la main. La base de données contient ce que vous appelleriez vos
données :

- les conversations et leurs messages, avec le [fil de la conversation](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29), l’index des pièces jointes
  et les [messages épinglés](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#pins)
- la queue des messages, les messages en file et en attente, et les questions
  posées par un agent
- les réglages du relais que vous modifiez dans l’interface web (les
  interrupteurs valables pour toute l’app, les réglages des fournisseurs, le
  choix de rétention, les préférences de mise à jour, les listes de modèles)
- les clés d’API OpenAI, Cursor, <kbd>Ajouté en 0.9.17</kbd> DeepSeek et <kbd>Ajouté en 0.9.41</kbd> xAI, si
  vous les avez saisies
- les relais associés et leurs tokens, et les [abonnements qui surveillent des sessions](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) sur
  ce relais et sur des [relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29)
- les abonnements [web push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) de vos appareils et les clés push du relais
- les liens des [conversations partagées](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29)
- les enregistrements des [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29) et des workflows, l’activité et les réflexions par conversation
- l’index des fichiers envoyés et des messages qui les utilisent
- les instantanés de consommation pour les jauges du forfait dans [Check Usage (Vérifier la consommation)](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29), et <kbd>Ajouté en 0.9.17</kbd> ce
  que compte la [carte DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#usage-card) : les tokens et les recherches des turns
  DeepSeek par modèle et par jour, les derniers totaux signalés par chaque
  session DeepSeek, et les relevés de solde par rapport auxquels sa barre est
  mesurée
- les chats d’images : leurs opérations et les liens entre les images générées,
  <kbd>Ajouté en 0.9.25</kbd> les valeurs par défaut propres de chaque chat d’image, et vos
  [préréglages d’image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-presets), le [plafond
  journalier des images](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap) et ce que coûtent
  les turns d’image
- <kbd>Ajouté en 0.9.25</kbd> l’index de la [galerie de médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery) :
  une ligne par image, vidéo ou fichier joint d’un message, et la liste des
  messages restant à indexer
- les cartes d’[aperçu](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29)

Les migrations s’exécutent d’elles-mêmes à chaque démarrage du relais. Elles
créent ce qui manque et ajoutent des colonnes, et les relancer ne change rien.
Vous ne les lancez pas et ne pouvez pas les sauter. <kbd>Ajouté en 0.9.20</kbd> Avant les
migrations d’une nouvelle version, le relais sauvegarde la base de données
(section suivante).

<a id="backup"></a>

### Sauvegardes <kbd>Ajouté en 0.9.20</kbd>

Au premier démarrage de chaque nouvelle version, et dans un checkout git de
chaque nouveau commit, le relais copie la base de données dans le dossier de
sauvegarde avant l’exécution des migrations. Un simple redémarrage ne fait pas
de copie. Pour en faire une vous-même, y compris pendant que le relais tourne :

```bash
oar backup
oar backup --reason before-cleanup
```

| | |
|---|---|
| Dossier | `backups/` dans le dossier d’état, soit `~/.oar/backups` ou `%APPDATA%\oar\backups`, et `server/backups/` dans un checkout git ; ou `dbBackups.dir` dans [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29#db-backups) |
| Nom | `oar-<version>-<time>-<reason>.db`, par exemple `oar-0.9.19-20261103-091500-pre-update.db`. La version est celle qui a tourné sur les données, celle vers laquelle revenir. L’heure est en UTC. La raison est `pre-update` au démarrage d’une nouvelle version, `pre-update-<commit>` dans un checkout git avec le commit qui a tourné sur les données, `manual` pour `oar backup`, ou le texte de `--reason`, réduit aux minuscules, aux chiffres et aux tirets. [Le premier démarrage en 0.9.20](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-20) écrit `pre-update-from-unknown` |
| Forme | Un seul fichier vérifié, sans `-wal` ni `-shm`. Sous macOS et Linux, lisible par vous seul |
| Conservées | Les deux dernières sauvegardes propres au relais (`dbBackups.keep`). Il ne supprime que les fichiers qu’il a écrits lui-même, tels que listés dans `data/db-backups.json`. Les sauvegardes faites à la main, `MIGRATION.md` et les dossiers `backups/<time>/` restent, et `oar doctor` les liste comme non concernés par la rotation |

La copie est sautée, avec un avertissement dans le journal, dans
**ℹ️ About OAR**, dans `oar doctor` et dans le journal de la mise à jour depuis
l’app, quand le disque garderait moins de max(1 Gio, 5 % du disque) libres
après elle, ou quand le dossier ou l’un de ses parents contient un fichier dont
le nom commence par `DO_NOT_TOUCH`. Le démarrage continue sans elle. Un démarrage qui trouve
`oar backup` en train d’écrire une copie l’attend, jusqu’à 15 minutes, puis
fait la sienne. `oar start` indique entre-temps que le relais sauvegarde sa
base de données.

Une sauvegarde contient vos clés d’API et vos tokens, voir [Où se trouvent
les secrets](#secrets) ; gardez-la aussi privée que le dossier d’état. N’en
ouvrez une qu’en lecture seule (`sqlite3 'file:<backup>?immutable=1'`). La
façon d’en remettre une en place est décrite dans
[Restaurer une sauvegarde de la base de données](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#restore-backup).

<a id="two-databases"></a>

### Deux fichiers de base de données <kbd>Ajouté en 0.9.20</kbd>

Quand `oar.db` et `copilot.db` se trouvent tous deux dans le dossier de
données, en général après un retour à une version antérieure, le démarrage lit
les deux. Un `copilot.db` qui n’est pas plus récent, qui est vide, ou qui ne
contient que ce qu’écrit un démarrage d’une version antérieure est mis de côté
sous le nom `copilot.db.older-<time>`, jamais supprimé, et le relais tourne sur
`oar.db`. Quand `copilot.db` contient du travail plus récent, ou que chacun en
contient quelque part, le démarrage s’arrête avec le code de sortie 78 et ne
change rien. Un `oar.db-wal` ou un `oar.db-shm` sans `oar.db` arrête aussi le
démarrage. La marche à suivre se trouve dans
[Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#starting).

<a id="logs"></a>

## Journaux

| Fichier | Écrit par | Rotation |
|---|---|---|
| `relay-console.log` | le relais, toujours | À 5 Mo, le fichier devient `relay-console.log.1`, les plus anciens passent à `.2` et `.3`, et le plus ancien est abandonné. Les lignes affichent votre token du relais sous la forme `[token]` ; <kbd>Ajouté en 0.9.27</kbd> les tokens d’agent, les sessions de navigateur, les liens de connexion et les clés de relais sont retirés d’après leur forme. `OAR_NO_CONSOLE_LOG=1` désactive le fichier |
| `server.log`, `server-err.log` | le shell d’`oar start`, quand il démarre le relais en arrière-plan | aucune |
| `worker-<session>.log` | chaque worker de session Node (Copilot, OpenAI et OpenAI Image, Claude, Claude Cloud, Cursor, Grok, <kbd>Ajouté en 0.9.17</kbd> DeepSeek), en ajout d’un redémarrage du worker à l’autre | À chaque lancement, un fichier de plus de 10 Mo devient `worker-<session>.log.1` et remplace le précédent. Les fichiers des conversations supprimées restent |

<kbd>Ajouté en 0.9.43</kbd> Le superviseur du relais tient `relay-supervisor.log` à côté de
`relay-console.log`. Il nomme chaque sortie du relais avec son code, son signal
et sa durée de fonctionnement, un lancement qui a échoué, et la sortie du
superviseur lui-même avec sa raison. Un tube de console cassé n’arrête plus le
relais.

Le worker de chaque conversation écrit un `worker-<session>.log`. Avant 0.9.28,
une conversation Copilot sur le moteur d’extension n’en avait pas et écrivait
dans `ext-debug.log` à la place. Un relais lancé comme service systemd écrit aussi
dans le journal système, voir
[Démarrer le relais automatiquement](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux-logs).

Un checkout git démarré avec `npm start` garde ses journaux dans `server/logs`.
Un checkout démarré avec `oar start` les garde dans
`~/.config/copilot-remote/logs` (Windows : `%LOCALAPPDATA%\copilot-remote\logs`),
sauf si `COPILOT_WEB_RELAY_LOG_DIR` indique un autre dossier.

<a id="secrets"></a>

## Où se trouvent les secrets

| Secret | Où il est stocké |
|---|---|
| Le token du relais | <kbd>Ajouté en 0.9.27</kbd> Seulement son hash SHA-256, dans `data/relay-secrets.json`, lisible par vous seul, et une copie du hash dans la base de données, pour remarquer un changement fait hors d’OAR. Gardez le token dans votre gestionnaire de mots de passe ; traitez l’adresse de connexion (`?token=`) comme un mot de passe. Avant la 0.9.27, il était en clair dans `config.json` : les anciennes copies et sauvegardes de ce fichier le contiennent encore |
| La clé d’agent | <kbd>Ajouté en 0.9.27</kbd> `data/relay-secrets.json`. Les tokens d’agent sont fabriqués à partir d’elle et ne sont stockés nulle part ; ils survivent à un nouveau token du relais |
| Jetons des bots Telegram | <kbd>Ajouté en 0.9.42</kbd> `data/relay-secrets.json`, sous le bot, pas la base de données. Jamais réaffichés après **Add bot** (Ajouter le bot) ou **Replace token** (Remplacer le jeton). Voir [Bots Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#add) |
| Les sessions de navigateur | <kbd>Ajouté en 0.9.27</kbd> Le cookie du navigateur contient la session, le stockage de la page sa clé de preuve ; la base de données n’en garde que des hashes |
| Un token de tunnel Cloudflare (tunnel géré) | `config.json`, clé `cloudflaredTunnel.token`, ou la variable d’environnement `COPILOT_CLOUDFLARED_TOKEN` |
| Clé d’API OpenAI | La base de données. Le panneau ne l’affiche plus jamais et elle n’est pas envoyée aux navigateurs |
| Clé d’API Cursor | La base de données, de la même façon |
| Clé d’API DeepSeek | <kbd>Ajouté en 0.9.17</kbd> La base de données, de la même façon (réglage `deepseek_api_key`). Le relais ne l’envoie qu’à l’URL de base de DeepSeek, et ne la transmet qu’aux workers des chats DeepSeek. Voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#api-key) |
| La clé d’un relais associé | <kbd>Ajouté en 0.9.27</kbd> La base de données. Jamais envoyée aux navigateurs ni aux agents. Le relais qui l’a émise n’en garde que le hash. Pour un relais antérieur à la 0.9.27, la base de données contient son token à la place ; un token qu’il a stocké puis abandonné peut rester lisible dans les pages libres de la base de données et dans `oar.db-wal` jusqu’à ce que SQLite les réutilise |
| Les tokens des liens de conversations partagées | La base de données |
| Les clés web push et les abonnements des appareils | La base de données |
| Sauvegardes de la base de données | <kbd>Ajouté en 0.9.20</kbd> `backups/` : des copies complètes de la base de données, avec chaque clé et chaque token qu’elle contient |
| Instantanés du heap | <kbd>Ajouté en 0.9.19</kbd> `data/diagnostics/` : tout ce qui était dans la mémoire du relais, y compris les clés d’API. Ne partagez jamais un instantané tel quel. Voir [Le relais a manqué de mémoire](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#out-of-memory) |
| Connexion Claude | Le dossier propre de la CLI Claude sur la machine du relais : `~/.claude`, ou le dossier indiqué dans `CLAUDE_CONFIG_DIR`. Le relais n’en stocke aucune. Claude Cloud lit la même connexion et la garde en mémoire. Les chats DeepSeek ne l’utilisent pas |
| Clé d’API xAI | <kbd>Ajouté en 0.9.41</kbd> La base de données, de la même façon, une ligne de plus dans les réglages du relais. La page apprend seulement si une clé est enregistrée, et le relais ne la transmet qu’aux workers des chats Grok. Voir [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#api-key) |
| Connexion Grok | Le dossier propre de la CLI Grok : `~/.grok/auth.json` |
| Connexion GitHub Copilot | La connexion propre de la Copilot CLI sur la machine du relais |

<kbd>Ajouté en 0.9.27</kbd> Les routes de fichiers d’OAR ne servent ni ne modifient jamais `relay-secrets.json`,
la base de données ou `config.json`, quel que soit l’identifiant ; voir [Fichiers que le relais
ne sert jamais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#protected-files). Le shell d’un agent peut toujours
les lire.

Pendant qu’un worker démarre sous tmux, le relais écrit la clé de son
fournisseur (la clé OpenAI, Cursor ou <kbd>Ajouté en 0.9.17</kbd> DeepSeek, ou un
`CLAUDE_CODE_OAUTH_TOKEN` tiré de l’environnement du relais pour un worker
Claude Cloud ou, <kbd>Ajouté en 0.9.17</kbd>, Claude, ou <kbd>Ajouté en 0.9.41</kbd> pour un worker Grok
`XAI_API_KEY` : la clé enregistrée dans les réglages, sinon celle du relais)
dans un fichier temporaire du dossier
temporaire du système, lisible par vous seul. Le shell du worker le lit une
fois et le supprime. Chaque worker ne reçoit que la clé de son propre
fournisseur.

<a id="retention"></a>

## Rétention

Le relais supprime ces éléments de lui-même. Rien d’autre n’est supprimé, sauf
si vous supprimez une conversation.

| Quoi | Règle |
|---|---|
| Fichiers envoyés inutilisés | Un fichier auquel aucun message ni brouillon ne renvoie est supprimé une fois qu’il a plus de 24 heures. La vérification s’exécute au démarrage du relais et toutes les 6 heures. Il n’y a pas de réglage. Supprimer une conversation supprime aussi les fichiers qu’elle seule utilisait |
| Enregistrements des subagents | Les entrées et résultats d’outils des subagents terminés sont supprimés au bout du nombre de jours fixé par [**Keep sub-agent tool output**](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29#retention) (Conserver la sortie des outils des subagents), dans **Settings → General** (Réglages → Général) : 7, 14, 30 ou 90 jours, ou Always (Toujours). La valeur par défaut est 90. Les réflexions, les réponses, les notes et le résumé d’une ligne de chaque appel restent. La vérification s’exécute 30 secondes après le démarrage, une fois par jour et 5 secondes après une modification du réglage. Le fichier de la base de données ne rétrécit pas ; SQLite réutilise l’espace libéré |
| Événements du relais pour les sessions surveillées | Les événements déjà transmis à la conversation qui surveille sont supprimés au bout de 2 heures. Un abonnement terminé est supprimé au bout de 7 jours. Détails dans [Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29). Le nettoyage s’exécute toutes les 10 minutes |
| Événements qu’un relais associé n’a pas récupérés | Par abonnement, les 500 plus récents sont conservés, aucun de plus de 7 jours, et un abonnement que personne n’a consulté depuis 7 jours prend fin. Les questions et les erreurs sont abandonnées en dernier. Voir [Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) |
| Sauvegardes de la base de données | <kbd>Ajouté en 0.9.20</kbd> Les deux dernières sauvegardes propres au relais restent (`dbBackups.keep`) ; une plus ancienne est supprimée quand une nouvelle est écrite. Rien d’autre dans le dossier de sauvegarde n’est touché |
| SDK d’agent | <kbd>Ajouté en 0.9.24</kbd> La version fixée, celle d’avant et chaque dossier qu’utilise une session en cours restent ; les plus anciennes partent au prochain démarrage ou à la prochaine installation. Voir [Le dossier des SDK d’agent](#sdks) |
| `relay-console.log` | Rotation à 5 Mo, trois fichiers plus anciens conservés, voir [Journaux](#logs) |
| `worker-<session>.log` | Passe à `.1` au-delà de 10 Mo, au lancement. Rien ne supprime les journaux des conversations supprimées |
| Images générées | Jamais en fonction de leur âge. Supprimer la conversation supprime ses images |
| Le fichier de verrou | Supprimé quand le relais s’arrête. Après un plantage, le démarrage suivant le remplace, voir [Un relais par dossier de données](#lock) |

Supprimer une conversation supprime de la base de données ses messages, ses
entrées de queue, ses questions et les enregistrements de ses subagents, ainsi
que le fil de la conversation Claude et les images générées qui lui appartiennent.
<kbd>Ajouté en 0.9.17</kbd> Pour une conversation DeepSeek, cela supprime aussi, dans
`data/deepseek-claude/`, le fil de la conversation, les dossiers de la session, ce
qu’a laissé son Claude Code arrêté (son inscription, l’environnement des hooks
et l’instantané de shell) et le dossier du projet dès qu’aucune autre session
ne l’utilise, et, dans la base de données, les derniers totaux signalés par ses
sessions. Ce qu’elle a ajouté aux totaux et aux jours de la carte DeepSeek
reste. Ce que chaque fournisseur garde lui-même est décrit dans la section
suivante.

<a id="outside"></a>

## Hors du dossier d’état

| Quoi | Où |
|---|---|
| Fils de conversation et dossiers de session Claude | Sous `projects` dans le dossier de configuration de Claude (`~/.claude`, ou `CLAUDE_CONFIG_DIR`). Supprimer une conversation supprime son fil de conversation. Voir [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#session). <kbd>Ajouté en 0.9.17</kbd> Les chats DeepSeek gardent plutôt les leurs dans le dossier de données : `data/deepseek-claude/` ci-dessus |
| État des sessions GitHub Copilot | `~/.copilot/session-state`, ou le dossier indiqué dans `COPILOT_SESSION_STATE_DIR` |
| Images des chats OpenAI Image | Dans le dossier d’état des sessions Copilot, dans `<session>/generated-images/` sous la conversation. <kbd>Ajouté en 0.9.25</kbd> Les aperçus d’un turn en cours y sont dans un dossier `partials`, jusqu’à la fin du turn. Voir [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-storage) |
| Stockages d’agents Cursor | <kbd>Ajouté en 0.9.14</kbd> Un dossier par conversation, dans `cursor-agents` dans le dossier de données du relais (`~/.oar/data/cursor-agents`, `%APPDATA%\oar\data\cursor-agents`), ou dans le dossier indiqué par `CURSOR_AGENT_STORE_DIR`. Dans le dossier d’état pour une installation globale ; listés ici parce que les versions antérieures les gardaient ailleurs. Voir [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29) |
| La CLI Grok et sa connexion | `~/.grok` |
| Le wrapper d’extension de la Copilot CLI | `~/.copilot/extensions/web-relay/`, écrit par `oar copilot` dans une version antérieure. Il échouerait désormais à chaque démarrage de la Copilot CLI. <kbd>Ajouté en 0.9.28</kbd> Le relais le supprime à son premier démarrage, et `oar update` aussi, quand c’est celui qu’OAR a généré et que l’extension qu’il charge n’existe plus ; un wrapper modifié à la main reste. <kbd>Ajouté en 0.9.15</kbd> `oar uninstall` le supprime quand c’est celui qu’OAR a écrit pour cette installation |
| Claude Cloud | Rien sur le disque. Une session cloud tourne chez Anthropic ; ses résultats reviennent sous forme de branches poussées |
| Fichiers temporaires | Le fichier de clé de fournisseur à courte durée de vie mentionné plus haut, dans le dossier temporaire du système. <kbd>Ajouté en 0.9.46</kbd> Les fichiers temporaires de la base de données sont plutôt dans `data/tmp/` ; les sessions et les outils qu’elles lancent continuent d’utiliser le dossier temporaire du système |

Avant 0.9.14, les stockages Cursor se trouvaient par défaut dans
`server/data/cursor-agents`, à l’intérieur du dossier du paquet, qu’une mise à
jour remplace : une conversation pouvait donc perdre son agent stocké et en
recevoir un nouveau (voir [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29#features)). Une
conversation dont le stockage est encore à cet ancien emplacement continue de
l’utiliser là, et une conversation qui a un stockage aux deux endroits utilise
celui qui a été modifié en dernier ; rien n’est déplacé ni supprimé.

Le travail de vos agents, les fichiers de vos dossiers de projet, se trouve
entièrement hors du stockage d’OAR.

<a id="lock"></a>

## Un relais par dossier de données

Le relais crée `relay-server.lock` dans le dossier de données au démarrage et
le supprime quand il s’arrête. Le fichier contient le numéro de processus du
relais, un hash de son token et son heure de démarrage.

Si un second relais démarre sur le même dossier de données pendant que le
premier tourne, le second affiche une ligne et quitte, <kbd>Ajouté en 0.9.14</kbd> avec le
code 78 (code 1 auparavant), que le service Linux ne relance pas :

```text
Relay already running (pid=4242, startedAt=2026-01-05T09:12:40.000Z; lock /home/dev/.oar/data/relay-server.lock). It is held by relay process 4242: oar stop, or end process 4242.
```

`Relay appears to be owned by another live process` au lieu de `Relay already
running` signifie que le relais en marche a un autre token. Quand on ne peut
pas établir que le détenteur est un relais, l’indication est `If no relay is running, end process 4242
or delete the lock.` `oar start` affiche la même indication après `The relay did not
come up`. Le premier relais n’est pas touché. Les messages restent en attente
quand le relais que vous attendiez n’est pas celui qui tourne ; `oar doctor`
affiche la config et la base de données utilisées.

Après un plantage ou une coupure de courant, le fichier de verrou reste en
place. <kbd>Ajouté en 0.9.14</kbd> Un verrou datant d’avant le dernier démarrage de la
machine, ou dont le numéro de processus appartient désormais à un processus
démarré après lui, est périmé : le démarrage suivant le met de côté, consigne
`Recovered stale singleton lock` et reprend le verrou. Cela ne dépend plus de
l’horloge : un saut d’horloge ne fait donc pas passer un relais en marche pour
disparu, et deux démarrages qui récupèrent le même verrou ne tournent pas tous
les deux. Un verrou illisible (un verrou vide laissé par une coupure de
courant) est relu et compte comme détenu, sauf si son heure est décalée de plus
de 10 secondes. `oar start` ne supprime plus un verrou écrit par cette
version ; il supprime toujours celui d’une version antérieure quand rien ne
répond sur le port du relais.

<kbd>Ajouté en 0.9.24</kbd> Sous Windows, la vérification lit l’heure de démarrage des
processus via koffi, que le relais télécharge à la demande. Tant que koffi
n’est pas là, un verrou dont l’heure de démarrage du propriétaire est inconnue
compte comme périmé quand il a été écrit avant le dernier démarrage de la
machine, ou quand son numéro de processus fait désormais tourner un autre
programme que Node.js. Ainsi, un verrou laissé par un plantage ou un
redémarrage, dont Windows a réattribué le numéro de processus, n’empêche plus
le relais de démarrer. Le démarrage qui suit l’arrivée de koffi retrouve la
vérification complète.

Deux relais peuvent tourner côte à côte quand ils ont des dossiers de données
et des ports distincts. Voir [La commande `oar`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29)
pour savoir comment `oar` trouve le relais, et
[Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29) pour ce qu’un
redémarrage conserve.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/files-and-folders/">oar.sh/fr/docs/reference/files-and-folders/</a>. Les modifications faites ici sont écrasées.</sub>
