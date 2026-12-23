<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Claude) · [Deutsch](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Le fournisseur Claude fait tourner l’agent Claude Code d’Anthropic sur la
machine du relais, via le Claude Agent SDK. OAR démarre un processus worker par
conversation. Il n’y a pas de clé d’API à saisir : Claude utilise la connexion
Claude de la machine du relais, et vous pouvez changer cette connexion depuis le
navigateur.

[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29) fait tourner Claude Code dans un bac à sable chez
Anthropic plutôt que sur votre machine. C’est un fournisseur distinct, avec sa
propre mise en place. <kbd>Ajouté en 0.9.18</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) fait tourner les mêmes
chats Claude sur une clé d’API de la Claude Console plutôt que sur votre abonnement, et un
chat Claude peut passer de l’un à l’autre.

<a id="need"></a>

## Ce qu’il vous faut

- Une connexion Claude sur la machine où tourne le relais. Le relais n’enregistre
  aucune clé Claude ; la CLI Claude garde la connexion, et OAR ne fait que la
  piloter. Vous pouvez vous connecter depuis le navigateur (voir [Le compte Claude](#account))
  ou en lançant `claude` une fois sur la machine.
- La CLI Claude Code (`claude`) sur cette machine, pour la connexion depuis le
  navigateur et la ligne du compte. Les turns Claude n’en ont pas besoin : ils
  tournent sur le build de Claude Code fourni avec l’Agent SDK. OAR peut installer
  la CLI pour vous, et dès lors les nouvelles sessions utilisent cette copie.
- <kbd>Ajouté en 0.9.24</kbd> Le Claude Agent SDK, que le relais télécharge depuis npm une
  fois par version d’OAR ; voir [Le Claude Agent SDK](#agent-sdk).

<a id="cli"></a>

### La ligne de la CLI Claude Code

En haut de [**Settings → Providers → Claude**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#claude) (Réglages → Fournisseurs → Claude), une ligne **Claude Code CLI**
indique si la CLI est installée, sa version, son emplacement et si elle est à
jour. Ses boutons dépendent de l’état :

| Bouton | Quand | Ce qu’il fait |
|---|---|---|
| **Install** (Installer) | Aucune CLI trouvée | Vous demande de confirmer, en nommant la commande et le dossier où elle écrit, puis lance l’installateur d’Anthropic lui-même avec l’utilisateur du relais. Sous Linux et macOS, c’est `curl -fsSL https://claude.ai/install.sh \| bash` ; sous Windows, `irm https://claude.ai/install.ps1 \| iex`. |
| **Update** (Mettre à jour) | CLI trouvée | Lance `claude update`. |
| **Switch to native installer** (Passer à l’installateur natif) | La CLI a été installée avec npm dans un dossier où l’utilisateur du relais ne peut pas écrire | Lance `claude install`. La copie npm reste où elle est ; le build natif passe en priorité dans le `PATH`. |
| **Cancel** (Annuler) / **Dismiss** (Ignorer) | Pendant une installation / une fois qu’elle est finie | Arrête l’exécution / efface le résultat. |

La sortie de l’installation s’affiche en continu dans le panneau sous
**Install log** (Journal d’installation). Elle survit à la fermeture des réglages
et peut être suivie depuis un autre appareil. Une seule installation tourne à la
fois sur le relais. Rien de ce que vous tapez n’atteint un shell : les commandes
sont figées dans le relais.

OAR cherche `claude` dans le `PATH` du relais, puis dans `~/.local/bin` et
`/usr/local/bin`. Après une installation ou une mise à jour, il utilise
aussitôt le nouveau binaire et s’en souvient d’un redémarrage à l’autre : vous
n’avez donc pas à redémarrer le relais. Les sessions déjà en cours gardent le
binaire avec lequel elles ont démarré.

<a id="agent-sdk"></a>

### Le Claude Agent SDK <kbd>Ajouté en 0.9.24</kbd>

Le SDK n’est pas dans le paquet d’OAR. Le relais le télécharge, environ
360–370 Mo (345–350 Mo sous macOS arm64), quand vous vous connectez ou activez
Claude, au premier chat Claude, et à un démarrage du relais tant que Claude est
utilisé. Un premier chat s’ouvre tout de suite, affiche `⏳ Installing the Claude Agent SDK on the relay host, once for this version.`
et tourne une fois le téléchargement terminé. La ligne **Claude Agent SDK**
sous la ligne de la CLI affiche son état, avec **Install**, **Cancel**,
**Retry** (Réessayer) ou **Reinstall** (Réinstaller) ; les chats Claude API et
DeepSeek utilisent le même SDK. Sous Android avec Termux, sur ARM 32 bits et
sous FreeBSD, il n’y a pas de build, et les chats Claude ne sont pas
disponibles. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks).

<a id="setup"></a>

## L’activer

Claude est désactivé par défaut. Ouvrez **Settings → Providers → Claude**. Sous
**Claude SDK** :

| Contrôle | Par défaut | Ce qu’il fait |
|---|---|---|
| **Enable Claude for New Chat model selection** (Activer Claude dans le choix du modèle des nouveaux chats) | Désactivé | Fait de Claude un choix dans **New Chat** (Nouveau chat) et lance la découverte des modèles. Prend effet dès que vous l’activez, sans **Save Claude settings** (Enregistrer les réglages Claude). |
| **Commit attribution** (Attribution des commits) | **OAR** | Ce qu’indiquent les commits et les pull requests. Voir [Attribution des commits](#attribution). Nécessite aussi **Save Claude settings**. |

<kbd>Ajouté en 0.9.43</kbd> Il n’y a plus de **Claude model ID** (ID de modèle Claude) : un
chat démarre sur le modèle qu’il nomme. Avant 0.9.43, il fixait le modèle par
défaut, `claude-sonnet-5`.

Une ligne sous les contrôles indique dans quel état se trouve Claude. Désactiver
Claude le retire de **New Chat**. <kbd>Ajouté en 0.9.30</kbd> Cela ne déplace aucune
conversation : une conversation qui n’a pas encore envoyé de message garde
elle aussi Claude. Avant 0.9.30, celles-ci passaient sur Copilot.

<a id="models"></a>

### Modèles

Activer Claude découvre les modèles que propose l’Agent SDK et ajoute leurs
ID `claude-*` aux sélecteurs. Utilisez [**Select Models → Claude SDK**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models) (Sélectionner des modèles → Claude SDK) pour choisir
lesquels apparaissent dans la zone de saisie. Avant 0.9.43, le modèle par
défaut restait toujours activé.

Les variantes à long contexte comme `claude-opus-5[1m]` n’apparaissent pas comme
des modèles distincts. Elles figurent comme une entrée 1M dans le [champ **Context window**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#context-size) (Fenêtre de contexte) du
modèle de base, dans **New Chat** et dans les réglages de la zone de saisie.

> [!NOTE]
> **Un nouveau modèle arrive avec une mise à jour d’OAR**
>
> La découverte interroge le build de Claude Code fourni avec l’Agent SDK : un
> simple `claude update` ne fait donc pas apparaître un nouveau modèle Claude. Il
> arrive avec une mise à jour d’OAR.

<kbd>Ajouté en 0.9.46</kbd> OAR fixe Claude Agent SDK 0.3.354, avec Claude Code 2.1.354.
La découverte trouve Claude Opus 5.6 et Claude Sonnet 5.6, avec les niveaux
d’effort que Claude Code annonce pour eux ; les modèles 5.5 restent. Elle a
lieu au démarrage, lors de la vérification en arrière-plan et quand vous
appuyez sur **Refresh** (Actualiser) dans **🤗 Select Models**.

<a id="account"></a>

## Le compte Claude

Sous la ligne de la CLI, la ligne du compte nomme le compte connecté et son
forfait, par exemple `Account: dev@example.com · Max plan`, ou `Not logged in`.

<a id="relogin"></a>

### Relogin (Se reconnecter)

1. Appuyez sur **Relogin**. Le relais lance la connexion de la CLI Claude sur sa machine.
2. Un lien **Open the Claude login page** (Ouvrir la page de connexion Claude)
   apparaît, avec un bouton **Copy link** (Copier le lien). Ouvrez le lien sur
   n’importe quel appareil et donnez l’autorisation sur claude.ai.
3. Claude.ai affiche un code. Collez-le dans le champ **Paste the code from
   claude.ai** (Collez le code de claude.ai) et appuyez sur **Submit code**
   (Valider le code) (ou Enter).
4. Le panneau indique `Logged in as …`. Une nouvelle découverte des modèles est
   lancée : vous n’avez donc pas à redémarrer le relais.

**Cancel** abandonne la connexion. Une connexion que personne ne termine prend
fin au bout de 10 minutes. Une seule connexion tourne à la fois sur un relais.
Elle est poussée vers chaque navigateur ouvert : vous pouvez donc la commencer
sur un appareil et la terminer sur un autre, et fermer les réglages ne la fait
pas perdre.

Le relais ne détient aucun secret Claude. La CLI écrit la nouvelle connexion
dans le dossier de configuration Claude de la machine du relais (`~/.claude`, ou
le dossier indiqué dans `CLAUDE_CONFIG_DIR`).

<a id="logout"></a>

### Logout (Se déconnecter)

**Logout** ouvre **Log out of Claude** (Se déconnecter de Claude), qui nomme le
compte et indique combien de workers Claude tournent. Confirmez avec
**Log out**. Les nouveaux turns Claude échouent alors jusqu’à
ce que vous vous reconnectiez.

<a id="running"></a>

### Sessions en cours

Les sessions Claude en cours gardent l’ancien compte jusqu’à ce que leur
processus worker se termine. Les nouvelles sessions utilisent le nouveau compte.

<a id="attribution"></a>

## Attribution des commits

Claude Code ajoute normalement sa propre ligne `Co-Authored-By: Claude …` aux
commits que fait un agent, et une ligne au corps des pull requests. OAR vous
laisse choisir :

| Choix | Commits | Pull requests |
|---|---|---|
| **OAR** (par défaut) | Se terminent par `Co-authored-by: Open Agent Relay (<model>) <no-reply@oar.sh>`, avec le nom du modèle entre les parenthèses, par exemple `Claude Fable 5.1`. | Se terminent par `🤖 Generated with [Open Agent Relay](https://oar.sh)`. |
| **Vanilla** (D’origine) | Les lignes propres à Claude Code. | La ligne propre à Claude Code. |
| **Off** (Désactivé) | Aucune ligne d’attribution. | Aucune ligne d’attribution. |

OAR et Off gardent aussi le lien vers la session hors du texte des commits et
des pull requests.

Réglez le choix pour tout le relais dans **Settings → Providers → Claude →
Commit attribution** (Réglages → Fournisseurs → Claude → Attribution des commits).
Sous la liste de choix, une ligne d’exemple montre ce que diront les commits.

<a id="folder"></a>

### Par dossier

Le [bouton de contexte **🧠**](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) d’une conversation Claude affiche **Commit attribution**
pour le dossier de la conversation, avec une liste de choix : **Inherit (provider: …)** (Hériter, fournisseur : …),
**OAR**, **Vanilla** ou **Off**. Un choix fait ici vaut pour toutes les sessions
Claude de ce dossier. **Inherit** revient au réglage de tout le relais.

Une modification atteint une session en cours avec son message suivant. Passer à
vanilla redémarre la CLI de la session entre deux turns. Les conversations Claude
Cloud suivent elles aussi le réglage de tout le relais. <kbd>Ajouté en 0.9.18</kbd> Les chats [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#shared)
sont des sessions Claude et suivent le choix du dossier comme les autres.
<kbd>Ajouté en 0.9.17</kbd> Les conversations [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#attribution)
du dossier suivent le choix du dossier, **Vanilla** y valant
**OAR** ; leur réglage pour tout le relais se trouve dans le sous-onglet **DeepSeek**. Les autres
fournisseurs ne sont pas concernés.

<a id="background-limit"></a>

## Limite des commandes de fond <kbd>Ajouté en 0.9.12</kbd>

**Settings → Providers → Claude → Claude background command limit** (Réglages → Fournisseurs → Claude → Limite des commandes de fond Claude)
fixe combien de temps une commande que Claude lance en arrière-plan peut durer
avant que Claude Code ne l’arrête, quand Claude ne donne pas à la commande son
propre délai. Le curseur va de 30 minutes à 8 heures par pas de 30 minutes ; la
valeur par défaut est de 2 heures. **Save Claude settings** l’enregistre. Claude
peut toujours demander jusqu’à 8 heures pour une seule commande.

- Une commande que Claude lance au premier plan passe en arrière-plan au bout de
  2 minutes : le turn continue pendant qu’elle tourne, et elle s’affiche dans le
  [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) avec sa console.
- Les commandes qui commencent par `sleep`, et les commandes des subagents,
  restent au premier plan et peuvent alors retenir le turn jusqu’à la limite.
- Claude est informé de la limite, et on lui demande d’écrire la sortie complète
  d’une longue commande dans un fichier journal plutôt que de la rediriger vers
  `tail` ou `head`, et de lancer détachée avec `nohup` une exécution qui doit
  survivre à un redémarrage de la session.
- La CLI lit la limite à son démarrage : une modification s’applique aux sessions
  Claude démarrées après l’enregistrement ; une session en cours garde sa limite
  jusqu’à son redémarrage. Les chats Claude Cloud ne sont pas concernés ; <kbd>Ajouté en 0.9.17</kbd>
  les chats [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session) et <kbd>Ajouté en 0.9.18</kbd>
  [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#shared), qui font eux aussi tourner
  Claude Code, utilisent la même limite.

OAR transmet la limite à Claude Code sous la forme `BASH_DEFAULT_TIMEOUT_MS`, avec
`BASH_MAX_TIMEOUT_MS` à 8 heures et `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`
à 2 minutes. Ces trois variables sont définies pour chaque session Claude que
démarre OAR : les mêmes variables dans l’environnement du relais n’ont donc
aucun effet.

<a id="thinking"></a>

## Effort de raisonnement et thinking

<a id="effort"></a>

### Effort de raisonnement

L’[effort de raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#effort) se règle par message : vous pouvez le changer entre deux turns.
Le champ **Effort** propose `none` et les niveaux que le modèle annonce (`low`, `medium`, `high`,
`xhigh`, `max`). **Ultracode** apparaît sur les modèles qui prennent en charge
`xhigh`. Il signifie un effort `xhigh` associé à une orchestration de workflows
multi-agents, et consomme beaucoup plus de tokens.

<a id="context"></a>

### Fenêtre de contexte

Pour les modèles qui ont une variante 1M, le champ **Context window**
propose la fenêtre par défaut du modèle (affichée `—`, car le catalogue du SDK
ne donne aucun chiffre) et `1M`. Un modèle qui n’existe qu’en variante 1M ne
propose que celle-ci.

<a id="thinking-control"></a>

### Thinking

Le bouton de contexte **🧠** contient aussi deux contrôles propres à Claude,
réglés par conversation :

| Contrôle | Choix | Par défaut |
|---|---|---|
| **Thinking** (Raisonnement) | **On** (Activé), **Off** | Activé |
| **Thinking text** (Texte du raisonnement) | **Summarized** (Résumé), **Hidden** (Masqué) | Résumé |

Activer le thinking, et changer le texte, s’appliquent au message suivant.
Désactiver le thinking s’applique à la session CLI suivante. **Hidden** ne fait
que masquer le texte ; le modèle raisonne toujours et les tokens comptent
toujours. **Off** est le contrôle qui économise des tokens.

<a id="features"></a>

## Ce qui marche particulièrement bien sur Claude

- **Pilotage.** Un message que vous envoyez pendant un turn en cours entre dans
  ce turn ; le bouton d’envoi affiche **Steer** (Piloter). Voir
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29) et
  [Pendant qu’un turn tourne](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#sending).
- **Modes.** *plan* utilise le mode plan propre au SDK et se termine par un
  tableau **Plan ready** (Plan prêt) issu de l’outil de plan de Claude. Voir [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#claude).
- **Cartes de question.** Le `AskUserQuestion` de Claude devient une carte,
  choix multiple compris. Voir [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29).
- **Safety check.** <kbd>Ajouté en 0.9.22</kbd> OAR autorise les appels d’outil de Claude,
  sauf un appel que Claude Code marque comme réservé à une personne, comme un
  `rm -rf` du dossier de travail. Celui-là attend sur une carte
  **Safety check** (Vérification de sécurité) avec **Allow once** (Autoriser une
  fois) et **Deny** (Refuser), à laquelle vous seul pouvez répondre. Voir
  [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check).
- **Tâches de fond et subagents.** Les commandes passées en arrière-plan, les
  subagents, les moniteurs et les workflows survivent à la réponse qui les a
  lancés et s’affichent dans le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) de la zone de saisie. Le titre d’un subagent ouvre son [enregistrement complet](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29#viewer). Seul un
  subagent passé en arrière-plan peut être arrêté à lui seul ; celui qui tourne
  dans le turn en cours s’arrête avec le turn. [**Settings → General → Background task
  timeout**](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#timeout) (Réglages → Général → Délai des tâches de fond) (4 h par défaut) limite combien de temps les seules tâches de fond gardent une session
  active.
- **Ventilation exacte du contexte.** Le bouton **🧠** affiche les catégories que
  le SDK communique.
- **Compactage automatique.** Claude compacte de lui-même une longue session. La
  modale **🧠** a un curseur **Auto-compact window** (Fenêtre de compactage auto) : **Auto**, 100k, 150k,
  200k, 300k, 500k ou 1M. Voir
  [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#window).
- **Pause à la limite d’utilisation.** Un turn qui atteint la limite d’utilisation
  de l’abonnement est mis en pause et reprend après la réinitialisation. Voir
  [Quand une limite d’utilisation est atteinte](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29).
- **Continuité de session.** L’id de session du SDK est enregistré : une
  conversation reprend donc après le redémarrage de son worker.
- **Pièces jointes.** Les images jusqu’à 5 Mo sont envoyées directement dans le
  message. Les images plus grandes et les autres fichiers sont transmis sous forme
  de chemins, que Claude lit.

Les turns Claude n’ont pas de ligne de consommation sous la réponse. Les limites
du forfait Claude se trouvent dans [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#claude) (Vérifier la consommation).

<a id="session"></a>

## Où vit la session

Dans l’[explorateur de fichiers](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#drives), le bouton **Session root** (Racine de la session) (🕵️) ouvre le
dossier propre à la session dans la zone de projets de l’Agent SDK, dans
`~/.claude/projects` (ou dans `CLAUDE_CONFIG_DIR`). Le fil de la conversation est
le fichier `.jsonl` à côté de ce dossier. Le dossier n’est créé que lorsque la
session a des fichiers de subagents ou de résultats d’outils : il peut donc être
vide pour une conversation récente. Supprimer une conversation supprime son fil.

<a id="environment"></a>

## Variables d’environnement

Définissez-les dans l’environnement dans lequel démarre le relais.

| Variable | Ce qu’elle fait |
|---|---|
| `CLAUDE_CONFIG_DIR` | Le dossier de configuration Claude à utiliser à la place de `~/.claude` : la connexion, et l’endroit où sont cherchés les dossiers de session. |
| `CLAUDE_CODE_EXECUTABLE` | Le binaire Claude Code qu’utilisent les workers à la place du build fourni avec l’Agent SDK. Une installation ou une mise à jour depuis le panneau la définit pour vous. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Remplace la fenêtre de compactage auto. La ligne sous le curseur la nomme alors comme source. Lue par Claude Code lui-même ; là où les sessions tournent sous tmux, la définir pour le relais ne l’y fait pas parvenir (voir [quelles variables atteignent les agents](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#workers)). |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | <kbd>Ajouté en 0.9.12</kbd> Pas lues dans l’environnement du relais : OAR les définit pour chaque session Claude à partir de la [limite des commandes de fond](#background-limit). |
| `CLAUDE_CODE_OAUTH_TOKEN` | Un token de connexion à la place du fichier de connexion de la CLI, pour [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29) et pour les chats Claude locaux, dont la CLI le préfère au fichier de connexion. <kbd>Ajouté en 0.9.17</kbd> Seuls les workers Claude et Claude Cloud le reçoivent, sous tmux via un fichier que seul l’utilisateur du relais peut lire ; les workers des autres fournisseurs, y compris ceux de DeepSeek, ne le reçoivent jamais. |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` | <kbd>Ajouté en 0.9.17</kbd> Pas transmises aux workers. Un chat Claude tourne sur la connexion Claude, jamais sur une clé présente dans l’environnement du relais ; avant 0.9.17, Claude Code préférait une telle clé à la connexion. Un chat Claude API tourne sur la clé enregistrée dans **Settings → Providers → Claude API** (Réglages → Fournisseurs → Claude API), jamais sur celles-ci. |

<kbd>Ajouté en 0.9.18</kbd> **Un chat sur abonnement ne tourne jamais sur une clé d’API.** Claude Code
préfère une clé d’API à votre connexion Claude quand l’un de ses propres réglages
lui en fournit une : `env.ANTHROPIC_API_KEY` dans `~/.claude/settings.json` ou dans
le `.claude/settings*.json` du dossier du chat, un `apiKeyHelper`, ou une connexion
Console. Un tel chat tournait auparavant sur cette clé et la facturait à son
propriétaire. Désormais, le turn s’arrête au démarrage de Claude Code, avec une
note qui nomme la source et le réglage à retirer, et le code
`relay.subscription-key-source`. Claude Code envoie sa première requête au modèle
un instant après ce démarrage : au plus une requête au modèle peut donc partir
sur la clé avant l’arrêt. Pour faire tourner un chat sur une clé d’API, utilisez [Claude
API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) et son sélecteur de facturation.

<a id="troubleshooting"></a>

## Dépannage

| Problème | Que faire |
|---|---|
| Claude n’apparaît pas dans **New Chat** | Activez **Enable Claude for New Chat model selection** dans **Settings → Providers → Claude**. |
| La ligne de la CLI indique **Not installed** (Non installé), ou la ligne du compte ne parvient pas à lire le compte | La connexion depuis le navigateur et la ligne du compte ont besoin de `claude` sur la machine du relais. Appuyez sur **Install**, ou installez-la vous-même et rouvrez les réglages. |
| `Not logged in`, ou une réponse indique que Claude ne peut pas s’authentifier | Appuyez sur **Claude settings** (Réglages Claude) sous la réponse en échec, puis sur **Relogin** (ou lancez `claude` sur la machine). Puis renvoyez le message. |
| La connexion a expiré | Comme ci-dessus. Une session en cours garde son ancien token jusqu’à ce que son worker se termine ; renvoyez le message après vous être reconnecté. |
| La réponse évoque la facturation, l’abonnement ou l’organisation | Vérifiez le compte que nomme le panneau : son abonnement, son moyen de paiement, et si l’organisation autorise Claude Code. **Relogin** connecte un autre compte. |
| Un turn s’est mis en pause à une limite d’utilisation | Attendez la réinitialisation, ou utilisez **Resume now** (Reprendre maintenant) ou **Cancel** sur la bannière. Voir [Quand une limite d’utilisation est atteinte](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29). |
| Un nouveau modèle n’est pas dans la liste **Model** (Modèle) | Les modèles viennent du build de Claude Code fourni avec le SDK ; ils arrivent avec une mise à jour d’OAR, pas avec `claude update`. |
| Un chat attend avec `Installing the Claude Agent SDK`, ou la ligne **Claude Agent SDK** indique *Install failed* (Échec de l’installation) ou *Not available on this platform* (Non disponible sur cette plateforme) | <kbd>Ajouté en 0.9.24</kbd> Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#agent-sdks) dans Dépannage. |
| <kbd>Ajouté en 0.9.18</kbd> `Claude Code took an API key for this subscription turn (source "…"), so the turn was stopped` (`relay.subscription-key-source`) | Retirez `ANTHROPIC_API_KEY` de l’`env` des réglages de Claude Code (`~/.claude/settings.json`, ou le `.claude/settings*.json` du dossier), retirez un `apiKeyHelper`, ou déconnectez la connexion Console, puis renvoyez le message. Pour faire tourner le chat sur la clé enregistrée dans Settings, [passez-le sur la clé d’API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing). |
| **Relogin** échoue sous Windows | Le flux de connexion est conçu pour Linux et macOS ; sous Windows, il fonctionne au mieux. Lancez plutôt `claude` dans un terminal. |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/providers/claude/">oar.sh/fr/docs/providers/claude/</a>. Les modifications faites ici sont écrasées.</sub>
