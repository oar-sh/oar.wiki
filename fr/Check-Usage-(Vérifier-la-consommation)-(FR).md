<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Check-Usage) · [Deutsch](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Check Usage** (Vérifier la consommation) répond à une seule question : combien
reste-t-il sur le forfait de chaque fournisseur, et quand se recharge-t-il ? Elle
a un onglet par fournisseur, avec des jauges pour les limites, leurs heures de
réinitialisation et des détails repliés en dessous. Utilisez-la avant de lancer
une longue tâche, ou pour comprendre pourquoi un turn a été refusé. Ce n’est pas
la même chose que le bouton **🧠**, qui montre à quel point la fenêtre de
contexte d’une conversation est remplie. Voir
[La fenêtre de contexte](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29).

<a id="open"></a>

## L’ouvrir

Cliquez sur **📊** dans l’[en-tête de la conversation](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons) (son info-bulle indique *Check usage*, Vérifier la consommation).
<kbd>Ajouté en 0.9.21</kbd> Quand l’en-tête n’a pas de place pour lui, choisissez plutôt **📊 Check Usage** dans le
[menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu).
Il est là, qu’une conversation soit ouverte ou non. Il n’est pas dans une
[vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer). La boîte de
dialogue a pour titre **Plan usage** (Consommation du forfait). Son sous-titre
compte les fournisseurs qui transmettent des jauges et la prochaine
réinitialisation, par exemple `3 providers
reporting · next reset in 2 h 10 min`.

Les onglets, dans cet ordre :

| Onglet | Affiché |
|---|---|
| **Copilot** | <kbd>Ajouté en 0.9.30</kbd> Tant que Copilot est activé |
| **Claude** | Toujours |
| **Claude Cloud** | Seulement quand Claude Cloud est activé |
| **Claude API** | <kbd>Ajouté en 0.9.18</kbd> Quand une clé Claude API est enregistrée, même si Claude API est désactivé |
| **Cursor** | Toujours |
| **Grok** | Seulement quand Grok est activé |
| **DeepSeek** | <kbd>Ajouté en 0.9.17</kbd> Seulement quand DeepSeek est activé |
| **OpenAI images** (Images OpenAI) | <kbd>Ajouté en 0.9.25</kbd> Quand une clé OpenAI est enregistrée, ou quand les turns d’image ont coûté quelque chose ce mois-ci |

La boîte de dialogue s’ouvre sur l’onglet de la conversation où vous êtes. Un
chat Claude Cloud s’ouvre sur **Claude Cloud**, un chat Claude API sur
**Claude API**, <kbd>Ajouté en 0.9.25</kbd> un chat d’image sur **OpenAI images**. Elle s’ouvre sur le premier onglet, **Copilot**, quand aucune
conversation n’est ouverte, ou quand le fournisseur de la conversation n’a pas
d’onglet : un chat OpenAI avec votre propre clé, ou un chat
Claude Cloud alors que Claude Cloud est désactivé. Voir [OpenAI](#openai).

<a id="card"></a>

## Lire une carte

Chaque carte a un titre, des badges, des jauges et des sections repliées avec
les détails. Une jauge est une barre avec un pourcentage, une ligne comme
`120 of 1500 used · 1380 left`, et un compte à rebours jusqu’à la
réinitialisation (`resets in 3 d 4 h`, ou une date quand elle est à plus de
14 jours). Un crédit qui prend fin définitivement affiche `expires` au lieu de
`resets`. La barre est verte sous 50 %, change de couleur à 50 et à 75 %, et
devient rouge à 90. Une jauge qui est une estimation porte un petit indicateur
*estimated* (Estimé). Une limite proche porte le mot d’avertissement propre au
fournisseur. La carte se termine par une ligne `Updated <date> <time> UTC` et
des liens vers la page de consommation ou de facturation du fournisseur.

Les badges disent ce qu’est la carte :

| Badge | Signification |
|---|---|
| Le nom du forfait | Le forfait que signale le fournisseur. Sur Cursor sans barres en direct, il affiche **Manual allowance** (Allocation manuelle). |
| **Live** (En direct) | Lu depuis le compte du fournisseur |
| **Cached** (En cache) | La lecture d’un turn précédent est affichée à nouveau |
| **From last turn** (Du dernier turn) | Les chiffres ont été écrits par le dernier turn de ce fournisseur |
| **Estimated** | Calculé par OAR, d’après les chiffres que vous avez saisis |
| **Partial** (Partiel), **Unavailable** (Indisponible), **Not configured** (Non configuré), **Error** (Erreur) | Une partie de la carte, ou rien, a pu être remplie ; la ligne sous le titre dit pourquoi |

L’heure **Updated** (Mis à jour) est celle de la lecture dont viennent les
jauges, avec deux exceptions : sur Cursor, c’est le dernier turn qu’OAR a
comptabilisé, et sur Grok le dernier turn qu’il a enregistré, même quand des
barres en direct sont affichées. Une carte sans rien à signaler n’a pas
d’heure.

<a id="charts"></a>

## Les graphiques, sur chaque onglet <kbd>Ajouté en 0.9.28</kbd>

Sous les jauges, avant les sections Tokens, chaque onglet trace ce que les
turns de ce relais sur le fournisseur ont coûté ou consommé : un **graphique
journalier**, une colonne par jour empilée par modèle, et une **répartition par
modèle** sur les mêmes jours. La répartition est une seule ligne découpée
entre tous les modèles, chaque segment aussi long que sa part, avec en dessous
la valeur et la part de chaque modèle, du plus important au plus petit. Les
deux graphiques viennent des mêmes enregistrements que les
[sections Tokens](#tokens), selon les jours du relais.

<a href="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-charts.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46" alt="Check Usage d’OAR sur l’onglet Claude : le sélecteur 7, 30 et 90 jours au-dessus d’un graphique journalier de l’utilisation aux prix de l’API empilée par modèle, avec le jour du pic, le total et le total de chaque modèle, et en dessous la répartition par modèle en une seule ligne, où chaque modèle est listé avec son montant et sa part"></picture></a>

**Window** (Période), au-dessus des graphiques, affiche les 7, 30 ou 90
derniers jours : **7 days**, **30 days** ou **90 days** (7 jours, 30 jours,
90 jours) ; 30 au départ. Le choix vaut pour tous les onglets
et ce navigateur le retient, à travers une actualisation, une réouverture et un
rechargement.

Ce qu’un onglet trace dépend de ce que signale le fournisseur :

| Onglet | Graphiques | Ce qu’ils montrent |
|---|---|---|
| Claude API, Grok, images OpenAI | **Daily spend** (Dépenses quotidiennes), **Where the money goes** (Où va l’argent) | L’argent : l’estimation de Claude Code pour la clé, le coût que l’agent de Grok signale par turn, l’estimation d’OAR par appel d’image |
| Claude, Claude Cloud | **Daily use at API prices** (Utilisation quotidienne aux prix de l’API), **Where it would go at API prices** (Où cela irait aux prix de l’API) | Le chiffre de Claude Code aux prix de l’API, que l’abonnement ne facture pas |
| Copilot, Cursor | **Daily tokens** (Tokens quotidiens), **Where the tokens go** (Où vont les tokens) | Des tokens, parce que ces fournisseurs ne signalent aucun coût par turn : entrée fraîche, sortie, écritures et lectures du cache |
| DeepSeek | ses propres graphiques | Voir [la carte de consommation de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#usage-card) |

- Le titre de chaque graphique nomme sa période, par exemple *Daily spend,
  last 30 days* (Dépenses quotidiennes, 30 derniers jours). Chaque graphique a
  les mêmes chiffres **As a table** (Sous forme de tableau) en dessous.
- Les deux graphiques montrent tous les modèles, et un modèle a la même couleur
  dans les deux et dans chaque période, selon son rang sur 90 jours : huit
  couleurs, puis du gris. Rien n’est regroupé dans **Other models** (Autres
  modèles).
- Au-dessus du graphique journalier, une ligne donne le jour du pic et le total
  de la période, et sa légende donne le total de chaque modèle : les chiffres
  sont donc là sans infobulle. Sur un écran étroit, les colonnes sont plus
  hautes.
- Un jour sans turn est une colonne vide. Les tokens sans prix sont nommés dans
  la note, jamais tracés à 0 $. Un onglet de coût dont les turns n’ont porté
  aucun coût trace des tokens et dit pourquoi.
- Une période sans rien à tracer l’indique, par exemple *Nothing to chart in
  the last 7 days.*, pour que vous puissiez en choisir une plus longue. Un
  onglet sans rien sur 90 jours n’a pas de graphiques.
- L’onglet Copilot a une seconde paire pour votre propre clé OpenAI, intitulée
  *… — own OpenAI key*.
- Le décompte a commencé avec 0.9.20 : jusqu’à fin janvier 2027, les 90 jours
  sont donc en partie vides, et la note indique depuis quand l’onglet compte.

<a id="tokens"></a>

## Les tokens, sur chaque onglet <kbd>Ajouté en 0.9.20</kbd>

Chaque onglet affiche aussi les tokens qu’ont consommés les turns de ce relais
chez ce fournisseur, dans deux sections ouvertes à l’ouverture de la boîte de
dialogue :

- **Tokens** : **Today** (Aujourd’hui), **This month** (Ce mois-ci) et
  **All time** (Depuis le début), chacun avec la part de l’entrée servie par le
  cache, par exemple `45% of input from the cache`.
- **Tokens by model, this month** (Tokens par modèle, ce mois-ci) : une ligne
  par modèle, avec à côté le total de ce modèle pour aujourd’hui et depuis le
  début.

Chaque chiffre se décompose de la même façon :

```text
in 1.2M · out 340k · cache w 1.1M · cache r 45.3M
```

| Partie | Ce qu’elle compte |
|---|---|
| `in` | l’entrée nouvelle : l’entrée qui ne vient pas du cache |
| `out` | la sortie |
| `cache w` | les écritures en cache : l’entrée écrite dans le cache du fournisseur |
| `cache r` | les lectures en cache : l’entrée servie par le cache |

Un chiffre que le fournisseur ne signale pas s’affiche `—`, et la note sous la
section dit pourquoi, par exemple « OpenAI does not report cache writes. », ou
que certains turns l’ont omis. `0` signifie toujours que le fournisseur a
signalé zéro. La note indique aussi depuis quand l’onglet compte. Les jours et
les mois suivent l’horloge et le fuseau horaire du relais. Un onglet dont le
fournisseur n’a fait tourner aucun turn depuis n’a pas de sections Tokens.

Un modèle apparaît sous le nom que l’onglet lui donne ailleurs. Deux
identifiants de modèle sous un même nom, comme un identifiant Claude daté et
un non daté, forment une seule ligne dont les tokens s’additionnent ; pointer
la ligne affiche les identifiants.

Sur l’onglet Copilot, les turns sur votre propre clé OpenAI forment un groupe
à part, **Tokens — own OpenAI key** (Tokens, clé OpenAI personnelle) et
**Tokens by model, this month — own OpenAI key** (Tokens par modèle, ce
mois-ci, clé OpenAI personnelle), jamais mélangé aux chiffres du forfait. Sur
les onglets Claude API et DeepSeek, les jours d’avant la mise à jour vers
0.9.20 sont copiés une fois, avec les écritures en cache comptées dans `in`,
et la note dit jusqu’à quand.

Le décompte commence quand les workers de session du relais tournent en
0.9.20. Un chat que vous supprimez emporte ses propres relevés de tokens ; les
sommes journalières restent. Ne sont pas comptés : un compactage Copilot qui
se termine entre deux turns et, dans le premier turn d’un chat Claude repris
dans un nouveau processus, ce qu’ont consommé ses subagents.
**ℹ️ About OAR** (À propos d’OAR) affiche les tokens de chaque fournisseur
depuis le début, voir [Le menu de la conversation](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#about).

<a id="refresh"></a>

## Actualisation et fraîcheur des chiffres

La boîte de dialogue n’attend pas tous les fournisseurs. Elle affiche aussitôt
la lecture qu’elle avait montrée la dernière fois (votre navigateur la garde
jusqu’à ce que vous fermiez l’onglet du navigateur) et ne lit en direct que le
fournisseur de l’onglet ouvert. La carte affiche `updating…` à côté de son
titre jusqu’à l’arrivée de la réponse. Un fournisseur pour lequel le relais n’a
aucune réponse antérieure est lu une fois lui aussi.

- **Refresh** (Actualiser), en haut, lit l’onglet ouvert en direct. Il
  n’actualise rien d’autre.
- Passer à un autre onglet lit ce fournisseur en direct si sa lecture date de
  plus d’une minute.
- Les onglets que vous n’avez pas ouverts affichent la dernière réponse en
  direct du relais pour ce fournisseur ; une carte n’est donc pas vide du seul
  fait que vous ne l’avez pas encore regardée.

Quand une lecture en direct échoue, la carte se rabat sur ce qu’elle a, s’il y
a quelque chose :

- **Claude** : la lecture du dernier turn Claude, avec `Live account usage
  could not be read, so this is the reading of the last Claude turn.` et la
  raison. La lecture abandonne au bout de 3 secondes.
- **Copilot** sans détail de facturation : `Detailed billing data unavailable`
  et la raison, les jauges étant conservées. Si le quota lui-même ne peut pas
  être lu, la carte affiche une **Error** avec la raison, et aucun quota
  antérieur.
- **Claude Cloud**, **Cursor**, **Grok** : les dépenses qu’OAR a comptées
  lui-même.
- **DeepSeek** : le dernier solde lu, avec son heure, et les dépenses qu’OAR a
  comptées lui-même.

Une carte sans rien à montrer dit pourquoi dans la ligne sous son titre et
reçoit un badge **Error**, **Unavailable** ou **Not configured**.

<a id="by-provider"></a>

## Par fournisseur

<a id="copilot"></a>

### GitHub Copilot

<kbd>Ajouté en 0.9.30</kbd> L’onglet est là tant que Copilot est
[activé](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch) ; tant qu’il est désactivé,
le relais ne lit rien de votre compte Copilot.

La carte lit le quota de votre compte Copilot. Elle utilise
`GH_TOKEN` ou `GITHUB_TOKEN` de l’environnement du relais quand l’un d’eux est
défini, et sinon la connexion de `gh` sur la machine du relais. Ses badges sont
le nom du forfait tel que GitHub le signale et **Live**. Elle est lue en direct
à chaque actualisation de l’onglet, et ne porte donc jamais **Cached**.

| Jauge | Ce que c’est |
|---|---|
| **AI credits** (Crédits d’IA) ou **Premium requests** (Requêtes premium) | Le quota mesuré de votre forfait. Le libellé suit ce que GitHub mesure pour le forfait. |
| **Plan quota** (Quota du forfait) | L’allocation propre du forfait, dans la même unité |
| **Chat & completions** (Chat et complétions) | Une jauge plus petite. `Included with your plan` quand elle est illimitée. |

Chaque jauge montre le consommé, l’allocation, ce qui reste et la date de
réinitialisation. GitHub signale un jour calendaire, et OAR le compte à partir
de minuit UTC.

Les sections repliées ajoutent :

- **Billed usage this period** (Consommation facturée sur la période),
  **By model** (Par modèle) et **By product** (Par produit) : ce qu’a coûté la
  période, en dollars. Elles n’apparaissent que si votre token GitHub peut lire
  la facturation personnelle ; un simple token `gh` ne le peut souvent pas, et
  les jauges sont complètes sans elles.
- **Last SDK worker turn** (Dernier turn du worker SDK) : les
  crédits d’IA qu’a dépensés ce turn, ses tokens d’entrée, de sortie et de
  contexte, les appels au modèle et le dépassement, avec le modèle et depuis
  combien de temps il a été capturé. Ce sont les chiffres d’un seul turn, pas
  un total cumulé, et ils disparaissent au bout de sept jours.

La ligne sous chaque réponse Copilot (`+N` crédits, `month N% left`) appartient
à ce seul turn ; la carte est l’état actuel du compte. Voir
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#usage).

<a id="claude"></a>

### Claude

La carte Claude montre les limites de votre abonnement Claude sous forme de
jauges :

| Jauge | Ce que c’est |
|---|---|
| **Current session (5 h)** (Session en cours, 5 h) | Une fenêtre de 5 heures, seulement quand Claude en signale une pour votre compte |
| **Weekly limit** (Limite hebdomadaire) | La fenêtre hebdomadaire de tout le forfait |
| **Weekly** (Hebdomadaire) suivi d’un nom de modèle ou de produit, comme **Weekly Fable** (Fable hebdomadaire), **Weekly Sonnet** (Sonnet hebdomadaire), **Weekly Opus** (Opus hebdomadaire) ou **Weekly (OAuth apps)** (Hebdomadaire, apps OAuth) | Les fenêtres hebdomadaires par modèle et par produit, quand votre forfait en a |
| **Extra usage credits** (Crédits d’utilisation supplémentaire) | Les dépenses en utilisation supplémentaire par rapport à sa limite mensuelle, ou `Extra usage is disabled for this account` |

Chaque jauge montre quelle part de sa fenêtre est utilisée et quand elle est
réinitialisée, par exemple *57% used · resets in 2 d 6 h* (57 % utilisés ·
réinitialisation dans 2 j 6 h), avec le pourcentage à côté de son nom. Sous son titre, la carte nomme le compte Claude connecté (voir
[ce que la boîte de dialogue montre de vous](#privacy)). Les sections repliées
montrent **Latest session totals** (Totaux de la dernière session), avec le
coût, le temps d’API et le temps réel et les lignes modifiées,
**By model (session)** (Par modèle, session) avec les tokens, et
**What is driving usage** (Ce qui fait la consommation) pour les dernières
24 heures et les 7 derniers jours. Cette dernière est approximative : elle est
calculée uniquement à partir des fils de conversation présents sur la machine
du relais. <kbd>Ajouté en 0.9.32</kbd> Ce calcul est lent ; il ne tourne donc plus à la fin
de chaque turn : au plus toutes les demi-heures, le relais le fait exécuter par
un worker Claude dans un processus Claude Code à part, et la carte garde son
résultat jusqu’à une heure.

Il y a deux sources, et le badge indique laquelle vous voyez :

- **Dernier turn.** Sans Claude Cloud, les chiffres sont lus depuis la session
  active à la fin d’un turn Claude. Le relais ne lance jamais de turn caché pour
  les actualiser ; la lecture a donc l’âge de votre dernier turn Claude, et le
  badge affiche **Cached**. Avant le premier turn, la carte indique qu’aucune
  consommation n’a encore été capturée. Une session qui se connecte avec une clé
  d’API ou un fournisseur tiers n’a pas de limites de forfait, et ne montre que
  le coût de sa session.
  <kbd>Ajouté en 0.9.32</kbd> Un turn qui n’a pas pu lire toutes les limites, parce que la
  lecture a expiré ou que la réponse omettait une fenêtre, garde les barres du
  turn précédent : une telle barre reste, avec une note qui indique son âge,
  jusqu’à la réinitialisation de sa fenêtre. Une barre dont la réinitialisation
  est passée n’est pas dessinée. Une lecture qui indique que la connexion n’a
  pas de limites de forfait, ou qu’elle relève d’un autre forfait, remplace les
  barres aussitôt. Une carte sans barres dit pourquoi.
- **Live** <kbd>Ajouté en 0.9.7</kbd>. Avec [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29)
  activé, les limites sont lues depuis le compte quand la boîte de dialogue lit
  l’onglet Claude ou Claude Cloud (conservées une minute), sans aucun turn. La
  carte reçoit un badge **Live**, le mot d’avertissement du fournisseur sur une
  limite qui approche, **This week by product** (Cette semaine par produit), qui
  montre Claude Code, les chats et les autres produits en parts de la semaine,
  et les **Prepaid credits** (Crédits prépayés) de l’organisation quand il y en
  a. Les réinitialisations de limites ne sont affichées
  que sur claude.ai ; la carte y renvoie.

Un turn qui atteint une limite est mis en pause et reprend après la
réinitialisation. Voir
[Quand une limite d’utilisation est atteinte](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29).

<a id="claude-cloud"></a>

### Claude Cloud

L’onglet **Claude Cloud** n’apparaît que si l’interrupteur
**Enable Claude Cloud for New Chat** (Activer Claude Cloud dans Nouveau chat)
est activé sous [**Settings → Providers → Claude Cloud**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#providers) (Réglages → Fournisseurs → Claude Cloud).
C’est aussi cet interrupteur qui permet au relais de lire les chiffres du compte
avec la connexion de la CLI Claude. Voir
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#usage).

La carte comporte :

- une jauge par crédit en dollars que détient le compte : consommé, restant, et
  date d’expiration ;
- **Cloud spend (OAR sessions)** (Dépenses cloud, sessions OAR) : le coût
  qu’Anthropic signale par session cloud, additionné sur les conversations cloud
  que ce relais possède encore. Quand vous ouvrez la boîte de dialogue depuis un
  chat cloud, la section repliée montre aussi le coût propre de ce chat ;
- **Latest cloud session report** (Dernier rapport de session cloud) : son coût
  et ses durées signalés, et **By model (latest cloud session report)** (Par
  modèle, dernier rapport de session cloud) avec les tokens.

Ce sont les coûts signalés par Anthropic, pas un relevé de facturation, et les
sessions démarrées ailleurs ne sont pas comptées. Un crédit offert mais pas
encore réclamé est mentionné avec un lien vers claude.ai. Les turns cloud
dépensent d’abord le crédit cloud ; sans crédit, ils comptent sur les limites
Claude de l’onglet Claude. Si le compte ne peut pas être lu, la carte affiche
`The account usage could not be
read, so a cloud credit is not shown.` et garde les dépenses qu’elle connaît.

<a id="claude-api"></a>

### Claude API <kbd>Ajouté en 0.9.18</kbd>

L’onglet **Claude API** est là tant qu’une clé est enregistrée dans
[**Settings → Providers → Claude API**](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#api-key) (Réglages → Fournisseurs → Claude API),
même avec Claude API désactivé, pour que les dépenses du mois restent visibles.
Sa carte parle d’argent : ce que les turns de ce relais sur la clé ont coûté,
selon l’estimation, aujourd’hui et ce mois-ci, par modèle, et
une barre **Monthly cap** (Plafond mensuel) quand un plafond est défini. <kbd>Ajouté en 0.9.20</kbd>
Ses tokens sont dans les [sections Tokens](#tokens), avec les écritures en
cache à part. Les
chiffres sont l’estimation propre de Claude Code d’après sa table de prix ; la
page de facturation de la Console, accessible depuis la carte par
**Console billing** (Facturation Console), a les vrais chiffres et le solde. Un
modèle dont Claude Code ne connaît pas le prix affiche `no price known`, jamais
0 $. Le badge affiche **From last turn**.

Tout ce que montre la carte est expliqué sur
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#usage-card), avec le
[plafond mensuel](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap).

<a id="cursor"></a>

### Cursor

Cursor n’indique pas à OAR ce que comprend votre forfait ; la carte a donc deux
sources et dit laquelle elle a utilisée. Les réglages, les enveloppes et le
token sont décrits sur [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29#usage). Tant que Cursor
est désactivé, la carte affiche `Cursor is not enabled in provider settings.`

- **Dépenses depuis OAR, une estimation.** Après chaque turn, OAR impute les
  dépenses facturées de l’agent au cycle de facturation en cours, dans
  l’enveloppe **Cursor Models** (Modèles Cursor) ou **Other Models** (Autres
  modèles) selon le modèle qui l’a exécuté. Une troisième, **Unclassified**
  (Non classé), n’apparaît que s’il y a des dépenses qu’OAR ne peut pas
  attribuer. Par rapport à l’allocation mensuelle que vous avez saisie pour une
  enveloppe, la jauge montre le consommé et le restant ; sans allocation, elle
  ne montre que les dépenses. Les jauges mesurent le coût brut du modèle ; les
  sections repliées listent ce que Cursor a réellement facturé, souvent 0,00 $
  pour une utilisation incluse dans le forfait. Les badges affichent
  **Manual allowance** et **Estimated**, et la carte renvoie au tableau de bord
  Spending de Cursor, qui fait foi.
- **Barres du forfait en direct, depuis le tableau de bord.** Avec un token de
  session du tableau de bord, la carte ajoute les barres **Plan usage (total)**
  (Consommation du forfait, total), **Auto + Composer** et **API** lues en
  direct depuis Cursor, un badge avec le nom du forfait, une section
  **Plan (live)** (Forfait, en direct) avec les dépenses incluses et à la
  demande, et les vraies dates du cycle. Le badge devient **Live** et les jauges
  des enveloppes passent au second plan. Si Cursor refuse le token, ou si aucun
  n’est trouvé, la carte le dit et se rabat sur les estimations.

<a id="grok"></a>

### Grok

L’onglet **Grok** n’apparaît que si Grok est activé. Les réglages sont sur
[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#usage).

- **Weekly plan usage** (Consommation hebdomadaire du forfait) est un
  pourcentage en direct avec l’heure de réinitialisation, lu avec la connexion
  de la CLI Grok sur la machine du relais, avec la part de chaque produit quand
  le compte la signale. Un forfait sur une autre période affiche **Plan usage**
  et la période. Sans connexion CLI, ou quand le compte ne signale pas ce
  chiffre, la barre est absente. <kbd>Ajouté en 0.9.32</kbd> La carte dit alors pourquoi :
  Grok n’est pas connecté sur le relais, xAI a refusé la requête pour cette
  connexion (le plus souvent faute d’abonnement, ou parce que la connexion a
  expiré), la requête a échoué ou expiré, ou xAI a répondu dans un format
  qu’OAR ne connaît pas ; elle indique aussi quand elle a essayé pour la
  dernière fois.
- **Estimated monthly spend** (Dépenses mensuelles estimées) apparaît quand vous
  saisissez une **Monthly allowance (USD)** (Allocation mensuelle, USD) sous
  **Settings → Providers → Grok** (Réglages → Fournisseurs → Grok). Elle compare
  le décompte qu’OAR fait lui-même des turns Grok avec votre budget, et elle est
  signalée comme estimation. Grok ne signale aucun solde en dollars. Le badge
  affiche **Estimated** quand aucun chiffre en direct n’est affiché.
- **Latest turn** (Dernier turn) et **By model (last turn)** (Par modèle,
  dernier turn) viennent du rapport de l’agent sur son dernier turn : coût
  (une estimation), modèle, tokens et temps d’API. **Current cycle (local)**
  (Cycle en cours, local) additionne les turns Grok de ce relais depuis la
  réinitialisation de la facturation.

Sans chiffre en direct ni turn, la carte indique qu’aucune consommation Grok
n’a été capturée.

<a id="deepseek"></a>

### DeepSeek

<kbd>Ajouté en 0.9.17</kbd> L’onglet **DeepSeek** n’apparaît que si DeepSeek est activé. Sa
carte parle d’argent, pas de limites. Elle montre le solde du compte, lu avec la
clé enregistrée, et ce qu’ont coûté les turns DeepSeek de ce relais, qu’OAR
estime d’après les prix publiés par DeepSeek. Les turns faits ailleurs avec la
même clé ne sont pas comptés. La carte trace une barre de solde, les dépenses
quotidiennes des 7, 30 ou 90 derniers jours selon le sélecteur
[Window](#charts) <kbd>Ajouté en 0.9.28</kbd>, où va l’argent par modèle, et une barre de
budget mensuel quand vous définissez un budget. Elle renvoie à la page de
consommation de DeepSeek et à sa page de recharge. Pour les jours couverts par
un export de consommation que vous importez sur l’onglet des réglages DeepSeek,
elle montre les chiffres propres de DeepSeek au lieu de l’estimation ; voir
[Importer un export de consommation](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#import-usage-export).

Tout ce que montre la carte est expliqué sur
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#usage-card), avec le
[budget mensuel](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#monthly-budget), le
[solde initial](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#starting-balance), et la façon dont
[l’estimation](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#estimate) est faite et ce qu’elle
laisse de côté.

<a id="openai"></a>

### OpenAI avec votre propre clé

OpenAI avec votre propre clé n’a pas d’onglet à lui : OAR ne mesure pas ses
dépenses, et le tableau de bord du fournisseur les montre. <kbd>Ajouté en 0.9.20</kbd> Ses
tokens sont sur l’onglet **Copilot**, sous **Tokens — own OpenAI key**, voir
[Les tokens](#tokens). Depuis un chat OpenAI,
**Check Usage** s’ouvre sur le premier onglet, **Copilot**, et vous pouvez
passer à n’importe quel autre. Les turns OpenAI n’ont pas non plus de ligne de
consommation sous la réponse. Voir [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29).

<a id="openai-images"></a>

### OpenAI images <kbd>Ajouté en 0.9.25</kbd>

Ce que coûtent à ce relais les [turns d’image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-costs),
tels qu’OAR les chiffre, et son [plafond journalier](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap).
La journée est la journée locale du relais.

- **Today** (Aujourd’hui), une barre de la dépense du jour face au plafond,
  turns d’image en cours compris, avec une marque à 80 %. Sans plafond, la carte
  dit `No daily cap is set for OpenAI images on this relay.`
- **This month** (Ce mois-ci) et **Daily cap** (Plafond journalier ; *No cap*
  pour 0).
- **In progress** (En cours), **Estimated** (Estimé) et **Unknown price** (Prix
  inconnu), quand il y en a : les essais en cours, les essais comptés à une
  estimation parce qu’OpenAI n’a rapporté aucune consommation, et les essais
  d’un modèle dont OAR n’a pas le prix.
- **Past the cap today** (Aujourd’hui au-delà du plafond) : *Not allowed*, ou
  *Allowed since 14:05* après que vous avez autorisé les turns d’image au-delà
  du plafond pour aujourd’hui.
- **This chat** (Ce chat), ouverte depuis un chat d’image : ce qu’ont coûté ses
  images.
- À partir de 80 %, un message comme `Today's OpenAI image spend: USD 4.10 of
  5.00.`, et une fois le plafond atteint, ce que cela signifie.

Un badge **Cap reached** (Plafond atteint) ou **Allowed today** (Autorisé
aujourd’hui) figure à côté du titre de la carte. La carte suit chaque turn
d’image quand il se termine, sans actualisation. Son lien **OpenAI usage**
(Utilisation OpenAI) ouvre la page de consommation d’OpenAI, qui a chaque requête
de la clé.

<a id="summary"></a>

### Récapitulatif

| Fournisseur | Origine des chiffres | Configuration supplémentaire |
|---|---|---|
| GitHub Copilot | Quota du compte en direct ; le dernier turn SDK en détail | Une connexion GitHub (`gh`) ou `GH_TOKEN` / `GITHUB_TOKEN` ; un token qui peut lire la facturation, pour les sections de consommation facturée |
| Claude | Le dernier turn Claude ; en direct depuis le compte avec Claude Cloud activé | L’interrupteur Claude Cloud, pour les limites en direct |
| Claude Cloud | Crédit du compte en direct ; coût signalé par Anthropic pour les chats cloud | L’interrupteur Claude Cloud |
| Claude API | Estimation par Claude Code des turns de ce relais sur la clé | La clé d’API ; un plafond mensuel sur l’onglet Claude API, si vous voulez cette barre |
| Cursor | Estimation d’après le décompte propre d’OAR, par rapport à vos allocations ; barres en direct avec un token du tableau de bord | Les allocations des enveloppes, et un token sur les hôtes sans l’app Cursor |
| Grok | Consommation hebdomadaire du forfait en direct quand le compte la signale ; dernier turn ; estimation par rapport à votre budget | La connexion de la CLI Grok, et une allocation mensuelle pour l’estimation |
| DeepSeek | Le solde du compte en direct ; une estimation des dépenses DeepSeek de ce relais d’après les prix de DeepSeek, ou les chiffres propres de DeepSeek pour les jours d’un export de consommation importé | La clé d’API ; un budget mensuel et un solde initial sur l’onglet DeepSeek, si vous voulez ces barres |
| OpenAI (propre clé) | Les tokens seulement, sur l’onglet Copilot | Aucune |

<a id="privacy"></a>

## Ce que la boîte de dialogue montre de vous

La boîte de dialogue peut être à l’écran pendant que vous partagez votre écran ;
voici donc la liste complète de ce qu’elle montre de vous.

> [!WARNING]
> **La carte Claude affiche votre adresse e-mail**
>
> Sous son titre, la carte Claude montre l’adresse e-mail et le forfait de la
> connexion Claude sur la machine du relais, par exemple `you@example.com · max`,
> ou `Not logged in`. Elle apparaît quand la carte Claude est lue ; elle est donc
> à l’écran chaque fois que cet onglet est ouvert. Fermez la boîte de dialogue ou
> passez à un autre onglet avant de partager votre écran.

- **Noms de forfait.** Le badge de chaque carte montre le forfait que signale le
  fournisseur, comme le forfait GitHub Copilot, Claude ou Cursor.
- **Dépenses et consommation.** Montants en dollars, crédits, pourcentages, noms
  de modèles, nombres de tokens, sur Claude Cloud le coût de ce chat, et sur
  DeepSeek le solde du compte. La carte Claude API ne montre aucun solde. Les
  crédits prépayés de Claude sont ceux de l’organisation.
- **Rien d’autre.** Aucune carte ne montre une clé d’API, un token de connexion
  ou un token de session, et aucune carte ne montre un nom de compte GitHub ou
  xAI. Le token du tableau de bord Cursor et la connexion de la CLI Claude
  restent sur le relais.

Chaque chiffre concerne le compte qu’utilise le relais. Les estimations ne
comptent que les turns exécutés sur ce relais ; les barres en direct sont celles
du compte.

<a id="agents"></a>

## Ce que voient les agents

Un agent peut lire les mêmes chiffres avec l’action `usage` de
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#usage), sur son propre
relais ou sur un relais [associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) : par
fournisseur, son statut, le nom du forfait, les jauges (consommé, allocation,
restant, taux d’utilisation, heure de réinitialisation), le message et les notes
de la carte, les lignes des sections repliées, et si une limite d’utilisation
Claude a mis des turns en pause là-bas. Il interroge chaque fournisseur en
direct, ce qui peut prendre quelques secondes.

L’agent reçoit moins que vous. Il ne voit aucun nom de compte, aucune adresse
e-mail et aucun lien ; la ligne du compte Claude ne lui parvient donc jamais, et
dans un texte qui contient une adresse ou une longue chaîne ressemblant à un
token, celle-ci est remplacée par `[address]` ou `[hidden]`. Les fournisseurs
non configurés reviennent avec ce statut. Chaque texte est coupé à
300 caractères, et la réponse contient au plus 12 fournisseurs, 12 jauges par
fournisseur et 8 sections de détail.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/usage/check-usage/">oar.sh/fr/docs/usage/check-usage/</a>. Les modifications faites ici sont écrasées.</sub>
