# Trains

## Identité

- Catégorie : véhicule lourd — Contrôle : [O] (le joueur choisit la **destination** seulement ; l'itinéraire sur le réseau ferré est calculé).
- Rôle : logistique de gare à gare, transport de gros volumes et de matériel lourd ([gares.md](../../locations/gares.md)).
- Origine : matériel ferroviaire civil, trouvé sur place, en **état impeccable**. Chaque gare a **une chance sur cinq** d'avoir un train disponible au début de la partie.

## Versions

Deux modèles seulement, tous deux électriques. Un train ne peut pas être recomposé (pas d'attelage de wagons d'un autre train) :

- **Train de fret** : cargaison (conteneurs, palettes, citernes, matériel lourd sur wagons plats).
- **Train de passagers** : personnes (soldats, ouvriers, colons).

## Postes

Chaque occupant est un individu commandable une fois descendu.

- Conducteur : n'importe quel soldat ou civil ; aucune compétence requise.
- Passagers et escorte : dans les wagons, selon la composition du train.

## Armement

- Aucun. Une escorte peut tirer depuis les wagons qui le permettent, comme depuis les trappes d'un véhicule.

## Équipement

- Radio (à installer).

## Besoins logistiques

- Énergie : **Électricité**, fournie par les régions traversées ; pas de carburant.
- Maintenance : pièces détachées, en atelier.
- Vivres du conducteur et de l'escorte.

## Mobilité

- Sur voie ferrée uniquement.
- Traction électrique uniquement : le trajet entier doit se trouver dans des régions alimentées par une [CNPE](../../locations/cnpe.md) ou un [barrage](../../locations/barrages.md). L'électrification réelle des voies n'est pas prise en compte.
- Voie obstruée ou coupée : infranchissable tant que le **régiment de chemin de fer** ne l'a pas dégagée ou réparée.
- Fret : [Leclerc](leclerc.md), [LRU](lru.md), [EBG](genie/ebg.md), [SPRAT](genie/sprat.md), conteneurs et palettes. Passagers : personnes.

## Interactions

- Ne charge et ne décharge que dans une gare utilisable (garnison de 10 du régiment de chemin de fer).
- Le train et chacun de ses wagons sont des véhicules : on les charge, on les décharge, on peut les détruire. On peut aussi détruire les rails (explosifs du génie).

## Face aux zombies

- Les zombies ne peuvent pas l'arrêter, même en s'entassant sur la voie, ni monter dans un wagon, même à l'arrêt : contrairement aux bâtiments, ils n'y entrent pas.
- Les zombies écrasés restent actifs ([ZOMBIES.md](../../zombies/ZOMBIES.md#mort)).

## Décisions

- Le train est une unité simulée qui roule réellement sur les voies.
- Tous les trains sont électriques ; le trajet entier doit être dans des régions alimentées.
- Les zombies ne peuvent pas arrêter un train ni y entrer.
- Train et wagons fonctionnent comme des véhicules : chargement, déchargement, destruction ; les rails peuvent être détruits.
- Tout le monde peut conduire un train.
- Le matériel trouvé est en état impeccable.
- Deux modèles : fret et passagers ; pas de recomposition.
- Au début de la partie, chaque gare a une chance sur cinq d'avoir un train.
- (abandonnée) Voie obstruée ou coupée : le génie la dégage ou la répare.
- Voie obstruée ou coupée : seul le **régiment de chemin de fer** la dégage ou la répare (2026-11-29, [G-06](../../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- (2026-12-25, recommandations adoptées par défaut, révisables) **Conduite** :
  - il roule dès qu'une personne à pied et valide est à bord ; personne à désigner ;
  - il **attend** quand il lui manque un conducteur, du courant ou une voie libre, le dit, et **repart seul** quand cela revient ; une alerte prévient quand il s'arrête en route ;
  - il roule dans les **deux sens**, la locomotive tire ou pousse ; un nouvel ordre le fait d'abord stopper ;
  - deux trains ne se gênent pas : pas de signalisation ni d'attente sur une voie occupée.
- (2026-12-25, recommandations adoptées par défaut, révisables) **Hors d'une gare tenue**, seuls ceux qui sont à pied descendent, jamais sur un pont ni dans un tunnel ; personne n'y monte, et les véhicules restent sur leurs wagons.
- (2026-12-25, recommandations adoptées par défaut, révisables) **Souffle** : le train a une seule barre de vie, wagons compris ; immobilisé, il ne roule plus ; détruit, il reste en épave sur la voie, son fret perdu. En **tunnel**, il est à l'abri.
- (2026-12-25, recommandation adoptée par défaut, révisable) Un train est toujours visible sur la carte, comme un navire.

## Questions ouvertes

- Aucune pour l'instant.
