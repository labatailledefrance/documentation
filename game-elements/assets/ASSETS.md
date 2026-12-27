# Assets

Liste des assets (modèles 3D, animations, sons, icônes) à trouver pour le jeu, tirée des fiches de [UNITS.md](../units/UNITS.md), [CONSTRUCTIONS.md](../constructions/CONSTRUCTIONS.md), [ZOMBIES.md](../zombies/ZOMBIES.md), [LOCATIONS.md](../locations/LOCATIONS.md) et [RESOURCES.md](../resources/RESOURCES.md). Les fichiers eux-mêmes ne sont **jamais versionnés** : chaque asset du mod `base` est inscrit en source externe (source, auteur, licence, hash), ou en fichier fourni quand il ne se télécharge pas, au manifeste de [beta1-assets](https://github.com/labatailledefrance/beta1-assets), futur `assets.toml` de `base`, dont les outils le téléchargent et le convertissent ([F-03](../../OPEN-PROBLEMS.md#f-03--modding)) ([F-05](../../OPEN-PROBLEMS.md#f-05--licence)).

La **liste complète**, un asset par ligne avec son nom servi et son état, est l'[inventaire de beta1-assets](https://github.com/labatailledefrance/beta1-assets/blob/main/inventaire.toml) : tout ce que le jeu affiche ou fait entendre quand cette documentation est en jeu. Les tableaux ci-dessous en sont le résumé par famille, avec les critères de choix.

----

## Décisions

- **Pas de génération par IA** pour les modèles 3D : essai de TRELLIS (texte vers 3D) abandonné, résultat jugé trop laid ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)). **(abandonnée)**
- **Modèles faits par IA acceptés** (2026-12-22, décision de l'utilisateur ; remplace la précédente) : jugés comme les autres, sur la direction artistique, l'exactitude et le budget de triangles et de texture ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)). Premier modèle : l'**A400M**, écrit en script Blender, sans maillage ni texture tiers. Les modèles **extraits de jeux** restent refusés.
- Les assets viendront de **sources existantes**, ou seront **modélisés et rendus par le projet** dans Blender (arbres procéduraux, planches d'effets, véhicules), sous **CC-BY-SA-4.0** ; rendus par le Job `assets` à l'installation du chart, et refaits seulement quand leurs entrées changent ([F-03](../../OPEN-PROBLEMS.md#f-03--modding), 2026-12-01). Pour le mod `base`, toute source convient si l'asset est en **CC0-1.0, CC-BY-3.0, CC-BY-4.0, CC-BY-NC-4.0 ou OFL-1.1** (déjà utilisées : Sketchfab, poly.pizza, Poly Haven, OpenGameArt).
- **Direction artistique** (2026-12-01) : le **niveau de Project Zomboid** : modèles et arbres détaillés, textures peintes, proportions réalistes ; **pas de formes à facettes** ni de géométrie pauvre ; effets (feu, fumée, explosions) en planches animées, au niveau de Factorio, sauf les **nuages**, le **champignon nucléaire**, puis la fumée des grands incendies et le pyrocumulus, **volumétriques**, dessinés par le client (2026-12-17, [E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)). C'est le critère de choix de tout asset : il doit se mélanger aux autres sans détonner. Les bâtiments générés (façades dessinées par le shader, styles régionaux, B-02) suivent la même direction.
- **Passe pixel art** ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)) : **adoucie** (2026-12-11) : pixel de 1, palette à 30 %, contours à moitié, sans tramage. Premiers assets intégrés à P-24 (Charles de Gaulle, Leclerc, Rafale, VBCI, personnages de Quaternius, textures de Poly Haven) : attributions dans le manifeste de [beta1-assets](https://github.com/labatailledefrance/beta1-assets) et son `ATTRIBUTIONS.md`.
- **Assets dans les mods** (2026-11-30, [F-03](../../OPEN-PROBLEMS.md#f-03--modding)) : chaque mod déclare ses assets dans un `assets.toml` (fichier du dossier ou source externe), avec leur licence ; celui du mod `base` liste ce que produit `beta1-assets`, dont le manifeste reste celui des sources (externes ou fournies : le projet ne redistribue rien) et dont l'outil convertit les assets de tous les mods. Les crédits du client sont générés depuis ces manifestes. La liste ci-dessous reste celle du mod `base`.
- **Modèles extraits de jeux commerciaux** (2026-12-04) : refusés, quelle que soit la licence affichée par celui qui les dépose (elle ne vaut rien) ; on regarde la page (tag « ripped », nom d'un jeu dans le titre, nomenclature interne). Écartés ainsi : un A400M (Turboprop Flight Simulator) et une AASM (War Thunder).
- **Plus de modèle provisoire** (2026-12-23) : tous les modèles 3D de l'inventaire sont faits, tiers ou modélisés par le projet ; le script des provisoires est retiré, et l'inventaire refuse un modèle provisoire. Un modèle nouveau est fait pour de bon. Les provisoires restent pour les sons, les icônes, les effets et les textures.
- **Modèles provisoires** (2026-12-09, décision de l'utilisateur) **(abandonnée)** : un asset qui manque est remplacé, en attendant le vrai, par un modèle **provisoire** modélisé par script Blender (`blender/provisoires.py` de beta1-assets), sans IA ni source (CC-BY-SA-4.0) : volumes simples aux dimensions réelles ou à celles de l'emprise du catalogue, et une texture qui le signale, un **damier magenta** et d'une teinte de la pièce. Navires, avions et munitions en vol en `modeles/vehicules/<nom>.p24v`, constructions en `modeles/constructions-provisoires.p24v` ; le vrai modèle trouvé, sa ligne du script est retirée. Statut « provisoire » dans les tableaux ci-dessous (l'asset reste à trouver).
- **Bombes** (2026-12-04, décision de l'utilisateur) : pas de modèle d'AASM ; les bombes en vol restent dessinées en traits. **(abandonnée)**
- **Munitions en vol** (2026-12-10, décision de l'utilisateur ; remplace la précédente) : les **bombes**, les **missiles** et les **obus de 155 mm** en vol ont un **modèle 3D**, comme les véhicules ; les traits ne servent qu'en attendant ce modèle. Formes simples (corps, ailettes, empennage) : à défaut d'une source permise, ils sont **modélisés par le projet** dans Blender (CC-BY-SA-4.0) ; un modèle extrait d'un jeu reste refusé. Liste dans *Munitions en vol*.
- **Inventaire et provisoires partout** (2026-12-13, demande de l'utilisateur) : l'[inventaire](https://github.com/labatailledefrance/beta1-assets/blob/main/inventaire.toml) recense tous les assets dont le jeu a besoin quand la documentation est entièrement en jeu (609 au 2026-12-13 : 95 intégrés, 17 en attendant, 497 provisoires). **Chaque asset qui manque a un provisoire** fait par le projet, sans IA ni source tierce hors les enregistrements CC0 déjà au manifeste (CC-BY-SA-4.0), marqué d'un damier magenta : modèles (gabarits paramétrés aux dimensions publiques, à vérifier ; rotors d'hélicoptère animés), personnages (corps de Quaternius aux teintes du rôle), animations (celle de Quaternius la plus proche), sons (tirés des coups et explosions CC0, ou synthétisés), icônes (carré étiqueté), planches d'effets et textures. Le jeu peut ainsi tout afficher dès qu'une fonction est codée ; le vrai asset trouvé remplace son provisoire, et `cargo test` de beta1-assets vérifie que l'inventaire et les provisoires concordent.
- **Client branché sur les provisoires** (2026-12-13, demande de l'utilisateur) : là où le jeu a déjà une place pour eux, le client affiche les provisoires et joue leurs sons. **Fantassins** en 3D : le personnage que nomme leur type au catalogue (champ `modele`, mod `base` : `soldat` en attendant, ou le provisoire de leur rôle), qui marche, court et tire selon ce qu'il fait ; un cercle tant qu'il n'est pas reçu. **Zombies** : six silhouettes (deux de femmes), et le zombie en feu dans une case qui brûle. **Munitions en vol** (bombes, obus de 155 mm, roquettes) : leur modèle, nommé comme la munition au catalogue des bombes, orienté sur leur trajectoire. **Sons** : celui de chaque arme (proche ou lointain), de chaque sorte d'explosion selon son souffle, le sifflement des obus qui arrivent, les moteurs des chenillés, des camions, des navires, des turbopropulseurs et la postcombustion à la montée, la rumeur et la course des zombies proches, les bâtiments qui s'effondrent, les incendies, les lances et les largages d'eau, les chantiers et leurs engins, la pluie, les oiseaux, les rues désertes, l'ordre donné, l'alerte, le vote ouvert, le clic, la musique du menu. **Icônes** : barre d'ordres, catégories de lieux et couches de la carte. Un asset absent de la publication garde l'affichage d'avant (son générique, cercle, traits, texte). Pas encore de place dans le jeu, donc pas encore affichés : épaves, mobilier urbain, cargaison, armes portées, trains, personnages civils, textures et effets provisoires, icônes des ressources et des alertes.
- **Navires civils** : il en faut, pour transporter les colons (navires de colons, unités simulées, [A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)) et les importations.

## Ce qui n'est pas à chercher

Le jeu le génère lui-même à partir des données ou par le code :

- **Bâtiments** : générés au chargement depuis la BD TOPO (B-02, P-08), avec des styles régionaux ; de près, modèles bâtis par le code du client et matières de `matieres.p24m` (2026-12-23) ; de loin, façades dessinées par le shader. Seuls les **monuments** fidèles ont un modèle (objets `monument` du mod `base`) : la tour Eiffel, l'abbaye du Mont-Saint-Michel et le château de Chambord sont faits par le projet dans Blender (2026-12-27) ; la suite de la liste est à choisir. Les **textures tuilables** de murs, de toits et du sol, elles, sont à trouver (voir la liste, *Textures du monde*).
- **Relief, routes, voies ferrées, cours d'eau** : tirés de l'IGN. Les routes sont des rubans générés sur le relief, leurs marquages tracés par le shader, les ponts générés depuis les tronçons que portent leurs tabliers : les grands ouvrages célèbres sont décrits en données dans le mod `base` et maillés par le client, les autres ponts remarquables restent plats ; aucun ne demande de modèle ([C-09](../../OPEN-PROBLEMS.md#c-09--routes-et-ponts-à-lécran)).
- **Gravats** des bâtiments effondrés : un tas généré sur l'emprise, des débris bas sur les cases fermées autour.
- **Dégâts des bâtiments** (vitres soufflées, toit arraché, façade roussie) : dessinés par le shader des façades ; **sol roussi** et **ombres portées de l'éclair** d'une explosion nucléaire : rendus d'après la fluence (2026-12-17, B-02, G-05).
- **Symboles militaires** (APP-6) en vue stratégique : générables par code.
- **Détails de toit** (cheminées, lucarnes, antennes) : géométrie générée par le code (B-02).
- **Eau, traçantes, pluie et neige** : surtout des shaders et des particules. Le **feu**, la **fumée** et les **explosions** sont des planches animées rendues par le projet dans Blender (sauf l'explosion nucléaire, les nuages et la fumée des grands incendies : moteur volumétrique du client, rien à chercher), les **braises** des particules du GPU, les **jets et largages d'eau**, le **jet du lance-flammes** et la **poussière d'un effondrement** un shader (voir *Effets*, [A-06](../../OPEN-PROBLEMS.md#a-06--feu)).

## Comment lire la liste

- **Priorité** : **1** = nécessaire au premier prototype jouable ; **2** = cœur du jeu ; **3** = plus tard.
- **Variantes** : les versions d'une unité partagent en général **un modèle de base** ; une variante ne change que des pièces (tourelle, armement, cabine). Il vaut mieux trouver un modèle de base propre que dix modèles disparates.
- **Statut** : *À trouver*, *Trouvé* (candidat repéré), *Retenu*, *Intégré* (en jeu). *Provisoire* : damier magenta en attendant (sons, icônes, effets, textures ; plus aucun modèle) ; *en attendant* : un asset intégré mais en dessous du niveau visé (bouche-trou de Quaternius, effet du shader) sert jusqu'au vrai, qui reste à trouver. Depuis le 2026-12-13, **tout ce qui est à trouver a son provisoire** ; l'état exact de chaque asset est dans l'[inventaire](https://github.com/labatailledefrance/beta1-assets/blob/main/inventaire.toml).
- Pour chaque asset retenu, noter : **source, auteur, licence, URL, modifications**. Dans le mod `base` (vérifié en CI), seules les licences **CC0-1.0, CC-BY-3.0, CC-BY-4.0, CC-BY-NC-4.0 et OFL-1.1** sont acceptées (CC-BY-NC-4.0 : le projet n'a aucun usage commercial, un fork commercial devrait remplacer ces assets) : le jeu déployé sert les assets aux joueurs ; tout autre asset est éliminé, sauf **autorisation de son auteur** (`LicenseRef-autorisation-auteur` au manifeste, licence d'origine notée : cas des modèles militaires de rran81, Sketchfab) ([F-05](../../OPEN-PROBLEMS.md#f-05--licence)).

----

## 1. Personnages

Un seul squelette humain partagé par tous les personnages permet de réutiliser les mêmes animations partout.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Soldat | Tenue de combat, casque, gilet ; sac ; Légion étrangère (képi blanc hors combat, à vérifier) ; forces spéciales ; équipements des fiches d'infanterie : poste radio dorsal (opérateur radio / JTAC), tenue de camouflage (tireurs de précision et d'élite), lance-roquettes (grenadier antichar), lance-flammes porté (spécialiste incendiaire), drone et sa station (télépilote) | 1 | Modélisés par le projet (CC-BY-SA-4.0, [blender/personnages.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/personnages.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) : fusilier, chef de groupe, mitrailleur, sapeur, infirmier, légionnaire, forces spéciales, radio, camouflé, tireur d'élite, antichar, incendiaire, télépilote |
| Zombie | Plusieurs silhouettes (homme, femme, tenues civiles déchirées) ; zombie en feu | 1 | Modélisés par le projet (CC-BY-SA-4.0, [blender/personnages.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/personnages.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) : quatre hommes, deux femmes, et le zombie en feu |
| Civil (colon) | Hommes, femmes ; tenue civile, vêtements chauds | 2 | Modélisés, comme les soldats : homme et femme ; intégrés |
| Ouvrier du génie civil | Gilet de chantier, casque | 2 | Modélisé, comme les soldats ; intégré |
| Pilote éjecté | Combinaison de vol, pantalon anti-G, gilet de sauvetage, casque à visière | 2 | Modélisé, comme les soldats ; intégré |
| Gendarme, policier | Uniformes | 2 | Modélisés, comme les soldats ; intégrés |
| Sapeur-pompier | Tenue de feu, casque | 2 | Modélisé, comme les soldats ; intégré |
| Équipe sanitaire | Combinaison de protection, masque | 2 | Modélisée, comme les soldats ; intégrée |
| Mécanicien | Combinaison de travail, casquette ou casque léger, gants | 3 | Modélisé, comme les soldats : combinaison tachée, casquette, casque antibruit au cou, ceinture à outils ; intégré |
| Personnel de santé | Blouse, tenue de bloc | 3 | Modélisé, comme les soldats ; intégré |
| Milicien | Tenue civile, brassard, arme sommaire | 3 | Modélisé, comme les soldats ; intégré |
| Blessé, amputé | Pansements ; béquilles | 3 | Blessé modélisé, comme les soldats ; intégré ; amputé à faire |

### Animations

Les gestes que le squelette de Quaternius n'a pas sont **calculés par le projet** (os tournés par un script, bras et jambes par cinématique inverse), sans animation source (CC-BY-SA-4.0, [E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)). Le client choisit le geste d'un soldat à l'arrêt d'après son ordre, son action en cours, sa santé et ses tirs. Il compte aussi les coups de chacun, puisqu'une arme tire tout son chargeur avant d'en changer : le soldat recharge au bon moment, sans que le serveur ait à le dire. Les armes sur bipied ou servies à deux se tirent à plat ventre, sauf de près, derrière une construction ou en haut d'une tour ; le second se couche à côté du tireur. Un zombie arrêté contre un mur le griffe ; arrêté sur sa proie, il la frappe ou l'agrippe.

| Animation | Pour qui | Priorité | Statut |
|---|---|---|---|
| Attente, marche, course | Tous | 1 | Intégrées (Quaternius, bras et appuis recalculés par le projet) |
| Tir debout, un genou à terre, couché | Soldats, gendarmes, miliciens | 1 | Intégrés (gestes du projet, [blender/gestes.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/gestes.py)) |
| Rechargement | Soldats | 2 | Intégré, un genou à terre (geste du projet) ; couché, le tireur ne bouge pas |
| Lancer de grenade | Soldats | 2 | À trouver |
| Tir au lance-roquettes, épaule | Grenadier / antichar | 2 | Intégré, un genou à terre (geste du projet) |
| Mitrailleuse sur trépied, à deux | Mitrailleur | 2 | Intégrée : tireur et second couchés, le second tourné vers l'arme, dont il passe la bande (gestes du projet) |
| Observer aux jumelles, à plat ventre | Second d'un tireur d'élite | 3 | Intégrée (geste du projet) |
| À bord d'un véhicule ouvert : passager assis, au volant, au guidon, servant d'une arme de bord | Tous les humains | 3 | Intégrée (postures du projet, [blender/tenues.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/tenues.py)) |
| Mort, chute ; corps au sol | Tous (les corps sont générés à l'affichage) | 1 | Mort intégrée (zombies, soldat) |
| Course de zombie, bras tendus | Zombie | 1 | Intégrée (bras tendus ajoutés par `blender/personnages.py`) |
| Attaque, agrippement | Zombie | 1 | Intégrés : coup de poing de Quaternius ; agrippement, geste du projet ([blender/zombies.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/zombies.py)) |
| Escalade, entassement | Zombie (franchissement d'obstacles) | 2 | Intégrée : il griffe le mur, puis y monte des deux mains (geste du projet) |
| Combustion (zombie qui avance en feu) | Zombie | 3 | Intégrée : il se débat, les bras battant l'air (geste du projet) |
| Travail : pelle, piquet planté à la masse, mains à l'ouvrage un genou à terre, porter une charge | Tous les humains (bâtir, dépanner, emballer, ramasser, soigner) | 2 | Pelle, masse et mains à l'ouvrage intégrées (gestes du projet) ; porter une charge, sans emploi : les bâtisseurs prennent leurs matériaux au dépôt sans qu'on les voie les porter |
| Blessé étendu | Tous les humains | 2 | Intégrée (geste du projet) |
| Porter un corps | Équipe sanitaire | 2 | Intégrée : une housse sur l'épaule, en marche ou à l'arrêt (geste du projet) |
| Brancard à deux | Sanitaires, infirmiers | 2 | Sans emploi : aucun ordre ne porte un blessé |
| Lance à incendie | Pompiers | 3 | Intégrée (geste du projet) |
| Lance-flammes | Spécialiste incendiaire | 3 | Intégrée (tir à la hanche, geste du projet) |
| Descente en parachute | Parachutistes largués (A400M, C-130), équipages éjectés | 2 | Intégrée (geste du projet) |

## 2. Armes portées

Petits modèles accrochés à la main du personnage.

| Asset | Priorité | Statut |
|---|---|---|
| Fusil d'assaut HK416F (avec et sans lance-grenades de 40 mm) | 1 | Modélisés par le projet (CC-BY-SA-4.0, [blender/armement.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/armement.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) : seul, avec lance-grenades, à silencieux ; vu seul dans l'encyclopédie ; dans les mains des soldats, ceux de `armes.py`, faits avec leur corps |
| Pistolet Glock 17 | 3 | Modélisé, comme le HK416F ; intégré |
| Mitrailleuse légère Minimi | 2 | Modélisée, comme le HK416F ; intégrée |
| Mitrailleuse MAG 58 sur trépied | 2 | Modélisée, comme le HK416F ; intégrée |
| Mitrailleuse de 12,7 mm sur trépied | 2 | Modélisée, comme le HK416F ; intégrée |
| Fusil de précision SCAR-H PR ou HK417 | 2 | Modélisés tous les deux, comme le HK416F ; intégrés |
| Fusil anti-matériel PGM Hécate II | 2 | Modélisé, comme le HK416F ; intégré |
| Lance-roquettes AT4 CS | 2 | Modélisé, comme le HK416F ; intégré |
| Poste de tir Akeron MP | 3 | Modélisé, comme le HK416F ; intégré |
| Lance-flammes (fabriqué) | 3 | Modélisé, comme le HK416F ; intégré |
| Grenade à main, explosive et incendiaire | 3 | Modélisées, comme le HK416F ; intégrées |
| Drone léger (télépilote) | 3 | Modélisé, comme le HK416F ; intégré |
| Outils : pelle, masse, brancard | 2 | Modélisés, comme le HK416F ; intégrés |
| Fusil de chasse (civils, milices) | 3 | Modélisé, comme le HK416F ; intégré |
| Maintien de l'ordre : lanceur de balles de défense, bouclier | 3 | Modélisés, comme le HK416F ; intégrés ; bouclier peint opaque (le format n'a pas de transparence) |

## 3. Véhicules terrestres

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Griffon (6×6) | VTT, EPC, VOA, VSS, MEPAC, génie | 1 | Retenu : VTT, EPC, VOA, MEPAC ; VSS et génie modélisés, comme le VBL ; intégrés |
| VBCI (8×8) | VCI, VPC | 1 | Retenu : VCI ; VPC modélisé, comme le VBL ; intégré |
| Camion logistique | PPLOG (8×8, bras pour conteneur) ; TRM 10000, GBC 180 ; citerne | 1 | Retenu : GBC 180. PPLOG : modélisé par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; détails à vérifier ; TRM 10000 et citerne modélisés de même ; intégrés |
| Serval (4×4) | VPB, MCT, LAD, sol-air Mistral, génie, NRBC, guerre électronique | 2 | Modélisés par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés), les sept ; tourelleaux et lanceurs mobiles ; équipements des versions à vérifier |
| VBL | Base, Ultima, porte-missiles, VB2L | 2 | Modélisés par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés), les quatre |
| Jaguar (6×6) | Version unique | 2 | Retenu |
| Leclerc | XLR, non rénové | 2 | Retenu |
| CAESAR | Mk I, Mk II | 2 | Mk I retenu ; Mk II modélisé, comme le VBL ; intégré |
| LRU | Version unique | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; lanceur mobile |
| VLTP-NP (pick-up tactique) | VT4 | 2 | Retenu |
| PVP | — | 3 | Retenu |
| VPS (forces spéciales) | — | 3 | Retenu |
| VCP (commandement, à vérifier) | — | 3 | Retenu |
| Crotale NG | — | 3 | Retenu |
| SAMP/T Mamba | Lanceur | 3 | Retenu |
| Fardier, quad, moto | À recenser | 3 | Modélisés par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) |
| Dépanneurs et porte-chars | DCL (sur base Leclerc), dépanneur à roues, tracteur porte-char | 3 | Modélisés par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés), les trois |
| EBG VT | — | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |
| EGAME (bouteur à roues) | — | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/terrestres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/terrestres.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) : bouteur à roues, comme l'engin réel |
| SPRAT (poseur de pont) | Avec et sans travure | 3 | Modélisé, avec et sans travure, comme l'EBG ; intégré ; dimensions à vérifier |
| PFM (pont flottant) | Modules à l'eau, sur camion | 3 | Modélisé, à l'eau et sur camion, comme l'EBG ; intégré ; dimensions à vérifier |
| SOUVIM | Détection, neutralisation | 3 | Modélisé, comme l'EBG ; intégré |
| Buffalo | — | 3 | Modélisé, comme l'EBG ; intégré |
| Train de fret | Locomotive électrique ; wagons plats, conteneurs, citernes | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/trains.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/trains.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré), sans marque d'exploitant |
| Train de passagers | Rame électrique | 2 | Modélisé, comme le train de fret ; intégré |

### Véhicules civils et de soutien

Récupérés sur les routes, ou épaves (barricades, routes encombrées). Une version **épave** de chaque modèle est utile.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Voitures | Citadine, berline, break, SUV | 1 | Modélisées par le projet (CC-BY-SA-4.0, [blender/civils.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/civils.py), écrites par une IA, sans source tierce, 2026-12-23 ; intégrées), sans marque ; épaves comprises |
| Utilitaires | Fourgonnette, fourgon | 2 | Modélisés, comme les voitures ; épaves comprises ; intégrés |
| Camions civils | Porteur, semi-remorque, citerne | 2 | Modélisés, comme les voitures ; épaves comprises ; intégrés |
| Bus, car | — | 2 | Modélisés, comme les voitures ; épaves comprises ; intégrés |
| Engins agricoles | Tracteur, remorque | 3 | Modélisés, comme les voitures ; intégrés |
| Engins de chantier | Pelle, chargeuse, bulldozer, grue mobile | 2 | Modélisés, comme les voitures ; épaves comprises ; intégrés |
| Moto, scooter | — | 3 | Modélisés, comme les voitures ; intégrés |
| Gendarmerie, police | Voiture de patrouille, fourgon, blindé Centaure | 2 | Voiture et fourgon modélisés, comme les voitures ; intégrés ; Centaure modélisé, comme le VBL ; intégré |
| Pompiers | Fourgon-pompe, camion-citerne, échelle | 3 | Modélisés, comme les voitures ; intégrés |
| Ambulance | — | 3 | Modélisée, comme les voitures ; épave comprise ; intégrée |

## 4. Aéronefs

Avec le train rentré et sorti, et les rotors animés pour les hélicoptères.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Rafale | B (biplace), C, M (crosse d'appontage) | 2 | C, B et M modélisés par le projet (CC-BY-SA-4.0, [blender/rafale.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/rafale.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) ; les C retenus (cinq configurations d'emport) restent au manifeste |
| Mirage 2000 | 2000D, 2000-5F | 3 | Retenu |
| Tigre | HAP, HAD | 2 | Retenu : HAP, HAD (antichar, Mistral) |
| NH90 Caïman | TTH (Terre), NFH (Marine) | 1 | Retenu : TTH, portes ouvertes, avec deux mitrailleuses de sabord modélisées par le projet ; NFH modélisé, comme le Caracal ; intégré |
| Caracal (H225M) | — | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/helicos.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/helicos.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |
| Gazelle | Canon, HOT, Viviane, Mistral | 3 | Modélisées par le projet (CC-BY-SA-4.0, [blender/helicos.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/helicos.py), écrites par une IA, sans source tierce, 2026-12-23 ; intégrées), les quatre |
| Guépard (H160M) | Terre, Air, Marine | 3 | Modélisés par le projet (CC-BY-SA-4.0, [blender/helicos.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/helicos.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés), les trois |
| A400M | — | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/a400m.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/a400m.py), écrit par une IA, sans source tierce, 2026-12-22 ; intégré) ; il remplace le candidat de Spark_Customs (Sketchfab) ; un premier modèle, extrait d'un jeu commercial, écarté |
| C-130 | H, J, KC-130J | 3 | Modélisés par le projet (CC-BY-SA-4.0, [blender/avions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/avions.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés), les trois |
| Drones MALE | MQ-9 Reaper, Patroller | 3 | Modélisés par le projet (CC-BY-SA-4.0, [blender/avions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/avions.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés), les deux |
| Spy'Ranger | — | 3 | Retenu |
| Canadair CL-415 | — | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/avions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/avions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |
| Dash 8 Q400 MR | — | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/avions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/avions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |

## 5. Navires

Les navires de la Marine sont nommés individuellement, mais un modèle par **classe** suffit.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| PHA classe Mistral | — | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/pha-mistral.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/pha-mistral.py), écrit par une IA, sans source tierce, 2026-12-22 ; intégré) ; pont d'envol à environ 22 m de la flottaison et six spots, relevés sur photos (à vérifier) |
| Engins de débarquement | EDA-R, EDA-S, CTM | 1 | Modélisés par le projet (CC-BY-SA-4.0, [blender/eda-r.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/eda-r.py), [eda-s.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/eda-s.py) et [ctm.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/ctm.py), écrits par une IA, sans source tierce, 2026-12-22 ; intégrés) ; rampes relevées, formes relevées sur photos (à vérifier) |
| FREMM | ASM, DA | 2 | Modélisées par le projet (CC-BY-SA-4.0, [blender/flotte.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/flotte.py), écrites par une IA, sans source tierce, 2026-12-23 ; intégrées), les deux |
| FDI | — | 3 | Modélisée, comme les FREMM ; intégrée |
| Porte-avions Charles de Gaulle | — | 1 | Intégré (opération Roscanvel) : modèle de Muhamad Mirza Arrafi (CC-BY-4.0), converti avec les autres navires |
| BRF (classe Jacques Chevallier) | — | 3 | Modélisé, comme les FREMM ; intégré ; passerelle à vérifier |
| SNA classe Suffren | — | 3 | Retenu : coque seule ; en jeu |
| Canot pneumatique de commandos | — | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/pneumatique.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/pneumatique.py), écrit par une IA, sans source tierce ; intégré) ; type exact à vérifier |
| Chasseurs de mines | Tripartite, drones SLAM-F | 3 | Modélisés, comme les FREMM : Tripartite et drone de surface (d'après un drone britannique, à vérifier) ; intégrés |
| Patrouilleurs et vedettes | Océaniques, côtière, gendarmerie maritime, fluviale | 2 | Modélisés, comme les FREMM : patrouilleurs de 80 m (classe Félix Éboué) et de 60 m (Antilles-Guyane), vedettes côtière, de gendarmerie maritime et fluviale ; intégrés |
| SNLE classe Triomphant | Invisibles en jeu | — | Au manifeste (Le Triomphant de MaTte0, Sketchfab, CC-BY-4.0), sans usage tant que les SNLE restent invisibles |

### Navires civils

Navires de colons et d'importations, chargés et déchargés à la main par le joueur ; le ferry et le roulier portent aussi la force d'invasion, que des navettes débarquent (2026-12-15).

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Ferry (passagers et véhicules) | — | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/ferry.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/ferry.py), écrit par une IA, sans source tierce, 2026-12-22 ; intégré) ; gabarit du *Pont-Aven*, sans nom ni marque ; formes relevées sur photos (à vérifier) |
| Paquebot | — | 3 | Modélisé, comme les FREMM ; intégré ; largeur réduite à celle d'un canal, à vérifier |
| Cargo | Porte-conteneurs, vraquier | 2 | Porte-conteneurs : « Low Poly Cargo Ship » de Javier_Fernandez (Sketchfab, CC BY), intégré ; vraquier modélisé, comme les FREMM ; intégré |
| Pétrolier | — | 2 | Modélisé, comme les FREMM ; intégré |
| Navire roulier | — | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/roulier.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/roulier.py), écrit par une IA, sans source tierce, 2026-12-22 ; intégré) ; gabarit des *MN Calao* et *MN Tangara*, sans nom ni marque ; formes relevées sur photos (à vérifier) ; abris de passagers sur le pont : hypothèse du catalogue |
| Bateaux de pêche et de plaisance | Épaves dans les ports | 3 | Modélisés, comme les FREMM : chalutier et voilier, leurs épaves aussi ; intégrés ; les épaves s'échouent autour des ports |

## 6. Constructions

Chaque construction a une barre de vie : prévoir un état **endommagé** si le modèle s'y prête.

| Asset | Priorité | Statut |
|---|---|---|
| Réseau de barbelés | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; trois rouleaux de concertina, 10 m |
| Mur de sacs de sable | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |
| Chevaux de frise | 2 | Modélisés par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) |
| Bastion de gabions (type HESCO) | 2 | Retenu : HESCO de KIDosn (Sketchfab, CC-BY-NC-4.0), `modeles/constructions.p24v` |
| Mur en béton préfabriqué | 2 | Retenu : mur en T « Bremer » de endbored (Sketchfab, CC-BY-4.0), `modeles/constructions.p24v` |
| Fossé, talus / merlon, cratère | 2 | Généré (modification du relief, B-05) |
| Champ de mines / pièges (signalisation) | 3 | Modélisé, comme les barbelés ; intégré |
| Poste de tir surélevé / tour de guet | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; mirador en bois, à sacs de sable |
| Projecteur d'éclairage de périmètre | 3 | Modélisé, comme les barbelés ; intégré |
| Point de contrôle (barrière, guérite) | 2 | Modélisé, comme les barbelés ; intégré |
| Pont d'assaut posé (travure du SPRAT) | 3 | Modélisé, comme les barbelés ; intégré ; dimensions à vérifier |
| Pont flottant : module à l'eau (PFM) | 3 | Modélisé, comme les barbelés ; intégré ; dimensions à vérifier |
| Zone de poser hélicoptère (balisage) | 3 | Modélisée par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrite par une IA, sans source tierce, 2026-12-23 ; intégrée) ; tapis d'aire de poser, panneaux, balises, manche à air |
| Dépôt de carburant (citernes souples ou fixes ; FOB Ouessant) | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; deux citernes souples dans leur cuvette, aire de distribution |
| Dépôt de munitions (conteneurs dans un merlon ; FOB Ouessant) | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; deux conteneurs et une cour dans un merlon de gabions |
| Atelier de maintenance (hangar) | 3 | Modélisé, comme les barbelés ; intégré |
| Hôpital de campagne (tentes, conteneurs ; FOB Ouessant) | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; deux abris et une tente de soins |
| Tente (FOB Ouessant ; bâtie aussi en jeu par l'infanterie) | 1 | Modélisée par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrite par une IA, sans source tierce, 2026-12-23 ; intégrée) |
| Filet de camouflage (FOB Ouessant) | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |
| Abri modulaire : conteneur aménagé (FOB Ouessant) | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) ; se pose bord à bord et s'empile |
| Emplacement d'avion : dalle et marquage au sol (FOB Ouessant) ; chasseur et gros porteur | 1 | Modélisés par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) ; un modèle par gabarit |
| Groupe électrogène | 3 | Modélisé, comme les barbelés ; intégré |
| Point de traitement de l'eau | 3 | Modélisé, comme les barbelés ; intégré ; dimensions à vérifier |
| Fosse commune | 3 | Modélisée, comme les barbelés ; intégrée |
| Site d'incinération (incinérateur) | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) : incinérateur à rideau d'air |
| Barricade d'épaves | 2 | Une épave par élément (break, section 3) ; intégrée |
| Piste sommaire (terre compactée, pour A400M et C-130) | 3 | Dalle modélisée, comme les barbelés ; intégrée |

## 7. Cargaisons et objets

Le modèle de données emballe les ressources : conteneurs, palettes, caisses, lots (P-20), **en beta 1** (2026-12-22) ; fûts et jerricans servent dès la beta aux liquides sur un plateau ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)).

| Asset | Priorité | Statut |
|---|---|---|
| Caisse de munitions (fermée, ouverte), boîte métallique de cartouches | 1 | Modélisées par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrites par une IA, sans source tierce, 2026-12-23 ; intégrées) ; dimensions et contenu accordés aux emballages du mod `base` ; marquages relevés sur photos (à vérifier) |
| Palette vide, et piles des dépôts ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)), sur palettes ou en tas : caisses de 5,56 mm et d'autres munitions, caisses longues de bombes et de missiles, obus de 155 mm, rations, cartons, sacs, planches, gabions pliés, palettes, fûts, jerricans d'essence et d'eau potable, barbelés et piquets | 1 | Modélisées par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrites par une IA, sans source tierce, 2026-12-23 ; intégrées) |
| Conteneur maritime (20 et 40 pieds) | 1 | Retenu : pack de conteneurs de drcrazzie (Sketchfab, CC-BY-4.0), réduit à environ 1 500 triangles, `modeles/constructions.p24v` |
| Fût, jerrican d'essence, jerrican d'eau potable | 1 | Modélisés par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) ; marquages à vérifier |
| Plateforme de largage lourd, avec sa voile affalée (pleine, vide ; opération Roscanvel, 2026-12-08) | 1 | Modélisées par le projet (CC-BY-SA-4.0, [blender/constructions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/constructions.py), écrites par une IA, sans source tierce, 2026-12-23 ; intégrées) : plateforme pleine et vide, élingues, voile en vol et voile affalée |
| Citerne souple | 3 | Modélisée par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrite par une IA, sans source tierce, 2026-12-23 ; intégrée) |
| Autres stocks des dépôts ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)) : cuves d'eau non potable et de retardant, acier, cuivre, laiton, plomb, pneus, chenilles, tubes de canon, corps en housses | 2 | Modélisés par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) |
| Sacs (vivres, sable) | 2 | Modélisés, comme la citerne souple ; intégrés |
| Sac mortuaire | 2 | Modélisé, comme la citerne souple ; intégré |
| Parachute de personnel, ouvert | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrit par une IA, sans source tierce, 2026-12-23 ; intégré) |
| Mobilier urbain : lampadaire, abribus, poubelle, banc (semé par le client le long des rues, par hachage, comme les arbres ; sans effet en jeu) | 3 | Modélisés par le projet (CC-BY-SA-4.0, [blender/objets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/objets.py), écrits par une IA, sans source tierce, 2026-12-23 ; intégrés) ; semés par le client (2026-12-25) |
| Signalisation : feu tricolore, panneaux stop, cédez le passage, danger, sens interdit, route prioritaire, limitation à 50 km/h, direction (posés par le client là où la chaîne les a rangés dans les tiles, [C-09](../../OPEN-PROBLEMS.md#c-09--routes-et-ponts-à-lécran) ; sans effet en jeu) | 3 | Modélisés, comme le mobilier urbain ; intégrés ; posés par le client (2026-12-25), sauf danger et limitation : aucune donnée ne dit où ils sont |
| Tête de tunnel générique, à chaque entrée de tunnel ([C-09](../../OPEN-PROBLEMS.md#c-09--routes-et-ponts-à-lécran)) | 3 | À modéliser par le projet |

## Munitions en vol

Une bombe, un missile ou un obus de 155 mm apparaît en vol comme une unité, que la caméra suit comme un véhicule : il a un **modèle 3D** (décision du 2026-12-10). Un modèle de base par famille ; les variantes ne changent que le marquage. Noms des munitions : ceux de [RESOURCES.md](../resources/RESOURCES.md).

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Bombe AASM Hammer | AASM Hammer, AASM Hammer incendiaire (arme fictive : même corps, marquage propre) ; kit à vérifier | 1 | Modélisée par le projet (CC-BY-SA-4.0, [blender/munitions.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/munitions.py), écrite par une IA, sans source tierce ; intégrée) |
| Obus de 155 mm | Obus de 155 mm explosif, fumigène, éclairant, BONUS, guidé | 1 | Modélisés, comme la bombe ; intégrés |
| Bombe GBU | GBU-12, modèle à vérifier | 3 | Modélisée, comme la bombe AASM ; intégrée |
| Roquette de 227 mm (GMLRS) | LRU | 3 | Modélisée, de même ; intégrée |
| Roquette de 68 mm | Tigre, Guépard | 3 | Modélisée, de même ; intégrée |
| Obus de 76 mm | Frégates | 3 | Modélisé, de même ; intégré |
| Missiles antichars | Akeron MP, Hellfire, HOT | 2 | Modélisés, de même ; intégrés |
| Missiles sol-air et air-air | Mistral, VT1, MICA, Meteor, Aster 15, Aster 30 | 2 | Modélisés, de même ; intégrés |
| Missiles antinavires et de croisière | Exocet, MdCN, SCALP | 3 | Modélisés, de même ; intégrés |
| Armes nucléaires | ASMP-A, M51 | 3 | Modélisées, de même ; intégrées |

Formes et marquages relevés sur des photographies, aux dimensions publiques : à vérifier. Le client affiche le modèle des munitions que le catalogue connaît (AASM Hammer et son incendiaire, GBU, obus de 155 mm explosif et éclairant, obus de 76 mm, roquettes de 68 et 227 mm, Hellfire, HOT, ASMP-A, M51) ; les autres attendent leur place dans le jeu.

## 8. Végétation

Les arbres sont placés au chargement depuis les données ([B-04](../../OPEN-PROBLEMS.md#b-04--végétation)). Le feu brûle la végétation par cases de 2 m : les arbres d'une case qui a brûlé prennent un état **brûlé**.

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Arbre feuillu | Chêne, hêtre, frêne, châtaignier, platane, bouleau, tilleul, peuplier ; fruitiers : pommier, poirier, olivier ; brûlé | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v3 ; intégré) ; hiver : rameaux nus, pour les essences à feuilles caduques ([A-11](../../OPEN-PROBLEMS.md#a-11--météo-et-marées)) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |
| Conifère | Sapin, épicéa, pin maritime, pin sylvestre ; brûlé | 1 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v3 ; intégré) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |
| Haie, buisson | Noisetier | 2 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v3 ; intégré) ; hiver : rameaux nus, pour les essences à feuilles caduques ([A-11](../../OPEN-PROBLEMS.md#a-11--météo-et-marées)) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |
| Végétation tropicale (outre-mer) | Fromager, manguier, flamboyant, arbre de forêt tropicale, cocotier, palmier royal, bananier, palmier en éventail | 3 | Modélisé par le projet (CC-BY-SA-4.0, [blender/arbres.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/arbres.py), sans source ni IA ; décision du 2026-12-03, rendu validé, format v3 ; intégré) ; état brûlé : une version par essence (même squelette, sans feuillage ni rameaux fins, écorce calcinée) |

### Textures du monde

Textures **tuilables**, ramenées autour de leur moyenne (la teinte vient du jeu, E-01) : de loin, les façades sont dessinées par le shader ; de près, les bâtiments ont leurs matières (`modeles/matieres.p24m`) ; les styles régionaux choisissent les textures (B-02).

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Murs | Pierre, granite, brique, crépi, béton, bois, tôle, colombages | 1 | Intégrés (Poly Haven, CC0-1.0, `batiments.p24t`) : pierre, meulière, enduit (crépi, béton, aggloméré), brique, bois ; granite et colombages à trouver |
| Toits | Ardoise, tuile plate, tuile canal, zinc, tôle, béton | 1 | Intégrés (Poly Haven, CC0-1.0, `batiments.p24t`) : tuiles (une texture pour la plate et la canal), ardoise, tôle et zinc (une texture), béton (toit-terrasse) ; tuile canal et zinc propres à trouver |
| Sol | Herbe, champ, forêt, sable, asphalte, pavés, terre | 1 | Intégrés (Poly Haven, CC0-1.0, `sol.p24t`) : herbe, terre, sous-bois, lande, sable, roche, asphalte, pavés ; champ (cultures) à trouver |


## Effets

Planches animées (flipbooks) rendues par le projet dans Blender, depuis des simulations Mantaflow de feu, de fumée et d'explosion ([A-06](../../OPEN-PROBLEMS.md#a-06--feu), [E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)) : niveau de Factorio. Exceptions dessinées par le moteur volumétrique du client (2026-12-17) : nuages, champignon nucléaire, fumée des grands incendies et pyrocumulus.

| Effet | Usage | Priorité | Statut |
|---|---|---|---|
| Flammes au sol | cases de végétation en feu | 1 | Intégrées : planche de flammes de [blender/effets.py](https://github.com/labatailledefrance/beta1-assets/blob/main/blender/effets.py) (Mantaflow) |
| Flammes de cime | sommet des arbres des cases en feu | 1 | Intégrées (même planche) |
| Fumée | panache des incendies, poussé par le vent | 1 | Intégrée : planche de fumée de `blender/effets.py` |
| Fumée des grands incendies, pyrocumulus | grands feux, tempête de feu | 2 | Intégrés, sans planche : moteur volumétrique du client ([C-07](../../OPEN-PROBLEMS.md#c-07--feu-et-fumée-à-grande-échelle)) |
| Braises | étincelles au vent | 1 | Intégrées : calculées et dessinées par le GPU, sans planche |
| Explosion | bombe, bombe incendiaire, obus | 1 | Intégrée : planche d'explosion de `blender/effets.py` (boule de feu, puis fumée qui monte), jouée une fois à la taille du souffle (tirée du rendement, 2026-12-19), plus longue et plus rouge pour une munition incendiaire |
| Départ du coup | tir du CAESAR (opération Roscanvel) | 1 | Intégré : la planche d'explosion, petite et brève, à la bouche du canon, fumée plus claire ; reste le recul de la pièce |
| Écran de fumée | Grenades fumigènes, obus fumigènes (mortier, 155 mm) | 2 | À rendre |
| Gaz lacrymogène | Grenades lacrymogènes | 3 | À rendre |
| Obus éclairant | fusée sous parachute et sa lumière (obus de mortier et de 155 mm éclairants) | 3 | En partie : lumière calculée par le client, voile en traits ; la fusée à rendre |
| Effondrement d'un bâtiment | bouffée de poussière quand il s'affaisse (souffle d'une explosion, bombes comprises, B-02) | 2 | Intégré, sans planche : shader du client, des nuages à la taille du bâtiment qui roulent autour des gravats |
| Feu de bâtiment | flammes aux fenêtres et au toit, fumée | 2 | Intégré : planches de flammes et de fumée de `blender/effets.py`, à la taille du bâtiment |
| Explosion nucléaire | double éclair, boule de feu, champignon (ASMP-A, M51) | 2 | Pas de planche : dessinée par le client, champignon dans le moteur volumétrique des nuages ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)) ; prototype P-27 |
| Jet du lance-flammes | spécialiste incendiaire | 3 | Intégré, sans planche : shader du client |
| Largage d'eau, de retardant ; jet d'une lance | Canadair, Dash 8, engins de pompiers | 3 | Intégrés, sans planche : shader du client. Un voile qui s'ouvre en tombant puis un nuage de gouttes ; un jet continu, qui balaie d'une flamme à l'autre et rejaillit où il frappe. Sur la carte, vu de loin, un largage reste en traits |

## 9. Sons

| Asset | Variantes à couvrir | Priorité | Statut |
|---|---|---|---|
| Tirs d'armes légères | Par arme (HK416F, Minimi, MAG 58, Hécate II…), proche et lointain | 1 | À trouver ; en attendant, trois tirs de fusil et deux de mitrailleuse (OpenGameArt, CC0-1.0), intégrés |
| Explosions | Grenade, obus, roquette, bombe ; proche et lointain | 1 | Une proche et une lointaine intégrées (OpenGameArt, CC0-1.0), dont les coups de canon de 25 et 120 mm sont tirés ; une par type à trouver |
| Artillerie | Départ du coup de 155 mm, sifflement de l'obus en vol | 1 | À trouver (opération Roscanvel) |
| Canons et mortiers | 20, 30, 40 mm CTA, 76 mm ; départ d'un obus de mortier | 2 | À trouver |
| Départs | Roquette (AT4, 68 mm, 227 mm), missile, grenade de 40 mm | 2 | À trouver |
| Zombies | Cris isolés, râles, rumeur de foule, course | 1 | Dix cris et râles intégrés (OpenGameArt, CC0-1.0) ; rumeur de foule et course à trouver |
| Moteurs | Véhicule à roues, chenillé, camion, hélicoptère, avion à réaction (et postcombustion), turbopropulseur, navire | 2 | Un moteur pour tous les véhicules (OpenGameArt, CC0-1.0), rotor et réacteur synthétisés par le projet, intégrés ; chenillé, camion, postcombustion, turbopropulseur et navire à trouver |
| Chantier | Pelle, marteau, engin, scie | 3 | À trouver |
| Feu | Incendie, lance-flammes, lance à incendie (jet, motopompe), largage d'eau | 3 | Provisoires, joués : incendie, jet et largage synthétisés ; lance-flammes et motopompe à trouver |
| Ambiance | Vent, pluie, ville vide, mer, oiseaux | 2 | Vent et mer intégrés (OpenGameArt, CC0-1.0) ; pluie, ville vide et oiseaux à trouver |
| Radio | Bruits de transmission | 3 | À trouver |
| Interface | Clic, ordre donné, alerte, vote | 2 | À trouver |
| Effondrement d'un bâtiment | fracas, chute de gravats | 2 | À trouver |
| Explosion nucléaire | proche et lointaine : grondement long, qui n'arrive qu'avec le choc | 2 | Intégrée : synthétisée par le client selon la distance |
| Musique | Facultatif | 3 | À trouver |

## 10. Interface

| Asset | Priorité | Statut |
|---|---|---|
| Police de caractères (OFL-1.1 ou CC0-1.0, accents français) | 1 | Intégrées : VT323, Jersey 10 (titres), OpenDyslexic (option d'accessibilité pour la dyslexie) et DotGothic16 (OFL-1.1) |
| Icônes des ordres (déplacer, waypoints, patrouilles, axe de frappe, axe de largage, se poser, vol stationnaire, embarquer, débarquer, construire, bâtir, charger, décharger, mission de feu, incinérer, ordres permanents, destruction, frappe nucléaire… : ceux des fiches, liste dans l'inventaire) | 1 | À trouver |
| Icônes des ressources (une par ressource de [RESOURCES.md](../resources/RESOURCES.md)) | 2 | À trouver |
| Icônes des lieux (CTM, FOB, CNPE, barrage, base aérienne, aérodrome, gare, port, mairie, survivants, base et dépôt militaires, raffinerie et dépôt pétrolier, usine d'armement, hôpital, eau potable) | 2 | À trouver ; en attendant, disques de couleur dessinés par le client |
| Symboles des couches dynamiques (coupures, ponts à charge limitée, ports minés, alertes, météo, régions électriques) | 2 | À trouver |
| Icônes des alertes (unité attaquée, munitions basses, carburant bas, colonie menacée, colonie affamée, survivants à bout de vivres, pont détruit, avion qui attend une piste bloquée, chantier bloqué) et du vote | 2 | À trouver |
| Pictogrammes des chantiers bloqués (matériaux, bâtisseurs, emprise occupée), au-dessus du chantier (2026-12-13) | 2 | À trouver |
| Curseurs | 2 | À trouver |

----

## Questions ouvertes

- Monuments fidèles : où trouver les modèles ? Les trois premiers sont modélisés par le projet sur les emprises de la BD TOPO, sans OpenStreetMap (2026-12-27). Décidé auparavant (2026-11-30) : les **modéliser** au niveau de détail de Project Zomboid à partir des parties de bâtiments d'OpenStreetMap (Simple 3D Buildings), acceptés dans `base` sous **ODbL** ([E-01](../../OPEN-PROBLEMS.md#e-01--volume-de-contenu)), plutôt que des scans photogrammétriques, trop lourds et non éditables. Liste à écrire ([B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)).
