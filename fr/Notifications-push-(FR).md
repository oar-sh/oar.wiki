<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Push-notifications) · [Deutsch](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Les notifications push vous préviennent quand un agent a besoin de vous ou a
terminé, alors qu’OAR n’est pas ouvert devant vous : une question attend, un
turn s’est terminé, un plan est prêt. Elles sont désactivées par défaut et vous
les activez séparément sur chaque appareil.

Votre propre relais les envoie à vos appareils via le service push de l’éditeur
de votre navigateur, avec son propre émetteur Web Push et ses propres clés
VAPID. Aucun serveur OAR n’intervient. Le relais crée les clés à son premier
démarrage et les garde dans sa base de données, si bien qu’elles survivent aux
redémarrages. Le texte d’une notification se limite à ce que vous autorisez sous
[Ce que montre une notification](#content) : par défaut, une ligne générique
sans aucun texte de la conversation.

<kbd>Ajouté en 0.9.29</kbd> Le relais chiffre et signe lui-même les notifications, sans le
paquet `web-push` qu’utilisaient les versions précédentes. Il n’y a rien à
configurer : les clés restent celles de la base de données, et les appareils
qui recevaient des notifications avant la mise à jour continuent de les
recevoir.

<kbd>Ajouté en 0.9.42</kbd> Un [bot Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) peut aussi
envoyer les réponses, les cartes de question et les erreurs de vos sessions
dans un chat Telegram. Le web push reste tel quel.

<a id="needs"></a>

## Ce qu’il vous faut

- **Une page sécurisée.** Ouvrez OAR en HTTPS, ou sur `localhost`. Sur toute
  autre adresse, le navigateur ne propose pas le push, et les réglages
  Notifications indiquent « Push requires a secure context. Open the app over
  HTTPS (or localhost) to enable notifications on this device. »
  Voir [Installer comme app](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29) pour la même règle.
- **Un navigateur avec le web push.** Il lui faut les service workers, la Push
  API et la Notification API. Sinon, les réglages indiquent « This browser does
  not support Web Push notifications. » (ou « ...service workers, which push
  notifications require. »).
- **La même chose sur tous les systèmes.** OAR vérifie ces fonctions du
  navigateur et rien d’autre ; il n’a pas de règle propre à iOS. Si le
  navigateur de votre iPhone ou iPad ne les propose pas, les réglages
  Notifications le disent.

<a id="setup"></a>

## L’activer

Faites-le sur chaque appareil qui doit recevoir des notifications. Le réglage
est enregistré par appareil : l’activer dans le navigateur de votre portable ne
fait rien pour votre téléphone.

1. Ouvrez [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#notifications) (Réglages → Notifications).
2. Activez **Enable push notifications on this device** (Activer les notifications push sur cet appareil).
3. Autorisez les notifications quand le navigateur le demande. La demande
   n’apparaît qu’après votre clic sur l’interrupteur, jamais au chargement de
   la page.
4. La ligne d’état indique « Push notifications are enabled on this device. They
   are only sent while no device has the app open. » et les autres contrôles se
   déverrouillent. (La règle exacte est qu’aucun appareil n’affiche OAR au
   premier plan ; voir [Quand aucune notification n’est envoyée](#suppressed).)
5. Choisissez les événements et ce que montrent les notifications (ci-dessous).

Il n’y a pas de bouton de notification de test. Pour vérifier que cela
fonctionne, laissez OAR en arrière-plan (ou fermez son onglet) et laissez un
court turn se terminer.

Désactiver de nouveau l’interrupteur garde l’appareil dans la liste, marqué
*disabled* (désactivé), et cesse de lui envoyer des notifications. Le réactiver
est immédiat.

<a id="devices"></a>

### La liste des appareils

En bas de l’onglet, **Devices** (Appareils) liste tous les appareils abonnés sur
ce relais, le dernier modifié en premier. Une ligne affiche :

- le nom de l’appareil (par exemple `Android Chrome`), déduit du
  navigateur et du système, ou *Unnamed device* (Appareil sans nom), avec
  *(this device)* (cet appareil) sur le vôtre et *disabled* là où il est
  désactivé ;
- **Last delivery** (Dernière remise) : quand une notification l’a atteint pour
  la dernière fois, ou *never* (jamais), plus la dernière erreur si la dernière
  tentative a échoué.

**Rename** (Renommer) demande un nouveau nom (jusqu’à 80 caractères). **Revoke**
(Révoquer) demande une confirmation, retire l’appareil du relais et, sur
l’appareil que vous utilisez, retire aussi son abonnement du navigateur. Un
autre appareil que vous révoquez d’ici cesse aussitôt de recevoir, mais son
navigateur ne peut pas en être informé d’ici : le navigateur garde son propre
abonnement jusqu’à ce que vous le supprimiez là-bas. Sur cet appareil, ouvrez
**Settings → Notifications** ; l’interrupteur apparaît désactivé. Réactivez-le
pour recevoir des notifications, ou retirez la permission de notification du
site dans les réglages de site de ce navigateur pour supprimer l’abonnement pour
de bon.

<a id="events"></a>

## Les événements

Chaque événement a son propre interrupteur sous **Notify about** (Notifier
pour). Les interrupteurs appartiennent à l’appareil : votre téléphone et votre
portable peuvent donc différer.

| Interrupteur | Par défaut | Titre de la notification | Se déclenche quand |
|---|---|---|---|
| **Questions from the agent** (Questions de l’agent) | Activé | Claude needs your input (Claude a besoin de votre réponse) | Un agent vous pose une question et une [carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) attend une réponse. <kbd>Ajouté en 0.9.20</kbd> Aussi une carte qu’attend un turn sur un [relais associé](#paired-relays). |
| **Turn completed** (Turn terminé) | Activé | Turn completed | Un turn se termine (un message intégré à un turn déjà en cours n’envoie pas sa propre notification). Voir [pendant qu’un turn tourne](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#away). |
| **Turn failed** (Turn échoué) | Activé | Turn failed | Un turn échoue. Un turn que vous avez arrêté compte comme échoué. |
| **Boards (plan reviews)** (Tableaux, relectures de plan) | Activé | Plan ready for review (Plan prêt à relire) | Un agent publie un [tableau de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29#notifications) à relire. |
| **CLI went offline** (La CLI est passée hors ligne) | Désactivé | CLI offline (CLI hors ligne) | Le relais perd sa connexion à l’hôte de la CLI. |
| **Host suspend fired or was dropped** (Mise en veille de l’hôte déclenchée ou abandonnée) | Activé | Host suspend (Mise en veille de l’hôte) | Une [mise en veille de l’hôte](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29) en file se déclenche, ou est abandonnée parce que le relais s’arrête ou redémarre. |
| **A new browser signed in (sent even while the app is open)** (Un nouveau navigateur s’est connecté, envoyé même quand l’app est ouverte) <kbd>Ajouté en 0.9.27</kbd> | Activé | New browser signed in (Nouveau navigateur connecté) | Un autre navigateur se connecte à ce relais avec le token du relais, un lien de connexion ou le terminal. Envoyée avant la fin de la connexion, même quand un appareil a OAR au premier plan, jamais à l’appareil du nouveau navigateur. Elle a une action **Sign it out** (Le déconnecter), et un appui ouvre **Settings → Security** (Réglages → Sécurité). Plusieurs en moins de 5 minutes se remplacent sans sonner de nouveau. Voir [Avis de nouvelle connexion](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** (Relais en pause, son disque n’accepte plus d’écritures, et reprise) <kbd>Ajouté en 0.9.46</kbd> | Activé | Relay on hold (Relais en pause) ; Relay resumed (Relais repris) | Le relais se met en [pause de stockage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold) (au plus une fois toutes les 15 minutes), puis encore une fois quand il reprend. |
| **Queued relay restart waited its maximum time** (Le redémarrage du relais en file a attendu le délai maximal) <kbd>Ajouté en 0.9.13</kbd> | Activé | Relay restart waiting (Redémarrage du relais en attente) | Un [redémarrage du relais](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#max-wait) en file a attendu son délai maximal et demande s’il faut redémarrer maintenant, continuer d’attendre ou annuler. |

> [!NOTE]
> **Le titre des notifications de question**
>
> Une notification de question nomme le fournisseur qui demande, par exemple
> « Claude needs your input ». Quand le fournisseur de la conversation n’est pas
> connu, elle indique « An agent needs your input ».

<a id="paired-relays"></a>

### Les cartes des relais associés <kbd>Ajouté en 0.9.20</kbd>

Une carte qu’attend un turn sur un [relais associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29),
une approbation ou une question qui bloque le turn, vous prévient une seule
fois en tout. Une carte de plan et une question non bloquante n’en font pas
partie.

- Le relais de la carte envoie une notification push aux appareils configurés
  chez lui, comme toujours.
- Quand cet envoi n’a atteint aucun de vos appareils, le premier relais associé
  qui a les notifications push activées et qui vérifie la carte l’envoie à sa
  place. C’est le cas quand aucun appareil n’est configuré sur le relais de la
  carte, ou que chaque envoi a échoué. Un appareil qui a ce relais ouvert au
  premier plan compte comme atteint.
- Son titre est `Approval waiting on relay "build-box"` ou
  `A question waits on relay "build-box"`. Elle n’a pas de boutons de réponse ;
  appuyer dessus ouvre la session sur ce relais.
- Elle suit l’interrupteur **Questions from the agent** et les réglages de
  [Ce que montre une notification](#content). Avec **Message preview** (Aperçu
  du message) sur **None (generic text)** (Aucun, texte générique), le
  corps d’une approbation ne nomme que son type, par exemple `New
  session · the session waits`. Avec un aperçu, c’est la ligne de résumé de la
  carte, par exemple `New session requested by 'Release lead': Review server, claude-sonnet-5-5`.
  Le titre ne nomme la session qu’avec **Include conversation title** (Inclure
  le titre de la conversation) activé.

Un relais vérifie ses relais associés environ toutes les 20 secondes, même
quand aucun navigateur n’est ouvert. Les deux relais doivent avoir OAR 0.9.20
ou plus récent : un relais plus ancien n’envoie jamais la carte d’un autre
relais.

<kbd>Ajouté en 0.9.27</kbd> Chaque relais garde sa propre connexion et ses propres appareils push. Pour
activer le push d’un relais associé depuis ce navigateur, utilisez **Settings → Relays →
This browser on your paired relays → Turn on push there** (Réglages → Relais → Ce navigateur sur vos relais associés → Activer le push là-bas), qui ouvre l’onglet
**Notifications** de ce relais dans une nouvelle fenêtre ; **Sign in there** (Se connecter là-bas) vous connecte
d’abord. Un relais sur le même hôte que cette page, avec un autre port, partage le
cookie de connexion de ce navigateur, et les deux se déconnectent l’un l’autre ; la liste
en avertit.

<a id="suppressed"></a>

### Quand aucune notification n’est envoyée

- **Tant qu’un appareil a OAR au premier plan.** Si l’un de vos appareils
  affiche OAR à l’écran, rien n’est envoyé à aucun appareil. <kbd>Ajouté en 0.9.27</kbd> La seule
  exception est une nouvelle connexion, toujours envoyée. Une page visible le
  signale au relais toutes les 30 secondes, et le relais considère un appareil
  comme actif pendant 90 secondes après son dernier signalement. Une page
  masquée le signale aussitôt. Si le relais ne peut pas le savoir, il n’envoie
  rien.
- **Pour un turn qu’un autre agent a démarré.** Quand un agent sur un autre
  relais (ou une session démarrée par un agent) envoie un prompt à une session,
  ce turn n’envoie ni *Turn completed* ni *Turn failed* : c’est l’agent qui
  attend, et il vous rend compte lui-même. Voir
  [messages entre agents](https://github.com/oar-sh/oar/wiki/Messages-entre-agents-%28FR%29#notifications).
  Les questions vous parviennent toujours.
- **Pour un turn qui répond à des événements du relais.** Un turn démarré par un
  événement du relais n’envoie ni l’une ni l’autre, pour la même raison ; un
  agent qui surveille et répond à des événements envoie lui-même une
  notification quand quelque chose compte. Rien ne change pour les questions.
- **Les événements que vous avez désactivés** sur cet appareil, ou un appareil
  désactivé.

Une notification qui ne peut pas être remise tout de suite est conservée par le
service push jusqu’à 12 heures.

<a id="content"></a>

## Ce que montre une notification

Trois réglages, eux aussi par appareil, décident de la part de la conversation
qui quitte le relais.

| Réglage | Par défaut | Options |
|---|---|---|
| **Include conversation title** | Désactivé | Une fois activé, le titre devient « Turn completed — *titre de la conversation* », le titre entier coupé à 120 caractères. |
| **Message preview** | None (generic text) | **None (generic text)**, **Truncated** (Tronqué), **Full text** (Texte intégral). |
| **Preview length (characters)** (Longueur de l’aperçu en caractères) | 80 | 20 à 500. Utilisé seulement avec **Truncated**, qui ajoute « … » quand il coupe. |

Avec **Message preview** sur **None (generic text)**, le corps est une ligne
fixe :

| Événement | Corps sans aperçu |
|---|---|
| Question | The agent asked a question. |
| Turn completed | The agent finished its turn. |
| Turn failed | The agent turn failed. |
| Plan ready (Plan prêt) | The agent posted a board for review. |
| CLI offline | The relay lost its connection to the CLI host. |
| Host suspend | The queued host suspend changed state. |
| Relay restart waiting | The queued relay restart has waited its maximum time. |

Avec un aperçu, le corps est le texte de la question, la réponse (ou le texte
d’erreur d’un turn échoué), ou le titre du tableau de plan. **Full text** est
coupé à 2 000 caractères.

La notification porte aussi quelques identifiants dont l’app a besoin pour
ouvrir la bonne conversation (la conversation, la question, le tableau ou le
message). Les choix courts d’une question l’accompagnent aussi, quel que soit le
réglage d’aperçu, parce qu’ils deviennent les boutons (voir
[Répondre depuis la notification](#answering)).

Trois événements ignorent le réglage d’aperçu. **CLI went offline** affiche
toujours sa ligne fixe. **Host suspend fired or was dropped** affiche toujours
son propre message (« All agents finished; the host is suspending now. » ou
« Queued host suspend dropped: relay ... »). **Queued relay restart waited its
maximum time** affiche lui aussi toujours son propre message, par exemple
« The queued relay restart has waited 30 min for 2 sessions. Restart now, keep
waiting or cancel it. ».

Pour plus de confidentialité, laissez le titre et l’aperçu désactivés : rien de
vos conversations ne figure alors dans la notification.

<a id="tapping"></a>

## Appuyer sur une notification

Appuyer sur une notification ouvre OAR sur cette conversation (une notification
sans conversation, comme *CLI offline*, ouvre simplement OAR). Si OAR est déjà
ouvert dans une fenêtre, cette fenêtre passe au premier plan et affiche la
conversation ; sinon, une nouvelle fenêtre s’ouvre. Chaque événement a sa
propre notification : elles s’empilent et ne se remplacent pas.

<a id="answering"></a>

### Répondre depuis la notification

Une notification de question peut porter des boutons pour les choix de la
question :

- jusqu’à trois choix, et pas plus de boutons que votre appareil n’en affiche ;
- un choix de plus de 120 caractères n’a pas de bouton, et le libellé d’un
  bouton est raccourci à 40 caractères (la réponse envoyée est le choix
  complet) ;
- appuyer sur un bouton envoie cette réponse au relais sans ouvrir OAR, tant que
  la question attend encore et que le navigateur est connecté au relais.

Si la réponse n’aboutit pas (la question a reçu une réponse ailleurs, a expiré,
ou vous êtes hors ligne), l’appui ouvre plutôt la conversation, pour que vous
voyiez pourquoi. <kbd>Ajouté en 0.9.27</kbd> Un navigateur qui a été déconnecté affiche *Signed out, open
OAR* : ouvrez OAR et reconnectez-vous. Voir [cartes de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29).

<a id="devices-and-addresses"></a>

## Plusieurs appareils, abonnements expirés, nouvelle adresse

- **Plusieurs appareils.** Chaque appareil que vous avez activé reçoit chaque
  notification dont il a activé l’événement. La règle du premier plan
  s’applique à tous ensemble.
- **Un abonnement expiré.** Quand le service push signale qu’un abonnement
  n’existe plus, le relais retire de lui-même l’appareil de la liste. Un
  appareil qui continue d’échouer pour une autre raison est retiré après
  8 envois échoués d’affilée. Réactivez le réglage sur cet appareil pour
  l’abonner à nouveau.
- **Après un changement d’adresse du relais.** Un abonnement appartient à la
  page depuis laquelle vous l’avez activé. Ouvrez OAR à la nouvelle adresse sur
  chaque appareil et regardez **Settings → Notifications** : un appareil qui n’y
  est pas abonné montre l’interrupteur désactivé. L’ancienne entrée reste dans
  la liste jusqu’à ce que vous la supprimiez avec **Revoke** ou que le service
  push la signale disparue. Le relais garde ses clés push d’un redémarrage à
  l’autre : un redémarrage à la même adresse ne demande donc pas de nouvelle
  configuration.

<a id="troubleshooting"></a>

## Dépannage

| Problème | Cause et solution |
|---|---|
| L’interrupteur est grisé et l’état dit que le push exige un contexte sécurisé | La page n’est pas en HTTPS ni sur `localhost`. Ouvrez le relais en HTTPS, par exemple via un proxy inverse ou un tunnel. |
| L’état dit que le navigateur ne prend pas en charge le web push ou les service workers | Utilisez un navigateur qui les prend en charge. L’interrupteur reste désactivé d’ici là. |
| Aucune demande de permission n’apparaît | La demande n’apparaît qu’après un clic sur l’interrupteur. Si l’état indique « Notifications are blocked for this site », autorisez les notifications pour le site dans les réglages de site du navigateur, puis rouvrez la boîte de dialogue Settings. |
| Les notifications n’arrivent plus | Vérifiez **Last delivery** et la dernière erreur dans la liste des appareils. Assurez-vous que l’appareil n’est pas marqué *disabled*, que l’interrupteur de l’événement est activé et que le navigateur autorise toujours les notifications. Si l’appareil a disparu de la liste, réactivez le réglage. |
| Rien n’arrive alors que le réglage est activé | Un autre appareil a peut-être OAR ouvert devant vous ; cela bloque l’envoi vers tous les appareils. Fermez-le ou masquez-le, et patientez un instant. |
| Des notifications arrivent alors qu’OAR est ouvert sur un autre appareil | Le relais ne considère un appareil comme actif que tant que sa page est visible et s’est signalée dans les 90 dernières secondes. Un onglet ouvert mais masqué, un téléphone verrouillé ou une connexion perdue ne comptent pas. |
| La notification ne contient aucun texte de la conversation | **Message preview** est sur **None (generic text)**, la valeur par défaut. Choisissez **Truncated** ou **Full text**. |
| Un turn s’est terminé et aucun *Turn completed* n’est arrivé | Le turn a été démarré par un autre agent ou répondait à un événement du relais, ou **Turn completed** est désactivé sur cet appareil. |
| Les boutons de réponse manquent | La question n’a pas de choix, ils dépassent 120 caractères, ou votre appareil affiche moins de boutons. Une carte d’un relais associé n’en
a jamais. Appuyez sur la notification et répondez dans OAR. |

Voir aussi [Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#notifications) pour
la liste des contrôles, et
[pause à la limite d’utilisation](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29#notifications)
pour la façon dont un turn en pause envoie ses notifications.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/devices/notifications/">oar.sh/fr/docs/devices/notifications/</a>. Les modifications faites ici sont écrasées.</sub>
