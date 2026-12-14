# Chef de groupe

## Identité

- Catégorie : infanterie — Contrôle : [O]
- Rôle : commande un groupe de combat (environ 8 à 10 hommes) ; fait le lien entre contrôle individuel et contrôle du groupe.

## Armement

- Comme le [fusilier](fusilier.md) : HK416F, Glock 17, grenades.

## Équipement

- Radio de groupe (liaison avec la section et les véhicules).
- Jumelles, éventuellement jumelles multifonctions.
- Terminal de partage de situation tactique.

## Besoins logistiques

- Munitions : 5,56×45 mm OTAN, 9×19 mm, Grenades à fragmentation, Grenades fumigènes.
- Vivres : rations de combat, eau potable.
- Énergie : batteries et piles.

## Interactions

- Le joueur donne un ordre au groupe (choisi entier : touche E depuis l'un de ses membres) ; son chef le **décompose** : pour rejoindre un point, les membres se forment autour de lui ; les autres consignes vont telles quelles à chacun ; elles remplacent l'ordre en cours de chacun. Un ordre donné au chef seul ne vaut que pour lui ([D-01](../../../OPEN-PROBLEMS.md#d-01--du-soldat-à-larmée)).
- Faute de types d'unités, le mod `base` met un chef de groupe à la place du commandant d'unité et du chef de corps ; une section est commandée par le chef de son 1er groupe (2026-12-14, [D-01](../../../OPEN-PROBLEMS.md#d-01--du-soldat-à-larmée)).
- S'il est tué, le suivant dans l'ordre de commandement prend le relais. Sa perte fait baisser le moral et la précision du groupe et augmente son usure psychologique, à la mise à jour suivante des jauges (au plus une seconde de jeu plus tard).

## Face aux zombies

- Aucun avantage direct ; son intérêt est l'organisation du groupe et la discipline de tir.

## Décisions

- Le commandement agit sur le moral et la précision du groupe.
- La réactivité aux ordres n'est pas simulée (trop bas niveau).
- La perte du chef est un événement ponctuel : ses effets (moral, précision, usure) sont appliqués à la mise à jour d'une seconde, comme les autres événements. Voir [SYSTEMES.md](../../systemes/SYSTEMES.md#soldats).
- (2026-12-14) Terminal de partage de situation tactique (SCORPION) : **aucun effet en jeu** dans la beta 1 ([UNITS](../UNITS.md#équipements-sans-effet-en-beta-1)).
