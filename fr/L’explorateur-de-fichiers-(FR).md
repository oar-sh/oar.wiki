<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-file-browser) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E6%B5%8F%E8%A7%88%E5%99%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E7%80%8F%E8%A6%BD%E5%99%A8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**📁 Browse files** (Parcourir les fichiers) affiche les fichiers de la machine
du relais sans quitter la conversation : le dossier dans lequel travaille
l’agent, le reste de la machine, et le dossier que garde la session de l’agent.
Vous l’utilisez pour voir ce que l’agent a modifié, ouvrir un fichier, copier
une référence pour votre prochain message et faire du rangement. Le même
explorateur sert à choisir un dossier quand vous [démarrez une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#folder) ou changez son
dossier de travail.

<a id="open"></a>

## L’ouvrir

| Où | Contrôle |
|---|---|
| Ordinateur | Le bouton **📁** dans la rangée de la [zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#controls), avec l’info-bulle **Browse files**. |
| Téléphone | Le bouton **🗂️** dans la rangée de la zone de saisie, avec l’info-bulle **Open file explorer** (Ouvrir l’explorateur de fichiers). |

L’explorateur s’ouvre dans une boîte de dialogue par-dessus la conversation. Son
titre indique dans quelle racine vous êtes : **Repository Browser** (Explorateur
du dépôt), **Drives Browser** (Explorateur de lecteurs) ou **Session Browser**
(Explorateur de session). Fermez-le avec **×** ou Escape.

Sur un ordinateur, la boîte de dialogue a deux volets côte à côte. Le volet de
gauche, **File tree** (Arborescence), n’affiche que les dossiers. Le volet de
droite affiche les fichiers du dossier ouvert, avec une barre de chemin
au-dessus. Sur un téléphone, les deux volets sont l’un au-dessus de l’autre,
l’arborescence en haut. Cliquez sur un dossier dans l’arborescence pour
l’ouvrir. **⌖ Focus** (Centrer) replie l’arborescence sur le dossier ouvert. Un
compteur à côté indique combien d’entrées contient l’arborescence, par exemple
`12 nodes` dans le workspace et `12 entries` ailleurs.

**List** (Liste) et **Icons** (Icônes) basculent le volet des fichiers entre
lignes et cartes. Les cartes affichent une miniature pour les images.

<a id="roots"></a>

## Les trois racines

Trois boutons à gauche de la barre d’outils choisissent ce que montre
l’explorateur.

| Bouton | Racine | Ce qu’il montre |
|---|---|---|
| 💼 | Workspace | Le dossier de travail de la conversation, sous forme d’arborescence qui part de ce dossier. |
| 📀 | Lecteurs | Toute la machine. Sous Windows, la liste des lettres de lecteur que signale le système, comme `C:`. Sous Linux et macOS, le dossier `/`. |
| 🕵️ | Session | Le dossier propre à la session (voir [Par fournisseur](#by-provider)). Le bouton est désactivé tant que la conversation n’en a pas. |

<a id="workspace"></a>

### Quel dossier est le workspace

La racine workspace est le dossier de travail de la conversation. Elle suit la
conversation que vous avez ouverte, et une session en cours garde le dossier
dans lequel elle travaille réellement. **🗂️ Change CWD** (Changer le dossier de
travail) dans le menu `︙` de la conversation le déplace pour le prochain
lancement de l’agent, ou tout de suite avec **🚀 Set new CWD and (re)launch**
(Définir le nouveau dossier de travail et lancer ou relancer) ; voir
[Le changer plus tard](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#change-cwd).
Quand le dossier de travail change, l’explorateur abandonne ce qu’il avait
ouvert et affiche le nouveau dossier. Taper `cd` dans un message de chat ne
déplace pas l’explorateur.

Un chat [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29) n’a ni dossier de travail sur votre machine ni
explorateur de fichiers : l’agent travaille sur un clone chez Anthropic.

<a id="drives"></a>

### Les lecteurs et le dossier de session

La racine des lecteurs atteint toute la machine, pas seulement le dossier de
travail. La liste d’autorisation qui limite où un chat peut démarrer
([`workspaceRootAllowList`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29#workspace), voir
[Limiter où les chats peuvent démarrer](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#allow-list))
ne limite pas ce que vous pouvez parcourir.

Le dossier de session liste les fichiers que le fournisseur de l’agent garde
pour cette session. Vous pouvez les consulter et les ouvrir. Dans le **Session
Browser**, l’explorateur ne propose que **New folder** (Nouveau dossier) : ni
**Rename** (Renommer) ni **Delete** (Supprimer). C’est une règle de la page, pas
du relais. Le même dossier, ouvert via 📀, propose **Rename** et **Delete**, et
le relais ne les refuse pas.

<a id="toolbar"></a>

## La barre d’outils

| Contrôle | Ce qu’il fait |
|---|---|
| 💼 📀 🕵️ | Changent de racine (voir plus haut). |
| **List**, **Icons** | Basculent le volet des fichiers entre lignes et cartes. |
| **Hidden: Off** / **Hidden: On** (Masqués : Désactivé / Activé) | Dans le workspace : affiche ou masque les entrées dont le nom commence par un point, sur toutes les plateformes. Dans les racines des lecteurs et de session, le bouton affiche **Hidden/System: Off** / **Hidden/System: On** (Masqués/Système : Désactivé / Activé). Sous Linux et macOS, il couvre les noms qui commencent par un point. Sous Windows, il couvre les entrées dotées de l’attribut caché ou système, et un nom qui commence par un point s’affiche dans tous les cas. |
| **Heavy: Off** / **Heavy: On** (Lourds : Désactivé / Activé) | Affiche ou masque les dossiers nommés `.git` et `node_modules` (quelle que soit la casse) dans le workspace. Dans les autres racines, il affiche **Heavy: n/a** (Lourds : n/d) et est désactivé. |
| **Refresh** (Actualiser) | Relit la racine ouverte. Les dossiers que vous aviez dépliés et le dossier ouvert restent tels quels. |
| **📁+ New folder** | Crée un dossier dans le dossier ouvert (voir [Dossiers et fichiers](#changes)). |
| **💾 Upload** (Téléverser) | <kbd>Ajouté en 0.9.46</kbd> Téléverse des fichiers dans le dossier ouvert (voir [Téléverser des fichiers](#upload)). |

Hidden et Heavy sont tous deux désactivés la première fois. Un nom caché qui est
aussi lourd a besoin des deux interrupteurs. Un changement prend effet tout de
suite et actualise l’arborescence.

Votre navigateur retient les filtres : Hidden pour le workspace, Hidden pour les
racines des lecteurs et de session (un seul réglage pour les deux), et Heavy. Il
ne retient ni la racine, ni la vue, ni les dossiers ouverts : ceux-ci durent tant
que la page reste ouverte, et survivent à **Refresh** ainsi qu’à la fermeture et
à la réouverture de la boîte de dialogue, mais pas au rechargement de la page.

<a id="open-file"></a>

## Ouvrir un fichier

Cliquez sur un fichier dans le volet des fichiers pour l’ouvrir dans la [visionneuse de fichiers](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29). Dans le
sélecteur de dossier (ci-dessous), les fichiers ne s’ouvrent pas.

<a id="references"></a>

## Référencer un fichier ou un dossier dans votre message

Deux contrôles copient une référence dans le presse-papiers, entourée d’accents
graves. Ils ne la mettent pas dans la zone de saisie : vous la collez vous-même
dans votre message.

| Contrôle | Où | Copie |
|---|---|---|
| **Copy `@folder`** (Copier @folder) | La barre de chemin au-dessus du volet des fichiers, dès qu’un dossier autre que la racine du workspace est ouvert (sous Linux et macOS, la racine des lecteurs `/` compte). | `@folder:` et le chemin du dossier ouvert. |
| Le titre d’un fichier ouvert | En haut de la visionneuse de fichiers. Cliquez dessus. | `@file:` et le chemin du fichier. |

Dans le workspace, le chemin est relatif au dossier de travail, comme
`@folder:src/components`. Dans les racines des lecteurs et de session, c’est le
chemin complet sur la machine. Ce que l’agent reçoit pour une référence, et la
façon dont les images sont jointes, est décrit dans
[Références de fichiers](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#file-references).

<a id="changes"></a>

## Dossiers et fichiers

<kbd>Ajouté en 0.9.10</kbd>
Vous pouvez créer des dossiers, renommer des fichiers et des dossiers, et les
supprimer. Cela fonctionne dans le workspace et sur les lecteurs. Dans le
dossier de session, l’explorateur ne propose que la création de dossiers.

<a id="new-folder"></a>

### Nouveau dossier

**📁+ New folder** ouvre un champ de nom en haut du volet des fichiers. Tapez le
nom et appuyez sur Enter : le dossier est créé dans le dossier ouvert et
l’explorateur l’ouvre. Escape annule. Un avis indique `Folder "name" created.`
Un nom déjà pris, ou que le système refuse, est signalé sous le champ, et le
champ reste ouvert. Le bouton est désactivé tant que rien ne peut contenir de
dossier, comme la liste des lecteurs sous Windows.

<a id="upload"></a>

### Téléverser des fichiers <kbd>Ajouté en 0.9.46</kbd>

**💾 Upload** à côté de **New folder**, ou **Upload here** (Téléverser ici)
dans le menu d’un dossier, choisit un ou plusieurs fichiers sur votre appareil
et les téléverse dans le dossier ouvert, jusqu’à 512 Mo chacun. Sur un
ordinateur, vous pouvez aussi déposer des fichiers depuis votre gestionnaire
de fichiers sur le volet des fichiers ; les dossiers d’un dépôt sont ignorés.
Cela fonctionne dans le Workspace, sur les lecteurs et dans le dossier de
session.

<a href="https://oar.sh/assets/shots/file-browser-upload.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/file-browser-upload.png?v=0.9.46"><img src="https://oar.sh/assets/shots/file-browser-upload.light.png?v=0.9.46" alt="Le navigateur de fichiers d’OAR avec 📁+ New folder et 💾 Upload dans sa barre d’outils et la question Replace notes.md? A file with this name is already in the folder, avec Replace et Skip, au-dessus de la liste du dossier ; une note en haut indique Uploading 2 files…"></picture></a>

- Un nom déjà présent demande **Replace <name>?** (Remplacer <name> ?) avec
  **Replace** (Remplacer) ou **Skip** (Ignorer), fichier par fichier. Un
  dossier de ce nom n’est jamais remplacé.
- Un fichier remplacé garde ses droits.
- La liste s’actualise à la fin, et une courte ligne dit combien ont été
  téléversés, ignorés ou en échec. Les erreurs du disque sont dites en mots
  simples.
- Un proxy ou un tunnel devant le relais peut autoriser moins de 512 Mo par
  requête.
- Sous Windows, les noms que Windows réserve sont refusés, comme pour les
  nouveaux dossiers et les renommages (voir [Noms et liens](#rules)).

<a id="context-menu"></a>

### Le menu contextuel

Faites un clic droit sur un dossier dans l’arborescence ou sur un fichier dans
le volet des fichiers. Sur un téléphone, faites un appui long. Le menu
propose :

| Entrée | Sur | Ce qu’elle fait |
|---|---|---|
| **📁 New folder here** (Nouveau dossier ici) | Dossiers | Ouvre le dossier et y affiche le champ de nom. |
| **Rename** | Fichiers et dossiers | Transforme le nom en champ. Enter enregistre, Escape annule, et un nom inchangé vaut annulation. |
| **Delete** | Fichiers et dossiers | Ouvre la boîte de dialogue de suppression. |

Rename et **Delete** ne sont proposés ni pour une racine (le dossier de travail,
`/` ou un lecteur), ni pour quoi que ce soit dans le **Session Browser**. Un
dossier que vous renommez garde sa place dans l’arborescence et reste ouvert.

<a id="delete"></a>

### Supprimer

**Delete** demande d’abord au relais ce qui serait supprimé, et la boîte de
dialogue vous le dit avant que quoi que ce soit ne disparaisse :

| Ce que vous supprimez | La boîte de dialogue indique |
|---|---|
| Un fichier | `Delete the file name?` |
| Un dossier vide | `Delete the empty folder name?` |
| Un dossier avec du contenu | `Delete the folder name and everything in it?` et `It contains 12 files and 3 folders.` Au-delà de 10 000 entrées, le décompte s’arrête et la boîte de dialogue indique `more than 10,000 entries`. |

Pour un dossier avec du contenu, le bouton rouge **🗑 Delete** reste désactivé
jusqu’à ce que vous tapiez le nom du dossier dans le champ **Type the folder
name to confirm** (Saisissez le nom du dossier pour confirmer). La suppression
retire le fichier ou le dossier du disque ; rien ne passe par une corbeille.

<a id="rules"></a>

### Noms et liens

- Un nom est un seul segment : il ne peut pas être vide, `.` ou `..`, ne peut pas
  contenir `/` ni `\`, et fait au plus 255 octets.
- Quand le relais tourne sous Windows, un nom ne peut pas non plus contenir `< > : " | ? *` ni
  de caractères de contrôle, ne peut pas se terminer par un point ou une espace,
  et ne peut pas être un nom que Windows réserve, comme `con` ou `nul` ;
  <kbd>Ajouté en 0.9.46</kbd> ni `CONIN$`, `CONOUT$` et les ports écrits avec des chiffres
  en exposant (`COM¹`, `LPT²`, …).
- Les noms sont comparés exactement : un nom déjà présent dans le dossier est
  refusé avec `That name is already taken`. Changer seulement la casse d’un nom
  est autorisé.
- Un lien (lien symbolique) n’est jamais renommé ni supprimé : le relais le
  refuse avec `Links cannot be changed here`. L’arborescence du workspace ne
  liste pas les liens. Sous Linux et macOS, les racines des lecteurs et de
  session les listent, et affichent un lien vers un dossier comme un dossier,
  si bien que vous pouvez l’ouvrir et lire à travers ; seul le lien lui-même est
  protégé. Un chemin qui passe par un lien vers un dossier atteint quand même le
  dossier derrière. Dans le workspace, un lien qui mène hors du dossier de
  travail est refusé comme chemin non valide.
- Une modification que le système d’exploitation n’autorise pas est signalée par
  `Permission denied`. Un renommage ou une suppression refusés apparaissent
  dans un avis ; un nouveau dossier refusé apparaît sous le champ de nom.
- <kbd>Ajouté en 0.9.27</kbd> Les propres fichiers du relais, `relay-secrets.json`, la base de données et
  `config.json`, ainsi que tout dossier qui en contient un, ne peuvent être ni renommés, ni
  déplacés, ni supprimés ici, quel que soit le demandeur : le relais répond `403 FILE_PROTECTED`.
  Voir [Fichiers que le relais ne sert jamais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#protected-files).

<a id="picker"></a>

## Comme sélecteur de dossier

Le même explorateur choisit un dossier pour **New chat** (Nouveau chat) et pour
**🗂️ Change CWD** : appuyez sur **📁** à côté du champ de chemin. L’explorateur
s’ouvre sur la racine des lecteurs, une barre en bas affiche le dossier
sélectionné (ou `Select a folder…`), et **✅ Use this folder as CWD** (Utiliser
ce dossier comme dossier de travail) le renvoie. Les trois racines restent
disponibles. Dans ce mode, les fichiers ne s’ouvrent pas, et **Rename** et
**Delete** ne sont pas proposés ; **📁+ New folder** et **📁 New folder here**
fonctionnent, si bien que vous pouvez créer un dossier de projet et le choisir
d’un seul coup. Voir
[Le dossier de travail](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#folder).

<a id="limits"></a>

## Limites

- L’arborescence du workspace charge un dossier à la fois, quand vous l’ouvrez.
  Les noms cachés et lourds sont laissés de côté jusqu’à ce que vous les
  activiez.
- Un dossier que le relais ne peut pas lire s’ouvre vide au lieu d’afficher une
  erreur. Les entrées qu’il ne peut pas lire sont omises de la liste.
- La racine de session est vide, sans erreur, pour une session Claude ou
  DeepSeek qui n’a encore écrit aucun fichier.

<a id="by-provider"></a>

## Par fournisseur

L’explorateur est le même pour chaque fournisseur qui travaille dans un dossier
sur la machine du relais. Ce qui diffère, c’est le dossier de session derrière
🕵️.

| Fournisseur | Le dossier de session (🕵️) |
|---|---|
| GitHub Copilot | Le dossier du runtime pour la session, dans `~/.copilot/session-state` (ou le dossier que désigne `COPILOT_SESSION_STATE_DIR`). Désactivé tant que le dossier n’existe pas. |
| OpenAI | Comme pour GitHub Copilot : les chats OpenAI tournent sur le runtime Copilot, le dossier est donc du même type. |
| OpenAI Image | Le même dossier session-state de Copilot ; les images générées s’y trouvent, dans `generated-images`. Voir [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-storage). |
| Claude | Le dossier de la session dans l’espace des projets de l’Agent SDK, dans `~/.claude/projects` (ou `CLAUDE_CONFIG_DIR`), avec le fil de la conversation de la session (un fichier `.jsonl`) listé dedans. Le dossier lui-même n’apparaît qu’une fois que la session écrit des fichiers de subagent ou de résultats d’outils. Voir [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#session). |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude, mais dans le dossier Claude Code propre à DeepSeek : dans `data/deepseek-claude/projects` dans le [dossier d’état](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#state-folder) du relais, jamais dans `~/.claude`. Voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session). |
| Claude Cloud | Pas d’explorateur de fichiers : l’agent travaille sur un clone chez Anthropic, et il n’y a ni dossier de travail ni dossier de session sur votre machine. Voir [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29). |
| Cursor | Le stockage de l’agent pour la session, un dossier par conversation créé à son premier turn. Voir [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29). |
| Grok | Aucun : le relais ne garde pas de dossier de session pour Grok, le bouton reste donc désactivé. |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/files/file-browser/">oar.sh/fr/docs/files/file-browser/</a>. Les modifications faites ici sont écrasées.</sub>
