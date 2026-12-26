# Camions logistiques

## Identité

- Catégorie : véhicule léger — Contrôle : [O]
- Rôle : transport de ravitaillement : carburant, munitions, vivres, matériel, troupes.
- Modèles : porteurs polyvalents, camions-citernes, véhicules de transport logistique.

## Versions

- PPLOG (porteur polyvalent logistique) : 8×8 à **bras hydraulique**, qui prend et pose seul un plateau ou un conteneur de 20 pieds ([Soframe](https://www.soframe.com/us/catalogue/pplog-multi-purpose-logistic-carrier/)) ; non blindé ou à cabine blindée.
- PPLD (porteur polyvalent lourd de dépannage) : la dépanneuse du même programme PPT (porteur polyvalent terrestre) ; elle ne porte pas de fret.
- GBC 180 (ancien, en stock) : soldats ou fret.
- TRM 10000 (ancien, en stock) : le gros porteur bâché, pour le vrac et les palettes ; ni soldats dans la benne, ni conteneur.
- Camion-citerne militaire : une cuve sur le châssis du TRM 10000, pour les carburants ou l'eau, et rien d'autre.
- VLTP-NP (pick-up tactique) : fiche propre, [VT4](vt4.md).
- Liste à vérifier et compléter.

## Postes

Chaque occupant est un soldat individuel, commandable une fois descendu (à bord, ni vu ni commandable : [SYSTEMES](../../systemes/SYSTEMES.md#véhicules)).

- Conducteur.
- Chef de bord / convoyeur.
- Passagers : selon la version (benne de transport de troupes).

## Ordres possibles

- **Charger en A, décharger en B** : ressource et quantité, ou « plein » ; A est un dépôt ; B un dépôt, un point ou une unité, ou rien : il garde tout à bord ; un seul ordre ([D-05](../../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)).
- **Tenir ce groupe ravitaillé** (ordre permanent) : suivre le groupe à distance, s'arrêter près de lui quand il en a besoin, retourner au dépôt une fois vide ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- **Approvisionner les chantiers de cette zone** (ordre permanent, 2026-12-13 ; clic droit sur un chantier) : charger ce qui manque aux chantiers de la zone (60 m autour du point, comme Bâtir) au dépôt le plus proche qui l'a, le livrer dans la zone, et recommencer ; l'ordre **prend fin** quand plus aucun chantier n'y attend de matériaux, et le camion tient sur place ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée), [CONSTRUCTIONS.md](../../constructions/CONSTRUCTIONS.md#décisions)).
- **Vider les corps de ce secteur vers ce site** (ordre permanent, [A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- **Affecté à un incinérateur ou à une fosse commune** (2026-12-12, clic droit dessus, avec les équipes sanitaires) : les [équipes sanitaires](../soutien/equipes-sanitaires.md) affectées au même endroit le chargent d'un maximum de corps, puis il les y ramène ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).

## Armement

- Version protégée : tourelleau ou support de mitrailleuse (7,62×51 mm OTAN ou 12,7×99 mm).

## Équipement

- PPLOG : bras hydraulique pour les conteneurs de 20 pieds. Autres versions : hayon, citerne.
- Radio.

## Besoins logistiques

- Carburant : F-34 (gazole routier en dépannage) — consommation : moyenne.
- Munitions : 7,62×51 mm OTAN ou 12,7×99 mm (version protégée).
- Maintenance : pièces détachées, pneus.
- Vivres de l'équipage.

## Mobilité

- Routier et tout-terrain moyen.
- Transportable par : A400M (certaines versions), EDA-R, EDA-S, CTM ([engins de débarquement](../naval/engins-de-debarquement.md)).
- Classe d'itinéraire : camion ([classes d'itinéraire](../UNITS.md#classes-ditinéraire)).

## Interactions

- **Dépôt mobile** : arrêté près d'une unité, le camion la ravitaille seul, dans un rayon court (munitions jusqu'à la dotation, carburant) ; à l'arrêt, il fournit aussi les matériaux d'un chantier à moins de 300 m, même hors de ce rayon (2026-12-11, 300 m le 2026-12-13, [CONSTRUCTIONS.md](../../constructions/CONSTRUCTIONS.md)) ; seuls les véhicules qui ont une charge utile au catalogue, dont le GBC 180, emportent du fret (beta 1, D-05).
- **Conteneurs** (2026-12-22) : le PPLOG porte un conteneur plein, qu'il prend et pose entier, bien plus vite que son contenu en vrac ; les autres camions n'en portent pas. Règles : [D-05](../../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison).
- Ravitaille : toutes les unités terrestres.
- Les convois doivent être escortés.

## Face aux zombies

- Cible vulnérable et prioritaire : un convoi perdu affame tout un front.

## Décisions

- **Ordres permanents** : un camion peut recevoir un ordre durable (« tenir ce groupe ravitaillé », « approvisionner les chantiers de cette zone », « vider les corps de ce secteur vers ce site ») et enchaîner seul trajets et chargements (P-24, révisable). Voir [SYSTEMES.md](../../systemes/SYSTEMES.md).
- (2026-12-26, recommandation adoptée par défaut, révisable) Le peloton de transport mêle les quatre : GBC 180, PPLOG, un TRM 10000 et un camion-citerne ; chaque régiment de combat en a un. Le camion-citerne fait le plein des véhicules près desquels il s'arrête, sans ordre, comme tout dépôt mobile.
- La cargaison est gérée au détail : chaque objet est visible, avec une masse et un volume. Palettes et conteneurs peuvent être inspectés (en beta 1, 2026-12-22 ; aussi une charge utile limitée en masse et en volume, une citerne à part pour les liquides, et le camion arrêté près d'une unité la ravitaille seul). Voir [SYSTEMES.md](../../systemes/SYSTEMES.md#cargaison-et-logistique).
