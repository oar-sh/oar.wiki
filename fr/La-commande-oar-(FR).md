<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-oar-command) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`oar` est la ligne de commande de la machine du relais. Elle écrit la config,
démarre et arrête le relais, affiche l’adresse à ouvrir dans un navigateur,
installe le service de démarrage à l’ouverture de session,
[met à jour OAR](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29), vérifie l’installation et la supprime. Elle
agit sur l’installation depuis laquelle elle a été lancée, sur la machine où
elle tourne ; elle ne parle pas à un relais situé sur une autre machine.

Lancez `oar` sans rien derrière pour obtenir un menu, ou `oar help` pour le
texte d’aide. L’installation d’OAR est décrite dans
[Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29), le premier démarrage dans
[Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29).

<a id="commands"></a>

## Les commandes

| Commande | Ce qu’elle fait |
|---|---|
| [`oar`](#menu) | Un menu dans un terminal ; ailleurs, l’état et le texte d’aide |
| [`oar setup`](#setup) | Écrit la config : accès (cette machine ou LAN) et port, et crée le token du relais ; sous Windows, aussi le mode de démarrage automatique |
| [`oar start`](#start) | Démarre le relais en arrière-plan ; <kbd>Ajouté en 0.9.46</kbd> `--force` le démarre à côté d’un relais plus ancien en marche |
| [`oar stop`](#stop) | Arrête le relais dès qu’aucun turn ne tourne |
| [`oar restart`](#restart) | Redémarre un relais en marche, ou démarre un relais arrêté |
| [`oar status`](#status) | Indique si le relais tourne, et <kbd>Ajouté en 0.9.46</kbd> sa version à côté de celle de cet `oar` ; code de sortie 0, 3 ou 4 |
| [`oar url`](#url) | Affiche l’adresse du relais, et un QR code là où un téléphone peut l’utiliser ; `--sign-in` affiche un lien de connexion à usage unique |
| [`oar agent-token`](#agent-token) | <kbd>Ajouté en 0.9.27</kbd> Affiche un token d’agent pour les scripts sur l’hôte du relais |
| [`oar update`](#update) | Installe la version la plus récente, ou celle que vous indiquez, et redémarre le relais |
| [`oar build-native`](#build-native) | <kbd>Ajouté en 0.9.23</kbd> Compile le binding SQLite là où aucun binding précompilé n’est fourni : Termux, ARM 32 bits, FreeBSD |
| [`oar sdk`](#sdk) | <kbd>Ajouté en 0.9.24</kbd> Affiche les SDK d’agent que le relais télécharge à la demande, ou en installe un sans le relais |
| [`oar service`](#service) | Installe, supprime ou décrit le service de démarrage à l’ouverture de session |
| [`oar autostart`](#autostart) | <kbd>Ajouté en 0.9.15</kbd> Change la façon dont le relais démarre tout seul : à l’ouverture de session, au démarrage, ou pas du tout |
| [`oar uninstall`](#uninstall) | <kbd>Ajouté en 0.9.15</kbd> Supprime les entrées de démarrage automatique et le paquet ; les données restent, sauf si vous ajoutez `--purge` |
| [`oar doctor`](#doctor) | Affiche l’installation, la config et les CLI de fournisseurs qu’elle trouve |
| [`oar backup`](#backup) | <kbd>Ajouté en 0.9.20</kbd> Copie la base de données dans le dossier de sauvegarde, y compris pendant que le relais tourne |
| [`oar help`](#help) | Affiche le texte d’aide |
| [`oar version`](#help) | Affiche la version |

La plupart des messages commencent par `[oar]`. Les erreurs vont sur la sortie
d’erreur standard, la sortie normale sur la sortie standard.

<a id="version-check"></a>

## Vérification de version <kbd>Ajouté en 0.9.46</kbd>

Avant chaque commande, `oar` se compare au relais : à la version et au schéma
du relais en marche ou, quand aucun ne répond, à la version de schéma
inscrite dans la base de données, lue sans la modifier.

- Un `oar` **plus ancien** que le schéma du relais ou de la base refuse
  `start`, `restart`, `update`, `backup`, `setup`, `service`, `autostart`,
  `uninstall`, `build-native` et `sdk`. Il sort avec le code 78 et
  `CLI_VERSION_MISMATCH`, et nomme les deux versions et le chemin de cet
  `oar`. Il n’y a pas de passe-droit : utilisez l'`oar` venu avec le relais,
  ou réinstallez celui-ci avec le npm de son propre Node.js (`npm install -g
  @oar-sh/oar` ; dans un checkout, `git pull`). Voir
  [Un autre oar sur cette machine](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#another-oar).
- Un `oar` **plus récent** que le relais en marche ne refuse que `start`,
  qui lancerait un second relais à côté (`--force` démarre quand même).
  `restart` et `update` continuent : c’est par eux que le relais passe à la
  nouvelle version. Sur un relais arrêté avec une base plus ancienne, `start`
  s’exécute comme d’habitude et le relais migre la base.
- Un relais d’un OAR plus ancien qui garde son verrou sans répondre, et dont
  le processus est vivant, compte comme un relais plus ancien en marche :
  `start` (même avec `--force`), `restart` et `update` refusent avec le
  code 78 et `CLI_VERSION_MISMATCH`, nomment son processus et son fichier de
  verrou et laissent le verrou tranquille. Arrêtez ce relais avec l'`oar` qui
  l’a démarré ; si le processus n’est pas un relais, supprimez le fichier de
  verrou.
- Toute autre différence, et toute autre commande (`status`, `stop`, `url`,
  `agent-token`, `doctor`, `help`, `--version`, le menu), affiche une ligne
  d’avertissement et continue. Le menu vérifie chaque entrée quand vous la
  choisissez.

Un `oar` 0.9.45 ou plus ancien ne vérifie pas.

<a id="parsing"></a>

## Comment la ligne de commande est lue

- La commande est le premier mot qui n’est pas une option. Des options peuvent
  la précéder : `oar --port 3400 setup` équivaut à `oar setup --port 3400`.
- `--port`, `--migrate-from`, `--to`, `--autostart` et <kbd>Ajouté en 0.9.20</kbd> `--reason` prennent une valeur,
  comme mot suivant ou sous la forme `--port=3400`. Sans valeur, `oar` affiche
  `--port needs a value.` et sort avec le code 2. Pour `oar update --to`,
  utilisez la forme séparée par une espace ; voir la remarque sous cette
  commande.
- `--help` ou `-h` avant un `--` affiche le texte d’aide et sort avec le code 0,
  quoi qu’il y ait d’autre sur la ligne.
- `--setup`, `--start`, `--stop` et `--status` désignent une commande quand
  aucune autre n’est donnée : `oar --setup --start` équivaut à `oar setup --start`.
- `--version` ou `-v` sans commande affichent la version. <kbd>Ajouté en 0.9.28</kbd>
  `--migrate-from` sans commande affiche `--migrate-from needs a command.`
  (l’option appartient à `oar setup`). Une partie `--`, `--install-extension`
  ou `--no-install-extension` sans commande reçoivent la ligne de la commande
  retirée [`oar copilot`](#copilot).
- Chaque commande n’accepte que ses propres options et affiche le texte d’aide
  après l’un de ces messages (sur la sortie d’erreur standard), code de sortie 2 :

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

Aucune commande n’accepte de partie `--`.

<a id="menu"></a>

## Le menu : `oar`

Dans un terminal, `oar` affiche la version, si le relais tourne, l’URL (sans le
token), le port, l’accès, l’état du service et un éventuel avertissement, puis
ces entrées :

| Touche | Entrée | Lance |
|---|---|---|
| `1` | Start (Démarrer) | `oar start` |
| `2` | Stop (Arrêter) | `oar stop` |
| `3` | Restart (Redémarrer) | `oar restart` |
| `4` | Show URL and QR code (Afficher l’URL et le QR code) | `oar url` |
| `5` | Settings (Réglages) | `oar setup`, avec ses questions |
| `6` | Install or remove the service (Installer ou supprimer le service) | `oar service install` quand aucun service n’est installé ; `oar service remove` après `Remove the service? [y/N]` quand il y en a un ; `oar service status` là où aucun service n’est disponible |
| `7` | Update (Mettre à jour) | `oar update`. Après une mise à jour réussie, le menu se ferme, car ses propres fichiers ont été remplacés |
| `8` | Doctor | `oar doctor` |
| `q` | Quit (Quitter) | |

Déplacez-vous avec les flèches (ou `j` et `k`) et appuyez sur Enter, ou tapez
un chiffre ou `q` ; <kbd>Ajouté en 0.9.28</kbd> un chiffre au-delà de la dernière entrée ne
fait rien. Une fois une entrée exécutée, n’importe quelle touche ramène
au menu. Ctrl+C dans une question ramène au menu ; dans le menu, il termine
`oar` avec le code de sortie 130. La variable d’environnement `NO_COLOR`
désactive les couleurs. Un terminal qui ne sait pas lire des touches isolées
reçoit la même liste avec l’invite `Choose (1-8, q):`. Avant 0.9.28, le menu
avait une neuvième entrée, **Copilot session** (Session Copilot), qui lançait
`oar copilot`.

Quand l’entrée ou la sortie standard n’est pas un terminal, `oar` affiche ce
qu’affiche [`oar status`](#status), une ligne vide et le texte d’aide, et sort
avec le code 0 quel que soit l’état.

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

Écrit `config.json` dans le dossier d’état d’OAR ([Où `oar` garde ses fichiers](#files) ;
les clés sont décrites dans [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29)). Lancez-la
après l’installation et chaque fois que vous voulez un autre port, un autre accès
ou un autre token. Les réglages que la commande ne touche pas restent tels quels
dans une config existante.

Dans un terminal, et quand vous ne passez aucune des options `--port`, `--lan`,
`--local`, `--new-token`, `--autostart` ou `--defaults`, elle pose trois
questions et affiche la valeur actuelle entre crochets ; Enter la conserve.
<kbd>Ajouté en 0.9.15</kbd> Sous Windows, une quatrième demande comment le relais démarre,
avec le mode en vigueur comme valeur par défaut ; elle est omise quand la tâche
de démarrage ne peut pas être lue. [Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29)
les parcourt une à une.

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| Option | Valeur | Par défaut | Effet |
|---|---|---|---|
| `--port` | des chiffres, de 1 à 65535 | le port de la config ; pour une nouvelle config, le premier port libre à partir de 3333 (sur 20 essayés, sinon 3333) | Définit le port sans poser la question. Un port qu’un autre programme occupe est refusé |
| `--lan` | aucune | l’accès de la config | Accès pour les autres appareils de votre réseau (`localhostOnly: false`). Pas en même temps que `--local` |
| `--local` | aucune | l’accès de la config ; *this machine only* (cette machine uniquement) pour une nouvelle config | Accès pour cette machine uniquement |
| `--new-token` | aucune | garder le token ; une nouvelle installation en reçoit un aléatoire | Crée un nouveau token du relais. <kbd>Ajouté en 0.9.27</kbd> Il lui faut un terminal pour son entrée et sa sortie, et elle demande `Type NEW to make a new relay token (the current one stops working):` ; toute autre réponse que `NEW` ne change rien (code 1). L’ancien token cesse de fonctionner ; les navigateurs connectés le restent et les agents continuent |
| `--autostart` | `signin`, `boot` ou `off` | le mode en vigueur | <kbd>Ajouté en 0.9.15</kbd> Change le démarrage automatique sans poser la question, comme le fait [`oar autostart`](#autostart) : sous Windows, l’entrée d’ouverture de session ou la tâche de démarrage (une invite administrateur), sous Linux, le service. Installations globales uniquement : un checkout git est refusé et rien n’est écrit |
| `--defaults` | aucune | désactivé | Ne pose aucune question, même dans un terminal, et redémarre un relais en marche sans demander |
| `--start` | aucune | désactivé | Installations globales uniquement (l’installateur l’utilise). Là où une session utilisateur systemd existe, écrit aussi l’unité de service ; démarre ensuite le relais, via le service s’il y en a un. Ignoré dans un checkout git |
| `--migrate-from` | un dossier | aucun | Copie l’état d’un checkout git datant d’avant le renommage du projet (`<folder>/server`) dans le dossier d’état d’OAR. La source n’est jamais modifiée. Un relais qui tourne encore depuis elle bloque la copie. Installations globales uniquement. L’option s’exécute chaque fois que vous indiquez un dossier : un dossier déjà repris dont la base de données est toujours là affiche seulement `<state folder> is already migrated from <folder>; nothing to do.` ; un dossier sans rien à reprendre est une erreur (`Nothing to migrate from <folder>: <reason>.`) ; un dossier d’état dont la base contient déjà des conversations le refuse, et rien n’est écrasé. Voir [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#migrate) |

Un port est libre quand rien n’y répond et qu’il peut être ouvert sur cette
machine. Le port du relais en marche de cette installation compte comme libre.
Dans WSL, un port que Windows occupe est refusé aussi. Pour une nouvelle config
dont le port 3333 est pris, setup affiche `Port 3333 is in use — using <port>.`
Une installation globale reprend aussi, une seule fois, l’état de l’ancien
dossier de config géré, sans l’option.

Ce qu’elle fait :

1. Migre l’ancien état (installations globales) : l’ancien dossier de config
   géré, une fois et d’elle-même, ou le dossier que nomme `--migrate-from`. `[oar] Migrated
   <folder or "earlier relay state"> into <state folder> (<n> items, sources
   untouched; receipt in backups/MIGRATION.md).`
2. Écrit `config.json` (permission 600 hors Windows) et affiche `[oar] Wrote
   <path>`. Une nouvelle config contient `port`, `localhostOnly`,
   `pollIntervalMs` (3000), `processingTimeoutMs` (600000) et
   `conversationSessionMode` (`isolated`). <kbd>Ajouté en 0.9.27</kbd> Elle ne contient aucun token :
   setup enregistre le hash du token du relais dans `relay-secrets.json` dans le dossier de
   données, et retire de la config un `authToken` d’une version antérieure.
3. <kbd>Ajouté en 0.9.15</kbd> Change le démarrage automatique, comme l’indiquent
   `--autostart` ou la question (installations globales). Elle lance
   [`oar autostart`](#autostart) avec ce mode et affiche ses lignes.
4. Si le relais tourne et que le token, le port ou l’accès a changé, elle
   redémarre le relais et attend qu’il réponde avec les nouveaux réglages. Dans
   un terminal, elle demande `The relay is running. Restart it now to apply the change? [Y/n]` ;
   sur non, elle affiche `The running relay keeps its earlier settings until it restarts:
   oar restart`. Sans terminal, elle redémarre sans demander.
5. Affiche l’URL du relais, et un QR code quand un téléphone peut
   joindre l’adresse (accès LAN avec une adresse réseau qui n’est pas interne à
   WSL). <kbd>Ajouté en 0.9.27</kbd> Un token qu’elle vient de créer entre une fois dans cette adresse, et
   suit sur sa propre ligne : `Relay token (shown once, keep it in your password
   manager): <token>`. Sans terminal sur sa sortie, setup n’affiche aucun
   token : `A new relay token was made and stored as a hash; it is not printed
   without a terminal. To get one you can see, run in a terminal on this
   host: oar setup --new-token`. Si l’étape de démarrage automatique n’a pas abouti, elle affiche
   ensuite `The config is
   written; the autostart step did not go through (see above).` et sort avec le code 1.
6. Quand le relais ne tourne pas, indique comment le démarrer : `oar start`
   (avec une indication sur `oar service install` quand aucun service n’existe) ;
   dans un checkout git, `npm start`.

| Code de sortie | Quand |
|---|---|
| 0 | La config est écrite, et le redémarrage ou le démarrage demandé a fonctionné |
| 1 | Le port est pris ; le relais n’a pas redémarré ou n’a pas démarré ; la migration est refusée ou échoue (un relais qui tourne depuis la source ou sur le dossier d’état, une base de données qui contient déjà des conversations, rien à migrer depuis le dossier indiqué) ; l’étape de démarrage automatique n’a pas abouti ; `--autostart` dans un checkout git |
| 2 | `--port` n’est pas un nombre de 1 à 65535 (`--port expects a number from 1 to 65535.`), `--autostart` ne vaut pas `signin`, `boot` ou `off` (`--autostart expects signin, boot or off.`), ou `--lan` et `--local` sont donnés tous les deux |
| 130 | Ctrl+C dans une question |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

Démarre le relais en arrière-plan et affiche l’URL du relais (<kbd>Ajouté en 0.9.27</kbd>
sans token, et sans QR code). <kbd>Ajouté en 0.9.46</kbd> À côté d’un relais plus ancien
en marche, elle refuse avec le code 78 : redémarrez plutôt ce relais avec cet
`oar`, ou ajoutez `--force` pour démarrer quand même (voir
[Vérification de version](#version-check)).
Elle a besoin d’une config : sans config,
elle affiche `No config yet — run: oar setup`. Un checkout git sans son propre
service est refusé (`This is a git checkout — start the relay with: npm start,
or run it as a service: node bin/oar.js service install`). Les deux cas sortent avec le code 1.
<kbd>Ajouté en 0.9.20</kbd> Dans un checkout dont le service est installé,
`node bin/oar.js start` démarre ce service, voir [`oar service`](#service-linux).

- Un relais qui répond déjà est laissé tel quel : `The relay is already running.
  It keeps the version and settings it started with until you restart it: oar
  restart`.
- Si le relais tourne avec des réglages datant d’avant un `oar setup`,
  `oar start` le signale et renvoie vers `oar restart`.
- Avec un service utilisateur systemd installé (Linux), le service est activé
  et démarré. Sinon, le relais démarre comme processus d’arrière-plan qui
  survit au terminal et écrit `server.log` et `server-err.log` dans le dossier
  des journaux. Après un redémarrage de la machine, relancez `oar start`, ou
  mettez en place le [démarrage à l’ouverture de session](#service).
- Elle attend jusqu’à 20 secondes que le relais réponde, et cesse d’attendre
  plus tôt quand le processus qu’elle a lancé se termine. Ensuite : `The relay did not come up — see
  <log folder>/server-err.log` (via le service : `see journalctl --user -u
  oar`). <kbd>Ajouté en 0.9.14</kbd> Quand un relais actif détient le verrou, une seconde
  ligne nomme le verrou et dit quoi faire : `The lock
  <path> is held by relay process <pid> (started <time>): oar stop, or end
  process <pid>.` Quand le verrou nomme un processus dont on ne peut pas
  établir qu’il s’agit d’un relais : `The lock <path> names process <pid>, which cannot be told to be a
  relay: if no relay is running, end process <pid> or delete the lock.`
- <kbd>Ajouté en 0.9.14</kbd> Un relais encore en train de reprendre la base de données sur
  laquelle il tournait jusqu’ici (le premier démarrage après la mise à jour
  vers 0.9.14) n’est pas compté comme en échec : `oar start` affiche `The relay (process <pid>) is bringing over the
  database it ran on until now (…) and is still running; it answers once that
  is done.` et nomme son journal. <kbd>Ajouté en 0.9.20</kbd> Il en va de même pendant que
  le relais sauvegarde sa base de données avant les migrations d’une nouvelle
  version (`is backing up its
  database … before this version's migrations`), ou attend un
  [`oar backup`](#backup) en train d’écrire une copie.
- Un verrou dont le relais est encore en train de démarrer est attendu, jusqu’à
  5 secondes. Un verrou d’une version antérieure dont le relais ne répond pas
  est supprimé (`Removing a
  leftover relay lock`) ; <kbd>Ajouté en 0.9.14</kbd> un verrou écrit par cette version est
  laissé au relais, qui reconnaît lui-même un verrou périmé (voir
  [Un relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock)).
- Un port qu’un autre programme occupe, ou un relais avec un autre token : `Port
  <port> is in use by another program, or by a relay with another token.` et
  une indication pour choisir un autre port avec `oar setup --port <port>`.
- Dans WSL, elle avertit quand Windows occupe le port ([WSL](#wsl)).

Code de sortie 0 : le relais tourne, ou reprend encore sa base de données. Code
de sortie 1 : pas de config, un checkout git, le port est pris, ou le relais
n’a pas démarré.

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

A besoin d’une config (code 1 sans config).

- Le relais est prié de s’arrêter via sa propre interface et s’arrête dès
  qu’aucun turn ne tourne. Si des turns tournent, `Waiting for the relay's running turns to
  finish …` s’affiche. `oar stop` attend jusqu’à 30 secondes, puis affiche `The
  relay is stopped.`, ou `The relay is still busy; it stops by itself when its
  running turns finish (at once: oar stop --now).` Les deux cas sortent avec le code 0.
- <kbd>Ajouté en 0.9.20</kbd> Cela vaut aussi sous le service systemd. L’unité reste
  activée, et la ligne ajoute `The service stays enabled: it starts again at
  the next boot, or with: oar start`. Avant 0.9.20, le service était arrêté
  immédiatement.
- `--now` n’attend pas. Sous le service, elle lance `systemctl --user stop oar`,
  qui met fin aux turns en cours, et affiche `The relay service is stopped. It starts
  again at the next boot (without lingering: at the next login); to take it
  out: oar service remove`. Sans le service, elle demande au relais de
  s’arrêter immédiatement. Sous le service, un relais qui ne répond pas est
  arrêté via `systemctl` de la même façon.
- <kbd>Ajouté en 0.9.27</kbd> `--now` demande d’abord dans un terminal, `Stop the relay now?
  Running turns are cut off. [y/N]`. Sans terminal, elle exige `--yes` et
  sinon affiche `No terminal to ask on. To go ahead without the question,
  run: oar stop --now --yes` (code 1). C’est un garde-fou contre une erreur de manipulation, pas une
  protection.
- <kbd>Ajouté en 0.9.27</kbd> Sans le service, `oar` s’adresse au relais avec son propre
  [token d’agent](#agent-token), directement par le loopback. Un relais d’une version
  antérieure, ou un appel qui passe par un proxy, répond `The relay refused: stopping
  it is for you to do in the web UI (︙ → Restart web relay), since the oar
  command holds an agent token, not the relay token.`
- Aucun relais en marche : `The relay is not running.`, code 0.
- Port occupé par autre chose : `Port <port> is in use by another program, or
  by a relay with another token.`, code 1. Si le fichier de verrou nomme un
  processus actif de cette installation, une seconde ligne donne son ID de
  processus et vous dit de le redémarrer depuis son interface web,
  avec [**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#restart) (︙ → Redémarrer le relais web),
  ou de terminer ce processus.
- `The relay did not accept the stop request.` ou un `systemctl` en échec : code 1.

Sous Windows, et là où le service est installé mais ne tourne pas, le relais
est arrêté via sa propre interface ; `--now` lui demande alors de ne pas attendre. Voir
[Redémarrer le relais](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart) pour ce
qu’un arrêt fait aux turns en cours.

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

Redémarre un relais en marche pour qu’il charge une nouvelle version et relise
la config, puis affiche l’URL du relais. Un relais arrêté est démarré à la
place, comme avec [`oar start`](#start). A besoin d’une config.

- <kbd>Ajouté en 0.9.20</kbd> Quand le service systemd tourne, le relais est lui aussi
  sollicité et attend ses turns en cours. Il confie ensuite le redémarrage à
  systemd, qui redémarre tout le service avec le code présent sur le disque.
  Avant 0.9.20, systemd le redémarrait immédiatement et les turns en cours
  prenaient fin.
- `--now` n’attend pas. Sous le service, elle lance `systemctl --user restart
  oar`, après avoir remis à zéro le délai de redémarrage croissant de l’unité,
  et les turns en cours prennent fin ([Redémarrer le relais](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart)).
  Sans le service, le relais redémarre immédiatement, comme avec
  **Restart now** (Redémarrer maintenant). Sous le service, un relais qui ne
  répond pas ou refuse est redémarré via `systemctl` de la même façon. <kbd>Ajouté en 0.9.27</kbd> Comme `oar stop --now`,
  elle demande `Restart the relay now? Running turns are cut off. [y/N]` dans un
  terminal et exige `--yes` sans terminal.
- Le relais est prié de redémarrer et attend ses turns en cours. La
  commande attend jusqu’à 60 secondes que le relais réponde sur le port de la
  config avec le token de la config, puis affiche `The relay restarted.` Si des turns tournent encore :
  `The relay is still busy; it restarts by itself when its running
  turns finish.`, code 0. <kbd>Ajouté en 0.9.13</kbd> Le redémarrage est mis en file comme
  avec **🌄 Restart web relay** : les navigateurs affichent sa bannière, et
  après le délai **Ask after a queued relay restart has waited** (Demander quand un redémarrage du relais en file a attendu),
  il y demande s’il faut redémarrer maintenant, continuer d’attendre ou annuler
  ([Le redémarrage attend](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#queued)).
- Code 1 avec `The relay came back on its earlier port and token: it was
  started with fixed ones (on its command line). Stop it, then run: oar
  start` : un relais démarré avec un port et un token sur sa ligne de commande,
  par exemple par [`oar copilot`](#copilot) dans une version antérieure, les
  garde.
- Code 1 avec `The relay did not accept the restart request. Restart it from
  the web UI (︙ → Restart web relay).` ([Restart web relay](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#restart)), `systemctl --user restart oar failed`,
  ou `The relay did not come back — see <log folder>/server-err.log` (via
  le service : `see journalctl --user -u oar`).
- Un port occupé par autre chose : le message d’[`oar stop`](#stop), code 1.

<a id="status"></a>

## `oar status`

```bash
oar status
```

Affiche l’état du relais et sort avec un code qu’un script peut tester.
<kbd>Ajouté en 0.9.46</kbd> Elle ne fait que lire : elle ne démarre rien et n’écrit ni ne
supprime aucun fichier, verrou du relais compris.

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| Ligne | Signification |
|---|---|
| `Not set up yet — run: oar setup` | Pas de config ; seule la ligne de version la précède |
| `OAR <version>, schema <n>` | <kbd>Ajouté en 0.9.46</kbd> La version de cet `oar` et le schéma qu’il connaît |
| `Relay: <version>, schema <n>` | <kbd>Ajouté en 0.9.46</kbd> Ceux du relais en marche. Tant qu’aucun ne répond : `Database: schema <n> (<path>)`, lu sans modifier la base ; le schéma 0 est une base sur laquelle aucun 0.9.46 ou plus récent n’a démarré. `Relay: an older OAR, version unknown (process <pid> holds its lock)` pour un relais plus ancien qui garde son verrou et ne répond pas |
| `The relay is running on port <port> (<access>): <url>` | Le relais répond au token d’`oar`. L’*accès* vaut *LAN access* (accès LAN) ou *this machine only*. L’URL n’a pas de token |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>Ajouté en 0.9.46</kbd> Un processus vivant garde le verrou du relais, mais le relais ne répond pas : il démarre, se rétablit ou n’arrive pas à démarrer. La ligne nomme son `relay-console.log` |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>Ajouté en 0.9.46</kbd> Le relais tourne, mais son disque n’accepte plus d’écritures ; voir [Relais en pause](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold) |
| `This oar (…) is older than …` / `is newer than …` | <kbd>Ajouté en 0.9.46</kbd> Les versions ne correspondent pas ; voir [Vérification de version](#version-check) |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Rien ne répond sur le port |
| `Port <port> is in use by another program, or by a relay with another token.` | Quelque chose répond, mais ce n’est pas ce relais avec ce token |
| `Owner token: <state>` | <kbd>Ajouté en 0.9.27</kbd> Si un token du relais est défini : `set (hashed)`. Jamais le token |
| `Service: <state>` | *installed, running* (installé, en cours d’exécution), *installed* ou *not installed* (non installé) ; <kbd>Ajouté en 0.9.20</kbd> *not installed (oar.service belongs to another OAR install)* (non installé, oar.service appartient à une autre installation d’OAR) quand l’unité est celle d’une autre installation. Ligne omise là où il n’y a rien à signaler : macOS, un Linux sans session utilisateur systemd, un checkout git hors de Linux |
| `Tunnel: <state>` | Seulement quand le tunnel Cloudflare intégré est activé dans la config. Pour un relais en marche : `running`, `not connected`, `not connected (<reason>)` ou `off: <reason>`. Sinon `managed (cloudflared: <path>)` ou `managed, cannot start: <reason>` |
| un avertissement | `The relay runs with its earlier settings; restart it to apply the new ones.` après un `oar setup` qui a changé le port ou le token ; dans WSL, que Windows occupe le port |

Code de sortie 0 : le relais tourne (<kbd>Ajouté en 0.9.46</kbd> en pause aussi). Code de
sortie 3 : il est arrêté, le port est occupé par autre chose, ou il n’y a pas
de config. <kbd>Ajouté en 0.9.46</kbd> Code de sortie 4 : un processus de relais vivant
garde le verrou mais ne répond pas.

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

Affiche l’adresse à ouvrir dans un navigateur, de la même façon que se termine `oar setup`.
<kbd>Ajouté en 0.9.27</kbd> Elle n’affiche aucun token : le relais n’en garde que le hash, donc aucun fichier
n’en contient un à afficher. A besoin d’une config (code 1 sans config). Sinon, code 0.

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- Avec l’accès LAN, l’adresse est la première adresse IPv4 non interne de la
  machine, et un QR code pour elle suit la première ligne.
- Avec l’accès LAN mais sans adresse réseau : `LAN access is on, but this machine
  has no network address.` Dans le réseau par défaut de WSL (NAT), l’adresse
  est interne à WSL ; la sortie le dit et propose un tunnel ou le réseau en
  miroir comme solutions. Pas de QR code dans ces cas.
- Quand le relais en marche signale une adresse de tunnel, une ligne
  `Tunnel URL:` suit, avec un QR code pour elle.
- Une dernière ligne affiche `The relay is not running. Start it with: oar start`,
  ou, après un changement de réglage, que le relais tourne avec ses anciens
  réglages jusqu’à `oar restart`.

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>Ajouté en 0.9.27</kbd>

Affiche un lien de connexion et son QR code, qui connectent un navigateur, une seule fois, dans les
10 minutes, sans le token du relais :

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- Le lien vaut pour l’adresse qu’un téléphone joint : le tunnel, sinon l’adresse
  LAN. Avec un accès pour cette machine uniquement, elle affiche `That address is this
  machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.`
- Elle ne fonctionne que dans un terminal : sans terminal sur son entrée et sa sortie, elle affiche
  `oar url --sign-in prints a sign-in link only in a terminal (stdin and
  stdout); --yes does not change that. In the web UI: Settings → Security →
  Sign in another device.` Elle refuse aussi quand `OAR_AGENT_TOKEN` est défini (le
  shell d’un agent) et quand le relais ne tourne pas.
- Un nouveau lien remplace le précédent, qui ne fonctionne alors plus ; la commande
  le signale.
- Le relais crée au plus 3 liens de ce type en 10 minutes. Tous les autres navigateurs
  connectés sont avertis de la nouvelle connexion ([Avis de nouvelle
  connexion](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#new-signins)), et la liste des navigateurs indique *from
  the terminal (oar url --sign-in)* pour lui.
- Rien de tout cela n’est une frontière face à un agent sur la même machine ; voir
  [Limites de cette protection](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#not-closed).

<a id="agent-token"></a>

## `oar agent-token` <kbd>Ajouté en 0.9.27</kbd>

```bash
oar agent-token
```

Affiche un token d’agent (`oara1_…`) pour les scripts sur l’hôte du relais. Envoyez-le sous la forme
`Authorization: Bearer <token>` : il ouvre les routes que les agents peuvent utiliser, comme
`relay_tool` ou mettre un redémarrage en file, jamais les vôtres (voir
[Ce que les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens)). <kbd>Ajouté en 0.9.47</kbd> Il envoie un
prompt à une session par `relay_tool` `send` ; un `POST /api/message` direct seulement tant que
**Settings → Security → Direct prompts from host scripts** (Réglages → Sécurité → Prompts directs
des scripts de l’hôte) est activé (voir
[Prompts des agents et des scripts](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#prompts)). Ce n’est pas le token du
relais, qu’aucun fichier ne contient. Dans une session, `OAR_AGENT_TOKEN` est déjà
défini. Avant le premier démarrage du relais, elle affiche `No agent token yet: the relay
makes its agent key at its first start (oar start).` et sort avec le code 1.

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

Installe une version plus récente d’OAR depuis npm et demande à un relais en
marche de redémarrer. C’est le pendant en terminal du bouton **Update** dans
**Settings → General** (Réglages → Général) ([Mettre à jour OAR](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#web)). Un
checkout git affiche `This install runs from a git checkout — update with git
pull, then restart the relay.` et sort avec le code 1.

| Option | Valeur | Par défaut | Effet |
|---|---|---|---|
| `--beta` | aucune | désactivé | Prend la version du canal beta dans le manifeste de mise à jour ([Canaux](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#channels)). Sans elle, une version beta suit le canal beta et toute autre suit stable. Un canal sans version se rabat sur stable |
| `--to` | `X.Y.Z`, éventuellement avec une préversion (`X.Y.Z-beta.N`) | la plus récente du canal | Installe exactement cette version, directement depuis npm, sans le manifeste. Les versions plus anciennes marchent aussi ; elle ne compare pas avec la version en marche |

> [!WARNING]
> **Écrivez --to avec une espace**
>
> `--to 0.9.2` fonctionne. `--to=0.9.2` passe la vérification de la ligne de
> commande mais est ignoré : `oar update` installe alors la version la plus
> récente du canal.

Ce qu’elle fait :

1. Sans `--to`, récupère `https://oar.sh/latest.json` (5 secondes), à chaque
   exécution, que la [vérification automatique](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#check) soit
   activée ou non dans l’interface web.
2. Si la version du canal n’est pas plus récente que celle en marche : `Already up to
   date (<version>).`, code 0.
3. Affiche `Updating @oar-sh/oar <old> -> <new> ...` et lance `npm install -g
   @oar-sh/oar@<version>`. Hors Windows, elle lance
   le npm situé à côté du Node.js qui exécute `oar`, dans le préfixe où se
   trouve le paquet ; sous Windows, `npm.cmd`. npm affiche sa propre sortie ;
   puis `Installed @oar-sh/oar@<version>.`
   <kbd>Ajouté en 0.9.24</kbd> Elle ne passe aucun `--allow-scripts`, car aucun paquet de
   0.9.24 n’a de script d’installation ; 0.9.23 passe `--allow-scripts=koffi`.
   <kbd>Ajouté en 0.9.33</kbd> Elle passe `--ignore-scripts`. Voir [npm 12 et les scripts d’installation](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#allow-scripts)
   et, pour `--to 0.9.23`, [Revenir à 0.9.23](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-23).
4. <kbd>Ajouté en 0.9.23</kbd> Sous Termux, ARM 32 bits et FreeBSD, compile le binding
   SQLite comme le fait [`oar build-native`](#build-native). <kbd>Ajouté en 0.9.33</kbd> Avant
   l’étape 3, elle vérifie la présence de node-gyp, de Python 3, de make
   (`gmake` sous FreeBSD) et d’un compilateur C++ ; s’il en manque un : `Not
   updated to <version>: its SQLite binding could not be built here (…).`, ce
   qu’il faut installer, code 1, rien d’installé. Si la compilation échoue, elle
   garde le binding en cours d’exécution quand better-sqlite3 est dans la même
   version, ou réinstalle la version en cours : `Not updated: <version> cannot
   run here without that build, so <running> is installed again, whole. The
   relay keeps running it.`, code 1. Seulement si cela échoue aussi : `The relay
   keeps running the version it has loaded. Run oar build-native, then restart
   it.`, code 1. Aucun redémarrage n’est demandé après un échec.
5. <kbd>Ajouté en 0.9.28</kbd> Supprime le wrapper d’extension de la Copilot CLI qu’`oar copilot`
   écrivait dans une version antérieure dans `~/.copilot/extensions/web-relay/`,
   et qui échouerait désormais à chaque démarrage de la Copilot CLI : `Removed the Copilot CLI
   wrapper an earlier version wrote: <path>`. Un wrapper modifié à la main, ou
   dont l’extension est encore là (une autre installation d’une version
   antérieure), reste.
6. Si un relais tourne, lui demande de redémarrer une fois la queue inactive (`Relay restart
   requested — it restarts once the queue is idle.`) ; s’il n’y en a pas, `No running
   relay detected — the update loads on the next start.` Un refus affiche `Could
   not request a relay restart; restart it manually to load the update.`
   <kbd>Ajouté en 0.9.27</kbd> Elle le demande avec le propre [token d’agent](#agent-token) d’`oar`.

> [!NOTE]
> **Mettre à jour depuis la 0.9.26 ou antérieure sans le service systemd**
>
> Après la mise à jour vers 0.9.27, un relais démarré avec `oar start` (macOS, ou Linux
> sans le service utilisateur), par le démarrage automatique de Windows ou par `oar copilot` d’une version
> antérieure doit être
> arrêté et redémarré une fois de lui-même : son processus de surveillance garde encore l’ancien token
> du relais sur sa ligne de commande. Voir [Notes de mise à niveau pour
> 0.9.27](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-27).

Code de sortie 0 : installé, ou déjà à jour. Code de sortie 1 : un checkout git ;
`--to` n’est pas une version comme `0.9.2` ; le manifeste ne peut pas être
récupéré (`Could
not fetch <url>.`), a un autre `schemaVersion` que 1, ou ne contient aucune
version utilisable ; `npm install` a échoué (`the running install is unchanged`) ;
<kbd>Ajouté en 0.9.23</kbd> le binding SQLite n’a pas été compilé.

| Variable | Effet |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | Bloque la requête du manifeste. `oar update` sort alors avec le code 1 et renvoie vers `oar update --to X.Y.Z`, qui fonctionne toujours |
| `OAR_UPDATE_MANIFEST_URL` | Lit le manifeste depuis cette URL à la place |

<a id="build-native"></a>

## `oar build-native` <kbd>Ajouté en 0.9.23</kbd>

```bash
oar build-native [--force]
```

Compile le binding SQLite de better-sqlite3 dans le paquet installé.
better-sqlite3 fournit un binding précompilé pour Linux, macOS et Windows sur
x64 et arm64 ; là, la commande affiche `better-sqlite3 ships a prebuilt SQLite
binding for <platform>-<arch>; nothing to build.` et sort avec 0, si bien qu’un
installateur peut la lancer partout. Partout ailleurs, sous Android avec
Termux, sur ARM 32 bits et sous FreeBSD, elle compile le binding avec node-gyp :
celui qui vient avec npm, <kbd>Ajouté en 0.9.33</kbd> sinon un node-gyp global (`npm install
-g --ignore-scripts node-gyp`) ; elle ne se rabat plus sur `npx --yes node-gyp`.
Il faut Python 3, make et un compilateur C++ ; sous Termux, `pkg install python clang make`. Dans un
checkout git, c’est `node bin/oar.js build-native`.

| Option | Valeur | Par défaut | Effet |
|---|---|---|---|
| `--force` | aucune | désactivé | Compile aussi là où un binding précompilé est fourni. Cela ne teste que les outils de compilation : better-sqlite3 charge d’abord son binding précompilé |

Elle affiche `Building the SQLite binding of better-sqlite3 for <platform>-<arch>
in <folder>; this takes a few minutes.`, la sortie de la compilation elle-même,
puis ouvre une base de données avec le nouveau binding pour le vérifier, et
termine par `The SQLite binding
is built.` Une compilation peut durer jusqu’à 30 minutes avant d’être arrêtée.
En cas d’échec, elle affiche `The build of the SQLite binding failed: <reason>.`
et, quand un outil manque, ce qu’il faut installer : `Install the build tools first: pkg
install python clang make, then run oar build-native again.` sous Termux, ou
`Install Python 3, make and a C++ compiler (build-essential on Debian and
Ubuntu), then run oar build-native again.` ailleurs. Sans une telle indication,
elle affiche la fin de la sortie de la compilation.

Le bouton **Update** et [`oar update`](#update) lancent eux-mêmes la même
compilation sur ces plateformes, avant que le relais ne redémarre. Un relais
démarré sans le binding affiche ceci, puis s’arrête :

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

Code de sortie 0 : compilé, ou rien à compiler. Code de sortie 1 : la
compilation a échoué, ou le binding compilé ne se charge pas.

<a id="sdk"></a>

## `oar sdk` <kbd>Ajouté en 0.9.24</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

Le relais télécharge les [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks)
à la demande. `oar sdk` et `oar sdk status` affichent les mêmes lignes que la
partie SDK d’agent de [`oar doctor`](#doctor), lues sur le disque seul, et
sortent avec 0.

`oar sdk install` en installe un tout de suite, sans le relais, pour un hôte
sans interface dont l’interface web pose problème : `claude` est le Claude Agent
SDK des chats Claude, Claude API et DeepSeek, `cursor` le Cursor SDK, et
`koffi` l’utilitaire Windows, Windows uniquement. La commande utilise le même
dossier, les mêmes versions, les mêmes limites et le même verrou que le relais,
si bien qu’elle attend un relais qui installe le même SDK pendant ce temps. La
sortie de npm s’affiche en continu dans le terminal. Dans un checkout git,
c’est `node bin/oar.js sdk install …`.

| Option | Valeur | Par défaut | Effet |
|---|---|---|---|
| `--reinstall` | aucune | désactivé | Réinstalle la version fixée, même quand elle est déjà installée |

Elle se termine par `[oar] <SDK> <version> is ready in <folder>.` et le code
de sortie 0. Une installation qui échoue affiche le SDK et l’erreur et sort
avec 1, par exemple
`[oar] Windows helper (koffi) is not available on this platform (linux-x64).`
Sans le SDK, elle affiche `[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` et sort avec 2. <kbd>Ajouté en 0.9.27</kbd> Un `--reinstall` qui échoue
le dit et nomme le dossier qui reste utilisé, `[oar] <SDK>: the reinstall
failed: <reason>. The installed folder <folder> stays in use.`, et sort avec 1 ;
avant, elle disait que le SDK était prêt.

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

Démarre le relais à chaque ouverture de session. `oar service` seul équivaut à
`oar service status`. Un checkout git est refusé (code 1), <kbd>Ajouté en 0.9.20</kbd> sauf sous Linux. La page
[Démarrer le relais automatiquement](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29) explique
le service du point de vue du propriétaire.

<a id="service-linux"></a>

### Linux

Une unité systemd *utilisateur*, `oar.service`, dans `~/.config/systemd/user/`.
Elle exécute le relais avec les dossiers de config, de données et de journaux
de cette installation et le `PATH` de votre shell, plus `~/.local/bin` et le
dossier du Node.js utilisé.
<kbd>Ajouté en 0.9.20</kbd> Après un plantage, le superviseur propre au relais le relance
deux fois ; ensuite systemd le redémarre au bout de 2 secondes, puis avec des
attentes plus longues jusqu’à 5 minutes, et n’abandonne jamais ; avec un
systemd antérieur à 254, c’est toutes les 10 secondes. Jusqu’à 0.9.19, systemd
le redémarrait 5 secondes après un plantage.

| Mot | Ce qu’il fait |
|---|---|
| `install` | A besoin d’une config. Écrit l’unité ; lance `loginctl enable-linger` pour que le relais survive à une déconnexion (en cas d’échec, affiche la commande à lancer vous-même) ; recharge systemd ; arrête un relais lancé à la main pour que le service puisse prendre le port ; active et démarre le service. Si ce relais ne s’arrête pas, le service est activé et prend la relève au prochain démarrage (sans lingering, à la prochaine ouverture de session), ou une fois ce relais arrêté, quand vous lancez `oar start`. Quand le service tourne déjà et que l’unité a changé : `The new unit applies at the next restart: oar restart --now` |
| `remove` | Désactive et arrête le service, supprime l’unité, recharge systemd. `The service is not installed.` s’il n’y en a pas |
| `status` | `Service: installed, running`, `installed, not running`, `not installed`, ou <kbd>Ajouté en 0.9.20</kbd> `not installed for this install`. Puis `Unit: <path> (<whose>)`, une ligne `Drop-in: <file> (your own settings, kept)` par fichier dans `oar.service.d/`, et `Lingering is off: the relay stops when you log out.` quand c’est le cas |

<kbd>Ajouté en 0.9.20</kbd> *Whose* vaut `written by OAR for this install`, `written by an
earlier OAR version`, `written by OAR for another install (<folder>)` ou
`hand-made`. Une unité faite à la main ou appartenant à une autre installation
est laissée telle quelle par `install`, `remove` et `oar setup --start`, qui la
nomment ; `install` et `remove` sortent alors avec le code 1 :

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| Option | Effet |
|---|---|
| `--replace` | <kbd>Ajouté en 0.9.20</kbd> Remplace l’unité faite à la main par celle de cette installation avec `install`, ou la supprime avec `remove`, après en avoir gardé une copie sous le nom `oar.service.bak` à côté d’elle, ou `oar.service.bak-2` si ce nom est pris : `Kept a copy of <unit> as <copy>` |

<kbd>Ajouté en 0.9.20</kbd> Dans un checkout git, `node bin/oar.js service install` écrit
une unité qui lance `node server/server.js` dans le checkout, sur la config,
les données et les journaux propres au checkout, comme le fait `npm start`.
Les variables définies dans votre shell, comme
`COPILOT_WEB_RELAY_DATA_DIR`, ne sont pas reprises ; `install` nomme chacune
d’elles et indique de la placer dans un fichier de `oar.service.d/`. Une unité
faite à la main ne compte comme le service du checkout que si son `ExecStart`
lance `<checkout>/server/server.js`.

Sans session utilisateur systemd, la commande le signale et sort avec le code 1.
Dans WSL, le message ajoute comment activer systemd : `systemd=true` sous
`[boot]` dans `/etc/wsl.conf`, puis `wsl --terminate <distro>` depuis Windows.

<a id="service-windows"></a>

### Windows

Une entrée dans votre dossier Démarrage lance le relais quand vous ouvrez une
session.

| Mot | Ce qu’il fait |
|---|---|
| `install` | A besoin d’une config. Active le démarrage à l’ouverture de session ; ne démarre pas le relais tout de suite (`Start it now with: oar start`) |
| `remove` | Le désactive : `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`, `on, at boot (scheduled task)` ou `off` |

Un lancement au démarrage de la machine via une tâche planifiée se met en place
avec [`oar autostart boot`](#autostart) ou dans l’interface web sous
**Settings → General → Autostart (Windows)** (Réglages → Général → Démarrage automatique sous Windows)
([Windows](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-boot)). Tant que cette tâche
est prête, `install` et `remove` refusent (code 1) avec `The relay starts at boot through a scheduled task. Change
that with oar autostart signin|off, or in the web UI: Settings → General →
Autostart (Windows).` ; `status` la signale.

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start`,
code 1 pour chaque mot.

Code de sortie 0 : fait, ou `status`. Code de sortie 1 : un checkout git hors
de Linux, macOS, pas de session utilisateur systemd, pas de config pour
`install`, une unité faite à la main sans `--replace`, une tâche de
démarrage planifiée sous Windows, ou le relais n’a pas démarré après `install`.
Code de sortie 2 : un mot autre que les trois, ou un second mot.

<a id="autostart"></a>

## `oar autostart` <kbd>Ajouté en 0.9.15</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

Change la façon dont le relais de cette installation démarre tout seul.
`oar autostart` seul équivaut à `oar autostart status`. Un checkout git est refusé (`This is a git checkout —
autostart is for global installs.`, code 1). `signin` et `boot` ont besoin
d’une config ; `off` et `status`, non. [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows)
explique les modes du point de vue du propriétaire.

<a id="autostart-windows"></a>

### Windows

| Mot | Ce qu’il fait |
|---|---|
| `signin` | Écrit l’entrée dans votre dossier Démarrage, et supprime la tâche de démarrage s’il y en a une (une invite administrateur). Affiche `The relay starts when you sign in to Windows.` Ne démarre pas le relais tout de suite |
| `boot` | Enregistre la tâche planifiée `oar-relay` et son lanceur (une invite administrateur : `Confirm the administrator prompt to register the boot task …`), et supprime l’entrée d’ouverture de session. Affiche `The relay starts at boot, before anyone signs in (scheduled task \oar-relay).` Déjà en mode boot, elle ne change rien et ne déclenche aucune invite ; si le lanceur généré manque ou provient d’une version antérieure, elle enregistre de nouveau la tâche, avec une invite administrateur |
| `off` | Supprime la tâche de démarrage (une invite administrateur) et l’entrée d’ouverture de session. `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | Le mode et chaque entrée, chacune marquée `(generated by OAR)` ou `(hand-made)` ; voir [État](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-status) |

L’invite administrateur apparaît sur le bureau du PC lui-même et est attendue
jusqu’à 2 minutes. Seul l’appel `schtasks` s’exécute avec élévation. Une invite
refusée ne change rien (`Nothing changed: the administrator prompt was declined.`).
Après un changement avec `--replace`, chaque copie est nommée : `Kept a copy of <entry>
as <copy>`. Un changement qui a échoué après l’invite remet en place les
tâches qu’il a supprimées, et sa ligne d’erreur se termine par `Copies kept: …`.

Seules les entrées générées par OAR sont supprimées ou écrasées. Tant qu’une
entrée créée ou modifiée à la main resterait à côté du nouveau mode, ou serait
remplacée par lui, rien ne change et l’entrée est nommée ; voir
[Entrées qu’OAR n’a pas créées](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-hand-made).

| Option | Effet |
|---|---|
| `--replace` | Remplace les entrées faites à la main par celles d’OAR. Elle garde d’abord une copie de chacune, sous la forme `<name>.bak` dans le dossier OAR : pour un lanceur, à côté de lui ; pour une tâche, son XML exporté (`<task>.task.xml.bak`) ; pour une entrée du dossier Démarrage, sa copie. Sans `--replace`, une entrée faite à la main n’est jamais modifiée |

Une tâche de démarrage qui ne peut pas être lue, par exemple avec l’erreur *Access is denied*
(Accès refusé), bloque tout changement, `--replace` compris : `Nothing changed: the boot task could not be
read (<reason>).`

<a id="autostart-other"></a>

### Linux et macOS

Sous Linux, les mots correspondent à [`oar service`](#service) : `signin` et
`boot` lancent `oar service install`, `off` lance `oar service remove`, `status`
lance `oar service status`. Avec le lingering, le service démarre au démarrage
de la machine. Sous macOS : `Autostart is not supported on macOS yet. Start the relay with: oar start`,
code 1.

Code de sortie 0 : fait, ou `status`. Code de sortie 1 : un checkout git, macOS,
pas de config pour `signin` ou `boot`, une entrée faite à la main qui gêne, une
invite administrateur refusée ou en échec, une tâche de démarrage illisible, ou
une entrée d’ouverture de session qui ne peut pas être modifiée ; sous Linux,
ceux d’`oar service`. Code de sortie 2 : un autre mot, un second mot, ou une
autre option.

<a id="uninstall"></a>

## `oar uninstall` <kbd>Ajouté en 0.9.15</kbd>

```bash
oar uninstall [--purge] [--yes]
```

Retire OAR de la machine et garde vos données. Un checkout git est refusé
(`This is a git checkout — there is no global package to uninstall.`, code 1).
<kbd>Ajouté en 0.9.27</kbd> Dans un terminal, elle demande d’abord `Uninstall OAR? The relay stops
and the package is removed (the data stays unless --purge). [y/N]` ; sans
terminal, elle exige `--yes`. Avec `--purge`, elle pose ensuite ses questions (ci-dessous) ;
puis, dans l’ordre :

1. Arrête le relais, comme le fait [`oar stop`](#stop) : elle attend les turns en cours.
   Un relais encore occupé ensuite met fin à la commande (`The relay finishes
   its running turns first; it stops by itself after them.`), et rien d’autre
   n’est modifié. Un relais qui détient son verrou sans répondre, pendant qu’il
   reprend une base de données ou démarre, y met fin aussi : `The relay (process <pid>) is
   bringing over its database and does not answer yet; once oar status says it
   runs, run oar uninstall again.`, ou `A relay (process <pid>) holds <lock>
   without answering; stop it (oar stop, or end process <pid>).`
2. Supprime les entrées de démarrage automatique qu’OAR a générées pour cette
   installation : sous Windows, la tâche de démarrage (une invite administrateur)
   avec son lanceur et son XML de tâche, et l’entrée d’ouverture de session ;
   sous Linux, l’unité systemd, si c’est celle qu’a écrite `oar service install`.
   Puis le wrapper d’extension de la Copilot CLI dans
   `~/.copilot/extensions/web-relay/` qu’`oar copilot` a écrit pour cette
   installation dans une version antérieure.
   Une entrée ou un wrapper créé ou modifié à la main, ou appartenant à une
   autre installation, reste en place et est nommé (`Left as it is: <path> (hand-made)`).
3. Avec `--purge`, supprime les données (ci-dessous).
4. Lance `npm uninstall -g @oar-sh/oar` en arrière-plan, avec le npm situé à
   côté du Node.js qui exécute `oar` et dans le préfixe où se trouve le paquet
   (sous Windows, `npm.cmd`). npm ne peut pas supprimer un paquet pendant qu’il
   tourne : cette étape attend donc que `oar` soit terminée (jusqu’à 2 minutes),
   puis écrit le résultat de npm dans `oar-uninstall.log` : dans le dossier
   `logs` d’OAR, ou, avec `--purge`, dans le dossier temporaire.

Elle se termine par ce qu’elle a fait :

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

Quand le dossier de données se trouve hors du dossier d’état, la ligne nomme
les deux. Les workers de session continuent de tourner quand le relais s’arrête,
et npm ne peut pas supprimer les fichiers qu’un programme en marche détient.
Quand des programmes tournent encore depuis le paquet, la commande donne leurs
ID de processus, et npm laisse leurs fichiers dans un dossier caché `.oar-*` à
côté de l’emplacement du paquet ; le journal nomme ce dossier. Supprimez-le une
fois qu’ils sont terminés, au plus tard après un redémarrage de la machine.

Si une étape échoue, la commande s’arrête avec la raison (par exemple `Uninstall
stopped: <reason>.` ou `The relay did not stop.`), puis `Done: …` et
`Not done: the autostart entries; the package.` (avec `--purge`, aussi `the
data`), et `Run oar uninstall again once that is sorted out.` (avec
`--purge` : `oar uninstall --purge`).

| Option | Effet |
|---|---|
| `--purge` | Supprime aussi définitivement le dossier d’état : la config, la base de données avec toutes les conversations, <kbd>Ajouté en 0.9.20</kbd> ses sauvegardes, les fichiers envoyés et les journaux, <kbd>Ajouté en 0.9.24</kbd> ainsi que les SDK d’agent dans `sdks/` ; un dossier que `OAR_SDK_DIR` place hors du dossier d’état reste. Elle affiche d’abord `--purge deletes <folder> for good: …`, puis vous demande de taper `delete` (`Type "delete" to confirm: `) ; toute autre saisie y met fin avec `Not confirmed. Nothing was changed.` Ctrl+C, ou l’absence d’entrée à lire, y met fin avec le code de sortie 130, sans rien modifier |

Avec `--purge`, certains dossiers reçoivent une question à part, `[y/N]`, après
le `delete` : le dossier d’état quand il se trouve dans un checkout git,
`rescued-package-data` (des données qu’une version antérieure gardait dans son
paquet), et un dossier de données hors du dossier d’état (`dataDir` dans la
config, ou `COPILOT_WEB_RELAY_DATA_DIR`). Quoi que vous tapiez, `--purge` ne
supprime rien dans un dossier d’état qui est la racine d’un lecteur ou d’un
système de fichiers, votre dossier personnel ou un dossier au-dessus, un
dossier système ou un dossier au-dessus d’un dossier système, un dossier situé
dans le dossier Windows, un checkout git, ou un dossier qui ne contient ni
config ni base de données OAR :
`--purge deletes nothing in <folder> (<reason>). Nothing was changed.`
Un dossier supplémentaire de ce genre n’est pas proposé (`Not deleted, and not offered: …`).
<kbd>Ajouté en 0.9.20</kbd> Les sauvegardes situées dans un `dbBackups.dir` hors du dossier
d’état ne sont pas supprimées : `Not deleted: the database backups in <folder> (dbBackups.dir in the
config); delete them yourself if you want them gone.`

Code de sortie 0 : la suppression du paquet est lancée. Code de sortie 1 : un
checkout git ; un dossier d’état que `--purge` refuse ; `delete` non tapé ; un
relais qui ne s’est pas arrêté ou qui détient son verrou sans répondre ; une
entrée de démarrage automatique qui n’a pas pu être supprimée (une invite
refusée, une tâche de démarrage illisible) ; un dossier qui n’a pas pu être
supprimé ; npm n’a pas pu être lancé (`remove it yourself: npm
uninstall -g @oar-sh/oar`). Code de sortie 2 : une autre option. Code de sortie 130 :
Ctrl+C à une question.

<a id="copilot"></a>

## `oar copilot`

Retiré en 0.9.28, avec la session Copilot dans le terminal qu’il ouvrait.
Copilot tourne dans la page web du relais ; démarrez le relais avec
[`oar start`](#start) ou le [service](#service). `oar copilot`,
`oar -- <args>`, `--install-extension` et `--no-install-extension` affichent
désormais le texte d’aide après cette ligne et sortent avec le code 2 :

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) et le premier démarrage du relais suppriment le wrapper
qu’`oar copilot` écrivait dans `~/.copilot/extensions/web-relay/` ; voir
[Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#outside).
<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

Affiche ce que `oar` trouve. Pas d’options, ne modifie rien, sort avec le code 0.

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| Ligne | Signification |
|---|---|
| `mode` | `global install` ou `git checkout` |
| `state root` | Le dossier d’état ; `(repo-local server/)` dans un checkout git |
| `config` | Le chemin de la config, avec `(missing — run: oar setup)` quand il n’y en a pas ; `port`, `owner token` et `tunnel` sont alors omis |
| `port` | Le port de la config ; `localhostOnly: yes` signifie cette machine uniquement, `no` le réseau |
| `owner token` | <kbd>Ajouté en 0.9.27</kbd> `set (hashed)` quand le relais garde le hash d’un token ; jamais le token. Avant 0.9.27, la ligne était `auth token`, `set` ou `MISSING` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` ou `managed, cannot start: <reason>` |
| `database` | Le chemin et la taille en Mo, ou `(not created yet)`. <kbd>Ajouté en 0.9.20</kbd> Le fichier est `oar.db`, ou `copilot.db` sur une installation antérieure à 0.9.20. Les lignes en dessous nomment ce qui est inhabituel : `copilot.db` à côté de `oar.db`, que le prochain démarrage compare, ou un `-wal` ou un `-shm` sans sa base de données |
| `backups` | <kbd>Ajouté en 0.9.20</kbd> Le dossier de sauvegarde, ou la raison pour laquelle rien n’y est écrit. En dessous : si le relais sauvegarde au démarrage et combien de sauvegardes il conserve, le dernier résultat (`written <file>`, ou `skipped:` ou `failed:` avec la raison), les sauvegardes propres à ce relais, et les autres fichiers du dossier, qui ne sont jamais concernés par la rotation. Voir [Sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) |
| `provider CLIs` | `copilot`, `claude` et `grok` : la première ligne de `<cli> --version` (coupée à 60 caractères), `installed` s’il n’y en a pas, `not found` si la commande échoue ou manque (limite de 5 secondes ; <kbd>Ajouté en 0.9.28</kbd> 30 secondes pour `copilot`, dont la première exécution après une installation ou une mise à jour le décompresse). Avant 0.9.28, la première ligne était `gh (Copilot)`, la CLI GitHub. <kbd>Ajouté en 0.9.24</kbd> Cursor n’a pas de ligne ici : il n’a pas besoin de CLI, et son SDK figure sous `agent SDKs` |
| `agent SDKs` | <kbd>Ajouté en 0.9.24</kbd> Le dossier des SDK, puis une ligne par SDK avec la version que fixe cette version d’OAR et son état : `ready` ; `not installed (installs on first setup or first chat)` ; `<version> installed; the relay installs <pinned> at its next start or first chat` après une mise à jour ; `not available on this platform`. `koffi` n’est listé que sous Windows. Dans un checkout git qui fait tourner ses devDependencies, la première ligne indique `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)`, et chaque SDK `from the checkout (devDependency)`. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks) |
| `warning` | Dans WSL, quand Windows occupe le port du relais |

<a id="backup"></a>

## `oar backup` <kbd>Ajouté en 0.9.20</kbd>

```bash
oar backup [--reason <text>]
```

Copie la base de données du relais dans le dossier de sauvegarde, sans risque
y compris pendant que le relais tourne. La copie s’appelle
`oar-<version>-<time>-manual.db`, ou porte la raison que vous donnez à la
place de `manual` : `--reason before-cleanup` ou
`--reason=before-cleanup`, réduite aux minuscules, aux chiffres et aux tirets.
Elle compte dans `dbBackups.keep` comme les copies que le relais fait au
démarrage d’une nouvelle version, et la même rotation et les mêmes cas où la
copie est sautée s’appliquent ; voir
[Sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup). Elle fonctionne aussi dans un checkout git, sous la forme `node bin/oar.js backup`.

Elle ne crée jamais de base de données : `No database in <folder> to back up (neither
oar.db nor copilot.db).` Quand une autre sauvegarde de la même base de données
est en cours : `Not
backing up now: another backup of this database is running (process <pid>);
run oar backup again once it is done.`

Code de sortie 0 : une copie a été écrite, ou sautée avec un avertissement, par
exemple un disque plein ou un dossier contenant un fichier `DO_NOT_TOUCH`. Code
de sortie 1 : aucune copie n’a pu être faite.

<a id="help"></a>

## `oar help` et `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` affiche le texte d’aide. `version` affiche la version installée, par
exemple `0.9.20`. Les deux sortent avec le code 0. `--version` et `-v` ne
fonctionnent que sans commande.

<a id="files"></a>

## Où `oar` garde ses fichiers

`oar` travaille sur une seule installation : le paquet depuis lequel elle a été
lancée et son dossier d’état.

| Installation | Dossier d’état | Config | Données | Journaux |
|---|---|---|---|---|
| Globale, macOS et Linux | `~/.oar` | `config.json` dedans | `data/` | `logs/` |
| Globale, Windows | `%APPDATA%\oar` | `config.json` dedans | `data\` | `logs\` |
| Checkout git | `server/` du checkout | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs` (Windows : `%LOCALAPPDATA%\copilot-remote\logs`) ; `npm start` écrit dans `server/logs` |

`OAR_STATE_ROOT` déplace le dossier d’état d’une installation globale. Un
dossier de paquet qui contient `.git` compte comme un checkout git. Le dossier
de données contient la base de données, <kbd>Ajouté en 0.9.20</kbd> `oar.db` ou, sur les
installations plus anciennes, `copilot.db`, le fichier de verrou
`relay-server.lock` et, entre un `oar setup` et le redémarrage qui l’applique,
`relay-previous.json`. Les journaux sont `server.log` et `server-err.log`.
Autres emplacements où `oar` écrit :
`~/.config/systemd/user/oar.service` (service Linux), `oar-web-relay.cmd` dans
le dossier Démarrage de Windows, `oar-web-relay-launcher.cmd`, le XML de la
tâche de démarrage, `oar-relay-elevate.ps1`, `oar-web-relay.log` et
`oar-web-relay-launcher.log` dans `%APPDATA%\oar`.
`oar update` et `oar uninstall` suppriment `~/.copilot/extensions/web-relay/extension.mjs`,
qu’`oar copilot` écrivait dans une version antérieure.
<kbd>Ajouté en 0.9.15</kbd> `oar autostart --replace` garde ses copies sous la forme
`<name>.bak` dans le dossier d’état, <kbd>Ajouté en 0.9.20</kbd> `oar service --replace` sa
copie sous le nom `oar.service.bak` à côté de l’unité, `oar backup` écrit dans
`backups/` dans le dossier d’état, et `oar uninstall` écrit `oar-uninstall.log`
dans le dossier des journaux (avec `--purge`, dans le dossier temporaire).

<a id="env"></a>

### Variables d’environnement

| Variable | Utilisée par | Effet |
|---|---|---|
| `OAR_STATE_ROOT` | toutes | Le dossier d’état d’une installation globale |
| `OAR_SDK_DIR` | `sdk`, `doctor` | <kbd>Ajouté en 0.9.24</kbd> Le dossier des SDK d’agent au lieu de `sdks` dans le dossier d’état, comme pour le relais |
| `OAR_AGENT_SDK_SOURCE` | `sdk`, `doctor` | <kbd>Ajouté en 0.9.24</kbd> `store` fait utiliser à un checkout git le dossier des SDK et ignorer les paquets de SDK installés à la main dans son `node_modules`. <kbd>Ajouté en 0.9.42</kbd> Un checkout utilise de toute façon le dossier des SDK quand il n’y a pas de tels paquets |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` bloque la requête du manifeste ; `--to` fonctionne toujours |
| `OAR_UPDATE_MANIFEST_URL` | `update` | Une autre URL pour le manifeste |
| `COPILOT_WEB_RELAY_LOG_DIR` | toutes | Un autre dossier de journaux |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`, `restart`, `setup`, `uninstall`, démarrage automatique Windows | Transmise au relais comme dossier de données quand ces commandes le démarrent, sauf par le service Linux. `setup` migre dedans, et `uninstall` le nomme et le propose avec `--purge`. `oar` lui-même cherche le fichier de verrou dans le dossier de données par défaut |
| `COPILOT_CLOUDFLARED_MODE`, `COPILOT_CLOUDFLARED_TOKEN`, `COPILOT_CLOUDFLARED_BINARY` | `status`, `doctor` | Modifient la ligne `Tunnel:` de `status` et la ligne `tunnel` de `doctor`, comme elles modifient le [tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29) du relais |
| `COPILOT_CONFIG_HOME` | `update`, `uninstall` | Le dossier personnel de Copilot dans lequel elles cherchent le wrapper qu’écrivait un ancien `oar copilot`, par défaut `~/.copilot` |
| `APPDATA`, `USERPROFILE`, `LOCALAPPDATA`, `XDG_CONFIG_HOME` | toutes | Emplacements de dossiers de Windows et anciens emplacements |
| `NO_COLOR` | menu | Désactive les couleurs |
| `PATH` | `service install` | Le service reçoit ce `PATH` (plus `~/.local/bin` et le dossier de Node.js) |

<a id="finding"></a>

### Comment `oar` trouve le relais

`oar` lit le port dans le `config.json` de l’installation et
interroge `http://localhost:<port>/api/status` avec un token : <kbd>Ajouté en 0.9.27</kbd> son propre
[token d’agent](#agent-token), créé à partir d’une clé dans le dossier de données du relais, puisque
aucun fichier ne contient le token du relais :

| Réponse | `oar` l’interprète comme |
|---|---|
| L’état d’un relais | Le relais tourne |
| Toute autre réponse (un mauvais token, un autre programme), ou aucune réponse en 2,5 secondes | Le port est occupé par un autre programme, ou par un relais avec un autre token |
| La connexion est refusée | Le relais est arrêté |

Un fichier de verrou n’est pas une preuve : il peut survivre à son relais.
`oar start` attend un relais qui le détient et ne répond
pas encore, et ne supprime qu’un verrou écrit par une version antérieure.
`oar update` considère un verrou actif comme un relais en marche.
`oar uninstall` ne continue pas tant qu’un processus actif le détient. Entre
un `oar setup` qui a changé le port ou le token et le redémarrage qui
l’applique, le relais répond encore sur les anciens ; `oar` le trouve grâce à
`relay-previous.json` et indique qu’il tourne avec ses anciens réglages.

Avec le service installé sous Linux, `start` passe par systemd, et
<kbd>Ajouté en 0.9.20</kbd> `stop` et `restart` s’adressent eux aussi au relais via son
interface propre, qui attend qu’aucun turn ne tourne ; seuls `--now`, ou un
relais qui ne répond pas, passent immédiatement par systemd. Sans le service,
`start` lance un processus détaché, et `stop` et `restart` utilisent
l’interface propre du relais. Sous Windows, le démarrage
automatique n’intervient jamais dans `start` ; `status` affiche
`Service: installed` quand le démarrage automatique ou la tâche de démarrage
est activé.

<a id="wsl"></a>

### WSL

Dans WSL, `oar` détecte la distribution (`WSL_DISTRO_NAME` ou `WSL_INTEROP`, ou
la version du noyau) et demande à Windows quel programme occupe un port.
`oar setup` refuse un port que Windows occupe. `oar setup`, `start`, `status`
et `doctor` affichent `Windows holds port <port> (<program>): a browser on Windows reaches that
program, not this relay. Pick another port: oar setup --port N`. Avec l’accès
LAN activé dans le réseau par défaut de WSL, `oar url` indique que l’adresse
est interne à WSL.

<a id="exit-codes"></a>

## Codes de sortie

| Code | Signification | Commandes |
|---|---|---|
| 0 | Fait ; pour `stop` et `restart`, aussi quand le relais est encore occupé et termine tout seul | toutes ; `status` seulement quand le relais tourne |
| 1 | La commande n’a pas pu faire ce que vous avez demandé : pas de config, un checkout git, le port est pris, le relais n’a pas démarré ou n’a pas accepté la demande, `npm install` a échoué, <kbd>Ajouté en 0.9.23</kbd> le binding SQLite n’a pas été compilé, <kbd>Ajouté en 0.9.24</kbd> un SDK d’agent ne s’est pas installé, une invite administrateur a été refusée, une entrée de démarrage automatique ou une unité faite à la main gêne, `--purge` n’a pas été confirmé, aucune sauvegarde n’a pu être faite ; aussi une erreur inattendue | `setup`, `start`, `stop`, `restart`, `url`, `update`, `build-native`, `sdk install`, `service`, `autostart`, `uninstall`, `backup` |
| 2 | Erreur d’utilisation : commande ou option inconnue, une valeur manquante, un mauvais `--port` ou `--autostart`, `--lan` avec `--local`, <kbd>Ajouté en 0.9.24</kbd> `oar sdk install` sans le SDK, <kbd>Ajouté en 0.9.28</kbd> la commande retirée `oar copilot` | toutes |
| 3 | Le relais ne tourne pas (arrêté, port occupé par autre chose, ou pas configuré) | `status` uniquement |
| 4 | <kbd>Ajouté en 0.9.46</kbd> Un processus de relais vivant garde le verrou mais ne répond pas | `status` uniquement |
| 78 | <kbd>Ajouté en 0.9.46</kbd> `CLI_VERSION_MISMATCH` : cet `oar` ne correspond pas au relais ou à la base de données (voir [Vérification de version](#version-check)) | `start`, `restart`, `update`, `backup`, `setup`, `service`, `autostart`, `uninstall`, `build-native`, `sdk` |
| 130 | Ctrl+C dans une question ou dans le menu | `setup`, `uninstall`, le menu |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/oar-command/">oar.sh/fr/docs/reference/oar-command/</a>. Les modifications faites ici sont écrasées.</sub>
