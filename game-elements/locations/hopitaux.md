# Hôpitaux

## Identité

- Type : hôpitaux civils et militaires (hôpitaux d'instruction des armées) de métropole et d'outre-mer.
- Liste : **tirée des données** (BD TOPO), sans liste écrite à la main.

## Rôle en jeu

- Un hôpital repris joue le rôle d'un [hôpital de campagne](../units/soutien/hopital-de-campagne.md) de grande capacité : il **opère les blessés graves** de la chaîne sanitaire ([A-18](../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- Il est fixe : contrairement à l'hôpital de campagne, il ne s'avance pas vers le front ; il vaut par sa capacité, l'hôpital de campagne par sa distance.
- Il consomme de l'**Électricité**, de l'**Eau potable**, des **Médicaments**, du **Matériel médical** et du **Sang et produits sanguins**, et il lui faut du **personnel de santé** : infirmiers militaires, ou colons dont c'est le métier ([RESOURCES.md](../resources/RESOURCES.md#main-dœuvre)).
- Il garde une **partie de ses stocks** de médicaments et de matériel médical, à reprendre.
- Dans une région éteinte, il peut tourner sur **groupes électrogènes**, alimentés en **Gazole routier**, comme le [CTM de Rosnay](ctm-rosnay.md).

## Prise de contrôle

- Y installer une **garnison du génie** de 10, civil ou militaire (règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)), plus le personnel de santé pour opérer.

## Données

- BD TOPO (bâtiments et zones d'activité de nature hospitalière ; classes exactes à vérifier), OpenStreetMap en complément (`amenity=hospital`).
- Catégorie dense : seuls les grands hôpitaux sont affichés quand on dézoome ([C-02](../../OPEN-PROBLEMS.md#c-02--niveaux-de-vue)).

## Décisions

- Tous les hôpitaux des données ; un hôpital repris opère les blessés graves, avec électricité, eau potable, médicaments, matériel médical, sang et personnel de santé.
- Garnison du génie : 10.
- Stock partiel de médicaments et de matériel médical au début (2026-11-27, recommandation adoptée par défaut, révisable).
- Le personnel de santé est une compétence de militaires ou de colons, pas une ressource à part (2026-11-27, recommandation adoptée par défaut, révisable).
- Groupes électrogènes possibles dans une région éteinte (2026-11-27, recommandation adoptée par défaut, révisable).

- Le **personnel** fait la capacité : un hôpital tenu n'ouvre que les lits dont ses infirmiers présents peuvent s'occuper, jusqu'à la limite du catalogue. Les hôpitaux d'outre-mer ont le leur (2026-12-25, recommandations adoptées par défaut, révisables). Les **colons soignants** des environs y travaillent d'eux-mêmes et comptent comme des infirmiers (2026-12-26, recommandations adoptées par défaut, révisables, [A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- **Eau et sang** : chaque opération en consomme. L'eau vient du robinet si l'usine d'eau dessert la commune, du dépôt sinon (2026-12-25, recommandations adoptées par défaut, révisables, [A-18](../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- **Courant** (2026-12-25, recommandation adoptée par défaut, révisable) : sans l'électricité de sa région ni gazole pour ses groupes, un hôpital n'opère plus, même tenu ([G-04](../../OPEN-PROBLEMS.md#g-04--énergie)).

## Questions ouvertes

- Aucune pour l'instant.
