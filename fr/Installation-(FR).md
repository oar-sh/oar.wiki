<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Install) · [Deutsch](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR est un relais que vous faites tourner sur votre propre machine. L’installer
place la commande `oar` sur cette machine. Sous macOS et Linux, une seule ligne
fait tout le travail : elle trouve ou télécharge Node.js, installe OAR, écrit la
config et démarre le relais. Sous Windows, l’installateur a besoin que Node.js
soit déjà là, et vous pouvez toujours installer avec npm ou depuis un checkout git.

<a id="requirements"></a>

## Prérequis

| Prérequis | Nécessaire pour | Remarques |
|---|---|---|
| macOS, Linux, Windows ou WSL | l’hôte du relais | L’installateur macOS et Linux peut télécharger Node.js pour les processeurs x64 et arm64. WSL utilise l’installateur Linux. <kbd>Ajouté en 0.9.23</kbd> Sous Linux, glibc 2.34 ou plus récent, par exemple Debian 12, Ubuntu 22.04 ou RHEL 9 ; voir [Linux exige glibc 2.34](#glibc) |
| Node.js 22.13 ou plus récent | toujours | L’installateur macOS et Linux télécharge sa propre copie quand la vôtre manque ou est trop ancienne. L’installateur Windows se contente de vérifier |
| tmux (facultatif) | Linux et macOS | Les workers de session tournent dans des sessions tmux détachées. Sans tmux, ils tournent comme de simples processus en arrière-plan. Windows n’utilise jamais tmux |
| `cloudflared` (facultatif) | le [tunnel Cloudflare](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29) intégré | OAR n’en fournit pas ; installez-le vous-même |
| La CLI ou la clé d’un fournisseur (facultatif) | les chats avec ce fournisseur | Chaque fournisseur a sa propre connexion ; voir les [pages des fournisseurs](https://github.com/oar-sh/oar/wiki/Fournisseurs-%28FR%29) |
| Le registre npm, une fois par version de SDK d’agent | les chats Claude, Claude API, DeepSeek et Cursor | <kbd>Ajouté en 0.9.24</kbd> Le relais télécharge le SDK d’agent dont un tel chat a besoin quand vous configurez le fournisseur ou à sa première utilisation : environ 360–370 Mo pour Claude, 40–50 Mo pour Cursor. Voir [SDK d’agent](#agent-sdks) |
| Python 3, make et un compilateur C++ | uniquement sous Android avec Termux, ARM 32 bits et FreeBSD | <kbd>Ajouté en 0.9.23</kbd> [`oar build-native`](#build-native) s’en sert là pour compiler le binding SQLite. Sous Termux : `pkg install python clang make` |

Rien d’autre n’est nécessaire pour installer. Vous ajoutez les fournisseurs une
fois OAR lancé.

<a id="unix"></a>

## macOS et Linux

```bash
curl -fsSL oar.sh/install | sh
```

Vous pouvez d’abord lire le script sur [oar.sh/install](https://oar.sh/install).
Il a besoin de `curl` ou `wget`, et de `tar` quand il doit télécharger Node.js.
Il refuse de tourner en root : OAR s’installe par utilisateur, et rien n’a
besoin de root.

<a id="unix-steps"></a>

### Ce qu’il fait

1. Il regarde ce que la machine possède et affiche un plan : quel Node.js il
   utilise, où il installe OAR, ce qu’il écrit dans votre profil shell et
   comment le relais sera démarré.
2. Il demande `Continue? [Y/n]`. Enter ou `y` poursuit ; toute autre réponse ne
   change rien.
3. Il installe le paquet `@oar-sh/oar` (la dernière version, sauf si vous fixez
   une version ou un canal).
4. Il lance `oar setup --defaults --start` : il écrit la config (un accès pour
   cette machine uniquement, le premier port libre à partir de 3333, ou le port
   que vous fixez avec `OAR_PORT`), crée un token du relais et démarre le
   relais. Il affiche l’URL du relais et un QR code. <kbd>Ajouté en 0.9.27</kbd> Un nouveau token n’est affiché qu’une fois, dans
   cette adresse et sur une ligne à part : gardez-le dans votre gestionnaire de mots de passe,
   car aucun fichier ne le contient ensuite.
5. Il affiche la version, vous indique que le relais tourne et liste les
   commandes `oar`, `oar setup` et `oar doctor`.

<kbd>Ajouté en 0.9.23</kbd> Entre les étapes 3 et 4, il lance [`oar build-native`](#build-native),
qui n’a rien à faire là où un binding SQLite précompilé est fourni. Si la
compilation échoue, l’installateur s’arrête là et indique comment compiler le
binding. Une version fixée antérieure à 0.9.23 n’a pas cette commande, et
l’installateur saute l’étape.

Sous Linux avec une session utilisateur systemd, le relais est démarré comme
[service utilisateur systemd](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux), il revient donc après un redémarrage. Ailleurs (macOS, conteneurs, WSL
sans systemd), il est démarré en arrière-plan, et `oar start` le relance après
un redémarrage de la machine.

<a id="unix-where"></a>

### Où il installe

Lequel des trois cas s’applique dépend du Node.js présent sur la machine.

| La machine a | Ce que fait l’installateur |
|---|---|
| Node.js 22.13 ou plus récent, et un dossier npm global où vous pouvez écrire (nvm, fnm, Homebrew, un préfixe utilisateur) | Lance `npm install -g`, comme vous le feriez à la main |
| Node.js 22.13 ou plus récent, mais un dossier npm global qui exige root (un paquet de distribution ou NodeSource) | Installe le paquet dans `~/.oar/npm` avec votre Node.js et place une commande `oar` dans `~/.local/bin`. Votre configuration npm n’est pas modifiée |
| Pas de Node.js, un Node.js antérieur à 22.13, un Node.js sans npm, ou `OAR_NODE=private` | Télécharge le Node.js 24 actuel depuis nodejs.org dans `~/.oar/runtime/node` (somme de contrôle vérifiée, environ 30 Mo), installe avec lui le paquet dans `~/.oar/npm` et place une commande `oar` dans `~/.local/bin` |

Seul OAR utilise son propre Node.js. La commande `oar` de `~/.local/bin` place
ce Node.js en dernier dans `PATH`, de sorte qu’un Node.js à vous passe toujours
en premier dans les sessions du relais.

Dans les deux derniers cas, quand `~/.local/bin` n’est pas dans votre `PATH`,
l’installateur liste le changement dans son plan, puis ajoute une ligne de
commentaire (`# added by the OAR installer`) et une ligne `export PATH` au
fichier de démarrage de votre shell : `~/.zshrc` pour zsh, `~/.bash_profile`
pour bash sous macOS, `~/.bashrc` pour bash sous Linux, `~/.profile` sinon. Les
nouveaux terminaux trouvent `oar` ; dans le terminal actuel, lancez la ligne
`export PATH=...` que l’installateur affiche.

<a id="unix-options"></a>

### Options

Les flags se placent après `sh -s --`. Les variables se placent avant `sh`.

| Option | Effet |
|---|---|
| `--yes`, `-y` | Saute la question. Utilisez-le dans les scripts et la CI |
| `OAR_YES=1` | Identique à `--yes` |
| `OAR_VERSION=x.y.z` | Installe cette version au lieu de la dernière |
| `OAR_CHANNEL=beta` | Installe depuis le canal beta au lieu du canal stable. Toute autre valeur signifie stable. `OAR_VERSION` l’emporte sur lui |
| `OAR_PORT=n` | Fixe le port du relais dans la config |
| `OAR_NODE=private` | Utilise le Node.js propre à OAR dans `~/.oar/runtime/node` même quand le vôtre conviendrait |
| `OAR_DRY_RUN=1` | Affiche le plan et n’installe rien |

Tout autre flag arrête l’installateur avec `unknown option`.

```bash
curl -fsSL oar.sh/install | sh -s -- --yes
curl -fsSL oar.sh/install | OAR_VERSION=0.9.19 OAR_PORT=3400 sh
curl -fsSL oar.sh/install | OAR_DRY_RUN=1 sh
```

<a id="unix-again"></a>

### Le relancer

L’installateur peut être relancé à tout moment. Il réinstalle le paquet (la
dernière version, sauf si vous en fixez une), il sert donc aussi de mise à jour.
Il conserve une config existante, réutilise le Node.js propre à OAR s’il est
encore assez récent, réécrit le lanceur `oar` et n’ajoute les lignes `PATH` à
votre profil qu’une seule fois.

<a id="unix-no-tty"></a>

### Le lancer sans terminal

Passé par un pipe depuis `curl`, le script pose sa question sur le terminal.
Sans terminal, par exemple dans un job de CI, il s’arrête avec
`no terminal to ask on` et ne change rien. Passez `--yes` dans ce cas.

<a id="unix-limits"></a>

### Là où il s’arrête

- Il n’a pas de build Node.js pour les systèmes musl comme Alpine, ni pour
  d’autres processeurs que x64 et arm64. Installez vous-même Node.js 22.13 ou
  plus récent, puis relancez l’installateur.
- Si nodejs.org est injoignable, si un téléchargement ou une somme de contrôle
  échoue, ou si le Node.js téléchargé ne se lance pas, il s’arrête et n’installe
  rien.
- Les versions antérieures à 0.9.8 s’installent de la même façon, mais leur
  `oar setup` ne peut pas démarrer le relais. L’installateur se contente alors
  d’écrire la config et ne démarre pas le relais.

<a id="windows"></a>

## Windows

```powershell
irm oar.sh/install.ps1 | iex
```

Il faut PowerShell 5 ou plus récent, et Node.js 22.13 ou plus récent déjà
installé. Contrairement à l’installateur macOS et Linux, il ne télécharge pas
Node.js, ne demande pas de confirmation et ne démarre pas le relais. Il fait
ceci :

1. Vérifie que `node` et `npm` existent et que Node.js est assez récent.
2. Affiche le plan.
3. Lance `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   <kbd>Ajouté en 0.9.24</kbd> La version actuelle n’a besoin d’aucun `--allow-scripts` : la
   liste sert à une version plus ancienne fixée, et ses noms ne changent rien
   sur une version plus récente. <kbd>Ajouté en 0.9.23</kbd> Il lance ensuite [`oar build-native`](#build-native), qui n’a rien à faire
   sous Windows sur x64 et arm64, et s’arrête en cas d’échec.
4. Lance `oar setup`. Dans un terminal, il demande s’il faut créer un nouveau
   token du relais, l’accès (cette machine uniquement, ou LAN), le port et, <kbd>Ajouté en 0.9.15</kbd> comment le
   relais démarre : à l’ouverture de session, au démarrage avant que quiconque
   ne se connecte (une invite administrateur), ou pas du tout. Il écrit ensuite
   la config et affiche l’URL du relais.

Lancez ensuite `oar start` pour démarrer le relais ; le démarrage automatique
choisi le démarre à la prochaine ouverture de session ou au prochain démarrage.
[`oar autostart`](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows) change le mode plus
tard. La suite se trouve dans
[Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29).

| Option | Effet |
|---|---|
| `$env:OAR_VERSION = '0.9.19'` | Installe cette version au lieu de la dernière |
| `$env:OAR_CHANNEL = 'beta'` | Installe depuis le canal beta au lieu du canal stable |
| `$env:OAR_DRY_RUN = '1'` | Affiche le plan et n’installe rien |

Définissez la variable dans la même fenêtre PowerShell avant la commande.
L’installateur Windows n’a pas de `OAR_PORT` ; `oar setup` demande le port, ou
vous lancez `oar setup --port <port>`.

> [!NOTE]
> **PowerShell bloque les scripts**
>
> L’installateur appelle les shims `.cmd` de `npm` et `oar`, car la stratégie
> d’exécution par défaut de Windows PowerShell refuse les `.ps1`. Si votre
> stratégie est `Restricted` ou `AllSigned`, il vous le signale à la fin. Tapez
> `oar.cmd` au lieu de `oar`, ou autorisez une fois les scripts locaux :
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

Si l’installation réussit mais que `oar` est introuvable, ouvrez un nouveau
terminal, puis lancez `oar.cmd setup`.

<a id="npm"></a>

## npm

```bash
npm install -g @oar-sh/oar
oar setup
```

<kbd>Ajouté en 0.9.24</kbd> Le paquet occupe environ 50 Mo sous Linux x64, et aucune de ses
dépendances n’a de script d’installation, si bien que npm 12 n’a besoin d’aucun
`--allow-scripts`. Les SDK d’agent Claude et Cursor n’en font pas partie : le
relais télécharge celui dont un fournisseur a besoin à sa première utilisation ;
voir [SDK d’agent](#agent-sdks).

<kbd>Ajouté en 0.9.34</kbd> Le paquet contient un `npm-shrinkwrap.json`. Avec npm 11,
`npm install -g @oar-sh/oar` (aussi via les installeurs d’oar.sh et
`oar update`) installe exactement les versions avec lesquelles la version a
été testée, dépendances des dépendances comprises. npm 12 ignore ce fichier ;
les dépendances propres d’OAR y restent dans leurs versions exactes, et les
leurs arrivent dans les versions les plus récentes que leurs plages
autorisent, comme avant.

Une version plus ancienne a besoin que npm 12 autorise ses scripts
d’installation. 0.9.23 a besoin de `--allow-scripts=koffi`, et 0.9.22 ou
antérieure de la liste plus longue
`--allow-scripts=@oar-sh/oar,better-sqlite3,koffi` ; voir
[Revenir à 0.9.23](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-23). npm 10 et 11 acceptent le
flag et n’en ont pas besoin.

> [!WARNING]
> **Versions antérieures à 0.9.24 : jamais avec --ignore-scripts**
>
> `--ignore-scripts` saute tous les scripts d’installation. En 0.9.23, c’est celui
> de koffi, et jusqu’à 0.9.22 aussi celui du module SQLite natif, si bien que le
> relais ne peut pas démarrer, et la copie des données d’une version antérieure.

<a id="build-native"></a>

### Termux, ARM 32 bits, FreeBSD <kbd>Ajouté en 0.9.23</kbd>

better-sqlite3, le module SQLite d’OAR, fournit son binding pour Linux, macOS et
Windows sur x64 et arm64. Partout ailleurs, sous Android avec Termux, sur ARM
32 bits et sous FreeBSD, `oar build-native` le compile une fois dans le paquet
installé. Il faut Python 3, make et un compilateur C++. Dans Termux :

```sh
pkg install nodejs python clang make
npm install -g @oar-sh/oar
oar build-native
oar setup
```

La compilation prend quelques minutes. Un relais démarré sans le binding indique
la commande à lancer et s’arrête. Les mises à jour suivantes, avec le bouton
**Update** (Mettre à jour) ou `oar update`, compilent le binding d’elles-mêmes avant que le
relais ne redémarre ; voir [Mettre à jour depuis l’interface web](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#web).
<kbd>Ajouté en 0.9.33</kbd> `oar build-native` utilise le node-gyp fourni avec npm, ou un
node-gyp installé avec `npm install -g --ignore-scripts node-gyp` ; il n’en
télécharge aucun lui-même. Une mise à jour vérifie la présence de ces outils
avant d’installer quoi que ce soit, et refuse en indiquant quoi installer
lorsqu’un outil manque.

<kbd>Ajouté en 0.9.24</kbd> Aucun des deux SDK d’agent n’a de build pour Android avec Termux,
ARM 32 bits ou FreeBSD. Là, les chats Claude, Claude API, DeepSeek et Cursor
indiquent que le SDK n’est pas disponible sur cette plateforme ; les chats
Copilot et OpenAI fonctionnent. Sous Android, OAR dans une Debian qui tourne
dans Termux compte comme Linux arm64, où les deux SDK s’installent. Voir
[SDK d’agent](#agent-sdks-platforms).

<a id="glibc"></a>

### Linux exige glibc 2.34 <kbd>Ajouté en 0.9.23</kbd>

Le binding que better-sqlite3 fournit pour Linux sur x64 et arm64 exige glibc
2.34 ou plus récent, par exemple Debian 12, Ubuntu 22.04 ou RHEL 9. Sur un
système plus ancien, le relais s’arrête à son premier démarrage et demande de
mettre à jour le système d’exploitation. Un binding compilé avec
`oar build-native` n’y serait pas utilisé. Restez sur 0.9.22 jusqu’à ce que le
système soit mis à jour.

`oar setup` crée la config et affiche l’URL du relais, mais ne démarre pas le
relais sauf si vous passez `--start`. Utilisez ensuite `oar start`. Le dossier
global de npm doit être accessible en écriture et son dossier `bin` doit être
dans votre `PATH` ; `npm prefix -g` indique où il se trouve. S’il exige root,
n’utilisez pas `sudo` : lancez plutôt l’installateur sous macOS ou Linux. Pour
mettre à jour plus tard, lancez [`oar update`](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#cli).

<a id="checkout"></a>

## Depuis un checkout git

```bash
git clone https://github.com/oar-sh/oar
cd oar
npm install
node bin/oar.js setup   # writes server/config.json and makes a relay token, shown once
npm start               # the same as: node server/server.js
```

Un checkout diffère d’une installation globale sur ces points :

- **L’état vit dans le dépôt :** `server/config.json`, `server/data/`,
  `server/uploads/`, `server/logs/` et <kbd>Ajouté en 0.9.20</kbd> `server/backups/`. Une installation globale garde son état
  dans `~/.oar` (voir [Où OAR garde ses fichiers](#files) et [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#state-folder)).
- **Il ne se met jamais à jour tout seul.** Mettez à jour avec `git pull`,
  `npm install`, puis redémarrez le relais avec [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#restart) (Redémarrer le relais web) dans le menu `︙` d’une conversation.
  `oar update` est destiné aux installations globales.
- **`oar start`, `oar stop` et `oar restart` sont réservés aux installations globales.**
  Dans un checkout, `npm start` fait tourner le relais au premier plan. <kbd>Ajouté en 0.9.23</kbd>
  Un relais démarré dans un terminal affiche ses lignes de journal, chacune avec
  son heure, comme sous un service. <kbd>Ajouté en 0.9.20</kbd>
  Sous Linux, `node bin/oar.js service install` fait plutôt tourner le checkout
  comme service utilisateur systemd, et `node bin/oar.js start`, `stop`,
  `restart` et `status` passent alors par lui. Voir [Dans un checkout
  git](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#linux-checkout).
- <kbd>Ajouté en 0.9.42</kbd> **Il télécharge les SDK d’agent comme une installation
  globale**, dans le même dossier : `npm install` ne les installe pas. Voir
  [Dans un checkout git](#agent-sdks-checkout).

`node server/server.js --port <port>` remplace le port de la config le temps
d’un lancement, sans l’enregistrer. <kbd>Ajouté en 0.9.27</kbd> `server/config.json` ne contient aucun token : le
relais garde le hash du token dans son dossier de données, et `node bin/oar.js setup`
en crée un et l’affiche une fois. Un `--token <token>` n’est lu qu’au tout premier
démarrage, quand aucun token n’est encore stocké, et il est ensuite ignoré avec un avertissement,
car d’autres processus de l’hôte peuvent lire une ligne de commande.

<a id="agent-sdks"></a>

## SDK d’agent <kbd>Ajouté en 0.9.24</kbd>

Les chats Claude, Claude API et DeepSeek tournent sur le Claude Agent SDK, les
chats Cursor sur le Cursor SDK. Aucun des deux n’est dans le paquet : le relais
télécharge le SDK dont un fournisseur a besoin depuis le registre npm, à la
version exacte que fixe cette version d’OAR. Un fournisseur que vous n’utilisez
jamais ne coûte ni téléchargement ni espace disque. Les chats Copilot et OpenAI
n’ont besoin d’aucun téléchargement : ils tournent sur la runtime fournie avec
la Copilot CLI. Claude Cloud et Grok n’ont pas non plus besoin de SDK.

<a id="agent-sdks-when"></a>

### Quand le relais en télécharge un

Toujours en arrière-plan :

- quand vous configurez son fournisseur : une connexion Claude, ou Claude,
  Claude API, DeepSeek ou Cursor activé ou doté d’une clé dans
  [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#providers) (Réglages → Fournisseurs) ;
- au premier chat d’un fournisseur dont le SDK manque. Le chat s’ouvre tout de
  suite et affiche l’avis ci-dessous ; votre message attend dans la queue et
  est remis à la fin de l’installation ;
- au démarrage du relais, pour chaque fournisseur utilisé : activé, connecté,
  ou avec une conversation non archivée. Après une mise à jour, ce sont les
  versions de la nouvelle version, si bien que le premier chat Claude ou Cursor
  après une mise à jour peut attendre ce téléchargement. Le relais tourne
  pendant ce temps ; le démarrage ne l’attend jamais.

```text
⏳ Installing the Claude Agent SDK on the relay host, once for this version. Your message is delivered when it is ready.
```

Si l’installation échoue, le chat en affiche la cause, et le message reste dans
la queue jusqu’à ce que le SDK soit installé, par un **Retry** (Réessayer) dans
les réglages ou par la nouvelle tentative automatique. Voir
[Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#agent-sdks).

<a id="agent-sdks-row"></a>

### Suivre et réessayer

Les onglets **Claude**, **Claude API**, **DeepSeek** et **Cursor** de
**Settings → Providers** ont chacun une ligne pour leur SDK, **Claude Agent SDK**
ou **Cursor SDK** : son état, la version fixée et la version installée, un
**Install log** (Journal d’installation), et **Install** (Installer), **Cancel**
(Annuler), **Retry** ou **Reinstall** (Réinstaller), selon ce que l’état
demande. La [référence des réglages](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#agent-sdk-rows)
liste les états.

La progression d’une installation, la sortie de npm et les octets qu’il
télécharge, est vérifiée toutes les 15 secondes ; 5 minutes sans progression
comptent comme une panne réseau. Une installation prend au plus 2 heures, ce
qui suffit pour le SDK Claude sur une liaison descendant jusqu’à environ
0,4 Mbit/s. Un téléchargement qui échoue faute de connexion, ou qui cale ainsi,
est retenté après 1, 5 et 15 minutes. Tout autre échec attend **Retry** ou le
prochain démarrage du relais.

Sur un hôte sans interface, [`oar sdk`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#sdk) et
`oar doctor` affichent le dossier des SDK et, pour chaque SDK, la version
fixée, la version installée et l’état, et `oar sdk install claude` en installe
un sans le relais.

<a id="agent-sdks-network"></a>

### Réseau

Ces fournisseurs ne fonctionnent pas hors ligne : OAR a besoin du registre npm
une fois par version de SDK. Le téléchargement lance le npm situé à côté du
Node.js du relais avec votre config npm, si bien qu’un miroir du registre, un
proxy, `cafile`, le cache de npm et ses réglages `offline` et `prefer-offline`
s’appliquent. Les autres réglages npm qu’un processus parent seul a placés dans
l’environnement du relais sont laissés de côté.

<a id="agent-sdks-space"></a>

### Espace disque

Les SDK vivent dans `sdks/` dans le dossier d’état, `~/.oar/sdks` ou
`%APPDATA%\oar\sdks` sous Windows ; `OAR_SDK_DIR` déplace ce dossier. Sous
Windows, ce doit être un dossier local, pas un chemin réseau, d’au plus
120 caractères.

| SDK | Taille |
|---|---|
| Claude Agent SDK | environ 360–370 Mo sous Windows et Linux x64, environ 345–350 Mo sous macOS arm64, surtout le binaire Claude Code |
| Cursor SDK | 40–50 Mo |
| Utilitaire Windows, koffi | environ 3 Mo, Windows uniquement |

Le relais garde la version fixée, celle d’avant et tout dossier qu’une session
en cours utilise encore ; les plus anciennes sont supprimées au prochain
démarrage ou à la prochaine installation. Après une mise à jour, un SDK peut
donc occuper deux fois sa taille pendant un temps. `oar uninstall --purge`
supprime le dossier avec le dossier d’état, mais un dossier que `OAR_SDK_DIR`
place ailleurs reste. L’organisation figure dans
[Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#sdks).

Chaque SDK est installé avec `npm ci` à partir d’un lockfile fourni avec OAR, à
des versions exactes et avec les scripts de npm désactivés, dans un nouveau
dossier qui est mis en place une fois complet. <kbd>Ajouté en 0.9.27</kbd> Le paquet livre chaque
version épinglée sous la forme `server/agent-sdks/<sdk>/pin.json` et `pin-lock.json`, et non
`package.json` et `package-lock.json`, que les scanners de dépendances lisent comme
les propres dépendances d’OAR ; le relais les écrit dans le nouveau dossier sous les
noms qu’attend `npm ci`. Les SDK déjà installés ne sont pas retéléchargés. Un dossier ne compte comme
installé que si le fichier marqueur écrit en dernier liste ses fichiers avec
leur taille et qu’ils correspondent ; un dossier à moitié installé ou abîmé est
réinstallé.

<a id="agent-sdks-koffi"></a>

### L’utilitaire Windows

Sous Windows, la vérification du relais qu’un seul relais tourne par dossier de
données lit l’heure de démarrage des processus via koffi, qui est téléchargé de
la même façon, à chaque démarrage tant qu’il manque. Sa ligne est
**Settings → General → This computer → Windows helper (koffi)** (Réglages → Général → Cet
ordinateur → Utilitaire Windows, koffi). Son binaire natif est fourni précompilé dans
`@koromix/koffi-win32-x64` ou `@koromix/koffi-win32-arm64`, il n’a donc besoin
d’aucun script d’installation. Tant que koffi n’est pas là, la vérification
utilise un test plus simple ; voir
[Un relais par dossier de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock).

<a id="agent-sdks-platforms"></a>

### Plateformes

Un SDK n’existe que là où son éditeur publie un build. Sans build, la ligne du
fournisseur indique *Not available on this platform* (Non disponible sur cette
plateforme) et rien n’est retenté. *A un build* signifie que
l’éditeur en publie un et que npm le choisit pour cette plateforme, mais que le
téléchargement à la demande n’y a pas encore été essayé.

| Plateforme | Claude Agent SDK | Cursor SDK |
|---|---|---|
| Windows x64 | testé avec un turn | a un build |
| Linux x64, glibc | testé : s’installe, et son binaire Claude Code tourne | a un build |
| Linux arm64, glibc | testé : s’installe et se charge, et un turn a tourné sur la CLI Claude Code de l’hôte | testé : s’installe et se charge |
| macOS arm64 et x64 | a un build | a un build |
| Linux avec musl, comme Alpine | a un build | pas de build musl : npm installe celui pour glibc, non testé |
| Windows arm64 | a un build | non disponible |
| Android avec Termux, ARM 32 bits, FreeBSD | non disponible | non disponible |

Sous Android, faites tourner OAR dans une Debian dans Termux, qui compte comme
Linux arm64.

<a id="agent-sdks-checkout"></a>

### Dans un checkout git

<kbd>Ajouté en 0.9.42</kbd> Le relais d’un checkout télécharge et utilise les SDK comme le
fait une installation globale : `npm install` dans le checkout ne les installe
pas. Ils vont dans `~/.oar/sdks`, `%APPDATA%\oar\sdks` sous Windows, comme
pour une installation globale, et non dans le `server/` du checkout, sauf si
`OAR_SDK_DIR` désigne un autre dossier. Le premier chat d’un fournisseur
télécharge son SDK, ou lancez avant `node bin/oar.js sdk install claude`, ou
`cursor`. Les tests unitaires du checkout utilisent un dossier à eux,
`.oar-test-sdks` à sa racine, que remplit `npm run test:sdks`.

Avant 0.9.42, un checkout obtenait les deux SDK, et koffi, comme
devDependencies avec `npm install` et les faisait tourner depuis son
`node_modules`, sauf si `OAR_AGENT_SDK_SOURCE=store` était défini ou s’ils
manquaient, après `npm install --omit=dev` par exemple.

<a id="platform"></a>

## Par plateforme

| | macOS | Linux | Windows | WSL |
|---|---|---|---|---|
| Installateur | `curl -fsSL oar.sh/install \| sh` | le même | `irm oar.sh/install.ps1 \| iex` | celui de Linux, dans la distribution |
| Télécharge Node.js | oui | oui | non, installez-le d’abord | oui |
| Démarre le relais | en arrière-plan | comme service utilisateur systemd s’il y a une session utilisateur, sinon en arrière-plan | non, lancez `oar start` | comme service systemd si systemd est activé, sinon en arrière-plan |
| Démarrage à la connexion | pas encore | `oar service install` | `oar autostart signin` ou `boot` | avec systemd uniquement |
| Dossier d’état | `~/.oar` | `~/.oar` | `%APPDATA%\oar` | `~/.oar` dans la distribution |
| tmux pour les workers de session | facultatif | facultatif | non utilisé | facultatif |

Après un redémarrage, `oar start` démarre un relais qui tourne en arrière-plan.

<a id="wsl"></a>

### WSL

Lancez l’installateur Linux dans la distribution, pas sous Windows. Avec le
réseau par défaut de WSL, un port peut être libre dans la distribution alors
qu’un programme Windows écoute dessus, et `localhost:<port>` dans un navigateur
Windows atteint alors ce programme. Une nouvelle config prend donc le premier
port libre des deux côtés, et `oar setup` refuse un port que Windows occupe.
`oar status`, `oar start` et `oar doctor` avertissent quand Windows occupe le
port du relais. Pour corriger, choisissez un autre port :

```bash
oar setup --port 3400
```

Une adresse LAN dans WSL est interne à WSL. Pour l’accès depuis un téléphone,
utilisez un tunnel ou le réseau en miroir de WSL.

<a id="remove"></a>

## Désinstaller OAR

<kbd>Ajouté en 0.9.15</kbd> `oar uninstall` retire OAR de la machine et conserve vos données :

```bash
oar uninstall
```

Il arrête le relais (en attendant les turns en cours), supprime les entrées de
démarrage automatique générées par OAR (l’unité systemd, ou l’entrée
d’ouverture de session Windows et la tâche de démarrage, avec une invite
administrateur pour la tâche de démarrage) et le wrapper d’extension de la
Copilot CLI qu’avait écrit `oar copilot` d’une version antérieure, puis fait supprimer le paquet par npm une fois la commande
terminée. Les entrées que vous avez créées ou modifiées à la main restent et
sont nommées. Votre config, votre base de données, vos fichiers envoyés et vos
journaux restent dans le dossier d’état, et la commande indique où ; une
installation ultérieure les reprend. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#uninstall)
donne les détails et chaque message.

Pour supprimer aussi les données :

```bash
oar uninstall --purge
```

Il supprime le dossier d’état après que vous avez tapé `delete`, <kbd>Ajouté en 0.9.20</kbd>
y compris les sauvegardes de la base de données dans son dossier `backups/`, et demande
séparément avant de supprimer un dossier de données situé en dehors, un dossier
dans un checkout git, ou `rescued-package-data`. Il refuse une racine de
lecteur, votre dossier personnel, un dossier système et tout dossier qui ne
contient ni la config ni la base de données d’OAR. Cela supprime vos
conversations.

`oar uninstall` n’annule pas ce que l’installateur macOS et Linux a ajouté hors
du paquet :

- le script `oar` dans `~/.local/bin`, quand l’installateur l’y a placé (ses
  deuxième et troisième cas) ;
- les deux lignes qu’il a ajoutées au fichier de démarrage de votre shell, le
  cas échéant (le commentaire `# added by the OAR installer` et la ligne
  `export PATH` en dessous) ;
- `~/.oar/runtime`, le Node.js propre à OAR, s’il est là. Il se trouve dans le
  dossier d’état, il reste donc sans `--purge`.

Avant 0.9.15, ou quand `oar` ne se lance plus, retirez les éléments à la main :
arrêtez le relais avec `oar stop` et lancez [`oar service remove`](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#commands)
là où un service ou un démarrage automatique Windows est en place ; supprimez le
paquet avec `npm uninstall -g @oar-sh/oar`, ou, après les deux autres cas de
l’installateur, supprimez `~/.oar/npm` ; puis les éléments ci-dessus, et
`~/.oar` ou `%APPDATA%\oar` seulement si vous voulez effacer vos données.

<a id="files"></a>

## Où OAR garde ses fichiers

Une installation globale garde son état dans `~/.oar` (`%APPDATA%\oar` sous
Windows ; `OAR_STATE_ROOT` le déplace) :

- `config.json`
- `data/`, avec la base de données et les fichiers envoyés. <kbd>Ajouté en 0.9.20</kbd> La
  base de données est `oar.db`, ou `copilot.db` sur une installation antérieure
  à 0.9.20
- <kbd>Ajouté en 0.9.20</kbd> `backups/`, avec les [sauvegardes de la base de
  données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#backup) que le relais fait avant
  les migrations d’une nouvelle version, et celles de `oar backup`
- `logs/`, avec `server.log` et `server-err.log` quand `oar` a démarré le relais,
  et un `worker-<session>.log` pour chaque worker de session Node
- <kbd>Ajouté en 0.9.24</kbd> `sdks/`, avec les [SDK d’agent](#agent-sdks) que le relais a
  téléchargés (`OAR_SDK_DIR` le déplace)

Mettre à jour le paquet avec npm n’y touche jamais. L’installateur macOS et
Linux peut y ajouter deux dossiers qui ne sont pas de l’état : `npm/` (le
paquet, quand le dossier global de npm n’était pas accessible en écriture) et
`runtime/node/` (le Node.js propre à OAR). `oar doctor` affiche les chemins
utilisés.

<a id="afterwards"></a>

## Ce que vous avez ensuite

- La commande `oar`. Dans un terminal, [`oar` seul ouvre un menu](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#menu) avec l’état du
  relais et les autres commandes. [`oar setup`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#setup) modifie les réglages (accès pour
  d’autres appareils, port, token), et [`oar url`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#url) réaffiche l’URL du relais.
- Une config, et un token du relais affiché une seule fois. Avec l’accès par défaut, le relais
  n’est joignable que depuis cette machine, à `http://localhost:3333/` ou au
  port libre suivant.
- Sous macOS et Linux : un relais en cours d’exécution. Sous Windows et après une
  installation npm manuelle : un relais que vous démarrez avec `oar start`.

Vérifiez ce qui est installé :

```bash
oar --version
oar doctor
```

[`oar doctor`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#doctor) affiche la version, Node.js, le mode d’installation, le dossier d’état, le
chemin de la config, le port, si un token du relais est défini (<kbd>Ajouté en 0.9.27</kbd> `set (hashed)`), le chemin et la taille de
la base de données, <kbd>Ajouté en 0.9.20</kbd> le dossier de sauvegarde et ses
sauvegardes, quelles CLI de fournisseur répondent et, <kbd>Ajouté en 0.9.24</kbd> le
dossier des SDK d’agent avec l’état de chaque SDK. Il ne change rien.

<a id="troubleshooting"></a>

## Dépannage

Pour les problèmes après l’installation, voir [Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#starting).

| Symptôme | Que faire |
|---|---|
| `npm install -g @oar-sh/oar` échoue avec `EACCES` | Le dossier global de npm exige root, comme avec un Node.js de distribution ou NodeSource. N’utilisez pas `sudo`. Lancez l’installateur macOS et Linux, qui installe plutôt dans `~/.oar/npm` |
| L’installateur Windows dit que votre Node.js est trop ancien | OAR a besoin de 22.13 ou plus récent. Installez un Node.js actuel depuis nodejs.org et relancez l’installateur. (L’installateur macOS et Linux télécharge plutôt son propre Node.js et indique pourquoi dans son plan) |
| `Node.js not found` sous Windows | Installez Node.js 22.13 ou plus récent depuis nodejs.org, ouvrez un nouveau terminal et relancez l’installateur |
| `oar: command not found` après l’installateur | Ouvrez un nouveau terminal, ou lancez la ligne `export PATH=...` que l’installateur a affichée. Sous Windows, ouvrez un nouveau terminal, puis lancez `oar.cmd setup` |
| `oar` est bloqué dans PowerShell | Tapez `oar.cmd`, ou lancez une fois `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| L’installation de 0.9.22 ou antérieure échoue avec des erreurs node-gyp ou prebuild | `better-sqlite3` n’a pas de binaire précompilé pour votre plateforme. Installez une chaîne de compilation C/C++ et Python, puis réessayez |
| Le relais s’arrête au démarrage avec `better-sqlite3 has no prebuilt SQLite binding for …` | <kbd>Ajouté en 0.9.23</kbd> Termux, ARM 32 bits ou FreeBSD : lancez `oar build-native`, puis redémarrez le relais. Voir [Termux, ARM 32 bits, FreeBSD](#build-native) |
| Le relais s’arrête au démarrage avec `The SQLite binding that better-sqlite3 ships for … does not load on this system` | <kbd>Ajouté en 0.9.23</kbd> La glibc du système est antérieure à 2.34. Mettez à jour le système d’exploitation, ou restez sur 0.9.22. Voir [Linux exige glibc 2.34](#glibc) |
| Une erreur `koffi` après l’installation de 0.9.23 avec npm 12 | Seulement 0.9.23 : npm 12 a sauté le script d’installation de koffi. Réinstallez-la avec `npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi`, ou installez la version actuelle, qui n’a besoin d’aucun flag |
| Un chat Claude, Claude API, DeepSeek ou Cursor attend avec `Installing the … SDK`, ou la ligne de son SDK indique *Install failed* (Échec de l’installation) | <kbd>Ajouté en 0.9.24</kbd> Le relais télécharge le SDK d’agent une fois par version. Voir [SDK d’agent](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#agent-sdks) dans Dépannage |
| L’installateur dit `no terminal to ask on` | Ajoutez `--yes` : `curl -fsSL oar.sh/install \| sh -s -- --yes` |
| L’installateur dit `refusing to run as root` | Relancez-le sous votre propre utilisateur, sans `sudo` |
| Pas de téléchargement Node.js pour votre système (musl, autre processeur) | Installez vous-même Node.js 22.13 ou plus récent, puis relancez l’installateur |
| WSL : le navigateur Windows affiche une autre page ou refuse le token | Windows occupe le port. Lancez `oar setup --port <port>` avec un autre port |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/getting-started/install/">oar.sh/fr/docs/getting-started/install/</a>. Les modifications faites ici sont écrasées.</sub>
