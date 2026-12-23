<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-conversation-menu) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

L’en-tête d’une conversation vous indique dans quelle conversation vous êtes et
où elle en est. Ses boutons à icône ouvrent ce dont vous avez souvent besoin, et
le menu `︙` à sa droite regroupe tout le reste de ce que vous faites sur la
conversation ou sur le relais en dehors de l’écriture d’un message. Cette page
décrit le tout, une ligne par élément, avec les libellés exactement tels que
l’app les affiche.

<a id="header"></a>

## L’en-tête

De gauche à droite :

| Élément | Ce qu’il affiche |
|---|---|
| **☰** | Ouvre et ferme la liste des conversations. Sur un téléphone, la liste glisse par-dessus la conversation et c’est le moyen de l’ouvrir. Tant que la liste est fermée, les barres prennent la couleur du relais (voir [la pastille d’état](#dot)) ; sur un écran plus grand, elles restent neutres. |
| Titre | Le titre de la conversation. Avant que vous en ouvriez une, il indique *Select or start a conversation* (Sélectionnez ou démarrez une conversation). Modifiez-le avec **✍️ Edit conversation title** (Modifier le titre de la conversation) dans le menu. |
| **👁** devant le titre | Affiché tant qu’au moins une personne a le lien partagé de la conversation ouvert. Survolez-le pour voir le nombre de lecteurs. Voir [Les lecteurs](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#watchers). |
| Les boutons à icône | <kbd>Ajouté en 0.9.21</kbd> **📍**, **🙈**, **🔍**, **🧠**, **📊**, <kbd>Ajouté en 0.9.42</kbd> **📁**, **☀️** ou **🌙** et **⛶**, voir [plus bas](#icons). |
| **✕** | <kbd>Ajouté en 0.9.42</kbd> Affiché avant **︙** tant que Projects, l’Inbox, Status ou Media occupent la place de la transcription. Il ferme la vue comme Retour, pour revenir à la conversation d’où elle a été ouverte. |
| **︙** | Le menu, voir [plus bas](#menu). Avant 0.9.21, c’était **⋯**. |

Sous le titre, des lignes en disent plus sur la conversation. Chacune est
masquée quand elle n’a rien à afficher :

| Ligne | Ce qu’elle affiche |
|---|---|
| **via agent · "title"** (via un agent · « titre ») | Affiché quand un agent d’une autre conversation de ce relais a démarré celle-ci. Il ouvre cette conversation tant qu’elle est encore dans votre liste ; sinon, c’est du texte simple. Voir [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#what-you-see). |
| **👁 watching N sessions** (surveille N sessions) | Une puce affichée tant que cette conversation est abonnée à d’autres sessions ; elle indique *watching all sessions* (surveille toutes les sessions) pour un abonnement à toutes. Cliquez dessus pour voir la liste. Voir [Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#chip). Une conversation que d’autres surveillent affiche **watched** (surveillé). |
| **⏰ N scheduled** (N planifiés) | Les planifications de la conversation, avec l’heure suivante. Voir [Prompts planifiés](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29#see). |
| Dossier de travail | Le dossier dans lequel travaille la conversation, chez tous les fournisseurs sauf Claude Cloud. Dans un chat Claude Cloud, la ligne indique à la place le dépôt et la branche, sous la forme `☁ example-org/sample-repo · main`. |
| Consommation de la session | Une ligne GitHub Copilot comme `Session: 0.42 AIC used`, suivie, séparée par ` · `, de la part du forfait mensuel et des requêtes premium quand elles sont connues. Les autres fournisseurs n’en ont pas. Voir [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29). |

<kbd>Ajouté en 0.9.42</kbd> Ces puces forment une seule rangée. Elle se place à côté du
titre quand il y a de la place, sinon sur une deuxième rangée ; seul le
dossier rétrécit. L’en-tête ne prend jamais plus de deux rangées.

<kbd>Ajouté en 0.9.21</kbd> Sur un téléphone (une fenêtre de 680 px de large au plus),
l’en-tête a deux rangées. **☰**, le titre, les boutons à icône et **︙** se
partagent la première. Les lignes sous le titre se partagent la deuxième, en
une seule rangée qui défile latéralement, avec des libellés courts :
`↗ title` pour l’agent qui a démarré la conversation, `👁 7` pour les sessions
qu’elle surveille, **watched**, `⏰ 04:15` pour la prochaine planification, et
le nom du dossier lui-même. Appuyez sur le dossier pour voir son chemin
complet. Un en-tête sans rien pour la deuxième rangée reste sur une seule
rangée. Un téléphone tenu à l’horizontale a un en-tête d’une seule ligne, voir
[Un téléphone tenu à l’horizontale](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#phone-landscape).

Le modèle, l’effort de raisonnement et le mode ne sont pas dans l’en-tête. Ils
se trouvent dans les réglages de la zone de saisie ; voir [La zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings).

<a id="icons"></a>

### Les boutons à icône <kbd>Ajouté en 0.9.21</kbd>

Chaque bouton à icône reste dans l’en-tête tant qu’il y a de la place pour lui.
Quand l’en-tête devient étroit, les boutons passent dans le menu **︙** sous
leur nom complet, les derniers d’abord, si bien que **⛶** part avant **📍**.

| Bouton | Dans le menu | Ce qu’il fait |
|---|---|---|
| **📍** | **📍 Pinned messages** (Messages épinglés) | Les messages épinglés. Affiché seulement une fois que la conversation a des messages épinglés, avec leur nombre. Voir [Messages épinglés](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#pins). |
| **🙈** | **🙈 Hidden from shared viewers** (Masqué pour les lecteurs du partage) | <kbd>Ajouté en 0.9.11</kbd> Les messages masqués pour les lecteurs du partage. Affiché seulement tant que la conversation en masque, avec leur nombre. Voir [La liste 🙈](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#hidden-list). |
| **🔍** | **🔍 Search messages** (Rechercher dans les messages) | Cherche dans le texte des messages : <kbd>Ajouté en 0.9.44</kbd> dans la conversation ouverte avec **This conversation** (Cette conversation), ou dans toutes, archivées comprises, avec **Whole relay** (Tout le relais). Avant 0.9.44, elle cherchait toujours dans toutes les conversations. Voir [Recherche](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#search). |
| **🧠** | **🧠 Context usage** (Utilisation du contexte) | **Check current context** (Vérifier le contexte actuel) : ouvre une fenêtre [*Context usage*](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) pour cette conversation. Sans conversation ouverte, la fenêtre vous invite seulement à en ouvrir une. |
| **📊** | **📊 Check Usage** (Vérifier la consommation) | Ouvre une fenêtre [*Plan usage*](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#open) (Consommation du forfait) avec un onglet et une carte par fournisseur, en commençant par l’onglet du fournisseur avec lequel vous travaillez. |
| **📁** | **📁 Projects** (Projets) | <kbd>Ajouté en 0.9.42</kbd> Ouvre [Projects](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#view) à la place de la transcription, avec ou sans conversation ouverte. Tant que Projects est affiché, l’en-tête ne garde que **📁**, son **✕** et **︙**. Avant 0.9.42, il était dans l’en-tête de la liste des conversations. |
| **☀️** ou **🌙** | **☀️ Day mode** (Mode Jour) ou **🌙 Night mode** (Mode Nuit) | Bascule entre le thème clair et le thème sombre. L’info-bulle et l’entrée du menu indiquent le mode vers lequel vous basculez. Il règle la même valeur que **Theme** (Thème) dans [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#theme) (Réglages → Apparence). Présent dès que vous êtes connecté, avec ou sans conversation ouverte, et seul élément de la [vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer). |
| **⛶** | **⛶ Fullscreen** (Plein écran) | Active ou désactive le plein écran. Affiché seulement sur un téléphone, et pas dans l’app installée. |

<a id="dot"></a>

### La pastille d’état

La [pastille d’état](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#status-dot) du relais se trouve en haut de la liste des conversations, à côté de **+ New
Chat** (Nouveau chat). Survolez-la pour une phrase qui en dit plus que la couleur.

| Couleur | Signification |
|---|---|
| Gris | Le navigateur ne peut pas joindre le relais web. Info-bulle : *Web relay unreachable* (Relais web injoignable). |
| Vert | Le relais répond. Info-bulle : *Web relay reachable* (Relais web joignable). Elle ajoute combien de workers de session sont en cours de traitement, dégradés ou en attente d’une réponse à une question, ou *CLI offline* (CLI hors ligne) quand aucun worker n’est connecté. |
| Ambre | Le relais répond et est aussi joignable par un [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29) connecté. Info-bulle : *Web relay reachable via Cloudflare Tunnel* (Relais web joignable via Cloudflare Tunnel). |

Un tunnel configuré mais non connecté laisse la pastille verte et le signale
dans l’info-bulle, par exemple *Web relay reachable; Cloudflare tunnel disconnected* (Relais web joignable ; tunnel Cloudflare déconnecté).

<a id="menu"></a>

## Le menu `︙`

Le menu est dans le même ordre partout. Certaines entrées ont besoin d’une
conversation ouverte et sont absentes, pas grisées, quand aucune ne l’est ; les
autres sont là dès que vous êtes connecté, si bien que **⚙️ Settings** (Réglages) est
accessible sur une installation toute neuve. Les deux premières lignes sont
informatives ; seul **🚮 Empty queue** (Vider la file), dans la deuxième, est une commande.
<kbd>Ajouté en 0.9.21</kbd> Sous **✍️ Edit conversation title** viennent les [boutons à icône](#icons)
qui ne tiennent pas dans l’en-tête, dans cet ordre : **📍 Pinned messages**,
**🙈 Hidden from shared viewers**, **🔍 Search messages**, **🧠 Context usage**,
**☀️ Day mode** ou **🌙 Night mode**, **📊 Check Usage**, <kbd>Ajouté en 0.9.42</kbd>
**📁 Projects** et **⛶ Fullscreen**.

> [!NOTE]
> **Ce n’est pas le menu de ligne**
>
> Un clic droit sur une ligne de la liste des conversations ouvre un autre menu, plus court.
> Voir [La liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#menu).

| Entrée | Affichée | Ce qu’elle fait |
|---|---|---|
| Version du shell PWA | Toujours | Indique la version du shell de l’app que votre navigateur a chargée, par exemple `v0.9.19`. |
| Queue, **🚮 Empty queue** | Toujours | La queue compte sous la forme `pending=0, processing=0, parked=0`. **🚮 Empty queue** demande *Drop all queue rows in pending, processing, and parked states?* (Supprimer toutes les lignes de la queue à l’état pending, processing ou parked ?), puis supprime tous les messages en attente, en cours et mis de côté de toutes les conversations. C’est irréversible. Voir [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29). |
| La ligne de coût `OpenAI images: …` | Un [chat OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image) est ouvert | <kbd>Ajouté en 0.9.25</kbd> Ce qu’ont coûté jusqu’ici les images du chat, par exemple `OpenAI images: USD 0.84 in this chat (4 images)`, et la part estimée. Voir [Ce que coûtent les turns d’image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-costs). |
| **✍️ Edit conversation title** | Une conversation est ouverte | Transforme le titre en champ (jusqu’à 120 caractères) avec **Save** (Enregistrer) et **Cancel** (Annuler). Le bouton du menu est verrouillé pendant la modification. Voir [Le titre](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#title). |
| Les entrées des boutons à icône | Tant que l’en-tête n’a pas de place pour le bouton | Comme le [bouton](#icons). **☀️ Day mode** ou **🌙 Night mode** est la seule entrée de la [vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer). |
| **➡️ Share conversation** (Partager la conversation) | Une conversation est ouverte | Crée le lien public en lecture seule et le copie. Voir [Partage](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#create). |
| **⛔ Stop sharing** (Arrêter le partage) | La conversation ouverte a un lien | <kbd>Ajouté en 0.9.11</kbd> Met fin au lien après confirmation et supprime son journal d’accès. Voir [Vos liens partagés](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#manage). |
| **🔍 Preview as shared** (Aperçu tel que partagé) | Une conversation est ouverte | <kbd>Ajouté en 0.9.11</kbd> Affiche la conversation comme son lien l’afficherait, avec les chemins remplacés en vert et ce qui ressemble encore à un chemin en ambre. Ne crée aucun lien. Voir [Aperçu tel que partagé](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#preview). |
| **🗄️ Archive conversation** (Archiver la conversation) | Une conversation est ouverte | Archive la conversation. Elle demande confirmation quand le worker de la conversation tourne encore ou qu’un turn est en cours, et <kbd>Ajouté en 0.9.44</kbd> quand elle a des questions sans réponse : les conserver, les retirer ou annuler (voir [Les cartes des sessions archivées](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#archived)). Une conversation hors ligne sans question sans réponse est archivée immédiatement. Sur une conversation archivée, l’entrée devient **📂 Unarchive conversation** (Désarchiver la conversation). Voir [Archiver et désarchiver](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive). |
| **🧩 Session group…** (Groupe de sessions…) | Une conversation est ouverte | <kbd>Ajouté en 0.9.11</kbd> Ouvre le sélecteur de groupe de la conversation : l’ajouter à un groupe, en créer un nouveau, la déplacer ou l’en retirer. Voir [Groupes de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#menu). |
| **🤖 Telegram bots…** (Bots Telegram…) | Une conversation est ouverte et le relais a un bot | <kbd>Ajouté en 0.9.42</kbd> Lie la session ouverte à un [bot Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#sessions), en fait la session par défaut du bot ou la délie. |
| **📜 Worker log** (Journal du worker) | Une conversation est ouverte | <kbd>Ajouté en 0.9.30</kbd> Affiche en direct ce que le processus worker de la conversation a écrit dans son journal, avec les identifiants masqués. Voir [plus bas](#worker-log). |
| **🤗 Select Models** (Sélectionner des modèles) | Toujours | Choisit quels modèles découverts apparaissent dans les sélecteurs. Enregistré pour tout le relais. Voir [Sélectionner des modèles](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models). |
| **🗂️ Change CWD** (Changer le dossier de travail) | Une conversation est ouverte, et ce n’est pas un chat Claude Cloud | Définit le dossier du prochain lancement, ou relance l’agent dans un nouveau dossier. Voir [Le changer plus tard](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#change-cwd). |
| **🌿 Git changes** (Modifications Git) | Une conversation est ouverte | Ouvre une fenêtre avec la branche et les fichiers modifiés du dépôt git situé dans le dossier de travail de la conversation, un diff pour chaque fichier et un bouton **⬇ Pull**. Voir [Modifications Git](https://github.com/oar-sh/oar/wiki/Modifications-Git-%28FR%29). |
| **☁️ Open on claude.ai** (Ouvrir sur claude.ai) | Un chat Claude Cloud dont la session cloud existe | Ouvre la session sur claude.ai. Voir [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#working). |
| **🖼️ Media** (Médias) | Toujours | <kbd>Ajouté en 0.9.25</kbd> Affiche les images, vidéos et fichiers de toutes les conversations du relais, à la place de la conversation ; choisissez-le de nouveau pour revenir. Voir [La galerie de médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery). |
| **⚙️ Settings** | Toujours | Ouvre la boîte de dialogue des réglages, avec ou sans conversation. Voir [Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#opening). |
| **ℹ️ About OAR · *version*** (À propos d’OAR · *version*) | Toujours, sauf dans la vue partagée | <kbd>Ajouté en 0.9.11</kbd> Montre ce qu’est ce relais et ce qu’il a fait. Voir [À propos d’OAR](#about). |
| **🌄 Restart web relay** (Redémarrer le relais web) | Toujours | Met en file un redémarrage du relais. Tant qu’un redémarrage est en file, le libellé indique **🌄 Restart pending…** (Redémarrage en attente…). Voir [plus bas](#restart). |
| **💤 Suspend host** (Mettre l’hôte en veille) | Sauf si désactivée dans les réglages | Met la machine du relais en veille une fois les agents terminés. Tant qu’une mise en veille est en file, le libellé indique **💤 Suspend pending…** (Mise en veille en attente…). Voir [plus bas](#suspend). |
| **☠️ Kill session** (Tuer la session) | Une conversation est ouverte ; grisée tant qu’elle n’a pas de session de worker | Arrête le worker de la conversation. Voir [plus bas](#kill). |

Deux actions des anciennes versions, **🗜️ Compact** (Compacter) et **🔄️ Refresh history** (Actualiser l’historique),
ne sont plus dans le menu. Le compactage passe par la commande `/compact` dans la zone de saisie ;
voir [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29).

Dans la vue partagée, seul le mode jour ou nuit reste, comme bouton de
l’en-tête ou comme unique entrée du menu, et le bouton du menu reste utilisable même quand la conversation partagée n’a pas pu être
chargée.

<a id="about"></a>

## About OAR (À propos d’OAR) <kbd>Ajouté en 0.9.11</kbd>

**ℹ️ About OAR** indique la version du relais dans le menu, par exemple
`ℹ️ About OAR · 0.9.20`, et ouvre une fenêtre qui montre ce qu’est ce relais et
ce qu’il a fait :

- la version, le commit (pour un checkout git) et l’heure de démarrage du relais ;
- chaque fournisseur activé, avec la version de sa CLI et de son SDK, et s’il
  est en ligne. DeepSeek n’apparaît pas dans cette liste, même quand il est activé ;
- les conversations, les turns et les messages depuis la première conversation,
  les turns par fournisseur, et la consommation que les fournisseurs signalent :
  requêtes premium Copilot, tokens et coût de Cursor et de Grok, coût de Claude
  Cloud. Les turns DeepSeek sont comptés, mais leurs dépenses figurent sur la
  [carte de consommation](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#usage-card) DeepSeek, pas ici ;
- <kbd>Ajouté en 0.9.20</kbd> les tokens de chaque fournisseur depuis le début, Claude,
  Claude API et DeepSeek compris, sur une ligne **Tokens (all time)** (Tokens,
  depuis le début) : le total, puis à part l’entrée nouvelle, la sortie, les
  écritures en cache et les lectures en cache, avec `—` là où aucun turn n’en
  a signalé. Les turns Copilot sur votre propre clé ont leur propre ligne,
  comme **Tokens (all time), own OpenAI key** (Tokens depuis le début, clé
  OpenAI personnelle). Sur Claude API et DeepSeek, la ligne indique jusqu’à
  quand les jours copiés d’avant la mise à jour comptent les écritures en cache
  dans l’entrée. [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#tokens) affiche les
  mêmes tokens par jour et par modèle ;
- <kbd>Ajouté en 0.9.20</kbd> le fichier de base de données sur lequel tourne le relais,
  avec son chemin et sa taille, et une ligne **Backups** (Sauvegardes) : la
  dernière sauvegarde avec son heure et sa taille, ou la raison de son absence,
  combien sont conservées sur combien, et le dossier ;
- le temps de fonctionnement et les workers qui tournent. <kbd>Ajouté en 0.9.21</kbd> Sous
  la version, il indique s’ils tournent tous sur le build de ce relais, par
  exemple *Workers: 14, all on this build* (Workers : 14, tous sur ce build)
  ou *Workers: 14, 3 on an older build* (Workers : 14, dont 3 sur un build
  plus ancien) ; voir
  [Les workers après une mise à jour](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#recycle).

Avec [**Check for updates automatically**](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#check) (Rechercher automatiquement les mises à jour) activé, elle indique la dernière
version ; sans cette vérification, elle indique où l’activer. Elle n’envoie rien
à oar.sh elle-même. Les lecteurs d’un lien partagé n’ont pas cette entrée.

La fenêtre lit `GET /api/about`, qui exige une connexion. Le relais compte
une grande base de données par petites étapes et garde les totaux pendant une
minute : rouvrir la fenêtre aussitôt affiche donc les mêmes chiffres.

<a id="tmux"></a>

## La console tmux

Avant 0.9.28, le menu proposait **🖥️ Inspect tmux console** (Inspecter la
console tmux), une vue en lecture seule du worker de la conversation dessinée
avec xterm.js. Elle a été retirée en 0.9.28.
<kbd>Ajouté en 0.9.30</kbd> **📜 Worker log** affiche la sortie du worker dans la page ; voir
[plus bas](#worker-log). Le fichier lui-même est le
`worker-<session>.log` du worker ; voir [Journaux](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs).
Les workers de session tournent toujours sous tmux là où il est installé.

<a id="worker-log"></a>

## Worker log (Journal du worker) <kbd>Ajouté en 0.9.30</kbd>

**📜 Worker log** affiche ce que le processus worker de la conversation a écrit
dans son journal : ses lignes de débogage, ses erreurs et la sortie du
fournisseur. Il est là pour tout chat qui a un worker, Claude Cloud compris.

- **Où il s’ouvre.** Comme la
  [console](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#console) d’une tâche en
  arrière-plan : au-dessus de la zone de saisie sur un écran large, en plein
  écran sur un téléphone. **×**, Échap, un clic à l’extérieur, Retour ou
  l’ouverture d’une autre conversation le ferment.
- **Ce qu’il affiche.** Les 2 000 dernières lignes, puis les nouvelles lignes en
  direct tant qu’il est ouvert ; **Jump to end ↓** (Aller à la fin) vous y
  ramène après avoir fait défiler vers le haut. **Load earlier** (Charger les
  précédentes) remonte page par page, jusqu’à 5 Mo.
- **L’en-tête** indique le fournisseur, la session, la taille du fichier et sa
  dernière écriture, son chemin sur l’hôte du relais, et le fichier précédent
  (`.1`) dans lequel une relance a déplacé l’ancien journal.
- **Les identifiants sont masqués** sur le relais avant que quoi que ce soit
  n’arrive dans la page ; le fichier sur l’hôte n’est pas modifié. Le masquage
  connaît les formes des clés, des tokens, des en-têtes, des cookies et des
  paires `key=value`, si bien qu’un secret d’une forme inhabituelle peut encore
  apparaître. Il n’y a pas de téléchargement.
- **Qui peut le lire.** Vous, dans la page du relais, et l’agent de la
  conversation lui-même, avec [`read_worker_log`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#read-worker-log).
  Aucune autre session et aucun relais appairé.

Un chat dont le worker n’a encore rien écrit indique *No worker log yet* (Pas
encore de journal du worker) et nomme le dossier des journaux.

<a id="restart"></a>

## Restart web relay (Redémarrer le relais web)

**🌄 Restart web relay** demande d’abord confirmation, puis met en file un
redémarrage du relais. Le redémarrage attend qu’aucun turn ne tourne : il n’en
interrompt donc jamais un ; une bannière sur chaque appareil montre l’attente.
Le relais revient en quelques instants et la page ouverte se reconnecte. Combien
de temps il attend, ce qui survit et ce qui est perdu est décrit dans
[Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart).

<kbd>Ajouté en 0.9.13</kbd> La fenêtre liste d’abord les sessions dont le redémarrage
attendrait les turns, combien de messages il retiendrait et quelles tâches de
fond continuent de tourner. **🌄 Restart when idle** (Redémarrer une fois inactif)
met le redémarrage en file ; **Restart now** (Redémarrer maintenant) n’attend
pas. La bannière nomme les sessions sous forme de liens, montre depuis combien
de temps elle attend et propose **Restart now** et **Cancel restart** (Annuler
le redémarrage). Après le délai [**Ask after a queued relay
restart has waited**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays) (Demander quand un
redémarrage du relais en file a attendu) (30 minutes par défaut), elle demande
s’il faut redémarrer maintenant, continuer d’attendre ou annuler. Choisir
l’entrée du menu pendant qu’un redémarrage est en file propose les mêmes choix.

N’importe quel navigateur connecté peut mettre le redémarrage en file : il lui
faut une connexion et rien d’autre. <kbd>Ajouté en 0.9.11</kbd> Avant 0.9.11, le relais le
refusait depuis le réseau local et depuis un proxy sur une autre machine, alors
que la page annonçait un succès. Quand le relais refuse la requête désormais,
la page affiche la raison donnée par le relais, et une requête restée sans
réponse le signale. Depuis un terminal sur la machine du relais,
`oar restart` fait la même chose.

<a id="suspend"></a>

## Suspend host (Mettre l’hôte en veille)

**💤 Suspend host** (voir aussi [Mettre l’hôte en veille](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29)) ouvre une fenêtre intitulée *Suspend host* qui liste ce qui
tourne encore (turns, agents en arrière-plan, exécutions CI en cours). Si rien
ne tourne, elle demande *Put this PC to sleep?* (Mettre ce PC en veille ?) et la
machine se met en veille 30 secondes après votre confirmation, avec une
bannière de compte à rebours sur chaque appareil, munie d’un bouton **Cancel**.
Si des agents sont encore actifs, elle propose **💤 Suspend when idle** (Mettre
en veille une fois inactif) : la machine se met en veille une fois qu’ils ont
terminé et que tout est resté calme pendant 2 minutes. Rouvrez l’entrée
(devenue **💤 Suspend pending…**) ou utilisez la bannière pour annuler.

Cela ne fonctionne que si le relais tourne sous Windows. Sur un autre système,
la fenêtre indique *Host suspend is only available when the relay runs on
Windows.* (La mise en veille de l’hôte n’est disponible que si le relais tourne
sous Windows.) L’entrée est affichée par défaut sur tous les systèmes.
**Show Suspend host action** (Afficher l’action « Mettre l’hôte en veille ») dans
**Settings → Appearance** l’affiche ou la masque dans votre navigateur ; voir
[Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#appearance).

<a id="kill"></a>

## Kill session (Tuer la session)

**☠️ Kill session** demande confirmation, puis arrête le worker de la
conversation et les processus qu’il a lancés. Un turn en cours se termine et
demande une nouvelle tentative ou un nouveau message ; la conversation, son
historique et les messages en file restent, et le message suivant démarre un
nouveau worker qui reprend la session du fournisseur. Utilisez-la quand une
conversation est bloquée, quand **Stop** (Arrêter) ne fonctionne pas, ou quand
l’agent doit redémarrer pour prendre en compte de nouveaux outils ou réglages.
L’entrée est grisée tant que la conversation n’a pas de session de worker. Les
détails sont dans
[Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#kill).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/menu/">oar.sh/fr/docs/conversation/menu/</a>. Les modifications faites ici sont écrasées.</sub>
