<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/preview) · [Deutsch](https://github.com/oar-sh/oar/wiki/preview-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Avec `preview`, un agent met quelque chose qui a une interface web sur un lien
public, pour que vous puissiez l’ouvrir depuis votre téléphone ou l’envoyer à
quelqu’un : un serveur de dev qui écoute sur un port de la machine du relais, ou
un dossier de fichiers ordinaires. Il peut aussi lister et fermer les aperçus de
sa propre conversation.

Demandez-le avec des mots simples : « démarre le serveur de dev et donne-moi un
lien », « montre-moi le site construit ». L’agent a pour consigne d’utiliser
l’outil chaque fois que vous voulez voir, essayer ou partager une interface web,
et de ne jamais vous renvoyer vers `localhost`.

> [!WARNING]
> **Un lien d’aperçu est public**
>
> Quiconque a le lien peut ouvrir l’app sans se connecter. Le token du lien est la
> seule protection. L’agent a pour consigne de le dire quand il vous donne un lien.
> Fermez un aperçu quand vous n’en avez plus besoin.

<a id="what-you-see"></a>

## Ce que vous voyez

- Une carte pour l’aperçu dans le [panneau des tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) de la conversation, avec
  **Open** (Ouvrir), **Copy link** (Copier le lien) et **Close** (Fermer).
- Une carte de lien dans le fil de la conversation, sur la réponse dans laquelle
  l’agent l’a publié. Elle affiche un badge `closed` une fois l’aperçu disparu.
  Une vue partagée de la conversation n’affiche que le libellé de la carte,
  jamais le lien.
- Tous les aperçus du relais, toutes conversations confondues, sous **Settings →
  Previews** (Réglages → Aperçus), chacun avec un bouton pour le fermer.
- Un badge `offline` sur la carte quand le serveur de dev derrière un aperçu de
  port ne répond plus. Le lien reste enregistré : redémarrez le serveur sur le
  même port et le même lien fonctionne de nouveau.

Vous pouvez faire la même chose sans agent en tapant `/preview` dans la [zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#slash) :

```text
/preview 5173 web app        publish a port
/preview ./dist built site   publish a folder
/preview list                list the previews
/preview close               close one
```

<a id="setup"></a>

## La mise en place

Les [aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) sont désactivés tant que l’opérateur du relais ne les a pas mis en place. Il leur
faut un nom d’hôte à eux, distinct de celui du relais, pour qu’une app en aperçu
ne puisse jamais atteindre le relais lui-même. Trois choses :

1. Un nom d’hôte que vous contrôlez et qui diffère de celui du relais par le
   nom, pas seulement par le port.
2. Un proxy frontal (Caddy, un Cloudflare Tunnel, …) qui fait pointer ce nom
   d’hôte vers le port des aperçus.
3. Un bloc `previews` dans le [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) du relais :

```json
{
  "publicHostnames": ["relay.example.com"],
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  }
}
```

Les agents ont l’outil, que ce soit fait ou non. Sinon, un appel `create`
revient avec la raison, et l’agent a pour consigne de vous la transmettre :
c’est à l’opérateur de corriger.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | |
|---|---|
| Claude, Claude API <kbd>Ajouté en 0.9.18</kbd>, DeepSeek <kbd>Ajouté en 0.9.17</kbd>, Cursor | a l’outil `preview` |
| Grok | a l’outil `preview`, via le serveur MCP d’OAR <kbd>Ajouté en 0.9.4</kbd> |
| GitHub Copilot et OpenAI | pas d’outil. Tant que les aperçus sont mis en place, l’agent reçoit les instructions pour appeler l’API d’aperçu du relais, avec les mêmes règles et sa conversation déjà inscrite dans les appels. Ce que vous voyez est identique. |
| Claude Cloud | aucun : une session cloud tourne dans un bac à sable chez Anthropic, et il n’y a ni port ni dossier de votre machine à publier |

<a id="actions"></a>

## Actions

| Action | Ce qu’elle fait | Paramètres |
|---|---|---|
| [`create`](#create) | publier un port ou un dossier | `port` ou `dir`, éventuellement `label` |
| [`list`](#list) | lister les aperçus de cette conversation | |
| [`close`](#close) | fermer l’un des aperçus de cette conversation | `token`, facultatif quand la conversation en a exactement un |

Un résultat est du JSON avec `"ok": true`, ou `"ok": false` et un texte `error`.
L’outil n’échoue jamais d’une autre manière ; un paramètre erroné revient sous
forme d’`error` que l’agent peut lire.

<a id="create"></a>

### `create`

Publie soit un port, soit un dossier, jamais les deux dans un même appel.
<kbd>Ajouté en 0.9.11</kbd> Publier de nouveau le même port ou le même dossier dans la même
conversation renvoie l’aperçu déjà actif, avec le même lien et le libellé
inchangé ; le résultat indique alors `"existing": true`.

| Paramètre | Type | |
|---|---|---|
| `port` | 1024–65535 | le port local d’un serveur de dev |
| `dir` | chemin | un dossier à servir comme fichiers ordinaires : absolu, ou relatif au dossier de travail de la conversation |
| `label` | texte, jusqu’à 120 caractères | le nom sur la carte de l’aperçu |

<a id="create-port"></a>

#### Un serveur de dev (`port`)

Le relais transmet les requêtes à un serveur qui écoute sur ce port. Il ne
démarre, ne surveille ni ne redémarre ce serveur ; cela reste une tâche de fond
ordinaire de l’agent, avec son propre bouton d’arrêt.

Chaque aperçu vit sous son propre chemin sur le nom d’hôte des aperçus. Le
navigateur demande `/test_<token>/…` ; le relais retire ce préfixe avant de
transmettre la requête, et indique le préfixe à l’app dans `X-Forwarded-Prefix`.
Il ne réécrit pas les pages. Une app fonctionne donc quand les liens et les
adresses de ressources qu’elle envoie sont relatifs ou portent le préfixe, tout
en répondant aux requêtes sans le préfixe. Une app qui demande `/assets/app.js`
à la racine de l’hôte ne le trouvera pas.

C’est pourquoi l’agent a pour consigne d’appeler `create` **d’abord** et de lire
le `basePath` du résultat avant de démarrer le serveur de dev.

<kbd>Ajouté en 0.9.44</kbd> La description de l’outil lui-même dit ce que fait le proxy :
il retire le préfixe avant de transmettre une requête, si bien qu’un serveur
de dev réglé pour attendre le préfixe sur chaque requête ne correspond jamais.
Avant 0.9.44, elle suggérait de démarrer le serveur avec le chemin de base
défini, comme Vite `--base`, Next.js `basePath` ou un préfixe de montage
Express, ce qui ne convient pas.
[Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#base-path) montre ce qui convient : une build
publiée comme dossier, pour Vite et comme export statique Next.js ; les
serveurs de dev de Vite et de Next.js derrière un petit proxy qui remet le
préfixe ; et Express avec ses routes sur `/`.

```json
{ "action": "create", "port": 5173, "label": "web app" }
```

```json
{
  "ok": true,
  "existing": false,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "token": "0123456789abcdef0123456789abcdef",
  "mode": "port",
  "hint": "Serve the app under /test_0123456789abcdef0123456789abcdef/ (the proxy strips the prefix and sends X-Forwarded-Prefix). Bind the dev server to 127.0.0.1, not 0.0.0.0: the relay's proxy reaches it there and nothing else should. Tell the user the URL and that the link is public."
}
```

<kbd>Ajouté en 0.9.17</kbd> Le `hint` dit aussi à l’agent de lier le serveur de dev à
`127.0.0.1`, et non à `0.0.0.0` : le proxy du relais l’y atteint, et rien
d’autre ne devrait l’atteindre. Seules les sessions qui ont l’outil `preview`
reçoivent cette ligne (voir [Par
fournisseur](#by-provider)). Les agents à qui l’on enseigne l’API d’aperçu au
lieu de l’outil ne la reçoivent pas : GitHub Copilot et OpenAI, ainsi que Grok
quand le relais tourne avec `OAR_MCP_SERVER=0`.

<a id="create-dir"></a>

#### Un dossier (`dir`)

Le relais sert lui-même les fichiers du dossier. Rien n’a besoin de tourner :
idéal pour une sortie de build, une maquette, un simple fichier HTML ou un
rapport de couverture.

- Le dossier doit se trouver dans le dossier de travail de la conversation.
  C’est revérifié à chaque requête : un lien ne peut donc pas être amené plus
  tard à mener à l’extérieur.
- Les fichiers et dossiers dont le nom commence par un point (`.git`, `.env`) ne
  sont jamais servis, pas plus que les fichiers de clés (`*.pem`, `*.key`, `id_rsa…`).
- `index.html` est servi pour un chemin de dossier.
- Les chemins de ressources relatifs fonctionnent tels quels, de même que les
  chemins qui portent le préfixe (`/test_<token>/assets/app.js`). Les chemins
  depuis la racine de l’hôte sans lui (`/assets/app.js`) ne fonctionnent pas.
  Une build faite avec le préfixe comme base convient donc : voir
  [Aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#frameworks).
- Pas de connexions WebSocket.

```json
{ "action": "create", "dir": "./dist", "label": "built site" }
```

Le résultat a les mêmes champs, avec `"mode": "static"`.

<a id="list"></a>

### `list`

Liste les aperçus de la propre conversation de l’agent, avec `token`, `label`,
`url`, `target` (le dossier, ou `localhost:<port>`), `online` et la
conversation. <kbd>Ajouté en 0.9.14</kbd> Avant 0.9.14, la liste couvrait tous les aperçus du
relais ; le token d’un aperçu est sa seule protection, donc un agent ne voit
désormais que les siens. La liste de tout le relais est à vous, dans
**Settings → Previews** et avec `/preview list`. Un aperçu que le relais n’a pas pu vérifier après un redémarrage porte `"unverified": true`
et n’est pas servi tant que la vérification n’a pas répondu (voir
[Après un redémarrage du relais](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#restart)).

```json
{ "action": "list" }
```

```json
{
  "ok": true,
  "enabled": true,
  "previews": [
    { "token": "0123456789abcdef0123456789abcdef", "label": "web app", "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/", "target": "localhost:5173", "online": true, "conversationId": "3f9c…" }
  ]
}
```

<a id="close"></a>

### `close`

Ferme le lien. Un serveur de dev derrière lui continue de tourner.

| Paramètre | Type | |
|---|---|---|
| `token` | 32 caractères hexadécimaux | le `token` issu de `create` ou de `list`. Peut être omis quand la conversation a exactement un aperçu. |

Sans `token` et avec plusieurs aperçus dans la conversation, l’appel revient
avec une `error` et la liste parmi laquelle choisir.

<kbd>Ajouté en 0.9.14</kbd> Un agent ne ferme que les aperçus de sa propre conversation. Le
token de l’aperçu d’une autre conversation est refusé :

```json
{ "ok": false, "error": "This preview belongs to another conversation; a conversation can close only its own previews. The owner can close it in Settings → Previews." }
```

```json
{ "action": "close", "token": "0123456789abcdef0123456789abcdef" }
```

```json
{ "ok": true, "closed": { "token": "0123456789abcdef0123456789abcdef", "label": "web app" } }
```

<a id="limits"></a>

## Limites

| Limite | Valeur |
|---|---|
| Aperçus simultanés, sur tout le relais | 8, ou <kbd>Ajouté en 0.9.32</kbd> la valeur de **Maximum live previews** (Nombre maximal d’aperçus en direct) dans **Settings → Previews**, de 0 à 128 (tant qu’elle n’est pas enregistrée, `previews.maxLive`). À 0, toute publication est refusée |
| Aperçus qu’un agent peut lister et fermer | ceux de sa propre conversation <kbd>Ajouté en 0.9.14</kbd> |
| Port | 1024–65535, et jamais l’un des ports propres du relais |
| Où un aperçu de port peut pointer | la machine du relais elle-même (bouclage), plus les hôtes que l’opérateur liste dans `previews.allowedTargetHosts` |
| Où un aperçu de dossier peut pointer | dans le dossier de travail de la conversation |
| Durée de vie | jusqu’à ce qu’il soit fermé ou que sa conversation soit supprimée. <kbd>Ajouté en 0.9.11</kbd> Il survit à un redémarrage du relais ; un aperçu de port prend fin quand la machine redémarre, un aperçu de dossier quand son dossier sort du dossier de travail. Un aperçu n’expire pas de lui-même. |
| Libellé | 120 caractères |

Les aperçus sont tenus à l’écart du relais : ils sont servis sur un port
distinct, sous un nom d’hôte distinct, où aucune des pages ni de l’API du relais
n’existe. Les aperçus partagent ce nom d’hôte entre eux, chacun sous son propre
chemin.

> [!NOTE]
> **La portée par conversation n’est pas un mur**
>
> Le relais limite une requête d’aperçu à la conversation qu’elle nomme, dans le
> paramètre de requête `conversationId` ou dans l’en-tête de conversation
> qu’envoient chaque worker de session et le serveur MCP d’OAR. <kbd>Ajouté en 0.9.27</kbd> Un agent
> appelle avec le token d’agent de sa session (`OAR_AGENT_TOKEN`), lié à sa conversation :
> le relais tire donc la portée du token, pas de la requête. Sans conversation nommée, il ne
> liste, ne publie et ne ferme que les aperçus de cette conversation, et en nommer une autre
> reçoit `403 AUTH_PERSON_REQUIRED`. Le token d’agent `cli` d’`oar agent-token` n’obtient aucun
> aperçu. <kbd>Ajouté en 0.9.46</kbd> Une session dont l’outil d’aperçu est désactivé dans sa
> [sélection d’outils](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#tools) reçoit
> `403 TOOL_DISABLED`, relu à chaque requête ; vos propres appels ne sont pas
> concernés. Seuls le token du relais et votre navigateur connecté voient tous les aperçus. Cela
> sépare les outils des agents ; ce n’est pas un mur contre un agent qui entreprend de se faire
> passer pour une autre session. Voir
> [Limites de cette protection](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#not-closed).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/agent-tools/preview/">oar.sh/fr/docs/reference/agent-tools/preview/</a>. Les modifications faites ici sont écrasées.</sub>
