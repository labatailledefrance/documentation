# Gares

## Identité

- Type : gares ferroviaires et gares de fret.
- Liste : toutes les gares réelles, tirées des données ; pas de liste écrite à la main.

## Rôle en jeu

- **Trains au départ** : chaque gare a une chance sur cinq d'avoir un train disponible, de fret ou de passagers ([trains](../units/vehicules-lourds/trains.md)).
- Deux gares tenues permettent d'établir une **logistique de gare à gare** : transporter plus facilement de gros volumes (matériel lourd, munitions, matériaux, corps) qu'avec des convois routiers.
- Le **train est une unité simulée** ([fiche](../units/vehicules-lourds/trains.md)), qui fonctionne comme un véhicule : il roule réellement sur les voies, à vitesse réelle ; on le charge, on le décharge, on peut le détruire. Les zombies ne peuvent ni l'arrêter, ni monter dedans.
- **Voies** : elles peuvent être obstruées ou coupées (y compris détruites par le joueur) ; seul le **régiment de chemin de fer** les dégage ou les répare.
- **Traction** : tous les trains sont **électriques**. Un trajet n'est possible que s'il se trouve entièrement dans des régions alimentées par une [CNPE](cnpe.md) ou un [barrage](barrages.md). L'électrification réelle des voies n'est pas prise en compte.

## Prise de contrôle

- Y installer une **garnison de 10 du régiment de chemin de fer** : sans elle, la gare n'est pas utilisable. Ni le génie militaire ni le génie civil ne suffisent (exception à la règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)).

## Données

- Gares et réseau ferré : BD TOPO (tronçons de voie ferrée), OpenStreetMap en complément.

## Décisions

- Les gares permettent une logistique ferroviaire de gare à gare.
- Le train est une unité simulée qui roule sur les voies ; les zombies ne peuvent pas l'arrêter.
- Tous les trains sont électriques ; le trajet entier doit être dans des régions alimentées.
- (abandonnée) Garnison du génie : 10.
- (abandonnée) Le réseau ferré est intact au début de la partie. Voies obstruées ou coupées ensuite : dégagées ou réparées par le génie.
- Le réseau ferré est intact au début de la partie. Seul le **régiment de chemin de fer** répare les voies et rend une gare opérationnelle : garnison de 10, de ses soldats seulement, qui ne comptent comme génie que pour les gares ; il comble les cratères des voies avec ses propres engins (2026-11-29, [G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- Une gare sur cinq, tirée au hasard, a un train disponible au début de la partie.
- (2026-12-25, recommandations adoptées par défaut, révisables) Une gare s'utilise comme un port ([D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)) : à un train **arrêté** dans une gare **tenue**, on monte et on descend, véhicules compris, à un débit propre à la gare, et son fret se charge ou se décharge dans les dépôts de la gare. Une gare trop loin d'une voie où un train roule n'en reçoit pas.
- (2026-12-27, recommandations adoptées par défaut, révisables) Une gare a des **grues** : palettes et conteneurs pleins s'y chargent et s'y déchargent tels quels, comme dans un port de commerce ([D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).

## Questions ouvertes

- Aucune pour l'instant.
