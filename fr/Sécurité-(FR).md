<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Security) · [Deutsch](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un relais a une seule personne qui en répond : vous. Depuis la 0.9.27, tout ce qui
parle au relais a un identifiant à lui, de moindre portée. Les agents
reçoivent un token à eux, chaque navigateur détient une session plutôt que le token
du relais, et les relais associés se connectent avec des clés. Cette page dit ce que chacun peut
faire, ce que vous voyez dans **Settings → Security** (Réglages → Sécurité), et ce qui reste ouvert. Pour ce
qu’un relais expose en général, voir [Vue d’ensemble de la sécurité](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29).

<a id="credentials"></a>

## Qui détient quoi

| Identifiant | Qui le détient | Ce qu’il ouvre |
|---|---|---|
| Le token du relais | Vous, dans votre gestionnaire de mots de passe. Le relais n’en garde que le hash | Tout. Vous connectez un navigateur avec lui et associez des relais avec lui |
| Une session de navigateur | Chaque navigateur connecté, dans son cookie, avec une clé de preuve dans le stockage de la page | Ce que vous pouvez faire dans l’interface web |
| Un token d’agent | Chaque session (`OAR_AGENT_TOKEN`), et la commande `oar` | Les routes dont les agents ont besoin, aucune des vôtres |
| Une clé de relais | Un relais associé, une clé par sens | Seulement les routes par lesquelles les relais s’appellent |
| Un lien de connexion | La personne à qui vous le donnez, une fois, pendant 10 minutes | Une nouvelle session de navigateur |
| <kbd>Ajouté en 0.9.39</kbd> Une clé de liaison du navigateur | Une [extension de navigateur liée](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29), sur la machine du relais. Le relais n’en garde que le hash | Le socket de l’extension, rien d’autre |

<a id="agent-tokens"></a>

## Ce que les agents peuvent faire, et ce qui vous revient

L’environnement de chaque session reçoit `OAR_AGENT_TOKEN`, un token lié à la
conversation de cette session. Le worker de la session, sa CLI et ses outils, ainsi que les
propres outils d’agent d’OAR appellent le relais avec lui. Les agents ne trouvent plus le token du relais
nulle part : ni dans l’environnement, ni sur la ligne de commande, ni dans `config.json`, les journaux ou
un fil de conversation.

Un token d’agent peut :

- lire les sessions, les réglages et la consommation ;
- <kbd>Ajouté en 0.9.47</kbd> envoyer un prompt à une session uniquement par `relay_tool` `send` (voir
  [Prompts des agents et des scripts](#prompts)) ;
- <kbd>Ajouté en 0.9.47</kbd> pour sa propre session et les sessions qu’il a démarrées uniquement : arrêter
  un turn, un sous-agent ou une tâche d’arrière-plan, l’archiver, la compacter, la relancer et
  la renommer, changer sa racine de workspace ou son brouillon, et la faire entrer dans un
  [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) existant ou l’en sortir. Sur toute
  autre session, ces actions répondent 403 et ne changent rien : `AUTH_RELAY_TOOL_REQUIRED`
  nomme l’action de `relay_tool` qui le fait selon la règle des agents
  (`update_session`, `archive`, `stop`), le reste vous revient ;
- exécuter ses propres turns ;
- <kbd>Ajouté en 0.9.46</kbd> changer le mode, le modèle, l’effort, la fenêtre de
  compactage auto ou le thinking d’une session uniquement par `relay_tool`
  `update_session`, selon la règle des agents : la route qu’utilise la zone
  de saisie répond 403 `AUTH_RELAY_TOOL_REQUIRED` à un token d’agent ;
- afficher ses propres cartes de question et de plan ;
- <kbd>Ajouté en 0.9.47</kbd> vous écrire dans Telegram avec `relay_tool` `notify`,
  uniquement par les [bots liés à sa propre session](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#notify),
  au plus 10 messages par session et par heure (429
  `NOTIFY_RATE_LIMITED`). Une session archivée ou d’import est refusée. Ce que
  chaque liaison envoie relève de votre seul réglage ;
- utiliser [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29), les événements du relais
  et les planifications ;
- utiliser les fichiers, les lecteurs, git et les fichiers envoyés, ainsi que les
  [aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) de sa propre conversation ;
- <kbd>Ajouté en 0.9.34</kbd> via `relay_tool`, créer un nouveau groupe seulement avec votre
  [accord](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups) ;
- [mettre un redémarrage du relais en file](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#queued) avec une
  raison, et l’annuler.

Ceci vous revient à vous seul, et un token d’agent reçoit `403 AUTH_PERSON_REQUIRED` :

- **répondre à une carte de question ou l’ignorer**, y compris une carte ordinaire d’une autre
  conversation, un [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check),
  une carte d’approbation ou une carte de plan. `answer_question` de `relay_tool` répond *Only
  the person can answer questions; ask them in the relay UI* ;
- l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox) ;
- les réglages, les connexions aux fournisseurs, les associations, les appareils push et les liens partagés ;
- supprimer une session, et créer, renommer ou supprimer des groupes ;
- un redémarrage immédiat, un simple arrêt, les mises à jour et les installations ;
- la connexion en direct de l’interface web.

Le token d’une session n’agit que pour cette session : `relay_tool` refuse un appel pour
une autre conversation (`AUTH_CONVERSATION_MISMATCH`), et un agent ne démarre de nouvelles
sessions que par `create_session` de `relay_tool`, où s’appliquent votre **Allow** (Autoriser)
et la limite de sessions. Quand un agent définit `owner_approved`, le relais
l’ignore.

Les scripts que vous exécutez sur l’hôte du relais utilisent les mêmes tokens : dans une session,
`Authorization: Bearer $OAR_AGENT_TOKEN` ; hors d’une session,
[`oar agent-token`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#agent-token) affiche un token.
Aucun des deux n’est le token du relais. Un script qui n’envoie aucun token reçoit `401` *The relay
token is no longer in the config; use OAR_AGENT_TOKEN*.

<a id="prompts"></a>

### Prompts des agents et des scripts <kbd>Ajouté en 0.9.47</kbd>

Un agent n’envoie un prompt à une session que par `relay_tool` `send` (relais « this »
et l’id de la session), où s’appliquent le garde-fou anti-boucle, les limites de sauts et
de débit, la carte du mode ask et la vérification du modèle. Un `POST /api/message` direct
avec un token d’agent, et un changement de facturation accompagné d’un message, répondent
`403 AUTH_RELAY_TOOL_REQUIRED` avant que quoi que ce soit ne soit enregistré, changé ou
désarchivé : pour chaque session, celle de l’agent comprise, et pour le token qu’affiche
`oar agent-token`. Un message `cd …` à une session qui n’est pas celle de l’agent ni une
qu’il a démarrée est refusé de la même façon.

Un script sur l’hôte du relais peut lui aussi utiliser `relay_tool` : le token de
`oar agent-token` sur `POST /api/remote-relays/tool` avec
`{ "conversationId": "<the session it acts for>", "action": "send", "args": { "relay": "this", "session": "<the target>", "text": "…" } }`.
Cela fonctionne tant que **Agents may start and use sessions on this relay** est activé.

**Direct prompts from host scripts** (Prompts directs des scripts de l’hôte) dans
**Settings → Security** (Réglages → Sécurité), désactivé par défaut, permet à ce token, et au
token d’aucune session, d’envoyer lui-même un prompt à une session avec `POST /api/message`.
Un tel prompt contourne le garde-fou anti-boucle, les limites de sauts et de débit, la carte
du mode ask et la vérification du modèle. Il est mis en file selon l’état de la session : un
modèle, un effort, un mode, un fournisseur ou une facturation autre que ceux de la session,
un niveau de contexte ou des options d’image répondent `409 HOST_SCRIPT_SEND_CHANGE`, une
session archivée `409 HOST_SCRIPT_SEND_ARCHIVED`, et rien n’est enregistré. Une session
occupée le reçoit comme elle reçoit un prompt de vous. Le relais lit l’interrupteur à chaque
envoi, donc un changement s’applique aussitôt ; vous seul pouvez le voir ou le changer. Tant
qu’il est activé, tout processus de l’hôte qui peut exécuter `oar agent-token` peut envoyer
des prompts à vos sessions, y compris un agent qui a un shell.

<a id="browser-sessions"></a>

## Sessions de navigateur

La connexion échange une fois le token du relais, dans la boîte de connexion ou par une
adresse de connexion, contre une session de ce navigateur. Dès lors, le cookie du
navigateur contient la session, jamais le token, et le relais n’en garde qu’un hash.

- **Durée de vie.** Une session dure 30 jours après sa dernière utilisation et 400 jours au
  plus. Le relais en garde au plus 50 ; une nouvelle évince celle utilisée le moins
  récemment.
- **La clé de preuve.** La connexion donne aussi à la page un second secret, qu’elle
  garde dans son propre stockage et envoie avec chaque requête. Un navigateur envoie le
  cookie du relais à tous les ports de l’hôte du relais : un serveur de dev qu’un agent y fait tourner
  le reçoit donc quand vous ouvrez ce serveur. Sans la clé de preuve, le
  cookie n’ouvre rien d’autre que les pièces jointes, les images générées et les médias qu’un navigateur
  charge de lui-même (voir [Limites de cette protection](#not-closed)). Effacer les données du site dans
  le navigateur supprime la clé : ce navigateur se reconnecte.
- **La clé reste au relais.** La page n’envoie la clé de preuve qu’à l’adresse propre du
  relais, port compris, sous `/api/`. Une image qu’un agent place dans une réponse depuis une
  autre adresse, y compris un autre port de l’hôte du relais, ne la reçoit jamais, et n’a pas
  de 🖍️ dans la visionneuse.
- **Fichiers par chemin.** Un fichier que la page ouvre par son chemin (une image, une vidéo, un
  téléchargement, un PDF dans un nouvel onglet) porte une autorisation de fichier, `k`, dans son
  adresse. La page la demande avec sa clé de preuve. Elle ouvre ce seul fichier, uniquement avec
  le cookie de ce navigateur, pendant 10 minutes au plus, et la page la renouvelle au besoin :
  une longue vidéo continue donc. Un lien de fichier copié hors de la page cesse ensuite de
  fonctionner. Un `k` erroné ou expiré reçoit `403 AUTH_FILE_CAPABILITY`, la même réponse quel
  que soit le chemin : il ne révèle donc rien des fichiers.
- **Les adresses de médias portent une étiquette.** La [galerie de
  médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery) donne chaque adresse avec une étiquette `t` ; une
  adresse de média sans son étiquette reçoit `404`, quel que soit le demandeur : un cookie copié
  ne peut donc pas parcourir les médias. L’étiquette n’expire pas, mais quand
  `relay-secrets.json` est remplacé, les anciennes adresses de médias cessent de fonctionner et
  la galerie en donne de nouvelles.
- **Les navigateurs d’avant la 0.9.27** gardent le token dans leur cookie. Ce cookie
  n’ouvre plus rien : au démarrage de la page, elle l’échange une fois contre une session et
  sa clé de preuve, sans la boîte de connexion. Un onglet resté ouvert depuis avant la mise à
  jour exécute l’ancienne page et doit être rechargé une fois.
- **Déconnecté.** Un navigateur dont la session ne compte plus affiche *This
  browser was signed out* sur sa page de connexion ; une notification à laquelle vous répondez depuis
  lui indique *Signed out, open OAR*.
- **Les scripts ne créent pas de sessions.** Une requête avec le token du relais dans un
  en-tête `Authorization` agit en votre nom sans session et n’ajoute jamais de
  navigateur à la liste.

<a id="settings"></a>

### Settings → Security (Réglages → Sécurité)

**Settings → Security** concerne qui peut utiliser ce relais. Les agents et les relais
associés ne peuvent pas l’ouvrir.

- **Browsers signed in** (Navigateurs connectés) liste chaque navigateur qui a une session ici, celui-ci
  en premier et marqué *this browser* (ce navigateur) : son nom, tiré du navigateur et du système qu’il a
  signalés jusqu’à ce que vous le renommiez avec **Rename** (Renommer) ; quand et comment il s’est connecté (le token
  du relais, un lien de connexion, le terminal, ou repris d’avant les sessions),
  quand il a été vu pour la dernière fois et sa dernière adresse. Un navigateur dont la dernière
  requête a atteint le relais depuis son propre hôte, par un proxy ou un tunnel qui s’y trouve,
  affiche *this host (forwarded for …)* (cet hôte, relayé pour …), avec l’adresse relayée entre
  parenthèses.
- **Sign out** (Se déconnecter) sur une ligne met aussitôt fin à la session de ce navigateur, ferme sa connexion
  en direct et arrête ses notifications push. **Sign out all other
  browsers** (Déconnecter tous les autres navigateurs) ne garde que celui-ci ; **Sign out this browser** (Déconnecter ce navigateur) fait apparaître la
  boîte de connexion ici. Chacun demande d’abord.

<a id="new-signins"></a>

### Avis de nouvelle connexion

Quand un navigateur se connecte avec le token du relais, un lien de connexion ou le terminal,
tous les autres navigateurs connectés en sont avertis avant la fin de la connexion :

- une seule ligne dans la bannière sous l’en-tête, quel que soit leur nombre : *New
  browser signed in: <name>, <address>, via …*, avec **Sign it out** (Le déconnecter) et
  **Got it** (Compris), ou *3 new browsers signed in (latest: …)*. **Show all** (Tout afficher) ouvre
  la liste par-dessus la conversation, chaque navigateur avec la façon et le moment de sa connexion
  et **Sign it out** ; un seul **Got it** les ignore tous ;
- une notification push *New browser signed in*, même quand un appareil a
  l’app ouverte, à chaque appareil qui détient une session autre que la nouvelle. Elle a une
  action **Sign it out**, et un appui ouvre **Settings → Security**.
  Plusieurs en moins de 5 minutes se remplacent l’une l’autre. L’interrupteur est **A new browser
  signed in** (Un nouveau navigateur s’est connecté) dans
  [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) (Réglages → Notifications).

Une connexion qui atteint le relais depuis son propre hôte, par un proxy ou un tunnel qui s’y
trouve, affiche *this host*, avec l’adresse relayée entre parenthèses, jamais cette adresse
seule.

Le relais garde les avis pendant 7 jours. Chaque navigateur les ignore pour lui seul,
si bien qu’une nouvelle session ne peut pas cacher sa propre connexion aux autres. Un navigateur
qui se reconnecte voit de nouveau les avis des 7 derniers jours, y compris ceux qu’il avait
ignorés. L’avis d’une connexion par le terminal reste tant que ce navigateur est connecté, quel
que soit le nombre de connexions qui suivent.

<a id="another-device"></a>

## Connecter un autre appareil

Vous n’avez plus besoin de taper le token du relais sur un téléphone.

1. Sur un navigateur connecté, ouvrez **Settings → Security → Sign in another
   device** (Réglages → Sécurité → Connecter un autre appareil) et appuyez sur **Make a sign-in link** (Créer un lien de connexion).
2. Ouvrez le lien sur l’autre appareil, ou appuyez sur **Show QR code** (Afficher le QR code) et scannez-le
   avec l’appareil photo de cet appareil.

Le lien (`…/?signin=…`) connecte un navigateur, une seule fois, dans les 10 minutes. L’onglet
indique le temps qu’il lui reste. La première personne qui l’ouvre est connectée : ne le montrez
ou ne l’envoyez donc que là où vous seul pouvez le voir. Le QR code se masque de nouveau au bout d’une
minute, quand vous quittez la page ou fermez les réglages, une fois le lien utilisé ou
expiré, et avec **Hide QR code** (Masquer le QR code). Un nouveau lien met fin au précédent, et un
redémarrage du relais y met fin aussi.

Sur l’hôte du relais, [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#url)
affiche un tel lien et son QR code dans un terminal, pour l’adresse qu’un téléphone
joint. Le relais en crée au plus 3 en 10 minutes, et un nouveau lien remplace le précédent,
qui ne fonctionne alors plus ; la commande le signale. La liste des
navigateurs indique *from the terminal (oar url --sign-in)* pour un navigateur qui
s’est connecté de cette façon.

Deux relais joints sous le même nom d’hôte avec des ports différents
(`host:3333`, `host:3334`) partagent un même cookie de connexion dans un navigateur et se déconnectent
l’un l’autre. Donnez à chacun son propre nom d’hôte.

<a id="relay-token"></a>

## Le token du relais

Le token du relais est l’identifiant de la personne : gardez-le dans votre gestionnaire de mots de passe.
Le relais n’en garde que le hash, dans `relay-secrets.json` dans le dossier de données ; voir
[Où se trouvent les secrets](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#secrets). Les nouveaux tokens
commencent par `oaro1_` ; un token d’une version antérieure continue de fonctionner.

- **Il n’est affiché qu’une fois.** [`oar setup`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#setup) dans
  un terminal affiche une fois un nouveau token, avec un lien de connexion et un QR code.
  Sans terminal (un service, un script, un agent),
  rien n’affiche de token, car cette sortie finit dans des journaux que les agents peuvent lire.
- **`oar url` n’affiche aucun token.** Le relais ne le peut pas : il ne détient que le hash.
- **Vous l’avez perdu ?** Connectez un autre appareil depuis un navigateur encore
  connecté, ou remplacez le token. Sans navigateur connecté, exécutez `oar setup
  --new-token` dans un terminal sur l’hôte du relais.

<a id="rotate"></a>

### Générer un nouveau token du relais

**Settings → Security → Relay token** (Réglages → Sécurité → Token du relais) indique si un token est défini, que le
relais n’en garde que le hash, et quand il a été créé ou remplacé pour la dernière fois.
**Generate new relay token** (Générer un nouveau token du relais) demande d’abord, *The current token stops working at
once. Signed-in browsers stay signed in; agents keep working.*, puis affiche
une fois le nouveau token :

- masqué jusqu’à ce que vous appuyiez sur **Show** (Afficher), avec **Save in password manager** (Enregistrer dans le gestionnaire de mots de passe), pour que votre
  gestionnaire de mots de passe propose de le garder sous le nom du relais, **Copy** (Copier) et
  **Copy pairing link** (Copier le lien d’association) ;
- quand l’ancien token a été utilisé pour la dernière fois par autre chose qu’une page de navigateur,
  comme un script ou un relais associé plus ancien, et depuis quelle adresse ;
- les relais associés qui appellent encore avec l’ancien token, chacun avec **Open
  there** (Ouvrir là-bas), qui ouvre les **Settings → Relays** (Réglages → Relais) de ce relais avec **Add a relay** (Ajouter un relais)
  prêt pour le lien d’association. Les relais qui se connectent avec une clé continuent de fonctionner et
  ne sont pas listés.

Fermer la boîte de dialogue retire le token de la page. Videz votre presse-papiers
après l’avoir collé : l’historique du presse-papiers le garde.

Ce qui change aussitôt : l’ancien token cesse de fonctionner. Les navigateurs connectés restent
connectés, les agents, leurs tokens et les workers de session continuent, et les relais
associés à clé continuent de fonctionner. Un script qui envoyait l’ancien token a besoin du nouveau,
ou mieux de `OAR_AGENT_TOKEN`. Dans un terminal, `oar setup --new-token` fait
la même chose une fois que vous avez tapé `NEW`, et redémarre le relais.

Un relais que la 0.9.26 ou une version antérieure a démarré par `oar copilot`, ou démarré
avec un `--token` manuel, garde l’ancien token sur la ligne de commande de son superviseur
jusqu’à ce qu’il soit arrêté et redémarré une fois. Faites-le avant de générer un nouveau token ;
voir [Notes de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-27).

<a id="banner"></a>

### La bannière et la pastille de recommandation

Après la mise à jour vers 0.9.27, une bannière sous l’en-tête indique *Your relay token
was readable by agents until this version. Generate a new one.* **Generate new
token** (Générer un nouveau token) ouvre la boîte de dialogue ci-dessus ; **Dismiss** (Ignorer) la masque, une fois pour tout le
relais. Tant qu’un nouveau token reste recommandé après que vous avez ignoré la bannière,
l’onglet **Security** garde une petite pastille et la ligne du token une étiquette *Recommended* (Recommandé),
jusqu’à ce que vous remplaciez le token.

La bannière indique aussi *The relay token was changed outside OAR* quand le token
a changé sans que le relais le fasse : un `authToken` remis dans
`config.json`, ou un `relay-secrets.json` modifié. Ignorez-la si c’était vous ;
sinon, générez un nouveau token. Seule votre propre page connectée l’affiche, jamais
une vue partagée.

<a id="protected-files"></a>

## Fichiers que le relais ne sert jamais

Quel que soit l’identifiant, token du relais compris, les routes de fichiers d’OAR ne servent
ni ne modifient jamais les propres fichiers du relais : `relay-secrets.json`, la base de données
(`oar.db` avec ses fichiers `-wal` et `-shm`, ses sauvegardes et une sauvegarde en cours
d’écriture) et `config.json`. Elles répondent `403 FILE_PROTECTED`. L’[explorateur de
fichiers](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#changes) ne peut ni les renommer, ni les déplacer, ni les
supprimer, pas plus qu’un dossier qui en contient un, et la galerie de médias n’en sert jamais un
qu’un message nomme. Un lien symbolique ou un lien physique vers l’un d’eux est refusé aussi.
Cela ne les tient à l’écart que des routes de fichiers : le shell d’un agent peut toujours les
lire (voir [Limites de cette protection](#not-closed)).

<a id="paired-relays"></a>

## Relais associés

Les [relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) ne gardent plus le
token du relais de l’autre. Avec la 0.9.27 ou plus récente des deux côtés, l’association utilise une fois le token
du lien d’association de l’autre relais, pour échanger des clés. Dès lors, chaque relais
se connecte à l’autre avec sa propre clé, qui n’ouvre que les routes par lesquelles les relais
s’appellent : jamais les réglages, les fichiers, l’association, la facturation d’une session, ni
la réponse à une carte ou à une question par sa propre route (`403
REMOTE_RELAY_PEER_SCOPE`). <kbd>Ajouté en 0.9.44</kbd> Vos réponses depuis l’Inbox d’un relais
associé n’arrivent que par sa route de réponse, contrôlées selon le type de la carte
face au niveau de ce relais-ci pour ce relais-là : **prompt** pour les questions, les
cartes de question, les cartes de plan et les déménagements de projet, **full**, réglé
par le propriétaire de ce relais-ci, pour les cartes d’approbation et les autorisations
Claude Cloud. Un appel d’agent y est refusé, et on n’y répond jamais à un Safety
check. Remplacer le
token d’un relais ne casse plus une association à clé. Les relais associés auparavant passent aux
clés d’eux-mêmes en une minute environ une fois que les deux tournent en 0.9.27.

- **Dans les deux sens.** Avec **Also add this relay there** (Ajouter aussi ce relais là-bas) coché, chaque relais reçoit une
  clé de l’autre.
- **Sens unique.** Décoché, le token du lien ne sert qu’à l’ajout, en mémoire,
  et n’est jamais conservé. L’autre relais donne à celui-ci une clé entrante uniquement et le liste
  comme **Inbound only** (Entrant uniquement) : il n’appelle jamais ce relais, et son **Remove** (Retirer)
  révoque aussitôt la clé. Ici, la ligne indique **One way** (Sens unique).
- **Le token pendant l’ajout.** Avec la 0.9.27 des deux côtés, le token du lien n’est
  gardé qu’en mémoire, le temps de l’ajout, et n’est jamais écrit dans la base de données une fois
  qu’une clé fonctionne. Seul un ajout qui se termine sans clé qui fonctionne (un relais plus
  ancien, ou un échange qui a échoué) le stocke, jusqu’à ce qu’une clé fonctionne. Un token stocké
  puis abandonné ainsi peut rester lisible dans les pages libres de la base de données et dans
  son `oar.db-wal` jusqu’à ce que SQLite les réutilise ; si cela compte pour vous,
  remplacez le token de ce relais.
- **Re-pair** (Réassocier) dans **Settings → Relays** échange de nouveau les clés en un clic.
  Quand plus rien de ce que ce relais détient ne fonctionne là-bas, ou que l’autre relais est
  plus ancien, il ouvre **Add a relay** avec l’adresse déjà remplie : collez le lien
  d’association de ce relais-là, et l’entrée est mise à jour sur place.
- **Renew key** (Renouveler la clé) et **Revoke key** (Révoquer la clé) agissent sur un relais. Les clés se renouvellent d’elles-mêmes
  tous les 30 jours. Une clé révoquée reste nulle jusqu’à ce que vous la renouveliez, ou jusqu’à
  ce que ce relais-là soit de nouveau ajouté à partir du lien d’association de ce relais-ci, ce
  qui lui redonne une clé qui fonctionne. Seuls le retrait du relais *et* la génération d’un
  nouveau token du relais l’excluent pour de bon.

<a id="origins"></a>

### Origines vérifiées et non vérifiées

Un prompt venant d’un relais associé nomme le relais dont la clé l’a connecté, sous
le nom que vous lui avez donné ici, jamais ce que la requête dit d’elle-même.

- **Vérifiée.** Un prompt arrivé avec une clé. Il peut faire ce que les
  [limites](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#limits) permettent.
- **Non vérifiée.** Un relais sans clé confirmée ici (un OAR antérieur à la
  0.9.27, ou une clé pas encore confirmée) atteint encore ses sessions, mais son
  prompt affiche une étiquette **claimed** (non vérifié), l’agent lit « (unverified) » dans sa ligne
  d’en-tête, et il n’ouvre rien : pas d’accès en réponse, pas de saut autorisé, pas de suppression des
  notifications push, ni questions non bloquantes ni surveillances. L’agent qui envoie apprend pourquoi. Les prompts
  enregistrés avant la 0.9.27 sont aussi lus comme non vérifiés.
- **Déclarations refusées.** Une clé qui se présente comme un autre relais est refusée
  (`REMOTE_RELAY_ORIGIN_MISMATCH`), tout comme n’importe quel autre identifiant qui
  se présente comme un relais doté d’une clé (`REMOTE_RELAY_PEER_KEY_REQUIRED`).
  Chaque refus est journalisé et compté sur la ligne de ce relais, *N refused claims
  since start*, et le premier par relais place un avis dans l’Inbox.
- **Une identité modifiée est retenue.** Dès qu’un relais a une clé, ou que ce relais détient
  une clé de lui, son adresse et son id de relais sont épinglés. S’ils changent, ou qu’un autre
  relais répond à son adresse, ses clés sont révoquées, ce relais ne lui envoie rien de ce qu’il
  détient pour lui (la clé qu’il a donnée à ce relais, ou un token), et rien de nouveau
  n’est émis tant que vous n’avez pas appuyé sur **Confirm** (Confirmer) sur sa ligne. Remettre
  l’adresse à celle pour laquelle il a reçu ses clés lève une retenue que seul le changement
  d’adresse avait posée.

Les questions d’un relais associé reçoivent leur réponse sur ce relais, en y étant connecté.
L’Inbox les affiche en lecture seule avec **Open there**, et pour un relais en 0.9.27
avec des boutons d’option qui ouvrent la question là-bas dans une petite fenêtre ; voir
[Questions et Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox).
<kbd>Ajouté en 0.9.44</kbd> Quand ce relais permet à celui-ci d’y répondre, on y répond
aussi dans l’Inbox d’ici ; voir [Cartes d’un relais
associé](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#paired-answers).

<a id="browser-link"></a>

## Liaison du navigateur <kbd>Ajouté en 0.9.39</kbd>

Une [extension de navigateur liée](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29)
détient sa propre clé, `oarb1_…`, qu’elle obtient une fois contre un code
d’association, `oarbc1_…`.

- **Le code** ne vit que dans la mémoire du relais, vaut une fois, pendant 10
  minutes, et un nouveau remplace le précédent.
- **La clé.** Le relais n’en stocke que le SHA-256, et ce hash est lui-même un
  identifiant : la poignée de main du socket prouve qu’on le connaît, par un
  HMAC sur un nonce frais dans chaque sens. Il n’est donc jamais journalisé,
  exporté ni renvoyé par une route. La clé ouvre le socket de l’extension et
  rien d’autre : aucune route d’API ne l’accepte.
- **Local uniquement.** L’association et le socket de l’extension ne
  répondent qu’aux requêtes venant de l’hôte du relais lui-même, qu’aucun
  proxy ni tunnel n’a relayées, jamais à travers les tunnels, et seulement
  depuis l’`Origin` propre de l’extension (`chrome-extension://<id>`), que le
  socket attache à un id d’extension liée. Les mauvais codes et les mauvaises
  preuves comptent pour un verrouillage à part, dix par minute, pas pour celui
  du token du relais.
- **Ce que les agents atteignent.** Les agents n’atteignent un navigateur
  qu’avec le réglage **Agents may use linked browsers** (Les agents peuvent
  utiliser les navigateurs liés) activé et votre autorisation sur une carte.
  Ils ne voient que les onglets que vous partagez dans l’extension, et
  n’agissent sur une page, c’est-à-dire exécuter du code ou naviguer, que dans
  un onglet partagé en mode debug ; les agents d’un relais associé seulement si
  vous permettez à ce relais d’utiliser vos navigateurs liés.
- **La ligne d’audit.** Le relais journalise une ligne par appel, refus
  compris : op, onglet, liaison, un id de conversation court, le relais
  appelant et le code de la réponse, jamais ses arguments ni son résultat.
  Chaque champ ne garde que des lettres, des chiffres, `_`, `.`, `:` et `-`,
  si bien que rien de ce qu’envoie un relais associé ou l’extension ne peut
  commencer une ligne à soi.

<a id="pipelines"></a>

## Pipelines <kbd>Ajouté en 0.9.45</kbd>

Un [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) exécute du travail sur le relais sans que
vous suiviez chaque étape ; c’est donc vous qui fixez sa portée, pas les
agents qui l’utilisent.

- **Des autorisations par pipeline.** Un agent lit librement les pipelines
  et les exécutions. En lancer ou en piloter un demande votre **Allow** sur
  sa carte : une *autorisation d’exécution* le lance tel quel, commandes de
  script comprises, et ne laisse pas l’agent les changer ; une *autorisation
  de modification* le laisse aussi changer ce que les scripts exécutent, sans
  redemander. Une autorisation prend fin avec la session de l’agent. Créer un
  pipeline demande le droit d’agent **Create pipelines** (Créer des
  pipelines). Voir [L’autorisation d’exécution](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#grant).
- **Les attentes sont à vous.** Vous seul répondez au point de validation
  d’une exécution, à la carte d’une étape échouée, à celle d’un élément d’un fan-out sans tentatives restantes et à une carte de limite d’images, sur la carte ou dans l’onglet Runs ; un token d’agent et un
  relais associé ne le peuvent pas. **Allow** et **Raise** sur une carte de
  limite d’images ne comptent que si vous répondez sur la page propre de ce
  relais.
- **Le dossier des pipelines** limite l’endroit où tourne le travail des
  pipelines : le dossier de travail d’une étape de script, celui d’un
  exécuteur avec des espaces réservés et le fichier miroir doivent s’y
  trouver, les liens qui en sortent sont refusés, et le relais ne revient
  jamais à la racine du workspace quand il a disparu. Seul le dossier de
  travail est limité : le programme d’un script peut se trouver n’importe où,
  et il tourne sous l’utilisateur du relais. Vous seul réglez le dossier ;
  les agents et les relais associés ne peuvent ni le lire ni le changer. Voir
  [Le dossier des pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#folder).
- **Ce qu’un script reçoit.** Un script tourne sans shell, avec une courte
  liste des variables du relais (`PATH`, dossiers temporaire et personnel,
  paramètres régionaux, `CUDA_*`, `NVIDIA_*`, quelques noms système) et ses
  propres chemins `OAR_*` ; les clés d’API et tout le reste en sont exclus. Ce
  qu’il a lancé se termine avec l’étape.
- **Les secrets** des étapes http se définissent dans **Settings → Security →
  Secrets** (Réglages → Sécurité → Secrets) et ne sont plus jamais affichés.
  Leurs valeurs ne quittent jamais le relais, sont remplacées par
  `[secret NAME]` dans les sorties, les erreurs et les réponses, et les
  agents et les relais associés ne peuvent ni les définir, ni les lire, ni
  les lister. Ils sont stockés tels quels dans la base de données du relais,
  non chiffrés : protégez le dossier de données comme les tokens eux-mêmes.
- **Relais associés.** *Read only* laisse les agents de l’autre relais lister
  et lire les pipelines et les exécutions, *Read and prompt* aussi lancer et
  piloter les exécutions, *Full* aussi modifier les pipelines ; les
  autorisations s’appliquent à eux de même. Les pipelines d’un relais associé
  n’exécutent ici des étapes de script, ou n’appellent les pipelines de ce
  relais, que si vous cochez **run pipeline scripts for it** (exécuter des
  scripts de pipeline pour lui) sur sa ligne, avec *Full* dans les deux
  sens : *Full* pour lui ici, et sa permission pour ce relais-ci *Full* elle
  aussi. Un tel script utilise le dossier des pipelines de ce relais, et ses
  refus nomment ce relais, pas le chemin du dossier.
<a id="sensitive-files"></a>

## Modifications de fichiers sensibles

Les sessions Claude, Claude API et DeepSeek vous demandent avant une modification d’un fichier que
Claude Code marque comme sensible, parce qu’un changement à cet endroit peut modifier le comportement de git, d’un
shell ou d’un outil : fichiers de démarrage du shell comme `.bashrc`, `.npmrc`, et
tout ce qui se trouve sous `.git/` ou `.claude/`, entre autres. Une telle modification attend sur une carte
[Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#sensitive-files) dans
tous les modes du relais, autopilot compris, avec le fichier et le changement complet, et
**Allow once** (Autoriser une fois) et **Deny** (Refuser). Vous seul pouvez y répondre : un token d’agent et la
clé d’un relais associé sont refusés. Elle n’autorise jamais plus que cette seule modification, et
une carte sans réponse laisse le fichier inchangé. Un agent ou un relais associé qui
surveille la session ne reçoit que la première ligne fixe de la carte et la ligne `File:`,
jamais le changement.

Lire un tel fichier, ou en envoyer un par le relais, ne demande rien, pas plus qu’une commande
qui l’écrit d’une façon que Claude Code ne signale pas. La carte contrôle les modifications de
l’agent ; ce n’est pas un bac à sable.

<a id="safe-folders"></a>

## Dossiers sûrs <kbd>Ajouté en 0.9.46</kbd>

Claude Code demande l’accord d’une personne avant certaines commandes, comme
un `rm -rf` du dossier de travail ; OAR affiche ces demandes sous forme de
carte [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check).
**Settings → Security → Safe folders** (Réglages → Sécurité → Dossiers sûrs)
liste des dossiers dans lesquels une telle demande passe sans la carte quand
il s’agit d’une suppression et que chaque chemin qu’elle nomme se trouve
strictement sous l’un d’eux. Aucun n’est listé au départ.

<a href="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-safe-folders.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46" alt="Réglages d’OAR sur l’onglet Security, à Safe folders : deux dossiers listés, Agent worktrees dans /home/dev/worktrees et /home/dev/scratch, chacun avec Remove, et le formulaire Folder, Label et Add en dessous"></picture></a>

- **Qui les définit.** Vous uniquement. Un agent de ce relais ou d’un relais
  associé lit ces réglages sans la liste, et une modification venant de lui
  est refusée (403) sans que rien n’en soit appliqué.
- **Quels dossiers.** Un chemin complet (sous Windows avec son lecteur).
  Refusés à l’enregistrement : un chemin réseau ou de périphérique, un chemin
  avec un segment `.git`, une racine, votre dossier personnel ou un dossier
  qui le contient, et le dossier de données ou de config du relais ou un
  dossier dedans ou au-dessus.
- **Quelles commandes.** Un seul `rm` ou `rmdir` simple (options seulement
  `-r -R -f -d -v`, `--recursive --force --dir`), ou un seul `Remove-Item`
  PowerShell (aussi `rm`, `del`, `ri`, `rd`, `rmdir` sous Windows) avec
  exactement un chemin et seulement `-Recurse` et `-Force`. Pas de deuxième
  commande, de pipe, de redirection, de variable ni de glob. `git clean`,
  `find -delete` et `cmd /c` ne sont pas couverts.
- **Quels chemins.** Chaque chemin doit être absolu, sans segment `.`, `..`
  ou `.git`, et se trouver strictement sous un dossier sûr, tel qu’écrit
  comme après résolution de ses liens : jamais le dossier sûr lui-même. La
  vérification porte sur les chemins que nomme la commande, pas sur ce
  qu’ils contiennent : une jonction ou un lien symbolique dans l’arborescence
  peut mener hors du dossier sûr, et Windows PowerShell 5.1 aurait supprimé,
  selon certains signalements, ce vers quoi pointe une jonction de
  l’arborescence. Gardez un dossier qui contient des jonctions (un
  `node_modules` lié, par exemple) hors de vos dossiers sûrs, ou supprimez
  d’abord ses jonctions.
- **Ce qui reste.** Les cartes de fichiers sensibles, toute autre demande
  réservée à une personne et les refus fermes de Claude Code lui-même ne
  changent pas. Une suppression autorisée ainsi est consignée dans le journal
  du worker de la session avec le libellé du dossier.
- **Quelles sessions.** Claude, Claude API et DeepSeek seulement ; les
  sessions Copilot, Cursor et Grok n’affichent pas de telle carte.

<a id="not-closed"></a>

## Limites de cette protection

Les tokens d’agent séparent les outils des agents des vôtres. Ce ne sont pas un bac à sable : un
agent tourne sous le même utilisateur du système d’exploitation que le relais, et cet utilisateur peut
encore faire ce qui suit.

- **Modifier les fichiers du relais.** Un agent peut écrire `relay-secrets.json`,
  `config.json`, la base de données ou le code du relais, puis mettre un redémarrage en file, et
  ainsi installer un token à lui. Le relais ne fait que le remarquer : à son démarrage, il
  compare le hash du token avec une copie dans sa base de données et signale *The
  relay token was changed outside OAR*. Un agent qui modifie les deux peut passer
  outre. À partir du même fichier, il peut aussi fabriquer le token d’agent de n’importe quelle session.
  Les routes de fichiers refusent ces fichiers, mais le shell d’un agent ne passe pas par elles.
- **Utiliser les chemins du terminal.** Les vérifications de terminal d’`oar setup --new-token`
  et d’`oar url --sign-in` sont un frein, pas une frontière : un agent peut simuler un
  terminal ou appeler la route avec `oar agent-token`. Une connexion faite ainsi
  est annoncée à tous les autres navigateurs, comme ci-dessus, et affiche « via the terminal »
  dans la liste des navigateurs. Déconnectez un tel navigateur, puis remplacez le token.
- **Prendre la session d’un navigateur sur l’hôte du relais.** Un navigateur sur la même
  machine et sous le même utilisateur garde son cookie et sa clé de preuve là où cet utilisateur peut les
  lire. Les deux ensemble forment une session complète : qui les détient peut faire ce que vous
  pouvez faire dans l’interface web, y compris créer un nouveau token. Pour reprendre la main, générez un nouveau
  token du relais, connectez-vous avec, puis utilisez **Sign out all other browsers**. Un nouveau
  token seul ne déconnecte aucun navigateur.
- **Lire le contenu ouvert par le seul cookie.** Les pièces jointes, les images générées et
  les médias indexés qu’un navigateur charge de lui-même, par leur id ou leur hash, s’ouvrent
  toujours avec le seul cookie, sans la clé de preuve : un serveur sur un autre port de l’hôte
  qui reçoit votre cookie peut donc les récupérer. Les fichiers par chemin n’en font pas
  partie : ils exigent la clé de preuve ou une autorisation de fichier. Un token d’agent lit
  tout cela de toute façon.
- **Lire les identifiants des relais associés** que ce relais garde dans sa
  base de données, et un token qu’il y a stocké un jour pour l’un d’eux, qui peut subsister
  dans les pages libres de la base de données. Une clé n’ouvre que les routes de relais là-bas, et **Revoke key** sur
  ce relais l’annule.
- **Trouver une ancienne copie du token** d’avant la 0.9.27 : historique du shell, une
  sauvegarde, un `config.json` copié, ou la ligne de commande du superviseur d’un relais
  qu’`oar copilot` d’une version antérieure ou un `--token` manuel a démarré, jusqu’à ce que ce relais soit arrêté et
  redémarré une fois. Si des agents ont tourné sur ce relais auparavant, générez
  un nouveau token après la mise à jour.
- **Arrêter le relais.** Un processus du même utilisateur peut y mettre fin : les vérifications de la commande
  `oar` avant un arrêt sont donc une commodité, pas une protection.
- <kbd>Ajouté en 0.9.46</kbd> **Contourner la sélection d’outils d’une session.** La
  sélection [🧰 Tools](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#tools) est une sélection,
  pas un bac à sable. Avec `relay_tool` ou `preview` désactivé, le relais
  refuse le token d’agent de cette session sur ces deux outils (403
  `TOOL_DISABLED`) ; il ne vérifie ni vous, ni le token `cli`, ni le token
  d’une étape de pipeline, ni la clé d’un relais associé. Le token propre de
  la session atteint toujours ce qu’il atteint sans `relay_tool`, entre
  autres un message à une session existante, les réglages d’une session selon
  les règles habituelles, l’archivage, les groupes, et ses abonnements et
  planifications. Un outil intégré désactivé est retiré à l’agent autant que
  son fournisseur le permet, mais une session avec le shell activé peut faire
  le même travail avec des commandes, ou créer le token `cli`
  (`oar agent-token`) et appeler toute route permise à un agent.

Le token du relais lui-même ouvre toujours tout, pour quiconque le détient.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/security/">oar.sh/fr/docs/security/</a>. Les modifications faites ici sont écrasées.</sub>
