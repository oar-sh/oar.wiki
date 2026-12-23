<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/GitHub-Copilot) · [Deutsch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

GitHub Copilot utilise la Copilot CLI connectée sur l’hôte du relais.
<kbd>Ajouté en 0.9.30</kbd> Il a un interrupteur comme les autres fournisseurs : un relais
déjà utilisé le garde activé, et un nouveau relais ne démarre avec lui activé
que si la Copilot CLI est installée et a été lancée une fois (voir
[Activer et désactiver Copilot](#switch)). Chaque conversation tourne dans un worker sans interface, sur le SDK fourni avec la
Copilot CLI. Ce worker vous offre le pilotage, un [panneau pour les tâches de
fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) et des [questions à choix
multiple](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#several).

OpenAI avec votre propre clé, et OpenAI Image, tournent sur le même worker :
les parties de cette page consacrées à la CLI et au worker s’y appliquent donc
aussi. Leur clé et leurs modèles sont sur la page [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29).

<a id="needs"></a>

## Ce qu’il vous faut

- **La Copilot CLI**, connectée, sur l’hôte du relais. Installez-la depuis
  [**Settings → Providers → Copilot**](#install) (Réglages → Fournisseurs →
  Copilot), ou avec `npm install -g @github/copilot`, puis lancez `copilot`
  une fois dans un terminal sur l’hôte du relais et connectez-vous. Votre
  compte GitHub doit avoir un forfait Copilot qui inclut Copilot CLI. Les chats
  OpenAI et OpenAI Image ont besoin de la CLI installée et lancée une fois,
  mais pas connectée.
- **Copilot CLI 1.0.113 ou plus récente.** <kbd>Ajouté en 0.9.33</kbd> Le SDK Copilot a changé
  en 1.0.113 la façon d’ouvrir une session, et OAR ne pilote que celle-là. Avec
  une CLI plus ancienne, un turn Copilot, OpenAI ou OpenAI Image échoue avec
  *The installed Copilot SDK … is older than 1.0.113, which this OAR needs.
  Update the Copilot CLI …*, et la liste des modèles et l’import de sessions
  s’arrêtent avec le même message. Mettez à jour avec **Update** (Mettre à jour)
  dans [**Settings → Providers → Copilot**](#install), ou avec `copilot update`
  sur l’hôte du relais, puis renvoyez le message ; le relais n’a pas besoin de
  redémarrer.
- **Aucun redémarrage du relais.** <kbd>Ajouté en 0.9.28</kbd> Le relais cherche la runtime
  de la CLI chaque fois que le worker d’une conversation Copilot, OpenAI ou
  OpenAI Image démarre : une CLI installée ou mise à jour pendant que le relais
  tourne sert donc dès le chat suivant.
- **La CLI GitHub (`gh`), connectée** (facultative), seulement pour la carte
  Copilot de [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#copilot) (Vérifier la
  consommation). Un token dans `GH_TOKEN` ou `GITHUB_TOKEN` fait aussi l’affaire.

<a id="install"></a>

### Installer et mettre à jour la CLI depuis les Réglages <kbd>Ajouté en 0.9.28</kbd>

En haut de [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#copilot),
la ligne **GitHub Copilot CLI** indique si la CLI est installée, sa version et
son emplacement. Ses boutons dépendent de l’état :

| Bouton | Quand | Ce qu’il fait |
|---|---|---|
| **Install** (Installer) | Aucune CLI trouvée | Vous demande confirmation, en nommant la commande et le dossier où elle écrit. Sous Linux et macOS, il lance le script d’installation de GitHub (`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`) et place `copilot` dans `~/.local/bin`. Sous Windows, il lance `npm install -g @github/copilot`. |
| **Update** (Mettre à jour) | CLI trouvée | Vous demande confirmation, puis lance `copilot update`. |
| **Cancel** (Annuler) / **Dismiss** (Ignorer) | Pendant une exécution / après sa fin | Arrête l’exécution / efface le résultat. |

- **Seulement des téléchargements vérifiés.** Sous Linux et macOS, rien n’est
  installé si le script n’a pas vérifié le téléchargement par rapport au
  fichier de sommes de contrôle de la version. L’hôte du relais a besoin pour
  cela de `sha256sum` ou de `shasum`. Si la vérification n’a pas eu lieu,
  l’installation échoue et un `copilot` antérieur reste tel quel. Sous Windows,
  npm vérifie le paquet avec le hachage d’intégrité du registre.
- **Pas de terminal, pas de modification du profil.** Le script tourne sans
  terminal : il ne demande donc jamais à modifier votre profil de shell. Le
  relais trouve `copilot` dans `~/.local/bin` même quand ce dossier n’est pas
  dans votre `PATH`.
- **Le premier lancement.** Le SDK n’existe qu’après le premier lancement de la
  CLI. Après une installation ou une mise à jour, le relais lance une fois
  `copilot --version`, qui décompresse la CLI et peut prendre plusieurs
  secondes, et ne considère l’exécution comme terminée que s’il trouve ensuite
  le SDK. Un chat Copilot démarré après cela l’utilise.
- **Une copie installée autrement.** `copilot update` écrit dans votre cache
  utilisateur, jamais dans le dossier où la CLI est installée : **Update**
  fonctionne donc aussi pour une CLI installée avec npm, Homebrew ou dans un
  dossier système. Une telle copie n’est ni réinstallée ni supprimée depuis le
  panneau ; la ligne le précise. Un `copilot` qui n’est ni dans le `PATH` du
  relais, ni dans `~/.local/bin`, ni dans `/usr/local/bin`, ni, sous Windows,
  dans `%APPDATA%\npm`, apparaît comme non installé, et **Install** ajoute une
  seconde copie qui partage sa connexion et son cache.
- **Se connecter dans un terminal.** Le panneau ne vous connecte pas. Lancez
  `copilot` une fois dans un terminal sur l’hôte du relais et suivez sa
  procédure de connexion.

La sortie s’affiche au fil de l’eau dans le panneau sous **Install log**
(Journal d’installation), y compris sur d’autres appareils. Voir aussi
[Installer ou mettre à jour la CLI d’un fournisseur](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#cli).

<a id="finding"></a>

### Comment OAR trouve la CLI

Le worker pilote la runtime fournie avec la Copilot CLI : le dossier
`copilot-sdk` à l’intérieur de l’un des dossiers de version de la CLI. Le
relais ne télécharge rien pour Copilot. Il explore ces dossiers et prend la
version la plus récente qu’il trouve :

| Système | Dossiers |
|---|---|
| Linux | `~/.cache/copilot/pkg`, `~/.copilot/pkg`, puis `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`, `~/.copilot/pkg`, puis `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg`, puis `~/.copilot/pkg` |

Sous Linux, les dossiers suivent `XDG_CACHE_HOME` et `XDG_DATA_HOME` quand vous
les définissez. Définissez `COPILOT_PKG_DIR` pour ajouter un dossier à
explorer, ou `COPILOT_SDK_PATH` pour désigner directement le dossier
`copilot-sdk` de la runtime. Avant 0.9.28, le relais explorait
`~/Library/Application Support/copilot/pkg` sous macOS, où la CLI ne range pas
ses versions.

Si rien n’est trouvé, le worker ne démarre pas et le turn échoue avec un
message qui nomme les dossiers explorés :

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## Activer et désactiver Copilot <kbd>Ajouté en 0.9.30</kbd>

**Enable GitHub Copilot** (Activer GitHub Copilot), en haut de
[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#copilot), active
et désactive le fournisseur comme les interrupteurs des autres fournisseurs. La ligne en dessous indique son état :

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **Après la mise à jour vers 0.9.30**, un relais déjà utilisé (il a une
  conversation, ou un réglage que vous avez fait) garde Copilot activé. Rien ne
  change.
- **Un nouveau relais** décide une seule fois, à son premier démarrage : activé
  si la Copilot CLI est installée et a été lancée une fois, de sorte que son
  dossier de version est décompressé dans le [cache de paquets](#finding) de la
  CLI (`copilot --version` s’en charge), désactivé sinon. `COPILOT_SDK_PATH` ne
  compte pas. Installer la CLI plus tard ne l’active pas ; la ligne de la CLI
  indique alors *Switch Copilot on above to use it.* (Activez Copilot ci-dessus
  pour l’utiliser.) L’activer ici suffit.
- <kbd>Ajouté en 0.9.31</kbd> **Si la mise à jour de la base de données échoue** (celle qui
  garde Copilot activé pour un relais déjà utilisé) à un démarrage de 0.9.31
  ou d’une version ultérieure, Copilot reste désactivé jusqu’à ce
  qu’un démarrage ultérieur l’applique ou que vous l’activiez ici ; le journal du
  relais indique *migration 0043 failed*. Entre-temps, rien n’est décidé
  d’après la CLI.
- **L’activer** relit la liste des modèles de Copilot.

Tant que Copilot est désactivé :

- Il n’est pas dans [**New Chat**](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider) (Nouveau chat),
  ses modèles quittent les listes de modèles et
  [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models)
  (Sélectionner des modèles), et [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#copilot)
  n’a pas d’onglet Copilot.
- Le relais n’[importe pas les sessions Copilot](#import) et ne lit pas la
  liste des modèles de Copilot, ni au démarrage ni après une installation de la
  CLI.
- Un chat Copilot garde son historique mais n’accepte aucun message. La zone de
  saisie est verrouillée avec *Copilot is switched off on this relay. Switch it
  on in Settings → Providers → Copilot to continue this chat.* (Copilot est
  désactivé sur ce relais. Activez-le dans Settings → Providers → Copilot pour
  continuer ce chat.), et son bouton indique **Copilot settings** (Réglages
  Copilot). Le `send` d’un agent est
  refusé avec `409 COPILOT_SWITCHED_OFF`. Un message mis en file autrement (une
  planification, un événement du relais, l’action d’une carte de plan, un turn
  repris), ou un message qui était déjà en file, échoue avec le même conseil et
  un bouton **Copilot settings**. Activez Copilot et renvoyez le message ; rien
  n’est déplacé vers un autre fournisseur.
- Tant qu’il est désactivé, aucun worker Copilot ne démarre : ni au démarrage
  du relais, ni quand vous désarchivez un chat Copilot, ni lors d’un lancement
  à la main, refusé avec `409 COPILOT_SWITCHED_OFF`. Les messages en attente
  du chat échouent à la place avec la note de l’interrupteur. <kbd>Ajouté en 0.9.31</kbd>
  Cela vaut aussi pour un message accepté juste avant que l’interrupteur ne
  soit désactivé, et un worker Copilot que le relais remplace après une mise à
  jour est arrêté et n’est pas redémarré.
- <kbd>Ajouté en 0.9.31</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#delete)
  (Supprimer) supprime un chat Copilot sans démarrer Copilot : sa session reste
  dans le dossier des sessions de la Copilot CLI. Recharger l’historique d’un
  chat depuis Copilot est refusé, avec la raison.
- <kbd>Ajouté en 0.9.31</kbd> [`/compact`](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#refused) dans un chat
  Copilot est refusé, avec la raison ; rien n’est créé ni archivé. Compacter un
  chat sur un autre fournisseur n’est pas concerné.
- Sans chat ouvert, la zone de saisie ne démarre aucun chat d’elle-même : son
  bouton indique **New chat** et ouvre New Chat, où vous
  choisissez le fournisseur.
- Les [relais appairés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) en 0.9.30 ou
  plus récent et leurs agents voient Copilot comme non configuré. Un relais
  encore en 0.9.29 le liste comme configuré, mais un
  [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#create-session)
  pour Copilot est refusé quand même, et rien n’est créé.

[OpenAI et OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) gardent leur propre
interrupteur. Ils ont besoin de la Copilot CLI installée, mais ni de
l’interrupteur de Copilot ni de sa connexion. Tant que la CLI manque, le
sous-onglet **OpenAI** indique *Needs the GitHub Copilot CLI: OpenAI chats run
in its worker. No Copilot login is needed.* (Nécessite la GitHub Copilot CLI :
les chats OpenAI tournent dans son worker. Aucune connexion Copilot n’est
nécessaire.) avec un bouton **Install**.

<a id="worker"></a>

## Comment Copilot tourne

Chaque conversation Copilot a son propre processus worker sur l’hôte du relais,
qui pilote la runtime de la Copilot CLI sans terminal. Vous y avez :

- <kbd>Ajouté en 0.9.3</kbd> [**Steer**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#sending)
  (Piloter) : un message que vous envoyez pendant un turn entre dans le turn en
  cours. Le bouton affiche **Queue** (Mettre en file) tant qu’une carte de
  question ou une approbation est ouverte, que le turn compacte ou qu’un appel
  d’outil tourne.
- <kbd>Ajouté en 0.9.3</kbd> Les agents en arrière-plan et les shells détachés dans le
  [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) de la zone
  de saisie, chacun avec un **Stop** (Arrêter) qui fonctionne. **Stop** sur la
  réponse ne met fin qu’à la réponse ; les agents en arrière-plan continuent de
  tourner sous leur propre **Stop**.
- <kbd>Ajouté en 0.9.3</kbd> Les questions à choix multiple : le modèle peut marquer une
  question comme à choix multiple, et les cartes de choix ont un interrupteur
  **Select several** (Sélectionner plusieurs). Une carte attend une réponse
  8 heures.
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) comme outil. Pour
  [`preview`](https://github.com/oar-sh/oar/wiki/preview-%28FR%29), on indique à l’agent
  comment appeler l’API d’aperçu du relais.
- Les modes plan et autopilot natifs : *plan* refuse tout ce qui n’est pas en
  lecture seule, *ask* demande avant chacune de ces actions. Voir
  [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29).
- Un compactage en arrière-plan à 80 % de la fenêtre de contexte, et un
  compactage bloquant à 95 %. Voir [Compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29).
- Une surveillance du silence qui fait échouer un turn après 120 s de silence,
  300 s pendant une requête au modèle et 30 minutes pendant un outil. Voir
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).
- **Last SDK worker turn** (Dernier turn du worker SDK) sur la carte Copilot de
  **Check Usage**.

Le worker n’a pas de vue terminal (TUI) ni les commandes slash intégrées de la
Copilot CLI. Sa sortie va dans son `worker-<session>.log`, dans le
[dossier des journaux](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs).

<a id="settings"></a>

## Réglages

**Settings → Providers → Copilot** contient <kbd>Ajouté en 0.9.30</kbd> **Enable GitHub
Copilot** (voir [Activer et désactiver Copilot](#switch)) et la ligne
**GitHub Copilot CLI**, voir [Installer et mettre à jour la CLI depuis les Réglages](#install). Avant
0.9.28, il contenait aussi la liste de choix **Copilot engine** (Moteur
Copilot) et **Save Copilot settings** (Enregistrer les réglages Copilot) ;
voir [Retiré en 0.9.28](#removed).

D’autres réglages qui touchent les sessions Copilot se trouvent ailleurs :

| Réglage | Par défaut | Effet sur Copilot |
|---|---|---|
| [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#timeout) (Réglages → Général → Délai des tâches de fond) | 4 h | Combien de temps les agents en arrière-plan et les shells détachés peuvent à eux seuls garder une session active après sa réponse. Ensuite, ils sont arrêtés. 0 signifie sans limite ; la valeur maximale est de 10 h. |
| [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général → Durée maximale d’un turn) | 60 min | La durée maximale d’un turn avant que le relais ne le remette en file. |

<a id="models"></a>

## Modèles

Le relais lit la liste des modèles dans la runtime de la Copilot CLI installée
quelques secondes après son démarrage. Chaque modèle
affiche les efforts de raisonnement et la fenêtre de contexte que la runtime
annonce. La liste commence par `auto`, puis regroupe les modèles par éditeur
(OpenAI, Anthropic, Google, xAI, Microsoft, Azure OpenAI, Moonshot AI, puis les
autres par ordre alphabétique), la version la plus récente en premier.

Jusqu’à la première découverte, un nouveau relais propose `gpt-5.4`, `gpt-5.4-mini` (le
modèle par défaut), `gpt-5.3-codex`, `claude-sonnet-4.6` et `claude-haiku-4.5`.

<kbd>Ajouté en 0.9.25</kbd> La runtime liste aussi des modèles d’image, `gpt-image-*` et
`dall-e-*`, qu’il ne sait pas faire tourner. Ils sont retirés de la liste de
Copilot, et un chat Copilot démarré sur l’un d’eux, ou basculé vers l’un d’eux,
est refusé avec `"gpt-image-2" makes images: start an OpenAI Image chat
(provider openai) for it.` Les images se créent dans un [chat OpenAI
Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image).

Utilisez [**🤗 Select Models → Copilot**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models) (Sélectionner des modèles → Copilot) dans le menu `︙` d’une conversation pour choisir quels
modèles apparaissent dans la zone de saisie, puis **💾 Save enabled models** (Enregistrer les modèles activés). **Refresh** (Actualiser)
relit la liste. Si la liste paraît ancienne, appuyez sur **Refresh**.

<a id="usage"></a>

## Consommation

- **Sous une réponse**, un turn Copilot indique ce qu’il a consommé : `+N` pour
  les crédits, avec la part de votre forfait mensuel entre parenthèses, et
  `month N% left`. Une étiquette `stale` signifie que les chiffres n’ont pas pu
  être actualisés pour ce turn. Seuls les turns Copilot ont cette ligne ; les
  autres fournisseurs, OpenAI compris, n’utilisent pas de crédits Copilot.
- **Dans l’en-tête**, une ligne de session fait le total de la conversation, par
  exemple `Session: 1.25 AIC used`.
- **Dans Check Usage**, ouvrez [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#copilot) dans le menu `︙` et choisissez
  l’onglet Copilot pour le quota en direct (crédits d’IA ou requêtes premium, chat
  et forfait). Il ajoute **Last SDK worker turn** : les crédits que ce turn a
  réellement dépensés, ses tokens et ses appels au modèle. Ce sont les chiffres
  d’un seul turn, pas un total cumulé, et la section disparaît au bout de sept
  jours.
- <kbd>Ajouté en 0.9.20</kbd> **Tokens.** L’onglet Copilot a aussi les [sections Tokens](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#tokens)
  qu’a chaque onglet : les turns Copilot de ce relais pour aujourd’hui, ce
  mois-ci et depuis le début, et par modèle, avec à part les écritures en cache
  et les lectures en cache. Les turns sur votre propre clé OpenAI forment un
  groupe à part, **Tokens — own OpenAI key** (Tokens, clé OpenAI personnelle).
- <kbd>Ajouté en 0.9.28</kbd> **Graphiques.** Copilot ne communique aucun coût par turn :
  les [graphiques](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#charts) de l’onglet montrent donc
  **Daily tokens** (Tokens quotidiens) et **Where the tokens go** (Où vont les
  tokens), avec une seconde paire pour votre propre clé OpenAI.

La carte Copilot lit votre compte via `gh`. Si vous n’utilisez pas `gh`, définissez
`GH_TOKEN` ou `GITHUB_TOKEN` dans l’environnement du relais.

<a id="import"></a>

## Importer les sessions que vous avez déjà

Au démarrage, le relais importe les sessions Copilot enregistrées sur l’hôte, pour
qu’elles apparaissent dans [votre liste](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#import) avec leur historique. Il les lit via la
runtime Copilot installée. Si la runtime n’est pas disponible, l’import est
signalé comme échoué. Le relais ne devine rien à partir des fichiers.
<kbd>Ajouté en 0.9.30</kbd> Tant que Copilot est désactivé, rien n’est importé.

Supprimer une telle session ne fait que la masquer : la session propre à la
Copilot CLI reste, car le relais ne l’a jamais fait tourner.

<kbd>Ajouté en 0.9.28</kbd> Supprimer une conversation Copilot, OpenAI ou OpenAI Image que
le relais a fait tourner supprime aussi sa session de la Copilot CLI, une fois.
Si cela échoue, la conversation est supprimée quand même, le journal du relais
indique *[delete] Copilot session … was not deleted: …*, et l’état de la
session reste sous `~/.copilot/session-state/`. Rien ne retente l’opération.

<a id="environment"></a>

## Variables d’environnement

Définissez-les dans l’environnement du processus du relais, puis redémarrez le relais.

| Variable | Ce qu’elle fait |
|---|---|
| `COPILOT_SDK_PATH` | Le dossier `copilot-sdk` de la runtime de la Copilot CLI, à la place du plus récent du cache de paquets |
| `COPILOT_PKG_DIR` | Un cache de paquets supplémentaire où chercher la runtime |
| `GH_TOKEN`, `GITHUB_TOKEN` | Un token GitHub pour la carte Copilot de **Check Usage**, à la place de `gh auth token` |

<a id="limits"></a>

## Limites

- Il n’y a pas de terminal auquel se rattacher.
- Le relais accorde à un turn 2 minutes de silence quand rien ne tourne,
  5 minutes pendant une requête au modèle et 30 minutes pendant qu’un outil
  tourne, avant de faire échouer le turn. Un turn qui attend une carte de
  question n’est jamais considéré comme bloqué. Les fenêtres sont décrites dans
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).
- Une conversation OpenAI sur votre propre clé tourne sur le même worker, mais
  dépense votre clé : ses turns n’ont donc pas de ligne de consommation Copilot.

<a id="removed"></a>

## Retiré en 0.9.28

- **Le moteur d’extension** et la liste de choix **Copilot engine** avec
  **Save Copilot settings**. Copilot ne tourne plus que sur le worker décrit
  ci-dessus. Un relais réglé sur Extension tourne dessus et le signale une fois
  dans son journal au démarrage. Une session de la Copilot CLI de l’ancien
  moteur qui tourne encore après la mise à jour ne reçoit plus aucun turn ; elle
  est arrêtée quand sa conversation reçoit son turn suivant. Une page chargée
  avant la mise à jour affiche encore la liste de choix jusqu’à son
  rechargement, et la modifier affiche *Failed to update Copilot settings*.
- **Le repli sur le moteur d’extension** quand le SDK est introuvable. Un tel
  relais n’a pas de Copilot tant que la CLI n’est pas installée et lancée une
  fois.
- **`oar copilot`**, la session de terminal Copilot avec le relais attaché.
  Démarrez le relais avec `oar start` ou le service ; voir
  [`oar copilot`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#copilot).
- **La vue terminal d’une session Copilot** et **🖥️ Inspect tmux console**
  (Inspecter la console tmux) ; voir [La console tmux](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#tmux).
- **Les commandes slash de la Copilot CLI** dans la zone de saisie, et la
  possibilité de rattacher à une conversation une session de la Copilot CLI
  lancée par vous.

<a id="troubleshooting"></a>

## Si ça ne marche pas

| Ce qui se passe | Pourquoi, et que faire |
|---|---|
| Un chat Copilot, OpenAI ou OpenAI Image échoue avec *Copilot SDK not found* | Le relais n’a trouvé aucune runtime de la Copilot CLI dans les dossiers que liste le message. **Install** ou **Update** dans [**Settings → Providers → Copilot**](#install), qui lance aussi la CLI une fois, ou installez-la avec npm et lancez `copilot --version`. Renvoyez ensuite le message ; aucun redémarrage du relais n’est nécessaire. |
| <kbd>Ajouté en 0.9.33</kbd> Un turn échoue avec *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* | La Copilot CLI sur l’hôte du relais est plus ancienne que 1.0.113. Mettez-la à jour ([**Update**](#install) dans les Réglages, ou `copilot update`), puis renvoyez le message. Voir [Ce qu’il vous faut](#needs). |
| Les chats échouent juste après une mise à jour de la Copilot CLI | Le SDK fait tourner la runtime de la CLI sur le Node.js du relais. Vérifiez qu’il est aussi récent que l’exige cette version de la CLI. |
| **Install** échoue avec *did not check the download against its checksum file* ou *neither sha256sum nor shasum is installed* | Le relais n’installe qu’un téléchargement vérifié par le script. Installez `sha256sum` (coreutils) ou `shasum` sur l’hôte du relais, ou réessayez quand GitHub répond. Un `copilot` antérieur reste tel quel. |
| La réponse indique que la runtime Copilot n’a pas pu s’authentifier | Lancez `copilot` sur l’hôte du relais, connectez-vous, puis renvoyez le message. |
| La réponse indique que GitHub Copilot n’a plus de crédits d’IA pour cette fenêtre de facturation | Le forfait est épuisé. Ouvrez **Check Usage** pour voir l’heure de réinitialisation et réessayez après, ou passez la conversation sur un autre fournisseur. Le relais ne réessaie pas dans ce cas. |
| <kbd>Ajouté en 0.9.30</kbd> Un chat Copilot indique *Copilot is switched off on this relay* (Copilot est désactivé sur ce relais) | L’interrupteur de Copilot est désactivé. Activez-le dans [**Settings → Providers → Copilot**](#switch) et renvoyez le message. Sur un nouveau relais, Copilot démarre désactivé quand la CLI n’était pas installée, ou n’avait jamais été lancée, au premier démarrage. |
| <kbd>Ajouté en 0.9.30</kbd> Copilot manque dans **New Chat** | Copilot est désactivé ; voir [Activer et désactiver Copilot](#switch). |
| `oar copilot` indique que la commande a été retirée | Copilot tourne dans la page web du relais. Démarrez le relais avec `oar start`. |
| La liste des modèles est ancienne ou fausse | **🤗 Select Models → Refresh** (Sélectionner des modèles → Actualiser). |
| Pas de ligne de consommation sous une réponse | Seuls les turns Copilot l’enregistrent. |

Les sessions d’agent, les modes du relais et les autres comportements qui ne
dépendent pas du fournisseur fonctionnent comme décrit dans les pages sur les
[sessions](https://github.com/oar-sh/oar/wiki/Sessions-%28FR%29) et sur les [agents qui travaillent ensemble](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/providers/github-copilot/">oar.sh/fr/docs/providers/github-copilot/</a>. Les modifications faites ici sont écrasées.</sub>
