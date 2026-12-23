<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-file-viewer) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E6%9F%A5%E7%9C%8B%E5%99%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E6%AA%A2%E8%A6%96%E5%99%A8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La visionneuse de fichiers affiche un fichier à la fois, sur tout l’écran. Elle
s’ouvre quand vous cliquez sur un fichier dans [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#open-file) (Parcourir les fichiers),
sur un nom de fichier qu’un agent a écrit dans sa réponse, ou sur une image, une
vidéo ou un fichier audio joint à la conversation. Vous pouvez consulter le
fichier, le lire, zoomer dessus, l’enregistrer et, pour les images, l’annoter.

Les images, les vidéos et les fichiers audio s’affichent sur fond noir. Le texte
tient dans une colonne qui reste lisible sur un écran large. Le titre, les
boutons et une ligne indiquant le type et la taille du fichier flottent
au-dessus du contenu. Un appui ou un clic sur le contenu les masque, puis les
fait revenir. Pendant la lecture d’une vidéo ou d’un fichier audio, ils
s’estompent aussi au bout de trois secondes ; bouger la souris ou toucher un
bouton les fait revenir. Un lecteur en pause les affiche toujours.

<a id="kinds"></a>

## L’aspect de chaque type de fichier

Le relais déduit le type de l’extension du fichier et, pour le texte, d’un coup
d’œil à ses premiers octets.

| Type | Ce que vous voyez |
|---|---|
| Image | L’image, ajustée à l’écran, avec zoom (voir [Zoom](#zoom)). Les SVG, GIF, ICO, BMP et AVIF s’affichent aussi. |
| Vidéo | Un lecteur avec ses commandes. Vous pouvez vous déplacer dans la vidéo, car le relais la sert par morceaux. |
| Audio | Une carte avec le nom du fichier et un lecteur. |
| Markdown (`.md`, `.mdx`, `.markdown`) | Rendu, avec titres, tableaux, code et formules. **Raw** (Brut) affiche la source. <kbd>Ajouté en 0.9.11</kbd> Un tableau plus large que la visionneuse défile horizontalement dans son propre cadre, comme un bloc de code, et un balayage qui commence dessus reste dans le fichier. |
| Code et texte | Le texte, avec coloration syntaxique quand le relais connaît le langage. Pas de numéros de ligne. Les longues lignes ne sont pas renvoyées à la ligne : le bloc défile horizontalement. Chaque bloc a un bouton **Copy** (Copier). |
| PDF | Une carte avec **Open in new tab** (Ouvrir dans un nouvel onglet), qui utilise la visionneuse PDF de votre navigateur, et **Download** (Télécharger). La visionneuse n’affiche pas les PDF elle-même. |
| Tout le reste | Une carte avec le nom, la taille, « no inline preview » et **Download**. |

La ligne au-dessus du contenu se lit comme `CODE · javascript · 4.2 KB` : le
type, le langage s’il y en a un, et la taille.

<a id="text-buttons"></a>

### Boutons des fichiers texte

Pour les fichiers Markdown, de code et de texte venant du workspace, des
lecteurs ou du dossier de la session, la barre d’outils propose **Preview** (Aperçu) et
**Raw**. Preview est la vue rendue ou colorée, Raw le texte brut.

Un fichier Markdown s’ouvre avec son HTML de mise en page activé, et une ligne
indique *⚠ Safe layout HTML enabled; active content is blocked*. **Show literal HTML** (Afficher le HTML brut)
le désactive, de sorte que le HTML du fichier apparaît comme du texte, et
**Show HTML layout** (Afficher la mise en page HTML) le réactive. Les scripts ne s’exécutent jamais, dans
un cas comme dans l’autre.

Un lien relatif dans un fichier Markdown rendu ouvre le fichier lié dans la même
visionneuse, et un bouton **← Back** (Retour) apparaît dans la barre d’outils pour
revenir au fichier précédent. Un lien vers une adresse web s’ouvre dans un
nouvel onglet. Un fichier ouvert ainsi n’a pas de voisins vers lesquels balayer. <kbd>Ajouté en 0.9.37</kbd> Les images et les liens d’un fichier Markdown se chargent par rapport au dossier de ce fichier.

<kbd>Ajouté en 0.9.38</kbd> Une requête après un chemin relatif est ignorée : `x.png?v=2`
charge `x.png` depuis le dossier du fichier ; une ancre (`chart.svg#part`)
est gardée. Un chemin qui nomme un dossier (`.`, `..`, `img/`) ne charge
rien. Un `<picture>` montre une image : la première `<source>` dont le
`media` convient et dont le `type` est une image que le navigateur affiche,
sinon son `<img>` ; `prefers-color-scheme` suit le thème d’OAR, pas celui du
système, de sorte qu’un logo de README avec une source sombre et une claire
montre celle du thème d’OAR. D’un `srcset`, il prend un candidat. Un
`<video>` ou un `<audio>` lit la première `<source>` dont il peut lire le
`type`, sinon sa première `<source>`.

<a id="large"></a>

### Fichiers volumineux et binaires

- **Texte volumineux.** La visionneuse lit les 512 premiers Ko d’un fichier
  texte. Pour un fichier plus long, la ligne au-dessus du contenu ajoute
  `truncated to 512 KB`. Le reste n’est pas affiché ; **Download** donne le
  fichier entier.
- **Contenu binaire.** Un fichier qui ressemble à du texte par son extension,
  mais dont les octets sont binaires (ou que le relais sert avec un type
  binaire), s’affiche sous la forme de la carte « no inline preview ».
- **Images, vidéo, audio.** Aucune limite de taille ne s’applique à eux dans la
  visionneuse.
- **Un fichier illisible.** La visionneuse affiche *Preview failed* avec
  l’erreur, par exemple *File not found* (Fichier introuvable).

<a id="gallery"></a>

## Passer d’un fichier à l’autre

La possibilité de passer à un autre fichier dépend de la façon dont vous avez
ouvert le fichier affiché.

| Ouvert depuis | La galerie |
|---|---|
| Un dossier dans **📁 Browse files** | Les fichiers de ce dossier, dans l’ordre où l’explorateur les liste. Les sous-dossiers sont ignorés. |
| Une image ou une pièce jointe dans une conversation | Chaque pièce jointe image, vidéo et audio et chaque image intégrée à une réponse, dans l’ordre de la conversation, de la plus ancienne à la plus récente. |
| Un nom de fichier dans une réponse, ou un lien dans un fichier Markdown | Aucune. La visionneuse affiche ce seul fichier. |
| Une vignette de la [galerie de médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery) <kbd>Ajouté en 0.9.25</kbd> | Tout le contenu de cette galerie, avec ses filtres, le plus récent d’abord. La visionneuse charge la suite quand vous arrivez au bout. |

Un dossier qui ne contient qu’un fichier, ou une conversation qui ne contient
qu’une image, s’ouvre sans galerie. Quand il y en a une, deux boutons (‹ et ›)
et la position (par exemple `3 / 12`) apparaissent en bas. La galerie ne boucle
pas : les boutons sont désactivés aux deux extrémités. Les voisins des deux
côtés sont chargés à l’avance, si bien qu’un pas arrive directement sur le
fichier et non sur *Fetching file preview…* (Chargement de l’aperçu du fichier…).

Un fichier d’une conversation qui n’est ni une image, ni une vidéo, ni un
fichier audio (un PDF, par exemple) est un lien normal sous le message et
s’ouvre dans un nouvel onglet du navigateur, pas dans la visionneuse.

<kbd>Ajouté en 0.9.25</kbd> Ouverte depuis la galerie, la légende de la visionneuse nomme la
conversation, la date et qui a envoyé le fichier, et son compteur affiche par
exemple `60 / 60+` tant qu’il en reste. Elle a deux boutons de plus : **Open in
session** (Ouvrir dans la session), qui saute au message d’où vient le fichier,
et **Copy path** (Copier le chemin) pour un fichier de la machine du relais, ou
**Copy link** (Copier le lien) pour une image du web.

<a id="closing"></a>

### La fermer

- **Balayez vers le bas** sur une image, un lecteur ou une carte. Le contenu
  suit votre doigt et disparaît si vous balayez assez loin ou assez vite. Le
  texte, lui, défile sous votre doigt.
- **Balayez sur le côté** pour parcourir la galerie. Les glissements à la souris
  ne balaient pas, pour que vous puissiez toujours sélectionner du texte ; une
  image agrandie se déplace au lieu de balayer.
- **×** dans le coin supérieur droit, ou **Esc**.
- **Back** sur un téléphone, voir plus bas.

<a id="zoom"></a>

## Zoom et déplacement

| Action | Résultat |
|---|---|
| Molette de la souris | Zoome et dézoome autour du pointeur. |
| Pincement (deux doigts) | Zoome autour du point situé entre eux, jusqu’à 8 fois. |
| Double clic ou double appui | Zoome d’un facteur 3 à cet endroit. Un second double clic revient à la vue ajustée. |
| Glisser, une fois zoomé | Déplace l’image. |

Une image s’affiche d’abord à sa taille ajustée, et jamais plus petite.
Ajustée, un balayage sur le côté passe au fichier suivant et un balayage vers le
bas ferme la visionneuse. Agrandie, ces mêmes glissements déplacent l’image.

<a id="back"></a>

## Le retour sur un téléphone et dans l’app installée

Tant que la visionneuse est ouverte, le geste ou le bouton retour du système
ferme la visionneuse et rien d’autre. L’adresse dans le navigateur ne change
pas.

Dans l’[app installée](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29) depuis le navigateur (Android, iOS ou ordinateur), Back ne
ferme jamais l’app de lui-même. Quand il n’y a plus rien à fermer, il affiche
*Press back again to close the app*, et un second appui la ferme. Tant que vous
n’avez pas touché la page une première fois, le navigateur laisse Back quitter,
ce qu’une page ne peut pas changer. Dans un onglet de navigateur ordinaire, le
bouton retour est celui du navigateur, comme d’habitude.

<a id="actions"></a>

## Actions

| Bouton | Ce qu’il fait | Où |
|---|---|---|
| **Download** | Enregistre le fichier. Un fichier du workspace ou des lecteurs est enregistré avec l’heure de sa dernière modification dans le nom, comme `report (1005-0719).pdf` (mois, jour, heure, minute), pour que vous distinguiez les versions et n’obteniez jamais une copie plus ancienne. Une pièce jointe garde son nom. | Tous les fichiers |
| **Copy** | Copie l’image dans le presse-papiers au format PNG. Le libellé affiche *Copied ✓* (Copié) ou *Copy failed* (Échec de la copie). | Images |
| **🖍️ Annotate** (Annoter) | Ferme la visionneuse et ouvre l’éditeur d’images. La copie annotée va dans la zone de saisie. L’original reste intact. Indisponible pour les GIF et les SVG. Voir [Annoter une image](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#annotate). | Images, pas dans un lien partagé |
| **Open in new tab** | Ouvre le fichier dans la visionneuse du navigateur. | Cartes PDF |
| **← Back** | Revient au fichier précédent, après avoir suivi un lien dans un fichier Markdown. | Seulement après un tel lien |

Cliquez sur le titre en haut pour copier la référence du fichier, comme
`` `@file:src/app.js` ``, que vous pouvez coller dans la [zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#file-references) pour que
l’agent lise ce fichier. L’info-bulle du titre affiche le texte exact. Pour un
fichier des lecteurs ou du dossier de la session, la référence contient le
chemin absolu.

<a id="links"></a>

## Où mène un lien dans une réponse

- **Un nom ou un chemin de fichier en texte simple**, comme `src/app.js`, avec
  l’extension d’un type de fichier connu, est un lien qui ouvre le fichier dans
  la visionneuse. Il est toujours lu comme un chemin dans le workspace de la
  conversation. Un chemin absolu est ramené à sa partie située dans le
  workspace. Un chemin absolu qui n’est pas dans le workspace, comme
  `/var/log/app.log`, devient lui aussi un chemin du workspace et échoue avec
  *File not found*. Les noms dans le code en ligne et les blocs de code ne
  deviennent pas des liens.
- **Une image que l’agent a intégrée** par son chemin absolu s’ouvre dans la
  visionneuse avec les autres médias de la conversation. Cela fonctionne aussi
  pour les fichiers hors du workspace. Voir
  [Médias dans la réponse d’un agent](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#media-in-replies).
- **Un lien Markdown** vers un chemin de fichier ouvre le fichier brut dans un
  nouvel onglet du navigateur, pas dans la visionneuse, tout comme un lien vers
  une adresse web. Le même chemin écrit en texte simple s’ouvre dans la
  visionneuse.

<a id="access"></a>

## Ce que la visionneuse peut ouvrir

La visionneuse demande le fichier au relais : c’est donc le relais qui décide.

| Source | Quels fichiers |
|---|---|
| Workspace | Les fichiers du dossier de travail de la conversation. Un chemin contenant `..` est refusé, tout comme un lien symbolique qui mène hors du dossier. |
| Lecteurs | Sous Linux et macOS, tout fichier que l’utilisateur qui fait tourner le relais peut lire, où qu’il soit. Sous Windows, les fichiers des lecteurs que le relais liste sous **📁 Browse files**. |
| Dossier de la session | Lu comme les lecteurs. |
| Pièces jointes | Les fichiers que vous ou un agent avez joints à un message de la conversation. |

Un chemin qui désigne un dossier, ou un fichier qui n’existe plus, est refusé.
Les fichiers HTML et XML s’affichent comme du texte et un SVG ne peut pas
exécuter de script, si bien qu’un fichier écrit par un agent ne s’exécute jamais
comme une page sur le relais. Un [lien partagé en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) ne peut pas
récupérer les fichiers du workspace ou des lecteurs, et un clic sur une image
intégrée n’y fait rien.

<kbd>Ajouté en 0.9.27</kbd> La page ouvre un fichier par son chemin avec une autorisation de fichier, `k`,
dans l’adresse, créée pour ce navigateur et ce seul fichier. Elle dure 10 minutes au plus et
la page la renouvelle au besoin : un lien de fichier copié hors de la page cesse donc de
fonctionner passé ce délai. Le fichier de secrets, la base de données et la config du relais
ne sont jamais servis, quelle que soit la source (`403 FILE_PROTECTED`). Voir
[Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions).

<a id="keys"></a>

## Touches

| Touche | Ce qu’elle fait |
|---|---|
| **Esc** | Ferme la visionneuse. |
| **→** | Le fichier suivant de la galerie. |
| **←** | Le fichier précédent de la galerie. |

Les touches fléchées ne fonctionnent que lorsqu’il y a une galerie, et pas
pendant que vous tapez dans un champ.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/files/file-viewer/">oar.sh/fr/docs/files/file-viewer/</a>. Les modifications faites ici sont écrasées.</sub>
