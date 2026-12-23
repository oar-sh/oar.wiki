<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard) · [Deutsch](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%82%E4%B8%8E%E9%94%AE%E7%9B%98-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

L’interface web a un thème sombre et un thème clair, un zoom
modifiable, une pastille d’état qui indique si le relais répond, et une
disposition qui passe d’une barre latérale ancrée à un tiroir. Tout cela est
conservé dans votre navigateur : chaque appareil a donc son propre aspect. Cette
page liste aussi les raccourcis clavier.

<a id="theme"></a>

## Thème

Ouvrez [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#appearance) (Réglages → Apparence) et choisissez **Dark** (Sombre) ou **Light** (Clair) sous **Theme** (Thème).
Le thème sombre est celui par défaut. Le choix est enregistré dans le navigateur
que vous utilisez : un autre navigateur ou appareil garde le sien. Aucune option
ne permet de suivre le réglage du système.

L’app installée suit aussi le thème. En **Light**, l’icône de l’app, l’icône de
l’onglet du navigateur et le logo de l’interface passent au jeu clair, et le
fond de lancement et la couleur de la barre d’outils de l’app deviennent blancs.

<kbd>Ajouté en 0.9.21</kbd> L’en-tête de la conversation propose le même interrupteur sous
forme de bouton, **☀️** ou **🌙**, et quand l’en-tête n’a pas de place pour
lui, le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons) le propose sous forme d’une entrée, **☀️ Day mode** (Mode Jour) ou **🌙 Night
mode** (Mode Nuit). Les deux sont nommés d’après le mode vers lequel vous basculez. <kbd>Ajouté en 0.9.11</kbd> Il est présent
dès que vous êtes connecté, qu’une conversation soit ouverte ou non. Dans la
[vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer), qui n’a pas
de Settings, c’est la seule action.

<a id="text-size"></a>

## Zoom

**Text scaling** (Mise à l’échelle du texte) sous **Settings → Appearance** zoome
l’interface. <kbd>Ajouté en 0.9.21</kbd> Il met à l’échelle toute l’interface de façon
proportionnelle : texte, boutons, espacements, liste des conversations, menus
et boîtes de dialogue, si bien que la disposition garde sa forme à toutes les
tailles. Avant 0.9.21, il ne mettait à l’échelle que le texte. Il propose de 50 % à 150 % par pas de 10 %. La valeur par défaut est 100 %.

Deux gestes la règlent également, dans la même plage de 50 % à 150 % :

- Maintenez **Ctrl** (ou **Cmd** sur un Mac) et tournez la molette de la
  souris. Un tour lent change la taille de 1 %, une rotation rapide davantage.
- Pincez avec deux doigts sur un écran tactile.

Un petit badge avec le pourcentage s’affiche pendant le geste. Après un geste,
la liste déroulante affiche la valeur intermédiaire, comme `73%`. Les deux
gestes sont ignorés au-dessus d’une image dans la [visionneuse de fichiers](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29), où ils zooment
sur l’image. La valeur est enregistrée par navigateur. Pendant que vous la
changez, le message que vous lisiez reste en place.

<a id="status-dot"></a>

## La pastille d’état du relais

La pastille se trouve en haut de la liste des conversations, avec le texte
**CLI online** (CLI en ligne) ou **CLI offline** (CLI hors ligne) à côté.
Survolez-la pour afficher une info-bulle. Sur un téléphone, la liste est un
tiroir généralement fermé : les barres du bouton ☰ prennent donc la même
couleur.

| Couleur | Info-bulle | Signification |
|---|---|---|
| Gris | `Web relay unreachable` (Relais web injoignable) | Le navigateur n’a pas de connexion au relais. |
| Vert | `Web relay reachable` (Relais web joignable) | Le relais répond. |
| Vert | `Web relay reachable; CLI offline` | Le relais répond, mais son côté agent est hors ligne. Une bannière indique « CLI is offline — messages will queue until it reconnects » (La CLI est hors ligne — les messages attendent dans la file jusqu’à sa reconnexion). |
| Ambre | `Web relay reachable via Cloudflare Tunnel` (Relais web joignable via Cloudflare Tunnel) | Le relais répond et il est aussi joignable depuis Internet par son [tunnel Cloudflare](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29). |
| Vert | `Web relay reachable; Cloudflare tunnel disconnected` (Relais web joignable ; tunnel Cloudflare déconnecté) | Le tunnel est configuré mais pas connecté. La pastille reste verte, car le relais lui-même répond. L’info-bulle ajoute l’erreur s’il y en a une. |
| Vert | `Web relay reachable; Cloudflare tunnel off: cloudflared is not installed` | Le tunnel est configuré, mais `cloudflared` manque. Le texte d’erreur du relais lui-même peut remplacer la dernière partie. |

Quand la CLI est en ligne, l’info-bulle se termine par le nombre de workers de
session en cours de traitement, dégradés ou en attente d’une question, dans cet
ordre de priorité : par exemple `2 session workers processing`. Les info-bulles
« CLI offline » du tableau gardent la couleur de la pastille, si bien que la
pastille est ambre quand le tunnel est connecté.

<a id="layout"></a>

## Disposition

<kbd>Ajouté en 0.9.21</kbd> La disposition est dense : les menus, la barre latérale, les
boîtes de dialogue, Settings, les cartes, les bulles et les panneaux ont à peu
près la moitié de l’espacement des versions précédentes, et les contrôles font
28 pixels de haut, les boutons des boîtes de dialogue et les onglets aussi.
Chaque bouton et chaque champ peut être atteint sur au moins 28 pixels à un
zoom de 100 % ; les petits libellés et les liens reçoivent une zone de clic
invisible de cette taille.

<a id="desktop"></a>

### Ordinateur

La liste des conversations est ancrée à gauche. Le bouton ☰, **Toggle
conversations sidebar** (Afficher ou masquer la barre latérale des conversations), la replie et l’ouvre, et le navigateur s’en souvient.
Faites glisser le séparateur entre la liste et le chat pour la redimensionner,
de 10 % à 50 % de la largeur de la fenêtre. La largeur est mémorisée séparément
pour les fenêtres en portrait et en paysage.

<kbd>Ajouté en 0.9.36</kbd> La largeur de la liste elle-même décide de son en-tête.
<kbd>Ajouté en 0.9.42</kbd> **📁 Projects** (Projets) est passé dans l’[en-tête de la conversation](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons).
**📋 Status** (Statut) et **📥 Inbox** (Boîte de réception) montrent chacun leur icône avec leur mot ; une liste trop étroite
pour tous les mots affiche **+ New** (Nouveau) au lieu de **+ New Chat**
(Nouveau chat), et plus étroite encore, les icônes seules. Le séparateur
descend jusqu’à la largeur où seuls les boutons tiennent. En chemin, il
s’accroche doucement là où **+ New Chat** avec tous les mots tient tout juste,
et là où **+ New** tient ; une fois accroché, il tient jusqu’à ce que vous
alliez un peu plus loin. Une liste accrochée à l’une de ces largeurs y reste
quand le nombre de la boîte de réception augmente ou diminue, aussi à la
prochaine ouverture de l’app, jusqu’à la moitié de la fenêtre. Un glissement
qui se termine ailleurs la libère. Une largeur enregistrée avant se charge
comme elle était, dans les nouvelles limites.

<a id="phone"></a>

### Téléphone

À 680 pixels de largeur de fenêtre ou moins, la liste devient un tiroir
au-dessus du chat, qui occupe 92 % de la largeur. ☰ l’ouvre, et un appui sur la
zone assombrie à l’extérieur le ferme. La taille du texte suit la largeur de
l’écran dans une plage fixe, et votre **Text scaling** la multiplie.
<kbd>Ajouté en 0.9.36</kbd> Son en-tête montre **📋** et **📥** en icônes, chacune
de la largeur d’un doigt, avec le nombre de la boîte de réception sur son
icône, et **New** au lieu de **+ New Chat**, si bien que la rangée tient sur
une ligne jusqu’à un téléphone de 320 pixels de large avec le plus grand
texte. Une fenêtre redimensionnée au-delà de 680 pixels bascule la liste tout
de suite.

Différences en dessous de 680 pixels :

- La touche Entrée du clavier virtuel ajoute une ligne. Vous envoyez avec le
  bouton **Send** (Envoyer).
- Après un envoi, la zone de saisie libère le clavier. Sur un écran plus large,
  elle garde le focus.

<a id="phone-landscape"></a>

### Un téléphone tenu à l’horizontale

Un téléphone tourné à l’horizontale (un écran tactile dont le petit côté
mesure 500 pixels ou moins) est souvent plus large que 680 pixels. Il garde
pourtant la taille de texte du téléphone, basée sur le petit côté de l’écran,
si bien que le clavier virtuel ne réduit pas le texte. <kbd>Ajouté en 0.9.21</kbd> Il garde
aussi le comportement du téléphone, et la place sert à la conversation :

- **L’en-tête tient sur une ligne** : **☰**, le titre, les boutons à icône
  et **︙**. Les lignes sous le titre sont omises ; les boutons et les menus
  donnent toujours accès à ce qu’elles affichent.
- **Pendant que vous tapez**, la rangée du libellé de la zone de saisie se
  replie, avec la <kbd>Ajouté en 0.9.42</kbd> puce des tâches qu’elle contient, comme
  **2 finished**. Un **⚙** flottant ouvre les
  [réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings) et laisse le
  clavier affiché. Tant que des tâches de fond tournent, un **🤖** flottant
  affiche le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel)
  au-dessus de la zone de saisie ; un second appui, ou un appui ailleurs, le
  masque. Les deux reviennent quand le clavier se referme.
- **Choisir une conversation** dans la liste ferme la liste et ne fait pas
  apparaître le clavier.

<a id="keyboard"></a>

## Clavier

Sur un Mac, **Cmd** remplace **Ctrl**. Aucun de ces raccourcis ne peut être
réassigné.

| Où | Touche | Ce qu’elle fait |
|---|---|---|
| Zone de saisie | **Ctrl+Enter** | Envoie le message. |
| Zone de saisie | **Enter**, **Shift+Enter** | Ajoute une nouvelle ligne. |
| Menus `/` et `@` | **↑**, **↓** | Déplacent la sélection. **↑** sur la première ligne la retire. |
| Menus `/` et `@` | **Tab** | Accepte la ligne sélectionnée, ou la première. |
| Menus `/` et `@` | **Enter** | Accepte une ligne atteinte avec les flèches. Sinon, c’est une nouvelle ligne. |
| Menus `/` et `@` | **Esc** | Ferme le menu. |
| Carte de question, champ de texte | **Ctrl+Enter** | Envoie la réponse. |
| Filtre de la liste des conversations | **Esc** | Efface le filtre. |
| Recherche dans les messages | **Enter** | Lance la recherche. |
| Recherche dans les messages | **Esc** | Ferme la recherche. |
| Modification du titre | **Enter** | Enregistre le titre. |
| Modification du titre | **Esc** | Annule. |
| Explorateur de fichiers, renommage ou nouveau dossier | **Enter** | Confirme le nom. |
| Explorateur de fichiers, renommage ou nouveau dossier | **Esc** | Annule. |
| Explorateur de fichiers, confirmation de suppression | **Enter** | Confirme la suppression. |
| Menu **Change CWD** (Changer le dossier de travail) | **↑**, **↓**, **Home**, **End** | Déplacent la sélection. |
| Menu **Change CWD** | **Enter**, **Space** | Ouvrent le menu, ou choisissent le dossier sélectionné. |
| Menu **Change CWD** | **Esc**, **Alt+↑**, **Tab** | Ferment le menu sans choisir. Les touches de lettres sautent à un dossier correspondant. |
| Champs de dépôt et de branche cloud (nouvelle conversation) | **↑**, **↓**, **Enter**, **Esc** | Parcourent les suggestions, prennent celle qui est sélectionnée, ferment la liste. |
| Ligne de subagent dans le fil de la conversation | **Enter**, **Space** | La replient ou la déplient (quand la ligne a le focus). |
| Visionneuse de fichiers | **→**, **←** | Fichier suivant ou précédent de la galerie. |
| Visionneuse de fichiers | **Esc** | Ferme la visionneuse. |
| Onglets des réglages | **←**, **→**, **↑**, **↓**, **Home**, **End** | Passent à un autre onglet et l’ouvrent. |
| Menus du [clic droit](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#menu) | **↑**, **↓**, **Esc** | Parcourent les entrées, ou ferment le menu. |
| Menu `︙` | **Esc** | Le ferme. |
| Réglages du chat de la zone de saisie | **Esc** | Les ferme. |
| Autres fenêtres | **Esc** | Ferme celle du dessus : la visionneuse de fichiers, la visionneuse de subagent, la fenêtre des modifications Git et son diff, l’éditeur d’images, le sélecteur d’emoji, l’explorateur de fichiers et les boîtes de dialogue comme **Suspend host** (Mettre l’hôte en veille). |

Le détail des touches de la zone de saisie se trouve dans [La zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#sending).
Pour les cartes de question, voir [Cartes de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29),
et pour la recherche, [Le fil de la conversation](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29).

<a id="language"></a>

## Langue

L’interface web est en anglais. Elle n’a pas de réglage de langue.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/devices/appearance/">oar.sh/fr/docs/devices/appearance/</a>. Les modifications faites ici sont écrasées.</sub>
