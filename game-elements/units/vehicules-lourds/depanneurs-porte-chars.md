# Dépanneurs et porte-chars

## Identité

- Catégorie : véhicule lourd — Contrôle : [O]
- Rôle : récupération des véhicules immobilisés, transport des engins lourds sur longue distance.
- Modèles : dépanneur de char Leclerc (DCL), dépanneurs à roues, tracteurs porte-chars.

## Versions

- Dépanneur de char Leclerc (DCL).
- Dépanneurs à roues.
- Tracteurs porte-chars.
- Liste à recenser.

## Postes

Chaque occupant est un soldat individuel, commandable une fois descendu (à bord, ni vu ni commandable : [SYSTEMES](../../systemes/SYSTEMES.md#véhicules)).

- Pilote / conducteur.
- Chef d'engin.
- Mécaniciens.

## Ordres possibles

- **Dépanner** : aller chercher un véhicule arrêté, endommagé ou à sec, et le remorquer jusqu'à l'atelier de maintenance, ou la base militaire tenue, le plus proche (clic droit sur lui).
- **Charger sur le porte-char** : prendre un char ou un blindé, en état ou en panne (clic droit sur lui). En panne, le porte-char l'emmène de lui-même à l'atelier ou à la base militaire tenue ; en état, il attend qu'on lui dise où aller.
- **Dételer**, ou **décharger** : laisser là le véhicule remorqué ou porté.

## Armement

- Mitrailleuse d'autodéfense (selon le modèle).

## Équipement

- Grue, treuil, outillage de dépannage.
- Plateau porte-char.

## Besoins logistiques

- Carburant : F-34 (gazole routier en dépannage) — consommation : élevée.
- Maintenance : pièces détachées ; transporte aussi des pièces détachées pour les autres véhicules.
- Vivres de l'équipage.

## Mobilité

- Chenillé (DCL) ou à roues (porte-chars, routier).
- Classe d'itinéraire : porte-char chargé quand il transporte un véhicule, camion à vide ; chenillé lourd pour le DCL ([classes d'itinéraire](../UNITS.md#classes-ditinéraire)).

## Interactions

- Dépanne : chars, engins du génie, tous véhicules lourds. Le DCL remorque tout ; un dépanneur à roues, tout sauf les chenillés lourds.
- Le porte-char prend les chars et les blindés, pas les camions ni les véhicules légers.
- Dégage les épaves d'une route et en fait des barricades : il compte pour autant de bâtisseurs, comme un engin du génie ([CONSTRUCTIONS](../../constructions/CONSTRUCTIONS.md#franchissement-et-circulation)). Une épave ne se répare pas.
- Économise le carburant et l'usure des chenilles sur les longs trajets.

## Face aux zombies

- Aucun rôle de combat ; un char récupéré vaut mieux qu'un char abandonné.

## Décisions

- Les réparations se font en atelier ou dans une base militaire reprise, pas sur place : les dépanneurs ramènent les véhicules. Voir l'atelier de maintenance dans [CONSTRUCTIONS.md](../../constructions/CONSTRUCTIONS.md).
- (2026-12-24, recommandation adoptée par défaut, révisable) En beta 1 : le **DCL** et le **dépanneur à roues**, quelques-uns par régiment du matériel ; un ordre de remorquage, sans treuil ni grue. Règles dans [SYSTEMES](../../systemes/SYSTEMES.md#véhicules). Les porte-chars : décision suivante.
- (2026-12-27, recommandation adoptée par défaut, révisable) **Leur grue sert aux chantiers** : le DCL et le dépanneur à roues dressent les murs Bremer et posent les conteneurs, qui ne se bâtissent pas sans grue ([CONSTRUCTIONS.md](../../constructions/CONSTRUCTIONS.md#décisions)).
- (2026-12-26, recommandations adoptées par défaut, révisables) **Porte-char** : le véhicule monte par l'arrière, au pas, et le porte-char attend qu'il soit sur le plateau ou qu'il en soit descendu. Porté, il ne consomme rien et n'use pas ses chenilles ; un ordre reçu en route l'attend au sol ; sans ordre, il tient là où on l'a posé. En charge, l'ensemble ne prend que les routes revêtues et les ponts les plus solides : l'itinéraire peut être bien plus long que celui du char. Un escadron de porte-chars dans deux des régiments de transport.
