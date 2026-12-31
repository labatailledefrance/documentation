# Unités

Index des unités jouables, tirées de l'arsenal français réel des années 2030. Chaque unité a sa propre fiche (versions, armement, équipement, besoins logistiques…).

Documents liés :

- [RESOURCES.md](../resources/RESOURCES.md) : ressources citées dans les fiches.
- [SYSTEMES.md](../systemes/SYSTEMES.md) : règles de simulation transverses.
- [ZOMBIES.md](../zombies/ZOMBIES.md) : comportement des zombies.
- [CONSTRUCTIONS.md](../constructions/CONSTRUCTIONS.md) : constructions possibles (ébauche).

Les statistiques chiffrées seront définies plus tard, dans le catalogue TOML de `beta1-server` qui met ces fiches en œuvre ([E-02](../../OPEN-PROBLEMS.md#e-02--format-des-données)) ; les fiches restent la conception et utilisent des niveaux qualitatifs (faible / moyen / élevé).

----

## Légende

Aucune unité n'est pilotée manuellement (voir [Pas de pilotage manuel](#pas-de-pilotage-manuel)). La légende indique le type d'ordres :

- **[O]** : ordres d'unité : le joueur donne une destination ou une mission ; l'unité, même seule, choisit son chemin et ses cibles.
- **[A]** : ordres de trajectoire (aéronefs, navires) : waypoints, patrouilles, axes de frappe ; pour les hélicoptères, aller se poser (au sol ou sur un navire à pont d'envol), vol stationnaire, débarquer ; pour les avions, décoller, et se poser sur une piste désignée qui a un emplacement libre de son gabarit (voir ci-dessous).

----

## Décisions de conception

### Contenu

Chaque version de chaque véhicule est incluse. Les bâtiments de la Marine sont nommés individuellement.

### Granularité

Un véhicule est un contenant : chaque membre d'équipage et chaque passager est un soldat individuel, commandable une fois descendu. Un Griffon, c'est un pilote, un chef d'engin et 8 fantassins, chacun avec sa propre fiche d'infanterie. Beta 1 : l'équipage est implicite, seuls les passagers sont des soldats ([SYSTEMES](../systemes/SYSTEMES.md#véhicules)). Chaque véhicule qui a un modèle 3D entre dans le jeu ; un véhicule terrestre est un type d'unité avec une motorisation (2026-12-01).

### Armes de l'infanterie

- **Pas d'arme de secours** en beta 1 (2026-12-10, décision de l'utilisateur) : une unité ne change pas d'arme selon la distance ; les pistolets (Glock 17, 9×19 mm) que citent les fiches ne sont pas simulés ([SYSTEMES](../systemes/SYSTEMES.md#combat)).

### Pas de pilotage manuel

- **Décision** : le joueur **ne pilote aucune unité** : pas de conduite d'un véhicule au clavier ou à la manette, pas de vue à la première ou à la troisième personne. Il peut toujours **commander une unité individuelle** (un soldat, un char, un drone MALE) en lui donnant des ordres, que l'unité exécute seule ([D-02](../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)).
- **Décision** : **pas de micro-management**. Le joueur ne désigne **ni cible ni zone de tir** à une unité : l'unité connaît mieux sa situation que lui, et **engage ce qu'elle veut**.
- **Exceptions** : les **missions de feu à distance** et les **destructions** sont des ordres du joueur ([SYSTEMES](../systemes/SYSTEMES.md#appuis-feux)) :
  - artillerie ([CAESAR](vehicules-lourds/caesar.md), [LRU](vehicules-lourds/lru.md)) sur une **zone désignée par le joueur** ;
  - **axes de frappe** des aéronefs ; **appui-feu naval** sur une zone côtière ; l'**appui-feu à la demande** est demandé par le joueur ;
  - **destruction d'une infrastructure précise** (pont, rails, bâtiment) : toujours un ordre du joueur, **jamais une décision de l'unité** ;
  - **frappe nucléaire** et **frappe sur un barrage** : cible désignée par le joueur, puis soumise au vote.
- **Décision** : **un seul ordre à la fois** : pas de file d'ordres. Un nouvel ordre remplace le précédent. Comptent pour un seul ordre : un trajet par waypoints, une patrouille, une **livraison** (charger en A, aller, décharger en B), un ordre permanent ([SYSTEMES](../systemes/SYSTEMES.md#cargaison-et-logistique)). **Exception** : un SNLE peut mener plusieurs tirs nucléaires en parallèle, sur plusieurs cibles.
- **Décision** : un **ordre de formation** (donné à un groupe, une section, une compagnie choisis entiers : touche E) **remplace l'ordre en cours** de toutes ses unités, même donné plus bas, par les ordres issus de sa décomposition par l'IA du chef (voir *Chaîne de commandement et IA*) ; un ordre donné au chef seul ne vaut que pour lui.
- **Décision** : une unité **sans ordre tient sa position et se défend** ; dans l'emprise d'un chantier, elle s'en écarte d'abord (réflexe, 2026-12-13, [D-02](../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)).
- **Pourquoi** : le serveur reçoit des **ordres ponctuels** plutôt qu'un flux continu d'entrées, sensible à la latence ; et, sans verrou, plusieurs joueurs ne se disputent pas le volant d'une même unité ([H-03](../../OPEN-PROBLEMS.md#h-03--commandement-partagé)).

### Chaîne de commandement et IA

- **Échelons réels** : équipe, groupe, section, compagnie, régiment ; bâtiment, groupe naval ; patrouille aérienne. La brigade et au-dessus ne sont pas commandables. À terre, décrits dans le catalogue ; à la mer et en vol, composés par le scénario et les joueurs ([D-01](../../OPEN-PROBLEMS.md#d-01--du-soldat-à-larmée)).
- Un ordre donné à un échelon est **décomposé par l'IA du chef** en ordres aux échelons inférieurs (beta 1 : dispositif pour rejoindre un point, la consigne telle quelle à toutes les unités sinon). Si le chef est tué, le premier vivant de l'ordre de commandement (membres directs par rang, puis subordonnées dans l'ordre) prend le relais. Un ordre donné plus bas, ou un réflexe, tient jusqu'au prochain ordre donné au-dessus ; le chef ne repasse que quand on lui rattache une unité ou une formation.
- Les joueurs peuvent **détacher ou rattacher** des unités : c'est un ordre comme un autre (révisable).
- **Organigramme au catalogue** (2026-12-14) : un modèle par organisation (groupe de combat, section, compagnie, régiment : membres directs dans l'ordre de commandement, subordonnées d'un échelon plus petit, écart du dispositif) ; le scénario pose des formations entières. Pour `Rejoindre`, le chef place ses subordonnées en **dispositif** face à la marche ; les autres consignes vont à toutes ses unités. Un ordre donné plus bas (ou un réflexe) rend l'unité **propre** : son chef ne la touche plus jusqu'au prochain ordre donné au-dessus. Au client, la touche **E** choisit l'échelon au-dessus ([D-01](../../OPEN-PROBLEMS.md#d-01--du-soldat-à-larmée)).
- **IA** : un ordre est un **état désiré**, que l'unité poursuit par une boucle de réconciliation ; ses **réflexes** (riposter, se mettre à couvert, se replier, se ravitailler) sont choisis par des scores d'utilité et suspendent l'ordre sans l'effacer. Premier réflexe codé : un groupe sans ordre, chargé par plus de zombies qu'il n'a de membres, s'abrite dans un véhicule ou un bâtiment proche. Les seuils (repli, munitions basses, pertes) sont des données du catalogue, par type d'unité (munitions basses : une part de la dotation, arme par arme) ([D-02](../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies), révisable).

### Météo et nuit

Règles transverses, valables pour toutes les fiches ([SYSTEMES](../systemes/SYSTEMES.md#météo-et-marées)) :

- **Aéronefs** : le plafond et la visibilité limitent frappes, largages, drones et appui aérien ; chaque type a le plafond qu'il lui faut. Trop bas, l'aéronef garde son ordre et attend.
- **Navires** : au-delà d'un état de la mer donné, ni débarquement sur plage, ni petites embarcations, ni appontage d'hélicoptère ; l'ordre attend que la mer tombe.
- **Véhicules** : la pluie les ralentit hors route, les roues bien plus que les chenilles ; neige et verglas les ralentissent tous sur route.
- **Nuit** : seules les unités dont la fiche cite une **vision nocturne** ou une optique de nuit voient normalement ; les autres voient moins loin, et ne visent pas plus loin qu'elles ne voient. Le brouillard voile la vue de toutes.

### Contrôle des unités aériennes (et navales)

Le joueur ne pilote pas les aéronefs. Il leur donne des ordres :

- **Aller se poser** au plus près d'un point (hélicoptères) : sur la zone dégagée la plus proche, assez large pour le rotor ; à défaut, vol stationnaire au-dessus. Posé, l'ordre est rempli (2026-12-01, [NH90](aerien/nh90-caiman.md#décisions)). Sur un **navire à pont d'envol**, un clic droit l'y envoie : il prend un spot libre, suit le navire et s'y ravitaille (2026-12-15, [PHA](naval/pha-mistral.md#décisions)).
- **Vol stationnaire** : un hélicoptère qui tient, en vol.
- **Avions** (2026-12-01, [Rafale](aerien/rafale.md#décisions)) : ils décollent et se posent sur une **piste en dur** assez longue, face au vent, et ne tiennent pas en l'air sur place (attente en cercle). **Axe de frappe** : le joueur trace une droite ; l'avion y largue toutes ses bombes, réparties régulièrement, puis rentre se poser d'où il est parti. **Chargements** (2026-12-18, [Rafale](aerien/rafale.md#décisions)) : un avion armé a des chargements au choix (presets) ; un clic sur lui ouvre son panneau d'armement, avec le stock à portée de chacun ; il en change posé, auprès d'un dépôt ou de la soute de son navire. Un avion **embarqué** (Rafale M) est catapulté du pont d'un porte-avions et y apponte. **Emplacements** (2026-12-04, [bases aériennes](../locations/bases-aeriennes.md#décisions)) : au sol, un avion stationne sur un emplacement rattaché à une piste et roule entre lui et la piste ; l'ordre « se poser » n'est accepté que vers une piste qui a un emplacement libre de son gabarit ; arrivé sans emplacement libre, il bloque la piste jusqu'à son départ, ou jusqu'à ce qu'un emplacement soit bâti sur sa piste.
- **Embarquer et débarquer** : clic droit sur un aéronef posé, les soldats choisis y montent ; posé, il débarque tous ses passagers à côté de lui, ou à bord du navire s'il est sur son pont ([SYSTEMES](../systemes/SYSTEMES.md#véhicules)).
- **Waypoints** : trajet point par point, une fois ou en boucle. Un aéronef survole les points et se pose au dernier (2026-12-26) ; les unités au sol et les navires en suivent aussi ([D-02](../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)).
- **Patrouilles stationnaires** : trajectoire précise au-dessus d'une zone (cercle, huit, hippodrome…).
- **Axes de frappe** : droite de longueur arbitraire le long de laquelle l'appareil tire, bombarde ou largue (parachutistes, matériel, eau). Il ne prend l'axe qu'**aligné dessus**, en amont du premier point ; arrivé à contre-sens, il va faire demi-tour plus en amont (2026-12-11). Le fret ne se largue qu'à l'aplomb de l'axe, sinon il refait un passage ([SYSTEMES.md](../systemes/SYSTEMES.md#largages)) ; en **navette de largage**, l'avion refait seul le même axe jusqu'à épuisement du dépôt (2026-12-15, [A400M](aerien/a400m.md#décisions)).

### Efficacité réaliste

Le manque de pertinence d'une grande partie de l'arsenal face aux zombies est voulu. Le joueur dispose des stocks réels (obus flèche pour les chars, missiles antichars, radars…), avec leur efficacité réelle. C'est à lui de s'adapter : fabriquer des munitions adaptées et les livrer sur place.

### Équipements sans effet en beta 1

Décision du 2026-12-14 : le **brouilleur**, la **détection des départs de coups**, les **contre-mesures** des aéronefs et le système de partage d'information **SCORPION** (terminal de partage de situation tactique compris) n'ont **aucun effet en jeu** dans la beta 1. Les zombies ne tirent pas, ne guident rien et ne communiquent pas : ces équipements n'ont rien à contrer. Les fiches les gardent dans **Équipement**, pour l'exactitude et pour plus tard. De même (2026-12-26, recommandation adoptée par défaut, révisable) pour le **radar** du Serval de lutte anti-drones, les **détecteurs NRBC** et l'équipement de **guerre électronique** : le véhicule est en jeu, pas son capteur.

### Logistique complète

Les unités non combattantes sont au cœur du jeu. Toute munition tirée doit avoir été produite, à partir de matières premières qu'il faut se procurer, puis livrée. Les ouvriers doivent être nourris. Sacrifier des civils aux zombies est possible ; le coût réel est la perte de main-d'œuvre.

### Classes d'itinéraire

- Chaque véhicule terrestre appartient à une **classe d'itinéraire** : véhicule léger, blindé à roues, camion, porte-char chargé, chenillé lourd ([P-09](https://github.com/labatailledefrance/prototypes/blob/main/p09-chemin-routier/README.md), [SYSTEMES](../systemes/SYSTEMES.md#véhicules)). Une classe regroupe les véhicules de masse, de gabarit et de motricité voisins ; on ne crée pas une classe par modèle (chaque classe coûte une métrique en mémoire). Liste révisable.
- Les fiches indiquent la classe dans **Mobilité**.

### Génie militaire et génie civil

Le génie militaire ([sapeurs](infanterie/sapeur.md)) et le génie civil ([équipes de génie civil](soutien/equipes-genie-civil.md)) ont les mêmes compétences de génie : remise en service des infrastructures (centrales nucléaires, notamment), garnison des lieux (CTM, centrales, bases aériennes) ([LOCATIONS.md](../locations/LOCATIONS.md#règles-communes)). Le génie militaire a en plus des compétences de combat. Les **gares** ne sont tenues que par le **régiment de chemin de fer**, qui seul répare les voies, et les **ports** (bases navales comprises) que par la **brigade portuaire** ; leurs soldats sont des sapeurs, sans fiche propre, qui ne comptent comme génie que pour ces lieux ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).

**Toute l'infanterie** bâtit les tentes, les filets de camouflage, les murs de sacs de sable, les réseaux de barbelés et les chevaux de frise (2026-12-13) ; les autres constructions demandent le génie ([CONSTRUCTIONS](../constructions/CONSTRUCTIONS.md), 2026-12-03).

### Pas de politique

La politique n'est pas simulée. L'arme nucléaire est utilisable comme une arme, sous ses propres conditions d'emploi, dont le **vote des joueurs** (voir [SYSTEMES.md](../systemes/SYSTEMES.md#dissuasion-nucléaire)).

----

## Infanterie (soldats individuels, tous [O])

- [Fusilier](infanterie/fusilier.md)
- [Chef de groupe](infanterie/chef-de-groupe.md)
- [Chef de section](infanterie/chef-de-section.md)
- [Commandant d'unité](infanterie/commandant-d-unite.md)
- [Chef de corps](infanterie/chef-de-corps.md)
- [Tireur de précision](infanterie/tireur-de-precision.md)
- [Tireur d'élite](infanterie/tireur-elite.md)
- [Mitrailleur](infanterie/mitrailleur.md)
- [Grenadier / antichar](infanterie/grenadier-antichar.md)
- [Spécialiste incendiaire](infanterie/specialiste-incendiaire.md)
- [Infirmier de combat](infanterie/infirmier.md)
- [Sapeur](infanterie/sapeur.md)
- [Opérateur radio / JTAC](infanterie/operateur-radio-jtac.md)
- [Télépilote](infanterie/telepilote.md)
- [Forces spéciales](infanterie/forces-speciales.md)
- [Légion étrangère](infanterie/legion-etrangere.md) (trait de régiment)

## Véhicules légers ([O])

- [VBL](vehicules-legers/vbl.md)
- [Serval](vehicules-legers/serval.md)
- [Griffon](vehicules-legers/griffon.md)
- [VBCI](vehicules-legers/vbci.md)
- [Jaguar](vehicules-legers/jaguar.md)
- [VCP](vehicules-legers/vcp.md)
- [PVP](vehicules-legers/pvp.md)
- [VT4 (VLTP-NP)](vehicules-legers/vt4.md)
- [VPS](vehicules-legers/vps.md)
- [Fardier, quad et moto](vehicules-legers/fardier-quad-moto.md)
- [Camions logistiques](vehicules-legers/camions-logistiques.md)
- [Véhicules civils récupérés](vehicules-legers/vehicules-civils.md)

## Véhicules lourds ([O])

- [Leclerc XLR](vehicules-lourds/leclerc.md)
- [CAESAR](vehicules-lourds/caesar.md)
- [LRU](vehicules-lourds/lru.md)
- [Crotale NG](vehicules-lourds/crotale-ng.md)
- [SAMP/T Mamba](vehicules-lourds/samp-t-mamba.md)
- [Dépanneurs et porte-chars](vehicules-lourds/depanneurs-porte-chars.md)
- [Trains](vehicules-lourds/trains.md)

### Génie

- [EBG](vehicules-lourds/genie/ebg.md)
- [SPRAT](vehicules-lourds/genie/sprat.md)
- [PFM](vehicules-lourds/genie/pfm.md)
- [SOUVIM](vehicules-lourds/genie/souvim.md)
- [Buffalo](vehicules-lourds/genie/buffalo.md)
- [EGAME](vehicules-lourds/genie/egame.md)

## Aérien ([A])

- [Tigre](aerien/tigre.md)
- [NH90 Caïman](aerien/nh90-caiman.md)
- [Caracal](aerien/caracal.md)
- [Gazelle](aerien/gazelle.md)
- [Guépard](aerien/guepard.md)
- [Rafale](aerien/rafale.md)
- [Mirage 2000](aerien/mirage-2000.md)
- [A400M](aerien/a400m.md)
- [C-130](aerien/c130.md)
- [Drones MALE (Reaper, Patroller)](aerien/drones-male.md)
- [Spy'Ranger](aerien/spyranger.md)
- [Canadair](aerien/canadair.md)
- [Dash 8 bombardier d'eau](aerien/dash8.md)

## Naval ([A])

- [PHA Mistral](naval/pha-mistral.md)
- [Charles de Gaulle](naval/charles-de-gaulle.md)
- [FREMM](naval/fremm.md)
- [FDI](naval/fdi.md)
- [BRF (ravitailleurs)](naval/brf.md)
- [Engins de débarquement](naval/engins-de-debarquement.md)
- [SNA Suffren](naval/sna-suffren.md)
- [SNLE Triomphant](naval/snle-triomphant.md)
- Navires civils réquisitionnés (flotte de transport, navires de colons : ferries, rouliers, porte-conteneurs, vraquiers, pétroliers, paquebots) : sans fiche, décrits dans le catalogue seulement ; le **ferry** et le **roulier** portent la force d'invasion (2026-12-15) ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)), puis du fret d'un port à l'autre ; le ferry va aussi chercher les colons outre-mer (2026-12-26, [A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)) ; deux rouliers vides attendent les importations devant la Martinique et La Réunion (2026-12-25, [D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)), avec depuis le 2026-12-26 deux **pétroliers**, un **porte-conteneurs**, un **vraquier** et un **paquebot**, chacun pour sa cargaison ([G-03](../../OPEN-PROBLEMS.md#g-03--importations)).
- [Chasseurs de mines](naval/chasseurs-de-mines.md)
- [Patrouilleurs et vedettes](naval/patrouilleurs.md)

## Soutien et civils

- [Gendarmerie et police](soutien/gendarmerie-police.md)
- [Sapeurs-pompiers](soutien/sapeurs-pompiers.md)
- [Équipes sanitaires](soutien/equipes-sanitaires.md)
- [Mécanicien](soutien/mecanicien.md)
- [Hôpital de campagne](soutien/hopital-de-campagne.md) (construction, pas une unité)
- [Civils](soutien/civils.md)
- [Milices](soutien/milices.md)
- [Équipes de génie civil](soutien/equipes-genie-civil.md)
