<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Troubleshooting) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Commencez ici quand quelque chose ne marche pas. Les premières sections
présentent les vérifications qui s’appliquent à presque tout. Les tableaux qui
suivent mènent de ce que vous voyez à la page qui contient la solution. La
plupart de ces pages se terminent par leur propre section de dépannage ; cette
page ne les répète pas.

<a id="first-steps"></a>

## Premières étapes

Sur la machine du relais, dans un terminal :

```bash
oar status
oar doctor
```

1. **`oar status`** indique si le relais répond. Comparez ses premières lignes
   au tableau ci-dessous.
2. **`oar doctor`** affiche l’installation, la config et les CLI de
   fournisseurs qu’il trouve. Il ne modifie rien et se termine toujours avec le
   code 0 ; lisez donc les lignes.
3. **Regardez le navigateur.** La pastille d’état et les bannières indiquent si
   le problème se situe entre le navigateur et le relais ou derrière le relais.
4. **Lisez le journal** qui correspond au problème ([Journaux](#logs)).
5. **Redémarrez le plus petit élément** qui pourrait aider ([Redémarrer](#restarting)).

Les deux commandes sont décrites dans [La commande `oar`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#status).

<a id="status"></a>

### Lire `oar status`

| Ligne | Ce qu’elle indique |
|---|---|
| `Not set up yet — run: oar setup` | Pas de config dans cette installation. Exécutez `oar setup`. [Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#setup) |
| `The relay is running on port <port> (<access>): <url>` | Le relais va bien. Ouvrez l’URL et connectez-vous avec votre token du relais, ou avec un [lien de connexion](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device). Le problème se situe alors dans le navigateur, la connexion ou une session |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Rien ne répond sur le port. Exécutez `oar start` et lisez [Installation et démarrage](#starting) en cas d’échec |
| `Port <port> is held by another program, or by a relay with another token.` | Un autre programme utilise le port, ou un ancien relais avec un token antérieur tourne encore. Voir [S’il ne démarre pas](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#troubleshooting) |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | Vous avez modifié le port, le token ou l’accès avec `oar setup`. Exécutez `oar restart` |
| `Service: <state>` | Le service de démarrage à l’ouverture de session. Voir [Démarrer le relais automatiquement](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#troubleshooting) |
| `Tunnel: <state>` | Le tunnel Cloudflare intégré. Voir [Tunnel Cloudflare](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29#troubleshooting) |
| `The relay is not answering (…): process <pid> holds its lock …` | <kbd>Ajouté en 0.9.46</kbd> Le relais démarre, se rétablit après un plantage, reprend une base de données, ou échoue à démarrer encore et encore. Attendez une minute et redemandez ; si cela persiste, lisez la fin du `relay-console.log` que nomme la ligne. `oar status` ne démarre ni n’arrête jamais rien et laisse le verrou tranquille |
| `The relay is on hold …` | <kbd>Ajouté en 0.9.46</kbd> Son disque n’accepte plus d’écritures. Voir [Relais en pause](#storage-hold) |
| `This oar (…) is older than …` ou `is newer than …` | <kbd>Ajouté en 0.9.46</kbd> Cet `oar` ne correspond pas au relais. Voir [Un autre oar sur cette machine](#another-oar) |

Le code de sortie 3 signifie que le relais ne tourne pas, que le port est
occupé par autre chose ou qu’il n’y a pas de config. Le code de sortie 0
signifie que le relais tourne (<kbd>Ajouté en 0.9.46</kbd> en pause aussi). <kbd>Ajouté en 0.9.46</kbd>
Le code de sortie 4 signifie qu’un processus de relais vivant garde le verrou
mais ne répond pas.

<a id="doctor"></a>

### Lire `oar doctor`

| Ligne | Ce qu’elle vous dit |
|---|---|
| `OAR <version>` et `node` | La version d’OAR et le Node.js qui exécute `oar`. Mettez les deux dans un rapport |
| `mode` | *git checkout* (checkout git) : `oar update` et `oar service` refusent d’y fonctionner. *global install* (installation globale) est le cas normal |
| `state root` et `config` | L’installation que la commande examine. Deux installations sur une même machine ont chacune les leurs. `(missing — run: oar setup)` après le chemin de la config signifie qu’il n’y a pas de config ; `port`, `auth token` et `tunnel` sont alors omis |
| `port` | Le port et qui peut le joindre. `localhostOnly: yes` signifie cette machine uniquement ; les autres appareils ont besoin de `oar setup --lan` ou d’un tunnel |
| `auth token` | `MISSING` signifie qu’aucun token n’est défini. Exécutez `oar setup` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` ou `managed, cannot start: <reason>`. La raison nomme ce qui ne va pas, par exemple un `cloudflared` manquant |
| `database` | La base de données qu’utilise cette installation, avec sa taille : <kbd>Ajouté en 0.9.20</kbd> `oar.db`, ou `copilot.db` sur une installation antérieure à 0.9.20. `(not created yet)` signifie que le relais n’a jamais tourné depuis cette installation. Si vos conversations manquent, ou si des messages restent en attente, vérifiez que c’est bien la base de données attendue ([Un relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock)). Une ligne en dessous nomme un second fichier de base de données ou un `-wal` égaré qui bloque le prochain démarrage ([Installation et démarrage](#starting)) |
| `backups` | <kbd>Ajouté en 0.9.20</kbd> Le dossier de sauvegarde, le résultat de la dernière sauvegarde et les sauvegardes qui s’y trouvent. `skipped:` ou `failed:` signifie que la dernière nouvelle version a démarré sans copie ([Installation et démarrage](#starting)) |
| `provider CLIs` | `gh (Copilot)`, `claude` et `grok` affichent leur version, ou `not found`. Doctor cherche avec le `PATH` de votre terminal ; un service a le `PATH` du moment de son installation ([Démarrer le relais automatiquement](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#troubleshooting)). <kbd>Ajouté en 0.9.24</kbd> Cursor n’a besoin d’aucune CLI et n’a pas de ligne ici |
| `agent SDKs` | <kbd>Ajouté en 0.9.24</kbd> Le dossier des SDK et, pour `claude`, `cursor` et, sous Windows, `koffi`, la version fixée et son état : `ready`, `not installed …` ou `not available on this platform`. Voir [SDK d’agent](#agent-sdks) |
| `warning` | Sous WSL, Windows occupe le port du relais. Choisissez-en un autre avec `oar setup --port <port>` |

Doctor affiche le dossier d’état, pas le dossier des journaux, et il ne dit pas
si le relais tourne : c’est le rôle de `oar status`. L’emplacement des journaux
figure dans [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs).

<a id="logs"></a>

## Journaux

| Problème | À lire |
|---|---|
| Le relais ne démarre pas, ou s’arrête | `server-err.log` dans le dossier des journaux, mais seulement quand `oar start` a lui-même démarré le relais en arrière-plan. Sous le service Linux, les erreurs de démarrage se trouvent dans le journal système (`journalctl --user -u oar`), pas dans `server-err.log` ; voir [État et journaux](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux-logs) |
| Tout ce qu’a fait le relais : aperçus, tunnels, mises à jour, redémarrages | `relay-console.log`. Il affiche votre token d’accès sous la forme `[token]` |
| Une conversation ne répond pas, ou son agent s’arrête | `worker-<session>.log`, le worker de cette conversation |
| Le service ne démarre pas | `systemctl --user status oar`, puis `journalctl --user -u oar` |

Tous les fichiers journaux, leur rotation et le dossier dans un checkout git
sont décrits dans [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs).

<a id="browser"></a>

### Dans le navigateur

- **La pastille d’état** en haut de la liste des conversations : grise, c’est
  *Web relay unreachable* (Relais web injoignable : le navigateur ne peut pas
  joindre le relais) ; verte, c’est *Web relay reachable* (Relais web
  joignable) ; ambre, c’est le relais joint via un tunnel Cloudflare connecté.
  L’infobulle en dit plus, par exemple combien de workers sont occupés.
  [La pastille d’état](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#dot)
- **La bannière** `CLI is offline — messages will queue until it reconnects`
  et **CLI offline** (CLI hors ligne) dans la barre latérale signifient
  qu’aucun worker de session ne s’est manifesté depuis 10 secondes. Sur un
  relais inactif, c’est normal : envoyez un message et la bannière disparaît.
  Si elle reste, lisez le journal du worker (<kbd>Ajouté en 0.9.30</kbd>
  [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#worker-log) dans le menu `︙`).
  [Quand l’agent est injoignable](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#offline)
- <kbd>Ajouté en 0.9.26</kbd> **Formules affichées telles qu’écrites**, comme `$x^2$` : le
  navigateur n’a pas pu charger KaTeX. <kbd>Ajouté en 0.9.33</kbd> Il vient du relais lui-même
  (`vendor/` sous l’adresse du relais), donc aucun accès à internet n’est
  nécessaire : un proxy ou un bloqueur de contenu entre les deux bloque ces
  fichiers, ou les réécrit de sorte que leur hachage d’intégrité ne correspond
  plus, ou la page est une copie datant d’avant une mise à jour ; rechargez-la.
  Une formule isolée
  affichée telle qu’écrite alors que les autres sont rendues n’a pas pu être
  lue. [Formules](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#formulas)

<a id="restarting"></a>

### Redémarrer

| Quoi | Quand | Comment |
|---|---|---|
| L’agent d’une conversation | Une conversation est bloquée, **Stop** (Arrêter) ne marche pas, ou l’agent doit prendre en compte de nouveaux réglages | **☠️ Kill session** (Tuer la session) dans le menu `︙`. L’historique et la queue restent ; le message suivant démarre un nouveau worker. [Kill session](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#kill) |
| Le relais | Une nouvelle version, une config modifiée, une CLI de fournisseur nouvellement installée | `oar restart` sur la machine du relais, ou **🌄 Restart web relay** (Redémarrer le relais web) dans le menu `︙`. Les deux attendent la fin des turns en cours, <kbd>Ajouté en 0.9.20</kbd> sous le service Linux aussi ; `oar restart --now` ne l’attend pas. [Redémarrer le relais](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart) |

<a id="symptoms"></a>

## Symptômes

<a id="starting"></a>

### Installation et démarrage

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| Le relais ne démarre pas : *…relay-secrets.json exists but cannot be read* (code de sortie 78) | <kbd>Ajouté en 0.9.27</kbd> Le fichier qui contient le hash du token du relais est là, mais l’utilisateur du relais ne peut pas le lire, ou un autre programme le tient ouvert. Le relais ne crée pas de nouveau token par-dessus | Corrigez le propriétaire et les permissions du fichier (`chmod 600`, appartenant à l’utilisateur du relais), ou fermez ce qui le tient, puis `oar start`. Le superviseur et le service systemd ne relancent pas après le code de sortie 78. [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#contents) |
| Le relais ne démarre pas : *Not starting (DB_SCHEMA_NEWER): this database was written by a newer OAR* (code de sortie 78) | <kbd>Ajouté en 0.9.46</kbd> Un OAR plus ancien a été démarré sur une base de données qu’un plus récent a écrite, en général un vieil `oar` global ou un vieux checkout. Il n’a rien changé dans la base | Démarrez l’OAR plus récent (voir [Un autre oar sur cette machine](#another-oar)), ou, pour revenir à l’ancien, restaurez une sauvegarde faite avant le premier lancement de la version plus récente ([Restaurer une sauvegarde de la base de données](#restore-backup)). Le superviseur et le service systemd ne réessaient pas après le code de sortie 78 |
| `oar` indique *CLI_VERSION_MISMATCH* (code de sortie 78) | <kbd>Ajouté en 0.9.46</kbd> Cet `oar` est plus ancien que le schéma du relais ou de la base, il refuse donc les commandes qui font tourner le relais ou écrivent ses données ; ou il est plus récent qu’un relais en marche et refuse d’en démarrer un second à côté | Un plus ancien ne peut pas se mettre à jour lui-même : réinstallez-le avec le npm de son propre Node.js (`npm install -g @oar-sh/oar`), ou faites `git pull` dans un checkout. Un plus récent : `oar restart` fait passer le relais à cette version (`--force` démarre quand même un second relais). [Un autre oar sur cette machine](#another-oar), [Vérification de version](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#version-check) |
| Une barre rouge indique *Relay on hold* (Relais en pause) | <kbd>Ajouté en 0.9.46</kbd> Le disque de la base de données du relais est presque plein ou n’accepte plus d’écritures | [Relais en pause](#storage-hold) |
| `oar copilot` ou `oar -- <args>` indique `oar copilot was removed` | <kbd>Ajouté en 0.9.28</kbd> La session Copilot dans le terminal n’existe plus ; Copilot tourne dans la page web du relais | Démarrez le relais avec `oar start`, ou le service. [`oar copilot`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#copilot) |
| `npm install -g @oar-sh/oar` échoue avec `EACCES` | Le dossier global de npm exige root | Utilisez l’installateur, pas `sudo`. [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#troubleshooting) |
| Node.js trop ancien ou introuvable ; `oar: command not found` ; `oar` bloqué dans PowerShell | Node.js antérieur à 22.13, ou le `PATH` n’a pas été rechargé | [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#troubleshooting) |
| L’installation de 0.9.22 ou antérieure échoue avec des erreurs node-gyp ou prebuild | Pas de `better-sqlite3` précompilé pour votre plateforme | [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#troubleshooting) |
| `[startup] better-sqlite3 has no prebuilt SQLite binding for <platform>-<arch>, and it has not been built here yet.` et le relais s’arrête | <kbd>Ajouté en 0.9.23</kbd> Termux, ARM 32 bits ou FreeBSD : aucun binding précompilé n’y est fourni, et il n’a pas été compilé | Lancez `oar build-native`, puis redémarrez le relais. Il faut Python 3, make et un compilateur C++ ; sous Termux, lancez d’abord `pkg install python clang make`. [Termux, ARM 32 bits, FreeBSD](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#build-native). Les lignes se trouvent dans `server-err.log` si `oar start` a démarré le relais, sinon dans le journal système |
| `[startup] The SQLite binding that better-sqlite3 ships for <platform>-<arch> does not load on this system …` et `Update the operating system, or run the relay on a supported one.` | <kbd>Ajouté en 0.9.23</kbd> Le binding fourni ne se charge pas, sous Linux généralement parce que glibc est antérieure à 2.34 | Mettez à jour le système d’exploitation, ou restez sur 0.9.22 jusqu’à sa mise à jour ; `oar build-native` n’y aide pas. [Linux exige glibc 2.34](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#glibc), [Revenir à 0.9.22](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade) |
| `Port 3333 is in use by another program ...` | Un autre programme ou un ancien relais occupe le port | [S’il ne démarre pas](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#troubleshooting) |
| `The relay did not come up — see …/server-err.log` | Le relais a démarré puis s’est arrêté | [S’il ne démarre pas](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#troubleshooting) |
| `Relay already running` ou `Relay appears to be owned by another live process`, code de sortie 78 | Un second relais sur le même dossier de données | Suivez l’indication en fin de ligne (`oar stop, or end process <pid>`). [Un relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock) |
| `[data] Not starting: each database has changes newer than the other's` | <kbd>Ajouté en 0.9.14</kbd> Le relais a trouvé une base de données antérieure sur laquelle il a tourné, et les deux contiennent du travail | Gardez-en une, déplacez les `copilot.db`, `-wal` et `-shm` de l’autre dans un dossier à vous, puis `oar start`. [Notes de mise à niveau pour 0.9.14](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14) |
| `[data] Not starting: …` et `Both …copilot.db and …oar.db are there; nothing was changed in either.`, code de sortie 78 | <kbd>Ajouté en 0.9.20</kbd> Le dossier de données contient les deux noms de base de données, et `copilot.db` contient du travail plus récent, ou chacune en contient que l’autre n’a pas, en général après un retour à une version antérieure à 0.9.20 sans avoir renommé `oar.db` | Gardez celle avec laquelle continuer : arrêtez le relais, déplacez les trois fichiers de l’autre dans un dossier à vous, soit `copilot.db`, `copilot.db-wal` et `copilot.db-shm`, soit les mêmes pour `oar.db`, puis redémarrez. Un `copilot.db` sans travail est mis de côté tout seul. [Deux fichiers de base de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#two-databases) |
| `[data] Not starting: …oar.db-wal is there without …oar.db`, code de sortie 78 | <kbd>Ajouté en 0.9.20</kbd> Le `-wal` ou le `-shm` d’une base de données est resté après un renommage à la main. Une base de données renommée plus tard en `oar.db` en reprendrait les pages et perdrait les lignes écrites depuis | Déplacez le fichier dans un dossier à vous et redémarrez. Avant de renommer une base de données à la main, assurez-vous qu’aucun `-wal` ni `-shm` du nouveau nom n’est présent |
| `[backup] skipped: …` ou `[backup] failed: …` dans le journal, dans **ℹ️ About OAR** (À propos d’OAR) ou dans `oar doctor` | <kbd>Ajouté en 0.9.20</kbd> Une nouvelle version a démarré sans copie de la version précédente : trop peu d’espace disque, un dossier de sauvegarde contenant un fichier `DO_NOT_TOUCH`, ou un `dbBackups.dir` relatif | Corrigez la cause et lancez `oar backup`. [Sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) |
| `[oar] The relay … is bringing over the database it ran on until now …` | <kbd>Ajouté en 0.9.14</kbd> Le premier démarrage après la mise à jour copie une base de données volumineuse | Attendez ; il répond une fois la copie terminée. Ne démarrez pas un second relais. [Notes de mise à niveau pour 0.9.14](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14) |
| Après la mise à jour, les conversations d’un relais en démarrage automatique Windows ou `gh copilot` ont disparu | Avant 0.9.14, ce relais gardait ses données dans le paquet | [Notes de mise à niveau pour 0.9.14](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14) |
| `[startup] Cannot create …` ou `… is a file, not a folder`, code de sortie 78 | <kbd>Ajouté en 0.9.14</kbd> Le dossier de données ou d’envoi ne peut pas être créé, par exemple parce que son lecteur est absent | Rendez le lecteur ou le dossier disponible. [Attendre TEMP et le lecteur de données](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-wait) |
| `No systemd user session here`, `Could not enable lingering`, le relais a disparu après un redémarrage de la machine | Pas de session utilisateur systemd, ou le lingering est désactivé | [Démarrer le relais automatiquement](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#troubleshooting) |
| WSL : le navigateur Windows affiche une autre page ou refuse le token | Windows occupe le port | `oar setup --port <port>`. [S’il ne démarre pas](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#troubleshooting) |
| Sous le service, un outil ou `node` est introuvable dans les sessions | Le service garde le `PATH` du moment de son installation | [Démarrer le relais automatiquement](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#troubleshooting) |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | <kbd>Ajouté en 0.9.15</kbd> Une entrée de démarrage, une tâche de démarrage ou un lanceur créé ou modifié à la main bloque le changement | Supprimez-le vous-même, ou lancez le changement avec `--replace`, qui en garde une copie. [Entrées qu’OAR n’a pas créées](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-hand-made) |
| `Nothing changed: the boot task could not be read (…)` (Windows) | <kbd>Ajouté en 0.9.15</kbd> La tâche existe mais OAR ne peut pas la lire, souvent *Access is denied* (Accès refusé) parce qu’elle stocke le mot de passe d’un autre compte | Examinez-la dans le Planificateur de tâches en tant qu’administrateur. [Entrées qu’OAR n’a pas créées](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows-hand-made) |
| `oar uninstall` s’arrête avec `Not done: …` | <kbd>Ajouté en 0.9.15</kbd> Une étape a échoué : le relais ne s’est pas arrêté, une invite administrateur a été refusée, un dossier n’a pas pu être supprimé | Réglez le problème de la ligne qui précède, puis relancez la même commande. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#uninstall) |
| Un dossier caché `.oar-*` reste à côté du paquet supprimé | <kbd>Ajouté en 0.9.15</kbd> Un worker de session tournait encore depuis le paquet pendant que npm le supprimait | Supprimez le dossier une fois ces programmes terminés, au plus tard après un redémarrage de la machine. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#uninstall) |

<a id="reaching"></a>

### Connexion et accès au relais

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| *Invalid token* (Token non valide) dans la boîte de connexion | Un token ancien ou erroné | Utilisez le token de votre gestionnaire de mots de passe. <kbd>Ajouté en 0.9.27</kbd> `oar url` ne l’affiche plus. [Si vous perdez le token](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#lost-token) |
| `oar url` n’affiche pas de lien `?token=` | <kbd>Ajouté en 0.9.27</kbd> Le relais ne garde que le hash du token | Connectez-vous avec le token de votre gestionnaire de mots de passe, ou utilisez `oar url --sign-in`. [`oar url`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#url) |
| Aucun navigateur n’est connecté et le token est perdu, ou n’a jamais été affiché (le relais a été configuré sans terminal) | <kbd>Ajouté en 0.9.27</kbd> Rien n’affiche de token sans terminal, à dessein | Pour connecter un navigateur sans le token, exécutez `oar url --sign-in` dans un terminal sur l’hôte du relais pendant que le relais tourne. Pour créer plutôt un nouveau token, exécutez-y `oar setup --new-token` et tapez `NEW` : il affiche une fois un nouveau token et redémarre le relais. [Le token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#relay-token) |
| `oar url --sign-in` n’affiche aucun lien | <kbd>Ajouté en 0.9.27</kbd> Il dit pourquoi : pas de terminal, `OAR_AGENT_TOKEN` défini (le shell d’un agent), le relais arrêté ou encore sur ses réglages précédents, plus de 3 liens en 10 minutes, ou un relais plus ancien ou joint par un proxy | Utilisez un terminal à vous, `oar start` ou `oar restart` comme il l’indique, ou attendez les minutes qu’il donne ; sinon, utilisez **Settings → Security → Sign in another device** (Réglages → Sécurité → Connecter un autre appareil). Un lien cesse de fonctionner dès qu’un plus récent est créé. [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#sign-in) |
| La page de connexion indique *This browser was signed out*, ou une réponse depuis une notification indique *Signed out, open OAR* | <kbd>Ajouté en 0.9.27</kbd> La session de ce navigateur a pris fin : il a été déconnecté dans **Settings → Security**, est resté inutilisé 30 jours, a atteint ses 400 jours, ou était le moins utilisé de plus de 50 ; ou les données du site ont été effacées | Reconnectez-vous, avec le token ou un lien de connexion. [Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions) |
| *Too many failed sign-in attempts. Try again in … seconds.* (Trop de tentatives de connexion échouées. Réessayez dans … secondes.) | Dix tokens erronés depuis cette adresse en une minute | Attendez que la minute soit écoulée, puis utilisez le bon token. Derrière un proxy sur une autre machine, définissez `trustProxy`, sinon tous les visiteurs partagent un même blocage. [Protections à la connexion](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#protections) |
| Un script reçoit `401` sur des adresses d’API ou de fichiers qui portent `?token=` | Depuis 0.9.11, `?token=` ne connecte que la page | Envoyez `Authorization: Bearer <token>`. [Façons de le présenter](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#present) |
| Chaque appareil redemande le token | Avant 0.9.27, `oar setup --new-token` déconnectait tous les appareils. <kbd>Ajouté en 0.9.27</kbd> Un nouveau token ne déconnecte aucun navigateur | [Si vous perdez le token](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#lost-token) |
| Après un nouveau token du relais, un script, un relais associé ou un onglet resté ouvert depuis la 0.9.26 reçoit `401` | <kbd>Ajouté en 0.9.27</kbd> L’ancien token cesse aussitôt de fonctionner | Un script a besoin du nouveau token, ou mieux de `OAR_AGENT_TOKEN` ; un relais associé a besoin du nouveau lien d’association ; un ancien onglet doit être rechargé. [Générer un nouveau token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#rotate) |
| Une bannière indique *The relay token was changed outside OAR* | <kbd>Ajouté en 0.9.27</kbd> Le hash du token diffère de la copie dans la base de données sans rotation par OAR : un `authToken` remis dans `config.json`, un `relay-secrets.json` modifié, une base de données restaurée depuis une sauvegarde, ou un retour depuis la 0.9.26 | Ignorez-la si c’était vous ; sinon, générez un nouveau token et regardez **Browsers signed in** (Navigateurs connectés). [La bannière](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#banner) |
| La pastille d’état est grise : *Web relay unreachable* | Le relais est arrêté, ou l’adresse est erronée | Exécutez `oar status` sur la machine du relais. [La pastille d’état](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#dot) |
| Un téléphone ne peut pas ouvrir l’adresse | L’accès est *this machine only* (cette machine uniquement) | `oar setup --lan`, ou un tunnel. [Depuis un téléphone](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#phone) |
| Le tunnel est désactivé (`cloudflared is not installed`) ou se reconnecte sans cesse | `cloudflared` manque, le token est erroné, ou la connexion SSH échoue | [Tunnel Cloudflare](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29#troubleshooting), [Tunnel SSH](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29#troubleshooting) |
| Les messages restent en file et la queue est en pause | Le tunnel est réglé sur `required` et n’est pas connecté | Les deux mêmes sections |
| Derrière Caddy ou nginx, la page se reconnecte sans fin, reste vide sous un préfixe, ou redemande le token encore et encore | Le proxy bloque les WebSockets, retire un préfixe ou exige d’autres réglages | [Proxy inverse](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#troubleshooting) |
| Derrière un proxy, la page se charge mais rien ne se met à jour en direct, et le journal du relais indique `Refused a handshake from origin` | Le proxy réécrit l’en-tête `Host` | Indiquez l’origine publique dans `allowedOrigins`. [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#allowedorigins) |
| Deux relais sur un même hôte avec des ports différents se déconnectent sans cesse l’un l’autre | <kbd>Ajouté en 0.9.27</kbd> Un navigateur garde un seul cookie de connexion par hôte, quel que soit le port | Joignez chacun sous son propre nom d’hôte, par exemple `localhost` pour l’un et `127.0.0.1` pour l’autre, ou par un tunnel chacun. [Connecter un autre appareil](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device) |

<a id="security"></a>

### Tokens d’agent, sessions de navigateur et clés <kbd>Ajouté en 0.9.27</kbd>

Les réponses ajoutées par OAR 0.9.27. Ce que chaque identifiant peut faire est décrit dans
[Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29).

| Code ou message | Ce que cela signifie | Solution |
|---|---|---|
| `403 AUTH_PERSON_REQUIRED` : *Only the person signed in to this relay can do this*, ou *Only the person can answer questions; ask them in the relay UI* | Un token d’agent (`OAR_AGENT_TOKEN`, ou celui d’`oar agent-token`) a appelé une route qui vous revient : répondre à une carte ou l’ignorer, une carte de plan, l’Inbox, les réglages, les associations, les appareils push, les partages, supprimer une session, créer ou renommer des groupes, un redémarrage immédiat ou un simple arrêt | Faites-le vous-même dans l’interface web. Un agent peut mettre un redémarrage en file (`{ "restart": true, "reason": "…" }`) et faire entrer une session dans un groupe existant ; <kbd>Ajouté en 0.9.34</kbd> via `relay_tool`, il ne crée un nouveau groupe qu’avec votre [accord](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups). [Ce que les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens) |
| `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN* | Un script sur l’hôte du relais n’a envoyé aucun token ; la config n’en contient plus | Envoyez `Authorization: Bearer $OAR_AGENT_TOKEN` ; hors d’une session, utilisez le token qu’affiche `oar agent-token`. [`oar agent-token`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#agent-token) |
| `403 AUTH_SESSION_PROOF` | Une requête est arrivée avec le cookie de session mais sans la clé de preuve de la session. Dans la page même du relais : la clé de ce navigateur a disparu, les données de son site ont été effacées. Depuis une page sur un autre port de l’hôte du relais (l’aperçu ou le serveur de dev d’un agent) ou un script qui a copié le cookie : c’est la protection qui joue | Dans la page du relais, reconnectez-vous. Donnez aux scripts `OAR_AGENT_TOKEN` plutôt qu’un cookie. [Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions) |
| `403 AUTH_FILE_CAPABILITY` | Un fichier par chemin est arrivé avec un `k` erroné ou expiré : un lien de fichier copié hors de la page fonctionne 10 minutes, dans ce navigateur seulement | Ouvrez de nouveau le fichier depuis la page. [Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions) |
| `403 FILE_PROTECTED` | Le fichier est l’un de ceux du relais : `relay-secrets.json`, la base de données ou `config.json`, ou un dossier qui en contient un | À dessein, quel que soit l’identifiant. [Fichiers que le relais ne sert jamais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#protected-files) |
| `403 AUTH_COOKIE_UPGRADE` | Un cookie d’avant la 0.9.27 contient encore le token. La page l’échange d’elle-même contre une session | Rien à faire, dans un navigateur. Un onglet resté ouvert depuis avant la mise à jour doit être rechargé une fois. `409 AUTH_UPGRADE_PENDING` est un second échange dans les 10 secondes, depuis un autre onglet |
| `403 AUTH_CROSS_SITE` | Une écriture est arrivée avec le cookie depuis une autre page que celle du relais : une page sur un autre port du même hôte (l’aperçu d’un agent, par exemple), ou un autre hôte du même domaine | Ouvrez l’adresse propre du relais. Derrière un proxy qui sert le relais sous une autre origine, indiquez-la dans [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#allowedorigins) |
| `403 AUTH_CONVERSATION_MISMATCH`, `403 AUTH_RELAY_TOOL_REQUIRED` | Le token d’agent d’une session a servi pour une autre conversation, ou pour démarrer une session en contournant `create_session` de `relay_tool`. <kbd>Ajouté en 0.9.47</kbd> Aussi un `POST /api/message` direct avec un token d’agent, ou une modification d’une session qui n’est pas celle de l’agent ni une qu’il a démarrée | Les agents agissent pour leur propre session ; les nouvelles sessions passent par `create_session`, où votre **Allow** (Autoriser) s’applique. Les prompts passent par `relay_tool` `send` ; pour vos propres scripts, voir [Prompts des agents et des scripts](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#prompts) |
| `409 HOST_SCRIPT_SEND_CHANGE`, `409 HOST_SCRIPT_SEND_ARCHIVED` | <kbd>Ajouté en 0.9.47</kbd> Un prompt direct d’un script de l’hôte nommait un modèle, un effort, un mode, un fournisseur, une facturation ou une option d’image autre que ceux de la session, ou visait une session archivée | Envoyez le prompt sans ces champs, ou changez d’abord la session dans l’interface web. [Prompts directs des scripts de l’hôte](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#prompts) |
| `REMOTE_RELAY_PEER_KEY_REQUIRED` | Sur le relais qui a refusé : une requête s’est présentée comme un relais associé qui se connecte avec une clé, sans cette clé. Sur le relais refusé : il ne détient aucune clé que l’autre relais accepte, et sa ligne indique **Re-add from link** (Rajouter depuis un lien) | Collez le lien d’association de l’autre relais sous **Settings → Relays → Add a relay** (Réglages → Relais → Ajouter un relais) ; l’entrée est mise à jour sur place, même après un **Revoke key** (Révoquer la clé) là-bas. Ou, sur l’autre relais, **Renew key** (Renouveler la clé) sur la ligne de ce relais. [Relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#troubleshooting) |
| `REMOTE_RELAY_PEER_SCOPE` | La clé d’un relais associé a servi en dehors des routes par lesquelles les relais s’appellent : réglages, fichiers, association, facturation d’une session, réponse à une carte ou à une question | C’est voulu. Faites-le sur le relais lui-même |
| `REMOTE_RELAY_ORIGIN_MISMATCH` | La clé d’un relais associé s’est présentée comme un autre relais ; refusé et compté sur sa ligne | Un OAR honnête ne fait jamais cela. Vérifiez ce qui tourne là-bas, et **Revoke key** sur sa ligne en cas de doute |
| `oar stop`, `oar stop --now`, `oar restart --now` ou `oar uninstall` indique *The relay refused: … is for you to do in the web UI* | Le relais tourne avec une version antérieure, ou l’appel est passé par un proxy ou un tunnel | Utilisez **︙ → 🌄 Restart web relay** ; sous le service systemd, `oar stop` et `--now` passent par systemd. Un simple `oar restart` attend les turns et fonctionne. [`oar stop`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#stop) |
| *No terminal to ask on. To go ahead without the question, run: … --yes* | `oar stop --now`, `oar restart --now` et `oar uninstall` demandent d’abord, et exigent `--yes` sans terminal | Répondez `y` dans un terminal, ou ajoutez `--yes` dans un script. [`oar stop`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#stop) |

<a id="provider"></a>

### Une conversation ne démarre pas ou l’agent ne répond pas

Chaque page de fournisseur se termine par les échecs que ce fournisseur peut
produire. Une réponse en échec nomme généralement sa cause et porte souvent un
bouton qui la corrige.

| Fournisseur | Échecs typiques | Solution |
|---|---|---|
| GitHub Copilot | <kbd>Ajouté en 0.9.28</kbd> *Copilot SDK not found* (aussi pour les chats OpenAI et OpenAI Image), l’installation de la CLI depuis les Réglages échoue à la vérification de la somme de contrôle, le runtime n’a pas pu s’authentifier, plus de crédits d’IA, <kbd>Ajouté en 0.9.30</kbd> *Copilot is switched off on this relay* | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#troubleshooting) |
| OpenAI | `OpenAI API key is not configured`, la découverte des modèles a échoué, `OpenAI image API failed (401)` | [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#troubleshooting) |
| Claude | Absent de **New Chat** (Nouveau chat), `Not logged in`, une réponse qui renvoie à la facturation, <kbd>Ajouté en 0.9.18</kbd> `relay.subscription-key-source` | [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#troubleshooting) |
| Claude API | <kbd>Ajouté en 0.9.18</kbd> La clé est hors d’un workspace (HTTP 400), le [plafond mensuel](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap) est atteint, signalé par `relay.claude-api-cap-reached` ou par **Start on subscription** (Démarrer sur l’abonnement) dans New Chat, la clé n’est pas acceptée (`relay.claude-api-key`), le crédit ou la limite de dépenses du compte (`relay.claude-api-credit`, `relay.claude-api-spend-limit`), la carte affiche `no price known` pour un modèle | [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#troubleshooting), [Erreurs](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#errors) |
| Claude Cloud | La connexion a expiré, GitHub n’est pas connecté, pas d’environnement cloud | [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#troubleshooting) |
| Cursor | `Cursor API key is not configured`, `Cursor model "…" is not available` | [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29#troubleshooting) |
| Grok | `Grok CLI was not found on PATH`, `Grok authentication failed` | [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#troubleshooting) |
| DeepSeek | <kbd>Ajouté en 0.9.17</kbd> Le solde est épuisé (`relay.deepseek-balance`), la clé n’est pas acceptée (`relay.deepseek-api-key`), trop de requêtes à la fois (`relay.deepseek-rate-limit`) ; les autres échecs s’affichent sous la forme `relay.deepseek-…`, par exemple `relay.deepseek-api-error` | [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#troubleshooting), [Erreurs](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#errors) |

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| Un chat Copilot, OpenAI ou OpenAI Image échoue avec *Copilot SDK not found. Install the GitHub Copilot CLI and run it once …* | <kbd>Ajouté en 0.9.28</kbd> Le relais n’a trouvé aucun runtime de la Copilot CLI dans les dossiers que le message énumère | **Install** (Installer) ou **Update** (Mettre à jour) dans **Settings → Providers → Copilot** (Réglages → Fournisseurs → Copilot), qui exécute aussi la CLI une fois, ou installez-la avec npm et lancez `copilot --version`. Renvoyez le message ; aucun redémarrage du relais n’est nécessaire. [Comment OAR trouve la CLI](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#finding) |
| **Install** échoue pour la Copilot CLI avec *did not check the download against its checksum file* ou *neither sha256sum nor shasum is installed* | <kbd>Ajouté en 0.9.28</kbd> Le relais n’installe qu’un téléchargement que le script de GitHub a vérifié | Installez `sha256sum` ou `shasum` sur l’hôte du relais, ou réessayez plus tard. Un `copilot` antérieur reste en place. [Installer la CLI depuis les Réglages](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install) |
| Un fournisseur manque dans **New Chat** | Il est désactivé, ou n’a ni clé ni connexion. <kbd>Ajouté en 0.9.30</kbd> Un nouveau relais démarre avec Copilot désactivé quand la Copilot CLI n’était pas installée, ou n’avait jamais été lancée, à son premier démarrage | La page du fournisseur ci-dessus ; [Un fournisseur désactivé](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#switched-off), [Activer et désactiver Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch) |
| <kbd>Ajouté en 0.9.30</kbd> Un chat Copilot indique *Copilot is switched off on this relay* (Copilot est désactivé sur ce relais) | L’interrupteur de Copilot est désactivé. <kbd>Ajouté en 0.9.31</kbd> Sur un relais déjà utilisé, aussi quand la mise à jour de la base de données qui garde Copilot activé a échoué à ce démarrage (le journal du relais indique *migration 0043 failed* ; le prochain démarrage la retente) | Activez-le dans **Settings → Providers → Copilot** et renvoyez le message. [Activer et désactiver Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch) |
| **Set up a provider** (Configurer un fournisseur) sur le premier écran | Aucun fournisseur n’est prêt | [Le premier coup d’œil](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#first-look) |
| <kbd>Ajouté en 0.9.21</kbd> Les listes déroulantes de mode, de modèle et d’effort ou l’interrupteur de facturation ont disparu de la zone de saisie | Ils sont passés dans les réglages du chat de la zone de saisie | **⚙** ou le libellé au-dessus du champ de message. [Réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings) |
| Un bouton d’en-tête comme **🔍** ou **📍** manque | L’en-tête n’a pas de place pour lui | Il est dans le menu **︙**. [Les boutons à icône](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons) |
| La liste des modèles est ancienne ou fausse | La découverte doit être relancée | **[🤗 Select Models](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models) → Refresh** (Sélectionner des modèles → Actualiser) ; par fournisseur, sur sa page ci-dessus |
| Pas de ligne de consommation sous une réponse | Seuls les turns Copilot enregistrent la consommation du forfait | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#troubleshooting) |
| Une carte **Check Usage** (Vérifier la consommation) affiche **Error** (Erreur), **Unavailable** (Indisponible) ou seulement des estimations | La lecture en direct a échoué ; la carte se rabat sur ce qu’elle a | [Actualisation et fraîcheur des chiffres](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#refresh) |

<a id="agent-sdks"></a>

### SDK d’agent <kbd>Ajouté en 0.9.24</kbd>

Les chats Claude, Claude API, DeepSeek et Cursor tournent sur un SDK d’agent que
le relais télécharge depuis npm ; voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks).
La ligne de chaque SDK se trouve sur son onglet dans **Settings → Providers**
(Réglages → Fournisseurs), avec son **Install log** (Journal d’installation).

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| Un chat affiche `⏳ Installing the Claude Agent SDK on the relay host, once for this version.`, ou le Cursor SDK, pendant longtemps | Le relais télécharge le SDK une fois par version, avant le premier turn du chat : environ 370 Mo pour Claude, 40–50 Mo pour Cursor | Attendez. Le chat reste utilisable, et votre message est remis à la fin de l’installation. *Installing by another OAR process* (Installation par un autre processus OAR) signifie qu’un autre relais, ou `oar sdk install`, s’en occupe sur le même dossier des SDK, et ce relais l’attend |
| L’**Install log** grandit lentement | Une liaison lente | Rien à faire tant qu’il avance : seules 5 minutes sans progression arrêtent l’installation, comme une panne réseau retentée après 1, 5 et 15 minutes. Une installation prend au plus 2 heures, ce qui demande environ 0,4 Mbit/s pour le SDK Claude. Sur une liaison plus lente, faites pointer npm vers un miroir du registre plus proche de l’hôte (`npm config set registry …`), ou lancez l’installation quand la liaison est plus rapide ; `oar sdk install` applique les mêmes limites |
| *Install failed* (Échec de l’installation) avec `No connection to the npm registry. OAR needs it once per SDK version.` | L’hôte du relais n’a pas pu joindre le registre npm | Le relais réessaie de lui-même après 1, 5 et 15 minutes, et à son prochain démarrage. Appuyez sur **Retry** (Réessayer) une fois l’hôte en ligne. Les réglages de registre, de proxy et `cafile` de npm s’appliquent |
| *Install failed* avec `The proxy asks for a login: set it in your npm config (npm config set proxy …).` | Le proxy demande des identifiants, `E407` | Mettez le proxy avec ses identifiants dans la config npm de l’utilisateur du relais, `proxy` et `https-proxy`, puis appuyez sur **Retry** |
| *Install failed* avec `The disk is full.` | `ENOSPC` | Le Claude Agent SDK a besoin d’environ 370 Mo dans le dossier des SDK, plus de la place dans le cache de npm. Libérez de l’espace, ou déplacez le dossier avec `OAR_SDK_DIR` et redémarrez le relais, puis appuyez sur **Retry** |
| *Install failed* avec `npm's cache holds a damaged copy: run npm cache verify, then try again.` | `EINTEGRITY` | Lancez `npm cache verify` sous l’utilisateur du relais sur l’hôte du relais, puis appuyez sur **Retry** |
| *Install failed* avec `npm installed … without …; check the npm config for omit, os or cpu settings.` | Votre config npm laisse de côté le paquet de plateforme de l’éditeur, qui contient le binaire du SDK : `omit=optional`, ou un réglage `os` ou `cpu` pour une autre plateforme | Vérifiez avec `npm config get omit`, `npm config get os` et `npm config get cpu`, retirez le réglage de votre `.npmrc`, puis appuyez sur **Retry** |
| `The SDK folder … is a network path; set OAR_SDK_DIR to a local folder.`, ou `… is longer than 120 characters` | Les deux limites ne s’appliquent que sous Windows | Définissez `OAR_SDK_DIR` dans l’environnement du relais vers un dossier court sur un disque local et redémarrez le relais |
| *Not available on this platform* (Non disponible sur cette plateforme), ou l’avis d’un chat indique `… is not available on this platform` | L’éditeur ne publie pas de build pour l’hôte du relais. Ce n’est pas retenté | Le Cursor SDK n’en a pas pour Windows sur arm64 ; aucun des deux SDK n’en a pour Android avec Termux, ARM 32 bits ou FreeBSD. Sous Android, faites tourner OAR dans une Debian dans Termux, qui compte comme Linux arm64. Voir [Plateformes](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks-platforms) |
| L’avis d’un chat indique `The worker for this conversation could not be started` et nomme un SDK qui n’a pas pu être installé | L’installation du SDK du fournisseur a échoué ; la cause suit dans l’avis | Corrigez-la comme dans les lignes ci-dessus et appuyez sur **Retry** dans la ligne du SDK. Le message reste dans la queue : quand ce **Retry**, ou la nouvelle tentative automatique, installe le SDK, il est remis |
| Une installation ou une mise à jour de SDK échoue avec `ENOENT` sur un relais 0.9.26 ou plus ancien resté en marche après `npm i -g @oar-sh/oar` | <kbd>Ajouté en 0.9.27</kbd> Le nouveau paquet livre les pins des SDK sous de nouveaux noms, et l’ancien relais cherche encore les anciens | Redémarrez le relais. [Notes de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-27) |
| **Reinstall** (Réinstaller) indique `Reinstall failed: <reason>. <folder> stays in use.`, ou `oar sdk install … --reinstall` se termine avec le code 1 et *the reinstall failed* | <kbd>Ajouté en 0.9.27</kbd> npm a échoué ; le SDK qui était installé reste utilisé | Corrigez la cause comme dans les lignes ci-dessus, puis réinstallez de nouveau. Avant 0.9.27, l’échec était signalé comme prêt |
| **Reinstall** sous Windows indique `The folder … is in use; stop the sessions that use it, then try again.` | Des sessions Claude ou Cursor en cours gardent ouverts des fichiers du SDK installé | Le relais essaie pendant environ 30 secondes. Attendez que ces sessions soient inactives, ou arrêtez-les avec **☠️ Kill session**, puis appuyez de nouveau sur **Reinstall** |

<a id="turns"></a>

### Un turn est bloqué, échoue ou redémarre

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| La bannière `CLI is offline` | Aucun worker ne s’est manifesté | [Quand l’agent est injoignable](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#offline) |
| Un long turn retourne dans la queue et recommence | **Max turn duration** (Durée maximale d’un turn), 60 minutes par défaut, ou la fenêtre d’inactivité (10 minutes) a expiré | Augmentez ou videz **Max turn duration** dans **Settings → General** (Réglages → Général). [Quand un turn est bloqué](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck) |
| `System note: the … runtime sent nothing for Ns ...` | La surveillance du silence de Copilot, de Cursor ou de Grok a mis fin au turn, <kbd>Ajouté en 0.9.32</kbd> ou celle de Claude, de Claude API ou de DeepSeek (`relay.claude-turn-stalled`, `relay.claude-api-turn-stalled`, `relay.deepseek-turn-stalled`), par exemple après une requête qui ne s’est jamais connectée au réveil de la machine | Renvoyez le message. Sur Claude, la session continue, sur un Claude Code redémarré quand la note indique qu’il a été arrêté ; les messages avec lesquels vous aviez piloté ce turn s’exécutent d’eux-mêmes, ou apparaissent comme arrêtés, avec **Resend** (Renvoyer), quand Claude Code a terminé le turn mais que des tâches de fond de la session tournent encore. [Quand un turn est bloqué](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck) |
| `Relay timeout after 5 attempts` ou `Relay recovery limit reached` | Le turn a été remis en file jusqu’à épuisement des tentatives | [Quand un turn échoue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#failed) |
| Une conversation semble coincée ; **Stop** ne fait rien | Le worker est bloqué. <kbd>Ajouté en 0.9.32</kbd> Sur Claude, Claude API et DeepSeek, le relais arrête lui-même Claude Code une minute après un **Stop** que Claude Code a ignoré | **☠️ Kill session**, puis renvoyez le message. [Kill session](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#kill) |
| Les messages restent en attente | Un redémarrage est en file et retient les nouveaux messages, ou un autre relais utilise la base de données | [Le redémarrage attend](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#queued), [Un relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock) |
| Les nouveaux messages restent en file et une bannière indique *Relay restart queued — waiting for N sessions* (Redémarrage du relais en file — attente de N sessions) | Un redémarrage est en file et attend la fin des turns en cours des sessions qu’il relie ; d’ici là, aucun message n’est remis à une session | Attendez, ou appuyez sur **Restart now** (Redémarrer maintenant) ou **Cancel restart** (Annuler le redémarrage) dans la bannière. Après **Ask after a queued relay restart has waited** (Demander quand un redémarrage du relais en file a attendu), 30 minutes par défaut, la bannière pose la question au lieu de continuer d’attendre. [Le redémarrage attend](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#queued) |
| Les messages d’une conversation restent en file après un redémarrage du relais | Son worker ne s’est pas encore reconnecté. Il réessaie de lui-même, à 8 secondes d’intervalle au plus, et depuis 0.9.13 aussi quand sa connexion se bloque | Son `worker-<session>.log` contient une ligne `worker ws disconnected` par tentative échouée (les trois premières, puis une par minute) qui en donne la raison. **☠️ Kill session** démarre un nouveau worker. [Quand l’agent est injoignable](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#offline) |
| Après un redémarrage du relais, une session s’est arrêtée en plein turn et n’a plus rien fait | Son turn n’a pas pu être relancé : l’agent avait déjà pris le message | Envoyez un court « continue », ou activez **After a relay restart, tell interrupted sessions to carry on** (Après un redémarrage du relais, demander aux sessions interrompues de continuer) dans **Settings → Relays** (Réglages → Relais). Une ligne **relay** (relais) qui indique que le relais a redémarré est cette note. [Demander à une session interrompue de continuer](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#carry-on) |
| Un envoi échoue avec *This conversation's model "…" is no longer available. Choose a model and send again.* (Le modèle « … » de cette conversation n’est plus disponible. Choisissez un modèle et renvoyez.) | L’envoi ne nommait aucun modèle, et le modèle Copilot réglé pour la conversation a quitté le catalogue. Depuis 0.9.13, le relais ne passe plus de lui-même à un autre modèle | Choisissez un modèle dans la zone de saisie et renvoyez. [Modèles et raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29) |
| Un tour planifié ou issu d’un événement du relais échoue avec *This conversation has no model of its own, so this turn did not run. Choose a model in ⚙ and send the message again.* | <kbd>Ajouté en 0.9.43</kbd> Le message ne nommait aucun modèle, et ni le chat ni ses messages précédents n’en ont un. Les chats Copilot d’avant 0.9.43 peuvent être dans ce cas | Ouvrez le chat, choisissez son modèle dans ⚙ et renvoyez. [Notes de mise à jour de 0.9.43](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-43) |
| Un script ou un agent reçoit `MODEL_REQUIRED` en démarrant un chat | <kbd>Ajouté en 0.9.43</kbd> Un nouveau chat ne démarre que sur un modèle qu’il nomme | Nommez l’un des modèles que liste le refus. [Quand un agent démarre une session](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#agents) |
| **Restart web relay** ou **Empty queue** (Vider la file) affiche une erreur | Le relais a refusé la requête et en donne la raison, ou n’a pas répondu | [Restart web relay](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#restart), [Empty queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#empty) |
| Une variable définie pour le relais n’a aucun effet sur les agents | Sous tmux, seule une liste fixe de variables leur parvient | [Quelles variables parviennent aux agents](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#workers) |
| Un chat indique *⚠️ The relay could not stop this chat's old worker (pid …)* | <kbd>Ajouté en 0.9.27</kbd> Après une mise à jour, le relais n’a pas réussi trois fois à arrêter l’ancien worker | Arrêtez ce processus à la main. [Quand l’ancien worker ne s’arrête pas](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle-stuck) |
| Une réponse s’est arrêtée avec une note *Paused* (En pause) | Une limite d’utilisation | [Quand une limite d’utilisation est atteinte](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) |
| Un agent en arrière-plan ou un shell s’est arrêté de lui-même | Il a atteint le **Background task timeout** (Délai des tâches de fond), 4 heures par défaut | [Background task timeout](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#timeout) |
| Une ligne de tâche affiche `no output for N min` en ambre | La commande n’a rien écrit depuis plus longtemps que **Mark a background task as quiet after** (Marquer une tâche de fond comme silencieuse après), 10 minutes par défaut | Ouvrez sa console pour voir les dernières lignes. Certaines étapes restent longtemps silencieuses ; augmentez le réglage, ou arrêtez la tâche avec **Stop** si elle est bloquée. [Tâches silencieuses](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#quiet) |
| La console d’une commande indique *This session did not report an output file for this task.* (Cette session n’a signalé aucun fichier de sortie pour cette tâche.) | Une session dont l’agent a démarré avant la mise à jour vers 0.9.12, ou un shell sans **Stop** sur Copilot | Pour le second cas, **☠️ Kill session** sur une session inactive ; les commandes suivantes ont une console. [Par fournisseur](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#by-provider) |
| Une console indique *This task's output is no longer available.* (La sortie de cette tâche n’est plus disponible.) | La tâche s’est terminée il y a plus d’une heure, ou elle a tourné avant la mise à jour vers 0.9.13 et le relais a redémarré depuis | [Commandes terminées](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#finished), [Après un redémarrage du relais](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#restart) |
| Une console s’arrête à *Output stops here: this command pipes into tail* (La sortie s’arrête ici : cette commande est redirigée vers tail) | Une commande redirigée vers `tail` n’écrit rien avant sa fin ; la sortie arrive alors | Pour suivre une telle exécution en direct, faites-la écrire dans un fichier (`> run.log 2>&1`) et suivez ce fichier. [Commandes redirigées vers tail](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#tail) |
| Après un redémarrage du relais, une console indique qu’elle attend son worker, sans **Stop** | Le relais a gardé la sortie de la commande, mais seul son worker peut dire si elle tourne encore | Attendez quelques secondes. Une commande dont le worker n’est pas revenu est marquée terminée au bout d’environ une minute et demie. [Après un redémarrage du relais](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#restart) |
| En revenant à une longue conversation, vous ne retrouvez pas tous les anciens messages que vous aviez chargés | Seuls **Messages kept per conversation for switching back** (Messages conservés par conversation pour y revenir), 200 par défaut, sont gardés autour de votre position, pour les huit dernières conversations | Augmentez ce réglage dans **Settings → General**. [Rechargement, changement, rotation](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#position) |
| Une conversation refuse d’être supprimée ou archivée | Un turn ou une tâche de fond tourne encore | [Supprimer](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#delete) |
| *Couldn't stop this conversation's session, so it was not archived*, ou *… so nothing was deleted* | Un processus du worker de la conversation tournait encore après que le relais l’a arrêté. <kbd>Ajouté en 0.9.26</kbd> Un worker déjà terminé ne provoque plus cela | Réessayez dans un instant ; si l’échec persiste, terminez vous-même ce processus. [Quand la session ne s’arrête pas](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#stop-failed) |
| Une réponse en échec affiche un bouton | Le relais connaît la solution | [Boutons sur une réponse en échec](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#failed-buttons) |
| Le relais s’est arrêté ou a redémarré, et son journal indique *JavaScript heap out of memory* | <kbd>Ajouté en 0.9.19</kbd> La mémoire du relais a atteint sa limite de heap | Le relais redémarre de lui-même. [Le relais a manqué de mémoire](#out-of-memory) |

<a id="questions"></a>

### Questions et approbations

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| L’agent attend et rien ne se passe | Une carte de question ou d’approbation est ouverte, peut-être sur un autre appareil. Un turn qui attend une carte n’est jamais considéré comme bloqué | Répondez à la carte, ou appuyez sur **Stop**. [Tant qu’une carte est ouverte](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#waiting) |
| Une carte d’approbation ne prend pas votre réponse tapée | Le texte tapé ne permet pas de dire oui | Utilisez **Allow** ou **Deny** (Refuser). [Cartes d’approbation](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals) |
| La carte a disparu et l’agent a continué | Personne n’a répondu en 8 heures, ou **Stop** l’a fermée | [Tant qu’une carte est ouverte](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#waiting) |
| Le bouton d’envoi affiche [**Queue**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#held) (Mettre en file) | Une carte est ouverte ; le message part une fois que vous avez répondu | [Tant qu’une carte est ouverte](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#waiting) |
| `You are offline. Answer queued` | Pas de connexion au moment de votre réponse | [Répondre depuis ailleurs](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#elsewhere) |
| Une session Claude attend sur un **Safety check** (Vérification de sécurité) pour un fichier comme `.bashrc`, `.npmrc`, ou un fichier sous `.git/` ou `.claude/`, même en *autopilot* | <kbd>Ajouté en 0.9.27</kbd> Claude Code marque le fichier comme sensible, et vous seul approuvez une telle modification, une fois | Vérifiez le fichier et le changement, puis **Allow once** (Autoriser une fois) ou **Deny**. Un changement de plus de 8 000 caractères est refusé sans carte. [Modifications de fichiers sensibles](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#sensitive-files) |
| Un agent Grok pose une question et aucune carte n’apparaît | Grok n’a pas de [cartes](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29#by-provider) | Répondez dans la zone de saisie. [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#troubleshooting) |
| Un bouton de réponse manque dans une notification | La question n’a pas de choix, ou ils sont trop longs | [Notifications](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#troubleshooting) |

<a id="together"></a>

### Des agents qui travaillent avec d’autres sessions et relais

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| L’agent n’a pas d’[outil pour les sessions](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#setup), ou signale `REMOTE_RELAY_SESSION_LIMIT`, `REMOTE_RELAY_NESTED_SESSION` ou `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | L’interrupteur est désactivé, ou une limite s’applique | [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#troubleshooting) |
| `REMOTE_RELAY_LOCKED` | Vous n’avez pas mentionné le relais dans cette conversation | [Relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#troubleshooting) |
| Un relais affiche **Offline** (Hors ligne) ou **Token not accepted** (Token refusé) | L’autre relais est arrêté, son token a changé, ou <kbd>Ajouté en 0.9.27</kbd> il n’accepte plus la clé qu’il a donnée à ce relais | [Relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#troubleshooting) |
| La ligne d’un relais associé indique **Legacy token** (Ancien token), **Old version** (Ancienne version) ou **Re-add from link**, ou un prompt affiche **claimed** (non vérifié) | <kbd>Ajouté en 0.9.27</kbd> Ce relais n’a pas de clé confirmée ici, ou refuse celle de ce relais | Mettez les deux à jour vers 0.9.27 ou plus récent et utilisez **Re-pair** (Réassocier). [Des clés à eux](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#keys) |
| Le `answer_question` d’un agent est refusé | <kbd>Ajouté en 0.9.27</kbd> Vous seul répondez aux questions | Répondez-y dans sa session ou dans l’Inbox. [Ce que les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens) |
| Les agents d’un autre relais ne peuvent pas envoyer de prompts ici (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** (Accepter les prompts des agents d’autres relais) est désactivé | [Relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#troubleshooting) |
| La surveillance d’une session sur un relais associé indique qu’il faut une mise à jour | L’autre relais exécute une version plus ancienne d’OAR | [Sessions sur un relais associé](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#paired) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | L’agent a nommé un modèle que le relais cible ne liste pas pour le fournisseur, par exemple `gpt-5-4` pour `gpt-5.4` | La réponse donne les correspondances proches et les ids valides. [Quels modèles sont acceptés](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#models) |
| Un agent qui surveille n’est plus réveillé quand une commande shell se termine | Depuis 0.9.13, les événements par défaut omettent les commandes shell qui se sont bien terminées ; les échecs le réveillent toujours | Abonnez-vous avec `task_finished` dans `events`. [Les événements par défaut](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#default-events) |
| Des agents qui travaillent ensemble s’arrêtent trop souvent sur une carte **Loop guard** (Garde-fou anti-boucle), ou jamais | Le [garde-fou anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard) demande après 30 prompts sans message de votre part | <kbd>Ajouté en 0.9.28</kbd> Changez le nombre sous **Settings → Relays → Agent sessions → Loop guard**, ou répondez **Allow for this session** (Autoriser pour cette session) ; **Revoke** (Révoquer) à cet endroit l’annule |
| Un agent qui surveille reçoit un événement `late_reply` au lieu d’un `turn_end` | <kbd>Ajouté en 0.9.28</kbd> Il a envoyé un prompt à cette session sans attendre la réponse, ou son attente s’est écoulée | Rien : la réponse tardive contient toute la réponse. [Réponses tardives](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#late-replies) |
| Tout autre code `REMOTE_…` | | [Erreurs](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#errors) |

<a id="files"></a>

### Fichiers, aperçus et partage

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| *File not found* (Fichier introuvable) quand vous cliquez sur un chemin dans une réponse | Un chemin absolu hors du workspace est lu comme un chemin du workspace | [Où mène un lien dans une réponse](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29#links), [Ce que la visionneuse peut ouvrir](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29#access) |
| Un lien de fichier échoue ou un fichier ne s’ouvre pas | Le fichier est hors de ce que la visionneuse peut lire | [Ce que la visionneuse peut ouvrir](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29#access) |
| Un lien de fichier copié hors de la page cesse de fonctionner | <kbd>Ajouté en 0.9.27</kbd> Un fichier par chemin s’ouvre avec une autorisation de fichier qui dure 10 minutes, dans ce navigateur seulement | Ouvrez-le de nouveau depuis la page. [Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions) |
| Un dossier de l’explorateur de fichiers s’ouvre vide | Le relais ne peut pas le lire | [Limites](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#limits) |
| L’agent devrait faire un commit, annuler ou pousser, mais **Git changes** (Modifications Git) n’a pas de bouton | Cette vue ne fait qu’afficher les modifications | [Ce qu’elle ne fait pas](https://github.com/oar-sh/oar/wiki/Modifications-Git-%28FR%29#limits) |
| Un lien d’[aperçu](https://github.com/oar-sh/oar/wiki/preview-%28FR%29) ne s’ouvre pas, affiche `No such preview` ou `Preview upstream unreachable`, ou la page est vide | La lane est désactivée, le serveur de dev s’est arrêté, ou l’app écrit des chemins absolus | [Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#troubleshooting) |
| `Preview lane is disabled` ou `Preview lane failed its startup checks` | La lane est désactivée ou une vérification a échoué | [Quand la lane refuse de démarrer](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#interlocks) |
| `Too many live previews (max 8, set in Settings → Previews)` ou `No new previews` | La limite, ou une limite à 0 | [Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#troubleshooting) |
| Un lien partagé demande au lecteur de se connecter, affiche un ancien état, ou ne peut être ouvert par personne d’autre | Cloudflare Access, une règle de cache, ou un relais qui n’écoute que sur cette machine | [Joindre le relais](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#reach) |
| Un lien partagé répond `404` | Le partage a été arrêté, le lien renouvelé, ou la conversation supprimée | **Settings → Sharing** (Réglages → Partage) liste les liens qui fonctionnent. [Vos liens partagés](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#manage) |
| Un chemin apparaît encore dans une vue partagée | Un chemin relatif, ou un chemin dans une image | [Chemins et noms de fichiers](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#paths) |
| Un aperçu apparaît comme non servi dans **Settings → Previews** (Réglages → Aperçus) | Le relais n’a pas pu le vérifier à son démarrage | Il est revérifié toutes les 15 secondes. [Les aperçus après un redémarrage](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#restart) |

<a id="devices"></a>

### Les notifications et l’app installée

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| L’interrupteur des notifications est grisé | La page n’est pas en HTTPS ni sur `localhost` | [Notifications](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#troubleshooting) |
| Les notifications ont cessé, ou n’arrivent que sur un appareil | Bloquées dans le navigateur, appareil désactivé, ou un autre appareil a OAR ouvert au premier plan | [Notifications](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#troubleshooting) |
| Le navigateur ne propose pas d’installation | Le relais n’est pas en HTTPS ni sur `localhost` | [Ce qu’il lui faut](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#needs) |
| L’app affiche **Enter your access token to connect** (Saisissez votre token d’accès pour vous connecter) | Pas de connexion valide dans l’app | [Se connecter dans l’app](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#sign-in) |
| **Suspend host** (Mettre l’hôte en veille) manque ou ne fait rien | Son réglage est désactivé, le relais n’est pas sous Windows, ou quelque chose tourne encore | [Mettre l’hôte en veille](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29#troubleshooting) |

<a id="updates"></a>

### Mises à jour

| Ce que vous voyez | Cause habituelle | Solution |
|---|---|---|
| **Update** manque, ou la vérification ne trouve rien | Un checkout git, une version ignorée, ou aucune version plus récente connue | [Si ça ne marche pas](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#troubleshooting) |
| **Check for updates** (Rechercher des mises à jour) est grisé | `OAR_NO_UPDATE_CHECK` est défini sur le relais | [Si ça ne marche pas](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#troubleshooting) |
| `oar update` se termine avec le code 1 et `Could not fetch …`, ou renvoie à `--to` | Le manifeste ne peut pas être récupéré, ou la vérification est désactivée | `oar update --to X.Y.Z` fonctionne toujours. [Si ça ne marche pas](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#troubleshooting) |
| `oar update --to=0.9.2` installe la version la plus récente | `--to=` est ignoré | Écrivez `--to 0.9.2` avec une espace. [`oar update`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#update) |
| Une mise à jour échoue avec `EACCES` | npm ne peut pas écrire dans le dossier du paquet | [Si ça ne marche pas](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#troubleshooting) |
| L’ancienne version tourne encore après une mise à jour | Le redémarrage attend la fin des turns en cours, ou la mise à jour ne s’est pas appliquée | [Le redémarrage attend](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#queued), [Si ça ne marche pas](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#troubleshooting) |
| L’app installée affiche une ancienne page | Elle passe à la nouvelle version à son démarrage | [Mises à jour](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#updates) |
| Après la mise à jour vers 0.9.27, une bannière vous demande d’arrêter et de redémarrer le relais une fois | <kbd>Ajouté en 0.9.27</kbd> Un relais sans le service systemd tourne encore sous un processus qui garde l’ancien token sur sa ligne de commande | `oar stop`, puis `oar start` ; sous Windows, vous pouvez aussi fermer la session et la rouvrir. Voir [Notes de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-27) |
| Après un retour à la 0.9.26 ou antérieure, le relais répond `401` | Cette version lit son token dans `config.json`, qui n’en contient pas | Exécutez-y `oar setup --new-token`. [Revenir à 0.9.26](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-26) |
| Après un retour à la 0.9.26 ou antérieure, les relais associés affichent *unauthorized* (non autorisé) | Cette version ne sait pas utiliser les clés, et celle-ci a enregistré ses associations de sorte que l’ancienne envoie une valeur de substitution au lieu de son token du relais | Retirez chaque relais associé dans **Settings → Relays** et associez-le de nouveau. Retirez-les avant de revenir en arrière. [Revenir à 0.9.26](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-26) |
| **Settings → Features** (Réglages → Fonctionnalités) affiche *Failed to load feature flags from the relay.*, ou changer **Copilot engine** (Moteur Copilot) affiche *Failed to update Copilot settings* | <kbd>Ajouté en 0.9.28</kbd> La page a été chargée avant la mise à jour ; les deux ont disparu | Rechargez la page. [Notes de mise à niveau pour 0.9.28](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-28) |
| Après la mise à jour vers 0.9.28, un message en file ne s’exécute jamais | <kbd>Ajouté en 0.9.28</kbd> Une version antérieure l’a mis de côté pendant le redémarrage d’une session, et rien ne le libère | Annulez-le dans la conversation et renvoyez-le. [Notes de mise à niveau pour 0.9.28](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-28) |
| **ℹ️ About OAR** indique *Workers: N, M on an older build* (Workers : N, dont M sur un build plus ancien) | <kbd>Ajouté en 0.9.21</kbd> Normal pendant un moment : le relais les remplace une fois leurs sessions inactives, en général une dizaine de minutes après le dernier turn ; <kbd>Ajouté en 0.9.48</kbd> celui d’une session occupée, quelques secondes après la fin d’un turn | Rien à faire. Un nombre qui reste bien plus longtemps : [Les workers après une mise à jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle) |

<a id="storage-hold"></a>

## Relais en pause <kbd>Ajouté en 0.9.46</kbd>

Quand le disque qui contient la base de données du relais est presque plein
(moins de 512 Mo libres), ou qu’une écriture dans la base échoue parce que le
disque est plein ou ne peut pas être écrit (`SQLITE_FULL`, `SQLITE_IOERR`,
`SQLITE_CANTOPEN`), le relais se met en pause au lieu de faire échouer les
écritures une à une ou de planter en boucle. Chaque page affiche une barre
rouge : *Relay on hold: <cause>. Nothing new is accepted; reading works.*
(Relais en pause : <cause>. Rien de nouveau n’est accepté ; la lecture
fonctionne.)

<a href="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/storage-hold-bar.png?v=0.9.46"><img src="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46" alt="OAR avec une conversation ouverte et la barre rouge en travers du haut : Relay on hold: the disk with the database has 300 MB free. Nothing new is accepted; reading works. Avec le bouton Check now and resume"></picture></a>

- **Ce que cela signifie.** Les nouveaux prompts, les nouvelles sessions, les
  téléversements, les planifications, les exécutions de pipeline, et les
  `send`, `create_session`, `ask` et `subscribe` des agents sont refusés
  (HTTP 503 `RELAY_STORAGE_HOLD`) ; la queue ne distribue rien. La lecture
  fonctionne : les conversations, l’Inbox, `/api/status`, `oar status`. On
  peut répondre aux cartes ouvertes, et les turns qui tournaient déjà
  continuent. Rien n’échoue ni n’est envoyé deux fois : ce qui attendait est
  repris quand le relais reprend. Une notification push dit que le relais est
  en pause (au plus une toutes les 15 minutes), et une autre qu’il a repris.
- **Libérer de la place.** Faites de la place sur le disque du dossier de
  données : vos propres vieux fichiers, les sauvegardes dont vous n’avez plus
  besoin (gardez la plus récente), les gros téléversements. Les fichiers
  temporaires de SQLite sont dans `tmp/` dans le dossier de données, pas dans
  le dossier temporaire du système : un dossier temporaire système plein ou
  petit ne provoque donc pas de pause, et seul ce disque a besoin de place.
  Voir [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29).
- **Reprendre.** Le relais vérifie de lui-même toutes les 30 secondes et
  reprend après deux écritures de test réussies d’affilée, dès qu’au moins
  1 Go est libre. **Check now and resume** (Vérifier maintenant et reprendre)
  dans la barre rouge fait aussitôt une écriture de test et reprend si elle
  réussit ; sinon, il dit pourquoi (par exemple combien d’espace est libre).
  Un court avis vert *Relay resumed* (Relais repris) suit.
- **Agents.** `relay_info` et `list_relays` montrent `storageHold` pour un
  relais, et un agent abonné à l’événement `storage_hold` est prévenu quand le
  relais se met en pause et quand il reprend (sur un relais associé
  aussitôt ; sur le relais en pause lui-même quand il reprend).

<a id="another-oar"></a>

## Un autre oar sur cette machine <kbd>Ajouté en 0.9.46</kbd>

Un `oar` d’une installation plus ancienne (un `npm install -g` global d’une
version antérieure, un vieux checkout, un `oar.cmd` Windows que `PATH` trouve
en premier) peut encore être appelé sur une machine dont le relais tourne en
version plus récente. Depuis 0.9.46, un `oar` vérifie d’abord sa version et
indique *CLI_VERSION_MISMATCH* avec le chemin de l'`oar` qui a tourné ; les
plus anciens ne vérifient pas, et un très ancien démarre un relais pour toute
commande qu’il ne connaît pas, `oar status` compris.

1. Trouvez chaque `oar` du `PATH` : `which -a oar` (Linux, macOS, WSL) ou
   `where oar` (Windows). `oar --version` de chacun, ou le chemin dans la
   ligne *CLI_VERSION_MISMATCH*, les distingue.
2. Gardez celui qui est venu avec le relais, et supprimez l’ancien global :
   `npm uninstall -g @oar-sh/oar` avec le Node.js de cette installation (son
   `npm` est à côté de l’ancien `oar`), ou retirez du `PATH` le lien de
   l’ancien checkout. N’exécutez pas l’ancien `oar uninstall` : il
   supprimerait le démarrage automatique du relais que vous gardez.
3. Exécutez `oar status` avec celui qui reste : il affiche sa version à côté
   de celle du relais.

Un `oar` plus récent à côté d’un relais plus ancien en marche est l’état
normal juste après `npm install -g` : `oar restart` (ou `oar update`) fait
passer le relais à la nouvelle version.

<a id="restore-backup"></a>

## Restaurer une sauvegarde de la base de données <kbd>Ajouté en 0.9.20</kbd>

Les [sauvegardes](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) du relais se
trouvent dans `backups/` dans le dossier d’état, dans `server/backups/` dans un
checkout git, ou dans `dbBackups.dir` ; `oar doctor` les liste. Chacune porte
le nom de la version qui a tourné sur les données, celle vers laquelle revenir.
Une sauvegarde `pre-update-from-unknown` contient les données de la version
précédant celle de son nom.

1. Arrêtez complètement le relais : `oar stop`, ainsi que le service systemd ou
   le démarrage automatique, pour que rien ne le relance.
2. Déplacez les fichiers de la base de données en service hors du dossier de
   données, dans un dossier à vous : `oar.db`, `oar.db-wal`, `oar.db-shm`,
   `copilot.db`, `copilot.db-wal` et `copilot.db-shm`, ceux qui sont présents.
3. Copiez la sauvegarde dans le dossier de données sous le nom sur lequel
   tourne la version que vous démarrez : `copilot.db` pour une version
   antérieure à 0.9.20 ; pour 0.9.20 et plus récent, le nom sur lequel le
   relais tournait, qu’affichait `oar doctor`. La sauvegarde est un seul
   fichier : aucun `-wal` ni `-shm` ne va avec.
4. Démarrez la version à laquelle appartiennent les données : installez-la
   d’abord si nécessaire, avec `oar update --to <version>` ou ce commit dans
   un checkout git, puis `oar start`.

<kbd>Ajouté en 0.9.27</kbd> Une base de données restaurée contient une copie plus ancienne du hash du token
du relais. Si le token a été remplacé avec `oar setup --new-token`, ou modifié
hors d’OAR, après la sauvegarde, le démarrage suivant affiche *The relay token
was changed outside OAR* : c’est attendu après une restauration que vous avez faite vous-même, donc
ignorez l’avertissement. Le token en vigueur est celui de `relay-secrets.json`.

La base de données restaurée nomme l’ancienne version comme la dernière à
avoir tourné dessus : un démarrage ultérieur d’une version plus récente la
sauvegarde donc de nouveau avant ses migrations. N’ouvrez une sauvegarde qu’en
lecture seule (`sqlite3 'file:<backup>?immutable=1'`) : l’ouvrir en écriture
crée à côté d’elle des fichiers `-wal` et `-shm` et peut la modifier.

<a id="out-of-memory"></a>

## Le relais a manqué de mémoire <kbd>Ajouté en 0.9.19</kbd>

Le relais démarre avec une limite de heap fixe : 60 % de la RAM de la machine, par pas de 64 Mo, au moins 2 048 Mo et au plus 8 192 Mo, et jamais en dessous de la valeur par défaut de Node.js, mais jamais au-dessus de la mémoire disponible. Dans un conteneur doté d’une limite de mémoire, c’est cette limite qui compte à la place de la RAM. Sur une machine de 4 Go, cela fait environ 2,3 Go. Chaque démarrage inscrit la limite et son origine dans le journal :

```text
[relay] heap limit 2368 MB (default: 60% of 3.9 GB RAM)
```

Au démarrage puis toutes les 10 minutes, le journal reçoit une ligne comme `[relay] memory rss=812 heapUsed=640 heapLimit=2560`, et une ligne `[relay] memory high: …` de plus quand le heap utilisé dépasse 80 % de la limite. <kbd>Ajouté en 0.9.43</kbd> La ligne ajoute la mémoire externe et celle des array buffers, la mémoire libre et totale de la machine, le plus long retard de la boucle d’événements et, sous Windows, la charge de validation (commit charge) ; tant que cette charge dépasse 90 % de sa limite, la ligne arrive chaque minute.

Quand le relais manque de mémoire, il redémarre de lui-même, comme après tout plantage : jusqu’à 2 fois de suite, et le 3ᵉ plantage d’affilée l’arrête avec le code de sortie 1, après quoi le service systemd de Linux le redémarre. Une exécution de 10 minutes ou plus remet le compte à zéro. <kbd>Ajouté en 0.9.20</kbd> Le service le redémarre au bout de 2 secondes, puis avec des attentes plus longues jusqu’à 5 minutes, et n’abandonne jamais ; avec un systemd antérieur à 254, c’est toutes les 10 secondes. Voir [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux). Avant 0.9.19, un relais à court de mémoire restait arrêté. Après une mise à jour depuis une version antérieure, la limite de heap et ce redémarrage ne fonctionnent qu’une fois `oar` lui-même arrêté puis redémarré ([Notes de mise à niveau pour 0.9.19](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-19)).

Pour fixer la limite vous-même, mettez `heapLimitMb` (en Mo entiers, au moins 512) dans [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29#memory) et redémarrez le relais. Un `--max-old-space-size` dans `NODE_OPTIONS`, ou sur la ligne de commande `node` qui démarre `server.js`, l’emporte sur `heapLimitMb`. Contrairement à `heapLimitMb`, un `NODE_OPTIONS` défini dans un shell est perdu quand autre chose redémarre le relais.

<a id="heap-snapshot"></a>

### L’instantané du heap

Quand le heap approche de sa limite, Node.js écrit un instantané du heap (`Heap.<date>.<time>.<pid>.….heapsnapshot`) dans le dossier `diagnostics` du dossier de données du relais ([Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#contents)). Le relais crée ce dossier et inscrit son chemin dans le journal au démarrage ; sous Linux et macOS, vous seul pouvez l’ouvrir.

- **Disque :** un instantané fait à peu près la taille du heap utilisé, donc jusqu’à la limite. Quand le lecteur du dossier de données a moins de deux fois la limite de heap de libre, le relais démarre sans instantané et indique pourquoi dans le journal.
- **Mémoire :** l’écrire peut demander jusqu’à environ deux fois le heap utilisé, et le relais ne répond pas pendant l’écriture. Sur une petite machine, l’écriture peut échouer ou faire terminer le processus ; le relais s’arrête alors comme il l’aurait fait sans instantané.
- **Le lire :** copiez-le hors de la machine, ouvrez-le dans Chrome DevTools, sous **Memory** → **Load** (Mémoire → Charger), et triez par *Retained size* (taille retenue) pour voir ce qui occupe la mémoire. Un instantané d’une exécution antérieure saine montre ce qui a grossi.

> [!WARNING]
> **Un instantané contient vos secrets**
>
> Un instantané du heap contient tout ce qui était dans la mémoire du relais, y compris le token d’accès et les clés d’API des fournisseurs. Ne le partagez jamais tel quel, et supprimez-le une fois lu : le relais ne supprime jamais les instantanés.

<a id="report"></a>

## Signaler un problème

Si rien de ce qui précède ne vous aide, ouvrez une issue sur
[github.com/oar-sh/oar/issues](https://github.com/oar-sh/oar/issues). Joignez :

- la sortie de `oar --version` ;
- la sortie de `oar doctor`, et celle de `oar status` ;
- ce que vous avez fait, ce que vous attendiez et ce qui s’est passé, avec le
  message exact ;
- les lignes pertinentes du journal qui correspond au problème
  ([Journaux](#logs)), pas le fichier entier.

> [!WARNING]
> **Retirez d’abord les secrets**
>
> Avant de publier, retirez les tokens d’accès (y compris la partie `?token=`
> d’une adresse), les clés d’API et les tokens de tunnel, et remplacez les
> chemins personnels, les noms d’hôte et les noms de compte. L’issue est
> publique.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/troubleshooting/">oar.sh/fr/docs/troubleshooting/</a>. Les modifications faites ici sont écrasées.</sub>
