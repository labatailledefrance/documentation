# FOB Ouessant

## Identité

- Type : base opérationnelle avancée (FOB), **déjà tenue au début de la partie**. Exemplaire unique.
- Lieu : île d'Ouessant (Finistère), à une vingtaine de kilomètres à l'ouest de la pointe Saint-Mathieu, au large de Brest.
- Nom sur la carte : **FOB Ouessant**, dans sa propre catégorie de lieux, avec son bouton ([LOCATIONS.md](LOCATIONS.md#carte-et-calques)).
- Les habitants de l'île ont été évacués avec ceux du reste de la métropole ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)). Au départ, **seulement des militaires** : aucun colon. L'île a été **nettoyée et occupée** par l'armée avant le début de la partie : **aucun zombie** n'y est au départ.

## Rôle en jeu

- **Tête de pont aérienne et sanitaire** de la reconquête, au plus près de Brest, premier port déminé ([SYSTEMES.md](../systemes/SYSTEMES.md#état-initial-de-la-partie)).
- **Hélicoptères** : point de départ et de ravitaillement des hélicoptères de la division de débarquement, à portée de toute la Bretagne.
- **Soins** : les blessés de la tête de pont y sont évacués par hélicoptère ou par bateau.
- **Stocks avancés** : premier dépôt de la reconquête, réapprovisionné par la flotte de transport.
- **Largages** : dès le début, sur ordre des joueurs, deux [A400M](../units/aerien/a400m.md) peuvent larguer en continu vers la métropole ce que garde le dépôt de largage.
- Elle s'ajoute à la force d'invasion, qui attend tout près, en mer d'Iroise, entre Brest et l'île ; elle n'en est pas une partie.
- **Leçon d'ouverture** : tout y tourne dès la première seconde sur des **ordres du départ** (patrouilles, sentinelles dans les tours, navettes de ravitaillement, collecte des corps). Un joueur qui arrive voit chaque mécanique à l'œuvre avant de s'en servir, et rien ne s'effondre s'il ne fait rien ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).

## Ce qui y est installé au début

**L'île entière est la base** (2026-12-28, demande de l'utilisateur) : des quartiers posés selon le terrain et les routes, comme une vraie FOB, et non un étalage d'unités en ligne. Quantités dans le scénario du mod `base` ([D-06](../../OPEN-PROBLEMS.md#d-06--équilibrage)).

- **Aérodrome** : emplacements de chasseurs dans des alvéoles de HESCO ([Rafale](../units/aerien/rafale.md) B et C, [Mirage 2000D](../units/aerien/mirage-2000.md)), emplacements de gros porteurs ([A400M](../units/aerien/a400m.md), [C-130](../units/aerien/c130.md), [Canadair](../units/aerien/canadair.md)), zones de poser d'hélicoptères ([NH90 Caïman](../units/aerien/nh90-caiman.md), [Caracal](../units/aerien/caracal.md), [Tigre](../units/aerien/tigre.md), [Gazelle](../units/aerien/gazelle.md), [Guépard](../units/aerien/guepard.md)), un drone Patroller qui surveille l'île ; dépôts de carburant et de munitions à portée de chaque aire, ateliers, pompiers de l'air.
- **Dépôt de largage** : au bord de l'aire des gros porteurs, pour la **navette de largage** des A400M vers le continent.
- **Camps** : tentes et abris modulaires autour de rues, chacun avec son électricité, son eau et ses vivres ; un par grande unité de l'île.
- **[Hôpitaux de campagne](../units/soutien/hopital-de-campagne.md)**, avec leur compagnie sanitaire, leurs ambulances et la zone de poser des évacuations.
- **Port** : tenu par la **brigade portuaire**, avec ses engins de levage, ses conteneurs et le chantier de sa zone de stockage ; vedettes de la Marine et de la Gendarmerie.
- **Dépôt avancé** : le stock de la **mairie d'Ouessant** ([mairies](mairies.md)).
- **Énergie et eau** : groupes électrogènes au Gazole routier, points de traitement de l'eau.
- **Défense** : enceinte de HESCO, de talus et de sacs de sable, points de contrôle sur les routes, tours de guet tenues, projecteurs ; batteries sol-air ([SAMP/T](../units/vehicules-lourds/samp-t-mamba.md), [Crotale NG](../units/vehicules-lourds/crotale-ng.md)), que rien n'occupe encore.
- **Incinérateur** de la commune, avec son équipe sanitaire et son camion.
- **Garnison** : le **51e régiment d'infanterie** ; à ses côtés, un escadron de gendarmerie, les forces spéciales, le régiment de drones, le régiment de lance-roquettes (seule artillerie qui atteint le continent depuis l'île), des régiments d'hélicoptères, de travaux et de maintenance. La **caméra de départ** se pose au milieu de l'île, près de l'aérodrome.

## Prise de contrôle

- Déjà tenue au début : rien à prendre. Son port est **déminé** ; tenu par la brigade portuaire, c'est un port reconquis : les colons peuvent y débarquer, comme à Brest ([ports](ports.md)). Ses installations suivent les règles communes : son port n'est utilisable qu'avec la garnison de la brigade portuaire, son aérodrome comme une [piste](bases-aeriennes.md) ([LOCATIONS.md](LOCATIONS.md#règles-communes)).
- Les zombies ne vont pas en mer au-delà de l'estran ([G-02](../../OPEN-PROBLEMS.md#g-02--les-zombies-et-la-mer)) : l'île ne peut tomber que par un humain contaminé qu'on y ramène, selon les règles normales d'infection.

## Données

- Emprise : la commune d'Ouessant (BD TOPO), en tiles **sûres** au départ ([SYSTEMES.md](../systemes/SYSTEMES.md#simulation-par-tiles)). Dans le scénario du mod `base`, un rectangle de tiles `sans_zombie` (Lambert-93, x de 99 à 106 km, y de 6 845 à 6 850 km) couvre l'île : le serveur n'y place aucun zombie, et le client le sait par le `Depart`.
- **Commune** : **verte** dès le début dans la vue contrôle (aucun zombie, aucun cadavre), sans exception aux règles des [mairies](mairies.md) (2026-12-12, à confirmer, [mairies](mairies.md#questions-ouvertes) ; avant : bleue, par exception à la règle des colons).
- Port, aérodrome : ceux de la BD TOPO. Longueur de la piste et tirant d'eau du port **à vérifier** (la piste d'Ouessant est courte : 951 m sur 27 m d'après la BD TOPO, [B-07](../../OPEN-PROBLEMS.md#b-07--pistes-voies-de-circulation-et-emplacements-des-aérodromes) ; dans le jeu, elle suffit au Rafale armé, simplification gardée le 2026-12-27).

## Décisions

- (2026-12-28, demande de l'utilisateur) L'île **entière** est transformée en FOB, avec tout ce qu'il lui faut ; plus rien n'y est aligné comme une démonstration technique. Le **parc de véhicules** est retiré, comme le groupe de combat de départ et la compagnie d'infanterie sans régiment, remplacée par le 51e RI. Les décisions plus anciennes de cette fiche qui décrivent ce que porte le scénario sont remplacées par la liste ci-dessus.
- (2026-12-27, choix de l'utilisateur) Le **parc de véhicules** reste au prochain déploiement ; il est **retiré** dès qu'un **débarquement réussi**, depuis les navires au large, aura été vu en jeu.
- (2026-11-29) L'île d'Ouessant est **déjà colonisée** au début de la partie : une **FOB géante**, en plus des forces qui attendent au large ; nommée **FOB Ouessant** sur la carte. Les **autres îles** restent telles qu'elles sont, zombifiées comme le reste de la métropole.
- Contenu (hélicoptères, deux hôpitaux de campagne, dépôt avancé, garnison, drones) : recommandation adoptée par défaut, révisable (2026-11-29).
- (2026-11-29) Au départ, **seulement des militaires** sur l'île ; la commune d'Ouessant est **verte** dès le début dans la vue contrôle (2026-12-12, à confirmer ; avant : bleue) ; le dépôt avancé est le **stock de sa mairie** (seule mairie de métropole non vide) ; le **groupe de combat de départ** du scénario est posé sur l'île, près de l'aérodrome.
- Port déminé, ouvert aux colons comme tout port reconquis ; hélicoptères en partie à Ouessant, en partie sur les PHA ; ravitaillement des hélicoptères par les constructions existantes (zone de poser, dépôt de carburant, dépôt de munitions) : recommandation adoptée par défaut, révisable (2026-11-29).
- (2026-12-01) Dans le scénario du mod `base`, un premier **[NH90 Caïman](../units/aerien/nh90-caiman.md)** est posé sur l'aérodrome, à côté du **dépôt de F-34** ; les aéronefs posés à sa portée y font le plein seuls. Trois [Tigre](../units/aerien/tigre.md) (HAP, HAD antichar, HAD Mistral) et un drone [Spy'Ranger](../units/aerien/spyranger.md) y sont posés à côté de lui ; le dépôt de l'aérodrome a du F-34 et des Batteries et piles (pour le Spy'Ranger). Un [Caracal](../units/aerien/caracal.md) et une [Gazelle](../units/aerien/gazelle.md) Viviane les ont rejoints (2026-12-25). Recommandation adoptée par défaut, révisable.
- (2026-12-03) La FOB est **peuplée avec l'éditeur de scénario** ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)) : hélicoptères et avions posés un à un, avec leur cap, groupes, dépôts, et ses constructions déjà bâties (HESCO, murs, conteneurs, sacs de sable, tentes, abris modulaires, filets, emplacements d'avion) ; les tentes, abris et filets sont des constructions avec leur modèle, à trouver ([ASSETS](../assets/ASSETS.md#6-constructions)).
- (2026-12-03) Les **hôpitaux de campagne** et les **dépôts de carburant et de munitions** de l'aérodrome sont des **constructions bâties au départ** (modèle, barre de vie) ; un dépôt bâti **porte ses stocks** ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)). Tant que le dépôt de carburant n'a pas de modèle, le dépôt de F-34 de l'aérodrome reste un dépôt du scénario sans modèle (`[[scenario.depots]]`), et les munitions de l'aérodrome (bombes, puis obus, roquettes et missiles des hélicoptères) y restent aussi.
- (2026-12-04) **Avions du scénario** : chacun prend l'emplacement libre le plus proche de sa position ; sans emplacement libre, le scénario est refusé au démarrage, comme une construction sur une case occupée. Un **emplacement** est bâti au départ sous chaque Rafale, dans les alvéoles de HESCO ([bases aériennes](bases-aeriennes.md#décisions)).
- (2026-12-03) La FOB n'est plus écrite par la chaîne de données dans les lieux : elle vient du scénario, et le serveur l'envoie au client au handshake, comme les poches de survivants ([C-02](../../OPEN-PROBLEMS.md#c-02--niveaux-de-vue)).
- (2026-12-11, décision de l'utilisateur) La tête de pont provisoire du scénario est **retirée** : ses forces sont posées à Ouessant, en **parc de véhicules** face à la piste, avec leur dépôt ; il devait rester tant que toute la flotte de débarquement n'était pas simulée, elle l'est depuis (retrait : 2026-12-27, ci-dessus) ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- (2026-12-15, demande de l'utilisateur) **Deux A400M** y stationnent, **déjà chargés** au départ (l'un de munitions, carburant et vivres, l'autre de matériaux du génie), sur deux emplacements gros porteur entre la piste et le parc, dos à un **dépôt de largage** abondant : les joueurs larguent vers la métropole dès les premières minutes, puis en **navette de largage** ([D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- (2026-12-14, recommandation adoptée par défaut, révisable) La **garnison** est une **compagnie d'infanterie** de la brigade de garnison, posée en formation (commandement, trois sections de trois groupes de combat : 87 fantassins) entre le bourg de Lampaul et l'aérodrome, face au nord ; sans régiment pour l'instant (ceux de la brigade sont décidés depuis le 2026-12-15) ([D-01](../../OPEN-PROBLEMS.md#d-01--du-soldat-à-larmée), [G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- (2026-12-14) Le **dépôt avancé** est bien le **stock de la mairie d'Ouessant** (mairie = dépôt de la commune, [mairies](mairies.md)), pas un dépôt de l'aérodrome ; la mairie, tenue dès le départ comme toute la FOB, est utilisable sans reprise : rations, eau, soins, Sang et produits sanguins, munitions de l'infanterie, Gazole routier. Le **dépôt de l'aérodrome** ne garde que ce que servent les aéronefs et ce qui est à leur portée : F-34, Batteries et piles, bombes et munitions des hélicoptères ; Médicaments et Matériel médical seulement si les hôpitaux de campagne sont à sa portée (répartition : recommandation adoptée par défaut, révisable).
- (2026-12-25, recommandation adoptée par défaut, révisable) Le **dépôt de l'aérodrome** est au bord de la piste, à portée des Rafale dans leurs alvéoles et des hélicoptères : F-34, Batteries et piles, bombes, munitions des hélicoptères. Le dépôt de la garnison, plus loin, garde vivres, eau, soins et équipement contre le froid.
- (2026-12-26) Les **télépilotes** et leurs drones sont sur l'île au départ, et le **dépôt avancé** est dans la mairie : un dépôt que le scénario pose sur une mairie en devient le stock.

## Questions ouvertes

- Aucune pour l'instant.
