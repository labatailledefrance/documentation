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

Restent à recenser : Thales (optronique, radars, munitions de TDA), Safran (moteurs, dont M88), les arsenaux de l'État, et les munitions de petit calibre (aucune fabrication en France identifiée, à vérifier).

## Rôle en jeu

- Une usine remise en service **produit** ce que son site fabriquait, à partir de matières premières ([RESOURCES.md](../resources/RESOURCES.md#matières-premières-et-production)). Elle travaille **lot après lot**, une recette à la fois, choisie par n'importe quel joueur dans l'affichage Logistique ; matières et produits passent par ses dépôts ([A-09](../../OPEN-PROBLEMS.md#a-09--logistique-et-production)).
- **Ce que fait chaque famille** en beta 1 (2026-12-25, recommandation adoptée par défaut, révisable) :

| Famille | Sites | Fabrique |
|---|---|---|
| Munitions | KNDS La Chapelle-Saint-Ursin et Tarbes | Laiton, cartouches (dont calibre 12), grenades, obus et mortiers explosifs |
| Explosifs et poudres | Eurenco | Explosifs, poudres et propergols, charges propulsives |
| Missiles | MBDA | Akeron MP, Mistral |
| Blindés | Arquus, KNDS Roanne, Tulle et Saint-Chamond | Pièces détachées, chenilles, tubes de canon |
| Aéronautique et navale | Dassault Aviation, Airbus Helicopters, Naval Group | Pièces détachées |

- Elle consomme de l'**Électricité** et de la main-d'œuvre : les sapeurs et les ouvriers de sa garnison. Le double de l'effectif exigé la fait aller deux fois plus vite. Dans une région éteinte, elle peut tourner sur **groupes électrogènes**, alimentés en **Gazole routier**, comme le [CTM de Rosnay](ctm-rosnay.md).
- Une usine de blindés, de navires ou d'aéronefs produit de **nouvelles unités** ; leur équipage est pris dans la main-d'œuvre. En beta 1, elle ne fait encore que des pièces.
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
- Les usines de blindés, de navires et d'aéronefs produisent de nouvelles unités, avec un équipage pris dans la main-d'œuvre (2026-11-27, recommandation adoptée par défaut, révisable).
- Production adaptée dans la famille de production du site (2026-11-27, recommandation adoptée par défaut, révisable).
- Groupes électrogènes possibles dans une région éteinte (2026-11-27, recommandation adoptée par défaut, révisable).
- Une recette à la fois, au choix des joueurs ; la garnison est le personnel de l'usine (2026-12-25, recommandations adoptées par défaut, révisables).

## Questions ouvertes

- Aucune pour l'instant.
