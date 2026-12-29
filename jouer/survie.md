---
description: Un Minecraft sans modification, un monde principal qui ne s'efface jamais et la Chronique des premiers exploits. Ouverture à venir.
---

# Survie

{% hint style="warning" %}
**La Survie n'est pas encore ouverte.** Cette page décrit ce qui est prêt. Les chiffres peuvent encore changer d'ici l'ouverture, annoncée sur le [Discord](https://discord.gg/theclovergames).
{% endhint %}

Vous jouez à Minecraft tel qu'il est : aucun objet ajouté, aucune recette modifiée, aucune boutique du serveur. Trois choses changent tout de même.

* Le monde principal n'est **jamais réinitialisé**. Ce que vous y bâtissez reste.
* Les autres mondes **repartent à neuf** régulièrement, avec leurs structures et leurs coffres.
* La **Chronique** retient pour toujours le premier joueur à réussir chaque progrès de Minecraft.

## Les mondes

| Monde | À quoi il sert | Combat entre joueurs | À votre mort | Remis à neuf |
| --- | --- | --- | --- | --- |
| **Principal** | S'installer, bâtir, protéger | Désactivé | Vous gardez tout | Jamais |
| **Ressource** | Miner et couper sans abîmer le monde principal | Activé | Vos objets tombent au sol | Tous les 7 jours |
| **Nether** | Forteresses, bastions et quartz | Activé | Vos objets tombent au sol | Tous les 14 jours, et à chaque version de Minecraft |
| **End** | Le dragon, les cités et les élytres | Activé | Vos objets tombent au sol | Tous les 14 jours, et à chaque version de Minecraft |
| **Frontière** | Découvrir les nouveautés d'une version | Activé | Vos objets tombent au sol | À chaque version de Minecraft |

`/survie` ouvre le menu qui mène à chacun d'eux. Il indique aussi le temps restant avant la prochaine remise à neuf, qui a lieu à 5 h du matin, heure de Paris. La veille, un message vous prévient quand vous vous connectez. Un avertissement s'affiche quand vous entrez dans un monde où vous pouvez perdre vos objets.

{% hint style="danger" %}
**Ne laissez rien de précieux hors du monde principal.** Quand un monde repart à neuf, vos constructions et vos coffres y disparaissent, et le staff ne peut pas les restaurer. Si vous y êtes à ce moment-là, vous revenez au spawn avec vos objets.
{% endhint %}

### Les combats

* Pendant vos **3 premières heures de jeu**, aucun joueur ne peut vous blesser. Si vous frappez quelqu'un, vous y renoncez.
* Un coup donné ou reçu vous met en combat pour **15 secondes**. Se déconnecter pendant ce délai vous tue, et le menu refuse de vous faire voyager.

### La nuit

Elle passe dès que **la moitié des joueurs** de votre monde dorment.

## Vos premiers pas

1. Ouvrez `/survie` et choisissez le **monde principal**, ou tapez `/rtp`. Vous arrivez à un endroit tiré au hasard, entre 200 et 3 000 blocs du centre.
2. Vous recevez votre **kit de départ** : outils simples, nourriture, torches, planches et un lit.
3. Trouvez un endroit qui vous plaît et protégez-le avec `/claim`.
4. Enregistrez-le avec `/sethome maison`, puis revenez quand vous voulez avec `/home maison`. Vous avez **30 homes**, quel que soit votre grade.
5. Regardez votre avancement avec `/chronique`.

{% hint style="info" %}
Rien ne vous blesse au spawn, et il a son propre inventaire. Vos objets de Survie sont rangés pendant que vous y êtes, et vous les retrouvez dès que vous retournez jouer.
{% endhint %}

## Protéger un terrain

Un terrain couvre **16 × 16 blocs**, du fond du monde jusqu'au ciel. On en réclame dans le monde principal seulement. Personne d'autre que vous et vos invités ne peut y casser, y poser ni y ouvrir quoi que ce soit, ni toucher à vos animaux, à vos villageois ou à vos porte-armures. Explosions, feu, pistons et liquides venus de l'extérieur sont arrêtés aussi.

Un visiteur peut traverser votre terrain, y manger et s'y défendre contre les monstres.

| Commande | Effet |
| --- | --- |
| `/claim` | Protège le terrain où vous vous trouvez |
| `/claim info` | Indique à qui appartient ce terrain |
| `/claim liste` | Montre où sont vos terrains et qui y est invité |
| `/claim confiance <joueur>` | Invite un joueur sur **tous** vos terrains |
| `/claim retirer <joueur>` | Retire cette invitation |
| `/claim liberer` | Rend le terrain où vous vous trouvez |

Vous commencez avec **25 terrains**. La Chronique peut vous en donner 20 de plus. Un terrain n'expire jamais, même après une longue absence.

## La Chronique

`/chronique` suit vos progrès de Minecraft, plus chaque biome et chaque monstre. Quand une version en ajoute, ils y entrent d'eux-mêmes.

**Les Premiers.** Le premier joueur du serveur à réussir un progrès y inscrit son nom, avec la date et la version de Minecraft. Le serveur entier en est averti, et les derniers inscrits s'affichent sur le Mur des Premiers, à la bibliothèque du spawn. Un seul Premier suffit pour porter le titre **Pionnier**.

**Les titres.** Ils dépendent de la part des progrès que vous avez réussis. Un titre gagné reste acquis.

| Progrès réussis | Titre | Récompense |
| :---: | --- | --- |
| 10 % | Apprenti | 5 terrains de plus |
| 25 % | Arpenteur | 5 terrains de plus |
| 50 % | Aventurier | 5 terrains de plus |
| 75 % | Maître | 5 terrains de plus |
| 100 % | Chroniqueur | Votre nom sur le Mur |

{% hint style="info" %}
Seuls comptent les progrès réussis en jouant, dans un monde de la Survie. Passer par le menu ne donne pas les progrès d'entrée dans le Nether ou dans l'End : il faut franchir un vrai portail.
{% endhint %}

## La Ruée

À chaque nouvelle version de Minecraft, le Nether, l'End et la Frontière repartent à neuf en même temps. Les nouveautés sont là dès le premier jour, et la Chronique ouvre de nouvelles places de Premier. C'est la même ligne de départ pour tous.

## Le comptoir

Le serveur ne vend rien et ne rachète rien : tout s'échange **entre joueurs**, en [pièces](../le-serveur/credits-economie.md), au comptoir du spawn. `/etal comptoir` vous y emmène.

* **Vendre.** Dans un monde de la Survie, tenez l'objet en main et ouvrez le comptoir depuis `/survie`. Vous fixez votre prix, de 100 à 50 000 pièces.
* **Acheter.** Au comptoir, un premier clic choisit l'offre, un second confirme. L'offre montre les enchantements, les effets, l'usure et le contenu d'une boîte de Shulker.
* **Votre étal.** Un par joueur, avec 12 offres au plus. Il vend même quand vous êtes hors ligne, sans loyer ni commission. Après 30 jours d'absence, il ferme et vos invendus vous sont rendus.

{% hint style="info" %}
Un objet acheté au spawn arrive dans votre inventaire de Survie : vous le trouvez en retournant jouer.
{% endhint %}

## Les règles du mode

Le [Règlement](../le-serveur/reglement.md) s'applique en entier. Aucun grade ne donne d'avantage en Survie : ni kit, ni home, ni terrain de plus. Le reste se gagne en jouant.
