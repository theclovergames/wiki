---
description: >-
  Le passe de saison de Clover Games : quêtes du jour et de la semaine, XP de
  passe et paliers de récompenses gratuits ou premium.
---

# Passe de saison

Le **passe de saison** remplace les anciens défis quotidiens et hebdomadaires. Vous accomplissez des **quêtes**, elles rapportent de l'**XP de passe**, et cette XP débloque des **paliers** de récompenses.

`/passe` ouvre le passe, sur n'importe quel serveur du réseau. Les anciennes commandes `/defis` et `/challenges` y mènent aussi, comme `/bp`, et la carte du passe de votre menu Profil.

## 🗓️ La saison 1

| Élément        | Valeur                                                        |
| -------------- | ------------------------------------------------------------- |
| Nom            | **Premières pousses**                                         |
| Dates          | Du lundi 2 novembre au lundi 28 décembre 2026, minuit (heure de Paris) |
| Paliers        | **50**, de 1 500 XP de passe chacun                           |
| Réclamations   | Ouvertes jusqu'au 4 janvier 2027                              |

L'XP de passe ne se gagne que pendant la saison. Une fois la saison terminée, vous avez encore **sept jours** pour réclamer les paliers atteints et acheter le premium.

## 📋 Les quêtes

Chaque joueur reçoit **ses propres quêtes**, tirées pour lui :

| Source                      | Nombre          | XP de passe     |
| --------------------------- | --------------- | --------------: |
| **Quêtes du jour**          | 3 par jour      | 300 chacune     |
| **Quêtes de la semaine**    | 4 par semaine   | 1 000 chacune   |
| **Temps de jeu actif**      | —               | 50 par heure    |

La moitié de vos quêtes se fait **partout** : voter, jouer, gagner de l'XP. Les autres viennent chacune d'un mode différent, BedWars, PvPSoup, SkyPvP ou autre. Les quêtes du jour changent chaque jour à minuit, celles de la semaine chaque lundi, à l'heure de Paris.

Une quête terminée verse son XP **automatiquement**, sans rien réclamer. Le temps AFK ne rapporte pas d'XP de passe.

{% hint style="info" %}
En réalisant toutes vos quêtes, vous gagnez environ **10 800 XP de passe par semaine**. Un joueur régulier atteint 35 à 40 paliers sur la saison, un joueur assidu les 50.
{% endhint %}

Les **contrats** de PvPSoup et de SkyPvP font désormais partie du passe : `/pvpsoup contracts` et `/skypvp contracts` ouvrent `/passe`.

## 🎁 Les récompenses

Chaque palier porte **deux récompenses** : une sur la piste gratuite, une sur la piste premium.

| Piste        | Prix                          | Contenu de la saison 1                                                                                  |
| ------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Gratuite** | Ouverte à tous | 30 000 pièces et 12 clés de vote |
| **Premium** | 499 crédits ou 49 900 pièces | 50 cosmétiques fixes, dont la Couronne d’or au palier 50 |

{% hint style="success" %}
**Le premium est rétroactif.** Si vous l'achetez en cours de saison, les récompenses premium des paliers déjà atteints deviennent réclamables aussitôt : rien n'est perdu à attendre.
{% endhint %}

{% hint style="info" %}
La piste premium ne donne ni clé, ni monnaie, ni booster. L’achat ne rapporte aucune XP. La quête « Une heure ensemble » demande une heure de jeu actif dans la semaine.
{% endhint %}

Le premium s'achète dans `/shop`, rayon **Grades**, ou depuis la carte **Piste premium** du passe. Il vaut pour une saison. Voir [Crédits et pièces](credits-economie.md).

### Les 50 cosmétiques de la saison 1

Consultez votre collection avant de payer. Un cosmétique déjà obtenu ne se cumule pas. Les paliers déjà réclamés gardent leur statut.

| Palier | Objet | Palier | Objet |
| ---: | --- | ---: | --- |
| 1 | Chapeau de paille | 26 | Costume Éclair |
| 2 | Casquette à hélice | 27 | Robe de mage |
| 3 | Couronne de fleurs | 28 | Combinaison d'astronaute |
| 4 | Casque audio | 29 | Haut-de-forme |
| 5 | Casque viking | 30 | Armure infernale |
| 6 | Chapeau de sorcier | 31 | Petit nuage |
| 7 | Casque militaire | 32 | Flocons tourbillonnants |
| 8 | Casserole | 33 | Orbites arcanes |
| 9 | Notes de musique | 34 | Feu d'artifice |
| 10 | Tête de poulet | 35 | Aurore boréale |
| 11 | Bonnet d'aviateur | 36 | Empreintes |
| 12 | Casque de moto | 37 | Sentier fleuri |
| 13 | Casque de plongée | 38 | Pétales de cerisier |
| 14 | Sac d'aventurier | 39 | Cercle runique |
| 15 | Carquois | 40 | Éclair au sol |
| 16 | Épées croisées | 41 | Ruban arc-en-ciel |
| 17 | Bouclier du gardien | 42 | Pistolet à peinture |
| 18 | Guitare électrique | 43 | Lanterne céleste |
| 19 | Double hélice | 44 | Jetpack |
| 20 | Ailes de dragon | 45 | Totem festif |
| 21 | Ailes séraphiques | 46 | Juke-box |
| 22 | Costume de grenouille | 47 | Boule disco |
| 23 | Tenue de pirate | 48 | Pluie de météores |
| 24 | Fanfare | 49 | Armure de chevalier |
| 25 | Tenue de ninja | 50 | Couronne d'or |

### Réclamer un palier

Un clic sur un palier atteint le réclame. Une récompense ne peut jamais être réclamée deux fois, même depuis deux serveurs à la fois.

Si une récompense ne peut pas être livrée sur le serveur où vous êtes, le passe vous invite à la réclamer depuis le lobby : rien n'est consommé.

## ⌨️ Commandes

| Commande                                    | Alias                              | Effet                                            |
| ------------------------------------------- | ---------------------------------- | ------------------------------------------------ |
| `/passe`                                    | `/defis`, `/challenges`, `/bp`, `/battlepass` | Ouvre le passe : paliers et quêtes      |
| `/passe reclamer <palier> [gratuit\|premium]` |                                  | Réclame un palier atteint                        |
