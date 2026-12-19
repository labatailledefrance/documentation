# Constructions (ébauche)

Liste préliminaire des constructions possibles. Les coûts sont qualitatifs (faible / moyen / élevé) ; les quantités seront définies dans le mod `base`, en tests de jeu ([D-06](../../OPEN-PROBLEMS.md#d-06--équilibrage)). Les ressources citées sont définies dans [RESOURCES.md](../resources/RESOURCES.md).

Bâtisseurs possibles : [sapeurs](../units/infanterie/sapeur.md), engins du génie ([EBG](../units/vehicules-lourds/genie/ebg.md), [EGAME](../units/vehicules-lourds/genie/egame.md)…), [ouvriers](../units/soutien/equipes-genie-civil.md) ; **toute l'infanterie** pour les tentes, les filets de camouflage, les murs de sacs de sable, les **réseaux de barbelés** et les **chevaux de frise** (2026-12-13) ; le reste demande le génie (sapeurs, ouvriers, engins) ou les bâtisseurs du tableau.

----

## Obstacles et défenses

| Construction | Matériaux | Bâtisseurs | Coût | Notes |
|---|---|---|---|---|
| Réseau de barbelés | Barbelés et piquets | Infanterie, sapeurs, ouvriers | Faible | Ralentit sans arrêter. |
| Chevaux de frise | Acier ou bois | Infanterie, sapeurs, ouvriers | Faible | Mobile, réutilisable. |
| Mur de sacs de sable | Sacs, terre ou sable | Sapeurs, ouvriers, infanterie | Faible | Protège les tireurs. |
| Bastion de gabions (type HESCO) | Gabions, terre | Sapeurs avec engin | Moyen | Mur rapide et solide. |
| Mur en béton préfabriqué | Blocs de béton | Engins de levage | Élevé | Durable ; nécessite des camions et une grue. |
| Fossé | — | EGAME, EBG, ouvriers | Moyen | Canalise les hordes ; consomme du carburant pour les engins. Modifie le relief ([B-05](../../OPEN-PROBLEMS.md#b-05--destructions-et-modifications-du-terrain)). |
| Talus / merlon | Terre | EGAME, EBG | Moyen | Souvent combiné au fossé. Modifie le relief (B-05). |
| Comblement de cratère | Terre | EGAME, EBG, sapeurs ; régiment de chemin de fer seul sur une voie ferrée, avec ses propres engins | Faible | Rouvre une chaussée, une voie ferrée ou une piste coupée par un cratère (B-05). |
| Barricade d'épaves | Véhicules épaves | EBG, dépanneurs | Faible | Utilise les épaves des routes. |
| Champ de mines / pièges | Mines et pièges, explosifs | Sapeurs | Moyen | Usage unique. |
| Poste de tir surélevé / tour de guet | Bois ou acier | Sapeurs, ouvriers | Moyen | Améliore la vue des tireurs. |
| Éclairage de périmètre | Projecteurs, électricité | Ouvriers (électriciens) | Moyen | Consomme de l'énergie. |

## Franchissement et circulation

| Construction | Matériaux | Bâtisseurs | Coût | Notes |
|---|---|---|---|---|
| Pont d'assaut | Travures | [SPRAT](../units/vehicules-lourds/genie/sprat.md) | Moyen | Pose et récupération rapides. Sur un pont détruit, il rouvre la route ; ailleurs, il crée une nouvelle traversée du réseau routier ([A-07](../../OPEN-PROBLEMS.md#a-07--recherche-de-chemin)). |
| Pont flottant / bac | Modules flottants | [PFM](../units/vehicules-lourds/genie/pfm.md) | Élevé | Grands cours d'eau. |
| Réparation de route ou de pont | Matériaux de construction | Ouvriers, engins | Variable | Rouvre un axe logistique. |
| Déblaiement d'itinéraire | — | EBG, EGAME, dépanneurs | Moyen | Dégage les épaves. |
| Zone de poser hélicoptère | Balisage | Sapeurs | Faible | Doit être sécurisée. |
| Piste sommaire | Terre compactée, matériaux | Engins, ouvriers | Élevé | Pour A400M et C-130. |

## Logistique et soutien

| Construction | Matériaux | Bâtisseurs | Coût | Notes |
|---|---|---|---|---|
| Dépôt de carburant | Citernes souples ou fixes | Sapeurs, ouvriers | Moyen | Cible sensible (incendie). Les aéronefs posés et les véhicules à l'arrêt à sa portée y font le plein seuls ([SYSTEMES](../systemes/SYSTEMES.md#véhicules)). Capacité après la beta 1. |
| Dépôt de munitions | Conteneurs maritimes 20 pieds, merlons | Sapeurs, ouvriers | Moyen | Doit être protégé et éloigné. Les unités à l'arrêt à sa portée y refont seules leurs munitions jusqu'à leur dotation ([SYSTEMES](../systemes/SYSTEMES.md#cargaison-et-logistique)). Capacité après la beta 1. |
| Atelier de maintenance | Hangar, outillage, pièces détachées | Ouvriers | Élevé | Répare les véhicules, comme une [base militaire](../locations/bases-militaires.md) reprise. |
| Hôpital de campagne | Tentes et filets de camouflage ou Conteneurs maritimes 20 pieds, matériel médical | Personnel de santé, ouvriers | Élevé | Voir [hôpital de campagne](../units/soutien/hopital-de-campagne.md). |
| Tente | Tentes et filets de camouflage | Infanterie | Faible | Tente militaire d'une base ; ferme le passage comme les autres constructions. |
| Filet de camouflage | Tentes et filets de camouflage | Infanterie | Faible | **Franchissable** et sans coupure de vue au sol : on le pose par-dessus des véhicules garés, des hélicoptères posés ou une autre construction ; il les cache d'en haut, au rendu aussi (C-06 : pas de transparence). |
| Emplacement d'avion | Matériaux de construction | Sapeurs | Moyen | Aire où stationne un avion, rattachée à la piste en dur la plus proche à la pose (refusée sans piste à portée). **Franchissable** et sans coupure de vue. Gabarit chasseur ; un avion n'y stationne que s'il est de ce gabarit. Voir [bases aériennes](../locations/bases-aeriennes.md#décisions). |
| Emplacement d'avion gros porteur | Matériaux de construction | Sapeurs | Élevé | Comme l'emplacement d'avion, pour un avion de transport (A400M, 48 × 46 m) ; un petit avion peut y stationner, pas l'inverse (2026-12-04). |
| Abri modulaire | Conteneurs maritimes 20 pieds | Sapeurs, engin de levage | Moyen | Conteneur aménagé (bureau, poste de commandement). |
| Groupe électrogène | Groupe, carburant | Ouvriers (électriciens) | Moyen | Consomme du gazole. |
| Conteneur maritime posé | Conteneurs maritimes 20 pieds ou 40 pieds | Sapeurs, engin de levage | Faible | Abri, stockage, logement, élément de mur ; empilable sur deux niveaux. |
| Point de contrôle | Barrières, sacs de sable | Sapeurs, gendarmerie | Faible | Filtre les entrées d'une zone. |
| Point de traitement de l'eau | Matériel de purification | Ouvriers | Moyen | Produit de l'eau potable. |
| Fosse commune | — | EGAME, EBG (génie, brigade d'évacuation des corps) | Moyen | Reçoit les corps ; capacité limitée ; consomme du carburant pour les engins ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)). |
| Site d'incinération | Bois | Équipes sanitaires, brigade d'évacuation des corps, ouvriers | Faible | Brûle les corps ; consomme du bois. Ne se remplit jamais, mais sa fumée attire les zombies et le moral en souffre plus qu'avec une fosse. **Un par commune au plus** ; les équipes sanitaires qu'on y affecte (clic droit) y portent seules les corps (2026-12-12). |

## Infrastructures à remettre en service

Sites existants à reconquérir puis à remettre en route plutôt qu'à construire : intacts mais à l'arrêt, sauf là où la liste des dégâts initiaux les endommage ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)) :

- [Usines d'armement](../locations/usines-armement.md) (munitions, poudres, explosifs, missiles, blindés, navires, aéronefs, pièces détachées).
- [Raffineries et dépôts pétroliers](../locations/raffineries.md).
- [Hôpitaux](../locations/hopitaux.md).
- Centrales électriques : [CNPE](../locations/cnpe.md) et les 10 plus gros [barrages](../locations/barrages.md) (pas de centrales thermiques).
- Réseau d'eau potable ([usines d'eau potable](../locations/eau-potable.md)).
- [Ports](../locations/ports.md), [bases aériennes](../locations/bases-aeriennes.md) et aéroports, [gares](../locations/gares.md).
- Voies ferrées obstruées ou coupées : dégagées ou réparées par le seul régiment de chemin de fer ([gares](../locations/gares.md), [trains](../units/vehicules-lourds/trains.md)).
- [CTM de Rosnay](../locations/ctm-rosnay.md), seul centre de transmissions de la Marine en état de marche.
- Chaque lieu exige une garnison du génie pour être utilisable, sauf les gares (régiment de chemin de fer) et les ports (brigade portuaire) ([LOCATIONS.md](../locations/LOCATIONS.md#règles-communes)).

----

## Décisions

- Toutes les constructions et infrastructures ont une **barre de vie**, comme chaque bâtiment ordinaire de la carte. Les zombies, les tirs et le souffle des explosions, bombes et armes nucléaires (surpression contre des seuils par type au catalogue, pertes cumulées, 2026-12-17 et 2026-12-19) l'endommagent ; elles doivent être entretenues ou réparées. Une infrastructure endommagée mais pas détruite continue de fonctionner (un barrage produit tant qu'il n'est pas rompu).
- Les zombies endommagent les constructions. En s'entassant, ils peuvent aussi les franchir. Sans humain, ils ne les attaquent pas : une base abandonnée reste intacte et peut être reprise.
- Une construction peut être démontée : 25 % de ses matériaux sont récupérés.
- Le **dépôt de munitions** et le **dépôt de carburant** remplacent la **mairie** pour leur ressource : chaque bâtiment puise au dépôt construit le plus proche qui la garde, dans sa commune ou une commune voisine, sans transport simulé ; à défaut, à la mairie de sa commune ([mairies.md](../locations/mairies.md)). Le joueur choisit d'en construire ou non, par exemple quand la mairie est loin. Le stock ne passe pas tout seul de la mairie au dépôt : le joueur le transporte. Une commune voisine est une commune qui touche celle du bâtiment ; un dépôt vide ou occupé par des zombies est sauté, au profit du suivant, puis de la mairie. Les autres ressources des colons (vivres, eau potable, médicaments, vêtements chauds, couvertures) restent à la mairie.
- (abandonnée le 2026-12-13) Le temps de construction ne dépend pas du nombre de bâtisseurs, mais chaque construction exige un nombre minimum de bâtisseurs (à définir par construction). Remplacée par *Bâtisseurs en plus*, plus bas.
- Un bâtiment effondré laisse des **gravats** : infranchissables pour les humains et les véhicules, ils doivent être dégagés par le génie avant de construire ou de passer. Les zombies les franchissent en s'entassant, comme un mur (coût de franchissement élevé). Les **arbres abattus** par un souffle (de toute explosion depuis le 2026-12-19) en sont l'équivalent (2026-12-17, [G-05](../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)).
- On peut construire **n'importe où**, y compris sous le feu et au contact des zombies, à ses risques (sauf l'emplacement d'avion, refusé sans piste en dur à portée). Mais on ne construit **ni sur des zombies, ni sur des corps** : la place doit d'abord être dégagée ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- Chaque obstacle a un **coût de franchissement** propre dans le chemin des zombies : faible pour des barbelés, élevé pour un mur ([A-05](../../OPEN-PROBLEMS.md#a-05--entassement-et-franchissement-dobstacles)). Valeurs à fixer à l'équilibrage.
- **Pose d'un élément** (2026-12-02, maquette validée le 2026-12-01 ; complétée le 2026-12-13 par la *Pose en ligne* et les *Plans*, plus bas) : on pose un élément (une cellule HESCO, un mur Bremer, un conteneur), ou une ligne d'un glisser. Le fantôme s'**accroche** au côté d'un élément voisin (bout à bout ou flanc contre flanc, au même cap) ou **dessus** s'il s'empile (HESCO et conteneurs : deux niveaux) ; Alt le pose librement, R le fait pivoter d'un seizième de tour. Le coût est détaillé en quantités, avec le stock des dépôts à portée.
- **Chantier** (2026-12-02, recommandation adoptée par défaut, révisable) : poser un élément crée un chantier, avec ou sans unité choisie (le seul ordre possible sans unité). Le serveur le refuse hors des terres où l'on marche, dans l'eau, sur une autre construction du même niveau, sans l'élément du dessous, ou, pour un emplacement d'avion, sans piste en dur à portée. Les unités choisies qui savent le bâtir vont **bâtir** sa zone.
- **Bâtir une zone** (2026-12-02, même recommandation) : l'ordre Bâtir (clic droit sur un chantier) est un état désiré : la zone (60 m autour du point ; pour une ligne ou un plan posé avec ses bâtisseurs, un disque qui la couvre entière, voir *Précisions*) bâtie. Chaque bâtisseur y choisit lui-même un chantier ouvert, d'abord un chantier commencé qui n'a pas encore son minimum de bâtisseurs, puis un qui n'en a pas encore le double, puis un chantier vide, enfin, tous au double, le plus proche, sans rien y ajouter ; le plus proche à chaque fois (2026-12-13 : au-delà du double, un bâtisseur n'ajoute rien ; jamais un bâtisseur seul sur un chantier quand un autre peut l'employer), et travaille au bord de son emprise ; le chantier fini, il passe au suivant. Un chantier posé plus tard dans la zone est repris sans nouvel ordre.
- **Matériaux et travail** (2026-12-02, même recommandation) : quand ses bâtisseurs sont là, le chantier prend ses matériaux à un dépôt ou un véhicule logistique à l'arrêt à moins de 300 m (voir *Portée des matériaux*) ; sinon, il attend une livraison. Le travail avance tant qu'il a son minimum de bâtisseurs à pied d'œuvre, tous ses matériaux, une emprise libre (ni zombie, ni corps, ni véhicule immobilisé, ni aéronef posé ; les autres unités s'écartent seules depuis le 2026-12-13) et l'élément du dessous bâti.
- **Portée des matériaux** (2026-12-11, recommandation adoptée ; portée fixée le 2026-12-13) : le chantier prend ses matériaux à **tout dépôt à moins de 300 m**, ou à un véhicule logistique à l'arrêt à cette distance, **même hors du rayon de ce dépôt** : les bâtisseurs les portent. Cette **portée des matériaux** est un champ à part du catalogue, par type de construction (mod `base`), distinct des autres portées (rattachement d'un emplacement d'avion, recherche des équipes d'un incinérateur, rayon d'un dépôt). Constat de la recette de la démo Roscanvel : un tas déchargé quelques mètres trop loin laissait le chantier attendre sans fin, le tas visible à côté.
- **Bâtie** (2026-12-02, même recommandation) : une construction ferme le passage des humains, des véhicules et des zombies sur les cases de 2 m que touche son emprise ([B-05](../../OPEN-PROBLEMS.md#b-05--destructions-et-modifications-du-terrain)). Plus haute que l'œil (1,8 m), elle coupe aussi la vue : on tire par-dessus un mur de HESCO, pas par-dessus un conteneur ni deux HESCO empilés. Exceptions : le **filet de camouflage** et l'**emplacement d'avion** (voir plus bas).
- **Remblai** (2026-12-02, même recommandation) : sur une pente, l'élément repose sur un remblai de terre, de son coin le plus haut au sol ; la terre se prend sur place. Le volume est montré au joueur ; il ne coûte pas encore de temps (le serveur ne connaît pas encore le relief).
- **Constructions au départ** (2026-12-03) : le scénario peut poser des constructions **déjà bâties** (type, position, cap, empilement), sans coût ni chantier, avec l'éditeur de scénario ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)). Les **tentes, abris modulaires, filets de camouflage et sacs de sable** d'une base sont des constructions comme les autres (logistique et soutien, ou obstacles et défenses), avec leur modèle 3D, que le joueur peut aussi bâtir : pas de genre « décor » à part.
- **Tentes, filets et abris** (2026-12-03) : **un élément par modèle**, en logistique et soutien : **Tente**, **Filet de camouflage** et **Abri modulaire** (un conteneur aménagé) ; l'**hôpital de campagne** reste une construction à part. Tentes et filets se bâtissent avec la ressource **Tentes et filets de camouflage**, par **toute l'infanterie**. Le **filet** est **franchissable** et ne coupe pas la vue au sol : on gare des véhicules et on pose des hélicoptères dessous, il les cache d'en haut. La **tente** ferme le passage comme les autres constructions. Leurs modèles sont en priorité 1 ([ASSETS](../assets/ASSETS.md#6-constructions)).
- **Dépôts et hôpitaux bâtis au départ** (2026-12-03) : un dépôt de carburant ou de munitions posé par le scénario est une construction qui **porte ses stocks** ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)) ; sa **portée** (rayon où l'on puise) est fixée **par type** au catalogue ; les hôpitaux de campagne de la [FOB Ouessant](../locations/fob-ouessant.md) aussi sont des constructions bâties au départ, avec leur modèle et leur barre de vie.
- **Logements et cuisine** (2026-12-03) : ce ne sont pas des constructions à part, mais des **usages** d'une Tente ou d'un Abri modulaire (loger des civils et des ouvriers, nourrir soldats et ouvriers).
- **Filet par-dessus** (2026-12-03) : le filet se pose par-dessus des véhicules garés, des hélicoptères posés ou une autre construction, sans fermer le passage ; son chantier accepte des unités dans son emprise. Au rendu, il reste opaque et cache ce qui est dessous ([C-06](../../OPEN-PROBLEMS.md#c-06--lisibilité-en-ville) : une unité cachée l'est).
- **Constructions du scénario sur une case occupée** (2026-12-03) : une construction du scénario posée sur une case occupée (bâtiment, eau, autre construction sans accroche valable) est **refusée au démarrage du serveur**, avec un message qui la désigne (validation stricte, [E-02](../../OPEN-PROBLEMS.md#e-02--format-des-données)). Elle n'est jamais décalée : cela casserait ses accroches. L'éditeur de scénario la montre **en rouge** avant d'enregistrer ; il enregistre quand même, en avertissant, mais refuse de poser un nouvel élément en rouge. La vérification se fait au démarrage avec une publication de tiles et dans l'éditeur ; la CI ne charge pas de tiles.
- **Emplacement d'avion** (2026-12-04, demande de l'utilisateur) : construction de soutien où stationne un avion ; **Matériaux de construction**, bâtie par les **sapeurs**, coût moyen ; **franchissable** et sans coupure de vue, comme le filet ; rattachée **à la pose** à la piste en dur la plus proche, à une portée fixée au catalogue, et refusée sans piste à portée ; elle ne change jamais de piste. Gabarit chasseur ; l'emplacement gros porteur accueille aussi les chasseurs, pas l'inverse (gabarit sur l'emplacement et sur l'avion, 2026-12-05) ; modèle fait par le projet (dalle et marquage au sol). Ses règles d'usage : [bases aériennes](../locations/bases-aeriennes.md#décisions).
- **Beta 1, simplifications** : les sapeurs bâtissent seuls HESCO, murs Bremer et conteneurs, sans engin du génie ni engin de levage, qui viendront avec leurs véhicules ; pas encore de barre de vie, de franchissement par entassement ni de démontage.
- **Plateforme de largage lourd** (2026-12-08, recommandation adoptée par défaut, révisable) : pas une construction qu'on bâtit, mais un **dépôt au sol** né d'un largage d'A400M ([SYSTEMES](../systemes/SYSTEMES.md#largages)) ; elle ferme le passage de son emprise sans couper la vue ; vidée, elle reste en **décor**, sans rôle de dépôt.
- **Incinérateur** (2026-12-12) : **un par commune au plus** : un second chantier d'incinérateur dans la même commune est refusé. Les [équipes sanitaires](../units/soutien/equipes-sanitaires.md) affectées par clic droit à un incinérateur vont chercher seules les corps, le plus proche d'abord, et les y brûlent ; avec un camion affecté, elles le chargent au maximum avant de revenir ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).

- **Construire sans peine** (2026-12-13, recommandations adoptées en bloc) : les joueurs trouvaient la construction trop difficile. Constat : un mur de vingt cellules HESCO avec un groupe du génie demandait vingt clics, vingt gabions à amener soi-même par Charger et Décharger, plus d'une heure de temps réel, et ses blocages ne se voyaient qu'à une petite étiquette. Décisions :
  - **Pose en ligne** : en affichage Construction, **glisser** le bouton gauche trace une ligne d'éléments accrochés bout à bout ou flanc contre flanc (voir *Précisions*), avec leur fantôme ; **Maj** pose la ligne au **niveau du dessus** (sur les éléments du même type déjà posés). Toute la ligne part en **un seul ordre**, de 128 éléments au plus (au-delà, en plusieurs) ; le serveur juge chaque élément seul et dit lesquels il refuse.
  - **Plans** (après la pose en ligne) : un plan (poste de combat, FOB) est un **groupe de constructions** au format des constructions du scénario, **enregistré depuis l'éditeur** de scénario dans un mod, envoyé dans le catalogue ; le joueur le pose **d'un coup**, pivoté avec R. Chaque élément devient un chantier.
  - **Durées** divisées par **quatre à cinq** (valeurs dans le mod `base`, D-06).
  - **Bâtisseurs en plus** : la vitesse du chantier est **proportionnelle** au nombre de bâtisseurs à pied d'œuvre, du minimum (vitesse normale) **jusqu'au double du minimum** (deux fois plus vite) ; au-delà, ils n'ajoutent rien. Le minimum reste exigé pour que le travail avance.
  - **Portée des matériaux** : **300 m** (voir plus haut).
  - **Approvisionner les chantiers de cette zone** (60 m autour du point, comme Bâtir) : **ordre permanent** des véhicules logistiques ([camions logistiques](../units/vehicules-legers/camions-logistiques.md), [D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)) : le camion charge ce qui manque aux chantiers de la zone au dépôt le plus proche qui l'a, le livre, et recommence ; l'ordre **prend fin** quand plus aucun chantier de la zone n'attend de matériaux, et le camion tient sur place.
  - **Emprise dégagée** : les **unités** qui se trouvent dans l'emprise d'un chantier **s'en écartent seules** (un réflexe, [D-02](../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)), sauf sous un filet de camouflage, dont le chantier accepte des unités ; les **zombies** et les **corps** la bloquent toujours ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)), ainsi qu'un **véhicule immobilisé** (à sec) ou un **aéronef posé**, qui restent (voir *Précisions*).
  - **Chantier bloqué** : un chantier qui n'avance plus depuis **2 minutes** alors que des bâtisseurs y sont affectés produit une **alerte commune** ([D-04](../../OPEN-PROBLEMS.md#d-04--alertes-et-information)), sauf un chantier qui attend que l'élément du dessous soit bâti ; un clic y emmène la caméra. Chaque chantier bloqué montre au-dessus de lui un **pictogramme** de la cause (matériaux, bâtisseurs, emprise occupée) ; l'affichage Construction liste les chantiers à moins de 2 km du centre de la vue, les bloqués d'abord, et le **total de ce qui leur manque**.
  - **Infanterie** : toute l'infanterie bâtit aussi les **réseaux de barbelés** et les **chevaux de frise** ; le reste demande le génie (sapeurs, ouvriers, engins) ou les bâtisseurs du tableau.
- **Constat** (2026-12-13, mesure sur les tiles d'Ouessant, sans zombie, pilote du serveur à ×16) : un groupe du génie (sept sapeurs), un GBC 180 et un dépôt de gabions à 200 m. Un mur de 20 cellules HESCO part d'un seul ordre (aucun refus) et se bâtit avec trois ordres (pose, Bâtir, Approvisionner) en **18,6 min de jeu**, marche des sapeurs comprise, sans autre intervention ; un VBL garé sur le tracé s'en écarte seul en 2 s. Le même mur à 900 m du dépôt : le camion y livre les 20 gabions en un voyage, 3 min après la pose, puis s'arrête seul ; mur bâti en 26,9 min, dont 9 min de marche des sapeurs. Quatre murs Bremer sans béton à portée : alerte « chantier bloqué » 2 min après l'arrivée des sapeurs. Premier essai : avec sept sapeurs, le septième ouvrait seul un quatrième chantier, sous son minimum, et déclenchait une fausse alerte ; d'où le choix des bâtisseurs (*Bâtir une zone*, plus haut).
- **Précisions** (2026-12-13, recommandations adoptées) :
  - **Ligne en travers** : comme dans l'éditeur, la ligne suit l'axe de l'élément (bout à bout) ou va **flanc contre flanc** en travers, selon le sens du glisser.
  - **Zone d'une pose** : les bâtisseurs choisis avec une ligne ou un plan reçoivent une zone qui la **couvre entière** : un disque centré sur ses éléments, de 60 m de rayon au moins.
  - **Taille d'un ordre** : une pose porte **128 éléments** au plus ; un plan plus grand part en plusieurs ordres, dans l'ordre de ses éléments.
  - **Bâtisseurs en surplus** : quand tous les chantiers ouverts de la zone ont le double de leur minimum, un bâtisseur de plus rejoint quand même le plus proche, sans rien y ajouter ; il prend la relève quand un chantier s'achève.
  - **Emprise occupée par ce qui ne bouge pas** : un véhicule immobilisé (à sec) reste dans l'emprise et bloque le chantier (pictogramme « emprise occupée »). (abandonné le même jour) Un aéronef posé ne comptait pas, le chantier avançait : bâti, il l'aurait enfermé. Un **aéronef posé** bloque donc lui aussi le chantier, qui attend son départ.
  - **Élément du dessus** : un chantier qui attend que celui du dessous soit bâti n'est pas ouvert ; il ne produit **pas d'alerte** « chantier bloqué ».
  - **Lignes longues** : une ligne de plus de 128 éléments part en **plusieurs ordres**, comme un plan.
  - **Une pose, une zone** : une pose découpée en plusieurs ordres donne aux bâtisseurs choisis **une seule zone**, qui couvre toute la pose (et non celle de la dernière part, qui remplacerait les autres).
  - **Clic droit sur un chantier d'une pose** : Bâtir et Approvisionner prennent la **zone de toute la pose** (le serveur retient la pose de chaque chantier), et non 60 m autour du point.
  - **Liste des chantiers** (affichage Construction) : ceux à moins de 2 km du centre de la vue, les bloqués d'abord ; le total de ce qui manque porte sur cette liste.

## Questions ouvertes

- Les engins (EBG, EGAME, engin de levage) sont-ils exigés, ou seulement plus rapides ? (Recommandation : exigés pour le Bremer et les conteneurs, plus rapides pour le HESCO.)
- Le remblai doit-il allonger le chantier (et consommer du carburant d'engin) selon son volume ?
- Quantités des dépôts : à régler en tests de jeu (D-06).
