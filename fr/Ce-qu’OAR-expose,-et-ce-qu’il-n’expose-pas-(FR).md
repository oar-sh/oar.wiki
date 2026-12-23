<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) · [Deutsch](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cette page rassemble, en un seul endroit, ce qu’OAR expose et ce qu’il n’expose pas. Chaque
fait a sa place sur une autre page ; chaque section se termine par un lien vers elle. La
version courte : un relais agit en votre nom, le token du relais en donne le contrôle total,
et quelques liens que vous créez sont publics à dessein. <kbd>Ajouté en 0.9.27</kbd> Qui détient
quel identifiant, et ce que les agents ne peuvent pas faire, est décrit dans
[Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29).

<a id="trust"></a>

## Le modèle de confiance

Un relais tourne sous un utilisateur du système d’exploitation, et ses agents tournent sous cet utilisateur avec
les droits de cet utilisateur. Tout ce que vous pouvez faire sur la machine, on peut demander à un agent
de le faire. Rien ne confine le shell d’un agent. Un agent peut lire la base de données (avec
les clés des fournisseurs et les identifiants des relais associés) et les fichiers de connexion
des fournisseurs. <kbd>Ajouté en 0.9.27</kbd> Il ne trouve plus le token du relais : le relais
n’en garde que le hash et donne à chaque session un [token
d’agent](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens) à elle, qui ne peut ni répondre à vos
cartes ni modifier les réglages et les associations. Le token du relais donne le contrôle total
du relais, et donc de ce que ses agents peuvent faire : qui le détient peut faire
exécuter des commandes sur l’hôte par un agent. OAR étend la portée de ces agents. Il n’ajoute aucun
bac à sable ; voir [Limites de cette protection](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#not-closed).

La seule exception est Claude Cloud, dont l’agent travaille sur un clone d’un dépôt
GitHub dans un bac à sable chez Anthropic, pas sur votre machine (voir
[Ce qui quitte votre machine](#leaves)).

<a id="touch"></a>

### Ce qu’un agent peut toucher

Le dossier de travail est l’endroit où un agent travaille. Ce n’est pas un mur. Voici ce qu’OAR
impose et ce qu’il n’impose pas :

| OAR impose | OAR n’impose pas |
|---|---|
| `workspaceRootAllowList` limite les dossiers dans lesquels une conversation peut être démarrée, et vers lesquels elle peut être déplacée avec [**Change CWD**](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#change-cwd) (Changer le dossier de travail). Non définie, tout dossier existant est autorisé. | Rien ne confine le shell d’un agent au dossier de travail. Il peut lire et écrire partout où l’utilisateur du relais le peut. |
| Les modes du relais indiquent à l’agent avec quelle liberté agir. Certains fournisseurs en imposent une partie : GitHub Copilot et OpenAI refusent tout ce qui n’est pas en lecture seule en *plan* et vous demandent d’abord en *ask*. | Claude et <kbd>Ajouté en 0.9.17</kbd> DeepSeek exécutent chaque outil sans vous demander, dans tous les modes, <kbd>Ajouté en 0.9.22</kbd> sauf un appel que Claude Code marque comme réservé à une personne et, <kbd>Ajouté en 0.9.27</kbd> dans tous les modes, une modification d’un fichier qu’il marque comme sensible, qui attendent sur un [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check). Les demandes de permission de Grok sont toutes approuvées. |
| <kbd>Ajouté en 0.9.45</kbd> Avec un [dossier des pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#folder) réglé, les étapes de script des pipelines, les dossiers de travail des exécuteurs avec des espaces réservés et les fichiers miroirs doivent s’y trouver ; sans lui, dans la racine du workspace. Vous seul le réglez. | Le dossier des pipelines limite le dossier de travail d’une étape, pas son programme ni ce que fait ce programme : un script tourne sous l’utilisateur du relais. Les sessions, l’explorateur de fichiers et les aperçus gardent la racine du workspace. |
| Un [aperçu statique](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#static) ne peut servir qu’un dossier situé dans le dossier de travail. | La liste d’autorisation ne vérifie pas le dossier **Default** (Par défaut), et elle ne limite pas ce que vous pouvez parcourir. |

Détails : [Limiter où les chats peuvent démarrer](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#allow-list),
[Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#by-provider) et
[Les agents et le token](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#agents).

<a id="public"></a>

## Joignable sans connexion

Tout ce qui lit ou modifie vos conversations, fichiers, réglages ou agents
demande le token du relais ou un identifiant que le relais a délivré. Voici les
exceptions :

| Quoi | Ce que cela expose | Comment le désactiver |
|---|---|---|
| La page de connexion et l’app statique | L’app web et sa boîte de connexion. Elle ne contient aucune de vos données. | Ce n’est pas désactivable. Gardez le relais hors d’internet (`localhostOnly`) ou placez des règles d’accès devant. |
| Un lien de partage (`/shared/…`) | Le fil de la conversation, en lecture seule, avec le modèle de chaque message. Les chemins de l’hôte du relais sont [filtrés](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#paths) (noms de fichiers seulement, par défaut), et les messages que vous avez [masqués](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#hide) ne sont pas envoyés. Chaque ouverture est [journalisée](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#access-log). | **Stop sharing** (Arrêter le partage) ou **Renew link** (Renouveler le lien) dans **Settings → Sharing** (Réglages → Partage), ou supprimez la conversation. L’ancienne adresse répond alors un simple 404. Un lien n’expire jamais. |
| Un webhook de pipeline (`/api/pipelines/hooks/…`) | <kbd>Ajouté en 0.9.45</kbd> Lance une exécution de ce [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#running) avec le corps JSON comme entrées, 256 Ko au plus et 30 appels par minute et par hook. Il faut le secret du hook dans l’en-tête `X-OAR-Hook-Secret` ; un secret faux ou absent, un hook inconnu et un hook que le fichier du pipeline ne nomme pas reçoivent tous le même `401` vide. | Il n’y en a aucun tant que vous n’avez pas créé de hook dans l’onglet **Triggers** (Déclencheurs) du pipeline. **New secret** (Nouveau secret) remplace le secret, **Delete…** (Supprimer…) met fin au hook. |
| Un lien d’aperçu | Le serveur de dev ou le dossier en aperçu. Le token aléatoire du lien est sa seule protection. | **Close** (Fermer) sur l’aperçu, ou `/preview close`. La lane est désactivée tant que vous ne la configurez pas. Un aperçu survit à un redémarrage du relais, et prend fin quand vous le fermez ou supprimez sa conversation. |

Une application Cloudflare Access devant le relais arrête aussi les lecteurs d’un
lien de partage, sauf si `/shared/*` et `/api/shared/*` sont laissés passer, ce qui rend
ces deux chemins publics à dessein
([Cloudflare Access](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29#access)).

Détails : [Vos liens partagés](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#manage),
[ce que voit un lecteur](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer),
[Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) et
[Ce qui demande le token](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#table).

<a id="signed-in"></a>

## Ce qu’un navigateur connecté peut joindre

Un navigateur connecté peut ouvrir chaque conversation du relais, et
il dispose de l’explorateur de fichiers. Sous Linux et macOS, la racine des lecteurs sert tout fichier que
l’utilisateur du relais peut lire, dans le dossier de travail ou non. Renommer et supprimer agissent
partout où cet utilisateur peut écrire, et une suppression ne passe pas par une corbeille. Sous Windows,
l’explorateur est limité aux lecteurs que le relais liste. La route média qui
affiche les images d’un agent fonctionne de la même façon : elle sert tout chemin absolu que
l’utilisateur du relais peut lire, mais seulement à une requête qui porte le token ou le
cookie de session d’un navigateur.

Détails : [L’explorateur de fichiers](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#drives),
[Images et médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#limits).

<a id="secrets"></a>

## Secrets

| Secret | Où il se trouve |
|---|---|
| Le token du relais | <kbd>Ajouté en 0.9.27</kbd> Seulement son hash, dans `relay-secrets.json` dans le dossier de données, lisible par le propriétaire seul. Gardez le token dans votre gestionnaire de mots de passe. Les navigateurs détiennent une session à eux, les agents un token d’agent, jamais le token du relais. |
| Un token de tunnel Cloudflare | `config.json` (`cloudflaredTunnel.token`) ou l’environnement. |
| Les clés d’API OpenAI, Cursor, <kbd>Ajouté en 0.9.17</kbd> DeepSeek et <kbd>Ajouté en 0.9.18</kbd> Claude API | La base de données. Elles ne sont jamais envoyées aux navigateurs. Chacune n’atteint que les workers de son propre fournisseur ; la clé DeepSeek ne quitte la machine que vers l’URL de base de DeepSeek, la clé Claude API seulement vers `https://api.anthropic.com`. |
| La clé d’un relais associé, ou le token d’un relais antérieur à 0.9.27 | La base de données. Elle n’est jamais envoyée aux navigateurs ni aux agents. Une clé n’ouvre que les routes de relais de l’autre côté. Un token que le relais a stocké puis abandonné peut rester lisible dans les pages libres de la base de données jusqu’à ce que SQLite les réutilise. |
| Les tokens des liens de partage, les clés push | La base de données. |
| Secrets des pipelines | <kbd>Ajouté en 0.9.45</kbd> La base de données, tels quels, non chiffrés. Définis dans **Settings → Security → Secrets** (Réglages → Sécurité → Secrets) et plus jamais affichés ; seules les étapes http les insèrent, et ils ne quittent jamais le relais. Les agents et les relais associés ne peuvent ni les définir, ni les lire, ni les lister, mais un agent peut lire la base de données. Voir [Pipelines](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#pipelines). |
| Les connexions Claude, Grok et GitHub Copilot | Les propres dossiers des fournisseurs sur la machine (`~/.claude`, `~/.grok`, la connexion de la Copilot CLI). OAR n’en stocke aucune. Les chats DeepSeek n’en utilisent aucune. <kbd>Ajouté en 0.9.18</kbd> Les chats Claude API partagent le dossier Claude mais tournent sur la clé enregistrée, pas sur la connexion. |
| Un token de connexion Claude dans l’environnement du relais (`CLAUDE_CODE_OAUTH_TOKEN`) | <kbd>Ajouté en 0.9.17</kbd> Transmis uniquement aux workers Claude et Claude Cloud, sur toutes les plateformes. Avant, d’autres workers pouvaient le recevoir aussi. |
| Une clé ou un token Anthropic dans l’environnement du relais (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`) | <kbd>Ajouté en 0.9.17</kbd> Transmis à aucun worker. Avant, chaque worker le recevait, et un chat Claude tournait dessus au lieu de la connexion Claude. <kbd>Ajouté en 0.9.18</kbd> Un chat Claude sur l’abonnement qui démarre sur une clé d’API venant des propres réglages de Claude Code est arrêté lui aussi ; voir [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#environment). |

Les agents tournent sous le même utilisateur que le relais. Les modes de fichier « propriétaire seul »
n’empêchent donc pas un agent d’entrer : il peut lire `config.json`, la base de données
et les dossiers des fournisseurs. Rien dans OAR ne les lui cache. <kbd>Ajouté en 0.9.27</kbd>
Les routes de fichiers d’OAR ne servent jamais les secrets, la base de données ni la config du
relais : un lien de fichier ou un relais associé ne peut donc pas les récupérer ; le shell d’un
agent, si. Voir [Fichiers que le relais ne sert jamais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#protected-files). Les propres workers du relais et les outils dont les agents se servent pour joindre le relais
l’appellent avec le token d’agent de la session. `relay_tool` ne donne jamais à un agent la clé
ou le token d’un autre relais : l’appel passe par votre relais, qui l’ajoute. Un
agent pourrait quand même le lire dans la base de données. Une sauvegarde de la base de données contient les clés et tokens ci-dessus ; gardez-la
donc aussi privée que le dossier d’état.

<kbd>Ajouté en 0.9.17</kbd> L’agent d’un chat DeepSeek peut lire la clé DeepSeek dans son
environnement. Le relais remplace la clé par `[redacted]` dans tout ce qu’un
worker de session publie avant qu’il le stocke ou l’affiche, ce qui la tient hors du
fil de la conversation, mais cela n’arrête pas un agent qui veut la clé. Voir [Où
la clé est conservée](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#key-storage).

<kbd>Ajouté en 0.9.18</kbd> Il en va de même pour la clé Claude API dans un chat Claude API. Ce
chat partage le dossier Claude où se trouve votre connexion Claude ; le relais impose donc
la clé enregistrée par-dessus tout identifiant de ses réglages et arrête un turn dont
Claude Code signale une autre source pour sa clé. Claude Code envoie sa première
requête au modèle un instant après ce signalement ; une requête au modèle peut donc déjà
être partie avec l’autre identifiant avant l’arrêt : la vérification limite un
mauvais identifiant à cette seule requête au modèle, elle ne l’empêche pas. Voir
[Claude API → Sécurité](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#security).

<kbd>Ajouté en 0.9.18</kbd> Dans les chats DeepSeek et Claude API, qui tournent sur une clé que le relais
détient, Claude Code démarre avec tous les hooks et la ligne d’état désactivés, les vôtres comme
ceux du dossier du chat, pour qu’ils ne puissent pas tourner avec la clé dans leur environnement.
Les hooks des réglages gérés tournent quand même. Les chats sur votre connexion Claude gardent les leurs.

<kbd>Ajouté en 0.9.17</kbd> Un relais démarré depuis une session Claude Code (le shell d’un
agent, par exemple) ne transmet plus à ses workers les variables de cette session, dont son id de session,
son socket de messagerie et son token. Voir
[Un relais démarré depuis Claude Code](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#host-session).

Détails : [Où se trouvent les secrets](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#secrets),
[Les variables qui atteignent les workers des agents](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#workers).

<a id="relays"></a>

## Entre relais

<kbd>Ajouté en 0.9.27</kbd> Les relais associés se connectent l’un à l’autre avec des clés à eux,
qui n’ouvrent que les routes par lesquelles les relais s’appellent, jamais les réglages, les fichiers,
l’association ou la réponse à une carte. L’association ne transmet aucun token, et l’origine
d’un prompt est le relais dont la clé l’a connecté ; un relais sans clé apparaît comme
*claimed* (non vérifié) et n’ouvre rien. Voir [Relais associés](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#paired-relays). Le niveau [**Agents may**](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#agents-may) (Les agents peuvent) et [**Accept prompts from other
relays' agents**](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#inbound) (Accepter les prompts des agents d’autres relais) limitent ce que les agents font par l’outil, pas ce qu’un détenteur du token
fait directement. Les niveaux sont **Read only** (Lecture seule), **Read and prompt** (Lecture et prompts)
et **Full** (Accès complet) ; les nouvelles associations démarrent à **Full**. Un relais associé est [verrouillé dans une conversation tant que vous ne le mentionnez pas](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#unlock).
Un prompt qui a traversé deux relais n’est pas transmis à un troisième, et après 30
prompts sans message de votre part (le [garde-fou
anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard)), le suivant vous
demande votre accord sur une carte.

<kbd>Ajouté en 0.9.45</kbd> Les pipelines d’un relais associé n’exécutent ici des
étapes de script, ou n’appellent les pipelines de ce relais, que si vous
cochez **run pipeline scripts for it** (exécuter des scripts de pipeline pour
lui) sur sa ligne, avec **Full** dans les deux sens (**Full** pour lui ici,
et sa permission pour ce relais-ci **Full** elle aussi) ; voir
[Pipelines](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#pipelines).

Détails : [Relais distants et association](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29).

<a id="sessions"></a>

## Entre agents d’un même relais

Les [sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#setup) sont désactivées par défaut. Quand vous les activez, un agent doit vous demander
avant de démarrer sa première session dans une conversation, au plus 4 de ses
sessions peuvent travailler en même temps, et une session qu’un agent a démarrée ne peut pas démarrer
elle-même de sessions. Dans les modes *ask* et *plan*, chaque action d’écriture demande d’abord.

Répondez aux cartes d’approbation avec leurs boutons. Les cartes d’approbation
propres à OAR n’ont pas de champ de réponse, et le relais refuse le texte tapé
pour elles.

Détails : [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#rules) et
[Cartes d’approbation](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals).

<a id="network"></a>

## Réseau

- **Qui peut se connecter.** `localhostOnly` vaut `true` par défaut et lie le relais
  à `127.0.0.1`. Toute autre valeur le lie à toutes les interfaces, et le relais ne
  vérifie pas d’où vient une requête. L’accès LAN est en `http` simple ; le token
  traverse donc votre réseau sans chiffrement ([Qui peut se connecter](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#network)).
- **Tunnels.** Au-delà de votre réseau, utilisez HTTPS par un tunnel ou un proxy :
  [Tunnel SSH](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29),
  [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29),
  [Proxy inverse](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29).
- **Connexion.** <kbd>Ajouté en 0.9.11</kbd> Dix tokens erronés depuis une même adresse en une
  minute bloquent cette adresse pour le reste de la minute (`429`), et le
  refus est journalisé. Les requêtes venant de la machine même du relais que rien n’a
  transmises ne sont jamais bloquées. Le blocage ralentit les tentatives de devinette ; un token long et aléatoire
  reste la protection
  ([Les protections](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#protections)). <kbd>Ajouté en 0.9.27</kbd> Le
  cookie contient une session de navigateur, pas le token, et exige la clé de preuve
  de la session ; une écriture faite avec lui depuis un autre site reçoit `403`
  ([Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#browser-sessions)).
- **Un token dans une adresse.** `?token=` ne fonctionne que sur l’adresse de la page ; la
  page se connecte avec un en-tête et le retire. Cette première adresse peut quand même finir
  dans l’historique du navigateur et dans les journaux d’un proxy ou d’un tunnel
  ([Les façons de le présenter](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#present)).
- **La connexion en direct.** <kbd>Ajouté en 0.9.11</kbd> Elle n’accepte un navigateur que depuis
  l’origine propre du relais ; une page d’un autre site ne peut donc pas s’y glisser avec votre cookie
  de connexion. Derrière un proxy qui réécrit l’en-tête `Host`, listez
  l’origine publique dans [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#allowedorigins).
- **En-têtes transmis.** <kbd>Ajouté en 0.9.11</kbd> `X-Forwarded-For`, `X-Forwarded-Host`,
  `X-Forwarded-Proto` et `X-Real-IP` ne comptent que venant d’un proxy auquel le relais fait confiance
  via [`trustProxy`](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#trustproxy), par défaut un proxy en bouclage. L’adresse client
  (blocage, limites de débit, journal d’accès du partage) ainsi que l’hôte et le schéma des nouveaux
  liens de partage sont lus par ce biais ; un client direct ne peut donc pas les choisir.
- **Redémarrage et vidage de la queue.** Le redémarrage, l’annulation d’un redémarrage et
  [**Empty queue**](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#empty) (Vider la file) ne demandent que le token, depuis n’importe quel appareil. Si des utilisateurs distants
  ne doivent pas s’en servir, refusez-les au niveau du proxy
  ([Les points d’accès réservés à la machine du relais](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#localhost-only)).
- **Le garde-fou des chemins du worker de session.** Le chemin qu’utilisent les workers de vos agents, ainsi que
  l’exécution des opérations d’image, ne répondent qu’à un pair en bouclage dont la requête
  ne porte aucun marqueur de tunnel (`cf-ray`, ou l’un de ceux de `tunnelMarkerHeaders`) ni
  `X-Forwarded-For`, `Forwarded` ou `X-Real-IP`. Un intermédiaire qui n’ajoute aucun de
  ces en-têtes, comme un tunnel SSH inverse, paraît local ; seul le token
  protège alors le chemin ([garde-fou des chemins](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#path-guard)).
- **Le token du tunnel Cloudflare.** Il est passé à `cloudflared` sur la ligne de
  commande ; les autres utilisateurs de la machine peuvent donc le voir dans la liste des processus
  ([Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29)).
- **Nettoyage du tunnel SSH.** `autoReclaimPort` (activé par défaut) met fin au processus de
  votre connexion SSH qui occupe le port distant ; `reclaimStaleSshSessions` met aussi fin à
  vos sessions SSH inactives là-bas
  ([port distant occupé](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29#reclaim)).

<a id="page-policy"></a>

## Uniquement l’origine de la page <kbd>Ajouté en 0.9.33</kbd>

- **Une politique de page.** La page de l’app, le lecteur d’un lien partagé et
  **Preview as shared** (Aperçu tel que partagé) envoient une
  `Content-Security-Policy` qui ne laisse la page charger et se connecter qu’à
  sa propre origine : scripts, styles, polices, images, requêtes, connexion en
  direct, service worker et formulaires, plus les images `data:` et `blob:` pour
  l’usage propre de la page. Elle ne nomme aucun hôte, aucune adresse ni aucun
  port, et ne lit aucun réglage ; elle fonctionne donc de la même façon avec une
  adresse IP, un nom d’hôte d’un seul mot, derrière HTTPS avec un certificat
  auto-signé ou sous un préfixe de chemin. Les scripts en ligne de la page
  s’exécutent toujours. Ce qu’elle bloque, c’est que la page soit amenée à
  charger du code d’un autre site, ou à y envoyer des données.
- **Pas d’incrustation par d’autres sites.** La même politique contient
  `frame-ancestors 'self'`, à côté de `X-Frame-Options: SAMEORIGIN` sur chaque
  réponse, pour qu’un autre site ne puisse pas placer l’app sous un leurre et la
  faire cliquer.
- **Les images d’autres sites sont des liens.** Une image, une vidéo ou un son à
  l’adresse d’un autre site dans la réponse d’un agent n’est pas chargé, parce
  que l’adresse peut faire sortir des données ; la réponse affiche un lien
  ([Images, médias et formules](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#media-in-replies)).
- **Des bibliothèques avec hachages d’intégrité.** marked, KaTeX et highlight.js
  sont fournis avec OAR et se chargent depuis le relais, chacun vérifié par son
  hachage. Un proxy ou un tunnel qui réécrit le JavaScript casse le rendu du
  Markdown ([Proxy inverse](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29)).
- **Le modèle de page.** Le relais ne sert sa page que par les routes propres de
  l’app, et la page ne prend son chemin de base que dans une adresse de l’hôte
  même du relais. Avant 0.9.33, un lien fabriqué vers un relais pouvait amener
  la page à charger ses scripts depuis un autre site. Un chemin contenant `:`
  n’est pas servi depuis le dossier de la page (sous Windows, il peut désigner un
  flux d’un fichier).

<a id="leaves"></a>

## Ce qui quitte votre machine

OAR n’a pas de télémétrie. Le relais n’envoie aucune donnée d’utilisation à OAR ni à personne d’autre. Il
contacte ces hôtes, et seulement pour ces raisons :

- **oar.sh, seulement si vous l’acceptez.** **Check for updates automatically** (Rechercher automatiquement les mises à jour) dans
  **Settings → General** (Réglages → Général) est désactivé par défaut. Quand vous l’activez, le relais
  interroge `https://oar.sh/latest.json` tout de suite, à chaque démarrage puis environ toutes les
  12 heures. La requête est un simple `GET` avec `Accept: application/json` et,
  une fois qu’il y a une réponse, `If-None-Match`. Elle ne porte aucune information de version, de token,
  de compte ou de machine. Le bouton **Check for updates** (Rechercher des mises à jour) et `oar
  update` sans `--to` lisent le même fichier. `OAR_NO_UPDATE_CHECK=1` dans
  l’environnement du relais arrête tout cela. Voir
  [La vérification des mises à jour](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#check).
- **npm, quand vous mettez à jour.** `npm install -g` parle au registre npm.
- **Chaque fournisseur, à chaque turn.** Vos messages et tout ce que l’agent lit
  pour la tâche vont au fournisseur derrière la conversation : GitHub Copilot,
  OpenAI (ou l’URL de base que vous avez réglée), Claude, Claude API, Cursor, Grok ou
  DeepSeek (ou l’URL de base que vous avez réglée). Leurs conditions s’appliquent, pas celles d’OAR.
- **DeepSeek.** <kbd>Ajouté en 0.9.17</kbd> Le relais envoie la clé DeepSeek à
  `https://api.deepseek.com`, ou à l’URL de base réglée sous **Advanced** (Avancé) dans
  **Settings → Providers → DeepSeek** (Réglages → Fournisseurs → DeepSeek) (`https`, ou `http` sur la même machine
  seulement), et à aucun autre hôte : pour lister les modèles quand vous enregistrez la clé ou
  l’URL de base ou actualisez la liste dans **🤗 Select Models** (Sélectionner des modèles), et pour lire le
  solde (ci-dessous). Le Claude Code d’un chat DeepSeek envoie ses turns à
  `/anthropic` sous cette adresse, avec le même contexte de session que n’importe quel
  chat Claude Code. OAR coupe le trafic propre de Claude Code vers Anthropic
  (mises à jour, télémétrie). Voir
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session).
- **Claude API.** <kbd>Ajouté en 0.9.18</kbd> Le relais envoie la clé Claude API à
  `https://api.anthropic.com` et à aucun autre hôte : pour lister les modèles de la clé
  quand vous l’enregistrez, activez Claude API ou actualisez la liste. Le Claude Code d’un
  chat Claude API y envoie ses turns avec la clé. Voir
  [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#security).
- **Claude Cloud.** L’agent tourne chez Anthropic, sur un clone de votre dépôt.
  Le relais envoie le token de connexion Claude à `https://api.anthropic.com` et à
  aucun autre hôte. Voir [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29).
- **La consommation des forfaits, quand vous ouvrez Check Usage (Vérifier la consommation).** Le relais lit vos comptes
  avec les connexions qu’il trouve sur la machine : GitHub (`api.github.com`, avec
  `GH_TOKEN`, `GITHUB_TOKEN` ou la connexion de `gh`), Grok (`cli-chat-proxy.grok.com`,
  avec la connexion de la CLI Grok), Anthropic (avec Claude Cloud activé), <kbd>Ajouté en 0.9.17</kbd>
  DeepSeek (le solde, à l’URL de base de DeepSeek avec la clé enregistrée, tant que
  DeepSeek est activé) et, seulement si vous avez saisi un token de session du tableau de bord,
  `cursor.com`. Voir
  [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29).
- **GitHub Actions.** Pour la vérification avant mise en veille, le relais lance `gh run list` pour
  les dépôts de vos dossiers de travail ([Mettre l’hôte en veille](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29)).
- **Relais associés.** Ce qu’un agent envoie par `relay_tool` va à l’adresse de ce
  relais-là, avec son token ([Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29)).
- **Installateurs des fournisseurs, quand vous confirmez.** **Install** (Installer) pour Claude ou Grok
  lance le script d’installation propre au fournisseur (`claude.ai`, `x.ai`) sous l’utilisateur
  du relais ([Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29), [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29)).
  <kbd>Ajouté en 0.9.28</kbd> **Install** pour GitHub Copilot lance le script d’installation
  de GitHub depuis `raw.githubusercontent.com` sous Linux et macOS, et `npm install -g
  @github/copilot` sous Windows ; **Update** (Mettre à jour) lance `copilot update`
  ([GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install)).
- **Notifications push.** Elles passent par le service push de l’éditeur de votre
  navigateur, et le texte est générique sauf si vous en décidez autrement
  ([Ce que montre une notification](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#content)).

<kbd>Ajouté en 0.9.33</kbd> Les bibliothèques Markdown, de maths et de coloration syntaxique
sont fournies avec OAR, et la page les charge depuis le relais ; ouvrir l’app ne
contacte donc aucun autre hôte. Avant 0.9.33, chaque navigateur qui ouvrait
l’app les chargeait depuis `cdn.jsdelivr.net` et `cdnjs.cloudflare.com`. Voir [Images, médias et formules](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29).

<a id="logs"></a>

## Journaux

Le relais copie sa console dans `logs/relay-console.log` dans le dossier d’état,
avec un horodatage par ligne. Il fait une rotation à 5 Mo et garde trois fichiers plus anciens.
Avant d’écrire une ligne, le relais remplace votre token du relais, et toute valeur
après `?token=` ou `&token=`, par `[token]`. <kbd>Ajouté en 0.9.27</kbd> Il retire aussi,
d’après leur forme, tous les identifiants qu’il a délivrés (tokens d’agent, sessions de navigateur, liens de connexion,
clés de relais). `OAR_NO_CONSOLE_LOG=1` désactive
le fichier. Un seul token erroné n’est pas journalisé ; une adresse bloquée
l’est, avec une ligne commençant par `[auth]`. Un aperçu est désigné par un hachage court,
jamais par son token. Une lecture d’un partage est journalisée avec l’adresse du lecteur, ou
`not stored` quand **Store viewer IP addresses** (Enregistrer les adresses IP des lecteurs) est désactivé.

Les journaux des workers (`worker-<session>.log`) contiennent la sortie de chaque worker de session
et sont écrits par les workers, sans passer par ce masquage. Les fichiers des conversations
supprimées restent. Un proxy inverse ou un tunnel devant le relais tient ses
propres journaux, qui peuvent contenir des adresses avec `?token=`, et le tunnel Cloudflare géré
affiche son token sous la forme `<redacted>`. Considérez tous les journaux comme privés, et lisez-les
avant de les publier où que ce soit.

Détails : [Journaux](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#logs).

<a id="checklist"></a>

## Avant d’exposer un relais

1. Gardez le token aléatoire, dans votre gestionnaire de mots de passe et hors des adresses que vous
   partagez. S’il a fuité, [générez-en un nouveau](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#rotate) et déconnectez
   les navigateurs que vous ne reconnaissez pas dans **Settings → Security** (Réglages → Sécurité). Après
   la mise à jour vers 0.9.27, remplacez-le une fois si des agents ont tourné sur le relais auparavant.
2. Joignez le relais en HTTPS : un tunnel ou un proxy inverse. Gardez `localhostOnly`
   activé quand le proxy ou le tunnel tourne sur la même machine.
3. Derrière un proxy sur une autre machine, réglez `trustProxy` sur lui, et
   `allowedOrigins` s’il réécrit `Host`
   ([Un proxy sur une autre machine](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29#other-host)). Un intermédiaire qui n’ajoute aucun
   en-tête a besoin d’un en-tête marqueur dans `tunnelMarkerHeaders`. Si des utilisateurs distants
   ne doivent pas redémarrer le relais, faites refuser ces points d’accès par le proxy.
4. Faites tourner le relais sous un utilisateur dont vous confieriez les droits, les fichiers et les connexions aux
   agents. Réglez `workspaceRootAllowList` si les conversations ne doivent démarrer que dans
   certains dossiers, et rappelez-vous que cela ne confine pas un shell.
5. Ne partagez une conversation qu’après l’avoir lue avec
   [**Preview as shared**](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#preview) (Aperçu tel que partagé), et masquez ce qui ne doit pas y figurer. Le filtrage des chemins
   reste approximatif dans le texte libre. Arrêtez les liens dont vous n’avez plus besoin dans
   **Settings → Sharing**.
6. Ne publiez un [aperçu](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#keep-in-mind) que pour quelque chose que vous pouvez montrer à quiconque a le lien,
   et fermez-le quand vous avez fini. Il survit à un redémarrage du relais.
7. Laissez les [sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) désactivées sauf si vous en avez besoin. Pour les [relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#limits), choisissez le
   niveau **Agents may** à dessein et désactivez **Accept prompts from other
   relays' agents** là où vous n’en avez pas besoin. Réassociez les relais encore marqués
   **Legacy token** (Ancien token) ou **Old version** (Ancienne version) une fois que les deux tournent en 0.9.27.
8. Cliquez sur les boutons des [cartes d’approbation](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals).
9. Si vous ne voulez aucun contact avec oar.sh, réglez `OAR_NO_UPDATE_CHECK=1`.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/remote-access/security/">oar.sh/fr/docs/remote-access/security/</a>. Les modifications faites ici sont écrasées.</sub>
