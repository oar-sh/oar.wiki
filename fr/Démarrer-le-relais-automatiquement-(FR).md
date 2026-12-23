<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

[`oar start`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#start) fait tourner le relais en arrière-plan jusqu’à ce que vous l’arrêtiez ou que la machine
redémarre. Pour que le relais revienne de lui-même, installez le démarrage automatique :
[`oar service install`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#service) <kbd>Ajouté en 0.9.9</kbd> le met en place sous Linux et Windows.
<kbd>Ajouté en 0.9.15</kbd> [`oar autostart`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#autostart) choisit l’un ou l’autre mode Windows, à
l’ouverture de session ou au démarrage, et `oar setup` le demande sous Windows. Ensuite, vous n’avez
plus besoin d’un terminal ouvert, et sur un hôte sans interface, vous n’avez pas besoin de vous connecter.

Le service fait tourner le même relais que `oar start` : la même config, le même dossier
de données et le même dossier de journaux. Rien ne change pour vos conversations.
<kbd>Ajouté en 0.9.14</kbd> Sous Windows, c’est vrai aussi pour les deux modes de démarrage automatique ; avant
0.9.14, ils gardaient les données dans le paquet installé (voir
[Dossier de données des entrées Windows](#windows-data)).

<a id="commands"></a>

## Les commandes

```bash
oar service install
oar service status
oar service remove
```

`oar service status` est la commande par défaut quand vous ne donnez aucun mot. Ces commandes sont destinées aux
installations globales ; dans un checkout git, elles le disent et ne font rien, <kbd>Ajouté en 0.9.20</kbd>
sauf sous Linux, voir [Dans un checkout git](#linux-checkout). `oar` seul
ouvre un menu dont l’entrée *Install or remove the
service* (Installer ou supprimer le service) fait la même chose. [`oar setup --start`](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#setup) et l’installateur macOS et Linux installent le
service Linux pour vous là où une session utilisateur systemd existe.

| Commande | Linux | Windows |
|---|---|---|
| `oar service install` | Écrit et active le service utilisateur systemd, active le lingering, démarre le relais | Active le démarrage automatique à l’ouverture de session. Ne démarre pas le relais tout de suite : lancez `oar start` |
| `oar service remove` | Arrête et désactive le service et supprime son fichier d’unité. Le relais est arrêté | Désactive le démarrage automatique à l’ouverture de session. Un relais en cours d’exécution continue de tourner |
| `oar service status` | Affiche `Service: installed, running`, `installed, not running` ou `not installed`, et <kbd>Ajouté en 0.9.20</kbd> à qui appartient l’unité, ses drop-ins, et si le lingering est désactivé | Affiche `Autostart: on, at boot (scheduled task)`, `on, at sign-in` ou `off` |

`oar service install` a besoin d’une config : lancez d’abord [`oar setup`](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#setup).

<kbd>Ajouté en 0.9.15</kbd> `oar autostart` nomme le mode au lieu d’un service :

```bash
oar autostart signin    # Windows: at sign-in
oar autostart boot      # Windows: at boot, before anyone signs in
oar autostart off
oar autostart status    # the default when you give no word
```

Sous Windows, c’est la commande pour [les deux modes](#windows), avec les mêmes règles
que le réglage **Autostart (Windows)** (Démarrage automatique sous Windows) dans **Settings** (Réglages). Sous Linux, c’est
`oar service` : `signin` et `boot` lancent tous deux `oar service install`, `off` lance
`oar service remove` et `status` lance `oar service status`. Sous macOS, elle affiche
`Autostart is not supported on macOS yet. Start the relay with: oar start`.
Dans un checkout git, elle indique qu’elle est destinée aux installations globales. `signin` et `boot` ont besoin d’une
config ; `off` et `status`, non.

<a id="linux"></a>

## Linux : le service utilisateur systemd

<kbd>Ajouté en 0.9.8</kbd>

Le service s’appelle `oar`. `oar service install` écrit son fichier d’unité dans
`~/.config/systemd/user/oar.service`, l’active et le démarre. Il lance aussi
`loginctl enable-linger` pour votre utilisateur. Le lingering maintient vos services utilisateur actifs
quand personne n’est connecté : le relais revient donc après un redémarrage et continue de
tourner après votre déconnexion. Rien ici n’a besoin de `sudo`. Si le lingering ne peut pas être
activé, la commande le dit et donne la ligne à lancer vous-même, car
sans lui, le relais s’arrête quand vous vous déconnectez :

```bash
loginctl enable-linger "$USER"
```

L’unité démarre le relais avec le Node.js qui a lancé la commande et le
redémarre après un plantage. <kbd>Ajouté en 0.9.20</kbd> Le superviseur propre au relais
relance lui-même les deux premiers plantages ; après le troisième plantage en
10 minutes, systemd le redémarre au bout de 2 secondes, puis avec des attentes
plus longues jusqu’à 5 minutes, et n’abandonne jamais ; avec un systemd
antérieur à 254, c’est toutes les 10 secondes. L’unité a `KillMode=mixed` : aucun
processus de relais d’un superviseur mort ne reste donc à occuper le port.
Jusqu’à 0.9.19, l’unité redémarrait le relais 5 secondes après un plantage.
<kbd>Ajouté en 0.9.14</kbd> Elle ne redémarre pas un relais qui s’est arrêté avec le code de sortie 78
(`RestartPreventExitStatus=78`) : le relais utilise ce code quand il ne peut pas tourner
sur ses données, par exemple quand un autre relais détient son verrou (voir
[Si ça ne marche pas](#troubleshooting)). Une unité écrite par une version antérieure
n’a pas cette ligne tant que vous ne relancez pas `oar service install`. L’unité reprend le
`PATH` du shell qui a lancé `oar service install`, plus `~/.local/bin` et le
dossier de ce Node.js, car un service utilisateur systemd démarre sinon avec un
`PATH` minimal. Les sessions du relais trouvent les CLI des fournisseurs et `node` grâce à
lui : lancez donc la commande depuis votre propre shell de connexion, pas depuis
une session d’agent. Après une modification de votre `PATH` ou de votre
Node.js, relancez `oar service install` puis <kbd>Ajouté en 0.9.20</kbd> `oar restart --now` :
install réécrit l’unité mais ne redémarre pas un service qui tourne déjà, et
indique `The new unit applies at the next restart: oar restart --now`.

Si un relais que vous avez démarré à la main tourne, install l’arrête d’abord pour que le
service puisse prendre le port. Si ce relais est occupé et ne s’arrête pas tout de suite, le
service est installé et prend la main à la prochaine connexion, ou quand vous lancez
`oar start` une fois le relais arrêté.

<a id="linux-control"></a>

### start, stop et restart

Une fois le service installé, `oar start` passe par systemd. <kbd>Ajouté en 0.9.20</kbd>
`oar stop` et `oar restart` s’adressent au relais, comme sans le service, et
attendent les turns en cours.

| Commande | Ce qu’elle fait |
|---|---|
| `oar start` | Active et démarre le service, et affiche l’URL du relais |
| `oar stop` | Le relais s’arrête une fois ses turns en cours terminés. Le service reste activé : il redémarre donc au prochain démarrage de votre session utilisateur, au démarrage de la machine avec le lingering, sinon à la connexion, ou avec `oar start`. `oar service remove` le retire définitivement |
| `oar restart` | Une fois ses turns en cours terminés, le relais confie le redémarrage à systemd, qui redémarre tout le service avec le code présent sur le disque. Puis il affiche l’URL du relais |
| `oar stop --now`, `oar restart --now` | Passent aussitôt par `systemctl --user` : un turn en cours prend fin. Un relais qui ne répond pas est aussi arrêté ou redémarré de cette façon |
| `oar status` | Indique si le relais tourne et affiche le service comme `installed, running`, `installed` ou `not installed` |

**🌄 Restart web relay** (Redémarrer le relais web), le bouton **Update**
(Mettre à jour) et `oar update` redémarrent le service de la même façon.
<kbd>Ajouté en 0.9.20</kbd> Là où `systemd-run` fonctionne, le relais démarre ses workers de
session dans des scopes à eux
(`systemd-run --user --scope`) : un arrêt ou un redémarrage du service n’y met
donc pas fin, et leurs tâches de fond continuent de tourner. Un worker sur un
serveur tmux, ou démarré avant 0.9.20, reste dans le service et peut s’arrêter
à son premier redémarrage complet, une seule fois.
Les programmes auxiliaires que le relais fait tourner un moment, comme une CLI
de fournisseur en cours d’installation ou une connexion à un fournisseur,
prennent toujours fin avec un redémarrage complet.

> [!WARNING]
> **Avant 0.9.20, le service s’arrêtait immédiatement**
>
> Jusqu’à 0.9.19, `oar stop` et `oar restart` sous le service passaient aussitôt
> par systemd : un turn en cours prenait fin, et les workers de session et leurs
> processus d’arrière-plan se terminaient avec le service. Un redémarrage depuis
> l’interface web ne relançait que le relais à l’intérieur du service, qui
> gardait son ancien code. Après la mise à jour vers 0.9.20, voir les
> [notes de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-20).
> [Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart) indique
> ce qui revient après un redémarrage.

<a id="linux-hand-made"></a>

### Les unités qu’OAR n’a pas écrites <kbd>Ajouté en 0.9.20</kbd>

OAR ne modifie qu’une unité qu’il a écrite pour cette installation, telle que
cette version ou 0.9.19 l’écrit. Une unité modifiée ou écrite à la main, ou
écrite pour une autre installation, comme l’installation globale à côté d’un
checkout git, est dite *hand-made* (faite à la main).
`oar service install`, `oar service remove`, `oar setup --start` et
`oar autostart` la laissent telle quelle et la nomment :

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

`--replace` la remplace, ou avec `remove` la supprime, après en avoir gardé une
copie sous le nom `oar.service.bak` à côté d’elle, ou `oar.service.bak-2` si ce
nom est pris.

Vos propres réglages, comme une variable d’environnement ou une limite de
mémoire, vont dans un drop-in : un fichier
`~/.config/systemd/user/oar.service.d/<name>.conf`. OAR n’écrit ni ne supprime
jamais ces fichiers, ils continuent de s’appliquer après `--replace`, et
`oar service status` les liste :

```text
[oar] Service: installed, running
[oar] Unit: /home/dev/.config/systemd/user/oar.service (written by OAR for this install)
[oar] Drop-in: /home/dev/.config/systemd/user/oar.service.d/memory.conf (your own settings, kept)
[oar] Lingering is off: the relay stops when you log out. Switch it on with: loginctl enable-linger "$USER"
```

<a id="linux-checkout"></a>

### Dans un checkout git <kbd>Ajouté en 0.9.20</kbd>

```bash
node bin/oar.js service install
```

installe le service pour le checkout. Son unité lance `node server/server.js`
dans le checkout, sur le `server/config.json`, les données et les journaux du
checkout, comme le fait `npm start`. Les variables définies dans votre shell,
comme `COPILOT_WEB_RELAY_DATA_DIR`, ne sont pas reprises ; `install` nomme
chacune d’elles, et vous la placez dans un drop-in. `node bin/oar.js start`,
`stop`, `restart` et `status` passent alors par le service.

Une unité faite à la main ne compte comme le service du checkout que si son
`ExecStart` lance `<checkout>/server/server.js`. Une unité avec
`WorkingDirectory=<checkout>` qui lance `npm start` ou un `server/server.js`
relatif ne l’est pas : `node bin/oar.js start` et `restart` refusent, et
`status` indique qu’elle n’est pas destinée à ce checkout.
`node bin/oar.js service install --replace` met l’unité d’OAR à sa place.

<a id="linux-logs"></a>

### État et journaux

```bash
systemctl --user status oar
```

indique si le service tourne. L’unité ne redirige pas la sortie du relais :
systemd la garde donc dans le journal, et `journalctl --user -u oar` la lit.

L’unité définit aussi le dossier de journaux du relais sur le dossier `logs` du [dossier
d’état](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs) d’OAR (`~/.oar/logs` par défaut). Le relais y garde une copie de sa console
dans `relay-console.log`, et chaque worker de session écrit un `worker-<session>.log`.
[`oar doctor`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#doctor) affiche le dossier d’état sous lequel ils se trouvent.

> [!NOTE]
> **server-err.log**
>
> Quand `oar start` échoue, il affiche `The relay did not come up — see …/server-err.log`.
> Ce fichier n’est écrit que lorsque `oar start` démarre lui-même le relais en
> arrière-plan, pas par le service. Avec le service installé, lisez plutôt le journal
> ou `relay-console.log`.

<a id="windows"></a>

## Windows

<kbd>Ajouté en 0.9.2</kbd>

Windows a deux modes de démarrage automatique. Les deux font tourner le même relais avec la même config.

| | At sign-in (À l’ouverture de session) | At system startup (Au démarrage) |
|---|---|---|
| Ce que c’est | Un script dans votre dossier Démarrage qui ouvre une fenêtre de terminal visible intitulée *OAR Web Relay* quand vous ouvrez votre session | Une tâche planifiée nommée `oar-relay` qui fait tourner le relais sous votre compte, sans interface, avant que quiconque n’ouvre de session. Elle démarre 30 secondes après le démarrage de la machine et, si le relais échoue, est relancée jusqu’à 5 fois, à une minute d’intervalle |
| Quand le relais est joignable | Après l’ouverture de votre session | Environ 60 secondes après le démarrage, sans personne de connecté |
| Réglé avec | `oar autostart signin`, `oar service install`, `oar setup` ou le réglage **Autostart (Windows)** | `oar autostart boot`, `oar setup` ou le réglage **Autostart (Windows)** |
| Droits | Aucun au-delà des vôtres | Une confirmation administrateur (UAC), pour l’activer et pour le désactiver |
| Ce qui reste en arrière-plan | La fenêtre de terminal | La tâche. Pas de fenêtre, rien à fermer |

Le réglage se trouve dans [**⚙️ Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général), sous le libellé **Autostart (Windows)**.
Il n’apparaît que sur un relais Windows et propose trois choix :

```text
Off
At sign-in — visible terminal after you log on
At system startup — headless, no logon needed
```

<kbd>Ajouté en 0.9.15</kbd> Dans un terminal sous Windows, [`oar setup`](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#setup) demande le mode
en dernière question, avec le mode en vigueur comme valeur par défaut :

```text
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

Enter conserve le mode tel quel. `oar setup --autostart signin|boot|off` le règle
sans poser la question. Si la tâche de démarrage ne peut pas être lue, setup ne pose pas la question. Quand
le changement n’aboutit pas, setup écrit quand même la config, affiche
`The config is written; the autostart step did not go through (see above).`
et se termine avec le code 1.

Chaque changement retire l’entrée de l’autre mode, mais seulement si OAR l’a générée
(voir [Entrées qu’OAR n’a pas créées](#windows-hand-made)).

<a id="windows-signin"></a>

### At sign-in

Choisissez **At sign-in**, ou lancez `oar autostart signin` ou `oar service install`.
Tous écrivent la même entrée, `oar-web-relay.cmd` dans votre dossier Démarrage : les
commandes et le réglage sont donc d’accord. `oar autostart off`, `oar service remove`
ou **Off** (Désactivé) la suppriment. Aucun d’eux ne démarre le relais tout de suite : le relais
démarre à votre prochaine ouverture de session, ou maintenant avec `oar start`. Passer du démarrage système
à l’ouverture de session demande la confirmation administrateur qui retire la tâche de démarrage.

<a id="windows-boot"></a>

### At system startup

Choisissez **At system startup**, ou lancez `oar autostart boot`. Enregistrer une tâche
de démarrage demande des droits d’administrateur, et le relais tourne sans eux : Windows
demande donc une confirmation administrateur ; seul l’appel à `schtasks` est
élevé. L’invite n’apparaît que sur le bureau du PC lui-même. `oar autostart` affiche
`Confirm the administrator prompt to register the boot task …` et attend. Depuis
un navigateur sur un autre appareil, **Settings** affiche *Confirm the admin prompt on
the PC…* (Confirmez l’invite administrateur sur le PC…). Les deux attendent jusqu’à deux minutes ; une invite restée sans réponse d’ici là compte
comme un échec. La tâche tourne sous votre utilisateur sans mot de passe enregistré. Les fichiers locaux
et le tunnel fonctionnent normalement ; la tâche n’a pas d’identifiants pour les partages réseau.

Revenir à **Off** ou **At sign-in** (`oar autostart off`,
`oar autostart signin`) demande la même confirmation pour retirer la tâche.
<kbd>Ajouté en 0.9.15</kbd> Le réglage n’active l’entrée d’ouverture de session qu’une fois cette
invite confirmée et la tâche supprimée.

<kbd>Ajouté en 0.9.15</kbd> Une invite refusée ne change rien : `Nothing changed: the
administrator prompt was declined.` Le mode précédent reste tel quel, et aucun
fichier n’est laissé derrière. Si le changement lui-même échoue après l’invite, il remet
les tâches qu’il a supprimées à partir de leurs copies (`<task>.task.xml.bak` dans le dossier OAR,
`%APPDATA%\oar`), garde les copies et signale l’échec. Si l’invite a été
confirmée mais que la tâche ne peut pas être relue ensuite, OAR le dit, nomme les
copies et n’annule rien. Dans l’interface web, un échec affiche le problème et une
commande à lancer plutôt depuis un PowerShell élevé.

<kbd>Ajouté en 0.9.15</kbd> Le mode au démarrage s’active et se désactive avec une espace, une apostrophe ou
des caractères non ASCII dans le chemin de votre profil, par exemple `C:\Users\Jürgen`.
Les versions antérieures échouaient dans ce cas, ou prenaient la propre tâche d’OAR pour une tâche faite à la main.

La tâche de démarrage lance un script lanceur généré par OAR,
`oar-web-relay-launcher.cmd` dans le dossier OAR. <kbd>Ajouté en 0.9.11</kbd> Le lanceur
ajoute le dossier de Node.js à la fin du `PATH`. Le relais démarre ses workers sur son
propre Node.js par chemin complet : ils démarrent donc même si le `PATH` de la tâche ne contient pas
`node` ([Le processus de l’agent](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#worker)).

Quand un lanceur généré manque ou provient d’une version antérieure,
**Settings** indique la différence au lieu de signaler un échec, et choisir
à nouveau **At system startup** (ou `oar autostart boot`) le régénère. Quand un
changement du réglage échoue, **Settings** affiche la raison donnée par le relais. Si une
entrée d’ouverture de session existe à côté de la tâche de démarrage, le réglage avertit qu’elle peut démarrer
le relais deux fois ; choisissez à nouveau **At system startup** pour faire le ménage.

`oar service` ne fait que signaler ce mode. Tant que la tâche de démarrage est en place,
`oar service install` et `oar service remove` refusent et vous renvoient vers
`oar autostart signin|off` ou **Settings** ; `oar service status` affiche
`on, at boot (scheduled task)`.

<a id="windows-restart"></a>

### Redémarrer après une sortie <kbd>Ajouté en 0.9.43</kbd>

Le lanceur des deux modes, à l’ouverture de session depuis le dossier
Démarrage ou au démarrage du système depuis la tâche `oar-relay`, redémarre le
relais environ 2 secondes après sa sortie, sauf après un arrêt propre, un
arrêt voulu ou si Node manque. À chaque fois, il ajoute une ligne à son
journal, `oar-web-relay.log` à l’ouverture de session et
`oar-web-relay-launcher.log` au démarrage du système :

```text
relay exited with code N; starting it again
```

Un relais qui continue de se terminer de façon non propre en moins de
10 minutes attend plus longtemps avant chaque nouveau démarrage : 10 s, 30 s,
1 min, 2 min, puis 5 min à chaque fois. Le lanceur n’abandonne jamais, et une
fin propre remet le compte à zéro.

- **Rien à installer.** Le démarrage automatique s’active comme avant. À son
  premier démarrage, 0.9.43 met à jour les lanceurs qu’un OAR antérieur a
  écrits ; un lanceur modifié à la main reste tel quel (voir
  [Entrées qu’OAR n’a pas créées](#windows-hand-made)). La boucle tourne à
  partir de la prochaine ouverture de session ou du prochain démarrage du
  système.
- **Un arrêt reste un arrêt.** `oar stop` et `oar restart --now` terminent
  d’abord la boucle du lanceur. `oar start` n’a pas de telle boucle.
- **Avant de revenir à 0.9.42,** désactivez le démarrage automatique. Voir
  [Revenir à 0.9.42](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-42).

<kbd>Ajouté en 0.9.43</kbd> Un relais démarré juste après l’arrêt d’un autre ne refuse plus
avec « Relay already running » : à son démarrage, il attend jusqu’à 5 secondes
que l’ancien relais libère son verrou, et la première ouverture de la base de
données réessaie pendant 5 secondes au plus tant que l’ancien relais tient
encore ses fichiers. Un relais encore en marche après cela est refusé comme
avant. Les autres systèmes n’attendent pas.

<a id="windows-status"></a>

### État <kbd>Ajouté en 0.9.15</kbd>

`oar autostart status` affiche le mode, puis chaque entrée présente, et si
OAR l’a générée :

```text
[oar] Autostart: at boot, before anyone signs in (scheduled task)
[oar]   scheduled task \oar-relay (generated by OAR)
[oar]   C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (generated by OAR)
```

Le mode est `at sign-in (Startup folder)`, `at boot, before anyone signs in
(scheduled task)`, `off` ou `unknown, the boot task could not be read
(<reason>)`. Une entrée faite à la main s’affiche `<path> (hand-made)`, et une entrée laissée par
une autre installation d’OAR `<path> (hand-made: it starts the OAR install in <folder>)`.
Quand il y en a une, une dernière ligne indique comment la remplacer.

<a id="windows-hand-made"></a>

### Entrées qu’OAR n’a pas créées <kbd>Ajouté en 0.9.15</kbd>

OAR ne modifie que les entrées de démarrage automatique exactement telles qu’une version d’OAR
les a générées pour cette installation, dans l’interface web comme dans `oar autostart`. Toute
autre entrée est *hand-made* et n’est jamais supprimée ni écrasée :

- une entrée Démarrage que vous avez modifiée, ou celle d’une autre installation ou config d’OAR ;
- la tâche de démarrage quand elle diffère de celle qu’OAR enregistre par le compte, le
  niveau d’exécution, son unique action, son unique déclencheur au démarrage ou ses paramètres ;
- un lanceur que vous avez modifié ;
- une tâche nommée `oar-relay` créée par quelqu’un d’autre, et la tâche de démarrage
  d’avant le changement de nom.

Tant qu’une entrée faite à la main resterait à côté du nouveau mode, ou serait remplacée par lui,
un changement ne modifie rien et nomme l’entrée :

```text
[oar] Nothing changed: OAR does not delete or overwrite an autostart entry it did not make. Remove it yourself, or replace it keeping a copy: oar autostart boot --replace.
[oar] Left as it is: C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (hand-made).
```

L’interface web affiche le même message. Une entrée faite à la main du mode que vous choisissez
sert ce mode et reste (`Left as it is: …`). Pour remplacer les entrées faites à la main
par celles d’OAR, lancez le changement avec `--replace` :

```bash
oar autostart boot --replace
```

Il garde d’abord une copie de chaque entrée, sous la forme `<name>.bak` dans le dossier OAR
(`%APPDATA%\oar`) : celle du lanceur à côté de lui, le XML exporté d’une tâche sous la forme
`<task>.task.xml.bak`, que `schtasks /create /xml` sait reprendre, et celle d’une entrée
Démarrage là aussi, car Windows ouvrirait à l’ouverture de session une copie laissée dans le dossier
Démarrage. Une copie antérieure n’est jamais écrasée : la suivante est
`.bak-2`. Seul `--replace` remplace une entrée faite à la main.

Une tâche de démarrage qu’OAR ne peut pas lire, par exemple une tâche qui enregistre le mot de passe
d’un autre compte et répond *Access is denied* (Accès refusé), n’est jamais considérée comme absente. L’état
indique `unknown, the boot task could not be read (<reason>)`, et chaque changement,
`--replace` compris, s’arrête avec `Nothing changed: the boot task could not be
read (<reason>).`

<a id="windows-wait"></a>

### Attendre TEMP et le lecteur des données <kbd>Ajouté en 0.9.14</kbd>

Les deux modes attendent avant de démarrer le relais : jusqu’à 5 minutes au total pour le
dossier `%TEMP%` et pour le lecteur du dossier de données, par exemple un disque RAM ou
un lecteur qu’un script de démarrage monte plus tard. Avant 0.9.14, le lanceur du démarrage système
attendait 2 minutes `%TEMP%` seulement, et l’entrée d’ouverture de session pas du tout.
Un dossier de données sur un partage réseau n’est pas attendu. Un `TEMP` ou `TMP` défini avec
des guillemets (`"D:\My Temp"`), ou qui désigne un dossier inexistant, est corrigé
pour le relais : les guillemets sont retirés, ou il utilise votre propre dossier temporaire.

Quand l’attente arrive à son terme, une ligne nomme ce qui manque encore et le relais
démarre quand même :

```text
[<date> <time>] Still missing after 300 s: data drive "R:\"; starting the relay anyway.
```

La ligne va dans `oar-web-relay-launcher.log` à côté du lanceur du démarrage
système, ou dans `oar-web-relay.log` dans le dossier OAR (`%APPDATA%\oar`) pour
l’entrée d’ouverture de session. Un relais dont le dossier de données ne peut toujours pas être créé s’arrête alors
avec une ligne qui nomme le dossier, et le code de sortie 78, au lieu d’une trace d’erreur.

<a id="windows-data"></a>

### Dossier de données des entrées Windows <kbd>Ajouté en 0.9.14</kbd>

Les deux entrées démarrent le relais sur la config, le dossier de données et le dossier de journaux qu’utilise
`oar start` : `%APPDATA%\oar\config.json`, `%APPDATA%\oar\data` et
`%APPDATA%\oar\logs` sur une installation globale. Avant 0.9.14, elles ne définissaient que le
fichier de config : un relais qu’elles démarraient gardait donc sa base de données, ses fichiers envoyés et ses journaux dans
`server\data`, `server\uploads` et `server\logs` à l’intérieur du paquet installé :
d’autres conversations qu’avec `oar start`, et perdues à la mise à jour suivante.
Mettez à jour depuis ces versions comme l’indique la
[note de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14).

Le relais met à jour de lui-même une entrée ou un lanceur généré par OAR (à partir de 0.9.0, ainsi que
l’ancien `copilot-remote-web-relay.cmd` d’avant le changement de nom) à son
premier démarrage après la mise à jour, sans confirmation administrateur. Une entrée que vous avez
modifiée, une entrée qui pointe vers un autre fichier de config et une entrée d’un relais démarré sur
ses propres dossiers de données sont laissées telles quelles. <kbd>Ajouté en 0.9.15</kbd> Elles comptent comme
faites à la main : `oar autostart <mode> --replace` les remplace en gardant une copie (voir
[Entrées qu’OAR n’a pas créées](#windows-hand-made)). Réécrire un lanceur pendant que le relais qu’il a démarré
tourne encore ne pose pas de problème. Les lanceurs passent la console en UTF-8 : un dossier utilisateur
dont le nom contient des caractères non ASCII garde ainsi ses chemins intacts.

<a id="macos"></a>

## macOS

Le service n’est pas encore disponible sous macOS. `oar service` le dit et indique
`oar start`. Après un redémarrage, lancez `oar start` pour redémarrer le relais. L’installateur
le démarre en arrière-plan.

<a id="wsl"></a>

## WSL

Le service Linux a besoin d’une session utilisateur systemd. Une distribution WSL n’en a une que si
systemd est activé. Sinon, `oar service install` s’arrête avec une indication :
définissez `systemd=true` sous `[boot]` dans `/etc/wsl.conf`, puis redémarrez la distribution
depuis Windows avec `wsl --terminate <distro>`. D’ici là, utilisez `oar start`. Il en va
de même pour un conteneur ou tout Linux sans session utilisateur systemd.

<a id="updates"></a>

## Mises à jour

[`oar update`](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#cli) demande au relais en cours d’exécution de redémarrer de lui-même, ce qu’il fait une fois sa
queue inactive. C’est vrai aussi avec le service Linux : elle n’interrompt donc
pas les turns ; <kbd>Ajouté en 0.9.20</kbd> le relais y confie ensuite le redémarrage à
systemd, si bien que tout le service tourne avec le nouveau code. Voir
[Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#restart). Le
service et les entrées de démarrage automatique lancent le paquet installé : ils font donc tourner la
nouvelle version après ce redémarrage. Mettre à jour le paquet ne touche jamais à la config
ni aux données. <kbd>Ajouté en 0.9.14</kbd> La seule exception est la mise à jour *vers* 0.9.14 depuis un
relais Windows en démarrage automatique, dont les données étaient dans le paquet : voir la
[note de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14).

<a id="by-platform"></a>

## Par plateforme

| | Linux | Windows | macOS | WSL |
|---|---|---|---|---|
| Installation | `oar service install` ou `oar autostart` | `oar autostart signin\|boot`, `oar setup`, **Settings** (l’un ou l’autre mode) ; `oar service install` (ouverture de session) | pas encore disponible | `oar service install` avec systemd activé |
| Ce qui tourne | service utilisateur systemd `oar` | script dans le dossier Démarrage, ou tâche planifiée `oar-relay` | rien | le service Linux |
| Tourne sans connexion | oui, avec le lingering | seulement *At system startup* | non | le lingering est activé comme sous Linux |
| Droits | les vôtres | aucun pour l’ouverture de session ; une confirmation administrateur pour le démarrage | sans objet | les vôtres |
| `oar stop` et `oar restart` | attendent les turns en cours ; pas avec `--now` | attendent les turns en cours | attendent les turns en cours | comme sous Linux |
| Après un redémarrage sans le service | `oar start` | `oar start` | `oar start` | `oar start` |

<a id="troubleshooting"></a>

## Si ça ne marche pas

| Ce que vous voyez | Que faire |
|---|---|
| `No systemd user session here, so there is no service to install.` | Conteneur, ou WSL sans systemd. Activez systemd (voir [WSL](#wsl)) ou lancez `oar start` |
| `The service is not supported on macOS yet.` | Utilisez `oar start` |
| `systemctl --user enable --now oar failed` | Lisez `systemctl --user status oar` et `journalctl --user -u oar` |
| Le service tourne, mais les sessions disent qu’un outil ou `node` est introuvable | L’unité a le `PATH` du moment où vous l’avez installée. Corrigez votre `PATH`, puis relancez `oar service install` |
| `Could not enable lingering`, ou `Lingering is off` dans `oar service status` | Lancez `loginctl enable-linger "$USER"`. D’ici là, le relais s’arrête quand vous vous déconnectez |
| `Left as it is: …/oar.service (hand-made)` | <kbd>Ajouté en 0.9.20</kbd> L’unité n’est pas celle qu’OAR écrit pour cette installation. Laissez-la, ou remplacez-la avec `oar service install --replace`, qui en garde une copie. Voir [Les unités qu’OAR n’a pas écrites](#linux-hand-made) |
| Un relais qui plante sans cesse est redémarré encore et encore | <kbd>Ajouté en 0.9.20</kbd> L’unité n’abandonne jamais, avec des attentes allant jusqu’à 5 minutes. `systemctl --user status oar` montre l’état, `journalctl --user -u oar` la raison |
| `Port 3333 is in use by another program` | Un autre programme, ou un relais avec un autre token, occupe le port. Arrêtez-le, ou choisissez-en un autre avec `oar setup --port <port>`, puis `oar restart` |
| Le relais a disparu après un redémarrage sur un serveur Linux | Le lingering est désactivé. Lancez `oar service status`, puis `loginctl enable-linger "$USER"` |
| `The relay starts at boot through a scheduled task` (Windows) | `oar service` ne change pas le mode au démarrage. Utilisez `oar autostart signin` ou `oar autostart off`, ou **⚙️ Settings → General → Autostart (Windows)** |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | Une entrée faite à la main gêne ; les lignes suivantes la nomment. Supprimez-la vous-même, ou lancez le même changement avec `--replace`. Voir [Entrées qu’OAR n’a pas créées](#windows-hand-made) |
| `Nothing changed: the administrator prompt was declined.` (Windows) | Relancez la commande et confirmez l’invite sur le bureau du PC lui-même |
| `Nothing changed: the boot task could not be read (…)` (Windows) | Souvent *Access is denied* : la tâche enregistre le mot de passe d’un autre compte. Examinez-la dans le Planificateur de tâches en tant qu’administrateur, et supprimez-la ou modifiez-la vous-même |
| `no answer at the administrator prompt within 2 minutes` (Windows) | Personne n’a confirmé l’invite à temps. Une invite confirmée plus tard peut encore effectuer le changement : vérifiez avec `oar autostart status` |
| `Still missing after 300 s: …` dans `oar-web-relay-launcher.log` ou `oar-web-relay.log` (Windows) | Le lecteur ou le dossier `%TEMP%` nommé n’était pas là dans les 5 minutes suivant le démarrage. Vérifiez le script ou le programme qui le monte. Voir [Attendre TEMP et le lecteur des données](#windows-wait) |
| Le relais se termine avec le code 78 et le service ne le redémarre pas | Il n’a pas pu tourner sur ses données : un autre relais détient le verrou, deux bases de données contiennent chacune du travail plus récent, ou le dossier de données ne peut pas être créé. La ligne avant la sortie indique le cas et quoi faire ; voir [Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#starting) |
| Après la mise à jour, les conversations qu’affichait un relais Windows en démarrage automatique ont disparu | Avant 0.9.14, ce relais les gardait dans le paquet. Voir la [note de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-14) |

D’autres problèmes de démarrage sont traités dans
[Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29#troubleshooting). Pour installer OAR
au départ, voir [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/getting-started/autostart/">oar.sh/fr/docs/getting-started/autostart/</a>. Les modifications faites ici sont écrasées.</sub>
