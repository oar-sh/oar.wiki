<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un relais a un seul propriétaire et un seul token du relais (la boîte de connexion l’appelle
le token d’accès). Qui le détient a le contrôle total du relais et, à travers ses
agents, du compte utilisateur sous lequel le relais tourne. <kbd>Ajouté en 0.9.27</kbd> Les navigateurs, les agents
et les relais associés ne le détiennent plus : chacun reçoit un identifiant à lui, de moindre
portée, décrit dans [Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29). Cette page dit d’où vient le
token, comment un navigateur ou un script le présente, qui peut se connecter,
ce qui est joignable sans lui, et que faire s’il fuite.

<a id="token"></a>

## Le token

`oar setup` crée le token (43 lettres, chiffres, `-` et `_` aléatoires, depuis la
0.9.27 après le préfixe `oaro1_`). <kbd>Ajouté en 0.9.27</kbd> Le relais n’en garde que le
hash SHA-256, dans `relay-secrets.json` dans son dossier de données, lisible par vous seul
hors Windows : ni dans `config.json`, ni dans l’environnement, ni sur la ligne de commande, ni dans les
journaux. Un token d’une version antérieure continue de fonctionner ; le premier démarrage de la 0.9.27
y déplace un `authToken` qu’il trouve dans `config.json` et le retire de la
config. Voir [Où se trouvent les secrets](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#secrets).

`oar setup` dans un terminal affiche une fois un nouveau token, avec une adresse de connexion et un
QR code : gardez-le dans votre gestionnaire de mots de passe. Sans terminal (un service, un script, un agent), rien n’affiche de token, car cette
sortie va dans des journaux que les agents peuvent lire. [`oar url`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#url)
affiche l’adresse sans token ; `oar url --sign-in` affiche à la place un lien de connexion
à usage unique. Si vous n’avez pas de token et qu’aucun navigateur n’est encore connecté, exécutez
`oar setup --new-token` dans un terminal sur l’hôte du relais.

Un `--token <value>` sur la ligne de commande du relais n’est lu qu’au tout premier
démarrage, quand aucun token n’est encore stocké. Ensuite, il est ignoré avec un
avertissement, car d’autres processus de l’hôte peuvent lire une ligne de commande.

<a id="present"></a>

### Les façons de le présenter

| Façon | Utilisée par |
|---|---|
| La boîte de connexion, **Enter your access token to connect** (Saisissez votre token d’accès pour vous connecter), puis **Connect** (Se connecter) | Un navigateur qui n’est pas connecté. Un token erroné affiche *Invalid token* (Token non valide) ; une boîte vide affiche *Please enter a token* (Veuillez saisir un token). La boîte est un formulaire que votre gestionnaire de mots de passe peut remplir |
| La partie `?token=` de l’adresse de la page | Un navigateur, la première fois. La page retire le token de la barre d’adresse et l’échange contre une [session de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions). <kbd>Ajouté en 0.9.11</kbd> Cela ne fonctionne que sur l’adresse de la page : les adresses d’API, de fichiers et de ressources n’acceptent pas de `?token=` |
| Un lien de connexion, `?signin=…` | <kbd>Ajouté en 0.9.27</kbd> Un navigateur de plus, une seule fois, dans les 10 minutes, sans le token. Voir [Connecter un autre appareil](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device) |
| Un en-tête `Authorization: Bearer <token>` | Les scripts et les appels d’API. Il ne crée pas de session de navigateur. Sur l’hôte du relais, les scripts utilisent plutôt un [token d’agent](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens) |

Le token n’est jamais lu dans le corps d’une requête ni, depuis la 0.9.11, dans la
query d’une requête. Si une requête porte à la fois un en-tête et le cookie, le relais
utilise l’en-tête. Une valeur erronée n’est pas ignorée : un en-tête erroné est refusé
même quand le cookie est bon.

> [!WARNING]
> **Un token dans l’adresse**
>
> La première requête de la page, `/?token=...`, porte le token dans son
> adresse. Le token peut donc se retrouver dans l’historique du navigateur, dans les journaux d’un
> proxy inverse ou d’un tunnel placé devant le relais, et partout où vous copiez
> l’adresse. La page le retire de la barre d’adresse après le chargement, et
> aucune autre requête ne prend le token dans l’adresse. Préférez la boîte de connexion ou un
> [lien de connexion](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device) quand vous le pouvez.

> [!NOTE]
> **Les scripts qui utilisaient `?token=`**
>
> Jusqu’à la 0.9.10, le relais acceptait `?token=` sur chaque requête. Un script qui
> appelle avec lui des adresses d’API, de fichiers ou de ressources reçoit maintenant `401` : envoyez
> plutôt `Authorization: Bearer <token>`. Voir les
> [Notes de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-11).

<a id="cookie"></a>

### Le cookie de connexion

<kbd>Ajouté en 0.9.27</kbd> Le cookie, `copilot_auth`, contient la session du navigateur, jamais
le token. Il est HttpOnly, donc les scripts de la page ne peuvent pas le lire, `SameSite=Lax`,
limité à l’hôte (les autres hôtes du même domaine ne le reçoivent pas), et `Secure` quand
le relais est joint en HTTPS, y compris derrière un proxy TLS que le relais
[approuve](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#trustproxy). Une session dure
30 jours après sa dernière utilisation et 400 jours au plus. Avec le cookie, la page envoie aussi
la clé de preuve de la session ; le cookie seul n’ouvre que les pièces jointes, les images
générées et les médias qu’un navigateur charge de lui-même. Un fichier par chemin exige la clé
de preuve ou une autorisation de fichier, `k`, que la page ajoute à l’adresse du fichier pour
10 minutes au plus. Voir [Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions).

Une écriture qui arrive avec le cookie depuis un autre site, y compris une page sur un autre port
de l’hôte du relais ou un hôte voisin du même domaine, reçoit `403
AUTH_CROSS_SITE`. Indiquez dans
[`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#allowedorigins) les origines supplémentaires sous lesquelles un proxy sert le relais.

<a id="revoke"></a>

### Se déconnecter et révoquer un appareil

<kbd>Ajouté en 0.9.27</kbd> **Settings → Security** (Réglages → Sécurité) liste chaque navigateur connecté, avec
**Sign out** (Se déconnecter) pour chaque navigateur, **Sign out all other browsers** (Déconnecter tous les autres navigateurs) et **Sign out this
browser** (Déconnecter ce navigateur). Un navigateur déconnecté à cet endroit perd aussitôt sa connexion en direct et ses notifications
push. Voir [Settings → Security](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#settings).
Se déconnecter ne change pas le token.

<a id="rotate"></a>

### Renouveler le token

<kbd>Ajouté en 0.9.27</kbd> Utilisez **Generate new relay token** (Générer un nouveau token du relais) dans **Settings → Security**,
ou dans un terminal sur l’hôte du relais :

```bash
oar setup --new-token
```

`oar setup --new-token` a besoin d’un terminal, vous demande de taper `NEW`, affiche une fois le nouveau
token et redémarre le relais (voir [oar setup](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#setup)).
Dans les deux cas :

- **L’ancien token cesse aussitôt de fonctionner.** Un script ou un relais associé qui
  l’envoie encore reçoit `401`.
- **Les navigateurs connectés le restent**, et les agents, leurs tokens et les
  workers de session continuent.
- **Les relais associés** qui se connectent avec une clé à eux continuent de fonctionner. Un
  relais qui appelle encore avec le token de ce relais (un OAR antérieur à la 0.9.27) a besoin
  du nouveau lien d’association ; voir [Générer un nouveau token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#rotate).
- **Les liens de partage et les liens d’aperçu** ont leurs propres tokens et ne sont pas
  concernés.

Pour exclure aussi tous les navigateurs, générez le nouveau token, connectez-vous avec,
puis utilisez **Sign out all other browsers**.

<a id="network"></a>

## Qui peut se connecter

`localhostOnly` dans la config décide où le relais écoute :

| `localhostOnly` | Option de setup | Le relais écoute sur | Joignable depuis |
|---|---|---|---|
| `true` (par défaut) | `oar setup --local`, ou la réponse 1 | `127.0.0.1` | Cette machine uniquement |
| toute autre valeur | `oar setup --lan`, ou la réponse 2 | `0.0.0.0` (toutes les interfaces) | Tout appareil qui peut joindre l’adresse et le port de la machine |

Seuls le booléen `true` et le texte `"true"` (casse indifférente) comptent comme local.
`false`, `null`, `1`, `"yes"` et toute autre valeur ouvrent le relais au
réseau ; la valeur par défaut ne s’applique que si la clé manque. `oar setup` écrit
la clé à `true` ou `false`. Un changement demande `oar restart`.

`oar setup`, `oar url` et `oar status` lisent la clé autrement : pour eux, seul le
booléen `false` compte comme accès LAN, et `oar doctor` n’affiche
`localhostOnly: no` que pour `false`. Avec une valeur comme `null` ou `"no"`,
le relais écoute sur toutes les interfaces alors que ces commandes affichent *this machine
only* (cette machine uniquement). Limitez la clé à `true` ou `false`. Voir
[config.json](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29).

Sur un LAN, le token est le seul verrou : le relais ne vérifie pas d’où vient une
requête. Avec l’accès *this machine only*, un téléphone ne peut pas se connecter
tant que vous n’activez pas l’accès LAN ou n’utilisez pas un [tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29). `localhostOnly` n’a pas
d’effet sur les tunnels gérés, qui se connectent vers l’extérieur depuis la machine.

Un relais placé derrière un [proxy](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29) ou un tunnel sur la même machine peut rester en
*this machine only*. Les proxys dont le relais croit les en-têtes `X-Forwarded-*`
sont fixés par `trustProxy` (par défaut `loopback`) ; cela décide s’il
traite une connexion comme HTTPS et marque le cookie `Secure`.

<a id="table"></a>

## Ce qui demande le token

Tout ce qui lit ou modifie vos conversations, fichiers, réglages ou
agents demande le token ou, depuis la 0.9.27, un identifiant que le relais a délivré
à la place : une session de navigateur, un token d’agent ou la clé d’un relais associé. Ci-dessous,
« le token » désigne n’importe lequel d’entre eux. Voici les exceptions, et la liste
est complète.

| Chemin | Demande le token ? | Ce qu’il donne |
|---|---|---|
| `/` et `/index.html` | Non | L’app web et sa boîte de connexion |
| Les fichiers de script, de style et d’icônes de l’app web, `/sw.js`, `/socket.io/socket.io.js` | Non | L’app elle-même, qui ne contient aucune de vos données |
| `/manifest.webmanifest` | Non | Le manifeste d’installation. Il porte le [nom de l’app](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#name) que vous réglez dans **Settings** (Réglages) |
| `/shared/<link token>` | Non | La page d’une [conversation partagée](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) |
| `/api/shared/<link token>` et ses routes de présence, de fichiers envoyés et d’images générées | Non, mais un token de lien valide et non révoqué | Un accès en lecture seule à cette seule conversation. Voir [Partage](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) |
| Les liens d’aperçu sur l’hôte d’aperçu | Non, mais un token d’aperçu valide | L’app en aperçu seulement ; l’hôte d’aperçu ne sert pas le relais. Voir [Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) |
| `POST /api/telegram/<bot id>/webhook` | <kbd>Ajouté en 0.9.42</kbd> Non, mais un bot en mode webhook et son en-tête secret | Une mise à jour Telegram pour ce bot. Tout le reste, y compris un bot en mode interrogation, reçoit le même 401 vide. Voir [Le mode webhook](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#webhook) |
| `/api/...` (toutes les autres routes) | Oui | Conversations, réglages, fichiers, statut, aperçus, [association](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#pairing) |
| La connexion en direct (Socket.IO) | Oui, et <kbd>Ajouté en 0.9.11</kbd> un navigateur doit l’ouvrir depuis la propre adresse du relais | Les mises à jour en direct de l’app. Voir [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#allowedorigins) pour un proxy qui réécrit l’hôte |
| La connexion des workers au relais | Oui | Utilisée par les propres processus de vos agents sur cette machine |
| Les fichiers de vos lecteurs et du workspace, les fichiers envoyés et les images générées par leur propre adresse | Oui | Un lecteur de partage ne peut pas les charger ainsi ; les routes de partage ci-dessus servent ceux qu’utilise cette conversation. Voir [Médias et fichiers](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29) |

Il n’y a pas de point d’accès de santé ou de version sans authentification : `/api/status`, qu’appelle
`oar status`, demande le token.

Les liens de partage et les liens d’aperçu sont publics par conception. Le token aléatoire du lien
est leur seule protection ; fermez-les ou révoquez-les donc quand vous avez fini. Les fichiers que
le relais sert sont envoyés avec une politique de sandbox, de sorte qu’un fichier HTML ou SVG servi ne peut pas
exécuter de script sur l’origine du relais.

La connexion des workers ne répond qu’aux requêtes venant de la machine même du relais
qu’aucun proxy ni tunnel n’a transmises ; tout le reste est refusé avec `403` avant
la vérification du token. Les liens partagés passant par un tunnel ne sont pas concernés. Voir
[Le garde-fou des chemins du worker de session](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#path-guard).

<a id="protections"></a>

## Les protections à la connexion

- Pour la connexion et la connexion en direct, le relais compare les tokens en temps
  constant.
- <kbd>Ajouté en 0.9.11</kbd> **Dix tokens erronés bloquent une adresse pendant une minute.** Dix
  tokens erronés depuis une même adresse client en une minute, dans un en-tête, le
  cookie, la boîte de connexion ou une poignée de main de connexion en direct, font que le relais
  répond `429` à cette adresse avec `Retry-After` jusqu’à la fin de la minute, y compris
  pour le bon token. La boîte de connexion indique *Too many failed sign-in
  attempts. Try again in 42 seconds.* (Trop de tentatives de connexion échouées. Réessayez dans 42 secondes.) La même valeur erronée répétée compte
  une seule fois, donc un onglet avec un ancien cookie ne vous bloque pas. <kbd>Ajouté en 0.9.27</kbd> De
  plusieurs cookies de connexion dans une même requête, seuls les deux premiers sont lus, et chacun
  qui ne correspond à rien compte : de nombreuses valeurs dans une requête comptent donc parmi les
  dix tentatives comme toutes les autres. Le relais écrit dans le journal une
  ligne commençant par `[auth]` quand il refuse une adresse.
- Les requêtes venant de la machine même du relais qu’aucun proxy ni tunnel n’a transmises ne sont
  jamais comptées ni bloquées, pour que les workers du relais et les
  outils des agents continuent de fonctionner.
- L’adresse client est celle à laquelle le relais [fait confiance](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#trustproxy). Derrière un proxy sur
  une autre machine à laquelle le relais ne fait pas confiance, tous les clients ont l’adresse du proxy,
  et les tokens erronés d’un client les bloquent tous.
- Le blocage ralentit les tentatives de devinette ; il ne remplace pas un bon token. Gardez un
  token long et aléatoire : `oar setup` en génère un ; ne le remplacez pas par un
  mot court.
- La seule limite de débit sur les routes qui ne demandent pas de token concerne les signaux
  de présence des conversations partagées : 24 par tranche de 10 secondes pour chaque lien de partage et adresse client.
  <kbd>Ajouté en 0.9.11</kbd> L’adresse client suit `trustProxy`, comme le blocage, de sorte
  qu’un client ne peut pas choisir la sienne en envoyant `X-Forwarded-For`.
- <kbd>Ajouté en 0.9.27</kbd> Un lien de connexion erroné ou déjà utilisé compte pour le blocage comme
  un token erroné, tout comme une clé de relais associé erronée.
- Le token n’est pas écrit dans le journal. <kbd>Ajouté en 0.9.27</kbd> Chaque identifiant du
  relais (`oaro1_`, `oara1_`, `oars1_`, `oarc1_`, `oarp1_`) est retiré de son
  journal d’après sa forme, et le proxy des aperçus n’en transmet jamais.

<a id="agents"></a>

## Les agents et le token

<kbd>Ajouté en 0.9.27</kbd> Les agents ne reçoivent pas le token du relais. Chaque session reçoit un token
d’agent à elle, `OAR_AGENT_TOKEN`, qui ouvre les routes dont les agents ont besoin et
aucune des vôtres : répondre aux cartes de question, les réglages, les associations et le reste
vous reviennent. Voir [Ce que les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens).

Un agent tourne toujours sous l’utilisateur du relais, sur la machine du relais ; donc
tout ce que cet utilisateur peut faire sur la machine, on peut demander à un agent de le faire. Ce
que cela laisse ouvert est décrit dans [Limites de cette protection](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#not-closed).

Le relais ne communique pas aux agents la clé ou le token d’un relais associé : les agents
joignent un relais associé à travers ce relais, qui l’ajoute
([Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#addresses)).

<a id="http"></a>

## HTTP en clair sur un LAN

Avec l’accès LAN et une adresse `http://`, le token et le cookie traversent le
réseau sans chiffrement. Quiconque peut observer ce trafic peut lire le token. Utilisez
cela sur un réseau de confiance, ou placez HTTPS devant. Le cookie n’est pas marqué
`Secure` en HTTP en clair.

L’installation d’OAR comme app et les notifications push demandent HTTPS ou `localhost` ;
aucune des deux ne fonctionne donc sur une adresse LAN en clair : voir
[Installer comme app](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29) et
[Notifications](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29).

<a id="leaked"></a>

## Si vous pensez que le token a fuité

1. Générez un nouveau token : **Settings → Security → Generate new relay token**,
   ou `oar setup --new-token` dans un terminal sur l’hôte du relais. L’ancien
   cesse aussitôt de fonctionner.
2. Connectez-vous avec le nouveau token si nécessaire, puis regardez **Browsers signed
   in** (Navigateurs connectés) et déconnectez chaque navigateur que vous ne reconnaissez pas, ou utilisez **Sign out all
   other browsers**.
3. Sur chaque relais associé à celui-ci qui appelle encore avec le token (un OAR
   antérieur à la 0.9.27), collez le nouveau lien d’association
   ([Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#troubleshooting)).
4. Vérifiez où le token a été stocké : scripts, historique du shell, adresse que vous avez
   collée dans un chat, et copies ou sauvegardes de `config.json` d’avant la
   0.9.27.
5. Arrêtez ou renouvelez les liens partagés dans **Settings → Sharing** (Réglages → Partage)
   ([Vos liens partagés](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#manage)) et fermez les aperçus que vous ne reconnaissez pas. Ceux-ci
   ont leurs propres tokens.
6. Si quelqu’un a pu utiliser le relais pendant qu’il était exposé, regardez ce que
   ses agents ont fait. Un détenteur du token peut lancer des agents qui exécutent des commandes sous
   l’utilisateur du relais.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/remote-access/access/">oar.sh/fr/docs/remote-access/access/</a>. Les modifications faites ici sont écrasées.</sub>
