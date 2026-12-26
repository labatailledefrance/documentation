# Mairies et communes

## Identité

- Type : mairie de chaque commune, et surface de la commune.
- Liste : toutes les communes, tirées des données ; pas de liste écrite à la main.

## Rôle en jeu

- **Statut cosmétique** : le statut d'une commune n'a aucun effet sur le jeu. Il sert à voir d'un coup d'œil le territoire repris, dans la **vue contrôle** de la carte ([C-02](../../OPEN-PROBLEMS.md#c-02--niveaux-de-vue)) : la carte y est découpée par commune, et la surface de chaque commune prend, opaque, la couleur de son état, avec une étiquette (nom, zombies en vie, cadavres restants, colons s'il y en a) ; c'est une couche de la carte, avec son interrupteur ([LOCATIONS.md](LOCATIONS.md#carte-et-calques)).
- **Dépôt de la commune** : le bâtiment de la mairie est le dépôt de toutes les ressources des colons de la commune : vivres, eau potable, médicaments, vêtements chauds, couvertures et munitions. Chaque bâtiment de la commune y puise directement (consommation des colons, combat des occupants), sans transport simulé ([A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies), [B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)). Il n'y a pas d'objet « colonie » : l'unité d'approvisionnement est la commune. C'est le seul effet de la mairie sur le jeu ; le statut de la commune, lui, reste cosmétique.
- **Qui y puise** : les colons, et aussi les soldats et les ouvriers logés dans un bâtiment de la commune, munitions comprises. Une unité à l'arrêt à portée de la mairie y refait seule ses munitions, comme à tout dépôt (2026-12-02, recommandation adoptée, [D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)) ; loin d'un dépôt, elle dépend de sa chaîne logistique.
- **Qui est servi d'abord** (2026-12-25) : les soldats et les chantiers, puis les colons, les plus pressés d'abord.
- **Mairie reprise** (2026-12-25) : elle le reste quand sa tile s'endort, tant qu'aucun zombie n'y vient ; la commune continue d'y puiser sans qu'aucun joueur ne la regarde.
- **Dépôt par défaut** : la mairie garde ce qu'aucun dépôt construit ne garde. Chaque bâtiment puise chaque ressource au **dépôt construit le plus proche** qui la garde ([dépôt de munitions, dépôt de carburant](../constructions/CONSTRUCTIONS.md#logistique-et-soutien)), dans sa commune ou une commune voisine ; à défaut, à la mairie de sa commune. Pour l'approvisionnement des bâtiments de la commune, les vivres, l'eau potable, les médicaments, les vêtements chauds et les couvertures restent à la mairie ; les dépôts posés par le scénario (dépôt de l'aérodrome de la [FOB Ouessant](fob-ouessant.md)) sont à part. Le stock ne change pas de dépôt tout seul : le joueur le transporte, comme toute cargaison. Une commune voisine est une commune qui **touche** celle du bâtiment (graphe d'adjacence précalculé par la chaîne de données). Un dépôt vide ou occupé par des zombies est sauté : le bâtiment puise au suivant qui a du stock et n'est pas occupé, puis à la mairie. Le joueur construit un dépôt s'il le juge utile, par exemple quand la mairie est loin.
- **Capacité** : illimitée en beta 1, comme tout dépôt ; la mairie aura ensuite une capacité ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)) ; la masse et le volume ne comptent que pendant le transport.
- **Mairie détruite** : elle ne sert plus de dépôt tant que le génie ne l'a pas réparée. Effondrée, elle est **reconstruite à l'identique**, avec les règles d'une construction (matériaux, nombre minimum de bâtisseurs, durée raccourcie par des bâtisseurs en plus, jusqu'au double du minimum) : c'est la seule exception à l'effondrement définitif des bâtiments ([B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)). (2026-12-25, recommandations adoptées par défaut, révisables) Son stock reste **sous les décombres** et revient avec elle ; le chantier se pose devant sa porte, sans dégager d'abord ses gravats, et attend que les zombies la quittent.
- **Mairie tombée aux zombies** : son stock reste sur place, à reprendre ; tant que des zombies l'occupent, aucun bâtiment n'y puise.
- **Une mairie par commune** : la mairie principale (pas les mairies annexes des communes nouvelles). À Paris, Lyon et Marseille, chaque **arrondissement** compte comme une commune, pour le dépôt comme pour le statut, avec sa mairie d'arrondissement.
- **Adjacence** : la chaîne de données précalcule, pour chaque commune, la liste des communes qui la touchent.
- **Commune sans mairie dans les données** : la chaîne de données désigne le **plus grand bâtiment** de la commune, public ou privé. C'est le cas d'une vingtaine de villages, et des arrondissements dont la mairie est chez un voisin : les premiers arrondissements de Paris, réunis en « Paris Centre », et une partie de ceux de Marseille, dont chaque mairie de secteur en sert deux. Un village sans aucun bâtiment (les villages détruits de la Meuse) n'a pas de mairie.
- On reprend la **commune**, pas seulement la mairie : la mairie en est le point d'ancrage ; la commune est reprise (verte) quand **aucun zombie** et **aucun cadavre** ne restent sur sa surface et que sa **mairie est reprise** (2026-12-12 ; avant : au moins 10 colons dans la mairie, abandonné).

## États d'une commune

L'état est une simple fonction de la situation, recalculée à chaque changement ; il n'y a pas d'historique à stocker (2026-12-12, vue contrôle).

| Couleur | Condition |
|---|---|
| Rouge | Il reste des zombies en vie sur la surface (état initial des communes de métropole, sauf Ouessant, sans zombie au départ). |
| Jaune | Plus de zombie, mais il reste des cadavres ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)). |
| Vert | Plus de zombie, plus de cadavre, et la mairie est reprise. |

- Un zombie qui arrive par migration entre tiles inertes compte ([A-19](../../OPEN-PROBLEMS.md#a-19--suivi-des-zombies-par-commune)).
- Les états de 2026-11-27 (rouge sans 10 colons dans la mairie, jaune contestée, bleu libérée) sont abandonnés : les colons n'entrent plus dans le statut.

| Couleur (abandonnée) | État | Condition |
|---|---|---|
| Rouge | Zombie | Moins de 10 colons habitent la mairie (état initial de toute commune de métropole). |
| Jaune | Contestée | Au moins 10 colons dans la mairie, et au moins un zombie sur la surface. |
| Bleu | Libérée | Au moins 10 colons dans la mairie, et aucun zombie sur la surface. |

## Données

- Limites des communes : IGN (ADMIN EXPRESS ou BD TOPO) ; arrondissements municipaux pour Paris, Lyon et Marseille.
- Position de la mairie : BD TOPO, zone « Mairie » sans détail, « Hôtel de ville » ou « Mairie d'arrondissement » (les mairies annexes et celles de communes déléguées sont écartées) ; bâtiment de la mairie : le plus grand dont le centroïde est dans la zone, sinon le plus proche à moins de 100 m. Dans la Manche, 444 communes sur 445 ont leur mairie dans la BD TOPO ([P-07](https://github.com/labatailledefrance/prototypes/blob/main/p07-chaine-manche/README.md#9-lieux-dintérêt-de-locations-dans-la-manche-resultats-lieuxcsv)). À Paris, Lyon et Marseille, la mairie d'arrondissement porte le code de la commune : elle est rattachée à son arrondissement par sa position. Sert aussi au découpage des régions électriques ([cnpe.md](cnpe.md)).

## Décisions

- Le statut d'une commune est cosmétique ; il n'influence pas le gameplay.
- La mairie est le dépôt de toutes les ressources des colons de sa commune (vivres, eau potable, médicaments, vêtements chauds, couvertures, munitions) ; les bâtiments de la commune y puisent sans transport simulé.
- Pas d'objet « colonie » : l'unité d'approvisionnement est la commune.
- Une mairie détruite doit être réparée pour servir de dépôt ; effondrée, elle est reconstruite à l'identique.
- Une mairie tombée aux zombies garde son stock sur place ; personne n'y puise tant qu'elle n'est pas reprise.
- Capacité du dépôt illimitée en beta 1 ; une capacité ensuite (D-05).
- Au début de la partie, les mairies de métropole sont **vides** ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)), sauf celle d'Ouessant, qui garde le dépôt avancé de la [FOB Ouessant](fob-ouessant.md) (2026-11-29).
- Soldats et ouvriers logés dans la commune puisent aussi au dépôt, munitions comprises ; une unité à l'arrêt à portée de la mairie y refait seule ses munitions, comme à tout dépôt (2026-12-02).
- Une mairie par commune, la principale ; à Paris, Lyon et Marseille, chaque arrondissement compte comme une commune (dépôt et statut).
- Sans mairie dans les données, le plus grand bâtiment de la commune, public ou privé, en tient lieu.
- La mairie est le dépôt par défaut : pour chaque ressource, un bâtiment puise au dépôt construit le plus proche qui la garde (dépôt de munitions, dépôt de carburant), dans sa commune ou une voisine, sinon à la mairie. Le joueur transporte lui-même le stock d'un dépôt à l'autre.
- Commune voisine : une commune qui touche celle du bâtiment. Un dépôt vide ou occupé par des zombies est sauté.
- Vivres, eau potable, médicaments, vêtements chauds et couvertures : toujours à la mairie pour l'approvisionnement des bâtiments de la commune ; les dépôts posés par le scénario sont à part.
- Une mairie effondrée se reconstruit avec les règles d'une construction.
- (2026-12-25, recommandations adoptées par défaut, révisables) Une mairie brûlée ou effondrée garde son stock sous elle ; un seul chantier la rebâtit, par le génie ou des ouvriers, et emporte ses gravats. Rebâtie, elle se reprend comme une autre.
- (2026-12-26, recommandation adoptée par défaut, révisable) Une mairie seulement **endommagée** (vitres, toit, façade) sert comme avant : comme tout bâtiment, elle garde sa capacité tant qu'elle est debout ([B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)).
- (2026-12-26, recommandation adoptée par défaut, révisable) Un blessé de guerre qui se tient près d'une mairie reprise est logé chez l'habitant, sans ordre, et y mange et boit comme un colon ([A-18](../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- On libère la commune : elle est libérée si au moins 10 colons habitent sa mairie et qu'aucun zombie ne se trouve sur sa surface (abandonné le 2026-12-12).
- Couleurs en vue dézoomée : rouge (zombie), jaune (contestée), bleu (libérée) (abandonné le 2026-12-12).
- État = fonction de la situation : moins de 10 colons dans la mairie → rouge ; sinon un zombie sur la surface → jaune ; sinon bleu (abandonné le 2026-12-12).
- (2026-12-12) **Vue contrôle** de la carte : la carte est découpée par commune, chaque surface opaque de la couleur de son état : **rouge** s'il reste des zombies, sinon **jaune** s'il reste des cadavres, **vert** sans zombie ni cadavre et la mairie reprise. Une **étiquette** par commune : son nom, ses zombies en vie et ses cadavres restants.
- Un zombie arrivé par migration entre tiles inertes compte.
- Paris, Lyon, Marseille : chaque mairie d'arrondissement est rattachée à son arrondissement par sa position (dans son polygone), son code INSEE étant celui de la commune (P-07).
- (2026-12-08, recommandation adoptée par défaut, révisable) La mairie garde aussi les **Matériaux de construction** : les chantiers à moins de 300 m (portée des matériaux), même hors de son rayon, y prennent les leurs, comme à tout dépôt.
- (2026-12-25, recommandations adoptées par défaut, révisables) La mairie sert les soldats et les chantiers avant les colons, et les colons les plus pressés d'abord ; reprise, elle le reste tant qu'aucun zombie n'y vient ([A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).

## Questions ouvertes

Voir [P-05](https://github.com/labatailledefrance/prototypes/blob/main/p05-civils/README.md#questions-ouvertes).

- (2026-12-12) Une commune sans zombie ni cadavre dont la mairie n'est pas reprise (outre-mer, Ouessant, commune vidée sans y être allé) : verte ou jaune ? En attendant, jaune (la mairie reste à reprendre), sauf l'outre-mer et Ouessant, verts dès le début (recommandation à confirmer).
