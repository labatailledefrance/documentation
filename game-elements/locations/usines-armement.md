# Usines d'armement

## Identité

- Type : sites de production de l'industrie de défense : munitions, poudres et explosifs, missiles, véhicules blindés, navires, aéronefs.
- Liste : **écrite à la main** (identifiants BD TOPO). Recensement du 2026-11-27, tiré de Wikipédia (pages des industriels) ; les sièges, bureaux d'études et centres d'essais sans production sont exclus. **À vérifier** : la production de chaque site et son état en 2030.

| Industriel | Site (commune, département) | Production |
|---|---|---|
| KNDS France | Roanne (Loire) | Véhicules blindés |
| KNDS France | La Chapelle-Saint-Ursin (Cher) | Munitions : grenades, moyen calibre, char, artillerie |
| KNDS France | Tarbes (Hautes-Pyrénées) | Composants pyrotechniques, têtes de torpilles |
| KNDS France | Tulle (Corrèze), Saint-Chamond (Loire) | À vérifier |
| Eurenco | Sorgues (Vaucluse) | Explosifs (hexogène, NTO) |
| Eurenco | Bergerac (Dordogne) | Poudres, nitrocellulose (usine redémarrée en 2023) |
| MBDA | Selles-Saint-Denis (Loir-et-Cher) | Assemblage des missiles |
| MBDA | Bourges (Cher) | Équipements et structures de missiles |
| Naval Group | Cherbourg-en-Cotentin (Manche) | Sous-marins |
| Naval Group | Indret (Loire-Atlantique) | Propulsion navale, dont nucléaire |
| Naval Group | Lorient (Morbihan) | Navires de surface (frégates) |
| Naval Group | Ruelle-sur-Touvre (Charente) | Équipements de sous-marins |
| Naval Group | Gassin (Var) | Torpilles |
| Arquus | Marolles-en-Hurepoix (Essonne) | Véhicules (plus de la moitié de la production) |
| Arquus | Garchizy (Nièvre), Fourchambault (Nièvre), Limoges (Haute-Vienne), Saint-Nazaire (Loire-Atlantique), Lisses (Essonne), Saint-Germain-Laval (Loire) | Véhicules et pièces ; production par site à vérifier |
| Dassault Aviation | Mérignac (Gironde) | Assemblage final des avions |
| Dassault Aviation | Cergy (Val-d'Oise), Martignas-sur-Jalle (Gironde), Anglet (Pyrénées-Atlantiques), Seclin (Nord), Poitiers (Vienne), Argonay (Haute-Savoie) | Fuselages, voilures, composites, pièces de structure, verrières et pyrotechnie, commandes de vol |
| Airbus Helicopters | Marignane (Bouches-du-Rhône) | Hélicoptères |
| Airbus Helicopters | Dugny (Seine-Saint-Denis) | Pales |
| FN Herstal, Cheddite, Nobelsport | Clérieux (Drôme) | Cartouches de 5,56 et de 7,62 mm, à partir de 2029 ([DGA](https://www.defense.gouv.fr/dga/actualites/dga-attribue-marche-production-munitions-petit-calibre-france)) |

Restent à recenser : Thales (optronique, radars, munitions de TDA), Safran (moteurs, dont M88) et les arsenaux de l'État.

## Rôle en jeu

- Une usine remise en service **produit** ce que son site fabriquait, à partir de matières premières ([RESOURCES.md](../resources/RESOURCES.md#matières-premières-et-production)). Elle travaille **lot après lot**, une recette à la fois, choisie par n'importe quel joueur dans l'affichage Logistique ; matières et produits passent par ses dépôts ([A-09](../../OPEN-PROBLEMS.md#a-09--logistique-et-production)).
- **Ce que fait chaque famille** en beta 1 (2026-12-25, recommandation adoptée par défaut, révisable) :

| Famille | Sites | Fabrique |
|---|---|---|
| Munitions | KNDS La Chapelle-Saint-Ursin et Tarbes, Clérieux | Laiton, cartouches (dont calibre 12), grenades, obus et mortiers explosifs |
| Explosifs et poudres | Eurenco | Explosifs, poudres et propergols, charges propulsives |
| Missiles | MBDA | Akeron MP, Mistral |
| Véhicules légers et camions | Arquus | VT4, PVP, VBL, VPS, GBC 180, pièces détachées |
| Blindés | KNDS Roanne, Tulle et Saint-Chamond | Griffon, Serval, Jaguar, VBCI, CAESAR, pièces détachées, chenilles, tubes de canon |
| Avions | Dassault Aviation Mérignac | Rafale C et M, pièces détachées |
| Hélicoptères | Airbus Helicopters Marignane | Guépard, NH90 Caïman, Caracal, Tigre HAD, pièces détachées |
| Navires | Naval Group Lorient et Cherbourg | CTM, EDA-S, vedette côtière, patrouilleur outre-mer, frégate de défense et d'intervention, pièces détachées ; ni sous-marin, ni porte-avions |
| Pièces | Les autres sites de Dassault Aviation, d'Airbus Helicopters et de Naval Group | Pièces détachées |

- Elle consomme de l'**Électricité** et de la main-d'œuvre : les sapeurs et les ouvriers de sa garnison. Le double de l'effectif exigé la fait aller deux fois plus vite.
- Les **colons** des environs viennent y travailler d'eux-mêmes (2026-12-26, recommandations adoptées par défaut, révisables) : des **chimistes** pour les explosifs, des **électriciens** pour les missiles, des **soudeurs** pour le reste, puis qui veut, moins efficace. À pleins postes, elle va bien plus vite qu'avec sa seule garnison : une colonie à côté d'une usine vaut mieux qu'une garnison doublée ([A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- Dans une région éteinte, elle peut tourner sur **groupes électrogènes**, alimentés en **Gazole routier**, comme le [CTM de Rosnay](ctm-rosnay.md).
- Une usine de véhicules, de blindés, de navires ou d'aéronefs produit de **nouvelles unités** (2026-12-26, recommandations adoptées par défaut, révisables) :
  - l'engin sort **neuf, le plein fait, sans munitions** : son carburant fait partie des matières du lot ;
  - son **équipage** est pris dans la garnison de l'usine, **au-delà de l'effectif exigé** pour la tenir ; ces personnes montent à bord et ne comptent plus parmi les unités à pied ;
  - un véhicule sort sur la route la plus proche qu'il peut prendre, et forme un groupe à lui seul ; un hélicoptère sort devant l'usine ; un avion prend l'emplacement libre à son gabarit le plus proche, un navire le mouillage libre le plus proche ;
  - tant qu'il n'a pas d'équipage ou de place, l'engin fini **attend dans l'usine**, qui ne fait rien d'autre ; une alerte le dit.
- **Production adaptée** : une usine peut produire autre chose que ce que son site fabriquait, **dans sa famille** de production (des munitions anti-zombies dans une usine de munitions).
- Les composants que la France ne fabrique pas restent importés ([G-03](../../OPEN-PROBLEMS.md#g-03--importations)).

## Prise de contrôle

- Y installer une **garnison du génie** de 10, civil ou militaire (règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)).

## Remise en service

- Une usine est intacte mais à l'arrêt ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)) : elle redémarre une fois tenue, alimentée en électricité et pourvue de matières premières. Un **reste de matières premières** et de Gazole routier y attend (2026-12-25, recommandation adoptée par défaut, révisable).

## Données

- Emprises : BD TOPO, d'après la liste écrite à la main ; OpenStreetMap en complément.

## Décisions

- Liste écrite à la main des sites de production ; sièges et centres d'essais exclus.
- Une usine produit ce que son site fabriquait ; elle a besoin d'électricité et d'ouvriers.
- Garnison du génie : 10.
- Les usines de blindés, de navires et d'aéronefs produisent de nouvelles unités, avec un équipage pris dans la main-d'œuvre (2026-11-27, recommandation adoptée par défaut, révisable) : dans la garnison, au-delà de l'effectif exigé ; sans équipage ou sans place, l'engin attend dans l'usine (2026-12-26, recommandation adoptée par défaut, révisable).
- Production adaptée dans la famille de production du site (2026-11-27, recommandation adoptée par défaut, révisable).
- Groupes électrogènes possibles dans une région éteinte (2026-11-27, recommandation adoptée par défaut, révisable).
- Une recette à la fois, au choix des joueurs ; la garnison est le personnel de l'usine (2026-12-25), avec les colons qui y travaillent (2026-12-26, recommandations adoptées par défaut, révisables).

- L'usine de cartouches de **Clérieux**, annoncée pour 2029, tourne au début de l'invasion comme les autres : elle est dans le jeu, dans la famille des munitions (2026-12-27, recommandation adoptée par défaut, révisable).

## Questions ouvertes

- Aucune pour l'instant.
