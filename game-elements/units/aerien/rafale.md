# Rafale

## Identité

- Catégorie : aérien — Contrôle : [A]
- Rôle : avion de combat polyvalent : frappes, reconnaissance, défense aérienne, dissuasion.
- Versions : Rafale B / C (armée de l'Air), Rafale M (Marine, embarqué).

## Versions

- Rafale B (biplace, armée de l'Air).
- Rafale C (monoplace, armée de l'Air).
- Rafale M (Marine, embarqué).
- Standards F3R et F4 (F5 en développement).
- **Dans le jeu** (2026-12-01) : Rafale C en configuration d'appui air-sol, en deux versions : six **AASM Hammer**, ou six **AASM Hammer incendiaires**, une arme **fictive**, propre au jeu (voir *Armement*).

## Postes

Équipage individuel, non commandable à bord, mais pouvant survivre à une éjection.

- Pilote (et navigateur officier de systèmes d'armes sur le Rafale B).

## Ordres possibles

- Trajet par waypoints.
- Patrouille stationnaire (cercle, huit, hippodrome) pour l'appui-feu à la demande (demandé par le joueur).
- Axe de frappe : droite de longueur arbitraire le long de laquelle les bombes sont larguées : toutes ses bombes, réparties régulièrement du premier au dernier point visé ; puis il rentre se poser d'où il est parti. Il largue chaque bombe quand son point visé est à portée de largage ; guidée, elle vole seule jusqu'au point.
- Aller se poser : sur une piste en dur assez longue qui a un **emplacement libre** de son gabarit ; il roule ensuite jusqu'à l'emplacement libre de son gabarit le plus proche, ou bloque la piste s'il n'y en a plus ([bases aériennes](../../locations/bases-aeriennes.md#décisions)).
- Tenir, en vol : il tourne en rond là où il est (attente) ; il ne tient pas en l'air sur place.

## Armement

- Canon de 30 mm (30×150 mm).
- Bombes guidées (AASM Hammer, GBU).
- **AASM Hammer incendiaire** : arme **fictive**, propre au jeu, qui n'existe pas dans l'arsenal réel : le kit de guidage et de propulsion de l'AASM sur un corps de bombe incendiaire imaginaire. Souffle faible ; elle allume la végétation sur un disque autour du point d'impact ([feu](../../systemes/SYSTEMES.md#feu)).
- Missiles air-air MICA, Meteor.
- Missiles de croisière SCALP, antinavires Exocet.
- Missile nucléaire ASMP-A, tête TNA de 300 kt (Rafale M, depuis le Charles de Gaulle uniquement). Explosion aérienne à 1,5 km d'altitude : boule de feu 600 m, rayonnement thermique de l'ordre de 7 km (selon la fluence), souffle de l'ordre de 13 km (selon la surpression) ([G-05](../../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)).

## Équipement

- Nacelle de désignation et de reconnaissance.
- Contre-mesures.
- Perche de ravitaillement en vol.

## Besoins logistiques

- Carburant : F-34 (F-44 pour le Rafale M embarqué) — consommation : très élevée.
- Munitions : 30×150 mm, AASM Hammer, AASM Hammer incendiaire, MICA, Meteor ; réarmé posé à portée d'un dépôt qui en a, une bombe à la fois, comme le plein.
- Maintenance : très exigeante.
- Infrastructure : piste en dur assez longue avec un emplacement (gabarit chasseur), ou [Charles de Gaulle](../naval/charles-de-gaulle.md).

## Mobilité

- Très grand rayon d'action, ravitaillement en vol.
- Décolle et atterrit sur une **piste en dur** assez longue (au moins sa longueur de roulage, plus une marge), **face au vent** réel ; pas de vol stationnaire.
- Au sol, il stationne sur un **emplacement** rattaché à la piste et roule entre l'emplacement et la piste ; un seul avion à la fois sur une piste ; un emplacement ne change jamais de piste ([bases aériennes](../../locations/bases-aeriennes.md#décisions)).

## Interactions

- Guidé par un [JTAC](../infanterie/operateur-radio-jtac.md).

## Face aux zombies

- Une bombe guidée coûteuse pour un carrefour : rentable seulement contre une très grosse horde ou une infrastructure.
- Utile pour détruire des ponts et ralentir la progression des hordes.

## Décisions

- Les ASMP-A et leurs têtes nucléaires (TNA, 300 kt) ont été transférés sur le [Charles de Gaulle](../naval/charles-de-gaulle.md) ; seul un Rafale M parti du porte-avions peut les tirer.
- L'arme nucléaire est utilisable dans le jeu, sans dimension politique.
- Un tir d'ASMP-A est soumis au **vote des joueurs** ([H-04](../../../OPEN-PROBLEMS.md#h-04--vote-sur-les-actions-irréversibles)).
- (2026-12-01, demande de l'utilisateur ; **quatre** depuis le 2026-12-04) Quatre **Rafale C** sont dans le scénario officiel, à l'aérodrome de la [FOB Ouessant](../../locations/fob-ouessant.md), chacun sur son emplacement (2026-12-04), avec six AASM Hammer incendiaires (arme fictive) ; la version à six AASM Hammer reste au catalogue. Leur dépôt y tient des bombes de rechange.
- (2026-12-01, recommandations adoptées par défaut, révisables) :
  - **Décollage** (abandonnée le 2026-12-04, remplacée par les emplacements, décision suivante) : posé, un ordre qui le fait voler le place au seuil de la piste en dur la plus proche, face au vent, et il roule jusqu'à sa vitesse de décollage ; le roulage entre le parking et la piste n'est pas simulé. Depuis : il roule de son emplacement jusqu'au seuil face au vent de la piste de son emplacement (ou de celle qu'il bloque), puis accélère.
  - **Vol** : à vitesse constante, il tourne vers son but à son taux de virage ; il monte à moyenne altitude, hors de portée de tout ce qui est au sol.
  - **Atterrissage** : approche finale dans l'axe de la piste, face au vent, descente régulière jusqu'au seuil, roulage jusqu'à l'arrêt ; une approche mal alignée est reprise (remise des gaz). Depuis le 2026-12-04, il roule ensuite jusqu'à l'emplacement libre le plus proche, sinon il s'arrête et bloque la piste.
  - **Réserve de carburant** : sous elle, il abandonne sa patrouille ou sa frappe et rentre ; en **panne sèche**, il plane droit devant lui et s'écrase (éjection non simulée).
  - **Souffle** d'une bombe : tous les zombies et les fantassins tués près du point d'impact, puis de moins en moins jusqu'au rayon de souffle ; les véhicules ne sont pas encore touchés. Le bruit de l'explosion attire les zombies de loin.
  - **Bombe incendiaire** : elle allume toutes les cases de végétation d'un disque autour de l'impact ; le feu suit ensuite ses propres règles ([A-06](../../../OPEN-PROBLEMS.md#a-06--feu)).
- (2026-12-04, demande de l'utilisateur) **Emplacements** : il stationne sur un emplacement rattaché à une piste, roule de l'emplacement à la piste au décollage et de la piste à un emplacement à l'atterrissage ; l'ordre « se poser » n'est accepté que vers une piste qui a un emplacement libre de son gabarit ; sans emplacement libre à l'arrivée (pris entre-temps, ou retour automatique), il reste sur la piste et la bloque jusqu'à son départ, ou jusqu'à ce qu'un emplacement soit bâti sur sa piste. Règles communes : [bases aériennes](../../locations/bases-aeriennes.md#décisions).
- (2026-12-04) **Piste bloquée** : pas de déroutement automatique (le serveur ne connaît que les pistes des tiles actives) ; une alerte commune ([D-04](../../../OPEN-PROBLEMS.md#d-04--alertes-et-information)) signale un avion qui attend une piste bloquée ; à sec, panne sèche.
- (2026-12-10) **JTAC** : une bombe dont le point visé est à la portée de guidage d'un [JTAC](../infanterie/operateur-radio-jtac.md) au sol et apte a la précision de sa munition ; sinon, son écart est plus grand ; le JTAC devra voir le point visé (ligne de vue à coder plus tard) ([SYSTEMES](../../systemes/SYSTEMES.md#appuis-feux)).
- (2026-12-14) Contre-mesures : **aucun effet en jeu** dans la beta 1 ([UNITS](../UNITS.md#équipements-sans-effet-en-beta-1)).

## Questions ouvertes

- La **piste d'Ouessant** (environ 950 m, d'après la BD TOPO) suffit-elle à un Rafale armé de six bombes ? Pour l'instant, son roulage (catalogue du mod `base`, à vérifier) y tient : il y décolle et s'y pose.
- La **reconnaissance** du point par la nacelle avant la frappe est-elle à simuler ? (Le roulage au sol l'est depuis le 2026-12-04.)
