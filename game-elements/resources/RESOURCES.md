# Ressources

Liste commune des ressources du jeu. Les fiches d'unités reprennent ces noms exacts, afin que la chaîne logistique reste lisible : quelle unité dépend de quoi, et ce qui s'arrête quand un stock s'épuise.

Les quantités et les taux de consommation seront définis dans le mod `base`, en tests de jeu ([D-06](../../OPEN-PROBLEMS.md#d-06--équilibrage)).

----

## Principes

- **Tout ce qui est consommé a été produit, transporté et livré.** Une munition tirée a d'abord été fabriquée à partir de matières premières, puis acheminée jusqu'à l'unité.
- **Importations** : le pétrole brut, l'électronique et les composants que la France ne fabrique pas (dont les pièces américaines) sont fournis par des pays non spécifiés. Leur livraison n'est pas simulée : ils s'ajoutent aux stocks des ports d'outre-mer environ toutes les deux semaines. Le joueur les charge ensuite sur ses navires, les achemine à vitesse réelle et les décharge ; la logistique reste complète ([G-03](../../OPEN-PROBLEMS.md#g-03--importations)). Au début de la partie, tout vient de l'outre-mer.
- **Production de l'outre-mer** (2026-12-26, recommandation adoptée par défaut, révisable) : vivres, soins, habillement, matériaux de construction et emballages y sont produits, et s'ajoutent aux mêmes stocks, au même rythme.
- **Les stocks existants sont présents dans le jeu.** Au début de la partie, le joueur dispose des stocks réels de l'arsenal français (dépôts, soutes, navires), en quantités réduites par la guerre.
- **L'efficacité est fidèle à la réalité.** Une munition conçue contre des blindés reste peu efficace contre des zombies. C'est au joueur de s'adapter, en fabriquant des munitions adaptées et en les livrant sur place.
- **La main-d'œuvre est une ressource.** Les soldats, les ouvriers et les civils doivent être nourris, soignés et logés. Sacrifier des civils a un coût réel : la perte de main-d'œuvre.
- **Chaque objet a une masse et un volume.** La cargaison est gérée au détail, par lots (voir [SYSTEMES.md](../systemes/SYSTEMES.md#cargaison-et-logistique)).
- **Une ressource par variante** (2026-12-02, recommandation adoptée) : dès qu'une munition s'emploie différemment (explosif, fumigène, éclairant ; missile sol-air ou antichar), chaque variante est une ressource à part, sous son propre nom ci-dessous ([D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)).
- **Unité de compte** : chaque ressource se compte en litres, en kilogrammes ou en pièces ; une munition se compte **au coup** (cartouche, obus, roquette, missile, bombe), un carburant **au litre**. Masse et volume sont donnés par unité, emballage compris (tant que les caisses, palettes et conteneurs, prévus en beta 1, ne sont pas faits, [D-05](../../OPEN-PROBLEMS.md#d-05--inspection-de-la-cargaison)). Ni l'électricité, ni la main-d'œuvre, ni la terre (prise sur place) ne sont des ressources transportables.

----

## Carburants

| Ressource | Utilisateurs | Notes |
|---|---|---|
| **F-34** | Véhicules terrestres, aéronefs de l'armée de Terre et de l'armée de l'Air | Kérosène militaire (équivalent JP-8). Carburant unique terre-air. |
| **F-44** | Aéronefs embarqués (Rafale M, hélicoptères de la Marine) | Kérosène à point éclair élevé (équivalent JP-5), exigé à bord des navires. En beta 1, la soute d'aviation des PHA porte du F-34, celui des hélicoptères de l'armée de Terre. |
| **F-76** | Navires à propulsion classique | Gazole marine ; produit par les raffineries, livré aussi en outre-mer avec les importations. |
| **Gazole routier** | Véhicules civils, engins de pompiers (F-34 à défaut), groupes électrogènes (dont ceux du CTM de Rosnay, des hôpitaux, des usines, des raffineries et des usines d'eau potable hors région alimentée, des centrales à redémarrer et ceux que bâtit une base) | Stocks civils récupérables dans les stations et les dépôts. Utilisable en dépannage par certains véhicules militaires : véhicules légers, camions, dépanneurs à roues. Ils n'en prennent que là où le F-34 manque ; les blindés n'en prennent pas (2026-12-25). |
| **Essence** | Petits moteurs, voitures, motos et scooters récupérés | Également matière première des armes incendiaires improvisées. |
| **Jet A-1** | Aviation civile, Canadair | Proche du F-34 ; stocks dans les aéroports civils. Les bombardiers d'eau (Canadair, Dash 8) en prennent là où le F-34 manque (2026-12-25). |
| **Combustible nucléaire** | Charles de Gaulle, SNA | Rechargement très rare, hors logistique courante. |

## Énergie

- **Électricité** : réseau, groupes électrogènes, centrales. Une [centrale nucléaire](../locations/cnpe.md) ou un [barrage](../locations/barrages.md) remis en service alimente sa région indéfiniment, sans approvisionnement. Pas de centrales thermiques dans le jeu. L'outre-mer a l'électricité d'office. Indispensable aux [usines d'armement](../locations/usines-armement.md), aux [raffineries](../locations/raffineries.md), aux [hôpitaux](../locations/hopitaux.md), aux [usines d'eau potable](../locations/eau-potable.md) et à la recharge des batteries.
- **Batteries et piles** : radios, vision nocturne, drones, désignateurs laser. Elles se rechargent là où il y a du courant. En beta 1, l'optique de nuit des soldats et les drones du télépilote en consomment ; les radios et les désignateurs, non ([A-11](../../OPEN-PROBLEMS.md#a-11--météo-et-marées)).
- **Bois** : combustible de l'incinération des corps et du chauffage.

## Munitions

### Armes légères

- **9×19 mm** : pistolets.
- **5,56×45 mm OTAN** : HK416F, Minimi.
- **7,62×51 mm OTAN** : HK417, MAG 58, mitrailleuses de tourelleau.
- **12,7×99 mm** : mitrailleuses lourdes, Hécate II.
- **Calibre 12** : fusils à pompe (dotation limitée ; candidat sérieux pour la production adaptée).
- **Grenades de 40 mm** : lance-grenades individuels et automatiques.
- **Grenades à fragmentation**, **Grenades fumigènes**, **Grenades lacrymogènes**, **Grenades incendiaires** : grenades à main.

### Canons

- **20 mm** : canons d'appoint (navires, anciens hélicoptères).
- **25×137 mm explosif** et **25×137 mm perforant** : VBCI.
- **30×113 mm** : Tigre.
- **30×150 mm** : Rafale.
- **40 mm CTA** : Jaguar (munition télescopée ; fabricable en France).
- **Obus de 40 mm** : patrouilleurs (modèle à vérifier).
- **76 mm** : frégates.

### Artillerie et chars

- **Obus de mortier de 81 mm explosif**, **Obus de mortier de 81 mm fumigène**, **Obus de mortier de 81 mm éclairant**.
- **Obus de mortier de 120 mm explosif**, **Obus de mortier de 120 mm fumigène**, **Obus de mortier de 120 mm éclairant**.
- **Obus de 155 mm explosif**, **Obus de 155 mm fumigène**, **Obus de 155 mm éclairant**, **Obus de 155 mm BONUS** (antichar à sous-munitions), **Obus de 155 mm guidé** (modèle à vérifier).
- **Obus de 120 mm explosif** et **Obus de 120 mm flèche** (APFSDS, « sabot ») : chars Leclerc.
- **Charges propulsives** : modulaires pour le 155 mm.

### Roquettes et missiles

- **Roquettes de 68 mm** : hélicoptères (variantes à vérifier).
- **Roquettes de 227 mm** (GMLRS) : LRU.
- Missiles antichars : **Akeron MP**, **Hellfire**, **HOT** (Gazelle, à vérifier en 2030).
- **Roquettes de 84 mm** : lance-roquettes antichars de l'infanterie (modèle à vérifier).
- Missiles sol-air et air-air : **Mistral**, **VT1** (Crotale NG, à vérifier), **MICA**, **Meteor**, **Aster 15**, **Aster 30**.
- Missiles antinavires et de croisière : **Exocet**, **MdCN**, **SCALP**.
- Torpilles : **MU90**, **F21**.

### Bombes

- Bombes guidées : **AASM Hammer**, **AASM Hammer incendiaire** (arme **fictive**, propre au jeu : allume la végétation, [Rafale](../units/aerien/rafale.md)), **GBU**.

### Armes nucléaires

- **ASMP-A (tête TNA, 300 kt)** : stockés sur le Charles de Gaulle, tirés uniquement par des Rafale M partis du porte-avions. Explosion aérienne à 1,5 km d'altitude : boule de feu 600 m, rayonnement thermique de l'ordre de 7 km (selon la fluence), souffle de l'ordre de 13 km (selon la surpression).
- **M51 (MIRV : dix têtes TNO de 100 kt, une cible chacune, 2026-12-18)** : emportés par les SNLE ; explosion aérienne à 1 km d'altitude : boule de feu 500 m, rayonnement thermique de l'ordre de 4 km (selon la fluence), souffle de l'ordre de 9 km (selon la surpression) ; utilisables seulement si le joueur contrôle le [CTM de Rosnay](../locations/ctm-rosnay.md).
- Pas de dimension politique : leur emploi est un choix tactique comme un autre.

### Explosifs du génie

- **Explosifs de démolition** (pains de plastic, charges).
- **Mines et pièges**.
- **Détonateurs et cordeau**.

### Munitions adaptées (à fabriquer)

Munitions absentes ou rares dans les stocks réels, que le joueur peut produire pour mieux combattre les zombies. Liste ouverte :

- Obus de 120 mm à mitraille (« canister ») pour les chars.
- Obus de 25, 30 et 40 mm à fragmentation ou à éclatement programmé, en plus grand nombre.
- Obus de 155 mm à fragmentation optimisée contre les hordes.
- Cartouches de calibre 12 à chevrotine.
- Munitions et grenades incendiaires.
- **Carburant épaissi pour lance-flammes** : produit à partir d'Essence ou de Gazole routier ([spécialiste incendiaire](../units/infanterie/specialiste-incendiaire.md)).

## Vivres et eau

- **Rations de combat**.
- **Vivres frais et en vrac** : cuisines de campagne (repas chaud des soldats logés près d'un dépôt), cantines des usines.
- **Eau potable**.
- **Eau non potable** : lutte contre les incendies, décontamination, industrie ; bue faute d'**Eau potable**, elle rend parfois malade.
- **Retardant** : produit de lutte contre les incendies, chargé au sol (Dash 8).

## Santé

- **Matériel médical** : pansements, garrots, kits de suture.
- **Médicaments** : antalgiques, antibiotiques, anesthésiques.
- **Sang et produits sanguins**.

## Hygiène et traitement des corps

- **Corps** (2026-12-02, recommandation adoptée) : corps de zombies et d'humains, ressource du catalogue comptée à la pièce ; ramassés, transportés et déchargés comme toute cargaison, puis traités en fosse commune ou par incinération ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- **Sacs mortuaires** : évacuation des corps ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)) ; un par corps ramassé, pris dans l'inventaire de qui le ramasse. Aucune usine n'en fait : ils viennent des stocks de départ et des ports d'outre-mer.

## Habillement

- **Vêtements chauds** et **couvertures** : protègent du froid, donc des maladies ([A-17](../../OPEN-PROBLEMS.md#a-17--maladies)).

## Maintenance

- **Pièces détachées** : moteurs, transmissions, électronique. Les pièces américaines (Reaper notamment) ne sont pas produites en France : elles sont importées (voir *Importations*).
- Les réparations se font en atelier ou dans une base militaire tenue, l'entretien des aéronefs dans une base aérienne tenue ou sur un navire ([SYSTEMES](../systemes/SYSTEMES.md#véhicules)).
- **Pneus** et **chenilles** : pris par la réparation d'un véhicule à roues, ou chenillé, et par les engins neufs. Les chenilles se font dans une usine de blindés ; aucun site du jeu ne fait de pneus, qui viennent avec les importations (2026-12-26, recommandation adoptée par défaut, révisable).
- **Tubes de canon** : pièce de rechange des canons, gardée pour la production ([A-09](../../OPEN-PROBLEMS.md#a-09--logistique-et-production)). **Pas d'usure en beta 1** (2026-12-14) : un tube ne s'use pas au tir, comme la surchauffe et le changement de canon, non simulés ([SYSTEMES](../systemes/SYSTEMES.md#périmètre)).
- **Lubrifiants et liquides techniques** : produits par les raffineries, avec les carburants (2026-12-26, recommandation adoptée par défaut, révisable).

## Matériaux de construction

Pris par les chantiers à un dépôt, ou à un véhicule logistique à l'arrêt, à moins de 300 m (portée des matériaux, au catalogue, par type de construction), même hors de son rayon ([CONSTRUCTIONS.md](../constructions/CONSTRUCTIONS.md)). La **terre** de remplissage et de remblai se prend sur place : elle n'est jamais transportée.

- **Gabions HESCO** : cellules repliées, remplies de terre sur place.
- **Éléments en béton préfabriqués** : murs en T (type Bremer), blocs.
- **Conteneurs maritimes 20 pieds** et **Conteneurs maritimes 40 pieds** : vides, posés en abri, en stockage, en logement ou en mur ; remplis de fret pour le transport (2026-12-22).
- **Palettes** : vides, réutilisables, pour grouper caisses et objets (2026-12-22).
- **Barbelés et piquets**, **Sacs de sable** (vides, remplis sur place).
- **Tentes et filets de camouflage** : tentes militaires et filets, montés par l'infanterie (2026-12-03).
- **Matériaux de construction** : bois, tôles, ciment, quincaillerie (réparations, abris de fortune).
- **Travures de pont** : éléments du pont d'assaut, portés et posés par le [SPRAT](../units/vehicules-lourds/genie/sprat.md) ; rendues entières quand on reprend le pont (2026-12-25).
- **Modules de pont flottant** : flotteurs motorisés, portés par le [PFM](../units/vehicules-lourds/genie/pfm.md) et mis à l'eau l'un après l'autre ; rendus entiers quand on replie le pont (2026-12-25).
- **Véhicules épaves** : voitures abandonnées, dégagées des routes par les engins ; un poids lourd en compte plusieurs. Matériau de la barricade d'épaves (2026-12-25).

## Matières premières et production

Ce que prend et donne chaque lot est une donnée du mod `base` ([A-09](../../OPEN-PROBLEMS.md#a-09--logistique-et-production)). Les briques :

- **Pétrole brut** → raffinage ([raffineries](../locations/raffineries.md)) → carburants.
- **Acier**, **cuivre**, **laiton**, **plomb** → corps d'obus, douilles, balles. Le laiton se fait du cuivre dans une usine de munitions ; aucun site du jeu ne produit les trois autres, qui viennent avec les importations (2026-12-25, recommandation adoptée par défaut, révisable).
- **Nitrocellulose, poudres et propergols** → charges propulsives.
- **Explosifs** (TNT, hexogène…) → chargement des obus et des charges du génie.
- **Produits chimiques et électronique** → explosifs, poudres, fusées d'obus, munitions guidées ; importés.
- **Sites de production** : [usines d'armement](../locations/usines-armement.md), [raffineries](../locations/raffineries.md), arsenaux. Ils doivent être reconquis, alimentés en énergie et en main-d'œuvre.

## Main-d'œuvre

- **Militaires** : combattants et soutien.
- **Ouvriers** : production, réparation, infrastructures. Le personnel de santé d'un hôpital est une compétence de militaires ou de colons, pas une ressource à part.
- **Civils** : colons débarqués de l'outre-mer, et survivants des rares poches secourues. Ils consomment des vivres et de l'eau, travaillent d'eux-mêmes dans les sites tenus près de chez eux, chacun selon son **métier** (chimiste, électricien, soignant, soudeur, ou aucun), peuvent être mobilisés, et peuvent être sacrifiés : la main-d'œuvre perdue est le vrai coût. Pas d'âge modélisé.
- **Capacité** : la main-d'œuvre se loge et travaille dans les bâtiments : un colon logé par 35 m² de plancher, un poste de travail par 20 m² ; en attendant, les postes sont comptés par site (valeurs de départ, [SYSTEMES.md](../systemes/SYSTEMES.md#colonisation)).
