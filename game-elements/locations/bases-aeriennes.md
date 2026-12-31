# Bases aériennes et aéroports

## Identité

- Type : bases aériennes de l'armée de l'Air et de l'Espace, bases d'aéronautique navale et **aéroports civils** (Roissy, Orly, Lyon…), qui comptent comme des bases.
- Bases militaires avec piste en service (liste de Wikipédia datée de 2022, vérifiée le 2026-11-27 ; aucune fermeture annoncée d'ici 2030). Les bases sans activité aérienne (BA 110 Creil depuis 2016, BA 101 Toulouse, BA 921 Taverny, BA 928 Brest-Loperhet, BA 942 Lyon-Mont Verdun, écoles sans piste) relèvent des [bases militaires](bases-militaires.md) :

| Base | Commune (département) |
|---|---|
| BA 105 | Évreux (Eure) |
| BA 106 | Mérignac (Gironde) |
| BA 107 | Villacoublay (Yvelines) |
| BA 113 | Saint-Dizier (Haute-Marne) |
| BA 115 | Orange (Vaucluse) |
| BA 116 | Luxeuil (Haute-Saône) |
| BA 118 | Mont-de-Marsan (Landes) |
| BA 120 | Cazaux (Gironde) |
| BA 123 | Orléans-Bricy (Loiret) |
| BA 125 | Istres (Bouches-du-Rhône) |
| BA 126 | Solenzara, Ventiseri (Haute-Corse) |
| BA 133 | Nancy-Ochey (Meurthe-et-Moselle) |
| BA 701 | Salon-de-Provence (Bouches-du-Rhône) |
| BA 702 | Avord (Cher) |
| BA 709 | Cognac (Charente) |
| BAN | Landivisiau (Finistère) |
| BAN | Lann-Bihoué (Morbihan) |
| BAN | Hyères (Var) |
| BAN | Lanvéoc-Poulmic (Finistère) |
| BA 273 | Romorantin-Pruniers (Loir-et-Cher) : piste en herbe, 950 m ([SIA](https://www.sia.aviation-civile.gouv.fr/dvd/eAIP_16_MAY_2024/Atlas-VAC/PDF_AIPparSSection/VAC/AD/AD-2.LFYR.pdf)) |
| BA 278 | Ambérieu-en-Bugey (Ain) |
| BA 705 | Tours (Indre-et-Loire) |
| BA 722 | Saintes-Thénac (Charente-Maritime) : pistes en herbe, 900 m, d'après la carte la plus récente ; une piste revêtue, réservée aux militaires, selon d'autres (à vérifier) |
| ALAT | Phalsbourg (Moselle) |
| ALAT | Étain (Meuse) |
| ALAT | Pau-Uzein (Pyrénées-Atlantiques) |
| ALAT (école) | Le Cannet-des-Maures (Var) et Dax (Landes) |
| BA 181 | La Réunion (aéroport Roland-Garros) : un A400M et un NH90 au départ (2026-12-04, [G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)) |
| BA 367 | Cayenne-Rochambeau (Guyane) |

- Aéroports civils : tous ceux des données, sans liste écrite à la main.
- **Aérodromes secondaires** (aéroclubs, pistes en herbe) : tous ceux des données ; ils comptent comme des pistes, limitées par leur longueur et leur revêtement.
- Les bases et aéroports d'outre-mer sont en tiles sûres dès le début, comme l'aérodrome de la [FOB Ouessant](fob-ouessant.md).

## Rôle en jeu

- On peut y **transférer des aéronefs** et y établir une **logistique aérienne** (ravitaillement, [entretien](../systemes/SYSTEMES.md#véhicules), transport de fret).
- La **longueur de piste** est déterminante : les gros avions ne se posent pas partout. L'[A400M](../units/aerien/a400m.md) et le [C-130](../units/aerien/c130.md) acceptent des pistes courtes et sommaires ; le [Rafale](../units/aerien/rafale.md) exige une piste en dur (base aérienne, aéroport ; la piste d'Ouessant lui suffit dans le jeu, simplification gardée le 2026-12-27).
- Les aéroports civils ont de longues pistes et des stocks de **Jet A-1**.
- Un avion stationne sur un **emplacement** rattaché à une piste ; une piste sans emplacement libre ne reçoit plus d'avion sans être bloquée ([décisions](#décisions)). Là où il n'y en a pas, le joueur en [construit](../constructions/CONSTRUCTIONS.md#logistique-et-soutien).

## Prise de contrôle

- Y installer une **garnison du génie** de 100, civil ou militaire : sans elle, la base n'est pas utilisable (règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)).

## Données

- Longueur et revêtement des pistes : tirés des données (BD TOPO, OpenStreetMap en complément ; à vérifier).
- La BD TOPO ne distingue pas les pistes des voies de circulation et des aires de stationnement, et ne connaît aucun emplacement : tous les emplacements viennent du scénario ou du joueur ([B-07](../../OPEN-PROBLEMS.md#b-07--pistes-voies-de-circulation-et-emplacements-des-aérodromes)).

## Décisions

- Les bases aériennes permettent de stationner des aéronefs et d'établir une logistique aérienne.
- Chaque avion a une longueur de piste minimale ; il ne peut se poser que sur une piste assez longue. Dans la beta 1 (2026-12-01) : les **pistes en dur** de la BD TOPO, au moins aussi longues que le roulage de l'avion plus une marge ; il décolle et atterrit **face au vent** réel. Les hélicoptères se posent sans piste, sur toute zone dégagée assez large pour leur rotor ([NH90](../units/aerien/nh90-caiman.md#décisions)).
- Les aéroports civils comptent comme des bases aériennes, mais n'ont pas les mêmes stocks (2026-12-26, recommandation adoptée par défaut, révisable) : du **Jet A-1** aux aéroports, les carburants et les munitions militaires aux bases. La carte les nomme chacun par leur type.
- Garnison du génie : 100. Une piste sommaire construite par le joueur n'en exige aucune ; elle ouvre la même logistique aérienne, limitée aux avions adaptés (A400M, C-130).
- **Piste sommaire** (2026-12-25, recommandations adoptées par défaut, révisables) : ses tronçons bâtis en ligne font une piste comme une autre (longueur, face au vent, un avion au sol et un en approche à la fois, cratères). Seuls s'y posent les avions faits pour, avec un **emplacement gros porteur** libre à portée. Un tronçon perdu au milieu en fait deux pistes, un tronçon ajouté en réunit deux ; un avion garé suit la sienne ([construction](../constructions/CONSTRUCTIONS.md#décisions)).
- Pas d'électricité nécessaire. Un cratère raccourcit une piste à son plus long tronçon intact, et la coupe s'il en reste trop peu, jusqu'à son comblement par le génie (2026-12-25, [B-05](../../OPEN-PROBLEMS.md#b-05--destructions-et-modifications-du-terrain), [B-07](../../OPEN-PROBLEMS.md#b-07--pistes-voies-de-circulation-et-emplacements-des-aérodromes)) ; la piste a aussi une barre de vie, entamée par la surpression des explosions contre les seuils de son type, pertes cumulées (2026-12-19, [B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments) ; abandonné le 2026-12-20, recommandation de Claude adoptée, révisable : **pas de barre de vie de la piste**, un cratère seul la coupe).
- Les aérodromes secondaires comptent comme des pistes, avec leur longueur et leur revêtement ; garnison du génie de 10 (2026-11-27, recommandation adoptée par défaut, révisable).
- Une base de l'ALAT est aussi une [base militaire](bases-militaires.md) : un seul lieu, garnison 100.
- **Emplacements d'avion** (2026-12-04) : un avion posé stationne sur un emplacement, une [construction](../constructions/CONSTRUCTIONS.md#logistique-et-soutien) rattachée à une piste :
  - **Rattachement** : à la pose, à la piste en dur la plus proche, à une portée fixée au catalogue ; à défaut, pour un gros porteur, à une piste sommaire (2026-12-25) ; pose refusée sans piste à portée ; un emplacement ne change jamais de piste.
  - **Roulage au sol** : au décollage, de l'emplacement en ligne droite jusqu'au point le plus proche de l'axe, puis le long de l'axe jusqu'au seuil face au vent ; l'inverse à l'atterrissage. Vitesse de roulage au catalogue de l'avion ; il consomme du carburant et s'entend. Ni voies de circulation ni collisions au sol dans la beta 1.
  - **Piste occupée** : un avion au sol et un avion en approche à la fois, tant que le premier a le temps de la libérer ; jamais deux qui y roulent. Si elle est encore prise juste avant le toucher, celui qui arrive remet les gaz et garde son tour (2026-12-31, [B-07](../../OPEN-PROBLEMS.md#b-07--pistes-voies-de-circulation-et-emplacements-des-aérodromes)). Un avion posé dessus sans emplacement l'occupe jusqu'à son décollage.
  - **Attente** : au décollage, l'avion attend à son emplacement ; à l'atterrissage, il tourne en cercle avant le point d'approche finale. L'atterrissage passe avant le décollage, puis le premier arrivé, puis le plus petit numéro.
  - **Ordre « se poser »** : il désigne une piste ; refusé (client et serveur) si elle n'a aucun emplacement libre de son gabarit au moment de l'ordre. **Gabarit** : chasseur ou gros porteur, porté par l'emplacement et par l'avion ; un chasseur prend aussi un emplacement gros porteur, pas l'inverse. **Pas de réservation** : l'avion prend l'emplacement libre de son gabarit le plus proche à la fin de son roulage. S'il n'y en a plus (pris entre-temps, ou retour automatique à sa base après une frappe ou sur réserve), il s'arrête sur la piste et la **bloque**.
  - **Avion qui bloque la piste** : il la libère en décollant ; si un emplacement rattaché à sa piste est bâti, il y roule seul.
  - **À côté de la piste** : un emplacement ne se bâtit ni sur une piste, ni à cheval sur elle. Un hélicoptère ne choisit jamais une piste ni un emplacement pour se poser : il se met à côté (2026-12-27, recommandation adoptée par défaut, révisable ; [B-07](../../OPEN-PROBLEMS.md#b-07--pistes-voies-de-circulation-et-emplacements-des-aérodromes)).
  - **Pas de déroutement automatique** (le serveur ne connaît que les pistes des tiles actives) : une alerte commune ([D-04](../../OPEN-PROBLEMS.md#d-04--alertes-et-information)) signale un avion qui attend une piste bloquée ; à sec, panne sèche.
  - **Scénario** : un avion posé par le scénario prend l'emplacement libre de son gabarit le plus proche de sa position ; sans emplacement libre de son gabarit, le scénario est refusé au démarrage, comme une construction sur une case occupée ([FOB Ouessant](fob-ouessant.md)).

- **Sans garnison**, une base refuse l'ordre « se poser » et ses stocks sont fermés. Un avion déjà parti rentre toujours à la sienne : on ne perd pas un avion parce que la garde a reculé pendant son vol (2026-12-25, recommandation adoptée par défaut, révisable).
- **Entretien** (2026-12-26, recommandation adoptée par défaut, révisable) : toute base, tout aéroport et tout aérodrome tenus entretiennent les aéronefs posés dans leur emprise, avec les pièces de leurs dépôts. Une piste sommaire hors de tout lieu n'entretient rien.
- **Réparation** (2026-12-27, recommandation adoptée par défaut, révisable) : un aéronef avarié par une explosion ou par le feu s'y répare de même, sans ordre et avant son entretien ; il y vient par ses propres moyens ([G-05](../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)).
- L'aérodrome d'Ouessant a sa garnison du génie dès le départ (2026-12-25, recommandation adoptée par défaut, révisable).

## Questions ouvertes

- Aucune pour l'instant.
