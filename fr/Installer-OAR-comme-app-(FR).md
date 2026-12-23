<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%B0%86-OAR-%E5%AE%89%E8%A3%85%E4%B8%BA%E5%BA%94%E7%94%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

L’interface web d’OAR est une Progressive Web App (PWA). Une fois installée, elle a sa propre icône
et sa propre fenêtre, et elle démarre sans la barre d’adresse ni les onglets du navigateur.
C’est la même interface web que celle qu’affiche le navigateur, servie par votre relais : il n’y a
rien d’autre à installer sur l’appareil, et le relais garde toutes les sessions.

<a id="needs"></a>

## Ce qu’il lui faut

L’installation, ainsi que les [notifications push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29), demandent un contexte sécurisé : le relais doit être
joint en HTTPS, ou via `localhost`. Un relais sur votre réseau à une simple adresse
`http` ne convient pas, et c’est la raison habituelle de mettre en place un tunnel
pour un téléphone : voir [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29),
[Tunnel SSH](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29) ou
[Proxy inverse](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29). Si et comment le
navigateur propose ensuite l’installation relève des règles du navigateur.

<a id="install"></a>

## L’installer

Ouvrez le relais dans le navigateur de l’appareil et connectez-vous d’abord (voir
[Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#open)). Ensuite :

| Appareil et navigateur | Comment |
|---|---|
| Android, Chrome | Ouvrez le menu du navigateur (**⋮**) et choisissez **Install app** (Installer l’application) ou **Add to Home screen** (Ajouter à l’écran d’accueil). Si Chrome indique que l’app est déjà installée, ouvrez-la depuis le lanceur ou désinstallez d’abord l’ancienne copie. |
| iPhone et iPad, Safari | Ouvrez le relais dans Safari, appuyez sur **Share** (Partager), puis choisissez **Add to Home Screen**. |
| Navigateurs de bureau | Ouvrez le menu du navigateur et choisissez **Install app** (ou **Add to Home screen**, là où le navigateur le formule ainsi). |

OAR a aussi son propre bouton **⬇**, à droite de l’en-tête de la
liste des conversations, à côté de **+ New Chat** (Nouveau chat) et **Status** (Statut) (sur un écran étroit, ouvrez la liste avec **☰**) :

- Quand le navigateur a proposé son invite d’installation, l’infobulle du bouton indique
  *Install app to home screen* (Installer l’app sur l’écran d’accueil). Appuyer dessus ouvre cette invite. Une fois que vous
  avez accepté, OAR affiche *Install accepted. The app will appear on your home
  screen.*, puis *App installed.* quand le navigateur le signale.
- Quand le navigateur n’en a proposé aucune, l’infobulle indique *Show install
  instructions* (Afficher les instructions d’installation), et appuyer sur le bouton affiche un message avec les étapes pour
  votre plateforme (iPhone et iPad, Android ou tout autre appareil), les mêmes que
  dans le tableau ci-dessus.

Le bouton est masqué dans l’app installée, ainsi que dans une [conversation
partagée](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29), où l’installation n’est pas proposée.

<a id="name"></a>

## Nom et icône

Le nom de l’app installée vient de **Settings → Relays → Relay name** (Réglages → Relais → Nom du relais) ; voir
[Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays). Il compte jusqu’à 60 caractères ;
tant qu’il est vide, l’app s’appelle `OAR`. Le libellé sous l’icône est le
premier mot du nom, ou ses 12 premiers caractères quand ce mot est plus long. C’est
aussi sous ce nom que les [relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) désignent
ce relais.

Le nom est enregistré sur le relais et servi dans le manifeste de l’app à chaque
navigateur et à chaque adresse : l’adresse LAN et une adresse de tunnel concordent donc. L’app
appartient à l’adresse depuis laquelle elle a été installée : un relais derrière un proxy inverse
sous un préfixe de chemin (`remotePath`, voir [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29))
est une app à part. Une nouvelle
installation utilise le nom en vigueur au moment où vous installez. Une app déjà
installée sur Android reçoit un nouveau nom par la mise à jour normale du manifeste de Chrome :
une invite de confirmation montre le nouveau nom, puis le libellé du lanceur change.
Ce que d’autres systèmes font d’un nom modifié dépend d’eux.

L’icône suit [**Theme**](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#theme) (Thème) : Day mode (Mode Jour) utilise l’icône claire et un fond de lancement
blanc, Night mode (Mode Nuit) l’icône sombre et un fond sombre. Après un changement de
thème, l’écran de lancement propre à l’app installée se met à jour quand le système actualise
l’app, ce qui peut prendre une journée sur Android.

Pour distinguer plusieurs relais sur un même appareil, installez chacun depuis sa propre adresse
et donnez à chacun un **Relay name** différent : chaque adresse est une app distincte avec
sa propre icône et son propre libellé.

<a id="sign-in"></a>

## Se connecter dans l’app

Le relais garde un navigateur connecté grâce à un cookie (voir
[Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#open)). Quand l’app installée
n’a pas de connexion valide, elle affiche la boîte de connexion, **Enter your access token to
connect** (Saisissez votre token d’accès pour vous connecter). Collez le [token](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#token) dans le champ **Access token** (Token d’accès) et appuyez sur **Connect** (Se connecter). <kbd>Ajouté en 0.9.27</kbd> La boîte est un formulaire : votre
gestionnaire de mots de passe peut donc la remplir. Pour connecter l’app sans le token, créez un
lien sur un navigateur déjà connecté, sous **Settings → Security → Sign in
another device** (Réglages → Sécurité → Connecter un autre appareil), et ouvrez-le dans l’app ; voir
[Connecter un autre appareil](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device). Un nouveau token du relais
ne déconnecte pas l’app : chaque navigateur et chaque app installée a sa propre session,
que **Settings → Security** liste.

<a id="behaviour"></a>

## Comportement de l’app

<a id="back"></a>

### Bouton et geste retour

Le bouton ou le geste retour du système ne ferme jamais l’app installée d’un coup. Retour
ferme la visionneuse de fichiers ouverte (<kbd>Ajouté en 0.9.9</kbd>) ou la visionneuse de subagent.
<kbd>Ajouté en 0.9.21</kbd> Il ferme aussi un menu ouvert, une boîte de dialogue, les
réglages du chat de la zone de saisie ou la liste des conversations, puis
remonte les conversations que vous avez ouvertes ; sur un téléphone, le retour
depuis la première affiche la liste des conversations. Voir
[Précédent et suivant](https://github.com/oar-sh/oar/wiki/Pr%C3%A9c%C3%A9dent-et-suivant-%28FR%29). Quand il n’y a plus
rien vers quoi revenir, l’app affiche *Press back
again to close the app* ; un second appui, sans toucher l’app entre-temps,
la ferme. La
visionneuse de fichiers est décrite sous [Retour sur un téléphone et dans l’app
installée](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29#back), la visionneuse de subagent sous
[La visionneuse de subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29#viewer).

Avant que vous ne touchiez l’app pour la première fois, le navigateur laisse le retour quitter l’app, et une page ne peut pas
changer cela. Dans un onglet de navigateur, le bouton retour reste celui du navigateur.

<a id="fullscreen"></a>

### Plein écran

L’app s’ouvre dans sa propre fenêtre autonome. Sur un écran étroit, elle demande aussi
le plein écran au système dès que vous la touchez pour la première fois, là où le système le permet.
Le propre bouton d’installation **⬇** d’OAR et son bouton plein écran sont masqués dans l’app.
La page utilise tout l’écran, encoche comprise, et garde son en-tête sous la
zone de sécurité supérieure.

<a id="background"></a>

### Retour depuis l’arrière-plan

Un bref changement d’app ne change rien : l’app garde sa connexion au relais
pendant 45 secondes après son passage en arrière-plan. Ensuite, elle ferme la
connexion. Quand vous revenez, elle se reconnecte
aussitôt et relit la liste des conversations et la conversation en cours, la liste
des modèles, l’état des workers de session, ainsi que les [questions](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) et [tableaux de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) ouverts : ce qui s’est passé pendant votre absence
apparaît sans que vous ayez rien à faire. Il en va de même quand l’appareil revient
en ligne ou sort de veille. Tant que le relais est injoignable, la [pastille d’état](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#status-dot)
à gauche de l’en-tête de la liste des conversations est grise et son infobulle indique *Web
relay unreachable* (Relais web injoignable) ; l’app continue d’essayer.

Tant que l’app est au premier plan, elle le signale au relais, et le relais n’envoie
de notifications push que lorsqu’aucun appareil n’a l’app au premier plan.

<a id="updates"></a>

## Mises à jour

L’interface web est servie par le relais : une mise à jour d’OAR sur l’hôte du relais
change donc aussi l’interface. L’app installée garde une copie de son shell, mais charge d’abord la page et ses
scripts depuis le relais chaque fois qu’elle peut le joindre. Quand elle démarre et trouve
une version plus récente, elle y passe sans vous demander ; si cela échoue une fois, elle
supprime son shell stocké et recharge. Vous n’avez pas à réinstaller.

<a id="limits"></a>

## Limites

- Hors ligne, l’app peut ouvrir son shell stocké, mais tout ce qui a besoin du
  relais ne fonctionne pas : les conversations, l’explorateur de fichiers, l’envoi d’un message. Les
  appels de l’app au relais ne sont jamais stockés.
- L’installation demande le contexte sécurisé décrit sous
  [Ce qu’il lui faut](#needs).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/devices/install-as-app/">oar.sh/fr/docs/devices/install-as-app/</a>. Les modifications faites ici sont écrasées.</sub>
