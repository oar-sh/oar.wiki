<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Browser-link) · [Deutsch](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La liaison du navigateur permet aux agents de regarder les pages sur
lesquelles vous travaillez dans votre propre Chrome. L’extension de navigateur
OAR lie un profil Chrome au relais de la même machine, vous y partagez des
onglets un par un, et un agent les examine avec l’action `browser` de
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#browser). Il ne voit
que les onglets que vous partagez, dans le mode que vous donnez à chacun, et
seulement après que vous l’avez autorisé sur une carte.

L’extension est un programme à part : installez-la dans Chrome sur la machine
où tourne le relais. Cette page couvre le côté du relais : lier un
navigateur, le réglage et la carte, ce que les agents peuvent faire et ce qui
passe aux relais associés.

Usages typiques :

- **Un bug de mise en page.** « Regarde la page de paiement que j’ai partagée
  et dis-moi pourquoi le bouton passe à la ligne dans une fenêtre étroite. »
- **Une requête qui échoue.** « Vérifie la console et le réseau de l’onglet
  partagé pendant que j’envoie le formulaire. »

<a id="linking"></a>

## Lier un navigateur

1. Ouvrez **⚙️ Settings → Browser link** (Réglages → Liaison du navigateur) et
   touchez **Make a pairing code** (Créer un code d’association). Le code
   (`oarbc1_…`) vaut une fois, pendant 10 minutes ; un nouveau code remplace
   le précédent.
2. Dans l’extension, saisissez l’URL du relais que l’onglet affiche sous
   **Relay URL for the extension** (URL du relais pour l’extension)
   (`http://127.0.0.1:<port>`, par exemple `http://127.0.0.1:3333`) et le
   code.
3. L’extension échange le code contre sa propre clé (`oarb1_…`) et se
   connecte. **Linked browsers** (Navigateurs liés) la liste : son libellé,
   *Connected* ou *Not connected* (connecté ou non connecté), quand elle a été
   liée et vue pour la dernière fois, son id d’extension et les onglets
   qu’elle partage. **Revoke** (Révoquer) supprime la liaison et ferme sa
   connexion.

<kbd>Ajouté en 0.9.44</kbd> La liste marque aussi ses entrées :

- **Une entrée remplacée** : une entrée non connectée, suivie d’une association
  plus récente du même nom de navigateur, affiche *replaced* (remplacé) avec
  l’heure de cette association, jusqu’à ce qu’elle soit révoquée ou se
  reconnecte.
- **Le même nom deux fois** : deux navigateurs connectés qui portent le même
  nom (celui de l’extension par défaut est « Chrome ») fonctionnent tous les
  deux, et aucun n’est marqué.
- **L’indication** : chaque entrée qui n’est pas remplacée dit *Share from the
  copy with this ID. Another copy of the extension cannot reach agents.*

Le manifeste de l’extension a une clé fixe, si bien que son id est le même
dans tous les dossiers. Une copie avec un autre id, chargée avant l’ajout de
la clé ou dont le manifeste a été modifié, est un autre navigateur pour ce
relais, et ses partages ne l’atteignent jamais. Tout cela se lit dans la
liste ; rien de plus n’est enregistré.

La liaison et la connexion passent uniquement par loopback : l’extension doit
tourner sur la machine du relais. Le relais refuse les deux quand une requête
est passée par un tunnel ou un proxy, même sur la même machine. Lier de
nouveau la même extension remplace sa liaison et sa clé.

<a id="allow"></a>

## Le réglage et la carte

Deux choses doivent dire oui avant qu’un agent n’atteigne un navigateur :

- **Agents may use linked browsers** (Les agents peuvent utiliser les
  navigateurs liés), un réglage du relais dans **Settings → Browser link**,
  désactivé par défaut. Désactivé, tout appel répond
  `REMOTE_RELAY_BROWSER_DISABLED`, et <kbd>Ajouté en 0.9.41</kbd> aucun agent ne reçoit les
  [événements d’onglet](#events).
- **La carte.** Le premier appel `browser` d’une conversation affiche une
  carte avec l’op et l’onglet. **Allow once** (Autoriser une fois) vaut pour
  cet appel seulement. Après **Allow for this session** (Autoriser pour cette
  session), les appels suivants de cette conversation ne demandent plus rien,
  quels que soient l’op et l’onglet, ops de debug comprises. **No** (Non)
  donne `REMOTE_RELAY_BROWSER_DECLINED`. Elle s’affiche dans tous les
  [modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) : *plan*, *ask*, *agent* et
  *autopilot*. Les appels qui arrivent pendant que la carte est ouverte
  l’attendent : **Allow for this session** les laisse passer, **No** les
  refuse, et après **Allow once** chacun demande sur sa propre carte. Une op
  qui demande le mode debug dit sur la carte qu’elle peut exécuter du code
  dans la page et la modifier.

`relay_tool` atteint un navigateur lié quand le réglage est activé, même sans
relais associé et avec les sessions d’agent désactivées. <kbd>Ajouté en 0.9.44</kbd> Chaque
session a `relay_tool`, chez chaque fournisseur sauf Claude Cloud (son sandbox n’en a pas, comme avant). `list_relays` montre alors le relais avec
`browser: { linked, connected, tabs }`, des nombres seulement ; `relay_info`
montre la même chose.

<a id="modes"></a>

## Onglets et modes

L’extension décide de ce qui est partagé : un onglet est partagé quand vous
l’y partagez, dans l’un de deux modes, et le reste jusqu’à ce que vous
arrêtiez, le mettiez en pause ou qu’il expire. Le relais garde les onglets
partagés du dernier rapport de l’extension : `tabId`, `url`, `title`, `site`,
`mode`, `paused` et `expiresAt`.

| Op | Mode dont l’onglet a besoin | À quoi elle sert |
|---|---|---|
| `status` | aucun | l’extension et sa liaison |
| `tabs` | aucun | les onglets partagés ; le relais répond lui-même |
| `open` | aucun | vous demander de partager un onglet (vous attend jusqu’à 2 minutes) |
| `dom` | look | les éléments de la page |
| `styles` | look | les styles calculés |
| `layout` | look | tailles et positions |
| `scroll` | look | faire défiler la page ou un élément |
| `screenshot` | look | une image de l’onglet |
| `console` | look | les messages de console de la page |
| `network` | look | les requêtes de la page |
| `eval` | debug | exécuter du JavaScript dans la page |
| `cdp` | debug | une commande du Chrome DevTools Protocol |
| `emulate` | debug | émuler un appareil, un viewport ou une caractéristique média |
| `navigate` | debug | charger une autre adresse dans l’onglet |
| `reload` | debug | recharger l’onglet |

Un onglet partagé en mode debug accepte aussi les ops de look. Une op de debug
dans un onglet que l’extension a signalé en dernier en mode look est refusée
par le relais lui-même avec le code de l’extension `DEBUG_MODE_REQUIRED`, et
rien n’est envoyé au navigateur. La carte passe d’abord : le relais vérifie le
mode après votre autorisation, si bien qu’un onglet passé en debug pendant que
la carte est ouverte compte. Ce que prend chaque op figure dans la
documentation propre de l’extension.

L’appel exact, ses délais et ses codes d’erreur sont dans la
[référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#browser).

<a id="screenshots"></a>

## Captures d’écran

Un `screenshot` est écrit dans un fichier sur le relais dont l’agent l’a
demandé, et la réponse porte `image: { path, width, height, mime, bytes }` au
lieu de l’image. L’agent l’affiche avec une image Markdown de ce chemin. Les
fichiers se trouvent dans `<data folder>/browser-screenshots/<conversation>/`,
lisibles par l’utilisateur du relais seulement (PNG, JPEG ou WebP, vérifiés
d’après leurs premiers octets). Ils sont élagués après chaque nouveau fichier
et au démarrage du relais : les fichiers de plus de 14 jours, puis les plus
anciens d’abord tant que l’ensemble dépasse 1 Go.

<a id="paired"></a>

## D’un relais à l’autre

Un agent du relais A peut utiliser un navigateur lié au relais B :

- **Sur le relais B**, où se trouve le navigateur : son propriétaire coche
  **may use my linked browsers** (peut utiliser mes navigateurs liés) sur la
  ligne du relais A dans [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#agents-may)
  (Réglages → Relais), désactivé par défaut et présent aussi sur une ligne
  entrante uniquement, et a activé **Agents may use linked browsers**.
- **Sur le relais A**, où tourne l’agent : le relais B est
  [déverrouillé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#unlock) dans la
  conversation et a la permission **Full** (Accès complet). La carte
  s’affiche sur A, pour vous, comme pour les navigateurs propres de ce relais.

Le relais B n’accepte un tel appel que d’une association en cours, avec
**Accept prompts from other relays' agents** (Accepter les prompts des agents
d’autres relais) activé, son réglage activé et A autorisé, et n’affiche pas de
carte à lui. Une capture revient sous forme de données et est écrite sur A.
Sans **may use my linked browsers** pour A, la réponse est
`REMOTE_RELAY_FORBIDDEN` ; un relais sous un OAR plus ancien répond
`REMOTE_RELAY_UNSUPPORTED`.

<a id="events"></a>

## Événements d’onglet

Un agent qui [surveille](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) avec les
événements `browser_tab_shared` et `browser_tab_unshared` est réveillé quand
vous partagez un onglet ou cessez d’en partager un. Les événements ne
viennent que s’ils sont nommés, et n’ont pas besoin de sessions. Un onglet qui
n’est plus partagé dit pourquoi : `closed`, `paused`, `expired` ou
`disconnected`, un navigateur absent plus de 30 secondes.

<kbd>Ajouté en 0.9.41</kbd> Ils suivent **Agents may use linked browsers**, comme un appel
`browser`, car l’adresse et le titre d’un onglet peuvent en dire autant que la
page elle-même. Ils n’ont pas besoin d’une carte à eux : un abonnement qui ne
nomme qu’eux ne surveille aucune session.

- **Réglage désactivé :** un abonnement qui nomme l’un des deux est refusé avec
  403 `REMOTE_RELAY_BROWSER_DISABLED`, avant toute carte, et rien n’est
  enregistré. Cela vaut même quand d’autres événements sont nommés à côté.
- **Réglage désactivé plus tard :** le désactiver arrête les nouveaux
  événements d’onglet et jette ceux que ce relais garde encore : ceux qui
  attendent dans le regroupement de 30 secondes, un digest ou des heures
  calmes, ou la prochaine récupération d’un relais associé. Le réactiver avant
  qu’ils ne soient partis n’en ramène aucun. L’abonnement reste. Chaque
  événement est contrôlé quand il se produit et de nouveau quand il partirait.
- **Déjà en route :** un événement d’onglet déjà écrit dans un message
  d’événements qui attend dans la file de l’agent peut encore atteindre
  l’agent après le changement.
- **Réglage réactivé :** les événements suivants arrivent ; ceux de la période
  où il était désactivé, non.
- **Sur un relais associé :** le réglage propre de ce relais doit être activé,
  et il doit permettre à ce relais-ci d’utiliser ses navigateurs liés. Sans le
  réglage, la réponse est `REMOTE_RELAY_BROWSER_DISABLED` ; sans l’accès,
  `REMOTE_RELAY_FORBIDDEN`. Les deux sont contrôlés de nouveau à chaque
  événement et avant chaque récupération. Le contrôle ne couvre que les
  événements encore gardés sur le relais du navigateur : un événement que le
  relais qui surveille a déjà récupéré peut encore y être livré, avec son
  propre regroupement, digest ou heures calmes. Le réglage du relais qui
  surveille concerne ses propres navigateurs et ne change rien ici.

Avant 0.9.41, les événements d’onglet atteignaient un abonnement quoi que dise
le réglage.

<a id="log"></a>

## Ce que le relais garde et journalise

Chaque appel laisse une ligne dans le journal du relais qui détient le
navigateur, et un appel refusé avant d’y arriver (le réglage, la carte, la
limite de débit, un relais verrouillé), une dans le journal du relais qui l’a
refusé :

```text
[browser-link] <op> tab=<id> link=<id> conv=<8 characters> from=<relay> → ok|<code> <ms>ms
```

Elle ne contient jamais les arguments de l’op ni son résultat. De la clé de
l’extension, le relais ne garde qu’un hash ; voir
[Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-link).

<a id="limits"></a>

## Limites

| Limite | Valeur |
|---|---|
| Un code d’association | une fois, pendant 10 minutes |
| Mauvais codes ou mauvaises preuves | 10 en une minute verrouillent la liaison et les nouvelles connexions pour le reste de cette minute (429 `BROWSER_LINK_LOCKED` avec `Retry-After`) ; ce verrouillage ne compte pas pour celui du token du relais |
| Appels `browser` | comptent dans les 60 appels `relay_tool` par minute d’une conversation |
| Un message de l’extension | 48 Mo ; une capture d’environ 25 Mo y tient |
| Captures | 14 jours, 1 Go au total |

<details>
<summary>Le protocole, en bref</summary>

Pour qui construit ou vérifie une extension :

- **Association :** `POST /api/browser-link/pair` avec `{ code, extensionId,
  userAgent?, label? }` et l’`Origin` propre de l’extension
  (`chrome-extension://<id>`, 32 lettres de a à p) répond
  `{ key, linkId, relay: { id, name } }`. Le relais ne garde que le SHA-256 de
  la clé.
- **Le socket :** `GET /api/browser-link/socket` (une montée en WebSocket),
  depuis l’`Origin` d’une extension liée seulement. En 5 s : le relais envoie
  `challenge` avec un nonce, l’extension répond `hello` avec une preuve HMAC
  sur ce nonce faite avec le hash de la clé, et le relais répond `welcome` avec
  sa propre preuve sur le nonce de l’extension. La clé elle-même ne voyage plus
  après l’association.
- **Trames après `welcome` :** l’extension envoie `state` (ses onglets
  partagés), `result`, `ping` (toutes les 20 s ; le relais répond `pong`) et
  `bye` ; le relais envoie `call` et `cancel`. Une liaison sans aucune trame
  pendant 60 s est morte.
- **Codes de fermeture :** 4400 erreur de protocole, 4401 non autorisé (une
  mauvaise preuve, ou la liaison a été révoquée), 4403 interdit (une autre
  origine), 4409 remplacé (un socket vivant par liaison : un nouveau ferme
  l’ancien), 4429 verrouillé.
- **D’un relais à l’autre :** le relais A envoie l’appel à B avec sa clé
  (`POST /api/remote-browser/call`) ; B a besoin de `browserAccess` pour A. Un
  relais qui accepte ces appels indique `remoteRelays.browser: 1` dans son
  identité.

</details>

<a id="by-provider"></a>

## Par fournisseur

Rien ne diffère : tout fournisseur dont les agents ont
[`relay_tool`](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29#by-provider) peut utiliser
`browser`.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/browser-link/">oar.sh/fr/docs/agents-together/browser-link/</a>. Les modifications faites ici sont écrasées.</sub>
