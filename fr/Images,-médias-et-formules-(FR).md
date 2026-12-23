<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas) · [Deutsch](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Les réponses dans OAR ne se limitent pas à du texte. Un agent peut vous montrer
une capture d’écran ou lire un extrait qu’il a créé, les formules sont mises en
forme, les blocs de code ont un bouton **Copy** (Copier), et vous pouvez annoter
une capture d’écran avant de la renvoyer. <kbd>Ajouté en 0.9.25</kbd> La galerie de médias
rassemble toutes les images d’une conversation, ou de tout le relais, dans une
grille. Cette page décrit chacun de ces éléments.

<kbd>Ajouté en 0.9.33</kbd> Les bibliothèques de Markdown, de formules et de coloration du
code (marked, KaTeX 0.19.1 avec mhchem et ses polices, highlight.js) sont
fournies avec OAR. La page les charge depuis le relais lui-même, chacune avec un
hachage d’intégrité : ni votre navigateur ni l’hôte du relais n’a donc besoin
d’un accès à internet pour elles. Avant 0.9.33, le navigateur les chargeait
depuis `cdn.jsdelivr.net` et `cdnjs.cloudflare.com`.

<a id="media-in-replies"></a>

## Médias dans la réponse d’un agent <kbd>Ajouté en 0.9.2</kbd>
Un agent peut placer une image, une vidéo ou un fichier audio dans sa réponse
en écrivant une image Markdown dont la cible est le chemin absolu du fichier
sur la machine du relais :

```text
![the failing page](/home/dev/projects/shop/shots/checkout.png)
![demo clip](C:\Users\dev\Videos\demo.mp4)
```

Vous n’envoyez rien et l’agent n’a besoin d’aucun outil supplémentaire. Le
relais lit le fichier quand votre navigateur le demande.

| Type de fichier | Ce que vous voyez |
|---|---|
| Images | L’image dans le message, mise à l’échelle pour y tenir. |
| `mp4`, `webm`, `m4v`, `mov` | Un lecteur vidéo avec ses commandes. |
| `mp3`, `m4a`, `ogg`, `opus`, `wav`, `flac` | Un lecteur audio avec ses commandes. |

C’est la fin du nom de fichier qui décide si une image ou un lecteur apparaît,
pas ce que l’agent a écrit comme description. La description devient
l’info-bulle du lecteur.

Cliquez sur une image pour l’ouvrir dans la [visionneuse](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29), avec les autres médias de la
conversation à faire défiler. Les lecteurs gardent leurs propres commandes.
Écrivez le chemin comme le fait la machine du relais : `/home/…` sous Linux et
macOS, `C:\…` sous Windows.

<kbd>Ajouté en 0.9.33</kbd> **Une image, une vidéo ou un son d’un autre site n’est pas
chargé.** Quand une image Markdown d’un agent pointe vers une adresse `http` ou
`https`, la réponse affiche un lien à la place : la description comme texte, ou
l’adresse s’il n’y en a pas. Il ne s’ouvre dans un nouvel onglet que si vous
cliquez dessus. La page ne charge rien depuis d’autres sites (voir
[Uniquement l’origine de la page](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29#page-policy)),
car une adresse choisie par un agent peut faire sortir des données. Un fichier
sur la machine du relais, un envoi et une image `data:` s’affichent comme avant.

<a id="limits"></a>

### Ce qui peut être affiché

- **Pour vous seulement.** Le relais ne sert un fichier qu’à une requête qui
  porte son token ou une session, ce que fait un navigateur connecté au relais. Un
  [lien partagé en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) n’a pas de token : il n’affiche donc pas les médias, et un
  clic sur une image n’y fait rien.
- **Dossiers.** Il n’y a pas de liste de dossiers autorisés sous Linux et
  macOS : tout chemin absolu vers un fichier que l’utilisateur qui fait tourner
  le relais peut lire est servi, dans le workspace ou non, et les segments `..`
  sont résolus. Sous Windows, le fichier doit se trouver sur l’un des lecteurs
  que le relais liste sous [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#roots) (Parcourir les fichiers).
  Une réponse ne peut pas lire un fichier pour l’agent, mais elle amène votre
  navigateur à en demander un : tout ce que l’utilisateur du relais peut lire
  peut donc apparaître sur votre écran.
- **Fichier manquant, ou dossier.** Le relais refuse la requête, et l’image ou
  le lecteur ne se charge pas.
- **Types sûrs.** Les fichiers HTML et XML sont servis en texte brut pour
  qu’ils ne puissent pas s’exécuter dans la page du relais. Les images SVG sont
  affichées, mais ne peuvent pas exécuter de script.
- **Taille.** OAR ne fixe aucune limite de taille. La vidéo et l’audio sont
  diffusés par morceaux, si bien qu’un lecteur peut sauter à n’importe quel
  endroit.
- **Pas de HTML brut.** Le HTML qu’un agent écrit dans une réponse apparaît
  sous forme de texte, pas comme une page.

Rien n’est copié : si le fichier change sur le disque, le chargement suivant
affiche la nouvelle version.

<a id="by-provider"></a>

### Par fournisseur

Les agents doivent connaître l’astuce. OAR la leur indique dans les
instructions qu’il donne à l’agent, une fois par fournisseur. C’est la seule
différence : ce que vous voyez est identique.

| Fournisseur | Invité à intégrer des médias |
|---|---|
| GitHub Copilot | Oui |
| OpenAI (votre propre clé) | Oui |
| Claude | Oui |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Oui |
| Claude Cloud | Non |
| Cursor | Oui |
| Grok | Oui |

Les chats OpenAI Image n’ont pas d’agent, il n’y a donc rien à indiquer.

Voir
[Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29) pour les autres
différences entre fournisseurs, et
[Pas des outils](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29#not-tools) pour savoir pourquoi
c’est une instruction et non un outil.

<a id="sent-images"></a>

## Les images que vous envoyez

Une image que vous joignez s’affiche en miniature dans votre message. Cliquez
dessus pour ouvrir la visionneuse. La façon dont les images sont jointes,
réduites avant l’envoi et transmises à chaque fournisseur est décrite dans
[La zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#attachments).

<a id="annotate"></a>

## Annoter une image <kbd>Ajouté en 0.9.2</kbd>
Utilisez le surligneur pour désigner la partie d’une capture d’écran dont vous
parlez.

- **Avant l’envoi.** Cliquez sur une image dans la zone de saisie. Les images
  que vous pouvez annoter portent un badge 🖍️. Les images GIF et SVG ne peuvent
  pas être annotées.
- **Depuis la visionneuse.** Ouvrez une image, depuis un message ou depuis
  **📁 Browse files**, et cliquez sur **🖍️ Annotate** (Annoter). Le bouton
  n’existe pas pour les GIF et SVG, ni dans une vue partagée.

Un éditeur intitulé *Annotate image* (Annoter l’image) s’ouvre par-dessus la
page et affiche l’image. Ses boutons ne portent que des icônes ; les noms
ci-dessous sont leurs libellés d’accessibilité.

| Commande | Ce qu’elle fait |
|---|---|
| Quatre couleurs | Jaune (par défaut), rouge, vert, bleu. |
| Trois épaisseurs | Fine, moyenne (par défaut), épaisse. L’épaisseur est une fraction du plus grand côté de l’image : un trait a donc le même aspect sur une capture de téléphone et sur une grande capture. |
| ↩️ **Undo** (Annuler) | Annule le dernier trait ou le dernier effacement. |
| 🗑️ **Clear all** (Tout effacer) | Retire tous les traits. Undo les fait revenir. |
| ✅ **Accept** (Accepter) | Enregistre. Désactivé tant que vous n’avez rien dessiné. |
| ✖ | Ferme sans enregistrer. Demande *Discard annotations?* (Abandonner les annotations ?) si vous avez dessiné quelque chose. La touche Escape fait de même. |

Les traits sont translucides : le texte sous une marque reste lisible. Un appui
laisse un point.

**Tactile.** Un doigt dessine. Un deuxième doigt passe au zoom par pincement et
abandonne le trait commencé. Touchez deux fois pour zoomer et touchez de
nouveau deux fois pour ajuster l’image à l’écran. **Souris.** Un glisser avec le
bouton gauche dessine, la molette zoome, et un glisser avec le bouton droit ou
celui du milieu déplace la vue. Un double-clic zoome.

<a id="annotate-saving"></a>

### Enregistrement

**Accept** aplatit les traits dans un PNG à la taille réelle de l’image, nommé
comme `screenshot-annotated.png` (le nom d’origine, puis `-annotated.png`).
L’original n’est jamais modifié. La copie passe ensuite par les mêmes étapes
que n’importe quelle pièce jointe : une copie volumineuse est donc réduite
avant l’envoi.

- Lancée depuis la zone de saisie, la copie annotée remplace cette pièce
  jointe et est envoyée.
- Lancée depuis la visionneuse, la copie annotée est ajoutée à la zone de
  saisie comme nouvelle pièce jointe, et envoyée, pour votre prochain message.
  Le message déjà envoyé reste tel quel. Si la zone de saisie est pleine,
  l’éditeur reste ouvert pour que vous puissiez libérer un emplacement et
  accepter de nouveau.

Si l’image ne peut pas être ouverte ou enregistrée, un bref avis l’indique,
*Could not open the annotation editor* (Impossible d’ouvrir l’éditeur
d’annotations) ou *Could not save annotations* (Impossible d’enregistrer les
annotations), et l’éditeur reste tel quel.

<a id="generated-images"></a>

## Images générées

Dans un chat OpenAI Image, les réponses sont des images générées par le
modèle. Elles sont décrites sur [OpenAI et OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image).
<kbd>Ajouté en 0.9.25</kbd> Pendant qu’une image se crée, sa bulle affiche un minuteur et
deux aperçus avant l’image terminée, et la ligne de la réponse se termine par ce
qu’a coûté le turn ; voir [Pendant que l’image se crée](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-progress)
et [Ce que coûtent les turns d’image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-costs).

<a id="gallery"></a>

## La galerie de médias <kbd>Ajouté en 0.9.25</kbd>

La galerie montre les images et les vidéos que les conversations ont produites
ou reçues, en grille, et les autres fichiers joints en liste. On y entre de
deux façons :

- **L’onglet 🖼️ Media** (Médias) d’une conversation. Ouvrez la [boîte de
  dialogue 🧠](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) : elle a maintenant deux
  onglets, **🧠 Context** (Contexte), sur lequel elle s’ouvre toujours, et
  **🖼️ Media**, avec le nombre d’images et de vidéos de la conversation sur
  l’onglet.
- **La vue 🖼️ Media** de tout le relais. Choisissez **🖼️ Media** dans le
  [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu), qui la propose avec ou sans
  conversation ouverte. Elle prend la place de la conversation, comme la
  [Boîte de réception](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29), sans la zone de
  saisie ; sur un ordinateur, la barre latérale reste. Le bouton retour, **🖼️
  Media** de nouveau, ou le choix d’une conversation la quitte.

<a id="gallery-grid"></a>

### Ce qu’elle montre

**Media** est une grille de vignettes carrées sous des en-têtes de mois, les
plus récentes d’abord, trois colonnes sur un téléphone. Une vidéo porte ▶ et se
lit dans la visionneuse. Un badge dans le coin de chaque vignette dit d’où elle
vient :

| Badge | Provenance |
|---|---|
| 👤 | Vous : un envoi, ou une image jointe avec `@file:` |
| 🤖 | Un agent, qui a mis l’image dans une réponse |
| ✨ | Un [chat OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image), qui l’a générée |
| 🌐 | Un autre site : une image ou une vidéo qu’un agent a liée depuis le web. <kbd>Ajouté en 0.9.33</kbd> Elle n’est pas chargée : la vignette est un espace réservé avec le nom du site, comme le chat affiche un lien |

**Files** (Fichiers) liste les fichiers envoyés qui ne sont ni des images ni des
vidéos : PDF 📄, audio 🎵 et autres fichiers 📎, chacun avec sa taille, sa date
et sa conversation.
<kbd>Ajouté en 0.9.27</kbd> Un fichier qu’un message nomme par son chemin, comme un texte ou un
PDF, s’ouvre depuis le chat, pas d’ici ; la galerie ne sert un tel fichier que
comme image ou vidéo.

Les conversations archivées sont incluses, leurs vignettes estompées. La
galerie charge 60 éléments à la fois, et plus au défilement ou avec **Load
more** (Charger plus). Sans rien à montrer, elle dit `No pictures or videos
yet.`, `No files yet.` ou, avec des filtres, `Nothing matches these filters.`

<a id="gallery-sources"></a>

### Ce qu’elle recueille

- Les fichiers que vous avez envoyés ou joints à un message, et les images que
  vous avez nommées avec `@file:`.
- Les images et les vidéos qu’un agent a mises dans une réponse sous forme
  d’[image Markdown](#media-in-replies) : un fichier sur la machine du relais,
  un lien `http` ou `https`, ou une image `data:`. Le Markdown dans le code en
  ligne et les blocs de code ne compte pas, puisque le chat l’affiche comme du
  code.
- Les images des chats OpenAI Image.

Les images qu’un agent a seulement lues ou écrites avec ses outils, sans les
montrer dans une réponse, ne sont pas recueillies, pas plus que les aperçus d’un
turn d’image en cours. C’est l’extension du nom qui décide si un fichier est une
image, une vidéo ou de l’audio, comme dans une réponse.

- **Une seule fois.** Une image présente dans plusieurs messages apparaît une
  fois, à son message le plus récent.
- **Fichiers manquants.** Un fichier de la machine du relais qui a été supprimé
  ou déplacé est laissé de côté, de même qu’un fichier qui n’est plus ce que dit
  son nom, comme un `.png` qui n’est pas une image. Sous la grille, une ligne
  les compte : `2 missing files are not shown.` Un fichier dont le lecteur ne
  répond pas en 1,5 seconde, un lecteur réseau hors ligne par exemple, compte
  comme manquant pour cette page.

<a id="gallery-filters"></a>

### Filtres

La vue **🖼️ Media** a des filtres ; l’onglet d’une seule conversation n’en a
pas.

| Filtre | Options |
|---|---|
| Puces | **All** (Tout), **Mine** (Les miens ; 👤), **Agent** (🤖), **Generated** (Générées ; ✨) |
| Fournisseur | **All providers** (Tous les fournisseurs), ou un fournisseur |
| Session | **All sessions** (Toutes les sessions), ou une conversation, avec son nombre, et *(archived)* après une archivée |
| **Hide archived** (Masquer les archivées) | Laisse de côté les conversations archivées |
| Recherche | *Search name, alt text, session* : le nom du fichier, la description qu’un agent a donnée à l’image et le titre de la conversation |

<a id="gallery-open"></a>

### Ouvrir une image

Un appui ouvre l’image ou la vidéo dans la [visionneuse](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29#gallery),
en plein écran. Balayez, ou utilisez les touches fléchées, pour parcourir toute
la galerie ; la visionneuse charge la suite quand vous arrivez au bout, et son
compteur affiche par exemple `60 / 60+` tant qu’il en reste. Sa légende nomme la
conversation, la date et qui l’a envoyée, et *in 3 messages* pour une image
présente plusieurs fois.
<kbd>Ajouté en 0.9.33</kbd> Un élément 🌐 ouvre une carte au lieu de l’image : **Open on
*site*** (Ouvrir sur *site*) ouvre son adresse dans un nouvel onglet (seules les
adresses `http` et `https` sont des liens), et **Copy link** (Copier le lien) la
copie.

- **Open in session** (Ouvrir dans la session) ferme la galerie et saute au
  message d’où vient l’image.
- **Copy path** (Copier le chemin) copie l’emplacement d’un fichier sur la
  machine du relais, et **Copy link** (Copier le lien) l’adresse d’une image du
  web. Les envois, les images générées et les images `data:` n’ont ni l’un ni
  l’autre.

Depuis l’onglet 🖼️ Media, la visionneuse s’ouvre au-dessus de la boîte de
dialogue 🧠, et [🖍️ Annotate](#annotate) y fonctionne comme depuis un message.

<a id="gallery-index"></a>

### Qui la voit, et comment elle se remplit

- **Vous seul.** La galerie est réservée au propriétaire du relais. Un [lien
  partagé en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) n’a pas de 🖼️ Media,
  et aucun agent ne peut la lire via `relay_tool`, ni sur ce relais ni sur un
  relais appairé.
- **Seulement ce qu’un message a nommé.** La galerie ne sert un fichier que par
  son entrée dans l’index, donc seulement un fichier auquel un message a fait
  référence. Elle revérifie le chemin à chaque requête, et ne sert pas une image
  ou une vidéo locale dont les premiers octets ne correspondent pas à son nom.
- **L’index.** Le relais tient un index des médias dans sa [base de
  données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#database) et y ajoute un message
  quand il est écrit. Après la mise à jour vers 0.9.25, il indexe les anciens
  messages en arrière-plan, par petites tranches ; tant que ce n’est pas fini,
  la galerie montre ce qui est indexé et dit combien il en reste : `Indexing
  older messages… (1250 left)`.
- **Après une connexion perdue.** Les images à l’écran qui n’ont pas pu se
  charger pendant l’absence du relais se rechargent dès qu’il revient. Une image
  sortie du champ attend la prochaine reconnexion.

<a id="formulas"></a>

## Formules

Les mathématiques et la chimie sont mises en forme avec KaTeX, dans les
réponses et dans le raisonnement. Les formules chimiques utilisent `\ce{…}`,
de l’extension mhchem de KaTeX, que la page charge avec KaTeX. <kbd>Ajouté en 0.9.26</kbd>
Une formule n’est lue qu’à partir de ses délimiteurs, jamais devinée d’après le
texte d’une parenthèse ou d’un crochet.

<a href="https://oar.sh/assets/shots/maths-reply.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/maths-reply.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/maths-reply.fr.light.png?v=0.9.46" alt="Vue bureau d’OAR d’une réponse qui explique comment une recherche dans la documentation classe ses résultats : la formule BM25 en une équation centrée sur sa propre ligne, et ses termes en formules dans le texte sur trois puces"></picture></a>

| Vous écrivez | Résultat |
|---|---|
| `$E = mc^2$` ou `\(E = mc^2\)` | Formule en ligne, dans la ligne de texte. |
| `$$\int_0^1 x\,dx$$` ou `\[ … \]` | Formule centrée, sur sa propre ligne. |
| Un bloc de code avec le langage `math` <kbd>Ajouté en 0.9.26</kbd> | Une formule centrée, une fois le bloc fermé. |
| `$\ce{2H2 + O2 -> 2H2O}$` | Une équation chimique. |

Un bloc `math` délimité contient la formule seule :

~~~text
```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```
~~~

Une formule centrée s’ouvre par `$$` ou `\[` en début de ligne et va jusqu’à
la ligne qui se termine par `$$` ou `\]`, sur une ligne ou sur plusieurs.
<kbd>Ajouté en 0.9.26</kbd> Elle peut aussi s’ouvrir en fin de ligne, comme dans `So: $$`,
et se fermer sur une ligne à part. Au milieu d’une phrase, `$$x^2$$` sans
espace à l’intérieur est aussi une formule centrée. `\[ x^2 \]` sur une seule
ligne demande une espace à l’intérieur, aux deux bouts, où qu’il se trouve ; `\[x^2\]` sans elles est du
texte. Avant 0.9.26, tout `\[…\]` sur une seule ligne était une formule.

<kbd>Ajouté en 0.9.27</kbd> Un environnement que KaTeX rend comme formule centrée, écrit en début
de ligne sans `$$` autour, est une formule centrée jusqu’à la ligne qui
se termine par son `\end{…}` : `align`, `align*`, `equation`, `gather`, `alignat`,
`cases`, les matrices (`matrix`, `pmatrix`, `bmatrix`, `Bmatrix`, `vmatrix`,
`Vmatrix`, `smallmatrix`), `array`, `CD` et leurs variantes. Seuls ceux-là
comptent : `\begin{itemize}` ou `\begin{document}` est du texte, tout comme un `\begin`
au milieu d’une phrase. Avant 0.9.27, un tel environnement s’affichait brut et perdait ses
`\\`.

~~~text
\begin{align*}
  a &= b + c \\
  d &= e - f
\end{align*}
~~~

<kbd>Ajouté en 0.9.27</kbd> Un point, une virgule ou un guillemet fermant collé derrière une formule
en ligne reste sur la ligne de la formule.

<kbd>Ajouté en 0.9.27</kbd> `\def`, `\gdef` et `\newcommand` dans une formule valent pour les
formules suivantes du même message, dans l’ordre de lecture, et pour ce message
seulement. Redéfinir une des commandes propres à KaTeX est refusé, comme le fait KaTeX.

<kbd>Ajouté en 0.9.26</kbd> Un signe pour cent dans une formule d’une ligne est affiché,
comme dans `$50%$` ; en TeX, il ouvrirait un commentaire.

<kbd>Ajouté en 0.9.26</kbd> Le TeX entre simples parenthèses ou crochets n’est plus mis en
forme. Avant 0.9.26, une formule entre simples parenthèses était mise en forme
quand elle ressemblait à du TeX, de même que les lignes entre un `[` et un `]`
seuls qui utilisaient une commande TeX. Les réponses plus anciennes suivent
les nouvelles règles quand elles sont affichées de nouveau : un tel texte y
apparaît donc tel qu’il a été écrit.

<a id="dollars"></a>

### Signes dollar et prix

<kbd>Ajouté en 0.9.26</kbd> Un `$` seul n’ouvre une formule que là où les mathématiques
s’écrivent ainsi : au début du texte, ou après une espace, un crochet, une
accolade ou une parenthèse ouvrante, un guillemet, un trait d’union ou un caractère non ASCII,
comme celui d’un texte chinois ou japonais, et sans espace après lui. Le `$`
suivant la ferme, juste après la formule et avant une espace, une ponctuation,
un trait d’union, un caractère non ASCII, une balise HTML ou la fin ; `$n$th` fonctionne aussi. Une formule peut s’étendre
sur un saut de ligne.

Ainsi, des prix comme `it cost $5 and $9`, `$5/$10` et `$5 or 10$`, et des
variables shell comme `$HOME/$PATH` et `$(date)` restent du texte brut, et
`$x^2$` est une formule. `\$` est toujours un simple signe dollar.

<a id="not-formulas"></a>

### Ce qui reste du texte <kbd>Ajouté en 0.9.26</kbd>

- Tout ce qui est dans du code en ligne ou un bloc de code, sauf un bloc avec
  le langage `math`.
- Un chemin Windows comme `C:\Program Files\(x86)`.
- Les crochets échappés : `\[1\]`, `\[x\]` et `## \[Unreleased\]`.
- `$...$` avec rien d’autre que des points entre les signes.
- Un `$` ou `$$` qui n’est pas fermé. Une réponse qui arrive encore l’affiche
  comme du texte jusqu’à ce que le signe fermant arrive.
- Le TeX entre simples parenthèses ou crochets.
- Toutes les formules d’un message de plus de 100 000 caractères.

<a id="formula-errors"></a>

### Saisie invalide

Une formule que KaTeX ne sait pas lire ne casse pas la réponse. <kbd>Ajouté en 0.9.26</kbd>
Elle est affichée telle qu’elle a été écrite, dans la couleur normale du
texte. Avant 0.9.26, le texte source apparaissait dans la couleur d’erreur.

<a id="formulas-agents"></a>

### Ce qu’on dit aux agents <kbd>Ajouté en 0.9.26</kbd>

Une fois par session, l’agent apprend quelle notation
est rendue : `$…$` dans une phrase et `$$…$$` sur des lignes à part, `\(…\)`
et `\[…\]` aussi, que le TeX entre simples parenthèses ou crochets ne l’est
pas, et qu’un montant en dollars reste du texte. Ainsi, un modèle qui
écrirait du TeX entre simples parenthèses utilise `$…$` à la place. Claude, Claude API,
DeepSeek, Cursor, Grok, GitHub Copilot et OpenAI reçoivent cette note ;
Claude Cloud ne la reçoit pas. Le prompt
qu’affiche le fil de la conversation omet cette note. Une session dont le
worker a démarré avant la mise à jour vers 0.9.26 l’apprend quand elle reçoit
un nouveau worker.

<a id="code-blocks"></a>

## Blocs de code

Un bloc délimité avec un nom de langage est coloré. Sans nom, la coloration
devine le langage. Chaque bloc a un bouton **Copy** dans son coin supérieur
droit, <kbd>Ajouté en 0.9.26</kbd> dans une bande à part au-dessus de la première ligne,
pour qu’une longue ligne ne passe plus en dessous. Il ne copie que le code, et le libellé devient un instant **✓ Copied**
(Copié), ou **Copy failed** (Échec de la copie). Les longues lignes ne sont pas
renvoyées à la ligne : le bloc défile horizontalement.

<a id="links"></a>

## Liens

- Un lien vers une adresse web s’ouvre dans un nouvel onglet. La page qui
  s’ouvre n’a aucun accès à OAR.
- Un nom de fichier ou un chemin écrit en texte brut dans une réponse (pas dans
  du code en ligne ni dans un lien), avec l’extension d’un type de fichier
  connu comme `src/app.js`, devient un lien qui ouvre le fichier dans la [visionneuse](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29#links) de l’app au lieu d’un nouvel onglet.
- Seuls les liens `http`, `https` et `mailto` et les adresses internes à OAR
  sont conservés. Les autres types sont supprimés.

<a id="markdown"></a>

## Autres éléments Markdown

Les réponses utilisent le Markdown standard : titres, gras et italique, texte
barré, citations, listes à puces et numérotées, tableaux, filets horizontaux et
code en ligne. Les tableaux occupent toute la largeur du message. Le HTML dans
une réponse s’affiche sous forme de texte.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/media/">oar.sh/fr/docs/conversation/media/</a>. Les modifications faites ici sont écrasées.</sub>
