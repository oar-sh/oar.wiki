<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) · [Deutsch](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Si vous faites tourner plus d’un relais OAR, par exemple un sur votre poste de
travail et un sur un serveur, vous pouvez les associer. Un agent, dans
n’importe quelle conversation, peut alors lister et lire les sessions de
l’autre relais, envoyer un prompt à l’une d’elles, en démarrer une nouvelle,
attendre la réponse et vous rapporter une question posée par l’autre agent.
Vous décidez à quels relais un agent peut toucher, et jusqu’où.

Les agents utilisent pour cela l’outil `relay_tool`. Ses actions sont décrites
dans la [référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) ; cette page
traite de ce que vous configurez et de ce que vous voyez. Pour les sessions sur
le *même* relais, voir [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29).

<a id="pairing"></a>

## Association

1. Ouvrez [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays) (Réglages → Relais).
2. Sous **Add a relay** (Ajouter un relais), collez le lien d’association de l’autre relais : son adresse
   web avec `?token=`, telle que la donne **Copy pairing link** (Copier le lien d’association) sur ce relais
   (voir [Générer un nouveau token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#rotate)). Sa simple adresse
   web fonctionne aussi ; vous collez alors son token à l’étape suivante.
3. Laissez **Also add this relay there** (Ajouter aussi ce relais là-bas) coché si l’autre relais doit lui aussi
   lister celui-ci. Appuyez sur **Add** (Ajouter).

OAR vérifie l’adresse avec le `?token=` que porte le lien collé. Sans lui, ou
quand l’autre relais ne l’accepte pas, un champ **Token of the other
relay** (Token de l’autre relais) apparaît ; collez-y le token de l’autre relais et appuyez de nouveau sur **Add**.
Vous pouvez aussi ouvrir ce champ d’emblée avec **Use a different token** (Utiliser un autre token). Le token
est envoyé une seule fois et n’est pas conservé dans la page. <kbd>Ajouté en 0.9.27</kbd> Ce relais n’envoie jamais
son propre token : il n’en garde que le hash.

Le relais lit le nom de l’autre relais auprès de celui-ci. Avec **Also add
this relay there** coché, il se présente ensuite à lui avec son adresse **Public
address** (Adresse publique), afin que l’association fonctionne dans les deux sens. <kbd>Ajouté en 0.9.27</kbd> La
présentation ne transporte aucun token : avec la 0.9.27 ou plus récente sur les deux relais, chacun
reçoit une [clé à lui](#keys) ; un relais plus ancien reçoit la consigne d’ajouter celui-ci à la
main. La ligne d’état sous le
formulaire vous indique comment cela s’est passé, par exemple que le relais a
été ajouté et qu’il a ajouté celui-ci en retour, ou que l’ajout de l’autre côté
a échoué et pourquoi. Le relais de l’autre côté affiche l’entrée avec une étiquette **Paired automatically** (Associé automatiquement). Ce relais garde l’entrée même
s’il ne peut pas encore joindre l’adresse.

<kbd>Ajouté en 0.9.45</kbd> L’id d’un relais associé ne peut pas être vide, `self` ou
`this` : une association ou une clé entrante seule qui nomme un tel id, en
majuscules comme en minuscules, est refusée.

<a id="identity"></a>

### Le nom et l’adresse de ce relais

Dans **Settings → Relays**, le haut de l’onglet affiche le nom de ce relais et
les champs dont les autres relais ont besoin :

- **Relay name** (Nom du relais) se règle sous **General** (Général) ; l’onglet Relays ne fait que l’afficher.
- **Relay name** (Nom du relais) est le nom sous lequel les relais associés
  connaissent ce relais, et le nom de l’[app
  installée](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#name). S’il est vide, le nom d’hôte
  de la machine est utilisé. <kbd>Ajouté en 0.9.26</kbd> Il se règle ici, en haut de
  l’onglet ; auparavant, il se réglait sous **General** (Général) et l’onglet
  Relays ne faisait que l’afficher. Le champ vide affiche le nom d’hôte sous
  lequel le relais est alors connu, et un changement de nom fait sur un autre
  appareil apparaît aussitôt dans un Settings ouvert.
  l’adresse à laquelle vous ouvrez ce relais depuis un autre appareil. Elle est
  nécessaire pour **Also add this relay there**. Si elle est vide quand vous
  ajoutez un relais, OAR enregistre comme adresse publique l’adresse de la page
  depuis laquelle vous associez, sauf si cette page est sur une adresse de
  bouclage comme `localhost` ; l’association en retour échoue alors tant que
  vous n’en saisissez pas une.
- **Accept prompts from other relays' agents** (Accepter les prompts des agents d’autres relais) est décrit
  [plus bas](#inbound).

<a id="removing"></a>

### Supprimer une association

**Remove** (Retirer) sur la ligne d’un relais met fin au côté de ce relais : les agents
d’ici ne peuvent plus travailler sur ce relais-là. Cela n’annule pas l’autre
côté :

- L’autre relais garde sa propre entrée pour celui-ci. Supprimez-la aussi
  là-bas pour dissocier les deux sens.
- <kbd>Ajouté en 0.9.27</kbd> L’autre relais détient toujours la clé que ce relais lui a donnée.
  **Revoke key** (Révoquer la clé) sur sa ligne arrête cette clé jusqu’à ce que vous la renouveliez,
  ou jusqu’à ce que quelqu’un qui a le lien d’association de ce relais l’ajoute de nouveau. Seuls
  le retrait du relais *et* la [génération d’un nouveau token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#rotate) ici
  l’excluent pour de bon. Un relais antérieur à la 0.9.27 peut encore détenir un token de ce
  relais issu d’une association précédente ; le nouveau token l’annule aussi.

> [!WARNING]
> **Le token du relais est la vraie frontière**
>
> Quiconque détient le token d’un relais y a un accès complet. **Agents may** (Les agents peuvent) et
> **Accept prompts from other relays' agents** limitent ce que font les *agents* via
> l’outil ; ils ne limitent pas ce que fait directement un détenteur du token. <kbd>Ajouté en 0.9.27</kbd>
> La clé d’un relais associé est plus restreinte : elle n’ouvre que les routes par lesquelles les relais
> s’appellent.

<a id="keys"></a>

### Des clés à eux <kbd>Ajouté en 0.9.27</kbd>

Avec la 0.9.27 ou plus récente sur les deux relais, les relais associés ne gardent plus le
token du relais de l’autre. L’association utilise une fois le token du lien : chaque relais
envoie à l’autre une clé qu’il a créée pour lui, chaque clé est vérifiée en retour à l’adresse
que le relais qui la reçoit a enregistrée, et le token n’est gardé en mémoire que le temps de
l’ajout : une fois que la clé fonctionne, il n’est jamais écrit dans la base de données. Dès lors, chaque relais se connecte à l’autre avec sa clé. Les relais
associés auparavant passent d’eux-mêmes aux clés dans la minute environ qui suit la mise à jour des deux,
sans aucune action de votre part.

- **Ce qu’une clé ouvre.** Seulement les routes par lesquelles les relais s’appellent : identité
  et état, modèles, consommation, la lecture des réglages de chaque fournisseur, sessions (lister,
  lire, envoyer un prompt, créer, arrêter, archiver, les réglages d’une session que ce relais a
  démarrée, la sortie d’une tâche de fond), questions non bloquantes, surveillances et
  la lecture de l’Inbox. L’association, la modification des réglages, les fichiers, la facturation d’une session et la réponse à
  une carte ou à une question par sa propre route répondent `403 REMOTE_RELAY_PEER_SCOPE`.
  Une clé ne compte jamais comme vous. <kbd>Ajouté en 0.9.44</kbd> Vos réponses depuis l’Inbox d’un relais
  associé arrivent par la route de réponse du relais, selon le niveau de son entrée ici ;
  voir [Cartes d’un relais associé](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#paired-answers).
- **Remplacer le token d’un relais** ne casse pas une association à clé. Seuls les relais
  sans clé ont besoin du nouveau lien d’association ; la boîte de dialogue du token les liste.
- **Sens unique.** Ajouté avec **Also add this relay there** décoché, le token du
  lien ne sert qu’à l’ajout et n’est jamais conservé. L’autre relais donne à celui-ci
  une clé et le liste comme **Inbound only** (Entrant uniquement) : il n’appelle jamais ce relais, et
  son **Remove** révoque aussitôt la clé. Les prompts d’ici y arrivent
  vérifiés, et son Inbox, ses questions non bloquantes et ses surveillances fonctionnent. Si une étape échoue, rien
  n’est enregistré et le formulaire dit pourquoi ; ajoutez de nouveau. Pour le rendre bidirectionnel, ajoutez de nouveau le
  relais avec la case cochée, ce qu’ouvre **Re-pair** (Réassocier), ou ajoutez ce relais
  là-bas ; l’entrée entrante uniquement devient une entrée normale, sans seconde ligne.
- **Avec un relais antérieur à la 0.9.27**, il n’y a pas de clés : ce relais garde le
  token de ce relais-là, qui y ouvre tout, et ses prompts y arrivent comme
  *claimed* (non vérifiés, voir plus bas).
- **Renew key** (Renouveler la clé) envoie une nouvelle clé, **Revoke key** l’annule aussitôt, et ses
  prompts antérieurs perdent aussi leur poids, jusqu’à ce que vous la renouveliez ou que ce relais
  ajoute de nouveau celui-ci depuis son lien d’association. Les clés se renouvellent d’elles-mêmes
  tous les 30 jours.
- **Une identité modifiée est retenue.** Dès qu’un relais a une clé, ou que ce relais détient
  une clé de lui, sens unique compris, son adresse et son id de relais sont épinglés. Si un autre
  relais répond à son adresse, ou si vous changez l’adresse, ses clés sont révoquées, rien de ce
  que ce relais détient pour lui (la clé qu’il a donnée à ce relais, ou un token) n’y est envoyé,
  et rien n’est émis tant que vous n’avez pas appuyé sur
  **Confirm** (Confirmer) sur sa ligne, qui indique alors **Identity changed** (Identité modifiée).
  Remettre l’adresse à celle pour laquelle il a reçu ses clés lève une retenue que seul le
  changement d’adresse avait posée.

Chaque ligne indique comment le relais se connecte :

| Étiquette | Signification | Que faire |
|---|---|---|
| **Keyed** (Associé par clés) | Des clés dans les deux sens | Rien |
| **Legacy token** (Ancien token) | Il appelle encore avec le token de ce relais, ou sa clé n’est pas encore confirmée | **Re-pair** |
| **Old version** (Ancienne version) | Un OAR antérieur à la 0.9.27 | Mettez-le à jour, puis **Re-pair** |
| **One way** (Sens unique) | Ajouté avec **Also add this relay there** décoché | **Re-pair** pour le rendre bidirectionnel |
| **Inbound only** | Il a ajouté ce relais à sens unique et se connecte ici avec une clé que ce relais lui a donnée ; ce relais ne l’appelle jamais | **Remove** révoque sa clé |
| **Re-add from link** (Rajouter depuis un lien) | Il n’accepte plus ce que ce relais détient : sa clé a été révoquée là-bas, il ne liste plus ce relais, ou ce relais n’en détient aucune | Collez son lien d’association sous **Add a relay** |

**Re-pair** se fait en un clic : de nouveau des clés dans les deux sens. Quand ce relais ne détient plus rien
qui fonctionne là-bas, ou que l’autre relais est plus ancien, il ouvre **Add a
relay** avec l’adresse déjà remplie : collez le lien d’association, et l’entrée est
mise à jour sur place.

<a id="origins"></a>

### Prompts vérifiés et non vérifiés <kbd>Ajouté en 0.9.27</kbd>

Un prompt, une nouvelle session, une question non bloquante ou une surveillance venant d’un relais associé nomme le
relais auquel appartient sa clé, sous le nom que vous lui avez donné ici. Ce que la requête
dit de son relais n’est pas utilisé.

- **Non vérifiés.** Un relais sans clé confirmée ici (un OAR antérieur à la 0.9.27, ou une
  clé pas encore confirmée) atteint encore ses sessions ici, et ses prompts
  arrivent. Ils affichent une étiquette **claimed** (non vérifié) sur le badge **↗ from …** (de …), l’agent
  lit « (unverified) » dans la première ligne du prompt, et ils n’ouvrent rien : pas
  d’accès en réponse, pas de saut autorisé, pas de réponse à la session qui l’a
  démarré, pas de suppression des notifications push. Les questions non bloquantes et les surveillances d’un tel relais sont refusées. L’agent
  qui envoie apprend pourquoi et ce qui corrige le problème. Les prompts enregistrés avant la 0.9.27
  sont aussi lus comme non vérifiés.
- **Déclarations refusées.** Une clé qui se présente comme un autre relais est refusée
  (`REMOTE_RELAY_ORIGIN_MISMATCH`), tout comme une requête portant n’importe quel autre
  identifiant qui se présente comme un relais doté d’une clé
  (`REMOTE_RELAY_PEER_KEY_REQUIRED`). Chaque refus est journalisé et compté sur la
  ligne de ce relais, *N refused claims since start*, jusqu’au redémarrage de ce relais,
  et le premier par relais place un avis dans l’Inbox.

Voir aussi [Relais associés sur la page Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#paired-relays).

<a id="status"></a>

## En ligne ou hors ligne

Chaque relais associé affiche une pastille et une ligne avec son nom d’hôte, sa
version d’OAR (si elle est connue) et le moment où il a été vu pour la dernière
fois, ou *not reached yet* (pas encore joint). Pour une pastille autre que Online (En ligne) ou Not checked yet (Pas encore vérifié), la raison s’affiche sous le nom. Ce relais vérifie chaque relais associé une fois par minute.
**Check** (Vérifier) en vérifie un tout de suite. **Open** (Ouvrir) ouvre le relais dans un nouvel onglet.

| Pastille | Signification |
|---|---|
| Online | Le relais a répondu. |
| Offline (Hors ligne) | Il n’a pas pu être joint, ou une passerelle placée devant lui signale qu’il est hors service. |
| Token not accepted (Token refusé) | Il a répondu, mais a refusé le token ou la clé enregistrés pour lui. <kbd>Ajouté en 0.9.27</kbd> La ligne sous le nom dit lequel : *Rejected the key it gave this relay (401)* ou *Rejected the token (401)*. |
| Error (Erreur) | Autre chose a échoué ; la ligne sous le nom dit quoi. |
| Not checked yet | Aucune vérification n’est encore terminée. |

<a id="unlock"></a>

## Mentionner un relais pour le déverrouiller

Les agents peuvent toujours voir quels relais sont associés. Mais un relais
associé est *verrouillé* dans une conversation tant que vous ne l’ouvrez pas,
pour qu’un agent n’aille pas dans un relais que vous ne visiez pas. Deux choses
l’ouvrent :

- **Vous le mentionnez** dans l’un de vos messages. Tapez `@` et choisissez le
  relais dans la [liste](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#mentions), ou écrivez son nom ou son nom d’hôte. Un nom d’hôte qui est une adresse
  IP ou `localhost` ne compte jamais, et un relais dont le nom est une adresse
  ne compte qu’avec un `@` devant.
- **Un agent de ce relais écrit dans la conversation.** Le relais est alors
  ouvert pour la conversation, dans les limites de ce qu’autorise **Agents may**, afin
  que l’agent sollicité puisse répondre, poser une question en retour ou faire
  son rapport plus tard.

Une fois déverrouillé, un relais reste ouvert pour le reste de la conversation.
Un prompt venant d’un agent ne déverrouille jamais aucun *autre* relais. Un
relais verrouillé refuse tout sauf la liste des relais ; l’agent est invité à
vous demander de le mentionner. Ce relais-ci n’a besoin d’aucune mention.

<a id="agents-may"></a>

## Ce que les agents peuvent faire

Chaque relais associé a un menu **Agents may** sur sa ligne. Les nouvelles
associations démarrent à **Full** (Accès complet).

| Niveau | Ce qu’un agent peut faire sur ce relais |
|---|---|
| **Read only** (Lecture seule) | Regarder : lister et lire les sessions, lire la sortie d’une commande de fond, voir les fournisseurs et ce qu’il reste aux forfaits, attendre une réponse, surveiller des sessions. |
| **Read and prompt** (Lecture et prompts) | Tout ce qui précède, plus envoyer un prompt à une session existante. |
| **Full** | Tout ce qui précède, plus démarrer des sessions, <kbd>Ajouté en 0.9.16</kbd> modifier leurs réglages, arrêter des turns et archiver. <kbd>Ajouté en 0.9.27</kbd> Aucun agent ne répond à une question sur un autre relais : vous seul le faites, en y étant connecté. |

La référence liste les [actions par niveau](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#agents-may).

<kbd>Ajouté en 0.9.45</kbd> **Votre niveau limite aussi les appels de ce relais ici.** Ce
relais limite les appels d’un relais associé à ses
[projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#paired) et à ses
[pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) à son propre niveau **Agents may** pour ce
relais, quoi qu’autorise le relais appelant : *Read only* pour les lectures
et `step_result`, *Read and prompt* pour `update_slice`, `propose_rule`, le
résultat de la vérification d’un commit, `run_pipeline` et `control_run`,
*Full* pour `update_project` et `update_pipeline`. En dessous de ce niveau,
la réponse est `REMOTE_RELAY_FORBIDDEN`, qui nomme la permission et le
niveau nécessaire, et rien n’est lu ni changé. Une association réglée ici
sur *Read only* ou *Read and prompt* refuse donc désormais des changements
de projet de ce relais que 0.9.44 laissait passer ; relevez-la là où ses
agents en ont besoin.

<kbd>Ajouté en 0.9.39</kbd> **may use my linked browsers** (peut utiliser mes navigateurs
liés) sur la ligne d’un relais, désactivé par défaut et présent aussi sur une
ligne entrante uniquement, laisse les agents de ce relais utiliser les
navigateurs liés à ce relais-ci, tant que **Agents may use linked browsers**
(Les agents peuvent utiliser les navigateurs liés) est activé ici. Leur propre
utilisateur autorise quand même chaque conversation sur une carte là-bas, et
il leur faut ce relais déverrouillé avec **Full**. Voir
[Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#paired).

<a id="inbound"></a>

### Accept prompts from other relays' agents (Accepter les prompts des agents d’autres relais)

Cet interrupteur se trouve sur ce relais et décide de ce que les agents
d’*autres* relais peuvent faire ici. Il est activé par défaut. Quand vous le
désactivez, leurs agents peuvent toujours lister et lire les sessions et la
sortie des commandes de fond ici, attendre des réponses, et voir les
fournisseurs et la consommation du forfait de ce relais. Tout ce qui modifie quelque chose est refusé : envoyer des prompts,
démarrer des sessions, répondre aux questions, arrêter des turns, archiver et
désarchiver, et surveiller des sessions ici. Le refus qu’ils reçoivent dit : *This
relay does not accept prompts from other relays' agents* (Ce relais n’accepte pas les prompts des agents d’autres relais).

L’interrupteur ne concerne que les agents d’autres relais. Les agents de ce
relais qui travaillent sur des sessions d’ici relèvent du réglage **Agents may start and use
sessions on this relay** (Les agents peuvent démarrer et utiliser des sessions sur ce relais), pas de cet interrupteur.

C’est une décision distincte du réglage **Agents may** : celui-ci limite vos
agents sur un autre relais, celui-là limite les leurs sur le vôtre.

<a id="limits"></a>

## Des limites qui vous protègent

- **Deux relais, pas trois.** Un prompt qui a déjà traversé deux relais n’est
  pas transmis à un troisième, sauf si vous avez vous-même déverrouillé ce
  relais par une mention. Il est toujours possible de répondre au relais d’où
  vient le prompt. La lecture et l’attente ne sont jamais limitées ainsi.
  <kbd>Ajouté en 0.9.26</kbd> Une session qu’un agent d’un relais associé a démarrée peut
  toujours envoyer à la session qui l’a démarrée, même quand son turn traite
  aussi des prompts de sessions de son propre relais : son compte rendu revient
  ainsi par le chemin d’où son travail est venu. Une autre session de ce
  relais, un troisième relais et une nouvelle session restent soumis à la
  limite.
- **Le garde-fou anti-boucle.** Quand l’agent d’une conversation a envoyé 30
  prompts à d’autres agents sans message de votre part entre-temps, le suivant
  vous est soumis sur une carte, quel que soit le mode du relais. Envoyer un
  prompt, démarrer une session et répondre à une question comptent chacun, de
  même que ceux adressés aux sessions de ce relais. **Allow** (Autoriser) remet
  le compteur à zéro. <kbd>Ajouté en 0.9.28</kbd> Ce nombre est le réglage **Loop guard**
  (Garde-fou anti-boucle), et la carte propose aussi **Allow for this session**
  (Autoriser pour cette session). Une session démarrée par un agent peut rendre
  compte à la session qui l’a démarrée sans être comptée. Voir [Le garde-fou
  anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard).
- **Approbation en *ask* et *plan*.** Dans ces [modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools), chaque action qui
  modifie quelque chose sur un autre relais vous est d’abord soumise sur une [carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals) :
  envoyer un prompt, démarrer une session, répondre à une question, arrêter et
  archiver.
- **L’agent de l’autre côté est prévenu.** Le prompt qu’il reçoit commence par
  une ligne indiquant qu’un autre agent lui parle, avec le nom du relais et de
  la session d’envoi.
- **Vos comptes restent en place.** Une session démarrée sur un autre relais
  utilise les comptes de fournisseur de ce relais-là, pas les vôtres d’ici.

<a id="what-you-see"></a>

## Ce que vous voyez

Sur le relais qui *reçoit* le prompt d’un agent :

- **↗ from …** sur le message : un badge qui nomme le relais d’envoi, sa
  session et le modèle de l’agent. Il renvoie à la session source.
- <kbd>Ajouté en 0.9.21</kbd> Un **ⓘ** dans la ligne de la session, dans la [liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#info),
  dont le menu indique *Started by an agent on relay “name”* (démarrée par un
  agent sur le relais « name ») et ouvre là-bas la session de l’agent.
  Avant 0.9.21, la ligne affichait **↗ name**.
- **Pas de [notification « reply ready »](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events)** pour un turn démarré par un agent. L’agent
  qui attend la réponse fait lui-même son rapport à son utilisateur. Les
  notifications de questions arrivent toujours.

Sur le relais où l’agent *tourne*, l’appel s’affiche comme une ligne d’activité
avec un 🛰️, et une question de l’agent distant arrive comme une carte dans votre
conversation. Les attentes plus longues se règlent avec **Longest wait per tool call** (Attente maximale par appel d’outil) sous
[Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#waiting) ; ce curseur
s’applique aussi aux relais associés.

<kbd>Ajouté en 0.9.20</kbd> Ce relais consulte aussi l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox)
de chaque relais associé environ toutes les 20 secondes, même quand aucun
navigateur n’est ouvert. Le badge **Inbox** (Boîte de réception) suit alors
les cartes de là-bas en une vingtaine de secondes, la carte d’approbation d’un
relais associé indique [de quoi il s’agit](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#paired-approvals),
et une carte qu’attend un turn de là-bas peut
[prévenir vos appareils](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#paired-relays) une fois,
même quand ce relais n’en a aucun de configuré.

Un agent peut aussi demander à être réveillé quand quelque chose se passe dans
des sessions d’un relais associé. C’est ce qu’on appelle [surveiller des sessions](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) ;
le côté outil se trouve dans la
[référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#watching).

<a id="addresses"></a>

## Adresses et tokens

- Les adresses distantes doivent utiliser `https://`. Une adresse collée sans
  schéma est lue comme `https://`. Un lien du client web collé fonctionne ; OAR
  le réduit à l’adresse de base du relais.
- Le `http://` simple n’est accepté que pour les adresses de bouclage (une
  redirection de port SSH, par exemple) et les plages de réseau privé : `10.x.x.x`, `172.16.x.x` à
  `172.31.x.x`, `192.168.x.x`, `100.64.x.x` à `100.127.x.x` et la plage IPv6
  `fc00::/7`. Un relais joint de cette façon est signalé par un avertissement.
  Sur une plage privée, celui-ci indique que le token traverse votre réseau
  sans chiffrement.
- Un `?token=` dans un lien collé sert à l’association et n’est pas conservé
  dans l’adresse enregistrée.
- <kbd>Ajouté en 0.9.27</kbd> La clé de l’autre relais, ou le token d’un relais antérieur à la
  0.9.27, est enregistré sur ce relais. Il n’apparaît jamais dans la liste des réglages ni dans
  la page web. L’outil ne donne jamais de clé ni de token à un agent : ses appels passent
  par ce relais, qui l’ajoute. Un agent tourne toutefois sous
  l’utilisateur du relais et pourrait lire ce qui est enregistré sur disque :
  voir [Secrets](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29#secrets).

<a id="troubleshooting"></a>

## Si ça ne marche pas

| Ce qui se passe | Pourquoi, et que faire |
|---|---|
| L’agent dit que le relais est verrouillé (`REMOTE_RELAY_LOCKED`) | Vous ne l’avez pas mentionné dans cette conversation. Tapez `@` et choisissez le relais. |
| La ligne affiche **Offline** (ou l’agent reçoit `REMOTE_RELAY_OFFLINE`) | L’autre relais ne tourne pas ou n’est pas joignable à l’adresse enregistrée. Appuyez sur **Check** une fois qu’il est revenu. |
| **Token not accepted** (ou `REMOTE_RELAY_UNAUTHORIZED`) | Le token de l’autre relais a changé, ou il n’accepte plus la clé qu’il a donnée à ce relais. Collez son lien d’association sous **Add a relay** ; la ligne existante est mise à jour. |
| La ligne indique **Re-add from link**, ou l’agent reçoit *Relay "…" refused this call … Ask the person to re-add relay "…" from its link* | <kbd>Ajouté en 0.9.27</kbd> L’autre relais refuse celui-ci faute d’une clé qu’il accepte (`REMOTE_RELAY_PEER_KEY_REQUIRED`) : une sauvegarde restaurée, la clé révoquée ou l’entrée retirée là-bas. Collez son lien d’association sous **Add a relay** ; les clés suivent dans les deux sens, même après un **Revoke key** là-bas. Ou, sur l’autre relais, **Renew key** sur la ligne de ce relais lui envoie une nouvelle clé. |
| Après un retour à la 0.9.26 ou antérieure, les relais associés affichent *unauthorized* (non autorisé) | <kbd>Ajouté en 0.9.27</kbd> Cette version ne sait pas utiliser les clés. Retirez chaque relais associé dans **Settings → Relays** avant de revenir en arrière, et associez-le de nouveau ensuite. Voir [Revenir à 0.9.26](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-26). |
| Un prompt affiche **claimed**, ou l’agent d’envoi a reçu *Arrived unverified: …* | <kbd>Ajouté en 0.9.27</kbd> Ce relais ne détient pas de clé confirmée ici. Mettez les deux relais à jour vers 0.9.27 ou plus récent et utilisez **Re-pair**. Voir [Prompts vérifiés et non vérifiés](#origins). |
| `REMOTE_RELAY_ORIGIN_MISMATCH` dans le journal ou une réponse | <kbd>Ajouté en 0.9.27</kbd> La clé d’un relais associé s’est présentée comme un autre relais, et a été refusée. Un OAR honnête ne fait jamais cela : vérifiez ce qui tourne là-bas, et **Revoke key** sur sa ligne en cas de doute. |
| `REMOTE_RELAY_PEER_SCOPE` | <kbd>Ajouté en 0.9.27</kbd> La clé d’un relais associé a servi sur une route hors des routes de relais, comme les réglages, les fichiers ou la propre route de réponse d’une carte. C’est voulu ; faites-le sur le relais lui-même. |
| L’ajout à sens unique indique *Nothing was saved here* | <kbd>Ajouté en 0.9.27</kbd> L’échange de clés a échoué à mi-chemin (l’autre relais est passé hors ligne, un proxy a répondu, ou il a refusé le token du lien). Rien n’a été enregistré. Appuyez de nouveau sur **Add**. |
| L’ajout indique que l’autre relais n’a pas accepté le token | Collez son token dans **Token of the other relay** et appuyez de nouveau sur **Add**. |
| L’ajout a réussi, mais « adding this relay there failed » (l’ajout de ce relais là-bas a échoué) | Souvent, **Public address** est vide, ou l’autre relais exécute un OAR plus ancien. Ajoutez ce relais à la main de l’autre côté. <kbd>Ajouté en 0.9.27</kbd> Un relais antérieur à la 0.9.27 ne reçoit aucun token de celui-ci : ajoutez ce relais là-bas avec le lien d’association de ce relais. |
| L’autre relais exécute un OAR plus ancien | Un relais antérieur à l’association peut toujours être ajouté d’ici, et sa ligne affiche sa version d’OAR, mais il ne peut pas s’associer en retour. Certaines actions, comme la consommation du forfait et la surveillance de sessions, demandent un relais plus récent et le signalent. |
| Les agents de l’autre relais ne peuvent pas envoyer de prompts ici (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** est désactivé sur ce relais. |
| Un agent est refusé avec `REMOTE_RELAY_HOP_LIMIT` | Le prompt sur lequel il travaille vient d’un autre relais et irait jusqu’à un troisième. Mentionnez vous-même ce troisième relais pour l’autoriser. <kbd>Ajouté en 0.9.26</kbd> Une session démarrée depuis un relais associé n’est plus refusée quand elle rend compte à la session qui l’a démarrée ; son propre relais a besoin de 0.9.26 pour cela. |
| That address is this relay (Cette adresse est ce relais) | Vous avez collé l’adresse de ce relais lui-même. Collez l’adresse d’un autre relais. |

Tous les codes d’erreur sont listés sous
[Erreurs](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#errors).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/remote-relays/">oar.sh/fr/docs/agents-together/remote-relays/</a>. Les modifications faites ici sont écrasées.</sub>
