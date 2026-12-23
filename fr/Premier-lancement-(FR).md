<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/First-run) · [Deutsch](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Une fois la commande `oar` installée (voir
[Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29)), trois choses vous séparent
d’une conversation : le relais a besoin d’une config (un port et qui peut le
joindre) et d’un [token du relais](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#token), il doit tourner, et votre navigateur doit se connecter avec
le token. Cette page les parcourt dans cet ordre.

<a id="setup"></a>

## Configuration

`oar setup` écrit le fichier de config, [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29), dans le dossier d’état d’OAR
(`~/.oar` sous macOS et Linux, `%APPDATA%\oar` sous Windows ; la [variable
d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29) `OAR_STATE_ROOT` le déplace). Il règle trois choses, et sous Windows aussi le démarrage automatique :

| Réglage | Signification | Valeur par défaut d’une nouvelle config |
|---|---|---|
| Token du relais | Le secret avec lequel vous connectez un navigateur. <kbd>Ajouté en 0.9.27</kbd> Il ne fait pas partie de la config : le relais n’en garde que le hash. | Un token aléatoire, généré pour vous et affiché une seule fois. |
| Accès | *This machine only* (cette machine uniquement), ou *LAN* (les autres appareils de votre réseau). | Cette machine uniquement. |
| Port | Le port sur lequel le relais écoute. | 3333, ou le premier port libre à partir de 3333. |
| Démarrage automatique (Windows) | <kbd>Ajouté en 0.9.15</kbd> Si le relais démarre tout seul : à l’ouverture de session, au démarrage avant que quiconque ne se connecte, ou pas du tout. Ne fait pas partie de la config. | Le mode en vigueur ; désactivé sur une nouvelle installation. |

L’installateur pour macOS et Linux a déjà exécuté `oar setup --defaults
--start` pour vous : un relais tourne donc avec ces valeurs par défaut, et
l’installateur a affiché son adresse. L’installateur Windows se termine en
exécutant `oar setup`, qui pose les questions ci-dessous mais ne démarre pas le
relais : exécutez ensuite `oar start`. Après un `npm install -g` manuel,
exécutez vous-même `oar setup`, puis `oar start`.

Dans un terminal, `oar setup` pose trois questions et affiche chaque fois la
valeur actuelle, qu’Enter conserve. <kbd>Ajouté en 0.9.15</kbd> Sous Windows, il en pose une
quatrième, sur la façon dont le relais démarre ([Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows)) :

```text
New relay token? The current one stops working.
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

*At boot* (Au démarrage) demande une confirmation d’administrateur sur le PC ;
une invite refusée ne change rien, et setup écrit quand même la config.

<kbd>Ajouté en 0.9.27</kbd> La question du token ne vient que si un token existe. Un oui vous demande
de taper `NEW`. Un nouveau token n’est affiché qu’une fois, à la fin, dans l’adresse de
connexion et sur une ligne à part :

```text
[oar] Relay token (shown once, keep it in your password manager): oaro1_…
```

Gardez-le dans votre gestionnaire de mots de passe : aucun fichier ne le contient ensuite. Setup lancé
sans terminal (par un service ou un script) n’affiche aucun token ; exécutez alors
`oar setup --new-token` dans un terminal sur l’hôte du relais pour en obtenir un que vous pouvez
voir.

Le port choisi doit être libre. Setup n’accepte pas un port qu’occupe un autre
programme, ni, sous WSL, un port qu’occupe Windows : avec `--port`, il
s’arrête, et à la question, il la repose. Le relais de cette même installation
peut garder son propre port.

Setup accepte aussi des options. Donnez l’une quelconque des options `--port`, `--lan`, `--local`,
`--new-token` ou `--autostart`, et setup ne pose plus aucune question ; ce que vous n’avez pas donné garde
sa valeur actuelle.

| Option | Ce qu’elle fait |
|---|---|
| `--port <port>` | Utilise ce port (un nombre de 1 à 65535). |
| `--lan` | Rend le relais joignable depuis les autres appareils de votre réseau. |
| `--local` | Réserve le relais à cette seule machine. Incompatible avec `--lan`. |
| `--new-token` | Remplace le token du relais. <kbd>Ajouté en 0.9.27</kbd> Il lui faut un terminal et il vous demande de taper `NEW` ; l’ancien token cesse de fonctionner, les navigateurs connectés le restent, les agents continuent. |
| `--autostart signin\|boot\|off` | <kbd>Ajouté en 0.9.15</kbd> Change la façon dont le relais démarre tout seul, comme le fait [`oar autostart`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#autostart). Installations globales uniquement. |
| `--defaults` | Ne pose aucune question. Une config existante est conservée telle quelle ; une nouvelle est réglée sur cette machine uniquement et sur le premier port libre à partir de 3333. |
| `--start` | Démarre aussi le relais et, sous Linux avec une session utilisateur systemd, installe le service qui le démarre à chaque connexion. L’installateur l’utilise. |
| `--migrate-from <dir>` | Pour un ancien checkout git d’OAR, d’avant le changement de nom : copie l’état du relais du checkout situé dans `<dir>` vers le dossier d’état d’OAR. Le checkout n’est jamais modifié. L’option est refusée tant qu’un relais tourne encore depuis ce checkout. Elle s’exécute chaque fois que vous nommez un dossier : pour un dossier déjà repris, elle se contente de le signaler, et un dossier sans rien à reprendre est une erreur. Voir [Déplacer une ancienne installation](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#migrate). |

Quand un relais tourne et que vous changez le token, le port ou l’accès, setup
le redémarre pour que la modification prenne effet. Dans un terminal, il
demande d’abord *The relay is running. Restart it now to apply the change?* (Le relais tourne. Le redémarrer maintenant pour appliquer la modification ?) ;
avec `--defaults`, ou sans terminal, il redémarre aussitôt. Si vous répondez
non, le relais en cours garde ses anciens réglages jusqu’à `oar restart`.

À la fin, setup affiche l’adresse du relais, et un QR code quand un téléphone
peut le joindre (voir [Depuis un téléphone](#phone)).

<a id="start"></a>

## Démarrer et arrêter

Exécutez `oar` sans argument dans un terminal pour obtenir un [menu](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#menu) : un en-tête avec
l’état du relais (en marche ou arrêté, version, adresse, port, accès, service)
et une entrée par commande. Utilisez les flèches ou un chiffre, puis Enter ; `q`
quitte. Hors d’un terminal, `oar` affiche à la place l’état et l’aide.

Les commandes dont vous avez besoin en premier :

| Commande | Ce qu’elle fait |
|---|---|
| [`oar start`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#start) | Démarre le relais en arrière-plan et affiche son adresse. Un relais qui tourne déjà n’est pas touché. |
| [`oar status`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#status) | Indique si le relais tourne, sur quel port et avec quel accès. Son code de sortie vaut 0 quand le relais tourne et 3 sinon. |
| [`oar url`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#url) | Affiche de nouveau l’adresse, sans le token, et un QR code là où un téléphone peut l’utiliser. `oar url --sign-in` affiche un lien de connexion à usage unique. |
| [`oar stop`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#stop) | Arrête le relais. Il attend qu’aucun turn ne soit en cours. |
| [`oar restart`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#restart) | Le redémarre, en attendant lui aussi la fin des turns en cours. |

`oar start` affiche des lignes comme celles-ci :

```text
[oar] Relay URL: http://localhost:3333/
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

<kbd>Ajouté en 0.9.27</kbd> L’adresse ne contient pas de token : le relais n’en garde que le hash.
Seul `oar setup` met dans l’adresse un token qu’il vient de créer, une seule fois, et
cette adresse est un mot de passe. Avec l’accès réglé sur cette machine uniquement, une ligne le signale et indique les
deux moyens de joindre le relais depuis un téléphone : l’accès LAN ou un tunnel.

<a id="open"></a>

## Ouvrir le relais

Ouvrez l’adresse affichée dans un navigateur sur la machine qui fait tourner le
relais. Le relais affiche une boîte de connexion qui indique
**Enter your access token to connect** (Saisissez votre token d’accès pour vous connecter).
Collez le token du relais et appuyez sur **Connect** (Se connecter) ; un token erroné affiche *Invalid
token* (Token non valide). Une adresse avec `?token=`, telle que `oar setup` l’affiche avec un nouveau token,
vous connecte sans la boîte, et la barre d’adresse ne montre plus le token.

<kbd>Ajouté en 0.9.27</kbd> La connexion donne au navigateur une session à lui, gardée dans un
cookie HttpOnly, et non le token. Elle dure 30 jours après sa dernière utilisation, et
**Settings → Security** (Réglages → Sécurité) liste chaque navigateur connecté. Voir
[Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions).

<a id="phone"></a>

### Depuis un téléphone

Pour un téléphone ou un autre ordinateur sur le même réseau, activez l’accès
LAN :

```bash
oar setup --lan
```

Si le relais tourne, setup le redémarre (dans un terminal, il demande d’abord).
Il affiche une adresse avec l’adresse réseau de votre machine à la place de
`localhost`, accompagnée d’un QR code. Scannez-le avec le
téléphone. `oar url` affiche plus tard la même adresse et le même code. Le QR
code n’apparaît que si le relais a l’accès LAN et que la machine a une adresse
réseau ; avec l’accès LAN activé et sans adresse réseau, la commande le signale. Sous WSL avec son réseau par défaut, l’adresse est interne à WSL et les autres
appareils ne peuvent pas la joindre, donc setup n’affiche pas de code : utilisez
un tunnel, ou passez WSL en réseau en miroir (`networkingMode=mirrored` dans `.wslconfig`).

L’adresse est en `http` simple. Au-delà de votre propre réseau, utilisez l’un
des tunnels d’OAR, qui ajoutent HTTPS (voir [Depuis l’extérieur de votre réseau](#outside)).

<kbd>Ajouté en 0.9.27</kbd> Pour connecter le téléphone sans taper le token, ouvrez
**Settings → Security → Sign in another device** (Réglages → Sécurité → Connecter un autre appareil) sur un navigateur déjà
connecté, appuyez sur **Make a sign-in link** (Créer un lien de connexion), puis sur **Show QR code** (Afficher le QR code), et scannez-le avec le
téléphone. Dans un terminal sur l’hôte du relais, `oar url --sign-in` affiche un tel lien
et son QR code. L’un comme l’autre ne fonctionne qu’une fois, pendant 10 minutes. Voir
[Connecter un autre appareil](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device).

<a id="lost-token"></a>

### Si vous perdez le token

<kbd>Ajouté en 0.9.27</kbd> Aucun fichier ne contient le token : rien ne peut donc l’afficher de nouveau. Depuis un
navigateur encore connecté, utilisez **Settings → Security** : **Sign in
another device** pour un appareil de plus, ou **Generate new relay token** (Générer un nouveau token du relais). Sans
navigateur connecté, exécutez `oar setup --new-token` dans un terminal sur l’hôte du
relais : tapez `NEW`, et il affiche une fois un nouveau token et redémarre le relais.
Les navigateurs encore connectés le restent.

<a id="first-look"></a>

## Le premier coup d’œil

Le premier écran est la vue de conversation vide. Ce qu’elle indique dépend du
relais :

- **Set up a provider** (Configurer un fournisseur), quand aucun fournisseur
  n’est prêt. Elle propose **Open Settings** (Ouvrir les réglages) et
  **+ New chat** (Nouveau chat). Chaque fournisseur s’active sous
  **Settings → Providers** (Réglages → Fournisseurs). <kbd>Ajouté en 0.9.30</kbd> Un
  nouveau relais ne démarre avec GitHub Copilot activé que si la Copilot CLI
  est installée et a été lancée une fois à son premier démarrage ; Copilot a besoin de cette CLI
  connectée sur l’hôte du relais, et <kbd>Ajouté en 0.9.28</kbd>
  **Settings → Providers → Copilot** (Réglages → Fournisseurs → Copilot) peut
  l’installer. [Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29)
  indique ce qu’il faut à chacun.
- **Start your first chat** (Démarrez votre premier chat), quand un fournisseur
  est prêt. **+ New chat** est le bouton principal.

**⚙️ Settings** se trouve dans le menu `︙` en haut d’une conversation, et
l’écran vide a aussi un bouton pour y accéder. Sur un écran étroit, le bouton
**☰** affiche la liste des conversations.

**+ New Chat** dans la barre latérale ouvre la boîte de dialogue où vous
choisissez le fournisseur, le modèle et le dossier de travail. [Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29)
la décrit champ par champ.

<a id="service"></a>

## Le garder en marche

`oar start` fait tourner le relais jusqu’à ce que vous l’arrêtiez ou que la
machine redémarre. Pour le démarrer à chaque connexion, [`oar service install`](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29) met cela en place sous Linux avec une
session utilisateur systemd et sous Windows ; le menu a une entrée pour cela. <kbd>Ajouté en 0.9.15</kbd> Sous
Windows, `oar autostart boot` le démarre plutôt au démarrage de la machine,
avant que quiconque ne se connecte. Ce n’est pas encore disponible
sous macOS : démarrez-y le relais avec `oar start`.

<a id="outside"></a>

## Depuis l’extérieur de votre réseau

OAR prend en charge des tunnels intégrés pour joindre le relais depuis
l’extérieur de votre réseau en HTTPS : un [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29)
ou un [tunnel SSH](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29). Lisez d’abord
[Ce qu’OAR expose](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29).

<a id="troubleshooting"></a>

## S’il ne démarre pas

| Ce que vous voyez | Que faire |
|---|---|
| `Port 3333 is in use by another program (or by a relay with another token).` venant de `oar start` | Un autre programme utilise le port, ou un relais avec un ancien token tourne encore. Le message suggère `oar setup --port <port>`. |
| `Port 3333 is held by another program, or by a relay with another token.` venant de `oar status`, `oar stop` ou `oar restart` | Même cause. `oar stop` et `oar restart` ajoutent une seconde ligne quand un relais de cette installation semble tourner, avec son identifiant de processus : redémarrez-le depuis son interface web, avec **🌄 Restart web relay** (Redémarrer le relais web) dans le menu `︙`, ou mettez fin à ce processus, puis exécutez `oar start`. `oar status` ne donne pas cette indication. |
| `Port 3333 is in use by another program.` venant de `oar setup` | Même cause. Setup demande un autre port ou, avec `--port`, vous dit d’en choisir un. |
| `The relay did not come up — see …/server-err.log` | Le relais a démarré puis s’est arrêté. Le message nomme le fichier journal dans le dossier `logs` d’OAR ; lisez-en les dernières lignes. `oar doctor` affiche l’installation, le dossier d’état et la config utilisés. |
| Un serveur que vous avez lancé à la main s’arrête aussitôt avec *Relay already running* (Le relais tourne déjà) ou *Relay appears to be owned by another live process* (Le relais semble appartenir à un autre processus actif) | Un seul relais peut tourner par dossier de données. Le message apparaît dans ce terminal, ou dans le `server-err.log` quand `oar` l’a démarré, et nomme l’identifiant de processus du relais qui détient le verrou ainsi que le fichier de verrou. <kbd>Ajouté en 0.9.14</kbd> Il se termine par la marche à suivre (`oar stop, or end process <pid>`), et le relais s’arrête avec le code 78. Arrêtez ce relais avec `oar stop`, puis relancez. Voir [Un seul relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock). |
| WSL : le navigateur sous Windows affiche une autre page, ou refuse le token | Avec le réseau par défaut de WSL, un port peut être libre dans la distribution alors qu’un programme Windows écoute dessus, et `localhost:<port>` dans un navigateur Windows joint alors ce programme. `oar setup` choisit un port libre des deux côtés, et `oar status`, `oar start` et `oar doctor` avertissent quand Windows occupe le port. Choisissez-en un autre avec `oar setup --port <port>`. |
| *Invalid token* dans la boîte de connexion | Utilisez le token de votre gestionnaire de mots de passe. Après un nouveau token, les anciens tokens et les anciennes adresses `?token=` cessent de fonctionner. Vous l’avez perdu ? Voir [Si vous perdez le token](#lost-token). |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | Vous avez changé le token, le port ou l’accès pendant que le relais tournait. `oar restart` les applique. |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/getting-started/first-run/">oar.sh/fr/docs/getting-started/first-run/</a>. Les modifications faites ici sont écrasées.</sub>
