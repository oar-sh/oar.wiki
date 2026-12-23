<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) · [Deutsch](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un fournisseur est l’agent derrière une conversation. OAR en fait tourner huit : GitHub
Copilot, OpenAI avec votre propre clé (avec OpenAI Image), Claude, Claude API,
Claude Cloud, Cursor, Grok et DeepSeek. Ils partagent le même chat, la même queue, le même historique et le même explorateur de fichiers. Ce qui
diffère, c’est l’endroit où tourne l’agent, ce qu’il vous demande et les
fonctionnalités qu’il prend en charge. Cette page met les fournisseurs côte à côte.

<a id="providers"></a>

## Les fournisseurs

**GitHub Copilot.** <kbd>Ajouté en 0.9.30</kbd> Activé et désactivé comme les autres : un
relais déjà utilisé le garde activé, et un nouveau relais ne démarre avec lui
activé que si la Copilot CLI est installée et a été lancée une fois. L’agent
tourne sur la
machine du relais, dans un worker sans interface par conversation, sur le SDK
fourni avec la Copilot CLI, et y utilise la connexion de la CLI. <kbd>Ajouté en 0.9.28</kbd>
Le sous-onglet **Copilot** peut installer et mettre à jour la CLI. Avant 0.9.28,
Copilot pouvait aussi tourner sur un moteur d’extension, choisi dans ce
sous-onglet ; il a été retiré. Voir
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29).

**OpenAI (BYOK).** L’agent Copilot dirigé vers un endpoint compatible OpenAI
avec votre propre clé d’API. Il lui faut la clé, et il
accepte une URL de base facultative, le tout dans le sous-onglet **OpenAI**. Il
tourne sur le worker Copilot : la Copilot CLI doit donc être installée sur la
machine du relais et lancée une fois. Voir [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29).

**OpenAI Image (BYOK).** Un chat dont les réponses sont des images. Aucun agent
ne tourne : le relais appelle lui-même l’API OpenAI Images, avec la même clé. Son
worker est lui aussi celui de Copilot : il a donc également besoin de la
Copilot CLI installée. Sous une image générée, [**Edit this
image**](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-edit) (Modifier cette image) la retravaille.

**Claude.** Le Claude Agent SDK, dans un worker par conversation sur la machine
du relais. Il utilise la connexion Claude de cette machine, que vous pouvez
changer dans le sous-onglet **Claude** : il n’y a donc pas de clé à saisir.
Activez-le avec **Enable Claude for New Chat model selection** (Activer Claude
dans le choix du modèle des nouveaux chats). Voir [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29).

**[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29)** <kbd>Ajouté en 0.9.18</kbd>**.** Le même
agent Claude, facturé sur une clé d’API de la Claude Console plutôt que sur votre abonnement.
Collez la clé dans le sous-onglet **Claude API**. Un chat Claude peut passer de
l’abonnement à la clé entre deux turns, et un plafond mensuel facultatif arrête
les dépenses sur la clé.

**Claude Cloud** <kbd>Ajouté en 0.9.7</kbd>**.** Expérimental et désactivé par défaut. Claude Code
tourne dans un bac à sable chez Anthropic, sur son propre clone d’un dépôt GitHub, et
les résultats reviennent sous forme de branches. Rien de votre machine ne lui est visible. Il
lui faut la connexion Claude de la machine du relais (un compte claude.ai) avec GitHub
connecté, et il est facturé sur ce compte. Activez-le avec **Enable Claude
Cloud for New Chat** (Activer Claude Cloud dans Nouveau chat). Voir [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29).

**[Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29).** Le Cursor Agent SDK, dans un worker par conversation sur la machine
du relais. Il lui faut votre clé d’API Cursor, collée dans le sous-onglet **Cursor**, et
**Enable Cursor for New Chat model selection** (Activer Cursor dans le choix du
modèle des nouveaux chats).

**[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29).** La Grok CLI, pilotée sur la machine du relais avec le compte sur lequel la CLI
est connectée. Vous pouvez vous connecter et vous déconnecter depuis le
sous-onglet **Grok**, ou <kbd>Ajouté en 0.9.41</kbd> y enregistrer une clé d’API xAI. Activez-le avec **Enable Grok for New Chat model
selection** (Activer Grok dans le choix du modèle des nouveaux chats).

**[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29)** <kbd>Ajouté en 0.9.17</kbd>**.** Claude Code sur la
machine du relais, dirigé vers l’API compatible Anthropic de DeepSeek avec votre
clé d’API DeepSeek : il a donc les fonctionnalités Claude ci-dessous. Il ne lui
faut ni connexion Claude ni CLI à lui : collez la clé dans le sous-onglet
**DeepSeek**. Les turns sont facturés sur le compte DeepSeek.

<a id="sdk-contacts"></a>

## Ce que contactent les SDK d’agent

OAR lui-même n’envoie rien nulle part, à part la vérification des mises à jour,
désactivée tant que vous ne l’activez pas ; voir
[Ce qui quitte votre machine](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29#leaves). Les trois
SDK d’agent qu’OAR fait tourner, et les CLI fournies avec eux, parlent à leurs
propres services depuis la machine du relais dès qu’un de leurs chats tourne :

- **Copilot** (la Copilot CLI et le SDK fourni avec elle) : le service
  Copilot de GitHub, avec la connexion de la Copilot CLI sur la machine du
  relais. Les chats OpenAI (BYOK) font tourner la même runtime contre
  l’endpoint compatible OpenAI que vous configurez.
- **Claude, Claude API et DeepSeek** (`@anthropic-ai/claude-agent-sdk`, qui
  apporte Claude Code) : l’API d’Anthropic, avec la connexion Claude de la
  machine ou avec la clé d’API Claude API ; les chats DeepSeek passent plutôt
  par l’endpoint de DeepSeek. Dans les chats Claude et Claude API,
  Claude Code fait aussi ses propres appels à Anthropic, pour les vérifications
  de mises à jour, la télémétrie et les rapports d’erreur, comme partout. Un chat
  DeepSeek les désactive ; voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29).
- **Cursor** (`@cursor/sdk`) : le backend de Cursor, `api2.cursor.sh`, avec
  votre clé d’API Cursor. L’agent tourne là-bas, et ses outils tournent sur la
  machine du relais à travers le SDK. Le SDK embarque le client JavaScript de
  Statsig, une dépendance dont il fixe la version, pour lire des feature flags.
  Dans la version qu’OAR fournit, ce client démarre avec sa journalisation
  d’événements désactivée et son propre trafic réseau bloqué, et prend ses flags
  depuis le backend de Cursor. Les scanners de paquets le signalent malgré tout
  comme de la télémétrie. Aucun réglage ne permet de l’écarter, sauf à ne pas
  utiliser Cursor.

<kbd>Ajouté en 0.9.24</kbd> Aucun d’eux n’est dans le paquet d’OAR. La Copilot CLI est à
installer vous-même, et le relais ne télécharge depuis npm les SDK Claude et
Cursor que pour un fournisseur que vous configurez ou utilisez ; voir
[SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks).

<a id="switching-on"></a>

## Activer les fournisseurs

Ouvrez [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#providers). L’onglet a un sous-onglet par fournisseur, dans cet
ordre : **Copilot**, **OpenAI**, **Claude**, **Claude API**, **Claude Cloud**,
**Grok**, **Cursor**, **DeepSeek**. Chacun contient les réglages de ce fournisseur, sa connexion et l’interrupteur qui
le propose dans **New Chat** (Nouveau chat). OpenAI et OpenAI Image partagent le sous-onglet **OpenAI**.

Chaque conversation utilise un seul fournisseur. Vous le choisissez quand vous
démarrez la conversation, et il lui reste attaché après le premier message. Le
libellé de la zone de saisie affiche **🔒**, ses réglages indiquent de quel
fournisseur il s’agit et ne proposent que les modèles de ce fournisseur. Pour utiliser un autre fournisseur, démarrez une autre
conversation. <kbd>Ajouté en 0.9.18</kbd> La seule exception : un chat Claude peut [passer de
l’abonnement à la clé Claude API et inversement](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing) et garder sa session. Voir
[Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider).

<kbd>Ajouté en 0.9.30</kbd> Désactiver un fournisseur, ou retirer sa clé, ne fait passer
aucune conversation sur un autre fournisseur. Désactiver
un fournisseur le retire de **New Chat** ; retirer une clé fait de même. Une
conversation qui n’a pas encore envoyé de message garde son fournisseur, et
son premier message se passe alors comme dans un chat déjà démarré de ce
fournisseur. Voir
[Un fournisseur désactivé](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#switched-off).
Avant 0.9.30, ces conversations passaient sur Copilot.

<a id="matrix"></a>

## Ce que chaque fournisseur sait faire

OpenAI (BYOK) est l’agent Copilot : il a donc la colonne Copilot. OpenAI Image
n’est pas dans le tableau : voir la section après les notes.

Claude API est l’agent Claude sur une autre facture : il a donc la colonne
Claude, avec deux différences : pas de pause à la limite d’utilisation, et sa
propre carte dans Check Usage (Vérifier la consommation).

| | Copilot | Claude | Claude Cloud | Cursor | Grok | DeepSeek |
|---|---|---|---|---|---|---|
| Piloter un turn en cours | Oui | Oui | Non | Non | Non | Oui |
| Cartes de question | Oui | Oui | Oui | Oui | Non | Oui |
| Questions à choix multiple | Oui | Oui | Oui | Oui | Non | Oui |
| Tableau de plan | Oui | Oui | Non | Oui | Oui | Oui |
| Panneau des tâches de fond | Oui | Oui | Non | Non | Oui | Oui |
| Visionneuse de subagent | Partiel | Oui | Partiel | Partiel | Partiel | Oui |
| Modes du relais | Oui | Oui | Non | Oui | Prompt seulement | Oui |
| Pièces jointes | Oui | Oui | Images seulement | Oui | Chemins seulement | Oui |
| Consigne d’intégrer des médias dans les réponses | Oui | Oui | Non | Oui | Oui | Oui |
| Affichage de la fenêtre de contexte | Oui | Oui | Oui | Oui | Oui | Oui |
| Carte dans Check Usage | Oui | Oui | Oui | Oui | Oui | Oui |
| Compactage automatique | Oui | Oui | Ligne seulement | Non affiché | Non affiché | Oui |
| `relay_tool` | Oui | Oui | Non | Oui | Oui | Oui |
| `preview` | API seulement | Oui | Non | Oui | Oui | Oui |
| Dossier de travail et explorateur de fichiers | Oui | Oui | Non | Oui | Oui | Oui |
| Reprise après un redémarrage | Oui | Oui | Oui | Oui | Oui | Oui |

Notes sur le tableau :

- **Pilotage.** Chez les fournisseurs marqués *Oui*, un message envoyé pendant
  un turn entre dans ce turn et le bouton d’envoi affiche **Steer** (Piloter).
  Chez les autres, le message attend derrière le turn et le bouton affiche
  **Queue** (Mettre en file). Voir
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29) et
  [Pendant qu’un turn tourne](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#sending).
- **Tableau de plan.** Le tableau **Plan ready for review** (Plan prêt à relire)
  apparaît quand un agent termine un plan en mode *plan*. Sur Copilot, il
  apparaît aussi en *ask* quand rien n’a été approuvé pendant le
  turn. Parmi ses boutons, **Implement in autopilot** (Implémenter en autopilot)
  fait passer la conversation en *autopilot*, **Stop here and prompt myself**
  (S’arrêter ici, je rédige le prompt moi-même) en *agent*, et **Stop here**
  (S’arrêter ici) laisse le mode inchangé. Un chat Claude Cloud n’a pas de modes
  du relais, donc pas de tableau de plan. Voir
  [Le tableau de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29).
- **Panneau des tâches de fond.** Le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) de la zone de saisie liste le travail qui survit à
  la réponse qui l’a lancé. Un agent Claude Cloud peut avoir du travail de fond,
  et ses résultats arrivent sous forme de réponses de suite, mais il n’y a pas de panneau.
  <kbd>Ajouté en 0.9.12</kbd> La ligne d’une commande shell ouvre sa [console](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#console). Le panneau de Grok liste
  ses terminaux qui tournent plus de deux secondes.
- **Visionneuse de subagent.** Elle [ouvre le raisonnement, les appels d’outils et la réponse d’un subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29#viewer).
  Claude et DeepSeek enregistrent tout. Chez les autres fournisseurs, elle
  montre ce que le fournisseur communique : l’enregistrement peut donc avoir des
  trous. La réponse propre d’un subagent Claude Cloud n’est pas publiée. Arrêter
  un seul subagent fonctionne pour ceux passés en arrière-plan sur Claude et
  DeepSeek, et pour les tâches de fond sur Copilot.
  Ailleurs, vous arrêtez le turn entier.
- **Modes du relais.** *Prompt seulement* signifie que le mode parvient à l’agent
  sous forme de consigne et que rien ne le fait respecter. *Oui* sur Claude,
  DeepSeek et Cursor signifie que *plan* est le mode plan propre au SDK ; les
  autres modes sont des consignes. La façon dont chaque fournisseur applique un
  mode est décrite sur
  [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#by-provider).
- **Pièces jointes.** Claude Cloud ne prend que des images (JPEG, PNG, GIF ou
  WebP, jusqu’à 5 Mo chacune) et refuse un turn qui a une autre pièce jointe.
  Sur Grok, les fichiers parviennent à l’agent sous forme de chemins dans le
  texte du message, pas sous forme de contenu. Sur Copilot,
  Claude et Cursor, les images jusqu’à 5 Mo sont envoyées directement dans le
  message et les autres fichiers sont transmis sous forme de références ou de
  chemins, que l’agent lit. DeepSeek fait de même sur DeepSeek Flash ; DeepSeek
  V4 Pro ne prend pas d’images et les reçoit sous forme de chemins.
- **Consigne d’intégrer des médias dans les réponses.** Les agents sont informés
  qu’ils peuvent [afficher une image, une vidéo ou un fichier audio dans la réponse](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#media-in-replies) en écrivant son chemin absolu sous forme d’image Markdown.
  Claude Cloud ne reçoit pas cette consigne.
- **Affichage de la fenêtre de contexte.** Le [bouton **🧠**](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) montre quelle part de la fenêtre est
  utilisée. Claude et DeepSeek affichent des catégories exactes. Copilot affiche
  une répartition plus grossière. Un chat Claude
  Cloud communique un seul chiffre après chaque turn, sans catégories.
- **Carte dans Check Usage.** [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29) a un onglet par fournisseur qui
  communique sa consommation. OpenAI (BYOK) n’a pas d’onglet à lui : depuis un
  chat OpenAI, la boîte de dialogue s’ouvre sur le premier onglet. Les chiffres
  de Cursor sont des estimations par rapport aux allocations que vous saisissez.
  Grok affiche la consommation du forfait en direct quand le compte la
  communique, plus une estimation si vous saisissez un budget mensuel. Claude
  Cloud affiche le crédit cloud du compte. DeepSeek affiche le solde du compte
  et une estimation des dépenses DeepSeek de ce relais, voir
  [la carte de consommation de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#usage-card). Claude API
  affiche une estimation des dépenses de ce relais sur la clé, voir [la carte de
  consommation de Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#usage-card). Les lignes
  de consommation par réponse n’existent que pour Copilot.
- **Compactage automatique.** *Oui* sur Claude et DeepSeek signifie une fenêtre
  de compactage auto que vous pouvez régler ; DeepSeek compacte à 400K si vous
  n’en réglez pas. Sur Copilot, des lignes d’activité le
  signalent. *Ligne seulement* signifie que Claude Cloud affiche une ligne quand
  la session en signale un. *Non affiché* signifie qu’OAR ne déclenche ni ne
  signale de compactage. `/compact` fonctionne de la même façon chez tous les
  fournisseurs. Voir
  [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#by-provider).
- **`relay_tool` et `preview`.** Ce sont les
  [outils d’agent](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29) propres à OAR. Sur Copilot,
  l’agent n’a pas d’outil `preview` et on lui explique plutôt
  comment appeler l’API d’aperçu du relais. Voir
  [Outils d’agent → Par fournisseur](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29#by-provider).
  Taper [`/preview`](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#command) dans la zone de saisie fonctionne avec tous les fournisseurs.
- **Dossier de travail et explorateur de fichiers.** Un agent Claude Cloud
  travaille sur un clone dans un bac à sable : il n’y a donc pas de dossier de
  travail à changer ni de dossier de session à [parcourir](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29). Ses champs **Repository** (Dépôt) et **Branch** (Branche) prennent la place du dossier.
- **Reprise après un redémarrage.** Ce que chaque fournisseur reprend est
  décrit sur
  [Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#by-provider).

<a id="openai-image"></a>

### OpenAI Image

Un chat d’images n’a aucune des fonctionnalités d’agent ci-dessus. Le relais
génère les images : il n’y a donc pas d’outils d’agent, pas de modes du relais
(ils n’ont aucun effet), pas de tableau de plan et pas de tâches de fond.
**New Chat** demande **Quality** (Qualité) et **Size** (Taille) là où les autres
fournisseurs demandent l’effort de raisonnement.

<a id="cli"></a>

## Installer ou mettre à jour la CLI d’un fournisseur

Certains fournisseurs font tourner un programme en ligne de commande sur la
machine du relais. S’il manque, un turn échouerait, et il vous faudrait un shell
sur cette machine. Les sous-onglets **Copilot**, **Claude** et **Grok** ont donc
en haut une ligne CLI qui affiche la version installée et son emplacement. Ces
lignes s’appellent **GitHub Copilot CLI**, **Claude Code CLI** et **Grok CLI**.
Cursor n’a pas de ligne, car il n’a besoin d’aucune CLI. DeepSeek et Claude API
n’en ont pas non plus : ils font tourner le build de Claude Code de l’Agent SDK,
ou celui que la ligne **Claude Code CLI** a installé.

| CLI | Boutons |
|---|---|
| **Grok CLI** | **Install** (Installer) quand elle manque, **Update** (Mettre à jour) quand elle est là |
| **Claude Code CLI** | **Install**, **Update** et **Switch to native installer** (Passer à l’installateur natif) |
| **GitHub Copilot CLI** | <kbd>Ajouté en 0.9.28</kbd> **Install** quand elle manque, **Update** quand elle est là. Avant 0.9.28, la ligne n’avait pas de boutons. Voir [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install) |

Ce que font les boutons :

- **Install** et **Update** vous demandent d’abord de confirmer. La confirmation
  nomme la commande exacte et le dossier où elle écrit. Les commandes sont les
  installateurs en une ligne des éditeurs eux-mêmes et leurs propres commandes
  `update`, figées dans le relais : rien de ce que vous tapez n’atteint un
  shell. Elles tournent sur la machine du relais avec l’utilisateur du relais,
  jamais avec `sudo`.
- La sortie s’affiche en continu dans le panneau au fur et à mesure. Fermer la
  boîte de dialogue ou suivre depuis un autre appareil ne la fait pas perdre.
  Une seule installation tourne à la fois sur un relais.
- Une fois l’installation terminée, le relais trouve le programme et l’utilise
  pour les nouvelles sessions sans redémarrage. Les sessions déjà en cours
  gardent le programme avec lequel elles ont démarré.
- <kbd>Ajouté en 0.9.28</kbd> Pour Copilot, **Install** lance le script d’installation de
  GitHub sous Linux et macOS et n’installe qu’un téléchargement que le script a
  vérifié par rapport au fichier de sommes de contrôle de la version ; sous
  Windows, il lance `npm install -g @github/copilot`. Le relais lance ensuite
  une fois `copilot --version`, car le SDK sur lequel tournent les chats Copilot
  n’existe qu’après le premier lancement de la CLI. Vous devez toujours vous
  connecter une fois avec `copilot` dans un terminal sur la machine du relais.
- **Switch to native installer** n’apparaît pour Claude que lorsque
  `claude doctor` signale qu’une installation npm se trouve dans un dossier où
  l’utilisateur du relais ne peut pas écrire. Il lance `claude install`. La
  copie npm reste où elle est.

<a id="failure-buttons"></a>

## Boutons sur les réponses en échec

Quand un turn échoue pour l’une de quelques raisons connues, la réponse d’échec
porte des boutons qui mènent droit à la solution :

| La réponse dit | Boutons |
|---|---|
| La Grok CLI manque | **Install Grok CLI** (Installer Grok CLI) (ouvre la même confirmation que le sous-onglet), **Grok settings** (Réglages Grok) |
| Grok n’est pas connecté | **Sign in to Grok** (Se connecter à Grok), **Grok settings** |
| Claude n’est pas connecté, ou le compte Claude a refusé le turn (facturation, organisation non autorisée, compte suspendu, vérification requise, pas d’accès) | **Claude settings** (Réglages Claude) |
| DeepSeek a refusé le turn à cause du solde (`relay.deepseek-balance`) | **Top up DeepSeek** (Recharger DeepSeek), **DeepSeek settings** (Réglages DeepSeek) |
| DeepSeek n’a pas accepté la clé d’API (`relay.deepseek-api-key`) | **DeepSeek settings** |
| <kbd>Ajouté en 0.9.18</kbd> Un turn Claude API n’a pas tourné : pas de clé, Claude API désactivé, ou plafond mensuel atteint (`relay.claude-api-not-configured`, `relay.claude-api-cap-reached`) | **Claude API settings** (Réglages Claude API), **Switch to subscription** (Passer à l’abonnement) |
| <kbd>Ajouté en 0.9.18</kbd> Anthropic a refusé un turn Claude API : la clé, le crédit, la facturation, une limite de dépenses ou de débit | **Claude API settings**, **Add funds** (Ajouter des fonds), **Console billing** (Facturation Console) ou **Console limits** (Limites Console), selon le cas ; voir [les codes d’erreur de Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#errors) |

**Grok settings**, **Claude settings** et **DeepSeek settings** ouvrent le
sous-onglet correspondant sous **Settings → Providers**. **Top up DeepSeek** ouvre
la page de recharge de DeepSeek ; voir [les codes d’erreur de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#errors). Pour Claude, c’est là que se trouvent [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#relogin) (Se reconnecter) et le compte
qui y est affiché. Les autres échecs n’ont pas de bouton.

<a id="choosing"></a>

## Choisir un fournisseur

- Choisissez **Claude Cloud** quand l’agent doit travailler sur un dépôt GitHub
  sans toucher à votre machine. Il ne voit que ce qui est poussé, et ses résultats
  reviennent sous forme de branches.
- Choisissez **Claude API** pour faire tourner des chats Claude sur une clé
  Console, facturée au token, ou pour poursuivre un chat Claude sur la clé quand
  la limite d’utilisation de l’abonnement est atteinte.
- Choisissez **Claude**, **Claude API**, **DeepSeek** ou **GitHub Copilot** quand vous voulez
  piloter un turn en cours et suivre les tâches de fond dans le panneau des tâches.
- **Grok** n’a pas de cartes de question : un agent qui a besoin d’une réponse
  pose sa question dans le texte de sa réponse.
- Choisissez **OpenAI Image** pour créer ou modifier des images.
- Choisissez **OpenAI (BYOK)** pour faire tourner l’agent Copilot avec votre
  propre endpoint compatible OpenAI et votre propre clé.
- Choisissez **Cursor** pour utiliser les modèles de votre compte Cursor. Il lui
  faut une clé d’API et aucune CLI.
- Choisissez **DeepSeek** pour faire tourner l’agent de Claude Code sur les
  modèles de DeepSeek, payés sur un solde DeepSeek. Son thinking ne peut pas
  être désactivé.
- **Claude**, **Claude API** et **DeepSeek** sont les seuls fournisseurs à avoir
  un réglage de fenêtre de compactage auto et l’enregistrement complet d’un
  subagent.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/providers/overview/">oar.sh/fr/docs/providers/overview/</a>. Les modifications faites ici sont écrasées.</sub>
