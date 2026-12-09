# Assets

Liste des assets (modèles 3D, animations, sons, icônes) à trouver pour le jeu, tirée des fiches de [UNITS.md](../units/UNITS.md), [CONSTRUCTIONS.md](../constructions/CONSTRUCTIONS.md), [ZOMBIES.md](../zombies/ZOMBIES.md), [LOCATIONS.md](../locations/LOCATIONS.md) et [RESOURCES.md](../resources/RESOURCES.md). Les fichiers eux-mêmes ne sont **jamais versionnés** : chaque asset du mod `base` est inscrit en source externe (source, auteur, licence, hash), ou en fichier fourni quand il ne se télécharge pas, au manifeste de [beta1-assets](https://github.com/labatailledefrance/beta1-assets), futur `assets.toml` de `base`, dont les outils le téléchargent et le convertissent ([F-03](../../OPEN-PROBLEMS.md#f-03--modding)) ([F-05](../../OPEN-PROBLEMS.md#f-05--licence)).

----

## Décisions

- **Pas de génération par IA** pour les modèles 3D : essai de TRELLIS (texte vers 3D) abandonné, résultat jugé trop laid ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)).
- Les assets viendront de **sources existantes**, ou seront **modélisés et rendus par le projet** dans Blender (arbres procéduraux, planches d'effets), sans IA, sous **CC-BY-SA-4.0** ; rendus par le Job `assets` à l'installation du chart, et refaits seulement quand leurs entrées changent ([F-03](../../OPEN-PROBLEMS.md#f-03--modding), 2026-12-01). Pour le mod `base`, toute source convient si l'asset est en **CC0-1.0, CC-BY-3.0, CC-BY-4.0, CC-BY-NC-4.0 ou OFL-1.1** (déjà utilisées : Sketchfab, poly.pizza, Poly Haven, OpenGameArt).
- **Direction artistique** (2026-12-01) : le **niveau de Project Zomboid** : modèles et arbres détaillés, textures peintes, proportions réalistes ; **pas de formes à facettes** ni de géométrie pauvre ; effets (feu, fumée, explosions) en planches animées, au niveau de Factorio. C'est le critère de choix de tout asset : il doit se mélanger aux autres sans détonner. Les bâtiments générés (façades dessinées par le shader, styles régionaux, B-02) suivent la même direction.
- **Passe pixel art** ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)) : **à revoir** (garder, adoucir ou retirer, 2026-12-01). Premiers assets intégrés à P-24 (Charles de Gaulle, Leclerc, Rafale, VBCI, personnages de Quaternius, textures de Poly Haven) : attributions dans le manifeste de [beta1-assets](https://github.com/labatailledefrance/beta1-assets) et son `ATTRIBUTIONS.md`.
- **Assets dans les mods** (2026-11-30, [F-03](../../OPEN-PROBLEMS.md#f-03--modding)) : chaque mod déclare ses assets dans un `assets.toml` (fichier du dossier ou source externe), avec leur licence ; le manifeste de `beta1-assets` deviendra l'`assets.toml` du mod `base`, en sources externes et fichiers fournis seulement (le projet ne redistribue rien), et `beta1-assets` gardera les outils de conversion. Les crédits du client sont générés depuis ces manifestes. La liste ci-dessous reste celle du mod `base`.
- **Modèles extraits de jeux commerciaux** (2026-12-04) : refusés, quelle que soit la licence affichée par celui qui les dépose (elle ne vaut rien) ; on regarde la page (tag « ripped », nom d'un jeu dans le titre, nomenclature interne). Écartés ainsi : un A400M (Turboprop Flight Simulator) et une AASM (War Thunder).
- **Modèles provisoires** (2026-12-09, décision de l'utilisateur) : un asset qui manque est remplacé, en attendant le vrai, par un modèle **provisoire** modélisé par script Blender ([blender/provisoires.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/provisoires.py) de beta1-assets), sans IA ni source (CC-BY-SA-4.0) : volumes simples aux dimensions réelles ou à celles de l'emprise du catalogue, et une texture qui le signale, un **damier magenta** et d'une teinte de la pièce. Navires en `modeles/vehicules/<nom>.p24v`, constructions en `modeles/constructions-provisoires.p24v` ; le vrai modèle trouvé, sa ligne du script est retirée. Statut « provisoire » dans les tableaux ci-dessous (l'asset reste à trouver).
- **Bombes** (2026-12-04, décision de l'utilisateur) : pas de modèle d'AASM ; les bombes en vol restent dessinées en traits.
- **Navires civils** : il en faut, pour transporter les colons (navires de colons, unités simulées, [A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)) et les importations.

## Ce qui n'est pas à chercher

Le jeu le génère lui-même à partir des données ou par le code :

- **Bâtiments** : générés au chargement depuis la BD TOPO (B-02, P-08), avec des styles régionaux et des façades dessinées par le shader. Seuls les **monuments** fidèles (liste écrite à la main, dans un fichier de surcharges du mod `base`) et les **bâtiments de scénario** (dans le scénario), posés avec l'éditeur de scénario après la FOB Ouessant, demanderont des modèles, plus tard. Les **textures tuilables** de murs, de toits et du sol, elles, sont à trouver (voir la liste).
- **Relief, routes, voies ferrées, cours d'eau** : tirés de l'IGN.
- **Gravats** des bâtiments effondrés : un relief généré sur l'emprise.
- **Symboles militaires** (APP-6) en vue stratégique : générables par code.
- **Détails de toit** (cheminées, lucarnes, antennes) : géométrie générée par le code (B-02).
- **Eau, traçantes** : surtout des shaders et des particules. Le **feu**, la **fumée**, les **braises** et les **explosions** sont des planches animées rendues par le projet dans Blender (voir *Effets*, [A-06](../../OPEN-PROBLEMS.md#a-06--feu)).

## Comment lire la liste

- **Priorité** : **1** = nécessaire au premier prototype jouable ; **2** = cœur du jeu ; **3** = plus tard.
- **Variantes** : les versions d'une unité partagent en général **un modèle de base** ; une variante ne change que des pièces (tourelle, armement, cabine). Il vaut mieux trouver un modèle de base propre que dix modèles disparates.
- **Statut** : *À trouver*, *Trouvé* (candidat repéré), *Retenu*.
- Pour chaque asset retenu, noter : **source, auteur, licence, URL, modifications**. Dans le mod `base` (vérifié en CI), seules les licences **CC0-1.0, CC-BY-3.0, CC-BY-4.0, CC-BY-NC-4.0 et OFL-1.1** sont acceptées (CC-BY-NC-4.0 : le projet n'a aucun usage commercial, un fork commercial devrait remplacer ces assets) : le jeu déployé sert les assets aux joueurs ; tout autre asset est éliminé, sauf **autorisation de son auteur** (`LicenseRef-autorisation-auteur` au manifeste, licence d'origine notée : cas des modèles militaires de rran81, Sketchfab) ([F-05](../../OPEN-PROBLEMS.md#f-05--licence)).

----

## 1. Personnages

Un seul squelette humain partagé par tous les personnages permet de réutiliser les mêmes animations partout.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Soldat | Tenue de combat, casque, gilet ; sac ; Légion étrangère (képi blanc hors combat, à vérifier) ; forces spéciales | 1 | À trouver |
| Zombie | Plusieurs silhouettes (homme, femme, tenues civiles déchirées) ; zombie en feu | 1 | Trouvé : quatre tenues d'homme de Quaternius (Casual, Worker, Farmer, Adventurer ; poly.pizza, CC0-1.0), en jeu dans le client (animations précalculées en textures) ; femmes et zombie en feu à trouver ; à confronter au niveau de Project Zomboid |
| Civil (colon) | Hommes, femmes ; tenue civile, vêtements chauds | 2 | À trouver |
| Ouvrier du génie civil | Gilet de chantier, casque | 2 | À trouver |
| Gendarme, policier | Uniformes | 2 | À trouver |
| Sapeur-pompier | Tenue de feu, casque | 2 | À trouver |
| Équipe sanitaire | Combinaison de protection, masque | 2 | À trouver |
| Personnel de santé | Blouse, tenue de bloc | 3 | À trouver |
| Milicien | Tenue civile, brassard, arme sommaire | 3 | À trouver |
| Blessé, amputé | Pansements ; béquilles | 3 | À trouver |

### Animations

| Animation | Pour qui | Priorité |
|---|---|---|
| Attente, marche, course | Tous | 1 |
| Tir debout, accroupi, couché | Soldats, gendarmes, miliciens | 1 |
| Rechargement | Soldats | 2 |
| Lancer de grenade | Soldats | 2 |
| Tir au lance-roquettes, épaule | Grenadier / antichar | 2 |
| Mitrailleuse sur trépied, à deux | Mitrailleur | 2 |
| Mort, chute ; corps au sol | Tous (les corps sont générés à l'affichage) | 1 |
| Course de zombie, bras tendus | Zombie | 1 |
| Attaque, agrippement | Zombie | 1 |
| Escalade, entassement | Zombie (franchissement d'obstacles) | 2 |
| Combustion (zombie qui avance en feu) | Zombie | 3 |
| Travail : pelle, marteau, porter une charge | Sapeurs, ouvriers | 2 |
| Brancard à deux, porter un corps | Sanitaires, infirmiers | 2 |
| Lance à incendie | Pompiers | 3 |
| Lance-flammes | Spécialiste incendiaire | 3 |

## 2. Armes portées

Petits modèles accrochés à la main du personnage.

| Asset | Priorité | Statut |
|---|---|---|
| Fusil d'assaut HK416F (avec et sans lance-grenades de 40 mm) | 1 | À trouver |
| Pistolet Glock 17 | 3 | À trouver |
| Mitrailleuse légère Minimi | 2 | À trouver |
| Mitrailleuse MAG 58 sur trépied | 2 | À trouver |
| Fusil de précision SCAR-H PR ou HK417 | 2 | À trouver |
| Fusil anti-matériel PGM Hécate II | 2 | À trouver |
| Lance-roquettes AT4 CS | 2 | À trouver |
| Poste de tir Akeron MP | 3 | Retenu |
| Lance-flammes (fabriqué) | 3 | À trouver |
| Grenade à main | 3 | À trouver |
| Drone léger (télépilote) | 3 | À trouver |
| Outils : pelle, masse, brancard, sac mortuaire | 2 | À trouver |

## 3. Véhicules terrestres

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Griffon (6×6) | VTT, EPC, VOA, VSS, MEPAC, génie | 1 | Retenu : VTT, EPC, VOA, MEPAC ; VSS et génie à trouver |
| VBCI (8×8) | VCI, VPC | 1 | Retenu : VCI ; VPC à trouver |
| Camion logistique | PPT, PPLD ; TRM 10000, GBC 180 ; citerne | 1 | Retenu : GBC 180 ; les autres à trouver |
| Serval (4×4) | VPB, MCT, LAD, sol-air Mistral, génie, NRBC, guerre électronique | 2 | À trouver |
| VBL | Base, Ultima, porte-missiles, VB2L | 2 | À trouver |
| Jaguar (6×6) | Version unique | 2 | Retenu |
| Leclerc | XLR, non rénové | 2 | Retenu |
| CAESAR | Mk I, Mk II | 2 | Retenu : une version (à vérifier) |
| LRU | Version unique | 3 | À trouver |
| VLTP-NP (pick-up tactique) | VT4 | 2 | Retenu |
| PVP | — | 3 | Retenu |
| VPS (forces spéciales) | — | 3 | Retenu |
| VCP (commandement, à vérifier) | — | 3 | Retenu |
| Crotale NG | — | 3 | Retenu |
| SAMP/T Mamba | Lanceur | 3 | Retenu |
| Fardier, quad, moto | À recenser | 3 | À trouver |
| Dépanneurs et porte-chars | DCL (sur base Leclerc), dépanneur à roues, tracteur porte-char | 3 | À trouver |
| EBG VT | — | 2 | À trouver |
| EGAME (pelle mécanique) | — | 2 | À trouver |
| SPRAT (poseur de pont) | Avec et sans travure | 3 | À trouver |
| PFM (pont flottant) | Modules à l'eau, sur camion | 3 | À trouver |
| SOUVIM | Détection, neutralisation | 3 | À trouver |
| Buffalo | — | 3 | À trouver |
| Train de fret | Locomotive électrique ; wagons plats, conteneurs, citernes | 2 | À trouver |
| Train de passagers | Rame électrique | 2 | À trouver |

### Véhicules civils et de soutien

Récupérés sur les routes, ou épaves (barricades, routes encombrées). Une version **épave** de chaque modèle est utile.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Voitures | Citadine, berline, break, SUV | 1 | À trouver |
| Utilitaires | Fourgonnette, fourgon | 2 | À trouver |
| Camions civils | Porteur, semi-remorque, citerne | 2 | À trouver |
| Bus, car | — | 2 | À trouver |
| Engins agricoles | Tracteur, remorque | 3 | À trouver |
| Engins de chantier | Pelle, chargeuse, bulldozer, grue mobile | 2 | À trouver |
| Moto, scooter | — | 3 | À trouver |
| Gendarmerie, police | Voiture de patrouille, fourgon, blindé Centaure | 2 | À trouver |
| Pompiers | Fourgon-pompe, camion-citerne, échelle | 3 | À trouver |
| Ambulance | — | 3 | À trouver |

## 4. Aéronefs

Avec le train rentré et sorti, et les rotors animés pour les hélicoptères.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Rafale | B (biplace), C, M (crosse d'appontage) | 2 | Retenu : C (cinq configurations d'emport) ; B et M à trouver |
| Mirage 2000 | 2000D, 2000-5F | 3 | Retenu |
| Tigre | HAP, HAD | 2 | Retenu : HAP, HAD (antichar, Mistral) |
| NH90 Caïman | TTH (Terre), NFH (Marine) | 1 | Retenu : TTH ; NFH à trouver |
| Caracal (H225M) | — | 3 | À trouver |
| Gazelle | Canon, HOT, Viviane, Mistral | 3 | À trouver |
| Guépard (H160M) | Terre, Air, Marine | 3 | À trouver |
| A400M | — | 2 | Retenu : « Airbus A400M Atlas » de Spark_Customs (Sketchfab, CC BY), à intégrer ; un premier modèle, extrait d'un jeu commercial, écarté |
| C-130 | H, J, KC-130J | 3 | À trouver |
| Drones MALE | MQ-9 Reaper, Patroller | 3 | À trouver |
| Spy'Ranger | — | 3 | Retenu |
| Canadair CL-415 | — | 3 | À trouver |
| Dash 8 Q400 MR | — | 3 | À trouver |

## 5. Navires

Les navires de la Marine sont nommés individuellement, mais un modèle par **classe** suffit.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| PHA classe Mistral | — | 1 | À trouver (opération Roscanvel) ; **provisoire** en attendant (damier) |
| Engins de débarquement | EDA-R, EDA-S, CTM | 1 | À trouver (EDA-R d'abord : opération Roscanvel) ; EDA-R **provisoire** en attendant (damier) |
| FREMM | ASM, DA | 2 | À trouver |
| FDI | — | 3 | À trouver |
| Porte-avions Charles de Gaulle | — | 1 | Intégré (opération Roscanvel) : modèle de Muhamad Mirza Arrafi (CC-BY-4.0), converti avec les autres navires |
| BRF (classe Jacques Chevallier) | — | 3 | À trouver |
| SNA classe Suffren | — | 3 | Retenu : coque seule |
| Chasseurs de mines | Tripartite, drones SLAM-F | 3 | À trouver |
| Patrouilleurs et vedettes | Océanique, côtière, gendarmerie maritime, fluviale | 2 | À trouver |
| SNLE classe Triomphant | Invisibles en jeu | — | Au manifeste (Le Triomphant de MaTte0, Sketchfab, CC-BY-4.0), sans usage tant que les SNLE restent invisibles |

### Navires civils

Navires de colons et d'importations, chargés et déchargés à la main par le joueur.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Ferry (passagers et véhicules) | — | 2 | À trouver |
| Paquebot | — | 3 | À trouver |
| Cargo | Porte-conteneurs, vraquier | 2 | Porte-conteneurs : « Low Poly Cargo Ship » de Javier_Fernandez (Sketchfab, CC BY), intégré, visible quand les navires de transport seront simulés ; vraquier à trouver |
| Pétrolier | — | 2 | À trouver |
| Navire roulier | — | 3 | À trouver |
| Bateaux de pêche et de plaisance | Épaves dans les ports | 3 | À trouver |

## 6. Constructions

Chaque construction a une barre de vie : prévoir un état **endommagé** si le modèle s'y prête.

| Asset | Priorité | Statut |
|---|---|---|
| Réseau de barbelés | 1 | À trouver ; **provisoire** en attendant (damier) |
| Mur de sacs de sable | 1 | À trouver ; **provisoire** en attendant (damier) |
| Chevaux de frise | 2 | À trouver |
| Bastion de gabions (type HESCO) | 2 | Retenu : HESCO de KIDosn (Sketchfab, CC-BY-NC-4.0), `modeles/constructions.p24v` |
| Mur en béton préfabriqué | 2 | Retenu : mur en T « Bremer » de endbored (Sketchfab, CC-BY-4.0), `modeles/constructions.p24v` |
| Fossé, talus / merlon, cratère | 2 | Généré (modification du relief, B-05) |
| Champ de mines / pièges (signalisation) | 3 | À trouver |
| Poste de tir surélevé / tour de guet | 1 | À trouver ; **provisoire** en attendant (damier) |
| Projecteur d'éclairage de périmètre | 3 | À trouver |
| Point de contrôle (barrière, guérite) | 2 | À trouver |
| Zone de poser hélicoptère (balisage) | 3 | À trouver ; **provisoire** en attendant (damier) |
| Dépôt de carburant (citernes souples ou fixes ; FOB Ouessant) | 1 | À trouver |
| Dépôt de munitions (conteneurs dans un merlon ; FOB Ouessant) | 1 | À composer : conteneurs maritimes dans un merlon de gabions (voir ci-dessus et section 7) |
| Atelier de maintenance (hangar) | 3 | À trouver |
| Hôpital de campagne (tentes, conteneurs ; FOB Ouessant) | 1 | À trouver |
| Tente (FOB Ouessant ; bâtie aussi en jeu par l'infanterie) | 1 | À trouver ; **provisoire** en attendant (damier) |
| Filet de camouflage (FOB Ouessant) | 1 | À trouver ; **provisoire** en attendant (damier) |
| Abri modulaire : conteneur aménagé (FOB Ouessant) | 1 | À trouver |
| Emplacement d'avion : dalle et marquage au sol (FOB Ouessant) | 1 | À modéliser par le projet |
| Groupe électrogène | 3 | À trouver |
| Point de traitement de l'eau | 3 | À trouver |
| Fosse commune | 3 | Peut-être généré (relief) |
| Bûcher d'incinération | 3 | À trouver |

## 7. Cargaisons et objets

Le modèle de données emballe les ressources : conteneurs, palettes, caisses, lots (P-20), **après la beta 1** ; en beta 1, des lots seulement ; fûts et jerricans servent dès la beta aux liquides sur un plateau ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)).

| Asset | Priorité | Statut |
|---|---|---|
| Caisse de munitions | 2 | À trouver |
| Palette (vide, chargée) | 2 | À trouver |
| Conteneur maritime (20 et 40 pieds) | 2 | Retenu : pack de conteneurs de drcrazzie (Sketchfab, CC-BY-4.0), réduit à environ 1 500 triangles, `modeles/constructions.p24v` |
| Fût, jerrican | 1 | À trouver |
| Plateforme de largage lourd, avec sa voile affalée (pleine, vide ; opération Roscanvel, 2026-12-08) | 1 | À trouver ; **provisoire** en attendant (damier) : pleine, vide et voile ronde (en vol) |
| Citerne souple | 3 | À trouver |
| Sacs (vivres, sable) | 2 | À trouver |
| Sac mortuaire | 2 | À trouver |
| Mobilier urbain : lampadaire, feu tricolore, abribus, poubelle, banc, panneaux (semé par le client le long des rues, par hachage, comme les arbres ; sans effet en jeu) | 3 | À trouver |

## 8. Végétation

Les arbres sont placés au chargement depuis les données ([B-04](../../OPEN-PROBLEMS.md#b-04--végétation)). Le feu brûle la végétation par cases de 2 m : les arbres d'une case qui a brûlé prennent un état **brûlé**.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Arbre feuillu | Chêne, hêtre, frêne, châtaignier, platane, bouleau, tilleul, peuplier ; fruitiers : pommier, poirier, olivier ; brûlé | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v2 ; statut définitif à la fusion de la PR `arbres` de beta1-assets) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |
| Conifère | Sapin, épicéa, pin maritime, pin sylvestre ; brûlé | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v2 ; statut définitif à la fusion de la PR `arbres` de beta1-assets) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |
| Haie, buisson | Noisetier | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v2 ; statut définitif à la fusion de la PR `arbres` de beta1-assets) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |
| Végétation tropicale (outre-mer) | Fromager, manguier, flamboyant, arbre de forêt tropicale, cocotier, palmier royal, bananier, palmier en éventail | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v2 ; statut définitif à la fusion de la PR `arbres` de beta1-assets) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |

### Textures du monde

Textures **tuilables**, ramenées autour de leur moyenne (la teinte vient du jeu, E-01) : les façades sont dessinées par le shader, les styles régionaux choisissent les textures (B-02).

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Murs | Pierre, granite, brique, crépi, béton, bois, tôle, colombages | 1 | À trouver |
| Toits | Ardoise, tuile plate, tuile canal, zinc, tôle, béton | 1 | À trouver |
| Sol | Herbe, champ, forêt, sable, asphalte, pavés, terre | 1 | À trouver |


## Effets

Planches animées (flipbooks) rendues par le projet dans Blender, depuis des simulations Mantaflow de feu et de fumée ([A-06](../../OPEN-PROBLEMS.md#a-06--feu), [E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)) : niveau de Factorio.

| Effet | Usage | Priorité | Statut |
|---|---|---|---|
| Flammes au sol | cases de végétation en feu | 1 | À rendre (Blender, Mantaflow) |
| Flammes de cime | sommet des arbres des cases en feu | 1 | À rendre |
| Fumée | panache des incendies, poussé par le vent | 1 | À rendre |
| Braises | étincelles au vent | 1 | Calculées par le GPU, texture à rendre |
| Explosion | bombe, bombe incendiaire, obus | 1 | À rendre |
| Départ du coup | tir du CAESAR (opération Roscanvel) | 1 | À rendre |

## 9. Sons

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Tirs d'armes légères | Par arme (HK416F, Minimi, MAG 58, Hécate II…), proche et lointain | 1 | À trouver |
| Explosions | Grenade, obus, roquette, bombe ; proche et lointain | 1 | À trouver |
| Zombies | Cris isolés, râles, rumeur de foule, course | 1 | À trouver |
| Moteurs | Véhicule à roues, chenillé, camion, hélicoptère, avion à réaction, turbopropulseur, navire | 2 | À trouver |
| Chantier | Pelle, marteau, engin, scie | 3 | À trouver |
| Feu | Incendie, lance-flammes | 3 | À trouver |
| Ambiance | Vent, pluie, ville vide, mer, oiseaux | 2 | À trouver |
| Radio | Bruits de transmission | 3 | À trouver |
| Interface | Clic, ordre donné, alerte, vote | 2 | À trouver |
| Explosion nucléaire | — | 3 | À trouver |
| Musique | Facultatif | 3 | À trouver |

## 10. Interface

| Asset | Priorité | Statut |
|---|---|---|
| Police de caractères (OFL-1.1 ou CC0-1.0, accents français) | 1 | À trouver |
| Icônes des ordres (déplacer, attaquer, patrouille, axe de frappe, se poser, vol stationnaire, embarquer, débarquer, construire, charger, décharger…) | 1 | À trouver |
| Icônes des ressources (une par ressource de [RESOURCES.md](../resources/RESOURCES.md)) | 2 | À trouver |
| Icônes des lieux (CTM, FOB, CNPE, barrage, base aérienne, aérodrome, gare, port, mairie, survivants, base et dépôt militaires, raffinerie et dépôt pétrolier, usine d'armement, hôpital, eau potable) | 2 | À trouver |
| Symboles des couches dynamiques (coupures, ponts à charge limitée, ports minés, alertes, météo, régions électriques) | 2 | À trouver |
| Curseurs | 2 | À trouver |

----

## Questions ouvertes

- Monuments fidèles : où trouver les modèles ? Décidé (2026-11-30) : les **modéliser** au niveau de détail de Project Zomboid à partir des parties de bâtiments d'OpenStreetMap (Simple 3D Buildings), acceptés dans `base` sous **ODbL** ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)), plutôt que des scans photogrammétriques, trop lourds et non éditables. Liste à écrire ([B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)).
