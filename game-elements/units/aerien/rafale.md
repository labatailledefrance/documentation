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
- Aller se poser : sur la piste en dur assez longue la plus proche du point demandé.
- Tenir, en vol : il tourne en rond là où il est (attente) ; il ne tient pas en l'air sur place.

## Armement

- Canon de 30 mm (30×150 mm).
- Bombes guidées (AASM Hammer, GBU).
- **AASM Hammer incendiaire** : arme **fictive**, propre au jeu, qui n'existe pas dans l'arsenal réel : le kit de guidage et de propulsion de l'AASM sur un corps de bombe incendiaire imaginaire. Souffle faible ; elle allume la végétation sur un disque autour du point d'impact ([feu](../../systemes/SYSTEMES.md#feu)).
- Missiles air-air MICA, Meteor.
- Missiles de croisière SCALP, antinavires Exocet.
- Missile nucléaire ASMP-A, tête TNA de 300 kt (Rafale M, depuis le Charles de Gaulle uniquement). Explosion aérienne : boule de feu 600 m, rayonnement thermique 7 km, souffle 13 km ([G-05](../../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)).

## Équipement

- Nacelle de désignation et de reconnaissance.
- Contre-mesures.
- Perche de ravitaillement en vol.

## Besoins logistiques

- Carburant : F-34 (F-44 pour le Rafale M embarqué) — consommation : très élevée.
- Munitions : 30×150 mm, Bombes guidées (AASM Hammer, AASM Hammer incendiaire), missiles ; réarmé posé à portée d'un dépôt qui en a, une bombe à la fois, comme le plein.
- Maintenance : très exigeante.
- Infrastructure : base aérienne ou [Charles de Gaulle](../naval/charles-de-gaulle.md).

## Mobilité

- Très grand rayon d'action, ravitaillement en vol.
- Décolle et atterrit sur une **piste en dur** assez longue (au moins sa longueur de roulage, plus une marge), **face au vent** réel ; pas de vol stationnaire.

## Interactions

- Guidé par un [JTAC](../infanterie/operateur-radio-jtac.md).

## Face aux zombies

- Une bombe guidée coûteuse pour un carrefour : rentable seulement contre une très grosse horde ou une infrastructure.
- Utile pour détruire des ponts et ralentir la progression des hordes.

## Décisions

- Les ASMP-A et leurs têtes nucléaires (TNA, 300 kt) ont été transférés sur le [Charles de Gaulle](../naval/charles-de-gaulle.md) ; seul un Rafale M parti du porte-avions peut les tirer.
- L'arme nucléaire est utilisable dans le jeu, sans dimension politique.
- Un tir d'ASMP-A est soumis au **vote des joueurs** ([H-04](../../../OPEN-PROBLEMS.md#h-04--vote-sur-les-actions-irréversibles)).
- (2026-12-01, demande de l'utilisateur) Deux **Rafale C** sont dans le scénario officiel, sur la piste de la [FOB Ouessant](../../locations/fob-ouessant.md) : l'un avec six AASM Hammer, l'autre avec six AASM Hammer incendiaires (arme fictive). Leur dépôt y tient des bombes de rechange.
- (2026-12-01, recommandations adoptées par défaut, révisables) :
  - **Décollage** : posé, un ordre qui le fait voler le place au seuil de la piste en dur la plus proche, face au vent, et il roule jusqu'à sa vitesse de décollage ; le roulage entre le parking et la piste n'est pas simulé.
  - **Vol** : à vitesse constante, il tourne vers son but à son taux de virage ; il monte à moyenne altitude, hors de portée de tout ce qui est au sol.
  - **Atterrissage** : approche finale dans l'axe de la piste, face au vent, descente régulière jusqu'au seuil, roulage jusqu'à l'arrêt ; une approche mal alignée est reprise (remise des gaz).
  - **Réserve de carburant** : sous elle, il abandonne sa patrouille ou sa frappe et rentre ; en **panne sèche**, il plane droit devant lui et s'écrase (éjection non simulée).
  - **Souffle** d'une bombe : tous les zombies et les fantassins tués près du point d'impact, puis de moins en moins jusqu'au rayon de souffle ; les véhicules ne sont pas encore touchés. Le bruit de l'explosion attire les zombies de loin.
  - **Bombe incendiaire** : elle allume toutes les cases de végétation d'un disque autour de l'impact ; le feu suit ensuite ses propres règles ([A-06](../../../OPEN-PROBLEMS.md#a-06--feu)).

## Questions ouvertes

- La **piste d'Ouessant** (environ 950 m, d'après la BD TOPO) suffit-elle à un Rafale armé de six bombes ? Pour l'instant, son roulage (catalogue du mod `base`, à vérifier) y tient : il y décolle et s'y pose.
- Faut-il un **JTAC** pour une frappe précise, et une précision dégradée sans lui ([SYSTEMES](../../systemes/SYSTEMES.md#appuis-feux)) ? Pour l'instant, la précision du guidage GPS seule, sans JTAC.
- Le **roulage** au parking et la **reconnaissance** du point par la nacelle avant la frappe sont-ils à simuler ?
