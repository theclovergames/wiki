---
description: "Combat libre et persistant : kits, safezone, primes, contrats et saisons."
---

# PvPSoup

**PvPSoup** est un mode combat libre pour tous, persistant : pas de partie à rejoindre, pas de file d'attente. Vous entrez dans la warzone, vous vous battez, vous montez en niveau et vous débloquez des kits.

Le combat utilise le profil **1.8** : enchaînements, timing de frappe et gestion des soupes.

{% hint style="info" %}
**Pour y accéder :** depuis le lobby, **clic droit sur la boussole** de votre barre, puis PvPSoup dans le sélecteur de serveurs. Les commandes `/pvpsoup` ci-dessous ne fonctionnent qu'une fois sur le mode.
{% endhint %}

## 🧭 Votre barre au spawn

| Emplacement | Objet | Ce qu'il ouvre |
| :---------: | ----- | -------------- |
| 1 | **Choisir un kit** | Le menu des kits |
| 2 | **Mon profil** | Vos statistiques et votre niveau PvPSoup |
| 3 | **Classements** | Le top 10 du mode |
| 4 | **PvPSoup** | Le menu principal : saison, passe et règles |
| 5 | **Votre gadget** | Celui que vous avez équipé avec `/gadget`. Un clic droit le lance |
| 7 | **Lobby principal** | Le retour au lobby, après un second clic pour confirmer |
| 8 | **Boutique** | La boutique du réseau |
| 9 | **Serveurs** | Les autres modes de jeu |

Elle laisse la place à votre kit dès que vous l'équipez, et revient à chaque retour au spawn.

Dans le spawn, le **puits** central mène à la warzone. Les panneaux **Kits** et **Mon profil** encadrent le puits, le podium et les classements sont au fond, les règles à droite de votre arrivée.

## 🗺️ Les deux zones

| Zone         | Ce qui s'y passe                                             |
| ------------ | ------------------------------------------------------------ |
| **Safezone** | Aucun combat possible. Vous choisissez et équipez votre kit, et vos cosmétiques fonctionnent. |
| **Warzone**  | Tout le reste du monde. Combat libre, sans cosmétiques. |

Pour passer en warzone, il faut **avoir équipé un kit**, puis sauter dans le puits. Si vous sautez sans kit, vous revenez au spawn et le menu des kits s'ouvre.

### Le tag de combat

Infliger ou recevoir des dégâts vous place **en combat pendant 10 secondes**.

Pendant ce tag, vous ne pouvez ni rentrer en safezone, ni quitter le monde. Une fois expiré, utilisez `/pvpsoup spawn`, qui canalise le retour pendant **5 secondes**.

{% hint style="danger" %}
**Se déconnecter pendant le tag compte comme une mort**, et l'élimination est attribuée à votre dernier attaquant. Le _combat log_ ne sauve rien.
{% endhint %}

La canalisation de `/pvpsoup spawn` est annulée par un mouvement, des dégâts, une téléportation ou un portail.

## 🎒 Les kits

Huit kits, débloqués par votre **niveau PvPSoup**. **Aucun n'est plus fort qu'un autre** : ils se jouent différemment, c'est tout. Et aucun ne s'achète.

{% hint style="warning" %}
**Ce n'est pas votre niveau réseau qui compte ici.** PvPSoup possède sa **propre progression**, alimentée uniquement par ce que vous gagnez dans ce mode. Un joueur avec beaucoup de temps de jeu ailleurs sur le réseau arrive donc en warzone avec les mêmes kits que tout le monde.

La contrepartie est agréable : cette progression monte **plus vite** que le niveau réseau, puisqu'elle est plus courte.
{% endhint %}

| Kit            | Niveau PvPSoup requis |
| -------------- | :-----------: |
| **Soldat**     |       0       |
| **Archer**     |       0       |
| **Éclaireur**  |       5       |
| **Pêcheur**    |       10      |
| **Gardien**    |       20      |
| **Alchimiste** |       30      |
| **Berserker**  |       40      |
| **Ombre**      |       50      |

{% hint style="success" %}
Aucun kit ne se vend et aucun grade n'en débloque. Le seul moyen d'y accéder est de jouer.
{% endhint %}

### Choisir et arranger son kit

Le **coffre au premier emplacement** de votre barre, le panneau **Kits** du spawn et `/pvpsoup kits` ouvrent le même menu.

| Action           | Effet                          |
| ---------------- | ------------------------------ |
| **Clic gauche**  | Équipe le kit                  |
| **Clic droit**   | Affiche son contenu            |
| **Shift + clic** | Ouvre l'éditeur de disposition |

Dans l'éditeur, deux clics **permutent** deux emplacements. Vous ne pouvez rien ajouter, retirer ni changer en quantité : seul l'ordre de vos objets vous appartient.

Votre disposition est liée à la version du kit. Si le kit est mis à jour, l'ancienne disposition est simplement ignorée.

## ⚔️ Combat

### Les soupes

Un **clic droit sur une soupe soigne immédiatement 7 points de vie** (3,5 cœurs), même en plein saut. La soupe disparaît entièrement : aucun bol ne reste pour encombrer votre inventaire.

{% hint style="success" %}
**Votre faim ne descend jamais** dans le monde PvPSoup. La soupe soigne, elle ne nourrit pas : vous n'avez donc aucune raison de quitter un combat pour aller manger.
{% endhint %}

### Objets de kit

Les objets fournis par votre kit sont **indroppables**, impossibles à ramasser par un autre joueur et sans durabilité. Les objets ordinaires, eux, restent manipulables normalement.

Sont bloqués pour les joueurs : les conteneurs, le craft, la réparation et la destruction de la carte.

### Gains

| Action          | Gain                                                                        |
| --------------- | --------------------------------------------------------------------------- |
| **Élimination** | 15 XP + 40 pièces + remplissage de 5 emplacements vides avec des soupes     |
| **Assistance**  | 5 XP + 10 pièces : nécessite au moins 4 points de dégâts dans les 10 dernières secondes |

Les pièces des éliminations et des assistances sont plafonnées à **3 000 par jour**. Voir [Crédits et pièces](../le-serveur/credits-economie.md#gagner-des-pieces).

{% hint style="info" %}
**Anti-farm** : éliminer le même joueur ne rapporte plus rien pendant **300 secondes**. L'XP de kill, les pièces, le remplissage en soupes et l'XP d'assistance sont coupés. Se tuer en boucle entre amis ne fonctionne pas.
{% endhint %}

### Les primes

À partir de **5 éliminations d'affilée**, une prime est placée sur votre tête.

Sa valeur : `20 + 5 × (série − 5)` XP, **plafonnée à 75 XP**. Elle revient au joueur qui met fin à votre série.

{% hint style="warning" %}
**La prime échappe à l'anti-farm.** Elle est toujours versée à celui qui vous arrête, même s'il vous a déjà tué récemment. En revanche, pour qu'une nouvelle prime se forme sur votre tête, il vous faut rebâtir **cinq éliminations valides** : une prime ne peut donc pas se farmer à deux.
{% endhint %}

## 📋 Contrats

Les contrats font désormais partie du [passe de saison](../le-serveur/passe-de-saison.md) : ce sont des quêtes PvPSoup (éliminations, assistances, soupes, primes) qui rapportent de l'**XP de passe**, et non plus des pièces. Chaque joueur reçoit ses propres quêtes, tirées parmi celles de tout le réseau : une quête PvPSoup n'est donc pas garantie chaque jour.

`/pvpsoup contracts` ouvre le passe.

{% hint style="info" %}
Il n'existe **aucune monnaie propre à PvPSoup**. Tout passe par les pièces du réseau.
{% endhint %}

## 🎉 Événements automatiques

Trois événements tournent d'eux-mêmes, sans annonce préalable :

| Événement               | Effet                                            |
| ----------------------- | ------------------------------------------------ |
| **Carnage**             | Double l'XP des éliminations et des assistances  |
| **Ruée sur les primes** | Double l'XP versée par une prime                 |
| **Tempête de soupes**   | Ajoute 5 soupes au remplissage d'une élimination |

L'événement en cours s'affiche dans une **barre en haut de l'écran**, dont la jauge se vide au fil du temps : rouge pour Carnage, jaune pour Ruée sur les primes, verte pour Tempête de soupes. Elle apparaît quand vous entrez dans le monde pendant un événement et disparaît quand vous en sortez. Le chat annonce aussi le lancement et la fin.

## 🗓️ Saisons

Une saison dure **30 jours**. Consultez `/pvpsoup season` pour voir la saison en cours, sa date de fin et votre position.

Chaque saison a son propre classement de kills. Vos statistiques all-time ne sont **jamais** remises à zéro par un changement de saison.

À la clôture, les **10 premiers** reçoivent des pièces : 10 000 pour le premier, 5 000 pour le deuxième, 2 500 pour le troisième et 500 de la 4ᵉ à la 10ᵉ place.

| Commande                | Effet                                                                |
| ----------------------- | -------------------------------------------------------------------- |
| `/pvpsoup season`       | Période en cours, top 10, vos statistiques et vos pièces en attente |
| `/pvpsoup season claim` | Réclame vos pièces de fin de saison                                 |

{% hint style="info" %}
Les pièces de saison ne sont jamais versées deux fois, même si le serveur redémarre au mauvais moment.
{% endhint %}

## 🏆 Classements

Trois statues forment le **podium** du top kills all-time, avec les éliminations et la meilleure série de chaque joueur.

Un clic sur une statue ouvre le top 10, avec cinq onglets : **Kills**, **K/D**, **Assists**, **Meilleure série** et **Primes**.

Trois tableaux complètent le podium : **Top Kills** et **Top Morts** sur le mur du fond, **Top Temps de jeu** à gauche de votre arrivée. Le deuxième se lit avec humour, le dernier récompense la simple présence. Votre propre score figure sous chacun. Les classements se rafraîchissent toutes les cinq minutes.

## ⌨️ Commandes

| Commande                         | Effet                                          |
| -------------------------------- | ---------------------------------------------- |
| `/pvpsoup`                       | Menu principal                                 |
| `/pvpsoup kits`                  | Menu des kits                                  |
| `/pvpsoup spawn`                 | Retour à la safezone (5 s de canalisation)     |
| `/pvpsoup stats [joueur]`        | Vos statistiques, ou celles d'un autre joueur  |
| `/pvpsoup top [métrique] [page]` | Classements                                    |
| `/pvpsoup contracts`             | Ouvre le passe de saison et ses quêtes         |
| `/pvpsoup season [claim]`        | Saison en cours et réclamation des récompenses |

## 💡 Bon à savoir

* `/home`, `/warp`, `/tpa`, `/ec`, `/craft`, `/anvil` et `/near` sont désactivés sur ce mode : rien ne vous dépose en pleine arène et rien ne sort de votre kit.
* **Les groupes ne protègent pas** : ici c'est chacun pour soi, et deux membres d'un même groupe peuvent parfaitement se combattre.
* La zone affichée sur votre tableau latéral reflète toujours votre position réelle, ni une téléportation ni une permission ne peut la désynchroniser.
* **Le vide ne pardonne pas en warzone.** Le filet de sécurité qui rattrape les chutes ailleurs sur le réseau est désactivé pendant un combat : tomber vous tue, sinon la chute serait une échappatoire gratuite. Une chute depuis la safezone, elle, vous rattrape toujours.
* Plusieurs safezones peuvent coexister sur la carte, et le spawn peut se trouver dans n'importe laquelle.
